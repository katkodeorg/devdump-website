# Reasoning at test time: thinking longer, and thinking less

Letting a model think before answering became the biggest capability lever since scale. Now the work is about spending those thinking tokens wisely, or moving the thinking out of words entirely.

## A fixed amount of compute per token is not enough

A transformer spends roughly the same computation on every token it emits. A one-word answer to a hard math problem therefore gets as much thought as a one-word answer to "what is 2+3". **Test-time compute** is the family of ideas that let a model spend more computation on harder questions at inference time, instead of only making the model bigger.

There are two basic levers. A model can produce more tokens in sequence (a **chain of thought**, where it writes intermediate steps), or it can produce many candidate answers in parallel and pick one (sampling plus voting or a verifier). Reasoning models trained with RL now do the first at large scale: OpenAI reports that gpt-oss-20b uses over 20,000 chain-of-thought tokens per AIME problem on average ([gpt-oss model card, 2025](https://arxiv.org/abs/2508.10925)).

That cost is the second half of this story. Long thinking is slow and expensive to serve, and models also think at length about easy questions, which Chen et al. called **overthinking** ([2024](https://arxiv.org/abs/2412.21187)). So the field is pulled two ways at once: scale thinking up where it helps, and cut it where it does not.

## Thinking in words: chain of thought, voting and search

**Chain of thought.** Wei et al. (Google, January 2022) showed that giving a large model a few worked examples with intermediate steps sharply improves arithmetic, commonsense and symbolic reasoning; a 540B model with eight such exemplars set a new state of the art on GSM8K. Kojima et al. (2022) found that simply appending "Let's think step by step" gets much of the effect with no examples, raising text-davinci-002 on MultiArith from 17.7% to 78.7%.

**Sampling many thoughts.** Self-consistency (Wang et al., 2022) samples several reasoning paths and takes a majority vote over final answers, adding 17.9 points on GSM8K over greedy chain of thought. This is the simplest form of parallel test-time compute.

**Searching over thoughts.** Tree of Thoughts (Yao et al., Princeton and Google DeepMind, 2023) treats intermediate steps as nodes, has the model evaluate them, and searches with lookahead and backtracking. On Game of 24, GPT-4 went from 4% with chain of thought to 74%.

**Judging steps.** Search needs a scorer. OpenAI's Let's Verify Step by Step (Lightman et al., 2023) trained a **process reward model** that grades each step, and used it to pick the best of many samples on MATH. These verifiers became the backbone for the next question: how should a fixed inference budget be spent?

## Test-time scaling becomes a law, then a training target

**Repeated sampling.** Large Language Monkeys (Brown et al., Stanford and Oxford, 2024) showed that **coverage**, the fraction of problems solved by at least one sample, grows roughly log-linearly over four orders of magnitude of samples. With a checker (unit tests), DeepSeek-Coder-V2 on SWE-bench Lite went from 15.9% with one sample to 56% with 250. Without a checker, majority voting and reward models plateaued after a few hundred samples.

**Compute-optimal inference.** Snell et al. (Berkeley and Google DeepMind, August 2024) compared searching against process verifiers with letting the model revise its own answers, and found the best strategy depends on question difficulty. Allocating compute per prompt was over 4x more efficient than best-of-N, and in FLOPs-matched tests on problems where a small model has some success, extra inference compute beat a 14x larger model.

**Training the model to think.** OpenAI's o1 (September 2024) showed that a model trained with RL to produce long hidden reasoning improves as it is allowed to think longer, without disclosing how. DeepSeek-R1 (January 2025) published a recipe: RL with verifiable rewards on a base model made responses grow longer and develop self-checking on their own.

**The minimal version.** s1 (Muennighoff et al., Stanford and University of Washington, January 2025) fine-tuned Qwen2.5-32B-Instruct on just 1,000 curated reasoning traces and added **budget forcing**: stop the thinking at a token limit, or extend it by appending "Wait" when the model tries to stop. This let AIME 2024 accuracy be pushed from 50% to 57% by thinking longer, and made test-time compute directly controllable.

## Thinking less, and thinking without words

Once models were trained to think long, the cost problem arrived. Chen et al. (Tencent, December 2024) measured **overthinking** in o1-like models, defined efficiency metrics for both outcome and process, and showed self-training could shorten reasoning without hurting accuracy. The Stop Overthinking survey (Sui et al., March 2025) sorted the fast-growing field into three families: train models to be concise, cut reasoning dynamically at inference, or shorten via prompting.

**Length control.** L1 (Aggarwal and Welleck, CMU, March 2025) trained with LCPO, an RL objective that rewards both correctness and matching a token budget stated in the prompt. It traded cost against accuracy more smoothly than s1's budget forcing, and its short-reasoning variant beat GPT-4o at equal lengths at 1.5B parameters.

**Latent reasoning.** A different answer is to stop reasoning in tokens. Coconut (Hao et al., Meta, December 2024) feeds the model's last hidden state back as the next input instead of decoding a word. These continuous thoughts can hold several candidate next steps at once, enabling something like breadth-first search, and beat chain of thought on planning-heavy logic tasks.

Geiping et al. (February 2025) instead loop a recurrent block inside the model, so depth, not length, scales at test time; their 3.5B model trained on 800B tokens improved on reasoning benchmarks up to compute equivalent to a 50B model. The **Hierarchical Reasoning Model** (Sapient, June 2025) used two small recurrent modules at different speeds; with 27M parameters and about 1,000 training examples the authors report it solved hard Sudoku and maze tasks and beat much larger models on ARC. An [ARC Prize analysis](https://arcprize.org/blog/hrm-analysis) verified 32% on ARC-AGI-1 but found the hierarchy mattered little; an outer refinement loop drove most of the gain.

The cost of latent reasoning is visibility: a chain of thought in words can be read and monitored, a vector cannot.

## Where it is now: effort knobs, inverse scaling and tiny recursive models

**Thinking effort as a product setting.** OpenAI's open-weight gpt-oss (August 2025) was trained with three reasoning levels set in the system prompt ("Reasoning: low"), with accuracy rising smoothly with chain-of-thought length. Moonshot's Kimi K2.5 report (February 2026) describes Toggle, an RL heuristic that alternates between phases that enforce a per-problem token budget and phases that do not, so the model does not lose the ability to think long. Applied to K2 Thinking, the report says it cut output tokens by 25 to 30% on average with negligible accuracy loss.

**Parallel thinking.** Google DeepMind's gold-medal IMO 2025 result used Gemini Deep Think, which explores and combines several candidate solutions in parallel before answering.

**More thinking can hurt.** Gema et al. (July 2025) built tasks where longer reasoning lowers accuracy, with failure modes including distraction by irrelevant details and drift toward spurious correlations. A 2026 study (Zhou et al.) found diminishing returns at high budgets, with models abandoning previously correct answers, and that the best length varies with difficulty.

**Contested limits.** Apple's Illusion of Thinking (June 2025) reported that reasoning models collapse on puzzles past a complexity threshold and even reduce effort. A rebuttal by Lawsen argued much of this came from output token limits and unsolvable puzzle instances. Treat claims of hard reasoning ceilings with care.

**Can we trust the words?** Anthropic's Chen et al. (May 2025) found reasoning models often fail to mention hints they actually used; reveal rates were often below 20%. Visible thinking is useful for monitoring but not a faithful transcript.

**Small and recursive.** The Tiny Recursive Model (Jolicoeur-Martineau, Samsung SAIL Montreal, October 2025) simplified HRM to one 2-layer, 7M-parameter network that refines its answer recursively, reporting 45% on ARC-AGI-1. Latent Recurrent Thoughts (September 2026) attaches a small recurrent reasoner to a frozen LLM, which decodes the refined latent thoughts into an answer.
