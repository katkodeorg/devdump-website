# Near-duplicate image search with perceptual hashes

How aHash, dHash, pHash and PDQ turn images into bits, how to search, measure and attack them, and how learned copy descriptors, verification and clustering finish the job.

Applied AI · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/near-duplicate-image-search

## What you will learn

- Compute aHash, dHash and a DCT-based pHash by hand and predict which edits each survives
- Sweep a threshold on labeled pairs, read precision and recall, and compute micro-AP as DISC21 does
- Explain the pigeonhole guarantee behind multi-index hashing and estimate its probes and candidates
- Trace a BK-tree range query and explain how the triangle inequality prunes subtrees
- Design a shortlist-then-verify pipeline for crops, captions and composites, with an inlier threshold
- Explain how perceptual hashes are evaded and collided, and which defenses hold up
- Turn matching pairs into deduplicated clusters with union-find and avoid chaining

## Lesson 1: Why MD5 misses copies, and the average hash that does not

A photo site, a chat app or a moderation team keeps seeing the same picture again: re-uploaded, resized for a thumbnail, recompressed as JPEG, or slightly brightened. **Near-duplicate image search** means: given a new image, find stored images that are the same picture after such edits, even though their bytes differ.

The obvious tool is a cryptographic hash such as MD5 or SHA-1. A cryptographic hash turns any file into a short fixed-length fingerprint, called a digest, and is designed so that changing even one input bit scrambles about half of the output bits, which is what makes it good at detecting tampering. MD5 stands for Message Digest 5 and SHA-1 for Secure Hash Algorithm 1. As Neal Krawetz puts it in the post *Looks Like It*, comparing two such hashes tells you only two things: different hashes mean different data, and equal hashes mean the data is likely the same. Changing one pixel, or re-saving the file, gives an unrelated hash. A recompressed copy is therefore invisible to an exact-hash lookup.

A **perceptual hash** is built the other way around. It summarizes what the image *looks like* in a short bit string (for example 64 bits), so that visually similar images get bit strings that differ in only a few positions. We then compare hashes by **Hamming distance**: the number of bit positions where two equal-length bit strings differ.

$$
d_H(h, g) = \sum_{i=1}^{n} [\,h_i \ne g_i\,] = \mathrm{popcount}(h \oplus g)
$$
*XOR the two hashes, then count the 1 bits, an operation called popcount (population count). On a 64-bit hash this is two CPU instructions, one XOR and one popcount, which is why perceptual hashes are cheap to compare.*

**Animation: From photo to 64-bit average hash**
1. Shrinking to 8x8 throws away high frequencies (fast pixel-to-pixel brightness changes) and keeps only coarse structure. Because the aspect ratio is ignored, a stretched or rescaled copy shrinks to nearly the same 64 pixels.
2. The mean of the 64 gray values is the reference point. Each pixel becomes one bit: brighter than the mean or not. This is the average hash (aHash) as Krawetz describes it.
3. The 64 bits are packed into one integer, read left to right, top to bottom. Two images are compared by counting differing bits, never by checking equality.

Let us run aHash by hand on a toy image that is already 8x8 and grayscale, so the first two steps of the figure, shrinking and converting to gray, are done. It shows a bright blob in the upper middle over a medium band. Values are brightness from 0 (black) to 255 (white). The mean of all 64 values is 100.8.

**Animation: Average hash of an 8x8 toy image**
1. The toy image. The bright blob (up to 220) sits in rows 1 to 4; the background is darker. The mean of all 64 values is 100.8.
2. Outlined cells are brighter than the mean of 100.8. There are 27 of them. Note 105 in row 1: just above the mean, so a tiny change could flip it.
3. Each outlined cell becomes a 1 and every other cell a 0. Read row by row, the bits form the hex hash 001D3D3F1F1F0300 (row 0 is 00, row 1 is 1D, and so on). Each 4 bits make one hex digit: row 1 is 0001 1101, that is 1 and 13, written D.

**Predict:** Now brighten the whole image by adding 30 to every pixel (no value reaches 255, so nothing clips). How many of the 64 aHash bits change?

*Answer:* **None.** The mean also rises by exactly 30, from 100.8 to 130.8, so every comparison pixel > mean gives the same answer. The Hamming distance between the two hashes is 0, while an MD5 of the two files would share nothing.

**Animation: Same picture, 30 levels brighter**
1. Every pixel is 30 higher. The new mean is 130.8, also 30 higher.
2. The same 27 cells are above the new mean, so the hash is again 001D3D3F1F1F0300. Hamming distance to the original: 0 of 64.

> **key:** A perceptual hash is a summary you **compare**, not an identity you **look up**. Similar images give hashes at a small Hamming distance; the system decides a threshold for what counts as a match.

> **warn:** A perceptual hash finds copies of *the same picture*, not *pictures of the same thing*. Two different photos of the same dog get unrelated hashes. For semantic similarity you need learned embeddings: vectors that a trained neural network outputs for each image, placed so that images with similar content land close together (lesson 6 covers one built for copies).

**Quiz:** Two 8-bit hashes are 10110010 and 10100110. What is their Hamming distance?
A. 1
B. 2
C. 4
D. 6

*Answer:* B. 2. XOR gives 00010100, which has two 1 bits, so the distance is 2. Only positions 3 and 5 (counting from 0 on the left) differ.

**Quiz:** Why does aHash squash the image to 8x8 without keeping the aspect ratio?
A. So that the hash fits in a 64-bit integer, which is the only reason
B. Because grayscale conversion only works on square images
C. To keep high-frequency detail that distinguishes near copies
D. So that a resized or stretched copy reduces to nearly the same 64 pixels and therefore the same bits

*Answer:* D. So that a resized or stretched copy reduces to nearly the same 64 pixels and therefore the same bits. The shrink is what makes the hash scale-invariant: every size and aspect ratio of the same picture is crushed to the same 8x8 grid. It also discards high frequencies on purpose, the opposite of the last option.

## Lesson 2: Difference hash, gamma curves and a one-pixel shift

aHash compares every pixel with one global number, the mean. Krawetz notes that this makes it fragile under **gamma correction** or histogram changes: these remap brightness along a curve, not by adding a constant, so the mean moves relative to the pixels and some bits flip. Gamma correction scales each brightness to the range 0 to 1 and raises it to a fixed power, called gamma; a power below 1 lifts dark tones more than bright ones. A histogram change reshapes the image's histogram, the count of pixels at each brightness level, for example by stretching the values to fill the whole range from 0 to 255.

The **difference hash (dHash)**, suggested to Krawetz by David Oftedal and described in the post *Kind of Like That*, compares each pixel only with its right-hand neighbor. Shrink to 9 columns by 8 rows, convert to grayscale, and emit 1 when the right pixel is brighter than the left one. Nine pixels per row give 8 differences, so 8 rows give 64 bits. The ImageHash library implements exactly this as `pixels[:, 1:] > pixels[:, :-1]`, which compares the grid without its first column, cell by cell, with the grid without its last column, so every pixel meets its left neighbor.

Our toy image has only 8 columns, so it yields 7 differences per row and a **56-bit** dHash. That is a simplification for the figure; the real algorithm resizes to 9x8 to get 64 bits. The rule per bit is the same.

**Animation: dHash: signs of horizontal differences**
1. Each cell is right pixel minus left pixel in the toy image. Blue is positive (getting brighter to the right), red is negative. The blob shows up as a rising edge then a falling edge in rows 1 to 4.
2. dHash keeps only the sign: 1 where the difference is positive. The red cells (rows 1 to 4, columns d4 and d5) become 0, all others 1. That is 56 bits that encode where brightness rises and falls.

**Predict:** Apply a gamma curve to the toy image: new = 255 x (old / 255) to the power 0.6, rounded. It brightens dark pixels more than bright ones. How many bits change in aHash, and how many in dHash?

