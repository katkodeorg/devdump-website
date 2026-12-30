# Multi-head latent attention (MLA)

How DeepSeek's MLA caches one 512-wide latent plus a 64-wide RoPE key per token, absorbs the up-projections so decode never rebuilds keys, and what that means for kernels and serving.

LLMs and training · Advanced · 7 lessons · about 100 minutes · https://devdump.katkode.com/courses/multi-head-latent-attention

Why it matters: MLA reworks attention heads to shrink the KV cache.

Prerequisites: [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md), [GPU and inference basics](https://devdump.katkode.com/courses/study-gpu-and-inference-basics.md)

## What you will learn

- Compute KV cache per token for MHA, GQA, MQA and MLA from a model config
- Explain how low-rank joint compression lets each head rebuild keys and values from one latent
- Show why absorbing W_UK and W_UV is exact and why it makes MLA decode MQA-shaped
- Explain why RoPE breaks absorption and how a shared decoupled RoPE key fixes it
- Build an MLA layer in PyTorch and verify its absorbed decoder against the plain form
- Choose absorbed vs plain attention from a FLOP count, and the right parallelism when serving MLA
- Size an FP8 latent cache row and explain how sparse attention reuses the MLA cache layout
- Explain why GQA is a special case of MLA at equal cache and how GQA or MHA models are converted

## Lesson 1: Why per-head keys and values make the KV cache huge

Recall from the GPU course: during decoding, every past token's key and value vectors stay in GPU memory (the **KV cache**) so the next token can attend to them without recomputing them. Decoding is memory-bound (each step spends more time reading weights and cache from memory than doing arithmetic), so the size of this cache decides how many requests fit in a batch and how long a context can get.

In standard **multi-head attention (MHA)**, each of the $n_h$ heads has its own key and its own value of size $d_h$, in every one of the $l$ layers. The DeepSeek-V2 paper writes the cache per token as:

$$
\text{MHA cache per token} = 2\, n_h\, d_h\, l \ \text{elements}
$$
*In words: 2 times the number of heads times the head size times the number of layers. The 2 counts keys and values. Elements, not bytes: BF16 (bfloat16, a 16-bit floating-point format) stores each element in 2 bytes, so multiply by 2.*

Plug in the attention shape of DeepSeek-V3 ($n_h = 128$ heads, $d_h = 128$, $l = 61$ layers) as if it used plain MHA: $2 \times 128 \times 128 \times 61 = 1{,}998{,}848$ elements, and at 2 bytes each in BF16 that is 3,997,696 bytes, about 4.0 MB per token. A single 128K-token context (131,072 tokens) multiplies that by 131,072: about 524 GB of cache, for one sequence.

The cache is big because every head stores its own key and value. Cut the number of stored heads and the cache shrinks.

Two earlier fixes do exactly that:

- **Multi-query attention (MQA)**, Shazeer 2019: all query heads share one key head and one value head. Cache: $2 d_h l$.
- **Grouped-query attention (GQA)**, Ainslie et al. 2023: query heads are split into $n_g$ groups, each sharing one key and value head. Cache: $2 n_g d_h l$.

Both save memory by giving many heads the *same* keys and values, and both cost quality. DeepSeek-V2 measured this with an ablation, an experiment that trains otherwise identical models and changes only one component, here the attention type (Appendix D.1). The models were 7B dense models (7 billion parameters, all of them used for every token), each trained on 1.33T (1.33 trillion) tokens. They were scored on MMLU (Massive Multitask Language Understanding), a benchmark of multiple-choice questions across 57 subjects such as law, medicine and math; the score is the percent answered correctly. MMLU was 45.2 with MHA, 41.2 with GQA (8 groups) and 37.9 with MQA.

**Animation: KV cache for one sequence vs context length (V3 attention shape)**
1. With 128 heads of size 128 and 61 layers in BF16, MHA needs about 524 GB at 131,072 tokens. Note the log scale: each gridline is 10x.
2. GQA with 8 groups stores 8 key and value heads instead of 128, a 16x cut (32.7 GB at 128K). MQA stores one, a 128x cut (4.1 GB).
3. MLA, as configured in DeepSeek-V3, caches 576 elements per token per layer (a 512-wide latent plus a 64-wide position key, built in lessons 2 and 4): 9.2 GB at 128K. That sits between MQA and GQA-8, while every head still gets its own content keys and values.
4. Batch 8 sequences: everything scales linearly. Simplified: real servers also store weights and activations, and page the cache in blocks.

**Animation: Cached elements per token per layer**
1. Per layer, MHA caches $2 \times 128 \times 128 = 32{,}768$ numbers for every token. This dwarfs everything else.
2. Same numbers as KiB (kibibytes, 1,024 bytes each) per token over all 61 layers in BF16: 3904, 244, 68.6 and 30.5 KiB. MLA is 1.76% of MHA, a 56.9x reduction.

**Predict:** MLA in DeepSeek-V2 and V3 caches a compressed latent of $d_c = 512$ elements plus a position key of $d_h^R = 64$ elements (lessons 2 and 4 build both): $512 + 64 = 576$ per token per layer, with $d_h = 128$. A GQA model with how many groups would cache the same amount?

*Answer:* GQA caches $2 n_g d_h = 256\, n_g$ per layer, so $n_g = 576 / 256 = 2.25$. The DeepSeek-V2 paper states exactly this: with $d_c = 4 d_h$ and $d_h^R = d_h / 2$, the MLA cache equals GQA with only 2.25 groups (Table 1). The surprise is the quality claim that comes with it: the paper reports MLA performing better than MHA in its runs, not just better than GQA.

> **warn:** The paper counts cache size in **elements**, regardless of storage precision. Quantizing the cache, storing each element in fewer bits such as FP8 (an 8-bit floating-point format) or lower, is a separate, stackable trick. When comparing headline numbers, check whether both sides use the same precision.

> **key:** Cache size per token is set by what you store per token per layer. MQA and GQA shrink it by sharing keys and values across heads. MLA's bet is different: store one small learned vector per token and let each head derive its own keys and values from it.

**Quiz:** A model with 128 query heads switches from MHA to GQA with 8 groups, keeping $d_h$ and layer count fixed. By how much does its KV cache shrink?
A. 8x, because there are 8 groups
B. 2x, because keys and values are both still stored
C. 16x, because 128 key and value heads become 8
D. 128x, because only one head is stored

*Answer:* C. 16x, because 128 key and value heads become 8. Cache is $2 n_g d_h l$ for GQA vs $2 n_h d_h l$ for MHA, so the ratio is $n_h / n_g = 128 / 8 = 16$. MQA would be the 128x case.

**Quiz:** Why didn't DeepSeek simply use MQA, which has an even smaller cache than MLA?
A. MQA cannot be used with a KV cache
B. In their 7B ablation MQA lost clearly to MHA on hard benchmarks, and they wanted MHA-level quality
C. MQA needs more GPU memory for weights
D. MQA does not support causal masking

*Answer:* B. In their 7B ablation MQA lost clearly to MHA on hard benchmarks, and they wanted MHA-level quality. DeepSeek-V2 Appendix D.1 shows MQA at 37.9 MMLU vs 45.2 for MHA at 7B. MLA was designed to get a small cache without paying that quality cost.

## Lesson 2: Low-rank joint compression: cache one latent, rebuild every head

MLA (multi-head latent attention, introduced in DeepSeek-V2) keeps full multi-head attention, with $n_h$ distinct keys and values per token, but changes how they are produced. Instead of projecting the layer input $h_t$ straight to keys and values, it first squeezes $h_t$ into a short **latent vector** $c_t^{KV}$ of size $d_c$, and then expands that latent into every head's key and value. *Latent* means hidden: $c_t^{KV}$ is an internal learned code, not itself a key or a value.

"Joint" means one latent feeds both keys and values. "Low-rank" refers to matrix rank, the number of independent directions a matrix's outputs can span. Chaining the down-projection and an up-projection gives one big matrix from $h_t$ to all keys and values, but every output passes through the $d_c$ numbers of the latent, so that matrix has rank at most $d_c$: all $2 n_h d_h$ key and value numbers of a token are determined by just $d_c$ numbers.

$$
c_t^{KV} = W^{DKV} h_t, \qquad k_t^{C} = W^{UK} c_t^{KV}, \qquad v_t^{C} = W^{UV} c_t^{KV}
$$
*Eqs. 9 to 11 of DeepSeek-V2, in words: the latent is the down-projection W_DKV times the layer input; each head's key and value are the up-projections W_UK and W_UV times that latent (C marks content). Only the latent is cached; keys and values can always be rebuilt from it.*

A tiny example. Hidden size $d = 4$, two heads with $d_h = 2$, latent size $d_c = 2$, and no position encoding yet. The learned matrices are:

- $W^{DKV}$ has rows $(0.5, 0, 0.5, 0)$ and $(0, 0.5, 0, -0.5)$.
- $W^{UK}$: head 1 is the identity; head 2 has rows $(1, 1)$ and $(1, -1)$.
- $W^{UV}$: head 1 has rows $(1, -1)$ and $(0, 1)$; head 2 is $2I$ (twice the identity).

Three tokens arrive with $h_1 = (1, 0, 2, -1)$, $h_2 = (0, 1, 1, 1)$ and $h_3 = (2, 1, 0, 0)$. Their latents are $c_1 = (1.5, 0.5)$, $c_2 = (0.5, 0)$ and $c_3 = (1, 0.5)$.

**Animation: What each scheme writes to the cache (toy layer)**
1. Token 1. MHA stores head 1 key (1.5, 0.5), head 2 key (2, 1), then the two values (1, 0.5) and (3, 1): 8 numbers. MLA stores only the latent (1.5, 0.5).
2. Token 2 adds 8 more numbers to the MHA cache and 2 to the MLA cache.
3. After three tokens: 24 numbers vs 6. The ratio is $2 n_h d_h / d_c = 8 / 2 = 4$ and it holds at any length.
4. Nothing is lost: head 2's key for token 1 is $W^{UK}_2 c_1 = (1.5 + 0.5,\ 1.5 - 0.5) = (2, 1)$, exactly what MHA stored. Every cached MHA number is a fixed linear function of the latent.

The catch is the bottleneck. In MHA the keys and values of all heads can be any $2 n_h d_h$ numbers. In MLA they must lie in a $d_c$-dimensional subspace, because they are all linear in $c_t^{KV}$. In DeepSeek-V2 and V3 that is 32,768 numbers per layer generated from 512 ($d_c = 512$, $n_h = 128$, $d_h = 128$). Training learns $W^{DKV}$, $W^{UK}$ and $W^{UV}$ together so the latent keeps what attention needs.

**Animation: One MLA layer in DeepSeek-V3, with sizes**
1. Keys and values: the 7168-wide input is projected down to a 512-wide latent, then up to 128 heads of keys and 128 heads of values.
2. Position: a separate 64-wide key carries rotary position (RoPE), which encodes a token's position by rotating pairs of key dimensions. It is one vector shared by all heads. Lesson 4 explains why it must be separate.
3. Queries are also squeezed through a 1536-wide latent. This saves activation memory in training; it does not affect the KV cache, since queries are never cached.
4. What is cached per token per layer: c_KV (512) and k_R (64), 576 numbers. Plain MHA with this shape would cache 32,768.
5. Decoding one token: compute its c_KV and k_R, append them to the cache, then attend over all cached latents.

Two details from the paper matter in practice. First, DeepSeek-V2 notes that low-rank compression changes the output scale of a layer, so it adds RMSNorm layers (root mean square normalization: divide a vector by the root mean square of its entries, then multiply by a learned gain per dimension) after the compressed latents, and multiplies "additional scaling factors" at the width bottlenecks, which it names as the compressed latents and the hidden states of the routed experts (the small feed-forward networks of a mixture-of-experts layer, lesson 6). An RMSNorm output has the same scale whatever its input's scale was, which is why it suits a bottleneck. The paper gives no values for the extra factors, and in the attention layer the released V3 inference code applies only the norms: `kv_norm` on the 512-wide KV latent (the normalized latent is what gets cached) and `q_norm` on the query latent.

Second, DeepSeek-V2-Lite, the small 15.7B-parameter release, drops the query compression entirely, which shows it is an optional training-memory saving, not part of the cache trick.

> **warn:** MLA is not a compression applied to an already trained model's cache, like PCA (principal component analysis, which finds the few directions that capture most of the variation in a set of vectors) run on stored keys. The down- and up-projections are ordinary weights learned from scratch during pretraining. Converting an existing MHA or GQA model to MLA needs extra fine-tuning work (see lesson 7).

**Quiz:** In DeepSeek-V3, which tensors does an MLA layer write to the KV cache for each new token?
A. The per-head keys $k^C$ and values $v^C$
B. The query latent $c^Q$ and the key latent $c^{KV}$
C. The layer input $h_t$, since everything can be recomputed from it
D. The key-value latent $c^{KV}$ and the shared RoPE key $k^R$

*Answer:* D. The key-value latent $c^{KV}$ and the shared RoPE key $k^R$. Only $c^{KV}$ (512) and $k^R$ (64) are cached. Queries are never cached. Caching $h_t$ (7168 wide) would be larger and would force recomputing projections for every past token.

**Quiz:** A team doubles $n_h$ from 128 to 256 in an MLA model, keeping $d_c = 512$, $d_h^R = 64$ and the layer count fixed. What happens to the KV cache per token?
A. It doubles, like it would in MHA
B. It stays the same: the cache holds the latent and shared RoPE key, whose sizes do not depend on $n_h$
C. It halves, because each head gets a smaller share
D. It grows by 64 elements per layer for each new head

*Answer:* B. It stays the same: the cache holds the latent and shared RoPE key, whose sizes do not depend on $n_h$. MLA cache is $(d_c + d_h^R)\, l$. The number of heads only changes the size of the up-projection weights $W^{UK}$ and $W^{UV}$, not what is stored per token.

## Lesson 3: Absorbing the up-projections: attend in latent space

Caching only the latent raises an obvious worry. To compute attention you need each head's keys and values, so a naive decoder would rebuild $k^C_j = W^{UK} c_j$ and $v^C_j = W^{UV} c_j$ for every cached token $j$ at every step.

That is expensive. With DeepSeek-V3's shapes and 4,096 cached tokens, each of the 4,096 tokens in each of the 128 heads needs a 128-by-512 matrix times its 512-wide latent for the key, and another for the value: 256 rows of 512 multiply-adds per token per head. Rebuilding keys and values costs $4096 \times 128 \times 256 \times 512 \approx 68.7$ billion multiply-adds per layer per generated token. The attention itself would only be about 168 million: each head dots its query with 4,096 keys of 192 numbers (128 content numbers plus the 64-wide position part from lesson 2) and mixes 4,096 values of 128, which is 192 + 128 = 320 multiply-adds per token per head, and $4096 \times 128 \times 320$ is about 168 million.

The fix uses associativity of matrix products. For head $i$, the score between query $q_{t,i}$ and past token $j$ is a dot product, and the up-projection can move to the query side:

$$
q_{t,i}^{\top} k^C_{j,i} = q_{t,i}^{\top}\left(W^{UK}_i c_j\right) = \left(W^{UK\top}_i q_{t,i}\right)^{\top} c_j
$$
*In words: the query dotted with the rebuilt key equals the query times W_UK times the latent, and regrouping gives W_UK transposed times the query, dotted with the latent. Compute that absorbed query once per head per step, then dot it with each cached latent. No key is ever materialized.*

$$
o_{t,i} = \sum_j a_{t,j,i}\, W^{UV}_i c_j = W^{UV}_i \Big(\sum_j a_{t,j,i}\, c_j\Big)
$$
*In words: head i's output is the sum over past tokens of attention weight a times W_UV times the latent, which equals W_UV times the weighted sum of latents. So mix the latents with the weights first, then up-project once. The next formula pushes W_UV further, into the output projection W_O.*

$$
y_t = W^{O}\,[\,o_{t,1}; \dots; o_{t,n_h}\,] = \sum_{i=1}^{n_h} W^{O}_i\, o_{t,i} = \sum_{i=1}^{n_h} \big(W^{O}_i W^{UV}_i\big) \sum_j a_{t,j,i}\, c_j
$$
*In words: W_O times the stacked head outputs is a sum over heads of W_O's column slice for head i (d by d_h) times that head's output. Substituting the formula above, W_O,i W_UV,i is one fixed d by d_c matrix per head, so it can be multiplied out once when the weights are loaded.*

Folding removes the last per-head up-projection from the decode step, but it is a trade, not a free win. Each folded matrix is $d \times d_c$, and $d_c = 512$ is wider than $d_h = 128$. With DeepSeek-V3's shapes the 128 folded matrices hold $128 \times 7168 \times 512 \approx 469.8$ million weights, against about 125.8 million for $W^{UV}$ (8.4 million) and $W^O$ (117.4 million) kept separate, and every decoded token pays that many multiply-adds too. DeepSeek's reference code and vLLM keep the two steps separate: mix the latents, apply $W^{UV}$ per head, then $W^O$ (the last two lines of the code below). Lesson 5 builds a small layer that does fold them, where the matrices are tiny.

**Animation: Naive vs absorbed scores for toy head 2**
1. The cache holds three 2-wide latents from lesson 2. Head 2 has its own $W^{UK}$ and $W^{UV}$, and the new query is (1, 0.5).
2. Naive path: rebuild a key for every cached token. Cost grows with cache length times the size of $W^{UK}$.
3. Naive scores are dot products of q with each rebuilt key.
4. Absorbed path: multiply the query by the transposed up-projection once, giving a query that lives in latent space.
5. Dot the latent-space query with the cached latents directly. The scores are identical to the naive ones.
6. Softmax with scale $1/\sqrt{2}$ (here $d_h = 2$). Token 1 gets the most weight.
7. Mix the latents with the weights, then up-project once. The result (2.3779, 0.8456) matches the naive weighted sum of rebuilt values exactly.

**Predict:** After absorption, each head's score is a dot product over the 512-wide latent (plus the 64-wide RoPE part) instead of a 192-wide key. Does decoding one token now do more or less arithmetic than the naive rebuild-then-attend path?

*Answer:* **Less overall, though more per score.** Each score now costs 576 multiply-adds instead of 192, so the attention core itself grows from about 168 million to about 570 million multiply-adds per layer at 4,096 cached tokens. But the 68.7 billion multiply-adds of rebuilding keys and values disappear, replaced by two small per-step projections of about 8.4 million each. Total: about 587 million vs about 68.9 billion, roughly 117x less.

Simplified: counts only the attention part of one layer for one new token with DeepSeek-V3 shapes.

Now look at what the absorbed computation reads. All 128 heads score against the **same** cached vectors $[c_j; k^R_j]$ (576 wide) and mix the **same** $c_j$ as values (512 wide). That is structurally multi-query attention: many query heads, one shared key and value stream. vLLM (a widely used open-source LLM serving engine) says it plainly in its MLA code: the decode path "simulates" multi-head attention while the compute is like MQA, with key head dimension $d_c + d_h^R$ and value head dimension $d_c$. DeepSeek's write-up for FlashMLA, their open-source GPU kernel for MLA decoding, notes the same thing: in MLA, K and V are the same data.

So MLA gets MQA-like memory traffic during decoding while each head still sees different keys and values, because each head looks at the latent through its own absorbed query.

```
# DeepSeek-V3 inference/model.py, attn_impl == "absorb" (lightly trimmed)
wkv_b = wkv_b.view(n_local_heads, -1, kv_lora_rank)          # per-head [W_UK; W_UV]
q_nope = torch.einsum("bshd,hdc->bshc", q_nope, wkv_b[:, :qk_nope_head_dim])  # absorb W_UK
kv_cache[:bsz, start_pos:end_pos] = kv_norm(kv)                # cache the latent
pe_cache[:bsz, start_pos:end_pos] = k_pe.squeeze(2)            # cache the shared RoPE key
scores = (torch.einsum("bshc,btc->bsht", q_nope, kv_cache[:bsz, :end_pos]) +
          torch.einsum("bshr,btr->bsht", q_pe, pe_cache[:bsz, :end_pos])) * softmax_scale
scores = scores.softmax(dim=-1, dtype=torch.float32)
x = torch.einsum("bsht,btc->bshc", scores, kv_cache[:bsz, :end_pos])  # mix latents
x = torch.einsum("bshc,hdc->bshd", x, wkv_b[:, -v_head_dim:])          # then W_UV
x = wo(x.flatten(2))
```
*The reference decoder caches kv_cache (512 per token) and pe_cache (64, pe for position embedding); nope means no position embedding. einsum (Einstein summation) multiplies tensors and sums over the index letters missing from the output. Naive mode caches full per-head k (192) and v (128).*

> **key:** Absorption is just regrouping a product of matrices: $q^{\top}(W c) = (W^{\top} q)^{\top} c$. It turns MLA decoding into MQA-shaped work over the latent cache, so no per-head key or value is ever stored or rebuilt.

**Quiz:** In the toy, the absorbed query for head 2 is (1.5, 0.5). What is head 2's raw score against token 3, whose latent is $c_3 = (1, 0.5)$?
A. 1.25
B. 1.75
C. 2.5
D. 0.75

*Answer:* B. 1.75. $1.5 \times 1 + 0.5 \times 0.5 = 1.75$, the same as $q \cdot k_3$ with the rebuilt key $k_3 = (1.5, 0.5)$: $1 \times 1.5 + 0.5 \times 0.5 = 1.75$.

**Quiz:** Which property of matrix multiplication makes absorbing $W^{UK}$ into the query legal?
A. Commutativity: $AB = BA$
B. Associativity: $(AB)C = A(BC)$, so the up-projection can be grouped with the query instead of the latent
C. Distributivity over the softmax
D. Invertibility of $W^{UK}$

*Answer:* B. Associativity: $(AB)C = A(BC)$, so the up-projection can be grouped with the query instead of the latent. Only regrouping is needed. Matrix products are not commutative in general, and $W^{UK}$ is not square (it maps 512 numbers to 128 heads of 128), so it is not invertible. Lesson 4 shows how RoPE breaks this regrouping.

## Lesson 4: Decoupled RoPE: why position breaks absorption

DeepSeek models use **RoPE** (rotary position embedding, Su et al.). RoPE splits a query or key into pairs of dimensions and rotates each pair by an angle proportional to the token's position. Write $R_m$ for the rotation at position $m$. A rotation's transpose is its inverse, the rotation by the opposite angle, so $R_t^{\top} = R_{-t}$, and two rotations of the same pair add their angles, so $R_{-t} R_j = R_{j-t}$. That is why the score between a rotated query and a rotated key depends only on the relative offset:

$$
(R_t\, q)^{\top}(R_j\, k) = q^{\top} R_t^{\top} R_j\, k = q^{\top} R_{j-t}\, k
$$
*In words: rotating the query by its position t and the key by its position j gives the same score as rotating only the key by j minus t. Only the offset between the two tokens matters.*

**Animation: RoPE scores depend only on the offset**
1. One 2-dimensional pair, $q = k = (1, 0)$, angle 0.5 radians per position, causal mask. Each score is $\cos(0.5\,(t - j))$.
2. Every cell at offset 1 scores 0.88, wherever the pair sits in the sequence. Position enters only through $t - j$.
3. Offset 3 scores 0.07 and offset 4 scores -0.42. The rotation between query and key changes with the offset, which is the problem for MLA.

Now apply RoPE to MLA's keys the obvious way, rotating $k^C_j = W^{UK} c_j$. The score for head $i$ becomes:

$$
\left(R_t\, q^C_{t,i}\right)^{\top} R_j W^{UK}_i c_j = q^{C\top}_{t,i}\; R_{j-t}\, W^{UK}_i\; c_j
$$
*The rotation sits between the query and W_UK, and it is different for every cached position j. There is no single matrix to fold into the query.*

The DeepSeek-V2 paper puts it this way: a RoPE matrix tied to the current token would lie between $W^Q$ (the matrix that produces the query) and $W^{UK}$, and matrix multiplication is not commutative, so $W^{UK}$ can no longer be absorbed. Decoding would have to recompute the rotated keys of all prefix tokens at every step, which is exactly the cost lesson 3 removed.

The fix, **decoupled RoPE**, splits each head's query and key into two parts. The *content* part ($q^C$, $k^C$, 128 dims per head) gets no rotation, so absorption still works. A separate *position* part carries RoPE: a per-head query $q^R_{t,i}$ and one key $k^R_t$ **shared by all heads**, each $d_h^R = 64$ wide.

$$
q_{t,i} = [\,q^C_{t,i};\ q^R_{t,i}\,],\quad k_{t,i} = [\,k^C_{t,i};\ k^R_t\,],\quad k^R_t = \mathrm{RoPE}(W^{KR} h_t)
$$
*Eqs. 14 to 17 of DeepSeek-V2, in words: each head's query and key are its content part with a position part appended, and the shared position key is RoPE applied to W_KR times the layer input.*

A dot product of two joined vectors is the sum of the dot products of their parts, so each score is the content score plus the position score, scaled by $1/\sqrt{d_h + d_h^R} = 1/\sqrt{192}$: the usual one over the square root of the key width, which is now 128 + 64 = 192. The shared $k^R_t$ must be cached, because it depends on position and cannot be rebuilt from the latent. That is where the cache formula $(d_c + d_h^R)\, l$ comes from: 512 + 64 = 576 elements per token per layer. In the absorbed decoder, the content score uses the latent-space query against $c_j$ and the position score uses $q^R_{t,i}$ against the cached $k^R_j$, the two einsum products you saw in lesson 3's code.

One more consequence shows up in long context. DeepSeek-V2 extended its context from 4K to 128K tokens with YaRN ("Yet another RoPE extensioN"), which does two things: it slows down RoPE's low-frequency rotations so positions beyond the trained length stay in a familiar range, and it applies an attention temperature, a factor on the softmax scale (the optional Long context course covers both, lesson 3). The paper says YaRN was applied to the decoupled shared key, since that is where RoPE lives. In the released code the rescaled rotation table is used for both RoPE parts, $q^R$ and $k^R$, and the 128-wide content parts are untouched.

For the temperature, DeepSeek-V2 sets its length scaling factor to $\sqrt{t} = 0.0707 \ln s + 1$ with scale $s = 40$, where $t$ is the factor applied to the softmax scale, not a token position. DeepSeek-V3's inference code multiplies the softmax scale by $m^2$, where $m = 0.1 \ln 40 + 1 \approx 1.369$ (V2's config sets `mscale` 0.707, V3's 1.0, hence 0.0707 vs 0.1), whenever the configured maximum length exceeds the original 4,096. The scale becomes about $1.874/\sqrt{192}$, a detail a reimplementation must copy.

**Animation: Cache per token per layer under different RoPE choices**
1. Latent alone (512) is smallest but has no position information in the keys.
2. MLA's choice: one shared 64-wide RoPE key adds only 64 elements, for 576 total.
3. If each of the 128 heads had its own 64-wide RoPE key, the cache would be $512 + 128 \times 64 = 8704$, 15.1x larger. Sharing $k^R$ across heads is what keeps MLA small.
4. For scale, plain MHA with 128 heads of 128 caches 32,768.

> **tip:** Read the config: in DeepSeek-V3's `config.json`, `kv_lora_rank` is $d_c$ = 512, `qk_rope_head_dim` is $d_h^R$ = 64, `qk_nope_head_dim` is the content part of each head (128) and `v_head_dim` is 128. The query latent `q_lora_rank` is 1536. "LoRA" (low-rank adaptation) in these names just signals a low-rank bottleneck, and "nope" means no position embedding.

**Quiz:** A colleague's absorbed MLA decoder applies RoPE at position t to the full 512-wide absorbed query, then dots it with the cached latents. What goes wrong?
A. Nothing, RoPE commutes with the latent projection
B. It only fails for contexts longer than 4K
C. The rotation now acts in latent space, which does not equal rotating each head's keys; position information is wrong and the scores no longer match the trained model
D. The cache size doubles

*Answer:* C. The rotation now acts in latent space, which does not equal rotating each head's keys; position information is wrong and the scores no longer match the trained model. RoPE in MLA must only touch the decoupled 64-wide parts. The content part was trained without rotation, and a rotation applied in the 512-wide latent space is not the per-head offset rotation $R_{j-t}$ of the key, so the scores no longer match the trained model. Lesson 5 runs this exact bug.

**Quiz:** Why is the decoupled RoPE key $k^R_t$ shared across all heads, while the RoPE query $q^R_{t,i}$ is per head?
A. Keys must be cached and queries do not; sharing the key keeps the cache at $d_c + d_h^R$ instead of $d_c + n_h d_h^R$
B. Because RoPE only works with a single head
C. To save FLOPs on the query side
D. Because the latent already contains position

*Answer:* A. Keys must be cached and queries do not; sharing the key keeps the cache at $d_c + d_h^R$ instead of $d_c + n_h d_h^R$. Queries are computed for the current token only and discarded, so per-head queries cost no cache. A per-head key would add $n_h d_h^R = 8192$ elements per token per layer in DeepSeek-V3.

## Lesson 5: Build an MLA layer and prove the two forms agree

You have now seen every piece of MLA: the latent, absorption and decoupled RoPE. Implementations still go wrong in a handful of places: where the norm sits, which part gets RoPE, the softmax scale, and how $W^{UV}$ reaches the output. The surest check is to build one layer two ways and compare them.

This lesson builds a scaled-down DeepSeek-V3 layer in PyTorch, small enough for a laptop CPU: hidden size $d = 256$, $n_h = 4$ heads, content and value head size $d_h = d_v = 32$, latent $d_c = 64$, RoPE part $d_h^R = 16$, query latent 96 (V3 uses 7168, 128, 128, 512, 64 and 1536). The ratios are close to V3's: the RoPE part is half a head ($d_h^R = d_h / 2$), and the latent is $2 d_h$ wide here versus $4 d_h$ in V3.

**Animation: The toy MLA layer and the four places it goes wrong**
1. Plain form, used for training and prefill: one matrix (DeepSeek's `wkv_a`) maps x to 64 + 16 numbers, the latent and the RoPE key. The latent is expanded into every head's key and value.
2. Pitfall 1, the norm: RMSNorm acts on the 64-wide latent only, and the normalized latent is what gets cached. The RoPE key comes out of the same matrix but is not normalized.
3. Pitfall 2, RoPE: only q_R and k_R are rotated. The content parts q_C and k_C never are, which is what keeps absorption exact (lesson 4).
4. Pitfall 3, the scale: each score is a dot product over 32 + 16 = 48 numbers, so the softmax scale is 1/sqrt(48), not 1/sqrt(32). In V3 it is 1/sqrt(192).
5. Decode form: the cache holds only c_KV and k_R, 80 numbers per token. W_UK moves onto the query and W_UV is folded into W_O, so the per-head keys and values are never built.

Part 1 sets up the weights and the plain form. `Wkv_a` stacks $W^{DKV}$ and $W^{KR}$, and `Wkv_b` stores each head's $[W^{UK}; W^{UV}]$ as DeepSeek's `wkv_b` does. `rope` treats neighbouring pairs of numbers as complex numbers and multiplies them by $e^{i \cdot pos \cdot \theta}$, the interleaved layout DeepSeek's MLA uses. `prefill` rebuilds every head's keys and values, joins the shared RoPE key onto each head, and runs causal attention over all 16 tokens at once. `F.rms_norm` here has no learned gain, a simplification: a trained model also multiplies each dimension by a learned weight.

```
import torch, torch.nn.functional as F
torch.manual_seed(0)
d, H, dh, dr, dv, dc, dq, T = 256, 4, 32, 16, 32, 64, 96, 16
W = lambda o, i: torch.randn(o, i) / i ** 0.5
Wq_a, Wq_b = W(dq, d), W(H * (dh + dr), dq)  # query down, up
Wkv_a = W(dc + dr, d)               # [W_DKV; W_KR] stacked
Wkv_b = W(H * (dh + dv), dc).view(H, dh + dv, dc)  # [W_UK; W_UV]
Wo = W(d, H * dv)
scale = (dh + dr) ** -0.5           # 1/sqrt(48), not 1/sqrt(32)

def rope(x, pos):                   # rotate neighbouring pairs
    n = x.shape[-1]
    ang = torch.outer(pos.float(), 1e4 ** (-torch.arange(0, n, 2) / n))
    z = torch.view_as_complex(x.reshape(*x.shape[:-1], -1, 2))
    return torch.view_as_real(z * torch.polar(torch.ones_like(ang), ang)[:, None]).flatten(-2)

def project(x, pos):
    q = F.linear(F.rms_norm(F.linear(x, Wq_a), (dq,)), Wq_b).view(-1, H, dh + dr)
    q_c, q_r = q[..., :dh], rope(q[..., dh:], pos)
    kv = F.linear(x, Wkv_a)
    c = F.rms_norm(kv[:, :dc], (dc,))   # norm the latent only
    k_r = rope(kv[:, None, dc:], pos)   # one RoPE key for all heads
    return q_c, q_r, c, k_r

def prefill(x):                     # training / prefill form
    q_c, q_r, c, k_r = project(x, torch.arange(len(x)))
    kv = torch.einsum("hec,tc->the", Wkv_b, c)   # rebuild k, v
    k = torch.cat([kv[..., :dh], k_r.expand(-1, H, -1)], -1)
    q = torch.cat([q_c, q_r], -1)
    s = torch.einsum("shd,thd->hst", q, k) * scale
    s = s.masked_fill(torch.ones(len(x), len(x)).triu(1).bool(), -1e9)
    o = torch.einsum("hst,thd->shd", s.softmax(-1), kv[..., dh:])
    return F.linear(o.flatten(1), Wo)
```
*Part 1 of 3, runs as one script with parts 2 and 3. Weights are random: the test is that two ways of computing the layer agree, not what the layer has learned.*

Part 2 is the decoder. It caches only the normalized latent and the RoPE key per token, absorbs $W^{UK}$ into the query, and uses $W^{UV}$ folded into $W^O$ (lesson 3): `W_OV` holds one $256 \times 64$ matrix per head. In this toy that is 65,536 weights instead of 40,960 for the two kept separate, the same trade lesson 3 counted at full size. It then generates the 16 outputs one token at a time and compares them with `prefill`. The `bug=True` run applies RoPE to the 64-wide absorbed query, the mistake from lesson 4's quiz.

```
W_UK, W_UV = Wkv_b[:, :dh], Wkv_b[:, dh:]
# fold W_UV into W_O once, at load time: one d x dc matrix per head
W_OV = torch.einsum("ahv,hvc->hac", Wo.view(d, H, dv), W_UV)

def decode_step(x_t, t, cache_c, cache_r, bug=False):
    q_c, q_r, c, k_r = project(x_t, torch.tensor([t]))
    cache_c.append(c[0]); cache_r.append(k_r[0, 0])   # 64 + 16 numbers
    C, R = torch.stack(cache_c), torch.stack(cache_r)
    q_lat = torch.einsum("hd,hdc->hc", q_c[0], W_UK)  # absorb W_UK
    if bug:                          # RoPE on the 64-wide absorbed query
        q_lat = rope(q_lat.view(1, H, dc), torch.tensor([t]))[0]
    s = (q_lat @ C.T + q_r[0] @ R.T) * scale          # [H, t+1]
    mix = s.softmax(-1) @ C                           # mix latents [H, dc]
    return torch.einsum("hac,hc->a", W_OV, mix)

x = torch.randn(T, d)
ref = prefill(x)
for bug in (False, True):
    cc, cr = [], []
    out = torch.stack([decode_step(x[t:t+1], t, cc, cr, bug) for t in range(T)])
    err = (out - ref).abs().max().item()
    print("RoPE on latent query:" if bug else "absorbed decode:", f"max |diff| = {err:.2e}")
    if not bug: assert err < 1e-5
```
*Part 2 of 3: the absorbed decoder with a growing cache, checked against the plain form.*

**Predict:** The decoder sees one token at a time and never builds a key or value; the plain form does all 16 tokens in one masked matrix. Will they agree to within 1e-5? And how far off is the version that rotates the absorbed query?

*Answer:* Real output from the script:

```
absorbed decode: max |diff| = 1.43e-06
RoPE on latent query: max |diff| = 1.28e+00
```

The correct decoder matches to about $10^{-6}$, the rounding noise of 32-bit floats, so the assert passes. The buggy one is off by up to 1.28, while the outputs themselves average 0.49 in absolute value (largest 3.66): rotating in latent space is not the per-head rotation the keys need, so the result is simply a different function. No error is raised; only a comparison like this catches it.

Part 3 measures what absorption buys in this toy. Per token, BF16 storage is 160 bytes for the latent and RoPE key, against 640 bytes for caching rebuilt keys and values (4 heads of 48 + 32 numbers), a 4x cut. It then times one decode step against 4,096 cached tokens both ways: rebuilding every key and value from its latent, then attending, versus attending in latent space. Counted by hand, the rebuild path does 68.4 million multiply-adds and the absorbed path 2.38 million, 28.8x fewer.

```
import time
print("cache per token, BF16: latent + RoPE key =", (dc + dr) * 2,
      "bytes; rebuilt k and v =", H * (dh + dr + dv) * 2, "bytes")
torch.set_num_threads(1)
L = 4096                            # cached tokens
C, R = F.rms_norm(torch.randn(L, dc), (dc,)), torch.randn(L, dr)
q_c, q_r = torch.randn(H, dh), torch.randn(H, dr)

def rebuild():                      # rebuild every k, v, then attend
    kv = torch.einsum("hec,tc->the", Wkv_b, C)
    k = torch.cat([kv[..., :dh], R[:, None].expand(-1, H, -1)], -1)
    s = torch.einsum("hd,thd->ht", torch.cat([q_c, q_r], -1), k) * scale
    return torch.einsum("ht,thd->hd", s.softmax(-1), kv[..., dh:])

def absorbed():                     # attend in latent space
    q_lat = torch.einsum("hd,hdc->hc", q_c, W_UK)
    s = (q_lat @ C.T + q_r @ R.T) * scale
    return torch.einsum("hc,hvc->hv", s.softmax(-1) @ C, W_UV)

assert torch.allclose(rebuild(), absorbed(), atol=1e-5)
for f in (rebuild, absorbed):
    for _ in range(5): f()          # warm up
    ts = []
    for _ in range(50):
        t0 = time.perf_counter(); f(); ts.append(time.perf_counter() - t0)
    print(f"{f.__name__:9s} median {sorted(ts)[25] * 1e6:7.0f} us")
```
*Part 3 of 3: cache bytes and a CPU timing of one decode step at 4,096 cached tokens. One thread, median of 50 runs.*

**Animation: One decode step at 4,096 cached tokens (toy layer, CPU)**
1. Multiply-adds in millions, counted from the shapes: 68.4 vs 2.38. Rebuilding costs 4,096 tokens times 4 heads times a 64-by-64 up-projection.
2. Measured median time in microseconds on a CPU, one thread, PyTorch 2.15: 354 vs 62, 5.7x. Less than the 28.8x arithmetic gap, because at this size fixed per-operation overhead is a large share of the absorbed path.

Real output of part 3 (times vary by machine and run):

```
cache per token, BF16: latent + RoPE key = 160 bytes; rebuilt k and v = 640 bytes
rebuild   median     354 us
absorbed  median      62 us
```

The timings above are CPU-only. For scale, DeepSeek's FlashMLA README (as of mid-2026, before Hopper support was dropped) reported its dense MLA decode kernel reaching up to 3000 GB/s when memory-bound and 660 TFLOPS when compute-bound on an H800 SXM5 (an NVIDIA Hopper data-center GPU in its SXM5 server-module form), which are the two limits lesson 6 compares.

> **warn:** Checklist when porting MLA: normalize the latent only, and cache the normalized latent; rotate only $q^R$ and $k^R$, with the same pair layout as the checkpoint (interleaved here); scale scores by $1/\sqrt{d_h + d_h^R}$, times the YaRN factor for long-context checkpoints; and compare against the plain form before trusting any speedup.

> **key:** Absorption is exact algebra, so a correct absorbed decoder matches the plain form to floating-point noise. Any larger gap is a bug, and the usual suspects are the norm, the RoPE split and the scale.

**Quiz:** A port of DeepSeek-V3 uses softmax scale $1/\sqrt{128}$ (the content head size) instead of $1/\sqrt{192}$. What happens?
A. The model crashes with a shape mismatch
B. Nothing: softmax is unaffected by a constant factor on the scores
C. Only the RoPE part of the score is affected
D. Every score is about 1.22x too large, so attention is sharper than the model was trained with; outputs drift with no error raised

*Answer:* D. Every score is about 1.22x too large, so attention is sharper than the model was trained with; outputs drift with no error raised. $\sqrt{192/128} \approx 1.22$. Softmax is unchanged by adding a constant to the scores, not by multiplying them, so a wrong scale silently changes every attention distribution. The shapes are all still valid.

**Quiz:** A decoder caches the latent before RMSNorm and applies the norm when reading it back. The plain form normalizes before up-projecting. Do the two still agree?
A. Yes: RMSNorm acts on each token's latent alone, so normalizing at write time or at read time gives the same vectors; it only costs repeated work on every read
B. No: RMSNorm mixes information across tokens
C. No: the norm must come after absorption
D. Yes, but only if the RoPE key is normalized too

*Answer:* A. Yes: RMSNorm acts on each token's latent alone, so normalizing at write time or at read time gives the same vectors; it only costs repeated work on every read. RMSNorm is per token, so both orders give identical vectors; DeepSeek's code normalizes once on write because every later step reads it. What does break the match is normalizing the 64-wide RoPE key (the plain form never does) or skipping the norm on one side.

## Lesson 6: MLA in production: kernels, prefill, parallelism, FP8 cache

What did MLA buy in practice? DeepSeek-V2 Appendix D.2 trained matched MoE (mixture of experts) models with MHA and with MLA. In an MoE model each layer's feed-forward part is split into many expert networks and a learned router sends each token to only a few of them, so only a fraction of the total parameters runs per token. The small pair (about 16B total parameters, 1.33T tokens) cached 110.6K vs 15.6K elements per token. The large pair (about 250B total, 420B tokens) cached 860.2K vs 34.6K, about 4%. On the four hard benchmarks reported, MLA scored higher than MHA in 7 of 8 comparisons, for example MMLU 59.0 vs 57.5 at the large scale.

**Animation: DeepSeek-V2 Table 9: MHA vs MLA at two scales**
1. KV cache per token, thousands of elements. Small: 110.6K vs 15.6K, about 14%. Large: 860.2K vs 34.6K, about 4%. Dividing the MLA numbers by 576 suggests about 27 and 60 layers.
2. MMLU (5-shot: five solved example questions in the prompt) for the same models: 48.7 vs 50.0 and 57.5 vs 59.0. The smaller cache did not cost quality in these runs.

> **warn:** Do not credit MLA with every DeepSeek-V2 headline. Against DeepSeek 67B, V2 reports a 93.3% smaller KV cache and 5.76x maximum generation throughput (over 50K tokens per second on one node of eight H800s, NVIDIA data-center GPUs), but the deployed system also used FP8 weights, KV cache quantization to about 6 bits per element, and a sparse MoE. The 42.5% training cost saving comes from MoE, not MLA.

**Decode kernels.** Lesson 3 showed absorbed MLA is MQA-shaped: every query head reads the same cached rows. DeepSeek's FlashMLA write-up (April 2025) estimates the ratio of FLOPs to bytes read for decode attention as about $h_q s_q (d_k + d_v)/d_k$, where $h_q$ is the number of query heads, $s_q$ the query tokens per request (1 unless speculative decoding, where a cheap draft proposes several tokens and the model checks them in one pass), $d_k = 576$ and $d_v = 512$. With all 128 heads on one GPU this lands near the GPU's ridge point (peak FLOPs per second divided by memory bandwidth, the intensity where compute time and memory time are equal), so they optimized the kernel as compute-bound, unusual for decode attention.

Where the formula comes from: for each cached token, every one of the $h_q s_q$ query rows does $d_k$ multiply-adds for its score and $d_v$ for mixing the value, and counting each multiply and each add as one FLOP doubles that, to twice $d_k + d_v$ FLOPs. The cached row is read once and shared by all of them: $d_k$ elements, or $2 d_k$ bytes in BF16. Dividing the two gives the ratio, and the more query rows share each byte, the higher it climbs.

Contrast plain MHA: each head reads its own key and value rows for a cached token, $2 d_h$ elements or $4 d_h$ bytes, and uses them for $2 s_q (d_h + d_h) = 4 d_h s_q$ FLOPs, so its intensity is $s_q$ no matter how many heads there are. GQA with $g$ query heads per KV head reaches $g s_q$. (The optional Roofline model course, outside this course's prerequisites, covers the roofline in depth.)

$$
\text{intensity} \approx \frac{2\, h_q s_q s_k (d_k + d_v)}{2\, s_k d_k} = h_q s_q \cdot \frac{576 + 512}{576} \approx 1.89\, h_q s_q
$$
*In words: FLOPs per cached token, 2 h_q s_q (d_k + d_v), over bytes per cached token, 2 d_k in BF16, which is about 1.89 times the number of query rows. Plain MHA reads separate K and V per head, so its intensity stays near s_q.*

**Animation: Decode attention: FLOPs per byte vs heads sharing the cache**
1. Ridge 258 FLOPs per byte: FlashMLA's figure of about 865 TFLOPS (throttled H800) over 3.35 TB/s. Below the ridge a kernel is memory-bound; above it, compute-bound.
2. Absorbed MLA grows with the number of heads sharing the latent rows. At 128 heads it reaches about 242, just under the 258 ridge; FlashMLA rounds the ratio to 2 h_q s_q = 256 and treats it as compute-bound. Simplified: ignores query and output bytes.
3. Split the 128 heads 8 ways with tensor parallelism, which gives each GPU a slice of every layer: each GPU sees 16 heads, about 30 FLOPs per byte, deep in memory-bound territory, and must still read the whole latent cache.

**Prefill uses the other form.** Absorption trades fewer bytes for more FLOPs per score (576-wide instead of 192-wide). During prefill, many query tokens attend at once and compute is the bottleneck, so vLLM's MLA implementation uses a "compute friendly" path for prefill: it up-projects the latents into ordinary per-head keys and values and runs standard multi-head attention. For decode it uses the "data-movement friendly" absorbed MQA path. For long contexts, prefill up-projects the cached context in chunks so the temporary keys and values fit in a fixed workspace. DeepSeek's V3.2 paper (Appendix A) says the same of DeepSeek-V3.1-Terminus (the last version of DeepSeek-V3.1, which V3.2 continues training from): the MHA mode of MLA for training and prefill, the MQA mode for decoding.

Count it for one DeepSeek-V3 layer, all 128 heads, a 4,096-token prompt ($s_q = s_k = 4096$), with no mask for now and 2 FLOPs per multiply-add.

- **Absorbed:** absorb every query and up-project every output (137.4 GFLOP), 576-wide scores (2,474 GFLOP), 512-wide value mixing (2,199 GFLOP). Total 4,810 GFLOP.
- **MHA form:** up-project the 4,096 latents into keys and values once (137.4 GFLOP), 192-wide scores (825 GFLOP), 128-wide mixing (550 GFLOP). Total 1,512 GFLOP.

The absorbed form does 3.2x more arithmetic. A causal mask roughly halves the score and mixing terms in both, giving 2,474 vs 825 GFLOP, 3.0x. For a single decode token against the same 4,096 cached tokens the picture flips: 1.17 GFLOP absorbed vs 137.8 GFLOP to rebuild keys and values (lesson 3's count). So where is the crossover?

$$
\underbrace{s_q (d_h d_c + d_c d_v) + s_q s_k (2 d_c + d_h^R)}_{\text{absorbed}} = \underbrace{s_k d_c (d_h + d_v) + s_q s_k (d_h + d_h^R + d_v)}_{\text{MHA form}} \;\Rightarrow\; s_q = \frac{131072\, s_k}{131072 + 768\, s_k}
$$
*Multiply-adds per head with V3 shapes (d_h = d_v = 128, d_c = 512, d_h^R = 64). The absorbed form wins below the crossover: about 164 query tokens at s_k = 4,096, rising toward 171 as the context grows. Simplified: counts FLOPs only, no memory traffic.*

**Animation: Prefill vs decode: FLOPs per layer for both MLA forms (V3 shapes)**
1. Decode, s_q = 1 at the left edge: 1.17 GFLOP absorbed vs 137.8 GFLOP for the MHA form, which must rebuild 4,096 keys and values before it can score anything.
2. The lines cross near 164 query tokens. Below it the absorbed form wins on arithmetic as well as on bytes; above it, rebuilding keys once and running 192-wide attention is cheaper.
3. Full prefill at the right edge, s_q = 4,096: 4,810 vs 1,512 GFLOP, so prefill uses the MHA form. Simplified: no causal mask; with one, both curves drop and the ratio is 3.0x.
4. Attend over 32,768 tokens instead: both lines rise, but the crossover barely moves, approaching 131072 / 768, about 171 query tokens. The choice depends on query tokens per request far more than on context length.

**Tensor parallelism duplicates the cache.** In GQA, splitting KV heads across GPUs also splits the cache. MLA has effectively one KV head, so splitting the 128 query heads across GPUs gives every GPU a full copy of the latent cache. vLLM's docs state that DeepSeek-R1 (DeepSeek's reasoning model, built on the V3 architecture) with MLA on a single node at tensor parallel size 8 duplicates the KV cache 8x, and offer decode context parallelism (sharding the cache along the token dimension) to remove it. DeepSeek's own FlashMLA write-up says their decoding instances do not use tensor parallelism for attention, so each GPU keeps all 128 heads.

**Cache precision.** Lesson 1 counted elements; bytes depend on the number format. In BF16 a latent row is $576 \times 2 = 1{,}152$ bytes per token per layer. FlashMLA's "FP8 with scale" cache format for DeepSeek-V3.2 (in the README until September 2026) stores the same row in 656 bytes:

- 512 bytes: the 512 latent values in FP8 E4M3 (1 sign bit, 4 exponent bits, 3 mantissa bits).
- 16 bytes: 4 FP32 scale factors, the first for latent values 0 to 127, the next for 128 to 255, and so on.
- 128 bytes: the 64 RoPE values, kept in BF16; the README says this part "is not quantized for accuracy".

That is 43% smaller: 40,016 instead of 70,272 bytes per token over 61 layers, or 5.2 instead of 9.2 GB for one 128K-token sequence. The kernel converts back to BF16 and computes in BF16. In FlashMLA this FP8 cache is supported only together with sparse attention; the dense decode kernel reads BF16 or FP16 caches. Later README versions add formats for DeepSeek-V4 and V4.1 (2026); V4.1 quantizes the RoPE part too (528 bytes per token), so a BF16 RoPE part is V3.2's choice, not a rule.

**Animation: One token's cache row for one layer, in bytes**
1. BF16: the 512 latent values in four slices of 128 (256 bytes each), then the 64-wide RoPE part (128 bytes). 1,152 bytes.
2. FP8: each slice of 128 latent values shrinks to 128 bytes. The RoPE part stays BF16. 656 bytes in all.
3. The 16 bytes are four FP32 scales, one per 128-value slice: each slice is scaled into FP8's range on its own, so one outlier only coarsens its own slice.

> **tip:** One scale per 128-value tile is the same fine-grained scaling idea DeepSeek-V3 uses for FP8 training; the optional FP8 and FP4 training course (lesson 3) explains why small tiles keep outliers from wrecking precision. For the general menu of cache quantization (KIVI, FP8 in vLLM), see the optional KV cache compression course. Neither is a prerequisite.

**Adoption.** DeepSeek-V3 kept V2's MLA dimensions (512, 1536, 64, 128 heads), and other open models ship the same layout; Moonshot AI's open-weight Kimi K2 config, for instance, uses `kv_lora_rank` 512 with 64 heads. Models already trained with MHA or GQA can also be converted to MLA after the fact; lesson 7 covers how, and why it is worth doing.

**Later work builds on the same cache layout.** DeepSeek-V3.2 adds DeepSeek Sparse Attention (DSA): a small "lightning indexer" scores the cached tokens, and each query token then attends to only 2,048 of them. The paper implements DSA on the MQA mode of MLA, so that every latent row loaded is shared by all query heads, and FlashMLA's sparse kernels take a list of token indices and read the same 576-wide rows; the sparse decode kernel reads them in the 656-byte FP8 format above. Sparse attention cuts how many rows each query reads; MLA cuts how big each row is; the two stack. The indexer itself is taught in lesson 5 of the optional Native sparse attention course.

> **key:** MLA moves the cost of attention from memory to compute: one 576-wide row per token per layer, read by every head. That is a big win for decode, where memory traffic dominates, as long as you keep many heads on the GPU that holds the cache and use the non-absorbed form when compute dominates.

**Quiz:** You serve an MLA model on 8 GPUs and KV cache memory is the limit on batch size. Moving attention from 8-way tensor parallelism to 8-way data parallelism (each GPU holds all heads, different requests) mainly helps because:
A. Data parallelism makes the latent smaller
B. Under tensor parallelism each GPU keeps a full copy of every request's latent cache, so 8 GPUs hold 8 copies; under data parallelism each request's cache lives on one GPU
C. Tensor parallelism cannot run MLA at all
D. Data parallelism removes the need for the RoPE key

*Answer:* B. Under tensor parallelism each GPU keeps a full copy of every request's latent cache, so 8 GPUs hold 8 copies; under data parallelism each request's cache lives on one GPU. The latent is shared by all heads, so splitting heads does not split the cache. vLLM documents this 8x duplication for DeepSeek-R1 at TP 8 and offers decode context parallelism as another way to avoid it.

**Quiz:** For a long prompt's prefill, why does vLLM up-project the latents into full keys and values instead of using the absorbed path?
A. The absorbed path gives different numerical results
B. Prefill does not use a KV cache
C. Prefill is compute-bound, and the absorbed path does more FLOPs per score (576-wide vs 192-wide dot products), while its memory savings matter little there
D. RoPE cannot be applied during prefill

*Answer:* C. Prefill is compute-bound, and the absorbed path does more FLOPs per score (576-wide vs 192-wide dot products), while its memory savings matter little there. Both paths compute the same function. The absorbed form wins when reading the cache dominates (decode); the plain multi-head form wins when arithmetic dominates (prefill).

**Quiz:** A blog says MLA alone cut DeepSeek-V2's KV cache by 93.3% vs MHA. What is wrong with that claim?
A. 93.3% is measured against DeepSeek 67B (a GQA model) for the deployed system, which also quantizes the cache; MLA vs MHA in matched models was 14% to 4% of the MHA cache
B. Nothing, that is exactly what the paper measured
C. MLA increases the KV cache
D. 93.3% refers to training cost

*Answer:* A. 93.3% is measured against DeepSeek 67B (a GQA model) for the deployed system, which also quantizes the cache; MLA vs MHA in matched models was 14% to 4% of the MHA cache. The abstract compares V2 to DeepSeek 67B. The matched MHA vs MLA comparison is Table 9: 15.6K vs 110.6K and 34.6K vs 860.2K elements per token.

**Quiz:** Speculative decoding checks 8 drafted tokens per request in one pass against a 4,096-token context on a V3-shaped model. By FLOP count, which MLA form should that pass use?
A. The MHA form, because more than one query token makes it prefill
B. Either: the two forms do the same FLOPs
C. The absorbed form: 8 query tokens is far below the crossover of about 164, and it also reads the fewest bytes
D. The MHA form, because RoPE needs per-head keys

*Answer:* C. The absorbed form: 8 query tokens is far below the crossover of about 164, and it also reads the fewest bytes. With $s_q = 8$, $s_k = 4096$ the absorbed form costs about 9.4 GFLOP per layer against about 140 GFLOP for rebuilding keys and values. The switch to the MHA form only pays at roughly 164 or more query tokens per request.

**Quiz:** FlashMLA's FP8 cache for DeepSeek-V3.2 quantizes the 512 latent values but keeps the 64 RoPE values in BF16. Which statement is right?
A. The RoPE part must be BF16 because FP8 cannot represent rotations
B. The README gives accuracy as the reason, and it costs little: 128 of the 656 bytes
C. The RoPE part is kept in BF16 because it is shared by all heads and so is never read
D. FP8 with scale stores the whole row, RoPE included, in E4M3

*Answer:* B. The README gives accuracy as the reason, and it costs little: 128 of the 656 bytes. The V3.2-era README states the RoPE part "is not quantized for accuracy". Rotation math works on any number format, and the RoPE key is read for every score. Keeping it in BF16 adds 64 bytes per row compared with quantizing it too.

## Lesson 7: Why MLA can beat GQA at equal cache, and converting models

Lesson 1 quoted DeepSeek's ablation: at 7B, GQA scored below MHA, and lesson 6 showed MLA matching or beating MHA in DeepSeek's runs. Is there a structural reason MLA should do at least as well as GQA when both cache the same number of elements? Meng et al. give one in the TransMLA paper (2025): with the same KV cache size and the same number of query heads, **any GQA layer can be rewritten exactly as an MLA layer**, but not the other way round. The proof is short enough to run on a toy.

A GQA layer with input size 4, $h = 4$ query heads, $g = 2$ KV heads and $d_h = 2$. Heads 1 and 2 share KV head 1; heads 3 and 4 share KV head 2. Its cache holds $2 g d_h = 8$ numbers per token.

- $W^K$ has rows $(1,0,0,0)$, $(0,1,0,0)$, $(0,0,1,1)$, $(1,0,-1,0)$.
- $W^V$ has rows $(0,1,0,0)$, $(1,0,0,1)$, $(0,0,1,0)$, $(1,1,0,0)$.

For the token $x = (1, 2, 0, -1)$ the keys are $k_1 = (1, 2)$, $k_2 = (-1, 1)$ and the values $v_1 = (2, 0)$, $v_2 = (0, 3)$.

$$
c_t = W^{DKV} x_t,\quad W^{DKV} = \begin{bmatrix} W^K \\ W^V \end{bmatrix},\qquad W^{UK}_i = [\,0 \cdots I_{d_h} \cdots 0\,],\quad W^{UV}_i = [\,0 \cdots I_{d_h} \cdots 0\,]
$$
*In words: make the latent the stacked GQA keys and values (size 2 g d_h, the same cache). Each head's up-projections are selectors: W_UK for head i is an identity in the block of its group's key and zeros elsewhere, and W_UV likewise picks its group's value.*

**Animation: One token through GQA-as-MLA and a general MLA (toy)**
1. The latent is the GQA cache itself: k_1 = (1, 2), k_2 = (-1, 1), then v_1 = (2, 0), v_2 = (0, 3). Same 8 numbers per token as GQA.
2. Selector up-projections give heads 1 to 4 the keys (1, 2), (1, 2), (-1, 1), (-1, 1): exactly GQA, so this MLA layer computes the same attention. GQA is a special case of MLA.
3. A dense MLA up-projection reads the same 8 numbers but gives each head its own key. Head 2 takes (c1 + c3, c2 - c4) = (0, 1); head 4 takes (c4 + c5, c3 + c8) = (3, 2), mixing in what GQA used as values.
4. Score this token with the query (1, 1) for heads 1 and 2. GQA must give 3 and 3, since the heads share a key. The dense MLA gives 3 and 1. Its four heads hold four different keys; a GQA layer with an 8-number cache only ever has 2.

Why the reverse fails: a GQA layer with an 8-number cache has only 2 distinct keys, so heads in the same group always produce identical keys and values for every token. An MLA layer's up-projections are dense learned matrices, so all 4 heads can differ, and because the latent is joint, a key may use features GQA reserved for values. With more query heads than KV heads ($h > g$), MLA can express strictly more at the same cache.

Two cautions. This is a statement about what the layer *can* represent, not a guarantee that training finds something better; the evidence for that is DeepSeek's ablations. And TransMLA's ranking continues one step further: the absorbed MLA computation is itself MQA with a $2 g d_h$-wide shared head (lesson 3's MQA shape), so at equal cache the paper orders them by expressiveness, from least to most: GQA, then MLA, then that wide-head MQA.

> **warn:** The exact rewrite does not make a GQA model faster. The cache is the same size, and each head now works over the whole $2 g d_h$ latent, so compute goes up. The speedup only comes after the latent is compressed below $2 g d_h$, which changes the function and needs fine-tuning.

**Quiz:** A GQA layer like those in Meta's Llama models has 32 query heads, 8 KV heads and $d_h = 128$. What latent size rewrites it exactly as MLA, and what happens to its cache?
A. 128, and the cache shrinks 16x
B. 4,096, and the cache doubles
C. 1,024, and the cache halves
D. 2,048, and the cache stays the same size

*Answer:* D. 2,048, and the cache stays the same size. The latent is the stacked keys and values, $2 g d_h = 2 \times 8 \times 128 = 2048$, which is exactly what GQA already caches per token per layer. Saving memory needs a further compression step.

The obstacle to converting real checkpoints is RoPE. In the exact rewrite, GQA's rotation must be applied across the whole merged key latent, so $W^{UK}$ cannot be absorbed, the problem lesson 4 described. **TransMLA** (GQA to MLA) fixes this in steps:

1. Merge all KV heads into one latent (the exact rewrite above).
2. **RoRoPE**: run PCA on the keys from a small calibration set and rotate within each RoPE frequency pair across heads. Such a rotation leaves RoPE scores unchanged when applied alike to both numbers of a pair. It packs the positional signal into the first head's dimensions, which keep RoPE; the rest drop it. **FreqFold** treats neighbouring, similar frequencies as one to pack more in.
3. **Balanced KV**: rescale the non-RoPE keys and the values to equal norms, then compress them jointly with PCA.
4. Fine-tune.

Step 3 matters because the non-RoPE keys have a far larger norm than the values; joint PCA without rescaling picks directions that serve keys and loses value information. Reported on LLaMA-2-7B: a 68.75% cache cut with no training costs 1.65% averaged over 6 benchmarks; at a 93% cut, fine-tuning on 6B tokens recovers comparable scores, and vLLM runs up to 10.6x faster than the original at 8K context. The converted checkpoints follow DeepSeek's MLA format, so they run on the MLA paths already built into vLLM and SGLang (another open-source LLM serving engine).

**MHA2MLA** (Ji et al., 2025; the name reads "MHA to MLA") targets MHA and GQA models:

1. **Partial RoPE**: for each head, rank RoPE's frequency pairs by a 2-norm score built from the average sizes of the query and key parts in that pair. By the Cauchy-Schwarz inequality, $|q^{\top} k| \le \|q\|\,\|k\|$ for each pair, so small parts can only move scores a little. Keep RoPE on the top-ranked pairs, drop it on the rest.
2. **Joint SVD**: factor the stacked non-RoPE key and value weights with a truncated singular value decomposition (SVD: write the matrix as a sum of rank-one pieces, each weighted by a singular value, and keep only the largest), splitting each kept singular value between a down-projection and the key and value up-projections. That gives MLA's weights a pretrained starting point.
3. Fine-tune on 0.6% to 1% of the pretraining tokens.

On Llama2-7B it cuts the KV cache by 68.75% to 87.5% (87.5% costs 2.3% on LongBench, a long-document benchmark), and 92.19% with 4-bit cache quantization on top, for about a 1% drop.

**Animation: Two conversion recipes side by side**
1. Both recipes end at the same place: a model whose cache is a small latent plus a small RoPE key, so absorbed decoding and MLA kernels apply.
2. Step one, position: both must confine RoPE to a few dimensions. TransMLA rotates positional information into the first head; MHA2MLA keeps the pairs that matter most and drops the rest.
3. Step two, compression: both factor the non-RoPE keys and the values together. TransMLA balances their norms first; MHA2MLA uses a joint SVD of the weights.
4. Step three, repair: compression changes the function, so both fine-tune on a small slice of data.

**Animation: Reported KV cache left after conversion, Llama 2 7B (percent)**
1. MHA2MLA alone keeps 31.25% to 12.5% of the cache; adding 4-bit quantization leaves 7.81%. Figures from the paper's v2; the arXiv abstract still quotes v1's numbers.
2. TransMLA's strongest setting keeps about 7%. Quality numbers come from different benchmark sets and fine-tuning budgets, so compare each method with its own baseline, not with each other.

> **key:** At equal cache, GQA is MLA with selector up-projections, so MLA can only add expressiveness. Converting a trained model to MLA means confining RoPE to a small part, compressing the rest into a latent, and fine-tuning briefly.

**Quiz:** Why must a converted model handle RoPE before it can use absorbed decoding?
A. Absorption only works with 64-wide heads
B. RoPE makes the cache larger than GQA's
C. With RoPE on every key dimension, a position-dependent rotation sits between the query and $W^{UK}$, so $W^{UK}$ cannot be folded into the query
D. The fine-tuning data has no position information

*Answer:* C. With RoPE on every key dimension, a position-dependent rotation sits between the query and $W^{UK}$, so $W^{UK}$ cannot be folded into the query. This is lesson 4's problem again: $q^{\top} R_{j-t} W^{UK} c_j$ has a different rotation for every cached position. Confining RoPE to a small decoupled part leaves the rest absorbable.

**Quiz:** TransMLA rescales the non-RoPE keys and the values to equal norms before their joint PCA. What goes wrong without that step?
A. PCA fails to converge
B. The principal directions are dominated by the much larger keys, so value information is discarded and accuracy drops sharply
C. The latent becomes larger than the original cache
D. RoPE is applied twice

*Answer:* B. The principal directions are dominated by the much larger keys, so value information is discarded and accuracy drops sharply. PCA keeps the directions with the most variance. The paper found the non-RoPE keys' norm far exceeds the values', so unbalanced PCA spends the latent on keys; matching norms first restores the balance.

## Sources

- [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv 2405.04434)](https://arxiv.org/abs/2405.04434)
- [DeepSeek-V3 Technical Report (arXiv 2412.19437)](https://arxiv.org/abs/2412.19437)
- [DeepSeek-V3 reference inference code, MLA class (inference/model.py)](https://github.com/deepseek-ai/DeepSeek-V3/blob/main/inference/model.py)
- [DeepSeek-V3 config.json on Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V3/blob/main/config.json)
- [FlashMLA: A Deep-Dive Into the New Flash MLA Kernel (April 2025)](https://github.com/deepseek-ai/FlashMLA/blob/ba89a3466e9470ad08ab39738d4e7bb66989e1e7/docs/20250422-new-kernel-deep-dive.md)
- [vLLM MLA attention layer (compute-friendly vs data-movement-friendly paths)](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/layers/attention/mla_attention.py)
- [vLLM docs: Context Parallel Deployment (KV cache duplication with MLA)](https://docs.vllm.ai/en/latest/serving/context_parallel_deployment.html)
- [Shazeer, Fast Transformer Decoding: One Write-Head is All You Need (arXiv 1911.02150)](https://arxiv.org/abs/1911.02150)
- [Ainslie et al., GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints (arXiv 2305.13245)](https://arxiv.org/abs/2305.13245)
- [Su et al., RoFormer: Enhanced Transformer with Rotary Position Embedding (arXiv 2104.09864)](https://arxiv.org/abs/2104.09864)
- [Kimi K2 Instruct config.json on Hugging Face (MLA dimensions)](https://huggingface.co/moonshotai/Kimi-K2-Instruct/blob/main/config.json)
- [Ji et al., Towards Economical Inference: Enabling DeepSeek's Multi-Head Latent Attention in Any Transformer-based LLMs (MHA2MLA, arXiv 2502.14837)](https://arxiv.org/abs/2502.14837)
- [Meng et al., TransMLA: Multi-Head Latent Attention Is All You Need (arXiv 2502.07864)](https://arxiv.org/abs/2502.07864)
- [FlashMLA README: dense and sparse MLA kernels, FP8 KV cache format](https://github.com/deepseek-ai/FlashMLA/blob/ba89a3466e9470ad08ab39738d4e7bb66989e1e7/README.md)
- [DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models (arXiv 2512.02556)](https://arxiv.org/abs/2512.02556)
- [DeepSeek-V3.2-Exp repository (DeepSeek Sparse Attention)](https://github.com/deepseek-ai/DeepSeek-V3.2-Exp)
