# FlashInfer: an attention engine for LLM serving

How FlashInfer unifies KV layouts as block-sparse matrices, merges attention states, load-balances batches with plan/run, fuses prefill and decode, serves MLA, and samples without sorting.

Inference and serving · Advanced · 8 lessons · about 140 minutes · https://devdump.katkode.com/courses/flashinfer

Why it matters: FlashInfer provides paged attention kernels in the FlashAttention style.

Prerequisites: [PagedAttention and prefix caching](https://devdump.katkode.com/courses/paged-attention-prefix-caching.md), [FlashAttention-3 and FlashAttention-4](https://devdump.katkode.com/courses/flashattention-3-4.md)

## What you will learn

- Build the kv_indptr, kv_indices and kv_last_page_len arrays for a paged batch and verify paged attention against a reference
- Explain why page tables and sparse masks are block-sparse matrices and what gathering pages into shared memory costs
- Merge partial attention states with the stable LSE operator and estimate cascade attention's memory savings
- Compute FlashInfer's KV chunk size, CTA count and work assignment for a skewed batch, and explain plan/run with CUDA graphs
- Estimate when fusing prefill and decode attention in one launch (POD) pays off, and when it cannot
- Choose query and KV tile sizes from shared-memory and register limits, and explain GQA head fusion and JIT variants
- Compute MLA's cache bytes and decode intensity and call FlashInfer's MLA wrapper with paged ckv and kpe caches
- Trace sorting-free top-p rejection sampling and explain why it samples exactly the filtered distribution

## Lesson 1: Why LLM serving needs its own attention engine

From the prerequisites you know two pieces. PagedAttention stores each request's KV cache in fixed-size pages listed in a block table, and FlashAttention computes exact attention tile by tile with online softmax so the score matrix never reaches HBM (the GPU's off-chip DRAM).

A serving engine needs both at once, and more. One batch can mix **prefill** (a whole prompt of query tokens), **decode** (one new query token per request) and **append** or chunked prefill (a few new tokens on top of an existing cache). Every request has a different KV length, and the lengths change every step.

