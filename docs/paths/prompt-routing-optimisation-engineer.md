# Learning path: Prompt / routing optimisation engineer

For a prompt and routing team on an LLM platform such as Amazon Bedrock: pick the cheapest model that is good enough for each request, write and tune the prompt for that model, and prove the change with solid evaluation.

## Must do

The core of the job. Do these first.

1. [Amazon Bedrock and the AWS generative AI stack](https://devdump.katkode.com/courses/bedrock-aws-ml-stack.md): The platform: model catalog, routing, prompt management, evaluation.
2. [LLM routing and cascades: cheap model or strong model](https://devdump.katkode.com/courses/llm-routing-cascades.md): Routers and cascades: the quality versus cost trade-off the team owns.
3. [Automatic prompt optimization: APE, OPRO and DSPy](https://devdump.katkode.com/courses/prompt-optimization.md): Automatic prompt tuning (DSPy, OPRO-style search).
4. [LLM-as-judge for relevance labeling](https://devdump.katkode.com/courses/llm-as-judge.md): How quality is scored at scale, and where judges are biased.
5. [Evaluating generated text: metrics, LLM judges and human preference](https://devdump.katkode.com/courses/llm-generation-eval.md): Evaluating open-ended LLM outputs.
6. [A/B testing: power, variance reduction, sequential tests and pitfalls](https://devdump.katkode.com/courses/ab-testing-experimentation.md): Proving a routing or prompt change works on live traffic.
7. [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md): Prompt design and reliable JSON or schema output.
8. [Semantic caching and prompt compression](https://devdump.katkode.com/courses/semantic-caching-prompt-compression.md): Cutting cost and latency before any model is called.

## Next

What routers depend on.

1. [Latency and cost tradeoffs for LLM reranking](https://devdump.katkode.com/courses/llm-rerank-cost.md): Cost-aware choices between a cheap and an expensive model.
2. [Avoiding overfitting to a public query set](https://devdump.katkode.com/courses/eval-overfitting.md): Why benchmark gains often do not hold on real traffic.
3. [Recommender retrieval: two towers, sequences and bandits](https://devdump.katkode.com/courses/recsys-retrieval-bandits.md): Online learning: how a router adapts as traffic changes.
4. [Zero-shot classification: labels chosen at inference time](https://devdump.katkode.com/courses/zero-shot-classification.md): Classifying incoming prompts, the input step of a router.
5. [LLM query parsing: natural language to structured filters](https://devdump.katkode.com/courses/llm-query-parsing.md): Understanding what a request asks for before routing it.
6. [Test-time compute scaling: sampling, search and thinking longer](https://devdump.katkode.com/courses/test-time-compute-scaling.md): When paying for more thinking is worth it.
7. [Efficient reasoning: overthinking and length control](https://devdump.katkode.com/courses/efficient-reasoning.md): Getting reasoning quality without the full token bill.
8. [Knowledge distillation: teaching a small model with a big one](https://devdump.katkode.com/courses/knowledge-distillation.md): Making small models good enough to take more traffic.
9. [Guardrails for LLM applications](https://devdump.katkode.com/courses/llm-guardrails.md): The safety layer that sits in the same request path.
10. [MLOps: feature stores, drift detection and model monitoring](https://devdump.katkode.com/courses/mlops-drift-monitoring.md): Noticing when traffic stops looking like the training data.

## Cost and latency

What makes one model cheaper or faster than another.

1. [GPU and inference basics](https://devdump.katkode.com/courses/study-gpu-and-inference-basics.md): Why bigger models cost more per token.
2. [LLM inference systems and KV-cache memory management](https://devdump.katkode.com/courses/llm-inference-kv-cache.md): How prompt caching actually works.
3. [Speculative decoding: draft fast, verify in one pass, lose nothing](https://devdump.katkode.com/courses/speculative-decoding.md): A latency technique that competes with routing.
4. [Serving many LoRA adapters on one base model](https://devdump.katkode.com/courses/multi-lora-serving.md): Serving many adapted models cheaply.
5. [Deterministic inference: bitwise equivalence and reproducibility](https://devdump.katkode.com/courses/deterministic-inference.md): Reproducible evaluation runs.
6. [LLM weight quantization: GPTQ, AWQ and GGUF](https://devdump.katkode.com/courses/llm-weight-quantization.md): How cheaper versions of a model are made.

## Background

Useful context once the rest is done.

1. [LLM tool use and the Model Context Protocol (MCP)](https://devdump.katkode.com/courses/llm-tool-use-mcp.md): Much real traffic is tool and agent calls, which route differently.
2. [Agent harnesses: the loop, tools, context and control around an LLM](https://devdump.katkode.com/courses/agent-harness.md): How agent loops call models, step after step.
3. [Process reward models: grading reasoning one step at a time](https://devdump.katkode.com/courses/process-reward-models.md): Scoring models used to judge and select answers.
4. [Reward hacking: when optimizing the score breaks the task](https://devdump.katkode.com/courses/reward-hacking.md): How optimising against a scorer goes wrong.
5. [Hyperparameter tuning: GPs, Bayesian optimization, Hyperband and PBT](https://devdump.katkode.com/courses/bayesian-optimization-hyperparameters.md): Tuning router thresholds and prompt search efficiently.
6. [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md): The significance testing behind every result you present.
