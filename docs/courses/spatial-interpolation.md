# Spatial interpolation: IDW, variograms and kriging

Turn scattered sensor readings into a map: IDW, variograms, stationarity and anisotropy, ordinary, universal and regression kriging, the GP view, and spatially blocked cross-validation on 200 sensors.

Applied AI · Core · 10 lessons · about 165 minutes · https://devdump.katkode.com/courses/spatial-interpolation

Why it matters: Kriging is statistics over geographic points.

Prerequisites: [Geospatial indexing and geo filters](https://devdump.katkode.com/courses/geospatial-indexing.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Compute IDW weights and estimates for a target point and explain how the power p trades smoothness for locality
- Build an empirical semivariogram, fit a valid model and diagnose trend, anisotropy and clustered-sampling distortion
- Set up and solve the ordinary kriging system, and interpret its weights, Lagrange multiplier and kriging variance
- Extend the kriging system with a measurement-error nugget, trend basis functions or a covariate, and back-transform log kriging
- Explain why kriging is Gaussian process regression and fit its parameters by maximizing the marginal likelihood
- Compare interpolators with cross-validation and check kriging variance calibration with standardized errors
- Explain why random cross-validation overstates accuracy on clustered sensors and run spatially blocked cross-validation

## Lesson 1: Six sensors and a blank map: interpolation as weighted averaging

A city has six cheap PM2.5 sensors bolted to lamp posts. PM2.5 is fine particulate matter: airborne particles 2.5 micrometers across or smaller, small enough to reach deep into the lungs. It is measured in micrograms per cubic meter of air, written µg/m³. A dashboard wants a full map, and a resident at a location with no sensor wants to know the air quality right there. **Spatial interpolation** estimates a value at an unsampled location from values measured at scattered points.

The whole field rests on one assumption, stated by the geographer Waldo Tobler in a 1970 paper on urban growth in Detroit and now called *Tobler's first law of geography*: everything is related to everything else, but near things are more related than distant things. If readings were unrelated across space, no method could beat guessing the average.

Every method in this course is a **weighted average** of the readings:

- $\hat z(x_0) = \sum_i \lambda_i z_i$, where $x_0$ is the target location, $z_i$ is the reading at sensor $i$ and $\lambda_i$ is its weight.
- Methods differ only in how they choose the weights $\lambda_i$.

Nearest neighbor puts weight 1 on the closest sensor. Inverse distance weighting (IDW) uses distance alone. Kriging uses a fitted model of how similarity decays with distance, plus the geometry of the sensors relative to each other.

**Animation: The toy: six sensors and one target (positions approximate)**
1. Six sensors on a 9 km by 7 km map, each reading PM2.5 in µg/m³. Coordinates are in km. S3 in the south-east reads 20, much higher than the rest. The grid layout is simplified; true coordinates are under each node.
2. The target is the point (4.5, 3), where no sensor exists. Every method will estimate it as a weighted average of the six readings.
3. Edge labels show the straight-line distance from each sensor to the target in km. S5 is closest (2.06 km), then S2 (2.50 km). S6 is farthest (4.61 km).
4. Nearest neighbor: all weight on S5, so the estimate is 16. One sensor decides everything, and the estimate jumps whenever the closest sensor changes.

Nearest neighbor turns the map into a patchwork of flat tiles, one per sensor. Each tile is a **Voronoi cell**: the set of locations closer to that sensor than to any other. The map below shows this on a 1 km grid. Values are discontinuous at tile borders, which is rarely true of air, temperature or elevation.

**Animation: Nearest neighbor map on a 1 km grid (µg/m³)**
1. Rows are y from 7 (top) to 0, columns are x from 0 to 9. Each cell copies the reading of its nearest sensor, so the map is six flat tiles (Voronoi cells).
2. The S3 tile (reading 20) covers the whole south-east and then stops dead at its border with S2 and S5 tiles. A one-cell step changes the value from 16 or 11 to 20.

Two smoother geometric methods are worth knowing. SciPy's [griddata](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.griddata.html) with `method='linear'` tessellates the points into triangles and interpolates linearly inside each triangle. The triangles form a Delaunay triangulation, named after the mathematician Boris Delaunay: no sensor lies inside the circle through any triangle's three corners, which avoids long thin slivers. Our target sits inside the triangle S2, S3, S5. Linear interpolation in a triangle uses barycentric weights: each corner's weight is the area of the small triangle formed by the target and the other two corners, divided by the whole triangle's area. The whole triangle has area 8 square km and the piece opposite S5 has area 4, so S5 gets 0.5; likewise S2 gets 0.375 and S3 0.125, giving 14.63.

The method only works inside the convex hull of the points, the smallest convex polygon that contains them all (a rubber band stretched around the sensors). Outside it, griddata returns `fill_value`, which is NaN (not a number) by default.

**Natural neighbor** interpolation, developed by Robin Sibson, inserts the target into the Voronoi diagram and weights each sensor by the share of the target's new cell that was taken from that sensor's old cell. Computed numerically for our target, the weights are S5 0.46, S2 0.31, S3 0.17, S1 0.04, S4 0.02 and S6 0, giving about 14.77.

> **key:** Every interpolator here is a weighted average $\sum_i \lambda_i z_i$. The only question is how to pick the weights. Keep this frame: the rest of the course compares weight recipes on the same six sensors.

> **warn:** Interpolation is not the same as smoothing. Most of these methods are *exact*: the surface passes through every reading. That is right for precise instruments and wrong for noisy cheap sensors, where you want a method that can treat part of each reading as measurement error.

**Quiz:** A colleague says nearest neighbor is safest because it never invents values that were not measured. What is the main weakness of the resulting map?
A. It cannot be computed without a fitted variogram
B. It is discontinuous: the value jumps at Voronoi cell borders even when the true field is smooth
C. It always returns the global mean far from sensors
D. It gives every sensor the same weight

*Answer:* B. It is discontinuous: the value jumps at Voronoi cell borders even when the true field is smooth. Nearest neighbor copies the closest reading, so the map is a set of flat Voronoi tiles with steps at the borders. It needs no model, and far from sensors it still copies the nearest one rather than the mean.

## Lesson 2: Inverse distance weighting: weights from distance alone

In 1968 Donald Shepard, then an undergraduate working with the Harvard Laboratory for Computer Graphics on its SYMAP mapping program, published an interpolation function for irregularly spaced data that is now called **Shepard's method** or **inverse distance weighting (IDW)**. Each reading gets a weight that falls off as a power of its distance to the target, and the weights are normalized to sum to 1. GDAL (the Geospatial Data Abstraction Library, the open source toolkit that most mapping software uses to read and grid geographic data) has a `gdal_grid` command that implements it as *inverse distance to a power*.

$$
\hat z(x_0)=\frac{\sum_{i=1}^{n} z_i / r_i^{\,p}}{\sum_{i=1}^{n} 1 / r_i^{\,p}}, \qquad \lambda_i=\frac{r_i^{-p}}{\sum_j r_j^{-p}}
$$
*Each reading is weighted by $1/r_i^{p}$, where $r_i$ is the distance from the target to sensor $i$ and the power $p$ is a positive number; dividing by the sum of those weights makes them add up to 1. At a sensor ($r_i = 0$) the method returns its reading.*

Work it for the target at (4.5, 3) with $p = 1$. The raw weights are $1/r_i$: S1 $1/3.64 = 0.275$, S2 $0.400$, S3 $0.312$, S4 $0.256$, S5 $0.485$, S6 $0.217$, summing to $1.945$. Dividing by the sum gives the normalized weights 0.141, 0.206, 0.161, 0.132, 0.249 and 0.112. The estimate is $0.141 \times 11 + 0.206 \times 11 + 0.161 \times 20 + 0.132 \times 9 + 0.249 \times 16 + 0.112 \times 11 = 13.43$.

With $p = 2$ the raw weights are $1/r_i^2$ and sum to $0.681$. Normalized: 0.111, 0.235, 0.143, 0.096, 0.346, 0.069. The estimate rises to 13.82 because S5 (reading 16) now holds 35% of the weight instead of 25%.

**Animation: IDW weights at the target as the power p grows**
1. p = 1: weights fall off slowly with distance. Even S6, the farthest sensor, keeps 11%. Estimate 13.43.
2. p = 2 (the default power in gdal_grid): the closest sensors S5 and S2 now hold 58% of the weight together. Estimate 13.82.
3. p = 8: S5 holds 79% of the weight. Estimate 15.16. The surface starts to look like the nearest neighbor tiles.
4. p = 20: S5 holds 98% and the estimate is 15.90, almost the nearest neighbor answer of 16. As p grows, IDW turns into nearest neighbor.

**Animation: How fast an IDW weight decays with distance**
1. Raw weight against distance for p = 1 and p = 2. The dots are our six sensors at their p = 2 raw weights. Only ratios matter, because the weights get normalized.
2. Drag p. At p = 4 the weight at 2.06 km (S5) is almost 6 times the weight at 3.2 km (S3); at p = 1 it is about 1.6 times. The power sets how local the average is.

Two properties follow straight from the formula. First, all weights are positive and sum to 1. A weighted average like that is called a *convex combination*, and it always lies between the smallest and largest value it averages, so an IDW estimate stays within the readings: it can never predict a peak higher than any sensor saw. Second, for $p > 1$ the surface flattens out around every sensor, which creates the circular **bull's-eye** pattern typical of IDW maps.

A third is less obvious. In 2D, a thin ring at distance $r$ and width $dr$ has area $2\pi r\,dr$, so with evenly spread sensors the number at distance about $r$ grows like $r$, and the total weight of far sensors behaves like $\int r \cdot r^{-p}\,dr = \int r^{1-p}\,dr$. Out to a radius $R$ that integral grows like $R^{2-p}$ for $p < 2$ and like $\ln R$ for $p = 2$, so for $p \le 2$ it grows without bound as the area grows, and with many distant points the far field dominates. This is one reason implementations restrict IDW to a search radius or a maximum number of neighbors, like GDAL's search ellipse.

> **warn:** IDW ignores how sensors sit relative to each other. S1 and S2 are only 2.24 km apart and both read 11, so they carry nearly the same information. IDW still counts both at full weight. If ten sensors sat in one parking lot, IDW would let that lot outvote everything else. Kriging, later in the course, fixes this.

**Predict:** Without computing: if you set p very close to 0, what does the IDW estimate at the target approach?

*Answer:* Every weight $r_i^{-p}$ approaches 1, so all six sensors get weight $1/6$ and the estimate approaches the plain mean of the readings, $(11+11+20+9+16+11)/6 = 13.0$. So the power slides IDW between the global mean ($p \to 0$) and nearest neighbor ($p \to \infty$).

**Quiz:** A monitoring network has a pollution source, and the true peak lies between sensors, higher than any sensor reading. Which statement about IDW is correct?
A. IDW with p = 2 will overshoot and predict a peak above all readings
B. IDW will predict the peak exactly if p is tuned by cross-validation
C. IDW always predicts the global mean between sensors
D. IDW cannot predict any value above the maximum reading, because its weights are positive and sum to 1

*Answer:* D. IDW cannot predict any value above the maximum reading, because its weights are positive and sum to 1. An IDW estimate is a convex combination of the readings, so it lies between the minimum and maximum reading. No choice of p lets it exceed the highest sensor.

**Quiz:** You switch an IDW map from p = 1 to p = 6. What happens to the map?
A. It approaches nearest neighbor: flat patches around each sensor with sharper transitions between them
B. It becomes smoother everywhere
C. It starts extrapolating trends beyond the readings
D. Nothing, because weights are normalized

*Answer:* A. It approaches nearest neighbor: flat patches around each sensor with sharper transitions between them. A large power makes the nearest sensor dominate, so the map looks like Voronoi tiles with steeper transitions. Normalization keeps weights summing to 1, but it does not undo the change in their ratios.

## Lesson 3: The semivariogram: measuring how similarity decays with distance

IDW picks a power by habit. Kriging instead *measures* how similarity decays with distance in your data. The tool is the **semivariogram**, written $\gamma(h)$: for two locations a distance $h$ apart, half the expected squared difference of their values. Its value at one distance is called the *semivariance*; the "semi" is that factor of one half, which later makes $\gamma$ line up exactly with the variance. Small $\gamma(h)$ means points at that distance tend to read alike; large means they differ.

$$
\hat\gamma(h)=\frac{1}{2\lvert N(h)\rvert}\sum_{(i,j)\in N(h)}\left(z_i-z_j\right)^2
$$
*Matheron's estimator, named after Georges Matheron, founder of geostatistics, and the default in the Python library scikit-gstat. Pairs are grouped by distance into bins called lags; $N(h)$ is the set of pairs in the bin around $h$. It averages half the squared difference over those pairs.*

Six sensors give $6 \times 5 / 2 = 15$ pairs. For each pair compute the distance and the semivariance $\frac{1}{2}(z_i - z_j)^2$. For example S2 (11) and S3 (20) are 4.00 km apart, so their semivariance is $\frac{1}{2} \times 9^2 = 40.5$. Then group pairs into distance bins (lags) and average within each bin. Here the bins are 0 to 3.5, 3.5 to 5, 5 to 6.5 and 6.5 to 8.5 km, each including its lower edge (so S1S5 at exactly 5.00 km goes in the third bin), chosen so every bin has at least 3 pairs.

**Animation: All 15 sensor pairs, sorted by distance**
1. Each column is one pair of sensors: its distance and half its squared difference. Single pairs are noisy: S1S2 (2.24 km) has 0, while S4S5 (3.16 km) has 24.5.
2. Bin 1 (under 3.5 km, 3 pairs) and bin 2 (3.5 to 5 km, 4 pairs). Bin averages: (0 + 24.5 + 12.5) / 3 = 12.33 and (40.5 + 2 + 12.5 + 8) / 4 = 15.75.
3. Bin 3 (5 to 6.5 km, 5 pairs) averages 19.5 and bin 4 (6.5 to 8.5 km, 3 pairs) averages 20.17. Semivariance rises with distance, then levels off.
4. The largest values all involve S3 (reading 20): S3S4 60.5, S2S3, S3S6 and S1S3 40.5 each. One unusual sensor shapes the whole empirical variogram when there are only 15 pairs.

The binned values are the **empirical variogram**. To use it for kriging we fit a smooth **variogram model** from a family known to be valid (one that always yields a non-negative variance for any weighted combination of points; the paragraph after the spherical model shows what goes wrong otherwise). Three parameters describe the common bounded models:

- **Nugget** $c_0$: the jump at distance near zero, from measurement error or variation at scales shorter than the closest pair. The name comes from gold mining, where one nugget can make two samples taken side by side differ wildly.
- **Sill** $c_0 + c$: the plateau, the variance between points that are effectively unrelated. $c$ is the *partial sill*.
- **Range** $a$: the distance where the plateau is reached. Beyond it, readings are uncorrelated.

$$
\gamma(h)=\begin{cases} c_0 + c\left(\dfrac{3h}{2a}-\dfrac{h^3}{2a^3}\right) & 0 < h \le a\\ c_0 + c & h > a\end{cases}
$$
*The spherical model in PyKrige's notation ($p$ = partial sill $c$, $r$ = range $a$, $n$ = nugget $c_0$). Up to the range it rises as $1.5\,h/a - 0.5\,(h/a)^3$, which equals 1 at $h = a$, so it reaches the sill exactly at the range and stays there.*

Where does that cubic come from? Take two balls of diameter $a$ whose centers are $h$ apart. The share of one ball's volume that the other does *not* cover is exactly $1.5\,h/a - 0.5\,(h/a)^3$, and it reaches 1 when $h = a$ and the balls stop overlapping. That is the origin of the name *spherical*, and the geometry guarantees the model is valid.

Why insist on a model family? Kriging error is a weighted combination of readings whose weights sum to 0: the estimate's weights $\lambda_i$ minus 1 on the true value at the target. For any such weights $w_i$ with $\sum_i w_i = 0$, the variance of $\sum_i w_i Z(s_i)$ works out to $-\sum_i\sum_j w_i w_j \gamma_{ij}$. A function that keeps this non-negative for every set of points and every such weights is called **conditionally negative definite**, and a function is a valid semivariogram exactly when it has this property (the Variogram reference below, citing Cressie's *Statistics for Spatial Data*).

