# Object detection and counting

How detectors find and count objects: anchors, FPN and RoIAlign, focal loss and label assignment, NMS, DETR and NMS-free heads, COCO AP and TIDE, tiling, density maps, tracking and open-vocabulary detection.

Applied AI · Core · 13 lessons · about 195 minutes · https://devdump.katkode.com/courses/object-detection-counting

Why it matters: Detectors are deep nets trained with standard practice.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md)

## What you will learn

- Compute IoU and generalized IoU between boxes and explain why fixed pixel errors hurt small objects most
- Explain how anchors, FPN levels, RoIAlign and anchor-free heads with adaptive label assignment produce candidate boxes
- Compute focal loss and explain why it lets a dense detector train on 100,000 mostly background locations
- Run greedy NMS and Soft-NMS by hand and explain how DETR and NMS-free one-to-one heads avoid duplicates
- Compute precision, recall and COCO AP, read a COCOeval summary, and sort errors into TIDE's six types
- Detect and count small objects in large images with tiled inference and correct merging at tile borders
- Choose between counting by detection, density maps, tracking with line crossings and open-vocabulary detection
- Track objects with SORT and ByteTrack, tune track lifecycle settings, and score them with MOTA, IDF1 and HOTA

## Lesson 1: What a detector outputs, and how two boxes are compared

An image classifier answers one question: which class best describes this image. Many real tasks need more. A shelf-auditing camera needs to know *where* each product is, and a wildlife survey needs to know *how many* animals are in a photo.

**Object detection** returns, for every instance of a known class, a **bounding box** (an axis-aligned rectangle), a **class label**, and a **confidence score** between 0 and 1. The output is a *set* whose size changes from image to image: zero cats, one cat, or forty.

Boxes come in a few coordinate conventions, and mixing them up is a classic bug:

- **xyxy**: top-left corner $(x_1,y_1)$ and bottom-right corner $(x_2,y_2)$ in pixels.
- **xywh**: center $(x,y)$ plus width and height, as Ultralytics uses it (COCO uses the same name for the top-left corner plus width and height).
- **normalized xywh**: the same, divided by image width and height so every number is in $[0,1]$. This is the format of the label files used by Ultralytics, a popular open-source library for training and running YOLO detectors (YOLO itself is covered in lesson 2).

In this course boxes are written as xyxy in pixels.

Here is the toy example used in every lesson. An image contains **two cats**, with ground-truth boxes (the correct boxes, drawn by a human labeler) G1 = (10, 10, 50, 50) and G2 = (60, 20, 100, 60). A detector outputs **five** candidate boxes, sorted by score:

- B1 = (12, 12, 52, 52), score 0.95, sits on cat 1
- B2 = (8, 14, 48, 54), score 0.80, a second guess for cat 1
- B3 = (30, 30, 70, 70), score 0.75, straddles the gap between the cats
- B4 = (62, 18, 98, 62), score 0.70, sits on cat 2
- B5 = (75, 25, 115, 65), score 0.40, a badly shifted guess for cat 2

Five boxes for two objects: the detector's raw output is redundant and partly wrong. The rest of the course is about cleaning, scoring and counting it.

$$
\mathrm{IoU}(A,B)=\frac{|A\cap B|}{|A\cup B|}=\frac{|A\cap B|}{|A|+|B|-|A\cap B|}
$$
*Intersection over Union: overlap area divided by the area covered by either box. 1 means identical boxes, 0 means no overlap.*

Worked example, B1 versus B2. The intersection spans x from 12 to 48 (36 px) and y from 14 to 52 (38 px), so it has area $36 \times 38 = 1368$. Each box is $40 \times 40 = 1600$. The union is $1600 + 1600 - 1368 = 1832$, so $\mathrm{IoU} = 1368 / 1832 = 0.747$.

IoU is the single number that every later step uses: non-maximum suppression (NMS, the duplicate filter of lesson 5) uses it to find duplicates, evaluation uses it to decide whether a box hit an object (usually when IoU is at least 0.5), and trackers use it to link boxes across frames.

**Animation: Pairwise IoU of the five predicted boxes**
1. Every pair of predicted boxes, compared with IoU (rounded to 2 decimals). The diagonal is 1 because each box overlaps itself perfectly.
2. B1 and B2 overlap with IoU 0.75. They are two guesses for the same cat, a duplicate the detector should remove before anyone counts cats.
3. B4 and B5 only reach 0.36, even though both aim at cat 2. B5 is shifted so far that it no longer looks like a duplicate by IoU alone.
4. B3 overlaps everything a little (at most 0.18). Low IoU with all others means no rule based on overlap will flag it; only its score or the ground truth can expose it.

**Animation: The same 4 px error costs small boxes far more IoU**
1. Slide a square box of side w sideways by d pixels: the overlap is (w - d) x w and the union is w x (w + d), so IoU = (w - d) / (w + d). At a 4 px shift a 40 px box keeps IoU 0.82.
2. The same 4 px shift drops a 10 px box to IoU 0.43, below the usual 0.5 hit threshold, while a 160 px box keeps 0.95. This is why small objects score worst.
3. Drag the slider: the larger the box, the flatter its curve. IoU is relative to box size, so a fixed pixel error is a much larger relative error on a tiny object.

> **warn:** IoU is not a distance in pixels. Two boxes can be 3 px apart at every edge and still have IoU below 0.5 if they are small. When a detector does well on large objects and badly on small ones, this is often why.

> **key:** A detector outputs a variable-size set of (box, class, score) triples, and IoU between boxes is the measure every later stage builds on.

**Quiz:** Box A = (0, 0, 10, 10) and box B = (5, 0, 15, 10). What is their IoU?
A. 0.33
B. 0.50
C. 0.25
D. 0.67

*Answer:* A. 0.33. The intersection is 5 x 10 = 50. Each box is 100, so the union is 100 + 100 - 50 = 150, and IoU = 50 / 150 = 0.33. Half of each box overlaps, but IoU divides by the union, not by one box's area.

**Quiz:** A label file contains `0 0.5 0.5 0.2 0.4` for a 640 x 480 image in the Ultralytics YOLO format. What is the box width in pixels?
A. 0.2 px, the value is already in pixels
B. 96 px
C. 128 px
D. 256 px

*Answer:* C. 128 px. YOLO labels are class, x_center, y_center, width, height, normalized by image size. Width 0.2 times the image width of 640 gives 128 px. Multiplying by the height (480) gives 96, a common mix-up.

## Lesson 2: Where candidate boxes come from: proposals, anchors and grids

A detector cannot know in advance how many objects an image holds, so every design produces *many* candidate boxes and then scores them. The designs differ in how the candidates are generated. Two families matter: **two-stage** detectors (the R-CNN family) and **one-stage** detectors (YOLO and its descendants).

