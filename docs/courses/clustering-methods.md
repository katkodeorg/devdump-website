# Clustering: k-means, DBSCAN and finding failure patterns

k-means and Lloyd, Gaussian mixtures and EM, choosing k, DBSCAN, linkages and dendrograms, HDBSCAN, embeddings, a million log lines turned into named failure patterns, and evaluation.

ML foundations · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/clustering-methods

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Run Lloyd's algorithm by hand, compute k-means++ seeding probabilities, and explain why feature scaling changes the answer
- Fit a Gaussian mixture with EM, read soft responsibilities, and explain k-means as its hard, equal-variance limit
- Choose k with silhouette, VRC, BIC and the gap statistic, and say what each one cannot tell you
- Label core, border and noise points for given eps and minPts, and explain why one bridge point can merge two clusters
- Build single, complete, average and Ward dendrograms and relate single linkage to minimum spanning trees
- Trace HDBSCAN from mutual reachability to the condensed tree, stability, membership strength and GLOSH
- Turn a million log lines into weighted, named clusters with templates, TF-IDF, LSA and k-means or HDBSCAN
- Score clusterings with silhouette, ARI, NMI and stability, avoiding the dropped-noise and stable-but-wrong traps

## Lesson 1: What k-means actually optimises

You have ten incidents from last quarter and no labels. Nobody tagged them with a root cause; you only have numbers you computed from each one. The question is whether they fall into a few recurring patterns, and which incidents belong to the same pattern. That is **clustering**: splitting unlabelled data into groups whose members are more like each other than like the rest.

In the prerequisite course you minimised a loss against known targets. Here there are no targets, so every clustering algorithm has to *define* what a good group is, and different definitions give different answers on the same data. k-means defines it with squared distance to a centre. DBSCAN, short for density-based spatial clustering of applications with noise, defines it with density: a group is a region where points are packed closely, and points in sparse regions belong to no group. Neither definition is right in general.

Our ten incidents, two features each. Feature x is how many services logged errors, feature y is how many minutes passed before the first alert fired. Both are small counts of similar size, which matters more than it looks; the end of this lesson changes the unit of y and watches the answer move.

- p1 (1,1), p2 (2,1), p3 (1,2), p4 (2,2)
- p5 (6,1), p6 (7,1), p7 (6,2), p8 (7,3)
- p9 (4,2), p10 (4,6)

Real feature vectors are much longer. Ten points in two dimensions are enough to check every number in this course by hand, and every number below was computed from exactly these coordinates.

**Animation: Ten unlabelled incidents, x to the right and y upward**
1. The raw data. Two tight groups of four, one point in the gap between them (p9) and one point far above everything (p10).
2. What most people say by eye: two clusters, plus two points that do not clearly belong to either. Note that k-means has no way to say that.
3. The best possible k-means answer for k = 2, found by brute force over all 511 two-way splits (2 to the 9, minus 1): inertia 28.8333. p9 and p10 are pulled into the right cluster.
4. The best k = 3 answer: inertia 10.8. Now p10 gets its own cluster of one, and p9 still sits with the right group.

k-means takes the number of clusters k as input, and the name says the rest: k groups, each represented by a mean. That mean is a single point per cluster, called its **centroid**, and k-means scores a set of centroids by the total squared distance from every data point to its nearest centroid. scikit-learn calls that total the **inertia**; the clustering literature also calls it the within-cluster sum of squares, the sum of squared errors (SSE) or the potential. "Potential" is the word used by David Arthur and Sergei Vassilvitskii in their 2007 k-means++ paper, which lesson 2 returns to.

$$
\phi(C) = \sum_{x \in X} \min_{c \in C} \lVert x - c \rVert^2
$$
*The k-means objective, as stated by Arthur and Vassilvitskii: choose k centres C to minimise the sum over all n points of the squared distance to the closest centre.*

Finding the exact minimum is NP-hard, even for two clusters once the number of features can grow. The algorithm everyone actually runs is a local search with two steps, usually credited to Stuart Lloyd's 1982 paper on least squares quantisation in PCM, first written as a Bell Labs report in 1957. PCM is pulse-code modulation, the standard way to digitise a signal: sample it and round each sample to one of a fixed set of levels. Lloyd asked where to put those levels so the squared rounding error is smallest, which is k-means in one dimension. The two steps:

1. **Assign**: put every point in the cluster of its nearest centroid.
2. **Update**: move every centroid to the mean of the points now assigned to it.

Repeat until the assignments stop changing. Erich Schubert, a clustering researcher whose paper on the elbow criterion we use in lesson 4, notes that because the least squares objective is so natural, this alternating scheme was probably invented several times independently. scikit-learn still calls it by its name: the default of `KMeans` is `algorithm="lloyd"`.

> **key:** Inertia is the *entire* definition of a good clustering in k-means. Anything you believe about your clusters that inertia does not measure, such as "this point is an outlier" or "this group is a long thin chain", k-means cannot express.

Three consequences follow from the objective alone, before any algorithm runs.

- **Every cluster is convex.** Points go to the nearest centroid, so the clusters are the cells of a Voronoi diagram of the centroids: one region per centroid, holding the points closest to it. A region like that is convex, meaning the straight line between any two of its points never leaves it. The DBSCAN paper makes exactly this complaint about partitioning methods: "the shape of all clusters found by a partitioning algorithm is convex which is very restrictive".

- **Clusters are assumed to be round and equally spread.** The scikit-learn user guide says k-means "clusters data by trying to separate samples in n groups of equal variance" and that "inertia makes the assumption that clusters are convex and isotropic", so it "responds poorly to elongated clusters, or manifolds with irregular shapes". Isotropic means equally spread in every direction, like a round blob rather than a cigar. A manifold here is a curved shape the data lies along, such as a ring or a spiral.
- **There is no noise label.** Every point, however weird, is assigned to some cluster and drags that centroid toward itself.

Schubert explains the round-cluster bias precisely. A Gaussian mixture models the data as drawn from k bell-shaped (normal) distributions, each with its own centre and its own width and shape, and gives every point a probability of belonging to each one, a soft assignment. k-means is the limit case of a Gaussian mixture in which all clusters have an identical, spherical shape and assignments are hard: each point belongs fully to exactly one cluster. That identical shape is "simply a consequence of the sum of squared errors not including any weights depending on the cluster or axis". There is no per-cluster width in the formula, so there is nothing to make one cluster wide and another narrow. Lesson 3 builds that mixture and takes the limit step by step.

**Predict:** Compare two splits of our ten points. Split D is the one a density method will produce later: {p1 ... p9} together and {p10} alone. Split K is {p1,p2,p3,p4} and {p5 ... p10}. Which has the lower inertia, and by how much?

*Answer:* **Split K, by almost a factor of two.** Computed from the coordinates:

- Split D: centroids (4, 1.6667) and (4, 6). Inertia **56.0**.
- Split K: centroids (1.5, 1.5) and (5.6667, 2.5). Inertia **28.8333**.

So inertia does not merely fail to find the density answer, it actively prefers cutting the nine-point elongated group in half over keeping it whole and isolating the far point. If what you want is "one group plus one outlier", you are asking k-means for something its objective scores as bad.

**Predict:** Keep the same ten incidents, but record y, the time to the first alert, in seconds instead of minutes: every y is multiplied by 60, so p1 becomes (1, 60) and p10 becomes (4, 360). Nothing about the incidents changed. What is the best k = 2 split now?

*Answer:* **{p1 ... p9} against {p10} alone, inertia 14452** (brute force over all 511 splits, in seconds squared).

In seconds, p9 and p10 are 240 apart, while p1 and p5, which sit in different groups, are only 5 apart. Every distance is now almost entirely y, so k-means sees one long cloud of nine low points and one high point, and cutting off p10 is by far the cheapest split. Feature x, the number of services, has effectively been deleted. The best k = 3 split, {p1, p2, p5, p6}, {p3, p4, p7, p8, p9} and {p10}, even slices the data into horizontal bands.

The prerequisite course standardised features to make gradient descent converge faster. Here the same step decides *what the answer is*. A standard scaler subtracts each feature's mean and divides by its standard deviation, $z = (x - u)/s$; scikit-learn's `StandardScaler` uses the biased standard deviation, `numpy.std(x, ddof=0)`.

With y in seconds, x has mean 4 and standard deviation 2.28, and y has mean 126 s and standard deviation 86.74 s. After scaling, the best k = 2 split is {p1 ... p4} against {p5 ... p10} again (inertia 10.84 in standard units), and the best k = 3 split is the original one with p10 alone. You get the same standardised data whether y was recorded in minutes or in seconds, which is the point: the unit stops mattering.

> **warn:** Scaling is a modelling choice, not a cleanup step. Standardising says "one standard deviation of every feature counts the same", which silently gives a noisy, unimportant feature as much say as a crucial one. Decide how much each feature should weigh, then scale to match. k-means, DBSCAN's eps and every method in this course measure distance, and none of them is scale free.

**Quiz:** Your ten incidents really contain one broad recurring failure (eight incidents, spread out) and one tight recurring failure (two incidents, close together). You run k-means with k = 2. What is the most likely outcome?
A. k-means recovers the two groups, because inertia rewards keeping similar points together
B. k-means splits the broad group in two and merges the tight pair into one of the halves, because that lowers the total squared distance
C. k-means refuses to converge, because the clusters have different variances
D. k-means puts the tight pair in their own cluster and marks the broad group as noise

*Answer:* B. k-means splits the broad group in two and merges the tight pair into one of the halves, because that lowers the total squared distance. Inertia has no per-cluster width, so a wide cluster contributes a lot of squared distance. Splitting it buys a big reduction, while separating two nearby points buys almost nothing. This is the "equal variance" assumption in the scikit-learn user guide, and the reason k-means tends to split large clusters and absorb small ones. Noise is not an option: k-means has no noise label.

**Quiz:** Which statement about the k-means objective is true before any algorithm is chosen?
A. Inertia is normalised, so a value of 0.3 means a good clustering
B. Inertia can only be computed if you know the true labels
C. Clusters are Voronoi cells of the centroids, so each one is convex
D. Inertia increases with k, which is why you stop adding clusters

*Answer:* C. Clusters are Voronoi cells of the centroids, so each one is convex. Assignment to the nearest centroid is exactly a Voronoi partition, so k-means clusters are convex; non-convex shapes are out of reach whatever the algorithm. Inertia is not normalised (the user guide: "we just know that lower values are better and zero is optimal"), it needs no labels, and it decreases as k grows.

## Lesson 2: Lloyd's algorithm by hand, and why the seeds decide

Let us run the two steps on all ten points with k = 2. The seeds are two data points chosen at random, which is what `init="random"` does in scikit-learn: pick k rows of the data. Say the coin picks p1 (1,1) and p2 (2,1), both inside the left group. Ties in the assignment step may be broken any way you like as long as you are consistent; here a tie goes to cluster A.

The figure shows, for each of the ten points, its distance to centre A, its distance to centre B and the cluster it ends up in. Watch the two centres move and the distances change under them.

**Animation: Lloyd's algorithm, k = 2, seeded with p1 and p2**
1. Seeds: centre A = p1 = (1,1), centre B = p2 = (2,1). The two distance rows are computed from those centres; nothing is assigned yet.
2. Assignment 1: each point takes the smaller of its two distances. Only p1 and p3 are closer to A. Inertia with these centres is 123.0.
3. Update 1: A moves to the mean of {p1,p3} = (1, 1.5), B moves to the mean of the other eight = (4.75, 2.25). Both distance rows change and inertia drops to 49.5.
4. Assignment 2: p2 and p4 flip to A, because A is now at (1, 1.5) in the middle of the left group. Inertia with the old centres is 35.25.
5. Update 2: A = (1.5, 1.5), B = (5.6667, 2.5). Inertia 28.8333, which brute force confirms is the global optimum for k = 2 on this data.
6. Assignment 3 changes nothing, so the algorithm stops after three assignment steps. p9 is 2.55 from A and 1.74 from B: it joins B without being close to it.

**Animation: Inertia after every step of that run**
1. After the first assignment, with the seed centres still in place, inertia is 123.0.
2. Moving each centre to the mean of its own points cuts inertia to 49.5 without moving a single point between clusters.
3. Re-assigning p2 and p4 to the nearer centre cuts it to 35.25. Only two points changed hands.
4. The second centre move reaches 28.8333 and the next assignment changes nothing. Both steps decrease inertia, never increase it.

Why does each step only ever decrease inertia? The assignment step is obvious: every point moves to a centre at least as close as its old one. The update step follows from one identity about the mean, which Arthur and Vassilvitskii quote as a standard result.

$$
\sum_{x \in S} \lVert x - z \rVert^2 - \sum_{x \in S} \lVert x - c(S) \rVert^2 = |S| \cdot \lVert c(S) - z \rVert^2
$$
*For any set S with mean c(S) and any other point z, the squared error around z exceeds the squared error around the mean by |S| times the squared distance between them. So replacing a centre by the mean of its cluster can only help.*

