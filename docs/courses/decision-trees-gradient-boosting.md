# Decision trees, random forests and gradient boosting

How trees choose splits, why deep trees overfit, how bagging and random forests cut variance, how gradient boosting and XGBoost cut bias, and how to tune them on real tabular data.

ML foundations · Foundation · 15 lessons · about 175 minutes · https://devdump.katkode.com/courses/decision-trees-gradient-boosting

Why it matters: Tree ensembles are still the strongest default for tabular data.

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Compute Gini, entropy and variance-reduction split scores by hand and find the best threshold with a sorted sweep
- Explain why fully grown trees overfit and control them with leaf minimums and cost-complexity pruning
- Derive why bagging cuts variance down to a floor of rho times sigma squared and how random features lower rho
- Tell impurity importance from permutation importance and spot the high-cardinality bias
- Run gradient boosting by hand as gradient descent on predictions for squared error and log loss
- Compute XGBoost leaf weights and split gains from gradient and hessian sums
- Explain histogram split finding, leaf-wise growth and missing-value directions in modern libraries
- Tune boosted trees with learning rate, tree size, subsampling and early stopping, and know when trees lose

## Lesson 1: A decision tree is a sequence of yes or no questions

A subscription company wants to guess which customers will cancel (**churn**) next month. It has ten past customers, A to J, and two facts about each: how many times they called support last month (`calls`) and how many months they have been a customer (`tenure`). Five of the ten churned.

A linear model from *ML fundamentals: loss, gradient descent, overfitting* would weigh the two numbers and add them. A **decision tree** does something more like a support agent's checklist: it asks one question about one feature, then a follow-up question that depends on the answer, until it reaches a verdict.

**Animation: Ten past customers (the running example of this course)**
1. The raw table. Nothing obviously separates churners from stayers at a glance.
2. Question 1: more than 2.5 support calls? C, E, G and I said yes, and all four churned.
3. Among the six with at most 2 calls, only B churned. Question 2: tenure of 5 months or less? Only B says yes.
4. Two questions sort all ten customers correctly: 4 churners via calls, 1 via short tenure, 5 stayers.

Written as a picture, those questions form a **tree** drawn upside down. The top question is the **root**. Each question is an internal **node** that tests one feature against a **threshold** (a cut point such as 2.5) and sends the example left (yes) or right (no). The end points are **leaves**, and each leaf stores a prediction: here a class, more generally a class probability or a number. The **depth** of a tree is the number of questions on its longest root-to-leaf path; this tree has depth 2.

**Animation: The tree learned from the ten customers, and a new customer walking it**
1. Three leaves, two questions. Each leaf remembers which training customers landed there.
2. New customer K: 1 call, 3 months of tenure. 1 <= 2.5 is true, so K goes left.
3. 3 <= 5 is true, so K lands in the leaf that holds B and is predicted to churn. Prediction cost: two comparisons.
4. Customer L: 4 calls. One question is enough: L goes right to the all-churn leaf. Different customers can need different numbers of questions.

Geometrically, every question cuts the feature space with a line parallel to an axis. The root cuts the (calls, tenure) plane at calls = 2.5; the second question cuts only the left half at tenure = 5. The leaves are therefore axis-aligned rectangles, and the tree predicts one constant inside each. scikit-learn's documentation calls a tree "a piecewise constant approximation" for exactly this reason.

Two properties fall out immediately. Prediction is cheap: one comparison per level, so a balanced tree over n training rows answers in about $\log_2 n$ comparisons. And the model is readable: you can print the rules and check them against domain knowledge, which is why scikit-learn calls trees a "white box" model.

The hard part is **learning** the tree: which feature to ask about, at which threshold, in which order, and when to stop. The next three lessons build that algorithm. The rest of the course explains why single trees are rarely used alone and how **random forests** and **gradient boosting** combine hundreds of them into the strongest default models for tabular data.

> **key:** A decision tree routes each example through a sequence of single-feature threshold questions to a leaf, and predicts that leaf's stored value. Its leaves are axis-aligned boxes in feature space, so its prediction is piecewise constant.

> **warn:** A tree is not a flowchart someone wrote by hand. The questions, their order and the thresholds are all learned from data, and a different sample of customers can produce a different tree (lesson 6).

**Quiz:** A depth-2 tree with all leaves filled can have at most how many leaves, and how many comparisons does one prediction cost at most?
A. 2 leaves, 4 comparisons
B. 3 leaves, 3 comparisons
C. 4 leaves, 2 comparisons
D. 4 leaves, 4 comparisons

*Answer:* C. 4 leaves, 2 comparisons. Each question splits a node in two, so a perfect binary tree (every level full) of depth d has $2^d$ leaves: 4 for depth 2. A prediction follows one path from root to leaf, asking one question per level: at most 2 comparisons. Our churn tree has only 3 leaves because the right branch stopped early.

**Quiz:** Why is the region a leaf covers always a rectangle (a box in higher dimensions) whose sides are parallel to the axes?
A. Because every question compares one feature with a threshold, which cuts space along a line parallel to an axis
B. Because features are always scaled to [0, 1] first
C. Because leaves average the training points inside them
D. Because trees are only used with two features

*Answer:* A. Because every question compares one feature with a threshold, which cuts space along a line parallel to an axis. A test like calls <= 2.5 is a cut perpendicular to the calls axis. Intersecting several such cuts along a path gives a box. This is why trees need many steps to draw a diagonal boundary, as lesson 6 measures.

## Lesson 2: Scoring a split: Gini impurity and entropy

To learn the root question, the algorithm tries candidate questions and needs a number that says how good each one is. Intuition: a good question produces groups that are each mostly one class. A node holding 5 churners and 5 stayers is maximally mixed; a node holding 4 churners and 0 stayers is **pure**. An **impurity** function $H$ turns "how mixed is this node" into a number that is 0 for a pure node and largest for an even mix.

Let $p_k$ be the fraction of the node's examples in class k. The two standard choices, both offered by scikit-learn (Gini is its default), are:

- **Gini impurity**: $H = \sum_k p_k(1 - p_k) = 1 - \sum_k p_k^2$. It is the error rate you would get by labelling the node's examples at random in proportion to the class fractions (Hastie, Tibshirani and Friedman, *Elements of Statistical Learning*, section 9.2.3).
- **Entropy**: $H = -\sum_k p_k \log_2 p_k$, measured in bits. Weighting leaf entropies by leaf size gives the log loss (cross-entropy) of the tree's leaf probabilities, up to the base of the logarithm, as the scikit-learn documentation derives. Quinlan's ID3 trees choose splits by this entropy decrease, and C4.5 by a normalized version of it (the gain ratio).

**Animation: Impurity of a two-class node as the churn fraction p varies**
1. Gini: 0 at p = 0 and p = 1 (pure), peak 0.5 at p = 0.5 (even mix). Our root node, 5 of 10 churners, scores the maximum 0.5.
2. Entropy has the same shape, scaled to a peak of 1 bit. Both are smooth and strictly curved, which matters for the next point.
3. The plain error rate min(p, 1-p) is a tent with straight sides. Straight sides make it blind to some useful splits, as the quiz below shows.

A split sends $n_L$ of the node's $n$ examples left and $n_R$ right. Its score is the size-weighted impurity of the two children, and the algorithm picks the split $\theta$ (a feature and a threshold) that minimizes it. Equivalently, it maximizes the **impurity decrease** $H(\text{parent}) - G$, called **information gain** when $H$ is entropy.

$$
G(\theta) = \frac{n_L}{n} H(\text{left}) + \frac{n_R}{n} H(\text{right}), \qquad \theta^* = \arg\min_\theta G(\theta)
$$
*The split criterion in scikit-learn's decision-tree documentation (section 1.10.7). The weights matter: a tiny pure child should not count as much as a large one.*

Work it for the root question calls <= 2.5. Left: 6 customers, 1 churner, so $p = 1/6$ and Gini $= 1 - (1/6)^2 - (5/6)^2 = 0.278$. Right: 4 customers, all churners, Gini 0. Weighted: $0.6 \times 0.278 + 0.4 \times 0 = 0.167$, down from 0.5 at the root: an impurity decrease of 0.333.

Now tenure <= 5. Left: B, C, G, all churners, Gini 0. Right: 7 customers with 2 churners (E and I), Gini $= 1 - (2/7)^2 - (5/7)^2 = 0.408$. Weighted: $0.7 \times 0.408 = 0.286$. Worse than the calls split, even though it also produces a pure child.

**Animation: Weighted child impurity of ten candidate root splits (lower is better)**
1. Weighted Gini. calls <= 2.5 wins clearly at 0.167; tenure <= 5 and calls <= 3.5 tie for second at 0.286. The root node itself scores 0.5.
2. Weighted entropy (bits; root = 1.0). The numbers differ but the ranking is the same: calls <= 2.5 at 0.390, an information gain of 0.61 bits.
3. Weighted misclassification rate. It also picks calls <= 2.5 (0.1), but it scores calls <= 0.5 and calls <= 1.5 the same (0.3) though the first creates a pure child.

Gini and entropy almost always choose the same split; scikit-learn's default for classification is `criterion="gini"`, and `"entropy"` or `"log_loss"` select entropy. For **regression** trees, where the target is a number, the impurity of a node is the variance of its targets (the mean squared error around the node's mean), the leaf predicts that mean, and the split criterion becomes a **variance reduction**. Lesson 3 computes one.

**Quiz:** A node has 400 examples of each class. Split A makes children (300, 100) and (100, 300). Split B makes (200, 400) and (200, 0). Both misclassify 25 percent. Which does Gini prefer?
A. A, because its children are the same size
B. Neither: equal error means equal Gini
C. A, weighted Gini 0.333 against 0.375 for B
D. B, weighted Gini 0.333 against 0.375 for A

*Answer:* D. B, weighted Gini 0.333 against 0.375 for A. A: each child has Gini $2 \times 0.75 \times 0.25 = 0.375$, weighted 0.375. B: the big child has Gini $2 \times \tfrac13 \times \tfrac23 = 0.444$ at weight 0.75, the pure child 0: total 0.333. Gini rewards the pure node, which further splits can build on. This is the example ESL uses to argue for Gini or entropy over error rate when growing trees.

**Quiz:** Why are the child impurities weighted by $n_L/n$ and $n_R/n$ rather than simply averaged?
A. Because Gini is only defined for nodes with more than one example
B. Weighting makes the score equal to the average impurity per example, so a pure child of 1 example cannot outvote a mixed child of 99
C. To make the score independent of the number of classes
D. Because scikit-learn stores children in sorted order

*Answer:* B. Weighting makes the score equal to the average impurity per example, so a pure child of 1 example cannot outvote a mixed child of 99. With a plain average, splitting off one example into a pure leaf would halve the score even though 99 percent of the data is as mixed as before. Weighting by size measures impurity per training example.

## Lesson 3: Finding the best threshold: sort once, scan once

Which thresholds are worth trying? Between two neighbouring sorted values every threshold sends the same examples left, so only one candidate per gap matters. scikit-learn tries the **midpoints between sorted distinct values**: for calls, whose distinct values are 0, 1, 2, 3, 4, 5, 6, the candidates are 0.5, 1.5, ..., 5.5. A feature with n distinct values has n - 1 candidates.

Recomputing both children's class counts for every candidate would cost $O(n)$ per candidate and $O(n^2)$ per feature. The standard trick is to **sort the examples by the feature once and sweep left to right**, moving one example at a time from the right child to the left child and updating running counts. Each candidate then costs $O(1)$, and the whole feature costs $O(n \log n)$ for the sort plus $O(n)$ for the sweep. Equal values are skipped, because no threshold can separate them.

