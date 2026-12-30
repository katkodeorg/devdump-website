# 3D Gaussian splatting: real-time radiance fields from photos

How 3DGS represents a scene as millions of anisotropic 3D Gaussians, projects them with EWA splatting, blends them with a sorting tile rasterizer, and fits them to photos with gradient descent and adaptive densification.

Applied AI · Advanced · 6 lessons · about 80 minutes · https://devdump.katkode.com/courses/3d-gaussian-splatting

Why it matters: Splats are fitted to photos by gradient descent on a loss.

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Explain why rasterizing explicit Gaussians is far faster than NeRF's per-ray network queries
- Compute a Gaussian's covariance from rotation and scales, and its 2D footprint via the projection Jacobian
- Compute front-to-back alpha compositing of sorted splats at one pixel, including transmittance
- Explain how the loss, clone, split, prune and opacity reset grow a scene from sparse SfM points
- Estimate per-Gaussian memory and weigh 3DGS against NeRF-style methods

## Lesson 1: Why radiance fields needed a rasterizer instead of ray marching

**Novel view synthesis** means: given photos of a static scene taken from known camera positions, render what a camera would see from a new position. A **radiance field** is the scene model behind most modern methods: a function that tells you, for any point in space, how dense it is and what color it emits toward a given direction.

Before 2023 the best-looking radiance fields were slow to train and very slow to render, and the fast ones looked worse. 3D Gaussian Splatting (Kerbl, Kopanas, Leimkuhler and Drettakis, SIGGRAPH 2023) was the first method to render unbounded real scenes (outdoor captures whose background reaches any distance, not one object in a box) at 1080p (1920 x 1080 pixels) in real time (at least 30 frames per second) with quality on par with the best slow method.

To see why the earlier methods were slow, look at **NeRF** (Mildenhall et al., 2020), short for neural radiance field. NeRF stores the scene inside a neural network: an MLP (8 fully connected ReLU layers, 256 channels each; a ReLU outputs the larger of 0 and its input) that maps a 3D position and a viewing direction to a density $\sigma$ and a color $\mathbf{c}$. The **density** is how likely a ray is to be stopped per unit of distance at that point: 0 in empty air, large inside a solid.

To color one pixel, NeRF shoots a ray through it, picks sample points along the ray (stepping along a ray like this is called **ray marching**), queries the MLP at every sample, and blends the results with the volume rendering formula below. In the paper, each ray takes 64 samples for a coarse network and then 64 + 128 = 192 samples for a fine network. The coarse pass spreads its 64 samples evenly to find roughly where the matter is; the 128 extra samples are then drawn where the coarse weights are high, and the fine network is queried at all 192 points.

$$
C = \sum_{i=1}^{N} T_i\,\big(1 - e^{-\sigma_i \delta_i}\big)\,\mathbf{c}_i, \qquad T_i = \exp\Big(-\sum_{j=1}^{i-1} \sigma_j \delta_j\Big)
$$
*NeRF volume rendering along one ray. Pixel color $C$ adds up each sample's color, weighted by $T_i$ times $1 - e^{-\sigma_i \delta_i}$, the chance the ray stops within that step. $\delta_i$ is the distance between samples; $T_i$ (transmittance) is how much light survives to sample $i$.*

**Predict:** Using NeRF's sampling (64 coarse queries plus 192 fine queries per ray), roughly how many MLP evaluations does one 1920 x 1080 frame need?

*Answer:* About **531 million**: $1920 \times 1080 = 2{,}073{,}600$ rays, times $64 + 192 = 256$ network queries per ray, is $530{,}841{,}600$ evaluations of an 8-layer MLP.

Most of those samples land in empty space or behind surfaces. NeRF training also needed 100k to 300k iterations, about 1 to 2 days on one V100 GPU. No amount of tuning makes this real time at 1080p; the representation itself has to change.

**Alpha blending** is how graphics stacks semi-transparent layers: a layer with opacity $\alpha$ (0 for clear, 1 for solid) adds $\alpha$ times its color and lets $1 - \alpha$ of whatever is behind it show through. The 3DGS paper points out that NeRF's formula is the same image formation model as alpha blending of sorted, semi-transparent points: if you write $\alpha_i = 1 - e^{-\sigma_i \delta_i}$, NeRF becomes $C = \sum_i \mathbf{c}_i \alpha_i \prod_{j<i}(1-\alpha_j)$.

Why that $\alpha_i$: with constant density $\sigma$ over a step of length $\delta$, every small piece of the step stops the same fraction of the light still left, so the light that gets through decays exponentially to $e^{-\sigma\delta}$, and $1 - e^{-\sigma\delta}$ is the fraction stopped. Since $1-\alpha_j$ is $e^{-\sigma_j\delta_j}$, multiplying $1-\alpha_j$ over the samples in front multiplies their exponentials, which adds their exponents, and gives exactly NeRF's $T_i$. What differs is how you find the things to blend.

NeRF must *search* along every ray for where the matter is, because its scene is *implicit*: it exists only as network weights, and you learn what is at a point only by querying it. 3DGS stores the matter *explicitly* as millions of small, colored, semi-transparent 3D Gaussian blobs (a Gaussian is the bell curve from statistics, here stretched into a soft ellipsoid; lesson 2 gives its formula). To render, it projects each blob onto the screen as a 2D ellipse (a **splat**) and blends the splats in depth order, the way a GPU rasterizer draws triangles. A **rasterizer** turns each shape into the pixels it covers, working shape by shape instead of ray by ray. No neural network runs at render time.

