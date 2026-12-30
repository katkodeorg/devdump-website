# Measuring size from a reference marker

Turn pixels into millimeters with a card or ArUco marker: why a pixels-per-mm ratio fails, homography rectification, markers, calibration, pose, off-plane heights and a full measured pipeline.

Applied AI · Core · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/reference-marker-measurement

Why it matters: Markers are used to fit a homography for metric scale.

Prerequisites: [Image alignment (homography) and change detection](https://devdump.katkode.com/courses/image-alignment-change-detection.md)

## What you will learn

- Explain with similar triangles why pixel size depends on depth and why a reference must share the object's plane
- Compute an object's length by mapping its endpoint pixels through a card-to-millimeter homography
- Explain why a single pixels-per-mm ratio fails on a tilted photo and estimate how wrong it is
- Explain how a marker dictionary's Hamming distance, rotations included, sets how many misread bits can be corrected
- Calibrate a camera with Zhang's method and judge the result by view coverage and per-view error, not RMS alone
- Recover pose with solvePnP, spot the planar mirror ambiguity, and measure objects at a known height by ray-plane intersection
- Estimate the error from corner noise, distortion and height, and report a mean with its spread and its bias
- Build a photo-to-millimeter program: detect, undistort, rectify, segment and measure lengths and areas

## Lesson 1: Why a photo has no scale until you add a reference

A phone app wants to say "this bolt is 70 mm long" from one photo. The photo only contains pixels. Whether 100 pixels is 10 mm or 10 m depends on how far away the thing was, and a single image does not record that distance.

The standard fix is to put an object of **known size** next to the thing you measure: a printed fiducial marker, a coin, or a bank card. They are not equally good: lesson 4 shows why a coin, which has no corners, gives less than a card or a marker. A fiducial marker is a pattern printed to be easy for software to find and measure; the word comes from the Latin for trust, because it serves as a fixed reference. This course works out exactly when that trick is valid, how to do it properly, and how large the errors are.

The **pinhole camera model** treats the camera as a single point (the optical center) and an image plane. A 3D point at camera coordinates $(X, Y, Z)$, with $Z$ the depth along the viewing axis, lands at pixel $u = f_x X / Z + c_x$, $v = f_y Y / Z + c_y$. The division by $Z$ is the whole idea: a point twice as far away lands twice as close to the image center. Here $f_x, f_y$ are the **focal lengths in pixel units**: the lens focal length divided by the width (or height) of one sensor pixel, so they differ only if pixels are not square. $(c_x, c_y)$ is the **principal point**, the pixel where the viewing axis meets the image, usually near the image center. These four numbers are the camera's **intrinsics**.

$$
\text{size in pixels} = f \cdot \frac{\text{size in mm}}{Z}
$$
*Similar triangles: an object of fixed physical size shrinks in the image in proportion to 1/Z, its distance from the camera.*

A tiny example. Take $f = 1000$ px and an ID-1 card, the format of bank cards defined by ISO/IEC 7810, a standard published jointly by the International Organization for Standardization and the International Electrotechnical Commission. An ID-1 card is **85.60 mm by 53.98 mm**. Held face-on at $Z = 400$ mm, its width spans $1000 \cdot 85.6 / 400 = 214$ px. Move it to 420 mm and it spans 203.8 px; at 380 mm it spans 225.3 px. A 5 percent change in depth is about a 5 percent change in apparent size.

**Animation: Card width in pixels versus distance**
1. With f = 1000 px the card's 85.6 mm side spans 214 px at 400 mm. The curve is a hyperbola: pixel size falls as 1/Z.
2. At 420 mm the same card spans only 203.8 px. Nothing in the pixels says whether the card shrank or moved away.
3. A longer focal length (zooming in) scales every pixel size up, so even f must be known or cancelled out.
4. The fix: the pixels-to-mm conversion is measured from a reference at the same depth as the object, so both Z and f cancel.

This is why a reference works: if the object sits at the same depth as the card, both are scaled by the same $f/Z$, and the ratio of their pixel sizes equals the ratio of their real sizes. You never need to know $f$ or $Z$.

It is also why the reference must be **in the object's plane**. An object 20 mm closer to the camera than the card is magnified by a different factor, and no amount of math on the card can tell you that.

> **key:** A reference object gives you scale only for points on its plane. Everything else in the image has a different pixels-per-mm.

**Quiz:** A coin of known diameter lies on a table next to a mug. You photograph them from above and compute mm per pixel from the coin, then measure the mug's rim diameter. What goes wrong?
A. Nothing, because the coin and the rim are in the same photo and share one scale
B. The rim is closer to the camera than the coin, so it looks larger and the measurement overestimates it
C. The rim is farther from the camera, so the measurement underestimates it
D. The coin is round, so it cannot give a scale at all

*Answer:* B. The rim is closer to the camera than the coin, so it looks larger and the measurement overestimates it. The mug's rim sits a mug's height above the table, so its depth Z is smaller and its magnification f/Z is larger. The coin's scale is valid only on the table plane, so the rim reads too large.

## Lesson 2: Why one pixels-per-mm ratio fails on a tilted photo

The simplest method: measure the card's width in pixels, divide by 85.60 to get a **pixels-per-mm ratio**, and divide every other pixel length by it. This is exact when the camera looks straight down at the table, because then every point on the table has the same depth.

Real phone photos are taken at an angle. Here is the toy scene used for the rest of the course.

**Toy scene** (simplified: a synthetic pinhole camera with $f = 1000$ px, principal point (640, 360), no lens distortion). A card lies on a table. The camera looks at a point 400 mm away, tilted 40 degrees from straight down. Projected corners, rounded to whole pixels as a detector without sub-pixel refinement would report them, in the order top-left, top-right, bottom-right, bottom-left (TL, TR, BR, BL for short). Sub-pixel refinement estimates a corner to a fraction of a pixel from the brightness gradients around it; without it, each coordinate can be off by up to half a pixel.

- TL (459, 316), TR (666, 316), BR (668, 420), BL (443, 420)

A bolt lies on the table beside the card. Its true length is **70 mm**. Its endpoints are at pixels (706, 420) and (801, 312), which are 143.84 px apart.

**Animation: Pixels per mm along each edge of the tilted card**
1. The card is a rectangle, but in the image it is a trapezoid: the top edge is 207 px, the bottom edge 225 px.
2. The top edge is farther away (depth 415 mm versus 381 mm for the bottom). 381/415 = 0.92, which matches 207/225 = 0.92: plain 1/Z scaling.
3. Along the tilted direction the card is also foreshortened, meaning a length that runs away from the camera is seen at a slant and looks shorter: about 1.95 px per mm, versus 2.42 to 2.63 across. The scale depends on direction too.
4. So there is no single pixels-per-mm ratio. Which one should the bolt use? It lies beside the card, partly along the tilted direction.

**Predict:** Using the top edge ratio (207 / 85.60 = 2.42 px per mm), what length does the naive method give for the bolt, whose image is 143.84 px long? Guess whether it lands above or below 70 mm, and by roughly how much.

*Answer:* It gives 143.84 / 2.418 = **59.5 mm**, 15 percent short. The bottom edge ratio gives 54.7 mm and the average of the two gives 57.0 mm. All are too small, because the bolt runs partly along the tilted direction, where each millimeter covers fewer pixels than along the card's width. Averaging edges cannot fix a direction-dependent scale.

**Animation: Bolt length by method (true length 70 mm)**
1. Ground truth: the bolt is 70 mm long.
2. Naive ratios give 59.5, 54.7 and 57.0 mm. The error comes from perspective, not from noise, so it does not average away.
3. Next lesson: mapping the bolt's endpoints through a homography fitted to the 4 card corners gives 69.95 mm, even with corners rounded to whole pixels.

> **warn:** A common misconception is that the pixels-per-mm method only fails at extreme angles. In this toy, a moderate 40 degree tilt already puts it 15 percent off. Under perspective, scale varies with both position and direction across the plane.

**Quiz:** When is a single pixels-per-mm ratio from the card exact for an object on the same table?
A. Whenever the card and the object are both fully visible
B. When you average the ratios from all four edges
C. When the image plane is parallel to the table, so every table point has the same depth
D. When the object is shorter than the card

*Answer:* C. When the image plane is parallel to the table, so every table point has the same depth. With the camera looking straight at the plane, every point on it has the same Z, so f/Z is one constant. Averaging edges or keeping the object short reduces nothing about perspective; only a fronto-parallel view (image plane parallel to the table) makes the ratio constant (ignoring lens distortion).

## Lesson 3: Rectifying the plane: card corners to millimeters

Recall from the prerequisite course: a **homography** is a 3x3 matrix $H$ that maps points between two planes. It is defined only up to scale, so it has 8 degrees of freedom, and the DLT (direct linear transform) fits it from point correspondences, each giving 2 linear equations. So 4 points in general position (no three of them on one line) determine it exactly.

A flat table and its image are related by a homography. So we can map pixels **to table millimeters** directly.

$$
\begin{bmatrix} x' \\ y' \\ w \end{bmatrix} = H \begin{bmatrix} u \\ v \\ 1 \end{bmatrix}, \qquad (x, y)_{\text{mm}} = \left( \frac{x'}{w}, \frac{y'}{w} \right)
$$
*A pixel (u, v) in homogeneous form (a 1 appended as a third coordinate) is multiplied by H, then divided by the third coordinate w. The division is what undoes perspective.*

**Animation: Four correspondences define H**
1. Each detected corner pixel is paired with where that corner really is on the card, in millimeters, with the origin at the bottom-left corner.
2. The card's known size supplies the right-hand side. This is the only physical knowledge the method uses: 85.60 by 53.98 mm.
3. 4 pairs give 8 equations for H's 8 unknowns. The fitted H maps all four corners back exactly to their mm positions.

Fitting the DLT to the rounded corners gives (rounded for display)

$H \approx \begin{bmatrix} 0.5620 & 0.0865 & -285.29 \\ 0 & -0.7054 & 296.28 \\ 0 & 0.001136 & 1 \end{bmatrix}$

The bottom row is what makes this a perspective map rather than an affine one. An affine map has bottom row 0, 0, 1, so $w$ is always 1; it keeps parallel lines parallel and can never turn a rectangle into a trapezoid. Here $w$ grows with $v$, so points lower in the image (closer to the camera) get divided by more.

**Animation: Measuring the bolt through H**
1. Map the first endpoint, pixel (706, 420). Before dividing, the homogeneous result is (147.81, 0.00, 1.4773).
2. Dividing by w gives the point on the table: (100.06, 0.00) mm. The true endpoint was (100, 0), off by 0.06 mm due to rounding.
3. The second endpoint, pixel (801, 312), is higher in the image and farther away: its w is smaller (1.3545), so it gets stretched more.
4. b = (141.65, 56.24) mm. The distance on the rectified plane is 69.95 mm against a true 70 mm.

```
import cv2, numpy as np

img_pts = np.float32([[459, 316], [666, 316], [668, 420], [443, 420]])  # TL, TR, BR, BL
mm_pts = np.float32([[0, 53.98], [85.6, 53.98], [85.6, 0], [0, 0]])
H = cv2.getPerspectiveTransform(img_pts, mm_pts)

ends = np.float32([[[706, 420]], [[801, 312]]])
a, b = cv2.perspectiveTransform(ends, H)[:, 0]
print(np.linalg.norm(b - a))  # about 69.95 mm

# Optional: a top-down view at 4 px per mm, for drawing or clicking
img = cv2.imread("photo.png")  # the photo the corners came from
top = cv2.warpPerspective(img, np.diag([4, 4, 1]) @ H, (800, 400))
```
*OpenCV, the open-source computer vision library: getPerspectiveTransform solves H from exactly 4 pairs; findHomography fits more with RANSAC (Random Sample Consensus: fit random 4-pair samples, keep the H fitting most points). In a warpPerspective top-down view, image y points down, so flip mm y.*

> **key:** Map the object's **points** into plane millimeters first, then measure there. Never measure in pixels and convert with a scalar; the homography's division by w is where perspective gets removed.

**Quiz:** A colleague fits H from the card corners, but lists the mm points in the order TL, BL, BR, TR while the pixel points are TL, TR, BR, BL. What happens?
A. H maps the card onto a transposed card, so lengths along the card's width and height are swapped and measurements are wrong
B. OpenCV automatically sorts the points, so nothing changes
C. The fit fails with an error because the points are not in clockwise order
D. Only the sign of the result flips

*Answer:* A. H maps the card onto a transposed card, so lengths along the card's width and height are swapped and measurements are wrong. The solver trusts the pairing you give it. Swapped pairs still define a valid homography, just to a wrong rectangle (85.6 placed along the 53.98 side), so it returns confidently wrong numbers. This is why ArUco returns corners in a fixed order.

## Lesson 4: Fiducial markers: how ArUco and AprilTag are designed and found

A card works, but finding its corners is fragile: ID-1 corners are rounded (radius 2.88 to 3.48 mm per ISO/IEC 7810), so you must fit lines to the edges and intersect them, and cards come in many colors. A coin is worse: its rim is a circle, every point on a circle looks the same, so there are no labeled points to pair with millimeter positions, and the four-point homography of the previous lesson cannot be fitted from it.

**ArUco markers** are designed for this; they come from ArUco, a marker library for augmented reality developed at the University of Córdoba. Per the OpenCV tutorial, a marker is a square with a wide black border and an inner binary grid that encodes an ID; a 4x4 marker carries 16 bits. A single marker gives four corner correspondences, enough for a homography or a camera pose, meaning the camera's position and orientation relative to the marker. The library comes from Rafael Muñoz and Sergio Garrido (Garrido-Jurado et al., 2014).

What a coin does give, computed on the toy scene: a 25 mm disc lying at the card's center images as an ellipse (a homography maps a circle to a conic, the family that includes ellipses; see Hartley and Zisserman's textbook *Multiple View Geometry*). Its axes are 63.0 px long and 48.2 px short (the short one along the tilt), so 2.52 px per mm one way and 1.93 px per mm the other. That is a scale for one spot and two directions, not a map of the whole plane, and because a circle looks the same at every rotation nothing fixes the in-plane angle. Even the ellipse's center, (559.08, 366.26), is not the image of the disc's center, (559.11, 365.77): perspective shifts it.

