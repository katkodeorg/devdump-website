# Evaluating generated text: metrics, LLM judges and human preference

Why open-ended output is hard to score, where BLEU, ROUGE and BERTScore fail, judge biases and fixes, Bradley-Terry ratings, human agreement, and paired bootstrap significance.

Applied AI · Core · 6 lessons · about 95 minutes · https://devdump.katkode.com/courses/llm-generation-eval

Why it matters: Measures the quality of open-ended LLM output reliably.

Prerequisites: [LLM-as-judge for relevance labeling](https://devdump.katkode.com/courses/llm-as-judge.md), [Search evaluation basics: precision, recall, MAP, MRR and nDCG](https://devdump.katkode.com/courses/study-search-evaluation-basics.md)

## What you will learn

- Compute BLEU and ROUGE for a candidate and explain, with published evidence, why overlap metrics misjudge correct paraphrases
- Explain position, verbosity and self-preference bias in LLM judges and apply swap, length-control and judge-separation fixes
- Fit a Bradley-Terry rating from pairwise votes and explain why online Elo depends on vote order
- Design a blind pairwise human study and compute Cohen's kappa for three-way preference labels
- Build a task-specific regression suite and compute a paired bootstrap confidence interval for a score change

## Lesson 1: Why open-ended output is hard to score

In search evaluation the system picks from a fixed set of documents, and a label says how relevant each one is. A generator instead writes **new text**: a summary, an answer, a reply. There is no fixed list of candidates to label in advance, and many different outputs can be equally good.

Quality also has several dimensions at once: is it **correct** and faithful to the sources, **complete**, **helpful** for this user, in the right **format** and tone, and **safe**? One number rarely captures all of them.

Liu et al. (EMNLP 2016, the Empirical Methods in Natural Language Processing conference) give a compact example from dialogue. The context is "Hey John, what do you want to do tonight?" then "Why don't we go see a movie?". The reference reply is "Nah, I hate that stuff, let's do something active." A model replies "Oh sure! Heard the film about Turing is out!", a perfectly reasonable answer that shares no words with the reference. BLEU, built step by step in lesson 2, scores an output by how many of its words and short word sequences also appear in the reference, so this reply scores 0.

Any evaluator that compares to one reference punishes valid diversity. Evaluators that do not use a reference must instead understand the task, which brings its own errors.

**Animation: The main families of generation evaluators**
1. When the task has a checkable answer (code that must pass tests, a number, a label), use the check. It is cheap and exact. Open-ended text usually lacks one.
2. Reference metrics compare the output with one or more human-written references. Cheap and repeatable, but they need references and reward surface overlap.
3. An LLM judge reads the output (and maybe a reference or rubric) and grades it or picks the better of two. Scalable, but it has known biases.
4. Every automatic evaluator is only trusted after checking it against careful human judgments on your task, which themselves approximate what users want.

Keep two levels apart. **Segment level** asks whether a metric ranks individual outputs the way people do. **System level** asks whether it ranks whole systems (averaged over a test set) the way people do. Novikova et al. (EMNLP 2017) compared 21 automatic metrics on end-to-end natural language generation (NLG) systems, single trained models that turn structured data such as a restaurant's name, food and price range into a description, and found they only weakly reflect human judgments of individual outputs, while being more reliable at the system level. Averaging cancels some noise, which is why a metric can be useless for spotting a bad answer yet still roughly order two systems.

> **key:** An evaluator is a measuring instrument. Before trusting any number it produces, check how often it agrees with careful human judgment on your task, at the level (single output or whole system) at which you will use it.

**Quiz:** Why is an open-ended task such as summarization harder to score than a classification task?
A. Summaries are longer, so metrics run slower
B. Many different outputs can be equally good, so there is no single correct answer to compare against
C. Classification has no notion of quality
D. Summaries cannot be read by humans reliably

*Answer:* B. Many different outputs can be equally good, so there is no single correct answer to compare against. With classification, one label is correct and a match check suffices. With open-ended text, the space of valid outputs is huge, so overlap with one reference is a weak proxy and a judge must actually understand the content.

**Quiz:** A metric correlates poorly with human ratings of single responses but orders five systems the same way humans do. How should you use it?
A. Use it to flag individual bad responses in production
B. Never use it for anything
C. Use it, with care, to compare whole systems on a test set, not to judge single outputs
D. Use it only on outputs shorter than the reference

*Answer:* C. Use it, with care, to compare whole systems on a test set, not to judge single outputs. Novikova et al. found the same pattern: metrics are more reliable at the system level than at the segment level, because averaging over many outputs cancels some per-output errors.

## Lesson 2: BLEU, ROUGE and BERTScore, and where they fail

**BLEU** (Bilingual Evaluation Understudy; Papineni et al., ACL 2002, the annual meeting of the Association for Computational Linguistics) was built for machine translation (MT). The name says the goal: an automatic understudy that stands in for human judges of translations. It counts how many of the candidate's n-grams (runs of n words, for n = 1 to 4) appear in the reference. Counts are **clipped**: a word only matches as many times as it occurs in the reference, so repeating "the" cannot inflate the score. Dividing the clipped matches by the candidate's total number of n-grams of that length gives an n-gram precision, p 1 to p 4: the share of the candidate's n-grams that the reference confirms. The four precisions are combined with a geometric mean, the fourth root of their product, so a single zero precision makes the whole score zero.

A **brevity penalty** stops very short candidates from scoring high precision by saying little. The penalty is 1 when the candidate is at least as long as the reference, and e raised to (1 minus r over c) when it is shorter, where c is the candidate length and r the reference length: a candidate half as long as the reference has r over c equal to 2, so its score is multiplied by e to the minus 1, about 0.37.

$$
\text{BLEU} = \text{BP} \cdot \exp\Big(\sum_{n=1}^{4} \tfrac{1}{4} \log p_n\Big), \qquad \text{BP} = \min\big(1,\; e^{\,1 - r/c}\big)
$$
*In words: BLEU is the brevity penalty times the geometric mean of the four clipped n-gram precisions p_n; c is the candidate length and r the reference length. Scores are usually computed over a whole test corpus.*

**ROUGE** (Recall-Oriented Understudy for Gisting Evaluation; Lin, 2004) was built for summarization and is recall-oriented. ROUGE-N is the fraction of the reference's n-grams that appear in the candidate: ROUGE-1 counts single words, ROUGE-2 two-word sequences. ROUGE-L uses the **longest common subsequence**: the longest sequence of words that appears in both texts in the same order, not necessarily adjacent. Its length divided by the reference length is the recall, divided by the candidate length the precision, and the reported ROUGE-L score combines the two as an F-score, the harmonic mean 2PR over (P plus R) used for F1 in search evaluation, which stays close to the smaller of the two.

**Predict:** Reference: "the demo was moved to friday since the lead is sick". Candidate A: "as the lead is ill the demo is now on friday" (correct). Candidate B: "the demo was moved to monday since the lead is sick" (wrong day). Which scores higher on BLEU and ROUGE?

*Answer:* B, by a wide margin. B shares 10 of 11 words in the same order, so overlap metrics love it even though its single changed word makes it wrong. A carries the right meaning in different words and is punished. The figure below computes the numbers.

**Animation: Unigram matches against the reference**
1. Two candidates of 11 words each against one 11-word reference.
2. A: 6 of 11 words match after clipping (the second "is" is clipped, since the reference has only one). Unigram precision 6/11 = 0.545.
3. B: 10 of 11 words match. The only miss is the word that makes B wrong: monday. Unigram precision 10/11 = 0.909.
4. Longer n-grams widen the gap. A shares only "the lead is" as a trigram and no 4-gram; B keeps 4 of 8 four-grams because the error sits in the middle.

**Animation: Overlap metrics for the two candidates**
1. Candidate A (correct paraphrase). Sentence BLEU is exactly 0 because the 4-gram precision is 0 and the geometric mean multiplies it in. This is why sentence-level BLEU needs smoothing (a small count added to empty precisions) and BLEU is meant for corpora.
2. Candidate B (wrong day): BLEU 0.702, ROUGE-1 0.909, ROUGE-2 0.8, ROUGE-L 0.909. Every overlap metric prefers the wrong answer.

BLEU is also not one number. Post (WMT 2018, the Conference on Machine Translation; [A Call for Clarity in Reporting BLEU Scores](https://arxiv.org/abs/1804.08771)) found differences as high as 1.8 BLEU points (papers report BLEU times 100, so 0.702 is written 70.2) between commonly used configurations of the same metric, mainly from how the reference is tokenized (split into words and punctuation marks) and normalized (for example, whether upper and lower case count as the same), and released SacreBLEU so papers report one standard configuration with a version signature.

**BERTScore** (Zhang et al., ICLR 2020, the International Conference on Learning Representations) replaces exact matching with similarity of **contextual embeddings**. A pretrained transformer such as BERT (Bidirectional Encoder Representations from Transformers) turns each token into a vector that depends on the words around it, so "bank" gets different vectors in "river bank" and "bank account", and tokens with similar meanings get vectors that point in similar directions. Each token in the reference is matched to its most similar token in the candidate (greedy matching by cosine similarity), and vice versa. Cosine similarity is the dot product of two vectors divided by the product of their lengths, the cosine of the angle between them: 1 when they point the same way, 0 when they are at right angles. Recall averages the best match of each reference token; precision averages the best match of each candidate token; F1 combines them with the same harmonic mean as ROUGE-L.

Optional **idf** (inverse document frequency) weighting gives rare words more weight: a word's weight is minus the log of the fraction of reference sentences that contain it, so a word found in every reference counts zero. **Baseline rescaling** fixes readability: raw scores bunch in a narrow high band, because even unrelated sentences get fairly similar embeddings. The authors average BERTScore over a million random sentence pairs from Common Crawl web text to get a baseline b, then report (score minus b) over (1 minus b), which maps that baseline to 0 and a perfect match to 1.

$$
R_{\text{BERT}} = \frac{1}{|x|} \sum_{x_i \in x} \max_{\hat{x}_j \in \hat{x}} \mathbf{x}_i^{\top} \hat{\mathbf{x}}_j, \qquad P_{\text{BERT}} = \frac{1}{|\hat{x}|} \sum_{\hat{x}_j \in \hat{x}} \max_{x_i \in x} \mathbf{x}_i^{\top} \hat{\mathbf{x}}_j
$$
*x is the reference, x-hat the candidate; token embeddings are normalized, so the dot product is the cosine similarity.*

**Animation: Greedy matching with toy embeddings**
1. Cosine similarity between each reference token and each candidate token. Simplified: hand-made 3-dimensional toy vectors, not real BERT embeddings.
2. Recall: for each reference row take the best match. "sick" matches "ill" at 0.99 even though the strings differ. R = (1.0 + 1.0 + 0.99) / 3 = 0.997.
3. Precision does the same per candidate column; here it is also 0.997. Exact-match ROUGE-1 for this pair would be 2/3, because "ill" is not "sick".

Soft matching fixes paraphrase, but it does not check facts. In the same toy space, "monday" and "friday" have cosine 0.99: words that play the same role often sit close together, so a swapped entity can cost very little.

The evidence across tasks often uses **Spearman correlation**: rank the outputs once by the metric and once by human rating, then correlate the two rankings. It is 1 when the metric orders them exactly as people do and near 0 when its order is unrelated.

- **Dialogue** (Liu et al. 2016): on Twitter, BLEU-2, which uses only one- and two-word sequences, had a Spearman correlation of 0.36 with human ratings and ROUGE 0.12; on Ubuntu technical chat they were 0.04 and 0.05, while two halves of the human raters correlated at 0.95 and 0.96.

- **Summarization** (Goyal et al. 2022): people overwhelmingly preferred GPT-3 summaries, yet those scored more than 7 ROUGE-L points below a fine-tuned model, lower even than the trivial Lead-3 baseline (copy the article's first three sentences) in prior work. BERTScore and question answering (QA) based metrics, which turn one text into questions and check whether the other gives the same answers, also failed to reflect the preference.
- **Translation** (Kocmi et al. 2021, Microsoft): over 3,344 pairs of MT systems with human judgments, the chart below shows how often each metric picked the same winner as humans.

In that chart, **ChrF** is an F-score over character n-grams, so it partly credits shared word stems. Pretrained metrics (BERTScore, BLEURT, Prism, COMET) build on neural models trained on large amounts of text. **BLEURT** (Sellam et al., 2020) fine-tunes BERT to predict human quality ratings from a reference and candidate pair. **Prism** (Thompson and Post, 2020) trains a multilingual translation model and uses it as a paraphraser, scoring a candidate by how probable the model finds it as a rewording of the reference. **COMET** (Crosslingual Optimized Metric for Evaluation of Translation) reads the source, the translation and the reference and is trained to predict human quality scores.

**Animation: Agreement with humans on which MT system is better (Kocmi et al.)**
1. Accuracy over all 3,344 system pairs. String overlap metrics (BLEU, ChrF) sit near 75%.
2. Pretrained metrics do better, and COMET, which is trained on human quality judgments, leads at 83.4%. The authors (in 2021) recommend a pretrained metric such as COMET as primary and advise against BLEU; newer metrics are re-ranked every year in the metrics task of the Conference on Machine Translation.

> **warn:** Overlap metrics measure closeness to a reference, not correctness. A fluent answer with one wrong fact can outscore a correct paraphrase. They also penalize outputs that are better than, but different from, the reference, which is common once a strong LLM writes the outputs.

**Quiz:** You switch your summarizer from a fine-tuned model to a prompted LLM. ROUGE-L drops by 7 points. What should you conclude?
A. The new summarizer is clearly worse
B. Nothing yet: run a human or validated-judge comparison, because ROUGE penalizes summaries that differ in style from the references
C. ROUGE-L must be replaced by ROUGE-1
D. The references are wrong and should be deleted

*Answer:* B. Nothing yet: run a human or validated-judge comparison, because ROUGE penalizes summaries that differ in style from the references. Goyal et al. saw exactly this: GPT-3 summaries scored over 7 ROUGE-L points lower than a fine-tuned model while people strongly preferred them. The fine-tuned model was trained to imitate the reference style, which overlap metrics reward.

**Quiz:** In the BERTScore toy, the reference token "sick" and candidate token "ill" have similarity 0.99. Which statement is true?
A. BERTScore recall counts "sick" as fully unmatched
B. BERTScore requires the candidate and reference to have equal length
C. BERTScore is identical to ROUGE-1 when idf weighting is off
D. BERTScore gives partial credit for paraphrases, but it would also give near-full credit to many factual swaps

*Answer:* D. BERTScore gives partial credit for paraphrases, but it would also give near-full credit to many factual swaps. Greedy embedding matching rewards meaning-similar words, fixing the paraphrase problem. It does not verify facts, and words of the same type (weekdays, names, numbers) can be close in embedding space.

## Lesson 3: LLM judges for generation: modes, biases and fixes

The LLM-as-judge course showed how to prompt a model to label relevance, measure its agreement with humans, and fix position bias by judging both orders and counting inconsistent verdicts as ties. For open-ended generation the same tool is used in three modes described by Zheng et al. in MT-Bench, the chat benchmark from that course, whose letters stand for multi-turn, not machine translation:

- **Pairwise comparison**: which of two answers is better (or a tie).
- **Single-answer grading**: a score, say 1 to 10, for one answer, ideally against an explicit rubric.
- **Reference-guided grading**: the judge also sees a reference answer, which helps on math and reasoning where judges otherwise miss errors.

This lesson goes deeper on the three biases that matter most for generation and on fixes with published evidence.

**Position bias.** Wang et al. (2023) showed how far it can go: with ChatGPT as the evaluator, Vicuna-13B (an open chat model with 13 billion parameters, fine-tuned from Meta's LLaMA on conversations users shared from ChatGPT) could be made to beat ChatGPT on 66 of 80 queries just by changing the order in which the two answers appear. Their fixes:

1. **Balanced Position Calibration**: evaluate in both orders and average the scores.
2. **Multiple Evidence Calibration**: make the judge write its evidence (explanation) before the score, and sample several judgments.
3. **Human-in-the-loop Calibration**: route items where verdicts vary most across orders to people.

**Verbosity bias.** Judges tend to prefer longer answers. Dubois et al. ([Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475)) measured how gameable the AlpacaEval benchmark was. AlpacaEval is automatic: for each of 805 fixed instructions, a judge built on GPT-4 Turbo compares the evaluated model's answer with a baseline model's answer, and the **win rate** is the average probability that the judge prefers the evaluated model, so 50% means "as good as the baseline". By only asking the baseline model itself (GPT-4 Turbo, `gpt4_1106_preview`) to be more concise or more detailed, its win rate ranged from 22.9% to 64.3%.

Their fix is a regression. They fit a logistic model of the judge's preference: a sum of terms passed through the logistic function, sigma of z equals 1 over (1 plus e to the minus z), which turns any number into a probability between 0 and 1, with 0 mapping to 50%. The terms are a model term, an instruction-difficulty term, and a **length term**: a coefficient phi times $\tanh$ of the standardized length difference (the difference divided by its standard deviation). tanh, the hyperbolic tangent, is an S-shaped curve that runs from minus 1 to 1 and flattens out near both ends, so a gap of 3 standard deviations counts barely more than a gap of 2: the authors wanted length to have strong diminishing returns. The **length-controlled win rate** is the model's prediction with the length term set to zero, answering "what would the judge prefer if both answers had the same length?"

$$
P(\text{m preferred over b}) = \sigma\Big(\theta_m - \theta_b + \phi_{m,b} \tanh\Big(\frac{\text{len}_m - \text{len}_b}{\text{std}}\Big) + (\psi_m - \psi_b)\gamma_x\Big)
$$
*Dubois et al., Eq. 1. theta is each model's quality, phi the length weight, psi and gamma the instruction-difficulty term. sigma turns the sum into a probability; dropping the tanh term gives the length-controlled preference.*

**Animation: How a length term shifts a judge's preference**
1. Two equally good models (quality gap 0). With a length weight of 1, the longer one wins about 68% of comparisons when it is 1 standard deviation longer. Simplified: parameters are illustrative, not fitted values.
2. A slightly better model (gap 0.3) that writes shorter answers loses at negative length differences. The length-controlled curve still shows its true edge, about 57%.
3. With no length effect (phi = 0) the curves coincide. The regression estimates phi from data instead of assuming it.

**Animation: Win-rate range when only verbosity is changed (Dubois et al.)**
1. Raw AlpacaEval: the same baseline model ranges from 22.9% to 64.3% when only prompted to be concise or verbose.
2. Length-controlled: 41.9% to 51.6%. The correction also raised AlpacaEval's Spearman correlation with Chatbot Arena (a leaderboard built from human votes, lesson 4) from 0.94 to 0.98.

**Self-preference.** A judge may favour text written by itself. In MT-Bench, Zheng et al. saw hints of this but could not establish it. Panickssery et al. (2024) went further: GPT-4 and Llama 2 can tell their own outputs from others' with non-trivial accuracy out of the box, and when they fine-tuned models, self-preference strength rose linearly with self-recognition ability.

The practical fix is separation: use a judge from a different model family from the systems being compared, as Anthropic's evaluation guide also advises ("evaluate with a different model from the one used to generate the evaluated output"), and check the judge on a human-labelled subset that includes outputs from each system.

> **key:** A safe default for generation judging: pairwise or rubric grading with the explanation before the verdict; both orders, with disagreement treated as a tie; report and control length; a judge outside the model families being compared; and a human-labelled subset to measure agreement before every major change.

**Quiz:** Your new prompt makes answers about twice as long, and your LLM judge's pairwise win rate jumps from 50% to 68%. What is the best next step?
A. Ship it: 68% is a clear win
B. Check whether the gain survives at matched length, for example with a length-controlled regression or a human review of a sample
C. Switch the judge to single-answer grading, which has no length bias
D. Shorten the old answers by truncation and re-run

*Answer:* B. Check whether the gain survives at matched length, for example with a length-controlled regression or a human review of a sample. Dubois et al. showed verbosity alone can move a win rate by tens of points. Estimate the preference at equal length (or ask people) before attributing the gain to quality. Single-answer grading is not immune to length bias, and truncation damages the baseline.

**Quiz:** Which mitigation targets position bias specifically?
A. Using a judge from a different model family
B. Fitting a tanh length term
C. Evaluating both orders and combining the results
D. Adding a reference answer to the prompt

*Answer:* C. Evaluating both orders and combining the results. Balanced Position Calibration (Wang et al.) and swap-and-tie (Zheng et al.) run both orders so that position effects cancel or show up as ties. A different-family judge targets self-preference; the length term targets verbosity.

**Quiz:** You compare your fine-tuned model against a competitor, using the base model of your fine-tune as the judge. Your model wins 61%. Which concern is most specific to this setup?
A. Self-preference: the judge may recognise and favour text that resembles its own outputs
B. Position bias cannot occur in this setup
C. The judge is too small to read both answers
D. Pairwise comparisons cannot produce win rates above 60%

*Answer:* A. Self-preference: the judge may recognise and favour text that resembles its own outputs. Panickssery et al. linked self-recognition to self-preference. A judge closely related to one contestant is not neutral. Re-judge with an unrelated model family and validate on human labels.

## Lesson 4: Pairwise preference, Elo and Bradley-Terry ratings

Saying which of two answers is better is easier than giving an absolute grade, and it sidesteps disagreements about what a 7 out of 10 means. **Chatbot Arena** (Chiang et al., 2024) is the best-known system built on this. A user writes a prompt, two anonymous models answer side by side, and the user votes for one, a tie, or both bad; the names are revealed only after the vote. The paper reports over 240K votes from about 90K users covering more than 50 models.

Thousands of pairwise votes then have to become one rating per model.

The **Elo** system, named after Arpad Elo, who designed it for chess, updates ratings online, after every game. With ratings $R_A$ and $R_B$, A's expected score is 1 over (1 plus 10 to the power of the gap $R_B$ minus $R_A$, divided by 400), the formula below; after the game, A's rating moves by $K$ times (actual minus expected), where the actual score is 1 for a win, 0.5 for a tie and 0 for a loss. The 400 sets the scale: a player 400 points higher has expected odds of 10 to 1, an expected score of 10/11, about 0.91, and 200 points higher gives odds of the square root of 10, about 3.2 to 1, an expected score of about 0.76. Two models at 1000 each expect 0.5, so with $K = 32$ the winner gains 16 points.

$$
E_A = \frac{1}{1 + 10^{(R_B - R_A)/400}}, \qquad R_A \leftarrow R_A + K\,(S_A - E_A)
$$
*Standard Elo expected score and update. K controls how much one game moves the rating.*

The Arena team (LMSYS, the Large Model Systems Organization) found [considerable variability](https://lmsys.org/blog/2023-12-07-leaderboard/) in online Elo ratings and moved to the **Bradley-Terry (BT)** model (Bradley and Terry, 1952), which assumes each model has a fixed strength and fits all votes at once by **maximum likelihood**: choose the strengths that make the observed votes most probable. The win probability is the logistic function of the strength gap, which is exactly a logistic regression with one coefficient per model. Their blog counts ties as half a win and half a loss. The Arena paper says BT coefficients are "better for the purpose of statistical estimation".

$$
P(m \text{ beats } m') = \frac{1}{1 + e^{\,\xi_{m'} - \xi_m}}, \qquad \text{rating}_m = 1000 + \frac{400}{\ln 10}\,\xi_m
$$
*BT win probability (Arena paper, Eq. 2): 1 over (1 plus e to the power of the other model's strength minus m's). Multiplying the strengths xi by 400/ln 10 puts them on the familiar Elo scale; the 1000 offset is an arbitrary anchor (here, the mean).*

Where does 400 over ln 10 come from? Elo writes odds as powers of 10, Bradley-Terry as powers of e. Since 10 to the power d/400 equals e to the power d times ln 10 / 400, an Elo gap of d points is a strength gap of d times ln 10 / 400, so multiplying strengths by 400 / ln 10, about 173.7, gives Elo points. Taking logs also shows what a strength gap means: the log odds, or **logit**, ln(p / (1 minus p)), of one model beating another equals their strength gap.

A toy with three models and 60 votes (ties dropped): A beat B 14 to 6, A beat C 16 to 4, and B beat C 12 to 8. A script fits BT by maximum likelihood and also runs online Elo ($K = 32$, start at 1000) over the same 60 votes in different orders.

**Predict:** The script feeds the same 60 votes to online Elo in two different orders. Will both orders produce the same ranking?

*Answer:* No. Online Elo moves ratings most for the latest games, so the order alone can flip the ranking. Bradley-Terry fits all votes at once and gives the same ratings for any order.

**Animation: Same 60 votes, different rating methods**
1. Bradley-Terry fit: A 1128.7, B 974.1, C 897.3. Its predicted win rates (A over B 0.709, A over C 0.791, B over C 0.609) closely match the observed 0.70, 0.80, 0.60.
2. Online Elo, order 1: all 12 of C's wins arrive last. C ends on top at 1051.7, ahead of A at 990.2. Recent games dominate.
3. Online Elo, order 2: C's wins arrive first. Now C is last at 838.6 and B (1081.3) edges out A (1080.1). Same votes, opposite story.
4. Averaging online Elo over 1,000 random orders gives 1117.5, 976.1, 906.4, close to BT. BT gets there directly because it ignores order by design.

A rating needs an uncertainty. A 95% **confidence interval** is a range built by a procedure that, over many repeated samples of votes, would contain the true value 95% of the time. The Arena paper builds confidence intervals for the BT coefficients (it considered the bootstrap, explained below, and "sandwich" robust standard errors, a formula for the uncertainty of a maximum-likelihood fit that stays valid when the model's assumptions only roughly hold, and deploys the latter) and derives a rank for each model as 1 plus the number of models whose lower bound is above its upper bound. Ties in rank are allowed.

The **bootstrap** measures uncertainty by treating the sample as a stand-in for the population. Below, a script bootstraps our toy: resample the 60 votes with replacement (a vote can be drawn several times, another not at all) 1,000 times, refit BT each time, and take the 2.5th and 97.5th percentiles. It then repeats the exercise with 360 votes in the same proportions. Six times the votes should shrink the intervals by about the square root of 6, roughly 2.45, because the uncertainty of an estimate falls with the square root of the sample size.

**Animation: 95% bootstrap intervals for BT ratings (axis: rating minus 800)**
1. 60 votes: A 1059 to 1228, B 882 to 1047, C 805 to 972. A's lower bound is above B's upper bound, so A ranks 1. B and C overlap, so both rank 2.
2. 360 votes with the same win proportions: A 1099 to 1166, B 941 to 1004, C 866 to 927. Intervals are about 2.5 times narrower, none overlap, and the ranks become 1, 2, 3.

How good are crowd votes? The Arena paper compared crowd votes with two expert graders on sampled battles: crowd and experts agreed 72.8% to 83.1% of the time, the two experts agreed 79.4% to 89.8%, and a GPT-4 judge agreed with the experts 76.3% to 81.0%. Crowd preference is noisy but not far from expert disagreement.

Two caveats for your own use. A public arena's prompts come from its visitors, so its ranking describes that prompt distribution, not your product's. And a preference vote reflects everything a voter likes about an answer, not only its correctness, so validate it against the criteria your product cares about.

> **warn:** Do not rank by raw win percentage when models faced different opponents: beating weak models inflates it. BT accounts for who played whom, though it gives each model one strength across all prompts. And never report a ranking without intervals; with few votes, neighbouring models are often statistically tied.

**Quiz:** Why did Chatbot Arena move from online Elo to Bradley-Terry?
A. Elo cannot handle more than two models
B. BT needs fewer votes because it ignores ties
C. Elo ratings cannot be shown on a 400-point scale
D. Online Elo depends on vote order and favours recent games; BT fits all votes at once assuming fixed strengths, giving stabler estimates and better intervals

*Answer:* D. Online Elo depends on vote order and favours recent games; BT fits all votes at once assuming fixed strengths, giving stabler estimates and better intervals. The toy showed it: the same 60 votes gave opposite Elo rankings in different orders. The LMSYS blog cites variability in the online algorithm and describes BT as the maximum likelihood estimate of the underlying Elo model.

**Quiz:** Model X beats model Y in 60% of head-to-head votes. Roughly how far apart are they on the Elo-style BT scale?
A. About 20 points
B. About 70 points
C. About 200 points
D. About 400 points

*Answer:* B. About 70 points. The BT logit gap is ln(0.6/0.4) = 0.405. Multiplying by 400/ln 10 = 173.7 gives about 70 points. A 400-point gap would mean about a 91% win rate.

**Quiz:** Two models' 95% rating intervals overlap substantially. What should a leaderboard say?
A. They share a rank: the data cannot separate them yet
B. The one with the higher point estimate is better
C. The one with fewer votes is better
D. Drop the model with the wider interval

*Answer:* A. They share a rank: the data cannot separate them yet. Following the Arena rank rule, a model is only ranked below another when the other's lower bound exceeds its upper bound. Overlap means more votes are needed before claiming an order.

## Lesson 5: Designing human evaluations and measuring agreement

Every automatic evaluator in this course is checked against people, so the human evaluation itself must be trustworthy. The main design choices:

- **Pairwise or absolute.** Pairwise ("which is better, or tie?") is easier to answer consistently and directly gives a win rate; absolute scales (1 to 5 per criterion) give scores you can track over time but drift between annotators.
- **One criterion at a time.** Ask separately about correctness, completeness and tone, or say which dominates; a single "overall quality" invites each annotator to weigh them differently.
- **Blind and randomized.** Hide which system wrote which answer (Chatbot Arena reveals model names only after the vote), and randomize which side each system appears on.
- **Guidelines with examples**, including what counts as a tie and how to treat an answer that is both fluent and wrong.
- **Overlap.** Have at least two people label a shared subset so you can measure agreement before trusting the rest.

**Animation: A human preference study with an agreement gate**
1. Sample prompts from the traffic you care about and generate both systems' answers.
2. Strip system names and randomize which answer is on the left, so neither identity nor position can sway the vote.
3. Measure agreement on the overlap subset first. Low agreement usually means the task or guidelines are ambiguous; check the guidelines first, then each annotator against the others.
4. Only when agreement is acceptable do you aggregate labels into a win rate, with a confidence interval (lesson 6).

The agreement statistic is **Cohen's kappa**, which you computed in the LLM-as-judge course: $\kappa = (p_o - p_e)/(1 - p_e)$, observed agreement corrected by the agreement two annotators would reach by chance given how often each uses each label. Here it is applied to a pairwise study with three labels: **A** better, **tie**, **B** better.

Two annotators labelled the same 20 answer pairs. The table below is their confusion matrix, as in the LLM-as-judge course: one row per label of annotator 1, one column per label of annotator 2, and each cell counts the pairs that got that combination. Annotator 1 used A 8 times, tie 5 and B 7; annotator 2 used A 8, tie 4 and B 8. By chance, both pick A with probability 8/20 times 8/20, so out of 20 pairs we expect 8 x 8 / 20 = 3.2 chance agreements on A.

**Animation: Two annotators on 20 pairs (rows annotator 1, columns annotator 2)**
1. Observed counts. Row sums 8, 5, 7 and column sums 8, 4, 8 are each annotator's label frequencies.
2. Agreements on the diagonal: 6 + 2 + 5 = 13 of 20, so p_o = 0.65.
3. Expected counts if both labelled at random with their own frequencies: row sum x column sum / 20. The diagonal sums to 3.2 + 1.0 + 2.8 = 7, so p_e = 7/20 = 0.35.
4. Back to observed counts. Of the 7 disagreements, 5 involve a tie; only 2 are outright flips (A versus B). Among the 13 pairs where both picked a side, they agreed on 11.

$$
\kappa = \frac{p_o - p_e}{1 - p_e} = \frac{0.65 - 0.35}{1 - 0.35} = 0.4615
$$
*kappa = (0.65 minus 0.35) / (1 minus 0.35) = 0.30 / 0.65, about 0.46, computed by script from the confusion matrix above. Agreement is 65%, but less than half of the possible improvement over chance is realised.*

What to do with a kappa of 0.46 depends on where the disagreements are. Here they cluster on the tie label, which points at the guideline, not the annotators: one person calls "both fine, slightly different style" a tie, the other picks a side. A written tie rule (for example, "tie only when neither answer has an error and the differences are stylistic") plus a short calibration round on examples is the usual fix, followed by a fresh overlap sample to re-measure.

Experts disagree too. In the Chatbot Arena study, two expert graders agreed on 79.4% to 89.8% of sampled battles, so a target of perfect agreement is unrealistic for open-ended preference.

> **warn:** Do not report raw percent agreement alone. With skewed labels (say 90% of pairs are ties) two annotators agree often by chance. Report kappa with the confusion matrix, and say how ties were handled.

**Quiz:** Two annotators reach observed agreement 0.80 on a pairwise study where chance agreement is 0.50. What is Cohen's kappa?
A. 0.30
B. 0.50
C. 0.60
D. 0.80

*Answer:* C. 0.60. kappa = (0.80 - 0.50) / (1 - 0.50) = 0.30 / 0.50 = 0.60.

**Quiz:** In the toy, 5 of 7 disagreements involve the tie label. Which change most directly targets that?
A. Hire annotators who never use ties
B. Write an explicit tie rule with examples, run a calibration round, then re-measure kappa on a fresh overlap sample
C. Drop all pairs that any annotator called a tie, then report kappa on the rest
D. Switch to a 1 to 10 scale

*Answer:* B. Write an explicit tie rule with examples, run a calibration round, then re-measure kappa on a fresh overlap sample. The disagreement is about what a tie means, which is a guideline problem. Dropping ties after the fact inflates agreement and biases the win rate; forbidding ties forces random picks on truly equal pairs.

## Lesson 6: Task-specific eval sets, regression tests and significance

Public benchmarks rarely match your product. A **task-specific eval set** is a list of inputs from your own task, each with what a good output must do: an exact answer, a checkable property, or a rubric for a judge. Build it like this:

1. **Sample real traffic** (logs, support tickets), stratified so each important slice (intent, language, length, customer tier) is represented.
2. **Add edge cases on purpose.** Anthropic's evaluation guide lists irrelevant or nonexistent input, overly long input, harmful input, and ambiguous cases where even humans would disagree.
3. **Prefer automatic grading** where possible (code checks, string match, a validated judge). The same guide puts it bluntly: "More questions with slightly lower signal automated grading is better than fewer questions with high-quality human hand-graded evals."
4. **Freeze a test portion** that you do not look at while iterating, as in prompt optimization: if you keep tuning against the same items, you fit their quirks, and the score on them overstates how the change does on new inputs.

A **regression test** runs the whole eval set on every change: a new prompt, model version, retriever or temperature. Because both versions see the same items, compare them **per item**: which items went from pass to fail, which from fail to pass, and how each slice moved. A small average gain can hide a broken slice.

**Animation: An eval suite as a regression gate**
1. Every change runs against the same frozen eval set, old and new side by side.
2. Graders score each output. Per-item results make the comparison paired: the same input, two versions.
3. The overall delta gets a confidence interval. A release decision uses the interval and the slices, not just the point estimate.

A worked example, computed by a script. Old and new prompts are graded pass or fail on the same **50 items**. Old passes 34 (0.68), new passes 39 (0.78): a gain of **+0.10**. Per item: both pass on 31, only new passes on 8, only old passes on 3, both fail on 8.

**Predict:** Is a 10-point gain on 50 items enough to claim the new prompt is better?

*Answer:* Not on its own. Only 11 items changed outcome (8 improved, 3 got worse); the other 39 tell you nothing about the difference. Resampling those items shows the gain could plausibly be zero or negative. The bootstrap below quantifies it.

The **paired bootstrap** (used for MT significance since Koehn, EMNLP 2004): draw 50 items with replacement from the 50 (an item can be drawn several times, another not at all), recompute new minus old on that resample, repeat 10,000 times, and read the 2.5th and 97.5th percentiles as a 95% confidence interval. Resampling **items**, with both systems' results kept together, is what makes it paired.

```
import random

def paired_bootstrap(old, new, B=10_000, seed=0):
    """old, new: per-item scores on the same items, in the same order."""
    rng = random.Random(seed)
    n = len(old)
    deltas = []
    for _ in range(B):
        idx = [rng.randrange(n) for _ in range(n)]
        deltas.append(sum(new[i] - old[i] for i in idx) / n)
    deltas.sort()
    return deltas[int(0.025 * B)], deltas[int(0.975 * B) - 1]
```
*Paired bootstrap confidence interval for the difference in mean score.*

**Animation: 10,000 bootstrap deltas (new minus old), 50 items**
1. Distribution of the resampled gain. It centres on the observed +0.10 but is wide, because only 11 items differ between the versions.
2. 809 of 10,000 resamples (8.1%) show no gain or a loss. The 95% interval is -0.02 to +0.22: it includes zero, so the evidence is not conclusive.

Two comparisons from the same script:

- **Unpaired** bootstrap (resampling each version's scores independently) gives -0.08 to +0.28, much wider. It throws away the fact that the same items are easy or hard for both versions.
- With **400 items** in the same proportions, the paired interval is +0.055 to +0.145: now clearly above zero.

The width shrinks with $\sqrt{n}$. A normal approximation makes the trade-off easy to plan: the half-width is about $1.96\, s_d / \sqrt{n}$, where $s_d$ is the standard deviation of the per-item difference (0.46 here).

Why 1.96 and the square root? The mean difference over n items has a standard error of $s_d$ over the square root of n, because the variance of an average of n independent items is the item variance divided by n. For a roughly normal (bell-shaped) estimate, 95% of the probability lies within 1.96 standard errors of the centre, so the half-width is 1.96 $s_d$ over the square root of n. Here the per-item difference is +1 on 8 items, -1 on 3 and 0 on 39; its mean is 0.10, and its standard deviation is the square root of (8 x 0.9 squared + 3 x 1.1 squared + 39 x 0.1 squared) / 49, which is 0.46.

**Animation: 95% CI half-width for a paired difference**
1. With s = 0.46, 50 items give a half-width near 0.13 and 400 items near 0.045. Pinning the gain down to within 3 points either way needs about (1.96 x 0.46 / 0.03) squared = 903 items. To reliably detect a gain that small, say 8 times in 10, you need roughly twice as many.
2. If the two versions differ on fewer items (more ties per item), s drops. At s = 0.3 the same precision needs far fewer items. Paired designs help exactly by lowering s.

Kocmi et al. reached the same conclusion for machine translation: alongside choosing a better metric, they recommend running a paired significance test before claiming one system beats another. And if you compare many variants against one baseline, some will look significant by luck; correct for multiple comparisons or confirm the winner on fresh items. Luck adds up: with 10 independent tests at the 5 percent level, the chance that at least one looks significant with no real effect is 1 minus 0.95 to the power 10, about 40 percent. The simplest correction, Bonferroni's, divides the 5 percent by the number of comparisons, so with 10 variants each needs a 99.5 percent interval that excludes zero, which keeps the chance of any false win at 5 percent or less.

> **key:** Report a gain as an interval, computed by resampling items with both systems paired. If the interval includes zero, say "not distinguishable on this set" and either add items or keep the old version. Check slices as well as the average.

**Quiz:** Your paired bootstrap 95% interval for new minus old is -0.01 to +0.15. What is the correct summary?
A. The new version is 7 points better
B. The new version is worse
C. The data are consistent with no improvement; the eval set is too small to separate them
D. The bootstrap failed because the interval is not symmetric

*Answer:* C. The data are consistent with no improvement; the eval set is too small to separate them. An interval that includes zero means you cannot rule out no difference at the 95% level. Add items, or treat the change as unproven. Bootstrap intervals need not be symmetric.

**Quiz:** Why is the paired interval (-0.02 to +0.22) narrower than the unpaired one (-0.08 to +0.28) on the same data?
A. Pairing uses more resamples
B. Pairing keeps each item's old and new result together, so item difficulty, which affects both versions, cancels out of the difference
C. The unpaired method has a bug
D. Pairing drops the items where both versions pass

*Answer:* B. Pairing keeps each item's old and new result together, so item difficulty, which affects both versions, cancels out of the difference. Most items are easy or hard for both versions. Resampling them together removes that shared variation from the difference; resampling separately adds it back as noise.

**Quiz:** You want to measure a change in pass rate to within 2 points, and the per-item difference has standard deviation about 0.4. Roughly how many items do you need for a 95% half-width of 0.02?
A. About 160
B. About 400
C. About 1,500
D. About 10,000

*Answer:* C. About 1,500. n is about (1.96 x 0.4 / 0.02) squared = 39.2 squared, about 1,537 items; reliably detecting a 2-point gain takes roughly twice that. Small eval sets can only detect large changes.

## Sources

- [Papineni et al.: BLEU, a Method for Automatic Evaluation of Machine Translation (ACL 2002)](https://aclanthology.org/P02-1040/)
- [Lin: ROUGE, a Package for Automatic Evaluation of Summaries (2004)](https://aclanthology.org/W04-1013/)
- [Zhang et al.: BERTScore, Evaluating Text Generation with BERT (ICLR 2020)](https://arxiv.org/abs/1904.09675)
- [Liu et al.: How NOT To Evaluate Your Dialogue System (EMNLP 2016)](https://arxiv.org/abs/1603.08023)
- [Goyal, Li, Durrett: News Summarization and Evaluation in the Era of GPT-3](https://arxiv.org/abs/2209.12356)
- [Kocmi et al.: To Ship or Not to Ship, an Extensive Evaluation of Automatic Metrics for MT](https://arxiv.org/abs/2107.10821)
- [Wang et al.: Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926)
- [Dubois et al.: Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475)
- [Panickssery, Bowman, Feng: LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076)
- [Chiang et al.: Chatbot Arena, an Open Platform for Evaluating LLMs by Human Preference](https://arxiv.org/abs/2403.04132)
- [Koehn: Statistical Significance Tests for Machine Translation Evaluation (EMNLP 2004)](https://aclanthology.org/W04-3250/)
- [Anthropic docs: Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