One tool before the pipeline. **Structure from motion** (SfM) works out, from the photos alone, where each camera was and which way it faced (its **pose**), by matching the same scene points across photos and solving for the geometry. **COLMAP** is a widely used open-source SfM program.

**Animation: The 3DGS pipeline: from photos to a trained splat scene**
1. Preprocessing: structure from motion (SfM) with COLMAP estimates each photo's camera pose and, as a side effect, a sparse 3D point cloud.
2. Each SfM point becomes one 3D Gaussian. Rendering projects every Gaussian to a 2D splat and a tile-based rasterizer blends the splats into an image.
3. Training compares the render with the real photo from the same camera. The rasterizer is differentiable, so gradients flow back to every Gaussian's parameters.
4. Every 100 iterations, adaptive density control adds Gaussians where the scene is under-covered and removes near-transparent ones, so the count grows from thousands to millions.

**Mip-NeRF360** (Barron et al., 2022) is a NeRF successor built for unbounded 360 degree captures; its name comes from its predecessor Mip-NeRF, which borrowed the idea of mipmaps (prefiltered textures that avoid jagged artifacts). The paper's headline numbers (Table 1, averaged over the Mip-NeRF360 dataset of 9 real scenes, rendered on an A6000 GPU) show both sides of the trade.

**PSNR** (peak signal-to-noise ratio) measures pixel accuracy against held-out test photos, in decibels (dB); higher is better. With pixel values scaled to 0 to 1, it is $10 \log_{10}(1/\text{MSE})$, where MSE (mean squared error) is the average of the squared pixel differences between render and photo. The decibel scale is logarithmic: every 10 dB means 10 times less squared error, and 27.21 dB is an MSE of about 0.0019, a root mean square pixel error of about 0.044, or 4.4 percent of the full range.

Mip-NeRF360, the quality leader at the time, trained for 48 GPU-hours (12 hours on 4 A100s) and rendered at 0.06 FPS. 3DGS after 30,000 iterations reached 27.21 dB versus Mip-NeRF360's 27.69 dB while rendering at 134 FPS, after about 42 minutes of training. Two more metrics judge what the eye sees. **SSIM** (structural similarity index) compares local brightness, contrast and structure; it is 1 for identical images, and higher is better. **LPIPS** (learned perceptual image patch similarity, lower is better) compares the two images through the features of a pretrained image network, which tracks what people notice better than raw pixel error. On both, 3DGS scored slightly better than Mip-NeRF360 on that dataset.

The chart also shows the fast methods of the time. **Plenoxels** (2022) stores density and color in a sparse voxel grid with no neural network at all. **InstantNGP** (2022, INGP in the chart; NGP stands for neural graphics primitives) keeps a tiny MLP but feeds it from a multiresolution hash grid of learned features, which makes each query cheap.

**Animation: Speed and quality on the Mip-NeRF360 scenes (paper Table 1)**
1. Render speed in frames per second. Mip-NeRF360's 0.06 FPS is too small to see; both 3DGS configurations exceed 130 FPS.
2. PSNR in dB on held-out views. Fast prior methods (Plenoxels, InstantNGP) trail; 3DGS at 30K iterations is within 0.5 dB of Mip-NeRF360.
3. Training time in minutes: 48 GPU-hours (2880 min) for Mip-NeRF360 versus about 6 and 42 minutes for 3DGS. Its 48 GPU-hours were 12 hours of wall-clock time on 4 A100s.

> **key:** 3DGS keeps NeRF's blending formula but replaces the implicit neural field with explicit primitives. Explicit primitives can be projected and rasterized, so rendering cost scales with the number of splats that touch a pixel, not with hundreds of network queries per ray.

**Quiz:** A colleague says 3DGS is fast because it uses a smaller neural network than NeRF. What is the more accurate explanation?
A. It uses a hash grid to make the MLP queries cheaper, like InstantNGP
B. It renders at lower resolution and upsamples the result
C. It has no network at render time: explicit Gaussians are projected and alpha blended by a sorting rasterizer
D. It skips the transmittance term, so each sample is independent

*Answer:* C. It has no network at render time: explicit Gaussians are projected and alpha blended by a sorting rasterizer. 3DGS has no neural network at all. The scene is a list of Gaussians with stored parameters, and rendering is projection plus sorted alpha blending. The blending formula still includes transmittance; it is the same image formation model as NeRF.

## Lesson 2: Anatomy of a Gaussian: position, covariance, opacity, SH color

Each primitive is a 3D Gaussian: a fuzzy ellipsoid whose influence falls off smoothly from its center. It is defined by a **mean** $\mu$ (the center position) and a $3 \times 3$ **covariance matrix** $\Sigma$ that sets its size, stretch and orientation. A covariance matrix generalizes variance to several axes: its diagonal entries are the variances along x, y and z (each a squared spread), and an off-diagonal entry says how much two coordinates vary together, which is what tilts the ellipsoid. Its influence at a point $x$ is:

$$
G(x) = \exp\Big(-\tfrac{1}{2}(x-\mu)^{\top}\Sigma^{-1}(x-\mu)\Big)
$$
*Equal to 1 at the center and decaying in every direction. In one dimension, with $\Sigma = \sigma^2$, it is the bell curve $e^{-(x-\mu)^2/2\sigma^2}$: the inverse of $\Sigma$ measures distance in units of spread. In rendering, $G$ is multiplied by the Gaussian's learned opacity to get its alpha.*

