# Avoiding overfitting to a public query set

Why the best score on a reused query set is inflated, and how query splits, sized and sealed test sets, bootstrap CIs, corrections, label upkeep and contamination checks keep search evals honest.

Search and retrieval · Core · 9 lessons · about 128 minutes · https://devdump.katkode.com/courses/eval-overfitting

Why it matters: Overfitting to a query set is the ML overfitting problem in eval form.

Prerequisites: [Ranking metrics: precision@k, recall@k, NDCG, MRR](https://devdump.katkode.com/courses/ranking-metrics.md), [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Explain why the best of N systems on a fixed query set scores too high, and estimate the inflation from N and n
- Explain adaptive overfitting, the boosting attack and how the Ladder and Thresholdout limit leakage
- Design query-level train, dev and sealed test splits that rotate on a schedule
- Compute a paired bootstrap CI over queries and size a query set from an effect size, s_d and power
- Apply Bonferroni or Holm to a decision family and Benjamini-Hochberg to dev screening
- Explain how sparse labels, pool bias and benchmark choice make a public set stop measuring progress
- Recognize contamination paths in search and LLM evals and choose a defense
- Build an eval harness that clusters queries, budgets and logs sealed reads, and checks for overlap

## Lesson 1: The winner's curse: why the best public score is too high

You have a search system and a **public query set**: 50 queries with relevance labels that everyone on the team can score against. You try a new prompt, a new BM25 weight (BM25 is the classic keyword-matching relevance score), a new reranker threshold, and keep whatever scores best. Months later the shipped system does worse on real traffic than the public number promised.

This course explains why that happens and how to stop it. The short version: picking the maximum of many noisy scores is itself a form of fitting, and the query set is the training data for that fit.

Recall from the overfitting lesson: a model overfits when it learns noise in its training data that does not repeat on new data. Here the "model" is your choice of system, and the "training data" is the public query set. Each query's score depends partly on how good the system really is and partly on luck: which queries happen to be in the set and how this particular system's quirks line up with them.

To see the effect with nothing else going on, we built a toy (simplified on purpose). Every system scores a query with nDCG@10 (normalized discounted cumulative gain over the top 10 results, from the ranking metrics course; 1 means a perfect ordering) drawn as

- a shared query difficulty (standard deviation 0.15, the same for every system), plus
- a system-specific wobble (standard deviation 0.15, different per system and per query),

added to 0.40 and clipped to [0, 1]. Every system has **exactly the same true quality**: an expected nDCG@10 of 0.402 (estimated from 2 million draws). Any system that looks better is lucky; real per-query nDCG@10 is lumpier than this toy, often with many exact zeros, so lesson 5 estimates the spread from your own runs.

**Predict:** You evaluate 100 such systems on the 50 public queries and pick the best one. Then you score that winner on 50 fresh queries it has never seen. What do you expect for the winner's public score and its fresh score?

*Answer:* Averaged over 1,000 repeats of the experiment, the winner of 100 scores **0.455** on the public set and **0.402** on fresh queries. The public number is inflated by 0.053 nDCG, about 13 percent relative, and the whole gain is luck. On the fresh set the winner is exactly as good as every other system, because they were all identical.

**Animation: One run: 200 identical systems, the top 5 on the public set**
1. Ground truth. All 200 systems have the same expected nDCG@10 of 0.402. Nothing distinguishes them except noise.
2. Scores on the 50 public queries. The top five range from 0.444 down to 0.426 while the median of all 200 is 0.391. System 34 looks like a clear win.
3. The same five on 50 fresh queries: 0.398, 0.378, 0.423, 0.414, 0.379. The public ranking does not carry over and the winner falls back to the pack.

Notice that this particular public set was a bit hard (the median system scored 0.391, below the true 0.402). The absolute level of a query set moves every system together. What matters for selection is the **spread between systems** on the same queries, and that spread is pure noise here.

**Animation: Best of N systems, averaged over 1,000 repeats**
1. Public score of the best of N systems. Trying more systems pushes the winner's public score up: 0.403, 0.427, 0.440, 0.455, 0.465.
2. Fresh score of the same winners: 0.402, 0.401, 0.401, 0.402, 0.403. The more you search, the bigger the gap, while the real quality never moves.

Why does the gap grow with N? Each system's public mean is the true mean plus noise with some standard deviation $\sigma$. The best of N noisy numbers is the true mean plus the **maximum** of N noise draws, and the expected maximum grows with N. For Gaussian noise there is a clean upper bound.

Where $\sigma$ comes from: a system's public score is the mean of its n per-query scores. The shared query difficulty is the same for every system, so it moves them all together and cannot change who wins. What separates systems is the per-query wobble, whose spread between systems on the same query we call s. Averaging n independent wobbles shrinks their standard deviation by a factor of $\sqrt{n}$, so $\sigma \approx s/\sqrt{n}$. In the toy, s is 0.146 (the wobble's 0.15, trimmed slightly by clipping) and n is 50, so $\sigma$ is 0.146 divided by 7.07, about 0.021.

$$
\mathbb{E}\Big[\max_{1 \le k \le N} \hat{\mu}_k\Big] - \mu \;\le\; \sigma\sqrt{2\ln N}, \qquad \sigma \approx \frac{s}{\sqrt{n}}
$$
*In words: the winner's expected public score exceeds the true mean by at most sigma times the square root of 2 ln N, and sigma, the noise in one system's mean, is about s over the square root of n.*

Where $\sqrt{2 \ln N}$ comes from: for zero-mean Gaussian noise X with standard deviation $\sigma$, the average of $e^{tX}$ is exactly $e^{t^2\sigma^2/2}$ for every positive t (completing the square inside the Gaussian integral gives this; it is the Gaussian's moment generating function). Because exp is convex, e to the power t times the expected maximum is at most the average of e to the power t times the maximum (Jensen's inequality), and that is at most the sum over all N systems, $N e^{t^2\sigma^2/2}$. Taking logs and dividing by t bounds the expected maximum by $\ln N / t + t\sigma^2/2$, and the best choice, $t = \sqrt{2\ln N}/\sigma$, makes that $\sigma\sqrt{2\ln N}$. No step assumes the systems are independent. At N equals 100, $\sqrt{2 \ln 100}$ is about 3.03, times 0.021 gives about 0.063.

**Animation: How much inflation to expect from picking the best of N**
1. With 50 queries the bound gives 0.063 at N = 100 and 0.073 at N = 500. The simulated inflation (dots, 50 queries) sits just under it: 0.053 and 0.063.
2. Ten times more queries shrinks the bound by sqrt(10): about 0.020 at N = 100. In the simulation, the best of 100 on 500 queries is inflated by 0.017. (The dots stay at their 50-query values.)
3. A noisier metric or a more diverse query set (larger s) inflates the winner more for the same N and n. A binary per-query metric such as precision@1 can be noisier still.

The curse also hides real gains. In the same toy we planted one system that is **truly better by +0.03** among 199 identical ones. With 50 queries it came out on top in only 11.8 percent of 1,000 runs; with 500 queries it won 94 percent of 300 runs. A small query set is noisy enough that the selection step mostly picks luck. That is a question of **power**, the chance that a comparison detects a gain that is really there. Lesson 5 turns it into a calculation: from the gain you need to see, to the number of queries you need.

This is what biased upward means: averaged over many repeats, the winner's public score sits above its true quality. An unbiased estimate would average out to the true value, as the score of a system picked at random does.

> **key:** The maximum of many noisy scores is biased upward. Selecting a system on a query set uses up that set: its score for the winner is no longer an unbiased estimate. The bias grows with the number of systems tried (roughly like sqrt(ln N)) and shrinks with more queries (like 1/sqrt(n)).

> **warn:** Misconception: "we never trained on the test queries, so the number is clean." Choosing among variants by their test score is training with a very small model: one decision per comparison. A hundred prompt tweaks checked against the same 50 queries is a hundred-way fit.

**Quiz:** A teammate tried 40 reranker configurations on a 50-query public set and reports the best one improved nDCG@10 by +0.035 over the baseline. What is the most defensible next step?
A. Ship it, since +0.035 is larger than typical noise on 50 queries
B. Re-run the same 40 configurations on the same 50 queries with a different random seed to confirm
C. Score only the chosen configuration (and the baseline) once on a fresh query set that played no part in the choice
D. Report the average of all 40 configurations instead of the best one

*Answer:* C. Score only the chosen configuration (and the baseline) once on a fresh query set that played no part in the choice. The +0.035 is a maximum over 40 noisy comparisons, so it is biased upward. In our toy, the best of 20 identical systems already gains about +0.038 on 50 queries from luck alone. Re-running on the same queries cannot remove that selection bias, and averaging all 40 answers a different question. A single evaluation on untouched queries gives an unbiased estimate of its quality, which may well show the gain was luck.

**Quiz:** In the toy, what happens to the expected inflation of the best-of-100 winner if you keep N = 100 but grow the public set from 50 to 200 queries?
A. It roughly halves, because the noise in each system's mean scales like 1/sqrt(n)
B. It drops to about a quarter, because inflation scales like 1/n
C. It stays the same, because the number of systems is unchanged
D. It grows, because more queries give more chances to get lucky

*Answer:* A. It roughly halves, because the noise in each system's mean scales like 1/sqrt(n). Each system's mean has noise of about s/sqrt(n). Four times as many queries halves that standard deviation, and the expected maximum of 100 draws halves with it. Selection bias shrinks with more queries but never vanishes while you keep selecting.

## Lesson 2: Adaptive overfitting: how score feedback leaks the test set

Lesson 1 picked the best of a fixed pool. Real work is worse: you look at the score, then design the next system **because of** that score. Roelofs et al. call this **adaptive overfitting**: overfitting caused by reusing a test set, where each new model depends on what earlier test scores revealed.

Recht et al. split the drop you see when moving from an old test set $S$ to a new one $S'$ into three parts. $L$ is the loss of the chosen model, $D$ the distribution behind $S$, and $D'$ the distribution behind the new set. $L_S$ is the loss measured on the finite set S, while $L_D$ is the expected loss over the whole distribution D, the population S was sampled from. The trick is to add and subtract $L_D$ and $L_{D'}$: the observed difference $L_S - L_{S'}$ then equals exactly the sum of three differences, each with its own cause.

