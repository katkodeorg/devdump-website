# From RLHF to DPO to RL with verifiable rewards

Post-training began by teaching models what people prefer, then learned to skip the reward model, and now trains reasoning against answers a program can check. How each step fixed the last one's cost.

## You cannot write a loss function for helpful

A pretrained language model predicts the next token of internet text. That makes it knowledgeable but not aligned with what a user wants: it may continue a question with more questions, invent facts, or produce toxic text, because all of that appears in its training data.

There is no differentiable loss for "a good answer". What you can get cheaply is a *comparison*: shown two answers, a person can usually say which is better. The whole lineage in this thread is about turning such signals into gradient updates, and each step trades off three costs: how much human labeling it needs, how much compute and engineering the optimizer needs, and how easily the model can exploit flaws in the signal.

The payoff was large from the start. OpenAI's InstructGPT paper reported that human labelers preferred outputs of a 1.3B model trained with human feedback over those of the 175B GPT-3, despite 100x fewer parameters ([Ouyang et al., 2022](https://arxiv.org/abs/2203.02155)).

The problem with a learned reward is that it is a proxy. Already in 2019, Ziegler et al. found that their summarizers learned to copy whole sentences, which labelers rated highly; the authors suspected the policy was exploiting the simple heuristics labelers relied on. That tension, between optimizing a signal hard and the signal being wrong, is why the field eventually moved to rewards a program can verify.

## RLHF: learn a reward model, then optimize it with PPO

**Learning from comparisons.** Christiano, Leike and colleagues (OpenAI and DeepMind, 2017) trained agents on Atari and simulated robots using human preferences between pairs of short clips. A reward model was fit to the comparisons and the agent was trained against it with RL, needing feedback on under 1% of its interactions and about an hour of human time for new behaviors.

**The optimizer.** PPO (Schulman et al., 2017) became the standard algorithm: it takes several gradient steps on each batch of samples while clipping the update so the policy cannot move too far from the policy that generated the data.

**Moving to language.** Ziegler et al. (2019) applied preference-based reward learning with PPO to GPT-2 style models for stylistic continuation and summarization, with a penalty keeping the policy close to the original model. Stiennon et al. (2020) scaled this to Reddit TL;DR summaries and found that optimizing the learned reward model gave summaries people preferred over the human reference summaries, while optimizing ROUGE did not.

**InstructGPT** (Ouyang et al., 2022) made it a general recipe in three steps: supervised fine-tuning on labeler demonstrations, a reward model trained on labeler rankings of outputs, then PPO against that reward. This is the pipeline usually meant by **RLHF**.

**AI feedback.** Anthropic's Constitutional AI (Bai et al., 2022) replaced human harmlessness labels with a model judging outputs against written principles, then trained a preference model on those AI judgments ("RL from AI Feedback", RLAIF). The structure stayed the same; only the source of labels changed.

## DPO: skip the reward model entirely

RLHF with PPO is heavy. It needs a reward model, sampling from the policy during training, a value model for the advantage estimates, and careful tuning to stay stable.

**Direct Preference Optimization** (Rafailov, Sharma, Mitchell et al., Stanford, 2023) observed that the KL-regularized RLHF objective has a closed-form optimal policy. Rearranged, the reward can be written in terms of the policy itself: $r(x,y) = \beta \log \frac{\pi(y|x)}{\pi_{ref}(y|x)}$ plus a term that cancels in comparisons. Plugging that into the Bradley-Terry model (which turns the reward gap between two answers into the probability one is preferred) gives a simple classification loss on preferred and rejected pairs, $-\log \sigma\big(r(x,y_w) - r(x,y_l)\big)$. No reward model, no sampling during training, a few lines of code. The paper's subtitle sums it up: your language model is secretly a reward model.

A family of variants followed, each relaxing one assumption:

- **IPO** (Azar et al., DeepMind, 2023) derived a general objective over pairwise preferences and showed DPO can overfit when preferences are deterministic; IPO swaps in an identity mapping with guarantees.
- **KTO** ([Ethayarajh et al., 2024](https://arxiv.org/abs/2402.01306)) needs only a binary "desirable or not" label per output, using a utility model from prospect theory, and reports matching preference-based methods from 1B to 30B.
- **SimPO** (Meng, Xia, Chen, Princeton, 2024) drops the reference model, uses the length-normalized average log probability as the implicit reward, and adds a target margin.

Offline methods like these became standard for chat alignment because they are cheap. Their limit is that they learn from a fixed dataset of answers rather than from the model's own fresh attempts, which matters most when the task is hard reasoning.

## Verifiable rewards: GRPO, R1 and the reasoning recipe

For math and code, a reward does not have to be learned: a checker can compare the final answer or run tests. That removes much of the proxy problem, though it only judges the end result.

**Outcome versus process.** DeepMind's Uesato et al. (2022) compared rewarding final answers with rewarding each reasoning step on GSM8K, finding similar final-answer error but far fewer reasoning errors with process-based signals. OpenAI's **Let's Verify Step by Step** (Lightman et al., 2023) trained a **process reward model** (PRM) on 800,000 human step labels (PRM800K) and solved 78% of a MATH subset by using it to pick among samples.

**A cheaper optimizer.** DeepSeekMath (Shao et al., 2024) introduced **GRPO**, a PPO variant that drops the value model: sample a group of answers to the same prompt and use the group's mean reward as the baseline for each answer's advantage. That saves the memory of a second large network.

**Naming RLVR.** Ai2's Tulu 3 (Lambert et al., 2024) called the method **RL with verifiable rewards** (RLVR) and used it in an open post-training recipe alongside SFT and DPO.

**The breakthrough.** DeepSeek-R1 (January 2025) applied GRPO with rule-based rewards directly to a base model. In R1-Zero, AIME 2024 pass@1 rose from 15.6% to 71.0% over training, and long chains of thought with self-checking emerged without any human-written reasoning traces. R1 added a small cold-start dataset and multiple stages to fix readability.

**Open replications.** ByteDance's **DAPO** (2025) published four fixes (decoupled clipping, dynamic sampling, token-level loss, overlong reward shaping) reaching 50 points on AIME 2024 from Qwen2.5-32B base. **Dr. GRPO** (Liu et al., 2025) showed GRPO's normalization biases it toward longer wrong answers and removed that bias.

## Where it is now: scaling RL, and arguing about what it teaches

**Stability at scale.** Qwen's GSPO (July 2025) moved importance ratios and clipping from tokens to whole sequences, which the authors report stabilizes RL on mixture-of-experts models and contributed to Qwen3. DeepSeek-V3.2 (December 2025) spent a post-training budget over 10% of pretraining cost and listed GRPO fixes for that scale: an unbiased KL estimate, masking stale off-policy negative samples, and keeping MoE routing consistent between sampling and training. DeepSeek-V4 (April 2026) then trained domain experts with GRPO and merged them by on-policy distillation, where one student learns from the experts' scores on its own samples.

**Predictable RL.** Meta's ScaleRL study (October 2025) ran more than 400,000 GPU-hours of ablations, fit sigmoid compute-performance curves, and found that many popular tweaks change efficiency but not the final ceiling. Their recipe predicted a single run scaled to 100,000 GPU-hours.

**What does RLVR actually add?** Yue et al. (April 2025) found RLVR models win at pass@1 but base models win at large pass@k, suggesting RL mostly sharpens what the base model can already do. Wen et al. (June 2025) disputed this with a metric that also checks the reasoning steps. Shao et al. (June 2025) showed that on Qwen2.5-Math, even random rewards raised MATH-500 by 21.4 points (versus 29.1 with true rewards), via a clipping bias that amplifies pretrained habits, while the effect largely failed on Llama and OLMo. The practical lesson: validate RL claims on more than one model family.

**Beyond checkable answers.** Rubrics as Rewards (Scale AI, July 2025) turns instance-specific rubrics into rewards for medicine and science. RLSVR (July 2026) converts open-ended tasks into games whose outcomes are verifiable by construction, such as a social deduction vote.

DeepSeek-R1 was published in [*Nature*](https://www.nature.com/articles/s41586-025-09422-z) in September 2025, a sign of how quickly verifiable-reward RL became the default recipe for reasoning models.