Why not just let gradient descent learn the 6 free numbers of the symmetric matrix $\Sigma$? A covariance matrix only means something if it is **positive semi-definite**: the variance along every direction $v$, which is $v^\top \Sigma v$, is at least 0 (no negative variances along any axis). A raw gradient step can easily break that, and the Gaussian becomes invalid.

The paper instead stores two things that are always valid: a 3D **scale** vector $s$ and a **rotation** as a unit quaternion $q$ (4 numbers). A unit quaternion $(w, x, y, z)$ encodes a turn by angle $\theta$ about a unit axis $a$ as $w = \cos(\theta/2)$ and $(x, y, z) = \sin(\theta/2)\,a$; any 4 numbers, divided by their length, give a valid rotation, so gradient descent can move them freely. It builds the scaling matrix $S = \mathrm{diag}(s)$ (the diagonal matrix with $s$ on its diagonal) and the rotation matrix $R$ from $q$ (normalized first), and forms:

$$
\Sigma = R\,S\,S^{\top}R^{\top}
$$
*Any $\Sigma$ built this way is valid by construction: it is $M M^{\top}$ with $M = RS$. For any direction $v$, $v^{\top} M M^{\top} v$ is the squared length of $M^{\top} v$, so it is never negative. Scales give the ellipsoid's axis lengths; $R$ turns the axes.*

Let us see this in 2D on a small pixel grid (the same math with 2 axes). Equal scales give a round, **isotropic** Gaussian; unequal scales give an **anisotropic** one, stretched more in some directions than others. Take scales $s = (2, 0.75)$ pixels and a rotation of 30 degrees. Then $S S^{\top} = \mathrm{diag}(4, 0.5625)$, the variances along the ellipse's own axes (scales are standard deviations, so they get squared), and

$$
\Sigma = R_{30^\circ}\begin{pmatrix}4 & 0\\ 0 & 0.5625\end{pmatrix}R_{30^\circ}^{\top} = \begin{pmatrix}3.1406 & 1.4885\\ 1.4885 & 1.4219\end{pmatrix}
$$
*Off-diagonal terms appear because the axes are tilted: $\Sigma$ has 3.1406 and 1.4219 on the diagonal and 1.4885 off it. The determinant stays $4 \times 0.5625 = 2.25$: rotation does not change the area.*

**Animation: One 2D Gaussian's footprint on a 7 x 7 pixel grid**
1. Isotropic Gaussian, scales (1.25, 1.25): a round blob. Cells show G at each pixel offset from the center (rows are y, columns are x).
2. Scales (2, 0.75), no rotation: stretched along x, thin along y. Same formula, different S.
3. Rotate by 30 degrees: the ellipse tilts. Pixel (x=2, y=1) now gets 0.53 while (x=1, y=2) gets only 0.17, because the long axis (tilted 30 degrees) points almost straight at (2, 1).
4. Multiply by opacity 0.8 to get alpha per pixel. Cells with alpha below 1/255 (one step of an 8-bit color value) are masked: the official rasterizer skips them as invisible.

Two activation functions keep the stored numbers in a valid range while gradient descent moves them freely. Opacity is stored as a raw number passed through a **sigmoid**, $1/(1+e^{-x})$, so it stays in $[0, 1)$. Scales are stored as logs and passed through **exp**, so they stay positive. The quaternion is normalized before use. In the official code a new Gaussian starts with opacity 0.1. The optimizer that moves them is Adam (adaptive moment estimation, from the prerequisite course): gradient descent with momentum that also divides each parameter's step by the size of its recent gradients.

Color is the last piece. Real surfaces look different from different angles (shine, reflections), so each Gaussian stores color as **spherical harmonics** (SH): a set of basis functions over directions, like a Fourier series on a sphere. Band $l$ has $2l+1$ functions, and higher bands vary faster with direction, so they capture sharper highlights. Degree 3 means bands 0 through 3, so it uses $1 + 3 + 5 + 7 = 16$ coefficients per color channel, or **48 numbers** for RGB.

At render time the rasterizer evaluates the SH in the direction from the camera to the Gaussian. Band 0 is the view-independent base color; in the official code that color is $0.5 + 0.2821 \times$ the band-0 coefficient (0.2821 is the constant SH basis value $1/(2\sqrt{\pi})$, chosen so that its square, integrated over the whole sphere (area $4\pi$), gives exactly 1; the 0.5 offset makes a zero coefficient mean mid-gray), and the result is clamped at 0.

**Animation: Where one Gaussian's 59 numbers go**
1. Geometry needs only 11 floats: 3 for the mean, 4 for the quaternion, 3 for the log-scales, 1 for opacity.
2. Band 0 adds the base RGB color: 3 floats. With only this, the Gaussian has the same color from every direction.
3. Bands 1 to 3 add 45 floats for view-dependent color. Total 59 floats, and 48 of them (81 percent) are color.

> **warn:** Opacity is not the alpha used in blending. Alpha at a pixel is opacity times the Gaussian's falloff $G$ at that pixel, so the same Gaussian contributes strongly at its center and almost nothing a few standard deviations away.

**Quiz:** A teammate proposes storing each Gaussian's covariance as 6 free numbers (the upper triangle) and optimizing them directly with Adam. What is the main risk?
A. Gradient steps can produce a matrix that is not positive semi-definite, which is not a valid Gaussian
B. 6 numbers cannot describe a rotated ellipsoid, so all Gaussians would be axis-aligned
C. Adam cannot optimize matrices, only vectors
D. It uses more memory than a quaternion plus a scale

