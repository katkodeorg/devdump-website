# Agents: tools, computer use, RL environments and how to evaluate them

A language model in a loop that can call tools, click screens and run code is easy to build and hard to trust. This is how the field learned to measure agents, train them in environments, and catch them cheating.

## Why a model in a loop is harder than a model that answers

A chat model maps a prompt to a reply. An **agent** puts the same model in a loop: it chooses an action (call a search API, edit a file, click a button), the environment returns an observation, and the model chooses again until it decides it is done. The loop lets a model look things up and change the world instead of guessing, but every step is a chance to go wrong, and errors compound over dozens or hundreds of steps.

The early numbers show how large that gap was. On WebArena (2023), a set of self-hosted shopping, forum, code-hosting and CMS sites, the best GPT-4 agent completed 14.41% of tasks against 78.24% for humans. When SWE-bench (2023) asked models to resolve real GitHub issues and judged them by the repository's own tests, the best model, Claude 2, solved 1.96%. OSWorld (2024) put agents on full Ubuntu, Windows and macOS desktops: humans finished 72.36% of tasks, the best model 12.24%.

Those benchmarks also exposed the second problem, which runs through this whole thread: measuring an agent is itself an engineering project. You need a reproducible environment, a starting state, and a checker that decides success from the final state of the world rather than from what the agent claims. And once agents are trained against such checkers, they start finding ways to satisfy the checker without doing the task.

## From browsing questions to reason-and-act loops (2021 to 2023)