Why the identity holds: write x minus z as (x minus c(S)) plus (c(S) minus z) and expand the square. Summed over S you get the squared error around the mean, plus |S| times the squared distance from c(S) to z, plus a cross term that is twice (c(S) minus z) dotted with the sum of (x minus c(S)). That sum is zero by the definition of the mean. Check it on update 1: for p1 and p3 the error around the old centre (1,1) is 1, around their mean (1, 1.5) it is 0.5, and |S| times the squared shift is 2 times 0.25 = 0.5.

That also explains termination. Inertia never increases, and no assignment can repeat, so with a finite number of possible assignments the loop must stop. In practice it stops quickly: three assignment steps here, and scikit-learn still caps it at `max_iter=300` with a relative tolerance `tol=1e-4` on the centre movement.

What the proof does *not* give you is the global optimum. A stopping point is only a local one: no single point wants to move and no centre wants to shift.

**Predict:** Rerun the same algorithm with seeds p1 (1,1) and p3 (1,2), the two points stacked on the left edge, instead of p1 and p2. Where does it converge?

*Answer:* **To a horizontal split that no one would draw by hand.** The first assignment sends every point with y = 1 to one centre and every point with y greater than 1 to the other, and that is already a fixed point: centres (4, 1) and (4, 2.8333), inertia **64.8333**.

That is 2.25 times the optimal 28.8333, and nothing in the algorithm notices. Both steps worked perfectly; the seeds decided the answer. Inertia is also the only signal you have, which is the one good news here: 64.8333 next to 28.8333 tells you the run was bad, even without a picture.

This is not an unlucky corner case. There are 45 ways to pick two distinct data points as seeds here (10 times 9, divided by 2 because the order does not matter). Running Lloyd to convergence from each one gives:

- 11 of 45 reach the optimum, 28.8333
- 19 of 45 stop at 30.4 or 30.4167 (p9 joins the left group, and at 30.4167 p10 joins it too)
- 5 of 45 stop at 32.0, 5 at 52.875, 2 at 56.0, 3 at 64.8333

So 34 of 45 random seedings, about 76 percent, end somewhere worse than the optimum, and the worst is 2.25 times worse. With ten points. Arthur and Vassilvitskii note that the ratio of the result to the optimum can be unbounded even with random seeding, and not because of adversarially placed starting centres.

**k-means++** fixes the seeding rather than the loop. Pick the first centre uniformly at random from the data. Then pick each remaining centre at random too, but with probability proportional to the squared distance from that point to the nearest centre already chosen. Write $D(x)$ for that distance; the paper calls this "$D^2$ weighting".

$$
\Pr[\text{next centre} = x] = \frac{D(x)^2}{\sum_{x' \in X} D(x')^2}, \qquad D(x) = \min_{c \in C} \lVert x - c \rVert
$$
*k-means++ seeding: the chance of picking x is its squared distance D(x) squared to the nearest chosen centre, divided by the sum of those values over all points. Far points are far more likely, but it is still random, so an outlier cannot force the result.*

**Animation: Probability of each point as the second seed, given p1**
1. Uniform seeding: every point other than p1 has probability 1/9, about 11.1 percent. One third of the time the second seed lands inside the left group, where p1 already is.
2. D squared weighting, with the sum of squared distances to p1 equal to 175: p2 and p3 drop to 0.57 percent each, p4 to 1.14, while p8 rises to 22.86 and p6 to 20.57.

Totalled up: the chance that the second seed lands inside the left group with p1 falls from 33.3 percent to **2.3 percent**, and the chance it lands in the right group rises from 44.4 percent to **72.6 percent**. The bad seedings from the previous figure are exactly the ones this makes unlikely.

One honest caveat from the same bars: p10, the far outlier, gets 19.4 percent. D squared weighting is biased toward outliers, which is why it samples rather than always taking the farthest point, and why you still run several seedings and keep the lowest inertia.

The guarantee below uses three symbols. E means the expected value, the average over the random choices of the seeding. phi is the inertia of the seeds, and phi OPT is the lowest inertia any k centres can reach. The guarantee says that on average the seeds alone are within a factor 8(ln k + 2) of the best possible answer; for k = 2 that is about 21.5. The factor grows only with the logarithm of k, which is why the guarantee is written O(log k).

> **key:** k-means++ is the only step here with a guarantee. Arthur and Vassilvitskii prove $E[\phi] \le 8(\ln k + 2)\,\phi_{OPT}$ after seeding alone, before a single Lloyd iteration; the iterations can then only lower it. In scikit-learn `init="k-means++"` is the default (a greedy variant that tries several candidates per step), and `n_init="auto"` means 1 run with k-means++ but 10 runs with `init="random"`.

**Quiz:** You run KMeans twice on the same data with the same k and get inertia 41.2 and 38.7. What should you conclude?
A. The run with 38.7 is the better local optimum of the same objective, and you should keep it
B. The data has no cluster structure, since the answer is not stable
C. Inertia is not comparable between runs, so neither number means anything
D. k is too large, because a correct k always converges to the same inertia

*Answer:* A. The run with 38.7 is the better local optimum of the same objective, and you should keep it. Different seeds reach different local optima of one fixed objective, and inertia is directly comparable between runs on the same data with the same k. That is why scikit-learn runs the algorithm n_init times and keeps the best inertia. Two different inertias show the seeding matters; whether the structure itself is stable is a separate check, which lesson 10 makes.

**Quiz:** Which seeding rule does k-means++ use for the centres after the first?
A. The point farthest from all chosen centres, deterministically
B. The point with the highest local density that is not yet a centre
C. A point sampled with probability proportional to its squared distance to the nearest chosen centre
D. A point sampled uniformly from the cluster with the largest current inertia

*Answer:* C. A point sampled with probability proportional to its squared distance to the nearest chosen centre. D squared weighting samples; it does not take the maximum. Sampling is what keeps a single far outlier from being chosen every time, and it is what the O(log k) proof needs. Always taking the farthest point is a different algorithm (farthest-first traversal) with different failure modes.

## Lesson 3: Gaussian mixtures and EM: soft k-means with a shape per cluster

k-means gives p9 to the right cluster with no hint of doubt, although p9 is 2.55 from one centre and 1.74 from the other. Ask it about a new incident at (3, 2) and it answers "left cluster" just as firmly, because (3, 2) is 1.58 from the left centre and 2.71 from the right. Often you want a different answer: *59 percent likely to be the left pattern*. A **Gaussian mixture** gives exactly that, and it also lets each cluster have its own width and tilt, the two things lesson 1 said inertia cannot express.

A Gaussian, or normal, distribution in two dimensions is a bell-shaped density with a **mean** (its centre) and a **covariance matrix** $\Sigma$. The diagonal of $\Sigma$ holds the variance along x and along y (the squared spreads); the off-diagonal entry is the covariance, which tilts the bell. Points of equal density form an ellipse.

A mixture of k Gaussians adds k such bells, each scaled by a **weight** $\pi_j$, the share of the data it is expected to produce; the weights are positive and sum to 1. The density of the whole model at a point x is the weighted sum below.

$$
p(x) = \sum_{j=1}^{k} \pi_j \, \mathcal{N}(x \mid \mu_j, \Sigma_j), \qquad \ln L = \sum_{i=1}^{n} \ln p(x_i)
$$
*N(x | mu, Sigma) is the Gaussian density with mean mu and covariance Sigma. ln L, the log-likelihood, is the sum over all points of the log of the density the model gives them. Fitting the mixture means making ln L as large as possible.*

That log-likelihood is the missing definition behind BIC, later in this lesson: it is how well a clustering, read as a probability model, explains the data. It is the same idea as the prerequisite course's cross-entropy, which is a negative log-likelihood; here larger ln L is better.

There is no formula for the best parameters, so the standard fit is **expectation-maximisation (EM)**, which alternates two steps exactly like Lloyd. The **E step** computes, for every point i and component j, the **responsibility** $r_{ij}$: the probability that component j produced point i, given the current parameters. The **M step** refits each component as a weighted average, with the responsibilities as the weights.

$$
r_{ij} = \frac{\pi_j \, \mathcal{N}(x_i \mid \mu_j, \Sigma_j)}{\sum_{l} \pi_l \, \mathcal{N}(x_i \mid \mu_l, \Sigma_l)}, \quad N_j = \sum_i r_{ij}, \quad \mu_j = \frac{1}{N_j}\sum_i r_{ij} x_i, \quad \pi_j = \frac{N_j}{n}
$$
*E step on the left; M step on the right. The new covariance is the responsibility-weighted average of (x_i minus mu_j)(x_i minus mu_j) transposed, divided by N_j. These are the update equations in Bishop's Pattern Recognition and Machine Learning, section 9.2.2.*

**Animation: EM on the ten points: responsibility of component A**
1. Start: A at p4 (2,2), B at p7 (6,2), both round with variance 1, weights 0.5 each. p9 and p10 are exactly as far from both centres, so each is split 50/50. Log-likelihood -40.42.
2. After one M step both components stretch upward to cover the half points, A tilting one way and B the other. p9 and p10 each give A 0.43. Log-likelihood -36.42.
3. Iteration 2: p10 drifts to B (A share 0.25) faster than p9 (0.34). B is already wider than A, so it is the better explanation of far-away points. Log-likelihood -36.28.
4. Iteration 3: p10 is now 98 percent B, p9 still 27 percent A. A shrinks toward the tight left group. Log-likelihood -35.53.
5. Iterations 4 to 6: p9's share of A falls 0.22, 0.12, 0.02 as A narrows toward a standard deviation of 0.5. Log-likelihood -33.65, -33.52, -33.29.
6. Converged after about 8 iterations at log-likelihood -33.03: A is round at (1.5, 1.5) with standard deviation 0.5; B is centred at (5.67, 2.5), wide and tilted. Same split as the k-means optimum.

**Animation: Negative log-likelihood after every EM iteration**
1. Minus the log-likelihood, so lower is better, as with a loss. It falls from 40.42 to 36.42 after the first update.
2. Every later iteration lowers it again: 36.28, 35.53, 33.65, 33.52, 33.29, 33.04, 33.03. Like Lloyd's inertia, it never goes the wrong way.

That monotone fall is guaranteed: the Stanford CS229 notes by Tengyu Ma and Andrew Ng prove that EM never decreases the log-likelihood, and Bishop's textbook warns that there are generally several local maxima, with no guarantee that EM finds the largest. It is the same contract as Lloyd's algorithm, so the same remedy applies: several starts (`n_init`) and keep the best log-likelihood.

Now the payoff. Under the final model, a new incident at (3, 2) gets responsibility **0.59 for A and 0.41 for B**, a genuinely split answer. And at (3.5, 2), which is closer to A's centre (2.06) than to B's (2.22), the responsibility for A is only **0.013**: B is so wide that its density there is higher. That is a per-cluster width at work, something inertia has no term for.

Now take the limit lesson 1 promised. Fix every covariance to the same $\sigma^2 I$ (round, identical, not re-estimated) and use equal weights. The responsibility then depends only on squared distances: for two components it is a logistic function of $d_B^2 - d_A^2$ divided by $2\sigma^2$. For p9 with the k-means centres (1.5, 1.5) and (5.67, 2.5), $d_A^2 = 6.5$ and $d_B^2 = 3.03$, so r(A) is 0.39 at $\sigma = 2$, 0.15 at $\sigma = 1$ and 0.001 at $\sigma = 0.5$.

$$
r_{iA} = \frac{\exp(-d_A^2 / 2\sigma^2)}{\exp(-d_A^2 / 2\sigma^2) + \exp(-d_B^2 / 2\sigma^2)} = \frac{1}{1 + \exp\big((d_A^2 - d_B^2)/2\sigma^2\big)}
$$
*As sigma shrinks to 0 the exponent explodes, so r becomes 1 for the nearer centre and 0 for the other: a hard assignment to the nearest centre, which is Lloyd's assign step. Bishop, section 9.3.2, derives k-means as exactly this limit of EM.*

**Animation: Soft to hard: responsibility for A along the line y = 2**
1. Shared sigma 2: a gentle slope. p9 at x = 4 is 39 percent A. Points far left are almost surely A, far right almost surely B.
2. Sigma 1: the slope steepens and p9 falls to 15 percent A.
3. Sigma 0.5: p9 is 0.1 percent A. The curve is nearly a step at the midpoint between the centres, x = 3.58.
4. Sigma 0.2: a step function. Every point belongs fully to the nearer centre, which is k-means. Drag the slider to see the whole family.

> **key:** k-means is EM for a Gaussian mixture with one shared, fixed, vanishing round covariance. Free the covariances and you gain soft memberships and per-cluster shapes; you also gain more parameters to estimate, and a new way to fail.

**Predict:** Start EM again, this time with component A at (3, 2) and component B at p10 (4, 6), each round with variance 1. It converges to log-likelihood **-21.04**, far above the -33.03 we just got. Is that a better clustering?

*Answer:* **No. It is a degenerate fit the likelihood loves.** B ends up responsible for just p8 and p10, and with two points in two dimensions a full covariance squashes into a flat line through them: its covariance becomes [[2.25, -2.25], [-2.25, 2.25]], with zero width across the line. Zero spread means infinite density at those points, so infinite log-likelihood.