*Answer:* **aHash: 6 of 64 bits flip. dHash: 0 of 56.** The curve is strictly increasing, so if a right pixel was brighter than its left neighbor it still is (rounding could only create a tie between nearly equal pixels, which did not happen here); on a full-size photo the curve comes before the shrink, and averaging can then swap nearly equal neighbors, so dHash is very robust to tone curves rather than immune (92% of gamma copies in lesson 10's lab). But the curve is not a constant shift, so the mean (now 143.4) moves relative to the pixels and six pixels near the old mean cross it.

**Animation: aHash under a gamma curve and a 1-pixel shift**
1. The toy image after gamma 0.6. Dark pixels rose a lot (40 became 84), bright ones less (220 became 233). The new mean is 143.4.
2. aHash of the gamma image. Outlined: the 6 bits that differ from the original hash, such as r0 c7 (145 is now above the mean). Distance 6 of 64.
3. Now a different edit: shift the original right by one pixel, repeating the first column. In this 8x8 grid that is 1/8 of the width, a large move. The new mean is 94.1.
4. aHash of the shifted image. Outlined: the 7 bits that differ from the original: five on the edges of the blob, and two in rows 5 and 6 (95 now beats the lower mean of 94.1). Distance 7 of 64: still well under Krawetz's usual cutoff of 10 (below).

**Animation: dHash under the same 1-pixel shift**
1. Differences of the shifted image. Column d0 is now all 0 because the repeated first column compares a pixel with its own copy. The rest is the old pattern moved one column right, and the old last column fell off the edge.
2. dHash bits of the shifted image. Outlined: 16 of 56 bits differ from the original: all 8 in d0 (a tie gives 0) and 8 where the falling edge moved from d4 and d5 to d5 and d6.

The lesson of the shift is that these hashes are tied to *positions* in the 8x8 grid. A shift of a few pixels in a full-size photo is a tiny fraction of one 8x8 cell and is mostly averaged away by the shrink; a shift of a whole cell, as here, moves the pattern and flips many bits. dHash suffers more here because every rising and falling edge moved column.

How large a distance still means "the same picture"? Krawetz's rules of thumb for 64-bit hashes: 0 means very likely the same image, around 5 means minor differences, and above 10 is probably a different picture. In a test on about 150,000 images with a cutoff of 10, aHash matched every expected copy but also about 10 times as many false positives, dHash had very few false positives, and pHash (next lesson) had none in that test but ran slowest.

> **tip:** Krawetz also suggests a two-stage use: a fast hash such as dHash as a filter, then a more expensive hash only for the images that pass. Most production systems keep this shape: cheap candidate generation, then careful verification.

**Quiz:** Which edit leaves a dHash unchanged (ignoring rounding ties)?
A. Any strictly increasing brightness curve, such as gamma or contrast stretch
B. A horizontal mirror flip
C. Cropping 20 percent off the left side
D. A one-pixel shift in the 8x8 grid

*Answer:* A. Any strictly increasing brightness curve, such as gamma or contrast stretch. dHash bits depend only on which of two neighbors is brighter, and a strictly increasing curve preserves that order. A flip reverses every comparison, a crop changes which pixels land in each cell, and a whole-cell shift moves the pattern, as the figure showed with 16 flipped bits.

**Quiz:** A service uses aHash with threshold 10 on 64 bits. Users complain that photos with a strong Instagram-style tone curve are missed while resized copies are found. Which change addresses the cause most directly?
A. Lower the threshold to 5
B. Store MD5 alongside aHash
C. Switch to a hash based on relative comparisons, such as dHash or pHash
D. Increase the hash to 16x16 pixels and keep aHash

*Answer:* C. Switch to a hash based on relative comparisons, such as dHash or pHash. A non-linear tone curve moves pixels across the global mean, which is exactly aHash's weak point. dHash compares neighbors and pHash compares frequency coefficients, both of which tolerate such curves much better. Lowering the threshold makes misses worse, and MD5 cannot match edited copies at all.

## Lesson 3: pHash: hashing the low frequencies of a DCT

Small images keep only low frequencies, and that is why the shrink step works. pHash takes the idea further with the **discrete cosine transform (DCT)**, the transform JPEG uses. A 2D DCT rewrites an N x N image as a weighted sum of N x N cosine patterns. Coefficient (0,0), the **DC term**, measures overall brightness. DC stands for direct current, a name borrowed from electrical engineering, where it means the constant part of a signal; here it is the one pattern that does not vary at all. Coefficient (0,v) measures horizontal variation at frequency v, meaning the pattern goes through v half cycles from left to right (stripes like fence posts), (u,0) vertical variation, and larger u and v finer detail.

$$
X_{u,v} = 4\sum_{m=0}^{N-1}\sum_{n=0}^{N-1} x_{m,n}\cos\frac{\pi u(2m+1)}{2N}\cos\frac{\pi v(2n+1)}{2N}
$$
*Unnormalized 2D DCT-II (type II, the common DCT variant), the form scipy.fftpack.dct computes when applied along both axes (as ImageHash does). Multiplying every coefficient by the same constant does not change which ones are above the median, so the overall scale does not matter.*

In words: coefficient u, v multiplies every pixel by a cosine that varies down the rows at frequency u and one that varies across the columns at frequency v, adds everything up, and scales by 4, a factor of 2 from each one-dimensional pass. At u = v = 0 both cosines equal 1 everywhere, so the DC coefficient is simply 4 times the sum of all pixels. For our toy image the 64 values sum to 6451, so the DC term is 4 times 6451, which is 25804, and it grows whenever the whole image gets brighter.

Krawetz's description of pHash: shrink to 32x32 grayscale, take the 32x32 DCT, keep the top-left 8x8 block (the lowest frequencies), compute the mean of those 64 values excluding the DC term, and set each bit by whether the coefficient is above that mean. ImageHash's `phash` differs in a detail: it thresholds the 8x8 block at its **median**, DC included. These variants produce different bits, so hashes from two libraries are not comparable.

To keep the figure small we scale everything down by 4: our 8x8 toy image, its 8x8 DCT, and the top-left **4x4** block, giving a 16-bit hash. This is exactly what ImageHash computes with `phash(image, hash_size=4, highfreq_factor=2)`; we checked the result against the library.

**Animation: pHash on the toy: DCT, low block, median, bits**
1. The 8x8 DCT of the toy image. The DC term (25804) dwarfs everything: it is 4 x 64 x the mean of 100.8. Most energy sits in the top-left corner, as is typical for natural images.
2. pHash keeps only the 4x4 low-frequency block (outlined). The rest describes fine detail, which recompression and resizing disturb most.
3. The median of the 16 kept values is 41.5. Outlined: the 8 coefficients above it, including the DC term, which is above the median in essentially every image and so carries no information.
4. Bits: 1 where the coefficient beats the median. Read row by row: 1000 1000 0111 0111, or hex 8877.
5. The +30 brighter image. Only the DC term changed (25804 to 33484); every other coefficient is identical, because adding a constant adds only a flat pattern. Same median, same bits, distance 0.
6. The 1-pixel shift. The block changes (median now -422.3) and the hash becomes 9966. Outlined: the 4 of 16 bits that differ from 8877.

**Predict:** Before looking: a horizontal mirror flip keeps the same pixels, only reversed left to right. Will the flipped image's pHash be close to the original's?

*Answer:* **No.** Flipping negates every odd horizontal frequency (columns v1 and v3) of the DCT, so those coefficients change sign and many cross the median. The reason: a cosine with an odd number of half cycles is mirror-antisymmetric, its right half is the negative of its mirrored left half, so mirroring the image multiplies those coefficients by minus 1. In the toy, 8 of 16 pHash bits flip, which is what two unrelated images would give on average. aHash (26 of 64) and dHash (40 of 56) do no better. Global hashes see a mirror image as a different picture unless you also hash the flipped version.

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
*The three hashes on an already shrunk grayscale array, following ImageHash's average_hash, dhash and phash. The library also does the resize with PIL (the Python Imaging Library, maintained today as Pillow) before this step.*

> **key:** aHash compares pixels with the mean, dHash compares neighbors, pHash compares low-frequency DCT coefficients with their median. All three are **global**: they describe the whole frame at fixed positions, which is why resizing and tone changes are cheap to survive and crops, flips and rotations are not.

**Quiz:** Why does Krawetz's pHash leave the DC term out of the mean it thresholds against?
A. Because the DC term is usually far larger than the other coefficients and would distort the average, and it only encodes overall brightness
B. Because the DC term is always negative
C. Because the DCT does not define a DC term
D. To make the hash 63 bits instead of 64

*Answer:* A. Because the DC term is usually far larger than the other coefficients and would distort the average, and it only encodes overall brightness. The DC term is the flat component, the overall brightness. In the toy it is 25804 while the next largest magnitude is 3491; including it in a mean would drag the threshold upward. Krawetz quotes pHash author David Starkweather: leaving it out excludes flat color information from the hash.

**Quiz:** Your service computes pHash with library X; a partner sends pHashes computed with library Y for the same images. Distances between matching pairs are around 30 of 64. What is the most likely explanation?
A. The partner's images were heavily edited
B. Hamming distance is undefined across libraries
C. pHash is random by design
D. Libraries differ in details such as resize filter, mean versus median and whether DC is included, so their bits are not comparable

*Answer:* D. Libraries differ in details such as resize filter, mean versus median and whether DC is included, so their bits are not comparable. pHash is a family of variants. Krawetz uses a mean without DC, ImageHash a median with DC, and resampling filters differ too. Meta's PDQ documentation (PDQ is Meta's open-source 256-bit perceptual hash, the subject of lesson 6) makes the same point: even one algorithm in different languages can give different hashes, so it defines conformance against the reference implementation.

## Lesson 4: Measuring a near-duplicate system: labeled pairs, thresholds, micro-AP

