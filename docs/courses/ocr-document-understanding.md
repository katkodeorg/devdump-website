# OCR and document understanding: from pixels to fields

When to skip OCR, how EAST, DBNet, CTC and TrOCR read text, CER and WER, reading order, tables, LayoutLM tagging, page-reading VLMs, ANLS, and a lab that validates extracted fields.

Applied AI · Core · 12 lessons · about 165 minutes · https://devdump.katkode.com/courses/ocr-document-understanding

Why it matters: OCR pipelines detect text regions before reading them.

Prerequisites: [Object detection and counting](https://devdump.katkode.com/courses/object-detection-counting.md)

## What you will learn

- Decide per page between the PDF text layer, classic OCR and a VLM, and explain how resolution, lighting and skew change CER
- Explain why OCR splits into text detection and sequence recognition, and score detections with the ICDAR IoU rule
- Compute a CTC label probability with the forward recursion, and contrast CTC with autoregressive recognizers such as TrOCR and PARSeq
- Compute CER and WER from an edit-distance alignment and explain why normalization changes them
- Order a multi-column page with recursive XY-cut and turn table rows and columns into cells by intersection
- Build LayoutLM inputs (0 to 1000 boxes, BIO labels on first sub-word tokens) and score them with entity-level F1
- Name the failure modes of page-level VLM OCR (loops, skips, invented text) and the checks that catch them
- Compute ANLS for document QA and validate extracted invoice fields with arithmetic and format checks

## Lesson 1: Why OCR is a pipeline: find the text, then read it

Optical character recognition (OCR) turns pixels that show text into a string. *Document understanding* goes one step further: it turns a page into structure, such as the fields of an invoice, the cells of a table, or the answer to a question about the page.

A receipt scanner needs both. OCR reads `TOTAL 125.00`; a structure step decides that 125.00 is the total and not the tax.

Why not just run the object detector from the previous course and classify each character? Three reasons.

- **Characters touch and vary.** Cursive, tight kerning (letters squeezed so close that they overlap) and blur make single-character boxes ambiguous, so cutting a word into letters is itself error-prone.
- **Text has odd shapes.** Words and lines are long, thin, often rotated or curved, so a few axis-aligned anchor boxes fit them poorly.
- **Reading is a sequence problem.** Context such as the neighbor letters helps decide whether a stroke is `l` or `1`.

So most OCR systems split the job: a **detector** finds word or line regions, and a **recognizer** reads each cropped region as a sequence.

**Animation: The classic document pipeline and where errors travel**
1. The classic pipeline: clean the image, find text regions, read each region, then put the words in order and map them to fields.
2. Detection and recognition are the OCR core. The detector only says where text is; the recognizer only reads one cropped line or word at a time.
3. Errors propagate. If the recognizer reads `l` as `1`, or the detector misses the total, every later stage works from the wrong input and cannot recover it.
4. OCR-free models (lesson 10) skip the separate OCR step: one network reads the page image and writes the structured output directly.

[Tesseract](https://tesseract-ocr.github.io/tessdoc/Command-Line-Usage.html) is the classic open-source engine. Since version 4.00 its main recognizer is an LSTM network that reads one text line at a time, and it keeps its own layout analysis to find lines on a page.

This kind of network (Hochreiter and Schmidhuber 1997, with the forget gate added by Gers, Schmidhuber and Cummins in 2000) is a recurrent neural network: it reads a sequence one step at a time and carries a memory vector from step to step. Small learned gates decide at each step what to write into that memory, what to forget and what to output. They were introduced because plain recurrent networks lose information, and their training gradients fade, over long sequences. For a text line the steps are thin vertical slices read left to right, so the memory holds what the previous strokes looked like.

`--oem` sets the OCR engine mode: `--oem 1` selects the LSTM engine and `--oem 0` the legacy engine (legacy models ship only in the `tessdata` repository of trained model files).

The *page segmentation mode* (`--psm`) tells Tesseract what kind of image to expect. The default, 3, is fully automatic page segmentation. Mode 6 assumes a single uniform block, 7 a single text line, 8 a single word, 11 sparse text in no particular order, and 13 a raw line that bypasses Tesseract-specific hacks.

```
# whole page, default segmentation (psm 3), LSTM engine
tesseract page.png out --oem 1

# a cropped single line, such as the total on a receipt
tesseract total_crop.png - --psm 7

# word boxes and confidences for a later layout step
tesseract page.png out hocr
tesseract page.png out tsv
```
*Command-line usage from the Tesseract manual. hOCR is an HTML format that tags each recognized word with its bounding box, and TSV is a tab-separated table with one row per word holding its box, confidence and text.*

Input quality matters as much as the model. The [Tesseract quality guide](https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html) says it works best on images of at least 300 dpi (dots per inch). It binarizes internally, which means it turns the grey image into pure black ink on white paper before reading. The default is Otsu's method: try every grey level as a threshold and keep the one that splits the brightness histogram into two groups with the smallest weighted variance inside each group. One global threshold fails when lighting is uneven, so Tesseract 5 adds Adaptive Otsu, which runs Otsu separately on tiles of the page, and Sauvola, which sets each pixel's threshold from the mean and spread of brightness in a window around it.

The guide also suggests fixing rotation and skew (lines that are slightly tilted), borders and noise before OCR. It also notes that its dictionaries are tuned for sentences, so receipts, price lists and codes may improve with dictionaries disabled or a character whitelist.

> **warn:** A common bug: cropping a single field, such as a price, and running Tesseract with the default `--psm 3`. Automatic page segmentation expects a page and can find no lines at all in a tight crop. Use `--psm 7` (one line) or `--psm 8` (one word), and leave a small white border around the text.

> **key:** OCR is a chain: detect, then recognize, then order and extract. Each stage only sees the previous stage's output, so an early error silently becomes a wrong field later.

**Quiz:** Your app crops the 'Amount due' line from a scanned bill and calls Tesseract with default settings. It often returns an empty string even though the crop is sharp. What is the most likely first fix?
A. Retrain the LSTM model on bills
B. Switch to the legacy engine with --oem 0
C. Set the page segmentation mode to treat the image as a single line (--psm 7)
D. Downscale the crop so the text is smaller

*Answer:* C. Set the page segmentation mode to treat the image as a single line (--psm 7). The default mode 3 runs full page segmentation, which expects a page of text. For a single cropped line, mode 7 tells Tesseract to skip layout analysis and read one line. Retraining or switching engines does not address the segmentation mismatch, and shrinking the text works against the 300 dpi guidance.

**Quiz:** A receipt pipeline reads every character correctly, yet it reports the subtotal as the total. Which stage most likely failed?
A. Layout analysis and field mapping: the right words were read but linked to the wrong field
B. Text detection: the total was never found
C. Recognition: the digits were misread
D. Binarization: the image was too dark

*Answer:* A. Layout analysis and field mapping: the right words were read but linked to the wrong field. If every character was read correctly, detection and recognition did their jobs. Picking the wrong number is a structure problem, which is exactly what layout analysis (lesson 8) and the layout-aware models of lesson 7 address.

## Lesson 2: Do you need OCR? Born-digital PDFs, text layers and routing

Many documents never were images. An invoice exported from accounting software is a *born-digital* PDF: its page description literally says "draw the string `Total due` at this position in Helvetica, 11 points". The characters are stored as character codes, so a program can read them back exactly, with their positions, without recognizing a single pixel.

A scanned invoice is different: the PDF holds only a photo of the paper. There is nothing to read back, so OCR is the only way in. Before choosing an OCR model, check which kind of page you have.

```
BT
/F1 16 Tf 1 0 0 1 72 720 Tm (Brightwater Supply Co.) Tj
/F1 10 Tf 1 0 0 1 400 686 Tm (Date: 2026-03-14) Tj
/F1 11 Tf 1 0 0 1 400 498 Tm (Total due) Tj
/F1 11 Tf 1 0 0 1 480 498 Tm (420.23) Tj
ET
```
*Part of the content stream of a small fictional invoice PDF written by hand for this lesson. BT and ET begin and end a text object, Tf picks font F1 (Helvetica) and size, Tm sets the position in points from the lower-left corner, Tj shows a string.*

Tools turn that stream back into words with boxes. Poppler's `pdftotext -bbox` (on the same file) gives each word with `xMin`, `yMin`, `xMax`, `yMax` in points, measured from the top-left corner. [pdfplumber](https://github.com/jsvine/pdfplumber), built on pdfminer.six, exposes the same information per character (`x0`, `x1`, `top`, `bottom`, `fontname`) and says it works best on machine-generated rather than scanned PDFs.

These boxes plug straight into the layout-aware models of lesson 7. On a 612 x 792 point page, `420.23` spans x 480.0 to 513.6 and y 286.1 to 296.3, which the `int(1000 * x / width)` rule turns into (784, 361, 839, 374). No OCR error is possible, because nothing was recognized.

How do you tell the two kinds apart? Three checks catch most cases.

- **No text layer.** A page saved as a picture has no fonts at all: `pdffonts` lists none and `pdftotext` returns an empty page. Route it to OCR.
- **A hidden OCR layer.** Scanners and tools often add someone else's OCR as invisible text on top of the image. The [Tesseract manual](https://github.com/tesseract-ocr/tesseract/blob/main/doc/tesseract.1.asc) says its searchable PDF "contains the original image with an invisible text layer". In the file Tesseract wrote here, the font is `GlyphLessFont` and every text object uses render mode `3 Tr` (invisible). That text is only as good as the OCR that made it.
- **Garbled encoding.** The text extracts, but as nonsense.

Garbled text has a precise cause. A PDF shows *glyphs* (shapes in a font) chosen by character codes, and the codes need not be Unicode. The PDF standard, [ISO 32000-1](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf) section 9.10, says that without a known encoding "the glyphs can still be shown, but the characters cannot be converted to Unicode values". The fix it defines is an optional *ToUnicode* map in the font that maps codes to Unicode; for a subset font addressed by 2-byte glyph indices and no such map, "no information would be available about what the glyphs mean". The page looks perfect on screen and extracts as junk.

A cheap test: extract the text, check that most of it is letters, digits and dictionary words, and on a sample of pages compare it with a quick OCR pass. Large disagreement means the layer is not trustworthy.

**Animation: Routing a page before any model runs**
1. First question: does the page carry text at all? An image-only page has no fonts and extracts as an empty string.
2. If it does and the text is real (not a hidden OCR layer, not junk from a missing ToUnicode map), use it: exact characters, exact boxes, almost no compute.
3. Image pages, and layers that fail the checks, go to a classic OCR engine such as Tesseract: detection, then recognition per line.
4. Hard pages (tables, math, handwriting, low OCR confidence) can go to a vision-language model. olmOCR also feeds the PDF's own text into the VLM prompt as an anchor (lesson 10).

The scanned path is where quality starts to matter. To measure it, the fictional invoice above was rendered to grey images with Poppler's `pdftoppm` and read with Tesseract 5.5 (`--psm 6`). The text layer is the reference: 335 characters, 55 words once whitespace is collapsed. CER and WER are character and word error rates, the edit distance divided by the reference length, defined exactly in lesson 6.

At 300, 200 and 150 dpi the OCR output matched the text layer exactly (CER 0). At 100 dpi CER was 0.012 and WER 0.073. At 72 dpi CER rose to 0.257 and WER to 0.727, and the errors were quiet ones: the date came out as `2026-09-14` instead of `2026-03-14`, and the flour line's three numbers `12 18.50 222.00` came out as the single token `8200`. The old [Tesseract FAQ](https://tesseract-ocr.github.io/tessdoc/tess3/FAQ-Old.html) explains why: 10-point text at 300 dpi has an x-height (the height of a lowercase x) of about 20 pixels, and "below an x-height of 10 pixels, you have very little chance of accurate results".

**Predict:** The same 300 dpi page is darkened by a shadow that grows toward the right edge (brightness falls to 35% there). Tesseract's default binarization is one global Otsu threshold. What happens to the text on the right side, where the invoice number, date and amounts are?

*Answer:* It disappears. With a single global threshold the shadowed background on the right falls below the threshold and turns black together with the ink, so whole regions become solid and nothing is read there. Measured here: CER 0.454 with global Otsu (`-c thresholding_method=0`); the output kept the left column and lost every amount, the invoice number and the date. adaptive Otsu from Leptonica, the image library Tesseract is built on (method 1), gave 0.284. Sauvola (method 2), which sets a threshold per pixel from its neighborhood, read the page perfectly: CER 0.000.

**Animation: Tesseract CER on one invoice under different scans**
1. Resolution: exact down to 150 dpi, a few errors at 100 dpi, and a quarter of all characters wrong at 72 dpi, where the x-height is far below 10 pixels.
2. Uneven lighting at 300 dpi: one global Otsu threshold blacks out the shadowed half (0.454); Sauvola's local thresholds recover everything (0.000).
3. Strong pixel noise (Gaussian, standard deviation 30 grey levels) reverses the ranking: global Otsu reads it perfectly, while Sauvola's small windows react to the noise (0.113). No binarizer wins everywhere.

Binarization methods are chosen with a config variable. Tesseract's source defines `thresholding_method` as 0 = Otsu (the default), 1 = Leptonica's adaptive Otsu, 2 = Sauvola, and the [quality guide](https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html) warns that the internal Otsu result "can be suboptimal, particularly if the page background is of uneven darkness". Lesson 1 described all three; the *Image alignment (homography) and change detection* course derives Otsu's threshold in full.

Skew is the other common defect. Rotating the page 6 degrees raised CER to 0.024 and 10 degrees to 0.063. A projection-profile deskew fixed both: rotate a downscaled copy through candidate angles from -10 to 10 degrees in 0.5 degree steps, count ink pixels per row, and keep the angle whose row profile is sharpest (the sum of squared differences between neighboring rows is largest, because text lines and gaps alternate cleanly only when lines are level). It recovered both angles exactly, and CER returned to 0.000.

```
def deskew_angle(img, angles=np.arange(-10, 10.01, 0.5)):
    small = img.resize((img.width // 4, img.height // 4))
    best_angle, best_score = 0.0, -1
    for a in angles:
        r = np.asarray(small.rotate(a, expand=True, fillcolor=255))
        rows = (r < 128).sum(axis=1)          # ink pixels per row
        score = np.sum(np.diff(rows) ** 2)     # sharp line/gap edges score high
        if score > best_score:
            best_angle, best_score = a, score
    return best_angle

# skewed by +6 degrees: estimate -6.0, rotate back, CER 0.024 then 0.000
# skewed by +10 degrees: estimate -10.0, rotate back, CER 0.063 then 0.000
```
*Projection-profile deskew with Pillow and NumPy, as run on the rendered invoice (img is a grey Pillow image). Smith's 2007 Tesseract overview notes the engine's own line finder tolerates some skew without deskewing.*

Phone photos add a defect rotation cannot fix, **perspective**: the page is a plane seen at an angle, so a homography from its four corners to an upright rectangle flattens it, and the *Image alignment (homography) and change detection* course solves one from four corners by hand (lesson 2) and warps an image with it (lesson 3).

> **warn:** Do not OCR a born-digital page just because your pipeline expects images. Rendering it and recognizing it again can only lose information: at 72 dpi the date on this invoice silently changed month. And do not trust every text layer either: a hidden OCR layer carries the errors of whatever engine made it.

> **key:** Route before you recognize. A trustworthy text layer gives exact characters and boxes for free; image pages need OCR at a sensible resolution (about 300 dpi, x-height over 10 pixels) with the right binarizer; only the hard leftovers deserve an expensive model.

**Quiz:** A batch of PDFs extracts with pdftotext, but the output is strings like `º§¶ §ª` while the pages look normal on screen. What is the most likely cause?
A. The PDF is a scan with no text layer
B. pdftotext needs a higher rendering dpi
C. The text layer was made by Tesseract with render mode 3
D. The fonts lack a usable ToUnicode map, so character codes cannot be turned into Unicode

*Answer:* D. The fonts lack a usable ToUnicode map, so character codes cannot be turned into Unicode. A scan with no text layer extracts as nothing, not as junk. Glyph codes that display correctly but extract as nonsense are the case ISO 32000 describes: without an encoding or ToUnicode map the glyphs can be shown but not converted to Unicode. These pages need OCR despite having text.

**Quiz:** Your scanner farm produces 300 dpi images of forms photographed under a desk lamp, bright in the middle and dark at the corners. Tesseract with defaults misses most corner text. Which change does this lesson's evidence point to first?
A. Switch to a local thresholding method such as Sauvola (`-c thresholding_method=2`)
B. Lower the resolution to 150 dpi so the shadows shrink
C. Use `--psm 11` so Tesseract searches for sparse text
D. Deskew the pages with a projection profile

*Answer:* A. Switch to a local thresholding method such as Sauvola (`-c thresholding_method=2`). The failure is uneven background brightness, which defeats one global Otsu threshold. A local method sets thresholds per neighborhood. Check on your own pages, though: on the very noisy scan Sauvola did worse than Otsu.

## Lesson 3: Finding text: EAST geometry maps and DBNet's learnable threshold

From the prerequisite course you know detectors that output boxes and clean up duplicates with non-maximum suppression (NMS). Text detectors reuse those ideas but must handle words that are long, thin, rotated, or curved.

Two influential designs predict a dense map over the image instead of a small set of anchor boxes.

**EAST** ([Zhou et al. 2017](https://arxiv.org/abs/1704.03155)) is a fully convolutional network (convolution layers only, with no fully connected layer at the end, so it outputs a map with one prediction per location) that, at every output pixel, predicts a *score map* value in [0, 1] (is this pixel inside text?) and a *geometry*: either RBOX (rotated box), 5 channels holding the distances from the pixel to the top, right, bottom and left edges of its rotated box plus the rotation angle, or QUAD (quadrilateral), 8 channels holding offsets to the four corners.

Pixels above a score threshold each propose a box, which yields tens of thousands of candidates. EAST merges them with *locality-aware NMS*: it walks the candidates row by row and merges each with the previous one when they overlap, averaging coordinates weighted by score instead of keeping only the best.

The paper reports an F-score of 0.7820 on ICDAR 2015 at 13.2 frames per second on 720p images. The F-score is the harmonic mean of precision and recall, $2PR/(P+R)$, so it is high only when the detector finds most of the words and rarely reports a box that is not a word. ICDAR 2015 is the incidental scene text benchmark of the 2015 International Conference on Document Analysis and Recognition: photos taken with Google Glass without aiming at the text, 1,000 for training and 500 for testing, with every word marked as a four-corner polygon.

Precision and recall need a rule for when a detection counts as finding a word. The [ICDAR 2015 competition report](https://rrc.cvc.uab.es/files/Robust-Reading-Competition-Karatzas.pdf) uses "a single Intersection-over-Union criterion, with a threshold of 50%": a predicted quadrilateral matches a ground-truth word when their overlap area divided by their union area is at least 0.5 (IoU as in the prerequisite course). Some ground-truth words are marked *do not care*: non-Latin script, text the annotator could not read, and every word of one or two characters. Detections that overlap a do-not-care region by more than 50% are removed first, and those regions are not counted as misses. The counts are pooled over all 500 test images before computing precision, recall and F-score.

**Animation: IoU between 3 true words and 4 detections**
1. Axis-aligned boxes for simplicity (ICDAR uses quadrilaterals). d1 fits `Total`; d2 is one box around both `Total` and `due`; d3 covers most of `420.23`; d4 is on empty paper.
2. Pairs with IoU of at least 0.5 match, each word and each detection used once (greedy, highest IoU first): `Total` with d1 (0.836) and `420.23` with d3 (0.56).
3. The merged box d2 overlaps both words but reaches 0.5 with neither (0.453 and 0.308), so it is a false positive and `due` is a miss. Precision 2/4 = 0.5, recall 2/3 = 0.667, F-score 0.571.

So a detector that merges neighboring words into one box is punished twice, once as a false positive and once as a miss, even though a human would say it found the text. That is exactly the failure DBNet's shrunk training labels below are designed to prevent. EAST's 0.7820 above is an F-score of this kind.

**DBNet** ([Liao et al. 2019](https://arxiv.org/abs/1911.08947)) is *segmentation-based*, meaning it labels every pixel instead of regressing boxes: it predicts a probability map $P$ saying how likely each pixel is text, which handles curved text naturally. The hard part is turning that map into separate word regions. A fixed threshold works, but it is a step function, so the network cannot learn where the threshold should be.

DBNet adds a second head that predicts a per-pixel **threshold map** $T$ and combines them with a steep sigmoid, the *differentiable binarization* that gives DBNet its name: the D and B are the initials of those two words. The sigmoid $1/(1+e^{-z})$ squashes any number into the range 0 to 1 and passes 0.5 at $z = 0$, so it is a smooth version of a step:

$$
\hat{B}_{i,j} = \frac{1}{1 + e^{-k\,(P_{i,j} - T_{i,j})}}, \qquad k = 50
$$
*The approximate binary map: at each pixel, subtract the threshold T from the probability P, multiply by the amplifying factor k and apply the sigmoid, so P above T goes toward 1 and P below T toward 0. The paper sets k to 50 empirically.*

**Animation: Hard threshold versus differentiable binarization**
1. With k = 1 the sigmoid is nearly flat around a threshold T = 0.3: P = 0.2 maps to 0.475 and P = 0.4 to 0.525, so text and background barely separate.
2. With k = 50, P = 0.2 maps to 0.0067 and P = 0.4 to 0.9933. The curve now behaves like the hard step but still has a gradient near T.
3. Because T is predicted per pixel, it can differ across the image. The paper shows the learned threshold map is high along text borders, where separating neighbors matters.

**Labels by shrinking.** Adjacent words often touch. DBNet trains the probability map on *shrunk* polygons, so neighbors are separated by a gap. Each ground-truth polygon with area $A$ and perimeter $L$ is shrunk by an offset

$D = A(1 - r^2)/L$ with shrink ratio $r = 0.4$.

Where does that offset come from? Moving every edge inward by $D$ removes a strip of area about $L \times D$ (perimeter times width, ignoring the corners). The paper wants the shrunk area to be $r^2$ of the original, so $A - LD = r^2 A$, which solves to $D = A(1 - r^2)/L$. The shrunk region is called the *text kernel*: the core of the word, well inside its borders. With $r = 0.4$ the kernel keeps about 16 percent of the area, a little more in practice because the corners are not cut.

At inference the threshold branch can be dropped: binarize $P$ at a constant 0.2, take connected regions (groups of touching pixels above the threshold), and expand each one back by $D' = A' r'/L'$ with $r' = 1.5$, where $A'$ and $L'$ are the shrunk region's area and perimeter. The same reasoning runs in reverse: growing the region by $D'$ adds about $L' \times D' = 1.5\,A'$ of area.

**Animation: Worked example: a 100 x 20 pixel word box**
1. Ground truth: A = 2000, L = 240. The offset is D = 2000 x (1 - 0.16) / 240 = 7.0 px on every side.
2. Shrunk label: 86 x 6 px. A word that touched its neighbor now has a 7 px margin on each side, so the two blobs stay separate.
3. Inference expands by D' = 516 x 1.5 / 184 = 4.21 px, giving about 94.4 x 14.4 px. Simplified: corners treated as straight offsets; the box is not fully restored.

**Animation: DBNet: training path versus inference path**
1. Training: both heads feed the differentiable binarization, and all three maps are supervised (the paper's loss weights are 1.0 for the binary map and 10 for the threshold map).
2. Inference: the threshold branch is removed. A constant threshold on P, connected components and one expansion step produce the polygons, which keeps post-processing cheap.

The paper reports that DBNet with a ResNet-18 backbone reaches an F-measure (the same F-score) of 82.8 on MSRA-TD500 at 62 frames per second. The backbone is the image feature extractor that both heads read from; ResNet-18 is an 18-layer residual network. MSRA-TD500, from Microsoft Research Asia, is 500 photos of signs and boards with Chinese and English text lines at any angle, 300 for training and 200 for testing. Production toolkits such as Baidu's open-source [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) package this kind of segmentation-based detector together with a recognizer and layout tools.

**Predict:** Two words on a receipt are printed with almost no gap. If you trained DBNet on full-size (unshrunk) polygons, what would go wrong at inference?

*Answer:* Their probability blobs would touch, so connected-component analysis would return **one** region covering both words, and the recognizer would read them as a single token. Shrinking the labels by $D$ trains the network to leave a gap between instances, and the expansion step afterwards restores most of each word's extent.

> **key:** Dense text detectors predict a per-pixel map. EAST regresses a box from every text pixel and merges them; DBNet segments shrunk text kernels with a learned threshold, then expands them back.

**Quiz:** Why does DBNet replace the hard threshold with a sigmoid of k(P - T)?
A. It makes inference faster than a comparison
B. It lets gradients flow so the network can learn a per-pixel threshold map
C. It removes the need for the probability map
D. It guarantees that adjacent words never merge

*Answer:* B. It lets gradients flow so the network can learn a per-pixel threshold map. A step function has zero gradient almost everywhere, so a threshold inside it cannot be learned. The steep sigmoid approximates the step but stays differentiable. At inference the paper actually drops this path and uses a constant threshold on P.

**Quiz:** EAST outputs a box candidate at every pixel above the score threshold. Why does it use locality-aware NMS instead of standard NMS?
A. Standard NMS cannot handle rotated boxes at all
B. Locality-aware NMS keeps more boxes for higher recall
C. Standard NMS needs anchor boxes, which EAST lacks
D. With tens of thousands of candidates, quadratic NMS is too slow; merging row by row is close to linear when neighbors overlap

*Answer:* D. With tens of thousands of candidates, quadratic NMS is too slow; merging row by row is close to linear when neighbors overlap. The paper notes naive NMS is O(n^2) in the number of candidates, and dense predictions give tens of thousands of them. Neighboring pixels predict nearly the same box, so merging consecutive ones in row order is fast, and weighted averaging also stabilizes the result.

## Lesson 4: Reading a line: CRNN features and CTC decoding

Once a line or word is cropped, the recognizer must output a string of unknown length. **CRNN** (convolutional recurrent neural network, [Shi et al. 2015](https://arxiv.org/abs/1507.05717)) does it in three parts:

1. **Convolutional layers** turn the image, scaled to a height of 32 pixels, into feature maps. Each *column* of the maps becomes one feature vector, so the image becomes a left-to-right sequence of *frames*, each describing a narrow vertical strip.
2. **A deep bidirectional LSTM** (BiLSTM: two LSTM networks, one reading the frames left to right and one right to left, with their outputs joined at every frame, stacked two layers deep) reads the frames and outputs, for every frame, a probability distribution over the characters plus one extra symbol, the *blank*. A softmax layer makes that distribution: it raises e to the power of each symbol's raw score and divides by the sum of those powers, so every probability is positive and they add up to 1.
3. **Transcription** turns those per-frame distributions into the final string.

Where do the frames come from? Each max-pooling layer keeps the largest value in a small window, shrinking the map. CRNN's first two pooling layers use 2 x 2 windows, halving both height and width, while the third and fourth use rectangular 1 x 2 windows that halve only the height. So a 100 x 32 image of about 10 characters ends up 25 columns wide (100, then 50, then 25), and a last convolution squeezes the height down to 1. That gives about 25 frames (the final 2 x 2 convolution and padding choices shift the exact count by a column; common implementations get 26), more than most English words need, and each frame stays narrow enough to separate thin letters such as i and l. Call the number of frames $T$; here $T \approx 25$.

**Animation: CRNN from pixels to a string**
1. Convolutions and pooling squeeze the height away; each column of the feature maps describes a narrow strip of the line, in left-to-right order.
2. The BiLSTM sees context in both directions, which helps with wide characters spanning several frames and look-alikes such as i and l.
3. CTC turns T per-frame distributions into a string of any length up to T, without ever being told which frame belongs to which character.

The training data is just (image, text) pairs. Nobody labels which frames show the `b` in `book`. **Connectionist Temporal Classification** (CTC, [Graves et al. 2006](https://www.cs.toronto.edu/~graves/icml_2006.pdf)) solves this alignment problem with a many-to-one map $\mathcal{B}$ from a frame-level *path* to a label: first merge repeated symbols, then delete blanks. Graves et al. give the example $\mathcal{B}(a{-}ab{-}) = \mathcal{B}({-}aa{-}{-}abb) = aab$, where $-$ is the blank.

In the formula below, $\mathbf{y}$ is the recognizer's output, a table holding the probability of every symbol at every frame (the entry for symbol $k$ at frame $t$ is written $y$ with $t$ up and $k$ down); $\mathbf{l}$ is the label, $\pi$ is one path and $\pi_t$ its symbol at frame $t$.

$$
p(\mathbf{l} \mid \mathbf{y}) = \sum_{\pi\,:\,\mathcal{B}(\pi) = \mathbf{l}} \; \prod_{t=1}^{T} y^{t}_{\pi_t}
$$
*The probability of a label is the sum, over every path that collapses to it, of that path's probability: the product of the chosen symbol's probability in each of T frames. Training minimizes the negative log of this for the true label; the forward-backward algorithm computes the sum efficiently.*

The number of paths grows exponentially with $T$, so nobody lists them. The forward-backward algorithm is dynamic programming: it fills a table whose cell for frame $t$ and label position $s$ holds the total probability of all path prefixes that have spelled the first $s$ label symbols by frame $t$, each cell built from a few cells of frame $t - 1$. The full sum then costs time proportional to $T$ times the label length.

**Animation: Toy recognizer output: 10 frames over {blank, b, o, k}**
1. Each column is one frame's softmax output (columns sum to 1). This is an invented toy for the word 'book', small enough to check by hand.
2. Greedy (best path) decoding takes the argmax, the most probable symbol, in every column: b b - o o - o k k -.
3. Frame t6 is the interesting one: blank 0.55 versus o 0.35. That blank is the only thing separating the two o's.

**Animation: Collapsing the best path step by step**
1. Start from the argmax symbol of each of the 10 frames.
2. Step 1, merge repeats: frames t2, t5 and t9 repeat the symbol just before them, so they collapse into it.
3. After merging: b - o - o k -. The blank at t6 stopped the two o's from merging, because they are not adjacent repeats.
4. Step 2, drop blanks: the output is 'book'. This path alone has probability 0.0228, the product of the 10 highlighted cells.

**Predict:** Suppose frame t6 had output o instead of blank, so the path is b b - o o o o k k -. What string does greedy decoding produce?

*Answer:* **bok**. Merging repeats turns o o o o into a single o, and nothing separates them. CTC can only spell a doubled letter if at least one blank sits between the two copies. In the original toy (t6 still mostly blank), summing over all paths already gives p(book) = 0.196 against p(bok) = 0.142, so that one frame decides a lot.

The best single path has probability 0.0228 (the product of the ten column maxima), yet the total probability of `book` is 0.196. Where does that number come from? The forward pass writes the label with blanks around and between its letters, `- b - o - o - k -`, nine states. At each frame a path may stay in its state, move to the next one, or skip over a blank between two *different* letters. Between the two o's that skip is forbidden: a path must pass through the blank state, so a doubled letter needs a blank frame in between. Each cell is the sum of the allowed cells of the previous frame times this frame's probability for the state's symbol. For example, at t2 the cell for `b` is (0.7 + 0.2) x 0.6 = 0.54. The label's probability is the sum of the last two cells at t10, ending in `k` or in the final blank.

```
ext = "-b-o-o-k-"                 # blank before, between and after
a = np.zeros((9, 10))             # rows: states of ext, columns: frames
a[0, 0], a[1, 0] = Y[0, 0], Y[sym["b"], 0]        # start in - or in b
for t in range(1, 10):
    for s in range(9):
        v = a[s, t-1] + (a[s-1, t-1] if s >= 1 else 0)   # stay or advance
        if s >= 2 and ext[s] != "-" and ext[s] != ext[s-2]:
            v += a[s-2, t-1]                             # skip a blank
        a[s, t] = v * Y[sym[ext[s]], t]
print(a[:, :4].round(4))
print(round(a[7, 9], 4), round(a[8, 9], 4), round(a[7, 9] + a[8, 9], 4))

# [[0.2    0.06   0.042  0.0042]
#  [0.7    0.54   0.06   0.0051]
#  [0.     0.21   0.525  0.0585]
#  [0.     0.035  0.1177 0.5622]
#  [0.     0.     0.0245 0.0142]
#  [0.     0.     0.     0.0196]
#  [0.     0.     0.     0.    ]
#  [0.     0.     0.     0.    ]
#  [0.     0.     0.     0.    ]]
# 0.019 0.1772 0.1962
```
*The forward recursion of Graves et al. (2006), run with NumPy on this lesson's toy output (Y is the 4 x 10 matrix above, sym maps - b o k to rows 0 to 3). Many alignments spell the same word, so their sum is almost nine times the best path.*

Greedy decoding is cheap but Graves et al. note it is *not guaranteed* to find the most probable label; prefix search and beam search decoding, which carry several candidate outputs forward frame by frame and keep only the most probable ones, approximate the sum better. The *Speech-to-text* course uses the same CTC for audio: its lesson 3 works the forward table cell by cell, and its lesson 4 covers prefix beam search with a language model.

CRNN also offers *lexicon-based* transcription: pick the dictionary word with the highest $p(\mathbf{l} \mid \mathbf{y})$, searching only words within a small edit distance of the greedy output. Edit distance is the fewest single-character insertions, deletions and substitutions that turn one string into another; lesson 6 works it out step by step, and the *Fuzzy matching and string similarity* course covers BK-trees in depth. The search uses a BK-tree (Burkhard-Keller tree), an index that files each word under its edit distance to a parent word, so the triangle inequality lets the search skip whole branches that cannot be close enough. That inequality says the distance from a to c is at most the distance from a to b plus the distance from b to c. So if the query is at distance $d$ from a stored word, any word within $n$ edits of the query sits between $d - n$ and $d + n$ from that stored word, and only its children filed under those distances need a visit.

**Animation: Greedy CTC decoding in a few lines**
1. Argmax per frame gives the path indices for b b - o o - o k k -.
2. Frame t2 repeats b, so it is skipped: s equals prev.
3. Frame t7 is o after a blank, so it is appended even though an o was emitted before. Blanks reset prev.
4. After the last frame the merged, blank-free string is returned.

> **key:** CTC adds a blank symbol and a collapse rule (merge repeats, then drop blanks). That lets a recognizer train from whole-line transcripts with no character positions, and the blank is what makes double letters possible.

> **warn:** Merging repeats happens **before** removing blanks. Doing it in the other order would turn b - o - o k into b o o k and then merge the o's into 'bok'.

**Quiz:** A greedy CTC decoder sees the argmax path  - - c c - a a - t t - t  (with - as blank). What does it output?
A. cat
B. catt
C. ccaatt
D. catat

*Answer:* B. catt. Merge repeats first: - c - a - t - t. Then drop blanks: c a t t. The blank between the two t groups keeps them as separate characters.

**Quiz:** What does a CTC-trained recognizer need as training labels for each cropped line image?
A. A bounding box around every character
B. The frame index where each character starts
C. A segmentation mask of each glyph
D. Only the transcript string of the line

*Answer:* D. Only the transcript string of the line. CTC sums over all alignments that collapse to the transcript, so the model learns alignment on its own. This is the property CRNN highlights: train from images and label sequences with no character-level annotation.

## Lesson 5: Attention recognizers: TrOCR, PARSeq and when CTC still wins

CRNN with CTC labels every frame and collapses the path. A different design reads a line the way a translator writes a sentence: an encoder turns the image into feature vectors, and a decoder writes the output one token at a time, each step attending to the image features and to the tokens it has already written. Both halves are usually *transformers*: networks that split their input into *tokens* (image patches or word pieces), turn each into a vector, and in every layer update each vector with *attention*, a weighted average of the other tokens' vectors with weights from learned similarity scores. An encoder lets every token see the whole input; a decoder sees only the tokens already written. To read `Total due`, it emits `Total`, then, looking at the image again with `Total` in mind, ` due`, then an end token.

This *autoregressive* decoder has no frames to align, so it needs no blank symbol and no collapse rule. It also acts as a language model: the letters already written shape the next guess, which helps on blurry or handwritten text and can hurt when the context misleads it.

**TrOCR** ([Li et al. 2021](https://arxiv.org/abs/2109.10282)) builds this from pretrained parts. The encoder is a vision transformer (a transformer whose tokens are image patches) initialized from DeiT or BEiT: the line image is resized to 384 x 384 and cut into 16 x 16 patches, each a token. The decoder is a text transformer initialized from RoBERTa or MiniLM (pretrained text models) and outputs wordpiece units (BPE and SentencePiece pieces), trained with cross-entropy and decoded with beam search of size 10. There is no CTC anywhere.

The three sizes have 62M (Small), 334M (Base) and 558M (Large) parameters. Pre-training used 684M printed text lines cut from two million PDF pages, then 17.9M synthetic handwritten lines in 5,427 handwriting fonts and 3.3M printed lines including receipts. On the IAM benchmark of English handwritten text lines the paper reports character error rates of 4.22, 3.42 and 2.89 for the three sizes, and on SROIE (scanned receipts) a word-level F1 of 95.82 to 96.58.

**Animation: Two ways to turn a line image into text**
1. CTC path (lesson 4): one output per frame, all frames at once. The output can never be longer than the number of frames.
2. Autoregressive path (TrOCR): the decoder writes one wordpiece, feeds it back, and repeats until it emits an end token. Length is decided by the decoder itself.
3. The price of free length: each token waits for the previous one, so latency grows with output length, and nothing stops the decoder from adding or repeating text the image does not support.

Reading left to right has a bias. **PARSeq** ([Bautista and Atienza 2022](https://arxiv.org/abs/2207.06966)) observes that this "unidirectionality causes AR models to be biased towards a single reading direction, resulting in spurious addition of suffixes". In one of its examples, the language context swayed a model to add `-ly` to a word to make sense of a character it could not read.

PARSeq trains with **permutation language modeling**: instead of always predicting characters left to right, each training step predicts them in several random orders (K = 6 permutations per batch in the paper), implemented by changing the attention mask, not the label. The paper describes the result as an ensemble of autoregressive models with shared weights. One model can then decode three ways: *non-autoregressive* (all characters at once, context-free like CTC), *autoregressive* (one character at a time, context-aware), or either followed by *iterative refinement*, where every character is re-predicted with the others visible on both sides.

The trade-off is measurable. On the union of six standard scene-text test sets (7,672 words, scored on the 36-character set of digits and lowercase letters) with synthetic training data, the paper reports word accuracy of 91.9% for PARSeq decoding autoregressively with one refinement step, 90.7% non-autoregressively with two, 89.8% for ABINet and 83.2% for CRNN. Trained on real data PARSeq reaches 96.0%. PARSeq-S has about 23.8M parameters (from its repository), against 36.9M for ABINet.

On speed the paper notes that non-autoregressive decoding has "near-constant latency regardless of output label length", while autoregressive latency "increases linearly" with it. Context-free decoding is fast; context-aware decoding is more accurate on hard images. Libraries such as [docTR](https://github.com/mindee/doctr) ship both kinds (CRNN, PARSeq, ViTSTR and others) behind the same two-stage detect-then-recognize interface.

```
# not run here: needs a download of the TrOCR weights
from transformers import TrOCRProcessor, VisionEncoderDecoderModel
from PIL import Image

processor = TrOCRProcessor.from_pretrained("microsoft/trocr-base-handwritten")
model = VisionEncoderDecoderModel.from_pretrained("microsoft/trocr-base-handwritten")

image = Image.open("line.png").convert("RGB")       # one cropped text line
pixel_values = processor(images=image, return_tensors="pt").pixel_values
ids = model.generate(pixel_values, num_beams=10, max_new_tokens=64)
text = processor.batch_decode(ids, skip_special_tokens=True)[0]
# score text against the reference with the CER of lesson 6
```
*Running a TrOCR checkpoint as in the Hugging Face TrOCR docs (TrOCR is used inside the VisionEncoderDecoder framework). microsoft/trocr-base-printed is the SROIE-fine-tuned printed model. The weights are not downloaded for this example, so no output is shown.*

To see what CTC's frame constraint buys, a tiny CRNN was trained here with CTC on rendered digit strings (3 to 8 digits, 128 x 32 pixels, four fonts, light blur and noise) for 150 seconds on 2 CPU threads in one run (1,437 steps of 64 images cycled from 9,600 pre-rendered ones; 446,891 parameters). Its convolution layers pool the width from 128 to 32, so each crop gives 32 frames.

On 500 fresh strings in the training fonts CER was 0.000, and on a font it never saw (Times New Roman) also 0.000: digits look much the same across fonts. Blur of radius 1.5, about twice the strongest blur in training, gave CER 0.905, and strong noise (standard deviation 0.25 on a 0 to 1 scale) 0.296. Under blur not one of the 500 strings came out right; the logged example `936` decoded to an empty string. On 200 blank crops (white paper plus faint noise) it output an empty string every time.

**Animation: Tiny CRNN-CTC on rendered digit strings (CER, measured here)**
1. In-distribution digits: CER 0.000 on 500 fresh strings after 150 seconds of training on 2 CPU threads.
2. An unseen font did not hurt these digits, but blur and noise beyond the training range did. Under blur no string came out right, and the logged example decoded to nothing. Check the input distribution before blaming the decoder.

**Predict:** Feed a blank crop (no ink) to the CTC model and to an autoregressive decoder trained on the same digits. Which one can output a 40-character string?

*Answer:* Only the autoregressive decoder. The CTC model has 32 frames per crop, so even its worst path has at most 32 symbols, and on blank paper greedy decoding returned nothing, so the blank won every frame: all 200 blank crops here decoded to the empty string. An autoregressive decoder decides its own length; nothing but its learned end token stops it, which is why page-level generative readers can loop (lesson 10). A speech study comparing the two, [Kim, Hori and Watanabe 2016](https://arxiv.org/abs/1609.06773), says the attention model "is easily affected by noises, and generates misalignments" because it lacks CTC's monotonic left-to-right constraint.

When does CTC still win?

- **Throughput and latency.** All frames decode in one pass, so cost does not grow with output length, the property PARSeq measures for its own non-autoregressive mode.
- **Bounded, aligned output.** At most one symbol per frame, each tied to a horizontal position, so characters can be located in the crop.
- **Short codes with no language.** Serial numbers, prices and IDs gain little from a language model, and a context-aware decoder can pull a code toward a more familiar string, as in PARSeq's suffix example.

Attention decoders win on handwriting, curved or rotated scene text and degraded lines, where context helps resolve ambiguous strokes. Adding a lexicon or language model to CTC decoding (prefix beam search with shallow fusion) is how speech recognizers close part of that gap.

> **warn:** An autoregressive recognizer's errors can be fluent. A misread price may come out as a different valid-looking number, and a misread word as a real word with a plausible suffix. Score recognizers with CER on your own crops, not by eye.

> **key:** CTC: one output per frame, fast, length bounded by the frames, no built-in language model. Autoregressive (TrOCR): free-length output conditioned on what was written, better on hard text, slower and able to add text. PARSeq offers both in one model.

**Quiz:** A pipeline reads 12-character serial numbers printed in a fixed font on product labels, millions per day, on CPUs. Which recognizer fits best?
A. A large TrOCR model with beam search, for the best accuracy on handwriting
B. A page-level VLM that outputs markdown
C. A small CTC (or non-autoregressive) recognizer trained on rendered serials in that font
D. Tesseract's legacy engine with dictionaries enabled

*Answer:* C. A small CTC (or non-autoregressive) recognizer trained on rendered serials in that font. Fixed-font codes need no language context, and a context-aware decoder could even bias digits toward familiar strings. A small frame-based model decodes in one pass at constant cost and is easy to train on rendered data, as the tiny CRNN showed. Dictionaries are tuned for words, not codes.

**Quiz:** Why does PARSeq train on several permutations of the character order instead of only left to right?
A. So one model learns to predict any character from any subset of the others, which allows non-autoregressive decoding, autoregressive decoding and refinement with context on both sides
B. To augment the images with rotations
C. Because CTC requires permuted labels
D. To make the output longer than the number of frames

*Answer:* A. So one model learns to predict any character from any subset of the others, which allows non-autoregressive decoding, autoregressive decoding and refinement with context on both sides. Permutation language modeling trains the decoder on many factorization orders with shared weights. At inference the same model can predict all characters at once, one at a time, or re-predict each with full two-sided context, avoiding the left-to-right bias the paper describes.

## Lesson 6: Scoring OCR output: edit distance, CER and WER

To compare OCR engines you need a number. The standard tool is the **Levenshtein edit distance**: the fewest single-symbol *substitutions* (S), *deletions* (D) and *insertions* (I) that turn the reference into the prediction.

**Character error rate** (CER) counts edits over characters; **word error rate** (WER) counts them over words. Both divide by $N$, the length of the *reference*.

$$
\mathrm{CER} = \frac{S + D + I}{N_{\text{chars}}} \qquad \mathrm{WER} = \frac{S + D + I}{N_{\text{words}}}
$$
*Same formula at two granularities, as in the Hugging Face evaluate metric cards for CER and WER.*

Worked example. Reference: `total due 125.00` (16 characters, 3 words). Prediction: `tota1 due: 12500`. Both strings happen to be 16 characters long, but that does not mean only substitutions happened.

**Animation: Character alignment (sp marks a space)**
1. An optimal alignment from the edit-distance table. Gaps (empty cells) show where one string has a symbol and the other does not.
2. Substitution: l was read as 1, a classic OCR confusion.
3. Insertion: a colon appears in the prediction that is not in the reference.
4. Deletion: the decimal point was dropped. Total 3 edits over 16 reference characters: CER = 3/16 = 0.1875.

Now at word level. The reference words are `total`, `due`, `125.00`; the predicted words are `tota1`, `due:`, `12500`. Every word differs by at least one character, so the cheapest alignment is three substitutions.

**Animation: Word-level edit-distance table**
1. Cell (i, j) is the distance between the first i reference words and the first j predicted words. Row 0 and column 0 count pure insertions or deletions.
2. Each cell is the minimum of: left + 1 (insert), up + 1 (delete), diagonal + 0 if the words match, else + 1 (substitute). 'total' and 'tota1' differ, so (1,1) = 0 + 1.
3. Filled table. The bottom-right cell is 3: three word substitutions over 3 reference words, so WER = 1.0 while CER was only 0.1875.

**Predict:** If you strip punctuation from both strings before scoring (reference becomes `total due 12500`, prediction `tota1 due 12500`), what happens to CER and WER?

*Answer:* Only the l versus 1 substitution remains. CER drops to 1/15 = 0.067 and WER to 1/3 = 0.333. Normalization choices (case, punctuation, whitespace) can move the score more than a model change, so always report how you normalized.

**Animation: Same prediction, four numbers**
1. One wrong character spoils a whole word, so WER is much harsher than CER on short numeric fields.

Two details from the [Hugging Face CER metric card](https://huggingface.co/spaces/evaluate-metric/cer): $N$ is the reference length (correct plus substituted plus deleted characters), and CER is not bounded by 1, because insertions are unlimited. Reference `cat` against prediction `c a t !!` needs 5 insertions, so CER = 5/3 = 1.67.

> **tip:** For documents, CER tracks how well the recognizer reads glyphs, while WER (or exact match per field) tracks whether downstream code can use the result. A price with one wrong digit is a 0.17 CER on 6 characters but a 100 percent wrong field.

**Quiz:** An engine outputs long runs of garbage characters on a noisy scan. A teammate says CER must still be at most 1. Are they right?
A. Yes, because CER is a ratio of edits to characters
B. No: insertions are counted but N is the reference length, so CER can exceed 1
C. Yes, because deletions are capped at N
D. No, because substitutions count twice

*Answer:* B. No: insertions are counted but N is the reference length, so CER can exceed 1. CER = (S + D + I) / N with N the reference length. Every extra predicted character is an insertion, so a prediction much longer than the reference can push CER above 1.

**Quiz:** You must pick one metric to decide whether an invoice-total extractor is good enough for automatic payment. Which is most appropriate?
A. Average CER over all page text
B. Average WER over all page text
C. Exact match of the normalized total field per document
D. Detection F-score of text boxes

*Answer:* C. Exact match of the normalized total field per document. Payment needs the exact amount. Page-level CER can look excellent while the one field that matters has a wrong digit. Field-level exact match after agreed normalization measures what the business cares about.

## Lesson 7: Adding layout: LayoutLM boxes, BIO labels and entity F1

OCR output is a list of words with boxes. A plain text model would read them as one long sentence and lose the fact that `125.00` sits on the same row as `Total:`.

Recall the transformer from lesson 5: it splits its input into *tokens* (words or word pieces), turns each into a vector, and in every layer updates each vector with *attention*: a weighted average of all the tokens' vectors, with weights computed from learned similarity scores. Every token is compared with every other, so the cost grows with the square of the number of tokens. An *encoder* lets each token see the whole input; a *decoder* sees only earlier tokens and generates output one token at a time.

BERT (bidirectional encoder representations from transformers) is a transformer encoder *pre-trained* to fill in masked words: trained first on a large unlabeled text collection, then *fine-tuned*, meaning trained briefly on a small labeled set for the target task. Each input token enters as a sum of embeddings, learned vectors looked up by an integer: one for the word and one for its position in the text (BERT adds a third that marks which of two input sentences the token belongs to). **LayoutLM** ([Xu et al. 2019](https://arxiv.org/abs/1912.13318)) keeps BERT's architecture and adds a **2D position embedding** for each word's box $(x_0, y_0, x_1, y_1)$, with $(x_0, y_0)$ the upper-left corner and $(x_1, y_1)$ the lower-right, on a page whose origin is the top-left corner.

Pages come in different sizes, so the paper scales every coordinate to a *virtual* range from 0 to 1,000. The resulting integers are **indices** into learned embedding tables: $x_0$ and $x_1$ share table X, $y_0$ and $y_1$ share table Y. The [Hugging Face LayoutLM docs](https://huggingface.co/docs/transformers/model_doc/layoutlm) give the normalization as `int(1000 * x / width)` and `int(1000 * y / height)`.

**Animation: Four OCR words on an 850 x 1100 px page**
1. Raw pixel boxes from the OCR engine (for example Tesseract's hOCR or TSV output). Values depend on scan resolution and page size.
2. Divide x by the width 850 and y by the height 1100, multiply by 1000 and truncate. 'Bill' becomes (70, 36, 247, 72).
3. 'Total:' and '125.00' share y0 = 818 and y1 = 840, so they receive identical Y embeddings: the model can see they are on the same row.

$$
\mathbf{e}_i = \mathrm{Tok}(w_i) + \mathrm{Pos}(i) + X(x_0) + Y(y_0) + X(x_1) + Y(y_1) \; [\, + H(y_1 - y_0) + W(x_1 - x_0) \,]
$$
*Input embedding for word i: the vectors for its token, its sequence position and its four box coordinates (x from table X, y from table Y), added together. The bracketed height and width terms are in the Hugging Face implementation (tables of size 1024 by default), not the paper.*

```
def normalize_bbox(bbox, width, height):
    return [
        int(1000 * (bbox[0] / width)),
        int(1000 * (bbox[1] / height)),
        int(1000 * (bbox[2] / width)),
        int(1000 * (bbox[3] / height)),
    ]

normalize_bbox([500, 900, 572, 925], 850, 1100)
# [588, 818, 672, 840]
```
*The normalization helper from the Hugging Face LayoutLM docs, applied to the 'Total:' box.*

LayoutLM was pre-trained on the IIT-CDIP collection (the Illinois Institute of Technology Complex Document Information Processing test collection: more than 11 million scanned page images from documents released in tobacco industry lawsuits) with a *masked visual-language model* objective: mask some words but keep their 2D positions, then predict the words. Its boxes came from Tesseract. On FUNSD it raised F1 from 70.72 to 79.27; the next blocks say what that F1 counts.

**FUNSD** ([Jaume, Ekenel and Thiran 2019](https://arxiv.org/abs/1905.13538), Form Understanding in Noisy Scanned Documents) has 199 real scanned forms, 149 for training and 50 for testing. Words are grouped into *semantic entities*, each labeled question, answer, header or other; `Date:` is a question and `2026-03-14` its answer, and links between entities record which answer belongs to which question. The benchmark tasks are word grouping, entity labeling and entity linking.

LayoutLM is fine-tuned for entity labeling as **token classification**: one label per word, in the **BIO** scheme. B-QUESTION marks the first word of a question entity, I-QUESTION each following word of the same entity, and O a word outside any entity. So `Total due 420.23` is tagged B-QUESTION, I-QUESTION, B-ANSWER. The B tag is what separates two entities of the same type that sit side by side.

One snag: the model sees sub-word tokens, not words. The [Hugging Face token classification guide](https://huggingface.co/docs/transformers/tasks/token_classification) gives the rule: map tokens to words with `word_ids`, label only the first token of each word, and assign -100 to special tokens and to the other pieces so the loss ignores them. The LayoutLMv3 tokenizer does this by default (`only_label_first_subword=True`, padding label -100), and every piece of a word gets that word's box.

**Animation: Word labels to sub-word token labels**
1. A WordPiece tokenizer (bert-base-uncased here) splits the OCR words `Invoice no: BW-20417 Date:` into 12 pieces; shown here are [CLS] and the first 11 (the last `:` is left off). word_ids() says which word each came from.
2. Each word's label goes on its first token only: B-Q (begin question) on `in`, I-Q (inside question) on `no`, B-A (begin answer) on `b`, B-Q on `date`.
3. Every other token, including [CLS] and the later pieces of a word, gets -100, which PyTorch's cross-entropy loss ignores. The model is trained and scored once per word, not once per piece.

Scoring is per entity, not per token, as in the CoNLL `conlleval` script that [seqeval](https://github.com/chakki-works/seqeval) reproduces. Read the predicted tags back into spans; a predicted span counts only if its type, start and end all match a true span.

Worked example, eight words `Invoice no: BW-20417 Date: 2026-03-14 Total due 420.23` with six true entities. The model gets every word right except `due`, tagged B-QUESTION instead of I-QUESTION. Token accuracy is 7/8 = 0.875. But `Total due` now splits into two predicted entities, neither matching the true one: 5 of 7 predicted spans are correct (precision 0.714) and 5 of 6 true spans are found (recall 0.833), so entity F1 is 0.769. One wrong tag cost one true entity and added a false one.

**LayoutLMv3** ([Huang et al. 2022](https://arxiv.org/abs/2204.08387)) adds the image itself without a CNN or object detector: the page is resized to 224 x 224 and cut into 16 x 16 patches (196 patches), each linearly projected like in a vision transformer, a transformer that treats every patch as a token by flattening its pixels and multiplying them by a learned matrix. It uses segment-level boxes (words in one text segment share a box) and pre-trains with three objectives: masked language modeling (hide some words, predict them), masked image modeling (hide some patches, predict discrete codes that an image tokenizer assigned to them) and word-patch alignment (predict whether the image patch under a text word was masked), which ties each word to its pixels.

With the image patches added, the LayoutLMv3 paper reports FUNSD entity F1 of 90.29 (Base, 133M parameters) and 92.08 (Large, 368M), noting that it uses segment-level boxes while most compared models use word-level boxes, and F1 of 96.56 and 97.46 on CORD, a receipt dataset of 1,000 images with 30 field labels. In the [Hugging Face implementation](https://huggingface.co/docs/transformers/model_doc/layoutlmv3), `LayoutLMv3Processor` can run Tesseract itself (`apply_ocr=True`) to get words and boxes already normalized to 0 to 1000, takes per-word `word_labels`, and feeds `LayoutLMv3ForTokenClassification`.

> **warn:** Forgetting to normalize is a classic bug. Raw pixel coordinates from a 1700 x 2200 scan exceed the 1024-entry position tables and crash with an index error, or, if clipped, silently collapse the lower part of the page onto the same embedding.

> **key:** Layout-aware models add *where* to *what*: each word's box becomes embedding lookups, so a model can learn that a value sits right of its key. Fine-tuning turns those embeddings into per-word BIO labels, scored per entity. Lesson 10 shows OCR-free models that skip the OCR step altogether.

**Quiz:** In LayoutLM's input, why are the coordinates scaled to integers between 0 and 1000?
A. To compress the page image
B. Because BERT's vocabulary has 1000 tokens
C. So the same position means the same relative place on any page size, and the integer can index an embedding table
D. To make the boxes rotation invariant

*Answer:* C. So the same position means the same relative place on any page size, and the integer can index an embedding table. The paper scales coordinates to a virtual 0 to 1,000 range because page sizes vary. The integer values are looked up in learned X and Y tables, so they must be bounded integers.

**Quiz:** A LayoutLM model tags 95% of FUNSD test words correctly, yet its entity F1 is much lower. How can that be?
A. Entity F1 also counts the image patches
B. F1 is computed per sub-word token, which inflates errors
C. Token accuracy ignores the O label
D. A single wrong B or I tag splits or merges an entity, so the span no longer matches and counts as both a miss and a false positive

*Answer:* D. A single wrong B or I tag splits or merges an entity, so the span no longer matches and counts as both a miss and a false positive. Entity scoring needs the type, start and end of a span to match exactly. In the worked example one wrong tag out of eight words took token accuracy to 0.875 but entity F1 to 0.769. Sub-word pieces are excluded with -100, so they are not the cause.

## Lesson 8: Page layout and reading order

Take a two-column newsletter page: a title across the top, two columns of six lines each, a page number at the bottom. Every word is recognized correctly. Now sort the words the obvious way, top to bottom and then left to right, and the text reads: `Members voted to extend the bakery hours The roof repair finished under budget...`. The first line of the left column runs straight into the first line of the right column.

On this fictional page of 80 words that ordering has a word error rate of 0.738 against the true reading order, although no single word is wrong. Every later step (a LayoutLM-style model, a chunker for retrieval, a person reading the output) inherits the scramble. Fixing it takes two jobs: find the page's regions, then order them.

**Layout analysis** finds regions such as paragraphs, titles, tables and figures. Modern systems treat it as object detection over the page image, with the same boxes, IoU and COCO mAP as in the *Object detection and counting* course.

The reference dataset is **DocLayNet** ([Pfitzmann et al. 2022](https://arxiv.org/abs/2206.01062)): 80,863 manually annotated pages from six categories (financial reports, manuals, scientific articles, laws and regulations, patents, government tenders), labeled with 11 classes: Caption, Footnote, Formula, List-item, Page-footer, Page-header, Picture, Section-header, Table, Text and Title. The paper says it does not include receipts, invoices, handwriting or photos of text in the wild. Some 7,059 pages were annotated twice and 1,591 three times, so the paper can measure how well humans agree: mAP@0.5-0.95 of 82 to 83 over all classes.

Why another dataset? Earlier sets such as PubLayNet were built automatically from scientific articles, whose layouts look alike. DocLayNet's authors trained the same Mask R-CNN on each dataset and tested it on the others, scoring only the labels the datasets share (Figure, Section-header, Table, Text). Trained on PubLayNet, it scored 93 mAP on PubLayNet's own test pages but 30 on DocLayNet. Trained on DocLayNet, it scored 78 on DocLayNet and still 59 on PubLayNet. A layout model is only as general as the variety it saw.

On DocLayNet itself the paper's baselines reach 72.4 (Mask R-CNN R50), 73.5 (Mask R-CNN R101), 73.4 (Faster R-CNN R101) and 76.8 (YOLOv5x6) mAP, which the authors put 6 to 10 points below the human agreement.

**Animation: Layout mAP: Mask R-CNN trained on X, tested on Y (DocLayNet paper)**
1. A model trained on PubLayNet's look-alike scientific pages is excellent at home (93 mAP) and poor on varied pages (30).
2. Trained on DocLayNet's six categories, the same architecture scores 78 at home and 59 on PubLayNet: a much smaller drop. Human agreement (all 11 classes, not only the 4 shared ones) is 82 to 83 (lower end shown).

Once regions are known, they must be ordered. The classic rule is **recursive XY-cut**, described in [XYLayoutLM](https://arxiv.org/abs/2203.06947) (which uses it to order OCR tokens) which credits the method to Nagy and Seth (1984); Ha, Haralick and Phillips (1995) applied it to the boxes of connected components.

Project every box onto the y axis: the *projection profile* $H(y)$ counts how many boxes cover height $y$. A *valley* is a stretch where $H(y) = 0$, a horizontal band with no text, and the page is cut there. Each piece is then projected onto the x axis and cut at its empty vertical bands, and so on, alternating directions, until no valleys are left. Reading order is the order of the pieces: top before bottom, left before right. A piece that cannot be cut either way falls back to a simple top-then-left sort.

**Animation: Recursive XY-cut on the two-column page**
1. Four regions, found here from word boxes. Sorting words by top edge alone interleaves the two columns line by line (word error rate 0.738 on this page).
2. Cut 1, horizontal: the y profile is empty below the title (y about 170 px) and above the footer, so the page splits into three bands.
3. Cut 2, vertical inside band 2: the x profile is empty in the gutter (x about 600 px, midway between the two columns), so the band splits into left and right columns.
4. No more valleys. Reading the pieces top to bottom and left to right gives title, left, right, footer: word error rate 0.000 on the same words.

```
def valleys(boxes, axis, min_gap):          # axis 1 = y, 0 = x
    spans = sorted((b[axis], b[axis + 2]) for b in boxes)
    cuts, end = [], None
    for lo, hi in spans:
        if end is not None and lo - end >= min_gap:
            cuts.append((end + lo) / 2)          # middle of an empty band
        end = hi if end is None else max(end, hi)
    return cuts

def xy_cut(words, horizontal=True):           # words: [(text, (x0, y0, x1, y1))]
    for axis in ([1, 0] if horizontal else [0, 1]):
        cuts = valleys([b for _, b in words], axis, 25 if axis == 1 else 40)
        if cuts:
            parts = [[] for _ in range(len(cuts) + 1)]
            for w in words:
                mid = (w[1][axis] + w[1][axis + 2]) / 2
                parts[sum(mid > c for c in cuts)].append(w)
            return [t for p in parts if p for t in xy_cut(p, axis == 0)]
    return [t for t, _ in rows_then_left(words)]  # no valley: plain sort

# two-column page: naive order WER 0.738, xy_cut order WER 0.000
```
*The recursive XY-cut used on the rendered page (rows_then_left groups words whose tops are within 10 px into one row, then sorts each row by x). min_gap values are in pixels at 150 dpi.*

What does an OCR engine do with the same image? Tesseract's default page segmentation (`--psm 3`) runs its own layout analysis, and the [Tesseract manual](https://tesseract-ocr.github.io/tessdoc/Command-Line-Usage.html) demonstrates it on a two-column page. On this lesson's short page it did not: with only six lines per column, psm 3 read straight across the gutter (CER 0.583 against the true order). Making each column about 18 lines long changed that: psm 3 found the columns (CER 0.018), while `--psm 4` (one column of text) and `--psm 6` (one uniform block) still read across them (CER 0.666). Short columns, such as a two-column address block on an invoice, are exactly where engines guess wrong.

**Predict:** Add a short pull quote, `Quote: hours matter`, in a larger font centered over the gutter partway down the 18-line columns. What does recursive XY-cut do now?

*Answer:* It can no longer split the columns. The quote covers the gutter, so the x profile of the middle band has no empty valley, and the quote's lines leave no empty horizontal band through the columns either. The whole middle falls back to the top-then-left sort, and the order is as scrambled as the naive one: word error rate 0.797 for both on this page. Wrapped figures, sidebars and boxes that straddle columns break XY-cut the same way, because it can only cut through bands that are completely empty.

Learned reading order handles such pages. **LayoutReader** ([Wang et al. 2021](https://arxiv.org/abs/2108.11591)) built ReadingBank, 500,000 pages whose reading order comes for free from Word documents: the order of words in the DOCX file, matched to word boxes in the PDF rendered from it. On its test set the left-to-right, top-to-bottom heuristic scored a page-level BLEU (word n-gram overlap with the true order) of 0.6972, and LayoutReader 0.9819.

Production converters combine all of this. The [Docling technical report](https://arxiv.org/abs/2408.09869) describes a pipeline that first takes the PDF's programmatic text with coordinates, runs a layout model derived from RT-DETR and trained on DocLayNet on page images, groups text tokens by the predicted boxes, sends tables to a structure model, and then infers reading order and matches figures with captions. OCR runs only when needed, for scanned pages or text inside images.

After ordering, a little cleanup turns regions into text that later steps can use:

- drop Page-header and Page-footer regions, which repeat on every page and break sentences that continue across pages;
- join a word split by a line-end hyphen (`pay-` + `ment`) when the joined form is a known word;
- keep each region's class and box, so a table or caption is not merged into body text.

The result is the ordered word sequence that LayoutLM-style models (lesson 7) consume. For retrieval, region boundaries make natural chunk boundaries; how to size and overlap chunks belongs to the *Retrieval-augmented generation* course.

> **warn:** A reading-order error looks like a model error. If key-value extraction pairs `Date:` with a number from the next column, check the word order before retraining anything: no recognizer or extractor can recover an order that was scrambled before it.

> **key:** Layout is detection plus ordering. A DocLayNet-style detector names the regions; XY-cut orders them when the page has clean empty bands, and a learned model or a converter like Docling handles pages without them.

**Quiz:** A layout model trained on PubLayNet works well on research papers but poorly on your annual reports. Which result from the DocLayNet paper explains this?
A. Mask R-CNN cannot detect tables
B. Models trained on one dataset's narrow layouts lose much of their mAP on other datasets (93 at home, 30 on DocLayNet)
C. DocLayNet has more classes, so every model scores lower on it
D. Annual reports need OCR first

*Answer:* B. Models trained on one dataset's narrow layouts lose much of their mAP on other datasets (93 at home, 30 on DocLayNet). The cross-dataset table shows a large drop when the test layouts differ from the training layouts. The DocLayNet-trained model drops far less (78 to 59). The class count is not the cause; the variety of training pages is.

**Quiz:** An invoice prints the seller's address (3 lines) on the left and the buyer's (3 lines) on the right. Tesseract's output interleaves them line by line. Which fix does this lesson's evidence support first?
A. Take Tesseract's word boxes (TSV output) and order them with XY-cut, which splits at the empty gutter
B. Switch to `--psm 6` so the page is read as one uniform block
C. Render the page at 600 dpi
D. Fine-tune the recognizer on addresses

*Answer:* A. Take Tesseract's word boxes (TSV output) and order them with XY-cut, which splits at the empty gutter. The words are read correctly; only their order is wrong. Short columns are where psm 3 guessed wrong here, and psm 4 and psm 6 read across columns even on long ones. XY-cut on the word boxes cuts at the empty gutter regardless of how many lines each column has. Resolution and recognizer training do not change the order.

## Lesson 9: Tables: detection, structure recognition and evaluation

The invoice from lesson 2 has a line-item table: Description, Qty, Unit, Amount, three rows of goods. OCR gives you the twelve values and their boxes, but not the fact that `30` is the quantity of parchment rolls and not of oven gloves. That fact lives in the geometry: which row band and which column band a word falls into.

Table extraction is therefore two steps. **Table detection** finds the table on the page (one more layout class, as in lesson 8). **Table structure recognition** recovers its rows, columns, header cells and spanning cells (cells that cover more than one row or column), so every word can be given a (row, column) address.

**PubTables-1M** ([Smock, Pesala and Abraham 2021](https://arxiv.org/abs/2110.00061)) is the large training set for both steps: 947,642 fully annotated tables for structure recognition (52.7% of them complex, with at least one spanning cell) and 575,305 annotated pages for detection, from scientific articles. Its authors train DETR, the set-prediction detector from the *Object detection and counting* course, and release it as [Table Transformer](https://github.com/microsoft/table-transformer).

The trick is to make structure a detection problem. The model detects six object classes: table, table column, table row, table column header, table projected row header (a row that acts as a section label inside the table) and table spanning cell. The paper notes that "the intersection of each pair of table column and table row objects can be considered to form a seventh implicit class, table grid cell".

**Animation: From row and column boxes to a cell grid**
1. A structure model predicts 4 row boxes and 4 column boxes over the table. Each grid cell is the intersection of one row box and one column box: here cell (row 1, Qty) is x 322 to 392, y 196 to 210 in PDF points.
2. Each word goes to the cell that holds most of its box (at least half its area here). The words come from the PDF text layer; on a scan they would come from OCR.
3. Multi-word cells join their words in reading order: row 1 column 0 is `Flour sacks 25 kg`. The result converts line by line to CSV, shown in the code block below.
4. Now suppose the header has a spanning cell `Price` over Unit and Amount. A plain grid puts it in one column only; the spanning-cell class says it covers both, so a CSV writer can label them `Price Unit` and `Price Amount`.

```
def inter(a, b):   # boxes are (x0, y0, x1, y1)
    return (max(a[0], b[0]), max(a[1], b[1]), min(a[2], b[2]), min(a[3], b[3]))
def area(r):
    return max(0, r[2] - r[0]) * max(0, r[3] - r[1])

grid = [[inter(r, c) for c in cols] for r in rows]       # predicted row and column boxes
table = [[[] for _ in cols] for _ in rows]
for text, box in words:                                   # words in reading order
    share, i, j = max((area(inter(box, cell)) / area(box), i, j)
                      for i, row in enumerate(grid) for j, cell in enumerate(row))
    if share >= 0.5:
        table[i][j].append(text)
for row in table:
    print(",".join(" ".join(cell) for cell in row))

# Description,Qty,Unit,Amount
# Flour sacks 25 kg,12,18.50,222.00
# Parchment rolls,30,4.25,127.50
# Oven gloves,4,9.90,39.60
```
*Grid by intersection, run on the fictional invoice's text-layer words (from pdftotext -bbox) with hand-placed row and column boxes standing in for a model's predictions. The output is real.*

When the PDF is born-digital, you may not need a model at all. [pdfplumber](https://github.com/jsvine/pdfplumber)'s table finder borrows from Anssi Nurminen's thesis and Tabula: find lines that are drawn on the page or implied by word alignment, merge near-duplicates, intersect them, take the smallest rectangles whose corners are intersections as cells, and group touching cells into tables. Its `lines` strategy uses drawn rules and rectangle edges; its `text` strategy infers column borders from where words' left, right or center edges line up, and row borders from word tops. Ruled tables come out cleanly; borderless tables with ragged columns are where the `text` strategy guesses and a learned model earns its cost.

The Docling pipeline from lesson 8 does both: TableFormer, a transformer model for table structure, predicts the structure from an image crop, and its predictions "are matched back to the PDF cells", so the text itself still comes from the text layer instead of being read again.

**Predict:** The word `127.50` sits in row 2 but a predicted row box is a few points too short, so only 40% of the word's box falls inside the row 2 cell and 35% inside row 3. With the rule above (most overlap, at least half), where does `127.50` go?

*Answer:* Nowhere. Its best cell holds only 40% of its box, below the 0.5 threshold, so the word is dropped and the Amount for parchment rolls comes out empty. Lowering the threshold would assign it to row 2 (the larger share). Table Transformer's post-processing avoids such gaps by dilating boxes: for each pair of adjacent rows and adjacent columns it expands their boundaries "until they meet halfway", so every point of the table belongs to some row and column.

How good is a predicted table? Counting exactly matching tables is too harsh, and checking cell texts as a bag ignores where they sit. **GriTS** (grid table similarity, [Smock, Pesala and Abraham 2022](https://arxiv.org/abs/2203.12555)) compares the two tables as 2D grids. It finds the most similar substructures of the true grid A and the predicted grid B, a polynomial-time method for a relaxed version of a 2D matching problem known to be NP-hard, and scores them like an F-score:

$$
\mathrm{GriTS}_f(A, B) = \frac{2 \sum_{i,j} f(\tilde{A}_{i,j}, \tilde{B}_{i,j})}{|A| + |B|}
$$
*Sum the similarity f over aligned cell pairs, double it, divide by the total number of cells in both grids. f is IoU of cell boxes (GriTS-Loc), normalized longest common subsequence of cell texts (GriTS-Con), or IoU of each cell's row and column span (GriTS-Top).*

Worked case: the true table and the prediction both have 4 x 4 = 16 cells and align cell for cell, and every cell text matches except one, where the prediction reads `127.5` for `127.50`. The [reference implementation](https://github.com/microsoft/table-transformer/blob/main/src/grits.py) normalizes the longest common subsequence as 2 x LCS / (length a + length b): 2 x 5 / (5 + 6) = 0.909 for that cell, so GriTS-Con = 2 x (15 + 0.909) / (16 + 16) = 0.994. A missing row would instead remove 4 cells from the prediction: up to 2 x 12 / (16 + 12) = 0.857, even if every remaining cell were perfect.

> **warn:** Tesseract's own docs say it has a problem recognizing data from tables without custom segmentation. Running page OCR over a table and splitting lines on spaces breaks the moment a cell holds two words (`Flour sacks 25 kg`) or a cell is empty. Get the grid first, then fill it.

> **key:** Tables are rows times columns. Detect rows, columns, headers and spanning cells as objects, intersect rows with columns to get cells, assign words by box overlap, and score the result with a grid-aware metric such as GriTS.

**Quiz:** A structure model finds all columns of a 5 x 4 table correctly but misses the boundary between rows 3 and 4, merging them. What happens to the extracted CSV?
A. Nothing: words are assigned by column, so rows do not matter
B. The table is dropped entirely
C. Rows 3 and 4 become one row whose cells each join two values, such as `30 4`
D. GriTS ignores row errors because it compares cell texts

*Answer:* C. Rows 3 and 4 become one row whose cells each join two values, such as `30 4`. Each grid cell is a row box intersected with a column box. One merged row box means one cell per column covering both rows, so both rows' words land in it and are joined. GriTS sees this: the predicted grid has fewer cells and wrong contents, so its score falls.

**Quiz:** You must extract line items from 50,000 born-digital supplier invoices that all draw ruled tables. What is the cheapest approach that fits this lesson?
A. Render every page and run Table Transformer with OCR
B. Ask a VLM to write each table as markdown
C. Run Tesseract with `--psm 6` and split on spaces
D. Use the PDF text layer with a line-based table finder such as pdfplumber's `lines` strategy, and keep a learned model for pages where it fails

*Answer:* D. Use the PDF text layer with a line-based table finder such as pdfplumber's `lines` strategy, and keep a learned model for pages where it fails. Ruled, born-digital tables give drawn lines and exact word boxes, which a rule-based finder turns into cells with no recognition at all. Keep the learned model and OCR for scans and borderless tables.

## Lesson 10: OCR 2.0: vision-language models that read whole pages

The pipeline so far has many parts: route the page, binarize, detect, recognize, order, find tables. A newer family of models replaces most of them with one call: give a page image, get back the page as text, often as markdown with tables and LaTeX math, in reading order. The GOT paper calls this "OCR-2.0".

The idea started with OCR-free models trained for one task at a time, and the first of them, Donut, is the place to begin.

**Donut** (document understanding transformer, [Kim et al. 2021](https://arxiv.org/abs/2111.15664)) drops the OCR engine entirely. A Swin Transformer encoder reads the image (2560 x 1920 input in the paper). Swin stands for shifted windows: attention runs only inside small local windows that shift between layers, so information still crosses window borders while the cost grows roughly linearly with image size instead of quadratically. A BART-style decoder generates the output one token at a time, each conditioned on the image features and the tokens so far; BART is an encoder-decoder transformer pre-trained to rebuild corrupted text. Pre-training teaches it to *read*: output all page text in reading order, a pseudo-OCR task, on IIT-CDIP plus synthetic pages from their SynthDoG (synthetic document generator).

Fine-tuning teaches it to *understand*: emit a token sequence such as `[START total]125.00[END total]` that converts one-to-one into JSON. If the structure is malformed, for example a START without its END, that field is treated as lost.

**Animation: OCR-based versus OCR-free document models**
1. OCR-based: an external engine produces words and boxes; LayoutLM labels each token (for example as the start of a 'total' entity), and simple code assembles fields.
2. OCR-free: Donut maps pixels straight to a token sequence that parses into JSON. No OCR cost or OCR error propagation, but no word boxes to show where an answer came from.

**Nougat** ([Blecher et al. 2023](https://arxiv.org/abs/2308.13418)) builds on the Donut architecture (a Swin encoder, an mBART decoder, the multilingual version of BART) and trains it to turn academic PDF pages into a lightweight markup with headings, LaTeX inline and display math and LaTeX tables. Pages are rendered at 96 dpi to an 896 x 672 input; the base model has 350M parameters and a small one 250M, and decoding is greedy.

**GOT** ([Wei et al. 2024](https://arxiv.org/abs/2409.01704)) widens the target: plain text, math and molecular formulas, tables, charts, sheet music and simple geometric shapes, in one 580M-parameter model. A VitDet encoder of about 80M parameters compresses a 1024 x 1024 image into 256 tokens, and a Qwen decoder of 500M parameters with an 8K-token context writes plain or formatted output (markdown, TikZ, SMILES, Kern). A prompt can also name a box or a color to read only one region of the page.

**olmOCR** ([Poznanski et al. 2025](https://arxiv.org/abs/2502.18443)) fine-tunes a general VLM, Qwen2-VL-7B-Instruct, on olmOCR-mix-0225: 260,000 pages from over 100,000 PDFs, with GPT-4o as the teacher that wrote the training targets. Its key idea is **document anchoring**, the routing idea of lesson 2 inside the prompt. When a PDF has a text layer, olmOCR extracts text blocks and images with their coordinates using pypdf and puts them in the prompt next to the page image (rendered to at most 1024 pixels on the longest side). A typical prompt spends about 1,000 tokens on the image and 1,800 on the anchor text, with the anchor capped at 6,000 characters.

The paper reports that prompting with the image alone made models complete unfinished sentences or invent text when the image was ambiguous, and that anchored prompts gave significantly fewer hallucinations. How a VLM turns an image into those 1,000 tokens is the subject of the *Vision-language models for reading images* course.

**Animation: Cost per million pages, as estimated in the olmOCR paper**
1. General VLM APIs: 12,480 USD per million pages for GPT-4o, half that in batch mode. These are the paper's estimates at its stated prices, not current list prices.
2. Cheaper APIs: Mistral OCR 1,000 USD, Gemini Flash 2 at 499 (API) and 249 (batch).
3. olmOCR on a rented L40S GPU (0.79 USD an hour in the paper's estimate): 176 USD per million pages, including a measured 12% retry rate. Tesseract on the sparse invoice page of lesson 2 took about 0.3 s on one CPU thread.

Generative OCR fails differently from the CTC pipeline. A CTC recognizer emits at most one symbol per frame of a crop it was given; a page-level decoder writes freely until it decides to stop. Four failure modes follow:

- **Repetition loops.** Nougat's authors saw the model "degenerate into repeating the same sentence over and over again" on 1.5% of test pages, more on out-of-domain documents; olmOCR calls endless repetition its most common failure.
- **Skipped content.** Lines, rows or numbers silently left out. Nougat's authors note that, because each page is read alone, numbers in bibliographies and section titles are "sometimes" "skipped or hallucinated".
- **Invented text.** Plausible words on unreadable regions, as olmOCR saw with image-only prompts.
- **No word boxes and no calibrated confidences.** The output is text, so by default there is nothing to highlight on the page and no per-word score to threshold, unlike Tesseract's TSV or a LayoutLM token label. Token probabilities exist, but they are not calibrated like a recognizer's score, and only some models can be asked for coordinates.

**Predict:** olmOCR decodes at temperature 0.1 (temperature rescales the scores before sampling; near 0 the top token is almost always chosen) and finds that some pages loop forever. Would you raise or lower the temperature to reduce repetition?

*Answer:* Raise it. The olmOCR paper reports that increasing the generation temperature from 0.1 to 0.8 reduces the likelihood of repetitions. Near-greedy decoding can get stuck in a loop where the most probable next token always continues the repeated phrase; sampling with more randomness can escape it, at the cost of occasional random substitutions, which is why olmOCR pairs it with validation and retries. olmOCR also catches loops after the fact: a looping output exceeds the context length or fails to validate against its JSON output schema, and the page is retried a few times, falling back to plain PDF text extraction. A repetition penalty, or blocking repeated n-grams, is the other standard fix. Nougat detects loops from the variance of the top logit over a sliding window of 15 tokens, and trained with random token replacement, cutting failed out-of-domain conversions 32%.

```
def repeated_ngram_share(text, n=4):
    w = text.split()
    grams = [tuple(w[i:i + n]) for i in range(len(w) - n + 1)]
    return 0.0 if not grams else 1 - len(set(grams)) / len(grams)

def disagreement(vlm_text, ocr_text):    # edit distance / OCR length
    return lev(vlm_text, ocr_text) / max(1, len(ocr_text))

# reference: a Tesseract pass over the same invoice footer
#           repeated 4-grams  disagreement  length ratio
# good             0.00           0.00          1.00
# loop             0.43           0.59          1.39
# invented         0.00           0.33          1.33
# skipped          0.00           0.19          0.81
```
*Two cheap guardrails, run on four hand-made VLM outputs for the fictional invoice footer (lev is the edit distance from lesson 6). Repetition shows in the n-gram share; invented and skipped text only show against an independent reading.*

These checks turn a VLM into one stage of the routed pipeline instead of a black box:

1. Compare against an independent reading: the text layer when there is one (exact), else a fast OCR pass. High disagreement or a length ratio far from 1 marks the page for review or a second model.
2. Detect loops directly (repeated n-grams, output hitting the token limit) and retry with a higher temperature.
3. Validate the structure: the output must parse (JSON, markdown table with equal column counts), and extracted fields must pass the checks of lesson 12.
4. Keep boxes where you need them. If users must see where a value came from, prefer a pipeline with word boxes, or match the VLM's strings back to OCR or text-layer words.

Page images can also be retrieved without any text at all: ColPali embeds page images for search, covered in the *Late interaction: ColBERT, PLAID, MUVERA and ColPali* course.

> **warn:** A fluent markdown page is not evidence of a correct one. Generative OCR's errors are well-formed: a skipped table row or an invented sentence reads perfectly. Only a comparison with an independent source, or validation against the document's own arithmetic, finds them.

> **key:** Page-level VLMs (Donut, Nougat, GOT, olmOCR) read layout, tables and math in one pass and are cheap enough to run at scale, but they loop, skip and invent. Anchor them with the text layer when you have it, and check their output against something they did not write.

**Quiz:** A team must extract fields from millions of scanned forms in a language their OCR engine handles poorly, and they do not need word-level boxes. Which approach does the Donut paper argue for?
A. An OCR-free model trained end to end, possibly pre-trained on synthetic pages in that language
B. LayoutLM with the existing OCR engine, since OCR errors do not matter
C. Tesseract with --psm 11
D. Rules over the OCR text

*Answer:* A. An OCR-free model trained end to end, possibly pre-trained on synthetic pages in that language. Donut's motivation lists OCR cost, inflexibility of OCR across languages and document types, and OCR error propagation. Its SynthDoG generator exists precisely to pre-train in new languages and domains.

**Quiz:** A VLM converts 10,000 scanned pages to markdown. You have no text layer, only a fast Tesseract pass. Which check would catch a page where the VLM silently dropped two table rows?
A. Comparing the VLM output length and edit distance with the Tesseract output for the same page
B. Checking that the markdown parses
C. Lowering the decoding temperature
D. Counting repeated 4-grams

*Answer:* A. Comparing the VLM output length and edit distance with the Tesseract output for the same page. Dropped rows leave well-formed markdown and no repetition, so parsing and n-gram checks pass. Against an independent OCR pass the output is shorter and differs, as the skipped example showed (length ratio 0.81, disagreement 0.19). Lowering temperature, if anything, makes loops more likely.

## Lesson 11: Judging answers on documents with ANLS

Document visual question answering asks a question about a page image, such as 'What is the total?'. **DocVQA** ([Mathew et al. 2020](https://arxiv.org/abs/2007.00398)) has 50,000 questions on more than 12,000 document images. Human performance on it is 94.36 percent accuracy. The authors find the answer is a substring of the serialized OCR text for more than 85 percent of questions (a stricter token subsequence for about 76 percent), so reading quality matters a lot.

Exact-match accuracy gives zero credit for `Ana Si1va` against `Ana Silva`, even though the model found the right answer and only one glyph was misread. DocVQA therefore uses **ANLS**, Average Normalized Levenshtein Similarity, introduced for scene-text visual question answering (VQA) by [Biten et al. 2019](https://arxiv.org/abs/1905.13648). For each question take the best similarity over its ground-truth answers, and average over questions:

$$
\mathrm{ANLS} = \frac{1}{N}\sum_{i=1}^{N} \max_j \, s(a_{ij}, o_i), \qquad s = \begin{cases} 1 - \mathrm{NL}(a_{ij}, o_i) & \mathrm{NL} < \tau \\ 0 & \mathrm{NL} \ge \tau \end{cases}
$$
*Score each ground-truth answer as 1 minus NL, or 0 when NL reaches tau = 0.5; keep the best and average over the N questions. NL is the edit distance divided by the longer string's length (in common implementations).*

**Animation: Per-answer score as a function of normalized distance**
1. Below tau the score falls off linearly with the distance. At or above tau it drops to 0: Biten et al. reason that getting more than half the answer wrong means the model picked the wrong text.
2. With tau = 1 there is no cliff, and a completely wrong answer of similar length could still earn partial credit. The threshold stops that.

Worked example with three questions (strings compared in lowercase here):

1. Ground truth `125.00`, prediction `125.00`: distance 0, score 1.
2. Ground truths `Ana Silva` or `A. Silva`, prediction `Ana Si1va`: against `Ana Silva` the distance is 1 over 9 characters, NL = 0.111, score 0.889; against `A. Silva` NL = 3/9 = 0.333, score 0.667. Take the max: 0.889.
3. Ground truth `2024-03-05`, prediction `March 5`: distance 9 over 10 characters, NL = 0.9, which is at least 0.5, so the score is 0.

**Animation: Exact match versus ANLS on the three answers**
1. Exact match: only Q1 counts, so accuracy = 1/3 = 0.333.
2. ANLS: Q2 earns 0.889 for a one-character OCR slip, Q3 still earns 0. Mean = (1 + 0.889 + 0) / 3 = 0.630.

**Predict:** Q3's prediction 'March 5' may be the same date as '2024-03-05'. Does ANLS give it any credit?

*Answer:* No. ANLS is purely string-based: NL = 0.9 is past the threshold, so the score is 0. ANLS forgives small reading errors, not paraphrases or reformatting. A generative model that rephrases or reformats an answer is penalized even when it is semantically right.

> **key:** ANLS = average over questions of the best (1 minus normalized edit distance) against any ground truth, zeroed when the distance reaches 0.5. It rewards nearly right reading, not semantic equivalence.

> **warn:** ANLS cannot tell a harmless typo from a costly one: `42.50` predicted as `42.5` scores 0.8, the same as many genuine digit errors of similar size. For money and IDs, add field-level exact match after normalization.

**Quiz:** Ground truth '42.50', prediction '42.5'. What does this answer contribute to ANLS with tau = 0.5?
A. 0, because it is not an exact match
B. 0.5
C. 1, because the numbers are equal
D. 0.8

*Answer:* D. 0.8. One deletion over the longer length of 5 gives NL = 0.2, which is below 0.5, so the score is 1 - 0.2 = 0.8.

**Quiz:** Why does ANLS include the threshold tau instead of always scoring 1 - NL?
A. To make the metric faster to compute
B. So that an answer that is mostly wrong text earns nothing instead of partial credit
C. To handle multiple ground-truth answers
D. To ignore case differences

*Answer:* B. So that an answer that is mostly wrong text earns nothing instead of partial credit. Biten et al. argue that an answer more than half wrong is likely the wrong text chosen from the image, not a misread of the right text. Without the cut, random strings of the right length would collect partial credit.

## Lesson 12: Lab: extract invoice fields and catch OCR errors with validation

The last step of a document pipeline turns OCR text into fields such as invoice number, date, subtotal, tax and total, and decides whether to trust them. This lab builds that step twice, once with layout rules and once with a local large language model (LLM), feeds both the same OCR text with injected errors, and measures what the document's own arithmetic catches.

The data is 30 fictional invoices generated by a script: 2 to 4 line items, an 8% tax, three date styles (`2026-03-14`, `14/03/2026`, `March 14, 2026`), three names for the total line, and in a third of them (10 of 30) the total's value printed on the line after its label, as a column-wise reading order produces. Every field's true value is known, so scoring needs no annotator.

Errors are injected the way OCR makes them. With probability p, each dot and each digit except 4 and 9 is replaced by a look-alike: 0 to O, 1 to l, 5 to S, 8 to B, 6 to b, 2 to Z, and `.` to `,`. Two more confusions turn a digit into another digit, 7 to 1 and 3 to 8. Letter-for-digit errors can be undone by a parser that knows a field is numeric; digit-for-digit errors cannot, because the result is a valid number.

The three levels are p = 0, 0.05 and 0.15. One invoice at p = 0.15:

```
Juniper Lane Textiles
INVOICE
Invoice no: KP-2O728
Date: April 16, 2026
Bill to: Pinecrest School
Description Qty Unit Amount
Desk lamps 30 35.55 106b,50
Wood screws 30 22.33 b69.90
Hinges 16 47.87 765.92
Subtotal 2502.32
Tax B% 2O0,19
Amount payable 2702.51
Payment within 3O days.
```
*Invoice 4 of 30 after injection at p = 0.15. `106b,50` and `b69.90` are repairable letter swaps; `Tax B%` has lost its 8 to a B; the invoice number's `2O728` has a letter O for a zero.*

**Extractor A, rules.** Anchor on the labels: a line starting with `Invoice no:`, `Date:`, `Subtotal`, `Tax`, or one of the total names. Take the last number-like token on that line, or on the next line when the label's line has none, which handles the split total. Inside numeric tokens, map O and o to 0, l and I to 1, S to 5, B to 8, b to 6, Z to 2 and a comma to a dot. Parse the date with the three known formats. Line-item amounts are the last number on each line between the header and `Subtotal`.

**Extractor B, an LLM.** Send the OCR text to qwen3:8b on a local Ollama server with a JSON schema in the request's `format` field, temperature 0 and thinking off, one request at a time. The prompt names the fields, warns about four of the confusions (O, l, S and B for 0, 1, 5 and 8, and commas for dots; it does not mention b for 6 or Z for 2, which the rules do repair), asks for an ISO date and says to copy numbers, never compute them. How the schema constrains decoding is the subject of the *LLM prompting and structured output* course.

```
def validate(o):
    errs = []
    lines = sum(float(a) for a in o["amounts"])
    if abs(lines - float(o["subtotal"])) > 0.005:
        errs.append("lines != subtotal")
    if abs(float(o["subtotal"]) + float(o["tax"]) - float(o["total"])) > 0.005:
        errs.append("subtotal + tax != total")
    if abs(round(float(o["subtotal"]) * 0.08, 2) - float(o["tax"])) > 0.011:
        errs.append("tax != 8%")
    if not re.fullmatch(r"\d{4}-\d{2}-\d{2}", o["date"]) or parse_date(o["date"]) is None:
        errs.append("date not a valid YYYY-MM-DD")
    if not re.fullmatch(r"[A-Z]{2}-\d{5}", o["invoice_no"]):
        errs.append("invoice_no format")
    return errs          # empty list: accept automatically
```
*Field-level validation used for both extractors (non-numeric values are caught as errors too, omitted here). It never looks at the image or the OCR text: it only checks that the extracted values agree with each other and with their formats.*

**Predict:** The first LLM prompt said only: amounts = the Amount column of each line item. On clean text (p = 0), every subtotal, tax and total was right, yet only 16 of 30 invoices came out fully correct. What do you think went wrong, and did validation notice?

*Answer:* On the other 14 it also put the subtotal, tax and total into the line-item list. Validation flagged all 14: the lines no longer summed to the subtotal. It also exposed a second problem: two dates printed `01/07/2026` and `10/04/2026`, meant day first, came back as January 7 and October 4. A swapped date is still a valid date, so those errors passed the date check; the two invoices were flagged only for their amounts. Adding two sentences to the prompt (only line items go in amounts; slashed dates are day first, always output YYYY-MM-DD) fixed both. A middle version that said only "dates are printed day first" made the model answer in DD/MM/YYYY: rerun the test set after every prompt edit.

**Animation: Field exact match (5 fields x 30 invoices), measured here**
1. Rules: perfect on clean text, 0.947 and 0.820 as errors grow. The letter-to-digit map repairs most swaps; digit-to-digit swaps get through.
2. The LLM with the final prompt: 1.000, 0.913 and 0.673. On text this regular, a few lines of rules written for this one invoice generator match or beat an 8B model whose prompt named fewer confusions than the rules repair; the LLM took about 2.9 s per invoice here.

Now the part that matters in production: of the invoices with at least one wrong field or line amount, how many did validation flag?

- Rules: 11 of 13 at p = 0.05, 22 of 23 at p = 0.15.
- LLM, final prompt: all 30 invoices correct at p = 0, so nothing to flag; 11 of 15 at p = 0.05, 28 of 30 at p = 0.15.

No correct invoice was ever flagged (0 false alarms in any of the six runs: two extractors at three error levels). The misses are instructive. For the rules, every wrong invoice that passed had a digit-for-digit error in the invoice number, such as `OM-22770` printed as `OM-22170`: the format is valid and nothing else on the page depends on it. The LLM's misses also included wrong repairs of the two letter swaps its prompt never named: `BF-4730Z` became `BF-47300` (Z stands for 2), `JL-3b983` became `JL-38983` (b stands for 6), and the year `Z02b` became 2020, a valid date. A wrong amount, by contrast, almost always breaks a sum.

> **warn:** Validation only catches errors that break a relation. Fields with no internal check (invoice numbers, names, dates written ambiguously) pass silently when wrong. Give them one: a check digit if the issuer uses one, a lookup against your purchase orders, or human review.

Turning this into a pipeline:

1. Accept a document automatically only when every check passes.
2. Route flagged documents to a person, showing the failed check and, if you have boxes, where on the page each value came from.
3. Report **field exact match** and the **share sent to review** next to CER. CER tells you how well the page was read; the other two tell you what the business gets.

A learned extractor replaces Extractor A when layouts vary too much for rules. The natural next step is to fine-tune LayoutLMv3 on FUNSD with the BIO labels of lesson 7 and score entity F1; that needs the model weights and the dataset downloaded, so it is shown as code only, and the validation above applies unchanged to its output. Check the licence first: the released LayoutLMv3 weights are non-commercial (CC BY-NC-SA 4.0), so for a product use a permissively licensed model such as the original LayoutLM or Donut (both MIT), or pre-train your own.

```
# not run here: needs microsoft/layoutlmv3-base weights and the FUNSD data
from transformers import LayoutLMv3Processor, LayoutLMv3ForTokenClassification

labels = ["O", "B-HEADER", "I-HEADER", "B-QUESTION", "I-QUESTION", "B-ANSWER", "I-ANSWER"]
processor = LayoutLMv3Processor.from_pretrained("microsoft/layoutlmv3-base", apply_ocr=False)
model = LayoutLMv3ForTokenClassification.from_pretrained(
    "microsoft/layoutlmv3-base", num_labels=len(labels))

# words, boxes (0-1000) and word_labels come from FUNSD's annotations;
# the tokenizer labels only the first sub-word of each word and pads with -100
enc = processor(image, words, boxes=boxes, word_labels=word_labels,
                truncation=True, padding="max_length", return_tensors="pt")
loss = model(**enc).loss          # cross-entropy over the labeled tokens
# train with an optimizer as usual, then decode argmax tags per word
# and score spans with seqeval: classification_report(true_tags, pred_tags)
```
*The LayoutLMv3 token-classification setup from the Hugging Face docs (processor with apply_ocr=False because FUNSD supplies words and boxes). Shown as code only, not executed.*

> **key:** Read, extract, then check. A document's own relations (lines sum to the subtotal, subtotal plus tax is the total, dates are valid in the expected format) catch most OCR and extraction errors at no cost, including the extractor's own misunderstandings. Fields without a relation need an outside check or a person.

**Quiz:** Your validator passes an invoice whose total was read as `4370.08` instead of `4370.68`. Which check could have caught it, and why did it not?
A. The date check, because a wrong total shifts the date
B. The invoice number format check
C. subtotal + tax = total; it passes only if the subtotal or tax was misread in a matching way, so check those fields too
D. None: arithmetic checks cannot catch wrong totals

*Answer:* C. subtotal + tax = total; it passes only if the subtotal or tax was misread in a matching way, so check those fields too. A misread total breaks subtotal + tax = total unless another field was misread so that the equation still holds, which is rare but possible. Here that is the only check that involves the total. The format checks never look at amounts.

**Quiz:** At p = 0.15 the rules extractor gets most fields right, but only 7 of 30 invoices are fully correct. Which number should decide whether to automate approval?
A. CER of the OCR text
B. The share of invoices that pass validation and are fully correct, together with how many wrong ones slip through unflagged
C. Field exact match alone
D. The LLM's latency per invoice

*Answer:* B. The share of invoices that pass validation and are fully correct, together with how many wrong ones slip through unflagged. Approval is per invoice, so one wrong field makes the invoice wrong. What matters is how many invoices are accepted automatically and how many of those are wrong; field exact match averages that away and CER measures reading, not extraction.

## Sources

- [Zhou et al. 2017, EAST: An Efficient and Accurate Scene Text Detector](https://arxiv.org/abs/1704.03155)
- [Liao et al. 2019, Real-time Scene Text Detection with Differentiable Binarization](https://arxiv.org/abs/1911.08947)
- [Shi et al. 2015, CRNN: end-to-end trainable network for image-based sequence recognition](https://arxiv.org/abs/1507.05717)
- [Graves et al. 2006, Connectionist Temporal Classification (ICML)](https://www.cs.toronto.edu/~graves/icml_2006.pdf)
- [Tesseract docs: Improving the quality of the output (page segmentation modes)](https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html)
- [Tesseract docs: Neural nets in Tesseract 4.00 (LSTM line recognizer)](https://tesseract-ocr.github.io/tessdoc/tess4/NeuralNetsInTesseract4.00.html)
- [Xu et al. 2019, LayoutLM: Pre-training of Text and Layout for Document Image Understanding](https://arxiv.org/abs/1912.13318)
- [Huang et al. 2022, LayoutLMv3: Pre-training for Document AI with Unified Text and Image Masking](https://arxiv.org/abs/2204.08387)
- [Kim et al. 2021, OCR-free Document Understanding Transformer (Donut)](https://arxiv.org/abs/2111.15664)
- [Mathew et al. 2020, DocVQA: A Dataset for VQA on Document Images](https://arxiv.org/abs/2007.00398)
- [Biten et al. 2019, Scene Text Visual Question Answering (defines ANLS)](https://arxiv.org/abs/1905.13648)
- [Hugging Face evaluate: CER metric card](https://huggingface.co/spaces/evaluate-metric/cer)
- [Poznanski et al. 2025, olmOCR: Unlocking Trillions of Tokens in PDFs with Vision Language Models](https://arxiv.org/abs/2502.18443)
- [Li et al. 2021, TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models](https://arxiv.org/abs/2109.10282)
- [Bautista and Atienza 2022, Scene Text Recognition with Permuted Autoregressive Sequence Models (PARSeq)](https://arxiv.org/abs/2207.06966)
- [Pfitzmann et al. 2022, DocLayNet: A Large Human-Annotated Dataset for Document-Layout Analysis](https://arxiv.org/abs/2206.01062)
- [Smock, Pesala and Abraham 2021, PubTables-1M: Towards comprehensive table extraction from unstructured documents](https://arxiv.org/abs/2110.00061)
- [Smock, Pesala and Abraham 2022, GriTS: Grid table similarity metric for table structure recognition](https://arxiv.org/abs/2203.12555)
- [Auer et al. 2024, Docling Technical Report](https://arxiv.org/abs/2408.09869)
- [Blecher et al. 2023, Nougat: Neural Optical Understanding for Academic Documents](https://arxiv.org/abs/2308.13418)
- [Wei et al. 2024, General OCR Theory: Towards OCR-2.0 via a Unified End-to-end Model (GOT)](https://arxiv.org/abs/2409.01704)
- [Jaume, Ekenel and Thiran 2019, FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents](https://arxiv.org/abs/1905.13538)
- [Karatzas et al. 2015, ICDAR 2015 Competition on Robust Reading](https://rrc.cvc.uab.es/files/Robust-Reading-Competition-Karatzas.pdf)
- [Smith 2007, An Overview of the Tesseract OCR Engine](https://research.google.com/pubs/archive/33418.pdf)
