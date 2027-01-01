# Near-duplicate image search with perceptual hashes

How aHash, dHash, pHash and PDQ turn images into bits. How to search, measure and attack those hashes. How learned copy descriptors, verification and clustering complete the system.

Applied AI · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/near-duplicate-image-search

## What you will learn

- Compute aHash, dHash and a DCT-based pHash by hand, and predict which edits each hash survives
- Sweep a threshold on labeled pairs, read precision and recall, and compute micro-AP the way DISC21 does
- Explain the pigeonhole guarantee behind multi-index hashing, and estimate its probes and candidates
- Trace a range query in a BK-tree, and explain how the triangle inequality prunes subtrees
- Design a pipeline that shortlists candidates and then verifies them, for crops, captions and composites, with an inlier threshold
- Explain how attackers evade and collide perceptual hashes, and which defenses still work
- Turn matching pairs into deduplicated clusters with union-find, and avoid chaining

## Lesson 1: Why MD5 misses copies, and the average hash that does not

A photo site, a chat app or a moderation team sees the same picture again and again. The picture comes back re-uploaded, resized for a thumbnail, recompressed as JPEG, or slightly brightened. **Near-duplicate image search** means this: given a new image, find stored images that are the same picture after such edits. The bytes of those images differ, but the picture is the same.

The obvious tool is a cryptographic hash such as MD5 or SHA-1. MD5 stands for Message Digest 5, and SHA-1 stands for Secure Hash Algorithm 1. A cryptographic hash turns any file into a short fingerprint of fixed length, called a digest. Its design makes a change of even one input bit scramble about half of the output bits. That property makes it good at detecting tampering.

Neal Krawetz explains the limit in the post *Looks Like It*. Comparing two such hashes tells you only two things. Different hashes mean different data, and equal hashes mean the data is likely the same. A change to one pixel gives an unrelated hash, and so does a re-save of the file. So an exact-hash lookup cannot see a recompressed copy.

A **perceptual hash** works the other way around. It summarizes what the image *looks like* in a short bit string, for example 64 bits. Visually similar images get bit strings that differ in only a few positions. We then compare hashes by **Hamming distance**: the number of bit positions where two equal-length bit strings differ.

$$
d_H(h, g) = \sum_{i=1}^{n} [\,h_i \ne g_i\,] = \mathrm{popcount}(h \oplus g)
$$
*XOR the two hashes, then count the 1 bits. The name of this count is popcount (population count). On a 64-bit hash, the comparison takes two CPU instructions: one XOR and one popcount. That is why perceptual hashes are cheap to compare.*

**Animation: From photo to 64-bit average hash**
1. Shrinking to 8x8 throws away high frequencies (fast pixel-to-pixel brightness changes) and keeps only coarse structure. Because the aspect ratio is ignored, a stretched or rescaled copy shrinks to nearly the same 64 pixels.
2. The mean of the 64 gray values is the reference point. Each pixel becomes one bit: brighter than the mean or not. This is the average hash (aHash) as Krawetz describes it.
3. The 64 bits are packed into one integer, read left to right, top to bottom. Two images are compared by counting differing bits, never by checking equality.

Let us run aHash (the average hash from the figure) by hand on a toy image. The toy image is already 8x8 and grayscale. So we can skip the first two steps of the figure, shrinking and converting to gray. The image shows a bright blob in the upper middle over a medium band. Values are brightness from 0 (black) to 255 (white). The mean of all 64 values is 100.8.

**Animation: Average hash of an 8x8 toy image**
1. The toy image. The bright blob (up to 220) sits in rows 1 to 4; the background is darker. The mean of all 64 values is 100.8.
2. Outlined cells are brighter than the mean of 100.8. There are 27 of them. Note 105 in row 1: just above the mean, so a tiny change could flip it.
3. Each outlined cell becomes a 1 and every other cell a 0. Read row by row, the bits form the hex hash 001D3D3F1F1F0300 (row 0 is 00, row 1 is 1D, and so on). Each 4 bits make one hex digit: row 1 is 0001 1101, that is 1 and 13, written D.

**Predict:** Now brighten the whole image: add 30 to every pixel. No value reaches 255, so nothing clips. How many of the 64 aHash bits change?

*Answer:* **None.** The mean also rises by exactly 30, from 100.8 to 130.8. So every comparison pixel > mean gives the same answer. The Hamming distance between the two hashes is 0. An MD5 of the two files would share nothing.

**Animation: Same picture, 30 levels brighter**
1. Every pixel is 30 higher. The new mean is 130.8, also 30 higher.
2. The same 27 cells are above the new mean, so the hash is again 001D3D3F1F1F0300. Hamming distance to the original: 0 of 64.

> **key:** A perceptual hash is a summary you **compare**, not an identity you **look up**. Similar images give hashes at a small Hamming distance. The system decides a threshold for what counts as a match.

> **warn:** A perceptual hash finds copies of *the same picture*, not *pictures of the same thing*. Two different photos of the same dog get unrelated hashes. For semantic similarity you need learned embeddings. Learned embeddings are vectors that a trained neural network outputs for each image. The network places them so that images with similar content land close together. Lesson 6 covers one built for copies.

**Quiz:** Two 8-bit hashes are 10110010 and 10100110. What is their Hamming distance?
A. 1
B. 2
C. 4
D. 6

*Answer:* B. 2. XOR gives 00010100, which has two 1 bits. So the distance is 2. Only positions 3 and 5 differ (counting from 0 on the left).

**Quiz:** Why does aHash squash the image to 8x8 without keeping the aspect ratio?
A. So that the hash fits in a 64-bit integer, which is the only reason
B. Because grayscale conversion only works on square images
C. To keep high-frequency detail that distinguishes near copies
D. So that a resized or stretched copy reduces to nearly the same 64 pixels and therefore the same bits

*Answer:* D. So that a resized or stretched copy reduces to nearly the same 64 pixels and therefore the same bits. The shrink makes the hash scale-invariant. Every size and aspect ratio of the same picture becomes the same 8x8 grid. The shrink also removes high frequencies on purpose. That is the opposite of the option about keeping high-frequency detail.

## Lesson 2: Difference hash, gamma curves and a one-pixel shift

aHash compares every pixel with one global number, the mean. Krawetz notes that this design makes aHash fragile under **gamma correction** or histogram changes. These edits remap brightness along a curve, not by adding a constant. So the mean moves relative to the pixels, and some bits flip.

Gamma correction scales each brightness to the range 0 to 1 and raises it to a fixed power, called gamma. A power below 1 lifts dark tones more than bright ones. A histogram change reshapes the image's histogram: the count of pixels at each brightness level. For example, a histogram change can stretch the values to fill the whole range from 0 to 255.

Krawetz describes the **difference hash (dHash)** in the post *Kind of Like That*. David Oftedal suggested it to Krawetz. This hash compares each pixel only with its right-hand neighbor:

1. Shrink the image to 9 columns by 8 rows.
2. Convert it to grayscale.
3. Emit 1 when the right pixel is brighter than the left one.

Nine pixels per row give 8 differences, so 8 rows give 64 bits. The ImageHash library (a Python library of perceptual hashes) implements exactly this rule as `pixels[:, 1:] > pixels[:, :-1]`. This expression compares two grids cell by cell: the grid without its first column and the grid without its last column. So every pixel meets its left neighbor.

Our toy image has only 8 columns. So it gives 7 differences per row and a **56-bit** dHash. This size is a simplification for the figure. The real algorithm resizes to 9x8 to get 64 bits. The rule for each bit is the same.

**Animation: dHash: signs of horizontal differences**
1. Each cell is right pixel minus left pixel in the toy image. Blue is positive (getting brighter to the right), red is negative. The blob shows up as a rising edge then a falling edge in rows 1 to 4.
2. dHash keeps only the sign: 1 where the difference is positive. The red cells (rows 1 to 4, columns d4 and d5) become 0, all others 1. That is 56 bits that encode where brightness rises and falls.

**Predict:** Apply a gamma curve to the toy image: new = 255 x (old / 255) to the power 0.6, rounded. The curve brightens dark pixels more than bright ones. How many bits change in aHash, and how many in dHash?

*Answer:* **aHash: 6 of 64 bits flip. dHash: 0 of 56.** The curve is strictly increasing. So if a right pixel was brighter than its left neighbor, it still is.

Rounding could only create a tie between nearly equal pixels, and that did not happen here. But the curve is not a constant shift. So the mean (now 143.4) moves relative to the pixels, and six pixels near the old mean cross it.

**Animation: aHash under a gamma curve and a 1-pixel shift**
1. The toy image after gamma 0.6. Dark pixels rose a lot (40 became 84), bright ones less (220 became 233). The new mean is 143.4.
2. aHash of the gamma image. Outlined: the 6 bits that differ from the original hash, such as r0 c7 (145 is now above the mean). Distance 6 of 64.
3. Now a different edit: shift the original right by one pixel, repeating the first column. In this 8x8 grid that is 1/8 of the width, a large move. The new mean is 94.1.
4. aHash of the shifted image. Outlined: the 7 bits that differ from the original: five on the edges of the blob, and two in rows 5 and 6 (95 now beats the lower mean of 94.1). Distance 7 of 64: still well under Krawetz's usual cutoff of 10 (below).

**Animation: dHash under the same 1-pixel shift**
1. Differences of the shifted image. Column d0 is now all 0 because the repeated first column compares a pixel with its own copy. The rest is the old pattern moved one column right, and the old last column fell off the edge.
2. dHash bits of the shifted image. Outlined: 16 of 56 bits differ from the original: all 8 in d0 (a tie gives 0) and 8 where the falling edge moved from d4 and d5 to d5 and d6.

The shift shows that these hashes are tied to *positions* in the 8x8 grid. In a full-size photo, a shift of a few pixels is a tiny fraction of one 8x8 cell. The shrink mostly averages such a shift away. A shift of a whole cell, as here, moves the pattern and flips many bits. The dHash bits suffer more here, because every rising and falling edge moved to a new column.

How large a distance still means "the same picture"? Krawetz gives rough guides for 64-bit hashes:

