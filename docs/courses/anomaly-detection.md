# Anomaly and outlier detection

From robust z-scores, Mahalanobis distance and Isolation Forest to LOF, autoencoders, seasonal residuals and CUSUM, computed on toy data, then evaluated honestly with AP, precision@k and event-level metrics.

Applied AI · Core · 9 lessons · about 140 minutes · https://devdump.katkode.com/courses/anomaly-detection

Why it matters: Outlier detection builds on distributions and model fitting.

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Explain why mean and standard deviation scores suffer from masking and compute median and MAD based modified z-scores
- Compute Mahalanobis distance with a robust MCD covariance, and reconstruction errors with PCA or an autoencoder
- Compute Isolation Forest path lengths, c(n) and the score 2^(-E(h)/c(n)) for a point
- Compute LOF from k-distances and reachability distances and explain when it beats global methods
- Detect contextual anomalies in a time series by scoring robust residuals from a seasonal baseline
- Detect level shifts with CUSUM and trade false alarms against detection delay using average run lengths
- Evaluate detectors under heavy imbalance with AP, precision@k and conformal thresholds instead of accuracy or ROC-AUC alone
- Choose a detector by data shape and scaling, and explain why point-adjusted F1 inflates time-series results

## Lesson 1: Why the mean and standard deviation hide outliers

An **anomaly** (or outlier) is an observation that deviates so much from the rest that you suspect a different mechanism produced it: a broken sensor, a corrupted pipeline row, a fraud attempt, a server that is about to fall over. **Anomaly detection** turns that suspicion into a number, a *score*, so that you can rank points and alert on the worst ones.

In the prerequisite course you fit models by minimizing a loss on labeled data. Here there are usually no labels. Anomalies are rare, they come in kinds you have not seen yet, and nobody tags them in advance. So most detectors are unsupervised: they model what *normal* looks like and score how far each point is from it.

scikit-learn draws a distinction worth keeping in mind for the whole course:

- **Outlier detection**: the training data already contains outliers, and you want to find them in that same data. The detector must assume anomalies sit in low-density regions and do not form a dense cluster of their own.
- **Novelty detection**: the training data is clean (or assumed clean), and you ask whether a *new* observation fits it. Here a group of new anomalies may even be dense, as long as it lands where the training data was sparse.

Monitoring a metric against last month's history is novelty detection. Cleaning a training set is outlier detection.

Start with the simplest detector. Ten request latencies in milliseconds: eight are between 12 and 15, and two requests took 95 and 98 ms. The classic score is the **z-score**: how many sample standard deviations a value sits from the sample mean. A common rule flags $|z| > 3$.

$$
z_i = \frac{x_i - \bar{x}}{s} \qquad \max_i |z_i| \le \frac{n-1}{\sqrt{n}}
$$
*The z-score: x minus the sample mean, divided by the sample standard deviation s. And the bound noted in the e-Handbook of NIST (the US National Institute of Standards and Technology): with n points no z-score can exceed (n-1)/sqrt(n).*

Where does that ceiling come from? The most extreme case is one value a distance $d$ away and the other $n-1$ values identical. The mean moves $d/n$ toward the odd value, so the odd value sits $d \cdot \frac{n-1}{n}$ from the mean. The squared deviations add up to $d^2 \cdot \frac{n-1}{n}$; dividing by $n-1$ and taking the square root gives $s = d/\sqrt{n}$. Dividing the first by the second, its z-score is $(n-1)/\sqrt{n}$, whatever $d$ is: the odd value inflates $s$ as fast as it moves away.

**Predict:** Here the mean is 29.7 ms and the standard deviation is 35.2 ms. Using the rule |z| > 3, how many of the ten latencies get flagged?

*Answer:* **None.** The two slow requests score $z = 1.85$ and $z = 1.94$.

Two things went wrong. First, the outliers themselves dragged the mean up to 29.7 and inflated $s$ to 35.2, so they look less extreme. This is called **masking**: outliers hide each other. Second, with $n = 10$ the largest possible z-score is $9/\sqrt{10} = 2.85$, so the rule $|z| > 3$ could never fire on this sample, whatever the data, because each tested point is part of the sample that sets the mean and standard deviation (scoring a new value against history that excludes it has no such ceiling). Even with only the single 95 ms outlier ($n = 9$), its z-score is 2.665, just under the bound of $8/3 = 2.667$.

The fix proposed by Iglewicz and Hoaglin, and recommended in the NIST Engineering Statistics Handbook, is to replace the mean with the **median** and the standard deviation with the **MAD** (median absolute deviation: the median of $|x_i - \tilde{x}|$, where $\tilde{x}$ is the median). Both ignore extreme values: you can move almost half the data to infinity before the median moves far. The **modified z-score** is:

$$
M_i = \frac{0.6745\,(x_i - \tilde{x})}{\mathrm{MAD}}
$$
*The constant 0.6745 makes M comparable to a z-score for normal data, because the MAD of a normal distribution is about 0.6745 standard deviations. Iglewicz and Hoaglin recommend labeling |M| > 3.5 as potential outliers.*

Where does 0.6745 come from? For a normal distribution with standard deviation $\sigma$, 0.6745 is the 75th percentile of the standard normal: a quarter of the values lie above $+0.6745\sigma$ and a quarter below $-0.6745\sigma$. So exactly half the absolute deviations from the center are smaller than $0.6745\sigma$, which makes the median absolute deviation, the MAD, about $0.6745\sigma$. Turned around, the MAD divided by 0.6745, which is $1.4826 \times \mathrm{MAD}$, estimates $\sigma$, and $M$ is the deviation from the median divided by that estimate.

**Animation: Same ten latencies, two scores**
1. The raw latencies in ms. Eight cluster tightly around 13; two are far away.
2. z-scores. The mean (29.7) and standard deviation (35.2) are pulled by the outliers, so the slow requests score only 1.85 and 1.94. Nothing crosses 3.
3. Robust version: the median is 13 and the absolute deviations from it are shown. Their median, the MAD, is 1.0. The outliers barely move either statistic.
4. Modified z-scores: 0.6745 x (x - 13) / 1. The slow requests score 55 and 57, far above 3.5, while all normal points stay within 1.35.

> **warn:** Masking is the main failure of mean-based scores: several outliers inflate the standard deviation and hide one another. The NIST handbook also warns that applying a single-outlier test repeatedly does not fix this, because the first test may already report nothing.

Robust univariate scores still fail on data with structure. Take the 2D point set used in lessons 3 and 4: a dense cluster `a1` to `a6` near (1.2, 1.2), a sparse cluster `b1` to `b5` near (7, 7), and three suspects: `p` = (1.2, 3.2) just above the dense cluster, `q` = (7, 10) above the sparse cluster, and `g` = (11, 1), far from everything.

Score each coordinate separately with z and M. The heatmap shows the result for the three suspects.

**Animation: Per-feature scores for the three suspects**
1. z-scores per feature (14 points). Every value is below 2 in absolute size, so the |z| > 3 rule flags nothing.
2. Modified z-scores per feature. q comes closest with M = 3.31 on y, still under 3.5. The far-away g scores only 1.89 on x, because the sparse cluster at x = 6 to 8 makes x = 11 look ordinary.
3. p is the clearest local anomaly (2 units from a cluster whose points sit 0.4 apart), yet both of its coordinates are near the middle of each feature's range: |z| < 1. A per-feature score cannot see it at all.

> **key:** A score is only as good as its model of normal. Mean and standard deviation break under masking; median and MAD fix that for one variable. For data with clusters and local structure you need scores that look at the joint shape of the data, which is what the next lessons build.

**Quiz:** A pipeline flags a daily row count as anomalous when |z| > 3, computed over the last 7 days including today. Today the count dropped to zero. Why might it never fire?
A. Because z-scores require normally distributed data and row counts are integers
B. Because with n = 7 the largest possible |z| is 6/sqrt(7), about 2.27, so |z| > 3 is impossible
C. Because the MAD of 7 values is always zero
D. Because a drop to zero is a negative deviation and z only detects increases

*Answer:* B. Because with n = 7 the largest possible |z| is 6/sqrt(7), about 2.27, so |z| > 3 is impossible. The maximum |z| in a sample of n points is (n-1)/sqrt(n). For n = 7 that is about 2.27, so the rule can never trigger. Use a robust score computed on history that excludes today, or a longer window.

**Quiz:** Why does the modified z-score multiply by 0.6745?
A. It converts the MAD into a 95 percent confidence interval
B. It corrects for small sample sizes the way n-1 does in the standard deviation
C. For normal data the MAD is about 0.6745 standard deviations, so the scaling makes M read like a z-score
D. It is the fraction of points the median ignores

*Answer:* C. For normal data the MAD is about 0.6745 standard deviations, so the scaling makes M read like a z-score. For normal data the median of |x - mu| (the MAD) is about 0.6745 sigma, because 0.6745 is the 75th percentile of the standard normal. Dividing by MAD and multiplying by 0.6745 is the same as dividing by an outlier-resistant estimate of sigma (MAD x 1.4826).

## Lesson 2: Correlated features: Mahalanobis distance and robust covariance

A web server's CPU use rises with its traffic. Take twenty normal minutes from one server (simulated with a fixed seed): requests per second (rps) between 126 and 387, CPU between 29 and 70 percent, and a correlation of 0.964 between the two.

Now minute **B** arrives: 150 rps at 58 percent CPU. Each value alone is ordinary; its modified z-scores from lesson 1 are -0.95 for rps and 0.74 for CPU. But at 150 rps this server normally runs at about 32 percent CPU. Something other than traffic is burning CPU, perhaps a runaway process. B is normal on every axis and abnormal as a pair.

Plain distance does not see it. Measured from the mean (238.9 rps, 45.85 percent), B is 89.7 units away, while minute **C** = (450 rps, 78 percent), a busy but perfectly proportional minute, is 213.5 away, so C looks stranger. Standardizing each feature first does not help: B is then 1.52 standard units away and C 3.79.

The missing ingredient is the correlation. Recall from the probability prerequisite (lesson 8 of *Probability and statistics basics*) that a multivariate Gaussian with mean $\mu$ and covariance matrix $\Sigma$ has a density that depends on $x$ only through one quadratic form. That form is the score.

$$
d_M(x) = \sqrt{(x-\mu)^\top \Sigma^{-1} (x-\mu)}
$$
*Mahalanobis distance: the deviation x minus mu, weighted by the inverse covariance matrix. With one feature it reduces to |x - mu| / sigma, the z-score.*

Why the inverse covariance? $\Sigma^{-1}$ undoes the shape of the data cloud: it rotates onto the cloud's principal axes (the eigenvectors of $\Sigma$) and divides each axis by its own standard deviation. A step along the long axis of the cloud, where the data naturally vary a lot, costs little; the same step across the narrow axis costs a lot. Points with equal $d_M$ form an ellipse aligned with the data. The script below computes everything for our 20 minutes.

**Animation: Mahalanobis distance of three minutes, step by step**
1. The mean of the 20 normal minutes: 238.9 rps and 45.85 percent CPU.
2. The covariance matrix: variances 5872 (rps) and 152.9 (CPU) on the diagonal, covariance 913 off it. The large positive covariance is the correlation of 0.964.
3. The inverse. Its negative off-diagonal entry rewards deviations of the same sign (both up) and penalizes opposite signs (rps down, CPU up).
4. A = (250, 48) sits near the center of the cloud: distance 0.19.
5. B = (150, 58): rps is below the mean but CPU is above it, against the correlation. Distance 7.95, the largest of the three.
6. C = (450, 78) is far out, but along the long axis of the cloud: distance only 2.76. The ranking of B and C is now the right way round.