*Answer:* A. Gradient steps can produce a matrix that is not positive semi-definite, which is not a valid Gaussian. A symmetric 3 x 3 matrix has exactly 6 free numbers and can describe any ellipsoid, but nothing stops an update from making a variance negative. Factoring as $RSS^{\top}R^{\top}$ guarantees validity. It also uses 7 numbers, not fewer.

**Quiz:** If you train with SH degree 1 instead of 3, how many floats does each Gaussian store?
A. 14
B. 23
C. 27
D. 59

*Answer:* B. 23. Degree 1 has $1 + 3 = 4$ coefficients per channel, so 12 color floats. Add 3 position, 4 rotation, 3 scale and 1 opacity: $12 + 11 = 23$.

## Lesson 3: Projecting Gaussians to splats and sorting them by tile

To draw a Gaussian, the renderer needs its 2D footprint on the screen. Perspective projection is not linear (it divides by depth), so a projected Gaussian is not exactly a Gaussian. **EWA splatting** (elliptical weighted average; Zwicker, Pfister, van Baar and Gross, 2001) solves this with a local linear approximation: around the Gaussian's center, replace the projection with its **Jacobian** $J$ (the matrix of first derivatives). A linear map turns a covariance into a sandwich: if $y = A x$, then the covariance of $y$ is $A\,\Sigma\,A^{\top}$, because each of the two factors of $(x-\mu)$ in the covariance's definition gets multiplied by $A$.

With the camera's view transform $W$ (the rotation from world axes to camera axes; its translation part moves only the center), the covariance in screen space is:

$$
\Sigma' = J\,W\,\Sigma\,W^{\top}J^{\top}
$$
*Paper Eq. 5. The sandwich rule applied twice: first $W$, then $J$. Keep the top-left 2 x 2 block of $\Sigma'$: that is the splat's 2D covariance in pixels.*

For a pinhole camera with focal length $f$ pixels, a point at camera coordinates $(t_x, t_y, t_z)$ lands at pixel $u = f t_x / t_z + c_x$. Here $c_x$ is the x coordinate of the **principal point**, the pixel where the camera's optical axis meets the image, usually the image center. Differentiating gives the two rows of $J$ used by the official rasterizer: $\partial u/\partial t_x = f/t_z$, $\partial u/\partial t_y = 0$ and $\partial u/\partial t_z = -f t_x/t_z^2$, and $v = f t_y/t_z + c_y$ gives the second row the same way:

$$
J = \begin{pmatrix} f/t_z & 0 & -f t_x / t_z^2 \\ 0 & f/t_z & -f t_y / t_z^2 \end{pmatrix}
$$
*The $1/t_z$ factor shrinks far Gaussians; the last column accounts for off-center Gaussians being viewed at an angle.*

A worked example with real numbers. Take a 1280 x 720 image, $f = 800$, principal point $(640, 360)$, and the camera at the world origin so $W = I$. A Gaussian sits at $(0.4, -0.2, 4.0)$ meters with scales $(0.05, 0.02, 0.01)$ m, rotated 30 degrees about the view axis.

- Center pixel: $u = 800 \times 0.4/4 + 640 = 720$, $v = 800 \times (-0.2)/4 + 360 = 320$.
- $J$ has $f/t_z = 800/4 = 200$, and last-column entries $-800 \times 0.4/16 = -20$ and $-800 \times (-0.2)/16 = 10$.
- The 2D covariance comes out as $\begin{pmatrix}79.04 & 36.35\\ 36.35 & 37.01\end{pmatrix}$ square pixels (build the 3D $\Sigma$ from the scales and rotation as in lesson 2, then form $J \Sigma J^{\top}$).

The official code then adds 0.3 to both diagonal entries, a small low-pass filter so every splat is at least about one pixel wide (79.34 and 37.31 here). A low-pass filter removes detail finer than the pixel grid can show; adding 0.3 to the variances widens the footprint by the same amount in every direction, so a splat thinner than a pixel cannot slip between pixel centers and flicker. An **eigenvalue** of a covariance is the variance along one of the ellipse's own axes; for a 2 x 2 matrix with diagonal $a, c$ and off-diagonal $b$, the larger one is the average of $a$ and $c$ plus the square root of (half their difference) squared plus $b$ squared. Here that is $58.33 + \sqrt{21.02^2 + 36.35^2} = 58.33 + 41.99$. The larger eigenvalue of the result is 100.3, so the standard deviation along the long axis is about 10 pixels.

The rasterizer bounds each splat by a radius of 3 standard deviations (where the falloff $G$ has dropped to $e^{-4.5} \approx 0.011$), rounded up: $\lceil 3 \times \sqrt{100.3}\rceil = 31$ pixels. That box spans pixels 689 to 751 in x and 289 to 351 in y.

Now the **tile-based rasterizer**. The screen is cut into 16 x 16 pixel tiles; a 1280 x 720 image has $80 \times 45 = 3600$ tiles. Our splat's box touches tile columns 43 to 46 and tile rows 18 to 21, so it overlaps 16 tiles.

The renderer first culls Gaussians whose 99 percent confidence region misses the **view frustum** (the pyramid of space the camera sees, cut off by near and far planes). Then it makes one copy (an *instance*) of each Gaussian per tile it overlaps and gives each instance a 64-bit sort key: the **tile ID in the high bits**, the **view-space depth in the low 32 bits**. One GPU radix sort over all keys groups instances by tile *and* orders each tile front to back, all at once. On a GPU, threads run in groups called **thread blocks**; the threads of one block share a small, fast on-chip **shared memory**, so a tile's 256 pixels can load its splats once and all read them.

