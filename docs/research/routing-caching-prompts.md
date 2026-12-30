# Routing, caching and prompt optimization: spending compute where it pays

Not every request needs the biggest model, a fresh answer, or a long prompt. Routers, cascades, caches, prompt compressors and prompt optimizers decide where tokens go, and managed platforms now ship them as features.

## The cost lives in the application, not just the model

Model-level tricks (quantization, batching, speculative decoding) make each token cheaper. A different set of ideas works one layer up, at the application and platform level, and asks which tokens should be spent at all.

The price spread is the reason. FrugalGPT (Chen, Zaharia and Zou, Stanford, 2023) surveyed commercial LLM APIs and found fees that differ by two orders of magnitude between models. If many queries can be answered well by a cheap model, sending everything to the most capable one wastes money; if many queries repeat, recomputing them wastes money; and if prompts carry long boilerplate or badly written instructions, every call pays for that.

This thread follows four answers. **Routing and cascades** pick a model per query. **Caching** reuses earlier work, either the exact KV state of a repeated prefix or a stored answer to a similar question. **Prompt compression** removes tokens the model does not need. **Automatic prompt optimization** treats the prompt itself as a parameter to search over. Managed platforms such as Amazon Bedrock now offer versions of several of these as built-in features.

## Cascades and learned routers

**FrugalGPT** (2023) proposed an **LLM cascade**: query a cheap model first, score its answer with a small learned scorer (a DistilBERT regression model in the paper), and only escalate to a more expensive model when the score falls below a threshold learned for the task. The authors report matching GPT-4's performance with up to 98% cost reduction on their benchmarks, or 4% higher accuracy at the same cost. The weakness is latency and cost on hard queries, which pay for every model in the chain.

**AutoMix** (Aggarwal, Madaan et al., 2023) removed the trained scorer: the small model checks its own answer with few-shot self-verification, and a POMDP-based router (a partially observable Markov decision process, which treats the true answer quality as hidden and acts on noisy observations of it) decides whether to escalate given that noisy signal, reporting over 50% cost reduction at comparable performance.

A **router** avoids the chain entirely by deciding before any model runs. **Hybrid LLM** (Ding et al., Microsoft and UBC, 2024) trained a router on predicted query difficulty with a tunable quality threshold, reporting up to 40% fewer calls to the large model with no quality drop. **RouteLLM** (Ong et al., UC Berkeley and Anyscale, 2024) trained routers from human preference data, about 80k Chatbot Arena battles plus augmentation, with four router designs: similarity-weighted ranking, matrix factorization, a BERT classifier and a causal LLM classifier. The LMSYS post reports cost reductions of over 85% on MT Bench while keeping 95% of GPT-4's performance, routing between GPT-4 Turbo and Mixtral 8x7B, and the routers transferred when the model pair changed.

The core trade-off is the same throughout: a router is a classifier, and its errors are either quality losses (hard query sent to the small model) or wasted spend (easy query sent to the big one).

## Caching: exact prefixes and similar questions

There are two very different caches. A **prefix (KV) cache** stores the attention state of a repeated prompt prefix, such as a system prompt, tool definitions or a document, and is exact: the output is the same as without the cache. Prompt Cache (Gim et al., Yale, 2023) defined reusable prompt modules with a schema and reported 8x lower time-to-first-token on GPU and 60x on CPU for long prompts; serving engines such as SGLang and vLLM made prefix reuse automatic. Providers expose this as **prompt caching**: AWS states that Amazon Bedrock prompt caching, generally available since April 2025, can reduce costs by up to 90% and latency by up to 85% for supported models. The default cache lifetime is five minutes, refreshed on each reuse; since January 2026 Bedrock also offers a 1-hour lifetime for Claude Sonnet 4.5, Haiku 4.5 and Opus 4.5, aimed at long agent sessions.

A **semantic cache** stores whole responses and returns one when a new query is *similar* to a cached one, skipping the model entirely. **GPTCache** (Zilliz, 2023) set the template: embed the query, search a vector store for neighbors, and let a similarity evaluator decide on a hit, typically with a fixed threshold. It is approximate, so a wrong hit returns an answer to a different question. **MeanCache** (Gill et al., 2024) moved the cache to the user's device, trained the similarity model with federated learning and tracked conversation context to avoid answering follow-ups out of context.

**vCache** (Schroeder et al., UC Berkeley, 2025) attacked the threshold itself. A single static threshold gives no correctness guarantee, so vCache learns a threshold per cached prompt online and lets the user set a maximum error rate. The authors report up to 12.5x higher hit rates and 26x lower error rates than static-threshold and fine-tuned-embedding baselines.