A curve drawn by hand through the bins is never checked for this. One quick consequence: put three points in a line, spaced $h$ apart, with weights 1, -2, 1. The variance is $8\gamma(h) - 2\gamma(2h)$, so a valid variogram can never more than quadruple when the distance doubles.

**Predict:** A colleague draws the variogram by hand: no pair is closer than 2.24 km, so they keep it nearly flat at first (0.5 at 2 km), then join the four bins with straight lines. Two sensors 2.8 km apart, target midway, each gets weight 0.5. Guess the sign of its error variance at the midpoint.

*Answer:* Treat the target as a third point with weight -1, so the error weights 0.5, 0.5 and -1 sum to 0 and the formula above applies: the variance is $2\gamma(1.4) - 0.5\,\gamma(2.8)$. The hand curve gives $\gamma(1.4) = 0.35$ and $\gamma(2.8) = 11.58$, so it is $0.70 - 5.79 = -5.09$: a **negative variance**, which is impossible. The curve more than quadruples between 1.4 and 2.8 km, which the 1, -2, 1 test rules out. The fitted spherical model gives $\gamma(1.4) = 6.09$, $\gamma(2.8) = 11.68$ and $12.19 - 5.84 = 6.35$. Lesson 5 names this quantity the kriging variance.

**Animation: Fitting a spherical model to the four bins**
1. A poor first guess: range 3 km, sill 15. The curve plateaus too early and too low; bins 3 and 4 sit well above it.
2. Weighted least squares (each bin weighted by its pair count, nugget fixed at 0) gives partial sill 20.3 and range 6.9 km. Model values at the bins: 11.88, 16.43, 19.06, 20.30.
3. Letting the nugget float gives nugget 0.68, partial sill 19.68, range 7.0 km: nearly the same curve. With 15 pairs, the data cannot tell these apart.
4. An exponential model with the same numbers rises faster at short lags and only approaches the sill. PyKrige writes it as $c\,(1 - e^{-3h/a}) + c_0$, so at $h = a$ it reaches $1 - e^{-3}$, about 95%, of the sill: a practical range.

Library defaults differ, so read them. The Python library PyKrige's `OrdinaryKriging` defaults to a *linear* variogram model with `nlags=6` and fits parameters automatically if you do not pass them. scikit-gstat's `Variogram` defaults to the Matheron estimator, a spherical model, `n_lags=10` evenly spaced bins and a least squares fit with SciPy's trust region reflective algorithm (`fit_method='trf'`). Both support spherical, exponential and Gaussian models among others.

> **warn:** An empirical variogram from a handful of points is very noisy, and the fitted range and nugget can swing a lot with the bin edges or the fitting weights. Look at the plot, try a second binning and treat the parameters as uncertain, not as measured truths.

> **key:** The variogram turns Tobler's law into numbers: how much readings disagree, on average, as a function of distance. Its nugget, sill and range are what kriging uses to decide weights.

**Quiz:** Your fitted variogram has a large nugget, almost equal to the sill. What does this say about your sensors?
A. Readings are strongly correlated at all distances, so interpolation will be very accurate
B. The range must be zero, so kriging cannot be run
C. Even very close sensors disagree about as much as distant ones, so spatial interpolation adds little over the mean
D. Close sensors always agree exactly

*Answer:* C. Even very close sensors disagree about as much as distant ones, so spatial interpolation adds little over the mean. The nugget is the semivariance as distance approaches zero. If it is almost the sill, nearby pairs differ about as much as unrelated pairs: the measurable spatial structure is weak (or dominated by measurement error), and kriging estimates approach the mean.

**Quiz:** Why fit a model like the spherical one instead of plugging the four empirical bin values directly into kriging?
A. The empirical values are in the wrong units
B. Kriging needs semivariance at arbitrary distances, and the model must be a valid one so that every predicted variance is non-negative
C. Spherical models always fit better than the empirical values
D. Fitting removes the need to choose a nugget

*Answer:* B. Kriging needs semivariance at arbitrary distances, and the model must be a valid one so that every predicted variance is non-negative. Kriging asks for $\gamma$ at every sensor-to-sensor and sensor-to-target distance, not just the bin centers, and arbitrary numbers can produce negative variances. Valid model families avoid that.

## Lesson 4: Stationarity, trend and anisotropy: reading a variogram before kriging

Every variogram so far pooled pairs from all over the map: S1S2 in the south-west and S5S6 in the north-east went into the same distance bins. That only makes sense if the field behaves the same way everywhere. You have one map, a single *realization* of the field, so the only way to estimate how values vary with distance is to assume that the rule is the same in every place and average over pairs. Geostatistics names that assumption **stationarity**, and it comes in two strengths.

$$
\text{intrinsic:}\quad E[Z(x+h)-Z(x)]=0,\qquad \tfrac12\,\mathrm{Var}[Z(x+h)-Z(x)]=\gamma(h)\\[4pt]\text{second order:}\quad E[Z(x)]=m,\qquad \mathrm{Cov}[Z(x),Z(x+h)]=C(h)
$$
*Intrinsic stationarity (a weaker form of second-order stationarity, per scikit-gstat) asks only that differences have zero mean and a variance that depends on the separation $h$ alone. Second-order stationarity also requires a finite variance $C(0)$, and then $\gamma(h) = C(0) - C(h)$.*

Second-order stationarity implies intrinsic, but not the other way round. A linear variogram, which PyKrige uses by default, keeps rising and has no sill, so it has no finite $C(0)$: it is intrinsic only. Ordinary kriging in the next lesson needs only the intrinsic version. Its derivation works with differences between locations, and the unknown mean cancels out of them. The Gaussian process view in lesson 6 needs a covariance, so it uses second order.

Two violations come up on almost every real field. A **trend** (drift) is a mean that changes across the map. **Anisotropy** is similarity that decays at different rates in different directions. Both show up in the variogram before you krige anything.

**Trend.** A synthetic field: 150 sensors scattered over a 10 by 10 km square, where PM2.5 rises by 1.2 µg/m³ per km toward a highway on the east side, plus a random field with a spherical variogram (sill 4, range 3 km). With a trend of slope $b$ along $x$, the difference between two points includes $b$ times their $x$ separation. Half its square, averaged over directions, adds about $b^2h^2/4$ to the variogram, because the squared cosine averages to one half. So the empirical variogram keeps climbing like $h^2$ and never reaches a sill.

**Animation: A trend hides the sill: raw versus detrended variogram**
1. Empirical variogram of the raw readings (each bin holds 305 to 1,510 pairs). It climbs from 1.3 to 38.8 with no plateau, so a sill and range read off this plot would be meaningless.
2. The trend's share alone, $b^2h^2/4$ with $b = 1.2$: 0.17 at the first bin and 32.0 at the last. It accounts for most of the raw curve at long lags.
3. Variogram of the residuals after fitting a plane by least squares. It rises to about 2.7 by 2.5 km and then levels off: a sill appears once the trend is gone.

