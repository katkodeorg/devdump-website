# Click models and unbiased learning to rank

Why raw clicks are biased labels, how click models are fitted and compared, and how IPS, clipping, affine and doubly robust estimators, two-tower models and propensity estimation debias clicks.

Search and retrieval · Advanced · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/click-models-ipw

Why it matters: Click models debias training labels for learning to rank.

Prerequisites: [Learning to rank: from RankNet to LambdaMART](https://devdump.katkode.com/courses/learning-to-rank.md)

## What you will learn

- Explain why click-through rate confounds position with relevance and why naive training repeats the old ranking
- Compare PBM, cascade, UBM and DBN, fit cascade and SDBN by counting, and evaluate click models with perplexity
- Compute IPS-weighted relevance estimates from a click log and show why they are unbiased
- Quantify the variance from small propensities and choose a clipping threshold as a bias-variance tradeoff
- Correct trust bias with the affine estimator and top-k selection bias with policy-aware propensities
- Choose a propensity estimation method: swaps, RandPair, regression EM, intervention harvesting or DLA
- Explain Unbiased LambdaMART, two-tower models and doubly robust estimation and when each reduces bias or variance
- Evaluate unbiased learning to rank with semi-synthetic clicks and identifiability checks, and explain the Baidu-ULTR results

## Lesson 1: Why raw clicks teach a ranker to repeat itself

You know how to train a ranker such as LambdaMART from graded relevance labels. Human labels are expensive, so every search team wants to use the free signal in its logs: **clicks**. A click looks like a vote for relevance.

The trouble is that a user can only click what they actually look at, and people look at the top of a result page far more than the bottom. This course shows how to correct for that, with every number computed by a fixed-seed simulation.

Our toy search engine has one query and five documents. The production ranker always shows them in the order **A, B, C, D, E** (rank 1 to rank 5). Each document has a hidden **relevance** $\gamma_d$: the probability that a user clicks it *if they look at it*.

- A 0.30, B 0.45, C 0.20, D 0.70, E 0.55

So the truly best order is D, E, B, A, C. The production ranker got it badly wrong: the best document sits at rank 4.

Users **examine** (look at) rank $k$ with probability $\theta_k$, independent of what is shown there. We use $\theta_k = 1/k$, the same family $(1/k)^\eta$ with $\eta = 1$ that Joachims, Swaminathan and Schnabel used to simulate position bias; the exponent $\eta$ sets how steeply attention falls with rank. So rank 1 is always seen, rank 5 only one time in five. A click happens only if the result is examined **and** the user finds it attractive.

**Animation: Five logged sessions: what was seen and clicked**
1. Each row is one user session on the ranking A, B, C, D, E (columns are ranks 1 to 5). The log only records clicks; what the user looked at is hidden.
2. The hidden examination events from our simulation. Rank 1 is always seen. Session 1 skipped ranks 2 and 3 but glanced at rank 4: under this model each rank is examined independently.
3. Clicks happen only on examined results the user liked. Session 3 clicked B and C and session 5 clicked E. Sessions 1, 2 and 4 clicked nothing at all.
4. Session 1 looked at D (the best document) and did not click. Without knowing what was examined, an unclicked D looks exactly like an unexamined D.

**Predict:** Over 5,000 simulated sessions, which document collects the most clicks?

*Answer:* **A**, with 1478 clicks, even though its relevance is only 0.30. D, the most relevant document, gets 846 clicks because only about a quarter of users ever see rank 4. The **click-through rate** (CTR) of a result is its clicks divided by the number of times it was shown. Its expected value is $P(\text{examined}) \times P(\text{click} \mid \text{examined}) = \theta_k \gamma_d$: 0.30 for A but $0.25 \times 0.70 = 0.175$ for D.

**Animation: Relevance versus click-through rate**
1. Hidden truth: the probability each document is clicked once examined. D is best, then E, B, A, C.
2. Examination probability of the rank each document sits at: 1/k. This factor has nothing to do with the document.
3. Observed click-through rate (CTR) from 5,000 sessions: 0.296, 0.213, 0.071, 0.169, 0.111. Sorting by CTR gives A, B, D, E, C, almost the production order.

Now imagine training the next ranker with clicks as labels. A has the highest click rate, so the new model learns to keep A on top; D stays low, keeps getting few clicks, and the next round of training confirms the mistake. Joachims et al. call this distortion **presentation bias**; the dominant part of it, caused by rank alone, is **position bias**.

> **warn:** A low CTR at rank 4 does not mean a document is less relevant than one at rank 1. CTR mixes two things: how often the slot is seen and how good the document is. You must separate them before clicks can serve as relevance labels.

> **key:** Under position bias, $P(\text{click}) = P(\text{examined at rank } k) \times P(\text{click} \mid \text{examined})$. Clicks are biased labels because the first factor depends on the old ranking, not on the document.

**Quiz:** Your logs show document X at rank 1 with CTR 0.20 and document Y at rank 5 with CTR 0.08. Under our model with $\theta_k = 1/k$, which is more relevant?
A. X, because its CTR is 2.5 times higher
B. Y: its relevance is 0.08 / 0.2 = 0.40, double X's 0.20
C. They are equally relevant; CTR differences are noise
D. It cannot be decided without human labels

*Answer:* B. Y: its relevance is 0.08 / 0.2 = 0.40, double X's 0.20. Divide CTR by the examination probability of the slot: X is 0.20 / 1 = 0.20 and Y is 0.08 / 0.2 = 0.40. Y wins. This is exactly the correction the rest of the course builds.

**Quiz:** A team retrains its ranker every week on raw clicks from the previous week. What is the most likely long-run effect?
A. Rankings converge to true relevance because errors average out
B. The ranker drifts toward random order
C. The ranker keeps reinforcing whatever it already put on top
D. Click volume rises because users see better results

*Answer:* C. The ranker keeps reinforcing whatever it already put on top. Documents at the top get more clicks simply because they are seen more, so the labels favor the current order and the retrained model keeps it. Averaging more biased data does not remove a systematic bias.

## Lesson 2: Click models: PBM, cascade, UBM and DBN

A **click model** is a probabilistic model of how a user scans a result page and decides what to click. Chuklin, Markov and de Rijke's book *Click Models for Web Search* traces the term to Craswell et al. (2008), who introduced the cascade model. Almost every click model is built on the **examination hypothesis**: a user clicks a document if and only if they examined it and were attracted by it.

$$
C_d = 1 \iff E_d = 1 \text{ and } A_d = 1, \qquad P(C_d = 1) = P(E_d = 1)\,P(A_d = 1)
$$
*The examination hypothesis. C, E and A are 0 or 1: clicked, examined, attracted. A click needs both, so with examination and attraction treated as independent, the click probability is the examination probability times the attraction probability.*

Models differ in what drives examination. This lesson compares four: the position-based model (PBM), the cascade model, the user browsing model (UBM) and the dynamic Bayesian network model (DBN). In the **position-based model (PBM)**, examination depends only on the rank: $P(E = 1) = \theta_k$, where $E$ is 1 when the user examines the result, and attraction is a per query-document parameter $\gamma_{q,d}$. The book points out that attraction is a property of the snippet the user sees (the title and text excerpt shown for the result), which correlates with judged relevance but is not identical to it. Our toy engine from lesson 1 is exactly a PBM.

**Animation: What drives a click in each model**
1. Position-based model: rank alone sets the chance of examination, the query-document pair sets attraction, and a click needs both.
2. Cascade model: the user reads top to bottom and stops at the first click. Rank k is examined only if every result above it was examined and skipped.
3. User browsing model (Dupret and Piwowarski, 2008): examination depends on the rank and on the rank of the most recent click above it.
4. Dynamic Bayesian network, DBN (Chapelle and Zhang, 2009): after a click the user may be satisfied (probability sigma) and stop; otherwise they continue down the page with a fixed probability.

The **cascade model** (Craswell et al., 2008) assumes the user scans from the top, examines each result in turn, and leaves after the first click. Rank 1 is always examined; rank $k$ is examined only if rank $k-1$ was examined and not clicked. So the examination probability of a slot is the product of the non-click probabilities of everything above it.

$$
P(E_1 = 1) = 1, \qquad P(E_k = 1) = \prod_{j<k} (1 - \gamma_{d_j})
$$
*Cascade examination probability for a ranking d_1, d_2, ... (a session has at most one click).*

**Animation: Cascade examination depends on what is above**
1. Cascade model on the production order A, B, C, D, E with our relevances. Rank 2 is seen with probability 1 - 0.30 = 0.700, rank 4 with 0.7 x 0.55 x 0.8 = 0.308.
2. Put the best documents on top (D, E, B, A, C). Now rank 2 is seen only 30 percent of the time, because 70 percent of users click D and leave.

That is the key difference from PBM: under the cascade model the chance that rank 2 is seen depends on which document sits at rank 1. The book also notes the practical upside: because a cascade session has at most one click, every result above the click was examined and every result below it was not, so parameters can be estimated by simple counting. The downside is that it cannot explain sessions with two or more clicks, and our PBM log has 1,005 of them in 5,000 sessions.

Later models mix the two ideas:

- **DCM**, the dependent click model (Guo et al.), lets the user continue after a click with a rank-dependent probability.
- **UBM** keeps position-based examination but conditions it on the rank of the previous click.
- **DBN**, the dynamic Bayesian network model, is named for its structure: a Bayesian network is a graph of random variables whose arrows say which depends on which, and "dynamic" means the same small set of variables (examined, attracted, satisfied) repeats at every rank, each rank depending on the one above. It separates *attractiveness* (the snippet earns the click) from *satisfaction* $\sigma$ (the page answered the need). A satisfied user stops; otherwise they continue with a fixed probability, written $\gamma$ in the book, which is unrelated to our relevance $\gamma_d$. **Simplified DBN** sets that continuation probability to 1.

$$
\text{DCM: } P(E_{k+1}=1 \mid E_k=1, C_k=1) = \lambda_k, \qquad P(E_{k+1}=1 \mid E_k=1, C_k=0) = 1
$$
*Dependent click model: after a click at rank k the user continues with a rank-dependent probability lambda_k; after a skip they always continue, as in the cascade model.*

$$
\text{UBM: } P(E_k=1 \mid C_1, \dots, C_{k-1}) = \theta_{k,k'}, \qquad k' = \max\{j < k : C_j = 1\} \text{ or } 0
$$
*User browsing model: one examination parameter per pair of rank k and rank k' of the most recent click above it (k' = 0 when nothing above was clicked). PBM is the special case where theta does not depend on k'.*

$$
\text{DBN: } P(S_k=1 \mid C_k=1) = \sigma_d, \qquad P(E_{k+1}=1 \mid S_k=1) = 0, \qquad P(E_{k+1}=1 \mid E_k=1, S_k=0) = \gamma
$$
*Dynamic Bayesian network: a click on d satisfies the user with probability sigma_d and a satisfied user stops; an unsatisfied user (or one who skipped) continues with the single continuation probability gamma. Simplified DBN sets gamma = 1.*

> **tip:** Classic click models were built to estimate a relevance value for each query-document pair from many repeated sessions. **Unbiased learning to rank** means training a ranker on clicks with the position bias corrected, so that on average each corrected click equals the true relevance. It borrows only the examination part, the **propensity** (the chance that a result at its rank is examined at all), and uses it to reweight individual clicks, so queries do not need to repeat.

**Quiz:** A log has many sessions where users clicked results at both rank 2 and rank 5. Which model assigns these sessions zero probability?
A. The cascade model
B. The position-based model
C. The user browsing model
D. The dynamic Bayesian network model

*Answer:* A. The cascade model. The cascade model ends a session at the first click, so two clicks are impossible. PBM treats ranks independently, UBM explicitly conditions on the last click, and DBN continues after an unsatisfying click.

**Quiz:** Under the cascade model with the production order A, B, C, D, E, you move a highly attractive document into rank 1. What happens to the examination probability of rank 3?
A. It rises, because users trust a good top result
B. It stays the same, because it is a property of rank 3
C. It falls, because more users click at rank 1 and stop
D. It becomes exactly zero

*Answer:* C. It falls, because more users click at rank 1 and stop. Cascade examination at rank 3 is (1 - gamma at rank 1)(1 - gamma at rank 2). A more attractive rank-1 document shrinks the first factor, so fewer users ever reach rank 3. It stays above zero unless gamma at rank 1 equals 1.

## Lesson 3: Fitting and evaluating click models

Lesson 2 wrote four click models down. To use one you must **fit** it to a log (estimate its parameters) and then check how well it **predicts** clicks it has not seen. Take six sessions from our 5,000-session log: the first six in which anything was clicked (sessions 3, 5, 6, 7, 8 and 11). Two of them have two clicks.

- session 3: B and C; session 5: E; session 6: B
- session 7: B and D; session 8: B; session 11: A

**Animation: Which impressions each model counts**
1. Six logged sessions on the ranking A, B, C, D, E. Rows are ranks; columns are sessions 3, 5, 6, 7, 8 and 11. Only clicks are recorded.
2. Cascade view: a session ends at its first click. Everything above it was examined and skipped (skip), the first click was examined and attractive, and the rest is ignored. The second clicks of sessions 3 and 7 are thrown away.
3. Simplified DBN view: the user examines everything down to the last click and then leaves. Sessions 3 and 7 now count ranks 3 and 4 as examined, and their second clicks are kept.
4. Counting per document: attractiveness = clicks / counted impressions. Cascade: A 1/6, B 4/5, C 0/1, D 0/1, E 1/1. Simplified DBN: A 1/6, B 4/5, C 1/3, D 1/2, E 1/1.

Both models can be fitted by **counting** because, under their assumptions, nothing is hidden. In the cascade model every result above the first click was examined and skipped and nothing below it was examined, so a result's attractiveness is its clicks divided by the sessions in which it sat at or above the first click. Chuklin, Markov and de Rijke's book derives the same kind of counts for the simplified DBN (SDBN) as maximum likelihood estimates (MLE: the parameter values that make the observed log most probable):

$$
\hat{\alpha}_d = \frac{\#\{\text{clicks on } d\}}{\#\{\text{sessions with } d \text{ at or above the last click}\}}, \qquad \hat{\sigma}_d = \frac{\#\{\text{sessions where } d \text{ is the last click}\}}{\#\{\text{clicks on } d\}}
$$
*SDBN estimates from the book, with alpha the attractiveness and sigma the satisfaction. In our six sessions B was clicked 4 times and was the last click twice (sessions 6 and 8), so sigma_B = 2/4 = 0.5; A, C, D and E were each the last click every time they were clicked.*

**Predict:** Cascade and SDBN agree on A and B but not on C and D (cascade 0 and 0, SDBN 0.33 and 0.5). Which model is closer to the truth for D, whose real attractiveness is 0.70?

*Answer:* SDBN. The cascade model only learns from the first click, so D's single click in session 7, a second click, is discarded and D looks unattractive. Both estimates come from one to three impressions, which is why real fits need far more sessions. PyClick, the reference implementation, starts every counted parameter at 1 click out of 2 impressions, a pseudo-count that keeps tiny counts away from 0 and 1.

The PBM, UBM and full DBN cannot be fitted by counting: whether an unclicked result was examined is hidden (and in the full DBN so is what happens after the last click). They need expectation-maximization, which lesson 7 works through for the PBM.

To decide which fitted model is better, the book evaluates on **held-out sessions** (sessions not used for fitting). The **log-likelihood** is the sum over test sessions of the log probability the model gives to the exact click pattern observed; it is at most 0, and higher is better. **Perplexity** (Dupret and Piwowarski, 2008) is reported per rank:

$$
p_r = 2^{-\frac{1}{|S|}\sum_{s \in S}\left(c^{(s)}_r \log_2 q^{(s)}_r + (1 - c^{(s)}_r)\log_2 (1 - q^{(s)}_r)\right)}
$$
*q_r is the model's predicted click probability at rank r, computed from the query and the documents only, not from the session's other clicks. A perfect model scores 1; predicting 0.5 everywhere scores exactly 2, the coin-flip baseline a useful model must beat; a wrong one can exceed 2. Lower is better.*

The book also defines **conditional perplexity**, which uses the click probability given the clicks above rank $r$ in the same session; it is the per-rank breakdown of the log-likelihood. We fitted PBM, cascade and SDBN on the first 3,750 sessions of our log and tested on the last 1,250 (the 75/25 split PyClick's example script uses). With a single fixed ranking, the PBM fit simply predicts each rank's click-through rate, because only the product $\theta_k \gamma_d$ is visible.

**Animation: Per-rank perplexity on 1,250 held-out sessions**
1. PBM, the model that generated the log: 1.840, 1.703, 1.280, 1.565, 1.375 (mean 1.552). Rank 1 is hardest because its click rate, about 0.30, is closest to a coin flip.
2. Cascade: worse at every rank below 1 (mean 1.575). Its fitted examination drops too fast, so it predicts a click rate of 0.154 at rank 2 where the training log has 0.210.
3. SDBN ties PBM exactly (mean 1.552): with one fixed ranking and a free attractiveness per document, its fitted marginal click probabilities equal each rank's click-through rate too.
4. Conditional perplexity separates them. PBM is unchanged (its ranks are independent); SDBN rises to a mean of 1.577 because it wrongly expects users to stop after a satisfying click.
5. Cascade, conditional: 244 test sessions have a click below the first one, which cascade calls impossible. Even with such outcomes floored at probability 0.000001, ranks 2 and 4 score 3.71 and 3.80, worse than a coin.

The log-likelihood tells the same story. Averaged over the 1,250 test sessions (natural log), PBM scores $-2.155$ per session and SDBN $-2.237$; the cascade model gives 244 sessions probability 0, so its log-likelihood is minus infinity. PyClick's cascade implementation avoids minus infinity by giving every rank below the first click, clicked or not, the probability `PROB_MIN` = 0.000001, so its conditional perplexity at those ranks is far higher than our floored values.

```
from pyclick.click_models.SDBN import SDBN
from pyclick.click_models.Evaluation import LogLikelihood, Perplexity
from pyclick.search_session.SearchSession import SearchSession
from pyclick.search_session.SearchResult import SearchResult

def to_session(query, docs, clicks):
    s = SearchSession(query)
    s.web_results = [SearchResult(d, c) for d, c in zip(docs, clicks)]
    return s

train = [to_session('q', 'ABCDE', c) for c in train_clicks]
test = [to_session('q', 'ABCDE', c) for c in test_clicks]
model = SDBN()        # counting (MLE); PBM(), UBM(), DBN() run EM
model.train(train)
print(LogLikelihood().evaluate(model, test))
print(Perplexity().evaluate(model, test))   # (mean, per-rank list)
```
*PyClick's API (our numbers come from a short NumPy script). EM models default to 50 iterations. Perplexity averages over 10 ranks, padding ranks 6 to 10 with 1, and LogLikelihood averages over the results of each session, so it prints one fifth of our per-session values (-0.447 for SDBN).*

> **warn:** A model that predicts clicks well has not necessarily separated position from relevance. On logs from one fixed ranking PBM and SDBN tie on perplexity, and PBM itself only pins down $\theta_k \gamma_d$, never the two factors. Lesson 7 shows what extra variety a log needs, and lesson 9 shows that on a real search engine better click prediction did not mean better rankings.

**Quiz:** Which click models can be fitted by simple counting, without expectation-maximization?
A. PBM, because its examination depends only on the rank
B. UBM, because it conditions examination on the last click
C. Cascade and simplified DBN, because their assumptions make every examination observable
D. Full DBN, because satisfaction is observed after the last click

*Answer:* C. Cascade and simplified DBN, because their assumptions make every examination observable. Cascade says everything above the first click was examined and nothing below; SDBN says the same about the last click. Either way no examination variable is hidden. PBM and UBM leave the examination of unclicked results hidden, and full DBN hides what happens after an unsatisfied last click.

**Quiz:** A cascade model fitted on half of a log has log-likelihood minus infinity on the other half. What is the most likely cause?
A. Some test sessions contain more than one click
B. Its attractiveness estimates are all below 0.5
C. The test set contains sessions without any clicks
D. Perplexity was computed with base-2 logarithms

*Answer:* A. Some test sessions contain more than one click. The cascade model ends a session at the first click, so it assigns probability 0 to any later click, and one zero-probability session makes the summed log-likelihood minus infinity. Sessions without clicks are perfectly possible under the cascade model.

## Lesson 4: Inverse propensity scoring turns clicks into unbiased labels

The **propensity** of a click is the probability that the user observed that result's relevance at all. Under the PBM it is just the examination probability $\theta_k$ of the rank where the result was shown. Joachims, Swaminathan and Schnabel (WSDM 2017, the ACM conference on Web Search and Data Mining) borrowed **inverse propensity scoring (IPS)** from causal inference, where it corrects for cases being observed with unequal probability: each observed case is weighted by one over its probability of being observed, so it stands in for all the similar cases that were missed. Here that means: weight every click by one over its propensity (Wang, Bendersky, Metzler and Najork independently proposed the same weighting for learning to rank in 2016).

Why does that work? Take a document shown at rank $k$. Its click $c$ is 1 with probability $\theta_k \gamma_d$. An estimate is **unbiased** when its average over many repetitions of the random process (its expected value) equals the true quantity; its **bias** is the gap between that average and the truth. Dividing by the known $\theta_k$ cancels the bias in expectation:

$$
\mathbb{E}\left[\frac{c}{\theta_k}\right] = \frac{\theta_k\,\gamma_d}{\theta_k} = \gamma_d
$$
*The expected weighted click is theta_k times gamma_d over theta_k, which is gamma_d: on average a click divided by its propensity equals the relevance. Valid whenever the propensity is greater than zero for every relevant document.*

**Animation: IPS estimates from the 5,000-session log**
1. Exam probabilities and click counts for ranks 1 to 5 from the 5,000-session log.
2. Rank 1 has weight 1: the IPS estimate equals the CTR, 0.296 (truth 0.30).
3. Rank 2: each click counts double. 1,066 clicks become 0.426 (truth 0.45).
4. Rank 3: weight 3 turns a CTR of 0.071 into 0.214 (truth 0.20).
5. Rank 4 holds D. Weight 4 lifts a CTR of 0.169 to 0.677 (truth 0.70): D is now the best estimate.
6. Rank 5: weight 5 gives E 0.557 (truth 0.55). The IPS order is D, E, B, A, C, the true order.

**Animation: Naive CTR versus IPS against the truth**
1. Naive CTR: biased toward the top slots, ranks A first.
2. IPS estimates: 0.296, 0.426, 0.214, 0.677, 0.557. Each is within 0.03 of the truth, and the order D, E, B, A, C is now correct.
3. The hidden truth for comparison. IPS recovered it from biased clicks plus known propensities, with no human labels.

Joachims et al. apply this to a ranking metric, not just per-document scores. With binary relevance, take the metric $\Delta$ = sum of the ranks of the relevant documents (lower is better). For a new ranking $S$, the IPS estimate from one logged query uses only the clicked documents:

$$
\hat{\Delta}_{IPS}(S) = \sum_{d:\, c_d = 1} \frac{\operatorname{rank}(d \mid S)}{\theta_{\operatorname{rank}(d \mid \bar{y})}}
$$
*Sum over the clicked documents only: each one contributes its rank in the candidate ranking S, rank(d|S), divided by the propensity of the rank where it was shown in the logged ranking y-bar.*

**Predict:** A logged session shows A, B, C, D, E and the user clicked A (rank 1) and D (rank 4), with propensities 1 and 0.25. Score the old ranking and a new one that swaps A and D. Which does IPS prefer, and what would an unweighted sum say?

*Answer:* Old ranking: $1/1 + 4/0.25 = 17$. New ranking (D at 1, A at 4): $1/0.25 + 4/1 = 8$. IPS prefers the new ranking. The unweighted sum is $1 + 4 = 5$ for both, a tie: without weights, the click on a rarely seen rank-4 result counts no more than the click on rank 1.

Because each query instance gives an unbiased estimate, the average over many queries is an unbiased estimate of the true risk (the metric's expected value over all queries), and you can minimize it. SVM-Rank is Joachims's ranking support vector machine: a linear scoring model trained on document pairs, with a hinge penalty whenever the preferred document fails to outscore the other by a margin. Their **Propensity SVM-Rank** turns each clicked result into a training example with weight one over its propensity (the paper writes the propensity as $Q$, not to be confused with the query $q$), and asks it to outrank every other candidate. Any loss built from per-click terms can be reweighted the same way; the snippet below uses a softmax cross-entropy (as in ListNet: turn the scores into probabilities with a softmax and add minus the log probability of each clicked document), the loss used by the dual learning algorithm in lesson 7.

$$
\operatorname{rank}(d \mid S) = 1 + \sum_{d' \neq d} \mathbf{1}[s(d') > s(d)] \;\le\; 1 + \sum_{d' \neq d} \max\big(0,\, 1 - (s(d) - s(d'))\big)
$$
*Joachims et al.'s bound. Any document d' that outscores d makes 1 - (s(d) - s(d')) greater than 1, so each indicator is covered by its hinge term. Unlike the rank, the right side is convex in the scores s.*

Propensity SVM-Rank minimizes the sum over clicks of $1/\theta$ times this hinge bound, plus a regularizer: an upper bound on the IPS-estimated rank sum, and one a linear SVM solver can handle. Apply it to the predict example with scores 5, 4, 3, 2, 1 down each ranking. Old ranking: A's bound is 1 (exact), while D at rank 4 gets $1 + 4 + 3 + 2 + 0 = 10$, so the weighted total is $1 \times 1 + 4 \times 10 = 41$. New ranking (D scored 5, A scored 2): $4 \times 1 + 1 \times 10 = 14$. The bound is loose (10 for a true rank of 4) but prefers the same ranking as the exact estimate.

```
import numpy as np

def ips_softmax_loss(scores, clicked, ranks, theta, tau=0.0):
    # scores: model scores for the logged list
    # clicked: 0/1 per document; ranks: 1-based logged ranks
    log_p = scores - np.log(np.sum(np.exp(scores)))
    w = 1.0 / np.maximum(theta[ranks - 1], tau)
    return -np.sum(clicked * w * log_p)
```
*Per-query listwise loss weighted by inverse propensity scoring. Only clicked documents contribute; tau is an optional clipping threshold (lesson 5).*

> **key:** Only clicked documents need propensities, and the estimate is unbiased only if the propensities are correct and every relevant document has a nonzero chance of being observed. Joachims et al. also require that propensities depend only on logged information (unconfoundedness).

> **warn:** IPS fixes the examination part of the bias, not click noise. If users sometimes click irrelevant results, those clicks are also upweighted. Joachims et al. show that, as long as relevant results are clicked more often than irrelevant ones, this bias is order preserving: with enough data the best ranking stays the same, but the estimates are no longer exactly relevance.

**Quiz:** A result at logged rank 10 with propensity 0.1 is clicked once. Under IPS, how much does that click count compared with one click at rank 1 (propensity 1)?
A. The same, a click is a click
B. One tenth as much, because the slot is unreliable
C. Ten times as much
D. It is discarded because the propensity is below 0.2

*Answer:* C. Ten times as much. The weight is 1/0.1 = 10. Only one in ten users looked at rank 10, so each observed click stands for about ten users who would have clicked had they looked.

**Quiz:** Which statement about the IPS estimator is correct?
A. It needs propensities for unclicked documents too
B. It is unbiased only if the same query repeats many times
C. It needs the logged ranking to be random
D. It is unbiased per query instance, so sparse queries are fine

*Answer:* D. It is unbiased per query instance, so sparse queries are fine. The proof works per query instance: the expectation over examination of c/theta is gamma for each instance. That is why IPS suits sparse logs like personal search (people searching their own email or files), where classic per-pair click models fail. Unclicked documents contribute zero, so their propensities are not needed.

## Lesson 5: Small propensities, high variance, and clipping

Unbiased does not mean accurate. A click at rank $k$ is multiplied by $1/\theta_k$, so rare low-rank clicks get huge weights and the estimate jumps around from one log to the next. Make the bias steeper to see it: set $\theta_k = 1/k^2$ ($\eta = 2$), giving propensities 1, 0.25, 0.111, 0.0625 and 0.04. A click at rank 5 now counts **25** times.

We simulated 4,000 independent logs of $n = 500$ sessions each on the same A to E ranking, computed the IPS estimate in each, and measured the spread. The variance of one weighted click has a closed form, which matches the simulation. Here is where it comes from. A click $c$ is 1 with probability $p = \theta_k \gamma_d$, so its variance is $p(1-p)$. Dividing by $\theta_k$ divides the variance by $\theta_k^2$, which leaves $\gamma_d (1 - \theta_k \gamma_d) / \theta_k$. Averaging $n$ independent sessions divides the variance by $n$, and the standard deviation (SD) is its square root:

$$
\operatorname{Var}\left[\frac{c}{\theta_k}\right] = \frac{\gamma_d\,(1 - \theta_k \gamma_d)}{\theta_k}, \qquad \operatorname{SD}(\hat{\gamma}_d) = \sqrt{\frac{\gamma_d (1 - \theta_k \gamma_d)}{\theta_k\, n}}
$$
*For D at rank 4: 1 - 0.0625 x 0.7 = 0.956, and sqrt(0.7 x 0.956 / (0.0625 x 500)) = 0.146; the simulation gives 0.147. The small theta_k in the denominator is what makes low ranks noisy.*

**Animation: Spread of IPS estimates across 4,000 logs**
1. Standard deviation of the IPS estimate with n = 500 sessions. Rank 1 wobbles by 0.021; D and E at ranks 4 and 5 wobble by 0.147 and 0.161, about a fifth and over a quarter of their values.
2. With only 100 sessions every SD grows by about sqrt(5), since SD shrinks with the square root of n and 500 / 100 = 5. E's estimate now has SD 0.36. The best document D comes out on top in only 54 percent of logs (vs 75 percent at n = 500).

**Propensity clipping** trades bias for variance: replace each propensity by $\max(\theta_k, \tau)$ for a threshold $\tau$, so no weight exceeds $1/\tau$. Joachims et al. cite this idea from the counterfactual learning literature (learning a new policy from logs collected under a different one) and show that clipping improved Propensity SVM-Rank when click data was small, with $\tau$ chosen by cross-validation. For a clipped rank the estimate now converges to $\gamma_d \theta_k / \tau$ instead of $\gamma_d$: a click still happens with probability $\theta_k \gamma_d$, but it is now divided by $\tau$ rather than $\theta_k$.

$$
\hat{\gamma}^{clip}_d = \frac{1}{n}\sum_{i} \frac{c_i}{\max(\theta_k, \tau)}, \qquad \mathbb{E}\big[\hat{\gamma}^{clip}_d\big] = \gamma_d \cdot \min\!\left(1, \frac{\theta_k}{\tau}\right)
$$
*The clipped estimate divides each click by the larger of theta_k and tau. Its expected value is gamma_d times theta_k over tau when theta_k is below tau, and plain gamma_d otherwise.*

**Predict:** With $\tau = 0.0625$ only rank 5 (E, propensity 0.04) is clipped. Predict what happens to how often D is correctly ranked first, starting from 75 percent.

*Answer:* It rises to **94 percent**. E's estimate is shrunk toward 0.55 x 0.04 / 0.0625 = 0.35, so its wild upward swings no longer beat D. The price: E's average is now 0.35 instead of 0.55, and its root mean squared error (RMSE), the square root of bias squared plus variance so it counts both kinds of error, rises from 0.161 to 0.225. Clipping helped the decision we cared about while making one estimate worse.

**Animation: Mean estimate under different clipping thresholds**
1. No clipping: averaged over 4,000 logs the estimates match the truth (0.30, 0.45, 0.20, 0.70, 0.55). Unbiased, but noisy at ranks 4 and 5.
2. tau = 0.0625 clips only rank 5. E drops to 0.35 on average (biased), but D is now first in 94 percent of logs.
3. tau = 0.1 also clips rank 4. D falls to 0.438, below B at 0.451, so D is first in only 44 percent of logs. Too much clipping recreates position bias.

**Animation: Error of one document's IPS estimate versus its propensity**
1. Unclipped error (blue) explodes as the propensity shrinks: it scales like one over the square root of theta times n. Clipping (orange) caps the variance but adds bias left of tau. Dots are the simulated values for D.
2. More data shrinks variance but not bias. At n = 5000 the unclipped curve wins almost everywhere: clipping pays off only when data is scarce.
3. With little data (n = 100) and a small tau, clipping lowers error for the rarest slots. Drag tau to find the crossover.

> **warn:** Clipping changes what the estimator measures. A clipped rank is systematically undervalued, which pushes documents shown low back down, the same direction as the original position bias. Tune $\tau$ on held-out data and report it.

> **tip:** Joachims et al. found misspecified propensities still beat ignoring the bias if the error is conservative: overestimating small propensities (assuming milder bias) is tolerable, underestimating them (assuming steeper bias) can hurt. Clipping is one way of overestimating small propensities.

**Quiz:** A ranker trained with IPS on a small log performs erratically: retraining on a different week of logs reorders many results. Propensities at ranks 8 to 10 are around 0.02. What is the most targeted fix?
A. Drop the propensity weights and train on raw clicks
B. Clip propensities at a tuned tau, or collect more data
C. Multiply all propensities by 10
D. Use only clicks at ranks 8 to 10

*Answer:* B. Clip propensities at a tuned tau, or collect more data. Erratic retraining points to variance from weights near 50. Clipping caps them; more data shrinks variance directly. Dropping weights reintroduces bias, and scaling all propensities by a constant does not change the ranking the estimator prefers.

**Quiz:** You clip at tau = 0.2 with theta_k = 1/k. A document at rank 10 has relevance 0.6. What does its clipped estimate converge to?
A. 0.3
B. 0.6
C. 0.06
D. 1.2

*Answer:* A. 0.3. Expected value is gamma x theta / tau = 0.6 x 0.1 / 0.2 = 0.3. With infinite data the bias stays: the document looks half as relevant as it is.

## Lesson 6: Beyond position bias: trust bias, top-k cutoffs and affine correction

Lesson 4 stated two conditions for IPS: a click on an examined result must reflect relevance, and every relevant result must have some chance of being seen. A real top-10 result page breaks both. Users click a weak result at rank 1 because they trust the engine, and a relevant result at rank 14 is never on the page at all. This lesson shows that even exact propensities then leave IPS biased, and what replaces it.

**Trust bias.** Agarwal, Wang, Li, Bendersky and Najork (WWW 2019, The Web Conference) built on an eye-tracking study showing that users click higher results more often even when the examined results are equally relevant. They model a binary relevance $R$ per user and two click probabilities after examination at rank $k$: $\epsilon^+_k$ if the result is relevant and $\epsilon^-_k$ if it is not. A relevant result is missed with probability $1 - \epsilon^+_k$; a non-relevant one is clicked by mistake with probability $\epsilon^-_k$. Fitting this TrustPBM model to personal search logs, they found $\epsilon^+_k$ close to 1 at every rank while $\epsilon^-_k$ was much higher at the top ranks.

$$
P(C = 1 \mid d, k) = \theta_k\big(\epsilon^+_k \gamma_d + \epsilon^-_k (1 - \gamma_d)\big) = \alpha_k \gamma_d + \beta_k, \qquad \alpha_k = \theta_k(\epsilon^+_k - \epsilon^-_k),\ \ \beta_k = \theta_k \epsilon^-_k
$$
*Here gamma_d is the probability that a user finds d relevant. Vardasbi, Oosterhuis and de Rijke point out that this makes the click probability an affine function of relevance: a slope alpha_k plus an offset beta_k.*

We rerun our toy with trust bias, using the noise profile from Vardasbi et al.'s simulations: $\epsilon^+_k = 1 - (k + 1)/100$ and $\epsilon^-_k = 0.65/k$ on our five ranks, so $\epsilon^+$ is 0.98, 0.97, 0.96, 0.95, 0.94 and $\epsilon^-$ is 0.65, 0.325, 0.217, 0.163, 0.13. Examination is still $\theta_k = 1/k$, the ranking is still A to E, and the 5,000 sessions use the same seed. Now 43 percent of all clicks land on a result the user did not find relevant, and A at rank 1 collects 3,730 clicks.

**Predict:** You know $\theta_k$ exactly. Apply plain IPS (each result's clicks divided by $n\,\theta_k$). Does D still come out on top?

*Answer:* No. IPS gives A 0.746, D 0.674, B 0.603, E 0.589, C 0.391, so A is ranked first. Dividing by $\theta_k$ removes examination but leaves $\epsilon^+_k \gamma_d + \epsilon^-_k(1 - \gamma_d)$, and at rank 1 the mistaken clicks add $0.65 \times 0.7 = 0.455$ to the 0.3 x 0.98 = 0.294 that A's relevant clicks contribute.

Vardasbi et al. (CIKM 2020, the ACM Conference on Information and Knowledge Management) prove that no IPS estimator fixes this. Their counterexample needs just one query and two documents: under trust bias that differs between ranks, there is no choice of propensities $\rho$ (even ones that depend on the query, document and rank) that orders every pair of rankers correctly without already knowing the relevances. The reason is structural: IPS can only multiply clicks, while trust bias *adds* $\beta_k$ clicks regardless of relevance, and no multiplication removes an added constant. Their **affine estimator** subtracts the offset before reweighting:

$$
\hat{\gamma}_d = \frac{1}{n}\sum_{i=1}^{n} \frac{c_i - \beta_k}{\alpha_k}, \qquad \mathbb{E}\big[\hat{\gamma}_d\big] = \frac{(\alpha_k \gamma_d + \beta_k) - \beta_k}{\alpha_k} = \gamma_d
$$
*Clicks are reweighted by one over alpha_k and every impression pays a penalty beta_k / alpha_k. With no trust bias (epsilon-minus = 0, epsilon-plus = 1) it reduces to IPS.*

**Animation: Relevance estimates under trust bias (5,000 sessions)**
1. The truth: D, E, B, A, C.
2. IPS with the exact theta_k: 0.746, 0.603, 0.391, 0.674, 0.589. Trusting clicks at rank 1 inflate A past D, so the order is A, D, B, E, C.
3. Affine correction with the same log: 0.291, 0.431, 0.235, 0.649, 0.567. The order D, E, B, A, C is right again.

The correction costs variance, because $\alpha_k$ is smaller than $\theta_k$ and each impression's penalty is subtracted. Over 4,000 logs of 500 sessions, the SD of D's estimate is 0.068 under IPS and 0.086 under the affine estimator, yet D comes out first in 88 percent of logs with the affine estimator and only 29 percent with IPS, whose estimates are tightly wrong.

The affine estimator needs $\alpha_k$ and $\beta_k$. Agarwal et al. estimate TrustPBM with an extension of regression EM (the feature-based EM covered in lesson 7) and note that randomized data alone cannot identify its parameters; Vardasbi et al. observe that only two quantities per rank are needed, $P(C = 1 \mid R = 1, k) = \alpha_k + \beta_k$ and $P(C = 1 \mid R = 0, k) = \beta_k$.

> **warn:** Better propensities do not cure trust bias. In the toy above $\theta_k$ was exact and IPS still ranked A first. If clicks at top ranks are partly trust, you need the affine correction (or the Bayes-IPS reweighting Agarwal et al. proposed, which Vardasbi et al. show is still biased).

**Item-selection bias.** Oosterhuis and de Rijke (SIGIR 2020) consider top-$k$ pages. A document outside the top $k$ cannot be examined, so its propensity is exactly 0, and the IPS of lesson 4 (which they call *policy-oblivious*, since it ignores how the ranking was chosen) is unbiased only if every relevant item has a nonzero chance of being seen in **every** displayed ranking. A deterministic ranker that shows A, B, C when $k = 3$ gives D and E no clicks ever. The fix needs a **stochastic logging policy** $\pi$ (one that sometimes shows other rankings) and a **policy-aware propensity**: the examination probability averaged over the rankings the policy can show.

$$
\rho_d = \sum_{R} \pi(R \mid q)\, \theta_{\operatorname{rank}(d \mid R)}, \qquad \hat{\gamma}_d = \frac{1}{n}\sum_{i : c_i(d) = 1} \frac{1}{\rho_d}
$$
*Policy-aware propensity scoring. A document missing from a ranking contributes 0 to that ranking's term. It is unbiased if every relevant item has a nonzero probability of appearing in the top k.*

**Animation: Top-3 pages: policy-oblivious versus policy-aware IPS**
1. Policy: 80 percent of sessions show A, B, C and 20 percent show D, A, B (theta = 1, 1/2, 1/3). Policy-aware propensities: A 0.9, B 0.467, C 0.267, D 0.2, E 0 (never shown).
2. Policy-oblivious IPS on 5,000 sessions (983 of them showed D): A 0.299, B 0.445, C 0.155, D 0.138. D's clicks are only divided by theta_1 = 1, so D looks worse than A and B.
3. Policy-aware IPS on the same sessions: A 0.296, B 0.445, C 0.194, D 0.690. D is first again. E stays at 0: no estimator can learn about a document the policy never shows.

> **key:** Plain IPS needs three things to hold: the click model matches users (otherwise use an affine correction for trust bias), propensities are computed from the logging policy rather than from the one ranking shown, and every relevant document has a nonzero chance of being displayed and examined.

**Quiz:** Under trust bias you swap the results at rank 1 and rank 4 for half of the traffic (a swap experiment, covered in lesson 7), so both slots see the same documents. What does the ratio of click-through rates at the two slots estimate?
A. Exactly theta_4 / theta_1, because relevance cancels in a swap
B. Only the mistaken-click rate epsilon-minus at rank 4
C. Nothing, since swaps are invalid whenever users trust the ranking
D. The ratio of total click propensities, examination and trust mixed together

*Answer:* D. The ratio of total click propensities, examination and trust mixed together. Both slots see the same document mix, so each slot's click rate is theta_k times (epsilon-plus_k times the mix's relevance plus epsilon-minus_k times its irrelevance). The ratio mixes examination with trust; Agarwal et al. note that TrustPBM's parameters cannot be estimated from randomized data alone.

**Quiz:** A deterministic ranker shows the top 10. A highly relevant document always lands at rank 14. What can IPS do for it?
A. Weight its clicks by 1 over a small propensity such as 0.01
B. Nothing until the logging policy sometimes shows it in the top 10; then policy-aware propensities can recover it
C. Clip its propensity at tau so its weight stays bounded
D. Use the affine estimator, which handles documents that are never clicked

*Answer:* B. Nothing until the logging policy sometimes shows it in the top 10; then policy-aware propensities can recover it. A document outside the top k has examination probability exactly 0 and receives no clicks, so there is nothing to reweight. Oosterhuis and de Rijke's policy-aware estimator is unbiased once a stochastic logging policy gives every relevant document a nonzero chance of appearing in the top k.

## Lesson 7: Estimating propensities: swaps, EM, harvesting, dual learning

Everything so far assumed we know $\theta_k$. In practice it must be estimated, and for plain IPS it only needs to be known up to a constant factor, since scaling every weight does not change which ranking IPS prefers (the affine and doubly robust estimators of lessons 6 and 8 need the absolute values). So we estimate ratios $\theta_k / \theta_1$.

**Swap intervention** (Joachims et al.): for a small slice of traffic, swap the results at rank 1 and rank $k$. Under the PBM the same mix of documents now appears in both slots, so relevance cancels and the click ratio between the two slots estimates $\theta_k/\theta_1$. Wang et al. (SIGIR 2016, the ACM Special Interest Group on Information Retrieval conference) used heavier **result randomization**, uniformly shuffling the top results for a small fraction of users.

**Animation: Propensity ratios from swap experiments**
1. For each k we simulated 2,000 sessions that swap ranks 1 and k half the time (theta_k = 1/k). Estimated ratio = clicks at rank k / clicks at rank 1.
2. Rank 3 is spot on (0.333). Rank 5 reads 0.165 against 0.2: only 140 clicks landed there, so the low slots are estimated from the fewest clicks.

Swapping a rank-10 result into rank 1 visibly hurts those users. Wang, Golbandi, Bendersky, Metzler and Najork (WSDM 2018) compared **RandTopN** (shuffle the top N) with **RandPair** (swap only adjacent ranks $k-1$ and $k$), chaining adjacent ratios: $\theta_k/\theta_1 = (\theta_2/\theta_1)(\theta_3/\theta_2)\cdots(\theta_k/\theta_{k-1})$. In words: multiply the adjacent ratios from rank 2 up to rank $k$; every intermediate $\theta$ cancels. Both gave similar estimates in email and file search, and RandTopN degraded search quality more.

Their main proposal avoids randomization entirely: fit the PBM to ordinary logs with **expectation-maximization (EM)**. Both $\theta_k$ and $\gamma_{q,d}$ are unknown, and so is whether each result was examined. EM fits models with such hidden variables by alternating two steps: the E-step (expectation) uses the current parameters to compute the **posterior** of each hidden variable, its probability given what was observed, and the M-step (maximization) re-fits the parameters as if those probabilities were data. No round lowers the likelihood of the observed clicks (the probability the model assigns to the clicks we actually saw).

Here the E-step computes, for every unclicked impression (one showing of a result), how likely it was unexamined versus unattractive; a click means both examination and attraction happened. Write $R$ for attraction (relevance), as the paper does; lesson 2 called it $A$. An unclicked impression has probability $1 - \theta_k \gamma_{q,d}$; examined but unattractive has probability $\theta_k (1 - \gamma_{q,d})$, and unexamined but attractive $(1 - \theta_k)\gamma_{q,d}$. Dividing each by the first gives the posteriors:

$$
P(E=1, R=0 \mid C=0) = \frac{\theta_k (1-\gamma_{q,d})}{1 - \theta_k \gamma_{q,d}}, \qquad P(E=0, R=1 \mid C=0) = \frac{(1-\theta_k)\gamma_{q,d}}{1 - \theta_k \gamma_{q,d}}
$$
*The M-step sets theta_k to the average posterior of E at rank k and gamma to the average posterior of R for that pair.*

**Animation: EM recovers position bias from two rankers' logs**
1. Log: 5,000 sessions of ranker 1 (A, B, C, D, E) and 5,000 of ranker 2 (D, E, A, B, C). Start EM with every theta and gamma at 0.5, so all ratios are 1.
2. After 1 iteration the ratios already decrease with rank, but the tail is too flat.
3. After 5 iterations rank 3 is nearly right (0.334); ranks 4 and 5 are still too high.
4. After 20 iterations ranks 3 and 4 are close; rank 5 (0.261 vs 0.2) is still about 30 percent high and rank 2 (0.633) is still converging.
5. After 1,000 iterations: 0.525, 0.333, 0.256, 0.221 against 0.5, 0.333, 0.25, 0.2. The relevances come out as 0.296, 0.423, 0.196, 0.699, 0.524 (scaled by theta_1).

> **warn:** EM can only separate rank from document if the same documents appear at different ranks, and those overlaps must link all ranks together. When ranker 2 was D, E, B, A, C instead, ranks {1, 4} and {2, 3, 5} never shared a document, the relative scale between the two groups was unidentifiable, and EM's answer for rank 2 depended on its starting point: 0.63 with every parameter starting at 0.5, 0.53 with theta starting at 0.3 and gamma at 0.5 (truth 0.5). Lesson 9 turns this into a test.

Personal search makes identifier-based EM (one $\gamma$ per query and document identifier) hard: documents are private and clicks per (query, document) pair are very sparse. **Regression EM** replaces the per-pair $\gamma_{q,d}$ with a function of ranking features, $\gamma = f(x_{q,d})$, so similar documents share strength. In the M-step it samples binary relevance labels from the E-step posteriors and fits a gradient-boosted tree model (the paper used depth-3 trees with shrinkage 0.2, the learning rate that scales each new tree).

Two later ideas remove the need for dedicated experiments:

- **Intervention harvesting** (Agarwal, Zaitsev, Wang, Li, Najork, Joachims, WSDM 2019): logs from several historic rankers, such as A/B test arms (the alternative rankers that live traffic was split between during an experiment), already contain the same document for the same query at different ranks. Those pairs act as natural swaps, provided the query distribution does not depend on which ranker served it. An extremum estimator, one defined as the values that maximize an objective, then combines the many local swaps into one consistent set of propensities.

- **Dual learning algorithm, DLA** (Ai, Bi, Luo, Guo, Croft, SIGIR 2018): treat propensity estimation as the mirror image of unbiased ranking. Train the ranker with inverse *propensity* weights and the propensity model with inverse *relevance* weights, updating both from the same click batches, with softmax cross-entropy losses. The mirror works because a click needs both examination and relevance: dividing clicks by the propensity estimates relevance, and by the same algebra dividing clicks by the estimated relevance estimates the propensity.

**Animation: An unbiased learning-to-rank loop in production**
1. Users click on rankings and the logs record clicks plus the rank each result was shown at.
2. Swap-based methods need a small intervention slice to estimate theta_k. EM, harvesting and DLA get it from regular logs.
3. Training reweights each click by one over its propensity (possibly clipped) and fits the next ranker, which in turn generates new logs.
4. DLA merges the propensity estimator and the training box: both models are learned jointly from the same clicks.

A DLA iteration in numbers. Ai et al. use softmax probabilities on both sides: $P_S$ is a softmax of the ranking scores over a query's results, and $P_E$ a softmax of one propensity logit per rank. Each click at rank $k$ on document $x$ then adds a loss term to each model:

$$
\ell_S = -\sum_{x \text{ clicked}} \frac{P_E(1)}{P_E(k_x)} \log P_S(x), \qquad \ell_E = -\sum_{x \text{ clicked}} \frac{P_S(x_1)}{P_S(x)} \log P_E(k_x)
$$
*The ranking model's loss is weighted by inverse propensity (IPW); the propensity model's loss by inverse relevance (IRW), where x_1 is the document at rank 1. Both weights are normalized by the rank-1 value and treated as constants within a step.*

**Animation: Three DLA steps on a two-query batch**
1. Query 1 clicked rank 1; query 2 clicked ranks 1 and 3. Both models start at zero, as in Ai et al.'s Algorithm 1, so every softmax is uniform.
2. Step 1: every weight is 1. Two clicks at rank 1 and one at rank 3 push the rank-1 logit up; the never-clicked rank 2 goes down. Estimated theta ratios: 1, 0.368, 0.607.
3. Step 2: rank 3 now looks less examined, so its click counts 1.649 times in the ranking loss. Query 2's rank-3 document climbs to 0.483, past its rank-1 document (0.159).
4. Step 3, the mirror: the ranker now rates query 2's rank-3 document above its rank-1 document, so that click's inverse-relevance weight drops to 0.723. A click on a relevant document says less about examination (toy batch: real ones hold thousands of queries).

> **key:** Pick the propensity source by how much user disruption you can afford: randomization or swaps are simplest and most trustworthy, EM and intervention harvesting use existing logs but rest on model assumptions, and DLA learns everything jointly. Every option inherits the click model's assumptions; if users behave like a cascade, a position-only propensity is misspecified (Vardasbi, de Rijke and Markov, SIGIR 2020, derive cascade-based propensities that depend on the clicks above).

**Quiz:** You only have logs from one fixed production ranker that never changes the order for a given query. Which method can still estimate position bias from these logs alone?
A. Intervention harvesting
B. Regression EM, using features shared by documents at different ranks
C. Identifier-based EM over (query, document) pairs
D. None: a swap experiment is mandatory

*Answer:* B. Regression EM, using features shared by documents at different ranks. Harvesting needs several rankers, and identifier-based EM needs each pair at multiple ranks. Regression EM only needs similar feature vectors to appear at different ranks, which happens across queries even with one deterministic ranker, though it relies on the regression model being right.

**Quiz:** In a RandPair experiment that swaps ranks 3 and 4 half the time, rank 4 receives 600 clicks and rank 3 receives 800. Earlier experiments gave theta_2/theta_1 = 0.6 and theta_3/theta_2 = 0.7. What is theta_4/theta_1?
A. 0.75
B. 0.42
C. 0.32
D. 0.56

*Answer:* C. 0.32. Under a 50/50 swap both slots see the same document mix, so theta_4/theta_3 = 600/800 = 0.75. Chain the ratios: 0.6 x 0.7 x 0.75 = 0.315, about 0.32.

## Lesson 8: Pairwise, two-tower and doubly robust debiasing

So far every method reweighted single clicks. Three further designs follow: a pairwise version that plugs into LambdaMART, the two-tower model that learns position bias as a separate network, and doubly robust estimation, which leans on a relevance model to tame IPS variance. All three run on the same toy: five documents, $\theta_k = 1/k$, and (where noted) a fresh two-ranker log of 5,000 sessions each for A, B, C, D, E and D, E, A, B, C.

**Unbiased LambdaMART** (Hu, Wang, Peng and Li, WWW 2019). LambdaMART learns from pairs: a clicked result $i$ against an unclicked result $j$. Pairwise debiasing assumes the click probability at position $i$ is a ratio $t^+_i$ times the relevance probability, and the non-click probability at position $j$ is a ratio $t^-_j$ times the irrelevance probability. Dividing each pair's loss by $t^+_i t^-_j$ then gives an unbiased pairwise risk. $t^+$ plays the role of a propensity at click positions; $t^-$ says how weak a non-click is as evidence of irrelevance at that position.

$$
\tilde{\lambda}_{ij} = \frac{\lambda_{ij}}{t^+_i\, t^-_j}, \qquad t^+_i = \left(\frac{\sum_q \sum_{j} L_{ij} / t^-_j}{\sum_q \sum_{k} L_{1k} / t^-_k}\right)^{\frac{1}{p+1}}
$$
*The adjusted lambda gradient, and the closed-form update for t-plus given a fixed ranker (t-minus is symmetric). L_ij is the pair's loss, p is the strength of the L_p regularizer, and position 1 is fixed to 1.*

Training alternates: compute adjusted lambdas with the current $t^+, t^-$, fit the next boosted tree, then re-estimate $t^+, t^-$ in closed form. The paper implemented this by modifying LightGBM's LambdaMART, at the same time complexity; library switches for it are covered in the learning-to-rank course. On our two-ranker log, with the ranker fixed to the true relevances, the loss set to RankNet's (the lambda's NDCG factor set to 1 to keep the arithmetic short), RankNet's score scale $\sigma = 2$ (not the DBN satisfaction of lesson 2) and $p = 0$, the estimates come out as below.

**Animation: Pairwise debiasing estimates on the toy log**
1. True propensity ratios theta_k / theta_1: 1, 0.5, 0.333, 0.25, 0.2.
2. Estimated t-plus: 1, 0.557, 0.234, 0.278, 0.172. Roughly falling with rank like theta (rank 4 even beats rank 3), and noisy: the closed form only sees pair losses, not examination.
3. Estimated t-minus: 1, 1.659, 1.361, 2.09, 1.687. Above 1 below the top: a non-click there is weaker evidence of irrelevance, so those pairs are damped.

**Predict:** Two pairs from the ranker-1 log, scores 0.7 for D and 0.3 for A. Pair 1: D clicked at rank 4, A unclicked at rank 1. Pair 2: A clicked at rank 1, D unclicked at rank 4. Which pushes harder before and after debiasing?

*Answer:* Before: pair 2, with $|\lambda| = 2/(1 + e^{2(0.3 - 0.7)}) = 1.38$, against 0.62 for pair 1, because the ranker already prefers D and pair 2 contradicts it. After: pair 1 becomes $0.62/(t^+_4 t^-_1) = 0.62/0.278 = 2.23$ and pair 2 becomes $1.38/(t^+_1 t^-_4) = 1.38/2.09 = 0.66$. A rare click at rank 4 now outweighs a click at rank 1 over a result few users saw.

**Two-tower additive models.** Zhang et al. (KDD 2023) describe the setup popular in industrial ranking: a relevance tower $f$ reads ordinary query-document features, a bias (observation) tower $g$ reads bias features such as position and device, and during training their logits are added, $P(\text{click}) = \operatorname{sigmoid}(f + g)$. At serving only $f$ is used, because a candidate has no logged position yet. Hager et al. cite PAL (Guo et al., RecSys 2019) and YouTube's ranking system (Zhao et al., RecSys 2019) among industry examples; the latter paper's abstract says it mitigated selection biases by adopting a Wide and Deep framework (a wide linear model trained jointly with a deep network). A product form $P(\text{click}) = \operatorname{sigmoid}(g_k) \cdot \operatorname{sigmoid}(f_d)$ is exactly the PBM.

**Animation: What the relevance tower learns**
1. Truth: D, E, B, A, C.
2. Product-form towers fitted by maximum likelihood on the two-ranker log: relevance 0.304, 0.465, 0.194, 0.703, 0.563 and position ratios 0.491, 0.317, 0.25, 0.193 (truth 0.5, 0.333, 0.25, 0.2).
3. Additive-logit towers on a log from ranker 1 alone, started at zero: rank and document always coincide, so gradient descent splits each logit evenly. The relevance tower ranks A, B, D, E, C: it kept half the position bias.

On the two-ranker log the additive-logit form also ranks D, E, B, A, C, but its position logits (0, $-1.40$, $-1.53$, $-2.33$, $-2.43$ relative to rank 1) are not $\log\theta_k$ ($-0.69$, $-1.10$, $-1.39$, $-1.61$): a sigmoid of a sum is not a product, so this is a different, approximate click model.

The one-ranker case is Zhang et al.'s **confounding** warning in its extreme form. The logged position was chosen by the previous ranker, which knew something about relevance, so position and relevance features are correlated and the bias tower can absorb relevance. If the old ranker were perfect, the bias tower could explain every click and leave the relevance tower useless. They propose adversarial training and **observation dropout** (dropout on the bias tower's output) to limit this.

> **key:** Train with both towers, serve with the relevance tower only. The bias tower exists to soak up the click variation caused by where a result was shown; at serving time no position exists yet, and ranking by a score that includes position would just reward the old order.

**Doubly robust (DR) estimation** (Oosterhuis, ACM TOIS 2023). A **direct method** (DM) predicts relevance $\hat{R}_d$ with a regression model and uses it as is; it is biased whenever the regression is wrong. DR starts from that prediction and adds an IPS estimate of its error, so, provided the position-bias parameters are right, it is unbiased for an item if *either* the logging policy is known and clipping has no effect on it *or* its regression estimate is right. Without trust bias the per-document estimate is:

$$
\hat{\mu}_d = \hat{R}_d + \frac{1}{n\,\hat{\rho}_d}\sum_{i=1}^{n}\big(c_i - \theta_{k_i}\hat{R}_d\big), \qquad \hat{\rho}_d = \max(\theta_k, \tau)
$$
*The regression baseline plus inverse-propensity-weighted residuals: each observed click minus the click probability the regression predicts at that rank. Oosterhuis's general form also subtracts the trust-bias offset beta and uses the affine slope alpha.*

**Predict:** Our logging ranker is deterministic and nothing is clipped, so $\hat{\rho}_d = \theta_k$. Compare the DR estimate with plain IPS.

*Answer:* They are identical: $\hat{R}_d + (\bar{c} - \theta_k \hat{R}_d)/\theta_k = \bar{c}/\theta_k$, whatever the regression says. DR helps where IPS needs a crutch: when clipping is on, and (in Oosterhuis's experiments) when a stochastic logging policy rarely or never shows some documents, where DR falls back on the regression.

So rerun lesson 5's clipping experiment ($\theta_k = 1/k^2$, 4,000 logs of 500 sessions, $\tau = 0.1$) with an imperfect regression model, $\hat{R}$ = 0.35, 0.40, 0.25, 0.60, 0.45, each off by 0.05 to 0.10. Clipped DR's expected value is $\hat{R}_d + (\theta_k/\tau)(\gamma_d - \hat{R}_d)$, so the clipping bias shrinks from $\gamma_d(1 - \theta_k/\tau)$ to $(\hat{R}_d - \gamma_d)(1 - \theta_k/\tau)$. D's mean moves from 0.438 (clipped IPS) to 0.663, with the same SD 0.092, and D comes out first in 93 percent of logs instead of 45 percent (this rerun is a fresh random draw, so its IPS numbers differ slightly from lesson 5's, for example 45 versus 44 percent).

**Animation: Error (RMSE) of each estimate across 4,000 logs**
1. IPS, no clipping: unbiased but noisy at the bottom; RMSE 0.147 for D and 0.164 for E.
2. IPS clipped at tau = 0.1: lower variance, but the bias pushes D's RMSE to 0.277 and E's to 0.336.
3. DR clipped at tau = 0.1 with the imperfect regression: 0.099 for D and 0.089 for E. Same variance as clipped IPS, most of the bias gone. Ranks 1 to 3 are unclipped and identical in all three.

> **warn:** DR is not free of assumptions. It still needs the position-bias parameters right, and its variance only beats IPS when the regression is reasonable: Oosterhuis proves that variance cannot exceed IPS's if every estimate lies between 0 and twice the true relevance.

**Quiz:** A two-tower click model is trained with a relevance tower and a position tower. Why is the position tower dropped at serving time?
A. It overfits, so removing it acts as regularization
B. Candidates have no logged position at serving, and the relevance tower alone is the score with position effects factored out
C. Serving latency would double with two towers
D. The position tower only matters for users on mobile devices

*Answer:* B. Candidates have no logged position at serving, and the relevance tower alone is the score with position effects factored out. The bias tower's job is to explain the clicks caused by where a result was shown. At serving the result has not been placed yet, and its relevance tower output is what the factorization intended to be position-free. Keeping position in the score would favor whatever the old ranker put on top.

**Quiz:** Your position-bias estimates are accurate, but to cut variance you clip the propensities of ranks 8 to 10 at tau. Your regression model predicts the relevance of those documents accurately. Which estimator stays unbiased for them?
A. Doubly robust with the same clipping
B. Clipped IPS
C. The direct method with a regression that is off by 0.1
D. None of them: clipping always adds bias

*Answer:* A. Doubly robust with the same clipping. With accurate bias parameters, DR is unbiased for an item when clipping has no effect on it or its regression estimate is correct. Here the regression is correct, so its residuals average to 0 and clipping cannot bias it, while clipped IPS converges to gamma x theta / tau. If the position-bias estimates themselves were wrong, DR would be biased too.

## Lesson 9: Does it work? Evaluating unbiased learning to rank

Every method so far promised an unbiased ranker under stated assumptions. How would you know the result is actually better? Raw clicks on the old system are the biased signal you started from, so evaluation needs one of three things: labels you trust (from humans or a simulator), a counterfactual estimate from logs, or a live comparison. This lesson covers each and ends with what happened when the methods met a real search engine.

**The semi-synthetic protocol.** Joachims et al. (2017) and Ai et al. (2018) both used it on the Yahoo Learning to Rank Challenge set 1, a dataset with human relevance grades. Train a weak production ranker (a Ranking SVM on 1 percent of the labeled training data), use its rankings as the logged pages, simulate clicks from the true labels with a click model, train the debiased ranker on the clicks only, and score it with the human labels on held-out queries. Joachims et al. used $\theta_k = (1/k)^\eta$ with $\eta = 1$ and click noise $\epsilon^- = 0.1$, so about 33 percent of clicks were on irrelevant results.

**Animation: Semi-synthetic evaluation of unbiased learning to rank**
1. A weak production ranker is trained on a small slice of the labels and ranks every training query.
2. The simulator turns rankings plus hidden labels into clicks with a chosen click model, bias strength eta and noise.
3. The debiased learner sees only the clicks; the held-out human labels score it. ULTRA's ClickSimulationFeed input layer implements this loop.

We ran the protocol on a toy: 600 queries with 5 documents and 4 features each, true relevance $\operatorname{sigmoid}(w \cdot x - 0.5 + \text{noise})$, a weak production ranker with the wrong weights, 10 simulated PBM sessions ($\theta_k = 1/k$) per training query (4,000 sessions and 4,407 clicks over 400 queries), and linear rankers trained with the softmax loss of lesson 4. NDCG@5 is measured on 200 held-out queries with the true relevance as the gain.

**Animation: NDCG@5 on held-out queries (toy semi-synthetic run)**
1. The logging ranker scores 0.849. Training naively on its clicks already helps (0.944), because clicks still carry relevance.
2. IPS with the true propensities reaches 0.986, almost the 0.987 of the true weights. DLA, which estimates propensities itself, gets 0.977.

DLA's learned propensity ratios were 0.575, 0.468, 0.392, 0.401 against the true 0.5, 0.333, 0.25, 0.2: flatter than the truth, the conservative direction lesson 5 called tolerable. Note what the simulation assumes, though. The clicks were generated by the same PBM that IPS and DLA correct for, so the methods were tested on users who behave exactly as the methods assume. Zou et al. make this criticism of earlier benchmark datasets: their feedback was simulated with click behavior consistent with the proposed methods.

**Counterfactual and online evaluation.** Lesson 4's IPS metric already gives an offline estimate of a *new* ranker's quality from *old* logs, unbiased under the same conditions as training (and with the same variance problems when the new ranker moves results far from where they were logged). The online alternative is **interleaving**. In team-draft interleaving (Radlinski et al., 2008), two rankers act as team captains that take turns adding their highest-ranked remaining result to one shared list, with a coin flip deciding who picks first each round; clicks are credited to the team that contributed the result. In Chapelle, Joachims, Radlinski and Yue's large-scale study, interleaving preferences generally agreed with expert judgments and needed about 1 to 2 orders of magnitude less data than absolute click metrics.

**The reality check.** Zou et al. released Baidu-ULTR (NeurIPS 2022 datasets track): 1.2 billion search sessions sampled from Baidu's engine with real clicks and display features such as position, displayed height and abstract, plus 7,008 expert-annotated queries (397,572 query-document pairs). Hager, Deffayet, Renders, Zoeter and de Rijke (SIGIR 2024) revisited it with tuned baselines, including cross-encoders (BERT-style models that read the query and document together and output one relevance score). Standard ULTR methods robustly improved click prediction but did not consistently improve ranking on the expert annotations; the ranking loss and the input features mattered far more, and untuned BM25 ranked better than every click-trained model.

**Animation: Baidu-ULTR, cross-encoders trained from scratch (Hager et al.)**
1. DCG@10 on expert annotations (higher is better): 7.251, 7.456, 6.296, 8.478, 7.450, 7.802. The best click-trained model is the listwise loss with no debiasing at all, and untuned BM25 (9.54) still beats it.
2. The pointwise models also predict clicks, scored by negative log-likelihood (lower is better): naive 0.227, two-tower 0.218, IPS 0.222. Both debiased models predict clicks better than naive, yet IPS ranks worst.

Hager et al. weigh several explanations. Position bias is clearly present (four estimation methods agreed on it). Users may follow a richer model than the PBM; training covers only the top 10 results while the annotated set also samples candidates from the top 1,000; the production ranker that logged the data was already strong; and annotators may not judge relevance the way users do. They consider unidentifiability unlikely here, since the four bias estimates converged.

**Identifiability, formally.** Chen et al. (ICML 2024) make lesson 7's warning precise. Build an **identifiability graph**: one node per bias factor (here, per rank), and an edge between two ranks whenever the same query-document pair (more generally, the same feature vector) was logged at both. Relevance is recoverable up to a scale factor if and only if this graph is connected. For disconnected logs they propose *node intervention* (swap selected documents to create edges) and *node merging* (treat two bias factors as one).

**Animation: Identifiability graphs for lesson 7's two-ranker logs**
1. Rankers A, B, C, D, E and D, E, B, A, C. A and D link ranks 1 and 4; B, C and E link ranks 2, 3 and 5. Two components: the scale between them is unidentifiable, which is why EM's answer depended on its start.
2. Rankers A, B, C, D, E and D, E, A, B, C. Now A links ranks 1 and 3 and B links 2 and 4, so all five ranks form one component and EM converged close to the truth.

For experiments, the open-source [ULTRA toolbox](https://github.com/ULTR-Community/ULTRA) (an unbiased learning to rank algorithm toolbox) implements a naive click baseline, inverse propensity weighting (the IPS method of lesson 4), regression EM, DLA, pairwise debiasing (Unbiased LambdaMART) and online methods (which learn from live user interactions while serving), with input layers that simulate clicks on ranked lists. [PyClick](https://github.com/markovi/PyClick) implements classic click models such as PBM, cascade, UBM and DBN.

> **key:** Judge a debiasing method by ranking quality on labels you trust, not by how well it predicts clicks. Simulations flatter methods whose assumptions match the simulator, and on Baidu-ULTR better click prediction did not produce better rankings.

**Quiz:** On Baidu-ULTR a two-tower model had the best click negative log-likelihood. Why does that not show it ranks best?
A. Click likelihood rewards explaining clicks, which includes position and other biases; ranking quality is measured against expert relevance, and the two diverged
B. Negative log-likelihood is only defined for listwise models
C. Lower negative log-likelihood means worse click prediction
D. The expert annotations were simulated from the same click model

*Answer:* A. Click likelihood rewards explaining clicks, which includes position and other biases; ranking quality is measured against expert relevance, and the two diverged. A click model can fit clicks better by modeling position, presentation or user habits without ordering documents the way annotators judge them. Hager et al. found every click-trained model was beaten by untuned BM25 on the expert labels.

**Quiz:** A log contains two rankers: A, B, C, D and B, A, D, C (four ranks). Is the identifiability graph connected?
A. Yes: A and B link ranks 1 and 2, and C and D link ranks 3 and 4
B. Yes, because every document appears at two ranks
C. No: ranks 1 and 2 never share a document with ranks 3 and 4, so the graph has two components
D. It cannot be decided without the click counts

*Answer:* C. No: ranks 1 and 2 never share a document with ranks 3 and 4, so the graph has two components. The edges are 1 to 2 (from A and from B) and 3 to 4 (from C and from D). Nothing connects {1, 2} with {3, 4}, so the relative scale of the two groups' propensities, and with it the cross-group relevance order, is not identifiable.

## Sources

- [Joachims, Swaminathan, Schnabel: Unbiased Learning-to-Rank with Biased Feedback (WSDM 2017)](https://arxiv.org/abs/1608.04468)
- [Chuklin, Markov, de Rijke: Click Models for Web Search (book, authors' site)](https://clickmodels.weebly.com/)
- [Wang et al.: Position Bias Estimation for Unbiased Learning to Rank in Personal Search (WSDM 2018)](https://research.google/pubs/position-bias-estimation-for-unbiased-learning-to-rank-in-personal-search/)
- [Wang et al.: Learning to Rank with Selection Bias in Personal Search (SIGIR 2016)](https://research.google/pubs/learning-to-rank-with-selection-bias-in-personal-search/)
- [Agarwal et al.: Estimating Position Bias without Intrusive Interventions (WSDM 2019)](https://arxiv.org/abs/1812.05161)
- [Ai et al.: Unbiased Learning to Rank with Unbiased Propensity Estimation (SIGIR 2018)](https://arxiv.org/abs/1804.05938)
- [ULTRA: Unbiased Learning to Rank Algorithms toolbox](https://github.com/ULTR-Community/ULTRA)
- [PyClick: click models for web search (Markov)](https://github.com/markovi/PyClick)
- [Agarwal, Wang, Li, Bendersky, Najork: Addressing Trust Bias for Unbiased Learning-to-Rank (WWW 2019)](https://research.google/pubs/addressing-trust-bias-for-unbiased-learning-to-rank/)
- [Vardasbi, Oosterhuis, de Rijke: When Inverse Propensity Scoring does not Work: Affine Corrections for Unbiased Learning to Rank (CIKM 2020)](https://arxiv.org/abs/2008.10242)
- [Oosterhuis, de Rijke: Policy-Aware Unbiased Learning to Rank for Top-k Rankings (SIGIR 2020)](https://arxiv.org/abs/2005.09035)
- [Hu, Wang, Peng, Li: Unbiased LambdaMART: An Unbiased Pairwise Learning-to-Rank Algorithm (WWW 2019)](https://arxiv.org/abs/1809.05818)
- [Zhang et al.: Towards Disentangling Relevance and Bias in Unbiased Learning to Rank (KDD 2023)](https://arxiv.org/abs/2212.13937)
- [Zhao et al.: Recommending What Video to Watch Next: A Multitask Ranking System (RecSys 2019)](https://research.google/pubs/recommending-what-video-to-watch-next-a-multitask-ranking-system/)
- [Oosterhuis: Doubly-Robust Estimation for Correcting Position-Bias in Click Feedback for Unbiased Learning to Rank (TOIS 2023)](https://arxiv.org/abs/2203.17118)
- [Zou et al.: A Large Scale Search Dataset for Unbiased Learning to Rank (Baidu-ULTR, NeurIPS 2022)](https://arxiv.org/abs/2207.03051)
- [Hager et al.: Unbiased Learning to Rank Meets Reality: Lessons from Baidu's Large-Scale Search Dataset (SIGIR 2024)](https://arxiv.org/abs/2404.02543)
- [Chen et al.: Identifiability Matters: Revealing the Hidden Recoverable Condition in Unbiased Learning to Rank (ICML 2024)](https://arxiv.org/abs/2309.15560)
- [Chapelle, Joachims, Radlinski, Yue: Large-Scale Validation and Analysis of Interleaved Search Evaluation (TOIS 2012)](https://www.cs.cornell.edu/people/tj/publications/chapelle_etal_12a.pdf)