- 0 means very likely the same image.
- Around 5 means minor differences.
- Above 10 is probably a different picture.

One test used about 150,000 images and a cutoff of 10. aHash matched every expected copy. But aHash also gave about 10 times as many false positives (pairs wrongly reported as matches). With dHash, there were very few false positives. pHash (next lesson) had none in that test, but it ran slowest.

> **tip:** Krawetz also suggests a two-stage use. First, a fast hash such as dHash acts as a filter. Then a more expensive hash runs only for the images that pass. Most production systems keep this shape: cheap candidate generation, then careful verification.

**Quiz:** Which edit leaves a dHash unchanged (ignoring rounding ties)?
A. Any strictly increasing brightness curve, such as gamma or contrast stretch
B. A horizontal mirror flip
C. Cropping 20 percent off the left side
D. A one-pixel shift in the 8x8 grid

*Answer:* A. Any strictly increasing brightness curve, such as gamma or contrast stretch. dHash bits depend only on which of two neighbors is brighter. A strictly increasing curve keeps that order. A flip reverses every comparison. A crop changes which pixels land in each cell. A whole-cell shift moves the pattern, as the figure showed with 16 flipped bits.

**Quiz:** A service uses aHash with threshold 10 on 64 bits. Users complain: the service misses photos with a strong Instagram-style tone curve but finds resized copies. Which change fixes the cause most directly?
A. Lower the threshold to 5
B. Store MD5 alongside aHash
C. Switch to a hash based on relative comparisons, such as dHash or pHash
D. Increase the hash to 16x16 pixels and keep aHash

*Answer:* C. Switch to a hash based on relative comparisons, such as dHash or pHash. A non-linear tone curve moves pixels across the global mean. That is exactly the weak point of aHash. In contrast, dHash compares neighbors, and pHash compares frequency coefficients. Both tolerate such curves much better. A lower threshold makes the misses worse. MD5 cannot match edited copies at all.

## Lesson 3: pHash: hashing the low frequencies of a DCT

Small images keep only low frequencies. That is why the shrink step works. pHash takes the idea further with the **discrete cosine transform (DCT)**, the transform that JPEG uses. A 2D DCT rewrites an N x N image as a weighted sum of N x N cosine patterns.

Coefficient (0,0), the **DC term**, measures overall brightness. DC stands for direct current, a name borrowed from electrical engineering. There it means the constant part of a signal. Here it is the one pattern that does not vary at all.

Coefficient (0,v) measures horizontal variation at frequency v. Frequency v means that the pattern goes through v half cycles from left to right, like the stripes of fence posts. Coefficient (u,0) measures vertical variation. Larger u and v measure finer detail.

$$
X_{u,v} = 4\sum_{m=0}^{N-1}\sum_{n=0}^{N-1} x_{m,n}\cos\frac{\pi u(2m+1)}{2N}\cos\frac{\pi v(2n+1)}{2N}
$$
*Unnormalized 2D DCT-II (type II, the common DCT variant). scipy.fftpack.dct computes this form when you apply it along both axes, as ImageHash does. Multiplying every coefficient by the same constant does not change which ones are above the median. So the overall scale does not matter.*

In words: coefficient u, v multiplies every pixel by two cosines. One cosine varies down the rows at frequency u. The other varies across the columns at frequency v. The coefficient adds everything up and scales by 4, a factor of 2 from each one-dimensional pass.

At u = v = 0, both cosines equal 1 everywhere. So the DC coefficient is 4 times the sum of all pixels. For our toy image, the 64 values sum to 6451. So the DC term is 4 times 6451, which is 25804. The DC term grows whenever the whole image gets brighter.

Krawetz describes pHash in these steps:

1. Shrink the image to 32x32 grayscale.
2. Take the 32x32 DCT.
3. Keep the top-left 8x8 block (the lowest frequencies).
4. Compute the mean of those 64 values, excluding the DC term.
5. Set each bit by whether the coefficient is above that mean.

The `phash` function in ImageHash differs in one detail: it thresholds the 8x8 block at its **median**, DC included. These variants produce different bits. So hashes from two libraries are not comparable.

To keep the figure small, we scale everything down by 4. We use our 8x8 toy image, its 8x8 DCT, and the top-left **4x4** block, which gives a 16-bit hash. ImageHash computes exactly this result with `phash(image, hash_size=4, highfreq_factor=2)`. We checked the result against the library.

**Animation: pHash on the toy: DCT, low block, median, bits**
1. The 8x8 DCT of the toy image. The DC term (25804) dwarfs everything: it is 4 x 64 x the mean of 100.8. Most energy sits in the top-left corner, as is typical for natural images.
2. pHash keeps only the 4x4 low-frequency block (outlined). The rest describes fine detail, which recompression and resizing disturb most.
3. The median of the 16 kept values is 41.5. Outlined: the 8 coefficients above it, including the DC term, which is above the median in essentially every image and so carries no information.
4. Bits: 1 where the coefficient beats the median. Read row by row: 1000 1000 0111 0111, or hex 8877.
5. The +30 brighter image. Only the DC term changed (25804 to 33484); every other coefficient is identical, because adding a constant adds only a flat pattern. Same median, same bits, distance 0.
6. The 1-pixel shift. The block changes (median now -422.3) and the hash becomes 9966. Outlined: the 4 of 16 bits that differ from 8877.

**Predict:** Before you look: a horizontal mirror flip keeps the same pixels, only reversed left to right. Will the pHash of the flipped image be close to the original's?

*Answer:* **No.** A flip negates every odd horizontal frequency of the DCT (columns v1 and v3). Those coefficients change sign, and many cross the median. The reason is symmetry. A cosine with an odd number of half cycles is mirror-antisymmetric: its right half is the negative of its mirrored left half. So mirroring the image multiplies those coefficients by minus 1.

In the toy, 8 of 16 pHash bits flip. Two unrelated images would give that many on average. The aHash (26 of 64) and dHash (40 of 56) results are no better. Global hashes see a mirror image as a different picture, unless you also hash the flipped version.

**Animation: Percent of bits flipped on the toy image, per edit**
1. aHash (64 bits): 0, 6, 7, 26 and 24 bits flipped. Brightness is free; gamma and a whole-cell shift cost a few bits; flips and rotations look like different images.
2. dHash (56-bit toy version): immune to brightness and gamma, but the whole-cell shift moved every edge (16 bits), and the flip changed most comparisons (40 of 56 bits).
3. pHash (16-bit toy version): 0, 2, 4, 8 and 6 bits. With only 16 bits each flip is a big percentage, so do not read too much into one toy image; on Krawetz's 150,000 images pHash was the most accurate of the three.
4. Simplified: one toy image, and edits applied to the 8x8 grid rather than to a full-size photo. The pattern still holds in practice: global hashes tolerate photometric edits (changed pixel values) and resizing, not geometric ones (moved pixels).

```
import numpy as np
from scipy.fftpack import dct

def ahash(g):           # g: 8x8 grayscale array
    return g > g.mean()

def dhash(g):           # g: 8 rows x 9 cols
    return g[:, 1:] > g[:, :-1]

def phash(g, k=8):      # g: 32x32 grayscale array
    d = dct(dct(g, axis=0), axis=1)[:k, :k]
    return d > np.median(d)   # ImageHash style

def hamming(a, b):
    return int(np.count_nonzero(a != b))
```
*The three hashes on a grayscale array that is already shrunk, following the ImageHash functions average_hash, dhash and phash. Before this step, the library also does the resize with PIL (the Python Imaging Library, maintained today as Pillow).*

> **key:** The three hashes compare different things:
> 
> - aHash compares pixels with the mean.
> - dHash compares neighbors.
> - pHash compares low-frequency DCT coefficients with their median.
> 
> All three are **global**: they describe the whole frame at fixed positions. So resizing and tone changes are cheap to survive. Crops, flips and rotations are not.

**Quiz:** Why does Krawetz's pHash leave the DC term out of the mean it thresholds against?
A. Because the DC term is usually far larger than the other coefficients and would distort the average, and it only encodes overall brightness
B. Because the DC term is always negative
C. Because the DCT does not define a DC term
D. To make the hash 63 bits instead of 64

*Answer:* A. Because the DC term is usually far larger than the other coefficients and would distort the average, and it only encodes overall brightness. The DC term is the flat component: the overall brightness. In the toy, the DC term is 25804, while the next largest magnitude is 3491. A mean that includes the DC term would drag the threshold upward. Krawetz quotes pHash author David Starkweather: leaving it out excludes flat color information from the hash.

**Quiz:** Your service computes pHash with library X. A partner sends pHashes for the same images, computed with library Y. Distances between matching pairs are around 30 of 64. What is the most likely explanation?
A. The partner's images were heavily edited
B. Hamming distance is undefined across libraries
C. pHash is random by design
D. Libraries differ in details such as resize filter, mean versus median and whether DC is included, so their bits are not comparable

*Answer:* D. Libraries differ in details such as resize filter, mean versus median and whether DC is included, so their bits are not comparable. pHash is a family of variants. Krawetz uses a mean without DC, ImageHash uses a median with DC, and resampling filters differ too. Meta's PDQ documentation makes the same point. PDQ is Meta's open-source 256-bit perceptual hash, the subject of lesson 6. Even one algorithm in different languages can give different hashes. So the PDQ documentation defines conformance against the reference implementation.

## Lesson 4: Measuring a near-duplicate system: labeled pairs, thresholds, micro-AP

Every threshold so far came from someone else: Krawetz's 5 and 10, and later PDQ's 31 and SSCD's cosine of 0.75. To pick your own threshold, you need **labeled pairs**. In a labeled pair, a person or the way the data was built tells you whether one image is a copy of the other. Count the outcomes at a threshold t:

- A **true positive** is a copy pair with distance at most t.
- A **false positive** is a non-copy pair with distance at most t.
- A **false negative** is a copy pair with distance above t.

$$
\text{precision} = \frac{TP}{TP + FP}, \qquad \text{recall} = \frac{TP}{TP + FN}
$$
*Precision: of the pairs we call copies, the share that are copies. Recall: of the real copies, the share we find. A higher t can only add matches. So recall never falls, while precision usually does.*

