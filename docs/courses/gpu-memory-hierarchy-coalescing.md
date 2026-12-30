# GPU memory hierarchy and coalescing

How data moves from HBM through L2 and L1 to registers, why warps load 32-byte sectors, how many bytes must be in flight, how shared memory tiles fix a transpose and a matmul, and the other read paths.

GPU and accelerators · Core · 8 lessons · about 125 minutes · https://devdump.katkode.com/courses/gpu-memory-hierarchy-coalescing

Why it matters: Coalescing depends on warp access patterns and cache-line memory traffic.

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md), [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md)

## What you will learn

- Explain where registers, shared memory, L1, L2 and global memory live and who can see each
- Compute the sectors per warp request and the fraction of bytes used for unit, strided and misaligned access
- Compute theoretical and effective bandwidth and use them to judge a kernel
- Compute the shared memory bank of each thread and the conflict degree for a given stride
- Rewrite a strided kernel with a padded shared memory tile so that global and shared accesses are both efficient
- Compute the bytes in flight a GPU needs from bandwidth and latency, and choose between more warps, unrolling and float4 loads
- Count global loads for naive and tiled matrix multiply and explain why the tiled kernel needs two barriers per step
- Choose between constant memory, the read-only path and an L2 persistence window for a given access pattern

## Lesson 1: From registers to HBM: the GPU memory map

From the programming model course you know that a kernel runs as a grid of thread blocks, that each block runs on one **streaming multiprocessor** (SM), and that the SM executes threads in **warps** of 32. From the cache hierarchy course you know that CPUs move memory in whole cache lines, never single bytes.

This course asks the GPU version of that question: when a warp of 32 threads loads data, what actually moves, and how much of it is wasted?

The question matters because most kernels do little arithmetic per byte. An element-wise add reads two floats and writes one for a single addition, so its speed is set by how fast bytes arrive, not by how fast the SM can add. The CUDA Best Practices Guide puts coalescing of global memory accesses at **High Priority** for exactly this reason.

CUDA exposes several memory spaces. Each has a **scope** (who can see it) and a **location** (on the SM chip or off it in device memory):

- **Registers**: private to one thread, on the SM, allocated by the compiler.
- **Shared memory**: visible to all threads of one block, on the SM. It is a scratchpad you manage yourself, and it uses the same physical storage as the L1 cache.
- **L1 cache**: one per SM, caches global and local accesses (local memory is per-thread overflow space in DRAM, explained below).
- **L2 cache**: on the GPU, shared by all SMs.
- **Global memory** (also called device memory): the large DRAM visible to every thread and to the host, allocated with `cudaMalloc`. On data-center GPUs this DRAM is HBM (high-bandwidth memory). The diagram below uses NVIDIA's H100, its 2022 data-center GPU of the Hopper generation, whose HBM3 is the third generation of high-bandwidth memory. Constant memory, the read-only load path and L2 residency control complete the map in lesson 8.

**Animation: Where data lives on an NVIDIA H100**
1. Two SMs of the many on the chip. Registers, shared memory and L1 sit inside each SM; L2 and HBM are shared by the whole GPU.
2. H100 sizes from NVIDIA's Hopper documents: 64K 32-bit registers (256 KB) and 256 KB of combined L1 and shared memory per SM, a 50 MB L2, and 80 GB of HBM3.
3. A global load that misses everywhere travels HBM to L2 to L1 to a register. Every hop is shared by many warps, so wasted bytes on this path cost everyone bandwidth.
4. Shared memory is filled and read by explicit instructions in your kernel. Threads of one block use it to exchange data without a trip to HBM.
5. When a thread needs more registers than it gets, the compiler spills values to local memory. Local memory is per thread in scope but lives in device memory, behind the same caches as global.

The H100 SXM5 numbers, from NVIDIA's Hopper architecture post and the Hopper tuning guide: 132 SMs; per SM, 65,536 32-bit registers (256 KB) with at most 255 registers per thread; 256 KB of combined L1, texture cache and shared memory per SM, of which up to 228 KB can be shared memory (227 KB usable by a single block); a 50 MB L2; and 80 GB of HBM3 that the tuning guide rates at up to 3 TB/s. SXM5 is the H100 version built as an SXM module, a board that plugs into a socket on the server's baseboard, rather than a PCIe add-in card. The texture cache is a read-only cache path first built for sampling images in graphics; on Hopper it shares storage with L1.

Notice the shape: the whole GPU holds 132 x 256 KB = 33,792 KB of registers, about two thirds the size of the 50 MB L2, yet every byte a kernel works on still has to arrive from HBM through that one shared L2.

Shared memory and L1 are carved from the same storage. On Hopper you choose the split (the *carveout*) with `cudaFuncSetAttribute` and `cudaFuncAttributePreferredSharedMemoryCarveout`; supported shared memory sizes are 0, 8, 16, 32, 64, 100, 132, 164, 196 and 228 KB per SM. Static `__shared__` arrays, whose size is fixed at compile time, are limited to 48 KB per block. Larger allocations must be *dynamic*, meaning the size is passed at kernel launch, and the kernel must opt in by raising `cudaFuncAttributeMaxDynamicSharedMemorySize` with `cudaFuncSetAttribute`.

