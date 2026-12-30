# Beyond attention: state space models, linear attention and hybrids

Recurrent layers with a fixed-size memory came back as linear attention, Mamba and Gated DeltaNet. They did not replace attention, but most new long-context models now mix them with a few attention layers.

## The price of remembering everything

A softmax attention layer keeps every past token's key and value in a **KV cache** and compares each new token against all of them. That makes lookup exact, but memory grows linearly with context and total compute grows quadratically. AI21's Jamba paper gives a concrete number: at 256K tokens, Llama-2 7B (32 layers, 32 KV heads of size 128, 16-bit) needs 128 GiB of KV cache for a single sequence.

An RNN does the opposite. It folds each token into a **fixed-size state**, so each new token costs the same no matter how long the context is. Classic RNNs lost to Transformers for two reasons: training is sequential over time, which wastes GPUs, and a small vector state forgets.

Everything in this thread is an attempt to get both properties: a recurrent, constant-memory form for generation and a parallel, matmul-friendly form for training. Two research communities arrived at nearly the same answer from different starting points. One began from attention and removed the softmax (**linear attention**). The other began from control theory and discretized continuous systems (**state space models**, SSMs). By 2024 they were shown to be two views of one family, and by 2025 the practical question had become how to mix them with attention.

## Two roads to a recurrent Transformer

**Linear attention.** Katharopoulos et al. (Idiap and EPFL, 2020) wrote attention with a similarity $\phi(q)^\top\phi(k)$ instead of $\exp(q^\top k)$. Matrix products can then be regrouped so the $N \times N$ matrix never forms: the past is summarized by a matrix state $S_t = S_{t-1} + v_t k_t^\top$, read as $o_t = S_t q_t$. The paper's title says it: Transformers are RNNs. Schlag, Irie and Schmidhuber (IDSIA, 2021) then showed this state is a **fast weight memory** that stores key-value pairs by adding outer products. They identified its weakness: it can only add, never overwrite, and it holds roughly $d_k$ clean associations before stored values blur together. They proposed the **delta rule** fix: read what the memory currently returns for $k_t$ and replace it.

**State space models.** Gu and colleagues at Stanford started from HiPPO (2020), a principled way to compress a signal's history online into polynomial coefficients. **S4** (Gu, Goel and Re, 2021) made the resulting linear state space layer efficient to train as a long convolution and set strong results on long-range benchmarks. But S4's dynamics were fixed per layer, independent of the input, which hurt on language.

**Mamba** (Gu and Dao, 2023) made the SSM parameters functions of the current token, so the layer can choose what to keep and what to forget. That broke the convolution trick, so the authors wrote a hardware-aware parallel scan. They reported 5x higher inference throughput than Transformers and strong language modeling at small and medium scale. In parallel, **Gated Linear Attention** (Yang et al., 2023) added data-dependent decay gates to linear attention with an IO-aware chunkwise kernel.

## The roads merge: Mamba-2, DeltaNet and Gated DeltaNet

**Mamba-2** (Dao and Gu, 2024) proved the connection formally. Its **state space duality** shows a selective SSM with scalar decay per head is the same function as masked linear attention whose mask multiplies decays between positions. That gives two ways to compute one layer: a recurrent form for decoding and a quadratic, matmul-friendly form used inside chunks for training. The paper reports its kernel is 2 to 8x faster than Mamba's scan.

The remaining weakness was recall. A decay gate forgets everything at the same rate, so it cannot remove one stale fact while keeping others. The delta rule can, but it was strictly sequential to train. Yang et al. (2024) found a chunkwise parallel algorithm for **DeltaNet** using a compact representation of products of Householder-like matrices, trained a 1.3B model on 100B tokens, and reported better perplexity and zero-shot results than Mamba and GLA.

**Gated DeltaNet** (Yang, Kautz and Hatamizadeh, NVIDIA, 2024) combined the two: decay the whole state by a data-dependent $\alpha_t$, then apply a targeted delta-rule write. In the paper's words, gating enables rapid erasure while the delta rule enables targeted updates. In an online-learning view, the state is a set of fast weights trained by one gradient step per token, with $\beta_t$ as the learning rate and $\alpha_t$ as weight decay. The same view underlies the memory-and-depth thread's test-time training layers.