The fitted plane is $9.03 + 1.18x - 0.12y$, close to the generating slope of 1.2 per km along $x$ and none along $y$. A spherical fit to the residual bins gives nugget 0.17, partial sill 2.28 (a sill of 2.45) and range 2.35 km. That sill is below the generating sill of 4, and the range below 3 km, but it matches this draw: the random part of this particular 10 km square has variance 2.43. Kriging the residuals and adding the plane back is regression kriging. Putting the plane inside the kriging system is universal kriging. Lesson 7 works both.

> **warn:** A variogram that climbs without a plateau, roughly like $h^2$, usually signals a trend, not a very long range. Fitting a bounded model to it gives a huge sill and range that describe the trend, not the spatial correlation. Remove or model the trend first.

**Anisotropy.** Air pollution in a valley spreads along the valley more easily than across it. A **directional variogram** keeps only the pairs whose separation vector points within an angular tolerance of a chosen direction. In the R package gstat, `variogram(..., alpha = c(0, 45, 90, 135))` gives four panels, each pair goes to its nearest direction (so the 0 panel, North, holds pairs from -22.5 to 22.5 degrees), and 90 is East. GSTools' `vario_estimate` takes a `direction`, an `angles_tol` and a `bandwidth`.

If the sill is the same in every direction and only the range changes, the anisotropy is called *geometric*. The fix is to rotate the axes to the long direction and stretch the short axis by the ratio of the ranges. Then one isotropic model fits.

The code below draws such a field. It builds the covariance matrix $C$ of all points and multiplies its Cholesky factor, the lower-triangular $L$ with $LL^\top = C$, by independent standard normals, which gives values whose covariance is exactly $C$.

```
import numpy as np
from scipy.optimize import curve_fit
def sph(h, c, a):
    r = np.minimum(h / a, 1.0); return c * (1.5 * r - 0.5 * r**3)
rng = np.random.default_rng(4)
P = rng.uniform(0, 20, (400, 2))                    # km; valley runs along x
S = np.diag([1.0, 8 / 3])                           # stretch y by 8/3
Q = P @ S
h = np.sqrt(((Q[:, None] - Q[None]) ** 2).sum(-1))
L = np.linalg.cholesky(4 - sph(h, 4, 8.0) + 1e-8 * np.eye(400))
z = np.einsum("ij,j->i", L, rng.standard_normal(400))  # range 8 along x, 3 across
def directional(P, z, angle, tol=22.5, edges=np.arange(0, 12.01, 1.0)):
    i, j = np.triu_indices(len(z), 1); d = P[j] - P[i]
    ang = np.degrees(np.arctan2(d[:, 1], d[:, 0])) % 180
    off = np.minimum(abs(ang - angle), 180 - abs(ang - angle))
    h = np.hypot(d[:, 0], d[:, 1]); sv = 0.5 * (z[i] - z[j]) ** 2
    rows = [(h[m].mean(), sv[m].mean(), m.sum()) for lo, hi in zip(edges, edges[1:])
            if (m := (off <= tol) & (h >= lo) & (h < hi)).any()]
    return np.array(rows)
for n in (400, 40):
    for angle in (0, 90):
        ev = directional(P[:n], z[:n], angle)
        (c, a), _ = curve_fit(sph, ev[:, 0], ev[:, 1], p0=[4, 5],
                              sigma=1 / np.sqrt(ev[:, 2]), bounds=(1e-3, 50))
        print(n, "points, direction", angle, "pairs per bin", ev[:3, 2].astype(int),
              "fitted sill", round(c, 2), "range", round(a, 2))
```
*Range 8 km along x and 3 km across (y stretched by 8/3), sampled at 400, then the first 40 points. Angles run from the x axis, not from North as in gstat. Output: 400 points, 0 deg range 5.15 (sill 2.95), 90 deg range 2.61 (sill 3.09); 40 points, 0 deg range 3.9, 90 deg range 4.47.*

With 400 points the two directions separate clearly: range 5.15 km along the valley and 2.61 across, a ratio of 2.0. The generating values were 8 and 3 (ratio 2.67); one draw on a square only 2.5 ranges wide comes out shorter and lower (fitted sills near 3 instead of 4). With 40 points the first bins hold 1 to 9 pairs, and the fit says 3.9 along versus 4.47 across, so the anisotropy has vanished and even reversed. Directional variograms divide your pairs among the directions. For the same reason the gstat tutorial plots its variogram maps with `threshold = 5`, hiding cells built from fewer than 5 pairs.

The gstat Meuse tutorial (155 soil samples) shows how this is done in practice: its log(zinc) model sets the largest range at 45 degrees and an anisotropy ratio of 0.4, both estimated by eye from directional panels, and it notes that gstat does not fit anisotropy parameters automatically.

**Predict:** A target sits in the valley. Sensor A is 3 km away along the valley, sensor B 2.5 km away across it, and two more are farther off. An isotropic model gives B, the closer one, more weight. What happens when you switch to the anisotropic model (range 8 km along, 3 km across)?

*Answer:* They flip. (The weights come from ordinary kriging, which the next lesson derives: it solves for weights using the variogram.) Stretching the cross-valley axis by 8/3 makes B effectively 6.7 km away while A stays at 3 km. Ordinary kriging weights go from A 0.24, B 0.38 (isotropic, range 8 km) to A 0.55, B 0.09. IDW with $p = 2$ gives A 0.27 and B 0.39, because it only sees straight-line distance.

**Animation: Kriging weights at one target: isotropic versus anisotropic**
1. IDW with p = 2 ranks the sensors by straight-line distance only. B, the closest, gets 0.39.
2. Ordinary kriging with an isotropic spherical model (sill 4, range 8 km): weights 0.24, 0.38, 0.15, 0.23. B still leads.
3. Same model in rescaled coordinates (y stretched by 8/3): A, along the valley, now takes 0.55 and B only 0.09. Sensor C, mostly along the valley axis, rises to 0.28.

> **key:** Before kriging, read the variogram for its assumptions: a plateau (no trend), the same range in every direction (no anisotropy) and enough pairs per bin to trust either. Trends are modeled or removed, and geometric anisotropy is handled by rotating and rescaling coordinates.

**Quiz:** Your empirical variogram rises steadily from 1 to 40 over 10 km and shows no sign of leveling off, while the readings clearly increase toward one edge of the map. What is the best next step?
A. Fit a spherical model with a range of about 30 km so it covers the curve
B. Switch to IDW, because a variogram without a sill cannot be used
C. Fit and remove the trend (for example a plane in x and y), then look at the variogram of the residuals
D. Use a smaller lag width so the bins catch the sill

*Answer:* C. Fit and remove the trend (for example a plane in x and y), then look at the variogram of the residuals. A variogram growing roughly like $h^2$ is the signature of a trend. Its long-lag values measure the trend, not spatial correlation. Model the trend (regression, universal kriging) and fit the variogram to the residuals, which here levels off near 2.5. Smaller bins only add noise.

**Quiz:** Directional variograms from 40 sensors suggest the range along a river is shorter than across it, the opposite of what the hydrology suggests. Which explanation should you check first?
A. Too few pairs per directional bin: with 40 points the short-lag bins hold only a handful of pairs, so directional ranges are unreliable
B. The river causes negative correlation along its course
C. The variogram must be fitted with a Gaussian model to show anisotropy
D. Anisotropy only appears in the nugget, not in the range

*Answer:* A. Too few pairs per directional bin: with 40 points the short-lag bins hold only a handful of pairs, so directional ranges are unreliable. Splitting pairs by direction shrinks every bin. In the code above, 40 points left 1 to 9 pairs in the first bins and the fitted ranges came out reversed (3.9 along, 4.47 across), while 400 points recovered the true direction. Check pair counts before trusting a directional fit.

## Lesson 5: Ordinary kriging: solving for the best weights

**Ordinary kriging** (OK) asks: of all weighted averages $\hat z(x_0) = \sum_i \lambda_i z_i$, which one has the smallest expected squared error, under the variogram model? It assumes the field has a constant but *unknown* mean in the neighborhood. Requiring the weights to sum to 1 makes the estimate unbiased whatever that mean is. The Python library GSTools describes this exactly: with the unbiased option the weights must sum to 1, giving ordinary kriging; without it you get simple kriging, where the mean must be given.

Minimizing the error variance subject to $\sum_i \lambda_i = 1$ with a Lagrange multiplier $\mu$ (an extra unknown that enforces the constraint) gives a linear system with one row per sensor plus one constraint row. Here is where it comes from.

Write $z_0$ for the true value at the target. Because the weights sum to 1, the error, true value minus estimate, can be written as $\sum_i \lambda_i (z_0 - z_i)$: each weight times the gap between the target and sensor $i$. Every term is a difference between two locations, so the unknown mean cancels. The next step uses **intrinsic stationarity** (lesson 4): the expected squared difference between two locations depends only on their separation, so one $\gamma$ serves every pair. Square it and take the expectation. Each cross term $E[(z_0 - z_i)(z_0 - z_j)]$ equals $\gamma_{0i} + \gamma_{0j} - \gamma_{ij}$, using $ab = \frac{1}{2}(a^2 + b^2 - (a - b)^2)$ and the definition of $\gamma$ as half the expected squared difference. Summing over $i$ and $j$ gives the error variance below.

$$
\sigma^2(\boldsymbol\lambda)=2\sum_i \lambda_i\gamma_{0i}-\sum_i\sum_j \lambda_i\lambda_j\gamma_{ij}
$$
*The expected squared error of any weights that sum to 1: twice the weighted semivariance to the target, minus the weighted semivariance among the sensors themselves. Sensors close to the target lower it; redundant sensors close to each other raise it.*

To minimize it under the constraint, subtract $2\mu(\sum_i \lambda_i - 1)$ and set the derivative with respect to each $\lambda_i$ to zero. That gives $\sum_j \lambda_j \gamma_{ij} + \mu = \gamma_{0i}$ for every sensor $i$: the weighted semivariances from sensor $i$ to all sensors, plus $\mu$, must equal sensor $i$'s semivariance to the target. Those six rows plus the row $\sum_i \lambda_i = 1$ are the system below. Putting the rows back into $\sigma^2$ simplifies it to $\boldsymbol\lambda^\top \boldsymbol\gamma_0 + \mu$.

$$
\begin{bmatrix} \Gamma & \mathbf{1} \\ \mathbf{1}^\top & 0 \end{bmatrix}\begin{bmatrix} \boldsymbol\lambda \\ \mu \end{bmatrix}=\begin{bmatrix} \boldsymbol\gamma_0 \\ 1 \end{bmatrix},\qquad \sigma^2_{OK}=\boldsymbol\lambda^\top\boldsymbol\gamma_0+\mu
$$
*$\Gamma_{ij} = \gamma(\lVert s_i - s_j \rVert)$ between sensors, $(\boldsymbol\gamma_0)_i = \gamma(\lVert s_i - x_0 \rVert)$ from each sensor to the target. The kriging variance formula is the one the scikit-gstat guide uses.*

**Animation: The 7 by 7 ordinary kriging matrix (spherical, sill 20.3, range 6.9)**
1. Top-left 6 by 6 block: model semivariance between every pair of sensors. Zeros on the diagonal (no nugget). Pairs at least 6.9 km apart, like S1 and S6, get the full sill 20.3.
2. S1 and S2 are only 2.24 km apart, so $\gamma$ between them is small (9.52). The system sees that they are redundant, which IDW never does.
3. The last row and column of ones enforce $\sum \lambda_i = 1$; the extra unknown is the Lagrange multiplier $\mu$. Solving gives the weights and $\mu = -0.242$.