Every threshold so far was quoted from someone else: Krawetz's 5 and 10, and later PDQ's 31 and SSCD's cosine of 0.75. To pick your own you need **labeled pairs**: image pairs where a person (or the way the data was built) tells you whether one is a copy of the other. Count the outcomes at a threshold t. A **true positive** is a copy pair with distance at most t, a **false positive** a non-copy pair at most t, and a **false negative** a copy pair above t.

$$
\text{precision} = \frac{TP}{TP + FP}, \qquad \text{recall} = \frac{TP}{TP + FN}
$$
*Precision: of the pairs we call copies, the share that are. Recall: of the real copies, the share we find. Raising t can only add matches, so recall never falls while precision usually does.*

Twelve pairs, made for this lesson from synthetic images (shapes, smooth textures, rendered text and color gradients). Six are copies: JPEG at quality 30, a half-size resize, gamma 0.6, a 10% crop scaled back up, a white caption bar over the top 30%, and a 15% black border. Six are not: three **hard negatives**, the same scene with one small content change (here a shape moved and recolored, a new noise pattern, and a text line replaced so that one word differs), plus three unrelated images. We hash each with 64-bit aHash, dHash and pHash written from scratch, following ImageHash.

**Animation: Hamming distances on 12 labeled pairs (64-bit hashes)**
1. Left six: copies. Right six: hn-sh, hn-tx and hn-wd are hard negatives (moved and recolored shape, new texture noise, one changed word), then three unrelated pairs. Small distance should mean copy.
2. pHash at t = 4. Green: copies found (4 of 6). No non-copy is within 4, so precision is 4/4 = 1.0 and recall 4/6 = 0.67. The caption and the border are missed.
3. pHash at t = 10, Krawetz's cutoff. Still 4 copies, but the changed-word pair (distance 8) now counts as a copy: red. Precision 0.8, recall 0.67.
4. pHash at t = 20 finds all 6 copies but also two hard negatives, the changed word at 8 and the moved shape at 20: precision 6/8 = 0.75, recall 1.0. Every threshold is a trade.
5. dHash at t = 8: 5 of 6 copies (it tolerates the caption at 7) with one false positive, the changed word at 2. aHash also puts that pair at 1.

**Predict:** Why are the changed-word pair's distances (aHash 1, dHash 2, pHash 8) smaller than those of most real copies?

*Answer:* **The hashes cannot read.** They see an 8x8 or 32x32 thumbnail, where one changed word is a few gray smudges in the same place, while the background gradient and the text block's position, which dominate the thumbnail, are unchanged. Meta's PDQ design document warns about the same thing: small text legible at full size is illegible in the downsample, so be careful about matching on tiny amounts of text.

**Animation: Precision and recall against the threshold, 12 pairs**
1. pHash precision. It stays at 100% up to t = 7, then drops as hard negatives at 8 and 20 cross the line. At t = 32 everything matches and precision is the base rate, 6/12.
2. pHash recall rises in steps: 2 copies at distance 0, two more at 4, the caption at 16, the border at 20. Reading both scenes together gives the precision-recall curve.
3. dHash precision for comparison: one copy at 0 gives 100% at t = 0, but the changed-word pair at 2 costs precision early. Different hashes order the same pairs differently.

Pick the operating point from the cost of each error. For moderation, where a false match blocks an innocent upload, favor precision: here pHash at t = 6 (precision 1.0, recall 0.67), and let a second method catch the rest. For deduplicating a personal photo library, where a false merge is shown to the user and easily undone, favor recall: t = 20 (recall 1.0, precision 0.75). Twelve pairs are far too few to set a real threshold; lesson 10 repeats this on 4,800 images, and you should on your own traffic.

Scale changes precision without touching recall. The DISC21 paper gives the arithmetic: a system with precision 0.8 and recall 0.6 on 1 million references keeps its recall on 10 million, because no new copies were added, but its false positives grow about tenfold, so precision drops to about 0.29. Christoph Zauner's pHash thesis states the same effect for a database of m stored hashes, where FAR, the false accept rate, is the chance that one unrelated stored hash falls within the threshold. Lesson 5 computes that chance for random 64-bit hashes.

$$
\mathrm{FAR}(m) = 1 - (1 - \mathrm{FAR})^m \approx m \cdot \mathrm{FAR}
$$
*The chance that at least one of m unrelated stored hashes is falsely accepted; the linear form holds only while m times FAR is small. Zauner's example: a per-pair FAR of 1% with m = 1,000 stored hashes gives a FAR(m) of over 99% (the formula gives 99.996%).*

Benchmarks build this in with **distractors**: queries that have no copy in the reference set, so any match they return is wrong. DISC21, the Image Similarity Challenge dataset from Meta, has 1 million reference images and, in its development phase, 50,000 queries: 10,000 edited copies of references and 40,000 distractors. Its metric is **micro average precision** (micro-AP): pool the (query, reference, confidence) pairs returned for all queries, sort them by confidence into one list, and walk down it.

$$
\mu AP = \sum_{i=1}^{N} p(i)\, \Delta r(i)
$$
*p(i) is the precision of the top i pairs of the pooled list, Delta r(i) the recall gained at position i, N the number of returned pairs. It is the area under one precision-recall curve over all queries together.*

Worked on our 12 pairs with pHash (smaller distance means higher confidence; tied pairs are taken as one group): distance 0 adds 2 copies at precision 1.0, distance 4 two more at 1.0, then 16 adds one at 5/6 and 20 the last at 6/8. Each copy is 1/6 of recall, so micro-AP = 1.0(2/6) + 1.0(2/6) + 0.833(1/6) + 0.75(1/6) = 0.931. The same walk gives 0.775 for dHash and 0.676 for aHash. Because one list mixes all queries, a score of 0.8 must mean the same thing for every query; mean average precision (mAP), which averages one AP per query, only checks ranking within each query. Recall@K, the retrieval metric, is taught in the *CLIP and image embeddings* course.

> **key:** A threshold is a product decision measured on labeled pairs, with distractors at the scale you will deploy. Precision at 1 million references says little about precision at 100 million.

**Quiz:** At 1 million references your hash gives 1,000 true matches and 110 false ones (precision 0.90, recall 0.5). The reference set grows to 10 million with no new copies of the query images. About what precision do you expect at the same threshold?
A. About 0.90, since the threshold did not change
B. About 0.48, since false positives grow about tenfold to 1,100
C. About 0.09, since precision falls by the same factor as the database grows
D. About 0.99, since more references give more chances to find the right one

*Answer:* B. About 0.48, since false positives grow about tenfold to 1,100. Recall stays at 0.5 because the extra references hold no copies, but each query now meets ten times as many unrelated images, so false positives grow to about 1,100. Precision is 1,000 / (1,000 + 1,100), about 0.48. This is the DISC21 paper's argument for operating copy detection at high precision.

**Quiz:** Two copy detectors have the same per-query rankings, but detector B's scores drift: confident matches score 0.9 for some queries and 0.6 for others. Which metric exposes the problem?
A. Recall@1
B. Mean average precision (one AP per query, averaged)
C. Micro-AP over the pooled list of all queries' pairs
D. None: identical rankings give identical scores everywhere

*Answer:* C. Micro-AP over the pooled list of all queries' pairs. Micro-AP sorts every query's pairs into one list, so B's weak true matches at 0.6 fall below other queries' false matches at 0.7 and precision suffers. Per-query metrics only look at ordering within a query and cannot see it. A production system also needs one global threshold, which is why DISC21 uses micro-AP.

## Lesson 5: Searching millions of hashes: BK-trees and multi-index hashing

A query is now: find every stored hash within Hamming distance r of the query hash. The baseline is a **linear scan**: XOR and popcount against every stored hash. Meta's PDQ documentation advises not to underestimate it for small collections, since it is easy to code and hard to get wrong. At hundreds of millions of hashes per query, it becomes the bottleneck.

Why not a hash table keyed by the hash itself? Exact lookup only finds distance 0. To find distance up to r you would have to probe every bit string within r of the query, and that number explodes. For a q-bit hash, a string at distance exactly k is fixed by choosing which k of the q bits to flip, so there are q choose k of them, and the count within r is the sum of q choose k for k from 0 to r:

$$
L(q, r) = \sum_{k=0}^{r} \binom{q}{k}, \qquad L(64, 10) = 184{,}144{,}458{,}889
$$
*Number of 64-bit strings within Hamming distance 10 of a given one: about 1.8 x 10^11 probes per query, far more than the number of stored images.*

How big should r be? If hashes were uniformly random bits, the chance that an unrelated 64-bit hash lands within distance 10 is the number of strings within 10 divided by all $2^{64}$ possible strings: $L(64,10)/2^{64} \approx 1.0 \times 10^{-8}$. Against 1 billion stored hashes that is about 10 false candidates per query, and real perceptual hashes are clumpier than random bits, so the true number is higher. This is one reason Meta's PDQ uses 256 bits: with uniform 256-bit hashes, the chance of landing within 31 is about $10^{-37}$.