$$
L_S - L_{S'} = \underbrace{(L_S - L_D)}_{\text{adaptivity gap}} + \underbrace{(L_D - L_{D'})}_{\text{distribution gap}} + \underbrace{(L_{D'} - L_{S'})}_{\text{generalization gap}}
$$
*The adaptivity gap is what tuning on S bought you that the population does not give back. The distribution gap is a real shift between old and new data. The generalization gap is ordinary sampling noise on S'.*

How far can feedback alone go? Blum and Hardt describe a **boosting attack** on a leaderboard that reports exact scores. The name comes from boosting in machine learning, which combines many weak predictors, each only slightly better than chance, into a strong one by a weighted majority vote. In our search version, each of the 50 public queries has two candidate documents and the metric is precision@1: did the system put the relevant one first? An attacker who knows nothing submits random choices:

1. Submit k random rankings and read each public score.
2. Keep the ones that scored at least 0.5.
3. Per query, take the majority choice among the kept rankings and submit that.

**Predict:** The attacker never sees a single label. With k = 300 submissions, what public precision@1 does the majority vote reach on the 50 public queries, and what does it score on 50 fresh queries?

*Answer:* Averaged over 400 simulated runs: **0.907** on the public queries and **0.498** on fresh ones, which is coin flipping. Each kept ranking agrees with the hidden labels slightly more than chance, and the majority vote stacks those small biases. Score feedback alone lifted public precision@1 by about 0.4 on exactly those 50 queries and nothing else.

**Animation: Boosting attack on a 50-query leaderboard (400 runs each)**
1. Exact scores revealed. The public precision@1 of the majority vote climbs with the number of submissions: 0.595, 0.660, 0.769, 0.907, 0.991.
2. The same final rankings on 50 fresh queries: 0.500, 0.499, 0.502, 0.498, 0.496. True quality is exactly chance, as it must be.
3. Same attack against the Ladder, a leaderboard that shows a new score only when it clearly beats the best so far (details next). Few submissions ever count as improvements (about 2.5 on average at k = 1000), so the vote reaches only 0.547 to 0.621.

The **Ladder** (Blum and Hardt, at ICML 2015, the International Conference on Machine Learning) changes what the leaderboard reveals. It only reports a new score when a submission beats the best so far by a margin; otherwise it repeats the old best. The parameter-free version picks the margin with a paired test: the standard deviation $s$ of the per-example difference between the new submission and the current best, divided by $\sqrt{n}$. Released scores are rounded to a multiple of $1/n$. Below we write it for a higher-is-better metric (the paper uses losses) and run it on five submissions of the toy nDCG systems.

**Animation: Parameter-free Ladder on five submissions (n = 50 queries)**
1. Submission 1 (true quality 0.402) scores 0.424. Nothing beats minus infinity, so it is accepted and shown rounded to 0.42.
2. Submission 2 is another null tweak at 0.420. The margin s/sqrt(n) = 0.200/7.07 = 0.028 puts the bar at 0.448, so the leaderboard repeats 0.42 and reveals nothing new.
3. Submission 3 is truly better by +0.03 and scores 0.458, above the bar of 0.450. It becomes the new best and 0.46 is shown.
4. Submission 4, a null tweak, scores 0.399 against a bar of 0.492. Rejected: the team learns only that it did not clearly beat 0.46.
5. Submission 5 is truly better by +0.06 and scores 0.544, above 0.488. Accepted and shown as 0.54. Real gains still get through; small noisy wiggles do not.

Blum and Hardt measure **leaderboard error**: the largest gap, at any point in the competition, between the best score the leaderboard shows and the true quality of the best submission so far. They prove the Ladder's leaderboard error is at most on the order of $(\log(k)/n)^{1/3}$ for $k$ adaptively chosen submissions, while a leaderboard that releases precise scores can be driven to error on the order of $\sqrt{k/n}$ by the boosting attack. The Ladder's bound grows only with the logarithm of k, so extra submissions buy an attacker little, while with exact scores the error an attacker can force grows with the square root of k. On Kaggle, the online platform that hosts machine learning competitions, the mitigation at the time was mainly to limit the rate of resubmission and the precision of released scores, and rank the final standings on a separate **private** split that is never shown during the competition.

Why a cube root and a logarithm? The Ladder releases a value only when it improves by a margin, and rounds it to a grid of step $\eta$. Scores live in [0, 1], so at most about $1/\eta$ releases can ever happen, each taking one of about $1/\eta$ values. Every history the leaderboard can show therefore fits in about $(1/\eta)\log(k/\eta)$ bits, so however cleverly the analyst adapts, there are only that many distinct histories and hence distinct submissions. Hoeffding's inequality (the mean of n bounded independent scores rarely strays far from its expectation) bounds the error of each fixed submission; a union bound (the chance that any of several events happens is at most the sum of their chances) over all of them costs only the log of their number, and balancing that against the rounding error $\eta$ gives the cube root. With exact scores every submission can reveal something new, nothing compresses, and the boosting attack works.

How much does adaptive overfitting hurt in practice? The evidence is reassuring for large test sets:

- Recht et al. built new test sets for CIFAR-10 (60,000 tiny 32 by 32 pixel photos in 10 classes, 10,000 of them the test set) and ImageNet (the 1,000-class image benchmark whose 50,000-image validation set serves as its test set). Accuracy fell 3 to 15 percent on CIFAR-10 and 11 to 14 percent on ImageNet, but models that were better on the old set were even better on the new one (no diminishing returns). They attribute the drop to slightly harder images, a distribution gap, not to adaptivity.
- Roelofs et al. compared public and private leaderboards in 120 Kaggle competitions and found little evidence of substantial overfitting; effects among top submissions were typically under 1 percent accuracy. The outliers had pathologies such as non-i.i.d. splits (train and test rows that are not independent draws from the same distribution) or effectively small test sets.

> **warn:** Do not read those results as "test reuse is safe." ImageNet's test set has tens of thousands of images and Kaggle private splits often thousands of rows. Search teams often tune against 50 to 200 queries with free-form changes (prompts, thresholds, filters). That is exactly the small-n, many-k regime where the toy overfits.

**Quiz:** A leaderboard shows exact scores to five decimals, allows 10 submissions a day, and has a 60-query public set. Which change most directly limits how much label information each submission leaks?
A. Raise the daily cap to 50 so teams stop hoarding submissions
B. Show a new score only when a submission beats the current best by a significance margin, otherwise repeat the old best
C. Switch the metric from nDCG@10 to MRR
D. Publish the per-query scores so teams can debug faster

*Answer:* B. Show a new score only when a submission beats the current best by a significance margin, otherwise repeat the old best. That is the Ladder idea. Most submissions then reveal nothing beyond "not a clear improvement", which caps what an adaptive analyst can learn about the hidden labels. More submissions or per-query scores leak more, and changing the metric does not change the leakage.

**Quiz:** Recht et al. saw an 11 to 14 percent ImageNet accuracy drop on a new test set, yet concluded adaptive overfitting was not the main cause. Which observation supports that?
A. The drop was the same for every model
B. The new test set was smaller than the original
C. Gains on the original test set translated into larger gains on the new one, with no diminishing returns for the most-tuned models
D. Models trained longer dropped the most

*Answer:* C. Gains on the original test set translated into larger gains on the new one, with no diminishing returns for the most-tuned models. If years of tuning had fit the old test set, the most-tuned recent models would gain little on new data. Instead accuracy on the new set followed a line with slope above 1 against the old accuracy. The authors attribute the gap mainly to the new images being slightly harder, a distribution gap.

## Lesson 3: Split by query and keep a rotating sealed test set

A search system generalizes to **new queries**, so the query is the unit you hold out. Relevance labels usually come as (query, document, grade) rows. If you shuffle rows into train and test, the same query lands on both sides: the system can memorize what was relevant for that query during training and get credit for it at test time.

**Animation: 24 judged pairs from 8 queries: split by pair vs by query**
1. Eight queries, three judged documents each. We want a 75/25 split: 18 pairs for training, 6 for testing.
2. Random split by pair (one fixed seed). The 6 test pairs (red) come from q1, q3, q4, q6 and q7, and every one of those queries also has pairs in training.
3. Over 100,000 random pair splits, 96 percent of test pairs have their query in training. Split by query instead: all of q4 and q7 go to test (green) and no test query was ever seen.

Splitting by query is necessary but not sufficient. Logs contain near-duplicates ("reset router" and "how to reset my router"), so group them into clusters first and split by **cluster**: normalize each query (lowercase, strip punctuation, sort the words), then merge pairs whose text or embedding similarity passes a cutoff you check by reading sampled pairs near it. The last lesson builds this and shows what a bad cutoff does. The clusters go into three sets: train, to fit any learned parts; dev (short for development set, the validation split from the overfitting course), to tune and compare variants as often as you like; and a sealed test set, read only for final decisions. Also split by time when you can: train and tune on older queries, test on newer ones, so tomorrow's traffic is what you measure.

**Animation: Where each query set sits and who may look at it**
1. Queries come from logs, are clustered so paraphrases stay together, then split by cluster.
2. The team iterates against dev as often as it likes. Dev scores will be optimistic for the final choice, and that is expected.
3. The sealed test set is read rarely, for a pre-declared comparison, with every read logged. Each read spends some of its trustworthiness.