We made twelve pairs for this lesson from synthetic images: shapes, smooth textures, rendered text and color gradients. Six pairs are copies:

- JPEG at quality 30
- a half-size resize
- gamma 0.6
- a 10% crop, scaled back up
- a white caption bar over the top 30%
- a 15% black border

Six pairs are not copies. Three of them are **hard negatives**: the same scene with one small content change. Here the changes are a shape moved and recolored, a new noise pattern, and a text line replaced so that one word differs. The other three are unrelated images. We hash each image with 64-bit aHash, dHash and pHash, written from scratch and following ImageHash.

**Animation: Hamming distances on 12 labeled pairs (64-bit hashes)**
1. Left six: copies. Right six: hn-sh, hn-tx and hn-wd are hard negatives (moved and recolored shape, new texture noise, one changed word), then three unrelated pairs. Small distance should mean copy.
2. pHash at t = 4. Green: copies found (4 of 6). No non-copy is within 4, so precision is 4/4 = 1.0 and recall 4/6 = 0.67. The caption and the border are missed.
3. pHash at t = 10, Krawetz's cutoff. Still 4 copies, but the changed-word pair (distance 8) now counts as a copy: red. Precision 0.8, recall 0.67.
4. pHash at t = 20 finds all 6 copies but also two hard negatives at 20: precision 6/8 = 0.75, recall 1.0. Every threshold is a trade.
5. dHash at t = 8: 5 of 6 copies (it tolerates the caption at 7) with one false positive, the changed word at 2. aHash also puts that pair at 1.

**Predict:** Why are the distances of the changed-word pair (aHash 1, dHash 2, pHash 8) smaller than those of most real copies?

*Answer:* **The hashes cannot read.** They see an 8x8 or 32x32 thumbnail. In the thumbnail, one changed word is a few gray smudges in the same place. The background gradient and the position of the text block dominate the thumbnail, and they did not change.

Meta's PDQ design document warns about the same thing. Small text that is legible at full size is illegible in the downsample. So be careful about matching on tiny amounts of text.

**Animation: Precision and recall against the threshold, 12 pairs**
1. pHash precision. It stays at 100% up to t = 6, then drops as hard negatives at 8 and 20 cross the line. At t = 32 everything matches and precision is the base rate, 6/12.
2. pHash recall rises in steps: 2 copies at distance 0, two more at 4, the caption at 16, the border at 20. Reading both scenes together gives the precision-recall curve.
3. dHash precision for comparison: one copy at 0 gives 100% at t = 0, but the changed-word pair at 2 costs precision early. Different hashes order the same pairs differently.

Pick the operating point from the cost of each error. In moderation, a false match blocks an innocent upload, so favor precision. Here that means pHash at t = 6 (precision 1.0, recall 0.67), and a second method catches the rest. In deduplication of a personal photo library, the user sees a false merge and can easily undo it. So favor recall there: t = 20 (recall 1.0, precision 0.75).

Twelve pairs are far too few to set a real threshold. Lesson 10 repeats this test on 4,800 images, and you should repeat it on your own traffic.

Scale changes precision without changing recall. The DISC21 paper gives the arithmetic. Take a system with precision 0.8 and recall 0.6 on 1 million references. On 10 million references it keeps its recall, because the new references hold no new copies. But its false positives grow about tenfold, so precision drops to about 0.29.

Christoph Zauner's pHash thesis states the same effect for a database of m stored hashes. There, FAR (the false accept rate) is the chance that one unrelated stored hash falls within the threshold. Lesson 5 computes that chance for random 64-bit hashes.

$$
\mathrm{FAR}(m) = 1 - (1 - \mathrm{FAR})^m \approx m \cdot \mathrm{FAR}
$$
*The chance that the system falsely accepts at least one of m unrelated stored hashes. The linear form holds only while m times FAR is small. Zauner's example: a FAR of 1% for each pair, with m = 1,000 stored hashes, gives a FAR(m) of about 99%.*

Benchmarks build this effect in with **distractors**: queries that have no copy in the reference set. Any match that a distractor returns is wrong. DISC21 is the Image Similarity Challenge dataset from Meta. DISC21 has 1 million reference images. In its development phase, it has 50,000 queries: 10,000 edited copies of references and 40,000 distractors.

The DISC21 metric is **micro average precision** (micro-AP):

1. Pool the (query, reference, confidence) pairs that all queries return.
2. Sort the pairs by confidence into one list.
3. Walk down the list.

$$
\mu AP = \sum_{i=1}^{N} p(i)\, \Delta r(i)
$$
*p(i) is the precision of the top i pairs of the pooled list. Delta r(i) is the recall gained at position i. N is the number of returned pairs. The result is the area under one precision-recall curve over all queries together.*

Here is the walk on our 12 pairs with pHash. A smaller distance means higher confidence, and we take tied pairs as one group:

- Distance 0 adds 2 copies at precision 1.0.
- Distance 4 adds two more at 1.0.
- Distance 16 adds one at 5/6.
- Distance 20 adds the last one at 6/8.

Each copy is 1/6 of recall. So micro-AP = 1.0(2/6) + 1.0(2/6) + 0.833(1/6) + 0.75(1/6) = 0.931. The same walk gives 0.775 for dHash and 0.676 for aHash.

One list mixes all queries, so a score of 0.8 must mean the same thing for every query. Mean average precision (mAP) averages one AP per query. So mAP only checks the ranking within each query. The *CLIP and image embeddings* course teaches Recall@K, the retrieval metric.

> **key:** A threshold is a product decision. Measure it on labeled pairs, with distractors at the scale you will deploy. Precision at 1 million references says little about precision at 100 million.

**Quiz:** At 1 million references, your hash gives 1,000 true matches and 110 false ones (precision 0.90, recall 0.5). The reference set grows to 10 million, with no new copies of the query images. About what precision do you expect at the same threshold?
A. About 0.90, since the threshold did not change
B. About 0.48, since false positives grow about tenfold to 1,100
C. About 0.09, since precision falls by the same factor as the database grows
D. About 0.99, since more references give more chances to find the right one

*Answer:* B. About 0.48, since false positives grow about tenfold to 1,100. Recall stays at 0.5, because the extra references hold no copies. But each query now meets ten times as many unrelated images. So false positives grow to about 1,100. Precision is 1,000 / (1,000 + 1,100), about 0.48. This argument is the reason the DISC21 paper gives for operating copy detection at high precision.

**Quiz:** Two copy detectors have the same rankings within each query. But the scores of detector B drift: confident matches score 0.9 for some queries and 0.6 for others. Which metric exposes the problem?
A. Recall@1
B. Mean average precision (one AP per query, averaged)
C. Micro-AP over the pooled list of all queries' pairs
D. None: identical rankings give identical scores everywhere

*Answer:* C. Micro-AP over the pooled list of all queries' pairs. Micro-AP sorts the pairs of every query into one list. So the weak true matches of B at 0.6 fall below false matches of other queries at 0.7, and precision suffers. Metrics per query only look at ordering within a query, so they cannot see the problem. A production system also needs one global threshold. That is why DISC21 uses micro-AP.

## Lesson 5: Searching millions of hashes: BK-trees and multi-index hashing

A query now means this: find every stored hash within Hamming distance r of the query hash. The baseline is a **linear scan**: XOR and popcount against every stored hash. Meta's PDQ documentation advises you not to underestimate a linear scan for small collections. A linear scan is easy to code and hard to get wrong. At hundreds of millions of hashes per query, the linear scan becomes the bottleneck.

Why not use a hash table keyed by the hash itself? An exact lookup only finds distance 0. To find distance up to r, you would have to probe every bit string within r of the query. That number explodes.

For a q-bit hash, you fix a string at distance exactly k by choosing which k of the q bits to flip. So there are q choose k such strings. The count within r is the sum of q choose k for k from 0 to r:

$$
L(q, r) = \sum_{k=0}^{r} \binom{q}{k}, \qquad L(64, 10) = 184{,}144{,}458{,}889
$$
*The number of 64-bit strings within Hamming distance 10 of a given string. That is about 1.8 x 10^11 probes per query, far more than the number of stored images.*

How big should r be? Suppose that hashes were uniformly random bits. Then the chance that an unrelated 64-bit hash lands within distance 10 is the number of strings within 10 divided by all $2^{64}$ possible strings: $L(64,10)/2^{64} \approx 1.0 \times 10^{-8}$. Against 1 billion stored hashes, that chance gives about 10 false candidates per query. Real perceptual hashes are clumpier than random bits, so the true number is higher.

The risk of false candidates is one reason that Meta's PDQ uses 256 bits. With uniform 256-bit hashes, the chance of landing within 31 is about $10^{-37}$.

**BK-trees** (named after Burkhard and Keller, 1973) index any metric distance. A metric is a distance with three properties:

- It is zero only between identical items.
- It is symmetric.
- It obeys the triangle inequality: going from x to z directly is never longer than going through y, d(x, z) <= d(x, y) + d(y, z).

Hamming distance is a metric. Each node of a BK-tree stores one hash. A child hangs under the edge labeled with its distance to the parent.

To search radius n from query x, do these steps at each node:

1. Compute d = distance(x, node).
2. Report the node if d <= n.
3. Descend only into children whose edge label e satisfies d - n <= e <= d + n.

The triangle inequality guarantees that any skipped subtree is entirely farther than n.

Every hash under edge e is exactly e away from the node. The node is d away from the query. So each of those hashes is at least |d - e| from the query. When |d - e| is more than n, nothing below that edge can match. That condition is the same as the window above. The pybktree library's `find` uses this rule.

**Animation: BK-tree over 8-bit hashes, query 10110110 with radius 1**
1. Eight 8-bit hashes, inserted one at a time from the root down. Each edge label is the child's Hamming distance to its parent; for example 01001101 differs from the root in all 8 bits.
2. Query 10110110, radius 1. Distance to the root is 1, so the root matches. Children are allowed only if their edge is between 1 - 1 = 0 and 1 + 1 = 2: edges 1 and 2 qualify, edge 8 is pruned without computing anything.
3. Left branch: 10110011 is at distance 2 (no match). Its allowed edges are 1 to 3, so we descend to 00110010 (distance 2) and then 10010010 (distance 2). No matches, but nothing could be pruned.
4. Middle branch: 10100110 is at distance 1, a match. Its only child hangs on edge 4, outside 0 to 2, so that whole subtree is skipped. Result: 2 matches after 5 distance computations instead of 8.