Storage also varies. A vLLM-style page table groups tokens into pages (16 tokens in FlashInfer's cascade benchmarks), SGLang manages its radix-tree cache with pages of a single token by default, and requests that share a prompt could share its KV. On top of that come attention variants, each a small change to the attention math.

- **Grouped-query attention (GQA)**: several query heads share one key and value head, so the KV cache shrinks by that group size $g$ (for example 32 query heads over 8 KV heads gives $g = 4$).
- **Sliding window**: each query attends only to the most recent $W$ keys instead of all of them.
- **Logit soft-capping**: each score is squashed smoothly below a cap before the softmax (lesson 6 shows the formula).
- **Custom masks**: an arbitrary pattern of which query and key pairs are allowed.
- **Rotary position embedding (RoPE)**: each query and key vector is rotated by angles that depend on its position, so their dot product depends on how far apart the two tokens are. Fusing it means doing that rotation inside the attention kernel instead of in a separate pass.

The FlashInfer paper (Ye et al., MLSys 2025) observes that each serving system had built its own kernels for a subset of these cases. FlashInfer is one **attention engine** that serving frameworks such as SGLang, vLLM and MLC-Engine (the serving engine of the MLC LLM project) call into.

Why does decode behave so differently from prefill? Count the work for one attention head with head dimension $d$, $l_{qo}$ query tokens (qo: the queries and the outputs have the same length) and $l_{kv}$ keys and values. The scores $QK^\top$ and the weighted sum of $V$ each take about $2\, l_{qo}\, l_{kv}\, d$ FLOPs. The data moved is mostly reading $Q$, $K$, $V$ and writing $O$: about $2\,(l_{qo} + l_{kv})\, d$ elements. Divide the two and, up to a constant, you get $l_{qo}\, l_{kv} / (l_{qo} + l_{kv})$, which is the same as $1/(1/l_{qo} + 1/l_{kv})$.

The paper calls this the **operational intensity** (FLOPs per byte moved, the quantity the FlashAttention course called arithmetic intensity) and writes it in big-O form:

$$
I \;=\; O\!\left(\frac{1}{1/l_{qo} + 1/l_{kv}}\right) \;\approx\; O(l_{qo}) \quad (l_{qo} \le l_{kv}), \qquad I_{GQA} \approx O(g \cdot l_{qo}),\; g = H_{qo}/H_{kv}
$$
*From Section 2.1 of the FlashInfer paper. Big-O means proportional, ignoring constants. When $l_{qo} \le l_{kv}$ the $1/l_{qo}$ term dominates, so intensity is about $l_{qo}$. With GQA, $H_{qo}$ query heads share $H_{kv}$ KV heads, so each loaded key and value is used $g$ times.*

For decode, $l_{qo} = 1$: about 2 FLOPs per element loaded, or 1 FLOP per byte in 16-bit precision, however long the KV cache is. An H100 can do roughly 300 FLOPs in the time it reads one byte from HBM (about 989 dense BF16 TFLOPs against 3.35 TB/s for the SXM version), so decode attention is limited by memory bandwidth, not by math. A prefill with thousands of query tokens sits on the other side of that line.

**Predict:** You batch 64 decode requests into one kernel launch. Does the operational intensity of the attention part go up compared with running them one at a time?

*Answer:* No. Each decode request has its own KV cache, so batching adds both work and bytes in the same proportion: intensity stays near $O(1)$ for $l_{qo} = 1$. The paper states this directly: batching does not alter the operational intensity. Batching helps the weight matmuls, not attention. What does raise it is reuse of the same KV by several queries: GQA (factor $g$), longer query chunks, or many requests reading one shared prefix. Lesson 3 exploits the last one.

**Animation: FlashInfer: what is fixed at compile time vs known only at run time**
1. FlashInfer splits the problem in two. The variant, the KV layout and the task shape (head dims, page size, dtype) rarely change, so they are baked into a kernel at compile time.
2. Sequence lengths change every generation step. A lightweight CPU scheduler turns them into a work assignment for each thread block and stores it in a workspace buffer on the GPU.
3. The compiled kernel reads its work list from the workspace and the KV pages from the cache, and writes the output. The same kernel binary serves every step; only the plan data changes.

The rest of the course follows the paper's three design ideas:

1. **One data structure**: every KV storage scheme is a block-sparse matrix (lesson 2), and shared prefixes use several such matrices composed together (lesson 3).
2. **One scheduler**: a load-balanced plan computed per step that still works with CUDA graphs, which record a sequence of GPU kernel launches once and replay it with a single CPU call (lesson 4).
3. **One template**: a customizable FlashAttention kernel specialized by just-in-time (JIT) compilation: the kernel source for a given variant is generated and compiled at run time, the first time it is needed, then cached (lesson 6).

Three lessons then go past the paper to kernels that engines call today: prefill and decode attention in one launch (lesson 5), attention over DeepSeek's compressed MLA cache (lesson 7), and sorting-free top-k and top-p sampling, which is not attention at all (lesson 8).

> **key:** Attention in serving is mostly about **memory traffic under irregular shapes**. FlashInfer's answer is to separate what is static (variant, layout, tile sizes: compile time) from what is dynamic (lengths, page lists: a cheap per-step plan).

**Quiz:** A decode step for Llama-style GQA with 32 query heads and 8 KV heads. Ignoring other effects, how much does GQA raise attention's operational intensity over plain multi-head attention with the same query count?
A. About 4x, because each KV head serves $g = 4$ query heads
B. Not at all, decode is always $O(1)$
C. About 32x, one per query head
D. It depends only on the page size

*Answer:* A. About 4x, because each KV head serves $g = 4$ query heads. The group size is $g = H_{qo}/H_{kv} = 32/8 = 4$. Each key and value loaded from HBM is reused by 4 query heads, so intensity becomes $O(g \cdot l_{qo}) = O(4)$. Page size changes how KV is addressed, not how often each byte is reused.

**Quiz:** Which of these does FlashInfer treat as run-time input to its scheduler rather than as a compile-time kernel parameter?
A. The head dimension
B. Whether logits are soft-capped
C. The KV length of each request in this step
D. The data type of the KV cache

*Answer:* C. The KV length of each request in this step. Head dimension, the variant (such as soft-capping) and dtypes are fixed when the kernel is JIT compiled. Per-request lengths change every step, so they go to the plan function, which produces a fresh work assignment without recompiling.

## Lesson 2: The page table is a block-sparse matrix

Picture attention for a whole batch as one big matrix: rows are query tokens of all requests, columns are every KV slot in the GPU's cache pool. Request $i$'s queries may only attend to its own KV, so almost every entry is zero. The nonzeros come in rectangles: a group of query rows times one page of KV columns.

That is exactly a **Block Sparse Row (BSR)** matrix: a sparse matrix whose nonzeros are stored as dense $(B_r, B_c)$ blocks, each $B_r$ rows tall and $B_c$ columns wide. In FlashInfer, $B_c$ is the page size chosen by the KV-cache manager and $B_r$ matches the kernel's query tile size. The paper's claim is that page tables, radix trees and token-level sparsity are all this one format with different block sizes.

BSR is indexed like the standard compressed sparse row (CSR) format. CSR stores a matrix's nonzeros row after row in one array, and an index-pointer array records where each row's run starts, so row $i$ is entries `indptr[i]` up to `indptr[i+1]`. BSR does the same with whole blocks in place of single numbers. FlashInfer's docs define three int32 arrays for a paged KV cache:

- `kv_indptr` (length batch + 1): request $i$ owns entries `kv_indptr[i]` to `kv_indptr[i+1]` of the next array.
- `kv_indices`: the physical page numbers, all requests concatenated.
- `kv_last_page_len` (length batch): how many slots of each request's last page are filled, between 1 and `page_size`.

Here is a toy batch with `page_size = 4` and KV lengths 10, 3 and 7. Every number below was computed with a script.

$$
\text{kv\_len}_i = \text{page\_size}\cdot\big(\text{indptr}[i{+}1]-\text{indptr}[i]-1\big) + \text{last\_page\_len}_i
$$
*The KV length formula from the FlashInfer KV-layout tutorial. The indptr difference counts request $i$'s pages; all but the last are full, holding page_size tokens each, and the last page adds last_page_len. Request 0: $4 \cdot (3-0-1) + 2 = 10$.*

**Animation: CSR page table for 3 requests, page_size 4**
1. Request 0 has 10 tokens, so it needs 3 pages (here physical pages 5, 1, 8, in any order the allocator chose). The last page holds $10 - 2 \cdot 4 = 2$ tokens.
2. Request 1 has 3 tokens: one page (page 3), partly full. Request 2 has 7 tokens: pages 0 and 6, last one holding 3. The indptr is a running sum of page counts: 0, 3, 4, 6.
3. Lookup: token 9 of request 0 is in entry $0 + \lfloor 9/4 \rfloor = 2$ of kv_indices, which is page 8, slot $9 \bmod 4 = 1$. Token 6 of request 2 is in entry $4 + 1 = 5$: page 6, slot 2.
4. Next decode step: every request appends one token. Each last page still has room, so only kv_last_page_len changes (to 3, 4, 4). The kernels see new lengths without any data movement.
5. One more step. Requests 1 and 2 had full last pages, so the engine allocates pages 2 and 4. Now indptr is 0, 3, 5, 8 and the last pages hold 4, 1, 1 tokens.

**Animation: The same page table as a block-sparse matrix (tokens per page)**
1. Rows are requests (each row stands for that request's query tile), columns are the 9 physical pages. A nonzero block means the request reads that page; the value is how many of its 4 slots are valid.
2. kv_indices just lists the nonzero column blocks of each row, and kv_indptr says where each row's list starts. That is CSR over blocks, which is why FlashInfer calls the page table a BSR matrix.
3. Page size 1 (SGLang's token-level radix cache) is the same matrix with $B_c = 1$: one column per token. The FlashInfer 0.2 post calls this vector sparsity.

How does a kernel run dense Tensor Core math on scattered pages? The paper's answer (Section 3.2.1): **gather into shared memory first**. Each thread block computes page addresses from `kv_indices`, copies those rows from global memory into a contiguous shared-memory tile, and from there the sparse and dense kernels are identical. The head dimension is contiguous in memory, so each row is fetched with wide, coalesced copies: neighbouring threads read neighbouring addresses, which the hardware combines into a few large memory transactions. The copies are asynchronous, using the `LDGSTS` instruction added in Ampere (load from global memory, store to shared memory, written `cp.async` in PTX, NVIDIA's GPU assembly language): data moves into shared memory while the threads keep working.

One Hopper feature does not fit: the TMA (Tensor Memory Accelerator), Hopper's tile copy engine from the FlashAttention-3 course, only handles fixed-stride (affine) addresses, so FlashInfer uses TMA for contiguous KV and falls back to those Ampere-style `LDGSTS` copies for paged KV.

```
def kv_slot(r, t, kv_indptr, kv_indices, page_size):
    # where does token t of request r live in the paged cache?
    page = kv_indices[kv_indptr[r] + t // page_size]
    return page, t % page_size

kv_indptr  = [0, 3, 4, 6]
kv_indices = [5, 1, 8, 3, 0, 6]
print(kv_slot(0, 9, kv_indptr, kv_indices, 4))   # (8, 1)
print(kv_slot(2, 6, kv_indptr, kv_indices, 4))   # (6, 2)
# K for that token: k_cache[page, slot, kv_head, :]   (NHD layout)
```
*Reference version of the address computation each thread block does while gathering a K/V tile.*

What does the gather cost? The paper's Appendix B measured page-size-1 KV against contiguous KV on H100: within 1% for decode kernels and about 10% for prefill kernels, with the larger gap on the FlashAttention-3 (FA3) template, where dense loads can use TMA and sparse ones cannot. The FlashInfer 0.2 release post reports page-size-1 attention at about 90% of dense throughput.

Queries and outputs use the same idea without pages: a **ragged tensor** packs all requests' query tokens back to back with no padding, and `qo_indptr` marks where each request starts. In the docs' NHD layout (the last three axes are tokens N, heads H, head dimension D; the alternative HND puts heads first), a single-tensor paged cache has shape `(max_num_pages, 2, page_size, num_kv_heads, head_dim)`, where 2 holds K and V.

**The same format with a different meaning.** A page table is one use of BSR. FlashInfer's `BlockSparseAttentionWrapper` exposes the general version: an attention mask of `M` query rows by `N` key columns over **one** sequence, cut into blocks of `R` rows by `C` columns, passed as `indptr` and `indices` over those blocks, the same convention as SciPy's `bsr_matrix`. Its docs say it supports any block size $(R, C)$. Here is a toy with $(R, C) = (2, 4)$: 4 queries, 12 keys, and a pattern where each pair of queries sees its own local block of keys plus a shared block at the end.

```
import numpy as np
R, C = 2, 4                       # block rows (queries), block cols (keys)
M, N = 4, 12                      # 4 query tokens, 12 key tokens
blocks = np.array([[1, 0, 1],     # query rows 0-1 see keys 0-3 and 8-11
                   [0, 1, 1]])    # query rows 2-3 see keys 4-7 and 8-11
mask = np.kron(blocks, np.ones((R, C), dtype=int))   # token-level mask
indptr = np.concatenate([[0], np.cumsum(blocks.sum(1))])
indices = np.concatenate([np.flatnonzero(row) for row in blocks])
print(mask)
print("indptr", indptr, "indices", indices)
print("nonzero fraction", mask.mean())
# GPU only:
# w = flashinfer.BlockSparseAttentionWrapper(workspace)
# w.plan(indptr, indices, M, N, R, C, num_qo_heads, num_kv_heads, head_dim)
# o = w.run(q, k, v)   # q: [M, heads, dim], k and v: [N, kv_heads, dim]
```
*Runs on CPU with NumPy. Real output: the 4 x 12 token mask printed row by row, then indptr [0 2 4], indices [0 2 1 2], nonzero fraction 0.667. The commented lines are the GPU call from the docs.*

Compare it with the page table from the start of this lesson. There, a block row is one request's query tile and a column index is a **physical page number** in a pool shared by all requests, so different rows point into different sequences. Here every row and column belongs to one sequence, and a column index is a key position divided by $C$. The kernel does not care: it gathers the listed column blocks into shared memory and runs dense tiles either way.

Two differences show up in the API. `M` must be divisible by `R` and `N` by `C`, so there is no `last_page_len`; a block that is only partly allowed takes an optional per-block mask of shape `(nnz, R, C)` instead. And `VariableBlockSparseAttentionWrapper` lifts the fixed block size: it takes a block mask plus a size for every block row and every block column, per KV head.

> **warn:** Two classic bugs. First, `kv_last_page_len` is never 0: a request with exactly 8 tokens and page size 4 has 2 pages and last length 4. Second, FlashInfer does not allocate or free pages. Its FAQ says page-table management is the serving engine's job; FlashInfer only computes attention over whatever arrays you pass (int32, per the docs).

**Predict:** In the final scene above, request 1 grows from 5 to 6 tokens. Which of the three arrays change?

*Answer:* Only `kv_last_page_len`: request 1's last page (page 2) holds 1 token and has 3 free slots, so its entry goes from 1 to 2. `kv_indptr` and `kv_indices` change only when a request gains or loses a page.

**Quiz:** A request has exactly 8 tokens in a cache with page_size 4. What are its page count and kv_last_page_len?
A. 3 pages, last_page_len 0
B. 2 pages, last_page_len 0
C. 2 pages, last_page_len 4
D. 3 pages, last_page_len 4

*Answer:* C. 2 pages, last_page_len 4. 8 tokens fill exactly 2 pages. The docs require $1 \le$ last_page_len $\le$ page_size, and the length formula gives $4 \cdot (2 - 1) + 4 = 8$. Writing 0 would describe a 4-token request; adding an empty third page wastes a whole page and breaks the formula.

**Quiz:** Why can FlashInfer's FA3 (Hopper) kernel use TMA for contiguous KV but not for a page table with small pages?
A. TMA does not support FP16
B. TMA cannot write to shared memory
C. Paged KV is stored on the CPU
D. TMA only performs fixed-stride copies, while page gathers follow arbitrary indices

*Answer:* D. TMA only performs fixed-stride copies, while page gathers follow arbitrary indices. The paper notes Hopper's TMA supports only affine, fixed-stride access patterns. A page table sends consecutive pages to arbitrary addresses, so the kernel computes each address from kv_indices and issues Ampere-style async copies, which costs registers and forces a smaller KV tile.

## Lesson 3: Attention states, cascade attention and composable formats

FlashAttention's online softmax already merges partial results block by block. FlashInfer makes that merge a first-class operation. For a query $q$ and a set $I$ of key positions, define the **attention state** as the pair $(O(I), \mathrm{LSE}(I))$: the attention output restricted to $I$, and the log-sum-exp of its scores. Note the new meanings: here $O$ is an output vector, not the big-O of lesson 1, and $I$ is a set of key positions, not intensity.

$$
\mathrm{LSE}(I) = \log\sum_{i\in I} e^{q\cdot k_i}, \qquad O(I) = \sum_{i \in I} \frac{e^{q\cdot k_i}}{e^{\mathrm{LSE}(I)}}\, v_i
$$
*Definitions from Section 2.2 of the paper (scores written without the $1/\sqrt{d}$ scale for brevity). $e^{\mathrm{LSE}(I)}$ is the softmax denominator over $I$, and $O(I)$ is the softmax-weighted average of the values in $I$.*

$$
\begin{bmatrix}O(I\cup J)\\ \mathrm{LSE}(I\cup J)\end{bmatrix} = \begin{bmatrix}\dfrac{e^{\mathrm{LSE}(I)}O(I) + e^{\mathrm{LSE}(J)}O(J)}{e^{\mathrm{LSE}(I)} + e^{\mathrm{LSE}(J)}}\\[6pt] \log\!\big(e^{\mathrm{LSE}(I)} + e^{\mathrm{LSE}(J)}\big)\end{bmatrix}
$$
*The merge operator (the paper writes it as a plus sign in a circle, $\oplus$) for disjoint $I$ and $J$: average the two outputs weighted by each part's share of the softmax mass, and take the log of the summed mass. It is associative and commutative. Kernels compute it in the shifted form shown below.*

Why is the merge exact? Write each score as $s_i = q \cdot k_i$. The softmax denominator over $I$ is $\sum_{i \in I} e^{s_i}$, which by definition equals $e^{\mathrm{LSE}(I)}$. The numerator is $\sum_{i \in I} e^{s_i} v_i$, which equals $e^{\mathrm{LSE}(I)} \cdot O(I)$. Over $I \cup J$ both sums just add. The new denominator is $e^{\mathrm{LSE}(I)} + e^{\mathrm{LSE}(J)}$, and its log is the merged LSE. The new numerator is $e^{\mathrm{LSE}(I)} \cdot O(I) + e^{\mathrm{LSE}(J)} \cdot O(J)$, and dividing it by the denominator gives the merged output. So the merge needs only the two states, never the raw scores.

$$
m = \max(\ell_I, \ell_J), \quad O(I\cup J) = \frac{e^{\ell_I - m}\,O(I) + e^{\ell_J - m}\,O(J)}{e^{\ell_I - m} + e^{\ell_J - m}}, \quad \mathrm{LSE}(I\cup J) = m + \log\!\big(e^{\ell_I - m} + e^{\ell_J - m}\big)
$$
*The same operator with $\ell_I = \mathrm{LSE}(I)$, $\ell_J = \mathrm{LSE}(J)$. Multiplying top and bottom by $e^{-m}$ changes nothing mathematically, but the larger weight becomes exactly 1 and the other lies between 0 and 1, so nothing can overflow.*

Why bother? LSE values are logs of sums of exponentials, so they can be large. FP32 overflows above about $e^{88.7}$. Take states with LSE 100 and 99 and outputs 2 and 6: computed directly, both weights are infinite and the output is NaN (not a number). With the shift, the weights are $1$ and $e^{-1} = 0.368$, giving $O = 3.076$ and $\mathrm{LSE} = 100.313$. The 5-key example below checks out the same way: $m = 3.2014$, weights 0.4785 and 1, normalized to 0.3237 and 0.6763.

One detail if you mix libraries: FlashInfer's kernels keep the running max and the LSE in **base 2**. Its state code merges with `exp2` and `log2`, and the softmax scale is pre-multiplied by $\log_2 e$, so the same formula appears with powers of 2. LSEs from a library that uses natural logs need converting (multiply by $\log_2 e$) before they go into `merge_state`.

A tiny check, computed with a script: one query, 5 keys with scores 2.0, 1.0, 0.5, 3.0, 1.5 and scalar values 10, 20, 30, 40, 50. Split the keys into a prefix $I = \{0,1,2\}$ and a suffix $J = \{3,4\}$, compute each state separately, then merge.

**Animation: Merging two partial attention states gives the exact answer**
1. Prefix only: $\mathrm{LSE}(I) = 2.4644$ and $O(I) = 15.117$. This is a correct attention output for a query that could only see keys 0 to 2.
2. Suffix only: $\mathrm{LSE}(J) = 3.2014$ and $O(J) = 41.824$. It was computed independently, possibly by a different kernel on different SMs.
3. Merge: the weights are $e^{2.4644}$ and $e^{3.2014}$ normalized, which is 0.3237 and 0.6763. So $O = 0.3237 \cdot 15.117 + 0.6763 \cdot 41.824 = 33.180$ and $\mathrm{LSE} = 3.5925$.
4. Ordinary softmax attention over all 5 keys gives 33.180 with LSE 3.5925, identical to the merge. No approximation was made.

The paper adopts the attention state as the canonical output of every FlashInfer attention call, and the merge operator as the standard reduction, playing the role that summation plays in a matrix multiply. The library exposes it as `merge_state`, `merge_state_in_place` and `merge_states` in `flashinfer.cascade`.

This unlocks **cascade attention** (FlashInfer blog, February 2024). When many requests share a long prompt, run two kernels and merge:

1. A multi-query (prefill-style) kernel computes all requests' queries against the **shared prefix**. One thread block loads a prefix tile into shared memory once and every query in the block reuses it.
2. A batch decode kernel computes each query against its own **unique suffix**.
3. The merge operator combines the two states per query.

**Animation: Cascade attention for a shared prefix**
1. Without cascade, every request's decode thread block streams the whole prefix from HBM or the L2 cache (on-chip, shared by all SMs) by itself. With B requests the prefix bytes are read about B times.
2. Cascade step 1: a prefill-style kernel puts many queries in one thread block, so each prefix tile is loaded into shared memory once and reused by all of them.
3. Step 2: the ordinary batch decode kernel handles each request's short unique suffix. Step 3: merging the two attention states gives exactly the full-attention output.

How much traffic does that save? A simplified model: count KV tokens read from HBM per decode step per layer, with $B$ requests, shared prefix length $P$ and suffix length $S$. Without cascade each request reads $P + S$ tokens. With cascade the prefix is read once (assuming all $B$ queries fit one query tile) plus $B$ suffixes.

The PagedAttention course ran the same count for 32 requests sharing a 4,000-token prefix with 200 private tokens each, on Llama 3 8B in BF16 (128 KiB per token over all 32 layers): 16.4 GiB per step without cascade and 1.27 GiB with it. The formula below gives the same ratio, $32 \cdot 4200 / 10400 = 12.9$. The example below uses a model with 32 KV heads instead, which is why its per-token size differs.

$$
\text{reduction} = \frac{B\,(P+S)}{P + B\,S} \;\xrightarrow{\;B\to\infty\;}\; \frac{P+S}{S}
$$
*Example: $B = 32$, $P = 4096$, $S = 256$ gives $139264 / 12288 = 11.3$x fewer KV bytes. Each token's K and V take $2 \cdot 32 \cdot 128 \cdot 2$ bytes = 16 KiB (32 heads of dim 128 in FP16), so that is 2176 MiB versus 192 MiB per layer per step.*

**Animation: Simplified HBM-read reduction from cascade attention**
1. P = 4096, S = 256: at B = 1 there is nothing to share (ratio 1). The ratio climbs with batch size toward $(P+S)/S = 17$. Simplified: ignores L2 hits, compute, and the cost of the merge.
2. P = 32768, S = 256: at B = 128 the model gives 64.5x. FlashInfer's blog measured up to 31x kernel speedup over vLLM PageAttention on H100 in this regime (B of 128 or more, suffix of 256 or less).
3. P = 1024, S = 512: long suffixes cap the benefit near 3x, matching the blog's finding that gains shrink as the unique suffix grows and the decode kernel dominates.

The paper generalizes this as **composable formats** (Section 3.1.2). Instead of one block-sparse matrix with one block size, store the KV sparsity pattern as a sum of several. Rows that share a prefix form a dense submatrix, so it goes into a format with a large $B_r$ (several queries per block, sharing shared memory); the rest uses $B_r = 1$. No KV data moves: only new `indptr` and `indices` arrays are computed over the same page pool.

**Animation: Composable formats: 6 requests in 2 prefix groups**
1. Requests 0 to 2 share prefix pages s0, s1; requests 3 to 5 share s2, s3; each has one unique page u. In a single format with $B_r = 1$, each request's block loads its own 3 pages: 18 page loads (ignoring L2 hits).
2. Composable: the shared columns become blocks of size (3, 1), so one thread block loads each shared page once for 3 queries: 4 page loads instead of 12.
3. The unique pages stay in a $(1, 1)$ format: 6 more loads. Total 10 versus 18, and the two partial states per query are merged with the merge operator.

```
wrapper = flashinfer.MultiLevelCascadeAttentionWrapper(2, workspace_buffer, "NHD")
qo_indptr_arr = [
    torch.tensor([0, batch_size], dtype=torch.int32, device="cuda:0"),  # level 0: shared prefix
    torch.arange(batch_size + 1, dtype=torch.int32, device="cuda:0"),   # level 1: unique suffixes
]
wrapper.plan(qo_indptr_arr,
             [shared_kv_page_indptr, unique_kv_page_indptr],
             [shared_kv_page_indices, unique_kv_page_indices],
             [shared_kv_last_page_len, unique_kv_last_page_len],
             num_qo_heads, num_kv_heads, head_dim, page_size)
o = wrapper.run(q, kv_cache)   # both levels read the same paged cache
```
*Abridged from the MultiLevelCascadeAttentionWrapper example in the FlashInfer docs. Level 0 puts all queries in one row group over the prefix pages.*

End to end, the paper tested composable formats in MLC-Engine for parallel generation (the OpenAI `n` parameter, which asks for $n$ independent completions of one prompt, so all $n$ share the prompt's KV) on ShareGPT, a dataset of real conversations that users shared from ChatGPT. Gains peaked at $n = 4$: inter-token latency (ITL), the time between consecutive output tokens of one request, fell 13.73% for Llama 3.1 8B and 17.42% for 70B. Very small $n$ did not benefit (blocks too small), and at large $n$ the gain plateaued because attention stopped dominating.

> **warn:** More levels are not free. The cascade API docs warn that adding levels is not always beneficial because of the overhead of merging attention results, and the paper notes real shared prefixes are often shorter than the long-prefix kernel benchmarks.

**Quiz:** Partial states for one query: prefix $(O = 2.0, \mathrm{LSE} = 0)$ and suffix $(O = 6.0, \mathrm{LSE} = 0)$. What is the merged output?
A. 4.0
B. 8.0
C. 6.0, the larger LSE wins
D. It cannot be computed without the raw scores

*Answer:* A. 4.0. Equal LSEs mean both halves carry equal total softmax mass, so the weights are $e^0/(e^0+e^0) = 0.5$ each and $O = 0.5 \cdot 2 + 0.5 \cdot 6 = 4.0$. The merged LSE is $\log 2$. The states alone are enough; that is the whole point of the operator.

**Quiz:** A kernel merges two partial states in FP32 by computing $e^{\mathrm{LSE}}$ directly, as in the first merge formula. The LSEs are 100 and 99. What happens?
A. The result is exact, because FP32 keeps about 7 significant digits
B. Both exponentials overflow to infinity and the merged output is NaN
C. The output is slightly off but the LSE is right
D. Nothing, because LSE values never exceed 1

*Answer:* B. Both exponentials overflow to infinity and the merged output is NaN. FP32 overflows above about $e^{88.7}$, so $e^{100}$ and $e^{99}$ are both infinite and infinity divided by infinity is NaN. Subtracting $m = 100$ first gives weights 1 and 0.368, and the merged output 3.076 for outputs 2 and 6. LSEs are unbounded logs, not probabilities.

**Quiz:** Which workload benefits LEAST from cascade attention?
A. 128 requests sharing a 32K-token document, 100-token answers so far
B. 64 requests sharing a 4K system prompt with 256-token suffixes
C. 4 requests sharing a 512-token prompt with 4K-token unique histories
D. 256 parallel samples of one 8K prompt

*Answer:* C. 4 requests sharing a 512-token prompt with 4K-token unique histories. With $B = 4$, $P = 512$, $S = 4096$ the model gives $4 \cdot 4608 / (512 + 16384) = 1.09$x: the unique suffixes dominate the bytes and the merge adds overhead. The other three have long shared prefixes and large batches, the regime where the blog measured big speedups.

## Lesson 4: Load-balanced scheduling, plan and run, and CUDA graphs

A decode batch rarely has equal lengths. A CTA (cooperative thread array) is CUDA's formal name for a thread block. If each request (or each query tile of a request) becomes one unit of work for one CTA, the longest request decides when the kernel ends while most SMs sit idle. Flash-Decoding's fix is to split long KV sequences into chunks processed in parallel and merged afterwards; that merge is exactly the merge operator from lesson 3.

FlashInfer's scheduler (Algorithm 1 in the paper) is inspired by Stream-K, a matrix-multiply scheme that launches a fixed number of long-lived thread blocks and gives each an equal share of the total inner-loop work, even when that splits one output tile between two blocks whose partial sums are combined afterwards. FlashInfer applies the same even split to KV length: it decides the chunk size and the assignment of chunks to CTAs from this step's lengths.

The algorithm, with query tile size $T_q$ and a fixed number of CTAs:

1. Give each work tile a cost $\alpha\, l_q + \beta\, l_{kv}$, where $l_q$ and $l_{kv}$ are its query and KV lengths and the weights $\alpha$, $\beta$ say how expensive one query token and one KV token are. In the shipping scheduler source the cost function is `2 * qo_len + kv_len`.
2. Compute a maximum KV chunk size $L_{kv}$: the total KV work (each request's number of query tiles times its KV length, summed) divided by the number of CTAs and rounded up, the share each CTA would get if work split perfectly. Cut every query tile's KV into chunks of at most $L_{kv}$.
3. Sort chunks by length, longest first.
4. Repeatedly give the next chunk to the CTA with the least accumulated cost (a min-heap).

$$
L_{kv} = \left\lceil \frac{\sum_i \lceil l_{qo}(i)/T_q\rceil \cdot l_{kv}(i)}{\#\text{CTA}} \right\rceil
$$
*Total KV work divided evenly over the CTAs. Toy decode batch: lengths 3000, 200, 400, 150, 1200, 250, so the sum is 5200; with 4 CTAs and $T_q = 1$, $L_{kv} = 1300$. This is Algorithm 1 as in the paper; the shipping persistent scheduler also rounds the limit up (to a multiple of 256).*

Where does the number of CTAs come from? The planner sizes the grid from the GPU it runs on, using `cudaDeviceGetAttribute` for the SM count. In the current source (scheduler.cuh at commit `e2d163f`), the decode planner multiplies the SM count by how many CTAs of that kernel fit on one SM, a number it asks from CUDA's occupancy calculator (`cudaOccupancyMaxActiveBlocksPerMultiprocessor`). The prefill planner and the persistent planner use 2 CTAs per SM (the persistent one uses 1 for head dimension 256 or more). On a 108-SM A100 that is 216 CTAs. $L_{kv}$ is then computed against that number, so the same batch is cut into longer chunks on a smaller GPU.

**Animation: 4 CTAs, skewed decode batch (cost = 2 + kv_len)**
1. Naive: one work item per request, handed to whichever CTA frees up first. Request 0 (3000 tokens) keeps CTA 0 busy until 3002 while the others finish by 1354. Utilization is only 43%.
2. FlashInfer plan: request 0 is cut into chunks of 1300, 1300 and 400. Sorted longest first and given to the least-loaded CTA, everything finishes at 1354: 2.2x faster, 96% utilization (simplified cost model).
3. Request 0's three chunks produced three partial states (O, LSE) in the workspace. A contraction step merges them with the merge operator; requests that were not split write straight to the output. The merge duration is not to scale.

Two details make this production-safe. First, **determinism**: Stream-K style kernels often combine partial results with atomic adds, whose order varies run to run; floating-point addition is not associative, so the sum can differ in its last bits. FlashInfer deliberately uses no atomics; the plan fixes which partials merge in which order, so the same batch gives identical outputs run after run. Second, the **writethrough** optimization (Appendix D.2): only requests longer than total KV divided by #CTA get split, and the rest skip the workspace entirely.

**Predict:** Every request in the batch has the same KV length, and the batch has exactly as many requests as CTAs. What speedup does the balanced scheduler give over one-CTA-per-request?

*Answer:* Essentially none. $L_{kv}$ equals each request's length, nothing is split, and each CTA gets one equal item: the same schedule as the naive one. This matches the paper's kernel benchmarks, where FlashInfer's advantage over FlashAttention showed up mainly for **uniform and skewed** length distributions rather than constant ones.

Now the API. Every attention wrapper splits its work into two calls, an **inspector-executor** pattern the paper borrows from irregular parallel computing: an inspector examines the irregular structure (here the lengths and page indices) once to build a schedule, and an executor runs the computation from that schedule.

- `plan(...)` runs on the CPU once per generation step. It takes the page-table arrays and head configuration, runs the scheduler, writes the plan into a pinned host buffer (page-locked CPU memory that the GPU can copy from directly, without waiting on the CPU), and issues one `cudaMemcpyAsync`, an asynchronous CPU-to-GPU copy, into the GPU workspace.
- `run(q, kv_cache)` launches the kernels. Because every layer with the same attention configuration sees the same lengths, one plan serves all of them (models that interleave sliding-window and full-attention layers need one plan per layer type).

Engines run each decode step as a **CUDA graph**. A decode step launches dozens to hundreds of short kernels, and launching each one from the CPU costs a few microseconds. A CUDA graph records the whole sequence of launches once (capture) and then replays it with a single CPU call. The catch: capture freezes every kernel's arguments, pointers and grid size (the number of thread blocks launched).

**Animation: One decode step with plan, run and a captured CUDA graph**
1. The engine updates its page table (new tokens, maybe new pages) and calls plan with kv_indptr, kv_indices and kv_last_page_len.
2. The work lists and the partial-to-final reduction map are copied asynchronously into fixed regions of the workspace. Their addresses never change between steps.
3. The engine replays a CUDA graph that contains run() for all layers. The graph was captured once; the kernels have a fixed grid and fixed pointers, and simply read the new plan from the workspace.
4. Next step: lengths change, so plan runs again on the CPU. Nothing is recaptured; plan itself is never inside the graph.

Why does this fit CUDA graphs, which freeze kernel arguments and grid sizes at capture? The paper's answer: both the attention and the contraction stage are **persistent kernels** (a fixed set of long-lived thread blocks that loop over a work list) whose grid size is fixed (by default a small multiple of the SM count), and each workspace section sits at a fixed offset sized for the worst case. Appendix D.3 bounds the partial-output section: at most $2 \cdot \#\text{CTA}$ partial tiles ever need merging, whatever the lengths.

Why at most twice the CTA count, step by step, with the toy batch ($L_{kv} = 1300$, 4 CTAs, total KV 5200):

1. Only work longer than $L_{kv}$ is split. In the toy, only request 0 (3000 tokens) qualifies.
2. A piece of length $l$ is cut into $\lceil l/L_{kv} \rceil \le l/L_{kv} + 1$ chunks. Request 0: $3000/1300 = 2.31$, so 3 chunks.
3. Summed over all split pieces, the $l/L_{kv}$ parts are at most total KV divided by $L_{kv}$, which is at most #CTA because $L_{kv}$ was chosen as total over #CTA, rounded up. Toy: $3000/1300 = 2.31 \le 4$.
4. Every split piece is longer than $L_{kv}$, so fewer than #CTA pieces can exist, and the "+1" terms add fewer than #CTA more. Toy: one piece, so +1.
5. Total partial tiles: below #CTA + #CTA. Toy: 3, well under 8.

Each partial tile holds $T_q$ query rows for each of $H_{qo}$ query heads, and each row stores a $D$-element output ($D$ is the head dimension) plus its LSE:

$$
\text{partials} \le 2\cdot\#\text{CTA}\cdot T_q \cdot H_{qo}\cdot (D+1)
$$
*$D+1$ holds the output vector plus its LSE. Example: 128 CTAs, $T_q = 16$, 32 heads, $D = 128$ gives $2 \cdot 128 \cdot 16 \cdot 32 \cdot 129 = 16{,}908{,}288$ values.*

```
workspace = torch.zeros(128 * 1024 * 1024, dtype=torch.uint8, device="cuda:0")
decode = flashinfer.BatchDecodeWithPagedKVCacheWrapper(workspace, "NHD")

# once per generation step (CPU side)
decode.plan(kv_page_indptr, kv_page_indices, kv_last_page_len,
            num_qo_heads, num_kv_heads, head_dim, page_size,
            pos_encoding_mode="NONE", data_type=torch.float16)

# once per layer, reusing the same plan
for i in range(num_layers):
    o = decode.run(q[i], kv_cache_at_layer[i])   # [batch, num_qo_heads, head_dim]
```
*Adapted from the BatchDecodeWithPagedKVCacheWrapper example in the FlashInfer docs (128 MB is the recommended workspace size). BatchPrefillWithPagedKVCacheWrapper adds qo_indptr and a causal flag.*

**Build it yourself.** The pieces so far fit in 40 lines of NumPy, which runs on any CPU. The script below fills a 16-page pool for the 3 requests from lesson 2 (lengths 10, 3, 7, page size 4) on randomly chosen pages, builds `kv_indptr`, `kv_indices` and `kv_last_page_len`, and checks that attention computed through the page table matches attention over the original contiguous K and V. Then it does what the scheduler does to a long request: it splits request 0 into pages 0 to 1 (tokens 0 to 7) and page 2 (tokens 8 and 9), computes each part's attention state, and merges them with the stable formula from lesson 3.

```
import numpy as np
rng = np.random.default_rng(0)
P, H, D, lens = 4, 2, 8, [10, 3, 7]  # page size, heads, dim
kv = [rng.standard_normal((2, n, H, D)) for n in lens]  # truth
free = list(rng.permutation(16))
pages = [[int(free.pop()) for _ in range(-(-n // P))] for n in lens]
indptr = np.cumsum([0] + [len(p) for p in pages])
indices = np.concatenate(pages)
last = [(n - 1) % P + 1 for n in lens]
pool = np.zeros((16, 2, P, H, D))  # page, K/V, slot, head, dim
for r, n in enumerate(lens):
    for t in range(n):
        pool[indices[indptr[r] + t // P], :, t % P] = kv[r][:, t]
print(indptr, indices, last)

def gather(r, a=0, b=None):  # request r, pages a..b
    ids = indices[indptr[r]:indptr[r + 1]][a:b]
    n = (len(ids) - 1) * P + (last[r] if b is None else P)
    x = pool[ids].transpose(1, 0, 2, 3, 4).reshape(2, -1, H, D)
    return x[0, :n], x[1, :n]

def attend(q, K, V):  # gives (O, LSE)
    s = np.einsum("hd,nhd->hn", q, K) / np.sqrt(D)
    m = s.max(1)
    lse = m + np.log(np.exp(s - m[:, None]).sum(1))
    return np.einsum("hn,nhd->hd", np.exp(s - lse[:, None]), V), lse

def merge(oa, sa, ob, sb):  # stable
    m = np.maximum(sa, sb)
    wa, wb = np.exp(sa - m)[:, None], np.exp(sb - m)[:, None]
    return (wa * oa + wb * ob) / (wa + wb), m + np.log(wa + wb)[:, 0]

q = rng.standard_normal((3, H, D))
for r in range(3):
    print(r, np.allclose(attend(q[r], *gather(r))[0], attend(q[r], *kv[r])[0]))
o_m, s_m = merge(*attend(q[0], *gather(0, 0, 2)), *attend(q[0], *gather(0, 2)))
o, s = attend(q[0], *kv[0])
print("merged == full:", np.allclose(o_m, o), np.allclose(s_m, s))
```
*Runs on CPU (NumPy, one thread). Real output: [0 3 4 6] [ 9 12  7  0  4 11] [2, 3, 3], then 0 True, 1 True, 2 True, then merged == full: True True. The pages differ from lesson 2's because these were drawn at random.*

```
# Same check on a GPU with real FlashInfer calls (needs an NVIDIA GPU).
import torch, flashinfer
P, H, D, dev = 4, 2, 128, "cuda"
i32 = dict(dtype=torch.int32, device=dev)
cache = torch.randn(16, 2, P, H, D, dtype=torch.float16, device=dev)  # NHD
q = torch.randn(3, H, D, dtype=torch.float16, device=dev)
pages = torch.tensor([9, 12, 7, 0, 4, 11], **i32)
ws = [torch.empty(128 << 20, dtype=torch.uint8, device=dev) for _ in range(2)]
w = flashinfer.BatchDecodeWithPagedKVCacheWrapper(ws[0], "NHD")
w.plan(torch.tensor([0, 3, 4, 6], **i32), pages, torch.tensor([2, 3, 3], **i32),
       H, H, D, P, q_data_type=torch.float16)
o, lse = w.run(q, cache, return_lse=True)
kv = cache[pages[:3].long()].transpose(0, 1).reshape(2, -1, H, D)[:, :10].float()
s = torch.einsum("hd,nhd->hn", q[0].float(), kv[0]) / D ** 0.5
ref = torch.einsum("hn,nhd->hd", s.softmax(-1), kv[1])
print(torch.allclose(o[0].float(), ref, atol=2e-3))
# request 0 as two pieces: pages [9, 12] (full) and [7] (2 tokens)
w2 = flashinfer.BatchDecodeWithPagedKVCacheWrapper(ws[1], "NHD")
w2.plan(torch.tensor([0, 2, 3], **i32), pages[:3], torch.tensor([4, 2], **i32),
        H, H, D, P, q_data_type=torch.float16)
o2, lse2 = w2.run(q[[0, 0]], cache, return_lse=True)
om, _ = flashinfer.merge_state(o2[:1], lse2[:1], o2[1:], lse2[1:])
print(torch.allclose(om[0], o[0], atol=2e-3))
```
*It needs an NVIDIA GPU, so no output is shown. Calls follow the FlashInfer docs: plan(indptr, indices, last_page_len, num_qo_heads, num_kv_heads, head_dim, page_size), run(..., return_lse=True), merge_state(v_a, s_a, v_b, s_b). Both LSEs come from FlashInfer, so their bases match.*

> **warn:** The docs state that `plan()` cannot be used inside a CUDA graph or `torch.compile` (PyTorch's model compiler). With `use_cuda_graph=True` the wrapper uses caller-provided index buffers and the batch size must stay fixed for its lifetime, so engines capture one graph per batch-size bucket (a fixed menu of sizes, smaller batches padded up). For decode output that is bit-for-bit the same whatever else is in the batch, the docs point to `fixed_split_size` or `disable_split_kv`.

**Quiz:** An engine calls plan() before every layer's run() in a 32-layer model. What is wrong?
A. Nothing, plan must precede every run
B. plan() must be called only once at startup
C. run() will use the wrong KV pages
D. It repeats identical CPU scheduling 32 times per step, since all layers share the same lengths

*Answer:* D. It repeats identical CPU scheduling 32 times per step, since all layers share the same lengths. The plan depends only on the sequence lengths and page arrays, which are the same for every layer in a step. The docs and paper design plan for reuse across all layers; calling it per layer adds CPU overhead to every step. Calling it only at startup is also wrong, because lengths change every step.

**Quiz:** Why does FlashInfer's split-KV reduction avoid atomic adds, unlike some Stream-K implementations?
A. Atomics are not available on Hopper
B. Atomic accumulation order varies between runs, so outputs would not be deterministic
C. Atomics would use too much workspace
D. LSE values cannot be added

*Answer:* B. Atomic accumulation order varies between runs, so outputs would not be deterministic. The paper says LLM serving requires deterministic outputs, so it dropped Stream-K's atomic aggregation. The plan fixes a reduction map, and the contraction kernel merges partial states in the same order every time the same lengths appear.

## Lesson 5: Prefill and decode in one launch: POD and persistent batches

Picture one step of an engine that uses **chunked prefill** (a long prompt is processed a slice per step, so ongoing decodes are not stalled behind it): 64 requests each decode one token, and one new request contributes a 2,048-token prompt chunk. The linear layers process all 2,112 tokens together, so each weight is read once. Attention cannot be merged that way, because each request attends to its own KV. So the step usually runs two attention kernels: a prefill kernel for the chunk and a decode kernel for the 64 single tokens. vLLM's FlashInfer backend, for example, runs a decode kernel on the decode rows and a prefill kernel on the rest (the optional vLLM attention backends course, outside this course's prerequisites, shows how the batch is split).

Lesson 1's intensity formula says what goes wrong. The prefill chunk has thousands of query rows, so it is compute-bound: Tensor Cores are busy and HBM is mostly idle. The decodes have one query row each (4 with GQA), so they are memory-bound: HBM is busy and the Tensor Cores are mostly idle. Run them one after the other and each kernel wastes the resource the other one needs. The POD-Attention paper (Kamath et al., ASPLOS 2025, subtitled Unlocking Full Prefill-Decode Overlap) measured this for Llama 3 8B on A100s: the prefill attention kernel often used under 5% of memory bandwidth, and the decode kernel under 10% of compute.

How much could overlap save? A simplified roofline model (the Roofline course covers it in depth): each kernel takes the larger of its compute time (FLOPs over peak) and its memory time (bytes over bandwidth). Run back to back, the times add. Perfectly overlapped in one launch, the step takes the larger of total compute and total memory. The script uses one layer of Llama 3 8B (32 query heads, 8 KV heads, width 4096, so 4 KiB of K and V per token per layer), attention FLOPs of 4 x context x width per query token as in the GPU basics course, and the H100 figures from lesson 1.

```
# Idealized roofline toy: one layer of Llama 3 8B attention on an H100, BF16
PEAK, BW = 989e12, 3.35e12             # FLOP/s and HBM bytes/s
W, KV, Q = 32 * 128, 2 * 8 * 128 * 2, 32 * 128 * 2  # width; K+V and Q bytes/token

def prefill(chunk, before):            # causal chunk after `before` cached tokens
    keys = chunk * before + chunk * (chunk + 1) // 2
    return 4 * keys * W, 2 * chunk * Q + (before + chunk) * KV

def decode(batch, ctx):
    return batch * 4 * ctx * W, batch * (ctx * KV + 2 * Q)

def us(f, b):                          # (compute time, memory time) in microseconds
    return f / PEAK * 1e6, b / BW * 1e6

for before, ctx in [(0, 1024), (8192, 4096), (0, 4096)]:
    (pc, pm), (dc, dm) = us(*prefill(2048, before)), us(*decode(64, ctx))
    seq = max(pc, pm) + max(dc, dm)    # two kernels, one after the other
    fused = max(pc + dc, pm + dm)      # perfect overlap in one launch
    print(f"chunk@{before} + 64 x {ctx}: prefill {pc:.1f}/{pm:.1f} us, "
          f"decode {dc:.1f}/{dm:.1f} us, {seq:.1f} vs {fused:.1f} us, {seq/fused:.2f}x")
```
*Runs on CPU. Real output, compute/memory times per kernel: chunk at 0 with 64 decodes of 1024 tokens gives 115.2 vs 93.0 us (1.24x); chunk at 8192 with decodes of 4096 gives 633.5 vs 343.4 us (1.85x); chunk at 0 with decodes of 4096 gives 355.6 vs 333.4 us (1.07x). Idealized peaks, not measurements.*

**Animation: One layer: prefill chunk at 8192 plus 64 decodes of 4096 (model)**
1. Two kernels in sequence. The prefill chunk needs 312.7 us of math but only 22.5 us of memory traffic; then the decodes need 320.8 us of memory but 4.3 us of math. The step ends at 633.5 us.
2. One fused launch with perfect overlap: decode KV streams from HBM while prefill tiles keep the Tensor Cores busy. The step takes the larger total, 343.4 us of memory: 1.85x faster in this model.
3. A step with only the 64 decodes: nothing compute-bound to hide, so one launch or two makes no difference. Both take 320.8 us of KV reads.

**Animation: Ideal speedup of one fused launch over two kernels (model)**
1. The gain is largest when the prefill's compute time and the decodes' memory time are similar (1.85x), and small when one side dwarfs the other (1.07x). With no prefill in the batch there is nothing to overlap.

Getting near that ideal is harder than launching both kernels at once. The paper tested the obvious routes in its Section 3. Two CUDA streams, or one kernel whose thread blocks are split between the two jobs, do not guarantee that a prefill CTA and a decode CTA ever share an SM; in its microbenchmark they gained 7% and 3% on average. Splitting warps inside each CTA between the jobs does co-locate them, but a CTA cannot be replaced until its slowest warp finishes (stragglers). Interleaving the two jobs inside each thread did better (13%), but the barriers attention kernels use to coordinate shared-memory loads limit it.

POD's answer is **SM-aware CTA scheduling** inside one kernel. When the hardware places a CTA on an SM, its first thread reads the SM's ID from a hardware register (`%smid`), takes a ticket from that SM's counter with an atomic add, and only then decides whether this CTA does prefill or decode work. A policy maps tickets to jobs: alternate 50:50, or proportional to the batch's ratio of prefill and decode CTAs. If one job's CTAs are all handed out, the CTA switches to the other. Supporting choices from the paper:

- Decode uses a 16-row query tile, the minimum CUTLASS needs for A100 Tensor Core operations, so padded decode rows do not steal Tensor Core time from the co-running prefill.
- 2 CTAs per SM for prefill-heavy batches, 4 otherwise, chosen at run time.
- Each decode CTA is split into one-warp virtual CTAs so both jobs need similar shared memory.
- Prefill KV splits are capped at two waves of CTAs, so they do not flood HBM.

**Animation: SM-aware scheduling: each CTA picks its job after it lands**
1. A batch needs 4 prefill CTAs and 4 decode CTAs; each SM holds 4 CTAs. The hardware places CTAs wherever it likes. Simplified: two SMs, 50:50 policy.
2. A CTA lands on SM 0, reads its SM ID, gets ticket 0 from SM 0's counter and becomes a prefill CTA. The next one on SM 0 gets ticket 1: decode.
3. Whatever order CTAs arrive in, tickets alternate per SM, so every SM ends up running both kinds: Tensor Cores and memory stay busy on each one.
4. Without the ticket step, the hardware could fill SM 0 with prefill CTAs and SM 1 with decode CTAs: the same kernel, but each SM idles one resource again.

Results reported in the paper, on A100s: attention up to 59% faster (28% on average) than separately optimized FlashAttention and FlashInfer prefill and decode kernels, over a thousand hybrid batches; and, integrated into the Sarathi-Serve scheduler, up to 22% higher end-to-end throughput. Gains peaked when most batches were hybrid, and shrank when many steps were decode-only or prefill-only. The paper also measured the shortcut of running decodes through the prefill kernel: with a prefill-sized tile, the padded decode rows waste compute, and that was up to 40% slower at long contexts.

In FlashInfer, POD appears as two wrappers in `flashinfer.pod`. `PODWithPagedKVCacheWrapper` runs a single-request prefill and a batch decode in one launch: `plan()` takes the decode page table, and `run()` takes the prefill's `q_p`, `k_p`, `v_p` and the decode queries `q_d` with the paged cache, returning `(out_p, out_d)`. `BatchPODWithPagedKVCacheWrapper` plans both halves from their own `qo_indptr`, `kv_indptr`, `kv_indices` and `kv_last_page_len`, as below. On the scheduler side, the prefill planner subtracts the CTAs that will be co-located with decode work from its 2-per-SM budget (`num_colocated_ctas` in scheduler.cuh).

```
# Abridged from the BatchPODWithPagedKVCacheWrapper example in the docs. GPU only.
wrapper = flashinfer.BatchPODWithPagedKVCacheWrapper(workspace, "NHD")
wrapper.plan(
    p_qo_indptr, p_kv_indptr, p_kv_indices, p_last_page_len,   # 2 prefills of 2048
    d_qo_indptr, d_kv_indptr, d_kv_indices, d_last_page_len,   # 128 decodes of 2048
    num_qo_heads=64, num_kv_heads=8, head_dim=128, page_size=1,
    q_data_type=torch.bfloat16, kv_data_type=torch.bfloat16)
for layer in range(num_layers):           # one plan serves every layer
    o_p, o_d = wrapper.run(q_p, kv_p, q_d, kv_d, causal_p=True)
# o_p: [4096, 64, 128]   o_d: [128, 64, 128]
```
*Output shapes are from the docs example. Like every wrapper, plan() runs once per step on the CPU and run() once per layer.*

A second route to one launch is **persistent batch attention**: `flashinfer.BatchAttention`, which the docs call a holistic wrapper that fuses paged prefill and paged decode requests into a single kernel launch. Its plan (`TwoStageHolisticPlan` in scheduler.cuh) puts each request in one of two task lists. If its fused query length, query tokens times the GQA group size, is above 16, it goes to a prefill-style list with 128-row query tiles; otherwise to a decode-style list with 16-row tiles. Then lesson 4's machinery runs: KV is cut into chunks (the limit is rounded up to a multiple of 256, and cut by up to half for the prefill-style list because those tiles cost more), and a min-heap hands the work to a fixed grid of 2 persistent CTAs per SM (1 for head dimension 256 or more).

> **warn:** The overlap numbers above are an upper bound from a peak-rate model. Fused CTAs still compete with each other: for Tensor Cores (why POD shrinks decode tiles), HBM bandwidth (why it caps prefill splits) and shared memory (why it splits decode CTAs into one-warp virtual CTAs). And a misconception to drop: "one kernel for the whole batch" is not enough by itself. Pushing decodes through a prefill kernel is one launch too, and the paper found it up to 40% slower at long contexts.

**Predict:** An engine serves a chat workload where new prompts are rare: 95% of steps are decode-only. Should it expect POD to speed up attention in those steps?

*Answer:* No. A decode-only step has no compute-bound work to overlap, so one launch or two costs the same: the decode kernel is limited by KV reads either way (the last timeline scene). POD only helps hybrid steps, which is why the paper's end-to-end gains peaked for workloads where most batches mixed prefill and decode, and shrank when decode-only steps dominated.

**Quiz:** In which batch does fusing prefill and decode attention into one launch help MOST, by the roofline model?
A. 64 decodes of 4K tokens and no prefill
B. One 8K-token prefill chunk at position 32K and 64 decodes of 1K tokens
C. A prefill chunk needing about 300 us of math alongside decodes needing about 300 us of KV reads
D. Any batch, because one launch always halves the time

*Answer:* C. A prefill chunk needing about 300 us of math alongside decodes needing about 300 us of KV reads. Overlap saves at most the smaller of the two kernels' bottleneck times, so it pays most when they are similar: about 1.85x in the lesson's model. A decode-only batch has nothing to hide. A huge prefill dwarfs the decodes (5.0 ms of math against 0.08 ms of reads), so the gain is about 2%. One launch can never beat the larger total of compute or memory.

**Quiz:** Why does POD give decodes a 16-row query tile instead of FlashAttention's usual 64 or 128 rows?
A. A 16-row tile reads less KV from HBM
B. Larger tiles give wrong results for single-token queries
C. Decode CTAs need more shared memory than prefill CTAs
D. Padded decode rows would burn Tensor Core time that the co-running prefill needs

*Answer:* D. Padded decode rows would burn Tensor Core time that the co-running prefill needs. A decode has 1 query row per KV head (a few with GQA), so a 128-row tile is mostly zero padding. Alone, a memory-bound decode kernel barely notices. Fused with a prefill on the same SM, that padded math competes for the Tensor Cores; the paper cut decode compute use to about 10% with 16-row tiles. Results are correct either way, and KV bytes read are the same.

> **key:** Prefill is compute-bound and decode is memory-bound, so a hybrid step run as two kernels idles one resource at a time. POD fuses them in one launch and makes every SM run both kinds of CTA; FlashInfer ships it as POD wrappers, and BatchAttention reaches one launch with a persistent, load-balanced work list.

## Lesson 6: Tile sizes, GQA head fusion and JIT attention variants

FlashInfer's kernels come from CUDA/CUTLASS templates (CUTLASS is NVIDIA's open-source C++ template library for matrix-multiply kernels): the FlashAttention-2 algorithm for GPUs up to Ada (sm89, CUDA's name for compute capability 8.9, the generation of the L4 and L40) and FlashAttention-3 on Hopper, per the paper. A classic FlashAttention-2 (FA2) kernel uses one tile shape such as $(128, 64)$ (query rows by KV columns), ideal for prefill but wasteful for decode, where a request has 1 query row.

So FlashInfer compiles FA2 kernels for several tile sizes, and the paper's heuristic picks one per batch from query tiles $\{1, 16, 32, 64, 128\}$ times KV tiles $\{32, 64, 128\}$: the smallest query tile at least as large as the average (fused) query length, then a KV tile sized for occupancy (how many thread blocks fit on an SM at once, which lets the SM hide memory waits) under register and shared-memory limits. Today's batch-prefill code uses a coarser query menu of 16, 64 or 128 rows (1 is the separate decode kernel), and a worked KV-tile choice from the source follows the quiz below. Query tile 1 uses CUDA cores (the ordinary scalar arithmetic units) because a Tensor Core MMA (matrix multiply-accumulate) instruction needs at least 16 rows; FA3 tiles are multiples of 64 to fit Hopper's warpgroup matrix multiply-accumulate instruction, which a group of 4 warps issues together and whose tile is 64 rows tall.

What is a "fused" query length? Appendix A describes **head-group fusion** for GQA. Instead of one thread block per query head, FlashInfer maps one KV head to a thread block and stacks that group's query heads into the row dimension. A decode step with group size $g = 8$ therefore looks like a query of 8 rows against one KV stream: each KV tile is loaded into shared memory once and used by all 8 heads. A request has several query tokens in one step during chunked prefill, or in speculative decoding, where a small draft model proposes a few tokens and the large model checks them all in one pass.

**Animation: Head-group fusion: one KV head, its 4 query heads, 2 query tokens**
1. GQA with $g = 4$ query heads per KV head and 2 new query tokens (for example a speculative-decoding step). Simplified: the exact row order is an implementation detail.
2. Fused, this is one block of $2 \cdot 4 = 8$ query rows that all read the same KV head. The tile rule picks query tile 16, the smallest one of at least 8, which can run on Tensor Cores.
3. Without fusion each head would be a separate 2-row problem: query tile 16 would be 7/8 empty, and the KV head would be loaded 4 times.

**Quiz:** A batch has average query length 3 per request and GQA group size 8. Which query tile size does the paper's heuristic choose?
A. 32, the smallest tile of at least 3 x 8 = 24 rows
B. 1, because it is mostly decode
C. 16, the smallest Tensor Core tile
D. 128, the prefill default

*Answer:* A. 32, the smallest tile of at least 3 x 8 = 24 rows. With head-group fusion the effective query length is $3 \cdot 8 = 24$ rows. The rule takes the smallest tile meeting or exceeding it among 1, 16, 32, 64, 128, which is 32. Choosing 16 would need two tiles; 128 would waste most of the rows. (The current source buckets FA2 batch prefill into 16, 64 or 128 rows, so it would pick 64.)

**One KV tile choice, computed.** The FA2 prefill dispatch in FlashInfer's source (`prefill.cuh` at commit `e2d163f`) picks the KV tile from shared memory and a register rule. Take head dimension 128 in FP16, query tile 64, on an A100 (164 KB of shared memory per SM, 163 KB per block, from the CUDA guide). That kernel runs 4 warps along the query rows, so each warp owns one 16-row query fragment.

1. Fixed cost: the Q tile, $64 \cdot 128 \cdot 2$ B = 16 KiB.
2. Each 16-row step of KV tile adds K and V rows: $16 \cdot (128 + 128) \cdot 2$ B = 8 KiB.
3. If two CTAs with the smallest tile fit on one SM ($2 \cdot 24$ KiB, yes), aim for 2 CTAs per SM, so each gets half: 83,968 B.
4. Steps that fit: $(83968 - 16384)/8192 = 8.25$, so 8.
5. Register cap: 8 steps divided by query fragments per warp (1), which keeps the score accumulator at $1 \cdot 8 \cdot 8 = 64$ FP32 registers per thread; the output accumulator takes another 64.
6. Take the smaller cap, round down to 8, 4, 2 or 1: 8 steps, a KV tile of 128 rows, 80 KiB per CTA.

```
# FA2 KV-tile rule from FlashInfer's prefill.cuh, head_dim 128, FP16, A100
SM, OPTIN, D, B = 164 * 1024, 163 * 1024, 128, 2   # smem per SM, per block

def pick(cta_q):
    warps_q = 4 if cta_q > 16 else 1               # warps along query rows
    warps_kv = 4 // warps_q                        # warps along KV rows
    mma_q = 2 if cta_q > 64 else 1                 # 16-row Q fragments per warp
    fixed = cta_q * D * B                          # Q tile in shared memory
    step = (D + D) * 16 * warps_kv * B             # K and V for 16 more KV rows
    ctas = 2 if SM >= 2 * (fixed + step) else 1    # aim for 2 CTAs per SM
    budget = min(SM // ctas, OPTIN)
    n = min((budget - fixed) // step, 8 // mma_q)  # smem cap, register cap
    n = max(x for x in (8, 4, 2, 1) if x <= n)
    return ctas, budget, n * warps_kv * 16, fixed + n * step

for cta_q in (16, 64, 128):
    ctas, budget, kv, smem = pick(cta_q)
    print(f"q tile {cta_q}: {ctas} CTAs/SM, budget {budget} B, KV tile {kv}, smem {smem} B")
for kv in (32, 64, 128):                           # q tile 64, by smem alone
    smem = 64 * D * B + kv * (D + D) * B
    print(f"KV tile {kv}: {smem} B per CTA, {SM // smem} CTAs fit per SM")
```
*Runs on CPU. Real output: q tile 16 gives KV tile 128; q tile 64 gives KV tile 128 at 81,920 B; q tile 128 gives KV tile 64 (2 query fragments per warp halve the register cap); KV tiles 32, 64, 128 at q tile 64 need 32,768, 49,152 and 81,920 B, so 5, 3 and 2 CTAs fit per SM by shared memory alone.*

**Animation: Query tile 64, head dim 128, FP16 on an A100**
1. By shared memory alone: 32 KiB, 48 KiB and 80 KiB per CTA, so 5, 3 or 2 CTAs fit in the SM's 164 KB. Smaller tiles allow more resident CTAs.
2. The rule does not chase the largest CTA count. It fixes 2 CTAs per SM, then spends that budget on the largest KV tile that fits: 128 rows. Each CTA then walks the KV sequence in a quarter as many steps as with tile 32.

The second customization axis is the attention **variant**. It is inspired by FlexAttention, a PyTorch API where you write the score change as a small Python function and the compiler generates a fused attention kernel in Triton (OpenAI's Python-based language for GPU kernels). A FlashInfer variant is a small class of CUDA functors (C++ objects that are called like functions) that the JIT compiler pastes into the kernel template:

- `QueryTransform`, `KeyTransform`, `ValueTransform`: applied to Q, K, V before attention (fuse RoPE, normalization or a projection).
- `LogitsTransform` and `LogitsMask`: modify or mask scores before softmax (soft-cap; ALiBi, attention with linear biases, which adds to each score a penalty proportional to the query and key distance with a fixed slope per head; sliding window; custom masks). Soft-capping replaces each score $x$ with $c \tanh(x/c)$ for a cap $c$.
- `OutputTransform`: applied to the output.
- A `use_softmax` flag, so even non-softmax attention such as FlashSigmoid (which applies a sigmoid to each score instead of a softmax over the row) fits.

The paper summarizes the design space as $f_{epilogue}(\mathrm{scan}(f_{logits}(f_q(Q)\, f_k(K)))\, f_v(V))$. Read it from the inside out: transform Q and K and multiply them into scores, apply the logits transform, run scan over each row of scores (softmax by default), multiply by the transformed values, and finish with the epilogue, which is the output transform.

**Animation: A logits soft-cap variant inside the kernel (sketch)**
1. The variant is a C++ class given to the JIT compiler as a code string, in the style of the paper's Figure 5. Extra parameters such as cap become kernel arguments.
2. The constructor runs once per thread block and copies parameters into registers.
3. The generated kernel calls LogitsTransform on every score in its register tile. A score of 10 becomes $30\tanh(1/3) = 9.645$: small scores barely change.
4. A score of 50 becomes 27.933 and 100 becomes 29.924: large scores are squashed below 30, so one key cannot dominate. Then the usual online softmax runs.

$$
\mathrm{softcap}(x) = c\cdot\tanh(x/c)
$$
*The soft-cap formula from the FlashInfer decode docs (used by Gemma-2 and Grok). tanh is close to its input near 0 and flattens out at 1, so small scores pass almost unchanged and no score can exceed $c$ in size. Also built in as plan()'s logits_soft_cap.*

Fusion is where variants pay off. The paper's StreamingLLM case study shows it. StreamingLLM lets a model generate past its trained length by keeping the first 4 tokens (attention sinks) plus a window of recent tokens; it caches keys before rotation and applies RoPE to them at their positions within the cache at every decoding step. FlashInfer fused RoPE into attention with about 20 extra lines of query/key transform, cutting end-to-end inter-token latency by 28 to 30% and reaching 1.6 to 3.7x higher bandwidth utilization than separate RoPE plus attention kernels. On H100 it also reports higher TFLOPs/s than FlexAttention for causal, soft-cap and ALiBi variants, which it credits to warp specialization (some warps only load data while others only compute), TMA and register-level control that Triton did not fully expose.

JIT has a cost: kernels compile on first use and are cached. The 0.2 release reports all kernels for Llama models JIT-compile in about 15 seconds on server CPUs, and the README offers optional `flashinfer-cubin` (a cubin is a compiled CUDA binary) and `flashinfer-jit-cache` packages with prebuilt kernels. Kernels are also generated per data type: Appendix F describes FP8 KV-cache kernels that keep queries and outputs in FP16 and convert KV on the fly; in the API you pass `kv_data_type` to plan() and optional `k_scale` and `v_scale` to run().

Where it stands and what it does not do:

- In SGLang on H100 the paper reports 29 to 69% lower inter-token latency than SGLang's Triton backend.
- In vLLM, FP8 KV cache gained about 13% ITL, but BF16 saw small regressions from host-side Python overhead in the integration (Appendix G.4).
- The paper's kernels are forward-only; training would need customizable backward templates.
- Wrappers take a `backend` argument when constructed. The default `"auto"` picks by GPU, features and batch shape: in the current source the paged prefill wrapper takes FA3 on Hopper when the variant and head dims are supported (FA2 when no request has more than 64 query tokens) and FA2 otherwise, and on newer GPUs it can resolve to further implementations from the docs (for example kernels from cuDNN, NVIDIA's deep neural network library, and from TensorRT-LLM, NVIDIA's LLM inference library). To pin one, name it, as in the code below.

```
# Pin the FA2 template instead of letting "auto" choose (GPU only)
prefill = flashinfer.BatchPrefillWithPagedKVCacheWrapper(
    workspace, "NHD", backend="fa2")
prefill.plan(qo_indptr, kv_page_indptr, kv_page_indices, kv_last_page_len,
             num_qo_heads, num_kv_heads, head_dim, page_size, causal=True)
```
*Pinning helps when you compare backends or need identical numerics across GPU generations. backend is a constructor argument, not a plan() argument.*

> **key:** The paper's design in one line: one block-sparse view of every KV layout, attention states merged exactly so work can be split and composed freely, a per-step plan that balances skewed lengths while staying CUDA-graph friendly, and a JIT template so new variants get fused kernels instead of new libraries.

**Quiz:** You want attention with RoPE applied inside the kernel (instead of a separate RoPE pass that writes rotated Q and K to HBM). Which variant hooks do you implement?
A. LogitsMask
B. OutputTransform
C. QueryTransform and KeyTransform
D. ValueTransform only

*Answer:* C. QueryTransform and KeyTransform. RoPE rotates query and key vectors before their dot product, which is exactly what the query and key transform functors are for. The paper uses them for fused RoPE in StreamingLLM. A mask or output hook acts too late, and values are not rotated.

**Quiz:** Why does FlashInfer pick a different query tile for decode than for long prefill instead of always using a large one?
A. Large tiles give wrong results for decode
B. A decode query has few rows, so a 128-row tile would be mostly padding and waste compute and shared memory
C. Small tiles have higher arithmetic intensity
D. Tile size must equal the page size

*Answer:* B. A decode query has few rows, so a 128-row tile would be mostly padding and waste compute and shared memory. Tile size affects efficiency, not correctness. With 1 to a few fused rows per request, a 128-row tile spends almost all of its work on empty rows. The paper notes the usual FA2 tile is good for prefill on A100 but inefficient for decode. Page size is independent of the query tile.

## Lesson 7: MLA in FlashInfer: attention over a compressed latent cache

Take one decode token in one layer of DeepSeek-V2 (DeepSeek-V3 keeps the same attention shape). It has 128 query heads, yet the cache row it reads for each past token is just 576 numbers, shared by every head. That is **multi-head latent attention (MLA)**, introduced in DeepSeek-V2. In one sentence (the optional Multi-head latent attention course, outside this course's prerequisites, derives it): each token stores a 512-wide compressed latent $c$ plus a 64-wide rotary key part $k^R$, and at decode time each head's key up-projection is folded into its query (**absorption**), so the heads score directly against the latent instead of rebuilding per-head keys.

$$
s_{t,j,i} = \big[\,W^{UK\top}_i q^C_{t,i}\,;\; q^R_{t,i}\,\big] \cdot \big[\,c_j\,;\; k^R_j\,\big], \qquad o_{t,i} = W^{UV}_i \sum_j a_{t,j,i}\, c_j
$$
*Query token $t$, head $i$, past token $j$: $q^C$ is the 128-wide content query, $q^R$ the 64-wide rotary query, and $W^{UK}_i$, $W^{UV}_i$ the head's key and value up-projections. The score is a 576-wide dot product; the output mixes 512-wide latents with softmax weights $a$, then up-projects once.*

Look at it as a kernel would. All 128 query heads read the **same** rows $[c_j; k^R_j]$: that is multi-query attention (one KV head) with a 576-wide key and a 512-wide value, and the value is simply the first 512 columns of the key row. In lesson 6's terms this is head-group fusion with $g = 128$: a single decode token already supplies 128 query rows that share every KV tile, enough to fill Tensor Core tiles. And by lesson 1's formula, intensity grows with $g$, so MLA decode sits far above ordinary GQA decode (when all 128 heads run on one GPU; with 8-way tensor parallelism each GPU holds 16 heads, and intensity drops to about 30).

```
# Decode attention, one layer, BF16 (2 bytes per element)
mla = (512 + 64) * 2            # MLA row: latent + RoPE key, shared by all heads
gqa = 2 * 8 * 128 * 2           # Llama 3 8B: K and V, 8 KV heads of dim 128
mha = 2 * 128 * 128 * 2         # 128 heads of dim 128 stored as plain MHA
print("bytes per token per layer:", mha, gqa, mla)

def intensity(rows, k_elems, v_elems, bytes_read):
    # FLOPs per cached token / bytes read for it (2 FLOPs per multiply-add)
    return 2 * rows * (k_elems + v_elems) / bytes_read

print("MHA", intensity(1, 128, 128, 2 * 128 * 2))           # 1 query row per KV head
print("GQA g=4", intensity(4, 128, 128, 2 * 128 * 2))
for s_q in (1, 2):                                          # query tokens per request
    print(f"MLA s_q={s_q}", round(intensity(128 * s_q, 576, 512, mla), 1))
print("H100 ridge", round(989e12 / 3.35e12, 1))
print("64 requests x 4096 tokens, MiB per layer:", 64 * 4096 * mla / 2**20, 64 * 4096 * gqa / 2**20)
```
*Runs on CPU. Real output: 65536, 4096 and 1152 bytes per token per layer; intensity 1.0 for MHA, 4.0 for GQA with g = 4, 241.8 and 483.6 for MLA with 1 and 2 query tokens per request; H100 ridge 295.2; 288.0 vs 1024.0 MiB per layer for 64 requests of 4,096 tokens.*

**Animation: KV cache bytes per token per layer (BF16)**
1. Storing 128 heads' keys and values as plain MHA would take 65,536 bytes per token per layer. Llama 3 8B's GQA with 8 KV heads takes 4,096 (the 128 KiB per token over 32 layers used across these courses).
2. MLA stores one 576-wide row: 1,152 bytes, 57x less than the MHA shape and 3.6x less than Llama 3 8B's GQA, even though it serves 128 query heads. 64 requests of 4,096 tokens read 288 MiB per layer instead of 1 GiB.

$$
I_{\text{MLA}} \approx \frac{2\,h_q s_q\,(576 + 512)}{2 \cdot 576} = 1.89\, h_q s_q \;=\; 241.8 \quad (h_q = 128,\ s_q = 1)
$$
*FLOPs per cached token over bytes read for it, in BF16: every one of the $h_q s_q$ query rows does a 576-wide score and a 512-wide mix (2 FLOPs per multiply-add), while the 576-element row is read once. Same count as the MLA course (it uses FlashMLA's H800 ridge of 258, not the H100's 295).*

**Animation: Decode attention intensity, FLOPs per byte (BF16)**
1. Plain MHA decode does about 1 FLOP per byte and GQA with $g = 4$ about 4: both far below the H100 ridge of 295, deep in memory-bound territory (lesson 1).
2. MLA decode with 128 heads reaches 242 FLOPs per byte, close to the ridge. With 2 query tokens per request, as in speculative decoding or multi-token prediction (MTP), it reaches 484 and becomes compute-bound.

**Animation: The absorbed MLA decode path inside one kernel**
1. Before attention, each head's query is multiplied by its absorbed key projection, giving q_nope (512 wide; nope means no positional encoding), while the rotated 64-wide part q_pe passes through as is. This happens outside the attention kernel.
2. The kernel scores all 128 heads against the shared ckv and kpe pages. Each page tile is loaded into shared memory once and used by every head.
3. Softmax weights then mix the same ckv rows again, now as values: K and V are the same data. The 512-wide result per head leaves the kernel, and the up-projection to the model width happens afterwards.

**Page layout.** FlashInfer's KV-layout tutorial stores the MLA cache as one paged tensor of shape `(max_num_pages, page_size, 512 + 64)` and slices it into `ckv` (compressed key/value, the first 512 columns) and `kpe` (key with positional encoding, the last 64) without copying. There is no head dimension, so the NHD versus HND choice from lesson 2 disappears. The page table itself is unchanged: `kv_indptr` and `kv_indices` exactly as before.

**The wrapper.** `flashinfer.mla.BatchMLAPagedAttentionWrapper` is meant for decode and incremental prefill with the absorbed form, per its docs; a long prompt's prefill uses the non-absorbed form through the regular prefill wrapper, because absorption trades fewer bytes for more FLOPs (the MLA course computes the crossover). Its `plan()` takes the page table in CSR form with one change: per-request lengths `kv_len` in tokens instead of `kv_last_page_len` (they carry the same information: last page length is $(\text{len} - 1) \bmod \text{page\_size} + 1$). It also takes `num_heads`, `head_dim_ckv=512`, `head_dim_kpe=64`, `page_size`, `causal` and `sm_scale`. `run()` takes `query=(q_nope, q_pe)` and `kv_cache=(ckv, kpe)`.

```
# Following FlashInfer's MLA test (tests/attention/test_deepseek_mla.py). GPU only.
sm_scale = 1.0 / ((128 + 64) ** 0.5)   # head dim BEFORE absorption, not 576
wrapper = flashinfer.mla.BatchMLAPagedAttentionWrapper(workspace, backend="auto")
wrapper.plan(
    metadata=flashinfer.mla.MLAPlanMetadata.csr(q_indptr, kv_indptr, kv_indices, kv_lens),
    num_heads=128, head_dim_ckv=512, head_dim_kpe=64, page_size=64,
    causal=False, sm_scale=sm_scale,
    q_data_type=torch.bfloat16, kv_data_type=torch.bfloat16,
    query_layout="split", kv_cache_layout="split", lse_mode="base2")
o, lse = wrapper.run(query=(q_nope, q_pe), kv_cache=(ckv, kpe), return_lse=True)
# q_nope: [tokens, 128, 512]  q_pe: [tokens, 128, 64]
# ckv: [pages, page_size, 512]  kpe: [pages, page_size, 64]   o: [tokens, 128, 512]
```
*Keyword arguments as in the test at commit e2d163f; the wrapper source deprecates the older flat plan(qo_indptr, kv_indptr, ...) form with a DeprecationWarning. With `lse_mode="base2"`, as here, the LSE comes back in base 2, so it merges with other FlashInfer states.*

> **warn:** A classic bug: setting `sm_scale` to $1/\sqrt{576}$ because the kernel's dot products are 576 wide. Absorption only regroups the original product $q^C \cdot k^C + q^R \cdot k^R$, whose head dimension was $128 + 64 = 192$, so the scale stays $1/\sqrt{192}$. FlashInfer's own test comments it as the head dimension before matrix absorption. Models with YaRN long-context scaling, such as DeepSeek-V3, also multiply this by the YaRN mscale squared (about 1.87), so take the scale from the model's config rather than hard-coding it.

Everything else from this course carries over. The plan runs once per step and serves all layers, the states can be split and merged with lesson 3's operator, and the wrapper accepts `use_cuda_graph=True` with caller-owned index buffers. The `backend` argument chooses among several MLA implementations (FA2 and FA3 templates among them); `"auto"` picks by architecture, as in lesson 6.

**Quiz:** An MLA decode step (128 heads, all on one H100) serves 2 query tokens per request, as with speculative decoding. Using the lesson's model, which statement is right?
A. Intensity is about 484 FLOPs per byte, above the ridge of 295, so attention is now compute-bound
B. Intensity stays near 1, because decode attention is always memory-bound
C. Intensity doubles to about 8, as for GQA with two query tokens
D. Intensity cannot change, because the KV cache is the same size

*Answer:* A. Intensity is about 484 FLOPs per byte, above the ridge of 295, so attention is now compute-bound. Each cached 576-element row is used by $h_q s_q = 256$ query rows, so intensity is $1.89 \cdot 256 \approx 484$. That is above the H100 ridge, so math, not KV reads, limits the kernel. GQA with $g = 4$ and 2 tokens would reach only 8. The cache size is the same, but it is reused by more rows.

**Quiz:** Why does MLA decode reach so much higher intensity than Llama 3 8B's GQA decode?
A. MLA stores the cache in FP8
B. All 128 query heads share one cached row, so each byte read serves 128 rows instead of 4
C. MLA decode skips the softmax
D. The 576-wide rows fit in L2 cache

*Answer:* B. All 128 query heads share one cached row, so each byte read serves 128 rows instead of 4. Intensity counts how many query rows use each loaded byte. GQA with 8 KV heads shares each KV row among $g = 4$ query heads; absorbed MLA is shaped like multi-query attention, so all 128 heads share one row. Precision is BF16 in this count, the softmax is still computed, and a long cache does not fit in L2.

> **key:** Absorbed MLA is multi-query attention over a 576-wide shared row: 1,152 bytes per token per layer and 128 query rows per byte. FlashInfer serves it with the same page table, plan/run and merge machinery, through BatchMLAPagedAttentionWrapper with separate ckv and kpe pages.

## Lesson 8: Beyond attention: sorting-free top-k and top-p sampling

After the last layer, every request needs one sampled token. Take a toy vocabulary of 6 tokens with probabilities 0.04, 0.30, 0.12, 0.24, 0.20, 0.10 and top-p 0.8. Recall top-p (the Build a GPT course covers it): keep the smallest set of most likely tokens whose total reaches $p$, renormalize, sample. Sorted, the running total goes 0.30, 0.54, 0.74, 0.86, so tokens 1, 3, 4 and 2 survive with mass 0.86, and token 1 is drawn with probability $0.30/0.86 = 0.349$.

The textbook implementation does exactly that on the GPU: sort the whole row, take a cumulative sum, mask everything past the cut, and scatter the result back to vocabulary order. FlashInfer's sampling blog (March 2025) quotes vLLM's code for it and points out the cost: a full sort of a row as long as the vocabulary, often 128K entries or more, for every request at every step, spread over several kernel launches. Replacing it, the blog reports, cut overall sampling time by more than 50% for three models served by vLLM on one H100.

```
# Sort-based top-p, the pattern FlashInfer replaces (abridged from vLLM code quoted in the blog)
logits_sort, idx = logits.sort(dim=-1, descending=False)     # full sort
probs_sum = logits_sort.softmax(dim=-1).cumsum(dim=-1)
mask = probs_sum <= 1 - p.unsqueeze(dim=1)                   # the low tail
mask[:, -1] = False                                          # keep at least one
logits_sort.masked_fill_(mask, -float("inf"))
logits = torch.empty_like(logits_sort).scatter_(-1, idx, logits_sort)  # unsort
```
*Illustrative, not run. Each line is at least one pass over the vocabulary, and the sort dominates.*

Step one needs no sort: **inverse transform sampling**. Draw $u$ uniformly from $[0, 1)$, walk the vocabulary in its natural order adding up probabilities, and return the first token where the running sum passes $u$. On the GPU one thread block handles one row; it sums chunks (for example 1,024 threads x 4 values) with the block reduce and scan primitives of CUB (NVIDIA's library of CUDA parallel building blocks), skips whole chunks whose sum does not reach $u$, and stops early once it has. That samples from the **full** distribution. Filtering is step two.

The trick is a test that needs no sort. Token $j$ belongs to the top-p set exactly when the tokens **more likely than it** hold less than $p$ of the mass: $\sum_{i:\,p_i > p_j} p_i < p$. Token 2 ($p = 0.12$): above it lie 0.30, 0.24 and 0.20, total 0.74, less than 0.8, so it is in. Token 5 ($p = 0.10$): above it lie 0.86, so it is out. One pass computes that sum.

So: sample a token, test it, and if it fails, every token with probability at or below it fails too. Raise a floor called the **pivot** to its probability, and sample again among tokens above the floor only. That is rejection sampling, and the whole loop runs inside one kernel. Top-k uses the same loop with a count instead of a mass: accept $j$ when fewer than $k$ tokens are more likely.

**Dual-pivot rejection sampling** (FlashInfer 0.2.3) bounds the rounds. Keep a range: `low`, known to fail, and `high`, known to pass. Each round samples among tokens above `low` (with $u$ scaled by $q$, the mass above `low`), sets pivot 0 to the drawn token's probability and pivot 1 to the midpoint of pivot 0 and `high`, and tests both in one pass:

1. Pivot 0 passes: accept the token.
2. Pivot 0 fails, pivot 1 passes: the new range is (pivot 0, pivot 1).
3. Both fail: the new range is (pivot 1, `high`).

Each failed round at least halves the range, so the number of rounds is $O(\log(1/\epsilon))$ for floating point precision $\epsilon$. The blog initializes `high` to the largest probability; the kernel at commit `e2d163f` starts it at 1. Samples stay exact, but the worst-case bound loosens: the first rounds that pass pivot 1 only pull `high` down from 1 toward the largest probability.

**Animation: The top-p rejection loop on the toy row (FlashInfer kernel logic)**
1. Round 1: no floor yet, $q = 1$. The uniform draw 0.03 lands on token 0 (it is first in vocabulary order and has 0.04).
2. Pivot 0 is 0.04 and the mass above it is 0.96, not below 0.8: reject. Pivot 1 is 0.52, with nothing above it: that passes, so case 2 shrinks the range to (0.04, 0.52).
3. Round 2: draw 0.95, scaled by $q = 0.96$ to 0.912. Skipping token 0, the running sum passes 0.912 at token 5 (0.10). Mass above 0.10 is 0.86: reject. Pivot 1 = 0.31 passes, so the range becomes (0.10, 0.31).
4. Round 3: draw 0.50, scaled to 0.43, lands on token 3 (0.24). Mass above it is 0.30 < 0.8: accept token 3. Three rounds, and no sort anywhere.

**Animation: The floor rises; tokens at or below it leave the race**
1. Round 1: all 6 tokens are eligible. The draw picks t0, the least likely, and the test rejects it.
2. Round 2: floor 0.04 removes t0; we sample among 0.96 of the mass. The draw picks t5 (0.10), which also fails.
3. Round 3: floor 0.10 removes t5 too. Every remaining token is in the top-p set, so any draw now passes; this one is t3.
4. The distribution the sampler produces: the top-p set renormalized by 0.86 (0.349, 0.140, 0.279, 0.233), exactly the sort-based answer, as the script below checks.

```
from fractions import Fraction as F
p = [F(x, 100) for x in (4, 30, 12, 24, 20, 10)]
TOP_P = F(8, 10)
above = lambda x: sum(v for v in p if v > x)  # mass above x

def draw(u, low):  # inverse CDF over p > low
    acc = 0
    for i, v in enumerate(p):
        if v > low:
            acc += v
            if acc > u: return i

def step(j, low, high):  # one dual-pivot round
    piv0, piv1 = p[j], (p[j] + high) / 2
    if above(piv0) < TOP_P: return None                 # accept j
    if above(piv1) < TOP_P: return piv0, piv1, above(piv0)
    return piv1, high, above(piv1)

low, high, q = F(0), F(1), F(1)
for x in (F(3, 100), F(95, 100), F(50, 100)):
    j = draw(x * q, low)
    nxt = step(j, low, high)
    print(f"low {float(low):.2f} high {float(high):.2f}: token {j}",
          "accepted" if nxt is None else "rejected")
    if nxt is None: break
    low, high, q = nxt

def dist(low=F(0), high=F(1)):  # exact, by enumeration
    out = [F(0)] * len(p)
    for j, v in enumerate(p):
        if v <= low: continue
        nxt = step(j, low, high)
        if nxt is None: out[j] += v / above(low); continue
        sub = dist(nxt[0], nxt[1])
        out = [o + v / above(low) * s for o, s in zip(out, sub)]
    return out

keep, c = [], 0                       # textbook top-p: sort, then cut
for j in sorted(range(6), key=lambda i: -p[i]):
    if c >= TOP_P: break
    keep.append(j); c += p[j]
ref = [p[j] / c if j in keep else 0 for j in range(6)]
print([round(float(x), 4) for x in dist()], dist() == ref)
```
*Runs on CPU with exact fractions. Real output: token 0 rejected, token 5 rejected, token 3 accepted; then [0.0, 0.3488, 0.1395, 0.2791, 0.2326, 0.0] True. dist() sums over every possible draw sequence, so True means the rejection sampler's output distribution equals the sort-based one exactly.*

Why is the output distribution exact, not approximate? The blog proves it for top-k (top-p is the same argument). Let $T$ be the set to keep and $Z$ its mass. Whatever the current floor, it sits below every token of $T$, because the floor only ever rises to probabilities of rejected tokens or to midpoints that failed. A round draws a token of $T$ in proportion to its probability, or draws a rejected token and starts over with fewer outsiders. Rejected draws never change the relative odds among tokens of $T$, so the token finally returned is $j$ with probability $p_j / Z$. The script checks this by enumerating every path.

Why are rounds few? A round fails only when the draw lands outside the set, and the chance of that is the outsiders' share of the mass still above the floor: 0.14 in round 1 of the toy. Enumerating every path of the toy gives 1.144 rounds on average. Real distributions are peaked, so the outside mass is usually small too, and the dual pivot caps the bad cases. Each round is two passes over the row (a sampling pass that stops early and a pass that sums above both pivots), against a sort plus several full passes.

The API lives in `flashinfer.sampling`: `top_p_sampling_from_probs`, `top_k_sampling_from_probs`, `min_p_sampling_from_probs` (min-p keeps tokens whose probability is at least min_p times the largest), and `top_k_top_p_sampling_from_logits` for the common combination, with `filter_apply_order` either `"top_k_first"` (top-k, then top-p within it) or `"joint"` (both tests in every round). `top_p_renorm_probs` and `top_k_renorm_probs` return the filtered, renormalized distribution instead of a sample, for composing filters. `chain_speculative_sampling` verifies draft tokens with a different rejection test (accept a draft token when a uniform draw falls below the target-to-draft probability ratio) (the optional Speculative decoding course, outside this course's prerequisites, covers the method).

```
# GPU only.
logits = model_output[:, -1, :]                  # [batch, vocab]
seed = torch.tensor([1234], dtype=torch.int64, device="cuda")
offset = torch.tensor([0], dtype=torch.int64, device="cuda")
tokens = flashinfer.sampling.top_k_top_p_sampling_from_logits(
    logits, top_k=50, top_p=0.9, filter_apply_order="top_k_first",
    seed=seed, offset=offset)                    # tensors keep it CUDA-graph safe
# docs: you must update seed or offset between calls yourself
```
*Per the docs, top_k and top_p may be scalars or per-request tensors, deterministic defaults to True, and seed and offset must be tensors for CUDA graph capture.*

> **warn:** Two traps from the blog and docs. Floating-point prefix sums computed in parallel are not guaranteed to be monotonic even for non-negative inputs, so a naive kernel can return an invalid token; FlashInfer handles this explicitly. And a fixed seed does not make a sample independent of batch position: the docs note that the output row index feeds the random stream, so moving a request to another slot changes its draw.

Sampling is one of several non-attention kernel families in the library now. A quick tour of the docs: [normalization](https://docs.flashinfer.ai/api/norm.html) (RMSNorm, fused add plus RMSNorm), RoPE, appending new K and V into the paged cache, [GEMM](https://docs.flashinfer.ai/api/gemm.html) in BF16, FP8 and FP4, [fused mixture-of-experts layers](https://docs.flashinfer.ai/api/fused_moe.html) with several backends, and [communication](https://docs.flashinfer.ai/api/comm.html) such as all-reduce over CUDA IPC buffers. The list changes fast; the docs are the current reference.

**Predict:** Set top_p to 1.0 on the toy row. How many rounds does the rejection loop take, and which distribution does it sample from?

*Answer:* Always exactly one round, from the full distribution. A token is accepted when the mass strictly above it is below 1.0, and that mass is at most $1 - p_j$, which is below 1 for any token with nonzero probability. So the first draw always passes and the kernel reduces to plain inverse transform sampling.

**Quiz:** On the toy row with top-p 0.8, which first-round draws get rejected?
A. Only draws of token 0
B. Draws of tokens 2 and 5, the two smallest in the kept set
C. Draws of token 1, since it alone holds less than 0.8
D. Draws of tokens 0 and 5: the 0.14 of mass outside the top-p set

*Answer:* D. Draws of tokens 0 and 5: the 0.14 of mass outside the top-p set. A token passes when the mass of more likely tokens is below 0.8. Token 0 has 0.96 above it and token 5 has 0.86, so both fail; token 2 has 0.74 above it and passes. The rejected mass is $0.04 + 0.10 = 0.14$, the chance round 1 fails. Token 1 is the most likely and always passes.

**Quiz:** Why can't the sampler skip the rejection loop and just accept the first inverse-transform draw?
A. Because inverse transform sampling needs sorted probabilities
B. Because the first draw comes from the full distribution, so tokens outside the top-p set would sometimes be returned
C. Because the first draw is not random until the pivot is set
D. Because GPUs cannot compute prefix sums in one pass

*Answer:* B. Because the first draw comes from the full distribution, so tokens outside the top-p set would sometimes be returned. Inverse transform sampling over the unsorted row is correct for the full distribution, which includes the tail that top-p must exclude: token 0 would come out 4% of the time. The test plus resampling above a rising floor removes exactly those outcomes while keeping the relative odds of the tokens that remain.

> **key:** Top-p and top-k need no sort. Sample with an inverse CDF in vocabulary order, test the draw by summing the mass above it, and on failure resample above a rising floor. The result is exactly the filtered distribution, usually in one or two rounds, all inside one kernel.

## Sources

- [Ye et al., FlashInfer: Efficient and Customizable Attention Engine for LLM Inference Serving (MLSys 2025)](https://arxiv.org/abs/2501.01005)
- [FlashInfer docs: KV-Cache Layout in FlashInfer](https://docs.flashinfer.ai/tutorials/kv_layout.html)
- [FlashInfer docs: Attention States and Recursive Attention](https://docs.flashinfer.ai/tutorials/recursive_attention.html)
- [FlashInfer docs: attention kernels API (BatchDecode/BatchPrefill wrappers)](https://docs.flashinfer.ai/api/attention.html)
- [FlashInfer docs: cascade attention API](https://docs.flashinfer.ai/api/cascade.html)
- [FlashInfer blog: Cascade Inference (Feb 2024)](https://flashinfer.ai/2024/02/02/cascade-inference.html)
- [FlashInfer blog: FlashInfer 0.2 release (Dec 2024)](https://flashinfer.ai/2024/12/16/flashinfer-v02-release.html)
- [flashinfer-ai/flashinfer on GitHub](https://github.com/flashinfer-ai/flashinfer)
- [FlashInfer scheduler source, scheduler.cuh (commit e2d163f)](https://github.com/flashinfer-ai/flashinfer/blob/e2d163fb3d46dfe251feba5b6652a08871f4a0b8/include/flashinfer/attention/scheduler.cuh)
- [Kamath et al., POD-Attention: Unlocking Full Prefill-Decode Overlap for Faster LLM Inference (ASPLOS 2025)](https://arxiv.org/abs/2410.18038)
- [FlashInfer docs: POD attention API (flashinfer.pod)](https://docs.flashinfer.ai/api/pod.html)
- [FlashInfer docs: block-sparse attention API (flashinfer.sparse)](https://docs.flashinfer.ai/api/sparse.html)
- [DeepSeek-AI, DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model](https://arxiv.org/abs/2405.04434)
- [FlashInfer MLA test, tests/attention/test_deepseek_mla.py (commit e2d163f)](https://github.com/flashinfer-ai/flashinfer/blob/e2d163fb3d46dfe251feba5b6652a08871f4a0b8/tests/attention/test_deepseek_mla.py)
- [FlashInfer blog: Sorting-Free GPU Kernels for LLM Sampling (Mar 2025)](https://flashinfer.ai/2025/03/10/sampling.html)
- [FlashInfer docs: sampling API (flashinfer.sampling)](https://docs.flashinfer.ai/api/sampling.html)
- [FlashInfer source: top-p sampling kernel, sampling.cuh (commit e2d163f)](https://github.com/flashinfer-ai/flashinfer/blob/e2d163fb3d46dfe251feba5b6652a08871f4a0b8/include/flashinfer/sampling.cuh)
- [FlashInfer source: FA2 prefill dispatch and tile rule, prefill.cuh (commit e2d163f)](https://github.com/flashinfer-ai/flashinfer/blob/e2d163fb3d46dfe251feba5b6652a08871f4a0b8/include/flashinfer/attention/prefill.cuh)
- [FlashInfer source: attention state merge, state.cuh (commit e2d163f)](https://github.com/flashinfer-ai/flashinfer/blob/e2d163fb3d46dfe251feba5b6652a08871f4a0b8/include/flashinfer/attention/state.cuh)
- [NVIDIA CUDA Programming Guide: compute capabilities (shared memory per SM)](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)
- [FlashInfer docs: fused MoE API (flashinfer.fused_moe)](https://docs.flashinfer.ai/api/fused_moe.html)
- [vLLM FlashInfer attention backend (separate prefill and decode wrappers)](https://github.com/vllm-project/vllm/blob/main/vllm/v1/attention/backends/flashinfer.py)