**Bits and distance.** The detector reads a marker's inner cells as bits (black 0, white 1). A **dictionary** is the list of valid codes. The **Hamming distance** between two codes is the number of bits in which they differ. A marker can appear turned by any quarter turn, so OpenCV compares the bits it reads with every dictionary code in all 4 rotations and keeps the smallest distance (`Dictionary::identify` in its source); the rotation that wins also says which corner is top-left.

If every pair of codes, and every code against its own rotations, differs in at least $d$ bits, then up to $\lfloor (d-1)/2 \rfloor$ wrongly read bits still leave the code closer to the right ID than to any other, so they can be corrected. The OpenCV tutorial calls this minimum the **inter-marker distance**.

**Animation: Toy 3x3 codes: distance must include rotations**
1. Two toy codes, A in the code 1 row and C in the code 2 row, cells read row by row. As printed they differ in 6 of 9 bits, which looks comfortably far apart.
2. Turn C a half turn and it differs from A in only 2 bits. A camera can see C upside down, so the real distance between A and C is 2: one misread bit lands halfway and cannot be corrected.
3. Code B (a T shape) in row 1 against itself turned a quarter turn in row 2: 2 bits apart. A nearly symmetric code makes the orientation, and so the corner order, fragile.
4. A better set, found by searching all 512 codes: every pair and every self-rotation differs in at least 4 bits, the best any 3 codes of 3x3 bits reach. So 1 wrong bit is corrected.

The same arithmetic on OpenCV's real dictionaries, computed by script over all pairs and rotations: `DICT_4X4_50` (50 markers of 4x4 bits) has a minimum distance of 4, and its stored `maxCorrectionBits` is 1; `DICT_6X6_250` has a minimum distance of 11 and corrects up to 5. The tutorial's advice follows: pick the smallest dictionary that has enough IDs, because fewer codes can sit farther apart.

One default matters. The detector multiplies `maxCorrectionBits` by `errorCorrectionRate` (default 0.6) and truncates, to trade correction for fewer false positives. For `DICT_4X4_50` that is int(1 x 0.6) = 0, so in OpenCV 4.12 a 4x4 marker with one misread bit is rejected (checked with `Dictionary.identify`: rejected at 0.6, accepted as ID 7 at 1.0).