BK-trees help for small radii. But lookups approach O(N) as the threshold grows, as the pybktree documentation notes. The reason is that the allowed edge window covers most children.

For large collections of fixed-length binary codes, **multi-index hashing (MIH)** is the standard exact method. Norouzi, Punjani and Fleet presented MIH at CVPR (the Conference on Computer Vision and Pattern Recognition) in 2012. A 2014 journal version extended it.

MIH splits each q-bit code into m disjoint substrings. It builds one ordinary hash table per substring. The key idea is the **pigeonhole principle**: when you spread items over m boxes, at least one box holds no more than the average share. So if two codes differ in at most r bits overall, they cannot differ in more than $\lfloor r/m \rfloor$ bits in *every* substring. If they did, the total would be at least $m(\lfloor r/m \rfloor + 1) > r$.

$$
\|h - g\|_H \le r \;\Longrightarrow\; \exists\, j:\ \|h^{(j)} - g^{(j)}\|_H \le \left\lfloor \frac{r}{m} \right\rfloor
$$
*So it is enough to probe each substring table within the small radius floor(r/m). Take the union of what comes back as candidates, and check their full distance. The search cannot miss anything within r.*

**Animation: Multi-index lookup: 64-bit aHash, 4 substrings, r = 10**
1. Query: aHash of the shifted toy. Stored: aHashes of the original, the gamma copy, the mirror flip and an unrelated random hash. Each is split into four 16-bit substrings (4 hex digits); the last cell is the full distance, not yet known.
2. With r = 10 and m = 4, each substring table is probed within floor(10/4) = 2 bits: 1 + 16 + 120 = 137 keys per table, 548 in total. Green: substrings within 2 bits of the query's. The original and the gamma copy each hit three tables; the other two hit none.
3. Only the two candidates need a full check: distance 7 and 7, both within 10, so both match. The other rows show their substring and full distances for illustration (31 and 33): far beyond 10, and MIH never computed them.

Norouzi et al. sharpen the bound. Write r = m r' + a, with r' = floor(r/m). Then it is enough to search a + 1 of the tables at radius r' and the rest at radius r' - 1.

Meta's PDQ reference implementation uses MIH with 16 substrings of 16 bits. The PDQ design document works through a threshold of 32, where the search probes each slot within floor(32/16) = 2 bits. The README suggests a starting threshold of 31 (next lesson). With 31, floor(31/16) = 1 bit per slot would be enough. The PDQ documentation stresses that MIH is exact, not approximate. MIH returns the same matches as a linear scan, only faster.

> **warn:** MIH is fast only when substring buckets stay small. Norouzi et al. analyze uniformly distributed codes. They find that a substring length of about log2 of the database size works well. Highly skewed hashes create giant buckets, for example many near-blank images with the same hash. PDQ's quality score is a 0 to 100 measure of how much detail an image has (next lesson). The quality score flags such featureless images, so you can filter them out.

How much work does MIH save? Take 10 million 64-bit codes, split into m = 4 substrings of 16 bits. If codes were uniformly random, each 16-bit key would hold on average $10^7 / 2^{16} \approx 153$ codes. For radius r, the search probes each table at every key within floor(r/4) bits of the query's substring. Every code in a probed bucket becomes a candidate that needs a full distance check.

The worked count below assumes uniform codes. The count includes a code once per table that returns it. So the count is an upper bound on distinct candidates.

**Animation: MIH on 10 million uniform 64-bit codes, m = 4**
1. Candidates as a percent of a linear scan's 10 million checks. r = 7 probes 4 x 17 = 68 keys, about 10,400 candidates (0.1%); r = 10 probes 548 keys, about 83,600 (0.8%).
2. Each step of floor(r/4) multiplies the keys per table: 17, 137, 697, 2,517, then 6,885 at r = 23, which touches about 4.2 million candidates, 42% of the scan. At r = 31 the bound passes 100%: MIH stops paying.

So MIH wins for small radii relative to the substring length, and it loses as r/m grows. That is why Norouzi et al. tie the substring length to the database size. With $s \approx \log_2 n$ (about 23 bits for 10 million codes), the average bucket holds about one code. They find empirically that the cost is minimal near that choice. Real perceptual hashes are not uniform, so buckets for common patterns are larger than 153. Lesson 10 measures probes and candidates on real hashes.

**Quiz:** With 64-bit hashes, m = 4 substrings and threshold r = 7, which radius per substring guarantees that the search misses no match within 7?
A. 0
B. 2
C. 1
D. 7

*Answer:* C. 1. floor(7/4) = 1. If all four substrings differed by 2 or more, the total would be at least 8 > 7. So some substring differs by at most 1. A radius of 0 could miss pairs such as 2+2+2+1. A radius of 7 is correct, but it wastes thousands of probes per table.

**Quiz:** In a BK-tree search with radius 2, the current node is at distance 6 from the query. Which children does the search visit?
A. Children on edges 4 to 8
B. Only children on edges 0 to 2
C. All children, because the node did not match
D. None, because the node did not match

*Answer:* A. Children on edges 4 to 8. A child on edge e is at distance e from this node. By the triangle inequality, its distance to the query is at least |6 - e|. That bound is at most 2 only when e is between 4 and 8. A miss on the node itself does not stop the descent.

## Lesson 6: PDQ, learned copy detectors and building a real pipeline

Meta open-sourced **PDQ** in its ThreatExchange repository. ThreatExchange is Meta's platform for companies to share signals about harmful content, such as hashes of known abusive images. The documentation explains each letter of the name. P stands for perceptual, D for its use of a DCT, and Q for a quality metric. Its design document says that PDQ takes its principal inspiration from pHash. PDQ then changes several steps for robustness and web scale.

The pipeline below uses two terms that need a definition first. **Luminance** is 0.299 R + 0.587 G + 0.114 B. It is a weighted sum of red, green and blue, unlike a plain average. The weights match how bright human eyes judge each color.

A **tent filter** is a weighted average whose weights fall off linearly from the center, like a triangle. A box filter (a sliding-window average) applied twice gives exactly this shape. Jarosz (2001) showed how to compute it fast as one-dimensional passes along rows, then columns.

**Animation: The PDQ pipeline**
1. PDQ converts to luminance rather than a plain RGB average, and downsamples to 64x64 with a tent filter (a box filter run twice, after Jarosz) so every pixel of each block counts. That makes it more stable under small crops and shifts than picking a few pixels.
2. A 64x64 DCT, keeping a 16x16 block of low-to-mid frequencies that skips the DC row and column. Each bit is 1 if its coefficient beats the median, and the median splits the 256 values into 128 above and 128 below, so non-degenerate hashes have exactly 128 ones.
3. Side outputs: a quality score from summed gradients, the absolute brightness differences between neighboring pixels across and down (solid-color images score 0), and, from the same 16x16 DCT, the hashes of all 8 rotations and flips at little extra cost.

The PDQ documentation gives starting points, not laws:

- Treat distance **31 or less** (of 256) as a match.
- Discard hashes with quality **49 or less**.

Random pairs of PDQ hashes average a distance of 128. Each bit of two unrelated hashes disagrees about half the time, and half of 256 is 128. The range is roughly 90 to 160, so 31 sits far below unrelated pairs.

PDQ covers rotations by hashing the dihedral variants. These are the 8 symmetries of a square: 4 rotations, each with or without a mirror flip. The README warns that these variants are not exactly rotation-invariant.

How does PDQ compute the quality score? The reference code (`pdqImageDomainQualityMetric`) takes the 64x64 downsample and follows these steps:

1. For every pair of vertically or horizontally adjacent pixels, take the difference.
2. Multiply it by 100, divide by 255 and truncate to an integer.
3. Sum the absolute values.
4. Divide the sum by 90, a heuristic constant according to the code's comment.
5. Cap the result at 100.

The truncation is deliberate. The design document says the code quantizes the gradients to mask contributions of only a few pixels and keep the larger ones.

Here are three 64x64 examples, computed with that rule:

- A flat gray image scores 0.
- A single hard edge from black to white down the middle contributes 100 per row. That is 6,400 in all, so quality 71.
- A smooth ramp from black to white across all 64 columns rises about 4 levels per step. Each step truncates to 1, which gives 63 x 64 = 4,032 and quality 44. That is under the discard line of 49, although the image is not blank.

Low quality means few sharp local changes. Such images are exactly the ones whose hashes collide (lesson 10 measures this).

For video, the same repository has **TMK+PDQF**. PDQF is a floating-point variant of PDQ that works on each frame. TMK (Temporal Match Kernel, built with Facebook AI Research) pools those frame features over time. The result is one fixed-size hash of about 256 KB per video. The design document says that TMK+PDQF matches videos that differ in frame rate, format, resolution and small header or trailer edits. It does not detect crops, added borders or heavier overlays.

> **warn:** Global hashes, PDQ included, do poorly when one image is a **crop** of another. The PDQ document lists deep crops as out of scope. ImageHash's documentation shows how fast aHash degrades with rotation on its test image: 2 bits at 1 degree, 11 at 6 degrees, 21 at 26 degrees. Large borders, overlaid text and memes also defeat global hashes.

For those edits, systems switch to **learned descriptors**. A learned descriptor is a neural network that maps each image to a vector, so that copies land close together. SSCD (Pizzi et al., Meta AI, CVPR 2022) is one example. The name comes from the paper's title, A Self-Supervised Descriptor for Image Copy Detection. SSCD uses a ResNet-50 image network. ResNet-50 is a 50-layer residual network: its layers add their input back to their output, so very deep networks still train.

On top, SSCD uses GeM pooling. The network's last layer outputs a feature map, which is a grid of feature vectors, one per image region. Generalized mean pooling raises each feature to a power p, averages, and takes the p-th root. At p = 1 it is plain average pooling, and as p grows it approaches max pooling. SSCD ends with a linear projection to a 512-dimensional, L2-normalized (unit-length) vector.