**Animation: Sweeping the calls feature, sorted: values 0 0 1 1 2 2 3 4 5 6**
1. Sort by calls. Sorted churn labels: 0 0 1 0 0 0 1 1 1 1 (A F B H D J G C E I). Totals: n = 10, pos = 5.
2. i = 0: A moves left. Next value is also 0, so no threshold fits between them: skip.
3. i = 1: F moves left; gap 0 to 1, threshold 0.5. Left 2 with 0 churners (Gini 0), right 8 with 5 (Gini 0.469). Score 0.375: best so far.
4. i = 3: threshold 1.5. Left 4 with 1 churner (B), right 6 with 4. Score 0.417, worse; the best threshold stays at 0.5 (score 0.375).
5. i = 5: threshold 2.5. Left 6 with 1 churner (Gini 0.278), right 4 with 4 (Gini 0). Score 0.167: new best.
6. The remaining thresholds 3.5, 4.5 and 5.5 score 0.286, 0.375 and 0.444. The sweep returns (0.167, 2.5) after one pass.

```
import numpy as np

def best_split(x, y):
    """Best threshold on one feature by weighted Gini (binary y)."""
    order = np.argsort(x)
    xs, ys = x[order], y[order]
    n, pos = len(y), y.sum()
    left_n = left_pos = 0
    best = (1.0, None)
    for i in range(n - 1):
        left_n += 1
        left_pos += ys[i]
        if xs[i] == xs[i + 1]:
            continue                      # no threshold between equal values
        right_n, right_pos = n - left_n, pos - left_pos
        gl = 1 - (left_pos / left_n) ** 2 - (1 - left_pos / left_n) ** 2
        gr = 1 - (right_pos / right_n) ** 2 - (1 - right_pos / right_n) ** 2
        g = (left_n * gl + right_n * gr) / n
        if g < best[0]:
            best = (round(float(g), 4), float(xs[i] + xs[i + 1]) / 2)
    return best

calls = np.array([0, 1, 4, 2, 5, 0, 3, 1, 6, 2])
tenure = np.array([30, 4, 2, 24, 15, 6, 3, 40, 36, 10])
churn = np.array([0, 1, 1, 0, 1, 0, 1, 0, 1, 0])
print("calls ", best_split(calls, churn))
print("tenure", best_split(tenure, churn))
```
*The complete split finder. Running it prints: calls (0.1667, 2.5) and tenure (0.2857, 5.0). The node then splits on whichever feature scored lower: calls.*

**Regression trees** use the same sweep with different running totals. For squared error, a node's impurity times its size is the sum of squared deviations from its mean, $\sum y^2 - (\sum y)^2 / n$, so keeping running sums of $y$ and $y^2$ on each side is enough.

A six-house example, reused in lesson 10: sizes 50, 60, 80, 100, 120 and 150 square metres, prices 160, 190, 200, 290, 300 and 420 (thousand USD). The mean is 260 and the mean squared error around it is 7,767. The best split is size <= 90: the left leaf predicts 183.3, the right leaf 336.7, and the mean squared error drops to 1,889. A regression leaf predicts the **mean** of its training targets, because the mean minimizes squared error.

Putting the pieces together, the cost of choosing one split at a node with n examples and d features is $O(d\, n \log n)$ when you sort at every node. scikit-learn's documentation states this bound and notes that implementations which keep the sorted order between nodes avoid re-sorting. A tree's total cost adds this up over its nodes. Histogram methods (lesson 14) remove the sort altogether by bucketing each feature into at most 255 bins once, before training starts.

> **tip:** Thresholds are midpoints between observed values, so trees never look at feature magnitudes beyond their order. Lesson 6 turns this into a practical rule: monotone transforms such as log or standardization do not change how a tree partitions the training rows.

> **key:** Split search = for each feature, sort, sweep once with running class counts (or running sums for regression), score every gap between distinct values, keep the best. Then pick the best feature.

**Quiz:** A feature has 1,000 rows but only 3 distinct values. How many thresholds does the exact splitter evaluate for it?
A. 999
B. 2
C. 1,000
D. 3

*Answer:* B. 2. Only gaps between distinct sorted values can separate examples, so 3 distinct values give 2 candidate thresholds. The sweep still walks all 1,000 rows to keep counts, but skips the equal-value positions.

**Quiz:** In the sweep, why does moving one example from right to left cost O(1) instead of recounting both children?
A. Because Gini only looks at the first example
B. Because the data is binary
C. Because only that example's label changes the running counts: add it to the left totals and subtract it from the right totals
D. Because numpy vectorizes the loop

*Answer:* C. Because only that example's label changes the running counts: add it to the left totals and subtract it from the right totals. The children's statistics are sums over their examples. Moving one example changes each sum by that example's contribution, so both impurities can be recomputed from the updated counts in constant time.

## Lesson 4: Growing a full tree greedily, and where greed fails

One split is not a tree. The learning algorithm, called **recursive partitioning**, applies the split search to the root, then to each child, then to their children, and so on. At every node it takes the locally best split and never revisits the decision. That makes it a **greedy** algorithm.

scikit-learn implements an optimized version of **CART** (Classification And Regression Trees, Breiman et al. 1984), which always makes binary splits. Its documentation also describes the older family by Ross Quinlan: ID3 (1986) split categorical features into many branches by information gain, and C4.5 extended it to numeric features.

**Animation: Recursive partitioning on the ten customers**
1. Start: one node holding everything. Search all features and thresholds (lesson 3).
2. Best root split: calls <= 2.5 (weighted Gini 0.167). Two children appear.
3. The right child is pure. A pure node cannot be improved, so it becomes a leaf.
4. Recurse on the left child with only its 6 customers. Best split there: tenure <= 5, weighted Gini 0 (tenure <= 8 scores 0.167).
5. All leaves are pure: training error 0. scikit-learn with default settings builds exactly this tree (depth 2, 3 leaves).

**When does recursion stop?** By default scikit-learn keeps splitting until leaves are pure or cannot be split. It also accepts **stopping rules**, also called pre-pruning:

- `max_depth`: no node deeper than this.
- `min_samples_split`: do not split a node with fewer examples (default 2).
- `min_samples_leaf`: every child must keep at least this many examples (default 1).
- `max_leaf_nodes`: grow best-first and stop at this many leaves.
- `min_impurity_decrease`: split only if the weighted impurity drops at least this much.

Lesson 5 shows how much these matter on real data.

**Why greedy?** Finding the best tree of a given size is NP-complete under several definitions of best, as scikit-learn's documentation notes, so exact search is hopeless beyond toy sizes. Greedy growth is fast and usually good. Its blind spot is any pattern where no single split helps on its own but a pair of splits helps a lot.

**Predict:** Four points: (0,0) and (1,1) are class 0, (0,1) and (1,0) are class 1 (the XOR pattern). What is the weighted Gini of the best possible single split, and what would a rule "stop when no split lowers impurity" do?

*Answer:* Every split, on either feature, leaves one point of each class on each side: weighted Gini $0.5$, exactly the root's 0.5. No split helps by itself, so a rule that requires an impurity decrease would stop at the root and predict one class for all four points (50 percent accuracy). Yet two levels of splits classify XOR perfectly. We checked scikit-learn: its default settings still make the zero-gain split and the second level then solves it, but with `max_depth=1` it scores 0.5. XOR, parity and multiplexer functions are the examples scikit-learn's documentation lists as hard for trees.

**Animation: XOR: the root split gains nothing, the second level gains everything**
1. Root: 2 of each class, Gini 0.5.
2. Split on b <= 0.5: left holds (0,0) and (1,0) with classes 0 and 1. Still 50/50 on both sides: weighted Gini 0.5, gain 0.
3. Second level, split each side on a <= 0.5: every leaf now holds one point. Gini 0 everywhere. The gain appears only after two moves.

Two practical consequences follow. First, pre-pruning with a strict "must improve now" rule can stop too early, which is why ESL (section 9.2.2) recommends growing a large tree and pruning it back afterwards (lesson 5). Second, depth controls which **feature interactions** a tree can express: a depth-1 tree (a **stump**) uses one feature at a time, so an ensemble of stumps is an additive model with no interactions. This returns as a tuning rule for boosting in lesson 12.

> **key:** Trees are grown top-down by greedy recursive partitioning: best split now, recurse on each child, stop at purity or a stopping rule. Greedy growth is fast but can miss splits whose value only appears one level later.

**Quiz:** Splitting the left child (6 customers, 1 churner) on tenure <= 8 gives left {B, F} and right {A, D, H, J}. What is its weighted Gini?
A. 0.167
B. 0
C. 0.278
D. 0.25

*Answer:* A. 0.167. Left {B, F}: one churner of 2, Gini 0.5. Right: 0 churners of 4, Gini 0. Weighted: $\tfrac{2}{6} \times 0.5 = 0.167$. The tenure <= 5 split reaches 0 by isolating B alone, so it wins.

**Quiz:** You set `min_impurity_decrease` to a small positive value to keep trees small. On which kind of data is this most likely to hurt?
A. Data where one feature alone predicts the target
B. Data with only numeric features
C. Data with many rows
D. Data where the signal is an interaction such as XOR, whose first split shows no gain

*Answer:* D. Data where the signal is an interaction such as XOR, whose first split shows no gain. An interaction pattern can make the first split look useless even though it enables a perfect second split. A rule that demands immediate improvement never takes that first step.

## Lesson 5: Deep trees overfit: depth limits, leaf sizes and pruning

Ten customers are too few to see overfitting, so from here on the course also uses a real dataset: **California housing**, shipped with scikit-learn. Each of its 20,640 rows is a census block group from the 1990 US census, with 8 numeric features (median income `MedInc`, house age, average rooms, average bedrooms, population, average occupancy, latitude, longitude). The target is the median house value in units of 100,000 USD. We hold out a random 20 percent (4,128 rows) as a test set and train on the other 16,512.