A threshold follows from the Gaussian model. Whitening, the rotate-and-rescale that $\Sigma^{-1}$ performs, turns $x - \mu$ into $p$ independent standard normal coordinates, and $d_M^2$ is the sum of their squares, which is the definition of a **chi-squared** distribution with $p$ degrees of freedom. So for a false-alarm rate of 0.1 percent with $p = 2$, flag $d_M^2 > \chi^2_{2,\,0.999} = 13.82$, that is $d_M > 3.72$. B (7.95) is flagged; C (2.76) and A are not. With $\mu$ and $\Sigma$ estimated from only 20 points this cutoff is approximate: it is the large-sample distribution, as Hubert, Debruyne and Rousseeuw note for the cutoffs used with the MCD below.

**Predict:** Three runaway minutes, (120, 70), (130, 72) and (110, 69), join the 20 normal ones. You recompute the sample mean and covariance from all 23. Will B still score above 3.72? Will the runaways?

*Answer:* **No to both.** B drops from 7.95 to 1.37 and the three runaways score only 2.45 to 2.49: nothing among the 23 crosses 3.72.

The runaways pull the mean toward them and, worse, wreck the covariance. The correlation falls from 0.964 to 0.379 and the determinant of the covariance matrix grows from 64,069 to 1,176,036, so the ellipse becomes a fat blob that swallows them. This is masking from lesson 1, now in two dimensions.

**Animation: Mahalanobis distance over the (rps, CPU) plane**
1. Distance from the 20 clean minutes, capped at 6, with rps on the columns. Low values form a narrow diagonal valley: the ellipse. B sits near (150, 60), where the distance is above 6.
2. Same plane after the 3 runaways (near rps 120, CPU 70) join and the sample covariance is recomputed. The valley flattens into a blob: the highlighted cells near the runaways and B now score only 2.7 and 1.5.
3. The MCD estimate on the same 23 points. The diagonal valley is back, almost identical to the clean picture, and the runaway corner scores above 6 again.

The **Minimum Covariance Determinant** (MCD), introduced by Rousseeuw (1984), fixes this by refusing to let every point vote. Out of $n$ points it looks for the $h$ whose sample covariance matrix has the smallest determinant, and uses their mean and covariance (times a consistency factor so the estimate is right for normal data).

Why the determinant? It is the product of the covariance matrix's eigenvalues, the variances along the ellipse's axes, so it measures how much room the cloud takes up: the area of the one-standard-deviation ellipse is $\pi\sqrt{\det\Sigma}$. Here it is about 795 for the clean data and 3,407 after contamination. The most tightly packed subset of $h$ points is the one that leaves the outliers out. scikit-learn's default $h$ is $(n + p + 1)/2$, which the MCD review calls the most robust choice: just over half the points must be good.

Trying every subset of size $h$ is hopeless, so scikit-learn uses **FastMCD** (Rousseeuw and Van Driessen, 1999). Its core is the **C-step** (C for concentration): from a subset, compute its mean and covariance, measure every point's Mahalanobis distance, and keep the $h$ closest points as the new subset. A theorem guarantees the determinant never goes up. The FastMCD paper starts from many small random subsets of $p + 1$ points (more likely to be outlier free than random big ones; scikit-learn starts from 30 random subsets of size $h$), runs two C-steps on each, and iterates only the best 10 to convergence. A final **reweighting** step refits on every point whose robust squared distance is below $\chi^2_{p,\,0.975}$, which recovers efficiency lost by using only half the data.

```
import numpy as np
from scipy.stats import chi2
from sklearn.covariance import MinCovDet, EllipticEnvelope

mcd = MinCovDet(random_state=0).fit(X23)     # 20 normal + 3 runaways
d = np.sqrt(mcd.mahalanobis(X23))            # mahalanobis() returns squared distances
flagged = d > np.sqrt(chi2.ppf(0.999, 2))     # 3.72

# Same idea packaged as a detector with fit / predict / decision_function:
ee = EllipticEnvelope(contamination=0.1, random_state=0).fit(X23)
labels = ee.predict(X23)                      # -1 = outlier
```
*On the 23 points the MCD correlation is 0.975 (clean data: 0.964), the runaways score 15.25 to 15.45, B scores 9.22, and exactly the 3 runaways are flagged, against none with the sample covariance. EllipticEnvelope wraps MinCovDet; its contamination (default 0.1) only places the label threshold.*

> **warn:** One ellipse means one cluster. On two clusters the mean lands in the empty gap: in the 120-point two-cluster set of lesson 5, a point in the middle of the gap gets distance 0.05, lower than every cluster member. The MCD does not rescue it: 0.29, still below every member. For several clusters, use a Gaussian mixture (lesson 3 of the optional *Clustering* course), whose log-likelihood is the multi-cluster version of this score, or LOF. The MCD review also advises at least 5 points per feature.

> **key:** Mahalanobis distance measures how far a point is from the center in units of the data's own ellipse, so it catches points that break a correlation even when every feature is in range. Estimate the ellipse robustly (MCD), or a few outliers will stretch it until nothing looks unusual.

**Quiz:** Disk reads and network bytes rise together on a storage node. A sample shows normal disk reads but network bytes three times the usual for that read level, both within their historical ranges. Which score is most likely to flag it?
A. The largest per-feature modified z-score, because three times normal is extreme
B. Euclidean distance from the mean on raw features, because it uses both features
C. Mahalanobis distance with a robust covariance, because the pair breaks the correlation
D. None of them, because values within historical range cannot be anomalies

*Answer:* C. Mahalanobis distance with a robust covariance, because the pair breaks the correlation. Each value is inside its range, so per-feature scores stay small, and raw Euclidean distance ignores the correlation (and is dominated by whichever feature has the larger units). Mahalanobis distance weights a deviation across the narrow axis of the cloud heavily, so a broken relation scores high.

**Quiz:** Why does the MCD estimate stay close to the clean covariance when 3 of 23 points are runaways, while the sample covariance does not?
A. It fits the covariance to the most tightly packed subset of about half the points, and the runaways would enlarge any subset's determinant, so they are left out
B. It divides by n - 1 instead of n, which corrects for outliers
C. It drops the 10 percent of points with the largest Euclidean distance before fitting
D. It assumes the features are independent, so outliers in one feature cannot affect the other

*Answer:* A. It fits the covariance to the most tightly packed subset of about half the points, and the runaways would enlarge any subset's determinant, so they are left out. The MCD minimizes the determinant over subsets of size h = (n + p + 1)/2. Including far-off points widens the ellipse and raises the determinant, so the best subset excludes them. Distances are then measured with that clean ellipse, and reweighting refits on every point inside the 97.5 percent chi-squared cutoff.

## Lesson 3: Isolation Forest: anomalies split off in fewer random cuts

Liu, Ting and Zhou (ICDM 2008, the IEEE International Conference on Data Mining) turned the problem around. Instead of modeling what normal data looks like and measuring distance from it, **Isolation Forest** measures how easy a point is to *isolate*. Anomalies are, in the paper's words, few and different, so random cuts separate them from everything else quickly. A point deep inside a dense cluster needs many cuts before it stands alone.

One **isolation tree** (iTree) is built on a random subsample of $\psi$ points:

1. Pick a feature at random.
2. Pick a split value uniformly at random between that feature's minimum and maximum among the points at this node.
3. Send points below the split left and the rest right, then recurse on each side.
4. Stop when a node holds one point, all its points are identical, or the tree reaches the height limit $l = \lceil \log_2 \psi \rceil$.

The **path length** $h(x)$ is the number of edges from the root to the leaf where $x$ lands. The height limit is about the average height of a tree built on $\psi$ points: anomalies, being few and different, are expected to be isolated well above it. A leaf that stops at the limit while still holding several points gets an estimated extra depth, $c(\text{size})$, defined below. No labels, no distances, and no density estimate are involved.

Our 14-point set gives $\psi = 14$ (scikit-learn uses `max_samples = min(256, n)` by default), so the height limit is $\lceil \log_2 14 \rceil = 4$. The figure follows one tree from a seeded scikit-learn forest (`random_state=0`, the fifth of its 100 trees) for two points: the far outlier `g` = (11, 1) and `a5` = (1.2, 1.25) in the middle of the dense cluster. scikit-learn sends $x \le$ split to the left.

**Animation: One isolation tree: g needs 2 cuts, a5 hits the depth limit**
1. The root holds all 14 points. A random cut on x at 3.92 separates the left half (dense cluster plus p, 7 points) from the right half (sparse cluster, q and g, 7 points).
2. Follow g = (11, 1). It goes right. The next random cut, on x at 8.94, puts g alone on the right. Path length h(g) = 2.
3. Now follow a5. It goes left into a node of 7 points. A cut on y at 0.98 peels off only a6 (y = 0.7), leaving 6.
4. A cut on x at 1.18 removes a1 and a3, leaving a2, a4, a5 and p. A cut on y at 2.43 then removes p, which is isolated at depth 4.
5. a5 reaches depth 4, the height limit, in a leaf that still holds 3 points. Instead of growing the tree further, the algorithm adds c(3) = 1.21, the expected extra depth for 3 points. h(a5) = 4 + 1.21 = 5.21.

Path lengths from a single tree are noisy, so the forest averages them over $t$ trees to get $E(h(x))$. The paper uses $t = 100$ trees and $\psi = 256$ by default, and reports that path lengths usually converge well before 100 trees and that detection is insensitive to $\psi$ over a wide range. scikit-learn uses the same defaults (`n_estimators=100`, `max_samples="auto"`).

**Animation: Path lengths of g and a5 across the first 10 trees**
1. Each column is one tree. g is isolated after 1 to 3 cuts in every one of these trees.
2. a5 always reaches the depth limit of 4, and gets the c(size) adjustment for the points still sharing its leaf: values from 5.0 to 6.71. Tree 5 is the one in the figure above.
3. Averaging over all 100 trees gives E(h(g)) = 2.71 and E(h(a5)) = 5.61. These averages, not single trees, become the score.