SSCD trains self-supervised (without labels) in the style of SimCLR (A Simple Framework for Contrastive Learning of Visual Representations, Chen et al., 2020). Each image gets two augmented views, that is, two randomly edited copies. Training pulls the two views close together and pushes views of other images apart. The augmentations include crops, rotation, overlaid text, emoji, JPEG compression and mixing two images. Mixup blends two images by a weighted average of their pixels. CutMix pastes a rectangle cut from one image into another.

An entropy regularizer adds minus the log of each descriptor's distance to its nearest neighbor from a different source image. This term is the Kozachenko-Leonenko estimate of entropy, where high entropy means spread out. So the regularizer pushes close neighbors apart. It spreads descriptors evenly, so that a single distance threshold means the same thing across the space.

SSCD vectors are unit length, so cosine similarity and Euclidean distance are tied by $\|a-b\|^2 = 2 - 2\cos(a,b)$. To see why, expand the square. The squared distance is the squared length of a, plus the squared length of b, minus 2 times their dot product. Both lengths are 1, and for unit vectors the dot product is the cosine.

The SSCD README gives a threshold for the `sscd_disc_mixup` model. DISC2021 pairs with cosine similarity above 0.75 are copies with 90 percent precision. That matches a Euclidean distance below about 0.7: 2 - 2 x 0.75 = 0.5, and the square root of 0.5 is 0.707. DISC2021 is the DISC21 benchmark of lesson 4. So 9 of every 10 pairs above 0.75 are true copies.

To search millions of such vectors, systems use an **approximate nearest neighbor** (ANN) index. An ANN index finds the closest vectors fast because it searches only the most promising part of the data. In return, it accepts an occasional miss. The *Vector search and ANN* course teaches how HNSW, IVF and product quantization do this. Here we treat the index as a black box that returns the top candidates for a cosine threshold.

Which learned embedding should you use? SSCD is trained for copies. Its augmentations are the edits of copy detection, and its entropy term spreads unrelated images apart. Other embeddings have a different goal. General self-supervised embeddings such as DINOv2, and image-text embeddings such as SigLIP 2, learn to place images with the *same content* close. The *CLIP and image embeddings* course covers them and how to choose one.

In the SSCD paper's DISC2021 table, a DINO ViT-B/16 baseline scores 32.2 micro-AP against 61.5 for SSCD. Lesson 10 shows the same gap in a small form: SigLIP 2 puts similar but distinct images almost on top of their originals.

**Animation: Cosine threshold to Euclidean threshold for unit vectors**
1. At the README's suggested cosine of 0.75, the equivalent Euclidean distance is sqrt(0.5) = 0.707. Any approximate nearest neighbor index that uses L2 distance (such as FAISS, Facebook AI Similarity Search) can apply the same cut.
2. Raising the threshold to 0.9 tightens the Euclidean radius to 0.447: fewer false matches, more missed copies. The right value depends on your data, so measure precision and recall on labeled pairs, as in lesson 4.

**Animation: A two-stage near-duplicate pipeline**
1. Cheap path: a perceptual hash and an exact Hamming index catch re-uploads, resizes, recompressions and tone edits with a few bit operations per comparison.
2. Robust path: a learned copy descriptor in an approximate nearest neighbor index catches crops, overlays and composites that the hash misses, at the cost of running a neural network on every image.
3. The SSCD paper describes copy detection as retrieval of a shortlist followed by verification, often by matching local descriptors (vectors for small image patches). Both paths only propose candidates; the final decision is a separate, careful step.

> **key:** Choose by the edits you must survive. For resizes, recompression and tone changes, a perceptual hash with Hamming search is cheap and exact. For crops, overlays, rotations and composites, use a learned copy descriptor with nearest neighbor search. In both cases, tune the threshold on labeled pairs from your own traffic.

**Quiz:** A PDQ lookup returns a stored hash at distance 26 from the query. The query's quality score is 20. What should the system do by default?
A. Report a confident match, since 26 is under 31
B. Recompute the hash at 128 bits
C. Treat the query hash as unreliable and not trust the match, since the guide is to discard quality 49 or less
D. Rotate the image 90 degrees and try again

*Answer:* C. Treat the query hash as unreliable and not trust the match, since the guide is to discard quality 49 or less. Low quality means the image is nearly featureless, for example close to a solid color. Such hashes collide with many unrelated images. The PDQ README recommends that you discard hashes with quality 49 or less, however close the distance looks.

**Quiz:** A platform must catch reposts of a known image. Users have cropped the image to a square and covered it with a caption. Which approach fits best?
A. aHash with a looser threshold of 20
B. A learned copy descriptor such as SSCD with nearest neighbor search and verification
C. PDQ with all 8 dihedral hashes
D. SHA-256 of the decoded pixels

*Answer:* B. A learned copy descriptor such as SSCD with nearest neighbor search and verification. Crops and overlays change what lands in each cell of a global hash. PDQ's own documentation puts deep crops out of scope. Dihedral hashes only cover rotations and flips. SSCD trains with crops and text overlays as augmentations. So copies under those edits stay close in its embedding space.

**Quiz:** Why does PDQ use 256 bits where pHash uses 64?
A. 256-bit integers are faster to XOR
B. More bits keep unrelated images far apart even in web-scale collections, where a 64-bit hash with a useful threshold yields many chance matches
C. The DCT requires 256 outputs
D. To store the image's color histogram

*Answer:* B. More bits keep unrelated images far apart even in web-scale collections, where a 64-bit hash with a useful threshold yields many chance matches. Take 64 bits and threshold 10 with uniform random hashes. That already gives about 10 chance candidates per query in a billion images. With 256 bits and threshold 31, the random-collision rate is astronomically small. The PDQ authors call 256 bits appropriate for web scale.

## Lesson 7: Partial copies: crops, captions, composites and verification

Lesson 6 warned that global descriptors fail on crops and overlays. The synthetic images of this course's lab (lesson 10) make the size of the failure easy to see. The lab is one run, so the numbers describe that set, not photos. The deep crops and composites are an extra query set that we built from the lab's 300 originals.