**Animation: Right-hand side and solution for the target (4.5, 3)**
1. $\gamma_0$: model semivariance from each sensor to the target. S5 is closest, so its value is smallest (8.83). Smaller semivariance means more similar to the target.
2. Solved ordinary kriging (OK) weights. S5 gets 0.477 and S2 0.322, more concentrated than IDW p = 2 (0.346 and 0.235). The weights sum to exactly 1.
3. Declustering: S1 is about as far from the target as S3, but sits next to S2. OK gives S1 only 0.042 (IDW p = 2 gave 0.111) because S2 already carries that information.
4. Screening: S6 lies farther out on the same side as S5, which sits between it and the target, so OK gives it a negative weight, -0.056. IDW weights can never be negative.

Plug in: $\hat z = 0.042 \times 11 + 0.322 \times 11 + 0.195 \times 20 + 0.020 \times 9 + 0.477 \times 16 - 0.056 \times 11 = 15.10$. The kriging variance is $\boldsymbol\lambda^\top \boldsymbol\gamma_0 + \mu = 10.12 - 0.24 = 9.88$, a standard deviation of 3.14 µg/m³. Under a Gaussian assumption, 95% of errors fall within 1.96 standard deviations, so $15.10 \pm 1.96 \times 3.14$ gives a rough 95% interval of 8.9 to 21.3. PyKrige's `OrdinaryKriging` with the same spherical parameters returns 15.0986 and 9.8754 at this point, matching the numpy solve.

Compare: nearest neighbor 16, IDW 13.43 ($p = 1$) and 13.82 ($p = 2$), linear triangulation 14.63, natural neighbor about 14.77, ordinary kriging 15.10.

```
import numpy as np
P = np.array([[1,2],[3,1],[7,1],[2,6],[5,5],[8,6]], float)
z = np.array([11, 11, 20, 9, 16, 11], float)
x0 = np.array([4.5, 3.0])

def sph(h, c0=0.0, c=20.3, a=6.9):
    r = np.minimum(h / a, 1.0)
    return np.where(h > 0, c0 + c * (1.5 * r - 0.5 * r**3), 0.0)

n = len(z)
A = np.ones((n + 1, n + 1)); A[n, n] = 0.0
A[:n, :n] = sph(np.linalg.norm(P[:, None] - P[None], axis=2))
g0 = sph(np.linalg.norm(P - x0, axis=1))
sol = np.linalg.solve(A, np.r_[g0, 1.0])
lam, mu = sol[:n], sol[n]
print(lam.round(3), lam @ z, lam @ g0 + mu)  # weights, 15.10, 9.88
```
*Ordinary kriging for one target in a dozen lines of numpy.*

**Animation: Kriging variance map (µg/m³ squared)**
1. Kriging variance on the 1 km grid. It is exactly 0 at the six sensor cells, because ordinary kriging without a nugget is an exact interpolator.
2. Variance is largest at the map corners, far from every sensor: 15.8 at (0, 7) and 15.9 at (9, 0). There the estimate is little better than the mean, and the map says so.

**Predict:** Suppose every sensor reading doubled but the locations and the variogram model stayed the same. What happens to the kriging variance map?

*Answer:* Nothing. The kriging weights and variance depend only on the variogram model and the geometry of sensors and target; the readings $z_i$ never enter $\Gamma$ or $\boldsymbol\gamma_0$. The readings affect the variance only indirectly, through the variogram you fit from them. So kriging variance tells you where your *network* is thin, not where the field is hard to predict.

> **key:** Kriging weights come from solving a linear system, not from a fixed formula. That lets them account for redundancy between sensors (declustering) and for sensors hidden behind others (screening), and it yields an error variance for every estimate.

> **warn:** Negative weights mean an ordinary kriging estimate can fall outside the range of the readings. That can be right for a smooth field with a peak between sensors, but for quantities that must stay positive (rainfall, concentrations) check for negative predictions.

**Quiz:** The ordinary kriging system has an extra row of ones and an extra unknown $\mu$. What would go wrong if you dropped them and just solved $\Gamma \boldsymbol\lambda = \boldsymbol\gamma_0$?
A. The weights would no longer be forced to sum to 1, so the estimate would be biased whenever the unknown mean is not zero
B. Nothing; the row only speeds up the solve
C. The estimate would ignore the nearest sensor
D. The matrix would become 8 by 8

*Answer:* A. The weights would no longer be forced to sum to 1, so the estimate would be biased whenever the unknown mean is not zero. The constraint row enforces $\sum_i \lambda_i = 1$, which makes the estimate unbiased for any constant mean. Without it the weights can sum to anything, and the estimate is pulled toward or away from zero.

**Quiz:** Two sensors sit 10 m apart and read 30 and 31. A third sensor equally far from the target, in another direction, reads 12. Compared with IDW, how will ordinary kriging weight them (assume a range of several km)?
A. Exactly like IDW, because the distances to the target are equal
B. It gives the pair all the weight because they agree with each other
C. It gives every sensor weight 1/3 regardless of position
D. It gives the close pair less weight each, treating them almost like one sensor, and the lone sensor relatively more

*Answer:* D. It gives the close pair less weight each, treating them almost like one sensor, and the lone sensor relatively more. The pair is nearly redundant: $\Gamma$ shows they are strongly correlated with each other, so kriging splits roughly one sensor's worth of weight between them. IDW only looks at distance to the target, so it counts the pair twice.

## Lesson 6: Kriging is Gaussian process regression in map coordinates

Kriging comes from mining geostatistics: Georges Matheron named the method after the South African mining engineer Danie Krige, who estimated gold grades from nearby borehole samples. Rasmussen and Williams note in *Gaussian Processes for Machine Learning* (GPML, section 2.8) that Gaussian process prediction is well known in geostatistics, where it is known as kriging. GSTools says the same in its docs: its `krige` module provides routines for Gaussian process regression, also known as kriging.

A Gaussian process (GP) models the unknown field as random values at every location, any finite set of which is jointly Gaussian with a chosen mean and covariance function (kernel). GP regression predicts by conditioning on the readings: it computes the distribution of the unknown value at the target given the values observed at the sensors.

The bridge is the covariance. Under second-order stationarity (lesson 4) the mean and variance are the same everywhere and the covariance of two points depends only on their separation $h$. Then $\gamma(h) = \frac{1}{2}E[(Z(x) - Z(x+h))^2] = \frac{1}{2}(C(0) + C(0) - 2C(h))$, so $C(h) = C(0) - \gamma(h)$, where $C(0)$ is the sill. Our spherical model gives $C(0) = 20.3$ and $C(h) = 0$ beyond 6.9 km.

$$
\bar f_* = \mathbf{k}_*^\top (K+\sigma_n^2 I)^{-1}\mathbf{y},\qquad \mathbb{V}[f_*] = k(x_*,x_*)-\mathbf{k}_*^\top (K+\sigma_n^2 I)^{-1}\mathbf{k}_*
$$
*GPML equations 2.25 and 2.26: the GP posterior mean and variance with zero prior mean. $K$ is the sensor covariance matrix, $\mathbf{k}_*$ the covariances to the target, $\sigma_n^2$ the noise variance.*

In words: the prediction is a weighted sum of the readings whose weights come from the target's covariances to the sensors multiplied by the inverse of the sensor covariance matrix with noise added, and the variance is the prior variance at the target minus the part the readings explain. Map the pieces:

- **Simple kriging** is the zero-mean GP posterior applied to $z - m$ with a *known* mean $m$. With $m$ = the sample mean 13.0 and no noise, the weights are 0.049, 0.326, 0.204, 0.029, 0.479 and -0.046. They sum to 1.042, not 1, and the estimate is 15.090 with variance 9.865.

