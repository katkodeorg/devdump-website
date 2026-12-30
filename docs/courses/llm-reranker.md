# LLM as reranker: pointwise, pairwise and listwise prompting

How LLMs rerank search results: yes/no, graded and listwise prompts, pairwise and setwise sorting, cost, position bias, fine-tuned and reasoning rerankers, and a measured SciFact lab.

Search and retrieval · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/llm-reranker

Why it matters: LLM rerankers replace cross-encoders using prompting.

Prerequisites: [Cross-encoder rerankers: scoring query and document together](https://devdump.katkode.com/courses/cross-encoder-rerankers.md), [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain how pointwise, pairwise and listwise prompts turn LLM outputs into a ranking and what each needs from the API
- Compute an expected relevance score from label probabilities and explain why text-only labels leave ties
- Compute LLM call counts for PRP-Allpair, PRP-Sliding-K, setwise heapsort and RankGPT sliding windows
- Trace a back-to-front sliding window and predict which passages are guaranteed to reach the top
- Estimate token cost and sequential latency for each method under a stated cost model
- Diagnose position bias and malformed outputs and choose fixes such as swapping, self-consistency or distillation
- Choose between zero-shot prompting, fine-tuned pointwise LLM rerankers and reasoning rerankers for a budget
- Evaluate an LLM reranker with paired per-query comparisons and check for unjudged or contaminated test data

## Lesson 1: Why use an LLM as the last-stage reranker

A cross-encoder reranker reads the query and one passage together and outputs a relevance score. It is accurate, but it is trained on labeled pairs such as MS MARCO (Microsoft's dataset of real Bing search queries paired with passages that human annotators marked as answering them), and the notion of relevance it learned is frozen into its weights.

An **LLM reranker** reuses a general instruction-following model instead. You describe the task in a prompt, paste in the query and some candidates, and read the model's judgment from its output. No ranking-specific training is needed (the zero-shot setting), and you can change the criteria by editing the instruction.

The price is cost. An LLM call is far slower and more expensive than a cross-encoder forward pass, so LLM rerankers sit at the very end of a search pipeline and only see a short list. In the two papers this course follows most closely, RankGPT (Sun et al., 2023, the listwise method of lesson 5) and Pairwise Ranking Prompting (PRP), the pairwise method of lesson 4 (Qin et al., 2023), the LLM reranks the BM25 top 100: the 100 best results of BM25, the classic word-matching ranking function that scores a document by how often it contains the query terms, weighting rare terms more; production systems often cut that further with a cheaper reranker first.

**Animation: Where an LLM reranker sits in a search pipeline**
1. The first stage scores every document cheaply (an inverted index or an ANN search) and keeps a candidate list.
2. A cross-encoder can cut the list further. It costs one small-model forward pass per candidate.
3. The LLM reranker sees only the short list that survives. Each LLM call reads hundreds or thousands of tokens, so the list length directly sets the bill.

There are three ways to phrase the question to the LLM, and they are the subject of this course:

- **Pointwise**: show one passage, ask for a relevance judgment, sort by the resulting score.
- **Pairwise**: show two passages, ask which one is more relevant, combine many such comparisons.
- **Listwise**: show a window of passages, ask the model to output the whole ordering, for example `[2] > [3] > [1]`.

They differ in how hard each prompt is for the model, how many calls you need, and how many tokens each call reads. Lessons 2 to 7 use these prompt shapes with a general model; lessons 8 and 9 cover LLMs fine-tuned to rerank, including reasoning rerankers, and lesson 10 builds and evaluates one.

To compare them we use one toy query with 8 candidates, D1 to D8, in their BM25 order. Each has a hidden relevance grade from 0 (not relevant) to 3 (perfect). The best passage, D5, sits at BM25 rank 5, and another grade-2 passage, D8, sits last. The model outputs in later lessons are hypothetical, chosen to illustrate each method; every count and score is computed from them by a script.

**Animation: The toy candidate list (BM25 order)**
1. Eight candidates arrive in BM25 order. The reranker cannot see the grades; we use them only to score the result.
2. The relevant passages (grade 1 or more) are scattered: D5 (grade 3) is at index 4 and D8 (grade 2) is at index 7, the very bottom.
3. The ideal order is D5, D3, D8, D1, D6, then the grade-0 passages. A good reranker must move D5 and D8 up past several irrelevant passages.

We score a ranking with nDCG@5, short for normalized discounted cumulative gain over the top 5 positions, the metric family the papers report (they use nDCG@10 on 100 candidates). It is built in three steps.

- **Gain**: a passage with grade $g$ is worth $2^{g}-1$, so grades 0, 1, 2 and 3 are worth 0, 1, 3 and 7. The exponent makes a perfect passage count far more than a partly relevant one.
- **Discount**: the gain at position $i$ is divided by $\log_2(i+1)$, the base-2 logarithm of one more than the position, which is 1 at position 1, about 1.58 at position 2 and 2 at position 3, because people read the top of a result list most.
- **Normalize**: the sum of discounted gains (the DCG) is divided by the same sum for the ideal order, so 1.0 is perfect whatever the query.

The BM25 top 5 holds grades 1, 0, 2, 0, 3, so its DCG is 1/1 + 3/2 + 7/2.58, about 5.21. The ideal top 5 (grades 3, 2, 2, 1, 1) gives 7/1 + 3/1.58 + 3/2 + 1/2.32 + 1/2.58, about 11.21. The BM25 order therefore scores 5.21 / 11.21 = **0.465**.

> **key:** An LLM reranker is a prompt plus an aggregation rule. Pointwise, pairwise and listwise differ in what one call sees (1, 2 or a window of passages) and therefore in how many calls a ranking needs and how hard each call is.

**Quiz:** Why do LLM rerankers usually see only the top 20 to 100 candidates instead of the top 1000?
A. LLMs cannot read passages longer than 100 tokens
B. Each candidate costs LLM tokens and calls, so cost and latency grow with the list length
C. The first-stage retriever's lower ranks are always irrelevant
D. Listwise prompts only support exactly 20 identifiers

*Answer:* B. Each candidate costs LLM tokens and calls, so cost and latency grow with the list length. Every candidate the LLM reads costs prompt tokens, and pairwise methods even need many calls per candidate. Recall beyond the cut is lost, which is why a good first stage (and sometimes a cheaper reranker) runs before the LLM.

## Lesson 2: Pointwise: yes/no relevance and query likelihood

The simplest prompt shows one passage at a time. In **relevance generation** (used in HELM, the Holistic Evaluation of Language Models benchmark from Stanford, Liang et al., 2022, and compared in the RankGPT paper) the prompt is roughly: *Passage: ... Query: ... Does the passage answer the query? Answer Yes or No.* The model's probability of the token Yes becomes the score, and you sort the candidates by it. It is the same idea as monoT5's true token from the cross-encoder course, but with an instruction-following model that was never trained for ranking.

> **warn:** Which token is Yes? Tokenizers have several: in Qwen3, `yes`, ` yes` (leading space), `Yes`, ` Yes` and `YES` are five different ids. Read the one your prompt makes the model emit next, or add up the variants; rerankers differ here (Rank1, lesson 9, reads ` true` with the space, the Qwen3-Reranker card reads `yes` without). APIs that return log-probabilities usually list only the top few tokens per position, so yours can be missing; the card's example for the vLLM serving library then uses -10.

$$
s_i = \begin{cases} 1 + p(\text{Yes}) & \text{if the output is Yes} \\ 1 - p(\text{No}) & \text{if the output is No} \end{cases}
$$
*Relevance-generation score as written in RankGPT (Appendix B.2) and PRP. With p(Yes) + p(No) = 1 this is a monotone function of p(Yes), so sorting by it is sorting by p(Yes).*

Pointwise calls are independent, so all 8 run in parallel in one round. Below are the hypothetical p(Yes) values our model assigns, in BM25 order.

**Animation: Pointwise p(Yes) for each candidate**
1. One call per passage, 8 calls in total. Each bar is the model's p(Yes) for that passage alone.
2. Colored by the hidden grade: green marks grade 2 or 3, the accent color grade 1, grey grade 0. Mostly sensible: D5, D3, D8 are high and D7 is low.
3. But the scores are not calibrated across passages: D3 (grade 2) gets 0.83, above D5 (grade 3) at 0.79, and D4 (grade 0) gets 0.55, above D6 (grade 1) at 0.30.

**Predict:** Sort the candidates by p(Yes). Which passage lands at rank 1, and does the grade-0 D4 make the top 5?

*Answer:* The order is **D3, D5, D8, D1, D4, D2, D6, D7**. D3 beats D5 by 0.04, and D4 (0.55) takes rank 5 ahead of D6 (0.30), which is relevant. nDCG@5 rises from 0.465 (BM25) to **0.834**, a big gain, but the two calibration errors cost the rest.

The second pointwise family is **query likelihood**. UPR, the Unsupervised Passage Re-ranker (Sachan et al., 2022), flips the direction: prompt the model with the passage and the instruction *Please write a question based on this passage*, then measure how likely the model is to produce the actual query. Write $q$ for the query and $z$ for a passage. What we want is $p(z \mid q)$, how likely this passage is the right one given the query. Bayes' rule says $p(z \mid q) = p(q \mid z)\,p(z) / p(q)$. The denominator $p(q)$ is the same for every passage, and with a uniform prior $p(z)$ over the retrieved passages the numerator's second factor is the same too, so ranking by $\log p(q \mid z)$ is ranking by $\log p(z \mid q)$.

The probability is measured with **teacher forcing**: feed the real query tokens to the model as if it had written them, and at each position read the probability it gave to the true next token. One forward pass scores the whole query. UPR used T0 (3B), BigScience's T5 model fine-tuned on many tasks written as natural-language prompts, and reranked the top 1000 passages from retrievers such as BM25 and Contriever (Meta's dense embedding retriever, trained without labeled query and passage pairs).

$$
\log p(q \mid z_i) = \frac{1}{|q|} \sum_{t=1}^{|q|} \log p(q_t \mid q_{<t}, z_i)
$$
*UPR score: for each query token q_t, take the log of the probability the model gives it after seeing the passage and the query tokens before it, then average over the query's tokens. Teacher forcing computes all of them in one forward pass (nothing is generated).*

**Animation: Query likelihood: per-token log-probabilities**
1. For a 4-token query, the model reads each passage and scores every query token. Values are ln of hypothetical token probabilities (for example ln 0.21 = -1.56).
2. D3 is fine on most tokens but q3 gets -2.41: the passage does not support that word. Averaging over tokens turns this into one score per passage.
3. Means: D5 -0.96, D3 -1.41, D7 -2.76. Sorting by the mean gives D5 then D3 then D7. Note there is no Yes/No token: the query itself is the target.

> **warn:** Both pointwise methods need token log-probabilities. Many chat APIs only return generated text, which is why the RankGPT authors could not run them on GPT-4. And because each passage is scored alone, the score must be comparable across passages (calibrated), which the PRP paper argues LLMs are not trained to provide.

How well does it work? In the Setwise paper's controlled comparison (Zhuang et al., 2024, whose setwise method we meet in lesson 6), Flan-T5-large (Google's 780M-parameter T5 fine-tuned on the Flan collection of instruction tasks) reranked the BM25 top 100 on TREC DL 2019. TREC is the Text REtrieval Conference run by the US National Institute of Standards and Technology (NIST), and its 2019 Deep Learning (DL) track has 43 MS MARCO queries whose passages NIST assessors graded 0 to 3. There, Yes/No relevance generation reached nDCG@10 0.654 and query likelihood 0.557, up from 0.506 for BM25, with only 100 LLM inferences and about 0.6 s per query. Pointwise is the cheapest and most parallel option, but not the most accurate.

