# Making attention fast: from tiling to sparse and latent attention

Exact attention got fast by respecting GPU memory, the KV cache got small by sharing and compressing keys, and long context got cheap by learning which tokens to read at all.

## Why attention is the expensive part

Self-attention, from Vaswani et al.'s 2017 Transformer, compares every query with every key. For a sequence of length $N$ the score matrix $S = QK^\top/\sqrt{d}$ is $N \times N$, so compute grows as $N^2$. A naive GPU kernel also writes $S$ and the softmax output $P$ to HBM (the GPU's large but slow off-chip memory) and reads them back. At $N = 8192$ in FP16 that is 128 MiB per head per matrix, for one layer.

During generation a different cost dominates. Each new token must read the **KV cache**, the stored keys and values of every earlier token, in every layer and head. Decoding is therefore limited by memory bandwidth, not arithmetic, and the cache size decides how many requests fit on a GPU. The NSA paper cites estimates that attention accounts for 70 to 80% of latency when decoding with a 64k-token context.

So there are really three problems, and this thread follows a separate line of work for each:

1. **Moving bytes during training and prefill.** Solved without approximation by IO-aware kernels (the FlashAttention line).
2. **The size of the KV cache.** Attacked by storing fewer or smaller keys and values (multi-query, grouped-query and multi-head latent attention).
3. **Reading the whole past for every token.** Attacked by sparse attention that is trained to read only what matters (NSA, DeepSeek Sparse Attention and their successors).

Linear attention and state space models, which drop the $N^2$ structure entirely, are a fourth route covered in the beyond-attention thread.

## Exact but IO-aware: online softmax becomes FlashAttention

Early efficiency work changed the math. Child et al.'s Sparse Transformer (OpenAI, 2019) restricted each query to fixed strided patterns to get $O(N\sqrt{N})$ cost. Many later approximations cut FLOPs too, but the FlashAttention paper observed that they often did not deliver wall-clock speedups, because the real bottleneck was memory traffic.

The key enabler was older. In 2018 Milakov and Gimelshein (NVIDIA) showed that a softmax can be computed in one pass with a **running max and running sum**: when a larger value appears, rescale what you have so far. Rabe and Staats (Google, 2021) used blockwise processing to show self-attention does not need $O(n^2)$ memory.

**FlashAttention** (Dao, Fu, Ermon, Rudra and Re, 2022) turned this into a kernel. It tiles $Q$, $K$ and $V$ into blocks that fit in on-chip SRAM, keeps a running max $m$, sum $l$ and unnormalized output per query row, and never writes $S$ or $P$ to HBM. The backward pass recomputes them instead of storing them. The result is exact attention with linear memory and, per the paper, 2 to 4x speedups over standard implementations. The paper explicitly credits the softmax decomposition to Milakov and Gimelshein and compares itself with Rabe and Staats.

Each later version chased the bottleneck the next GPU exposed:

- **FlashAttention-2** (Dao, 2023) fixed work partitioning: it parallelizes over query blocks, splits work across warps without shared-memory exchanges, and divides by $l$ once at the end. The paper notes FlashAttention reached only 25 to 40% of peak FLOPs.
- **FlashAttention-3** (Shah et al., 2024) used Hopper's asynchronous tensor cores and TMA copy engine with producer and consumer warps, overlapped softmax with matmuls, and added accurate FP8 via block quantization and incoherent processing. The authors report 1.5 to 2.0x over FlashAttention-2 on H100.
- **FlashAttention-4** (Zadouri et al., 2026) targets Blackwell, where tensor cores doubled but the exponential unit and shared memory did not. It emulates part of $e^x$ with a polynomial on the FMA units and skips rescaling unless the max jumps by more than a threshold.

## Shrinking the cache: from sharing heads to a learned latent

FlashAttention made the math fast, but decoding still reads the whole KV cache. With $n_h$ heads of size $d_h$ over $l$ layers, standard multi-head attention stores $2 n_h d_h l$ numbers per token.

**Multi-query attention** (MQA, Shazeer, 2019) lets all query heads share one key head and one value head, cutting the cache by $n_h$ times at some quality cost. **Grouped-query attention** (GQA, Ainslie et al., Google, 2023) interpolates: query heads are split into groups that each share a KV head. The GQA paper reports quality close to multi-head attention at speed comparable to MQA, and showed existing checkpoints can be uptrained to it with 5% of the original pretraining compute.

**Multi-head latent attention** (MLA), introduced in DeepSeek-V2 (2024), took a different route. Instead of sharing keys, it projects each token into one small latent vector $c_t$ (512 numbers in DeepSeek-V2 and V3) and derives every head's key and value from it with learned up-projections. Only the latent is cached. Because matrix products are associative, the key up-projection can be folded into the query at decode time, so the kernel attends directly over latents. Every head reads the same cached rows, which makes decode MQA-shaped in memory traffic while each head still sees its own keys.

