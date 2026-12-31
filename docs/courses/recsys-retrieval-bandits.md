# Recommender retrieval: two towers, sequences and bandits

Inside the first stage of a recommender: training two towers (softmax, temperature, sampled negatives), serving them with MIPS, multi-interest and generative retrieval, sequence losses, bandits and off-policy learning.

Search and retrieval · Advanced · 14 lessons · about 190 minutes · https://devdump.katkode.com/courses/recsys-retrieval-bandits

Why it matters: Large recommenders retrieve candidates with learned embeddings and balance exploration with exploitation.

Prerequisites: [Recommender systems and cold start](https://devdump.katkode.com/courses/recommender-systems.md)

## What you will learn

- Explain where the softmax gradient goes, and how temperature concentrates it on hard negatives
- Measure the bias of sampled softmax, and explain why logQ makes it consistent but not unbiased
- Choose batch, mixed, hard and uniform negatives, and avoid accidental hits and false negatives
- Serve two towers correctly: the MIPS transform, index snapshots, and version skew between the query tower and the index
- Compare multi-interest, tree and semantic-ID retrieval, and compare sequence losses (BCE vs softmax vs gBCE)
- Compute regret for greedy, epsilon-greedy, UCB1 and Thompson sampling, and use bandits with shared features
- Estimate the value of a new policy from logs with IPS, SNIPS, DM and doubly robust estimators
- Explain off-policy REINFORCE with a top-K correction, and how exploration breaks feedback loops

## Lesson 1: What retrieval must get right: recall under a latency budget

Picture a catalog of ten films. If the ranker could score all of them for Ana, its top three would be Space2, Heist2 and Rom2. Retrieval runs first and sends only four candidates to the ranker: Space2, Space3, Heist2 and Docu. Rom2 is not among them. No ranker, however clever, can show an item that never reached it.

*Recommender systems and cold start* introduced the two-stage split itself (candidate generation, then ranking). This course goes inside the first stage. You will see how we train, serve and explore retrieval models, and how we evaluate exploration policies from logs.

We judge retrieval by **recall**: of the items that should come out on top, how many made it into the K candidates? Facebook's embedding-based retrieval paper is Huang et al., KDD 2020 (the ACM SIGKDD Conference on Knowledge Discovery and Data Mining). The paper defines recall@K for one query as the share of its target results found in the top K. The authors evaluate recall@K with nearest neighbour search over the whole index, averaged over 10,000 search sessions. Google Play's retrieval team (Yang et al., WWW 2020) calls recall the main optimization objective of the retrieval phase.

Precision matters less here. The ranker will push the junk down, as long as the good items are present.

$$
\text{recall@}K=\frac{\lvert\,\text{top-}K\text{ retrieved}\;\cap\;\text{targets}\,\rvert}{\lvert\,\text{targets}\,\rvert}
$$
*The targets can come from a held-out log of clicked items. They can also be the items that a slower, better model would rank on top.*

Why not let the ranker do everything? The reason is speed: retrieval must touch millions of items in milliseconds. A two-tower model (one neural network, or tower, for queries and one for items) makes that speed possible. The model scores each item with a dot product between a query vector and a precomputed item vector. So an approximate nearest neighbour (ANN) index can find the top K without scoring every item.

The price is a hard restriction: nothing in the score may depend on the user and the item *together*. Rankers use features such as "how many videos from this channel has this user watched". Retrieval cannot use exactly those features. For that reason, production systems run several retrieval sources in parallel and merge their results.

**Animation: Several retrieval sources feed one ranker**
1. Google Play's app recommender runs multiple candidate generation modules, both hand-written rules and learned models, which together retrieve hundreds of apps for a reranking model.
2. Each source is cheap per item and blind to some signal. The two-tower ANN source scores millions of items with one dot product each.
3. Candidates are merged and de-duplicated before ranking. An item missing from every source is lost here, silently: ranking metrics on the candidates cannot see it.
4. Only the ranker sees pair features. It orders a few hundred candidates and a few dozen reach the screen.

How large must K be? The answer depends on how well the cheap score agrees with the ranker. Here is a synthetic check with 10,000 items and 500 users. For each user, the ranker's score is random normal. The retrieval score is that score plus independent noise of standard deviation $\sigma$.

With $\sigma = 0.5$, the two scores correlate at 0.89. With $\sigma = 1$, they correlate at 0.71. We measure what share of the ranker's top 10 survives a top-K retrieval cut.

**Animation: Share of the ranker's top 10 that survives retrieval**
1. Retrieval correlates 0.89 with the ranker (sigma = 0.5). Passing 100 candidates keeps 91 percent of the ranker's top 10; 10 candidates keep only 42 percent.
2. Correlation 0.71 (sigma = 1). Now K = 100 keeps 52 percent and K = 1000 keeps 93 percent. A weaker retriever needs a much larger candidate set, which costs ranker time.

**Predict:** A retriever whose scores correlate 0.71 with the ranker must keep about 90 percent of the ranker's top 10. Roughly how many candidates must it pass?

*Answer:* Between 500 and 1000: 84 percent survive at K = 500 and 93 percent at K = 1000. If you improve the correlation to 0.89, K = 100 already gives 91 percent. A better retrieval model allows a smaller K. A smaller K saves ranker compute on every request.

> **warn:** Later stages cannot see retrieval failures. If you evaluate a ranker only on the candidates it received, the ranker will look fine even when the best items never arrived. Measure retrieval recall on its own, against the whole index, as Huang et al. do.

> **key:** Retrieval maximizes recall at a cost of one dot product per item. That cost rule forbids user-item pair features. Systems merge several cheap sources so that each source covers what the others miss.

**Quiz:** Which feature cannot be used inside a two-tower retrieval score?
A. The user's country
B. The item's upload age
C. How many times this user watched this item's channel
D. A text embedding of the item's title

*Answer:* C. How many times this user watched this item's channel. Country is a query-tower feature. Upload age and the title embedding are item-tower features. A count over this user and this channel depends on both sides at once. So you cannot fold that count into precomputed item vectors. The count belongs in the ranker.

**Quiz:** Retrieval recall@100 of the ranker's top 10 is 52 percent. What does that tell you?
A. The ranker has a calibration error
B. Nearly half of what the ranker would pick never reaches it
C. The ANN index has a bug
D. Precision@100 is 52 percent

*Answer:* B. Nearly half of what the ranker would pick never reaches it. Recall here counts how many of the ranker's ideal picks are inside the candidate set. At 52 percent, the candidate set lacks almost half of the ranker's best items, whatever the ranker's own quality. An index bug is one possible cause, but the number does not say that.

## Lesson 2: The retrieval softmax: where the gradient goes, and temperature

Ana watched Space2. Ana's query vector has cosine similarity 0.9 with Space2. With four other films, the cosine similarities are 0.8 (Space1, the prequel), 0.5 (Heist), 0.1 (Docu) and -0.3 (Rom1). Suppose we train a two-tower model with a softmax over items. The model divides each similarity by a temperature $\tau$ (a positive number that scales the scores) to get **logits** $z_j = s_j/\tau$. Then it minimizes $-\log$ of the positive's softmax probability.

*Recommender systems and cold start* introduced the sampled version of this loss, and the embeddings course introduced the same InfoNCE form. Here we ask a sharper question: which items does one training step move, and by how much?

$$
L=-\log\frac{e^{z_+}}{\sum_j e^{z_j}},\qquad \frac{\partial L}{\partial z_j}=p_j-y_j,\qquad \frac{\partial L}{\partial s_j}=\frac{p_j-y_j}{\tau}
$$
*y is 1 for the positive and 0 otherwise; p is the softmax over logits.*

Read the gradient. The loss pulls the positive up with strength $1-p_+$. The loss pushes every negative j down with strength $p_j$, its current probability. So the negatives do not share the push equally. Negatives that the model already confuses with the positive take most of the push.

The $p_j$ sum to $1 - p_+$, so the pull on the positive equals the total push on the negatives. Wang and Liu (CVPR 2021) highlight this property.

Yang et al. write the same gradient as an expectation. The log-likelihood gradient is the positive's score gradient minus an average. That average is over the score gradients of items drawn from the model's own distribution. Sampled training estimates this expectation over the full catalog. Sampled training is the subject of the next lesson.

$$
\nabla_\theta\log P(y\mid x)=\nabla_\theta s(x,y)-\mathbb{E}_{j\sim P(\cdot\mid x)}\big[\nabla_\theta s(x,j)\big]
$$

**Animation: Share of the negatives' push that each negative receives**
1. tau = 1. Logits are just the cosines. The prequel gets 39 percent of the push, but even Rom1, already far below, still gets 13 percent. Loss 1.202.
2. tau = 0.2. The prequel now takes 80 percent; Docu and Rom1 together get 2.7 percent. Loss 0.567.
3. tau = 0.05. Almost the whole update (99.8 percent) hits the single hardest negative. Loss 0.127.

Wang and Liu call the softmax contrastive loss **hardness-aware**. The penalty on each negative grows with $\exp(s_j/\tau)$, and the temperature sets how sharply the penalty concentrates. A small $\tau$ focuses on the nearest negatives, also called hard negatives. As $\tau$ grows, the focus fades. In the limit, the loss treats every negative alike. Wang and Liu describe a **uniformity-tolerance dilemma**: a low temperature spreads embeddings evenly, but it also pushes apart items that are truly similar.

Yi et al. (RecSys 2019) found that normalizing the tower outputs improved trainability, and so improved retrieval quality. They also found that you must tune $\tau$. They report runs from 0.025 to 0.14, and they used 0.05 in their YouTube live test.

**Animation: Softmax weight of one negative as its similarity rises**
1. tau = 1: a gentle slope. A negative at similarity 0.8 gets probability 0.28 and one at 0 still gets 0.15.
2. tau = 0.2: weight rises steeply near the positive: 0.01 at similarity 0, 0.11 at 0.5, 0.37 at 0.8.
3. tau = 0.05: only negatives close to the positive count: 0.12 at 0.8, 0.02 at 0.7, and essentially 0 below that.

**Predict:** At tau = 0.05, nearly all of the update pushes Space1 away from Ana's vector. Space1 is the prequel of Space2, the film that Ana watched. What is the risk?

*Answer:* Ana would probably also enjoy Space1. So Space1 is an unlabeled positive, or **false negative**. A low temperature spends almost the whole step to separate two items that should stay close. This risk is the tolerance side of Wang and Liu's dilemma. It is also the reason that hard negatives need care (lesson 4).

> **warn:** Once you normalize the vectors, temperature is not cosmetic. Cosines lie in [-1, 1], so logits lie in $[-1/\tau, 1/\tau]$. At $\tau = 1$, the most and least similar items differ in probability by at most a factor $e^{2} \approx 7.4$. So the model cannot express a confident ranking over millions of items.

> **key:** The loss pushes each negative in proportion to its current softmax probability. Temperature decides how concentrated that push is. A low tau trains on the hardest negatives. A high tau spreads the update over all negatives.

**Quiz:** In a softmax retrieval loss, which negative gets the largest gradient on a given step?
A. The one the model currently scores highest
B. The most popular item
C. A random one, equally on average
D. The one with the largest embedding norm

*Answer:* A. The one the model currently scores highest. The push on negative j is p_j, its softmax probability under the current model. So the loss pushes hardest on the highest-scoring negative. Popularity matters only through how often the sampler picks an item, and the next lesson covers that topic.

**Quiz:** With normalized embeddings, you lower tau from 0.2 to 0.05. What changes in training?
A. Nothing, since normalization fixes the scale
B. Updates spread more evenly over all negatives
C. The loss can no longer decrease
D. Updates concentrate on the hardest negatives, raising the risk of pushing away near-duplicates

*Answer:* D. Updates concentrate on the hardest negatives, raising the risk of pushing away near-duplicates. Division by a smaller tau widens the logit range. So the softmax over negatives peaks at the most similar ones. That peak sharpens the ranking. But false negatives (similar items the user would like) then absorb most of each step.

## Lesson 3: Sampled softmax: measuring its bias and what logQ fixes

The full softmax needs a sum over every item for every training example. That sum costs millions of dot products per step. **Sampled softmax** keeps the positive and $m$ negatives drawn from a proposal distribution $q$. It also corrects the logit of each sampled negative for how often the sampler picks that negative. In Blanc and Rendle's notation (2018), a negative drawn with probability $q_j$ gets the logit $o_j - \ln(m q_j)$. The positive keeps its logit.

The correction is the logQ trick from *Recommender systems and cold start*. Is the corrected loss right? The gradient of that loss with respect to logit $o_i$ is the probability mass that the sampled softmax puts on item i, minus the label. So the test is simple. On average over samples, does the sampled loss put the same mass on each item as the full softmax does?

$$
o'_k=\begin{cases}o_{\text{pos}} & k=0\\ o_{s_k}-\ln(m\,q_{s_k}) & k=1..m\end{cases},\qquad \mathbb{E}\Big[\sum_k \mathbb{1}[s_k=i]\,p'_k\Big]\overset{?}{=}p_i
$$