Take a white caption bar over the top 30% of the image. The median pHash distance is then 22, and only 9% of 300 copies are within 10. Our PDQ-style 256-bit hash gets a median of 102, and none are within 31. (The PDQ-style hash is our own approximation of PDQ and is not bit-compatible with Meta's reference; see lesson 10.)

A random crop that keeps 55 to 70% of each side gives pHash a median of 30 and no matches at all. A screenshot makes this kind of copy. A composite gives the same result: the source shrunk to about half size and pasted onto another image.

Real systems split the job in two, as the SSCD paper describes:

1. A **retrieval stage** uses a global descriptor to return a short candidate list.
2. A **verification stage** checks each candidate carefully, often by matching local descriptors.

Retrieval can be loose because verification is strict. Verification can be slow because it runs only on a handful of candidates. The lab did not run SSCD. As a stand-in, we shortlist with SigLIP 2 image embeddings. The source is in the top 5 of 300 references for 93% of captioned copies, 95% of deep crops and 57% of composites.

**Animation: Shortlist, then verify each candidate**
1. Stage 1 is the search from lessons 5 and 6: one vector or hash per image and a fast index. It only has to put the source somewhere in the top K, not at rank 1.
2. Stage 2 runs per candidate: detect keypoints, describe the patch around each, and keep the matches that pass Lowe's ratio test (the best match must be clearly closer than the second best). All of this is taught in the Local feature matching course.
3. RANSAC (random sample consensus) fits warps to random small sets of matches and keeps those that agree on the best homography, a single perspective warp from query to candidate. A crop or pasted region is one warp; chance matches do not agree.
4. The decision rule is one number: declare a copy when the inlier count reaches T. Cost is K times (matching plus RANSAC) per query, which is why K stays small.

The rule needs a threshold too, so we measured it. For each query, we compared against each of the 5 shortlisted references in three steps:

- OpenCV's ORB features, up to 1,000 per image. ORB finds corner-like keypoints and describes each with 256 bits, compared by Hamming distance.
- A 0.75 ratio test. It keeps a match only if its best descriptor distance is under 0.75 times the second best.
- RANSAC with a 5-pixel tolerance.

Smooth images are a problem. ORB found a median of 0 keypoints on our gradient and texture images, 27 on the shape images and 524 on the text images. So the figure below uses only shape and text sources. A false candidate is any shortlisted reference that is not the source. For composites, the background image is also a real source, so we leave it out.

**Animation: Inlier rule: accepted candidates, shape and text sources**
1. Caption bar over 30%: at T = 20 the source passes for 67% of shortlisted cases and wrong candidates for 2.0%. Raising T trades the first number for the second.
2. Deep crop: a 55 to 70% window has fewer shared keypoints, so only 36% of sources pass at T = 20 although the shortlist held 97% of them; wrong candidates almost never pass (0.3%).
3. Composite: the source is half-size inside another image, 42% pass at T = 20, 0.2% of wrong candidates. For shape and text sources SigLIP 2 had shortlisted the source 85% of the time, so here the check, not the shortlist, limits recall.

Here is one worked case: the first captioned image in the lab, a shape scene with quality 100. Its pHash distance to its source is 16, and its PDQ-style distance is 58. Both are over their thresholds. SigLIP 2 ranks the source first, but with cosine 0.839 against 0.829, 0.825, 0.824 and 0.823 for the next four. The margin is 0.01, while another caption copy's source scored only 0.810. So no single global threshold works.

Verification settles the case: 66 RANSAC inliers with the source and 0 with each of the other four. On another image the source came second (0.810 against 0.811). Verification still gave 16 inliers against 0.

> **warn:** Verification proves that two images share regions, not that one is a copy of the other. Look at our text hard negatives: the same image with one or two of its three lines of text replaced. They kept a median of 155 inliers against their originals, and 89% passed T = 20. A changed caption may need to count as a different image. In that case, add a rule about *how much* of the query the inliers must cover, or send such cases to review.

**Multi-region hashing** is a cheaper alternative to verification. You also hash crops of every reference, so a cropped query can match one of them. It helps only where the crop windows line up.

We tried 6 regions per reference: the full image, four 65% corners and the center. Deep-crop recall at pHash 10 rose from 0% to 8%. Next we tried 75 crops plus the full image: three window sizes on a 5x5 grid, 76 entries per reference. Recall reached 54%. But the index grew from 300 to 22,800 entries. Hard-negative queries that matched some other reference rose from 5% to 17%.

**Animation: Multi-region hashing for deep crops (pHash, t = 10)**
1. Recall on 300 deep crops. More regions per reference means a better chance that one window lines up with the crop.
2. Cost of that recall: the share of hard-negative queries that now match some other reference's region, from 5% to 17%. Every extra entry is another chance for a false match, as in lesson 4.

**Predict:** SigLIP 2 put the source in its top 5 for 93% of captioned copies but only 57% of composites. Predict why composites are harder for a global embedding.

*Answer:* **The composite is mostly another image.** A global embedding summarizes the whole frame. In a composite the source covers roughly a quarter of the frame. So the vector sits closer to the background picture, which is itself a real source. To find small pasted regions, you need region-level search (embedding crops of the query or references) or local-feature retrieval.

**Quiz:** A moderation team must catch screenshots that keep about 60% of a known image's width and height. Which plan fits best?
A. Lower the pHash threshold to 4 so matches are stricter
B. Shortlist with a learned copy descriptor, then verify the top candidates with local features and an inlier threshold
C. Hash 8 dihedral variants of each reference
D. Store MD5 hashes of every reference crop

*Answer:* B. Shortlist with a learned copy descriptor, then verify the top candidates with local features and an inlier threshold. A 60% crop changes every cell of a global hash, so no threshold or dihedral variant helps. MD5 needs exact bytes. A descriptor trained on crops can still rank the source among the top candidates. Verification then confirms the shared region at a strict inlier threshold.

**Quiz:** You add 75 crops of every reference to a pHash index. What happens, according to the lab?
A. Recall on deep crops rises, and false matches also rise because each query meets far more entries
B. Recall and precision both rise, at no cost
C. Nothing changes, because pHash is crop-invariant
D. Only the index size changes

*Answer:* A. Recall on deep crops rises, and false matches also rise because each query meets far more entries. Deep-crop recall rose from 0% to 54%. But the index became 76 times larger, and hard-negative queries that matched another reference rose from 5% to 17%. More entries give an unrelated hash more chances to land within the threshold.

## Lesson 8: Adversaries: evading and colliding perceptual hashes

So far every edit was accidental. Moderation is the main use of PDQ and ThreatExchange, and there some uploaders are adversaries. Two threat models matter:

- **Evasion**: the adversary keeps a listed image recognizable but pushes its hash beyond the threshold, so the system does not match it.
- **Collision**: the adversary pushes an unrelated, innocent-looking image *within* the threshold of a listed hash. The goal is to get it falsely flagged or to flood human review.

Meta's design document is direct. Syntactic hashes like PDQ are for lightly, non-adversarially modified images. Active adversaries can modify images to evade them.

Linear, low-frequency hashes are easy to steer. pHash is a DCT, which is linear, followed by a comparison with the median. Suppose you add a faint copy of one DCT cosine pattern to the image. Then exactly one coefficient changes, because the patterns are orthogonal: each one's sum of products with any other is zero.

Take the 8x8 toy from lesson 3. Add a times the pattern for (u, v), with u and v both at least 1. This changes $X_{u,v}$ by 64a and nothing else. When one index is 0, the change is 128a.

$$
\Delta X_{u,v} = 4a\sum_{m=0}^{7}\cos^2\frac{\pi u(2m+1)}{16}\sum_{n=0}^{7}\cos^2\frac{\pi v(2n+1)}{16} = 4a \cdot 4 \cdot 4 = 64a
$$
*Each sum of squared cosines over 8 samples is N/2 = 4 for a nonzero frequency (and 8 for frequency 0). So a move of 40 in a coefficient costs a pattern with amplitude 40/64, under one gray level.*

**Animation: Evading the 16-bit toy pHash**
1. The toy's 4x4 low block from lesson 3, median 41.5, hash 8877. The attacker looks for coefficients closest to the median: they are the cheapest bits to flip.
2. Outlined: 55 and 57 sit just above the median, 28 and -347 below it. The plan: push the first two down and the other two up, past wherever the new median lands.
3. After adding four faint cosine patterns and rounding to whole pixels: 55 became 23, 57 became 20, 28 became 43, -347 became 63. The new median is 33.0. Other coefficients moved by a few units from rounding.
4. The new hash is 9972: 4 of 16 bits differ from 8877, as many as the whole-cell shift in lesson 3 caused, yet no pixel moved by more than 4 of 255.

**Animation: The pixel change that did it (new minus old)**
1. A smooth vertical stripe pattern of plus or minus 1 to 4 levels, mean absolute change 2.06. On a 0 to 255 scale this is invisible, and the toy's aHash changed in 1 of 64 bits, its dHash in 1 of 56.

**Predict:** We ran the attack once on 60 detailed synthetic lab images (quality at least 50). The pipeline: edit low DCT coefficients of the 32x32 thumbnail, paint the smooth pattern on the 256x256 image, round, re-hash. Predict the median largest pixel change needed to push pHash past the threshold of 10.

*Answer:* **5 gray levels.** The median pHash distance after the attack was 12, and all 60 images ended at 11 or more. The median PSNR was 44 dB. PSNR (peak signal-to-noise ratio) is $10\log_{10}(255^2/\text{MSE})$, where MSE is the mean squared pixel difference. Above about 40 dB, differences are hard to see.

The attack targeted only pHash. Three other hashes still matched every attacked image at their thresholds: aHash, wHash (a wavelet hash, defined in lesson 10) and our PDQ-style hash. dHash matched 92% of them.

**Animation: Evading pHash in the lab: bits that differ, percent**
1. Evasion, median over 60 images: pHash moves 12 of 64 bits (18.8%), past the 10-bit line (15.6%), while the other hashes barely move: 1, 3 and 2 of 64, and 8 of 256.

Learned perceptual hashes are not automatically safer. Struppek et al. studied NeuralHash, the 96-bit deep perceptual hash that Apple announced in 2021. Apple planned to match photos on the device against a database of known child sexual abuse material before upload. Apple dropped the plan in December 2022.

An attacker can compute a network's gradients. With those gradients, the standard evasion attack of Struppek et al. flipped at least one hash bit for every test image. It needed about 5 optimization steps on average, with an SSIM (a structural image similarity, 1 for identical) of 0.9999. They also forced hash collisions in about 91% of images. Plain edits also worked: a horizontal flip changed 29% of the bits and a vertical flip 37%.

Defenses follow from these mechanisms. First, use more than one independent signal. In our lab, the attack on pHash left aHash, wHash and our PDQ-style hash matching every attacked image, and dHash 92% of them.

Collision cost more. We pulled 60 images toward an unrelated pHash. They ended a median 8 bits from the target (82% within 10), but needed visible changes (PSNR 22.6 dB, largest pixel change 57). The dHash distance stayed a median 23 bits away.

For consequential decisions, prefer learned copy descriptors plus local verification. Send matches that trigger actions against a person to human review.

Keep part of the pipeline out of the attacker's reach. Struppek et al. suggest a second server-side hash that the attacker cannot query. This has a privacy cost: the server must see the images. They note that restricted model access blocks gradient attacks but not ordinary transformations. They also show that hashes leak some information about image content.

These findings fed a policy debate. Struppek et al. conclude that deep perceptual hashing in its current form is not ready for robust client-side scanning. They cite two risks. Evasion would let listed material through, and collisions could frame innocent users.

Meta's position in the PDQ document is narrower. Meta made PDQ and TMK+PDQF open so that companies can *share* hashes of content that stronger, private matching systems have already found. The open hash is a common exchange format, not the whole defense.

> **key:** Assume that an adversary can compute any hash you publish and steer it. Linear hashes are cheap to steer, and neural ones yield to gradients. Robustness comes from combining independent signals, verifying, and reviewing consequential matches. It does not come from one threshold.

**Quiz:** An attacker evades your pHash index with faint low-frequency patterns. Based on the lab, which single change most directly restores detection of those images?
A. Raise the pHash threshold from 10 to 30
B. Switch pHash to use the mean instead of the median
C. Hash only the DC coefficient
D. Also check a second, independent hash such as dHash or wHash and match if either is within its threshold

*Answer:* D. Also check a second, independent hash such as dHash or wHash and match if either is within its threshold. The attack moved pHash by about 12 bits, while dHash, wHash and the PDQ-style hash barely moved. A pHash threshold of 30 would also admit unrelated images (lesson 4's distractor problem). DC alone carries almost no information. A determined attacker could target several hashes at once. So a second hash raises the cost, but it does not end the game.

**Quiz:** What does a collision attack on a moderation hash list try to achieve?
A. Make an innocent-looking image hash within the threshold of a listed image, causing false flags or review overload
B. Make a listed image unrecognizable to people
C. Recover the original image from its hash
D. Slow down the Hamming index

*Answer:* A. Make an innocent-looking image hash within the threshold of a listed image, causing false flags or review overload. Evasion hides listed content. Collision does the reverse: it makes benign content match. Struppek et al. forced NeuralHash collisions in about 91% of test images. Recovering image content from a hash is a separate privacy concern, which they also studied.

## Lesson 9: Deduplicating a collection: from matching pairs to clusters

A lookup asks which stored images match one new image. Deduplication asks which images in a whole collection are copies of each other. You need it for a photo library, a scraped training set or a moderation archive.

The first step is a **self-join**: find every pair within the threshold. To do so, use each image as a query against an index of all the others. For hashes, use MIH from lesson 5. For embeddings, use an ANN index from the *Vector search and ANN* course.

Take the 4,800 synthetic lab images of lesson 10. A vectorized all-pairs pHash comparison took 0.06 s (one run) and found 14,379 pairs within distance 10.

Pairs are not groups. To turn pairs into groups we use **union-find**, a disjoint-set structure. It works like this:

- Every image starts in its own set.
- `union(a, b)` merges the sets that hold a and b.
- `find(x)` returns a set's representative by following parent links. It shortens the path as it goes (path compression).

After the structure processes every pair, images with the same representative form one cluster. A cluster is a connected component of the match graph.

**Animation: Union-find on 8 images and 7 matching pairs**
1. A toy: A, B, C are copies of photo 1, D and E of photo 2 (a similar but different picture), F, G, H of photo 3. Edge labels are Hamming distances of the 7 pairs found within 10.
2. Union every pair. A-B, B-C and A-C join photo 1; F-G and G-H join photo 3; D-E joins photo 2.
3. The pair C-D at distance 9 also passes, so sets 1 and 2 merge: 5 images, 2 different photos. A and E were never compared directly. This is chaining: similarity is not transitive.
4. Linking only pairs at distance 6 or less drops C-D and recovers the three photos. The edges that were fine for a lookup were too loose for linking.

```
parent = {x: x for x in "ABCDEFGH"}
def find(x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]   # path halving
        x = parent[x]
    return x
def union(a, b):
    ra, rb = find(a), find(b)
    if ra != rb: parent[rb] = ra

pairs = [("A","B",3), ("B","C",4), ("A","C",6), ("C","D",9),
         ("D","E",2), ("F","G",1), ("G","H",5)]
for t in (10, 6):
    for x in parent: parent[x] = x
    for a, b, d in pairs:
        if d <= t: union(a, b)
    groups = {}
    for x in parent: groups.setdefault(find(x), []).append(x)
    print(f"link if d <= {t}:", sorted("".join(g) for g in groups.values()))

# link if d <= 10: ['ABCDE', 'FGH']
# link if d <= 6: ['ABC', 'DE', 'FGH']
```
*The toy above, run as written. The two output lines are the real output. Path halving points each visited node at its grandparent, a simple form of path compression.*

**Predict:** In the lab collection, 300 originals each have 14 edited copies, plus 300 hard negatives: 600 true groups in 4,800 images. We run union-find over all pHash pairs within 10. Predict the size of the largest cluster.

*Answer:* **733 images, drawn from 250 different true groups.** 418 of them are rendered-text images. Their thumbnails all look alike (three lines of text on a gradient). So many cross-group pairs fall within 10, and union-find chains them together. We also measured pairs: only 3.7% of the pairs in a common cluster were real copies. A threshold fine for single lookups produced one giant false cluster.

**Animation: Linking rules on 4,800 lab images (pHash)**
1. Pair precision: of all image pairs put in one cluster, the share that are true copies. Linking only to a cluster's first member (its representative) scores best, 73%; plain union-find at 10 scores 3.7%.
2. Pair recall: the share of true copy pairs that end up together, 16 to 34%. All are low because pHash puts few flips, 90-degree rotations, borders, captions or 30% crops within 10 (0 to 9%, lesson 10): the hash caps recall and stricter rules lower it more.
3. Largest cluster as a share of 4,800 images: 733 (15%) for plain union-find, 108 at d <= 6, 519 with the quality gate (text scores 100, so it does not help), 78 with two hashes, 30 with representatives.

The remedies trade recall for purity:

- A **stricter linking threshold** than the lookup threshold (6 instead of 10) cuts chains at their weakest links.
- **Two hashes must agree** (pHash and dHash both within 10). This rule removes pairs that only one hash confuses.
- A **diameter check** splits any cluster whose farthest pair exceeds the threshold.
- **Joining a representative**, also called leader clustering, adds an image to a cluster only if it is within t of the cluster's first member. So no member can be far from that first member, and chains cannot form. The price is order dependence and missed links between members.

Within each group, you then keep one image and record the rest as duplicates. Common choices:

- the highest resolution
- the earliest upload (often the original)
- the best quality (the fewest compression artifacts, or the highest PDQ quality score)
- the one with the most complete metadata

For training data, the choice can be about diversity instead. From each group of semantic duplicates, SemDeDup keeps the image least similar to its cluster's centroid and removes the rest.

**SemDeDup** (Abbas et al., Meta AI, 2023) deduplicates training sets by meaning, not by pixels. It follows these steps:

1. Embed every image with a pretrained CLIP image encoder.
2. Run k-means into k = 50,000 clusters.
3. Compute all pairwise cosine similarities, but only within each cluster.
4. Treat pairs above $1 - \epsilon$ as semantic duplicates.

LAION-440M is a filtered 440-million-image subset of LAION-2B. On LAION-440M, 30% of images had a duplicate at $\epsilon = 0.00095$. Removal of 37% caused no performance drop. Removal of 50% gave almost the same CLIP performance with about half the training time.

$$
\frac{n^2}{2} \;\longrightarrow\; k \cdot \frac{(n/k)^2}{2} = \frac{n^2}{2k}
$$
*Comparison only within k equal clusters divides the pairs by k. The paper counts n squared, not n squared over 2. All pairs of LAION-440M need about 1.9 x 10^17 comparisons, against the paper's 4.6 x 10^12 within clusters (n^2/k gives 3.9 x 10^12). That is roughly five orders of magnitude fewer.*

Duplicates also corrupt evaluation. Barz and Denzler found near-duplicates in the training set for 3.3% of CIFAR-10 test images and 10% of CIFAR-100 test images. They built duplicate-free test sets (ciFAIR). On those sets, accuracy dropped by 9 to 14% relative to the original. The *CLIP and image embeddings* course covers how to choose the embedding for semantic dedup. Lesson 3 of the *How LLMs are trained* course covers near-duplicate removal for text with MinHash.

> **key:** Use a stricter rule to link than to look up. Union-find turns every borderline pair into a merge, and merges chain.

**Quiz:** Images X and Y are within threshold, and Y and Z are within threshold. X and Z are far apart. After union-find, where are they?
A. X and Y in one cluster, Z alone
B. Three separate clusters, because X and Z disagree
C. All three in one cluster, because union-find follows connected components
D. It depends on the order pairs are processed

*Answer:* C. All three in one cluster, because union-find follows connected components. Union-find merges whole sets. So X-Y and Y-Z put all three in one component, whatever the order. That is the chaining problem. A diameter check, or links only to a cluster representative, would keep X and Z apart.

**Quiz:** Why does SemDeDup run k-means before comparing embeddings?
A. k-means improves the embeddings' quality
B. Duplicates almost always fall in the same cluster, so comparing only within clusters cuts the n squared pairs by a factor of about k
C. Cosine similarity is undefined across clusters
D. k-means removes the duplicates by itself

*Answer:* B. Duplicates almost always fall in the same cluster, so comparing only within clusters cuts the n squared pairs by a factor of about k. Near-identical embeddings land in the same k-means cell. So a comparison within each cluster finds almost all of them at a fraction of the cost: 4.6 x 10^12 instead of 1.9 x 10^17 comparisons on LAION-440M.

## Lesson 10: Lab: build, attack and evaluate a near-duplicate index

This lab measures what the course has described. We generated a synthetic collection for it, with 4,800 images in all:

- 300 originals at 256x256: 75 each of shape scenes, smooth textures, rendered text and color gradients.
- 14 edited copies of each original. The first seven are JPEG at quality 90, 30 and 10, half-size resize, brightness x1.3, contrast x1.5, gamma 0.6. The other seven are 10% and 30% center crops scaled back, 5 and 90 degree rotations, mirror flip, 30% caption bar, 15% border.
- One hard negative for each original: the same scene with one small content change. A shape moved and recolored, a new noise pattern, one or two of the three text lines replaced, or a color blob mirrored and recolored.

Everything ran once, on an Apple M5 Pro CPU with 2 threads. Every number in this lab and in lessons 7 to 9 is one run on this synthetic set.

We hash every image five ways, all written from scratch:

- aHash, dHash and pHash, as in lessons 1 to 3.
- A **wavelet hash** (wHash), as in ImageHash.
- A **PDQ-style** 256-bit hash with its quality score. It follows Meta's design document and reference C++. The steps are luminance, a tent filter (two box-filter passes per axis), 64x64 decimation, the 16x16 low block of the DCT, and the median.

Our PDQ-style code is not the reference implementation and is not bit-compatible with real PDQ. We also embed every image with SigLIP 2 (base, patch 16, 224 pixels). The embedding took 49 ms per image on 2 threads.

The wavelet hash uses the **Haar transform**: replace each pair of neighbouring values by their scaled sum and difference. Apply it along rows and then columns. One level splits an image into four half-size bands. The LL band (low in both directions) is a blurred half-size copy. ImageHash's `whash` works in these steps:

1. Resize to a power of two.
2. Remove the very coarsest LL coefficient (the overall mean).
3. Repeat the transform until LL is 8x8.
4. Threshold those 64 values at their median, the same final step as pHash.

```
import numpy as np

def haar2(a):                      # one level of the 2D Haar transform
    r = np.sqrt(2)
    lo = (a[0::2] + a[1::2]) / r     # rows: sums
    ll = (lo[:, 0::2] + lo[:, 1::2]) / r   # then columns: sums
    return ll                        # (the three detail bands are dropped)

def whash(gray, n=8):                # gray: 2^k x 2^k array in [0, 1]
    a = gray - gray.mean()           # same as zeroing the top-level LL
    while a.shape[0] > n:
        a = haar2(a)
    return a > np.median(a)          # 64 bits for n = 8
```
*The core of our wavelet hash, matching ImageHash's whash with mode 'haar'. The code keeps only the LL band at each level. So it is a cascade of 2x2 block averages, up to a constant factor.*

**Animation: Recall per edit at the usual threshold (300 copies each)**
1. aHash, distance at most 10 of 64. Photometric edits and resizing mostly survive; crops, rotations, flips, captions and borders do not.
2. dHash. Similar, but it is the best hash on the caption bar (53%): the unchanged lower 70% keeps most neighbour comparisons, while borders shift every column (2%).
3. pHash is the strictest of the 64-bit hashes: 77% on JPEG 10 and only 48% on a 10% crop. It pays for that with fewer false matches, shown next.
4. wHash behaves much like aHash, which is expected: its LL band is a cascade of block averages compared with their median.
5. PDQ-style, at most 31 of 256 bits. Its 16x16 DCT includes mid frequencies, so on our small, smooth images even mild edits move many bits; on images with quality 50 or more, JPEG 30 recall is 99%.
6. SigLIP 2, cosine at least 0.90. Geometric edits are no problem (rotate 90: 94%, border: 100%), but heavy JPEG (29%) and the text caption (0%) pull the vector away.

Recall alone flatters loose methods, so we counted false matches on the same images.

- Hard negatives within the threshold: aHash 61%, dHash 58%, pHash 29%, wHash 63%, PDQ-style 9%.
- Pairs of unrelated originals within the threshold: aHash 1.4%, dHash 2.7%, wHash 2.1%, pHash 0.018% (8 of 44,850 pairs) and PDQ-style none. The closest unrelated PDQ-style pair is at 52 of 256.
- SigLIP 2 gives hard negatives a median cosine of 0.987 (82% at 0.90 or more). Even unrelated synthetic originals get a median of 0.776, with 17.5% above 0.90.

To score everything on one scale, we used the DISC21 protocol from lesson 4:

- References are the 300 originals.
- Queries are the 4,200 copies, plus the 300 hard negatives as distractors.
- Every (query, reference) pair gets a confidence: minus the Hamming distance, or the cosine. That is 1.35 million pairs in all.
- We compute micro-AP over the pooled list and take tied scores as one group.

Top-1 asks a simpler question: is the right original the best-scoring reference for a copy?

**Animation: One protocol, six methods (4,500 queries x 300 references)**
1. Micro-AP. pHash (0.575) and PDQ-style (0.581) lead; dHash is last (0.119): at distance 0 it scored 2,683 wrong pairs, mostly low-detail images, against 729 true copies, right at the top of the list.
2. Top-1 for copies: SigLIP 2 finds the right original first for 93% of copies, the hashes for 61 to 64%. Its ranking is far better than its threshold behaviour.
3. Recall at 90% precision, the best recall any threshold reaches while keeping 9 of 10 reported pairs correct: pHash 49.9%, PDQ-style 46.1%, SigLIP 2 34.1%, and 0 for the others.

**Predict:** SigLIP 2 ranks the right reference first for 93% of copies. Yet its micro-AP (0.487) is below pHash's (0.575). Predict the reason before you read on.

*Answer:* **Its scores are not a copy score.** SigLIP 2 was trained to put images with the same content close. So a hard negative (the same scene with one small content change) gets a median cosine of 0.987. That is higher than many true copies after JPEG 10 or a caption.

Micro-AP needs one threshold across all queries, and no cosine separates those groups. Within a single query the true copy still tends to win, and top-1 measures only that. So copy detection trains its own descriptor (SSCD) instead of reusing a general embedding.

The quality score earns its place. Our originals had a median PDQ-style quality of 100 for text, 58 for shapes, 29 for textures and 6 for gradients. So 44% of all 4,800 images scored 49 or less (our synthetic images are smoother than photos). With aHash, 641 unrelated original pairs fell within 10, and 89% of them involved a low-quality image. If you filter those images, or treat their matches as weak, you remove most chance collisions at once.

Index timings, one run each, Python unless noted.

On the 4,800 pHash codes with 400 queries at radius 10:

- A numpy linear scan took 3 microseconds per query.
- Our MIH (4 tables of 16 bits) took 70 microseconds, with 548 probes and 83 candidates.
- Our BK-tree took 1.3 ms, with 2,931 distance computations, 61% of the collection.

On 1,000,000 uniform random codes:

- The linear scan took 0.41 ms per query.
- MIH checked 1,044 candidates at radius 4 and 8,358 at radius 10, but took 0.5 and 3.7 ms.
- The BK-tree at radius 4 computed 25,732 distances in 18.7 ms.

**Animation: Distance checks per query, 1,000,000 random 64-bit codes**
1. As a percent of the linear scan's 1,000,000 checks: 2.57%, 0.10% and 0.84%. The indexes do far less work, yet a vectorized C scan won on wall-clock time here because our indexes run in Python: compare work, not only seconds.

```
from collections import defaultdict
from itertools import combinations

def build(codes, m=4, s=16):
    tables = [defaultdict(list) for _ in range(m)]
    for i, c in enumerate(codes):
        for j in range(m):
            tables[j][(c >> (s * j)) & ((1 << s) - 1)].append(i)
    return tables

def query(tables, codes, q, r, m=4, s=16):
    rad, cand = r // m, set()
    flips = [sum(1 << p for p in pos) for k in range(rad + 1)
             for pos in combinations(range(s), k)]
    for j in range(m):
        key = (q >> (s * j)) & ((1 << s) - 1)
        for f in flips:                  # every key within rad bits
            cand.update(tables[j].get(key ^ f, ()))
    return [i for i in cand if bin(codes[i] ^ q).count("1") <= r]
```
*The heart of our MIH. We checked that it returns exactly the same matches as the linear scan for every query. Faiss offers the same method in C++ as IndexBinaryMultiHash. Faiss is not installed here, and we did not run it.*

Lessons 8 and 9 hold the other two experiments. In lesson 8, a faint pattern evaded pHash on every attacked image, while at least one other hash still matched each of them. In lesson 9, plain union-find over these 4,800 images chained 733 images from 250 groups into one cluster.

Together the measurements suggest a design:

- a strict pHash or PDQ lookup, gated by quality, for cheap exact re-uploads
- a learned copy descriptor shortlist for crops, captions and composites
- local verification before any consequential action
- a stricter rule for linking than for lookup

> **key:** Measure with distractors and one global threshold. A method that ranks well (SigLIP 2, top-1 93%) can still threshold badly (micro-AP 0.487). A hash that recalls everything (aHash on resizes) can drown you in false matches on low-detail images.

**Quiz:** In the lab, dHash had the lowest micro-AP (0.119), although its recall on most edits was similar to aHash's. What best explains the low score?
A. dHash is slower to compute
B. dHash uses 56 bits
C. dHash cannot be indexed with MIH
D. Many unrelated low-detail images got dHash distances of 0 to 2, tying with true copies at the top of the pooled list

*Answer:* D. Many unrelated low-detail images got dHash distances of 0 to 2, tying with true copies at the top of the pooled list. The most confident pairs dominate micro-AP. At distance 0, dHash had 2,683 wrong (query, reference) pairs against 729 true copies. Most involved smooth, low-detail images. Their neighbour differences are tiny, so their bits are close to arbitrary. Unrelated pairs within 10 were 2.7% for dHash, against 0.018% for pHash.

**Quiz:** Your Python MIH does about 1,000 times fewer distance checks than a linear scan. Yet the numpy linear scan is faster on 1 million codes. What should you conclude?
A. Wall-clock time depends on implementation: a vectorized C loop beats interpreted Python, so compare work counts or use a compiled index such as Faiss
B. MIH is not exact
C. Linear scan is always faster than MIH
D. Hamming distance is too cheap to index

*Answer:* A. Wall-clock time depends on implementation: a vectorized C loop beats interpreted Python, so compare work counts or use a compiled index such as Faiss. MIH returned exactly the linear scan's matches with far fewer checks. The per-check cost differs by orders of magnitude between numpy's compiled popcount loop and Python dictionaries and sets. PDQ's documentation makes a similar point: do not underestimate a well-implemented linear scan at moderate sizes.

## Sources

- [Neal Krawetz: Looks Like It (aHash, pHash)](https://www.hackerfactor.com/blog/index.php?/archives/432-Looks-Like-It.html)
- [Neal Krawetz: Kind of Like That (dHash)](https://www.hackerfactor.com/blog/index.php?/archives/529-Kind-of-Like-That.html)
- [ImageHash library (Python)](https://github.com/JohannesBuchner/imagehash)
- [ImageHash source: average_hash, dhash, phash](https://github.com/JohannesBuchner/imagehash/blob/master/imagehash/__init__.py)
- [Meta ThreatExchange: PDQ README](https://github.com/facebook/ThreatExchange/tree/main/pdq)
- [Meta: The TMK+PDQF and PDQ hashing algorithms (hashing.pdf)](https://github.com/facebook/ThreatExchange/blob/main/hashing/hashing.pdf)
- [Norouzi, Punjani, Fleet: Fast Exact Search in Hamming Space with Multi-Index Hashing](https://arxiv.org/abs/1307.2982)
- [pybktree: BK-tree implementation and notes](https://github.com/benhoyt/pybktree)
- [Nick Johnson: Damn Cool Algorithms, BK-Trees](http://blog.notdot.net/2007/4/Damn-Cool-Algorithms-Part-1-BK-Trees)
- [Pizzi et al.: A Self-Supervised Descriptor for Image Copy Detection](https://arxiv.org/abs/2202.10261)
- [SSCD code, models and thresholds](https://github.com/facebookresearch/sscd-copy-detection)
- [Douze et al.: The 2021 Image Similarity Dataset and Challenge (DISC21)](https://arxiv.org/abs/2106.09672)
- [Zauner: Implementation and Benchmarking of Perceptual Image Hash Functions (thesis, 2010)](https://www.phash.org/docs/pubs/thesis_zauner.pdf)
- [PDQ reference C++: pdqhashing.cpp (quality metric, DCT, dihedral hashes)](https://github.com/facebook/ThreatExchange/blob/main/pdq/cpp/hashing/pdqhashing.cpp)
- [Meta ThreatExchange: TMK video hashing](https://github.com/facebook/ThreatExchange/tree/main/tmk)
- [Struppek et al.: Learning to Break Deep Perceptual Hashing: The Use Case NeuralHash](https://arxiv.org/abs/2111.06628)
- [Abbas et al.: SemDeDup, data-efficient learning at web-scale through semantic deduplication](https://arxiv.org/abs/2303.09540)
- [Barz, Denzler: Do We Train on Test Data? Purging CIFAR of Near-Duplicates](https://arxiv.org/abs/1902.00423)
- [Faiss wiki: binary indexes, IndexBinaryHash and IndexBinaryMultiHash](https://github.com/facebookresearch/faiss/wiki/Binary-indexes)
- [SigLIP 2 base patch16-224 model card](https://huggingface.co/google/siglip2-base-patch16-224)
