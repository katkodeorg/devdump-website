# Serving LLMs: KV cache, batching, paging and disaggregation

Generating text one token at a time turns LLM serving into a memory-management problem. The story runs from iteration-level batching to paged KV caches, prefix sharing and clusters that split prefill from decode.

## Why serving is a memory problem, not a FLOPs problem

A decoder-only transformer generates one token per forward pass. To avoid recomputing attention over the whole prefix every step, it stores each past token's key and value vectors for every layer: the **KV cache**. Reading that cache (plus all the weights) for a single new token is what makes decoding memory-bandwidth bound, while processing the prompt (**prefill**) is compute bound.

The cache is big. The vLLM paper works through OPT-13B: one token needs 2 (key and value) x 5120 (hidden size) x 40 (layers) x 2 bytes = 800 KB, so a 2048-token request can need up to 1.6 GB. With tens of GB on a GPU, only a few tens of requests fit at once, and batch size is what makes decoding cheap per token.

The naive server makes it worse in two ways. It batches whole requests, so a batch runs until its longest request finishes while short ones sit idle. And it reserves a contiguous slab of memory per request sized for the maximum length; the vLLM authors measured that existing systems used only 20.4% to 38.2% of KV cache memory for actual token states.

Everything in this thread attacks one of three things: how requests are scheduled into batches, how KV memory is allocated and shared, and how big the KV cache is in the first place.

## From request batches to iteration batches to pages