Blanc and Rendle prove the answer. The sampled gradient is an unbiased estimate of the full gradient **if and only if** $q_i \propto \exp(o_i)$. In other words, the sampler must be the model's own softmax. Every other sampler gives a biased gradient. With the logQ correction, the bias goes to zero only as $m$ grows without bound.

Let us measure the bias. We use six items: Space2 (the positive), Space1, Heist, Docu, Rom2 and Rom1. Their logits are 2.0, 1.5, 1.0, 0.5, 0.0 and -0.5. We draw negatives with replacement from the five non-positive items by popularity: 0.05, 0.10, 0.15, 0.25, 0.45. So Rom1, the item this user likes least, is the most popular.

For $m \le 4$, the expected masses are exact sums over all samples. For larger $m$, they are averages of 200,000 samples.

**Animation: Mass each item receives: full softmax vs sampled estimates**
1. The target: the full softmax over all six items. This is the push each negative should receive in expectation.
2. Popularity sampler, m = 4, no correction. Rom1 gets 0.094 instead of 0.034 and Space1 only 0.058: popular items are pushed down far too hard. Total error 0.561.
3. Same sampler with the logQ correction. Closer, but still biased at m = 4: total error 0.286.
4. Correction and m = 64: total error falls to 0.025, and to 0.006 at m = 256. Consistent, not unbiased.
5. Uniform sampler with correction, m = 4: error 0.068, better than popularity because uniform is closer to this user's softmax.
6. Sampler equal to the softmax over negatives, with correction: exact even at m = 1, as the theorem says.

```
import numpy as np
o = np.array([2.0, 1.5, 1.0, 0.5, 0.0, -0.5])  # logits, item 0 = positive
p = np.exp(o) / np.exp(o).sum()                # full softmax
q = np.array([.05, .10, .15, .25, .45])        # sampler over items 1..5
rng = np.random.default_rng(0)

def push(m, correct, n=200_000):
    """Average softmax mass the sampled loss puts on each item."""
    S = rng.choice(5, size=(n, m), p=q)         # m negatives per example
    adj = o[S + 1] - (np.log(m * q[S]) if correct else 0)
    z = np.concatenate([np.full((n, 1), o[0]), adj], 1)
    w = np.exp(z - z.max(1, keepdims=True))
    w /= w.sum(1, keepdims=True)
    est = [w[:, 0].mean()]
    est += [(w[:, 1:] * (S == c)).sum(1).mean() for c in range(5)]
    return np.round(est, 3)

print("full   ", np.round(p, 3))
print("m=4 raw", push(4, False))
print("m=4 lnQ", push(4, True))
print("m=64lnQ", push(64, True))
```
*The script prints four lines. Full: [0.414 0.251 0.152 0.092 0.056 0.034]. m=4 raw: [0.607 0.058 0.079 0.078 0.084 0.094]. m=4 lnQ: [0.513 0.124 0.136 0.106 0.073 0.047]. m=64 lnQ: [0.422 0.239 0.153 0.094 0.057 0.035]. Small differences from the figure are Monte Carlo noise.*

**Predict:** Without the correction, what happens as m grows from 4 to 256 with the popularity sampler?

*Answer:* The error gets worse, not better. The positive's mass falls from 0.607 to 0.022, while Rom1's mass rises to 0.212 (the truth is 0.034). Without the correction, each extra draw of a popular item adds another full copy of its logit to the denominator. So the loss turns into a different objective, and popular negatives dominate that objective. More samples help only after you correct the logits.

Two practical rules follow.