Even so, a fixed state compresses. At equal training data, NVIDIA's 8B comparison (Waleffe et al., 2024) found pure Mamba models matched or beat Transformers on many tasks but lagged on copying, in-context learning such as 5-shot MMLU, and long-context reasoning.

## Why hybrids won the first round

If the state is good at cheap, smooth mixing and attention is good at exact lookup, use both. **Jamba** (AI21, 2024) interleaved one attention layer for every seven Mamba layers, with MoE in every other layer. Its authors reported that a pure Mamba model failed to follow few-shot output formats, and that adding attention fixed it, with induction-like heads appearing in the attention layers. With only 4 attention layers, Jamba's KV cache at 256K tokens was 4 GiB versus 32 GiB for Mixtral.

The same NVIDIA study that exposed Mamba's recall gap built **Mamba-2-Hybrid**: 43% Mamba-2, 7% attention and 50% MLP layers. At 8B and 3.5T tokens it beat the matched Transformer on the evaluated tasks and was predicted to generate up to 8x faster at long context. **Nemotron-H** (NVIDIA, 2025) scaled that recipe to 8B and 56B models and reported accuracy on par with similar open Transformers at up to 3x the inference speed.

Linear attention followed. **Qwen3-Next** (Alibaba, September 2025) shipped 48 layers as 12 repeats of three Gated DeltaNet layers and one gated full-attention layer, each followed by MoE. **Kimi Linear** (Moonshot, October 2025) introduced Kimi Delta Attention, a Gated DeltaNet with finer per-channel gating, mixed with MLA layers. Under an identical training recipe the authors report it beat full MLA while cutting KV cache by up to 75% and reaching up to 6x decoding throughput at 1M tokens.

The common design rule from these ablations: keep a small fraction of layers as global attention, spread them out, and let recurrent layers do the rest.

## Where it is now: production hybrids, Mamba-3, and a dissent

Hybrids are now shipping at frontier scale, and the newest releases keep the pattern: Moonshot's **Kimi K3** (July 2026, 2.8T parameters) mixes 69 Kimi Delta Attention layers with 24 gated MLA layers, and **Qwen3.8** (August 2026, 2.4T) repeats Qwen3.5's 3:1 layout. **Qwen3.5** (February 2026) carried the Qwen3-Next layout to a 397B-parameter MoE: per its model card, 60 layers as 15 blocks of three Gated DeltaNet layers and one gated attention layer, with a native 262,144-token context. NVIDIA's **Nemotron 3** family (white paper, December 2025) uses a hybrid Mamba-Transformer MoE design with contexts up to 1M tokens, and the **Nemotron 3 Ultra** report (June 2026) describes a 550B-total, 55B-active hybrid that the authors say reaches up to about 6x higher inference throughput than comparable open models at on-par accuracy.

On the recurrent side, **Mamba-3** (Lahoti et al., with Dao and Gu, March 2026) designs for inference first. It adds an SSM-derived discretization, complex-valued state transitions for state tracking, and a multi-input, multi-output form that does more work per state update without adding decode latency. At 1.5B scale the authors report 0.6 points better average downstream accuracy than Gated DeltaNet (1.8 with MIMO), and Mamba-2-level perplexity with half the state size.

Not everyone went hybrid. MiniMax's M1 used a Lightning (linear) attention hybrid, but the M2 pretraining lead wrote in October 2025 that M2 returned to full attention. The post reports that hybrids matched full attention on standard benchmarks but showed clear deficits in complex multi-hop reasoning at larger scale, that linear attention is far more sensitive to numerical precision, and that inference infrastructure (prefix caching, speculative decoding) is less mature. DeepSeek, meanwhile, took the compressed and sparse attention route described in the efficient-attention thread. The honest summary is that hybrids won the first round on efficiency, and the evaluation of their weaknesses on long agentic tasks is still going on.