The first break came from [Orca](https://www.usenix.org/conference/osdi22/presentation/yu) (Yu et al., Seoul National University and FriendliAI, OSDI 2022). Its **iteration-level scheduling** re-forms the batch after every forward pass, so finished requests leave immediately and new ones join without waiting. Because requests in a batch have different lengths, Orca used **selective batching**: batch the matrix multiplies, but run attention per request. On GPT-3 175B the paper reports 36.9x higher throughput than FasterTransformer at the same latency. This idea is now usually called **continuous batching**.

Continuous batching exposed the memory problem. [vLLM](https://arxiv.org/abs/2309.06180) (Kwon et al., UC Berkeley, 2023) borrowed virtual memory from operating systems: **PagedAttention** stores the KV cache in fixed-size blocks that need not be contiguous, with a per-request block table mapping logical positions to physical blocks. Memory is allocated a block at a time as tokens are generated, which nearly eliminates fragmentation, and blocks can be shared copy-on-write between sequences, for example across parallel samples of one prompt. The paper reports 2 to 4x throughput over FasterTransformer and Orca at the same latency.

Paging made sharing cheap, and [SGLang](https://arxiv.org/abs/2312.07104) (Zheng et al., LMSYS, 2023) pushed sharing across requests. **RadixAttention** keeps finished requests' KV blocks in a radix tree keyed by token sequence, so any new request that starts with a cached prefix (a system prompt, few-shot examples, earlier chat turns) skips that part of prefill. The authors report up to 6.4x throughput on multi-call workloads. Automatic **prefix caching** is now a standard feature of open serving engines.

One scheduling problem remained: a long prefill entering a batch stalls every decode in it. Sarathi-Serve (Agrawal et al., Microsoft Research India, 2024) split prompts into **chunked prefills** and mixed them with decodes in stall-free batches, trading a little prefill speed for steady token latency.

## Splitting prefill from decode

Chunking softens the interference between the two phases but keeps them on the same GPUs, with the same parallelism plan. Two papers, written concurrently in late 2023 and early 2024, argued for separating them physically.

[Splitwise](https://arxiv.org/abs/2311.18677) (Patel et al., Microsoft, 2023) characterized production traces and found that the token-generation phase underuses compute and does not need the newest GPUs, so prompt and token phases can run on different machines, possibly different hardware, with the KV cache shipped over fast interconnect. [DistServe](https://arxiv.org/abs/2401.09670) (Zhong et al., Peking University and UC San Diego, 2024) framed the goal as **goodput**: the request rate a GPU can serve while meeting both a time-to-first-token (TTFT) target for prefill and a time-per-output-token (TPOT) target for decode. Putting the phases on separate GPU pools removes interference and lets each phase pick its own parallelism; the paper reports up to 7.4x more requests served under the same latency constraints.

[Mooncake](https://arxiv.org/abs/2407.00079) (Qin et al., Moonshot AI and Tsinghua, 2024), the serving platform for Kimi, made the KV cache itself the center of the design. It pools spare CPU, DRAM and SSD resources across the cluster into a disaggregated KV store, schedules requests by where their cached prefixes live, and rejects requests early when overloaded. The authors report that the architecture lets Kimi handle 75% more requests on real workloads.

The cost of disaggregation is transfer: every prompt's KV cache must cross the network before decoding can start, so it pays off only at scale and with fast links.

## Making the cache smaller and the context longer

The other lever is to store less. Architecture changes come first. Noam Shazeer's **multi-query attention** (2019) shares one key and value head across all query heads, shrinking the cache by the head count at some quality cost. **Grouped-query attention** (Ainslie et al., Google, 2023) is the middle ground: a few KV heads, each shared by a group of query heads, and a recipe to uptrain existing checkpoints into it. DeepSeek-V2's **multi-head latent attention** (2024) compresses keys and values into a small latent vector; the report says it cuts the KV cache by 93.3% relative to DeepSeek 67B.

At inference time, caches can be pruned or quantized. **H2O** (Zhang et al., 2023) observed that a few heavy-hitter tokens receive most attention and keeps those plus a window of recent tokens, evicting the rest. **StreamingLLM** (Xiao et al., MIT and Meta, 2023) found that keeping the first few tokens as **attention sinks** plus a recent window lets a model stream far past its training length. **KIVI** (Liu et al., 2024) quantizes keys per channel and values per token to 2 bits without tuning. Eviction and quantization are lossy, so their quality must be checked per task.

Long context also needs the model to understand far positions. Position Interpolation (Chen et al., Meta, 2023) rescales rotary position embeddings (RoPE) so a longer sequence maps into the trained range, and **YaRN** (Peng et al., 2023) refines this by interpolating different RoPE frequencies differently, reporting 10x fewer tokens than earlier methods for extension. When a single sequence no longer fits one device, **Ring Attention** (Liu, Zaharia and Abbeel, Berkeley, 2023) splits it across devices in a ring and overlaps passing KV blocks with blockwise attention.

## Where it is now: KV as a cluster-wide resource

Through 2025 and 2026, disaggregation went from papers to default infrastructure. In a [November 2025 retrospective](https://haoailab.com/blogs/distserve-retro), the DistServe authors call it the standard playbook for large-scale serving and list adopters including NVIDIA Dynamo, llm-d, Ray Serve, SGLang, vLLM, TensorRT-LLM, LMCache and Mooncake.

The open stacks reflect that. NVIDIA announced Dynamo at GTC in March 2025 as a disaggregated, KV-aware serving layer over engines such as vLLM, SGLang and TensorRT-LLM; the [Dynamo 1.0 post](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready) (March 2026) describes a router that weighs each worker's queue and cached KV blocks, and a block manager that moves KV between GPU, CPU, SSD and remote or object storage. Red Hat launched **llm-d** in May 2025 with CoreWeave, Google Cloud, IBM Research and NVIDIA as founding contributors, to do similar orchestration natively on Kubernetes with vLLM; its [1.0 release](https://github.com/llm-d/llm-d/releases/tag/v1.0.0) in October 2026 added multi-tenant flow control and rollouts that treat prefill and decode replicas as one unit. [LMCache](https://arxiv.org/abs/2510.09665) (October 2025) packages KV offload and cross-engine transfer as a separate layer, and its authors note a production lesson: context truncation can halve the prefix cache hit rate.

Research now targets what disaggregation exposes. KV transfer becomes the bottleneck, so KVServe (2026) picks KV compression settings online for the current bandwidth and latency budget, and TraCT (2025) moves KV over rack-scale CXL shared memory instead of the network. For mixture-of-experts models, MegaScale-Infer (ByteDance, 2025) splits attention and expert layers onto different GPUs, which the DistServe retrospective names as the next frontier.

## How it shows up in a production system

A modern serving deployment stacks these ideas. The engine runs continuous batching with paged KV and chunked prefill. A prefix cache turns repeated system prompts and multi-turn history into cache hits, which is also why managed APIs can price cached input tokens lower. A router in front sends each request to the replica most likely to already hold its prefix, balancing that against queue depth. At larger scale, prefill and decode run in separate pools sized to the workload's prompt and output lengths, with KV moved over RDMA or shared memory and spilled to CPU or SSD tiers.

The practical tuning questions are workload questions: how long are prompts versus outputs, how much prefix is shared, what TTFT and TPOT targets apply. Disaggregation helps most for long prompts under strict decode latency; for small models at low load, a single well-tuned engine with chunked prefill can be the cheaper choice.