**R-CNN** (Regions with CNN features, where CNN stands for convolutional neural network; [Girshick et al., 2013](https://arxiv.org/abs/1311.2524)) extracted around 2000 bottom-up region proposals per image (candidate rectangles likely to hold some object) with a hand-designed algorithm (selective search, which groups neighboring pixels of similar color and texture into regions), warped each region to a fixed size, ran a CNN on it, and classified the features.

A CNN slides small learned filters across the image, layer after layer; its output, a **feature map**, is a smaller grid in which each position holds a vector describing the image around that spot. Running a CNN 2000 times per image was slow. Fast R-CNN and SPPnet (spatial pyramid pooling network) then ran the CNN once on the full image and cut each region's features out of that shared feature map. They did it by **pooling**: the region is divided into a fixed grid of cells and each cell keeps its largest value, so a region of any size becomes a fixed-size input for the classifier (SPPnet pools at several grid sizes, the "pyramid"). That made the proposal algorithm itself the bottleneck.

**Faster R-CNN** ([Ren et al., 2015](https://arxiv.org/abs/1506.01497)) replaced the hand-designed proposals with a **Region Proposal Network (RPN)**: a small fully convolutional head. A head is a small network attached on top of the shared features to make one kind of prediction, and fully convolutional means it uses only convolutions, so the same weights run at every position of the map. The RPN slides over the shared feature map and, at every position, predicts an objectness score (how likely the box holds any object at all, whatever its class) and a box refinement for each of $k$ reference boxes called **anchors**.

By default there are $k = 9$ anchors per position: 3 scales (box areas of $128^2$, $256^2$ and $512^2$ pixels) times 3 aspect ratios (1:1, 1:2, 2:1). The CNN shrinks each side of the image by a factor of 16 (its total stride), so a typical $1000 \times 600$ image gives a feature map of about $60 \times 40$ positions, and $60 \times 40 \times 9 = 21600$ anchors, which the paper describes as roughly 20000.

Training the RPN needs a label for each anchor (object or background), and the labels come from IoU:

- **Positive**: IoU above 0.7 with some ground-truth box, or the anchor with the highest IoU for a ground-truth box.
- **Negative**: IoU below 0.3 with every ground-truth box.
- **Ignored**: everything in between.

Each mini-batch samples 256 anchors from one image with up to a 1:1 positive to negative ratio, because negatives vastly outnumber positives. The RPN's own proposals then go through NMS at IoU 0.7 (it keeps the highest-scoring box and deletes every box that overlaps a kept box by more than that IoU; lesson 5 covers it), leaving about 2000 per image, and the top-ranked ones (300 at test time in the paper) go to the second stage, which classifies them and refines their boxes.

$$
t_x=\frac{x-x_a}{w_a},\quad t_y=\frac{y-y_a}{h_a},\quad t_w=\log\frac{w}{w_a},\quad t_h=\log\frac{h}{h_a}
$$
*The network predicts offsets relative to an anchor (center x_a, y_a, size w_a, h_a): the center shift divided by the anchor size, and the log of the size ratio. The log makes growing and shrinking symmetric (twice as wide gives +0.69, half as wide gives -0.69) and scale-free.*

Worked example: an anchor centered at (100, 100) of size $128 \times 128$, and a target box centered at (110, 95) of size $160 \times 120$. The regression targets are $t_x = 10/128 = 0.078$, $t_y = -5/128 = -0.039$, $t_w = \log(160/128) = 0.223$ and $t_h = \log(120/128) = -0.065$. These are small numbers near zero, which is exactly what a network learns easily.

$$
L(\{p_i\},\{t_i\})=\frac{1}{N_{\text{cls}}}\sum_i L_{\text{cls}}(p_i,p_i^*)+\lambda\,\frac{1}{N_{\text{reg}}}\sum_i p_i^*\,L_{\text{reg}}(t_i,t_i^*)
$$
*The RPN loss over the sampled anchors i: a two-class log loss on objectness, plus box regression that only positive anchors pay for, because their label p* is 1 and every other anchor's is 0.*

The RPN is trained with that two-part loss. $L_{\text{cls}}$ is the log loss for *object versus not object*. $L_{\text{reg}}$ is the **smooth L1** loss on the four offsets $t$ (quadratic, $0.5x^2$, for errors below 1 and linear, $|x| - 0.5$, above, so one wildly wrong anchor cannot dominate the gradient as it would under squared error). In the released code the first term is divided by the mini-batch size, $N_{\text{cls}} = 256$, the second by the number of anchor positions, $N_{\text{reg}} \approx 2400$, and $\lambda = 10$ makes the two terms roughly equal. Negative anchors teach objectness only; they have no box to regress to.

**Animation: Two-stage versus one-stage detection**
1. Both families start the same way: one backbone CNN turns the image into a feature map that later stages share.
2. Faster R-CNN stage 1: the RPN scores about 20000 anchors for objectness and refines them, then NMS at IoU 0.7 keeps the best few hundred to two thousand proposals.
3. Stage 2: for each proposal, features are cropped from the shared map and a region head predicts the class and a refined box. Two passes over candidates, hence two-stage.
4. YOLO skips proposals: one head reads the feature map once and emits every box, confidence and class probability in a single tensor. Faster, but candidates are tied to a coarse grid.

Follow one proposal through stage 2. Say the RPN proposes the image box (96, 64, 320, 288). Dividing by the stride gives (6, 4, 20, 18) on the shared map. **RoI pooling** (RoI is short for region of interest) splits that window into a fixed $7 \times 7$ grid and max-pools each cell, so every proposal becomes the same-size input. Fully connected layers then produce two outputs ([Fast R-CNN](https://arxiv.org/abs/1504.08083)): a softmax over $K + 1$ classes (the extra one is background) and *class-specific* offsets, four numbers $t^k$ per class. The final box applies the winning class's offsets to the proposal, and NMS runs per class.

Training uses $L = L_{\text{cls}} + \lambda [u \ge 1] L_{\text{loc}}$ with smooth L1 and $\lambda = 1$; the bracket is 1 only for a real class $u$, so background RoIs pay no box loss. Proposals with IoU at least 0.5 against an object are foreground (25% of the 128 RoIs in a mini-batch); those in $[0.1, 0.5)$ are background. Lesson 3 shows what the rounding inside RoI pooling costs.

**YOLO** (You Only Look Once, [Redmon et al., 2015](https://arxiv.org/abs/1506.02640)) frames detection as a single regression: one pass of one network over the whole image predicts every box. The image is divided into an $S \times S$ grid. The cell containing an object's center is responsible for detecting it. Each cell predicts $B$ boxes, each with $(x, y, w, h)$ and a confidence, plus $C$ class probabilities shared by the cell. For PASCAL VOC (Visual Object Classes, a benchmark of 20 everyday classes such as person, car and cat, run by the European research network PASCAL) the paper uses $S = 7$, $B = 2$, $C = 20$. Each cell then outputs $2 \times 5 + 20 = 30$ numbers (x, y, w, h and a confidence for each of its 2 boxes, then 20 class probabilities), so the output is a $7 \times 7 \times 30$ tensor: $49 \times 30 = 1470$ numbers and $49 \times 2 = 98$ candidate boxes per image.

$$
\Pr(\text{Class}_i\mid\text{Object})\cdot\Pr(\text{Object})\cdot\mathrm{IoU}^{\text{truth}}_{\text{pred}}=\Pr(\text{Class}_i)\cdot\mathrm{IoU}^{\text{truth}}_{\text{pred}}
$$
*YOLO's class-specific score at test time: the cell's class probability times the box's confidence. The confidence is trained to equal Pr(object), the chance the box holds any object, times the box's IoU with the truth, so the score rewards both the right class and a well-placed box.*

The loss is sum-squared error with two weights: $\lambda_{\text{coord}} = 5$ boosts box-coordinate errors and $\lambda_{\text{noobj}} = 0.5$ shrinks the confidence loss from the many cells with no object. It predicts the square root of width and height so that a small error on a small box counts more than the same error on a large box. The base model ran at 45 frames per second (fps).

The paper is candid about the cost: each cell predicts only two boxes and one class, so the model *struggles with small objects that appear in groups, such as flocks of birds*. Its error analysis against Fast R-CNN finds more localization errors (the right object with a badly placed box) but far fewer false detections on background.

YOLOv1's core idea survives: one network pass, predictions tied to positions on a grid. The rest has changed. Current YOLO heads predict at several strides, are **anchor-free** (each grid point predicts a box directly, without reference boxes), run separate classification and box branches, and pick their positive training examples dynamically from the predictions themselves. Lesson 4 builds those pieces one by one, so that the YOLO model trained in lesson 8 is not a black box.

> **warn:** Anchors and grid cells are not predictions. They are fixed reference positions that predictions are expressed relative to. A detector with 20000 anchors does not find 20000 objects; almost all of them are scored as background.

**Quiz:** A YOLO-style model with S = 7 and B = 2 sees a photo of 6 birds whose centers all fall inside one grid cell. What is the most likely outcome?
A. All 6 are found because the model predicts 98 boxes in total
B. NMS will split the cell into smaller cells
C. The confidence scores go above 1 to signal multiple objects
D. At most 2 boxes come from that cell, and only one class, so most birds are missed

*Answer:* D. At most 2 boxes come from that cell, and only one class, so most birds are missed. Each cell is responsible for objects whose centers fall in it and predicts only B = 2 boxes and one set of class probabilities. The other 96 boxes belong to other cells. This is the 'flocks of birds' limitation the YOLO paper reports, and the reason later designs use finer grids and multiple scales.

**Quiz:** In Faster R-CNN's RPN, an anchor has IoU 0.5 with its best-matching ground-truth box, and it is not the best anchor for any object. How is it used in training?
A. As a positive example
B. As a negative example
C. It is ignored: it contributes no loss
D. It is assigned to the background class with half weight

*Answer:* C. It is ignored: it contributes no loss. Anchors with IoU above 0.7 (or the best one per object) are positive and those below 0.3 for every object are negative. Anchors in between are ambiguous, so the RPN loss simply leaves them out.

## Lesson 3: Multi-scale features and region features: FPN and RoIAlign

Recall the IoU slider from lesson 1: a 4 px error drops a 10 px box below IoU 0.5. Faster R-CNN makes that worse, because it reads a single feature map with stride 16 (one map position per $16 \times 16$ pixels). A $10 \times 10$ object is 0.6 of one cell wide, and its smallest anchor is $128 \times 128$. The network barely has a place to put it.

The classic fix was an image pyramid: resize the image to several scales and run the detector on each. The [FPN paper](https://arxiv.org/abs/1612.03144) notes that this multiplies inference time (by about four in one cited system) and is too memory-hungry to train end to end.

A CNN already computes maps at several resolutions. In a ResNet (a residual network: a CNN whose layers add their input back to their output through skip connections, so very deep stacks still train) the outputs of its last four stages, called $C_2$ to $C_5$, have strides 4, 8, 16 and 32. Why not predict from all of them? Because the early, high-resolution maps hold **low-level features** (edges, colors, textures) and are weak at recognizing *what* something is, while the late maps know the object classes but are coarse.

A **Feature Pyramid Network (FPN)** gives every resolution strong semantics. A **top-down pathway** starts from the coarsest map and repeatedly upsamples it by 2 (nearest neighbor). A **lateral connection** adds the same-sized bottom-up map, passed through a $1 \times 1$ convolution so the channel counts match. A $3 \times 3$ convolution then smooths each merged map. The results, $P_2$ to $P_5$, all have $d = 256$ channels and the same strides as $C_2$ to $C_5$.

**Animation: Building a feature pyramid: bottom-up, top-down, lateral**
1. The bottom-up pathway is the ordinary CNN. Each stage halves the resolution: strides 4, 8, 16 and 32. Deeper maps know more about object classes but see the image coarsely.
2. Top-down: a 1 x 1 conv on C5 starts P5. Upsample it by 2 and add C4 (after its own 1 x 1 conv) to get P4. The coarse, class-aware signal flows down to finer maps.
3. Repeat down to P2 at stride 4. Each lateral connection contributes precise locations (it was subsampled fewer times), and the top-down path contributes semantics.
4. The same small head runs on every level; its weights are shared. In Faster R-CNN with FPN, the RPN puts one anchor size on each level: 32 squared on P2 up to 512 squared on P6, a stride-2 subsample of P5.

With five anchor sizes from $32^2$ to $512^2$ pixels, one per level, and the usual three aspect ratios, the FPN version of the RPN has 15 anchor shapes in total. Proposals then need features from the right level for the second stage. FPN treats the pyramid as if it came from an image pyramid: a big region of interest reads a coarse level, a small one reads a fine level.

$$
k=\left\lfloor k_0+\log_2\!\left(\sqrt{wh}\,/\,224\right)\right\rfloor,\qquad k_0=4
$$
*FPN's level for a region of width w and height h in input pixels. 224 is the ImageNet pretraining size, so a 224 x 224 region lands on P4 (stride 16, like the single-map Faster R-CNN); halving the size moves one level finer.*

**Animation: Which pyramid level reads each region (FPN Eq. 1)**
1. Three square regions of 32, 128 and 512 px. Compute k = floor(4 + log2(side / 224)) for each.
2. log2(32/224) = -2.81, so k = floor(1.19) = 1. There is no P1, so implementations clamp to the finest level, P2 (torchvision's LevelMapper clamps to the levels it has).
3. 128 px: log2(128/224) = -0.81, k = floor(3.19) = 3, P3 with stride 8. 512 px: k = floor(5.19) = 5, P5 with stride 32.
4. Each region now spans a similar number of map cells: 32/4 = 8, 128/8 = 16, 512/32 = 16. A small object gets a fine map with room for detail; a large one does not flood a fine map with thousands of cells.

On COCO (Common Objects in Context, Microsoft's detection benchmark of 80 everyday categories), with a ResNet-50 backbone and everything else equal, Faster R-CNN with FPN reached 33.9 AP against 31.6 for the single-map (C4) baseline, and AP on small objects (under 32 x 32 px) rose from 13.2 to 17.8 (FPN paper, Table 3). AP, average precision, is a 0 to 1 score for finding objects, boxing them tightly and ranking them above false alarms, printed as a percentage; lesson 7 builds it step by step. The gain is largest exactly where lesson 1 said detectors are weakest.

Region features have a second, quieter problem: rounding. **RoI pooling** first rounds the region's coordinates to whole cells (it computes $[x/16]$ with $[\cdot]$ meaning round) and then rounds again when it splits the region into bins. [Mask R-CNN](https://arxiv.org/abs/1703.06870) points out that these quantizations misalign the pooled features with the region. Rounding to the nearest cell can move a coordinate by up to half a cell, 8 px at stride 16.

**RoIAlign**, Mask R-CNN's fix, removes every rounding. It keeps the region at fractional coordinates ($x/16$, not $[x/16]$), splits it into equal bins, places four regularly spaced sample points in each bin, reads each point by **bilinear interpolation** (a weighted average of the four nearest map cells, weighted by how close the point is to each) and averages or max-pools them.

Worked example on a $4 \times 4$ map with values $(r+1)(c+1)$ for row $r$ and column $c$, stride 16, output $2 \times 2$. The region (10, 10, 42, 42) becomes (0.625 to 2.625) in map units on both axes. RoI pooling rounds that to cells 1 to 2 and takes one cell per bin: 4, 6, 6 and 9. RoIAlign samples at 0.875 and 1.375 in the first bin and at 1.875 and 2.375 in the second, on both axes, and outputs 2.641, 4.266, 4.266 and 6.891.

**Animation: RoI pooling versus RoIAlign on a 4 x 4 feature map**
1. The feature map: value (r+1)(c+1) at row r, column c. Stride 16, so each cell covers 16 x 16 input pixels. Our region (10, 10, 42, 42) spans 0.625 to 2.625 cells on each axis.
2. RoI pooling rounds the region to cells 1 to 2 and max-pools one cell per bin: 4, 6, 6, 9. The 0.375-cell slice the rounding threw away (6 px) never reaches the classifier.
3. RoIAlign keeps 0.625 to 2.625. Its 16 sample points (4 per bin) fall at 0.875, 1.375, 1.875 and 2.375, so they read cells 0 to 2 by bilinear weights. Output: 2.641, 4.266, 4.266, 6.891.

**Predict:** Shift the region 4 px right and down, to (14, 14, 46, 46): a quarter of a cell. What happens to the RoI pooling output, and to the RoIAlign output?

*Answer:* RoI pooling does not change at all: 0.875 to 2.875 still rounds to cells 1 to 2, so the output stays 4, 6, 6, 9. RoIAlign moves to 3.516, 5.391, 5.391 and 8.266.

That is the misalignment in action. With rounding, most shifts smaller than half a cell (8 px here) are invisible to the second stage, so the features cannot tell the box regressor that the box is slightly off. Classification barely cares, but box refinement and masks do.

```
import numpy as np

F = np.array([[1, 2, 3, 4], [2, 4, 6, 8], [3, 6, 9, 12], [4, 8, 12, 16]], float)

def bilinear(y, x):  # cell centres sit at integer + 0.5 (torchvision aligned=True)
    y, x = y - 0.5, x - 0.5
    y0, x0 = int(np.floor(y)), int(np.floor(x))
    wy, wx = y - y0, x - x0
    v = lambda r, c: F[min(max(r, 0), 3), min(max(c, 0), 3)]
    return ((1 - wy) * (1 - wx) * v(y0, x0) + (1 - wy) * wx * v(y0, x0 + 1)
            + wy * (1 - wx) * v(y0 + 1, x0) + wy * wx * v(y0 + 1, x0 + 1))

def roi_align(box, stride=16, out=2, pts=2):
    x1, y1, x2, y2 = [c / stride for c in box]  # no rounding
    bw, bh = (x2 - x1) / out, (y2 - y1) / out
    res = np.zeros((out, out))
    for i in range(out):
        for j in range(out):
            s = [bilinear(y1 + (i + (a + 0.5) / pts) * bh, x1 + (j + (b + 0.5) / pts) * bw)
                 for a in range(pts) for b in range(pts)]
            res[i, j] = np.mean(s)
    return res

def roi_pool(box, stride=16, out=2):
    x1, y1, x2, y2 = [int(round(c / stride)) for c in box]  # quantize to whole cells
    ys = np.array_split(np.arange(y1, y2), out); xs = np.array_split(np.arange(x1, x2), out)
    return np.array([[F[np.ix_(r, c)].max() for c in xs] for r in ys])

for box in [(10, 10, 42, 42), (14, 14, 46, 46)]:
    print(box, "RoIPool", roi_pool(box).tolist(), "RoIAlign", np.round(roi_align(box), 3).tolist())
```
*Simplified RoI pooling and RoIAlign in NumPy (one channel, 2 x 2 sample points per bin, average). It prints the numbers used above.*

Mask R-CNN itself adds a third output branch to Faster R-CNN: for each region, a small fully convolutional head predicts a $28 \times 28$ binary mask of the object (instance segmentation). RoIAlign was introduced for those masks and improved mask accuracy by 10% to 50% relative. It also helps plain boxes: on COCO test-dev, Faster R-CNN with a ResNet-101-FPN gained 1.1 box AP, which the Mask R-CNN paper attributes to RoIAlign (Table 3). In PyTorch both operators ship in torchvision: `roi_pool` and [`roi_align`](https://docs.pytorch.org/vision/main/generated/torchvision.ops.roi_align.html), whose `aligned=True` option applies the half-pixel shift used in the NumPy version above.

> **warn:** An FPN is not an image pyramid. The image is processed once at one size; the pyramid is built from that single forward pass, which is why it costs little extra. Running the detector on several resized copies of the image is a different, much slower technique.

> **key:** Scale is handled twice: FPN gives every stride (4 to 32) class-aware features and routes each region to the level that suits its size, and RoIAlign reads region features without rounding, so sub-cell box errors stay visible.

**Quiz:** An FPN-based two-stage detector sees a 64 x 64 px proposal. Using k = floor(4 + log2(sqrt(wh)/224)) and levels P2 to P5, which level does it read?
A. P4, the default level for every region
B. P2
C. P5, because coarse maps have the strongest semantics
D. P3

*Answer:* B. P2. log2(64/224) = -1.81, so k = floor(2.19) = 2: P2 at stride 4, where the proposal spans 16 x 16 cells. Only a region near 224 px lands on P4, and P5 is for regions of roughly 448 px and up.

**Quiz:** Your model's boxes are classified correctly but are systematically a few pixels off, and the second stage uses RoI pooling on a stride-32 map. Which change targets that problem most directly?
A. Lower the NMS threshold
B. Add more anchor aspect ratios
C. Replace RoI pooling with RoIAlign so sub-cell offsets reach the box head
D. Raise the confidence threshold

*Answer:* C. Replace RoI pooling with RoIAlign so sub-cell offsets reach the box head. At stride 32, rounding can misplace features by up to 16 px, and most shifts smaller than that are invisible to the box regressor. RoIAlign samples at fractional positions, so the features change when the box moves. NMS and confidence thresholds do not touch localization.

## Lesson 4: Dense detectors: focal loss, anchor-free heads, label assignment

A one-stage detector scores every position of every pyramid level directly, with no proposal stage to throw away the obvious background first. [RetinaNet](https://arxiv.org/abs/1708.02002) (Lin et al., 2017) scores about 100,000 anchors per image; only a handful touch an object. The paper names this **class imbalance** as the main reason one-stage detectors trailed two-stage ones: most locations are **easy negatives**, background the model already rejects confidently, and *en masse* their small losses swamp the few useful examples.

A two-stage detector avoids this by construction: the RPN discards most background, and the second stage samples a fixed foreground to background ratio (lesson 2).

$$
p_t=\begin{cases}p & y=1\\ 1-p & \text{otherwise}\end{cases}\qquad \mathrm{CE}(p_t)=-\log p_t\qquad \mathrm{FL}(p_t)=-\alpha_t\,(1-p_t)^{\gamma}\log p_t
$$
*p is the predicted probability of the object class and y the label, so p_t is the probability given to the correct answer. Focal loss multiplies cross-entropy (CE) by (1 - p_t) to the power gamma, which is near 0 for examples the model already gets right.*

Worked example with the paper's defaults, $\gamma = 2$ and $\alpha = 0.25$ (the weight on the rare foreground class; background gets $1 - \alpha = 0.75$). An easy negative with $p_t = 0.99$ has CE $= 0.01005$ and focal loss $0.01^2 \times 0.01005 \times 0.75 = 7.5 \times 10^{-7}$, about 13,000 times smaller. A hard positive with $p_t = 0.3$ has CE $= 1.204$ and focal loss $0.49 \times 1.204 \times 0.25 = 0.147$.

Now add up 10,000 easy negatives. Under cross-entropy they contribute 100.5, more than 80 times the hard positive. Under focal loss they contribute 0.0075, a twentieth of it. The paper puts it per example: at $\gamma = 2$ a $p_t = 0.9$ example gets 100 times less loss than under CE, while an example with $p_t \le 0.5$ loses at most a factor of 4.

**Animation: Focal loss down-weights examples the model already gets right**
1. gamma = 0 is plain cross-entropy. At p_t = 0.9 the loss is still 0.105, and 10,000 such easy background positions add up to over 1,000.
2. gamma = 2, the RetinaNet default. The curve hugs zero once p_t passes about 0.6; examples near p_t = 0.3 keep most of their loss.
3. gamma = 5 flattens even moderately wrong examples. The paper found RetinaNet fairly robust for gamma between 0.5 and 5 and chose 2.

Two more details make it train. The classifier's bias is initialized so every anchor starts at foreground probability $\pi = 0.01$, which keeps the flood of background from destabilizing the first iterations. And the summed loss is divided by the number of anchors assigned to an object, not by all 100,000. Anchors count as positive at IoU of at least 0.5 and as background below 0.4; the band in between is ignored. With a ResNet-101-FPN backbone, RetinaNet reached 39.1 AP on COCO test-dev, ahead of the two-stage detectors it compared against.

Anchors themselves were the next thing to go. **FCOS** ([Tian et al., 2019](https://arxiv.org/abs/1904.01355)) is **anchor-free**: every map location that falls inside a ground-truth box is a positive, and it regresses four distances from itself to the box sides, $l^* = x - x_0$, $t^* = y - y_0$, $r^* = x_1 - x$, $b^* = y_1 - y$. If a location sits inside two boxes it takes the smaller one, and FPN levels split the work by size: a location is a positive on level $P_i$ only if $\max(l^*, t^*, r^*, b^*)$ lies between $m_{i-1}$ and $m_i$, with bounds 0, 64, 128, 256, 512 and infinity for $P_3$ to $P_7$ (strides 8 to 128).

Locations near a box edge produce poor boxes, so FCOS adds a one-layer **centerness** branch, trained with binary cross-entropy, and multiplies its output into the class score at test time.

$$
\text{centerness}^*=\sqrt{\frac{\min(l^*,r^*)}{\max(l^*,r^*)}\times\frac{\min(t^*,b^*)}{\max(t^*,b^*)}}
$$
*1 at the exact centre of the box, falling to 0 at its edges. The square root slows the decay.*

**Animation: Centerness of stride-8 locations inside cat 1's box (10, 10, 50, 50)**
1. Cat 1's box covers x and y from 10 to 50. Stride-8 locations at 12, 20, 28, 36 and 44 fall inside: 25 positives, each predicting its own l, t, r, b.
2. The location (28, 28) is 2 px from the box centre (30, 30): l = r within 4 px and t = b likewise, so centerness is 0.82. Its box will be ranked highest.
3. Corner location (12, 12): l = 2, r = 38, t = 2, b = 38 gives sqrt(2/38 x 2/38) = 0.05. Its class score is multiplied by almost nothing, so it ranks near the bottom and is dropped by the score threshold or suppressed under a better-centered box.

Is anchor-free the reason FCOS beat RetinaNet? **ATSS** ([Zhang et al., 2020](https://arxiv.org/abs/1912.02424)) ran the controlled experiment: with one anchor per location and matched training tricks, the remaining gap came from how positives and negatives are defined, not from regressing off a box versus a point. They call this **label assignment**, and their Adaptive Training Sample Selection sets the IoU threshold per object:

1. On each pyramid level, take the $k = 9$ anchors whose centres are closest to the object's centre.
2. Compute their IoUs with the object; set the threshold $t_g$ = mean + standard deviation of those IoUs.
3. Positives are candidates with IoU at least $t_g$ whose centre lies inside the object.

A high mean means good anchors exist, so the bar rises; a high spread means one level fits best, and the bar selects only that level.

**Animation: ATSS for cat 1, simplified for a readable figure: the 2 nearest anchors on each of 3 levels (the paper uses 9)**
1. Toy square anchors of side 4 x stride (ATSS itself uses 8 x stride) around cat 1 (40 x 40 px). The stride-8 anchors (32 px) fit best; the stride-32 anchors (128 px) barely overlap.
2. Mean IoU 0.366, sample standard deviation 0.230 (the reference code uses torch's std, which divides by n - 1), so t_g = 0.596. Only the best anchor, 0.64, clears it.

The threshold adapts to object size, which matters most for small objects. Below, the same three square-anchor levels meet a 40 px cat and a 12 px bird. A fixed rule of IoU at least 0.5 (RetinaNet's) gives the bird no positive at all, because even the smallest anchor overlaps it with IoU 0.14. (Implementations such as torchvision's RetinaNet patch this by also making each object's single best anchor positive.) ATSS lowers the bar to 0.12 for the bird and still finds it a positive.

```
import numpy as np

def iou(a, B):
    ix = np.clip(np.minimum(a[2], B[:, 2]) - np.maximum(a[0], B[:, 0]), 0, None)
    iy = np.clip(np.minimum(a[3], B[:, 3]) - np.maximum(a[1], B[:, 1]), 0, None)
    inter = ix * iy
    area = lambda r: (r[..., 2] - r[..., 0]) * (r[..., 3] - r[..., 1])
    return inter / (area(np.array(a)) + area(B) - inter)

def level(stride, img=128):  # one square anchor of side 4 x stride per location
    c = (np.arange(img // stride) + 0.5) * stride
    cx, cy = [g.ravel() for g in np.meshgrid(c, c)]
    h = 2 * stride
    return np.stack([cx - h, cy - h, cx + h, cy + h], 1), cx, cy

levels = [level(s) for s in (8, 16, 32)]
for name, g in {"cat 40 px": (10, 10, 50, 50), "bird 12 px": (70, 70, 82, 82)}.items():
    ious = [iou(g, A) for A, _, _ in levels]
    fixed = sum(int((v >= 0.5).sum()) for v in ious)
    gx, gy = (g[0] + g[2]) / 2, (g[1] + g[3]) / 2
    cand = []
    for (A, cx, cy), v in zip(levels, ious):  # ATSS: 9 closest centres per level
        near = np.argsort((cx - gx) ** 2 + (cy - gy) ** 2)[:9]
        inside = (cx[near] > g[0]) & (cx[near] < g[2]) & (cy[near] > g[1]) & (cy[near] < g[3])
        cand += list(zip(v[near], inside))
    v = np.array([c[0] for c in cand])
    t = v.mean() + v.std(ddof=1)
    atss = sum(1 for x, ins in cand if x >= t and ins)
    print(f"{name}: best IoU {max(x.max() for x in ious):.2f} | IoU>=0.5 rule: {fixed} positives"
          f" | ATSS threshold {t:.2f}: {atss} positives")
```
*Run it: prints `cat 40 px: best IoU 0.64 | IoU>=0.5 rule: 4 positives | ATSS threshold 0.48: 4 positives` and `bird 12 px: best IoU 0.14 | IoU>=0.5 rule: 0 positives | ATSS threshold 0.12: 1 positives`. With k = 9 per level the cat's threshold is 0.48, not the 0.60 of the k = 2 figure.*

The box branch needs a loss too. Faster R-CNN regresses offsets with smooth L1, which treats the four coordinates as independent numbers. Detectors such as FCOS train the box directly with an **IoU loss**, $1 - \mathrm{IoU}$, so the loss is scale-free like the metric. Plain IoU is 0 for any two boxes that do not touch, though, so a box that misses gets no gradient telling it which way to move.

**Generalized IoU** ([Rezatofighi et al., 2019](https://arxiv.org/abs/1902.09630)) fixes that with $C$, the smallest box enclosing both: $\mathrm{GIoU} = \mathrm{IoU} - |C \setminus (A \cup B)| / |C|$, the second term being the fraction of $C$ that neither box covers. It ranges from $-1$ to 1, never exceeds IoU, and $1 - \mathrm{GIoU}$ is the loss.

**Animation: Box loss against cat 1 (10, 10, 50, 50): 1 - IoU versus 1 - GIoU**
1. A box 2 px to the right of the cat, (52, 10, 92, 50), and one 60 px away, (110, 10, 150, 50). Both have IoU 0, so the loss 1 - IoU is exactly 1 for each and cannot tell them apart.
2. GIoU is -0.024 for the near miss (its 82 x 40 enclosing box is almost all covered) and -0.429 for the far one, so the losses become 1.024 and 1.429: moving closer now pays. B4 on cat 2: GIoU 0.817, loss 0.183.

These pieces are what current YOLO models are made of. The [YOLOv10 paper](https://arxiv.org/abs/2405.14458) describes YOLO training as using task-aligned assignment (introduced by TOOD, Feng et al., 2021): each object takes several positive predictions ranked by a metric $m = s \cdot p^{\alpha} \cdot \mathrm{IoU}^{\beta}$, where $p$ is the predicted class score, IoU is the predicted box's overlap with the object, and $s$ is 1 only if the prediction's anchor point lies inside the object (YOLOv8's defaults are $\alpha = 0.5$, $\beta = 6$). That is dynamic label assignment: positives depend on what the model currently predicts. Ultralytics' YOLO26 adds STAL, a small-target-aware assignment meant to keep positives for small objects, and drops the distribution focal loss (DFL) of earlier YOLOs, which predicts each box side as a probability distribution over a range of distances, for a lighter box branch that regresses the distances directly.

> **warn:** "Anchor-free" does not mean "no reference positions". An FCOS or YOLO head still predicts from a fixed grid of points on each pyramid level; it just regresses from a point instead of from a box. The design choice that moved accuracy most, per ATSS, is which of those points count as positives.

> **key:** Dense detectors work because of three ideas: focal loss stops easy background from swamping the loss, per-location anchor-free regression removes hand-tuned anchor shapes, and adaptive label assignment decides positives per object, which rescues small objects that fixed IoU rules miss.

**Quiz:** A dense detector trained with plain cross-entropy over 100,000 locations per image predicts background everywhere and never learns objects. Which change attacks the cause?
A. Raise the NMS IoU threshold
B. Switch the box loss from smooth L1 to GIoU
C. Use more anchor aspect ratios
D. Use focal loss (and a low prior on foreground at initialization) so easy negatives stop dominating

*Answer:* D. Use focal loss (and a low prior on foreground at initialization) so easy negatives stop dominating. The failure is class imbalance in the classification loss: tens of thousands of easy negatives outweigh the few positives. Focal loss shrinks their contribution by orders of magnitude and the prior keeps early training stable. NMS and box losses do not touch the classification balance.

**Quiz:** Two predicted boxes both have IoU 0 with the ground truth; one is 3 px away, the other 100 px away. Which loss gives a larger penalty to the far box?
A. 1 - IoU
B. 1 - GIoU
C. Neither, both are 1
D. Smooth L1 on IoU

*Answer:* B. 1 - GIoU. IoU is 0 for both, so 1 - IoU is exactly 1 for both and gives no direction. GIoU subtracts the empty fraction of the enclosing box, which grows with the gap, so 1 - GIoU is larger for the far box.

## Lesson 5: Removing duplicates: greedy NMS and DETR's set prediction

Neighboring anchors or grid cells often fire on the same object, so a trained detector still outputs several overlapping boxes per object. In the toy, B1 and B2 both cover cat 1. If they reach the user, the image looks like it has three or more cats.

**Non-maximum suppression (NMS)** is the standard fix. It is greedy: sort boxes by score, keep the best one, delete every remaining box that overlaps it by more than an IoU threshold, and repeat on what is left. In common libraries NMS runs per class, so a dog box never suppresses a cat box.

**Animation: Greedy NMS on the five toy boxes, IoU threshold 0.5**
1. Start: five boxes sorted by score, all waiting. NMS will repeatedly pick the highest-scoring box still waiting.
2. Pick B1 (0.95) and keep it. Compare it with every waiting box: IoU 0.75 with B2, 0.18 with B3, 0 with B4 and B5.
3. B2 overlaps B1 by 0.75, above 0.5, so it is suppressed. The duplicate for cat 1 is gone. B3, B4 and B5 stay in the queue.
4. Next highest waiting box is B3 (0.75): keep it. Its IoU is 0.09 with B4 and 0 with B5, so nothing is removed. NMS has no idea B3 is a false positive.
5. Pick B4 (0.70) and keep it. B5 overlaps it by only 0.36, below 0.5, so B5 survives even though it aims at the same cat.
6. B5 is the last box: keep it. Result: 4 of 5 boxes survive (B1, B3, B4, B5). NMS removed one exact duplicate but left a false positive (B3) and a poor duplicate (B5) for the score threshold to handle.

```
def iou(a, b):
    ix = max(0, min(a[2], b[2]) - max(a[0], b[0]))
    iy = max(0, min(a[3], b[3]) - max(a[1], b[1]))
    inter = ix * iy
    area = lambda r: (r[2] - r[0]) * (r[3] - r[1])
    return inter / (area(a) + area(b) - inter)

def nms(boxes, scores, thr=0.5):
    order = sorted(range(len(boxes)), key=lambda i: -scores[i])
    keep = []
    while order:
        best = order.pop(0)
        keep.append(best)
        order = [i for i in order if iou(boxes[best], boxes[i]) <= thr]
    return keep

boxes = [(12,12,52,52), (8,14,48,54), (30,30,70,70), (62,18,98,62), (75,25,115,65)]
scores = [0.95, 0.80, 0.75, 0.70, 0.40]
print(nms(boxes, scores))  # [0, 2, 3, 4]
```
*Greedy NMS in plain Python. Production code (for example torchvision.ops.nms) does the same thing vectorized.*

**Predict:** Rerun NMS on the toy with a stricter IoU threshold of 0.3 instead of 0.5. Which boxes survive?

*Answer:* B1, B3 and B4. B2 is still dropped (0.75 above 0.3), and now B5 is dropped too, because its 0.36 overlap with B4 exceeds 0.3.

That looks better here, but a low threshold has a price: when two real objects overlap (people in a crowd, cars in traffic), their true boxes can exceed 0.3 IoU and NMS will delete a correct detection. The threshold trades duplicate removal against missed neighbors, and no single value is right for every scene.

> **warn:** NMS is not learned and does not look at the image. It only sees boxes and scores. It cannot remove a confident false positive that overlaps nothing (B3), and in dense scenes it removes real objects that happen to overlap.

**DETR** (DEtection TRansformer, [Carion et al., 2020](https://arxiv.org/abs/2005.12872)) removes NMS and anchors altogether by treating detection as **set prediction**. A CNN turns the image into a feature map, and a transformer decoder (attention layers in which each input vector gathers information from the image features and from the other inputs) reads it using a fixed set of $N = 100$ learned **object queries** and outputs exactly $N$ predictions in parallel. Each query is a trained vector that acts as one slot: it asks the decoder for at most one object. Each prediction is a class (which may be the special *no object* class, drawn as the empty-set symbol $\varnothing$) and a box.

**Animation: Inside DETR: backbone, encoder, decoder, prediction heads**
1. A ResNet backbone gives a 2048-channel map at 1/32 of the image size. A 1 x 1 conv cuts it to d = 256 channels, and the H x W grid is flattened into H x W tokens.
2. Attention ignores order, so fixed sine positional encodings (one vector per map position) are added at every attention layer. The 6-layer encoder lets every position attend to every other.
3. The 6-layer decoder takes N = 100 learned object queries, attends to the encoder output, and updates all queries in parallel. Each query ends as one slot: a class (or no object) and a box.
4. Auxiliary losses: the same prediction FFN and Hungarian loss are applied after every decoder layer, not just the last. The DETR paper found this helps the model output the right number of objects.

During training, the ground-truth objects are padded with no-object entries to size $N$, and DETR looks for the one-to-one assignment between predictions and targets with the lowest total matching cost. Trying all $N!$ assignments is hopeless ($100!$ has 158 digits), so it uses the **Hungarian algorithm**, a classic method (Kuhn, 1955, named for the Hungarian mathematicians Kőnig and Egerváry whose work it builds on) that finds the cheapest assignment in polynomial time, about $N^3$ steps in its usual modern form. Each prediction is then trained toward its assigned target only.

The matching cost combines the class probability with two box errors. The **L1 distance** is the sum of the absolute differences between the two boxes' coordinates. **Generalized IoU** is the box term from lesson 4: where plain IoU is stuck at 0 for boxes that do not touch, GIoU keeps falling as they move apart, so the cost can still rank a near miss above a far one.

$$
\hat\sigma=\arg\min_{\sigma\in\mathfrak{S}_N}\sum_{i=1}^{N}\mathcal{L}_{\text{match}}\big(y_i,\hat y_{\sigma(i)}\big),\qquad \mathcal{L}_{\text{match}}=-\mathbb{1}_{\{c_i\neq\varnothing\}}\,\hat p_{\sigma(i)}(c_i)+\mathbb{1}_{\{c_i\neq\varnothing\}}\,\mathcal{L}_{\text{box}}
$$
*DETR's matching: sigma is a permutation pairing target i with prediction sigma of i; search all N factorial of them for the cheapest total. The indicator term equals 1 for a real object and 0 for padding, so only real objects cost anything: a high probability for the right class, plus box error.*

**Animation: Hungarian matching: 4 prediction slots, 2 cats**
1. Simplified cost: minus the slot's cat probability plus 2 x (1 - IoU) with each target (real DETR uses L1 and generalized IoU). Lower is better. Slot probabilities: q1 0.9, q2 0.6, q3 0.8, q4 0.3.
2. Both q1 and q2 want G1. If each slot simply took its cheapest target, both would be trained toward cat 1, which is exactly how duplicates are learned.
3. The Hungarian algorithm picks the one-to-one assignment with the lowest total: q1 to G1 and q3 to G2, total -1.00. The next best (q2, q3) totals -0.54.
4. Unmatched q2 and q4 get the target 'no object'. The loss teaches the duplicate slot q2 to say nothing, so duplicate removal is learned and no NMS is needed at test time.

The box loss combines L1 distance and generalized IoU with weights $\lambda_{L1} = 5$ and $\lambda_{\text{iou}} = 2$, and the classification term for the no-object class is down-weighted by a factor of 10 to balance the many empty slots. Results are reported as COCO AP, on its benchmark of about 118000 training images; papers print AP as a percentage, so 0.42 appears as 42.0, and lesson 7 builds the metric step by step.

With a ResNet-50 backbone, DETR reached 42.0 AP, matching the 42.0 of a tuned Faster R-CNN with FPN (lesson 3). DETR was much better on large objects (AP 61.1 versus 53.4) and worse on small ones (20.5 versus 26.6). It needed a long schedule (500 epochs, that is, 500 passes over the training set) to get there.

Two training details matter. The transformer is permutation-invariant, so the positional encodings are what tell it *where* each feature came from; removing the spatial ones entirely cost 7.8 AP in the paper's ablation. And the **auxiliary decoding losses** (prediction heads with shared weights plus the Hungarian loss after each of the six decoder layers) give every layer a direct training signal. Even so, DETR needs that long schedule and is weak on small objects. Lesson 6 covers the fixes: deformable attention, denoising training and real-time variants.

> **key:** Duplicates are handled either after the fact by NMS, a hand-tuned greedy filter on IoU, or during training by one-to-one Hungarian matching, which teaches the model itself to emit one box per object.

**Quiz:** A people-counting deployment in a packed train station uses NMS at IoU 0.5 and consistently undercounts. Which change is most likely to help?
A. Raise the NMS IoU threshold (or use a detector that needs no NMS), because overlapping people are being suppressed as duplicates
B. Lower the NMS IoU threshold to 0.3
C. Raise the confidence threshold to remove false positives
D. Switch to xywh box format

*Answer:* A. Raise the NMS IoU threshold (or use a detector that needs no NMS), because overlapping people are being suppressed as duplicates. Undercounting in crowds is the signature of NMS deleting true boxes whose IoU with a neighbor exceeds the threshold. Lowering it to 0.3 would suppress even more. A higher threshold, or a set-prediction detector, keeps overlapping people. Raising the confidence threshold removes boxes, so it would lower the count further.

**Quiz:** Why does DETR not need NMS at test time?
A. Its object queries are fixed to non-overlapping image regions
B. It applies NMS inside the transformer decoder
C. One-to-one Hungarian matching during training gives each object only one positive prediction, so other slots learn to predict 'no object'
D. It only predicts one object per image

*Answer:* C. One-to-one Hungarian matching during training gives each object only one positive prediction, so other slots learn to predict 'no object'. Object queries are learned embeddings, not fixed regions. Because the matching assigns each ground-truth object to exactly one slot, a second slot covering the same object is trained toward the no-object class. The DETR paper reports that adding NMS helps early decoder layers but slightly hurts AP at the last layer.

## Lesson 6: Fast end-to-end detection: NMS-free YOLO and real-time DETRs

Lesson 5 left two ways to remove duplicates: greedy NMS after the fact, or DETR's one-to-one matching during training. Current real-time detectors try to get the second without paying DETR's training cost, because NMS has three costs of its own. It deletes real objects that overlap (crowds). It adds latency that depends on the image: the more candidate boxes pass the confidence threshold, the longer it runs. And its two thresholds are deployment settings that someone has to tune. The [RT-DETR paper](https://arxiv.org/abs/2304.08069) also points out that YOLO papers usually report the network's speed *without* NMS.

Start with the crowd cost, measured on a detector you can train on a laptop.

Lab: a 120,000-parameter FCOS-style detector (one stride-4 level, focal loss, GIoU and centerness, lesson 4's recipe), trained for 150 s on 2 CPU threads on synthetic $64 \times 64$ images of rectangles and circles, is run on 100 *crowded* images: 1,800 objects, 14 to 22 per image, allowed to overlap up to IoU 0.65. The same raw boxes go through five post-processing choices; then every box scoring at least 0.3 is counted (lesson 9 reuses this detector). AP50 counts a box as a hit at IoU at least 0.5, and AP also averages stricter IoU thresholds up to 0.95; lesson 7 defines both.

```
post-processing    AP50   AP     count   found  missed  extra boxes (duplicates)
NMS IoU 0.3       0.628  0.344   1490    1234    566      256  (156)
NMS IoU 0.5       0.679  0.361   2173    1395    405      778  (364)
NMS IoU 0.7       0.665  0.363   3662    1523    277     2139 (1439)
NMS IoU 0.9       0.498  0.293   7984    1620    180     6364 (5417)
Soft-NMS, s 0.5   0.691  0.371   1479    1241    559      238  (166)
```

No threshold is right. At 0.3, NMS deletes real neighbours (566 missed) and the count is 17% low; at 0.5 duplicates survive and it is 21% high; at 0.7 and 0.9 it doubles and quadruples. Soft-NMS gives the best AP but, at a 0.3 score cut, counts almost exactly like NMS at 0.3.

**Animation: Crowded scenes: boxes kept at confidence 0.3 after each NMS setting**
1. Boxes counted (score at least 0.3) against 1,800 true objects. A strict NMS threshold undercounts and a loose one lets duplicates multiply the count.
2. True objects with no box. Strict NMS deletes overlapping neighbours: 566 objects lost at 0.3 against 180 at 0.9. Every point of crowd tolerance is paid for in duplicates.
3. Boxes that match no remaining object. Many are duplicates of found objects: 364 of 778 at 0.5, 5,417 of 6,364 at 0.9. Greedy NMS cannot tell a duplicate from a neighbour; it only sees IoU.

**Soft-NMS** ([Bodla et al., 2017](https://arxiv.org/abs/1704.04503)) is the cheapest fix: instead of deleting a box that overlaps the current pick, lower its score by an amount that grows with the overlap, and keep going. The Gaussian version multiplies each remaining score by $e^{-\mathrm{IoU}^2/\sigma}$ with $\sigma = 0.5$; a linear version multiplies by $1 - \mathrm{IoU}$ above a threshold. It needs no retraining and has the same $O(N^2)$ cost as greedy NMS. The paper reports gains in COCO AP of 1.1 points for Faster R-CNN and 1.3 for R-FCN, and 3 to 6 points for animals that appear in herds, such as zebras and sheep.

$$
s_i \leftarrow s_i\, e^{-\mathrm{IoU}(M,\,b_i)^2/\sigma}\quad\text{for every remaining box } b_i\text{, after picking the top box } M
$$
*Gaussian Soft-NMS: a box that overlaps the pick by IoU 0.75 keeps exp(-0.5625/0.5) = 32% of its score; one at IoU 0.2 keeps 92%. Nothing is deleted, only reranked.*

**Animation: Soft-NMS (Gaussian, sigma 0.5) on the five toy boxes**
1. Start from lesson 1's scores. Greedy NMS at 0.5 deleted B2. Soft-NMS will only lower scores.
2. Pick B1 (0.95). B2 overlaps it by 0.747: 0.80 x exp(-0.747^2 / 0.5) = 0.262. B3 (IoU 0.178) drops only to 0.704. B4 and B5 do not touch B1.
3. Pick B3 (0.704) and keep it; B4 (IoU 0.087) becomes 0.689 and B2 (IoU 0.156) 0.250. Then B4, which lowers B5 (IoU 0.365) from 0.40 to 0.307.
4. Final ranking: B1 0.95, B3 0.704, B4 0.689, B5 0.307, B2 0.250. All five boxes survive; the duplicate B2 now ranks last, so AP is unchanged from greedy NMS (0.835, computed in lesson 7) but a count at confidence 0.2 would still include it.

> **warn:** Soft-NMS helps AP, which only cares about ranking, more than it helps counting, which applies a threshold. Duplicates are demoted, not removed, so a count still needs a confidence threshold chosen after Soft-NMS, on validation data.

**YOLOv10** ([Wang et al., 2024](https://arxiv.org/abs/2405.14458)) removes NMS from YOLO with **consistent dual assignments**. During training the model has two heads with the same structure on the same backbone and neck. The **one-to-many** head is trained as YOLOs usually are, several positives per object, which gives rich supervision but needs NMS. The **one-to-one** head gets exactly one positive per object, chosen as the top-ranked prediction (the paper found this matches Hungarian matching at lower cost), so it learns to emit no duplicates. At inference the one-to-many head is discarded.

"Consistent" refers to the matching metric $m = s \cdot p^{\alpha} \cdot \mathrm{IoU}^{\beta}$ from lesson 4: using the same $\alpha$ and $\beta$ in both heads makes the one-to-one head's single positive the one-to-many head's best positive, so the two heads pull the shared features in the same direction.

**Animation: Consistent dual assignments: two heads in training, one at deployment**
1. Training: one backbone and neck feed two heads with identical structure. Both are trained on every image.
2. The one-to-many head takes several positives per object (rich gradients for the backbone); its output needs NMS. The one-to-one head takes only the top-1 prediction per object as positive.
3. Deployment: drop the one-to-many head. The one-to-one head's boxes go straight out, with no NMS and no IoU threshold to tune.

Ultralytics' [YOLO26](https://docs.ultralytics.com/models/yolo26/) ships both heads and lets you pick at run time. The default one-to-many head outputs a tensor of shape $(N, n_c + 4, 8400)$, $n_c$ class scores and 4 box numbers at each of 8,400 positions ($80^2 + 40^2 + 20^2$ at strides 8, 16, 32 for a 640 input), and Ultralytics then applies NMS. With `nms=False` the one-to-one head outputs $(N, 1000, 6)$: up to 1,000 boxes (the `max_det` default for predict and export), each with 4 coordinates, a score and a class, ready to use. Both heads are trained regardless. The docs report COCO mAP of 40.9 to 57.5 across the five model sizes with NMS and 40.1 to 56.9 NMS-free: the one-to-many head is slightly more accurate, the one-to-one head simpler to deploy.

How long does NMS take? It depends on how many candidates reach it and on its threshold. The script below times a vectorized NumPy greedy NMS on a laptop CPU, with candidate boxes clustered on 40 objects in a 640 px image, as a detector's raw output is. 8,400 candidates is YOLO26's raw output size at 640.

On a GPU the absolute times are smaller but the trend is the same. RT-DETR timed TensorRT's EfficientNMS kernel after YOLOv8 on a T4 GPU (FP16): 2.24 ms at IoU 0.5 against 2.46 ms at 0.8, and 2.36 ms at confidence 0.001 down to 1.06 ms at 0.05, while AP fell from 52.9 to 51.2 as fewer boxes were kept. YOLOv10's NMS-free training cut YOLOv10-S's end-to-end latency by 4.63 ms on the same kind of GPU.

```
import time
import numpy as np

def nms(boxes, scores, thr):  # vectorized greedy NMS, one class
    order = np.argsort(-scores)
    x1, y1, x2, y2 = boxes.T
    area = (x2 - x1) * (y2 - y1)
    keep = []
    while order.size:
        i = order[0]; keep.append(i); rest = order[1:]
        w = np.clip(np.minimum(x2[i], x2[rest]) - np.maximum(x1[i], x1[rest]), 0, None)
        h = np.clip(np.minimum(y2[i], y2[rest]) - np.maximum(y1[i], y1[rest]), 0, None)
        inter = w * h
        order = rest[inter / (area[i] + area[rest] - inter) <= thr]
    return keep

rng = np.random.default_rng(0)
objs = rng.uniform(0, 600, (40, 2))  # 40 objects in a 640 x 640 image
for n in (300, 1000, 3000, 8400):
    c = objs[rng.integers(0, 40, n)] + rng.normal(0, 6, (n, 2))  # candidates cluster on objects
    wh = rng.uniform(30, 50, (n, 2))
    boxes = np.hstack([c, c + wh]); scores = rng.random(n)
    for thr in (0.5, 0.7):
        t = []
        for _ in range(20):
            t0 = time.perf_counter(); k = nms(boxes, scores, thr); t.append(time.perf_counter() - t0)
        print(f"{n:5d} candidates  IoU {thr}: kept {len(k):4d}  median {np.median(t) * 1000:6.2f} ms")
```
*One run of the script on a laptop CPU with nothing else running; medians of 20 repeats, a rerun differs by a few percent: 300 boxes 0.61 / 1.18 ms, 1,000 boxes 1.14 / 3.67 ms, 3,000 boxes 2.20 / 9.59 ms, 8,400 boxes 5.38 / 29.97 ms at IoU 0.5 / 0.7.*

**Animation: Greedy NMS time on a laptop CPU (NumPy, one class, 40 objects)**
1. NMS at IoU 0.5: 0.61 ms for 300 candidates up to 5.38 ms for 8,400. Each kept box is one round of the loop (118 to 330 kept here).
2. NMS at IoU 0.7 keeps more boxes (225 to 1,575), so it runs more rounds: 29.97 ms at 8,400 candidates. A looser NMS threshold is slower.

DETR went the other way: it never had NMS, but it trained slowly and missed small objects. Three fixes made the family practical.

- **Deformable DETR** ([Zhu et al., 2020](https://arxiv.org/abs/2010.04159)) replaces full attention over every feature-map position with attention to a few learned sampling points around a reference point ($K = 4$ points per head, $M = 8$ heads), over 4 feature-map scales. It beat DETR, especially on small objects, with 10 times fewer training epochs (50 instead of 500).
- **DINO** ([Zhang et al., 2022](https://arxiv.org/abs/2203.03605)) adds *contrastive denoising* training (feed the decoder noisy copies of true boxes and teach it to restore them, and to reject harder negatives), mixed query selection and a "look forward twice" box refinement. With a ResNet-50 it reached 49.4 AP in 12 epochs.
- **RT-DETR** is real-time: an efficient hybrid encoder and uncertainty-minimal query selection; R50 and R101 versions reach 53.1 and 54.3 AP at 108 and 74 fps on a T4 GPU, and fewer decoder layers trade accuracy for speed without retraining.

> **key:** NMS-free detection trains a one-to-one output so duplicates are never produced: YOLOv10 and YOLO26 keep a one-to-many head for training signal and deploy the one-to-one head, and the DETR family gets there with set matching plus faster attention and denoising. What you save is NMS latency that grows with candidate count, an IoU threshold to tune, and NMS's failures in crowds.

**Quiz:** A team exports YOLO26 with the default head and benchmarks it at 3 ms per image, then measures 6 ms in production on busy street scenes. What is the most likely gap?
A. The ONNX export lost accuracy
B. NMS runs outside the network on the one-to-many head's output, and its time grows with the number of boxes that pass the confidence threshold
C. The one-to-one head is slower on busy scenes
D. max_det was set to 300

*Answer:* B. NMS runs outside the network on the one-to-many head's output, and its time grows with the number of boxes that pass the confidence threshold. Network latency is nearly constant per image, but NMS works on however many candidates survive the confidence filter, and busy scenes produce many. The RT-DETR paper measured exactly this dependence. Exporting with nms=False selects the one-to-one head, whose output needs no NMS.

**Quiz:** Why does YOLOv10 keep training a one-to-many head that it throws away at deployment?
A. To provide rich supervision (several positives per object) to the shared backbone, which one-to-one assignment alone gives too sparsely
B. Because the one-to-one head cannot predict boxes
C. To produce the NMS thresholds the one-to-one head needs
D. So that the model can be exported twice

*Answer:* A. To provide rich supervision (several positives per object) to the shared backbone, which one-to-one assignment alone gives too sparsely. One-to-one matching gives each object a single positive, which the YOLOv10 paper describes as weak supervision that hurts accuracy and convergence. Training both heads lets the backbone and neck learn from the richer one-to-many signal while the one-to-one head learns to output exactly one box per object.

## Lesson 7: Scoring a detector: precision, recall, AP and COCO mAP

To grade a detector you first decide which predictions **hit** an object. COCO's rule, applied per class and per image: go through detections in descending score order. Each detection is matched to the unmatched ground-truth box with which it has the highest IoU, as long as that IoU is at least a threshold $t$ (0.5 in the classic PASCAL VOC metric). A matched detection is a **true positive (TP)**. A detection with no eligible ground truth is a **false positive (FP)**. A ground-truth box that nobody matched is a **false negative (FN)**.

Because each ground truth can be matched once, a duplicate box that survived NMS counts as a false positive.

$$
\text{precision}=\frac{TP}{TP+FP}\qquad \text{recall}=\frac{TP}{TP+FN}=\frac{TP}{\#\text{ground-truth objects}}
$$
*Precision: what fraction of returned boxes are real. Recall: what fraction of real objects were found.*

**Animation: Walking down the ranked list after NMS (IoU threshold 0.5)**
1. The four boxes that survived NMS, in score order (B1 0.95, B3 0.75, B4 0.70, B5 0.40). There are 2 ground-truth cats, so recall's denominator is 2.
2. B1 has IoU 0.82 with G1, at least 0.5: true positive. After one detection, precision is 1/1 = 1.00 and recall is 1/2 = 0.50.
3. B3 has IoU 0.14 with G1 and 0.10 with G2: false positive. Precision falls to 1/2 = 0.50, recall stays 0.50.
4. B4 has IoU 0.83 with G2: true positive. Precision 2/3 = 0.67, recall 2/2 = 1.00. Every cat is now found.
5. B5 has IoU 0.38 with G2, below 0.5 (and G2 is already taken anyway): false positive. Precision 2/4 = 0.50, recall stays 1.00.

A deployed detector applies a **confidence threshold** and returns only boxes scoring at least that value. Each threshold gives one (recall, precision) pair; sweeping the threshold from high to low and plotting the pairs traces the **precision-recall curve**. In the toy, a threshold of 0.5 returns B1, B3 and B4; a threshold of 0.75 returns B1 and B3.

**Animation: Precision and recall at two confidence thresholds**
1. Threshold 0.5: three boxes returned, two are cats. Precision 2/3 = 0.67, recall 2/2 = 1.00.
2. Threshold 0.75: two boxes returned (B1 and B3), one is a cat. Precision 1/2 = 0.50, recall 1/2 = 0.50. Raising the threshold made both worse, because a confident false positive (B3) outranks a real cat (B4).

> **warn:** Raising the confidence threshold does not always raise precision. It only helps if the boxes it removes are mostly false positives. A confidently wrong box, like B3 at 0.75, survives every threshold that keeps it.

**Average precision (AP)** summarizes the whole curve, so it does not depend on one chosen threshold. COCO first makes precision non-increasing: at each recall level it uses the highest precision reached at that recall or any higher recall. This non-increasing version is called the interpolated precision, or the **envelope** of the curve. COCO reads the envelope at 101 recall values $0, 0.01, \ldots, 1$ and averages them; a recall level that is never reached contributes 0.

$$
\mathrm{AP}=\frac{1}{101}\sum_{r\in\{0,0.01,\ldots,1\}}\ \max_{\tilde r\ge r} p(\tilde r)
$$
*101-point interpolated AP, as computed by the COCO evaluation code for one class at one IoU threshold. In words: for each of the 101 recall levels r, take the highest precision reached at recall r or above, then average.*

For the toy after NMS, the envelope is 1.00 for recall up to 0.50 (51 of the 101 points) and 0.67 for recall from 0.51 to 1.00 (50 points). So $\mathrm{AP} = (51 \times 1 + 50 \times 2/3) / 101 = 0.835$.

Without NMS, the duplicate B2 is ranked second and counted as a false positive, the envelope drops to 0.50 after the first hit, and AP falls to 0.752. NMS earns its place on the metric too.

COCO's headline number averages two more things. First, AP is computed at **10 IoU thresholds** from 0.50 to 0.95 in steps of 0.05, which rewards boxes that are placed precisely, not just roughly. Second, it is averaged over all **80 categories**. Papers write the result as AP, as AP@[.5:.95] (the brackets mean IoU thresholds from 0.5 to 0.95), as AP50-95, or as mAP, short for mean average precision, because it is a mean over classes; COCO uses AP and mAP interchangeably. The [COCO detection evaluation page](https://cocodataset.org/#detection-eval) also defines AP at IoU 0.50 (written AP50, the PASCAL VOC metric), at 0.75 (AP75, strict), and AP for small (area below $32^2$ pixels), medium and large (above $96^2$ pixels) objects. All metrics allow at most 100 top-scoring detections per image.

**Animation: Toy AP at each of COCO's 10 IoU thresholds**
1. At IoU 0.50 the toy scores AP 0.835, as computed above.
2. B1 (IoU 0.82) and B4 (IoU 0.83) still count as hits up to a threshold of 0.80, so AP stays 0.835 for the first seven thresholds.
3. At 0.85 and above neither box is precise enough: no true positives, AP 0. The COCO-style average is 7 x 0.835 / 10 = 0.584, much lower than the 0.835 at IoU 0.5.

> **key:** AP measures ranking quality across all thresholds for one class; COCO mAP averages it over 10 IoU thresholds and all classes. When comparing papers, check which one is reported: AP50 and AP@[.5:.95] differ a lot for the same model.

**Quiz:** Two detectors have the same AP at IoU 0.5, but detector X has much higher AP@[.5:.95]. What does that tell you?
A. X finds more objects
B. X is faster
C. X has fewer classes
D. X's boxes are more tightly aligned with the ground truth

*Answer:* D. X's boxes are more tightly aligned with the ground truth. At IoU 0.5 both find and rank objects equally well. The stricter thresholds (up to 0.95) only reward detections whose boxes overlap the truth very closely, so X's advantage is localization precision.

**Quiz:** A detector outputs two boxes on the same cat, both with IoU 0.9 against it. Under COCO matching, how are they scored?
A. Both are true positives
B. The higher-scoring one is a TP and the other is a FP
C. Both are false positives because the match is ambiguous
D. They are averaged into one detection

*Answer:* B. The higher-scoring one is a TP and the other is a FP. Detections are matched in score order and each ground-truth box can be matched only once. The first takes the cat; the second has no unmatched ground truth left, so it is a false positive. This is why duplicates hurt AP.

## Lesson 8: Training and tuning a detector in practice

Most practical detection projects fine-tune a pretrained detector rather than train one from scratch: start from weights already trained on a large dataset (usually COCO) and keep training on your own labeled images, so the network reuses the edges, textures and shapes it has already learned. The [Ultralytics](https://docs.ultralytics.com/modes/train/) library is a common choice: a YOLO model, a dataset description in YAML (a plain-text configuration format; the name stands for YAML Ain't Markup Language) that lists the image folders and class names, and one `train` call.

The data side is where most of the work goes. Each image has a text file with one row per object, `class x_center y_center width height`, with coordinates normalized to $[0, 1]$ and class ids starting at 0. An image with no objects needs no label file, and those background images still teach the model what is *not* an object.

```
from ultralytics import YOLO

# start from pretrained detection weights (checkpoint name as shown in the current docs)
model = YOLO("yolo26n.pt")

# data.yaml lists the train/val image folders and the class names
model.train(data="data.yaml", epochs=100, imgsz=640)

metrics = model.val()
print(metrics.box.map50, metrics.box.map)  # AP at IoU 0.5, and AP@[.5:.95]

results = model.predict("shelf.jpg", conf=0.25, iou=0.7)
for r in results:
    print(r.boxes.xyxy, r.boxes.conf, r.boxes.cls)
```
*A minimal fine-tune, validate and predict loop with the Ultralytics Python API.*

What did that `train` call actually optimize? The [YOLO26 docs](https://docs.ultralytics.com/models/yolo26/) describe a dense, anchor-free detector of the kind built in lesson 4. At `imgsz` 640 it predicts at strides 8, 16 and 32, so its raw output has $80^2 + 40^2 + 20^2 = 8400$ positions per image. Positives are chosen per object from the model's own predictions (STAL, a small-target-aware variant of task-aligned assignment), and the losses are weighted by the `box` (7.5), `cls` (0.5) and `dfl` (1.5) arguments. The box term is CIoU (Complete IoU), an IoU loss of the GIoU family that also penalizes centre distance and aspect-ratio mismatch; on DFL-free YOLO26 the `dfl` term is an L1 loss on box distances.

Two heads are trained together. The **one-to-many** head, used by default, gives several boxes per object and needs NMS. The **one-to-one** head, selected with `nms=False`, gives up to `max_det` boxes per image (1,000 by default when predicting) and no duplicates. Lesson 6 explains why one model carries both.

The documented defaults are worth knowing because they shape results silently:

- **Training**: `epochs` 100, `imgsz` 640 (training images are resized to 640 by 640 pixel squares), `batch` 16, `patience` 100 (early stopping: training stops after 100 epochs with no improvement on validation), `pretrained` True. Augmentation is on by default and covered below.
- **Prediction**: `conf` 0.25 (minimum score), `iou` 0.5 (the NMS threshold; validation uses 0.7), `max_det` 1000 (boxes per image; training and validation use 300), and `agnostic_nms` False (NMS runs within each class).

Note that `iou` here is an NMS setting, not the evaluation threshold from the last lesson.

Labels set the ceiling on AP, so write the labelling rules down before anyone draws a box. The [Ultralytics training tips](https://docs.ultralytics.com/yolov5/tutorials/tips_for_best_training_results/) are blunt:

- **Label every instance** of every class in every image. Partial labelling does not work: an unlabelled object that the model correctly finds is scored as a false positive and trained as background.
- **Tight boxes**: no space between the object and its box. Loose boxes cap how well the model can do at strict IoU thresholds, which is where AP50-95 lives.
- **Background images** with no objects reduce false positives; the tips suggest 0 to 10% of the dataset (COCO has about 1,000, 1% of its images). They need no label file.
- **One occlusion policy.** Decide once whether a half-hidden object gets a box around the visible part or its full extent, and apply it everywhere. The [data annotation guide](https://docs.ultralytics.com/guides/data-collection-and-annotation/) lists consistency among its first rules: a model trained on two policies learns neither cleanly.

**Augmentation**, randomly altering training images to add variety, is on by default and shapes what the model sees. `mosaic` (1.0) combines four training images into one, `scale` (0.5) randomly resizes images, `translate` (0.1) shifts them, `fliplr` (0.5) mirrors half of them, and the `hsv_*` settings jitter color. Together they show the model objects at sizes, positions and lighting it would not otherwise meet. Mosaic is switched off for the last 10 epochs (`close_mosaic`) so training ends on images that look like real inputs.

Small objects need care: random downscaling can push an object below what the finest stride (8 px) can resolve. If small-object recall is poor, first try a larger `imgsz`, tiled training (`tile=True`, lesson 10) or the documented P2 head variant (`yolo26-p2.yaml`, which adds a stride-4 output) before turning augmentation off.

**Animation: A detection project loop**
1. Labels and the split come first. Split by scene or camera, not by random frame, or near-identical frames leak into validation and inflate AP.
2. Fine-tune from pretrained weights, then validate. Track both AP50 (finding objects) and AP50-95 (placing boxes precisely).
3. AP is threshold-free, but deployment is not. Choose the confidence threshold on validation data from the precision-recall tradeoff your application needs.
4. Look at actual mistakes: missed small objects, confusing classes, label errors. Most gains come from fixing data and adding hard examples, then going around the loop again.

**Predict:** Your detector reaches AP50 0.90 on validation, but on site it reports many phantom objects in empty scenes. Validation images were sampled only from frames that contained objects. What is going on?

*Answer:* The validation set contains no empty scenes, so false positives on background were barely measured. Every image had objects to match, and AP rewarded ranking real objects highly.

Add representative empty or background images to validation (and to training, where they act as negatives), then choose the confidence threshold again. A validation set must look like deployment, including the boring frames.

```
from ultralytics import YOLO
from ultralytics.utils.benchmarks import benchmark

model = YOLO("runs/detect/train/weights/best.pt")
onnx_path = model.export(format="onnx", imgsz=640)            # one-to-many head, NMS outside
e2e_path = model.export(format="onnx", imgsz=640, nms=False)  # one-to-one head, no NMS

# speed and accuracy of the exported model on your validation data
benchmark(model="runs/detect/train/weights/best.pt", data="data.yaml", imgsz=640, format="onnx")
```
*Export to ONNX and benchmark it (not run here). Measure at the imgsz you will deploy: the network's compute grows with the number of input pixels.*

Measure speed the way you will deploy: the exported format, the target hardware, the deployment `imgsz`, and including post-processing. Published YOLO speeds usually time the network alone; with the one-to-many head, NMS runs afterwards and its cost depends on how many boxes pass the confidence threshold (lesson 6 has measurements). The YOLO26 docs' speed tables are timed with the NMS-free head.

Evaluation, threshold choice and counting error are worked through end to end in the next lesson.

> **tip:** Image size matters most for small objects. Recall the IoU plot: a few pixels of error destroy IoU on tiny boxes. Training and predicting at a larger `imgsz` gives small objects more pixels, at a cost in speed and memory.

> **key:** The AP number picks the model; the confidence threshold, chosen on validation data that looks like deployment, decides how it behaves.

**Quiz:** You call `model.predict(img, conf=0.25, iou=0.7)` and see two boxes on one car with IoU 0.6 between them. Which change removes the duplicate?
A. Set iou=0.5 so NMS suppresses boxes overlapping by more than 0.5
B. Raise conf to 0.5
C. Set iou=0.9
D. Set max_det=1

*Answer:* A. Set iou=0.5 so NMS suppresses boxes overlapping by more than 0.5. Here `iou` is the NMS threshold: boxes overlapping a higher-scoring box by more than it are removed. At 0.7 a 0.6 overlap survives; at 0.5 it is suppressed. Raising conf might drop the duplicate only if its score is low, and max_det=1 would discard every other car too.

**Quiz:** You fine-tune on shelf photos in which annotators boxed only the products they had time for, about half of each shelf. Validation AP is low and the model seems timid. What is the most likely cause?
A. The confidence threshold is too high
B. Unlabelled products are trained as background and scored as false positives, so the model learns to ignore half the objects
C. Mosaic augmentation is hiding products
D. The imgsz is too small

*Answer:* B. Unlabelled products are trained as background and scored as false positives, so the model learns to ignore half the objects. Partial labelling contradicts itself: identical products are positives in one place and background in another. Training pushes scores down for all of them, and evaluation counts correct detections of unlabelled products as false positives. The fix is to label every instance, or crop images to fully labelled regions.

## Lesson 9: Lab: fine-tune, evaluate with pycocotools, analyse errors with TIDE

This lab runs the whole loop from lesson 8 with the reference tools: convert labels, train, export predictions in COCO's results format, score them with the official COCO evaluation code, split the errors by type, then pick a confidence threshold and measure counting error.

Use any small, permissively licensed dataset you have in COCO format (a few hundred images is enough). So that every output shown here is real, the lesson runs each step on this course's synthetic set: 64 x 64 px images of colored rectangles and circles (2 classes, 8 to 20 px, overlapping) with boxes known exactly, and a 120,000-parameter FCOS-style detector (one stride-4 level, focal loss, GIoU and centerness, as in lesson 4) trained for 150 seconds (1,844 steps of 32 images) on 2 CPU threads. Swap in your dataset and a YOLO26 model and the code is the same, apart from the training call.

**Step 1: labels.** COCO ([Lin et al., 2014](https://arxiv.org/abs/1405.0312)) stores boxes as `[x_min, y_min, width, height]` in pixels with arbitrary category ids; Ultralytics wants one text file per image with `class x_center y_center width height` normalized to $[0, 1]$ and class ids from 0 (lesson 1). Convert, then convert back and compare: on the 300-image test set (1,530 boxes) the round trip below differs from the original by at most 0.00005 px, the rounding of 6 decimals. The classic bug is reading YOLO's centre as the top-left corner; on the first test box that shifts it by half its size, and the misread box has IoU 0.143 with the truth, a guaranteed miss.

```
import json, os

def coco_to_yolo(coco, out_dir):
    """COCO: bbox = [x_min, y_min, width, height] in pixels, category ids arbitrary.
    YOLO: one txt per image, rows 'class x_center y_center width height', normalized, class ids 0..K-1."""
    cats = sorted(c["id"] for c in coco["categories"])
    cls = {cid: k for k, cid in enumerate(cats)}
    imgs = {im["id"]: im for im in coco["images"]}
    rows = {im_id: [] for im_id in imgs}
    for a in coco["annotations"]:
        im = imgs[a["image_id"]]; x, y, w, h = a["bbox"]
        rows[a["image_id"]].append(f"{cls[a['category_id']]} {(x + w / 2) / im['width']:.6f} "
                                   f"{(y + h / 2) / im['height']:.6f} {w / im['width']:.6f} {h / im['height']:.6f}")
    os.makedirs(out_dir, exist_ok=True)
    for im_id, r in rows.items():
        name = os.path.splitext(imgs[im_id]["file_name"])[0] + ".txt"
        if r:  # background images need no label file
            open(os.path.join(out_dir, name), "w").write("\n".join(r) + "\n")
    return cats

def yolo_to_coco_box(row, W, H):
    k, xc, yc, w, h = row.split(); xc, yc, w, h = float(xc) * W, float(yc) * H, float(w) * W, float(h) * H
    return int(k), [xc - w / 2, yc - h / 2, w, h]
```
*COCO JSON to YOLO label files, and one YOLO row back to a COCO box. Images with no annotations get no file, which is how Ultralytics marks background images.*

**Step 2: split and train.** Split by scene, camera or recording session, never by random frame, then fine-tune as in lesson 8 (`model.train(data="data.yaml", epochs=100, imgsz=640)`). **Step 3: predictions in COCO format.** The evaluator wants one record per box: `{"image_id", "category_id", "bbox": [x, y, w, h], "score"}`. Two traps: predict at a *low* confidence threshold, because AP needs the whole ranked list (Ultralytics validation defaults to `conf` 0.001, against 0.25 for predict), and map class ids back to the dataset's category ids. `model.val(save_json=True)` writes such a file for you.

```
import json
from pycocotools.coco import COCO
from pycocotools.cocoeval import COCOeval

records = []
for image_id, path in val_images:                      # your id-to-file list
    r = model.predict(path, conf=0.001, iou=0.7, verbose=False)[0]
    for (x1, y1, x2, y2), s, k in zip(r.boxes.xyxy.tolist(), r.boxes.conf.tolist(), r.boxes.cls.tolist()):
        records.append({"image_id": image_id, "category_id": cat_ids[int(k)],
                        "bbox": [x1, y1, x2 - x1, y2 - y1], "score": s})
json.dump(records, open("preds.json", "w"))

gt = COCO("instances_val.json")
E = COCOeval(gt, gt.loadRes("preds.json"), iouType="bbox")
E.evaluate(); E.accumulate(); E.summarize()            # prints the 12 numbers
```
*Exporting YOLO predictions and running the official evaluator. The pycocotools part is the same for any detector.*

Before trusting any evaluator, feed it a case you computed by hand. On lesson 7's two-cat toy, the official COCO code (cocoeval.py from the cocoapi repository, run here with a pure-Python stand-in for its compiled box-IoU helper) prints AP@[.5:.95] 0.584, AP50 0.835 and AP75 0.835 for the four boxes left after NMS, and 0.527, 0.752, 0.752 with the duplicate B2 left in. Those are exactly the hand-computed values. This course's from-scratch evaluator agrees with the official code on the synthetic test set too: both give AP@[.5:.95] 0.661, AP50 0.906 and AP75 0.756.

The summary on the 300 synthetic test images (1,530 objects):

```
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.661
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.906
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.756
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.661
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = -1.000
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = -1.000
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.303
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.704
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.706
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.706
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = -1.000
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = -1.000
```

Line by line: the first is COCO's headline AP over IoU 0.50 to 0.95; the next two are AP50 and AP75. Then AP for **small** (area under $32^2$ px), **medium** and **large** (over $96^2$) objects: every object here is small, so medium and large print $-1$, COCO's marker for "no objects in this range", not a score. The last six are **average recall** (AR): the recall averaged over the same 10 IoU thresholds when each image may keep only its top 1, 10 or 100 detections, then by size.

How to read this one. AP50 is 0.906 but AP falls to 0.661 and AP75 to 0.756: the detector finds the shapes but places some boxes loosely, which only the strict thresholds punish. AR with 1 detection is 0.303 because COCO applies the limit per image and per class, and images hold about 5 objects of 2 classes, so one box per class can recall well under half of them; AR at 10 (0.704) is already as high as at 100 (0.706), so the 100-box limit costs nothing here. In a crowded dataset, AR@100 below the recall you need is a sign that `max_det` is too low.

**Step 4: why AP is not 1.** [TIDE](https://arxiv.org/abs/2008.08115) (Bolya et al., 2020) assigns every false positive and missed object to one of six types, using a foreground IoU threshold $t_f = 0.5$ and a background threshold $t_b = 0.1$:

1. **Classification**: IoU at least $t_f$ with an object of the *wrong* class.
2. **Localization**: right class, IoU between $t_b$ and $t_f$.
3. **Both**: wrong class and IoU between $t_b$ and $t_f$.
4. **Duplicate**: right class and IoU at least $t_f$, but a higher-scoring box already took that object.
5. **Background**: IoU below $t_b$ with every object.
6. **Missed**: objects no detection found, not already explained by a classification or localization error.

For each type an *oracle* fixes only those errors and recomputes AP; the rise, $\Delta\mathrm{AP}$, is that type's cost. Fixing all of them gives AP 100.

```
from tidecv import TIDE, datasets

tide = TIDE()
tide.evaluate(datasets.COCO("instances_val.json"), datasets.COCOResult("preds.json"), mode=TIDE.BOX)
tide.summarize()   # dAP per error type: Cls, Loc, Both, Dupe, Bkg, Miss
tide.plot()
```
*TIDE on the same two files (tidecv package; not run here).*

**Animation: TIDE error types at confidence 0.3 (counts, not dAP)**
1. TIDE's definitions applied to the 2,047 test boxes scoring at least 0.3 (1,386 of them true positives) and the 1,530 objects. Duplicates (249) and localization errors (248) lead; no box is pure background.

The counts above are not TIDE's $\Delta\mathrm{AP}$, which weighs each error by where it falls in the ranking, but they already say what to fix: duplicates point at NMS or the label assignment, localization errors at box quality (the AP50 to AP75 drop), and classification errors (159) at rectangles and circles being confused.

**Step 5: choose the confidence threshold on validation.** Say the application needs precision of at least 0.95. Sweep thresholds on a validation set (here 300 more images) and take the lowest one that meets the target, which keeps the most recall:

**Animation: Choosing the confidence threshold on validation**
1. Validation precision at each confidence threshold. With a 0.95 target, 0.5 is the lowest threshold that reaches it (0.967); 0.4 gives only 0.837.
2. Recall at the same thresholds: 0.848 at 0.5. Moving to 0.6 buys 0.028 precision and costs 0.174 recall, and at 0.7 the detector finds about a third of the objects.

**Step 6: counting error on test.** Apply the chosen threshold, 0.5, to the untouched test split and compare counts per image with the truth: MAE 0.747 objects per image (mean absolute error: the average of the absolute count errors; images hold 5.1 on average), RMSE 1.206 (root mean squared error, which weights big misses more; lesson 11 works both through) and mean signed error $-0.633$, an undercount, as expected when precision (0.962 on test) is higher than recall (0.842). At 0.4 the mean signed error is only $+0.477$, yet MAE is worse (0.830): misses and false positives cancel in the total but not per image. Report MAE and the signed bias together.

**Predict:** Validation AP50 goes up after you add 200 new training images, but test count MAE gets worse. Is that a contradiction?

*Answer:* No. AP scores the whole ranked list across all thresholds; the count uses one threshold. If the new model's scores shifted (for example, it became more confident overall), the old threshold now lets through more false positives, or cuts more true objects, even though the ranking improved.

Re-pick the threshold on validation for every new model, then measure count error on the test split. Never carry a threshold over from a previous model.

> **warn:** Two silent ways to get a wrong AP: predicting with a high `conf` (the curve is truncated, so AP drops) and category-id mismatches (every box is a false positive of the wrong class). If AP is near zero, check the ids first.

> **key:** Evaluate with the reference code, after checking it on a hand-computed case; read all 12 numbers, not just AP; use TIDE's error types to decide what to fix; and choose the confidence threshold on validation for the precision or count accuracy you need, then report count error on test.

**Quiz:** Your COCOeval summary shows AP50 0.88 but AP@[.5:.95] 0.41, and AR@10 equals AR@100. Which TIDE error type do you expect to dominate?
A. Missed ground truth, because max_det is too low
B. Background errors
C. Classification errors
D. Localization errors: objects are found but boxes are loose

*Answer:* D. Localization errors: objects are found but boxes are loose. A large gap between AP50 and AP@[.5:.95] means detections that count at IoU 0.5 stop counting at stricter thresholds, which is TIDE's localization error. AR@10 equal to AR@100 rules out the detection cap. Fix box quality: tighter labels, an IoU-based box loss, higher resolution.

## Lesson 10: Small objects in big images: resolution and tiled inference

Drone footage, satellite tiles and shelf photos are much larger than a detector's input, and the objects in them are a few pixels wide. A detector run at `imgsz` 640 first resizes the whole image so its long side is 640 px.

Take a $4000 \times 3000$ drone photo and a 20 px car. The scale factor is $640 / 4000 = 0.16$, so the image becomes $640 \times 480$ and the car becomes $20 \times 0.16 = 3.2$ px, 0.4 of one cell on the finest stride-8 map. Lesson 1's IoU slider showed a 10 px box failing at a 4 px error; a 3 px box is down to IoU 0.5 after a 1 px shift. No amount of training fixes information the resize threw away.

**Animation: What resizing to 640 does to a 20 px object**
1. The original drone image is 4000 px wide and the car 20 px long.
2. Resize so the long side is 640: scale 0.16. The image becomes 640 x 480 and the car 3.2 px, which is 0.4 of a cell on the finest stride-8 map.
3. Cut the image into 640 px tiles instead and run each at full resolution: the car stays 20 px, 2.5 cells wide, as it was in training-sized images.

**SAHI** (Slicing Aided Hyper Inference, [Akyon et al., 2022](https://arxiv.org/abs/2202.06934)) makes tiling a generic wrapper around any detector. The image is sliced into overlapping patches; each patch is resized (keeping its aspect ratio) and run through the detector independently; the boxes are shifted back into full-image coordinates; an optional full-image pass catches objects too large for a tile; and everything is merged. In the paper the merge is NMS with a matching threshold of 0.5.

On the VisDrone aerial benchmark, slicing alone raised AP50 by 6.8, 5.1 and 5.3 points for three detectors (FCOS, VFNet and TOOD), and adding **slicing-aided fine-tuning**, training on patches as well as full images, brought the totals to 12.7, 13.4 and 14.5 points. A 25% overlap between patches helped small and medium objects but slightly hurt large ones, through false positives from slices that see only part of a big object.

**Animation: Sliced inference: slice, detect, shift back, merge**
1. Slice the full image into overlapping tiles. The overlap makes sure every object lies wholly inside at least one tile, if it is smaller than the overlap.
2. Run the detector on each tile at full resolution, then add the tile's offset to every box to get full-image coordinates.
3. Optionally also run the detector once on the resized full image, for large objects that no tile contains whole.
4. Merge: objects in an overlap are detected by two tiles, and objects cut by a tile edge give partial boxes. Without a merge step every one of them is counted twice.

Merging is subtler than it looks. Take a 300 px wide object, (400, 300, 700, 380), and two tiles side by side: the left one ends at $x = 640$, the right one starts at $x = 512$. The left tile sees (400, 300, 640, 380), the right tile sees (512, 300, 700, 380). Their IoU is $10240 / 24000 = 0.43$, below a 0.5 NMS threshold, so NMS keeps both and the object is counted twice.

Measure overlap relative to the *smaller* box instead, **intersection over smaller (IoS)**: $10240 / 15040 = 0.68$. And instead of deleting one box, **merge** them into their union, (400, 300, 700, 380), which here is exactly the object. The SAHI library's `get_sliced_prediction` defaults to that: greedy non-maximum merging (`GREEDYNMM`) with the `IOS` metric at 0.5, plus a standard full-image prediction.

**Animation: Two partial boxes of one object cut by a tile border**
1. IoU of the two partial boxes is 0.43. At an NMS threshold of 0.5 they are not duplicates, so both survive and one object is counted twice.
2. Intersection over the smaller box is 0.68, above 0.5: they are matched and merged into their union, which recovers the full object box (IoU 1.0 with the truth).

```
from sahi import AutoDetectionModel
from sahi.predict import get_sliced_prediction

model = AutoDetectionModel.from_pretrained(model_type="ultralytics", model_path="yolo26n.pt",
                                           confidence_threshold=0.3, device="cpu")
result = get_sliced_prediction("drone.jpg", model, slice_height=640, slice_width=640,
                               overlap_height_ratio=0.2, overlap_width_ratio=0.2)
print(len(result.object_prediction_list), "objects")

# Ultralytics can also tile natively, in training, validation and prediction:
#   yolo train model=yolo26n.pt data=data.yaml tile=True tile_overlap=0.2
#   yolo predict model=yolo26n.pt source=drone.jpg tile=True
```
*Sliced inference with SAHI around a YOLO26 model (from the Ultralytics SAHI guide; not run here). That guide is now marked deprecated in favor of Ultralytics' own tile and tile_overlap (default 0.2) arguments, which train, val and predict all accept.*

Tiling costs forward passes. With tile size $t$ and overlap fraction $o$ the step is $s = t(1 - o)$, and an image side of length $L$ needs $\lceil (L - t)/s \rceil + 1$ tiles. For the $4000 \times 3000$ photo with 640 px tiles and 20% overlap ($s = 512$): $\lceil 3360/512 \rceil + 1 = 8$ across and $\lceil 2360/512 \rceil + 1 = 6$ down, 48 tiles, plus one full-image pass: 49 forward passes instead of 1. Batching tiles helps throughput, not the work. Training on tiles too (slicing-aided fine-tuning) matters because a model trained only on resized full images has rarely seen objects at tile scale.

Lab: 60 images of $128 \times 128$ px, each with 15 to 30 shapes of 8 to 14 px (1,302 objects in all), and the small FCOS-style detector from lesson 9, which was trained on $64 \times 64$ images. Five ways to run it, all keeping boxes with score at least 0.3:

```
method                              AP50    TP   missed    FP   count error/img
full image, downscaled 2x          0.102   405     897    339       -9.30
full image, native resolution      0.935  1262      40    233       +3.22
9 tiles of 64 px, no merge         0.542  1276      26   2656      +43.83
9 tiles, NMS at IoU 0.5            0.915  1261      41    636       +9.92
9 tiles, greedy merge at IoS 0.5   0.852  1178     124    343       +3.65
```

Halving the resolution loses two thirds of the objects. Tiles at full resolution find them again, and the merge decides the count. The toy detector is fully convolutional, so it can also run on the whole 128 px image (the equivalent of raising `imgsz`); a deployed model often cannot, for memory or a fixed export size, and tiling gets close to it. IoS merging costs some AP here (0.852 against 0.915), because with objects this close it sometimes fuses two neighbours into one box (124 missed against 41).

Aerial benchmarks often change the box itself: [DOTA](https://arxiv.org/abs/1711.10398) (Xia et al., CVPR 2018) labels 188,282 instances in 2,806 aerial images of up to about 4000 x 4000 px with **oriented bounding boxes** (four corner points), because axis-aligned boxes around tilted, tightly packed objects overlap so much that detectors cannot tell them apart. Its OBB task therefore scores and suppresses detections by the overlap of the rotated boxes (rotated IoU), after cropping 1024 px patches at stride 512 and merging them, the tiling of this lesson. Ultralytics' [OBB models](https://docs.ultralytics.com/tasks/obb/), pretrained on DOTAv1, predict center, size and angle (xywhr) and use a probabilistic IoU between rotated boxes.

**Animation: Tiling a small-object image: AP50 and count error**
1. AP50 for each way of running the same detector. Downscaling by 2 drops it to 0.10; tiles at full resolution with IoU-NMS merging recover 0.92.
2. Count MAE per image (about 22 objects each). Unmerged tiles count overlap objects twice or more; IoU-NMS leaves border fragments (+9.9 per image); IoS merging gets to 3.7, close to one full-resolution pass (3.3).

> **warn:** Tiling without merging inflates counts: every object in an overlap band, and every object cut by a tile edge, is detected twice. Plain IoU-based NMS does not fully fix it, because two partial boxes of one object can overlap by IoU well under 0.5. Merge with intersection over smaller, and measure counts on full images, not per tile.

> **key:** When objects are a few pixels wide after resizing, do not resize: slice the image into overlapping tiles, detect per tile at full resolution, shift boxes back, and merge with intersection-over-smaller matching. Pay for it in forward passes, and fine-tune on tiles too.

**Quiz:** A 6000 x 4000 image is processed with 640 px tiles at 25% overlap (step 480 px). How many tiles does it take, without a full-image pass?
A. 48
B. 70
C. 104
D. 117

*Answer:* C. 104. Across: ceil((6000 - 640) / 480) + 1 = ceil(11.17) + 1 = 13. Down: ceil((4000 - 640) / 480) + 1 = 7 + 1 = 8. That is 13 x 8 = 104 forward passes, about 100 times the work of one resized pass, which is the price of keeping small objects at full resolution.

## Lesson 11: Counting objects without video: detection versus density maps

**Counting by detection** is the obvious approach: run the detector, apply NMS and a confidence threshold, and count the boxes. It also tells you *where* each counted object is, which helps for auditing. Its weakness is that every detection error becomes a counting error.

**Predict:** In the toy (2 real cats), how many cats does counting by detection report at confidence threshold 0.5, and at 0.75?

*Answer:* At 0.5 the surviving boxes are B1, B3 and B4: a count of **3**, one too many. At 0.75 they are B1 and B3: a count of **2**, which is correct, yet one of the two boxes (B3) is not a cat and cat 2 is missed.

A right count can hide two errors that cancel: a false positive and a false negative. Always evaluate the boxes (precision and recall), not only the count, or the count will break the day the errors stop cancelling.

In dense crowds, detection breaks down: people are tiny, heavily occluded, and overlap so much that NMS deletes true boxes. [Lempitsky and Zisserman](https://www.robots.ox.ac.uk/~vgg/publications/2010/Lempitsky10b/lempitsky10b.pdf), in a 2010 paper at NIPS (the Neural Information Processing Systems conference, now NeurIPS), proposed to *evade the hard task of learning to detect and localize individual object instances*. Training images are annotated with one **dot** per object, and the model learns an image **density**: a map with one non-negative value per pixel, whose sum (its integral) over any region gives the count of objects in that region.

$$
F(x)=\sum_{i=1}^{N}\delta(x-x_i)*G_{\sigma_i}(x),\qquad \text{count}(R)=\sum_{x\in R}F(x)
$$
*The target density as CSRNet, covered below, builds it: delta puts a spike of total 1 at each dot x_i, and the star (convolution) spreads it into a Gaussian kernel, a bell-shaped blob of width sigma, so the whole map sums to the number of objects N.*

**Animation: A 6 x 6 density map for three people**
1. One person's dot, spread by a Gaussian (sigma 0.8 cells) and normalized so the kernel's cells sum to exactly 1.00. Shown rounded to 2 decimals.
2. Add two more people standing close together at the lower right. Their kernels overlap and add up, peaking at 0.43, even though no single person could be cleanly boxed.
3. The count is the sum of all cells: exactly 3.00 (the rounded values shown add to 2.98). No boxes, no NMS, no threshold.
4. Region counts are partial sums. The left three columns hold 0.99 and the right three 2.01 (the rounded cells shown add to 0.97 and 2.01). Counts become real-valued estimates, not integers.

**CSRNet** (Congested Scene Recognition Network, [Li et al., 2018](https://arxiv.org/abs/1802.10062)) is a widely used deep version. It uses the first layers of VGG-16 (a classic 16-layer image classification CNN from Oxford's Visual Geometry Group) as a front end and a stack of **dilated convolutions** as a back end.

A dilated convolution spaces its filter taps apart: a 3 x 3 filter with dilation rate 2 covers a 5 x 5 patch with the same 9 weights. Stacking them enlarges the receptive field (the patch of the input that one output value depends on) without pooling (downsampling that shrinks the map), so the output density map keeps spatial resolution. Ground-truth maps use **geometry-adaptive kernels** for crowded scenes: each dot's Gaussian has $\sigma_i = \beta \bar d_i$, where $\bar d_i$ is the average distance to its $k = 3$ nearest neighbors and $\beta = 0.3$, so heads that are close together (and therefore small in the image) get narrow kernels. Sparser datasets use a fixed $\sigma$.

How does a dot become a training target? Before training, every annotated head $x_i$ is turned into a Gaussian with the geometry-adaptive $\sigma_i$ above, and the Gaussians are summed into a target map $Z^{GT}$ that integrates to the head count. CSRNet's output is $1/8$ of the input size, because its VGG front end keeps three of VGG-16's pooling layers; the paper uses bilinear interpolation by a factor of 8 to bring maps back to input resolution. Whatever the resolution, the target and prediction must be compared at the same size with the total preserved, or the count drifts.

The loss is the plain squared (Euclidean) distance between the two maps, averaged over the batch. Training is otherwise ordinary: the first 10 convolutional layers come from a pretrained VGG-16, the rest start from a Gaussian with standard deviation 0.01, SGD runs at a fixed learning rate of $10^{-6}$, and each training image is cut into 9 patches a quarter of its size (the four quarters plus five random crops), mirrored to double the set.

$$
L(\Theta)=\frac{1}{2N}\sum_{i=1}^{N}\big\lVert Z(X_i;\Theta)-Z_i^{GT}\big\rVert_2^2
$$
*CSRNet's training loss: N images in the batch, X_i the image, Z(X_i; Theta) the predicted density map, Z_i^GT the target map. Every pixel is a regression target, so even a single image gives thousands of supervised values.*

Counting models are scored per image on the count alone, $C_i$ predicted against $C_i^{GT}$. The **MAE** (mean absolute error) averages $|C_i - C_i^{GT}|$. Crowd-counting papers, CSRNet included, also report a column they call **MSE** that is actually the *root* of the mean squared error, $\sqrt{\frac{1}{N}\sum (C_i - C_i^{GT})^2}$, so it is in people, not people squared. Because it squares errors first, it punishes a few large misses far more than MAE does.

Five test images with true counts 12, 30, 45, 8 and 60 and predictions 10, 33, 40, 8 and 75: the errors are 2, 3, 5, 0 and 15. MAE is 25 / 5 = 5.0. RMSE is $\sqrt{(4 + 9 + 25 + 0 + 225)/5} = \sqrt{52.6} = 7.25$. One bad image (the 60-person one) supplies 225 of the 263 squared units.

**Animation: Five images: absolute and squared count errors**
1. Absolute errors per image. Their mean is the MAE, 5.0: every person miscounted costs the same.
2. Squared errors: 4, 9, 25, 0, 225. Their mean is 52.6 and its square root, the RMSE (the papers' 'MSE'), is 7.25. Image 5 alone is 86% of the total, so RMSE is the metric that notices rare big failures.

Lab: does detection really undercount crowds? A density counter with the same small backbone as lesson 9's detector, but one output channel at stride 4, was trained for 120 s on 2 CPU threads with CSRNet's loss, on the same kind of synthetic images (2 to 14 shapes each). Its targets are the dots spread by a fixed Gaussian ($\sigma$ = 2 px) and summed per stride-4 cell, so each map sums to the object count. It is compared with counting the detector's boxes at confidence 0.5 and NMS 0.5, the threshold lesson 9 picked on validation:

```
scene (100 images each)     objects/img   detection MAE   bias    density MAE   bias
sparse, 2-6                      4.3           0.47      -0.37        0.73     +0.65
busy, 8-14                      11.1           3.84      -3.84        1.08     +0.50
crowded, 14-22                  17.7           8.58      -8.58        1.61     -1.25
packed, 24-34, smaller          28.8          17.13     -17.13        8.12     -8.12
```

Detection wins on sparse images and then undercounts more and more as objects overlap, as partly hidden objects score low or are suppressed by NMS next to their neighbours (lesson 6's crowd lab). The density map stays within about 1.6 per image even on the crowded set, which already goes past its 2 to 14 training range, then fails too on the packed set, which has twice as many and smaller objects as anything in training. Change the detector's thresholds to confidence 0.3 and NMS 0.6 and the same detector *overcounts* the crowded set by 9.9 per image, through duplicates; the density count has no threshold to tune.

**Animation: Count MAE by crowd level: detection versus a density map**
1. Counting boxes (confidence 0.5, NMS 0.5): count MAE per image grows from 0.47 to 17.1 as scenes fill up, and almost every error is an undercount.
2. Summing the density map: MAE 0.73 to 1.61 through the crowded set. It is worse than detection only on sparse images, and fails on the packed set, which is denser than its training data.

> **warn:** A density map gives a number, not a list of objects. You cannot crop, identify or follow an individual from it, and the count is real-valued. Use it when objects are too dense to box, not as a default.

Classic density models count one category they were trained on, such as heads. **Class-agnostic counting** asks for a count of *anything*, given a few examples. [Learning to Count Everything](https://arxiv.org/abs/2104.08391) (Ranjan et al., 2021) frames it as few-shot counting: the input is an image plus about three **exemplar boxes** drawn around instances of the target, and the output is a density map for that category. They released FSC-147, 6,135 images across 147 categories, each with dots on every object and three exemplar boxes.

Their FamNet extracts multi-scale features with an ImageNet-pretrained network, correlates the exemplars' features with the whole image's, and predicts the density from those correlation maps. At test time it also adapts to the new category with a few gradient steps on losses built from the exemplars themselves. The practical use: count a category you have no training set for by drawing three boxes.

> **key:** Pick the counting method by scene: detection when objects are separable and you need locations, density maps for dense crowds where boxes fail, and tracking plus line or region events for video, where the same object appears in many frames.

**Quiz:** You must count about 3000 people in a single aerial photo of a festival crowd, where each head is a few pixels wide. Which approach fits best?
A. A detector with NMS at IoU 0.5, counting boxes
B. SORT tracking with line crossings
C. A density-map model such as CSRNet, summing the predicted map
D. Raising the detector's confidence threshold

*Answer:* C. A density-map model such as CSRNet, summing the predicted map. Tiny, overlapping heads are exactly where detection and NMS fail, and tracking needs video. A density model trained on dot annotations estimates the count by integrating the map, and regional sums still show where the crowd is densest.

**Quiz:** Two counting models have the same MAE on a test set of 100 crowd images. Model A has RMSE 12 and model B has RMSE 30. What does that tell you?
A. B makes occasional very large errors; A's errors are more uniform
B. B is better because a larger RMSE means more confidence
C. They are equivalent; RMSE adds no information beyond MAE
D. A overcounts and B undercounts

*Answer:* A. B makes occasional very large errors; A's errors are more uniform. RMSE squares errors before averaging, so at equal MAE a much larger RMSE means the error is concentrated in a few images with big misses. Neither metric has a sign, so they cannot say which way a model errs; look at the mean signed error for that.

## Lesson 12: Tracking for counting: SORT, ByteTrack, lifecycle and MOT metrics

In **video**, summing per-frame detections counts the same object once per frame. You need **tracking**: linking detections over time into identities. [SORT](https://arxiv.org/abs/1602.00763) (Simple Online and Realtime Tracking, Bewley et al., 2016) is the minimal recipe. Each track's box is predicted forward with a constant-velocity **Kalman filter**. A Kalman filter keeps an estimate of each track's state (its box and how fast it moves) together with how uncertain that estimate is. Each frame it predicts the state forward assuming constant velocity, then blends in the matched detection, giving more weight to whichever of prediction and measurement is less uncertain.

The one-dimensional Kalman filter (built step by step in lesson 7 of the separate streaming-sensor-pipelines course) keeps an estimate $\hat x$ with variance $P$. A predict step $P^- = P + Q$ adds $Q$, the variance of the true value's drift per frame, and a gain $K = P^-/(P^- + R)$, with $R$ the measurement noise variance, weighs the new reading against the prediction. Tracking uses the same two steps with a *vector* state and matrices ([Welch and Bishop](https://techreports.cs.unc.edu/papers/95-041.pdf) give the general form). SORT's state for one box is $x = [u, v, s, r, \dot u, \dot v, \dot s]$: centre $(u, v)$, area $s$, aspect ratio $r$ (assumed constant), and the velocities of centre and area. The transition matrix $F$ adds each velocity to its position every frame, which is the constant-velocity assumption, and $H$ picks out the four box numbers a detection measures. The reference code (abewley/sort) gives the unmeasured velocities a large starting variance, matches with IoU at least 0.3, and defaults to `max_age` 1 and `min_hits` 3 (matched frames before a track is reported).

$$
\text{predict: } x^-=Fx,\;\; P^-=FP F^{\top}+Q\qquad \text{update: } K=P^-H^{\top}(HP^-H^{\top}+R)^{-1},\;\; x\leftarrow x^-+K(z-Hx^-),\;\; P\leftarrow(I-KH)P^-
$$
*The 1-D filter with matrices. z is the detected box as (u, v, s, r). The velocities are never measured; the filter infers them from how successive detections move, which is what lets a track coast through a missed frame.*

The cost between predicted tracks and new detections is based on IoU, and the Hungarian algorithm assigns them, rejecting matches with IoU below a minimum. Unmatched detections start new tracks; tracks with no detection for $T_{\text{Lost}}$ frames are deleted ($T_{\text{Lost}} = 1$ in the paper), and an object that reappears gets a new identity. SORT updates at 260 Hz (260 frames per second), so the detector dominates the cost.

**Animation: Counting two cars over six frames (frames 1 to 6)**
1. A camera watches a road with a counting line. Two cars pass. Each frame we can sum boxes, count unique track IDs, or count line crossings.
2. Frames 1 to 3: car A (ID 1) appears and crosses the line in frame 2; car B (ID 2) appears in frame 2. Summing boxes already says 4 cars.
3. Frame 4: car B crosses the line, so the line count reaches 2. Frame 5: the detector misses B. With T_Lost = 1, track 2 is deleted.
4. Frame 6: B is detected again and gets a new ID 3. Box sum says 6, unique IDs say 3, the line count correctly says 2 because ID 3 is already past the line.

**Predict:** SORT, like most trackers of its time, throws away detections below a confidence threshold (often 0.5) before association. Car B in the toy above was missed in frame 5. Suppose the detector did see it, with score 0.3, because it was half hidden. What would keeping that box change?

*Answer:* The track would survive. A score of 0.3 is below the threshold, so SORT never sees the box, track 2 goes unmatched, and with $T_{\text{Lost}} = 1$ it is deleted; car B returns as ID 3. If the 0.3 box were allowed to match the *existing* track (whose Kalman prediction sits right on it), there is no gap, no new ID, and the identity count stays at 2.

The catch is that most low-score boxes are background. Letting them start new tracks would add false objects. ByteTrack's answer is to use them only to extend tracks that already exist.

**ByteTrack** ([Zhang et al., 2022](https://arxiv.org/abs/2110.06864)) associates *every* detection box, in two stages. Split the boxes by score at a threshold $\tau$ (0.6 in the paper):

1. Match high-score boxes to all tracks (including recently lost ones) by IoU or appearance, with the Hungarian algorithm; in the paper's setup a match with IoU below 0.2 is rejected.
2. Match the tracks left over to the **low-score** boxes, by IoU only, since occluded or blurred boxes have unreliable appearance. Low-score boxes that match nothing are deleted as background.
3. Start new tracks only from unmatched *high-score* boxes. Keep unmatched tracks as lost for 30 frames before deleting them.

With a YOLOX detector, ByteTrack reported 80.3 MOTA, 77.3 IDF1 and 63.1 HOTA on the MOT17 test set at 30 fps on one V100 GPU.

Lab: a simulated road, 320 px wide, with a counting line at $x = 150$. Each of 20 videos has 8 boxes moving right at constant speeds in 3 lanes; faster ones overtake slower ones in the same lane, so boxes overlap and one of the pair is occluded. The detector is simulated from the true boxes: 1.5 px of jitter, 5% random misses, scores 0.75 to 0.95 when visible and 0.15 to 0.45 while occluded. The same detections feed four trackers, and each is scored against the truth: ID switches, track IDs created, line crossings counted, MOTA and IDF1 (defined below). The function is the per-frame step of the BYTE variant (BYTE is the ByteTrack paper's name for its two-stage association); the others drop stage 2, the Kalman filter, or the 30-frame buffer.

```
def step(tracks, dets, high=0.5, low=0.1, buffer=30, line_x=150.0):
    """One frame of BYTE-style association. dets: list of (box, score)."""
    preds = [t.predicted() for t in tracks]            # Kalman predict (SORT model)
    hi = [d for d in dets if d[1] >= high]
    lo = [d for d in dets if low <= d[1] < high]
    pairs, left, new = match(preds, [b for b, _ in hi], iou_thr=0.3)
    for i, j in pairs:                                  # stage 1: confident boxes
        tracks[i].update(hi[j][0])
    p2, still, _ = match([preds[i] for i in left], [b for b, _ in lo], iou_thr=0.5)
    for i, j in p2:                                     # stage 2: weak boxes rescue
        tracks[left[i]].update(lo[j][0])                # tracks that stage 1 left over
    for i in set(left) - {left[i] for i, _ in p2}:
        tracks[i].lost += 1
    tracks += [Track(hi[j][0]) for j in new]            # only confident boxes start tracks
    tracks[:] = [t for t in tracks if t.lost <= buffer]
    crossings = 0
    for t in tracks:                                    # count each track once, left to right
        if t.lost == 0:
            cx = (t.last[0] + t.last[2]) / 2
            if t.prev_cx is not None and t.prev_cx < line_x <= cx and not t.counted:
                crossings += 1; t.counted = True
            t.prev_cx = cx
    return crossings
```
*The per-frame step of the lab's BYTE tracker (an excerpt: match is IoU plus the Hungarian algorithm, Track wraps the SORT Kalman filter). The full script also simulates the road and scores the tracks.*

Output (20 videos, 160 objects, 144 true line crossings):

```
tracker                              ID sw  IDs  crossings  |count err|  MOTA   IDF1
IoU only, no motion, drop after 1      47   177     117          27     0.778  0.835
SORT (Kalman), drop after 1            45   178     117          27     0.778  0.844
SORT (Kalman), keep lost 30 frames     35   161     122          22     0.779  0.867
BYTE: + low-score stage, 30 frames     58   156     135           9     0.857  0.909
```

Keeping lost tracks for 30 frames cuts fragmentation. The low-score second stage does the most for counting: the count error falls from 22 to 9, because occluded cars keep their track while they cross the line. A Kalman filter alone barely helps here, because these boxes move a few pixels per frame and overlap their previous position anyway.

**Animation: One video (seed 0): which track ID follows three of the cars**
1. Ground truth. Car 3 is occluded (detector score below 0.5) from frame 72, car 5 from frame 34, car 6 for its first 10 frames. Dark blocks mark when each is hidden.
2. SORT, tracks dropped after 1 missed frame: car 5 loses ID 4 at frame 34 and is untracked for frames 34 to 64; at frame 65 ID 2, car 3's track, jumps onto it for 2 frames. 7 of 8 crossings counted.
3. SORT keeping lost tracks 30 frames: car 3 flickers to ID 4 at frame 61, a swap with car 5's old track. Line count 8 of 8, but 3 ID switches in this video.
4. BYTE: low-score boxes keep cars 3 and 5 on their own tracks to the end: 0 ID switches, 8 of 8 crossings. Car 6 starts late: a low-score box never starts a track. Single missed frames (car 5 at 47, 51, 69, 78) are not drawn.

One number went the wrong way: BYTE made *more* ID switches overall (58 against 35). Splitting them shows why. Switches to an ID that had never followed another car (mostly broken tracks) fell from 21 to 16, but **swaps**, where a track jumps to an identity that had already followed another car, rose from 14 to 42. When one car passes behind another, the hidden car's weak box sits almost on top of the visible car's box, and IoU alone cannot tell which is which. The paper's real-data results improved ID switches, but this simulation has no appearance cue at all.

The fix for swaps is appearance: compare a small embedding of each box's pixels with each track's history. Learning those embeddings, and mixing appearance with motion cost as DeepSORT and StrongSORT do, is taught in the metric-learning-reid course.

Every tracker has lifecycle settings, and each one moves the count. The Ultralytics `bytetrack.yaml` defaults are a good map of them:

- `track_high_thresh` 0.25: boxes at or above it enter stage 1. Higher means cleaner matches but more fragments.
- `track_low_thresh` 0.1: boxes between this and the high threshold can only rescue existing tracks.
- `new_track_thresh` 0.25: the score needed to *start* a track. Too low and background flicker becomes phantom objects (overcount); too high and objects that enter occluded are never counted.
- `track_buffer` 30: frames a lost track is kept. Longer survives occlusion but risks attaching the old ID to a different object.
- `match_thresh` 0.8: a limit on the association cost (1 minus IoU, possibly fused with score), so higher is more lenient.

$$
\mathrm{MOTA}=1-\frac{\mathrm{FN}+\mathrm{FP}+\mathrm{IDSW}}{\mathrm{GT}}\qquad \mathrm{IDF1}=\frac{\mathrm{IDTP}}{\mathrm{IDTP}+\tfrac12\mathrm{IDFN}+\tfrac12\mathrm{IDFP}}\qquad \mathrm{HOTA}_{\alpha}=\sqrt{\mathrm{DetA}_{\alpha}\cdot\mathrm{AssA}_{\alpha}}
$$
*Sums run over all frames. GT counts ground-truth boxes; IDTP counts boxes whose track is the one globally assigned to that object. HOTA is averaged over IoU thresholds alpha from 0.05 to 0.95.*

**MOTA** (from the CLEAR MOT metrics) subtracts every miss, false box and **ID switch** (an object whose matched track ID changes) from the ground-truth box count. Misses and false boxes are far more numerous than switches, so MOTA mostly measures detection. **IDF1** ([Ristani et al., 2016](https://arxiv.org/abs/1609.01775)) first assigns each true object to one track for the whole video, then scores boxes as an F1 over that fixed assignment, so it rewards keeping identities. **HOTA** ([Luiten et al., 2021](https://arxiv.org/abs/2009.07736)) splits the two explicitly: $\mathrm{DetA} = \mathrm{TP}/(\mathrm{TP} + \mathrm{FN} + \mathrm{FP})$ for detection, and AssA, the average over matched boxes of how well their predicted and true trajectories overlap, for association.

For counting, measure what you report: count error per interval (say per 5 minutes) against a hand-counted video. A better tracking metric is not automatically a better count; in the lab, BYTE raised IDF1 and cut count error while making more identity swaps.

Three details make line counting robust. Use a fixed reference point per box; for people or vehicles seen from above at an angle, the **bottom centre** sits on the ground plane where the line is drawn, while the box centre drifts with height. Decide the side with a cross product: for a line from $A$ to $B$ and point $P$, the sign of $(B_x - A_x)(P_y - A_y) - (B_y - A_y)(P_x - A_x)$ says which side $P$ is on, and a sign change between frames is a crossing whose direction (IN or OUT) is the new sign. And **debounce**: count a track at most once per direction, or require the point to move a few pixels past the line, so an object loitering on the line is not counted at every jitter.

This is why practical tools count **events** rather than boxes. The Ultralytics [object counting](https://docs.ultralytics.com/guides/object-counting/) solution takes a line (two points) or a polygon region, tracks each object across frames, and tallies IN and OUT counts when tracked objects cross the line or pass through the region; pass the ByteTrack settings file to get the tracker tuned in this lesson, since the library's default tracker is different.

```
import cv2
from ultralytics import solutions

cap = cv2.VideoCapture("road.mp4")
counter = solutions.ObjectCounter(
    model="yolo26n.pt",
    region=[(20, 400), (1080, 400)],  # two points: a counting line
    tracker="bytetrack.yaml",  # the library's default tracker is different
    show=False,
)
while cap.isOpened():
    ok, frame = cap.read()
    if not ok:
        break
    results = counter(frame)  # detect, track, update IN/OUT counts
cap.release()
```
*Line-crossing counting with the Ultralytics ObjectCounter solution (adapted from the docs example).*

> **key:** Counting in video is tracking plus events: a motion model (constant-velocity Kalman) bridges short gaps, low-score detections should extend existing tracks rather than be thrown away, lifecycle thresholds decide what starts and ends a track, and crossings are counted once per track.

**Quiz:** A store counts visitors by summing per-frame person detections over an hour of 30 fps video. What is the main problem?
A. NMS removes too many people
B. The density map is not normalized
C. COCO AP is too low
D. Each person is counted once per frame they are visible, so the total measures person-frames, not people

*Answer:* D. Each person is counted once per frame they are visible, so the total measures person-frames, not people. A person visible for 10 seconds appears in about 300 frames and adds about 300 to the sum. Tracking links those detections into one identity, and counting entries (line or region crossings) gives a count of people.

**Quiz:** Why does crossing-line counting tolerate the ID switch in the toy, while unique-ID counting does not?
A. The Kalman filter recovers the old ID
B. The new ID appeared after the car had already crossed, and only crossings are counted
C. Line counting ignores the detector
D. Unique-ID counting uses density maps

*Answer:* B. The new ID appeared after the car had already crossed, and only crossings are counted. The car crossed the line as ID 2 and was counted then. When it was re-detected as ID 3 it was already past the line, so it produced no new crossing. Unique-ID counting simply counts identities, so a broken track adds a phantom object. An ID switch right at the line can still cause a miss or double count.

**Quiz:** A ByteTrack-style counter overcounts at a doorway: flickering low-confidence boxes on a poster keep becoming new 'people' who then cross the line. Which setting is the first to raise?
A. track_buffer
B. new_track_thresh
C. track_low_thresh, so fewer boxes enter stage 2
D. The Kalman process noise

*Answer:* B. new_track_thresh. Phantom objects are new tracks born from weak boxes. new_track_thresh is the score a box needs to start a track; raising it stops background flicker from creating identities. track_low_thresh only affects which boxes may extend existing tracks, and a longer buffer keeps tracks alive rather than preventing new ones.

## Lesson 13: Open-vocabulary detection: finding classes named at inference time

Every detector so far has a fixed class list. To count shopping carts with a COCO model you must label carts and fine-tune. An **open-vocabulary detector** takes the class names as input at inference time, as text, and finds boxes for whatever you name.

The enabling idea is a contrastive image-text model such as CLIP (taught in depth in the separate clip-image-embeddings course): an image encoder and a text encoder trained on image-caption pairs so that matching images and texts get similar embedding vectors. Classifying then becomes comparing an image embedding with the embeddings of class-name prompts. Open-vocabulary detection does the same comparison per *box* instead of per image.

**OWL-ViT** ([Minderer et al., 2022](https://arxiv.org/abs/2205.06230)) starts from such a model with a Vision Transformer (ViT) image encoder, which splits the image into patches and outputs one vector, a *token*, per patch. It removes the final pooling that would average the tokens into one image vector and instead attaches two light heads to **every output token**: a small MLP that predicts a box, and a linear projection that gives the box an embedding. The class score of a token for a query is the similarity between its box embedding and the query's text embedding. So the number of possible detections equals the number of tokens, and classes are just strings.

Training fine-tunes on detection datasets with DETR-style bipartite matching and a sigmoid focal loss, sigmoid rather than softmax because in large-vocabulary datasets one object can carry several labels.

**Animation: OWL-ViT: every image token becomes a candidate box with an embedding**
1. The ViT turns the image into one token per patch. No pooling: each output token is kept.
2. Per token, an MLP predicts a box and a linear layer an embedding: one candidate box per token, hundreds per image.
3. Queries are encoded once by the text encoder, independently of the image. Scores are box embedding times query embedding, so thousands of query strings cost one matrix product.
4. An image of an example object can replace the text: its embedding becomes the query. This is image-conditioned, one-shot detection, for things that are hard to name.

Worked example, with a crop-and-score shortcut (simplified: OWL-ViT scores token embeddings, not crops). Four shapes are drawn on a white image: a red circle, a blue rectangle, a green circle and a yellow square. Each box is cropped and embedded with a SigLIP 2 model (`google/siglip2-base-patch16-224`), and scored against three text queries. SigLIP is CLIP's sigmoid-loss variant, so it also scores each image-text pair independently: $p = \sigma(t \cos + b)$ with a learned scale $t$ and bias $b$ (here $t = 112.7$ and $b = -16.77$). The matrix below shows the cosine similarities the model produced.

**Animation: Box crops against text queries: cosine similarity from SigLIP 2**
1. Rows are the four boxes, columns the queries. Higher cosine means the crop and the text embed closer together. Each cell is scored on its own; there is no softmax across a row.
2. The two true pairs have the highest cosines: the red circle with 'a red circle' (0.181) and the blue rectangle with 'a blue rectangle' (0.189).
3. 'a shopping cart' gets cosines of 0.03 to 0.04 against every box. Nothing here is a cart, and the model agrees.
4. Distractors sit in between: the green circle reaches 0.122 with 'a red circle' (right shape, wrong color). Where to cut depends on the model's calibration, not on the cosine alone.

Through SigLIP's scale and bias the cosines become independent probabilities: 0.973 for the red circle as "a red circle", 0.989 for the blue rectangle as "a blue rectangle", and below 0.05 for every other pair. "A shopping cart" scores 0.000 on all four boxes, so a cart count here would correctly be 0. The green circle's best score is 0.047, for "a red circle". Note how small the winning cosine is, 0.18: the bias of $-16.8$ is what makes 0.18 confident and 0.12 not, which is why score thresholds belong to a particular model and query, not to the method.

**OWLv2** ([Minderer et al., 2023](https://arxiv.org/abs/2306.09683)) attacks the real bottleneck, the scarcity of box-labelled data. Its OWL-ST recipe uses an existing OWL-ViT L/14 as an annotator: it queries web image-caption pairs (WebLI) with n-grams taken from each caption and keeps the confident boxes as pseudo-labels, then trains new models on over a billion such examples. On LVIS, a benchmark with 1,203 categories whose rare ones the models never saw boxes for, AP on rare classes rose from 31.2% to 44.6% with an L/14 model. OWLv2 also adds an objectness head and, during training only, drops the half of the image patches with the lowest pixel variance to make that scale affordable.

**Grounding DINO** ([Liu et al., 2023](https://arxiv.org/abs/2303.05499)) fuses language into a DETR-style detector at three points: a feature enhancer that mixes image and text features, language-guided query selection, and a cross-modality decoder. It accepts category names or **referring expressions** ("the man in the red shirt") and reported 52.5 AP on COCO without any COCO training data.

For real-time use, Ultralytics documents **YOLOE-26**, open-vocabulary YOLO26 models that take text prompts (`set_classes(["shopping cart"])`), visual prompts (example boxes on a reference image) or a prompt-free mode with a built-in 4,585-name vocabulary. The YOLO26 docs report YOLOE-26x at 40.6 AP on LVIS minival with text prompts. Hugging Face's [zero-shot object detection guide](https://huggingface.co/docs/transformers/tasks/zero_shot_object_detection) runs the transformer-based models through one pipeline:

```
from transformers import pipeline
from PIL import Image

detector = pipeline(model="google/owlv2-base-patch16-ensemble", task="zero-shot-object-detection")
image = Image.open("store_aisle.jpg")
preds = detector(image, candidate_labels=["shopping cart", "person"], threshold=0.3)

carts = [p for p in preds if p["label"] == "shopping cart"]
print(len(carts), "carts")
for p in carts:
    print(round(p["score"], 2), p["box"])   # box: {'xmin', 'ymin', 'xmax', 'ymax'} in pixels
```
*Counting a class nobody trained for (pattern from the Hugging Face guide, which uses an LLMDet checkpoint for its pipeline example and OWLv2 for image-guided detection). Not run here.*

Counting with an open-vocabulary detector is the fastest way to get a first number for a new class, but three things bite:

- **Thresholds are per query.** Scores for "shopping cart" and "person" are not calibrated against each other, so one global threshold over- or under-counts some classes. Pick each on a few labelled images, as in lesson 9.
- **Look-alikes.** A text query does not know your scene; baskets, strollers or a cart poster can all score as carts. Measure precision on your images before trusting counts.
- **Duplicates still exist.** Token-based detectors can fire twice on one object; the transformers post-processing applies the threshold, and NMS may still be needed.

When accuracy matters, use the open-vocabulary model to *bootstrap* labels (auto-label, correct by hand) and fine-tune a closed-set detector on them.

> **warn:** "Zero-shot" means you supplied no labelled examples of your class, not that the model has never seen anything like it. Expect common web concepts (person, car, dog) to work better than narrow domain terms (a part number, a defect type); for those, an image-conditioned query or fine-tuning is the better tool, and only a measurement on your images settles it.

> **key:** Open-vocabulary detectors give every candidate box an embedding and score it against text (or example-image) embeddings, so classes become inference-time inputs. Use them for a first count of a new class; check precision per query, and fine-tune when the number has to be right.

**Quiz:** An OWL-ViT style detector returns the same cart with score 0.41 for 'shopping cart' and 0.38 for 'trolley'. Why can both be high at once?
A. The model uses a softmax over queries, so scores must sum to 1
B. Each box-query pair gets an independent sigmoid score, so one box can match several queries
C. The scores are averaged over all tokens
D. Text queries are compared with the whole image, not boxes

*Answer:* B. Each box-query pair gets an independent sigmoid score, so one box can match several queries. OWL-ViT is trained with a sigmoid focal loss, so each query is a separate yes/no decision per box; synonyms can both score well. That is also why thresholds must be chosen per query, and why merging synonym queries before counting avoids double counts.

**Quiz:** You need daily counts of a rare machine part on a factory floor. An open-vocabulary detector with the text 'bracket' finds many false positives. What is the best next step?
A. Lower the threshold so more true brackets are found
B. Switch from OWL-ViT to a text-only language model
C. Use image-conditioned queries or open-vocabulary auto-labels as a starting point, correct them, and fine-tune a closed-set detector
D. Count with a density map trained on COCO

*Answer:* C. Use image-conditioned queries or open-vocabulary auto-labels as a starting point, correct them, and fine-tune a closed-set detector. A domain-specific part is exactly where text queries are weak. An example-image query sharpens the target, and auto-labels corrected by hand make a small training set quickly. A fine-tuned detector then gives counts whose error you can measure. Lowering the threshold adds more false positives.

## Sources

- [Ren et al., Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks](https://arxiv.org/abs/1506.01497)
- [Lin et al., Feature Pyramid Networks for Object Detection](https://arxiv.org/abs/1612.03144)
- [He et al., Mask R-CNN (RoIAlign)](https://arxiv.org/abs/1703.06870)
- [Redmon et al., You Only Look Once: Unified, Real-Time Object Detection](https://arxiv.org/abs/1506.02640)
- [Lin et al., Focal Loss for Dense Object Detection (RetinaNet)](https://arxiv.org/abs/1708.02002)
- [Tian et al., FCOS: Fully Convolutional One-Stage Object Detection](https://arxiv.org/abs/1904.01355)
- [Zhang et al., Bridging the Gap Between Anchor-based and Anchor-free Detection via Adaptive Training Sample Selection (ATSS)](https://arxiv.org/abs/1912.02424)
- [Rezatofighi et al., Generalized Intersection over Union](https://arxiv.org/abs/1902.09630)
- [Bodla et al., Soft-NMS: Improving Object Detection With One Line of Code](https://arxiv.org/abs/1704.04503)
- [Carion et al., End-to-End Object Detection with Transformers (DETR)](https://arxiv.org/abs/2005.12872)
- [Wang et al., YOLOv10: Real-Time End-to-End Object Detection](https://arxiv.org/abs/2405.14458)
- [Zhao et al., DETRs Beat YOLOs on Real-time Object Detection (RT-DETR)](https://arxiv.org/abs/2304.08069)
- [Ultralytics docs: YOLO26](https://docs.ultralytics.com/models/yolo26/)
- [Ultralytics docs: Train mode](https://docs.ultralytics.com/modes/train/)
- [COCO detection evaluation metrics](https://cocodataset.org/#detection-eval)
- [COCO API evaluation code (cocoeval.py)](https://github.com/cocodataset/cocoapi/blob/master/PythonAPI/pycocotools/cocoeval.py)
- [Bolya et al., TIDE: A General Toolbox for Identifying Object Detection Errors](https://arxiv.org/abs/2008.08115)
- [Akyon et al., Slicing Aided Hyper Inference and Fine-tuning for Small Object Detection (SAHI)](https://arxiv.org/abs/2202.06934)
- [Lempitsky and Zisserman, Learning To Count Objects in Images (NeurIPS 2010)](https://www.robots.ox.ac.uk/~vgg/publications/2010/Lempitsky10b/lempitsky10b.pdf)
- [Li et al., CSRNet: Dilated Convolutional Neural Networks for Highly Congested Scenes](https://arxiv.org/abs/1802.10062)
- [Bewley et al., Simple Online and Realtime Tracking (SORT)](https://arxiv.org/abs/1602.00763)
- [Zhang et al., ByteTrack: Multi-Object Tracking by Associating Every Detection Box](https://arxiv.org/abs/2110.06864)
- [Luiten et al., HOTA: A Higher Order Metric for Evaluating Multi-Object Tracking](https://arxiv.org/abs/2009.07736)
- [Minderer et al., Simple Open-Vocabulary Object Detection with Vision Transformers (OWL-ViT)](https://arxiv.org/abs/2205.06230)
