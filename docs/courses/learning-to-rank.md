# Learning to rank: from RankNet to LambdaMART

Why ranking metrics cannot be optimized directly, RankNet's pair loss, LambdaRank's delta NDCG weighting, LambdaMART boosting, LambdaLoss and ApproxNDCG, and a full LightGBM run on MSLR-WEB10K.

Search and retrieval · Advanced · 8 lessons · about 114 minutes · https://devdump.katkode.com/courses/learning-to-rank

Why it matters: LambdaMART optimizes NDCG over ranking features.

Prerequisites: [Feature engineering for ranking](https://devdump.katkode.com/courses/ranking-features.md), [Ranking metrics: precision@k, recall@k, NDCG, MRR](https://devdump.katkode.com/courses/ranking-metrics.md)

## What you will learn

- Explain why NDCG has zero gradient almost everywhere and how pairwise and listwise surrogates such as ListNet and ListMLE get around it
- Compute a RankNet pair probability, cost and gradient, and accumulate pushes per document
- Compute a LambdaRank lambda as |delta NDCG| times the RankNet gradient and explain why it focuses on the top
- Walk through one LambdaMART round: fit a tree to lambdas, compute curvatures, set Newton leaf values, apply a learning rate
- Explain what loss LambdaRank optimizes under LambdaLoss and how a temperature shapes ApproxNDCG
- Choose between GBDT LambdaMART and a neural ranker, and configure label gain, truncation and normalization
- Train, early-stop and compare LambdaMART against baselines with query-level splits, a paired test and a serving-cost estimate

## Lesson 1: Why ranking needs its own loss function

A search engine retrieves a few hundred candidate documents for a query and must put the best ones on top. From the ranking features course you have a **feature vector** for every (query, document) pair: BM25, click-through rate (CTR for short: clicks divided by the times the result was shown), freshness and so on. From the ranking metrics course you have **NDCG**, which rewards putting highly relevant documents near the top.

**Learning to rank** (LTR) learns a scoring function $f(x)$ that maps a feature vector to one number. At query time you score every candidate and sort by score, highest first.

Training data is grouped by query. Each **query group** is a list of documents for one query, each with a graded relevance **label**: a human judge's grade, where a higher number means more relevant. This course follows Chris Burges's 2010 Microsoft Research overview, *From RankNet to LambdaRank to LambdaMART*, which uses five levels, $l \in \{0,1,2,3,4\}$, from 0 for irrelevant up to 4 for the most relevant. Labels are only comparable inside one group: a 2 for one query says nothing about a 2 for another.

The whole course uses one toy query with four documents. Their labels are A = 0, B = 2, C = 1, D = 0. Our current model (say, the first few trees of a boosted model, one built by adding small decision trees one at a time, as lesson 5 shows) gives scores A = 2.0, B = 1.0, C = 0.5, D = 0.0. So it ranks A first, the one document nobody wants.

$$
\mathrm{DCG@}T = \sum_{i=1}^{T} \frac{2^{l_i}-1}{\log_2(1+i)}, \qquad \mathrm{NDCG@}T = \frac{\mathrm{DCG@}T}{\max \mathrm{DCG@}T}
$$
*Burges, Eq. 5. DCG at T adds, over the top T positions, each document's gain, 2 to the label minus 1 (labels 0, 1, 2 give 0, 1, 3), divided by log base 2 of 1 plus its position. NDCG divides by the ideal DCG, the DCG of the list sorted by label, so a perfect order scores 1.*

The divisor is the position **discount**: 1 over log base 2 of (1 + position). It is 1 at position 1, 1 / log2 3 = 0.6309 at position 2, 1 / log2 4 = 0.5 at position 3 and 1 / log2 5 = 0.4307 at position 4, so a relevant document is worth less the further down it sits, where fewer users look. The @T means only the top T positions count: NDCG@10 ignores everything below position 10.

**Animation: The toy query under the current scores**
1. The model sorts by score: A, B, C, D. Positions are numbered from 1 on top.
2. Each position has a discount that shrinks with depth. DCG adds gain times discount: 0 + 3 x 0.6309 + 1 x 0.5 + 0 = 2.3928.
3. The ideal order is B, C, then A and D (both 0). Its DCG is 3 + 1 x 0.6309 = 3.6309, so NDCG = 2.3928 / 3.6309 = 0.6590.
4. Back to the model's order. The problem is visible: the label-0 document A holds position 1, the most valuable slot, and B is one position too low.

**Predict:** Suppose we keep B, C and D fixed and slowly lower A's score from 2.0 toward 0. How does NDCG change as $s_A$ decreases?

*Answer:* NDCG stays at exactly 0.6590 while $s_A > 1.0$, because the sorted order does not change. When $s_A$ drops below B's score of 1.0 it **jumps** to 0.9639 (order B, A, C, D), and below C's 0.5 it jumps again to 1.0000. Between the jumps it is perfectly flat, so its derivative with respect to the score is zero almost everywhere and undefined at the jumps.

**Animation: NDCG as a function of one document's score**
1. Flat at 0.6590 for every $s_A$ above B's score. Gradient descent on this curve gets a gradient of exactly 0 and never moves.
2. Move the slider: raising B's score moves the first step right. The steps sit at B's and C's scores, where A swaps with a document of a different label; passing D (also label 0) changes nothing.
3. This is the core difficulty Burges names: as functions of model scores, IR metrics are everywhere either flat or discontinuous, so plain gradient descent cannot optimize them.

> **key:** Ranking metrics depend on the scores only through the **sort**. Learning to rank works around that either by optimizing a smooth stand-in loss (RankNet, ListNet) or, in LambdaRank and LambdaMART, by writing down the gradient we want directly. The coming lessons build each of these.

**Quiz:** A teammate proposes training the ranker by computing NDCG@10 on each batch and backpropagating through it. What happens?
A. Training works but is slower, because NDCG is expensive to compute
B. The gradient of NDCG with respect to the scores is zero almost everywhere, so the weights barely change
C. It works only if the labels are binary
D. It overfits, because NDCG uses the labels directly

*Answer:* B. The gradient of NDCG with respect to the scores is zero almost everywhere, so the weights barely change. NDCG changes only when two documents swap order. Small score changes leave the sort, and therefore NDCG, unchanged, so the gradient is 0 (and undefined at the swap points). That is why LTR methods use a smooth surrogate or hand-designed gradients.

**Quiz:** Why must LTR training data be grouped by query rather than treated as one big table of rows?
A. Because gradient boosting needs equal-size groups
B. Because the model needs the query text as a feature
C. Because labels and metrics only compare documents for the same query, so pairs and NDCG must be formed within a group
D. Because rows from different queries have different numbers of features

*Answer:* C. Because labels and metrics only compare documents for the same query, so pairs and NDCG must be formed within a group. A label of 2 for one query is not comparable to a 2 for another. Pairwise losses only pair documents of the same query, and NDCG is computed per query and then averaged.

## Lesson 2: Pointwise, pairwise and listwise approaches

Tie-Yan Liu's survey *Learning to Rank for Information Retrieval* sorts LTR methods into three families by what one training example is and what the loss looks at. All three still learn a scoring function $f(x)$ applied to one document at a time; they differ only in training.

**Animation: Three ways to turn ranking into a loss**
1. Pointwise: each document is an independent example. Predict its label (regression) or its relevance class.
2. Pairwise: each example is two documents of the same query with different labels. The loss asks whether the more relevant one scores higher (RankNet, and Ranking SVM, a support vector machine trained on these pairs).
3. Listwise: the example is the whole list for a query, and the loss is defined on the list (ListNet, and ListMLE, which maximizes the probability the model gives the correct order).

**Pointwise** on our toy query: regress each score onto its label. The residuals (label minus score) are A: -2, B: +1, C: +0.5, D: 0. So the loss pushes hardest on A, which is right, but it also insists that C score exactly 1.0 and D exactly 0, even though only the order matters.

Liu lists the problems: the relative order between documents is never modeled, the position of a document in the list is invisible to the loss, and queries with many documents dominate the total loss.

**Pairwise** turns ranking into classification of pairs. Our query has 5 useful pairs: B over A, B over C, B over D, C over A and C over D. A and D share label 0, so that pair carries no preference and is skipped.

This models relative order directly, but Liu notes two weaknesses: every pair counts the same whether it sits at positions 1 and 2 or 50 and 51, and since the number of pairs can grow with the square of the number of documents, queries with many pairs dominate the loss.

**Listwise** losses look at the whole list. ListNet (Cao et al., 2007) turns scores into a probability for each document of being ranked first. It uses the Luce model, where a document's chance of being picked first is its positive weight divided by the sum of all weights; ListNet makes each score positive by taking e to the score, which turns this into a softmax. It does the same for the labels and minimizes the **cross entropy** between the two distributions: minus the sum, over documents, of target probability times log predicted probability, which is smallest when the prediction matches the target. (The full ListNet loss is over whole permutations, which costs m factorial terms for a list of m documents, so the paper also gives a top-k version; top-one is the cheap case.)

$$
P_s(j) = \frac{e^{s_j}}{\sum_k e^{s_k}}, \qquad L = -\sum_j P_y(j) \log P_s(j), \qquad \frac{\partial L}{\partial s_j} = P_s(j) - P_y(j)
$$
*ListNet top-one loss. P_s is a softmax of the scores, P_y of the labels; the loss is their cross entropy. As log P_s of j is s_j minus the log of the sum of e to every score, the gradient is minus P_y of j plus P_s of j times the sum of all P_y (which is 1): P_s minus P_y.*

**Animation: ListNet top-one probabilities on the toy query**
1. From the model scores (2.0, 1.0, 0.5, 0.0): A gets most of the top-one probability.
2. From the labels (0, 2, 1, 0): B should own most of it.
3. Cross entropy between them is 1.6583. The gradient P_s minus P_y pushes A down by 0.4967 and B up by 0.3972; D barely moves.

**ListMLE** (Xia, Liu, Wang, Zhang and Li, ICML 2008) uses the full Luce model instead of only the top-one case. The Plackett-Luce model builds a whole ordering by repeated picks: the first document is chosen with probability e to its score over the sum for all documents, the second from those left, and so on. ListMLE maximizes the likelihood of the label-sorted order, so its loss is minus the log of that probability.

On the toy query the label order is B, C, then A and D. The four picks have probabilities 0.2131 (B from all four), 0.1643 (C from C, A, D), 0.8808 (A from A, D) and 1. Their product is 0.0308, so the loss is 3.4793. A and D tie on label 0, and the order B, C, D, A is just as correct but gives loss 5.4793, because the model scores D far below A; ties in the labels need a convention for which order counts as the target.

$$
P(\pi \mid s) = \prod_{i=1}^{n} \frac{e^{s_{\pi(i)}}}{\sum_{k=i}^{n} e^{s_{\pi(k)}}}, \qquad L_{\mathrm{ListMLE}} = -\log P(\pi_y \mid s)
$$
*Xia et al., Eq. 9. pi(i) is the document at position i of the ordering, and pi_y is the order given by the labels. Each factor is a softmax over the documents not yet placed.*

> **warn:** A common mix-up: these families describe the **training loss**, not the model. A listwise-trained model still scores each document independently at serving time, so serving cost is the same for all three.

LambdaRank and LambdaMART, the core of this course, form their gradients from **pairs** but weight each pair by how much swapping it would change NDCG, which depends on the whole sorted list. They need RankNet first.

**Quiz:** Under a pointwise squared-error loss, a document with label 0 that the model scores at 0.3 and that is ranked 80th still produces a gradient. Why is that a problem for ranking?
A. It is not a problem: every residual should be driven to zero
B. The loss spends effort on documents whose position users never see, because position is invisible to a pointwise loss
C. Squared error cannot be minimized by gradient boosting
D. The gradient has the wrong sign for label-0 documents

*Answer:* B. The loss spends effort on documents whose position users never see, because position is invisible to a pointwise loss. Liu points out that pointwise losses ignore position, so they may overemphasize unimportant documents that are ranked low and never affect what users see.

**Quiz:** Query Q1 has 10 documents and query Q2 has 200, each with mixed labels. With an unnormalized pairwise loss, what goes wrong?
A. Nothing, because pairs are formed per query
B. Q1 dominates, because its pairs are more informative
C. Q2 dominates, because it can contribute vastly more pairs, so the loss stops tracking the per-query average NDCG
D. The model cannot be trained because pair counts differ

*Answer:* C. Q2 dominates, because it can contribute vastly more pairs, so the loss stops tracking the per-query average NDCG. Pair counts can grow quadratically with documents per query, so a few big queries dominate a pairwise loss. Liu describes query-level normalization (dividing by the query's pair count) as the fix; LightGBM, a gradient boosting library covered in lesson 7, also normalizes per query with lambdarank_norm.

## Lesson 3: RankNet: a probability for every pair

**RankNet** (Burges et al., ICML 2005, the International Conference on Machine Learning) was built at Microsoft Research for web search. The model can be anything whose output is differentiable in its parameters; the paper used a neural network. For a query, take each pair of documents $U_i, U_j$ (U for URL: Burges's documents are web results) with different labels and compute their scores $s_i = f(x_i)$ and $s_j = f(x_j)$. A sigmoid turns the score difference into the model's probability that $U_i$ should rank above $U_j$.

$$
P_{ij} = \frac{1}{1+e^{-\sigma(s_i - s_j)}}
$$
*The sigmoid parameter sigma sets how sharply the probability changes with the score gap. We use sigma = 1 throughout.*

The cost is the cross entropy between $P_{ij}$ and the target probability. Write $S_{ij} = 1$ if $U_i$ is labeled more relevant, $-1$ if less, $0$ if tied; the target is $\bar P_{ij} = (1+S_{ij})/2$, which is 1, 0 or one half. For two outcomes the cross entropy is the target times minus log $P_{ij}$, plus one minus the target, times minus log of one minus $P_{ij}$. Following Burges, list each pair once with the more relevant document first, so $S_{ij} = 1$, the target is 1, the second term drops out and $C = -\log P_{ij}$. Putting in the sigmoid gives the line below.

$$
C = \log\left(1 + e^{-\sigma(s_i - s_j)}\right)
$$
*RankNet cost for a pair where U_i should be above U_j (natural log).*

**Animation: RankNet probability and cost against the score gap**
1. Pair B over A: the gap is s_B - s_A = -1.0, the wrong way round. P = 0.2689 and the cost is 1.3133.
2. At a gap of 0 the cost is ln 2 = 0.693, not 0: documents with different labels but equal scores are still pushed apart, a built-in margin.
3. Far right (correct order, big gap) the cost goes to 0. Far left (wrong order) it becomes linear in the gap, so badly misordered pairs keep a steady pull.
4. A larger sigma makes the sigmoid steeper and the cost turn linear sooner.

Differentiating the cost with respect to the scores gives the quantity everything else in this course is built on. Write d for the gap $s_i - s_j$. The chain rule gives the derivative of $\log(1+e^{-\sigma d})$ as $-\sigma e^{-\sigma d} / (1+e^{-\sigma d})$, and multiplying top and bottom by $e^{\sigma d}$ turns it into $-\sigma / (1+e^{\sigma d})$. Since d contains $-s_j$, the derivative for $s_j$ is the same with the sign flipped. Burges calls it $\lambda_{ij}$:

$$
\lambda_{ij} \equiv \frac{\partial C}{\partial s_i} = \frac{-\sigma}{1 + e^{\sigma(s_i - s_j)}} = -\frac{\partial C}{\partial s_j}
$$
*Burges Eq. 3 with S_ij = 1. It is negative, meaning raising s_i lowers the cost. We will work with its size, the push, sigma / (1 + e^(sigma (s_i - s_j))).*

For B over A: push = 1 / (1 + e^(-1)) = 0.7311. B should go up by that much and A down by the same. Pairs already in the right order with a large gap give a push near 0.

**The factorization.** Rather than updating the weights after every pair, sum the contributions per document first: $\lambda_i = \sum_{j:\{i,j\}\in I} \lambda_{ij} - \sum_{j:\{j,i\}\in I} \lambda_{ji}$, where I is the set of pairs, each listed with its more relevant document first. In words, document i adds $\lambda_{ij}$ from every pair where it is the more relevant one and subtracts $\lambda_{ji}$ from every pair where it is the less relevant one. With Burges's sign, $\lambda_i$ is negative for a document that should move up; the trace below tracks the push $-\lambda_i$, so positive means up. Then one backward pass per document suffices. Burges reports this took training time from close to quadratic in the number of documents per query to close to linear, and it is the observation that led to LambdaRank.

**Animation: Accumulating RankNet pushes per document**
1. Start: every document's accumulated push is 0. Scores are the current model's.
2. Pair B over A: gap -1.0, push 0.7311. B gains it, A loses it.
3. Pair B over C: gap +0.5, push 0.3775. B gains it, C loses it.
4. Pair B over D: gap +1.0, push 0.2689. B gains it, D loses it.
5. Pair C over A: gap -1.5, push 0.8176. C gains it, A loses it.
6. Pair C over D: gap +0.5, push 0.3775. C gains it, D loses it.
7. Final RankNet pushes. A gets the largest push down, B the largest up. Note D: it gets a sizable push down even though it already sits in last place.

> **tip:** RankNet does not need graded labels, only a set of preferred pairs. Burges notes the pairs can even be inconsistent, for example from a confused judge who prefers U1 to U2, U2 to U3 and U3 to U1.

**Quiz:** Two documents with different labels currently have identical scores. What is the RankNet cost of that pair (sigma = 1)?
A. 0, because the scores are not in the wrong order
B. ln 2, about 0.693, so the pair is still pushed apart
C. Infinite, because the probability is undefined
D. 1, the maximum of the sigmoid

*Answer:* B. ln 2, about 0.693, so the pair is still pushed apart. At s_i = s_j the sigmoid gives P = 0.5 and C = ln(1 + e^0) = ln 2. Burges calls this a built-in margin: equal scores for differently labeled documents are still penalized.

**Quiz:** A pair is correctly ordered with a gap of 6 (sigma = 1). Roughly how big is its push?
A. About 0.0025, close to zero
B. About 0.5
C. About 1, the maximum
D. Exactly 0

*Answer:* A. About 0.0025, close to zero. Push = 1 / (1 + e^6) = 0.0025. Well-separated, correctly ordered pairs contribute almost nothing, so RankNet focuses on misordered or close pairs. It never reaches exactly 0.

## Lesson 4: LambdaRank: weight each pair by what a swap does to NDCG

RankNet minimizes (a smooth version of) the **number of misordered pairs**. That is not what NDCG measures. Burges illustrates it with a list where moving the top result down three places and the bottom relevant result up five cuts pairwise errors from 13 to 11, yet makes the top of the list worse. RankNet's pushes grow with the number of pairwise errors a document is involved in; for NDCG we want the biggest pushes near the top.

**LambdaRank** (Burges, Ragno and Le, 2006) keeps RankNet's pair push and multiplies it by $|\Delta \mathrm{NDCG}|$: the change in NDCG if the two documents swapped rank positions with everything else fixed. It never writes down the loss first; it specifies the gradient directly, computed **after** sorting by the current scores, which sidesteps the flat and discontinuous metric.

$$
\lambda_{ij} = \frac{-\sigma\, |\Delta \mathrm{NDCG}_{ij}|}{1+e^{\sigma(s_i - s_j)}}, \qquad |\Delta \mathrm{NDCG}_{ij}| = \frac{\left|(2^{l_i} - 2^{l_j})\left(\frac{1}{\log_2(1+r_i)} - \frac{1}{\log_2(1+r_j)}\right)\right|}{\max \mathrm{DCG}}
$$
*Burges Eq. 6: the RankNet gradient times |delta NDCG|. A swap changes only the two documents' own terms, so the change is the gain difference (the minus 1s cancel) times the discount difference at their ranks r_i and r_j, divided by the ideal DCG.*

Worked pair, B over A. Currently A is at rank 1 and B at rank 2. Swapping them changes DCG by (3 - 0) x (1 - 0.6309) = 1.1072, so $|\Delta \mathrm{NDCG}|$ = 1.1072 / 3.6309 = 0.3049. The RankNet push was 0.7311, so the LambdaRank push is 0.7311 x 0.3049 = **0.2229**.

**Animation: All five pairs: RankNet push times |delta NDCG|**
1. Each pair of differently labeled documents, with their current ranks. The pair A, D is absent because both have label 0.
2. The RankNet push depends only on the score gap. C over A is the most misordered pair (gap -1.5), so RankNet pushes it hardest.
3. |delta NDCG| depends on gains and positions. B over A involves rank 1 and the biggest gain gap, so swapping it matters most. C over D sits at ranks 3 and 4 with gains 1 and 0, so it barely matters.
4. The product. B over A now dominates at 0.2229, more than C over A at 0.1126, even though its RankNet push was smaller. C over D shrinks to 0.0072.

Accumulate per document exactly as before: each pair adds its lambda to the more relevant document's upward push and subtracts it from the other's. Because every pair adds equal and opposite amounts, the pushes in one query always sum to zero.

**Animation: Accumulated pushes per document**
1. Positive means push the score up, negative means push it down. Both methods agree on direction: B and C up, A and D down.
2. The sizes differ. With RankNet, D (already last) gets -0.646, almost as much as C. With LambdaRank, D gets only -0.0517: moving D cannot improve NDCG much.

**Predict:** Express each document's push as a share of the total push size in its method. Which document loses the most share when we switch from RankNet to LambdaRank?

*Answer:* D. Its share falls from 14.7% to 6.7%, and C's falls from 18.6% to 12.0%. A and B, the pair fighting over position 1, rise from 35.3% and 31.4% to 43.3% and 38.0%. LambdaRank concentrates effort where NDCG is decided: the top.

**Animation: Share of total push, RankNet vs LambdaRank**
1. RankNet: the push is spread by how many misordered or close pairs each document is in.
2. LambdaRank: weighted by |delta NDCG|, the fight over position 1 (A and B) takes over 80% of the push.

Two more facts from Burges. First, LambdaRank was shown **empirically** to optimize NDCG directly: at the trained weights, random perturbations in weight space only lowered average NDCG. The test calls for 459 random directions, a number set by a confidence target: if even 1% of directions improved NDCG, the chance that n random tries all miss them is 0.99 to the n, and making that at most 1% needs n at least ln 0.01 / ln 0.99 = 458.2, so 459. Second, to target another metric you replace $|\Delta \mathrm{NDCG}|$ by the change in that metric, such as mean average precision (MAP) or mean reciprocal rank (MRR). XGBoost, a gradient boosting library covered in lesson 7, implements this swap as its `rank:map` objective.

> **key:** A lambda is a RankNet pair gradient scaled by how much the metric would change if the pair swapped. Pairs that cannot change the top of the list get almost no weight.

**Quiz:** You optimize NDCG@10. Two documents with very different labels sit at ranks 40 and 41. What is their lambda?
A. Large, because their labels differ a lot
B. Zero, because swapping two documents both below position 10 does not change NDCG@10
C. The RankNet push, unchanged
D. Negative for both documents

*Answer:* B. Zero, because swapping two documents both below position 10 does not change NDCG@10. With truncation at T = 10, positions beyond 10 contribute nothing to DCG@10, so swapping them changes NDCG@10 by 0 and the lambda is 0. Pairs need at least one document inside the top 10 to matter.

**Quiz:** After computing lambdas for a query, a teammate finds the per-document pushes sum to 0.37. What does that tell you?
A. Nothing: sums vary from query to query
B. The query has more relevant than irrelevant documents
C. The learning rate is too high
D. There is a bug: each pair adds equal and opposite pushes, so the total must be 0

*Answer:* D. There is a bug: each pair adds equal and opposite pushes, so the total must be 0. Every pair adds lambda to one document and subtracts it from the other, so the sum over a query is exactly zero (up to rounding).

## Lesson 5: LambdaMART: boosted trees that fit the lambdas

**MART** (multiple additive regression trees, Friedman's gradient boosting) builds the model as a sum of small regression trees, $F_N(x) = \sum_i \alpha_i f_i(x)$, where $f_i$ is the i-th tree, $\alpha_i$ its weight and N the number of trees so far. A regression tree splits rows by feature thresholds and outputs one number per leaf. Each new tree is fit to the gradient of the cost with respect to the current scores at every training row, then added with a small step. MART never needs the cost itself, only those per-row gradients.

LambdaRank supplies exactly that: a gradient (the lambda) per document. **LambdaMART** is the combination. Burges notes that an ensemble of LambdaMART rankers won Track 1 of the Yahoo Learning to Rank Challenge, a 2010 public competition on Yahoo's own web search data (query and document feature vectors with labels from 0 to 4); Track 1 was the standard ranking task.

One boosting round, as in Burges's algorithm box:

1. Score every row with the current model, sort each query group, and compute each document's lambda $\lambda_i$ and weight $w_i$ (its curvature, defined below).
2. Fit a regression tree to the lambdas of **all** queries together, choosing splits by least squares.
3. Set each leaf's value with one Newton step (below).
4. Add the tree times a learning rate $\eta$, a number below 1 such as 0.1 that shrinks every step, to every row's score.

The **Newton step** comes from Newton's method for optimization. Near the current scores, approximate the utility (Burges's name for the quantity to maximize, here the pair objective weighted by the change in NDCG) by a parabola with slope g and a downward curvature of size h; the parabola's slope after a step t is g minus h times t, which is zero at t = g / h, so it peaks a step g / h away. A leaf moves all its documents by the same amount, so its g is the sum of their lambdas and its h the sum of their per-document curvatures $w_i$. Each pair's push is sigma times the NDCG swap change times rho, where rho is the sigmoid of the wrong-way gap. A sigmoid's slope is rho times one minus rho, so differentiating once more gives sigma squared times the NDCG swap change times rho times one minus rho.

$$
\gamma_{\text{leaf}} = \frac{\sum_{i \in \text{leaf}} \lambda_i}{\sum_{i \in \text{leaf}} w_i}, \qquad w_i = \sum_{\text{pairs with } i} \sigma^2\, |\Delta \mathrm{NDCG}_{ij}|\, \rho_{ij}(1-\rho_{ij}), \quad \rho_{ij} = \frac{1}{1+e^{\sigma(s_i - s_j)}}
$$
*Burges Section 7. The leaf value is the sum of the leaf's lambdas (signed pushes, positive means up) over the sum of its weights w_i, where each w_i adds sigma squared times |delta NDCG| times rho times (1 minus rho) over the document's pairs.*

**Animation: Where the leaf denominators 0.1175 and 0.1514 come from**
1. rho is each pair's RankNet push from the RankNet lesson (sigma = 1), the sigmoid of the wrong-way gap.
2. Its slope rho(1 - rho) peaks at 0.25 when rho is one half, an undecided pair. C over A is badly misordered (rho 0.8176), so its curvature is the smallest, 0.1491.
3. Times sigma squared (1 here) and |delta NDCG| gives each pair's curvature. B over A, the fight for position 1, carries the most: 0.0600.
4. Each document adds the curvature of every pair it is in; unlike the lambda, both documents get a plus. w_A = 0.0600 + 0.0205 = 0.0805 and w_D = 0.0325 + 0.0045 = 0.0370, so the A, D leaf divides by 0.1175.
5. w_B = 0.0600 + 0.0169 + 0.0325 = 0.1094 and w_C = 0.0169 + 0.0205 + 0.0045 = 0.0420 (summed before rounding), so the B, C leaf divides by 0.1514.

**Animation: What the first tree is trained on**
1. Each document has two features. To keep the arithmetic visible, the tree is a stump (one split, two leaves) and there is just this one query.
2. The regression target is the lambda from the LambdaRank lesson, not the label. B and C want to go up, A and D down.
3. Click-through rate (CTR, clicks per time shown) already separates them: A and D have CTR at most 0.05, B and C at least 0.22. A split on CTR between 0.05 and 0.22 should fit the targets well.

**Animation: Squared error of each candidate split**
1. Every threshold between adjacent feature values is a candidate. For each, the leaves predict the mean lambda of their rows and we add up the squared errors.
2. The winner is CTR <= 0.135 with squared error 0.0607, splitting {A, D} from {B, C}. BM25 <= 2.6 and CTR <= 0.26 tie at 0.0949: both isolate B.

**Animation: The fitted stump and its Newton leaf values**
1. The split chosen by least squares on the lambdas.
2. Newton step per leaf. Left: -0.3872 / 0.1175 = -3.2952. Right: +0.3872 / 0.1514 = +2.5575. The leaf sums are equal and opposite because all lambdas of a query sum to zero.
3. With learning rate 0.1, A and D move by -0.3295 and B and C by +0.2557.

**Predict:** After this first tree (learning rate 0.1), A's score falls from 2.0 to 1.670 and B's rises from 1.0 to 1.256. Does NDCG improve?

*Answer:* No. NDCG is still 0.6590, because A is still above B; the gap shrank from 1.0 to 0.415. The second tree (again a CTR split) brings A to 1.425 and B to 1.450, B passes A, and NDCG jumps to 0.9639. Many small steps accumulate until the order flips; NDCG only reports the flips.

**Animation: Scores after each boosting round**
1. Round 0: the starting scores. Order A, B, C, D, NDCG 0.6590.
2. After tree 1: same order, NDCG still 0.6590, but A and B are now 0.415 apart instead of 1.0. D goes negative (shown by bar height; its sign is in the label).
3. After tree 2: B (1.450) passes A (1.425). Order B, A, C, D and NDCG 0.9639. Getting C above A too needs more trees and richer splits.

**Animation: The LambdaMART training loop**
1. Start from a base model's scores, which Burges notes allows model adaptation (tuning an existing ranker to a new domain), or from zero.
2. Lambdas are computed per query after sorting by current scores, because |delta NDCG| depends on positions.
3. One tree is fit to the lambdas of all queries at once, so a split must work across queries. That only works because features like CTR mean the same thing in every query.
4. Newton step per leaf, then add the tree scaled by eta.

> **warn:** Simplified for teaching: one query and a stump with least-squares splits, as in Burges's description. LightGBM and XGBoost grow deeper trees from millions of rows and choose splits with a gain computed from summed gradients and hessians (second derivatives, like the w_i above), and LightGBM also rescales the pushes per query when lambdarank_norm is on. The mechanism, fitting trees to lambdas, is the same.

> **key:** LambdaMART = gradient boosted regression trees whose regression targets are the LambdaRank lambdas, recomputed after re-sorting at every round.

**Quiz:** The Newton leaf value for B and C was +2.557, yet we only added +0.256. Why use a learning rate below 1?
A. Because taking smaller steps than the locally optimal one acts as regularization and usually improves test accuracy
B. Because the Newton step is always wrong in sign
C. Because NDCG is bounded by 1
D. Because the lambdas must sum to zero

*Answer:* A. Because taking smaller steps than the locally optimal one acts as regularization and usually improves test accuracy. Burges: a step smaller than the optimal one acts as regularization that can significantly improve test accuracy. The lambdas are also recomputed after each tree, so a huge step would be based on stale positions.

**Quiz:** Which statement about what one LambdaMART tree learns is correct?
A. It predicts each document's relevance label
B. It predicts NDCG for each query
C. It predicts the per-document lambdas from the features, pooled over all queries
D. It learns a separate tree for each query

*Answer:* C. It predicts the per-document lambdas from the features, pooled over all queries. The regression targets are the lambdas, and Burges stresses that each tree models the lambdas for the entire dataset, not a single query. Labels decide which pairs exist and which way each is pushed, and they set |delta NDCG|; the tree never sees them as targets.

## Lesson 6: Beyond lambdas: LambdaLoss, ApproxNDCG and neural rankers

LambdaRank wrote down a gradient and never a loss, so lesson 4 could only check it empirically: random weight perturbations never improved NDCG. Two lines of work since then answer the obvious questions. What loss are the lambdas the gradient of? And can we make NDCG itself smooth, so that ordinary gradient descent works on it? A third question is practical: once the loss is fixed, should the scorer be a tree ensemble or a neural network?

**LambdaLoss** (Wang, Li, Golbandi, Bendersky and Najork, CIKM 2018) treats the ranked list as a hidden variable. The scores define a distribution over all orderings, and the loss is minus the log of the average, over those orderings, of the labels' likelihood. Keep only the single ordering that sorts by the current scores (a hard assignment) and fit it by EM, expectation maximization, which alternates two steps: sort by the current scores (E), then fit the model with that order held fixed (M). The M-step loss is the line below, exactly LambdaRank's weighted RankNet cost. So LambdaRank's gradients come from a well-defined loss after all. LambdaMART does not solve each M-step fully: each new tree takes one gradient step on this loss from the current model, a shortcut the authors call a heuristic that speeds convergence.

$$
l(y, s) = \sum_{y_i > y_j} |\Delta \mathrm{NDCG}_{ij}| \, \log_2\!\left(1 + e^{-\sigma (s_i - s_j)}\right)
$$
*Wang et al., Eq. 11. The base-2 log only rescales RankNet's natural-log cost by a constant.*

What the bound means: write the **NDCG cost** as the gain lost to discounting, the sum of $G_i (1 - 1/D_i)$, where $G_i$ is document i's gain divided by the ideal DCG and $D_i = \log_2(1+i)$ is the discount divisor at rank i. Wang et al. prove that the LambdaRank loss bounds this cost from above, but only coarsely. Their tighter **NDCG-Loss2** keeps the same pair form and replaces the pair weight $|1/D_{r_i} - 1/D_{r_j}|$, which depends on where the two documents sit, with $\delta_{ij} = |1/D_{|r_i - r_j|} - 1/D_{|r_i - r_j| + 1}|$, which depends only on how far apart they are.

**Animation: Pair weights on the toy query: LambdaRank vs NDCG-Loss2**
1. Both weights multiply the gain difference and divide by the ideal DCG. LambdaRank's is |delta NDCG| from the LambdaRank lesson.
2. B over A sits at ranks 1 and 2, where the two discount differences coincide, so both weights are 0.3049.
3. Adjacent pairs lower down (B over C at 2 and 3, C over D at 3 and 4) get much more weight under NDCG-Loss2: 0.2033 vs 0.0721 and 0.1016 vs 0.0191.
4. C over A is two ranks apart, so NDCG-Loss2 gives it 0.0361 against LambdaRank's 0.1377. Weights now depend on rank distance, not on absolute position.

Does the tighter bound help? In Wang et al.'s LightGBM experiments NDCG-Loss2 alone overfit, and validation picked far fewer leaves than for LambdaMART (50 against 200 on MSLR-WEB30K, Microsoft's learning to rank dataset of about 31,500 queries, whose 10,000-query sample MSLR-WEB10K is the one lesson 8 trains on). Their hybrid **NDCG-Loss2++** adds the two pair weights, LambdaRank's plus 5 times NDCG-Loss2's, and was significantly better than LightGBM's LambdaMART on the Yahoo and WEB30K datasets. A tighter bound needs regularization; the LambdaRank weight supplies it.

**ApproxNDCG** comes from the general approximation framework for the direct optimization of information retrieval (IR) measures by Tao Qin, Tie-Yan Liu and Hang Li (Microsoft Research report 2008, journal version 2010), a different Qin from the 2021 benchmark below. A document's rank is 1 plus the number of documents scored above it, a sum of step functions. Replace each step by a sigmoid of the score difference divided by a **temperature** T, and the rank, and with it NDCG, becomes differentiable. TF-Ranking's `ApproxNDCGLoss` implements this with a default temperature of 0.1 and returns minus the approximate NDCG as the loss.

$$
\widehat{\mathrm{rank}}_i = 1 + \sum_{j \ne i} \frac{1}{1 + e^{-(s_j - s_i)/T}}, \qquad \mathrm{ApproxNDCG} = \frac{1}{\max \mathrm{DCG}} \sum_i \frac{2^{l_i} - 1}{\log_2\!\left(1 + \widehat{\mathrm{rank}}_i\right)}
$$
*As in TF-Ranking's ApproxNDCGLoss. When T goes to 0 each sigmoid becomes the step 1 if s_j > s_i, so the approximate rank becomes the true rank.*

**Animation: The rank of A as its score moves: true step vs sigmoid approximation**
1. The true rank is a staircase: flat, then a jump each time A passes another document. Its slope is 0 almost everywhere, the problem from lesson 1.
2. At T = 1 the approximation is smooth everywhere, but loose: at A's current score 2.0 it says rank 1.5706, although A is first.
3. At T = 0.1 it hugs the staircase (1.0000 at score 2.0) and has a usable slope only within a few tenths of each step.
4. Large T: smooth and biased. Small T: accurate and flat again. The temperature trades one for the other.

**Animation: Approximate ranks, ApproxNDCG and its gradient on the toy query**
1. T = 1: ranks are blurred toward each other and ApproxNDCG is 0.6130, against the true 0.6590. The gradient says raise B, lower A and D.
2. T = 0.1: ranks are nearly exact and ApproxNDCG is 0.6579, but every gradient is tiny. The largest, B's, is 0.009; at T = 0.01 they all round to 0.

**Predict:** At T = 1 the gradient for C is negative: raising C's score would lower ApproxNDCG, although C (label 1) should move above A. Why?

*Answer:* C's score also appears in every other document's approximate rank. Raising $s_C$ lowers C's own rank, worth +0.0173, but it raises B's approximate rank too, because the sigmoid of $s_C - s_B$ grows, and B carries gain 3. That costs 0.0269, so the net is -0.0096. True NDCG has no such coupling until C actually passes B. Smooth surrogates are differentiable, but their gradients are not always the ones the metric would want.

**NeuralNDCG** (Pobrotyn and Białobrzeski, 2021) relaxes the sort itself rather than the rank. It uses NeuralSort, which turns scores into a soft permutation matrix: each row is a distribution over which document sits at that position, and a temperature controls how close it is to a hard sort. Gains are then discounted by these soft positions. The authors show it can approximate NDCG arbitrarily closely and report it beating earlier direct NDCG optimizers.

Do these losses make neural rankers win? Qin, Yan, Zhuang and colleagues (ICLR 2021) benchmarked carefully on Web30K, Yahoo and Istella, three large web search datasets with only numeric features. LightGBM's LambdaMART beat the LambdaMART in RankLib (a Java library from the Lemur project whose trees default to 10 leaves) and every recent neural method, sometimes by as much as 15 percent relative. Some papers had claimed state of the art by comparing against the weaker RankLib version. The authors then fixed three neural weaknesses: a log1p transform of every feature, $\mathrm{sign}(x)\ln(1+|x|)$, for long-tailed features; Gaussian noise as data augmentation, which helped only once the network had extra capacity from self-attention (plain feed-forward networks got worse with noise); and self-attention over the list, whose output scales each document's hidden vector element by element (a latent cross). The result is DASALC, Data Augmented Self-Attentive Latent Cross. It trains with a plain softmax cross entropy, so its gains come from features and architecture, not a cleverer loss.

**Animation: Web30K test NDCG@10 (Qin et al., ICLR 2021, Tables 2 and 3)**
1. Neural methods from the literature (ApproxNDCG with a feed-forward network, and SetRank re-ranking RankLib's output) beat RankLib's LambdaMART but trail LightGBM's 51.48 by over 4 points.
2. DASALC reaches 52.88 and an average of 3 to 5 runs (DASALC-ens) 53.73, significantly above LightGBM on Web30K. On Yahoo and Istella it was mostly on par.

So on hand-built numeric features, a well-tuned GBDT LambdaMART is the baseline to beat, and the neural side needs care to match it. Neural rankers are the natural choice when the input is raw text or embeddings: Qin et al. note that there the gains come from semantic modeling of sparse input, where trees do poorly. They are also composable: their loss and layers can be trained together with other neural parts, such as attention over the whole list, and a cross-encoder's relevance score often enters a LambdaMART model as one more feature. Two libraries implement these losses: TF-Ranking (TensorFlow) and [allRank](https://github.com/allegro/allRank) (PyTorch), which ships ListNet, ListMLE, RankNet, LambdaRank, LambdaLoss, ApproxNDCG and NeuralNDCG.

> **warn:** A new ranking loss or model is only as convincing as its baseline. Qin et al. found papers claiming state of the art against RankLib's LambdaMART while trailing LightGBM's. Compare against a tuned LightGBM or XGBoost LambdaMART on the same fold.

> **key:** LambdaRank optimizes a well-defined, if coarse, upper bound on NDCG cost (LambdaLoss). Smooth approximations such as ApproxNDCG and NeuralNDCG trade accuracy against gradient size through a temperature. On numeric features, tuned GBDT LambdaMART remains the bar.

**Quiz:** Why does ApproxNDCG need a temperature T in its sigmoid rank approximation?
A. Because the sigmoid is undefined for negative score differences
B. To normalize scores across queries of different lengths
C. To make the loss convex
D. To trade accuracy for gradient: large T gives smooth but biased ranks, small T gives near-exact ranks with gradients near zero

*Answer:* D. To trade accuracy for gradient: large T gives smooth but biased ranks, small T gives near-exact ranks with gradients near zero. On the toy query T = 1 gives ApproxNDCG 0.6130 against the true 0.6590, with useful gradients; T = 0.1 gives 0.6579 but gradients of at most 0.009, and at T = 0.01 they vanish. The temperature sets where on that tradeoff the loss sits.

**Quiz:** Your team's new neural ranker, trained on MSLR's 136 numeric features, beats RankLib's LambdaMART by 1.5 NDCG@10 points. What should you do before claiming an improvement?
A. Train LightGBM's LambdaMART with tuned trees on the same fold and compare against it with a paired test
B. Nothing: LambdaMART is the standard baseline and you beat it
C. Switch the neural model to ApproxNDCG, since it optimizes NDCG directly
D. Report NDCG@1 as well, since neural models do better at the top

*Answer:* A. Train LightGBM's LambdaMART with tuned trees on the same fold and compare against it with a paired test. Qin et al. found LightGBM's LambdaMART several points above RankLib's on Web30K, and recent neural methods behind it. A 1.5-point win over RankLib may still be a loss against the stronger implementation.

## Lesson 7: LambdaMART in practice: libraries, knobs and click bias

Both major gradient boosting libraries ship LambdaMART. In LightGBM, the ranking model class `LGBMRanker` defaults to `objective="lambdarank"`. In XGBoost the default ranking objective is `rank:ndcg`, which the docs describe as LambdaMART; `rank:pairwise` is the RankNet objective and `rank:map` swaps in mean average precision.

Both need to know where each query group starts and ends, and both expect rows sorted by query.

```
import lightgbm as lgb

# rows sorted by query; group = rows per query, sum(group) == len(X)
ranker = lgb.LGBMRanker(
    objective="lambdarank",
    n_estimators=500,
    learning_rate=0.05,
    label_gain=[0, 1, 3, 7, 15],       # gain per integer label 0..4
    lambdarank_truncation_level=20,
)
ranker.fit(X_train, y_train, group=[10, 20, 40, 10, 10, 10],
           eval_set=[(X_val, y_val)], eval_group=[val_groups],
           eval_at=[5, 10])
scores = ranker.predict(X_candidates)   # sort descending to rank
```
*LightGBM. The group example is the one from the LGBMRanker docs: 6 queries over 100 rows.*

```
import xgboost as xgb

# qid must be sorted in non-decreasing order
ranker = xgb.XGBRanker(
    objective="rank:ndcg",
    lambdarank_pair_method="topk",
    lambdarank_num_pair_per_sample=10,   # truncation level for topk
    n_estimators=500,
)
ranker.fit(X_train, y_train, qid=qid_train)
```
*XGBoost. Labels are graded integers; qid gives the query of each row.*

The knobs map directly onto the formulas you computed:

- **label_gain** (LightGBM): the gain of each integer label. The default is 0, 1, 3, 7, 15, ... (that is $2^l - 1$), and every label must be smaller than the number of entries. XGBoost's `ndcg_exp_gain` (default true) chooses the same exponential gain.
- **Truncation**: LightGBM's `lambdarank_truncation_level` (default 30) only forms pairs in which at least one document is within that many top positions of the current sorted list. XGBoost's `topk` pair method (the default) does the same with `lambdarank_num_pair_per_sample` as the level.
- **Normalization**: `lambdarank_norm` (LightGBM, default true) normalizes lambdas per query for unbalanced data, the query-imbalance problem from the pairwise lesson.
- **eval_at**: NDCG positions to report; LightGBM defaults to 1 to 5.

Three practical knobs matter once you leave the defaults:

- **Non-default label scales.** With the default gains a 0 to 10 scale gives label 10 a gain of 1023 and label 9 only 511, so pairs that involve the top grade dominate the lambdas. If your grades are closer to equally spaced, pass your own list, such as `label_gain=[0, 1, 2, ..., 10]`; it needs one entry per label value.
- **Query normalization.** Setting `lambdarank_norm=False` turns off the per-query normalization from the list above and gives the original LambdaRank. XGBoost also normalizes its leaf values by the lambda gradient, switched off with `lambdarank_normalization=False`.
- **Truncation and candidate depth.** A query group only holds the candidates your first stage returned, so build training groups from the retriever you actually serve with. If every group has 20 documents, any truncation level of 20 or more forms every pair and changes nothing. LightGBM's docs suggest a level slightly above the k of the NDCG@k you care about, such as k + 3.

**Predict:** You set `lambdarank_truncation_level=3`, but users scroll through 10 results. Predict the effect on ranks 4 to 10.

*Answer:* Pairs where both documents sit below position 3 in the current sorted list produce no lambdas, so the model gets no signal for ordering positions 4 to 10 among themselves. A pair still counts if one of its documents is in the top 3. Set the truncation level at least as deep as the positions you care about, or deeper.

**Where labels come from.** Human judgments are expensive, so many systems train on clicks, and clicks are biased by **position**: people examine top results more often. Joachims, Swaminathan and Schnabel (WSDM 2017) model a click as a result being **examined** and **relevant**, and weight each click by 1 over its examination probability, the **propensity** (inverse propensity scoring, IPS). How propensities are estimated, clipped and checked is the subject of the follow-on course on click models and unbiased learning to rank.

**Animation: Correcting position bias with propensity weights**
1. Two equally relevant results over 100 impressions. Joachims et al. simulated examination as (1/rank)^eta, where eta sets the bias strength (not a learning rate); eta = 1 gives 1/rank: X at rank 1 is always examined, Y at rank 4 a quarter of the time.
2. Expected clicks if users click whenever they examine a relevant result: X gets 100 and Y 25. Trained on raw clicks, the model learns X is four times better.
3. IPS divides each click by its propensity: 100 / 1 = 100 and 25 / 0.25 = 100. The two are equal again, as their true relevance is.

Both libraries can debias inside LambdaMART. XGBoost's `lambdarank_unbiased` (experimental) implements Unbiased LambdaMART (Hu, Wang, Peng and Li, WWW 2019), which estimates the position bias at clicked and at unclicked positions jointly with the ranker, through its pairwise loss. LightGBM takes each row's display position and fits the score as a sum $s(x, pos) = f(x) + g(pos)$: a relevance part from the features plus a position part. Training fits both, and only $f$ is kept as the ranker; `lambdarank_position_bias_regularization` shrinks the position factors.

> **key:** In production, LambdaMART is the training objective of a tree ensemble that rescores the top candidates of a first-stage retriever. Its quality depends on labels (judgments or debiased clicks), query-grouped data, and a truncation level that matches the positions users see.

**Quiz:** Your LightGBM ranker fails with an error about labels after you switch to a 0 to 10 relevance scale. What is the likely cause?
A. LambdaRank only supports binary labels
B. group sizes must be equal
C. label_gain was set to five values, and every label must be smaller than the number of label_gain entries
D. eval_at must include 10

*Answer:* C. label_gain was set to five values, and every label must be smaller than the number of label_gain entries. LightGBM looks up each label's gain in label_gain, so labels must be smaller than its length. The default list has 31 entries, but a custom five-entry list only supports labels 0 to 4.

**Quiz:** Your first stage passes 12 candidates per query to the ranker and you show 10. A teammate wants to compare `lambdarank_truncation_level=13` against the default 30. What will the comparison show?
A. No difference in the pairs used: with at most 12 documents per query, both levels already form every pair
B. Level 30 is better, because it uses more pairs per query
C. Level 13 is better, because it matches NDCG@10 plus 3
D. Level 30 fails, because the level cannot exceed the group size

*Answer:* A. No difference in the pairs used: with at most 12 documents per query, both levels already form every pair. Truncation keeps pairs with at least one document in the top T of the current order. With 12 documents in a group, every pair qualifies for any T of 12 or more, so the two runs see the same pairs. Truncation only matters when groups are deeper than the level.

**Quiz:** Which change makes XGBoost optimize mean average precision instead of NDCG while keeping the LambdaMART machinery?
A. objective="rank:pairwise"
B. lambdarank_pair_method="mean"
C. ndcg_exp_gain=False
D. objective="rank:map"

*Answer:* D. objective="rank:map". rank:map uses LambdaMART with the change in MAP in place of the change in NDCG, the substitution Burges describes. rank:pairwise is plain RankNet, with no metric weighting.

## Lesson 8: Train, tune and evaluate a LambdaMART ranker end to end

Every number so far came from one query with four documents. This lesson runs the whole workflow on a real benchmark: load grouped data, keep the splits by query, train against baselines with early stopping, read the learning curves, test the difference, and estimate the serving cost. Everything below was run on a CPU with 2 threads; each model trains in under 30 seconds.

**MSLR-WEB10K** is a Microsoft Research learning to rank dataset: 10,000 queries, one 136-dimensional feature vector per query-URL pair, and labels from 0 (irrelevant) to 4 (perfectly relevant). It is split into five parts, S1 to S5, and Fold1 trains on S1 to S3, validates on S4 and tests on S5: 6,000, 2,000 and 2,000 queries with 723,412, 235,259 and 241,521 rows (the sizes Wang et al. report, and what we loaded). Each line reads `label qid:<query> 1:<value> 2:<value> ...`, the svmlight format with a query id. Feature 110 is BM25 over the whole document.

> **warn:** Split by query, never by row. If some documents of a query sit in training and others in test, the model has already seen that query's label pattern, and the test NDCG measures memory rather than how it ranks a new query. MSLR's folds are split by query; check it, as the code does, whenever you build your own splits.

```
import numpy as np, lightgbm as lgb
from sklearn.datasets import load_svmlight_file

def load(path):
    X, y, qid = load_svmlight_file(path, query_id=True)
    assert np.all(np.diff(qid) >= 0)      # rows grouped by query
    _, sizes = np.unique(qid, return_counts=True)
    return X, y.astype(int), qid, sizes

Xtr, ytr, qtr, gtr = load("Fold1/train.txt")
Xva, yva, qva, gva = load("Fold1/vali.txt")
Xte, yte, qte, gte = load("Fold1/test.txt")
print(len(gtr), len(gva), len(gte), len(ytr), len(yva), len(yte))
print("queries in both train and test:", len(set(qtr) & set(qte)))

def ndcg10(y, s, qid, k=10):          # one value per query
    out = []
    for q in np.unique(qid):
        m = qid == q; g = 2.0 ** y[m] - 1
        top = g[np.argsort(-s[m], kind="stable")][:k]
        ideal = np.sort(g)[::-1][:k]
        d = 1 / np.log2(np.arange(2, len(top) + 2))
        out.append(top @ d / (ideal @ d) if ideal.sum() > 0 else 1.0)
    return np.array(out)

# output:
# 6000 2000 2000 723412 235259 241521
# queries in both train and test: 0
```
*scikit-learn's load_svmlight_file with query_id=True returns the qid column; group sizes come from counting rows per qid.*

`ndcg10` returns one NDCG@10 per query. Queries with no relevant document (72 of the 2,000 test queries) are scored 1.0; with that convention the function reproduces LightGBM's own validation NDCG@10 (0.5118) exactly. The ranking metrics course covers why such conventions must match before numbers are compared.

Four rankers compete: **BM25 only**, sorting by feature 110 with no learning; **pointwise**, LightGBM regression onto the labels (the pointwise family of lesson 2); **rank_xendcg**, LightGBM's XE_NDCG_MART objective (Sebastian Bruch's listwise cross-entropy loss, which the paper proves is a convex bound on NDCG, in the ListNet style of lesson 2), which LightGBM's docs describe as faster than lambdarank with similar quality; and **lambdarank**, LambdaMART.

```
res = {"BM25 only": ndcg10(yte, Xte[:, 109].toarray().ravel(), qte)}  # feature 110
base = dict(learning_rate=0.1, num_leaves=63, min_data_in_leaf=100,
            feature_fraction=0.8, num_threads=2, verbose=-1, seed=0)
for name, obj in [("pointwise", "regression"), ("rank_xendcg", "rank_xendcg"),
                  ("lambdarank", "lambdarank")]:
    p = dict(base, objective=obj, metric="ndcg", eval_at=[10])
    dtr = lgb.Dataset(Xtr, ytr, group=gtr)
    dva = lgb.Dataset(Xva, yva, group=gva, reference=dtr)
    m = lgb.train(p, dtr, 1000, valid_sets=[dva],
                  callbacks=[lgb.early_stopping(50, verbose=False)])
    res[name] = ndcg10(yte, m.predict(Xte, num_iteration=m.best_iteration), qte)
    print(name, m.best_iteration, round(m.best_score["valid_0"]["ndcg@10"], 4),
          round(res[name].mean(), 4))
print("BM25 only on test:", round(res["BM25 only"].mean(), 4))

# output (name, trees kept, validation NDCG@10, test NDCG@10):
# pointwise 120 0.5075 0.4976
# rank_xendcg 141 0.5074 0.5014
# lambdarank 224 0.5118 0.506
# BM25 only on test: 0.3125
```
*Each model keeps the round with the best validation NDCG@10 and stops after 50 rounds without improvement. The test set is touched once, at the end.*

**Animation: Test NDCG@10 on MSLR-WEB10K Fold1 (2,000 queries)**
1. BM25 alone reaches 0.3125. One strong feature is far from enough on web data.
2. A pointwise tree model over all 136 features jumps to 0.4976. Most of the gain comes from learning over many features, whatever the loss.
3. The ranking objectives add a little more: 0.5014 for rank_xendcg and 0.5060 for lambdarank. Whether that gap is real needs a test, below.

The hyperparameters that matter most, as LightGBM's tuning guide puts them:

- `num_leaves`: the main control on tree complexity. LightGBM grows trees leaf-wise, so they get much deeper than a depth-wise tree with the same leaf count.
- `min_data_in_leaf` (alias `min_child_samples`): very important against overfitting; hundreds or thousands suit a large dataset.
- `learning_rate` with the number of rounds: a smaller rate needs more trees. Let early stopping (`early_stopping_round`) pick the count on validation.
- `feature_fraction`: each tree sees a random share of the features (0.8 above), which speeds training and fights overfitting.
- `lambdarank_truncation_level`: slightly above the k you report, as lesson 7 covered.

**Predict:** We train lambdarank for 400 rounds with no early stopping, once at learning rate 0.05 and once at 0.5, and record validation NDCG@10 after every round. Which reaches the higher peak, and what happens after it?

*Answer:* The slow rate wins. At 0.05 validation NDCG@10 climbs for hundreds of rounds and peaks at 0.5141 at round 345, above the 0.5118 of the 0.1 run. At 0.5 it peaks at 0.4896 after only 27 rounds, then falls steadily to 0.4506 at round 400 as later trees fit noise in the training queries. Large steps overshoot, and nothing stops them without early stopping.

**Animation: Validation NDCG@10 against boosting round (lambdarank, MSLR-WEB10K)**
1. Lines join values measured at rounds 1, 10, 25, 50, 100, 150, 200, 300 and 400. At rate 0.05 the curve is still creeping up past round 300. The dots mark each run's measured peak, which can fall between them.
2. At rate 0.5 the peak comes at round 27, then validation NDCG falls for the remaining 373 rounds: classic overfitting.
3. Early stopping on validation would have kept round 27 of the fast run; a lower rate with more trees still ends higher.

Is lambdarank's lead over rank_xendcg (0.0047 per query on average) real? Compare per query, with the paired tests from the ranking metrics course: a paired t-test, a randomization test that flips the sign of each query's difference at random, a 95 percent confidence interval and an effect size.

```
from scipy import stats
d = res["lambdarank"] - res["rank_xendcg"]          # per-query differences
se = d.std(ddof=1) / np.sqrt(len(d))
tc = stats.t.ppf(0.975, len(d) - 1)
flips = np.random.default_rng(0).choice([-1, 1], size=(20000, len(d)))
p_rand = (np.abs((flips * d).mean(1)) >= abs(d.mean())).mean()
print(f"diff {d.mean():.4f}  95% CI [{d.mean()-tc*se:.4f}, {d.mean()+tc*se:.4f}]")
print(f"paired t p={stats.ttest_rel(res['lambdarank'], res['rank_xendcg']).pvalue:.2g}"
      f"  randomization p={p_rand:.4f}  effect size {d.mean()/d.std(ddof=1):.3f}")
print("better", (d > 0).sum(), "worse", (d < 0).sum(), "tied", (d == 0).sum())

# output:
# diff 0.0047  95% CI [0.0005, 0.0089]
# paired t p=0.03  randomization p=0.0285  effect size 0.049
# better 989 worse 868 tied 143
```
*Run after the training block. 20,000 random sign flips approximate the randomization test.*

The difference is statistically significant (p of about 0.03 both ways) and the interval excludes 0, but the effect size is 0.049: tiny next to the query-to-query spread. lambdarank wins on 989 queries and loses on 868. Two thousand test queries make a small gain detectable; whether it matters is a product question, settled online with interleaving or an A/B test. This is one fold and one seed: a careful comparison repeats over folds or seeds.

**Serving cost.** Scoring one document walks one root-to-leaf path in each tree, whether the model runs in your own service or inside a search engine (Elasticsearch, OpenSearch, Solr and Vespa can all evaluate tree ensembles). The kept model has 224 trees; weighted by training rows, a path takes 5.36 comparisons on average (the deepest leaf is 25 levels down, typical of leaf-wise growth), so about 1,200 comparisons per document. Scoring 1,000 candidates took 8.9 ms on one CPU thread. Cost grows linearly in trees times candidates, which is why the tree ranker rescores only a first stage's shortlist of candidates; computing each candidate's features often costs more than walking the trees.

> **key:** The workflow: query-grouped data and query-level splits; simple baselines first; early stopping on validation NDCG@k; tune leaves, minimum leaf size and learning rate; touch the test set once; compare per query with a paired test; check the per-document scoring cost against the candidate depth.

**Quiz:** A teammate shuffles all rows of a click log and splits them 80/20, so documents of the same query land in both train and test. What happens to the reported test NDCG?
A. It drops, because each test query has fewer documents
B. It is inflated, because the model has seen other documents and labels of every test query, so the score no longer reflects new queries
C. Nothing changes, because NDCG is computed per query anyway
D. Training fails, because LightGBM requires every query to be in one split

*Answer:* B. It is inflated, because the model has seen other documents and labels of every test query, so the score no longer reflects new queries. The test set should stand for queries the ranker has never seen. Row-level splits leak each query's label pattern into training, so the number looks better than what users of new queries will get. LightGBM does not detect this: it only sees group sizes.

**Quiz:** You train 10 configurations and report the one with the best test NDCG@10. What is wrong?
A. Nothing, as long as early stopping was used
B. You should have reported the mean over the 10 configurations
C. NDCG@10 cannot compare different configurations
D. The test set was used for model selection, so the reported number is optimistically biased; select on validation and report test once

*Answer:* D. The test set was used for model selection, so the reported number is optimistically biased; select on validation and report test once. Choosing the maximum of 10 noisy test scores picks luck as well as quality. Selection belongs on the validation fold; the test fold is for one final estimate.

**Quiz:** Your 224-tree model scores 1,000 candidates in 8.9 ms on one thread. Product asks to rerank 3,000 candidates with a 600-tree model. Roughly how long, on the same hardware and tree size?
A. About 72 ms: cost scales with trees times candidates, 3 x 600 / 224, about 8 times as much
B. About 27 ms, three times as long, since tree count does not matter
C. About 24 ms, since only the tree count changes cost
D. About 9 ms, since trees are evaluated in parallel

*Answer:* A. About 72 ms: cost scales with trees times candidates, 3 x 600 / 224, about 8 times as much. Each candidate walks every tree once, so time grows with both: 8.9 ms x 3 x (600 / 224) is about 72 ms on one thread. That is the budget a first stage and candidate depth must respect.

## Sources

- [Burges: From RankNet to LambdaRank to LambdaMART: An Overview (MSR-TR-2010-82)](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=0df9c70875783a73ce1e933079f328e8cf5e9ea2)
- [Burges et al.: Learning to Rank using Gradient Descent (RankNet, ICML 2005)](https://icml.cc/Conferences/2005/proceedings/papers/012_LearningToRank_BurgesEtAl.pdf)
- [Liu: Learning to Rank for Information Retrieval (Foundations and Trends in IR, 2009)](https://dmice.ohsu.edu/bedricks/courses/cs606-ir/papers/liu_2009.pdf)
- [Cao et al.: Learning to Rank: From Pairwise Approach to Listwise Approach (ListNet, ICML 2007)](https://icml.cc/Conferences/2007/proceedings/papers/139.pdf)
- [Joachims, Swaminathan, Schnabel: Unbiased Learning-to-Rank with Biased Feedback (WSDM 2017)](https://arxiv.org/abs/1608.04468)
- [LightGBM parameters (lambdarank, label_gain, lambdarank_truncation_level)](https://lightgbm.readthedocs.io/en/latest/Parameters.html)
- [LightGBM LGBMRanker API](https://lightgbm.readthedocs.io/en/latest/pythonapi/lightgbm.LGBMRanker.html)
- [LightGBM source: rank_objective.hpp](https://github.com/lightgbm-org/LightGBM/blob/main/src/objective/rank_objective.hpp)
- [XGBoost tutorial: Learning to Rank](https://xgboost.readthedocs.io/en/stable/tutorials/learning_to_rank.html)
- [XGBoost parameters: learning to rank](https://xgboost.readthedocs.io/en/stable/parameter.html)
- [Xia et al.: Listwise Approach to Learning to Rank: Theory and Algorithm (ListMLE, ICML 2008)](https://icml.cc/Conferences/2008/papers/167.pdf)
- [Wang et al.: The LambdaLoss Framework for Ranking Metric Optimization (CIKM 2018)](https://research.google/pubs/the-lambdaloss-framework-for-ranking-metric-optimization/)
- [TF-Ranking: ApproxNDCGLoss](https://www.tensorflow.org/ranking/api_docs/python/tfr/keras/losses/ApproxNDCGLoss)
- [Pobrotyn and Białobrzeski: NeuralNDCG: Direct Optimisation of a Ranking Metric via Differentiable Relaxation of Sorting](https://arxiv.org/abs/2102.07831)
- [Qin et al.: Are Neural Rankers still Outperformed by Gradient Boosted Decision Trees? (ICLR 2021)](https://research.google/pubs/are-neural-rankers-still-outperformed-by-gradient-boosted-decision-trees/)
- [allRank: Learning to Rank in PyTorch](https://github.com/allegro/allRank)
- [Hu et al.: Unbiased LambdaMART: An Unbiased Pairwise Learning-to-Rank Algorithm (WWW 2019)](https://arxiv.org/abs/1809.05818)
- [LightGBM Advanced Topics: position bias treatment](https://lightgbm.readthedocs.io/en/latest/Advanced-Topics.html)
- [LightGBM Parameters Tuning](https://lightgbm.readthedocs.io/en/latest/Parameters-Tuning.html)
- [Microsoft Research: MSLR-WEB10K and MSLR-WEB30K datasets](https://www.microsoft.com/en-us/research/project/mslr/)
- [scikit-learn: load_svmlight_file](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_svmlight_file.html)