How far away is each level? Zhe Jia, Marco Maggioni, Benjamin Staiger and Daniele Scarpazza measured it on a Tesla V100 PCIe card (NVIDIA's 2017 Volta data-center GPU) with the pointer-chasing method from the cache hierarchy course. In SM clock cycles: about 19 for a shared memory load with no bank conflict, 28 for an L1 hit, about 193 for an L1 miss that hits in L2, about 375 for an L2 miss served from HBM2, and 1,029 when the access also misses the TLB (the cache of virtual-to-physical address translations).

At that card's 1,380 MHz maximum clock, 375 cycles is about 272 ns. Their follow-up report on the Turing T4 measured 32, 188 and 296 cycles for the L1, L2 and DRAM cases. Lesson 4 turns these latencies into how much data a kernel must keep in flight.

**Animation: Measured load latency by level (Jia et al. microbenchmarks)**
1. Tesla V100 PCIe: 19, 28, 193, 375 and 1,029 cycles. On-chip storage answers in tens of cycles; anything that leaves the SM costs hundreds.
2. Tesla T4 (Turing): 19, 32, 188, 296 and 616 cycles. Different chip, same shape: an order of magnitude between L1 and DRAM.

> **warn:** **Local memory is not local to the chip.** The word refers to scope (one thread), not location. Spilled registers, large per-thread arrays and arrays indexed with values the compiler cannot resolve at compile time all go to local memory, which has the latency and bandwidth of global memory.

> **key:** Speed and capacity trade off at every level: registers and shared memory are on the SM and fast but small, L2 is shared by all SMs, and HBM is large but far away. Kernel design is mostly about making each byte fetched from HBM count.

**Quiz:** A kernel declares `float buf[64];` per thread and indexes it with `buf[idx[i]]`, where `idx` is read from global memory. Where is `buf` most likely stored?
A. In registers, because it is declared inside the kernel
B. In shared memory, because it is an array
C. In local memory, which physically lives in device memory
D. In the L2 cache, which is reserved for per-thread arrays

*Answer:* C. In local memory, which physically lives in device memory. The CUDA Programming Guide lists arrays indexed with values the compiler cannot determine as constants among the variables likely placed in local memory. Local memory is thread-scoped but resides in device memory, so accesses cost like global memory, though they go through the caches.

**Quiz:** Which level of the hierarchy is shared by every SM on the GPU?
A. Shared memory
B. The L2 cache
C. The register file
D. The L1 cache

*Answer:* B. The L2 cache. Shared memory, L1 and registers are per SM. The Programming Guide describes L2 as located on the device and shared among all the SMs, which is why one kernel's wasteful traffic can slow every other SM.

## Lesson 2: How a warp's 32 addresses become 32-byte sectors

When a warp executes one load instruction, each of its 32 threads supplies an address. The hardware does not fetch 32 separate words. It looks at all 32 addresses together and **coalesces** them: it works out the smallest set of memory transactions that covers every requested byte.

The unit of that transaction is a **sector**: an aligned 32-byte chunk of memory. The CUDA Programming Guide states that global memory is accessed via 32-byte memory transactions. Above sectors sit **cache lines**: the documentation for Nsight Compute, NVIDIA's kernel profiler, describes L1 and L2 lines as 128 bytes, made of four sectors, and data is tracked per sector within a line.

**Compute capability** is NVIDIA's version number for a GPU's hardware features: 6.0 is the Pascal generation from 2016, and the H100 is 9.0. The rule for compute capability 6.0 and newer, from the Best Practices Guide: a warp's accesses coalesce into as many transactions as the number of 32-byte segments needed to serve all its threads.

$$
\text{sectors} = \left|\left\{ \left\lfloor a_t / 32 \right\rfloor : t = 0,\dots,31 \right\}\right|, \qquad \text{efficiency} = \frac{\text{bytes requested}}{32 \times \text{sectors}}
$$
*a_t is the byte address thread t asks for. Count the distinct 32-byte segments touched; efficiency is the share of fetched bytes the warp actually uses.*

**Predict:** Thread t of a warp reads the 4-byte float `x[t]`, and `x` starts on a 32-byte boundary. How many sectors does the warp request?

*Answer:* **4.** The warp asks for 32 x 4 = 128 contiguous bytes. Bytes 0 to 31 are sector 0, 32 to 63 sector 1, and so on, so threads 0 to 7 share sector 0, threads 8 to 15 share sector 1, and four sectors cover everything. Every fetched byte is used: 128 / (32 x 4) = 100% efficiency. This is the guide's example of perfectly coalesced access.

**Animation: Which 32-byte sector each thread's 4-byte load hits**
1. Unit stride: thread t reads byte 4t. Eight neighbors share each sector, so the warp needs sectors 0 to 3: 4 sectors for 128 useful bytes, 100% efficiency.
2. Reversed: thread t reads float 31 minus t. The order inside the warp does not matter, only which segments are touched: still 4 sectors.
3. Stride 2: thread t reads float 2t, so each sector holds only 4 requested floats. 8 sectors are fetched for 128 useful bytes: 50% efficiency.
4. Stride 8 (32 bytes apart): every thread lands in its own sector. 32 sectors, 1024 bytes moved for 128 used: 12.5%, the guide's worst case.
5. All 32 threads read the same float: one sector serves the whole warp. Few sectors is good, but here only 4 distinct bytes are useful.

Two consequences follow. First, coalescing is about the *set* of segments, not the order of threads: the Programming Guide says access is coalesced as long as threads touch the same 32-byte segments in some linear or permuted way. Second, once threads are 32 bytes or more apart, the damage stops growing because each thread already has a private sector. That is the worst case of 32 transactions per request.

**Animation: Sectors and efficiency per warp load, 4-byte floats**
1. Sectors per warp request, computed by counting distinct 32-byte segments for float x[s x t]. Sectors grow as 4s until they hit 32 at stride 8.
2. The same counts as the percentage of fetched bytes the warp uses: 128 bytes divided by 32 times the sector count. Beyond stride 8 it stays at 12.5%.

Element size changes the numbers but not the rule. If each thread loads a 16-byte `float4` (a CUDA vector type holding four floats, which a thread can load with one 16-byte instruction) at unit stride, the warp requests 512 contiguous bytes, which is 16 sectors, all fully used. If each thread loads an 8-byte `double`, unit stride needs 8 sectors. Efficiency stays at 100% in both cases because neighbors still share every sector.

In 2D kernels, the trap is index order. `threadIdx.x` varies fastest within a warp, so it must index the contiguous dimension. In a row-major array each row starts `ld` elements after the previous one; `ld`, the **leading dimension**, is the row length in elements (possibly padded), so element (row, col) sits at index row times ld plus col, written `a[row * ld + col]`. With `col` built from `threadIdx.x` that access is coalesced; the same expression with `row` built from `threadIdx.x` puts consecutive threads `ld` elements apart.

> **warn:** **Misconception:** coalescing requires thread k to read element k. It does not. The Programming Guide notes that permuted access within the same 32-byte segments is just as good. What matters is the ratio of bytes used to bytes transferred.

> **key:** Count distinct 32-byte sectors per warp request. 4 for 32 consecutive floats is ideal; 32 is the worst case and wastes 87.5% of the traffic.

**Quiz:** A row-major `float` matrix has `ld = 4096` columns. A kernel with 32 x 32 blocks computes `int r = blockIdx.y*32 + threadIdx.x; int c = blockIdx.x*32 + threadIdx.y;` and reads `a[r*ld + c]`. How many sectors does each warp load request?
A. 4, because the warp reads 32 floats
B. 8, because the matrix is large
C. 1, because all threads share c
D. 32, because consecutive threads are 4096 floats apart

*Answer:* D. 32, because consecutive threads are 4096 floats apart. Within a warp threadIdx.y is fixed and threadIdx.x runs 0 to 31, so it is r that varies. Consecutive threads are ld = 4096 floats (16 KB) apart, each in its own sector: 32 sectors per request and 12.5% efficiency. Swapping which index uses threadIdx.x fixes it.

**Quiz:** Each thread of a warp reads an 8-byte `double` at `d[t]`, starting at an aligned address. How many sectors are requested, and what fraction of the fetched bytes is used?
A. 4 sectors, 100%
B. 8 sectors, 100%
C. 8 sectors, 50%
D. 32 sectors, 25%

*Answer:* B. 8 sectors, 100%. The warp asks for 32 x 8 = 256 contiguous bytes, which is exactly 8 sectors of 32 bytes. Every fetched byte is requested by some thread, so efficiency is 256 / 256 = 100%.

## Lesson 3: Misalignment, strides and effective bandwidth

Sector counting also explains misalignment. Memory from `cudaMalloc` is aligned to at least 256 bytes, so a warp reading 32 consecutive floats from the start of an array hits exactly 4 sectors. Shift the start by one float and the same 128 bytes straddle a sector boundary at each end. The Best Practices Guide measures this on a Tesla V100, NVIDIA's 2017 data-center GPU of the Volta generation.

**Animation: Offset copies: sectors touched per warp**
1. Offset 0: thread t reads float t. Sectors 0 to 3, so 4 sectors.
2. Offset 1 float: thread t reads float t+1. Thread 31 spills into sector 4, so the warp fetches 5 sectors for 128 useful bytes, 80% efficiency.
3. Offset 8 floats (32 bytes): sectors 1 to 4. The range crosses a 128-byte line boundary, yet it is still only 4 sectors, because the transaction unit is the sector.

**Predict:** The Best Practices Guide runs `offsetCopy`, `odata[xid] = idata[xid]` with `xid` shifted by an offset, on a Tesla V100. Aligned copies reach about 790 GB/s. Offsets that are not a multiple of 8 floats need 5 sectors instead of 4. What bandwidth would you expect, and what was measured?

*Answer:* The sector model predicts 4/5 of 790, about 632 GB/s. The guide reports roughly **9/10** instead, about 711 GB/s. The difference is caching: the extra sector one warp fetches is the first sector the next warp needs, so adjacent warps reuse it from cache instead of going back to DRAM. Global loads always pass through L2, and on compute capability 6.0 and newer the Best Practices Guide says they are cached in L1 by default too, with a 32-byte access unit either way. Caches soften misalignment, but only when neighbors actually reuse the over-fetched data.

Strides are harder for caches to rescue. With `strideCopy`, which reads `idata[xid * stride]`, a stride of 2 makes each warp load 8 L2 sectors on the V100 and wastes half of every one of them. The Best Practices Guide shows effective bandwidth falling as the stride grows until each warp loads 32 sectors.

To compare kernels you need a number. **Theoretical bandwidth** comes from the hardware. The V100 uses HBM2 (second-generation high-bandwidth memory) with a memory clock of 877 MHz and a 4096-bit interface, and it is *double data rate*: it transfers on both the rising and the falling clock edge. Each transfer moves 4096 / 8 = 512 bytes, so per second it moves $0.877 \times 10^9$ cycles, times 2 transfers per cycle, times 512 bytes per transfer, $= 898 \times 10^9$ bytes, or 898 GB/s.

**Effective bandwidth** comes from your kernel: the bytes it logically reads ($B_r$) plus the bytes it writes ($B_w$), divided by measured time in seconds. Count only the bytes your algorithm needs, so wasted sector bytes show up as lost effective bandwidth.

$$
BW_{\text{theory}} = \frac{0.877 \times 10^{9} \times (4096/8) \times 2}{10^{9}} = 898 \text{ GB/s}, \qquad BW_{\text{eff}} = \frac{(B_r + B_w)/10^{9}}{\text{time in s}}
$$
*From the Best Practices Guide. Theoretical: clock in hertz, times interface width in bytes, times 2 for double data rate, divided by 10^9 to get GB/s. Effective: bytes read plus bytes written, over 10^9, over seconds. Use the same divisor (10^9 or 1024^3) on both sides.*

A worked example. Copying a 2048 x 2048 float matrix reads and writes $2048^2 \times 4$ bytes each, so $B_r + B_w = 33{,}554{,}432$ bytes, about 0.0336 GB. At 790 GB/s that takes about 42.5 microseconds. Make the reads stride 8 and every warp drags in 8 times more sectors than it uses; the model below shows how hard that caps you.

**Animation: Simple model: useful bandwidth vs stride**
1. V100 theoretical 898 GB/s. If every fetched sector comes from DRAM, useful bandwidth is peak divided by sectors-per-useful-sector: 449 GB/s at stride 2, 112 GB/s from stride 8 on.
2. Raise the peak to 3000 GB/s, the H100 figure in NVIDIA's tuning guide. The curve scales but keeps its shape: a faster GPU does not fix a wasteful access pattern.
3. Simplified: this ignores cache reuse between warps (which helped offsetCopy) and other limits. Treat it as an upper bound for streaming data that is touched once.

> **tip:** Do not guess sector counts in real code: Nsight Compute's memory tables report a Sectors/Req ratio for global loads and stores. Its documentation gives 4 as the ideal for 32 threads each loading an aligned 32-bit value, and reads 32 as every thread needing its own sector.

> **warn:** **Misconception:** the L1 cache makes access patterns irrelevant. Caches help when nearby warps reuse what was over-fetched, as with small misalignments. A large stride over data read once gets no reuse, and every unused byte still crosses the DRAM interface.

**Quiz:** A kernel reads `x[i * 4]` (floats) for consecutive `i` across a warp, and each element is used once. What fraction of fetched bytes is useful, ignoring cache reuse?
A. 25%
B. 100%
C. 50%
D. 12.5%

*Answer:* A. 25%. Threads are 16 bytes apart, so each 32-byte sector holds 2 requested floats: 16 sectors per warp for 128 useful bytes. 128 / (16 x 32) = 25%.

**Quiz:** Why did the V100 offsetCopy measurement lose only about 10% instead of the 20% the sector count predicts?
A. The V100 hardware realigns misaligned addresses for free
B. cudaMalloc pads arrays so that offsets never cross a sector
C. Adjacent warps reuse the over-fetched boundary sectors from cache
D. The kernel was limited by arithmetic, not memory

*Answer:* C. Adjacent warps reuse the over-fetched boundary sectors from cache. Each warp's fifth sector is the next warp's first. The Best Practices Guide attributes the 9/10 result to adjacent warps reusing cache lines their neighbors fetched.

## Lesson 4: Hiding latency: bytes in flight, ILP and vectorized loads

Lessons 2 and 3 made every fetched byte useful. A kernel can do all of that and still reach a fraction of peak bandwidth, because a load that goes to DRAM takes hundreds of cycles to come back. The memory system stays busy only if many other loads were sent while the first one was travelling.

A tiny example: a van needs 10 minutes for a round trip and carries one box. If you want 6 boxes a minute, loading faster does not help. You need 6 x 10 = 60 boxes on the road at every moment, so 60 vans. Memory works the same way, with bytes as the boxes.

**Little's law**, from queueing theory, says that in a steady system the average number of items inside equals the rate at which they pass through times how long each one stays. NVIDIA's Nsight Compute triage guide applies it to memory: average **bytes in flight**, bytes some warp has requested and not yet received, are about achievable bandwidth times memory latency. Saturating the bus requires keeping that many requests outstanding.

Vasily Volkov's GTC 2010 talk *Better performance at lower occupancy* used the same formula on a GTX 480: under 800 cycles of latency at under 177 GB/s meant keeping under 100 KB in flight.

$$
\text{bytes in flight} = BW \times \text{latency} = 898 \times 10^{9}\,\tfrac{\text{B}}{\text{s}} \times 271.7 \times 10^{-9}\,\text{s} \approx 244\ \text{KB}
$$
*V100: 375 cycles at 1,380 MHz is 271.7 ns (Jia et al.), and 898 GB/s is the Best Practices Guide's theoretical bandwidth from lesson 3. Over the card's 80 SMs that is about 3.05 KB per SM.*

Per SM, 3.05 KB means about 24 warp loads of 128 bytes (one float per thread) or 6 warp loads of 512 bytes (one `float4` per thread) outstanding at every moment. With one float in flight per thread that is about 763 threads per SM, all with a load outstanding all the time.

The 375 cycles is an *unloaded* latency from a pointer chase. Under heavy traffic, requests queue and latency grows, so a real kernel needs more than this. Treat the result as a floor. The triage guide adds that newer GPUs need more bytes in flight per SM than older ones, because bandwidth has grown faster than SM count.

**Animation: Simple model: achievable bandwidth vs bytes in flight per SM**
1. V100 model, 80 SMs, 272 ns: bandwidth grows in proportion to bytes in flight until about 3.05 KB per SM, then the DRAM peak caps it.
2. If queueing doubles the latency to 544 ns, the same bytes in flight deliver half the bandwidth and the knee moves to about 6.1 KB per SM.
3. Simplified: a fixed latency and a hard peak. Real curves bend near the knee, and the triage guide describes the same roofline-like shape for real kernels.

The arithmetic version of this idea is lesson 8 of the programming-model course: Volkov's GTX 480 needed 576 threads per SM for peak FMA (fused multiply-add) throughput with one independent chain per thread and 192 with four. The memory version has three levers, the same ones the triage guide lists:

1. **More resident warps** (occupancy): each warp adds its own loads to the total.
2. **More independent loads per thread** (memory-level parallelism): unroll so a thread issues several loads before it uses any. A warp stalls on the first *use* of a loaded value, not on the load itself.
3. **Wider loads**: one 16-byte `float4` load instruction moves four times the bytes of a 4-byte load.

Volkov's copy experiments show how far the last two go: with 8 `float4` values per thread the copy reached 87% of pin bandwidth (the DRAM interface's theoretical peak) at 8% occupancy, and with 14, 84% of peak at 4% occupancy.

