# Ablation studies: what each pipeline stage really adds

Measure what each stage of a retrieve-then-rerank pipeline adds: leave-one-out on a fixed harness, funnels and oracles, paired tests, interactions, factorial designs, Shapley values, and a real SciFact ablation.

Search and retrieval · Core · 8 lessons · about 130 minutes · https://devdump.katkode.com/courses/ablation-studies

Why it matters: Ablations measure each pipeline stage with ranking metrics.

Prerequisites: [Multi-stage retrieval: designing the retrieve-then-rerank cascade](https://devdump.katkode.com/courses/multi-stage-retrieval.md), [Ranking metrics: precision@k, recall@k, NDCG, MRR](https://devdump.katkode.com/courses/ranking-metrics.md)

## What you will learn

- Explain why add-one-in and leave-one-out ablations can rank the same stages differently
- List what must stay fixed in an ablation, including qrels coverage (Judged@10) and an equal tuning budget
- Locate where relevant documents are lost with a stage funnel, oracle stages and a candidate depth sweep
- Compute per-query deltas, an exact paired randomization p-value, a confidence interval and an effect size
- Test interactions per query and compute Shapley values that split a total gain
- Choose a factorial ANOVA, a fractional design or sampled Shapley values when components are many
- Run a leave-one-out ablation of a real BM25, dense, RRF and cross-encoder pipeline, with seeds and latency
- Write an ablation table with deltas, intervals, tests, cost, power and per-collection results

## Lesson 1: One final score hides where the gain came from

You built a multi-stage pipeline: a cheap first stage retrieves candidates, then one or more rerankers reorder them. The final nDCG@10 went up. Which stage earned it? A single end-to-end number cannot say. Some stages may carry the whole gain, some may add nothing but latency, and some may only help when another stage is present.

An **ablation study** answers that question by running the same evaluation on variants of the system with components removed (ablated) or added one at a time, and comparing the scores on the same queries.

Lipton and Steinhardt list **failure to identify the sources of empirical gains** as one of four troubling trends in ML papers. In their words, too frequently authors propose many tweaks absent proper ablation studies, and sometimes just one of the changes is actually responsible for the improved results. They cite Melis et al., who found that gains attributed to newer, more complex network architectures were actually due to better hyperparameter tuning: on equal footing, vanilla LSTM (long short-term memory) networks topped the leaderboard. An LSTM network, introduced in 1997, is a recurrent network that reads text one token at a time and carries a gated memory forward; it was the standard language model before transformers.

They also note that ablation is neither necessary nor sufficient for understanding a method, so treat it as one tool next to error analysis and robustness checks.

**Animation: monoBERT and duoBERT stage by stage (MS MARCO dev, MRR@10)**
1. Nogueira et al. (2019) report each stage of their pipeline as its own row. The first stage alone, Anserini BM25, scores 18.7 MRR@10 on the MS MARCO dev set.
2. Adding monoBERT, a pointwise BERT reranker over the top 1000 BM25 candidates, roughly doubles the score to 37.2. This one stage carries most of the gain.
3. Adding duoBERT, a pairwise reranker over monoBERT's top 50 with SUM aggregation, adds 1.0 more (38.2). Target corpus pretraining (TCP), meaning more BERT pretraining on the MS MARCO passages before training it to rank, adds 0.8 more (39.0).
4. The same duoBERT stage with MAX aggregation scores 32.6, below monoBERT alone. A stage is not good or bad by itself: its configuration decides whether it helps or hurts.

Two more published examples show the pattern. SPLADE (sparse lexical and expansion model) is a first-stage retriever that uses BERT to give every token in its vocabulary a weight for a query or passage, most of them zero, so it can be searched with an inverted index like BM25. The SPLADE v2 paper reports MRR@10 on MS MARCO dev for SPLADE (0.322), then with max pooling (SPLADE-max, 0.340), then with distillation added (DistilSPLADE-max, 0.368), so a reader can see each change's share. Max pooling means each vocabulary token keeps its largest weight over the input's positions instead of the sum; distillation means training the model to match a cross-encoder teacher's scores.

ColBERTv2 tests its residual compression separately on a vanilla (original) ColBERT model: 36.2 MRR@10 uncompressed, 36.2 with 2-bit compression and 35.5 with 1-bit, which isolates compression from the paper's other change, denoised supervision. Residual compression stores each token vector as the id of its nearest cluster center plus the leftover difference, rounded to 1 or 2 bits per dimension; denoised supervision trains against a cross-encoder teacher with harder negative examples.

Note what these tables show and what they do not: mean deltas on one query set, without per-query detail or intervals. The rest of this course adds those.

**Animation: The toy pipeline used in this course**
1. Baseline: BM25 alone returns the top 100 candidates. Every other stage is optional, so there are 2 x 2 x 2 x 2 = 16 possible configurations.
2. Q rewrites the query before retrieval. H adds a dense retriever; its list is merged with BM25's by reciprocal rank fusion (RRF, k = 60) into one list at depth 100. The fusion rule is itself an ablatable choice.
3. R rescores all 100 candidates with a cross-encoder. P reorders R's top 10 with a pairwise model, like duoBERT on top of monoBERT.
4. All four stages on: mean nDCG@10 is 0.701 over 20 queries, up 0.251 from BM25. The rest of the course asks how to split that 0.251 among Q, H, R and P.

> **tip:** The toy's per-query nDCG@10 values are simulated from a stated model with a fixed seed (stage effects that vary by query, plus small noise), so every number is reproducible. Real pipelines have the same structure but messier effects.

> **key:** An ablation turns one end-to-end number into a per-component account: what each stage adds, on the same queries and labels, under the same settings. Without it, you cannot tell which stage earns its latency.

**Quiz:** A paper adds a new reranker, a new loss and a larger hyperparameter search at once, and reports one final score that beats the baseline. What is the main problem Lipton and Steinhardt would point to?
A. The score should have been reported as MRR instead of nDCG
B. Rerankers cannot be compared with first-stage retrievers
C. Readers cannot tell which change caused the gain; it may come entirely from the tuning
D. The baseline must always be the strongest published system

*Answer:* C. Readers cannot tell which change caused the gain; it may come entirely from the tuning. Bundling changes hides the source of the gain. Melis et al. found exactly this for LSTM language models: gains credited to architectures came from tuning. Separate rows for each change (or at least for the tuning alone) would show it.

## Lesson 2: Add-one-in vs leave-one-out on a fixed harness

There are two basic single-component designs:

- **Add-one-in**: start from the baseline (here BM25) and add one stage at a time. The delta answers: what does this stage do on its own?
- **Leave-one-out**: start from the full system and remove one stage at a time. The delta answers: what would we lose by dropping this stage now?

The published tables in lesson 1 are a third design, **cumulative**: add stages in one fixed order and report each step. That is cheap, but each delta depends on what was already added.

Every variant must run on a **fixed harness**, so that the ablated stage is the only difference:

- the same queries and the same qrels (relevance judgments), with the same metric and cutoff;
- the same candidate depth $k$ for every reranker, unless $k$ is the factor under study;
- the same random seeds, training data and checkpoints for every stage you did not ablate;
- the same tuning budget for each variant, so that one variant is not simply better tuned.

If removing H also changes the candidate depth from 100 to 50 to save latency, the delta measures two changes at once.

> **warn:** Removing a stage is not always a clean subtraction. You must decide what replaces it: no rewrite at all, or a trivial rewrite; BM25 alone, or BM25 with more candidates to keep the reranker's input size equal. State the replacement, because different choices give different deltas.

One more thing must stay fixed, and it is easy to miss: what the qrels can see. Test collections judge only documents that some earlier system retrieved (the **pool**); everything else counts as non-relevant. An ablation of a first stage on such a collection penalizes the variant that surfaces documents nobody judged.

Adding the dense retriever H is exactly that case. The BEIR authors found that many of their datasets carry a **lexical bias**, because BM25-like systems produced the candidates for annotation, and that such a bias disfavours approaches that do not rely on lexical matching, like dense retrieval. The H delta can then be biased low regardless of everything else the harness holds fixed. *Multi-stage retrieval* shows BEIR's TREC-COVID numbers, where judging the holes raised a dense retriever's nDCG@10 from 0.481 to 0.555.

> **warn:** Report **Judged@10** (the share of each top 10 that has a judgment; see *Ranking metrics*) for every ablation row. If one variant's Judged@10 drops well below the others, judge its holes (people, or an LLM judge checked against human labels on a sample), or also score each list with unjudged documents removed. Sparse labels make this worse: on MS MARCO, Arabzadeh et al. found searchers preferred a neural ranker's top result over the labelled answer often enough to call it better than perfect.

**Animation: Leave-one-out: dim one stage, rerun the same 20 queries**
1. Full system: mean nDCG@10 0.701. This is the reference point for leave-one-out.
2. Drop Q (the raw query goes to both retrievers): 0.696. Losing the rewrite costs only 0.005 once H is present.
3. Drop H (BM25 alone fills the same 100 slots): 0.613, a loss of 0.088.
4. Drop R (P reorders the first-stage top 10 directly): 0.514, a loss of 0.187, the largest single removal.
5. Drop P (R's order is final): 0.669, a loss of 0.032.

**Predict:** Added alone to BM25, Q raises mean nDCG@10 from 0.450 to 0.496. Removed from the full system, it costs only 0.005. P alone changes BM25 from 0.450 to 0.442. Before revealing: what will the two designs say about P, and why do they disagree about Q?

*Answer:* P **hurts** when added alone (-0.009; deltas here use unrounded means, so they can differ by 0.001 from the rounded scores) but **helps** when removed from the full system (-0.032 without it, so it adds +0.032). A pairwise reranker built to polish a cross-encoder's top 10 does not help on a raw BM25 order.

Q helps alone (+0.045) but adds almost nothing on top of H (+0.005). Both Q and H fix the same failure, vocabulary mismatch (the query and a relevant document use different words for the same thing, such as car and automobile), so once H is there Q is largely redundant. Neither design is wrong; they answer different questions.

**Animation: Same stages, two designs (mean nDCG@10 delta, 20 queries)**
1. Add-one-in from BM25: R +0.093, H +0.069, Q +0.045, and P -0.009. On this view P looks harmful and Q looks useful.
2. Leave-one-out from the full system: R +0.187, H +0.088, P +0.032, and Q only +0.005. R and H count for more here because each helps the other (lesson 5). Deltas come from unrounded means.

> **key:** Add-one-in measures a stage in isolation; leave-one-out measures its marginal value in the system you will ship. When the two disagree, the stages interact, and that disagreement is itself a finding worth reporting.

"The same tuning budget" needs a way to show it. Dodge et al. propose reporting **expected validation performance**: if hyperparameter settings are drawn at random and you keep the best of $n$ of them, what validation score should you expect? Run $N$ random-search trials per variant, record each trial's validation score, and estimate the expected maximum for every $n$ up to $N$ from the empirical distribution of those scores. Plotting it against $n$ shows whether one variant's advantage holds at every budget or only at the one you happened to spend.

$$
\hat{\mathbb{E}}\big[V_n^* \mid n\big] = \sum_{v} v \,\Big(\hat P(V \le v)^n - \hat P(V < v)^n\Big)
$$
*Dodge et al.'s estimate: the probability that the best of n independent trials equals v is P(all at most v) minus P(all below v), with each probability estimated from the N observed trial scores. At n = 1 it is the mean trial score.*

**Animation: Expected best validation nDCG@10 after n trials (simulated)**
1. Variant B (no extra stage): 20 random-search trials, all close together. Its expected best barely grows with budget: 0.663 at one trial, 0.683 at twenty.
2. Variant A (extra stage with more hyperparameters): trials vary widely. A loses at one or two trials (0.634, 0.662) and wins from three on (0.678, rising to 0.762). Simulated scores.

Which variant is better depends on the budget: a team that can afford only one or two training runs should ship B; with three or more, A. A single best-of-20 row for A next to a best-of-3 row for B would credit tuning effort to A's design, the Melis et al. trap. Give every variant the same number of trials, and when you can, report the curve rather than one point.

**Quiz:** You ablate the dense retriever H. To keep latency equal, the no-H variant sends the top 50 BM25 candidates to the reranker instead of the top 100. nDCG drops by 0.09. What can you conclude?
A. H is worth 0.09 nDCG, since latency was held constant
B. The 0.09 mixes two changes, losing H and halving the candidate depth, so H's own contribution is unknown
C. H is worth more than 0.09, because more candidates always hurt rerankers
D. Nothing, because leave-one-out is invalid for first-stage retrievers

*Answer:* B. The 0.09 mixes two changes, losing H and halving the candidate depth, so H's own contribution is unknown. Candidate depth changes recall, which bounds what the reranker can do. Run no-H at depth 100 to isolate H, and report latency separately; a depth-for-latency tradeoff is a second experiment.

**Quiz:** Your full pipeline's reranker was tuned for two weeks; the no-reranker variant's BM25 parameters were never tuned. Which harness rule does this violate?
A. Same qrels
B. Same metric cutoff
C. Same candidate depth
D. Same tuning budget for each variant

*Answer:* D. Same tuning budget for each variant. Unequal tuning credits effort, not design, to the tuned stage. This is the Melis et al. finding from lesson 1: on equal tuning footing, the simpler model won.

**Quiz:** With 3 trials each, variant A's expected best validation score is 0.678 and B's 0.673; with 20 trials, 0.762 and 0.683. Your team can afford 2 training runs per release. What should you conclude?
A. A is better at every budget, since its best score is higher
B. B is the safer choice at your budget: at 2 trials its expected best (0.670) beats A's (0.662)
C. The curves are invalid, since expected maxima cannot cross
D. Report A's best of 20 against B's best of 3, since that is what was run

*Answer:* B. B is the safer choice at your budget: at 2 trials its expected best (0.670) beats A's (0.662). Expected validation performance depends on the budget, and these curves cross between 2 and 3 trials. At the budget you will actually spend, B wins. Comparing a best-of-20 with a best-of-3 confounds design with tuning effort.

## Lesson 3: Beyond on/off: stage funnels, oracle stages and depth sweeps

Toggling a whole stage answers one question: what does R add? The owner of a pipeline usually asks sharper ones. Where are the relevant documents being lost, in retrieval or in ranking? How much better could the reranker possibly get? How deep should it look?

Three ablation tools answer them: a **stage funnel**, **oracle substitution** (swap one stage for a perfect version) and a **continuous ablation** (sweep a setting instead of switching it off). Recall from *Multi-stage retrieval* that a cascade's first stage sets a ceiling: a reranker can only promote documents it is handed.

The score-level toy has no documents, so this lesson uses a **document-level companion simulation** of the same pipeline. Each of 20 queries has 3 to 6 relevant documents (grade 1 or 2) among 2,000. BM25 scores each document as its grade times a signal strength plus noise, with a weaker signal for relevant documents that use other words than the query (vocabulary mismatch). H is a dense retriever, fused with BM25 by reciprocal rank fusion (RRF, k = 60), and R rescores the top 100 with less noise. nDCG@10 uses gain $2^g - 1$ for grade $g$.

The signal strengths were picked so the means match the grid: BM25 0.449 (grid 0.450), BM25 + R 0.543 (0.543), fused BM25 + H 0.519 (0.519), and fused + R 0.6655 (0.668).

**Animation: One query's three relevant documents, stage by stage (ranks)**
1. Query 6 of the simulation has three relevant documents. BM25 ranks two of them at 717 and 348, far outside the 100 candidates R will see: nDCG@10 0.351.
2. R reranks BM25's top 100. It can only move the one relevant document it was given (rank 2 to 1): 0.556. The other two were lost at retrieval, and no reranker can recover them.
3. Fusing in H pulls both lost documents into the candidates (ranks 14 and 20). They are no longer lost at retrieval, but they sit below rank 10, so for now they are lost at ranking.
4. R on the fused list puts all three in the top 10 (ranks 1, 2 and 6): 0.973. On this query H's value shows only when R runs after it, the H and R interaction of lesson 5.

A **stage funnel** does this bookkeeping for every relevant document of every query. Each one ends in one of three bins:

- **lost at retrieval**: not in the top $k$ candidates handed to the reranker;
- **lost at ranking**: handed over, but ranked below 10 in the final list;
- **found**: in the final top 10.

The funnel counts documents. To split the *metric* the same way, compare R with an **oracle reranker**, a perfect stage built from the qrels that sorts the same $k$ candidates by their grade. What the oracle misses was never retrievable; what R loses relative to the oracle is ranking loss.

$$
1 - \text{nDCG}_R = \underbrace{\big(1 - \text{nDCG}_{\text{oracle}}\big)}_{\text{retrieval loss}} + \underbrace{\big(\text{nDCG}_{\text{oracle}} - \text{nDCG}_R\big)}_{\text{ranking loss}}
$$
*The oracle reranker sees the same k candidates as R. Its shortfall from a perfect 1 is caused by relevant documents missing from the candidates; the rest of R's shortfall is caused by R's ordering.*

**Animation: Stage funnel over 20 queries (97 relevant documents, k = 100)**
1. BM25 then R: 48 of 97 relevant documents never reach R. nDCG@10 is 0.543, so the loss is 0.457: retrieval loss 0.321 (70%) and ranking loss 0.136 (30%).
2. BM25 and H fused, then R: retrieval losses fall to 35 and found rises to 50. Loss 0.335 splits into retrieval 0.188 (56%) and ranking 0.147 (44%). H fixes retrieval; ranking loss barely moves.

**Oracle substitution** measures headroom: replace one stage with a perfect version and see how far the score moves. Two oracles answer two questions on BM25 then R:

- **Oracle reranker** over BM25's top 100: nDCG@10 0.679. That is the ceiling for *any* reranker on this first stage. R reaches 0.543, so a better reranker could add at most 0.136.
- **Oracle first stage**: inject every relevant document into the 100 candidates (dropping the lowest others) and let the *real* R rerank: 0.829. Perfect recall would add 0.286 with today's reranker, about twice the reranker's own headroom.

The second number is the case for spending the next quarter on recall. The *Multi-stage retrieval* lab measures the same oracle ceiling on real SciFact runs.

**Predict:** With H fused in, recall@100 rises from 0.488 to 0.640 (mean per query). Will H also shrink the gap between R and the oracle reranker, the ranking loss?

*Answer:* No. The ranking loss grows slightly, from 0.136 to 0.147, because H hands R more relevant documents to order and R leaves some of them below rank 10 (lost at ranking rises from 9 to 12 documents). H's whole gain comes through retrieval: retrieval loss falls from 0.321 to 0.188.

This is why an on/off row for H cannot say *how* H helps. The funnel and the oracle split do.

**Continuous ablations** replace a switch with a sweep. Candidate depth $k$ is the usual one: lesson 2 held it fixed as a nuisance, but it is also a design choice with a cost, since R makes one inference per candidate. Nogueira et al. swept the depth $k_0$ of monoBERT and $k_1$ of duoBERT and reported quality against inferences per query, which is how they found that $k_1 = 20$ (with binary aggregation on MS MARCO) gets close to the best score.

In the simulation we sweep $k$ for R over both first stages and record R's nDCG@10 and the oracle ceiling at the same depth.

**Animation: nDCG@10 of R by candidate depth k (20 simulated queries)**
1. R over the fused list: 0.586, 0.639, 0.659, 0.666, then 0.648, 0.641, 0.652. The curve flattens by k = 50 to 100; deeper lists cost up to 10 times the inferences for nothing.
2. The oracle ceiling at the same depths keeps rising (0.609 to 0.998) as more relevant documents enter the list. Past k = 100 the reranker, not recall, is what stops the score from following.
3. R over BM25 alone: 0.497, 0.545, 0.545, 0.543, 0.587, 0.577, 0.583. BM25's recall@100 is only 0.488, so here going to k = 200 still pays. The right depth depends on the first stage.

> **warn:** A sweep over 20 queries is noisy: the dip from 0.666 at k = 100 to 0.648 at k = 200 is within the query-level noise of lesson 4. Pick the knee on a development set of queries, then confirm the chosen depth against its neighbours with a paired test on held-out queries, and report inferences (or latency) per query next to each point.

> **key:** On/off rows say how much a stage adds. A funnel says where relevant documents are lost, an oracle stage says how much any improvement to a stage could still add, and a depth sweep says where quality stops paying for its cost. Use all three before choosing what to work on.

**Quiz:** R scores 0.03 nDCG@10 below the oracle-reranker ceiling on its candidates, and the first stage's recall@100 is 0.62. Where should next quarter's work go?
A. A larger reranker, since R is the final stage
B. The first stage or the candidate depth: R is close to its ceiling, while 38% of relevant documents never reach it
C. A pairwise stage after R, as duoBERT did
D. More queries, since 0.03 is within noise

*Answer:* B. The first stage or the candidate depth: R is close to its ceiling, while 38% of relevant documents never reach it. The oracle gap bounds what any reranker could add on these candidates: about 0.03. The missing recall bounds what a better first stage, fusion or a deeper k could add, and here that is much larger. An oracle first stage run would put a number on it.

**Quiz:** A funnel shows that adding a query rewriter moves 20 relevant documents from lost at retrieval into the candidates, yet mean nDCG@10 is unchanged. What is the most likely reading?
A. The funnel is wrong, since more candidates must raise nDCG
B. The rewriter hurts, and should be removed
C. The new candidates land below rank 10 after reranking, so the gain shows up as ranking loss; the rewriter's value depends on the reranker
D. nDCG@10 cannot change when recall@100 changes

*Answer:* C. The new candidates land below rank 10 after reranking, so the gain shows up as ranking loss; the rewriter's value depends on the reranker. Documents moved from lost at retrieval to lost at ranking do not change nDCG@10. That is an interaction: the rewriter's value appears only with a reranker that can lift those documents. Check the oracle ceiling, which should have risen.

## Lesson 4: Per-query deltas, paired tests and confidence intervals

Is the +0.005 from Q real or noise? The ranking-metrics course introduced paired tests over queries; here we apply them to ablations. The key move is to keep the **per-query** scores of both variants and look at the 20 differences $d_i = \text{full}_i - \text{ablated}_i$, rather than at two means.

Pairing removes query difficulty from the comparison. In the toy, BM25 scores range from 0.246 to 0.606 across queries; that spread is much larger than most stage effects, and it cancels out when each query is compared with itself.

**Animation: Leave-one-out of Q, query by query (nDCG@10)**
1. Each column is one query run through both variants on the same harness. The mean delta is +0.005.
2. Coloring by sign: Q wins on 13 queries and loses on 7. Some losses are large (query 6: -0.065), so the small mean hides real movement.
3. Grouping by query type: on the 11 vocabulary-mismatch queries (highlighted) Q adds +0.028 on average; on the other 9 it costs -0.022. The mean averages two opposite effects.

The **paired randomization test** asks: if Q made no difference (the **null hypothesis**), the labels full and without-Q would be interchangeable within each query, so each $d_i$ could equally have been $-d_i$. Flip the signs of the deltas in every possible way, recompute the mean each time, and count how often its absolute value is at least the observed one. That fraction is the **p-value**: how often chance alone, under the null hypothesis, gives a mean delta at least as far from zero as the observed one. Counting both directions makes the test two-sided.

Smucker, Allan and Carterette describe this test for IR and estimated it with 100,000 random permutations for 50 topics (topics is the TREC word for test queries). With 20 queries there are only $2^{20} = 1{,}048{,}576$ sign patterns, so we can enumerate all of them and get the exact p-value.

```
import itertools
import numpy as np

def paired_randomization(full, ablated):
    # deltas in thousandths so the comparison is exact
    d = np.rint((np.array(full) - np.array(ablated)) * 1000).astype(np.int64)
    signs = np.array(list(itertools.product([1, -1], repeat=len(d))))
    null = signs @ d                 # sum of deltas under every relabeling
    return (np.abs(null) >= abs(d.sum())).mean()

# Q leave-one-out: 475,996 of 1,048,576 patterns, p = 0.454
# P leave-one-out: 2 of 1,048,576 patterns, p = 1.9e-06
```
*Exact two-sided paired randomization test by full enumeration. Comparing sums is equivalent to comparing means because n is fixed.*

**Animation: Null distribution of the mean delta for Q (all 2^20 sign flips)**
1. Share of the 1,048,576 sign patterns whose mean delta falls in each 0.005-wide bin. Under the null, means near zero are most common.
2. The observed mean, +0.0053, sits in the +0.005 bin. Patterns at least that far from zero in either direction make up 45.4% (exact count, not read from the bins): p = 0.454. No evidence that Q helps.

Contrast with P. Its leave-one-out deltas are positive on all 20 queries, so only two sign patterns (the observed one and its mirror) are as extreme: $p = 2/2^{20} \approx 1.9 \times 10^{-6}$. The paired t-test agrees closely with the randomization test on both: p = 0.453 for Q, and below 0.0001 for P.

Now ignore the pairing and compare the two lists of 20 scores with an unpaired (Welch) t-test: for P the p-value becomes 0.48. The same data looks like noise, because the spread between queries (standard deviations of 0.137 and 0.147) swamps a consistent +0.032.

$$
\bar d \pm t_{0.975,\,n-1}\,\frac{s_d}{\sqrt{n}} \qquad\qquad \text{ES} = \frac{|\bar d|}{s_d} = \frac{|t|}{\sqrt{n}}
$$
*Left: the 95% confidence interval is the mean delta plus or minus a t value times the standard error, $s_d$ over the square root of n ($s_d$ is the standard deviation of the deltas). Right: Sakai's effect size for a paired t-test, the mean delta over $s_d$, equal to t over the square root of n.*

For the toy, $n = 20$. The t value is $t_{0.975,19} \approx 2.093$: the point of the t distribution with $n - 1 = 19$ degrees of freedom that leaves 2.5% beyond it on each side, so 95% lies between. For Q the half-width is $2.093 \times 0.031 / \sqrt{20} \approx 0.0145$ around the unrounded mean 0.0053, and the effect size is $0.0053 / 0.031 \approx 0.17$:

- **Q** (leave-one-out): $\bar d = 0.005$, $s_d = 0.031$, 95% CI from -0.009 to +0.020, effect size 0.17. The interval includes zero and also includes gains almost four times the estimate: the experiment cannot tell.
- **P** (leave-one-out): $\bar d = 0.032$, $s_d = 0.024$, 95% CI from +0.021 to +0.043, effect size 1.36.

Report the interval, not just the p-value: it says how big the effect could plausibly be.

> **warn:** Queries are not the only noise source. If a stage is trained, its score also varies with the random seed. Use the same seeds and checkpoints for every stage you are not ablating, and when the ablated stage itself is retrained, run several seeds and report the spread, or a seed-to-seed swing can masquerade as a component effect.

A worked case. Suppose P is a trained model and we retrain it with 5 seeds (the random number seeds that set its initialization and the order of its training data), keeping everything else fixed. Seed 1 is the run in the tables above. Each seed gives its own leave-one-out delta for P, with its own query-level interval. (Simulated: each seed shifts all queries by a common amount with standard deviation 0.012, plus per-query noise.)

**Animation: P's leave-one-out delta for 5 training seeds (simulated)**
1. Seed 1, the run analysed above: delta +0.032, 95% CI +0.021 to +0.043 over queries.
2. All five seeds: +0.032, +0.034, +0.011, +0.044, +0.035. Seed 3's query CI (+0.000 to +0.022) and seed 4's (+0.032 to +0.057) do not even overlap. Each interval ignores the seed.

Bouthillier et al. measured this across five deep-learning benchmarks and recommend randomizing as many sources of variation as possible (weight initialization, data sampling, data augmentation and the whole hyperparameter search; they also name data order as one of these arbitrary choices) and accounting for that variance before claiming one pipeline beats another. For an ablation, two practical options:

- **Average per-query scores across seeds**, then run the paired test on the averages: here delta +0.031, query CI +0.021 to +0.042. This uses all runs, but its interval still reflects only query noise.
- **Report both intervals**: the query-level CI, and the spread of the mean delta across seeds (here +0.011 to +0.044; a t interval over the 5 seed means gives +0.016 to +0.046).

If the seed spread is as wide as the effect, the honest conclusion is that P helps on average, by an amount that depends on the seed.

**Quiz:** A colleague's ablation script sorts each run's per-query scores from best to worst before running a paired t-test. The test reports p < 0.001 for a stage. What went wrong?
A. Sorting broke the pairing: deltas now compare different queries, so the p-value is meaningless
B. Nothing; a paired t-test is invariant to the order of the queries
C. The t-test should have been replaced by the Wilcoxon signed-rank test
D. The p-value is fine but should be divided by the number of queries

*Answer:* A. Sorting broke the pairing: deltas now compare different queries, so the p-value is meaningless. Pairing works only if position i holds the same query in both runs. Sorting each run separately pairs the best query of one run with the best of the other, removing query-level noise artificially. Align runs by query id before differencing.

**Quiz:** Stage X has leave-one-out mean delta +0.004 on 20 queries, 95% CI from -0.011 to +0.019, p = 0.55. What is the best conclusion?
A. X has no effect and can be removed
B. X helps, since the mean delta is positive
C. The data are consistent with X hurting slightly or helping moderately; more queries are needed to decide
D. The test failed because 20 queries is below the minimum for a randomization test

*Answer:* C. The data are consistent with X hurting slightly or helping moderately; more queries are needed to decide. A non-significant result is not proof of zero effect. The interval spans small losses and gains several times the estimate. Whether to drop X then depends on its cost, which lesson 7 adds to the table.

## Lesson 5: Interaction effects and Shapley values

Two stages **interact** when the effect of one depends on whether the other is present. In a cascade this is common: a reranker can only promote relevant documents that the first stage put in its candidate list, so a first stage with better recall gives the reranker more to work with.

With four on/off stages there are 16 configurations. Evaluating all of them (a full factorial grid) shows every interaction directly.

**Animation: All 16 configurations (mean nDCG@10 over 20 queries)**
1. Rows set the front of the pipeline (Q, H), columns the rerankers (R, P). The corners are BM25 (0.450) and the full system (0.701).
2. R without H: 0.450 to 0.543, +0.093. R with H: 0.519 to 0.668, +0.149. The reranker gains 0.056 more on top of the better first stage: a positive interaction.
3. P only helps after R: P alone moves BM25 from 0.450 to 0.442, while P after R moves 0.543 to 0.569. Ablating P without R would wrongly call it harmful.
4. Q and H overlap: Q adds +0.045 without H (0.450 to 0.496) but about +0.002 with H (0.519 to 0.521). A negative interaction: both fix vocabulary mismatch.

$$
\text{interaction}(H,R) = \big[v(H{+}R) - v(H)\big] - \big[v(R) - v(\varnothing)\big] = (0.668 - 0.519) - (0.543 - 0.450) \approx +0.056
$$
*Interaction of H and R: R's gain with H on (0.668 minus 0.519) minus R's gain without H (0.543 minus 0.450), about +0.056. v(S) is mean nDCG@10 with the stages in S on and the others off. Zero means the effects simply add. Computed from unrounded means.*

Is +0.056 real? Lesson 4 insisted that every delta needs an interval, and an interaction is a delta of deltas, so it needs one too. The four means hide the per-query detail, but each query gives its own 2 x 2 contrast: $c_i = [v_i(H{+}R) - v_i(H)] - [v_i(R) - v_i(\varnothing)]$, from that query's scores in the four configurations. The interaction is the mean of the $c_i$, and a paired test applies to them exactly as to any other per-query deltas.

**Animation: H x R interaction contrast, query by query**
1. Each cell is one query's contrast: R's gain with H on minus R's gain with H off. The mean is +0.056, the number computed from the four means above.
2. 19 of 20 contrasts are positive; only query 6 is negative. Exact paired randomization (all 2^20 sign flips): p = 6 / 1,048,576, about 5.7e-06. 95% t interval: +0.043 to +0.070.

On the same queries, the other two pairs the grid suggested also come out far from zero: Q x H is -0.044 (95% CI -0.059 to -0.029), a likely overlap, and R x P is +0.034 (+0.021 to +0.048), likely dependence. Q x P, which nothing suggested, is +0.003 (p = 0.38). In SciPy, `scipy.stats.permutation_test` with `permutation_type='samples'` and `n_resamples=np.inf` enumerates every sign pattern and returns the same exact p-values. Test the interactions you planned to test, and treat pairs that the grid itself picked as leads to confirm on new queries; lesson 6 fits all of them at once in one model.

**Animation: Cumulative tables depend on the order you add stages**
1. Order Q, H, R, P: Q +0.045, H +0.025, R +0.148, P +0.032. Q looks substantial and H modest.
2. Order R, P, H, Q on the same 16 runs: R +0.093, P +0.026, H +0.127, Q +0.005. H now looks five times larger and Q nearly useless. Both tables sum to 0.251.

Every order is a valid accounting of the same total, which is why one cumulative table can mislead. The **Shapley value** from cooperative game theory (the study of how players who work together should split what they earn; Lloyd Shapley proposed this rule in 1953) removes the dependence on order: it averages each stage's marginal contribution over all $n!$ orders in which the stages could be added. Treat the stages as players and $v(S)$ as the payoff of coalition $S$. This is the classic formula that Lundberg and Lee restate in the SHAP (SHapley Additive exPlanations) paper (there, the players are input features).

The weight on each set $S$ of other stages is the share of all $n!$ orders in which exactly the stages of $S$ come before $i$: if $S$ holds $s$ stages, they can be ordered $s!$ ways and the remaining stages other than $i$ in $(n - s - 1)!$ ways. For $n = 4$, $4! = 24$ orders, so $S$ empty gets $0! \times 3!/24 = 6/24 = 1/4$, a set of size 1 or 2 gets $2/24 = 1/12$, and the set of all three others gets $1/4$.

$$
\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(n - |S| - 1)!}{n!}\,\big[v(S \cup \{i\}) - v(S)\big]
$$
*Stage i's Shapley value: for each set S of other stages, take i's gain v(S with i) minus v(S), weight it by the share of orders in which S comes just before i, and sum. For n = 4 the weights are 1/4 for S empty, 1/12 for each S of size 1 or 2, and 1/4 for S = all other three.*

**Animation: Three attributions of the same 0.251 gain**
1. Add-one-in deltas: they sum to 0.199, not 0.251, because the positive interactions (H with R, R with P) are counted for no one.
2. Leave-one-out deltas: they sum to 0.312, more than the total, because each interaction is credited to both partners.
3. Shapley values: Q +0.025, H +0.077, R +0.139, P +0.011. They sum to the total gain (0.252 here after rounding each value; 0.251 exactly), so each stage gets a share: R 55%, H 31%, Q 10%, P 4%.

> **warn:** Shapley values are a summary, not a full account. They need $v$ for all $2^n$ configurations (16 here; lesson 6 covers sampled orders and fractional designs for many components). They hide that P is harmful without R, and they average over queries. Report the interaction cells and per-query spread too.

> **key:** If two stages interact, no single number per stage tells the whole story. Test the key combinations (a 2 x 2 grid for a suspected pair), and when you need a per-stage split of the total, use Shapley values, which sum exactly to the full-minus-baseline gain.

**Quiz:** A team ablates its pairwise reranker by adding it directly to BM25 and finds it lowers nDCG. In production it always runs after a cross-encoder. What should they do?
A. Remove the pairwise reranker, since it hurts
B. Ablate it in the context where it runs: compare cross-encoder alone vs cross-encoder plus pairwise, with the same candidate depths
C. Report the add-one-in result as its Shapley value
D. Move the pairwise reranker before the cross-encoder

*Answer:* B. Ablate it in the context where it runs: compare cross-encoder alone vs cross-encoder plus pairwise, with the same candidate depths. P depends on R (an interaction). In the toy, P is -0.009 on BM25 but +0.026 after R and +0.032 in the full system. The decision-relevant ablation is the one in the shipped context.

**Quiz:** Stages A and B both fix the same failure, so they are almost fully redundant. Each adds +0.04 alone, and together they add +0.045. What do leave-one-out deltas show?
A. Both look nearly useless (about +0.005 each), even though removing both costs 0.045
B. Both look worth +0.04 each
C. A looks worth +0.045 and B worth 0
D. Leave-one-out cannot be computed for redundant stages

*Answer:* A. Both look nearly useless (about +0.005 each), even though removing both costs 0.045. Removing either one leaves the other to cover the failure, so each loses only 0.045 - 0.04 = 0.005. Leave-one-out undercounts redundant stages; Shapley gives each +0.0225 here. This is Q and H in the toy.

## Lesson 6: Many components: factorial ANOVA, fractional designs, sampled Shapley

Lesson 5 tested interactions one pair at a time. Four stages already have 6 pairs, 4 triples and one four-way term, and a real system has more switches: a rewriter, two retrievers, a fusion rule, a learned middle stage, two rerankers, a diversity step. Ten on/off components make $2^{10} = 1{,}024$ configurations.

This lesson gives three tools for that case: one model that estimates and tests every effect at once, designs that run a planned fraction of the grid, and a Shapley value estimated from sampled orders.

**Factorial ANOVA with queries as blocks.** Analysis of variance (ANOVA) explains the spread of the per-query scores as a sum of parts: a grand mean, an effect for each query (some queries are just harder), a main effect for each stage, an interaction term for each combination of stages, and leftover error. Every query is measured under all 16 configurations, so the query acts as a **block**: its difficulty is estimated and removed, just as pairing did in lesson 4.

Ferro and Silvello apply exactly this design to IR components. They build a *grid of points* from 6 stop lists, 6 stemmers or 8 kinds of n-grams (never both together) and 17 retrieval models, and fit a general linear mixed model (GLMM, a linear model in which topics are a random factor) with ANOVA to measure each component's effect and their interactions.

$$
y_{q,s} = \mu + \tau_q + \sum_{i \in s}\alpha_i + \sum_{\{i,j\} \subseteq s}\alpha_{ij} + \dots + \varepsilon_{q,s} \qquad \hat\omega^2 = \frac{df\,(F-1)}{df\,(F-1) + N}
$$
*Left: score of query q under configuration s, with grand mean, query effect, main effects, interactions and error. Right: Ferro and Silvello's effect size for a term with F statistic F and df degrees of freedom; N is the number of scores (320 here).*

```
import pandas as pd
import statsmodels.formula.api as smf
from statsmodels.stats.anova import anova_lm

# one row per (query, configuration): 20 x 16 = 320 rows
# columns: q (query id), Q, H, R, P (0 or 1), y (nDCG@10)
df = pd.DataFrame(rows)
fit = smf.ols("y ~ C(q) + C(Q) * C(H) * C(R) * C(P)", data=df).fit()
table = anova_lm(fit)
N = len(df)
table["omega2"] = table.df * (table.F - 1) / (table.df * (table.F - 1) + N)
print(table[["df", "F", "PR(>F)", "omega2"]])

#            df       F   PR(>F)  omega2
# C(q)       19   173.0   <1e-4   0.911
# C(Q)        1    40.8   <1e-4   0.111
# C(H)        1   406.2   <1e-4   0.559
# C(R)        1  1334.1   <1e-4   0.806
# C(P)        1     7.4   0.007   0.019
# C(Q):C(H)   1    32.3   <1e-4   0.089
# C(H):C(R)   1    60.8   <1e-4   0.157
# C(R):C(P)   1    22.0   <1e-4   0.061
# 8 other interaction terms: every F < 0.2
# Residual  285
```
*The 2^4 factorial ANOVA on the toy's 320 per-query scores (this run, statsmodels). F is the term's variance over the error variance; omega2 is a partial effect size, the term's size relative to the leftover error, so the values do not add up to 1.*

**Animation: Partial omega squared of each term, 2^4 ANOVA on the toy (does not sum to 1)**
1. Main effects: R has the largest effect, then H. Q is medium and P small by the usual rule of thumb (0.14 and above large, 0.06 to 0.14 medium, 0.01 to 0.06 small).
2. Interactions: H x R is a large effect (F = 60.8), Q x H medium (32.3) and R x P medium (22.0). The other eight interaction terms have F below 0.2, so their estimated omega squared is zero.

One table now shows what lesson 5 found pair by pair: R and H matter most, H and R reinforce each other, Q and H overlap (a negative interaction), and P depends on R. It also shows what lesson 5 did not test: no three- or four-way term is distinguishable from noise.

Two cautions. With one score per query and configuration, the error term *is* the query-by-configuration interaction; Ferro and Silvello note that the two cannot be separated without replicates. And many terms means many tests: Ferro and Silvello control the family error rate with Tukey's HSD; *Ranking metrics* covers that procedure.

A **main effect** here is the mean score with the stage on minus with it off, over all 320 scores: Q 0.024, H 0.076, R 0.138, P 0.010. It averages the stage's add-in gain over the 8 settings of the others with equal weights, so it is close to, but not the same as, the Shapley value, which weights those settings by orders.

**Fractional factorial designs.** When $2^n$ runs are too many, the NIST Engineering Statistics Handbook's answer is a planned fraction. A $2^{4-1}$ **half fraction** runs 8 of the 16 configurations, chosen by a **generator**: code each stage as +1 (on) or -1 (off) and set P's sign to the product of Q's, H's and R's. Then the product of all four signs is always +1, which is the **defining relation** I = QHRP.

The price is **aliasing**: in those 8 runs, some effects have identical sign columns, so the design estimates only their sum. Each main effect is aliased with the three-way interaction of the other three (Q with HRP), and two-way interactions are aliased in pairs: QH with RP, QR with HP, and QP with HR. NIST calls this **resolution IV**: no main effect is aliased with a two-factor interaction, but two-factor interactions are aliased with each other.

**Animation: The 8 runs of the 2^(4-1) half fraction (P = Q x H x R)**
1. The 8 runs: BM25 alone, every pair of stages, and the full system. Each run has an even number of stages on, which is what I = QHRP means.
2. P is not free: it is on exactly when an even number of Q, H and R are off, which is the product rule P = Q x H x R in plus or minus one coding.
3. In all 8 runs, the sign of Q times P equals the sign of H times R (their product is QHRP, always +1). The QP and HR interaction columns are identical, so only their sum can be estimated.

**Animation: Full grid (16 runs) vs half fraction (8 runs)**
1. Full grid: main effects Q 0.024, H 0.076, R 0.138, P 0.010. Interaction contrasts, averaged over the other stages: H x R +0.059 (Q x P only +0.003), Q x H -0.043 (R x P +0.035).
2. Half fraction: main effects 0.025, 0.076, 0.138, 0.011, nearly exact, because their three-way aliases are tiny. H x R plus Q x P reads +0.062, fine since Q x P is about zero.
3. But Q x H plus R x P reads -0.008: two real interactions of opposite sign cancel. The half fraction would report no interaction where the full grid has two. Aliased sums can hide effects.

Fractions scale. NIST's table of useful designs lists, for 11 two-level factors, a resolution IV design in 32 runs ($2^{11-6}$) and a resolution III design in 16 ($2^{11-7}$), instead of 2,048. Resolution III is cheaper but aliases main effects with two-factor interactions, which in a cascade (where interactions are the rule) can make a stage look useful because of a partner.

A practical sequence: screen many components with a resolution IV fraction, then run a full factorial or targeted 2 x 2 grids on the few stages and pairs that matter.

**Sampled Shapley values.** The exact Shapley value needs $v(S)$ for all $2^n$ configurations. Castro, Gomez and Tejada give a polynomial method based on sampling: draw $m$ random orders of the stages, add the stages one at a time in each order, record each stage's marginal gain, and average.

Each order is one draw of the quantity that the exact formula averages over all $n!$ orders, so the estimate is unbiased, and its standard error shrinks as $1/\sqrt{m}$, like any mean of independent draws: four times the orders halve the error. Each order's gains telescope to $v(N) - v(\varnothing)$, so the estimates always sum exactly to the total gain. One order touches $n + 1$ configurations, so $m$ orders need at most $mn + 1$ runs: for 20 components and 50 orders, at most 1,001 runs instead of 1,048,576.

```
import numpy as np

def sampled_shapley(v, stages, m, rng):
    """v maps a frozenset of stages to mean nDCG@10 (run on demand, cached)."""
    total = dict.fromkeys(stages, 0.0)
    for _ in range(m):
        on = frozenset()
        for s in rng.permutation(stages):      # one random order
            total[s] += v[on | {s}] - v[on]    # marginal gain of s here
            on = on | {s}
    return {s: total[s] / m for s in stages}

rng = np.random.default_rng(1)
est = sampled_shapley(v, list("QHRP"), m=50, rng=rng)
# exact:      Q 0.025  H 0.077  R 0.139  P 0.011
# 50 orders:  Q 0.024  H 0.069  R 0.149  P 0.008  (sum 0.2505, exact)
# std error over 500 repeats, R: m=10 0.012, m=50 0.0058, m=200 0.0027
```
*Sampled Shapley on the toy's 16 configuration means (this run). The R error after 50 orders, +0.010, is under 2 standard errors.*

**Animation: Shapley values: exact vs 50 sampled orders**
1. Exact Shapley values from all 16 configurations (lesson 5): Q 0.025, H 0.077, R 0.139, P 0.011.
2. One estimate from 50 random orders: Q 0.024, H 0.069, R 0.149, P 0.008. The ranking of stages is right and the sum is exact; individual values are off by up to 0.010.

> **warn:** With 4 stages, sampling is pointless: the exact value needs only 16 runs. Sampling pays when $2^n$ is far larger than $mn$. Report the number of orders and a standard error (repeat the sampling, or use the spread of each stage's gains over orders), and remember that Shapley values still hide interactions: pair them with the ANOVA or 2 x 2 grids.

> **key:** For many components: fit a factorial ANOVA with queries as blocks to test every effect in one table, screen with a resolution IV fraction when the full grid is too big and know which effects are aliased, and estimate Shapley values from sampled orders with a reported standard error.

**Quiz:** You have 11 on/off components and budget for 32 runs on your query set. Which design fits, and what can it not tell you?
A. A full factorial on 5 of the components, ignoring the rest
B. Leave-one-out on all 11: it uses only 12 runs and shows all interactions
C. A 2^(11-6) resolution IV fraction: main effects are clear of two-way interactions, but two-way interactions are aliased with each other, so it cannot say which pair interacts
D. A 2^(11-7) resolution III fraction: it estimates every two-way interaction separately

*Answer:* C. A 2^(11-6) resolution IV fraction: main effects are clear of two-way interactions, but two-way interactions are aliased with each other, so it cannot say which pair interacts. NIST lists a 32-run resolution IV design for 11 factors. Main effects are aliased only with three-way and higher terms, which are usually small. Two-way interactions come out as sums, so a follow-up grid is needed to attribute one. Resolution III would alias main effects with two-way interactions.

**Quiz:** In a half fraction, the aliased estimate Q x H + R x P is -0.008. A colleague concludes that neither pair interacts. What is wrong?
A. Nothing; -0.008 is within noise, so both are zero
B. Only the sum is estimated; two real interactions of opposite sign can cancel, as in the toy (-0.043 and +0.035)
C. Half fractions cannot estimate any interaction
D. The colleague should have used Shapley values, which separate aliased effects

*Answer:* B. Only the sum is estimated; two real interactions of opposite sign can cancel, as in the toy (-0.043 and +0.035). Aliased effects have identical columns in the 8 runs, so no analysis of those runs can separate them. Run the 4-run 2 x 2 grid for each suspected pair, or the other half of the design (the full grid), to resolve them.

## Lesson 7: Reporting an ablation people can trust

A useful ablation table lets a reader redo your decision. For each variant, report:

1. the configuration, with every held-fixed setting stated once (query set and size, qrels, metric and cutoff, candidate depths, seeds, tuning procedure);
2. the mean score and the **delta** against a named reference (the full system for leave-one-out);
3. a 95% **confidence interval** on the delta, the **paired test** used and its p-value, and an effect size;
4. win/tie/loss counts over queries, which reveal mixed effects such as Q's 13 wins and 7 losses;
5. **cost**: latency or model inferences per query for each stage;
6. **Judged@10** per row, and the planned rows rerun on at least one out-of-domain collection.

Sakai's review of 840 SIGIR (the ACM conference on information retrieval) and 215 TOIS (ACM Transactions on Information Systems) papers (2006 to 2015) found that over half of the papers with significance tests reported neither p-values nor test statistics, and that the situation was not improving. Sakai argues for reporting p-values and effect sizes, because saying "significant at 0.05" leads to dichotomous thinking. The paper also notes that with enough topics any tiny difference becomes significant, and that too few topics miss real differences: Sakai's topic set size design, which picks the number of topics from the smallest difference you want to detect, the score variance and the error rates you accept, suggests about 300 topics for a paired t-test to reliably detect a 0.05 difference in mean average precision (MAP) with 80% power (an 80% chance of detecting a real difference of that size).

The same reasoning sizes an ablation, with one caution. The 95% interval's half-width is about $1.96 \times s / \sqrt{n}$: $s/\sqrt{n}$ is the standard error of the mean delta, and 1.96 is the normal distribution's point with 2.5% beyond it on each side, which the t value approaches as n grows. Setting $1.96\,s/\sqrt{n}$ at most a target $h$ and solving gives $n \ge (1.96\,s/h)^2$.

That rule sizes the *interval*, not the *power*. If the true delta is exactly $h$, the estimate falls below $h$ about half the time, and then the interval reaches zero: the half-width rule gives only about 50% power to detect a delta of $h$.

$$
n \ge \left(\frac{(z_{1-\alpha/2} + z_{1-\beta})\, s}{\delta}\right)^2 = \left(\frac{(1.96 + 0.84) \times 0.031}{0.005}\right)^2 \approx 302
$$
*Queries needed to detect a true delta of size delta with power 1 - beta (here 80%, so z is 0.84) in a two-sided test at alpha = 0.05; normal approximation. For Q's spread, about twice the 148 that the half-width rule gives.*

This is the normal approximation behind Sakai's topic set size design; *Ranking metrics* works it through, raising n until the paired t-test's power, computed with the noncentral t distribution, reaches the target. Use the half-width rule when you want to *estimate* an effect to a given precision, and the power rule when you want to *detect* one.

**Animation: How many queries to pin down a small delta?**
1. With Q's spread of deltas (s = 0.031), the interval half-width falls as 1/sqrt(n). Simplified: normal approximation, assuming the spread stays the same as queries are added.
2. To resolve an effect as small as 0.005 (half-width below 0.005), you need about (1.96 x 0.031 / 0.005)^2, roughly 148 queries. The toy's 20 queries give about 0.014.
3. Less noisy deltas need fewer queries: with s = 0.0235 (P's spread) even 20 queries pin the delta to about plus or minus 0.01. Pairing helps by shrinking s.

**Many variants means many tests.** The 16 toy configurations give $16 \times 15 / 2 = 120$ pairs. Testing every pair at 0.05 almost guarantees false positives; test the comparisons you planned (the four leave-one-out rows, plus the interactions you suspect), or use a multiple comparison procedure. The ranx library's `compare` runs paired tests across runs: its `stat_test` can be `"student"` (paired t-test, the default), `"fisher"` (randomization, 1000 permutations by default) or `"tukey"` (Tukey's HSD, honestly significant difference, across all runs; lowercase, although the docstring writes "Tukey"), and its default significance threshold `max_p` is 0.01.

```
from ranx import Qrels, Run, compare

qrels = Qrels.from_file("qrels.trec", kind="trec")
runs = [Run.from_file(f"runs/{name}.trec", kind="trec", name=name)
        for name in ["full", "no_Q", "no_H", "no_R", "no_P"]]

report = compare(
    qrels=qrels,
    runs=runs,
    metrics=["ndcg@10", "recall@100"],
    stat_test="fisher",      # paired randomization test
    n_permutations=100_000,  # default is 1000
    max_p=0.01,
)
print(report)
```
*Leave-one-out runs compared with ranx. Recall@100 at the candidate stage shows whether a first-stage ablation changed what rerankers could see.*

**Cost belongs in the table.** A stage's value is quality per unit of latency or compute. Nogueira et al. measure cost as model inferences per query: $k_0$ for monoBERT and $k_1(k_1-1)$ for duoBERT's all-pairs aggregation, because duoBERT scores every ordered pair: $k_1$ choices for the first passage times $k_1 - 1$ for the second. They report that, compared with $k_0 = 1000$, monoBERT achieves more than half the gain with around a fifth of the inferences, and that duoBERT at $k_1 = 20$ (with binary aggregation on MS MARCO) gets close to the maximum score with only a 40% latency increase over monoBERT alone.

In the toy, R scores 100 candidates (100 inferences) and P compares all ordered pairs of the top 10 ($10 \times 9 = 90$ inferences). P's Shapley share is 4% of the gain for nearly half of the reranking inferences, a fact the table should show.

**Does the conclusion transfer?** An ablation on one query set says what each stage adds on that distribution. The BEIR authors found that a model's in-domain performance does not correlate well with how it generalizes, and that no single approach consistently outperforms the others on all 18 of their datasets. A stage that earns its place on MS MARCO dev can be neutral or harmful elsewhere; in lesson 8 an MS MARCO cross-encoder (max_length 256) lowers nDCG@10 on SciFact.

So rerun the planned leave-one-out rows on at least one out-of-domain collection and report the deltas per collection, side by side, rather than pooled into one average.

> **key:** Report per-stage deltas with intervals, the paired test and effect size, win/loss counts, interaction cells for stages that depend on each other, and cost, all on one stated harness. A bare column of mean scores invites the wrong conclusion.

**Quiz:** Leave-one-out on MS MARCO dev says stage X adds +0.021 MRR@10 (95% CI +0.012 to +0.030). On two BEIR datasets the same rows give -0.002 (CI -0.015 to +0.011) and +0.001 (CI -0.009 to +0.011). How do you report X?
A. Average the three deltas into one number and report X as helpful
B. Report only MS MARCO, since it has the most queries
C. Drop the BEIR results, since they are not significant
D. Report all three per collection: X helps in domain and shows no detectable effect out of domain, so its value depends on the target data

*Answer:* D. Report all three per collection: X helps in domain and shows no detectable effect out of domain, so its value depends on the target data. Per-collection deltas with intervals show that X's gain does not transfer, which is exactly what a reader deciding whether to deploy X on their own data needs. Pooling hides that, and dropping non-significant rows biases the report.

**Quiz:** Your ablation over 5,000 production queries shows that removing a 30 ms stage lowers nDCG@10 by 0.0008, with p = 0.002. What is the most defensible reading?
A. The stage is clearly valuable because p is far below 0.05
B. The p-value must be wrong, since such a small delta cannot be significant
C. Rerun with 20 queries to check whether the effect survives
D. The effect is probably real but tiny; weigh 0.0008 nDCG (and its interval) against 30 ms per query

*Answer:* D. The effect is probably real but tiny; weigh 0.0008 nDCG (and its interval) against 30 ms per query. With thousands of queries, tiny differences become significant, as Sakai stresses. Significance says the effect is likely nonzero; the delta, its interval and the cost decide whether it matters. Fewer queries would only lose power.

**Quiz:** You ran all 16 configurations of a 4-stage pipeline and tested every pair at alpha = 0.05 with independent paired t-tests. Three pairs come out significant. What is the main concern?
A. Paired t-tests cannot be used for nDCG
B. With 120 tests, several false positives are expected by chance; plan the comparisons or use a procedure such as Tukey's HSD
C. Sixteen configurations are too few for a full factorial design
D. The result is fine as long as the three pairs share a stage

*Answer:* B. With 120 tests, several false positives are expected by chance; plan the comparisons or use a procedure such as Tukey's HSD. At 0.05 per test, 120 tests yield about 6 false positives on average even if nothing differs. Restrict to planned comparisons (leave-one-out rows, suspected interactions) or control the familywise error.

## Lesson 8: Lab: ablate a real retrieve-then-rerank pipeline on SciFact

Every number so far came from a simulation. Now ablate a real pipeline and fill in the table lesson 7 prescribes. The setup is the one from *Hybrid search: fusing BM25 and dense retrieval*: BEIR's **SciFact** (5,183 abstracts, 300 test claims, 809 train claims), BM25 with bm25s ($k_1 = 1.2$, $b = 0.75$, Porter stemming, bm25s' 33-word English stop list), all-MiniLM-L6-v2 as the dense retriever, RRF with k = 60 over each retriever's top 100 (ties keep insertion order), and `cross-encoder/ms-marco-MiniLM-L6-v2` (max_length 256) reranking the fused top 100. The shared numbers match: BM25 0.677, MiniLM 0.645, RRF 0.718. Small analysis details move them: PyStemmer's `"english"` (Snowball) stemmer instead of `"porter"` gives BM25 0.679.

Unless labelled as an earlier run, every number below came from this setup, run on a CPU with two threads (PyTorch 2.15, sentence-transformers 6.3). Rerun the scripts rather than trusting copied figures.

**Animation: The pipeline and its leave-one-out variants**
1. Full system: BM25 and MiniLM each hand their top 100 abstracts to RRF, which fuses them, and the cross-encoder (CE) reorders the fused top 100.
2. No CE: the fused RRF order is final. No MiniLM: CE reranks BM25's top 100. No BM25: CE reranks MiniLM's top 100. Same claims, qrels, metric and depth in every row.
3. A trained component: a small linear head that rescores the RRF top 50 from four signals (BM25, cosine, CE logit, RRF score). It is trained on train claims with 3 seeds.

```
import numpy as np, torch, bm25s, Stemmer
from sentence_transformers import SentenceTransformer, CrossEncoder
torch.set_num_threads(2)
# corpus, docs (title + abstract), queries, qrels: BEIR SciFact files
stem = Stemmer.Stemmer("porter")       # Porter; "english" is Snowball
bm = bm25s.BM25(k1=1.2, b=0.75)
bm.index(bm25s.tokenize(docs, stopwords="en", stemmer=stem))
enc = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2", device="cpu")
E = enc.encode(docs, batch_size=64, normalize_embeddings=True)
ce = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2", device="cpu", max_length=256)

def rrf(lists, k=60):
    s = {}
    for lst in lists:
        for r, d in enumerate(lst, 1):
            s[d] = s.get(d, 0) + 1 / (k + r)
    return sorted(s, key=lambda d: -s[d])   # ties keep insertion order

cache = {}
for qid in test:
    q = queries[qid]
    tok = bm25s.tokenize([q], stopwords="en", stemmer=stem, return_ids=False)[0]
    lex = bm.get_scores(tok)
    sem = E @ enc.encode(q, normalize_embeddings=True)
    lt = list(np.argsort(-lex, kind="stable")[:1000])
    st = list(np.argsort(-sem, kind="stable")[:1000])
    fused = rrf([lt[:100], st[:100]])        # top-100 windows
    cand = list(dict.fromkeys(lt[:100] + st[:100] + fused[:100]))
    # pointwise CE: score every candidate of every variant once,
    # so each ablated variant is a re-sort, not a new model run
    ce_s = dict(zip(cand, ce.predict([(q, docs[d]) for d in cand], batch_size=32)))
    cache[qid] = dict(bm25=lt, dense=st, rrf=fused, ce=ce_s)
```
*Score every stage once per test claim and cache the results. Because the cross-encoder is pointwise, scoring the union of all variants' candidate lists once makes every ablated variant a re-sort.*

```
from scipy import stats

def ce_rerank(c, lst, depth=100):              # same depth for every variant
    head = sorted(lst[:depth], key=lambda d: -c["ce"][d])
    return head + lst[depth:]

variants = {
    "full":       lambda c: ce_rerank(c, c["rrf"]),
    "no CE":      lambda c: c["rrf"],
    "no MiniLM":  lambda c: ce_rerank(c, c["bm25"]),
    "no BM25":    lambda c: ce_rerank(c, c["dense"]),
}
per = {v: np.array([ndcg10(f(cache[q]), rel[q]) for q in test])
       for v, f in variants.items()}

def row(name, ref="full", n_perm=100_000, rng=np.random.default_rng(0)):
    d = per[ref] - per[name]                    # full minus variant, by query id
    hw = stats.t.ppf(0.975, len(d) - 1) * d.std(ddof=1) / np.sqrt(len(d))
    flips = rng.choice([-1, 1], size=(n_perm, len(d)))
    p = np.mean(np.abs((flips * d).mean(1)) >= abs(d.mean()))
    return dict(mean=per[name].mean(), delta=d.mean(), ci=(d.mean() - hw, d.mean() + hw),
                p=p, es=abs(d.mean()) / d.std(ddof=1),
                wtl=((d > 0).sum(), (d == 0).sum(), (d < 0).sum()))
```
*The variants and one ablation row: per-query deltas aligned by query id, a 95% t interval, a paired randomization test with 100,000 sign flips, effect size and win/tie/loss counts.*

**Predict:** The CE is the most expensive stage, and on MS MARCO a cross-encoder roughly doubles BM25's MRR@10 (lesson 1). On SciFact, what will removing it from the full system do to nDCG@10?

*Answer:* Removing the CE **raises** nDCG@10, from 0.677 to 0.718. The CE replaces the fused order with its own, and this small model, trained on MS MARCO web questions, orders scientific claims and abstracts worse than RRF does, at least as configured here: max_length 256 cuts 81% of these claim plus abstract pairs. At max_length 512 (12% still cut) it scores 0.686, better but still 0.031 below RRF (p = 0.04), so truncation explains only part of the loss. *Hybrid search* reports the same 0.677 against 0.718. A row that removes the stage from the shipped system is what shows that it is a net cost.

**Animation: SciFact test nDCG@10 by variant (300 claims, this run)**
1. The four leave-one-out rows: full 0.677, no CE 0.718, no MiniLM 0.679, no BM25 0.682. Dropping either retriever changes almost nothing once the CE has the last word.
2. The trained head, three seeds: 0.740, 0.740, 0.745. In this run the seed moves the mean by only 0.005, a fifth of the head's gain over RRF.

The table, with deltas as full minus variant (what dropping the stage costs):

- **no CE**: 0.718, delta -0.041 (95% CI -0.070 to -0.012), p = 0.006, effect size 0.16, full wins/ties/losses 41/187/72. Recall@100 0.948, unchanged: same candidates.
- **no MiniLM**: 0.679, delta -0.002 (-0.009 to +0.004), p = 0.50, ES 0.04, 3/287/10. Recall@100 falls from 0.948 to 0.919.
- **no BM25**: 0.682, delta -0.005 (-0.014 to +0.005), p = 0.36, ES 0.06, 5/276/19. Recall@100 0.925.

The fusion adds about 3 points of recall@100, but under the CE that recall buys nothing: the CE puts the extra relevant abstracts below rank 10. Without the CE, the fusion is worth +0.040 over BM25 (p = 0.0006, the same as in *Hybrid search*): the same stage is valuable or useless depending on what runs after it.

```
from ranx import Qrels, Run, compare

qrels = Qrels({q: {doc_id[d]: 1 for d in rel[q]} for q in test})
def to_run(lists, name):                    # rank-based scores, top 100
    return Run({q: {doc_id[d]: 1 / (i + 1) for i, d in enumerate(lists[q][:100])}
                for q in test}, name=name)

print(compare(qrels=qrels, runs=[to_run(r, n) for n, r in runs.items()],
              metrics=["ndcg@10", "recall@100"], stat_test="fisher",
              n_permutations=10_000, max_p=0.01, random_seed=42))

#    Model      NDCG@10    Recall@100
# a  full       0.677      0.948
# b  no_CE      0.718 (better than a, c)
# c  no_MiniLM  0.679      0.919
# d  no_BM25    0.682      0.925
# e  head_s0    0.740 (better than a, c, d)
# superscripts mark p <= max_p; no_CE vs full (p = 0.006 in our
# 100,000-flip test) clears max_p = 0.01 in this setup; head_s0 vs
# no_CE (p = 0.010 there) and no_CE vs no_BM25 do not
```
*The same runs through ranx compare (Fisher randomization test, 10,000 permutations; output abridged). Its default max_p = 0.01 is stricter than 0.05; the no CE row clears it here, but sat right on the line (p = 0.010) in the earlier run with the Snowball stemmer and RRF over each top 1,000.*

**The trained component over 3 seeds.** The head is a trained stage, so its row needs the seed treatment from lesson 4. Against the RRF order it replaces:

- seed 0: +0.022 (95% CI +0.005 to +0.040), p = 0.010;
- seed 1: +0.023 (+0.008 to +0.037), p = 0.002;
- seed 2: +0.027 (+0.012 to +0.042), p = 0.0002.

Averaging each claim's score over the three seeds gives +0.024 (+0.009 to +0.039), p = 0.001. Here the seed moves the mean by 0.005 and every seed tells the same story. That is this setup, not a rule: an earlier run of this lab with the Snowball stemmer and RRF over each top 1,000 gave seeds +0.005 (p = 0.58), +0.021 (p = 0.019) and +0.017 (p = 0.070), seed-averaged +0.014 (-0.002 to +0.031). You learn the seed spread only by measuring it, every time.

```
def train_head(seed, W=50, epochs=3):
    torch.manual_seed(seed)                      # initialization
    rng = np.random.default_rng(seed)            # data order and negatives
    lin = torch.nn.Linear(4, 1)                  # BM25 z, cosine z, CE z, RRF score
    opt = torch.optim.Adam(lin.parameters(), lr=0.05)
    for _ in range(epochs):
        for i in rng.permutation(len(train_lists)):
            X, y = train_lists[i]                # RRF top 50 of one train claim
            s = lin(X).squeeze(1)
            pos, neg = s[y], s[~y]
            pick = rng.choice(len(neg), min(10, len(neg)), replace=False)
            diff = pos[:, None] - neg[torch.from_numpy(pick)][None, :]
            loss = torch.nn.functional.softplus(-diff).mean()   # pairwise loss
            opt.zero_grad(); loss.backward(); opt.step()
    return lin

heads = [train_head(s) for s in (0, 1, 2)]       # 3 seeds, same everything else
```
*The trained head: a linear scorer over four per-candidate signals with a pairwise logistic loss on 300 sampled train claims (280 have a relevant abstract in their RRF top 50; the rest are skipped). The seed sets the initialization, the data order and the sampled negatives.*

**Cost.** Median time per claim over 50 test claims, measured while other jobs were loading the CPU: BM25 0.4 ms, dense retrieval 5.5 ms (encode the claim, then a dot product with 5,183 vectors), RRF 0.04 ms, and the cross-encoder 1,590 ms for 100 pairs (346 ms for 20). In the same run, fixed 256-token pairs went through at 65 pairs per second, against the 123 that *Multi-stage retrieval* measured (804 ms for 100 real pairs there), so this run went at about half speed; an earlier, more loaded run took 2,330 ms. Absolute timings move with load, but the ratio does not: the CE is over 99% of the query time and, on this data at max_length 256, lowers quality, so as a stage that replaces the fused order it is not worth its cost. The head needs CE logits only for its 50 candidates, about half the CE@100 cost and still nearly all of the query time, yet it beats the fused order on every seed: the CE's score is a useful signal, and the way the full system used it is what hurts, so the next row to run is the head without that signal.

> **warn:** SciFact's qrels list only relevant abstracts, so Judged@10 cannot be computed: judged and unjudged non-relevant abstracts look the same (see *Ranking metrics*). Before reporting that a first stage adds nothing, inspect a sample of its top 10 for relevant but unjudged abstracts, as lesson 2 requires. And these results are for one collection: lesson 7's out-of-domain rule applies.

> **key:** A real ablation is a cached scoring pass plus re-sorts: hold claims, qrels, depth and checkpoints fixed, write one row per variant with delta, interval, paired test, effect size, win/tie/loss, recall of the candidate list, cost and seed spread for trained parts. Here it showed the most expensive stage, at max_length 256, lowering quality.

**Quiz:** Your hybrid first stage beats BM25 by +0.01 nDCG@10 on a pooled TREC collection, but its Judged@10 is 0.70 against BM25's 0.95. What must you do before reporting the delta?
A. Nothing; a positive delta is conservative, so report it
B. Report the delta as significant only if p < 0.01
C. Judge the hybrid's unjudged top-10 documents (or report a judged-only score next to it), because 30% of its top 10 counted as non-relevant by default
D. Switch to recall@100, which ignores unjudged documents

*Answer:* C. Judge the hybrid's unjudged top-10 documents (or report a judged-only score next to it), because 30% of its top 10 counted as non-relevant by default. Unjudged documents count as non-relevant, so the hybrid is scored against a pool it did not help build. The +0.01 is probably an underestimate: judging holes can only add relevant documents, and the hybrid has six times as many. BEIR's TREC-COVID re-judging raised a dense retriever by +0.074. Recall@100 has the same problem.

**Quiz:** An earlier run of this lab (Snowball stemmer, RRF over each retriever's top 1,000) gave the head p = 0.58, 0.019 and 0.070 against RRF for seeds 0, 1 and 2. Which report is defensible?
A. Report all three seeds and the seed-averaged row (+0.014, CI -0.002 to +0.031): a likely small gain not yet shown on 300 claims
B. Report seed 1, since it is the best run of the three
C. Report seed 0, since the most conservative seed is safest
D. Average the three p-values, giving p = 0.22

*Answer:* A. Report all three seeds and the seed-averaged row (+0.014, CI -0.002 to +0.031): a likely small gain not yet shown on 300 claims. Picking the best seed is selection on noise, the same error as picking the best of many configurations on the test set. Reporting every seed with the seed-averaged interval shows both the effect and how much the seed moves it. Averaging p-values has no valid interpretation.

## Sources

- [Nogueira, Yang, Cho, Lin (2019): Multi-Stage Document Ranking with BERT (monoBERT, duoBERT)](https://arxiv.org/abs/1910.14424)
- [Santhanam et al. (2021): ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction](https://arxiv.org/abs/2112.01488)
- [Formal et al. (2021): SPLADE v2: Sparse Lexical and Expansion Model for Information Retrieval](https://arxiv.org/abs/2109.10086)
- [Lipton and Steinhardt (2018): Troubling Trends in Machine Learning Scholarship](https://arxiv.org/abs/1807.03341)
- [Smucker, Allan, Carterette (CIKM 2007): A Comparison of Statistical Significance Tests for IR Evaluation](https://ciir-publications.cs.umass.edu/pub/web/getpdf.php?id=744)
- [Sakai (SIGIR 2016): Statistical Significance, Power, and Sample Sizes: A Systematic Review of SIGIR and TOIS, 2006-2015](https://static.aminer.org/pdf/20170130/pdfs/sigir/wsby64dh28ioeolu9rzgt5dvmsjmahi3.pdf)
- [Sakai (2014): Statistical Reform in Information Retrieval? SIGIR Forum 48(1)](https://sigir.org/files/forum/2014J/2014J_sigirforum_Article_TetsuyaSakai.pdf)
- [Lundberg and Lee (2017): A Unified Approach to Interpreting Model Predictions (Shapley values)](https://arxiv.org/abs/1705.07874)
- [ranx documentation: compare and statistical tests](https://amenra.github.io/ranx/compare/)
- [Thakur et al. (2021): BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)
- [Arabzadeh, Vtyurina, Yan, Clarke (2021): Shallow pooling for sparse labels](https://arxiv.org/abs/2109.00062)
- [Dodge et al. (2019): Show Your Work: Improved Reporting of Experimental Results](https://arxiv.org/abs/1909.03004)
- [Bouthillier et al. (2021): Accounting for Variance in Machine Learning Benchmarks](https://arxiv.org/abs/2103.03098)
- [Ferro and Silvello (JASIST 2018, preprint): Towards an Anatomy of IR System Component Performances](https://www.dei.unipd.it/~ferro/papers/2017/JASIST2017_FS.pdf)
- [NIST/SEMATECH e-Handbook of Statistical Methods: fractional factorial design specifications and design resolution](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3344.htm)
- [NIST/SEMATECH e-Handbook: summary tables of useful fractional factorial designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3347.htm)
- [Castro, Gomez, Tejada (2009): Polynomial calculation of the Shapley value based on sampling, Computers and Operations Research 36(5)](https://doi.org/10.1016/j.cor.2008.04.004)
- [SciPy documentation: scipy.stats.permutation_test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html)
- [Sentence Transformers documentation: Cross-Encoder usage](https://sbert.net/docs/cross_encoder/usage/usage.html)
- [bm25s: fast lexical search in Python (source and docs)](https://github.com/xhluca/bm25s)
- [statsmodels documentation: ANOVA for linear models (anova_lm)](https://www.statsmodels.org/stable/generated/statsmodels.stats.anova.anova_lm.html)