**Animation: Duplicate, key, sort: building per-tile lists**
1. Four Gaussians over three tiles. A overlaps tiles 0 and 1, C overlaps tiles 1 and 2, so each gets two instances. Six instances, in Gaussian order.
2. Key = (tile ID, depth). After one radix sort the instances are grouped by tile, and within tile 1 the order is C (1.0 m), A (2.0 m), B (5.0 m): front to back.
3. One thread per entry compares its tile ID with its neighbors to find where each tile's range starts and ends. Tile 1 owns entries 1 to 3.
4. Rasterization: one GPU thread block per tile, one thread per pixel. The block loads its tile's sorted splats into shared memory in batches and every pixel blends them front to back.

> **warn:** The sort is per tile, by each Gaussian's center depth, not per pixel. Where two large splats interpenetrate, the true order can differ from pixel to pixel, so blending is approximate. The paper notes this error becomes negligible as splats shrink toward pixel size, and lists sudden order switches (popping) as a limitation.

> **tip:** Duplicating each Gaussian once per tile raises the work somewhat, but it turns rendering into a sort plus fully parallel, branch-light loops, which is what GPUs do best.

**Quiz:** A Gaussian moves twice as far from the camera along the view axis (all else equal, centered on screen). What happens to its 2D covariance entries?
A. They halve, because $J$ scales with $1/t_z$
B. They stay the same, because the 3D covariance did not change
C. They double, because the Gaussian is farther away
D. They drop to a quarter, because $J$ appears twice in $J W \Sigma W^{\top} J^{\top}$

*Answer:* D. They drop to a quarter, because $J$ appears twice in $J W \Sigma W^{\top} J^{\top}$. For a centered Gaussian, $J$ is roughly $(f/t_z) I$ on x and y. The covariance is sandwiched between $J$ and $J^{\top}$, so it scales by $(f/t_z)^2$: doubling the distance quarters the variance (before the constant 0.3 filter is added) and halves the radius in pixels, as perspective should.

**Quiz:** Why does the sort key put the tile ID in the high bits and the depth in the low bits, rather than the reverse?
A. So a single sort groups instances by tile first, and orders each tile's instances by depth
B. Because depth needs more than 32 bits of precision
C. So that far Gaussians are drawn first, as in the painter's algorithm
D. Because radix sort only looks at the low 32 bits

*Answer:* A. So a single sort groups instances by tile first, and orders each tile's instances by depth. Sorting by a combined key orders by its high bits first. With tile ID on top, all instances of a tile become contiguous, and ties within a tile are broken by depth, giving a front-to-back list per tile from one global sort.

## Lesson 4: Alpha compositing sorted splats at one pixel

Inside a tile, each pixel walks its sorted list of splats from front to back. For splat $i$ it computes the splat's alpha at that pixel, $\alpha_i = \min(0.99,\ o_i\,G_i(\text{pixel}))$, where $o_i$ is the learned opacity and $G_i$ the 2D Gaussian falloff. The pixel color is:

$$
C = \sum_{i \in \mathcal{N}} \mathbf{c}_i\,\alpha_i \prod_{j=1}^{i-1} (1 - \alpha_j)
$$
*Paper Eq. 3. Pixel color $C$ sums each splat's color times its alpha times the product of $1 - \alpha_j$ over every splat in front. That product is the transmittance $T_i$: the fraction of light not yet absorbed by the splats in front of splat $i$.*

Work it at one pixel with 4 splats already sorted front to back. Opacities are $0.9, 0.7, 0.95, 0.6$ and the falloffs at this pixel are $0.5, 0.8, 0.6, 0.9$, giving alphas $0.45, 0.56, 0.57, 0.54$. We track only the red channel; the splats' red values are $0.9, 0.2, 0.5, 0.1$, and the background is black.

Each step does three things: weight = $\alpha_i T$, add weight times color to $C$, then shrink $T$ by $(1-\alpha_i)$.

**Animation: Front-to-back alpha compositing at one pixel**
1. Start with transmittance T = 1 (nothing blocks the view yet) and C = 0.
2. Splat 0: weight = 0.45 x 1 = 0.45, so C = 0.9 x 0.45 = 0.405. Then T becomes 1 x (1 - 0.45) = 0.55.
3. Splat 1 has a larger alpha (0.56) but only 55 percent of the light reaches it: weight 0.308, C = 0.467.
4. Splat 2: T = 0.242, weight 0.138, C = 0.536. Each later splat matters less because the ones in front absorb light.
5. Splat 3: T = 0.104, weight 0.056, final C = 0.541. Remaining T = 0.048 lets 4.8 percent of the black background through.

**Predict:** Suppose a bug sorts this tile back to front, so the same formula processes the splats in order 3, 2, 1, 0. What red value does the pixel get instead of 0.541?

*Answer:* **0.243**, less than half. Now splat 3 (red 0.1, alpha 0.54) is treated as the front surface and takes weight 0.54, while the bright splat 0 (red 0.9) is pushed to the back with weight about 0.039.

The four weights still sum to the same $1 - T = 0.952$ either way, because the product of $(1-\alpha_i)$ does not depend on order. Only *who* gets the weight changes, which is why the rasterizer must sort.

The official renderer is written in **CUDA**, NVIDIA's language for programs that run on its GPUs; a **kernel** is one such function, run by thousands of threads at once. Here is its blend loop, simplified.