**Quiz:** Your API returns only generated text, no log-probabilities. Which pointwise method can you still run, and with what limitation?
A. Query likelihood, because it uses teacher forcing
B. Neither; pointwise prompts cannot work without fine-tuning
C. Yes/No generation, but you only get a binary label, so many passages tie and the ranking is coarse
D. Both, as long as you set temperature to 0

*Answer:* C. Yes/No generation, but you only get a binary label, so many passages tie and the ranking is coarse. Query likelihood needs the probability of the given query tokens, which a text-only API cannot provide. Yes/No still produces an answer, but without p(Yes) you only get two buckets, so passages inside a bucket keep their original order. The next lesson shows how graded labels reduce those ties.

**Quiz:** Two passages get p(Yes) = 0.83 and 0.79 from separate calls. Why might the lower one still be the better passage?
A. Each score is produced in isolation, so small differences reflect calibration noise rather than a real comparison
B. p(Yes) is always inversely related to relevance
C. Sorting requires scores to sum to 1
D. The second call used fewer tokens

*Answer:* A. Each score is produced in isolation, so small differences reflect calibration noise rather than a real comparison. The model never saw the two passages side by side. Its probability depends on passage length, wording and prompt quirks, so a 0.04 gap is not a reliable comparison. Pairwise and listwise prompts address exactly this.

## Lesson 3: Beyond yes and no: graded labels and rating prompts

A yes/no prompt forces every passage into two boxes. In our toy, D1 (grade 1) half-answers the query and D3 (grade 2) answers it well, yet both should get Yes. The model can only express the difference through a small change in p(Yes), which lesson 2 showed is noisy across separate calls.

Zhuang et al. (2023, *Beyond Yes and No*) give the model more boxes. Either name several relevance levels in the prompt, or ask for a number on a rating scale.

```
For the following query and document, judge whether they are "Highly Relevant",
"Somewhat Relevant", or "Not Relevant".
Query: {query}
Document: {document}
Output:

From a scale of 0 to 4, judge the relevance between the query and the document.
Query: {query}
Document: {document}
Output:
```
*The two prompt shapes from the paper's Figure 1: fine-grained labels (called RG-3L for 3 labels) and a rating scale (RG-S(0, 4)).*

The score still comes from probabilities, not from the generated text. Score each label $l_k$ with the model's log-likelihood $s_k$ of producing it, turn the scores into probabilities with a softmax over the labels, give each label a value $y_k$, and take the **expected relevance**. The paper simply sets $y_k = k$, so on a 0 to 4 scale the score is the average rating the model would give.

$$
f(q, d_i) = \sum_{k} p_{i,k}\, y_k, \qquad p_{i,k} = \frac{\exp(s_{i,k})}{\sum_{k'} \exp(s_{i,k'})}
$$
*Expected relevance (ER), Eq. 2 in the paper. A cheaper variant, peak relevance (PR), ranks by the log-likelihood of the top label alone.*

**Animation: Hypothetical 0 to 4 rating probabilities for the toy**
1. Each row is one call: the model's probabilities for the five ratings, renormalized over the labels. The last column, ER, is shown divided by 4 so that it fits the color scale.
2. D3 and D5 both put most mass on high ratings, but D5 puts 0.55 on 4 against D3's 0.20. ER: D5 3.34, D3 2.73. The order that p(Yes) got wrong is now right.
3. D4 (grade 0) still edges out D6 (grade 1): ER 1.57 against 1.48. More labels give the model room to separate passages; they do not make it correct.

**Animation: Two pointwise scores for the same 8 passages**
1. p(Yes) from lesson 2. D3 (0.83) beats D5 (0.79), and the top of the list is crowded.
2. Expected rating divided by 4. D5 leads clearly, then D3 and D8, the two grade-2 passages.

**Predict:** Sort by expected relevance. What is the top 5, and how does nDCG@5 compare with p(Yes) at 0.834?

