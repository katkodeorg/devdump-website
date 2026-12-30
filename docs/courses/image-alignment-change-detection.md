# Image alignment (homography) and change detection

Align two images with features, RANSAC and direct ECC, then decide what changed: differencing, Otsu, lighting and shadows, background models, and scoring against a known truth.

Applied AI · Core · 10 lessons · about 135 minutes · https://devdump.katkode.com/courses/image-alignment-change-detection

Why it matters: Homographies are fitted from matched keypoints.

Prerequisites: [Local feature matching: Harris, SIFT, ORB and RANSAC](https://devdump.katkode.com/courses/local-feature-matching.md)

## What you will learn

- Explain why misaligned images produce false changes on edges and pick a motion model by degrees of freedom
- Build the 8x9 DLT system from four correspondences and solve it with an SVD, then map points with the division by W
- Compute reprojection errors and explain how findHomography uses RANSAC, the inlier mask and refinement
- Derive the Lucas-Kanade step, explain ECC, and show why pyramids and masks widen and protect its convergence basin
- Compute residual parallax and choose between same-viewpoint capture, tolerant differencing and dense optical flow
- Compute Otsu's threshold step by step from a histogram and clean the mask with morphological opening
- Handle lighting and shadows with trimmed photometric fits, windowed NCC and MOG2, and name each one's blind spots
- Score a change mask with precision, recall and IoU, sweep thresholds, and break false positives down by cause

## Lesson 1: Why change detection must align images first

**Change detection** compares two images of the same scene taken at different times and outputs a **change mask**: a binary image that is 1 where something significant changed and 0 elsewhere. Radke and colleagues, in their 2005 survey of the field, list applications from video surveillance and remote sensing to medical diagnosis and civil infrastructure.

The hard part is the word *significant*. The survey stresses that the mask should not contain nuisance changes such as those caused by camera motion, sensor noise or illumination variation.

The naive detector subtracts the two images pixel by pixel and marks large differences. That only makes sense if pixel $(r, c)$ in the first image shows the same point of the world as pixel $(r, c)$ in the second. A tripod that was bumped, a drone that drifted, or a phone held a little higher breaks that assumption, and the subtraction then measures camera motion instead of change.

The smallest possible example shows how fast this goes wrong.

**Animation: A 1 pixel camera shift creates fake changes**
1. One row of pixels: a bright object (90) on a dark background (10). Nothing in the scene changes between the two photos, and the camera did not move, so the difference is 0 everywhere.
2. Now the camera moved by one pixel, so the same object lands one cell to the right. The scene is identical, but the pixel grid no longer lines up.
3. The difference is 80 at both edges of the object, as large as a real change would be. Every intensity edge in a real photo does this, so a shifted pair lights up like an outline drawing.
4. Undo the shift (align the second image to the first) and the difference returns to 0. Alignment is what turns subtraction into a change detector.

**Predict:** A misaligned pair is subtracted. Without looking at the figure again: will the fake differences be spread evenly over the image, or concentrated somewhere?

*Answer:* Concentrated on **edges and texture**. In a flat region, a shifted pixel still lands on a pixel of the same intensity, so the difference stays near 0. Where intensity changes quickly, a small shift swaps a dark value for a bright one. The size of the fake difference grows with the local image gradient (how much the intensity changes from one pixel to the next) times the shift, which is why misregistration shows up as outlines of everything in the scene.

So a practical change detector is a pipeline with three stages:

1. **Geometric alignment** (registration): estimate a transform that maps the new image onto the reference and warp it.
2. **Photometric normalization**: remove global brightness and contrast differences.
3. **Decision**: difference the aligned images, pick a threshold, and clean the resulting mask.

The prerequisite course gave you the front end: keypoints, descriptor matching with the ratio test, and RANSAC to reject bad matches. **Keypoints** are distinctive points, such as corners, that can be found again in another view; common detectors are Harris, SIFT (Scale-Invariant Feature Transform) and ORB (Oriented FAST and Rotated BRIEF, named after the two earlier methods it builds on). A **descriptor** is a short vector computed from the image patch around a keypoint, so two keypoints match when their descriptors are close. The **ratio test** keeps a match only if its best candidate is clearly closer than the second best. **RANSAC** (Random Sample Consensus) fits a model to many small random subsets of the matches and keeps the one that most matches agree with. This course starts from a list of matched point pairs.

**Animation: The change detection pipeline**
1. The whole pipeline. Each stage removes one kind of nuisance change before the next stage looks at the pixels.
2. Geometry first (lessons 2 to 5): matched points give a transform H, and the new image is resampled into the reference frame.
3. Then photometry and the decision (lessons 6 to 8; lessons 9 and 10 score it): equalize brightness, subtract, threshold, and remove isolated noise pixels.

Which transform should the alignment stage estimate? The estimation functions of OpenCV, the widely used open source computer vision library, name a clear hierarchy. Each model has a number of **degrees of freedom** (DOF), the free parameters that must be estimated:

- **Translation**: shift only, 2 DOF.
- **Euclidean** (rigid): rotation plus shift, 3 DOF.
- **Similarity**: rotation, uniform scale and shift, 4 DOF (what `estimateAffinePartial2D` fits).
- **Affine**: any 2x2 linear map (rotation, scale, and shear, which slants a square into a parallelogram) plus shift, written as one 2x3 matrix, 6 DOF; keeps parallel lines parallel.
- **Homography** (projective): a 3x3 matrix up to scale, 8 DOF; keeps straight lines straight but not parallel.

A homography, also called a projective transformation, is the map that takes one photo of a flat surface to another photo of it from a different viewpoint, the way a tilted camera turns a square tile into a trapezoid. *Up to scale* means that multiplying all 9 entries by the same nonzero number gives the same mapping, so one of the 9 is not free: 9 minus 1 is 8 DOF. Lesson 2 shows why.

**Animation: Degrees of freedom and minimum point pairs**
1. Degrees of freedom per motion model. Every step up the hierarchy can represent more camera motions, and has more parameters to get wrong.
2. One point pair gives 2 equations (one for x, one for y), so the minimum number of pairs is DOF / 2: 1, 2 (rounded up from 1.5), 2, 3 and 4.

When is a homography the right model? The OpenCV homography tutorial gives two cases where it is exact: the scene is a **plane** (a document, a facade, a floor, the ground seen from very high up), or the camera only **rotates** about its center with no translation. In other cases, points at different depths shift by different amounts as the camera moves (parallax), and no single 3x3 matrix aligns everything.

> **key:** Alignment comes before differencing, always. Without it, the change mask mostly measures camera motion, concentrated on every edge in the image.

**Quiz:** A security camera is fixed to a wall, but wind makes it rotate slightly about its own center between frames. Which model is exact for aligning two of its frames, according to the conditions above?
A. Translation, because the shift is small
B. Affine, because rotation is a linear map
C. Homography, because the camera only rotates about its center
D. No 2D model works, because the scene is 3D

*Answer:* C. Homography, because the camera only rotates about its center. For a camera that rotates about its center without translating, the views are related by a homography for any scene, planar or not. A small rotation can look close to a translation, but only the homography is exact. 3D structure matters only when the camera center moves (parallax).

**Quiz:** How many point pairs, at minimum, does an affine fit need?
A. 2
B. 3
C. 4
D. 6

*Answer:* B. 3. An affine transform has 6 DOF and each point pair supplies 2 equations, so 3 pairs (not collinear) determine it. 6 is the number of parameters, not of pairs; 4 is the minimum for a homography.

## Lesson 2: Solving for a homography with the DLT, by hand

A homography acts on **homogeneous coordinates**. Write the pixel $(x, y)$ as the 3-vector $(x, y, 1)$. Multiply by the 3x3 matrix $H$ to get $(X, Y, W)$, then divide by the third entry: the image point is $(X/W, Y/W)$. The 1 you appended, and the $W$ you divide by, act as a scale: $(X, Y, W)$ and $(2X, 2Y, 2W)$ name the same pixel, because the division cancels the 2. That is where the scale freedom of $H$ comes from. That final division is what lets a homography bend a square into a trapezoid, which no affine map can do.

$$
s\begin{bmatrix}x'\\ y'\\ 1\end{bmatrix} = \begin{bmatrix}h_1 & h_2 & h_3\\ h_4 & h_5 & h_6\\ h_7 & h_8 & h_9\end{bmatrix}\begin{bmatrix}x\\ y\\ 1\end{bmatrix}
$$
*The homography as written in the OpenCV docs, with an unknown scale s and the entries h1 to h9 of H read row by row. Multiplying H by any nonzero number gives the same mapping, so 9 entries carry only 8 degrees of freedom.*

Our toy: a 10 by 10 square in the reference image (think of a floor tile) appears as a trapezoid in the new photo, as if the camera tilted. Four corner matches:

- $(0,0)$ to $(1,1)$
- $(10,0)$ to $(11,1)$
- $(10,10)$ to $(9,9)$
- $(0,10)$ to $(3,9)$

The top edge stays 10 long but the bottom edge shrinks to 6, so parallel lines (the left and right sides) now converge. That rules out every affine model.

The **Direct Linear Transform** (DLT), presented in Hartley and Zisserman's *Multiple View Geometry*, chapter 4, turns the division into linear equations. The third row of $H$ gives the divisor $W = x h_7 + y h_8 + h_9$, and the first two rows give $X = x h_1 + y h_2 + h_3$ and $Y = x h_4 + y h_5 + h_6$. A match says $x' = X/W$ and $y' = Y/W$. Multiply both sides by $W$ and the division is gone (the unknown scale $s$ cancels in each ratio). Each correspondence $(x, y)$ to $(x', y')$ then gives two equations that are **linear** in the nine unknowns $h_1 \dots h_9$, because every term is a known number from the match times one unknown, never two unknowns multiplied together:

$$
\begin{aligned} x'(h_7x+h_8y+h_9) &= h_1x+h_2y+h_3 \\ y'(h_7x+h_8y+h_9) &= h_4x+h_5y+h_6 \end{aligned}
$$
*Rearranged so the right side is 0, each line becomes one row of a matrix A times the vector h = (h1, ..., h9).*

$$
A_i=\begin{bmatrix}-x & -y & -1 & 0 & 0 & 0 & x'x & x'y & x' \\ 0 & 0 & 0 & -x & -y & -1 & y'x & y'y & y'\end{bmatrix}
$$
*Moving everything to one side gives one pair of rows per match. The x row holds minus x, minus y, minus 1 under h1 to h3, zeros under h4 to h6, and x' x, x' y, x' under h7 to h9. The y row puts the minus terms under h4 to h6 and y' x, y' y, y' under h7 to h9.*

**Animation: The 8x9 DLT matrix for the four corners**
1. The full system A h = 0: 4 correspondences times 2 rows = 8 equations in 9 unknowns. Computed by script from the four corners.
2. Corner p1 = (0,0) to (1,1). With x = y = 0 almost everything vanishes: the rows say h3 = h9 and h6 = h9 (the origin maps to (1,1)).
3. Corner p3 = (10,10) to (9,9). The x row is (-10, -10, -1, 0, 0, 0, 90, 90, 9): large products x'x and x'y appear in the h7, h8 columns.
4. Columns h7 and h8 hold the products x'x, x'y, y'x, y'y. They couple the output coordinate with the input, which is how the perspective division enters a linear system.

Eight equations, nine unknowns, and the right side is 0. The **null space** of A is the set of vectors h that A sends to zero, so it holds exactly the solutions. If no three of the four points are collinear, the 8 rows are independent (A has **rank** 8), which leaves 9 minus 8 equals 1 free direction: the null space is one line through the origin, and every solution is a multiple of one vector. The standard way to find it is the **singular value decomposition** (SVD) $A = U\Sigma V^T$. It writes any matrix as a rotation ($V^T$), then a stretch of each axis by a **singular value** (the diagonal of $\Sigma$, sorted largest first), then another rotation ($U$); the rotations may include a reflection. So for each column $v$ of $V$, the length of $Av$ is exactly its singular value.

Take the last column of $V$, the direction with the smallest singular value (here 0: an 8x9 matrix has only 8 nonzero singular values, so the 9th direction is the null space, and $A$ sends it to the zero vector). With more than four noisy pairs no vector gives exactly 0, and the same step gives the least squares answer: the unit vector $h$ that minimizes the length $\lVert Ah \rVert$. The unit length rule excludes the useless answer $h = 0$. Any unit vector is a mix of the columns of $V$ whose squared weights sum to 1, and $\lVert Ah \rVert^2$ is the same mix of squared singular values, so putting all the weight on the smallest one wins.

**Animation: DLT in numpy, run on the toy**
1. Two rows per correspondence, exactly the pair of rows per match shown above.
2. A is 8 x 9. The SVD returns 8 singular values (largest 209.0, smallest 0.99) and a full 9 x 9 Vt (V transposed, so its rows are the columns of V). The 9th direction has singular value 0: it is the null space.
3. The last row of Vt is the unit vector h with A h = 0 (checked: every entry of A h is 0 to machine precision).
4. Dividing by h9 = 0.4041 fixes the scale. The result is the exact homography: [[1, 0.4, 1], [0, 1.4, 1], [0, 1/15, 1]]. OpenCV getPerspectiveTransform and findHomography return the same matrix.

$$
H=\begin{bmatrix}1 & 0.4 & 1\\ 0 & 1.4 & 1\\ 0 & \tfrac{1}{15} & 1\end{bmatrix}
$$
*The nonzero h8 = 1/15 is the perspective part: the divisor W = 1 + y/15 grows toward the bottom edge, shrinking it.*

**Predict:** Map the center of the square, $(5,5)$, through $H$. The four target corners average to $(6,5)$. Is the image of the center $(6,5)$?

*Answer:* No. $H(5,5,1)^T = (5+2+1,\ 7+1,\ 1+\tfrac{5}{15}) = (8,\ 8,\ 1.3333)$. Dividing by $W = 1.3333$ gives $(6, 6)$, one unit below the corner average. Perspective does not preserve midpoints: the center of a tilted tile is not the center of its outline, just as the middle of a railway sleeper far away is not halfway up the photo.

**Animation: Mapping one point: multiply, then divide by W**
1. Start from the source point in homogeneous form: append a 1.
2. Row by row: X = 1(5) + 0.4(5) + 1 = 8, Y = 0(5) + 1.4(5) + 1 = 8, W = 0(5) + (1/15)(5) + 1 = 1.3333.
3. Divide by W: (8 / 1.3333, 8 / 1.3333) = (6, 6). Skipping this division would give (8, 8), two units off in each direction.

> **warn:** A homography maps points only after dividing by the third coordinate. Code that multiplies by H and keeps the first two entries silently computes the wrong point everywhere except where W happens to be 1.

One practical detail decides whether the DLT works on real images. In pixel coordinates, entries of $A$ mix 1 with products like $x'x$ near a million. Hartley and Zisserman's **normalized DLT** first translates each point set so its centroid is at the origin and scales it so the average distance from the origin is $\sqrt{2}$, solves the DLT, then undoes the two normalizations. Why $\sqrt{2}$: it is the distance of the point $(1, 1)$ from the origin, so a typical point has coordinates of size about 1, and the 1s, the coordinates and their products in $A$ all become numbers of similar size.

On our square scaled to pixel size (corners 1000 pixels apart), the ratio of the largest to the 8th singular value of $A$ (its **condition number**, ignoring the zero direction) is about 2.1 million, and a ratio that large means small noise can move the solution a lot. After normalization it is 3.0.

**Quiz:** Why does a homography have 8 degrees of freedom rather than 9?
A. Because H and any nonzero multiple of H map every point to the same place
B. Because h9 is always 1 by definition
C. Because one equation per point is redundant
D. Because the bottom row must be (0, 0, 1)

*Answer:* A. Because H and any nonzero multiple of H map every point to the same place. Scaling H scales X, Y and W together, and the division X/W, Y/W cancels it. So only 8 independent quantities matter. Setting h9 = 1 is a convention that fails when the true h9 is 0, and a fixed bottom row (0, 0, 1) would make H affine.

**Quiz:** You pick four matches for the DLT, but three of them lie on one straight line. What happens?
A. The DLT still works because 8 equations are enough
B. SVD returns the identity matrix
C. The fourth point is automatically ignored
D. The solution is degenerate: A loses rank and H is not determined

*Answer:* D. The solution is degenerate: A loses rank and H is not determined. Collinear points do not pin down the projective map; the system has a bigger null space and many H fit. OpenCV's findHomography docs say its robust methods discard collinear 4-point subsets for this reason.

## Lesson 3: Rejecting bad matches and warping into the reference frame

Real matches are noisy, and some are simply wrong. The yardstick is the **reprojection error**: map the source point through $H$ (with the division by $W$) and measure the pixel distance to where the match says it should land.

$$
e_i = \left\lVert x'_i - \pi(H x_i) \right\rVert_2, \qquad \pi(X,Y,W) = (X/W,\ Y/W)
$$
*Here pi is the division by W that turns (X, Y, W) into a pixel. OpenCV's findHomography marks pair i as an outlier when this error exceeds ransacReprojThreshold.*

Call the four corner matches c1 to c4. Add four more matches, m5 to m8, observed with some noise, and score them against the exact $H$ from lesson 2:

- $(5,5)$ observed at $(6.4, 5.2)$; predicted $(6, 6)$; error 0.894
- $(2,8)$ observed at $(3.4, 7.9)$; predicted $(4.043, 7.957)$; error 0.646
- $(8,3)$ observed at $(8.8, 3.6)$; predicted $(8.5, 4.333)$; error 0.792
- $(6,7)$ observed at $(2.0, 3.0)$; predicted $(6.682, 7.364)$; error 6.400

The last one is a bad match (the descriptor matched the wrong corner, say). With OpenCV's default threshold of 3 pixels, three pairs are inliers and one is an outlier.

**Animation: Reprojection error per match: plain fit versus RANSAC**
1. Errors under the exact H from the four corners: 0 on the corners, under 1 pixel on the three good extra matches, 6.4 on m8. A 3 pixel threshold separates them cleanly.
2. cv2.findHomography with method 0 (least squares on all 8 pairs, then refinement). The outlier drags the fit: corner c4 is now off by 1.48 pixels, and m8 still has 5.16, so the bad match is not even fully exposed.
3. cv2.findHomography with RANSAC and threshold 3: the mask marks m8 as the only outlier, the refit on the 7 inliers keeps every inlier error at or below 0.54 pixels, and m8 sits at 6.24.

The OpenCV docs describe what `findHomography` does. Method 0 fits all points by least squares. `RANSAC`, `LMEDS` and `RHO` instead try many 4-pair subsets, fit each with a simple least squares solver, and keep the best one (most inliers for RANSAC, smallest median error for LMeDS). `LMEDS` stands for Least Median of Squares. `RHO` is based on PROSAC (Progressive Sample Consensus), covered with OpenCV's USAC methods in local-feature-matching.

The final matrix is then refined with **Levenberg-Marquardt** on the inliers, and an output `mask` tells you which pairs were inliers. The refinement is needed because a linear fit like the DLT minimizes the algebraic quantity $\lVert Ah \rVert$, not the pixel distances we care about. Levenberg-Marquardt is an iterative solver for nonlinear least squares. Starting from the current $H$, it repeatedly adjusts the 8 free parameters to shrink the sum of squared reprojection errors. It uses Gauss-Newton steps (linearize the error, solve a small least squares problem) when they help and shorter, gradient-descent-like steps when they do not.

Defaults in the current signature: `ransacReprojThreshold=3`, `maxIters=2000`, `confidence=0.995`. The docs suggest a threshold between 1 and 10 pixels and note that LMeDS works correctly only when more than 50 percent of pairs are inliers.

The number of DOF also sets how expensive RANSAC is. From the prerequisite course: to draw at least one all-inlier sample of size $s$ with probability $p$, when a fraction $w$ of matches are inliers, you need $N = \log(1-p) / \log(1-w^s)$ samples. The reasoning: one sample is all inliers with probability $w^s$, so all $N$ samples fail with probability $1-w^s$ raised to the power $N$; setting that equal to $1-p$ and taking logs gives $N$. OpenCV's `confidence` is this $p$. A homography needs $s = 4$, affine $s = 3$, similarity $s = 2$.

**Animation: RANSAC samples needed versus inlier ratio**
1. At p = 0.99 and half the matches correct, a similarity needs 17 samples, an affine 35, a homography 72 (rounded up). Each extra point per sample roughly doubles the cost at w = 0.5.
2. At w = 0.2 the homography curve passes 2800 samples, beyond OpenCV's default cap of maxIters = 2000. Better matching (the ratio test) helps more than more iterations.
3. Raising the confidence to 0.999 shifts every curve up by 1.5x (log 0.001 / log 0.01). Confidence is cheap compared with inlier ratio.

Why not always fit the most flexible model? Take our trapezoid. The best least squares affine fit to the four corners leaves an error of exactly 1.0 pixel at every corner, because no affine map can make parallel sides converge; the homography fits them exactly. In the other direction, if the true motion is a pure shift, an 8 DOF fit spends its extra freedom fitting noise and costs more RANSAC samples. Choose the smallest model that covers how the camera really moved.

With $H$ in hand, `cv2.warpPerspective` resamples the new image into the reference frame. Per the docs it works backwards: for each output pixel it maps the coordinates through the inverse transform, reads the source image there and interpolates (bilinear by default, `INTER_LINEAR`). Going backwards gives every output pixel exactly one value; pushing source pixels forward would leave holes and collisions. The source location is usually between pixels, and **bilinear interpolation** blends the 4 surrounding pixels, each weighted by how close the location is to it. Output pixels whose source location falls outside the image get `borderValue`, which is 0 by default.

A worked sample. Read lesson 6's 8x8 reference image at column 2.3, row 1.6 (OpenCV puts pixel centers on whole numbers). The four neighbors are columns 2 and 3 of rows 1 and 2, with values 50, 60 (row 1) and 60, 60 (row 2). The fractional parts are 0.3 across and 0.6 down, so the weights are $(1-0.3)(1-0.6) = 0.28$ for the top-left, $0.3 \times 0.4 = 0.12$ top-right, $0.7 \times 0.6 = 0.42$ bottom-left and $0.3 \times 0.6 = 0.18$ bottom-right. They sum to 1, and the sample is $0.28 \cdot 50 + 0.12 \cdot 60 + 0.42 \cdot 60 + 0.18 \cdot 60 = 57.2$.

`cv2.remap` in OpenCV 4.x returns 57.207, not 57.2: OpenCV rounds the fractional position to 1/32 of a pixel (`INTER_BITS = 5` in imgproc.hpp), so it uses 0.3125 and 0.59375. The gpu-image-operators course goes deeper into such fixed-point details and the half-pixel conventions of resize.

**Animation: Bilinear interpolation at column 2.3, row 1.6**
1. The four pixels around (2.3, 1.6): top-left (2,1), top-right (3,1), bottom-left (2,2), bottom-right (3,2).
2. Each weight is the area of the opposite rectangle: the closer neighbor gets more. 0.28 + 0.12 + 0.42 + 0.18 = 1.
3. Products 14, 7.2, 25.2 and 10.8 sum to 57.2. Nearest-neighbor interpolation would return 60 (row 2, column 2), a jump of 2.8 levels.

> **warn:** Those border zeros look like a dark region in the warped image, and subtracting it from the reference flags a band of fake change along the edges. Warp an all-ones image with the same H to get a validity mask, and ignore pixels outside it.

Feature matching is not the only way to align. **Direct** methods such as ECC (Enhanced Correlation Coefficient) compare the intensities of all pixels and refine a warp iteratively, which reaches sub-pixel accuracy and works where keypoints are scarce. Lesson 4 derives how they update the warp, why they need a starting guess inside their convergence basin, and how pyramids widen that basin.

**Quiz:** A drone photographs a city block twice from slightly different positions. Buildings of different heights stand on flat ground. After a RANSAC homography fit, rooftops still show strong differences while the street aligns perfectly. What is the most likely cause?
A. The RANSAC threshold was too low
B. Rooftops changed brightness
C. The homography needs more than 8 parameters, so ECC is required
D. Parallax: the camera center moved, so points off the ground plane do not follow the plane's homography

*Answer:* D. Parallax: the camera center moved, so points off the ground plane do not follow the plane's homography. A homography is exact only for a single plane or for pure rotation. The fitted H follows the dominant plane (the ground), and taller structures shift differently when the camera translates. ECC with MOTION_HOMOGRAPHY has the same 8-parameter limit. Lesson 5 computes how large this parallax is and compares the remedies: same viewpoint, masking off-plane regions, tolerant differencing and dense optical flow.

**Quiz:** After warping, the change mask always shows a thin band of change along two image edges, even for identical scenes. What is the fix?
A. Lower the RANSAC threshold
B. Build a validity mask by warping an all-ones image and ignore pixels outside it
C. Use INTER_NEAREST instead of INTER_LINEAR
D. Switch from Otsu's automatic threshold to a fixed threshold

*Answer:* B. Build a validity mask by warping an all-ones image and ignore pixels outside it. warpPerspective fills output pixels whose source falls outside the input with borderValue (0 by default). Those zeros are not scene content, so they must be excluded from differencing. The interpolation mode and thresholds do not address missing data.

## Lesson 4: Direct alignment: Lucas-Kanade, ECC and coarse-to-fine pyramids

Lesson 3 aligned images through matched keypoints. **Direct** (also called area-based) alignment skips keypoints and uses the intensity of every pixel. Lucas and Kanade (1981) proposed the method this whole family builds on: use the **spatial intensity gradient** (how fast brightness changes from one pixel to the next) to move the current guess of the shift towards a better match, and repeat, a kind of Newton-Raphson iteration. Their argument was speed: it examines far fewer candidate shifts than an exhaustive search over every possible shift.

Start with one row of pixels, $I_2(x) = I_1(x - d)$: the second row is the first moved right by an unknown $d$. We want the $p$ for which $I_2(x + p)$ matches $I_1(x)$, so the answer is $p = d$.

From a current guess $p$, look for a small correction $\Delta p$. Near $x + p$ the row is almost a straight line, so $I_2(x + p + \Delta p) \approx I_2(x + p) + g(x)\,\Delta p$, where $g(x) = I_2'(x + p)$ is the slope there. Call $r(x) = I_1(x) - I_2(x + p)$ the **residual**. Minimizing $\sum_x (r(x) - g(x)\Delta p)^2$ is a one-unknown least squares problem; set its derivative to zero and you get the step below. Then $p \leftarrow p + \Delta p$, re-sample, repeat until the step is tiny. Baker and Matthews, in their unifying survey of the method, call this exactly what it is: Gauss-Newton optimization (linearize, solve the small least squares problem, update).

$$
\Delta p = \frac{\sum_x g(x)\, r(x)}{\sum_x g(x)^2}, \qquad r(x) = I_1(x) - I_2(x+p), \quad g(x) = I_2'(x+p)
$$
*Each pixel votes for a shift r / g, weighted by g squared: steep pixels are trusted, flat ones (g near 0) barely count. Lucas and Kanade derive this same weighting in their 1D section.*

**Animation: Three Gauss-Newton steps on a row shifted by 1.6 pixels**
1. The test row is a sum of two waves, one with a period of 32 pixels and one of 8. I2 is the same row moved right by 1.6 pixels. Start from p = 0.
2. Step 1: sample I2 at x + p, take the residual and the slope, solve for the step. p jumps from 0 to 1.394 in one step.
3. Step 2 overshoots slightly to 1.638, step 3 comes back to 1.588. Each step uses a fresh linearization at the new p.
4. Run longer and p settles at 1.596, 0.004 pixels from the truth. The small bias comes from linear interpolation of a sampled row. Computed by script.

**Predict:** Same row, but now the true shift is $d = 6$ pixels. Start again from $p = 0$ and iterate. Where does $p$ end up?

*Answer:* At **$p = -1.042$**, about 7 pixels from the truth, and it stays there. The 8-pixel wave makes the cost have extra valleys spaced about one period apart. From $p = 0$ the error is $-6$, which is more than half of that 8-pixel period, so the local slope points into the wrong valley and Gauss-Newton walks downhill into it. Lucas and Kanade describe the same limit: for a sine wave, the first-step estimate of the shift falls to zero as the shift approaches half a wavelength.

**Animation: Alignment cost versus the estimate p (true shift d)**
1. Cost of each estimate for the two-wave row (averaged over many periods). The true minimum is at p = 6, but false valleys sit 7.13 pixels either side, and the hill between them peaks at p = 1.32. A start at 0 rolls into the valley near -1.
2. Blur both rows with a Gaussian of sigma 2 pixels. The 8-pixel wave shrinks from amplitude 25 to 7.28, the 32-pixel wave only from 40 to 37.03, and the false valleys disappear: only one minimum is left.
3. With sigma 4 the fine wave is almost gone (amplitude 0.18). The basin is wide, but the sharp detail that pins down the exact shift is gone too. That is the trade a pyramid manages.

Lucas and Kanade name both the fix and its cost. Smoothing extends the range of convergence but suppresses small details, so the match is less accurate. And because a smoothed image can be sampled at lower resolution without losing information, they propose a **coarse-to-fine** strategy: get an approximate match on a low resolution smoothed copy, then refine on higher resolutions. A stack of such copies, each half the size of the one below, is an **image pyramid**.

On our row with $d = 6$: blur with sigma 2 and keep every 4th sample (two pyramid levels in one jump). At this level the shift is only 1.5 coarse pixels and Gauss-Newton from 0 converges to 1.49. Multiply by 4 to get 5.96 full-resolution pixels, start there at full resolution, and one step lands on 6.001, then 6.000.

In 2D with a pure translation $p = (p_x, p_y)$, the same derivation gives two equations in two unknowns. The matrix holds sums of products of the image gradients $I_x, I_y$ over the window: it is the **structure tensor** from the Harris lesson of local-feature-matching. Lucas and Kanade note that the 2D case accumulates five products, against the one that plain correlation needs. For a general warp $W(x;p)$ with $n$ parameters (6 for affine, 8 for a homography), Baker and Matthews write the step as $\Delta p = G^{-1}\sum_x [\nabla I\, \partial W/\partial p]^T [T(x) - I(W(x;p))]$, where $T$ is the template (reference), $I$ the input image, $W(x;p)$ the warp (not lesson 2's divisor $W$), $\nabla I$ the gradient of $I$ sampled at $W(x;p)$ and $G$ the $n \times n$ Gauss-Newton matrix built the same way (the paper calls it $H$, for Hessian; this course keeps $H$ for the homography), and count the cost per iteration as $O(n^2 N + n^3)$ for $N$ pixels.

$$
\begin{bmatrix}\sum I_x^2 & \sum I_x I_y\\ \sum I_x I_y & \sum I_y^2\end{bmatrix}\begin{bmatrix}\Delta p_x\\ \Delta p_y\end{bmatrix} = \begin{bmatrix}\sum I_x\, r\\ \sum I_y\, r\end{bmatrix}
$$
*Translation-only Lucas-Kanade: the same gradient products as the Harris matrix, summed over the region being aligned, with r the residual between the two images.*

**Quiz:** You run translation-only Lucas-Kanade on a window that contains only a long straight horizontal edge. What happens?
A. It converges in one step because the edge has a strong gradient
B. The horizontal shift is undetermined: the 2x2 matrix has one zero eigenvalue, so only motion across the edge can be solved
C. It fails only if the edge is vertical
D. It always returns the true shift, just more slowly

*Answer:* B. The horizontal shift is undetermined: the 2x2 matrix has one zero eigenvalue, so only motion across the edge can be solved. Along a horizontal edge every gradient points vertically, so the I_x terms vanish and the matrix is singular in the x direction. Sliding along the edge does not change the residual. This is the same reason the Harris response rejects edges. A flat window is worse: both eigenvalues are near 0.

**ECC** (Enhanced Correlation Coefficient), from Evangelidis and Psarakis (2008), keeps this iterative structure but changes what is compared. Treat the template and the warped input as vectors of intensities, subtract each mean and divide by each length, and measure the distance between the two unit vectors. Because both are zero-mean and normalized, the criterion is invariant to brightness and contrast changes, which plain Lucas-Kanade is not. The normalization makes the objective nonlinear even for a linear warp, so it is maximized iteratively; each iteration has a closed-form optimal update, and the authors describe the scheme as very similar to forward additive Lucas-Kanade. In their experiments ECC converged more often than Lucas-Kanade, by up to 18 percent for strong deformations. They also warn that the result depends on the initial parameters, which must keep it out of local maxima.

OpenCV implements it as `findTransformECC` with motion types translation, Euclidean, affine (the default) and homography (2, 3, 6 and 8 parameters). Its termination criteria default to 50 iterations or an increase of the correlation coefficient below 0.001 between iterations; `gaussFiltSize` (default 5) blurs both images first; `inputMask` marks the valid pixels of the input. It refines an initial warp (identity if none), the docs say strong displacements need a rough initial alignment, and it throws an exception if it does not converge.

Baker and Matthews add one more distinction. Lucas-Kanade is **forward additive**: it updates $p \leftarrow p + \Delta p$ and recomputes gradients and the $n \times n$ matrix every iteration. The **inverse compositional** form swaps the roles of the two images so that matrix is computed once, cutting each iteration to $O(nN + n^3)$; they prove the two take the same steps to first order.

How wide is the convergence basin on a real-looking image? A lab on a synthetic scene: a 400x300 image of rectangles, discs, lines and a lighting gradient, warped by a known homography `H_TRUE` (a small rotation, scale, shear and perspective plus a shift of a few pixels) with noise of standard deviation 2. Start ECC from the true warp plus an extra shift of radius 16 to 80 pixels in 8 directions; a run counts as converged if the four image corners land within 1 pixel (RMS) of where the true warp puts them. To isolate the basin, the validity mask here comes from the true warp; lesson 10 builds it from the RANSAC estimate instead.

```
import numpy as np, cv2, scene    # scene: the synthetic renderer
A = np.clip(scene.scenes()[0], 0, 255).astype(np.uint8)
Ht = scene.H_TRUE                 # known motion, reference to new
B = scene.camera(A.astype(np.float32), noise=2.0, jpeg=0)
ok = cv2.warpPerspective(np.ones_like(A), Ht, (400, 300), flags=cv2.INTER_NEAREST)
ok = cv2.erode(ok, np.ones((5, 5), np.uint8))  # B's real pixels
C = np.float64([[[0, 0], [399, 0], [399, 299], [0, 299]]])
P = lambda H: cv2.perspectiveTransform(C, H)[0]
err = lambda H: np.sqrt(((P(H) - P(Ht)) ** 2).sum(1).mean())
crit = (cv2.TERM_CRITERIA_COUNT | cv2.TERM_CRITERIA_EPS, 100, 1e-5)
def ecc(T, I, m, H0):
    try: return cv2.findTransformECC(T, I, H0.astype(np.float32),
                 cv2.MOTION_HOMOGRAPHY, crit, m, 5)[1].astype(float)
    except cv2.error: return None   # thrown when it fails to converge
def pyramid(H):                     # solve at 1/4, then 1/2, then full
    for s in (0.25, 0.5, 1.0):
        S = np.diag([s, s, 1.0]); r = lambda im, i=cv2.INTER_AREA: \
            cv2.resize(im, None, fx=s, fy=s, interpolation=i)
        H = ecc(r(A), r(B), r(ok, cv2.INTER_NEAREST), S @ H @ np.linalg.inv(S))
        if H is None: return None
        H = np.linalg.inv(S) @ H @ S
    return H
print(err(ecc(A, B, None, Ht)), err(ecc(A, B, ok, Ht)))
for f in (lambda H: ecc(A, B, ok, H), pyramid):
    print([sum(int((H := f(np.array([[1, 0, o * np.cos(t)], [0, 1, o * np.sin(t)],
           [0, 0, 1]]) @ Ht)) is not None and err(H) < 1)
           for t in np.arange(8) * np.pi / 4) for o in (16, 32, 40, 48, 64, 80)])
```
*Run with OpenCV 4.12 and 2 threads. Output: 0.596 and 0.027 (corner error from the true start, without and with the mask), then [8, 8, 5, 1, 0, 0] for full resolution and [8, 8, 7, 5, 3, 1] for the pyramid. To scale a homography to a level, conjugate it with S = diag(s, s, 1).*

**Animation: ECC runs that converged, out of 8 starts**
1. Full resolution: every start within 32 pixels converges, then the basin ends fast: 5 of 8 at 40 pixels, 1 at 48, none beyond.
2. Three-level pyramid, same starts: 7 of 8 at 40 pixels, 5 at 48, 3 at 64 and 1 at 80. At 1/4 size an 80-pixel error is only 20 pixels.

Two findings from the run. First, the mask matters: started from the exact true warp, ECC without `inputMask` drifts to a 0.596 pixel corner error because the black border of the warped input enters the correlation as if it were image content; with the mask it stays at 0.027. Second, the pyramid is faster as well as wider: one start at 32 pixels took 9.7 ms through the pyramid against 53.9 ms at full resolution (median of 5 repeats, one run of the script, 2 threads), with the same final accuracy (0.027 and 0.026 pixels). scikit-image ships the same idea as `optical_flow_ilk`, which applies iterative Lucas-Kanade at each level of an image pyramid, and the current OpenCV 4.x header adds `findTransformECCMultiScale` (pyramids, 4 levels by default; not in OpenCV 4.12).

> **tip:** A common recipe: features and RANSAC for a coarse homography, then ECC started from that homography for sub-pixel refinement (accuracy finer than one pixel). For textureless scenes (water, sky, snow) with few keypoints, ECC from a good initial guess may be the only option.

> **warn:** Direct methods compare intensities over the whole region, so anything that differs between the images pulls the estimate, including the very changes you want to detect and local shadows (ECC is invariant only to a global gain and offset). Exclude them with the mask: in the lab of lesson 10 that takes the registration error from 0.414 to 0.026 pixels.

**Quiz:** Why does ECC alignment tolerate a change in exposure between the two images?
A. It compares zero-mean, normalized intensity vectors, so gain and offset cancel
B. It converts images to edges first
C. It uses RANSAC on pixel intensities
D. It only runs on binary masks

*Answer:* A. It compares zero-mean, normalized intensity vectors, so gain and offset cancel. The enhanced correlation coefficient subtracts each image's mean (removing an offset) and divides by its norm (removing a gain). Evangelidis and Psarakis point out that this makes the criterion invariant to brightness and contrast changes. It does not model local shadows.

**Quiz:** ECC at full resolution fails when started 48 pixels away from the right warp. What is the most effective change?
A. Raise the iteration limit from 50 to 1000
B. Lower the termination epsilon
C. Solve on a pyramid: at 1/4 size the error is 12 pixels, inside the basin, then refine at 1/2 and full size
D. Switch from MOTION_HOMOGRAPHY to MOTION_AFFINE

*Answer:* C. Solve on a pyramid: at 1/4 size the error is 12 pixels, inside the basin, then refine at 1/2 and full size. More iterations only walk further into the wrong valley: the problem is the start, not the step count. A pyramid shrinks the error in pixels at the coarse level and blurs away the fine detail that creates false minima; in the lab it raised the success rate at 48 pixels from 1 of 8 to 5 of 8. Dropping to affine removes 2 parameters but does not widen the basin.

## Lesson 5: When one homography is not enough: parallax and residual misalignment

A quiz in lesson 3 described a drone survey where the street aligns but rooftops do not. How big is that error, and when should you worry? Use the simplest pinhole camera model (reference-marker-measurement, a later course, covers camera models in full): a point at depth $Z$ in front of the camera, at sideways position $X$, appears at $x = fX/Z$ pixels, where $f$ is the focal length in pixels. Move the camera sideways by a **baseline** $b$ and the point's image moves by $fb/Z$ pixels. Near points move more than far ones: that difference is **parallax**.

Simplified setup: the camera looks straight down from altitude $Z$ and moves parallel to the ground. The ground is one plane, so a homography (here just a shift of $fb/Z$) aligns it exactly. A rooftop at height $h$ is at depth $Z - h$ and moves $fb/(Z-h)$. Subtract the two.

$$
\Delta x = \frac{fb}{Z-h} - \frac{fb}{Z} = \frac{f\,b\,h}{Z\,(Z-h)}
$$
*Residual shift of a point at height h after aligning the ground plane. It grows with the baseline b and the height h, and falls roughly with the square of the altitude Z.*

**Animation: Residual parallax after aligning the ground plane**
1. f = 3000 px, 5 m between the two shots, 100 m up. A 3 m car is off by 4.64 px, a 10 m building by 16.67 px, a 30 m tower by 64.29 px. Every one of them lights up the difference image.
2. Repeat the shot from nearly the same spot: b = 0.5 m cuts the 10 m building to 1.67 px. The residual is proportional to the baseline, so flying the same path is the cheapest fix.
3. Or fly higher: at Z = 400 m with b = 5 m the 10 m building is off by 0.96 px and the 30 m tower by 3.04 px. Simplified model: a real camera also tilts, and terrain is not flat.

Whatever the cause (parallax, a slightly wrong motion model, a homography fitted to noisy matches), the result is **residual misalignment**: after warping, some pixels are still off by a fraction of a pixel or more. Lesson 1 showed why that hurts on one row: the fake difference is roughly the local gradient times the shift. Measured on the synthetic scene of lesson 4 with no real change at all (noise std 2, fixed threshold 25 on the absolute difference, a 10-pixel border ignored), shifting the second image sideways flags:

- 0.25 px: 3 pixels
- 0.5 px: 154 pixels, all of them on edges
- 1 px: 967 pixels (0.91 percent of the image), all on edges
- 2 px: 4145 pixels (3.90 percent), 91 percent on edges

Edge pixels (gradient above 5 levels per pixel) are 18.7 percent of this image, yet they hold essentially every false alarm.

**Animation: Fake changes from a pure sideways shift (no real change)**
1. Pixels flagged at threshold 25 on a pair that differs only by a shift and noise. Quarter-pixel error is harmless here; from half a pixel the outlines of objects start to appear.
2. The same shifts with a misregistration-tolerant difference over a 3x3 neighborhood (explained below): 0 fake pixels up to 1 px, 501 at 2 px, where the shift is larger than the window reaches.

What can you do when one homography cannot align everything? In order of effort:

1. **Avoid parallax**: shoot from the same position (the baseline term in the formula), or from higher up.
2. **Restrict the analysis to the plane**: mask out regions known to stick out of it, and report them as not analyzed.
3. **Piecewise models**: fit separate transforms to local groups of matches, each valid on its own patch.
4. **Dense optical flow**: estimate a displacement for every pixel and warp with it. OpenCV's `calcOpticalFlowFarneback` approximates each neighborhood by a quadratic polynomial (Farneback, 2003) and works on a pyramid (`pyr_scale`, `levels`); RAFT (Teed and Deng, 2020) builds 4D correlation volumes between all pairs of pixels and updates the flow field iteratively with a recurrent unit. scikit-image offers `optical_flow_ilk` and `optical_flow_tvl1`.

**Predict:** You align a before/after pair with dense optical flow instead of a homography. Between the two photos a parked box was pushed 6 pixels to the right and 3 down. What does the change mask show at the box?

*Answer:* Almost **nothing**. Flow does not know which motion is the camera and which is the world: it finds that the box's pixels moved by (6, 3) and warps them back into place. In our synthetic test plain differencing flags 654 pixels around the moved box; after warping with Farneback flow, 2 remain. A move of (12, 6) gives 1111 then 2. Only a jump of (50, 10), beyond what the flow pyramid can track, survives: 2232 pixels before, 1901 after.

**Animation: Changed pixels detected at a moved box, before and after flow warping**
1. Plain absolute difference above 25, no camera motion: the moved box is plainly visible in all three cases.
2. After warping with Farneback flow (pyr_scale 0.5, 4 levels, window 21): small moves are explained away as motion, 2 pixels left each. Only the 50-pixel jump, beyond the flow's reach, still shows (1901).

> **warn:** Dense flow aligns everything that moved, including the objects you want to detect. Use it when only the camera or terrain moved, or limit it (smooth flow, flow only for the background, or compare the flow with the plane's homography and flag pixels where they disagree).

A cheaper defence against residual misalignment of a pixel or so is **misregistration-tolerant differencing**: compare each pixel of the reference with the best match in a small neighborhood of the other image, $D(p) = \min_{q \in N(p)} |A(p) - B(q)|$. A cheap stand-in, used for every number below, is the distance from $A(p)$ to the range between the minimum and maximum of $B$ in that window: one min filter and one max filter. It is never larger than $D(p)$, and smaller when $A(p)$ lies between two window values without matching either.

On lesson 1's row (before 10, 10, 10, 90, 90, 90, 10, 10; after shifted one pixel right) the plain difference is 80 at both edges; the tolerant difference is 0 everywhere, because each edge pixel finds its value one cell away.

**Animation: Tolerant differencing on lesson 1's shifted row**
1. The plain difference flags both edges of the object although nothing changed.
2. At index 3 the reference is 90. The after row's window at indices 2 to 4 holds 10, 10, 90, so the best match is 90 and the tolerant difference is 0.
3. Every pixel finds an exact match within one cell: the tolerant difference is 0 everywhere.
4. The cost: make index 1 of the after row a real new bright pixel (90). The plain difference flags it; the tolerant one still says 0, because 10 sits next to it. Changes narrower than the window vanish.

On the synthetic scene the same trade shows up at scale. Against real changes (no camera motion, threshold 25), the plain difference finds 6754 of the 6830 changed pixels; the tolerant difference with a 3x3 window finds 6306 and with a 5x5 window 5867. The lost pixels are the rims of each changed region, where the window reaches unchanged background that happens to match.

> **key:** Residual misalignment creates fake change on edges, roughly gradient times shift. Fix it at the source when you can (same viewpoint, better registration); tolerate a pixel or so with a neighborhood difference, accepting that changes narrower than the window disappear; and use dense flow only when the things that move are not the things you are looking for.

**Quiz:** A drone survey flies at 100 m with a camera of f = 3000 pixels. The second flight passed 5 m to the side of the first. Which change does most to cut the residual parallax on 10 m buildings?
A. Use a finer RANSAC threshold
B. Fly the second pass over the same track (b near 0)
C. Switch from a homography to an affine model
D. Apply histogram matching before differencing

*Answer:* B. Fly the second pass over the same track (b near 0). The residual f b h / (Z (Z - h)) is proportional to the baseline b: 16.7 pixels at b = 5 m, 1.67 at b = 0.5 m. No 2D model fixes parallax, because it is caused by depth, and photometric steps do not move pixels. Flying higher also helps, falling roughly with the square of altitude.

**Quiz:** A pipeline warps with dense optical flow and then differences. It catches new objects reliably but misses cars that moved a few meters between frames. Why?
A. The threshold is too high for cars
B. Dense flow cannot handle color images
C. The validity mask removes moving objects
D. Optical flow treats the car's displacement as motion and warps it back into place before differencing

*Answer:* D. Optical flow treats the car's displacement as motion and warps it back into place before differencing. Flow estimates where each pixel went, whatever moved it. A car moved by a few pixels is aligned like everything else, so the difference is near 0 (in our test 654 changed pixels became 2). New objects have no source to flow from, so they survive. Use a global model for alignment, or flag pixels whose flow disagrees with it.

## Lesson 6: Differencing and picking a threshold with Otsu's method

Assume the pair is aligned and photometrically matched. The simplest decision rule from the survey's image differencing family is $B(p) = 1$ if $|I_2(p) - I_1(p)| > \tau$. In words, the change mask $B$ is 1 at pixel $p$ when the reference intensity $I_1$ and the new intensity $I_2$ there differ by more than a threshold $\tau$. Everything now hinges on the threshold $\tau$. Set it too low and sensor noise floods the mask; too high and faint real changes vanish.

Our toy is a pair of aligned 8x8 grayscale images. The reference is a smooth gradient. The new image has small noise everywhere (differences of 0, 10 or 20), a new bright object in a 3x4 block, and one isolated glitch pixel. In the figures and from here on, A is the reference image, B the new image (not the mask B above) and D their absolute difference.

**Animation: Reference, new image, and their absolute difference**
1. Reference image A: a gradient from 40 to 110. Values generated by script.
2. New image B, already aligned. Most pixels moved by up to 20 (noise); the block at rows 2 to 4, columns 3 to 6 is 50 to 70 brighter (a new object).
3. Difference D = |B - A|. The object stands at 50 to 70, the background at 0 to 20, plus one stray 60 at row 6, column 1.

**Otsu's method** (Nobuyuki Otsu, 1979) picks the threshold from the histogram alone, with no labels. Try every candidate $t$; it splits the pixels into class 0 (values at most $t$) and class 1 (above $t$). Let $\omega_0, \omega_1$ be the fractions of pixels in each class and $\mu_0, \mu_1$ their mean values. Otsu chooses the $t$ that maximizes the **between-class variance**. That is the variance you would get if every pixel were replaced by its class mean, $\omega_0(\mu_0-\mu)^2 + \omega_1(\mu_1-\mu)^2$, where $\mu = \omega_0\mu_0 + \omega_1\mu_1$ is the overall mean. Substituting $\mu$ gives $\mu_0 - \mu = \omega_1(\mu_0 - \mu_1)$ and $\mu_1 - \mu = \omega_0(\mu_1 - \mu_0)$, so the sum is $\omega_0\omega_1^2 d^2 + \omega_1\omega_0^2 d^2$ with $d = \mu_0 - \mu_1$, the gap between the class means. Both terms share $\omega_0\omega_1 d^2$, which leaves a factor $\omega_0 + \omega_1 = 1$, so the between-class variance is the two class shares multiplied together times the squared gap, the formula below.

It is large when the two class means are far apart and both classes hold a fair share of the pixels. The rest of the variance, each class's own variance weighted by its share, is the **within-class variance**:

$$
\sigma_B^2(t) = \omega_0(t)\,\omega_1(t)\,\big(\mu_0(t)-\mu_1(t)\big)^2, \qquad \sigma_B^2(t) + \sigma_W^2(t) = \sigma_T^2
$$
*Sigma W squared is the within-class variance and sigma T squared the total. The total is fixed by the data, so maximizing the between-class part is the same as minimizing the within-class part, the form used in the OpenCV thresholding tutorial.*

**Animation: Histogram of the 64 differences**
1. Counts per difference value. 51 pixels sit at 0, 10 or 20 (noise); 13 sit at 50, 60 or 70. Bins 30 and 40 are empty: a gap between the two groups.
2. The overall mean is 18.75 and the total variance is 526.56. Otsu looks for the split that puts as much of that 526.56 as possible between the groups rather than inside them.

Worked step for $t = 20$:

- Class 0 holds values 0, 10, 20: $23 + 16 + 12 = 51$ pixels, so $\omega_0 = 51/64 = 0.7969$ and $\omega_1 = 0.2031$.
- $\mu_0 = (0 \cdot 23 + 10 \cdot 16 + 20 \cdot 12)/51 = 400/51 = 7.843$.
- $\mu_1 = (50 \cdot 2 + 60 \cdot 7 + 70 \cdot 4)/13 = 800/13 = 61.538$.
- $\sigma_B^2 = 0.7969 \times 0.2031 \times (61.538 - 7.843)^2 = 466.69$.

The within-class variance at this split is 59.87, and $466.69 + 59.87 = 526.56$, the total.

**Animation: Between-class variance for every candidate threshold**
1. Between-class variance for each split (class 0 = values at most t). It rises from 197.22 at t = 0 to a peak of 466.69 at t = 20.
2. Within-class variance for the same splits: the mirror image (329.34, 191.87, 59.87, 59.87, 59.87, 108.40, 351.46). Each pair of bars across the two scenes sums to 526.56.
3. Past the gap the split starts cutting the object group: at t = 50 two object pixels join the background and the score drops to 418.16; at t = 60 it is 175.10.

**Predict:** Thresholds 20, 30 and 40 tie, because bins 30 and 40 are empty and the classes do not change. Called with the Otsu flag, `cv2.threshold(D, 0, 255, THRESH_BINARY + THRESH_OTSU)` returns a single number. Which one?

*Answer:* It returned **20** in our run (scikit-image `threshold_otsu` also gives 20). An empty bin moves no pixels between classes, so the score is flat across the gap and the first maximum wins. All three give the same mask here, since no pixel has a value in 21 to 49. With real 256-level histograms ties are rare, but plateaus like this explain why Otsu can land at the low edge of a gap.

**Animation: Change mask after the Otsu threshold**
1. Pixels with D above 20 become 1. All 12 object pixels are found, plus the isolated glitch at row 6, column 1: 13 pixels in total.

> **warn:** Otsu always returns a threshold, even when nothing changed. On a pair with pure noise it will happily split the noise into two classes and flag a large fraction of the image. Check for a clear gap (or a minimum difference between class means) before trusting the mask.

> **key:** Otsu turns threshold selection into a 1D search over the histogram: maximize $\omega_0\omega_1(\mu_0-\mu_1)^2$. It works well when changed and unchanged pixels form two separated groups, and only then.

**Quiz:** Applying Otsu to the difference of two aligned photos where nothing changed (only sensor noise), what do you expect?
A. An empty mask, because Otsu detects that there is only one class
B. An error from OpenCV
C. A mask flagging a sizable fraction of noise pixels
D. A mask with exactly one pixel

*Answer:* C. A mask flagging a sizable fraction of noise pixels. Otsu has no notion of 'one class'. It maximizes between-class variance over all splits, which always exists, so it will cut the noise distribution somewhere near its middle. Guard against this with a minimum threshold or a test on the gap between class means.

**Quiz:** If every pixel value in D were doubled (D' = 2D), how would Otsu's threshold and mask change?
A. The threshold doubles and the mask stays the same
B. The threshold stays the same and the mask doubles in size
C. Both stay the same
D. The threshold quadruples because variance scales with the square

*Answer:* A. The threshold doubles and the mask stays the same. Scaling all values by 2 multiplies every class mean by 2 and every variance by 4, so the ranking of splits is unchanged: the same pixels are separated, at a threshold value twice as large. The variance scales by 4, but the threshold is a pixel value, not a variance.

## Lesson 7: Cleaning the mask and correcting for lighting

The mask from lesson 6 has one false alarm: the isolated glitch. Real masks have many such specks from noise, compression artifacts and slight misregistration. The survey devotes a section to enforcing spatial consistency of the change mask; the simplest tool is **morphological opening** (mathematical morphology is the toolbox of operations that change the shapes of regions in a binary image).

Opening is erosion followed by dilation, as the OpenCV docs define `MORPH_OPEN`. Both slide a small pattern of 1s, the **kernel** (or structuring element), over the mask. With a 3x3 square kernel, **erosion** keeps a pixel only if its whole 3x3 neighborhood is 1, and **dilation** turns a pixel on if any pixel in its 3x3 neighborhood is 1.

**Animation: Opening with a 3x3 kernel removes the speck**
1. The Otsu mask: a 3x4 object block plus one isolated pixel at row 6, column 1.
2. Erosion: only pixels whose full 3x3 neighborhood is 1 survive. That leaves the 1x2 core of the block, (3,4) and (3,5). The isolated pixel disappears.
3. Dilation of that core grows it back to exactly the 3x4 block: 12 pixels, matching the true object. Computed by hand and confirmed with cv2.morphologyEx(mask, MORPH_OPEN, 3x3 ones).

> **warn:** Opening deletes every structure that cannot contain the kernel. A real change that is 1 or 2 pixels wide (a crack, a wire, a thin new road at low resolution) is erased along with the noise. Size the kernel from the smallest change you need to keep.

The other big nuisance is **illumination**. Between two photos the sun moves, clouds pass, the camera picks a different exposure. A common first-order model is a global gain and offset: $I_2 \approx a I_1 + b$, where the **gain** $a$ multiplies every intensity (like a longer exposure) and the **offset** $b$ adds the same amount everywhere. Then an unchanged pixel of reference brightness $v$ reads $av + b$ in the new photo, so the difference is $|av + b - v| = |(a-1)v + b|$, which grows with brightness, so a fixed threshold works in dark areas and fails in bright ones.

**Animation: Difference of an unchanged pixel under a gain and offset**
1. Same lighting (a = 1, b = 0): unchanged pixels differ by 0, any threshold above the noise works.
2. Brighter second photo, a = 1.2 and b = 10: unchanged pixels differ by 0.2 times v, plus 10. Every pixel brighter than 50 crosses the fixed threshold of 20, though nothing changed.
3. A darker exposure, a = 0.85 and b = -5, gives 0.15 times v, plus 5, crossing 20 at v = 100. The direction of the error flips, the problem does not.

Apply exactly that brightening ($1.2B + 10$) to our 8x8 new image and rerun detection. Three ways to cope, each computed by script:

1. **Do nothing, fixed threshold 20**: unchanged pixels other than the glitch now differ by 6 to 54, and 53 of 64 pixels are flagged.
2. **Match global mean and standard deviation**: rescale the new image so its mean and standard deviation (std) equal the reference's (72.5 and 16.39), then Otsu. The changed block itself inflates the new image's std (30.03 before brightening, against 16.39 for the reference), so the correction over-shrinks contrast. Otsu then flags 27 pixels, 15 of them false (the glitch plus 14 more).
3. **Fit gain and offset on likely unchanged pixels**: take a first-pass mask, fit $a, b$ by least squares on pixels outside it, correct, difference, Otsu. Result: exactly the original 13 pixels, which opening reduces to the 12 true ones.

**Animation: Flagged pixels under a 1.2B + 10 brightening (true change: 12)**
1. Before brightening, threshold 20 flags 13 pixels (12 object + 1 glitch). After brightening, the same fixed threshold flags 53.
2. Global mean and std matching, then Otsu: 27 flagged, 15 of them false positives, because the change biased the statistics used for the correction.
3. Fitting gain and offset only on pixels outside a first-pass mask, then Otsu: 13 flagged, the same set as with no lighting change. The change no longer contaminates its own correction.

This is also why ECC from lesson 4 is robust to lighting: its correlation coefficient subtracts the mean and divides by the norm of each image, so a gain and offset cancel. In our toy, the zero-mean normalized correlation between the reference and the new image is 0.5650 both before and after the $1.2B + 10$ brightening.

Gain and offset only model global lighting. Shadows, specular highlights (mirror-like glints whose brightness depends on the viewing angle) and seasonal changes in vegetation are local and need richer models; the survey covers significance and hypothesis tests, predictive models, a shading model and background modeling for video where many frames are available (lesson 8).

Two more global corrections are common. **Histogram matching** (scikit-image `match_histograms`) remaps the new image's gray levels so that its cumulative histogram matches the reference's. It undoes any monotonic brightness curve, not just a straight line, but it suffers the same contamination as mean and std matching: the changed pixels are part of the histogram being matched. On the 8x8 toy under the $1.2B + 10$ brightening, Otsu then flags 29 pixels, 18 of them false, and misses one changed pixel.

**Local mean and std normalization** goes the other way: replace each pixel by $z = (I - m)/(s + 1)$, where $m$ and $s$ are the mean and standard deviation of a small window around it (the 1 avoids dividing by zero in flat windows), in both images, then difference the $z$ values. A gain and offset that vary slowly across the image cancel inside each window.

One worked 3x3 window, centered on row 3, column 4, inside the new object. Reference: mean 72.22, std 6.29, so the center (70) gets $z = -0.305$. Brightened new image: mean 172.67, std 13.98, center 178, $z = 0.356$. A change of more than 100 gray levels has shrunk to a $z$ difference of 0.66, because a window that lies inside the object sees only object, and the normalization removes exactly the shift the object caused. Meanwhile noise in nearly flat windows, divided by a small std, is amplified. On the toy, 3x3 normalization plus Otsu flags 23 pixels, 19 false, and misses 8 of the 12. On lesson 10's larger synthetic lab pair, scored by IoU (the share of the union of detected and true change that both agree on, defined in lesson 9), 15x15 windows reach 0.196 (with $s + 5$ in the divisor; 0.125 with $s + 1$), against 0.397 for a gain and offset fit outside the first-pass mask, and histogram matching 0.466; none of the three removes the lab's local shadow.

**Animation: Toy under 1.2B + 10: what three corrections flag (true change: 12)**
1. Pixels flagged by Otsu after each correction: 13, 29 and 23. Computed by script on the same brightened toy.
2. False positives among them: 1 (the glitch), 18 and 19. Histogram matching is contaminated by the change, local normalization by noise in flat windows.
3. Changed pixels missed: 0, 1 and 8. Local normalization cancels most of the object itself: a window inside a change sees no change.

> **key:** A robust change detector is: align (features, RANSAC, homography, optional ECC refinement), mask invalid warped borders, correct photometry using pixels that probably did not change, difference, threshold (Otsu when the histogram is two-humped), then open the mask with a kernel smaller than the smallest change you care about. Lesson 10 runs exactly this, and shows what it still misses.

**Quiz:** A bridge inspection system must detect new cracks that appear as lines 1 to 2 pixels wide. The current pipeline uses opening with a 5x5 kernel. What happens?
A. Cracks are kept because opening only removes isolated single pixels
B. Cracks are erased, because opening removes structures that cannot contain the kernel
C. Cracks are thickened to 5 pixels
D. Opening has no effect on binary masks

*Answer:* B. Cracks are erased, because opening removes structures that cannot contain the kernel. Erosion with a 5x5 kernel removes any structure narrower than 5 pixels, and dilation cannot restore what erosion deleted. The kernel must be smaller than the thinnest change to keep, or use an operation that matches the expected shape (for example a line-shaped kernel), accepting more noise.

**Quiz:** The second image is uniformly brighter (gain and offset) and also contains a large new object covering 30 percent of the frame. Which photometric correction is most trustworthy?
A. Match global mean and standard deviation of the whole image
B. Skip correction and lower the threshold
C. Convert both images to binary before differencing
D. Fit gain and offset on pixels outside a first-pass change mask

*Answer:* D. Fit gain and offset on pixels outside a first-pass change mask. Global statistics include the new object, which shifts the mean and inflates the variance, so the correction is biased in proportion to how much changed. Estimating the photometric model from likely unchanged pixels avoids that, which is what the two-pass approach does in the toy.

## Lesson 8: Beyond pixel differences: windows, change vectors, background models

Absolute difference plus a threshold judges every pixel alone, from one band, using two frames. Each of those limits has a standard way out:

- Judge a **window** instead of a pixel: windowed correlation.
- Use **several bands**: change vector analysis.
- Use **many frames**: per-pixel background models, the standard for fixed video cameras.
- **Learn** what counts as change from labeled pairs: Siamese networks.

All four still assume the images are registered; none replaces lessons 3 to 5.

**Windowed normalized cross-correlation (NCC)** applies ECC's idea locally. For each pixel, take the $k \times k$ window around it in both images, subtract each window's mean, divide by each window's spread, and take the correlation $r$ (1 means the same pattern up to brightness and contrast). Use $1 - r$ as the change score. A shadow that dims a textured patch keeps its pattern, so $r$ stays high; a new object replaces the pattern, so $r$ drops.

Two blind spots follow from the formula. When a window is flat in both images its variance is near 0 and $r$ is undefined, so flat regions need a guard. And a window lying entirely inside a large uniform object is flat too, so the interior of a big change can score as unchanged.

$$
r(p) = \frac{\sum_{q \in W_p} (A_q - \bar A)(B_q - \bar B)}{\sqrt{\sum_{q \in W_p} (A_q - \bar A)^2 \, \sum_{q \in W_p} (B_q - \bar B)^2}}
$$
*Correlation of the two k x k windows W_p around pixel p, with the bars denoting each window's mean. A local gain and offset inside the window cancel, exactly as in ECC.*

Measured on the synthetic lab pair of lesson 10 (one pair) (registered, gain and offset corrected, a soft shadow over one corner, 5x5 opening on every mask), scored by IoU, the overlap between the detected and the true change mask (lesson 9 defines it):

- absolute difference, Otsu threshold: 0.397, almost all false positives in the shadow
- windowed NCC 9x9: 0.274; 15x15: 0.227
- local mean and standard deviation normalization (lesson 7) over 15x15 windows, with $s + 5$ instead of $s + 1$ in the divisor because this pair's noise is stronger: 0.196 (0.125 with $s + 1$)
- absolute difference, but drop pixels that look like shadow: 0.692

NCC alone lost the interior of the big uniform changes (recall of the removed bright block 0.39) and added false alarms in flat and border windows. It worked best as a **veto**: a pixel is called shadow, not change, if it got darker by a ratio between 0.5 and 0.95 and its 9x9 window still correlates above 0.8 (or is flat).

**Animation: IoU of the change mask on the lab pair, by decision rule**
1. Pixelwise absolute difference reaches IoU 0.397: it finds the big changes but also flags 6501 pixels of shadow.
2. Window rules alone do worse here (0.274, 0.227, 0.196): uniform objects look unchanged from inside, and flat or border windows give noisy scores.
3. Combining them wins: keep the pixel difference, and use NCC plus a darkening ratio only to veto shadow-like pixels. IoU 0.692, shadow false positives down from 6501 to 545.

**Change vector analysis (CVA)** is the multi-band version of differencing, used on satellite images with several spectral bands. Bruzzone's ESA lecture on multitemporal analysis gives it for two bands: subtract the two images band by band to get a difference vector per pixel, then take its **magnitude** $\rho = \sqrt{X_{1,D}^2 + X_{2,D}^2}$ (how much changed) and its **direction** $\theta = \tan^{-1}(X_{1,D}/X_{2,D})$ (what kind of change). The procedure thresholds the magnitude first, then analyzes direction only for the pixels that passed.

Toy with bands red and near infrared (NIR), every pixel starting at (40, 150): one unchanged, one under brighter light, one where the vegetation was cleared.

**Animation: Change vectors for three pixels (bands red, NIR)**
1. Differences after minus before. Unchanged: (42, 147). Brighter light: (48, 180). Cleared: red rises to 90, NIR falls to 70.
2. Magnitude: 3.61, 31.05 and 94.34. A threshold of, say, 20 keeps the last two, much as a single-band difference would.
3. Direction, computed with atan2(red diff, NIR diff): 14.9 degrees when both bands rise together (light), 148.0 when red rises and NIR falls (vegetation lost). The unchanged pixel's angle (146.3) is noise, ignored because its magnitude failed.

With **video** from a fixed camera there are many frames, so each pixel can learn its own normal range. The simplest model is a **running Gaussian**: keep a mean $\mu$ and variance $\sigma^2$ per pixel, flag the pixel when $|I - \mu| > k\sigma$, and update both slowly (for example $\mu \leftarrow \mu + \alpha (I - \mu)$ with $\alpha = 0.02$) on pixels judged background.

OpenCV's `BackgroundSubtractorMOG2` implements Zivkovic's Gaussian mixture model (2004, 2006): several Gaussians per pixel (5 by default), so a pixel can have more than one normal appearance (a swaying branch, a blinking light). Mixture densities themselves are covered in clustering-methods. Defaults per the docs: `history` 500 frames, `varThreshold` 16 on the squared Mahalanobis distance (squared distance from the mean in standard deviations: 16 means 4), `detectShadows` true. A shadow is a pixel that is a darker version of the background, not more than twice as dark with the default threshold 0.5; it is marked 127 in the mask, with 255 for foreground and 0 for background.

Synthetic test, one clip of 150 frames of the lesson 4 scene with noise std 4 (one noise seed). The light fades by 15 percent over the clip; from frame 100 a bright car crosses, casting a shadow that darkens the ground to 0.7 of its value. Scored at frame 140, car pixels only:

- **Static reference** (frame 0, threshold 25): car recall 0.838 but precision 0.042, because the fading light flags 16861 background pixels.
- **Running Gaussian**, 2.5 sigma: recall 1.000, precision 0.309: 1972 false positives, 448 of them the shadow. Most of the rest are the Gaussian tail: 2.5 sigma flags 1.24 percent of pure-noise pixels, about 1490 of the 120000.
- **MOG2** with defaults: recall 0.858, precision 1.000, and every shadow pixel labeled 127. It took 0.43 ms per 400x300 frame (mean over the clip, one run, 2 threads).

**Animation: Moving car at frame 140: precision of three background models**
1. Precision on the car. A frozen reference drowns in the slow lighting change (0.042); a model that keeps learning follows it.
2. Recall on the car: 0.838, 1.000 and 0.858. The running Gaussian finds the most car, at the price of the noise tail and the shadow. Same synthetic clip, one run each.

> **warn:** A background model learns whatever stays still. The MOG2 docs say a foreground pixel that keeps a near-constant value for about backgroundRatio x history frames is absorbed as background (backgroundRatio defaults to 0.9). A parked car, or an abandoned bag, fades out of the mask unless you lower the learning rate or keep a separate long-term model.

**Learned change detectors** take a registered pair and output a change mask, trained on labeled pairs. Daudt, Le Saux and Boulch (2018) proposed three fully convolutional U-Net-style networks (an encoder-decoder with skip connections): **FC-EF** (early fusion) stacks the two images as extra color channels into one network; **FC-Siam-conc** and **FC-Siam-diff** run each image through its own encoder stream with shared weights (a Siamese network) and pass to the decoder either both streams' skip features concatenated, or the absolute value of their difference. They trained from scratch on two small open datasets, weighting the classes inversely to their frequency because change is rare, and report inference under 0.1 s per image.

**ChangeFormer** (Bandara and Patel, 2022) keeps the Siamese layout with a hierarchical transformer encoder; at four scales a difference module (a 3x3 convolution on the concatenated features) learns the distance instead of taking an absolute difference, and a light MLP decoder fuses them.

**Animation: Early fusion versus a Siamese change detector**
1. Early fusion: the two registered images enter one U-Net as 6 channels (for RGB), and the network must learn the comparison from scratch.
2. Siamese: the same encoder (shared weights) describes each image; features are fused by concatenation (FC-Siam-conc) or absolute difference (FC-Siam-diff). ChangeFormer learns the fusion with a small convolution.

**Animation: LEVIR-CD building changes: published scores (percent)**
1. F1 of the change class on LEVIR-CD (1024x1024 pairs cut into 256x256 patches, split 7120/1024/2048), from the ChangeFormer paper's Table 1: 83.40, 86.31, 83.69 and 90.40.
2. IoU of the change class, same table: 71.53, 75.92, 71.96, 82.48. Differencing the Siamese features beat concatenating them here.
3. Overall accuracy, same table: 98.39, 98.67, 98.49, 99.04. All above 98 percent, while IoU spans 11 points: lesson 9 explains why accuracy hides the difference.

> **key:** Every rule here still compares registered pixels. Windows buy invariance to local lighting at the cost of resolution and of blind spots in flat areas; extra bands tell kinds of change apart; extra frames let each pixel learn its own normal; learned detectors learn the comparison from labels, and only for the kinds of nuisance their training pairs contained.

**Quiz:** A shadow from a new building falls on a textured parking lot. Which rule is least likely to flag it as change?
A. Absolute difference with a global gain and offset correction
B. Windowed NCC, because the texture inside each window is dimmed but keeps its pattern
C. Absolute difference with a lower threshold
D. Otsu on the ratio of the two images

*Answer:* B. Windowed NCC, because the texture inside each window is dimmed but keeps its pattern. A shadow acts like a local gain below 1. Global gain and offset cannot model a local change, and lowering the threshold makes things worse. A ratio image turns the shadow into a ratio near its darkening factor, far from 1, so it is flagged too. NCC subtracts the window mean and divides by its spread, so a local gain cancels while the texture correlates. On a flat surface NCC loses this advantage, since a flat window has no pattern to correlate.

**Quiz:** A MOG2 subtractor with default settings watches a gate at 10 frames per second. A delivery van stops in the frame and stays for 2 minutes. What do you expect in the mask?
A. The van stays foreground as long as it is there
B. The van is marked as shadow (127)
C. The van fades into the background after roughly 450 frames, about 45 seconds
D. MOG2 resets its model when a large object appears

*Answer:* C. The van fades into the background after roughly 450 frames, about 45 seconds. Per the docs, a foreground value that stays nearly constant for about backgroundRatio x history frames is added to the background: 0.9 x 500 = 450 frames, 45 s at 10 frames per second. A stopped van is not darker background, so it is not labeled shadow. Lower the learning rate or keep a long-term reference to keep it.

## Lesson 9: Measuring a change detector: confusion counts, IoU and thresholds

Every lesson so far said "flags 13 pixels" or "removes the speck". To compare detectors or tune one, you need a score against a **reference mask** that says where change really happened. The Radke survey lists principles for evaluating and comparing change detectors among its topics; the remote-sensing papers of lesson 8 use a standard set computed from four counts on the change class:

- **TP** (true positive): changed, and flagged.
- **FP** (false positive): unchanged, but flagged.
- **FN** (false negative): changed, but missed.
- **TN** (true negative): unchanged, and not flagged.

$$
P = \frac{TP}{TP+FP}, \quad R = \frac{TP}{TP+FN}, \quad F_1 = \frac{2PR}{P+R}, \quad IoU = \frac{TP}{TP+FP+FN}, \quad OA = \frac{TP+TN}{N}
$$
*Precision P, recall R, their harmonic mean F1, intersection over union IoU of the flagged and the true change regions, and overall accuracy OA over all N pixels. ChangeFormer reports F1 and IoU of the change class as its primary scores.*

**Animation: Lesson 6's 8x8 toy scored against the true 3x4 block**
1. Otsu mask from lesson 6. 1 marks a true positive, -1 a false positive, 0 a true negative. TP 12, FP 1 (the glitch at row 6, column 1), FN 0, TN 51.
2. After the 3x3 opening of lesson 7 the glitch is gone: TP 12, FP 0, FN 0, TN 52. Every score is 1.
3. The global mean and standard deviation correction of lesson 7 under the 1.2B + 10 brightening: 27 flagged, all 12 true pixels plus 15 false ones spread over the bright lower rows.

Worked on the toy (computed by script):

- **Otsu mask**: $P = 12/13 = 0.923$, $R = 12/12 = 1$, $F_1 = 0.960$, $IoU = 12/13 = 0.923$, $OA = 63/64 = 0.984$.
- **After opening**: all five scores are 1.
- **Global mean/std correction**: $P = 12/27 = 0.444$, $R = 1$, $F_1 = 24/39 = 0.615$, $IoU = 12/27 = 0.444$, $OA = 49/64 = 0.766$.

Recall cannot tell the three apart; precision and IoU can. IoU is the strictest of the set: it divides the overlap by everything either mask touched, so it punishes false alarms and misses alike.

**Predict:** A lazy detector returns an empty mask: it never flags anything. What is its overall accuracy on the toy (12 changed pixels out of 64)? And on lesson 10's lab pair, where 6786 of 117032 valid pixels changed?

*Answer:* **0.8125** on the toy ($52/64$) and **0.942** on the lab pair ($1 - 6786/117032$), with recall, F1 and IoU all 0. On the lab pair that beats the detector that flagged the whole shadow (OA 0.931, IoU 0.397). Accuracy is dominated by the large unchanged class, so it rewards doing nothing. In the LEVIR-CD table of lesson 8, FC-EF scores OA 98.39 percent with an IoU of only 71.53.

> **warn:** Never report overall accuracy alone for change detection: change is usually rare, and an empty mask scores high. Report precision, recall and IoU (or F1) of the change class. The anomaly-detection course covers scoring under heavy class imbalance in more depth.

One threshold gives one point. To see the whole trade-off, sweep the threshold and recompute; the curve of precision against recall is the **precision-recall curve** (the object-detection-counting course builds average precision from it). On lesson 10's lab pair, with the shadow veto and a 5x5 opening, the Otsu threshold was 42. The sweep below shows what that choice cost: a faint stain 35 gray levels brighter than before, 40x35 pixels, is completely missed at 42 and mostly found at 30.

**Animation: Threshold sweep on the lab pair**
1. Precision rises with the threshold, from 0.655 at 10 to 1.000 at 80: fewer shadow and noise pixels pass.
2. Recall falls, with a cliff between 30 (0.923) and 35 (0.754): that is where the faint stain drops out (its recall goes from 0.83 to 0.02).
3. IoU combines both: 0.727 at t = 30 (finds the stain, more shadow) and 0.727 at t = 60 (no stain, little shadow). Equal scores, different failures: always look at which changes were missed.

Pixel scores weight a large change more than a small one, but users often care about **objects**: how many of the changed things were found, and how many false alarms they must check. Group the mask into connected components (touching flagged pixels), and match each to a true changed region when their IoU is at least 0.5.

On the lab pair at the Otsu threshold 42: 14 components; 4 of the 5 true changed regions are found (the faint stain is not), and the 10 unmatched components all lie in the shadow, the largest 121 pixels. At threshold 30: 10 components, all 5 regions found, 5 false components, all in the shadow, the largest 1072 pixels. Note that a moved object is two regions (where it was, where it is now): pixel change cannot tell a move from a removal plus an addition.

Registration needs its own score, since a bad warp poisons every later number. With real images there is no true $H$, so hold out some matches as **checkpoints**: fit on the rest and report the root mean square (RMS) reprojection error on the held-out ones. On the lab pair, fitting on 92 of the 114 RANSAC inliers leaves a checkpoint RMSE of 0.933 pixels over the 22 held out. Because this is synthetic, the truth is also known: the fitted RANSAC homography is off by 0.544 pixels RMS over a 5-pixel grid. The checkpoint figure is larger because it also contains the keypoints' own localization noise, so read it as a pessimistic estimate.

> **key:** Score the change class, not the whole image: precision, recall and IoU (or F1), plus a per-object or per-change-type breakdown. Sweep the threshold rather than trusting one point, and score registration separately with held-out checkpoints.

**Quiz:** A detector flags 400 pixels. 300 of them are inside the 500-pixel true change region. What is its IoU?
A. 0.75
B. 0.5
C. 0.6
D. 0.43

*Answer:* B. 0.5. TP = 300, FP = 400 - 300 = 100, FN = 500 - 300 = 200. IoU = 300 / (300 + 100 + 200) = 0.5. Precision is 0.75 and recall 0.6; IoU is lower than both because it counts both kinds of error in the denominator.

**Quiz:** Two detectors on the same pair both score IoU 0.727. Detector X flags the faint stain and part of a shadow; detector Y misses the stain but flags almost no shadow. What should you report?
A. Only IoU, since they are tied
B. Overall accuracy, to break the tie
C. IoU plus per-change recall and false positives by cause, then choose by which error the application can afford
D. The threshold each one used

*Answer:* C. IoU plus per-change recall and false positives by cause, then choose by which error the application can afford. A single score hides what was missed. For an inspection task a missed stain may be worse than extra shadow alarms; for a monitoring dashboard the reverse. Overall accuracy is dominated by the unchanged pixels and would not separate them meaningfully.

## Lesson 10: Lab: an end-to-end change detector on a pair with known truth

Time to run the whole pipeline and score it. A synthetic pair gives what real photos cannot: the exact homography (so registration error is measured, not estimated) and the exact change mask (so no hand drawing). The scene is the 400x300 image from lesson 4. Between the two dates:

- **Real changes**: a bright block removed, a dark disc added (radius 22), a bright block moved 50 pixels right and 10 down (two changed regions), and a faint stain 35 gray levels brighter over 40x35 pixels. 6830 changed pixels in all.
- **Nuisances**: darker exposure (gain 0.85, offset -5), a soft-edged shadow that darkens one corner to 0.6, a camera move by the known homography `H_TRUE`, Gaussian noise of standard deviation 4, JPEG compression at quality 60, and black borders where the warped view leaves the frame.

Everything runs with OpenCV 4.12 limited to 2 threads, and each timing below is one run. Every score in this lesson and in lessons 8 and 9 comes from this one synthetic pair with fixed noise seeds: read it as one worked example, not a benchmark.

**Animation: The lab pipeline, and which nuisance each step handles**
1. Registration: features and RANSAC give a first homography; a first-pass change mask (after a trimmed photometric fit) tells ECC which pixels to ignore.
2. Decision: warp with the refined homography, keep valid pixels, correct exposure again, difference, threshold, veto shadow-like pixels, open the mask, score it.

```
import numpy as np, cv2, scene
ref, aft, gt = scene.scenes()                  # gt: known change mask
A = np.clip(ref, 0, 255).astype(np.uint8); Af = A.astype(np.float32)
lit, shade = scene.nuisance(aft)               # gain 0.85, offset -5, shadow
B = scene.camera(lit, noise=4.0, jpeg=60)      # move camera, noise, JPEG
orb = cv2.ORB_create(2000)
ka, da = orb.detectAndCompute(A, None); kb, db = orb.detectAndCompute(B, None)
good = [m for m, n in cv2.BFMatcher(cv2.NORM_HAMMING).knnMatch(db, da, k=2)
        if m.distance < 0.75 * n.distance]
pb = np.float32([kb[m.queryIdx].pt for m in good])
pa = np.float32([ka[m.trainIdx].pt for m in good])
Hba, inl = cv2.findHomography(pb, pa, cv2.RANSAC, 3.0)
H0 = np.linalg.inv(Hba); H0 /= H0[2, 2]        # maps A coords to B coords
okB = cv2.erode((B > 0).astype(np.uint8), np.ones((5, 5), np.uint8))
def warp(H):                                   # B into A's frame + validity
    f = cv2.WARP_INVERSE_MAP
    Bw = cv2.warpPerspective(B, H, (400, 300), flags=cv2.INTER_LINEAR | f)
    V = cv2.warpPerspective(okB, H, (400, 300), flags=cv2.INTER_NEAREST | f)
    return Bw.astype(np.float32), V > 0
```
*Step 1: render the pair, match ORB features with the ratio test (local-feature-matching covers both), fit H with RANSAC, and build a warp that also returns the validity mask. B > 0 marks real pixels of B; the erosion drops the interpolated rim.*

```
def otsu(D, V):
    d = np.clip(D[V], 0, 255).astype(np.uint8).reshape(-1, 1)
    return cv2.threshold(d, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)[0]
def correct(Bw, V):                            # trimmed gain/offset fit
    D = np.abs(Bw - Af); sel = V & ~(D > otsu(D, V))
    for _ in range(3):
        a, b = np.polyfit(Bw[sel], Af[sel], 1); r = Af - (a * Bw + b)
        sel &= np.abs(r) < 3 * 1.4826 * np.median(np.abs(r[sel]))
    return a * Bw + b
Bw, V = warp(H0); Bc = correct(Bw, V); D = np.abs(Bc - Af)
bad = cv2.dilate(((D > otsu(D, V)) & V).astype(np.uint8), np.ones((9, 9), np.uint8))
m = okB & (1 - cv2.warpPerspective(bad, H0, (400, 300), flags=cv2.INTER_NEAREST))
crit = (cv2.TERM_CRITERIA_COUNT | cv2.TERM_CRITERIA_EPS, 100, 1e-5)
H = cv2.findTransformECC(A, B, H0.astype(np.float32), cv2.MOTION_HOMOGRAPHY,
                         crit, m, 5)[1].astype(float)
```
*Step 2: a gain and offset fitted outside a first-pass Otsu mask, trimmed three times at 3 robust standard deviations (1.4826 times the median absolute residual). The flagged pixels, grown by 4 and mapped into B's frame, are excluded from ECC.*

```
def box(x, k=9): return cv2.boxFilter(x, -1, (k, k), borderType=cv2.BORDER_REFLECT)
def ncc(X, Y):                                 # windowed NCC and flat flag
    mx, my = box(X), box(Y); vx, vy = box(X * X) - mx * mx, box(Y * Y) - my * my
    r = (box(X * Y) - mx * my) / np.sqrt(np.maximum(vx, 1e-6) * np.maximum(vy, 1e-6))
    return r, (vx < 25) & (vy < 25)
Bw, V = warp(H); Bc = correct(Bw, V); D = np.abs(Bc - Af)
r, flat = ncc(Af, Bc); ratio = (Bc + 1) / (Af + 1)
shadowlike = (ratio > 0.5) & (ratio < 0.95) & ((r > 0.8) | flat)
def score(t, shadow_test=True):
    M = (D > t) & V & ~(shadowlike if shadow_test else False)
    M = cv2.morphologyEx(M.astype(np.uint8), cv2.MORPH_OPEN, np.ones((5, 5), np.uint8)) > 0
    g = gt.astype(bool) & V
    tp, fp, fn = (M & g).sum(), (M & ~g & V).sum(), (~M & g).sum()
    return dict(t=t, P=tp / (tp + fp), R=tp / (tp + fn), IoU=tp / (tp + fp + fn),
                FP_in_shadow=(M & ~g & (shade > 0.05)).sum())
t = otsu(D, V)
for row in (score(t, False), score(t), score(30)):
    print({k: round(float(v), 3) for k, v in row.items()})
```
*Step 3: decide and score. Output: Otsu t = 42 without the veto: P 0.447, R 0.779, IoU 0.397, 6501 false pixels in the shadow; with the veto: P 0.899, R 0.750, IoU 0.692, 545; at t = 30: P 0.774, R 0.923, IoU 0.727, 1705.*

**Registration.** 117 matches survive the ratio test and RANSAC keeps 114. Measured against the true homography over a grid of points every 5 pixels:

- RANSAC homography: 0.544 pixels RMS (worst 2.222, at a corner). That step took 33 ms.
- ECC refinement using all valid pixels: 0.414 RMS (worst 1.349). It took 18 ms.
- ECC with the first-pass changes and shadow masked out: **0.026** RMS (worst 0.069). It took 24 ms.

ECC on all pixels barely helped, because the changed regions and the shadow pull the correlation towards a compromise; masking them cut the error 16-fold (0.414 to 0.026).

**Animation: Registration error against the true homography (pixels RMS)**
1. RMS displacement error over a 5-pixel grid. The RANSAC fit from noisy ORB keypoints is about half a pixel off on average.
2. ECC over every valid pixel only reaches 0.414: changes and the shadow are not a global gain and offset, so they bias the fit.
3. Mask the first-pass changes (shadow included) and ECC lands at 0.026 pixels. Same function, same start, different pixels.

**Detection, one step at a time** (5x5 opening throughout, IoU of the change class):

1. RANSAC warp, no photometric correction, Otsu (threshold 61): IoU 0.348. Recall per change: removed 1.00, added 0.89, moved (old place) 1.00, moved (new place) 0.42, stain 0.00.
2. Plain least squares gain and offset: 0.399. The fit says $a = 1.066$, $b = 16.6$, but the truth is $1/0.85 = 1.176$ and $5/0.85 = 5.88$: the shadow pixels outside the first-pass mask drag it.
3. Trimmed fit: $a = 1.161$, $b = 7.48$, close to the truth; IoU 0.399.
4. Masked ECC warp: 0.397. Better registration did not move the score, because the error is dominated by 6501 shadow pixels.
5. Shadow veto: **0.692**, precision 0.899, recall 0.750.
6. Threshold 30 instead of Otsu's 42: **0.727**, recall 0.923, and the stain is found (0.83).

**Animation: IoU of the change mask after each step**
1. Steps 1 to 4 sit near 0.4: each is correct, but none addresses the dominant error, a shadow that the global correction cannot explain.
2. The shadow veto removes 5956 of the 6501 shadow pixels: IoU 0.692. Lowering the threshold to 30 then recovers the faint stain: 0.727.

**False positives by cause.** Each false pixel is assigned to the first matching region: shadow (where the soft shadow mask is above 5 percent of its full strength), warp border (within 5 pixels of the validity mask edge), object rim (within 2 pixels of a true change), intensity edges, or flat background.

- Step 4: 6528 false pixels, 6501 shadow and 27 rim.
- Step 5: 569, of which 545 shadow (its soft edge, where the darkening ratio is close to 1) and 24 rim.
- Step 6 (threshold 30): 1834, of which 1705 shadow, 127 rim, 2 border.
- Step 6 without the opening: 2357: 2032 shadow, 164 rim, 143 border, 18 flat. With the RANSAC warp instead of ECC, the same rule has 2594 false pixels, 33 of them on intensity edges; with ECC there are none on edges. Misregistration shows up exactly where lesson 5 predicts, but only once the threshold is low and the opening is gone.

**Animation: False positive pixels by cause**
1. Step 4 (registered, exposure corrected, Otsu, opening): 6501 of the 6528 false pixels are shadow.
2. Step 5, shadow veto: 545 shadow pixels are left, at its soft edge, plus 24 on object rims.
3. Threshold 30, no opening, RANSAC warp: border slivers (179), rim (170), edges (33) and flat specks (29) appear alongside 2183 shadow pixels. The ECC warp removes the edge ones, the opening the border and flat ones.

**Predict:** The shadow veto lowered recall of one true change from 1.00 to 0.84. Which one, and why?

*Answer:* The **old place of the moved block**. There the after image shows background where a bright 245-level block used to be, so the pixel got darker. Where the vacated area is flat, the window variance is low, so the veto's test (darker by a ratio between 0.5 and 0.95, and correlated or flat) is passed by part of the vacated area, which is then called shadow. Any shadow rule built from darkening is also a rule for "something bright left".

> **warn:** Do not trust a least squares photometric fit just because it excludes the first-pass mask: anything the first pass missed (here the shadow) biases it. Trim the residuals and re-fit, and compare the fitted gain with what you know about the cameras.

> **key:** Build a change detector against a pair with known truth before you trust it on real pairs. Measure registration against the true warp, score the mask by change class with per-change recall, and break false positives down by cause: the largest cause, not the last step you added, is what to fix next.

**Quiz:** In the lab, the masked ECC step improved registration from 0.544 to 0.026 pixels RMS, yet IoU stayed at about 0.4. What is the best explanation?
A. ECC made the registration worse
B. IoU cannot measure registration quality
C. The dominant error was the shadow (6501 false pixels); misregistration errors were already small and mostly removed by the 5x5 opening
D. Otsu ignores sub-pixel accuracy

*Answer:* C. The dominant error was the shadow (6501 false pixels); misregistration errors were already small and mostly removed by the 5x5 opening. Errors add up, and the score moves only when you fix one that matters. The FP breakdown showed shadow at 6501 pixels and edges at 0 with the opening. Registration errors appear (33 edge pixels) only with a low threshold and no opening, so ECC pays off when you push the threshold down to find faint changes.

**Quiz:** Which change to the lab would let you evaluate the photometric fit itself, not just the final mask?
A. Compare the fitted gain and offset with the known nuisance (1/0.85 and 5/0.85)
B. Use a larger opening kernel
C. Report overall accuracy
D. Switch ORB to SIFT

*Answer:* A. Compare the fitted gain and offset with the known nuisance (1/0.85 and 5/0.85). A synthetic pair knows every nuisance parameter, so each stage can be scored against its own truth: the plain fit's 1.066 against 1.176 exposed the shadow's influence before any mask was drawn. Scoring only the final mask mixes all stages together.

## Sources

- [OpenCV calib3d.hpp: findHomography, estimateAffine2D, estimateAffinePartial2D docs](https://github.com/opencv/opencv/blob/4.x/modules/calib3d/include/opencv2/calib3d.hpp)
- [OpenCV tutorial: Basic concepts of the homography](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/features2d/homography/homography.markdown)
- [OpenCV tracking.hpp: findTransformECC and calcOpticalFlowFarneback docs](https://github.com/opencv/opencv/blob/4.x/modules/video/include/opencv2/video/tracking.hpp)
- [OpenCV imgproc.hpp: warpPerspective, threshold (THRESH_OTSU), MORPH_OPEN](https://github.com/opencv/opencv/blob/4.x/modules/imgproc/include/opencv2/imgproc.hpp)
- [OpenCV tutorial: Image thresholding and Otsu's binarization](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_imgproc/py_thresholding/py_thresholding.markdown)
- [Hartley and Zisserman, Multiple View Geometry in Computer Vision (book page)](https://www.robots.ox.ac.uk/~vgg/hzbook/)
- [Kitani, CMU 16-385 slides: Direct Linear Transform](https://www.cs.cmu.edu/~16385/s17/Slides/10.2_2D_Alignment__DLT.pdf)
- [Evangelidis and Psarakis, Projective image alignment by using ECC maximization (VISAPP 2008)](https://www.scitepress.org/Papers/2008/10872/10872.pdf)
- [Radke et al., Image change detection algorithms: a systematic survey (2005), abstract](https://home.engineering.iastate.edu/namrata/EE597/Shi.html)
- [scikit-image filters API: threshold_otsu](https://scikit-image.org/docs/stable/api/skimage.filters.html)
- [Szeliski, Computer Vision: Algorithms and Applications, 2nd ed.](https://szeliski.org/Book/)
- [Lucas and Kanade, An Iterative Image Registration Technique with an Application to Stereo Vision (IJCAI 1981)](https://www.ijcai.org/Proceedings/81-2/Papers/017.pdf)
- [Baker and Matthews, Lucas-Kanade 20 Years On: A Unifying Framework, Part 1 (CMU-RI-TR-02-16)](https://www.ri.cmu.edu/pub_files/pub3/baker_simon_2002_3/baker_simon_2002_3.pdf)
- [OpenCV background_segm.hpp: BackgroundSubtractorMOG2 docs](https://github.com/opencv/opencv/blob/4.x/modules/video/include/opencv2/video/background_segm.hpp)
- [scikit-image registration API: optical_flow_ilk, optical_flow_tvl1, phase_cross_correlation](https://scikit-image.org/docs/stable/api/skimage.registration.html)
- [scikit-image exposure API: match_histograms](https://scikit-image.org/docs/stable/api/skimage.exposure.html)
- [Farneback, Two-Frame Motion Estimation Based on Polynomial Expansion (SCIA 2003)](https://www.diva-portal.org/smash/get/diva2:273847/FULLTEXT01.pdf)
- [Teed and Deng, RAFT: Recurrent All-Pairs Field Transforms for Optical Flow (2020)](https://arxiv.org/abs/2003.12039)
- [Bruzzone, Multitemporal image analysis: practical lecture on change vector analysis (ESA)](https://earth.esa.int/eogateway/documents/20142/0/D4P2b_bruzzone_LTC2013-2.pdf)
- [Daudt, Le Saux and Boulch, Fully Convolutional Siamese Networks for Change Detection (2018)](https://arxiv.org/abs/1810.08462)
- [Bandara and Patel, A Transformer-Based Siamese Network for Change Detection (ChangeFormer, 2022)](https://arxiv.org/abs/2201.01293)