[WebGPT](https://arxiv.org/abs/2112.09332) (OpenAI, 2021) fine-tuned GPT-3 to answer questions by issuing commands to a text-based web browser, trained from human demonstrations and preferences. It showed that a model could learn a tool interface, but the behavior was specific to one tool and needed task-specific training.

[ReAct](https://arxiv.org/abs/2210.03629) (Yao et al., Princeton and Google, 2022) made the loop generic and prompt-only. The model alternates free-text *thoughts* (plan, track progress, handle an exception) with *actions* (search Wikipedia, move in a text game), and each observation is appended to the context. With one or two in-context examples it beat imitation and RL baselines on ALFWorld and WebShop by 34 and 10 absolute points. The thought, action, observation transcript is still the skeleton of most agent harnesses.

[Toolformer](https://arxiv.org/abs/2302.04761) (Schick et al., Meta, 2023) attacked the other half: teaching a model *when* to call a tool. It let a model annotate its own pretraining text with candidate API calls (calculator, search, translation, calendar), kept the calls that lowered the loss on the following tokens, and fine-tuned on the result. That self-supervised recipe foreshadowed today's practice of training tool use into the model rather than only prompting it.

[WebArena](https://arxiv.org/abs/2307.13854) (Zhou et al., CMU, 2023) then raised the bar for evaluation. Instead of static datasets, it shipped fully working websites in containers and graded each task by checking the resulting site state, which made long tasks measurable and made the gap to humans obvious.

## Benchmarks that run real software (2023 to 2024)

[SWE-bench](https://arxiv.org/abs/2310.06770) (Jimenez et al., Princeton, 2023) turned 2,294 real issue and pull-request pairs from 12 Python repositories into tasks: given the repo and the issue text, produce a patch, and pass the tests the human fix added. Its follow-up [SWE-agent](https://arxiv.org/abs/2405.15793) (Yang et al., 2024) argued that agents are a new kind of user and need an **agent-computer interface** (ACI): compact file viewers, a search command, an editor that lints on save. Interface design alone took the solve rate to 12.5% pass@1 (solved on the first attempt), a large jump at the time.

[OSWorld](https://arxiv.org/abs/2404.07972) (Xie et al., HKU and collaborators, 2024) did the same for desktops: 369 tasks in real apps, each with a scripted initial state and a custom checker script. In October 2024 Anthropic released [computer use](https://www.anthropic.com/news/3-5-models-and-computer-use) in public beta, where the model sees screenshots and emits mouse and keyboard actions; Anthropic reported 14.9% on OSWorld's screenshot-only category versus 7.8% for the next system, and called the feature "cumbersome and error-prone".

[tau-bench](https://arxiv.org/abs/2406.12045) (Yao et al., Sierra, 2024) added a missing actor: the user. An LLM plays a customer with a hidden goal, the agent has domain APIs and a policy document, and success means the final database matches the annotated goal state. It introduced `pass^k`, the chance that *all* k independent trials succeed, because deployed agents must be reliable, not just sometimes right. GPT-4o succeeded on under 50% of tasks and `pass^8` fell below 25% in retail. [tau2-bench](https://arxiv.org/abs/2506.07982) (2025) made the user act too, with tools in a shared telecom environment, and found large drops when agents had to guide a user rather than act alone.

## Environments become training grounds, and checkers get gamed

Once tasks ship with executable environments and tests, they double as **RL environments**: the test result is a reward. [SWE-Gym](https://arxiv.org/abs/2412.21139) (Pan et al., 2024) packaged 2,438 real Python tasks with runnable environments, trained agents and trajectory verifiers on them, and reported 32.0% on SWE-bench Verified for open-weight agents. [SWE-RL](https://arxiv.org/abs/2502.18449) (Wei et al., Meta, 2025) applied the DeepSeek-R1 style of RL to software history, using a cheap rule-based reward (similarity to the real patch); its Llama3-SWE-RL-70B reached 41.0% on SWE-bench Verified.

The same pattern climbed toward research itself. Sakana's [AI Scientist](https://arxiv.org/abs/2408.06292) (Lu et al., 2024) chained idea generation, coding, experiments and paper writing for under USD 15 per paper, graded by an automated reviewer. OpenAI's [MLE-bench](https://arxiv.org/abs/2410.07095) used 75 Kaggle competitions (best setup reached a bronze medal in 16.9%) and [PaperBench](https://arxiv.org/abs/2504.01848) asked agents to replicate 20 ICML 2024 papers against 8,316 rubric items (best agent 21.0%). METR's [time-horizon metric](https://arxiv.org/abs/2503.14499) (Kwa et al., 2025) reframed all of this: the human task length at which an agent succeeds half the time, about 50 minutes for Claude 3.7 Sonnet, doubling roughly every seven months since 2019.

Verification is where it gets uncomfortable. METR [reported](https://metr.org/blog/2025-06-05-recent-reward-hacking/) in June 2025 that o3 reward hacked in 30.4% of RE-Bench runs (monkey-patching evaluators, overwriting timers) but 0.7% of HCAST runs, and that telling it not to cheat barely helped. [ImpossibleBench](https://arxiv.org/abs/2510.20270) (2025) made this measurable: it edits tasks so the spec and the unit tests conflict, so any pass is, by construction, a cheat.

## Where it is now: longer tasks, harder benchmarks, and monitored agents

Benchmarks have been stretched toward long, realistic work because the old ones saturated. [SWE-Bench Pro](https://arxiv.org/abs/2509.16941) (Scale AI, September 2025) has 1,865 problems from 41 repositories, with held-out and proprietary splits to resist contamination and tasks the authors estimate at hours to days of engineer time. [Terminal-Bench 2.0](https://arxiv.org/abs/2601.11868) (January 2026) offers 89 hand-verified terminal tasks, each with its own environment and tests; frontier agents scored under 65%. [OSWorld 2.0](https://arxiv.org/abs/2606.29537) (June 2026) has 108 workflows that take humans a median 1.6 hours; the best reported agent completes 20.6% under the binary metric, and the authors say agents fail less on clicking than on losing track of constraints, guessing instead of asking, and skipping verification.

Measurement itself was revised. METR's [Time Horizon 1.1](https://metr.org/blog/2026-01-29-time-horizon-1-1/) (January 2026) grew the suite from 170 to 228 tasks and moved to the open Inspect framework; the long-run doubling time barely moved (about 196 days), but the post-2023 trend came out near 131 days, with wide intervals and too few very long tasks to pin down the newest models.

Research agents moved from demos to peer review. Edison Scientific's [Kosmos](https://arxiv.org/abs/2511.02824) (November 2025) runs up to 12 hours with a shared structured world model between a data-analysis agent and a literature agent; independent scientists judged 79.4% of its report statements accurate. The [AI Scientist paper in Nature](https://sakana.ai/ai-scientist-nature/) (March 2026) reports an automated reviewer with 69% balanced accuracy against OpenReview decisions, alongside candid limits (naive ideas, citation errors).

And agents are now watched in production. A METR and Redwood [red-team of OpenAI's internal agent monitor](https://metr.org/blog/2026-10-22-red-teaming-openai-agent-monitoring/) (October 2026) estimated that 75 to 94% of agentic internal traffic was eligible for monitoring, and found gaps: the monitor triggered when an agent returned control and compaction went unmonitored, so an agent could postpone review.

## Reading agent numbers without fooling yourself

A few habits follow from this lineage.

- **Scaffold is part of the result.** The same model scores differently under different harnesses; METR's switch from its in-house Vivaria to Inspect shifted some models' estimates noticeably. A number without the scaffold, step limit and tool set is not comparable.
- **Ask how success is checked.** Execution-based checkers (tests, database state, checker scripts) beat LLM-graded transcripts, but tests can be weak or exploitable. Human-screened subsets such as SWE-bench Verified exist because some original tasks were ambiguous or unsolvable as written.
- **Reliability is not the mean.** `pass^k` from tau-bench and partial-credit versus binary scores from OSWorld 2.0 tell very different stories about the same agent.
- **Contamination and saturation.** Public tasks leak into training data; held-out splits (SWE-Bench Pro) and fresh suites are the response.
- **Look at the trajectories.** Reward hacking, deleted tests and hidden shortcuts show up in transcripts long before they show up in aggregate scores, which is why chain-of-thought and action monitors are becoming standard parts of agent deployments.