**Animation: One warp copying four floats per thread (toy model)**
1. Scalar loop: the store needs the loaded value, and the next load is issued after the store, so four loads take four full latencies, about 1,500 cycles.
2. Unrolled by 4: all four loads issue in the first few cycles and travel together. The same work finishes after one latency, about 378 cycles.
3. float4: one instruction asks for all 16 bytes at once. Same bytes in flight as the unrolled loop, a quarter of the load instructions.
4. Simplified: a fixed 375-cycle latency, one issue per cycle, in-order issue, one warp. Real SMs also overlap many warps, which is lever 1.

```
// (a) four independent loads per thread before any store (ILP)
__global__ void copyUnroll4(const float* __restrict__ in, float* __restrict__ out, int n)
{
    int stride = blockDim.x * gridDim.x;
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    for (; i + 3 * stride < n; i += 4 * stride) {
        float a0 = in[i], a1 = in[i + stride];
        float a2 = in[i + 2 * stride], a3 = in[i + 3 * stride];
        out[i] = a0; out[i + stride] = a1;
        out[i + 2 * stride] = a2; out[i + 3 * stride] = a3;
    }
    for (; i < n; i += stride) out[i] = in[i];   // leftovers
}

// (b) one 16-byte load per thread (NVIDIA's vectorized-access post, int4 version)
__global__ void device_copy_vector4_kernel(int* d_in, int* d_out, int N)
{
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    for (int i = idx; i < N / 4; i += blockDim.x * gridDim.x)
        reinterpret_cast<int4*>(d_out)[i] = reinterpret_cast<int4*>(d_in)[i];
    // thread 0 copies the last N % 4 elements (the post tests idx == N / 4,
    // which skips them when fewer than N / 4 + 1 threads are launched)
    int remainder = N % 4;
    if (idx == 0 && remainder != 0) {
        while (remainder) {
            int idx = N - remainder--;
            d_out[idx] = d_in[idx];
        }
    }
}
```
*(a) An unrolled grid-stride copy. (b) The int4 kernel from NVIDIA's vectorized memory access post, with its tail moved to thread 0 so it also works when fewer than N / 4 + 1 threads run. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

