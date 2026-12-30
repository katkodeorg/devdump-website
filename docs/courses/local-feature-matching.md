# Local feature matching: Harris, SIFT, ORB and RANSAC

Find the same points in two images: detect corners and blobs, describe them (SIFT, RootSIFT, ORB), match with ratio and mutual tests, verify with RANSAC and USAC, then go learned, search collections and measure it all.

Applied AI · Core · 10 lessons · about 165 minutes · https://devdump.katkode.com/courses/local-feature-matching

Why it matters: Descriptors are vectors and matching uses distances.

Prerequisites: [Linear algebra intuition: vectors, dot products and matrices](https://devdump.katkode.com/courses/study-linear-algebra-intuition-vectors-matrices-dot-products.md)

## What you will learn

- Compute the Harris and Shi-Tomasi scores from the structure tensor and pick points with threshold, NMS and top N
- Explain how SIFT selects a scale with DoG extrema and builds its 128-number descriptor, and apply RootSIFT
- Compute Hamming distances for ORB descriptors and run the FAST segment test and rBRIEF's greedy test selection
- Apply the ratio test and mutual nearest neighbors and read their precision-recall tradeoff from measurements
- Compute RANSAC iteration counts and choose among LO-RANSAC, PROSAC, MSAC, MAGSAC++ and OpenCV's USAC flags
- Explain how SuperPoint, SuperGlue, LightGlue and LoFTR change the pipeline, including Sinkhorn with a dustbin
- Rank images with visual words and tf-idf, then re-rank them by spatial verification
- Measure detectors and matchers with repeatability, matching score and MMA against ground-truth homographies

## Lesson 1: Why corners make good features: the Harris response

Stitch two phone photos into a panorama, find a book cover in a cluttered photo, or track a camera as it moves: all of these start from the same question. **Which point in image B is the same physical point as this point in image A?** A pair of such points is a **correspondence**, and a few dozen good ones are enough to compute how one image maps onto the other.

The classic recipe has four stages. **Detect** keypoints that can be found again in another view. **Describe** the patch around each keypoint with a vector called a **descriptor**. **Match** descriptors across images by distance (this is where your linear algebra comes in: descriptors are vectors and matching is nearest-neighbor search). **Verify** the matches with geometry, throwing out the ones that do not fit a single consistent transform.

**Animation: The local feature matching pipeline**
1. Two images of the same scene go in. Nothing is learned from training data in the classic pipeline; every stage is a hand-designed rule.
2. Detection picks a few hundred to a few thousand points per image that should be found again in the other image, even after rotation, zoom or lighting change.
3. Each keypoint gets a descriptor vector summarizing its neighborhood. Matching pairs each descriptor with its nearest neighbor in the other image.
4. Many nearest-neighbor pairs are wrong. Geometric verification keeps only matches that agree on one transform, which is the real output.

Why not match every pixel? Take a small window and slide it a little. In a **flat** region (a white wall) the window looks the same after any shift, so its location is undefined. On a straight **edge** the window looks the same when slid along the edge, so position along the edge is undefined (the *aperture problem*). At a **corner** every shift changes the window, so the location is pinned down in both directions. Corners are what we want to detect.

Harris and Stephens (1988) turned this into math. Let $I_x$ and $I_y$ be the image gradients (how fast brightness changes left to right and top to bottom). Write $E(u,v)$ for the change after a shift $(u,v)$: for every pixel in the window, square the brightness difference between the shifted and unshifted window, weight it by $w(x,y)$, and add up. A first-order Taylor expansion gives $I(x+u, y+v) \approx I(x,y) + I_x u + I_y v$, so each difference is about $I_x u + I_y v$, and its square is $I_x^2 u^2 + 2 I_x I_y uv + I_y^2 v^2$. For a small shift $(u,v)$, then, the change in the window is approximately a **quadratic form** (the row vector $(u, v)$, times a 2x2 matrix, times the same vector as a column) built from a matrix $M$, often called the **structure tensor** or second-moment matrix because its entries are weighted sums of gradient products:

$$
E(u,v) \approx \begin{bmatrix} u & v \end{bmatrix} M \begin{bmatrix} u \\ v \end{bmatrix}, \qquad M = \sum_{x,y} w(x,y) \begin{bmatrix} I_x^2 & I_x I_y \\ I_x I_y & I_y^2 \end{bmatrix}
$$
*In words: E is about the row vector (u, v) times M times (u, v) as a column, and M adds up, over the window, the 2x2 matrix of Ix squared, Ix times Iy, and Iy squared, each weighted by w(x,y). Harris and Stephens recommend a smooth Gaussian window; our toy uses a plain box (w = 1).*

A **Gaussian** window weights each pixel by a bell curve of its distance $d$ from the window center, proportional to $e^{-d^2/(2\sigma^2)}$, so pixels near the center count most and $\sigma$ (the bell's standard deviation) sets the window's size. Harris and Stephens chose it because a square window with hard edges gives a noisy response. Every term in $E$ is a weighted square, so $E$ is never negative, whatever the shift.

**Eigenvalues, from scratch.** An eigenvector of $M$ is a direction $e$ that $M$ only stretches, $Me = \lambda e$; the stretch factor $\lambda$ is its eigenvalue. Shift the window one pixel along that direction ($e$ of length 1) and the change is $e^T M e = \lambda e^T e = \lambda$. So each eigenvalue is, to this approximation, how much the window changes for a one-pixel shift along its own direction. $M$ is symmetric, so its two eigenvectors are perpendicular, and the larger eigenvalue is the biggest change over all shift directions, the smaller one the smallest. Since $E$ is never negative, neither is any eigenvalue.

The eigenvalues $\lambda_1, \lambda_2$ of $M$ therefore sort every window into one of three kinds. Both small: flat. One large, one small: edge. Both large: corner. To avoid computing eigenvalues, Harris and Stephens used the determinant and the trace (the sum of the diagonal entries), since $\det M = \lambda_1 \lambda_2$ and $\operatorname{tr} M = \lambda_1 + \lambda_2$:

$$
R = \det M - k\,(\operatorname{tr} M)^2
$$
*R is positive for corners, negative for edges, and small in magnitude for flat regions. k is a free parameter; the example in the tutorial for OpenCV, the widely used open-source computer vision library, uses k = 0.04.*

Why this formula? Write it with eigenvalues: $R = \lambda_1 \lambda_2 - k(\lambda_1 + \lambda_2)^2$. On a perfect edge $\lambda_2 = 0$, so $R = -k\lambda_1^2$, which is negative. On a perfect corner $\lambda_1 = \lambda_2 = \lambda$, so $R = \lambda^2 - 4k\lambda^2 = \lambda^2(1 - 4k)$, which is positive whenever $k$ is below 1/4. So $k$ sets how lopsided the two eigenvalues may get before a window stops counting as a corner.

Now a worked example. Below are three 3x3 windows of gradients (left three columns are $I_x$, right three are $I_y$, one row per pixel row). With $w = 1$, $M$ is just $A = \sum I_x^2$, $B = \sum I_y^2$, $C = \sum I_x I_y$ arranged as $\begin{bmatrix} A & C \\ C & B \end{bmatrix}$, and we use $k = 0.04$.

**Animation: Gradients in three 3x3 windows**
1. Corner: a vertical edge on the left (Ix = 10) meets a horizontal edge on the bottom (Iy = 10). A = 300, B = 300, C = 100 (only the bottom-left pixel has both).
2. Edge: strong Ix = 10 down the middle column, almost no Iy. A = 300, B = 2, C = 0. Brightness changes only left to right.
3. Flat: tiny gradients of plus or minus 1 from noise. A = 5, B = 5, C = -1. Nothing in this window is distinctive.

**Animation: The structure tensor M for each window**
1. Corner: det = 80000, trace = 600, R = 80000 - 0.04 x 600^2 = 65600. Eigenvalues 400 and 200: both large.
2. Edge: det = 600, trace = 302, R = 600 - 0.04 x 302^2 = -3048.16. Eigenvalues 300 and 2: one large, one tiny, so R is negative.
3. Flat: det = 24, trace = 10, R = 20. Eigenvalues 6 and 4. R is positive but tiny next to the corner's 65600; a threshold removes it.

**Predict:** The edge window has a large trace (302), about half the corner's. Will its R be large and positive, small, or negative?

*Answer:* **Negative: -3048.16.** The determinant is the product of the eigenvalues, $300 \times 2 = 600$, which stays small because one eigenvalue is nearly zero. The $k(\operatorname{tr} M)^2$ term grows with the large eigenvalue and wins. That is exactly the design: strong gradients in only one direction push R below zero.

**Animation: Harris response as a function of the eigenvalues**
1. With lambda2 = 200 the response climbs steeply as lambda1 grows: both directions have strong change. Our corner window (400, 200) sits at R = 65600.
2. Drop lambda2 to 2 (our edge window). Now R falls below zero as lambda1 grows, because the trace-squared penalty outruns the tiny product.
3. A larger k (0.06) penalizes imbalance harder: the edge curve drops further below zero, and fewer windows count as corners.

**Shi and Tomasi's variant, and picking points.** In *Good Features to Track* (CVPR 1994), Jianbo Shi and Carlo Tomasi derived the same matrix from what a tracker must solve and accepted a window only if $\min(\lambda_1, \lambda_2) > \lambda$ for a chosen threshold: the weaker direction must still rise above noise. Our windows' smaller eigenvalues are 200, 2 and 4, so any threshold between 4 and 200 keeps only the corner. OpenCV's `cv.goodFeaturesToTrack` uses this score unless asked for Harris ([tutorial](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_feature2d/py_shi_tomasi/py_shi_tomasi.markdown)). Either score gives a value per pixel, and pixels next to a strong corner score high too, so detectors (1) drop scores below a threshold, often a fraction of the maximum, (2) keep a pixel only if it is the largest in its 3x3 neighborhood (**non-maximum suppression**, NMS), and (3) keep the top N. `goodFeaturesToTrack` also drops corners within `minDistance` of a stronger one; the SuperPoint paper notes heavier NMS spreads points evenly, which ORB-SLAM relies on.

**Animation: Threshold, 3x3 non-maximum suppression, top N (toy map)**
1. A toy 5x5 Harris response map with two corners. The strongest pixel is 40; its neighbors 38 and 35 are high only because they sit next to it.
2. Threshold at 10% of the maximum (4): 9 cells survive, but 6 of them (40, 38, 35, 9, 6, 5) describe the same corner. Masked cells fell below the threshold.
3. 3x3 NMS keeps a cell only if no neighbor is larger: 40 and 30 remain. The 38 lost to its neighbor 40 and the 22 to its neighbor 30.
4. Top N with N = 1 keeps the 40. Real detectors keep hundreds of points and add a minimum distance or a grid so the survivors cover the whole image instead of one textured patch.

```
import numpy as np, cv2 as cv
cv.setNumThreads(2)
img = np.full((200, 300), 60, np.float32)
img[40:120, 30:110] = 200          # square: 4 true corners
img[60:160, 170:270] = 140         # second square: 4 more
img[180:182, :] = 255              # thin horizontal line: an edge, no corners
img += np.random.default_rng(0).normal(0, 3, img.shape)
true = np.array([(30,40),(109,40),(30,119),(109,119),(170,60),(269,60),(170,159),(269,159)])

Ix = cv.Sobel(img, cv.CV_32F, 1, 0, ksize=3)
Iy = cv.Sobel(img, cv.CV_32F, 0, 1, ksize=3)
g = lambda a: cv.GaussianBlur(a, (0, 0), 1.5)       # Gaussian window w(x,y)
A, B, C = g(Ix*Ix), g(Iy*Iy), g(Ix*Iy)              # structure tensor entries
harris = A*B - C*C - 0.04*(A + B)**2
shi = (A + B)/2 - np.sqrt(((A - B)/2)**2 + C*C)     # smaller eigenvalue

def pick(R, n=8, rel=0.01):
    peak = R == cv.dilate(R, np.ones((7, 7), np.uint8))   # 7x7 non-maximum suppression
    ys, xs = np.nonzero(peak & (R > rel*R.max()))
    order = np.argsort(-R[ys, xs])[:n]
    return np.stack([xs[order], ys[order]], 1)

for name, R in [('harris', harris), ('shi-tomasi', shi)]:
    p = pick(R)
    d = np.linalg.norm(p[:, None] - true[None], axis=2).min(1)
    print(f'{name:10s} top-8 within 2 px of a true corner: {(d <= 2).sum()}/8')
print('edge pixel (150,181): harris %.3g  min-eig %.3g' % (harris[181,150], shi[181,150]))
print('corner (30,40):       harris %.3g  min-eig %.3g' % (harris[40,30], shi[40,30]))
```
*Harris and Shi-Tomasi from scratch on a synthetic image with 8 known corners and a straight line. Output of one run (OpenCV 4.12): both put 8 of their top 8 within 2 px of a true corner; on the line Harris is -9.52e9 (edge) and the smaller eigenvalue 54.9, against 6.01e4 at a corner.*

> **key:** Harris scores a window by how much it changes under shifts in every direction. Both eigenvalues of $M$ large means corner; that is what makes a point localizable in two dimensions.

> **warn:** Harris is invariant to rotation (eigenvalues do not change when the image rotates) but **not to scale**. Zoom in on a corner enough and, inside a fixed 3x3 window, it looks like an edge. Lesson 2 fixes this.

**Quiz:** A window lies on a long straight road marking, so gradients are strong and point in one direction. Which eigenvalue pattern and Harris response do you expect?
A. Both eigenvalues large, R large and positive
B. One eigenvalue large and one near zero, R negative
C. Both eigenvalues near zero, R near zero
D. Eigenvalues negative, R negative

*Answer:* B. One eigenvalue large and one near zero, R negative. A straight edge changes brightness only across the marking, so one eigenvalue is large and the other is near zero. The determinant (their product) stays small while the trace is large, so R = det - k tr^2 goes negative. Eigenvalues of M can never be negative because M is a sum of outer products.

**Quiz:** You double the contrast of an image (every gradient becomes 2x larger). What happens to R at a corner?
A. R stays the same, Harris is contrast invariant
B. R doubles
C. R grows by 16x
D. R becomes negative

*Answer:* C. R grows by 16x. Every entry of M scales by 4 (gradients are squared), so det M scales by 16 and (tr M)^2 scales by 16. R scales by 16. The sign and the corner/edge/flat class are unchanged, but a fixed absolute threshold will accept more points, which is why implementations often threshold relative to the maximum response.

## Lesson 2: SIFT detection: keypoints across scale and the edge test

Harris answers *where* a good point is, but not *how big* it is. If image B is image A zoomed in 2x, a corner detected with a 3x3 window in A covers a 6x6 region in B. To match reliably we need each keypoint to come with its own **scale**, chosen from the image content, so both views describe the same physical region.

David Lowe's **SIFT** (Scale-Invariant Feature Transform, published in IJCV, the International Journal of Computer Vision, in 2004) does this with a **scale space**: the image blurred by Gaussians of increasing width $\sigma$. Blurring with a Gaussian replaces each pixel by a Gaussian-weighted average of its neighbors (a convolution, the star in the formula below); a larger $\sigma$ averages over a wider area and erases more fine detail. **Blob**-like structures, roughly round spots brighter or darker than their surroundings, respond most strongly at the blur that matches their size.

The classic blob detector is the **Laplacian of Gaussian**: blur the image, then take the **Laplacian**, the sum of the two second derivatives $\partial^2 / \partial x^2 + \partial^2 / \partial y^2$. At the center of a bright blob brightness peaks, so the second derivatives are strongly negative; at a dark blob they are strongly positive. Blurring flattens the image, so its second derivatives shrink as $\sigma$ grows; multiplying by $\sigma^2$ compensates and makes responses at different scales comparable. That is the **scale-normalized** Laplacian of Gaussian: $\sigma^2$ times the Laplacian of the blurred image. SIFT finds keypoints as extrema of the **difference of Gaussians** (DoG), which Lowe shows is a close, cheap approximation to it:

$$
D(x,y,\sigma) = L(x,y,k\sigma) - L(x,y,\sigma), \qquad L(x,y,\sigma) = G(x,y,\sigma) * I(x,y)
$$
*L is the image blurred by a Gaussian of width sigma; D is just the subtraction of two neighboring blur levels, a factor k apart. Lowe shows D is about k minus 1 times the scale-normalized Laplacian, and k minus 1 is the same at every scale, so the extrema land in the same places.*

The blur levels are organized in **octaves** (each octave doubles $\sigma$; the name comes from music, where an octave doubles the frequency). Each octave is split into $s$ intervals, so neighboring levels differ by $k = 2^{1/s}$ (a new k, unrelated to the Harris k): after $s$ steps, $\sigma$ has grown by $k^s$, which is 2: exactly one octave. Lowe found **repeatability** (the fraction of keypoints detected again at the matching location and scale after the image is transformed) was best with $s = 3$ scales per octave and an initial blur of $\sigma = 1.6$. After each octave the image is downsampled by 2, which keeps the cost low. A pixel is a candidate keypoint if it is larger or smaller than all **26 neighbors**: 8 in its own DoG image and 9 in each of the two adjacent scales.

**A worked example in one dimension.** Take a bright bar 8 pixels wide on a dark line (value 1 inside, 0 outside) and compute $D$ at the bar's center for nine blur levels, starting at $\sigma = 1.6$ with $k = 2^{1/3}$ ($s = 3$). The bar is bright, so more blur lowers its center and $D$ is negative; the keypoint scale is where $D$ is most negative. Why it lands where it does: for a bar of width $w$, the scale-normalized Laplacian at the center works out to $-2t\,g(t)$ with $t = w/(2\sigma)$ and $g$ the standard normal density, and $t\,g(t)$ is largest at $t = 1$. So the selected $\sigma$ is half the bar's width: about 4 for this bar, and about 8 for a bar twice as wide.

**Animation: Size of D at a bar's center, per pair of blur levels**
1. Bar 8 px wide. -D at the center rises, peaks at the 3.2 to 4.0 and 4.0 to 5.1 pairs (0.1086 and 0.1089, a near tie around sigma 4) and falls again.
2. Zoom the bar 2x (16 px wide). The peak moves three levels, exactly one octave, to the 6.4 to 8.1 and 8.1 to 10.2 pairs (0.1095 and 0.1096). The detected scale doubles with the structure.

**Animation: From pixels to a SIFT keypoint with a descriptor**
1. The image is blurred repeatedly; adjacent blur levels are subtracted to form DoG images, one octave at a time.
2. Candidates are local maxima or minima across space and scale. Each one comes with a position and a scale sigma.
3. Weak extrema (|D| below 0.03 with pixel values in [0,1]) and edge-like ones are dropped. The edge test reuses the Harris idea on a 2x2 Hessian, the matrix of second derivatives.
4. A dominant gradient direction is assigned so the descriptor can be computed in a rotated frame. Rotation invariance comes from this step, worked through in the next lesson.
5. The descriptor: gradient histograms over a 4x4 grid of cells, 8 orientations each, give 128 numbers, then are normalized against lighting changes. The next lesson builds one by hand.

**Filtering candidates.** Lowe fits a quadratic to sharpen each extremum's location and discards those with $|D| < 0.03$ (low contrast). DoG also responds along edges, which are poorly localized. To catch them SIFT computes the 2x2 **Hessian** $\mathbf{H}$ of $D$, the matrix of its second derivatives ($D_{xx}$, $D_{xy}$ and $D_{yy}$), which describes how the surface of D values curves around the point. Its eigenvalues are the **principal curvatures**, the strongest and the weakest curvature over all directions; an edge curves sharply across but barely along, the same pattern as the Harris edge. SIFT keeps a point only if the ratio of principal curvatures is below $r = 10$, tested without eigenvalues (the same trick Harris used):

$$
\frac{\operatorname{tr}(\mathbf{H})^2}{\det(\mathbf{H})} < \frac{(r+1)^2}{r} = \frac{11^2}{10} = 12.1
$$
*In words: trace squared over determinant must stay below r plus 1 squared over r, which is 12.1 for r = 10. Lowe reports this needs fewer than 20 floating point operations per keypoint.*

Where does $(r+1)^2/r$ come from? Call the eigenvalues $r\beta$ and $\beta$, so the larger is $r$ times the smaller. Then $\operatorname{tr} \mathbf{H} = r\beta + \beta = (r+1)\beta$ and $\det \mathbf{H} = r\beta^2$, so the ratio is $(r+1)^2\beta^2/(r\beta^2) = (r+1)^2/r$. It depends only on the eigenvalue ratio, is smallest (4) when the two are equal, and grows as the ratio grows. With $r = 10$ the cutoff is $121/10 = 12.1$.

**Does scale selection matter? A measurement.** We rendered a synthetic textured scene, zoomed it by known factors (so the true mapping is exact) and computed SIFT descriptors (built in the next lesson) at DoG keypoints with their own scale, and at the same DoG keypoints with the size forced to one fixed 12 pixels in both images. Matches were mutual nearest neighbors (each the other's closest; lesson 5), correct if within 3 pixels of where the zoom sends them, measured in the smaller image. At 1x both give 474 correct. At 0.5x the fixed size keeps 15 against 319, and at 2x 6 against 95 (only a quarter of the scene is visible after a 2x zoom, hence fewer for both). Only the size changed, so the loss is the fixed window's. Harris corners given the same fixed size behave alike: 21 at 0.5x, 442 at 1x, 10 at 2x.

**Animation: Correct matches under zoom: DoG scale vs one fixed size**
1. DoG keypoints with SIFT descriptors: 319, 288, 474, 202 and 95 correct matches. Each keypoint's own scale picks a patch that covers the same piece of scene in both images.
2. The same DoG keypoints with the size forced to 12 px: 15, 259, 474, 180 and 6. Only the size changed. Small zooms are tolerated by the descriptor's pooling; at 0.5x and 2x the patches no longer cover the same region.
3. Harris corners with one fixed 12 px patch: 21, 269, 442, 182 and 10. A different detector, the same failure: without a scale per keypoint, a large zoom breaks matching.

> **warn:** In the same run, most Harris corner locations were detected again after the zoom (59 to 97% within 3 pixels, one to one). Location was not the problem; the fixed window was. A detector for matching must report how big a region to describe, not just where.

**Quiz:** Why does SIFT compare a candidate with its neighbors in the adjacent DoG scales and not only in its own image?
A. To speed up detection by skipping pixels
B. To choose a characteristic scale for the keypoint, so the same region is described after a zoom
C. To compute the 128-d descriptor
D. To reject points on edges

*Answer:* B. To choose a characteristic scale for the keypoint, so the same region is described after a zoom. Being an extremum across scale as well as space picks the blur level where the structure responds most strongly. That scale travels with the keypoint, so after a 2x zoom the detector picks a 2x larger scale and both images describe the same physical region. Edge rejection is the separate Hessian ratio test.

**Quiz:** A DoG extremum has a Hessian with eigenvalues 50 and 2. With Lowe's r = 10, is it kept?
A. Yes, because both eigenvalues are positive
B. Yes, because the ratio test only applies to low-contrast points
C. No, because tr^2/det = 52^2/100 = 27.04 exceeds 12.1
D. No, because det is negative

*Answer:* C. No, because tr^2/det = 52^2/100 = 27.04 exceeds 12.1. tr = 52 and det = 100, so tr^2/det = 2704/100 = 27.04, above (r+1)^2/r = 12.1. The curvature ratio is 25, well above 10: this is an edge-like point and is discarded.

**Quiz:** Using the result above, a bright bar 20 pixels wide sits on a dark background. Near which blur level does the scale-normalized Laplacian at its center peak?
A. sigma = 20, the bar's width
B. sigma = 1.6, the first level
C. sigma = 40, twice the width
D. sigma = 10, half the width

*Answer:* D. sigma = 10, half the width. The response at the center is -2t g(t) with t = w/(2 sigma), largest in size at t = 1, so sigma = w/2 = 10. That is why the detected scale tracks the size of the structure: double the bar and the selected sigma doubles.

## Lesson 3: The SIFT descriptor step by step, and RootSIFT

The previous lesson ended with a list of keypoints, each with a position $(x, y)$ and a scale $\sigma$. This lesson turns each one into 128 numbers that survive rotation, small misregistration and lighting change, then adds RootSIFT, a three-line change that makes those numbers compare better. Every computation uses the Gaussian-blurred image $L$ whose blur is closest to the keypoint's scale, so a zoomed-in copy is described at a proportionally larger blur. Gradients come from pixel differences:

$$
m(x,y) = \sqrt{\big(L(x{+}1,y) - L(x{-}1,y)\big)^2 + \big(L(x,y{+}1) - L(x,y{-}1)\big)^2}, \quad \theta(x,y) = \operatorname{atan2}\big(L(x,y{+}1) - L(x,y{-}1),\ L(x{+}1,y) - L(x{-}1,y)\big)
$$
*m is the gradient magnitude and theta its direction, both precomputed for every pixel of every blur level (Lowe 2004, section 5).*

**Orientation.** Around each keypoint, SIFT builds a histogram of gradient directions with **36 bins** (10 degrees each), weighted by gradient magnitude and a Gaussian window with $1.5\sigma$ of the keypoint scale. The highest peak sets the orientation. Any other peak within **80%** of the highest creates an extra keypoint with that orientation; Lowe reports about 15% of points get multiple orientations and that they noticeably help matching.

**Worked example: orientation.** A toy 8x8 patch of gradient samples, where two edge directions meet along a vertical boundary: the left four columns have magnitude 10 pointing at 35 degrees, the right four have magnitude 9 pointing at 125 degrees (simplified: real SIFT uses a larger circular region). Take keypoint scale 2, so the orientation window has $\sigma = 1.5 \times 2 = 3$; in the rows next to the center its weights fall from 0.97 beside the center to 0.50 at the patch edge. Summing weight times magnitude per 10 degree bin gives 189.94 in the 30 to 40 bin and 170.94 in the 120 to 130 bin, and 0 in the other 34. Lowe then fits a parabola through each peak and its two neighbors to refine the angle; with empty neighbors it returns the bin center.

**Animation: 36-bin orientation histogram of the toy patch (bins shown)**
1. The left half alone: 32 samples of magnitude 10 at 35 degrees, each times its Gaussian weight, sum to 189.94 in one bin.
2. Add the right half: magnitude 9 at 125 degrees adds 170.94 to the 120 to 130 bin. The halves get equal Gaussian weight, so the ratio of the peaks is just 9/10.
3. 80% of the highest peak is 151.95. The second peak, 170.94, clears it, so SIFT creates two keypoints at this spot: one oriented at 35 degrees and one at 125.

**Predict:** Suppose the right half had magnitude 7 instead of 9. How many keypoints would SIFT create at this location?

*Answer:* **One.** The second peak would be $189.94 \times 7/10 = 132.96$, below 80% of the highest (151.95), so only the 35 degree orientation is kept. Lowe reports that only about 15% of keypoints get more than one orientation, yet those extra keypoints noticeably help matching.

**Descriptor.** In the rotated, scaled frame, SIFT takes a 16x16 array of gradient samples and divides it into a 4x4 grid of cells. Each cell gets an 8-bin orientation histogram, giving $4 \times 4 \times 8 = 128$ numbers. Lowe tested other sizes and found 4x4 with 8 orientations worked best. Pooling into histograms means a gradient can shift a pixel or two without changing the descriptor much.

**Rotating the frame.** Before binning, every sample is expressed relative to the keypoint orientation: subtract the orientation from each gradient angle and rotate each sample's offset by the same amount. Lowe then weights each magnitude by a Gaussian with $\sigma$ equal to half the descriptor window's width, so samples far from the center, which misregistration affects most, count less. Our toy uses a 2x2 grid of cells over the 8x8 samples (the layout of Lowe's Figure 7) with 8 orientation bins of 45 degrees: 32 numbers instead of 128.

**Animation: Toy descriptor: 2x2 cells x 8 orientation bins**
1. Keypoint at 125 degrees, unit length, before clipping. The 125 degree gradients sit at 0 relative (bin 0), the 35 degree ones at 270 relative (bin 6). Each cell holds a different mix because the rotated grid cuts the L differently.
2. Clip at 0.2 and renormalize: the large entries all become 0.405 and the small ones (0.043, 0.038) grow to 0.086 and 0.078. What is left is which directions are present in which cell.
3. The second keypoint, oriented at 35 degrees, after clipping: now the same gradients fall in bins 0 and 2 (90 relative). Same pixels, a different frame, a different vector: each orientation is described as its own keypoint.

**Sharing each sample between bins.** A sample near a cell border or an orientation bin edge would jump from one bin to the next under a tiny shift. Lowe avoids this with **trilinear interpolation**: each sample is split across the 2 nearest cells in x, the 2 in y and the 2 nearest orientation bins, with weight $1 - d$ in each dimension, where $d$ is the distance to that bin's center in bin widths. Example: a sample at column coordinate 0.125 and row coordinate 0.625 (cell centers at 0 and 1) with a relative angle of 63 degrees (1.4 bin widths) gets column weights 0.875 and 0.125, row weights 0.375 and 0.625, and bin weights 0.6 and 0.4 for bins 1 and 2. The 8 products sum to 1; the largest, $0.625 \times 0.875 \times 0.6 = 0.328$, goes to row 1, column 0, bin 1.

**Measured: what does a 1 pixel misregistration do?** On 200 SIFT keypoints from a synthetic textured image, we shifted the image content by one pixel but described it at the old keypoint positions with OpenCV's SIFT (keypoints averaged 12.6 pixels in size, so the descriptor window averaged about 75 px). The unit-length descriptor moved by 0.076 on average, against 1.004 between unrelated keypoints: 8% of the typical gap. A raw 72x72 pixel patch, about the same window, shifted to zero mean and unit length, moved by 0.180 against 1.389: 13%. A 16x16 patch moves by 24%, so window size matters as well. At equal size the rest of the gap comes from describing gradients pooled into cells, with soft bin edges and a Gaussian weight; we did not measure those parts separately. Lowe cites the same idea in biological vision: complex cells respond to a gradient whose position may shift within a small receptive field.

**Lighting robustness.** The 128-vector is scaled to unit length (divided by its L2 or Euclidean norm, the square root of the sum of its squared entries), which cancels a uniform contrast change. Then every entry is clipped at **0.2** and the vector is renormalized, so a few very strong gradients (from glare or saturation) cannot dominate. The figure walks through this on a simplified 8-number histogram (the real step runs over all 128 entries at once).

**Animation: Normalize, clip at 0.2, renormalize (8-bin toy)**
1. Raw gradient magnitudes summed into 8 orientation bins. One direction (0 deg) dominates with 9.
2. Divide by the vector length to get unit length: the 0 deg bin becomes 0.919. Doubling all gradients (more contrast) would give exactly the same numbers.
3. Clip every entry at 0.2. The dominant 0 deg bin drops from 0.919 to 0.2, the 315 deg bin from 0.306 to 0.2 and the 135 deg bin from 0.204 to 0.2.
4. Renormalize to unit length: [0.533, 0.272, 0.0, 0.533, 0.0, 0.272, 0.0, 0.533]. The descriptor now weights the overall pattern of directions, not one saturated gradient.

> **warn:** The bars in the clipping figure use different scales across scenes (raw counts first, then unit-length values). Compare shapes within a scene, not heights across scenes.

> **key:** A SIFT keypoint carries position, scale and orientation. The descriptor is computed in that local frame, which is why it survives zoom and rotation, and its 128 entries are L2-normalized and clipped for lighting robustness.

**RootSIFT.** A SIFT descriptor is a histogram, and Euclidean distance is a poor way to compare histograms because the largest bins dominate it. Arandjelović and Zisserman (*Three things everyone should know to improve object retrieval*, CVPR 2012, the Conference on Computer Vision and Pattern Recognition) compare them with the **Hellinger kernel** instead, $H(x, y) = \sum_i \sqrt{x_i y_i}$ for L1-normalized histograms (nonnegative entries that sum to 1). No new matcher is needed: L1-normalize each SIFT vector and take the element-wise square root. The result, **RootSIFT**, has unit L2 length, so plain Euclidean distance between RootSIFT vectors is a Hellinger comparison of the originals:

$$
\lVert \sqrt{x} - \sqrt{y} \rVert^2 = \sum_i x_i + \sum_i y_i - 2\sum_i \sqrt{x_i y_i} = 2 - 2H(x, y)
$$
*Smaller Euclidean distance between RootSIFT vectors means larger Hellinger similarity, so nearest neighbors, k-means vocabularies and kd-trees all keep working unchanged, as the paper points out.*

The square root shrinks large bins relative to small ones: the histogram (0.64, 0.16, 0.16, 0.04) becomes (0.8, 0.4, 0.4, 0.2), and the ratio of its largest to smallest bin falls from 16 to 4. In the paper's Oxford 105k retrieval benchmark, RootSIFT raised mean average precision (mAP, a ranking score from 0 to 1) from 0.515 to 0.581 with tf-idf ranking alone, and from 0.581 to 0.642 with spatial re-ranking (lesson 9), at no extra storage. On our 5 synthetic pairs with a perspective warp, rotation and a gamma change, it raised correct matches after a 0.8 ratio test from 2204 to 2232 (precision 0.974 to 0.978): a small gain where plain SIFT already matched nearly everything.

```
import numpy as np, cv2 as cv
sift = cv.SIFT_create()
kp, des = sift.detectAndCompute(gray, None)
des = des / (np.abs(des).sum(axis=1, keepdims=True) + 1e-7)  # L1-normalize
des = np.sqrt(des).astype(np.float32)                        # RootSIFT
# match with cv.BFMatcher(cv.NORM_L2) exactly as before
```
*RootSIFT after OpenCV's SIFT. The rows come out with unit L2 length. SIFT was patented, which long kept it out of main OpenCV; the OpenCV tutorial notes the patent expired in 2020, and cv.SIFT_create() now lives in the main library.*

**Quiz:** Measured at about the same window size, a 1 pixel misregistration moves a SIFT descriptor by 8% of the gap to unrelated keypoints and a raw pixel patch by 13%. What makes the SIFT descriptor more tolerant?
A. Gradients are pooled into cells several samples wide, with soft bin edges and a Gaussian weight, so a 1 px move keeps most mass in the same bins
B. SIFT blurs the image so much that a 1 px shift disappears
C. Normalizing to unit length cancels any shift
D. The orientation step re-centers the keypoint on the true corner

*Answer:* A. Gradients are pooled into cells several samples wide, with soft bin edges and a Gaussian weight, so a 1 px move keeps most mass in the same bins. Each cell pools samples over a region several samples wide, trilinear interpolation shares samples between neighboring bins, and the Gaussian weight downplays the edges where samples enter and leave. Unit length only cancels contrast; orientation only fixes rotation.

**Quiz:** You switch an existing SIFT matching pipeline to RootSIFT. What else has to change in the matching code?
A. The matcher must compute the Hellinger kernel instead of L2
B. The descriptors must be stored as 256 bytes
C. Nothing: Euclidean matching, the ratio test and kd-trees work unchanged on the new vectors
D. The ratio test no longer applies, since RootSIFT distances are not metric

*Answer:* C. Nothing: Euclidean matching, the ratio test and kd-trees work unchanged on the new vectors. Squared Euclidean distance between RootSIFT vectors equals 2 minus 2H, where H is the Hellinger similarity of the original histograms, so all Euclidean machinery still applies. One caveat outside matching: a visual vocabulary trained on SIFT vectors must be rebuilt from RootSIFT vectors.

## Lesson 4: ORB: binary descriptors compared with XOR and popcount

SIFT is accurate but expensive. In the ORB paper (Rublee, Rabaud, Konolige and Bradski, at ICCV 2011, the International Conference on Computer Vision), detecting about 1000 features on 640x480 images took **5228.7 ms** per frame with SIFT, **217.3 ms** with SURF (Speeded-Up Robust Features, a faster SIFT-style detector and descriptor from 2006) and **15.3 ms** with ORB on their test machine. That gap matters for real-time tracking, visual odometry (estimating how a camera moves from its video frames) and phones. A later middle ground is **AKAZE** ([Alcantarilla, Nuevo and Bartoli, BMVC 2013](https://bmva-archive.org.uk/bmvc/2013/Papers/paper0013/paper0013.pdf)): it detects in a *nonlinear* scale space, which blurs small details but keeps object boundaries, unlike SIFT's Gaussian blur, and describes with a binary descriptor (M-LDB, `cv.AKAZE_create()`'s default) matched by Hamming distance; in their timing it cost more than ORB but less than SURF and SIFT.

**Animation: Detect + describe time per frame (ORB paper, 2011)**
1. Times reported in the ORB paper for roughly 1000 features per 640x480 frame, averaged over 24 images, single thread on a 2.8 GHz i7. Absolute numbers are from 2011 hardware and implementations.
2. The ratio is the point: ORB is about an order of magnitude faster than SURF and over two orders of magnitude faster than SIFT in that comparison.

**ORB = oriented FAST + rotated BRIEF.** FAST (Features from Accelerated Segment Test) looks at a ring of 16 pixels around the candidate and calls it a corner if a contiguous arc of the ring is all brighter than the center plus a threshold, or all darker than the center minus it. Detection uses **FAST-9**, where the arc must be at least 9 of the 16 pixels; it needs only comparisons, which is why it is fast. FAST has no cornerness score and fires on edges, so ORB ranks FAST points by the **Harris measure** from lesson 1 and keeps the top N. Scale comes from running this on every level of an **image pyramid**: copies of the image shrunk again and again by a fixed factor (1.2 per level by default in OpenCV), so a large structure becomes small enough for the fixed ring to see.

**The segment test, worked.** Number the 16 ring pixels 1 to 16 clockwise from the top, as Rosten and Drummond do. Center $I_p = 100$, threshold $t = 20$: a ring pixel is brighter if it exceeds 120 and darker if it is below 80. Ring A has pixels 3 to 11 brighter (values 149 to 160), a contiguous arc of 9, so FAST-9 accepts it. Ring B is the same except pixel 7 is 110: the arc breaks into two arcs of 4 and the point is rejected. The original FAST used $n = 12$ because it allows a **high-speed test**: look only at pixels 1, 5, 9 and 13, and unless at least 3 of them are all brighter or all darker, the point cannot be a corner. Rosten and Drummond ([2006](https://www.edwardrosten.com/work/rosten_2006_machine.pdf)) note that this shortcut does not generalize below $n = 12$; their FAST-9 instead uses a decision tree learned from images, which asks about 2.26 questions per pixel on average.

**Animation: FAST segment test on a 16-pixel ring (center 100, t = 20)**
1. Ring A: pixels 3 to 11 exceed 120, nine in a row. FAST-9 needs 9 contiguous brighter (or darker) pixels, so this is a corner candidate.
2. Ring B differs in one pixel: pixel 7 is 110, not brighter than 120. The longest bright arc is now 4, so FAST-9 rejects it. One pixel decides.
3. The n = 12 high-speed test reads pixels 1, 5, 9, 13 of ring A: 102, 160, 151, 104. Only 2 are brighter, so FAST-12 would reject it at once, correctly: its arc is 9, short of 12.

**Orientation by intensity centroid.** ORB computes the patch moments $m_{pq} = \sum x^p y^q I(x,y)$ and the centroid $C = (m_{10}/m_{00},\ m_{01}/m_{00})$. Here $x$ and $y$ are measured from the keypoint, $m_{00}$ is the patch's total brightness and $m_{10}$, $m_{01}$ are brightness-weighted sums of $x$ and $y$, so $C$ is the patch's brightness-weighted center of mass. The angle of the vector from the keypoint center to that centroid, $\theta = \operatorname{atan2}(m_{01}, m_{10})$, is the orientation. No histogram is needed.

**BRIEF descriptor** (Binary Robust Independent Elementary Features). On a smoothed patch, BRIEF runs $n$ binary tests: bit $i$ is 1 if the intensity at point $x_i$ is less than at point $y_i$, else 0. ORB uses $n = 256$ tests on a 31x31 patch, each test comparing 5x5 sub-windows. To make it rotation aware, the test pattern is rotated by the keypoint angle (discretized to 12 degree steps with a lookup table). ORB also learns a set of tests that are uncorrelated and have high variance, called **rBRIEF**. A test whose bit is 1 for about half of all patches has the highest variance and so carries the most information, and uncorrelated tests do not repeat each other, so every one of the 256 bits adds something. ORB picks them with a greedy search over candidate tests on a training set of keypoints.

**rBRIEF's selection, worked.** The original [BRIEF](https://www.cs.ubc.ca/~lowe/525/papers/calonder_eccv10.pdf) (Calonder, Lepetit, Strecha and Fua, ECCV 2010) drew its test pairs at random and found 256 bits, or even 128, often suffice. Steering the pattern by the keypoint angle lowers the variance of the bits, so ORB learned its 256 tests from about 300,000 keypoints and 205,590 candidate tests: sort the candidates by how close their mean is to 0.5, take the first, then walk down the list and keep a test only if its absolute correlation with every test kept so far is at most a threshold, raising the threshold if fewer than 256 survive. A bit with mean $\mu$ has variance $\mu(1 - \mu)$, largest (0.25) at $\mu = 0.5$. Below: 4 candidate tests on 6 training patches, threshold 0.5.

**Animation: Greedy choice of uncorrelated, high-variance tests**
1. Each column is one candidate test run on 6 patches. Means: t1 0.5, t2 0.667, t3 0.833, t4 0.333; variances 0.25, 0.222, 0.139, 0.222. Sorted by distance from 0.5: t1, then t2 and t4 (tied), then t3.
2. Keep t1 (mean exactly 0.5). Next is t2, but its correlation with t1 is 0.707: on 5 of 6 patches it gives the same bit, so it adds little. Above 0.5, discarded.
3. t4 has correlation 0 with t1: it splits the patches in a different way. Kept.
4. t3 has correlation -0.447 with t1 but -0.632 with t4; the absolute value is above 0.5, so it goes. Result: t1 and t4, two bits that each carry new information.

Comparing two binary descriptors uses the **Hamming distance**: the number of bit positions where they differ. In hardware this is one XOR followed by a population count (popcount: counting the 1 bits), far cheaper than 128 float subtractions and squares. Below are two toy 16-bit descriptors (real ORB descriptors have 256 bits, stored as 32 bytes).

**Animation: Hamming distance between two 16-bit BRIEF descriptors**
1. Each bit records one intensity comparison inside the patch. Query A comes from image 1; the candidate comes from image 2.
2. XOR the two strings: a 1 marks every test where the two patches disagree. Here the candidate is B, a true match.
3. Popcount of the XOR = 4. Hamming distance 4 out of 16: the patches agree on 12 of the 16 tests.
4. Swap in candidate C, an unrelated patch. XOR has 10 ones, so its Hamming distance is 10. Unrelated binary descriptors tend to differ in about half their bits.

```
a = 0b1011001110001101
b = 0b1001011110101001
c = 0b1100101011010110
print(bin(a ^ b).count('1'))  # 4
print(bin(a ^ c).count('1'))  # 10
```
*Hamming distance is XOR plus popcount.*

> **warn:** Never match binary descriptors with Euclidean (L2) distance on their byte values. A byte of 10000000 and one of 01111111 are 1 apart as numbers but differ in all 8 bits. OpenCV's matching tutorial says to give its brute-force matcher `cv.BFMatcher` (it compares every pair; lesson 5) `cv.NORM_HAMMING` for ORB, BRIEF and BRISK (Binary Robust Invariant Scalable Keypoints, another binary descriptor), and `cv.NORM_L2` (the default) for SIFT.

In OpenCV ([features2d.hpp](https://github.com/opencv/opencv/blob/4.x/modules/features2d/include/opencv2/features2d.hpp)), `cv.ORB_create()` defaults to `nfeatures=500`, `scaleFactor=1.2`, `nlevels=8`, `patchSize=31`, `fastThreshold=20` and `WTA_K=2` (WTA stands for winner takes all; with 2, each descriptor element compares 2 points). With `WTA_K` of 3 or 4, each element compares 3 or 4 points and stores the index of the brightest, which takes 2 bits, so the tutorial says to match with `cv.NORM_HAMMING2` instead, a Hamming distance that counts differing 2-bit pairs.

> **key:** Float descriptors (SIFT) are compared with L2 distance; binary descriptors (ORB) with Hamming distance. Binary descriptors trade some distinctiveness for much cheaper extraction, storage and comparison.

**Quiz:** You switch a working SIFT pipeline to ORB but leave `cv.BFMatcher()` with its default arguments. What is the most likely result?
A. It works the same, since all descriptors are vectors
B. Matches are much worse, because the default L2 norm treats bit strings as numbers
C. It throws an error because ORB has no descriptors
D. It becomes faster and more accurate

*Answer:* B. Matches are much worse, because the default L2 norm treats bit strings as numbers. BFMatcher defaults to NORM_L2, which is right for SIFT. ORB descriptors are packed bits, and L2 on the byte values does not measure how many tests disagree. Pass cv.NORM_HAMMING.

**Quiz:** Why does ORB rank FAST keypoints by the Harris measure?
A. FAST has no cornerness score and responds strongly along edges, so Harris picks the most corner-like points
B. Harris makes the detector scale invariant
C. Harris computes the orientation
D. Harris is needed to compute the Hamming distance

*Answer:* A. FAST has no cornerness score and responds strongly along edges, so Harris picks the most corner-like points. The ORB paper says FAST produces no cornerness measure and has large responses along edges. Ordering by the Harris response and keeping the top N removes edge-like points. Scale comes from the pyramid and orientation from the intensity centroid.

**Quiz:** A ring has its brighter pixels at positions 12, 13, 14, 15, 16, 1, 2, 3, 4 and 5, and the rest are close to the center value. Does FAST-9 accept the point?
A. No: no 9 consecutive positions among 1 to 16 are brighter
B. Yes: the ring wraps around, so 12 through 16 and 1 through 5 form one arc of 10
C. No: the high-speed test on 1, 5, 9, 13 finds only 3 brighter pixels
D. Only after the Harris measure confirms it

*Answer:* B. Yes: the ring wraps around, so 12 through 16 and 1 through 5 form one arc of 10. The 16 pixels form a circle, so the arc continues from 16 to 1: ten contiguous brighter pixels, at least 9, so it passes. The high-speed test (pixels 1, 5 and 13 brighter, 3 of 4) would pass it too. Harris only ranks the FAST points afterwards.

## Lesson 5: Matching descriptors and Lowe's ratio test

Matching is nearest-neighbor search: for each descriptor in image A, find the descriptor in image B with the smallest distance (L2 for SIFT, Hamming for ORB). The simplest version, **brute force**, compares every pair. It is exact and fine for a few thousand features per image; with large databases, approximate search such as FLANN (Fast Library for Approximate Nearest Neighbors, which builds search trees over the descriptors) is faster; it usually, but not always, returns the true nearest neighbor.

The trouble is that every keypoint gets a nearest neighbor, even keypoints that have no true partner (background clutter, parts not visible in the other image). Wrong matches like these are called **outliers**; correct ones are **inliers**. A natural fix is a global threshold on distance, but Lowe reports this does not perform well, because some descriptors are much more distinctive than others: a good distance for one keypoint is a bad one for another.

Lowe's fix is the **ratio test**: compare the distance to the closest neighbor $d_1$ with the distance to the second-closest $d_2$, and accept only if the closest is clearly better. Finding $d_2$ needs the two nearest neighbors of each query, a k-nearest-neighbor search with k = 2 (here k simply counts neighbors).

$$
\text{accept match if } \frac{d_1}{d_2} < \tau, \qquad \tau = 0.8 \text{ in Lowe (2004)}
$$
*For a correct match the true partner is much closer than anything else. For a wrong match many other descriptors sit at similar distances, so the ratio is near 1.*

Lowe measured this on a database of 40,000 keypoints: rejecting matches with a ratio above 0.8 **eliminated 90% of false matches while discarding less than 5% of correct ones**. Note that the OpenCV tutorials use stricter values, 0.75 in the matching tutorial and 0.7 in the homography tutorial. The threshold is a tradeoff, not a constant of nature.

**Predict:** Five query keypoints have (d1, d2) of (120, 300), (210, 240), (95, 105), (150, 400) and (180, 230). Match m2 has the smallest d1 of all. Does it survive a 0.8 ratio test?

*Answer:* **No.** Its ratio is 95/105 = 0.9. The smallest absolute distance means nothing if a second descriptor is almost as close: the match is ambiguous, perhaps a repeated texture like a window on a building facade. Meanwhile m3 with d1 = 150 passes easily, at 150/400 = 0.38.

**Animation: Ratio test on five candidate matches**
1. Each query keypoint has its best and second-best neighbor distance from a k = 2 nearest-neighbor search. A plain nearest-neighbor matcher would keep all five.
2. Compute the ratio of best to second best for each match.
3. Lowe's threshold 0.8: m0, m3 and m4 pass. m1 (0.88) and m2 (0.9) are ambiguous and dropped, even though m2 has the smallest d1.
4. The OpenCV tutorial's 0.75: m4 (0.78) is now rejected too. Stricter thresholds give fewer, cleaner matches; looser ones keep more correct matches and more outliers.

```
import cv2 as cv
sift = cv.SIFT_create()
kp1, des1 = sift.detectAndCompute(img1, None)
kp2, des2 = sift.detectAndCompute(img2, None)
bf = cv.BFMatcher()                  # NORM_L2 by default
pairs = bf.knnMatch(des1, des2, k=2)  # best and second best
good = [m for m, n in pairs if m.distance < 0.75 * n.distance]
```
*The ratio test as in the OpenCV matching tutorial (img1 and img2 are grayscale images).*

An alternative is **cross-checking**: keep pair (i, j) only if j is i's best match in B *and* i is j's best match in A. In OpenCV this is `cv.BFMatcher(normType, crossCheck=True)`, and the tutorial describes it as a good alternative to the ratio test. Both are cheap filters; neither knows anything about geometry, so some outliers always survive.

**Approximate search in practice.** Exact search in 128 dimensions is hard to beat: Lowe notes that kd-trees give no speedup over exhaustive search beyond about 10 dimensions, so SIFT used Best-Bin-First, a kd-tree search that visits bins in order of distance and stops after 200 candidates. For 100,000 keypoints that was about 100 times faster than exact search and lost under 5% of correct matches. OpenCV's FLANN matcher offers a kd-tree index for float descriptors (`algorithm=1, trees=5` in the tutorial) and locality-sensitive hashing for binary ones (`algorithm=6, table_number=6, key_size=12, multi_probe_level=1`); `checks` sets how many leaves to visit. On one of our synthetic pairs with about 1000 features each, FLANN agreed with brute force on the nearest neighbor for 88% of SIFT and 83% of ORB queries, and was slower at that size (one run, index building included: 7.8 ms against 0.7 ms for SIFT). Approximate indexes pay off on large databases; study-vector-search-and-ann-hnsw covers them.

**Measured: precision against the ratio threshold.** Three synthetic pairs (perspective warp, 30 degree rotation, 0.8x zoom, blur, noise and a gamma change), 1000 SIFT features per image, and ground truth from the known warp (a homography, the 3x3 mapping of lesson 6): a match is correct if it lands within 3 pixels. With no filter, 1305 of 3001 nearest-neighbor matches are correct (precision 0.435). The **mutual nearest neighbor** check (the cross-check above) alone raises precision to 0.862 and keeps 1270 correct. The ratio test at 0.8 gives 0.971 with 1188 correct, and adding the mutual check on top gives 0.987 with 1182. ORB followed the same trend at lower precision: 0.392 with no filter, 0.899 at 0.8. Learned matchers (lesson 8) replace both filters.

**Animation: SIFT matches: precision and correct count vs ratio threshold**
1. Precision with the ratio test alone: 0.997, 0.995, 0.971, 0.824 and 0.435. Above 0.8 the outliers flood in.
2. Correct matches kept (a different scale): 956, 1090, 1188, 1247, 1305. Tightening from 0.8 to 0.6 loses 232 correct matches to remove 32 wrong ones.
3. Precision with ratio test plus mutual check: 0.997, 0.996, 0.987, 0.943, 0.862. The mutual check helps most where the ratio test is loose.

> **key:** Judge a match by how much better it is than the runner-up, not by its absolute distance. The ratio d1/d2 adapts to how distinctive each descriptor is.

> **warn:** The ratio test needs at least two neighbors, so use `knnMatch(..., k=2)`. A matcher created with `crossCheck=True` is meant for `match()`, which returns one best match per descriptor.

**Quiz:** A brick wall has hundreds of nearly identical corners. Your matcher returns many matches with small d1 but ratio near 0.95. What should you conclude?
A. They are ambiguous: the repeated texture gives several near-equal neighbors, so most should be rejected
B. These are the most reliable matches because d1 is small
C. The ratio threshold should be raised to 1.0 for walls
D. Switch from L2 to Hamming distance to fix it

*Answer:* A. They are ambiguous: the repeated texture gives several near-equal neighbors, so most should be rejected. A ratio near 1 means the second-best neighbor is almost as close as the best, so the descriptor cannot tell which brick is which. That is exactly the ambiguity the ratio test exists to remove. Changing the distance metric does not fix repetition.

**Quiz:** You lower the ratio threshold from 0.8 to 0.6. What happens?
A. More matches survive and the outlier fraction rises
B. Nothing, since the ratio is scale-free
C. Every correct match is kept and only outliers are removed
D. Fewer matches survive and the surviving set has a lower outlier fraction

*Answer:* D. Fewer matches survive and the surviving set has a lower outlier fraction. A lower threshold demands a clearer winner, so fewer matches pass. Those that pass are less likely to be wrong, but some correct matches are lost too. Lowe's 0.8 removed 90% of false matches while losing under 5% of correct ones on the test data.

**Quiz:** Your app matches about 800 ORB descriptors per image pair. A colleague proposes FLANN with LSH to speed matching up. What is the best response?
A. Agree: approximate search is always faster than brute force
B. Disagree: LSH cannot index binary descriptors
C. Measure first: at this size brute-force Hamming matching is already about a millisecond and exact, and FLANN may be slower and miss neighbors
D. Agree, but switch to NORM_L2 so FLANN can build kd-trees

*Answer:* C. Measure first: at this size brute-force Hamming matching is already about a millisecond and exact, and FLANN may be slower and miss neighbors. In our run with about 1000 features, brute force took 0.8 ms for ORB and FLANN 1.5 ms while agreeing on 83% of nearest neighbors. Approximate indexes win when one image is matched against a large database, not for two images.

## Lesson 6: RANSAC: keeping only matches that agree on one homography

After the ratio test you still have outliers. The final filter is geometry. When the scene is planar (a book cover, a poster, a facade) or the camera only rotates (panoramas), every true match obeys the same **homography**: a 3x3 matrix $H$ that maps a point in image A to its partner in image B in homogeneous coordinates (append a 1 to the point, multiply by $H$, then divide by the third entry to get pixel coordinates back).

$$
s \begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} = H \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}, \qquad H = \begin{bmatrix} h_{11} & h_{12} & h_{13} \\ h_{21} & h_{22} & h_{23} \\ h_{31} & h_{32} & h_{33} \end{bmatrix}
$$
*The s on the left is a scale factor that the divide removes (not the sample size s used later). H is defined only up to scale (OpenCV normalizes h33 = 1), so it has 8 unknowns. Each correspondence gives 2 equations, so 4 correspondences determine H.*

Why only up to scale? Multiply every entry of $H$ by the same nonzero number and all three outputs grow by that number, which the divide by the third entry cancels, so $H$ and $2H$ send every point to the same pixel. Fixing one entry removes that freedom: 9 entries minus 1 leaves 8 unknowns, and each match supplies 2 equations, one for $x'$ and one for $y'$.

Fitting $H$ to all matches with least squares fails: one wildly wrong match can drag the solution far away. **RANSAC** (Random Sample Consensus, Fischler and Bolles, 1981) flips the approach. Instead of using all data and hoping errors average out, it fits a model to the *smallest* possible random subset and checks how many other points agree. A match is an **inlier** of a candidate $H$ when its **reprojection error**, the distance in pixels between where $H$ sends the point from image A and where its matched point really is in image B, is below a threshold.

**Animation: One RANSAC iteration for a homography**
1. Draw 4 matches at random. If any of them is an outlier, the H they produce is garbage, but we cannot tell yet.
2. Solve H exactly from those 4 pairs (the direct linear transform, derived in the follow-on course image-alignment-change-detection, lesson 2), then project every match through it. Matches within the threshold (OpenCV default 3 px) are inliers.
3. Keep the hypothesis with the largest consensus set and repeat. An all-inlier sample produces a model that many other matches agree with.
4. After enough iterations, refit H on the winning inliers. OpenCV's findHomography then refines it further with Levenberg-Marquardt (a standard iterative solver for nonlinear least squares) to reduce reprojection error.

**How many iterations?** Let $w$ be the inlier ratio, $s$ the sample size (4 for a homography) and $p$ the desired probability that at least one sample is all inliers. One sample is clean with probability $w^s$, so all $N$ samples fail with probability $(1 - w^s)^N$. Setting that equal to $1 - p$ gives the formula from Fischler and Bolles:

$$
N = \frac{\log(1 - p)}{\log(1 - w^s)}
$$
*Fischler and Bolles' own example: w = 0.5, n = 4 (their name for s) and 90% assurance gives log(0.1)/log(15/16) = 35.7 trials.*

Worked numbers for $p = 0.99$ and $s = 4$. With half the matches correct, $w^4 = 0.0625$ and $N = \log(0.01)/\log(0.9375) = 71.36$, so **72 iterations**. With 30% inliers, $w^4 = 0.0081$ and $N = \log(0.01)/\log(0.9919) = 566.23$, so **567 iterations**. Dropping the inlier ratio from 0.5 to 0.3 multiplies the work by almost 8. Why does the cost track $1/w^s$? When $w^s$ is small, $\ln(1 - w^s)$ is close to $-w^s$ (this needs the natural log, but $N$ is a ratio of two logs, so any base gives the same $N$), so $N$ is about $-\ln(1-p)$ divided by $w^s$. For $p = 0.99$, $-\ln(0.01) = 4.6$, so $N \approx 4.6/w^s$, and at $w = 0.5$ it gives $4.6 \times 16 = 73.7$, close to the exact 71.36.

**Checking the formula by simulation.** We generated 200 synthetic matches through a known homography (inliers with 1 pixel of Gaussian noise, outliers uniform over a 640x480 image) and drew random 4-samples until one was all inliers, 4000 times per inlier ratio. The mean number of draws was 16.2 at $w = 0.5$ ($1/w^4 = 16$), 131.8 at $w = 0.3$ (123.5) and 701.7 at $w = 0.2$ (625). The gap is real: with 60 inliers among 200 matches, a sample of 4 *different* matches is clean with probability $\binom{60}{4}/\binom{200}{4} = 0.0075$, a little below $0.3^4 = 0.0081$, for a mean of 132.7 draws. Runs of exactly $N = 72$ draws at $w = 0.5$ contained a clean sample 99.0% of the time, as $p = 0.99$ promises.

**Adaptive termination.** Nobody knows $w$ in advance, so implementations estimate it as they go. OpenCV's RANSAC loop ([ptsetreg.cpp](https://github.com/opencv/opencv/blob/4.x/modules/calib3d/src/ptsetreg.cpp)) starts with $N$ equal to `maxIters` (2000 by default in `findHomography`, per [calib3d.hpp](https://github.com/opencv/opencv/blob/4.x/modules/calib3d/include/opencv2/calib3d.hpp)) and, whenever a hypothesis beats the best inlier count so far, recomputes $N$ from the formula with $w$ = best count / number of matches, never letting it grow. In one run of our from-scratch version at $w = 0.5$ (100 true inliers of 200), the best count jumped to 63 at iteration 86, cutting $N$ from 2000 to 466, then to 68 at iteration 123, cutting it to 343, where the loop stopped. Notice 63 and 68, not 100, although both came from all-inlier samples: the next lesson explains why.

**Animation: One adaptive RANSAC run (w = 0.5, 200 matches)**
1. Best inlier count at the start and after three new bests: 0, 15, 63, 68 (of 100 true inliers); smaller bests of 4, 6 and 8 came at iterations 1, 2 and 34. Clean samples at 34 and 57 gave poor models because 4 noisy points can pin H down badly.
2. Iteration budget N: 2000, 2000, 466, 343. Each new best raises the estimated w and shrinks N; the run ended at iteration 343 with 68 inliers.

**A preview beyond planes.** Different models need different sample sizes. A **similarity transform** (rotation, uniform scale and translation: 4 unknowns) needs 2 matches, and an **affine transform** (6 unknowns; it adds shear and uneven scaling) needs 3. For a general 3D scene seen from two positions, matches obey the **fundamental matrix** $F$, a 3x3 matrix with $x'^T F x = 0$: a point in image A does not fix one partner pixel, only a line in image B (the epipolar line) on which the partner must lie. The **essential matrix** is the same constraint when the cameras are calibrated (focal length and image center known). $F$ is defined up to scale and each match gives one linear equation, so the classic **8-point algorithm** needs 8 matches; inside RANSAC, minimal solvers sample fewer: 7 matches for $F$ and 5 for the essential matrix.

**Animation: RANSAC iterations needed vs inlier ratio**
1. p = 0.99, s = 4: 72 iterations at w = 0.5 and 567 at w = 0.3 (computed 71.36 and 566.23, rounded up). The y axis is logarithmic.
2. OpenCV's findHomography defaults to confidence 0.995: that needs 83 at w = 0.5 and 652 at w = 0.3. At w = 0.2 it needs 3309, above the default cap of 2000 iterations.
3. Sample size matters most: models that need 8 points (for example the linear 8-point fit for the fundamental matrix; RANSAC for F samples 7) blow up at low inlier ratios. This is why minimal samples and a good ratio test pay off.
4. With s = 2 (say, a similarity transform from 2 matches) the curve is far flatter. Fewer points per hypothesis means a clean sample is much easier to draw.

**Predict:** Your ratio test is too loose and the inlier ratio falls from 0.5 to 0.25. Roughly how much more RANSAC work is needed at p = 0.99 and s = 4?

*Answer:* About **16x**: 1177 iterations instead of 72. Because the clean-sample probability is $w^4$, halving $w$ divides it by 16, and the iteration count grows about as fast. A good ratio test is cheap insurance for RANSAC.

```
import numpy as np, cv2 as cv
src = np.float32([kp1[m.queryIdx].pt for m in good]).reshape(-1, 1, 2)
dst = np.float32([kp2[m.trainIdx].pt for m in good]).reshape(-1, 1, 2)
H, mask = cv.findHomography(src, dst, cv.RANSAC, 5.0)
inliers = int(mask.sum())   # mask marks inliers with 1
```
*From the OpenCV homography tutorial, which uses a 5.0 px reprojection threshold and requires at least 10 good matches first.*

```
import numpy as np
def norm(p):                       # Hartley normalization (image-alignment lesson 2)
    c = p.mean(0); s = np.sqrt(2) / np.linalg.norm(p - c, axis=1).mean()
    return (p - c) * s, np.array([[s, 0, -s*c[0]], [0, s, -s*c[1]], [0, 0, 1]])
def dlt(a, b):                     # normalized DLT from >= 4 pairs
    (a, Ta), (b, Tb) = norm(a), norm(b)
    A = [r for (x, y), (u, v) in zip(a, b) for r in
         ([-x, -y, -1, 0, 0, 0, u*x, u*y, u], [0, 0, 0, -x, -y, -1, v*x, v*y, v])]
    H = np.linalg.inv(Tb) @ np.linalg.svd(np.array(A))[2][-1].reshape(3, 3) @ Ta
    return H / H[2, 2]
def err(H, a, b):
    p = np.c_[a, np.ones(len(a))] @ H.T
    return np.linalg.norm(p[:, :2] / p[:, 2:] - b, axis=1)
def ransac(a, b, thr=3.0, p=0.99, cap=2000, rng=np.random.default_rng(0)):
    best, N, it = np.zeros(len(a), bool), cap, 0
    while it < N:
        it += 1
        i = rng.choice(len(a), 4, replace=False)
        inl = err(dlt(a[i], b[i]), a, b) < thr
        if inl.sum() > best.sum():
            best, w = inl, inl.mean()
            N = min(N, int(np.ceil(np.log(1 - p) / np.log(1 - w**4))) if w < 1 else 1)
    return dlt(a[best], b[best]), best, it      # refit on all inliers
```
*RANSAC from scratch with adaptive termination (no degeneracy check; next lesson). On 200 synthetic matches with w = 0.3, one run stopped after 1386 iterations with 48 of the 60 true inliers and a mean corner error of 1.16 px.*

> **key:** RANSAC finds the model that the most matches agree on by fitting minimal random samples. The cost grows as $1/w^s$, so cleaner matches (a good ratio test) and smaller samples make it dramatically cheaper.

> **warn:** A homography is only correct for planar scenes or pure camera rotation. For a general 3D scene seen from two positions, matches satisfy a fundamental or essential matrix instead, and forcing a homography will reject many correct matches.

**Quiz:** Inlier ratio is 0.5 and you need 99% confidence. How many RANSAC iterations does a homography (s = 4) need?
A. 4
B. 16
C. 72
D. 567

*Answer:* C. 72. N = log(0.01)/log(1 - 0.5^4) = log(0.01)/log(0.9375) = 71.36, rounded up to 72. 16 is 1/w^4, the expected number of draws to see the first clean sample, which is not enough for 99% confidence. 567 is the answer for w = 0.3.

**Quiz:** findHomography returns an H that maps the book cover to the wrong place, with only 6 inliers out of 300 matches. What is the most likely cause?
A. The inlier ratio is so low that 2000 iterations never drew a clean sample, often because matching was too loose or the object is absent
B. The reprojection threshold is too large
C. RANSAC always fails for homographies
D. The homography needs 8 points, not 4

*Answer:* A. The inlier ratio is so low that 2000 iterations never drew a clean sample, often because matching was too loose or the object is absent. With 2% inliers, a clean 4-point sample has probability 0.02^4 = 1.6e-7 per draw, so 2000 iterations almost never find one, and the best random model wins with a handful of accidental inliers. Tighten the ratio test, check the object is visible, or require a minimum inlier count before trusting H.

**Quiz:** You need to align two photos of a 3D room taken from different positions, not just rotated. Which model should RANSAC estimate?
A. A homography, because it handles any two images
B. No model: the ratio test alone is enough
C. An affine transform from 3 points, since it is the minimal sample
D. A fundamental or essential matrix, because depth differences break the single-plane assumption

*Answer:* D. A fundamental or essential matrix, because depth differences break the single-plane assumption. A homography relates two views only for a plane or a camera rotating about its center. With translation and depth variation, corresponding points obey epipolar geometry, captured by the fundamental (or, with calibration, essential) matrix. RANSAC still applies, with a different minimal sample.

## Lesson 7: Better RANSAC: PROSAC, local optimization, MAGSAC++ and USAC

Plain RANSAC makes four simplifying choices. It samples matches uniformly, it trusts the model fitted to a minimal sample, it scores a model by counting inliers under a hard threshold, and it does not look at what a sample is made of. Each choice has a well-known fix, and OpenCV now ships them together in a framework called **USAC** (integrated in 2020 from a Google Summer of Code project, per its tutorial). This lesson takes the fixes one at a time, then measures them.

**Local optimization (LO-RANSAC).** Chum, Matas and Kittler (2003) observed that RANSAC draws many more samples than the formula predicts, because it assumes a model fitted to an all-inlier sample agrees with all inliers. With noise it does not: 4 noisy points close together give a slightly wrong $H$, and slightly wrong loses inliers at a 3 pixel threshold, exactly the 63 and 68 of 100 in the previous lesson. Their fix: whenever a new best model appears, refit it on its inliers with a non-minimal method (least squares on all of them, or an inner RANSAC on samples of up to 12 inliers for a homography), repeating while the set grows. It runs rarely, at most about $\log k$ times in $k$ samples, and they report a two to threefold speedup with 10 to 20% more inliers.

**Measured.** Our from-scratch RANSAC on 40 synthetic problems per setting (200 matches, 1 pixel noise, threshold 3 px, $p = 0.99$, adaptive termination), every variant ending with the same final refit on its inliers, as in the previous lesson's code. The corner error is the mean distance between where the estimated and the true $H$ send the four image corners. At $w = 0.3$, plain RANSAC ends with 58.8 of the 60 true inliers on average and a median corner error of 0.92 px, after 1209 iterations. With local optimization (refit on the inliers up to 5 times whenever a new best appears) it ends with 59.4 inliers and 0.66 px, and stops after 597 iterations, because a better model counts more inliers and the adaptive $N$ shrinks. Before the final refit the gap is far larger (51.9 against 59.4 inliers, 2.74 against 0.91 px): a minimal-sample model alone is poor. At $w = 0.5$: 98.5 against 99.0 inliers, 0.76 against 0.51 px, 162 against 76 iterations.

**Animation: RANSAC, MSAC and LO-RANSAC, each with a final refit (w = 0.3)**
1. Mean inliers after the same final refit, of 60 true: 58.8, 58.7 and 59.4. The refit rescues most inliers for every variant; before the final refit the models had 51.9, 51.8 and 59.4.
2. Median corner error after the final refit: 0.92, 0.92 and 0.66 px. LO's refits during the search leave a better model to polish, so it ends more accurate.
3. Mean iterations before adaptive termination: 1209, 1209 and 597. LO's better models count more inliers, raising the estimate of w and cutting N: this is where LO pays for itself.

**Better scores: MSAC and MAGSAC++.** Counting inliers ignores how well they fit: a point 0.1 px off and one 2.9 px off count the same. **MSAC** (Torr and Zisserman, [2000](https://www.robots.ox.ac.uk/~vgg/publications/2000/Torr00/torr00.pdf)) scores each point by its squared residual, truncated at the threshold, and keeps the model with the lowest total: outliers still pay a fixed penalty while inliers are ranked by fit. On our synthetic problems MSAC alone changed almost nothing (58.7 inliers and 0.92 px after the final refit, against 58.8 and 0.92 for RANSAC). **MAGSAC++** (Barath, Noskova, Ivashechkin and Matas, CVPR 2020) goes further: it needs no hard inlier decision, marginalizes over noise levels up to a maximum $\sigma$, gives each point a weight for how likely it is an inlier, and refits by iteratively reweighted least squares, so the result depends much less on the threshold. OpenCV's USAC tutorial still advises passing an approximate threshold, because termination counts the points under it.

$$
\text{RANSAC cost: } \sum_i [\,e_i \ge T\,], \qquad \text{MSAC cost: } \sum_i \min(e_i^2,\ T^2)
$$
*e_i is a match's reprojection error and T the threshold. RANSAC adds 1 per outlier and 0 per inlier (lower is better, the same as counting inliers); MSAC also charges each inlier its squared error.*

**Better sampling: PROSAC.** Matches are not equally trustworthy: one with ratio $d_1/d_2 = 0.3$ is far more likely correct than one at 0.79. PROSAC (Chum and Matas, CVPR 2005) sorts matches by such a quality score and draws samples from a small set of the best-ranked first, growing the set progressively; in the worst case it converges to RANSAC, and its authors report it is often much faster, up to more than a hundred times. Toy numbers: 100 matches with 50 inliers ($w = 0.5$, 72 iterations at $p = 0.99$). If the best-ranked half holds 40 of the inliers, sampling only from that half sees $w = 0.8$: it needs 9 iterations, and the expected wait for a clean sample drops from 16 draws to 2.4.

**Degenerate samples and fast rejection.** Some samples cannot define a unique model: if 3 of a homography's 4 points are collinear, $H$ is not determined. USAC's homography check rejects a sample when any 3 of its points lie on a line, and checks that the points sit on the same side of every line through two others (a sample that flips this implies a reflection). For the fundamental matrix, DEGENSAC catches samples with 5 or more points on one dominant plane. Scoring every hypothesis against all $n$ matches is the inner cost, so USAC also uses **SPRT** (a sequential probability ratio test): it checks points in random order and abandons a hypothesis as soon as it is statistically clearly bad.

**Animation: One USAC iteration, with the improvements in place**
1. A sample is drawn, uniformly or from the best-ranked matches first (PROSAC), and rejected at once if it is degenerate. Rejecting before solving is cheap.
2. The minimal solver fits H, and SPRT tests it on randomly ordered points, abandoning it as soon as the evidence says bad. Most hypotheses die here after a few points.
3. Survivors are scored with a truncated or marginalized residual. A new best model triggers local optimization, which refits it on its inliers.
4. The better inlier count updates N. When N is reached, the best model is polished by a non-minimal fit on all its inliers, as every USAC flag does.

**The OpenCV flags** (from the USAC tutorial), passed as the method of `findHomography` and related functions:

- `cv.USAC_DEFAULT`: LO-RANSAC.
- `cv.USAC_FAST`: LO-RANSAC with fewer local-optimization iterations, to terminate earlier.
- `cv.USAC_ACCURATE`: GC-RANSAC, whose local optimization uses the spatial coherence of nearby points (more precise, slower).
- `cv.USAC_PROSAC`: PROSAC sampling; the points must be sorted best first.
- `cv.USAC_MAGSAC`: MAGSAC++.
- `cv.USAC_PARALLEL`: LO-RANSAC with several RANSACs running in parallel.
- Outside USAC, the older `cv.RHO` is a PROSAC-based estimator.

Every flag uses SPRT verification and ends with a non-minimal polish on all inliers. In UsacParams, local optimization defaults to 10 iterations on samples of at most 14 points; the flags set their own values.

```
import numpy as np, cv2 as cv
pairs = cv.BFMatcher().knnMatch(des1, des2, k=2)
good = sorted([(m.distance / n.distance, m) for m, n in pairs
               if m.distance < 0.8 * n.distance], key=lambda t: t[0])  # best first
src = np.float32([kp1[m.queryIdx].pt for _, m in good]).reshape(-1, 1, 2)
dst = np.float32([kp2[m.trainIdx].pt for _, m in good]).reshape(-1, 1, 2)
H, mask = cv.findHomography(src, dst, cv.USAC_MAGSAC, 3.0)    # was cv.RANSAC
H2, mask2 = cv.findHomography(src, dst, cv.USAC_PROSAC, 3.0)  # uses the sorted order
```
*Swapping cv.RANSAC for a USAC flag is a one-word change. Sorting by the ratio d1/d2 costs nothing and is required for USAC_PROSAC (the tutorial suggests exactly this ratio as the quality score).*

**Measured on synthetic pairs.** Five pairs (strong perspective, 40 degree rotation, 0.7x zoom, blur, noise, darker gamma), 2000 SIFT features per image and no ratio test, so only 11 to 14% of the 2000 matches were correct. Every method got the same matches, sorted by ratio, with `maxIters=20000` and `confidence=0.999`, and all found the right homography on every pair. At 2 px, RANSAC and the LO-based flags had median corner errors of 0.37 to 0.41 px against 0.53 for MAGSAC++. At 15 px the hard-threshold methods degrade (RANSAC 1.17, USAC_DEFAULT 1.53, USAC_PROSAC 1.50, USAC_ACCURATE 0.88) while MAGSAC++ stays at 0.57. `cv.RANSAC` took about 700 ms for the five pairs against 9.5 to 17 ms for USAC (one run each, 2 threads): it ran to its 20000 cap scoring all 2000 matches each time (its time grows with the cap; USAC's barely does), while USAC stops sooner and drops bad hypotheses early with SPRT. With the defaults (2000 iterations, 0.995) only USAC_PROSAC found all five: RANSAC and USAC_DEFAULT missed some, MAGSAC++ most.

**Animation: OpenCV robust estimators: median corner error vs threshold**
1. Threshold 2 px: 0.39, 0.41, 0.37, 0.37 and 0.53 px. With a tight, well-chosen threshold the hard-threshold methods are slightly more accurate here.
2. Threshold 6 px: 0.39, 0.40, 0.44, 0.38 and 0.56 px. Still fine for everyone.
3. Threshold 15 px: 1.17, 1.53, 0.88, 1.50 and 0.57 px. A loose threshold lets near-misses vote as inliers; MAGSAC++ weights them down and barely moves.

**Animation: OpenCV robust estimators: run time**
1. Time for the five pairs at 6 px, one run: 710, 17.1, 15.8, 12.1 and 9.5 ms. The USAC flags reach the same answer about 40 to 75 times faster.

> **key:** Use a USAC flag instead of cv.RANSAC. Sort matches by ratio and use USAC_PROSAC when that ratio predicts correctness; use USAC_MAGSAC when you cannot pick the noise threshold, and give it enough iterations (at the defaults it failed most of our hard low-inlier pairs). Tune the threshold on held-out pairs: the Image Matching benchmark (Jin et al.) found OpenCV's recommended 0.99 confidence and 3 px threshold cost 29.3% relative pose accuracy on its validation set. Research toolkits such as hloc and Glue Factory call robust estimators from PoseLib or pycolmap (COLMAP's Python bindings) for the same job.

> **warn:** USAC_PROSAC assumes the matches arrive sorted best first. Feed it unsorted matches and the benefit disappears: PROSAC's authors found it performs like RANSAC on randomly ordered correspondences.

**Quiz:** Your matches come with a ratio-test score that predicts well which matches are correct. Which change to the robust estimator uses that information directly?
A. MSAC scoring
B. Local optimization
C. A larger threshold
D. PROSAC sampling from the best-ranked matches first

*Answer:* D. PROSAC sampling from the best-ranked matches first. PROSAC exploits the ordering by quality: early samples come from the top-ranked matches, where the inlier ratio is high, so a clean sample appears much sooner. MSAC and LO improve scoring and refinement and ignore match quality.

**Quiz:** Why does plain RANSAC typically run longer than N = log(1 - p) / log(1 - w^s) predicts?
A. The random number generator repeats samples
B. A model fitted to a clean minimal sample is perturbed by noise and misses some inliers, so w is underestimated and good models are not recognized
C. The formula assumes an infinite number of matches
D. Degenerate samples crash the solver

*Answer:* B. A model fitted to a clean minimal sample is perturbed by noise and misses some inliers, so w is underestimated and good models are not recognized. That is Chum, Matas and Kittler's observation: noise in 4 points gives a slightly wrong H, which collects fewer inliers than the true model. LO-RANSAC refits on the inliers so a clean sample's model becomes near optimal, restoring agreement with the formula. Finite sampling without replacement changes the numbers only slightly.

**Quiz:** You are building a pipeline for photos from many unknown phone cameras, and you cannot pick one reprojection threshold that suits them all. Which flag fits best?
A. cv.USAC_MAGSAC
B. cv.USAC_FAST
C. cv.LMEDS
D. cv.RANSAC with threshold 1 px

*Answer:* A. cv.USAC_MAGSAC. MAGSAC++ marginalizes over a range of noise levels and weights points by how likely they are inliers, so it depends much less on the threshold, as the 15 px measurement shows. Give it an approximate threshold anyway, since termination uses it. LMeDS (least median of squares) needs more than half the matches to be inliers.

**Quiz:** Recall from lessons 5 and 6: why does tightening the ratio test usually make RANSAC cheaper?
A. It cuts the sample size s from 4 matches to 2
B. It raises the inlier ratio w, and N grows like 1 / w^s
C. It lets RANSAC use a smaller reprojection threshold
D. It sorts the matches, so RANSAC samples the best first

*Answer:* B. It raises the inlier ratio w, and N grows like 1 / w^s. Ambiguous matches are mostly wrong, so dropping them raises w. A homography sample is clean with probability w^4, so at p = 0.99 going from w = 0.25 back to 0.5 cuts N from 1177 to 72 (lesson 6). The sample size is set by the model, the threshold is a separate setting, and the order of the matches only helps a sampler such as PROSAC that uses it.

## Lesson 8: Learned features and matchers: SuperPoint, LightGlue, LoFTR, RoMa

Every stage so far is a hand-written rule, and the rules fail in predictable places: walls and floors with few repeatable corners, descriptors confused by large viewpoint or lighting change, and a ratio test that judges each match alone without looking at its neighbors. Since about 2016, networks have replaced first the detector and descriptor, then the matcher, then the split between detecting and matching. They change the front of the pipeline; they still hand their matches to the robust estimators of the last two lessons.

**SuperPoint.** [SuperPoint](https://arxiv.org/abs/1712.07629) (DeTone, Malisiewicz and Rabinovich, 2018) is a self-supervised network that detects points and computes descriptors in one pass. Self-supervised means it needs no human-labeled keypoints: it is first trained on synthetic shapes whose corners are known, then on real images warped by random homographies, where the warp itself says which points correspond.

**SuperPoint's design.** A VGG-style encoder (convolutions and three 2x2 max-pooling layers) shrinks an $H \times W$ image to an $H/8 \times W/8$ grid of 8x8 pixel cells, and two heads share it. The detector head outputs 65 channels per cell: one per pixel of the cell plus a **dustbin** channel meaning *no keypoint here*. After a softmax over the 65, the dustbin is dropped and the 64 values are reshaped back to full resolution. The descriptor head outputs one 256-number descriptor per cell, which is bicubically interpolated at each keypoint and L2-normalized. The paper reports 70 frames per second on 480x640 images on a Titan X GPU.

**Homographic adaptation.** A detector called MagicPoint is first trained on Synthetic Shapes: rendered triangles, quadrilaterals, lines, cubes, checkerboards and stars whose corners are known. On real photos it misses points, so SuperPoint labels unlabeled real images (MS-COCO) by warping each one with many random homographies $H_i$, running the detector on every warp, mapping the detections back with $H_i^{-1}$ and averaging. Points that survive many warps become the pseudo ground truth for training. On held-out images, 100 homographies raised repeatability from 0.67 by 21% and 1000 by 22%, so the authors used 100.

**Animation: Homographic adaptation: labels from warps of unlabeled photos**
1. One unlabeled photo is warped by many random homographies. A homography is exact for planes and pure rotation, and needs no 3D information, so warps are free to generate.
2. The base detector runs on every warp and its detections are mapped back into the original frame. A detector that were perfectly covariant would return the same points every time; real ones do not.
3. Averaging over the warps keeps the points that are found under many views: exactly the repeatable ones. They become training labels.
4. SuperPoint is trained on image pairs related by a known random homography, which supplies both the point labels and which descriptors should match. No human labels anywhere.

**Other learned detector-descriptors.** [DISK](https://arxiv.org/abs/2006.13566) (Tyszkiewicz, Fua and Trulls, NeurIPS 2020) treats keypoint selection and matching as discrete random choices and trains end to end with reinforcement learning (policy gradient), rewarding correct matches; its features can be extracted very densely while staying discriminative. [ALIKED](https://arxiv.org/abs/2304.03608) (Zhao et al., 2023) adds a Sparse Deformable Descriptor Head that learns where to sample supporting features around each keypoint, aiming at the geometric invariance plain convolutions lack, and computes descriptors only at keypoints to stay light.

**SuperGlue** (Sarlin et al., CVPR 2020, the Conference on Computer Vision and Pattern Recognition) replaces nearest neighbor plus ratio test with a graph neural network using attention, solving a differentiable optimal transport problem to find matches and reject unmatchable points. The graph's nodes are the keypoints of both images; **attention** lets each keypoint update its descriptor from a weighted mix of the others, within its own image and across to the other one. **Optimal transport** then turns the match scores into a soft assignment in which each keypoint's match probabilities sum to 1, with an extra "dustbin" slot for points that have no partner; it is differentiable, so the whole matcher is trained end to end.

**Optimal transport with a dustbin, worked.** Take 3 keypoints per image with match scores $S$ (higher is better): A0 belongs with B0, A1 with B1, while A2 and B2 have no true partner. Plain mutual nearest neighbor still pairs A2 with B2, since each is the other's best. SuperGlue appends a dustbin row and column filled with one learned score $z$ (2.0 here), then asks for a soft assignment in which each real keypoint's row and column sum to 1 and each dustbin can absorb up to 3, the number of keypoints in the other image. The **Sinkhorn algorithm** reaches it by alternately rescaling the rows and the columns of $\exp(\bar S)$. SuperGlue runs 100 iterations and keeps matches whose probability exceeds a threshold, 0.2 in the paper.

**Animation: Sinkhorn on a 3x3 score matrix with a dustbin**
1. Scores with the dustbin row and column (z = 2.0). A2's best real score, 1.2 with B2, is below the dustbin's 2.0: a first hint that A2 has no partner.
2. After one round (rows, then columns): columns now sum to 1, 1, 1 and 3, rows not yet (0.742, 0.849, 1.321, 3.088). A2 already sends 0.934 to the dustbin.
3. After three rounds the rows nearly sum to their targets too. A0 to B0 is 0.572, A1 to B1 0.506, A2 to B2 only 0.155.
4. After 100 rounds: A0 to B0 0.577 and A1 to B1 0.505 pass the 0.2 threshold; A2 to B2 is 0.155 and A2 puts 0.72 in the dustbin, so A2 and B2 stay unmatched. Mutual NN would have paired them.

**LightGlue** (Lindenberger, Sarlin and Pollefeys, ICCV 2023) revisits SuperGlue to be more efficient and adapts its compute to how hard the image pair is. Like SuperGlue, it still hands its matches to a robust solver to estimate pose (the camera's position and orientation) or a homography.

LightGlue's main changes: it drops the dustbin and Sinkhorn and predicts two things separately, a similarity matrix normalized by a softmax in each direction, and a **matchability** score $\sigma_i$ per point (near 0 for points occluded or not detected in the other image), multiplied together. After each of its 9 layers a small classifier predicts whether each point's assignment is already final; inference stops once 95% of points are confident (adaptive depth), and points that are confidently unmatchable are dropped from later layers (adaptive width). The authors report the adaptive version is over 2x faster than SuperGlue and still more accurate, and the [README](https://github.com/cvg/LightGlue) quotes 20 frames per second on an Intel i7 CPU at 512 keypoints.

**Detector-free and dense matching.** [LoFTR](https://arxiv.org/abs/2104.00680) (Sun et al., 2021) skips detection: it extracts feature maps at 1/8 and 1/2 resolution, lets self- and cross-attention make every coarse feature depend on both images, matches coarse cells densely, then refines each match in a small window of the fine map. Because attention sees the whole image, it finds matches on low-texture walls and repetitive floors where detectors return few repeatable points. [RoMa](https://arxiv.org/abs/2305.15404) (Edstedt et al., 2023) predicts a dense warp with a confidence per pixel, using frozen DINOv2 foundation-model features for robust coarse matching plus specialized ConvNet features for precise localization; it reports a 36% improvement in mAA (a pose-accuracy score defined in lesson 10) on WxBS, a very hard benchmark of wide-baseline image pairs.

**Using them in practice.** All of these output correspondences, and the SuperGlue and LightGlue papers estimate poses and homographies from them with RANSAC-family solvers (LightGlue's best results used a tuned LO-RANSAC). The Image Matching benchmark (Jin et al.) is the counterweight: with proper settings, classical pipelines may still outperform the perceived state of the art, and its opening figure shows SIFT with a carefully tuned MAGSAC beating a 2019 learned feature run through OpenCV RANSAC with default settings. Compare methods inside the full pipeline, each tuned. Check compute and licenses too: the networks want a GPU for real time, and the LightGlue README notes its code and weights are Apache-2.0 while SuperPoint's weights and inference file follow a different, restrictive license (DISK is Apache-2.0, ALIKED BSD-3-Clause).

**Since 2024.** [MASt3R](https://arxiv.org/abs/2406.09756) (Leroy, Cabon and Revaud, 2024) grounds matching in 3D: it adds a dense local-feature head to DUSt3R, a network that predicts a 3D point for every pixel of both images, and matches those features with a fast reciprocal nearest-neighbor search. To try these methods, Kornia ships DISK, LoFTR and LightGlue, hloc chains image retrieval, matching and 3D reconstruction, and [XFeat](https://arxiv.org/abs/2404.19174) (Potje et al., 2024) is a lightweight learned detector and descriptor built to run fast on a CPU.

```
import torch, cv2 as cv
from lightglue import LightGlue, SuperPoint
from lightglue.utils import load_image, rbd
dev = 'cuda' if torch.cuda.is_available() else 'cpu'
extractor = SuperPoint(max_num_keypoints=2048).eval().to(dev)
matcher = LightGlue(features='superpoint').eval().to(dev)
im0, im1 = load_image('a.jpg').to(dev), load_image('b.jpg').to(dev)
f0, f1 = extractor.extract(im0), extractor.extract(im1)
out = matcher({'image0': f0, 'image1': f1})
f0, f1, out = [rbd(x) for x in (f0, f1, out)]   # remove batch dimension
m = out['matches']                               # (K, 2) index pairs
p0 = f0['keypoints'][m[:, 0]].cpu().numpy()
p1 = f1['keypoints'][m[:, 1]].cpu().numpy()
H, mask = cv.findHomography(p0, p1, cv.USAC_MAGSAC, 3.0)
```
*Not run here: it needs PyTorch, the lightglue package and downloaded weights. Adapted from the LightGlue README; the README also lists DISK, ALIKED and SIFT extractors with matching LightGlue weights. The matches still go through a USAC estimator.*

> **key:** Learned matchers replace the ratio test and the mutual check with attention over both keypoint sets plus an explicit way to say *no match* (a dustbin, or a matchability score). They do not replace geometric verification: their output still goes to RANSAC.

> **warn:** Learned features inherit their training distribution. The SuperPoint paper shows SuperPoint and LIFT failing under extreme in-plane rotation not seen in training, a case SIFT handles by assigning each keypoint an orientation.

**Quiz:** Take the worked Sinkhorn example, but with a learned dustbin score z of 1.0 instead of 2.0 (match scores unchanged, 100 rounds, threshold 0.2). What happens to A2 and B2?
A. They stay unmatched: Sinkhorn never pairs points without a true partner
B. Their probability rises above 0.2, so they become a false match
C. A0 and B0 fall below 0.2, so that true match is lost
D. Nothing changes: z shifts every score by the same amount

*Answer:* B. Their probability rises above 0.2, so they become a false match. A cheaper dustbin takes less of A2's mass: with z = 1.0, A2 to B2 ends at 0.237 and A2 to the dustbin at 0.597, so the pair passes 0.2. The true matches get stronger, 0.654 and 0.594, not weaker. z only fills the dustbin row and column, so it changes the balance between matching and not matching, which is why SuperGlue learns it.

**Quiz:** You need to match photos of plain painted corridors where SIFT and SuperPoint find only a handful of keypoints. Which family is the best first thing to try?
A. A detector-free matcher such as LoFTR, or a dense one such as RoMa
B. ORB with a lower FAST threshold
C. SuperGlue on the same few SuperPoint keypoints
D. A stricter ratio test

*Answer:* A. A detector-free matcher such as LoFTR, or a dense one such as RoMa. When the detector finds few repeatable points, a better matcher on those points cannot help. LoFTR matches coarse feature cells densely with attention over both images, which its paper shows working on texture-less walls and repetitive floors.

## Lesson 9: Verifying a pair and searching many images with visual words

Two images *match* when enough of their feature matches agree on one transform, so the evidence is the RANSAC inlier count. True pairs in lesson 10's lab give dozens to hundreds of inliers from about a thousand features. Unrelated pairs do not give zero: on five pairs of different synthetic scenes (one run each), SIFT with a 0.8 ratio test and MAGSAC++ still kept 4 inliers every time and ORB 4 to 6, because a homography always fits the 4 matches it was solved from. A homography check therefore needs a cutoff well above 4. Philbin et al. (CVPR 2007) accept a verification with at least 4 inliers, but their hypotheses come from a single correspondence (below), not from 4. Look at where the inliers are, too: inliers bunched in one small region constrain the transform there and say little about the rest of the image. Decision thresholds for copy detection, threshold sweeps and partial-copy evaluation belong to near-duplicate-image-search; this lesson covers how local features scale to a whole collection.

**Searching a million images.** Matching a query against every database image with RANSAC is hopeless. The **bag of visual words** borrows text search instead. Offline, cluster a large sample of descriptors with k-means; each cluster center is a **visual word**, and the set of centers is the **vocabulary**. Replace each descriptor by its nearest word, so an image becomes a sparse vector of word counts, weight it with tf-idf and store it in an **inverted index** from word to images (study-inverted-indexes-and-tf-idf, lessons 6 and 7). Philbin et al. built a 1 million word vocabulary with approximate k-means on SIFT descriptors of about 3,300 affine regions per 1024x768 image, and queried 105,000 images in about 0.1 s with a 1 GB index. A shortlist from the index is then **re-ranked by spatial verification**.

**Animation: Retrieval with visual words and spatial re-ranking**
1. Offline: descriptors from the database are clustered into a vocabulary, and every image is indexed by the words it contains.
2. Online: the query's descriptors become words with the same vocabulary, and the inverted index scores only images that share words with it.
3. The bag of words ignores where features are. Spatial verification checks the top of the shortlist for a consistent transform and moves verified images up.

**A worked example.** A vocabulary of 6 words, a to f, and 3 database images. The query has one feature each of a, b, c, d and e. D1 is an unrelated textured image that happens to contain a, b, c, d and two e's in scattered places. D2 is the query's object zoomed 2x and shifted, with a, b, c and d visible but e lost, plus a clutter feature f. D3 has two f's. The term frequency (tf) is how often a word occurs in an image and the document frequency (df) how many images contain it; with $N = 3$ images, $\mathrm{idf} = \log_{10}(3/\mathrm{df})$ makes rare words count more, and each entry is tf times idf: words in 2 images get 0.176 and e, only in D1, gets 0.477. Cosine similarity of tf-idf vectors: D1 0.960, D2 0.531, D3 0. The bag of words ranks the wrong image first, because D1 shares the rare word e twice.

**Animation: Word counts and tf-idf weights (words a to f)**
1. Term frequencies: how many features of each word every image has. D1 and D2 both contain a, b, c and d.
2. Times idf: 0.176 for words in 2 of 3 images, 0.477 for e (in 1). D1's two e's weigh 0.954, the largest entry in the table.

**Predict:** Before spatial verification, which database image would you expect to rank first, and why might that be wrong?

*Answer:* **D1, wrongly.** tf-idf rewards sharing rare words, and D1 contains the rare word e twice, while the true match D2 lost e to occlusion. The bag of words cannot see that D1's matching words are scattered with no consistent geometry. One transform explaining 4 matches is far stronger evidence than any word count.

**Affine regions.** Philbin et al.'s features are **affine-covariant regions**: ellipses whose shape follows a viewpoint change, so both views describe the same surface patch. Their detector, **Hessian-affine**, starts from a Hessian point at its chosen scale, estimates the local shape with the second-moment matrix (lesson 1's structure tensor), warps the patch until that matrix has equal eigenvalues, and repeats. **MSER** (maximally stable extremal regions, Matas et al. 2002) instead keeps connected components of a thresholded image whose area changes least as the threshold moves, and fits an ellipse to each. In the comparison by Mikolajczyk et al. (IJCV 2005), no detector won for all scenes; MSER often scored highest, followed by Hessian-affine, which finds more regions.

**Spatial verification, worked.** Philbin et al. generate each hypothesis from a *single* correspondence, using the shape of the affine region around each feature: two matched regions fix a translation and a scale (their 3 degree of freedom model, which assumes upright photos). Our features carry a position and a scale, so one match of word a between the query, at (10, 10) with scale 2, and D2, at (120, 70) with scale 4, gives scale 2 and translation (100, 50). That hypothesis sends b, c and d to within 1 px of their D2 positions, with consistent scale: 4 inliers. In D1 every hypothesis explains only the feature it came from, at best 1 inlier, short of the 4 needed. Re-ranked: D2, then D1 and D3, unverified.

**Animation: Ranking before and after spatial verification**
1. tf-idf cosine: D1 0.960, D2 0.531, D3 0. The bag of words puts the unrelated D1 on top.
2. Inliers of the best single-correspondence hypothesis: D1 1, D2 4, D3 0. Only D2 reaches 4 and is verified; it moves to the top.

In Philbin et al. the re-ranking covers up to the top 1000 results, places verified images above unverified ones, scores them by the sum of the idf weights of their inlier words, and stops early after 20 failures in a row. Because one correspondence makes a hypothesis, all hypotheses can be enumerated, so the procedure is deterministic; the best one is then refined by LO-RANSAC with a full 6 degree of freedom affine model. Spatial re-ranking consistently improved results on their datasets, and RootSIFT (lesson 3) added to it: 0.581 to 0.642 mAP on Oxford 105k.

Current systems usually build the shortlist from one global descriptor per image instead: VLAD and ASMK aggregate an image's local descriptors per visual word into one compact representation, and learned ones such as NetVLAD (2016) or DINOv2-based models such as SALAD (2024) replace them, with local matching and verification kept for re-ranking, as in the hloc toolbox. Benchmarks now report results on Revisited Oxford and Paris (Radenović et al., 2018), which fixed annotation errors and added harder queries, rather than on Oxford 105k.

> **tip:** Where each neighbor topic lives: inverted files and tf-idf, study-inverted-indexes-and-tf-idf; approximate nearest neighbor search for assigning descriptors to a million words, study-vector-search-and-ann-hnsw; whole-image embeddings (CLIP, DINOv2) as an alternative first stage, clip-image-embeddings; perceptual hashes and copy-detection thresholds, near-duplicate-image-search.

**Quiz:** A visual word occurs in every image of the database. What is its idf, and what does that do to ranking?
A. 1: it counts as much as any other word
B. log10(N): it dominates every score
C. It depends on the query
D. 0: it adds nothing to any score, since it cannot tell images apart

*Answer:* D. 0: it adds nothing to any score, since it cannot tell images apart. idf = log10(N/df) and df = N gives log10(1) = 0. Such words are the visual equivalent of stop words. In practice very frequent words are often removed from the vocabulary for the same reason.

**Quiz:** Why do Philbin et al. generate hypotheses from a single correspondence rather than random minimal samples?
A. Single correspondences are always correct
B. Each feature's affine region shape fixes a translation and scale (and more), so one match gives a hypothesis, and there are few enough to try them all: fast and deterministic
C. Homographies need only one point
D. It avoids computing descriptors

*Answer:* B. Each feature's affine region shape fixes a translation and scale (and more), so one match gives a hypothesis, and there are few enough to try them all: fast and deterministic. With region shape, a 3 to 5 degree of freedom model needs just one match, so the number of hypotheses equals the number of tentative matches. Enumerating all removes randomness and is cheap enough to run on the top 1000 results.

## Lesson 10: Measuring a feature pipeline, and a build-it-yourself lab

Is detector X better than Y? Is 0.7 a better ratio threshold than 0.8? Answering needs image pairs with known ground truth and agreed metrics. The classic protocol, from Mikolajczyk, Schmid and colleagues around 2005, uses planar scenes or rotating cameras, so a homography gives the exact location of every point in the other image, and measures each stage separately. Newer benchmarks also measure the end result, such as the camera pose.

**Repeatability** asks whether the detector finds the same points again. In *A Comparison of Affine Region Detectors* (Mikolajczyk et al., IJCV 2005) it is the number of region correspondences divided by the smaller number of regions in the two images, counting only the part of the scene visible in both; regions correspond if their overlap error under the ground-truth homography is below 40%. For plain points, a distance stands in for overlap: SuperPoint counts a point as repeated if the projection of a point lands within $\varepsilon = 3$ pixels of a detection in the other image. Repeatability needs no descriptors at all.

**Matching quality** asks whether the descriptors pair those points correctly. Mikolajczyk et al. define the **matching score** as correct nearest-neighbor matches divided by the smaller number of regions; Mikolajczyk and Schmid's [descriptor evaluation](https://www.robots.ox.ac.uk/~vgg/research/affine/det_eval_files/mikolajczyk_pami2004.pdf) (PAMI 2005) plots recall against 1 - precision as the match threshold varies. The [D2-Net](https://arxiv.org/abs/1905.03561) paper popularized **mean matching accuracy** (MMA) on HPatches: match by mutual nearest neighbors, call a match correct if its reprojection error under the true homography is below a threshold, and average the fraction correct over all pairs, for thresholds from 1 to 10 pixels. A curve over thresholds separates *roughly right* from *precisely localized*.

**Animation: Worked metrics: 5 visible keypoints, 5 matches**
1. Image A's keypoints projected into B by the true H (x' = 1.2x + 10, y' = 1.2y + 5). Row 2: distance to the nearest detection in B. Row 3: error of each descriptor match; k4 matched the wrong point.
2. At 1 px: one keypoint repeated (k0), so repeatability 1/5 = 0.2, and MMA 1/5 = 0.2.
3. At 3 px: k0, k1, k2 pass both tests. Repeatability 3/5 = 0.6 and MMA 0.6.
4. At 5 px: k3 joins (3.61 px). Repeatability 4/5 = 0.8 and MMA 0.8. k4 fails both, for different reasons: no detection within 6.4 px, and a match 113 px off.

The worked numbers: A has 6 keypoints and B has 6 detections, but one keypoint of A maps outside B and one detection of B maps outside A, so 5 count on each side and the denominator is $\min(5, 5) = 5$. The two metrics agree here by construction of the toy; on real pairs they diverge, since a point can be re-detected and still be described or matched wrongly.

**HPatches** (Balntas et al., CVPR 2017) is the standard set of such pairs: 116 sequences, 57 with mainly photometric changes and 59 with viewpoint changes, each a reference image and 5 targets related to it by homographies (696 images). Its own protocol defines patch verification, image matching and patch retrieval tasks; full-image MMA results usually report illumination and viewpoint sequences separately (D2-Net used 108 of the sequences, 540 pairs). For the downstream view, the Image Matching benchmark scores the estimated camera pose: the fraction of pairs whose rotation and translation errors are below a threshold, integrated over thresholds up to 10 degrees, a number called mAA (mean average accuracy).

> **warn:** High repeatability alone is not the goal. In the SuperPoint paper, ORB had the highest average repeatability on HPatches, yet its detections clustered together and scored poorly on homography estimation: optimizing solely for repeatability does not give better matching or estimation further up the pipeline.

**Lab.** No photographs needed: a synthetic textured scene, warped by a known homography and degraded on purpose, gives exact ground truth for every stage. The script below detects with SIFT and ORB, measures repeatability (here simply: points with a detection within 3 px), matches with the right norm and a 0.8 ratio test, reports the fraction of ratio-test matches correct at 1, 3 and 5 px (MMA proper uses mutual nearest neighbors instead), fits the homography with `cv.USAC_MAGSAC` and compares its corners with the truth. The same code runs on a real pair with a known homography, such as an HPatches sequence.

```
import numpy as np, cv2 as cv, time
cv.setNumThreads(2)
A = cv.imread('scene.png', cv.IMREAD_GRAYSCALE); h, w = A.shape
P = lambda H, p: cv.perspectiveTransform(np.float32(p).reshape(-1, 1, 2), H).reshape(-1, 2)
c4 = np.float32([[0, 0], [w, 0], [w, h], [0, h]])
Ht = cv.getPerspectiveTransform(c4, np.float32([[150, 60], [w-150, 60], [w, h], [0, h]]))
B = cv.warpPerspective(A, Ht, (w, h))
B = np.clip(255*(B/255.)**2.2*.5 + np.random.default_rng(1).normal(0,6,B.shape), 0, 255).astype(np.uint8)
for name, det, norm in [('SIFT', cv.SIFT_create(1000), cv.NORM_L2), ('ORB', cv.ORB_create(1000), cv.NORM_HAMMING)]:
    t0 = time.perf_counter()
    ka, da = det.detectAndCompute(A, None); kb, db = det.detectAndCompute(B, None)
    pa, pb = np.float32([k.pt for k in ka]), np.float32([k.pt for k in kb])
    q = P(Ht, pa); vis = (q >= 0).all(1) & (q[:, 0] < w) & (q[:, 1] < h)
    d = np.linalg.norm(q[vis][:, None] - pb[None], axis=2)
    rep = (d.min(1) <= 3).sum() / min(vis.sum(), len(pb))
    good = [m for m, n in cv.BFMatcher(norm).knnMatch(da, db, k=2) if m.distance < .8*n.distance]
    src, dst = pa[[m.queryIdx for m in good]], pb[[m.trainIdx for m in good]]
    err = np.linalg.norm(P(Ht, src) - dst, axis=1)
    H, mask = cv.findHomography(src, dst, cv.USAC_MAGSAC, 3.0)
    ms = (time.perf_counter() - t0)*1e3
    ce = np.linalg.norm(P(H, c4) - P(Ht, c4), axis=1).mean()
    print(f"{name}: rep {rep:.2f} | {len(good)} matches, MMA@1/3/5 "
          + '/'.join(f'{(err<=t).mean():.2f}' for t in (1, 3, 5)) +
          f" | {int(mask.sum())} inliers, corner err {ce:.2f} px | {ms:.0f} ms")
```
*Tilt plus dark and noise (not one of the 7 below). One run, OpenCV 4.12, 2 threads: SIFT rep 0.60, 233 matches, MMA 0.72/0.94/0.96, 218 inliers, 0.28 px, 40 ms; ORB rep 0.42, 135, 0.46/0.80/0.84, 107, 0.71 px, 43 ms. Times include metrics and ORB's first-call warm-up (about 30 ms).*

We ran the same measurements (one-to-one repeatability, same matching) under seven conditions. Nothing broke outright: every case produced a homography within about 1.1 pixels at the corners. But the stages degrade differently. Rotating the pair by 90 degrees barely touched SIFT (MMA at 3 px 0.98) while ORB's repeatability fell from 0.46 to 0.39. Zooming out 3x hit ORB hardest: repeatability 0.19 and 117 inliers against SIFT's 0.48 and 414. Combining a strong tilt with darkness and blur cut SIFT to 99 inliers and ORB to 77, and ORB's MMA at 1 px dropped to 0.22: its matches were roughly right but poorly localized. Detection took about 30 ms per pair for SIFT and 7 to 9 ms for ORB (one run; the first ORB call of each process, about 37 ms, included warm-up); matching took under 1 ms and MAGSAC++ under 0.5 ms.

**Animation: Lab: SIFT and ORB under seven conditions (one run each)**
1. SIFT repeatability at 3 px: 0.66, 0.65, 0.51, 0.67, 0.48, 0.61, 0.58. Darkness and a 3x zoom cost the most re-detections.
2. ORB repeatability: 0.46, 0.39, 0.29, 0.49, 0.19, 0.34, 0.18. Lower everywhere. The 3x zoom uses most of ORB's default pyramid (8 levels at 1.2x span 1.2^7 = 3.6x), and the combined case hurts most.
3. SIFT MAGSAC++ inliers: 604, 548, 358, 314, 414, 528, 99. Plenty for a reliable homography in every case.
4. ORB inliers: 466, 442, 257, 228, 117, 277, 77. Still enough to fit H, which is why a lab must look at every stage, not only at success or failure.

> **tip:** Tune the ratio threshold, the RANSAC threshold and the feature count on held-out pairs, then report on different evaluation pairs. The Image Matching benchmark picks every hyperparameter on a validation set before touching its test set; tuning on the evaluation pairs reports a number you will not see in production.

> **key:** Measure each stage against ground truth: repeatability for the detector, MMA or matching score for the descriptor and matcher, inliers and pose or corner error for the whole pipeline. A gain in one stage counts only if it survives to the last one.

**Predict:** Synthetic homographies kept every case in the lab solvable. Name two things that real photo pairs add which this lab cannot test.

*Answer:* Some answers: **3D parallax** (a non-planar scene seen from two positions obeys no single homography, so correct matches look like outliers; use a fundamental or essential matrix), **repeated structures** (windows, tiles) that fool even the ratio test, **non-rigid or moving objects**, **sensor effects** such as motion blur, rolling shutter and compression, and **seasonal or day-night appearance change**. The Image Matching benchmark uses real photo collections with reconstructed poses for exactly these reasons.

**Quiz:** Detector A has repeatability 0.70 and detector B 0.55 on your pairs, but B gives more RANSAC inliers and lower pose error. Which do you ship?
A. B: the downstream metrics are what the application feels; A's points may be clustered or poorly described
B. A: repeatability is the standard detector metric
C. A, after raising B's threshold until the repeatability matches
D. Neither: the metrics disagree, so the test is broken

*Answer:* A. B: the downstream metrics are what the application feels; A's points may be clustered or poorly described. Intermediate metrics can disagree with the end result, as with ORB in the SuperPoint paper (most repeatable, worst at homography estimation). Choose by the downstream metric on held-out pairs, and use the intermediate ones to diagnose why.

**Quiz:** In the lab's viewpoint case ORB had MMA 0.58 at 1 px but 0.95 at 3 px, while SIFT had 0.93 and 0.98. What does the gap tell you?
A. ORB's matches are mostly wrong
B. SIFT is overfitting the synthetic scene
C. ORB matches are mostly correct but less precisely localized; SIFT refines keypoints to sub-pixel accuracy
D. The ground-truth homography is off by 2 px

*Answer:* C. ORB matches are mostly correct but less precisely localized; SIFT refines keypoints to sub-pixel accuracy. Correct within 3 px but not within 1 px means right point, imprecise position. SIFT fits a quadratic to refine each extremum (lesson 2), and the SuperPoint paper attributes SIFT's strong results at 1 px to that sub-pixel step. Imprecise matches cost accuracy in the final homography.

## Sources

- [Harris and Stephens (1988), A Combined Corner and Edge Detector](https://bmva-archive.org.uk/bmvc/1988/avc-88-023.pdf)
- [Shi and Tomasi, Good Features to Track (Cornell TR 93-1399; CVPR 1994)](https://users.cs.duke.edu/~tomasi/papers/shi/TR_93-1399_Cornell.pdf)
- [Rosten and Drummond (2006), Machine learning for high-speed corner detection (FAST)](https://www.edwardrosten.com/work/rosten_2006_machine.pdf)
- [Lowe (2004), Distinctive Image Features from Scale-Invariant Keypoints (IJCV)](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf)
- [Rublee et al. (2011), ORB: an efficient alternative to SIFT or SURF](https://web.archive.org/web/2024/https://sites.cc.gatech.edu/classes/AY2024/cs4475_summer/images/ORB_an_efficient_alternative_to_SIFT_or_SURF.pdf)
- [Arandjelovic and Zisserman (2012), Three things everyone should know to improve object retrieval (RootSIFT)](https://www.robots.ox.ac.uk/~vgg/publications/2012/Arandjelovic12/arandjelovic12.pdf)
- [Fischler and Bolles (1981), Random Sample Consensus](https://www.sri.com/wp-content/uploads/2021/12/ransac-publication.pdf)
- [Chum and Matas (2005), Matching with PROSAC: Progressive Sample Consensus](https://cmp.felk.cvut.cz/~matas/papers/chum-prosac-cvpr05.pdf)
- [Chum, Matas and Kittler (2003), Locally Optimized RANSAC](https://cmp.felk.cvut.cz/~matas/papers/chum-dagm03.pdf)
- [MAGSAC++, a fast, reliable and accurate robust estimator (Barath et al.)](https://arxiv.org/abs/1912.05909)
- [OpenCV tutorial: USAC, improvement of random sample consensus](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/calib3d/usac.markdown)
- [Image Matching Across Wide Baselines: From Paper to Practice (Jin et al.)](https://arxiv.org/abs/2003.01587)
- [SuperPoint: Self-Supervised Interest Point Detection and Description](https://arxiv.org/abs/1712.07629)
- [SuperGlue: Learning Feature Matching with Graph Neural Networks](https://arxiv.org/abs/1911.11763)
- [LightGlue: Local Feature Matching at Light Speed](https://arxiv.org/abs/2306.13643)
- [Philbin et al. (2007), Object retrieval with large vocabularies and fast spatial matching](https://www.robots.ox.ac.uk/~vgg/publications/2007/Philbin07/philbin07.pdf)
- [Mikolajczyk et al. (2005), A Comparison of Affine Region Detectors (IJCV)](https://www.robots.ox.ac.uk/~vgg/research/affine/det_eval_files/vibes_ijcv2004.pdf)
- [HPatches: A benchmark and evaluation of handcrafted and learned local descriptors](https://arxiv.org/abs/1704.05939)
- [OpenCV tutorial: Harris corner detection](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_feature2d/py_features_harris/py_features_harris.markdown)
- [OpenCV tutorial: Introduction to SIFT](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_feature2d/py_sift_intro/py_sift_intro.markdown)
- [OpenCV tutorial: ORB](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_feature2d/py_orb/py_orb.markdown)
- [OpenCV tutorial: Feature matching (BFMatcher, FLANN, ratio test)](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_feature2d/py_matcher/py_matcher.markdown)
- [OpenCV tutorial: Feature matching + homography](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_feature2d/py_feature_homography/py_feature_homography.markdown)
- [LoFTR: Detector-Free Local Feature Matching with Transformers](https://arxiv.org/abs/2104.00680)
