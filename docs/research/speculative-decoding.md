# Speculative decoding: draft fast, verify in one pass

A big model can check several guessed tokens in the time it takes to write one. Speculative decoding turns that into exact speedups, from small draft models to built-in heads, feature drafters and diffusion drafts.

## Decoding wastes the GPU

Autoregressive generation produces one token per forward pass, and each pass must stream all the model's weights (and its KV cache) from memory. At small batch sizes the arithmetic units sit mostly idle: the step is bound by memory bandwidth, not compute. That means scoring several candidate tokens in one pass costs nearly the same wall-clock time as scoring one.

Speculative decoding exploits this slack. A cheap **drafter** guesses the next few tokens; the expensive **target** model scores all of them in a single parallel pass; the longest prefix the target agrees with is kept, plus one token from the target itself. If the drafter is often right, several tokens come out of each expensive pass.

The obvious objection is quality: would the output now depend on the weaker drafter? The key result of 2022 to 2023 was that, with the right acceptance rule, the output distribution is **exactly** the target model's. So the whole field is about one quantity, how many tokens are accepted per target pass, against one cost, the drafter's own time.

## From blockwise guesses to exact speculative sampling

The idea of predicting several steps and verifying them goes back to **blockwise parallel decoding** (Stern, Shazeer and Uszkoreit, Google, 2018). They added extra output heads that predict the next k tokens, then kept the longest prefix the base model agreed with under greedy decoding, reporting up to 2x fewer iterations with no quality loss on translation.

In late 2022 and early 2023 two groups independently made this work for sampling. Leviathan, Kalman and Matias (Google, 2022) named it **speculative decoding**; Chen et al. (DeepMind, 2023) called it **speculative sampling**. Both use a modified rejection rule: accept a drafted token $x$ with probability $\min(1, p(x)/q(x))$, where $p$ is the target and $q$ the drafter, and on rejection resample from the normalized leftover distribution $\max(0, p - q)$. This provably reproduces $p$. Leviathan et al. show that if each token is accepted with rate $\alpha$ and the drafter proposes $\gamma$ tokens, the expected tokens per target pass is $(1-\alpha^{\gamma+1})/(1-\alpha)$. They reported 2 to 3x on T5-XXL; Chen et al. reported 2 to 2.5x on the 70B Chinchilla.

Two follow-ups widened the guess. **SpecInfer** (Miao et al., CMU, 2023) drafts a tree of candidate continuations and verifies the whole tree in one pass with a tree-shaped attention mask. **Online speculative decoding** (Liu et al., Berkeley, 2023) keeps distilling the drafter on live traffic, since acceptance falls when queries drift from the drafter's training data; the authors report acceptance gains of 0.1 to 0.65.

## No separate draft model: heads, layers and n-grams

A separate draft model must share the tokenizer, be served alongside the target and be kept in sync, which is awkward in production. The next wave drafted from the target itself.

**Medusa** (Cai et al., Princeton and others, 2024) revived Stern's idea at LLM scale: a few extra decoding heads on the frozen model's last hidden state each predict a token further ahead, their top candidates form a tree, and tree attention verifies it in one pass. Medusa-1 keeps the backbone frozen and stays lossless; Medusa-2 trains the backbone too for more speed.

**Self-speculative** methods draft with a cheaper version of the same network. Draft and Verify (Zhang et al., 2023) skips some intermediate layers to draft, reporting up to 1.99x on Llama-2. **LayerSkip** (Elhoushi et al., Meta, 2024) trains with layer dropout and an early-exit loss so early layers can draft and the remaining layers verify, sharing compute and cache.

**Lookahead decoding** (Fu, Bailis, Stoica and Zhang, 2024) needs no drafter at all: it runs Jacobi-style parallel iterations (guess several future tokens at once, then repeatedly refine all guesses in parallel until they stop changing) to generate n-grams, caches them, and verifies matching n-grams, reporting up to 1.8x on MT-bench.

**Multi-token prediction** moved the heads into pretraining. Gloeckle et al. (Meta, 2024) trained models to predict the next n tokens with n output heads as an auxiliary loss, and reported up to 3x faster inference from 4-token models via self-speculation. DeepSeek-V3 (December 2024) adopted a sequential multi-token prediction module, citing Gloeckle et al., and reports 85 to 90% acceptance for the second predicted token and 1.8x tokens per second.

## The EAGLE line: draft in feature space

**EAGLE** (Li, Wei, Zhang and Zhang, Peking University, Microsoft Research and Waterloo, January 2024) noticed that predicting the target's second-to-top-layer features autoregressively is easier than predicting tokens, as long as the drafter also sees the token sampled one step ahead, which removes the ambiguity of which branch was taken. A single small transformer layer on top of the target's features does the drafting. The paper reports 2.7 to 3.5x latency speedup on LLaMA2-Chat 70B while preserving the output distribution.

**EAGLE-2** (June 2024) replaced the fixed draft tree with a **dynamic** one. Because EAGLE's drafter is well calibrated, its confidence approximates acceptance probability, so the tree can grow where acceptance is likely and stay narrow elsewhere; the authors report 3.05 to 4.26x, 20 to 40% faster than EAGLE-1.

**EAGLE-3** (March 2025) found that feature prediction limited how much more training data helped. It drops feature prediction for direct token prediction and fuses low, middle and high-layer features, training with a **training-time test** that feeds the drafter its own earlier outputs, as at inference. The paper reports up to 6.5x speedup and, inside SGLang, 1.38x throughput at batch size 64, which matters because speculative gains usually shrink as batches grow and the GPU stops being idle.

## Where it is now: better drafters, parallel drafting

With EAGLE-3 and multi-token heads integrated into vLLM and SGLang, the bottleneck in 2025 and 2026 became the drafters themselves: training them, making them generalize, and making drafting less sequential.

On training, the SGLang team released SpecForge in July 2025 and described it in a [March 2026 paper](https://arxiv.org/abs/2603.18567): an EAGLE-3 training framework with target-draft decoupling and hybrid parallelism, reporting up to 9.9x faster EAGLE-3 training for Qwen3-235B-A22B, plus SpecBundle, released drafters reaching up to 4.48x end-to-end speedup in SGLang. Its motivation is telling: many popular open models shipped without matching drafters.

On generalization, [Osprey](https://arxiv.org/abs/2609.09338) (September 2026) starts drafters from pruned, pretrained small language models that are pretrained once and then lightly adapted to each target, rather than trained from scratch per target, and reports 16 to 23% longer accepted lengths across three targets, with the largest gains on out-of-domain and multilingual data.

On parallelism, EAGLE still drafts token by token, and drafting still waits for each verification to finish. [Speculative Speculative Decoding](https://arxiv.org/abs/2603.03251) (Kumar, Dao and May, March 2026) breaks that second dependence: while the target verifies, a drafter on separate hardware pre-drafts for the likely verification outcomes, and the authors report their Saguaro algorithm is on average 30% faster than optimized speculative decoding baselines. [P-EAGLE](https://arxiv.org/abs/2602.01469) (February 2026) predicts several draft positions in one pass from a learnable shared hidden state, reporting 1.10 to 1.36x over EAGLE-3 in vLLM on GPT-OSS and Qwen3-Coder models. [DFlash](https://arxiv.org/abs/2602.06036) (February 2026) goes further and uses a small **block diffusion** model, conditioned on target features, to draft a whole block in one forward pass; the authors report over 6x lossless acceleration and up to 2.5x the speedup of EAGLE-3. All of these keep the exact verification step from 2022, so quality is unchanged and only speed is at stake.