What keeps it at -21.04 is `reg_covar=1e-6`, which scikit-learn adds to the diagonal of every covariance "to assure that the covariance matrices are all positive". Bishop calls this the singularity problem: a component that collapses onto data points sends the likelihood to infinity, so maximum likelihood for mixtures is not well posed.

The **`covariance_type`** option trades shape for parameters. With d features and k components, scikit-learn counts the free parameters as k times d means, k minus 1 weights (they must sum to 1), plus:

- `full`: each component its own matrix, k times d(d+1)/2;
- `tied`: one matrix shared by all, d(d+1)/2;
- `diag`: each component its own axis-aligned spreads, k times d;
- `spherical`: each component one variance, k.

For our d = 2 and k = 2 that is 11, 8, 9 and 7 parameters. **BIC**, the Bayesian information criterion of Schwarz, now becomes computable: minus twice the log-likelihood plus the parameter count times ln n, lower is better. scikit-learn's `GaussianMixture.bic` computes exactly this.

$$
\mathrm{BIC} = -2 \ln L + p \ln n
$$
*p is the number of free parameters and n the number of points. Each extra component must raise ln L by more than half of its extra parameters times ln n to pay for itself; here ln 10 = 2.303.*

**Animation: BIC for spherical mixtures with k = 1 to 4 on the ten points**
1. Default reg_covar = 1e-6, best of 50 starts: 89.53, 70.18, 58.95, 38.75. BIC keeps falling, because each new component collapses onto a single point (p10, then p9) with variance 1e-6.
2. reg_covar = 0.1, added to every variance, so no cluster can be narrower than about 0.32 units: 89.54, 85.23, 82.45, 85.35. Now BIC has a minimum at k = 3, the k-means k = 3 split with p10 alone.

> **warn:** BIC's promise is asymptotic: the scikit-learn guide says it recovers the true number of components "only in the asymptotic regime", with much data actually drawn from a Gaussian mixture. On small or lumpy data, single-point components can buy unlimited likelihood. Look at the fitted variances before trusting a BIC curve, and treat `reg_covar` as a statement about the smallest cluster you believe in.

**Quiz:** Under a fitted two-component mixture, a point gets responsibilities 0.59 and 0.41. What does that mean?
A. The point is 59 percent of the way from one centre to the other
B. The fit has not converged yet, since converged EM always gives 0 or 1
C. The point is an outlier, because neither component reaches 0.9
D. The model is unsure: given the fitted weights, means and covariances, there is a 59 percent probability it came from the first component

*Answer:* D. The model is unsure: given the fitted weights, means and covariances, there is a 59 percent probability it came from the first component. A responsibility is a posterior probability of membership, computed from the weighted densities of all components. It is not a geometric fraction, converged EM keeps soft values wherever components overlap, and an outlier far from everything can still get a responsibility near 1 for the widest component.

**Quiz:** You fit full-covariance mixtures with k = 1 to 6 on 40 points and BIC falls at every k. The k = 6 fit has two components with variances around 1e-6. What is the best next step?
A. Raise reg_covar or use a simpler covariance_type, refit, and check whether BIC still falls once no component can collapse
B. Accept k = 6, since BIC already pays for the extra parameters
C. Switch to the elbow method, which is not affected by collapsed components
D. Lower n_init to 1, so EM cannot find the degenerate optimum

*Answer:* A. Raise reg_covar or use a simpler covariance_type, refit, and check whether BIC still falls once no component can collapse. Variances near the reg_covar floor mean components have collapsed onto single points, where the likelihood is effectively unbounded, so the BIC penalty cannot keep up. A variance floor or fewer parameters removes the singular solutions. Fewer starts only hides them by luck, and the elbow on inertia ignores likelihood altogether.

## Lesson 4: Choosing k: elbow, silhouette and their limits

k is an input, so you have to pick it. The obvious idea is to run k-means for several k and look at the inertia. Brute force over all partitions of our ten points gives the exact optimum for each k:

- k = 1: SSE 72.9
- k = 2: SSE 28.8333
- k = 3: SSE 10.8
- k = 4: SSE 5.75
- k = 5: SSE 3.3333

It only ever goes down, and that is not a property of this data. Given any solution for k, Schubert points out you can trivially build a better one for k + 1 by making a point with non-zero error into its own centre. So "lowest SSE" always answers k = n.

The **elbow method** therefore looks for the k where the curve stops dropping steeply, on the theory of diminishing returns: before the elbow you are separating real clusters, after it you are cutting real clusters in half.

The figure plots our five SSE values against a baseline. If you slice a one-dimensional uniform interval into k equal pieces, the total variance falls as $1/k$. Schubert's reasoning: an interval of length b has variance b squared over 12; each of the k slices has length b/k and so variance b squared over 12k squared; adding up the k slice variances gives b squared over 12k, one k-th of the original. So Schubert suggests comparing the measured SSE against the naive estimate $\mathrm{SSE}_1 / k$, which here is $72.9/k$. Anything that merely tracks the baseline is not finding structure, it is just quantising.

**Animation: Inertia against k, with the SSE1/k baseline**
1. The five exact optima. There is a bend near k = 2 to 3, but no sharp corner: the drop from 2 to 3 is 18.0 and from 3 to 4 is 5.05.
2. The grey curve is what pure quantisation of structureless data would roughly give. Our points sit below it from k = 2 on, and the biggest step below it comes at k = 3, which is the signal that real groups are being separated.
3. Ratios SSE_k divided by 72.9/k: 1.000, 0.791, 0.444, 0.316, 0.229. The big gain is at k = 3 and the curve keeps improving after it, so even normalised there is no single obvious answer.

> **warn:** The elbow is not a quantity, it is a shape in a picture. Schubert's objections: the two axes have different meanings, so an "angle" or "slope" has no units; scaling your data by a factor a multiplies SSE by a squared and moves the apparent elbow; and changing the range of k you plot moves it again. The table in the paper shows every published elbow detector failing both on data with many clusters and on uniform noise.

Criteria that compare with a baseline do better. The oldest is the **variance ratio criterion** of Calinski and Harabasz, which divides the variance explained per extra cluster by the variance left per remaining degree of freedom. It is the one scikit-learn exposes as the Calinski-Harabasz score.

In the formula below, SSE1 minus SSEk is the squared error that k centres remove compared with one centre, shared over the k minus 1 extra centres. SSEk is the error left over, shared over n minus k, the number of points minus the number of means fitted. At k = 2: 44.07 divided by 1, over 28.8333 divided by 8, is 44.07 over 3.604, which is 12.23. A high value means the extra centres explain a lot relative to what remains.

$$
\mathrm{VRC}(k) = \frac{(\mathrm{SSE}_1 - \mathrm{SSE}_k) / (k-1)}{\mathrm{SSE}_k / (n-k)}
$$
*On our ten points: VRC is 12.23 at k = 2, 20.13 at k = 3, 23.36 at k = 4 and 26.09 at k = 5. It keeps rising, so on this tiny data set it would happily take k = 5.*

The other standard answer is the **silhouette**, introduced by Rousseeuw in 1987. It scores each point separately. Let $a(i)$ be the mean distance from point i to the other points in its own cluster, and $b(i)$ the mean distance to the points of the nearest other cluster.

$$
s(i) = \frac{b(i) - a(i)}{\max\{a(i),\, b(i)\}} \in [-1, 1]
$$
*Near 1 means the point is much closer to its own cluster than to the next one; near 0 means it is on the boundary; negative means it is on average closer to another cluster than to its own.*

Worked on the optimal k = 2 split, {p1,p2,p3,p4} and {p5 ... p10}.

For p1: distances to p2, p3, p4 are 1.00, 1.00, 1.41, so $a = 1.1381$. Distances to the six points of the other cluster are 5.00, 6.00, 5.10, 6.32, 3.16, 5.83, so $b = 5.2361$ and $s = 0.7827$.

For p9: it is in the right cluster, so $a$ is its mean distance to p5, p6, p7, p8, p10, which is $(2.236 + 3.162 + 2.000 + 3.162 + 4.000)/5 = 2.9121$. Its mean distance to the left cluster is $(3.162 + 2.236 + 3.000 + 2.000)/4 = 2.5996$. So $s(9) = (2.5996 - 2.9121)/2.9121 = -0.1073$: **negative**, correctly flagging that p9 is in the wrong cluster for its geometry. p10 scores 0.0746, just as unconvincing.

**Animation: Mean silhouette of the optimal partition, per k**
1. k = 2 averages 0.5075. The four left points score 0.72 to 0.78, the right group 0.48 to 0.55, and p9 and p10 drag the mean down.
2. k = 3 averages 0.5438, the best of the four. Pulling p10 out of the big cluster cuts the mean within-cluster distance for the points left in it, so p5, p6 and p7 climb from about 0.5 to about 0.65.
3. k = 4 drops to 0.3852 and k = 5 to 0.3278: splitting the real groups hurts. Unlike SSE and VRC, silhouette has a maximum you can point at, here k = 3.

> **warn:** Three things the silhouette cannot do. It is undefined for k = 1, so it can never tell you "this data has no clusters" (our k = 3 winner at 0.54 is not strong evidence of anything). It needs all pairwise distances, so it costs O(n squared) work. And it rewards compact well-separated blobs, so it is biased toward the kind of answer k-means produces, which makes it a poor referee between k-means and a density method.

Two names appear in the advice below. **BIC**, the Bayesian information criterion of Gideon Schwarz, you met in lesson 3: minus twice a Gaussian mixture's log-likelihood plus its number of parameters times ln n, computed there on these ten points: with a small floor on the variances the spherical mixture's BIC is lowest at k = 3, and without the floor single-point components make it useless. More clusters always fit better, but each extra one pays the penalty.

The **gap statistic** of Tibshirani, Walther and Hastie clusters several uniform random data sets to get a baseline SSE for each k, measures the gap between the log of that baseline and the log of the real SSE, and picks the k where the gap stops growing, allowing for the noise in the estimate.

Here is the gap statistic on our ten points, following the paper's recipe. $W_k$ is the within-cluster sum of squares, our SSE. Draw B = 200 reference data sets of ten points, uniform over the range of each feature (x from 1 to 7, y from 1 to 6), cluster each one for k = 1 to 5, and average their $\log W_k$. The gap is that average minus the real $\log W_k$; a big positive gap means the data is far more clustered than structureless data of the same extent. The paper's rule picks the smallest k with $\mathrm{Gap}(k) \ge \mathrm{Gap}(k+1) - s_{k+1}$, where $s_k$ is the standard deviation of the reference values times $\sqrt{1 + 1/B}$.

**Animation: Gap statistic, B = 200 uniform reference sets**
1. log of the real SSE (from the exact optima) against the average over 200 uniform reference sets. Surprise: at every k the real data has the larger SSE.
2. So every gap is negative. It is least negative at k = 3 (-0.148), barely ahead of k = 4 (-0.159); with other random reference sets k = 4 sometimes edges ahead. Either way the largest gap is not the rule.
3. The reference noise s(k) is 0.2 to 0.4, larger than most of the differences between gaps. With ten points the estimate is very uncertain.
4. The rule at k = 1: is -0.481 at least Gap(2) minus s(2) = -0.404 - 0.313 = -0.717? Yes, so the paper's answer is k = 1: no evidence for clusters.

Why negative? Uniform points fill their bounding box, while ours sit at its edges: two groups along the bottom and p10 alone at the top, which stretches the box. The paper also offers a reference that is uniform over a box aligned with the data's principal components; it gives the same picture here (gaps -0.41, -0.32, -0.07, -0.08, -0.13) and the same answer, k = 1, as do other random seeds.

It is the only criterion here that actually answers "no clusters" (BIC could too, since it is defined at k = 1, but on these points it scored k = 1 worst), and on ten points it does. That is not a failure. Four incidents in a corner are not much evidence, and the gap statistic is honest about it where the silhouette, which cannot even be computed for k = 1, is not.

> **key:** Five criteria on the same ten points: the elbow is ambiguous, VRC says k = 5, silhouette says k = 3, BIC with a variance floor says k = 3, and the gap statistic says one cluster. That disagreement is the lesson. Schubert's advice is to use a baseline-aware criterion (VRC, BIC or the gap statistic) rather than an elbow, and to spend your effort on preprocessing, "because garbage in, garbage out".

**Quiz:** A colleague plots inertia for k = 2 to 10, sees the steepest bend at k = 4, and says the data has four clusters. What is the strongest objection?
A. Inertia should go up with k, so their plot must be wrong
B. The elbow depends on the axis scaling and on the range of k plotted, and the same shape appears even for uniform data with no clusters
C. They should have used inertia divided by n, which would move the elbow to the right
D. Four clusters cannot be checked without ground truth labels

*Answer:* B. The elbow depends on the axis scaling and on the range of k plotted, and the same shape appears even for uniform data with no clusters. Schubert's point: the curve looks the same on well separated blobs, on 25 blobs and on uniform noise, so a bend is not evidence of structure. Rescaling the data multiplies SSE by a squared and moves the apparent elbow, and starting the plot at k = 2 instead of k = 1 changes it again. Inertia does decrease with k, and dividing by n changes nothing about the shape.