## Shorter prompts and better prompts

**Prompt compression** deletes tokens that carry little information. Selective Context (Yucheng Li, 2023) scored tokens and phrases by self-information under a small language model and dropped the least informative. **LLMLingua** (Jiang et al., Microsoft, 2023) extended this with a budget controller across prompt sections and iterative token-level compression, reporting up to 20x compression with little loss; LongLLMLingua adapted it to long-context retrieval. **LLMLingua-2** (Pan et al., 2024) reframed compression as token classification: an encoder such as XLM-RoBERTa, trained on compressions distilled from GPT-4, labels each token keep or drop using context on both sides, which is faster and more faithful than perplexity scores from a causal model.

**Automatic prompt optimization** searches for better instructions instead of shorter ones. **APE** (Zhou et al., Toronto, 2022) had an LLM propose candidate instructions and selected the best by score, matching or beating human-written instructions on 19 of 24 tasks. **ProTeGi** (Pryzant et al., Microsoft, 2023) introduced natural language "gradients": an LLM critiques the prompt on failed examples and edits it, with beam search over candidates. **OPRO** (Yang et al., Google DeepMind, 2023) put past prompts and their scores into a meta-prompt and asked the LLM for better ones, reporting gains of up to 8% on GSM8K and 50% on Big-Bench Hard over human prompts.

**DSPy** (Khattab et al., Stanford, 2023) moved the target from one prompt to a whole pipeline: programs declare LM modules, and a compiler optimizes their demonstrations and instructions against a metric. **MIPRO** (Opsahl-Ong et al., 2024), released in DSPy, generalizes APE and OPRO to multi-stage programs by proposing instructions and few-shot examples per module and learning a surrogate model of which combinations score well.

## Where it is now: reflective optimizers and managed features

Prompt optimizers moved closer to training. [GEPA](https://arxiv.org/abs/2507.19457) (Agrawal et al., July 2025) samples trajectories of an LLM system, reflects on failures in natural language, proposes prompt edits and keeps a Pareto set of candidates. The authors report beating GRPO (an RL method) by 6% on average with up to 35x fewer rollouts.

Routing turned to evaluation and products. [LLMRouterBench](https://arxiv.org/abs/2601.07206) (January 2026, 33 models) finds many routers perform alike, some recent and commercial ones fail to reliably beat a simple baseline, and a large oracle gap remains. [Arch-Router](https://arxiv.org/abs/2506.16655) (June 2025) routes by user-defined domain and action preferences with a 1.5B model. OpenAI's [GPT-5 system card](https://cdn.openai.com/gpt-5-system-card.pdf) (August 2025) describes a real-time router picking a fast or a reasoning model per request, trained on live usage signals.

Caching moved toward agents and security. [Agentic Plan Caching](https://arxiv.org/abs/2506.14852) (June 2025) reuses plan templates from finished agent runs, adapted by a small model, reporting about 50% lower cost. [CacheAttack](https://arxiv.org/abs/2601.23088) (January 2026) argues the similarity that makes semantic caches hit also makes collisions easy, reporting an 86% hit rate for response hijacking.

On Amazon Bedrock, per AWS docs: **Intelligent Prompt Routing** (preview December 2024, GA April 2025) is one endpoint over exactly two models of a family. It predicts each model's response quality per request; a configured router keeps a fallback model unless another model's predicted quality beats it by more than a set response quality difference. AWS notes it is optimized for English and cannot adapt to application-specific performance data. **Prompt optimization** (GA April 2025) is a fast heuristic rewrite of one short prompt for one model, with no evaluation data. **Advanced Prompt Optimization** (May 2026) runs an evaluation-driven loop over prompt templates, sample inputs and a metric (LLM-as-a-judge rubric, Lambda function or natural language criteria) across up to five models, and can optionally shorten prompts.

## How the pieces fit in a production stack

In practice these layers compose. A request first hits an exact-match or semantic cache; on a miss it goes to a router that picks a model; the chosen model's endpoint reuses a cached prefix for the shared system prompt and tools; and the prompt itself was compressed or optimized offline for that model. Each layer has a different failure mode: semantic caches can return a wrong answer, routers can under-serve hard queries, compression can drop a fact the answer needed, and optimized prompts can overfit their evaluation set.

That makes evaluation the real bottleneck. Every one of these techniques needs a quality metric on representative traffic to set its threshold, whether that is a cache's similarity cutoff, a router's quality difference, or an optimizer's objective. Managed features make the mechanics easy, but AWS's own guidance for Intelligent Prompt Routing is to review performance regularly and monitor cost and quality metrics as models change.