1. The correction must use the true probability with which the sampler picked each column (each candidate in the logits matrix). For in-batch negatives (the positives of other examples in the batch), that probability is the item frequency (Yi et al.'s streaming estimate). For mixed sources, it is the mixture probability (next lesson). TensorFlow Recommenders' [Retrieval task](https://www.tensorflow.org/recommenders/api_docs/python/tfrs/tasks/Retrieval) takes a `candidate_sampling_probability` argument for exactly this purpose. [Keras RS](https://keras.io/keras_rs/api/retrieval_layers/), its Keras 3 counterpart, has a `SamplingProbabilityCorrection` layer.
2. The closer the sampler is to the model's own softmax, the smaller the bias at a fixed m. For this reason, Blanc and Rendle build samplers from kernels that approximate the softmax. Hard-negative mining is a cruder step in the same direction.

> **warn:** logQ makes sampled softmax consistent (the bias goes to zero as m grows), not unbiased. At small m, the gradient still has a bias toward what the sampler over-represents or under-represents. So compare sampling setups at the m that you will use in training.

> **key:** The sampled-softmax gradient is unbiased only when you draw negatives from the model's own softmax. With any other sampler, subtract ln(m q) from the logit of each negative. The bias then shrinks as m grows. The bias shrinks faster when q is closer to the softmax.

**Quiz:** Which sampling distribution makes the sampled-softmax gradient unbiased at every sample size m?
A. Uniform over the catalog
B. Item popularity
C. Proportional to exp of the model's current logits
D. Any distribution, once you apply logQ

*Answer:* C. Proportional to exp of the model's current logits. Blanc and Rendle's theorem says: unbiased if and only if q is proportional to exp(o). With that sampler, every corrected negative logit equals the same constant. The expected mass on each item then equals its full softmax probability exactly. logQ with other samplers is only consistent.

**Quiz:** A team removes the logQ correction from popularity-sampled negatives and raises m from 100 to 10,000, hoping to approach the full softmax. What happens?
A. It converges to the full softmax
B. It moves further from it and over-penalizes popular items
C. Nothing changes, because m cancels
D. Training diverges immediately

*Answer:* B. It moves further from it and over-penalizes popular items. Without the correction, the denominator fills with copies of popular items. The number of copies follows their sampling rate, not their softmax weight. Our toy example shows the error growing from 0.561 at m = 4 to 0.942 at m = 256.

## Lesson 4: Choosing negatives: batch, mixed, hard and accidental hits

Here is a batch of four training pairs: (Ana, Space2), (Ben, Heist), (Cal, Space2), (Dee, Rom1). With **in-batch negatives**, the model scores Ana's positive Space2 against the other items in the batch. Those other items are the positives of the other examples. But one of them is Cal's Space2, the same item. So Ana's positive appears in Ana's own denominator as a negative.

TensorFlow Recommenders (TFRS) calls this case an **accidental hit** (an in-batch negative with the same id as the positive). TFRS offers `remove_accidental_hits` to mask accidental hits. They are the smallest problem with batch negatives. Yang et al. (WWW 2020, Google Play) name two bigger ones.

**Selection bias.** In-batch negatives follow the same distribution as the training positives. So an item with no user feedback never appears in a batch. The model never uses that item as a negative. The model has no reason to score fresh or long-tail items low, even bad ones.

**No control.** The data fixes the effective sampler, and you cannot tune it.

Their fix is **mixed negative sampling** (MNS). For every batch, also draw B' items uniformly from the whole index. Use them as extra negatives for every query. The logits matrix grows from B x B to B x (B + B'). The labels stay on the diagonal, and the logQ correction uses the mixture probability.

$$
q_j=\frac{B\,f_j+B'/N}{B+B'}
$$
*f_j is the item's frequency in the training stream. N is the number of items in the index. When you tune B', q moves between the item-frequency (unigram) distribution and the uniform one.*

**Animation: Labels of a batch with mixed negatives**
1. Plain in-batch training: 4 queries by 4 batch items, positives on the diagonal. Every negative column is some other query's positive.
2. MNS appends B' = 2 items drawn uniformly from the index (a junk app and a brand-new app). They are negatives for every row, so items without feedback finally get pushed down.
3. Accidental hits: Ana's and Cal's positives are the same item, so each one's positive appears as the other's negative. Masking those cells removes the false push.

Yang et al. report recall on Google Play app retrieval. They train on 30 days and test on the 31st. They average over 7 such windows and use 2048 effective negatives for every model. The two-tower model with batch negatives did *worse* than the older production model without content features. The authors also saw many irrelevant tail apps in the results of that model. MNS beat both models.

Next, they swept B' with B = 1024 fixed (more negatives than the 2048 above). Recall@10 peaked at B' = 8192 (0.4780) and dropped at 12,000 (0.4589). Too many uniform negatives push the sampler away from the serving distribution.

**Animation: Google Play retrieval recall (Yang et al., Table 1)**
1. Recall@10. Batch negatives lose to the older sampled-softmax MLP even though the two-tower model also sees app content.
2. Recall@50: the gap widens to 0.10 between batch negatives and MNS.
3. Recall@100: 0.7287 with batch negatives versus 0.8590 with MNS.

We can reproduce the mechanism on synthetic data. The data has 900 good items in 5 genres with skewed popularity. It also has 100 junk items that nobody ever clicks, but whose content features look like the hits (for example, clickbait). A linear item tower adds embeddings for genre, a style feature, the item ID and a junk flag. The queries are user embeddings. Training uses in-batch softmax with logQ correction (B = 256, 3000 steps, 3 seeds).

**Animation: Synthetic two-tower: batch negatives vs mixed negatives**
1. Recall@50 of a held-out click: 0.583 with batch negatives only, 0.650 with B' = 256 uniform negatives, 0.639 with B' = 1024.
2. Share of junk items in each user's top 50: 31 percent with batch negatives, 0 with MNS. Junk never appears in a batch, so the junk flag is never learned without uniform negatives.

**Hard negatives.** Huang et al. (Facebook search) found that random negatives were too easy. The people-search model returned results with the right name but ignored social features. So the team used online hard negative mining: they picked the highest-scoring other positives in the batch as negatives. That mining raised recall by 8.38 percent for people search, 7 percent for groups and 5.33 percent for events. They used at most two hard negatives per positive.

Offline mining from the model's own top results worked only with care. Samples from ranks 101 to 500 beat the hardest, top-ranked results. A mix of easy negatives kept helping, up to an easy to hard ratio of 100 to 1. TFRS's `num_hard_negatives` keeps only the largest-logit negatives.

**Predict:** Facebook's team tried impressions as the negatives: results that the system showed but users did not click. How do you expect recall to change, compared with random negatives?

*Answer:* Recall collapsed: the people model had an absolute 55 percent regression in recall. Shown-but-skipped results are hard cases that partly match the query. But the index holds mostly easy non-matches. If you train only on hard cases, the training data misrepresents the retrieval task. Also, users did not see many of the skipped items, or did not need them at that moment.

> **warn:** The hardest negatives are the most likely false negatives: near-duplicates, sequels, and items the user would like but has not found. Mix hard negatives with many easy ones. Skip the highest ranks. Mask accidental hits.

> **key:** Negatives define what retrieval learns to reject. Batch negatives never touch items without feedback. Add uniform negatives (MNS) for coverage and a few semi-hard ones for precision. Correct every column with its true sampling probability.

**Quiz:** Why can batch negatives never demote a newly uploaded junk item?
A. Its embedding stays frozen
B. logQ cancels its gradient
C. The loss clips its logit
D. It has no positives in the training stream, so it never appears in a batch

*Answer:* D. It has no positives in the training stream, so it never appears in a batch. In-batch negatives are the positives of other examples. An item that nobody has interacted with is never anyone's positive. That item never becomes a candidate column and never receives a push. Negatives sampled uniformly from the index fix that problem.

**Quiz:** In Facebook's offline hard negative mining, which candidates made the best negatives?
A. The top 10 results
B. Results at ranks 101 to 500
C. Random items only
D. Shown but unclicked impressions

*Answer:* B. Results at ranks 101 to 500. Huang et al. compared rank positions. Ranks 101 to 500 gave the best recall. Those results are hard enough to teach, but not so hard that most of them are unlabeled positives. Random negatives remain necessary in the mix. Impression negatives regressed recall by 55 percent.

## Lesson 5: Serving two towers: MIPS, index refresh and version skew

Serving needs the items with the largest dot product $q \cdot x$. This search is **maximum inner product search** (MIPS). Many ANN indexes expect Euclidean or cosine distance. Those distances disagree with the inner product when item vectors have different lengths.

Here are four items: A = (1.0, 0.2), B = (2.0, 1.5), C = (0.6, 0.9), D = (-0.5, 2.2). The query is q = (1.0, 0.5). The inner products are A 1.10, B 2.75, C 1.05, D 0.60, so B wins. The Euclidean distances are A 0.30, C 0.57, B 1.41, D 2.27, so A is nearest. B wins the inner product mostly because B is long (norm 2.5).

*Vector search and ANN: HNSW, IVF, PQ and production indexes* explains how the indexes themselves work.

$$
P(x)=\Big[\tfrac{x}{M};\ \sqrt{1-\lVert x/M\rVert^2}\Big],\quad Q(q)=\Big[\tfrac{q}{\lVert q\rVert};\ 0\Big],\quad \lVert P(x)-Q(q)\rVert^2=2-\frac{2\,q\cdot x}{M\lVert q\rVert}
$$
*M is the largest item norm. Both transformed vectors have length 1.*

The fix is one extra coordinate.

1. Divide every item by M, so its norm is at most 1.
2. Append $\sqrt{1-\lVert x/M\rVert^2}$ to every item. Now every item has exactly unit length.
3. Append 0 to the normalized query.

For two unit vectors, the squared distance is $2 - 2P\cdot Q$. Also, $P \cdot Q = q\cdot x/(M\lVert q\rVert)$, a positive constant times the inner product. So the nearest item in the new space has the largest inner product in the old space.

Bachrach et al. used an equivalent transform, without the rescaling, to speed up the Xbox recommender. The scaled form shown here is Neyshabur and Srebro's SIMPLE-LSH (ICML 2015). If the towers normalize their outputs, as Yi et al. do, inner product and cosine are the same. Then you need no transform.

**Animation: Order of A, B, C, D under three measures**
1. Inner product with q: B is the best match at 2.75.
2. Plain Euclidean distance: A is nearest (0.30) and B only third. An L2 index would return the wrong item first.
3. After the transform (M = 2.5) B is nearest at 0.18, then A 1.10, C 1.12, D 1.25: the inner-product order exactly.

```
import numpy as np
X = np.array([[1.0, 0.2], [2.0, 1.5], [0.6, 0.9], [-0.5, 2.2]])  # items A B C D
q = np.array([1.0, 0.5])
names = np.array(list("ABCD"))

print("by inner product:", names[np.argsort(-(X @ q))])
print("by L2 distance:  ", names[np.argsort(np.linalg.norm(X - q, axis=1))])

M = np.linalg.norm(X, axis=1).max()             # largest item norm
Xs = X / M                                      # now every norm <= 1
P = np.hstack([Xs, np.sqrt(1 - (Xs**2).sum(1, keepdims=True))])
Q = np.append(q / np.linalg.norm(q), 0.0)       # query gets a 0
print("after transform: ", names[np.argsort(np.linalg.norm(P - Q, axis=1))])
```
*Output: by inner product: [B A C D]; by L2 distance: [A C B D]; after transform: [B A C D].*

With unnormalized dot products, an item's norm acts as a per-item boost that applies to every query. Quantized MIPS indexes also need care with that norm. *Product quantization (PQ)* teaches anisotropic quantization (ScaNN).

**The index is a snapshot.** Yi et al. describe YouTube's pipeline:

1. Periodically select candidate videos.
2. Run the item tower over them.
3. Train a quantized MIPS index.

The index held about 10 million videos. The pipeline rebuilt the index every few hours. The index typically covered more than 90 percent of training examples. A video uploaded after the last build cannot come from this source until the next build. That gap is why fresh items need their own source.

**Version skew** means that the query tower and the item index come from different model versions. Rotate both towers by the same orthogonal matrix, and every score stays the same. So two training runs can arrive at equally good but completely different coordinate systems.

We ran a check with 32-dimensional random vectors, 5000 items and 300 queries. Model B is model A rotated. B's queries against B's index reproduce A's top 10 exactly (largest score difference 3e-14). B's queries against A's index give recall@10 of 0.002, which is what random guessing gives (10 / 5000).

Yi et al. avoid version skew by shipping one artifact. They build the serving model by stitching the query tower and the index together.

**Animation: Recall@10 against model A's true top 10**
1. Same model on both sides works whichever coordinate system it uses. Mixing a query tower from one run with an index from another is no better than random.

**Predict:** A team retrains the towers every night but rebuilds the item index once a week, on Sundays. What does retrieval look like on Tuesday?

*Answer:* Retrieval from this source is close to random. Tuesday's query tower comes from a different training run than Sunday's item vectors. The two spaces are unrelated, unless retraining starts from the previous checkpoint and drifts only a little. The other sources still fill the page, and that can hide the failure. Version the query tower and index together, and swap them atomically.

> **warn:** Never refresh the query tower and the item index independently. Treat them as one versioned unit. Deploy and roll back the two together. Check recall when either one changes.

> **key:** MIPS reduces to nearest neighbour search with one extra coordinate. When the towers normalize their outputs, MIPS needs no extra coordinate at all. The index is a periodic snapshot of one model version. So fresh items need another source, and queries must come from the same version.

**Quiz:** Why does a plain Euclidean ANN index return the wrong items for unnormalized two-tower vectors?
A. Close in Euclidean distance is not the same as largest inner product when item norms differ
B. ANN indexes cannot store negative values
C. Inner products are not symmetric
D. Quantization always flips the order

*Answer:* A. Close in Euclidean distance is not the same as largest inner product when item norms differ. The squared distance is the squared norm of x, minus twice the inner product, plus the squared norm of q. With unequal item norms, a short item near q can beat a long item with a larger inner product. In our example, A beat B. The extra coordinate makes all norms equal.

**Quiz:** You serve the query tower from training run 7 against an index from the item tower of run 6, an independent run. What recall do you expect?
A. About the same as run 7 alone
B. Slightly lower, because of drift
C. Around random-level
D. Higher, because of ensembling

*Answer:* C. Around random-level. Any rotation of both towers leaves the softmax loss unchanged. So independent runs learn unrelated coordinate systems. Dot products across them have no meaning. Our rotated-model check gave 0.002, the random rate.

## Lesson 6: One vector is not enough: multi-interest retrieval

A user watched three sci-fi films and three cooking shows. Put the items on a circle, with sci-fi near 0 degrees and cooking near 90 degrees. The average of the six history vectors is a user vector at 47 degrees, between the two interests. The top four items by dot product are Travel (0.724), News (0.723), Cars (0.719) and Garden (0.717). None of them matches either interest. Every sci-fi and cooking title in the catalog scores lower.

One vector must compress every interest into a single direction. Li et al. describe **MIND** (Alibaba's Tmall, 2019). They argue that one vector is a bottleneck for users with diverse interests. So MIND represents each user with several vectors instead.

**Animation: Scores for ten catalog items: one user vector vs two**
1. The average of the history points between the two interests. Generic items in that direction win; Space3 scores 0.496 and Ramen 0.545.
2. Two interest vectors, one per cluster of the history, and the score is the max over them. Ramen, Tacos, Space3 and Aliens now lead at about 0.99; the generic items fall to 0.74 to 0.82.

MIND builds the interest vectors with **dynamic routing**, a method borrowed from capsule networks (networks that group neurons into vectors called capsules). Dynamic routing works in a loop:

1. Assign each behavior softly to the interest capsules.
2. Recompute the assignment weights from how well each behavior agrees with each capsule.
3. Repeat for a few iterations.

At the end, each capsule is a soft cluster of related behaviors. The number of interests adapts to the length of the history, so a user with few behaviors gets one vector.

At serving time, each interest vector does its own ANN lookup. The score of an item is its best match over the interests. With K = 1, MIND reduces to the single-vector YouTube candidate generator.

$$
K'_u=\max\big(1,\min(K,\log_2\lvert I_u\rvert)\big),\qquad f(u,i)=\max_{1\le k\le K'_u} e_i^{\top}v_u^{(k)}
$$
*Here I_u is the user's behavior set, and K is the maximum number of interests. The item embedding is e_i, and v_u^(k) is the k-th interest vector.*

Training needs one user vector for each target item. MIND gets this vector with **label-aware attention**: the target item attends over the interest vectors. The weights come from a softmax over powered dot products, $\text{softmax}(\text{pow}(V_u^{\top}e_i, p))$. As p grows, the attention comes closer to picking the single best-matching interest. The authors found that hard attention converged faster. Cen et al.'s ComiRec (KDD 2020) takes the argmax interest for the target during training.

Our toy used two cluster means as a simplified stand-in for routing. The real models learn the vectors end to end.

Retrieving K lists raises a question: how do you merge them? ComiRec's **aggregation module** picks the final N items from the K x N retrieved items. The module works greedily and maximizes accuracy plus a diversity bonus. In the bonus, $g(i,j)$ is 1 when two items have different categories.

With $\lambda = 0$, the module is the plain max-score merge. A larger $\lambda$ trades accuracy for a more varied list. This is the same trade-off as in the re-ranking lesson of *Recommender systems and cold start*.

$$
Q(u,S)=\sum_{i\in S} f(u,i)+\lambda\sum_{i\in S}\sum_{j\in S} g(i,j)
$$

**Predict:** Deep Interest Network (DIN) also handles diverse interests: each candidate item attends over the user's history. Why do MIND's authors say that DIN suits ranking but not retrieval?

*Answer:* In DIN, the user representation depends on the candidate. So there is no single query vector to send to an ANN index. You would need one pass per item, over millions of items. MIND computes its interest vectors from the history alone, which decouples the user side from the item side. So the system can look up each vector once.

> **warn:** K interest vectors mean K ANN lookups and a merge for each request. The candidate budget is also split across the interests. Give the dominant interest its share, or minor interests crowd out the main one.

> **key:** An averaged user vector points between interests and retrieves generic items. Multi-interest models (MIND, ComiRec) keep several user vectors and look up each one. They score an item by its best match and merge the lists, with an optional diversity term.

**Quiz:** Why does DIN-style target attention not work in the retrieval stage without changes?
A. It needs too much training data
B. The user vector depends on the candidate, so you cannot precompute it for one ANN lookup
C. It only works with categorical features
D. GPUs cannot compute attention

*Answer:* B. The user vector depends on the candidate, so you cannot precompute it for one ANN lookup. Target attention recomputes the user representation for each candidate item. Retrieval needs a fixed query vector before it searches the index. MIND's interest vectors depend only on the history, which keeps the two sides separate.

**Quiz:** MIND has a maximum of K = 4 interests and sees a user with 8 behaviors. How many interest vectors does the formula give?
A. 1
B. 2
C. 3
D. 4

*Answer:* C. 3. log2 of 8 is 3, which is below K = 4 and above 1. So the user gets 3 interest vectors. A user with 2 behaviors would get 1, and a user with 100 would get the cap of 4.

## Lesson 7: Retrieval without a vector index: trees and semantic IDs

Two-tower retrieval forces the score to be a dot product, so that an index can search it. Another route also avoids scoring every item, but without that restriction. Organize the items in a hierarchy, walk down it, and score only a few nodes per level.

Tiny example: 8 items are the leaves of a binary tree. One user's preferences for them are 0.02, 0.10, 0.30, 0.05, 0.01, 0.25, 0.20 and 0.07. We want the top 2.

Zhu et al.'s **Tree-based Deep Model** (TDM, KDD 2018, Taobao display advertising) requires a **max-heap-like** tree. In this tree, a parent's preference equals the largest preference among its children, divided by a per-level normalizer $\alpha^{(j)}$. The normalizer makes each level sum to 1. The normalizer does not change the order within a level. So the ancestors of the k best leaves are always among the k best nodes of their level.

A **beam search** keeps the top k nodes at each level and expands only their children. On a max-heap-like tree, this beam search finds the top k leaves. The trained model only approximates the max-heap property, so in practice the beam can still miss good leaves. Two things reduce that risk: a wider beam, and learning the tree jointly with the model (Zhu et al., NeurIPS 2019).

A model trained per level to order nodes does the scoring. The model may be any network that takes user features and a node embedding, not only a dot product. At each level, the positives are the ancestors of items that the user interacted with. TDM samples the negatives from the same level.

$$
P^{(j)}(n\mid u)=\frac{\max_{n_c\in\text{children}(n)}P^{(j+1)}(n_c\mid u)}{\alpha^{(j)}}
$$

**Animation: Beam search with k = 2 on a max-heap tree**
1. Leaf preferences for one user, and each parent as the max of its two children (normalizers omitted, since they do not change the order).
2. Level 1 has only two nodes, so both stay in the beam.
3. Score the 4 children and keep the best 2: nodes worth 0.30 and 0.25. The nodes at 0.10 and 0.20 are dropped with their leaves.
4. Score only the 4 leaves under the kept nodes. The top 2 are 0.30 and 0.25, the true top 2 of all 8 leaves.

The toy scores 10 nodes to search 8 leaves, which is no saving. The payoff comes at scale. A binary tree over a million items has 20 levels. A beam of 100 scores about 2 x 100 nodes per level, roughly 4000 scores in total.

**Semantic IDs** take the same idea into a sequence model. Rajput et al.'s **TIGER** (NeurIPS 2023) gives each item a short tuple of codes from its content. The steps are:

1. Embed the title, price, brand and category with Sentence-T5 (a pre-trained sentence-embedding model).
2. Pass the embedding through an encoder.
3. Quantize the result with **residual quantization**.

The whole model is an RQ-VAE: an autoencoder trained so that its quantized code can reconstruct the input embedding. *Product quantization (PQ)* covers residual quantization. Residual quantization picks the nearest codeword at each level and quantizes the leftover at the next level. So the codes go from coarse to fine.

**Animation: Residual quantization by hand: 8 items, 2 levels of 3 codewords**
1. Level 0 codebook: (2, 0), (0, 2), (-2, -1.5). Each item takes its nearest codeword, which acts like a genre.
2. Level 1 quantizes the residual. Space1 = (2.1, 0.3) leaves (0.1, 0.3), nearest to (0, 0.4), so c1 = 0; reconstruction (2.0, 0.4), error 0.14.
3. Space1 and Space2 both get (0, 0): a collision. TIGER appends one more token to make IDs unique: (0,0,0) and (0,0,1).

TIGER's real setting uses a 32-dimensional latent and 3 levels with 256 codewords each. A fourth token resolves collisions. So the vocabulary has 1024 item tokens plus 2000 hashed user-ID tokens. A Transformer encoder-decoder of about 13 million parameters reads the user's history as a sequence of semantic-ID tokens. The model then **generates** the ID of the next item token by token, with beam search. A generated tuple may match no item, but the authors show that this case is rare.

Similar items share prefixes. So the model can recommend items with little or no interaction history, which random item IDs cannot do.

**Predict:** Space1 and Space2 share the prefix (0, 0), while Pasta starts with 1. Why does that help a model that generates IDs one token at a time?

*Answer:* The first token commits to a coarse region (here, sci-fi). Later tokens refine the choice within that region. So the beam search of the decoder is a walk down a learned hierarchy, like the TDM tree. Also, an item with few interactions still shares prefixes with similar, well-trained items. Those shared prefixes let the model generalize to the item.

> **warn:** Both methods tie retrieval to a structure: a tree or a codebook. A rebuild of the structure reassigns item positions or IDs, so you must retrain the scoring model to match. Generated IDs also need a lookup table to map them back to real items.

> **key:** Trees and semantic IDs replace one dot product per item with a few scores per level. TDM uses beam search down a max-heap tree. TIGER generates a coarse-to-fine item code token by token. In both methods, the scorer can be any model.

**Quiz:** Why can TDM's layer-wise beam search avoid losing the best leaves?
A. Each parent's preference is the max of its children's, so ancestors of the top leaves rank at the top of every level
B. The beam keeps every node
C. The model scores leaves before parents
D. The tree is balanced

*Answer:* A. Each parent's preference is the max of its children's, so ancestors of the top leaves rank at the top of every level. Suppose the scorer satisfies the max-heap property. Then a node is at least as preferred as its best descendant, up to a per-level constant. So the top k nodes of each level contain the ancestors of the top k leaves. A trained scorer only approximates this property. The tree does not need to be complete or binary.

**Quiz:** TIGER uses 3 codebooks of 256 codewords. How many distinct 3-token semantic IDs exist before the collision token?
A. 768
B. 65,536
C. 1024
D. 16,777,216

*Answer:* D. 16,777,216. Each level picks its code freely from 256 codewords, whatever the other levels picked, so the count is 256 x 256 x 256 = 16,777,216. 768 is the sum of the codebook sizes. 1024 is TIGER's vocabulary of item tokens (256 x 4 positions).

## Lesson 8: Training sequential recommenders: the loss matters most

*Recommender systems and cold start* introduced SASRec and BERT4Rec. SASRec uses causal self-attention over the history. BERT4Rec is bidirectional and learns by masking items. For years, papers reported that BERT4Rec beat SASRec. The architectures differ, but so do their losses. The difference in loss turned out to matter more.

Petrov and Macdonald (RecSys 2022) reviewed every paper that compared the two models. They found inconsistent results. With the default settings of the original code, they could not reproduce the published numbers of BERT4Rec. Training up to 30 times longer did reproduce them.

Klenitskiy and Vasilev (RecSys 2023) isolated the loss. BERT4Rec computes **cross-entropy over a softmax of all items**. SASRec computes **binary cross-entropy** (BCE) with one positive and one sampled negative per position. Train SASRec with the BERT4Rec loss, and SASRec significantly outperforms BERT4Rec in both quality and training speed.

SASRec can also keep negative sampling and still win, but only with far more than one negative. If you sample those negatives by popularity and not uniformly, the logQ correction of lesson 3 applies.

$$
L_{\text{BCE}}=-\log\sigma(s_+)-\log\big(1-\sigma(s_-)\big),\quad L_{\text{CE}}=-\log\frac{e^{s_+}}{\sum_{i\in I}e^{s_i}},\quad L_{\text{SCE}}=-\log\frac{e^{s_+}}{e^{s_+}+\sum_{j=1}^{k}e^{s_{j}}}
$$
*BCE with one sampled negative (SASRec), full softmax cross-entropy (BERT4Rec), and sampled softmax with k negatives.*

Why is one negative so harmful? The gSASRec paper by Petrov and Macdonald (RecSys 2023) answers with a calculation. Let $P(i)$ be the true probability that the user's next item is i. Let $\alpha$ be the **sampling rate**: the number of negatives per positive, divided by the number of non-positive items. A model trained to convergence with BCE does not learn $\sigma(s_i)=P(i)$. Instead, it learns the expression below with $\beta = 1$.

When $\alpha$ is tiny, the model predicts almost every plausible item near 1. The authors call this **overconfidence**.

$$
\sigma(s_i)=\frac{\beta\,P(i)}{\alpha-\alpha P(i)+\beta\,P(i)}
$$
*Theorem 5.1 of gSASRec. BCE is beta = 1; beta = alpha gives calibrated probabilities.*

Plug in numbers: a catalog of 10,000 items and 1 negative, so $\alpha = 1/9999 \approx 0.0001$. Items with true probability 0.001, 0.01 and 0.1 get predicted probabilities 0.909, 0.990 and 0.999. BCE squeezes the head of the ranking into the narrow band between 0.9 and 1. In that band, the positive term of the BCE loss barely produces gradient. So the model learns little about the order of the top items. With 256 negatives, $\alpha \approx 0.026$, and the same items get 0.038, 0.283 and 0.813.

**Animation: What BCE with sampled negatives converges to**
1. One negative in a 10,000-item catalog: every item above P = 0.001 is predicted above 0.9. Plain BCE and gBCE with t = 0.75 (beta 0.25) both overshoot the calibrated line.
2. 256 negatives: BCE now spreads the head across the range, and gBCE with t = 0.75 sits closer to the calibrated line.
3. t = 1 sets beta equal to the sampling rate, and gBCE lands exactly on the calibrated line for any k.

Their fix is **generalized BCE** (gBCE). gBCE raises the sigmoid of the positive to a power $\beta$, $-\log\sigma^{\beta}(s_+)$, and leaves the negatives unchanged. $\beta = 1$ is BCE, and $\beta = \alpha$ is fully calibrated. But $\alpha$ depends on the catalog and the number of negatives. So the authors set $\beta$ through a calibration parameter $t \in [0, 1]$: $\beta = \alpha\,(t(1-1/\alpha)+1/\alpha)$, which simplifies to $1 - t(1-\alpha)$.

gSASRec (more negatives plus gBCE) beat BERT4Rec by 9.47 percent NDCG@10 on MovieLens-1M. NDCG@10 (normalized discounted cumulative gain at 10) is a ranking-quality metric for the top 10 results. On Steam, gSASRec also needed 90.9 percent less training time. When the authors controlled for negative sampling, SASRec and BERT4Rec performed similarly.

**Predict:** SASRec trains with one negative per positive on a 10,000-item catalog. Two candidate items have true next-item probabilities 0.01 and 0.1. What probabilities does the converged model predict?

*Answer:* About 0.990 and 0.999. A tenfold difference in true probability becomes a difference of 0.009 in prediction, crowded against 1. That crowding is why one-negative BCE hurts top-k ranking, even though only the order of scores matters. There is little gradient left to sort the head.

> **warn:** Check the loss, the number of negatives and the training budget before you credit an architecture. Several published gaps between SASRec and BERT4Rec disappear when both models use the same loss and train to convergence.

> **key:** BCE with few sampled negatives converges to overconfident scores that crowd the top items near 1. Use a full or sampled softmax with many negatives. Or use gBCE, which calibrates the positive term with a beta between the sampling rate and 1.

**Quiz:** What did Klenitskiy and Vasilev show about SASRec and BERT4Rec?
A. Bidirectional attention is essential
B. With BERT4Rec's full-softmax loss, SASRec beats BERT4Rec in quality and speed
C. BERT4Rec wins at every loss
D. Both models fail on long sequences

*Answer:* B. With BERT4Rec's full-softmax loss, SASRec beats BERT4Rec in quality and speed. Their experiments swap only the loss. Trained with cross-entropy over all items, causal SASRec significantly outperforms BERT4Rec and trains faster. The earlier gap came largely from the one-negative BCE of SASRec.

**Quiz:** In gBCE, what does setting beta equal to the sampling rate alpha give?
A. Plain BCE
B. A model that predicts 1 for all items
C. Uniform scores
D. Calibrated probabilities, sigma(s_i) = P(i)

*Answer:* D. Calibrated probabilities, sigma(s_i) = P(i). With beta = alpha, the formula becomes alpha P / (alpha - alpha P + alpha P) = P. With beta = 1, it is ordinary BCE, which is overconfident. The calibration parameter t moves beta between those two ends.

## Lesson 9: Long user histories: target attention, SIM and HSTU

A user's history holds thousands of actions, but only a few matter for a given candidate. If the candidate is a cooking show, the cooking behaviors are relevant. The sci-fi behaviors mostly are not. Zhou et al.'s **Deep Interest Network** (DIN, KDD 2018, Alibaba) builds the user representation for each candidate. A small network scores each past behavior against the candidate ad. DIN then sums the behaviors with those weights, so the vector changes with the candidate.

DIN deliberately drops the softmax normalization of the weights. That way, the size of the result can reflect how strong the user's interest is. As lesson 6 noted, this **target attention** needs the candidate. So target attention belongs to ranking, where there are hundreds or thousands of candidates, not to retrieval. This lesson covers target attention because the same long histories feed the sequence retrievers of lesson 8. Also, HSTU, later in this lesson, serves both retrieval and ranking.

$$
v_U(A)=\sum_{j=1}^{H}a(e_j,v_A)\,e_j
$$
*Here e_j is the embedding of the j-th past behavior, and v_A is the embedding of candidate A. The function a is a learned activation unit. DIN does not normalize the weights to sum to 1.*

The cost grows with the history. Take an illustration with 64-dimensional embeddings and 1000 candidates per request. If you score every behavior against every candidate, a history of 1000 needs 64 million multiply-adds. A history of 54,000 needs 3.5 billion.

Pi et al.'s **Search-based Interest Model** (SIM, 2020, Alibaba) splits the work in two:

- A **General Search Unit** (GSU) cheaply pulls the top K behaviors relevant to the candidate out of the full history.
- An **Exact Search Unit** (ESU) runs precise attention over those K behaviors only.

If K were 200, the attention step in our illustration would shrink to 12.8 million multiply-adds.

**Animation: SIM: search the lifelong history, then attend to what was found**
1. The lifelong history (up to 54,000 behaviors in SIM) is far too long for exact attention per candidate.
2. Hard search: look up only the behaviors in the candidate's category. SIM stores them in a user behavior tree keyed by user, then category, then items.
3. The exact search unit attends over the top K behaviors with the candidate as the query, and the CTR model uses the result.

SIM offers two GSUs:

- **Hard search** keeps the behaviors from the candidate's category.
- **Soft search** uses maximum inner product search on learned embeddings.

Offline, the two GSUs returned highly similar behaviors, because in e-commerce the items in one category tend to be similar. Soft search was slightly better, but the authors deployed the simpler hard search.

SIM handled histories of up to 54,000 behaviors, 54 times longer than before. In Alibaba's display advertising, SIM raised CTR (click-through rate, the share of impressions that get a click) by 7.1 percent. SIM also raised RPM (revenue per mille, revenue per thousand impressions) by 4.4 percent.

Zhai et al.'s **HSTU** (ICML 2024, Meta) goes further. HSTU treats recommendation as **sequential transduction**: one Transformer-like encoder reads the stream of items and the user's actions on them. For ranking, the input interleaves items and actions. The model predicts the action on the next item from everything before it, so the task becomes target-aware.

HSTU replaces softmax attention with **pointwise** attention. Each score passes through SiLU, $x\,\sigma(x)$, with no normalization over the sequence. The authors give two reasons:

- The number of related past items is a strong signal of how intense a preference is. Softmax normalization hides that signal.
- Softmax suits non-stationary item vocabularies poorly.

**Animation: Pooled interest along the food axis: softmax vs pointwise attention**
1. History of one food item and nothing else. Simplified: one-hot food vectors, score 3 x the dot product with a food candidate. Softmax pooling gives 1.0, pointwise SiLU pooling 2.86.
2. History with five food items. Softmax pooling still gives exactly 1.0, since the weights renormalize, while pointwise pooling grows fivefold to 14.29.

HSTU also amortizes the cost per candidate. Its M-FALCON inference puts $b_m$ candidates into one forward pass. M-FALCON adjusts the attention masks so that the candidates do not see each other. For a history of length n, the cross-attention cost drops from $O(b_m n^2 d)$ to $O((n+b_m)^2 d)$. With $n = 2048$ and $b_m = 128$, that is about 113 times less work.

The authors report three more results:

- HSTU runs 5.3 to 15.2 times faster than standard Transformers that use the FlashAttention2 fused attention kernel, on sequences of 8192.
- A 1.5-trillion-parameter model improved online metrics by 12.4 percent.
- Quality scaled as a power law of training compute over three orders of magnitude.

**Predict:** Two users: one has a single cooking show in their history, and the other has five. With softmax-normalized target attention, does the pooled vector for a cooking candidate differ between them?

*Answer:* No. Softmax weights always sum to 1. So the average of one food vector equals the average of five identical ones: 1.0 on the food axis in our toy. The model cannot tell a passing interest from a strong one. DIN's unnormalized weights and HSTU's pointwise attention keep that count signal (2.86 versus 14.29).

> **warn:** Hard search is only as good as the category taxonomy. Some behaviors are relevant across categories, such as a camera and its lenses filed separately. Hard search drops those behaviors before the exact attention can see them. Soft search catches some of them at extra cost.

> **key:** Target attention weights the history by relevance to each candidate, so it lives in ranking. SIM keeps target attention affordable for lifelong histories: it searches first and attends second. HSTU puts target attention inside one sequence model, with unnormalized attention and batched candidates.

**Quiz:** Why does SIM split user modeling into a General Search Unit and an Exact Search Unit?
A. To train faster on GPUs
B. To avoid using item categories
C. Exact attention over tens of thousands of behaviors per candidate is too costly, so a cheap search narrows the history first
D. To make the model bidirectional

*Answer:* C. Exact attention over tens of thousands of behaviors per candidate is too costly, so a cheap search narrows the history first. The cost scales with history length times the number of candidates. The GSU keeps only the behaviors relevant to the candidate (same category, or nearest embeddings). The ESU applies precise attention to that short list.

**Quiz:** Why does HSTU use pointwise attention instead of softmax?
A. Softmax normalization hides how many related items a user engaged with, a key intensity signal
B. Softmax cannot be computed for long sequences
C. Pointwise attention needs no keys
D. SiLU makes the model bidirectional

*Answer:* A. Softmax normalization hides how many related items a user engaged with, a key intensity signal. Zhai et al. argue that the number of earlier items related to the target shows preference intensity. Normalization over the sequence removes that signal. They also find softmax less suited to non-stationary vocabularies. Long sequences are a job for their kernels, not for the choice of activation.

## Lesson 10: Bandits properly: regret, greedy, epsilon-greedy, UCB1, Thompson

*Recommender systems and cold start* introduced LinUCB, Thompson sampling and replay evaluation. Here we measure exploration policies properly. We start from five items with click rates that the policy does not know: 0.10, 0.08, 0.06, 0.05 and 0.03. Each round, the policy shows one item and sees a click or no click.

The measure is **regret**: the clicks lost compared with always showing the best item, summed over rounds. A policy that never explores can pick a worse item and keep it forever. That policy loses a fixed amount every round, so its regret grows linearly in time. The aim is regret that grows much more slowly.

$$
R_T=\sum_{t=1}^{T}\big(\mu^{*}-\mu_{a_t}\big),\qquad \Delta_i=\mu^{*}-\mu_i
$$
*Here mu* is the click rate of the best item. The item shown at round t is a_t. The gap of item i is Delta_i.*

We compare four policies:

- **Greedy** shows the item with the best observed click rate. It tries each item once first and breaks ties at random.
- **Epsilon-greedy** does the same, but with probability $\varepsilon$ it shows a random item.
- **UCB1** shows the item with the highest optimistic estimate: its mean plus a bonus that shrinks as the policy shows the item more. Hoeffding's inequality for rewards in [0, 1] sets the size of the bonus.
- **Thompson sampling** draws a click rate for each item from its Beta posterior and shows the highest draw.

UCB1 comes from Auer, Cesa-Bianchi and Fischer (Machine Learning, 2002). The same paper notes that a constant $\varepsilon$ makes the regret of epsilon-greedy grow linearly. If $\varepsilon$ decays like 1/n, the regret becomes logarithmic again.

$$
\text{UCB1: show }\arg\max_j\ \bar x_j+\sqrt{\frac{2\ln n}{n_j}},\qquad \mathbb{E}[R_n]\le 8\sum_{i:\Delta_i>0}\frac{\ln n}{\Delta_i}+\Big(1+\frac{\pi^2}{3}\Big)\sum_j\Delta_j
$$
*Here n is the number of rounds so far. The policy has shown item j n_j times, with mean reward x-bar_j. Theorem 1 of Auer et al. gives the bound. Lai and Robbins showed that regret must grow at least logarithmically, so UCB1 is optimal in order.*

**Animation: Mean cumulative regret over 100 runs (5 items, rates 3 to 10 percent)**
1. After 1000 rounds. Epsilon-greedy leads so far, and UCB1 is already the worst.
2. After 5000 rounds. Greedy is now the worst: most of its runs have locked onto a worse item. UCB1 keeps exploring; epsilon-greedy pays a steady tax for its 10 percent random shows.
3. After 20,000 rounds. Thompson sampling has the lowest regret (74.5). Greedy (588.3) and epsilon-greedy (122.2) grow linearly; UCB1 reaches 404.1.

Read the numbers carefully. Greedy fails in most runs: in 73 of the 100 runs, it gave the best item fewer than 10 percent of the shows. With rates this low, most items have zero clicks after their first show. Whichever item gets the first click keeps the lead, best or not. Epsilon-greedy cannot stop exploring. Its 10 percent random shows times the mean gap of 0.036 cost about 72 clicks over 20,000 rounds.

UCB1 sizes its bonus for rewards that could be anywhere in [0, 1]. With click rates near 5 percent, UCB1 keeps re-testing poor items. Its guarantee is real but loose here. At n = 20,000 the bound is 8659, far above even uniform random showing (720). A bound built for Bernoulli rewards (click or no click), such as KL-UCB (Garivier and Cappé, COLT 2011), is asymptotically optimal for click data. KL-UCB beat plain UCB in its authors' experiments.

Thompson sampling's Beta posteriors are narrow near small rates, so Thompson sampling adapts to the real variance.

```
import numpy as np
mu = np.array([0.10, 0.08, 0.06, 0.05, 0.03])   # true click rates
T = 20_000

def ucb1(rng):
    n, s, regret = np.zeros(5), np.zeros(5), 0.0
    for t in range(T):
        a = t if t < 5 else np.argmax(s/n + np.sqrt(2*np.log(t)/n))
        r = rng.random() < mu[a]
        n[a] += 1; s[a] += r; regret += mu.max() - mu[a]
    return regret

def thompson(rng):
    n, s, regret = np.zeros(5), np.zeros(5), 0.0
    for t in range(T):
        a = np.argmax(rng.beta(1 + s, 1 + n - s))
        r = rng.random() < mu[a]
        n[a] += 1; s[a] += r; regret += mu.max() - mu[a]
    return regret

for f in (ucb1, thompson):
    runs = [f(np.random.default_rng(seed)) for seed in range(100)]
    print(f.__name__, round(np.mean(runs), 1))
```
*Output (100 runs each): ucb1 404.1, thompson 74.5.*

**Predict:** Answer before you look at the figure. UCB1 has a logarithmic regret guarantee. Epsilon-greedy with a constant epsilon = 0.1 has linear regret. At 20,000 rounds with click rates from 3 to 10 percent, which policy has the lower mean regret?

*Answer:* Epsilon-greedy, by a wide margin: 122 versus 404. A guarantee about growth rate says nothing about constants at a realistic horizon. Also, the [0, 1] bonus of UCB1 over-explores when rewards are rare. The linear tax of epsilon-greedy (about 72 clicks here) would overtake UCB1 only at a far longer horizon.

Plain greedy did worst (588), with 73 runs out of 100 stuck on a worse item. Thompson sampling beat every other policy (74.5).

> **warn:** Compare exploration policies on the distribution of regret across runs, not only on the mean. A policy with a fine average can still stay on a bad item in a sizable fraction of runs. That tail grows linearly.

> **key:** Regret counts the clicks lost because the policy does not know the best item. The regret of greedy and constant-epsilon policies can grow linearly. The regret of UCB1 grows logarithmically, but with a large constant for rare rewards. Thompson sampling adapts to the actual variance and usually wins on click data.

**Quiz:** How does the regret of epsilon-greedy with a constant epsilon = 0.1 grow with the number of rounds?
A. Logarithmically
B. Like the square root
C. Linearly
D. It stops growing once the best item is known

*Answer:* C. Linearly. Even after the best item is clear, 10 percent of shows still go to random items. Each of those shows loses its gap on average. That fixed cost per round makes regret linear, as Auer et al. note. A decaying epsilon fixes the problem.

**Quiz:** Why does UCB1 over-explore when click rates are around 5 percent?
A. It ignores the observed means
B. It sizes its bonus for rewards anywhere in [0, 1], much wider than the real uncertainty of a rare click rate
C. It never shows the best item
D. Its bonus grows with the number of shows

*Answer:* B. It sizes its bonus for rewards anywhere in [0, 1], much wider than the real uncertainty of a rare click rate. The Hoeffding bonus sqrt(2 ln n / n_j) assumes the worst-case spread of a [0, 1] reward. A Bernoulli with mean 0.05 has a much smaller variance. So the bonus keeps poor items looking promising for a long time. The Beta posterior of Thompson sampling reflects the actual spread.

## Lesson 11: Bandits over many items: shared embeddings and drifting rewards

A catalog has thousands of items, not five. With one Beta posterior per item, each item needs many shows before we know its rate. Most items never get that many shows. But the retrieval model already places items in an embedding space, where similar items sit close together. Suppose a click on Space2 could also raise our belief in Space3. Then one show would teach us about many items.

**Linear Thompson sampling** (Agrawal and Goyal) assumes that the expected reward of item i is linear in its feature vector: $b_i^{\top}\mu$. All items share one unknown vector $\mu$.

The method keeps the same ridge-regression statistics as LinUCB from *Recommender systems and cold start*. Ridge regression is linear regression with a penalty on large weights. LinUCB adds a bonus to each score. Linear Thompson sampling instead samples a plausible $\mu$ from a Gaussian and shows the item that this sample likes best.

$$
B=I+\sum_{\tau}b_{a_\tau}b_{a_\tau}^{\top},\quad \hat\mu=B^{-1}\sum_\tau r_\tau b_{a_\tau},\quad \tilde\mu\sim\mathcal N\big(\hat\mu,\,v^2B^{-1}\big),\quad \text{show }\arg\max_i b_i^{\top}\tilde\mu
$$
*b_i: the feature vector of the item. r: the observed rewards. v: a scale on the width of the posterior.*

We run a synthetic test with 200 items. Each item has an 8-dimensional unit embedding, which stands in for the output of the item tower. One user has a true taste, which is a unit vector $\theta$. The click rate of item i is $0.05 + 0.04\, x_i^{\top}\theta$, between 1 and 9 percent. Each run has 3000 rounds, and we repeat it 30 times. We compare linear Thompson sampling ($v = 0.05$) with one Beta posterior per item and with uniform random showing.

**Animation: Regret after 3000 rounds with 200 items (mean of 30 runs)**
1. Per-item Beta posteriors barely beat random (94.8 versus 97.8): 3000 rounds is 15 shows per item. Linear Thompson sampling learns one 8-number taste vector from every click and reaches 53.8.

Real click rates are rarely linear in raw features. Riquelme, Tucker and Snoek (ICLR 2018) compared many Bayesian deep-learning approaches to Thompson sampling. They found that a simple approach, **Neural Linear**, was robust and easy to tune. Neural Linear has two parts:

- Train a network as usual.
- Run an exact Bayesian linear regression on the last hidden layer of the network.

The regression updates with every observation. The network updates only occasionally. In a recommender, the item tower plays the role of the network, and the bandit runs on its embeddings.

**Drifting rewards.** News, trends and seasons change click rates. A posterior built on a year of data reacts slowly to such changes. Raj and Kalyani proposed **discounted Thompson sampling** (2017). Each round, it multiplies the success and failure counts of every item by $\gamma$, and then it adds the new outcome. So old evidence fades, and the posterior widens again.

$\gamma = 1$ gives ordinary Thompson sampling. The evidence that the method keeps covers roughly the last $1/(1-\gamma)$ rounds. [Garivier and Moulines](https://arxiv.org/abs/0805.3415) analyse the same idea for UCB, with discounting or with a sliding window.

$$
S_k\leftarrow\gamma S_k+\mathbb 1[a_t=k]\,r_t,\qquad F_k\leftarrow\gamma F_k+\mathbb 1[a_t=k]\,(1-r_t)\quad\text{for every item }k
$$

**Animation: Three items whose click rates swap halfway (10,000 rounds, 30 runs)**
1. Rates 0.10, 0.05, 0.03 until round 5000, then 0.03, 0.05, 0.10. Total regret: plain Thompson 237.6, gamma = 0.999 116.4, gamma = 0.99 275.2.
2. Share of shows given to the new best item after the switch: 37 percent without discounting, 78 percent with gamma = 0.999, 54 percent with gamma = 0.99.

**Predict:** gamma = 0.99 forgets faster than gamma = 0.999, so it should react to the switch sooner. Why does it end with higher regret?

*Answer:* Its memory covers only about 100 rounds. At click rates of 3 to 10 percent, 100 rounds hold only a few clicks. So the posteriors never become confident, even when nothing changes, and the policy keeps exploring. Discounting trades tracking speed for noise. Here, gamma = 0.999 (a memory of about 1000 rounds) gave the better balance.

> **warn:** A linear bandit on embeddings is only as good as the embeddings. If click rates are not close to linear in the embeddings, regret stops improving at a floor. For this reason, Neural Linear retrains the representation periodically.

> **key:** Share statistics across items. A linear (or neural-linear) posterior over the taste vector of a user learns from every click. Per-item posteriors cannot do that in a large catalog. When rates drift, discount old counts. Keep the memory long enough to hold real evidence.

**Quiz:** Why does linear Thompson sampling beat one Beta posterior per item with 200 items and 3000 rounds?
A. Each click updates a shared taste vector that scores every item, so similar items benefit without being shown
B. It explores less
C. Beta posteriors cannot represent click rates
D. It uses a larger prior

*Answer:* A. Each click updates a shared taste vector that scores every item, so similar items benefit without being shown. With independent posteriors, the belief about an item changes only when that item is shown. Here each item gets about 15 shows. The linear model has 8 unknowns in total, so each observation sharpens the estimate for all 200 items.

**Quiz:** In discounted Thompson sampling, which setting of gamma gives back ordinary Thompson sampling?
A. gamma = 0
B. gamma = 0.5
C. gamma = 1 / number of items
D. gamma = 1

*Answer:* D. gamma = 1. With gamma = 1, the counts never shrink. So the posterior is Beta(1 + S, 1 + F) over all history, which is exactly plain Thompson sampling. gamma = 0 would keep only the last observation.

## Lesson 12: Off-policy evaluation: IPS, SNIPS and doubly robust

You have a month of logs from the current system, and a new policy that you want to ship. Replay, from *Recommender systems and cold start*, needs logs where items were chosen uniformly at random. Most logs are not like that. **Off-policy evaluation** (OPE) estimates the average reward of a new policy from logs of an old, non-uniform policy. OPE works only if each log line records the **propensity**. The propensity is the probability $p_i = \pi_0(a_i \mid x_i)$ with which the old policy picked the shown item.

Here the reweighting evaluates a whole recommendation policy, and this lesson defines everything that it needs. (Optional further reading: *Click models and unbiased learning to rank* applies the same inverse propensity weighting to position bias.)

$$
\hat V_{\text{IPS}}=\frac1n\sum_i w_i r_i,\quad \hat V_{\text{SNIPS}}=\frac{\sum_i w_i r_i}{\sum_i w_i},\quad \hat V_{\text{DM}}=\frac1n\sum_i\sum_a\pi(a\mid x_i)\hat r(x_i,a),\quad \hat V_{\text{DR}}=\hat V_{\text{DM}}+\frac1n\sum_i w_i\big(r_i-\hat r(x_i,a_i)\big)
$$
*w_i = pi(a_i | x_i) / p_i is the importance weight. r-hat is a learned reward model.*

There are four estimators:

- **Inverse propensity scoring** (IPS) reweights each logged reward by how much more (or less) likely the new policy is to take that action. IPS is unbiased whenever the old policy gave positive probability to every action that the new policy takes. But large weights make IPS noisy.
- **SNIPS** (self-normalized inverse propensity scoring) divides by the sum of the weights, not by n. Swaminathan and Joachims studied SNIPS (NeurIPS 2015). SNIPS is slightly biased but usually less variable.
- The **direct method** (DM) ignores the logged rewards. It averages the predictions of a reward model instead. DM has low variance, but it is wrong if the model is wrong.
- The **doubly robust** (DR) estimator (Dudík, Langford and Li, ICML 2011) starts from DM. It adds an IPS-weighted correction of the errors of the model. DR is accurate if *either* the reward model or the propensities are accurate.

Here is a toy example. Desktop and mobile users come in equal numbers. Four items have the click rates from the replay example of *Recommender systems and cold start*:

- desktop: 0.30, 0.20, 0.25, 0.05
- mobile: 0.15, 0.25, 0.10, 0.40

The old policy shows item 0 (Space1) 70 percent of the time. It shows item 3 (Rom1) only 5 percent of the time. The new policy shows Space1 on desktop and Rom1 on mobile, so its true value is 0.35, against 0.221 for the old one. The reward model is biased: it guesses 0.20 for Rom1 on mobile and 0.15 on desktop. We simulate 1000 logs at each size.

**Animation: Four estimators of a policy worth 0.35 (1000 simulated logs)**
1. Mean estimate with n = 500. IPS (0.349), SNIPS (0.347) and DR (0.348) are centred on the truth; DM sits at 0.250 because its reward model underrates Rom1 on mobile.
2. Root mean squared error, n = 500. DM's error (0.100) is all bias; IPS has the most noise (0.088). SNIPS (0.073) and DR (0.076) do better.
3. RMSE with n = 5000. The weighting estimators shrink like one over the square root of n (IPS 0.029, SNIPS 0.024, DR 0.025); DM's bias stays at 0.100.

Where does the noise come from? Each mobile Rom1 event carries the weight $1/0.05 = 20$. Each desktop Space1 event carries only $1/0.7 \approx 1.43$. A handful of heavy events dominate.

The **effective sample size** (ESS), $(\sum w)^2/\sum w^2$, summarizes this concentration of weight. For a log of 500 events, the ESS is 47.5 on average. So the log is worth about as much as 48 events that the new policy collected itself.

DR improves with a more accurate reward model. With such a model, the standard deviation of DR at n = 500 drops to 0.072, against 0.088 for IPS. DR also stays unbiased.

```
import numpy as np
rate = np.array([[.30, .20, .25, .05], [.15, .25, .10, .40]])  # desktop, mobile
logp = np.array([[.70, .10, .15, .05], [.70, .15, .10, .05]])  # old policy
new  = np.array([[1., 0, 0, 0], [0, 0, 0, 1.]])                # policy to test
rhat = np.array([[.30, .20, .25, .15], [.15, .25, .10, .20]])  # reward model

def log_data(n, rng):
    x = (rng.random(n) < 0.5).astype(int)
    a = np.array([rng.choice(4, p=logp[c]) for c in x])
    r = (rng.random(n) < rate[x, a]).astype(float)
    return x, a, r, logp[x, a]          # log the propensity!

def estimate(x, a, r, prop):
    w = new[x, a] / prop
    dm = (new[x] * rhat[x]).sum(1)
    return {"IPS": np.mean(w * r),
            "SNIPS": np.sum(w * r) / np.sum(w),
            "DM": np.mean(dm),
            "DR": np.mean(dm + w * (r - rhat[x, a])),
            "ESS": w.sum()**2 / (w**2).sum()}

x, a, r, prop = log_data(5000, np.random.default_rng(0))
print({k: round(float(v), 3) for k, v in estimate(x, a, r, prop).items()})
print("true value", 0.5 * 0.30 + 0.5 * 0.40)
```
*Output for one log (seed 0): IPS 0.334, SNIPS 0.324, DM 0.25, DR 0.328, ESS 468.026; true value 0.35. A single log of 5000 events is off by about one standard deviation (0.02 to 0.03), as the figure predicts.*

Saito et al. released the [Open Bandit Dataset](https://arxiv.org/abs/2008.07146) to check estimators against reality. The data comes from the fashion site ZOZOTOWN. Saito et al. collected it during an A/B test of two policies: Bernoulli Thompson sampling and uniform random. So you can compare the estimated value of each policy with its actual on-policy value. Their Open Bandit Pipeline library implements these estimators.

**Predict:** Your logs record which item was shown but not its propensity. What can you do, and what does it cost?

*Answer:* Estimate the propensities with a model of the old policy, built from the logged (context, action) pairs. Chen et al. do the same at YouTube (next lesson). Errors in the estimated propensities bias IPS and SNIPS. DR is protected only if its reward model is good. The real fix is to log the propensity at serving time. That costs one number per impression.

> **warn:** No estimator can evaluate an action that the old policy never takes in a context. The propensity of that action is 0, so IPS has nothing to reweight there. DM still returns a number, which the reward model extrapolates silently. Check that the logging policy covers the actions of the new policy.

> **key:** OPE reweights logged rewards by pi(a|x) / p. IPS is unbiased but noisy. SNIPS trades a little bias for less variance. DM is stable but only as good as its model. DR combines a model with weights, so it is enough that one of the two is right. Always log propensities.

**Quiz:** When is the doubly robust estimator unbiased?
A. Only when both the reward model and the propensities are correct
B. Only with uniform random logs
C. When either the reward model or the propensities are correct
D. Never; it trades bias for variance

*Answer:* C. When either the reward model or the propensities are correct. Dudík, Langford and Li prove that DR is accurate if at least one of its two ingredients is accurate. That property gives the estimator its name. If the propensities are right, the weighted correction cancels the error of the model in expectation. If the model is right, the correction has a mean of zero.

**Quiz:** A log of 500 events has an effective sample size of 47. What does that mean?
A. 47 events had nonzero reward
B. The estimate is about as reliable as one from 47 events logged by the new policy itself
C. 47 events must be discarded
D. The policies agree on 47 events

*Answer:* B. The estimate is about as reliable as one from 47 events logged by the new policy itself. ESS measures how concentrated the importance weights are. When a few events carry huge weights, the estimate depends mostly on those events. So its variance resembles the variance of a much smaller on-policy sample.

## Lesson 13: Learning from logs: REINFORCE with a top-K correction

Evaluation asks how good a fixed policy is. Learning asks for the best policy, using logs of other policies. Chen et al. (WSDM 2019, the ACM Conference on Web Search and Data Mining; YouTube) trained a softmax policy over millions of videos. Their training logs came from a mixture of earlier recommenders.

Chen et al. used **REINFORCE**, a policy-gradient method. Take an action a in state s with reward R. REINFORCE moves the parameters along $R\,\nabla_\theta\log\pi_\theta(a\mid s)$. So actions become more likely in proportion to the reward they earned.

Without a correction, the policy gradient learns from what the old system chose to show. Chen et al. give a toy with 10 items and rewards $r(a_i) = i$. The logging policy $\beta(a_i) = (11-i)/55$ favours low-reward items. The uncorrected gradient converges to $\pi(a) \propto r(a)\beta(a)$. That distribution peaks at items 5 and 6 (0.136 each), not at item 10.

$$
\sum_{(s,a)\sim\beta}\frac{\pi_\theta(a\mid s)}{\beta(a\mid s)}\,R(s,a)\,\nabla_\theta\log\pi_\theta(a\mid s)
$$
*The off-policy corrected gradient. Chen et al. use this first-order approximation, which ignores differences in the states that the two policies visit.*

There are three practical problems, each with an answer.

**Unknown $\beta$.** Logging $\beta$ for a mixture of systems was not feasible. So Chen et al. estimate $\beta$ with a second softmax head on the same user state. They train this head on all logged (state, action) pairs. They block its gradient from flowing back into the shared network.

**Variance.** Chen et al. cap each weight at c. The production cap was $e^3$. Lifting the cap to $e^5$ cost 0.52 percent of ViewTime (the YouTube measure of time spent watching) in a live test. That loss is an instance of overfitting to a few lucky logged actions.

Two other methods gave no further gains online. The first is normalized importance sampling (the self-normalized weights of the previous lesson). The second is TRPO (trust region policy optimization), which limits how far each update can move the policy.

**Pages, not single items.** YouTube shows K items at once. Suppose the system builds the page by drawing K times from $\pi$ and removing duplicates. Then an item appears on the page with probability $\alpha(a) = 1 - (1-\pi(a))^K$. Replace $\pi$ by $\alpha$ in the policy gradient, and the replacement multiplies each update by $\lambda_K$.

When the probability of an item is tiny, $\lambda_K$ is near K and pushes the item up hard. Once the item is likely to make the page anyway, $\lambda_K$ falls to 0 and stops pushing. That behavior leaves probability mass for other good items.

$$
\alpha_\theta(a\mid s)=1-\big(1-\pi_\theta(a\mid s)\big)^K,\qquad \lambda_K(s,a)=\frac{\partial\alpha}{\partial\pi}=K\big(1-\pi_\theta(a\mid s)\big)^{K-1}
$$

**Animation: The top-K multiplier as an item's probability grows**
1. K = 1: the multiplier is 1 everywhere, the standard off-policy correction.
2. K = 2: 1.98 at pi = 0.01, 1.8 at 0.1, exactly 1 at 0.5.
3. K = 16: 13.8 at pi = 0.01 and 3.3 at 0.1, but almost 0 at 0.5. Items already likely to be on the page stop absorbing updates.

Chen et al. give a second toy: 10 items with rewards 10, 9 and then 1 for the other eight. Logging is uniform, and pages hold K = 2 items. We train both versions with SGD (stochastic gradient descent) on 200,000 logged events.

**Animation: Learned policy for a 2-item page**
1. Standard correction: pi puts 0.999 on item 1. Two draws almost always return item 1 twice, so after de-duplication the second slot is wasted.
2. Top-K correction: 0.570 on item 1 and 0.429 on item 2. Item 1 makes the page with probability 0.815 and item 2 with 0.674.

```
import numpy as np
r = np.array([10, 9] + [1] * 8, float)    # reward of each of 10 items
beta = np.full(10, 0.1)                   # logging policy: uniform

def train(K=None, steps=200_000, lr=1e-3, seed=0):
    rng, th = np.random.default_rng(seed), np.zeros(10)
    for _ in range(steps):
        a = rng.integers(10)                    # logged action
        pi = np.exp(th - th.max()); pi /= pi.sum()
        w = pi[a] / beta[a]                     # off-policy correction
        lam = K * (1 - pi[a])**(K - 1) if K else 1.0
        grad = -pi; grad[a] += 1                # d log pi(a) / d theta
        th += lr * lam * w * r[a] * grad
    pi = np.exp(th - th.max()); return pi / pi.sum()

print("standard:", np.round(train()[:3], 3))
print("top-K=2: ", np.round(train(K=2)[:3], 3))
```
*Output: standard: [0.999 0.001 0.   ]; top-K=2: [0.57  0.429 0.   ].*

Chen et al. tested the top-K version live on YouTube (K = 16, cap $e^3$). Compared with the standard off-policy correction, the top-K version increased ViewTime by 0.85 percent. The number of videos viewed went down 0.16 percent. They also compared other values of K against the K = 16 production model:

- K = 1 lost 0.66 percent.
- K = 2 lost 0.35 percent.
- K = 32 performed about the same.
- A follow-up found K = 8 slightly better (+0.15 percent).

**Predict:** In the toy with r(a_i) = i and beta(a_i) = (11 - i)/55, the logging policy favours low-reward items. What does the uncorrected gradient converge to?

*Answer:* It converges to pi(a) proportional to r(a) beta(a) = i(11 - i)/55. That distribution peaks at items 5 and 6 (0.136 each) and gives item 10 only 0.045. The policy partly imitates whatever the old system showed. With the importance weight pi/beta, the policy converges to item 10, however the data were collected.

> **warn:** Capping importance weights lowers variance but adds bias toward the logging policy. A cap that is too high lets the policy overfit a few logged actions that happened to earn a reward. On YouTube, lifting the cap from e^3 to e^5 did exactly that.

> **key:** Learning from logs needs the importance weight pi/beta, with an estimated beta and a cap. A page of K items needs the extra factor K(1 - pi)^(K - 1). That factor stops pushing items that will make the page anyway.

**Quiz:** What happens to the top-K multiplier lambda_K as an item's probability pi approaches 0?
A. It approaches 0
B. It approaches 1
C. It becomes negative
D. It approaches K

*Answer:* D. It approaches K. lambda_K = K(1 - pi)^(K - 1), which tends to K as pi tends to 0. So a desirable item with little mass gets a push K times harder than under the standard correction. As pi approaches 1, the multiplier goes to 0.

**Quiz:** Why does the top-K correction help when YouTube shows 16 items per page?
A. It spreads probability over several good items instead of concentrating it on the single best one
B. It removes the need for importance weights
C. It makes the policy deterministic
D. It lowers serving latency

*Answer:* A. It spreads probability over several good items instead of concentrating it on the single best one. The standard correction keeps pushing the best item toward probability 1. After de-duplication, the extra slots go to waste. The top-K factor stops pushing once an item is likely to be on the page, so other good items get mass. Importance weights are still needed.

## Lesson 14: Exploration in a production funnel, and feedback loops

Take fifty items that are all equally good: each gets a click on 5 percent of its shows. Each round, the system shows the 5 items with the most past clicks. At first, the system breaks ties at random, so five items get the first clicks. From then on, the system always shows those five, and they keep collecting clicks.

After 20,000 rounds, 5 items have received 99.9 percent of impressions. On average, about 8 items were never shown at all. Nothing about the items explains this result. The loop between what the system shows and what users click explains it.

**Animation: 50 equal items, 20,000 rounds (20 runs; never-shown count: 2000 runs)**
1. Share of impressions taken by the 5 most-shown items. Ranking by raw clicks: 99.9 percent. One random slot out of five: 82 percent. Smoothed click rate (clicks + 1) / (shows + 20) without exploration: 98.9 percent; with the random slot: 53.8 percent.
2. Items never shown: about 8 on average (8.2, averaged across 2000 runs) when ranking by raw clicks with no exploration, 0 in the other three set-ups.

Jiang et al. (DeepMind, AIES 2019, the AAAI/ACM Conference on AI, Ethics, and Society) study this effect formally as **degenerate feedback loops**. In such a loop, the choices of a recommender shape the feedback that it learns from. Jiang et al. show that user interest can degenerate under mild conditions. The system can only make the process slower or faster. They compared several remedies. The best were continuous random exploration and growing the candidate pool at least linearly over time.

Our toy shows why both parts matter. Exploration supplies data on unshown items. A score that uses rates and not counts lets that data change the ranking.

Exploration has a visible cost now and an invisible payoff later. So the place where exploration happens matters. Chen et al. judged epsilon-greedy unsuitable at YouTube, because random videos would likely be inappropriate. Instead they used **Boltzmann exploration** within the funnel:

1. Look up the top M items of the softmax policy with an ANN index.
2. Renormalize their logits.
3. Return the K' most probable items.
4. Fill the remaining K - K' slots by sampling from the other M - K' items.

Chen et al. served the stochastic policy at temperature 1, and ViewTime showed no significant change. They also trained on exploratory data from 5 percent of users (in a 90/5/5 split). That training raised ViewTime by 0.07 percent.

**Animation: Where exploration and logging sit in the funnel**
1. The loop: what the system shows becomes the training data for the next model. Without intervention it narrows over time.
2. Exploration enters at two places: a fresh or uniform source widens retrieval, and sampled slots on the page give unshown items a chance.
3. The logger must record the probability with which each shown item was chosen. Off-policy evaluation and learning (lessons 12 and 13) cannot work without it.

Here is a logging checklist that connects the lessons of this course:

1. Log the propensity of every shown item and the candidate set that the item came from.
2. Keep a small slice of traffic randomized. Use it for replay and to check OPE estimators.
3. Stamp every impression with the model and index version that produced it (lesson 5).
4. Track concentration next to engagement. Concentration means the share of impressions to the top items and the never-shown counts. Then you see a narrowing loop before it becomes entrenched.

**Predict:** The feed ranks by smoothed click rate (clicks + 1) / (shows + 20), but it has no exploration slot. All 50 items are equally good. Is the exposure fair after 20,000 rounds?

*Answer:* No. 98.9 percent of impressions still go to the five most-shown items. The feed shows every item at first. But some items get no clicks from their early shows. Their rate drops below the 0.05 prior, and the feed rarely shows them again. Other items collect a few lucky clicks, rise above the prior and keep the slots. Only the addition of a random slot lowers the share, to 53.8 percent.

> **warn:** Exploration always looks like a loss if you measure only its immediate effect. Chen et al. saw no ViewTime change when they served a stochastic policy. The gain (+0.07 percent) appeared only when they used its data for training. Evaluate exploration by what it teaches the next model.

> **key:** A recommender trains on what it chose to show, so without checks it narrows. Keep exploring continuously, with random or Boltzmann slots and fresh retrieval sources. Score by rates, not counts. Log propensities and versions, so that you can evaluate the data and learn from it.

**Quiz:** Which remedies did Jiang et al. find best against degenerate feedback loops?
A. Larger embedding dimensions
B. Continuous random exploration and growing the candidate pool at least linearly
C. Ranking by raw click counts
D. Retraining less often

*Answer:* B. Continuous random exploration and growing the candidate pool at least linearly. Jiang et al. compared model accuracy, the amount of exploration and candidate-pool growth. They concluded that continuous random exploration and a linearly growing candidate set were the best remedies. More accurate models do not stop the loop by themselves.

**Quiz:** Why log propensities even if no off-policy evaluation is planned yet?
A. They speed up serving
B. They replace the need for A/B tests
C. Without them, nobody can reweight the logs later for evaluation or off-policy learning
D. They improve click-through rate directly

*Answer:* C. Without them, nobody can reweight the logs later for evaluation or off-policy learning. IPS, SNIPS, DR and the off-policy policy gradient all divide by the logging probability. The probability is cheap to record when the system chooses the item. It is hard to reconstruct afterwards: Chen et al. had to learn a model of it.

## Sources

- [Yi et al.: Sampling-Bias-Corrected Neural Modeling for Large Corpus Item Recommendations (RecSys 2019)](https://research.google/pubs/sampling-bias-corrected-neural-modeling-for-large-corpus-item-recommendations/)
- [Yang et al.: Mixed Negative Sampling for Learning Two-tower Neural Networks in Recommendations (WWW 2020)](https://research.google/pubs/mixed-negative-sampling-for-learning-two-tower-neural-networks-in-recommendations/)
- [Blanc, Rendle: Adaptive Sampled Softmax with Kernel Based Sampling (arXiv)](https://arxiv.org/abs/1712.00527)
- [Wang, Liu: Understanding the Behaviour of Contrastive Loss (CVPR 2021, arXiv)](https://arxiv.org/abs/2012.09740)
- [Huang et al.: Embedding-based Retrieval in Facebook Search (KDD 2020, arXiv)](https://arxiv.org/abs/2006.11632)
- [Neyshabur, Srebro: On Symmetric and Asymmetric LSHs for Inner Product Search (ICML 2015, arXiv)](https://arxiv.org/abs/1410.5518)
- [Li et al.: Multi-Interest Network with Dynamic Routing for Recommendation at Tmall (MIND, arXiv)](https://arxiv.org/abs/1904.08030)
- [Cen et al.: Controllable Multi-Interest Framework for Recommendation (ComiRec, KDD 2020, arXiv)](https://arxiv.org/abs/2005.09347)
- [Zhu et al.: Learning Tree-based Deep Model for Recommender Systems (TDM, KDD 2018, arXiv)](https://arxiv.org/abs/1801.02294)
- [Rajput et al.: Recommender Systems with Generative Retrieval (TIGER, NeurIPS 2023, arXiv)](https://arxiv.org/abs/2305.05065)
- [Petrov, Macdonald: A Systematic Review and Replicability Study of BERT4Rec (RecSys 2022, arXiv)](https://arxiv.org/abs/2207.07483)
- [Klenitskiy, Vasilev: Turning Dross Into Gold Loss: is BERT4Rec really better than SASRec? (RecSys 2023, arXiv)](https://arxiv.org/abs/2309.07602)
- [Petrov, Macdonald: gSASRec, Reducing Overconfidence in Sequential Recommendation (RecSys 2023, arXiv)](https://arxiv.org/abs/2308.07192)
- [Zhou et al.: Deep Interest Network for Click-Through Rate Prediction (KDD 2018, arXiv)](https://arxiv.org/abs/1706.06978)
- [Pi et al.: Search-based User Interest Modeling with Lifelong Sequential Behavior Data (SIM, arXiv)](https://arxiv.org/abs/2006.05639)
- [Zhai et al.: Actions Speak Louder than Words, Trillion-Parameter Sequential Transducers (HSTU, ICML 2024, arXiv)](https://arxiv.org/abs/2402.17152)
- [Auer, Cesa-Bianchi, Fischer: Finite-time Analysis of the Multiarmed Bandit Problem (Machine Learning 2002)](https://homes.di.unimi.it/~cesabian/Pubblicazioni/ml-02.pdf)
- [Agrawal, Goyal: Thompson Sampling for Contextual Bandits with Linear Payoffs (arXiv)](https://arxiv.org/abs/1209.3352)
- [Riquelme, Tucker, Snoek: Deep Bayesian Bandits Showdown (ICLR 2018, arXiv)](https://arxiv.org/abs/1802.09127)
- [Raj, Kalyani: Taming Non-stationary Bandits, a Bayesian Approach (discounted Thompson sampling, arXiv)](https://arxiv.org/abs/1707.09727)
- [Dudik, Langford, Li: Doubly Robust Policy Evaluation and Learning (ICML 2011, arXiv)](https://arxiv.org/abs/1103.4601)
- [Swaminathan, Joachims: The Self-Normalized Estimator for Counterfactual Learning (NeurIPS 2015)](https://proceedings.neurips.cc/paper/2015/hash/39027dfad5138c9ca0c474d71db915c3-Abstract.html)
- [Chen et al.: Top-K Off-Policy Correction for a REINFORCE Recommender System (WSDM 2019, arXiv)](https://arxiv.org/abs/1812.02353)
- [Jiang et al.: Degenerate Feedback Loops in Recommender Systems (AIES 2019, arXiv)](https://arxiv.org/abs/1902.10730)
