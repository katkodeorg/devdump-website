# Automatic prompt optimization: APE, OPRO and DSPy

Why hand-tuned prompts break, how APE, OPRO and DSPy search instructions and demos against a metric, why the dev-set winner is inflated, and what managed optimizers do.

Applied AI · Core · 5 lessons · about 78 minutes · https://devdump.katkode.com/courses/prompt-optimization

Why it matters: Searches for better prompts and few-shot examples against a metric instead of hand-tuning.

Prerequisites: [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md), [LLM-as-judge for relevance labeling](https://devdump.katkode.com/courses/llm-as-judge.md)

## What you will learn

- Explain why hand-tuned prompts are brittle across wording, format and models, citing measured effects
- Describe how APE proposes and filters instructions and how OPRO's meta-prompt uses a scored trajectory
- Explain DSPy signatures, modules and optimizers, including BootstrapFewShot traces and MIPROv2's search
- Compute the standard error of a dev score and explain the winner's curse when selecting among many prompts
- Set up train, validation and test splits and judge what a managed optimizer such as Bedrock actually measures

## Lesson 1: Why hand-tuned prompts are brittle

From the prompting course you know the parts of a good prompt: rules, delimited inputs, a few examples, and room to reason. What that course could not tell you is **which** wording, which examples and which format will work best for *your* model on *your* task. Engineers usually find out by trial and error: edit, eyeball a handful of outputs, edit again.

This lesson shows why that loop is unreliable, and reframes prompt writing as a search problem that a program can run.

Kojima et al. (NeurIPS 2022) found that adding a short **reasoning trigger** such as "Let's think step by step." before the answer makes a model reason before answering (zero-shot chain of thought). The APE paper (Automatic Prompt Engineer, by Zhou et al., published at ICLR 2023, the International Conference on Learning Representations) lists in its Table 7 how much the exact trigger matters for InstructGPT (`text-davinci-002`, OpenAI's GPT-3 model further trained to follow instructions) on MultiArith, a set of arithmetic word problems. The meaning of most triggers is nearly the same; the accuracy is not.

**Animation: Zero-shot reasoning triggers on MultiArith (APE, Table 7)**
1. Accuracy of the same model on the same problems, changing only the trigger phrase. Without a trigger the model scores 17.7%.
2. Selected human-written triggers with similar meaning span 57.5% to 78.7%. Dropping the words "step by step" costs 21 points.
3. A trigger found automatically by APE, "Let's work this out in a step by step way to be sure we have the right answer.", beats the best human one: 82.0% versus 78.7%. These are 2022 models; newer models often reason without a trigger, so the exact phrase matters less, but the best wording still differs by model and has to be measured.

Format matters as much as wording. Sclar et al. (ICLR 2024) varied only meaning-preserving formatting of few-shot prompts (separators, casing, spacing between fields) and saw accuracy differences of **up to 76 points** with LLaMA-2-13B, Meta's LLaMA-2 model with 13 billion parameters. The sensitivity did not go away with larger models, more examples or instruction tuning (extra training on instructions paired with good responses), and which format was best only weakly correlated between models.

The best prompt is also **model-specific**. On GSM8K, the grade-school math word problems from the prompting course, APE's trigger beat "Let's think step by step." with InstructGPT (43.0% versus 40.7%), but when the OPRO paper (Optimization by PROmpting, from Google DeepMind) re-tested both with PaLM 2-L, the large version of Google's PaLM 2 model, the APE trigger scored 58.8% against 71.8%.

> **warn:** Misconception: "a prompt that works is a good prompt". A hand-tuned prompt is fitted to one model, one task and the handful of examples you looked at. Change the model, the data or even the separator characters and the ranking of prompts can change.

The authors of DSPy (Declarative Self-improving Python, a Stanford framework covered in lesson 3) compare hand-tuned prompt strings to "hand-tuning the weights for a classifier". The fix is the same as in machine learning: define what good means as a number, collect examples, and let an algorithm search. **Automatic prompt optimization** has four ingredients:

1. A **search space**: the instruction text, the few-shot demonstrations, sometimes the format.
2. A **metric** that scores one output against one example (exact match, F1, a code check, or a validated LLM judge). F1 gives partial credit for overlapping answers: precision is the share of the output's words that appear in the reference, recall is the share of the reference's words that appear in the output, and F1 is their harmonic mean: twice their product divided by their sum, $2PR/(P+R)$, with P for precision and R for recall.
3. A **dev set** (development set) of labelled examples to score candidates on.
4. A **proposer** that suggests new candidates (usually another LLM) and a **budget** of calls.

$$
\rho^{*} = \arg\max_{\rho} \; \frac{1}{|D|} \sum_{(Q,A) \in D} f(\rho, Q, A)
$$
*APE's formulation: D is the dev data, each example a question Q with correct answer A, and f(rho, Q, A) scores the target model's output on Q when instruction rho is put in front. Average f over D and keep the rho with the highest average. No gradients needed.*

**Animation: Prompt optimization as a search loop**
1. The proposer LLM sees a few examples of the task and writes candidate prompts.
2. Each candidate is run by the target LLM on the dev set, and the metric scores every output. A candidate's score is its average.
3. Iterative methods feed the scores back so the next round builds on what worked. OPRO shows them to the proposer LLM; MIPRO (lesson 3) fits a statistical model of which choices score well and lets it pick what to try next.
4. When the budget runs out, the highest-scoring candidate wins. Its dev score is biased upward because it was chosen for being high, so a separate test set gives the honest number.

**Predict:** You write 30 candidate prompts, score each on the same 20 dev examples, and pick the top scorer at 90%. Is 90% a fair estimate of what it will score in production?

*Answer:* No. With only 20 examples each score is noisy (one example is 5 points), and you picked the candidate whose noise happened to be most favourable. The winner's dev score is biased upward. This is the **winner's curse**, and lesson 4 measures it with a simulation. The cure is a held-out set that played no part in the choice.

> **key:** Prompt optimization is search: candidates (instructions and demos), a metric, a dev set to score on, and a proposer. Everything else in this course is a choice of proposer, a way to spend the budget, or a way to keep the final number honest.

**Quiz:** Your team tuned a prompt by hand to 91% on model X. Leadership switches to model Y. What does the evidence in this lesson suggest?
A. The prompt will keep roughly its 91% because its meaning has not changed
B. Re-run the search on model Y with the same metric and dev set, because the best prompt and format are model-specific
C. Add "You are an expert" to the prompt, since personas transfer across models
D. Only the few-shot examples need changing, never the instruction

*Answer:* B. Re-run the search on model Y with the same metric and dev set, because the best prompt and format are model-specific. Sclar et al. found format performance only weakly correlates between models, and on GSM8K the APE trigger beat "Let's think step by step." with InstructGPT (43.0% versus 40.7%) but lost with PaLM 2-L (58.8% versus 71.8%). Keep the metric and data, and re-optimize for the new model.

**Quiz:** Which ingredient, if missing, makes automatic prompt optimization impossible rather than just slower?
A. A large proposer model
B. Thousands of training examples
C. A metric that can score an output on an example
D. Access to the target model's gradients

*Answer:* C. A metric that can score an output on an example. Search needs a way to compare candidates. Small dev sets work (OPRO used 3.5% of the GSM8K training set) and APE, OPRO and DSPy are all black-box, so no gradients are needed. Without a metric there is nothing to maximize.

## Lesson 2: APE and OPRO: language models that write prompts

**APE** (Automatic Prompt Engineer, Zhou et al., ICLR 2023) treats an instruction as a program to be synthesized from examples. Step one is **instruction induction**: show an LLM a few input-output pairs and ask it to infer the instruction. In the paper's main experiments it used five demonstrations per task and the forward template below. Forward means the instruction slot comes last, so the model writes the instruction simply by continuing the text left to right.

```
I gave a friend an instruction and five inputs. The friend read
the instruction and wrote an output for every one of the inputs.
Here are the input-output pairs:

Input: prove      Output: disprove
Input: on         Output: off
...

The instruction was <COMPLETE>
```
*APE's forward generation template (Figure 2 of the paper), filled here with antonym pairs from its Figure 1. The LLM completes the last line, and sampling it many times gives a pool of candidate instructions.*

Step two is **scoring**. Each candidate is prepended to held-in training inputs (examples from the training data, kept apart from the test set) and run by the target model. APE uses either **execution accuracy** (1 if the output matches the label, else 0) or the **log probability** of the correct answer, $\log P(A \mid [\rho; Q])$: the log of the probability the target model gives to producing the answer A when the instruction rho is followed by the input Q. Log probability gives a smoother signal when all candidates are weak, because an instruction that makes the right answer more likely scores better even while the model still gets it wrong.

Scoring every candidate on every example is expensive, so APE scores all candidates on a small subset, keeps the promising ones, scores those on a fresh non-overlapping subset, and repeats until a few remain for a full evaluation. Optionally, an LLM resamples variants of the best ones with "Generate a variation of the following instruction while keeping the semantic meaning."

**Animation: APE on the antonym task (negated log probabilities from the paper's Figure 1)**
1. Four proposals from the demos, scored by negative log probability of the correct outputs (the loss: lower is better). Two proposals misread the task as string reversal.
2. Filter: keep the best scorers (lowest loss, here 0.26 and 0.28), discard the reversal ideas.
3. Optional resampling: an LLM writes semantic variants of a kept instruction, which are scored the same way.
4. Select the lowest loss: "write the opposite of the word given." at 0.16. The paper found such iteration gives only marginal gains, so plain APE skips it by default.

Results: with InstructGPT as the target, APE instructions matched or beat human-written ones on **24 of 24** Instruction Induction tasks (a benchmark by Honovich et al. of 24 simple tasks such as antonyms and plurals) and **17 of 21** curated BIG-Bench tasks (Beyond the Imitation Game, a shared benchmark of 204 tasks). Pointed at zero-shot chain of thought, it found the trigger from lesson 1, which raised MultiArith from 78.7% to 82.0% and GSM8K from 40.7% to 43.0% over "Let's think step by step."

**OPRO** (Optimization by PROmpting, Yang et al., Google DeepMind, 2023) makes the LLM itself the optimizer. Its **meta-prompt**, the prompt given to the optimizer model, has three parts:

- the **optimization trajectory**: previously tried instructions with their training accuracy, **sorted in ascending order** so the best sit at the end;
- a few **task exemplars** (3 random training examples per step) showing where the instruction is inserted;
- **meta-instructions**, such as "Write your new text that is different from the old ones and has a score as high as possible."

Where APE paraphrases one good candidate, OPRO lets the optimizer see the whole history of what scored well and badly.

**Animation: One OPRO optimization step**
1. The harness builds the meta-prompt: the best 20 instructions so far with their scores (ascending), 3 random training exemplars, and the meta-instructions.
2. The optimizer is sampled 8 times at temperature 1.0 (the randomness setting: at 1.0 it samples from its plain token probabilities, so samples differ), giving 8 new candidate instructions. Several samples per step keep the search stable.
3. Each new instruction is inserted into the training questions and run by the scorer LLM (OPRO's name for the target model) at temperature 0 (greedy), so scores are repeatable.
4. Training accuracy is computed against the labels and the new (instruction, score) pairs join the trajectory. The next step's meta-prompt now includes them.
5. Repeat until no better instruction appears or the step budget runs out. Only then is the winner evaluated on the test set.

OPRO optimized on a small slice of data: **3.5%** of the GSM8K training set (about 260 problems) and 20% of each Big-Bench Hard task (the 23 BIG-Bench tasks on which earlier models had not beaten the average human rater), then evaluated the found instruction on the full test set. The chart shows GSM8K test accuracy with pre-trained PaLM 2-L (not instruction-tuned) as the scorer (OPRO paper, Table 4).

**Animation: GSM8K test accuracy, PaLM 2-L scorer (OPRO, Table 4)**
1. Baselines. The APE trigger that won on InstructGPT scores 58.8% here, below "Let's think step by step." at 71.8%.
2. Instructions found by OPRO: "Break this down." (PaLM 2-L as optimizer) at 79.9% and "Take a deep breath and work on this problem step-by-step." (PaLM 2-L-IT, the instruction-tuned version, as optimizer) at 80.2%.

> **tip:** Neither method needs gradients or weights: both only call model APIs. APE spends its budget on many independent proposals plus filtering; OPRO spends it on many sequential steps that each condition on the history. OPRO's authors note the trajectory makes the search sensitive to early low-quality candidates, which is why they sample several instructions per step (8 worked best in their ablation).

**Quiz:** Which piece of information does OPRO's optimizer see that APE's proposal step does not?
A. The target model's log probabilities
B. A sorted list of earlier instructions with their measured scores
C. The test set labels
D. Gradients of the loss with respect to the prompt tokens

*Answer:* B. A sorted list of earlier instructions with their measured scores. OPRO's meta-prompt carries the optimization trajectory: past instructions and their training accuracies in ascending order. APE proposes from demonstrations, and its resampling only paraphrases a kept instruction. Neither method looks at test labels or gradients.

**Quiz:** In APE's antonym example, two proposals read "reverse the input". Why does scoring on held-in examples, rather than just asking an LLM which instruction sounds best, catch this?
A. Because the metric runs the target model with each instruction and the reversal instructions produce wrong outputs
B. Because shorter instructions are always penalised
C. Because the proposer is forbidden from repeating words
D. It does not; APE relies on a human to remove them

*Answer:* A. Because the metric runs the target model with each instruction and the reversal instructions produce wrong outputs. APE scores an instruction by what it makes the target model do: with "reverse the input" the model reverses letters, the correct antonyms get low probability, and the candidate is filtered out. Plausibility to a reader is not the objective; task performance is.

## Lesson 3: DSPy: signatures, modules and optimizers

APE and OPRO optimize one instruction for one LLM call. Real systems chain calls: rewrite a query, retrieve, answer, check. **DSPy** (Khattab et al., Stanford, 2023) lets you write such a pipeline as a Python program and then **compile** it: an optimizer chooses instructions and demonstrations for every LLM call so that the whole program maximizes your metric. The project describes itself as a framework for programming, rather than prompting, language models. Three abstractions carry the idea.

A **signature** declares what one LLM call does: its input fields, output fields and an instruction. The short form is a string such as `"question -> answer"`. The class form adds types and a docstring; per the DSPy docs, the docstring becomes the task instructions, and without one DSPy writes "Given the fields X, produce the fields Y." Field types are validated with pydantic, a Python library that checks data against declared types.

A **module** decides how to call the LM for a signature. `dspy.Predict` makes one call; `dspy.ChainOfThought` adds a reasoning field before the outputs; `dspy.ReAct` (Reasoning and Acting) runs a tool-using loop in which the model alternates between reasoning, calling a tool and reading its result. Modules compose like layers in PyTorch. Each `Predict` inside a program is a **predictor**, and its instruction and demos are the parameters an optimizer may change.

```
from typing import Literal
import dspy

dspy.configure(lm=dspy.LM("provider/model-name"))

class Triage(dspy.Signature):
    """Classify a customer support ticket into one intent."""
    ticket: str = dspy.InputField()
    intent: Literal["billing", "bug", "account", "other"] = dspy.OutputField()

program = dspy.ChainOfThought(Triage)

def metric(example, pred, trace=None):
    return example.intent == pred.intent

optimizer = dspy.MIPROv2(metric=metric, auto="light")
compiled = optimizer.compile(program, trainset=train, valset=val)
compiled.save("triage.json")   # instructions and demos, per predictor
```
*A minimal DSPy program and compile step. train and val are lists of dspy.Example; the metric returns a bool or a number per example.*

**Animation: What compile does**
1. Inputs: your program, a trainset (labels needed only for the final output) and a metric.
2. Search-based optimizers score candidate configurations on a valset (validation set, the dev set of lesson 1). Pass one explicitly: for BootstrapRS, the random-search optimizer described shortly, the valset defaults to the trainset.
3. compile() returns a new program; the original is untouched. Its behaviour is fully described by each predictor's instruction and demos.
4. Compile once per program version, save, and serve the saved artifact. Compilation is a one-off cost, but the compiled prompt can be much longer than the original, so measure tokens and latency per request too.

The simplest real optimizer is **BootstrapFewShot**. A teacher (by default a copy of your program; optionally a stronger one) runs on training examples. The metric checks each run, and the **traces** of passing runs (the inputs and outputs of every predictor along the way) become demonstrations. This is how DSPy gets demos for intermediate steps nobody labelled, such as a generated search query.

Per the docs, the defaults are `max_bootstrapped_demos=4` traced demos, with raw labelled examples filling the rest up to `max_labeled_demos=16` in total per predictor (so up to 12 raw), and the example being bootstrapped is removed from the teacher's demos first so it cannot copy its own answer.

**Animation: BootstrapFewShot, simplified**
1. Start with no demos. Say max_bootstrapped is 2 for this toy.
2. Example 1: the teacher's run produces the right intent, so the whole trace (reasoning and answer) is kept.
3. Example 2: the run gives the wrong intent. The trace is thrown away, so bad reasoning never becomes a demo.
4. Example 3 passes. Two bootstrapped demos reached the cap, so the loop stops.
5. Remaining slots are filled with plain labelled examples (no reasoning), which the docs describe as ballast against bootstrap overfitting.

Other optimizers in the current DSPy docs, grouped by what they tune:

- **Demos**: `LabeledFewShot` (random labelled examples, no LM calls, the honest baseline); `BootstrapFewShotWithRandomSearch` (alias `BootstrapRS`: runs the bootstrap with many seeds, 16 candidate programs by default, and keeps the best on the valset); `KNNFewShot` (k nearest neighbours: for each input it embeds the input, meaning an embedding model turns the text into a vector so that texts with similar meaning get nearby vectors, then finds the k most similar training examples and bootstraps demos from them, at inference time).

- **Instructions**: `COPRO` (proposes `breadth` new instructions per round, 10 by default, for `depth` rounds, 3 by default, each round seeing earlier instructions with their scores); `GEPA` (Genetic-Pareto: an evolutionary search that keeps a pool of candidate prompts, mutates promising ones, reads textual feedback from the metric and reflects on failures; Pareto means it keeps every prompt that is best on at least one validation example, not only the best on average, so prompts that solve different cases all survive).
- **Both**: `MIPROv2`. Also `SIMBA` (Stochastic Introspective Mini-Batch Ascent), which targets the worst examples in each minibatch, a small random sample of training examples, and has the LLM add an improvement rule or a new demo based on them.
- **Weights**: `BootstrapFinetune` turns passing traces into fine-tuning data, training examples that update the model's weights.

**MIPROv2** comes from MIPRO (Multi-prompt Instruction PRoposal Optimizer, Opsahl-Ong et al., 2024). It works in three stages:

1. **Bootstrap** several candidate demo sets per predictor.
2. **Propose** candidate instructions per predictor with a prompt model that is shown a summary of the data, the program's code, sampled demos and a random prompting tip (grounded proposals).
3. **Search** combinations with Bayesian optimization (the Tree-structured Parzen Estimator sampling rule): each trial scores one combination on a random **minibatch** (35 examples by default) and updates the model of which choices are good; every few trials (5 by default) the best combination so far is scored on the full valset.

**Bayesian optimization** means: use the trials so far to build a cheap statistical model of which choices lead to high scores, and let that model pick the next trial instead of picking at random. The **Tree-structured Parzen Estimator** (TPE) does it by splitting past trials into the best-scoring few and the rest. For each choice, such as instruction 3 or demo set 2, it estimates how often that choice appears in each group (a Parzen estimator is a smoothed histogram), and next tries the choices that are much more common among the good trials. Tree-structured means it handles choices that only exist when another choice was made. Each trial costs one minibatch of LLM calls, so steering trials this way saves budget.

In the paper, MIPRO beat baseline optimizers on 5 of 7 diverse LM programs with Llama-3-8B (Meta's 8-billion-parameter Llama 3 model), by up to 13% accuracy. The `auto` setting (`light`, `medium`, `heavy`) sets the budget.

**Animation: DSPy paper, GSM8K with GPT-3.5 (Table 1): dev versus test**
1. Dev accuracy (300 dev problems) for three compiled chain-of-thought programs. Bootstrapped demos match expert human reasoning chains, and an ensemble (several compiled programs whose answers are combined) reaches 88.3%.
2. On the 1.3k official test problems every number drops by 6 to 7.5 points: 72.4%, 72.9%, 81.6%. The dev set was used to make choices, so it flatters the result.

> **warn:** Every bootstrap and search optimizer trusts the metric. The DSPy docs warn that a non-deterministic metric (for example an LLM judge) makes the chosen demos "a function of metric noise as much as program quality". Make the metric deterministic where you can, validate any LLM judge against humans first, and keep a held-out set.

**Quiz:** Your RAG program has a query-writer predictor and an answer predictor, but your data only labels final answers. How does BootstrapFewShot get demos for the query writer?
A. It cannot; you must hand-label good queries
B. It runs the whole program, and when the final answer passes the metric it keeps every predictor's input and output from that run as demos
C. It asks the proposer LLM to invent ideal queries without running the program
D. It fine-tunes the query writer on the answers

*Answer:* B. It runs the whole program, and when the final answer passes the metric it keeps every predictor's input and output from that run as demos. Bootstrapping keeps full traces of runs that pass the metric, so intermediate steps get demos for free. That is the main reason DSPy needs labels only for the final output.

**Quiz:** You want to tune both the instruction and the demos of each predictor, your metric returns only a number (no textual feedback), and you have a moderate budget. Which optimizer do the DSPy docs point to?
A. LabeledFewShot
B. KNNFewShot
C. BootstrapFinetune
D. MIPROv2

*Answer:* D. MIPROv2. MIPROv2 searches instructions and demos jointly with Bayesian optimization and treats the metric as a black-box scalar. GEPA is the other strong option but gets most of its power from textual feedback in the metric; LabeledFewShot and KNNFewShot only choose demos; BootstrapFinetune changes weights.

## Lesson 4: Worked example: selecting a prompt and the winner's curse

Time to run the selection step with numbers. The task is support ticket triage. We have **8 candidate instructions**: P1 is the hand-written prompt; P2 to P8 came from an APE-style proposer. We score each on a **dev set of 40 tickets** and keep the best.

To see what really happens we use a simulation (numbers computed by a script). We give each prompt a **true accuracy**, the rate it would achieve on unlimited tickets: P1 0.70, P2 0.74, P3 0.72, P4 0.77, P5 0.71, P6 0.75, P7 0.73, P8 0.69. In real life these are unknown; the dev score is a noisy estimate. P4 is truly best.

**Predict:** In one simulated run the hand-written P1 scores 0.70 on dev and the winner scores 0.80. If you ship the winner, how much better than P1 should you expect it to be on fresh tickets?

*Answer:* Much less than 10 points. On 500 fresh held-out tickets in this run, P1 scores 0.690 and the winner scores 0.720: a 3 point gain, not 10. And the winner is P5, whose true accuracy (0.71) is barely above P1's. Its dev score was lucky.

**Animation: One simulated selection run (40 dev, 500 held-out)**
1. Dev accuracy of each candidate on the same 40 tickets. One ticket is worth 0.025, so these numbers move in coarse steps.
2. Selection picks the top dev score: P5 at 0.800 (32 of 40), a 10 point lead over the hand-written P1.
3. Held-out check on 500 fresh tickets, scored once: P5 gets 0.720 against P1's 0.690. The real gain is 3 points.
4. For teaching only, every prompt on the held-out set (never select with it). P4 scores 0.762, the best, yet it was ranked 7th of 8 on dev.
5. The true accuracies the simulation used. P5 is 0.71: the dev winner was chosen mostly for noise. Held-out scores land within 0.02 of truth because 500 items average out much better than 40.

Why does this happen? A dev accuracy over $n$ examples has a **standard error** of about $\sqrt{p(1-p)/n}$. Here $p$ is the prompt's true accuracy. Where does this come from? Each ticket is a yes or no outcome that is correct with probability $p$, so it has variance $p(1-p)$: the outcome is 1 with probability $p$ and 0 otherwise, so its mean is $p$, the mean of its square is also $p$, and the variance, mean of the square minus the square of the mean, is $p - p^2 = p(1-p)$. The dev accuracy is the average of $n$ independent outcomes, and averaging $n$ of them divides the variance by $n$, giving $p(1-p)/n$: the variances of independent outcomes add, so the sum has variance $n p(1-p)$, and dividing the sum by $n$ divides its variance by $n^2$. The standard error is its square root: the typical distance between a dev score and the true accuracy. With $p \approx 0.73$ and $n = 40$: $0.73 \times 0.27 = 0.197$, divided by 40 is 0.0049, and the square root is 0.070, so two prompts that are truly 3 points apart are routinely reordered.

Selection makes it worse. Taking the maximum of $k$ noisy scores picks the candidate with the most favourable noise. Each dev score's noise is close to a bell curve (a normal distribution) one standard error wide, because it is an average of many tickets. A **standard normal draw** is a random number from the bell curve with mean 0 and standard deviation 1. If all $k$ candidates had the same true accuracy, the expected maximum of $k$ standard normal draws is about 0.56 for $k=2$, 1.42 for $k=8$ and 2.34 for $k=64$, so the winner's dev score overstates its truth by roughly that many standard errors.

$$
\text{optimism} \approx c_k \sqrt{\frac{p(1-p)}{n}}, \qquad c_2 \approx 0.56,\; c_8 \approx 1.42,\; c_{64} \approx 2.34
$$
*Optimism, the winner's dev score minus its true accuracy, is about c_k standard errors. Simplified model: k candidates with equal true accuracy p, independent dev noise; c_k is the expected maximum of k standard normal draws (computed by simulation).*

**Animation: How much the winner's dev score overstates its truth**
1. k = 8 (c = 1.42). Dots are the average optimism over 4,000 simulated runs with our 8 prompts: 0.090 at n = 40, 0.031 at n = 200.
2. k = 64 (c = 2.34). Scoring more candidates on the same small dev set inflates the winner further. Searches like OPRO and MIPRO try many candidates.
3. k = 2 (c = 0.56). Fewer candidates or a larger dev set both shrink the bias. The model overstates the dots at large n because our real candidates differ, so the best one wins more often on merit.

**Animation: How often selection finds the truly best prompt (P4)**
1. Fraction of 4,000 simulated runs in which the dev winner is P4. With 40 dev examples it is under 0.3; even 400 examples find it only about 63% of the time, because P6 (0.75) is close behind.

Real systems show the same gap. OPRO's authors report that training accuracies were often 5% to 20% higher than test accuracies, and suggest a larger training set and fewer optimization steps (early stopping). In the DSPy paper's GSM8K table (GPT-3.5), the three compiled chain-of-thought programs each lose 6 to 7.5 points from dev to test.

How to hold out data:

1. **Train split**: the pool demos are drawn and bootstrapped from.
2. **Validation split**: scores candidates and picks the winner. Pass it explicitly in DSPy.
3. **Test split**: touched once, at the end, to report the number. Never select with it, or it becomes a second validation set.
4. Score all candidates on the **same** items, so differences are not partly due to different items, and prefer more validation examples over more candidates when data is scarce. The DSPy docs add that demo tuning tends to overfit small sets more than instruction tuning.

> **key:** The data that chose the prompt cannot also grade it. Report the selected prompt's score on a held-out set that played no part in any choice, and expect it to be lower than the dev score.

**Quiz:** A colleague scores 64 OPRO candidates on 30 dev examples and reports the winner's 93% as the expected production accuracy. What is the best response?
A. Accept it: OPRO uses temperature 0 for scoring, so scores are exact
B. Accept it if the winner is shorter than the baseline
C. Ask for the winner's score on a held-out set, and use a larger validation set; with 64 candidates and 30 examples the winner's dev score is strongly inflated
D. Re-run OPRO with temperature 1.0 for the scorer

*Answer:* C. Ask for the winner's score on a held-out set, and use a larger validation set; with 64 candidates and 30 examples the winner's dev score is strongly inflated. Temperature 0 makes each score repeatable, not accurate: 30 examples still give a standard error near 0.05 per prompt at accuracies near 90%, and the best of 64 is inflated by more than 2 standard errors in the equal-accuracy model. Only an untouched held-out set gives an unbiased estimate.

**Quiz:** You run DSPy's BootstrapRS without passing a valset. It reports 0.92 on 50 training examples, and 0.81 on your test set. What most likely explains the gap?
A. The valset defaulted to the trainset, so demos were bootstrapped from and selected on the same examples
B. BootstrapRS always reports accuracy times 1.1
C. The test set must be mislabelled
D. Random search cannot overfit

*Answer:* A. The valset defaulted to the trainset, so demos were bootstrapped from and selected on the same examples. Per the DSPy docs the valset defaults to the trainset. The selected program contains demos drawn from those same examples and was chosen for scoring well on them, so its training score is optimistic. Pass a separate valset and keep a test set apart.

**Quiz:** A prompt scores about 80% on 100 dev examples. Roughly what is the standard error of that score?
A. About 0.16 points
B. About 4 points
C. About 8 points
D. About 40 points

*Answer:* B. About 4 points. The standard error is the square root of p(1-p)/n: 0.8 times 0.2 is 0.16, divided by 100 is 0.0016, and the square root is 0.04, so about 4 points. Forgetting the square root gives 0.16 points, and forgetting to divide by n gives 40.

## Lesson 5: Managed prompt optimizers and a practical workflow

Cloud platforms now offer prompt optimization as a service. Amazon Bedrock, the Amazon Web Services (AWS) service for calling many foundation models (large models pre-trained on broad data and then used for many different tasks) through one API, documents two kinds, and the difference between them is exactly the difference between rewriting and optimizing.

**Simple prompt optimization** performs, in the docs' words, "a fast, heuristic rewrite of a single short prompt for one model". It works best for prompts of about 1k tokens or less, and it **does not use evaluation data**. Bedrock first analyzes the prompt's components and then rewrites it. In the console you press Optimize and compare original and rewrite side by side. Through the API you send an `OptimizePrompt` request with the prompt and a `targetModelId`, and receive a stream with an `analyzePromptEvent` and then an `optimizedPromptEvent`.

```
import boto3

client = boto3.client("bedrock-agent-runtime")
response = client.optimize_prompt(
    input={"textPrompt": {"text": "Please summarize this text: "}},
    targetModelId=TARGET_MODEL_ID,
)
for event in response["optimizedPrompt"]:
    if "optimizedPromptEvent" in event:
        print(event["optimizedPromptEvent"])   # the rewritten prompt
    else:
        print(event["analyzePromptEvent"])     # the analysis step
```
*Simple prompt optimization through the API, condensed from the AWS docs sample. TARGET_MODEL_ID is a Bedrock model ID.*

**Advanced Prompt Optimization (AdvPO)** is evaluation-driven. You supply prompt templates, example inputs for their variables (evaluation samples), ground-truth answers, and an evaluation method: an LLM-as-judge rubric, a Lambda function (your own code that the serverless AWS Lambda service runs on demand), or short natural-language steering criteria. The samples are run through your target model, graded, and the service rewrites the prompt and repeats; the docs say the loop ends "according to proprietary internal optimization parameters".

The docs also note that the optimizer reads your metric code, "source text and docstrings", to understand what good means, so a precise metric matters twice. You can compare the original and optimized prompts across several models at once, restrict rewriting to tagged sections of a template, and optionally shorten prompts. Results include before and after templates, per-sample scores, and latency and time-to-first-token figures (the wait before the first output token). You pay for the inference and Lambda calls, with no separate service charge.

**Animation: Bedrock: simple rewrite versus evaluation-driven loop**
1. Simple optimization: analyze, then rewrite, for one model. No data and no metric are involved, so nothing measures whether the rewrite is better.
2. Advanced optimization: your samples run on the target model and are graded by your evaluator. This is the same loop as lesson 1, run by the service.
3. The output reports scores per sample and latency per model. Those scores were used for the search, so still confirm on data the job never saw.

> **warn:** A rewrite produced without evaluation data is a hypothesis, not a result. Treat it like a candidate from a proposer: score it on your validation set against the current prompt before shipping.

A workflow that combines the course:

1. **Define the metric** first. If it is an LLM judge, validate it against human labels as in the LLM-as-judge course; every optimizer here will exploit its blind spots.
2. **Collect and split** examples into train, validation and test, sampled from real traffic and covering hard cases.
3. **Baseline**: score the current prompt, and a cheap optimizer such as `LabeledFewShot` or `BootstrapFewShot`.
4. **Search** with more budget (MIPROv2, GEPA, OPRO-style loops or a managed service) only if the baseline gap justifies it. The DSPy docs warn that a single MIPROv2 or GEPA run can cost hundreds of US dollars in LM calls.
5. **Report** the winner on the test set once (with its cost and latency per request), save the compiled prompt under version control with the model version pinned, and **re-optimize when the model changes**.

**Quiz:** Which statement about Amazon Bedrock's simple prompt optimization matches the AWS docs?
A. It searches over many candidates and returns the one with the best score on your data
B. It performs a fast heuristic rewrite of one prompt for one chosen model and does not use evaluation data
C. It fine-tunes the target model on your prompt
D. It guarantees the rewritten prompt scores higher on your task

*Answer:* B. It performs a fast heuristic rewrite of one prompt for one chosen model and does not use evaluation data. The docs describe simple optimization as a heuristic rewrite of a single short prompt for one model, with no evaluation data and no multi-model support. Evaluation-driven optimization is the separate Advanced Prompt Optimization feature.

**Quiz:** You move a production prompt that was optimized with DSPy for one model to a different model. Based on this course, what should you do?
A. Nothing: compiled prompts are model-independent
B. Only re-run the test set, never the optimizer
C. Re-compile against the new model with the same metric and splits, choose on the validation set, then report the chosen one on the test set
D. Delete all demos, since demos never transfer

*Answer:* C. Re-compile against the new model with the same metric and splits, choose on the validation set, then report the chosen one on the test set. Lesson 1 showed the best wording is model-specific: on GSM8K the APE trigger won with InstructGPT and lost by 13 points with PaLM 2-L. Keeping the metric and splits fixed lets you compare the re-optimized prompt with the old one on the validation set; the test set then gives the final number once.

**Quiz:** Bedrock's Advanced Prompt Optimization reads your Lambda metric's source code and docstrings. What is the practical consequence?
A. Metric code is ignored if you also give ground truth
B. A vague or buggy metric steers the rewriting toward the wrong goal, so make the metric precise and test it before the job
C. You must write the metric in natural language only
D. The judge model will be fine-tuned on your docstrings

*Answer:* B. A vague or buggy metric steers the rewriting toward the wrong goal, so make the metric precise and test it before the job. The docs say both the dataset and the metric shape optimization quality, and that the evaluation steers the rewriting. Like every optimizer in this course, it maximizes what you measure, not what you meant.

## Sources

- [Zhou et al.: Large Language Models Are Human-Level Prompt Engineers (APE, ICLR 2023)](https://arxiv.org/abs/2211.01910)
- [Yang et al.: Large Language Models as Optimizers (OPRO)](https://arxiv.org/abs/2309.03409)
- [Khattab et al.: DSPy, Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714)
- [Opsahl-Ong et al.: Optimizing Instructions and Demonstrations for Multi-Stage LM Programs (MIPRO)](https://arxiv.org/abs/2406.11695)
- [Sclar et al.: Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design](https://arxiv.org/abs/2310.11324)
- [DSPy docs: choosing an optimizer](https://dspy.ai/current/diving-deeper/choosing-an-optimizer/)
- [DSPy docs: the BootstrapFewShot family](https://dspy.ai/current/diving-deeper/bootstrap-fewshot-family/)
- [DSPy docs: signatures in depth](https://dspy.ai/current/diving-deeper/signatures-in-depth/)
- [DSPy API: MIPROv2](https://dspy.ai/current/api/optimizers/MIPROv2/)
- [Amazon Bedrock docs: Optimize a prompt](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management-optimize.html)
- [Amazon Bedrock docs: How Advanced Prompt Optimization works](https://docs.aws.amazon.com/bedrock/latest/userguide/advanced-prompt-optimization-how.html)