Fuhr (in SIGIR Forum 2017, the periodical of SIGIR, the Association for Computing Machinery's Special Interest Group on Information Retrieval) adds two warnings from IR practice. Any tuning set must be disjoint from the test set, and comparing against "the best published run" on a test collection (documents, queries and their relevance judgments) is itself a tuning step. Fuhr also notes a single holdout split can be unreliable: in a reproducibility study the paper cites, performance on the two halves of a collection differed by 20 percent, so cross-validation over query folds is a sensible minimum when data is scarce. If the folds are also used to choose among variants, the winner's averaged score is a best of N again; nested cross-validation, an inner loop for tuning inside each outer test fold, keeps the outer estimate honest. That means splitting the queries into k groups and holding out each group in turn: the variant is chosen by a second cross-validation inside the remaining groups only, scored once on the held-out group, and the k scores are averaged, so the held-out group never influences the choice.

MS MARCO (Microsoft MAchine Reading COmprehension) is a large public dataset of real Bing search queries, each paired with the passage or document that human annotators marked as answering it, usually just one per query. It runs public leaderboards for passage ranking and document ranking. TREC, the Text REtrieval Conference, is the yearly evaluation campaign run by the US National Institute of Standards and Technology, whose assessors judge many documents per query on a graded scale.

Shared leaderboards face the same problem at community scale. The MS MARCO organizers (Craswell, Mitra, Yilmaz, Campos and Lin, SIGIR 2021) describe their defenses:

- each group may submit at most two runs per month, and at most one that differs only by small changes such as hyperparameters or seeds;
- every submission is public, so p-hacking patterns (trying many variants or analyses and reporting only those that come out significant) are visible;
- each run also ranks extra hidden queries that never count on the public board. For the document leaderboard they used 45 TREC 2020 queries as a **private leaderboard**.

Their private-leaderboard check is a good template. The top public run, measured on 5,793 public queries, was ranked fourth in expectation on the 45 private queries (MRR with MS MARCO's sparse labels) and fifth or sixth with TREC's deeper graded labels. With only 45 queries the private ranks are spread out, so this is a warning sign to investigate rather than proof of overfitting. They call TREC's single-shot submission on fresh queries each year the gold standard for avoiding reuse, and a freely reused test collection the worst case.

**Animation: A rotating sealed test set (one possible schedule)**
1. Quarter 1: set A is open for tuning, set B is sealed, and set C is being sampled from recent logs and labeled.
2. Quarter 2: B has been read for one release decision, so it is opened for tuning. C becomes the sealed test set and D starts labeling.
3. Each quarter the cycle repeats. Every sealed set is read for a few decisions only, then retired to dev, so no test score is the product of months of peeking. Fresh sets also track drift in real traffic.

If you cannot afford fresh labels often, you can make one holdout last longer. **Thresholdout** (Dwork, Feldman, Hardt, Pitassi, Reingold and Roth; Science 2015) answers each query with the *training* score unless training and holdout disagree by more than a noisy threshold $T$; only then does it reveal the holdout score plus noise, and it spends one unit of a budget $B$. Most answers therefore leak almost nothing about the holdout. In their synthetic test (10,000 points, 10,000 random features, no real signal), reusing a plain holdout for feature selection reported over 63 percent accuracy where 50 percent is the truth; Thresholdout reported values near the truth.

**Animation: Thresholdout answering five analyst queries (budget 2)**
1. Setup as in Dwork et al.'s Figure 1, with T = 0.04 from their experiment and noise rate sigma = 0.01 (lap(b) draws Laplace noise of scale b, so the draws use scales 0.02, 0.04 and 0.01). The noisy threshold starts at 0.0416.
2. Query 1: training 0.62, holdout 0.60. The gap 0.02 is under the bar 0.0416 - 0.0150 = 0.0266, so the answer is the training score 0.62. The holdout reveals only that it agrees.
3. Query 2: training 0.70, holdout 0.61, gap 0.09 over the bar 0.0294. This hypothesis overfits training, so Thresholdout returns 0.61 plus noise, 0.607, and spends one unit of budget.
4. Query 3: training 0.66, holdout 0.64. The fresh threshold plus noise puts the bar at 0.126, far above the 0.02 gap, so the training score 0.66 comes back.
5. Query 4: training 0.78, holdout 0.60, gap 0.18 over the bar 0.1308. A noisy holdout value, 0.596, is released and the budget reaches 0.
6. Query 5 (training 0.72, holdout 0.70) gets no answer at all: the budget is spent and the holdout must be replaced, like the rotating sealed set above.

Why this limits leakage. When training and holdout agree, the answer is the training score, which the analyst could compute anyway, so the holdout gives away at most the single fact that the gap was small. Holdout values come out only for hypotheses that overfit training, each one costs budget, and each carries noise. That noise is the link to differential privacy (a guarantee that changing one data point barely changes an algorithm's output distribution) that Dwork et al. use: Thresholdout is the sparse vector algorithm plus the Laplace mechanism (adding noise from the Laplace distribution, a sharp symmetric peak whose spread is its scale b), so no single holdout example can shift the answers much, which is what stops an analyst from fitting the holdout. Their experiment used Gaussian noise and parameters smaller than the proof requires.

> **key:** Hold out queries, not pairs, and cluster near-duplicates before splitting. Tune on dev as much as you like, read the sealed test set rarely and for decisions you declared in advance, and replace it on a schedule.

**Quiz:** Your team trains a learned reranker on click logs from January to June and evaluates on 300 labeled queries sampled from the same months. Which leak is most likely to inflate the test score?
A. The test queries use graded rather than binary labels
B. Many test queries, or close paraphrases of them, also appear in the training clicks
C. The test set is too large for a bootstrap confidence interval
D. The reranker uses a cross-encoder instead of a bi-encoder

*Answer:* B. Many test queries, or close paraphrases of them, also appear in the training clicks. Popular queries repeat. A reranker trained on clicks for a query has effectively seen its answer. Split by query cluster and preferably by time (train on earlier months, test on later), so test queries are genuinely new. A 300-query set is not too large to bootstrap (lesson 4), and the reranker's design (a cross-encoder reads query and document together, a bi-encoder embeds each separately) does not create a leak.

**Quiz:** Why does the MS MARCO document leaderboard score every submission on 45 extra queries that never appear on the public board?
A. To give the organizers a held-out check on whether public gains carry over to queries no one could tune on
B. To raise the total number of evaluation queries so the public score is more precise
C. Because TREC labels are too expensive to show publicly
D. To break ties on the public leaderboard

*Answer:* A. To give the organizers a held-out check on whether public gains carry over to queries no one could tune on. A private set that no participant receives feedback on cannot be adaptively overfit. If teams were climbing the public board by tuning to its queries, their runs would gain publicly and slip on the private queries.

## Lesson 4: Confidence intervals by bootstrapping over queries

A single number like "B beats A by +0.030 nDCG@10" hides how much it would move with a different sample of queries. Recall from the search evaluation basics and ranking metrics courses: a paired test returns a p-value, the chance of a difference at least this large if the systems were truly equal, and Sakai (SIGIR Forum 2014) asks IR papers to report effect sizes and confidence intervals as well, because a p-value shrinks with the number of topics (TREC's word for queries) even when the effect does not. A **confidence interval** (CI) gives a range of plausible values for the true difference; its 95 percent describes the procedure, which would cover the true difference in about 95 percent of fresh query samples. This lesson builds the bootstrap version and then shows the case those courses did not: an interval computed after selection.

Since queries are the sampling unit, resample **queries**. Take the per-query differences $d_i = B_i - A_i$. Draw $n$ queries with replacement from the $n$ you have, average their differences, and repeat thousands of times. The spread of those averages approximates how the mean difference would vary across fresh query samples; the standard deviation of those averages is the **standard error** of the mean difference. This is the **percentile bootstrap**: percentile because the interval is read straight off the sorted replicates. The name comes from Bradley Efron's 1979 paper and the phrase pulling yourself up by your bootstraps: the sample you have stands in for the population you cannot sample again.

**Animation: Resampling 10 queries with replacement**
1. Per-query differences for 10 queries (the first 10 of our 50). Their mean is +0.070. Note the large spread: B loses badly on queries 0 and 2 and wins big on 6 and 7.
2. Resample 1 draws query indices 9, 2, 3, 4, 7, 8, 8, 2, 9, 8. Queries 2 and 9 appear twice, 8 three times, and others not at all. Mean: +0.092.
3. Resample 2 draws 5, 8, 7, 7, 4, 1, 4, 6, 4, 8. Mean: +0.191. A third resample gives +0.064. Repeating this thousands of times traces out the sampling distribution.

$$
\bar d^{*(b)} = \frac{1}{n}\sum_{i=1}^{n} d_{J_i^{(b)}},\quad J_i^{(b)} \sim \text{Uniform}\{1,\dots,n\};\qquad \text{CI}_{95} = \big[\,q_{0.025}(\bar d^{*}),\; q_{0.975}(\bar d^{*})\,\big]
$$
*Each bootstrap replicate b averages the differences of n queries drawn with replacement. The 2.5th and 97.5th percentiles of all the replicates (here 10,000) form the 95 percent percentile interval.*

```
import random

def paired_bootstrap_ci(a, b, reps=10_000, seed=32):
    rng = random.Random(seed)
    d = [y - x for x, y in zip(a, b)]   # one difference per query
    n = len(d)
    means = sorted(
        sum(d[rng.randrange(n)] for _ in range(n)) / n
        for _ in range(reps))
    return means[int(0.025 * (reps - 1))], means[int(0.975 * (reps - 1))]
```
*Resample queries, keep each query's A and B scores together (paired), and read off percentiles.*

On the full toy: system A scores 0.425 and system B 0.455 on 50 queries, a difference of +0.030 (B's true advantage is +0.020). Ten thousand paired bootstrap replicates give a 95 percent CI of **[-0.022, +0.081]**. The interval includes 0: with 50 queries we cannot rule out that B is no better, and 12.6 percent of replicates have B not ahead.

**Animation: 10,000 bootstrap means of B minus A (percent per bin)**
1. The bootstrap distribution of the mean difference is centered near the observed +0.030 with a standard error of about 0.026.
2. The first two bins, where B is not ahead, hold about 13 percent of replicates. That is why the 95 percent interval [-0.022, +0.081] crosses zero. More queries would narrow it.

**Pair your resamples.** If you resample A's queries and B's queries independently, the CI widens to [-0.056, +0.115]. Query difficulty affects both systems (their per-query scores correlate at 0.64 here), and pairing cancels it, leaving only the differences that matter. The reason is a variance rule: the variance of A minus B is Var(A) plus Var(B) minus twice their covariance. Paired resampling keeps the covariance term, independent resampling throws it away. With similar spreads and correlation 0.64, the paired variance is 2 times (1 minus 0.64), which is 0.72 variances instead of 2, a standard deviation 0.6 times as large, which matches the widths here: 0.103 versus 0.171. The Ladder's parameter-free margin in lesson 2 uses a paired statistic for the same reason.

**Predict:** You compute a 95 percent bootstrap CI for the **winner** of 100 identical systems from lesson 1, using the same 50 public queries you selected it on. How often does that interval contain the winner's true score of 0.402?

*Answer:* In 400 simulated runs, only **60.5 percent** of the time, versus 93.5 percent for a system picked at random from the same pool. The bootstrap assumes the queries were not used to choose the system. After selection the interval is centered on an inflated mean, so it misses the truth far more than 5 percent of the time.

> **warn:** A confidence interval or significance test computed on the same queries you used to pick the winner is not valid. Report CIs from a set that played no part in the choice.

Bootstrapping also answers "how stable is this leaderboard?" MS MARCO's organizers resampled the query set 1,000 times and re-ranked the runs each time. On the public boards the first-ranked run never fell below third, while the fifth-ranked run held fifth place less than half the time: close runs are effectively tied. Lin et al. add that new state-of-the-art claims on the MS MARCO document leaderboard are almost never qualified with significance testing.

**Tests and tools.** For a p-value to go with the interval, the paired randomization test swaps each query's A and B scores at random many times and counts how often the mean difference comes out at least as large in size as the observed one. Smucker, Allan and Carterette (CIKM 2007) found that it, the bootstrap and the paired t-test largely agree on TREC runs, recommended it as the distribution-free choice, and advised against the sign and Wilcoxon tests for IR data. In Python, `scipy.stats.bootstrap` with `paired=True` gives the interval, `scipy.stats.permutation_test` with `permutation_type="samples"` runs the randomization test, and `trec_eval` or `ir_measures` produce the per-query scores both need.

> **key:** Resample queries, keep each query's pair of scores together, and report the interval along with the mean. A CI that crosses zero means your query set cannot tell the systems apart, whatever the point estimate says.

**Quiz:** Two systems' per-query nDCG@10 values correlate at 0.9 across 100 queries. Compared with an unpaired bootstrap, what does a paired bootstrap of the mean difference give?
A. A wider interval, because pairing loses degrees of freedom
B. The same interval, because the means are identical either way
C. A much narrower interval, because shared query difficulty cancels in the per-query differences
D. An interval centered on a different value

*Answer:* C. A much narrower interval, because shared query difficulty cancels in the per-query differences. The point estimate is the same mean difference either way. With strong correlation, most per-query variation is query difficulty that hits both systems alike. Differencing per query removes it, so the variance of the difference is much smaller than the sum of the two variances.

## Lesson 5: Sizing the query set: power, inflation and how many queries you need

Lesson 1 planted a system that is truly better by +0.03 among 199 copies of the baseline, and with 50 queries it came out on top only 11.8 percent of the time. Forget selection for a moment. Suppose there is just one candidate and you compare it with the baseline once, on 50 fresh queries, with a paired t-test at $\alpha = 0.05$.

The chance that this test declares a real difference of a given size is the test's **power**. It is the first number to compute when you build the train, dev and sealed scheme of lesson 3, because it tells you how many queries a decision needs.

**Predict:** The candidate is truly +0.03 nDCG@10 better than the baseline, in the lesson 1 toy, and you test it once on 50 queries at alpha 0.05. Roughly how often will the paired t-test find the difference?

*Answer:* About **17 percent** of the time: the exact power from the noncentral t distribution is 0.171, and 2,000 simulated tests found it 16.8 percent of the time. Five times out of six, a real +0.03 gain looks like noise on 50 queries. The fault is not the test: the per-query differences have a standard deviation of about 0.21, so the mean of 50 of them has a standard error of 0.029, as large as the effect.

Where the sample size formula comes from. Write $s_d$ for the standard deviation of the per-query differences $d_i = B_i - A_i$. Their mean has standard error $s_d/\sqrt{n}$. A two-sided test at level $\alpha$ rejects when the mean is more than $z_{1-\alpha/2}$ standard errors from 0 ($z_q$ is the point of the standard normal distribution with probability $q$ below it). If the true difference is $\delta$, the observed mean is centered on $\delta$, and it clears the bar with probability $1-\beta$ (the power; $\beta$ is the chance of missing the real difference) when $\delta$ sits $z_{1-\beta}$ more standard errors above the bar. Setting $\delta = (z_{1-\alpha/2} + z_{1-\beta})\, s_d/\sqrt{n}$ and solving for n gives the rule below.

$$
n \;\ge\; \left(\frac{(z_{1-\alpha/2} + z_{1-\beta})\, s_d}{\delta}\right)^{2}, \qquad z_{0.975} + z_{0.80} = 1.960 + 0.842 = 2.802
$$
*The normal approximation for a paired comparison at alpha 0.05 and power 0.80. The ranking metrics course derives Sakai's topic set size design, which refines this with the noncentral t distribution; we do not repeat it here.*

Worked on the toy. Two different systems each get their own per-query wobble (standard deviation 0.146 after clipping, lesson 1), so their difference has $s_d \approx 0.146 \times \sqrt{2} = 0.206$; measured over 200,000 simulated queries it is 0.207. Then 2.802 times 0.207 is 0.580, and:

- $\delta = 0.05$: $(0.580/0.05)^2$ gives **135** queries
- $\delta = 0.03$: **374** queries
- $\delta = 0.02$: **841** queries

The exact noncentral t calculation adds two or three (137, 376, 843). Because n grows like $1/\delta^2$, halving the effect you want to see quadruples the queries.

**Animation: Power of one paired test at alpha 0.05 against query count**
1. Independent systems in the toy (s_d 0.207). At 50 queries a +0.03 gain is found 17 percent of the time; 80 percent power needs 135, 374 and 841 queries for +0.05, +0.03, +0.02. Normal approximation (curves use a tanh formula for the normal CDF, within 0.0002).
2. Close variants whose wobbles correlate at 0.5 have s_d = 0.146 times sqrt(2 x 0.5) = 0.146. The same power now needs 67, 186 and 419 queries.
3. At correlation 0.8 (say, one reranker with two thresholds), s_d = 0.092: 27, 75 and 168 queries. Pairing does more for your budget than any clever split.

Why correlation helps: the variance of a difference is $\mathrm{Var}(A) + \mathrm{Var}(B) - 2\,\mathrm{Cov}(A, B)$, the rule from lesson 4. The shared query difficulty already cancels in every paired difference; what is left is each system's own wobble, and two close variants wobble together, so $s_d^2 = 2 s^2 (1-\rho)$ shrinks as their correlation $\rho$ grows. So estimate $s_d$ from past pairs of runs of the same kind on the same collection, not from a guess. The ranking metrics course measured 0.174 for BM25 against TF-IDF on SciFact, which put +0.03 at 267 queries.

Webber, Moffat and Zobel (CIKM 2008, the ACM Conference on Information and Knowledge Management) add two cautions from IR practice. Variance estimates from past experience or a trial experiment carry wide margins of error, so a computed n is approximate. And adding topics a few at a time until the target power is reached biases the experiment toward finding both power and significance, the sequential version of lesson 6's multiple testing; they propose a hybrid procedure with stated reporting rules. They also find that, for the same judging effort, many topics judged shallowly give more power than few topics judged deeply.

The same n also sets the other number in this course: the inflation of a winner picked on dev, at most $\sigma\sqrt{2\ln N}$ with $\sigma = s/\sqrt{n}$ (lesson 1). Power wants many queries on the sealed set; honest selection wants many on dev. The table puts both side by side for the toy.

**Animation: Toy: dev inflation and sealed power at n = 50, 200, 500**
1. Expected inflation of the best of N identical systems: the bound from lesson 1 and the simulated value (1,000 repeats; 300 to 400 at n = 500). Picking the best of 100 on 50 queries adds about 0.05 of pure luck.
2. Inflation shrinks like 1/sqrt(n): four times the queries halves it. Even at 500 queries the best of 100 is inflated by 0.017, more than half of a +0.03 gain.
3. Power to confirm +0.03 on a sealed set of the same size: 0.17, 0.53, 0.90. Dev and sealed compete for the same labeling budget, so the split is a real decision.

To see that decision, we simulated a team with **300 labeled queries**: a baseline and 10 variants, one of them truly +0.03, the rest null. They pick the variant with the best dev mean, then run one paired t-test of it against the baseline on the sealed queries, and ship if it is significantly better. 2,000 repeats per split:

**Animation: Splitting 300 queries between dev and sealed (one +0.03 among 10)**
1. Chance that dev picks the real +0.03 variant: 47, 68, 80, 87, 92 percent. More dev queries make selection more reliable.
2. Chance of shipping the real gain (picked and confirmed): 29, 36, 34, 24, 13 percent. Too little sealed data cannot confirm what dev found. A null variant shipped at most 1.5 percent of the time.

The best split here sits between 100 and 150 dev queries, and even then the team ships the real gain only about one time in three. The single pre-declared sealed test keeps false ships rare whatever the split, so the split mainly trades missed gains between the two stages. For a +0.03 effect at this $s_d$, 300 labels are simply not enough: the fix is more labels or a smaller $s_d$, not a cleverer split.

> **key:** Size query sets before labeling. For a paired test at alpha 0.05 with 80 percent power, $n \approx (2.8\, s_d / \delta)^2$, with $s_d$ estimated from past paired runs. Then check the dev side: the winner of N variants on n queries is inflated by up to $s\sqrt{2\ln N / n}$.

> **warn:** Do not add queries until the result turns significant. Fix n in advance from the effect you care about; stopping when p first dips below 0.05 is one more way of picking the luckiest of many looks.

**Quiz:** A team can label 300 queries in total and expects its next ranking changes to be worth about +0.03 nDCG@10. Past paired runs of independent systems show s_d of about 0.21. What is the soundest plan?
A. Put 250 queries on dev and 50 on the sealed set, since dev is where decisions get made
B. Any split is fine, because 300 queries is a large set for a single comparison
C. Use all 300 on dev and report the winner's dev gain with a bootstrap interval
D. No split reaches 80 percent power (all 300 on the sealed set gives about 0.70): first measure s_d for the close variants they actually compare, or label more

*Answer:* D. No split reaches 80 percent power (all 300 on the sealed set gives about 0.70): first measure s_d for the close variants they actually compare, or label more. At s_d 0.21, +0.03 needs about 385 sealed queries for 80 percent power, so 300 cannot do it whatever the split; in our simulation the best split shipped the real gain only about a third of the time. Close variants often have a much smaller s_d, which can make 300 enough. A 50-query sealed set has power near 0.17, and reporting the dev winner's interval ignores selection (lesson 4).

**Quiz:** Your planned sealed set gives 80 percent power for +0.03. You learn that s_d for the variants you compare is half what you assumed. With the same alpha and power, how many queries do you now need?
A. About a quarter as many
B. About half as many
C. The same number, since the effect size did not change
D. About twice as many

*Answer:* A. About a quarter as many. n grows with the square of s_d divided by delta. Halving s_d divides n by four. That is why pairing and comparing close variants matters so much for query budgets.

## Lesson 6: Testing many variants: Bonferroni and Holm corrections

A significance test at level $\alpha = 0.05$ promises that **one** comparison of two equal systems is declared different only 5 percent of the time. Compare 20 variants against a baseline and that promise no longer covers the set: some null variant (one that is truly no better than the baseline, so the null hypothesis of no difference holds) will often cross the line by luck. The chance of at least one false discovery across a family of tests is the **familywise error rate** (FWER).

The ranking metrics course already showed Sakai's IR version: comparing 10 systems pairwise means 45 tests, and with independent tests at $\alpha = 0.05$ the FWER is $1 - 0.95^{45} = 0.90$. Here the family is different, 20 variants each tested once against one baseline, but the arithmetic is the same. Fuhr adds that reusing a test collection is multiple testing too, and a sequential kind where each test is informed by earlier results.

**Bonferroni** correction follows from the union bound: the chance that at least one of m events happens is at most the sum of their chances. Test each of the m null hypotheses at $\alpha/m$ and the chance of any false positive is at most m times $\alpha/m$, which is $\alpha$, however the tests depend on each other.

**Animation: Familywise error rate for m independent tests**
1. At alpha 0.05, 20 independent tests give a 0.64 chance of at least one false positive, and 45 tests give 0.90.
2. Bonferroni tests each at alpha/m, which holds the family's error at or below alpha (the green curve stays under 0.05) for any m.
3. Lowering alpha to 0.01 helps a single test, but the uncorrected curve still climbs past 0.6 by m = 100. Only the correction scales with m.

**Holm** (1979) is a step-down version. Write $H_i$ for the null hypothesis that variant i equals the baseline; rejecting it means declaring a difference. Sort the p-values smallest first and compare the smallest with $\alpha/m$, the next with $\alpha/(m-1)$, and so on up to $\alpha$ itself, stopping at the first that fails. It is still safe: at the step where Holm first rejects a true null, only false nulls were rejected before it, so with $m_0$ true nulls the threshold there is at most $\alpha/m_0$, and by the union bound the chance that any of the $m_0$ true-null p-values falls that low is at most $\alpha$.

$$
\text{Bonferroni: reject } H_i \text{ if } p_i \le \frac{\alpha}{m}. \qquad \text{Holm: sort } p_{(1)} \le \dots \le p_{(m)};\; \text{reject } H_{(j)} \text{ while } p_{(j)} \le \frac{\alpha}{m - j + 1}
$$
*Holm stops at the first sorted p-value that fails its threshold and accepts the rest. Both control FWER at alpha; Holm rejects everything Bonferroni does and sometimes more.*

Now a concrete run. A baseline and 20 variants are scored on the same 50 queries with the toy model. Three variants are truly better (V3 by +0.12, V7 by +0.09, V15 by +0.07); the other 17 are identical to the baseline. Each variant gets a paired t-test against the baseline, which asks whether the mean per-query difference is far from zero relative to its standard error. The run uses a seed chosen to show all three behaviors at once.

**Animation: Smallest 8 of 20 p-values, sorted, with Holm thresholds**
1. Sorted p-values. Uncorrected at 0.05, six variants look significant: V3, V15, V7, V17, V2 and V16.
2. But V17, V2 and V16 are null variants. They gained +0.060, +0.069 and +0.066 by luck (this baseline drew a hard set of per-query wobbles, which lifts every comparison).
3. Holm walks down the list: 3e-7 is under 0.0025, 2e-5 under 0.0026, 6e-5 under 0.0028, then 0.0126 exceeds 0.0029 and it stops. Only the three real gains survive.

Over 2,000 simulated repeats with **all 20 variants null**, the chance of at least one false "win" was 0.421 uncorrected, 0.034 with Bonferroni and 0.034 with Holm. It is lower than the independence formula's 0.642 because all tests share one baseline, which correlates them; correction still matters a lot.

Correction has a price. A single real +0.06 variant among 19 null ones was detected 51.9 percent of the time uncorrected, but only 12.4 percent with Bonferroni and 12.5 percent with Holm, because 50 queries give little power (the chance of detecting a real gain). The fix is not to skip correction but to **test fewer things** on the sealed set (one pre-declared comparison) or to **use more queries**. For all-pairs comparisons among many systems, Sakai recommends a multiple-comparison procedure such as the randomized Tukey HSD (honestly significant difference) test from the ranking metrics course, and Fuhr Tukey's test; both judge every pair against the largest gap between system means that chance alone would produce.

Holm and Bonferroni control the chance of even one false win. That is right for the sealed set, where one wrong "ship" is the error you care about. On dev, while screening 20 variants to find a few worth testing, it is too strict: the price above was power falling from 52 percent to 12. The usual alternative is the **false discovery rate** (FDR): the expected share of rejected null hypotheses that are actually true, that is, the fraction of your "wins" that are flukes. The Benjamini-Hochberg procedure (BH, 1995) controls it.

$$
\text{BH: sort } p_{(1)} \le \dots \le p_{(m)};\; j^{*} = \max\{\, j : p_{(j)} \le \tfrac{j}{m}\,\alpha \,\};\; \text{reject } H_{(1)}, \dots, H_{(j^{*})}
$$
*Holm walks down from the smallest p-value and stops at the first failure. BH looks for the largest j that passes its threshold j alpha/m and rejects everything up to it, even if some smaller p-values failed their own thresholds.*

On the run above, BH's thresholds are 0.0025, 0.005, 0.0075, 0.010, 0.0125 and so on, rising by 0.0025. V3, V15 and V7 pass; V17 at 0.0126 misses 0.010 and V2 at 0.0131 misses 0.0125; and every p-value from the ninth on exceeds 0.0684, above even the largest threshold 0.05. So BH also keeps exactly the three real gains here. The difference shows over many runs. In a new simulation of the same setup (2,000 repeats, three real variants at +0.12, +0.09 and +0.07 and 17 nulls, 50 queries), we counted what each rule declared per run.

**Animation: Per run: real and false wins among 20 variants (2,000 repeats)**
1. Real gains found per run (of 3): 2.45 uncorrected, 1.45 with Holm, 1.69 with BH. BH recovers part of the power that Holm gives up.
2. False wins per run: 0.87 uncorrected (on average 17 percent of a run's wins are flukes), 0.06 with Holm, 0.19 with BH. BH's false discovery rate was 0.041, within its 0.05 target, while 8.9 percent of runs had at least one false win.

That gives a division of labour: BH on dev to decide which variants deserve a sealed read, then one pre-declared test, or Holm over a small pre-declared family, on the sealed set. BH's guarantee assumes independent or positively dependent tests; one-sided comparisons against one shared baseline approximately satisfy this, and BH is usually close for two-sided ones; the Benjamini-Yekutieli variant holds under any dependence and is more conservative. Both are one call: `scipy.stats.false_discovery_control(ps)` returns adjusted p-values, and `statsmodels.stats.multitest.multipletests(ps, method="fdr_bh")` (or `"holm"`) returns the reject decisions.

> **key:** Count every comparison you make on a query set, including metrics, variants and earlier papers' tests, and correct for the family. Holm is never worse than Bonferroni. Better still, decide the one comparison you will test before you look.

**Quiz:** You compare 5 variants to a baseline on the sealed test set. Sorted p-values are 0.004, 0.011, 0.020, 0.030, 0.400. With Holm at FWER 0.05, which variants are declared better?
A. All four with p below 0.05
B. Only the first (0.004)
C. None, because 0.004 is above 0.05/5 = 0.01
D. The first two (0.004 and 0.011)

*Answer:* D. The first two (0.004 and 0.011). Holm thresholds are 0.05/5 = 0.010, 0.05/4 = 0.0125, 0.05/3 = 0.0167, 0.05/2 = 0.025, 0.05. Here 0.004 is at most 0.010 and 0.011 is at most 0.0125, but 0.020 exceeds 0.0167, so Holm stops after two. Bonferroni (every p at most 0.010) would have kept only the first.

**Quiz:** Why did the 17 null variants in the concrete run look better than the baseline on average?
A. The paired t-test is biased toward the variant
B. Every comparison reused the same baseline run, which happened to score low on these queries, so the tests are correlated
C. Holm correction shifts p-values downward
D. The variants were trained on the test queries

*Answer:* B. Every comparison reused the same baseline run, which happened to score low on these queries, so the tests are correlated. The baseline scored 0.357 while its true quality is 0.402. Every variant was compared to that one unlucky draw, so they all looked better together. Shared baselines make multiple tests correlated, which is why the observed FWER (0.421) differs from the independence formula (0.642).

**Quiz:** Same five sorted p-values as the last question, 0.004, 0.011, 0.020, 0.030 and 0.400, now on dev, screened with Benjamini-Hochberg at 0.05. Which are kept?
A. Only the first two, as with Holm
B. Only the first, as with Bonferroni
C. The first four
D. All five, because BH controls a rate rather than a probability

*Answer:* C. The first four. BH thresholds are j times 0.05/5: 0.01, 0.02, 0.03, 0.04, 0.05. The largest j that passes is 4 (0.030 is at most 0.04), so the first four are kept; 0.400 fails 0.05. Holm kept two because it stops at the first failure, at the third p-value. BH trades a few more flukes for power, which is fine for screening and not for the final decision.

## Lesson 7: How a public set wears out: sparse labels, pool bias, benchmark choice

A tiny example. A query has one passage labeled relevant, P1. Ranker X puts an unlabeled passage P2 first, one that people actually prefer, and P1 second, so its reciprocal rank is 0.5. Ranker Y puts P1 first and scores 1.0. By the metric, Y is twice as good, and the metric is wrong.

Most of this course is about information leaking from repeated reads. This lesson covers three ways a long-used query set stops measuring progress even if nobody tunes on it: labels too sparse to recognize better answers, judgment pools built from older kinds of systems, and choosing which benchmarks to report after seeing results.

**Sparse labels.** MS MARCO's passage ranking development set has 6,980 queries; 94 percent have a single known relevant passage and none has more than four, so the leaderboard uses MRR@10. Arabzadeh, Vtyurina, Yan and Clarke compared the top passage of a BERT reranking stack (monoBERT then duoBERT over BM25 candidates) with the labeled passage. On 5,112 queries (73 percent) the two differed, and crowd workers preferred the ranker's passage on 2,996 of them, 58.6 percent. As a sanity check, where they agreed, workers preferred that passage over the ranker's second one 65.7 percent of the time. The authors call such a ranker "better than perfect": a perfect MRR ranker, always placing the label first, would lose to it.

**Animation: Toy: 10 queries, one label each, two rankers (MRR)**
1. Original labels. On 7 of 10 queries the better-passage ranker puts a preferred but unlabeled passage first and the label second: MRR (3 x 1 + 7 x 0.5)/10 = 0.65, against 1.0 for the ranker that always puts the label first.
2. Relabel with the preferred passage as the answer. The copy ranker had it at rank 3 on those 7 queries: (3 x 1 + 7 x 1/3)/10 = 0.533, while the better ranker now scores 1.0. The ordering flips.

On the real leaderboard they built preference labels for 500 queries by pooling the top passage of 12 strong runs and running pairwise preference judgments, then rescored 16 runs. The two MRR@10 orderings still correlate overall (Kendall's tau 0.65), but at the top rungs the order changes markedly, and the ranking that is perfect under the official labels scores only 0.332 on the preference labels. Their conclusion: the set may no longer recognize genuine improvements. Their remedy is to treat the label as the best known answer and maintain it: when a run surfaces an unjudged passage at rank 1, judge it against the current answer and replace the answer if people prefer the new one.

**Pool bias.** The search evaluation basics course showed how pooling works and how it under-scores a new kind of system: after judging the holes on TREC-COVID, the dense retriever ANCE gained 0.081 nDCG@10 and moved past BM25, and Judged@10, bpref and condensed lists were the diagnostics. Zobel (SIGIR 1998) measured the effect on TREC by removing from the pool the documents only one run had contributed. Having contributed raised a run's score by only 0.5 percent on average on TREC-5 and 2.2 percent on TREC-3, but by 7 and 19 percent on the 10 queries with the most relevant documents, and with a pool of depth 10 by 2.3 and 14 percent overall. Zobel concluded the judgments can still evaluate new methods, provided you count the unjudged documents they fetch, and warned that their performance is probably underestimated.

**Animation: A new run's top 10 before and after its holes are judged**
1. Old qrels. BM25 helped build the pool, so all its top 10 is judged; 4 of the new run's top 10 are unjudged (?), counted as 0. Judged@10 is 0.6 for the new run. nDCG@10 (gain 2^g - 1): BM25 0.895, new run 0.729. The new run looks worse by 0.166.
2. Judge the 4 holes: grades 2, 1, 0 and 1. The new run rises to 0.865. BM25 falls to 0.690, because three newly found relevant documents enlarge the ideal ranking and BM25 retrieved none of them.

Both scores moved, in opposite directions, and the verdict flipped. That is how pool bias wears a collection out: Zobel speculated that tuning on previous judgments may be self-reinforcing, steering researchers toward one or two families of techniques that score well on past data and away from others. A collection that rewards being like the old systems is a public set being fitted from the label side.

**Benchmark choice.** Dehghani et al. (2021) call it the **benchmark lottery**. They took 55 models scored on the 8 tasks of SuperGLUE (a public benchmark of English language-understanding tasks such as question answering and inference, averaged into one leaderboard score) and recomputed the leaderboard for every way of choosing 4 tasks: the 70 choices produced 6 different top models, and for the top 3 or top 5 almost 60 of the 70 rankings disagreed. They describe reporting only the benchmarks where a method shines as "rigging the lottery", and reading a test set more often than others as buying more tickets. Choosing which public sets to report after seeing the results is lesson 1's best of N, one level up, and Fuhr's "best published run" warning from lesson 3 is its cousin.

**Animation: Toy: three rankers on four public benchmarks (nDCG@10)**
1. All four benchmarks: means 0.533 for A, 0.538 for B, 0.528 for C. B leads, narrowly.
2. Report only benchmarks 1 and 3 and A wins clearly: 0.650 against 0.615 for B and 0.635 for C.
3. Report benchmarks 1 and 4 and C wins: 0.565 against 0.540 for both A and B. Each ranker has a pair of benchmarks on which it is the best.

**LLM judges.** The cheap way to keep labels fresh is to have a large language model judge what new runs surface, and Thomas et al. (SIGIR 2024) found that a model and prompt chosen to agree with real searcher feedback labeled about as accurately as human labelers. A frozen judge is a public set in another form: tune many variants against it and you fit its quirks, such as the position, verbosity and self-enhancement biases Zheng et al. (2023) describe, along with any real gains. Clarke and Dietz (2024) add a circularity warning: when the systems being compared use the judging model as their final reranker, the judge's ranking of those systems can be distorted. So pin the judge's model version and prompt, check its agreement with human labels on a sealed sample, and never let one model act as both reranker and judge for the final read.

> **key:** A reused set wears out from the label side too. For every new run, report Judged@k; keep the labels for each query's top results fresh, judging what new systems surface; and declare which benchmarks and subsets you will report before you run them, then report all of them.

> **warn:** Misconception: "our set has thousands of queries, so it cannot be overfit." MS MARCO has thousands, yet with one label per query it may fail to recognize genuine improvements. Size limits sampling noise; it does nothing for labels that miss better answers.

**Quiz:** A new reranker leaves MRR@10 on the MS MARCO dev set unchanged. In side-by-side tests, assessors prefer its top passage over the old ranker's on 60 percent of the queries where they differ. What is the best reading?
A. The labels may not recognize the gain: its new top passages are mostly unlabeled, so judge them against the labeled answer before deciding
B. The reranker is no better, because MRR@10 is the official measure
C. The preference test is wrong, because crowd workers disagree with the labels
D. The reranker is overfit to dev, so its MRR should have dropped

*Answer:* A. The labels may not recognize the gain: its new top passages are mostly unlabeled, so judge them against the labeled answer before deciding. With one label per query, a ranker that surfaces better unlabeled passages is not credited and can even lose rank. Arabzadeh et al. found that rankers already surface such passages, and that the labels miss them. Maintaining the label as the best known answer, by judging what new rankers put first, is how the set keeps measuring progress.

**Quiz:** After the holes in a new run's top 10 are judged, BM25's nDCG@10 drops from 0.895 to 0.690 although its ranking did not change. Why?
A. Judging adds penalties for every unjudged document BM25 retrieved
B. BM25's documents were regraded downward
C. nDCG is computed only over judged documents, and BM25 now has fewer
D. The newly found relevant documents enlarge the ideal ranking, and BM25 retrieved none of them

*Answer:* D. The newly found relevant documents enlarge the ideal ranking, and BM25 retrieved none of them. nDCG divides by the DCG of the ideal ranking built from all known relevant documents. Judging holes added three relevant documents, so the ideal grew, and a run that misses them now captures a smaller fraction of it. The yardstick changed, not the run.

**Quiz:** A paper evaluates a new retriever on 8 public datasets, then reports the 3 where it beats the baselines. What is the core problem?
A. Three datasets are too few for a paired t-test
B. Public datasets are always contaminated
C. Choosing the reported benchmarks after seeing the results is selection: like the best of N systems, the reported advantage is inflated
D. Results should be averaged over random seeds instead

*Answer:* C. Choosing the reported benchmarks after seeing the results is selection: like the best of N systems, the reported advantage is inflated. Picking among benchmark subsets after the fact is the winner's curse applied to benchmarks; Dehghani et al. call it rigging the lottery. Declaring the benchmarks in advance and reporting all of them removes the selection step.

## Lesson 8: Contamination: when test queries leak into training data

Everything so far assumed the system had never seen the test queries; only its designers had. **Data contamination** breaks that assumption directly. Sainz et al. call the worst kind training a model on the test split of a benchmark and then evaluating it on that benchmark. The result overestimates performance relative to clean models, and the size of the problem is hard to measure.

Search stacks, and retrieval-augmented generation stacks (which retrieve documents and then have a language model answer from them), have several leak paths:

- **Pretraining**: popular benchmarks such as MS MARCO, BEIR (short for Benchmarking-IR, a suite of 18 public retrieval datasets) and question answering sets are published on the web, so an LLM reranker, query rewriter or embedding model may have read the test queries and even the labeled passages.
- **Fine-tuning data**: click logs or synthetic training queries generated from a corpus that contains the test documents.
- **Your own team**: examples copied from the test set into prompts or few-shot demonstrations (worked examples pasted into a prompt to show the model the task) while debugging.

**Animation: How a public test set ends up inside the model**
1. The benchmark is public, so it is mirrored on the web and reused as seeds for synthetic training data.
2. Both paths feed the training corpus, and the model learns the test queries or their answers.
3. Evaluating that model on the same benchmark now measures recall of memorized items mixed with real skill.

A toy model shows how little leakage it takes. Suppose a system scores 0.40 nDCG@10 on genuinely new queries but 0.95 on queries it has memorized. If a fraction $c$ of the test set is contaminated, the measured score is $(1 - c) \times 0.40 + c \times 0.95$. That is a weighted average: clean queries count at 0.40 and memorized ones at 0.95. At c equals 0.1 it is 0.9 times 0.40 plus 0.1 times 0.95, which is 0.36 plus 0.095, or 0.455.

**Animation: Measured score vs contaminated fraction (toy model)**
1. With 10 percent of queries memorized, the measured score is 0.455: the same +0.055 a team would celebrate as a big win, and the same size as the best-of-100 inflation in lesson 1.
2. Memorization need not be perfect. If memorized queries score only 0.60, 10 percent contamination still adds +0.020, enough to flip a close comparison.

Three terms first. GSM8k (Grade School Math 8K) is a public set of about 8,500 grade-school math word problems released by OpenAI in 2021 and widely used to score language models. Spearman correlation measures how well two rankings agree, here the ranking of models by one quantity against their ranking by another; the GSM1k paper reports 0.36, a weak to moderate agreement (its abstract labels the same number r squared). A model's training cutoff is the date after which no data went into its training set.

Evidence from LLM benchmarks shows the effect is real but uneven:

- **GSM1k** (Zhang et al., 2024) wrote 1,205 new grade-school math problems matched to GSM8k's style and difficulty. Some model families dropped by up to 8 percent accuracy, and a model's probability of generating GSM8k examples correlated with its gap (Spearman correlation 0.36). Frontier models showed minimal signs of overfitting. GSM1k was withheld from public release at publication to avoid the same fate; the authors precommitted to release it once three open models from different families reach 95 percent on it, or in June 2025, whichever came first.
- **LiveCodeBench** tags every problem with its contest release date, so a model can be scored only on problems released after its training cutoff. DeepSeek, GPT-4o and Codestral dropped sharply on LeetCode problems released after Aug 2023, Oct 2023 and Jan 2024 respectively, around their training cutoffs, which the authors read as likely contamination of the older problems.

Defenses map onto the earlier lessons:

1. **Decontaminate training data**: drop training items with high n-gram overlap with the test set (many shared runs of n consecutive words), or whose embedding vectors are too close to a test item's (both are common practice, per the GSM1k paper).
2. **Split by time**: evaluate on queries and documents created after the model's training cutoff.
3. **Keep a private set**: unpublished, labeled in-house, refreshed on a schedule (lesson 3), released only after it is retired.
4. **Check external validity**: BEIR evaluates retrievers zero-shot, on datasets they were not trained on, across 18 datasets. Its authors found BM25 a robust baseline, while dense retrievers (one embedding vector per text) and learned sparse retrievers (neural models that weight vocabulary terms) often underperformed in this zero-shot setting. A gain that holds across domains is harder to fake.

> **warn:** A public benchmark score for a model trained on web-scale data is likely an overestimate of its skill on your queries, by an amount you cannot know, so treat it as a screen, not an estimate. Before trusting a gain, ask whether the model, the synthetic training data or the judge (a language model that grades relevance in place of human labelers) could have seen these queries.

> **key:** Contamination is the one leak that no read budget or correction can catch, because the system itself has seen the queries. Check training data, synthetic queries and prompts for overlap, and keep fresh, unpublished queries the model could not have seen as the final word.

**Quiz:** An LLM reranker improves nDCG@10 on a public BEIR dataset by +0.06 but shows no gain on 200 queries your team labeled last month. Which explanation should you test first?
A. The bootstrap CI on the public dataset is too narrow
B. Your 200 queries need Holm correction
C. BEIR's metric is computed incorrectly
D. The reranker's pretraining data may contain the public dataset, so its gain there partly reflects memorization

*Answer:* D. The reranker's pretraining data may contain the public dataset, so its gain there partly reflects memorization. Fresh, unpublished queries that postdate the model's training are the cleanest test. A gain that appears only on a long-public benchmark is the signature of contamination (or of distribution shift). Check overlap, for example by testing whether the model can complete the benchmark's queries or passages verbatim.

**Quiz:** Which practice gives the strongest protection against both adaptive overfitting and contamination for a production search eval?
A. Averaging results over more public benchmarks
B. A private query set sampled from recent traffic, labeled in-house, read for a few pre-declared decisions and replaced on a schedule
C. Reporting results with five decimal places
D. Running the paired t-test with alpha = 0.01 instead of 0.05

*Answer:* B. A private query set sampled from recent traffic, labeled in-house, read for a few pre-declared decisions and replaced on a schedule. Recent private queries are very unlikely to be in a third-party model's training data, provided your own training and fine-tuning data are cut off before them, and they have not been tuned against. Rotation keeps them from wearing out under repeated reads. More public benchmarks help external validity but stay exposed to contamination; stricter alpha alone does not address reuse.

## Lesson 9: Build it yourself: an eval harness that enforces the rules

An engineer wants to "just check" a tweak on the sealed set. One check looks harmless, but a hundred of them are lesson 1's best of 100, and nothing in a shared folder of scores stops the hundredth. Rules hold up in a team when code enforces them.

This lesson builds the pieces in short runnable Python: cluster and split the queries, a sealed set that refuses undeclared or over-budget reads and logs every read, a contamination check, and the final decision with a paired interval and Holm. Then it points outside the harness, to live traffic.

**Animation: The harness: who can see what**
1. Queries are normalized and clustered, then whole clusters go to dev or the sealed set, so paraphrases never straddle the split.
2. The team reads dev as often as it likes. The sealed set answers only declared comparisons, within a budget, and returns aggregates, never per-query scores.
3. Before a read counts, training data and prompts are checked for overlap with sealed queries.
4. A candidate that survives the decision goes to live traffic, the one query set that is fresh by construction.

**Step 1: cluster.** Normalize each query: lowercase it, strip punctuation, drop a few stop words and sort the words, so "reset router", "router reset" and "How to reset my router?" get the same key. Then merge pairs whose similarity passes a threshold. Below we use cosine similarity of character trigram counts (every run of 3 characters), which needs no model; embedding cosine catches paraphrases with few shared letters, at the cost of running an embedding model. Merging goes through union-find, so clusters are transitive: if A joins B and B joins C, all three end up together.

```
import re, math
from collections import Counter
STOP = {"how", "to", "do", "i", "my", "a", "an", "the", "for"}

def norm(q):        # lowercase, strip punctuation and stop words, sort
    toks = re.sub(r"[^\w\s]", " ", q.lower()).split()
    return " ".join(sorted(t for t in toks if t not in STOP))

def tri(s):
    s = f"  {s} "
    return Counter(s[i:i + 3] for i in range(len(s) - 2))

def cos(a, b):
    dot = sum(v * b[k] for k, v in a.items())
    return dot / math.sqrt(sum(v * v for v in a.values())
                           * sum(v * v for v in b.values()))

def clusters(qs, thr):
    parent = list(range(len(qs)))           # union-find
    def find(i):
        while parent[i] != i: i = parent[i]
        return i
    keys = [norm(q) for q in qs]
    vecs = [tri(k) for k in keys]
    for i in range(len(qs)):
        for j in range(i):
            if keys[i] == keys[j] or cos(vecs[i], vecs[j]) >= thr:
                parent[find(i)] = find(j)
    out = {}
    for i, q in enumerate(qs): out.setdefault(find(i), []).append(q)
    return list(out.values())

qs = ["reset router", "How to reset my router?", "router reset",
      "reset wifi router password", "change wifi password",
      "how do I change my wi-fi password", "cancel subscription",
      "how to cancel my subscription", "subscription cancel",
      "refund policy", "return an item for a refund", "track my order"]
for thr in (0.5, 0.6, 0.7):
    print(thr, [len(c) for c in clusters(qs, thr)])
```
*Output: 0.5 [6, 3, 1, 1, 1], then 0.6 [4, 2, 3, 1, 1, 1], then 0.7 [3, 1, 2, 3, 1, 1, 1] (cluster sizes per threshold).*

At 0.7 the clusters are the ones a person would draw: three router-reset phrasings, two wifi-password phrasings, three cancel-subscription phrasings, and four singletons. At 0.6, "reset wifi router password" (cosine 0.641 with "reset router") joins the router cluster; at 0.5 the router and wifi queries chain into one cluster of 6. Choose the threshold by reading sampled pairs just above and below it. Erring toward merging is the safer mistake: it only unbalances the split, while missed paraphrases leak. Trigrams missed "refund policy" against "return an item for a refund" (0.41), a pair an embedding model should catch. Then shuffle whole clusters into train, dev and sealed with a fixed seed, or split by time when queries carry timestamps.

```
import datetime, random
from scipy import stats

class SealedSet:
    def __init__(self, scores, budget=2):
        self._scores = scores        # {run_name: [per-query score]}, never returned
        self.budget, self.log = budget, []

    def read(self, who, hypothesis, a, b):
        if not hypothesis:
            raise PermissionError("declare the comparison before reading")
        if len(self.log) >= self.budget:
            raise PermissionError("read budget spent: rotate the sealed set")
        self.log.append((datetime.date.today().isoformat(), who, hypothesis, a, b))
        d = [y - x for x, y in zip(self._scores[a], self._scores[b])]
        lo, hi = paired_ci(d)
        p = float(stats.ttest_1samp(d, 0).pvalue)   # = paired t-test of b vs a
        return (round(sum(d) / len(d), 3),
                (round(float(lo), 3), round(float(hi), 3)), p)

def paired_ci(d, reps=10_000, seed=32):
    rng, n = random.Random(seed), len(d)
    m = sorted(sum(d[rng.randrange(n)] for _ in range(n)) / n
               for _ in range(reps))
    return m[int(0.025 * (reps - 1))], m[int(0.975 * (reps - 1))]
```
*The sealed set keeps per-query scores private, demands a declared hypothesis, logs every read and stops at the budget. It returns only aggregates: the mean difference, its bootstrap interval and the paired t-test p-value.*

**Animation: SealedSet.read: two reads accepted, then refusals**
1. Read 1 declares "V4 beats V0 on nDCG@10". The log is empty and the budget is 2, so the read is logged and only the mean difference, its bootstrap interval and the p-value come back.
2. Read 2, "V2 beats V0", is also declared and within budget: -0.006, (-0.029, 0.016), p 0.61. The budget is now used up.
3. Read 3, "V9 beats V0", is refused before any score is touched. The set must rotate to dev and a fresh sealed set take its place (lesson 3).
4. A debugging read with no hypothesis fails at the first check, whatever the budget. Nothing per-query ever leaves the object.

Two design choices carry the earlier lessons. Returning only an aggregate and its interval matters because per-query scores are the exact feedback the boosting attack of lesson 2 exploits. And the budget turns "read rarely" from advice into a limit that forces the rotation of lesson 3. For a leaderboard that many people submit to, the return line could apply the Ladder rule instead, showing a new value only on a clear improvement.

**Step 2: decontaminate.** GPT-3's authors (Brown et al., 2020) tried to cut out of their training data every 13-gram shared with a test or development set (a bug left some in), plus a 200-character window around it, where a gram is a lowercase, whitespace-delimited word without punctuation. For their overlap analysis they set n to the 5th percentile of each benchmark's example length, at least 8 and at most 13 words. Search queries are often shorter than 8 words, so for a short query the useful test is whether the whole normalized query appears in the training text. Beyond overlap, Sainz et al. suggest probing memorization: count a test example as extractable if the model generates it when prompted with the examples before it, and the GSM1k authors used a model's likelihood of generating the test items.

```
import re

def norm(text):
    return " ".join(re.sub(r"[^\w\s]", " ", text.lower()).split())

def overlaps(query, doc, n=8):
    q, doc = norm(query).split(), f" {norm(doc)} "
    if len(q) <= n:                       # short query: look for all of it
        return f" {' '.join(q)} " in doc
    return any(f" {' '.join(q[i:i + n])} " in doc
               for i in range(len(q) - n + 1))

sealed = ["How to cancel my subscription?",
          "router blinking orange after firmware update",
          "refund for a damaged item that shipped late"]
train_texts = [
    "Query: Router blinking ORANGE after firmware update. Answer: power-cycle it",
    "Query: change wifi password. Answer: open the admin page",
    "Users often ask how to cancel a plan or pause billing for a month."]
for q in sealed:
    hits = [i for i, t in enumerate(train_texts) if overlaps(q, t)]
    print(f"{q!r:50} {'LEAK in ' + str(hits) if hits else 'clean'}")
```
*Output: the first and third sealed queries are clean; "router blinking orange after firmware update" is a LEAK in training text 0, despite the different capitalization and punctuation.*

The check caught a sealed query pasted into a few-shot prompt, the most common leak in practice. It did not flag "how to cancel a plan" against "How to cancel my subscription?", which is a paraphrase rather than a copy; that is the job of an embedding similarity check against the sealed set, which the GSM1k paper lists next to n-gram filtering.

**Step 3: decide.** A worked run on the toy, one fixed seed: a baseline V0 and 30 variants, of which V4 is truly +0.05, V11 +0.03 and V23 +0.02. The team tunes on 150 dev queries, declares the top two by dev gain as the family, and reads each once on 300 sealed queries, applying Holm over the two.

```
import numpy as np
from sealed import SealedSet

def scores(rng, n, effects):            # the lesson 1 toy
    q = rng.normal(0, 0.15, n)
    w = rng.normal(0, 0.15, (len(effects), n))
    return np.clip(0.40 + q + w + np.array(effects)[:, None], 0, 1)

rng = np.random.default_rng(2031)
true = [0.0] * 31                       # 0 = baseline, 1..30 = variants
true[4], true[11], true[23] = 0.05, 0.03, 0.02
dev = scores(rng, 150, true)            # 150 dev queries, read freely
gain = dev[1:].mean(1) - dev[0].mean()
top2 = 1 + np.argsort(-gain)[:2]        # pre-declared before any read
for v in top2:
    print(f"V{v}: dev gain {gain[v-1]:+.3f}, true {true[v]:+.3f}")
sealed = scores(rng, 300, true)         # 300 sealed queries
S = SealedSet({f"V{i}": list(sealed[i]) for i in range(31)})
p = []
for v in top2:
    est, ci, pv = S.read("ana", f"V{v} beats V0 on nDCG@10", "V0", f"V{v}")
    p.append(pv)                        # aggregates only, no raw scores
    print(f"V{v}: sealed gain {est:+.3f}, 95% CI {ci}, p = {p[-1]:.4f}")
m = len(p)
for k, i in enumerate(np.argsort(p)):   # Holm over the family of 2
    ok = p[i] <= 0.05 / (m - k)
    print(f"Holm {k+1}: V{top2[i]} p={p[i]:.4f} vs {0.05/(m-k):.3f}",
          "reject" if ok else "stop")
    if not ok: break
try:
    S.read("ana", "V9 beats V0", "V0", "V9")
except PermissionError as e:
    print("refused:", e)
```
*Save the block above as sealed.py; scores() is the lesson 1 toy. Output, abridged: V4 dev +0.055, V2 dev +0.036; V4 sealed +0.047, CI (0.023, 0.071), p = 0.0001; V2 sealed -0.006, CI (-0.029, 0.016), p = 0.6119; Holm rejects V4 and stops at V2; the third read is refused.*

Dev picked V4 (+0.055 on dev, truly +0.05) and V2 (+0.036 on dev, truly null). That second pick is lesson 1's winner's curse in miniature: among 27 null variants one was bound to look like a gain on 150 queries. The sealed reads separate them: V4 gains +0.047 with interval [0.023, 0.071] and p = 0.0001, under Holm's first threshold 0.025; V2 gains -0.006 with interval [-0.029, 0.016] and p = 0.61, so Holm stops. A third read is refused. The decision is V4, with an honest estimate.

**Step 4: go outside the harness.** Every offline set, however well sealed, is a sample of past queries with judges' labels. The last check is live traffic, which is fresh by construction: an A/B test, or interleaving, which pairs the comparison within each user and query and so needs far fewer queries. The search evaluation basics course covers both, including team-draft interleaving and its sign test.

> **key:** Make the rules executable: split by cluster with a fixed seed, let the sealed set answer only declared comparisons within a budget and log every read, check training data and prompts for overlap, decide with a paired interval and a correction over the declared family, then confirm online.

**Quiz:** A harness hides sealed scores behind a read budget, but lets engineers print per-query sealed scores "for debugging" without spending budget. What is wrong?
A. Nothing: debugging output is not a decision, so it cannot bias anything
B. Per-query scores are exactly the feedback the boosting attack uses; tuning against them fits the sealed queries while the budget never moves
C. The bootstrap interval becomes too narrow when per-query scores are printed
D. The read log will run out of space

*Answer:* B. Per-query scores are exactly the feedback the boosting attack uses; tuning against them fits the sealed queries while the budget never moves. A team that looks at which sealed queries a variant fails and then fixes those queries is adapting to the sealed set, one query at a time. Lesson 2 showed that feedback alone can lift a public score from 0.5 to 0.9 with no real gain. Debug on dev; the sealed set should only ever return aggregates for declared comparisons.

**Quiz:** Your contamination check flags training text that shares an 8-gram with a sealed query. Most of your sealed queries are 3 to 5 words long. What follows?
A. The check is thorough, since 8-grams are stricter than 13-grams
B. Short queries are too short to leak, so no check is needed
C. Lower n to 1 so every shared word counts as a leak
D. An 8-gram check can never fire on a query shorter than 8 words, so also test whether the whole normalized query appears, and add an embedding check for paraphrases

*Answer:* D. An 8-gram check can never fire on a query shorter than 8 words, so also test whether the whole normalized query appears, and add an embedding check for paraphrases. An n-gram check needs at least n words in the query. Brown et al. sized n from the 5th percentile example length for this reason. Whole-query matching after normalization covers short queries, and embedding similarity covers paraphrases; flagging every shared word would mark almost everything.

## Sources

- [Dwork et al. 2015, Generalization in Adaptive Data Analysis and Holdout Reuse (Thresholdout; companion to the Science reusable holdout paper)](https://arxiv.org/abs/1506.02629)
- [Blum and Hardt 2015, The Ladder: A Reliable Leaderboard for Machine Learning Competitions](https://arxiv.org/abs/1502.04585)
- [Recht et al. 2019, Do ImageNet Classifiers Generalize to ImageNet?](https://arxiv.org/abs/1902.10811)
- [Roelofs et al. 2019, A Meta-Analysis of Overfitting in Machine Learning (NeurIPS)](https://papers.nips.cc/paper_files/paper/2019/hash/ee39e503b6bedf0c98c388b7e8589aca-Abstract.html)
- [Craswell et al. 2021, MS MARCO: Benchmarking Ranking Models in the Large-Data Regime](https://arxiv.org/abs/2105.04021)
- [Lin et al. 2021, Significant Improvements over the State of the Art? MS MARCO document leaderboard](https://arxiv.org/abs/2102.12887)
- [Sakai 2014, Statistical Reform in Information Retrieval? (SIGIR Forum)](http://sigir.org/files/forum/2014J/2014J_sigirforum_Article_TetsuyaSakai.pdf)
- [Fuhr 2017, Some Common Mistakes in IR Evaluation, and How They Can Be Avoided (SIGIR Forum)](https://sigir.org/wp-content/uploads/2018/01/p032.pdf)
- [Thakur et al. 2021, BEIR: zero-shot evaluation of IR models](https://arxiv.org/abs/2104.08663)
- [Sainz et al. 2023, NLP Evaluation in trouble: LLM data contamination](https://arxiv.org/abs/2310.18018)
- [Zhang et al. 2024, A Careful Examination of LLM Performance on Grade School Arithmetic (GSM1k)](https://arxiv.org/abs/2405.00332)
- [Jain et al. 2024, LiveCodeBench: contamination-free evaluation of LLMs for code](https://arxiv.org/abs/2403.07974)
- [Webber, Moffat, Zobel 2008, Statistical Power in Retrieval Experimentation (CIKM, abstract)](https://people.eng.unimelb.edu.au/ammoffat/abstracts/wmz08cikm.html)
- [Sakai 2016, Topic set size design (Information Retrieval Journal, open access)](https://link.springer.com/article/10.1007/s10791-015-9273-z)
- [Arabzadeh, Vtyurina, Yan, Clarke 2021, Shallow pooling for sparse labels](https://arxiv.org/abs/2109.00062)
- [Zobel 1998, How Reliable are the Results of Large-Scale Information Retrieval Experiments? (SIGIR)](https://www.cs.cornell.edu/courses/cs574/2002fa/assignments.org/zobel-sigir98.pdf)
- [Dehghani et al. 2021, The Benchmark Lottery](https://arxiv.org/abs/2107.07002)
- [Brown et al. 2020, Language Models are Few-Shot Learners (GPT-3; Appendix C on 13-gram decontamination)](https://arxiv.org/abs/2005.14165)
- [SciPy: scipy.stats.false_discovery_control (Benjamini-Hochberg)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.false_discovery_control.html)
- [statsmodels: multipletests (holm, fdr_bh)](https://www.statsmodels.org/stable/generated/statsmodels.stats.multitest.multipletests.html)
- [Smucker, Allan, Carterette 2007, A Comparison of Statistical Significance Tests for Information Retrieval Evaluation (CIKM)](https://doi.org/10.1145/1321440.1321528)
- [Zheng et al. 2023, Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (NeurIPS Datasets and Benchmarks)](https://arxiv.org/abs/2306.05685)
- [Thomas, Spielman, Craswell, Mitra 2024, Large Language Models can Accurately Predict Searcher Preferences (SIGIR)](https://arxiv.org/abs/2309.10621)
- [Clarke and Dietz 2024, LLM-based relevance assessment still can't replace human relevance assessment](https://arxiv.org/abs/2412.17156)