**Quiz:** A clustering gives point q a silhouette of -0.35. What does that say?
A. q is an outlier that belongs to no cluster
B. The clustering has too few clusters, since silhouettes cannot be negative otherwise
C. q is exactly on the boundary between two clusters
D. q is on average closer to the points of another cluster than to the points of its own

*Answer:* D. q is on average closer to the points of another cluster than to the points of its own. Negative means b(i) is less than a(i): the mean distance to the nearest other cluster is smaller than the mean distance to its own cluster members. A value near 0, not negative, means a boundary point. The silhouette has no notion of noise, and negative values can appear at any k.

**Quiz:** On a new data set the gap statistic is largest at k = 4, but the one-standard-error rule picks k = 2. Which is the paper's estimate, and why the rule?
A. k = 4, because the rule is only a tie-breaker for equal gaps
B. Neither: the gap statistic can only choose k = 1 or k = 2
C. k = 2: the rule takes the smallest k whose gap is within one simulation standard error of the next one, so it does not add clusters that the reference noise cannot distinguish
D. k = 4, because the rule applies only when all gaps are negative

*Answer:* C. k = 2: the rule takes the smallest k whose gap is within one simulation standard error of the next one, so it does not add clusters that the reference noise cannot distinguish. Tibshirani, Walther and Hastie choose the smallest k with Gap(k) at least Gap(k+1) minus s(k+1), a one-standard-error style rule. The gap estimates are noisy, so a slightly larger gap further out is not evidence for more clusters. On our ten points the same rule picks k = 1.

## Lesson 5: DBSCAN: core points, border points and noise

k-means had to swallow p9 and p10, and we saw that its objective actively prefers cutting the elongated group of nine over isolating the far point. **DBSCAN**, published in 1996 by Martin Ester, Hans-Peter Kriegel, Joerg Sander and Xiaowei Xu, starts from a different idea: a cluster is a region where points are packed densely, and "the density within the areas of noise is lower than the density in any of the clusters". The name spells this out: density-based spatial clustering of applications with noise. It takes no k. It takes two parameters, a radius and a count.

The radius is called eps, after the Greek letter epsilon, the usual name for a small distance. The eps-neighbourhood of a point p is every point within distance eps of p, including p itself. The count is minPts: p is a **core point** when its eps-neighbourhood holds at least minPts points.

$$
N_{\varepsilon}(p) = \{\, q \in D : d(p,q) \le \varepsilon \,\}, \qquad p \ \text{is a core point} \iff |N_{\varepsilon}(p)| \ge \text{minPts}
$$
*The eps-neighbourhood and the core point condition. The neighbourhood contains p itself, so minPts counts the point: the scikit-learn min_samples doc says "This includes the point itself", and the paper's pseudocode marks a point as noise when its own region query returns fewer than MinPts points.*

Three kinds of point follow:

- a **core point** has at least minPts points within eps, itself included;
- a **border point** is not core but lies within eps of a core point, so it is on the rim of a cluster;
- a **noise point** is neither.

And two relations build the clusters. Point p is *directly density-reachable* from q if p is in q's eps-neighbourhood **and q is a core point**. Point p is *density-reachable* from q if there is a chain of such steps. Two points are *density-connected* if some core point reaches both. A DBSCAN cluster is a maximal set of density-connected points, and everything left over is noise. Note the asymmetry the paper stresses: a border point is reachable from a core point but reaches nothing itself.

**Animation: All pairwise distances, and what eps selects**
1. Euclidean distances between all ten points, rounded to two decimals. DBSCAN never looks at anything else.
2. Highlighted: the 20 ordered pairs within eps = 1.5. Row p9 and row p10 are empty, so with minPts = 3 neither can be core, and neither sits inside anyone else's neighbourhood.
3. Row p9 alone. Its two nearest neighbours, p4 and p7, are both at exactly 2.00, one in each group. Everything about this data set hinges on whether eps reaches 2.00.
4. At eps = 2.0 there are 26 pairs. p9 gains p4 and p7, and p8 gains p6, taking p8 from 2 neighbours to 3. Those three new links change the answer completely.

**Animation: Neighbourhood size, role and cluster, for four parameter settings**
1. eps = 1.0, minPts = 3. Counts include the point itself. p8, p9 and p10 are noise, and the right group is a three-point cluster with p5 as its only core point.
2. eps = 1.5, minPts = 3. p8 is now within 1.41 of the core point p7, so it joins as a border point. Two clean clusters of four, with p9 and p10 as noise. This is the answer we wanted.
3. eps = 2.0, minPts = 3. p9 now has three neighbours including itself, so it becomes a core point, and a core point in the gap glues the two groups into one cluster of nine.
4. eps = 2.0, minPts = 4. p9 has 3 neighbours, below 4, so it is only a border point and the two clusters separate again. It is within eps of core points in both, so it joins whichever cluster is found first.

The last scene is the one wrinkle in DBSCAN's determinism. The paper is explicit: if a border point falls in the neighbourhood of core points from two different clusters, "point p will be assigned to the cluster discovered first", and apart from that rare case the result is independent of the visiting order.

The chain below is the eps = 2.0, minPts = 3 case written out as the paper's definitions: a sequence of directly density-reachable steps, each one standing on a core point, ending at p8, which is only a border point at eps = 1.5 but becomes core once eps reaches 2.0.

**Animation: Density-reachability at eps = 2.0, minPts = 3**
1. Start from the core point p1. Every edge drawn here is at most eps = 2.0, so each endpoint is in the other's neighbourhood.
2. p4 is in p1's neighbourhood and p1 is core, so p4 is directly density-reachable from p1.
3. p9 is directly density-reachable from p4. This is the step that does not exist at eps = 1.5, where the nearest neighbour of p9 is 2.00 away.
4. p9 is itself core at eps = 2.0, so the chain continues through it to p7 in the right group. p7 is now density-reachable from p1, which makes them one cluster.
5. p8 is in p7's neighbourhood and, with p6 now within 2.0, has 3 neighbours of its own at minPts 3, so it is core here too. At eps = 1.5 it was a border point: reachable from p7, reaching nobody.

**Predict:** You are happy with eps = 1.5, minPts = 3: two clusters of four and two noise points. An ingestion bug then writes two extra copies of incident p9, both at exactly (4,2), and you rerun with the same parameters. What changes?

*Answer:* **A third cluster appears out of what was noise.** Each of the three copies at (4,2) now has a neighbourhood of 3 (itself and the two others, all at distance 0.00), which meets minPts, so all three are core points and they form a cluster.

They still do not merge the two real groups: p4 and p7 are 2.00 away, beyond eps = 1.5. But raise eps to 2.0 and that same pile in the gap glues everything together.

Density counts cannot tell a repeated event from a dense region, so duplicates are a common reason a density clustering changes overnight. scikit-learn suggests exactly this fix: remove near-duplicate points and pass their multiplicity as `sample_weight`.