For reference: always predicting the training mean (2.07) gives a test **RMSE** (root mean squared error, in the target's units) of 1.142, and linear regression gets 0.727, an error of about 72,700 USD. Now grow regression trees of increasing depth. A tree with no depth limit keeps splitting until every leaf is pure, which on this data means 15,843 leaves for 16,512 rows and a depth of 33.

```
import numpy as np
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeRegressor

X, y = fetch_california_housing(return_X_y=True)
Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, random_state=0)
rmse = lambda a, b: np.sqrt(np.mean((a - b) ** 2))

for depth in [2, 4, 8, 12, 20, None]:
    t = DecisionTreeRegressor(max_depth=depth, random_state=0).fit(Xtr, ytr)
    print(f"depth={depth}  leaves={t.get_n_leaves():5d}  "
          f"train={rmse(t.predict(Xtr), ytr):.3f}  test={rmse(t.predict(Xte), yte):.3f}")
```
*Training and test RMSE as the depth limit grows. The output follows.*

```
depth=2  leaves=    4  train=0.855  test=0.871
depth=4  leaves=   16  train=0.739  test=0.773
depth=8  leaves=  237  train=0.573  test=0.668
depth=12  leaves= 1898  train=0.370  test=0.671
depth=20  leaves=12395  train=0.068  test=0.727
depth=None  leaves=15843  train=0.000  test=0.735
```

**Animation: Decision tree on California housing: RMSE versus depth limit**
1. Training RMSE falls steadily to exactly 0: an unlimited tree memorizes every training row.
2. Test RMSE falls until depth 8 to 10 (0.668), then rises back to 0.735: worse than linear regression. The classic U shape from the prerequisite course.

In the language of *ML fundamentals: loss, gradient descent, overfitting* (lesson 7), a deep tree has low bias and high variance: its leaves hold a handful of rows each, so their means chase noise. Limiting depth is one dial. A better one is often `min_samples_leaf`, which forbids tiny leaves but lets the tree go deep where data is dense. With `min_samples_leaf=20` the tree has 643 leaves, reaches depth 16 and scores a test RMSE of **0.612**, better than any depth limit we tried (the best, depth 8, gave 0.668) and than `min_samples_leaf` of 5 (0.639) or 50 (0.638).

**Post-pruning** grows a big tree first and then cuts it back, so splits that only pay off one level down (lesson 4) are kept. The standard method is **minimal cost-complexity pruning** from the CART book. For a tree $T$ with $|T|$ leaves and total training impurity $R(T)$, it minimizes a penalized cost. scikit-learn's $R(T)$ is the sample-weighted impurity of the leaves, and the penalty strength is the parameter `ccp_alpha`.

$$
R_\alpha(T) = R(T) + \alpha\,|T|, \qquad \alpha_{\text{eff}}(t) = \frac{R(t) - R(T_t)}{|T_t| - 1}
$$
*Left: the cost-complexity measure. Right: for an internal node t with subtree T_t, the alpha at which collapsing t into a leaf costs nothing. The node with the smallest alpha_eff is the weakest link and is pruned first.*

Work it on the churn tree, where $R$ is the weighted Gini. The left node (6 customers, Gini 0.278) has $R(t) = 0.6 \times 0.278 = 0.167$; its two leaves are pure, so $R(T_t) = 0$ and $\alpha_{\text{eff}} = 0.167 / (2 - 1) = 0.167$. The root has $R = 0.5$, three pure leaves below, so $\alpha_{\text{eff}} = 0.5 / 2 = 0.25$. The left node is the weakest link. After pruning it, the root's subtree has 2 leaves with $R = 0.167$, so its new $\alpha_{\text{eff}} = (0.5 - 0.167)/1 = 0.333$. scikit-learn's `cost_complexity_pruning_path` returns exactly the alphas 0, 0.167 and 0.333.

**Animation: Cost-complexity pruning on California housing (5-fold CV)**
1. Training RMSE rises as alpha grows, because leaves are removed: 15,843 leaves at alpha 0, 1,015 at 1e-4, 345 at 3e-4, 97 at 1e-3 and 12 at 1e-2.
2. Cross-validated RMSE: 0.739 unpruned, best 0.652 to 0.653 at alpha 3e-4 to 1e-3, then 0.758 when pruned to 12 leaves. Choose alpha by CV, never by the test set.
3. Test RMSE, looked at only after choosing: CV picks alpha 1e-3 (97 leaves), which scores 0.666; the near-tied 3e-4 (345 leaves) scores 0.656. Either way pruning recovers most of the gap from the unpruned tree (0.735).

> **warn:** Our depth sweep plotted test error to show the U shape. When you actually choose depth, `min_samples_leaf` or `ccp_alpha`, use a validation set or cross-validation (prerequisite course, lesson 10) and touch the test set once.

> **key:** A fully grown tree memorizes its training set. Control its size with stopping rules (max_depth, min_samples_leaf) or grow then prune with cost-complexity pruning, and pick the strength by cross-validation. Even then, one tree here reaches only about 0.61 to 0.66 RMSE.

**Quiz:** In the churn tree, why is the left internal node pruned before the root?
A. Because it is deeper
B. Because it has fewer training examples
C. Because its alpha_eff (0.167) is smaller than the root's (0.25): collapsing it costs the least impurity per leaf removed
D. Because its leaves are pure

*Answer:* C. Because its alpha_eff (0.167) is smaller than the root's (0.25): collapsing it costs the least impurity per leaf removed. Weakest-link pruning collapses the internal node whose removal increases training impurity least per leaf saved, which is the smallest alpha_eff. Depth and size matter only through that ratio.

**Quiz:** A tree with `min_samples_leaf=20` beats every `max_depth` setting we tried on California housing. What is the most plausible reason?
A. It allows deep splits where data is dense while forbidding the tiny, noisy leaves that a depth limit cannot target
B. min_samples_leaf removes the need for a test set
C. It makes the tree linear
D. It always produces fewer leaves than max_depth=8

*Answer:* A. It allows deep splits where data is dense while forbidding the tiny, noisy leaves that a depth limit cannot target. Depth limits cut every branch at the same level, including well-populated ones that deserve more splits. A minimum leaf size limits variance directly, leaf by leaf. (It produced 643 leaves, more than depth 8's 237.)

## Lesson 6: What trees do well and badly: scale, extrapolation, instability

Before combining trees, it pays to know the habits of a single one, because ensembles inherit most of them. Start with a good one. A split only asks whether a value is above or below a threshold, so a tree depends on the **order** of each feature's values, not their spacing. Any strictly increasing transform (log, square root, standardizing to mean 0 and variance 1) leaves the sorted order and therefore the training partition unchanged.

We checked: a depth-6 tree trained on California housing with `MedInc` replaced by `log(MedInc)` makes identical predictions on all 16,512 training rows and all 4,128 test rows (test RMSE 0.706 both times). Only a test value falling between two neighbouring training values could go the other way, because thresholds are midpoints in the transformed scale. Contrast this with gradient descent on a linear model, where the prerequisite course showed feature scaling changes how fast training converges. Trees need no scaling, and outliers in a feature only affect which side of a threshold they fall on. Outliers in the target are a different story: squared-error leaves and boosting chase them (lesson 11).

Now three weaknesses. **One: no extrapolation.** A leaf predicts the mean of the training targets that reached it, so a tree can never predict outside the range of training targets, and beyond the range of training inputs it repeats the value of the outermost leaf. Train a depth-2 tree on $y = 2x$ for $x$ from 0 to 10 (21 points). It learns four steps, and at $x = 12$, 15 or 20 it still predicts 17.5.

**Animation: A depth-2 regression tree fitted to y = 2x on x in [0, 10]**
1. Inside the training range the tree is a staircase: leaves predict 2, 7, 12 and 17.5, the means of the y values in each step.
2. Past x = 10 the truth keeps rising to 40 at x = 20, but the tree stays at 17.5 forever. A deeper tree only makes the steps finer; it never extrapolates.

This matters whenever test data drifts beyond training data: prices that rise over time, a sensor in a new regime. The time-series course (*Time-series forecasting: baselines, ARIMA, intervals and ML models*) works around it by having tree models predict differences from a baseline instead of raw levels.

**Two: diagonal boundaries are expensive.** Every leaf is an axis-aligned box, so a boundary like $x_1 > x_2$ must be approximated by a staircase. On 1,000 random points in the unit square labelled by $x_1 > x_2$, test accuracy is 0.734 at depth 1, 0.857 at depth 2, 0.949 at depth 4 (14 leaves), 0.969 at depth 6 (27 leaves) and 0.968 fully grown (32 leaves), while logistic regression, which draws one straight line, scores 0.985.

**Animation: Test accuracy on the diagonal boundary x1 > x2 (1,000 training points)**
1. The tree needs 14 to 32 boxes to approximate one line and still trails a linear model. Lesson 15 returns to this when asking when trees lose.

**Three: instability.** Small changes in the training data can change a split near the top, and everything below it changes too. scikit-learn's documentation lists this among the main disadvantages of trees. On a dataset as large as California housing the top splits are fairly stable: depth-3 trees on ten random 90 percent subsamples all choose `MedInc` near 5.0 to 5.1 at the root, but two of the ten replace a bottom split with a different feature. The predictions of deep trees are what really move.

**Animation: Prediction spread across 30 bootstrap resamples (500 test rows)**
1. Average standard deviation of a test row's prediction across 30 trees, each trained on a bootstrap resample: 0.150 for depth 3, 0.478 for a fully grown tree (in units of 100,000 USD). That spread is variance.

Deep trees are therefore **low bias, high variance**: they can fit almost anything, but what they fit depends heavily on the sample. That is the weakness the next two lessons exploit. Averaging many deep trees cancels much of the variance (bagging, random forests), and adding many shallow trees removes bias step by step (boosting).

Two data-handling notes. Since version 1.3, scikit-learn trees accept missing values (NaN): for each candidate threshold the splitter tries sending all missing values left and then right, and keeps the better option. Recent scikit-learn versions (1.10 onward) also let trees split categorical features directly via `categorical_features` (at most 255 categories; binary classification and single-output regression only), sending a group of categories left and the rest right; lesson 14 explains the sorting trick that makes such splits cheap.

> **key:** Trees ignore feature scale, and monotone transforms leave their training partition unchanged, but they cannot extrapolate, they approximate diagonal boundaries with staircases, and deep trees have high variance. Ensembles are designed around that last fact.

> **warn:** "Trees handle anything without preprocessing" is only half true. Scaling is unnecessary, but a target with a trend, a boundary along a combination of features, or a feature you could have engineered (a ratio, a difference) still helps or hurts a tree a lot.

**Quiz:** A tree is trained on house sales from 2015 to 2020, when prices ranged up to 900 (thousand USD). In 2024 similar houses sell for 1,100. What will it predict for them?
A. About 1,100, since it saw the features before
B. It raises an error for out-of-range features
C. Exactly the training mean
D. At most around 900: a leaf can only predict an average of training targets

*Answer:* D. At most around 900: a leaf can only predict an average of training targets. Every leaf stores a mean of training targets, so predictions are bounded by the training target range. New inputs beyond the training range land in an outermost leaf and get its value.

**Quiz:** You standardize every feature (subtract the mean, divide by the standard deviation) before training a decision tree. What changes?
A. The tree becomes more accurate because gradients are better conditioned
B. The training partition and the predictions stay the same; only printed threshold values change
C. The tree becomes less accurate because outliers are amplified
D. The splits move to the median of each feature

*Answer:* B. The training partition and the predictions stay the same; only printed threshold values change. Standardizing is a strictly increasing transform, so the sorted order of each feature and every possible partition are unchanged. Thresholds are reported in the new units. Unlike gradient descent, split search has no conditioning to improve.

## Lesson 7: Bagging: averaging trees grown on bootstrap samples

If one deep tree's prediction swings by about 0.48 from sample to sample, the obvious fix is to average many trees trained on different samples. The catch: you only have one training set. Leo Breiman's **bagging** (bootstrap aggregating, 1996) simulates new training sets with the **bootstrap**: draw n rows from your n rows **with replacement**, so some rows appear several times and others not at all. Grow a full tree on each bootstrap sample, then average the trees' predictions (regression) or take a vote (classification).

How much of the data does one bootstrap sample contain? A given row is missed by one draw with probability $1 - 1/n$, so by all n draws with probability $(1 - 1/n)^n$, which tends to $e^{-1} \approx 0.368$. Each sample therefore contains about 63.2 percent of the distinct rows (ESL, section 7.11). For n = 10 the fraction is 0.651, for n = 100 it is 0.634, for our 16,512 rows 0.632; one actual bootstrap draw contained 63.0 percent.

**Animation: One bootstrap sample of the ten customers (drawn with replacement)**
1. A real draw of 10 rows with replacement (numpy, seed 0): A three times, I twice, five others once. The counts always add up to n = 10.
2. E, H and J were never drawn: they are this tree's out-of-bag rows, 3 of 10 here. On average about 36.8 percent of rows are out of bag.

Why does averaging help, and how much? Suppose each tree's prediction at a point has variance $\sigma^2$ and any two trees' predictions have correlation $\rho$. The variance of the average of $B$ such trees is given in ESL as equation 15.1. Averaging also leaves the **bias** unchanged, because every bootstrap tree has the same expected prediction. So bagging can only reduce variance, and it works best on low-bias, high-variance learners: deep trees.

$$
\operatorname{Var}\Big(\frac{1}{B}\sum_{b=1}^{B} T_b(x)\Big) = \rho\,\sigma^2 + \frac{1-\rho}{B}\,\sigma^2
$$
*Variance of an average of B identically distributed predictions with pairwise correlation rho. The second term vanishes as B grows; the first does not.*

**Animation: Variance of an average of B trees (each with variance 1)**
1. Independent trees (rho = 0): variance falls like 1/B, toward 0.
2. rho = 0.45, about what we measure for bagged trees on California housing below: the curve flattens near 0.45 after a few dozen trees.
3. rho = 0.9: averaging barely helps. The correlation, not the number of trees, sets the floor. Random forests (next lesson) attack rho directly.

Measured on California housing: one fully grown bagged tree scores test RMSE 0.744. Averaging 2 trees gives 0.630, 5 give 0.553, 10 give 0.527, 50 give 0.514, and 200 give **0.512**, down from 0.735 for the single unpruned tree of lesson 5 and well past the best pruned tree (about 0.61 to 0.66). The curve is flat after a few dozen trees, as the formula predicts.

**Animation: Bagged trees on California housing: test RMSE versus number of trees**
1. Most of the gain arrives within 10 to 25 trees; from 50 to 200 trees the RMSE moves only from 0.514 to 0.512. More trees never hurt accuracy, they just cost time.

Bagging also comes with a free validation estimate. Each row is out of bag for about a third of the trees, so you can predict it using only those trees, which never saw it. Averaging those errors gives the **out-of-bag (OOB) error**. Breiman cites evidence that it is as accurate as a test set of the same size as the training set. Here the OOB RMSE of the 200-tree ensemble is 0.510, against a test RMSE of 0.512. In scikit-learn, set `oob_score=True`.

> **key:** Bagging trains each tree on a bootstrap sample (about 63 percent distinct rows) and averages. It keeps the bias of a deep tree and cuts its variance, down to a floor of rho times sigma squared set by how correlated the trees are. Out-of-bag rows give a nearly free validation estimate.

> **warn:** Bagging does not help stable, low-variance models. ESL notes that bagging a linear estimate such as the sample mean leaves it unchanged. It pays off for flexible models whose fits swing with the sample.

**Quiz:** Bagged trees reach correlation rho = 0.45 and single-tree variance sigma squared = 1 at some point. Roughly what is the variance of the average of 1,000 trees?
A. 0.001
B. 0.45
C. 0.00045
D. 1.0

*Answer:* B. 0.45. $\rho\sigma^2 + (1-\rho)\sigma^2/B = 0.45 + 0.55/1000 \approx 0.4506$. The correlated part never averages away, which is why lowering rho matters more than adding trees past a point.

**Quiz:** Why is the OOB error a fair estimate of test error even though every row was used in training?
A. Because bootstrap samples are larger than the training set
B. Because trees are pruned before OOB evaluation
C. Because each row's OOB prediction averages only the trees whose bootstrap sample did not contain that row
D. Because OOB uses a separate 20 percent split

*Answer:* C. Because each row's OOB prediction averages only the trees whose bootstrap sample did not contain that row. For each row, only the trees that never saw it vote. Those trees treat it exactly like new data. The OOB prediction uses about a third of the trees, so it is slightly pessimistic for small ensembles.

## Lesson 8: Random forests: decorrelating trees with random features

Bagged trees are strongly correlated for a simple reason: if one feature is the best splitter, nearly every bootstrap tree puts it at the root, so the trees look alike and make similar mistakes. On California housing, `MedInc` dominates the top of every tree. The formula from lesson 7 says the floor of the ensemble's variance is $\rho\sigma^2$, so the fix is to make the trees disagree more.

Breiman's **random forest** (2001) adds one rule to bagging: **at every split, choose the best split among only m randomly chosen features** instead of all p. A strong feature is then unavailable at many nodes, so other features get their turn, and trees grow differently. Each tree is grown deep and not pruned. ESL writes it as Algorithm 15.1.

**Animation: Growing one random-forest tree (ESL Algorithm 15.1)**
1. Step 1 is plain bagging: a bootstrap sample per tree.
2. Step 2 is new: before every split, sample m features at random (a fresh draw at every node, not once per tree).
3. Search thresholds only on those m features, split, and repeat on each child until the minimum node size is reached.
4. Repeat for B trees and average (regression) or vote (classification). scikit-learn averages class probabilities rather than counting votes.

Why does that help, if each tree gets a bit worse? Breiman proved a bound for regression forests (Theorem 11.2 of the paper): for a very large forest of unbiased trees, the forest's mean squared error is at most $\bar\rho$ times the average tree's mean squared error, where $\bar\rho$ is the correlation between the trees' residuals. Smaller m lowers $\bar\rho$ but raises each tree's error, so there is a sweet spot.

We measured both on California housing (p = 8 features, 200 trees each).

**Animation: Random forest on California housing: the effect of m = max_features**
1. Average single-tree test RMSE: 0.757 at m = 8, about the same down to m = 3 (0.761), then worse: 0.783 at m = 2, 0.882 at m = 1. Restricting features weakens each tree.
2. Correlation between trees' residuals: 0.455 at m = 8, falling steadily to 0.351 at m = 1. Restricting features makes trees disagree.
3. Forest test RMSE: 0.512, 0.501, 0.491, 0.485, 0.486, 0.525. Best at m = 3 or 2. Forest MSE / tree MSE was 0.458 at m = 8, close to rho = 0.455: the bound is nearly tight, and the small excess comes from the finite number of trees.

```
import numpy as np
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor

X, y = fetch_california_housing(return_X_y=True)
Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, random_state=0)
rmse = lambda a, b: np.sqrt(np.mean((a - b) ** 2))

for m in [8, 3]:                      # 8 = all features = plain bagging
    rf = RandomForestRegressor(n_estimators=200, max_features=m, oob_score=True,
                               random_state=0, n_jobs=2).fit(Xtr, ytr)
    print(f"max_features={m}: OOB RMSE {rmse(rf.oob_prediction_, ytr):.3f}, "
          f"test RMSE {rmse(rf.predict(Xte), yte):.3f}")
```
*Bagging against a random forest, with the built-in OOB estimate. Output: max_features=8: OOB RMSE 0.510, test RMSE 0.512; max_features=3: OOB RMSE 0.491, test RMSE 0.485.*

**Defaults.** Breiman's paper tried m = 1 and m = the first integer below $\log_2 p + 1$. ESL (section 15.3) recommends $\lfloor\sqrt{p}\rfloor$ with minimum node size 1 for classification and $\lfloor p/3 \rfloor$ with node size 5 for regression, and stresses that they are tuning parameters. scikit-learn defaults to `max_features="sqrt"` for `RandomForestClassifier`, but to `max_features=1.0` (all features) for `RandomForestRegressor`, which makes its default regression forest plain bagged trees. Its documentation mentions 0.3 as a typical value from the literature.

A close relative, **extremely randomized trees** (Geurts, Ernst and Wehenkel, 2006; `ExtraTreesRegressor`), also draws the threshold at random for each candidate feature and keeps the best of those random cuts. On our split, 200 extra trees with half the features score 0.475.

Do forests overfit as you add trees? No: ESL (section 15.3.4) explains that increasing B only makes the average converge to its limit, so more trees cannot hurt; Breiman proves the convergence. But each tree can still overfit, and if most features are noise, small m often draws only noise features at a split. ESL computes that with 6 relevant features among 106 and m about 10, the chance that a split sees at least one relevant feature is 0.46, and reports that forests stayed robust in that simulation.

> **key:** A random forest is bagging plus a random subset of m features at every split. Smaller m lowers the correlation between trees but weakens each tree; the best m sits in between and is worth tuning. Adding trees never causes overfitting.

> **warn:** In scikit-learn, `RandomForestRegressor()` with default settings considers all features at every split, so it is bagging, not Breiman's random forest. Set `max_features` (for example 0.33 or "sqrt") if you want decorrelation.

**Quiz:** Going from m = 8 to m = 1 on California housing, the residual correlation fell from 0.455 to 0.351, yet the forest got worse (0.512 to 0.525). Why?
A. Because each tree's error rose from 0.757 to 0.882 RMSE, which outweighed the drop in correlation
B. Because m = 1 forests use fewer trees
C. Because bootstrapping is disabled at m = 1
D. Because the OOB estimate is biased

*Answer:* A. Because each tree's error rose from 0.757 to 0.882 RMSE, which outweighed the drop in correlation. Forest error is roughly correlation times average tree error (Breiman's Theorem 11.2). At m = 1 every split uses a random feature, so trees become much weaker; the correlation drop cannot compensate. Middle values balance the two.

**Quiz:** A dataset has p = 100 features, of which 3 are informative. What is the risk of a classification forest with the default m = sqrt(p) = 10?
A. None: forests ignore noise features automatically
B. It will be identical to bagging
C. The forest will overfit as trees are added
D. Many splits will see none of the 3 informative features and split on noise, weakening the trees

*Answer:* D. Many splits will see none of the 3 informative features and split on noise, weakening the trees. With 10 of 100 features drawn per split, the chance that none of the 3 informative ones is drawn is $\binom{97}{10}/\binom{100}{10} \approx 0.73$. Raising m, or removing noise features, often helps on such data.

## Lesson 9: Which features matter? Impurity versus permutation importance

A forest of 200 deep trees is no longer readable rule by rule, but people still ask which features drive its predictions. Two answers are standard, and they can disagree badly.

**Mean decrease in impurity (MDI)**, the `feature_importances_` attribute in scikit-learn: every split reduces the weighted impurity of its node by some amount; credit that reduction to the split's feature, sum over all splits in a tree, average over trees, and normalize so the importances add up to 1. ESL (section 15.3.2) describes the same computation.

**Permutation importance** (Breiman's paper, section 10, computed it on out-of-bag data): take a fitted model and a dataset, shuffle one feature's column so its link to the target is broken while its distribution stays the same, and measure how much the score drops. A feature the model relies on causes a big drop; a feature it ignores causes none. scikit-learn implements it as `sklearn.inspection.permutation_importance`, usually run on held-out data.

scikit-learn's documentation warns that MDI has two flaws: it is computed from training statistics, so it says nothing about what helps on new data, and it **favours features with many unique values**, because such features offer many thresholds and deep trees can always find one that happens to reduce impurity on the training rows. A test: add a column of pure random numbers (16,512 distinct values) and a random 3-level category to California housing, and compare.

```
import numpy as np
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.inspection import permutation_importance

data = fetch_california_housing()
rng = np.random.default_rng(0)
X = np.c_[data.data, rng.random(len(data.data))]        # add a pure-noise column
names = data.feature_names + ["noise"]
Xtr, Xte, ytr, yte = train_test_split(X, data.target, test_size=0.2, random_state=0)

rf = RandomForestRegressor(n_estimators=200, max_features=3, random_state=0,
                           n_jobs=2).fit(Xtr, ytr)
perm = permutation_importance(rf, Xte, yte, n_repeats=5, random_state=0,
                              scoring="neg_root_mean_squared_error", n_jobs=2)
for n, mdi, p in zip(names, rf.feature_importances_, perm.importances_mean):
    print(f"{n:10s}  MDI {mdi:.3f}   permutation {p:+.3f}")
```
*One pure-noise column added. Permutation scores are the increase in test RMSE when that column is shuffled (5 repeats). The output is in the next block.*

```
MedInc      MDI 0.383   permutation +0.495
HouseAge    MDI 0.053   permutation +0.068
AveRooms    MDI 0.105   permutation +0.060
AveBedrms   MDI 0.037   permutation +0.011
Population  MDI 0.030   permutation +0.006
AveOccup    MDI 0.121   permutation +0.189
Latitude    MDI 0.129   permutation +0.361
Longitude   MDI 0.122   permutation +0.302
noise       MDI 0.020   permutation +0.001
```

**Animation: MDI versus permutation importance, with two fake features added**
1. MDI (sums to 1). The random-number column gets 0.021, close to Population (0.030); the random 3-level category gets 0.006. Same uselessness, 3.5 times the credit: the high-cardinality bias.
2. Permutation importance on the test set (increase in RMSE): both fake features score -0.001, as they should. Latitude (0.351) and Longitude (0.295) rank far above AveRooms, unlike in MDI.
3. Permutation on training rows instead: the random-number column scores 0.053 there. The trees memorized it; only held-out data reveals that the memorization does not generalize.

The bars come from a run that added both fake columns; the code above adds only the numeric one, so its numbers differ slightly. Permutation importance has its own trap: **correlated features**. If two features carry the same information, shuffling one leaves the other to cover for it, so both look unimportant even though removing both would hurt. Latitude and longitude, or average rooms and average bedrooms, are candidates here. Group correlated features and permute them together, or compare models retrained without a feature (drop-column importance), when that matters. The ranking course (*Feature engineering for ranking*) shows such ablations, LightGBM's split-count and gain importances, and **SHAP values** (per-prediction feature contributions, computed exactly for trees by TreeSHAP) in a ranking setting.

> **key:** MDI is free but computed on training data and biased toward high-cardinality features. Permutation importance on held-out data measures what the model actually uses for prediction, but correlated features share, and can hide, each other's importance.

> **warn:** Importance is about the model, not the world. A feature can be important to a model because it leaks the target, and an unimportant feature can still be causally relevant. Neither number is a causal effect.

**Quiz:** A customer-ID column (unique per row) shows up as the third most important feature by MDI in your churn forest. What should you conclude first?
A. IDs encode customer behaviour, keep it
B. The forest is underfitting
C. This is probably the high-cardinality bias of MDI: check permutation importance on a validation set, where it should be near zero
D. Gini should be replaced by entropy

*Answer:* C. This is probably the high-cardinality bias of MDI: check permutation importance on a validation set, where it should be near zero. A unique-valued column lets deep trees isolate individual training rows, which reduces training impurity and earns MDI credit. On held-out data the IDs carry no signal, so permutation importance exposes it.

**Quiz:** Latitude and Longitude both get low permutation importance in some model, yet dropping both raises the error a lot. What explains it?
A. Each feature substitutes for the other when shuffled, so the importance they share is invisible to one-at-a-time permutation
B. Permutation importance is computed on training data
C. The model ignores location
D. MDI is more accurate here

*Answer:* A. Each feature substitutes for the other when shuffled, so the importance they share is invisible to one-at-a-time permutation. When features carry overlapping information, shuffling one leaves the other available. Permuting them as a group, or retraining without both, reveals their joint importance.

## Lesson 10: Boosting: each new tree fixes what the last ones got wrong

Bagging and forests grow trees **independently** and average them; they reduce variance but cannot remove a bias that every tree shares. **Boosting** takes the opposite approach: grow trees **one after another**, each trained to correct the mistakes of the ensemble so far, and **add** their outputs. Because each new tree targets what is still wrong, boosting reduces bias, and it typically uses small, individually weak trees rather than deep ones.

The first practical boosting algorithm, AdaBoost (Freund and Schapire, 1995), reweighted the training examples so that misclassified ones counted more for the next learner. The version that dominates today is **gradient boosting** (Friedman, 2001). For squared error it has a particularly simple form: fit each new tree to the current **residuals** $r_i = y_i - F(x_i)$.

$$
F_0(x) = \bar y, \qquad r_i = y_i - F_{m-1}(x_i), \qquad F_m(x) = F_{m-1}(x) + h_m(x)
$$
*Start from the best constant, the mean. At round m, fit a small regression tree h_m to the residuals and add it. The model is the sum of all trees.*

Run it by hand on the six houses from lesson 3, with **stumps** (depth-1 trees) as the weak learners. $F_0 = 260$ for every house, and the mean squared error is 7,767. The residuals are $-100, -70, -60, 30, 40, 160$. The best stump on them is the split we found in lesson 3, size <= 90, with leaf values $-76.7$ and $+76.7$.

**Animation: Boosting stumps on six houses (squared error, no shrinkage)**
1. Round 0: predict the mean, 260, for everyone. Residuals range from -100 to +160. Training MSE 7,767.
2. Stump 1 on the residuals: size <= 90 gets -76.7, else +76.7. New F: 183.3 for the small houses, 336.7 for the big ones. MSE 1,889.
3. Stump 2 targets the biggest leftover, the 150 m2 house: size <= 135 gets -16.7, else +83.3. MSE 500.
4. Stump 3 splits at 90 again, now moving +16.7 and -16.7: it partly undoes stump 1, which overshot for houses 100 and 120. MSE 222.

Each stump alone is a crude two-value rule, yet their sum fits a staircase with more steps than any single stump has. After 5 rounds the training MSE is 84.5, and scikit-learn's `GradientBoostingRegressor(max_depth=1, learning_rate=1.0)` reproduces these predictions exactly (157.6, 185.6, 185.6, 305.6, 305.6, 420.0). Notice round 3: full-size steps overshoot and later trees spend effort undoing them. Scaling each tree down by a **learning rate** $\nu < 1$ fixes that, as lesson 12 shows.

**Animation: Training MSE per boosting round on the six houses**
1. Full steps (learning rate 1): 7,767, 1,889, 500, 222, 113, 84.5. Fast at first, then each round fixes smaller leftovers.
2. Half steps (learning rate 0.5): 7,767, 3,358, 1,138, 583, 280, 152. Slower on training data, on purpose: lesson 12 shows that slower usually generalizes better.

Compare the two ensemble families, which the XGBoost documentation points out are **the same kind of model**, a sum or average of trees, trained differently:

- **Random forest**: deep trees (low bias, high variance), trained independently on resampled data, averaged. Reduces variance. Easy to parallelize, hard to overfit by adding trees, few knobs.
- **Gradient boosting**: shallow trees (high bias, low variance), trained sequentially on residuals, summed. Reduces bias. Sequential, and it **can** overfit as trees are added, so the number of trees must be chosen (lesson 12). Usually more accurate once tuned: ESL's California housing comparison (Figure 15.3) and ours (lesson 15) both find boosting ahead.

> **key:** Boosting builds an additive model one small tree at a time, each fitted to the residuals of the current sum. It reduces bias, which bagging cannot, but because each tree chases the training errors, too many trees overfit.

**Quiz:** After round 1, the 150 m2 house has the largest residual (+83.3). Why does stump 2 split at size <= 135 rather than at 90 again?
A. Stumps cannot reuse a threshold
B. Because 135 is the median size
C. Because the learning rate forces a new feature
D. Fitting the residuals, a split that isolates the 150 m2 house removes the most squared error

*Answer:* D. Fitting the residuals, a split that isolates the 150 m2 house removes the most squared error. Each round is an ordinary regression-tree fit to the current residuals. Separating the house with residual +83.3 from the rest reduces their squared error most, so the split search picks 135. Thresholds can be reused, as round 3 shows.

**Quiz:** Which statement about adding more trees is right?
A. Adding trees can make a random forest overfit, but never a boosted model
B. Adding trees cannot hurt a random forest, but can overfit a boosted model, so its number of trees is a tuning parameter
C. Adding trees never hurts either model
D. Both models must be pruned after every tree

*Answer:* B. Adding trees cannot hurt a random forest, but can overfit a boosted model, so its number of trees is a tuning parameter. A forest averages identically distributed trees, so more trees only reduce the variance of the average. Boosting keeps fitting the training residuals, so eventually it fits noise; ESL recommends choosing the number of rounds on a validation sample.

## Lesson 11: Gradient boosting: residuals are negative gradients

Fitting residuals works for squared error, but what about classification, or a loss that ignores outliers? Jerome Friedman's 2001 paper *Greedy function approximation: a gradient boosting machine* gives the general recipe by noticing what a residual really is.

Treat the model's predictions on the n training rows, $F(x_1), \dots, F(x_n)$, as n free numbers, and the total loss $\sum_i l(y_i, F(x_i))$ as a function of them. Gradient descent from the prerequisite course would move each number a small step against its own derivative. For the half squared error $l = \tfrac12 (y - F)^2$, that derivative is $-(y - F)$: **the residual is exactly the negative gradient**. Boosting on residuals is gradient descent on the predictions.

Two problems stop us from moving the n numbers directly: the step would only apply to training rows, and it would memorize them. So each step is **projected onto a tree**: fit a small regression tree to the negative gradients (called **pseudo-residuals**), which generalizes the step to any input, then take the step along that tree. scikit-learn's documentation derives the same thing from a first-order Taylor expansion, and calls it "gradient descent in a functional space". ESL writes the full procedure as Algorithm 10.3.

$$
\begin{aligned} &F_0 = \arg\min_\gamma \textstyle\sum_i l(y_i, \gamma) \\ &r_{im} = -\left[\partial l(y_i, F) / \partial F\right]_{F = F_{m-1}(x_i)} \\ &\text{fit a tree to } r_{im} \text{: leaves } R_{jm} \\ &\gamma_{jm} = \arg\min_\gamma \textstyle\sum_{x_i \in R_{jm}} l(y_i, F_{m-1}(x_i) + \gamma) \\ &F_m(x) = F_{m-1}(x) + \nu \textstyle\sum_j \gamma_{jm} \mathbb{1}[x \in R_{jm}] \end{aligned}
$$
*Gradient tree boosting (ESL Algorithm 10.3, with the learning rate nu of section 10.12.1). The tree picks the regions; each leaf's value is then re-optimized for the actual loss.*

The tree's leaf values are re-fitted in line 4 because the tree was trained on gradients, not on the loss itself. For squared error this changes nothing (the best constant is the leaf mean of the residuals). For absolute error, whose gradients are only $\pm 1$, scikit-learn notes the tree's own outputs would be crude, so each leaf is reset to the **median** residual of its rows. The choice of loss sets $F_0$, the pseudo-residuals and the leaf update:

- squared error: $F_0$ = mean, $r = y - F$, leaf = mean of r.
- absolute error: $F_0$ = median, $r = \operatorname{sign}(y - F)$, leaf = median of $y - F$.
- Huber: squared near zero, absolute in the tails, with a threshold $\delta$.
- binary log loss: $F$ is a log-odds score, $F_0 = \log\frac{\bar y}{1 - \bar y}$, $r = y - p$ with $p = \sigma(F)$.
- quantile (pinball) loss: predicts a chosen quantile instead of the mean, which gives prediction intervals (`loss="quantile"` in scikit-learn).
- exponential loss $e^{-yF}$ with labels $y = \pm 1$: boosting with it recovers AdaBoost (ESL section 10.4).

**Animation: Regression losses as a function of the residual y - F**
1. Squared error grows quadratically, so its gradient (the residual) grows without limit: one outlier with residual 10 pulls 10 times harder than a residual of 1.
2. Absolute error grows linearly; its gradient is just the sign, so every row pulls with the same force. Robust, but the gradient carries no size information.
3. Huber is quadratic inside delta and linear outside: big residuals pull with force delta at most. Slide delta to move between the two.

Classification works the same way. For binary log loss, the model's output $F(x)$ is a score on the log-odds scale and the probability is $p = \sigma(F) = 1/(1 + e^{-F})$. The negative gradient of the log loss with respect to F is $y - p$: the gap between the label and the current probability. Even for classification, every tree is a **regression** tree, because it predicts these continuous pseudo-residuals.

**Animation: One round of log-loss boosting on the ten customers**
1. F0 = log(5/5) = 0 because half the customers churned, so p = 0.5 for everyone and the pseudo-residuals are plus or minus 0.5. Log loss: 0.693.
2. A depth-1 regression tree on r chooses calls <= 2.5 (left: A B D F H J; right: C E G I), just as the Gini tree did.
3. Leaf values by one Newton step, sum of r over sum of p(1-p): left -2/1.5 = -1.333, right 2/1 = 2.0. New p: 0.209 left, 0.881 right. Log loss 0.324.
4. B, the one churner on the left, now has by far the largest pseudo-residual (+0.79), so round 2 will focus on it. Rounds 2 and 3 bring the log loss to 0.132 and 0.088.

We checked these numbers against scikit-learn: `GradientBoostingClassifier(n_estimators=1, learning_rate=1.0, max_depth=1)` on the ten customers starts at a raw score of 0 (the log odds of the base rate, as its documentation says), splits on calls at 2.5 and stores leaf values -1.333 and 2.0. The leaf formula $\sum r / \sum p(1-p)$ is one **Newton step** on the log loss inside the leaf: Newton's method divides the gradient by the second derivative (the curvature), so it takes long steps where the loss is flat and short ones where it bends sharply. It is the classic choice for this loss; lesson 13 meets it again as XGBoost's leaf weight with $\lambda = 0$. For K classes, one tree per class is grown at each round and the scores go through a softmax.

```
import numpy as np
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import GradientBoostingRegressor

X, y = fetch_california_housing(return_X_y=True)
Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, random_state=0)
rmse = lambda a, b: np.sqrt(np.mean((a - b) ** 2))
lr, M = 0.1, 100

F_tr = np.full(len(ytr), ytr.mean())   # F0: the best constant
F_te = np.full(len(yte), ytr.mean())
for m in range(M):
    r = ytr - F_tr                     # negative gradient of (y - F)^2 / 2
    tree = DecisionTreeRegressor(max_depth=3, random_state=0).fit(Xtr, r)
    F_tr += lr * tree.predict(Xtr)
    F_te += lr * tree.predict(Xte)
print(f"from scratch: test RMSE {rmse(F_te, yte):.4f}")

sk = GradientBoostingRegressor(n_estimators=M, learning_rate=lr, max_depth=3,
                               random_state=0).fit(Xtr, ytr)
print(f"scikit-learn: test RMSE {rmse(sk.predict(Xte), yte):.4f}")
```
*Gradient boosting for squared error in a dozen lines. Output: from scratch: test RMSE 0.5388, scikit-learn: test RMSE 0.5387 (tiny tie-breaking differences aside, the same algorithm).*

> **key:** Gradient boosting = gradient descent on the training predictions, with each step fitted by a regression tree to the pseudo-residuals (negative gradients of the loss) and each leaf value then optimized for the true loss. Changing the loss changes only F0, the pseudo-residuals and the leaf update.

> **warn:** A boosted classifier's raw output is a log-odds score, not a probability. Use `predict_proba` (which applies the sigmoid or softmax), and do not average raw scores with probabilities from another model.

**Quiz:** For the absolute-error loss $|y - F|$, what are the pseudo-residuals that each tree is fitted to?
A. y - F
B. The sign of y - F: +1 or -1
C. (y - F) squared
D. The median of y

*Answer:* B. The sign of y - F: +1 or -1. The derivative of $|y - F|$ with respect to F is $-\operatorname{sign}(y - F)$, so the negative gradient is the sign. Because those targets carry no magnitude, scikit-learn resets each leaf to the median of the actual residuals in it.

**Quiz:** After one round, customer B has p = 0.209 and label 1. What is B's pseudo-residual for the next round?
A. 0.209
B. -0.791
C. 0.791
D. -1.333

*Answer:* C. 0.791. For log loss the negative gradient is $y - p = 1 - 0.209 = 0.791$. It is the largest in the dataset, so the next tree concentrates on B, just as AdaBoost would upweight a misclassified example.

## Lesson 12: Taming boosting: learning rate, tree size, subsampling, early stopping

Boosting fits the training set relentlessly, so it needs brakes. Four knobs matter most, and the textbook advice for them comes from Friedman's experiments as summarized in ESL section 10.12.

1. **Number of trees M**: each round lowers training loss, so the test loss eventually turns back up; pick M on a validation set, which is early stopping.
2. **Learning rate (shrinkage) $\nu$**: multiply each new tree by $\nu$ between 0 and 1.
3. **Tree size**: depth or number of leaves of each tree.
4. **Subsampling**: train each tree on a random fraction of the rows.

**Shrinkage.** With $\nu$ small, each tree takes a partial step, leaving room for later trees to correct course. It needs proportionally more trees to reach the same training loss. ESL reports that small $\nu$ (below 0.1) with M chosen by early stopping gives "dramatic improvements" over $\nu = 1$ for regression. scikit-learn's default `learning_rate` is 0.1 and XGBoost's `eta` defaults to 0.3. We ran `GradientBoostingRegressor` with depth-3 trees for 1,000 rounds at four learning rates on California housing.

**Animation: Test RMSE after M trees for four learning rates (depth-3 trees)**
1. nu = 1.0: fastest start (0.571 at 10 trees), best 0.505 at 131 trees, then overfits to 0.573 at 1,000. Training RMSE keeps falling to 0.168 meanwhile.
2. nu = 0.3: slower, but keeps improving to 0.469 at 300 and 0.462 at 1,000 (best 0.4605 at tree 934).
3. nu = 0.1 (the default): 0.539 at 100 trees, 0.460 at 1,000, with its best (0.4602) at tree 975. Better than nu = 1 ever was.
4. nu = 0.03: still 0.491 after 1,000 trees; it needs several times more rounds. Smaller learning rates trade compute for accuracy.

**Early stopping** automates the choice of M: hold out a validation set, evaluate after every round, and stop when the validation score has not improved for a set number of rounds (the **patience**). `HistGradientBoostingRegressor` turns it on automatically when the training set has more than 10,000 rows (`early_stopping="auto"`), XGBoost and LightGBM take an `early_stopping_rounds` setting with an evaluation set. This mirrors early stopping for neural networks from the prerequisite course (lesson 9), and the validation rows must not be the test rows.

**Tree size** controls which **interactions** the model can express: a tree of depth h can capture interactions among up to h features (scikit-learn documentation), and stumps give a purely additive model. ESL suggests 4 to 8 leaves usually works and that more than about 10 is rarely needed. On California housing, with `HistGradientBoostingRegressor` and 1,000 rounds at $\nu = 0.1$:

**Animation: Best test RMSE in 1,000 rounds by tree depth (learning rate 0.1)**
1. Stumps reach only 0.577: house prices depend on interactions (income matters differently by location). Depth 4 to 6 is best (0.436 and 0.435); depth 8 peaks earlier (round 365) at 0.444 and then drifts up.

**Subsampling** (Friedman's *stochastic gradient boosting*, 2002): fit each tree on a random fraction of the training rows, drawn without replacement; ESL calls one half typical. It adds bagging-style variance reduction and cuts the time per tree by the same fraction. On our run with $\nu = 0.1$, `subsample=0.5` scored 0.467 after 1,000 trees against 0.460 without it, in about half the time (13 s against 27 s). With $\nu = 1$, subsampling was bad: best 0.587 at round 13, then 0.864 at round 1,000. ESL's Figure 10.12 shows the same pattern: subsampling helps together with shrinkage and hurts without it. Libraries also subsample **columns** (XGBoost's `colsample_bytree`, LightGBM's `feature_fraction`, alias `colsample_bytree`), borrowing the random-forest idea.

> **key:** Recipe: set a small learning rate (0.1 or lower), give the model more trees than it needs, and let early stopping on a validation set pick the number. Use trees of about 4 to 8 leaves or depth 3 to 6, and try row and column subsampling once the rest is in place.

> **warn:** Learning rate and number of trees are not independent knobs. Halving the learning rate roughly requires doubling the trees; comparing learning rates at a fixed number of trees (say 100) wrongly favours large ones.

**Quiz:** With nu = 1.0 the test RMSE bottoms out at 0.505 after 131 trees and rises afterwards, while training RMSE keeps falling. What is happening after tree 131?
A. Overfitting: new trees fit noise in the training residuals
B. Underfitting: the trees are too shallow
C. The learning rate is too small
D. The trees became identical

*Answer:* A. Overfitting: new trees fit noise in the training residuals. Training error falling while validation or test error rises is the signature of overfitting. Each tree is fitted to whatever residual is left, and late residuals are increasingly noise. Early stopping or a smaller learning rate helps.

**Quiz:** Boosted stumps (depth 1) plateau at 0.577 RMSE on California housing while depth-4 trees reach 0.436. What does that suggest about the data?
A. Depth-4 trees extrapolate better
B. The data has too many rows for stumps
C. Stumps need a larger learning rate
D. The target depends on interactions between features, which a sum of single-feature functions cannot represent

*Answer:* D. The target depends on interactions between features, which a sum of single-feature functions cannot represent. A sum of stumps is an additive model: each feature's effect is the same whatever the other features are. Price depends jointly on income and location, an interaction that needs deeper trees.

## Lesson 13: XGBoost's objective: second-order steps and regularized leaves

**XGBoost** (Chen and Guestrin, 2016) became the default tool for tabular competitions; its paper reports that 17 of the 29 winning solutions published in 2015 on the blog of Kaggle, a machine-learning competition site, used it. Most of its gains were engineering (lesson 14), but its training objective also changed how trees are grown: it uses the loss's **second derivative** and adds an explicit **penalty on tree complexity**, and from those two ingredients derives both the leaf values and the split criterion in closed form.

At round t, the new tree $f_t$ adds $f_t(x_i)$ to each prediction. Expand each row's loss to second order around the current prediction, with $g_i$ the first derivative (gradient) and $h_i$ the second derivative (**hessian**) of the loss with respect to the prediction. For log loss $g_i = p_i - y_i$ and $h_i = p_i(1 - p_i)$; for half squared error $g_i = F_i - y_i$ and $h_i = 1$. The penalty on a tree with T leaves and leaf values (weights) $w_j$ is $\Omega = \gamma T + \tfrac12 \lambda \sum_j w_j^2$.

$$
\text{obj}^{(t)} \approx \sum_i \Big[ g_i f_t(x_i) + \tfrac12 h_i f_t(x_i)^2 \Big] + \gamma T + \tfrac12 \lambda \sum_{j=1}^{T} w_j^2 = \sum_{j=1}^{T} \Big[ G_j w_j + \tfrac12 (H_j + \lambda) w_j^2 \Big] + \gamma T
$$
*From the XGBoost documentation's Introduction to Boosted Trees. Rows in the same leaf share its weight, so the sums collapse to per-leaf totals G_j and H_j of the gradients and hessians.*

Each leaf's term is a simple parabola in $w_j$, so its minimum has a closed form. Plugging it back gives the best objective a tree **structure** can reach, which works like an impurity, and the improvement from splitting a leaf into left and right parts gives the **gain** used to choose splits.

$$
w_j^* = -\frac{G_j}{H_j + \lambda}, \qquad \text{Gain} = \frac12 \left[ \frac{G_L^2}{H_L + \lambda} + \frac{G_R^2}{H_R + \lambda} - \frac{(G_L + G_R)^2}{H_L + H_R + \lambda} \right] - \gamma
$$
*Optimal leaf weight and split gain (XGBoost paper, equations 5 and 7). With lambda = 0 the leaf weight is exactly the Newton step of lesson 11.*

Read the formulas. $\lambda$ shrinks every leaf weight toward 0, most strongly in leaves with a small hessian sum, which are leaves with few rows or rows the model is already confident about. $\gamma$ is a minimum gain: a split must improve the objective by more than $\gamma$ or it is not worth a leaf. The hessian also gives a size measure: `min_child_weight` (default 1) forbids children whose hessian sum $H$ is smaller than it, which for squared error ($h_i = 1$) is simply a minimum number of rows.

**Animation: Gradients and hessians of the ten customers at the start (p = 0.5)**
1. Start from base score p = 0.5. Churners have g = -0.5 (push the score up), stayers g = +0.5. Every h is 0.25. Totals: G = 0, H = 2.5.
2. Root split calls < 2.5 (XGBoost writes its tests as strictly less than). Left (A B D F H J): G_L = 2.0, H_L = 1.5. Right (C E G I): G_R = -2.0, H_R = 1.0.
3. With lambda = 1: w_left = -2/(1.5+1) = -0.8 and w_right = 2/(1+1) = 1.0. Gain = (4/2.5 + 4/2 - 0/3.5)/2 = 1.8, beating tenure < 5 at 1.052.
4. Next, split the left node on tenure < 5, isolating B: G = -0.5, H = 0.25, so w = 0.5/1.25 = 0.4. With lambda = 0 it would be 2.0: lambda shrank this one-row leaf by 80 percent.

```
import numpy as np, xgboost as xgb

calls  = [0, 1, 4, 2, 5, 0, 3, 1, 6, 2]
tenure = [30, 4, 2, 24, 15, 6, 3, 40, 36, 10]
churn  = [0, 1, 1, 0, 1, 0, 1, 0, 1, 0]
d = xgb.DMatrix(np.c_[calls, tenure], label=churn)

params = {"objective": "binary:logistic", "base_score": 0.5, "eta": 1.0,
          "max_depth": 2, "lambda": 1.0, "min_child_weight": 0,
          "tree_method": "exact", "nthread": 2}
booster = xgb.train(params, d, num_boost_round=1)
print(booster.get_dump(with_stats=True)[0])
```
*Checking the hand computation with XGBoost itself (depth 2, lambda 1, no hessian limit). The dump is in the next block.*

```
0:[f0<2.5] yes=1,no=2,missing=1,gain=3.5999999,cover=2.5
	1:[f1<5] yes=3,no=4,missing=3,gain=1.37777805,cover=1.5
		3:leaf=0.400000006,cover=0.25
		4:leaf=-1.11111116,cover=1.25
	2:leaf=1,cover=1
```
The leaf weights match: 0.4 for B, $-2.5/2.25 = -1.111$ for the five stayers, 1.0 for the four heavy callers, and `cover` is the hessian sum H. The printed gains are 3.6 and 1.378, exactly twice our 1.8 and 0.689: the library reports the bracket without the one-half. With the default `min_child_weight=1`, the B leaf (cover 0.25) is forbidden and the left node stays a leaf with weight -0.8, which we also checked.

> **warn:** XGBoost compares `gamma` with that printed gain, not with the halved formula. In our run the second split (printed gain 1.378) survived `gamma=1.0` and disappeared at `gamma=1.4`. Read gamma as a threshold on the gain the library prints.

Using the hessian is called **Newton boosting**. scikit-learn's `HistGradientBoosting` estimators also use it, and their documentation notes it avoids the separate line search of classic gradient boosting; their `l2_regularization` parameter is XGBoost's $\lambda$. Because the objective needs only $g_i$ and $h_i$, any twice-differentiable loss can be plugged in, which is how XGBoost supports custom objectives and ranking losses. The learning-to-rank course (*Learning to rank: from RankNet to LambdaMART*) uses this to boost trees on LambdaRank gradients. The XGBoost paper also uses shrinkage ($\eta$; the library's default is 0.3, while the paper's experiments used 0.1) and column subsampling on top of the regularized objective.

> **key:** XGBoost fits each tree to a second-order expansion of the loss plus a penalty gamma times leaves plus lambda times squared leaf weights. Leaf weight = -G/(H + lambda); split gain compares G squared over (H + lambda) for the children and the parent, minus gamma.

**Quiz:** Two candidate leaves have the same gradient sum G = -3. Leaf P has hessian sum H = 30, leaf Q has H = 0.5. With lambda = 1, which gets the larger weight in absolute value, and why does lambda matter more for one of them?
A. P, because more rows means more confidence
B. They are equal because G is equal
C. Q: w = 3/1.5 = 2.0 against P's 3/31 = 0.097; lambda cuts Q's raw Newton step from 6.0 to 2.0 but barely changes P's (0.1)
D. Q, and lambda does not affect it

*Answer:* C. Q: w = 3/1.5 = 2.0 against P's 3/31 = 0.097; lambda cuts Q's raw Newton step from 6.0 to 2.0 but barely changes P's (0.1). $w = -G/(H + \lambda)$. For Q, $3/(0.5+1) = 2.0$ instead of $3/0.5 = 6$ without lambda; for P, $3/31 = 0.097$ instead of $3/30 = 0.1$. Lambda mainly tames leaves with little hessian mass, where a pure Newton step would be huge and unreliable.

**Quiz:** A split has bracket value 0.6 in the formula (before halving and before subtracting gamma) and you set gamma = 0.5 in XGBoost. Is the split kept?
A. Yes: XGBoost compares gamma with the printed gain, which is the unhalved bracket 0.6 > 0.5
B. No: the halved gain 0.3 is below 0.5
C. Only if min_child_weight is 0
D. Gamma only applies to the root

*Answer:* A. Yes: XGBoost compares gamma with the printed gain, which is the unhalved bracket 0.6 > 0.5. Per the formula the gain would be 0.3 - 0.5 < 0, but the implementation prints and thresholds the unhalved bracket. We confirmed the behaviour empirically: a split printed with gain 1.378 survived gamma 1.0 and was pruned at gamma 1.4.

## Lesson 14: Making boosting fast: histograms, leaf-wise growth, missing values

Exact split search sorts every feature (lesson 3), and boosting repeats it for hundreds of trees. The dominant fix in modern libraries is the **histogram** method, used by LightGBM (Ke et al., 2017), by scikit-learn's `HistGradientBoosting` estimators ("inspired by LightGBM", says their documentation) and by XGBoost, whose default `tree_method` is now `hist`. Before training, each feature is cut into at most a few hundred **bins** at quantiles, and every value is replaced by its bin number, a small integer. scikit-learn's `max_bins` defaults to 255; XGBoost's `max_bin` to 256.

To split a node, the library makes one pass over its rows and accumulates, for each feature and each bin, the sum of gradients G and hessians H (a **histogram**). Then it scans the bins left to right exactly as in lesson 3, using the gain formula from lesson 13. Building a histogram costs $O(n)$ per feature with no sorting, and the scan costs $O(\text{bins})$ instead of $O(n)$. On California housing `MedInc` has 10,915 distinct values and `AveRooms` 15,676, but with binning each offers at most 254 thresholds.

**Animation: Histogram split finding on tenure (4 bins), gradients at p = 0.5**
1. Parent histogram over all 10 customers: bin <=5 holds B, C, G (all churners, G = -1.5); 6-15 holds E, F, J; 16-30 holds A, D; >30 holds H, I.
2. Scan: split after bin 1 (tenure <= 5) has G_L = -1.5, H_L = 0.75, gain 1.052 with lambda = 1, the same as the exact split in lesson 13.
3. Split after bin 2: G_L = -1.0, H_L = 1.5, gain 0.45. After bin 3: G_L = 0, gain 0. Only 3 candidates to score, however many rows there are.
4. Subtraction trick: after the root split, build the left child's histogram (A B D F H J): G = -0.5, +1.0, +1.0, +0.5.
5. Right child = parent minus left, bin by bin: G = -1.0, -0.5, 0, -0.5, matching a direct count over C E G I, at O(bins) cost.

The **subtraction trick** from LightGBM's documentation halves the work further: a parent's histogram is the sum of its children's, so build the histogram only for the smaller child and get the other by subtraction. Binning also shrinks memory (one byte per value when bins fit in `uint8`) and acts as mild regularization; scikit-learn recommends keeping the full 255 bins.

Measured on California housing (300 trees, learning rate 0.1, 2 threads, one run): exact `GradientBoostingRegressor` with 31-leaf trees took 12.3 s, `HistGradientBoostingRegressor` with 31 leaves took 0.47 s, about 26 times faster, with test RMSE 0.444 against 0.440. XGBoost at depth 6 took 1.64 s with `exact` and 0.35 s with `hist`.

**Animation: HistGradientBoosting on California housing: bins versus accuracy**
1. Test RMSE after 300 iterations: 0.699 with 4 bins, 0.504 with 16, 0.447 with 64, 0.440 with 255. Too few bins hide good thresholds; past about 64 the loss in accuracy is small.

**Leaf-wise growth.** Classic trees grow **depth-wise**: split every node at one level before going deeper. LightGBM grows **leaf-wise** (best-first): always split the leaf with the largest gain, wherever it is, until `num_leaves` (default 31) is reached. For a fixed number of leaves this reaches lower loss, but it can grow deep, lopsided trees that overfit small data, so LightGBM's tuning guide recommends limiting `num_leaves` below $2^{\text{max\_depth}}$ and raising `min_data_in_leaf` (default 20). scikit-learn's histogram estimators also grow best-first, limited by `max_leaf_nodes` (default 31); XGBoost offers it as `grow_policy="lossguide"`.

**Animation: Depth-wise versus leaf-wise growth with a budget of 4 leaves**
1. After the root split: leaf A could gain 9 if split, leaf B only 1 (illustrative numbers).
2. Depth-wise: finish level 2 by splitting both A and B. Four leaves, but one split was spent on B's small gain.
3. Leaf-wise: split A (gain 9); then its child A1 offers 6, more than B's 1, so split A1. Same 4 leaves, deeper and more loss reduction; also more room to overfit.

**Missing values.** XGBoost's paper introduced **sparsity-aware split finding**: at each split, try sending all rows with a missing value left, then right, and store the better choice as that node's **default direction**. Scanning only non-missing entries was 50 times faster than a naive scan on sparse data. scikit-learn's histogram estimators also learn, at each split, which side missing values go to.

**Categorical features.** Splitting K unordered categories into two groups has $2^{K-1} - 1$ options, but for regression trees, which boosting always uses, sorting the categories by their gradient statistics and scanning them like an ordered feature finds the best partition in $O(K \log K)$ (Fisher, 1958). LightGBM sorts by sum of gradients over sum of hessians; scikit-learn's histogram estimators accept `categorical_features`. CatBoost (Prokhorenkova et al., 2018) uses **ordered target statistics**: a row's category becomes a smoothed mean label of earlier rows with that category in a random order, so no row sees its own label (naive target encoding averages all rows, leaking it).

Two more LightGBM ideas from its paper: **GOSS** (gradient-based one-side sampling) keeps the top $a \times 100$ percent of rows by absolute gradient, samples $b \times 100$ percent of the rest, and upweights the sampled small-gradient rows by $(1-a)/b$ so the gain estimate stays roughly unbiased. **EFB** (exclusive feature bundling) merges sparse features that are rarely nonzero together, such as one-hot columns, into a single feature. The paper reports training up to over 20 times faster than conventional GBDT at almost the same accuracy.

> **key:** Modern boosting libraries bin each feature once (about 255 bins), build gradient and hessian histograms per node in one pass, get sibling histograms by subtraction, and scan bins instead of rows. Add learned default directions for missing values and native categorical splits, and boosting scales to millions of rows on a laptop.

> **warn:** Leaf-wise growth with a large `num_leaves` is the most common way to overfit LightGBM on small datasets. Keep `num_leaves` moderate, raise `min_data_in_leaf`, and rely on early stopping.

**Quiz:** A node has 1,000,000 rows and a feature binned into 255 bins. How many thresholds does the histogram method score for that feature, and what is the main per-node cost?
A. 999,999 thresholds; the sort
B. 1 threshold; the gain formula
C. 255 thresholds; sorting the bins
D. 254 thresholds; one pass over the rows to fill the histogram

*Answer:* D. 254 thresholds; one pass over the rows to fill the histogram. With 255 bins there are 254 boundaries to try. The expensive part is the O(n) pass that adds each row's gradient and hessian into its bin; the scan itself is O(bins). The sort happened once, when bins were computed before training.

**Quiz:** Why can the right child's histogram be computed without touching its rows?
A. Because the right child always has fewer rows
B. Because gradient and hessian sums are additive: right = parent minus left, bin by bin
C. Because bins are re-sorted after each split
D. Because the right child reuses the parent's split

*Answer:* B. Because gradient and hessian sums are additive: right = parent minus left, bin by bin. Every row of the parent is in exactly one child, so per-bin sums add up. LightGBM builds the smaller child's histogram directly and derives the larger one by subtraction in O(bins).

## Lesson 15: Trees in practice: a full comparison, a tuning recipe, and limits

Time to line everything up on one problem. Same California housing split as before: 16,512 training rows, 4,128 test rows touched only for the final numbers. Boosted models choose their number of trees by early stopping on a validation set carved out of the training rows. All runs use 2 threads; fit times are from one run and only roughly comparable.

```
import numpy as np, xgboost as xgb
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.ensemble import HistGradientBoostingRegressor

X, y = fetch_california_housing(return_X_y=True)
Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, random_state=0)
Xa, Xv, ya, yv = train_test_split(Xtr, ytr, test_size=0.2, random_state=1)
rmse = lambda a, b: np.sqrt(np.mean((a - b) ** 2))

hgb = HistGradientBoostingRegressor(max_iter=3000, learning_rate=0.05,
        early_stopping=True, validation_fraction=0.2, n_iter_no_change=50,
        random_state=0).fit(Xtr, ytr)
print(f"HistGB : {hgb.n_iter_} trees, test RMSE {rmse(hgb.predict(Xte), yte):.4f}")

xg = xgb.XGBRegressor(n_estimators=5000, learning_rate=0.05, max_depth=6,
        subsample=0.8, colsample_bytree=0.8, early_stopping_rounds=100,
        tree_method="hist", n_jobs=2, random_state=0)
xg.fit(Xa, ya, eval_set=[(Xv, yv)], verbose=False)
print(f"XGBoost: best iteration {xg.best_iteration}, "
      f"test RMSE {rmse(xg.predict(Xte), yte):.4f}")
```
*The two strongest setups. Output: HistGB : 1033 trees, test RMSE 0.4427; XGBoost: best iteration 905, test RMSE 0.4434.*

**Animation: California housing: test RMSE by model (units of 100,000 USD)**
1. Baselines: the mean scores 1.142 and linear regression 0.727. One well-regularized tree (min_samples_leaf=20) gets 0.612.
2. Random forest (300 trees, m = 3): 0.485, OOB 0.488, fit in 4.1 s. HistGradientBoosting with all defaults (100 trees): 0.461 in 0.15 s.
3. Boosting with learning rate 0.05 and early stopping: HistGB 0.443 (1,033 trees), XGBoost 0.443 (905), LightGBM 0.440 (1,270). The three libraries land within 0.003 of each other.

The ordering, tuned boosting ahead of a random forest ahead of a single tree ahead of a linear model, matches ESL's California housing comparison (Figure 15.3), where gradient boosting with shrinkage beat random forests. It is also the pattern of the broad benchmark by Grinsztajn, Oyallon and Varoquaux (2022): on 45 tabular datasets, tree-based models such as XGBoost and random forests remained state of the art on medium-sized data (about 10,000 rows) against deep learning models, even before counting their speed. They trace the gap to inductive biases (the assumptions a model family builds in about what functions are likely): neural networks struggle to learn irregular target functions, which piecewise-constant trees fit easily, and they are hurt by uninformative features. Tabular columns each carry a meaning (age, weight), and trees split along those axes; when the authors randomly rotated the features, the ranking reversed and neural networks came out ahead.

**A tuning recipe** consolidating the earlier lessons and the libraries' own guides:

1. Start from a baseline (mean, linear model) and a random forest, which needs little tuning (try `max_features` around 0.3 to 0.5).
2. For boosting, fix a learning rate of 0.05 to 0.1, set a large tree budget, and use early stopping on a validation set.
3. Tune tree size: depth 3 to 8, or 15 to 63 leaves for leaf-wise growth, together with a minimum leaf size (`min_samples_leaf`, `min_child_weight`, `min_data_in_leaf`).
4. Add row and column subsampling (0.5 to 0.9) and L2 regularization if validation error is still noisy.
5. Lower the learning rate at the end for a small extra gain, letting early stopping add trees.
6. Use cross-validation for the final choices, and keep the test set for one look.

**Monotonic constraints** encode domain knowledge directly. With `monotonic_cst` in scikit-learn (similar options exist in XGBoost and LightGBM), you can require the prediction never to decrease as `MedInc` increases. Without the constraint, raising each test row's `MedInc` by 0.5 lowered the tuned model's predicted price for 16.2 percent of rows; with it, for none. The price was accuracy: test RMSE 0.466 against 0.443. Whether that trade is worth it depends on whether people will see and question the model's behaviour.

**Animation: Where tree ensembles fit, and where other models usually win**
1. Tables of engineered features (sales, clicks, sensors, finance): tree ensembles are the strong default.
2. Raw pixels, waveforms or tokens: no single feature means much on its own, so axis-aligned splits are weak; learned representations win.
3. Extrapolation (lesson 6): trees repeat the edge leaf. Predict differences from a baseline, add a linear component, or choose another model.

Where these models show up elsewhere in this curriculum: *Learning to rank: from RankNet to LambdaMART* boosts trees on ranking gradients; *Feature engineering for ranking* builds the features they consume and safe target encodings; *Time-series forecasting: baselines, ARIMA, intervals and ML models* feeds lag features to LightGBM; *ML for systems: learned indexes, caching and scheduling* uses a LightGBM model inside a cache eviction policy; and *Anomaly and outlier detection* uses random trees for a different purpose, isolating outliers.

> **key:** For tabular data, start with a random forest as a strong low-effort baseline and gradient-boosted trees (HistGradientBoosting, XGBoost or LightGBM) with a small learning rate and early stopping as the likely winner. Tune tree size and leaf minimums, validate honestly, and remember what trees cannot do: extrapolate or learn from raw perceptual data.

> **tip:** The libraries agree closely when tuned the same way: here HistGB, XGBoost and LightGBM landed within 0.003 RMSE of each other. Choose by features (categorical handling, GPU support, deployment format), not by small benchmark differences.

**Quiz:** Your boosted model's validation error stops improving after 300 trees at learning rate 0.1. You have time for a longer run. What is the most reliable next step?
A. Raise the learning rate to 0.5 to converge faster
B. Lower the learning rate to 0.05 or less, raise the tree budget, and keep early stopping
C. Switch off early stopping and train 10,000 trees
D. Increase tree depth to 20

*Answer:* B. Lower the learning rate to 0.05 or less, raise the tree budget, and keep early stopping. Smaller learning rates with proportionally more trees usually reach lower validation error (ESL 10.12.1; lesson 12's runs). Early stopping keeps the extra trees from overfitting. Very deep trees or no early stopping invite overfitting.

**Quiz:** A monotonic constraint on income removed all cases where higher income lowered the predicted price, but test RMSE rose from 0.443 to 0.466. What is the right way to think about that?
A. The constraint is a bug, since it lowered accuracy
B. The unconstrained model must be leaking data
C. It is a trade: the model gives up some fit to noise and quirks in exchange for behaviour that matches domain knowledge and is easier to defend
D. Monotonic constraints only work for classification

*Answer:* C. It is a trade: the model gives up some fit to noise and quirks in exchange for behaviour that matches domain knowledge and is easier to defend. Constraints restrict the function class, so some training-set patterns, real or noise, can no longer be fitted. You accept a small accuracy cost when consistent, explainable behaviour matters more, for example in pricing or credit decisions.

## Sources

- [scikit-learn User Guide: 1.10 Decision Trees](https://scikit-learn.org/stable/modules/tree.html)
- [scikit-learn User Guide: 1.11 Ensembles (gradient boosting, random forests, bagging)](https://scikit-learn.org/stable/modules/ensemble.html)
- [scikit-learn example: post pruning with cost complexity pruning](https://scikit-learn.org/stable/auto_examples/tree/plot_cost_complexity_pruning.html)
- [scikit-learn User Guide: permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- [scikit-learn: real-world datasets (California housing)](https://scikit-learn.org/stable/datasets/real_world.html)
- [Hastie, Tibshirani, Friedman: The Elements of Statistical Learning (2nd ed.), ch. 9, 10, 15](https://hastie.su.domains/ElemStatLearn/)
- [Breiman (2001), Random Forests](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf)
- [Breiman (1996), Bagging Predictors](https://www.stat.berkeley.edu/~breiman/bagging.pdf)
- [Friedman (2001), Greedy function approximation: a gradient boosting machine](https://projecteuclid.org/journals/annals-of-statistics/volume-29/issue-5/Greedy-function-approximation-A-gradient-boosting-machine/10.1214/aos/1013203451.full)
- [Chen and Guestrin (2016), XGBoost: A Scalable Tree Boosting System](https://arxiv.org/abs/1603.02754)
- [XGBoost docs: Introduction to Boosted Trees](https://xgboost.readthedocs.io/en/stable/tutorials/model.html)
- [XGBoost docs: Parameters](https://xgboost.readthedocs.io/en/stable/parameter.html)
- [Ke et al. (2017), LightGBM: A Highly Efficient Gradient Boosting Decision Tree](https://papers.nips.cc/paper_files/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html)
- [LightGBM docs: Features (histograms, leaf-wise growth, categorical splits)](https://lightgbm.readthedocs.io/en/latest/Features.html)
- [LightGBM docs: Parameters Tuning](https://lightgbm.readthedocs.io/en/latest/Parameters-Tuning.html)
- [LightGBM docs: Parameters](https://lightgbm.readthedocs.io/en/latest/Parameters.html)
- [Prokhorenkova et al. (2018), CatBoost: unbiased boosting with categorical features](https://arxiv.org/abs/1706.09516)
- [Grinsztajn, Oyallon, Varoquaux (2022), Why do tree-based models still outperform deep learning on tabular data?](https://arxiv.org/abs/2207.08815)