A raw path length is not comparable across sample sizes: bigger samples make every path longer. The paper normalizes by $c(n)$, the average path length of an unsuccessful search in a binary search tree built on $n$ points, which has the same structure as an iTree: isolating a point is a walk from the root down to a leaf, just like a binary search tree search that ends at an empty spot without finding its key. Here $H(i) = 1 + 1/2 + \dots + 1/i$ is the harmonic number, estimated by $\ln(i) + 0.5772156649$ (Euler's constant).

$$
c(n) = 2H(n-1) - \frac{2(n-1)}{n} \qquad s(x, n) = 2^{-\frac{E(h(x))}{c(n)}}
$$
*Equations 1 and 2 of Liu, Ting and Zhou (2008): c(n) is twice H(n-1), minus 2(n-1)/n, and the score s is 2 to the power of minus the average path length divided by c(n). The same c(.) is the adjustment added at a leaf that still holds several points.*

Worked numbers for our forest: $c(14) = 2(\ln 13 + 0.5772) - 2 \cdot 13/14 = 4.427$.

- $g$: $s = 2^{-2.708/4.427} = 0.654$
- $a5$: $s = 2^{-5.609/4.427} = 0.416$

The paper reads the score this way: $s$ close to 1 means a definite anomaly, $s$ much smaller than 0.5 means safely normal, and if every point scores about 0.5 the sample has no distinct anomalies. The power of 2 does this mapping: a path length near 0 gives $s$ near $2^0 = 1$, a path length equal to $c(n)$ gives an exponent of $-1$ and so $s = 0.5$ for any $n$, and very long paths push $s$ toward zero. These values match scikit-learn's `-score_samples` on the same forest to three decimals.

**Animation: Anomaly score s against average path length**
1. For n = 14, c(n) = 4.43. g (E(h) = 2.71) scores 0.654, a5 (E(h) = 5.61) scores 0.416. A path length equal to c(n) gives exactly 0.5.
2. With n = 256, the paper's default subsample, c(n) = 10.24, so the same path length means a much stronger anomaly. Normalizing by c(n) is what makes scores comparable across subsample sizes. The two marked points only apply to n = 14.

```
from sklearn.ensemble import IsolationForest

clf = IsolationForest(n_estimators=100, max_samples="auto",
                      contamination="auto", random_state=0).fit(X)
s = -clf.score_samples(X)        # paper's score s: higher = more anomalous
labels = clf.predict(X)          # -1 = outlier, 1 = inlier
# decision_function = score_samples - offset_; offset_ is -0.5 with "auto"
```
*score_samples returns the opposite of the paper's score, so negate it. contamination is the expected fraction of outliers, used only to place the label threshold; with contamination="auto" the threshold is the paper's s > 0.5.*

**Predict:** With contamination="auto", scikit-learn flags every point whose score s exceeds 0.5. On our 14 points, g scores 0.654, q 0.571, p 0.522, and the sparse cluster's points b1 to b4 score 0.500 to 0.524. How many points get flagged?

*Answer:* **Seven of fourteen**: g, q, p and four of the five sparse-cluster points (b1 scores 0.50004, just over the line). Only b5, the sparse cluster's center, and the dense cluster pass.

Two lessons. First, Isolation Forest is a *global* method: a point in a sparse region is easy to isolate whether or not it belongs to a cluster, so sparse clusters look anomalous. Second, `p`, a clear local anomaly, scores about the same as ordinary sparse-cluster members. The next lesson's method is built for exactly this case.

> **warn:** The fixed 0.5 cutoff of contamination="auto" is not calibrated to your data. In the 1000-point evaluation set of lesson 8 it flags 241 points when only 10 are anomalies. Rank by score, or set the threshold from a review budget, rather than trusting the default label.

> **key:** Isolation Forest scores a point by how few random axis-parallel cuts it takes to isolate it, normalized by c(n). It is fast (training is O(t psi log psi) and needs no distances), works on a small subsample, and is strongest for global anomalies far from all the data.

**Quiz:** You double max_samples from 256 to 512 on a large dataset. Raw path lengths for every point grow. What happens to the score s of a typical normal point?
A. It drops sharply toward 0, because longer paths always mean lower scores
B. It stays near 0.5 or below, because c(n) grows with n and the score divides by it
C. It rises toward 1, because more samples make anomalies easier to isolate
D. It becomes undefined, because the height limit no longer matches

*Answer:* B. It stays near 0.5 or below, because c(n) grows with n and the score divides by it. s = 2^(-E(h)/c(n)). Both E(h) and c(n) grow roughly like log n, so the ratio stays comparable. That normalization is the reason for using c(n) at all.

**Quiz:** Why does Isolation Forest cap tree height at ceil(log2 psi) instead of growing each tree until every point is alone?
A. To make anomalies and normal points land at the same depth
B. Because random splits cannot separate more than log2 psi points
C. Because it only needs to tell short paths from long ones: anomalies are isolated early, and deep regions get the c(size) estimate instead of more splits
D. Because scikit-learn trees do not support deeper trees

*Answer:* C. Because it only needs to tell short paths from long ones: anomalies are isolated early, and deep regions get the c(size) estimate instead of more splits. Points that survive to the limit are hard to isolate in that tree, so they are almost always normal. Estimating their remaining depth with c(size) saves work and barely affects the top of the ranking.

## Lesson 4: Local Outlier Factor: density compared with your neighbors

Look again at `p` and `q`. Measured by plain distance, `q` is the stranger one: its 3rd nearest neighbor is 3.00 away, while `p`'s is 1.95 away. But `p` sits about 2 units from a cluster whose points are 0.4 apart, whereas `q` sits about 2 units from a cluster whose points are 2 apart. Relative to its surroundings, `p` is far more out of place.

Breunig, Kriegel, Ng and Sander (SIGMOD 2000, the database conference of ACM's Special Interest Group on Management of Data) formalized this with the **Local Outlier Factor**: compare the density around a point with the density around its neighbors. The paper calls a point like `p` a *local* outlier, and shows that a global distance-based definition cannot flag such a point without also flagging the members of a sparser cluster.

LOF has one parameter, $k$ (the paper calls it MinPts): how many nearest neighbors define a neighborhood. With $d(p, o)$ the distance between points:

1. **k-distance** of $o$: the distance from $o$ to its $k$-th nearest neighbor. It is a local length scale: small in dense regions, large in sparse ones.
2. **Reachability distance** of $p$ from $o$: the true distance, but never smaller than $o$'s k-distance. This smooths out noise for points that are very close to $o$.
3. **Local reachability density** (lrd) of $p$: one over the average reachability distance from $p$ to its $k$ neighbors.
4. **LOF** of $p$: the average of the neighbors' lrd divided by $p$'s own lrd.

$$
\text{reach-dist}_k(p,o) = \max\{k\text{-dist}(o),\, d(p,o)\} \qquad \mathrm{lrd}_k(p) = \left(\frac{1}{|N_k(p)|}\sum_{o \in N_k(p)} \text{reach-dist}_k(p,o)\right)^{-1}
$$
*Definitions 5 and 6 of Breunig et al. N_k(p) is the set of k nearest neighbors (ties at the k-distance are included).*

$$
\mathrm{LOF}_k(p) = \frac{1}{|N_k(p)|}\sum_{o \in N_k(p)} \frac{\mathrm{lrd}_k(o)}{\mathrm{lrd}_k(p)}
$$
*Definition 7. About 1: as dense as the neighbors. Well above 1: much sparser than the neighbors, so a local outlier.*

Now compute it with $k = 3$. The numbers below come from a direct implementation of the paper's definitions and match scikit-learn's `LocalOutlierFactor(n_neighbors=3)` for `p`, `q` and `g`. The paper counts every point tied at the k-distance as a neighbor, while scikit-learn always uses exactly k; a1 and a2 have such ties here, so their LOF differs slightly (0.99 by the paper, 0.97 in scikit-learn). Both coordinates here share one unit, so raw distances are fair; with features in different units, scale them first, or the widest feature decides every distance (lesson 9).

**Animation: LOF of p, step by step (k = 3)**
1. p's 3 nearest neighbors are a4, a3 and a5, at distances 1.61, 1.73 and 1.95.
2. Each neighbor's own k-distance is tiny (0.39 to 0.51) because the dense cluster is packed tightly.
3. Reachability distance is the larger of the two, so here it is just the real distance. Its average is 1.763, so lrd(p) = 1 / 1.763 = 0.567.
4. The neighbors' own densities are 2.11, 2.13 and 1.96 (average 2.066): about 3.6 times p's density. LOF(p) = 2.066 / 0.567 = 3.64.

**Predict:** q's neighbors are b4, b3 and b5 at distances 1.97, 2.20 and 3.00. The sparse cluster's points have k-distances around 1.6 to 2.2 and lrd values around 0.45 to 0.5. Will LOF(q) be closer to 1 or to p's 3.64?

*Answer:* **Close to 1: LOF(q) = 1.15.** b4 is 1.972 away but its own k-distance is 2.110, so the reachability distance is raised to 2.110 (the smoothing step at work). The average reachability distance is 2.436, so lrd(q) = 0.411. q's neighbors have lrd 0.448, 0.505 and 0.460 (average 0.471), and 0.471 / 0.411 = 1.15.

q is about as sparse as the cluster it sits next to, so it is not a local outlier, even though its raw distances are larger than p's.

**Animation: Raw distance versus LOF on the same points**
1. Distance to the 3rd nearest neighbor. A distance-based detector ranks g first, then q (3.00), then most sparse-cluster points (2.1 to 2.2), then p (1.95). p looks less odd than ordinary sparse-cluster points.
2. LOF with k = 3. Cluster members, dense or sparse, score about 1 (0.94 to 1.06 across all 11). p jumps to 3.64, above even g's 3.27, while q stays at 1.15. LOF adapts to each region's own density.

Breunig et al. prove that for an object deep inside a cluster, LOF is close to 1, with bounds that depend on how much reachability distances vary within the cluster. For points outside clusters they give upper and lower bounds that depend on the ratio between the point's distances and the neighbors' k-distances, which is the *local* in the name.

Choosing $k$: the paper found that LOF values only stabilize once k is at least about 10 (smaller k can make points of a uniform distribution look like outliers), reports that 10 to 20 works well for most of its datasets, and suggests computing LOF over a range of k values and taking the maximum. Our $k = 3$ is only for hand computation. scikit-learn's default is `n_neighbors=20`, and its guide suggests a larger value (35 in its example) when more than about 10 percent of the data are outliers.

```
from sklearn.neighbors import LocalOutlierFactor

# Outlier detection: score the training data itself
lof = LocalOutlierFactor(n_neighbors=20)          # contamination="auto"
labels = lof.fit_predict(X)                       # -1 = outlier
scores = -lof.negative_outlier_factor_           # = LOF, about 1 for inliers

# Novelty detection: fit on clean data, score only new points
nov = LocalOutlierFactor(n_neighbors=20, novelty=True).fit(X_clean)
new_labels = nov.predict(X_new)
```
*With the default contamination="auto", the cutoff (offset_) is -1.5 on negative_outlier_factor_, so LOF > 1.5 is labeled an outlier.*

> **warn:** scikit-learn's LocalOutlierFactor has two modes. With novelty=False (the default) only fit_predict and negative_outlier_factor_ exist. With novelty=True you get predict, decision_function and score_samples, but the docs warn to call them only on new data: scoring the training points that way gives wrong results, and predict will not match fit_predict.

Two other detectors in scikit-learn get worked examples elsewhere in this course:

- **EllipticEnvelope** fits a robust covariance ellipse with the minimum covariance determinant and scores points by Mahalanobis distance (lesson 2). It assumes one Gaussian mode, so it fails on multi-cluster data like ours.
- **One-class SVM** learns a kernel frontier around the training data (lesson 5), with `nu` bounding the fraction of training points left outside and `gamma` setting how tightly the frontier bends.

> **key:** LOF answers a different question from Isolation Forest: not how isolated a point is, but how isolated it is relative to its own neighborhood. Use it when normal data has regions of very different density; pay for it with k-nearest-neighbor searches and a k to tune.

**Quiz:** Normal data has a tight cluster (spacing 0.1) and a loose cluster (spacing 5). A new point lands 1 unit from the tight cluster. Which detector is most likely to rank it as anomalous?
A. Distance to the k-th nearest neighbor, because 1 unit is a large distance
B. Per-feature modified z-scores, because the point is far from the median
C. Isolation Forest with contamination="auto", because it adapts to local density
D. LOF, because the point's density is far lower than that of its tight-cluster neighbors

*Answer:* D. LOF, because the point's density is far lower than that of its tight-cluster neighbors. A 1-unit gap is smaller than the loose cluster's normal spacing, so raw distances and global isolation treat it as ordinary. LOF compares the point's reachability distances (about 1) with its neighbors' (about 0.1), giving a LOF near 10.

**Quiz:** Why is reach-dist(p, o) defined as max(k-distance(o), d(p, o)) instead of just d(p, o)?
A. To make LOF symmetric, so LOF(p, o) = LOF(o, p)
B. To smooth out statistical fluctuations: points very close to o all get the same distance, so tiny gaps inside clusters do not create huge densities
C. To make LOF equal to the k-nearest-neighbor distance
D. To guarantee LOF is always at least 1

*Answer:* B. To smooth out statistical fluctuations: points very close to o all get the same distance, so tiny gaps inside clusters do not create huge densities. Breunig et al. introduce the reachability distance so that for points near o the actual distance is replaced by o's k-distance, which reduces fluctuations in d(p, o). The parameter k controls how strong this smoothing is.

## Lesson 5: Reconstruction error: PCA, autoencoders and One-class SVM

A pump reports three sensors: flow (litres per minute), power (kW) and temperature (C). All three are driven by one thing, the load, so in 12 normal readings (simulated with a fixed seed) knowing the flow almost tells you the other two.

That suggests a new kind of detector. Learn a compressed description of normal data, here a single number per reading, then try to rebuild each reading from its compressed form. Normal readings come back almost unchanged. A reading that breaks the learned relation cannot be rebuilt, and the size of the miss, the **reconstruction error**, is its anomaly score.

The simplest compressor is **PCA** (principal component analysis): it finds the directions along which the data vary most. Standardize the features first (subtract the mean, divide by the standard deviation), or flow, measured in bigger numbers, would decide the directions alone.

On the standardized pump data the first principal component explains 99.31 percent of the variance and weights the three sensors almost equally (0.578, 0.578, 0.576): they rise and fall together. Keeping one component means projecting each reading onto that line and mapping it back. The reconstruction error is the distance from the reading to the line.

$$
\hat z = W W^\top z \qquad e(z) = \lVert z - \hat z \rVert
$$
*z is the standardized reading and W holds the kept principal directions as columns (here one column). W transposed z is the compressed code, W times the code is the reconstruction, and e is the length of what is left over.*

**Predict:** Reading F = (220 L/min, 55 kW, 63 C) has a higher flow than any training reading (the largest was 182), but its power and temperature are what that flow would predict. Will its reconstruction error be large?

*Answer:* **No: 0.12**, below the largest training error (0.21). F lies on the line, just further along it: its position on the component is 4.75, beyond the training range of 3.19.

Reconstruction error asks one question: does the reading obey the learned relation? It does not ask how far along the relation the reading sits. Mahalanobis distance from lesson 2 measures both, and gives F 3.09, above every training reading (largest 2.11). Which question you want depends on the problem: a pump at a new load level may be fine.

**Animation: Two questions about the same pump readings**
1. Reconstruction error from one principal component. The reading with normal flow but high power (40 kW where about 25 is expected) misses the line by 1.50, seven times the largest training error. Every one of its values is within the training range.
2. Position along the component (absolute value). Now the far aligned reading stands out at 4.75, while the broken reading sits at 0.38, near the middle. A residual and a position are two different scores.

How many components? Keep enough to describe normal variation and no more. Too few, and normal readings reconstruct badly; too many, and the reconstruction can reproduce anything, anomalies included. A common rule is a target fraction of explained variance: scikit-learn's `PCA(n_components=0.95, svd_solver="full")` keeps the smallest number of components whose explained variance exceeds 95 percent. On the 8-sensor set below, the cumulative explained variance is 0.526, 0.914, 0.980 and 0.994 for 1 to 4 components.

PCA can only learn flat relations. An **autoencoder** is a neural network that learns curved ones: an **encoder** $f$ maps the input to a short **code** $h$ (the **bottleneck**), a **decoder** $g$ maps the code back, and training minimizes the mean squared error between $x$ and $g(f(x))$ on normal data. Goodfellow, Bengio and Courville's *Deep Learning* (chapter 14) calls a network whose code is smaller than its input **undercomplete**, and notes that with a linear decoder and squared error it learns the same subspace as PCA, while nonlinear encoders and decoders give a nonlinear generalization of PCA. The anomaly score is again the per-sample reconstruction error.

**Animation: An autoencoder scores by how badly it rebuilds the input**
1. The encoder squeezes 8 sensor values into a code of 2 numbers. Only what is common to normal readings fits through the bottleneck.
2. The decoder rebuilds all 8 values from the code. Training adjusts both halves to make the rebuild match normal inputs.
3. A normal reading comes back almost unchanged: small error, low score.
4. A reading that breaks a relation cannot be expressed in 2 numbers, so the rebuild follows the normal pattern instead: the error is large.

To test this, the course builds an 8-sensor set: every reading is a smooth nonlinear function of two hidden drivers (load and ambient temperature) plus noise, generated with a fixed seed. There are 2000 clean training readings, 1000 clean validation readings, and a test set of 1000 readings with 10 anomalies (1 percent).

Each anomaly is a normal reading with one sensor replaced by that sensor's value from another random reading. Every individual value is therefore in range (the largest standardized value among the anomalies is 2.53, against 3.19 among normal points); only relations between sensors break. The detectors below were all fitted on the standardized training set and are compared on the test set by **average precision** (AP, from lesson 10 of the ML fundamentals prerequisite; lesson 8 takes it apart): 1 means every anomaly outranks every normal reading, and random scores average about 0.016 here.

```
import torch
torch.set_num_threads(2); torch.manual_seed(0)
net = torch.nn.Sequential(
    torch.nn.Linear(8, 32), torch.nn.Tanh(),
    torch.nn.Linear(32, 2), torch.nn.Tanh(),    # bottleneck: 2 numbers
    torch.nn.Linear(2, 32), torch.nn.Tanh(),
    torch.nn.Linear(32, 8))
opt = torch.optim.Adam(net.parameters(), lr=3e-3)
T = torch.tensor(Z_train, dtype=torch.float32)    # standardized, clean
for epoch in range(300):
    for batch in T[torch.randperm(len(T))].split(128):
        loss = ((net(batch) - batch) ** 2).mean()
        opt.zero_grad(); loss.backward(); opt.step()

@torch.no_grad()
def score(Z):                                     # Z: float32 tensor
    return ((net(Z) - Z) ** 2).mean(dim=1)        # per-sample MSE
```
*The autoencoder used in the comparison. Training takes a few seconds on a laptop CPU with 2 threads.*

**Animation: Average precision on the 8-sensor test set (1 percent anomalies)**
1. Isolation Forest scores AP 0.032 (ROC-AUC 0.71), barely above random scores, which average about 0.016 here: its axis-parallel cuts isolate extreme values, and these anomalies have none.
2. Methods that see the joint shape do better: Mahalanobis 0.403, PCA with 3 components 0.488, One-class SVM (nu = 0.05, explained below) 0.536, LOF 0.749. The linear models miss part of the curved relations.
3. The autoencoder with a 2-number code, matching the two hidden drivers, reaches AP 0.876 and puts 8 of the 10 anomalies in its top 10. One synthetic set, so this ranking is not a general verdict (lesson 9).
4. Isolation Forest is not broken: its cuts follow one sensor at a time, and each anomaly sits mid-range on every sensor. Rotated onto whitened principal axes, the same forest gets AP 0.296; in lesson 8 it reaches 0.796.

**Animation: Autoencoder AP by bottleneck size (seed 0)**
1. Too narrow: one number cannot describe two drivers, so normal readings also reconstruct badly and AP falls to 0.069 (0.047 to 0.069 over three seeds).
2. Codes of 2 and 3 work best: 0.846 to 0.880 and 0.906 to 0.913 over three seeds. This sweep peeks at test labels to show the effect; in practice choose the code size without them, from validation reconstruction error or a separate small labeled validation set.
3. A code of 8, as wide as the input (hidden layers 64 wide here), removes the compression: training error drops to 0.0002 but AP falls to 0.598 (0.598 to 0.654 over three seeds), because the network starts copying anomalies too.

> **warn:** A reconstruction detector only works if it cannot reconstruct everything. *Deep Learning* warns that an autoencoder given too much capacity learns to copy without capturing anything about the data. Keep the code small, check that anomalies you know of reconstruct badly, and train on data that is as clean as you can make it: anomalies in the training set are learned as normal.

A third family draws a boundary instead. The **One-class SVM** (Schölkopf et al., 2001) learns a frontier that encloses most of the training data. It compares points with a **kernel**, a similarity function; the default RBF (radial basis function) kernel $\exp(-\gamma \lVert x - y \rVert^2)$ decays with distance, and $\gamma$ sets how fast, so it sets how wiggly the frontier can be (scikit-learn's default `gamma="scale"` is 1 / (number of features times the variance of X)). The training points on or outside the frontier, which pin it down, are the **support vectors**. `nu` (default 0.5) is an upper bound on the fraction of training points left outside and a lower bound on the fraction of support vectors. scikit-learn notes the model is sensitive to outliers in its training data, so it suits novelty detection on clean data best.

**Animation: One-class SVM frontier on two clusters (nu = 0.1)**
1. The data: 60 points in a tight cluster near (-2, -1) and 60 in a looser one near (2, 1.5), seed 1. Lit cells contain training points. The gap between the clusters is empty.
2. gamma = 0.05: a smooth frontier (lit = inside) that wraps both clusters and the gap between them as one blob. 10 points lie clearly outside, 3 more sit on the frontier; 14 support vectors (12 percent).
3. gamma = 0.5: two separate islands, one per cluster. The middle of the gap is now outside (decision value -0.99), something a single Mahalanobis ellipse cannot do. 18 support vectors.
4. gamma = 5: the frontier shrinks into small islands hugging individual points, and 59 of 120 points are support vectors. Overfit: 46 percent of 1000 fresh normal points fall outside (11 percent at gamma = 0.05).

> **key:** Reconstruction detectors learn a compressed model of normal (a PCA subspace or an autoencoder's bottleneck) and score what the model cannot rebuild, which catches broken relations among many features. Boundary detectors such as the One-class SVM learn a frontier instead. Both are only as good as their capacity limit: a small code, a small gamma.

**Quiz:** A team trains an autoencoder on 64 log-embedding features with a 64-unit bottleneck and large hidden layers. Training loss is tiny, yet known incidents get reconstruction errors like normal traffic. What is the most likely cause?
A. The learning rate was too low for the model to converge
B. Reconstruction error cannot detect anomalies in embeddings
C. The validation quantile threshold was set too high
D. With no compression the network learned a near-identity map, so it reconstructs anomalies as well as normal data

*Answer:* D. With no compression the network learned a near-identity map, so it reconstructs anomalies as well as normal data. A bottleneck as wide as the input lets the network copy its input. Low training loss is then expected and uninformative. Shrink the code (and check that known anomalies reconstruct badly); in the lab above, widening the code from 2 to 8 (with 64-unit hidden layers) dropped AP from 0.876 to 0.598.

**Quiz:** A machine runs at a load never seen in training, but all its sensors keep their usual relations to each other. A PCA residual detector and a Mahalanobis detector both watch it. What happens?
A. Both flag it, because the reading is outside the training range
B. The PCA residual stays small because the reading lies on the learned subspace, while Mahalanobis distance grows because it also measures distance along that subspace
C. The PCA residual grows and Mahalanobis distance stays small
D. Neither flags it, because both only use correlations

*Answer:* B. The PCA residual stays small because the reading lies on the learned subspace, while Mahalanobis distance grows because it also measures distance along that subspace. The residual measures distance off the normal subspace, so an aligned reading reconstructs well (the pump's far aligned reading scored 0.12). Mahalanobis distance measures distance from the center in all directions, so the same reading scored 3.09, above every training point.

## Lesson 6: Anomalies in time: seasonal baselines and robust residuals

Metrics in production have rhythm: traffic peaks in the afternoon and bottoms out at night. A value can be perfectly normal at 15:00 and alarming at 03:00. Anomalies that depend on context like this are called **contextual** anomalies, and every detector so far misses them because it ignores *when* a value occurred.

Our toy metric is 28 days of hourly requests per second (simulated with a fixed seed): a daily sine wave from about 60 at 03:00 to about 140 at 15:00, plus noise with standard deviation 3. On the last day two anomalies were injected: 118 at 03:00 (normal for midday, absurd at night) and a spike to 182 at 14:00.

**Predict:** Score all 672 hourly values with the global z-score and with the global modified z-score. How many points cross |z| > 3 or |M| > 3.5?

*Answer:* **None.** The night anomaly (118) has $z = 0.64$ and $M = 0.44$: it is right in the middle of the overall distribution. Even the 182 spike only reaches $z = 2.87$ and $M = 1.93$, because the daily swing makes the global spread large (standard deviation 28.6, MAD 29). The seasonality is variance that the global score mistakes for noise.

The fix is to score the **residual**: the observed value minus what is normal *for that time*. The simplest seasonal baseline is the median of the same hour over past days. Here we take the 27 days of history, compute the hour-of-day median, and measure the spread of the historical residuals with the MAD. The MAD comes out at 2.0, which implies a standard deviation of $2.0 \times 1.4826 = 2.97$ (1.4826 is $1/0.6745$, the lesson 1 constant turned around), close to the true noise level of 3.

Notice the framing: history is the training data and today is new data, so this is novelty detection. None of the 648 historical residuals exceeds $|M| > 3.5$.

**Animation: The last day, hour by hour**
1. Raw values for the last day (hours 0 to 23). The 118 at 03:00 is lower than every afternoon value, so it looks ordinary globally.
2. Baseline: the median of the same hour over the previous 27 days. At 03:00 normal is 60; at 14:00 it is 139.
3. Residual = raw minus baseline. The daily wave is gone; what remains is noise of a few units, plus 58 at 03:00 and 43 at 14:00.
4. Modified z of the residual, using the historical median (0) and MAD (2.0): 19.6 and 14.5. Only those two hours exceed 3.5; the largest normal hour scores 2.4.

Real series also drift: traffic grows month over month, and seasonality may have several periods (daily and weekly). The standard tool is **STL** (Seasonal-Trend decomposition using LOESS, Cleveland et al. 1990), which splits a series into trend, seasonal and remainder components. LOESS is local regression: to smooth at each time it fits a line or low-degree polynomial to the nearby points, weighting closer points more. statsmodels exposes it as `STL(endog, period=..., robust=True)`, where `robust=True` uses weights that downweight outliers. You then score the remainder exactly as above. For several periods at once, such as daily and weekly cycles in real traffic, statsmodels has [MSTL](https://www.statsmodels.org/stable/generated/statsmodels.tsa.seasonal.MSTL.html), STL for multiple seasonalities (`MSTL(endog, periods=(24, 168))`). The optional *Time-series forecasting* course (lesson 2) walks through a full decomposition; here we only look at what the remainder does to our two anomalies.

**Animation: Residual at three hours of the last day, three baselines**
1. Residuals from the same-hour median of the 27 earlier days: 58 and 43 for the two anomalies, 6 for the normal hour after the spike. The baseline never saw today.
2. STL with period 24 and robust=True, fitted on all 28 days. The anomalies get weight 0 and keep remainders of 49.6 and 39.5. But 15:00 gets 12.2: its seasonal estimate sagged from 40.4 to 30.9 over the last eight days, an artifact near the end of the series.
3. STL without robust weights lets the seasonal component absorb the anomaly: at 03:00 on the last day it rises from about -42 to -2.9, so the remainder shrinks from 58 to 17.2. Use robust=True, and prefer a baseline fitted on history.

**ESD** stands for extreme studentized deviate: the z-score of the most extreme point. *Studentized* means divided by a standard deviation estimated from the sample, a name that honors William Gosset, who published as Student. Twitter's **Seasonal Hybrid ESD** (S-H-ESD), described by Hochenbaum, Vallis and Kejariwal (2017) and released as the open-source AnomalyDetection package, combines these pieces:

1. Extract the seasonal component $S_X$ with STL.
2. Compute the residual $R_X = X - S_X - \tilde{X}$, using the series median $\tilde{X}$ in place of STL's trend. The paper found that the STL trend can absorb a run of anomalies and create spurious ones in the residual.
3. Run the generalized ESD test on the residual, with the median and MAD replacing the mean and standard deviation. The plain-ESD version (S-ESD) missed anomalies when a large fraction of the series was anomalous, because they inflated the mean and standard deviation.

**Animation: Seasonal Hybrid ESD pipeline**
1. Start from the raw metric, which mixes a daily pattern, a slowly moving level and noise.
2. STL estimates the seasonal component. The paper's variant takes the series median as the stable level instead of the STL trend.
3. Subtracting both leaves a residual where seasonal and level effects are gone, so contextual anomalies become large values.
4. Generalized ESD with median and MAD repeatedly removes the most extreme residual and tests it, up to an upper bound k on the number of anomalies (k is at most 49 percent of the points).

$$
R_i = \frac{\max_j |x_j - \bar{x}|}{s} \qquad \lambda_i = \frac{(n-i)\, t_{p,\,n-i-1}}{\sqrt{(n-i-1+t_{p,\,n-i-1}^2)(n-i+1)}}
$$
*Generalized ESD (Rosner 1983, as given in the NIST handbook): compute R_1, remove the most extreme point, repeat up to k times (the figure's upper bound); the number of outliers is the largest i with R_i > lambda_i. S-H-ESD swaps in the median and MAD.*

Reading the formula: $R_i$ is the z-score of the most extreme of the points still left at step $i$. $\lambda_i$ is its critical value, set so that if the data were normal with no outliers, the test would wrongly report an outlier with probability about $\alpha$, the significance level you choose (for example 0.05). It uses $t_{p,\,n-i-1}$, the $p$ quantile of Student's t distribution with $n-i-1$ degrees of freedom. Its level is $p = 1 - \alpha/(2(n-i+1))$: alpha is split over the two tails (the 2) and over the $n-i+1$ points still in play, because the test looks at the largest of them. Taking the largest $i$ that passes, rather than stopping at the first test that fails, is what defeats masking: two outliers can hide each other at step 1 and still show up at step 2.

**Predict:** Run generalized ESD with k = 3 and alpha = 0.05 on the 24 residuals of the last day (the residual row of the earlier figure). The first test removes 58. Will the second test statistic R_2, computed after removing it, be smaller or larger than R_1?

*Answer:* **Larger: R_1 = 3.68 but R_2 = 4.37.** The 58 inflated the standard deviation at step 1 (14.26), which made the second anomaly, 43, look milder. Once 58 is gone the standard deviation drops to 9.08 and 43 stands out more. This is masking inside a single test, and it is why the procedure computes all k statistics before deciding.

**Animation: Generalized ESD on the last day's residuals (k = 3)**
1. Step 1 on all 24 residuals: mean 5.58, standard deviation 14.26. The most extreme value is 58 (03:00), R_1 = 3.675.
2. Its critical value uses the t quantile at p = 1 - 0.05 / 48 with 22 degrees of freedom: t = 3.488, so lambda_1 = 2.802. R_1 > lambda_1.
3. Step 2 without the 58: mean 3.30, standard deviation 9.08. The spike residual 43 (14:00) gives R_2 = 4.373 against lambda_2 = 2.780.
4. Step 3: mean 1.50, standard deviation 2.81. The most extreme left is 7 (16:00): R_3 = 1.959, below lambda_3 = 2.758.
5. The answer is the largest i with R_i > lambda_i: i = 2, so exactly the two injected anomalies. This is the plain test from the NIST handbook; S-H-ESD would use the median and MAD in place of m and s.

> **warn:** Anomalies in the history contaminate the baseline. If last Tuesday's outage is in the training window, a mean-based baseline and standard deviation absorb it and become blind to the next one. That is why both the toy baseline here and S-H-ESD use medians and MAD: one bad day out of 27 does not move a same-hour median.

**Odd shapes, not odd values.** Everything here scores single points. A stretch of a series can be anomalous even when each value in it is normal, such as one heartbeat with the wrong shape. The standard tool for these subsequence anomalies is the **matrix profile** (Yeh et al., [Matrix Profile I](https://www.cs.ucr.edu/~eamonn/PID4481997_extend_Matrix%20Profile_I.pdf), ICDM 2016): for every subsequence of length m, the z-normalized Euclidean distance to its nearest neighbor elsewhere in the series, ignoring the trivial matches that overlap it. Its highest point is the **discord**, the subsequence farthest from its nearest neighbor; the paper's example peaks at a premature ventricular contraction in an ECG. Their STAMP algorithm computes it, and STOMP ([Matrix Profile II](https://www.cs.ucr.edu/~eamonn/STOMP_GPU_final_submission_camera_ready.pdf), Zhu et al.) does it exactly in O(n²) time.

> **key:** For time series, first remove what is predictable (seasonality and level), then apply a robust score to the residual. The detector is only as good as the baseline: a residual is anomalous relative to a model of normal for that moment.

**Quiz:** A dashboard alerts when a metric exceeds its 30-day 99th percentile. It never fires on a night-time surge that doubles normal night traffic. What is the best fix?
A. Lower the threshold to the 95th percentile
B. Compare each value with a seasonal baseline for the same hour (or an STL fit) and alert on large robust residuals
C. Switch to a mean and 3 standard deviation threshold over the same 30 days
D. Apply Isolation Forest to the raw values

*Answer:* B. Compare each value with a seasonal baseline for the same hour (or an STL fit) and alert on large robust residuals. The surge is a contextual anomaly: twice night traffic is still below daytime levels, so any global threshold misses it. Lowering the threshold creates daytime false alarms. Subtracting the expected value for that hour exposes it.

**Quiz:** Generalized ESD with k = 5 gives R_1 < lambda_1, R_2 < lambda_2, R_3 > lambda_3, R_4 < lambda_4, R_5 < lambda_5. How many outliers does it report?
A. 3, because the largest i with R_i > lambda_i is 3
B. 0, because the first test already failed
C. 1, because only one test passed
D. 5, because k = 5 was the upper bound

*Answer:* A. 3, because the largest i with R_i > lambda_i is 3. The rule takes the largest i whose statistic exceeds its critical value, and declares the i most extreme points outliers. Stopping at the first failure would let a group of outliers mask one another, which is the failure the generalized test is designed to avoid.

## Lesson 7: Shifts and drift: CUSUM and detection delay

So far every anomaly has been a single odd point, possibly odd only for its time of day (a **contextual** anomaly, lesson 6). Production metrics more often go wrong by **shifting**: a deploy adds 15 ms to every request, a disk starts failing and latency creeps up. No single reading is extreme, but the level has moved. A moment where the distribution changes is a **change point**; a run of readings that is abnormal only as a group is a **collective** anomaly.

A tiny example: median request latency per minute, normally 200 ms with a standard deviation of 10 ms (simulated, seed 0). From minute 16 a deploy adds 15 ms, a shift of 1.5 standard deviations. In this draw none of the 15 shifted readings exceeds the 3-sigma line at 230 ms; the largest is 229.

**Predict:** A 3-sigma rule checks each reading on its own (in quality control this is a Shewhart chart). Against a 1.5-sigma upward shift, roughly how many readings does it need on average before it fires once?

*Answer:* **About 15.** The NIST/SEMATECH e-Handbook's run-length table gives 14.97 readings for a 1.5-sigma shift, and 44.0 for a 1-sigma shift. Each reading only has a small chance of crossing 3 sigma, and the rule forgets everything between readings.

The same table gives 371 readings between false alarms when nothing is wrong. A detector built for shifts should keep that false-alarm spacing while firing much sooner after a real change.

**CUSUM** (cumulative sum) charts keep a running total of evidence instead. The NIST handbook gives the tabular form: with in-control mean $\mu_0$, add each reading's excess over $\mu_0 + k$ to a sum that cannot go below zero, and raise an alarm when the sum passes a decision limit $h$. A mirror-image sum watches for downward shifts.

$$
S^{hi}_i = \max\left(0,\; S^{hi}_{i-1} + x_i - \mu_0 - k\right) \qquad S^{lo}_i = \max\left(0,\; S^{lo}_{i-1} + \mu_0 - k - x_i\right)
$$
*Both sums start at 0; the process is out of control when either exceeds h. The NIST rule of thumb (from Montgomery): k is half the shift you want to detect and h is about 4 or 5, both in standard deviations.*

Why subtract $k$? While the process is in control, a reading exceeds $\mu_0$ as often as it falls short, so after subtracting $k$ each step adds a little negative evidence on average, and the $\max(0, \cdot)$ keeps the sum pinned near zero. After an upward shift of $\delta$ standard deviations each step adds about $\delta - k$ on average, so the sum climbs steadily until it passes $h$. Clamping at zero means old evidence of normality cannot cancel new evidence of a shift.

For our latency metric, designed to catch a 1-sigma shift: $\mu_0 = 200$, $k = 0.5\sigma = 5$ ms and $h = 4\sigma = 40$ ms.

**Animation: Two-sided CUSUM on minutes 7 to 30 (shift starts at minute 16)**
1. The readings. From minute 16 (marked) the mean is 215 instead of 200, yet the values look like ordinary noise: nothing reaches 230.
2. Before the shift, S hi rises on a few high readings (8 and 12 at minutes 7 and 8) and falls back to 0. Each step adds x - 200 - 5.
3. After the shift it climbs: 3, 8, 15, 29, then 49 at minute 20, above h = 40. Alarm. The detection delay is 5 readings after the change began, close to the 4.75 average for this design.
4. S lo, watching for a drop, wandered up to 28 at minute 15 on a run of low readings (177, 198, 188) and reset to 0 once the shift arrived. It stayed below 40, so there was no false alarm.
5. Without a reset the alarm never clears: S hi reaches 150 by minute 30. After a confirmed change, restart the sums and re-estimate the baseline, or accept the new level as normal.

One draw proves little, so the design is judged by its **average run length** (ARL): the mean number of readings until an alarm. With no shift, a long ARL means rare false alarms; after a shift, a short ARL means quick detection. The NIST handbook tabulates CUSUM ARLs for $k = 0.5$ (a simulation of the upper sum alone reproduces them):

- $h = 4$: 336 readings between false alarms, 8.38 to detect a 1-sigma shift, 4.75 for 1.5 sigma.
- $h = 5$: 930, 10.4 and 5.75.
- 3-sigma Shewhart rule: 371, 44.0 and 14.97.

A Monte Carlo check of 20,000 simulated runs per cell (code below) gives 336.6, 8.37 and 4.75 for $h = 4$ and 934, 10.36 and 5.75 for $h = 5$. Raising $h$ buys fewer false alarms with a slightly longer delay; that is the whole design trade-off. The two-sided chart of our example runs two sums, so it alarms falsely about twice as often: about 168 readings at $h = 4$ and 469 at $h = 5$ in simulation, against 371 for the two-sided 3-sigma rule.

**Animation: Average run length: CUSUM (k = 0.5) against a 3-sigma rule**
1. No shift: readings between false alarms. NIST's table gives one sum (336 at h = 4, 930 at h = 5) against the two-sided 3-sigma rule (371). Our two-sided chart runs two sums and alarms about twice as often: about 168 and 469.
2. 1-sigma shift: readings until detection. CUSUM needs 8.38 (h = 4) or 10.4 (h = 5), with one sum or two; the 3-sigma rule needs 44.0. Two-sided h = 5 is both quieter than the 3-sigma rule (469 against 371) and four times faster.
3. 1.5-sigma shift, as in our latency example: 4.75 and 5.75 readings against 14.97. NIST notes CUSUM beats Shewhart charts for shifts of 2 sigma or less.

```
import numpy as np

def cusum(x, mu0, sigma, k=0.5, h=4.0):
    """Two-sided tabular CUSUM in sigma units; returns alarm indices."""
    hi = lo = 0.0
    alarms = []
    for i, v in enumerate(x):
        z = (v - mu0) / sigma
        hi = max(0.0, hi + z - k)
        lo = max(0.0, lo - z - k)
        if hi > h or lo > h:
            alarms.append(i)
            hi = lo = 0.0          # restart after an alarm
    return alarms

def arl(shift, h, k=0.5, runs=20000, seed=0):
    """One-sided ARL by simulation, all runs advanced together."""
    rng = np.random.default_rng(seed)
    S, t = np.zeros(runs), np.zeros(runs)
    alive, step = np.ones(runs, bool), 0
    while alive.any():
        step += 1
        S[alive] = np.maximum(0, S[alive] + rng.normal(shift, 1, alive.sum()) - k)
        fired = alive & (S > h)
        t[fired] = step
        alive &= ~fired
    return t.mean()

print(arl(0, 4), arl(1, 4), arl(1.5, 4))   # 336.6 8.37 4.75
```
*The detector and the run-length simulation. The tables assume independent, normally distributed readings with known mean and standard deviation.*

CUSUM is not the only chart for small shifts. An **EWMA** chart (exponentially weighted moving average) smooths the readings, giving geometrically less weight to older ones, and alarms when the average leaves its control limits; the *Streaming sensor pipelines* course (lesson 6; not a prerequisite of this one) builds the EWMA and Welford running statistics, so here is only the contrast. EWMA smooths, CUSUM accumulates. On our latency data an EWMA with weight 0.2 and NIST's 3-sigma limits (210 ms here) first crosses at minute 21 (210.1 ms), one reading after the CUSUM alarm.

Running a change detector on real metrics takes some hygiene:

- **Estimate $\mu_0$ and $\sigma$ from clean history.** The NIST handbook calls this Phase 1 work: the baseline must represent the process in control.
- **Restart after an alarm.** Reset the sums, and once a change is confirmed as intended (a deploy that really costs 15 ms), re-estimate $\mu_0$. Otherwise the detector alarms forever.
- **Silence known causes.** A planned deploy or a load test is a change you already know about; suppressing alerts during it avoids paging for it.
- **Persistence rules** (alarm only after several consecutive violations) trade delay for fewer false alarms, the same trade-off as raising $h$.

For service-level objectives, burn-rate alerts are the standard tool; see lesson 9 of the optional *Observability: metrics, traces, dashboards and SLOs* course.

Learned detectors face a slower version of the same problem, **concept drift**: what is normal moves (traffic grows, a new feature changes request mix), and a model trained on last quarter's data starts flagging the new normal. The usual answer is to retrain on a sliding window of recent data. But a window that contains an undetected incident teaches the model the incident is normal, the contamination problem of lesson 6 again, so retrain on windows you have checked. The Numenta Anomaly Benchmark (Lavin and Ahmad, 2015), built for streaming detectors, rewards exactly these properties: detect anomalies as early as possible, raise no false alarms, and adapt automatically to changing statistics.

> **warn:** Run-length tables assume independent, normal readings with a known mean and spread. Minute-level metrics are often autocorrelated and heavy-tailed, so measure the false-alarm rate of your chosen k and h on your own clean history before trusting the table's 336 or 930 (about 168 or 469 for a two-sided chart like ours).

> **key:** Per-point thresholds catch spikes; shifts need accumulated evidence. CUSUM adds each reading's excess over mu0 + k and alarms when the sum passes h. Choose k as half the shift you care about and h for the false-alarm spacing you can tolerate, and read the cost of that choice as detection delay.

**Quiz:** You want CUSUM to catch a 2-sigma increase in error rate as quickly as possible while keeping false alarms rare. Following the NIST rule of thumb, how should you set k and h (in sigma units)?
A. k = 2 and h = 1, so that any reading above mu0 + 2 sigma alarms at once
B. k = 0.5 and h = 10, the defaults for every shift size
C. k = 1 (half the shift) and h around 4 or 5
D. k = 0 and h = 2, so that no evidence is thrown away

*Answer:* C. k = 1 (half the shift) and h around 4 or 5. k is set to half the shift to detect, so in-control readings drift the sum down while shifted readings push it up by about 1 sigma per step. h of 4 or 5 sigma keeps false alarms rare. k = 0 would let in-control noise accumulate and alarm constantly.

**Quiz:** A CUSUM on checkout latency alarmed after a deploy that the team accepted as a permanent 15 ms cost. Two days later it is still alarming every minute. Why?
A. CUSUM cannot detect shifts that last longer than a day
B. The baseline mu0 still describes the old level, so every reading adds evidence of a shift that has already happened; reset the sums and re-estimate mu0
C. The decision limit h was too large
D. The readings became autocorrelated, which turns CUSUM into an EWMA

*Answer:* B. The baseline mu0 still describes the old level, so every reading adds evidence of a shift that has already happened; reset the sums and re-estimate mu0. CUSUM measures evidence against mu0. After an accepted change the old mu0 is wrong, so S keeps growing (in the lesson's example it reached 150 by minute 30). Restart after the alarm and re-baseline on data from the new level.

## Lesson 8: Evaluating detectors when 1 percent of points are anomalies

Suppose you do have labels for a test set. How do you tell whether a detector is good? Anomaly data is extremely imbalanced, and that changes which metrics are honest.

The evaluation set: 1000 points generated with a fixed seed. 600 come from a dense Gaussian cluster, 390 from a sparse one, and 10 anomalies (1 percent) are scattered uniformly away from both. We score it with Isolation Forest (scikit-learn defaults, `random_state=0`), LOF (`n_neighbors=20`), and a naive baseline: Euclidean distance from the overall mean.

Lesson 10 of the ML fundamentals prerequisite built both threshold-sweeping curves; here is what each measures for a detector:

- **ROC curve**: true positive rate, also called recall (fraction of the 10 anomalies flagged), against false positive rate (fraction of the 990 normal points flagged). ROC-AUC, the area under that curve, is the probability that a random anomaly scores higher than a random normal point.
- **Precision-recall (PR) curve**: precision (fraction of flagged points that are anomalies) against recall. **Average precision** (AP) summarizes it.

And the operational one: **precision@k**, the fraction of anomalies among the top $k$ scores, which matches how teams work: an analyst can review $k$ alerts per day.

**Predict:** Isolation Forest gets ROC-AUC = 0.988 on this set, which sounds nearly perfect. If an analyst reviews its top 20 points, how many of them are real anomalies?

*Answer:* **8 of 20 (precision@20 = 0.40).** The anomalies sit at ranks 1 to 7, 13, 37 and 95. The top 7 are perfect, then the detector mixes in normal points.

ROC-AUC stays high because the false positive rate divides by 990 normal points: even when the 10th anomaly is found at rank 95, only 85 normal points (8.6 percent) rank above it. Precision divides by what you flagged, and with 1 percent anomalies, a small false positive rate still means most flags are false.

**Animation: Isolation Forest's top 20, rank by rank**
1. A marks an anomaly, a dot a normal point. Ranks 1 to 7 are all anomalies: precision@5 = 1.0.
2. At k = 10, 7 hits: precision@10 = 0.70, recall@10 = 0.70.
3. At k = 20, 8 hits: precision@20 = 0.40, recall 0.80. The 9th and 10th anomalies only appear at ranks 37 and 95.

Why precision collapses is plain arithmetic. With anomaly rate $\pi$, a detector's precision follows from its two rates, TPR (the recall) and FPR. Out of $N$ points, $\pi N$ are anomalies and the detector flags $\text{TPR}\cdot\pi N$ of them; $(1-\pi)N$ are normal and it wrongly flags $\text{FPR}\cdot(1-\pi)N$. Precision is true flags over all flags, and $N$ cancels:

$$
\text{precision} = \frac{\text{TPR}\cdot\pi}{\text{TPR}\cdot\pi + \text{FPR}\cdot(1-\pi)}
$$
*Expected precision from the rates; ROC space never sees pi, which is why the same ROC point can mean very different precision.*

**Animation: Precision as a function of false positive rate**
1. At pi = 1 percent and recall 0.9, a 1 percent false positive rate already halves precision to 0.48, and 5 percent drops it to 0.15. On a ROC plot all of these sit near the top-left corner.
2. With balanced classes (pi = 50 percent) the same rates keep precision at 0.9 or higher. ROC curves look the same in both cases; PR curves do not.
3. At pi = 0.1 percent (fraud-like rates), precision at a 1 percent false positive rate is 0.08: about 11 false alarms per true one.

Davis and Goadrich (ICML 2006, the International Conference on Machine Learning) proved that one curve dominates another, meaning it lies on or above it everywhere, in ROC space if and only if it dominates in PR space, yet an algorithm that optimizes the area under the ROC curve is not guaranteed to optimize the area under the PR curve. They also showed that linearly interpolating between PR points is incorrect. scikit-learn's `average_precision_score` therefore uses the step-wise sum below rather than the trapezoidal rule (joining the points with straight lines and adding up the areas under them), which its documentation notes can be too optimistic.

$$
\text{AP} = \sum_n (R_n - R_{n-1})\, P_n
$$
*Average precision as scikit-learn computes it, where R_n and P_n are the recall and precision at the n-th threshold: each anomaly found adds 1/10 recall, weighted by the precision at that rank.*

For Isolation Forest: the first 7 anomalies come at precision 1.0, the 8th at rank 13 (precision 8/13 = 0.615), the 9th at rank 37 (0.243), and the 10th at rank 95 (0.105). So $\text{AP} = 0.1 \times (7 + 0.615 + 0.243 + 0.105) = 0.796$.

A random scorer's AP is close to the anomaly rate: with 10 anomalies among 1000 points it averages about 0.016 (our one draw got 0.015), while its ROC-AUC is about 0.5. That gap in baselines is why AP is the more readable number under heavy imbalance: 0.8 against a floor of about 0.016.

**Animation: ROC-AUC versus average precision on the same scores**
1. ROC-AUC: LOF 0.999, Isolation Forest 0.988, distance from the mean 0.734, random 0.509. Both real detectors look almost perfect.
2. Average precision: LOF 0.924, Isolation Forest 0.796, distance from the mean 0.278, random 0.015. The gap between the two detectors is now visible, and the naive baseline is clearly poor.

Thresholds deserve the same care. On this set, Isolation Forest with `contamination="auto"` (score above 0.5) flags **241** points to catch all 10 anomalies, because the sparse cluster scores high. LOF's default cutoff (LOF above 1.5) flags 39. Setting `contamination=0.01` simply moves the threshold so that exactly 1 percent of the training points (10) are flagged; 7 of those 10 are real.

scikit-learn documents `contamination` as the expected proportion of outliers, used only to place the threshold. It does not change the scores or the ranking, so ranking metrics like AP and precision@k are unaffected by it.

Ranking metrics do not choose the threshold for you. A principled way needs **clean validation data**: normal points the detector never trained on. Our 1000-point set has no such split, so take the 8-sensor set and its autoencoder from lesson 5, which has 1000 clean validation readings.

To target a false-alarm rate $\alpha$, set the threshold at the $1 - \alpha$ quantile of the validation scores. For $\alpha = 1$ percent the threshold is 0.0194; on the test set it flags 24 readings, 9 of the 10 anomalies and 15 of 990 normal ones (1.5 percent). For $\alpha = 0.1$ percent the threshold is 0.0242 and it flags 13: 8 anomalies and 5 normal readings, 0.5 percent, five times the target. A 1-in-1000 quantile of 1000 scores rests on the largest one or two of them, so it is noisy.

$$
p(x) = \frac{1 + \#\{\,i \in \text{cal} : s_i \ge s(x)\,\}}{n + 1}
$$
*Conformal p-value for a new point x: one plus the number of the n calibration (clean validation) scores at least as high as its score, over n + 1. If x is normal and exchangeable with the calibration points (drawn the same way, order irrelevant), P(p <= alpha) <= alpha.*

The same idea gives each point a calibrated number instead of a raw score: rank its score among the held-out normal scores. That is a **conformal p-value**, the tool Bates, Candès, Lei, Romano and Sesia analyse for outlier testing. Flagging $p \le \alpha$ keeps the false-alarm probability at most $\alpha$, and p-values from different detectors share one scale.

With 1000 calibration scores the smallest possible p-value is $1/1001 \approx 0.001$. Eight of the 10 anomalies get exactly that, the other two 0.005 and 0.032. Flagging $p \le 0.01$ gives 22 alerts: 9 anomalies and 13 normal readings (1.3 percent). Bates et al. stress that the guarantee holds on average over calibration sets; a particular unlucky set can be off, which is what the 0.1 percent threshold above showed.

> **warn:** Do not report accuracy for anomaly detection: labeling everything normal scores 99 percent accuracy here. Be wary of ROC-AUC alone too. Report AP or a PR curve, plus precision@k at the review budget you actually have.

In practice:

- **Labels are scarce and biased.** Labeled anomalies are often the ones an older system already caught. Keep a held-out, time-ordered test period and expect new anomaly types later.
- **Pick k from capacity.** If on-call can investigate 20 alerts a day, precision@20 and recall@20 are the numbers that matter.
- **Compare to a dumb baseline.** Distance from the mean, or a seasonal residual for time series, is cheap; a complex detector has to beat it on AP.

> **key:** Under heavy imbalance, judge detectors by ranking quality where you will act: AP and the PR curve for the whole ranking, precision@k for the review budget. ROC-AUC hides false alarms because it divides them by the huge number of normal points.

**Quiz:** Detector A has ROC-AUC 0.97 and AP 0.30. Detector B has ROC-AUC 0.94 and AP 0.55 on the same 0.5 percent anomaly test set. Your team can review the top 50 alerts per day. Which should you prefer, and why?
A. A, because ROC-AUC is threshold-free and therefore more reliable
B. Neither, because both ROC-AUCs are above 0.9 so they are equivalent
C. A, because AP is undefined when anomalies are below 1 percent
D. B, probably: its higher AP means anomalies are concentrated at the top of the ranking, which is what a fixed review budget sees; confirm with precision@50

*Answer:* D. B, probably: its higher AP means anomalies are concentrated at the top of the ranking, which is what a fixed review budget sees; confirm with precision@50. ROC-AUC rewards ranking anomalies above the bulk of normal points anywhere in the list. AP weights precision where anomalies are found, so it tracks the top of the ranking. With a review budget, the top is all that matters, so check precision@50 directly.

**Quiz:** You change IsolationForest(contamination="auto") to contamination=0.01 and retrain with the same random_state. What happens to average precision on the test set?
A. It stays the same, because contamination only moves the label threshold and does not change score_samples
B. It rises, because the model now knows the true anomaly rate
C. It falls, because fewer points are flagged
D. It becomes equal to precision@10

*Answer:* A. It stays the same, because contamination only moves the label threshold and does not change score_samples. contamination sets offset_, which only shifts decision_function and predict. score_samples, and therefore any ranking metric computed from it, is unchanged. Only threshold-based metrics like the precision of the predicted labels change.

**Quiz:** On-call allows at most 1 false page per 10,000 normal events. You have 2,000 clean validation scores and plan to page when a conformal p-value is at most 0.0001. What goes wrong?
A. Nothing; conformal p-values are exact for any alpha
B. Every event gets paged, because p-values below 0.5 indicate anomalies
C. No event can ever be paged: the smallest possible p-value is 1/2001, about 0.0005, so you need far more clean validation data
D. The threshold should be the 0.0001 quantile of the validation scores instead

*Answer:* C. No event can ever be paged: the smallest possible p-value is 1/2001, about 0.0005, so you need far more clean validation data. A conformal p-value is at least 1/(n + 1). With n = 2,000 no score can reach 0.0001, and even quantile thresholds at that level would rest on no data at all. Rare-alarm targets need calibration sets many times larger than one over the target rate.

## Lesson 9: Choosing a detector: scaling, dimensions, benchmarks and events

Start with a mistake that is easy to make. A service logs each request's latency (ms) and response size (bytes). 300 normal requests take about 100 ms (standard deviation 10) and return about 20,000 bytes (standard deviation 4,000); 6 big downloads return 400,000 to 900,000 bytes; and one request is slow: 160 ms, 20,000 bytes (simulated, seed 2).

Run LOF (`n_neighbors=20`) on the raw columns and the slow request ranks **123rd of 307**, with LOF 1.02, a perfectly ordinary value. Distance is measured in raw units, so a 60 ms gap counts the same as a 60-byte gap, which is nothing next to the usual 4,000-byte spread. Every distance-based score (k-nearest neighbors, LOF, a One-class SVM with an RBF kernel) inherits the units of its features. Mahalanobis distance is the exception: its inverse covariance rescales every direction.

**Animation: The slow request under three feature scalings**
1. LOF of the slow request. Raw: 1.02, indistinguishable from normal. After standardizing (mean 0, sd 1 per feature): 7.76. After robust scaling (median 0, IQR 1): 4.28.
2. Its rank by LOF: 123rd raw, 7th after either scaling, right behind the 6 big downloads, which are real oddities too.
3. Isolation Forest (random_state = 0) gives the slow request the same score, 0.756, and the same rank, 4th, in all three versions.

Two lessons from the figure. First, scale features before any distance-based detector. `StandardScaler` divides by the standard deviation, which outliers inflate (the 6 downloads push the byte column's standard deviation to 99,870, while its interquartile range is 5,207). [RobustScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.RobustScaler.html) removes the median and divides by the interquartile range instead, which outliers barely move; here both put the slow request 7th, but on heavier-tailed data the robust version keeps normal variation from being squashed.

Second, Isolation Forest does not care. Each split picks one feature and a value uniformly between that feature's minimum and maximum (lesson 3), and stretching a feature stretches its split values with it, so the trees partition the points identically.

Categorical features need a numeric form too. One-hot encoding (one 0/1 column per category) makes any two different categories exactly $\sqrt{2}$ apart, so a rare country code looks no stranger than a common one. Replacing a category by its frequency in the training data, or scoring how rare a combination of categories is, puts rarity itself into the feature. Whatever you choose, apply the same encoding and scaling, fitted on training data, to every new point.

Dimensions bring a deeper problem. Beyer, Goldstein, Ramakrishnan and Shaft (ICDT 1999) proved that under broad conditions, as the number of dimensions grows, the distance to the farthest data point approaches the distance to the nearest one. If every point is about equally far away, "nearest neighbor" and "local density" lose their meaning.

The figure measures it: 1000 points uniform in a unit cube, 100 random query points, and the median ratio of farthest to nearest distance.

**Animation: Farthest over nearest distance, uniform data**
1. In 2 dimensions the farthest point is about 66 times as far as the nearest. In 10 dimensions only 3.6 times, in 100 dimensions 1.44, in 1000 dimensions 1.12: neighbors stop being near.

Real data are rarely uniform, so the effect is milder when the data have structure, but irrelevant features push toward it: each adds noise to every distance and drowns the few features where an anomaly differs. ADBench (below) corrupted up to half the input features with uniform noise and found unsupervised and semi-supervised detectors losing up to about 10 percent of their ROC-AUC, against at most 5 percent for supervised ones, which can learn to ignore noise. The remedies are the ones this course already has: select features with domain knowledge, compress first with PCA or an autoencoder (lesson 5), or use Isolation Forest, which picks one feature per split.

So which detector is best? **ADBench** (Han, Hu, Huang, Jiang and Zhao, NeurIPS 2022 Datasets and Benchmarks) ran 30 algorithms on 57 datasets, ranking them by ROC-AUC, the metric lesson 8 warned about, so read its ranks as ranking quality over the whole list, not at the top. Its results section reports:

- **No unsupervised method is statistically better than the others** across the 57 datasets; most are connected in its critical difference diagram, a chart that joins methods whose average ranks are not significantly different. Some deep unsupervised methods (DeepSVDD, a neural one-class boundary; DAGMM, an autoencoder with a mixture) did worse than shallow ones.
- **Performance follows the anomaly type.** LOF is statistically best on local anomalies; k-nearest-neighbor distance is statistically best on global ones, and LOF ranks second on *dependency* anomalies, points whose features break the joint structure, like lesson 5's swapped sensors. Isolation Forest, last in lesson 5, ranks among its most competitive unsupervised methods.
- **A few labels help a lot.** With only 1 percent of anomalies labeled, most semi-supervised methods beat the best unsupervised method, while most fully supervised methods need about 10 percent.

A decision guide built from this course's lessons:

- **One feature, or each feature alone:** modified z-score with median and MAD (lesson 1).
- **Correlated features, one normal mode:** Mahalanobis distance with MCD (lesson 2).
- **Global anomalies, many features, mixed scales, large data:** Isolation Forest (lesson 3), but not for broken relations between features (lesson 5).
- **Clusters of different density:** LOF, after scaling (lesson 4).
- **Many features tied by a few drivers:** PCA residual or an autoencoder (lesson 5).
- **Clean training data, flexible boundary:** One-class SVM (lesson 5).
- **Seasonal metrics:** robust residuals from a seasonal baseline (lesson 6).
- **Level shifts and drift:** CUSUM or EWMA charts (lesson 7).

Then validate on a labeled sample from your own data with AP and precision@k (lesson 8).

> **key:** There is no best anomaly detector, only one whose idea of normal matches your data. Pick by the data's shape (one mode or several, correlated features, time), scale features before any distance, and let a small labeled sample, scored with AP, make the final choice.

Time series add one more trap: anomalies there are usually **segments** (an outage lasting 40 minutes), not points. Kim, Choi, Choi, Lee and Yoon (AAAI 2022) examined the protocol most published time-series detectors used, **point adjustment** (PA): if the detector flags any single point inside a labeled anomaly segment, every point of the segment is counted as detected, and the F1 score is computed afterwards (written F1-PA). PA can only raise precision, recall and F1, because it adds true positives without removing false positives.

**Predict:** A test series has 5000 points with three anomaly segments of 100 points each (6 percent anomalous). A scorer outputs uniform random numbers. You pick the threshold that maximizes each metric. What is its best plain F1, and its best F1 after point adjustment?

*Answer:* **Plain F1: 0.113**, reached by flagging everything; no threshold does better than chance. **F1-PA: 0.804**, at a threshold that flags 151 points. With 100 points per segment, a random score almost surely puts at least one high value in each segment, and PA then credits all 300 anomalous points as found.

Kim et al. found the same on real benchmarks: random scores reached F1-PA 0.969 on the SWaT water-treatment dataset, above every published method they listed (the best, GDN, a graph deviation network, had 0.935), while their plain F1 was 0.216.

**Animation: Plain F1, point-adjusted F1 and PA%K on the same series**
1. The random scorer: 0.113 plain, 0.804 after point adjustment. Point adjustment turns noise into an apparently strong detector.
2. A real but weak detector (each anomalous point is shifted by 1.5 sigma, score = value): plain F1 0.435. Point-adjusted F1 1.000, from a threshold that flags only 7 points, a few per segment.
3. PA%K, the fix Kim et al. propose: adjust a segment only if more than K percent of its points were flagged. With K = 20 the random scorer drops to 0.346 and the real detector keeps 0.889.

What to report instead:

- **Point-wise F1 or AP without adjustment**, plus PA%K over a range of K (Kim et al. suggest the area under F1-PA%K as K goes from 0 to 100) if segments matter.
- **Event-level recall and detection delay:** how many incidents were caught, and how many readings after their start. This is what the CUSUM lesson's run lengths measure, and what the Numenta Anomaly Benchmark scores by rewarding early detection.
- **Baselines that should be beaten:** random scores, and, from Kim et al., the input itself used as the score and an untrained model. In their table these simple baselines matched or beat several published methods on plain F1.

> **warn:** Every distance-based score silently inherits your feature units, and every point-adjusted F1 silently inflates. Scale features, or use a scale-free detector, and never compare time-series detectors on F1-PA alone: check that they beat a random scorer under the same protocol.

**Quiz:** A fraud model scores card transactions on amount (USD, 1 to 50,000), merchant distance (km, 0 to 20) and hour of day, with LOF on raw values. Analysts report it only ever flags large purchases. What is the first fix?
A. Scale each feature (standard or robust scaling) before computing LOF, because raw amount dominates every distance
B. Increase n_neighbors to 200 so LOF sees more context
C. Replace LOF with an autoencoder, because LOF cannot handle three features
D. Lower the contamination parameter so fewer large purchases are flagged

*Answer:* A. Scale each feature (standard or robust scaling) before computing LOF, because raw amount dominates every distance. Amount ranges over 50,000 units and distance over 20, so the distance between transactions is almost entirely amount. Scaling puts the features on comparable footing. Changing k or contamination keeps the same distorted distances; contamination only moves the threshold.

**Quiz:** A paper reports F1-PA = 0.95 for a new time-series detector on a dataset with long anomaly segments, and no other metric. What should you ask for first?
A. Its ROC-AUC, because ROC-AUC is unaffected by class imbalance
B. The training time, because point adjustment favors slow models
C. Nothing: an F1 above 0.9 cannot come from a weak detector
D. Plain F1 (or PA%K) and the same metric for a random scorer, because point adjustment can give random scores a near-perfect F1-PA on long segments

*Answer:* D. Plain F1 (or PA%K) and the same metric for a random scorer, because point adjustment can give random scores a near-perfect F1-PA on long segments. Under point adjustment one lucky point per segment counts the whole segment as found, so long segments make high F1-PA cheap. Kim et al. show random scores beating published methods this way. Plain F1 or PA%K, compared with a random baseline under the same protocol, shows whether the detector learned anything.

## Sources

- [NIST/SEMATECH e-Handbook: Detection of Outliers (z-scores, modified z-scores, masking)](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm)
- [NIST/SEMATECH e-Handbook: Generalized ESD Test for Outliers](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h3.htm)
- [Liu, Ting, Zhou: Isolation Forest (ICDM 2008)](https://cs.nju.edu.cn/zhouzh/zhouzh.files/publication/icdm08b.pdf)
- [Breunig, Kriegel, Ng, Sander: LOF: Identifying Density-Based Local Outliers (SIGMOD 2000)](https://cs.fit.edu/~pkc/ml/related/breunig00sigmod.pdf)
- [scikit-learn User Guide: Novelty and Outlier Detection](https://scikit-learn.org/stable/modules/outlier_detection.html)
- [scikit-learn API: IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)
- [scikit-learn API: LocalOutlierFactor](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.LocalOutlierFactor.html)
- [scikit-learn API: OneClassSVM](https://scikit-learn.org/stable/modules/generated/sklearn.svm.OneClassSVM.html)
- [scikit-learn API: average_precision_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html)
- [Davis, Goadrich: The Relationship Between Precision-Recall and ROC Curves (ICML 2006)](https://minds.wisc.edu/items/4288a2d3-d0a2-41cf-a8a1-ced5ab28bcbb)
- [Hochenbaum, Vallis, Kejariwal: Automatic Anomaly Detection in the Cloud Via Statistical Learning (Twitter S-H-ESD)](https://arxiv.org/abs/1704.07706)
- [statsmodels: STL (Season-Trend decomposition using LOESS)](https://www.statsmodels.org/stable/generated/statsmodels.tsa.seasonal.STL.html)
- [scikit-learn API: MinCovDet (FastMCD robust covariance)](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.MinCovDet.html)
- [Hubert, Debruyne, Rousseeuw: Minimum Covariance Determinant and Extensions (2017)](https://arxiv.org/abs/1709.07045)
- [scikit-learn API: PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [Goodfellow, Bengio, Courville: Deep Learning, chapter 14 (Autoencoders)](https://www.deeplearningbook.org/contents/autoencoders.html)
- [NIST/SEMATECH e-Handbook: CUSUM Control Charts](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc323.htm)
- [NIST/SEMATECH e-Handbook: CUSUM Average Run Length](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc3231.htm)
- [NIST/SEMATECH e-Handbook: EWMA Control Charts](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm)
- [Lavin, Ahmad: Evaluating Real-time Anomaly Detection Algorithms, the Numenta Anomaly Benchmark (2015)](https://arxiv.org/abs/1510.03336)
- [Bates, Candès, Lei, Romano, Sesia: Testing for Outliers with Conformal p-values](https://arxiv.org/abs/2104.08279)
- [Beyer, Goldstein, Ramakrishnan, Shaft: When Is Nearest Neighbor Meaningful? (ICDT 1999)](https://minds.wisc.edu/items/4c666f43-b2e4-40d1-bba3-e34072be1576)
- [Han, Hu, Huang, Jiang, Zhao: ADBench: Anomaly Detection Benchmark (NeurIPS 2022)](https://arxiv.org/abs/2206.09426)
- [Kim, Choi, Choi, Lee, Yoon: Towards a Rigorous Evaluation of Time-series Anomaly Detection (AAAI 2022)](https://arxiv.org/abs/2109.05257)
