# Safety tooling: guardrails, unlearning, watermarking and evaluation

Refusal training is not enough, so production systems add classifiers around the model, try to delete dangerous knowledge, watermark what it writes, and grade it with other models. What each does and where it breaks.

## Why safety training alone leaks

A model fine-tuned to refuse harmful requests still has the knowledge it refuses to share, and refusals can be talked around. Anthropic's [Constitutional Classifiers](https://arxiv.org/abs/2501.18837) paper frames the threat precisely: **universal jailbreaks**, prompting strategies that bypass safeguards across many queries. In Anthropic's own measurement, an unguarded model was jailbroken 86% of the time on its test set.

So deployed systems wrap the model in layers, each covering a different failure:

- **Guardrails**: separate classifiers that screen the user's input and the model's output against a policy.
- **Unlearning**: editing the weights so the model no longer *has* a capability, which matters most for open-weight models where wrappers can be stripped.
- **Watermarking**: marking generated text so it can later be identified as machine-written.
- **Evaluation**: scoring outputs for quality and safety, increasingly with another LLM as the judge.

Each layer has a cost (latency, extra refusals of harmless requests, compute) and a known way to fail. The history below is largely the story of measuring those costs honestly.

## Guardrails: from fixed filters to policy-following classifiers

[Llama Guard](https://arxiv.org/abs/2312.06674) (Inan et al., Meta, December 2023) made the modern pattern concrete: take a small LLM (Llama 2 7B), instruction-tune it on a hazard taxonomy, and have it classify both prompts and responses as safe or unsafe with the violated category. Because the taxonomy is in the prompt, it can be adapted zero-shot. Google's [ShieldGemma](https://arxiv.org/abs/2407.21772) (July 2024) followed on Gemma 2 with mostly synthetic training data and reported +10.8% AU-PRC over Llama Guard on public benchmarks. [Llama Guard 4](https://huggingface.co/meta-llama/Llama-Guard-4-12B) (April 2025) is a 12B model pruned from Llama 4 Scout that also reads images and uses the 14-category MLCommons hazard taxonomy.

Cloud platforms packaged the same idea as configuration. [Guardrails for Amazon Bedrock](https://aws.amazon.com/blogs/aws/guardrails-for-amazon-bedrock-now-available-with-new-safety-filters-and-privacy-controls/) reached general availability in April 2024 with denied topics, content filters including a prompt-attack filter, PII redaction and word filters, applied to any model on the platform; AWS claimed it blocks up to 85% more harmful content than some models' built-in protections.

Anthropic's [Constitutional Classifiers](https://arxiv.org/abs/2501.18837) (January 2025) attacked universal jailbreaks specifically. A natural-language constitution of allowed and disallowed content drives synthetic training data for input and streaming output classifiers. Over 3,000 estimated hours of red teaming found no universal jailbreak against an early system, at the cost of a 0.38% absolute rise in refusals and 23.7% inference overhead. The lesson was that classifiers can be robust if trained on the right synthetic data, but cost and over-refusal are the price to engineer down.

## Unlearning: removing knowledge is harder than hiding it

**Machine unlearning** began as a privacy problem. [SISA training](https://arxiv.org/abs/1912.03817) (Bourtoule et al., 2019) shards and slices training data so a deleted point only requires retraining one shard; it gave exact deletion with a 4.63x speedup on one dataset but needs to be planned before training.

LLMs needed approximate methods. [Who's Harry Potter?](https://arxiv.org/abs/2310.02238) (Eldan and Russinovich, Microsoft, 2023) fine-tuned Llama 2 7B for about one GPU hour on generic replacement labels to erase the books' content while keeping benchmark scores. [TOFU](https://arxiv.org/abs/2401.06121) (Maini et al., 2024) built a clean test, 200 fictitious author profiles never seen in pretraining, and found none of the baseline methods truly behaved like a model that never saw the forget set. [WMDP](https://arxiv.org/abs/2403.03218) (Li et al., Center for AI Safety and collaborators, 2024) moved the target to hazardous knowledge: 3,668 questions proxying bio, cyber and chemical risk, plus **RMU**, which perturbs internal representations on hazardous text while preserving general ability.

Then the attacks arrived. [Łucki et al.](https://arxiv.org/abs/2409.18025) (2024) showed that finetuning on 10 unrelated examples, or removing specific activation directions, recovered most RMU-unlearned capability: much unlearning hides knowledge rather than deleting it. That result reshaped the field toward robustness against relearning and toward removing knowledge before it is ever learned.

## Watermarks and judges

[Kirchenbauer et al.](https://arxiv.org/abs/2301.10226) (University of Maryland, January 2023) gave the template for text watermarking. Before each token, a hash of the previous token splits the vocabulary into a random "green" list, and sampling softly favors green tokens. A detector that knows the key counts green tokens and computes a p-value, with no access to the model. Google DeepMind's [SynthID-Text](https://www.nature.com/articles/s41586-024-08025-4) (Dathathri et al., Nature, October 2024) made watermarking production-ready by modifying only sampling, integrating with speculative decoding, and running a live test on nearly 20 million Gemini responses that showed no quality loss in user feedback. The hard limits are shared by all such schemes: short or low-entropy text (code, facts) carries little signal, and paraphrasing weakens it.

Evaluation moved the other way, from fixed metrics to models. [BERTScore](https://arxiv.org/abs/1904.09675) (2019) compared contextual embeddings instead of exact n-grams. [G-Eval](https://arxiv.org/abs/2303.16634) (2023) had GPT-4 fill a scoring form after chain-of-thought, reaching 0.514 Spearman correlation with humans on summarization. [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) (Zheng et al., LMSYS, 2023) introduced MT-Bench and Chatbot Arena, found GPT-4 judges agreed with humans over 80% of the time, about human-to-human agreement, and named the biases: position, verbosity and self-enhancement. [Prometheus 2](https://arxiv.org/abs/2405.01535) (Kim et al., 2024) released open evaluator models that handle both direct scores and pairwise comparisons against user-defined criteria.

## Where it is now

Guardrails got cheaper. Anthropic's [Constitutional Classifiers++](https://arxiv.org/abs/2601.04603) (January 2026) classifies whole exchanges in context, cascades a cheap screen into an expensive classifier, and ensembles **linear probes on the model's own activations** with external classifiers. The paper reports a 40x compute reduction over its baseline exchange classifier and a 0.05% refusal rate on production traffic; the [announcement](https://www.anthropic.com/research/next-generation-constitutional-classifiers) puts the added compute at about 1%. Open models turned policies into prompts: OpenAI's [gpt-oss-safeguard](https://huggingface.co/openai/gpt-oss-safeguard-20b) (October 2025) reasons over a developer-written policy at inference time, and [Qwen3Guard](https://arxiv.org/abs/2510.14276) (October 2025) adds a streaming variant that classifies token by token.

Unlearning research turned to robustness. [Distillation Robustifies Unlearning](https://arxiv.org/abs/2506.06278) (June 2025) shows that a fresh or noised student distilled from an unlearned model does not inherit its latent capability; its UNDO method approaches retraining-from-scratch robustness at 60 to 80% of the compute. [Deep Ignorance](https://arxiv.org/abs/2508.06601) (O'Brien et al., August 2025) filtered biothreat text out of pretraining for 6.9B models, which then resisted up to 10,000 steps of adversarial finetuning but could still use such knowledge supplied in context.

Watermarking became a compliance requirement. Citing EU AI Act marking duties that apply from 2 August 2026, Anthropic [announced](https://www.anthropic.com/news/claude-text-watermark) in August 2026 a SynthID-Text-style watermark for Claude text, with a detection API in private preview, and stated limits: short or factual passages carry little signal and a full rewrite removes it.

LLM judges got audited. [Reliability without Validity](https://arxiv.org/abs/2606.19544) (June 2026) evaluated 21 judges over about 541,000 judgments: chance-corrected agreement ran 33 to 41 points below raw agreement on MT-Bench, and two production judges were position-biased despite near-perfect test-retest consistency.
