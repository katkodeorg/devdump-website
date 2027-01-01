# Geometric hashing and star-pattern plate solving

How to find where a photo of stars points on the sky with no first guess: star detection, invariant shape codes, geometric hashing, kd-tree lookup, Bayesian verification, the WCS, star trackers and two solver labs.

Applied AI · Advanced · 10 lessons · about 160 minutes · https://devdump.katkode.com/courses/geometric-hashing

Why it matters: Geometric hashing matches point patterns invariant to transforms.

Prerequisites: [Local feature matching: Harris, SIFT, ORB and RANSAC](https://devdump.katkode.com/courses/local-feature-matching.md)

## What you will learn

- Detect stars and measure sub-pixel centroids with median background subtraction, a robust noise estimate and a 3x3 peak fit
- Explain how basis-pair geometric hashing indexes point patterns, and why short bases make it sensitive to noise
- Compute the Astrometry.net quad code by mapping A to (0,0) and B to (1,1), and show that similarity transforms do not change it
- Use code-space oversubscription to explain why quads beat triangles and quints for blind solving
- Compute a Bayes factor threshold from priors and utilities, and trace the evidence from each star during verification
- Project catalog stars with the TAN projection, and fit CRVAL, CRPIX and CD from matched stars, with SIP for distortion
- Explain how a calibrated star tracker (tetra3) hashes the angles between stars, and how its chance-match test differs
- Build and stress-test a mini plate solver on a synthetic sky, from quad index to WCS fit, and read its failure modes

## Lesson 1: Plate solving: finding where a photo points with no first guess

You have a photo of the night sky. It shows a few hundred bright dots in pixel coordinates. It has no header (the block of named keywords stored at the top of an astronomical image file). You do not know where the telescope pointed or how it was rotated. You also do not know how many arcseconds one pixel covers. An arcsecond is 1/3600 of a degree, the unit for tiny angles on the sky.

**Plate solving** (also called *blind astrometric calibration*) recovers exactly those things:

- the pointing: right ascension and declination (RA and Dec for short), the sky's longitude and latitude
- the orientation
- the scale

RA and Dec are measured along and away from the celestial equator. The celestial equator is Earth's equator extended out onto the sky.

The output of plate solving is a **WCS** (World Coordinate System) header. A WCS header is a set of those keywords that maps every pixel to a sky position.

Astronomers call the fully blind version the *lost in space* problem. The name comes from an early use: a spacecraft camera found its own attitude (its orientation in space) from the stars it saw.

Why is plate solving hard? The answer lives in a continuous four-dimensional space. That space has two numbers for the pointing, one for the rotation and one for the field of view.

Lang, Hogg, Mierle, Blanton and Roweis wrote the paper behind Astrometry.net in 2010. From here on, Lang et al. means this paper. Astrometry.net is an open-source blind plate solver that also runs as a public web service, and this course follows that system. The authors wanted to recognize images that cover *less than one millionth* of the sky. At that size, a search that tries hypotheses on a grid is hopeless.

Your local-feature-matching toolkit does not help either. SIFT and ORB (the keypoint detectors and descriptors from local feature matching) describe the texture of a small patch around a corner.

A star is a point source. The optics blur every star into the same small round smear, called the point spread function. So every star patch looks like every other star patch. The descriptors therefore carry almost no identity. The authors of astroalign, a Python library that aligns star images, make exactly this point: corner-style features generally fail on stellar images.

**Predict:** Stars carry no useful descriptor, so identity must come from *arrangement*. Four stars have 8 pixel coordinates. You want a description of their shape that ignores the position, rotation and size of the group. How many numbers are left?

*Answer:* **Four.** A similarity transform (shift x, shift y, rotation, scale) has 4 degrees of freedom (4 independent numbers you can choose). 8 minus 4 leaves 4 numbers that describe pure shape. Astrometry.net's hash code for a 4-star *quad* is exactly such a 4-vector. Three stars would leave only 6 minus 4 = 2 numbers. For that reason, triangle codes are less distinctive.

**Animation: The retrieve-then-verify pipeline of Astrometry.net**
1. Source detection turns pixels into a list of star positions, usually a few hundred, each located to a fraction of a pixel by fitting the peak of its blob. Lesson 2 shows how.
2. Take 4 stars at a time and reduce them to a 4-number hash code that does not change if the image is shifted, rotated or scaled.
3. Look up all codes within a small radius in the index, a table of codes precomputed from a star catalog. Each one comes from 4 known catalog stars, so each match proposes a full alignment of the image on the sky.
4. Most proposals are coincidences. Verification asks whether the alignment predicts where the *other* stars in the image are. Rejected proposals send the search back to the next quad.
5. The first hypothesis that passes a very strict test is returned as a WCS. The thresholds are set so that a false answer is far rarer than no answer.

This two-stage shape is the classic **geometric hashing** recipe from object recognition. A cheap lookup of invariants (numbers that do not change when the image moves, turns or scales) proposes a match. Then an expensive check confirms it. The Astrometry.net paper cites geometric hashing as its basis.

Earlier star matchers used the same idea with triangles. Groth (1986) matched triangles between two coordinate lists. The method used the ratio of the longest to shortest side and the cosine of one angle (lesson 7 returns to it).

This course builds the idea up in order:

1. finding the stars in the pixels
2. the general hashing scheme
3. the quad code
4. the lookup
5. the verification test
6. turning a match into a WCS

Then it covers the calibrated star-tracker variant. It ends with two labs that build a small solver on a synthetic sky and measure how often it works.

> **key:** Stars have no texture, so a plate solver identifies them by the *shape* of small groups. The whole design has three steps:
> 
> 1. Describe shape with numbers that ignore position, rotation and scale.
> 2. Look those numbers up.
> 3. Verify every proposal against the rest of the image.

**Quiz:** Why does a SIFT-style detector and descriptor usually fail to plate-solve a star field?
A. SIFT is too slow for images with hundreds of stars
B. Each star patch looks nearly identical, so the descriptors do not say which star is which
C. SIFT descriptors change when the image is rotated
D. SIFT cannot handle images taken at night

*Answer:* B. Each star patch looks nearly identical, so the descriptors do not say which star is which. SIFT is rotation and scale invariant, so rotation is not the issue. The issue is distinctiveness. A star is a point spread function, and one blurred dot looks like another. Identity has to come from the geometric arrangement of several stars.

**Quiz:** A plate solver's answer is described by pointing, rotation and field of view. How many continuous numbers is that?
A. 2
B. 3
C. 4
D. 6

*Answer:* C. 4. Pointing on the sky is 2 numbers (RA and Dec), plus 1 rotation angle, plus 1 scale. Lang et al. describe the hypothesis space as continuous and four-dimensional. For that reason, exhaustive search is impractical.

## Lesson 2: Finding the stars: background, detection and sub-pixel centroids

Every later step works on a list of star positions, so the first job is to turn pixels into that list. Here is a tiny example. A star has its true center at x = 20.37, y = 22.62, and it lights up a small blob of pixels. Its brightest pixel is (20, 23). If you use that pixel as the position, you are wrong by 0.53 px. The method in this lesson recovers (20.33, 22.65), about 0.05 px off.

Lang et al. (section 2.1) split the job into three tasks:

1. **Detect** significant blobs of light.
2. Find the **peak** or peaks in each blob.
3. **Centroid** each peak to sub-pixel accuracy. A centroid here means the estimated center of the star's light.

**Task 1a: flatten the background.** Real images have sky gradients, sensitivity changes across the sensor and scattered light. A single threshold would fire on the bright side of the frame and miss stars on the dark side. So Lang et al. first subtract a *median-smoothed* copy of the image. A median filter replaces each pixel by the median of a large box around it. A star covers only a few pixels of that box, so the median follows the sky and ignores the star.

Our toy frame is 96 x 96 px. Its sky rises from 200 counts at one corner to about 418 at the opposite corner. The frame has Gaussian noise (random values from the bell-shaped normal distribution) with a standard deviation of 3 counts per pixel. It also has three stars, drawn as Gaussian blobs with a width (standard deviation) of 1 px. A 21 x 21 median filter recovers the sky to within 3.2 counts everywhere away from the edges.

**Task 1b: measure the noise.** A threshold needs the noise level sigma. The paper picks a few thousand random pairs of pixels, five rows and five columns apart. Then it takes the variance of their differences. For two independent pixels the variances add, so the difference has variance $2\sigma^2$. Sigma is then the spread of the differences divided by $\sqrt{2}$.

The code (`dsigma`) makes this estimate robust (not thrown off by a few extreme values). It does not use the plain spread. Instead, it takes the value below which 51.6% of the absolute differences fall, and divides by $0.7\sqrt{2}$. For Gaussian noise, exactly that fraction of differences lies within 0.7 of their own spread, so the ratio returns sigma. The few pairs that land on a star only push the largest values around.

$$
\operatorname{Var}(f_a - f_b) = 2\sigma^2,\qquad \hat{\sigma} = \frac{q_{0.516}\big(|f_a - f_b|\big)}{0.7\sqrt{2}},\qquad 0.516 = \operatorname{erf}\!\big(0.7/\sqrt{2}\big)
$$
*The values f_a and f_b are two pixels 5 rows and 5 columns apart. Here q_0.516 is the 51.6th percentile of the absolute differences, as in Astrometry.net's dsigma. The value erf(k/root 2) is the share of a normal distribution within k standard deviations.*

**Predict:** On the flattened toy frame, take the plain standard deviation of the pixel-pair differences and divide by root 2. The result is 7.60 counts, but the true noise is 3.0. What went wrong, and what does the percentile version give?

*Answer:* Pairs that straddle a star have huge differences. A plain variance squares them, so a handful of pairs dominate. The percentile estimator only asks where the middle of the distribution is, so the star pairs barely move it. It returns **3.19**, close to the true 3.0. The remaining excess comes from subtracting a noisy median estimate.

**Animation: Detecting two stars in a 12 x 12 crop of the toy frame**
1. Raw counts (rows are y, columns are x). The sky climbs from about 240 at top left to about 265 at bottom right; the bright star peaks at 592 and a second, fainter star sits near (27, 27).
2. The 21 x 21 median-smoothed copy of the same pixels: a smooth ramp from 239 to 267, with no trace of either star. This is the background estimate.
3. Raw minus background, divided by the noise estimate (3.19). Now each value reads as a significance: 107 sigma at the bright peak, 14 at the faint one, and about 5 near (24, 19), where a third, fainter star sits.
4. Keep pixels above 8 sigma and join touching ones into objects: two objects, 20 pixels in this crop. The third star never reaches 8 sigma and is not detected, which the rest of the solver tolerates.
5. Each object's highest pixel is its peak: (20, 23) and (27, 27). The 3 x 3 box around a peak feeds the centroid fit; highlighted is the box for the bright star.

**Why 8 sigma?** The threshold is deliberately strict. For pure Gaussian noise, the chance that one pixel exceeds 5 sigma is $2.9\times10^{-7}$, about 0.3 false detections per million pixels. At 8 sigma the chance is $6\times10^{-16}$. Real images also have non-Gaussian junk. The solver only needs the brighter stars, so losing faint ones costs little.

(This reasoning is ours; the paper states the 8 sigma choice without derivation.)

**Task 2: peaks.** A peak is a pixel larger than all its neighbors. Noise can create extra bumps inside one star. So the paper trims a smaller peak when a saddle (the lowest point on the path between two peaks) joins it to a larger one. The rule applies when the saddle is within 3 sigma of the larger peak, or within 1% of its value if that is bigger. In the current code, the default saddle setting is 5 sigma.

**Task 3: the centroid.** The paper follows Lupton et al. (2001). It takes the 3 x 3 grid around each peak and in effect fits a Gaussian. It uses the peak of that Gaussian as the position. If the fit lands outside the grid, it falls back to the peak pixel.

The code (`dcen3x3`) does this fit cheaply:

1. Fit a parabola through the three values of each row. This gives three x estimates.
2. Fit a parabola through the three values of each column. This gives three y estimates.
3. Fit a straight line through each set of estimates.
4. Return the point where the two lines cross.

```
def peak3(f0, f1, f2):            # parabola through 3 values
    a = 0.5 * (f2 - 2 * f1 + f0)
    b = f1 - a - f0
    return -0.5 * b / a           # peak at 0..2 (centre pixel = 1)

def centroid3x3(p):               # p[row][col], peak pixel in the middle
    mx = [peak3(*p[r]) for r in range(3)]                 # along each row
    my = [peak3(*[p[r][c] for r in range(3)]) for c in range(3)]
    bx, sx = sum(mx) / 3, (mx[2] - mx[0]) / 2             # x = (y-1)*sx + bx
    by, sy = sum(my) / 3, (my[2] - my[0]) / 2             # y = (x-1)*sy + by
    x = (sx * (by - sy - 1) + bx) / (1 + sx * sy)         # intersect the lines
    return x, (x - 1) * sy + by

patch = [[134.2, 302.8, 267.5],   # flattened values around the peak (20, 23)
         [142.4, 341.2, 299.0],
         [ 61.5, 141.2, 126.1]]
x, y = centroid3x3(patch)
print(round(20 - 1 + x, 3), round(23 - 1 + y, 3))   # true centre (20.37, 22.62)
# prints: 20.328 22.646
```
*A Python port of the row and column parabola fit in Astrometry.net's dcen3x3.c. Here it runs on the bright star's 3 x 3 patch (rows are y).*

**Animation: Position error over 300 noise draws of the toy frame (rms, px)**
1. Bright star (peak about 107 sigma): the brightest pixel is 0.53 px from the truth in every draw, because the true center sits between pixels. The 3 x 3 fit is 0.06 px rms (root mean square).
2. Faint star (peak about 14 sigma): 0.34 px rms for the peak pixel, 0.17 px for the fit (median 0.10). Lower signal means noisier centroids; the third star was missed in all 300 draws.

**Other detectors.** SExtractor (Bertin and Arnouts 1996) is the standard astronomy source extractor. It estimates the background differently. It uses sigma clipping (repeatedly discarding outlying pixels) and mode estimation on a grid of sub-images. Then it median filters and spline interpolates those estimates. Lang et al. call their own approach simpler and more robust across the varied images a blind service receives.

SEP makes the core SExtractor algorithms available as a Python library that works on in-memory NumPy arrays. In its tutorial, `sep.Background(data)` measures the varying background. Then `sep.extract(data_sub, 1.5, err=bkg.globalrms)` detects objects at 1.5 times the global noise. tetra3, the star-tracker solver of lesson 8, ships its own `get_centroids_from_image`.

> **warn:** Detection creates the solver's distractors (false detections that can mislead the solver):
> 
> - Saturated stars split into several peaks.
> - Hot pixels and cosmic rays look like single-pixel stars.
> - Satellite trails become a line of detections.
> 
> None of these false detections has a catalog counterpart. Lang et al. note that the rest of the system can handle lists that miss a few stars or contain some contaminants. Lesson 6 shows how verification absorbs them.

> **key:** The recipe has four steps:
> 
> 1. Flatten the image with a median-smoothed copy.
> 2. Estimate sigma robustly from pixel-pair differences.
> 3. Keep 8 sigma peaks.
> 4. Fit each 3 x 3 peak.
> 
> The resulting centroid noise is under a tenth of a pixel for bright stars. This noise sets the code tolerance (lesson 5) and the verifier's position error (lesson 6).

**Quiz:** Pixel pairs five rows and five columns apart have differences with variance 18 (in counts squared). What is the per-pixel noise sigma?
A. 18
B. 9
C. 4.24
D. 3

*Answer:* D. 3. The difference of two independent pixels has variance 2 sigma squared. So sigma squared is 9, and sigma is 3. The value 4.24 is the spread of the differences themselves, the square root of 18.

**Quiz:** A faint star peaks at 6 sigma in the flattened image and is not in the detection list. What is the effect on solving?
A. Almost none: the solver needs only some of the stars, and a missing star only means its quads are never tried
B. The solver fails, because every catalog star in the field must be detected
C. Verification rejects the true match, because the missing star counts as a distractor
D. The noise estimate becomes wrong

*Answer:* A. Almost none: the solver needs only some of the stars, and a missing star only means its quads are never tried. Blind solving needs one complete quad and enough matched stars to pass verification. The verifier scores only detected stars, so a missing image star adds no evidence against the match. Missing many stars does hurt, as the stress-test lab measures.

## Lesson 3: Geometric hashing: basis pairs, a hash table, and votes

Geometric hashing comes from model-based object recognition. Lamdan and Wolfson presented it at ICCV (the International Conference on Computer Vision) in 1988, building on work with Schwartz. Wolfson and Rigoutsos wrote the standard overview in 1997 in the journal *IEEE Computational Science and Engineering*. IEEE is the Institute of Electrical and Electronics Engineers.

Here is the goal. You have a database of point-pattern *models*. You want to find which model appears in a scene, without comparing the scene to every model one by one. In the scene, the model can be shifted, rotated, scaled, partly hidden and mixed with clutter.

The trick is to give each point a coordinate that does not depend on the pose (the position, rotation and scale of the pattern). A point's raw (x, y) depends on the frame, so we build the frame *from the points themselves*.

For a similarity transform (shift, rotation, scale), an ordered pair of points is enough to define a frame. We call this pair the **basis**. The overview builds the frame in three steps:

1. Put the origin at the midpoint of the pair.
2. Point the x axis from the first point to the second.
3. Make the distance between the two points one unit.

Every other point then gets coordinates (u, v) in this frame. Those coordinates are the same in any shifted, rotated or scaled copy of the pattern.

The formula below says the same in symbols. The point minus the midpoint is a sum of two parts. The first part is u times the vector from the first basis point to the second. The second part is v times that same vector, turned 90 degrees. So u and v measure the point in units of the pair's own length.

$$
p - p_0 = u\,\mathbf{p}_x + v\,\mathbf{p}_y,\qquad \mathbf{p}_x = p_{\mu_2} - p_{\mu_1},\quad \mathbf{p}_y = \mathrm{Rot}_{90}(\mathbf{p}_x),\quad p_0 = \tfrac{1}{2}(p_{\mu_1}+p_{\mu_2})
$$
*Equation 1 of Wolfson and Rigoutsos (1997). The basis pair is (p_mu1, p_mu2). The values u and v are invariant to similarity transforms. Their quantized values (u_q, v_q), the bin indices they fall in, are the hash key.*

**Toy model.** Model M1 has five points: p1 (2.9, 2.3), p2 (5.2, 1.8), p3 (4.2, 4.6), p4 (2.0, 5.9), p5 (1.4, 2.7). With basis (p1, p2), the other three points land at p3 (-0.168, 1.072), p4 (-1.199, 1.413) and p5 (-1.159, 0.031).

We quantize with bins 0.25 wide: divide each coordinate by 0.25 and round down. For p3, -0.168 divided by 0.25 is -0.672, which rounds down to -1. Next, 1.072 divided by 0.25 is 4.288, which rounds down to 4. So p3 goes to bin key (-1, 4). We append the entry *(M1, basis (1,2))* to the list of that bin.

Any point might be hidden in a scene, so we repeat the process for **every ordered pair**. That gives 5 x 4 = 20 bases, each placing 3 points, so 60 entries for M1. A second model M2 adds 60 more.

**Animation: Hash table occupancy over (u, v) bins of width 0.25**
1. Basis (p1, p2) of M1 puts its other 3 points into 3 bins. Labels give each bin's lower edge: p3 sits at u = -0.168, v = 1.072.
2. All 20 ordered bases of M1 give 60 entries. 54 fall inside this window; 6 land farther out (short bases make big u, v). The hash table is a dictionary, so those still exist.
3. Adding model M2 brings the table to 120 entries (110 shown). Bins start to hold entries from several models; the fullest bin in the whole table holds 5.
4. Recognition: with scene basis (s1, s2), points s3 and s4 hash to the two highlighted top bins, each holding only (M1, basis (1,2)). The clutter point s5 hits an empty bin (row -0.75, column -0.75).

**Recognition** reverses the process. The scene contains M1 rotated by 50 degrees, scaled by 0.8 and shifted by (10, 5). The scene hides p5 and adds one clutter point. Points s1 to s4 are the images of p1 to p4, and s5 is clutter. Recognition takes three steps:

1. Pick an ordered pair of scene points as a basis.
2. Compute (u, v) for every other scene point.
3. Give one vote to every (model, basis) entry in the bin that each point hits.

A pair that truly corresponds to a model basis collects a vote from every visible point of that model.

**Animation: Votes per (model, basis) for three choices of scene basis**
1. Scene basis (s1, s2): s3 and s4 both vote for (M1, basis (1,2)). Two votes out of a possible three; the third model point, p5, is hidden.
2. Scene basis (s3, s4) is also a true correspondence: it gets 2 votes for (M1, basis (3,4)), plus 1 coincidental vote for (M2, basis (5,4)) whose bin happens to be shared.
3. Scene basis (s1, s5) uses the clutter point, so no model frame matches. None of the 3 other points lands in an occupied bin: zero votes everywhere.

Votes only *propose* a match. The final steps of the overview recover the transform by least squares over the matched points. Then they check the transform against the image.

Least squares here picks the scale, rotation and shift that minimize one number. That number is the sum of squared distances between the moved model points and their scene partners. For a similarity transform, this problem has a direct closed-form answer, so no search is necessary.

Here, a fit of p1 to p4 onto s1 to s4 recovers scale 0.800, rotation 50.0 degrees and shift (10.0, 5.0). The fit predicts that p5 should appear at (9.07, 7.25). A verifier would look there. In our scene p5 is hidden, so the match rests on 4 of 5 points.

A basis needs a number of points that depends on the transformation: 1 for translation only, 2 for similarity (as here), 3 for 2D affine and 4 for 2D projective.

Here is the rule behind these counts. Each point pins down 2 numbers. So a basis needs half as many points as the transform has degrees of freedom. Translation has 2 degrees of freedom, and similarity has 4. Affine has 6 (it adds shear and unequal stretch). Projective has 8 (the perspective view of a flat plane).

Preprocessing costs $O(Mn^{c+1})$ for $M$ models of $n$ points with a $c$-point basis. Recognition costs $O(HS^{c+1})$ for $S$ scene points, where $H$ is the cost of processing one bin.

The exponents come from the loops. A model has about $n^c$ ordered bases, and each basis hashes its other points (about $n$ of them). So one model costs about $n^{c+1}$ entries. In the worst case, recognition tries about $S^c$ scene bases. Each scene basis hashes about $S$ points, at cost $H$ per bin.

> **warn:** A hard bin boundary is fragile. Noise of a few thousandths can push u from 0.249 to 0.251, and then the vote goes to the wrong bin. The overview notes that the wrong bins are neighbors of the right one. It lists two remedies:
> 
> - Access a rectangular region of the table instead of one bin (Lamdan and Wolfson 1991).
> - Weight the votes.
> 
> Astrometry.net skips fixed bins and does a radius search in continuous code space.

**How much does noise move (u, v)?** Take a basis pair of length L and a third point at (u, v) = (0.3, 0.4) in the basis frame. Jitter all three points with Gaussian noise of standard deviation 0.5 (in the same units as L), 20,000 times. The spread of u falls as 1 over L:

- 0.071 for L = 10
- 0.035 for L = 20
- 0.014 for L = 50
- 0.0071 for L = 100
- 0.0036 for L = 200

Here is the first-order reason. The point minus the basis midpoint has noise variance sigma squared times (1 + 1/2) per axis. A division by L converts that noise to basis units. For a point at the midpoint, the result is 0.5 x 1.22 / L. That value matches the simulated 0.012 at L = 50.

**Animation: Noise of 0.5 on every point: effect of the basis length L**
1. Spread (standard deviation) of u for a point at (0.3, 0.4). Short bases amplify the same 0.5 jitter twenty times more than long ones.
2. Chance that the point's bin (width 0.25) changes: 32.4% at L = 10, 8.1% at L = 20, 2 of 20,000 trials (0.01%) at L = 50 and none from L = 100 up, because this point sits well inside its bin.

The position inside the frame matters too. With L = 50, the radial spread is 0.017 for a point near the midpoint at (0, 0.1). The spread is 0.020 at (0.3, 0.4), 0.033 at (1, 1) and 0.059 at (2, 2). Both effects are qualitative conclusions that the overview draws from its noise model:

- The larger the separation of the two basis points, the smaller the spread.
- The closer the point is to the frame center, the smaller the spread.

The overview adds a trade-off. Hash values in sparsely populated regions carry more information, but they are the most noise sensitive.

These effects are the reason behind two of Astrometry.net's rules in lesson 4. The basis is the *widest* pair, and C and D must lie inside the circle on that pair.

**Animation: Votes for the true (M1, basis (1,2)) as scene noise grows**
1. Back to the toy scene, whose basis s1 to s2 is only 1.88 units long. Share of 20,000 noisy scenes where s3 and s4 both still vote (exact bin only): 100, 94.8, 58.0, 20.3 and 3.6%.
2. Also voting for the 8 neighboring bins (a 3 x 3 block) recovers most of it: 100, 100, 99.98 (5 of 20,000 scenes lose a vote), 94.2 and 59.3%. The price is a probe area 9 times larger, so chance votes rise too.

**Quiz:** Under the same 1 px centroid noise, which scene basis gives the most trustworthy (u, v) values for the other points?
A. The closest pair, because nearby points are measured more precisely
B. The widest pair, because the jitter is divided by the basis length
C. Any pair: the invariants do not depend on the basis
D. The pair nearest the image center

*Answer:* B. The widest pair, because the jitter is divided by the basis length. The (u, v) coordinates use the basis length as their unit. So the same pixel jitter becomes a smaller (u, v) error for a longer basis. Points near the frame center are also more stable. For these reasons, Astrometry.net takes the widest pair and keeps C and D inside its circle.

> **key:** Geometric hashing moves the expensive work offline: the table stores every model under every basis. At query time, one correct scene basis is enough. The search never needs to know in advance which model point that basis corresponds to.

**Quiz:** Why does the table store each model under *all* ordered basis pairs rather than only one canonical pair?
A. To make the table smaller
B. Because the canonical pair might be hidden or missing in the scene, and any visible pair must still be able to find the model
C. Because a single pair does not define a frame under similarity transforms
D. To avoid quantization errors at bin edges

*Answer:* B. Because the canonical pair might be hidden or missing in the scene, and any visible pair must still be able to find the model. Occlusion (hidden points) and clutter are the whole point. Suppose the table stored only basis (p1, p2), and p1 were hidden. Then no scene basis could find the model. When the table stores all n(n-1) bases, any two visible model points can serve as the scene basis.

**Quiz:** You switch from similarity transforms to full 2D affine transforms, which add shear and non-uniform scale. What changes in the scheme?
A. The basis needs three non-collinear points, so preprocessing grows from O(Mn^3) to O(Mn^4)
B. Nothing; two points still define the frame
C. Hashing no longer works and you must compare all models directly
D. You need a 3D hash table

*Answer:* A. The basis needs three non-collinear points, so preprocessing grows from O(Mn^3) to O(Mn^4). Affine maps have 6 degrees of freedom, so a frame needs 3 points (the overview lists a three-point basis for 2D affine). With c = 3, the preprocessing cost O(Mn^(c+1)) becomes O(Mn^4). Recognition must try ordered triples of scene points.

## Lesson 4: The Astrometry.net quad code, computed step by step

Astrometry.net replaces the discrete bins of geometric hashing with a continuous 4-number code for a group of four stars, called a **quad**. Here is the recipe from Lang et al. (2010):

1. Of the four stars, call the most widely separated pair **A** and **B**.
2. Build a local frame where A is at (0, 0) and B is at (1, 1).
3. Give the other two stars, **C** and **D**, coordinates in that frame. The code is $(x_C, y_C, x_D, y_D)$.
4. C and D must lie inside the circle that has A and B on its diameter.

This recipe is the geometric hashing basis-pair idea, with two changes. It uses one canonical basis (one fixed choice: the widest pair) instead of all pairs. It also puts A at a corner rather than at the midpoint.

$$
\begin{pmatrix} x \\ y \end{pmatrix} = \frac{1}{|AB|^2}\begin{pmatrix} AB_x + AB_y & AB_y - AB_x \\ AB_x - AB_y & AB_x + AB_y \end{pmatrix}\begin{pmatrix} P_x - A_x \\ P_y - A_y \end{pmatrix}
$$
*The similarity transform used in Astrometry.net's quad_compute_star_code, written here in plain pixel coordinates. The transform scales by sqrt(2)/|AB| and rotates so that B lands exactly on (1, 1).*

Why the square root of 2? In the target frame, B sits at (1, 1), which is the square root of 2 away from the origin. So the transform multiplies every length by root 2 over the length of AB.

Where do the matrix entries come from? Say AB points at angle phi. Then cos phi is $AB_x$ over the length of AB, and sin phi is $AB_y$ over that length. To land B on (1, 1), that direction must turn to 45 degrees. So the frame rotates by 45 degrees minus phi.

The angle-difference rule gives two results:

- cos(45 degrees minus phi) equals (cos phi plus sin phi) over root 2
- sin(45 degrees minus phi) equals (cos phi minus sin phi) over root 2

Multiply each by the scale, root 2 over the length of AB. The root 2 cancels. You get $AB_x$ plus $AB_y$, and $AB_x$ minus $AB_y$, each divided by the squared length of AB. These are exactly the entries of the matrix. The matrix is the usual rotation matrix built from those two numbers.

In words, the formula says: subtract A from the point, then rotate and scale the result with that matrix.

**Toy quad** in pixel coordinates: A (300, 180), B (100, 100), C (240, 110), D (170, 180). AB is the longest of the six distances, at 215.41 px (the next longest is 140.36 px). The circle on diameter AB has center (200, 140) and radius 107.70 px. Both C and D sit 50.0 px from the center, safely inside. Step through the arithmetic:

**Animation: Computing the quad code for A, B, C, D**
1. The basis vector from A to B.
2. Its squared length sets the scale: dividing by s shrinks AB to unit-ish size.
3. These two numbers are not a true cosine and sine; they fold the scale sqrt(2)/|AB| and the 45 degree twist (so B lands on (1,1), not (1,0)) into one matrix.
4. Sanity check: B itself maps to exactly (1, 1).
5. C is offset (-60, -70) from A. x = 8400/46400, y = 26800/46400.
6. D is offset (-130, 0) from A. x = 36400/46400, y = 15600/46400.
7. The hash code. It also satisfies the symmetry-breaking rules: xC <= xD and xC + xD = 0.9655 <= 1.

**Animation: The quad in its own frame: A at (0,0), B at (1,1)**
1. In the local frame A and B are pinned to (0,0) and (1,1). Only C and D carry information: their 4 coordinates are the code.
2. C and D must fall inside the circle with AB as diameter (center (0.5, 0.5), radius 0.7071). This guarantees AB really is the widest pair and keeps codes in a bounded region.

**Predict:** Now rotate the whole photo by 30 degrees, enlarge it by 1.5x and shift it by (400, 50) pixels. A moves to (654.71, 508.83). What happens to the code (0.1810, 0.5776, 0.7845, 0.3362)?

*Answer:* **Nothing.** A new computation from the new pixel positions gives (0.1810, 0.5776, 0.7845, 0.3362) to four decimals. Shifts cancel when we subtract A. We build the frame from AB itself, so the frame absorbs the rotation and scale. This invariance is the whole reason you can precompute the code from a catalog and look it up from any photo.

**Animation: The same quad under different image transformations**
1. The code (xC, yC, xD, yD) of the toy quad in its original orientation.
2. Rotated 30 degrees, scaled 1.5x and shifted: identical code. Invariance is exact, not approximate.
3. Add Gaussian noise (random bell-curve jitter with standard deviation sigma 0.5 px) to each star of the transformed quad: the code moves by a Euclidean distance of 0.0044. Smooth, small changes; this is why lookup is a radius search.
4. Mirror the image (flip x): with the same labels each (x, y) pair swaps. A similarity transform cannot undo a reflection, so the solver searches the flipped code too.
5. Calling the other end of the widest pair A gives 1 minus every value. The rule mean(xC, xD) <= 0.5 picks one labeling, and xC <= xD fixes which star is C.

Two symmetries would otherwise give one quad several codes:

- If you swap A and B, the code becomes $(1-x_C, 1-y_C, 1-x_D, 1-y_D)$.
- If you swap C and D, the two pairs swap.

The paper breaks both symmetries by requiring $x_C \le x_D$ and $x_C + x_D \le 1$. The source code checks the second rule in another form: the mean of the x values must be at most 1/2.

The paper lists three properties that make this code good for indexing:

- It is invariant to translation, rotation and scale.
- It is *smooth*: small star motions give small code motions.
- If stars are uniform on the sky, codes spread uniformly over the 4D code region.

> **warn:** Invariant does not mean mirror-proof. Some cameras and optical paths flip the image. Astrometry.net's code-flip helper swaps each (x, y) pair. By default, the solver tries both parities (parity here means whether the image is mirrored or not). Groth's triangle method instead records whether vertices run clockwise, and it accepts either sense.

> **key:** The quad code is the coordinates of C and D in the frame where A is (0,0) and B is (1,1). These four numbers do not depend on where the quad is, how it is turned or how big it looks.

**Quiz:** A quad's code is (0.30, 0.40, 0.90, 0.20). What is the code of the same four stars if you swap the labels A and B?
A. (0.30, 0.40, 0.90, 0.20)
B. (0.40, 0.30, 0.20, 0.90)
C. (0.70, 0.60, 0.10, 0.80)
D. (0.90, 0.20, 0.30, 0.40)

*Answer:* C. (0.70, 0.60, 0.10, 0.80). A swap of A and B turns the frame 180 degrees about (0.5, 0.5), so every coordinate becomes 1 minus itself. The original has xC + xD = 1.2, which is more than 1. The swapped code has 0.8. So the canonical labeling is the swapped one (then C and D trade places to get xC <= xD).

**Quiz:** Your star detector has 0.5 px centroid noise. Which statement about the quad code is right?
A. Noise has no effect because the code is invariant
B. Noise moves the code slightly, by an amount that shrinks as the quad gets larger in pixels
C. Noise flips the parity of the code
D. Noise makes the code depend on rotation

*Answer:* B. Noise moves the code slightly, by an amount that shrinks as the quad gets larger in pixels. Invariance covers similarity transforms, not independent jitter on each star. Jitter moves C and D relative to A and B. In the unit frame the effect is roughly the noise divided by |AB|, so larger quads give more stable codes. In the toy, 0.5 px noise on a 323 px quad moved the code by 0.0044.

## Lesson 5: Searching code space: kd-trees, tolerance and why quads beat triangles

The solver never asks for an *exact* key, because noisy stars give slightly different codes. Instead, it asks for every index code within a distance $r$ of the query code. Astrometry.net stores the codes in a **kd-tree** (short for k-dimensional tree). A kd-tree is a binary tree that splits space along one coordinate at a time. So a radius query only visits the few cells near the query. The default code tolerance in the source is 0.01.

The main test data of the paper come from the SDSS (Sloan Digital Sky Survey). SDSS is a large survey that photographs the sky with a dedicated 2.5 meter telescope. Each SDSS image is 2048 by 1489 pixels. Each image covers about 9 by 13 arcminutes (an arcminute is 1/60 of a degree), slightly less than one millionth of the sky.

In the SDSS experiment of the paper, the solver searched within 0.01. The authors describe that radius as well into the tail of the measured distances between a query quad and its correct index quad.

```
import numpy as np
from scipy.spatial import cKDTree

def quad_code(A, B, C, D):
    ab = B - A
    s = ab @ ab
    cos, sin = (ab[0] + ab[1]) / s, (ab[1] - ab[0]) / s
    def frame(P):
        d = P - A
        return [d[0]*cos + d[1]*sin, -d[0]*sin + d[1]*cos]
    return np.array(frame(C) + frame(D))

q = quad_code(np.array([300., 180.]), np.array([100., 100.]),
              np.array([240., 110.]), np.array([170., 180.]))
print(q.round(4))                 # [0.181  0.5776 0.7845 0.3362]

codes = np.random.default_rng(0).uniform(0, 1, (100_000, 4))
codes[42] = q + 0.003             # the true match, slightly noisy
tree = cKDTree(codes)
print(tree.query_ball_point(q, r=0.01))   # [42]
```
*The toy quad, looked up among 100,000 random 4D codes with a radius-0.01 kd-tree query. Only the planted true match comes back.*

Every code that comes back is a **hypothesis**: the claim that the 4 image stars are these 4 catalog stars. The danger is coincidental neighbors. The paper's term for this danger is the **oversubscription** of code space. Oversubscription is the number of codes in the index times the fraction of code space that each code effectively occupies. If that product is large, every query hits many random codes. The solver must then reject each one by expensive verification.

Take a simplified uniform model. C and D each fall in a disk of area $\pi/2$. The circle on AB has radius root 2 over 2, so its area is pi times one half. The two symmetry rules divide the region by 4.

A query ball of radius $t$ in 4D has volume $\pi^2 t^4/2$. That formula is the standard volume of a ball in four dimensions. It is the counterpart of pi r squared for a disk and four thirds pi r cubed for a sphere.

The fraction is the volume of the ball over the volume of the code region. The region is pi over 2 times pi over 2, divided by 4, which is pi squared over 16. Divide pi squared t to the 4 over 2 by that region, and the result is $8t^4$.

The analogous triangle code has one free star and one symmetry rule. It gives $4t^2$: a query disk of area pi t squared, divided by a region of pi over 2 halved, which is pi over 4.

**Animation: Expected chance matches per query (uniform-code toy model)**
1. At t = 0.01 a quad code covers 8e-8 of code space and a triangle code 4e-4. With a million codes that is 0.08 chance matches per quad query versus 400 per triangle query.
2. Halve the tolerance: quads drop 16x (t to the 4th), triangles only 4x (t squared). Simplified: real codes are not uniform and the index is split by scale.
3. Double the tolerance to absorb more noise: quad false matches rise 16x but stay manageable for modest indexes; triangles become hopeless.

This comparison is the paper's argument for quads. A quad is like two triangles that share an edge, so it nearly squares the distinctiveness. Why not five stars, a quint? A quint has two costs:

- The detector must find all k stars in the image, *and* the catalog must contain them. Both conditions together get less likely as k grows.
- Nearest-neighbor search slows in higher dimensions. Quints need 6D: 5 stars give 10 coordinates, minus the 4 that a similarity transform removes.

The paper tested all three on 4000 SDSS images. It used tolerances that capture 95% of correct matches: 0.0064 for triangles, 0.0095 for quads and 0.011 for quints.

**Animation: Percent of SDSS test images solved vs CPU time (Lang et al. 2010)**
1. After 0.1 s of CPU per image, quads have already solved 57.45% of images; triangles 0.20%, drowning in coincidental matches.
2. After 1 s: quads 92.20%, triangles 28.07%, quints 36.67%. Quints are distinctive but need many quads tried before one is fully present.
3. After 10 s: quads 99.28%, triangles 78.58%, quints 72.75%.
4. Final rates (brightest 50 stars): triangles 99.97%, quads 99.33%, quints 96.25%. Triangles eventually find more, but far too slowly.

**Building the index.** Lang et al. lay an equal-area HEALPix grid over the sky. HEALPix (hierarchical equal area isolatitude pixelization) is a standard way to cut the sphere into cells of equal area. The cells are about a third the size of the target images. The authors keep the 10 brightest stars per cell. Then they try to build one quad per cell whose center lies in the cell and whose diameter is in the chosen range.

The builder skips stars that are already in too many quads. So no single star, which might be missing in a photo, carries too much weight. A typical run makes 16 passes and lets each star join up to 8 quads. The SDSS index held about 100 million stars and 150 million quads, about 5 GB.

Images come in any size, so there is a family of sub-indexes. Each sub-index covers a narrow range of quad diameters. The current docs list the 4100 and 5200 series. For example, index-5202 covers 4.0 to 5.6 arcminute quads. The docs suggest index files whose quads are 10% to 100% of your image size.

**Animation: Building an index on a 6 x 6 patch of 0.5 degree cells (synthetic sky)**
1. Stars per cell in the synthetic catalog of the lab lessons (4000 stars, about 35 per square degree). Counts range from 1 to 15; the highlighted cells hold more than 10.
2. Keep the 10 brightest stars per cell: dense cells are capped, sparse ones keep everything. Over the whole synthetic sky, 3720 of the 4000 stars survive.
3. Pass 1: each cell gets one quad whose center (the midpoint of its widest pair) lies in the cell and whose diameter is 0.5 to 0.71 degrees, 1 to root 2 times the cell side.
4. Pass 2 adds a second quad per cell. Stars are tried brightest first, but a star already used in 8 quads is skipped, so later passes reach fainter stars.
5. After 16 passes most cells hold 13 to 16 quads; one has only 9, where fewer valid quads could be built. The full index: 5385 quads, using 82% of the kept stars. Simplified: a square grid, not HEALPix.

The rules in the figure are the paper's. The cells are about a third the size of the query images, and each cell keeps 10 stars. So a typical image contains about a hundred index stars. For the SDSS index, the cells were about 4 x 4 arcminutes. The quads were 4 to 5.6 arcminutes across, 1 to root 2 times the cell side, the same ratio as in the figure. The build used 16 passes, with each star allowed in at most 8 quads.

The general recipe of the paper ends with passes that lift the reuse limit for cells that still lack a quad. These passes fall within its typical total of 16 passes. The reason: a quad of over-used stars beats no quad at all. The toy skips that step.

**Animation: Which index files a 1 degree image needs (Astrometry.net docs)**
1. Each index file holds quads in one narrow diameter band, in arcminutes. The 5200 series covers small quads, the 4100 series larger ones.
2. A 1 degree wide image wants quads 10% to 100% of its size, 6 to 60 arcminutes: files 5203 to 5206 and 4107 to 4109, exactly the docs' example.
3. The docs add that one or two files in the middle of the range (say 5205, 5206 and 4107) may solve the same images faster. The paper's SDSS tests used one file at the 5202 scale.

> **tip:** Tell solve-field (the Astrometry.net command-line solver) roughly how big the image is, with `--scale-low` and `--scale-high`. This hint makes the solver a lot faster. The solver skips index files with quads of the wrong size. It also rejects matches that would imply an out-of-range scale, before it runs verification.

**Quiz:** You double the code-match tolerance to handle a noisy camera. In the uniform toy model, by what factor do chance matches per query grow for quads?
A. 2x
B. 4x
C. 8x
D. 16x

*Answer:* D. 16x. The query region is a 4D ball whose volume grows as t to the 4th power. So doubling t multiplies chance matches by 16. For 2D triangle codes, the factor would be 4x. For this reason, quads tolerate a larger index before verification costs explode.

**Quiz:** Why did quint (5-star) indexes solve images more slowly than quads, even though a quint match is almost always correct?
A. 6D kd-tree lookups are impossible
B. The solver must try many quints before finding one whose 5 stars are all in both the image and the index, and higher-dimensional search is slower
C. Quint codes are not scale invariant
D. Quints produce more coincidental matches than triangles

*Answer:* B. The solver must try many quints before finding one whose 5 stars are all in both the image and the index, and higher-dimensional search is slower. The paper reports that for over 80% of solved images, the first quint match found was correct. The cost is elsewhere. The chance that all 5 stars are detected and catalogued is lower, so the solver tries many more quints. Near-neighbor search also slows with dimension.

## Lesson 6: Verification: accepting a match only when the odds reach a billion

Lookup produces a very large number of hypotheses. In the SDSS run, the solver tried over 180 million quads. They produced about 77 million index matches, for 182,221 images. Many matches implied an image scale outside the allowed range. The solver dropped those cheaply, so the full verification ran about 6 million times. The verifier must reject almost all of these hypotheses and accept a true one quickly.

The verifier asks one question: *if this alignment were right, where else in the image should stars be?* A true alignment predicts the positions of dozens of other stars. A quad that matches by coincidence predicts nothing.

Lang et al. frame verification as a Bayesian decision between two models. The **foreground** model F says that the alignment is true. The **background** model B says that the alignment is false. The **Bayes factor** $K = p(D \mid F)/p(D \mid B)$ compares how well each model explains the observed star positions D.

Bayes' rule in odds form links K to belief. The posterior odds of F (the odds after seeing the stars) equal K times the prior odds (the odds before looking). So K is the factor by which the evidence shifts belief.

Two more ingredients set the bar for acceptance. The first is a prior odds of $10^{-6}$ that any given proposal is correct. The second is a utility table that makes a false positive cost 1999 times what a correct answer gains. The table scores four outcomes:

- A true positive (accepting a correct match) earns plus 1.
- A true negative (rejecting a wrong one) earns plus 1.
- A false negative (rejecting a correct match) costs 1.
- A false positive (accepting a wrong one) costs 1999.

$$
K > \frac{p(B)}{p(F)}\cdot\frac{u(TN)-u(FP)}{u(TP)-u(FN)} = 10^{6}\cdot\frac{1-(-1999)}{1-(-1)} = 10^{6}\cdot 1000 = 10^{9}
$$
*Accept when the expected utility of accepting beats the expected utility of rejecting. With the paper's prior and utilities, this rule becomes a Bayes factor threshold of one billion. That value matches the default odds-to-solve of 1e9 in solve-field, Astrometry.net's command-line solver.*

Here is where the threshold comes from. Let P be the probability that the match is right.

- Accepting earns P times the true positive utility, plus 1 minus P times the false positive utility.
- Rejecting earns P times the false negative utility, plus 1 minus P times the true negative utility.

Accepting wins when the posterior odds, P over 1 minus P, exceed a ratio. The ratio is the true negative utility minus the false positive utility, over the true positive utility minus the false negative utility. Here that ratio is (1 plus 1999) over (1 plus 1), which is 1000. The posterior odds are K times the prior odds of 1 in a million. So K must exceed 1000 times a million, which is one billion.

The verifier scores each image star in brightness order. Under B, a star is equally likely anywhere in the image of area $A$, so its density is $1/A$. Under F, a star is one of two kinds:

- A *distractor*: a star with no catalog counterpart (an artifact, a planet, a missing catalog entry). Distractors spread uniformly over the image.
- A star in a Gaussian blob around one of the $N_R$ catalog stars that the alignment predicts in the field. A Gaussian blob is a bell-shaped 2D normal distribution with width sigma.

The verifier multiplies each per-star ratio into K, so it adds the log of each ratio.

The ratio in the next formula comes from dividing F's density by B's density. Under F, a fraction d of stars are distractors, with density d over A. The other 1 minus d split equally among the $N_R$ blobs. Each blob is a 2D Gaussian. Its height at distance r from its center is e to the minus r squared over 2 sigma squared, divided by 2 pi sigma squared.

Only the nearest predicted star matters, because the others are too far for their blobs to contribute. Dividing by B's density 1 over A turns d over A into d. It also multiplies the blob term by A. The result is d plus (1 minus d) times A over $N_R$ times the Gaussian.

$$
\frac{p(\text{star}\mid F)}{p(\text{star}\mid B)} = d + (1-d)\,\frac{A}{N_R}\cdot\frac{1}{2\pi\sigma^2}\,e^{-r^2/2\sigma^2}
$$
*Simplified from the paper's description and the verify code. In words: the ratio is d plus (1 minus d) times A over N sub R times a Gaussian of r. Here d is the distractor fraction (default 0.25), r is the distance to the nearest predicted catalog star, and sigma is the combined position error.*

**Toy numbers.** Take a 1000 x 1000 px image ($A = 10^6$), $N_R = 50$ predicted catalog stars, $\sigma = 1$ px and $d = 0.25$.

- A star exactly on a prediction scores a ratio of 2387.6 ($\log_{10} = 3.38$).
- A star 1 px off scores 1448.2 (3.16).
- A star 3 px off scores 26.8 (1.43).

These values come straight from the formula. 0.75 times a million over 50 is 15,000. Divided by 2 pi, that is 2387.3, and adding d gives 2387.6. At 1 px, the Gaussian factor e to the minus one half (0.607) gives 1448.2. At 3 px, the factor e to the minus 4.5 (about 0.011) leaves 26.8.

A star with no prediction nearby scores about 0.25, which is only d ($\log_{10} = -0.60$). The Gaussian term has dropped to nearly zero. This score is mild evidence *against* F, because F spends 75% of its probability on the blobs.

**Animation: Running log10 Bayes factor for a true alignment, star by star**
1. Star 1 lands 0.4 px from a predicted catalog star: log10 K = 3.34.
2. Star 2 lands 0.7 px from a prediction: +3.27, total 6.61. Already a million to one, but not yet past the 1e9 bar.
3. Star 3 has no counterpart (maybe a satellite or a defect): it costs 0.60, total 6.01. One distractor does not sink a true match.
4. Star 4 at 0.3 px: total 9.37, past log10 K = 9. With the default settings the solver can accept here.
5. More stars keep piling on evidence (12.49, then 15.81). True matches typically reach overwhelming odds; the paper notes that keeping only the 50 brightest SDSS stars would have given similar results.

A *false* alignment predicts catalog stars at effectively random places. Each image star then usually lands far from all 50 predictions and contributes about $-0.60$. After 6 stars, log10 K is about $-3.61$ and falling.

How likely is a false alignment to pass by luck? Under B, one star lands within $3\sigma$ of any of the 50 predictions with probability $50 \cdot \pi \cdot 3^2 / 10^6 = 0.0014$. Take the 20 brightest stars. Count each star as an independent try with that probability (a binomial count):

- at least 1 chance hit: 0.028
- at least 2: 3.7e-4
- at least 3: 3.2e-6
- at least 4: 1.9e-8

Each chance hit is worth roughly 1.4 to 3.4 in log10 K. So a false alignment needs several independent lucky hits to approach 9. The probability falls by roughly a factor of 100 per extra hit.

**Predict:** With the paper's thresholds, there were no false positives on 182,221 SDSS images. What kind of input image do you think still fools the verifier?

*Answer:* Images that break the model's assumption that unmatched stars scatter at random. The paper's example is a photo crossed by the International Space Station, whose streak became a *line* of detected sources. That line aligned with a line of false sources in USNO-B (the United States Naval Observatory B catalog, built from scanned photographic plates). Those false sources came from the writing on one scanned plate. Correlated structure in both image and catalog makes many 'hits' at once. So the independent-hits arithmetic no longer applies.

> **warn:** The verification math assumes that stray detections are independent and uniform. Satellite trails, diffraction spikes, plate scratches and dense clusters break that assumption. Diffraction spikes are the straight rays that bright stars show. Light bends around the supports that hold the telescope's secondary mirror and makes those rays. So false positives in these cases are far more common than the formula predicts. Mask streaks before solving.

> **key:** Retrieval is cheap and noisy; verification is strict. Each match is a full alignment that predicts many other stars. The Bayes factor multiplies independent evidence. So a true match passes 1e9 within a few stars, while chance matches almost never do.

**Quiz:** You lower the prior odds that a proposal is correct from 1e-6 to 1e-8. The utilities stay the same. What is the new Bayes factor threshold?
A. 1e9
B. 1e10
C. 1e11
D. 1e7

*Answer:* C. 1e11. The threshold is (p(B)/p(F)) times (true negative utility minus false positive utility) over (true positive utility minus false negative utility). That gives 1e8 x 2000/2 = 1e11. Lower prior belief in any one proposal means that the verifier needs more evidence before it accepts.

**Quiz:** During verification, star 3 of a true alignment is a satellite with no catalog counterpart. Why does the foreground model include a distractor term d? Why not put all probability on the predicted catalog stars?
A. Without it, any single unmatched star would give a ratio near zero and could veto a correct alignment
B. To make the computation faster
C. Because the background model also has a distractor term
D. To make the false positive rate exactly zero

*Answer:* A. Without it, any single unmatched star would give a ratio near zero and could veto a correct alignment. Suppose F gave zero probability to stars away from predictions. Then one artifact, planet or catalog gap would multiply K by almost zero. The mixture with d = 0.25 caps the penalty at about -0.6 in log10 per stray star. So real images with junk still solve.

## Lesson 7: From an accepted match to a WCS header, and the triangle alternative

An accepted hypothesis pairs image stars with catalog stars. To publish the result, the solver fits a mapping from pixels to the sky. It writes the mapping in the **WCS** (World Coordinate System) convention of FITS (Flexible Image Transport System, the standard astronomy image file format). The WCS papers are Greisen and Calabretta 2002 and Calabretta and Greisen 2002. The core chain for a simple solution has three steps:

1. Subtract the reference pixel **CRPIX**, the pixel that anchors the mapping.
2. Multiply by the 2 x 2 **CD** matrix (degrees per pixel, including rotation) to get *intermediate world coordinates* (x, y).
3. Deproject (x, y) onto the sphere around the reference sky position **CRVAL**. Use the projection named in CTYPE (the coordinate type keyword), typically **TAN** (gnomonic) for optical cameras.

Gnomonic means projecting from the center of the sphere onto the plane that touches the sphere at CRVAL. An ideal camera lens does the same.

$$
\begin{pmatrix} x \\ y \end{pmatrix} = \mathbf{CD}\begin{pmatrix} p_1 - r_1 \\ p_2 - r_2 \end{pmatrix},\qquad R_\theta = \frac{180^\circ}{\pi}\cot\theta \;\;(\text{TAN})
$$
*Pixel p, reference pixel r (CRPIX). The TAN projection relates the radial distance in the (x, y) plane to the native latitude theta. Native means measured in the projection's own spherical coordinates, whose pole sits at the reference point. Theta is 90 degrees at the reference point.*

In words: the CD matrix turns the pixel offset into a flat (x, y) offset in degrees. The TAN rule puts a star at angle rho from the reference point at distance tan rho from the center of the plane. The factor 180 over pi turns radians into degrees. The native latitude theta is 90 degrees minus rho. That is why the formula uses cot theta.

**Animation: How a WCS turns a pixel into a sky position**
1. Reading a WCS: subtract the reference pixel, apply the linear CD matrix, then project onto the sky.
2. Solving a WCS runs the other way: the matched star pairs determine the CD matrix and the sky position of the reference point.
3. Simplified: Astrometry.net then fine-tunes the fit with more matched stars and by default adds SIP (simple imaging polynomial) terms, small polynomial corrections for lens distortion, on top of TAN.

**Toy fit.** Suppose the matched catalog stars for our quad A, B, C, D have these tangent-plane positions: (-91.8, -749.3), (-386.9, -1063.2), (-141.7, -926.7) and (-327.9, -859.0). The units are arcsec, relative to the field center. The next blocks show how the positions come from RA and Dec. The catalog noise is about 0.1 arcsec.

A least-squares similarity fit solves for 4 unknowns from 8 equations. The fit gives these results:

- scale **2.000 arcsec/px**
- rotation **24.98 degrees**
- rms (root mean square) residual 0.12 arcsec per coordinate
- the image center pixel (500, 500) maps to within 0.4 arcsec of the field center

As a CD matrix in degrees per pixel:

$$
\mathbf{CD} \approx \begin{pmatrix} 5.036\times10^{-4} & -2.346\times10^{-4} \\ 2.346\times10^{-4} & 5.036\times10^{-4} \end{pmatrix},\qquad \sqrt{\det \mathbf{CD}}\times 3600 = 2.000''/\text{px}
$$
*Toy numbers computed with numpy. Mirroring the image flips the sign of det CD. That is one reason the solver tracks parity.*

**Where tangent-plane positions come from.** Reading a WCS ends with a deprojection. Building a WCS starts with the forward projection of each catalog star onto the plane that touches the sky at the reference point. Calabretta and Greisen do the projection in two steps:

1. Rotate the sky so the reference point becomes the pole of *native* spherical coordinates (their equation 5). For zenithal projections such as TAN, the pole is the reference point. The default native longitude of the celestial pole (LONPOLE) is 180 degrees.
2. Apply TAN: $R_\theta = (180^\circ/\pi)\cot\theta$ (equation 54) and $x = R_\theta\sin\phi$, $y = -R_\theta\cos\phi$ (equations 12 and 13).

Multiplying out gives the classic *standard coordinates* xi and eta below. Here c is the angle between the star and the reference point. We checked numerically that both routes agree.

$$
\cos c = \sin\delta_0\sin\delta + \cos\delta_0\cos\delta\cos(\alpha-\alpha_0),\quad \xi = \frac{\cos\delta\,\sin(\alpha-\alpha_0)}{\cos c},\quad \eta = \frac{\cos\delta_0\sin\delta - \sin\delta_0\cos\delta\cos(\alpha-\alpha_0)}{\cos c}
$$
*Star at (alpha, delta), reference point CRVAL at (alpha_0, delta_0). xi points east and eta points north, in radians; times 180/pi gives degrees. Dividing by cos c makes the projection gnomonic.*

**Animation: Projecting star A about the field center (RA 150, Dec 30)**
1. We place the toy field center at RA 150, Dec 30 (any choice works). Star A's catalog position follows from the tangent-plane values used in the toy fit.
2. Star A is 0.02938 degrees west of the center in RA. Note the RA difference is not an angle on the sky by itself; the cos(dec) factor below converts it.
3. cos c = 0.9999933: star A is 0.20969 degrees from the reference point, so its native latitude theta is 89.79031 degrees.
4. The standard coordinates: 91.79 arcsec west and 749.30 south of the center, the toy fit's starting position (-91.8, -749.3) up to rounding of the 5-decimal RA and Dec.

**Fitting CRVAL: move the tangent point.** A fit needs a tangent point before it can project the catalog stars. Yet the tangent point is one of the unknowns. Astrometry.net's `fit-wcs.c` solves this circular problem in two steps.

First, with no starting WCS, it uses the normalized mean of the matched stars' unit vectors as CRVAL. It uses the mean of their pixels as CRPIX. It projects the stars there and fits the CD matrix. For the toy quad, that gives CRVAL (149.92415, 29.75011) and CRPIX (202.5, 142.5), the quad's own center.

Second, it moves the reference to a chosen pixel, such as the image center (solve-field's `--crpix-center`). It reads that pixel's sky position from the first fit and makes that position the new tangent point. Then it re-projects the stars and refits with CRPIX fixed.

Under this general fit (not the similarity fit), pixel (500, 500) lands 0.47 arcsec from the center. After the refit, CRVAL is 0.45 arcsec off, and the four stars fit to 0.14 to 0.17 arcsec. Simplified: our refit solves a general least-squares CD. `fit-wcs.c` instead takes the rotation from a singular value decomposition and the scale from the ratio of spreads.

**SIP: distortion on top of TAN.** Real lenses are not perfect gnomonic cameras. The SIP (simple imaging polynomial) convention of Shupe et al. (2005) adds polynomial terms before the CD matrix. CTYPE values such as `RA---TAN-SIP` flag these terms.

Let u, v be the pixel offsets from CRPIX. Then f and g hold the quadratic and higher terms. Their coefficients are A_p_q and B_p_q, up to orders A_ORDER and B_ORDER.

solve-field fits SIP terms of order 2 by default when it fine-tunes ("tweaks") a solution. `--tweak-order` changes the order, and `--no-tweak` skips the step.

The polynomial comes last for a reason. The solver fits the polynomial to the residuals of known star pairs, and the pairs come from the linear solution. The quad code itself assumes a conformal image (a scaled, rotated tangent-plane view, in Lang et al.'s words). Even distorted images usually have nearly conformal regions where a quad matches.

$$
\begin{pmatrix} x \\ y \end{pmatrix} = \mathbf{CD}\begin{pmatrix} u + f(u,v) \\ v + g(u,v) \end{pmatrix},\qquad f(u,v) = \sum_{p+q \le \text{A\_ORDER}} A_{pq}\,u^p v^q
$$
*Equations 1 and 2 of the SIP convention (g uses B_pq). Here u, v are pixel offsets from CRPIX. x, y are intermediate world coordinates in degrees, which TAN then deprojects.*

**The triangle alternative.** Sometimes you already have two images of overlapping sky, not an image and an all-sky catalog. The search is then far smaller, and triangles work well. Groth (1986) matched all triangles among about 20 to 30 bright stars per list.

Next, Groth removed false matches with one observation: true matches share one magnification. The log of the perimeter ratio clusters for true matches and scatters for false ones. Groth estimated that the total work grows as about $n^{4.5}$.

Valdes, Campusano, Velasquez and Stetson (1995) streamlined this method for the catalog matching in FOCAS (the faint-object classification and analysis system). Each triangle becomes a point $(b/a, c/a)$ in a 2D *triangle space*, with sides sorted so that a is the longest. This point does not change under shift, rotation, scale and mirroring.

They drop triangles with b/a above 0.9: long thin ones whose short side crowds one corner of the space. They match triangles closer than a tolerance (their example uses 0.002). Every matched triangle casts a vote for each of its three object pairs in a vote array. The top six vote-getters seed a transform. Iterative clipping then refines the transform, with the 60th percentile of squared residuals as its noise estimate. Lists of 20 to 100 bright objects were practical, with little gain beyond about 40.

[astroalign](https://github.com/quatrope/astroalign) (Beroiz, Cabral and Sanchez 2020) is a modern version. It works in five steps:

1. For each bright star, form the 10 triangles (5 stars choose 3) among the star and its 4 nearest neighbors. Astronomers call such small star patterns asterisms.
2. Describe each triangle by side ratios $(L_2/L_1, L_1/L_0)$. Here $L_0$, $L_1$ and $L_2$ are the sides sorted from shortest to longest. The two ratios match the 6 minus 4 equals 2 shape numbers of a triangle.
3. Match the triangles with kd-trees.
4. Fit the transform with RANSAC (random sample consensus). RANSAC fits to a few randomly chosen matches and keeps the fit that most other matches agree with.
5. Accept the transform when it fits 80% of the remaining points (or 10, whichever is smaller).

> **tip:** In their discussion, Lang et al. expect that a triangle index might do better for images much larger in angular size than SDSS fields. They expect that a quint index (five-star patterns) might do better for smaller ones. Quads were the best trade-off at SDSS size. Spacecraft star trackers sit at the wide end. Lesson 8 builds the calibrated tracker version.

> **key:** A match is not the end product. The solver turns matched star pairs into CRPIX, CRVAL and a CD matrix under a TAN projection. Any FITS tool can then use these values to label every pixel with RA and Dec.

**Quiz:** Your first WCS fit used the stars' center of mass as the tangent point, with CRPIX at the quad's mean pixel (202.5, 142.5). You now set CRPIX to the image center (500, 500) but leave CRVAL unchanged. What is wrong?
A. Nothing; CRPIX and CRVAL are independent settings
B. Only the CD matrix needs rescaling, by the ratio of the two pixel distances
C. The projection type must change from TAN to SIN
D. CRVAL must be the sky position of the CRPIX pixel, so it has to be moved (and the stars re-projected and refit) along with CRPIX

*Answer:* D. CRVAL must be the sky position of the CRPIX pixel, so it has to be moved (and the stars re-projected and refit) along with CRPIX. CRPIX and CRVAL describe one point: this pixel is at that sky position, and the tangent plane touches the sky there. Moving one without the other shifts the whole solution. `fit-wcs.c` reads the new pixel's sky position from the first fit and makes that position the tangent point. Then it re-projects the stars and refits.

**Quiz:** You have hundreds of frames of the same field from one night and want to stack them. Which approach fits best?
A. Blind-solve each frame against an all-sky quad index, every time
B. Use SIFT descriptors on the star patches
C. Register frames to each other with triangle asterism matching (as in astroalign), solving only one frame blind if you need sky coordinates
D. Assume the frames are already aligned

*Answer:* C. Register frames to each other with triangle asterism matching (as in astroalign), solving only one frame blind if you need sky coordinates. Frame-to-frame registration has a tiny search space. In that space, triangle matching plus RANSAC is fast and reliable. Blind all-sky solving is for images when you do not know where they point. A blind solve for every frame wastes work.

**Quiz:** A solved WCS has CD matrix entries giving sqrt(|det CD|) = 0.000556 degrees per pixel. What is the pixel scale in arcseconds?
A. 0.556 arcsec/px
B. 33.4 arcsec/px
C. 0.0333 arcsec/px
D. 2.0 arcsec/px

*Answer:* D. 2.0 arcsec/px. One degree is 3600 arcsec, so 0.000556 x 3600 = 2.0 arcsec per pixel. The square root of the determinant removes the rotation and leaves the linear scale.

**Quiz:** Groth's triangle matcher discards matched triangle pairs whose log perimeter ratio is far from the average. Why does that step remove false matches?
A. False matches have larger perimeters
B. All true matches share one magnification between the lists, so their log perimeter ratios cluster, while false matches scatter
C. The perimeter is not scale invariant
D. It removes triangles with clockwise orientation

*Answer:* B. All true matches share one magnification between the lists, so their log perimeter ratios cluster, while false matches scatter. Between two lists there is a single scale factor. Every truly corresponding triangle shows the same perimeter ratio. Coincidental shape matches come from unrelated triangles of any size, so their ratios spread out. The same idea appears in Astrometry.net's scale-range check.

## Lesson 8: Star trackers: lost-in-space with a calibrated camera

A star tracker is a spacecraft camera with one job: attitude. Which way is the spacecraft pointing, and what is its roll? The tracker knows its own optics.

Take a 1024 px wide camera with a 20 degree field of view. In an ideal pinhole camera, a star at angle theta from the optical axis lands f tan(theta) px from the image center. Here f is the focal length in pixels. This rule is the TAN projection of lesson 7; the optional course reference-marker-measurement covers the full camera model. The edge is 10 degrees out, so f = 512 / tan(10 degrees) = 2903.7 px.

Each centroid (x, y), measured from the image center, becomes a direction vector (x, y, f) scaled to length 1. The angle between two stars is then a measured fact. That angle stays the same however the spacecraft turns. There is no unknown scale to divide out; in lesson 4, the quad code's frame did that job.

The Astrometry.net paper notes that star trackers use triangles of bright stars. Their fields span tens of degrees with only dozens of bright stars. The open-source solver tetra3, from the European Space Agency, uses four-star patterns of angles.

$$
\mathbf{v} = \frac{(x,\,y,\,f)}{\sqrt{x^2+y^2+f^2}},\qquad \theta_{12} = 2\arcsin\!\left(\tfrac{1}{2}\,\lVert \mathbf{v}_1-\mathbf{v}_2\rVert\right)
$$
*Pinhole camera with focal length f in pixels. A chord between two points on the unit sphere has length 2 sin(theta/2), so the arcsine recovers the angle. tetra3 computes edges exactly this way.*

**Predict:** Two stars exactly 1 degree apart appear in this 20 degree camera. First they sit at the image center, then 8.5 to 9.5 degrees off axis. Their pixel separation is 50.68 px at the center. What is it off axis?

*Answer:* It is **51.95 px** when the pair points away from the center (radially). It is **51.24 px** when the pair lies across that direction (tangentially). A gnomonic camera stretches the sky toward the edges, by up to 2.5% here. Angles from the unit vectors give 1.0000 degree in every case. So pixel-distance ratios are *not* exactly invariant across a wide field, while angle ratios are.

**The tetra3 pattern.** Pick four stars and compute the 6 angles between every pair. Sort the angles. Divide the 5 smaller angles by the largest. The result is 5 numbers between 0 and 1 that ignore the camera's attitude.

tetra3 then quantizes each ratio into bins. The number of bins per ratio is round(1 / (4 x pattern_max_error)), which is 50 for the default error of 0.005. The 5 bin numbers form the key. The solver turns the key into a slot of a hash table twice as long as the number of patterns:

1. Combine the bins as $\sum_i k_i\,50^i$.
2. Multiply by the constant 2654435761.
3. Reduce modulo the table size.

Quadratic probing resolves collisions: try slot plus 1, plus 4, plus 9, and so on.

**Animation: A four-star pattern key, step by step**
1. Four stars at pixels (-180, 95), (210, 160), (40, -230), (-60, -40) from the center of the 20 degree camera. The six angles S1-S2, S1-S3, S1-S4, S2-S3, S2-S4, S3-S4.
2. Sort them. Sorting removes the arbitrary star labels: any naming of the four stars gives the same list.
3. Divide the five smaller angles by the largest, 8.3714 degrees.
4. Multiply by 50 and round down: the key (21, 25, 39, 46, 46). With 100,000 patterns (a 200,000 slot table) it hashes to slot 199,731.
5. At solve time tetra3 probes every key within plus or minus 0.005 of each ratio. Here that spans 2, 2, 1, 2 and 1 bins: 8 keys to look up.

**Checking the invariance.** Turn the camera by Euler angles of 3, -2 and 40 degrees (three successive rotations about its axes). The same four stars land at new pixels. The sorted angles come out identical to four decimals. Ratios of *pixel* distances for the same stars do move: from 0.5047 to 0.5065, and from 0.9293 to 0.9268. That shift uses up to half the 0.005 tolerance, and the wide-field stretching above causes it.

**Noise.** With centroid noise of 0.5 px, the ratios scatter by 0.0015 to 0.002. The exact key survives in 94.4% of 2000 trials. At 1 px it survives in 72.6%, and at 2 px in 34.5%. A key within one bin of the original survives in at least 99.9% of trials at all three levels. That is why tetra3 probes a box of keys instead of one.

**Verification.** For each candidate match, tetra3 computes the attitude. It predicts where the catalog's nearby stars should appear. Then it counts image stars within `match_radius` (default 0.01 of the field width) of a prediction.

Next it asks how likely that many matches are by chance. One random star hits a prediction with probability $p = N_{near}\,r^2$. The false-match probability is a binomial tail over the N image stars, with 2 matches subtracted as degrees of freedom (the source's words).

tetra3 divides the default `match_threshold` of 0.001 by the number of patterns in the database. This division corrects for testing many patterns.

**Animation: tetra3 chance-match odds: 20 image stars, 30 predicted, r 0.01**
1. Shown as -log10 of the probability that the matches are chance. With p = 30 x 0.01 squared = 0.003 per star, 4 matches give 1.7e-3 and 6 give 3.8e-7.
2. With a database of a million patterns the bar is 0.001 / 1e6 = 1e-9 (9 on this scale): 7 matches give 3.6e-9 and fail, 8 matches give 2.7e-11 and pass.

**Tracker versus Astrometry.net.** tetra3's default database targets 10 to 30 degree fields with stars to magnitude 7. Magnitude is astronomy's logarithmic brightness scale: smaller numbers are brighter, and 5 magnitudes is a factor of 100 in flux. The database uses 10 pattern stars and 30 verification stars per field-sized region. By default tetra3 tries every 4-star pattern among the 8 brightest detected stars, which is 70 patterns. Its README reports about 10 ms per solve (excluding star extraction) at about 10 arcsec accuracy.

Astrometry.net faces the opposite situation:

- fields that can be far smaller than a degree
- an unknown scale
- hundreds of faint stars
- a similarity-invariant quad code in a kd-tree
- a Bayes-factor bar of 1e9

> **tip:** The angle ratios survive a moderately wrong guess of the field of view (FOV). A small error stretches all angles by nearly the same factor. tetra3 uses this property: it hashes with an initial FOV. Then it measures the real FOV from the largest catalog edge divided by the largest image edge. Passing `fov_estimate` and `fov_max_error` makes it much faster.

> **warn:** Calibration is an assumption, not a gift. (Lesson 5 of the optional reference-marker-measurement course shows how to make and check a calibration.)
> 
> A wrong focal length or uncorrected lens distortion bends the measured angles. The ratios bend with them, and the ratios have only 0.005 of tolerance. The wide-field stretching above already uses half of that tolerance for pixel distances. The solver tetra3 accepts a `distortion` setting (or a range to search) for exactly this reason.

> **key:** Know the optics, and every pair of stars gives a true angle. A 4-star pattern of sorted angle ratios is then a compact key that does not depend on attitude. The solver tetra3 quantizes that key into a plain hash table. A binomial chance-match test then confirms the match in milliseconds.

**Quiz:** Why can a star tracker hash pairwise angles directly, while Astrometry.net must build a similarity-invariant code from pixel positions?
A. Star trackers see brighter stars, which have more accurate positions
B. Angles are only defined for wide fields
C. The tracker knows its focal length, so pixels convert to true angles; a blind solver does not know the pixel scale
D. Astrometry.net's kd-tree cannot store angles

*Answer:* C. The tracker knows its focal length, so pixels convert to true angles; a blind solver does not know the pixel scale. Converting a pixel to a direction needs the focal length. A calibrated tracker has the focal length. A blind solver gets images from unknown cameras. So the blind solver must remove the unknown scale (and rotation and shift) with a frame built from the stars themselves.

**Quiz:** A tetra3 database holds 2 million patterns, and match_threshold stays at its default. What chance-match probability must a candidate beat?
A. 1e-3
B. 2e-9
C. 5e-10
D. 1e-6

*Answer:* C. 5e-10. tetra3 divides match_threshold (0.001) by the number of patterns: 0.001 / 2,000,000 = 5e-10. More patterns mean more chances for a coincidence, so each pattern must clear a stricter bar.

## Lesson 9: Lab: a mini plate solver on a synthetic sky, end to end

This lab chains every lesson on synthetic data. The sky is a catalog of 4000 stars, spread uniformly over a cap of radius 6 degrees around RA 150, Dec 30. Their magnitudes run from 5.6 to 12, and star counts grow by a factor $10^{0.5}$ per magnitude. This distribution is a modeling choice, not the real sky.

A perfect TAN camera takes a 900 x 900 px picture at 6 arcsec per pixel (a 1.5 degree field). The camera points at RA 151.8266, Dec 28.8878, with a rotation of 33 degrees. All numbers below come from one run of the lab script (Python 3.9, NumPy 2.0 and SciPy on an Apple M5 Pro, 2 threads).

```
import numpy as np
rng = np.random.default_rng(0)

def tan_basis(t):                    # tangent point t, east e, north n
    e = np.cross([0, 0, 1.0], t); e /= np.linalg.norm(e)
    return t, e, np.cross(t, e)

def tan_project(s, t):              # unit vectors to (xi, eta) in degrees (lesson 7)
    t, e, n = tan_basis(t)
    c = s @ t
    return np.degrees(np.stack([s @ e / c, s @ n / c], -1))

def make_image(cat, mag, center, rot, scale_as, size=900, sigma=0.3,
               miss=0.2, nfalse=10, magerr=0.3):
    th = np.radians(rot)
    cd = scale_as / 3600 * np.array([[np.cos(th), -np.sin(th)], [np.sin(th), np.cos(th)]])
    p = np.linalg.solve(cd, tan_project(cat, center).T).T + size / 2
    inside = np.nonzero(np.all((p >= 0) & (p < size), 1) & (cat @ center > 0))[0]
    keep = inside[rng.uniform(size=len(inside)) >= miss]       # missing stars
    xy = p[keep] + rng.normal(0, sigma, (len(keep), 2))        # centroid noise
    m = mag[keep] + rng.normal(0, magerr, len(keep))           # brightness errors
    xy = np.vstack([xy, rng.uniform(0, size, (nfalse, 2))])    # false detections
    m = np.concatenate([m, rng.choice(mag[inside], nfalse) + rng.normal(0, magerr, nfalse)])
    return xy[np.argsort(m)]                                   # brightest first
```
*Step 1, condensed from the lab script. Project catalog stars with a known WCS. Then damage the list the way detection does (lesson 2).*

The field contains 81 catalog stars. The script drops 20% of them at random. It adds 0.3 px of centroid noise, 0.3 magnitudes of brightness error and 10 false detections. That leaves 78 detections (68 real), with 3 false ones among the 25 brightest. Brightness errors matter because the solver tries the brightest stars first.

```
from scipy.spatial import cKDTree

def quad_code(A, B, C, D):            # lesson 4: A to (0,0), B to (1,1)
    ab = B - A; s = ab @ ab
    c, si = (ab[0] + ab[1]) / s, (ab[1] - ab[0]) / s
    f = lambda P: [(P - A)[0] * c + (P - A)[1] * si, -(P - A)[0] * si + (P - A)[1] * c]
    return np.array(f(C) + f(D))

def canonical(code):                  # symmetry rules of lesson 4
    if code[0] + code[2] > 1: code = 1 - code           # swap A and B
    if code[0] > code[2]: code = code[[2, 3, 0, 1]]     # swap C and D
    return code

# Index (lesson 5): 0.5 degree cells, keep the 10 brightest stars per cell;
# 16 passes, each trying to build one quad per cell, brightest stars first,
# skipping stars already in 8 quads: widest pair A, B with 0.5 <= |AB| <= 0.71
# degrees and midpoint in the cell, plus two stars inside the AB circle,
# coded on the tangent plane at the AB midpoint.
tree = cKDTree(np.array([canonical(q) for q in index_codes]))
```
*Step 2: the quad index. Comments summarize the loop over cells. The loop produced 5385 quads from 3720 kept stars in 0.8 s.*

```
import itertools

def solve(xy, tree, r=0.01, scale=(5.4, 6.6), nstars=25):
    for n in range(4, nstars + 1):               # brightest stars first
        for trio in itertools.combinations(range(n - 1), 3):
            P = xy[list(trio) + [n - 1]]           # every quad using the newest star
            d, a, b = max((np.hypot(*(P[i] - P[j])), i, j)
                          for i, j in itertools.combinations(range(4), 2))
            c, e = [k for k in range(4) if k not in (a, b)]
            mid = (P[a] + P[b]) / 2
            if max(np.hypot(*(P[k] - mid)) for k in (c, e)) >= d / 2:
                continue                           # C and D must be inside the circle
            if d * scale[1] / 3600 < 0.5 or d * scale[0] / 3600 > 0.71:
                continue                           # no index quad of this size
            code = quad_code(P[a], P[b], P[c], P[e])
            for cv in (code, code[[1, 0, 3, 2]]):  # both parities
                for h in tree.query_ball_point(canonical(cv), r):
                    wcs = fit_wcs(P, index_quad_stars(h))   # 4-star hypothesis
                    if log10_bayes_factor(xy, wcs) > 9:    # lesson 6
                        return wcs
```
*Step 3: the search loop. This version leaves out the label bookkeeping (which image star pairs with which catalog star) and the implied-scale check.*

**The run.** The solver tried 24 image quads that passed the circle and size checks. One of them produced a code within 0.01 of an index code: image (-0.1259, 0.7876, 0.3216, 0.0947) against index (-0.1262, 0.7917, 0.3209, 0.0942). The distance between the two codes is 0.0042. The solver verified and accepted that single hypothesis, 2.6 ms after the start. (x can be negative: the circle on AB reaches past both A and B.)

Verification scored the 25 brightest detections, minus the 4 quad stars, in brightness order. It used the code's model: a 1 px blob whose variance grows with squared distance from the quad center, and distractor fraction 0.25.

**Animation: Running log10 Bayes factor for the accepted hypothesis**
1. #1 and #4 are quad stars, so not scored. Detection #2 (by brightness) is a false detection: no prediction within 65 px, so it scores about d = 0.25, log10 -0.60.
2. #3 lands 1.4 px from a prediction whose blob is 2.7 px wide here (far from the quad): +2.21, total 1.61. #5 is fake again: 1.01.
3. #6 sits 0.7 px from its prediction: +2.61, total 3.62. #7, the third fake, costs 0.60.
4. #8, #11 and #12 match (#9 and #10 are quad stars, skipped): totals 5.27, 7.35 and 9.36. Past 9, so the match is accepted after scoring 8 stars.

```
def fit_wcs(pix, s, crpix=(450, 450)):           # lesson 7
    t = s.mean(0); t /= np.linalg.norm(t)          # tangent point: stars' centre of mass
    q = tan_project(s, t)
    cd = np.linalg.lstsq(pix - pix.mean(0), q - q.mean(0), rcond=None)[0].T
    t = pix2sky(crpix, t, pix.mean(0) - np.linalg.solve(cd, q.mean(0)), cd)
    q = tan_project(s, t)                          # move the tangent point to crpix
    cd = np.linalg.lstsq(np.asarray(pix) - crpix, q, rcond=None)[0].T
    return t, np.array(crpix), cd                  # CRVAL, CRPIX, CD

# refine: start from the 9 verified pairs, then match every detection to the
# nearest predicted index star within 5 px, refit, and repeat with 3x the rms
wcs = fit_wcs(pix_of(pairs), stars_of(pairs))
```
*Step 4, condensed: the TAN fit with the tangent point moved to the image center. The full script also folds a tiny leftover offset into CRVAL.*

**Animation: WCS accuracy as more matched stars enter the fit**
1. Error of the image center's sky position against the truth, in arcsec: 2.14 from the quad alone, 1.08 with the verified pairs, 0.08 after matching all 60 detections whose stars are in the index.
2. Rms residual in px on the 9 verified pairs (first two fits) and the 60 refined pairs: 0.90, 0.25, 0.39. The quad fit misses the 5 stars it never saw; the 9-pair fit looks better than it is, as its 6 free numbers absorb part of the noise.

The final solution has scale 6.0007 arcsec per pixel (truth 6.0), rotation 33.018 degrees (truth 33.0) and center error 0.08 arcsec. The residual of 0.387 px matches what the injected noise predicts. Noise of 0.3 px per axis gives a radial rms of 0.3 x root 2 = 0.42 px. The fit absorbs some of the noise, so the residual is a little less. All 60 matched pairs are correct. The other 8 real detections belong to stars that the 10-per-cell cut left out of the index.

The position of the tangent point matters for how you read rotation. Fit the same 60 pairs about their center of mass, 17 px from the image center, and the rotation comes out as 33.025 degrees. The reason: north on the sky points in a slightly different direction there.

```
solve-field --scale-units arcsecperpix --scale-low 5.4 --scale-high 6.6 \
            --crpix-center image.fits     # writes image.wcs, image.corr, ...

from astropy.io import fits
from astropy.wcs import WCS
w = WCS(fits.getheader('image.wcs'))
print(w.pixel_to_world(449.5, 449.5))   # image centre; 0-based pixels, FITS CRPIX is 1-based
```
*The real tool, not run here: it needs Astrometry.net installed and index files for the image scale. The options come from the solve-field docs and source. The astropy call is the high-level WCS API.*

> **warn:** The synthetic sky is kind to the solver. It has a perfect TAN camera with no distortion, uniformly spread stars and false detections scattered at random. That setup is exactly the verifier's background model, so the verifier's odds are honest here. Real images bring satellite trails, clusters and lens distortion, the cases that lesson 6 warned about.

> **key:** Detection, quad code, kd-tree lookup, verification and the WCS fit each take a few lines. Chained together, they solved a blind field after 24 quads and one verification. Accuracy then comes from using every matched star, not only the four in the quad.

**Quiz:** In the verification trace, detection #7 is a fake. It arrives when log10 K is 3.62. What does it do to the total?
A. Lowers it by about 0.60, to 3.02
B. Resets it to zero
C. Ends verification with a rejection
D. Nothing, because fakes are skipped

*Answer:* A. Lowers it by about 0.60, to 3.02. An unmatched star scores the distractor floor, d = 0.25, which is -0.60 in log10. The mixture model makes a stray detection mildly negative instead of fatal. That is why three fakes among the brightest stars did not stop a true match.

**Quiz:** The 60-pair center error (0.08 arcsec) is far smaller than the 9-pair one (1.08 arcsec), even though its rms residual is larger. Why?
A. The 60-pair fit used a different projection
B. Refitting always makes residuals larger and errors smaller
C. More stars spread over the whole field pin down the solution, and their residual is an honest noise estimate; 9 stars near the quad leave the far field poorly constrained
D. The 9-pair fit had wrong matches

*Answer:* C. More stars spread over the whole field pin down the solution, and their residual is an honest noise estimate; 9 stars near the quad leave the far field poorly constrained. Few points pull a fit toward their noise (small residual), and the fit extrapolates poorly away from them. Sixty stars across the frame average the noise down and fix scale and rotation far better. Their residual matches the 0.42 px that the injected noise predicts.

## Lesson 10: Lab: stress-testing the solver with noise, losses and fakes

A solver that works on one field tells you little. This lab reruns the mini solver of lesson 9 on 40 random fields per setting and changes one thing at a time. Each field points within 3.5 degrees of the cap center with a random rotation, and half of the fields are mirror images.

The baseline damage is 0.3 px of centroid noise, 20% missing stars, 10 false detections and 0.3 magnitudes of brightness error. The solver settings stay fixed: brightest 25 detections, code tolerance 0.01, verifier position error 1 px, accept at 1e9. A solve counts as correct only if the accepted quad is in fact the right four stars.

Everything below is **one run** of the script on an Apple M5 Pro (Python, 2 threads). With 40 fields, a difference of three or four fields is within chance.

**Predict:** Which hurts the solver more: centroid noise rising from 1 to 2 px, or missing stars rising from 30% to 50%?

*Answer:* In this run, noise hurts more: solved fields fall from 27 to 6 of 40, against 29 to 17 for missing stars. The steps are not comparable, so this result does not rank the two in general. The figures below show the mechanisms. Noise hits both the code lookup and verification. Missing stars make complete quads rarer among the 25 brightest detections that the toy searches.

**Animation: Fields solved (of 40) as centroid noise grows**
1. 37 of 40 up to 0.5 px; the 3 failures are fields where no complete index quad sits among the 25 brightest detections. Then 27 at 1 px, 6 at 2 px and 1 at 3 px.
2. Median error of the image center among solved fields, in arcsec: 0.08, 0.25, 0.42, 0.81, 1.73 (6 fields) and 2.92 (the single field solved at 3 px). Noise also blurs the answer, but only gradually.

Noise is so damaging for two reasons. First, the code moves by roughly the noise divided by the quad's size (lesson 4). Index quads here are at least 0.5 degrees, or 300 px. So 2 px of noise moves codes by several thousandths, close to the 0.01 tolerance. Second, the verifier expects true stars within about 1 px, so at 2 px real matches score as near misses.

If you loosen both knobs to match the noise, you win back about half of the lost fields.

**Animation: Matching the tolerances to the noise (fields solved of 40)**
1. At 2 px, widening the code tolerance r lifts 6 to 15 solved fields, and also widening the verifier's blob lifts it to 22. At 3 px: 1, 6, then 19.

A wider tolerance has a price that is invisible here and serious at scale. Lesson 5's uniform model gives $8Nt^4$ chance matches per query. For this index of 5385 codes, that is 0.0004 at t = 0.01 and 0.035 at t = 0.03. For an index of 100 million codes, it is 8 and about 650. The tool solve-field exposes the same two knobs as `--code-tolerance` (default 0.01) and `--pixel-error` (default 1).

**Animation: Missing stars: solves, work done and odds of a complete quad**
1. Fields solved of 40: 40, 37, 29, 17 and 2.
2. Median image quads tried before success, among solved fields: 24.5, 30, 40, 99 and 161.5 (only 2 fields at 70%). Solving takes longer because good quads are rarer.
3. Why: an index quad is usable only if all 4 of its stars were detected. With independent losses that is (1 - p) to the 4th: 100, 41, 24, 6.3 and 0.8%.

The toy stops after the brightest 25 detections. That is why losses are fatal once complete quads become rare. Astrometry.net instead keeps adding fainter stars (its `--depth` option sets how many field objects to look at). The paper's SDSS runs built quads from the brightest 50 stars.

**Fakes and brightness errors.** With 0, 10 and 30 false detections, the solver finds 39, 37 and 31 fields (the first gap is within chance). There are two likely reasons, not separated here. Fakes push real stars out of the brightest 25, and each fake costs 0.6 in log10 K during verification.

A 1 magnitude brightness error is worse: 22 of 40 fields, with a median of 96.5 quads tried against 30. That result is consistent with errors that scramble which stars count as the brightest. With a scrambled order, fewer image quads match index quads.

**Animation: Distractors and brightness errors (fields solved of 40)**
1. Solved fields: 39, 37, 31 and 22. The median solved field took 5.4, 7.5, 21.3 and 27.2 ms in this Python toy.

**False positives.** Across all 680 runs (17 settings on the same 40 pointings), the solver accepted 387 solutions, and none was wrong. Zero wrong in 387 correlated runs bounds the wrong-answer rate only loosely. So to probe the verifier directly, we scored 100,000 random alignments against the simulated detection lists of 200 more fields. Each random alignment had a random pointing, rotation and scale within the allowed range, with 4 random image stars as the quad. Their log10 Bayes factors:

- median -12.6
- 99th percentile -6.6
- 99.9th -4.3
- 99.99th -2.1
- maximum 0.44

Not one passed 3, and so none passed 9. That result matches the binomial argument of lesson 6: a false alignment needs several independent lucky hits.

**Animation: How far 100,000 random alignments fall short of the 1e9 bar**
1. Orders of magnitude below the acceptance bar (9 minus log10 K): 21.6, 15.6, 13.3, 11.1, and 8.6 for the single best random alignment.

**Runtime.** Solved fields took a median of 4 to 66 ms, depending on the setting, and under 35 ms in most settings. Two settings were slower: 81 and 94 ms, for the 2 fields solved at 70% missing and the 1 at 3 px. Failures cost about 0.13 to 0.2 s. That is the time to exhaust all $\binom{25}{4} = 12{,}650$ quads of the brightest 25 detections.

These are toy numbers: a small index, Python loops, synthetic images. For scale, tetra3's README reports about 10 ms per solve. Lang et al. report 57.45% of SDSS images solved within 0.1 s of CPU time and 92.2% within 1 s.

> **warn:** Zero wrong answers here mean only that the verifier works when its assumptions hold. This synthetic sky obeys those assumptions by construction: stray detections are independent and uniform. Correlated structure breaks them. Lang et al. report that the solver often matches images with linear features, such as a satellite trail, to linear flaws in the catalog. The ISS image is their example. Random testing like this cannot show that failure.

> **key:** In this run, success fell fastest with centroid noise, which hits both the code lookup and verification. Tolerances must follow the measured noise. Missing stars shrink the share of complete quads to (1 - p) to the 4th, so the search runs longer. A 1e9 bar left every random alignment at least 8 orders of magnitude short.

**Quiz:** Half of all detectable stars are missing at random. What fraction of index quads still have all four stars detected?
A. 50%
B. 25%
C. 12.5%
D. 6.25%

*Answer:* D. 6.25%. Each of the four stars survives with probability 0.5, independently, so the fraction is 0.5 to the 4th = 0.0625. That is why the run needed a median of 99 quads to solve at 50% loss, against 30 at 20%.

**Quiz:** You triple the code tolerance from 0.01 to 0.03 on an index of 100 million quads. By what factor do chance matches per query grow in the uniform model?
A. 3x
B. 9x
C. 27x
D. 81x

*Answer:* D. 81x. Chance matches scale as t to the 4th for a 4D code, and 3 to the 4th is 81. In the toy index, chance matches went from 0.0004 to 0.035 per query. At 100 million codes they go from 8 to 650, and each one needs a verification.

**Quiz:** At 2 px noise, which change recovered the most fields in this run?
A. Widening the code tolerance and the verifier's position error together
B. Widening only the code tolerance
C. Using fewer stars
D. Raising the 1e9 bar

*Answer:* A. Widening the code tolerance and the verifier's position error together. Code tolerance 0.02 lifted the count from 6 to 15 fields. Setting the verifier's blob to 2 px as well lifted it to 22. Each knob guards a different stage, and both stages see the noise.

## Sources

- [Lang, Hogg, Mierle, Blanton, Roweis 2010, Astrometry.net: Blind astrometric calibration of arbitrary astronomical images](https://arxiv.org/abs/0910.2233)
- [Wolfson and Rigoutsos 1997, Geometric Hashing: An Overview (IEEE CS&E)](https://cgvr.informatik.uni-bremen.de/teaching/mpar_literatur/Geometric%20Hashing,%20An%20Overview%20-%20Wolfson,%20Rigoutsos,%201997.pdf)
- [Lamdan and Wolfson 1988, Geometric Hashing: A General and Efficient Model-Based Recognition Scheme (ICCV)](https://mlanthology.org/iccv/1988/lamdan1988iccv-geometric)
- [Groth 1986, A pattern-matching algorithm for two-dimensional coordinate lists (AJ 91, 1244)](https://articles.adsabs.harvard.edu/pdf/1986AJ.....91.1244G)
- [Beroiz, Cabral, Sanchez 2020, Astroalign: A Python module for astronomical image registration](https://arxiv.org/abs/1909.02946)
- [Astrometry.net documentation: README (index files, solve-field options)](https://astrometry.net/doc/readme.html)
- [Astrometry.net source: quad code computation (solver/quad-utils.c)](https://github.com/dstndstn/astrometry.net/blob/main/solver/quad-utils.c)
- [Greisen and Calabretta 2002, Representations of world coordinates in FITS](https://arxiv.org/abs/astro-ph/0207407)
- [Calabretta and Greisen 2002, Representations of celestial coordinates in FITS](https://arxiv.org/abs/astro-ph/0207413)
- [Astrometry.net source: noise estimate from pixel differences (util/dsigma.inc)](https://github.com/dstndstn/astrometry.net/blob/main/util/dsigma.inc)
- [Astrometry.net source: 3x3 centroid (util/dcen3x3.c)](https://github.com/dstndstn/astrometry.net/blob/main/util/dcen3x3.c)
- [Astrometry.net source: detection defaults (include/astrometry/simplexy.h)](https://raw.githubusercontent.com/dstndstn/astrometry.net/main/include/astrometry/simplexy.h)
- [Astrometry.net source: TAN WCS fitting and moving the tangent point (util/fit-wcs.c)](https://github.com/dstndstn/astrometry.net/blob/main/util/fit-wcs.c)
- [Astrometry.net source: verification model (solver/verify.c)](https://github.com/dstndstn/astrometry.net/blob/main/solver/verify.c)
- [Astrometry.net source: solve-field options and defaults (solver/augment-xylist.c)](https://github.com/dstndstn/astrometry.net/blob/main/solver/augment-xylist.c)
- [SEP: Source Extraction and Photometry in Python (documentation and tutorial)](https://sep.readthedocs.io/)
- [SExtractor (Bertin and Arnouts), AstrOmatic software page](https://www.astromatic.net/software/sextractor/)
- [tetra3: fast lost-in-space plate solver for star trackers (ESA, GitHub README)](https://github.com/esa/tetra3)
- [tetra3 API reference (patterns, database, solve_from_centroids)](https://tetra3.readthedocs.io/en/latest/api_docs.html)
- [tetra3 source: pattern hashing and verification (tetra3/tetra3.py)](https://github.com/esa/tetra3/blob/master/tetra3/tetra3.py)
- [Shupe et al. 2005, The SIP Convention for Representing Distortion in FITS Image Headers](https://irsa.ipac.caltech.edu/data/SPITZER/docs/files/spitzer/shupeADASS.pdf)
- [Valdes, Campusano, Velasquez and Stetson 1995, FOCAS Automatic Catalog Matching Algorithms (PASP 107, 1119)](https://articles.adsabs.harvard.edu/pdf/1995PASP..107.1119V)
- [Astropy documentation: World Coordinate System (astropy.wcs)](https://docs.astropy.org/en/stable/wcs/index.html)