**Animation: The per-pixel blend loop (simplified from the official CUDA kernel)**
1. Initial state for one pixel.
2. Splat 0: alpha 0.45 passes the 1/255 check and test_T = 0.55 is well above 0.0001, so it blends.
3. Splats 1 and 2 blend the same way.
4. Splat 3 is the last in the list. The loop ends with T = 0.0479 and the background (black) adds nothing.
5. Early stopping: if a pixel's T would drop below 0.0001 the thread stops, and the whole tile stops once all its pixels are saturated. Opaque surfaces stop after a few splats.

Training needs the gradient of this loop. Earlier differentiable point renderers either stored per-pixel lists of blended points (Kopanas et al., 2021), or capped how many points per pixel receive gradients (Pulsar, a 2021 sphere renderer that inspired the 3DGS tile sorter, sends gradients only to the 5 front-most points by default). 3DGS does neither. The backward pass re-walks the same sorted tile lists **back to front**, and recovers each intermediate transmittance by starting from the final $T$ saved in the forward pass and dividing by $(1-\alpha_i)$ step by step. That is constant extra memory per pixel.

The clamp that caps $\alpha$ at 0.99 and the 1/255 skip exist partly to keep those divisions numerically stable.

The paper tested Pulsar's shortcut, capping how many splats per pixel get gradients, with an **ablation**: an experiment that removes or limits one component, retrains, and reports how much quality drops. One test scene is Truck, an outdoor capture of a truck from the Tanks and Temples benchmark.

> **key:** Pixel color is a weighted sum of splat colors with weights $\alpha_i T_i$. Order changes who gets the weight, and every splat with nonzero weight receives a gradient.

**Quiz:** The paper's ablation limits gradients to the 10 front-most splats per pixel (a Pulsar-style shortcut). What did they observe?
A. No visible change, because splats beyond the 10th have negligible weight
B. Unstable optimization; on the Truck scene PSNR dropped by about 11 dB
C. Training became 10 times faster with a small quality loss
D. Only the background degraded, because it is the farthest away

*Answer:* B. Unstable optimization; on the Truck scene PSNR dropped by about 11 dB. Table 3 (Limited-BW) shows a severe drop: about 11 dB on Truck and an average of 19.19 dB versus 26.05 dB for the full method at 30K iterations. Splats behind the first 10 still carry weight during training, when many are semi-transparent.

## Lesson 5: Training: the loss, clone, split, prune and opacity reset

Training starts from the camera calibration. The paper takes photos and runs **COLMAP**, the structure from motion (SfM) program from lesson 1: it detects and matches **features** (small, distinctive image patches such as corners) across images, then jointly solves for every camera's pose and the 3D positions of the matched features. The 3DGS repository's `convert.py` runs COLMAP's `feature_extractor`, `exhaustive_matcher`, `mapper` and `image_undistorter` for this; the last step removes lens distortion so the images fit the pinhole model of lesson 3.

Each sparse SfM point becomes a Gaussian: its position is the point, its color comes from the point's color, it starts isotropic with a radius equal to the mean distance to its 3 nearest neighbors, and (in the code) opacity 0.1.

Then the loop from the prerequisite course runs: render a training view, compare it with the photo, backpropagate, update. The official code uses Adam with a separate learning rate per parameter group; the position learning rate decays exponentially from 0.00016 to 0.0000016 (scaled by the scene size) over 30,000 iterations. The loss mixes a per-pixel error with a structural one:

$$
\mathcal{L} = (1-\lambda)\,\mathcal{L}_1 + \lambda\,\mathcal{L}_{\text{D-SSIM}}, \qquad \lambda = 0.2
$$
*Paper Eq. 7. $\mathcal{L}_1$ is the mean absolute pixel difference. The official code computes the D-SSIM term (D for dissimilarity) as $1 - \text{SSIM}$.*

As in lesson 1, **SSIM** (structural similarity index) compares local statistics in small windows (means, variances and correlations), so it rewards matching edges and texture rather than only average color. Example: a render with mean absolute error $\mathcal{L}_1 = 0.05$ and SSIM $0.85$ gives $\mathcal{L} = 0.8 \times 0.05 + 0.2 \times 0.15 = 0.04 + 0.03 = 0.07$.

The slider plot shows the loss as a function of $\lambda$ for given L1 and SSIM values; the paper fixes $\lambda = 0.2$ for every scene.

**Animation: How lambda mixes L1 and D-SSIM**
1. With L1 = 0.05 and SSIM = 0.85, the loss at lambda 0.2 is 0.07: 0.04 from L1 and 0.03 from D-SSIM.
2. A blurry render can have small L1 but poor SSIM (0.70). The D-SSIM term now dominates even at lambda 0.2, pushing the optimizer toward sharp detail.
3. A color shift raises L1 (0.15) while structure stays good (SSIM 0.95): the L1 term carries the signal.

The SfM points are too sparse to describe a full scene, so the optimizer must be able to create Gaussians. **Adaptive density control** runs every 100 iterations from iteration 500 to 15,000 in the official code. It looks at each Gaussian's average view-space position gradient: how strongly the loss pulls on the Gaussian's projected 2D position on screen, averaged over the views that saw it since the last step. A large gradient means the optimizer keeps trying to move the Gaussian, a sign that the region is not well reconstructed. Gaussians above the threshold $\tau_{\text{pos}} = 0.0002$ are densified in one of two ways, chosen by size: in the official code a Gaussian is small if its largest scale is at most 1 percent of the **scene extent** (about the radius of the region the training cameras cover), and large otherwise.

