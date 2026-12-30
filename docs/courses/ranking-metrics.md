# Ranking metrics: precision@k, recall@k, NDCG, MRR

Go past the formulas: the conventions inside P@k, AP, RR, nDCG, ERR and RBP, diversity metrics for ambiguous queries, why metrics disagree, tool defaults that change numbers, and how to test a difference.

Search and retrieval · Core · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/ranking-metrics

Why it matters: Formal ranking metrics extend basic search evaluation.

Prerequisites: [Search evaluation basics: precision, recall, MAP, MRR and nDCG](https://devdump.katkode.com/courses/study-search-evaluation-basics.md)

## What you will learn

- Compute P@k, R@k, AP@k and RR and explain how cutoffs, divisors and short runs change them
- Compute DCG and nDCG with linear and exponential gain, with the ideal taken from the qrels
- Compute ERR from the cascade model and explain how it differs from DCG's position-only discount
- Compute RBP at several persistence values and bound the effect of unjudged documents with its residual
- Compute alpha-nDCG and ERR-IA for an ambiguous query and explain why plain nDCG misses redundancy
- Explain why metrics disagree on the same runs and pick one that matches the user and task
- Spot tie, ideal-set, missing-query and gmax pitfalls and evaluate real runs with two libraries
- Test many systems with ANOVA and randomised Tukey HSD, and size a query set for a target difference

## Lesson 1: Cutoff metrics and the divisors hidden inside them

The prerequisite course defined P@k (precision at k), R@k (recall at k), AP (average precision) and RR (reciprocal rank) on one ranking. This course is about what happens when you actually use them: the conventions hidden inside each formula, why different metrics crown different winners, and the implementation details that silently change numbers. We check every number with four tools: trec_eval, the TREC evaluation program from the prerequisite; pytrec_eval, a Python wrapper around it; ir_measures, a Python library that gives one interface to trec_eval and other evaluators; and ranx, a separate Python library of fast ranking metrics.

We will use one toy query, q1, for the whole course. Its **qrels** (the relevance judgments) grade documents on a 0 to 3 scale:

- `h` is grade 3 (highly relevant).
- `g` and `u` are grade 2.
- `m1`, `m2`, `m3` are grade 1 (marginal).
- `x` and `y` were judged grade 0; `z` and `w` were never judged.

We write $R$ for the number of relevant documents: counting any grade of at least 1 as relevant, $R = 6$. Note that `u` is relevant but no run below retrieves it.

Three systems return a top 5 for q1. Each cell shows the grade of the document at that rank:

- **Run A**: g, m1, m2, m3, x, grades 2, 1, 1, 1, 0. Many relevant results, none excellent.
- **Run B**: h, x, y, z, w, grades 3, 0, 0, 0, 0. The single best document first, then junk.
- **Run C**: x, h, g, y, m1, grades 0, 3, 2, 0, 1. Strong documents, but not at rank 1.

Which run is best? That question has no answer until you say what the user wants, and each metric is a different, implicit answer to that question.

**Animation: P@k and R@k as each run is read top to bottom**
1. Run A, k = 1: grade 2 counts as relevant (threshold: grade at least 1). P@1 = 1/1 = 1.0, R@1 = 1/6 = 0.167.
2. Run A, k = 4: four marginal-or-better hits in a row. P@4 = 1.0 and R@4 = 4/6 = 0.667. Binary metrics cannot see that none of them is excellent.
3. Run A, k = 5: x is grade 0. P@5 = 0.8, R@5 stays 0.667. Recall never falls as k grows; precision falls on every miss.
4. Run B: the grade 3 document at rank 1, then four misses. P@k falls 1.0, 0.5, 0.33, 0.25, 0.2 and R@5 = 1/6. Its one great result is invisible to these metrics beyond k = 1.
5. Run C: junk at rank 1, then h and g. P@1 = 0 but P@5 = 0.6 and R@5 = 0.5. Order inside the top 5 does not affect P@5 at all.

Two details of cutoff metrics bite in practice.

**The ceiling of P@k.** If a query has fewer relevant documents than $k$, a perfect ranking still scores $R/k$. A query with 2 relevant documents caps P@10 at 0.2, so averaging P@10 over queries mixes ranking quality with how many relevant documents each query happens to have. **R-precision** (precision at rank $R$) avoids this: at rank $R$ a perfect system scores 1.0, and precision equals recall there. trec_eval's documentation calls it a single point measure that averages well for exactly that reason.

**Short runs.** trec_eval's help text for its cutoff measures says that if the cutoff is larger than the number of documents retrieved, nonrelevant documents are assumed to fill the rest. So for R = 6, Run A's R-precision is 4/6 = 0.667 even though it returned only 5 documents.

> **warn:** **Recall@k is not Success@k.** Some papers report "Recall@k" meaning *at least one relevant document is in the top k*. The ir_measures documentation calls that **Success@k** (recommender-system papers often call it hit rate, HR@k) and reserves R@k for the fraction of all relevant documents retrieved. For q1 every run has Success@5 = 1, while R@5 ranges from 0.167 to 0.667. Check which one a paper means before comparing numbers.

**AP at a cutoff** has a convention problem of its own. AP sums the precision at each relevant hit, then divides by something. For Run A the hits are at ranks 1 to 4, each with precision 1, so the sum is 4. The divisor is where tools differ:

- trec_eval's `map_cut` (its AP computed at cutoffs), ir_measures `AP@k` and ranx `map@k` divide by **all** relevant documents, $R = 6$: AP@5 = 0.667.
- The widely copied Kaggle `apk` function (short for average precision at k) in the [ml_metrics](https://github.com/benhamner/Metrics) package divides by $\min(R, k) = 5$: AP@5 = 0.8.
- A homemade version that divides by the number of hits found gives 1.0, which is a bug: it rewards returning fewer documents.

**Animation: AP@5 for the same three runs under three divisors**
1. Divide by R = 6 (trec_eval map_cut, ir_measures AP@5). A 0.667, B 0.167, C 0.294. Every missing relevant document costs, including u that no run found.
2. Divide by min(R, k) = 5 (ml_metrics apk). Every score grows by 6/5: A 0.8, B 0.2, C 0.353. The ranking of runs is unchanged here, but numbers are not comparable across tools.
3. Divide by hits found (a bug). B has one hit at rank 1 and scores a perfect 1.0, tying A. C gets 0.589. A run that returns one lucky document beats a careful one.

**Reciprocal rank** looks only at the first relevant document: 1 for A, 1 for B, 0.5 for C. Mean reciprocal rank was the official score of the TREC-8 question answering track (1999), TREC's shared task for answering questions, where systems returned five ranked answers per question; today most people meet it as MRR@10, the official score of MS MARCO passage ranking, where a first relevant passage below rank 10 counts as zero. The track report by its organizer, Ellen Voorhees, lists the measure's drawbacks itself: a question can only score 0, 0.2, 0.25, 0.33, 0.5 or 1 (1 over the rank, 5 down to 1, of the first correct answer, or 0 if none of the five was correct), and a system gets no credit for retrieving several different correct answers. RR is coarse by design. It suits tasks where one good result ends the search, such as known-item or navigational queries. A known-item query looks for one specific document the user knows exists; a navigational query wants to reach one particular site, such as a company's home page.

> **key:** Every cutoff metric hides a choice: the cutoff, the relevance threshold (grade at least 1 here; trec_eval sets it with its `-l` flag, and the TREC Deep Learning passage judgments need `-l 2`), the divisor, and what to do with short runs. Two papers both reporting "MAP@10" may be computing different numbers.

**Quiz:** A query has R = 3 relevant documents and your system ranks all 3 at the top. What is its P@10?
A. 1.0, since the ranking is perfect
B. 0.3, since P@10 is capped at R/k
C. 0.1, since only the first one counts
D. Undefined, since R is less than k

*Answer:* B. 0.3, since P@10 is capped at R/k. P@10 divides hits by 10 no matter how many relevant documents exist, so 3/10 = 0.3 is the best possible. This is why P@k averaged over queries partly measures how many relevant documents each query has. R-precision (P@3 here) would give 1.0.

**Quiz:** Library X reports MAP@10 = 0.41 and library Y reports MAP@10 = 0.47 on the same run and qrels. Neither has a bug. What is the most likely cause?
A. Y divides each query's AP sum by min(R, 10) while X divides by R
B. X uses log base 2 and Y uses natural log
C. X averages over queries and Y over documents
D. Y uses exponential gain

*Answer:* A. Y divides each query's AP sum by min(R, 10) while X divides by R. AP has no log or gain. Dividing by min(R, k) instead of R raises every query whose R exceeds k, so Y comes out higher. The trec_eval convention divides by all relevant documents R; the Kaggle ml_metrics apk divides by min(R, k).

## Lesson 2: nDCG precisely: gain, discount, log base and the ideal

DCG adds a **gain** for each result, shrunk by a **discount** that grows with rank. The prerequisite gave the modern form. Here is where it came from and which parts are conventions.

Jarvelin and Kekalainen (2002, in the journal ACM Transactions on Information Systems) used the grade itself as the gain and divided by $\log_b i$, the log of the rank in some base $b$, but only from rank $b$ onward. Ranks before $b$ are not discounted at all, partly because $\log_b 1 = 0$, and partly because, as they argue, a searcher is likely to examine the results at least up to the base rank. The base was a knob for user patience: $b = 2$ for an impatient user, a larger $b$ for a persistent one. Before rank $b$ their DCG is just the cumulative gain, CG: the running sum of the grades so far.

$$
\mathrm{DCG}[i] = \begin{cases} \mathrm{CG}[i] & i < b \\ \mathrm{DCG}[i-1] + G[i] / \log_b i & i \ge b \end{cases}
$$
*Jarvelin and Kekalainen 2002, eq. 2. With b = 2 their example gain vector 3, 2, 3, 0, 0, 1, 2, 2, 3, 0 gives DCG 3, 5, 6.89, 6.89, 6.89, 7.28, 7.99, 8.66, 9.61, 9.61 (our script reproduces it).*

In that example, rank 1 adds its grade 3 undivided; rank 2 adds 2 divided by the log base 2 of 2, which is 1, giving 5; and rank 3 adds 3 divided by the log base 2 of 3, about 1.585, which is 1.89, giving 6.89.

Today's tools use a different discount: divide the gain at rank $i$ by $\log_2(i+1)$. Rank 1 gets weight 1, rank 2 gets 0.631, rank 3 gets 0.5: that is 1 over $\log_2$ of 2, of 3 and of 4. trec_eval's `ndcg` code does exactly this (its loop divides by `log2(i + 2)` because it counts ranks from 0), and so do scikit-learn and ir_measures. Note that rank 2 is undiscounted in the 2002 paper with $b = 2$ but discounted to 0.631 in the modern form, so even "nDCG with log base 2" is not one formula.

**Animation: Three discount curves: how much rank i is worth**
1. With b = 2 the 2002 discount keeps ranks 1 and 2 at full weight, then follows 1/log2(i), always a bit above the modern curve. Both fall far more gently than 1/i.
2. With b = 10 the first 10 ranks are undiscounted: a patient user who reads the whole first page. The base is a model of the user, not a constant of nature.

The other convention is the **gain**. trec_eval uses the grade as the gain (linear gain, with an option to remap gains per grade). Burges and colleagues, in the 2005 RankNet paper (at ICML, the International Conference on Machine Learning), evaluated with NDCG at rank 15 using gain $2^{r} - 1$ for rating $r$ and discount $\log(1 + j)$ for the document at rank $j$. RankNet is a neural network that learns a ranking from pairs of documents, trained to predict which of the two should come first. This **exponential gain** became widely used in learning to rank, the field of training models to order results from labeled examples, and it is what `gdeval.pl`, the evaluation script of TREC's Web track (its web search task), computes. ir_measures exposes it as `nDCG(dcg='exp-log2')` and ranx as `ndcg_burges`.

The log base itself does not matter for **nDCG**: changing base multiplies every discount by the same constant, which cancels in the ratio to the ideal. TREC's `gdeval.pl` script uses the natural log and still gives Run A an exponential nDCG@5 of 0.407, identical to base 2. The base does change raw **DCG**, which is one reason raw DCG values are rarely comparable across papers.

$$
\mathrm{nDCG}@k = \frac{\sum_{i=1}^{k} \mathrm{gain}(g_i) / \log_2(i+1)}{\sum_{i=1}^{k} \mathrm{gain}(g^{*}_i) / \log_2(i+1)}, \quad \mathrm{gain}(g) = g \;\text{ or }\; 2^{g} - 1
$$
*nDCG@k is the run's DCG over its top k divided by the ideal ranking's DCG over its top k, where a grade g gains either g itself or $2^g - 1$. Here $g_i$ is the grade at rank i of the run and $g^*_i$ the grade at rank i of the ideal ranking.*

Where does the **ideal ranking** $g^*$ come from? Jarvelin and Kekalainen are explicit: it is built from the *recall base* of the topic, all judged relevant documents sorted by grade, "rather than on the result of some IR technique." For q1 the judged grades sorted are 3, 2, 2, 1, 1, 1, so the ideal top 5 is 3, 2, 2, 1, 1. It includes `u`, a grade 2 document no run retrieved. A run is therefore penalized for relevant documents it missed, exactly as recall would.

**Animation: nDCG@5 for Run A: per-rank contributions vs the ideal**
1. The discount row is shared by every run. The ideal row is the qrels sorted by grade, independent of what any system retrieved.
2. Linear gain: A's contributions are grade times discount, summing to DCG@5 = 3.562. The ideal sums to 6.079. nDCG@5 = 3.562 / 6.079 = 0.586.
3. Exponential gain: a grade 3 is worth 7, a grade 2 is worth 3, a grade 1 is still 1. A's DCG becomes 4.562 but the ideal jumps to 11.210, because it starts with a 7. nDCG@5 drops to 0.407.
4. Run B under exponential gain: its single grade 3 at rank 1 contributes 7, and nothing else counts. 7 / 11.210 = 0.624, well above A's 0.407. Under linear gain B scores 3 / 6.079 = 0.493, below A.

**Predict:** Run A returns only 5 documents. trec_eval reports both `ndcg_cut_5` and plain `ndcg` (no cutoff) for it. Will they be equal?

*Answer:* No. `ndcg_cut_5` is 0.586, but plain `ndcg` is 0.553. Without a cutoff, trec_eval's ideal ranking runs over **all** 6 relevant documents, so the ideal gets an extra 1 / log2(7) = 0.356 from the sixth one, while A, with only 5 results, cannot earn anything at rank 6. Always state the cutoff: nDCG and nDCG@k are different measures.

> **key:** nDCG has four knobs: the gain (linear or exponential), the discount (modern log2(i+1) or the original base b form), the cutoff k, and where the ideal comes from (all qrels, not the run). Report all four or your number cannot be reproduced.

**Quiz:** A run's grade 3 document at rank 1 and grade 1 document at rank 4 swap places. Which raw DCG@5 variant drops more?
A. Linear gain, because it is proportional to the grade
B. Neither, because DCG ignores grades beyond binary relevance
C. Exponential gain, because it makes the grade 3 worth 7 instead of 3
D. They drop equally, because only the discounts change

*Answer:* C. Exponential gain, because it makes the grade 3 worth 7 instead of 3. The swap costs (gain difference) x (1 - 0.431), where 1 and 0.431 are the discounts of ranks 1 and 4 (0.431 is 1 / log2 5). Linear gain: 2 x 0.569 = 1.14. Exponential gain: (7 - 1) x 0.569 = 3.41. Exponential gain amplifies anything involving the top grade, which is why it is preferred when a few excellent results matter most.

**Quiz:** You switch your nDCG@10 code from log2 to natural log in the discount, keeping everything else fixed. What happens to the scores?
A. Every nDCG@10 changes by the factor ln 2
B. Nothing: the constant factor cancels between DCG and ideal DCG
C. Ranks 1 and 2 become undiscounted
D. nDCG can now exceed 1

*Answer:* B. Nothing: the constant factor cancels between DCG and ideal DCG. log_e(i+1) = ln 2 times log2(i+1) for every rank, so both the run's DCG and the ideal DCG are scaled by the same factor 1/ln 2, which cancels. Raw DCG does change, and so does the original Jarvelin-Kekalainen form, where the base also decides how many ranks escape discounting.

## Lesson 3: ERR: a user who stops once satisfied

DCG has a blind spot that Chapelle, Metzler, Zhang and Grinspan (2009, at CIKM, the ACM Conference on Information and Knowledge Management) put at the center of their paper: a document at a given position always gets the same gain and discount, *independently of the documents shown above it*. In Run A, the grade 1 document at rank 2 earns the same 0.631 whether rank 1 held junk or the perfect answer. But a user who has just found the perfect answer probably stopped reading.

Their **cascade model** of a user scans from the top. At each rank the user examines the document and is satisfied with probability $R_i$, which depends on its grade; if satisfied, they stop. Otherwise they continue to the next rank. This $R_i$ is the paper's notation for a probability; it is not $R$, the count of relevant documents from lesson 1. The grade $g$ is mapped, by a modelling choice rather than a measured probability, to a stop probability with the same exponential shape as Burges's gain: $2^g - 1$, divided by $2^{g_{\max}}$, where $g_{\max}$ is the highest grade on the scale:

$$
R(g) = \frac{2^{g} - 1}{2^{g_{\max}}}, \qquad \mathrm{ERR} = \sum_{r=1}^{n} \frac{1}{r} \, R_r \prod_{i=1}^{r-1} (1 - R_i)
$$
*Chapelle et al. 2009, eq. 4 and 5. ERR adds up, over every rank r, 1/r times the chance the user stops exactly at r: satisfied there, with probability $R_r$, after being unsatisfied at every rank above, the product of $1 - R_i$.*

**Expected reciprocal rank** (ERR) is the expected value of 1/r, where r is the rank at which the user stops. If every relevant document satisfied the user with certainty ($R_i = 1$), ERR would reduce to plain reciprocal rank. The key property is the **effective discount** of rank $r$, the weight that multiplies $R_r$: it is $1/r$ times the chance that the user is still reading at rank $r$, which is the product of $(1-R_i)$ over every rank $i$ above $r$. The more relevant the documents above, the less a document below can add. The paper reports that on a commercial search engine's logs, ERR correlated better with click metrics (measures computed from what real users clicked) than other editorial metrics (metrics computed from human judges' grades, like the ones in this course).

On our 0 to 3 scale, $g_{\max} = 3$ and $2^3 = 8$, so the stop probabilities $(2^g - 1)/8$ are 0, 1/8, 3/8 and 7/8 for grades 0 to 3. So in Run A, whose rank 1 is grade 2, rank 2's effective discount is 1/2 times 0.625 (1 minus 3/8), which is 0.3125, against the fixed 0.631 that DCG gives rank 2.

How was "correlated better" measured? The authors took sessions from a major commercial search engine's logs in two markets and kept only result lists whose top 5 (or top 10) URLs all had editorial grades. They grouped sessions into *configurations*: one query with one ordered list of results. For each configuration they computed each editorial metric (DCG, nDCG, AP, RR and ERR) and click metrics averaged over its sessions: UCTR (whether the session had any click, the opposite of abandonment), the maximum, mean and minimum reciprocal rank of the clicks, search success (UCTR ignoring clicks on results graded fair or bad), and precision at lowest click (clicks divided by the position of the lowest click). Correlations were weighted by how often each configuration occurred. ERR correlated best for every click metric and dataset; against mean click RR on one-word queries, for example, 0.525 for ERR against 0.218 for DCG.

**Animation: ERR in linear time, on Run A**
1. The user starts at rank 1 with probability 1 of still reading. This is the O(n) algorithm given in the paper.
2. Rank 1 is grade 2: R = 3/8 = 0.375. The user stops here with probability 0.375, worth 1/1 each: score 0.375. Only 0.625 of users read on.
3. Rank 2 is grade 1: R = 1/8. Stop probability is 0.625 x 0.125 = 0.078, worth 1/2 each: score rises by 0.039 to 0.4141.
4. Ranks 3 and 4 are also grade 1 and add only 0.023 and 0.015: few users are left and 1/r keeps shrinking.
5. Rank 5 is grade 0 and adds nothing. ERR@5 = 0.452. 42% of simulated users finish the list unsatisfied.

**Animation: Where the cascade user stops, per run**
1. Run A: mass spreads thinly over ranks 1 to 4, and 0.419 of users never find what they want. ERR = 0.452.
2. Run B: 0.875 of users stop at rank 1 on the grade 3 document. The junk below costs almost nothing, because few users get there. ERR = 0.875.
3. Run C: most users stop at rank 2 (0.875), but stopping at rank 2 is worth only 1/2. ERR = 0.455, about the same as A, despite C having the best document set of all three.

Compare with DCG: there, C's grade 2 document at rank 3 adds a full 3 / 2 = 1.5 under exponential gain. In ERR it adds about 0.016, because 87.5% of users already left at rank 2. ERR says *redundant relevance is worth little*; DCG says every relevant document adds value independently. Neither is wrong; they model different users.

ERR is not normalized by an ideal. Its values naturally lie between 0 and 1, but the maximum for a query depends on its best available grades, so a query whose only relevant document is grade 1 can never exceed 1/8 with $g_{\max} = 3$.

> **warn:** **$g_{\max}$ is a convention, and tools hard-code it.** TREC's `gdeval.pl` (the official Web track script, which ir_measures used for `ERR@5` in our test) sets `MAX_JUDGMENT = 4`. With our 0 to 3 grades, gdeval gives Run A an ERR@5 of 0.240, not 0.452, and Run B 0.438, not 0.875. Rankings of runs may survive, but the numbers cannot be compared with an ERR computed under $g_{\max} = 3$.

**Quiz:** A run puts two grade 3 documents at ranks 1 and 2 (0 to 3 scale, g_max = 3). How much does the second one add to ERR?
A. 7/8 x 1/2 = 0.4375, the same as if rank 1 were junk
B. Nothing, ERR only counts the first relevant document
C. 7 / log2(3) = 4.42, as in DCG
D. 0.125 x 0.875 x 1/2 = 0.055, because most users already stopped at rank 1

*Answer:* D. 0.125 x 0.875 x 1/2 = 0.055, because most users already stopped at rank 1. Only 1 - 7/8 = 0.125 of users reach rank 2, and of those 7/8 stop there, worth 1/2 each: 0.125 x 0.875 x 0.5 = 0.055. In DCG the duplicate would add a full 7 x 0.631. This diminishing return is the point of the cascade model.

**Quiz:** Your product shows one answer card for factual questions, and a second correct answer has no extra value. Which metric fits best?
A. Recall@10
B. Linear-gain nDCG@10
C. ERR or reciprocal rank
D. MAP

*Answer:* C. ERR or reciprocal rank. The user is satisfied by the first good result, which is the cascade assumption. RR handles binary labels; ERR adds graded labels. Recall, MAP and nDCG all reward finding more relevant documents, which this product does not value.

## Lesson 4: Rank-biased precision: a patient user and a bound on the unjudged

ERR's user stops once satisfied. An older and simpler model, **rank-biased precision** (RBP, Moffat and Zobel, 2008, in ACM Transactions on Information Systems), models only patience. The user always reads rank 1. After each document, whatever it was, they go on to the next one with probability $p$, the **persistence**, and stop with probability $1 - p$.

A tiny example: with $p = 0.5$, every user sees rank 1, half see rank 2, a quarter see rank 3 and an eighth see rank 4.

So the chance of reaching rank $i$ is $p^{i-1}$. The number of documents a user reads follows a geometric distribution, and its mean is $1 + p + p^2 + \dots = 1/(1-p)$: 2 documents at $p = 0.5$, 5 at $p = 0.8$, 20 at $p = 0.95$.

RBP is the expected number of relevant documents the user sees, $\sum_i r_i\, p^{i-1}$ with $r_i$ = 1 for a relevant document at rank $i$ and 0 otherwise, divided by the expected number of documents read, $1/(1-p)$. That is a rate: relevant documents per document examined. The cwl_eval tool (by Azzopardi, Thomas and Moffat, built on the C/W/L framework, which describes a metric by its per-rank continuation probability C, weight W and last-rank probability L) reports exactly these pieces for RBP: expected utility per item, expected total utility and expected depth $1/(1-p)$.

$$
\mathrm{RBP} = (1 - p) \sum_{i=1}^{d} r_i \, p^{\,i-1}, \qquad \mathbb{E}[\text{documents read}] = \frac{1}{1-p}
$$
*Rank i gets weight $(1-p)p^{i-1}$. The weights over an endless ranking sum to 1, so RBP lies between 0 and 1 with no ideal ranking needed. Here d is the depth evaluated, and $r_i$ is 1 or 0 in this lesson, though RBP accepts graded gains too.*

**Animation: Chance of reaching rank i (RBP) against DCG's discount**
1. p = 0.5: an impatient user. Rank 5 is reached by 1 user in 16, far below DCG's 0.387 at rank 5. RBP's geometric curve falls much faster than the log discount.
2. p = 0.8: 5 documents read on average. The curve drops below DCG's between ranks 5 and 6 and then keeps dropping by a factor 0.8 per rank, while DCG still gives rank 20 a weight of 0.228.
3. p = 0.95: 20 documents read on average, and rank 20 is still reached by 38% of users. One knob moves the same formula from a top-heavy metric to a deep one.

Back to q1 with binary relevance (grade at least 1). At $p = 0.5$ the rank weights $(1-p)p^{i-1}$ are 0.5, 0.25, 0.125, 0.0625 and 0.031. Run A has hits at ranks 1 to 4, so RBP = 0.9375. Run B has one hit at rank 1: 0.5. Run C has hits at ranks 2, 3 and 5: 0.406.

At $p = 0.8$ the weights are 0.2, 0.16, 0.128, 0.102 and 0.082, so A = 0.590, B = 0.200 and C = 0.370. B beats C for the impatient user and loses to it for the patient one: the persistence is a choice about the user, and it can reorder runs.

**Predict:** At p = 0.95 every run scores lower than at p = 0.8 (A 0.186, B 0.050, C 0.133). Nothing about the runs changed. Why did the scores shrink?

*Answer:* A user with $p = 0.95$ is expected to read **20** documents, and each run returned only 5. RBP divides by the expected number read, so the five ranks we know about hold only $1 - 0.95^5 = 0.226$ of the total weight. The other 0.774 sits below rank 5, where we know nothing. A low score here mostly means *unknown*, not *bad*, and RBP lets us say how much is unknown.

That unknown part is RBP's **residual**. After scoring to depth $d$, the ranks below $d$ carry total weight $p^d$, and every unjudged document inside the top $d$ carries its own weight. A document can add at most its weight, so the true RBP lies between the **base** (unjudged counted as nonrelevant) and **base plus residual** (unjudged counted as relevant).

Run B at $p = 0.8$: `z` (rank 4, weight 0.102) and `w` (rank 5, weight 0.082) are unjudged, and 0.8 to the power 5 = 0.328 lies below rank 5. The residual is 0.512, so B's RBP is somewhere in 0.200 to 0.712. cwl_eval's `-r` flag prints these residuals; for our three runs they match the script below.

**Animation: RBP base and residual for each run on q1**
1. p = 0.5: residuals are small (0.031 for A and C, 0.125 for B, whose ranks 4 and 5 are unjudged). The ranking A, B, C is settled whatever the unjudged documents are.
2. p = 0.8: C's base (0.370) beats B's (0.200), but B's interval reaches 0.712 and C's 0.698. With these judgments we cannot say which of the two is better for this user.
3. p = 0.95: the residual dominates every run (0.77 to 0.86). Evaluating a patient user needs much deeper rankings and judgments than 5 documents.

```
import ir_measures
from ir_measures import RBP, Qrel, ScoredDoc

qrels = {'h': 3, 'g': 2, 'u': 2, 'm1': 1, 'm2': 1, 'm3': 1, 'x': 0, 'y': 0}
runs = {'A': ['g', 'm1', 'm2', 'm3', 'x'],
        'B': ['h', 'x', 'y', 'z', 'w'],
        'C': ['x', 'h', 'g', 'y', 'm1']}

def rbp(run, p):
    base = resid = 0.0
    for i, doc in enumerate(run, start=1):
        w = (1 - p) * p ** (i - 1)        # weight of rank i
        if doc not in qrels:
            resid += w                     # unjudged: could be relevant
        elif qrels[doc] >= 1:
            base += w
    return base, resid + p ** len(run)     # plus everything below the list

Q = [Qrel('q1', d, g) for d, g in qrels.items()]
for p in [0.5, 0.8, 0.95]:
    for name, run in runs.items():
        base, resid = rbp(run, p)
        R = [ScoredDoc('q1', d, 10 - i) for i, d in enumerate(run)]
        lib = ir_measures.calc_aggregate([RBP(rel=1, p=p)], Q, R)
        print(p, name, round(base, 4), "+", round(resid, 4),
              "lib", round(float(lib[RBP(rel=1, p=p)]), 4))
```
*Run as shown. Output (p, run, base + residual, ir_measures): 0.5 A 0.9375 + 0.0312, B 0.5 + 0.125, C 0.4062 + 0.0312; 0.8 A 0.5904 + 0.3277, B 0.2 + 0.512, C 0.3699 + 0.3277; 0.95 A 0.1855 + 0.7738, B 0.05 + 0.8574, C 0.1334 + 0.7738. The library value (cwl_eval via ir_measures) equals the base.*

Compare nDCG. Its ideal is built from every relevant document in the qrels, retrieved or not, so an unjudged document that turns out relevant changes the ideal as well as the run's DCG, and how much the score could move depends on the whole collection, not just the run. RBP has no ideal: the run's own ranks and $p$ bound the uncertainty. That is the quantitative answer to the problem that Judged@k (from the prerequisite, and lesson 7) can only flag: Judged@k says how much of the top k is unjudged; the residual says how much that could be worth in score units.

> **key:** Three user models side by side. **RBP**: continue with a fixed probability p, whatever was just seen. **ERR**: continue with probability $1 - R_i$, so a great document ends most sessions. **DCG**: a fixed weight $1/\log_2(i+1)$ per rank, with no stopping rule behind it. Chapelle et al. group DCG and RBP as position-based models and ERR as a cascade model, and describe ERR as RBP extended with the cascade model.

> **warn:** Report $p$ with every RBP number, and report the residual too. A base RBP with a large residual is not a low score; it is an unmeasured one. A large $p$ needs deep rankings and deep judgments before the base means much.

**Quiz:** A new dense retriever is evaluated on old qrels and 40% of its top 10 is unjudged. Which reported number states, by itself, how much the unjudged documents could change its score?
A. nDCG@10, because its ideal uses all qrels
B. MAP, because it averages over every relevant document
C. P@10 together with the share of relevant documents found
D. RBP with its residual, the interval from base to base plus residual

*Answer:* D. RBP with its residual, the interval from base to base plus residual. The residual adds up the weights of every unjudged rank and of everything below the evaluated depth, so the true RBP must lie in [base, base + residual]. nDCG and MAP silently count unjudged documents as nonrelevant and give no bound, because an unjudged document that turns out relevant also changes their normalizer; P@10 moves by at most 0.1 per unjudged document, so it needs Judged@10 beside it to state a bound.

**Quiz:** With persistence p = 0.9, how many documents does the RBP user read on average?
A. 9, since the user continues 9 times
B. 10, since 1 / (1 - 0.9) = 10
C. 0.9 per query
D. It depends on how relevant the documents are

*Answer:* B. 10, since 1 / (1 - 0.9) = 10. Rank i is reached with probability 0.9 to the power i - 1, and those probabilities sum to 1 / (1 - 0.9) = 10. The stopping rule ignores relevance, which is exactly what ERR changes.

## Lesson 5: Three runs, seven verdicts: when metrics disagree

Put the three runs side by side. Every number below was computed with a script and checked against pytrec_eval (trec_eval's measures), ranx and ir_measures, which agreed to four decimals. ERR uses $g_{\max} = 3$; the same code with $g_{\max} = 4$ matched TREC's gdeval.pl.

**Animation: Seven metrics, three runs, one query (q1)**
1. The full table. Darker means higher. Read each row as one metric's verdict on the three runs.
2. Binary metrics (P, R, AP) and linear-gain nDCG all pick Run A. It found the most relevant documents, even though none is excellent.
3. Exponential-gain nDCG and ERR pick Run B, the run with the single grade 3 document at rank 1 and nothing else. They value the best result first above coverage.
4. RR cannot separate A and B (both 1.0): it sees only whether rank 1 is relevant, not how relevant. Run C, with the strongest document set, wins no metric and loses RR, purely because rank 1 is junk.

**Predict:** The only change between the two nDCG rows is the gain function. Linear gain ranks A above B (0.586 vs 0.493); exponential flips it (0.407 vs 0.624). Before reading on, why does the ideal DCG matter for the flip?

*Answer:* Under linear gain A's top grade 2 earns 2 and B's grade 3 earns 3, a small gap that A's three extra marginal hits more than cover. Under exponential gain B's grade 3 earns **7** while each grade 1 still earns 1, so B's one hit outweighs A's four. The ideal also changes, from 6.079 to 11.210, because its first entry becomes 7, which pulls A's score down further: A has no grade 3 document to match it. One judgment scale, one run file, two opposite conclusions.

This is not a toy curiosity. Each metric encodes a **user model**:

- **P@k and R@k**: a user who reads exactly k results and counts relevant ones. Order inside the top k does not matter.
- **AP**: a user who wants all relevant documents, weighting each by the precision at the point it is found.
- **RR**: a user who stops at the first relevant result, any grade.
- **nDCG**: a user whose attention decays with rank and who values every relevant result independently; exponential gain makes that user care far more about excellent results.
- **ERR**: a user who stops once satisfied, so relevance below a great result is worth little.
- **RBP** (lesson 4): a user who reads on with a fixed probability p after every result, whatever it was. On q1 it ranks A, B, C at p = 0.5 but A, C, B at p = 0.8.

Choose the metric whose user resembles yours, and decide **before** running experiments. Picking the metric after seeing which one makes your system win is a form of overfitting to the test set.

**Animation: Size of the winning margin under each metric**
1. Run A vs Run B. Bar height is the gap between their scores; color shows the winner (A in the first color, B in the second, grey for a tie). Coverage metrics favour A by up to 0.6; exponential nDCG and ERR favour B by 0.218 and 0.423.
2. Run C vs Run A, C in green and A in red when A wins. A leads on P, AP, RR and linear nDCG; C leads on exponential nDCG by 0.155; ERR is a near tie (C ahead by 0.003). Same data, a third pattern.

> **key:** Disagreement between metrics is information, not noise. If binary metrics and exponential nDCG disagree, your system is trading coverage of relevant documents against putting the very best one first. Report at least one metric of each kind, say which user you care about, and check that the offline metric moves with your online one (A/B tests or interleaving).

**Quiz:** Your team's new reranker raises nDCG@10 (exponential gain) but lowers MAP. What is the most plausible explanation?
A. The evaluation code has a bug, since the two metrics must agree
B. It moves the most highly graded documents up while pushing some marginally relevant ones out of the ranking or lower
C. It retrieves more relevant documents overall
D. It only changes documents below rank 10

*Answer:* B. It moves the most highly graded documents up while pushing some marginally relevant ones out of the ranking or lower. Exponential nDCG rewards highly graded documents near the top; MAP treats every relevant document equally and rewards finding all of them. A reranker that promotes the excellent results at the expense of some marginal ones moves the two metrics in opposite directions. Changes only below rank 10 could not move nDCG@10.

**Quiz:** For a first-stage retriever whose top 100 candidates are passed to a cross-encoder reranker (a slower model that reads the query and each candidate together and rescores it), which metric best measures the retriever?
A. RR, since users only look at the first result
B. nDCG@10 with exponential gain
C. R@100, the share of relevant documents that make it into the candidate set
D. P@1

*Answer:* C. R@100, the share of relevant documents that make it into the candidate set. The reranker can only reorder what the retriever passes on, so the retriever's job is coverage at depth 100. Order inside the 100 matters little because the reranker rescores them. Top-heavy metrics such as RR, P@1 or nDCG@10 belong to the final ranking.

## Lesson 6: Ambiguous queries: alpha-nDCG and ERR-IA reward diversity

Every metric so far scores each document on its own. That breaks for an **ambiguous query**. Clarke and colleagues (SIGIR 2008) use *jaguar* as the standard example: some users mean the car, some the animal, some the guitar. A top 5 of five excellent car pages is perfect for the first group and useless for the others.

Our toy: query *jaguar* with two **subtopics** (also called intents): car and animal. Pages `c1` to `c5` are judged relevant to car, `a1` to `a3` to animal. Run X returns `c1 c2 c3 c4 c5`. Run Y returns `c1 a1 c2 a2 c3`. Judged against the query as a whole, every document in both runs is relevant, so binary nDCG@5 is 1.0 for both. Plain nDCG cannot see that X fails every animal user.

Diversity metrics need judgments per subtopic. The TREC 2009 Web track built them for its diversity task: each topic got 3 to 8 subtopics (mean 4.9) taken from a commercial search engine's logs, and assessors judged each document as relevant or not to each subtopic. Topics were labeled **ambiguous** (distinct interpretations; a user wants one of them) or **faceted** (an underspecified query whose aspects a user may want several of).

**alpha-nDCG** (Clarke et al. 2008) keeps nDCG's discount and normalization and changes the gain. A document's gain sums over the subtopics it covers, and each subtopic's contribution is multiplied by $(1-\alpha)$ once for every earlier document that already covered it. The first car page gains 1, the second car page $(1-\alpha)$, the third $(1-\alpha)^2$. In the paper $\alpha$, between 0 and 1, enters through the chance that a judged-relevant document really contains the information; its effect is to set how strongly redundancy is penalized.

$$
G[k] = \sum_{i=1}^{m} J(d_k, i)\,(1-\alpha)^{r_{i,k-1}}, \qquad \alpha\text{-nDCG}@k = \frac{\sum_{j\le k} G[j] / \log_2(1+j)}{\sum_{j\le k} G^{*}[j] / \log_2(1+j)}
$$
*Clarke et al. 2008, eq. 7. $J(d_k, i)$ is 1 if the document at rank k is judged relevant to subtopic i, and $r_{i,k-1}$ counts documents above rank k already relevant to i. $G^*$ is the gain vector of the ideal ordering.*

**Animation: alpha-nDCG gains, alpha = 0.5, for the two runs**
1. Run X, all car pages. Rank 1 covers car for the first time: gain 1. Plain nDCG would give every rank gain 1.
2. Each further car page is redundant: gains halve to 0.5, 0.25, 0.125, 0.0625. alpha-DCG@5 = 1.519.
3. Run Y interleaves: a1 at rank 2 is the first animal page, so it gains a full 1. c2 and a2 gain 0.5, c3 gains 0.25. alpha-DCG@5 = 2.193.
4. The greedy ideal (pick the highest-gain document at each step) is exactly Y's order here, so Y scores 2.193 / 2.193 = 1.0 and X scores 1.519 / 2.193 = 0.692.

Where does the ideal come from? Clarke et al. show that computing the true ideal gain vector is NP-complete, so no known algorithm finds it quickly for large judgment sets (they reduce minimum vertex cover, a classic hard graph problem, to it), and in practice compute an approximation greedily: at each rank take the document with the highest gain given those already placed. If a system ever beats the approximation, it is simply credited with an ideal result.

**ERR-IA** (intent-aware ERR) applies the same idea to the cascade user. Chapelle et al. (2009, section 7.4) give each subtopic $t$ a probability $P(t \mid q)$ that a user issuing the query means it, run the cascade separately for each subtopic using that subtopic's grades, and average. This follows the intent-aware recipe of Agrawal, Gollapudi, Halverson and Ieong (WSDM 2009, the ACM conference on Web Search and Data Mining), from their paper on diversifying search results: compute a standard metric per interpretation, then take the weighted average. The TREC 2009 diversity task reported alpha-nDCG with $\alpha = 0.5$ and intent-aware precision (P-IA), with equal subtopic probabilities; from 2010 the Web track made ERR-IA@20 its primary diversity measure.

$$
\mathrm{ERR\text{-}IA} = \sum_{t} P(t \mid q)\, \sum_{r=1}^{n} \frac{1}{r}\, R_{r,t} \prod_{i=1}^{r-1} (1 - R_{i,t})
$$
*$R_{i,t}$ is the stop probability of the document at rank i for a user who wants subtopic t, mapped from its grade for t as in lesson 3. A document irrelevant to t has $R_{i,t} = 0$ and passes that user on.*

For our toy, grades are binary, so $g_{\max} = 1$ and a relevant page stops its user with probability $(2^1 - 1)/2^1 = 1/2$; each subtopic gets $P = 1/2$. Run X: the car user's ERR is 0.689, the animal user's is 0 (no animal page ever appears), so ERR-IA = 0.344. Run Y: car 0.608, animal 0.313 (`a1` at rank 2 is worth $1/2 \times 1/2 = 0.25$, `a2` adds 0.0625), so ERR-IA = 0.460. Y gives up a little for car users and gains much more for animal users.

**Animation: Plain nDCG cannot see redundancy; diversity metrics can**
1. Binary nDCG@5 against query-level judgments: a tie at 1.0. Both runs show five relevant pages.
2. alpha-nDCG@5 with alpha = 0.5: X 0.692, Y 1.0. Each repeated car page is worth half the one before.
3. ERR-IA@5 (unnormalized, equal intent probabilities): X 0.344, Y 0.460. X serves half the users not at all. Only the diversity metrics prefer Y.

```
import math, ir_measures
from ir_measures import alpha_nDCG, nDCG, GenericQrel, Qrel, ScoredDoc

topic = {d: 'car' for d in ['c1', 'c2', 'c3', 'c4', 'c5']}
topic.update({d: 'animal' for d in ['a1', 'a2', 'a3']})
runs = {'X': ['c1', 'c2', 'c3', 'c4', 'c5'],
        'Y': ['c1', 'a1', 'c2', 'a2', 'c3']}

def gains(run, alpha):
    seen, out = {'car': 0, 'animal': 0}, []
    for d in run:
        out.append((1 - alpha) ** seen[topic[d]])  # repeat coverage shrinks
        seen[topic[d]] += 1
    return out

def dcg(g): return sum(x / math.log2(i + 2) for i, x in enumerate(g))

def greedy_ideal(alpha, k):
    left, ideal = list(topic), []
    for _ in range(k):
        best = max(left, key=lambda d: gains(ideal + [d], alpha)[-1])
        ideal.append(best); left.remove(best)
    return ideal

ideal = dcg(gains(greedy_ideal(0.5, 5), 0.5))
div_q = [GenericQrel('q', d, 1, t) for d, t in topic.items()]  # t = subtopic
plain_q = [Qrel('q', d, 1) for d in topic]
for name, run in runs.items():
    R = [ScoredDoc('q', d, 10 - i) for i, d in enumerate(run)]
    lib = ir_measures.calc_aggregate([alpha_nDCG(alpha=0.5, rel=1)@5], div_q, R)
    nd = ir_measures.calc_aggregate([nDCG@5], plain_q, R)
    print(name, [round(x, 3) for x in gains(run, 0.5)],
          "a-nDCG@5", round(dcg(gains(run, 0.5)) / ideal, 4),
          "lib", round(float(list(lib.values())[0]), 4),
          "nDCG@5", round(float(list(nd.values())[0]), 4))
```
*Run as shown. Output: X gains [1.0, 0.5, 0.25, 0.125, 0.062], a-nDCG@5 0.6924, lib 0.6924, nDCG@5 1.0; Y gains [1.0, 1.0, 0.5, 0.5, 0.25], a-nDCG@5 1.0, lib 1.0, nDCG@5 1.0. lib is ir_measures running ndeval, the TREC diversity evaluator; the subtopic goes in the qrels iteration field.*

Two tool details. ir_measures' `ERR_IA@5` (also ndeval) printed 0.500 for X and 0.669 for Y, not 0.344 and 0.460. ndeval's source divides ERR-IA by an "ideal ideal" list in which every rank satisfies every subtopic, a collection-independent normalization; `nERR_IA@5` divides by the greedy ideal ordering instead and gives 0.748 and 1.0. All three versions keep the same ratio between the runs (0.344 / 0.460 = 0.748). Second, with ir_measures 0.4.3, asking for alpha_nDCG at two alpha values in one call returned 0.0 for one of them: each extra ndeval pass found the run already consumed. Compute each parameter setting in its own call and sanity-check against a hand computation.

> **key:** Relevance to the query is not enough when users want different things. alpha-nDCG discounts each subtopic every time it is covered again; ERR-IA averages a cascade user per intent. Both need per-subtopic judgments, and both reward a ranking that covers more intents early. The same redundancy question arises when choosing recommendations or the passages placed in a RAG prompt (retrieval-augmented generation, where retrieved passages are pasted into a language model's prompt as context).

**Quiz:** What does alpha-nDCG reduce to when alpha = 0?
A. Standard nDCG, with the number of subtopics a document covers used as its graded relevance
B. Reciprocal rank of the first document covering any subtopic
C. ERR-IA with equal subtopic probabilities
D. Subtopic recall: the share of subtopics covered in the top k

*Answer:* A. Standard nDCG, with the number of subtopics a document covers used as its graded relevance. With alpha = 0, $(1-\alpha)^{r} = 1$ for every r, so repeated coverage is never discounted and each document gains the number of subtopics it covers. Clarke et al. note the special case directly: with alpha = 0 and a single topical nugget, the gain is standard binary relevance. Redundancy penalties appear only for alpha above 0.

**Quiz:** Under alpha = 0.5, a run's first three documents all cover only the car subtopic. What gain does the third one get?
A. 1, since it is relevant
B. 0.5, half of the second
C. 0.125, since three documents are involved
D. 0.25, since two earlier documents already covered car

*Answer:* D. 0.25, since two earlier documents already covered car. The gain is $(1-\alpha)$ to the power of the number of earlier documents covering that subtopic: two, so 0.5 squared = 0.25. A document covering a new subtopic at that rank would gain a full 1.

## Lesson 7: Implementation gotchas: ties, ideals, missing queries

Metric formulas are short; the bugs live in how runs and qrels are fed to them. This lesson walks through conventions documented in trec_eval's source, scikit-learn's docs and ir_measures, each of which can change a reported number without any error message.

**1. trec_eval ignores your rank column.** A TREC run file has columns query, Q0 (a fixed literal that trec_eval ignores), docno (the document's identifier), rank, score, run name. trec_eval's `form_res_rels.c` (the source file that lines up each query's retrieved documents with its judgments) sorts results by **score**, descending, and breaks ties by comparing **docno** strings in reverse order. The rank column is never used. If you write ranks correctly but scores as all zeros, trec_eval reorders your run by document ID. `gdeval.pl` sorts the same way.

**2. Ties change scores.** When two documents share a score, which one counts as rank 1 depends on the tie rule, not on your system. One way out, published by McSherry and Najork (2008), is to average the metric over every order the tied documents could take.

**Animation: Same scores, different document IDs, different RR**
1. d1 and d2 tie at score 5.0. Only d2 is relevant. trec_eval breaks the tie by docno in reverse string order, so d2 comes before d1.
2. trec_eval ranks d2 first: RR = 1.0, P@1 = 1.0. Computed with pytrec_eval.
3. Now suppose the relevant document were named d1 instead. The same scores now put the relevant one second: RR = 0.5, P@1 = 0.0. Nothing about the system changed.
4. scikit-learn's ndcg_score instead averages over tied items by default (the McSherry and Najork method it cites): nDCG@1 = 0.5 here, for either naming. ignore_ties=True gives 1.0 or 0.0 depending on column order.

**3. scikit-learn computes the ideal from what you pass it.** `ndcg_score(y_true, y_score)` builds the ideal DCG by sorting the `y_true` row you supply. If you pass only the labels of the documents your system retrieved, relevant documents you missed are not in the ideal. The paper's ideal comes from all qrels; this one does not, and a row with no relevant label has an ideal DCG of 0, which scikit-learn scores as 0 (TorchMetrics lets you choose 0, 1, skip or an error).

**Animation: nDCG@5 with the ideal from qrels vs from the run's own candidates**
1. Ideal from all qrels (trec_eval, ir_measures, or sklearn given every judged document): linear nDCG@5 is 0.586, 0.493 and 0.539.
2. sklearn given only each run's 5 retrieved labels: A and B score a perfect 1.0, since each is sorted by grade within itself. C gets 0.689. Relevant documents a run missed (h and u for A) vanish from its ideal.

```
import numpy as np
from sklearn.metrics import ndcg_score

qrels = {'h': 3, 'g': 2, 'u': 2, 'm1': 1, 'm2': 1, 'm3': 1, 'x': 0, 'y': 0}
run_b = ['h', 'x', 'y', 'z', 'w']   # ranked, best first

# Wrong: only the retrieved documents
y_true = np.array([[qrels.get(d, 0) for d in run_b]])
y_score = np.array([[5, 4, 3, 2, 1]])
print(ndcg_score(y_true, y_score))   # 1.0

# Right: every judged doc is a column; unretrieved ones score lowest
docs = sorted(set(qrels) | set(run_b))
y_true = np.array([[qrels.get(d, 0) for d in docs]])
y_score = np.array([[5 - run_b.index(d) if d in run_b else -1 for d in docs]])
print(ndcg_score(y_true, y_score, k=5))   # 0.4935
# For exponential gain pass 2**y_true - 1 as y_true.
```
*sklearn's ndcg_score uses y_true directly as the gain (linear). Output checked with scikit-learn 1.9.1.*

**4. Missing queries.** As the prerequisite showed, if your run returns nothing for a query, trec_eval by default averages only over queries present in **both** qrels and run, so a system that crashes on hard queries looks better. Its `-c` flag averages over all qrels queries, scoring missing ones as 0. Tools differ: in our test, with qrels for two queries and a run for one perfect query, ir_measures' `calc_aggregate` reported mean RR 0.5 while pytrec_eval returned only the one query (1.0), leaving the averaging to you.

**5. Unjudged documents count as nonrelevant** (recall Judged@10 and pool bias from the prerequisite). trec_eval scores a document missing from the qrels like a judged nonrelevant one. ir_measures offers `judged_only=True` to skip unjudged results (an optimistic estimate, not the true score) and a `Judged@k` measure that reports the fraction of the top k that was judged. Check Judged@10 before trusting a new system's score on an old collection. It matters most for a new kind of system, such as a dense retriever (which turns queries and documents into embedding vectors and returns the nearest ones), on qrels pooled from word-matching systems such as BM25 (the classic ranking function that scores a document by how often it contains the query terms, weighting rare terms more).

**6. Defaults differ.** trec_eval's default cutoffs for `P`, `recall`, `map_cut` and `ndcg_cut` are 5, 10, 15, 20, 30, 100, 200, 500 and 1000; gdeval reports depth 20 with gmax 4. Name the tool, version and parameters next to every number.

> **tip:** Before publishing a number, recompute one query by hand or with a second library. A mismatch almost always points to one of these conventions: ties, the ideal set, the divisor, gmax, missing queries or unjudged documents.

**7. Run it end to end.** Here is the whole loop on real runs. The collection is BEIR's SciFact from the prerequisite, loaded with ir_datasets (`beir/scifact/test`: 5,183 abstracts, 300 test claims, 339 qrels lines). We built two lexical runs of depth 100: BM25 ($k_1 = 1.2$, $b = 0.75$, scikit-learn's English stop list, no stemming) and TF-IDF cosine similarity with sublinear term frequency (a term counted c times weighs 1 + log c, so repeats add less). The prerequisite compared BM25 with a dense model and ran the significance tests; here the point is the bookkeeping: two libraries, four measures, every qrels query counted.

```
import ir_measures
from ir_measures import nDCG, RR, R, Judged
from ranx import Qrels, Run, evaluate

qrels = list(ir_measures.read_trec_qrels("qrels.test.txt"))
measures = [nDCG@10, RR@10, R@100, Judged@10]
per_query = {}
for name in ["bm25", "tfidf"]:
    run = list(ir_measures.read_trec_run(f"{name}.run"))
    agg = ir_measures.calc_aggregate(measures, qrels, run)
    print(name, {str(m): round(float(v), 4) for m, v in agg.items()})
    rx = evaluate(Qrels.from_file("qrels.test.txt", kind="trec"),
                  Run.from_file(f"{name}.run", kind="trec"),
                  ["ndcg@10", "mrr@10", "recall@100"])
    print("  ranx", {m: round(float(v), 4) for m, v in rx.items()})
    per_query[name] = {m.query_id: m.value for m in
                       ir_measures.iter_calc([nDCG@10], qrels, run)}

qs = sorted({q.query_id for q in qrels})   # every qrels query, 0 if missing
d = [per_query["tfidf"].get(q, 0) - per_query["bm25"].get(q, 0) for q in qs]
print(len(d), "queries: tfidf wins", sum(x > 0 for x in d),
      "loses", sum(x < 0 for x in d), "ties", sum(x == 0 for x in d))
with open("per_query_ndcg10.tsv", "w") as f:
    for q in qs:
        f.write(f"{q}\t{per_query['bm25'].get(q, 0):.4f}\t"
                f"{per_query['tfidf'].get(q, 0):.4f}\n")
```
*Run as shown (ir_measures 0.4.3, ranx 0.3.21). Output: bm25 nDCG@10 0.6639, RR@10 0.6319, R@100 0.8792, Judged@10 0.087, and ranx 0.6639, 0.6319, 0.8792; tfidf nDCG@10 0.628, RR@10 0.5885, R@100 0.8916, Judged@10 0.086, and ranx the same; 300 queries: tfidf wins 36, loses 58, ties 206.*

What the numbers say. The two libraries agree to four decimals, which rules out ties, divisors and the ideal set as sources of error. BM25 leads on nDCG@10 and RR@10, while TF-IDF finds slightly more relevant abstracts in its top 100: the retriever versus final ranking split from lesson 5. Our BM25 scores 0.664, below the prerequisite's stemmed BM25 at 0.677, another reminder that "BM25" is a family of setups. Most queries tie, because SciFact has about one relevant abstract per claim. The saved per-query file feeds the tests and the query-count calculation in the next lesson.

> **warn:** Judged@10 came out at 0.087 for BM25, exactly its P@10. SciFact's qrels list only relevant pairs, so every nonrelevant abstract is unjudged and Judged@k collapses into precision. Judged@k and `judged_only` only mean something when the qrels contain judged nonrelevant documents, as pooled TREC qrels do.

**Quiz:** A colleague's evaluation writes every result with score 0.0 and the correct rank in the rank column, then runs trec_eval. What happens?
A. All documents tie on score, so trec_eval orders them by docno string, scrambling the ranking
B. trec_eval uses the rank column, so results are correct
C. trec_eval rejects the file
D. trec_eval reports every metric as 0

*Answer:* A. All documents tie on score, so trec_eval orders them by docno string, scrambling the ranking. trec_eval sorts by the score column and breaks ties by docno (reverse string order); it never reads the rank column. With all scores equal, the ranking becomes an ordering of document IDs, and every rank-sensitive metric is measured on that order instead.

**Quiz:** Your new dense retriever scores 0.20 nDCG@10 lower than BM25 on an old TREC collection, and Judged@10 for it is 0.55 (BM25: 0.95). What should you conclude?
A. The dense retriever is clearly worse
B. Switch to exponential gain to fix the gap
C. Use MRR instead, which ignores unjudged documents
D. Nothing reliable yet: 45% of its top 10 is unjudged and counted as nonrelevant, so the comparison is biased against it; judge those documents before concluding

*Answer:* D. Nothing reliable yet: 45% of its top 10 is unjudged and counted as nonrelevant, so the comparison is biased against it; judge those documents before concluding. Old qrels were pooled from old systems. Unjudged documents count as nonrelevant, which systematically penalizes a system that retrieves different documents. Low Judged@k is a warning that the comparison is biased, not evidence that the system is bad. MRR treats unjudged documents the same way.

## Lesson 8: Is the difference real? Paired tests, effect sizes, many systems

Scores from one query mean little; systems are compared on the mean over a query set. The prerequisite introduced paired tests. Here we look at why pairing matters so much in IR, which tests the evidence supports, and what to report besides a p-value.

A toy experiment (illustrative numbers, all statistics computed with SciPy): systems A and B are run on 10 queries. Mean AP is 0.441 for A and 0.479 for B.

Two t-tests will look at these numbers. The unpaired Welch t-test (a two-sample t-test that does not assume equal variances) treats A's and B's scores as two separate samples and divides the gap between their means by the spread of all the raw scores. The paired t-test works on the 10 per-query differences: it divides their mean by its standard error, the standard deviation of the differences over the square root of n.

**Animation: Ten queries, two systems: scores and differences (illustrative)**
1. Scores swing from 0.07 to 0.86 across queries. Query difficulty dominates: the standard deviation of A's scores is 0.239, six times the mean difference of 0.038.
2. The differences row is small but consistent: B wins on 9 of 10 queries. Its standard deviation is only 0.025, because both systems find the same queries easy or hard.
3. An unpaired (Welch) t-test sees two clouds of scores with a 0.038 gap and p = 0.73. The paired t-test on the 10 differences gives t = 4.83, p = 0.0009. Same data; pairing removes query difficulty.

Which paired test? The prerequisite settled this: Smucker, Allan and Carterette (CIKM 2007) found that on TREC runs the paired t-test, the bootstrap and the randomization test largely agree, while the Wilcoxon signed-rank and sign tests should no longer be used to test a difference in means.

Recall how the randomization test works, because the Tukey test later in this lesson builds on the same shuffling idea. If A and B were interchangeable, each per-query difference would be equally likely to have either sign. Enumerate all $2^{n}$ sign flips, or sample many, and count how often the mean difference is at least as extreme as the observed one.

```
import itertools, numpy as np

d = np.array([0.04, 0.04, 0.02, 0.05, -0.02, 0.05, 0.06, 0.04, 0.03, 0.07])
obs = abs(d.mean())   # 0.038
hits = 0
for signs in itertools.product([1, -1], repeat=len(d)):
    if abs((d * np.array(signs)).mean()) >= obs - 1e-12:
        hits += 1
print(hits, 2 ** len(d), hits / 2 ** len(d))   # 6 1024 0.00586
```
*Exact two-sided randomization test over all 1024 sign assignments (2 to the power 10). 6 of them give a mean difference at least as large in size as 0.038, so p is 6/1024, about 0.006. For more queries, sample e.g. 100,000 random sign vectors instead.*

A small p-value alone says little. Sakai (2014, in SIGIR Forum, the journal of ACM's special interest group on information retrieval) points out that the t statistic is $\sqrt{n}\,\bar d / \sqrt{V}$, where $\bar d$ is the mean per-query difference and $V$ the variance of the differences. That is the paired t from above, the mean difference divided by its standard error, written another way: dividing by $\sqrt{V/n}$ is the same as multiplying by $\sqrt{n}/\sqrt{V}$. So it grows with the number of topics $n$ as well as with the effect: enough topics make any tiny difference significant.

Sakai recommends also reporting an **effect size** and a **confidence interval**. The effect size measures the difference in units of its spread, $\bar d / \sqrt{V}$, so it does not grow with n; it is not Cohen's two-sample d either, and when two systems find the same queries hard it comes out much larger, so Cohen's 0.2, 0.5 and 0.8 do not apply. The 95 percent confidence interval is $\bar d$ plus or minus a t value times the standard error from above; the t value comes from the t distribution, the bell-shaped curve, wider than the normal one, that describes the mean in standard errors when the spread is itself estimated from the data. With 9 degrees of freedom (n minus 1, because the mean used up one), that t value is 2.262: the t distribution puts 2.5 percent of its probability beyond 2.262 on each side, so 95 percent lies between minus and plus 2.262. For our 10 queries:

$$
\mathrm{ES} = \frac{|\bar d|}{\sqrt{V}} = \frac{0.038}{0.0249} = 1.53, \qquad \bar d \pm t(n-1;\alpha)\sqrt{V/n} = 0.038 \pm 2.262 \times 0.0079 = [0.020,\ 0.056]
$$
*V is the sample variance of the differences. Effect size: 0.038 over their standard deviation 0.0249 is 1.53. Interval: 0.038 plus or minus 2.262 times the standard error 0.0079 gives 0.020 to 0.056: B's true mean advantage is plausibly anywhere in that range of AP.*

**Many systems.** Comparing 10 systems pairwise means 45 tests: each of the 10 systems pairs with 9 others, and that counts every pair twice, so the count is 10 times 9, halved; in general, $m$ systems give $m$ times $(m-1)$, halved, pairs. Each test uses a significance level $\alpha$, the chance it calls a difference significant when there is none (a false positive). The **familywise error rate** is the chance of at least one false positive across all the tests. If the tests were independent, each would avoid a false positive with probability $1-\alpha$, so all of them would with probability $1-\alpha$ raised to the number of pairs, and the familywise error rate is 1 minus that. Sakai notes that at $\alpha = 0.05$ with $m = 10$ this is 1 minus 0.95 to the power 45, about 0.90: almost certainly at least one false "significant" difference.

Sakai's suggestion is to first test whether all systems are equal (ANOVA) and then use a multiple comparison procedure such as the randomised Tukey HSD test. ANOVA, analysis of variance, asks in one test whether any system mean differs, by comparing how much the system means vary with the variation expected from noise. Tukey's HSD (honestly significant difference) then judges every pair against the largest gap between any two system means that chance would produce, which keeps the familywise error at $\alpha$; the randomised version finds that largest chance gap by shuffling each query's scores among the systems many times.

**Animation: Chance of at least one false positive across all pairs**
1. At alpha = 0.05, three systems (3 pairs) already carry a 14% chance of a false positive; ten systems (45 pairs) carry 90%.
2. Even alpha = 0.005 per test reaches 20% at m = 10. Shrinking alpha costs power (the chance of detecting a real difference); a proper multiple comparison procedure is the better fix.

Here is the procedure on numbers. Add a third system, C, to the 10-query example (illustrative scores, mean AP 0.459). The first step is the two-way ANOVA without replication that Sakai describes: systems and queries are the two factors, so query difficulty is removed before systems are compared. $S_A$ measures how far the system means spread, $S_B$ how far the query means spread, and $S_E$ is what is left; $F = V_A / V_E$ compares the two mean squares (each sum divided by its degrees of freedom, $m-1$ and $(m-1)(n-1)$). Then the randomised Tukey HSD shuffles each query's three scores among the systems and records the largest gap between any two system means.

```
import itertools, numpy as np
from scipy import stats

X = np.array([   # per-query AP, rows = systems A, B, C
    [0.62, 0.15, 0.48, 0.81, 0.33, 0.07, 0.55, 0.29, 0.71, 0.40],
    [0.66, 0.19, 0.50, 0.86, 0.31, 0.12, 0.61, 0.33, 0.74, 0.47],
    [0.65, 0.16, 0.51, 0.83, 0.35, 0.06, 0.58, 0.32, 0.71, 0.42]])
m, n = X.shape
g = X.mean()                                   # two-way ANOVA, no replication
SA = n * ((X.mean(1) - g) ** 2).sum()
SB = m * ((X.mean(0) - g) ** 2).sum()
SE = ((X - g) ** 2).sum() - SA - SB
F = (SA / (m - 1)) / (SE / ((m - 1) * (n - 1)))
print("F =", F.round(2), " p =", stats.f.sf(F, m - 1, (m - 1) * (n - 1)).round(5))

rng = np.random.default_rng(0)                 # randomised Tukey HSD
gaps = []
for _ in range(10_000):
    means = rng.permuted(X, axis=0).mean(1)    # shuffle within each query
    gaps.append(means.max() - means.min())
gaps = np.array(gaps)
for i, j in itertools.combinations(range(m), 2):
    obs = abs(X[i].mean() - X[j].mean())
    print("ABC"[i], "ABC"[j], round(obs, 3), "p =", (gaps >= obs - 1e-12).mean())
```
*Run as shown. Output: F = 13.08, p = 0.00031; A B 0.038 p = 0.0003; A C 0.018 p = 0.2485; B C 0.02 p = 0.1783. A pair is significant when its observed gap is rarely matched by the largest gap among shuffled systems.*

ANOVA rejects "all three are equal", and the HSD then finds exactly one significant pair, A against B. A against C is the instructive case: an exact paired randomization test on those two systems alone (the method shown earlier in this lesson) gives p = 0.012, significant at 0.05. Judged against the largest gap that chance produces among three systems, the same 0.018 gives p = 0.25. That is the price of looking at three pairs instead of one, and it is what keeps the familywise error at $\alpha$.

**How many queries?** Sakai (2016, Information Retrieval Journal) turns the question around: choose the query set size before building the collection. The inputs are $\alpha$, the power $1-\beta$ (the chance of detecting a real difference), minD, the smallest difference worth detecting, and $\sigma_t^2$, the variance of per-query differences estimated from past runs. The minimum detectable effect size is $\min\Delta = \mathrm{minD}/\sigma_t$. An approximate $n$ comes from the normal distribution; then $n$ is raised until the paired t-test's power, computed with the noncentral t distribution (the distribution the t statistic follows when a real difference exists), reaches $1-\beta$.

$$
n \approx \left(\frac{z_{\alpha/2} + z_{\beta}}{\min\Delta}\right)^{2} + \frac{z_{\alpha/2}^{2}}{2}, \qquad \min\Delta = \frac{\mathrm{minD}}{\sigma_t}
$$
*Sakai 2016, eq. 7, with $z_P$ the upper P point of the standard normal ($z_{0.025} = 1.96$, $z_{0.20} = 0.842$). Sakai's example: alpha 0.05, beta 0.20, minimum effect size 0.5 gives 33.3; 33 queries reach power 0.795, so 34 (power 0.808) is the answer.*

```
import numpy as np
from scipy import stats

def power(n, delta, alpha=0.05):     # two-sided paired t-test, exact
    w = stats.t.isf(alpha / 2, n - 1)
    lam = np.sqrt(n) * delta          # noncentrality
    return stats.nct.sf(w, n - 1, lam) + stats.nct.cdf(-w, n - 1, lam)

def topic_set_size(min_d, sd, alpha=0.05, beta=0.20):
    delta = min_d / sd                # minimum detectable effect size
    za, zb = stats.norm.isf(alpha / 2), stats.norm.isf(beta)
    n = int(np.ceil(((za + zb) / delta) ** 2 + za ** 2 / 2))  # Sakai eq. 7
    while power(n, delta, alpha) < 1 - beta:
        n += 1
    return n

print(round(power(33, 0.5), 3), round(power(34, 0.5), 3))  # Sakai: .795, .808
for min_d in [0.02, 0.03, 0.05]:      # sd of SciFact nDCG@10 differences
    print(min_d, topic_set_size(min_d, sd=0.1741))
```
*Run as shown. Output: 0.795 0.808, reproducing Sakai's example; then 0.02 597, 0.03 267, 0.05 98. The sd 0.1741 is the standard deviation of the 300 per-query nDCG@10 differences (TF-IDF minus BM25) saved in the previous lesson.*

On SciFact, TF-IDF trails BM25 by 0.036 nDCG@10 (paired t-test p = 0.0004, 95 percent interval -0.056 to -0.016), and the differences have a standard deviation of 0.174. To detect a difference of 0.05 with 80 percent power you need 98 queries; 0.03 needs 267; 0.02 needs 597, twice SciFact's 300. Because $n$ grows with $1/\mathrm{minD}^2$, halving the difference you care about roughly quadruples the queries. Simplified: we estimated $\sigma_t$ from one pilot pair of runs. Sakai pools one-way ANOVA residual variances over many past runs and sets $\sigma_t^2 = 2\hat\sigma^2$, which ignores how paired systems move together. That overestimates the spread on purpose, to err toward more queries, so Sakai's sizes come out larger than ours.

**Animation: Queries needed for 80% power at alpha = 0.05**
1. SciFact's spread, sd 0.174. The normal approximation (curve) sits within about one query of the exact answers marked: 98 queries for 0.05, 597 for 0.02.
2. Systems that disagree more per query (sd 0.3) need about three times as many queries for the same minD. Variance comes from the metric and the systems, so estimate it from runs like yours.
3. Systems that move together (sd 0.08) need far fewer: pairing pays off most when both systems find the same queries hard.

> **key:** Compare systems on per-query differences, with a paired t-test or randomization test, and report the mean difference with a confidence interval and effect size, remembering that the result generalizes only to queries like this collection's. With many systems, control the familywise error instead of running dozens of independent tests.

**Quiz:** Two systems have per-query nDCG differences that are tiny but positive on 980 of 1000 queries. A paired t-test gives p < 0.0001. What is the right reading?
A. B is much better than A
B. The test is invalid with 1000 queries
C. B is reliably better, but the effect may be too small to matter; report the mean difference and its confidence interval
D. Use a sign test instead because the differences are small

*Answer:* C. B is reliably better, but the effect may be too small to matter; report the mean difference and its confidence interval. With many topics, the t statistic grows with the square root of n, so tiny consistent differences become highly significant. Significance says the difference is probably real, not that it is large. Sakai recommends reporting effect sizes and confidence intervals so readers can judge the magnitude.

**Quiz:** You compare 8 rankers pairwise with 28 independent paired t-tests at alpha = 0.05 and find 2 significant differences. What is the main concern?
A. With 28 tests, the chance of at least one false positive is about 0.76, so 2 hits are weak evidence; use ANOVA plus a multiple comparison test such as randomised Tukey HSD
B. The t-test cannot be used with paired data
C. The Wilcoxon test would have been more accurate
D. Nothing; each test is valid on its own

*Answer:* A. With 28 tests, the chance of at least one false positive is about 0.76, so 2 hits are weak evidence; use ANOVA plus a multiple comparison test such as randomised Tukey HSD. 1 - 0.95^28 is about 0.76, so finding a couple of significant pairs is close to what chance alone would produce. Sakai suggests testing all systems together first and then applying a multiple comparison procedure. Smucker et al. found Wilcoxon less reliable, not more.

**Quiz:** You planned a query set to detect a 0.04 difference in nDCG@10 and now want to detect 0.02 with the same alpha and power. Roughly how many queries do you need?
A. Twice as many
B. About four times as many
C. The same number, since n depends only on alpha and power
D. Half as many, since smaller differences are easier to estimate

*Answer:* B. About four times as many. The required n grows with $(\sigma_t / \mathrm{minD})^2$, so halving minD multiplies the leading term by 4. On SciFact's spread that is the jump from about 150 to 597 queries.

## Sources

- [Manning, Raghavan, Schutze: Introduction to Information Retrieval, ch. 8, Evaluation of ranked retrieval results](https://web.archive.org/web/20250215175331/https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-ranked-retrieval-results-1.html)
- [Jarvelin and Kekalainen (2002): Cumulated gain-based evaluation of IR techniques, ACM TOIS 20(4)](https://www.fi.muni.cz/~xkohout7/Research/clanky_cizi/evaluation/p422-jarvelin.pdf)
- [Burges et al. (2005): Learning to Rank using Gradient Descent (RankNet, exponential-gain NDCG)](https://icml.cc/Conferences/2005/proceedings/papers/012_LearningToRank_BurgesEtAl.pdf)
- [Voorhees: The TREC-8 Question Answering Track Report (mean reciprocal rank)](https://trec.nist.gov/pubs/trec8/papers/qa_report.pdf)
- [Chapelle, Metzler, Zhang, Grinspan (2009): Expected Reciprocal Rank for Graded Relevance (archived PDF)](https://web.archive.org/web/2017/http://olivier.chapelle.cc/pub/err.pdf)
- [trec_eval source and measure documentation (NIST)](https://github.com/usnistgov/trec_eval)
- [gdeval.pl: TREC Web track nDCG and ERR script (NIST)](https://trec.nist.gov/data/web/12/gdeval.pl)
- [scikit-learn: sklearn.metrics.ndcg_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ndcg_score.html)
- [ir_measures: measure definitions and parameters](https://ir-measur.es/en/latest/measures.html)
- [Smucker, Allan, Carterette (2007): A Comparison of Statistical Significance Tests for IR Evaluation](https://ciir-publications.cs.umass.edu/pub/web/getpdf.php?id=744)
- [Sakai (2014): Statistical Reform in Information Retrieval? SIGIR Forum 48(1)](https://sigir.org/files/forum/2014J/2014J_sigirforum_Article_TetsuyaSakai.pdf)
- [ml_metrics (benhamner/Metrics): apk average precision at k](https://github.com/benhamner/Metrics)
- [Clarke et al. (2008): Novelty and Diversity in Information Retrieval Evaluation (alpha-nDCG), SIGIR](https://plg.uwaterloo.ca/~gvcormac/novelty.pdf)
- [Clarke, Craswell, Soboroff: Overview of the TREC 2009 Web Track (diversity task)](https://trec.nist.gov/pubs/trec18/papers/WEB09.OVERVIEW.pdf)
- [pyndeval: Python wrapper of ndeval, the TREC diversity evaluation program (source)](https://github.com/seanmacavaney/pyndeval)
- [cwl_eval: C/W/L evaluation script with RBP and residuals (Azzopardi, Thomas, Moffat)](https://github.com/ireval/cwl)
- [ir_measures source (providers for RBP, alpha_nDCG, ERR_IA)](https://github.com/terrierteam/ir_measures)
- [ranx: fast ranking evaluation in Python](https://github.com/AmenRa/ranx)
- [ir_datasets: BEIR collections including beir/scifact](https://ir-datasets.com/beir.html)
- [Sakai (2016): Topic set size design, Information Retrieval Journal (open access)](https://link.springer.com/article/10.1007/s10791-015-9273-z)