*Answer:* **D5, D3, D8, D1, D4**, then D6, D2, D7. nDCG@5 is **0.965**: the D3 and D5 swap is fixed, and only D4 above D6 remains. Sorting by the probability of rating 4 alone (a stand-in for peak relevance, which uses that label's raw log-likelihood) gives the same order here, with the ties (D3 and D8 at 0.20, D1 and D4 at 0.05) kept in BM25 order.

The paper's measurements back this up. With FLAN PaLM2 S (the small PaLM 2 model from Google, instruction-tuned on Flan) reranking the BM25 top 100 on 8 BEIR datasets, average nDCG@10 was 0.4770 for yes/no, 0.4992 for three labels and 0.5022 for the 0 to 4 scale, both significantly above a two-label prompt (paired t-test). On SciFact, whose ground truth is binary, the scale still lifted yes/no from 0.6958 to 0.7521, so the gain is not just matching the dataset's label scale. More levels do not keep helping: 0 to 4 through 0 to 8 scored about the same, and 0 to 9 and 0 to 10 scored lower. Peak relevance came within 0.004 of expected relevance.

**With a text-only API** you get the label, not its probability. The paper tried this too (called Generated): average nDCG@10 fell to 0.3989 for three labels and 0.4445 for the 0 to 4 scale, below plain yes/no with probabilities, because passages with the same label tie. Ties are broken by the first-stage order, so a tie hands that part of the ranking back to BM25.

We measured this with qwen3:8b run locally through Ollama, a server that runs open models on your own machine (25 SciFact test claims, BM25 top 20 each, documents cut to 300 words, the paper's yes/no and 0 to 4 prompts plus the line *Output only one digit from 0 to 4.*, which the chat model needed to answer with a digit). Generated yes/no left 1.9 distinct values among a claim's 20 candidates on average, the 0 to 4 labels 3.2, and expected ratings 16.7.

**Animation: qwen3:8b pointwise on 25 SciFact claims, BM25 top 20 (this run)**
1. nDCG@10. Labels parsed from text help over BM25 but leave ties that fall back to BM25 order.
2. Reading probabilities beats parsing text. BM25 0.798, yes/no text 0.810, 0-4 text 0.833, p(yes) 0.868, 0-4 expected 0.863. On 25 claims p(yes) and the expected rating are tied within noise (they differ on one claim).

> **tip:** No log-probabilities? Use a scale of about 5 levels, write a short rubric into the prompt that says what each level means (the same advice relevance-judging prompts follow), constrain the output to the label with a JSON schema (see *LLM prompting and structured output*), and break ties by the first-stage score. If ties still dominate, a listwise or pairwise prompt compares passages directly and produces no ties.

The prompt shape is the same one used by an **LLM judge** that labels relevance for evaluation (covered in the optional follow-up *LLM-as-judge for relevance labeling*), but the goal differs. A judge must produce labels that agree with human assessors; a ranker only needs the order of the top candidates to be right. The paper notes that its ranking gains do not guarantee better-calibrated labels.

> **key:** A pointwise score is only as fine as what you can read out. Probabilities over several graded labels separate passages that yes/no lumps together; parsed labels tie, and ties fall back to the first stage.

**Quiz:** Your chat API returns only text. A yes/no pointwise reranker leaves most of the top 20 tied at Yes, so the result looks almost like BM25. What is the best change?
A. Set temperature to 1 so that ties break randomly
B. Ask for a 0 to 4 rating with a short rubric, constrain the output format, and break the remaining ties by the first-stage score
C. Ask for a 0 to 100 score, since more levels always help
D. Repeat the yes/no call until the answers differ

*Answer:* B. Ask for a 0 to 4 rating with a short rubric, constrain the output format, and break the remaining ties by the first-stage score. More levels reduce ties, and a rubric keeps the levels consistent across calls. But more is not always better: in the paper 0 to 9 and 0 to 10 scored below 0 to 4. Random tie-breaking adds noise, and repeating a deterministic call returns the same label.

**Quiz:** SciFact's relevance labels are binary. Why did a 0 to 4 rating prompt still beat yes/no on it (0.7521 against 0.6958)?
A. The extra levels let the model express how strongly a passage is relevant, which orders the candidates better even when the truth is binary
B. SciFact secretly has graded labels
C. Rating prompts read more of each document
D. The rating prompt used a larger model

*Answer:* A. The extra levels let the model express how strongly a passage is relevant, which orders the candidates better even when the truth is binary. Ranking quality depends on the order of the scores, not on matching the label scale. The paper notes the gain holds regardless of the dataset's ground-truth granularity, and that even the top label's likelihood alone gives most of it.

## Lesson 4: Pairwise ranking prompting: allpairs, sorting and sliding

Qin et al. (2023) argued that asking a moderate-sized LLM for a calibrated score, or for a full permutation, is too hard. **Pairwise Ranking Prompting (PRP)** asks a much easier question: given the query and two passages, which is more relevant? The paper's template is short:

```
Given a query {query}, which of the following two passages is more relevant to the query?

Passage A: {document1}

Passage B: {document2}

Output Passage A or Passage B:
```
*PRP prompt template (paper Appendix E). Only two answers are valid, so it works with text-only APIs (generation mode) or by comparing the log-likelihoods of the two answers (scoring mode).*

LLMs are sensitive to the order of text in the prompt, so PRP asks **twice**, once as (d1, d2) and once swapped as (d2, d1). If both answers prefer the same passage, that passage wins the comparison. If they disagree, for example the model says Passage A both times, the result is a tie. So one comparison costs **2 LLM calls**.

**Animation: One PRP comparison is two calls**
1. Compare D1 (grade 1) with D5 (grade 3). First call: D1 as Passage A, D5 as Passage B. The model answers Passage B.
2. Second call with the order swapped. The model answers Passage A, which is again D5. Both orders agree, so D5 wins this pair outright.
3. Now D3 versus D8, both grade 2. Our model has a position bias on close calls and answers Passage A, the first one shown.
4. Swapped, it again answers Passage A, now meaning D8. The two calls contradict each other, so PRP records a tie instead of trusting either answer.

**PRP-Allpair** compares every pair and gives each passage one point per win and half a point per tie. With $N$ passages there are $N(N-1)/2$ pairs, so $N(N-1)$ calls. For our 8 candidates: 28 pairs, **56 calls**. All of them are independent, so they can run in one parallel round.

$$
s_i = 1 \cdot \sum_{j \ne i} \mathbb{1}_{d_i > d_j} + 0.5 \cdot \sum_{j \ne i} \mathbb{1}_{d_i = d_j}
$$
*PRP-Allpair aggregation (Qin et al., Eq. 2). Ties in the final score fall back to the initial order.*

**Animation: PRP-Allpair: points won by row against column**
1. Cell (row, column) is the points the row passage earned against the column passage: 1 win, 0.5 tie, 0 loss. 28 pairs, each asked in both orders, fill the grid.
2. D5's row is all wins: 7 points, so it ranks first no matter where BM25 put it.
3. The 0.5 cells are the 5 conflicting pairs: D1 vs D6, D2 vs D4, D2 vs D7, D3 vs D8, D4 vs D7. In our toy every tie is between passages of equal grade.
4. Row sums: D5 7, D3 5.5, D8 5.5, D1 3.5, D6 3.5, D2 1, D4 1, D7 1. Sorting (ties by BM25 order) gives the ideal ranking, nDCG@5 = 1.000.

Allpair is robust but quadratic: for 100 candidates it needs 9,900 calls. PRP offers two cheaper variants. **PRP-Sorting** plugs the pairwise comparison into heapsort, $O(N \log N)$ comparisons. **PRP-Sliding-K** runs $K$ passes of bubble sort from the bottom of the list upward: compare adjacent passages and swap when the LLM consistently prefers the lower one. Each pass is $N-1$ comparisons, and because only the top $K$ positions usually matter, $K$ can be small (the paper uses $K=10$).

**Animation: PRP-Sliding: the first bubble pass, bottom to top**
1. Start from the BM25 order and compare the bottom pair, indices 6 and 7 (D7 above D8). The model prefers D8 in both orders, so they swap.
2. D8 moved up one. Compare D6 with D8: D8 wins again and keeps climbing.
3. D5 versus D8: D5 is better, so no swap. D8 stops here, and now the carried passage is D5.
4. D4 versus D5: swap. The pass now carries the best passage it has seen so far upward.
5. D3 versus D5: swap. Then D2 versus D5 and D1 versus D5 also swap.
6. After 7 comparisons (14 calls) the single best passage, D5, is guaranteed to be at the top, like one pass of bubble sort. nDCG@5 = 0.796.
7. Pass 2 (14 more calls) lifts D3 to second place (index 1) and D8 to index 4. nDCG@5 = 0.941.
8. Pass 3 (42 calls in total) fixes the top 3: D5, D3, D8. D2 still sits above D6 lower down, which nDCG@5 notices only slightly: 0.965.

**Predict:** In the first pass, why did D8 stop at index 5 instead of reaching the top?

*Answer:* A bubble pass carries upward the best passage it has met so far. When D8 met D5, D5 won, so the pass continued with D5 and left D8 behind. That is why **K passes guarantee only the top K positions**: pass 1 places the best passage, pass 2 the second best, and so on (assuming consistent comparisons).

Note on counting: a pass over $N$ passages has $N-1$ comparisons. Implementations such as llm-rankers (the open-source library released by the Setwise authors) skip the already-settled top positions, so 3 passes over 8 passages cost at most 7 + 6 + 5 = 18 comparisons (36 calls) instead of 21 (42 calls); llm-rankers also skips unchanged pairs at the bottom, and on our toy it makes 17. We use the simple full-pass count, matching the paper's description. Sliding passes are sequential: each comparison depends on the previous swap, so only the two calls inside a comparison can run in parallel.

> **warn:** Pairwise preferences are not guaranteed to be transitive: the model can prefer A over B, B over C and C over A. Allpair just counts wins and copes; sorting algorithms assume a consistent comparator, so their output can depend on which pairs they happened to ask. The PRP paper reports robust results anyway but flags this as an open issue.

On TREC DL 2019, PRP with FLAN-UL2 (Google's 20B-parameter UL2 model, also instruction-tuned on Flan) reached nDCG@10 72.42 (Allpair) and 72.65 (Sliding-10), close to GPT-4 listwise reranking (75.59) with a far smaller open model. Only about 0.02% of its generations failed the expected format.

**Quiz:** You rerank N = 20 candidates with PRP-Allpair, asking each pair in both orders. How many LLM calls is that?
A. 190
B. 20
C. 400
D. 380

*Answer:* D. 380. There are 20 x 19 / 2 = 190 pairs, and each is asked twice (original and swapped order), so 380 calls. For N = 100 the same formula gives 9,900.

**Quiz:** A colleague runs PRP-Sliding with K = 1 and evaluates with nDCG@10. What should they expect?
A. The top 10 are fully sorted after one pass
B. The best passage reaches rank 1, but ranks 2 to 10 are mostly still in the initial order
C. Nothing changes, because one pass only compares the last pair
D. The ranking is reversed

*Answer:* B. The best passage reaches rank 1, but ranks 2 to 10 are mostly still in the initial order. One backward pass carries only the best passage to the top. In the PRP appendix, Sliding with 1 backward pass already gives the same nDCG@1 as 10 passes (78.29 on DL 2019) but much lower nDCG@10 (57.58 versus 72.65).

## Lesson 5: Listwise permutation generation with sliding windows

RankGPT (Sun et al., 2023) gives the model many passages at once. Each passage gets an identifier, `[1]`, `[2]`, and so on, and the model is asked to output the identifiers in descending relevance, such as `[2] > [3] > [1] > [4]`. This **permutation generation** needs no log-probabilities, so it works with chat APIs, and the model can compare passages directly against each other.

```
system: You are RankGPT, an intelligent assistant that can rank passages
        based on their relevancy to the query.
user:   I will provide you with 4 passages, each indicated by number
        identifier []. Rank the passages based on their relevance to
        query: {query}.
assistant: Okay, please provide the passages.
user:   [1] {passage 1, truncated to 300 words}
assistant: Received passage [1].
...     (one user/assistant turn per passage)
user:   Search Query: {query}. Rank the 4 passages above based on their
        relevance to the search query. ... The output format should be
        [] > [], e.g., [1] > [2]. Only response the ranking results,
        do not say any word or explain.
```
*Abridged from rank_gpt.py in the RankGPT repository (wording kept, including its typo). Each passage is its own chat turn.*

A prompt cannot hold 100 passages comfortably, so RankGPT uses a **sliding window** with window size $w$ and step $s$. Let $M$ be the number of candidates being reranked (100 in the paper, 8 in our toy). RankGPT starts at the **bottom** of the list: rerank positions $M-w+1$ to $M$, then move the window up by $s$ and rerank again, until the window reaches the top. Consecutive windows overlap by $w-s$ passages, which carry the best passages found so far upward. The paper uses $w = 20$, $s = 10$ on the BM25 top 100; its Figure 3 illustrates exactly our toy setting, 8 passages with $w = 4$, $s = 2$.

**Animation: RankGPT sliding window: w = 4, s = 2, back to front**
1. Call 1 reranks the bottom window, indices 4 to 7: D5, D6, D7, D8. The model outputs [1] > [4] > [2] > [3].
2. The window is rewritten in place: D5, D8, D6, D7. The two best passages of this window now sit at its top, inside the overlap with the next window.
3. Call 2: slide up by 2 to indices 2 to 5: D3, D4, D5, D8. The overlap brought D5 and D8 along.
4. Output: D5, D3, D8, D4. D5 keeps climbing; D8 rises only to index 4, third in its window, because only the top 2 of each window travel on.
5. Call 3: indices 0 to 3: D1, D2, D5, D3. This window starts at index 0, so the pass ends after it.
6. Final after 3 calls: D5, D3, D1, D2, D8, D4, D6, D7. The top 2 are right; D8 is stuck at index 4 behind D1 and D2. nDCG@5 = 0.941.
7. A second pass (3 more calls) frees D8: D5, D3, D8, D1, D6, D2, D4, D7, the ideal order, nDCG@5 = 1.000. RankGPT itself runs one pass by default.

The window count follows from the loop in `rank_gpt.py`: window starts are $M-w, M-w-s, \dots$ while the start is not negative, so a pass makes $\lfloor (M-w)/s \rfloor + 1$ calls (if $s$ does not divide $M-w$, the last window stops short and the first few positions are never reranked; other implementations, such as the RankLLM toolkit, clamp the last window to start at 0, which covers every position and makes $\lceil (M-w)/s \rceil + 1$ calls; the two counts agree whenever $s$ divides $M-w$). For our toy that is $(8-4)/2+1 = 3$. For the paper's setting, $(100-20)/10+1 = 9$ windows; the paper's cost appendix reports 10 requests per query (one more than the code makes; the paper does not explain the gap) and roughly 11 s per query for gpt-3.5-turbo (about 1.1 s per call).

**Predict:** Why does RankGPT slide from the bottom of the list to the top, not from the top down?

*Answer:* A relevant passage near the bottom must be able to reach the top in a single pass. Moving back to front, each window hands its best passages to the next window above, so the best $w-s$ passages anywhere in the list end up in the top window. A top-down pass carries the weakest passages **down** and lets a good passage near the bottom rise only within the last window it sits in; the PRP appendix shows the same effect for bubble sort, where 1 forward pass gave DL 2019 nDCG@10 54.10 versus 57.58 for 1 backward pass.

> **key:** One back-to-front pass with window w and step s guarantees, for a consistent model, that the best w - s passages reach the top. Everything below that is only partially sorted. That is why the step is smaller than the window: the overlap is the conveyor belt.

The model's output is free text, so it must be parsed defensively. The RankGPT paper (Appendix F) counted failures on 97 TREC queries: gpt-3.5-turbo produced 14 duplicate identifiers and 153 missing ones, text-davinci-003 missed 280, and GPT-4 missed only 1. Models also sometimes refuse, for example by saying none of the passages is relevant. The reference parser keeps digits, drops duplicates and out-of-range ids, and appends missing passages in their original order.

**Animation: Parsing a messy permutation (RankGPT receive_permutation)**
1. The window holds D3, D4, D5, D8. The model answered with a repeated id, an id out of range, and no mention of [2].
2. Every non-digit becomes a space, so the brackets and > signs disappear.
3. Convert to 0-based indices.
4. Keep the first occurrence of each valid index: the duplicate 2 and the out-of-range 8 are dropped.
5. Index 1 (D4) was never mentioned, so it is appended at the end in its original order.
6. Final window order: D5, D3, D8, D4. Parsing never fails, but every repair silently falls back to the input order, which is one reason listwise results depend on the initial ranking.

**Quiz:** RankGPT reranks the BM25 top 100 with w = 20 and s = 10, one pass. The 3rd most relevant passage overall sits at BM25 rank 95. If the model ranks every window perfectly, where does it end up?
A. Rank 3
B. Somewhere in ranks 81 to 100, because windows only reorder locally
C. Rank 11, the top of the second window
D. It is dropped from the list

*Answer:* A. Rank 3. In every window it enters it is among the top 10 (only 2 passages anywhere beat it), so it is always carried into the next window. The 2 better passages ride up the same way, and the last window (ranks 1 to 20) sorts them exactly: rank 3. A passage outside the overall top w - s = 10 has no such guarantee.

**Quiz:** Which change most directly reduces the number of listwise calls for 100 candidates?
A. Shrinking the window from 20 to 10 at the same step of 10
B. Raising the step from 10 to 15 with w = 20 (overlap 5)
C. Running a second pass
D. Adding more few-shot examples

*Answer:* B. Raising the step from 10 to 15 with w = 20 (overlap 5). Calls per pass are the floor of (M - w) divided by s, plus 1. With s = 15: floor(80/15) + 1 = 6 instead of 9. The cost is a smaller overlap (only the best 5 passages are carried along), and since 15 does not divide 80, the last window covers ranks 6 to 25 and ranks 1 to 5 are never reranked. Shrinking w to 10 with s = 10 removes the overlap entirely, so passages could no longer travel between windows.

## Lesson 6: Cost in LLM calls, tokens and latency

**Setwise prompting** (Zhuang et al., 2024) sits between pairwise and listwise. It shows $c$ passages labeled A, B, C and asks only *which one is most relevant*, so the answer is a single label whose probability can be read from the logits (the raw scores the model gives every possible next token, which a softmax turns into probabilities). Plugged into bubble sort, one call moves the winner up $c-1$ positions instead of 1, so a pass over our 8 passages takes 4 calls with $c = 3$ instead of 7 comparisons. On our toy one pass also lifts D5 to the top, but because the winner swaps places with the window's first passage, the rest ends in a different order: D5, D1, D3, D2, D4, D8, D7, D6 (nDCG@5 0.815).

Why can setwise read a logit instead of generating? The answer is one label, so a single forward pass gives the next-token scores of A, B and C at the answer position, exactly like reading Yes in lesson 2; nothing is decoded. The best trade-off in the Setwise paper's table plugs this comparison into **heapsort**. A heap is a tree stored in an array: the children of position $i$ sit at $2i+1$ and $2i+2$, and every parent must beat its children. With $c = 3$ one call compares a parent with both children (`num_child=2` in llm-rankers) and swaps the winner up.

**Animation: Setwise heapsort, c = 3, on the toy list (top 3)**
1. Building the heap starts at the last parent, index 3, whose only child is index 7. Call 1 shows {D4, D8}; the model picks D8, so they swap.
2. Call 2: {D3, D6, D7}, D3 stays. Call 3: {D2, D8, D5}, D5 wins and swaps with D2. Index 4 has no children, so no call follows.
3. Call 4 at the root: {D1, D5, D3}, D5 rises to index 0. D1 sinks to index 1, so calls 5 and 6 repair below it: D8 moves up, and D1 beats D4.
4. Heap built after 6 calls: the root holds the best passage. Swap it to the end, where the sorted part grows, and repair the root.
5. Calls 7 and 8 sift D4 down: D8 becomes the root. Swap it out. Calls 9 and 10 make D3 the root, and it is swapped out too.
6. Read right to left, the sorted part is the output: D5, D8, D3 after 10 calls, then the unsorted rest (0.927 nDCG@5). Finding the top 5 takes 13 calls and gives the ideal top 5.

On 8 passages heapsort is no cheaper than bubble sort: three setwise bubble passes also take 10 calls. The gap opens with $N$. Building the heap costs one call per parent, about $N/2$, and every further passage costs one call per tree level, about $\log_2 N$. In our simulation of the llm-rankers code with a consistent model on 100 shuffled candidates, finding the top 10 took 140 calls with heapsort and 464 with setwise bubble sort. The paper measured 125.4 and 460.5 on BM25 input, which is already partly sorted. Heapsort's calls are still sequential, which is why it took 8.0 s per query on one GPU while pointwise took 0.6 s.

Now put the methods side by side on the toy list. We count three costs: **LLM calls**, **tokens** (input and output, since APIs bill both and output tokens are generated one at a time), and **sequential rounds**, the number of calls that must wait for an earlier result (this sets latency when calls can run in parallel).

Cost model (stated assumptions, not measurements): query 10 tokens, every passage truncated to 100 tokens. Pointwise and pairwise prompts add 30 tokens of instructions, listwise adds 60 plus 5 tokens per passage for identifiers and turn wrappers. Outputs: 1 token for Yes or No, 2 for Passage A, 3 per identifier in a permutation. One pointwise call reads 30 + 10 + 100 = 140 tokens; one pairwise call reads 240; one listwise window of 4 reads 60 + 10 + 4 x 105 = 490. Setwise adds 30 tokens of instructions and writes 1 label token, so its 4 toy calls read 4 x 40 + 11 x 100 = 1,260.

**Animation: Toy cost: 8 candidates, every method**
1. LLM calls. Allpair needs 8 x 7 = 56. Each sliding pass needs 7 comparisons x 2 orders = 14. Listwise needs 3 windows, setwise 4 calls (3, 3, 3, then 2 passages, as in llm-rankers).
2. Input tokens. Allpair reads every passage 14 times (56 calls x 240 = 13,440). Listwise reads each passage about 1.5 times (1,470) because windows overlap by half.
3. Output tokens. Small for everyone here, but listwise is the only method whose output grows with the window: 12 tokens per window, or about 60 per 20-passage window.
4. Sequential rounds. Pointwise and Allpair calls are independent (1 round). Sliding passes and windows depend on the previous step, so they serialize: 7 rounds per bubble pass, 3 for listwise.
5. Quality on the toy (nDCG@5): Allpair 1.000, Sliding K=3 0.965, Listwise 1 pass 0.941 (equal to Sliding K=2 at 3 calls instead of 28), Pointwise 0.834, Setwise 1 pass 0.815, Sliding K=1 0.796.

**Animation: How call counts grow with the number of candidates N**
1. Log-log scale. At N = 100: pointwise 100 calls, Allpair 9,900, Sliding-10 1,980, listwise (w 20, s 10) 9. Quadratic Allpair is the steep line.
2. Fewer passes cut Sliding linearly: K = 2 needs 396 calls at N = 100, but only the top 2 positions are guaranteed.
3. Listwise with a small window and step (w 4, s 2, the setting the Setwise paper used for 512-token Flan-T5) needs 49 calls per pass at N = 100. Fewer calls is not free: each listwise call reads w passages.

Measured numbers agree with the counting. The Setwise paper ran every method with Flan-T5-large on the BM25 top 100 (TREC DL 2019; the sorting methods stop once the top 10 is found):

- Pointwise Yes/No: 100 inferences, 16.1K prompt tokens, 0.6 s, nDCG@10 0.654
- Listwise generation (w 4, s 2, 5 repeats): 245 inferences, 119.1K tokens, 54.2 s, 0.561
- Pairwise Allpair: 9,900 inferences, 3.01M tokens, 109.6 s, 0.666
- Pairwise bubble sort: 844.2 inferences, 381.4K tokens, 58.3 s, 0.636
- Setwise heapsort (c 3): 125.4 inferences, 40.5K tokens, 8.0 s, 0.670
- Setwise bubble sort: 460.5 inferences, 147.8K tokens, 29.1 s, 0.678

**Animation: Measured cost per query (Setwise paper, Flan-T5-large, DL19)**
1. Average LLM inferences per query. Allpair's 9,900 dwarfs everything; note listwise needed 245 because of the small window and 5 repeats.
2. Average prompt tokens per query, in thousands. Allpair reads about 3 million tokens per query.
3. Average latency in seconds on one GPU. Allpair is batched, yet still slowest; listwise generation is slow because it decodes long permutations token by token.
4. nDCG@10 (BM25 alone: 0.506). The accuracy spread is small compared with the 100x spread in cost, which is the main argument for setwise and for cheap pointwise baselines.

> **tip:** With commercial APIs, cascades cut the bill. RankGPT used GPT-4 only on the top 30 after a gpt-3.5-turbo pass on BEIR (Thakur et al., 2021, a benchmark of 18 retrieval datasets from different domains, used to test models on data they were not trained on); its appendix measured on TREC that this costs about USD 0.098 of GPT-4 per query versus USD 0.596 for GPT-4 on the full top 100 (2023 prices).

**Quiz:** Your latency budget is tight but you can run many LLM calls in parallel. Which method has the fewest sequential rounds for 100 candidates?
A. PRP-Sliding-10
B. Listwise with w 20, s 10
C. Setwise bubble sort
D. PRP-Allpair

*Answer:* D. PRP-Allpair. All 9,900 Allpair calls are independent, so with enough parallel capacity they finish in one round, the same as pointwise. Sliding, listwise and setwise sorting are chains of dependent calls. Allpair is still the most expensive in total compute and tokens.

**Quiz:** Listwise reranking of 100 passages needs only 9 calls, yet a cost-conscious team still finds it expensive. What is the most likely reason?
A. Each call reads 20 passages, and windows overlap, so each passage is read about twice; output permutations are also long and decoded token by token
B. Listwise calls cannot be cached
C. The API charges per identifier
D. Each call must be repeated 10 times for stability

*Answer:* A. Each call reads 20 passages, and windows overlap, so each passage is read about twice; output permutations are also long and decoded token by token. Call count hides call size. A 20-passage window is thousands of input tokens, the 50% overlap reads most passages twice, and generating a 20-identifier permutation is many sequential decode steps.

## Lesson 7: Position bias, robustness and distilled rerankers

LLM rankers are sensitive to where things appear in the prompt. In listwise prompts, models tend to use the middle of a long context less well, and failed or partial outputs fall back to the input order. So the **initial order** leaks into the result. RankGPT's own ablation (gpt-3.5-turbo, TREC DL 2019) shows how strong this is.

**Animation: Effect of the initial order (TREC DL 2019, nDCG@10)**
1. RankGPT with gpt-3.5-turbo reaches 65.80 when the window sees passages in BM25 order.
2. Shuffle the input and it collapses to 25.17; reverse it and it gets 32.77, worse than BM25 alone (50.58). A consistent model would still lift the best 10 from any order; real windows contain mistakes, and from a bad start they compound.
3. PRP-Allpair (FLAN-UL2) asks every pair in both orders, so the input order barely matters: 72.42 versus 72.40.

Three practical fixes follow from the mechanisms you have seen:

1. **Swap and agree** (PRP): ask both orders, treat disagreement as a tie. It doubles calls but cancels first-position bias.
2. **Permutation self-consistency** (Tang et al., 2024): shuffle the list several times, rank each shuffle, and aggregate into the central ranking with the smallest total Kendall tau distance (the number of passage pairs two rankings order differently) to all outputs. The authors report gains of up to 7 to 18% for GPT-3.5 across their sorting and reranking tasks.
3. **Feed a good initial order**: rerank the output of a strong first stage or a cross-encoder, so whatever leaks through is already decent.

A fourth response changes the algorithm. Parry, MacAvaney and Ganguly (2024) measured that listwise rankers favour relevant passages placed at the start of their window, and argue that bottom-up sliding spends its calls re-scoring the same strong passages on their way up. Their **top-down partitioning** ranks the first window, takes the passage at rank $k$ as a pivot, and compares it with the remaining passages in windows that can run in parallel; only passages judged better than the pivot compete for the final top $k$. They report about 33% fewer inferences at depth 100 with no significant loss, and fewer sequential steps (the follow-up course *Latency and cost tradeoffs for LLM reranking* covers the latency side).

How do you measure whether two rankings agree? **Rank-biased overlap** (Webber, Moffat and Zobel, 2010) looks at every depth d: it takes the fraction of passages the two top-d lists share, then averages those fractions with weights that shrink geometrically with depth, so agreement at the top counts most. Identical rankings score 1, and rankings with nothing in common score 0.

> **warn:** Do not read a single listwise call as ground truth. RankGPT measured that even GPT-4 does not always produce the same ranking for the same passages in two overlapping windows (rank-biased overlap below 1). Run consistency checks before trusting fine distinctions, and be very careful with LLM ranking for decisions with social impact, such as ranking job candidates: the RankGPT authors advise against it because of possible bias.

Cost and instability motivate **distillation**: use a strong LLM as the teacher, record its rankings, and train a small model to imitate them. RankGPT did this first: 10K MS MARCO queries, 20 BM25 candidates each, ranked by ChatGPT, used as targets for a RankNet pairwise loss. RankNet (Burges et al., 2005), from the cross-encoder course, takes every pair the teacher ordered, turns the student's score difference into a probability with a sigmoid, and minimizes minus the log of the probability that the teacher's preferred passage scores higher. The resulting DeBERTa-large cross-encoder (DeBERTa is Microsoft's improved BERT; about 440M parameters) averaged nDCG@10 53.03 on their BEIR tasks, above monoT5 (3B) at 51.36 and above its own teacher (49.37).

Later work distilled listwise students instead. RankGPT3.5 and RankGPT4 simply mean RankGPT run with gpt-3.5-turbo or GPT-4 as the ranking model. The students are open 7B chat models: Vicuna (LMSYS's fine-tune of Meta's Llama on user-shared ChatGPT conversations) and Zephyr-beta (Hugging Face's chat fine-tune of the open Mistral 7B model).

**Animation: Distilling a listwise reranker (RankVicuna, RankZephyr)**
1. RankVicuna used the 100K-query RankGPT3.5 dataset from Sun et al.: each query's BM25 top 20 ranked by gpt-3.5-turbo.
2. About 12% of the teacher's permutations were malformed (bad format, missing ids, repeats) and were removed, so the student learns to always emit a clean ordering.
3. Training also includes shuffled input orders of the same candidates, to make the student robust to a poor initial ranking. RankZephyr adds random subsets of up to 20 passages so it handles variable window sizes.
4. The 7B student (Vicuna for RankVicuna; Zephyr-beta, built on Mistral, for RankZephyr) is fine-tuned on these permutations and served with the same sliding window as RankGPT.
5. RankZephyr adds a second stage: up to 5K queries ranked by RankGPT4 (generating it for all 100K was estimated at over USD 10K), and reaches or in some cases beats RankGPT4 as an open 7B model.

The pattern in production follows from all of this: a fast first stage, maybe a cross-encoder, then an LLM reranker on a short list, using either a distilled open model (RankZephyr-style listwise) or a capable API model with careful prompts, parsing and cost caps. Pointwise yes/no remains a strong cheap baseline when you have log-probabilities, and pairwise or setwise prompts are the choice when a smaller model must be robust to input order. The next lessons add a third option, widely offered as open checkpoints: an LLM fine-tuned as a pointwise reranker.

> **key:** Pick the formulation by its failure mode: pointwise needs calibration, pairwise needs many calls, listwise needs a long context and a good initial order. Most practical gains come from controlling those failure modes (swapping, shuffling, cascades, distillation), not from a cleverer single prompt.

**Quiz:** Your listwise reranker works well on BM25 input but degrades badly when you switch the first stage to a new retriever that returns candidates in a near-random order. Which fix targets the cause?
A. Increase the window step so fewer windows are needed
B. Lower the temperature to 0
C. Shuffle the input several times and aggregate the rankings, or use a student trained with shuffled inputs
D. Switch to query likelihood, which is order-free but needs no changes

*Answer:* C. Shuffle the input several times and aggregate the rankings, or use a student trained with shuffled inputs. The symptom is order sensitivity: repairs fall back to the input order, and from a poor start a relevant passage must win many windows in a row, so model mistakes compound. Permutation self-consistency marginalizes the order out, and RankVicuna/RankZephyr train on shuffled inputs for the same reason. Temperature 0 makes outputs repeatable, not order-invariant.

**Quiz:** Why did RankGPT's distilled 440M DeBERTa reranker beat its ChatGPT teacher on BEIR?
A. It was trained on human relevance labels as well
B. It ranks each passage with a stable deterministic score instead of an occasionally malformed or inconsistent permutation
C. It used a longer context window than ChatGPT
D. It reranked 1000 passages instead of 100

*Answer:* B. It ranks each passage with a stable deterministic score instead of an occasionally malformed or inconsistent permutation. The student learns the teacher's preferences through a pairwise RankNet loss but scores each passage with a deterministic forward pass, so it avoids the teacher's missing ids, repetitions and window-to-window inconsistency. The authors attribute the gap to this stability.

## Lesson 8: Fine-tuned LLM pointwise rerankers: RankLLaMA and Qwen3-Reranker

So far the LLM was used zero-shot: a general model plus a prompt. The other road is to **fine-tune** the LLM as a cross-encoder: feed it the query and one passage, train it on labeled pairs, and read one score. This is monoT5's true-token idea from the cross-encoder course, with a decoder LLM in place of T5. You lose the free choice of criteria that prompting gives (partly; see the instruction below) and gain a reranker that needs one forward pass per candidate and nothing decoded.

**RankLLaMA** (Ma et al., 2023) fine-tunes Llama-2-7B on MS MARCO. The input is `query: {Q} document: {D}</s>`, where `</s>` is the end-of-sequence token, and a linear layer turns the last layer's vector at that token into a scalar score. It is trained with a contrastive loss on 15 hard negatives per query taken from the top 200 of its first-stage retriever (LoRA, low-rank adaptation, trains small added weight matrices instead of the whole model, which keeps memory manageable), and at inference reranks that retriever's top 200. On DL19 and DL20 (the 2019 and 2020 TREC Deep Learning tracks) passage ranking the 7B pipeline tied RankGPT4 on DL19 (75.6) and beat it by 6.8 nDCG@10 points on DL20 (the 13B model: 0.4 and 7.3), while scoring candidates in parallel. For MS MARCO documents (about 1,500 tokens on average; only 24% fit in BERT's 512) it reads the first 2,048 tokens in one pass instead of splitting the document.

**Animation: Qwen3-Reranker: instruction in, two logits out**
1. The input is one chat turn: a fixed system message (answer only yes or no), then the instruction, the query and the document.
2. The assistant turn is pre-filled with an empty think block, so the very next token is the answer. One forward pass computes it; nothing is generated.
3. Keep only the logits of the tokens yes and no, softmax the two, and use p(yes) as the score. Candidates are independent, so a batch scores many at once.

**Qwen3-Reranker** (Zhang et al., 2025) frames reranking exactly that way. It is trained with a supervised loss, minus the log-probability of the correct label, yes for relevant pairs and no for the others, and checkpoints are then merged. It comes in 0.6B, 4B and 8B sizes with a 32K context. The **instruction** is part of the input, so a task description can steer the same weights; the model card reports that instructions typically improve results by 1% to 5% and recommends writing them in English.

```
prefix = ('<|im_start|>system\nJudge whether the Document meets the requirements based on the Query '
          'and the Instruct provided. Note that the answer can only be "yes" or "no".<|im_end|>\n'
          '<|im_start|>user\n')
suffix = '<|im_end|>\n<|im_start|>assistant\n<think>\n\n</think>\n\n'
yes, no = tok.convert_tokens_to_ids('yes'), tok.convert_tokens_to_ids('no')
P = tok.encode(prefix, add_special_tokens=False)
S = tok.encode(suffix, add_special_tokens=False)

@torch.no_grad()
def score(inst, query, docs, max_length=512):
    texts = [f'<Instruct>: {inst}\n<Query>: {query}\n<Document>: {d}' for d in docs]
    enc = tok(texts, truncation=True, return_attention_mask=False,
              max_length=max_length - len(P) - len(S))      # P, S: prefix, suffix ids
    enc['input_ids'] = [P + x + S for x in enc['input_ids']]
    enc = tok.pad(enc, return_tensors='pt')                   # padding_side='left'
    last = model(**enc).logits[:, -1, :]                       # answer position
    two = torch.stack([last[:, no], last[:, yes]], dim=1)
    return torch.softmax(two, dim=1)[:, 1].tolist()
```
*Scoring with Hugging Face transformers, following the model card (AutoModelForCausalLM, left padding so the last position is the answer in every row; P, S are the prefix and suffix token ids). We ran it with the model in float32; a bfloat16 load shifts scores in the 2nd or 3rd decimal.*

Try the instruction. Query: *how to remove duplicates from a list*. Eight candidates: some explain the idea in prose, some show code, one is about a different language and two are off topic. We score them twice, with the model card's default web-search instruction and with *Given a programming question, retrieve passages that answer it with a runnable code example*.

**Predict:** Only the instruction changes; the query and passages are identical. Will the passages with code examples move up?

*Answer:* Yes, but mostly by pushing prose down. The pure-prose order-preserving answer P3 falls from 0.934 to 0.724 and the pandas prose P7 from 0.934 to 0.042, while the code passages stay at 0.97 or above and the Java snippet rises from 0.968 to 0.994. Under the default instruction the prose P1 ranked third; now the three code passages take the top three places. No retraining: only the text of the instruction changed.

**Animation: Qwen3-Reranker-0.6B p(yes) under two instructions (this run)**
1. Default instruction: retrieve passages that answer the web search query.
2. Custom instruction asking for code. Prose without code drops (P3 0.72, P7 0.04); code passages stay near 1. Off-topic passages stay near 0 under both.

**On SciFact.** We reranked the BM25 top 20 of all 300 test claims (BM25 alone: 0.677 nDCG@10) with Qwen3-Reranker-0.6B, each input cut to 512 tokens. It scored **0.757**. The MS MARCO MiniLM cross-encoder (ms-marco-MiniLM-L6-v2, inputs cut at its usual 256 tokens) on the same BM25 top 20 scored 0.685 in our run, barely above BM25: SciFact is far from the web-search data MiniLM was trained on, and on in-domain MS MARCO queries it gains much more. (The search courses quote 0.685 for this cross-encoder on the RRF top 20; the two setups differ and match only by coincidence.) Per claim the LLM reranker beat MiniLM on 72 claims and lost on 23.

The price is speed. On 2 CPU threads, with other jobs running, the 0.6B model scored about 1.5 pairs per second at 256 tokens and 0.6 at 512, while MiniLM did 40 pairs per second at 256 in the same session; on a busy integrated GPU, Qwen3-Reranker managed 5.5 pairs per second at 512 tokens. Those are rough figures from busy hardware; the ratio is what matters. That is what 596M parameters cost against MiniLM's 22.7M, about 26 times more.

Against zero-shot prompting the fine-tuned pointwise model wins on cost: one forward pass per candidate, no decoding, every candidate in one batch, and the shared prefix can be cached. A zero-shot listwise call instead decodes a permutation token by token, and sliding windows chain calls. The trade is flexibility: the instruction steers the criterion only as far as the training taught it to listen.

> **key:** A fine-tuned LLM reranker is a cross-encoder with a bigger, longer-context backbone: it reads one pair and returns one number (a linear head in RankLLaMA, p(yes) in Qwen3-Reranker). It is parallel and cheap per candidate compared with prompting, and the instruction is its knob.

**Quiz:** You need reranking of 50 candidates within about 200 ms, and product managers want to change the criterion per vertical (for example, prefer passages with code). Which design fits?
A. Zero-shot listwise reranking with an API model and a sliding window
B. PRP-Allpair with a 7B model
C. A small fine-tuned pointwise LLM reranker, such as Qwen3-Reranker-0.6B on a datacenter GPU with inputs cut to a few hundred tokens, with a per-vertical instruction
D. A reasoning reranker that thinks before every candidate

*Answer:* C. A small fine-tuned pointwise LLM reranker, such as Qwen3-Reranker-0.6B on a datacenter GPU with inputs cut to a few hundred tokens, with a per-vertical instruction. Pointwise scoring is one batched forward pass with no decoding, and the instruction carries the per-vertical criterion. The 5.5 pairs per second measured earlier on a busy integrated GPU would need about 9 s for 50 pairs; a datacenter GPU scores 50 short pairs in one batched pass. Listwise and reasoning rerankers decode many tokens in sequence, and Allpair needs 2,450 calls for 50 candidates.

**Quiz:** RankLLaMA reads `query: {Q} document: {D}</s>` and puts a linear layer on the last token. Why did the authors stress that it can score MS MARCO documents without MaxP passage splitting?
A. The linear layer is cheaper than BERT's pooling
B. A 2,048-token input holds about 77% of the documents whole, while only 24% fit in 512 tokens
C. Documents in MS MARCO are shorter than passages
D. Decoders cannot attend to more than one passage

*Answer:* B. A 2,048-token input holds about 77% of the documents whole, while only 24% fit in 512 tokens. The MS MARCO documents average about 1,500 tokens. A 512-token model must split them and pool passage scores (MaxP, from the cross-encoder course); RankLLaMA reads the first 2,048 tokens in one go, which covers about 77% of documents entirely.

## Lesson 9: Reasoning rerankers: spending test-time compute on hard queries

Some queries are hard because relevance needs a chain of inference, not word or meaning overlap. **BRIGHT** (Su et al., 2024) collects 1,384 such queries in 12 datasets from domains such as biology, economics, math and coding. One is a math question: *Let k = 2008^2 + 2^2008. What is the units digit of k^2 + 2^k?* The relevant document is a different problem, about integers coprime to every term of a sequence, which shares no words with the query but **uses the same theorem**. The embedding model that led the MTEB leaderboard (the Massive Text Embedding Benchmark) at the time scored 59.0 nDCG@10 there and 18.3 on BRIGHT.

Rerankers trained on MS MARCO struggle too. In the BRIGHT paper's reranking table BM25 alone averages 14.3 nDCG@10. Reranking its top 10 with a MiniLM cross-encoder gave 13.1, and its top 100 gave 8.3; GPT-4 listwise reranking of the top 10 gave 17.4. The idea of a **reasoning reranker** is to let the model think before it judges, spending test-time compute (generated tokens) on each decision, as reasoning models do on math (optional background: *Test-time compute scaling: sampling, search and thinking longer*).

**Rank1** (Weller et al., 2025) is a pointwise reranker of this kind. The authors had DeepSeek R1 (an open reasoning model from DeepSeek that writes a long chain of thought before answering) reason about 635,264 MS MARCO query and passage pairs with the prompt *Determine if the following passage is relevant to the query. Answer only with 'true' or 'false'.*, kept 386,336 traces after filtering out ones that disagreed with trusted labels and rebalancing, and fine-tuned Qwen2.5 base models of 7B, 14B and 32B on them with LoRA. At inference the model writes a chain inside `<think> ... </think>` (capped at 8,192 generated tokens by default in their code) and the score is p(true) / (p(true) + p(false)) for the token after it.

**Animation: One Rank1 judgment**
1. The prompt holds the query and one passage and ends with an open <think> tag.
2. The model decodes a reasoning chain token by token: what the query asks, what the passage says, whether it really answers. This is where the time goes.
3. It closes the chain and emits true or false. The ranker reads the probabilities of true and false at that position and keeps the chain as an explanation.

On BRIGHT, reranking a strong first stage's top 100 (BM25 on queries expanded with GPT-4o reasoning, 26.5 average), RankLLaMA-7B scored 13.9 and MonoT5-3B 16.8, both below the list they reranked; Rank1-7B scored 27.5 and Rank1-32B 29.4. Reasoning lets the reranker at least keep up with a reasoning-aware first stage, where non-reasoning rerankers destroyed it. Two later systems train the reasoning with reinforcement learning: **Rank-R1** (Zhuang et al., 2025) puts a reasoning step into a setwise prompt and rewards only a correct pick in the right format, matching supervised training with 18% of its data; **ReasonRank** (Liu et al., 2025) trains a listwise reranker on 13K examples synthesized with R1, then RL.

**What does a chain cost?** We ran qwen3:8b locally (Ollama, on an integrated GPU) on 10 SciFact claim and abstract pairs, once with thinking on and once off. With thinking it generated 264 tokens per judgment on average (152 to 334) and took 6.5 s per pair; without, 0.18 s, about 35 times faster; thinking changed the verdict on 3 of the 10 pairs. That is roughly 25 ms per generated token on a busy, shared GPU (other jobs were running, so the times are rough). This chart is a simple estimate: decode time = reasoning tokens times the time per output token (TPOT), with all candidates either batched together or judged one after another.

**Animation: Reranking latency from reasoning tokens (stated model)**
1. At TPOT 20 ms, a 300-token chain takes about 6 s even when all candidates decode in one batch (batching makes each step slower in practice; this is a lower bound).
2. Judged one after another, 20 candidates at 300 tokens is about 2 minutes. This is the cost that pointwise reasoning multiplies by N.
3. Rerank 100 candidates one at a time and the same chains take about 10 minutes. ReasonRank's answer is one reasoning chain per listwise window instead of one per passage; on 8 BRIGHT datasets it was 2 to 2.7 times faster than Rank1 at the same 7B size.

So reasoning rerankers belong where they pay: a router sends only hard queries (long, multi-step, code or math, where cheap rerankers disagree) to them, and they see only the top few candidates of a cheaper reranker. Thinking longer is not free accuracy either: forcing Rank1 to think longer with budget forcing (from the s1 paper: suppress the end of the chain and append Wait so the model keeps reasoning) hurt in the authors' first experiments, and they observed it overthinking, for example marking every passage non-relevant for a COVID-19 query because none named one specific market. Its chains can be shown to users as explanations, but a chain is not guaranteed to be the reason for the score (optional background: *Chain-of-thought faithfulness and monitorability*).

> **warn:** A reasoning reranker multiplies decode cost by the number of candidates. Without routing and a short candidate list it can be slower than the whole rest of the search stack by orders of magnitude.

**Quiz:** Which query should a router send to a reasoning reranker?
A. A pasted stack trace asking which library function to use instead
B. "weather in Paris tomorrow"
C. "iphone 15 case blue"
D. "facebook login"

*Answer:* A. A pasted stack trace asking which library function to use instead. The stack trace needs inference: understanding the error and matching it to documentation that may share few words with it, like BRIGHT's coding sets. The others are navigational or keyword queries that a cross-encoder handles well, so reasoning tokens would be wasted.

**Quiz:** Rank1 generates a chain for every candidate. ReasonRank, a listwise reasoning reranker, was 2 to 2.7 times faster on BRIGHT. Why?
A. It uses a smaller model
B. It skips the first-stage retriever
C. It runs without a GPU
D. It writes one reasoning chain per window of passages instead of one per passage, so far fewer output tokens are decoded

*Answer:* D. It writes one reasoning chain per window of passages instead of one per passage, so far fewer output tokens are decoded. Both were 7B models. Output tokens dominate the cost of reasoning, and ReasonRank's paper attributes its speed to processing many passages with a single chain, the reverse of the usual non-reasoning result where pointwise is fastest.

## Lesson 10: Build and evaluate an LLM reranker, and avoid contaminated test sets

Now measure instead of quoting papers. The collection is BEIR's SciFact (5,183 abstracts, 300 test claims), with BM25 as the first stage (0.677 nDCG@10). Every reranker sees the BM25 top 20. The zero-shot runs use qwen3:8b through Ollama, run locally, thinking off, temperature 0, on the same random 25 test claims; the cross-encoder and Qwen3-Reranker results cover those claims too. No API model was called.

**Animation: The evaluation pipeline**
1. Fix the first stage and the candidate depth, so every reranker sees exactly the same 20 abstracts per claim.
2. Listwise output is text and must be parsed (lesson 5's repair rules); pointwise scores go straight into a ranking. Log both, including every repair.
3. Score each claim separately and compare systems claim by claim on the same claims, never only by their averages.

```
def rank_window(query, docs):
    msgs = [{'role': 'system', 'content': 'You are RankGPT, an intelligent assistant ...'},
            {'role': 'user', 'content': f'I will provide you with {len(docs)} passages ...'},
            {'role': 'assistant', 'content': 'Okay, please provide the passages.'}]
    for i, d in enumerate(docs):
        msgs += [{'role': 'user', 'content': f'[{i+1}] {first_words(d, 100)}'},
                 {'role': 'assistant', 'content': f'Received passage [{i+1}].'}]
    msgs.append({'role': 'user', 'content': f'Search Query: {query}. Rank the ... [] > [] ...'})
    r = ollama_chat('qwen3:8b', msgs, think=False, temperature=0, num_predict=200)
    perm, errors = receive_permutation(len(docs), r['message']['content'])
    return [docs[i] for i in perm], errors      # errors: duplicates, out of range, missing
```
*Our listwise reranker: lesson 5's RankGPT prompt (abridged here) and parser, one window of all 20 candidates, passages cut to 100 words. The shuffled run applies a fixed random permutation to the 20 candidates first.*

**Animation: nDCG@10 on 25 SciFact test claims, BM25 top 20 (this run)**
1. BM25 0.798, MiniLM cross-encoder 0.776, Qwen3-Reranker-0.6B 0.840, qwen3:8b 0-4 expected rating 0.863, listwise 0.797, listwise on shuffled input 0.800. 25 claims is a small sample: see the paired comparison below.

**Format failures.** Over 25 listwise calls on BM25-ordered input the parser repaired 3 responses: 3 duplicate ids, 0 out-of-range ids and 0 missing ids in total, each missing passage appended in input order. On shuffled input it repaired 3 (25 duplicates, 0 out of range, 0 missing). One response listed all 20 ids and then looped back over its last 14 until the 200-token output limit cut it off, adding 23 duplicate ids. A call read 3,607 prompt tokens and wrote 92 tokens on average, a median of 6.3 s per call on busy, shared hardware (other jobs were running, so treat the time as a rough upper figure). The pointwise runs never failed to parse; their weak spot was saturation: 475 of the 500 yes/no probabilities were above 0.999 or below 0.001, so close to 0 or 1 that many passages were nearly tied anyway, and in 4 calls the token Yes was missing from the top 20 alternatives altogether, leaving p(yes) at 0.

**Predict:** The listwise run is repeated with the 20 candidates shuffled before they enter the prompt. Same model, same candidates. What happens to nDCG@10?

*Answer:* Almost nothing: **0.797 on BM25 order, 0.800 shuffled**, although the shuffled list itself scores only 0.221 before reranking. Here one window holds all 20 candidates, so there is no conveyor belt to break. Over 100 candidates RankGPT collapsed on shuffled input because a relevant passage starting low must win in up to 9 windows in a row, so model mistakes compound (a consistent model would still lift the best 10). The catch is the other number: this listwise run did not beat BM25 at all. That is not a verdict on listwise reranking: a general 8B model with thinking off was never taught to output a permutation of 20 ids, and the fair comparison is a trained student such as RankZephyr, which the RankLLM code later in this lesson runs. In its outputs 26% of neighbouring ids were adjacent input positions, in either direction (a random order gives 10%), so it often listed input runs forwards or backwards instead of ranking.

**Compare per claim, not by averages.** For each claim take the difference in nDCG@10 between two systems, then resample the claims with replacement 10,000 times to get a 95% bootstrap interval for the mean difference. Listwise qwen3:8b against BM25: -0.001 (95% bootstrap interval -0.095 to +0.096; 3 better, 5 worse, 17 tied). Pointwise 0-4 against BM25: +0.065 (95% bootstrap interval -0.020 to +0.158; 4 better, 1 worse, 20 tied). Qwen3-Reranker-0.6B against listwise qwen3:8b: +0.043 (95% bootstrap interval +0.002 to +0.097; 4 better, 0 worse, 21 tied). An interval that crosses 0 means these 25 claims cannot tell the two apart; that is the usual outcome for a small private set, and the reason to grow it before deciding.

```
# Requires a CUDA GPU for vLLM and a Java runtime for the prebuilt Pyserini index.
from rank_llm.retrieve.retriever import Retriever
from rank_llm.rerank.listwise import ZephyrReranker
from rank_llm.evaluation.trec_eval import EvalFunction
from rank_llm.retrieve.topics_dict import TOPICS

retrieved = Retriever.from_dataset_with_prebuilt_index('dl19')   # BM25 top 100
reranker = ZephyrReranker()                                       # RankZephyr 7B
reranked = reranker.rerank_batch(requests=retrieved, populate_invocations_history=True)
print(EvalFunction.from_results(retrieved, TOPICS['dl19']))       # nDCG@10 by default
print(EvalFunction.from_results(reranked, TOPICS['dl19']))
```
*The same experiment on TREC DL19 with the RankLLM toolkit, from its README. It also logs every LLM invocation and can count malformed responses.*

**Can you trust the benchmark?** Two problems are specific to LLM rerankers. First, **contamination**: TREC DL, MS MARCO and BEIR are on the web, so an LLM may have seen the queries or passages in training. RankGPT's authors built NovelEval-2306 for this reason: 21 questions about events after GPT-4's release (for example the 2023 Palme d'Or), 20 Google results each, labelled 0, 1 or 2. Second, **unjudged documents**: on DL19, 96.1% of RankLLaMA's top 10 had human judgments but only 83.5% of Rank1-7B's. After the authors judged the gaps, most were relevant, and Rank1-7B went from 66.1 to 78.6 nDCG@10, above RankLLaMA-7B's 76.9. A new kind of reranker can look worse simply because the old pool never judged what it finds.

The defense is a private set you control: recent or internal queries the model cannot have seen, candidates pooled from every system you compare, graded labels with written guidelines (an LLM judge can help, with checks against human labels), and paired per-query comparisons as above. For more depth, optional follow-up courses cover them: *Search evaluation basics* (building a test set), *Avoiding overfitting to a public query set* (contamination and sealed test sets) and *Ranking metrics* (paired tests).

> **key:** Evaluate an LLM reranker like any other stage: fixed candidates, per-query metrics, paired comparisons, logged parse failures, an order-shuffling check, and a test set the model could not have memorized and whose judgments cover what the new system retrieves.

**Quiz:** Your new reasoning reranker scores 8 points below RankLLaMA on DL19 nDCG@10, but your annotators prefer its top 10 when they read both. What should you check first?
A. Whether the temperature was 0
B. What fraction of each system's top 10 has human judgments: unjudged documents count as non-relevant
C. Whether DL19 has enough queries for a t-test
D. Whether nDCG@10 should be replaced by MRR

*Answer:* B. What fraction of each system's top 10 has human judgments: unjudged documents count as non-relevant. That is exactly the Rank1 finding: its top 10 had far more unjudged passages, most of them relevant, and judging them reversed the comparison (66.1 to 78.6). Low Judged@10 makes a public score a lower bound for a system that finds new documents.

**Quiz:** On 25 private claims, reranker A beats reranker B by +0.02 mean nDCG@10: 6 claims better, 4 worse, 15 tied, and the 95% bootstrap interval is -0.01 to +0.05. What do you conclude?
A. A is better, because its mean is higher
B. B is better, because the interval includes negative values
C. Run a t-test on the two means instead
D. The data cannot separate them yet: label more claims (or accept the cheaper one) before deciding

*Answer:* D. The data cannot separate them yet: label more claims (or accept the cheaper one) before deciding. Only 10 of 25 claims moved, and the interval crosses 0, so the sign of the difference is not settled. Growing the set narrows the interval; until then, pick on cost or latency. A test on the two means without pairing throws away the per-claim structure.

## Sources

- [Sun et al. 2023, Is ChatGPT Good at Search? Investigating LLMs as Re-Ranking Agents (RankGPT)](https://arxiv.org/abs/2304.09542)
- [RankGPT reference implementation (rank_gpt.py)](https://github.com/sunnweiwei/RankGPT)
- [Qin et al. 2023, LLMs are Effective Text Rankers with Pairwise Ranking Prompting (PRP)](https://arxiv.org/abs/2306.17563)
- [Sachan et al. 2022, Improving Passage Retrieval with Zero-Shot Question Generation (UPR)](https://arxiv.org/abs/2204.07496)
- [Zhuang et al. 2024, A Setwise Approach for Effective and Highly Efficient Zero-shot Ranking with LLMs](https://arxiv.org/abs/2310.09497)
- [llm-rankers: pointwise, pairwise, listwise and setwise implementations](https://github.com/ielab/llm-rankers)
- [Pradeep et al. 2023, RankVicuna: Zero-Shot Listwise Document Reranking with Open-Source LLMs](https://arxiv.org/abs/2309.15088)
- [Pradeep et al. 2023, RankZephyr: Effective and Robust Zero-Shot Listwise Reranking](https://arxiv.org/abs/2312.02724)
- [Tang et al. 2024, Found in the Middle: Permutation Self-Consistency Improves Listwise Ranking](https://arxiv.org/abs/2310.07712)
- [Zhuang et al. 2023, Beyond Yes and No: Improving Zero-Shot LLM Rankers via Scoring Fine-Grained Relevance Labels](https://arxiv.org/abs/2310.14122)
- [Ma et al. 2023, Fine-Tuning LLaMA for Multi-Stage Text Retrieval (RankLLaMA)](https://arxiv.org/abs/2310.08319)
- [Zhang et al. 2025, Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models](https://arxiv.org/abs/2506.05176)
- [Qwen3-Reranker-0.6B model card](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B)
- [Weller et al. 2025, Rank1: Test-Time Compute for Reranking in Information Retrieval](https://arxiv.org/abs/2502.18418)
- [Rank1 code (rank1.py)](https://github.com/orionw/rank1)
- [Zhuang et al. 2025, Rank-R1: Enhancing Reasoning in LLM-based Document Rerankers via Reinforcement Learning](https://arxiv.org/abs/2503.06034)
- [Liu et al. 2025, ReasonRank: Empowering Passage Ranking with Strong Reasoning Ability](https://arxiv.org/abs/2508.07050)
- [Su et al. 2024, BRIGHT: A Realistic and Challenging Benchmark for Reasoning-Intensive Retrieval](https://arxiv.org/abs/2407.12883)
- [Parry, MacAvaney and Ganguly 2024, Top-Down Partitioning for Efficient List-Wise Ranking](https://arxiv.org/abs/2405.14589)
- [Sharifymoghaddam et al. 2025, RankLLM: A Python Package for Reranking with LLMs](https://arxiv.org/abs/2505.19284)
- [RankLLM toolkit (castorini/rank_llm)](https://github.com/castorini/rank_llm)
