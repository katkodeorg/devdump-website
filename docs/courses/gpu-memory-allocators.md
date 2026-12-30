# GPU memory allocators and suballocation

How PyTorch's caching allocator, cudaMallocAsync pools, graph-private pools, expandable segments and static memory plans carve GPU memory, and how to read an out-of-memory error.

GPU and accelerators · Advanced · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/gpu-memory-allocators

Why it matters: GPU caching allocators reuse CPU allocator ideas on device memory.

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md), [Slab, bump/arena and buddy allocators](https://devdump.katkode.com/courses/slab-bump-buddy-allocators.md)

## What you will learn

- Explain why cudaMalloc per tensor stalls the CPU and how a caching allocator avoids it
- Compute rounded sizes, pool choice and segment size for a request under PyTorch's default rules
- Trace best-fit splitting and merging and measure fragmentation in an allocate/free sequence
- Explain stream-associated reuse, record_stream, cudaMallocAsync release thresholds and reuse policies
- Explain why graph capture needs a private pool and when two graphs can safely share one
- Choose between expandable segments, max_split_size_mb and equal-size blocks for a fragmentation problem
- Plan static buffer offsets from tensor lifetimes with greedy by size and compare to the lower bound
- Classify an OOM as fragmentation, leak or genuine peak from its message, memory_summary and a snapshot

## Lesson 1: Why frameworks do not call cudaMalloc for every tensor

A training step creates and destroys thousands of tensors: activations, gradients, temporary buffers inside each operator. Each one needs device memory. The obvious design is to call `cudaMalloc` when a tensor is created and `cudaFree` when it dies.

That design is slow for a reason you know from the GPU programming model: the CPU only *launches* kernels into a stream and runs ahead, while the GPU executes them later. A **stream** is CUDA's queue of GPU work: work in one stream runs in the order it was launched, while work in different streams may run at the same time. The CUDA Programming Guide states that managing memory with `cudaMalloc` and `cudaFree` causes the GPU to synchronize across all executing streams. `cudaFree` cannot hand memory back while a queued kernel might still touch it, so the CPU stops running ahead.

**Animation: A synchronizing free stalls the CPU's run-ahead**
1. Simplified model in illustrative time units (not measurements). The CPU launches kernel A (1 unit), and the GPU runs it for 9 units.
2. With cudaFree on A's input, the CPU must wait until kernel A finishes. Only then can it launch B, and the GPU sits idle while that launch happens.
3. With a caching allocator, free just returns the block to a pool on the CPU side. The CPU launches B immediately and the GPU runs A then B back to back: no idle gap.

The fix is the same idea as the slab and arena allocators from the prerequisite course: get memory from the expensive source rarely, in big pieces, and carve it up yourself. PyTorch's **CUDA caching allocator** obtains large **segments** with `cudaMalloc`, splits them into **blocks** for tensors, and when a tensor dies it puts the block back in a free pool instead of calling `cudaFree`. The next request of a fitting size is served from the pool with no driver call. NVIDIA's own answer, `cudaMallocAsync`, uses pools too; lesson 4 covers it.

Sizes in this course use binary units: a kibibyte (KiB) is 1024 bytes, a mebibyte (MiB) is 1024 KiB, or 1,048,576 bytes, and a gibibyte (GiB) is 1024 MiB. The allocator's constants are written in these units, so its numbers stay round.

**Animation: Where a tensor's memory comes from**
1. The allocator sits between tensors and the driver. It keeps two pools of cached free blocks, one for small requests and one for large ones.
2. First allocation of a 3 MiB tensor: the large pool is empty, so the allocator calls cudaMalloc for a 20 MiB segment and carves the tensor's block from it.
3. The tensor dies. Its block goes back into the large pool and merges with the free rest of the segment. No cudaFree, no synchronization.
4. Next iteration, the same 3 MiB request is served straight from the large pool. The driver is not involved at all.
5. By default, only torch.cuda.empty_cache() or an out-of-memory retry returns whole unused segments to the driver with cudaFree. An optional garbage_collection_threshold, used with a per-process memory limit, also frees old cached blocks.

Caching changes what memory numbers mean. PyTorch reports two:

- `torch.cuda.memory_allocated()`: bytes in blocks currently handed to tensors.
- `torch.cuda.memory_reserved()`: bytes in all segments the allocator holds, used or cached.

Tools such as `nvidia-smi` (the NVIDIA System Management Interface, a command-line tool that reports each GPU's memory use) see the driver's view, so cached memory still shows as used there. `torch.cuda.empty_cache()` releases cached segments that are entirely free; memory held by live tensors stays put. The bars below replay a short session, computed from the allocator's rules.

**Animation: Allocated vs reserved in a five-step session**
1. x = a 1000 MiB tensor. Sizes of 10 MiB or more get a segment of the size rounded up to 2 MiB, here exactly 1000 MiB.
2. y = a 3 MiB tensor. Requests between 1 and 10 MiB get a 20 MiB segment, so reserved jumps by 20 while allocated grows by 3.
3. del x. Allocated drops by 1000 but reserved does not move: the segment is cached for reuse, and nvidia-smi still counts it.
4. empty_cache(). x's 1000 MiB segment is entirely free, so it is returned with cudaFree. y's segment is still split around a live tensor, so its 20 MiB stays.
5. del y, then empty_cache() again: now the 20 MiB segment is fully free and is released too.

> **key:** A caching allocator turns slow, synchronizing driver calls into fast CPU-side bookkeeping. The price is that freed memory is *kept*, so reserved memory, not allocated memory, is what other processes on the GPU see.

> **warn:** Misconception: "nvidia-smi shows 20 GB used, so my tensors use 20 GB." It shows reserved memory plus the CUDA context: the driver's per-process state on the GPU, such as loaded kernel code and the driver's own buffers, which uses device memory that PyTorch's counters never include. Compare `memory_allocated()` with `memory_reserved()` before hunting for a leak.

One more consequence of carving segments shows up when a tensor crosses processes. `torch.multiprocessing` can send a CUDA tensor to another process through CUDA IPC (inter-process communication). A CUDA IPC handle, from `cudaIpcGetMemHandle`, names a whole `cudaMalloc` allocation, so the allocator exports the handle of the tensor's entire segment plus the block's offset inside it, and the receiver maps that segment.

The PyTorch docs then require the sending process to keep the original tensor as long as the receiving process retains a copy. So the producer's block cannot be freed and reused while a consumer still holds it, and if the consumer dies abnormally, the docs warn the memory can stay held for as long as the sender runs. Expandable segments (lesson 6) are not one cudaMalloc allocation, which is why they need a different sharing path.

**Quiz:** A script deletes its only large tensor and nvidia-smi still shows the same usage. What best explains this?
A. The tensor leaked because Python did not run its destructor
B. The caching allocator kept the freed block in its pool, so the memory is still reserved
C. cudaFree is asynchronous and will finish on the next kernel launch
D. nvidia-smi only refreshes once per training step

*Answer:* B. The caching allocator kept the freed block in its pool, so the memory is still reserved. With caching, a free returns the block to PyTorch's pool, not to the driver. memory_allocated() drops; memory_reserved() and nvidia-smi do not until empty_cache() or an OOM retry releases whole free segments.

**Quiz:** You call torch.cuda.empty_cache() while a 3 MiB tensor is alive in a 20 MiB segment. How much of that segment is returned to the driver?
A. All 20 MiB, because only 3 MiB is in use
B. 17 MiB, the free part
C. None of it, because the segment is split around a live block
D. 3 MiB, the live tensor is moved to the small pool

*Answer:* C. None of it, because the segment is split around a live block. The allocator can only cudaFree a whole segment, and only when no block in it is in use. A partly used segment keeps all of its memory reserved, including the free 17 MiB.

## Lesson 2: Rounding, the small and large pools, and segment sizes

Before searching for a block, the caching allocator normalizes the request. The rules below come from PyTorch's core C++ library, c10, in `c10/cuda/CUDACachingAllocator.cpp` and the constants in `c10/core/AllocatorConfig.h`:

1. **Round** the size up to a multiple of 512 bytes (minimum 512).
2. **Pick a pool**: rounded sizes up to 1 MiB use the *small pool*, larger ones the *large pool*. The two pools never share segments.
3. On a pool miss, **choose a segment size** for cudaMalloc: 2 MiB for small requests, 20 MiB for requests under 10 MiB, otherwise the request rounded up to a multiple of 2 MiB.

Several of these numbers can be changed with allocator options, which you set as comma-separated `option:value` pairs in the `PYTORCH_ALLOC_CONF` environment variable. Its older name, `PYTORCH_CUDA_ALLOC_CONF`, is kept as an alias for backward compatibility and is still the name PyTorch's out-of-memory message prints.

$$
r(s) = \max\!\left(512,\; 512\left\lceil \tfrac{s}{512} \right\rceil\right)
$$
*Default rounding of a request of s bytes. Rounding to a common grain means blocks freed by one tensor fit later tensors of nearly the same size.*

$$
\text{segment}(r) = \begin{cases} 2\ \text{MiB} & r \le 1\ \text{MiB} \\ 20\ \text{MiB} & 1\ \text{MiB} < r < 10\ \text{MiB} \\ 2\ \text{MiB} \cdot \lceil r / 2\ \text{MiB} \rceil & r \ge 10\ \text{MiB} \end{cases}
$$
*Segment size requested from cudaMalloc on a miss. The 20 MiB value is the default of the large_segment_size_mb option.*

**Animation: Tracing four requests through the sizing rules**
1. size = 4 bytes. round_size returns 512 (the 512-byte minimum).
2. 512 bytes is at most 1 MiB, so it goes to the small pool. If no cached block fits, a new segment of 2 MiB is requested from cudaMalloc.
3. size = 1,048,577 bytes. round_size returns 1,049,088 (next multiple of 512).
4. 1,049,088 bytes is more than 1 MiB, so it goes to the large pool. If no cached block fits, a new segment of 20 MiB is requested from cudaMalloc.
5. size = 3,145,728 bytes. round_size returns 3,145,728 (next multiple of 512).
6. 3,145,728 bytes is more than 1 MiB, so it goes to the large pool. If no cached block fits, a new segment of 20 MiB is requested from cudaMalloc.
7. size = 25,000,000 bytes. round_size returns 25,000,448 (next multiple of 512).
8. 25,000,448 bytes is more than 1 MiB, so it goes to the large pool. If no cached block fits, a new segment of 24 MiB is requested from cudaMalloc.

Why these choices? Small tensors are numerous, so packing them into shared 2 MiB segments avoids one driver call each: a 2 MiB segment holds 4096 blocks of 512 bytes. Medium tensors (1 to 10 MiB) share 20 MiB segments for the same reason. Tensors of 10 MiB or more get a segment of their own size rounded up to 2 MiB.

The source comment summarizes it: small requests are packed into 2 MB buffers, and requests between 1 MB and 10 MB allocate and split a 20 MB block. The comment says MB, but the constants are 2 x 1,048,576 and 20 x 1,048,576 bytes, so it means MiB.

**Predict:** A 3 MiB tensor is the very first allocation in a fresh process. How much does memory_reserved() report right after it?

*Answer:* **20 MiB.** 3 MiB is above the 1 MiB small-pool limit and below 10 MiB, so the miss triggers a 20 MiB segment. The tensor takes a 3 MiB block and the 17 MiB remainder stays free in the large pool, ready for the next medium tensor.

The 512-byte grain works well for small sizes but can hurt for big tensors whose sizes differ slightly, for example batch-dependent shapes: each lands in a block of its own exact size and they rarely reuse each other's blocks. The option `roundup_power2_divisions` rounds such sizes to one of N evenly spaced points between two powers of two. With 4 divisions, the points between 1024 and 2048 MiB are 1024, 1280, 1536 and 1792, so a 1200 MiB request becomes 1280 MiB. The PyTorch docs use the same arithmetic on the number 1200.

> **tip:** In the source, power-of-two rounding applies only when the size is larger than 512 times the number of divisions, and the per-interval settings span sizes from 1 MiB to 64 GiB. For tiny sizes the 512-byte rule still wins.

> **key:** Every request is rounded to 512 bytes, routed by size (at most 1 MiB small, otherwise large), and served from a block in that pool. Only a miss touches the driver, with a 2 MiB, 20 MiB or rounded-to-2-MiB segment.

**Quiz:** Which request goes to the large pool?
A. 1,048,577 bytes
B. 1,048,576 bytes (exactly 1 MiB)
C. 4 bytes
D. 524,288 bytes

*Answer:* A. 1,048,577 bytes. 1,048,577 rounds up to 1,049,088 bytes, which is above the 1 MiB small-pool limit. Exactly 1 MiB rounds to itself and is still at most 1 MiB, so it stays small.

**Quiz:** Why does a 25,000,000-byte request get a 24 MiB segment instead of a 20 MiB one?
A. Because 20 MiB segments are only for the small pool
B. Because large segments are always powers of two
C. Because cudaMalloc rounds every allocation to 8 MiB
D. Because the rounded size (about 23.8 MiB) is at least 10 MiB, so the segment is the size rounded up to a multiple of 2 MiB

*Answer:* D. Because the rounded size (about 23.8 MiB) is at least 10 MiB, so the segment is the size rounded up to a multiple of 2 MiB. 25,000,000 bytes rounds to 25,000,448 bytes, about 23.84 MiB. At 10 MiB or more the allocator asks for a segment rounded up to 2 MiB: 24 MiB. 20 MiB shared segments are only for 1 to 10 MiB requests.

## Lesson 3: Best fit, splitting and merging inside segments

Inside a pool, free blocks are kept in a sorted set ordered by stream, then size, with ties broken by allocation order and address. To serve a request, the allocator takes the first block that is at least as large: the **smallest block that fits**, called **best fit**. If that block is bigger than needed, it may **split** it: the front becomes the tensor's block and the rest goes back to the pool as a free block. Each block keeps pointers to its neighbors in the same segment, so on free the allocator can **merge** (coalesce) it with free neighbors. It is the free-list design from the allocators course, applied to device memory that the CPU never touches.

Two split rules matter for the trace below:

- **Small pool:** split if at least 512 bytes would remain.
- **Large pool:** split only if *more than 1 MiB* would remain (and the request is below `max_split_size_mb`, an optional size limit in MiB that is unlimited by default and explained below). A smaller leftover stays attached to the tensor's block as internal waste.

The figure replays a trace of nine operations on one stream, in MiB, simulated with these rules. Each cell is 1 MiB.

**Animation: A best-fit trace with splits, waste, a new segment and a merge**
1. malloc A = 4 MiB. The large pool is empty, so the allocator calls cudaMalloc for a 20 MiB segment (requests under 10 MiB get 20 MiB), then splits it: A takes 4 MiB and a 16 MiB free block stays in the pool.
2. malloc B = 6 MiB. Best fit is the only free block (16 MiB). The remainder 10 MiB is more than 1 MiB, so the block is split again. No driver call this time.
3. malloc C = 5 MiB. Same story: split the 10 MiB block into C and a 5 MiB remainder.
4. malloc D = 4 MiB. The best fit is the 5 MiB block, but the remainder would be only 1 MiB, and large-pool blocks split only when more than 1 MiB is left. D gets all 5 MiB; the red cell is internal waste.
5. free A. Its block returns to the pool. Its neighbor B is still in use, so there is nothing to merge with: a 4 MiB hole.
6. free C. Another hole, 5 MiB, between B and D. The segment now has 9 MiB free, but the largest hole is only 5 MiB. Fragmentation = 1 - 5/9 = 0.444.
7. malloc E = 7 MiB. No free block is 7 MiB or larger, even though 9 MiB is free in segment 1. The allocator must cudaMalloc a second 20 MiB segment. Reserved memory doubles to 40 MiB.
8. free B. Now B's freed block has free neighbors on both sides, so the allocator merges A's hole, B and C's hole into one 15 MiB block. Coalescing undid the fragmentation in segment 1.
9. malloc F = 14 MiB. The 13 MiB tail of segment 2 is too small, so best fit is the merged 15 MiB block. The leftover would be 1 MiB (not more than 1 MiB), so F takes all 15 MiB.

$$
F = 1 - \frac{\text{largest free block}}{\text{total free in segments}}
$$
*A simple external fragmentation measure: 0 when all free memory is one block, close to 1 when it is scattered in small pieces.*

**Animation: The same trace as numbers**
1. After malloc A=4: reserved 20, allocated 4, requested 4, free 16, largest free block 16 MiB, fragmentation 0.0.
2. After malloc B=6: reserved 20, allocated 10, requested 10, free 10, largest free block 10 MiB, fragmentation 0.0.
3. After malloc C=5: reserved 20, allocated 15, requested 15, free 5, largest free block 5 MiB, fragmentation 0.0.
4. After malloc D=4: reserved 20, allocated 20, requested 19, free 0, largest free block 0 MiB, fragmentation 0.0.
5. After free A: reserved 20, allocated 16, requested 15, free 4, largest free block 4 MiB, fragmentation 0.0.
6. After free C: reserved 20, allocated 11, requested 10, free 9, largest free block 5 MiB, fragmentation 0.444.
7. After malloc E=7: reserved 40, allocated 18, requested 17, free 22, largest free block 13 MiB, fragmentation 0.409.
8. After free B: reserved 40, allocated 12, requested 11, free 28, largest free block 15 MiB, fragmentation 0.464.
9. After malloc F=14: reserved 40, allocated 27, requested 25, free 13, largest free block 13 MiB, fragmentation 0.0.

Notice three different gaps. **Requested vs allocated** (25 vs 27 MiB at the end) is internal waste from rounding and unsplit leftovers. **Allocated vs reserved** is cached free memory. And **free vs largest free block** is external fragmentation: after step 6, 9 MiB were free but no 7 MiB request fit, so a new segment was reserved. PyTorch exposes these as `requested_bytes`, `allocated_bytes` and `reserved_bytes` in `torch.cuda.memory_stats()`, plus `inactive_split_bytes`, the free memory sitting inside split segments.

**Predict:** Why does the allocator refuse to split a large block when only 1 MiB or less would remain?

*Answer:* A sliver of 1 MiB or less would sit in the **large** pool, which only serves requests above 1 MiB, so it could only ever be used after merging with a neighbor. Giving it to the tensor instead keeps the pool free of tiny unusable blocks. The cost is internal waste, as with D (4 MiB requested, 5 MiB block).

Free memory trapped in split segments is the classic cause of the confusing message "tried to allocate X; Y reserved but unallocated". The allocator's out-of-memory (OOM) path is a chain: search the pool, then cudaMalloc, then (only if `max_split_size_mb` is set) release cached oversize blocks and retry, then free **all unsplit cached segments** and retry. In the source, the first release step is `release_available_cached_blocks` and the last is `release_cached_blocks`, which waits for outstanding events and then calls cudaFree, so it stalls the GPU. Neither runs during graph capture. Segments that contain even one live block cannot be released, so their holes do not help.

`max_split_size_mb` tackles this: blocks of at least that size are never split, so huge cached blocks are not chopped into pieces that strand memory. To still allow reuse, an oversize cached block may serve a request somewhat smaller than itself, up to `max_non_split_rounding_mb` larger (20 MB by default). The docs call `max_split_size_mb` a last resort for workloads that abort with OOM while showing many inactive split blocks, with a performance cost from zero to substantial.

> **warn:** Misconception: "OOM with lots of reserved memory means a leak." Often it is fragmentation: the free memory exists but in holes smaller than the request, inside segments that cannot be released because a live tensor still occupies part of them.

> **key:** Best fit plus split plus merge keeps reuse high, but a free hole only helps if it is big enough. Watch the gap between total free and the largest free block, not just the totals.

**Quiz:** After step 6 of the trace, a 7 MiB request arrives with 9 MiB free in segment 1. Why does it trigger a new cudaMalloc?
A. The 7 MiB request belongs in the small pool
B. The allocator never reuses a segment after a free
C. The free memory is two holes of 4 and 5 MiB; no single block is 7 MiB or larger
D. Segment 1 is reserved for tensors on another device

*Answer:* C. The free memory is two holes of 4 and 5 MiB; no single block is 7 MiB or larger. Blocks must be contiguous. The holes left by A (4 MiB) and C (5 MiB) are separated by live B, so best fit finds nothing of size 7 or more and a new 20 MiB segment is reserved.

**Quiz:** In the final state, memory_allocated() reports 27 MiB but tensors requested only 25 MiB. Where did the 2 extra MiB go?
A. Two unsplit leftovers of 1 MiB each, attached to D and F
B. Event bookkeeping for streams
C. The rounding of 7 MiB up to 8 MiB
D. Metadata headers stored in device memory

*Answer:* A. Two unsplit leftovers of 1 MiB each, attached to D and F. D asked for 4 MiB and got a 5 MiB block; F asked for 14 MiB and got 15 MiB. In both cases the remainder (1 MiB) was not more than 1 MiB, so the large pool refused to split. allocated_bytes counts whole blocks; requested_bytes counts what tensors asked for.

## Lesson 4: Streams: when a freed block is safe to reuse

A freed block may still be in use on the GPU. The CPU frees a tensor as soon as Python drops it, but kernels that read it may still be queued. Why is reusing that block right away safe at all?

Because PyTorch associates every block with the **stream** it was allocated on and only reuses it for requests on the **same** stream. Work in one stream runs in order, so any kernel that later uses the reused block is queued *behind* the kernels that used the old tensor. The stream order does the synchronization for free. That is why the free pools are sorted by stream first: a search never returns a block from another stream.

The danger is cross-stream use. If a tensor allocated on stream s0 is read by a kernel on side stream s1, freeing it lets s0 hand the block to a new tensor while s1's kernel may still be reading it. The fix is `tensor.record_stream(s1)`, which tells the allocator that stream s1 also uses this tensor's block. A CUDA **event** is a marker placed into a stream: it completes once all work queued on that stream before it has finished, and the CPU can check it without waiting. On free, the allocator records an event on every stream in the block's use set (the streams named by record_stream) and parks the block. Before later allocations it queries those events, and only when all have completed does the block return to its pool.

**Animation: record_stream delays reuse until the side stream is done**
1. A is allocated on s0, the current stream, so its block belongs to s0's part of the pool.
2. A kernel reading A is launched on side stream s1. record_stream tells the allocator that s1 also uses A's block.
3. Python drops A. Since A was used on another stream, the allocator does not free the block yet; it records an event on s1 marking the end of s1's queued work.
4. A new allocation on s0 arrives. The allocator polls the event; sum(A) has not finished, so A's block is not eligible and another block is used.
5. Later the event has completed. The block is merged back into s0's pool and can be reused safely. No device-wide synchronization was ever needed.

> **warn:** Forgetting record_stream and its alternative, calling s0.wait_stream(s1) before the free (which makes all later work on s0 wait for the work already queued on s1), is a silent data race, not a crash: the new tensor's kernel on s0 may overwrite memory that s1 is still reading. The PyTorch docs note the synchronization is needed even when the side stream only writes.

**Quiz:** Tensor A is allocated on s0, read by a kernel on s1, then deleted without record_stream. What can go wrong?
A. Nothing; the allocator always waits for all streams before reuse
B. The allocator raises an error because A was used on two streams
C. The block leaks and is never reused
D. s0 can reuse A's block for a new tensor while s1's kernel is still reading it

*Answer:* D. s0 can reuse A's block for a new tensor while s1's kernel is still reading it. Without record_stream the allocator only knows about s0. Reuse on s0 is ordered after s0's work, but nothing orders it after s1's kernel, so the new tensor can overwrite data s1 is still using.

NVIDIA built the same idea into the driver. Since CUDA 11.2, `cudaMallocAsync(&p, size, stream)` and `cudaFreeAsync(p, stream)` are **stream-ordered**: the allocation becomes valid at that point in the stream and the free takes effect when the stream reaches it, without synchronizing the device. Memory comes from a **memory pool** (`cudaMemPool_t`); each device has a default pool. Freed memory can be reused immediately by later allocations on the same stream, and by any stream once the freeing stream has been synchronized with the CPU. Whether another stream may reuse it earlier is set by per-pool reuse policies, which lesson 5 walks through with two-stream examples.

Pools hold on to freed physical memory only up to the **release threshold** (`cudaMemPoolAttrReleaseThreshold`). The NVIDIA blog notes the default is zero: on every stream, event or device synchronization, all unused pool memory goes back to the OS, and the next iteration's allocation pays the expensive path again. Setting the threshold high, for example `UINT64_MAX` (the largest 64-bit unsigned value, 2 to the 64 minus 1, which in effect means never release), keeps the memory cached; `cudaMemPoolTrimTo` shrinks the pool explicitly. PyTorch can use this allocator instead of its own via `PYTORCH_ALLOC_CONF=backend:cudaMallocAsync`; options such as `max_split_size_mb` are then ignored.

**Animation: Driver allocations in a loop that syncs every iteration**
1. Simplified model: each iteration allocates the same buffers with cudaMallocAsync, frees them with cudaFreeAsync, then synchronizes the stream. Iteration 1: both pools must get memory from the OS once.
2. Iteration 2: with threshold 0, the sync released everything, so the pool must allocate again. With a high threshold, the cached memory is reused.
3. Iteration 3: the default pool has gone to the OS three times; the configured pool still once. Memory footprint is the tradeoff: the cached pool holds its memory between iterations.

**RMM**, the RAPIDS Memory Manager (RAPIDS is NVIDIA's open-source suite of GPU data science libraries), packages the same building blocks as composable *memory resources*: `cuda_memory_resource` (plain cudaMalloc), `cuda_async_memory_resource` (cudaMallocAsync pools), `pool_memory_resource` (a coalescing, best-fit pool suballocator, like PyTorch's), and `binning_memory_resource`, which routes size ranges to different upstream resources, often fixed-size bins for small sizes and a pool for large ones. One caution from RMM's docs applies to every suballocator: Compute Sanitizer, NVIDIA's tool for finding memory errors in CUDA programs, reports accesses outside an allocation, but a block carved from one big allocation sits inside a valid one, so running past its end is invisible. PyTorch offers `PYTORCH_NO_CUDA_MEMORY_CACHING=1`, which turns caching off so every tensor gets its own cudaMalloc, for the same reason.

A worked composition shows which request goes where. RMM's binning resource keeps a map from bin size to resource. A request goes to the smallest bin at least as large as it, and anything larger than the largest bin goes straight to the binning resource's upstream. Bins built from a size range are `fixed_size_memory_resource`s, and each takes 128 blocks of its size from upstream when it is created, and 128 more whenever it runs out.

In the code below, bins of 1 KiB to 256 KiB sit on a coalescing pool, which sits on the driver's cudaMallocAsync pool. The nine bins take 128 x (1 + 2 + ... + 256) KiB = 128 x 511 KiB = 65,408 KiB, about 63.9 MiB, from the pool up front. Tiny requests then cost a free-list pop with no search; big ones get best fit with splitting and merging.

```
# Not run (needs an NVIDIA GPU). API names from RMM's Python bindings.
import rmm

async_mr = rmm.mr.CudaAsyncMemoryResource()          # driver's stream-ordered pool
pool = rmm.mr.PoolMemoryResource(async_mr, initial_pool_size="1GiB")
binned = rmm.mr.BinningMemoryResource(pool, 10, 18)  # bins of 2^10 ... 2^18 bytes
rmm.mr.set_current_device_resource(binned)

# Where requests go:
#   3,000 B   4 KiB bin   (smallest bin >= request; 1,096 B internal waste)
#   200 KiB   256 KiB bin
#   300 KiB   pool        (larger than every bin: best fit, split, coalesce)
#   64 MiB    pool        (carved from the 1 GiB it took from async_mr)
```
*Three layers: fixed-size bins for small sizes, a coalescing pool for the rest, and cudaMallocAsync underneath. The bin choice is RMM's lower_bound lookup on bin sizes.*

> **key:** Reusing a freed block on the same stream is safe without synchronization because stream order already serializes the old and new users. Cross-stream reuse needs events: record_stream in PyTorch, event dependencies in cudaMallocAsync pools.

**Quiz:** An inference server uses cudaMallocAsync and calls cudaStreamSynchronize after every request. Allocation latency is high on every request. Which change targets the cause?
A. Switch the frees to cudaFree
B. Allocate on a different stream for every request
C. Raise the pool's cudaMemPoolAttrReleaseThreshold so memory survives synchronization
D. Set max_split_size_mb in PYTORCH_ALLOC_CONF

*Answer:* C. Raise the pool's cudaMemPoolAttrReleaseThreshold so memory survives synchronization. With the default threshold of zero, each sync returns all unused pool memory to the OS, so the next request must allocate it again. A higher threshold keeps it cached. max_split_size_mb is ignored by the cudaMallocAsync backend.

## Lesson 5: Graph capture and custom pools: private pools and MemPool

A CUDA graph is captured once (CUDA records the kernels launched on a stream instead of running them) and then replayed with one launch. Why that pays off is covered in the *CPU and GPU co-scheduling* course, which is not a prerequisite; this lesson needs only that much. One line from that story matters here. PyTorch's docs: "A captured graph acts on the same virtual addresses every time it replays." If PyTorch freed that memory, a later replay could hit an illegal memory access; if it handed the memory to new tensors, the replay could corrupt their values.

So the virtual addresses a graph uses must stay reserved for it across replays. The caching allocator detects that a capture is underway and serves the capture's allocations from a **graph-private memory pool**. The pool stays alive until its `CUDAGraph` object and all tensors created during capture go out of scope.

Inside the private pool, allocation works as usual during capture: blocks are freed and reused, so the pool needs only the capture's high-water mark (peak), not the sum of everything it allocated. But the source comment adds the cost: the pool reserves that high-water mark away from the default pools for as long as the graph survives, whether it is idle or replaying.

By default every capture gets its own private pool. That is safe, since no replay can touch another graph's memory, but it adds up. Take two graphs whose workloads each allocate two 1 GiB temporaries (a 2 GiB peak) and keep a 256 MiB output, simulated below with the rules of lessons 2 and 3.

**Animation: Two captured graphs sharing one private pool**
1. Capture of g1, in its private pool. Each cell is 256 MiB. t1 and t2 are 1 GiB each, 10 MiB or more, so each gets its own cudaMalloc segment of exactly 1 GiB. Peak: 2 GiB.
2. Still in capture: free t1, then out1 (256 MiB) best-fits into S1 and splits it, since 768 MiB is left; then t2 is freed. g1 now holds 2 GiB that eager code can never use. Only out1 is live.
3. Capture g2 with pool=g1.pool(). Its t1 (1 GiB) reuses the free S2 with no cudaMalloc. Its t2 finds no free 1 GiB block (S1 has 768 MiB) and gets a new segment, S3.
4. g2 frees its t1, its out2 best-fits the 768 MiB block in S1, right after out1, and t2 is freed. Shared pool: 3 GiB reserved. Two private pools would hold 4 GiB.
5. Replay in the wrong order: g2, then g1. g1's replay writes its t1 across all of S1, where g2 put out2, so out2 is overwritten before anyone reads it. Replaying g1 then g2, the capture order, is safe.

**Animation: Reserved memory held by two captured graphs**
1. Simulated with lesson 2 and 3 rules, not measured. After capturing g1: both setups hold its 2,048 MiB high-water mark.
2. After capturing g2: separate pools hold 4,096 MiB; the shared pool 3,072 MiB, because g2 reused the segment g1 had freed. Not 2,048: g1's live output still splits S1.

```
# Not run (needs an NVIDIA GPU). Pattern from PyTorch's CUDA semantics notes.
g1 = torch.cuda.CUDAGraph()
g2 = torch.cuda.CUDAGraph()
# (create static inputs for g1 and g2, run warmups of their workloads...)
with torch.cuda.graph(g1):
    static_out_1 = g1_workload(static_in_1)
# hint: g2 may share g1's private pool
with torch.cuda.graph(g2, pool=g1.pool()):
    static_out_2 = g2_workload(static_in_2)

static_in_1.copy_(real_data_1)
static_in_2.copy_(real_data_2)
g1.replay()          # always in capture order,
g2.replay()          # never concurrently
```
*The pool argument is a hint to use a particular private pool. torch.cuda.make_graphed_callables does the same when given a tuple of callables.*

> **warn:** The docs' safety condition for sharing: the graphs are always replayed in the order they were captured and never concurrently. Graphs that do not depend on each other's outputs may also share, if they never run concurrently, but replaying one can clobber another's outputs unless you `clone()` them first. Inference servers that capture one graph per batch size rely on this; the docs name vLLM, an open-source LLM serving engine, as an example.

**Quiz:** Three graphs were captured into one shared pool in the order g1, g2, g3. Each request runs exactly one of them, chosen by batch size, and results are copied out before the next request. Is the sharing safe?
A. No, because sharing requires every replay to follow g1, g2, g3
B. No, because shared pools can only hold two graphs
C. Only if expandable_segments is enabled
D. Yes, as long as two graphs never run at the same time and each output is cloned or copied before another graph replays

*Answer:* D. Yes, as long as two graphs never run at the same time and each output is cloned or copied before another graph replays. The danger is one graph writing temporaries over memory where another graph left an output that is still needed. If replays never overlap and every output is copied out before the next replay, nothing still needed can be clobbered. The docs list this pattern for independent graphs and name inference servers with variable batch sizes.

CUDA itself has the same problem when graphs allocate. A `cudaMallocAsync` or `cudaFreeAsync` call captured into a graph becomes a **graph memory node** (an allocation or free node). The CUDA Programming Guide: graph allocations have fixed virtual addresses over the life of the graph, while the driver may change the physical memory behind them. Allocations whose lifetimes do not overlap inside a graph may share physical memory, and different graphs may map the same physical pages at different virtual addresses (virtual aliasing) when they cannot run at the same time, for example when launched into the same stream.

Mapping happens at launch, because the stream is unknown at instantiation; `cudaGraphUpload` does it ahead of time. Destroying a graph does not return its physical memory to the OS: `cudaDeviceGraphMemTrim` does, and `cudaGraphMemAttrReservedMemCurrent` reports how much the driver holds for graphs.

Sometimes memory must come from a different system allocator than `cudaMalloc`. `torch.cuda.memory.CUDAPluggableAllocator` loads alloc and free functions from a shared library. `change_current_allocator` swaps the allocator for the whole program, and only before the first allocation; if the new one has no caching, you lose every benefit of lessons 1 to 4.

`torch.cuda.MemPool` scopes it instead. A MemPool built with a pluggable allocator, used inside `with torch.cuda.use_mem_pool(pool):`, sends that region's allocations to the pool, and the caching rules still apply. The docs show it: two 1 MiB tensors land in one 2 MiB segment, and a third needs a second segment, exactly the small-pool rule from lesson 2. The docs' main example uses NCCL, the NVIDIA Collective Communications Library, which runs collectives across GPUs such as all-reduce (summing a tensor over all of them); its `ncclMemAlloc` is the system allocator.

**Animation: One caching allocator, several pools**
1. Every allocation goes through the same caching rules from lessons 2 and 3. What differs is which pool's free blocks it may use, and which function fills that pool on a miss.
2. During graph capture, the allocator serves requests from the graph's private pool. Its blocks are never handed to eager code while the graph and its tensors live.
3. Inside `with torch.cuda.use_mem_pool(pool)`, requests use the MemPool. On a miss it calls its own allocator, here ncclMemAlloc, but blocks are still split, cached and reused by the usual rules.

```
# Not run (needs NVIDIA GPUs with NCCL). Shortened from PyTorch's CUDA notes.
import torch, torch.distributed as dist
from torch.distributed.distributed_c10d import _get_default_group

dist.init_process_group(backend="nccl")
device = torch.device("cuda", torch.cuda.current_device())
backend = _get_default_group()._get_backend(device)
allocator = backend.mem_allocator          # ncclMemAlloc / ncclMemFree

pool = torch.cuda.MemPool(allocator)       # options: use_on_oom, no_split
with torch.cuda.use_mem_pool(pool):
    tensor = torch.arange(1024 * 1024 * 2, device=device)

backend.register_mem_pool(pool)            # ncclCommRegister on its buffers
dist.all_reduce(tensor[0:4])               # zero-copy NVLS reduction

del tensor, pool                           # last reference: memory returned
```
*The docs' example: all-reduce buffers from ncclMemAlloc, registered with NCCL, so the collective can use NVLink Switch reductions.*

Why bother? Buffers from `ncclMemAlloc` that are registered with NCCL let an all-reduce use NVLink Switch reductions (NVLS: the reduction is done by the switch that connects the GPUs over NVLink, NVIDIA's GPU-to-GPU interconnect), which the docs say can reduce contention between overlapping compute and communication kernels. The docs also list the catches. A MemPool's memory goes back to the system only when no tensor and no context manager still references it and the pool object is deleted. A block that the caching allocator split may not meet NCCL's alignment rules, and then NCCL falls back to another algorithm. And `ncclMemAlloc` can use more memory than requested, because NVLS buffers must meet NVLink multicast alignment rules. `use_on_oom=True` lets the default allocator borrow a pool's cached memory as a last resort before raising an OOM.

Back to the driver's pools from lesson 4. A pool reuses freed memory on the same stream at once, and on any stream after the freeing stream is synchronized with the CPU. Between those, three per-pool attributes decide whether another stream may reuse memory freed by `cudaFreeAsync` on stream A:

- `cudaMemPoolReuseFollowEventDependencies`: before getting more physical memory, follow dependencies set up with CUDA events.
- `cudaMemPoolReuseAllowOpportunistic`: reuse if the freeing stream has already executed past the free.
- `cudaMemPoolReuseAllowInternalDependencies`: if getting more memory from the OS fails, insert a dependency on the freeing stream and reuse.

All three are enabled by default, per the CUDA Runtime API reference; each is turned on or off with `cudaMemPoolSetAttribute`.

**Animation: Three reuse policies, one freed buffer**
1. Illustrative time units. Setup for all three: stream A runs kernel K on buffer p, then cudaFreeAsync(p). The free takes effect when A reaches it, at time 8. Can stream B get p?
2. FollowEventDependencies: A records an event after the free and B waits on it. The driver sees the free is ordered before B's allocation and gives B the memory of p without asking the OS.
3. AllowOpportunistic: no event links the streams. B allocates at time 12; the driver sees A has passed its free and reuses p. Had B allocated at time 5 it would get fresh memory, so the result depends on timing.
4. AllowInternalDependencies: B allocates at time 2 while K runs, and the OS has no more memory. The driver makes B wait for A's free and reuses p: the allocation succeeds, but B is now serialized behind A.

What each one risks, per the Programming Guide: opportunistic reuse "introduces run to run variance in allocation patterns based on the interleaving of CPU and GPU execution", and internal dependency insertion "can serialize work in unexpected and potentially non-deterministic ways" when you would rather synchronize explicitly on allocation failure. Event-dependency reuse has neither problem, because the dependency is one you created. Disabling a policy only removes that early reuse: memory still becomes reusable from any stream after a synchronization.

> **key:** A captured graph pins addresses, so its memory lives in a private pool until the graph dies. Sharing a pool between graphs is safe only when replays never overlap and no graph overwrites an output still needed: replay in capture order, or copy outputs out first. MemPool lets a code region use a different system allocator while keeping the caching rules.

**Quiz:** A team wants a multi-stream cudaMallocAsync program to reuse freed memory in the same pattern on every run, for debugging. Which pool setting fits?
A. Raise cudaMemPoolAttrReleaseThreshold to UINT64_MAX
B. Disable cudaMemPoolReuseAllowOpportunistic (and internal dependencies), keeping only event-based reuse
C. Enable cudaMemPoolReuseAllowInternalDependencies so allocations never fail
D. Call cudaDeviceGraphMemTrim after every iteration

*Answer:* B. Disable cudaMemPoolReuseAllowOpportunistic (and internal dependencies), keeping only event-based reuse. Opportunistic reuse depends on how far a stream has run when another stream allocates, which varies with timing; the guide names it as a source of run to run variance. Internal dependencies can also add non-deterministic serialization. Event-based reuse follows dependencies the program made. The release threshold and graph trimming do not affect cross-stream reuse decisions.

## Lesson 6: Expandable segments: growing one segment with virtual memory

Fixed segments have a structural weakness. Once cudaMalloc returns a segment, its size is frozen. PyTorch's docs describe the failure: a model runs at batch size N and builds segments sized for N; then a batch of N + 1 needs slightly larger tensors. Some fit into the old segments, imperfectly, leaving unusable slivers at the end; the rest need new segments. In a model 50+ layers deep the pattern repeats 50+ times.

The toy below, simulated with the rules from lessons 2 and 3, shows it on a GPU with 120 MiB available. Each cell is 2 MiB.

**Animation: Fixed segments: free memory exists, yet the allocation fails**
1. Iteration 1 (batch 8): three 24 MiB activations. Each is 10 MiB or more, so each gets its own cudaMalloc segment of exactly 24 MiB. Reserved 72 of the toy GPU's 120 MiB; 48 MiB stays unreserved.
2. End of iteration 1: all three tensors are freed. The segments stay cached in the large pool as three free 24 MiB blocks. Reserved is still 72 MiB.
3. Iteration 2 (batch 9) first allocates three 22 MiB tensors. Each lands in a cached 24 MiB block; the 2 MiB remainder is more than 1 MiB, so the block is split. Three 2 MiB slivers appear.
4. Then a 26 MiB tensor Y1. No cached block is big enough, so cudaMalloc gives a new 26 MiB segment. Reserved 98 MiB, unreserved 22 MiB.
5. Y2 needs 26 MiB. cudaMalloc fails (22 MiB unreserved). Freeing cached segments does not help: every cached block lives in a split segment. 28 MiB is free in total, yet the result is out of memory.

**Predict:** At the OOM, there are 6 MiB of slivers plus 22 MiB unreserved: 28 MiB free for a 26 MiB request. What would let the allocator use it?

*Answer:* Physically, the slivers and the unreserved memory are just pages on the same GPU. They are unusable only because each **segment is one fixed range of virtual addresses** given by cudaMalloc. If the allocator could map new physical memory right after the end of an existing range, a growing allocation would stay contiguous and the slivers would never form. That is what CUDA's virtual memory management API allows.

Since CUDA 10.2 the driver exposes the steps that cudaMalloc bundles together, much like `mmap` does on the CPU:

1. `cuMemAddressReserve`: reserve a range of virtual addresses (no memory yet).
2. `cuMemCreate`: allocate a physical memory chunk, sized to a multiple of the granularity from `cuMemGetAllocationGranularity` (the smallest size and alignment the driver can map for that kind of memory, queried at run time).
3. `cuMemMap`: map that chunk at an offset in the reserved range.
4. `cuMemSetAccess`: grant devices read/write access to the mapped range.

Unmapping (`cuMemUnmap`) and `cuMemRelease` undo it. NVIDIA's blog uses this to grow a vector in place without copying.

```
// grow a reserved range by one physical chunk (error checks omitted)
CUmemGenericAllocationHandle h;
cuMemCreate(&h, chunk, &prop, 0);            // physical memory
cuMemMap(base + mapped, chunk, 0, h, 0);      // place it after the mapped part
CUmemAccessDesc acc = {};
acc.location = prop.location;
acc.flags = CU_MEM_ACCESS_FLAGS_PROT_READWRITE;
cuMemSetAccess(base + mapped, chunk, &acc, 1);
mapped += chunk;
```
*The core of growing a segment. base was obtained once with cuMemAddressReserve; chunk is a multiple of the allocation granularity.*

With `PYTORCH_ALLOC_CONF=expandable_segments:True`, the allocator keeps one segment per stream (per pool) that grows on demand. It reserves address space for 1 1/8 of the GPU's total memory and maps physical memory in fixed chunks: 2 MiB for the small pool and the large segment size (20 MiB by default) for the large pool. Why more than the whole GPU? The source says the extra eighth "allows for some cases where we have to unmap pages earlier in the segment to put them at the end". Reserving costs only address space, and the source notes there is 256 TiB of it (newer versions can shrink it per stream with `expandable_segments_reserve`). The source notes mapping is expensive and its cost grows with the number of chunks, hence the larger chunks for large tensors. When growing, it maps at the lowest address that fits, so freed pieces tend to merge back into one block.

**Animation: Expandable segment: the same workload fits**
1. Iteration 1 with expandable_segments (VA = virtual address): one segment per stream. The three 24 MiB tensors tile from address 0 (72 MiB). Physical memory is mapped in 20 MiB chunks, so 4 chunks (80 MiB) are mapped; the rest is reserved address space only.
2. End of iteration 1: all freed. The mapped 80 MiB stays cached, and because the frees are adjacent they merge into one big free range instead of three separate segments.
3. Iteration 2: the three 22 MiB tensors tile from the lowest address, ending at 66 MiB. No 2 MiB slivers: the space after M3 is contiguous with the rest of the segment.
4. Y1 (26 MiB) goes at 66 to 92 MiB. The segment grows by mapping one more 20 MiB chunk (cuMemCreate plus cuMemMap) at its end: 100 MiB mapped.
5. Y2 (26 MiB) goes at 92 to 118 MiB after mapping a sixth chunk: 120 MiB mapped, 118 MiB live. The same workload that hit OOM with fixed segments now fits.

> **tip:** Simplified: the real allocator keeps the usual best-fit search over blocks in the segment, can unmap fully free chunks on OOM and remap them elsewhere, and rounds sizes as in lesson 2. The figure keeps only the effect that matters: one contiguous, growable range.

The tradeoffs, per the docs and source: initial allocation is slightly slower, and mapping changes involve some synchronous work with the GPU. `cudaDeviceEnablePeerAccess`, the call that lets kernels on one GPU read and write another GPU's memory directly, does not cover memory mapped with cuMemMap, so the allocator maps peers itself.

Cross-process sharing cannot use the usual CUDA IPC handle either, because that handle names one cudaMalloc allocation (lesson 1). The source's header comment still lists IPC as unsupported, but the current code shares an expandable segment on Linux by exporting its physical chunks as POSIX file descriptors (or fabric handles), and the environment variable `TORCH_CUDA_EXPANDABLE_SEGMENTS_IPC=0` turns that off. The option itself can be toggled at runtime with `torch.cuda.memory._set_allocator_settings`, so a program can turn it off around tensors that must be shared the usual way.

> **key:** Fixed segments freeze their size at cudaMalloc time, so shapes that drift leave slivers. Expandable segments separate virtual addresses from physical memory (reserve once, map chunks as needed), so the segment grows contiguously instead.

**Quiz:** Which workload benefits most from expandable_segments?
A. Batched inference where the batch size changes slightly between iterations
B. A model whose tensor shapes are identical every iteration
C. A job that only allocates 1 KiB tensors
D. A program that shares every CUDA tensor with worker processes via IPC

*Answer:* A. Batched inference where the batch size changes slightly between iterations. Fixed segments work well when sizes repeat exactly. Drifting batch sizes create slightly larger tensors that leave slivers in old segments. Small-only workloads already pack into 2 MiB segments, and a program that shares every tensor over IPC gains nothing from growable segments while needing their separate sharing path.

**Quiz:** In the fixed-segment toy, why could release_cached_blocks not rescue the Y2 allocation?
A. Because release_cached_blocks only works on the small pool
B. Because the device was out of virtual address space
C. Because Y2 was on a different stream
D. Because all cached free memory was inside segments that also held live tensors, and only whole unsplit segments can be released

*Answer:* D. Because all cached free memory was inside segments that also held live tensors, and only whole unsplit segments can be released. cudaFree releases a whole segment. Segments 1 to 3 each held a live 22 MiB tensor next to a 2 MiB hole, so none could be returned. The 22 MiB of unreserved memory alone was too small.

## Lesson 7: Planning memory ahead of time: lifetimes and static buffer offsets

Everything so far decides where a tensor goes at the moment it is created, without knowing what comes next. But when the whole graph of operations is known before it runs, as in an inference engine running a fixed model, allocation becomes an offline packing problem. Solve it once, then every run uses the same offsets in one preallocated block: no search, no splitting, no fragmentation at run time.

Pisarchyk and Lee (Google, 2020) frame it with one record per intermediate tensor: its **usage interval** [first op, last op], the indices of the first and last operator that use it as input or output in execution order, plus its size. Their rule: no two tensors with intersecting usage intervals can share memory. Tensors whose intervals do not intersect may.

A small example: seven intermediate tensors, T0 to T6, produced and consumed by ops 0 to 6. Most live for two ops, from the op that writes them to the op that reads them. T1 is a skip connection, written at op 1 and read again at op 4, like the residual input of a block. Sizes are in MiB, and all numbers below come from a script.

**Animation: Seven intermediate tensors and their lifetimes**
1. Op i runs during [i, i+1). Each bar spans a tensor's usage interval, from the op that writes it to the last op that reads it. T1 is a skip connection: written at op 1, read again at op 4.
2. At op 1, T0, T1 and T2 are live: 32 + 8 + 48 = 88 MiB. At op 3, T1, T3 and T4: 8 + 40 + 56 = 104 MiB, the largest of any op. No plan can use less than 104 MiB.
3. T2 (ops 1 to 2) and T4 (ops 3 to 4) are never live at the same time, so they may occupy the same bytes. Finding many such pairs is the whole game.

$$
\text{naive} = \sum_t s_t, \qquad \text{lower bound} = \max_{\text{op}} \sum_{t \,:\, f_t \le \text{op} \le l_t} s_t
$$
*s_t is tensor t's size and [f_t, l_t] its usage interval. The paper calls the inner sum the op's breadth: everything in it must be in memory while that op runs.*

The paper's **Greedy by Size for Offset Calculation** places one large arena and gives each tensor an offset in it:

1. Sort tensors by size, largest first.
2. For each tensor, look only at already placed tensors whose intervals intersect its own, in offset order, and find the gaps between them.
3. Take the smallest gap that fits; if none fits, place it after the highest of those tensors.

Large tensors go first because they are the hardest to fit; small ones fill the gaps left over. Note that step 2 ignores tensors whose lifetimes are disjoint, which is exactly how memory gets reused.

**Animation: Greedy by size: packing 7 tensors into one arena**
1. Each lane is one op; the axis is the offset in one arena, in MiB. Largest first: T4 (56 MiB, live at ops 3 to 4). Nothing is placed yet, so it goes at offset 0.
2. T2 (48 MiB, ops 1 to 2) never overlaps T4 in time, so it ignores T4 and takes offset 0 too: the same bytes, used at different times.
3. T3 (40 MiB, ops 2 to 3) overlaps T2 at op 2 and T4 at op 3. No gap below them fits, so it goes right after the highest of them: offset 56.
4. T0 (32 MiB, ops 0 to 1) overlaps only T2 (0 to 48). It goes at 48; T3 at 56 is irrelevant because their lifetimes are disjoint.
5. T5 (24 MiB, ops 4 to 5) overlaps only T4 (0 to 56), so it lands at 56, reusing bytes T3 and T0 used earlier.
6. T6 (16 MiB, ops 5 to 6) overlaps only T5 (56 to 80). The gap from 0 to 56 is the smallest that fits, so it takes offset 0.
7. Last and smallest, the skip connection T1 (8 MiB, ops 1 to 4) overlaps T0, T2, T3, T4 and T5; the first free spot is 96. Arena: 104 MiB, equal to the lower bound.

```
# Greedy by Size for Offset Calculation (Pisarchyk and Lee, Algorithm 3)
tensors = [  # name, first op, last op, size in MiB
    ("T0", 0, 1, 32), ("T1", 1, 4, 8), ("T2", 1, 2, 48), ("T3", 2, 3, 40),
    ("T4", 3, 4, 56), ("T5", 4, 5, 24), ("T6", 5, 6, 16)]

def plan(tensors):
    placed = []                                   # (offset, size, first, last)
    offsets = {}
    for name, f, l, size in sorted(tensors, key=lambda t: -t[3]):
        prev, best, best_gap = 0, None, None
        for off, sz, f2, l2 in sorted(placed):    # by offset
            if max(f, f2) <= min(l, l2):          # lifetimes overlap
                gap = off - prev
                if gap >= size and (best_gap is None or gap < best_gap):
                    best, best_gap = prev, gap    # smallest gap that fits
                prev = max(prev, off + sz)
        offsets[name] = prev if best is None else best
        placed.append((offsets[name], size, f, l))
    return offsets, max(o + s for o, s, _, _ in placed)

offsets, total = plan(tensors)
naive = sum(t[3] for t in tensors)
bound = max(sum(s for _, f, l, s in tensors if f <= op <= l) for op in range(7))
print("offsets:", offsets)
print(f"naive {naive} MiB, plan {total} MiB, lower bound {bound} MiB")

# Output (Python 3.15):
# offsets: {'T4': 0, 'T2': 0, 'T3': 56, 'T0': 48, 'T5': 56, 'T6': 0, 'T1': 96}
# naive 224 MiB, plan 104 MiB, lower bound 104 MiB
```
*Algorithm 3 of the paper in Python, run on the example; the output is real.*

**Predict:** Now let a dynamic allocator handle the same seven tensors as they appear, in program order: put each at the lowest free offset that fits, and free it after its last use. Will it also need 104 MiB?

*Answer:* **No: 184 MiB.** T0 goes at 0, then the long-lived T1 at 32 and T2 at 40. When T0 dies, its 32 MiB hole is too small for T3 (40 MiB), so T3 goes on top at 88. When T2 dies, the holes are 0 to 32 and 40 to 88, both too small for T4 (56 MiB), so T4 goes to 128. The small T1 pins the middle. This is fragmentation caused by lifetimes, which the *Memory fragmentation* course treats in depth. The planner wins because it sees the future.

**Animation: Arena size for the same seven tensors**
1. Giving every tensor its own memory costs the sum, 224 MiB. The lower bound, the largest set live at one op, is 104 MiB.
2. Online first fit in program order, lowest free offset, freeing each tensor after its last use: 184 MiB. The 8 MiB T1 lands at 32 between T0 and T2, so the holes they leave are too small for T3 and T4.
3. Greedy by size, which sees all lifetimes in advance: 104 MiB, the lower bound. Same tensors, same order of execution, 80 MiB less.

The paper compares two ways to share. **Shared Objects** assigns each tensor to one of a few whole buffers, each sized for the largest tensor ever placed in it; it suits GPU textures, which must be used whole. **Offset Calculation** places tensors at offsets in one arena; it works for CPU memory and GPU buffers, but not for textures. A Shared Objects solution converts to an Offset one by laying the buffers end to end, but not the reverse. Here both reach 104 MiB (buffers of 56, 40 and 8 MiB).

On real models, Greedy by Size for offsets reaches the lower bound on MobileNet v1 and v2, Inception v3, PoseNet and BlazeFace; for MobileNet v2 that is 5.742 MB against 26.313 MB naive. On DeepLab v3 it is 4.653 MB, within 8% of the 4.320 MB bound, and the paper recommends trying both Greedy by Size and Strip Packing Best-fit before the first inference. The authors thank the TensorFlow Lite team for adopting these strategies in its memory manager.

The limits are the flip side of the gains. The plan needs every size known in advance; the paper says tensors with dynamically changing sizes need the algorithm rerun as sizes become known, and it applies the strategies to inference only, since training must keep intermediates alive for the backward pass. That is why training frameworks keep a runtime caching allocator, and why dynamic shapes fall back to one.

Running a plan needs an API that lets you choose offsets. On Apple GPUs that is a placement heap (`MTLHeapType.placement`), which Apple's docs recommend "when you need direct control over memory use and heap fragmentation". Lesson 9 runs this exact plan on one.

> **warn:** Misconception: "memory sharing between tensors needs a smart runtime allocator." A runtime allocator can only react to the request in front of it. When lifetimes are known, an offline plan can reach the lower bound, as here, while a simple online first-fit policy on the same requests needed 77% more memory here (184 versus 104 MiB); how much an online allocator loses depends on the order and sizes.

> **key:** Static planning turns allocation into packing rectangles of size x lifetime. The lower bound is the largest set of tensors live at one op; greedy by size often reaches it. It needs static shapes; a caching allocator does not.

**Quiz:** A tensor U of 48 MiB has usage interval [2, 5] and is placed second. T, already at offset 0, is 64 MiB with interval [6, 8]. Where does greedy by size put U?
A. At offset 0, because T's lifetime does not intersect U's
B. At offset 64, right after T
C. In a new arena, because 48 MiB does not fit in T's 64 MiB
D. At offset 16, to align U's end with T's end

*Answer:* A. At offset 0, because T's lifetime does not intersect U's. Only placed tensors whose usage intervals intersect the new one constrain it. [2, 5] and [6, 8] do not intersect, so U sees an empty arena and takes offset 0, reusing T's bytes at a different time.

**Quiz:** Why does the paper sort tensors by size, largest first?
A. Because larger tensors are always live longer
B. Because the arena size must be a power of two
C. Because large tensors are hardest to place, while small ones can fill the gaps that remain
D. Because execution order puts the largest tensors first

*Answer:* C. Because large tensors are hardest to place, while small ones can fill the gaps that remain. Placing big rectangles first leaves small leftover gaps that later, smaller tensors fit into. Placing small tensors first can strand them in the middle, as T1 did for the online allocator, forcing big ones to the top.

## Lesson 8: Equal-size blocks, and diagnosing an out-of-memory error

Variable sizes are the root of fragmentation. If every allocation is the same size, any free block fits any request, and external fragmentation disappears. LLM serving uses exactly this for the KV cache (the stored keys and values of earlier tokens): vLLM allocates one large chunk of device memory once, divides it into equal KV blocks of a fixed number of tokens (16 by default), and gives each request a block table that maps its logical blocks to physical ones, so a request's waste is bounded by its one partly filled last block. The block pool is a suballocator *on top of* whatever allocator provided the big chunk, like a slab cache sitting on pages. The mechanism, the kernel that reads through block tables, and the measured waste numbers belong to the *PagedAttention and prefix caching* and *LLM inference systems and KV-cache memory management* courses.

**Quiz:** Why does a pool of equal-size KV blocks have no external fragmentation?
A. Because blocks are always allocated at adjacent addresses
B. Because the GPU defragments memory in the background
C. Because any free block can satisfy any request for a block, so free memory is never too scattered to use
D. Because each request's maximum length is reserved up front

*Answer:* C. Because any free block can satisfy any request for a block, so free memory is never too scattered to use. External fragmentation means free memory exists but not in a usable shape. With one block size and a block table for indirection, any free block is usable by any request, so all free blocks count.

When a PyTorch job runs out of memory, measure before turning knobs. `torch.cuda.memory._record_memory_history()` starts recording every allocation and free with stack traces; `torch.cuda.memory._dump_snapshot("snap.pickle")` saves the history plus the current segments and blocks; dropping the file on [pytorch.org/memory_viz](https://pytorch.org/memory_viz) shows an Active Memory Timeline of live tensors and an Allocator State History of each segment and how it is split. Pass `max_entries` to bound the history, since the default keeps every event. The snapshot only sees memory from PyTorch's allocator: NCCL's own internal buffers or raw cudaMalloc calls by other libraries are invisible to it (a MemPool like lesson 5's is tracked).

```
# Not run (needs an NVIDIA GPU). train_step is your own training step.
import torch

torch.cuda.memory._record_memory_history(max_entries=100_000)
try:
    for step in range(5):
        train_step()
finally:
    torch.cuda.memory._dump_snapshot("snap.pickle")
    torch.cuda.memory._record_memory_history(enabled=None)

print(torch.cuda.memory_summary())  # allocated, reserved, inactive split
```
*Record a few steps, dump a snapshot for memory_viz, then stop recording. memory_summary prints the same counters the trace lesson computed.*

Before any snapshot, read the out-of-memory error (OOM) message itself. By the time it is raised, the allocator has already searched its pools, called cudaMalloc, and freed every cached segment that held no live block, then retried. The source spells out what that leaves: the only memory still reserved but unallocated sits in segments split around a live block.

Below is a worked case from the simulator in lesson 9, on a toy GPU of 6,912 MiB (6.75 GiB): 3,000 MiB of weights, and 16 layers that each keep two activations, of batch x 2 MiB and batch x 3 MiB, until the backward pass. One step runs at batch 40, the next at batch 47. The message and table are formatted with PyTorch's own templates (the OOM string in CUDACachingAllocator.cpp, `_format_size` from `memory_summary`) but filled with simulated numbers, not a real GPU.

```
CUDA out of memory. Tried to allocate 142.00 MiB. GPU 0 has a total
capacity of 6.75 GiB of which 122.00 MiB is free. Of the allocated memory
6.48 GiB is allocated by PyTorch, and 156.00 MiB is reserved by PyTorch but
unallocated. If reserved but unallocated memory is large try setting
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.

        Metric         | Cur Usage  | Peak Usage |
--------------------------------------
 Allocated memory      |   6634 MiB |   6634 MiB |
       from large pool |   6634 MiB |   6634 MiB |
       from small pool |      0 MiB |      0 MiB |
--------------------------------------
 GPU reserved memory   |   6790 MiB |   6910 MiB |
       from large pool |   6790 MiB |   6910 MiB |
       from small pool |      0 MiB |      0 MiB |
--------------------------------------
 Non-releasable memory | 159744 KiB | 159744 KiB |
       from large pool | 159744 KiB | 159744 KiB |
       from small pool |      0 KiB |      0 KiB |
```
*Simulated, not run on a GPU: the toy run's OOM message (process details omitted) and an excerpt of memory_summary rows (the real table also has Tot Alloc and Tot Freed columns and more metrics).*

**Predict:** The job wants a 142 MiB segment. 122 MiB is free on the device and 156 MiB is reserved but unallocated, 278 MiB together. Is this a leak, a genuine peak, or fragmentation?

*Answer:* **Fragmentation.** The free pieces add up to more than the request, yet none is big enough. Non-releasable memory (`inactive_split_bytes`) equals the whole 156 MiB of reserved-but-unallocated memory, so all of it is free blocks inside split segments. A snapshot shows six 26 MiB holes: batch-47 activations of 94 MiB landed in cached 120 MiB blocks from batch 40, and 120 minus 94 is more than 1 MiB, so each block was split. The largest free block is 26 MiB, far below 142.

**Animation: Three simulated OOMs on the same toy GPU, read by their numbers**
1. Fragmentation (batch 40 then 47): 156 MiB reserved but unallocated plus 122 MiB free could hold the 142 MiB segment, but only in pieces. With expandable_segments the same run finishes: peak allocated 6,761 MiB, reserved 6,780 MiB.
2. Leak (every step keeps a 64 MiB tensor in a list): allocated at the end of each step climbs 3,064, 3,128, ..., 3,704 MiB instead of returning to the 3,000 MiB of weights. At the OOM nothing is cached: reserved equals allocated.
3. Genuine peak (batch 50 from a fresh start): the step needs 3,000 + 16 x (100 + 150) = 7,000 MiB on a 6,912 MiB GPU. Reserved equals allocated, nothing is stranded, and expandable segments fail too.

Each case has a signature, and each has a different fix:

- **Fragmentation:** reserved but unallocated is large and equals non-releasable (inactive split) memory, and the request is no bigger than device-free memory plus that, but bigger than the largest free block. Fix the shape problem: `expandable_segments:True` first, `max_split_size_mb` as the documented last resort.
- **Leak:** allocated at the same point of every step keeps rising; at the OOM, reserved is close to allocated. No allocator option helps. Use the snapshot's stack traces on the blocks that survive between steps to find who holds them.
- **Genuine peak:** reserved is close to allocated and the step's live set really exceeds the GPU. Shrink the peak: a smaller batch, or keep fewer activations alive at once.

`memory_summary` has no "largest free block" row; the snapshot has the blocks. The helper below computes it per pool from `torch.cuda.memory_snapshot()`.

```
# Not run (needs an NVIDIA GPU). Field names from the snapshot docs.
import torch

def free_space_report():
    out = {}
    for seg in torch.cuda.memory_snapshot():          # one dict per segment
        pool = seg["segment_type"]                    # "small" or "large"
        r = out.setdefault(pool, {"inactive": 0, "largest": 0, "split": 0})
        split = len(seg["blocks"]) > 1
        for b in seg["blocks"]:
            if b["state"] == "inactive":              # free for reuse
                r["inactive"] += b["size"]
                r["largest"] = max(r["largest"], b["size"])
                if split:
                    r["split"] += b["size"]           # cannot be cudaFree'd
    return {p: {k: v / 2**20 for k, v in r.items()} for p, r in out.items()}

try:
    train_step()
except torch.OutOfMemoryError:
    print(free_space_report())                        # MiB per pool
    raise
```
*Classify an OOM from inside the process: total inactive bytes, the largest single free block, and the part that sits in split segments, per pool.*

Two more cases the docs cover:

- **Shapes vary slightly between steps:** expandable segments, or `roundup_power2_divisions` (lesson 2) so nearby sizes share blocks.
- **Latency spikes from the sync-and-free-all path in a server:** `garbage_collection_threshold` (for example 0.8) reclaims old unused blocks earlier, before that path triggers, but only when a per-process limit is set with `torch.cuda.set_per_process_memory_fraction`: once usage passes 80% of that limit, the allocator frees the cached blocks that have gone unused longest.

A leak is often a reference cycle holding tensors; the snapshot's stack traces point to it.

> **tip:** How the garbage collector picks blocks, from the source: each cached block records how many free-block searches its pool had done when it was cached, and its age is the number of searches since. On a pool miss, before cudaMalloc, unsplit large-pool blocks at least as old as the average are freed, repeating until usage is under the threshold, without first synchronizing on outstanding events as the full release path does. The current source runs this only when a per-process memory limit is set.

> **key:** All of these allocators are the same pattern at different layers: grab big memory rarely, carve it with your own rules, and choose block sizes that match the workload. Equal sizes kill external fragmentation; growable virtual ranges kill slivers; stream order makes reuse cheap.

**Quiz:** A training job OOMs. memory_allocated is 30 GB, memory_reserved is 39 GB on a 40 GB GPU, and memory_summary shows 8 GB of inactive split blocks. What should you try first?
A. Enable expandable_segments to avoid stranded slivers in fixed segments
B. Call empty_cache() before every step
C. Switch to a smaller block size for the KV cache
D. Lower garbage_collection_threshold to 0.1

*Answer:* A. Enable expandable_segments to avoid stranded slivers in fixed segments. 8 GB free inside split segments is fragmentation, which empty_cache cannot release because those segments hold live tensors. Expandable segments target exactly that; max_split_size_mb is the documented fallback.

**Quiz:** After every training step you print memory_allocated(): 3.1, 3.2, 3.3, 3.4 GiB, while memory_reserved() stays just above it. The job OOMs on step 40. Which change addresses the cause?
A. Set expandable_segments:True so the slivers disappear
B. Find what keeps tensors alive between steps, using the snapshot's stack traces for blocks that survive each step
C. Call torch.cuda.empty_cache() at the end of every step
D. Raise max_split_size_mb so large blocks are not split

*Answer:* B. Find what keeps tensors alive between steps, using the snapshot's stack traces for blocks that survive each step. Allocated memory at the same point of each step should be flat. A steady climb with reserved close to allocated is a leak: live tensors, not stranded free space. Allocator options only rearrange free memory, and empty_cache releases only free segments. The snapshot records a stack trace for every live block.

## Lesson 9: Build it: an allocator simulator, a Metal heap and a real snapshot

Rules stick when you run them. This lab has three parts. Part 1 runs anywhere: a Python simulator of the caching allocator from lessons 2 and 3 (512-byte rounding, small and large pools, 2 and 20 MiB segments, best fit, the split rule, merging, a free set per stream, the OOM retry), checked against the numbers this course already showed. Part 2 uses Metal, Apple's GPU programming interface, because a Metal heap is a real GPU suballocator you can inspect on a Mac laptop, and it reports the same quantities. Part 3 needs an NVIDIA GPU, for example a hosted notebook: record a real snapshot.

The simulator is a model, not PyTorch: it keeps one free list instead of sorted sets, ignores events, max_split_size_mb and garbage collection, and treats an expandable segment as a block list that grows at its end (keeping the 1 MiB large-pool split rule there, where PyTorch splits down to 512 bytes).

```
# cachesim.py: a toy model of PyTorch's CUDA caching allocator
import math
MiB = 1024 * 1024

def round_size(n):                      # 512-byte grain
    return max(512, 512 * math.ceil(n / 512))

def segment_size(r):                    # size asked of cudaMalloc on a miss
    if r <= MiB:
        return 2 * MiB
    if r < 10 * MiB:
        return 20 * MiB
    return 2 * MiB * math.ceil(r / (2 * MiB))

class Block:
    def __init__(self, seg, size):
        self.seg, self.size = seg, size
        self.used, self.req = False, 0
        self.prev = self.next = None

class Segment:
    def __init__(self, size, small, stream):
        self.size, self.small, self.stream = size, small, stream
        self.head = Block(self, size)

    def blocks(self):
        b = self.head
        while b:
            yield b
            b = b.next

class Allocator:
    def __init__(self, capacity, expandable=False):
        self.capacity, self.expandable = capacity, expandable
        self.segments = []

    def reserved(self):
        return sum(s.size for s in self.segments)

    def _blocks(self):
        return [b for s in self.segments for b in s.blocks()]

    def allocated(self):
        return sum(b.size for b in self._blocks() if b.used)

    def requested(self):
        return sum(b.req for b in self._blocks() if b.used)

    def free_blocks(self):
        return [b for b in self._blocks() if not b.used]
```
*cachesim.py, part 1: sizing rules and the data structures. A Segment is one cudaMalloc result; Blocks form a linked list inside it.*

```
    # ---- part 2: malloc = best fit, else a new or grown segment ----
    def malloc(self, n, stream=0):
        r = round_size(n)
        small = r <= MiB
        fits = [b for b in self.free_blocks() if b.size >= r
                and b.seg.small == small and b.seg.stream == stream]
        b = min(fits, key=lambda b: b.size) if fits else None
        if b is None:
            b = self._grow(r, small, stream) if self.expandable \
                else self._new_segment(r, small, stream)
        if b is None and not self.expandable:
            self._release_unsplit()          # the OOM path's last resort
            b = self._new_segment(r, small, stream)
        if b is None:
            raise MemoryError(f"OOM on {r / MiB:.0f} MiB")
        left = b.size - r                    # split rule per pool
        if left >= 512 if small else left > MiB:
            rest = Block(b.seg, left)
            rest.prev, rest.next = b, b.next
            if b.next:
                b.next.prev = rest
            b.next, b.size = rest, r
        b.used, b.req = True, n
        return b

    def _new_segment(self, r, small, stream):
        size = segment_size(r)
        if self.reserved() + size > self.capacity:
            return None
        seg = Segment(size, small, stream)
        self.segments.append(seg)
        return seg.head

    def _release_unsplit(self):
        self.segments = [s for s in self.segments
                         if s.head.used or s.head.next]
```
*Part 2, continuing the Allocator class: best fit within the same pool and stream, a new segment on a miss, the release-unsplit retry, and the split rule.*

```
    # ---- part 3: expandable segments and free with merge ----
    def _grow(self, r, small, stream):
        chunk = 2 * MiB if small else 20 * MiB
        seg = next((s for s in self.segments
                    if s.small == small and s.stream == stream), None)
        if seg is None:
            seg = Segment(0, small, stream)
            seg.head.used = True             # placeholder, removed below
            self.segments.append(seg)
        tail = list(seg.blocks())[-1]
        have = 0 if tail.used else tail.size
        need = chunk * math.ceil((r - have) / chunk)
        if self.reserved() + need > self.capacity:
            return None
        if tail.used and tail.size == 0:     # first chunk of a new segment
            tail.used = False
        elif tail.used:
            new = Block(seg, 0)
            tail.next, new.prev, tail = new, tail, new
        tail.size += need                    # map chunks at the end
        seg.size += need
        return tail

    def free(self, b):
        b.used, b.req = False, 0
        if b.next and not b.next.used:       # merge with right neighbour
            b.size += b.next.size
            b.next = b.next.next
            if b.next:
                b.next.prev = b
        if b.prev and not b.prev.used:       # merge with left neighbour
            b.prev.size += b.size
            b.prev.next = b.next
            if b.next:
                b.next.prev = b.prev
```
*Part 3: expandable mode maps 2 or 20 MiB chunks at the end of one segment per pool and stream; free merges with free neighbours on both sides.*

**Animation: Stepping the simulator through steps D and E of lesson 3**
1. malloc D = 4 MiB. Rounded, it stays 4,194,304 bytes, which is above 1 MiB, so it searches the large pool of stream 0.
2. Free blocks at this point: only the 5 MiB tail of segment 1. It is the only candidate, so best fit returns it.
3. left = 1 MiB. The large pool splits only when more than 1 MiB would remain, so D keeps the whole 5 MiB block: 1 MiB of internal waste.
4. Later, after A and C are freed: malloc E = 7 MiB. The free blocks are 4 and 5 MiB, so fits is empty.
5. A miss: _new_segment asks for 20 MiB, because 7 MiB is between 1 and 10 MiB. Reserved goes from 20 to 40 MiB.
6. left = 13 MiB, more than 1 MiB, so the block is split: E gets 7 MiB and a 13 MiB free block goes back to the pool.

```
# replay.py: check the simulator against this course
from cachesim import Allocator, MiB

def stats(a):
    free = [b.size for b in a.free_blocks()]
    frag = 1 - max(free) / sum(free) if free else 0.0
    return (a.reserved() // MiB, a.allocated() // MiB,
            a.requested() // MiB, round(frag, 3))

# Lesson 3: the nine-step best-fit trace (sizes in MiB)
a = Allocator(capacity=80 * 1024 * MiB)
A = a.malloc(4 * MiB); B = a.malloc(6 * MiB)
C = a.malloc(5 * MiB); D = a.malloc(4 * MiB)
a.free(A); a.free(C)
assert stats(a) == (20, 11, 10, 0.444), stats(a)
E = a.malloc(7 * MiB)
assert stats(a) == (40, 18, 17, 0.409), stats(a)
a.free(B); F = a.malloc(14 * MiB)
assert stats(a) == (40, 27, 25, 0.0), stats(a)
print("best-fit trace:", stats(a))

# Lesson 6: batch N, then N + 1, on a 120 MiB toy GPU
for expandable in (False, True):
    a = Allocator(capacity=120 * MiB, expandable=expandable)
    xs = [a.malloc(24 * MiB) for _ in range(3)]
    for x in xs:
        a.free(x)
    ms = [a.malloc(22 * MiB) for _ in range(3)]
    y1 = a.malloc(26 * MiB)
    try:
        y2 = a.malloc(26 * MiB)
        result = "fits"
    except MemoryError as e:
        result = str(e)
    free = sum(b.size for b in a.free_blocks()) // MiB
    print(f"expandable={expandable}: {result}, reserved"
          f" {a.reserved() // MiB} MiB, free in segments {free} MiB")

# Output (Python 3.15):
# best-fit trace: (40, 27, 25, 0.0)
# expandable=False: OOM on 26 MiB, reserved 98 MiB, free in segments 6 MiB
# expandable=True: fits, reserved 120 MiB, free in segments 2 MiB
```
*replay.py: the assertions are the numbers from lesson 3's bars, and the last two lines reproduce lesson 6's fixed and expandable toys. The output is real.*

Extensions worth doing: add `max_split_size_mb` (never split blocks at or above it) and rerun lesson 8's workload (allocate 3,000 MiB, then per layer batch x 2 and batch x 3 MiB, 16 layers, free in reverse; batch 40 then 47 on 6,912 MiB); add a second stream and check that a block freed on stream 0 is not reused by stream 1; add a `pool` field to model graph-private pools and reproduce the 3,072 versus 4,096 MiB of lesson 5.

Part 2: a real GPU suballocator. In Metal, Apple's GPU programming interface, an `MTLHeap` is a memory pool from which you suballocate buffers. In an automatic heap Metal places each buffer; `usedSize` is the size of all resources in the heap, and `maxAvailableSize(alignment:)` is the largest resource you could allocate now, which Apple's docs say "measures fragmentation within the heap". The program creates a 16 MiB heap, fills it with four 3 MiB buffers, and releases them out of order.

```
// heap.swift (part 1): an automatic Metal heap. Build: swiftc -O heap.swift
import Metal
let dev = MTLCreateSystemDefaultDevice()!
let KiB = 1024, MiB = 1024 * 1024
let sa = dev.heapBufferSizeAndAlign(length: 3 * MiB, options: .storageModePrivate)
print("3 MiB buffer in a heap: size \(sa.size), align \(sa.align)")

let d = MTLHeapDescriptor()
d.size = 16 * MiB
d.storageMode = .private
d.type = .automatic                         // Metal chooses each offset
let heap = dev.makeHeap(descriptor: d)!
func show(_ tag: String) {
    print(tag.padding(toLength: 22, withPad: " ", startingAt: 0),
          "used \(heap.usedSize / KiB) KiB, heap \(heap.currentAllocatedSize / KiB) KiB,",
          "largest new buffer \(heap.maxAvailableSize(alignment: sa.align) / KiB) KiB")
}
show("empty")
var bufs: [MTLBuffer?] = (0..<4).map { _ in
    heap.makeBuffer(length: 3 * MiB, options: .storageModePrivate) }
show("4 x 3 MiB")
bufs[1] = nil; bufs[3] = nil               // release two buffers
show("released #1 and #3")
bufs[2] = nil
show("released #2")
```
*A Swift host for Metal; the only GPU work is buffer allocation inside a 16 MiB heap.*

```
3 MiB buffer in a heap: size 3145728, align 256
empty                  used 0 KiB, heap 16384 KiB, largest new buffer 16384 KiB
4 x 3 MiB              used 12288 KiB, heap 16384 KiB, largest new buffer 4096 KiB
released #1 and #3     used 6144 KiB, heap 16384 KiB, largest new buffer 7168 KiB
released #2            used 3072 KiB, heap 16384 KiB, largest new buffer 13312 KiB
```
*Output with Metal on macOS 26.7.1; two runs gave identical numbers.*

Read it as in lesson 3. With buffers #1 and #3 released, 10 MiB is free (16 minus 6 in use), but the largest new buffer is 7 MiB: #3's hole has merged with the 4 MiB tail, while #1's hole is cut off by #2. That is $F = 1 - 7/10 = 0.3$. Releasing #2 joins the holes into one 13 MiB range, so this allocator coalesces neighbours just as the CUDA one does.

The second program runs lesson 7's plan on a placement heap, where the app picks every offset (in 64 KiB units, so the 104 MiB plan becomes a 6,656 KiB heap). The GPU addresses confirm T4, T2 and T6 share the same bytes, and Metal accepts overlapping placements without complaint: keeping lifetimes disjoint is the app's job. One observation: this placement heap reports `usedSize` 0.

```
// heap.swift (part 2): the static plan from lesson 7 on a placement heap
let u = 64 * KiB                                 // 1 plan MiB = 64 KiB here
let plan: [(String, Int, Int)] = [("T4", 0, 56), ("T2", 0, 48), ("T3", 56, 40),
    ("T0", 48, 32), ("T5", 56, 24), ("T6", 0, 16), ("T1", 96, 8)]
let p = MTLHeapDescriptor()
p.size = 104 * u
p.storageMode = .private
p.type = .placement                              // we choose each offset
let ph = dev.makeHeap(descriptor: p)!
var placed: [MTLBuffer] = []
for (name, off, size) in plan {
    let b = ph.makeBuffer(length: size * u, options: .storageModePrivate,
                          offset: off * u)!
    placed.append(b)
    print(name, "offset \(off * u / KiB) KiB, gpuAddress - first =",
          "\((b.gpuAddress - placed[0].gpuAddress) / UInt64(KiB)) KiB")
}
print("placement heap: size \(ph.size / KiB) KiB, used \(ph.usedSize / KiB) KiB")

// Output (Metal, macOS 26.7.1):
// T4 offset 0 KiB, gpuAddress - first = 0 KiB
// T2 offset 0 KiB, gpuAddress - first = 0 KiB
// T3 offset 3584 KiB, gpuAddress - first = 3584 KiB
// T0 offset 3072 KiB, gpuAddress - first = 3072 KiB
// T5 offset 3584 KiB, gpuAddress - first = 3584 KiB
// T6 offset 0 KiB, gpuAddress - first = 0 KiB
// T1 offset 6144 KiB, gpuAddress - first = 6144 KiB
// placement heap: size 6656 KiB, used 0 KiB
```
*The plan's offsets, used as-is. Output from a real run is in the comments.*

Frameworks on Apple silicon keep the same allocated-versus-cached split as PyTorch's CUDA allocator. In MLX, Apple's array framework for machine learning, `mx.get_active_memory()` is memory in use, `mx.get_cache_memory()` is memory "not currently used that has not been returned to the system allocator", and `mx.set_cache_limit(0)` disables the cache. PyTorch's MPS backend reports `torch.mps.current_allocated_memory()`, which excludes its allocator's cached pools, against `torch.mps.driver_allocated_memory()`, which includes them, and offers `torch.mps.empty_cache()`. The code below follows those docs and was not run.

```
# Not run (needs MLX, and PyTorch with MPS).
# The same allocated-versus-cached split on Apple silicon, from the docs.
import mlx.core as mx
a = mx.zeros((64, 1024, 1024)); mx.eval(a)       # 256 MiB of float32
print(mx.get_active_memory(), mx.get_cache_memory())
del a                                            # freed into MLX's cache
print(mx.get_active_memory(), mx.get_cache_memory())
mx.set_cache_limit(0)                            # 0 disables the cache
mx.clear_cache()                                 # cache memory back to 0

import torch
x = torch.zeros(64, 1024, 1024, device="mps")
print(torch.mps.current_allocated_memory(),      # tensors only
      torch.mps.driver_allocated_memory())       # includes cached pools
del x
torch.mps.empty_cache()                          # release unoccupied cache
```
*Not run. API names and meanings from the MLX memory management docs and PyTorch's torch.mps docs.*

Part 3, on an NVIDIA GPU: record the allocator's history while batch sizes drift, dump a snapshot and open it at pytorch.org/memory_viz. In the Allocator State History, select the last event and look for segments where a live block sits next to an inactive one: those are the split segments that `inactive_split_bytes` counts. Then restart with `expandable_segments:True` and compare `memory_reserved()` and `inactive_split_bytes`. Lesson 8's `free_space_report()` gives the same answer from inside the process.

```
# Not run; for a hosted notebook with an NVIDIA GPU.
import torch
torch.cuda.memory._record_memory_history(max_entries=100_000)
for bs in (40, 47, 40, 47):                      # drifting batch sizes
    x = torch.randn(bs, 4096, 1024, device="cuda")
    loss = model(x).sum(); loss.backward()
    print(bs, torch.cuda.memory_allocated() >> 20,
          torch.cuda.memory_reserved() >> 20,
          torch.cuda.memory_stats()["inactive_split_bytes.all.current"] >> 20)
torch.cuda.memory._dump_snapshot("fixed.pickle")  # open in pytorch.org/memory_viz
torch.cuda.memory._record_memory_history(enabled=None)
# Then restart the kernel with, before importing torch:
#   os.environ["PYTORCH_ALLOC_CONF"] = "expandable_segments:True"
# rerun, and compare memory_reserved and inactive_split_bytes.
```
*Not run (needs an NVIDIA GPU). model is any small network; the snapshot API is from PyTorch's Understanding CUDA Memory Usage page.*

> **key:** The same three numbers tell the story on every allocator you can inspect: memory in use, memory held, and the largest piece you could get now. A simulator that reproduces them for known traces is the fastest way to test an allocator idea before touching a GPU.

**Quiz:** In the Metal run, after releasing #1 and #3, the heap reports 6 MiB used and a 7 MiB largest new buffer in a 16 MiB heap. What would a 9 MiB buffer request do?
A. Succeed, because 10 MiB is free
B. Succeed after Metal compacts #2 and #4 toward the start of the heap
C. Succeed only on a placement heap
D. Fail, because no contiguous 9 MiB range is free even though 10 MiB is free in total

*Answer:* D. Fail, because no contiguous 9 MiB range is free even though 10 MiB is free in total. maxAvailableSize reports the largest resource that can be allocated now: 7 MiB. The 10 MiB of free space is split into a 3 MiB hole and a 7 MiB range. Heaps do not move live buffers, and a placement heap would only let you choose offsets, not create contiguous space.

## Sources

- [PyTorch docs: CUDA semantics, memory management](https://docs.pytorch.org/docs/stable/notes/cuda.html)
- [PyTorch source: c10/cuda/CUDACachingAllocator.cpp](https://github.com/pytorch/pytorch/blob/main/c10/cuda/CUDACachingAllocator.cpp)
- [PyTorch source: c10/core/AllocatorConfig.h (size constants)](https://github.com/pytorch/pytorch/blob/main/c10/core/AllocatorConfig.h)
- [PyTorch docs: Understanding CUDA Memory Usage](https://docs.pytorch.org/docs/stable/torch_cuda_memory.html)
- [PyTorch blog: Understanding GPU Memory 1](https://pytorch.org/blog/understanding-gpu-memory-1/)
- [CUDA Programming Guide: Stream-Ordered Memory Allocator](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/stream-ordered-memory-allocation.html)
- [NVIDIA blog: Using the CUDA Stream-Ordered Memory Allocator, Part 1](https://developer.nvidia.com/blog/using-cuda-stream-ordered-memory-allocator-part-1/)
- [NVIDIA blog: Introducing Low-Level GPU Virtual Memory Management](https://developer.nvidia.com/blog/introducing-low-level-gpu-virtual-memory-management/)
- [CUDA Programming Guide: Virtual Memory Management](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html)
- [RAPIDS RMM (memory resources)](https://github.com/rapidsai/rmm)
- [Kwon et al., Efficient Memory Management for LLM Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [CUDA Programming Guide: CUDA Graphs (graph memory nodes)](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)
- [PyTorch docs: torch.cuda.memory.MemPool](https://docs.pytorch.org/docs/stable/generated/torch.cuda.memory.MemPool.html)
- [PyTorch docs: torch.cuda.memory.CUDAPluggableAllocator](https://docs.pytorch.org/docs/stable/generated/torch.cuda.memory.CUDAPluggableAllocator.html)
- [PyTorch docs: torch.multiprocessing (sharing CUDA tensors)](https://docs.pytorch.org/docs/stable/multiprocessing.html)
- [PyTorch source: torch/cuda/memory.py (memory_summary)](https://github.com/pytorch/pytorch/blob/main/torch/cuda/memory.py)
- [Pisarchyk and Lee, Efficient Memory Management for Deep Neural Net Inference](https://arxiv.org/abs/2001.03288)
- [RMM source: binning_memory_resource_impl.cpp (bins, lower_bound lookup)](https://github.com/rapidsai/rmm/blob/main/cpp/src/mr/detail/binning_memory_resource_impl.cpp)
- [Apple Metal docs: MTLHeap](https://developer.apple.com/documentation/metal/mtlheap)
- [Apple Metal docs: MTLHeap maxAvailableSize(alignment:)](https://developer.apple.com/documentation/metal/mtlheap/maxavailablesize(alignment:))
- [Apple Metal docs: MTLHeapType.placement](https://developer.apple.com/documentation/metal/mtlheaptype/placement)
- [MLX docs: Memory Management](https://ml-explore.github.io/mlx/build/html/python/memory_management.html)
- [PyTorch docs: torch.mps](https://docs.pytorch.org/docs/stable/mps.html)