**BK-trees** (named after Burkhard and Keller, 1973) index any metric distance. A metric is a distance that is zero only between identical items, is symmetric, and obeys the triangle inequality: going from x to z directly is never longer than going through y, d(x, z) <= d(x, y) + d(y, z). Hamming distance is a metric. Each node stores one hash; a child hangs under the edge labeled with its distance to the parent. To search radius n from query x: compute d = distance(x, node), report the node if d <= n, and descend only into children whose edge label e satisfies d - n <= e <= d + n. The triangle inequality guarantees any skipped subtree is entirely farther than n. Every hash under edge e is exactly e away from the node, and the node is d away from the query, so each of them is at least |d - e| from the query; when |d - e| is more than n, nothing below that edge can match, which is the same as the window above. This is the rule in the pybktree library's `find`.

**Animation: BK-tree over 8-bit hashes, query 10110110 with radius 1**
1. Eight 8-bit hashes, inserted one at a time from the root down. Each edge label is the child's Hamming distance to its parent; for example 01001101 differs from the root in all 8 bits.
2. Query 10110110, radius 1. Distance to the root is 1, so the root matches. Children are allowed only if their edge is between 1 - 1 = 0 and 1 + 1 = 2: edges 1 and 2 qualify, edge 8 is pruned without computing anything.
3. Left branch: 10110011 is at distance 2 (no match). Its allowed edges are 1 to 3, so we descend to 00110010 (distance 2) and then 10010010 (distance 2). No matches, but nothing could be pruned.
4. Middle branch: 10100110 is at distance 1, a match. Its only child hangs on edge 4, outside 0 to 2, so that whole subtree is skipped. Result: 2 matches after 5 distance computations instead of 8.

BK-trees help for small radii, but as the pybktree documentation notes, lookups approach O(N) as the threshold grows, because the allowed edge window covers most children. For large collections of fixed-length binary codes, **multi-index hashing (MIH)** by Norouzi, Punjani and Fleet (at CVPR, the Conference on Computer Vision and Pattern Recognition, in 2012, extended in a 2014 journal version) is the standard exact method.

MIH splits each q-bit code into m disjoint substrings and builds one ordinary hash table per substring. The key is the **pigeonhole principle**: when items are spread over m boxes, at least one box holds no more than the average share. So if two codes differ in at most r bits overall, they cannot differ in more than $\lfloor r/m \rfloor$ bits in *every* substring, since then the total would be at least $m(\lfloor r/m \rfloor + 1) > r$.

$$
\|h - g\|_H \le r \;\Longrightarrow\; \exists\, j:\ \|h^{(j)} - g^{(j)}\|_H \le \left\lfloor \frac{r}{m} \right\rfloor
$$
*So it is enough to probe each substring table within the small radius floor(r/m), take the union of what comes back as candidates, and check their full distance. Nothing within r can be missed.*

**Animation: Multi-index lookup: 64-bit aHash, 4 substrings, r = 10**
1. Query: aHash of the shifted toy. Stored: aHashes of the original, the gamma copy, the mirror flip and an unrelated random hash. Each is split into four 16-bit substrings (4 hex digits); the last cell is the full distance, not yet known.
2. With r = 10 and m = 4, each substring table is probed within floor(10/4) = 2 bits: 1 + 16 + 120 = 137 keys per table, 548 in total. Green: substrings within 2 bits of the query's. The original and the gamma copy each hit three tables; the other two hit none.
3. Only the two candidates need a full check: distance 7 and 7, both within 10, so both match. The other rows show their substring and full distances for illustration (31 and 33): far beyond 10, and MIH never computed them.

Norouzi et al. sharpen the bound: writing r = m r' + a with r' = floor(r/m), it suffices to search a + 1 of the tables at radius r' and the rest at radius r' - 1. Meta's PDQ reference implementation uses MIH with 16 substrings of 16 bits. Its design document works through a threshold of 32, where each slot is probed within floor(32/16) = 2 bits; with the README's suggested starting threshold of 31 (next lesson), floor(31/16) = 1 bit per slot would suffice. The PDQ documentation stresses that MIH is exact, not approximate: it returns the same matches as a linear scan, only faster.

> **warn:** MIH is fast only when substring buckets stay small. Norouzi et al. analyze uniformly distributed codes and find a substring length of about log2 of the database size works well. Highly skewed hashes (many near-blank images with the same hash) create giant buckets. PDQ's quality score, a 0 to 100 measure of how much detail an image has (next lesson), flags such featureless images so they can be filtered out.

How much work does MIH save? Take 10 million 64-bit codes split into m = 4 substrings of 16 bits. If codes were uniformly random, each 16-bit key would hold on average $10^7 / 2^{16} \approx 153$ codes. For radius r, each table is probed at every key within floor(r/4) bits of the query's substring, and every code in a probed bucket becomes a candidate that needs a full distance check. The worked count below assumes uniform codes and counts a code once per table that returns it, so it is an upper bound on distinct candidates.

**Animation: MIH on 10 million uniform 64-bit codes, m = 4**
1. Candidates as a percent of a linear scan's 10 million checks. r = 7 probes 4 x 17 = 68 keys, about 10,400 candidates (0.1%); r = 10 probes 548 keys, about 83,600 (0.8%).
2. Each step of floor(r/4) multiplies the keys per table: 17, 137, 697, 2,517, then 6,885 at r = 23, which touches about 4.2 million candidates, 42% of the scan. From r = 28 the bound passes 100%: MIH stops paying.

So MIH wins for small radii relative to the substring length and loses as r/m grows. This is why Norouzi et al. tie the substring length to the database size: with $s \approx \log_2 n$ (about 23 bits for 10 million codes) the average bucket holds about one code, and they find empirically that cost is minimal near that choice. Real perceptual hashes are not uniform, so buckets for common patterns are larger than 153; lesson 10 measures probes and candidates on real hashes.

**Quiz:** With 64-bit hashes, m = 4 substrings and threshold r = 7, what is the per-substring search radius that guarantees no match within 7 is missed?
A. 0
B. 2
C. 1
D. 7

*Answer:* C. 1. floor(7/4) = 1. If all four substrings differed by 2 or more, the total would be at least 8 > 7, so some substring differs by at most 1. Using 0 could miss pairs such as 2+2+2+1; using 7 is correct but wastes thousands of probes per table.

**Quiz:** In a BK-tree search with radius 2, the current node is at distance 6 from the query. Which children are visited?
A. Children on edges 4 to 8
B. Only children on edges 0 to 2
C. All children, because the node did not match
D. None, because the node did not match

*Answer:* A. Children on edges 4 to 8. A child on edge e is at distance e from this node, so by the triangle inequality its distance to the query is at least |6 - e|. That is at most 2 only when e is between 4 and 8. Not matching the node itself does not stop the descent.

## Lesson 6: PDQ, learned copy detectors and building a real pipeline

Meta open-sourced **PDQ** in its ThreatExchange repository; ThreatExchange is Meta's platform for companies to share signals about harmful content, such as hashes of known abusive images. The documentation spells out each letter: P for perceptual, D for its use of a DCT, Q for a quality metric. Its design document says PDQ takes its principal inspiration from pHash, then changes several steps for robustness and web scale.

Two terms in the pipeline below need a word first. **Luminance** is 0.299 R + 0.587 G + 0.114 B, a weighted sum of red, green and blue that matches how bright human eyes judge each color, unlike a plain average. A **tent filter** is a weighted average whose weights fall off linearly from the center, like a triangle: a box filter (a sliding-window average) applied twice gives exactly this shape, and Jarosz (2001) showed how to compute it fast as one-dimensional passes along rows, then columns.

**Animation: The PDQ pipeline**
1. PDQ converts to luminance rather than a plain RGB average, and downsamples to 64x64 with a tent filter (a box filter run twice, after Jarosz) so every pixel of each block counts. That makes it more stable under small crops and shifts than picking a few pixels.
2. A 64x64 DCT, keeping a 16x16 block of low-to-mid frequencies that skips the DC row and column. Each bit is 1 if its coefficient beats the median, and the median splits the 256 values into 128 above and 128 below, so non-degenerate hashes have exactly 128 ones.
3. Side outputs: a quality score from summed gradients, the absolute brightness differences between neighboring pixels across and down (solid-color images score 0), and, from the same 16x16 DCT, the hashes of all 8 rotations and flips at little extra cost.

