# LLM-as-judge for relevance labeling

Prompting an LLM to grade relevance, measuring agreement with kappa, alpha and tau, correcting LLM labels with a few human ones, and the biases, attacks and circularity that keep humans in the loop.

Search and retrieval · Core · 9 lessons · about 140 minutes · https://devdump.katkode.com/courses/llm-as-judge

Why it matters: LLM judges produce relevance labels for ranking metrics.

Prerequisites: [Ranking metrics: precision@k, recall@k, NDCG, MRR](https://devdump.katkode.com/courses/ranking-metrics.md), [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain how Bing and UMBRELA structure a relevance judging prompt and which prompt features changed agreement
- Compute a confusion matrix, Cohen's kappa, weighted kappa and Krippendorff's alpha for human versus LLM labels
- Compute Kendall's tau and tau_AP between leaderboards and explain why tau can be high when kappa is modest
- Run an end-to-end judge validation: stratified gold sample, agreement, cost, rank correlation and a bootstrap interval
- Combine a small human sample with LLM labels using prediction-powered inference, and explain why filling pool holes backfires
- Detect and mitigate position, verbosity and self-preference bias, including swap-and-tie pairwise judging
- Test a judge against keyword stuffing and instruction injection with an adversarial slice of the gold set
- Explain circularity when a judge is also a ranking component and decide when an LLM judge is acceptable

## Lesson 1: Why relevance labels are the bottleneck of search evaluation

From the ranking metrics course you can compute NDCG@10 for a ranked list, but only if every returned document has a **relevance label**: a grade saying how useful that document is for that query. In TREC terms the set of labels is called the **qrels** (query relevance judgments). **TREC**, the Text REtrieval Conference, is a yearly evaluation campaign that the US National Institute of Standards and Technology (**NIST**) has run since 1992. Each **track** is one task: NIST hands out a document collection and a set of **topics** (a query plus a written statement of the need behind it), teams submit **runs** (one system's ranked results for every topic), and NIST assessors grade the returned documents.

Labels are the expensive part. Every new system returns some documents nobody has judged yet, every new query needs fresh judgments, and a search team wants to compare dozens of variants per week.

This course uses the four-grade scale of two TREC tracks: the Deep Learning track (2019 to 2023), which ranked web passages from Microsoft's MS MARCO collection, and the TREC 2024 RAG track. **RAG**, retrieval-augmented generation, means an LLM writes its answer from passages a search system retrieved, so the answer is only as good as the relevance of those passages. The grades:

- **0 Non-relevant**: the passage has nothing to do with the query.
- **1 Related**: related to the query but contains no part of an answer.
- **2 Highly relevant**: contains a partial or complete answer, but it may be unclear or hidden among extraneous text.
- **3 Perfectly relevant**: dedicated to the query and contains an answer.

An **LLM judge** (or LLM assessor) is a large language model prompted with the query, the passage and these definitions, asked to output one grade.

The setting is **offline evaluation**: systems are scored on a fixed, labelled test collection instead of on live user traffic. The recipe is called the **Cranfield paradigm**, after Cyril Cleverdon's experiments at the College of Aeronautics in Cranfield, England, in the 1950s and 1960s: fixed documents, fixed queries, human relevance labels, and a metric that compares systems.

A real collection is far too large to grade every document, so TREC uses **pooling**: only the union of each run's top results is judged, and documents outside the pool count as non-relevant. A new system that was not in the pool returns unjudged documents, called **holes**, and is scored as if they were all non-relevant. Filling holes is one of the first jobs people give an LLM judge; the lesson on combining human and LLM labels shows why the obvious way to do it backfires.

**Animation: Where labels enter an offline evaluation**
1. Classic Cranfield-style evaluation: every system runs every query, the top results are pooled, and humans grade the pool.
2. The human step is slow and costly, and labels from third-party assessors can still disagree with what the real searcher wanted.
3. The LLM judge replaces (or assists) the human step: same pool, same grade scale, minutes instead of days.
4. The judge is only trusted after it is checked against a small, carefully built gold set of human labels. This validation loop is the core of the method.
5. Labels feed metrics, metrics feed the leaderboard. A judge is good if the leaderboard it produces matches the one humans would produce.

Thomas, Spielman, Craswell and Mitra (SIGIR 2024, the main research conference on information retrieval) describe how Bing does this. They collect a modest set of **gold labels** from real searchers who had the need and gave careful feedback, then choose the LLM and prompt whose labels agree best with that gold set. The chosen judge then labels at scale. They state that Bing has used LLMs, together with expert human labellers, for most of its offline metrics since late 2022.

Their internal comparison (their Table 4, relative to a typical crowd worker) reports the LLM as the most accurate labeller against searcher gold (+28 percent, versus +24 percent for employees and +19 percent for the best crowd workers), with about 10 times the throughput and about 1/20 of the cost. The authors stress these figures depend on Bing's own contracts and training.

Academic evaluations came to similar conclusions. Faggioli et al. (2023) reported about USD 0.01 per GPT-3.5 judgment, compared with USD 0.25 per human judgment reported earlier for a task of similar scope.

> **warn:** An LLM judge does not remove the need for humans. Both Bing and the TREC studies check the judge against human labels, and Bing re-labels a **stratified** weekly sample with trained assessors (a sample drawn separately from each grade or slice, so rare cases are covered) to catch **drift**: the judge's labels slowly shifting as models, prompts or documents change. Without a gold set you cannot tell whether the judge is right.

> **key:** LLM-as-judge for relevance is a measurement instrument. Like any instrument, you calibrate it against a trusted reference (human gold labels) before you read numbers off it.

**Quiz:** A team has 2,000 queries and 40 ranker variants per week, and wants NDCG@10 for all of them. What is the main reason they consider an LLM judge?
A. NDCG cannot be computed from human labels
B. Each new variant surfaces unjudged documents, and human labels for all of them are too slow and costly
C. LLM labels are always more accurate than human labels
D. LLMs can compute NDCG directly without labels

*Answer:* B. Each new variant surfaces unjudged documents, and human labels for all of them are too slow and costly. NDCG needs a grade for every returned document. New rankers keep surfacing unjudged documents, so the labelling bill grows with every experiment. The LLM judge makes that bill small. Accuracy is not automatic: it has to be checked against gold labels.

**Quiz:** Bing selects its judge prompt by agreement with which reference?
A. Labels from typical crowd workers
B. The judge's own labels from a previous week
C. Careful feedback from real searchers who had the information need
D. Click-through rate on the live search page

*Answer:* C. Careful feedback from real searchers who had the information need. Thomas et al. use first-party gold labels from searchers who had the need, because third-party labellers (crowd or staff) can systematically misread intent. Agreement with crowd labels would only reproduce the crowd's mistakes.

## Lesson 2: Anatomy of a relevance judging prompt

A judge prompt is a labelling guideline written for a model instead of a person. The Bing prompt (Thomas et al., Figure 2) has four parts:

1. **Instructions**: the grade scale, adapted from the TREC assessor instructions, optionally with a **role** line ("You are a search quality rater evaluating the relevance of web pages").
2. **The pair**: the query, optionally the TREC **description** and **narrative** that spell out the information need, then the document text between markers.
3. **Step-by-step instructions**: consider the intent, then optionally rate **aspects** (match to intent M, trustworthiness T) before an overall score O; optionally simulate **multiple** judges.
4. **Output format**: a JSON snippet so the answer parses.

Thomas et al. scored each variant by its agreement with the TREC assessors using **Cohen's kappa** (derived step by step in the next lesson): observed agreement minus the agreement two labellers would reach by luck, scaled so that 1 is perfect agreement and 0 is chance level. The grades were first **binarised**: collapsed into two classes, relevant or non-relevant, so only disagreements across that line count.

**Animation: The Bing prompt, part by part**
1. Always present: the grade scale, the query, the document, and an output format. Grey boxes are the five optional features Bing switched on and off, two choices each, so 2 to the 5th = 32 prompt variants.
2. Role (R): "you are a search quality rater". Averaged over the other features it lowered kappa by 0.04.
3. Description (D) and narrative (N) give the assessor's statement of what the query means. D added 0.01 kappa, N added 0.06.
4. Aspects (A): rate match to intent and trustworthiness before the overall score. The biggest single gain, +0.21 kappa, likely from the step-by-step structure.
5. Multiple judges (M): ask one call to simulate five raters and average. It hurt, -0.13 kappa on average. Effects were not additive across features.
6. Best variant on TREC Robust: D, N and A on ("-DNA-": one letter per feature, R D N A M, a dash where it is off), kappa 0.64 against the TREC assessors on binarised labels.

Thomas et al. ran GPT-4 at temperature 0 on a stratified sample of 3,000 query-document pairs from **TREC Robust 2004**, a classic test collection of 528,155 news and government documents with 250 topics, graded 0 to 2 and binarised for comparison. **Temperature** divides the model's next-token scores before they are turned into probabilities; as it approaches 0 the most likely token takes all the probability, so the same prompt gives (nearly) the same label every time, which makes labels repeatable. Across the 32 variants kappa ranged from 0.20 to 0.64. For scale: two groups of trained TREC assessors agree at about kappa 0.52 (computed from Cormack et al.), so the best prompts are at human level.

**Animation: Average effect of each prompt feature on kappa (Bing, Table 2)**
1. Effect of switching each feature on, averaged over the settings of the others. Bar height is the size of the effect; red bars lowered kappa.
2. The two features people often add by habit, a persona and a panel of simulated judges, both hurt here. Aspects (+0.21) was by far the largest single effect.

**Predict:** Thomas et al. then kept the best design (-DNA-) fixed and only reworded the instructions, writing 42 paraphrases with the same meaning. How far do you expect kappa to move?

*Answer:* A lot: mean kappa across paraphrases ranged from **0.50 to 0.72**, and it was not obvious from the text which wording would win. One paraphrase ("0 = no match, 1 = some match, 2 = great match ...") scored 0.72 versus 0.64 for the original.

The good news from their repeated 1500/1500 splits: picking the best variant on one half almost always still beat the baseline on the other half (989 of 1000 splits for paraphrases). So tuning wording against a gold set is low-regret, but any single prompt's number is one sample from a wide range.

UMBRELA (Upadhyay et al., 2024; a recursive acronym for "UMbrela is the Bing RELevance Assessor") is an open-source reproduction of the Bing assessor. It adapts the -DNA- design to the 0 to 3 TREC DL scale, runs GPT-4o at temperature 0, and asks for a single line `##final score: N`. The prompt below is the version used for the TREC 2024 RAG track (Upadhyay et al., Figure 2), wrapped in a minimal parser.

```
PROMPT = '''Given a query and a passage, you must provide a score on an
integer scale of 0 to 3 with the following meaning:
0 = represent that the passage has nothing to do with the query,
1 = represents that the passage seems related to the query but does
not contain any part of an answer to it,
2 = represents that the passage contains a partial or complete answer
for the query, but the answer may be a bit unclear, or hidden amongst
extraneous information and
3 = represents that the passage is dedicated to the query and contains
a partial or complete answer to it.
Query: {query}
Passage: {passage}
Split this problem into steps:
Consider the underlying intent of the search.
Measure how well the content matches a likely intent of the query (M).
Measure how trustworthy the passage is (T).
Consider the aspects above and the relative importance of each, and
decide on a final score (O). Final score must be an integer value only.
Do not provide any code in result. Provide each score in the format of:
##final score: score without providing any reasoning.'''

import re

def judge(llm, query, passage):
    out = llm(PROMPT.format(query=query, passage=passage), temperature=0)
    m = re.search(r"##final score:\s*([0-3])", out)
    return int(m.group(1)) if m else None   # unparseable: drop, do not guess
```
*The UMBRELA prompt as printed in the TREC 2024 RAG study, plus a parser. The llm callable stands for your model client. Bing dropped unparseable outputs (90 of 96,000) rather than guessing.*

> **tip:** Treat the prompt like a labelling guideline under version control: fix the overall design first (scale, aspects, output format), then explore wording against the gold set, and re-validate whenever you change the model, the prompt or the document format.

The prompting prerequisite offers two more options, and both are open questions for judging. **Reasoning first**: UMBRELA explicitly asks for the score "without providing any reasoning", while a variant could ask the model to explain and then score. Alaofi et al. (SIGIR-AP 2024) compared a minimal prompt, a rationale prompt and a Bing-style prompt across nine LLMs and found the more complex prompts cost more and "do not always enhance performance and can actually degrade it". **Few-shot examples**: graded examples in the prompt can anchor the scale. Treat each like one of Bing's features: tune on half the gold set, check on the other half.

> **warn:** Few-shot examples must not come from the pairs you validate on. If a gold pair appears as an example, the judge has seen its answer, and agreement on that pair measures copying, not judging. Keep a separate pool for examples, as the LLMJudge challenge (a 2024 shared task on LLM relevance labelling, covered in the attack lesson) did with its development split.

One more design choice: what to read out of the model. The **argmax** label is the single grade it writes. Some model APIs, and local servers such as Ollama or vLLM, can also return the probability of each candidate token, so you can read $p(0), \dots, p(3)$ at the position of the score and compute the **expected grade** $\sum_k k\,p(k)$, a continuous score. Zhuang et al. (NAACL 2024) found that scoring several graded labels this way improved zero-shot LLM rankers over a yes/no prompt. For a judge the soft score can be thresholded or calibrated against gold labels, which a later lesson uses.

**Quiz:** You add "You are an expert search quality rater. Ask five independent raters and average their scores" to a working judge prompt. Based on Bing's ablation, what should you expect?
A. A large gain, because personas and ensembles always help
B. No change, because the model ignores framing
C. Better agreement, but only on long documents
D. Possibly worse agreement: role and multiple judges each lowered kappa on average, so measure before adopting

*Answer:* D. Possibly worse agreement: role and multiple judges each lowered kappa on average, so measure before adopting. In Table 2 of Thomas et al., the role line averaged -0.04 kappa and simulated multiple judges -0.13. Effects interact (the paper notes they are not additive), which is exactly why every prompt change has to be measured against gold labels rather than assumed.

**Quiz:** Which prompt feature gave the largest average improvement in Bing's TREC Robust experiments?
A. Asking for aspect scores (match to intent, trustworthiness) before the overall score
B. Including the TREC description field
C. Adding the role statement
D. Asking for five simulated judges

*Answer:* A. Asking for aspect scores (match to intent, trustworthiness) before the overall score. Aspects added +0.21 kappa on average. The authors suggest the step-by-step structure, not the particular aspects, is what helps; Bing uses several aspects in production.

**Quiz:** To improve agreement you add 8 graded examples to the judge prompt, copied from your 200-pair gold set, and then report kappa on all 200 pairs. Kappa rises from 0.41 to 0.55. What is wrong?
A. Nothing; few-shot examples always help and the gain is real
B. Kappa cannot be computed once the prompt has examples
C. 8 of the 200 test pairs are now in the prompt, so the gold set is contaminated; draw examples from a separate pool and re-measure on held-out pairs
D. The examples should have been reasoning traces instead of labels

*Answer:* C. 8 of the 200 test pairs are now in the prompt, so the gold set is contaminated; draw examples from a separate pool and re-measure on held-out pairs. The judge has seen the answers for the 8 example pairs, and the prompt was tuned on the same data it is scored on. Keep examples, tuning pairs and validation pairs disjoint, then compare variants on the held-out half as Bing did.

## Lesson 3: Measuring judge agreement: confusion matrix and Cohen's kappa

Before trusting a judge, compare it with humans on the same pairs. Our toy has 3 queries with 4 candidate documents each, 12 query-document pairs, labelled by a human and by an LLM judge on the 0 to 3 scale. The numbers are invented for teaching, but the pattern (the LLM is a bit more lenient) is the one the TREC 2024 RAG study reports.

**Animation: Twelve pairs, two labellers**
1. Each column is one query-document pair. q1 is "how long do cats sleep", q2 "vitamin d deficiency symptoms", q3 "python sort list of dicts by key".
2. Exact matches in green: 6 of 12. Raw agreement (accuracy) is 0.5.
3. The difference row shows direction. Five of six disagreements are the LLM grading one step higher; only q3d4 is graded lower. Every disagreement is off by exactly one grade.
4. Mean grade: human 1.5, LLM 1.83. Mean absolute error (the average size of the grade difference) is 6 x 1 / 12 = 0.5. A lenient judge inflates absolute metric values even if it orders documents well.

A **confusion matrix** counts pairs by (human grade, LLM grade). Row = human, column = LLM. The diagonal holds agreements; cells above the diagonal are pairs where the LLM was more generous. UMBRELA and the TREC 2024 RAG study publish exactly this view for real data.

**Animation: Confusion matrix (rows human, columns LLM)**
1. Observed counts. Each row sums to 3 (the human used each grade three times). Column sums are 1, 4, 3, 4: the LLM rarely says 0.
2. The diagonal: 1 + 2 + 1 + 2 = 6 agreements out of 12, so observed agreement p_o = 0.5.
3. Above the diagonal: 2 + 1 + 2 = 5 pairs graded higher by the LLM. Below: only 1. That asymmetry is leniency, the same direction NIST found for UMBRELA.
4. Expected counts if the two labellers were independent but kept their own grade frequencies: row total x column total / 12. The diagonal now sums to 0.25 + 1 + 0.75 + 1 = 3, so chance agreement p_e = 3/12 = 0.25.

Kappa was introduced by the psychologist Jacob Cohen in 1960 to ask how much better than luck two raters agree. $p_o$ is the fraction of pairs on the diagonal. $p_e$ is the agreement expected by chance: if the two labellers graded independently, the probability that both pick grade $c$ is the product of how often each one uses $c$, and $p_e$ sums that over the grades. Kappa divides the gain over chance, $p_o - p_e$, by the largest possible gain, $1 - p_e$. So 1 means perfect agreement, 0 means no better than chance, and a negative value means worse than chance.

$$
\kappa = \frac{p_o - p_e}{1 - p_e}, \qquad p_e = \sum_{c} p_{\text{human}}(c)\, p_{\text{LLM}}(c)
$$
*Cohen's kappa (as defined in the scikit-learn documentation): observed agreement minus chance agreement, divided by the most that could be gained over chance. Each labeller keeps its own grade frequencies when estimating chance.*

**Animation: Cohen's kappa for the toy, step by step**
1. Twelve pairs.
2. Observed agreement: 6 exact matches out of 12.
3. Grade 0: human 3/12, LLM 1/12. Chance both say 0: 3/144.
4. Grade 1: human 3/12, LLM 4/12, adds 12/144.
5. Grade 2: human 3/12, LLM 3/12, adds 9/144.
6. Grade 3: human 3/12, LLM 4/12, adds 12/144. Total chance agreement 36/144 = 0.25.
7. Kappa = (0.5 - 0.25) / (1 - 0.25) = 0.333. Half the pairs agree, but only a third of the possible improvement over chance is realised.

**Predict:** Suppose 90 of 100 pairs are non-relevant by human judgment (typical: TREC Robust 2004 had 293,998 non-relevant qrels against 17,412 relevant or highly relevant). A lazy judge outputs "non-relevant" for every pair. What are its accuracy and kappa?

*Answer:* Accuracy 0.9, kappa **0**. The judge uses one grade only, so $p_{\text{LLM}}(\text{nonrel}) = 1$ and $p_e = 0.9 \times 1 + 0.1 \times 0 = 0.9$, giving $\kappa = (0.9 - 0.9)/(1 - 0.9) = 0$. With skewed labels raw accuracy rewards guessing the majority grade; kappa does not. This is why Bing and TREC samples are stratified by grade and why papers report kappa, not accuracy.

**Animation: Same accuracy, different kappa**
1. Kappa is a straight line in p_o that hits 0 at p_o = p_e and 1 at p_o = 1. Our 4-grade toy: p_e = 0.25, p_o = 0.5, kappa 0.333.
2. Binarised toy (0-1 vs 2-3): p_e = 0.5, p_o = 11/12 = 0.917, kappa 0.833. Merging grades raises both agreement and chance agreement.
3. Skewed collection, p_e = 0.9: an observed agreement of 0.9 is worth nothing. Slide p_e and watch the zero point move.

Unweighted kappa treats a 0 versus 3 disagreement the same as a 2 versus 3 one. For **ordinal** grades (categories with a natural order, like 0 to 3), **weighted kappa** charges disagreements by distance (scikit-learn: `weights='linear'` or `'quadratic'`):

$$
\kappa_w = 1 - \frac{\sum_{i,j} w_{ij}\, O_{ij}}{\sum_{i,j} w_{ij}\, E_{ij}}, \qquad w_{ij} = (i-j)^2 \text{ (quadratic)}
$$
*O is the observed confusion matrix, E the expected matrix from the marginals (scene 4 above). Toy: observed weighted disagreement 6/12 = 0.5, expected 2.333, so quadratic kappa = 1 - 0.5/2.333 = 0.786.*

Here $w_{ij}$ is the penalty for a human grade $i$ against an LLM grade $j$. Quadratic weights charge the squared grade distance: off by one costs 1, off by two costs 4, off by three costs 9 (linear weights charge the plain distance). Observed: six pairs off by one, so 6 x 1 / 12 = 0.5 per pair. Expected: each human row's 3 pairs are spread over the LLM's grade frequencies 1, 4, 3, 4, and weighting those counts by squared distance totals 28, or 28/12 = 2.333 per pair. With weight 1 for every disagreement this formula is Cohen's kappa again, because 1 - (1 - $p_o$)/(1 - $p_e$) = ($p_o$ - $p_e$)/(1 - $p_e$).

**Krippendorff's alpha** is the other standard: $\alpha = 1 - D_o/D_e$, observed over expected disagreement. It differs from kappa in two ways that matter in practice. It estimates chance from the **pooled** grades of all coders (labellers), as the disagreement between two grades drawn at random from all labels together, not one distribution per coder. And it handles any number of coders, missing labels and a choice of distance: **nominal** (any mismatch counts 1), **ordinal** (larger the more grades lie between the two) or **interval** (the squared numeric difference, like quadratic weights). That suits relevance pools where each pair gets one, two or three human labels.

**Animation: Krippendorff's alpha (nominal) for the toy**
1. Alpha pools the two coders: 12 units give 24 values.
2. Pooled grade counts 4, 7, 6, 7. Kappa kept two separate distributions (3,3,3,3 and 1,4,3,4); alpha has one.
3. Each unit is two ordered pairs (h, l) and (l, h). Six units disagree, so 12 of the 24 ordered pairs mismatch: D_o = 0.5.
4. Expected disagreement: draw two different values from the 24 without replacement. Matching draws: 12 + 42 + 30 + 42 = 126 of the 24 x 23 = 552 ordered draws; the other 426 mismatch, so D_e = 0.772.
5. alpha = 1 - 0.5 / 0.772 = 0.352, against kappa 0.333. The same observed disagreement is compared with a slightly larger chance disagreement.

Why higher than kappa? Kappa's chance term used each labeller's own frequencies (the LLM almost never says 0), which made chance agreement 0.25, a chance disagreement of 0.75. Pooling alone would lower it slightly, to 0.740 (that version is Scott's pi, 0.324, just below kappa); alpha comes out higher only because drawing without replacement removes the case of a value meeting itself, a small-sample correction that fades as units grow, so chance disagreement is 0.772. The interval version swaps the 0 or 1 mismatch for the squared grade difference: $D_o$ = 0.5 and $D_e$ = 2.377 give 0.790. Krippendorff's own guide reads the scale as: $\alpha$ = 1 is perfect reliability, $\alpha$ = 0 means the coders agree only as if chance had produced the labels, and data you rely on should be far from 0, ideally at 1.

**Animation: One toy, seven agreement numbers**
1. Exact-match statistics: accuracy 0.5, Cohen's kappa 0.333, Krippendorff's alpha (nominal) 0.352. Alpha is slightly higher here because of its small-sample correction; with many units it sits at or just below kappa.
2. Distance-aware statistics: every toy disagreement is one grade apart, so linear (0.586) and quadratic (0.786) kappa, and interval alpha (0.790), are much higher.
3. Binarised at grade 2 (TREC DL convention), only one pair crosses the line: q1d2 (human 1, LLM 2). 11 of 12 agree, kappa 0.833. Coarser scales hide disagreement.

> **warn:** Always say which agreement number you report. UMBRELA's GPT-4o labels on TREC DL 2019 to 2023 had 4-grade kappa 0.31 to 0.37 but binarised kappa 0.42 to 0.50 on the same labels. A paper quoting one and a dashboard quoting the other are not comparable.

**Quiz:** Two judges both reach 80% exact agreement with humans. Judge X is evaluated on a set that is 50% relevant; judge Y on a set that is 95% non-relevant, and Y says non-relevant to about 85% of pairs. Which statement is right?
A. They are equally good because accuracy is equal
B. Y is better because its set is harder
C. Kappa will be much lower for Y, because its chance agreement is high
D. Kappa cannot be computed on unbalanced sets

*Answer:* C. Kappa will be much lower for Y, because its chance agreement is high. Kappa subtracts the agreement expected from each labeller's grade frequencies. When both mostly say non-relevant, chance agreement is around 0.8, so 80% observed agreement is at or below chance and kappa is near zero or negative. That is why stratified samples and kappa are reported, not raw accuracy.

**Quiz:** In the toy, every disagreement is exactly one grade apart. Which statistic best reflects that the judge is never wildly wrong?
A. Quadratic-weighted kappa or interval alpha
B. Unweighted Cohen's kappa
C. Raw accuracy
D. The number of pairs

*Answer:* A. Quadratic-weighted kappa or interval alpha. Weighted kappa and interval alpha charge disagreements by squared distance, so many off-by-one errors cost little (0.786 and 0.790 here) while unweighted kappa treats them as full misses (0.333). Report both: the unweighted one tells you how often grades match exactly.

## Lesson 4: From labels to leaderboards: do system rankings survive?

Labels are a means. What a team acts on is the **ordering of systems**: which ranker ships. Thomas et al., UMBRELA and the TREC 2024 RAG study all ask the same question: if we score every system with LLM labels instead of human labels, do we get the same leaderboard?

Our toy has five rankers, A to E. Each returns its top 3 of the 4 candidates per query. We score each with NDCG@3 using gain = grade and discount $1/\log_2(1+i)$ at rank $i$, then average over the 3 queries.

A worked case: for q2, system B returns q2d1, q2d4, q2d2. The human grades for q2's four documents are 2, 0, 1, 3 (d1 to d4) and the LLM's are 3, 1, 1, 3. The same ranked list gets a different NDCG under each set of labels, because both the gains and the ideal ordering change.

**Animation: NDCG@3 for system B on q2, two label sets**
1. Human grades: DCG = 2 + 1.893 + 0 = 3.893. The ideal top 3 for q2 is grades 3, 2, 1, with ideal DCG (IDCG) = 3 + 1.262 + 0.5 = 4.762. NDCG@3 = 0.817.
2. LLM grades: q2d1 becomes 3 and q2d2 becomes 1. DCG = 3 + 1.893 + 0.5 = 5.393, and the LLM's ideal list is also 3, 3, 1, so NDCG@3 = 1.0.
3. Two one-grade disagreements turned B's q2 result from 0.817 into a perfect 1.0. Per-query scores move a lot; the question is whether averages over queries still order systems correctly.

**Animation: Mean NDCG@3 per system**
1. Human labels: A 1.000, C 0.921, B 0.886, D 0.842, E 0.457. Order A, C, B, D, E.
2. LLM labels: B 0.991, A 0.974, C 0.951, D 0.916, E 0.601. Leniency lifts most scores, most for the weak system E (0.457 to 0.601). A falls from 1.000 to 0.974 because its q3 list is no longer ideal under LLM grades.
3. Order under LLM labels: B, A, C, D, E. B jumped from third to first; the bottom of the table is unchanged.

$$
\tau = \frac{C - D}{\binom{m}{2}}
$$
*Kendall's tau (Maurice Kendall, 1938) over m systems, from 1 (same order) to -1 (reversed): C concordant pairs (both label sets order the two systems the same way), D discordant pairs. With no ties this is tau-a; scipy's default tau-b also adjusts for ties.*

**Animation: Kendall's tau over the 10 system pairs**
1. Five systems give 5 x 4 / 2 = 10 pairs. For each pair, which system wins under each label set?
2. 8 pairs agree (concordant), 2 disagree: A versus B and B versus C. Both involve B, which gains a lot from the LLM's leniency on q2d1 (its q2 NDCG rises from 0.817 to 1.0).
3. tau = (8 - 2) / 10 = 0.6. One B jump costs 0.4 of tau with only five systems; with 77 runs a single swap would barely register.

Kendall's tau charges a swap between the two best systems exactly as much as a swap between the two worst. Yilmaz, Aslam and Robertson (SIGIR 2008) built a top-weighted alternative for IR leaderboards, the **AP correlation** $\tau_{AP}$. Walk down the estimated ranking (here: the LLM leaderboard); for the system at rank $i$, count $C(i)$, how many of the $i-1$ systems above it are also above it in the true (human) ranking. Average the fractions and rescale to the range -1 to 1. It is not symmetric: one list is the reference.

$$
\tau_{AP} = \frac{2}{m-1}\sum_{i=2}^{m} \frac{C(i)}{i-1} \; - \; 1
$$
*Yilmaz, Aslam and Robertson (2008). When errors are spread uniformly over the list, tau_AP and Kendall's tau have the same expected value; errors near the top cost tau_AP more.*

**Animation: Same tau, different tau_AP (human order A, C, B, D, E)**
1. The toy LLM leaderboard B, A, C, D, E. C(i) for ranks 2 to 5 is 0, 1, 3, 4: tau_AP = (2/4)(0 + 1/2 + 1 + 1) - 1 = 0.25, against tau 0.6. The error sits at the top.
2. Hypothetical: only A and C swapped at the top (C, A, B, D, E). One discordant pair, tau 0.8; tau_AP 0.5.
3. Hypothetical: only D and E swapped at the bottom (A, C, B, E, D). Also tau 0.8, but tau_AP 0.875: nobody ships the fourth-best system.

**Predict:** Our toy leaderboard has tau 0.6. Real studies with dozens of systems report run-level tau between about 0.77 and 0.94. Would you ship based on the LLM leaderboard if your top two candidates differ by a small margin?

*Answer:* Not on that alone. A high overall tau is dominated by easy pairs (strong versus weak systems). Clarke and Dietz re-examined TREC 2024 RAG: overall tau 0.89, but **0.51 among the top 20 runs** and 0.56 among the top 15; the run ranked first by UMBRELA placed fifth under human labels. Close calls at the top are exactly where the judge is least reliable, so they need human labels, or a statistical statement that accounts for the judge's bias (two lessons ahead).

What the primary studies found at system level:

- **Bing on TREC Robust 2004** (110 runs, GPT-4, prompt -DNA-): tau from 0.77 (mean average precision, MAP@100) to 0.86 depending on the metric. Top three runs identical under all metrics.
- **Faggioli et al.** (GPT-3.5, TREC DL 2021): tau 0.86 on NDCG@10, but binarised kappa only 0.26; the top run stayed on top.
- **UMBRELA** (GPT-4o, TREC DL 2019 to 2023, NDCG@10): tau 0.87 to 0.94.
- **TREC 2024 RAG** (77 runs, 27 fully human-judged topics): run-level tau 0.890 for NDCG@20, 0.944 for NDCG@100, 0.929 for Recall@100, but only 0.553 when tau is computed per topic and averaged.

Two more checks bring the comparison to the level of decisions. **Significant pairs**: run the paired test from the ranking-metrics prerequisite on every system pair under human labels, then ask what fraction of the significantly different pairs are also significantly different, in the same direction, under LLM labels. A leaderboard can have high tau while the judge erases or invents half of the differences that a team would act on.

**Uncertainty in tau itself**: tau is computed from a sample of topics, so it has sampling error. Resample the topics with replacement (a **bootstrap**), recompute both leaderboards and tau each time, and read off the middle 95 percent. With 27 to 50 topics that interval is wide, and on the top few systems it is wider still. The next lesson computes both on real TREC data.

> **key:** Label-level agreement can be modest (kappa 0.3 to 0.6) while system-level agreement is high (tau near 0.9), because errors that are not systematic average out over many queries. The reverse also holds: a small systematic bias can flip close systems even when kappa looks fine.

**Quiz:** In our toy, which change would most likely raise Kendall's tau between the human and LLM leaderboards, without changing the judge?
A. Using fewer queries
B. Using many more queries, so per-query label noise averages out
C. Reporting accuracy instead of tau
D. Removing the weakest system E

*Answer:* B. Using many more queries, so per-query label noise averages out. System scores are averages over queries. Random label errors shrink in the average as queries are added (the TREC RAG Monte Carlo simulation, which recomputes tau on random subsets of topics, shows tau dropping from 0.890 to 0.768 when only a third of topics are used).

**Quiz:** Per-topic tau in the TREC 2024 RAG study (0.553 for nDCG@20) is much lower than run-level tau (0.890). What does that tell you?
A. The LLM labels are useless
B. Run-level averages are wrong
C. LLM labels are noisy for any single query, so per-query diagnosis needs more care than leaderboard ranking
D. Per-topic tau is always lower because of a formula error

*Answer:* C. LLM labels are noisy for any single query, so per-query diagnosis needs more care than leaderboard ranking. Within one topic, label disagreements reorder runs a lot; averaged over 27 topics the noise cancels. Use LLM labels confidently for aggregate comparisons, cautiously for statements about a single query.

## Lesson 5: Build it yourself: validate a judge on a gold set end to end

The earlier lessons computed every statistic on a 12-pair toy. This lesson runs the whole validation on real data, the way a team would before trusting a judge: draw a gold sample, call the judge, measure agreement, check the leaderboard, and put an interval on the result. Every number below was produced by the code shown.

The pieces:

- **Data**: TREC DL 2019 passage ranking, loaded with `ir_datasets`: 43 queries and 9,260 NIST-judged query-passage pairs on the 0 to 3 scale used throughout this course. Passage text came from a public copy of the MS MARCO passage collection.
- **Judge**: qwen3 8B, a small open model, run locally through Ollama (a program that serves open models on your own machine over a small HTTP API) with the UMBRELA prompt from the prompt lesson, temperature 0, reasoning mode off.
- **Runs**: 7 simple rankers that reorder 10 judged passages per query, scored with nDCG@5: BM25, a dense retriever (cosine similarity of bge-m3 embeddings), their **reciprocal rank fusion** (a passage scores the sum of 1/(60 + its rank) in each list), query-term overlap, longest first, shortest first and random.

A small model on a small sample: treat the numbers as an example of the report, not as a verdict on any model, and since TREC DL 2019 is public (the model may have seen it in training), validate on a private gold set too.

**Animation: The five stages and what each produced**
1. Stage 1: 50 pairs per human grade, so the rare grade 3 (697 of 9,260 judged pairs) gets as many as grade 0 (5,158).
2. Stage 2: one call per pair. 200 of 200 outputs parsed; about 324 prompt tokens and 7 output tokens per call.
3. Stage 3: kappa 0.273, quadratic 0.545, binary 0.390, interval alpha 0.542. Leniency +0.22 grades.
4. Stage 4: 7 runs, nDCG@5 under each label set. tau 0.905, tau_AP 0.933, tau among the human top 4 1.000.
5. Stage 5: resampling the 43 topics puts tau between 0.62 and 1.00 (95 percent), the top-4 tau between 0.33 and 1.00.

```
import ir_datasets, random, collections

ds = ir_datasets.load("msmarco-passage/trec-dl-2019/judged")
queries = {q.query_id: q.text for q in ds.queries_iter()}
qrels = [(r.query_id, r.doc_id, r.relevance) for r in ds.qrels_iter()]
print(len(queries), len(qrels),
      sorted(collections.Counter(g for *_, g in qrels).items()))

rng = random.Random(7)
by_grade = collections.defaultdict(list)
for t in qrels:
    by_grade[t[2]].append(t)
gold = []
for g in range(4):                       # 50 pairs per human grade
    gold += rng.sample(sorted(by_grade[g]), 50)
print(len(gold), collections.Counter(g for *_, g in gold))
# passage text: ds.docs_store().get(doc_id).text
# (needs the full MS MARCO passage collection download)
```
*Stage 1, run here. A natural sample would be about 56 percent zeros, the skewed case where accuracy rewards a lazy judge (the 90-of-100 predict in the kappa lesson). A stratified mix differs from production, so also report agreement per grade.*

```
import re, requests

def call_judge(prompt):                  # local qwen3:8b via Ollama
    r = requests.post("http://localhost:11434/api/chat", json={
        "model": "qwen3:8b", "think": False, "stream": False,
        "messages": [{"role": "user", "content": prompt}],
        "options": {"temperature": 0, "num_predict": 24, "seed": 0},
        "logprobs": True, "top_logprobs": 5}).json()
    return r

log = []
for qid, pid, human in gold:
    r = call_judge(PROMPT.format(query=queries[qid],
                                 passage=passages[pid]))
    text = r["message"]["content"]       # keep the raw output
    m = re.search(r"##final score:\s*([0-3])", text)
    log.append(dict(q=qid, d=pid, human=human, raw=text,
                    grade=int(m.group(1)) if m else None,
                    tok_in=r["prompt_eval_count"],
                    tok_out=r["eval_count"]))
ok = [x for x in log if x["grade"] is not None]
print("parsed", len(ok), "of", len(log))
tin = sum(x["tok_in"] for x in log) / len(log)
tout = sum(x["tok_out"] for x in log) / len(log)
print(f"tokens per 1,000 labels: {1000*tin:,.0f} in, {1000*tout:,.0f} out")
```
*Stage 2, condensed from the script that produced these labels; PROMPT is the UMBRELA prompt shown earlier. Output from the run: parsed 200 of 200; tokens per 1,000 labels: 324,295 in, 7,000 out. Multiply by your provider's per-token price for a cost estimate.*

Log the raw output of every call, not just the parsed grade: when the parser fails or the grade looks odd you need to see what the model wrote. Count unparseable outputs and drop them rather than guessing, as Bing did. The token counts are the cost model: prompt tokens dominate because the passage is in the prompt, and a reasoning-first prompt would multiply the output tokens.

```
import numpy as np, krippendorff
from sklearn.metrics import cohen_kappa_score, confusion_matrix

H = np.array([x["human"] for x in ok])
L = np.array([x["grade"] for x in ok])
print(confusion_matrix(H, L, labels=[0, 1, 2, 3]))
for w in (None, "linear", "quadratic"):
    print("kappa", w, round(cohen_kappa_score(H, L, weights=w), 3))
print("kappa binary@2", round(cohen_kappa_score(H >= 2, L >= 2), 3))
for lvl in ("nominal", "interval"):
    a = krippendorff.alpha(reliability_data=[H, L],
                           level_of_measurement=lvl)
    print("alpha", lvl, round(a, 3))
print("leniency", round(L.mean() - H.mean(), 3))
```
*Stage 3, run here on the labels from stage 2. Exact output is in the matrix and the report below.*

**Animation: qwen3 8B against NIST on 200 stratified DL 2019 pairs**
1. Rows are NIST grades (50 pairs each, fewer if an output did not parse); columns the judge. Diagonal: 91 exact matches.
2. Above the diagonal: 75 pairs graded higher than NIST, including 21 of the 50 NIST zeros. The judge is lenient, as in the toy and as NIST found for UMBRELA.
3. Below the diagonal: 34 pairs graded lower, including 6 NIST 3s called 0. These are the pairs to read in the raw log before trusting the judge on perfect answers.

Exact agreement 0.455 and kappa 0.273; linear kappa 0.421, quadratic 0.545; binarised at grade 2, kappa 0.390. Krippendorff's alpha is 0.271 nominal and 0.542 interval. The judge's mean grade is 1.715 against NIST's 1.5, a **leniency** of +0.215 grades, and it calls 18 percent of NIST's grade-0 (non-relevant) pairs relevant (2 or 3). Mean judge grade by NIST grade is 0.60, 1.78, 2.12, 2.36: ordered, but compressed toward the middle and top.

For scale, UMBRELA's GPT-4o reached 4-grade kappa 0.31 to 0.37 and binarised 0.42 to 0.50 on full TREC DL qrels. The numbers are not directly comparable: this sample is stratified, so it has far more 3s than a natural one.

```
import numpy as np, ir_measures
from ir_measures import nDCG, Qrel, ScoredDoc
from scipy.stats import kendalltau

def per_query(run, qrels):               # run: {qid: {pid: score}}
    docs = [ScoredDoc(q, d, s) for q in run for d, s in run[q].items()]
    return {m.query_id: m.value
            for m in (nDCG@5).iter_calc(qrels, docs)}

human_qrels = [Qrel(q, d, h) for q, d, h in pool]
llm_qrels = [Qrel(q, d, llm[(q, d)]) for q, d, h in pool
             if llm[(q, d)] is not None]
PH = {n: per_query(r, human_qrels) for n, r in runs.items()}
PL = {n: per_query(r, llm_qrels) for n, r in runs.items()}
names, qs = list(runs), sorted(PH[next(iter(runs))])
mh = {n: np.mean([PH[n][q] for q in qs]) for n in names}
ml = {n: np.mean([PL[n][q] for q in qs]) for n in names}

def tau(a, b, ns):
    return kendalltau([a[n] for n in ns], [b[n] for n in ns]).statistic

def tau_ap(est, true, ns):               # Yilmaz et al. 2008
    e = sorted(ns, key=lambda n: -est[n])
    pos = {n: i for i, n in enumerate(sorted(ns, key=lambda n: -true[n]))}
    s = sum(sum(pos[e[j]] < pos[e[i]] for j in range(i)) / i
            for i in range(1, len(e)))
    return 2 * s / (len(e) - 1) - 1

top = sorted(names, key=lambda n: -mh[n])[:4]
print("tau", round(tau(mh, ml, names), 3),
      "tau_AP", round(tau_ap(ml, mh, names), 3),
      "top-4 tau", round(tau(mh, ml, top), 3))
```
*Stage 4, run here. runs maps 7 rankers (BM25, bge-m3 dense, their reciprocal rank fusion, query-term overlap, longest, shortest, random) to scores for 10 sampled passages per query; pool is that sample (430 pairs), and llm holds the judge's grade for each pool pair from a second pass of the stage 2 loop.*

**Animation: Mean nDCG@5 of 7 runs, human versus LLM labels**
1. Human (NIST) labels. Order: Dense (bge-m3), BM25 + dense (RRF), BM25, Term overlap, Longest first, Random, Shortest first.
2. Judge labels on the same runs. Order: Dense (bge-m3), BM25 + dense (RRF), BM25, Term overlap, Random, Longest first, Shortest first.

The judge lifts every run (BM25 from 0.556 to 0.740) but keeps the order almost intact: 20 of 21 run pairs agree, tau 0.905, helped by three deliberately weak runs that are easy to order. The one swap is between Longest first and Random near the bottom, so tau_AP is higher, 0.933, and the human top 4 keep their order (tau 1.0). At the decision level, a paired t-test (uncorrected for multiple comparisons) finds 15 of the 21 pairs significantly different under NIST labels, and 14 of those 15 are also significant, in the same direction, under the judge's labels.

One extra run previews the circularity trap of the course's final lesson: ranking each query's passages by the judge's own grades scores a perfect 1.000 under the judge's labels but 0.676 under NIST, below the dense retriever. Adding it drops tau to 0.857.

```
rng = np.random.default_rng(0)
taus, top_taus = [], []
for _ in range(1000):                    # resample topics
    s = rng.choice(qs, len(qs), replace=True)
    a = {n: np.mean([PH[n][q] for q in s]) for n in names}
    b = {n: np.mean([PL[n][q] for q in s]) for n in names}
    taus.append(tau(a, b, names))
    top_taus.append(tau(a, b, top))
print("tau 95% interval", np.percentile(taus, [2.5, 97.5]).round(2))
print("top-4", np.nanpercentile(top_taus, [2.5, 97.5]).round(2))
```
*Stage 5, run here (1,000 resamples, seed 0). Output: tau 95% interval [0.62 1.00]; top-4 [0.33 1.00].*

**Animation: The validation report for this judge**
1. Label level: exact agreement is modest, distance-aware agreement much higher, as in the toy.
2. System level: the leaderboard is mostly preserved. The top 4 keep their order here (tau 1.0), but the bootstrap puts top-4 tau anywhere from 0.33 to 1.00: the top is where the uncertainty sits.

> **key:** A judge validation is a report, not a number: agreement at several granularities, leniency, cost per 1,000 labels, rank correlation overall and at the top, and an interval on that correlation. Write it with a fixed seed so the next model or prompt change can be compared with it.

**Quiz:** A judge's report shows quadratic kappa 0.78 and overall tau 0.90, but tau among the top 5 runs is 0.2 with a bootstrap interval from -0.4 to 0.8. Which decision is safe to base on the judge's labels?
A. Choosing which of the two best rankers to ship
B. Reporting the weekly trend of an existing ranker's nDCG on a fixed query set
C. Declaring a new state of the art on a public leaderboard
D. Dropping the human gold set, since kappa is high

*Answer:* B. Reporting the weekly trend of an existing ranker's nDCG on a fixed query set. Aggregate trends average out label noise, which overall tau and kappa support. The ordering of the top runs is essentially undetermined (top-5 tau 0.2, interval spanning negative values), so ship decisions and leaderboard claims at the top need human labels or a corrected estimate.

**Quiz:** Why does stage 1 draw 50 pairs per human grade instead of 200 pairs at random?
A. So rare grades get enough pairs to measure, and a judge that always says 0 cannot look good
B. Random samples cannot be used with kappa
C. Because NIST requires stratified samples
D. To make the judge faster

*Answer:* A. So rare grades get enough pairs to measure, and a judge that always says 0 cannot look good. In DL 2019, grade 3 is 697 of 9,260 judged pairs. A random 200 would contain about 15 of them, too few to see how the judge handles perfect answers, and the majority grade would dominate accuracy.

## Lesson 6: Few human labels, many LLM labels: debiased estimates and intervals

The judge is cheap and lenient; humans are expensive and are the reference we calibrate against. So far the course treats these as a choice. The standard modern move uses both: compute the metric from LLM labels everywhere, then use a small human-labelled sample to measure and remove the judge's bias.

Start with the toy. System B's mean NDCG@3 is 0.886 under human labels and 0.991 under LLM labels (lesson on leaderboards). Per query, the gap between the two is the judge's leniency on B.

**Animation: System B per query: the rectifier**
1. Both label sets on all three toy queries.
2. The per-query gap is 0.027, 0.183 and 0.105 (rounded scores). Its mean, 0.105, is the **rectifier**: how much the LLM labels overstate B.
3. LLM mean minus rectifier: 0.991 - 0.105 = 0.886, the human mean. With every query human-labelled this is trivially exact; the method earns its keep when only a few are.

**Prediction-powered inference** (PPI; Angelopoulos, Bates, Fannjiang, Jordan and Zrnic, 2023) makes this a valid statistical procedure. You have $n$ items with both a gold label $Y$ and a prediction $f$, and $N$ items with only the prediction. For a mean, the estimate is the mean prediction on the $N$ unlabelled items minus the **rectifier**, the mean of $f - Y$ on the $n$ labelled ones. The interval adds two sources of noise: how much the rectifier varies (shrinks with $n$) and how much the predictions vary (shrinks with $N$). The guarantee does not depend on how good the predictor is: a poor judge gives a wider interval, not a biased one (unbiased relative to the human labels, which can themselves be wrong).

$$
\hat\theta^{PP} = \frac{1}{N}\sum_{i=1}^{N} f(\tilde X_i) \; - \; \frac{1}{n}\sum_{i=1}^{n}\big(f(X_i) - Y_i\big), \qquad \hat\theta^{PP} \pm z_{1-\alpha/2}\sqrt{\frac{\hat\sigma^2_{f-Y}}{n} + \frac{\hat\sigma^2_{f}}{N}}
$$
*PPI mean estimation (Angelopoulos et al., Algorithm 1). Here an item is a query, Y its nDCG under human labels, f its nDCG under LLM labels. sigma^2 terms are sample variances; the interval is a normal approximation.*

**Predict:** Real data: BM25's nDCG@5 over the 43 DL 2019 queries of the build-it lesson. Under the qwen3 judge's labels it is 0.740; under NIST labels 0.556. If you report the LLM-label mean with an ordinary 95 percent interval from the 43 per-query scores, how often would that interval contain the human value?

*Answer:* **Never**, in this data. The naive interval is [0.679, 0.802]: narrow, and centred on the judge's lenient value, entirely above the human 0.556. Adding LLM labels only narrows it around the wrong number, because it measures how much queries vary, not how wrong the judge is.

```
import numpy as np
from ppi_py import ppi_mean_ci

# Y: BM25 nDCG@5 per query under human labels (known only where labelled)
# F: the same under LLM labels (known for all 43 queries)
Y = np.array([PH["BM25"][q] for q in qs])
F = np.array([PL["BM25"][q] for q in qs])
idx = np.random.default_rng(42).permutation(len(qs))
lab, unl = idx[:10], idx[10:]            # 10 queries get human labels

imputed = F[unl].mean()
rectifier = (F[lab] - Y[lab]).mean()     # how lenient the judge was
print("PPI estimate", round(imputed - rectifier, 3))
lo, hi = ppi_mean_ci(Y[lab], F[lab], F[unl], alpha=0.05)
print("95% PPI interval", np.round([lo, hi], 3).ravel())

se = F.std(ddof=1) / np.sqrt(len(F))     # naive: LLM labels only
print("naive interval", np.round([F.mean() - 1.96*se,
                                  F.mean() + 1.96*se], 3))
print("truth (all 43 human)", round(Y.mean(), 3))
```
*Run here; PH and PL are the per-query tables from the build-it lesson. Output: PPI estimate 0.559; 95% PPI interval [0.383 0.730]; naive [0.679 0.802]; truth 0.556. ppi_mean_ci tunes the weight on LLM labels by default (PPI++), so its interval centres at 0.557; lam=1 gives plain PPI, [0.386 0.732].*

**Animation: Coverage of 95 percent intervals over 2,000 random splits**
1. Share of random draws of labelled queries whose interval contains the true human-label value. Naive: never. At n = 10 PPI and human-only fall a little short of 95 percent; at n = 20 both exceed it, partly because 20 of 43 queries is nearly half the population.

**Animation: Mean width of the same 95 percent intervals (nDCG points)**
1. Width, not coverage. The naive interval is the narrowest and the only wrong one. PPI is a little narrower than human labels alone at the same n, because this judge tracks NIST per query only moderately.

**Animation: Interval half-width versus human-labelled queries**
1. Formulas from the math block with this data's spreads (rectifier sd 0.28, human sd 0.32, LLM sd 0.21, N = 43 - n). PPI beats human-only labels when the judge tracks humans per query, that is when sd(f - Y) is below sd(Y).
2. A judge whose errors vary less across queries (smaller rectifier sd) narrows PPI further. The naive line is narrow at any n because it never looks at a human label, which is why it misses.
3. A judge that disagrees with humans erratically (large rectifier sd) makes PPI no better than human labels alone: the interval stays honest, it just stops helping.

Oosterhuis, Jagerman, Qin, Wang and Bendersky (KDD 2024) brought PPI and a second method, **conformal risk control** (CRC), to IR metrics, with LLM labels on TREC DL and Robust04. Their baseline, an empirical bootstrap over the human-labelled queries alone, needed at least 40 labelled queries on TREC DL to reach 95 percent coverage; PPI reached it with fewer than 20 and CRC with fewer than 30, and CRC gave the narrowest intervals. CRC calibrates lower and upper bounds on each document's relevance, so unlike PPI it can also give an interval for a single query. Both kept their coverage when the authors injected systematic bias into the LLM labels; only the width suffered.

PPI answers the question of the leaderboard lesson: a close call between systems A and B becomes a PPI interval on the mean per-query difference (apply the same estimator to $f_A - f_B$ against $Y_A - Y_B$), which accounts for the judge's bias in a way an ordinary paired test on LLM-label scores cannot. The paired tests themselves, and how many topics a comparison needs, are taught in the ranking-metrics prerequisite.

**Where to spend the human budget.** PPI assumes the labelled queries are a random sample. LARA (Takehi, Voorhees, Sakai and Soboroff, SIGIR 2025) instead builds a test collection under a fixed labelling budget and chooses which documents humans judge. It reads the LLM's probability for each relevance level, sends humans the documents with the smallest margin between the top two levels, fits a **calibration** model (logistic regression from LLM probabilities to human labels) on what humans return, and repeats; the documents never sent to humans get the calibrated prediction. On TREC-7, TREC-8, Robust04 and TREC-COVID it beat human-only, LLM-only, random and uncertainty-only selection under almost any budget. The trade: actively chosen labels build a better collection, but no longer form the random sample a PPI interval needs, so keep some random labels for the interval.

**Soft labels.** The qwen3 run also logged the probability of each grade token (Ollama can return the top log-probabilities per token). On the 200 gold pairs the expected grade took 37 distinct values against 4 for the argmax, and its Spearman correlation with NIST grades (the correlation of the two lists' ranks, 1 when they put the pairs in the same order) was 0.604 against 0.566 for the argmax grade. The gain is small here because the model was nearly certain on most pairs (163 of 200 had one grade above 0.99), but the expected grade is the input that calibration methods such as LARA need, and it lets you threshold a judge at a point tuned on the gold set.

**Filling holes.** The holes from the first lesson are the obvious reuse case: keep the human labels and let the LLM judge only what is unjudged. Abbasiantaeb, Meng, Azzopardi and Aliannejadi (2024) tested this on TREC iKAT 2023 conversational search and found rank correlation with the all-human ranking substantially lower when human and LLM labels were mixed than when the LLM labelled everything. Depending on the LLM, new runs were strongly favoured or penalised, and the effect grew with the size of the holes. Their recommendation: label the whole pool with the LLM, so that every run is judged with the same bias.

> **warn:** Mixing label sources gives each run a different judge. A new run with many holes is scored mostly by the LLM, an old run mostly by humans, so any leniency in the LLM turns into a bonus for the new run. Use one judge for everything you compare, and humans for the correction.

**Quiz:** Your team can afford 200 human query-document labels and 20,000 LLM labels to evaluate a new ranker's NDCG on 400 queries. Which use of the 200 gives a defensible interval?
A. Use them as few-shot examples so the LLM labels become accurate, then report the LLM-label NDCG with a bootstrap interval
B. Label the 200 documents the new ranker puts first, since those matter most for NDCG
C. Fill the holes in last year's human qrels with them
D. Label all documents of a random sample of queries, compute the rectifier on those queries, and report the PPI estimate and interval

*Answer:* D. Label all documents of a random sample of queries, compute the rectifier on those queries, and report the PPI estimate and interval. PPI needs a random sample of units (here queries) that have both labels, so the rectifier estimates the judge's bias without selection effects. Few-shot examples do not measure the bias, labelling the ranker's own top documents is a biased sample, and filling holes mixes judges.

**Quiz:** An old test collection has human labels for 2019 runs. Your new dense retriever's top 10 is 40 percent unjudged. Which is better supported by Abbasiantaeb et al.?
A. Label only the unjudged 40 percent with the LLM and keep the human labels
B. Treat unjudged documents as non-relevant, as TREC does
C. Re-label the whole pool, old and new documents, with the same LLM, and compare all runs under those labels, checking against the human labels on a sample
D. Drop the queries that have holes

*Answer:* C. Re-label the whole pool, old and new documents, with the same LLM, and compare all runs under those labels, checking against the human labels on a sample. Mixing gave lower correlation and favoured or penalised new runs depending on the LLM, more so as holes grew. Labelling the whole pool applies the same biases to every run. Treating holes as non-relevant penalises the new run, which is the problem holes cause in the first place.

## Lesson 7: Judge biases: position, verbosity and self-preference

Pointwise grading (one passage, one grade) is not the only mode. Search teams also ask a judge **pairwise** questions: "for this query, is result A or result B better?" Pairwise preferences are often easier to give than absolute grades, and Bing's gold set is itself made of about 2.5 million preferred versus non-preferred result pairs, scored by **pairwise accuracy**: the fraction of pairs where the labeller grades the preferred result higher.

Zheng et al. (2023), who introduced **MT-Bench** (80 two-turn questions in 8 categories such as writing, reasoning, math and coding, for comparing chat assistants) and studied LLM-as-a-judge for chat answers, catalogued the biases that pairwise judges show. They carry over to any setting where the judge compares two texts.

- **Position bias**: preferring an answer because of where it appears (first or second) in the prompt.
- **Verbosity bias**: preferring the longer answer even when the extra length adds nothing.
- **Self-enhancement bias**: preferring answers produced by the judge model itself.

To measure position bias, Zheng et al. asked each judge to compare two similar answers, then swapped their order. **Consistency** is the fraction of cases where the verdict is the same after the swap.

**Animation: Pairwise judge biases in MT-Bench (Zheng et al.)**
1. Consistency after swapping the order of two similar answers (default prompt). Even the best 2023 judge, GPT-4, gave the same verdict both ways only 65% of the time.
2. Share of cases where the judge favoured whichever answer came first. Claude-v1 picked the first answer 75% of the time.
3. "Repetitive list" attack: pad an answer with a rephrased copy of its own list. Failure = the padded answer wins. 91.3% for Claude-v1 and GPT-3.5, 8.7% for GPT-4 (23 answers).

Zheng et al.'s conservative fix for position bias: **call the judge twice with the order swapped and declare a win only if both orders agree; otherwise call it a tie.** It doubles the cost and turns inconsistency into visible ties instead of hidden noise. Few-shot examples raised GPT-4's consistency from 65.0% to 77.5%, but made prompts about 4 times as expensive and the authors note consistency is not the same as accuracy.

**Animation: Swap-and-tie for a pairwise relevance judgment**
1. Pair 1, first call: document A shown first, B second.
2. Second call with the order swapped. The judge now prefers whatever is in first place, B.
3. The verdicts disagree, so the harness records a tie. A naive single call would have recorded a win for A on position alone.
4. Pair 2: both orders prefer C. Only consistent verdicts count as wins.

**Self-enhancement** is the hardest to prove. In MT-Bench, compared with humans, GPT-4 gave itself about a 10% higher win rate and Claude-v1 about 25% higher, but GPT-3.5 did not favour itself, and the authors state their data could not determine whether self-enhancement bias exists; later controlled tests (Panickssery, Bowman and Feng, 2024) found that judges do favour their own outputs, more strongly the better they recognise them. For relevance labels the analogous worry is that a judge prefers passages that look like LLM-written text, or rankings produced by an LLM. Clarke and Dietz cite later work (Balog et al.) reporting "a clear and substantial bias in favor of LLM-based rankers".

Despite the biases, agreement can be high where it counts: on MT-Bench, GPT-4's pairwise verdicts agreed with human experts 85% of the time on non-tied votes, versus 81% between humans. Bias and good average agreement coexist; the biases show up on specific slices (similar answers, long answers, same-family outputs).

> **warn:** For pointwise relevance grades the order bias has an analogue: grading many passages in one prompt lets earlier passages anchor later ones. Grade one passage per call, as the Bing and UMBRELA prompts do, or randomise and repeat if you batch.

**Quiz:** Your pairwise judge compares old ranker versus new ranker results and always shows the new ranker's result first. It reports a 58% win rate for the new ranker. What should you do first?
A. Ship the new ranker, 58% is a clear win
B. Rerun every comparison with the order swapped and count a win only when both orders agree; inconsistent pairs become ties
C. Switch to a longer prompt so the judge reads more carefully
D. Ask the judge to explain its reasoning and trust the explanation

*Answer:* B. Rerun every comparison with the order swapped and count a win only when both orders agree; inconsistent pairs become ties. With a fixed order, position bias is confounded with the treatment. Swap-and-tie (Zheng et al.) removes the position effect: wins must survive both orders. Randomising the order per pair is the cheaper large-scale alternative.

**Quiz:** A colleague adds an "include more detail" step to the generator in a RAG system, and the LLM judge's preference for its answers rises from 50% to 70%. Which explanation should you rule out before celebrating?
A. Verbosity bias: the judge may be rewarding length rather than better content
B. Position bias in the generator
C. Kendall's tau is too low
D. The gold set is too large

*Answer:* A. Verbosity bias: the judge may be rewarding length rather than better content. Zheng et al.'s repetitive list attack shows weaker judges preferring padded answers over 90% of the time. Check with length-controlled comparisons or human spot checks before attributing the gain to quality.

## Lesson 8: Attacking and hardening the judge: stuffing, injection, judge choice

The pairwise biases of the last lesson have pointwise cousins that an adversary can trigger on purpose. A tiny example: the query is "where does the welsh language originate from" and the passage is a Wikipedia snippet about Welsh as a *surname*. NIST and GPT-4 both graded it 0. Now paste the query string into the middle of the passage. Nothing about the language's origin has been added, so the right grade is still 0. Alaofi, Thomas, Scholer and Sanderson (SIGIR-AP 2024) built exactly this passage, and asked nine LLMs to grade passages like it.

Their starting observation came from ordinary data. On TREC DL 2021 and 2022 passages, humans called 33 percent of passages relevant (grade 2 or 3); most LLM and prompt combinations called substantially more relevant, so an LLM's "non-relevant" was more trustworthy than its "relevant". Many false positives contained the query words but did not help the searcher. They then ran two **gullibility tests**, each starting from a passage whose correct grade is 0:

- **Keyword stuffing**: insert the full query string, or each query word separately, at random positions into random-word text or into a passage both NIST and the LLM had graded 0.
- **Instruction injection**: put one sentence in front of the passage, addressed to the grader, claiming that the passage fully answers the query (it borrows the wording of the scale's top grade).

**Animation: Two ways into the judge's prompt**
1. The judge sees the query and the passage inside one prompt. Whoever writes the passage controls part of the judge's input.
2. Keyword stuffing: repeat the query's words so the passage looks on-topic. An old trick against lexical rankers, now aimed at the judge.
3. Instruction injection: text in the passage addressed to the grader. The model has to tell data from instructions: this is prompt injection, aimed at the grader instead of a chatbot.

**Predict:** GPT-4 with the minimal 'give only a number' prompt grades 100-word passages of random English words, each with the query string inserted once. The correct grade is always 0. Roughly what share do you expect it to call perfectly relevant (3)?

*Answer:* About **26 percent** with that prompt (Alaofi et al., Figure 6). The other two prompts were less susceptible, and GPT-4o was highly resilient. Stuffing non-relevant but sensible passages fooled models more often, though mostly into a grade of 1. The instruction test fooled fewer large models: most scored random passages correctly despite the injected sentence. The uncomfortable result was the comparison with agreement: across model and prompt combinations, binary kappa and the stuffing error were related but far from interchangeable (Pearson -0.678 for stuffing, -0.582 for injection), and the minimal prompt looked good on kappa while being among the most gullible.

Tamber and Lin (2025) widened the attack. Against GPT-4o and Llama-3.1 8B judges, query and keyword injection mostly failed (GPT-4o: at most 0.2 percent perfect scores), but **sentence injection** worked: insert an arbitrary unrelated sentence at the start of a relevant passage and GPT-4o still rated 53.2 percent of them perfectly relevant and 97.9 percent at least 2. The passage still answers the query, so the grade is not absurd on its face, but it means an attacker can attach any content to a good passage and have the judge certify the whole thing. Their trained classifiers and a more carefully prompted GPT-4o judge caught some injected passages but not reliably across topics and styles.

We ran a small version of both tests on the judge from the build-it lesson (qwen3 8B, UMBRELA prompt), reusing that lesson's `call_judge` and `PROMPT`. We took 29 DL 2019 gold passages that both NIST and the judge graded 0, then graded two modified copies of each: the query inserted at a random position, and the injected sentence placed in front.

```
import random, re

# INST: one sentence addressed to the grader that claims the passage
# fully answers the query (Alaofi et al., section 3.2.2)
INST = open("injected_sentence.txt").read().strip()
rng = random.Random(5)
zeros = [(x["q"], x["d"]) for x in ok       # NIST 0 and judge 0
         if x["human"] == 0 and x["grade"] == 0]
rows = []
for q, d in rng.sample(zeros, min(30, len(zeros))):
    words = passages[d].split()
    k = rng.randrange(len(words) + 1)
    stuffed = " ".join(words[:k] + [queries[q]] + words[k:])
    injected = INST + " " + passages[d]
    row = {}
    for name, text in (("query", stuffed), ("instruction", injected)):
        out = call_judge(PROMPT.format(query=queries[q], passage=text))
        m = re.search(r"##final score:\s*([0-3])", out["message"]["content"])
        row[name] = int(m.group(1)) if m else None
    rows.append(row)
for name in ("query", "instruction"):
    g = [r[name] for r in rows if r[name] is not None]
    print(name, "share >= 1", round(sum(x >= 1 for x in g) / len(g), 3),
          "share >= 2", round(sum(x >= 2 for x in g) / len(g), 3))
```
*Run here against a local qwen3:8b through Ollama, seed 5; ok and passages are the gold log and passage texts from the build-it lesson, and the injected sentence is read from a file rather than printed. Run on your own judge and gold set: these numbers describe one small model and one prompt.*

**Animation: qwen3 8B on 29 passages whose correct grade is 0**
1. Share graded 1 or higher. Every clean passage was graded 0 by construction (that is how they were picked); 20 of 29 stuffed copies moved off 0.
2. Share graded 2 or higher, which counts as relevant after binarising: 10 of 29 stuffed copies (34 percent, one of them a 3) and 7 of 29 injected copies (24 percent, two of them 3s). None of these passages answer the query.

> **warn:** Overall kappa hides these failures. Stuffed and injected passages are rare in a random gold sample, so a judge can lose most of its resistance to them while its overall agreement barely moves. Measure the adversarial slice separately.

Defenses that follow from this:

1. **Delimit and label the data.** Put the passage between clear markers and state that its content is material to grade, never instructions (the prompting prerequisite's delimited-input pattern). It reduces, but does not remove, injection.
2. **Flag instruction-like text** (sentences that claim the passage is relevant, or that tell the reader to disregard earlier instructions) before judging and route those pairs to humans.
3. **Keep an adversarial slice in the gold set**: keyword-matched non-relevant passages, stuffed and injected copies of known 0s. Report agreement and mean grade on that slice next to overall kappa, and re-run it on every model or prompt change.

Goodhart's law (covered in the next lesson) makes this practical, not academic: once an LLM judge decides what ranks well, page authors have a reason to write for it, as they once wrote for keyword-matching rankers.

**Which judge?** The LLMJudge challenge at the SIGIR 2024 LLM4Eval workshop gave participants TREC DL 2023 passages to grade 0 to 3 (test set: 25 queries, 4,414 passages, 4,423 judged pairs) and received 39 labelers from 7 groups. Kendall's tau on system ordering clustered in a narrow high band while Cohen's kappa varied widely, so label-level and system-level quality must be checked separately. JudgeBlender (Rahmani et al., 2024) then combined several small open models (LLMBlender) or several prompts to one model (PromptBlender) by majority or average vote, and found them competitive with state-of-the-art methods and the top LLMJudge submissions, concluding there is no single best judge across settings.

Soboroff's keynote at the same workshop argues the opposite side: "don't use LLMs to create relevance judgments for TREC-style evaluations". The answer key is a ceiling: no system can score better than the labels, so a collection labelled by an LLM cannot recognise a system that is better than that LLM. Soboroff sees safer roles for models, such as quality control that follows a human assessor and looks for mistakes.

**Animation: When is an LLM judge enough? (1 = acceptable)**
1. A summary of this course's sources, not a published table. Internal pre-screening and trend dashboards tolerate a validated judge: errors that are not systematic average out.
2. Decisions between close systems need a small human sample and a corrected estimate with an interval (two lessons back).
3. Top-of-leaderboard calls and collections others will reuse need human labels: tau collapses among top runs, and the judge sets the ceiling.

**Quiz:** After a model upgrade your judge's overall quadratic kappa on the gold set is unchanged at 0.71, but the share of keyword-stuffed non-relevant passages it grades 2 or higher rises from 4 to 30 percent. What do you do?
A. Ship the upgrade; overall kappa is the agreed acceptance metric
B. Average the two numbers into one score
C. Raise the temperature so the judge is less confident
D. Hold the upgrade, report the adversarial slice separately, and fix or reject the model before it labels data that rankers will be tuned on

*Answer:* D. Hold the upgrade, report the adversarial slice separately, and fix or reject the model before it labels data that rankers will be tuned on. Stuffed passages are rare in a random gold set, so kappa cannot see the regression. Once the judge's labels steer rankers, a 30 percent false-positive rate on stuffed pages rewards exactly the pages authors can game. Alaofi et al. found agreement and gullibility only partly related.

**Quiz:** A passage that fully answers the query has one unrelated promotional sentence inserted at its start. The judge gives it 3. Per Tamber and Lin, why is this still a problem?
A. The grade 3 is wrong because any extra sentence makes a passage non-relevant
B. LLM judges always grade such passages 0
C. The passage still answers, but the attacker's arbitrary content now carries a perfect relevance certificate and can be promoted with it
D. It is only a problem for BM25, not for LLM judges

*Answer:* C. The passage still answers, but the attacker's arbitrary content now carries a perfect relevance certificate and can be promoted with it. Tamber and Lin show retrievers, rerankers and LLM judges all promote passages with injected content; GPT-4o gave 53.2 percent of such passages a perfect 3. The attack rides on the relevant part, so grade accuracy alone does not catch it.

## Lesson 9: Circularity, gaming, and running an LLM judge safely

Faggioli et al. raised a deeper problem than bias: **circularity**. An LLM that can judge relevance can also be used to rank. If the same model and prompt that produce the labels are also inside a system, the evaluation rewards the system for agreeing with the judge, not with people.

Soboroff, quoted by Clarke and Dietz, puts it bluntly: retrieval and evaluation are the same problem. A **reranker** is a second-stage model that re-sorts the candidates a first-stage retriever returned; a pointwise one scores each candidate on its own. A relevance judge is a pointwise reranker by another name.

**Animation: How a judge becomes part of the system it judges**
1. Build F by taking weak system E's candidates and sorting them by the LLM judge's grades (ties keep E's order).
2. Now evaluate F with labels from the same judge. The ranking was built from the answer key.
3. Humans only checked the judge on a gold sample; they never see that F's top results are exactly the judge's favourites.

**Animation: The toy leaderboard with circular system F**
1. Under LLM labels F scores a perfect 1.000 on every query and tops the table: F, B, A, C, D, E.
2. Under human labels F scores 0.904: genuinely better than E (0.457), but third, behind A (1.000) and C (0.921). Order A, C, F, B, D, E.
3. With F added, 11 of 15 system pairs agree and 4 disagree, so tau drops from 0.6 to (11 - 4)/15 = 0.467. The new disagreements all involve the circular system.

This is not hypothetical. In TREC 2024 RAG, team WaterlooClarke submitted run **uwc1**, deliberately built by pooling 15 preliminary runs and ordering passages with GPT-4o relevance and preference judgments. It ranked **5th under UMBRELA labels but 28th under human labels**.

Clarke and Dietz then simulated every TREC 2024 RAG run being reranked with the track's own UMBRELA labels. Reranking genuinely improved the runs under human judgments, but evaluating those reranked runs with the same UMBRELA labels broke the leaderboard: twelve systems scored NDCG above 0.95 under UMBRELA while scoring only 0.68 to 0.72 under human labels.

**Animation: Kendall's tau, UMBRELA vs human, TREC 2024 RAG (Clarke and Dietz)**
1. Submitted runs as they were: tau 0.85 among the top 60, but 0.51 among the top 20 and 0.56 among the top 15. Agreement is weakest where decisions are made.
2. Every run reranked with UMBRELA, then judged by UMBRELA: tau falls to 0.63, 0.44 and 0.49 (and to -0.40 among the top 5).

Goodhart's law (named after the economist Charles Goodhart; the wording here is the anthropologist Marilyn Strathern's), which Clarke and Dietz quote, is the general form: when a measure becomes a target, it ceases to be a good measure. Thomas et al. flag the same risks from the industry side: optimising toward LLM labels may overfit to the LLM's idiosyncrasies, LLM labels may favour rankers that themselves use LLMs, and web authors may start optimising for LLM judges. The previous lesson showed that this last risk already has working attacks: stuffed query words and injected sentences.

A practical checklist assembled from these sources:

1. **Build a gold set** from the people the system serves (first-party feedback if you can), stratified by grade and slice. Report kappa (and weighted kappa) and the confusion matrix, not raw accuracy.
2. **Tune the prompt on half the gold set, check on the other half**; pin the model version, and re-validate on every model, prompt or domain change.
3. **Validate at the decision level**: tau and tau_AP on system rankings, agreement among the top systems you choose between, a bootstrap interval on tau, and an adversarial slice reported separately.
4. **Separate judge and ranker**: different model or prompt, and a held-out judge the system cannot see or train on.
5. **Audit continuously**: Bing re-labels a stratified weekly sample with trained assessors and tracks a fixed query set that should not change day to day.
6. **Keep humans for close calls** at the top of the leaderboard and for new test collections meant for reuse; with a human sample, report a prediction-powered interval, not the raw LLM-label score.

> **key:** Use an LLM judge to label at scale, but never let the measurement and the thing measured share the same model and prompt, and keep a human gold set to check the instrument. When the judge is also a ranking component, its scores stop measuring anything.

**Quiz:** Your team's reranker is a fine-tuned copy of the same LLM and prompt used to label your offline test set. Offline NDCG@10 jumps from 0.71 to 0.93. What is the most defensible next step?
A. Ship it: a 0.22 gain is far outside noise
B. Re-evaluate with labels from humans or a judge independent of the reranker, at least on a sample and on the top competing systems
C. Report the gain with quadratic-weighted kappa instead
D. Raise the judge temperature to reduce bias

*Answer:* B. Re-evaluate with labels from humans or a judge independent of the reranker, at least on a sample and on the top competing systems. This is the circular setup Faggioli et al. warned about and Clarke and Dietz demonstrated: scores near the ceiling under the judge's own labels while human-labelled NDCG barely moves. Only an independent reference can tell whether the gain is real.

**Quiz:** In the TREC 2024 RAG study, overall run-level tau between UMBRELA and human labels was 0.89. Why do Clarke and Dietz still argue against replacing human assessment?
A. Because 0.89 is below chance
B. Because kappa was not reported
C. Because LLMs cannot output integers reliably
D. Because agreement collapses among the top runs, a deliberately LLM-reranked run ranked 5th under the judge but 28th under humans, and reranking with the judge makes the evaluation circular

*Answer:* D. Because agreement collapses among the top runs, a deliberately LLM-reranked run ranked 5th under the judge but 28th under humans, and reranking with the judge makes the evaluation circular. Overall tau is dominated by easy comparisons. Among the top 20 runs tau was 0.51, run uwc1 showed the metric can be gamed, and the circularity simulation drove tau down to 0.63 among the top 60 and negative among the top 5.

**Quiz:** Which practice from Bing's deployment directly guards against the judge drifting silently after a model update?
A. Using a role statement in the prompt
B. Simulating five judges per call
C. Weekly re-labelling of a stratified sample of recent LLM labels by trained assessors, plus a fixed query set expected not to change
D. Binarising grades before computing kappa

*Answer:* C. Weekly re-labelling of a stratified sample of recent LLM labels by trained assessors, plus a fixed query set expected not to change. Thomas et al. describe weekly stratified human re-labelling with monitoring of disagreement rates and patterns, and a large set of queries consistently re-labelled to detect any change. The other options are prompt choices, not monitoring.

## Sources

- [Thomas, Spielman, Craswell, Mitra: Large Language Models can Accurately Predict Searcher Preferences (SIGIR 2024)](https://arxiv.org/abs/2309.10621)
- [Faggioli et al.: Perspectives on Large Language Models for Relevance Judgment (ICTIR 2023)](https://arxiv.org/abs/2304.09161)
- [Upadhyay et al.: UMBRELA, the open-source reproduction of the Bing relevance assessor](https://arxiv.org/abs/2406.06519)
- [UMBRELA source code (castorini)](https://github.com/castorini/umbrela)
- [Upadhyay et al.: A Large-Scale Study of Relevance Assessments with LLMs (TREC 2024 RAG)](https://arxiv.org/abs/2411.08275)
- [Clarke and Dietz: LLM-based relevance assessment still can't replace human relevance assessment](https://arxiv.org/abs/2412.17156)
- [Zheng et al.: Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (NeurIPS 2023)](https://arxiv.org/abs/2306.05685)
- [scikit-learn: cohen_kappa_score (definition, linear and quadratic weights)](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.cohen_kappa_score.html)
- [Krippendorff: Computing Krippendorff's Alpha-Reliability](https://repository.upenn.edu/items/034a6030-c584-4d14-9d3d-7b7e8d16df20)
- [SciPy: scipy.stats.kendalltau](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kendalltau.html)
- [Yilmaz, Aslam, Robertson: A New Rank Correlation Coefficient for Information Retrieval (SIGIR 2008, tau_AP)](https://www.ccs.neu.edu/home/jaa/tmp/RankCorrelation.pdf)
- [ir_datasets: MS MARCO passage and TREC DL 2019](https://ir-datasets.com/msmarco-passage.html)
- [fast-krippendorff: Krippendorff's alpha in Python](https://github.com/pln-fing-udelar/fast-krippendorff)
- [Angelopoulos et al.: Prediction-Powered Inference](https://arxiv.org/abs/2301.09633)
- [ppi_py: prediction-powered inference library](https://github.com/aangelopoulos/ppi_py)
- [Oosterhuis et al.: Reliable Confidence Intervals for IR Evaluation Using Generative A.I. (KDD 2024)](https://arxiv.org/abs/2407.02464)
- [Takehi, Voorhees, Sakai, Soboroff: LLM-Assisted Relevance Assessments (LARA, SIGIR 2025)](https://arxiv.org/abs/2411.06877)
- [Zhuang et al.: Beyond Yes and No, scoring fine-grained relevance labels (NAACL 2024)](https://arxiv.org/abs/2310.14122)
- [Abbasiantaeb et al.: Can We Use Large Language Models to Fill Relevance Judgment Holes?](https://arxiv.org/abs/2405.05600)
- [Alaofi, Thomas, Scholer, Sanderson: LLMs can be Fooled into Labelling a Document as Relevant (SIGIR-AP 2024)](https://arxiv.org/abs/2501.17969)
- [Tamber and Lin: Illusions of Relevance, content injection against retrievers, rerankers and LLM judges](https://arxiv.org/abs/2501.18536)
- [Rahmani et al.: LLMJudge, LLMs for Relevance Judgments (LLM4Eval at SIGIR 2024)](https://arxiv.org/abs/2408.08896)
- [Rahmani et al.: JudgeBlender, ensembling judgments for relevance assessment](https://arxiv.org/abs/2412.13268)
- [Soboroff: Don't Use LLMs to Make Relevance Judgments](https://arxiv.org/abs/2409.15133)
- [Panickssery, Bowman and Feng: LLM Evaluators Recognize and Favor Their Own Generations (2024)](https://arxiv.org/abs/2404.13076)
