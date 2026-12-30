# Recommender systems and cold start

From a sparse rating matrix to production recommenders: item-item CF, matrix factorization, implicit feedback and BPR, two-tower retrieval, ranking and sequence models, cold start, bandits, evaluation and re-ranking.

Search and retrieval · Core · 11 lessons · about 170 minutes · https://devdump.katkode.com/courses/recommender-systems

Why it matters: Recommenders use learned embeddings and are judged with ranking metrics.

Prerequisites: [Embeddings and representation learning: from IDs to vectors](https://devdump.katkode.com/courses/study-embeddings-and-representation-learning.md), [Ranking metrics: precision@k, recall@k, NDCG, MRR](https://devdump.katkode.com/courses/ranking-metrics.md)

## What you will learn

- Compute item-item cosine similarities and a weighted-sum rating prediction by hand
- Explain how SGD and ALS fit matrix factorization, and why ALS suits implicit feedback
- Derive the BPR update and explain how the choice of negatives changes what a model learns
- Explain two-stage retrieval and why sampled and in-batch negatives need the logQ correction
- Explain how rankers learn feature crosses and combine several objectives, and how sequence models use order
- Choose cold-start and exploration strategies (content, projection, LinUCB, Thompson sampling) and evaluate them by replay
- Spot evaluation pitfalls: random splits, sampled metrics, weak baselines and popularity bias
- Re-rank a list for calibration and diversity, and measure coverage, novelty and personalization

## Lesson 1: From a sparse rating matrix to item-to-item recommendations

A recommender answers one question many times a second: of the items this user has not seen, which should we show first? The raw material is a **user-item matrix**: one row per user, one column per item, and a cell filled only where the user interacted. Netflix-style star ratings are *explicit* feedback; clicks, purchases and watch time are *implicit* feedback, which tells you what someone did, not whether they liked it.

The matrix is overwhelmingly empty, because any one user touches a tiny fraction of the catalog. Recommending is filling in the blanks and ranking them.

Two naive answers fail. **Popularity** (show the global top sellers) is a strong baseline but gives every user the same list. **Content filtering** builds a profile from item attributes (genre, author), which needs that metadata and misses tastes it does not describe.

**Collaborative filtering** (CF) uses only behaviour: people who agreed in the past tend to agree again. Koren, Bell and Volinsky note that CF is usually more accurate than content-based methods but suffers from the **cold start problem**: it cannot handle new users and new items. We return to that in lesson 8.

**Animation: A toy rating matrix: 5 users, 5 films, 6 blanks**
1. Ratings from 1 to 5. Grey cells were never rated: 6 of 25 cells are blank. Space1 and Space2 are sci-fi, Heist is a crime film, Rom1 and Rom2 are romances.
2. Look down the columns. Users who rate Space1 high also rate Space2 high, and the two romances move together. That co-movement is the signal CF exploits.
3. The question for this lesson: Eve never rated Space2. What should we predict for that blank cell, using only other people's ratings?

**Item-to-item CF** (Sarwar et al. 2001; Linden, Smith and York at Amazon, 2003) compares *columns*. Linden et al. treat each item as a vector whose dimensions are customers, and compare two items with the cosine of the angle between their vectors. The expensive part, a **similar-items table**, is built offline. Online, the system only looks up neighbours of the few items this user touched, so the cost depends on the user's history, not on the catalog size or number of customers.

$$
\operatorname{sim}(i,j)=\cos(\vec r_i,\vec r_j)=\frac{\vec r_i\cdot\vec r_j}{\lVert\vec r_i\rVert\,\lVert\vec r_j\rVert}
$$
*Item-item cosine: the dot product of the two item columns divided by the product of their lengths, so only their direction counts, not their size. Here a blank counts as 0, as in Linden et al.'s customer vectors.*

**Animation: Item-item similarity: plain cosine vs adjusted cosine**
1. Plain cosine on the columns of the rating matrix. Space1 and Space2 score 0.75, Rom1 and Rom2 score 0.95: the genres show up as blocks.
2. But every pair is positive, even Space1 and Rom1 at 0.28. Ratings are all positive numbers, so even opposite tastes share direction.
3. Adjusted cosine (Sarwar et al.) first subtracts each user's mean rating and uses only users who rated both items. Now Space1 and Rom1 score -0.97: opposite tastes.

To predict, Sarwar et al. take the user's ratings on the *k* items most similar to the target and form a similarity-weighted average:

$$
\hat r_{u,i}=\frac{\sum_{j\in N_k(i;u)} s_{i,j}\, r_{u,j}}{\sum_{j\in N_k(i;u)} |s_{i,j}|}
$$
*N_k(i;u): the k items most similar to i among those u has rated.*

**Predict:** Eve rated Space1 = 5, Heist = 4 and Rom1 = 1. With plain cosine, Space2's similarities to those are 0.75, 0.45 and 0.19. Using the k = 2 most similar items, what do we predict for Eve on Space2?

*Answer:* The two neighbours are Space1 and Heist: $(0.75 \times 5 + 0.45 \times 4) / (0.75 + 0.45) \approx 4.63$ (unrounded similarities). Eve likes sci-fi and crime, so a high score is sensible. Rom1 was dropped because it is the least similar of the rated items.

Sarwar et al. tested these choices on **MovieLens**, a public set of 1 to 5 star movie ratings collected by the MovieLens website of the GroupLens research group at the University of Minnesota. Besides plain and adjusted cosine they tried **Pearson correlation**, which subtracts each *item's* mean rating (over the users who rated both items) before taking the cosine. Adjusted cosine, as we saw, subtracts each *user's* mean instead, which cancels out harsh and generous raters.

> **warn:** Treating a blank as a rating of 0 is a modelling choice, not a fact. It makes plain cosine reward items that are merely *rated by the same people*, whatever the ratings. In Sarwar et al.'s MovieLens experiments, adjusted cosine gave lower error (mean absolute error, the average size of the gap between predicted and true rating) than plain cosine or Pearson correlation.

> **key:** Item-to-item CF scales because the heavy work (the similar-items table) is offline, and the online step only touches the handful of items in one user's history.

**Quiz:** Amazon's item-to-item design is described as fast even for huge catalogs. What makes the online request cheap?
A. Its cost depends on how many items this user has bought or rated, because neighbours are looked up in a precomputed table
B. It compares the user with every other customer, but uses cosine, which is cheap
C. It clusters customers into segments and only scores the user's segment
D. It recomputes item similarities for each request using only popular items

*Answer:* A. Its cost depends on how many items this user has bought or rated, because neighbours are looked up in a precomputed table. Linden et al. build the similar-items table offline (worst case O(N^2 M) for N catalog items and M customers, closer to O(NM) in practice). The online step aggregates neighbours of the user's own items, so it scales independently of catalog size and customer count.

**Quiz:** With plain cosine and blanks as 0, Space1 and Rom1 come out at +0.28 although fans of one rate the other 1 star. Why?
A. Cosine is undefined for rating data, so the value is noise
B. All ratings are positive, so any two items rated by the same users share direction; adjusted cosine removes each user's mean first
C. The users who rated both items gave them identical ratings
D. Rom1 has more ratings than Space1, which inflates the cosine

*Answer:* B. All ratings are positive, so any two items rated by the same users share direction; adjusted cosine removes each user's mean first. With non-negative entries the cosine can never be negative. Subtracting each user's average rating (adjusted cosine) turns 'rated 1 by a sci-fi fan' into a negative number, and the similarity becomes -0.97.

## Lesson 2: Matrix factorization: learning user and item vectors

Neighbourhood methods compare raw rows or columns. **Latent factor models** (latent means hidden: nobody labels the factors, training discovers them) instead learn a short vector for every user and every item, so that their dot product predicts the rating. In Koren, Bell and Volinsky's words, both are mapped to a joint latent factor space of dimension *f*. For films the factors may line up with things like comedy vs drama, or be uninterpretable.

Recall from the embeddings course that an embedding is a trainable lookup table. Here there are two tables: users P (one row $p_u$ per user) and items Q (one row $q_i$ per item). Stacking every prediction gives the full matrix $PQ^{\top}$.

$$
\hat r_{ui}=q_i^{\top}p_u,\qquad \min_{P,Q}\sum_{(u,i)\in\kappa}\big(r_{ui}-q_i^{\top}p_u\big)^2+\lambda\big(\lVert q_i\rVert^2+\lVert p_u\rVert^2\big)
$$
*Koren et al., equations 1 and 2. Predict with the dot product of q_i and p_u. Train by minimizing the squared error over known ratings only (the set kappa), plus lambda times the vectors' squared lengths, which penalizes large vectors to avoid overfitting.*

Only observed cells enter the loss. Earlier systems filled the blanks first (imputation), which Koren et al. note is expensive and can distort the data. Two algorithms minimize this loss.

Gradient descent lowers a loss by moving every parameter a small step against its gradient, the direction in which the loss rises fastest; the step size is the **learning rate**. *Stochastic* means each step uses the gradient of a single example instead of the sum over all of them, so steps are cheap and frequent.

**Stochastic gradient descent** (popularized by Simon Funk) loops over known ratings, computes the error $e_{ui}=r_{ui}-q_i^{\top}p_u$, and nudges just those two vectors:

$$
q_i\leftarrow q_i+\gamma\,(e_{ui}\,p_u-\lambda q_i),\qquad p_u\leftarrow p_u+\gamma\,(e_{ui}\,q_i-\lambda p_u)
$$
*The SGD update: each vector steps by learning rate gamma along the error times the other vector, minus a lambda shrink (the negative gradient of one rating's loss, factor 2 folded into gamma). Toy: f = 2, gamma = 0.05, lambda = 0.1, start at 1 plus Gaussian noise (standard deviation 0.3, seed 0).*

**Animation: One SGD step on Ana's rating of Space1**
1. Take the training pair (Ana, Space1, 5). Before training, the vectors are close to [1, 1].
2. The model predicts 1.816, so the error is 3.184: far too low.
3. The item vector moves toward the user vector, scaled by the error. The old copy is kept so both updates use the same starting point.
4. The user vector moves toward the item vector. The new prediction is 2.428: one step closed part of the gap, and only these two vectors changed.

To watch training we track **RMSE** (root mean squared error): square each gap between prediction and known rating, average over the 19 known ratings, and take the square root, so the result is in stars. One **epoch** is one full pass of updates over all 19 ratings.

**Animation: Predicted ratings P Q transpose as SGD runs (19 known ratings)**
1. Epoch 0: every prediction is between 0.8 and 3.2 because the vectors start near [1, 1]. Training RMSE 2.15.
2. Epoch 1 (19 updates): everything drifts up toward the average rating. RMSE 1.83.
3. Epoch 5: still mostly a global offset; the model has not split users by taste yet. RMSE 1.63.
4. Epoch 20: users start to differ (Ben's Space2 is 4.7, Dee's 1.5), but the split is still messy: romance fan Dee gets 4.6 for Space1. RMSE 1.31.
5. Epoch 50: the two taste groups are clear. RMSE 0.39.
6. Epoch 100: RMSE 0.35. The boxed cells were never rated; these are the recommendations. Eve on Space2 gets 5.0, close to item-item's 4.63.

Read the learned item vectors: Space1 = [0.23, 2.26], Rom1 = [2.08, 0.02]. One coordinate became a romance axis and the other a sci-fi and action axis, although nobody told the model about genres. That is what collaborative filtering learns from behaviour alone.

**Alternating least squares** (ALS) uses a different observation. The loss is not convex (bowl-shaped, so that any local minimum is the global one) in P and Q together, because each prediction multiplies two unknowns. But if Q is fixed, the prediction is linear in $p_u$ and each user's loss is an ordinary **ridge regression**: least squares plus a lambda penalty on the squared length of the vector. Let $Q_u$ hold the rows of Q for the items u rated and $r_u$ those ratings. That loss is the squared length of the error vector $r_u-Q_up_u$ plus lambda times the squared length of $p_u$. Its gradient with respect to $p_u$ is minus 2 $Q_u^{\top}$ times the error, plus 2 lambda $p_u$. Setting it to zero says that the matrix $Q_u^{\top}Q_u+\lambda I$ times $p_u$ equals $Q_u^{\top}r_u$ (I is the identity matrix, so $\lambda I$ adds lambda to the diagonal): a small f by f linear system with a closed-form solution. ALS alternates: solve all users, then all items. Each step cannot increase the loss, because it finds the exact minimum over the vectors it updates while the others stay fixed.

$$
p_u=\big(Q_u^{\top}Q_u+\lambda I\big)^{-1}Q_u^{\top}r_u
$$
*The item step is the same with roles swapped. This solve penalizes each vector once; eq. 2's per-rating penalty would use n_u lambda I, where n_u is the number of items u rated.*

**Animation: Training RMSE: SGD epochs vs ALS sweeps (same start)**
1. SGD needs many passes over the 19 ratings on this toy; it lingers near the global offset for about 20 epochs before the factors split.
2. ALS solves each vector exactly given the others: RMSE 0.70 after one sweep, 0.33 after ten. Each sweep costs more than one SGD epoch (small matrix solves), so this is not a wall-clock comparison.

Koren et al. call SGD generally easier and faster, and name two cases where ALS wins: when you can **parallelize** (every $p_u$ is solved independently of the other users) and when the data is **implicit**, where the training set is dense and looping over every cell is impractical. That second case is the next lesson.

**Biases.** Much of a rating is not interaction at all: some users rate harshly and some films are better. Koren et al. add a global mean and per-user and per-item offsets, $\hat r_{ui}=\mu+b_i+b_u+q_i^{\top}p_u$. Their example: mean 3.7, Titanic rated 0.5 above average, Joe 0.3 below other users, so the baseline estimate is 3.9 before any factors.

> **warn:** Look at Dee on Space1 at epoch 100: -0.2, below the 1 to 5 scale. A bare dot product is unconstrained and our tiny model has no bias terms, so extrapolated cells can land off the scale. Production systems add biases and clip predictions; for ranking only the order matters.

**Quiz:** After one SGD update on the training pair (Ana, Space1), which parameters changed?
A. All user vectors, because the loss sums over everyone
B. Only Q[Space1]
C. Only P[Ana] and Q[Space1]
D. Every item vector Ana has rated

*Answer:* C. Only P[Ana] and Q[Space1]. The squared error for one rating depends only on p_u and q_i (plus their regularizers), so the stochastic gradient is zero for every other parameter. That is why SGD steps are cheap.

**Quiz:** You have billions of implicit events (every user-item pair counts) and a cluster of machines. Which optimizer do Koren et al. suggest, and why?
A. SGD, because it is always faster than ALS
B. Neither; matrix factorization cannot use implicit data
C. SGD with a larger learning rate, to make up for the dense data
D. ALS, because each user (and each item) vector is an independent least-squares solve that parallelizes, and it avoids looping over every cell of a dense matrix

*Answer:* D. ALS, because each user (and each item) vector is an independent least-squares solve that parallelizes, and it avoids looping over every cell of a dense matrix. Both reasons are stated in the paper: ALS parallelizes naturally, and for implicit data the training set is not sparse, so per-cell SGD loops are impractical. Hu et al. show how ALS stays linear in the number of non-zeros.

## Lesson 3: Implicit feedback: preference, confidence and weighted ALS

Most real signals are implicit: watches, clicks, purchases. Hu, Koren and Volinsky (ICDM 2008, the IEEE International Conference on Data Mining) list what makes them different. There is no negative feedback: a show you never watched may be one you dislike, or one you never heard of. The data is noisy: you may watch because the channel stayed on. And the numbers measure **confidence**, not preference: a show watched every week tells you more than one watched once.

Their model splits each observation $r_{ui}$ (for example minutes or times watched) into two parts:

- a binary **preference** $p_{ui}=1$ if $r_{ui}>0$, else 0;
- a **confidence** $c_{ui}=1+\alpha r_{ui}$, so unwatched cells still count, but only weakly.

In their TV experiments, $\alpha=40$ worked well. They also describe a log scaling $c_{ui}=1+\alpha\log(1+r_{ui}/\epsilon)$ for heavy-tailed counts, where $\epsilon$ is a scaling constant: counts far above $\epsilon$ raise the confidence only logarithmically, so one marathon viewer cannot dominate.

$$
\min_{X,Y}\sum_{u,i} c_{ui}\big(p_{ui}-x_u^{\top}y_i\big)^2+\lambda\Big(\sum_u\lVert x_u\rVert^2+\sum_i\lVert y_i\rVert^2\Big)
$$
*Minimize, over ALL user-item pairs (not just observed ones), confidence c_ui times the squared gap between preference p_ui and the prediction x_u transpose y_i, plus the lambda penalty. The user and item vectors are now x_u and y_i, Hu et al.'s names, since p now means preference.*

**Animation: From watch counts to preference and confidence (alpha = 40)**
1. Raw implicit data: how many times each user watched each title. Zeros are not dislikes; they are unknowns.
2. Preference p: 1 wherever the count is positive. A single accidental watch (Ana on Rom2) looks exactly like eight deliberate ones (Ana on Space1).
3. Confidence c = 1 + 40 r. Ana-Space1 now weighs 321 and Ana-Rom2 weighs 41, and every unwatched cell keeps weight 1: a weak vote for 'probably not'.

Because every cell is in the loss, there are m x n terms (users times items) and SGD over cells is out. Hu et al. use ALS. With Y fixed, each user's vector has a closed form, and a simple identity removes the dense part of the cost:

$$
x_u=\big(Y^{\top}C^uY+\lambda I\big)^{-1}Y^{\top}C^u p(u),\qquad Y^{\top}C^uY=Y^{\top}Y+Y^{\top}(C^u-I)Y
$$
*The ridge solve of lesson 2 with each item's error weighted by its confidence: user u's matrix C is diagonal with the c_ui, and p(u) is u's 0 or 1 preference per item. Y transpose C Y splits into Y transpose Y, shared by all users, plus a part with C minus I, non-zero only on u's n_u items.*

So one user costs $O(f^2 n_u+f^3)$: each touched item adds one f by f outer product to the correction ($f^2$ work), and solving the f by f system costs $f^3$. A full sweep costs $O(f^2N+f^3m)$, where N is the number of non-zero observations: linear in the input, even though the loss covers every cell. Hu et al. report typical f between 20 and 200 and about 10 sweeps. Google's recommendation course teaches a closely related method under the name **WALS** (weighted alternating least squares).

**Predict:** New user Fay watched Space1 10 times and each romance once (probably autoplay). Keep the item vectors from lesson 2 fixed and solve for Fay's vector. With alpha = 0 (every cell weight 1), which title gets Fay's LOWEST score?

*Answer:* Space1, the film watched ten times, at 0.26. With equal weights, two romance watches outvote one sci-fi watch, so the solve lands on a romance-leaning vector [0.42, 0.07]. Confidence weighting fixes this, as the next figure shows.

**Animation: Fay's scores x_u transpose y_i for each title, as alpha grows**
1. alpha = 0: preference only. Rom1 and Rom2 score 0.88 and 0.85, Space1 only 0.26. The model has read Fay as a romance fan.
2. alpha = 1: Space1's confidence is 11 vs 2 for each romance. Space1 rises to 0.86 and the unwatched Space2 tops the list at 1.06.
3. alpha = 40 (Hu et al.'s value): Space1 = 1.00, close to its target of 1, and Space2 is recommended first at 1.22. Note the scores are preferences, not star ratings.

> **warn:** Do not drop the zeros. Training only on observed implicit events (all with p = 1) lets the model predict 1 everywhere and still reach zero loss. The low-confidence zeros are what make the scores discriminative.

> **key:** Implicit feedback = preference (did it happen) x confidence (how sure we are). The confidence weights decide which events the factors must explain.

**Quiz:** In Hu et al.'s model, what does a cell with r_ui = 0 contribute to the loss?
A. Nothing: unobserved cells are skipped, as in explicit matrix factorization
B. A strong push toward a negative rating of -1
C. A term with target p = 0 and minimum confidence c = 1, a weak signal that u probably does not prefer i
D. A term whose weight is set by the item's popularity

*Answer:* C. A term with target p = 0 and minimum confidence c = 1, a weak signal that u probably does not prefer i. With c = 1 + alpha r, a zero count gives c = 1: the cell is in the loss with target 0 but much less weight than observed events, reflecting that a missing event has many possible causes.

**Quiz:** Why does the identity Y transpose C Y = Y transpose Y + Y transpose (C - I) Y, with C user u's diagonal confidence matrix, matter?
A. It makes the loss convex in X and Y jointly
B. It lets each user update cost depend on that user's n_u touched items instead of all n items, so a sweep is linear in the number of non-zeros
C. It removes the need for regularization
D. It turns ALS into SGD

*Answer:* B. It lets each user update cost depend on that user's n_u touched items instead of all n items, so a sweep is linear in the number of non-zeros. Y transpose Y is shared and precomputed once per sweep. The user-specific correction only involves rows with c_ui different from 1, which are the items the user touched.

## Lesson 4: Ranking from implicit feedback: BPR and negative sampling

Ana watched Space1 eight times and never opened Heist. Hu et al.'s weighted ALS (lesson 3) turns that into two regression targets: predict 1 for Space1 with confidence 321, and 0 for Heist with confidence 1. But the product only needs the *order*: Space1 above Heist on Ana's screen.

Rendle, Freudenthaler, Gantner and Schmidt-Thieme (UAI 2009, the Conference on Uncertainty in Artificial Intelligence) proposed **Bayesian Personalized Ranking** (BPR), which trains on that order directly. It is the most common pairwise loss for implicit data, and it leads straight to the sampled negatives that two-tower retrieval (next lesson) depends on.

BPR's training data are **triples** $(u,i,j)$: user u interacted with item i and not with item j. The assumption is only that u prefers i over j. Pairs of two watched items, or of two unwatched ones, carry no information and are skipped.

Any model that gives a score $\hat x_{ui}$ will do. With matrix factorization, $\hat x_{ui}=w_u^{\top}h_i$ (user vector $w_u$, item vector $h_i$), and the model scores a triple by the difference $\hat x_{uij}=\hat x_{ui}-\hat x_{uj}$. Training maximizes the log probability that every triple is ordered correctly, where that probability is the **sigmoid** $\sigma(x)=1/(1+e^{-x})$ of the difference, plus a Gaussian prior on the parameters, which becomes the usual lambda penalty.

$$
\text{BPR-Opt}=\sum_{(u,i,j)\in D_S}\ln\sigma(\hat x_{ui}-\hat x_{uj})\;-\;\lambda_\Theta\lVert\Theta\rVert^2
$$
*Rendle et al.'s criterion. D_S holds every (user, observed item, unobserved item) triple; Theta is all model parameters. Maximize it: push each observed item's score above each unobserved one, and keep vectors small.*

Derive the update. The derivative of $\ln\sigma(x)$ is $1-\sigma(x)=\sigma(-x)$, so each triple scales its gradient by $g=\sigma(-\hat x_{uij})$: close to 1 when the pair is ordered wrongly, close to 0 when it is already right. The score difference $w_u^{\top}(h_i-h_j)$ has gradient $h_i-h_j$ with respect to $w_u$, $w_u$ with respect to $h_i$, and $-w_u$ with respect to $h_j$. One step of gradient *ascent* with learning rate $\alpha$ moves three vectors:

$$
w_u \mathrel{+}= \alpha\big(g\,(h_i-h_j)-\lambda w_u\big),\quad h_i \mathrel{+}= \alpha\big(g\,w_u-\lambda h_i\big),\quad h_j \mathrel{+}= \alpha\big(-g\,w_u-\lambda h_j\big)
$$
*g = sigma(-x_uij), the weight of this triple. The item Ana watched moves toward Ana's vector, the unwatched one moves away, and Ana's vector turns toward the difference of the two.*

**Animation: One BPR step on the triple (Ana, Space1, Heist)**
1. Draw a triple: Ana watched Space1, never Heist. Hand-picked start vectors, learning rate a = 0.5, lam = 0.01.
2. Space1 scores 0.13 and Heist 0.21, so the difference is -0.08: the pair is ordered the wrong way round.
3. The weight g = sigma(0.08) = 0.520. A wrongly ordered pair gets a weight above 0.5; a pair already far apart in the right order would get almost 0.
4. Ana's vector turns toward Space1 minus Heist. The old copy is kept so all three updates use the same starting point.
5. Space1 moves toward Ana and Heist moves away. The difference is now +0.073 and the loss fell from 0.734 to 0.657. Only these three vectors changed.

**Why sample triples.** D_S has on the order of $|S|\,|I|$ triples (observed events times catalog size), so full gradient steps are too slow. Rendle et al. also note that full passes are dominated by popular positives, and that looping user by user makes many consecutive updates on the same (u, i) pair, which converges poorly. Their **LearnBPR** instead draws triples uniformly at random *with replacement* (bootstrap sampling): pick an observed (u, i), then an unobserved j. Training can stop at any step, and often a fraction of a full cycle is enough; on their Rossmann shop data it converged much faster than user-wise SGD.

**The link to AUC.** The **AUC** (area under the ROC curve) of one user's ranking is the fraction of (observed i, unobserved j) pairs ordered correctly: the average of a step function that is 1 when $\hat x_{uij}>0$. BPR-Opt is the same sum with the step replaced by the smooth $\ln\sigma$, so it is a differentiable stand-in for AUC. Learning to rank uses the same pairwise idea, for example in RankNet.

Rendle et al. compared models that share exactly the same matrix factorization but differ in the loss. On Rossmann (10,000 users, 4000 items, 426,612 purchases) and an implicit version of Netflix, BPR-MF beat WR-MF, their name for Hu et al.'s weighted least squares, on AUC.

To check this ourselves we need more than 5 users. A synthetic set (seed 0): 300 users, 50 items in 5 genres of 10, Zipf-like popularity inside each genre, and each user watching 4 to 12 items mostly from 1 or 2 favourite genres. One watched item per user is held out for testing. We train popularity, WALS (f = 8, alpha = 10, 15 sweeps) and BPR-MF (f = 8, 200,000 sampled triples, about 95 per training event), and score each user's held-out item against all items they had not watched.

```
import numpy as np

def bpr_mf(P, f=8, steps=200_000, lr=0.05, lam=0.01, neg="uniform", seed=0):
    """LearnBPR: bootstrap-sampled triples, SGD ascent on ln sigma(x_uij)."""
    rng = np.random.default_rng(seed)
    U, I = P.shape
    W = rng.normal(0, 0.1, (U, f))           # user vectors w_u
    H = rng.normal(0, 0.1, (I, f))           # item vectors h_i
    us, its = np.nonzero(P)                  # observed (u, i) pairs
    pop = P.sum(0) / P.sum()
    for _ in range(steps):
        k = rng.integers(len(us)); u, i = us[k], its[k]
        while True:                          # an unobserved j for this user
            j = rng.integers(I) if neg == "uniform" else rng.choice(I, p=pop)
            if P[u, j] == 0:
                break
        w = W[u].copy()
        g = 1 / (1 + np.exp(w @ (H[i] - H[j])))   # sigma(-x_uij)
        W[u] += lr * (g * (H[i] - H[j]) - lam * w)
        H[i] += lr * (g * w - lam * H[i])
        H[j] += lr * (-g * w - lam * H[j])
    return W @ H.T                           # scores x_ui for every pair

# On the synthetic set (held-out item vs all unwatched items):
# BPR-MF uniform neg     AUC 0.804  recall@10 0.717

```
*The core of the BPR-MF run (numpy). P is the 0 or 1 training matrix; with neg="pop", negatives are drawn in proportion to popularity instead of uniformly.*

**Animation: Held-out item on the synthetic set: pointwise WALS vs pairwise BPR**
1. AUC: the chance a user's held-out item outranks a random unwatched one. Popularity 0.74, WALS 0.79, BPR with uniform negatives 0.80. Same model class, different loss.
2. Recall@10 (held-out item in the top 10): popularity 0.57, WALS 0.70, BPR 0.72. On two other data seeds AUC kept this order, but recall@10 was closer: WALS tied BPR on one. Simplified: WALS was lightly tuned.

**Predict:** Hidasi et al. (GRU4Rec, lesson 7) argue that negatives should be drawn in proportion to popularity, because a user who skipped a popular item probably knew it. What happens to recall@10 on our set if BPR does that?

*Answer:* It drops from 0.72 to 0.52, below plain popularity (0.57), and AUC falls from 0.80 to 0.69 (on two other data seeds it landed near popularity). Popular items now appear far more often as j, so the model learns to push them *down*, while held-out items in this data are popularity-skewed. The negative distribution decides what the model learns: uniform negatives teach "watched beats a random item", popularity negatives teach "watched beats what was probably seen". Two-tower training meets this effect in lesson 5, where in-batch negatives are popularity-sampled and the logQ correction undoes it.

**Choosing negatives.** Uniform negatives get easy quickly: once j is a random item the model already scores far below i, $g=\sigma(-\hat x_{uij})$ is near 0 and the step does almost nothing. That is the motivation for **hard negatives**, unobserved items the model currently scores high, which give larger gradients. The risk is the flip side: a high-scoring unwatched item is the most likely to be one the user would like, the near-duplicate negative problem lesson 5 shows for in-batch training.

In practice you rarely write the loop: [implicit](https://github.com/benfred/implicit) implements ALS, BPR, logistic MF and item-item neighbours, and [LightFM](https://github.com/lyst/lightfm) implements BPR and WARP ranking losses.

> **warn:** BPR's assumption is a training device, not a fact: it says every unobserved item ranks below every observed one for that user, including items the user would love but has not found. It also ignores how *strongly* an item was consumed (eight watches count like one), which is exactly what Hu et al.'s confidence weights encode.

> **key:** BPR optimizes order, not values: maximize ln sigma(x_ui - x_uj) over sampled (user, watched, unwatched) triples. Each triple's weight sigma(-x_uij) fades once the pair is ordered, and the negative sampler decides what "better than" means.

**Quiz:** Why does BPR need no confidence weights on the zeros, while Hu et al.'s weighted ALS must give every unobserved cell weight 1?
A. Because BPR only uses explicit ratings, where zeros never appear
B. Because zeros are deleted from the data before BPR trains
C. Because BPR fixes every score at 0 or 1, so there is nothing to weight
D. Because unobserved items enter only as the lower side of sampled pairs: the loss asks for an order, not a value for each zero, so there is no all-zeros solution to prevent

*Answer:* D. Because unobserved items enter only as the lower side of sampled pairs: the loss asks for an order, not a value for each zero, so there is no all-zeros solution to prevent. Pointwise training on only the 1s collapses to predicting 1 everywhere, so WALS needs the weak 0 targets. BPR's loss depends on differences x_ui - x_uj, so sampled unobserved items already supply the contrast.

**Quiz:** A triple already has x_uij = 5 (watched item far above the unwatched one). How much does one BPR step on it change the vectors?
A. Almost nothing: the gradient is scaled by sigma(-5), about 0.007
B. A full step, because every sampled triple gets the same weight
C. It reverses the order, because large differences are penalized
D. Only the regularization part is skipped

*Answer:* A. Almost nothing: the gradient is scaled by sigma(-5), about 0.007. The weight g = sigma(-x_uij) is near 0 for pairs that are already well ordered, so they stop contributing. That is why easy uniform negatives slow learning late in training and why people try harder negatives.

## Lesson 5: Two-stage systems: candidate generation, two towers, ranking

Scoring every item for every request does not scale to millions of items. Covington, Adams and Sargin's YouTube paper (RecSys 2016, the ACM Conference on Recommender Systems) describes the standard split: **candidate generation** narrows millions of videos to hundreds using broad collaborative signals, then **ranking** scores those hundreds with a richer model and many more features, and a few dozen are shown. Other candidate sources can be blended in before ranking. Candidate generation stays cheap by scoring with a dot product between precomputed vectors, served from an **approximate nearest neighbour** (ANN) index: a data structure, such as an HNSW (hierarchical navigable small world) graph, which searches by greedily walking a layered graph of neighbouring vectors, that returns nearly the closest vectors without comparing against every item.

**Animation: The two-stage recommender (after Covington et al., Figure 2)**
1. A request arrives with the user's history and context. The corpus is too large to score with an expensive model.
2. Candidate generation embeds the user and finds the nearest item vectors by dot product (approximate nearest neighbour). Cheap per item, so it can cover millions.
3. A few hundred candidates, plus some from other sources, go to the ranker, which can afford hundreds of features per item.
4. The ranker orders them and a few dozen are shown. Simplified: production stacks add filtering, business rules and diversity steps.

YouTube's candidate generator treats recommendation as **extreme multiclass classification**: predict which of millions of videos the user watches next, with a softmax over item embeddings $v_j$ given a user embedding $u$ built by a deep network from averaged watch and search embeddings plus features. Training uses **sampled softmax**: several thousand negatives per example, drawn from a background distribution Q that is not uniform, then corrected by **importance weighting**. The formula below makes that correction concrete: each sampled item's logit is lowered by $\log Q(j)$ ([Jean et al. 2015](https://arxiv.org/abs/1412.2007)), so items the sampler draws often do not dominate the denominator. The paper says sampled softmax is more than 100 times faster than a full softmax. At serving time the softmax is dropped and candidates come from nearest neighbour search in the dot-product space.

$$
P(y\mid x)\approx\frac{e^{\,s(x,y)-\log Q(y)}}{\sum_{j\in V'} e^{\,s(x,j)-\log Q(j)}}=\frac{e^{s(x,y)}/Q(y)}{\sum_{j\in V'} e^{s(x,j)}/Q(j)}
$$
*Importance-sampled softmax over a sample V' drawn from Q (Jean et al. 2015 write the weight as exp of the score minus log Q). Subtracting log Q is dividing by Q: an item sampled twice as often counts half as much each time. The in-batch correction below is this formula with Q(j) = p_j.*

**Two-tower models** (Yi et al., RecSys 2019, also YouTube) put features on both sides: a query tower maps user and context features to $u(x)$, an item tower maps item features (ID, content) to $v(y)$. Both outputs are L2-normalized (divided by their length, so the dot product is a cosine) and scored as $s(x,y)=\langle u,v\rangle/\tau$, with temperature $\tau$ tuned: dividing by a small $\tau$ sharpens the softmax, as in the contrastive loss of the embeddings course. Item embeddings are precomputed and indexed, so serving is still one nearest neighbour lookup.

Training with **in-batch negatives** is cheap: in a batch of B (user, item) pairs, each user's positive is scored against the other B - 1 items in the batch.

$$
P_B(y_i\mid x_i)=\frac{e^{s^c(x_i,y_i)}}{\sum_{j\in B} e^{s^c(x_i,y_j)}},\qquad s^c(x_i,y_j)=s(x_i,y_j)-\log p_j
$$
*Yi et al.'s batch softmax with the logQ correction: the true item's probability is e to its corrected score over the sum of e to the corrected scores of all B items in the batch. Each correction subtracts log p_j, the log probability that item j appears in a random batch.*

Why correct? Batches are drawn from real traffic, so popular items appear as *negatives* far more often than a uniform sample would put them there. Yi et al.: popular items are overly penalized as negatives. Subtracting $\log p_j$ (a larger boost for rare items) undoes that sampling bias. Why the log: in expectation, item j lands in the denominator in proportion to $p_j$. Dividing $e^{s}$ by $p_j$, which is the same as subtracting $\log p_j$ from the **logit** (the score fed to the softmax), cancels that factor. The name logQ comes from the sampled softmax above, where Q is the sampling distribution; BPR with popularity negatives (lesson 4) shows the same push-down effect without a correction.

Our toy: 3 genre features (sci-fi, romance, crime) per item; each user's input is their mean-centred ratings times genres; each tower is a fixed 3x3 matrix chosen by hand to stand in for a trained network; $\tau = 0.2$.

**Animation: In-batch logits s = <u, v> / 0.2 for a batch of 4 pairs**
1. Rows are users, columns are the batch's positive items: Ana watched Space2, Ben Space1, Cal Rom1, Eve Heist. The diagonal holds the positives; every off-diagonal cell is used as a negative.
2. Ana and Ben are both sci-fi fans, so Ben's positive Space1 is a near-duplicate negative for Ana (logit 3.05 vs the positive 2.90). In-batch negatives can be items the user would like.
3. Assume streaming estimates p = 0.05, 0.30, 0.10, 0.02 for Space2, Space1, Rom1, Heist (Space1 is the hit). Subtract log p from each column: rare Heist gains 3.91, popular Space1 only 1.20.

**Animation: Ana's in-batch softmax: plain vs logQ-corrected**
1. Plain batch softmax: the popular Space1 takes 0.484 of the mass, more than Ana's positive (0.419). The gradient pushes Space1 down for Ana, and a hit lands in far more batches, so it is pushed down far more often than a rare item.
2. Corrected: Space1 falls to 0.109 and the positive rises to 0.565. Loss on Ana's row drops from 0.87 to 0.57; Ben's row (whose positive is Space1) rises from 0.77 to 2.26.

Yi et al. estimate $p_j$ on a stream without a fixed vocabulary. Two arrays indexed by a hash h(y) of the item ID: A[h(y)] holds the last step at which y was seen, B[h(y)] a running estimate of the gap between sightings (this B is an array, not the batch size). When y appears at step t, $B\leftarrow(1-\alpha)B+\alpha(t-A)$, an **exponential moving average**: each new gap gets weight $\alpha$ and the old estimate keeps $1-\alpha$, so older gaps fade geometrically. Its rate $\alpha$ is unrelated to the confidence $\alpha$ of lesson 3. Then $A\leftarrow t$, and $\hat p=1/B$: an item seen every B steps on average appears in a given step with probability about 1/B. Their example: an item sampled every 50 steps has p = 0.02.

**Animation: Streaming frequency estimate for one item (alpha = 0.5)**
1. Before the item appears, both slots hold 0. In real use alpha is small; 0.5 here so the estimate settles in a few steps.
2. Seen at step 48. The gap sample is 48 - 0, so B = 0.5 x 0 + 0.5 x 48 = 24: an overestimate of frequency (1/24) because B started at 0.
3. Seen at step 103: gap 55, B = 0.5 x 24 + 0.5 x 55 = 39.5.
4. Seen at step 149: gap 46, B = 42.75.
5. Seen at step 201: gap 52, B = 47.38.
6. Seen at step 252: gap 51, B = 49.19, so p is about 0.0203: close to the true rate of one sighting per 50 steps (0.02).

**Ranking** sees only hundreds of candidates, so it can afford hundreds of features per item (listed after the watch-time derivation below). Covington et al. rank by predicted **expected watch time**, not click probability, which would favour clickbait. They train a weighted logistic regression: clicked impressions are weighted by watch time, unclicked ones by 1. Logistic regression models the log of the **odds** $P/(1-P)$ as $Wx+b$.

What does the ranker know that retrieval does not? Covington et al. use hundreds of features, roughly half categorical and half continuous. The most important describe the user's past interaction with the item itself and with similar items: how many videos from this channel has the user watched, and when did they last watch this topic? Candidate generation passes its own signals along (which sources nominated the video, and with what scores). Counts of past impressions add **churn**: a video shown recently but not watched is demoted on the next page load. Such features are computed per (user, item) pair, which is why only the short candidate list can afford them. Lesson 6 shows how modern rankers combine them, with feature crosses and several objectives at once.

Back to Covington et al.'s weighted logistic regression: with these weights, the learned odds become total positive weight over total negative weight: $\sum T_i/(N-k)$ for N impressions of which k were clicked, with $T_i$ the watch time. Write $\sum T_i=N\,E[T]$, where $E[T]$ is the expected watch time per impression, and $N-k$ as N times $1-P$, because a fraction P (the click probability) of impressions were clicked. The N cancels, leaving $E[T]/(1-P)$. For small P, $1/(1-P)$ expands as the geometric series $1+P+P^2$ and so on; dropping $P^2$ and the smaller terms leaves about $1+P$, so the odds are approximately $E[T]$ times $1+P$, close to $E[T]$. So serving uses $e^{Wx+b}$, the odds, as the score.

> **key:** Retrieval must be cheap per item (dot products over precomputed vectors); ranking can be expensive per item. In-batch negatives are sampled by popularity, so correct each logit by log p_j.

**Quiz:** A two-tower model trained with plain in-batch softmax rarely retrieves the top-100 hit items, even for users who like them. What is the most likely cause?
A. Hit items appear in many batches, so they are used as negatives far more often and get pushed down; apply the logQ correction
B. The temperature is too high, so all scores are equal
C. Hit items have too few training examples
D. Normalizing embeddings removes popularity information

*Answer:* A. Hit items appear in many batches, so they are used as negatives far more often and get pushed down; apply the logQ correction. In-batch negatives follow the traffic distribution, which is power-law: a few hits take most of the traffic. Yi et al. note popular items are overly penalized as negatives and subtract log p_j from each logit to correct the bias.

**Quiz:** Why does YouTube's ranker weight clicked impressions by watch time instead of predicting click probability?
A. Watch time is easier to log than clicks
B. Logistic regression cannot learn click probabilities
C. Click probability rewards deceptive videos that users do not finish; weighting by watch time makes the learned odds approximate expected watch time
D. Weighting makes the model train faster

*Answer:* C. Click probability rewards deceptive videos that users do not finish; weighting by watch time makes the learned odds approximate expected watch time. Covington et al. say ranking by click-through rate promotes deceptive videos users do not complete (clickbait), while watch time better captures engagement. The weighting makes the odds approximately E[T](1 + P).

## Lesson 6: The ranking stage: feature crosses and multiple objectives

Should Ana see Space2? Two features matter: *Ana likes sci-fi* and *Space2 is sci-fi*. A linear model $w^{\top}x$ adds a fixed amount for each feature, so the boost for "item is sci-fi" is the same for every user, sci-fi fan or not. What we need is the **feature cross**: a new feature that is 1 only when both are true, the product (logical AND) of the two.

Lesson 5 left the ranker as one weighted logistic regression. This lesson covers what a ranking model adds: crosses learned instead of hand-written, and several prediction targets combined into one score. Which raw features to build is a separate topic, feature engineering for ranking.

Cheng et al.'s **Wide and Deep** model (2016, Google Play apps) names the two abilities. **Memorization** learns frequent co-occurrence from history; the wide part is a linear model over raw features plus **cross-product transformations** such as AND(user_installed_app=netflix, impression_app=pandora). Crosses cannot generalize to feature pairs never seen in training. **Generalization** comes from the deep part: embeddings of sparse features fed through ReLU layers, which can score unseen pairs but can over-generalize when the user-item matrix is sparse and high-rank (niche tastes). The two parts are trained jointly: a weighted sum of their log odds feeds one logistic loss. Online, Wide and Deep raised app acquisitions on the Play store's main landing page by 3.9 percent relative to the wide-only control.

**Animation: Wide and Deep (after Cheng et al., Figure 1)**
1. The inputs: sparse categorical features (IDs of installed and shown apps) and continuous ones.
2. Wide part: hand-picked cross products of sparse features feed a linear model. It memorizes pairs seen in training, like Netflix users installing Pandora.
3. Deep part: each sparse feature becomes a dense embedding; with the continuous features it goes through ReLU layers, which can score pairs never seen together.
4. Both outputs are log odds; their weighted sum goes through one sigmoid and one logistic loss, so the two parts are trained together, not ensembled.

Hand-writing crosses does not scale to hundreds of features. Wang et al.'s **DCN V2** (Deep and Cross Network, WWW 2021) learns them with a **cross layer**. The input $x_0$ concatenates the embeddings and normalized dense features. Each layer multiplies $x_0$ elementwise (the symbol $\odot$, the **Hadamard product**) with a learned linear map of the previous layer, then adds the previous layer back as a residual. With $l$ cross layers the highest polynomial degree is $l+1$, and every cross up to that degree is representable: explicit, bounded-degree crosses.

$$
x_{l+1}=x_0\odot\big(W_l\,x_l+b_l\big)+x_l
$$
*DCN V2's cross layer (eq. 1). x_0 is the input layer, W_l a learned d by d matrix and b_l a bias vector. Coordinate k of the output gets x_0[k] times a weighted sum of all coordinates: pairwise products.*

**Animation: One cross layer on 3 features (hand-picked W)**
1. Features: [user likes sci-fi, item is sci-fi, on mobile]. Toy W is zero except W[0,1] = 1.5 and W[2,2] = 0.5, b = 0; a trained W is dense. Here both sci-fi flags are on.
2. Fan, but a romance item: W x0 is 0 in slot 0, so x1 = x0. The 1.5 bonus appeared above only because x0[0] times x0[1] was 1: x1[0] = x0[0] + 1.5 x0[0] x0[1].
3. Sci-fi item, non-fan: x0[0] = 0 multiplies the bonus away. A readout that sums x1 gives 3.5 for fan and sci-fi, 1 for each single flag: the AND a linear model could not form.
4. Mobile on too: slot 2 gets x0[2] + 0.5 x0[2] squared = 1.5, a degree-2 term of one feature. Stack a second layer and degree-3 crosses appear.

DCN V2 combines the cross network with an ordinary deep network, stacked or in parallel, and offers a low-rank version that replaces W with $UV^{\top}$ to cut cost. Wang et al. report that in their experiments the cross network alone reached accuracy similar to a traditional deep network, and that plain ReLU layers are inefficient at learning such multiplicative crosses.

**Quiz:** A DCN V2 model has 2 cross layers on top of its input x0. Which feature interactions can the cross network represent?
A. Only pairs of features, because each layer forms one product
B. All crosses up to degree 3, because l cross layers reach polynomial degree l + 1
C. Any function of the features, like an MLP
D. Only crosses that were listed by hand, as in the wide part

*Answer:* B. All crosses up to degree 3, because l cross layers reach polynomial degree l + 1. Each layer multiplies by x0 once more, so l layers reach degree l + 1 (Wang et al., section 3.2), and the residual keeps all lower degrees. Bounded degree is the point: explicit crosses, not arbitrary functions.

**What should the ranker predict?** Clicks, watch time, likes, shares and dismissals all measure something, and they disagree. Zhao et al. (RecSys 2019, YouTube's "what video to watch next" ranker) describe a system facing multiple competing ranking objectives, which they group into engagement objectives (clicks, and how much the user engages with the video) and user satisfaction objectives. The ranker predicts each one, and, as a later YouTube paper ([Tang et al., KDD 2023](https://arxiv.org/abs/2302.09178)) puts it, a combination of the predictions on all tasks decides the ranking.

A toy shows why the combination matters. Three candidate videos, with hand-picked predictions per task and hand-picked weights: score = 1 x P(click) x expected minutes + 10 x P(like) - 10 x P(dismiss).

**Animation: Ordering three videos by one objective vs a combination**
1. P(click) alone: Clickbait 0.30, Tutorial 0.12, Music 0.20. A click-only ranker puts the clickbait first.
2. Expected minutes per impression, P(click) times minutes watched after a click (Clickbait 1, Tutorial 9, Music 4): 0.30, 1.08, 0.80. The order flips.
3. Adding likes (0.01, 0.06, 0.04) and dismissals (0.08, 0.01, 0.02): Clickbait -0.40, Tutorial 1.58, Music 1.00. Order Tutorial, Music, Clickbait. The weights are a product decision.

Predicting several targets with one network is **multi-task learning**. The simplest form shares the bottom layers across tasks, which can hurt when tasks conflict. Zhao et al. use **Multi-gate Mixture-of-Experts** (MMoE, Ma et al., KDD 2018): $n$ **experts** $f_i$, small networks shared by all tasks, and a separate **gate** per task, a softmax over the experts computed from the input, so each task mixes the experts in its own proportions. [Hazimeh et al.](https://arxiv.org/abs/2106.03760) (NeurIPS 2021) write the softmax gate as $\sigma(Ax+b)$ with a trainable matrix A, and note that each task's own gate adaptively controls how much the tasks share.

$$
g^{k}(x)=\operatorname{softmax}(A_k x+b_k),\qquad f^{k}(x)=\sum_{i=1}^{n} g^{k}(x)_i\,f_i(x),\qquad y_k=h_k\big(f^{k}(x)\big)
$$
*Task k's gate g^k gives one weight per expert (non-negative, summing to 1). The task's input is the weighted mix of expert outputs f_i(x), and its own tower h_k turns that into the prediction y_k.*

**Animation: Multi-gate mixture-of-experts with a shallow bias tower**
1. Every task reads the same experts: small networks over the shared input.
2. Each task has its own softmax gate over the experts (simplified: every gate weights all experts; only some arrows are drawn). Tasks that conflict can lean on different experts.
3. In training, a shallow tower reads bias features such as position and device, and its output is added to a task's logit, so it can explain clicks caused by position.
4. At serving there is no logged position yet, so the bias tower is left out and the task predictions are combined into one ranking score.

**Position bias.** Users click items near the top more often whatever their relevance. Zhao et al. mitigate the selection bias in their training data with a Wide and Deep style split: a **shallow tower** fed with bias features such as position and device, whose output is added to the main model's logit. [Zhang et al.](https://arxiv.org/abs/2212.13937) (KDD 2023, Google) describe this two-tower additive family in general: the two towers' outputs are added to explain logged clicks, and at serving only the relevance tower is used, because no logged position exists for a list not yet shown. They also note that Zhao et al. apply dropout on the input layer so the model learns a default position representation.

$$
P(\text{click}\mid x,\text{pos})=\sigma\big(r(x)+b(\text{pos},\text{device})\big),\qquad \text{serve with } r(x)
$$
*r(x) is the relevance logit from the main model; b is the shallow bias tower. Training explains clicks with both; ranking uses r alone.*

> **warn:** The bias tower can steal relevance. Logged positions were chosen by the previous ranker, so they correlate with true relevance; Zhang et al. show the bias tower can absorb part of the relevance signal and leave the relevance tower worse. An extra input that helps the training loss is not automatically a cleaner relevance model.

> **key:** A ranker models crosses (Wide and Deep by hand, DCN V2 learned) and several objectives at once (MMoE gates over shared experts), combines task predictions with product-chosen weights, and trains bias features in a separate tower that serving leaves out.

**Quiz:** Why is the shallow position-bias tower dropped when the model serves?
A. It is too slow to run per candidate
B. Position is the output of ranking, so it is unknown for the list being built; using only the relevance part ranks items as if all positions were equal
C. Its weights become zero after training
D. Dropout removes it automatically at serving time

*Answer:* B. Position is the output of ranking, so it is unknown for the list being built; using only the relevance part ranks items as if all positions were equal. During training the tower explains clicks that position caused. When ranking a new list, positions do not exist yet, and the goal is relevance, so serving uses the relevance logit alone (Zhang et al.).

**Quiz:** A team ranks only by predicted P(click) and later finds short watch times and many dismissals. What is the most direct fix?
A. Collect more click data so P(click) becomes more accurate
B. Remove all engagement features from the ranker
C. Switch from MMoE to a shared-bottom network
D. Predict watch time, likes and dismissals as extra tasks and rank by a weighted combination of them

*Answer:* D. Predict watch time, likes and dismissals as extra tasks and rank by a weighted combination of them. One objective rewards whatever maximizes it, here clickbait (as Covington et al. also warn). Predicting several outcomes and combining them, as YouTube's multitask ranker does, lets the score trade engagement against satisfaction.

## Lesson 7: Sequential recommendation: predicting the next item

Ana's last four watches, in order: Rom1, Heist, Docu, Space1. Ben watched the same four titles in the opposite order, ending on Rom1. Matrix factorization and an averaged-history user tower give Ana and Ben the same vector, because a sum ignores order. Yet what someone watched *last* says a lot about what they watch next: episodes are watched in order, and Covington et al. (lesson 5; more in lesson 10) found that predicting the next watch beat predicting a random held-out one in their A/B tests.

A **sequential recommender** reads the history as a sequence and predicts the next item.

Hidasi et al.'s **GRU4Rec** (ICLR 2016) was the first well-known neural version, built for **session-based** recommendation where there is no long user history, only the clicks of one visit. A **recurrent neural network** (RNN) reads a sequence one step at a time, updating a hidden state vector from the previous state and the current input. GRU4Rec uses **gated recurrent units** (GRU), whose learned gates decide how much of the old state to keep, and after each click outputs a score for every possible next item. Two training details recur everywhere. Sessions are packed side by side into **session-parallel mini-batches**. And instead of sampling negatives separately, GRU4Rec uses the other items in the mini-batch as negatives, which is popularity-based sampling because an item's chance of being in the batch is proportional to its popularity: the in-batch negatives of lesson 5. It trains with pairwise ranking losses, BPR (lesson 4) and their own TOP1, a regularized approximation of the relevant item's rank among the sampled negatives.

Kang and McAuley's **SASRec** (ICDM 2018) replaces the recurrence with **self-attention**: each position builds a weighted average of the positions it may see, with weights from a softmax over scaled dot products. The history is cut or left-padded to the last n items, and a learnable **position embedding** is added to each item embedding so order is visible. **Causality**: when predicting item t + 1 the model may use only the first t items, so attention links from position i to any later position j are forbidden. The output at position t is scored against every item by a dot product with the item embedding matrix, $r_{i,t}=F_t\,M_i^{\top}$, with the input and output item embeddings shared. Training uses binary cross-entropy with one random negative item per time step.

$$
a_{tj}=\frac{\exp(x_t\cdot x_j/\sqrt d)}{\sum_{k\le t}\exp(x_t\cdot x_k/\sqrt d)}\ (j\le t),\qquad z_t=\sum_{j\le t}a_{tj}\,x_j,\qquad r_{i,t}=z_t\cdot M_i
$$
*Simplified one-layer, one-head causal attention without learned projections: x_j is item embedding plus position, d its length. Weights for later positions are zero (the mask). Score item i as the next item by its dot product with z_t.*

Our toy: item embeddings in 3 hand-picked dimensions (sci-fi, romance, crime), for example Space1 = [1.0, 0, 0.2] and its sequel Space2 = [0.9, 0, 0.1], Rom1 = [0, 1, 0]. A fourth input coordinate carries the position, 0.8 times its index (0, 0.8, 1.6, 2.4), so d = 4. No learned query, key or value matrices and no feed-forward layer: real SASRec learns all of these. The position coordinate of z is dropped before scoring against the 3-dimensional item embeddings. We score only the four titles neither user has watched: Space2, Heist2, Rom2 and Docu2.

**Animation: Causal attention weights over a 4-item session**
1. Ana's session: positions 1 to 4 are Rom1, Heist, Docu, Space1. Row t is what position t attends to. The grey upper triangle is masked: position 1 (Rom1) can only see itself, so its weight is 1.
2. The last row predicts what comes after Space1. Scaled scores are 0, 1.21, 2.04 and 3.40, so softmax gives Space1 0.71 and Rom1 only 0.02: recent and similar items dominate.
3. Ben's session: positions 1 to 4 are now Space1, Heist, Docu, Rom1. The last row puts 0.73 on Rom1 and 0.03 on Space1: same items, different weights, because position entered the dot products.

**Predict:** Mean pooling (average the four item embeddings, as an order-free user tower does) gives Ana and Ben identical scores. Which unwatched title does it put first, and what does attention put first for each of them?

*Answer:* Mean pooling ranks Heist2 first (0.39, then Space2 0.37, Rom2 0.31, Docu2 0.21) for both: an average of everything they watched. Attention, reading Ana's session that ends on Space1, puts Space2 first at 0.72; for Ben, ending on Rom1, Rom2 first at 0.70. Order decided the recommendation.

**Animation: Next-item scores for the unwatched titles**
1. Mean pooling: the same scores for Ana and Ben, because a mean ignores order. Heist2 narrowly first.
2. Causal attention on Ana's session (ends on Space1): z = [0.77, 0.06, 0.26], so the sequel Space2 scores 0.72, well ahead.
3. Causal attention on Ben's session (ends on Rom1): Rom2 scores 0.70 and Space2 drops to 0.08.

Sun et al.'s **BERT4Rec** (CIKM 2019), named after BERT (Bidirectional Encoder Representations from Transformers), argues that a strictly left-to-right model is suboptimal and attends in both directions. To avoid leaking the answer it trains with the **Cloze** objective: randomly replace some items with a special [mask] token and predict them from both sides. At test time it appends [mask] to the end of the sequence and predicts that slot. The mask proportion is tuned per dataset (they report 0.6 for Amazon Beauty and 0.4 for Steam).

Because SASRec-style models score the next item by a dot product between $z_t$ and item embeddings, the sequence encoder can stand in for the user tower of lesson 5 and be served from the same nearest neighbour index. Covington et al.'s candidate generator, which averages watch embeddings, is the order-free version of the same idea.

> **warn:** Read the evaluation sections of these papers carefully. SASRec ranks each held-out item against 100 randomly sampled negatives, and BERT4Rec against 100 negatives sampled by popularity, not against the whole catalog. Lesson 10 shows how such sampled metrics can reorder models.

> **key:** Order is information. Sequential models (GRU4Rec with a recurrent net, SASRec with causal attention, BERT4Rec with masked items) turn the recent sequence into a user vector, and a dot product with item embeddings scores the next item.

**Quiz:** What does SASRec's causal mask prevent?
A. Position t attending to items that come after it, which would let training peek at the very item it must predict
B. The model from attending to padding items on the left
C. Two different users from sharing item embeddings
D. Attention weights from summing to more than 1

*Answer:* A. Position t attending to items that come after it, which would let training peek at the very item it must predict. SASRec forbids attention links from position i to any later position j > i. Without the mask, the output used to predict item t + 1 would already contain item t + 1 (and later ones), so the training task would be trivial and useless at serving time.

**Quiz:** Ana and Ben watched the same items in opposite orders. Which statement is true for our toy?
A. Matrix factorization separates them better because it sees more data
B. Attention gives the same scores because softmax weights always sum to 1
C. Mean pooling gives identical scores for both, while causal attention with position information ranks Space2 first for Ana and Rom2 first for Ben
D. Both methods rank Heist2 first for both users

*Answer:* C. Mean pooling gives identical scores for both, while causal attention with position information ranks Space2 first for Ana and Rom2 first for Ben. An average is order-invariant. Attention weights depend on dot products that include position, and the last position's query dominates, so the most recent item steers the next-item scores.

## Lesson 8: Cold start: content for new items, priors for new users

A pure ID-based model has no row for a user it never saw and no column for an item uploaded a minute ago. Google's recommendation course puts it bluntly: an item not seen in training has no embedding, so the model cannot score it. Yet fresh content matters: Covington et al. say users prefer fresh content and add an "example age" feature (how long ago the training example was logged, set to zero or slightly negative at serving time to mean now) so the model can learn how popularity changes over time.

**New item, three fixes in increasing order of data.**

1. *Content heuristic*: average the embeddings of items from the same category or uploader (from Google's course).
2. *Content tower*: if the item tower reads content features, a new item gets a vector from its features alone. Yi et al. motivate two towers partly by this: content features help with sparse data and skewed popularity.
3. *Projection*: once a few users interact, solve one ALS step for the new item with the user vectors fixed, without retraining the model.

$$
q_{\text{new}}=\big(P_S^{\top}P_S+\lambda I\big)^{-1}P_S^{\top}r_S
$$
*One ALS step for a new item (the item half of lesson 2's solve): S is the set of users who rated it, P_S their fixed vectors from lesson 2.*

**Animation: Predicted ratings for a brand-new sci-fi film, Space3**
1. Day zero, ID-only model: Space3 has no item vector, so it cannot be scored or retrieved at all.
2. Category average: q = mean of Space1 and Space2 vectors = [0.52, 2.19]. Sci-fi fans Ana, Ben, Eve get 4.4, 4.3, 5.0; Cal and Dee are low. Values clipped to 1 to 5.
3. After Ana rates it 5 and Cal rates it 1, one ALS step gives q = [0.18, 2.50]: Ben now 4.7, Eve at the cap. Two ratings sharpened the contrast. Clipped to 1 to 5.

The two-tower version needs no ratings at all: Space3's content (sci-fi, a little crime) goes through the item tower from lesson 5, and the cosine with each user's vector is Ana 0.60, Ben 0.84, Cal -0.65, Dee -0.70, Eve 0.78. The same users come out on top, now from features alone.

**New user.** With no history, there is nothing to put into the user tower but context (device, country, time). Covington et al. note that demographic features provide priors (a sensible starting guess before any behaviour is seen) so recommendations behave reasonably for new users. A safe first answer is **popularity**: Hu et al. found that simply ranking by popularity was a surprisingly strong baseline on their TV data. But popularity never learns what *this* kind of user likes, and items that are never shown never collect data.

That is an exploration problem, the subject of the next lesson: show items you are unsure about often enough to learn, without wasting too many impressions.

> **key:** Cold start is a data problem, so the fixes are other data: content features for new items, context and popularity for new users, then controlled exploration to collect the interactions CF needs.

**Quiz:** A new item has rich metadata but zero interactions. Which model can rank it on day one?
A. Matrix factorization with an ID embedding table, retrained nightly
B. Item-to-item CF using co-purchase cosine
C. A two-tower model whose item tower reads content features
D. LinUCB with the item's ID as the only feature

*Answer:* C. A two-tower model whose item tower reads content features. ID-based matrix factorization and co-purchase similarity both need interactions involving the item. An item tower over content features produces a vector from metadata alone, which can be indexed and retrieved immediately.

**Quiz:** Space3 has just collected its first two ratings (Ana 5, Cal 1). With the projection fix, what must be computed to give it a vector?
A. A full retraining of all user and item vectors
B. Nothing: the category average stays until the nightly retrain
C. One small ridge solve for Space3 alone, with the two users' vectors held fixed
D. A new similarity table for every pair of items

*Answer:* C. One small ridge solve for Space3 alone, with the two users' vectors held fixed. The projection step is one ALS item update: (P_S transpose P_S + lambda I) inverse times P_S transpose r_S over the users S who rated it. It is an f by f solve, cheap enough to run as soon as ratings arrive, and other vectors do not change.

## Lesson 9: Exploring for new users: LinUCB, Thompson sampling and replay

Lesson 8 ended with a dilemma: a new user (or a new item) needs impressions before the model knows anything, but every impression spent on a doubtful item is one not spent on a likely hit. Li, Chu, Langford and Schapire (WWW 2010, the International World Wide Web Conference) treat news recommendation for new users and changing content as a **contextual bandit**, and propose **LinUCB**. This lesson derives LinUCB, adds the other standard method, Thompson sampling, and then shows how to evaluate an exploration policy offline without deploying it.

A **multi-armed bandit** is named after a row of slot machines (one-armed bandits): each round you pull one **arm** (here, show one item), see the reward only for that arm (click or no click), and must balance exploiting the arm that looks best against exploring arms you know little about. A **contextual** bandit first sees features of the round (the user's device, say), so the best arm can differ per user.

**LinUCB** stands for linear upper confidence bound. It assumes each arm's expected reward is linear in the context, $E[r]=x^{\top}\theta_a$, fits $\theta_a$ by ridge regression on that arm's past rounds, and scores each arm by its estimate plus a bonus as wide as its uncertainty: an optimistic guess at how good the arm could be.

$$
\hat\theta_a=A_a^{-1}b_a,\qquad p_{t,a}=\hat\theta_a^{\top}x_{t,a}+\alpha\sqrt{x_{t,a}^{\top}A_a^{-1}x_{t,a}}
$$
*Score p: ridge estimate theta transpose x, plus alpha (an exploration weight) times the uncertainty, the square root of x transpose A inverse x. Each arm has its own A_a (starts as the identity, adds x times x transpose when shown) and b_a (adds reward times x). Show the highest p.*

Where this comes from: it is the ridge solve of lesson 2 with lambda = 1. Stack the contexts in which the arm was shown as rows of $X$ and its rewards as $r$; then $A_a=I+X^{\top}X$ and $b_a=X^{\top}r$, so $\hat\theta_a=A_a^{-1}b_a$. The bonus, $\sqrt{x^{\top}A_a^{-1}x}$, is proportional to the standard deviation of the estimate $x^{\top}\hat\theta_a$: every round in which the arm is shown adds $xx^{\top}$ to $A_a$, so its inverse and the bonus shrink, just as the error of an average of n samples shrinks like $1/\sqrt{n}$.

**Animation: The exploration bonus shrinks as an arm is shown more**
1. With a single constant feature, A = 1 + n, so the bonus is alpha / sqrt(1 + n). An arm never shown keeps the full bonus alpha, so it gets tried.
2. Larger alpha explores longer before trusting the estimate; smaller alpha exploits sooner. Li et al. treat alpha as a parameter to tune.

A toy run: 4 arms, context x = [1, is_mobile], users split 50/50 mobile and desktop, alpha = 1, ties broken by popularity. True click rates (unknown to the algorithm): desktop Space1 0.30, Space2 0.20, Heist 0.25, Rom1 0.05; mobile Space1 0.15, Space2 0.25, Heist 0.10, Rom1 0.40. The popular Space1 is wrong for mobile users. Each run serves 2000 users, and the figures average 20 runs (seeds 0 to 19), because a single run is noisy.

**Animation: How often LinUCB showed each arm (mean of 20 runs)**
1. Step 1: every arm has estimate 0 and the same bonus (the length of x: 1 for desktop [1, 0], 1.41 for mobile [1, 1]), a four-way tie. The popularity prior breaks it: show Space1. That is popularity as the cold-start default.
2. After 10 users: on average 2.2, 3.2, 2.3 and 2.4 shows. Every arm gets tried early, because unshown arms keep a large bonus.
3. After 200 users: 54, 41, 33, 72. Rom1 leads, pulled up by mobile traffic.
4. After 2000: 638, 116, 298, 948. Mobile users got Rom1 in 933 of about 1000 visits; desktop got Space1 623 times. 0.331 clicks per user, vs 0.225 for always-popular and 0.35 for the best possible policy.

> **warn:** Mobile users saw Space2 only 38 times per run on average, although it is their second choice (0.25). Optimism-based exploration stops exploring once an arm looks clearly worse than the leader; that is the point, but some items get little data. And a single run can lock in early luck: in seed 0, desktop traffic went to Heist 610 times and Space1 only 24. Freshness boosts or explicit exploration slots are common additions.

**Thompson sampling** dates back to Thompson (1933) and is simpler still. Keep a probability distribution over each arm's click rate; each round, draw one plausible click rate per arm from its distribution and show the arm with the highest draw. Chapelle and Li (NeurIPS 2011) describe it as drawing each arm according to its probability of being optimal.

For clicks the natural choice is the **Beta distribution** $\text{Beta}(a,b)$, a distribution over a probability with mean $a/(a+b)$. Start from Beta(1, 1), which is uniform on 0 to 1. After $S$ clicks and $F$ non-clicks the posterior is Beta(1 + S, 1 + F), because the Beta is conjugate to the Bernoulli (the updated distribution has the same form). An arm shown 10 times with 3 clicks is Beta(4, 8), mean 0.33 and fairly narrow; an arm never shown is still uniform, so its draw is often high and it gets tried.

$$
\theta_a\sim\text{Beta}(1+S_a,\;1+F_a)\ \text{for each arm } a,\qquad \text{show } \arg\max_a \theta_a,\qquad S_a\mathrel{+}=r,\;F_a\mathrel{+}=1-r
$$
*Algorithm 2 of Chapelle and Li with a Beta(1, 1) prior. S_a and F_a count clicks and non-clicks of arm a. In our toy each device type keeps its own counts, which is exact here because the context is a single yes or no feature.*

**Animation: Shows per arm after 2000 users: LinUCB vs Thompson**
1. LinUCB, mean of 20 runs: 638, 116, 298, 948 (0.331 clicks per user).
2. Thompson sampling on the same 20 seeds: 703, 157, 241, 898 (0.325 clicks per user). Similar reward and about as many shows off each device's best arm (451 vs 445), spread differently: more on Space2, fewer on Heist.
3. Mobile traffic only. LinUCB: 15, 38, 12, 933. Thompson: 29, 75, 21, 876. Thompson spends about twice as many impressions on Space2, mobile's second choice.

**Predict:** In production, click feedback often arrives in batches. Suppose both algorithms only update every 100 users. Which one suffers more, and why?

*Answer:* LinUCB drops from 0.331 to 0.315 clicks per user; Thompson sampling stays at 0.327 (mean of 20 runs). LinUCB is deterministic: between updates it shows the same arm for all 100 users of a device type, so a wrong choice is repeated. Thompson sampling randomizes, so a batch still spreads over plausible arms. Chapelle and Li report the same robustness to delay in simulations and on Yahoo news data.

With many features, Thompson sampling needs a posterior over model weights. Chapelle and Li use regularized logistic regression with a Gaussian posterior approximation (diagonal covariance, as in the Laplace approximation): mean at the fitted weights, inverse variance from the curvature. Each round they draw a weight vector from it and pick the arm it scores highest. On display ads and on Yahoo front-page news they found Thompson sampling competitive with, and sometimes significantly better than, UCB-style methods, and argue it should be a standard baseline.

**Evaluating a bandit offline.** A new exploration policy would choose different items than the logged system did, and we never observe a click on an item that was not shown. Building a simulator, as we did, requires knowing the true click rates. Li, Chu, Langford and Wang (WSDM 2011) give the **replay method**. Log a slice of traffic where the arm is chosen **uniformly at random**. Step through the log; whenever the policy under test picks the same arm that was logged, count the event (its click and its history update); otherwise skip it entirely. Each event is kept with probability exactly 1/K for K arms, independent of everything else, so (with independent, identically distributed events) the kept events look exactly like a live run of the policy and the estimate is unbiased. Chapelle and Li used it on 34 million randomized Yahoo news events.

```
import numpy as np
# true click rates [Space1, Space2, Heist, Rom1]; row 0 desktop, row 1 mobile
RATE = np.array([[.30, .20, .25, .05],
                 [.15, .25, .10, .40]])
rng = np.random.default_rng(7)
L = 40000
mobile = (rng.random(L) < 0.5).astype(int)
arm = rng.integers(0, 4, L)               # logging policy: uniform random arm
click = rng.random(L) < RATE[mobile, arm]

def replay(policy):
    """Li et al. 2011: keep only events where the policy picks the logged arm."""
    total, kept = 0, 0
    for m, a, r in zip(mobile, arm, click):
        if policy(m) == a:
            total += r
            kept += 1
    return total / kept, kept

best = lambda m: 3 if m else 0            # Rom1 on mobile, Space1 on desktop
popular = lambda m: 0                     # always Space1
for name, pol in [("best", best), ("popular", popular)]:
    ctr, kept = replay(pol)
    print(f"{name:8s} replay CTR {ctr:.3f} from {kept} of {L} events")

```
*Replay evaluation of two fixed policies on a uniformly random log of the toy. Output:
best     replay CTR 0.343 from 9970 of 40000 events
popular  replay CTR 0.217 from 10037 of 40000 events*

**Animation: Replay estimates vs true click rates**
1. Fixed policies on a uniform log of 40,000 events: about a quarter (1/K) are kept. Best policy 0.343 vs true 0.35; always-popular 0.217 vs 0.225.
2. Learning policies, 10 logs each: LinUCB replays at 0.342 vs 0.346 when run live for the same number of users; Thompson 0.343 vs 0.342. Replay reproduces a run that learns as it goes.
3. Now the log came from a skewed policy (Space1 70 percent, others 10). Replaying the best policy gives 0.311, not 0.35: desktop events, where its arm Space1 was logged often, are over-represented.

> **warn:** Replay needs a uniformly random logging policy and pays for it: only about 1/K of the log is usable, and the error shrinks like one over the square root of the log length. With non-uniform logging you must reweight each event by the inverse of its logging probability (inverse propensity scoring), and arms the logger never showed cannot be evaluated at all.

> **key:** Explore on purpose: LinUCB adds an uncertainty bonus, Thompson sampling samples from the posterior and copes better with delayed feedback. Evaluate exploration offline only on randomized logs, with replay or inverse propensity weights.

**Quiz:** In LinUCB, an arm has never been shown. What is its score p for any context x?
A. 0, so it is never chosen until an exploration phase
B. alpha times the norm of x, since A is the identity and b is zero, so it is likely to be tried
C. Its popularity
D. Undefined until the arm gets one reward

*Answer:* B. alpha times the norm of x, since A is the identity and b is zero, so it is likely to be tried. With A_a = I and b_a = 0, theta is 0 and the bonus is alpha times the square root of x transpose x, the length of x. Unseen arms therefore carry the largest uncertainty bonus, which is how LinUCB explores new items.

**Quiz:** Why not serve only the most popular items to every new user forever?
A. Popularity is a weak baseline that rarely beats random
B. Popularity cannot be computed in real time
C. It violates the cold-start assumption that new users have no context
D. It never collects feedback on other items or learns what each kind of user prefers; in our toy it earns 0.225 clicks per user vs 0.331 for LinUCB

*Answer:* D. It never collects feedback on other items or learns what each kind of user prefers; in our toy it earns 0.225 clicks per user vs 0.331 for LinUCB. Popularity is a strong default (Hu et al. call it surprisingly powerful), but it is the same for everyone and is a feedback loop: unshown items stay unshown. A bandit trades a little short-term reward for information.

**Quiz:** Your team logged a month of traffic from the production ranker, which almost always shows its top pick. Why can't you use the replay method on that log to evaluate a new bandit?
A. Replay assumes every arm was logged with equal probability; with a near-deterministic logger the kept events are a biased sample and some choices of the new policy never appear
B. Replay only works for policies that never explore
C. Replay needs click labels for every arm in every event
D. A month is too short for any offline estimate

*Answer:* A. Replay assumes every arm was logged with equal probability; with a near-deterministic logger the kept events are a biased sample and some choices of the new policy never appear. Unbiasedness comes from each event being kept with probability exactly 1/K. With skewed logging, matches happen mostly where the old ranker already agreed with the new policy, and contexts are reweighted (our 0.311 vs 0.35). Log a small uniformly random slice, or reweight by logging propensities.

## Lesson 10: Evaluating recommenders without fooling yourself

Offline evaluation hides the rating or event you want to predict, recommends, and scores the list with a ranking metric such as recall@k (the fraction of the user's held-out items that appear in the top k) or NDCG (from the ranking metrics course). The traps are in *what* you hide and *what* you compare against.

**Animation: Random holdout vs temporal split**
1. Each block is one interaction, in time order. Space3 and Rom3 are released in week 8.
2. Random holdout: test events (cyan) are scattered. To predict Ana's week-3 Space2 the model trains on Ana's weeks 6 and 8, and on Space3's later popularity: future information.
3. Temporal split: train on everything before week 8, test on weeks 8 and 9. This is the situation the deployed model faces, including items it has never seen.

Covington et al. call this out directly: many CF systems hold out a random item and predict it from the rest of the history, which leaks future information and ignores asymmetric consumption (episodes are watched in order; people find an artist's popular work before the niche). Predicting the **next** watch from only earlier actions performed much better in their A/B tests (live experiments that randomly split users between the current system, A, and a candidate, B, and compare their behaviour).

Hu et al. trained on four weeks of TV viewing and tested on the following week, and removed shows a user had already watched in training, because those were "easy" predictions. They scored with **expected percentile ranking**: where each watched show sits in the user's ranked list, as a percentage (0 percent at the top, 100 percent at the bottom), averaged with weights given by watch time. Lower is better, and a random list scores about 50 percent.

A synthetic check (seed 0): 500 users, 40 items, 10 time steps, 5015 events; item popularity is skewed and drifts over time, and the top 5 items take 68% of all events. We evaluate recall@5 of popularity recommenders, excluding items the user already had in training.

**Animation: Recall@5 on synthetic drifting-popularity data**
1. Temporal split (train steps 0 to 7, test 8 and 9). Random recommendations: 0.14. All-time popularity: 0.70, five times better. Popularity bias makes this baseline hard to beat.
2. Counting only the last two training steps scores 0.86: when tastes drift, freshness matters. This is why YouTube feeds example age as a feature.
3. The same all-time model under a random 20% holdout scores 0.52, not 0.70. The split changed the task, so this number does not predict deployment, and 'recent' is not even well defined on it.

> **warn:** A gap between a random-split number and a temporal-split number is not a bug in either; they measure different tasks. Only the temporal one resembles what the system will face, so compare models on that.

**Weak baselines.** Dacrema, Cremonesi and Jannach (RecSys 2019) tried to reproduce 18 neural top-n recommendation algorithms (methods that output a ranked list of n items per user) from top venues. Only 7 could be reproduced with reasonable effort, and 6 of those could often be beaten by simple, well-tuned nearest-neighbour or graph-based methods (such as short random walks on the user-item graph). Always include tuned popularity, item-item CF and matrix factorization baselines.

**Sampled metrics.** Ranking every item for every test user is expensive, so many papers rank the held-out item against a small random sample of items it should beat, often 100, and report recall or NDCG on that short list (SASRec and BERT4Rec in lesson 7 both do). Krichene and Rendle (KDD 2020) show these sampled metrics are inconsistent with the exact ones: if A beats B on a sampled metric, A need not beat B on the exact metric, not even in expectation. The smaller the sample, the more every metric collapses toward AUC, which weighs an improvement from rank 101 to 100 the same as one from 2 to 1.

A toy with real numbers: a catalog of 1000 items, 2000 test users, and the exact rank of each user's held-out item under two recommenders. **A** is bimodal: for 40 percent of users the item is at rank 1 to 5, for the rest at rank 300 to 1000. **B** always puts it at rank 15 to 60. For the sampled version, each of 100 random negatives beats the held-out item with probability (rank - 1) / 999, so B's item at exact rank 40 is beaten by about 4 of them.

**Predict:** Which recommender wins recall@10 with exact ranks, and which with 100 sampled negatives?

*Answer:* Exact: A 0.41, B 0.00 (B never reaches the top 10). Sampled: A 0.41, B 0.99, because rank 40 of 1000 becomes about rank 5 of 101. The conclusion flips. Only AUC agrees in both settings (A 0.62, B 0.96), because the sampled metric has turned into AUC.

**Animation: Exact vs sampled metrics for recommenders A and B**
1. Recall@10. Exact: A 0.41, B 0.00. Sampled with 100 negatives: A 0.41, B 0.99. The winner flips.
2. NDCG@10 (from the ranking metrics course). Exact: A 0.24, B 0.00. Sampled: A 0.38, B 0.45. Again B looks better only when sampled.
3. AUC: A 0.62 and B 0.96 either way. Sampling preserves AUC, so a sampled top-heavy metric is really measuring something close to AUC.

Krichene and Rendle conclude that sampling should be avoided for metric calculation, and give corrections for studies that must sample. A related reproducibility result from the same group: Rendle, Krichene, Zhang and Anderson (2020) revisited neural collaborative filtering, which replaces the dot product with a learned MLP similarity, and found that with proper hyperparameter selection a plain dot product substantially outperforms it; MLP similarities are also too costly for production retrieval, where dot products allow fast nearest neighbour search.

**Feedback loops.** Logged data comes from what the old system chose to show, so popular items collect even more evidence; Covington et al. note that machine learning systems are biased toward the past and that new content must be able to surface. Offline metrics guide iteration, but Covington et al. rely on live A/B tests for the final call, since offline precision does not always track engagement such as watch time.

> **key:** Split by time, exclude what the user already consumed, rank against the full catalog rather than a sample, beat tuned simple baselines, and confirm with an online experiment.

**Quiz:** Your new model beats matrix factorization on a random 80/20 holdout of watch events. Before shipping, what is the most important check?
A. Re-run with a different random seed for the same 80/20 split
B. Evaluate with a temporal split (train on the past, predict later events) against tuned baselines, then A/B test
C. Switch the metric from recall@k to RMSE
D. Add more epochs until offline recall stops improving

*Answer:* B. Evaluate with a temporal split (train on the past, predict later events) against tuned baselines, then A/B test. A random holdout lets the model see a user's future and future popularity. A temporal split matches deployment, tuned simple baselines guard against weak comparisons (Dacrema et al.), and only an online test measures the real effect.

**Quiz:** In Hu et al.'s TV evaluation, why were shows the user had already watched in training removed from the test set?
A. People rewatch the same shows weekly, so predicting them is easy and would inflate the score without testing discovery
B. They were too rare to matter
C. They made the percentile ranking undefined
D. The confidence weights for them were zero

*Answer:* A. People rewatch the same shows weekly, so predicting them is easy and would inflate the score without testing discovery. Hu et al. note the tendency to repeatedly watch the same programs and remove these 'easy' predictions so the evaluation measures recommending something new.

**Quiz:** A paper reports that its model beats yours on HR@10 (hit rate, the same as recall@10 with one held-out item), computed against 100 sampled negatives per user. What should you do before believing it?
A. Nothing: sampling 100 items is an unbiased estimate of the exact metric
B. Switch your own evaluation to 50 sampled negatives to save time
C. Re-evaluate both models ranking against the full catalog (or with a sampling correction), with a temporal split and tuned baselines
D. Compare AUC instead, since sampled HR@10 equals AUC

*Answer:* C. Re-evaluate both models ranking against the full catalog (or with a sampling correction), with a temporal split and tuned baselines. Sampled top-k metrics are inconsistent with exact ones (Krichene and Rendle): the order of two models can flip. Rank against all items, and keep the other checks of this lesson.

## Lesson 11: Re-ranking: diversity, calibration and beyond-accuracy metrics

A user has watched 7 sci-fi films and 3 romances. The ranker's top 10 is all sci-fi, because every sci-fi candidate scores a little higher than the best romance. Each single choice is reasonable, yet the list ignores 30 percent of what this person watches. Steck (RecSys 2018, Netflix) explains why accuracy causes this: as in imbalanced classification, where always predicting the majority class maximizes accuracy, a list trained for accuracy fills up with the main interest and crowds out the lesser ones.

So the shown list is usually not the ranker's sorted output. Google's recommendation course describes a final **re-ranking** stage that filters candidates (for example clickbait), transforms scores (for example boosting fresher videos) and adds criteria such as freshness, diversity and fairness.

**Calibration** (Steck): the genre mix of the list should match the genre mix of the history. Let $p(g\mid u)$ be the share of genre g in the user's played items (optionally weighted, for example by recency) and $q(g\mid u)$ its share in the recommended list (optionally weighted by rank). Measure the mismatch with the **Kullback-Leibler (KL) divergence**, a standard measure of how far one distribution is from another: zero when they are equal, and large when q gives almost no room to a genre the user cares about. Because KL is infinite when q is 0 where p is not, Steck mixes in a little of p: $\tilde q=(1-\alpha)q+\alpha p$ with $\alpha=0.01$.

$$
C_{KL}(p,q)=\sum_g p(g\mid u)\,\log\frac{p(g\mid u)}{\tilde q(g\mid u)},\qquad \tilde q=(1-\alpha)\,q+\alpha\,p
$$
*Steck's calibration metric (eqs. 4 and 5). Lower is better; it is 0 for a perfectly calibrated list.*

Our user: $p$ = (0.7 sci-fi, 0.3 romance). The all-sci-fi top 10 has $q$ = (1, 0), so $\tilde q$ = (0.997, 0.003) and $C_{KL}$ = 0.7 ln(0.7 / 0.997) + 0.3 ln(0.3 / 0.003) = -0.248 + 1.382 = 1.134. Nearly all of it comes from the missing romance term. A list with 7 sci-fi and 3 romances scores 0.

To fix it, Steck re-ranks with maximum marginal relevance: pick the N items that maximize $(1-\lambda)\,s(I)-\lambda\,C_{KL}(p,q(I))$, where $s(I)$ is the sum of the ranker's scores and $\lambda$ sets the trade-off. Exact search is NP-hard, so the list is built **greedily**: start empty and repeatedly append the item that maximizes the objective. Steck shows each greedy step picks the same item as greedy optimization of a submodular surrogate, for which greedy is guaranteed to come within a factor $1-1/e$ of that surrogate's optimum.

$$
I^{*}=\arg\max_{|I|=N}\;(1-\lambda)\sum_{i\in I}s(i)\;-\;\lambda\,C_{KL}\big(p,\,q(I)\big)
$$
*Steck's eq. 6, with lambda in [0, 1]. lambda = 0 keeps the ranker's order; larger lambda trades score for calibration.*

**Animation: Genres in the top 10 as lambda grows (greedy calibrated re-ranking)**
1. lambda = 0: the ranker's order. 12 sci-fi candidates (scores 0.95 to 0.80) all beat the 6 romances (0.79 to 0.72). 10 sci-fi, KL 1.134, total score 8.82.
2. lambda = 0.1: one romance enters at position 3. KL drops to 0.149 for a score loss of 0.04.
3. lambda = 0.5: 8 sci-fi and 2 romances, KL 0.028, total score 8.72.
4. lambda = 0.9: 7 and 3, matching the history exactly: KL 0. Total score 8.63, about 2 percent below the unconstrained 8.82.

**Predict:** Steck evaluated this re-ranking on MovieLens 20 Million. What do you expect happens to recall as lambda grows?

*Answer:* Calibration improves considerably for small lambda while recall drops only slightly; for large lambda recall@10 drops quickly (recall@50 stays fairly flat up to about lambda = 0.95). Steck suggests raising lambda along the list, so the top positions stay close to the original ranking and later positions cover the lesser interests.

**Diversity** is related but different. Most work defines it as low redundancy among the listed items. Steck points out that diversity can be raised by adding genres the user never watched, such as documentaries, without restoring the missing 30 percent of romance, while calibration targets the user's own proportions. The classic diversity re-ranker is Carbonell and Goldstein's **maximal marginal relevance** (MMR, 1998), built for search results and summaries: greedily pick the item that is relevant to the query but least similar to the items already chosen. With $\lambda=1$ it is the plain relevance ranking and with $\lambda=0$ maximal diversity. Simpler production rules re-rank by genre or other metadata, as Google's course lists.

$$
\text{MMR}=\arg\max_{D_i\in R\setminus S}\Big[\lambda\,\text{Sim}_1(D_i,Q)-(1-\lambda)\max_{D_j\in S}\text{Sim}_2(D_i,D_j)\Big]
$$
*R is the ranked candidate list, S the items already selected, Q the query or user profile. Sim1 scores relevance, Sim2 similarity between items.*

**Beyond-accuracy metrics.** Teams track these next to recall, computed on every user's top 10:

- **Catalog coverage**: the fraction of items that appear in at least one user's list.
- **Intra-list diversity**: here, the fraction of item pairs within a list from different genres.
- **Novelty**: Zhou et al. (PNAS 2010) use self-information. If $k_i$ of $U$ users have item i, a random user has it with probability $k_i/U$, so its novelty is $\log_2(U/k_i)$ bits; average over the list.
- **Personalization**: Zhou et al.'s inter-list distance $1-q_{ab}/L$ for two users' lists of length L sharing $q_{ab}$ items, averaged over user pairs (1 means no overlap).
- **Calibration**: Steck's $C_{KL}$, averaged over users.

We compute them on lesson 4's synthetic set (300 users, 50 items in 5 genres).

**Animation: Accuracy and beyond-accuracy metrics on the synthetic set**
1. Popularity: recall 0.57, but only 21 of 50 items ever appear (coverage 0.42), lists overlap heavily (personalization 0.35), and calibration KL is 1.88. Novelty 1.98 bits.
2. BPR-MF: recall 0.72, every item appears somewhere (coverage 1.00), personalization 0.76, KL 0.34, novelty 2.83 bits. Popularity bias shows up as low coverage, novelty and personalization.
3. BPR-MF then greedy calibrated re-ranking of its top 30 (lambda = 0.9): KL halves to 0.18; intra-list diversity dips to 0.63, since calibration follows each user's few genres. Recall rose to 0.75, see below.

> **warn:** Do not read the recall gain from calibration as a general law. In this synthetic set each user's held-out item is drawn from exactly their own genre mix, so restoring that mix helps. On MovieLens, Steck found calibration costs some recall, a little for small lambda and much for large lambda. The intra-list diversity dip is also a reminder that calibration and diversity are different goals.

> **key:** The ranker's sorted list is not the final list. Re-rank greedily for calibration (match the history's genre mix, Steck) or diversity (MMR, category rules), and track coverage, novelty, personalization and calibration beside recall, because accuracy alone rewards popular, single-interest lists.

**Quiz:** Why does a list optimized only for accuracy tend to crowd out a user's minority interest?
A. Because the KL divergence penalizes minority genres
B. Because each slot is filled with the single most probable item, and with a 70/30 history the majority genre's items keep winning slot after slot, like always predicting the majority class
C. Because ranking models cannot represent more than one genre per user
D. Because minority-genre items are always new and have no embeddings

*Answer:* B. Because each slot is filled with the single most probable item, and with a 70/30 history the majority genre's items keep winning slot after slot, like always predicting the majority class. Steck's argument: per-item accuracy picks the most likely item every time, so lesser interests rarely win any slot. Calibration is a property of the whole list, so it has to be added as a list-level objective, usually in re-ranking.

**Quiz:** In MMR, what does setting lambda = 1 produce?
A. Maximal diversity, ignoring relevance
B. A random ordering
C. A list calibrated to the user's genre history
D. The plain relevance ranking, because the redundancy term gets weight 0

*Answer:* D. The plain relevance ranking, because the redundancy term gets weight 0. MMR = lambda times relevance minus (1 - lambda) times the maximum similarity to already selected items. With lambda = 1 only relevance counts; with lambda = 0 only novelty with respect to the selected set counts (Carbonell and Goldstein).

**Quiz:** A popularity recommender shows the same top 10 to almost everyone and reaches recall@10 of 0.57 on the synthetic set. Which beyond-accuracy numbers expose its weakness?
A. Low catalog coverage (0.42) and low personalization (0.35): most items are never recommended and lists barely differ between users
B. High intra-list diversity, which shows it is too varied
C. A calibration KL of 0, which shows it overfits
D. Its novelty is higher than BPR-MF's

*Answer:* A. Low catalog coverage (0.42) and low personalization (0.35): most items are never recommended and lists barely differ between users. Popular lists repeat the same items for everyone, so coverage, personalization and novelty (1.98 vs 2.83 bits) are all low, and the lists ignore each user's genre mix (KL 1.88).

## Sources

- [Koren, Bell, Volinsky: Matrix Factorization Techniques for Recommender Systems (IEEE Computer 2009)](https://datajobs.com/data-science-repo/Recommender-Systems-%5BNetflix%5D.pdf)
- [Hu, Koren, Volinsky: Collaborative Filtering for Implicit Feedback Datasets (ICDM 2008)](http://yifanhu.net/PUB/cf.pdf)
- [Sarwar et al.: Item-Based Collaborative Filtering Recommendation Algorithms (WWW 2001)](https://files.grouplens.org/papers/www10_sarwar.pdf)
- [Linden, Smith, York: Amazon.com Recommendations, Item-to-Item Collaborative Filtering (2003)](https://www.cs.umd.edu/~samir/498/Amazon-Recommendations.pdf)
- [Covington, Adams, Sargin: Deep Neural Networks for YouTube Recommendations (RecSys 2016)](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)
- [Yi et al.: Sampling-Bias-Corrected Neural Modeling for Large Corpus Item Recommendations (RecSys 2019)](https://research.google/pubs/sampling-bias-corrected-neural-modeling-for-large-corpus-item-recommendations/)
- [Li, Chu, Langford, Schapire: A Contextual-Bandit Approach to Personalized News Article Recommendation (arXiv)](https://arxiv.org/abs/1003.0146)
- [Dacrema, Cremonesi, Jannach: Are We Really Making Much Progress? (RecSys 2019, arXiv)](https://arxiv.org/abs/1907.06902)
- [Google ML course: collaborative filtering, WALS and cold start](https://developers.google.com/machine-learning/recommendation/collaborative/summary)
- [Rendle et al.: BPR, Bayesian Personalized Ranking from Implicit Feedback (UAI 2009, arXiv)](https://arxiv.org/abs/1205.2618)
- [Cheng et al.: Wide and Deep Learning for Recommender Systems (2016, arXiv)](https://arxiv.org/abs/1606.07792)
- [Wang et al.: DCN V2, Improved Deep and Cross Network (arXiv)](https://arxiv.org/abs/2008.13535)
- [Zhao et al.: Recommending What Video to Watch Next, a Multitask Ranking System (RecSys 2019)](https://research.google/pubs/recommending-what-video-to-watch-next-a-multitask-ranking-system/)
- [Hidasi et al.: Session-based Recommendations with Recurrent Neural Networks (ICLR 2016, arXiv)](https://arxiv.org/abs/1511.06939)
- [Kang, McAuley: Self-Attentive Sequential Recommendation (ICDM 2018, arXiv)](https://arxiv.org/abs/1808.09781)
- [Sun et al.: BERT4Rec, Sequential Recommendation with Bidirectional Transformers (CIKM 2019, arXiv)](https://arxiv.org/abs/1904.06690)
- [Chapelle, Li: An Empirical Evaluation of Thompson Sampling (NeurIPS 2011)](https://papers.nips.cc/paper/4321-an-empirical-evaluation-of-thompson-sampling)
- [Li, Chu, Langford, Wang: Unbiased Offline Evaluation of Contextual-bandit-based News Article Recommendation (WSDM 2011, arXiv)](https://arxiv.org/abs/1003.5956)
- [Krichene, Rendle: On Sampled Metrics for Item Recommendation (KDD 2020)](https://research.google/pubs/on-sampled-metrics-for-item-recommendation/)
- [Rendle, Krichene, Zhang, Anderson: Neural Collaborative Filtering vs. Matrix Factorization Revisited (arXiv)](https://arxiv.org/abs/2005.09683)
- [Steck: Calibrated Recommendations (RecSys 2018, Netflix Research)](https://research.netflix.com/publication/calibrated-recommendations)
- [Carbonell, Goldstein: The Use of MMR, Diversity-Based Reranking (SIGIR 1998)](https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf)
- [Google ML course: re-ranking for freshness, diversity and fairness](https://developers.google.com/machine-learning/recommendation/dnn/re-ranking)
- [Zhou et al.: Solving the Apparent Diversity-Accuracy Dilemma of Recommender Systems (PNAS 2010, arXiv)](https://arxiv.org/abs/0808.2670)