- **Clone** (under-reconstruction): a small Gaussian is copied, and the copy is moved along the positional gradient to cover missing geometry (the official code places the copy at the original's position and lets optimization separate them). Total volume grows.
- **Split** (over-reconstruction): a large Gaussian covering detail it cannot represent is replaced by two, with scales divided by $\phi = 1.6$ and positions sampled from the original Gaussian as a probability distribution. Total volume stays about the same.

The paper says it found $\phi = 1.6$ by experiment; the official code writes it as $0.8 \times N$ with $N = 2$ new Gaussians.

**Animation: One refinement step for one Gaussian**
1. Pruning: Gaussians that are nearly transparent, or very large in world space or on screen, are removed (thresholds from the official code).
2. Densification starts from the positional gradient, averaged over the views since the last step. Below 0.0002, the Gaussian is left alone.
3. A small Gaussian with a large gradient sits where geometry is missing: clone it.
4. A large Gaussian with a large gradient is smearing over detail: split it into two smaller ones.

Floaters (blobs hanging in front of the cameras) can make the count explode. Every 3000 iterations the paper resets all opacities to near zero. Gaussians that matter regain opacity through gradients; the rest stay transparent and get pruned. Two more stabilizers: training starts at 4 times lower image resolution, upsampled twice (after 250 and 500 iterations), and SH bands are switched on one at a time every 1000 iterations, since early view-dependent color can produce wrong base colors.

**Animation: The default 30,000-iteration schedule (paper and official code)**
1. The paper warms up at a quarter of the resolution and upsamples twice, after 250 and 500 iterations (the official code skips this and trains at one resolution). Only SH band 0 (base color) is trained at first.
2. An SH band is added every 1000 iterations until degree 3 at iteration 3000.
3. Clone, split and prune every 100 iterations from 500 to 15,000; opacity resets every 3000. After 15,000 the set of Gaussians is fixed and only their parameters keep improving.

> **warn:** Densification is driven by the *positional* gradient, not by the photometric error at a pixel directly. A region can look wrong yet not densify if its Gaussians are not being pushed around, which is one reason poorly observed regions stay blurry.

**Quiz:** During training a thin railing is rendered as one long, blurry Gaussian with a large positional gradient. Its largest scale is 5 percent of the scene extent. What does the default density control do?
A. Clone it, because large gradients always mean missing geometry
B. Prune it, because its gradient is large
C. Reset its opacity to zero right away
D. Split it into two Gaussians with scales divided by 1.6

*Answer:* D. Split it into two Gaussians with scales divided by 1.6. The gradient passes the 0.0002 threshold, and the Gaussian is larger than 1 percent of the scene extent, so it counts as over-reconstruction: split. Cloning is for small Gaussians; pruning depends on opacity and size, not gradient.

**Quiz:** Why do periodic opacity resets reduce the number of Gaussians?
A. They delete every Gaussian whose opacity is below 0.5
B. After the reset, only Gaussians the loss actually needs regain opacity; the rest stay near zero and fall under the pruning threshold
C. They shrink all scales, which merges neighboring Gaussians
D. They disable densification for the next 3000 iterations

*Answer:* B. After the reset, only Gaussians the loss actually needs regain opacity; the rest stay near zero and fall under the pruning threshold. Setting opacity near zero is a test: Gaussians that help explain the photos get their opacity pushed back up by gradients, while floaters and redundant ones do not, and then get pruned for being nearly transparent.

## Lesson 6: Memory cost, ablations, failure modes and gsplat in practice

The price of explicit primitives is memory. Each Gaussian stores 59 float32 values (4 bytes each), or **236 bytes**. The paper reports 1 to 5 million Gaussians for the scenes it tested. At 3 million Gaussians:

- $3{,}000{,}000 \times 236 = 708{,}000{,}000$ bytes, about **708 MB** (675 MiB, where a mebibyte is $2^{20}$ = 1,048,576 bytes).
- With SH degree 0 only (14 floats each) it would be 168 MB, losing view-dependent effects.

This matches the scale in Table 1: 734 MB on average for 3DGS-30K on the Mip-NeRF360 scenes, versus 8.6 MB for Mip-NeRF360's network weights. During training of large scenes the paper reports peak GPU memory above 20 GB for its unoptimized prototype.

$$
\underbrace{3}_{\mu} + \underbrace{4}_{q} + \underbrace{3}_{s} + \underbrace{1}_{o} + \underbrace{48}_{\text{SH}} = 59 \text{ floats} = 236 \text{ bytes}
$$
*Per-Gaussian storage at SH degree 3. Color dominates, which is why compression work often targets SH coefficients first, then quantizes the other attributes and prunes Gaussians.*

Which design choices actually matter? The paper's ablation (Table 3) trains three scenes (Truck from Tanks and Temples, Garden and Bicycle from Mip-NeRF360) with one component removed at a time. Average PSNR at 30K iterations:

**Animation: Ablations: average PSNR at 30K iterations (paper Table 3)**
1. The full method averages 26.05 dB over Truck, Garden and Bicycle.
2. Removing cloning, SH, or anisotropy (one scalar radius per Gaussian) each costs about 0.1 to 0.9 dB on average.
3. Large losses: no splitting (23.90), random instead of SfM initialization (20.42), and limiting gradients to 10 splats per pixel (19.19).

Failure modes the paper itself reports:

- **Poorly observed regions** show artifacts, including elongated or splotchy Gaussians; other methods struggle there too.
- **Popping**: large Gaussians can suddenly switch depth order, or be rejected by the rasterizer's guard band near the camera (a simple rule that drops Gaussians too close to the camera; the code culls anything nearer than 0.2 units). **Anti-aliasing** (suppressing the jagged, shimmering artifacts that appear when detail is smaller than a pixel) and better culling are left as future work; Mip-Splatting (Yu et al., CVPR 2024) later replaced the fixed 0.3 filter from lesson 3 with a 3D smoothing filter and a 2D mip filter, and gsplat offers its 2D filter as `rasterize_mode="antialiased"`.
- **Floaters**: blobs close to the input cameras; the opacity reset and size-based pruning control them.
- **No regularization**: the optimization only matches photos, so geometry is not guaranteed to be a clean surface; follow-ups such as SuGaR (Guédon and Lepetit, CVPR 2024) and 2D Gaussian Splatting (Huang et al., SIGGRAPH 2024) add surface constraints so a mesh can be extracted. Very large scenes may need a lower position learning rate.

In practice, many projects use **gsplat** (from the team behind Nerfstudio, an open-source framework for NeRF-style methods), an open-source library with PyTorch bindings and CUDA kernels. Its paper reports up to 10 percent less training time and 4 times less memory than the original implementation; gsplat is also under the Apache 2.0 license, which allows commercial use, while the official code is licensed for non-commercial research and evaluation only. Its `rasterization` function takes the parameters from this course directly: means, quaternions, scales, opacities, and colors or SH coefficients, plus camera view matrices (world to camera) and intrinsics (the focal length and principal point from lesson 3, as a 3 x 3 matrix $K$). Densification is packaged as strategies such as `DefaultStrategy` (the paper's clone, split, prune) and `MCMCStrategy`. `MCMCStrategy` comes from a 2024 paper that treats the Gaussians as samples drawn by Markov chain Monte Carlo, a family of random sampling methods: instead of cloning and splitting, it caps the number of Gaussians and moves nearly transparent ones to where visible ones are.

```
import torch
from gsplat import rasterization

N = 100_000
means = torch.randn(N, 3, device="cuda")              # mu
quats = torch.randn(N, 4, device="cuda")              # normalized inside
scales = torch.rand(N, 3, device="cuda") * 0.02       # after exp
opacities = torch.rand(N, device="cuda")               # after sigmoid
sh = torch.randn(N, 16, 3, device="cuda")              # degree 3: 16 coeffs x RGB

viewmats = torch.eye(4, device="cuda")[None]           # [C, 4, 4] world to camera
Ks = torch.tensor([[800., 0, 640], [0, 800., 360], [0, 0, 1]], device="cuda")[None]

colors, alphas, meta = rasterization(
    means, quats, scales, opacities, sh, viewmats, Ks,
    width=1280, height=720, sh_degree=3,
)
# colors: [1, 720, 1280, 3]; alphas: [1, 720, 1280, 1]
```
*Rendering with gsplat. Parameters are passed already activated (positive scales, opacities in [0, 1]).*

> **key:** 3DGS trades memory for speed: hundreds of megabytes of explicit parameters instead of a few megabytes of network weights, in exchange for rendering at well over 30 FPS and training in tens of minutes.

**Quiz:** You need to stream a 3DGS scene to phones and your budget is tight. Which change cuts the most storage per Gaussian while keeping geometry intact?
A. Drop the quaternion and use isotropic Gaussians
B. Store opacity in 8 bits instead of 32
C. Reduce SH degree from 3 to 0 or 1, giving up some view-dependent color
D. Remove the position and infer it from the sort order

*Answer:* C. Reduce SH degree from 3 to 0 or 1, giving up some view-dependent color. 48 of the 59 floats are SH color. Dropping to degree 0 keeps 14 floats (168 MB instead of 708 MB at 3 million Gaussians). Isotropic Gaussians save only 6 floats and hurt geometry; the paper's ablation shows anisotropy matters.

**Quiz:** Compared with Mip-NeRF360, which statement about 3DGS (30K iterations) on the Mip-NeRF360 dataset matches the paper?
A. Higher PSNR, faster training, and a smaller model
B. Slightly lower PSNR, much faster training and rendering, and a much larger model
C. Same PSNR and same model size, but faster rendering
D. Lower quality on every metric, but real-time rendering

*Answer:* B. Slightly lower PSNR, much faster training and rendering, and a much larger model. Table 1: PSNR 27.21 vs 27.69 dB (slightly lower), but SSIM and LPIPS slightly better, training about 42 minutes vs 48 GPU-hours, 134 vs 0.06 FPS, and 734 MB vs 8.6 MB.

## Sources

- [Kerbl et al., 3D Gaussian Splatting for Real-Time Radiance Field Rendering (arXiv 2308.04079)](https://arxiv.org/abs/2308.04079)
- [3DGS project page (Inria)](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)
- [Official 3DGS code (graphdeco-inria/gaussian-splatting)](https://github.com/graphdeco-inria/gaussian-splatting)
- [Official differentiable Gaussian rasterizer (CUDA)](https://github.com/graphdeco-inria/diff-gaussian-rasterization)
- [Mildenhall et al., NeRF: Representing Scenes as Neural Radiance Fields (arXiv 2003.08934)](https://arxiv.org/abs/2003.08934)
- [Zwicker, Pfister, van Baar, Gross, EWA Volume Splatting (IEEE Visualization 2001)](https://www.cs.umd.edu/~zwicker/publications/EWAVolumeSplatting-VIS01.pdf)
- [gsplat: An Open-Source Library for Gaussian Splatting (arXiv 2409.06765)](https://arxiv.org/abs/2409.06765)
- [gsplat documentation: rasterization API](https://docs.gsplat.studio/main/apis/rasterization.html)
- [COLMAP documentation: tutorial (structure from motion)](https://colmap.github.io/tutorial.html)