Position encoding complicated this. RoPE rotates keys by position, which would sit between the query and the up-projection and block the folding. MLA's **decoupled RoPE** keeps a separate 64-wide rotated key shared by all heads, so the cache is $512 + 64 = 576$ elements per token per layer. In DeepSeek-V2's own ablations MLA scored better than MHA while caching far less, and its 7B-scale ablation found GQA and MQA below MHA on MMLU.

## Sparse attention that is trained, not bolted on

Smaller caches still have to be read in full. Sparse methods try to read only the keys that matter. Many earlier methods (KV eviction, per-query block selection, hashing) were applied to already trained dense models. The **Native Sparse Attention** paper (Yuan et al., DeepSeek-AI and Peking University, 2025) argued they rarely delivered real speedups: some sped up only decode or only prefill, per-head selection broke GQA's shared cache, and the model never learned to work with the sparsity.

NSA is trained with sparsity from scratch. Each query attends through three branches mixed by learned gates: **compressed** summaries of blocks of past tokens, a **selected** set of full-resolution blocks (top-$n$ blocks scored by reusing the compressed branch's attention, shared across a GQA group), and a **sliding window** of recent tokens. A custom Triton kernel loads each selected block once for the whole group. On 8 A100s the authors report forward speedups of up to 9.0x over FlashAttention-2 at 64k tokens, and a 27B MoE model that matched or beat its full-attention twin on their benchmarks.

**DeepSeek Sparse Attention** (DSA), in DeepSeek-V3.2 (2025), simplified this. A cheap FP8 **lightning indexer** scores every past token, and the main attention reads only the top 2048. DSA is built on MLA in its MQA mode, citing NSA's point that each KV entry must be shared across queries for kernel efficiency. It was added to an existing dense checkpoint by continued training: the indexer first learns to imitate dense attention scores, then everything trains sparsely.

Neither NSA nor DSA shrinks the stored cache; they cut what is read and computed per token. DSA's indexer is still quadratic over a sequence, just with a much smaller constant.

## Where it is now: compression and sparsity stacked together

The newest systems combine the three ideas instead of choosing one.

**DeepSeek-V4** (April 2026) folds DSA into a hybrid of **Compressed Sparse Attention** (CSA), which compresses every $m$ tokens of KV into one entry and then applies DSA, with the lightning indexer now computed in FP4, to pick the top-$k$ compressed entries, and **Heavily Compressed Attention** (HCA), which compresses far more aggressively and attends densely over the result. A small sliding window covers recent tokens, KV is stored mostly in FP8, and both attention types are multi-query. The report states that at a 1M-token context V4-Pro needs 27% of the per-token inference FLOPs and 10% of the KV cache of DeepSeek-V3.2.

DSA itself spread beyond DeepSeek: Zhipu's **GLM-5** report (February 2026) says the model adopts DSA to cut training and inference cost while keeping long-context fidelity.

On the kernel side, **FlashAttention-4** (March 2026) shows the exact-attention line is far from finished. The authors report up to 1613 TFLOPs/s in BF16 on B200 (71% utilization), written entirely in the Python-embedded CuTe-DSL, and note that cuDNN has since adopted many of the same techniques.

A smaller, widely adopted change is **gated attention** (Qiu et al., Qwen, 2025): a head-specific sigmoid gate after attention. Across 30 variants of 15B MoE and 1.7B dense models, the authors found it consistently improved quality and stability and removed the "attention sink" where heads dump weight on the first token. The Qwen3-Next and Qwen3.5 model cards list gated attention for their full-attention layers.

## How these pieces show up in a serving stack

In practice an inference engine mixes forms depending on the phase. vLLM's MLA implementation uses the absorbed, MQA-shaped path for decode, where memory traffic dominates, and up-projects latents into ordinary per-head keys and values for prefill, where compute dominates. DeepSeek's FlashMLA write-up estimates that with all 128 heads on one GPU the decode kernel is close to compute-bound, unusual for attention.

The cache trick also changes parallelism. GQA's KV heads can be split across GPUs, but MLA has effectively one KV head, so tensor parallelism over heads duplicates the whole latent cache on every GPU. vLLM documents this and offers context parallelism, sharding the cache along the sequence instead.

The lesson that runs through the whole thread: theoretical FLOP savings are not speedups. FlashAttention won by counting bytes, MLA by counting cache elements, and NSA and DSA by making every head in a group read the same contiguous memory.