The PDQ documentation gives starting points rather than laws: treat distance **31 or less** (of 256) as a match, and discard hashes with quality **49 or less**. Random pairs of PDQ hashes average a distance of 128, since each bit of two unrelated hashes disagrees about half the time and half of 256 is 128, roughly in the range 90 to 160, so 31 sits far below unrelated pairs. Rotations are covered by hashing the dihedral variants, the 8 symmetries of a square (4 rotations, each with or without a mirror flip), though the README warns these are not exactly rotation-invariant.

How is the quality score computed? The reference code (`pdqImageDomainQualityMetric`) takes the 64x64 downsample, and for every pair of vertically or horizontally adjacent pixels computes the difference times 100, divided by 255, truncated to an integer. It sums the absolute values, divides the sum by 90 (a heuristic constant, per the code's comment) and caps the result at 100. The truncation is deliberate: the design document says the gradients are quantized to mask contributions of just a few pixels and keep the larger ones.

Three 64x64 examples, computed with that rule: a flat gray image scores 0. A single hard edge from black to white down the middle contributes 100 per row, 6,400 in all, so quality 71. A smooth ramp from black to white across all 64 columns rises about 4 levels per step, which truncates to 1, giving 63 x 64 = 4,032 and quality 44: under the discard line of 49, although the image is not blank. Low quality means few sharp local changes, and such images are exactly the ones whose hashes collide (lesson 10 measures this).

For video, the same repository has **TMK+PDQF**: PDQF is a floating-point variant of PDQ computed per frame, and TMK (Temporal Match Kernel, built with Facebook AI Research) pools those frame features over time into one fixed-size hash of about 256 KB per video. The design document says it matches videos that differ in frame rate, format, resolution and small header or trailer edits, and does not detect crops, added borders or heavier overlays.

> **warn:** Global hashes, PDQ included, do poorly when one image is a **crop** of another; the PDQ document lists deep crops as out of scope. ImageHash's documentation shows how fast aHash degrades with rotation on its test image: 2 bits at 1 degree, 11 at 6 degrees, 21 at 26 degrees. Large borders, overlaid text and memes also defeat them.

For those edits, systems switch to **learned descriptors**: a neural network maps each image to a vector so that copies land close together. SSCD (Pizzi et al., Meta AI, CVPR 2022; the name comes from the paper's title, A Self-Supervised Descriptor for Image Copy Detection) uses a ResNet-50 image network, a 50-layer residual network whose layers add their input back to their output so that very deep networks still train. On top it uses GeM pooling: the network's last layer outputs a feature map, a grid of feature vectors, one per image region, and generalized mean pooling averages each feature raised to a power p and takes the p-th root, which is plain average pooling at p = 1 and approaches max pooling as p grows. It ends with a linear projection to a 512-dimensional, L2-normalized (unit-length) vector.

Training is self-supervised (no labels) in the style of SimCLR (A Simple Framework for Contrastive Learning of Visual Representations, Chen et al., 2020): two augmented views of the same image, that is two randomly edited copies, must land close together while views of other images are pushed apart, with augmentations that include crops, rotation, overlaid text, emoji, JPEG compression and mixing two images (mixup blends two images by a weighted average of their pixels; CutMix pastes a rectangle cut from one image into another). An entropy regularizer adds minus the log of each descriptor's distance to its nearest neighbor from a different source image (the Kozachenko-Leonenko estimate of entropy, where high entropy means spread out), so close neighbors are pushed apart. This spreads descriptors evenly so a single distance threshold means the same thing across the space.

Because SSCD vectors are unit length, cosine similarity and Euclidean distance are tied by $\|a-b\|^2 = 2 - 2\cos(a,b)$. To see why, expand the square: the squared distance is the squared length of a, plus the squared length of b, minus 2 times their dot product; both lengths are 1, and for unit vectors the dot product is the cosine. The SSCD README states that for the `sscd_disc_mixup` model, DISC2021 pairs with cosine similarity above 0.75 are copies with 90 percent precision, which matches a Euclidean distance below about 0.7: 2 - 2 x 0.75 = 0.5, and the square root of 0.5 is 0.707. DISC2021 is the DISC21 benchmark of lesson 4, so 9 of every 10 pairs above 0.75 are true copies.

To search millions of such vectors, systems use an **approximate nearest neighbor** (ANN) index, which finds the closest vectors fast by searching only the most promising part of the data, accepting an occasional miss. The *Vector search and ANN* course teaches how HNSW, IVF and product quantization do this; here it is a black box that returns the top candidates for a cosine threshold.

Which learned embedding? SSCD is trained for copies: its augmentations are the edits of copy detection, and its entropy term spreads unrelated images apart. General self-supervised embeddings such as DINOv2, or image-text embeddings such as SigLIP 2, are trained to place images with the *same content* close, which is a different goal; the *CLIP and image embeddings* course covers them and how to choose one. In the SSCD paper's DISC2021 table, a DINO ViT-B/16 baseline scores 32.2 micro-AP against 61.5 for SSCD, and lesson 10 shows the same gap in a small form: SigLIP 2 puts similar but distinct images almost on top of their originals.

**Animation: Cosine threshold to Euclidean threshold for unit vectors**
1. At the README's suggested cosine of 0.75, the equivalent Euclidean distance is sqrt(0.5) = 0.707. Any approximate nearest neighbor index that uses L2 distance (such as FAISS, Facebook AI Similarity Search) can apply the same cut.
2. Raising the threshold to 0.9 tightens the Euclidean radius to 0.447: fewer false matches, more missed copies. The right value depends on your data, so measure precision and recall on labeled pairs, as in lesson 4.

**Animation: A two-stage near-duplicate pipeline**
1. Cheap path: a perceptual hash and an exact Hamming index catch re-uploads, resizes, recompressions and tone edits with a few bit operations per comparison.
2. Robust path: a learned copy descriptor in an approximate nearest neighbor index catches crops, overlays and composites that the hash misses, at the cost of running a neural network on every image.
3. The SSCD paper describes copy detection as retrieval of a shortlist followed by verification, often by matching local descriptors (vectors for small image patches). Both paths only propose candidates; the final decision is a separate, careful step.

> **key:** Choose by the edits you must survive. Resizes, recompression and tone changes: a perceptual hash with Hamming search is cheap and exact. Crops, overlays, rotations and composites: a learned copy descriptor with nearest neighbor search. Either way, tune the threshold on labeled pairs from your own traffic.

**Quiz:** A PDQ lookup returns a stored hash at distance 26 from the query, but the query's quality score is 20. What should the system do by default?
A. Report a confident match, since 26 is under 31
B. Recompute the hash at 128 bits
C. Treat the query hash as unreliable and not trust the match, since quality 49 or less is recommended for discarding
D. Rotate the image 90 degrees and try again

*Answer:* C. Treat the query hash as unreliable and not trust the match, since quality 49 or less is recommended for discarding. Low quality means the image is nearly featureless (for example close to a solid color), and such hashes collide with many unrelated images. The PDQ README recommends discarding hashes with quality 49 or less, regardless of how close the distance looks.

**Quiz:** A platform must catch reposts of a known image that users have cropped to a square and covered with a caption. Which approach fits best?
A. aHash with a looser threshold of 20
B. A learned copy descriptor such as SSCD with nearest neighbor search and verification
C. PDQ with all 8 dihedral hashes
D. SHA-256 of the decoded pixels

*Answer:* B. A learned copy descriptor such as SSCD with nearest neighbor search and verification. Crops and overlays change what lands in each cell of a global hash, and PDQ's own documentation puts deep crops out of scope. Dihedral hashes only cover rotations and flips. SSCD is trained with crops and text overlays as augmentations, so copies under those edits stay close in its embedding space.

**Quiz:** Why does PDQ use 256 bits where pHash uses 64?
A. 256-bit integers are faster to XOR
B. More bits keep unrelated images far apart even in web-scale collections, where a 64-bit hash with a useful threshold yields many chance matches
C. The DCT requires 256 outputs
D. To store the image's color histogram

*Answer:* B. More bits keep unrelated images far apart even in web-scale collections, where a 64-bit hash with a useful threshold yields many chance matches. With 64 bits and threshold 10, uniform random hashes already give about 10 chance candidates per query in a billion images. With 256 bits and threshold 31, the random-collision rate is astronomically small; the PDQ authors call 256 bits appropriate for web scale.

## Lesson 7: Partial copies: crops, captions, composites and verification

Lesson 6 warned that global descriptors fail on crops and overlays. On the synthetic images of this course's lab (lesson 10; one run, so the numbers describe that set, not photos) the size of the failure is easy to see; the deep crops and composites are an extra query set built from the lab's 300 originals. A white caption bar over the top 30% of the image leaves pHash at a median distance of 22 (only 9% of 300 copies within 10) and our PDQ-style 256-bit hash (our own approximation of PDQ, not bit-compatible with Meta's reference; lesson 10) at 102 (none within 31). A random crop keeping 55 to 70% of each side, the kind of copy a screenshot makes, gives pHash a median of 30 and no matches at all. So does a composite, the source shrunk to about half size and pasted onto another image.

Real systems split the job in two, as the SSCD paper describes: a **retrieval stage** that returns a short candidate list with a global descriptor, then a **verification stage** that checks each candidate carefully, often by matching local descriptors. Retrieval may be loose because verification is strict, and verification may be slow because it runs only on a handful of candidates. As a stand-in for SSCD, which the lab did not run, we shortlist with SigLIP 2 image embeddings: the source is in the top 5 of 300 references for 93% of captioned copies, 95% of deep crops and 57% of composites.

**Animation: Shortlist, then verify each candidate**
1. Stage 1 is the search from lessons 5 and 6: one vector or hash per image and a fast index. It only has to put the source somewhere in the top K, not at rank 1.
2. Stage 2 runs per candidate: detect keypoints, describe the patch around each, and keep the matches that pass Lowe's ratio test (the best match must be clearly closer than the second best). All of this is taught in the Local feature matching course.
3. RANSAC (random sample consensus) repeatedly fits a homography, a single perspective warp from query to candidate, to 4 random matches, and keeps the warp that the most matches agree with (the inliers). A crop or pasted region is one warp; chance matches do not agree.
4. The decision rule is one number: declare a copy when the inlier count reaches T. Cost is K times (matching plus RANSAC) per query, which is why K stays small.

The rule needs a threshold too, so we measured it. For each query we ran OpenCV's ORB features (up to 1,000 per image; ORB finds corner-like keypoints and describes each with 256 bits compared by Hamming distance), a 0.75 ratio test (keep a match only if its best descriptor distance is under 0.75 times the second best) and RANSAC with a 5-pixel tolerance against each of the 5 shortlisted references. Smooth images are a problem: ORB found a median of 0 keypoints on our gradient and texture images, 27 on the shape images and 524 on the text images, so the figure below uses only shape and text sources. A false candidate is any shortlisted reference that is not the source (for composites, the background image is also a real source and is left out).

**Animation: Inlier rule: accepted candidates, shape and text sources**
1. Caption bar over 30%: at T = 20 the source passes for 67% of shortlisted cases and wrong candidates for 2.0%. Raising T trades the first number for the second.
2. Deep crop: a 55 to 70% window has fewer shared keypoints, so only 36% of sources pass at T = 20 although the shortlist held 97% of them; wrong candidates almost never pass (0.3%).
3. Composite: the source is half-size inside another image, 42% pass at T = 20, 0.2% of wrong candidates. For shape and text sources SigLIP 2 had shortlisted the source 85% of the time, so here the check, not the shortlist, limits recall.

One worked case, the first captioned image in the lab (a shape scene with quality 100). pHash distance to its source is 16 and our PDQ-style distance 58, both over their thresholds. SigLIP 2 ranks the source first, but with cosine 0.839 against 0.829, 0.825, 0.824 and 0.823 for the next four: a 0.01 margin, while another caption copy's source scored only 0.810, so no single global threshold works. Verification settles it: 66 RANSAC inliers with the source and 0 with each of the other four. On another image the source came second (0.810 against 0.811) and verification still gave 16 inliers against 0.

> **warn:** Verification proves that two images share regions, not that one is a copy of the other. Our text hard negatives, the same image with one or two of its three lines of text replaced, kept a median of 155 inliers against their originals and 89% passed T = 20. If a changed caption must count as a different image, add a rule about *how much* of the query must be covered by inliers, or send such cases to review.

A cheaper alternative to verification is **multi-region hashing**: also hash crops of every reference, so a cropped query can match one of them. It helps only where the crop windows line up. With 6 regions per reference (the full image, four 65% corners and the center), deep-crop recall at pHash 10 rose from 0% to 8%. With 75 crops plus the full image (three window sizes on a 5x5 grid, 76 entries per reference) it reached 54%, but the index grew from 300 to 22,800 entries and hard-negative queries matching some other reference rose from 5% to 17%.

**Animation: Multi-region hashing for deep crops (pHash, t = 10)**
1. Recall on 300 deep crops. More regions per reference means a better chance that one window lines up with the crop.
2. Cost of that recall: the share of hard-negative queries that now match some other reference's region, from 5% to 17%. Every extra entry is another chance for a false match, as in lesson 4.

**Predict:** SigLIP 2 put the source in its top 5 for 93% of captioned copies but only 57% of composites. Predict why composites are harder for a global embedding.

*Answer:* **The composite is mostly another image.** A global embedding summarizes the whole frame, and in a composite the source covers roughly a quarter of it, so the vector sits closer to the background picture, which is itself a real source. Region-level search (embedding crops of the query or references) or local-feature retrieval is needed to find small pasted regions.

**Quiz:** A moderation team must catch screenshots that keep about 60% of a known image's width and height. Which plan fits best?
A. Lower the pHash threshold to 4 so matches are stricter
B. Shortlist with a learned copy descriptor, then verify the top candidates with local features and an inlier threshold
C. Hash 8 dihedral variants of each reference
D. Store MD5 hashes of every reference crop

*Answer:* B. Shortlist with a learned copy descriptor, then verify the top candidates with local features and an inlier threshold. A 60% crop changes every cell of a global hash, so no threshold or dihedral variant helps, and MD5 needs exact bytes. A descriptor trained on crops can still rank the source among the top candidates, and verification then confirms the shared region at a strict inlier threshold.

**Quiz:** You add 75 crops of every reference to a pHash index. What happens, according to the lab?
A. Recall on deep crops rises, and false matches also rise because each query meets far more entries
B. Recall and precision both rise, at no cost
C. Nothing changes, because pHash is crop-invariant
D. Only the index size changes

*Answer:* A. Recall on deep crops rises, and false matches also rise because each query meets far more entries. Deep-crop recall rose from 0% to 54%, but the index became 76 times larger and hard-negative queries matching another reference rose from 5% to 17%. More entries mean more chances for an unrelated hash to land within the threshold.

## Lesson 8: Adversaries: evading and colliding perceptual hashes

So far every edit was accidental. In moderation, the main use of PDQ and ThreatExchange, some uploaders are adversaries. Two threat models matter. **Evasion**: keep a listed image recognizable but push its hash beyond the threshold, so it is not matched. **Collision**: push an unrelated, innocent-looking image *within* the threshold of a listed hash, to get it falsely flagged or to flood human review. Meta's design document is direct: syntactic hashes like PDQ are for lightly, non-adversarially modified images, and active adversaries can modify images to evade them.

Linear, low-frequency hashes are easy to steer. pHash is a DCT, which is linear, followed by a comparison with the median. Add a faint copy of one DCT cosine pattern to the image and, because the patterns are orthogonal (each one's sum of products with any other is zero), exactly one coefficient changes. On the 8x8 toy from lesson 3, adding a times the pattern for (u, v) with u and v both at least 1 changes $X_{u,v}$ by 64a and nothing else; when one index is 0 the change is 128a.

$$
\Delta X_{u,v} = 4a\sum_{m=0}^{7}\cos^2\frac{\pi u(2m+1)}{16}\sum_{n=0}^{7}\cos^2\frac{\pi v(2n+1)}{16} = 4a \cdot 4 \cdot 4 = 64a
$$
*Each sum of squared cosines over 8 samples is N/2 = 4 for a nonzero frequency (and 8 for frequency 0). So moving a coefficient by 40 costs a pattern with amplitude 40/64, under one gray level.*

**Animation: Evading the 16-bit toy pHash**
1. The toy's 4x4 low block from lesson 3, median 41.5, hash 8877. The attacker looks for coefficients closest to the median: they are the cheapest bits to flip.
2. Outlined: 55 and 57 sit just above the median, 28 and -347 below it. The plan: push the first two down and the other two up, past wherever the new median lands.
3. After adding four faint cosine patterns and rounding to whole pixels: 55 became 23, 57 became 20, 28 became 43, -347 became 63. The new median is 33.0. Other coefficients moved by a few units from rounding.
4. The new hash is 9972: 4 of 16 bits differ from 8877, as many as the whole-cell shift in lesson 3 caused, yet no pixel moved by more than 4 of 255.

**Animation: The pixel change that did it (new minus old)**
1. A smooth vertical stripe pattern of plus or minus 1 to 4 levels, mean absolute change 2.06. On a 0 to 255 scale this is invisible, and the toy's aHash changed in 1 of 64 bits, its dHash in 1 of 56.

**Predict:** We ran it once on 60 detailed synthetic lab images (quality at least 50), full pipeline: edit low DCT coefficients of the 32x32 thumbnail, paint the smooth pattern onto the 256x256 image, round, re-hash. Predict the median largest pixel change needed to push pHash past the threshold of 10.

*Answer:* **5 gray levels.** The median pHash distance after the attack was 12, and all 60 images ended at 11 or more, with a median PSNR of 44 dB. PSNR, peak signal-to-noise ratio, is $10\log_{10}(255^2/\text{MSE})$ where MSE is the mean squared pixel difference; above about 40 dB differences are hard to see. The attack targeted only pHash: aHash, wHash (a wavelet hash, defined in lesson 10) and our PDQ-style hash still matched every attacked image at their thresholds, and dHash 92% of them.

**Animation: Evading pHash in the lab: bits that differ, percent**
1. Evasion, median over 60 images: pHash moves 12 of 64 bits (18.8%), past the 10-bit line (15.6%), while the other hashes barely move: 1, 3 and 2 of 64, and 8 of 256.

Learned perceptual hashes are not automatically safer. Struppek et al. studied NeuralHash, the 96-bit deep perceptual hash Apple announced in 2021 for matching photos on the device against a database of known child sexual abuse material before upload; Apple dropped the plan in December 2022. Because a network's gradients can be computed, their standard evasion attack flipped at least one hash bit for every test image in about 5 optimization steps on average with an SSIM (a structural image similarity, 1 for identical) of 0.9999, and they forced hash collisions in about 91% of images. Plain edits also worked: a horizontal flip changed 29% of the bits and a vertical flip 37%.

Defenses follow from these mechanisms. Use more than one independent signal: in our lab, the attack on pHash left aHash, wHash and our PDQ-style hash matching every attacked image, and dHash 92% of them. Collision cost more: pulling 60 images toward an unrelated pHash ended a median 8 bits from the target (82% within 10) but needed visible changes (PSNR 22.6 dB, largest pixel change 57), and dHash stayed a median 23 bits away. Prefer learned copy descriptors plus local verification for consequential decisions, and send matches that trigger actions against a person to human review. Keep part of the pipeline out of the attacker's reach: Struppek et al. suggest a second server-side hash the attacker cannot query (at a privacy cost: the server must see the images), and note that restricting model access blocks gradient attacks but not ordinary transformations. They also show that hashes leak some information about image content.

These findings fed a policy debate. Struppek et al. conclude that deep perceptual hashing in its current form is not ready for robust client-side scanning, citing both evasion, which would let listed material through, and collisions, which could frame innocent users. Meta's position in the PDQ document is narrower: PDQ and TMK+PDQF are open so that companies can *share* hashes of content that stronger matching systems have already found; the open hash is a common exchange format, not the whole defense.

> **key:** Assume an adversary can compute any hash you publish and steer it, cheaply for linear hashes and with gradients for neural ones. Robustness comes from combining independent signals, verifying, and reviewing consequential matches, not from one threshold.

**Quiz:** An attacker evades your pHash index with faint low-frequency patterns. Based on the lab, which single change most directly restores detection of those images?
A. Raise the pHash threshold from 10 to 30
B. Switch pHash to use the mean instead of the median
C. Hash only the DC coefficient
D. Also check a second, independent hash such as dHash or wHash and match if either is within its threshold

*Answer:* D. Also check a second, independent hash such as dHash or wHash and match if either is within its threshold. The attack moved pHash by about 12 bits while dHash, wHash and the PDQ-style hash barely moved. Raising pHash to 30 would also admit unrelated images (lesson 4's distractor problem), and DC alone carries almost no information. A determined attacker could target several hashes at once, so this raises the cost rather than ending the game.

**Quiz:** What does a collision attack on a moderation hash list try to achieve?
A. Make an innocent-looking image hash within the threshold of a listed image, causing false flags or review overload
B. Make a listed image unrecognizable to people
C. Recover the original image from its hash
D. Slow down the Hamming index

*Answer:* A. Make an innocent-looking image hash within the threshold of a listed image, causing false flags or review overload. Evasion hides listed content; collision does the reverse, making benign content match. Struppek et al. forced NeuralHash collisions in about 91% of test images. Recovering image content from a hash is a separate privacy concern they also studied.

## Lesson 9: Deduplicating a collection: from matching pairs to clusters

A lookup asks which stored images match one new image. Deduplication asks which images in a whole collection are copies of each other, for a photo library, a scraped training set or a moderation archive. The first step is a **self-join**: find every pair within the threshold, by using each image as a query against an index of all the others (MIH from lesson 5 for hashes, an ANN index from the *Vector search and ANN* course for embeddings). On the 4,800 synthetic lab images of lesson 10 a vectorized all-pairs pHash comparison took 0.06 s (one run) and found 14,379 pairs within distance 10.

Pairs are not groups. To turn them into groups we use **union-find** (a disjoint-set structure): every image starts in its own set, `union(a, b)` merges the sets holding a and b, and `find(x)` returns a set's representative by following parent links, shortening the path as it goes (path compression). After processing every pair, images with the same representative form one cluster, a connected component of the match graph.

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
*The toy above, run as written; the two output lines are the real output. Path halving points each visited node at its grandparent, a simple form of path compression.*

**Predict:** In the lab collection, 300 originals each have 14 edited copies, plus 300 hard negatives: 600 true groups in 4,800 images. Union-find over all pHash pairs within 10: predict the size of the largest cluster.

*Answer:* **733 images, drawn from 250 different true groups.** 418 of them are rendered-text images, whose thumbnails all look alike (three lines of text on a gradient), so many cross-group pairs fall within 10 and union-find chains them together. Measured as pairs, only 3.7% of the pairs placed in a common cluster were real copies. A threshold fine for single lookups produced one giant false cluster.

**Animation: Linking rules on 4,800 lab images (pHash)**
1. Pair precision: of all image pairs put in one cluster, the share that are true copies. Linking only to a cluster's first member (its representative) scores best, 73%; plain union-find at 10 scores 3.7%.
2. Pair recall: the share of true copy pairs that end up together, 16 to 34%. All are low because pHash puts few flips, 90-degree rotations, borders, captions or 30% crops within 10 (0 to 9%, lesson 10): the hash caps recall and stricter rules lower it more.
3. Largest cluster as a share of 4,800 images: 733 (15%) for plain union-find, 108 at d <= 6, 519 with the quality gate (text scores 100, so it does not help), 78 with two hashes, 30 with representatives.

The remedies trade recall for purity. A **stricter linking threshold** than the lookup threshold (6 instead of 10) cuts chains at their weakest links. **Requiring two hashes to agree** (pHash and dHash both within 10) removes pairs that only one hash confuses. A **diameter check** splits any cluster whose farthest pair exceeds the threshold. **Joining a representative**, also called leader clustering, adds an image to a cluster only if it is within t of the cluster's first member, so no member can be far from it and chains cannot form; the price is order dependence and missed links between members.

Within each group you then keep one image and record the rest as duplicates. Common choices: the highest resolution, the earliest upload (often the original), the best quality (the fewest compression artifacts, or the highest PDQ quality score), or the one with the most complete metadata. For training data the choice can be about diversity instead: SemDeDup keeps, from each group of semantic duplicates, the image least similar to its cluster's centroid and removes the rest.

**SemDeDup** (Abbas et al., Meta AI, 2023) deduplicates training sets by meaning rather than by pixels. It embeds every image with a pretrained CLIP image encoder, runs k-means into k = 50,000 clusters, computes all pairwise cosine similarities only within each cluster, and treats pairs above $1 - \epsilon$ as semantic duplicates. On LAION-440M, a filtered 440-million-image subset of LAION-2B, 30% of images had a duplicate at $\epsilon = 0.00095$; removing 37% caused no performance drop, and removing 50% gave almost the same CLIP performance with about half the training time.

$$
\frac{n^2}{2} \;\longrightarrow\; k \cdot \frac{(n/k)^2}{2} = \frac{n^2}{2k}
$$
*Comparing only within k equal clusters divides the pairs by k. The paper counts n squared, not n squared over 2: about 1.9 x 10^17 comparisons for all pairs of LAION-440M against the paper's 4.6 x 10^12 within clusters (n^2/k gives 3.9 x 10^12), about 40,000 times fewer (the paper rounds this to five orders of magnitude).*

Duplicates also corrupt evaluation. Barz and Denzler found that 3.3% of CIFAR-10 test images and 10% of CIFAR-100 test images have near-duplicates in the training set, and on their duplicate-free test sets (ciFAIR) accuracy dropped by 9 to 14% relative to the original. Choosing the embedding for semantic dedup is covered in the *CLIP and image embeddings* course, and near-duplicate removal for text with MinHash in lesson 3 of the *How LLMs are trained* course.

> **key:** Use a stricter rule to link than to look up. Union-find turns every borderline pair into a merge, and merges chain.

**Quiz:** Images X and Y are within threshold, Y and Z are within threshold, but X and Z are far apart. After union-find, where are they?
A. X and Y in one cluster, Z alone
B. Three separate clusters, because X and Z disagree
C. All three in one cluster, because union-find follows connected components
D. It depends on the order pairs are processed

*Answer:* C. All three in one cluster, because union-find follows connected components. Union-find merges whole sets, so X-Y and Y-Z put all three in one component regardless of order. That is the chaining problem; a diameter check or linking only to a cluster representative would keep X and Z apart.

**Quiz:** Why does SemDeDup run k-means before comparing embeddings?
A. k-means improves the embeddings' quality
B. Duplicates almost always fall in the same cluster, so comparing only within clusters cuts the n squared pairs by a factor of about k
C. Cosine similarity is undefined across clusters
D. k-means removes the duplicates by itself

*Answer:* B. Duplicates almost always fall in the same cluster, so comparing only within clusters cuts the n squared pairs by a factor of about k. Near-identical embeddings land in the same k-means cell, so within-cluster comparison finds almost all of them at a fraction of the cost: 4.6 x 10^12 instead of 1.9 x 10^17 comparisons on LAION-440M.

## Lesson 10: Lab: build, attack and evaluate a near-duplicate index

This lab measures what the course has described. The collection is synthetic, generated for it: 300 originals at 256x256 (75 each of shape scenes, smooth textures, rendered text and color gradients), 14 edited copies of each (JPEG at quality 90, 30 and 10, half-size resize, brightness x1.3, contrast x1.5, gamma 0.6, 10% and 30% center crops scaled back, 5 and 90 degree rotations, mirror flip, 30% caption bar, 15% border) and one hard negative each (the same scene with one small content change: a shape moved and recolored, a new noise pattern, one or two of the three text lines replaced, or a color blob mirrored and recolored): 4,800 images. Everything ran once, on a CPU with 2 threads: every number in this lab and in lessons 7 to 9 is one run on this synthetic set.

We hash every image five ways, all written from scratch: aHash, dHash and pHash as in lessons 1 to 3; a **wavelet hash** (wHash) as in ImageHash; and a **PDQ-style** 256-bit hash with its quality score, following Meta's design document and reference C++ (luminance, a tent filter made of two box-filter passes per axis, 64x64 decimation, the 16x16 low block of the DCT, median). Our PDQ-style code is not the reference implementation and is not bit-compatible with real PDQ. We also embed every image with SigLIP 2 (base, patch 16, 224 pixels), which took 49 ms per image on 2 threads.

The wavelet hash uses the **Haar transform**: replace each pair of neighboring values by their scaled sum and difference. Applied along rows and then columns, one level splits an image into four half-size bands; the LL band (low in both directions) is a blurred half-size copy. ImageHash's `whash` resizes to a power of two, removes the very coarsest LL coefficient (the overall mean), repeats the transform until LL is 8x8, and thresholds those 64 values at their median, the same final step as pHash.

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
*The core of our wavelet hash, matching ImageHash's whash with mode 'haar'. Only the LL band is kept at each level, so this is a cascade of 2x2 block averages up to a constant factor.*

**Animation: Recall per edit at the usual threshold (300 copies each)**
1. aHash, distance at most 10 of 64. Photometric edits and resizing mostly survive; crops, rotations, flips, captions and borders do not.
2. dHash. Similar, but it is the best hash on the caption bar (53%): the unchanged lower 70% keeps most neighbor comparisons, while borders shift every column (2%).
3. pHash is the strictest of the 64-bit hashes: 77% on JPEG 10 and only 48% on a 10% crop. It pays for that with fewer false matches, shown next.
4. wHash behaves much like aHash, which is expected: its LL band is a cascade of block averages compared with their median.
5. PDQ-style, at most 31 of 256 bits. Its 16x16 DCT includes mid frequencies, so on our small, smooth images even mild edits move many bits; on images with quality 50 or more, JPEG 30 recall is 99%.
6. SigLIP 2, cosine at least 0.90. Geometric edits are no problem (rotate 90: 94%, border: 100%), but heavy JPEG (29%) and the text caption (0%) pull the vector away.

Recall alone flatters loose methods, so we counted false matches on the same images. Hard negatives within the threshold: aHash 61%, dHash 58%, pHash 29%, wHash 63%, PDQ-style 9%. Pairs of unrelated originals within the threshold: aHash 1.4%, dHash 2.7%, wHash 2.1%, pHash 0.018% (8 of 44,850 pairs) and PDQ-style none, with a closest unrelated pair at 52 of 256. SigLIP 2 gives hard negatives a median cosine of 0.987 (82% at 0.90 or more), and even unrelated synthetic originals a median of 0.776, with 17.5% above 0.90.

To score everything on one scale we used the DISC21 protocol from lesson 4. References are the 300 originals; queries are the 4,200 copies plus the 300 hard negatives as distractors; every (query, reference) pair, 1.35 million in all, gets a confidence (minus the Hamming distance, or the cosine), and micro-AP is computed over the pooled list with tied scores taken as one group. Top-1 asks a simpler question: is the right original the best-scoring reference for a copy?

**Animation: One protocol, six methods (4,500 queries x 300 references)**
1. Micro-AP. pHash (0.575) and PDQ-style (0.581) lead; dHash is last (0.119): at distance 0 it scored 2,683 wrong pairs, mostly low-detail images, against 729 true copies, right at the top of the list.
2. Top-1 for copies: SigLIP 2 finds the right original first for 93% of copies, the hashes for 61 to 64%. Its ranking is far better than its threshold behavior.
3. Recall at 90% precision, the best recall any threshold reaches while keeping 9 of 10 reported pairs correct: pHash 49.9%, PDQ-style 46.1%, SigLIP 2 34.1%, and 0 for the others.

**Predict:** SigLIP 2 ranks the right reference first for 93% of copies, yet its micro-AP (0.487) is below pHash's (0.575). Predict the reason before reading on.

*Answer:* **Its scores are not a copy score.** SigLIP 2 was trained to put images with the same content close, so a hard negative (the same scene with one small content change) gets a median cosine of 0.987, higher than many true copies after JPEG 10 or a caption. Micro-AP needs one threshold across all queries, and no cosine separates those groups. Within a single query the true copy still tends to win, which is all top-1 measures. This is why copy detection trains its own descriptor (SSCD) instead of reusing a general embedding.

The quality score earns its place. Our originals' median PDQ-style quality was 100 for text, 58 for shapes, 29 for textures and 6 for gradients, so 44% of all 4,800 images scored 49 or less (our synthetic images are smoother than photos). Of the 641 unrelated original pairs that aHash put within 10, 89% involved a low-quality image. Filtering those images, or treating their matches as weak, removes most chance collisions at once, though filtering also drops those images' true copies.

Index timings, one run each, Python unless noted. On the 4,800 pHash codes with 400 queries at radius 10: a numpy linear scan took 3 microseconds per query, our MIH (4 tables of 16 bits) 70 microseconds with 548 probes and 83 candidates, and our BK-tree 1.3 ms with 2,931 distance computations, 61% of the collection. On 1,000,000 uniform random codes: linear scan 0.41 ms per query; MIH at radius 4 checked 1,044 candidates and at radius 10 8,358, but took 0.5 and 3.7 ms; the BK-tree at radius 4 computed 25,732 distances in 18.7 ms.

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
*The heart of our MIH. We checked that it returns exactly the same matches as the linear scan for every query. Faiss offers the same method in C++ as IndexBinaryMultiHash; the lab did not run it.*

The other two experiments are in lessons 8 and 9: a faint pattern evaded pHash on every attacked image while at least one other hash still matched each of them, and plain union-find over these 4,800 images chained 733 images from 250 groups into one cluster. Together the measurements suggest a design: a strict pHash or PDQ lookup gated by quality for cheap exact re-uploads, a learned copy descriptor shortlist for crops, captions and composites, local verification before any consequential action, and a stricter rule for linking than for lookup.

> **key:** Measure with distractors and one global threshold. A method that ranks well (SigLIP 2, top-1 93%) can still threshold badly (micro-AP 0.487), and a hash that recalls everything (aHash on resizes) can drown you in false matches on low-detail images.

**Quiz:** In the lab, dHash had the lowest micro-AP (0.119) although its recall on most edits was similar to aHash's. What best explains it?
A. dHash is slower to compute
B. dHash uses 56 bits
C. dHash cannot be indexed with MIH
D. Many unrelated low-detail images got dHash distances of 0 to 2, tying with true copies at the top of the pooled list

*Answer:* D. Many unrelated low-detail images got dHash distances of 0 to 2, tying with true copies at the top of the pooled list. Micro-AP is dominated by the most confident pairs. At distance 0, dHash had 2,683 wrong (query, reference) pairs against 729 true copies, mostly involving smooth, low-detail images whose neighbor differences are tiny, so their bits are close to arbitrary. Unrelated pairs within 10 were 2.7% for dHash against 0.018% for pHash.

**Quiz:** At radius 4, your Python MIH does about 1,000 times fewer distance checks than a linear scan, yet the numpy linear scan is faster on 1 million codes. What should you conclude?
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