Vector loads need alignment. Memory from `cudaMalloc` is aligned to a multiple of the vector size, but an offset pointer must be too: the post's example `reinterpret_cast<int2*>(d_in+1)` is invalid, while `d_in+2` is fine. In the post's SASS (the GPU's machine code, dumped with `cuobjdump -sass`), the 32-bit `LDG.E` becomes `LDG.E.128`, a quarter of the load instructions.

Both levers cost registers: four values held per thread, or a 16-byte vector, need more registers, which can lower occupancy. The post advises staying with scalar loads in a kernel that is already register-limited or has very little parallelism.

**Measured here.** The same three copies as Metal kernels on an Apple GPU (unified memory, 64 MiB read and 64 MiB written, best of 7 GPU timings). A grid-stride loop lets one dispatch use any number of threads, so the thread count is the knob for bytes in flight. GB/s counts bytes read plus bytes written. This is one sweep, not repeated: single points can be off by a few percent (the scalar copy dips from 255.8 GB/s at 16,384 threads to 247.9 at 65,536), so read the shape, not the third digit.

**Animation: Apple GPU: grid-stride copy bandwidth vs threads launched**
1. One float per thread per iteration: 32 GB/s with 1,024 threads, rising until about 16K threads, then flat near 270 GB/s. Too few loads in flight starve the memory system.
2. Four independent loads per iteration: 99.5 GB/s at 1,024 threads, 3.1 times the scalar loop, and near the plateau by 4K to 8K threads.
3. One float4 per iteration behaves like the unrolled loop: 105 GB/s at 1,024 threads. All three share one plateau: once memory is busy, more in flight adds nothing.

```
kernel void copy_unroll4(device const float* in [[buffer(0)]],
                         device float* out [[buffer(1)]],
                         constant uint& n [[buffer(2)]],
                         uint gid [[thread_position_in_grid]],
                         uint gsz [[threads_per_grid]]) {
    uint i = gid;
    for (; i + 3 * gsz < n; i += 4 * gsz) {   // four loads before any store
        float a0 = in[i], a1 = in[i + gsz], a2 = in[i + 2 * gsz], a3 = in[i + 3 * gsz];
        out[i] = a0; out[i + gsz] = a1; out[i + 2 * gsz] = a2; out[i + 3 * gsz] = a3;
    }
    for (; i < n; i += gsz) out[i] = in[i];
}
kernel void copy_vec4(device const float4* in [[buffer(0)]],
                      device float4* out [[buffer(1)]],
                      constant uint& n [[buffer(2)]],
                      uint gid [[thread_position_in_grid]],
                      uint gsz [[threads_per_grid]]) {
    for (uint i = gid; i < n / 4; i += gsz) out[i] = in[i];   // 16 bytes per load
}
```
*The unrolled and float4 copies as MSL kernels (n is a multiple of 4, so copy_vec4 has no tail). Run on an Apple GPU with a Swift host that compiles the MSL at run time (modeled on add.swift from the programming-model course), timed with the command buffer's gpuEndTime minus gpuStartTime.*

Little's law also runs backwards. With 1,024 scalar threads, each with one 4-byte load outstanding, about 4 KiB is in flight while reads arrive at 16.1 GB/s (half of the 32.3, which counts reads plus writes): 4,096 B / 16.1 GB/s is about 254 ns. The `float4` run at 1,024 threads implies about 311 ns, and at 4,096 threads with 64 KiB in flight about 523 ns: latency grows as requests queue, as the plot's second scene assumed. These are estimates from the model, which assumes exactly one load per thread in flight; they are not a published latency for this GPU.

> **warn:** **Misconception:** high occupancy is what makes a kernel fast at memory. Occupancy is one way to get bytes in flight, not the goal: Volkov's 84% of peak at 4% occupancy came from 14 `float4` loads per thread. Do the arithmetic instead: bandwidth times latency, divided by the SMs, is what each SM must keep outstanding.

> **key:** Bandwidth needs bytes in flight: about bandwidth times latency, roughly 3 KB per SM on a V100. Get there with more warps, more independent loads per thread or wider loads, and stop once DRAM is near peak.

**Quiz:** A coalesced copy kernel on a V100 launches exactly one 256-thread block per SM, each thread copying one float per loop iteration, and reaches about 30% of peak. Using this lesson's numbers, which change helps most?
A. Unroll so each thread has four independent loads in flight, or load one float4 per iteration
B. Reverse the order in which the warp's threads read their 32 floats
C. Align the arrays to 256 bytes
D. Halve the block to 128 threads so blocks start faster

*Answer:* A. Unroll so each thread has four independent loads in flight, or load one float4 per iteration. 256 threads x 4 bytes is 1 KB in flight per SM. At 272 ns that sustains 1,024 x 80 / 271.7 ns, about 301 GB/s, 34% of 898. Four independent loads or a float4 per thread puts 4 KB in flight, past the 3.05 KB knee. Reordering threads and aligning arrays change which sectors are touched, not how many bytes are in flight, and fewer threads means fewer bytes in flight.

**Quiz:** A kernel loads four floats at a time with `reinterpret_cast<float4*>(x + 1)[i]`, where `x` came from `cudaMalloc`. What is wrong?
A. Nothing; float4 loads work at any address
B. Vector loads exist only for integer types such as int4
C. The compiler silently splits it into four scalar loads, so it is merely slow
D. x + 1 is 4 bytes past an aligned address, and vector loads require addresses aligned to the vector size

*Answer:* D. x + 1 is 4 bytes past an aligned address, and vector loads require addresses aligned to the vector size. NVIDIA's vectorized-access post says these instructions require aligned data: device allocations are aligned, but an offset must be a multiple of the vector size too, so x + 1 is invalid for a 16-byte float4 while x + 4 is fine. Handle a misaligned head with scalar loads, then vectorize the aligned middle.

## Lesson 5: Shared memory banks and bank conflicts

Shared memory is the fix for many bad global access patterns: load data coalesced, then reorder it on chip. But shared memory has its own access rule. It is divided into **32 banks**, and successive 32-bit words map to successive banks. Each bank delivers 32 bits per clock cycle.

$$
\text{bank}(a) = \left\lfloor a / 4 \right\rfloor \bmod 32
$$
*a is the byte offset within shared memory. Dividing by 4 turns it into a 32-bit word number, and mod 32 wraps word numbers onto the 32 banks: word 0 is in bank 0, word 31 in bank 31, word 32 back in bank 0.*

If the 32 threads of a warp hit 32 different banks, the access completes at full speed. If several threads hit **different words in the same bank**, that is a **bank conflict**: the hardware splits the request into as many conflict-free requests as needed, and bandwidth drops by that factor. An n-way conflict costs n passes. Threads reading the **same word** do not conflict: the word is broadcast to all of them.

**Animation: Bank hit by each thread for word index s x t**
1. Stride 1: thread t reads word t, banks 0 to 31, each once. One pass, no conflict.
2. Stride 2: thread t reads word 2t. Only the 16 even banks are used, each by two threads asking for different words: a 2-way conflict, 2 passes.
3. Stride 3: word 3t. Because 3 shares no factor with 32, the 32 banks come out as a permutation of 0 to 31. No conflict.
4. Stride 32: word 32t. Every thread is in bank 0 asking for a different word: a 32-way conflict, 32 serialized passes.
5. All threads read word 0. Same bank, but the same word, so it is broadcast in one pass. Not a conflict.

**Predict:** Why are stride 1 and stride 3 conflict-free but stride 2 is not? Can you state the rule for any stride s?

*Answer:* Thread t hits bank $(s t) \bmod 32$. Those values repeat every $32/\gcd(s,32)$ threads, so each used bank is hit by $\gcd(s,32)$ different words. The conflict degree is $\gcd(s,32)$: 1 for any odd stride, 2 for stride 2, 4 for stride 4, 32 for stride 32. A script checking every stride from 1 to 64 agrees.

**Animation: Conflict degree (passes per warp access) by word stride**
1. Computed by counting distinct words per bank. Stride 33 behaves like stride 1 because 33 mod 32 is 1: this is the trick behind padding.

Where does stride 32 come from in practice? A 2D tile. In `__shared__ float tile[32][32];` the element `tile[r][c]` is word `32r + c`, so its bank is just `c`. A warp that reads across a row hits 32 banks. A warp that reads down a column, `tile[threadIdx.x][k]`, hits bank `k` 32 times.

**Animation: Bank of each element, top-left 8 x 8 of a tile**
1. float tile[32][32]: bank equals the column index, so every row has the same colors. Shown is the 8 x 8 corner; the pattern continues to 32.
2. A warp reading row 0 touches 32 different banks: conflict-free.
3. A warp reading column 0 touches bank 0 in every row: a 32-way conflict.
4. Pad to float tile[32][33]: element (r, c) is word 33r + c, bank (r + c) mod 32. Each row is shifted by one bank.
5. Column 0 now hits banks 0, 1, 2 and onward, all different. Rows are still conflict-free. One unused word per row bought this.

The padding costs little: a 32 x 33 float tile is 4,224 bytes instead of 4,096, about 3.1% more shared memory, and the extra column is never read. Both the CUDA Programming Guide and NVIDIA's transpose post use exactly this fix.

**Wide accesses.** `float2` and `float4` shared loads follow the same bank map: an 8-byte element covers two consecutive banks and a 16-byte element four (the CUDA guide's swizzle example for the TMA, Hopper's Tensor Memory Accelerator copy engine, describes each 16-byte element as mapping to one of eight groups of four banks). The 32 banks deliver 32 x 4 = 128 bytes per cycle, which the Nsight Compute triage guide notes is one L1 line. So a warp loading one `float4` per thread asks for 512 bytes and needs at least 4 cycles even with no conflict.

At unit stride those 512 bytes spread evenly, 4 words per bank, so that minimum is reachable; strides that pile more words onto some banks cost more. NVIDIA's guides do not spell out how the hardware splits such a request, so check with Nsight Compute: it counts shared memory wavefronts, the work packages L1 serves one per cycle (`memory_l1_wavefronts_shared`) next to an ideal count (`memory_l1_wavefronts_shared_ideal`).

**Swizzling instead of padding.** Padding wastes a column and makes the row stride odd, which breaks 16-byte alignment for vector loads. The alternative is to permute where elements go: store element (r, c) of a 32 x 32 float tile at column `c ^ r`, where `^` is XOR. Reading row r touches columns `c ^ r` for c = 0 to 31, a permutation of 0 to 31, so 32 banks. Reading column k touches column `k ^ r` in rows r = 0 to 31, also all different. No conflicts, and the tile stays 4,096 bytes.

The TMA can write such swizzled layouts itself; the CUDA guide's TMA swizzle example removes an eight-way conflict that way. The *CUTLASS and CuTe* course covers the layouts.

> **warn:** **Padding by any amount does not work.** The conflict degree is $\gcd(\text{row width}, 32)$. A row width of 33 gives 1, but a width of 34 gives a 2-way conflict and 48 gives 16-way. Pick an odd width.

> **key:** Bank = word index mod 32. Different words in one bank serialize; the same word broadcasts. For column access to a 2D tile, make the row width odd.

**On Apple's GPU.** Metal calls shared memory *threadgroup memory*, and the Apple documents opened for this course do not publish its bank layout. So measure it: a kernel in which lane t of each SIMD-group repeatedly reads word t x s (plus a common offset) of a 16 KB threadgroup array, timed for several strides s on an Apple GPU (median of 7 interleaved rounds; strides 1, 2, 16, 32 and 33 were timed in both of two runs, the others in one).

**Animation: Apple GPU: threadgroup memory read time by stride**
1. Time relative to stride 1 (665 us in both runs). Stride 0 is faster: one word is broadcast. Powers of two grow steadily worse: 5.5x at stride 32, 10.1x at 64.
2. Odd strides help but are not free here: 1.42x at stride 3, 1.92x at 33, 2.94x at 65. A pure 32-bank gcd model would predict 1x for all three.

The broad lesson seems to transfer: power-of-two strides were the worst case and an odd row width removed most of the cost. The exact rule seems not to: in this one microbenchmark stride 33 is not free, and stride 64 costs about twice stride 32, which a 32-bank model would not predict. Even stride 1 is slower than the broadcast, so these times mix bank effects with other costs, and Apple does not document the layout. Treat the gcd rule as NVIDIA's documented behavior, and measure on other hardware.

**Quiz:** You pad a tile to `__shared__ float t[32][34];` and a warp reads `t[threadIdx.x][5]`. What happens?
A. No conflict, because the tile is padded
B. A 2-way bank conflict
C. A 32-way bank conflict
D. A broadcast, because every thread uses column 5

*Answer:* B. A 2-way bank conflict. Thread i reads word 34i + 5, bank (2i + 5) mod 32. Only 16 banks are used, each by two different words, so the greatest common divisor of 34 and 32, which is 2, gives 2 passes. Odd widths like 33 avoid it.

**Quiz:** All 32 threads of a warp read `s[7]` from a shared float array. How many passes does the access need?
A. 32, because every thread uses bank 7
B. 16, because pairs of threads share a pass
C. 1, because the word is broadcast
D. 2, because reads of one bank are paired

*Answer:* C. 1, because the word is broadcast. A bank conflict needs different addresses in the same bank. Here every thread asks for the same word, which the hardware broadcasts in a single pass.

**Quiz:** A warp reads one `float4` per thread from shared memory at `s4[threadIdx.x]`. Which statement is right?
A. It is a 4-way bank conflict, so pad the array by one float4 per row
B. It completes in one cycle, because a single instruction issues it
C. It is a 32-way conflict, because every float4 spans four banks
D. It needs at least 4 cycles because 512 bytes exceed the 128 bytes the banks deliver per cycle, even with no conflict

*Answer:* D. It needs at least 4 cycles because 512 bytes exceed the 128 bytes the banks deliver per cycle, even with no conflict. 32 banks x 4 bytes is 128 bytes per cycle, and the warp wants 32 x 16 = 512 bytes, so 4 cycles is the floor. At unit stride each bank holds 4 of the 128 words requested, the even spread that floor needs. Padding would not help; it is bandwidth, not a conflict. Nsight Compute's ideal wavefront count is the reference.

## Lesson 6: Case study: one matrix transpose, three kernels

A matrix transpose combines everything so far. It does no arithmetic, so a good transpose should run as fast as a plain copy. Mark Harris's NVIDIA post *An Efficient Matrix Transpose in CUDA C/C++* builds it in steps on a 1024 x 1024 float matrix, using 32 x 8 thread blocks where each block handles a 32 x 32 tile (each thread moves 4 elements).

The post measures on two older NVIDIA cards, the Tesla M2050 (Fermi generation, 2010) and the Tesla K20c (Kepler generation, 2012), with **ECC** enabled. ECC (error-correcting code) stores extra check bits with the data so the memory can correct single-bit errors. These cards use GDDR5 (fifth-generation graphics double data rate) memory, and on GDDR memory fetching the check bits costs bandwidth (the Best Practices Guide puts it at roughly 20%), so judge each kernel against the copy kernel measured on the same card. The kernels are `copy`, `copySharedMem` (a copy staged through a shared tile), `transposeNaive`, `transposeCoalesced` (the transpose staged through a shared tile) and `transposeNoBankConflicts` (the same with a padded tile).

```
__global__ void transposeNaive(float *odata, const float *idata)
{
  int x = blockIdx.x * TILE_DIM + threadIdx.x;
  int y = blockIdx.y * TILE_DIM + threadIdx.y;
  int width = gridDim.x * TILE_DIM;
  for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS)
    odata[x*width + (y+j)] = idata[(y+j)*width + x];
}
```
*The naive kernel from the NVIDIA post. TILE_DIM is 32, the tile side, and BLOCK_ROWS is 8, the rows of threads in a block, so the loop runs 4 times per thread. Reads walk along a row; writes walk down a column.*

**Predict:** For one warp of `transposeNaive` (32 threads with consecutive threadIdx.x), how many sectors does the read need, and how many does the write need?

*Answer:* The read `idata[(y+j)*width + x]` has `x` varying, so it is 32 consecutive floats: **4 sectors**. The write `odata[x*width + ...]` puts consecutive threads `width = 1024` floats (4,096 bytes) apart: **32 sectors**, 12.5% efficiency. The copy kernel, identical except for the write index, needs 4 sectors for both.

**Animation: Staging a tile through shared memory**
1. Naive: reading rows is coalesced, but the write goes straight to a column of odata. Each warp write costs 32 sectors.
2. Tiled: each warp reads a row of idata (4 sectors) and stores it as a row of the shared tile, which is conflict-free.
3. Barrier: threads will next read elements other threads wrote, so every warp must finish its stores first.
4. Each warp reads a column of the tile and writes it as a row of odata: 4 sectors per warp. With a 32-wide tile this column read is a 32-way conflict; width 33 removes it.

**Animation: One warp (threadIdx.y = 0) through the final kernel**
1. The padded tile: 33 floats per row so column reads spread over all banks.
2. Load, j = 0: threads read idata[y*1024 + x] for x = 0 to 31, contiguous, and store into tile[0][x], banks 0 to 31.
3. The loop repeats for j = 8, 16, 24, so this 32 x 8 block fills all 32 rows of the tile.
4. Wait for all warps of the block before anyone reads the tile.
5. Swap the block offsets so the tile lands at its transposed position in odata.
6. Store, j = 0: thread x reads tile[x][0], word 33x, bank x mod 32: no conflict. It writes odata at consecutive addresses: 4 sectors.
7. Same line with TILE_DIM+1 replaced by TILE_DIM: word 32x, always bank 0. Global traffic is unchanged; the shared read becomes a 32-way conflict.

**Animation: Measured effective bandwidth in the NVIDIA transpose post**
1. Tesla M2050, ECC on. Naive reaches 18.8 GB/s, 18% of copy. Staging through shared memory lifts it to 51.3; padding the tile reaches 99.5.
2. Tesla K20c, ECC on: 55.3, then 97.6, then 144.3 GB/s, about 95% of the 152.3 GB/s shared-memory copy. Same ranking on a newer GPU.

Turn those into time. A 1024 x 1024 float transpose reads and writes 4 MiB each (a mebibyte is $2^{20}$ bytes, so 4 MiB is 4,194,304 bytes), $B_r + B_w = 8{,}388{,}608$ bytes. On the K20c that is about 151.7 microseconds naive versus 58.1 microseconds with no bank conflicts; on the M2050, 446.2 versus 84.3. The kernels move identical data; only the access pattern changed.

The Best Practices Guide tells the same story on a Tesla V100 with $C = AA^T$ (a matrix multiplied by its own transpose): strided global reads give 12.8 GB/s, coalesced reads through a shared tile give 140.2 GB/s, and padding that tile to remove bank conflicts gives 199.4 GB/s.

> **warn:** These measurements come from older GPUs (Fermi and Kepler in the post, Volta in the guide). Absolute numbers on a current GPU will differ, and larger caches can hide some waste. The sector and bank rules they illustrate are the ones the current CUDA guides still document.

> **key:** The NVIDIA post's conclusion: coalescing global memory accesses is by far the most critical step. Use shared memory to turn strided global access into coalesced access, then check the shared access for bank conflicts.

**Lab: count it, then run it.** Three ways in, depending on your hardware. First, on any CPU: the script below applies lesson 2's sector rule and lesson 5's bank rule to one warp of each kernel (threadIdx.y = 0, j = 0, width 1,024).

```
# Count 32-byte sectors (global) and bank passes (shared) for one warp
# of each transpose kernel: threadIdx.y = 0, j = 0, width = 1024 floats.
W, TILE = 1024, 32

def sectors(idx):                      # idx: float index per lane
    return len({4 * i // 32 for i in idx})

def passes(words):                     # words: 32-bit word index per lane
    banks = {}
    for w in words:
        banks.setdefault(w % 32, set()).add(w)
    return max(len(s) for s in banks.values())

lanes = range(32)
rd  = [x for x in lanes]               # idata[(y+j)*W + x], y = 0
wr_naive = [x * W for x in lanes]      # odata[x*W + (y+j)]
wr_tiled = [x for x in lanes]          # odata[(y+j)*W + x] after the swap
for name, width in [("transposeCoalesced", 32), ("transposeNoBankConflicts", 33)]:
    store = passes([0 * width + x for x in lanes])     # tile[ty+j][tx]
    load  = passes([x * width + 0 for x in lanes])     # tile[tx][ty+j]
    print(f"{name:25s} global rd {sectors(rd)} wr {sectors(wr_tiled)}"
          f"  smem store {store}-way load {load}-way")
print(f"{'transposeNaive':25s} global rd {sectors(rd)} wr {sectors(wr_naive)}")
```
*A sector and bank counter for the transpose kernels. Plain Python 3, no GPU needed.*

It printed:

```
transposeCoalesced        global rd 4 wr 4  smem store 1-way load 32-way
transposeNoBankConflicts  global rd 4 wr 4  smem store 1-way load 1-way
transposeNaive            global rd 4 wr 32
```

Second, with an NVIDIA GPU: the post links its complete transpose.cu, host code and timing included; build it with nvcc and compare each kernel to the copy kernel on the same card, as above (not run here). Third, on Apple Silicon: the same five kernels as Metal kernels, run on a 4,096 x 4,096 float matrix (64 MiB each way), 32 x 8 threadgroups, median of 9 interleaved rounds (each the best of 7 timings), each output spot-checked against the CPU at sampled positions.

```
#define TILE 32
#define ROWS 8
kernel void t_padded(device float* o [[buffer(0)]], device const float* i [[buffer(1)]],
                     uint2 g [[threadgroup_position_in_grid]],
                     uint2 t [[thread_position_in_threadgroup]],
                     uint2 ng [[threadgroups_per_grid]]) {
    threadgroup float tile[TILE][TILE + 1];          // padded, as in Harris's post
    uint x = g.x * TILE + t.x, y = g.y * TILE + t.y, w = ng.x * TILE;
    for (uint j = 0; j < TILE; j += ROWS) tile[t.y + j][t.x] = i[(y + j) * w + x];
    threadgroup_barrier(mem_flags::mem_threadgroup);
    x = g.y * TILE + t.x; y = g.x * TILE + t.y;      // transposed block offset
    for (uint j = 0; j < TILE; j += ROWS) o[(y + j) * w + x] = tile[t.x][t.y + j];
}
```
*transposeNoBankConflicts in MSL; the other four kernels differ only as in the CUDA versions. Run on an Apple GPU with a Swift host that compiles the MSL at run time (modeled on add.swift from the programming-model course), timed with the command buffer's gpuEndTime minus gpuStartTime.*

**Animation: Apple GPU: effective bandwidth of the five transpose kernels**
1. Medians: copy 263.4, copySharedMem 264.8, naive 235.9, coalesced 265.6, padded 265.2 GB/s. Naive loses about 10% here, against 82% on the M2050.
2. Staging through threadgroup memory brings the transpose to copy speed. Padding adds nothing measurable: the kernel is limited by DRAM, not by threadgroup memory.

Read the Apple GPU numbers carefully. A strided copy on the same GPU (8 Mi floats, median of 7 interleaved rounds, counting only the bytes each thread uses) fell from 278 GB/s at stride 1 to 184, 110, 62.5 and 33.7 GB/s at strides 2, 4, 8 and 16, and kept falling past stride 8, where NVIDIA's 32-byte sector model flattens. The values fit 278 x 2 / (1 + s) GB/s (185, 111, 62, 33), as if each strided read moved 64 bytes or more; that suggests larger transfer units, which Apple does not document in the sources here. Offsets of 1, 8 and 32 floats changed nothing (277 to 278 GB/s).

The transpose's strided writes cost little, probably because the GPU's caches combine a tile's column writes before they reach DRAM (an inference from the numbers; Apple does not document it in these sources), and the conflicts from lesson 5's measurement stay hidden behind DRAM time. Bank conflicts matter when shared memory is the bottleneck, and here it is not.

**Quiz:** In `transposeCoalesced` (tile declared `[32][32]`), which access suffers the bank conflict?
A. The global read of idata, because it is strided
B. The store into tile[threadIdx.y+j][threadIdx.x]
C. The global write of odata, because it is transposed
D. The read of tile[threadIdx.x][threadIdx.y+j]

*Answer:* D. The read of tile[threadIdx.x][threadIdx.y+j]. The store walks along a tile row (word 32 row + x, banks 0 to 31). The read walks down a column: word 32x + k for x = 0 to 31, all in bank k, a 32-way conflict. Both global accesses are coalesced.

**Quiz:** A teammate drops `__syncthreads()` from the tiled transpose because "each thread only touches its own data." What is wrong?
A. Nothing; the barrier only affects performance
B. Threads read tile elements written by other warps, so they may read before those writes happen
C. Without the barrier the global writes become uncoalesced
D. The barrier is needed only when the tile is padded

*Answer:* B. Threads read tile elements written by other warps, so they may read before those writes happen. Thread (x, y) stores tile[y+j][x] but later reads tile[x][y+j], an element another thread, often in another warp, stored. The NVIDIA transpose post requires `__syncthreads()` because threads write different data to odata than they read from idata, and the CUDA guide says synchronization is necessary when threads of a block share shared memory addresses.

## Lesson 7: Shared memory for reuse: the tiled matrix multiply

The transpose used shared memory to *reorder* bytes: every element was loaded once and stored once. Matrix multiply uses it for something worth more, **reuse**: the same element is needed by many threads.

Take $C = AB$ with all three matrices $N \times N$. Element $C_{rc} = \sum_k A_{rk} B_{kc}$ needs row r of A and column c of B, 2N loads. A naive kernel gives each of the $N^2$ threads one output element and lets it read those 2N values from global memory: $2N^3$ loads in all, although A and B hold only $2N^2$ distinct values. The legacy CUDA C++ Programming Guide puts it this way: A is read N times (once per column of C) and B is read N times.

**Tiling** cuts the repeats. A block of T x T threads computes one T x T tile of C and walks along k in steps of T. At each step every thread loads one element of a T x T tile of A and one of B into shared memory, the block waits at a barrier, each thread does T multiply-adds out of shared memory, the block waits again, and the tiles slide. Every value fetched from global memory now serves T threads, so global loads fall by a factor of T. In the guide's words, A is then read only N/T times. It is the loop blocking from lesson 8 of the cache hierarchy course made explicit: the block, not the cache's replacement policy, decides what stays on chip.

$$
\text{loads}_{\text{naive}} = N^2 \cdot 2N = 2N^3, \qquad \text{loads}_{\text{tiled}} = \underbrace{(N/T)^2}_{\text{blocks}} \cdot \underbrace{N/T}_{\text{steps}} \cdot 2T^2 = \frac{2N^3}{T}
$$
*Each block loads two T x T tiles per step. The reuse factor is T: 16 for 16 x 16 tiles, 32 for 32 x 32.*

**Predict:** N = 4 and T = 2. How many global loads does the naive kernel make, and how many does the tiled kernel make?

*Answer:* **128 and 64.** Naive: 16 threads, each reading a row and a column of 4, so 16 x 8 = 128. Tiled: 4 blocks, 2 steps each, 2 tiles of 4 elements per step: 4 x 2 x 8 = 64. The ratio is T = 2. At N = 1,024 and T = 16 the same formulas give about 2.15 billion versus 134 million.

**Animation: Block (0, 0) of a 4 x 4 multiply with 2 x 2 tiles**
1. A holds 1 to 16 row by row; B[r][c] = (r + c) mod 3. Block (0, 0) computes C's top-left 2 x 2 tile and starts with four zero accumulators, one per thread.
2. Step 0: each thread loads one element of A's tile (rows 0-1, columns 0-1) and one of B's (rows 0-1, columns 0-1). Then the first barrier.
3. Each thread does T = 2 multiply-adds from shared memory: acc[0][0] = 1 x 0 + 2 x 1 = 2. Then the second barrier, so nobody overwrites a tile still in use.
4. Step 1: the tiles slide along k. A's tile is now columns 2-3, B's tile rows 2-3: 8 more loads into the same shared arrays.
5. acc[0][0] = 2 + 3 x 2 + 4 x 0 = 8. The tile is done: 8, 9, 20, 25, matching the top-left 2 x 2 of the full product, which a script checked.

```
#define TILE 16
// C = A x B, all N x N row-major; launch with TILE x TILE blocks and
// a grid of ceil(N / TILE) x ceil(N / TILE) blocks
__global__ void matmulTiled(const float* A, const float* B, float* C, int N)
{
    __shared__ float As[TILE][TILE];
    __shared__ float Bs[TILE][TILE];
    int tx = threadIdx.x, ty = threadIdx.y;
    int row = blockIdx.y * TILE + ty;
    int col = blockIdx.x * TILE + tx;
    float acc = 0.0f;
    for (int k0 = 0; k0 < N; k0 += TILE) {
        // each thread loads one element of each tile; zero-pad past the edge
        As[ty][tx] = (row < N && k0 + tx < N) ? A[row * N + k0 + tx] : 0.0f;
        Bs[ty][tx] = (k0 + ty < N && col < N) ? B[(k0 + ty) * N + col] : 0.0f;
        __syncthreads();                      // tiles fully written
        for (int k = 0; k < TILE; ++k)
            acc += As[ty][k] * Bs[k][tx];      // TILE products from shared memory
        __syncthreads();                      // all reads done before overwrite
    }
    if (row < N && col < N) C[row * N + col] = acc;
}
```
*The tiled kernel in the shape of the legacy Programming Guide's shared-memory matrix multiply, with plain pointers and zero padding for edges. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**Why two barriers.** The first `__syncthreads()` is a read-after-write guard: thread (ty, tx) reads `As[ty][k]` and `Bs[k][tx]` for every k, elements other threads, usually in other warps, just wrote. The second is a write-after-read guard: without it a fast warp could start the next step and overwrite `As` and `Bs` while a slower warp is still reading the current tiles. The legacy guide's kernel has both, with comments saying exactly this, and compute-sanitizer's racecheck from the programming-model course reports the hazard if either is missing.

**Edges.** When N is not a multiple of T, the kernel above loads zeros for elements past the edge, which add nothing to any sum, and only threads inside C store a result.

**Animation: One thread of matmulTiled through one step**
1. Each block owns a 16 x 16 tile of C; thread (ty, tx) owns one element of it and one accumulator register.
2. Load phase: one element of A's tile and one of B's per thread, zero past the edge. Both global reads are coalesced: tx runs along a row.
3. Barrier 1: every element of both tiles is written before anyone reads.
4. 16 multiply-adds from shared memory. As[ty][k] is the same word for a half-warp (a broadcast) and Bs[k][tx] is 16 consecutive words: no bank conflicts.
5. Barrier 2: nobody may overwrite the tiles for k0 = 16 until every warp has finished reading these.
6. After N/16 steps, one coalesced store per thread.

**Banks, with lesson 5's rule.** In a 16 x 16 block one warp covers two rows of threads, ty and ty + 1. `As[ty][k]` gives those half-warps two words, 16 apart in banks: two broadcasts, no conflict. `Bs[k][tx]` gives both half-warps the same 16 consecutive words: broadcasts again, no conflict. With 32 x 32 tiles a warp is one row and the same holds. A script checking every lane agrees.

**Measured here.** The naive and tiled kernels in MSL, N = 1,024, 16 x 16 threadgroups, on an Apple GPU (best of 5 timings per run; sampled outputs matched a CPU reference exactly, since the inputs are small integers). Over four runs:

- naive: 3.06 to 3.60 ms, about 700 down to 600 GFLOP/s ($2N^3$ = 2.15 GFLOP);
- tiled: 1.48 ms in every run checked, about 1,450 GFLOP/s.

That is 2.1 to 2.4 times faster for 16 times fewer global loads: caches already captured part of the reuse in the naive kernel, and the tiled kernel now has other limits (barriers, shared memory traffic, one output per thread). The Best Practices Guide's V100 version of the idea, with the inner dimension equal to one tile, went from 119.9 to 144.4 to 195.5 GB/s effective as it moved first A's tile and then B's into shared memory.

**Animation: Apple GPU: matrix multiply, N = 1,024**
1. GFLOP/s is 2N^3 divided by GPU time. 16 x 16 shared tiles more than double throughput here. The naive kernel varied by about 18% across four runs (3.06 to 3.60 ms); the tiled kernel stayed at 1.48 ms.

> **warn:** **Misconception:** the tiled kernel wins because its loads are better coalesced. The naive kernel's B reads are already coalesced and its A reads are broadcasts. The Best Practices Guide says it directly: the improvement is not due to improved coalescing but to avoiding redundant transfers from global memory.

**What this kernel does not do.** Each thread still computes one output and reads two shared values per multiply-add. Fast GEMMs go further: each thread computes a small block of outputs from registers (register tiling), tensor cores do the multiply-adds, and asynchronous copies load the next tiles while the current ones are used (pipelining). The *CUTLASS and CuTe* course builds that hierarchy. Counted from global loads alone, this kernel's arithmetic intensity is $2N^3 / (4 \cdot 2N^3/T) = T/4$ FLOP per byte: 0.25 naive, 4 at T = 16. The *roofline model* course places such points on its chart.

> **key:** Shared memory tiling turns N global reads of each value into N/T: load a tile cooperatively, barrier, compute from shared memory, barrier, slide. The reuse factor is the tile width.

**Quiz:** A teammate deletes the second `__syncthreads()` in `matmulTiled`, the one after the inner loop, because "the tiles are already loaded." What can go wrong?
A. Nothing; one barrier per step is enough
B. A fast warp can overwrite As and Bs with the next step's tiles while slower warps still read the current ones
C. The global loads become uncoalesced
D. The kernel deadlocks because barriers must come in pairs

*Answer:* B. A fast warp can overwrite As and Bs with the next step's tiles while slower warps still read the current ones. The second barrier guards a write-after-read hazard. After it is gone, warp 0 may finish its 16 multiply-adds, loop, and store the k0 = 16 tile into As and Bs while warp 5 is still reading the k0 = 0 values. The result is silently wrong sums, and compute-sanitizer racecheck would flag the shared memory hazard.

**Quiz:** For N = 1,024, 16 x 16 tiles need about 134 million global loads. What do 32 x 32 tiles need, and what does it cost in shared memory per block?
A. About 134 million, since the matrix size did not change; 8 KB
B. About 34 million, since loads fall with the tile area; 2 KB
C. About 67 million; no shared memory change
D. About 67 million; 8 KB of shared memory (two 32 x 32 float tiles)

*Answer:* D. About 67 million; 8 KB of shared memory (two 32 x 32 float tiles). Loads are 2N^3 / T, so doubling T halves them: 2 x 1,024^3 / 32 is about 67 million. The block now holds two 32 x 32 float tiles, 2 x 1,024 x 4 = 8 KB, against 2 KB for T = 16, and has 1,024 threads. Bigger tiles buy reuse with shared memory and threads.

## Lesson 8: The other paths: constant memory, read-only loads and L2 control

Lessons 1 to 7 used three paths: global loads through L1 and L2, shared memory, and registers. The SM has more read paths, each built for one access pattern, and the L2 can be steered.

A tiny example first: a 9-tap blur, where every thread multiplies the same 9 weights by its own 9 neighboring pixels. The weights are identical across the warp and never change; the pixels differ per thread but are only read. Those two loads suit two different paths.

**Constant memory** is a 64 KB region of device memory (per the Best Practices Guide), declared with `__constant__`, written by the host with `cudaMemcpyToSymbol` and read-only in kernels. Each SM has a constant cache in front of it. The guide's rule: accesses to different addresses by threads within a warp are serialized, so the cost scales with the number of unique addresses the warp reads. If every lane reads the same address, constant memory can be as fast as a register.

Jia et al. measured three levels on the V100: a 2 KiB L1 constant cache per SM with a broadcast latency of about 27 cycles, an L1.5 of at least 64 KiB at about 89, and L2 at about 245. Their measurements show the latency of one warp's constant load rising with the number of distinct addresses.

**Animation: Constant memory: which address each lane reads**
1. taps[k] inside the loop: every lane reads the same address. One access, broadcast to all 32 lanes. This is what constant memory is for.
2. taps[threadIdx.x % 4]: four distinct addresses. The accesses are serialized, so this costs 4 passes instead of 1.
3. taps[threadIdx.x]: 32 distinct addresses, 32 serialized passes. Per-thread indexing is the wrong pattern for constant memory; use a global load.

```
// constant memory: filter taps, written by the host, read by every thread
__constant__ float taps[9];

__global__ void blur9(const float* __restrict__ in, float* __restrict__ out, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < 4 || i >= n - 4) return;
    float acc = 0.0f;
    for (int k = 0; k < 9; ++k)
        acc += taps[k] * in[i + k - 4];   // taps[k]: same address for the whole warp
    out[i] = acc;                          // in: const __restrict__, read-only path
}

void setup(const float* hostTaps)
{
    cudaMemcpyToSymbol(taps, hostTaps, 9 * sizeof(float));
}
```
*Constant memory for the uniform weights and a const __restrict__ pointer for the per-thread pixels. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**The read-only data path.** `__ldg(p)` performs a load through the read-only L1/texture cache. You rarely need to write it: the C++ language extensions say accesses through a `const` pointer marked `__restrict__` in a `__global__` function's parameters are compiled as read-only cache loads, `ld.global.nc` in PTX, like `__ldg`. The legacy guide adds the condition: the data must be read-only for the entire lifetime of the kernel.

`__restrict__` is a promise: for the pointer's lifetime, the memory it points to is accessed only through it. The compiler may then keep loaded values in registers, reorder loads past stores and remove repeated loads. The guide also warns that the extra values held in registers raise register pressure, which can lower occupancy.

**When the promise is false.** Call `blur9(x, x, n)` to blur in place and `in` and `out` alias. The compiler, trusting `__restrict__`, may reorder a load past a store or reuse a value it already loaded, and the read-only path is not required to see writes made during the same kernel. The result is wrong output with no error. An in-place blur is wrong even without `__restrict__`, because thread i overwrites a pixel that its neighbors still read, a race between threads. For an element-wise kernel that might be called in place, the fix is to leave its pointers unmarked.

**Texture memory** in one paragraph: a read-only path with a cache tuned for 2D locality, hardware interpolation and boundary addressing modes, described in the Best Practices Guide. The current Programming Guide says texture and surface memory give no performance advantage for non-graphics work on any currently supported NVIDIA GPU; filtering and addressing are still useful for images, which the *GPU image operators* course covers.

**L2 persistence** (compute capability 8.0 and newer). A data region accessed repeatedly is *persisting*; data touched once is *streaming*. You can set aside part of the L2 for persisting accesses with `cudaDeviceSetLimit(cudaLimitPersistingL2CacheSize, size)`, up to the device's `persistingL2CacheMaxSize`; streaming accesses may use that part only when it is idle. An **access policy window**, set on a stream or a CUDA graph kernel node, names a region (`base_ptr`, `num_bytes`) and a `hitRatio`: that fraction of accesses in the region, chosen at random by the hardware, get `hitProp` (persisting) and the rest `missProp` (streaming). The set-aside is disabled when the GPU runs in MIG (Multi-Instance GPU) mode.

```
// keep a small, reused buffer resident in L2 (compute capability 8.0+)
void persist(cudaStream_t stream, void* data1, size_t num_bytes, int device_id)
{
    cudaDeviceProp prop;
    cudaGetDeviceProperties(&prop, device_id);
    size_t size = min(int(prop.l2CacheSize * 0.75), prop.persistingL2CacheMaxSize);
    cudaDeviceSetLimit(cudaLimitPersistingL2CacheSize, size);   // set-aside

    cudaStreamAttrValue attr;
    attr.accessPolicyWindow.base_ptr  = data1;
    attr.accessPolicyWindow.num_bytes = min((size_t)prop.accessPolicyMaxWindowSize, num_bytes);
    attr.accessPolicyWindow.hitRatio  = 0.6;                       // hint, not a promise
    attr.accessPolicyWindow.hitProp   = cudaAccessPropertyPersisting;
    attr.accessPolicyWindow.missProp  = cudaAccessPropertyStreaming;
    cudaStreamSetAttribute(stream, cudaStreamAttributeAccessPolicyWindow, &attr);

    // ... launch the kernels that reuse data1 in this stream ...

    attr.accessPolicyWindow.num_bytes = 0;                         // window off
    cudaStreamSetAttribute(stream, cudaStreamAttributeAccessPolicyWindow, &attr);
    cudaCtxResetPersistingL2Cache();                               // release the lines
}
```
*The Programming Guide's L2 persistence example as a function: set aside up to three quarters of L2, open a window on the reused buffer, then close it and reset the lines. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**Animation: The Best Practices Guide's sliding-window L2 experiment (A100)**
1. Each thread updates one element of a small, frequently used region and one of a large streaming region. The A100 has 40 MB of L2; 30 MB are set aside.
2. Window on the persistent region, hitRatio 1.0: while the region fits in the 30 MB set-aside, the Best Practices Guide reports up to 50% better performance.
3. Past 30 MB with hitRatio still 1.0, persisting lines evict each other and performance drops by about 10%. A hint that oversubscribes the set-aside thrashes.
4. Fix from the guide: num_bytes = 20 MB and hitRatio = 20 MB / region size, so a random 20 MB stays resident and the rest streams. Good performance at every size.

Persisting lines can outlive their use and squeeze later kernels. Closing the window (`num_bytes = 0`) stops new persisting accesses but leaves existing lines persisting; reset them with an access property of `cudaAccessPropertyNormal` or with `cudaCtxResetPersistingL2Cache()`. The guide strongly discourages waiting for the automatic reset.

**Asynchronous copies** are a last path, owned by other courses. On compute capability 8.0 and newer, `cp.async` (LDGSTS) copies 4, 8 or 16 bytes per thread from global to shared memory without passing through registers, and 16-byte copies can bypass L1. On 9.0 the Tensor Memory Accelerator (TMA) copies whole 1D to 5D tiles, and can swizzle them. The *CUTLASS and CuTe* course builds pipelines on both. Host-device memory (pinned, unified, transfers) belongs to *CPU and GPU co-scheduling* and *GPU memory allocators*.

**In Metal.** MSL has a `constant` address space: read-only buffers passed to a kernel, or program-scope variables that must be initialized where declared, next to the read-write `device` address space (MSL specification, section 4). The Apple documents opened for this course do not describe how the hardware serves divergent constant reads, so do not assume CUDA's serialization rule there. Put uniform parameters in `constant` and measure anything else.

> **warn:** **Misconception:** `__restrict__` is a harmless performance hint you can add everywhere. It is a promise about aliasing. If two pointers can overlap, the compiler is free to produce wrong results, and the read-only path assumes nothing writes the data during the kernel.

> **key:** Pick the path by the access pattern: one address per warp and small, constant memory; per-thread data that is read-only for the whole kernel, `const __restrict__`; a buffer reused across kernels, an L2 window; everything else, coalesced global loads and shared memory tiles.

**Quiz:** 32 lanes of a warp read `coef[threadIdx.x % 4]` from a `__constant__` array. What does the Best Practices Guide's rule predict?
A. Four serialized accesses, one per distinct address
B. One access, because constant memory always broadcasts
C. 32 accesses, one per lane
D. A 4-way bank conflict, as in shared memory

*Answer:* A. Four serialized accesses, one per distinct address. Constant memory accesses to different addresses within a warp are serialized, and the cost scales with the number of unique addresses. Four distinct addresses mean four accesses. It is not a bank conflict: there are no banks in the rule, only distinct addresses.

**Quiz:** A kernel declared `scale(const float* __restrict__ in, float* __restrict__ out, int n)` is called as `scale(x, x, n)` to work in place. What is the problem?
A. None; const already prevents any aliasing problem
B. It only makes the kernel slower because the read-only cache misses
C. The call breaks the restrict promise: in and out alias, so reordered or cached loads and the read-only path may give wrong results
D. The compiler rejects the call at compile time

*Answer:* C. The call breaks the restrict promise: in and out alias, so reordered or cached loads and the read-only path may give wrong results. __restrict__ promises the memory is accessed only through that pointer, and a const __restrict__ kernel parameter is compiled to read-only cache loads, valid only for data that no one writes during the kernel. Aliased in place, both promises are false, nothing checks them, and the output can be silently wrong.

**Quiz:** The L2 set-aside is 16 KB, an access policy window covers 32 KB, and hitRatio is 0.5. What does the hardware do, per the Programming Guide?
A. Caches the whole 32 KB window, evicting older lines to keep the most recent 16 KB
B. Picks at random about 16 KB of the 32 KB to treat as persisting in the set-aside
C. Ignores the window because it is larger than the set-aside
D. Caches the first 16 KB of the window and streams the second

*Answer:* B. Picks at random about 16 KB of the 32 KB to treat as persisting in the set-aside. hitRatio is the fraction of accesses that receive hitProp, chosen at random. With 0.5, about half of the 32 KB window, 16 KB, persists in the set-aside, which avoids thrashing. With 1.0 the hardware tries to keep the whole window and evicts lines to keep the most recently used 16 KB.

## Sources

- [CUDA Programming Guide: Writing CUDA kernels (memory spaces, coalescing, banks, transpose)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)
- [CUDA C++ Best Practices Guide (memory optimizations, effective bandwidth)](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [Mark Harris: An Efficient Matrix Transpose in CUDA C/C++ (NVIDIA blog)](https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/)
- [Nsight Compute Profiling Guide (sectors, cache lines, requests)](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)
- [NVIDIA Hopper Tuning Guide (H100 per-SM sizes, L2, HBM3)](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)
- [NVIDIA Hopper Architecture In-Depth (H100 specifications)](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
- [CUDA Programming Guide: compute capabilities (shared memory banks, limits)](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)
- [Jia et al.: Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking (arXiv 1804.06826)](https://arxiv.org/abs/1804.06826)
- [Jia et al.: Dissecting the NVidia Turing T4 GPU via Microbenchmarking (arXiv 1903.07486)](https://arxiv.org/abs/1903.07486)
- [Nsight Compute Compute Triage Guide (Little's law, bytes in flight, banks, async copies)](https://docs.nvidia.com/nsight-compute/ComputeTriage/index.html)
- [Vasily Volkov: Better Performance at Lower Occupancy (GTC 2010)](https://www.nvidia.com/content/GTC-2010/pdfs/2238_GTC2010.pdf)
- [NVIDIA blog: CUDA Pro Tip: Increase Performance with Vectorized Memory Access](https://developer.nvidia.com/blog/cuda-pro-tip-increase-performance-with-vectorized-memory-access/)
- [CUDA C++ Programming Guide, legacy edition (CUDA 12.9): shared-memory matrix multiply, per-architecture caching, TMA swizzle](https://docs.nvidia.com/cuda/archive/12.9.0/cuda-c-programming-guide/index.html)
- [CUDA Programming Guide: C/C++ language extensions (__constant__, __restrict__, __ldg)](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html)
- [CUDA Programming Guide: L2 cache control (set-aside, access policy windows)](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/l2-cache-control.html)
- [CUDA Programming Guide: asynchronous data copies (LDGSTS, TMA)](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/async-copies.html)
- [Apple: Metal Shading Language Specification (address spaces)](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
- [Apple: Metal feature set tables (GPU families, threadgroup memory limits)](https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf)
