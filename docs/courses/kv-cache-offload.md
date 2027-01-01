# KV cache offloading: tiers, reload vs recompute, capacity and reuse

How engines keep KV in CPU DRAM, SSD and remote stores, and when a load beats prefill. Also how transfers hide behind compute, how decoding copes when KV does not fit, and how to set up and measure a tier.

Inference and serving · Advanced · 8 lessons · about 130 minutes · https://devdump.katkode.com/courses/kv-cache-offload

Why it matters: Offloading moves paged KV blocks to CPU or SSD.

Prerequisites: [PagedAttention and prefix caching](https://devdump.katkode.com/courses/paged-attention-prefix-caching.md)

## What you will learn

- Explain why the GPU prefix cache runs out, and what each offload tier and link (PCIe, shared, NVLink-C2C) adds
- Compute load time and prefill time for a given model, prompt length, link bandwidth and GPU throughput
- Estimate TTFT with layer-wise loading, and explain when overlap helps
- Trace how an engine matches a request's prefix across tiers and engines, and why only a contiguous prefix counts
- Choose admission and eviction policies for multi-turn and shared-prefix workloads
- Explain how FlexGen, InfiniGen and ShadowKV decode when KV does not fit in HBM, and which of them are exact
- Show how CacheGen compression and CacheBlend's non-prefix reuse change the choice between load and recompute
- Configure a vLLM or LMCache CPU tier, then check hit rate, load bandwidth and TTFT against the cost model

## Lesson 1: Why the GPU prefix cache runs out, and where KV can go

First, recall what we cache. In every layer, a transformer turns each token into a key vector and a value vector, K and V, which later tokens attend to. Serving engines keep K and V in GPU memory as the **KV cache**, so they never compute them twice. **Prefill** is the forward pass over the whole prompt. It computes the KV of every prompt token at once, before the first output token. **Decode** then adds one token per step.

From the PagedAttention course, you know that vLLM keeps KV in fixed-size blocks. vLLM reuses a cached prefix by hashing full blocks. This reuse has one hard limit: the blocks must still be in **GPU high-bandwidth memory (HBM)**. HBM is the memory stacked right next to the GPU chip: very fast, but only tens of gigabytes. When HBM fills, the engine evicts the least valuable blocks, and their KV disappears. The next request that needs those blocks pays for a full prefill again.

Workloads that reuse long contexts reach this limit fast. The CachedAttention paper (USENIX ATC 2024, the USENIX Annual Technical Conference) studied ShareGPT, a public collection of ChatGPT chats that users chose to share. It found that 73% of ShareGPT conversations are multi-turn. In later turns, recomputing the history can be up to 99% of prefill cost. The paper also estimated that free HBM on its server with four NVIDIA A100 GPUs would fill with KV in about 14 seconds of serving.

Agents, long system prompts and retrieval-augmented generation (RAG) show the same pattern. RAG pastes the same retrieved documents into many prompts. In all three cases, the same prefix comes back, but minutes later, long after HBM evicted it.

**KV cache offloading** keeps evicted (or copied) KV blocks in slower but much larger memory. That memory can be:

- CPU DRAM: the server's ordinary main memory, also called host memory.
- A local NVMe SSD: a flash drive attached over PCIe, the bus that links the CPU side to the GPU.
- A remote store that many servers share.

A later hit loads those bytes back instead of running prefill again.

Let's size the problem with **Llama 3 8B**, recalled from the LLM inference course. It has 32 layers and 8 **KV heads** of 128 numbers each, in BF16 at 2 bytes per number. Grouped-query attention (GQA) shares each KV head among 4 query heads. So every token stores $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes. The factors are 2 for K and V, 32 layers, 8 heads, 128 numbers and 2 bytes.

That is 128 KiB. A kibibyte (KiB) is 1,024 bytes, 2 to the 10th; the bi stands for binary. Likewise, a gibibyte (GiB) is 1,024 cubed bytes, about 1.07 GB. So one 8,192-token prompt, 8,192 times 128 KiB, needs exactly one gibibyte.

**Animation: How many 8K-token prompts of Llama 3 8B KV fit per tier**
1. At 128 KiB of KV per token, one 8,192-token prompt needs 1 GiB. 40 GB of free HBM holds 37 such prompts; 512 GB of host DRAM holds 476.
2. A 4 TB SSD holds 3,725. Capacities are assumed round numbers for one server; the point is the gap: about 13x more from HBM to DRAM and 100x to SSD.

Here are a few terms for the paths between tiers. Copies between GPU and host memory use **DMA** (direct memory access). With DMA, the GPU's copy engines move the bytes on their own. Meanwhile, the GPU's compute cores and the CPU keep working.

DMA needs **pinned** (page-locked) host memory. The operating system promises never to move or swap out pinned pages, so the copy engine can rely on their physical addresses. The system first stages ordinary pageable memory through a pinned buffer. In CUDA, NVIDIA's GPU programming platform, `cudaMemcpyAsync` queues such a copy and returns at once.

**NVIDIA Dynamo** is an open-source framework for serving models across many GPUs. Its KV Block Manager (KVBM) manages these tiers.

How fast is the path from host memory to the GPU? On most servers, each GPU has one PCIe x16 link. NVIDIA's product pages quote 64 GB/s for the [A100](https://www.nvidia.com/en-us/data-center/a100/)'s PCIe Gen4 link and 128 GB/s for the [H100](https://www.nvidia.com/en-us/data-center/h100/)'s Gen5 link. These figures count both directions together. So each direction gets about 32 and 64 GB/s before protocol overhead. Gen4 x16 is 31.5 GB/s after line encoding, and we use that figure below.

Real copies get less than the peak. vLLM's developers measured about 50 GB/s for one-direction DMA copies on an H100. They measured 83.4 GB/s when they copied both ways at once. The next lesson's 50 GB/s planning number comes from this measurement. Only pinned memory gets near these numbers, for the reason in the DMA paragraph above.

Two things move that number by about an order of magnitude, in either direction. First, the link is often **shared**. GPUs, network cards and SSDs connect to PCIe switches. Devices behind one switch share its single uplink to the CPU.

NVIDIA measured this on a DGX-2 (16 V100 GPUs, PCIe Gen3). Each of its four PCIe trees had one path from system memory, at 12 to 12.5 GB/s. That is 48 to 50 GB/s for the whole machine. If the four GPUs on one tree reload KV at once, each GPU gets about 3 GB/s.

Second, some machines replace PCIe with a **coherent** CPU-GPU link. Over a coherent link, the GPU can read CPU memory with ordinary loads and see consistent data. NVIDIA's Grace Hopper superchip has such a link, NVLink-C2C. NVLink-C2C carries 450 GB/s per direction (900 GB/s total) between the GPU and the Grace CPU's LPDDR5X memory. That memory itself delivers up to 546 GB/s.

**Animation: Loading one 8K-token prompt's KV (1 GiB) over different paths**
1. 1,073,741,824 bytes divided by bandwidth: 34.1 ms at the 31.5 GB/s peak of one Gen4 x16 direction, 21.5 ms at the 50 GB/s vLLM measured on an H100.
2. Four GPUs sharing a 12 GB/s uplink get about 3 GB/s each: 358 ms. That is slower than recomputing the prompt (330 ms at the next lesson's assumed 400 TFLOPS).
3. At NVLink-C2C's 450 GB/s peak the same GiB takes 2.4 ms, about 9x the measured PCIe copy and 7x Gen5's 64 GB/s peak (achieved C2C rates are lower). The tier is the same DRAM; only the path changed, and with it the load-or-recompute decision.

**Animation: The KV tier hierarchy and the paths between tiers**
1. Four tiers, fastest and smallest first. Names differ by system: Dynamo's KV Block Manager calls them G1 to G4, SGLang HiCache calls GPU, host and storage L1, L2 and L3. LMCache instead calls CPU memory L1.
2. Store path: when a KV block is complete, a copy goes to pinned host memory with an asynchronous DMA (cudaMemcpyAsync in vLLM), overlapping model compute. The GPU copy stays until GPU eviction.
3. Lower tiers are fed from host memory. In vLLM's tiered spec, secondary tiers (filesystem, object store, peer instances) cannot touch GPU memory, so everything is staged through the CPU tier.
4. Hit path: a later request whose prefix lives in a lower tier has those blocks promoted back up, through host memory, into GPU blocks, instead of recomputing them with prefill.
5. Some managers skip the hop: Dynamo's KVBM can onboard a disk block straight into GPU memory through NIXL (NVIDIA's data-transfer library), possibly with GPUDirect Storage, which lets the SSD copy straight into GPU memory. Only the data path changes.

There are two different reasons to offload. Most of this course is about the first one. The capacity lesson covers the second.

**Reuse offloading** saves KV so that a *future request* can skip prefill. Systems that do this include LMCache, vLLM's OffloadingConnector, SGLang HiCache, Mooncake and Dynamo KVBM. LMCache is an open-source KV cache layer for vLLM and SGLang. The OffloadingConnector is vLLM's built-in offloader. HiCache is SGLang's hierarchical cache. Mooncake is the platform behind Moonshot AI's Kimi chatbot.

**Capacity offloading** (FlexGen, InfiniGen) keeps the KV of the *current* batch partly in CPU memory during decoding. Then a bigger batch or a longer context fits. FlexGen, a 2023 research system, used this method to run OPT-175B (Meta's open 175-billion-parameter model) on a single 16 GB GPU. InfiniGen prefetches only the KV entries that it predicts the next layer will attend to strongly.

> **warn:** Reuse offloading does not make the GPU's attention kernel read from CPU memory. The engine copies blocks back into GPU blocks before the kernel runs, so the kernel only ever sees HBM. The gain is that the GPU skips the *prefill compute* that would otherwise recreate those blocks. Capacity offloading can differ: FlexGen can run attention on the CPU, where the KV lives.

> **key:** Each tier down is roughly 10x bigger and slower. Offloading turns a prefix-cache miss into a load from a lower tier. The load pays off only if it is faster than recomputing.

**Quiz:** A server runs Llama 3 8B with 40 GB of HBM free for KV. It serves 200 users who each come back every few minutes with a growing 8K-token chat history. Without offloading, what happens on most return visits?
A. Prefix caching hits, because vLLM never evicts blocks that another request might reuse
B. HBM evicted the history (only about 37 such histories fit), so prefill recomputes it
C. The attention kernel reads the history directly from CPU memory over PCIe
D. The engine rejects the request until enough HBM is free

*Answer:* B. HBM evicted the history (only about 37 such histories fit), so prefill recomputes it. 200 histories of 1 GiB each cannot fit in 40 GB; only about 37 can. The engine evicts free blocks when it needs space. So most returning users miss and pay for a full prefill. Offloading to a 512 GB DRAM tier would keep all 200 histories.

**Quiz:** Which system is an example of capacity offloading rather than reuse offloading?
A. LMCache storing chunks in Redis for other engines
B. SGLang HiCache writing radix-tree nodes to host memory
C. FlexGen placing part of the attention cache in CPU memory during decoding
D. vLLM's OffloadingConnector copying finished prompt blocks to pinned memory

*Answer:* C. FlexGen placing part of the attention cache in CPU memory during decoding. FlexGen offloads the weights, activations and KV of the running batch. Its goal is to fit a huge model on a small GPU and maximize throughput. The other three save KV so that later requests that share the prefix can skip prefill.

## Lesson 2: Reload or recompute: bytes versus prefill FLOPs

A cache hit in a lower tier is not automatically a win. You can get the KV for a prefix in two ways. You can **recompute** it by running prefill on the GPU. Or you can **load** the saved bytes over some link. The faster option wins, so we need a cost model for each.

We will use Llama 3 8B in BF16, with *stated assumptions* for the hardware. The GPU sustains 400 TFLOPS on prefill: 400 trillion floating-point operations (FLOPs) per second. Each tier has an effective bandwidth:

- host DRAM over PCIe: 50 GB/s
- an RDMA pool: 12 GB/s
- local NVMe: 6 GB/s
- an object store: 1 GB/s

These are round planning numbers, not measurements. The first lesson shows where 50 GB/s comes from.

RDMA (remote direct memory access) means that the network card reads or writes another machine's memory directly. That machine's CPU does not copy the data. For this reason, a remote pool can beat a local SSD. An object store is a bucket service such as Amazon S3, built for capacity rather than speed.

$$
b_{kv} = 2 \cdot L \cdot h_{kv} \cdot d_h \cdot s = 2 \cdot 32 \cdot 8 \cdot 128 \cdot 2 = 131{,}072 \text{ bytes}, \qquad T_{load}(n) = \frac{n\, b_{kv}}{B}
$$
*Bytes per token: K and V, for L layers, h_kv KV heads of size d_h, and s bytes per value. Load time is n tokens times b_kv bytes, divided by the link bandwidth B. So load time is linear in the prompt length n.*

$$
T_{rec}(n) \approx \frac{2 P n + 2 L d\, n^2}{F}
$$
*Prefill FLOPs: 2 FLOPs per weight per token, plus causal attention (QK and AV). P = 6.98e9 weights in the linear layers of Llama 3 8B, and d = 4096 query dimensions per layer. F is GPU throughput.*

A matrix multiply does one multiply and one add for every weight it touches. So each token costs 2 FLOPs per weight: $2Pn$ for the prompt. $P$ = 6.98e9 counts the weights of the attention projections and feed-forward networks in the 32 layers. The rest of the 8 billion is the token embedding table and the output layer. The embedding table is a lookup rather than a multiply, and prefill only needs the output layer for the last token.

Attention adds two products per layer: queries times keys (QK) to score each pair of tokens, then the scores times the values (AV). Attention is causal, so each token only attends to itself and earlier tokens: about $n^2/2$ pairs. Each pair is a dot product of length $d$ = 4096 (32 query heads times 128), which is $2d$ FLOPs. That gives $d n^2$ for QK, the same for AV, so $2 L d n^2$ over $L$ layers. At 8,192 tokens, the total is 1.14e14 plus 1.76e13, which is 1.32e14 FLOPs. The time is this count divided by $F$, the GPU's FLOPs per second.

The ratio is what matters. Per token, short-prompt prefill costs about $2P = 14$ GFLOPs, while the KV is only 131 KB. That is roughly 100,000 FLOPs per byte. Now set load time equal to recompute time: bytes over bandwidth equal FLOPs over throughput. Solve for the bandwidth, and you get the **break-even bandwidth** $B^{\ast} = n\, b_{kv} F / \text{FLOPs}(n)$. For any tier faster than $B^{\ast}$, a read beats a recompute.

For Llama 3 8B at 400 TFLOPS, $B^{\ast}$ is 3.7 GB/s at 1K tokens and 3.3 GB/s at 8K. The 8K figure is 1.07e9 bytes times 4e14 FLOPs per second, divided by 1.32e14 FLOPs. The preemption lesson of the LLM inference course made the same swap-or-recompute choice for a preempted sequence. Here, the KV comes back for a new request.

One caution about $F$: it is a *sustained* rate. A long prefill can reach it, but a short one cannot. A prefill of a few dozen tokens is memory-bound, as the GPU basics course showed for decode. It still reads every weight, 16 GB for Llama 3 8B. At the A100's 2,039 GB/s, that read takes 7.85 ms (the decode floor that the LLM inference course uses). The formula says 2.2 ms for 64 tokens at the assumed 400 TFLOPS (2.9 ms at the A100's dense 312).

At 1K tokens, the formula's 36 ms is a lower bound, reached only if the kernels hold $F$. So for short prompts and short new suffixes, the formula underestimates recompute. Loading then wins more often than the break-even numbers suggest.

**Animation: 8,192-token prompt, Llama 3 8B: recompute vs load**
1. Prefill of 8,192 tokens costs 1.32e14 FLOPs; at an assumed 400 TFLOPS that is 330 ms. The KV it produces is 1.07 GB.
2. Loading the same 1.07 GB at assumed effective bandwidths: 21.5 ms from host DRAM at 50 GB/s, 89.5 ms from a remote pool at 12 GB/s, 179 ms from NVMe at 6 GB/s. All beat prefill.
3. An object store at 1 GB/s needs 1,074 ms, over 3x slower than recomputing. A tier is only worth reading when its bandwidth beats the break-even point, here 3.3 GB/s.

**Animation: Recompute vs load time as the prompt grows (Llama 3 8B)**
1. Host DRAM at 50 GB/s: loading is 13x to 79x faster than prefill at every length shown. Both curves rise, but prefill bends upward because attention cost grows with the square of the length.
2. NVMe at 6 GB/s: still faster than recomputing everywhere (1.6x at 1K tokens, 2.6x at 32K), but the gap is now small.
3. An object store at 1 GB/s: loading loses until prompts reach about 147K tokens, where quadratic attention finally makes prefill slower than a linear byte copy.
4. A faster GPU moves the line. At 1,000 TFLOPS, NVMe at 6 GB/s loses to recompute below about 30K tokens; break-even bandwidth rises to 8 to 9 GB/s.

**Predict:** Llama 3 70B has 80 layers and also 8 KV heads. Compared with the 8B model, does it need a faster or a slower link before loading beats recomputing?

*Answer:* **Slower.** Its KV is $2 \times 80 \times 8 \times 128 \times 2 = 327{,}680$ bytes per token. That is only 2.5x the 8B model, because grouped-query attention keeps the KV heads at 8. But its linear layers have 6.85e10 weights, so it needs about 10x more FLOPs per token. At 8K tokens, break-even bandwidth drops from 3.26 GB/s to 0.89 GB/s. Bigger GQA models are *easier* to offload profitably.

> **warn:** The 400 TFLOPS figure assumes an otherwise idle GPU. On a busy server, a recompute of a prefix steals compute from every other request in the batch. A load mostly uses the copy engine and the PCIe or network link. So loading can win even when TTFT (time to first token) looks tied.
> 
> The reverse also happens. The LMCache paper reports results with a 15 Gbps remote store (gigabits per second, under 2 GB/s). With that store, loading can take longer than prefill for short contexts or small models.

You can also do both. **Cake** (Jin et al., 2024) splits one prefix between the two resources. The GPU computes KV chunks forward from token 0, while an I/O thread loads chunks backward from the end. They stop where they meet. Later tokens are the expensive ones to compute, because they attend to everything before them. But they cost the same to load, so a load from the back is the right split.

vLLM has a simpler setting, `max_load_tokens` (experimental, per request). It caps how many tokens the engine loads from offloaded storage. The engine recomputes the tokens beyond the cap.

> **key:** Compare bytes over bandwidth with FLOPs over throughput. Fast tiers (host DRAM, RDMA pools) beat prefill at almost any length. Slow tiers only pay off for long prompts, big models, or a GPU that is busy anyway.

**Quiz:** Your NVMe tier delivers 6 GB/s. You upgrade the GPU from 400 to 1,000 effective TFLOPS and still serve Llama 3 8B with 8K-token prompts. What happens to the case for reading KV from NVMe?
A. It gets stronger: a faster GPU also transfers data faster
B. Nothing changes: the decision depends only on prompt length
C. It weakens: recompute drops to 132 ms, while the 179 ms NVMe load stays the same, so recomputing now wins
D. It weakens only for prompts longer than 32K tokens

*Answer:* C. It weakens: recompute drops to 132 ms, while the 179 ms NVMe load stays the same, so recomputing now wins. Load time depends on bytes and link bandwidth, not on GPU FLOPs. With the faster GPU, prefill time falls from 330 ms to 132 ms. So at 8K tokens, the 179 ms NVMe read now loses. Break-even bandwidth rises to about 8 GB/s, and NVMe only wins above roughly 30K tokens.

**Quiz:** A colleague says: 'Prefill cost grows faster than load cost as prompts get longer, so offloading pays off more for long prompts.' Which part of the cost model makes this true?
A. KV bytes per token grow with prompt length
B. The attention term in prefill grows with $n^2$ while bytes grow with $n$
C. Longer prompts compress better on disk
D. PCIe bandwidth increases for larger transfers

*Answer:* B. The attention term in prefill grows with $n^2$ while bytes grow with $n$. Every token stores the same 131,072 bytes, so load time is linear in $n$. Prefill has the linear-layer term $2Pn$ plus causal attention $2Ldn^2$. The attention term dominates at long lengths. That is why, in this model, even a 1 GB/s object store beats prefill beyond about 147K tokens.

## Lesson 3: Hiding the transfer: layer-wise loading and asynchronous saving

A transformer computes one layer at a time, and layer $i$ only needs layer $i$'s KV. So we do not have to wait for the whole cache before we start. **Layer-wise loading** uses two CUDA streams. A stream is a queue of GPU work that runs in order; work in different streams can run at the same time. A copy stream brings layer $i+1$'s KV into HBM while the compute stream runs layer $i$.

Three systems do this. CachedAttention calls it layer-wise pre-loading. SGLang HiCache loads layer N+1 while it computes layer N. LMCache gives each layer separate compute and data-movement streams, with a buffer that holds only one layer's KV.

**Animation: Layer-wise loading on a toy 4-layer model**
1. Naive: load all 4 layers of cached KV (3 ms each), then compute the new tokens layer by layer (2 ms each). The first token waits for the sum: 20 ms.
2. Layer-wise: layer 0 can start as soon as its own KV has arrived. Compute of layer i overlaps the load of layer i+1. Done at 14 ms: the total load (12) plus one layer of compute (2).
3. If compute dominates (1 ms load, 3 ms compute per layer), loading hides almost completely: 13 ms is the 12 ms of compute plus one layer of load.
4. Load-bound again, but a previous job holds the GPU until 6 ms and loading only starts when this job starts. Finish: 20 ms.
5. CachedAttention's fix: a reserved HBM read buffer lets the first layers preload while the previous job still runs. Here two layers preload during 0 to 6 ms and the job finishes at 14 ms.

$$
T_{overlap} \approx \max(T_{load},\, T_{comp}) + \frac{\min(T_{load},\, T_{comp})}{L}
$$
*Simplified model with L identical layers. The slower stream sets the pace. Only one layer of the faster stream stays exposed, at the start or the end.*

Now a real-sized example: the second turn of a chat on Llama 3 8B. The first turn left 8,192 tokens of KV (1.07 GB) in host DRAM. The user adds 512 new tokens. The new tokens cost 9.41e12 FLOPs, which is 23.5 ms at 400 TFLOPS. The weights take 7.15e12 FLOPs ($2P$ times 512). Attention takes 2.27e12, since each new token scores all 8,192 cached keys and the new tokens before it.

Spread over 32 layers, each layer has 0.67 ms of loading (21.5 / 32) and 0.73 ms of compute (23.5 / 32). Compute is the slightly slower stream. So the overlap formula gives 23.5 + 0.67 = 24.2 ms, which is this model's TTFT for turn 2.

Every TTFT estimate in this course counts only two things: getting the KV, and running prefill on an idle GPU. The TTFT of the LLM inference course also includes queueing, which these models leave out.

**Animation: Turn 2 of a chat: 8,192 cached tokens plus 512 new (Llama 3 8B)**
1. Without any cache, prefill must process all 8,704 tokens: 353 ms at 400 TFLOPS.
2. With the history in host DRAM: the 1.07 GB load takes 21.5 ms and the 512 new tokens take 23.5 ms. Run back to back that is 45.0 ms; overlapped layer by layer it is 24.2 ms.
3. From NVMe at 6 GB/s the load (179 ms) dominates, so overlap only hides the small compute: 202.5 ms sequential vs 179.7 ms layer-wise. Still about 2x better than recomputing.

**Predict:** In the NVMe case, layer-wise loading saved only 23 ms out of 202 ms. What would make overlap save more?

*Answer:* Overlap can hide at most the *smaller* of the two streams. With 179 ms of load and 23.5 ms of compute, compute is all there is to hide. Overlap helps most when the two streams balance, as in the host DRAM case (21.5 vs 23.5 ms). There, overlap nearly halves TTFT. To speed up the NVMe case, you must cut bytes rather than overlap more. You can use a faster tier, prefetch to DRAM ahead of time, or use KV compression (the subject of a later lesson).

CachedAttention states the same condition for when overlap is not enough. Loading stays exposed if the per-token load time times the history length exceeds the per-token prefill time times the new length. CachedAttention reserves an HBM **read buffer**, so pre-loading can start while the previous job is still on the GPU.

The paper tests this design in an ablation: an experiment that removes one component at a time to measure what each contributes. The setup was LLaMA-13B, 1K history tokens and 100 new tokens. Layer-wise pre-loading without the buffer cut prefill time by 35%. With a 15-layer buffer, it cut prefill time by 61%.

Saving runs the other way. **Asynchronous saving** writes KV out to host memory layer by layer while the GPU keeps working. An HBM write buffer makes sure that the next job does not have to wait. CachedAttention reports 13% to 15% lower execution time from asynchronous saving. The OffloadingConnector in vLLM copies completed blocks into pinned host memory with `cudaMemcpyAsync` as the GPU produces them. Dynamo's KVBM does its offloads and onboards asynchronously, at the end of the forward pass.

> **tip:** Pinned (page-locked) host memory matters, because asynchronous DMA copies need it. vLLM reserves `cpu_bytes_to_use` bytes of pinned host memory for its CPU tier. Dynamo's G2 host pool also uses pinned memory. Neither uses ordinary pageable buffers.

> **key:** Overlap turns load plus compute into roughly max(load, compute). Overlap gives free speed when the two streams balance. It is nearly useless when one of them dominates.

**Quiz:** A deployment loads a 2 GB cached prefix at 25 GB/s (80 ms). It computes the new tokens in 10 ms over 40 layers. Using the simplified overlap model, what TTFT should layer-wise loading give?
A. About 90 ms, because overlap cannot help a load-bound case
B. About 80 ms: the load dominates and only one layer of compute (0.25 ms) is exposed
C. About 45 ms, because the two streams split the work
D. About 10 ms, because the load is hidden behind compute

*Answer:* B. About 80 ms: the load dominates and only one layer of compute (0.25 ms) is exposed. max(80, 10) + min(80, 10)/40 = 80 + 0.25 ms. All compute hides under the load, but the load itself cannot hide behind anything. Sequential would take 90 ms, so overlap saves the 10 ms of compute and no more.

**Quiz:** Why can layer-wise loading start computing layer 0 before layers 1 to 31 of the cached KV have arrived?
A. Because attention at layer 0 only reads layer 0's keys and values
B. Because the GPU recomputes the missing layers in parallel
C. Because KV caches are stored layer-interleaved by token
D. Because the scheduler skips attention for cached tokens

*Answer:* A. Because attention at layer 0 only reads layer 0's keys and values. Each layer's attention uses only the K and V produced at that same layer. Layer 0 needs nothing from deeper layers. So layer 0 can run as soon as its own KV is in HBM, while the copy stream still moves the later layers.

## Lesson 4: Capacity offloading: decoding with KV that does not fit in HBM

So far, offloaded KV was a *saved* prefix: copied back into HBM once, then used. Now we turn to the other problem from the first lesson: the KV of the requests *currently decoding* does not fit.

Here is a tiny example. OPT-30B is Meta's open 30-billion-parameter model. It has 48 layers, hidden size 7168 and ordinary multi-head attention (no GQA). So in FP16, each token stores $2 \times 48 \times 7168 \times 2 = 1{,}376{,}256$ bytes of KV, about 10x Llama 3 8B's 128 KiB. One sequence of 512 prompt plus 32 output tokens holds 0.75 GB; a batch of 64 holds 48 GB. Add 59 GB of FP16 weights, and a 16 GB GPU is hopeless.

**Capacity offloading** keeps part of the KV (and often the weights) in CPU memory or on disk *during* decoding. The problem is that every decode step attends over the whole cache. So a cache in CPU memory must cross PCIe every step, not once per request.

**FlexGen** (Sheng et al., ICML 2023) targets this problem for *throughput-oriented* jobs: benchmarks, batch scoring and data processing. In these jobs, seconds per token are fine if tokens per second is high. The main idea is to reuse each loaded weight across many sequences.

Picture decoding as a grid of squares. Each column is one layer (repeated for every generated token), and each row is one batch. A row-by-row order runs one batch through all layers, then the next batch. That order reloads every layer's weights for each batch. A column order reuses one layer's weights for all batches. But a column order needs every batch's activations and KV at once.

The **zig-zag block schedule** goes down a column for a *block* of several GPU batches, then moves to the next layer. So one weight load serves the whole block. Take 2 batches and 3 layers: row by row loads 6 layer weights per token. The zig-zag order (batch 1 layer 1, batch 2 layer 1, batch 1 layer 2, ...) loads 3. FlexGen calls GPU batch size times the number of GPU batches in a block the **effective batch size**. FlexGen proves that the I/O of this schedule is within 2x of optimal.

Where each tensor lives is a search problem. A FlexGen policy has 11 variables: the block size, the GPU batch size, and nine placement percentages. These are the percentages of weights ($w_g, w_c, w_d$), activations and KV cache placed on GPU, CPU and disk.

FlexGen enumerates a few (block size, GPU batch size) pairs. For each pair, it solves a **linear program** over the nine placement percentages. A linear program is an optimization with a linear objective and linear constraints, and it solves quickly. The objective is the predicted time per sequence: the block's total time divided by the block size. The program minimizes this time, which comes from a cost model of compute and of every transfer. The memory capacity of each device is a constraint.

Take a T4 GPU (16 GB) with 208 GB of DRAM, a 1.5 TB SSD and a 12 GB/s GPU-CPU link. On this machine, FlexGen's OPT-30B policy put 20% of the weights on the GPU and 80% on the CPU. It put all activations and KV on the CPU. It used GPU batches of 48, with 3 per block (effective batch 144). The policy generated 7.32 tokens/s. The same engine with DeepSpeed's placement policy reached 1.57.

$$
\text{PCIe bytes per token} \approx \frac{W_{cpu}}{b} + \begin{cases} K\!V_{seq} & \text{attention on GPU} \\ a_{seq} & \text{attention on CPU} \end{cases}
$$
*Per generated token: the b sequences of a block share the CPU-resident weights W_cpu. But each sequence's own KV crosses the link every step (or, with attention on the CPU, its much smaller activations).*

```
# OPT-30B decode with weights mostly on CPU and the KV cache on CPU (FlexGen's
# OPT-30B policy: 20% of weights on GPU, 80% on CPU, all KV on CPU).
# Byte formulas from the FlexGen paper (FP16): weights per layer 8*h1^2 + 4*h1*h2,
# KV per layer per sequence 4*h1*(s + n/2) on average, activations 4*h1 per layer.
l, h1, h2 = 48, 7168, 28672          # OPT-30B: layers, hidden, FFN hidden
s, n = 512, 32                       # prompt and output length (FlexGen's setting)
pcie = 12e9                          # GPU-CPU link in FlexGen's T4 machine
w_cpu = 0.8 * l * (8*h1**2 + 4*h1*h2)    # weight bytes streamed per decode step
kv_seq = l * 4*h1*(s + n/2)              # KV bytes per sequence per step
act_seq = l * 4*h1                        # activation bytes per sequence per step
print(f"weights from CPU per step: {w_cpu/1e9:.1f} GB")
print(f"KV per sequence per step:  {kv_seq/1e6:.0f} MB; activations {act_seq/1e6:.2f} MB")
for b in (1, 64, 144):
    gpu_attn = w_cpu/b + kv_seq          # bytes over PCIe per generated token
    cpu_attn = w_cpu/b + act_seq
    print(f"batch {b:3d}: GPU attention {gpu_attn/1e9:6.2f} GB/token "
          f"({gpu_attn/pcie*1e3:7.1f} ms), CPU attention {cpu_attn/1e9:6.2f} GB/token "
          f"({cpu_attn/pcie*1e3:7.1f} ms)")
```
*The script runs on any CPU with Python 3 and needs no packages. The byte formulas are FlexGen's (FP16). The link is the 12 GB/s of FlexGen's T4 machine. The output is in the next block.*

Here is its output:

```
weights from CPU per step: 47.4 GB
KV per sequence per step:  727 MB; activations 1.38 MB
batch   1: GPU attention  48.08 GB/token ( 4006.6 ms), CPU attention  47.35 GB/token ( 3946.1 ms)
batch  64: GPU attention   1.47 GB/token (  122.2 ms), CPU attention   0.74 GB/token (   61.8 ms)
batch 144: GPU attention   1.06 GB/token (   88.0 ms), CPU attention   0.33 GB/token (   27.5 ms)
```

At batch 1, the link streams 47 GB of weights per token, which takes 4 seconds a token. Batching divides the weight traffic, but not the KV traffic. At batch 64, the two are already equal. At batch 144, the KV is over two thirds of the bytes.

**Animation: One layer of OPT-30B decode over a 12 GB/s link (FlexGen policy)**
1. Batch 1: this layer's 0.99 GB of CPU-resident weights take 82 ms; one sequence's KV adds 1.3 ms. Times 48 layers, about 4 s per token. Compute is drawn as a sliver (simplified, not measured).
2. Zig-zag block of 3 GPU batches of 48: one weight load now serves 144 sequences, but each batch's KV for this layer (48 x 15.1 MB = 727 MB, 60.6 ms) still crosses. Per token: 263.9 ms x 48 layers / 144 = 88 ms.
3. Attention on the CPU: the KV never moves, only 0.34 ms of activations. The link now carries 82.6 ms per layer, 27.5 ms per token. The CPU's attention time is not drawn; it is real, as FlexGen's measurements show.

The third scene shows FlexGen's **CPU delegation**. With the KV on the CPU, attention on the GPU must move $b \times s \times h_1 \times 4$ bytes per layer. The factors are batch, sequence length, hidden size, and 2 bytes each for K and V. Attention on the CPU only moves the activations, $b \times h_1 \times 4$ bytes: $s$ times less. So FlexGen computes attention on the CPU for long sequences ($s \geq 512$) whenever the KV is not on the GPU.

Bytes alone predict 3.2x (88 to 27.5 ms per token). FlexGen's ablation measured 1.8x: 4.03 tokens/s without CPU compute against 7.32 with it. The gap exists because the CPU's attention time and the prefill also count. FlexGen turns delegation off when it compresses KV to 4 bits, since decompression on the CPU costs too much.

**Predict:** An interactive chatbot serves one user at a time with the same OPT-30B setup. Would moving attention to the CPU fix its latency?

*Answer:* **No.** At batch 1, the weights are 47.4 of the 48.1 GB per token. So CPU attention only trims the total to 47.35 GB: still about 4 seconds per token. Throughput-style capacity offloading pays only when a big block of sequences shares each weight load. Interactive serving needs the weights in HBM and a way to move *less KV*. The next two systems do that.

**InfiniGen** (Lee et al., OSDI 2024) keeps the full KV pool in CPU memory and fetches only the tokens that matter. Its observation is that the input to layer $i$ is very similar to the input to layer $i-1$. So InfiniGen guesses layer $i$'s attention scores while layer $i-1$ runs. It multiplies layer $i-1$'s attention input by a *partial* query weight and a *partial* key cache of layer $i$ (30% of the columns). Then it prefetches the KV of tokens whose guessed score is within $\alpha$ of the maximum. Subtracting $\alpha$ before softmax divides the weight by $e^{\alpha}$, so with $\alpha = 4$ a skipped token has under 1/54 of the top token's weight.

Offline, InfiniGen rotates the query and key weight matrices by an orthogonal matrix from an SVD (a matrix factorization). The rotation leaves $QK^\top$ unchanged but concentrates large values in a few columns. For this reason, 30% of the columns predict well. With $\alpha$ of 4 or 5, InfiniGen used under 10% of the KV on average.

The InfiniGen test setup was an RTX A6000 over PCIe 3.0 x16, with OPT-13B, 1,920 input tokens and batch 20. There, InfiniGen was 1.63x to 32.93x faster than its baselines (FlexGen with full FP16 KV, 4-bit KV, H2O token eviction and CUDA unified memory).

**ShadowKV** (Sun et al., 2024) targets long contexts. It keeps a low-rank copy (rank 160) of the *pre-RoPE* keys on the GPU. These are the keys before rotary position embedding (RoPE) rotates them. RoPE rotates pairs of key coordinates by an angle that depends on the token's position. ShadowKV found that the keys are most low-rank before that rotation. ShadowKV moves the values to CPU memory.

For each 8-token chunk, ShadowKV keeps a **landmark**: the mean of the chunk's keys. Each decode step does four things:

1. Score the chunks against the landmarks.
2. Pick the top chunks (a 1.56% budget: 256 chunks of 8 tokens at 128K).
3. Fetch only those values from the CPU.
4. Rebuild their keys from the low-rank factors while the values travel.

A few outlier chunks (0.2 to 0.3%) that landmarks approximate badly stay on the GPU. On an A100 with Llama-3.1-8B, ShadowKV supported up to 6x larger batches and 3.04x higher throughput.

> **warn:** Exactness differs. Reuse offloading and FlexGen without compression are exact: they use every key and value. InfiniGen and ShadowKV *approximate* attention by skipping tokens that they judge unimportant. So they are judged on accuracy benchmarks as well as speed. The same selection idea also works for KV that stays in HBM (Quest, H2O), to read or keep fewer tokens.

> **key:** Capacity offloading moves KV every decode step, so it pays only in two cases. In the first, many sequences share (amortize) the cost of each crossing: a big block of sequences shares each weight load. In the second, each crossing shrinks: attention runs where the KV lives, or the engine fetches only the important tokens.

**Quiz:** Two jobs have KV that does not fit in one GPU. One is an overnight job that scores a million documents with a 30B model. The other is an interactive assistant with 128K-token contexts that must stream tokens quickly. Which designs fit?
A. FlexGen-style offloading for both, with the largest effective batch that fits
B. Sparse fetching (InfiniGen, ShadowKV) for the overnight job; FlexGen-style batching for the assistant
C. FlexGen-style batching with weights and KV on the CPU for the overnight job; sparse fetching with accuracy checks for the assistant
D. Neither: offloading only helps when a later request reuses a prefix

*Answer:* C. FlexGen-style batching with weights and KV on the CPU for the overnight job; sparse fetching with accuracy checks for the assistant. The overnight job only cares about tokens per second. So a large block that shares each weight load (and CPU attention) is ideal. The assistant cannot wait seconds per token at small batch. So its weights stay in HBM, and it fetches only the KV that matters. It must also check that skipping tokens does not hurt answers.

**Quiz:** With attention on the GPU, an increase in FlexGen's effective batch from 64 to 144 cut PCIe bytes per token only from 1.47 to 1.06 GB, not by 144/64. Why?
A. Each sequence's KV still crosses the link every step, and that part does not shrink with batch size
B. PCIe bandwidth drops at large batch sizes
C. The weights move to disk at batch 144
D. KV bytes per token grow with the batch size

*Answer:* A. Each sequence's KV still crosses the link every step, and that part does not shrink with batch size. Only the weight term is divided by the batch: 47.4 GB / b. The KV term is 727 MB per sequence per step, whatever b is. At 144, the KV is 0.73 of the 1.06 GB. Moving attention to the CPU removes that term, which is why FlexGen delegates attention to the CPU.

## Lesson 5: Finding a prefix across tiers, requests and engines

Now back to reuse offloading. Offload tiers use the same key as the GPU prefix cache. The key is a hash of a block's tokens, chained with the hash of everything before the block. So a stored chunk is useful to *any* request with the same prefix. The request can come from the same user later or from another user who shares a system prompt. It can also come from another engine instance that reads a shared store.

The size of a stored unit varies. vLLM's offloaded `block_size` must be a multiple of the GPU block size. LMCache stores KV in chunks of 256 tokens by default.

Only a **contiguous prefix** counts, because the keys are chained. The lookup walks the request's blocks in order. It checks HBM first, then the offload tiers. It stops at the first block that no tier holds. The code below is a simplified planner that works in the same way. Real connectors work in tokens, align to block boundaries and batch the lookups.

**Animation: Planning a request across tiers (simplified)**
1. An 8-block prompt arrives. Each block is identified by a chained hash of its tokens and all earlier tokens, so h5 can only be valid if h0 to h4 are the same prefix.
2. First, the ordinary GPU prefix cache: h0 and h1 are in HBM, h2 is not. Two blocks need no transfer at all.
3. Next, the offload tiers, still walking the prefix in order. h2, h3, h4 come from the CPU tier, h5 only exists in the remote store.
4. h6 is nowhere, so the walk stops. h7 is sitting in the CPU tier but cannot be used: its KV was computed after a prefix that included h6, and that position must be recomputed first.
5. Result: 2 GPU hits, 4 loads, 2 blocks of prefill. A cap like vLLM's max_load_tokens would truncate the load list here and push the rest into prefill.

> **warn:** A cached block after a gap is useless for this request. The KV at position 7 depends on every earlier token, through attention in every layer. So if the engine must recompute block 6, it must recompute block 7 too. This rule holds even if the store held an identical hash for block 7. An eviction that removes a middle block silently strands every block after it.

After the plan is ready, the scheduler schedules the transfers so that the GPU keeps working. SGLang's HiCache shows the whole flow with three tiers:

- L1 is GPU memory.
- L2 is host memory that is private to the instance.
- L3 is distributed storage that instances can share. Its backends include file, Mooncake, 3FS, NIXL and AIBrix. 3FS is DeepSeek's distributed file system. AIBrix is ByteDance's open-source control plane for vLLM.

**Animation: SGLang HiCache: a request with hits in all three tiers**
1. Local match first: the HiRadixTree records which tokens sit in L1 and L2, and returns a prefix whose first part is in GPU memory and the rest in host memory.
2. The tree keeps no L3 metadata, so the scheduler asks the storage backend in real time how much more of the prefix it holds.
3. If the L3 hit exceeds a threshold (256 tokens by default), a prefetch copies those pages from L3 into local host memory.
4. The prefetch policy decides how long to wait: best_effort stops as soon as the GPU can run prefill, wait_complete waits for everything, timeout waits up to a limit that grows with hit length.
5. Everything now local is loaded into GPU memory, overlapping layer N+1's copy with layer N's compute, and prefill runs only on the tokens nobody had.

The remote tier is most useful when many machines share it. **Mooncake** is the serving platform for Moonshot AI's Kimi. Mooncake builds a disaggregated KV cache: a pool separated from any one GPU server. The pool uses the CPU DRAM and SSD of the GPU cluster, which are otherwise underused. Its Mooncake Store keeps multiple replicas of hot objects to spread the read load, and moves data with its Transfer Engine, which uses GPUDirect RDMA across multiple NICs (network interface cards). With GPUDirect RDMA, the network card reads and writes GPU memory directly.

The same connector interfaces (LMCache, NIXL, Mooncake) also ship KV in **disaggregated serving**. In disaggregated serving, prefill (P) runs on one set of GPUs and decode (D) runs on another. So the prompt's KV must travel from a prefill worker to a decode worker. Offloading and P/D transfer share one connector interface, and often one transfer library. One difference remains: P/D usually sends KV straight from GPU to GPU, while offloading parks KV in a tier.

A shared tier raises a question that a local tier does not: how does an engine learn which blocks exist on *other* machines? Systems keep a metadata service separate from the bytes. Mooncake Store's **master service** tracks every node's memory segments and every object's replicas. The master never carries KV data. A write and a read go like this:

1. A writer asks the master for space (`PutStart`).
2. The writer copies the bytes straight into another node's memory.
3. The writer confirms (`PutEnd`).
4. A reader asks where the replicas are (`GetReplicaList`).
5. The reply also grants a short lease (a time-limited hold), so eviction does not remove the object during the read.
6. The reader reads the replicas directly.

LMCache's coordinator has the same role for a fleet of LMCache servers. Servers register with the coordinator. The coordinator keeps a key directory with a lookup endpoint, plus pins and per-tenant quotas. HiCache, above, asks its L3 backend at lookup time.

**Animation: Mooncake Store: metadata via the master, bytes peer to peer**
1. A prefill node finished a chunk and wants to store it under its hash key. The master allocates space on some node and returns where to write.
2. The bytes go directly to the memory node over the Transfer Engine (RDMA). Only then does the writer tell the master the object is complete and readable.
3. Another engine with the same prefix asks the master where the object is. The reply grants a lease, so eviction will not free it mid-read.
4. The reader pulls the bytes straight from the memory node. The master saw three small messages and none of the gigabytes.

Concurrency is easier than in a general cache, because the key is a hash of the content. Two engines that compute the same prefix produce the same bytes under the same key. Mooncake Store's design doc makes the point directly. A key derived from the value makes the value immutable after insertion. So once a `Put` succeeds, the object never changes until it is removed. A second writer of the same key has nothing new to add.

Mooncake even blocks a second `PutStart` on a key while the first is unfinished. The block lasts until a 30-second timeout, which lets the second writer take over from a writer that crashed.

This guarantee breaks when a key leaves out something the KV depends on. LMCache's object keys carry the model name. They also accept extra identity tags, such as an adapter revision. The file tier of vLLM stores blocks under a directory derived from the model, block size, parallelism layout and dtype. The dtype is the number format, such as BF16. So a change to any of these values starts a new namespace instead of serving stale bytes.

Last, routing. A router that knows which instance already holds a prefix can send the request there. The router then turns a remote load into a local hit. The *PagedAttention and prefix caching* course's fleet lesson covers KV events and cache-aware routers. The detail that is specific to offload: host-tier blocks count too.

vLLM's OffloadingConnector can publish `BlockStored` and `BlockRemoved` events for offloaded blocks (the `self_describing_kv_events` option). So an external index sees what sits in each instance's CPU tier. The LMCache paper's controller answers a router's `lookup(tokens)` with the instance, the storage device and the number of hit tokens.

> **key:** Offload tiers are a bigger prefix cache with the same keys. A hit is the longest contiguous prefix found across all tiers. Everything after the first gap is prefill.

**Quiz:** A request's blocks are h0 to h9. HBM holds h0 to h3. The CPU tier holds h0 to h6, h8 and h9. What is loaded from CPU, and what is recomputed?
A. Load h4 to h6 and h8, h9; recompute h7
B. Load h4 to h6; recompute h7, h8, h9
C. Load nothing; recompute h4 to h9, because the CPU tier has a gap
D. Load h0 to h6 again from CPU to refresh them; recompute h7 to h9

*Answer:* B. Load h4 to h6; recompute h7, h8, h9. The usable prefix stops at the first block that no tier holds: h7. Blocks h4 to h6 extend the GPU hit without a gap, so they are loaded. Blocks h8 and h9 were computed after a context that includes h7. The engine must recompute h7, so it recomputes h8 and h9 with it.

**Quiz:** In SGLang HiCache, the prefetch policy is best_effort. A 4,000-token L3 hit is only half fetched when the GPU becomes free. What happens?
A. Prefill uses the fetched part with the local hits and computes the rest
B. The request waits until all 4,000 tokens arrive
C. The engine discards the partial prefetch and recomputes everything
D. The scheduler moves the request to another instance that has the data in L2

*Answer:* A. Prefill uses the fetched part with the local hits and computes the rest. best_effort stops the prefetch as soon as the GPU can run prefill. The engine uses the data already fetched together with the local data. Prefill then computes the remaining tokens. wait_complete would have waited for all of the data.

**Quiz:** Two prefill nodes finish the same 4K-token system prompt at the same moment. Both try to store its blocks in a shared Mooncake-style store. The store's keys are chained token hashes, with the model in the key. What is the right outcome?
A. Store both copies under different keys, so neither write is lost
B. Merge the two versions block by block, and keep the newer values
C. Discard both, because a race means neither can be trusted
D. Let one write complete and have the other skip: both computed identical bytes for the same key

*Answer:* D. Let one write complete and have the other skip: both computed identical bytes for the same key. The key comes from the tokens and the model, so both nodes computed the same KV. The Put that completes first is correct for every future reader. The second writer has nothing to add. Mooncake blocks a concurrent PutStart on the same key, and it treats a completed object as immutable.

## Lesson 6: Eviction and placement: what stays, what sinks, what is dropped

Every tier is finite, so each tier needs two rules. An **admission** rule says what gets written in. An **eviction** rule says what leaves when the tier is full. Eviction from HBM can mean demotion to host memory. Eviction from the bottom tier means the KV is gone, and the next request recomputes it.

Most systems evict by recency by default. vLLM's OffloadingConnector takes an `eviction_policy` of `lru` (the default) or `arc`. LRU (least recently used) evicts the block that was used longest ago. ARC (adaptive replacement cache) keeps a recency list and a frequency list, and adapts how much space each list gets.

LMCache's multiprocess mode offers LRU, ARC and IsolatedLRU. IsolatedLRU keeps a separate LRU list for each cache salt, each with its own quota. A cache salt is a per-tenant string mixed into the block hash, so only requests with the same salt share cached blocks. Once usage passes an 80% watermark, LMCache evicts 20% of allocated memory per cycle.

Mooncake Store evicts by lease. At 90% usage, it evicts 5% of objects, oldest expired lease first. Each lookup extends a lease, so this order approximates LRU. Mooncake skips any object under a live **lease**, which a client gets for 10 seconds by default when it looks up the object. The lease stops the store from freeing a block while the client that looked it up reads it. If the lease expires during a read, the read fails instead of returning freed data.

Admission matters as much as eviction. vLLM's `offload_prompt_only` (on by default) offloads prompt blocks and skips decode blocks. `store_threshold` can require a minimum number of lookups before vLLM offloads a block. SGLang HiCache chooses among three write policies:

- `write_through` writes every access to the next level.
- `write_through_selective` writes to the next level only after access frequency passes a threshold.
- `write_back` writes data down only when the level above evicts it.

**Animation: A 3-session host tier: LRU vs queue-aware eviction**
1. Three sessions fill the 3-slot host tier (a miss means fetching from SSD or recomputing). Both policies agree so far.
2. Session A returns: a hit for both.
3. D arrives. LRU evicts B, the least recently used. Look-ahead sees B coming back soon in the queue and evicts C, whose next use is farthest away.
4. B returns: a miss for LRU, which just threw it away; a hit for look-ahead.
5. E is a one-off session. LRU evicts A to make room; look-ahead evicts D, which is not needed until much later.
6. A returns: LRU misses again. Look-ahead hits. Recency is a poor signal when sessions return in a cycle longer than the cache.
7. B returns. LRU evicted it again at the previous request (C took its slot); look-ahead kept it. At that C, look-ahead missed too and evicted the one-off E.
8. After 12 requests: LRU 1 hit, look-ahead 5 hits on the same capacity. Simplified: this look-ahead knows the whole future; a real scheduler only sees its queue.

The toy shows why recency fails for multi-turn chat. Sessions return in a cycle longer than the cache, so LRU evicts exactly the session that comes back next. CachedAttention uses the fact that the serving scheduler *knows* which jobs are queued. It does three things:

- It prefetches the KV of waiting jobs from disk to host memory within a look-ahead window.
- It protects sessions inside a look-ahead eviction window.
- It evicts a whole session at a time, because a conversation's KV is used all together or not at all.

**Animation: Hit rates reported by CachedAttention (128 GB DRAM, 10 TB SSD)**
1. With the same hardware, scheduler-aware placement reached an 86% hit rate versus 58% for LRU and 48% for FIFO in the paper's multi-turn evaluation.

> **warn:** Do not evict a prefix's parent before its children. The keys are chained, so removing an early block makes every later block of that prefix unreachable. Yet those stranded blocks still take up space. For this reason, SGLang's radix tree evicts leaves first. Mooncake Store tries to evict a group of related objects together, such as the separate K and V tensors of one entry. The group eviction is not atomic, so busy members can survive.

Watch for these failure modes in production:

- The PCIe or network link is shared with other traffic. So the measured load bandwidth can be far below the planning number.
- The engine reserves pinned host memory up front. That memory competes with everything else on the host.
- Cache keys must include anything that changes the KV, or a hit returns wrong values. Such inputs are the model, the weights version, the dtype (the number format, such as BF16) and the LoRA adapter. A LoRA adapter is a small set of extra low-rank weight matrices that fine-tunes the model.
- A remote tier adds tail latency: slow outliers among loads. For this reason, HiCache bounds prefetch waits, and vLLM can cap loads per request.

> **key:** Choose eviction by reuse pattern, not by habit. LRU is a fine default. Workloads with known future reuse do much better when the scheduler drives placement. Examples are queued multi-turn sessions and scheduled agent steps.

**Quiz:** A chatbot has 1,000 active sessions, and each session returns every 5 minutes. The host tier holds 600 sessions. Under strict LRU, what hit rate should you expect for returning sessions, and why?
A. About 60%, because the tier holds 60% of sessions
B. 100%, because LRU keeps recently active sessions
C. About 50%, because LRU and FIFO behave the same here
D. Close to 0%, because each session is the least recently used by the time it returns, so LRU evicted it moments before

*Answer:* D. Close to 0%, because each session is the least recently used by the time it returns, so LRU evicted it moments before. The access pattern is a cycle larger than the cache. LRU evicts the oldest session, which is exactly the next one to return. So every return misses. Each of these changes fixes the problem: admission filtering that keeps a fixed subset resident, a bigger tier (SSD) or scheduler look-ahead. Matching capacity alone does not fix it.

**Quiz:** An engineer configures an offload store whose keys are the hash of the token IDs only. Then they deploy a new fine-tuned version of the model behind the same store. What goes wrong?
A. Nothing: KV depends only on the tokens
B. Every lookup misses because the hashes change
C. Hits return KV computed by the old weights, silently corrupting outputs
D. The store evicts all old entries automatically on deploy

*Answer:* C. Hits return KV computed by the old weights, silently corrupting outputs. K and V are projections of hidden states through the model's weights. So different weights give different KV for the same tokens. Keys must include the model identity (and dtype, adapter, and similar). Otherwise the store serves stale KV as a hit.

## Lesson 7: Fewer bytes, more hits: KV compression and non-prefix reuse

Two limits remain from earlier lessons. First, slow tiers lose to recompute because KV is big. Second, a hit must be a contiguous prefix. LMCache ships one technique for each limit. **CacheGen** shrinks the stored bytes, and **CacheBlend** reuses chunks that are not a prefix.

Here is a tiny example first. An 8K-token prompt of Llama 3 8B has 1 GiB of KV. A read from an object store at 1 GB/s takes 1,074 ms, while recomputing takes 330 ms. So the tier is useless. Make the bytes about 7 times smaller, as CacheGen does below, and the read takes about 152 ms. Now the slow tier wins.

CacheGen (Liu et al., SIGCOMM 2024) encodes KV the way a video codec encodes frames. Three measured properties drive the design.

1. Within a layer and channel, nearby tokens have similar values. So CacheGen splits the context into groups of 10 tokens. It keeps the first token (the **anchor**) at 8-bit precision. It stores every other token as a **delta**: its difference from the anchor, which is concentrated near zero.
2. Errors in shallow layers hurt answers more than errors in deep layers. So CacheGen quantizes (stores with fewer bits) the deltas of the first third of the layers most finely. It quantizes the last third most coarsely.
3. Values grouped by layer and channel have low entropy. So an **arithmetic coder** packs the quantized deltas. An arithmetic coder is a lossless code that spends fewer bits on frequent symbols. It uses a probability table profiled offline for each layer and channel.

CacheGen decodes on the GPU, and pipelines the decoding with the transfer of the next chunk.

CacheGen also adapts to the network:

1. It splits a context into chunks (1.5K tokens by default in the paper).
2. It encodes each chunk at several quantization levels ahead of time.
3. It measures the throughput of the chunk it sent last.
4. For the next chunk, it picks the level that keeps loading within the TTFT target.

If bandwidth collapses, CacheGen sends the chunk as text and lets the GPU recompute it.

Reported results: KV 3.5 to 4.3x smaller than a quantization baseline at similar quality. The delay to fetch and process the context was 3.2 to 3.7x lower. On Mistral-7B with the LongChat dataset, 8-bit KV took 622 MB and CacheGen took 176 MB (3.5x). The quality score was 0.98 against 1.00. 8-bit is half the size of BF16, so CacheGen is about 7x smaller than the BF16 KV this course has been loading.

**Animation: 8K-token prompt, Llama 3 8B: load time at three KV sizes**
1. BF16 KV, as in the reload-or-recompute lesson: every tier but the object store beats the 330 ms prefill.
2. 8-bit KV halves every load. The object store still needs 537 ms, more than recomputing.
3. CacheGen-level compression, about 7x smaller than BF16: the object store now loads in 152 ms and beats prefill. Decoding time is assumed hidden behind the transfer, as CacheGen pipelines it.

$$
B^{\ast} = \frac{n\, b_{kv}\, F}{c \cdot \text{FLOPs}(n)}: \quad 3.26 \;(c=1),\quad 1.63 \;(c=2),\quad 0.46 \;(c \approx 7) \text{ GB/s at } n = 8192
$$
*The break-even bandwidth from the reload-or-recompute lesson, with the stored bytes divided by a compression ratio c. Any tier faster than B* is worth reading. Compression lowers the bar by exactly c.*

> **warn:** Compression is not free. CacheGen is lossy (0.98 vs 1.00 above), so measure answer quality. Its decoder also needs GPU time, and that time must stay hidden behind the transfer. Quantizing KV that stays in HBM is a separate topic. Here the goal is fewer bytes on a slow link.

Now the prefix rule. In retrieval-augmented generation (RAG), a prompt looks like [system][chunk A][chunk B][chunk C][question]. The next query retrieves the same chunks in a different order, or a different mix. With chained hashes, only the leading run of identical tokens hits. That run is the system prompt and at most the first chunk.

Earlier systems reused chunks anyway. Prompt Cache (Gim et al.) has the user declare reusable **prompt modules** in a schema. It gives each module its own range of position IDs, and concatenates their precomputed attention states. This **full KV reuse** keeps positions correct, but it ignores **cross-attention**. Cross-attention is CacheBlend's name for attention between chunks (not the encoder-decoder cross-attention of the Transformer course).

A chunk's KV was computed without seeing the chunks before it. So tokens whose meaning depends on an earlier chunk do not reflect that chunk. Answers that need facts from two chunks can go wrong.

CacheBlend (Yao et al., EuroSys 2025) reuses each chunk's KV wherever the chunk lands. It recomputes a few tokens per layer to restore cross-attention.

1. Fix positions. With rotary position embedding (RoPE), one multiplication by a rotation matrix moves a key to a new position. The fix is a cheap one-time step.
2. At the first layer, recompute every token. Measure each token's **KV deviation**: the distance between its reused KV and its freshly computed KV.
3. Keep the tokens with the largest deviation (**HKVD**, high-KV-deviation tokens). Recompute only those tokens at the next layer, and narrow the set slightly at each layer. The method works because tokens that deviate at one layer tend to deviate at the next.

In the paper, about 10 to 15% of tokens carried most of the deviation. A 15% recompute kept quality close to a full prefill. Compute is proportional to the tokens selected.

**Animation: Four cached chunks, reused in a new order (toy, 5 tokens each)**
1. Chunks A to D were retrieved before, and each chunk's KV was computed on its own and stored. The new query retrieves them in the order C, A, D, B.
2. Prefix caching walks from the first token: C1 is not where A1 was, so not one chunk hits. All 20 tokens are recomputed.
3. Full KV reuse loads every chunk with positions fixed. Fast, but A's tokens never attended to C, and D's never attended to C or A.
4. CacheBlend, layer 1: recompute all tokens once to see whose KV changes when the real preceding chunks are present. That is 1/32 of a full prefill for a 32-layer model.
5. Layers 2 to 32: only the 3 tokens with the largest deviation (15%) are recomputed; the rest use the loaded KV. Toy positions; real HKVD tokens are wherever cross-attention matters.

```
# CacheBlend-style estimate on Llama 3 8B (course cost model, 400 TFLOPS, 50 GB/s DRAM tier).
P, L, d, F, B = 6.979e9, 32, 4096, 400e12, 50e9
bkv = 2 * 32 * 8 * 128 * 2                     # 131,072 bytes per token
def prefill(n, start=0):                       # FLOPs for tokens start..n-1, causal
    m = n - start
    return 2*P*m + 2*L*d*(n*n - start*start)
chunks, q, r = 4 * 512, 32, 0.15               # 4 retrieved chunks, a 32-token question
n = chunks + q
full = prefill(n)
prefix = prefill(n, 512)                       # at best the first chunk is a cached prefix
load_ms = chunks * bkv / B * 1e3
sel = round(r * chunks)
# layer 1 recomputes every chunk token to find deviations; layers 2..32 recompute r of them
blend = (1/L + r*(L-1)/L) * prefill(chunks) + prefill(n, chunks)
reuse = prefill(n, chunks)                     # full KV reuse: only the question
ms = lambda f: f / F * 1e3
print(f"recomputed tokens per layer at {r:.0%}: {sel} of {chunks}")
print(f"full prefill      {ms(full):6.1f} ms")
print(f"prefix caching    {ms(prefix):6.1f} ms (first chunk hit at best)")
print(f"full KV reuse     {max(load_ms, 0) + ms(reuse):6.1f} ms (load {load_ms:.1f} + question {ms(reuse):.1f})")
lay_load, lay_comp = load_ms / L, ms(blend) / L
print(f"CacheBlend        compute {ms(blend):.1f} ms, load {load_ms:.1f} ms, "
      f"per layer {lay_comp:.2f} vs {lay_load:.2f} ms")
print(f"  pipelined TTFT  {max(load_ms, ms(blend)) + min(load_ms, ms(blend))/L:6.1f} ms")
```
*The course's cost model applied to CacheBlend. Simplified: real kernels, the deviation pass and the RoPE fixes add overhead. The output is in the next block.*

Output:

```
recomputed tokens per layer at 15%: 307 of 2048
full prefill        75.4 ms
prefix caching      57.4 ms (first chunk hit at best)
full KV reuse        6.6 ms (load 5.4 + question 1.2)
CacheBlend        compute 14.3 ms, load 5.4 ms, per layer 0.45 vs 0.17 ms
  pipelined TTFT    14.5 ms
```

The setup is four retrieved chunks of 512 tokens in a new order, plus a 32-token question. CacheBlend recomputes 307 of the 2,048 chunk tokens per layer. Loading the chunks' 268 MB from DRAM pipelines with that compute, layer by layer. So TTFT is about 14.5 ms, against 57.4 ms for the best case of prefix caching. This idealized model gives 4x over prefix caching and 5.2x over full prefill. On real hardware, the paper measured 2.2 to 3.3x lower TTFT than full KV recompute.

The same overlap logic picks the recompute ratio and the storage device. CacheBlend's loading controller chooses a ratio whose recompute time per layer hides behind the load time per layer. Take Llama-7B with a 4K context. A 15% recompute took 3 ms per layer, while loading a layer from NVMe took 16 ms, so the recompute was free. For Llama-70B, the numbers were 7 ms of recompute against 4 ms of loading, so the recompute was not free. With a fixed ratio, the controller can instead pick the cheapest device whose load time still hides the recompute.

LMCache exposes CacheBlend as a server option ([docs](https://docs.lmcache.ai/kv_cache_optimizations/cacheblend.html)): `lmcache server --engine-type blend`.

> **key:** Compression lowers the break-even bandwidth by the compression ratio. The lower bar can turn a slow tier from useless to worth reading. Position-independent reuse turns reordered RAG chunks into hits. Both techniques trade a little accuracy, so measure answer quality, not only TTFT.

**Quiz:** A RAG service caches each retrieved chunk's KV separately. It fixes RoPE positions when it concatenates chunks in a new order, and it skips all recomputation. Answers that need facts from two chunks get worse. Why?
A. The RoPE fix shifts every key by the wrong angle
B. Each chunk's KV was computed without attending to the chunks now before it, so cross-chunk dependencies are missing
C. Chained hashes collide when chunks are reordered
D. The question's KV is loaded from the cache instead of computed

*Answer:* B. Each chunk's KV was computed without attending to the chunks now before it, so cross-chunk dependencies are missing. The positions are fixed correctly. But KV at every layer after the first depends on what each token attended to. A chunk computed alone never saw its new neighbours, so its later-layer KV lacks that context. CacheBlend recomputes the few tokens whose KV deviates most, to restore the missing context.

**Quiz:** You serve Llama 3 8B with 8K-token prompts on a GPU that sustains 400 TFLOPS. You keep cold KV in an object store that delivers 1 GB/s. Which stored format makes reading beat recomputing?
A. BF16, as computed
B. 8-bit quantized KV
C. None: at 1 GB/s recomputing always wins
D. A CacheGen-style encoding about 7x smaller than BF16

*Answer:* D. A CacheGen-style encoding about 7x smaller than BF16. Recompute takes 330 ms. BF16 needs 1,074 ms and 8-bit needs 537 ms, so both are slower. At about 7x smaller, the read takes 152 ms, which is faster than prefill. The reason is that break-even bandwidth falls from 3.26 to about 0.46 GB/s.

## Lesson 8: Hands-on: configure an offload tier and measure it

This lesson turns the course into a procedure. You configure a CPU tier, run a workload that needs it, and check your measurements against the cost model. The serving commands need an NVIDIA GPU, and we did **not run them here**. Every measured number below comes from a published run. The simulator at the end runs on any CPU.

Start with sizing, with numbers you already have. Llama 3 8B stores 128 KiB per token. So 40 GB of free HBM holds about 305,000 tokens: 37 chat histories of 8K. Two hundred users whose histories grow to 8K need about 215 GB. A host tier matters in this regime: more active sessions than HBM holds, but fewer than DRAM holds.

```
# Not run here: needs an NVIDIA GPU (written on a machine without one).
# vLLM's built-in CPU tier: 200 GB of pinned host memory, LRU eviction.
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --kv-transfer-config '{
    "kv_connector": "OffloadingConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "cpu_bytes_to_use": 200000000000,
      "eviction_policy": "lru"
    }
  }'

# Alternative, also not run here: LMCache as a separate server
# (multiprocess mode; chunks default to 256 tokens).
lmcache server --l1-size-gb 200 --eviction-policy LRU
vllm serve meta-llama/Llama-3.1-8B-Instruct --kv-transfer-config \
  '{"kv_connector": "LMCacheMPConnector", "kv_role": "kv_both"}'
```
*Configurations from the vLLM KV offloading guide and the LMCache quickstart (not run here). Flags change between releases, so check the docs for your version.*

Three settings matter most.

- `cpu_bytes_to_use` is pinned host memory, counted across all workers of the engine, not per GPU. The vLLM guide says to make it larger than the aggregate GPU KV cache. The reason: vLLM copies blocks out as soon as they are computed. So a smaller CPU tier only mirrors what HBM already holds, and adds no hits.
- `block_size` (a multiple of the GPU block size) sets the transfer unit. Larger chunks mean larger, more efficient I/Os, but coarser lookups.
- `eviction_policy` is `lru` or `arc`, as in the eviction lesson.

Then measure. Run the same workload against vLLM alone and against vLLM with the tier. `vllm bench serve` reports TTFT percentiles. LMCache's `lmcache bench engine` has a long-document Q&A workload that sizes its document set from a target KV volume ([benchmarking guide](https://docs.lmcache.ai/getting_started/benchmarking.html)). Record three things.

- TTFT per turn, at p50 and p90, not only the mean.
- The tier's hit rate, in tokens. vLLM's `vllm:prompt_tokens_cached_by_source` splits cached prompt tokens by the tier that supplied them: `device` for HBM, `host` for DRAM, and `disk`. It sits next to the GPU-only `vllm:prefix_cache_hits` from the PagedAttention course. LMCache exports `lmcache_mp.lookup_hit` over `lmcache_mp.lookup_requested`, and counts only the contiguous prefix hit.
- Achieved load bandwidth: bytes loaded divided by load time. Compare it with the 50 GB/s you planned with.

Here is what to expect, from vLLM's published runs on one H100 with Llama-3.1-8B. The runs disabled GPU prefix caching to isolate CPU hits. A single request's TTFT fell by 2x to 22x, depending on prompt length. At 100K tokens, their chart shows about 6.8 s to compute against about 0.3 s to load. A transfer of 100K x 128 KiB = 13.1 GB in about 0.3 s is roughly 43 GB/s, close to the planning number.

Their throughput test sent 10,000 unique 512-token prefill requests at a controlled CPU hit rate. Throughput rose from about 42,500 tokens/s with no hits to about 389,000 with all hits. At all hits, KV moved at about 51 GB/s (389,000 tokens/s times 131,072 bytes). The chart's right axis shows about 47.5, the same rate in binary gigabytes. The curve between the two ends follows a simple model closely.

$$
T(h) = \frac{1}{\dfrac{1-h}{C} + \dfrac{h}{R}}, \qquad R = \frac{B}{b_{kv}} = \frac{51\ \text{GB/s}}{131{,}072\ \text{B}} \approx 389{,}000 \text{ tokens/s}
$$
*A fraction h of tokens is loaded (1/R seconds each), and the rest is computed (1/C each). Throughput is the harmonic mix. C and R are the measured endpoints.*

**Animation: Throughput vs CPU hit rate: model and vLLM's H100 measurements**
1. Points are read off vLLM's chart (approximate). The serial model tracks them within about 6 percent; perfect overlap of loads and compute would predict about 425K at 90% hits instead of the measured 218K.
2. The same tier behind a link shared down to 3 GB/s: R falls to about 23K tokens/s, below the compute rate, and more hits make throughput worse. Measure bandwidth before trusting hit rate.
3. A GPU that computes twice as fast (C = 85K) gains less from the same tier: the load rate did not change, so the gap between computing and loading narrowed.

```
import random
P, L, d, F, KV = 6.979e9, 32, 4096, 400e12, 131072  # Llama 3 8B
def pf(n, s=0):                       # prefill ms for tokens s..n-1
    return (2*P*(n-s) + 2*L*d*(n*n-s*s)) / F * 1e3
def run(hbm_gb, dram_gb, bw=50e9, users=200, turns=8, new=512):
    cap = [hbm_gb*1e9/KV, dram_gb*1e9/KV]   # capacity in tokens
    tier = [{}, {}]                          # LRU order: user -> tokens
    hist = [0]*users; turn = hist[:]
    order = [u for u in range(users) for _ in range(turns)]
    random.Random(0).shuffle(order)
    hits = dict(hbm=0, dram=0, miss=0); per = [[] for _ in range(turns)]
    for u in order:
        h = hist[u]
        if h == 0 or u in tier[0]: k, t = "hbm", pf(h+new, h)
        elif u in tier[1]:
            del tier[1][u]
            a, b = h*KV/bw*1e3, pf(h+new, h)  # layer-wise
            k, t = "dram", max(a, b) + min(a, b)/L
        else: k, t = "miss", pf(h+new)
        hits[k] += h > 0; per[turn[u]].append(t); turn[u] += 1
        hist[u] = h + 2*new   # question plus answer
        tier[0].pop(u, None); tier[0][u] = hist[u]
        for i in (0, 1):   # demote LRU downward
            while sum(tier[i].values()) > cap[i]:
                v = next(iter(tier[i])); size = tier[i].pop(v)
                if i == 0 and cap[1]: tier[1][v] = size
    n = sum(hits.values())
    print({k: f"{x/n:.0%}" for k, x in hits.items()},
          [round(sum(p)/len(p)) for p in per])
run(40, 0)            # HBM prefix cache only
run(40, 512)          # plus 512 GB DRAM at 50 GB/s
run(40, 512, bw=3e9)  # DRAM behind a shared link
```
*Runs on a CPU in well under a second (Python 3.15, standard library only). Simplified: whole sessions move between tiers. A session reaches DRAM only when HBM evicts it (vLLM copies blocks out at once). The GPU is otherwise idle, and TTFT excludes queueing. The output is in the next block.*

Output:

```
{'hbm': '39%', 'dram': '0%', 'miss': '61%'} [18, 31, 54, 88, 119, 161, 194, 256]
{'hbm': '39%', 'dram': '61%', 'miss': '0%'} [18, 19, 19, 20, 21, 22, 23, 23]
{'hbm': '39%', 'dram': '61%', 'miss': '0%'} [18, 28, 52, 89, 122, 166, 200, 262]
```

Each line shows where returning turns found their history, then the mean TTFT in ms for turns 1 to 8 (TTFT here excludes queueing). In this simulator, two hundred users return in random order to a 40 GB HBM cache that holds under a fifth of them. With HBM alone, 61% of their returns miss, and TTFT climbs to 256 ms by turn 8. A 512 GB DRAM tier turns every miss into a load and holds TTFT near 23 ms. Behind a link shared down to 3 GB/s, the same hits are slightly *worse* than recomputing by turn 8 (262 ms against 256 ms). A real planner compares load and recompute per request.

**Animation: Simulated mean TTFT per turn (200 users, 40 GB of HBM for KV)**
1. HBM prefix cache only: most returning users were evicted, so each turn recomputes a longer history.
2. With a 512 GB DRAM tier at 50 GB/s: every history is found in DRAM or HBM, and loading overlaps compute layer by layer.
3. Same tier, but the link is shared and delivers 3 GB/s: in this simulation hits are barely faster than recomputing, and slower by turn 8. The hit rate alone would have said 100%.

A sizing and topology checklist, before you trust a deployment:

- **Pinned memory.** The engine reserves the CPU tier up front, and the tier competes with everything else on the host. Eight GPUs with 40 GB of KV each need a tier well above 320 GB to add hits.
- **Shared links.** Find which GPUs, NICs and SSDs share a PCIe switch. Simultaneous reloads split the switch's uplink, as in the DGX-2 example of the first lesson.
- **NUMA** (non-uniform memory access: on a multi-socket server, each CPU has its own memory, and reaching another socket's memory is slower). Keep the host buffer on the CPU socket that the GPU is attached to. The vLLM docs note that the caches of its simple CPU offload connector follow the worker's NUMA policy (for example `--numa-bind`). A buffer on the other socket makes every copy cross the CPU interconnect.

- **SSD tier: bandwidth at your I/O size.** Divide bandwidth by chunk size to get the reads per second that the drive must sustain. For Llama 3 8B, a 16-token vLLM block that holds all layers is 2 MiB, about 2,900 reads/s at 6 GB/s. A 256-token LMCache chunk is 32 MiB, about 180 reads/s. vLLM's older layout split a block per layer into 32 KB pieces. At the same rate, the older layout means about 183,000 reads/s. The vLLM team reported that merging layers into one block raised offloading throughput by an order of magnitude.
- **GPUDirect Storage.** With an NVMe tier, GDS lets the SSD's DMA engine write into GPU memory without a bounce buffer in host memory ([overview](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html)). GDS is the dashed direct path in the first lesson's diagram.

Finally, the economics. Provider prompt caching puts a price on this same trade. Anthropic's API bills cache reads at a fraction of the base input price. The standard multiplier is 0.1x, and it is lower on some models. The API bills 5-minute cache writes at 1.25x and 1-hour writes at 2x.

A longer time to live is a request to keep KV somewhere for longer. In serving terms, a longer time to live means a bigger or deeper tier. The *PagedAttention and prefix caching* course's last lesson shows how these APIs mark a cacheable prefix.

> **warn:** A high hit rate is not a win by itself. Check achieved bandwidth and TTFT per turn too. A tier behind a congested link can hit 100% and still be slower than recomputing. A tier smaller than the GPU cache can report hits that HBM would have served anyway.

> **key:** Size the tier from KV bytes per token and the number of active sessions. Then check three numbers against the cost model: hit rate, achieved load bandwidth and TTFT per turn.

**Quiz:** After you deploy a DRAM tier, you measure 8 GB/s of load bandwidth instead of the 50 GB/s you planned. Which set of causes is most likely?
A. Pageable host buffers or many small transfers, the PCIe uplink shared with other GPUs or a NIC, or a buffer on the far NUMA socket
B. The GPU is too fast, HBM is too small, and the model is too large
C. LRU eviction, too many sessions, and prompts that are too long
D. BF16 instead of FP8, a mismatched tokenizer, and short prompts

*Answer:* A. Pageable host buffers or many small transfers, the PCIe uplink shared with other GPUs or a NIC, or a buffer on the far NUMA socket. The path sets the bandwidth. Pinned memory and large, contiguous transfers are needed to approach link speed (vLLM's 32 KB-per-layer layout was far slower than 2 MB blocks). Devices that use a switch uplink at the same time split it. A host buffer on the remote socket crosses the CPU interconnect. The other options affect hit rate or compute, not link bandwidth.

**Quiz:** A GPU holds 40 GB of KV cache. You enable vLLM's OffloadingConnector with `cpu_bytes_to_use` set to 30 GB. How many extra hits should the CPU tier add?
A. About 75% more, since 30 GB is 75% of HBM
B. Twice as many, since the cache doubles in size
C. It depends only on the eviction policy
D. Almost none: blocks are copied out as soon as they are computed, so a tier smaller than HBM only mirrors blocks HBM still holds

*Answer:* D. Almost none: blocks are copied out as soon as they are computed, so a tier smaller than HBM only mirrors blocks HBM still holds. Offloading is immediate, so the CPU tier holds copies of recent blocks, and most of those blocks are still in HBM. Only a tier larger than the aggregate GPU KV cache keeps blocks that HBM has already evicted. vLLM's tuning guide says exactly this.

## Sources

- [Gao et al., Cost-Efficient LLM Serving for Multi-turn Conversations with CachedAttention (USENIX ATC 2024)](https://arxiv.org/abs/2403.19708)
- [Liu et al., LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference](https://arxiv.org/abs/2510.09665)
- [LMCache docs: secondary KV storage and eviction](https://docs.lmcache.ai/mp/l2_storage/index.html)
- [vLLM docs: KV offloading (OffloadingConnector)](https://docs.vllm.ai/en/latest/features/kv_offloading_usage.html)
- [SGLang docs: HiCache design](https://docs.sglang.io/docs/advanced_features/hicache_design)
- [NVIDIA Dynamo docs: KV Block Manager (KVBM) design](https://docs.nvidia.com/dynamo/v1.4.2/knowledge-base/modular-components/kvbm/kvbm-design)
- [Qin et al., Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving](https://arxiv.org/abs/2407.00079)
- [Mooncake Store design document](https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/store/mooncake-store.md)
- [Jin et al., Compute Or Load KV Cache? Why Not Both? (Cake)](https://arxiv.org/abs/2410.03065)
- [Sheng et al., FlexGen: High-Throughput Generative Inference of LLMs with a Single GPU](https://arxiv.org/abs/2303.06865)
- [Lee et al., InfiniGen: Efficient Generative Inference of LLMs with Dynamic KV Cache Management (OSDI 2024)](https://arxiv.org/abs/2406.19707)
- [Llama Team, The Llama 3 Herd of Models (model hyperparameters)](https://arxiv.org/abs/2407.21783)
- [Liu et al., CacheGen: KV Cache Compression and Streaming for Fast LLM Serving (SIGCOMM 2024)](https://arxiv.org/abs/2310.07240)
- [Yao et al., CacheBlend: Fast LLM Serving for RAG with Cached Knowledge Fusion (EuroSys 2025)](https://arxiv.org/abs/2405.16444)
- [Gim et al., Prompt Cache: Modular Attention Reuse for Low-Latency Inference](https://arxiv.org/abs/2311.04934)
- [Sun et al., ShadowKV: KV Cache in Shadows for High-Throughput Long-Context LLM Inference](https://arxiv.org/abs/2410.21465)
- [Zhang et al., OPT: Open Pre-trained Transformer Language Models (model sizes)](https://arxiv.org/abs/2205.01068)
- [vLLM blog: Inside vLLM's new KV Offloading Connector (H100 measurements)](https://vllm.ai/blog/2026-01-08-kv-offloading-connector)
- [LMCache docs: Quickstart (multiprocess server and vLLM connector)](https://docs.lmcache.ai/getting_started/quickstart.html)
- [LMCache docs: Multi-server coordination (coordinator, key directory)](https://docs.lmcache.ai/mp/coordinator.html)
- [NVIDIA technical blog: Grace Hopper Superchip architecture in depth (NVLink-C2C)](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/)
- [NVIDIA technical blog: GPUDirect Storage (DGX-2 PCIe bandwidth measurements)](https://developer.nvidia.com/blog/gpudirect-storage/)
- [Anthropic docs: Prompt caching (pricing multipliers)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [NVIDIA H100 product page (PCIe Gen5 bandwidth)](https://www.nvidia.com/en-us/data-center/h100/)