- **Ordinary kriging** treats the mean as unknown. GPML section 2.7 adds explicit basis functions $h(x)$ (GPML's letter, not the lag distance) with a Gaussian prior on their coefficients; with $h(x) = 1$ and a vague prior, one whose variance grows without bound so it says nothing about the mean (eq. 2.42), the posterior mean and variance at our target are 15.099 and 9.875, identical to the ordinary kriging solve. The implied mean is 12.80, a generalized least squares estimate: a mean that weights the readings by the inverse of their covariance matrix, so redundant, clustered sensors count less.
- **Universal kriging** goes one step further and lets the mean be a trend, such as a plane in x and y, using more basis functions (lesson 7 solves it).
- The **nugget**, or the part of it that is measurement error, plays the role of the noise term $\sigma_n^2$ on the diagonal: it is why PyKrige's and GSTools' non-exact modes stop forcing the surface through every reading.

**Animation: One estimator, two vocabularies**
1. Geostatistics speaks in variograms, machine learning in covariance functions (kernels). For a stationary field with a sill they carry the same information.
2. Simple kriging with a known mean equals the GP posterior mean of GPML eq. 2.25 applied to the residuals from that mean.
3. Ordinary kriging equals a GP with a constant mean function under a vague prior (GPML eq. 2.42). On our toy both give 15.099 with variance 9.875.
4. A nugget is a noise term on the diagonal. With it, the posterior mean no longer passes exactly through the readings, which is what you want for noisy sensors.

What each side brings. Geostatistics brings variogram diagnostics, anisotropy (lesson 4), block kriging (estimating the average over an area instead of at a point) and decades of practice with 2D and 3D fields. The GP view brings the marginal likelihood for fitting kernel parameters: the probability of the observed readings under the kernel, averaged over every possible field, so the kernel is fitted to all readings at once without binning pairs. It also brings many kernels (the Matern family, named after Bertil Matern, with a parameter for how rough the field is; periodic kernels; sums of kernels), extra input features beyond coordinates, and scalable approximations.

The marginal likelihood deserves a formula. For a zero-mean GP with covariance matrix $K_y$ (the sensor covariances plus noise), GPML equation 5.8 gives its logarithm as three terms. The *data fit* is the only term that involves the readings. The *complexity penalty* depends only on the kernel and the sensor positions. The third term is a constant. A long range makes the model simple (small penalty) but may fit the readings badly. A short range fits anything but pays in complexity. Maximizing the sum picks a range from all readings jointly, with no lag bins.

$$
\log p(\mathbf{y}\mid X,\theta)= -\tfrac12\,\mathbf{y}^\top K_y^{-1}\mathbf{y}\;-\;\tfrac12\log\lvert K_y\rvert\;-\;\tfrac{n}{2}\log 2\pi
$$
*GPML eq. 5.8: data fit, complexity penalty, normalization constant. $\theta$ are the kernel parameters (sill, range, noise), $\lvert K_y\rvert$ is the determinant of $K_y$ and $n$ the number of readings.*

**Animation: Log marginal likelihood of the six sensors as the range changes**
1. Spherical covariance with sill 20.3, no noise, readings minus their mean 13.0. The constant term is -5.51 in every column. Longer ranges shrink the complexity penalty (from -9.03 toward -5.73).
2. But the data fit falls fast at long ranges: a 30 km range says all six sensors should read alike, and S3 (20) does not. The total drops to -22.46.
3. The maximum is near 3.4 km (-16.63), not the 6.9 km the binned fit chose. The 6.9 km column scores only 0.28 lower: six points barely constrain the range.

Which range is right? One check, which lesson 8 develops, is leave-one-out cross-validation: hide each sensor in turn, predict it from the other five and take the root mean squared error (RMSE) of the misses. Ordinary kriging with the likelihood's range of 3.41 km (sill kept at 20.3) scores 4.52 against 5.05 for the 6.9 km range, which pulls it level with the plain mean (4.54). At our target it predicts 13.56 with variance 21.06, more cautious than the 15.10 and 9.88 of lesson 5. In GP libraries this fit is the default: scikit-learn's `GaussianProcessRegressor` maximizes the log marginal likelihood, optionally from several starting points (`n_restarts_optimizer`), and a `WhiteKernel` term estimates the noise, the nugget. Lesson 9 runs it on 200 sensors.

RBF stands for radial basis function: a function that depends only on the distance from a center point. SciPy's `RBFInterpolator` is a close cousin of kriging: it places one such function at each reading and solves a linear system for their coefficients plus a low-degree polynomial, with a `smoothing` term that plays the nugget's role, but it has no probabilistic variance. In GP libraries an RBF kernel usually means the squared exponential $\exp(-r^2 / 2\ell^2)$, where $\ell$ is a length scale.

> **key:** Kriging is Gaussian process regression in 2D or 3D coordinates. Simple kriging is the zero-mean GP on residuals; ordinary kriging adds an unknown constant mean; universal kriging adds trend basis functions; the nugget acts as observation noise (it can also hold real variation at very short distances, lesson 7).

**Quiz:** Two estimates at the same point: simple kriging with an assumed mean of 13.0 gives 15.090; ordinary kriging gives 15.099. Why do they differ slightly?
A. Ordinary kriging uses a different variogram
B. Simple kriging ignores the nearest sensor
C. Simple kriging's weights need not sum to 1, so the assumed mean gets weight 1 minus their sum; ordinary kriging estimates the mean from the data instead
D. They are numerically unstable; the difference is rounding error

*Answer:* C. Simple kriging's weights need not sum to 1, so the assumed mean gets weight 1 minus their sum; ordinary kriging estimates the mean from the data instead. Simple kriging writes the estimate as $m + \sum \lambda_i (z_i - m)$, so the known mean carries the leftover weight (here $1 - 1.042$). Ordinary kriging forces the weights to sum to 1, which is equivalent to using a data-estimated mean (12.80 here).

**Quiz:** A data scientist fits a GP to sensor data with an RBF kernel plus a white noise kernel. In kriging vocabulary, the white noise variance corresponds to:
A. The range
B. The sill
C. The nugget
D. The Lagrange multiplier

*Answer:* C. The nugget. A white noise term adds variance only on the diagonal, exactly like a nugget, or the part of the nugget you treat as measurement error: semivariance jumps from 0 to the nugget as soon as two points are distinct.

## Lesson 7: Noisy sensors and covariates: nugget, universal and regression kriging

Two cheap sensors bolted to neighboring lamp posts read 14 and 17. An exact interpolator has to pass through both, so the map gets a sharp spike and dip a few meters apart, which no real air does. The disagreement is mostly **measurement error**. The nugget from lesson 3 covers two things that look the same at the shortest lags: real variation at scales shorter than your closest pair, and noise in the instrument. If you treat the nugget as noise, kriging estimates the noise-free field and stops honoring each reading exactly. GSTools does this with `exact=False`: you pass either one error variance per point (`cond_err`) or let the nugget act as a constant error everywhere.

$$
\begin{bmatrix} K + c_0 I & \mathbf{1} \\ \mathbf{1}^\top & 0 \end{bmatrix}\begin{bmatrix} \boldsymbol\lambda \\ \mu \end{bmatrix}=\begin{bmatrix} \mathbf{k} \\ 1 \end{bmatrix},\qquad \sigma^2 = c - \boldsymbol\lambda^\top\mathbf{k} - \mu
$$
*Ordinary kriging in covariance form. $K$ and $\mathbf{k}$ use the partial sill $c$ only; the nugget $c_0$ goes on the sensor-to-sensor diagonal, as $\sigma_n^2$ does in the GP formulas of lesson 6. $\sigma^2$ is the variance of the noise-free value; a new reading adds $c_0$.*

On the six sensors with lesson 3's floating-nugget fit (nugget 0.68, partial sill 19.68, range 7.0 km), the target estimate moves from 15.10 to 14.99 and its variance from 9.88 to 9.66. At sensor S3 itself the estimate is now 19.75, not the reading of 20, and the variance is 0.66 instead of 0. With a deliberately large nugget of 8 (partial sill 12.3, same total sill 20.3), the estimate at S3 drops to 17.17 with variance 5.26. The weights at the target flatten toward equal, and the estimate there drifts to 14.07, toward the mean of 13. More assumed noise means less trust in any one reading.

**Animation: Weights at the target (4.5, 3) as the nugget grows**
1. No nugget (lesson 5): S5 holds 0.477 and S6 is screened to -0.056. Estimate 15.10, variance 9.88, and the surface passes exactly through every reading.
2. Nugget 0.68 as measurement error: barely changes the weights. Estimate 14.99, variance 9.66. At S3 the map now reads 19.75, not 20.
3. Nugget 8: weights spread toward 1/6 each and S6 turns positive. Estimate 14.07, closer to the mean. At S3 the map reads 17.17, with variance 5.26.

**Universal kriging** (UK) replaces the constant unknown mean with a trend made of basis functions, here $1$, $x$ and $y$ (a plane). The system gains one row and column per basis function, and the constraint $\sum_i \lambda_i = 1$ becomes $\sum_i \lambda_i f_k(s_i) = f_k(x_0)$ for each one. The weights must reproduce the target's own coordinates, so any plane passes through the estimate without bias. GSTools' `Universal` takes `"linear"` or a list of functions for this drift. On the toy, the solved weights satisfy $\sum_i \lambda_i x_i = 4.5$ and $\sum_i \lambda_i y_i = 3.0$, exactly the target.

$$
\begin{bmatrix} K & F \\ F^\top & 0 \end{bmatrix}\begin{bmatrix} \boldsymbol\lambda \\ \boldsymbol\mu \end{bmatrix}=\begin{bmatrix} \mathbf{k} \\ \mathbf{f}_0 \end{bmatrix},\qquad F=\begin{bmatrix} 1 & x_1 & y_1\\ \vdots & \vdots & \vdots \\ 1 & x_n & y_n\end{bmatrix},\quad \mathbf{f}_0=\begin{bmatrix}1\\x_0\\y_0\end{bmatrix}
$$
*Universal kriging: ordinary kriging's column of ones becomes the matrix $F$ of basis functions at the sensors, and its right-hand 1 becomes the basis at the target. Variance: $c - \boldsymbol\lambda^\top\mathbf{k} - \boldsymbol\mu^\top\mathbf{f}_0$.*

```
import numpy as np
P = np.array([[1,2],[3,1],[7,1],[2,6],[5,5],[8,6]], float)
z = np.array([11, 11, 20, 9, 16, 11], float)
def cov(h, c, a):                      # spherical covariance, partial sill c
    r = np.minimum(h / a, 1.0)
    return c * (1 - 1.5 * r + 0.5 * r**3)
def krige(t, c0, c, a, basis=lambda p: [1.0]):
    F = np.array([basis(p) for p in P]); q = F.shape[1]
    A = np.zeros((6 + q, 6 + q))
    A[:6, :6] = cov(np.linalg.norm(P[:, None] - P[None], axis=2), c, a)
    A[:6, :6] += c0 * np.eye(6)        # nugget only on sensor-to-sensor diagonal
    A[:6, 6:] = F; A[6:, :6] = F.T
    k = cov(np.linalg.norm(P - t, axis=1), c, a)
    s = np.linalg.solve(A, np.r_[k, basis(t)])
    lam, mu = s[:6], s[6:]
    return lam @ z, c - lam @ k - mu @ np.array(basis(t))
for c0, c, a in [(0, 20.3, 6.9), (0.68, 19.68, 7.0), (8, 12.3, 6.9)]:
    print("nugget", c0, "target", np.round(krige([4.5, 3], c0, c, a), 2),
          "at S3", np.round(krige([7, 1], c0, c, a), 2))
plane = lambda p: [1.0, p[0], p[1]]    # universal kriging: mean = b0 + b1 x + b2 y
for t in ([4.5, 3], [9, 0]):
    print(t, "OK", np.round(krige(t, 0, 20.3, 6.9), 2),
          "UK", np.round(krige(t, 0, 20.3, 6.9, plane), 2))
```
*Ordinary kriging with a nugget as noise, and universal kriging with a plane. Output: nugget 0 target [15.1 9.88] at S3 [20. 0.]; nugget 0.68 [14.99 9.66], [19.75 0.66]; nugget 8 [14.07 8.1], [17.17 5.26]; (4.5, 3) OK [15.1 9.88] UK [14.97 9.93]; (9, 0) OK [16.7 15.94] UK [21.76 27.31].*

At the target UK barely differs from OK (14.97 versus 15.10). At the map corner (9, 0), outside the sensors, it is a different story: UK follows the fitted plane to 21.76, above every reading, with variance 27.31. OK there says 16.70 with variance 15.94. A trend fitted to six points is a strong claim about places you never measured, and UK extrapolates it. (For the demo both use the same variogram; properly, UK's variogram should describe the residuals from the trend, as gstat fits it.)

**Regression kriging** uses a covariate known everywhere, such as distance to a road or a river. Regress the readings on it, krige the residuals, then add the regression back. **Kriging with external drift** puts the covariate inside the system as an extra basis function (GSTools `ExtDrift`); with the same residual variogram, the two give nearly the same map. In the gstat Meuse tutorial, log(zinc) falls with the square root of distance to the river. The variogram of log(zinc) fits a spherical model with nugget 0.051, partial sill 0.591 and range 897 m. After regressing on sqrt(dist), the residuals have nugget 0.057 and an exponential partial sill of only 0.176, with range parameter 340 m. gstat writes the exponential as $1 - e^{-h/a}$, so its practical range is about $3 \times 340 = 1020$ m, not comparable with lesson 3's $1 - e^{-3h/a}$ form. The covariate explains most of the spatial structure. PyKrige's `RegressionKriging` takes a scikit-learn regressor for the first step (its example tries linear regression, a random forest and a support vector regressor).

**Animation: A covariate beats coordinates: error on a road-pollution field**
1. Synthetic field: 24 - 6 sqrt(distance to a bent road, km) plus a random field (sill 2, range 3 km) and noise of variance 0.3, sampled at 80 sensors. RMSE against the noise-free truth on a 20 by 20 grid. The mean scores 3.43.
2. Regression on sqrt(distance) alone (R squared 0.82) scores 1.34. Ordinary kriging scores 1.20 and universal kriging with a plane 1.25: a plane cannot follow a bent road.
3. Regression plus kriged residuals: 0.83, and external drift 0.83. The residual variogram (nugget 0.16, partial sill 2.22, range 2.96 km) is far smaller than the raw one (partial sill 15.2, range 6.5 km).

**Positive, skewed data.** Concentrations are positive and often roughly log-normal, with a long tail of high values. The usual move is to krige the logarithms and transform back. GSTools calls this log-normal kriging and does it with a `LogNormal` normalizer. Its docs note that the mean field it returns is the geometric mean, and the kriging variance it reports is the error variance of the log values. The catch: if the log value is Gaussian with mean $m$ and variance $v$, then $e^{m}$ is its **median**. The mean is larger by a factor of $e^{v/2}$. Simple kriging gives exactly that $m$ and $v$ (the GP posterior of lesson 6), so the conditional mean is the formula below.

$$
Z=e^{Y},\; Y\sim\mathcal N(m,v)\;\Rightarrow\; \mathrm{median}(Z)=e^{m},\qquad E[Z]=e^{\,m+v/2}
$$
*Log-normal median and mean. Back-transforming the kriged log with plain $e^{m}$ gives the median and is biased low for the mean, more so where the kriging variance $v$ is large.*

Measured on 40 synthetic log-normal fields (log mean 2.5, sill 0.8, range 3 km, 60 sensors, a 20 by 20 test grid), simple kriging on the logs, with the true variogram and known log mean (nothing fitted), back-transformed with $e^{m}$ comes out 2.97 too low on average (standard error 0.22), against a true mean of 19.3. With $e^{m+v/2}$ the bias is -0.11 (standard error 0.22), statistically zero. RMSE: 14.36 for $e^{m}$, 13.95 for $e^{m+v/2}$ and 14.53 for ordinary kriging on the raw values. Kriging in log space can never predict a negative concentration, which answers lesson 5's warning about negative weights.

> **warn:** Pick the back-transform that matches the question. $e^{m}$ is a median map: fine for a typical value, biased low for totals and averages. $e^{m+v/2}$ targets the mean, but it inherits any error in $v$: an overconfident variogram makes it too small, an exaggerated one too large.

> **key:** The kriging system is a template. A nugget on the diagonal handles noisy sensors. Extra basis columns handle trends (universal) or covariates (external drift, or regression first and then kriging the residuals). A log transform handles positive skewed data, provided the back-transform adds half the variance when you want the mean.

**Quiz:** You set a nugget of 2 and krige in measurement-error mode. A dashboard user clicks exactly on a sensor that reads 30 and sees 27.4. What happened?
A. A bug: kriging must always return the reading at a sensor
B. The nugget is treated as noise, so the map estimates the noise-free value there, pulled toward neighbors that read lower
C. The sensor was dropped from the system because its reading is an outlier
D. The variogram range is too short, so the sensor gets zero weight

*Answer:* B. The nugget is treated as noise, so the map estimates the noise-free value there, pulled toward neighbors that read lower. With the nugget on the sensor diagonal only, kriging no longer interpolates exactly: the reading is treated as truth plus noise, and the estimate blends it with the neighbors. That is the point of measurement-error kriging. Exact mode would return 30 with variance 0.

**Quiz:** Universal kriging with a linear trend gives a smooth map inside your network but predicts 38 at a far corner where no sensor is within 10 km and the highest reading is 25. What is the most likely cause?
A. A negative nugget
B. Too many sensors near the corner
C. Ordinary kriging would give the same 38
D. The fitted plane is extrapolated beyond the data, and UK follows it wherever the sensors stop constraining the estimate

*Answer:* D. The fitted plane is extrapolated beyond the data, and UK follows it wherever the sensors stop constraining the estimate. UK's weights reproduce the target's coordinates, so far from the sensors the estimate follows the fitted trend wherever it leads. On the six-sensor toy UK predicts 21.76 at a corner, above every reading, while OK returns toward the mean (16.70). Restrict UK to the area the sensors cover, or use a covariate that is physically meaningful there.

**Quiz:** You krige log(PM2.5) and back-transform with exp() to estimate the city-wide average exposure. What happens to that average?
A. It is biased low: exp() of the kriged log is a median, and the mean needs exp(m + v/2)
B. It is unbiased, because the log transform is undone exactly
C. It is biased high, because exp() amplifies large values
D. It is unbiased only if the nugget is zero

*Answer:* A. It is biased low: exp() of the kriged log is a median, and the mean needs exp(m + v/2). For a Gaussian log value with mean m and variance v, exp(m) is the median and the mean is exp(m + v/2). In the 40-field test above the plain exp() average came out 2.97 too low, while adding half the variance removed the bias.

## Lesson 8: Which map to trust: leave-one-out cross-validation

Which interpolator should the dashboard use? Do not trust the theory alone: kriging is optimal *if* its variogram model is right, which on six sensors is a big if. Measure instead with **leave-one-out cross-validation (LOO)**: hide one sensor, predict its reading from the other five, record the error, repeat for every sensor, and summarize with root mean squared error (RMSE).

**Animation: Leave-one-out over six sensors**
1. For each method, loop over the six sensors. Fold i hides sensor i and keeps the other five.
2. Fold 0: ordinary kriging predicts 10.24 at S1 from the other five; the truth is 11, so the error is -0.76.
3. Fold 2 hides S3 (reading 20). No remaining sensor is close to it or reads high, so kriging predicts 11.73, an error of -8.27. Every method misses this fold badly.
4. After six folds: OK errors -0.76, 3.13, -8.27, 5.46, -4.58, 4.80. RMSE 5.05.

**Predict:** Predict the ranking by LOO RMSE on these six sensors: global mean of the other five, nearest neighbor, IDW p = 1, IDW p = 2 and ordinary kriging.

*Answer:* Kriging does **not** win. RMSE: IDW p = 1 4.51, the plain mean 4.54, IDW p = 2 4.55, ordinary kriging 5.05 and nearest neighbor 5.83. With five points per fold, no method meaningfully beats the mean (only IDW p = 1 edges past it; the rest are worse), and the S3 fold alone is 45% to 57% of each method's squared error (40% for nearest neighbor). A variogram fitted to 15 pairs is a weak model, and LOO exposes that.

**Animation: Leave-one-out RMSE on the six sensors (µg/m³)**
1. Baseline: predict each hidden sensor with the mean of the other five. RMSE 4.54. Any useful interpolator must beat this.
2. Nearest neighbor is worst at 5.83: hiding S5 makes it copy S4 (9) for a true 16, and hiding S4 makes it copy S5.
3. IDW p = 1 scores 4.51 and p = 2 scores 4.55: no better than the mean in practice. Ordinary kriging scores 5.05.
4. Dropping the S3 fold changes the picture: RMSE over the other five folds is 3.26 for the mean, 3.35 for IDW p = 1, 3.50 for IDW p = 2, 4.11 for kriging and 4.96 for nearest neighbor. One fold dominates six-fold LOO.

Kriging also predicts its own error, so LOO can check that too. Divide each error by the kriging standard deviation for that fold. If the variances are calibrated, the mean of these squared standardized errors should be near 1. Here it is 1.32: the errors are larger than the kriging variance claims, mostly because of S3 (standardized error -1.76).

Two honest caveats. The variogram was fitted once on all six sensors, so each fold's model has seen the hidden reading; a strict LOO would refit the variogram inside every fold (lesson 10 does). And six folds give a very noisy RMSE: the ranking could flip with one more sensor.

When sensors cluster, a hidden sensor almost always has a neighbor a few hundred meters away, while most of the map does not. Random folds then test the easy case. Blocked cross-validation holds out whole regions so that test points sit as far from training data as the map's empty spaces do. Lesson 10 runs this comparison in full.

**Animation: Four maps of the same six readings (µg/m³)**
1. Nearest neighbor: flat Voronoi tiles with hard edges.
2. IDW p = 1: very smooth, pulled toward the overall mean almost everywhere, with small spikes at each sensor.
3. IDW p = 2: visible bull's-eyes around S3 (20) and S5 (16), flattening between sensors.
4. Ordinary kriging: a broad high region from S3 toward S5 and smooth decay elsewhere. It honors every reading exactly, like IDW, but its shape follows the fitted variogram.

Practical guidance that follows from all of this:

- **Start with a baseline** (mean, nearest neighbor) and cross-validate every candidate on the same folds.
- **IDW** is fast, needs no model and is a reasonable baseline; tune $p$ and the search radius by cross-validation.
- **Kriging** pays off when the variogram is well estimated, when sensors cluster, and when you need an uncertainty map. Use a nugget for noisy sensors.
- **Cost**: a global kriging or RBF solve is a dense $n \times n$ system. SciPy notes that `RBFInterpolator` memory grows quadratically and becomes impractical beyond about a thousand points without its `neighbors` option; scikit-gstat's `OrdinaryKriging` similarly takes `min_points` and `max_points` to krige from local neighborhoods, found with the k-nearest-neighbor searches of the geospatial-indexing course.

> **warn:** Kriging is the best linear unbiased predictor (linear: a weighted sum of readings; unbiased: no systematic error, which weights summing to 1 guarantee; best: smallest error variance) only under its own model. With few points, an unreliable variogram can make it worse than IDW, as in this toy. Its variance map is only as trustworthy as the variogram, so check calibration with standardized LOO errors.

> **key:** Choose interpolators by held-out error, not by reputation. Leave-one-out RMSE (or blocked cross-validation, which holds out whole regions so test points are not right next to training points) compares methods on your data, and the standardized errors tell you whether kriging's uncertainty can be trusted.

**Quiz:** Ordinary kriging's leave-one-out standardized errors have a mean square of 3.0 on a large network. What is the most likely problem?
A. The kriging variances are too small, for example because the nugget or sill is underestimated
B. The estimates are biased because the weights do not sum to 1
C. IDW would have exactly the same issue, so it does not matter
D. The kriging variances are too large, so the model is too cautious

*Answer:* A. The kriging variances are too small, for example because the nugget or sill is underestimated. Squared standardized errors averaging well above 1 mean actual errors are larger than the predicted standard deviations, so the model is overconfident. Underestimating the nugget (treating noisy readings as exact) or the sill is a common cause.

**Quiz:** You have 5,000 weather stations and need a 1 km map nightly. Global ordinary kriging is too slow. Which change keeps most of kriging's benefits?
A. Switch to nearest neighbor
B. Krige from a local neighborhood of the nearest few dozen stations per target, using a variogram fitted once on all stations
C. Drop the variogram and set all weights to 1/5000
D. Use IDW with p = 0

*Answer:* B. Krige from a local neighborhood of the nearest few dozen stations per target, using a variogram fitted once on all stations. Local neighborhoods (like scikit-gstat's max_points or RBFInterpolator's neighbors) make each solve small. Closer stations screen the distant ones (lesson 5), so distant stations get little weight anyway, and the map changes little while cost drops sharply.

## Lesson 9: Build it end to end: a 200-sensor map graded against the truth

Six sensors cannot show kriging at work: every method tied with the mean. This lab builds a map from 200 sensors and, unlike real life, can grade it against the truth everywhere. The field is synthetic: a Gaussian random field with mean 12, a spherical variogram with partial sill 9 and range 5 km, and measurement noise of variance 0.5 on every reading (so the readings have nugget 0.5 and sill 9.5, and the noise-free field's sill is 9), over a 20 by 20 km square. Sampling is uneven on purpose, as real networks are: 140 sensors in four tight clusters (standard deviation 1.2 km, like four neighborhoods with community sensors) and 60 spread at random. The truth is kept on a 40 by 40 grid of 0.5 km cells.

Coordinates here are km on a flat plane. Real latitude and longitude must be projected first; the geospatial-indexing course covers projections.

```
import numpy as np
from scipy.optimize import curve_fit
dist = lambda A, B: np.sqrt(((A[:, None] - B[None]) ** 2).sum(-1))
def sph(h, c0, c, a):                       # spherical variogram
    r = np.minimum(h / a, 1.0)
    return np.where(h > 0, c0 + c * (1.5 * r - 0.5 * r**3), 0.0)
rng = np.random.default_rng(2026)
centres = np.array([[5, 5], [14, 6], [6, 15], [15, 15]], float)
P = np.vstack([c + rng.normal(0, 1.2, (35, 2)) for c in centres]
              + [rng.uniform(0, 20, (60, 2))]).clip(0.05, 19.95)
g = np.arange(0.25, 20, 0.5)
G = np.array([[x, y] for y in g for x in g])   # 40 x 40 truth grid
X = np.vstack([P, G])
C = 9 - sph(dist(X, X), 0, 9, 5.0) + 1e-8 * np.eye(len(X))
lat = 12 + np.einsum("ij,j->i", np.linalg.cholesky(C),
                     np.random.default_rng(99).standard_normal(len(X)))
noise = np.random.default_rng(7).normal(0, 0.5**0.5, len(X))
z, truth = lat[:200] + noise[:200], lat[200:]    # 200 noisy readings
```
*The generator: one Cholesky factor of the joint covariance of the 200 sensors and the 1,600 grid cells draws a field whose model variogram is exactly the stated one (any single draw scatters around it, as step 1 shows). Every later block reuses P, z, G and truth.*

Some geometry first. The median distance from a sensor to its nearest other sensor is 0.40 km, but the median distance from a grid cell to its nearest sensor is 0.89 km (90th percentile 1.95 km). The map asks for predictions much farther from data than the sensors are from each other. That gap matters again in lesson 10.

**Step 1, the variogram.** Bins 0.75 km wide out to 10 km hold 267 to 1,402 pairs each. The empirical variogram climbs to 15.6 at 8.6 km, far above the noise-free field's sill of 9 (9.5 for the readings). The dense truth grid's own variogram levels off near 7.3 (this draw's variance is 6.71).

**Animation: Clustered sensors distort the empirical variogram**
1. Variogram of the truth grid itself (1,600 cells): it rises to about 7.3 by 5 km and then holds between 6.4 and 7.5, as a spherical field with range 5 km should.
2. All 200 sensors: close agreement at short lags, then 13 to 15 beyond 6 km. Pairs that far apart are mostly between clusters, and the four cluster means (12.6, 14.0, 16.6, 9.4) differ a lot.
3. Only the 60 randomly placed sensors (9 to 98 pairs per bin): noisy, but centred near the true plateau. The thousands of between-cluster pairs carried only a handful of independent comparisons.

```
def empirical(P, z, edges):
    i, j = np.triu_indices(len(z), 1)
    h = np.hypot(*(P[i] - P[j]).T); sv = 0.5 * (z[i] - z[j]) ** 2
    b = np.digitize(h, edges) - 1; ok = b < len(edges) - 1
    return np.array([(h[ok][b[ok] == k].mean(), sv[ok][b[ok] == k].mean(),
                      (b[ok] == k).sum()) for k in range(len(edges) - 1)])
def fit(ev):                                  # weighted least squares
    p, _ = curve_fit(sph, ev[:, 0], ev[:, 1], p0=[0.5, 8, 5],
                     sigma=1 / np.sqrt(ev[:, 2]), bounds=(1e-6, np.inf))
    return p
def krige(P, z, T, c0, c, a):                 # ordinary kriging, nugget = noise
    n = len(z); A = np.zeros((n + 1, n + 1))
    A[:n, :n] = c - sph(dist(P, P), 0, c, a) + c0 * np.eye(n)
    A[:n, n] = A[n, :n] = 1
    k = c - sph(dist(P, T), 0, c, a)
    s = np.linalg.solve(A, np.vstack([k, np.ones((1, len(T)))]))
    return z @ s[:n], c - (s[:n] * k).sum(0) - s[n]
edges = np.arange(0, 10.01, 0.75)
for name, idx in [("all 200", slice(None)), ("uniform 60", slice(140, None))]:
    p = fit(empirical(P[idx], z[idx], edges))
    est, var = krige(P, z, G, *p)
    zs = (est - truth) / np.sqrt(var)
    print(name, p.round(2), "RMSE", np.sqrt(np.mean((est - truth)**2)).round(3),
          "mean z^2", np.mean(zs**2).round(2), "95% cover", np.mean(abs(zs) < 1.96).round(3))
```
*Weighted least squares fit (weights by pair count) and ordinary kriging with the nugget as noise, graded against the truth grid. Output: all 200 [0. 14.54 9.21] RMSE 2.007 mean z^2 1.37 95% cover 0.908; uniform 60 [0. 8.38 3.71] RMSE 1.759 mean z^2 0.82 95% cover 0.975.*

**Step 2, fit and krige.** On all 200 sensors the spherical fit is nugget 0, partial sill 14.54, range 9.21 km: too high and too long. Kriging with it scores RMSE 2.007 against the noise-free truth. Its standardized errors (error divided by the kriging standard deviation) have mean square 1.37, and only 90.8% of cells fall inside the nominal 95% interval: overconfident. The fit from the 60 random sensors alone (partial sill 8.38, range 3.71 km) scores 1.759, with mean square 0.82 and 97.5% coverage.

The other models fit no better; both use lesson 3's practical-range form. The exponential wanted partial sill 21.7 and range 23.3 km, never leveling off within the data, yet its map scores 1.995. The Gaussian fit nugget 2.11, partial sill 12.99 and range 8.43. Its map is close (2.06), but its uncertainty is badly wrong (mean squared standardized error 6.01, 58.6% coverage), because the Gaussian model assumes a very smooth field. Re-binning at 1.5 km sent the spherical range to 17.6 km. The variogram fit was the weakest step.

**Animation: Map error against the noise-free truth on all 1,600 cells**
1. Baselines and IDW. The best power is p = 4 (2.05), with p = 2 close behind (2.07). Nearest neighbor (2.29) beats IDW p = 1 (2.34), which over-smooths toward the mean.
2. Kriging with the distorted all-pairs variogram is only a little better than IDW (2.01). With the variogram from the 60 random sensors it reaches 1.76, even below the true model's 1.82 on this one draw.
3. A GP fitted by marginal likelihood, with no bins at all, scores 1.91. Kriging's advantage over well-tuned IDW is real but modest, and it depends on the variogram.

Linear triangulation (`griddata` with `method='linear'`) leaves 346 of the 1,600 cells empty because they fall outside the convex hull of the sensors. Scored only on the cells inside the hull, it reaches 1.869, level with kriging from the all-pairs spherical fit (1.861) and IDW p = 4 (1.887), though kriging from the 60-sensor fit scores 1.638 there. A triangulation is a strong baseline where it is defined. SciPy's `RBFInterpolator` with its default thin-plate spline (the radial function $r^2 \log r$) and no smoothing passes through every noisy reading and scores 2.46 over the whole map. Setting `smoothing` (the nugget's role) to 9.7 brings it to 2.09.

```
from scipy.interpolate import griddata
from sklearn.gaussian_process import GaussianProcessRegressor
from sklearn.gaussian_process.kernels import ConstantKernel, Matern, WhiteKernel
rmse = lambda e: np.sqrt(np.mean((e - truth) ** 2)).round(3)
lin = griddata(P, z, G, method="linear")
print("linear: cells outside hull", np.isnan(lin).sum())
for p in [1, 2, 4, 8]:
    w = dist(G, P) ** -p
    print("IDW p =", p, rmse(w @ z / w.sum(1)))
kern = ConstantKernel(5.0) * Matern(length_scale=2.0, nu=0.5) + WhiteKernel(1.0)
gp = GaussianProcessRegressor(kern, n_restarts_optimizer=3, random_state=0)
gp.fit(P, z - z.mean())
print(gp.kernel_, round(gp.log_marginal_likelihood_value_, 2))
print("GP", rmse(gp.predict(G) + z.mean()))
```
*Triangulation, IDW powers and a GP whose kernel is fitted by maximizing the log marginal likelihood. Output: cells outside hull 346; IDW p = 1 2.341, 2 2.072, 4 2.05, 8 2.14; `2.8**2 * Matern(length_scale=3.27, nu=0.5) + WhiteKernel(noise_level=0.496)` -385.35; GP 1.914.*

**Step 3, the same model by likelihood.** scikit-learn's Matern kernel with $\nu = 0.5$ is the absolute exponential, $e^{-d/\ell}$, a close relative of the spherical model. Its length scale $\ell$ is a range parameter like gstat's exponential range in lesson 7, not a practical range: correlation falls to 5% only at $3\ell$. Its slope at zero distance matches a spherical range of $1.5\ell$. Maximizing the marginal likelihood picked $\ell = 3.27$ km (practical range 9.8 km; slope-matched spherical range 4.9 km, close to the true 5), a signal variance of $2.8^2 = 7.84$ (near this draw's 6.71) and a noise level of 0.496, nearly exactly the true 0.5. No binning was involved, so the cluster distortion that misled the least squares fit did not apply. Its standardized errors have mean square 1.20 and 91.9% coverage. A squared exponential (RBF) kernel reached a lower likelihood (-387.78), chose a smoother field with more noise (1.45) and, on this draw, a lower map RMSE (1.83), but its uncertainty was worse calibrated (mean square 2.40, 80.2% coverage).

**Animation: Bull's-eyes: a 6 by 6 km window around one cluster**
1. The true field (noise-free) on 0.5 km cells, x from 2 to 8 km across, y from 8 down to 2. 37 sensors lie in this window. Note the high ridge near x = 5.5 to 6 and the low corner at the bottom right.
2. IDW p = 2: isolated spikes such as 16.8 at (5.75, 7.25) sit in a flat sea of 12 to 14. Each sensor makes a small bull's-eye, and between sensors the map sinks toward the overall mean.
3. IDW p = 8: flat plateaus around each sensor (16.9 repeated across the top) with steps between them, close to nearest neighbor tiles.
4. Ordinary kriging (all-pairs spherical fit): the ridge becomes a connected band of 14 to 15 rather than separate spikes, and values drift smoothly between sensors. It still misses the low bottom-right corner, where no sensor sits.

Does the variance map mean anything? Grouping cells by distance to the nearest sensor, ordinary kriging (all-pairs spherical fit) has RMSE 1.17 within 0.5 km, 1.59 at 0.5 to 1 km, 2.39 at 1 to 2 km, 3.09 at 2 to 3 km and 3.34 beyond 3 km. Its predicted standard deviation in the same groups is 0.98, 1.48, 1.97, 2.56 and 3.05, so it follows the shape of the real error but runs 7 to 18% low in every group, the overconfidence seen in step 2. IDW p = 2 is worse near sensors (1.29 within 0.5 km) and beyond 3 km (3.86), but on this draw it beats kriging at 2 to 3 km (2.52, over 132 cells). Neither method wins everywhere.

> **key:** On real-sized data the work is in the variogram. Clustered sensors inflate long-lag semivariances, and different binnings move the fitted range a lot. A likelihood fit uses all readings without bins. Judge every candidate by error and by calibration (mean squared standardized error near 1, about 95% inside the 95% interval), not by how smooth the map looks.

> **warn:** The Gaussian variogram model (and the RBF kernel) says the field is extremely smooth. On a rougher field it produced a plausible map with badly overconfident uncertainty: only 58.6% of the truth inside a nominal 95% interval. A good-looking map can still carry a wrong uncertainty map, so check both.

**Quiz:** Your 200 sensors sit mostly in four clusters. The empirical variogram rises to 15 at 8 km, although the field's variance is about 7. Which explanation fits best?
A. The field has a nugget of 8
B. The range is longer than the map, so the sill has not been reached
C. The kriging system is singular
D. Long-lag bins are dominated by between-cluster pairs, so a few differences between cluster means drive thousands of pairs

*Answer:* D. Long-lag bins are dominated by between-cluster pairs, so a few differences between cluster means drive thousands of pairs. Pairs 7 to 10 km apart mostly join one cluster to another, and with four clusters there are only a few independent cluster-to-cluster differences behind them. The 60 randomly placed sensors, or the dense truth grid, show a plateau near the true level. A likelihood fit avoids binning altogether.

**Quiz:** Two kriging maps have almost the same RMSE (2.01 and 2.06), but the second has mean squared standardized error 6.0 and 59% coverage of its 95% intervals. What does that tell you?
A. Both maps are equally good, since their RMSE is the same
B. The second model's predicted variances are far too small, so its uncertainty map cannot be trusted even though its estimates are fine
C. The second model's estimates are biased
D. The first model must have a larger nugget

*Answer:* B. The second model's predicted variances are far too small, so its uncertainty map cannot be trusted even though its estimates are fine. Standardized errors divide each error by the predicted standard deviation. A mean square of 6 means real errors are about 2.4 times larger than claimed. In this lab that came from a Gaussian variogram model that assumes a very smooth field. RMSE grades the estimates; calibration grades the uncertainty.

## Lesson 10: Random versus spatial cross-validation on clustered sensors

In real life there is no truth grid, so the map error from lesson 9 can only be estimated by cross-validation. Cross-validation scores predictions of noisy readings, so this lesson grades the full map the same way, against a fresh noisy reading at every grid cell. For kriging with the all-pairs spherical fit that true error is 2.126, against 2.007 for the noise-free truth in lesson 9; the gap is the noise, since $\sqrt{2.007^2 + 0.5} \approx 2.13$. Cross-validation holds out sensors, predicts them and scores the misses. The question is which sensors to hold out. With clustered sensors the answer changes the result a lot.

In the lab network, leave-one-out leaves a held-out sensor's nearest remaining neighbor at a median distance of 0.40 km, and random 10-fold at 0.43 km. Grid cells, the places the map is actually used, sit a median 0.89 km from the nearest sensor. Random folds test easier predictions than the map has to make.

**Spatial blocking.** Cut the square into 16 blocks of 5 by 5 km, hold out one block at a time, train on the other 15 and predict the held-out sensors. Now the median distance from a held-out sensor to training data is 1.13 km, in the same range as the grid's 0.89. Roberts and colleagues (2017, *Ecography*) review this approach. They find that ignoring spatial structure in cross-validation leads to serious underestimation of predictive error, and they recommend block cross-validation wherever dependence structures exist. They also warn that blocking can induce extrapolation, by restricting the ranges of predictor values available for training, and so overestimate interpolation error. Here the predictors are the coordinates themselves, so a practical rule follows: size blocks to match how far the predictions actually reach.

**Animation: Sensors per 5 km block: one block is held out per fold**
1. Count of sensors in each 5 km block (rows are y, top is north). The clusters, centred near (5, 5), (14, 6), (6, 15) and (15, 15), spill across block edges, so counts run from 4 to 21.
2. Fold: hold out the block at x 5-10, y 0-5 (10 sensors). Its sensors must be predicted from sensors at least partly outside it, so nearby same-cluster neighbors are gone too.
3. Fold: hold out the crowded block at x 10-15, y 5-10 (21 sensors). Most of the cluster around (14, 6) leaves training at once, much like predicting a neighborhood with no sensors.

```
folds = {
    "leave-one-out": np.arange(200),
    "random 10-fold": np.random.default_rng(1).permutation(np.arange(200) % 10),
    "5 km blocks": (np.floor(P[:, 0] / 5) * 4 + np.floor(P[:, 1] / 5)).astype(int),
}
noisy = truth + noise[200:]          # what a new sensor anywhere would read
for name, f in folds.items():
    err = np.zeros(200)
    for k in np.unique(f):
        te = f == k                  # refit the variogram inside every fold
        p = fit(empirical(P[~te], z[~te], edges))
        err[te] = krige(P[~te], z[~te], P[te], *p)[0] - z[te]
    print(f"{name:15s} CV RMSE {np.sqrt(np.mean(err**2)):.3f}")
est, _ = krige(P, z, G, *fit(empirical(P, z, edges)))
print(f"{'whole map':15s} true RMSE {np.sqrt(np.mean((est - noisy)**2)):.3f}")
```
*Three fold schemes for ordinary kriging, with the variogram refitted inside every fold, against the true error of the full map on fresh noisy readings.*

**Predict:** Before reading the numbers: which estimate will be closest to the true map error of 2.13 for kriging: leave-one-out, random 10-fold or 5 km blocks? And will random CV be too optimistic or too pessimistic?

*Answer:* Blocks win: 2.145 against the true 2.126. Leave-one-out (1.493) and random 10-fold (1.526) are about 30% too optimistic, because a typical held-out sensor still has a neighbor a few hundred meters away (median 0.40 km). The truth here is scored on fresh noisy readings at every grid cell, so it is on the same footing as cross-validation, which also predicts noisy readings.

**Animation: Cross-validation estimates versus the true map error**
1. Ordinary kriging: random folds say 1.49 to 1.53, blocks say 2.15, and the truth is 2.13.
2. Nearest neighbor: random folds 1.77 and 1.78, blocks 2.47, truth 2.41. Random CV flatters it most, because copying the closest reading works well inside a cluster.
3. IDW p = 1: random folds 2.29, blocks 2.87, truth 2.46. Here blocking overshoots, the over-pessimism Roberts and colleagues warn about: whole held-out clusters are harder than the average grid cell.

Rankings shift too. Random CV puts nearest neighbor (1.77) far ahead of IDW p = 1 (2.29). Against fresh noisy readings over the whole map they are nearly tied (2.41 and 2.46; 2.29 and 2.34 against lesson 9's noise-free truth). For choosing the IDW power, every scheme lands near the right answer: random CV picks $p = 4$ (1.61), the true map error also prefers $p = 4$ (2.17 on noisy readings, 2.05 noise-free), and blocks cannot separate $p = 4$ from $p = 8$ (2.275 against 2.274). Picking the best of many variants on one validation split has its own optimism, the winner's curse: the winner's score is partly luck, so it overstates how the winner will do on new data.

The uncertainty check changes as well. Ordinary kriging's squared standardized errors average 1.98 under leave-one-out (85.5% inside the 95% interval), but 1.35 under blocks (90.0%). The all-data fit, like every leave-one-out refit, has nugget 0 although every reading carries noise of variance 0.5, so the model claims near-exact predictions next to a sensor, and that is exactly where leave-one-out tests it. Refitting the variogram inside each fold barely moved the error here (2.145 against 2.160 for a variogram fitted once on all data), but it is the honest procedure: the held-out sensors must not shape the model that predicts them.

> **warn:** Random or leave-one-out cross-validation on clustered sensors measures how well you predict next to another sensor, not across the map. In this lab it understated kriging's real error by 30% and made nearest neighbor look much better than it is.

> **key:** Make the validation look like the use. Hold out spatial blocks so that test points are as far from training data as your map targets, refit everything inside each fold, and report both RMSE and standardized-error calibration. Expect blocks that are too large to be pessimistic.

**Quiz:** A team validates a PM2.5 map with leave-one-out on 300 sensors, 80% of them downtown, and reports RMSE 1.2. The map is used mostly for suburbs with few sensors. What should they expect?
A. The suburban error will likely be larger than 1.2, because leave-one-out mostly tested downtown sensors with close neighbors; spatially blocked CV gives a more honest estimate
B. 1.2 is unbiased for the whole map, because leave-one-out uses every sensor
C. The suburban error will be smaller, because suburbs are less polluted
D. Leave-one-out is pessimistic, so the real error is below 1.2

*Answer:* A. The suburban error will likely be larger than 1.2, because leave-one-out mostly tested downtown sensors with close neighbors; spatially blocked CV gives a more honest estimate. Leave-one-out scores predictions at sensor locations, which here are mostly downtown with dense neighbors. Suburban targets are far from data, as in this lab, where random CV said 1.49 and the true map error was 2.13. Blocked CV, with blocks sized to suburban gaps, is the better proxy.

**Quiz:** You hold out 5 km blocks and kriging's blocked RMSE is 2.9, while a few new sensors placed at random across the map show errors closer to 2.4. What is the most likely reason?
A. Blocked CV always underestimates error
B. Kriging is biased whenever blocks are used
C. The blocks are larger than the typical gap the map has to bridge, so blocked CV forces extrapolation and overstates the error
D. The variogram must not be refitted inside folds

*Answer:* C. The blocks are larger than the typical gap the map has to bridge, so blocked CV forces extrapolation and overstates the error. Roberts and colleagues warn that blocking can induce extrapolation and overestimate interpolation error. In the lab, IDW p = 1 scored 2.87 under 5 km blocks against a true 2.46. Size blocks so that held-out points sit about as far from training data as typical map targets do.

## Sources

- [GDAL Grid Tutorial (inverse distance to a power, nearest neighbor, search ellipse)](https://gdal.org/en/stable/tutorials/gdal_grid_tut.html)
- [Inverse distance weighting (Shepard's method and its history)](https://en.wikipedia.org/wiki/Inverse_distance_weighting)
- [Tobler's first law of geography](https://en.wikipedia.org/wiki/Tobler%27s_first_law_of_geography)
- [Natural neighbor interpolation (Sibson weights)](https://en.wikipedia.org/wiki/Natural_neighbor_interpolation)
- [PyKrige: variogram models](https://geostat-framework.readthedocs.io/projects/pykrige/en/stable/variogram_models.html)
- [PyKrige: OrdinaryKriging API](https://geostat-framework.readthedocs.io/projects/pykrige/en/stable/generated/pykrige.ok.OrdinaryKriging.html)
- [scikit-gstat: Variogram class reference](https://scikit-gstat.readthedocs.io/en/latest/reference/variogram.html)
- [scikit-gstat: estimator functions (Matheron)](https://scikit-gstat.readthedocs.io/en/latest/reference/estimator.html)
- [scikit-gstat user guide: kriging](https://scikit-gstat.readthedocs.io/en/latest/userguide/kriging.html)
- [GSTools: kriging](https://geostat-framework.readthedocs.io/projects/gstools/en/stable/examples/05_kriging/index.html)
- [Rasmussen and Williams, Gaussian Processes for Machine Learning, chapter 2](https://gaussianprocess.org/gpml/chapters/RW2.pdf)
- [SciPy: RBFInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.RBFInterpolator.html)
- [Rasmussen and Williams, GPML chapter 5: model selection and the marginal likelihood](https://gaussianprocess.org/gpml/chapters/RW5.pdf)
- [Pebesma: the meuse data set, a tutorial for the gstat R package](https://cran.r-project.org/web/packages/gstat/vignettes/gstat.pdf)
- [Variogram (stationarity, conditional negative definiteness)](https://en.wikipedia.org/wiki/Variogram)
- [GSTools: directional variogram estimation and fitting in 2D](https://geostat-framework.readthedocs.io/projects/gstools/en/stable/examples/03_variogram/03_directional_2d.html)
- [GSTools: incorporating measurement errors](https://geostat-framework.readthedocs.io/projects/gstools/en/stable/examples/05_kriging/08_measurement_errors.html)
- [GSTools: universal kriging](https://geostat-framework.readthedocs.io/projects/gstools/en/stable/examples/05_kriging/05_universal_kriging.html)
- [GSTools: external drift kriging](https://geostat-framework.readthedocs.io/projects/gstools/en/stable/examples/05_kriging/04_extdrift_kriging.html)
- [GSTools: log-normal kriging](https://geostat-framework.readthedocs.io/projects/gstools/en/stable/examples/10_normalizer/00_lognormal_kriging.html)
- [PyKrige: regression kriging example](https://geostat-framework.readthedocs.io/projects/pykrige/en/stable/examples/07_regression_kriging2d.html)
- [Log-normal distribution (median and mean)](https://en.wikipedia.org/wiki/Log-normal_distribution)
- [scikit-learn: Gaussian processes (marginal likelihood fitting, WhiteKernel)](https://scikit-learn.org/stable/modules/gaussian_process.html)
- [Roberts et al. 2017, Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure, Ecography 40 (Crossref record)](https://api.crossref.org/works/10.1111/ecog.02881)