**Animation: From photo to measurement with a marker**
1. Detection first finds square-looking contours (after adaptive thresholding, which compares each pixel with its local neighborhood average, so uneven light does not break it) and discards shapes that are not convex quadrilaterals.
2. For each candidate, the perspective is removed, the cells are thresholded (Otsu's method picks the cutoff that best splits dark from light) into bits, then matched against a dictionary, the list of valid codes, chosen far apart so misread bits are caught.
3. Output: the ID and the four corners in a fixed order, clockwise from top-left. A known order means no corner-pairing bugs.
4. For measuring things lying on the marker's plane, a homography from the corners to mm is enough. No calibration needed if lens distortion is small.
5. To get the marker's 3D pose, or to correct a distorting lens, you need intrinsics K (a 3x3 matrix holding f_x, f_y, c_x, c_y) and distortion coefficients from a one-time calibration. Lesson 9 detects on the raw photo, then undistorts; both orders work.

**Corners.** After identification the corners come from the polygon fitted to the thresholded contour, good to roughly a pixel. `cornerRefinementMethod` adds sub-pixel refinement; the tutorial notes it is disabled by default (`CORNER_REFINE_NONE`) because it takes time and only matters when corners must be accurate, as for pose. The options are `CORNER_REFINE_SUBPIX`, which runs `cornerSubPix`: it looks for the point $q$ where every image gradient in a small window is perpendicular to the vector from $q$ to that pixel, solves the resulting 2x2 linear system and repeats; `CORNER_REFINE_CONTOUR`, which fits lines to the contour points; and `CORNER_REFINE_APRILTAG`, which uses the AprilTag 2 detector's approach.

To see how much each helps, the script renders 30 synthetic photos of a 50 mm marker (random tilt up to 45 degrees, 300 to 600 mm away, 1 px blur, a little noise) where the true corners are known exactly. Renders have none of a real photo's print error, JPEG compression or uneven light, so expect real corners to be worse.

**Animation: Corner error by refinement method (RMS px, 30 rendered photos)**
1. No refinement: 0.79 px RMS (root mean square) distance from the true corner. That is the 1 px class of error the toy scene's whole-pixel corners stood in for.
2. SUBPIX cuts it to 0.25 px. CONTOUR stays at 0.77 px and APRILTAG at 0.67 px on these renders.
3. APRILTAG's error is almost all one constant shift of about (0.47, 0.47) px, a pixel-center convention difference explained just below. Subtract 0.5 px from both coordinates and 0.08 px is left, the most precise of all.
4. With 2 px of blur instead of 1: NONE 0.92, SUBPIX 0.57, CONTOUR 0.86, APRILTAG 0.70 px (0.10 after subtracting 0.5). Sharp photos matter.

> **warn:** A constant shift is a bias, not noise: averaging many photos will not remove it. Here it is a convention clash, not an error in the fit: OpenCV's AprilTag code, in releases up to 4.14 and 5.1, adds 0.5 px to its edge points (commented as a pixel-center adjustment; a fix merged in December 2026 drops it), so its corners treat pixel centers as sitting at +0.5, while `cornerSubPix` and `projectPoints` put them at whole numbers. Subtract 0.5 from such corners if your version still adds it. Before trusting any detector to a tenth of a pixel, run it on a synthetic image whose corners you know.

**Other markers.** AprilTag is the main alternative family; AprilTag 2 (Wang and Olson, 2016) is a redesigned detector that keeps the original tag coding and improves detection rate, false positives and speed. OpenCV's ArUco detector also reads AprilTag dictionaries such as `DICT_APRILTAG_36h11`.

**ChArUco boards** put ArUco markers in the white squares of a chessboard. The OpenCV tutorial explains why: ArUco corners are not very accurate even after refinement, while a chessboard corner, touched by two black squares, refines precisely; a plain chessboard must be fully visible, though. ChArUco detects the markers, interpolates the chessboard corners from them, then refines those, so partial views and occlusion are allowed and the corners stay chessboard-accurate. The tutorial recommends it when high precision is needed, such as calibration (next lesson).

```
import cv2, numpy as np

img = cv2.imread("marker_photo.png", cv2.IMREAD_GRAYSCALE)
dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
params = cv2.aruco.DetectorParameters()
params.cornerRefinementMethod = cv2.aruco.CORNER_REFINE_SUBPIX
detector = cv2.aruco.ArucoDetector(dictionary, params)

corners, ids, rejected = detector.detectMarkers(img)
print(ids.ravel(), len(rejected))
print(corners[0][0].round(2))  # TL, TR, BR, BL
print(dictionary.maxCorrectionBits, params.errorCorrectionRate)
```
*Run on the rendered photo of a 50 mm marker 400 mm away at 30 degrees: it prints [7] and 3 rejected candidates, corners (579.51, 307.66), (700.53, 307.65), (704.45, 415.49), (575.59, 415.52) against true (579.39, 307.51), (700.61, 307.51), (704.52, 415.87), (575.48, 415.87), then 1 0.6.*

**Quiz:** A warehouse needs 12 distinct markers of 4x4 bits. Which dictionary should it use, and why?
A. DICT_4X4_1000, because more IDs means more choice of well-separated codes
B. It does not matter, since the detector checks all 4 rotations anyway
C. DICT_4X4_50, because a smaller dictionary can keep its codes farther apart, so a misread bit is less likely to turn one ID into another
D. Any dictionary, as long as errorCorrectionRate is set to 0

*Answer:* C. DICT_4X4_50, because a smaller dictionary can keep its codes farther apart, so a misread bit is less likely to turn one ID into another. Inter-marker distance falls as a dictionary grows, so the tutorial recommends the smallest dictionary that fits. IDs 0 to 11 are the same codes in both (the smaller dictionary is a prefix), but DICT_4X4_1000 packs other valid codes as close as 2 bits, against 4 in DICT_4X4_50, with stored maxCorrectionBits 0 versus 1. Checking rotations is how distance is measured, not a substitute for it.

**Quiz:** With OpenCV's default detector parameters, a DICT_4X4_50 marker is photographed with one cell misread because of a glare spot. What happens?
A. It is rejected: maxCorrectionBits is 1, times the default errorCorrectionRate 0.6 truncates to 0 bits of correction
B. It is decoded as the correct ID, since the dictionary's minimum distance of 4 allows 1 bit of correction
C. It is decoded as a wrong ID one bit away
D. It is decoded correctly but with its corners in the wrong order

*Answer:* A. It is rejected: maxCorrectionBits is 1, times the default errorCorrectionRate 0.6 truncates to 0 bits of correction. The dictionary could correct 1 bit, but the detector scales that by errorCorrectionRate (default 0.6) and takes the integer part, 0. The marker is rejected, not misread. Raising the rate to 1.0 decodes it as ID 7 (checked with Dictionary.identify), at some extra risk of false positives.

## Lesson 5: Calibrating a camera with Zhang's method

The homography of lesson 3 needs no calibration. Three things do: removing lens distortion, recovering the camera's pose (lesson 6) and measuring at a known height off the reference plane (lesson 8, which also shows an uncalibrated method that uses vanishing points instead). All of them need the intrinsic matrix $K$ (a 3x3 matrix holding $f_x, f_y, c_x, c_y$ and, rarely, a skew term) and the distortion coefficients.

**Calibration** estimates them from photos of a pattern whose geometry is known. Zhengyou Zhang's method (Microsoft Research technical report, 1998, published in 2000) needs only a flat printed pattern seen at a few different orientations; either the camera or the pattern can move, and the motion need not be known. It is what OpenCV's `calibrateCamera` builds on: the docs call $K$ by Zhang's name, $A$.

**Why one photo of a plane says something about $K$.** Put the pattern on the plane $Z = 0$ of its own coordinate frame. A pattern point $(X, Y, 0)$ projects through $K[R\,|\,t]$, and since $Z = 0$ the third column of the rotation $R$ is multiplied by zero and drops out. What is left is a homography from the pattern to the image, $H = \lambda K [r_1\; r_2\; t]$, where $r_1, r_2$ are the first two columns of $R$ and $\lambda$ is an unknown scale.

The columns of a rotation are unit length and perpendicular to each other. So $K^{-1}h_1$ and $K^{-1}h_2$, where $h_1, h_2$ are the first two columns of the fitted $H$, must also be perpendicular and of equal length. Written with $B = K^{-\top}K^{-1}$:

$$
h_1^{\top} B\, h_2 = 0, \qquad h_1^{\top} B\, h_1 = h_2^{\top} B\, h_2, \qquad B = K^{-\top} K^{-1}
$$
*Zhang's two constraints per view. B is symmetric, so it has 6 distinct entries, known only up to scale. Each view gives 2 linear equations in them; with 3 or more views at different orientations the solution is in general unique.*

Counting confirms the two: a homography has 8 degrees of freedom and a pose has 6 (3 for rotation, 3 for translation), so each view leaves exactly 2 for the intrinsics. Stacking 2 rows per view gives $Vb = 0$, solved by the singular vector of $V$ with the smallest singular value; Zhang's appendix then reads $f_x$, $f_y$, the skew and the principal point out of $B$ in closed form. With only 2 views you can add the constraint that skew is zero.

This closed form minimizes an algebraic quantity with no physical meaning, so it is only a starting point. Zhang then refines everything, intrinsics, distortion and every view's pose together, by minimizing **reprojection error**: the summed squared pixel distance between the detected pattern points and the points the model predicts.

Levenberg-Marquardt is a standard solver for nonlinear least squares: it blends Gauss-Newton steps, which treat the model as linear around the current guess and solve that linear least squares problem, with gradient descent steps, leaning toward gradient descent when a step would make the error worse. OpenCV's `calibrateCamera` follows the same plan with a simpler start: per its docs, initialization (implemented only for planar patterns) puts the principal point at the image center and fits the focal lengths by least squares, then estimates each view's pose with `solvePnP` (lesson 6), then runs the global Levenberg-Marquardt optimization.

**Worked example** (script). A 4x4 grid of points 30 mm apart, a camera with $f = 1000$ px and principal point (640, 360), three views tilted 20.5, 44.5 and 36.2 degrees. Noise-free, the closed form returns $f_x = f_y = 1000.00$, principal point (640.00, 360.00) and zero skew: the algebra is exact.

Real corners are noisy. Adding 0.3 px of Gaussian noise to every corner and repeating 300 times with random views tilted 20 to 50 degrees and 400 to 600 mm away shows how the focal length scatters with the number of views (the OpenCV tutorial asks for at least 10):

**Animation: Spread of the recovered focal length (1 sd, px; true 1000)**
1. Closed form only: the focal length's standard deviation is 63.5 px with 3 views (and 3 of 300 trials failed outright), 10.1 px with 10 and 6.9 px with 20.
2. After Levenberg-Marquardt (calibrateCamera on the same points): 28.4, 8.6 and 5.8 px. Refinement helps most when data are scarce; more views help everywhere.

**Tilt is not optional.** Zhang proves that a view parallel to an earlier one (the plane moved, or spun about its normal) adds no new constraint. In Zhang's simulation (3 views, 0.5 px noise, 100 trials each), 40 percent of trials failed at 5 degrees of tilt, nearly the degenerate parallel case, and accuracy was best around 45 degrees, with a caveat: real foreshortening makes corners less precise as tilt grows, which it left out. The script reproduces the low-tilt end (10 views of a 4x4 grid 400 to 600 mm away, a fixed 0.3 px of noise): the 90th percentile focal error is 623 px at 0 to 5 degrees, 45.6 px at 5 to 15 and 14.5 px at 20 to 50, at the same 0.38 px RMS. OpenCV's [interactive calibration tutorial](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/calib3d/interactive_calibration/interactive_calibration.markdown) warns about the other end: do not show the pattern at sharp angles; its app drops a view whose estimated pitch or yaw exceeds 40 degrees, to keep the solve well conditioned. Neither number is a target, and a small RMS does not show the parameters are right.

$$
x_{d} = x\,(1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + 2 p_1 x y + p_2 (r^2 + 2x^2)
$$
*OpenCV's distortion model in normalized coordinates (x = X/Z, r^2 = x^2 + y^2): distorted x is x(1 + k1 r^2 + k2 r^4 + k3 r^6) plus tangential terms. Radial k1, k2, k3 bend straight lines, more far from the center; tangential p1, p2 come from a lens not parallel to the sensor. y is analogous.*

This polynomial is commonly called the Brown-Conrady model, after Duane Brown's 1966 work building on Conrady's. OpenCV also offers rational ($k_4$ to $k_6$), thin prism and tilted-sensor terms, enabled by flags. Its docs add a sanity check: real radial distortion is monotonic, and a fitted model that is not is a failed calibration even if it looks good near the center.

**Normalized coordinates** are pixels with the intrinsics divided out: $x = (u - c_x)/f_x$ and $y = (v - c_y)/f_y$, which by the pinhole model equal $X/Z$ and $Y/Z$. Distance from the center is then measured in units of the focal length: with $f = 1000$ px, a point 200 px from the center has $r = 200/1000 = 0.2$. Keeping only $k_1$, the radius becomes $r(1 + k_1 r^2)$, so the point moves by $k_1 r^3$ in normalized units, and multiplying by $f$ turns that into pixels: a shift of $f k_1 r^3$.

**Animation: Radial distortion shift versus distance from center**
1. With only k1 = -0.1 (negative k1 pulls points toward the center, barrel distortion; illustrative value) and f = 1000 px, a point 200 px from center is r = 0.2 and moves f k1 r^3 = 1000 x 0.1 x 0.008 = 0.8 px; at 400 px it moves 6.4 px.
2. At 600 px from center the shift is 21.6 px. Shift grows as r cubed, so a marker near the image edge is far more distorted than one in the middle.
3. Distortion is not a homography: it bends straight card edges. Undistort first (cv.undistort or undistortPoints), then fit H.

**What distortion does to a measurement** (script). A camera looks straight down from 400 mm, $f = 1000$ px, with only $k_1 = -0.1$ (illustrative). A 50 mm marker has a 70 mm bolt 40 to 110 mm to its right, and the pair is slid across the frame. Fitting $H$ to the raw, distorted corners and measuring the bolt:

**Animation: Bolt length error without undistortion (true 70 mm)**
1. Raw pixels read 69.26, 68.91, 68.50 and 68.02 mm as the bolt's far end moves from 273 to 623 px from the image center: errors of 0.74 to 1.98 mm, growing toward the edge.
2. Undistorting the corner and endpoint pixels first (undistortPoints with the true coefficients) gives 70.000 mm in every position. The plane is flat; only the lens bent it.

**Coverage decides where the model is valid.** Distortion is estimated only where corners were seen. With a 9x6 chessboard, $k_1 = -0.1$, 0.3 px noise and every view tilted 15 to 45 degrees, the script calibrates 30 times from 12 views 850 to 1000 mm away, kept within 149 px of the center, and 30 times from 12 views 420 to 600 mm away reaching the frame edges. Both give an RMS of 0.41 px. But the centered set recovers a median $k_1$ of $-0.009$ instead of $-0.1$, and its correction near the image corner (where the true correction is 44.9 px) is off by a median 705 px, because the polynomial is extrapolated; even 200 px from center it is off by 5.0 px. The covering set recovers $k_1 = -0.099$ and is off by 0.12 px at 200 px, 0.46 px at 400 px and 2.1 px at the corner. The interactive calibration tutorial asks for the same: cover the image plane uniformly.

**A full run on rendered photos.** The code below calibrates from 12 synthetic photos of the chessboard (blur, noise and the $k_1 = -0.1$ lens). It reports an RMS of 0.044 px, $f_x$ = 995.9 with a standard deviation of 2.7 px from `calibrateCameraExtended`, $c_y$ = 364.3 with 3.0, and $k_1 = -0.0992$; the truth (1000, 360) is within about 1.5 standard deviations. These renders are cleaner than real photos, so read RMS relative to your corner noise, not as a target.

Two deliberate faults show what to look for. A 13th photo taken after the focal length changed by 3 percent (a refocus) has the worst per-view error, 0.090 px, and drags $f_x$ to 1006.6 and $c_y$ to 349.0: drop views that stand out. Forcing the distortion terms to zero makes the RMS jump 15 times, to 0.65 px, with $f_x$ = 943.7: an RMS far above corner noise means the model is wrong.

```
import cv2, numpy as np, glob

cols, rows, square = 9, 6, 25.0                      # inner corners, mm
objp = np.zeros((rows * cols, 3), np.float32)
objp[:, :2] = np.mgrid[0:cols, 0:rows].T.reshape(-1, 2) * square
crit = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)

obj_pts, img_pts = [], []
for f in sorted(glob.glob("boards/view*.png"))[:12]:
    g = cv2.imread(f, cv2.IMREAD_GRAYSCALE)
    ok, c = cv2.findChessboardCorners(g, (cols, rows), None)
    if ok:
        c = cv2.cornerSubPix(g, c, (11, 11), (-1, -1), crit)
        obj_pts.append(objp); img_pts.append(c)

rms, K, dist, rvecs, tvecs, sd_in, sd_ex, per_view = cv2.calibrateCameraExtended(
    obj_pts, img_pts, g.shape[::-1], None, None)
print("RMS px:", round(rms, 3))
print("fx fy cx cy:", K[0, 0].round(1), K[1, 1].round(1), K[0, 2].round(1), K[1, 2].round(1))
print("sd of fx fy cx cy:", sd_in.ravel()[:4].round(2))
print("k1 k2 p1 p2 k3:", dist.ravel().round(4))
print("worst view:", per_view.argmax(), per_view.max().round(3))
```
*Run on the 12 rendered photos it prints RMS 0.044, fx fy cx cy 995.9 997.0 641.0 364.3, sd 2.7 1.97 0.36 3.04, k1 k2 p1 p2 k3 -0.0992 -0.0022 -0.0005 0.0003 0.008, worst view 1 at 0.079 px. For real work the ArUco calibration tutorial recommends ChArUco corners.*

> **key:** A low RMS only says the model fits the photos you took. What makes the parameters right elsewhere is coverage: views tilted well away from parallel, and corners reaching the image edges. How steep to go is where the sources differ (Zhang's best 45 degrees held corner noise fixed; OpenCV's app drops views past 40), so judge steep views by their per-view error. Then keep the optics fixed: the calibration holds only until focus or zoom changes.

**Quiz:** After calibrating a phone camera, the app lets the camera autofocus between shots. Why might measurements drift?
A. Autofocus changes the ArUco dictionary
B. Autofocus re-orders the detected corners
C. Refocusing has no effect on geometry, so they should not drift
D. Refocusing changes the optics, so the calibrated intrinsics and distortion may no longer match

*Answer:* D. Refocusing changes the optics, so the calibrated intrinsics and distortion may no longer match. The OpenCV ArUco tutorial says calibration is valid unless the camera optics are modified, giving a change of focus as the example. A homography-only pipeline is less affected because it refits H from the marker in every photo, but undistortion still uses the stored coefficients.

**Quiz:** Your calibration reports an RMS of 0.2 px, but all 15 photos show the board flat-on and small in the middle of the frame. You then measure an object near the image corner after undistorting. What should you expect?
A. Accurate results, since 0.2 px RMS is excellent
B. Accurate results near the corner, but wrong ones near the center
C. Wrong results only if the object is tilted
D. Possibly large errors: the distortion polynomial was never constrained near the corner, and flat-on views also leave the focal length poorly determined

*Answer:* D. Possibly large errors: the distortion polynomial was never constrained near the corner, and flat-on views also leave the focal length poorly determined. RMS is computed only on the corners you photographed. In the script, centered views gave the same RMS as covering views but a corner correction off by hundreds of pixels, and near-parallel views gave focal errors of hundreds of pixels at an unchanged RMS. Recalibrate with tilted views that reach the edges.

## Lesson 6: Camera pose from four corners: solvePnP and IPPE

With $K$ and the distortion coefficients from lesson 5, a marker's four corners give more than a plane-to-plane map: they give the camera's position and orientation relative to the marker, its **pose**. Pose is what lets you draw on the marker in augmented reality, and what lesson 8 uses to measure things that are not on the marker's plane.

Recall normalized coordinates: $x = (u - c_x)/f_x$ and $y = (v - c_y)/f_y$ equal $X/Z$ and $Y/Z$ for an undistorted pixel. Once $K$ is known, each pixel is a direction in space, and pose is the rotation and translation that line the known corners up with those directions.

**Pose.** With $K$ and distortion known, `cv::solvePnP` finds the rotation and translation (rvec, tvec) that best project known 3D points onto the detected pixels. PnP stands for Perspective-n-Point: recover the camera pose from n known 3D points and their pixels. rvec is the rotation as an axis-angle vector (its direction is the axis, its length the angle in radians) and tvec is where the origin of your object points (for a marker with centered points, its center) sits in camera coordinates. For a single square marker, the flag `SOLVEPNP_IPPE_SQUARE` (IPPE: Infinitesimal Plane-based Pose Estimation, a solver for flat targets) is a special case for marker pose. It takes exactly 4 object points, the corners of a square of side $s$ centered on the origin at height 0, listed clockwise from top-left. Each corner sits half a side from the center along both axes: top-left at $x = -s/2$, $y = s/2$, top-right at $x = s/2$, $y = s/2$, then bottom-right at $x = s/2$, $y = -s/2$ and bottom-left at $x = -s/2$, $y = -s/2$, all with $z = 0$. The ArUco tutorial stresses that tvec comes out **in the units you gave for the marker side**.

**Worked pose** (script). Give `solvePnP` the toy card's four whole-pixel corners, their millimeter positions with $z = 0$ and the toy $K$. The card is a rectangle, not a square, so the flag is `SOLVEPNP_IPPE` (any 4 or more coplanar points) rather than `SOLVEPNP_IPPE_SQUARE`. It returns rvec (2.4339, -0.0008, 0.0022) and tvec (-74.87, 22.77, 379.49) mm. The truth is rvec (2.4435, 0, 0): a rotation of 2.4435 rad = 140 degrees about the card's x axis, which is 180 degrees (turning to face the card) minus the 40 degree tilt. tvec is the card's bottom-left corner in camera coordinates, true (-75.00, 22.98, 380.72).

The camera center in card coordinates is $C = -R^{\top} t$. Its height above the table comes out 303.3 mm (true 306.4) and the tilt 40.55 degrees (true 40): whole-pixel corners on a card 207 px wide cost about 1 percent.

**Animation: Toy card pose: truth, solution 1, solution 2**
1. Ground truth: rotation angle 2.4435 rad, card corner 388.71 mm from the camera, camera 306.42 mm above the table, tilted 40 degrees. Reprojection error 0 by construction.
2. IPPE's first solution from whole-pixel corners: 2.4339 rad, 387.48 mm, height 303.26 mm, tilt 40.55 degrees, with an RMS reprojection error of 0.193 px.
3. IPPE always returns a second pose: here the camera on the far side of the card, tilted 40.74 degrees the other way, 300.13 mm up. Its error of 6.52 px rules it out clearly.

**The two-fold ambiguity.** For a flat target, OpenCV's `solvePnPGeneric` with the IPPE flags returns 2 solutions with their reprojection errors. Toby Collins, IPPE's first author, explains why: the problem is ambiguous when the target's projection is close to affine (nearly a parallel projection), which in practice happens when it is small in the image or far away. Then the pose and its mirror, with the plane tilted the other way, fit the corners almost equally well, and noise decides between them.

The script measures it: a 50 mm marker, 0.5 px corner noise, 1000 trials per setting, counting how often the lower-error solution is the mirror pose (which is off by about twice the tilt).

**Animation: How often IPPE_SQUARE's best solution is the mirror pose**
1. At 400 mm the marker is about 124 px wide: the mirror pose wins 15.6 percent of trials at 5 degrees of tilt, 0.2 percent at 10 and never beyond.
2. At 1000 mm it is 50 px wide and much closer to affine: 45.3, 36.0, 18.5, 10.5 and 4.0 percent. Small or distant markers give unreliable orientation.

> **warn:** Measuring on the marker's plane uses only the homography and never needs to pick a pose. Anything that uses rvec does: drawing in 3D, heights, the off-plane methods of lesson 8. Compare the two solutions' reprojection errors; when they are close (at 1000 mm the median ratio was about 1.5 for 5 to 10 degrees of tilt and 2 at 20 degrees), treat the orientation as unknown, and make the marker larger in the image or view it more obliquely.

**Predict:** You print a marker whose black square is 50 mm wide, but pass markerLength = 0.05 to the pose code. The camera is about 400 mm from the marker. What does tvec's length come out as?

*Answer:* About **0.4**, in meters, because the pose is in the same units as the marker side. Passing 50 would give about 400 (mm). Both are correct; the bug happens when one part of a pipeline assumes mm and another meters. Also note the side length is the black square, not the paper including the white margin.

**Quiz:** You only need to measure flat objects lying next to a marker, and your lens has negligible distortion near the image center. What is the minimum you need?
A. A full calibration with 10 or more chessboard views, then solvePnP
B. The marker's 4 detected corners and its physical side length, then a homography to mm
C. The camera's focal length from the phone's EXIF data (the camera metadata saved inside the photo file), then similar triangles
D. Two photos from different positions for stereo depth

*Answer:* B. The marker's 4 detected corners and its physical side length, then a homography to mm. For points on the marker's plane, the plane-to-image map is a homography and the 4 corners plus the known side length determine it. Intrinsics enter only when you need 3D pose or must remove lens distortion. A focal length alone does not give Z.

**Quiz:** A 30 mm marker is filmed from 1.5 m, nearly head-on. The AR overlay drawn from solvePnP's pose sometimes flips its tilt between frames, though the marker is detected every time. Most likely cause?
A. The marker is small and distant, so its projection is nearly affine and the mirror pose fits the corners about as well as the true one
B. The dictionary is too large
C. solvePnP needs at least 6 points and is guessing
D. The marker side length was given in the wrong units

*Answer:* A. The marker is small and distant, so its projection is nearly affine and the mirror pose fits the corners about as well as the true one. That is the two-fold planar ambiguity: IPPE returns both poses and noise picks between them. In the script, a 50 px marker (1000 mm away, 0.5 px noise) at 5 degrees of tilt picked the mirror pose 45 percent of the time. Wrong units scale tvec but do not flip the tilt; 4 coplanar points are enough for IPPE.

## Lesson 7: How wrong is it? Corner noise, out-of-plane height, pixels

With the method in place, the remaining question is precision. Four error sources dominate:

1. **Corner localization**: each corner pixel is a bit off, and H inherits that.
2. **Pixel quantization**: endpoints and corners are read on a grid.
3. **Lens distortion**: covered in lesson 5; undistort first.
4. **Out-of-plane geometry**: the object is not on the reference plane.

We size each one on the toy scene.

**Predict:** Move just one card corner by 1 pixel and refit H. The bolt is 70 mm, and the card spans about 210 px. How much do you expect the bolt's measured length to change: about 0.05 mm, about 0.3 mm, or more than 1 mm?

*Answer:* Up to **1.28 mm** (1.8 percent), when the top-right corner moves 1 px down: the bolt then reads 71.23 mm. A 1 px move of the same corner up gives 68.71 mm. The card is small in the image, so 1 px is a large fraction of its size, and the bolt lies outside the card, so the error is extrapolated.

**Animation: Worst bolt-length change from a 1 px shift of one corner**
1. Worst case over 4 shift directions (up, down, left, right) for each corner, bolt outside the card. TR matters most: the bolt's far end (142, 56) lies beyond the card's top-right corner, so H is extrapolated past it.
2. The same test for a 70 mm segment centered on the card along its diagonal: at most 0.24 mm, about 5 times smaller. Interpolating within the reference is much safer than extrapolating.

A Monte Carlo check (rerunning the measurement many times with random noise and looking at the spread) adds independent Gaussian (bell-curve) noise with a standard deviation of 0.5 px to every corner coordinate, about 0.71 px as a distance, close to the unrefined detector of lesson 4 (0.79 px). Over 20,000 trials the bolt length averages 69.96 mm with a standard deviation of **0.93 mm**. That is why the sub-pixel refinement of lesson 4 matters (0.25 px with SUBPIX on its renders).

**Quantization.** Near the bolt one pixel covers 0.38 to 0.57 mm of table, depending on direction and position. Rounding the bolt's endpoints alone moves the result from 70.02 to 69.95 mm here.

**Averaging and reporting.** If the corner noise in each photo is independent, the average of $n$ photos has a spread $1/\sqrt{n}$ times smaller. Rerunning the Monte Carlo in groups confirms it: 0.93 mm for one photo, 0.46 mm for the mean of 4, 0.31 mm for 9 and 0.23 mm for 16. So report a measurement as mean plus or minus spread, with the number of photos: 70.0 plus or minus 0.5 mm (standard error of the mean of 4 photos; each photo scatters by 0.93 mm).

Averaging removes only what varies from photo to photo. The rounding-induced 0.04 mm offset of the mean, an object above the plane, a wrong marker size or a biased corner detector are the same in every photo and survive any amount of averaging; lesson 9 measures one such bias.

**Animation: Spread of the mean bolt length versus photos averaged**
1. The toy Monte Carlo (0.5 px corner noise) has 0.93 mm spread per photo. Grouped means of 4, 9 and 16 photos land on the 1/sqrt(n) curve: 0.46, 0.31 and 0.23 mm.
2. Halving the spread costs 4 times the photos. Lowering the single-photo spread, for example with a marker larger in the frame, lowers the whole curve.

**Out of plane.** A homography is only correct for points on the card's plane. Suppose the camera looks straight down from $Z = 400$ mm and the thing you measure is a top surface $h = 20$ mm above the table, like the top of a box. That surface is at depth $Z - h = 380$ mm, so it is magnified by $f/380$ while the homography assumes $f/400$.

$$
L_{\text{measured}} = L \cdot \frac{Z}{Z - h} = 70 \cdot \frac{400}{380} = 73.68\text{ mm}, \qquad \text{error} = \frac{h}{Z-h} = 5.26\%
$$
*Similar triangles, head-on case: measured length equals true length times Z over (Z minus h), here 70 times 400 over 380 equals 73.68 mm, so the error is h over (Z minus h), 5.26 percent. The raised edge projects to the same pixels as a longer segment on the table.*

**Animation: Out-of-plane error versus height above the reference**
1. At Z = 400 mm, an object 20 mm above the plane reads 5.3 percent long: 73.68 mm for a true 70 mm. That is nearly 3 times the worst 1 px corner error (1.28 mm).
2. Errors grow fast: 10 mm gives 2.6 percent, 40 mm gives 11.1 percent at the same distance.
3. Moving the camera back to 1000 mm shrinks the 20 mm case to about 2 percent, but the marker gets smaller in the image, which raises the corner-noise error.

In the tilted toy scene, lifting the bolt 20 mm (keeping its plan position) makes it read **74.89 mm**, 7.0 percent long, more than the head-on formula's 5.3 percent. For a segment parallel to the plane the exact factor is $C_z/(C_z - h)$, where $C_z$ is the camera's height above the plane: 306.42 mm here, not the 400 mm viewing distance. 306.42/286.42 = 1.0698, and 70 x 1.0698 = 74.89 mm. Height also shifts where the bolt appears to lie on the table, but its length error is the same wherever it sits. In the head-on case $C_z = Z$ and this is the formula above. Lesson 8 uses this to remove the error.

> **tip:** Practical recipe: put the marker on the same surface as the edges you measure, close to the object, and as large in the frame as you can. Shoot roughly head-on, near the image center, unless you need the pose: near head-on, IPPE's mirror pose can win (lesson 6). Use sub-pixel corners, undistort if the lens is wide, and validate against a ruler. For tall objects, measure the base, put the marker at the height you care about, or correct with the camera's height (lesson 8).

**Quiz:** A fish lies on a dock and you place a marker beside it. The fish's back is about 30 mm above the dock and the phone is 500 mm away, held head-on. Measuring nose to tail along the outline seen from above, roughly how far off might you be?
A. Under 0.5 percent, because the marker corrects perspective
B. About 2 percent short, because raised parts look smaller
C. Up to about 6 percent long for points at the back's height, since 30 / (500 - 30) is about 6.4 percent
D. About 30 percent long, equal to the ratio of heights

*Answer:* C. Up to about 6 percent long for points at the back's height, since 30 / (500 - 30) is about 6.4 percent. The homography is valid only on the dock plane. Points 30 mm up are magnified by 500/470, about 6.4 percent. Nose and tail are probably closer to the dock than the back, so the real error is somewhere between 0 and that bound.

**Quiz:** Your measured lengths have about 1 mm of scatter between photos. Which change most directly reduces corner-noise error?
A. Switch from a homography to the pixels-per-mm ratio
B. Print a larger marker and place the object within or close to its footprint
C. Increase JPEG compression to reduce noise
D. Use a marker dictionary with more IDs

*Answer:* B. Print a larger marker and place the object within or close to its footprint. A 1 px corner error is a smaller fraction of a larger marker, and objects inside the reference footprint are interpolated, not extrapolated (0.24 mm versus 1.28 mm in the toy). Dictionary size affects ID confusion, not corner accuracy.

## Lesson 8: Measuring off the reference plane: rays, heights and vanishing points

Lesson 7 showed the cost of height: the toy bolt raised 20 mm reads 74.89 mm instead of 70. Real objects have height, like the top of a box or the back of a fish, so this lesson shows how to measure them properly from one calibrated photo, and what to do when the height itself is unknown.

The tool is the **ray**. A pixel does not record a point, it records a direction: every 3D point along one line through the camera center lands on that pixel. With $K$ and the pose from lesson 6 you can write that line in marker coordinates, then pick the point on it at the height you know.

In camera coordinates the ray of pixel $(u, v)$ points along $K^{-1}(u, v, 1)^{\top}$, the normalized coordinates with a 1 appended. Rotating that into marker coordinates gives $d = R^{\top}K^{-1}(u, v, 1)^{\top}$, and the ray starts at the camera center $C = -R^{\top}t$. Points on it are $C + s\,d$ for $s > 0$. The ray meets the plane $z = h$, parallel to the marker at height $h$, where its z coordinate equals $h$:

$$
s = \frac{h - C_z}{d_z}, \qquad P = C + s\,d
$$
*Ray-plane intersection. C_z is the camera's height above the marker plane and d_z the vertical part of the ray direction (negative for a camera looking down), so s comes out positive.*

**Animation: The lifted bolt, measured on the plane z = 20 mm**
1. The pose (here from the exact card corners) puts the camera center at (75.00, -227.12, 306.42) mm: 306.42 mm above the table.
2. The lifted bolt's near end is at pixel (708.42, 387.71). Its ray points along (0.0684, 0.6216, -0.7839) in table coordinates: forward and down.
3. Going down from 306.42 mm to 20 mm takes s = (20 - 306.42) / -0.7839 = 365.40, landing at (100.00, 0.00, 20.00): exactly the bolt's end.
4. The far end, pixel (806.92, 278.35), gives s = 401.39 and (142.00, 56.00, 20.00). The length is 70.00 mm; the table homography said 74.89.

**A shortcut for flat things at a known height.** Projecting the plane $z = h$ onto the table from the camera center is a uniform scaling by $C_z/(C_z - h)$. So any length measured through the table homography is too long by exactly that factor, wherever the object lies: multiply by $(C_z - h)/C_z$ = 286.42/306.42 and 74.89 becomes 70.00 mm. You still need the pose, but only for $C_z$.

With whole-pixel rounding of the card corners and the bolt's endpoints, the ray method gives 70.73 mm against the homography's 75.18 mm: the method removes the height error, and the remaining 1 percent comes from the coarse corners.

**Animation: Measured length versus the height you assume**
1. Assuming h = 0 reproduces the plain homography, 74.89 mm. The true height, 20 mm, gives 70.00 mm.
2. Guess the height wrong and the error is linear: every 5 mm of error moves the result 1.22 mm (10 mm gives 72.44, 30 mm gives 67.56).
3. A camera higher above the table flattens the line: the same height error costs less, but the marker shrinks in the image. Simplified: the 74.89 reading is held fixed here.

> **warn:** Off-plane methods inherit every error in the pose. Using IPPE's mirror solution for the toy card (the second pose in lesson 6) turns the lifted bolt into 58.74 mm. Check that the chosen pose has clearly the lower reprojection error before trusting a height correction.

**When the height is unknown: single-view metrology.** Criminisi, Reid and Zisserman (1999) showed that distances between planes parallel to a reference plane can be measured from one image without knowing $K$ or the pose. Two things are needed from the image. A **vanishing point** is where the images of parallel 3D lines meet; here, the vertical vanishing point $v$, where vertical edges converge. The **vanishing line** $l$ of a plane is where all of that plane's parallel line families vanish, the horizon of a floor.

You already have $l$: it is the bottom row of lesson 3's image-to-millimeter $H$, the row that computes $w$. Where $w = 0$ the table maps to infinity. From the toy's whole-pixel corners that row is (0, 0.001136, 1), so $l$ is the image row $v = -880.0$, above the frame; with exact corners, $-831.8$. Heights then follow from the paper's equation (4), with one unknown scale $\alpha$:

$$
\alpha Z = \frac{-\lVert \mathbf{b} \times \mathbf{t} \rVert}{(\hat{\mathbf{l}} \cdot \mathbf{b})\, \lVert \mathbf{v} \times \mathbf{t} \rVert}
$$
*Criminisi, Reid and Zisserman's height formula. b and t are the image points (homogeneous) of a base on the plane and the top straight above it, l-hat the normalized vanishing line, v the vertical vanishing point. One reference of known height fixes alpha.*

**Worked example** (script, toy camera). A 50 mm marker stands upright on the table as the reference: its edge runs from base (382, 341) to top (355, 252) in whole pixels. A box 80 mm tall stands to the right, base (825, 341), top (857, 189). The vertical vanishing point is the least-squares intersection of three vertical edges: (642.5, 1198.6), below the frame (true (640.0, 1199.1)). The reference gives $\alpha$, and the box comes out **80.0 mm**.

The calibrated alternative maps the box's base pixel to the table with $H$, then slides up the vertical from there until it projects onto the top pixel; from the same whole-pixel data it gives 79.06 mm, because the pose from the small card is slightly off. Over 5000 trials with 0.5 px noise on every point, single-view metrology gives 80.00 plus or minus 1.72 mm and the calibrated method 79.98 plus or minus 0.69 mm. The paper's own example measures a person at 178.8 cm whose true height is 180 cm.

**Animation: Box height spread with 0.5 px noise (true 80 mm)**
1. Both are unbiased here (means 80.00 and 79.98 mm). Single-view metrology spreads 1.72 mm, because its vanishing point comes from three short vertical edges.
2. It needs no calibration, though: only a vanishing line, a vertical vanishing point and one known height. Use it when K is unknown, and prefer the calibrated method when it is not.

**When one photo is not enough.** Every method here needs a visible base on the reference plane, or a known height, or a known reference standing upright. An object with no visible contact point and no known height cannot be sized from one image. Then take a second photo from another position and triangulate, or use a sensor that measures depth. Recovering many camera poses and 3D points from many photos is structure from motion, which tools such as COLMAP implement.

**Quiz:** solvePnP on a marker gives a camera height of 300 mm above the table. A round lid lies flat on top of a jar 30 mm tall, and its diameter reads 60.0 mm through the table homography. What is its true diameter?
A. 66.0 mm, because raised things look smaller
B. 54.0 mm, multiplying by (300 - 30) / 300
C. 60.0 mm, since the homography already removed perspective
D. 54.5 mm, multiplying by 300 / 330

*Answer:* B. 54.0 mm, multiplying by (300 - 30) / 300. The lid is at h = 30 mm, so the table-plane reading is the true size scaled up by C_z / (C_z - h) = 300 / 270. Undo it: 60.0 x 270 / 300 = 54.0 mm. The homography removes perspective only for the table plane; 300/330 scales the wrong way round.

**Quiz:** You have one uncalibrated photo of a room. Which set of inputs lets single-view metrology give a cabinet's height?
A. The focal length from EXIF and the camera's height
B. Two photos of the cabinet from different positions
C. Only the cabinet's top and bottom pixels
D. The floor's vanishing line, the vertical vanishing point, the cabinet's base and top pixels, and one object of known height standing on the floor

*Answer:* D. The floor's vanishing line, the vertical vanishing point, the cabinet's base and top pixels, and one object of known height standing on the floor. Criminisi, Reid and Zisserman need the reference plane's vanishing line and a vanishing point for the measuring direction; that gives heights up to one scale, which a single known height fixes. No intrinsics or pose are needed. Two photos is a different method, triangulation.

## Lesson 9: From pixels to an outline: measuring a photo end to end

Every lesson so far was handed the bolt's endpoint pixels. A real app has to find them. This lesson builds the whole program, from a photo to millimeters, and measures how well it does on rendered photos where the true sizes are known exactly.

The plan: detect the marker, undistort, map the plane to a top-down image at a chosen number of pixels per millimeter, separate the object from the table, trace its outline, and measure the outline.

**Animation: Photo to millimeters**
1. Find the marker and its 4 corners with sub-pixel refinement, then remove lens distortion from both the corners and the image using the calibration.
2. Fit H from the undistorted corners to marker millimeters, then warp the whole photo into a top-down canvas where every pixel is 0.2 mm of table.
3. Threshold the canvas, blank out the marker's known square, trace the outlines and measure each one in canvas pixels, then divide by 5 (lengths) or 25 (areas).

**Measuring in the rectified image is the same as mapping points through $H$.** `warpPerspective` with $T H$, where $T$ scales millimeters to canvas pixels (5 per mm here) and flips y so the canvas reads like an image, puts each table point at a known canvas pixel. A distance of 350 canvas pixels is therefore 70 mm. The warp interpolates; it cannot add detail the photo lacks. At 450 mm the photo has about $f/Z$ = 2.2 px per mm, so a 5 px per mm canvas is upsampled, which helps only by making the outline smoother to trace.

**Segmenting.** Here the object is dark on a lighter table, so Otsu's threshold (from the prerequisite course) separates them; for cluttered scenes a segmentation model would supply the mask instead. The marker's black square would pass the threshold too, but its position in millimeters is known, so it is blanked out.

**Measuring an outline.** `findContours` traces each blob's boundary as a list of pixel centers. `minAreaRect` returns the smallest rectangle, at any rotation, that encloses those points; its long and short sides, divided by the pixels per mm, are length and width. For area, every canvas pixel is $(1/5)^2 = 0.04$ mm$^2$, so area in mm$^2$ is the pixel count divided by $(\text{px per mm})^2$: the bar in the first photo fills 26,191 pixels, and 26,191 / 25 = 1047.64 mm$^2$.

`contourArea` is not quite the same thing: per the OpenCV docs it applies Green's formula to the contour polygon (for a polygon, the shoelace sum of cross products of consecutive vertices), and that polygon runs through the boundary pixels' centers, half a pixel inside the blob's edge. On these photos it reads about 1.5 percent lower than the pixel count.

```
import cv2, numpy as np
K = np.array([[1000., 0, 640], [0, 1000., 360], [0, 0, 1]]); dist = np.array([-0.1, 0, 0, 0, 0])
S, PPM, X0, Y1, W, Hc = 50.0, 5.0, -40, 50, 900, 600   # marker mm, canvas px/mm, extent
mk = np.float32([[-S/2, S/2], [S/2, S/2], [S/2, -S/2], [-S/2, -S/2]])

img = cv2.imread("photo.png", cv2.IMREAD_GRAYSCALE)
p = cv2.aruco.DetectorParameters(); p.cornerRefinementMethod = cv2.aruco.CORNER_REFINE_SUBPIX
det = cv2.aruco.ArucoDetector(cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50), p)
corners, ids, _ = det.detectMarkers(img)
c = cv2.undistortPoints(corners[0], K, dist, P=K).reshape(4, 2)   # ideal pixels
H = cv2.getPerspectiveTransform(c.astype(np.float32), mk)         # pixels to mm
T = np.array([[PPM, 0, -X0*PPM], [0, -PPM, Y1*PPM], [0, 0, 1]])   # mm to canvas, y down
top = cv2.warpPerspective(cv2.undistort(img, K, dist), T @ H, (W, Hc))

_, bw = cv2.threshold(top, 0, 255, cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU)
o, q = (int(-X0*PPM), int(Y1*PPM)), int((S/2 + 13) * PPM)         # hide marker + paper
cv2.rectangle(bw, (o[0] - q, o[1] - q), (o[0] + q, o[1] + q), 0, -1)
bw = cv2.morphologyEx(bw, cv2.MORPH_OPEN, np.ones((3, 3), np.uint8))
cnts, _ = cv2.findContours(bw, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)
for cn in sorted(cnts, key=cv2.contourArea, reverse=True)[:2]:
    _, (w, h), _ = cv2.minAreaRect(cn)
    m = np.zeros_like(bw); cv2.drawContours(m, [cn], -1, 255, -1)
    n = np.count_nonzero(m)
    print(f"L {max(w,h)/PPM:.2f}  W {min(w,h)/PPM:.2f}  area {n/PPM**2:.2f} mm2 ({n} px)")
```
*The whole program. On the first test photo it prints L 70.26 W 15.04 area 1047.64 mm2 (26191 px) for the bar and L 24.80 W 24.80 area 493.16 mm2 (12329 px) for the disc.*

**The lab** (script). Ten synthetic photos, each rendered by supersampling a known scene through a known camera ($f$ = 1000 px, principal point (640, 360), $k_1 = -0.1$), with 1 px blur and noise: a 50 mm `DICT_4X4_50` marker, a dark flat bar 70 by 15 mm and a disc 25 mm across. The camera tilt ranges from 20 to 43 degrees and the distance from 407 to 496 mm, with random turns and positions in the frame. The same program measures each photo three ways: as written; without undistortion; and with the true marker corners swapped in, which isolates everything after corner detection.

**Animation: Bar length in 10 rendered photos (mm, true 70)**
1. The full program: mean 70.22 mm, standard deviation 0.11 mm, every photo between 70.04 and 70.33. Precise, but every one reads long.
2. Skipping undistortion: mean 69.82 mm but spread 0.46 mm, from 68.89 to 70.41, depending on where in the frame the bar landed.
3. With the true corners: 69.94 plus or minus 0.02 mm. Segmentation and outline fitting cost only 0.06 mm, so the +0.28 mm offset in the first row comes from corner detection.

**The budget, measured against truth.** Bar length 70.22 plus or minus 0.11 mm and width 15.02 plus or minus 0.03 mm. Bar area 1046.1 mm$^2$ by pixel count (true 1050) and 1030.3 by `contourArea`. Disc diameter 24.77 plus or minus 0.06 mm (true 25): `minAreaRect` fits around boundary pixel centers, about one canvas pixel (0.2 mm) inside the edge across a diameter, and with true corners the disc still reads 24.81. Disc area 489.1 mm$^2$ by pixel count (true 490.87).

The corner detector's contribution, +0.28 mm on the bar, is the same sign in all 10 photos. The bar reaches 2.4 marker widths from the marker's center, so a small systematic corner shift, which makes the marker look slightly small and scales every length up by the same ratio, is extrapolated, as lesson 7 predicted. A constant offset like this is a bias, which averaging more photos does not shrink. Measuring a known object and subtracting the offset does, as does a larger marker nearer the object, or a ChArUco board. For edges, a finer canvas shrinks the half-pixel contour bias.

> **tip:** Before trusting the numbers, run the whole program on photos of objects whose sizes you know and report mean, spread and bias, as here. Real phone photos add things these renders do not: JPEG compression, rolling shutter, uneven light, shadows at the object's edge, and objects that are not flat. Expect larger errors, and measure them the same way.

**Quiz:** Your app's top-down canvas uses 4 px per mm, and a leaf's mask covers 12,000 canvas pixels. What is its area?
A. 3000 square mm, dividing the pixel count by 4
B. 750 square mm, dividing by 4 squared
C. 48,000 square mm, multiplying by 4
D. It cannot be known without the camera's focal length

*Answer:* B. 750 square mm, dividing by 4 squared. Each canvas pixel is 1/4 mm on a side, so 1/16 square mm in area: 12,000 / 16 = 750 square mm. The homography already converted the plane to millimeters, so the focal length is not needed for points on the plane.

**Quiz:** Ten photos of a 70.00 mm gauge block read 70.22 plus or minus 0.11 mm. A colleague proposes taking 100 photos instead of 10. What will that do?
A. Remove the 0.22 mm error, because averaging cancels errors
B. Make the error worse, because more photos add more noise
C. Shrink the uncertainty of the mean to about 0.01 mm, but leave the 0.22 mm bias in place
D. Nothing, since the spread is already below 0.2 mm

*Answer:* C. Shrink the uncertainty of the mean to about 0.01 mm, but leave the 0.22 mm bias in place. The standard error of the mean falls as 1/sqrt(n): 0.11 / 10, about 0.01 mm. But every photo reads long by the same amount, so the mean converges to 70.22, not 70.00. Fix a bias by calibrating it out with a known object or by removing its cause, here the corner detector's error extrapolated beyond a small marker.

## Sources

- [OpenCV tutorial: Detection of ArUco Markers](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/objdetect/aruco_detection/aruco_detection.markdown)
- [OpenCV-Python tutorial: Camera Calibration](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_calib3d/py_calibration/py_calibration.markdown)
- [OpenCV calib3d API docs (pinhole model, calibrateCamera, solvePnP, IPPE_SQUARE)](https://github.com/opencv/opencv/blob/4.x/modules/calib3d/include/opencv2/calib3d.hpp)
- [OpenCV tutorial: Basic concepts of the homography](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/features2d/homography/homography.markdown)
- [Garrido-Jurado et al. (2014), Automatic generation and detection of highly reliable fiducial markers under occlusion](https://doi.org/10.1016/j.patcog.2014.01.005)
- [Hartley and Zisserman, Multiple View Geometry in Computer Vision](https://www.robots.ox.ac.uk/~vgg/hzbook/)
- [ISO/IEC 7810 card sizes (ID-1: 85.60 x 53.98 mm)](https://en.wikipedia.org/wiki/ISO/IEC_7810)
- [Pinhole camera model](https://en.wikipedia.org/wiki/Pinhole_camera_model)
- [Zhang (1998, 2000), A Flexible New Technique for Camera Calibration, MSR-TR-98-71](https://web.archive.org/web/2023/https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr98-71.pdf)
- [OpenCV tutorial: Detection of ChArUco Boards](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/objdetect/charuco_detection/charuco_detection.markdown)
- [OpenCV tutorial: Calibration with ArUco and ChArUco](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/objdetect/aruco_calibration/aruco_calibration.markdown)
- [OpenCV aruco_detector.hpp (DetectorParameters defaults, corner refinement methods)](https://github.com/opencv/opencv/blob/4.x/modules/objdetect/include/opencv2/objdetect/aruco_detector.hpp)
- [OpenCV aruco_dictionary.cpp (Hamming distance over 4 rotations, maxCorrectionBits)](https://github.com/opencv/opencv/blob/4.x/modules/objdetect/src/aruco/aruco_dictionary.cpp)
- [Wang and Olson (2016), AprilTag 2: Efficient and robust fiducial detection](https://april.eecs.umich.edu/papers/details.php?name=wang2016iros)
- [Collins, IPPE reference implementation and notes on the two-fold pose ambiguity](https://github.com/tobycollins/IPPE)
- [Criminisi, Reid and Zisserman (1999), Single View Metrology](https://www.robots.ox.ac.uk/~vgg/publications/1999/Criminisi99/criminisi99.pdf)
- [OpenCV imgproc.hpp (cornerSubPix, minAreaRect, contourArea)](https://github.com/opencv/opencv/blob/4.x/modules/imgproc/include/opencv2/imgproc.hpp)
- [Distortion (optics): the Brown-Conrady model](https://en.wikipedia.org/wiki/Distortion_(optics))
- [OpenCV tutorial: Interactive camera calibration application](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/calib3d/interactive_calibration/interactive_calibration.markdown)
- [OpenCV interactive-calibration frameProcessor.cpp (rejects views with pitch or yaw over 40 degrees)](https://github.com/opencv/opencv/blob/4.x/apps/interactive-calibration/frameProcessor.cpp)
- [OpenCV apriltag_quad_thresh.cpp (0.5 px pixel-center adjustment)](https://github.com/opencv/opencv/blob/4.x/modules/objdetect/src/aruco/apriltag/apriltag_quad_thresh.cpp)