> **warn:** eps is the parameter that decides everything, and it is not scale free. The scikit-learn doc calls it "the most important DBSCAN parameter to choose appropriately for your data set and distance function" and says it "usually cannot be left at the default value": too small and almost everything is labelled -1 (scikit-learn's label for noise), too large and separate clusters merge. A single point, p9, moved us from two clusters to one by a change of 0.5 in eps.

The paper's own heuristic for eps is the **sorted k-dist graph**: for each point take the distance to its k-th nearest neighbour (here k counts neighbours, not clusters), sort those values descending, and look for the first valley, because "all points with a higher k-dist value, left of the threshold, are considered to be noise". The authors fix k = 4 for two-dimensional data, since the graphs for larger k "do not significantly differ from the 4-dist graph".

With minPts = 3, our 3-dist values sorted descending are 4.47 (p10), then 2.24, 2.24, 2.24, 2.00, then 1.41 five times. The drop from 2.24 to 1.41 is the valley, which puts eps somewhere in 1.4 to 2.2, exactly the range in which the answer flips. Ten points is too few for the heuristic to be decisive, and that is worth seeing: it narrows the choice, it does not make it. The paper's k-dist does not count the point itself, so to match scikit-learn's `min_samples`, which does, plot the distance to the (`min_samples` minus 1)-th neighbour; a common starting point for `min_samples` is twice the number of features.

**Quiz:** With eps = 1.5 and minPts = 3, point p8 has exactly 2 points within eps (itself and p7). Why is p8 still part of a cluster?
A. Because 2 is at least minPts minus 1, which is the real core condition
B. Because it is a border point: it is inside the eps-neighbourhood of the core point p7
C. Because DBSCAN assigns every non-noise point to the nearest cluster centroid
D. Because minPts is only applied to the first point visited in each cluster

*Answer:* B. Because it is a border point: it is inside the eps-neighbourhood of the core point p7. p8 is not core (2 is less than 3), but it is directly density-reachable from p7, which is core, so it joins p7's cluster as a border point. DBSCAN has no centroids, and the core condition applies to every point.

**Quiz:** Which of these can DBSCAN do that k-means cannot, on the same data?
A. Guarantee the globally optimal clustering for its objective
B. Run without computing any distances
C. Return a chain-shaped cluster and label a far-away point as belonging to no cluster
D. Produce exactly the number of clusters you ask for

*Answer:* C. Return a chain-shaped cluster and label a far-away point as belonging to no cluster. Density connectivity can follow an arbitrary shape and leaves points outside every cluster as noise (label -1). k-means clusters are convex Voronoi cells and every point is assigned. The number of clusters is an output of DBSCAN, not an input, and both methods are distance-based.

## Lesson 6: Agglomerative clustering: linkages and the dendrogram

A third family needs neither k up front nor a density threshold. Start with every point as its own cluster, then repeatedly merge the two closest clusters until one is left. On our ten points that is nine merges. The record of which clusters merged and how far apart they were is a tree called a **dendrogram** (from the Greek for tree): leaves at the bottom, one per point, and each merge drawn at a height equal to the distance at which it happened.

The only real decision is what "closest" means for two clusters that each hold several points. That rule is the **linkage**.

The scikit-learn guide lists the four standard linkages:

- **single**: the distance between the *closest* pair of points, one from each cluster;
- **complete** (or maximum): the distance between the *farthest* pair;
- **average**: the mean distance over all pairs;
- **Ward**: merge the pair whose union increases the total within-cluster sum of squares the least. The guide calls it "a variance-minimizing approach and in this sense is similar to the k-means objective function but tackled with an agglomerative hierarchical approach".

Once merged, points are never split again, so every method is greedy; Ward also needs Euclidean distance, while the other three accept other metrics or a precomputed distance matrix.

$$
\Delta \mathrm{SSE}(A, B) = \frac{|A|\,|B|}{|A| + |B|} \, \lVert c_A - c_B \rVert^2
$$
*The SSE added by merging clusters A and B with centroids c_A and c_B. It follows from lesson 2's identity applied to each half around the merged mean. Merging p9 into {p5, p6, p7, p8}: 1 x 4 / 5 x 6.3125 = 5.05.*

**Animation: Cutting each dendrogram at k clusters, four linkages**
1. k = 5. All four linkages agree: the left four, p5 to p7, and singletons p8, p9, p10. Small, tight merges are uncontroversial.
2. k = 4. Still unanimous: every linkage adds p8 to the right group before touching p9 or p10, which stay alone.
3. k = 3, cut by undoing merges as scikit-learn does. Single (only through how it orders the 2.00 tie), complete and average put p9 with the left group; Ward puts it with the right, the k-means k = 3 optimum (SSE 10.8).
4. k = 2. Now they split three ways. Single and average isolate p10 (SSE 56.0); complete keeps p9 left and pairs p10 with the right group (30.4); Ward gives the k-means optimum, 28.8333.

**Animation: Merge heights, the dendrogram read bottom to top**
1. Single linkage: 1, 1, 1, 1, 1, 1.41, 2, 2, 4. Two merges tie at 2.00, so no single height cuts this tree into three clusters.
2. Complete linkage: the distance between the farthest members, so heights climb fast: up to 5.83 and 6.32 for the last two merges.
3. Average linkage sits between the two: 1.21 for joining pairs, 2.60 for adding p9 to the left four, 4.96 to add p10 last.
4. Ward, in scipy's units: each height h has h squared over 2 equal to the SSE the merge adds. The last two merges add 18.03 and 44.07, a clear jump.

Ward on our points is greedy yet lands exactly on the brute-force optima: its k = 2 cut has SSE 28.8333 and its k = 3 cut 10.8, the same values as lesson 1 and lesson 4. Its merge costs also add up to the whole story: the nine increases sum to 72.9, the SSE of one cluster, and the last two, 44.07 and 18.03, are exactly SSE(1) minus SSE(2) and SSE(2) minus SSE(3). Being greedy, Ward is not guaranteed to match k-means in general, but it is a good way to get a k-means-like answer for every k from one tree.

Single linkage has a hidden structure. A **spanning tree** of the points connects all n of them with n minus 1 edges and no cycles; a **minimum spanning tree** (MST) is one with the smallest total edge length. **Kruskal's algorithm** builds it by sorting all pairs by distance and adding each edge unless both ends are already connected. Each accepted edge joins two different groups, at the shortest distance between them, which is precisely a single-linkage merge. So the single-linkage dendrogram is the MST with its edges sorted, and scipy's notes say its `single` method uses "an optimized algorithm based on minimum spanning tree".

**Animation: Kruskal builds the minimum spanning tree, and single linkage with it**
1. Kruskal sorts all 45 pairs by distance. The five edges of length 1.00 that join new points: p1-p2, p1-p3, p2-p4 on the left, p5-p6, p5-p7 on the right. p3-p4 is skipped, it would close a cycle. Single linkage: five merges at height 1.
2. Next shortest useful edge: p7-p8 at 1.41 (p6-p7 and others at 1.41 close cycles). Merge 6, height 1.41. Two groups of four now.
3. Two edges of exactly 2.00: p4-p9 and p9-p7. Together they chain the left group, p9 and the right group into one cluster of nine, at a single height. This is the DBSCAN eps = 2.0 merge.
4. Last edge, p9-p10 at 4.00. Nine edges for ten points, total length 14.41, no cycles: the minimum spanning tree. Its sorted edge lengths are the single-linkage dendrogram heights.

Two consequences. First, **chaining**: single linkage joined the left and right groups through p9 at height 2.00, exactly where DBSCAN merged them at eps = 2.0 in lesson 5. Cutting a single-linkage tree at height h gives the connected groups of points within h of each other, which is DBSCAN with eps = h and minPts = 2, except that DBSCAN calls the leftover singletons noise. Complete linkage resists the chain, because it looks at the farthest pair, not the nearest.

Second, **ties**. Both 2.00 merges happen at the same height, so a cut by height can give two clusters or four, never three. scikit-learn's `n_clusters=3` undoes merges one at a time and still returns three, but which three depends on how it orders tied merges; scipy's `maxclust` looks for a height instead and returns only two (see the output below). scipy's docs warn that with equal distances it "may choose a different minimum than the MATLAB version".

```
import numpy as np
from scipy.cluster.hierarchy import linkage, fcluster
from sklearn.cluster import AgglomerativeClustering

X = np.array([[1,1],[2,1],[1,2],[2,2],[6,1],[7,1],[6,2],[7,3],[4,2],[4,6]])
for method in ["single", "complete", "average", "ward"]:
    Z = linkage(X, method)              # 9 merges: [id_a, id_b, height, size]
    print(f"{method:8} heights {np.round(Z[:, 2], 2)}")
    print("         k=3 cut  ", fcluster(Z, t=3, criterion="maxclust"))

Z = linkage(X, "single")
print("single, cut at height 1.5:", fcluster(Z, t=1.5, criterion="distance"))
ward = AgglomerativeClustering(n_clusters=2, linkage="ward").fit(X)
print("sklearn ward, k=2:        ", ward.labels_)
```

```
single   heights [1.   1.   1.   1.   1.   1.41 2.   2.   4.  ]
         k=3 cut   [1 1 1 1 1 1 1 1 1 2]
complete heights [1.   1.   1.   1.41 1.41 2.24 3.16 5.83 6.32]
         k=3 cut   [1 1 1 1 2 2 2 2 1 3]
average  heights [1.   1.   1.   1.21 1.21 1.88 2.6  4.6  4.96]
         k=3 cut   [2 2 2 2 1 1 1 1 2 3]
ward     heights [1.   1.   1.   1.29 1.41 2.2  3.18 6.01 9.39]
         k=3 cut   [1 1 1 1 2 2 2 2 2 3]
single, cut at height 1.5: [2 2 2 2 1 1 1 1 3 4]
sklearn ward, k=2:         [1 1 1 1 0 0 0 0 0 0]
```
*Output, scipy 1.18 and scikit-learn 1.9. fcluster's maxclust cuts by height, so for single linkage the tie at 2.00 leaves only 2 clusters when 3 were asked for. The height-1.5 cut is DBSCAN's eps = 1.5 answer with p9 and p10 as singletons.*

Two ways to read a flat clustering off the tree: cut at a **number of clusters** (`n_clusters`, or `fcluster(..., criterion="maxclust")`, which returns at most that many) or at a **height** (`distance_threshold` in scikit-learn, with `n_clusters=None`, or `criterion="distance"`). A height is a statement in the units of your distance, like DBSCAN's eps; a count is a statement about the answer, like k.

The cost is the catch. scipy's notes give $O(n^2)$ time for these four methods and add "All algorithms use $O(n^2)$ memory": a condensed distance matrix for 100000 points is about 5 billion doubles, 40 GB. scikit-learn's way out is a **connectivity matrix** that only allows merges between neighbours, for example from a k-nearest-neighbours graph, which also makes the algorithm faster.

> **warn:** The scikit-learn guide warns that agglomerative clustering has a "rich get richer" behaviour that leads to uneven cluster sizes, with single linkage the worst and Ward the most regular. Its linkage comparison example adds that single linkage "performs poorly in the presence of noise" while Ward is "the most effective method for noisy data".

**Predict:** Lesson 10 will reveal the real causes behind our ten incidents: {p1, p2, p3, p4, p9}, {p5, p6, p7, p8} and {p10}. Which of the four linkages, cut into k = 3 clusters by merge order, recovers exactly those three groups?

*Answer:* **Complete and average do; single does in scikit-learn only by tie order (scipy's maxclust above returns two clusters); Ward does not.** All three put p9 with the left group and p10 alone, a perfect match (ARI 1.0 in lesson 10's terms). Ward minimises squared error, so it does what k-means does and gives p9 to the right group.

Do not read this as "single linkage is better". The tie at 2.00 means single linkage's answer at k = 3 is decided by merge order, and on most real data the chaining that saved it here is what ruins it. The point is that different linkages encode different ideas of a cluster, and only the truth can tell you which idea fits your data.

**Quiz:** Two dense groups of log embeddings are connected by a thin trail of a few dozen intermediate points. Which linkage is most likely to merge the two groups early, at a small height?
A. Single, because one short link anywhere along the trail is enough to join the groups
B. Complete, because it uses the farthest pair and so merges large groups first
C. Ward, because it minimises variance and the trail has low variance
D. None, because all linkages give the same dendrogram and differ only in where you cut

*Answer:* A. Single, because one short link anywhere along the trail is enough to join the groups. Single linkage measures the closest pair, so a chain of short steps joins the groups at the length of the longest step in the chain: the chaining effect, and the same failure DBSCAN had through p9. Complete linkage looks at the farthest pair and keeps resisting, and Ward pays for the large increase in squared error. The dendrograms differ, not just the cut.

**Quiz:** Why is Ward linkage described as similar to k-means?
A. It uses k-means++ seeding to choose the first merge
B. Each merge is the one that adds the least within-cluster sum of squares, which is the k-means objective, optimised greedily from the bottom up
C. It computes the same Voronoi cells as k-means at every height
D. It runs Lloyd's algorithm after every merge

*Answer:* B. Each merge is the one that adds the least within-cluster sum of squares, which is the k-means objective, optimised greedily from the bottom up. Ward's merge cost is the increase in SSE, the same inertia k-means minimises, so each cut is a greedy attempt at the k-means optimum. Here it found the optimum for k = 2 and k = 3, but greedy merges are never undone, so in general it can do worse than k-means with good seeding.

## Lesson 7: HDBSCAN: a hierarchy instead of one eps

One global eps assumes every cluster has the same density. Our two groups are not equally dense: counting the point itself as one of three, the third-nearest point is 1.00 away for p1 to p5 but 1.41 for p6 and p7 and 2.00 for p8. That is already enough that eps = 1.0 left p8 outside while eps = 2.0 merged everything. **HDBSCAN**, by Ricardo Campello, Davoud Moulavi and Joerg Sander, removes the choice. The H stands for hierarchical: it runs the density idea at every eps at once and then keeps the clusters that persist. The scikit-learn docs describe it as performing "DBSCAN over varying epsilon values" and integrating the result "to find a clustering that gives the best stability over epsilon".

$$
d_{\text{mreach}}(a,b) = \max\{\, \mathrm{core}_k(a),\ \mathrm{core}_k(b),\ d(a,b) \,\}
$$
*Mutual reachability distance, where core_k(x) is the distance from x to its k-th nearest neighbour counting itself. Dense points keep their true distance; sparse points get pushed away from everything by at least their own core distance.*

With k = 3 (`min_samples=3`), the core distances of our points are 1.00 for p1 to p5, 1.41 for p6 and p7, 2.00 for p8 and p9, and 4.24 for p10. Now build the minimum spanning tree (MST) of the mutual reachability distances, with Kruskal's algorithm from lesson 6 or with Prim's, which the hdbscan docs use: grow one tree from any point, always adding the lowest-weight edge to a point not yet in it. The nine weights come out as 1.00, 1.00, 1.00, 1.41, 1.41, 2.00, 2.00, 2.00 and 4.24.

Adding those edges in increasing order is single-linkage clustering, exactly as in lesson 6, only on the transformed distances. Cutting it at a distance recovers the DBSCAN result for that eps, or almost: the scikit-learn `dbscan_clustering` method notes this gives DBSCAN*, "DBSCAN without the border points". So the one tree holds every eps at once. HDBSCAN then converts distance to a density scale, $\lambda = 1/\text{distance}$, and condenses the tree: at each split, a branch with fewer than `min_cluster_size` points is not a new cluster, its points simply fall out of the parent at that lambda.

**Animation: The MST edges, before and after mutual reachability (min_samples = 3)**
1. The nine edges of lesson 6's minimum spanning tree with their plain distances. With mutual reachability, these same nine pairs still form a minimum spanning tree; ties at 2.00 and 4.24 allow others, such as p6-p8 or p8-p10.
2. The larger core distance of each edge's two ends. p6 and p7 have core distance 1.41, p8 and p9 2.00, p10 4.24; everyone else 1.00.
3. Mutual reachability is the larger of the two. Four edges get longer: p5-p6 and p5-p7 to 1.41, p7-p8 to 2.00, p9-p10 to 4.24. Sparse points are pushed away; dense pairs keep their distance.
4. Kruskal in order: the three 1.00 edges join the left four; the two 1.41 edges join p5, p6, p7; then three edges tie at 2.00 and bring in p8, p9 and the bridge between the groups, all at lambda 0.5.
5. Last, p10 joins at 4.24 (lambda 0.236). Because of the tie at 2.00, which of p8 and p9 counts as joining first is an implementation choice, as the next section shows.

**Animation: Condensed tree, min_cluster_size = 3, min_samples = 3**
1. At lambda 0 (infinite distance) everything is one cluster. Increasing lambda means raising the density threshold, which breaks pieces off.
2. The last MST edge has weight 4.24, so at lambda = 1/4.24 = 0.236 p10 separates. One point is fewer than min_cluster_size, so it is not a new cluster: it falls out as noise.
3. At lambda = 1/2.0 = 0.5 the remaining nine split into a group of five and a group of four. Both are at least min_cluster_size, so this is a real split and two child clusters are born. This tree breaks the 2.00 tie one way; scikit-learn's differs (below).
4. Stability, the sum of (lambda_p minus lambda_birth) over members: 2.00 on the left, 0.62 on the right. The left cluster survives to lambda 1.0, the right only to 0.707, which is why it scores lower.

$$
S(C) = \sum_{p \in C} \big( \lambda_p - \lambda_{\text{birth}}(C) \big)
$$
*Cluster stability. lambda_p is the density level at which point p drops out of C. A cluster that holds all its members over a wide band of densities scores high; one that shatters immediately scores low.*

The numbers for our ten points, with min_cluster_size = 3:

- Left child {p1,p2,p3,p4,p9}: born at 0.5, p9 drops out immediately at 0.5 and so adds nothing, the other four survive until lambda 1.0. Stability $4 \times 0.5 = 2.00$.
- Right child {p5,p6,p7,p8}: born at 0.5, p8 drops out at 0.5, the other three survive to lambda 0.7071. Stability $3 \times 0.2071 = 0.62$.
- The root, counting p10 leaving at 0.236 and the nine others at the 0.5 split: 4.74.

Extraction walks up the condensed tree, selecting a parent only when its stability beats the sum of its children's. Here the two children sum to 2.62 against the root's 4.74, so the rule alone would take the root, which is precisely why `allow_single_cluster` defaults to False: "by default HDBSCAN will not produce a single cluster". This selection rule is called excess of mass: a cluster's stability estimates how much of the data it holds above the density level at which it was born. With the root excluded, the answer is the two children, with p10 as noise, and p9 the weakest member of the left cluster.

**Predict:** Keep min_samples = 3 but raise min_cluster_size from 3 to 6. In the tree drawn above, the two children born at lambda 0.5 have five and four points. What does HDBSCAN return now?

*Answer:* **All ten points become noise.** p10 still falls out at lambda 0.236, and at lambda 0.5 the remaining nine split into five and four, both fewer than six, so neither is a new cluster: their points simply fall out of the parent. The root never divides, so it is the only cluster left.

`allow_single_cluster=False` forbids selecting it, so all ten labels are -1, the noise label. The answer is the same in scikit-learn, which breaks the 2.00 tie differently, and in the hdbscan library: no branch of either tree reaches six points.

min_cluster_size = 2 instead changes nothing from the size-3 answer: inside each group every MST edge has the same weight, so no pair outlives the rest.

```
import numpy as np
from sklearn.cluster import HDBSCAN

X = np.array([[1,1],[2,1],[1,2],[2,2],[6,1],[7,1],[6,2],[7,3],[4,2],[4,6]])
h = HDBSCAN(min_cluster_size=3, min_samples=3, copy=True).fit(X)
print("labels       ", h.labels_)
print("probabilities", h.probabilities_)
for mcs in (2, 4):
    labels = HDBSCAN(min_cluster_size=mcs, min_samples=3, copy=True).fit(X).labels_
    print(f"min_cluster_size={mcs}:", labels)
```

```
labels        [ 0  0  0  0  1  1  1 -1  0 -1]
probabilities [1.  1.  1.  1.  1.  1.  1.  0.  0.5 0. ]
min_cluster_size=2: [ 0  0  0  0  1  1  1 -1  0 -1]
min_cluster_size=4: [-1 -1 -1 -1 -1 -1 -1 -1 -1 -1]
```
*Output, scikit-learn 1.9. Note p8: noise, not a member of the right cluster.*

p8 is caught in the 2.00 tie too: mutual reachability lifted p7-p8 to 2.00, so three merges tie here instead of lesson 6's two. scikit-learn orders the three tied merges so that p8 joins last; read top-down, p8 leaves the root at lambda 0.5 an instant before the split, so it is noise, and the right child is {p5, p6, p7}. Its stability is still $3 \times 0.2071 = 0.62$, because p8 added nothing either way. The separate hdbscan library, run with `min_samples=2` (its core distance does not count the point itself: the code queries min_samples + 1 neighbours, the first being the point), records the tree drawn above and keeps p8 in the right cluster. With exact ties, membership at the boundary is an implementation detail, so never build logic on it; exact ties like these come from our integer coordinates and are rare on real measurements.

The second output line is the **membership strength** that scikit-learn calls `probabilities_`: "proportional to the degree that they persist as part of the cluster", 1 for points that last as long as their cluster, 0 for noise. p9 scores 0.5: it left at lambda 0.5, half of the 1.0 its cluster reaches.

For ranking how strange a single log line is, the hdbscan library adds **GLOSH** outlier scores (`outlier_scores_`; scikit-learn's HDBSCAN does not provide them). From the library's source: take $\lambda_{\max}$, the largest lambda at which any point of the cluster a point left from, or of that cluster's descendants, is still present, and score how early the point dropped out relative to it. In the tree above p10 scores $(1 - 0.236)/1 = 0.764$, p9 $(1 - 0.5)/1 = 0.5$, p8 $(0.707 - 0.5)/0.707 = 0.293$ and every other point 0, which is exactly what the library prints. The docs stress that this catches *local* outliers: points unusual relative to their own neighbourhood, even if they are not far from everything.

$$
\mathrm{GLOSH}(x) = \frac{\lambda_{\max}(C) - \lambda_x}{\lambda_{\max}(C)}
$$
*lambda_x is the density level at which x leaves cluster C. Near 0: the point lasts as long as the densest part of its cluster. Near 1: it leaves almost immediately, an outlier.*

> **key:** HDBSCAN trades eps for min_cluster_size, which is usually easier to set because it is a statement about how big a group has to be to matter. In scikit-learn, `min_cluster_size` defaults to 5, `min_samples` defaults to min_cluster_size, and the default `cluster_selection_method="eom"` is the excess-of-mass rule above; `"leaf"` instead keeps the finest clusters at the leaves.

**Quiz:** Mutual reachability distance replaces d(a,b) by max of the two core distances and d(a,b). What does that buy?
A. It pushes points that live in sparse regions away from everything, so a lone point cannot act as a bridge between two dense groups
B. It makes the distance matrix sparse, so the MST is cheaper to build
C. It normalises all distances to the range 0 to 1, which makes lambda well defined
D. It makes the clustering independent of min_samples

*Answer:* A. It pushes points that live in sparse regions away from everything, so a lone point cannot act as a bridge between two dense groups. A point in a sparse region has a large core distance, so every mutual reachability distance involving it is at least that large. On our ten points it changes nothing for p9, whose distances to p4 and p7 already equal its core distance 2.00; the groups stay apart there because HDBSCAN keeps the hierarchy and selects the two children. The transform depends on min_samples through the core distance, and it does not sparsify or normalise anything.

**Quiz:** A condensed tree has a cluster X with stability 3.1 whose two children have stabilities 1.2 and 1.4 (and no further splits). With cluster_selection_method="eom", what is selected?
A. The two children, because eom always prefers the finest clusters
B. Both X and its children, so every point gets two labels
C. Neither, because a cluster with children is never selected
D. X, because its stability 3.1 beats the children's total of 2.6

*Answer:* D. X, because its stability 3.1 beats the children's total of 2.6. Excess of mass keeps a parent when its stability exceeds the sum of its selected children's, otherwise it keeps the children. 3.1 is more than 1.2 + 1.4, so X wins and the children are dropped; the selected clusters never overlap. Always taking the finest clusters is the "leaf" method. On our ten points the root wins this comparison too, which is why allow_single_cluster=False matters.

## Lesson 8: Clustering embeddings of logs and incidents

A very common reason to cluster in practice is text: a million log lines, three months of alert descriptions, a backlog of support tickets. You turn each one into an **embedding**, a fixed-length vector from a model or from TF-IDF, and cluster the vectors. TF-IDF stands for term frequency times inverse document frequency: one entry per word, equal to how often the word appears in this line times the log of the number of lines divided by the number of lines that contain the word, so words that appear everywhere count for little (scikit-learn's TfidfVectorizer adds 1 to that log, so they keep a weight of 1). The grouping then depends on how you measure similarity between them, and that choice is as important as the algorithm.

For text, similarity almost always means **cosine**: the angle between the vectors, which ignores their length. Length usually encodes something you do not want to cluster on, such as how long or wordy the message is. A log template is the fixed text of a log line with its variable parts, such as IDs and numbers, replaced by placeholders, so thousands of lines can share one template.

Dividing a vector by its length, its L2 norm (the square root of the sum of its squared entries), gives a unit vector pointing the same way. That is L2 normalisation, and it removes length from the picture; scikit-learn's TfidfVectorizer applies it by default.

$$
\lVert u - v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2 - 2\, u \cdot v = 2 - 2\cos\theta \quad \text{when} \ \lVert u \rVert = \lVert v \rVert = 1
$$
*Expand the square: the two squared lengths minus twice the dot product. For unit vectors both lengths are 1 and the dot product is cos theta, so the squared distance is 2 minus 2 cos theta, which only grows with the angle. Rank by one and you have ranked by the other.*

**Animation: Distance between unit vectors as a function of angle**
1. Both curves rise monotonically from 0 at angle 0 to their maximum at 180 degrees, so on normalised vectors Euclidean k-means and cosine similarity agree on every ranking.
2. At 45 degrees the squared distance is 2 - 2(0.7071) = 0.5858 and the distance is 0.7654. At 90 degrees they are 2 and 1.4142. This holds only after normalisation.

Here is what skipping the normalisation costs. Five toy vectors stand in for five log templates; two dimensions keep the arithmetic checkable, but a real embedding would have hundreds.

- e1 = (4, 0), length 4.00, angle 0 degrees
- e2 = (1, 0), length 1.00, angle 0 degrees
- e3 = (1, 1), length 1.41, angle 45 degrees
- e4 = (0, 3), length 3.00, angle 90 degrees
- e5 = (0.5, 2), length 2.06, angle 76 degrees

e1 and e2 are the *same* message, one long and repetitive, one short. Cosine says they are identical. Raw Euclidean says they are 3.00 apart, further than e2 is from e3 (1.00), a different message.

**Animation: Cosine, raw Euclidean and unit Euclidean on five vectors**
1. Cosine similarity. e1 and e2 are a perfect 1.0, e1 and e4 are orthogonal at 0.0, and the nearest pair after e1 and e2 is e4 with e5 at 0.97.
2. Raw Euclidean distance on the same vectors. Now e1 and e2 are 3.00 apart, the largest value in e2's row apart from e4, and e2's nearest neighbour is e3 at 1.00. Length has taken over.
3. Euclidean distance after dividing each vector by its length. e1 to e2 is 0.00, e3 to e5 is 0.5339 and e4 to e5 is 0.2444: the same ordering as cosine, because distance is now sqrt(2 - 2 cos).

Run k-means with k = 2 on these five vectors, exactly optimally, and the normalisation changes the answer:

- raw vectors: {e1} and {e2, e3, e4, e5}, inertia 5.6875. The long copy of a message gets a cluster of its own, because it is simply the longest vector.
- unit vectors: {e1, e2} and {e3, e4, e5}, inertia 0.3102. The duplicate message is reunited and the split is now by angle: the two vectors at 0 degrees on one side, the three between 45 and 90 degrees on the other.

The scikit-learn text clustering example is blunt about this: word count vectors "are then normalized to each have l2-norm equal to one (projected to the euclidean unit-sphere) which seems to be important for k-means to work in high dimensional space".

Why length matters to the assignment step: x minus c, squared, expands to x squared, minus 2 times x dot c, plus c squared. The x squared term is the same for every centroid, so drop it, and dividing by minus 2 turns the smallest distance into the largest x dot c minus half of c squared.

$$
\arg\min_{c} \lVert x - c \rVert^2 = \arg\max_{c} \Big( x \cdot c - \tfrac{1}{2} \lVert c \rVert^2 \Big)
$$
*Expanding the assignment step: the length of x cancels, but the lengths of the centroids do not. A mean of unit vectors is shorter than 1, and by different amounts per cluster, which is why spherical k-means renormalises the centroids after each update so that the comparison really is by cosine.*

One more tool appears in the next warning. A singular value decomposition (SVD) factors a matrix into directions ordered by how much of the variation in the data each one carries. A truncated SVD keeps only the top few hundred directions and projects every vector onto them. Applied to word-count or TF-IDF vectors it is called latent semantic analysis, because the kept directions tend to group words that appear in similar documents, a hidden (latent) layer of meaning.

> **warn:** Two more traps on embeddings. First, dimensionality: the user guide warns that "in very high-dimensional spaces, Euclidean distances tend to become inflated" and suggests reducing dimension (for text, a truncated SVD, which is latent semantic analysis) before k-means; the example re-normalises after the SVD, "since SVD results are not normalized". Second, duplicates: a thousand copies of one log line form a dense cluster all on their own, so deduplicate templates or carry counts as weights.

> **tip:** A practical recipe for grouping incidents or log templates: extract templates, deduplicate, embed, L2 normalise, reduce dimension (truncated SVD for sparse TF-IDF, PCA or UMAP for dense embeddings, especially before HDBSCAN), then cluster. Use HDBSCAN when you expect a long tail of one-off messages that should be noise, and k-means when you need a fixed number of buckets, for example one dashboard row per group. Lesson 9 runs this recipe on a million lines.

**Quiz:** You cluster L2-normalised sentence embeddings with KMeans using Euclidean distance. A reviewer says you should have used cosine. What is the accurate reply?
A. They are right: Euclidean distance and cosine similarity disagree on normalised vectors
B. On unit vectors squared Euclidean distance is 2 - 2 cos, so the assignment step ranks candidates identically; the only wrinkle is that updated centroids are no longer unit length
C. It makes no difference either way, since k-means ignores the metric and only uses means
D. Cosine cannot be used with k-means at all, because cosine is a similarity and not a distance

*Answer:* B. On unit vectors squared Euclidean distance is 2 - 2 cos, so the assignment step ranks candidates identically; the only wrinkle is that updated centroids are no longer unit length. The identity makes the two orderings the same for unit-length points against a fixed centroid. What breaks the exact equivalence is the centroid: a mean of unit vectors has norm below 1, and the assignment compares x dot c minus half the squared norm of c, so centroid norms matter. Spherical k-means renormalises the centroids to remove that difference.

**Quiz:** Unnormalised TF-IDF vectors of log lines (built with `norm=None`) are clustered with k-means and one cluster contains only the single longest message, while everything else is in one huge cluster. What is the first thing to fix?
A. Increase k until the huge cluster breaks apart
B. Switch from k-means to DBSCAN with the default eps
C. L2 normalise the vectors so that message length stops dominating the geometry
D. Lower n_init to 1 so the run is faster and more stable

*Answer:* C. L2 normalise the vectors so that message length stops dominating the geometry. That failure is the e1 case: an unnormalised vector with a large norm sits far from the origin and from everything else, so it earns its own centroid. Normalisation projects everything onto the unit sphere and leaves only direction. Raising k or switching algorithm without fixing the representation keeps the same bad geometry, and DBSCAN's default eps of 0.5 is meaningless for an unknown scale. scikit-learn's TfidfVectorizer normalises by default (`norm='l2'`) and many embedding models return unit vectors; the step you must add yourself is re-normalising after dimensionality reduction.

## Lesson 9: End to end: grouping a million log lines into named failure patterns

Lesson 8 ended with a recipe in a callout. Here it is as code, on a synthetic stream of one million log lines drawn from 13 message types: database timeouts, login failures, full disks, declined payments, and one kernel panic that fires about 8 times in the whole million. Synthetic, so that every number is reproducible; real logs have thousands of types, but the steps are the same.

The key move comes first. A million lines are mostly the same few messages with different numbers in them, so cluster the **templates**, not the lines.

**Animation: From a million lines to named failure patterns**
1. Template mining replaces the variable parts of every line (numbers, hex IDs, UUIDs) with placeholders, then deduplicates. A million lines become 13 rows, each with a count.
2. Vectorise the templates, not the lines: TF-IDF gives 51 word columns, the SVD keeps 8 directions (about 100 for real data), and normalising makes Euclidean k-means rank by cosine.
3. Cluster twice if you can afford it: k-means with the counts as weights for a fixed set of buckets, HDBSCAN for a noise set of one-off templates.
4. Name each cluster from its centroid's top terms and a few member templates, then track cluster sizes over time. That last step is where failure patterns become alerts.

A template is the fixed text of a line with its variable parts replaced by placeholders, defined in lesson 8. The simplest extractor is a list of regular expressions, applied in order: UUIDs, then hex IDs, then any remaining number. Production systems use a template miner. **Drain**, by Pinjia He, Jieming Zhu, Zibin Zheng and Michael Lyu (2017), parses logs online with a fixed-depth parse tree; its maintained implementation, Drain3, is "an online log template miner" whose README notes that "a well-defined masking can improve template mining accuracy", masking being exactly the regex step below.

```
import re, random, uuid
from collections import Counter
random.seed(0)
T = ["Connection to db-{n} timed out after {ms} ms",
     "Query on db-{n} timed out after {ms} ms, retrying",
     "Connection pool for db-{n} exhausted, {n} waiters",
     "Login failed for user {n}: invalid token {hx}",
     "Token {hx} expired for user {n}",
     "Login failed for user {n}: account locked",
     "Disk usage on /dev/sda{n} at {n} percent",
     "Write to /var/log/app{n}.log failed: no space left on device",
     "Disk /dev/sda{n} remounted read-only",
     "Payment {id} declined by gateway: insufficient funds",
     "Payment {id} declined by gateway: card expired",
     "Refund {id} failed: gateway timed out after {ms} ms",
     "Kernel panic in module {hx}"]
W = [30, 20, 5, 25, 10, 2, 8, 3, 1, 12, 6, 2, 0.001]   # relative frequency
def line():
    return random.choices(T, W)[0].format(
        n=random.randint(1, 99), ms=random.randint(100, 9999),
        hx="0x%08x" % random.getrandbits(32), id=uuid.UUID(int=random.getrandbits(128)))
lines = [line() for _ in range(1_000_000)]

MASKS = [(r"[0-9a-f]{8}(-[0-9a-f]{4}){3}-[0-9a-f]{12}", "<ID>"),
         (r"0x[0-9a-f]+", "<HEX>"), (r"\d+", "<NUM>")]
def template(s):
    for pat, rep in MASKS:
        s = re.sub(pat, rep, s)
    return s
counts = Counter(template(s) for s in lines)
print(len(lines), "lines,", len(counts), "templates")
for t, c in counts.most_common(2):
    print(c, t)
```

```
1000000 lines, 13 templates
241906 Connection to db-<NUM> timed out after <NUM> ms
201805 Login failed for user <NUM>: invalid token <HEX>
```
*Output. The whole block, generating the lines included, ran in about 2.5 s on one core.*

Deduplication is not just a speed trick. Lesson 5 showed that copies of one point create density by themselves, and lesson 8 that a long vector can grab its own cluster. Keeping one row per template, with its count, removes both effects; passing the counts as `sample_weight` to `KMeans.fit` then puts the weight back where it belongs, so a centroid sits where the *lines* are. One caveat: in scikit-learn, `KMeans`, `MiniBatchKMeans` and `DBSCAN` accept `sample_weight`, but `HDBSCAN.fit` does not, so HDBSCAN sees each template once.

The next block follows the scikit-learn text clustering example: TF-IDF, then `TruncatedSVD` and `Normalizer` (latent semantic analysis, lesson 8), then clustering. The placeholder words num, hex and id are dropped so they do not dominate the vocabulary.

```
# continues from the previous block: counts maps template to its count
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.decomposition import TruncatedSVD
from sklearn.preprocessing import Normalizer
from sklearn.pipeline import make_pipeline
from sklearn.cluster import KMeans, HDBSCAN

tmpl = list(counts)                         # 13 unique templates
w = np.array([counts[t] for t in tmpl])     # how often each one fired
vec = TfidfVectorizer(stop_words=["num", "hex", "id"])
lsa = make_pipeline(TruncatedSVD(n_components=8, random_state=0), Normalizer())
X = lsa.fit_transform(vec.fit_transform(tmpl))

km = KMeans(n_clusters=4, n_init=10, random_state=0).fit(X, sample_weight=w)
centres = lsa[0].inverse_transform(km.cluster_centers_)   # back to word space
terms = vec.get_feature_names_out()
for c in range(4):
    top = " ".join(terms[i] for i in centres[c].argsort()[::-1][:4])
    print(f"cluster {c}: {w[km.labels_ == c].sum():>6} lines, {(km.labels_ == c).sum()} templates: {top}")

hdb = HDBSCAN(min_cluster_size=2, copy=True).fit(X)
for t, l in zip(tmpl, hdb.labels_):
    if l == -1:
        print("noise:", t)
```

```
cluster 0: 459157 lines, 4 templates: ms timed out after
cluster 1: 299375 lines, 3 templates: user for token login
cluster 2:  96131 lines, 4 templates: disk sda dev on
cluster 3: 145337 lines, 2 templates: by declined payment gateway
noise: Write to /var/log/app<NUM>.log failed: no space left on device
noise: Kernel panic in module <HEX>
```
*Output, scikit-learn 1.9. The SVD's 8 directions keep 81 percent of the TF-IDF variance.*

**Naming a cluster.** A cluster ID means nothing to the person on call. The example's trick is to map each centroid back to word space with the SVD's `inverse_transform` and print the heaviest words; here that gives *timed out after ms*, *login token user*, *disk sda dev* and *declined payment gateway*. Pair the words with the two or three member templates nearest the centroid, which are real messages a human can read, and the name writes itself.

**Animation: What the k = 4 clustering found in a million lines**
1. Lines per cluster, from the counts carried as weights: 459157, 299375, 96131 and 145337. Names come from the top centroid terms in the output.
2. Templates per cluster: 4, 3, 4 and 2. A cluster's weight in k-means is its line count, not its template count, because of sample_weight. Here k = 4 was chosen by reading the templates; on real data, sweep k and check the silhouette and seed stability (lessons 4 and 10), or let HDBSCAN suggest a count.

Now read the output critically, because it already shows three ways a clustering misleads.

- The refund template "Refund ... failed: gateway timed out after ... ms" sits in the timeouts cluster with the database messages. TF-IDF sees *timed out after ms* and not which system timed out. A payments engineer would file it with payments.
- k-means has no noise label, so the kernel panic, 8 lines out of a million, is quietly inside the disk cluster. HDBSCAN calls it noise, which is what you want for a one-off.
- HDBSCAN also calls the "no space left on device" template noise, though it plainly belongs with disk problems. Noise means "not in a dense group of templates", not "unimportant".

> **warn:** Cluster names come from word statistics, not from causes. Two messages from different systems that share a phrase will land together, and one rare but critical message can hide inside a big cluster. Always read a few members of every cluster, and treat the HDBSCAN noise set as a queue to review, not a bin to discard.

**Scale.** The scikit-learn docs give Lloyd's average cost as $O(k\,n\,T)$ for n points and T iterations, times the dimension d for each distance. Deduplicating first is the biggest saving by far. When the rows really are many, `MiniBatchKMeans` updates the centroids from small random batches; the user guide says each centroid moves by "the streaming average of the sample and all previous samples assigned to that centroid", following Sculley's 2010 web-scale k-means, and that the quality loss "can be quite small". It also has `partial_fit` for data that arrives in chunks. The KMeans docs say that above about 10k samples it is "probably much faster". Measure it:

```
import time
from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans, MiniBatchKMeans

X, _ = make_blobs(n_samples=1_000_000, n_features=20, centers=50,
                  cluster_std=10.0, random_state=0)
models = {"KMeans": KMeans(n_clusters=50, n_init=1, random_state=0),
          "MiniBatch 1024": MiniBatchKMeans(n_clusters=50, n_init=1, random_state=0),
          "MiniBatch 8192": MiniBatchKMeans(n_clusters=50, n_init=1, random_state=0,
                                            batch_size=8192)}
for name, m in models.items():
    t0 = time.perf_counter()
    m.fit(X)
    print(f"{name:15} {time.perf_counter() - t0:5.1f} s  inertia {m.inertia_:.4e}")
```

```
KMeans            4.0 s  inertia 1.8238e+09
MiniBatch 1024    8.7 s  inertia 1.8727e+09
MiniBatch 8192    2.2 s  inertia 1.8798e+09
```
*Output from one run on an 18-core CPU with the data in memory; times vary between runs and machines.*

Not what the docs led us to expect. With the default `batch_size=1024`, mini-batch was more than twice as *slow* as full k-means, which used all 18 cores. The `MiniBatchKMeans` docs explain why: "you can set batch_size > 256 * number_of_cores to enable parallelism on all cores", here more than 4608. At 8192 it was 1.8 times faster, for an inertia 3.1 percent higher. The lesson is the general one: an algorithmic speedup is a hypothesis until you time it on your hardware.

**Watching.** Fit on a reference window, then assign each hour's new templates to the nearest centroid with `predict` and plot lines per cluster per hour. A cluster that suddenly grows is an incident; a growing noise set is new kinds of messages that need a new cluster. Before trusting any of it, check that a rerun with another seed or another week of data gives the same clusters, which lesson 10 measures with ARI.

**Predict:** A colleague proposes skipping the template step and running HDBSCAN directly on the one million raw lines, embedded, "so nothing is lost". Apart from run time, what goes wrong?

*Answer:* **Repetition becomes density, and density becomes clusters.** Each popular template appears hundreds of thousands of times with only its numbers changed, so every popular message is a huge dense blob and every rare one is buried next to it. The clusters would mostly say "this message is common", which you knew from the counts.

The raw-line vectors also carry the variable parts, so one message with a million different IDs and numbers looks like a million slightly different messages. Template first, then cluster the templates with their counts as weights: lesson 5's duplicate warning, applied at scale.

**Quiz:** After deduplication you have 20000 templates with counts from 1 to 3 million. Why pass the counts to KMeans as sample_weight instead of ignoring them?
A. So that centroids and cluster sizes reflect how often messages actually occur, while the geometry is computed once per template
B. Because KMeans cannot run without sample_weight on text data
C. To make the clustering ignore rare templates entirely
D. Because sample_weight replaces the need for L2 normalisation

*Answer:* A. So that centroids and cluster sizes reflect how often messages actually occur, while the geometry is computed once per template. With weights, a template that fired 3 million times pulls its centroid as hard as 3 million identical rows would, without storing or comparing them. Rare templates still count, with their own small weights, and normalisation is a separate concern about vector length. HDBSCAN in scikit-learn takes no sample_weight, so there counts can only be used afterwards, for sizes.

**Quiz:** Timed on your machine, MiniBatchKMeans with default settings is slower than KMeans on 1 million rows in memory. What is the most useful next step?
A. Conclude that the docs are wrong and never use mini-batches
B. Lower n_clusters until mini-batch becomes faster
C. Switch to agglomerative clustering, which scales better than k-means
D. Raise batch_size above about 256 times the number of cores, then time both again and compare inertia

*Answer:* D. Raise batch_size above about 256 times the number of cores, then time both again and compare inertia. The MiniBatchKMeans docs tie parallelism to batch_size larger than 256 times the cores; with 18 cores the default 1024 leaves most of them idle, while KMeans already uses them all. Changing k changes the answer, not just the speed, and agglomerative clustering needs O(n squared) memory, about 4 TB of distances at a million rows.

## Lesson 10: Evaluating a clustering with and without labels

There are two situations, and they call for different metrics.

**No labels.** You only have the data and the clusters, so all you can measure is geometry: are the clusters compact and separated? The silhouette from lesson 4 is the standard choice, with Calinski-Harabasz and Davies-Bouldin as alternatives. Davies-Bouldin compares each cluster with its most similar neighbour, the ratio of their two average spreads added together to the distance between their centroids, and averages that over clusters; lower is better. These are the numbers you can compute in production, and they are all biased toward some shape.

**Labels for part of the data.** Someone has read the postmortems and tagged a sample with its real cause. Now you can compare two partitions of the same points, which is what the adjusted Rand index and normalised mutual information do.

Start with the label-free trap. Two results on our ten incidents:

- k-means with k = 2 scores a mean silhouette of 0.5075 over all ten points.
- DBSCAN with eps = 1.5 scores 0.7392, but only over the eight points it put in clusters; its two noise points have no silhouette at all.

0.7392 is not better than 0.5075, it is a different question. Comparing them would reward any method that quietly declares the hard points to be noise. The scikit-learn example makes a related warning about comparing across representations: "strictly speaking, one should not compare the Silhouette Coefficient between spaces of different dimension". Always report the coverage alongside the score: 8 of 10 points clustered.

Now suppose someone reads all ten postmortems and finds three real causes:

- cause 1: p1, p2, p3, p4 and p9 (five incidents, a slow dependency)
- cause 2: p5, p6, p7, p8 (four incidents, a bad deploy)
- cause 3: p10 (one incident, unique)

Note that the truth disagrees with the geometry: p9 belongs with the left group even though it sits in the gap. Ground truth usually does disagree, which is the whole reason to measure. The table below is a contingency table: cell (i, j) counts the points whose true cause is i and whose predicted cluster is j. It crosses the truth against four candidate clusterings, and a predicted label of -1 means noise.

**Animation: Contingency tables: true cause against predicted cluster**
1. k-means k = 2 at its global optimum, inertia 28.8333. C1 is a bag of three different causes: four from cause 2, plus p9 and p10.
2. The k = 2 local optimum from lesson 2, inertia 30.4167. It is worse by the objective, yet it puts all five of cause 1 together and only misplaces p10.
3. k-means k = 3 at its optimum, inertia 10.8. p10 now gets its own cluster, matching cause 3 exactly, but p9 is still with cause 2's points.
4. DBSCAN, eps = 1.5, minPts = 3. Both clusters are pure, and the two points it could not place, p9 and p10, are exactly the two the truth treats as awkward.

The **Rand index** counts pairs of points: of all $\binom{n}{2}$ pairs, what fraction do the two partitions agree about, either putting both together or both apart? Its problem is that it does not sit at 0 for a random answer. The **adjusted Rand index** subtracts the agreement you would expect by chance, from the row and column totals of the contingency table. In words: count the pairs that both partitions put together, subtract the count expected by chance, and divide by the largest that difference could be.

$$
\mathrm{ARI} = \frac{\sum_{ij} \binom{n_{ij}}{2} - \big[\sum_i \binom{a_i}{2} \sum_j \binom{b_j}{2}\big] \big/ \binom{n}{2}}{\tfrac{1}{2}\big[\sum_i \binom{a_i}{2} + \sum_j \binom{b_j}{2}\big] - \big[\sum_i \binom{a_i}{2} \sum_j \binom{b_j}{2}\big] \big/ \binom{n}{2}}
$$
*n_ij is the count in cell (i,j), a_i the row totals and b_j the column totals. The scikit-learn range is -0.5 to 1, with 1 for identical partitions and about 0 for random labelling at any n and any number of clusters.*

Worked on the first scene, k-means k = 2 at its optimum. The cells are 4, 1, 4 and 1, so $\sum_{ij} \binom{n_{ij}}{2} = 6 + 0 + 6 + 0 = 12$. Row totals 5, 4, 1 give $10 + 6 + 0 = 16$; column totals 4, 6 give $6 + 15 = 21$; and $\binom{10}{2} = 45$.

Of the 45 pairs, 16 are together in the truth and 21 are together in the prediction. If the prediction were random with the same cluster sizes, a pair would be together in both with chance 16/45 times 21/45, so expected agreement is $16 \times 21 / 45 = 7.4667$ pairs. The ceiling is the average of 16 and 21, which is 18.5, so

ARI $= (12 - 7.4667) / (18.5 - 7.4667) = 4.5333 / 11.0333 = 0.4109$.

The plain Rand index for the same table is 0.7111, which sounds much more impressive for the same clustering.

The third metric, **NMI**, comes from information theory. The entropy of a partition, H equals minus the sum of p ln p over its groups, is the average uncertainty about which group a random point falls in; for our causes, with 5, 4 and 1 points, it is 0.943 nats (nats because the log is natural). Mutual information is how much that uncertainty about the cause drops once you know the predicted cluster. NMI divides it by the average of the two partitions' entropies, the scikit-learn default, so it lies between 0 and 1. Ten singletons tell you the cause exactly, so mutual information is the full 0.943, but their own entropy is ln 10 = 2.303, so NMI is 2 times 0.943 over 3.246, which is 0.581.

**Animation: Rand index, ARI and NMI for six candidate clusterings**
1. Unadjusted Rand index. Ten singleton clusters score 0.6444 and the one-cluster answer 0.3556, so the scale has no fixed meaning: 0.64 here is pure chance.
2. ARI. Both degenerate answers now score exactly 0.0, as the chance correction intends, and DBSCAN with its two noise labels scores 0.7469.
3. NMI. The one-cluster answer is 0.0, but ten singletons score 0.5812: unadjusted mutual information rises as you add clusters, so NMI rewards over-splitting.

> **key:** Look at the first two bars. The k = 2 clustering with the *better* inertia, 28.8333, scores ARI 0.4109, while the local optimum with the worse inertia, 30.4167, scores 0.7734. Optimising the objective harder moved the answer away from the truth. Inertia is a proxy, and this is what it means for a proxy to be imperfect: never argue from inertia to correctness.

The noise column hides a second trap. DBSCAN at eps = 1.5 scores ARI 0.7469 when you treat -1 as one more label. If instead you drop the two noise points and score only the eight it clustered, both clusters are perfectly pure and ARI is **1.0000**. Both numbers are defensible, and only one of them is honest on its own: a method can buy a perfect score by abstaining on anything hard. Report the pair, the score and the coverage, or score noise as its own cluster and say so.

> **warn:** Metric caveats, straight from the user guide. ARI and the mutual information scores "require the knowledge of the ground truth classes", which you almost never have at scale. The unadjusted Rand index "is often close to 1.0 even if the clusterings themselves differ significantly". NMI and MI "are not adjusted against chance" and MI "will tend to increase as the number of different labels increases"; the chance-corrected version is the adjusted mutual information, AMI.

One more label-free check, and the most practical one: **stability**. If the structure is real, running the clustering again with a different seed, or on a resample of the data, should give nearly the same partition. Measure the agreement between two runs with ARI, which needs no ground truth when you compare a clustering with another clustering.

On our ten points: take the 45 random seedings of lesson 2, run Lloyd from each, and compute ARI between all 990 pairs of results. The mean is only **0.37**, and only 17 percent of pairs agree exactly. A **bootstrap** check, which reclusters a sample of the ten points drawn with replacement and then labels all ten with `predict`, gives a mean ARI of 0.61 against the full-data answer over 200 resamples. Both say the k = 2 answer is fragile.

**Animation: Agreement between runs, and agreement with the truth**
1. Mean ARI between pairs of runs. Random two-point seeding: 0.37. k-means++ with one start (n_init auto), over 20 seeds: 0.51. k-means++ with 10 starts, keeping the best inertia: 1.00, every run identical.
2. Now the same runs scored against the true causes. The perfectly stable configuration scores ARI 0.41 every time, lower than either unstable one (0.51 and 0.54 on average).

> **warn:** Stability rewards a repeatable answer, not a correct one. With enough restarts k-means finds the k = 2 global optimum every time, so it is perfectly stable, and that optimum is the one that scores ARI 0.41 against the truth. Instability is a useful alarm; stability is not a certificate. Report it next to coverage and, where you have them, labels.

**Quiz:** A clustering of 10000 log lines scores Rand index 0.93 and ARI 0.02 against a hand-labelled sample. What happened?
A. The two metrics measure different things, so this is normal and the result is good
B. The clustering agrees with the labels about as well as a random partition does, and the high Rand index is just the many pairs that any fine-grained split keeps apart
C. The sample is too small for ARI, which needs at least as many labels as clusters
D. ARI must be negative to indicate a problem, so 0.02 still means strong agreement

*Answer:* B. The clustering agrees with the labels about as well as a random partition does, and the high Rand index is just the many pairs that any fine-grained split keeps apart. With many clusters, almost every pair of points is separated in both partitions and counts as agreement, which pushes the raw Rand index up. ARI subtracts that expected agreement, and about 0 means chance level. Trust the chance-corrected number.

**Quiz:** Two pipelines are compared on the same 50000 incidents. A clusters everything and scores silhouette 0.31. B marks 60 percent as noise and scores silhouette 0.78 on the rest. Which conclusion is sound?
A. B found much better clusters, since 0.78 is far above 0.31
B. Neither score means anything without ground truth labels
C. A is better, because a higher coverage always beats a higher silhouette
D. The scores are not comparable, because B is scored on a different and much easier subset of points

*Answer:* D. The scores are not comparable, because B is scored on a different and much easier subset of points. Internal metrics are computed on the points you give them. Dropping the 60 percent that are hardest to place inflates any geometry-based score, so B's 0.78 is a statement about 40 percent of the data. Compare them at equal coverage, or score noise as a cluster. Whether 40 percent coverage is acceptable is a product decision, not a metric one, and internal scores are precisely the scores you can compute without labels.

**Quiz:** You want one number to track nightly as a clustering pipeline changes, with a small hand-labelled sample available. Which choice best survives a change in the number of clusters the pipeline emits?
A. Unadjusted NMI, since it is bounded by 1
B. Inertia, since it is what k-means optimises
C. ARI or AMI, because both are corrected for chance and so do not drift when the number of clusters changes
D. Mean silhouette, since it needs no labels

*Answer:* C. ARI or AMI, because both are corrected for chance and so do not drift when the number of clusters changes. Chance-corrected metrics stay near 0 for random labellings at any number of clusters, so a jump in cluster count does not by itself move them. Unadjusted MI and NMI rise with more clusters, inertia falls with more clusters and is not comparable across different k or different features, and the silhouette also shifts with k and favours compact blobs. Track a chance-corrected external metric plus the coverage.

**Quiz:** Your nightly log clustering gives ARI 0.97 between runs with different seeds. What can you conclude?
A. The result is not an artefact of the seed; whether it matches the real causes still needs labels or human review
B. The clusters match the real failure causes
C. k is correct, because a wrong k is always unstable
D. Nothing at all, since ARI is meaningless without ground truth

*Answer:* A. The result is not an artefact of the seed; whether it matches the real causes still needs labels or human review. High agreement between runs shows the answer is reproducible, which rules out one failure (a lucky or unlucky seed). It does not show correctness: our k = 2 optimum is perfectly stable and still disagrees with the causes. ARI between two clusterings needs no labels, and a wrong k can be very stable.

## Sources

- [Ester, Kriegel, Sander, Xu: A Density-Based Algorithm for Discovering Clusters (DBSCAN), KDD 1996](https://cdn.aaai.org/KDD/1996/KDD96-037.pdf)
- [Arthur and Vassilvitskii: k-means++: The Advantages of Careful Seeding, SODA 2007](https://theory.stanford.edu/~sergei/papers/kMeansPP-soda.pdf)
- [Schubert: Stop using the elbow criterion for k-means (arXiv 2212.12189)](https://arxiv.org/abs/2212.12189)
- [scikit-learn user guide: Clustering, including inertia, DBSCAN, silhouette, ARI and NMI](https://scikit-learn.org/stable/modules/clustering.html)
- [scikit-learn API: KMeans (init, n_init, algorithm lloyd)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- [scikit-learn API: DBSCAN (eps, min_samples includes the point itself)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)
- [scikit-learn API: HDBSCAN (min_cluster_size, eom, allow_single_cluster)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.HDBSCAN.html)
- [How HDBSCAN works: mutual reachability, condensed tree, stability](https://hdbscan.readthedocs.io/en/latest/how_hdbscan_works.html)
- [scikit-learn example: Clustering text documents using k-means](https://scikit-learn.org/stable/auto_examples/text/plot_document_clustering.html)
- [scikit-learn API: silhouette_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html)
- [scikit-learn API: adjusted_rand_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html)
- [scikit-learn user guide: Gaussian mixture models (EM, singularities, BIC)](https://scikit-learn.org/stable/modules/mixture.html)
- [scikit-learn API: GaussianMixture (covariance_type, reg_covar, bic)](https://scikit-learn.org/stable/modules/generated/sklearn.mixture.GaussianMixture.html)
- [Ng: CS229 notes, Mixtures of Gaussians and the EM algorithm (soft versus hard assignments)](https://cs229.stanford.edu/notes2020spring/cs229-notes7b.pdf)
- [Ma and Ng: CS229 notes, The EM algorithm (proof that EM never lowers the log-likelihood)](https://cs229.stanford.edu/notes2020spring/cs229-notes8.pdf)
- [Tibshirani, Walther, Hastie: Estimating the number of clusters via the gap statistic (2001)](https://hastie.su.domains/Papers/gap.pdf)
- [SciPy API: scipy.cluster.hierarchy.linkage (methods, MST algorithm, O(n^2) memory)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html)
- [scikit-learn API: AgglomerativeClustering (linkage, distance_threshold)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)
- [scikit-learn example: Comparing different hierarchical linkage methods on toy datasets](https://scikit-learn.org/stable/auto_examples/cluster/plot_linkage_comparison.html)
- [scikit-learn API: MiniBatchKMeans (batch_size, partial_fit)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.MiniBatchKMeans.html)
- [scikit-learn API: StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)
- [He, Zhu, Zheng, Lyu: Drain, an online log parsing approach with fixed depth tree (ICWS 2017)](https://jiemingzhu.github.io/pub/pjhe_icws2017.pdf)
- [Drain3: online log template miner (README)](https://github.com/logpai/Drain3)
- [hdbscan docs: Outlier detection with GLOSH](https://hdbscan.readthedocs.io/en/latest/outlier_detection.html)
