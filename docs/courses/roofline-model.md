# Roofline model and GPU bandwidth measurement

Bound any kernel by peak FLOP/s and memory bandwidth: compute intensity and the ridge point, measure both roofs with copy and FMA kernels, place GEMM and LLM decode, and build a roofline for your own machine.

GPU and accelerators · Core · 7 lessons · about 92 minutes · https://devdump.katkode.com/courses/roofline-model

Why it matters: The roofline bounds kernels by compute and memory bandwidth.

Prerequisites: [GPU memory hierarchy and coalescing](https://devdump.katkode.com/courses/gpu-memory-hierarchy-coalescing.md)

## What you will learn

- Compute the arithmetic intensity of GEMM, GEMV and elementwise kernels from FLOP and byte counts
- Explain why the ridge point decides whether a kernel is memory bound or compute bound
- Measure achieved DRAM bandwidth with a copy kernel and avoid the cache, unit and warm-up traps
- Measure a flat roof with an ERT-style FMA sweep and explain why one dependent chain falls short
- Place your own kernel from analytic and counter-based FLOP and byte counts
- Predict why batch 1 LLM decode reaches well under 1 percent of H100 peak FLOP/s
- Build a roofline for your own CPU or GPU with STREAM Triad, a matmul and placed kernels
- Read a hierarchical roofline and wave quantization effects to judge where performance is lost

## Lesson 1: Why a kernel is limited by its slowest resource

A GPU datasheet advertises two headline numbers: how fast it can do math, in floating-point operations (FLOPs) per second, and how fast it can move data between its DRAM and the chip (bytes per second). A kernel needs both. It cannot finish before its math is done, and it cannot finish before its data has arrived.

We will use one GPU throughout: the **NVIDIA H100 SXM**. Its datasheet lists 3.35 TB/s of HBM3 memory bandwidth, where tera means $10^{12}$, HBM is the stacked DRAM from the previous course and HBM3 its third generation. It also lists 1,979 TFLOP/s of BF16 Tensor Core math, marked "with sparsity".

Three terms in that line need unpacking. **BF16** (bfloat16) is the "brain floating point" format from Google Brain, a 16-bit number with 1 sign bit, 8 exponent bits and 7 mantissa bits. It keeps all 8 exponent bits of **FP32** (32-bit floating point) but only 7 of its 23 mantissa bits, so it covers the same range of sizes with less precision, and each value takes 2 bytes.

**Tensor Cores** are matrix units inside each SM, first added in NVIDIA's V100 data center GPU in 2017. One Tensor Core instruction multiplies two small matrix tiles and adds the product to a third, so they deliver far more FLOP/s than the regular CUDA cores, but only for matrix math. Everything else runs on the regular cores.

**2:4 structured sparsity** means that in every group of 4 consecutive weights at most 2 are nonzero. The Tensor Cores skip the zeros, which is where the doubled "with sparsity" figure comes from. Ordinary dense matrices have no such pattern, so dense BF16 math peaks at half of that: **989.5 TFLOP/s**.

In the previous course you saw how warps fetch memory in coalesced sectors. The GPU and inference basics course sketched arithmetic intensity and the roofline for LLM serving; this course makes both precise and measures them. Now we zoom out and ask a coarser question: given how many FLOPs a kernel does and how many bytes it must move to and from DRAM, what is the best time it could possibly reach?

The simplest model assumes math and memory traffic overlap perfectly, so the kernel takes as long as the slower of the two.

$$
T \ge \max\left(\frac{F}{P_{\text{peak}}},\ \frac{Q}{B_{\text{peak}}}\right)
$$
*F is the FLOP count, Q the bytes moved to and from DRAM, P peak FLOP/s, B peak bandwidth. This is a lower bound on time, not a prediction.*

**Predict:** A ReLU (rectified linear unit) replaces each element x with max(x, 0). Run over 2^28 BF16 values, it does one operation per element and reads and writes 2 bytes per element. On an H100, roughly how does its math time compare to its memory time?

*Answer:* Math: 2^28 FLOP / 989.5 TFLOP/s = **0.27 us**. Memory: 4 bytes x 2^28 = 1.07 GB / 3.35 TB/s = **320.5 us**. Memory takes over 1,000 times longer. (Simplified: we used the Tensor Core peak, but ReLU runs on the regular cores; even at the 67 TFLOP/s FP32 peak its math takes only 4.0 us, still 80 times less than the memory time.) Making the math faster would change nothing; only moving fewer bytes helps.

**Animation: Math time versus memory time on an H100 (BF16)**
1. ReLU on 2^28 BF16 values: even at Tensor Core speed, 0.27 us of math hides inside 320.5 us of memory traffic. The kernel is memory bound; the math units sit idle almost the whole time.
2. An 8192 x 8192 x 8192 BF16 GEMM (general matrix multiply): 1.1 TFLOP (2 x 8192^3) of math takes 1,111 us, while its 402.7 MB of minimum traffic (three 8192 x 8192 matrices, 2 bytes each) needs only 120.2 us. Now math dominates: compute bound.
3. One decode step (a language model producing one new token) of a 4096 x 4096 linear layer at batch 1, a GEMV (matrix times vector): 0.034 us of math, 10.0 us to stream the 33.6 MB weight matrix. Memory bound by about 300 times.

The ratio that decides which side wins is **arithmetic intensity**: FLOPs performed divided by bytes moved, in FLOP/byte. NVIDIA's GPU Performance Background guide defines it exactly this way and compares it to the GPU's own ratio of math rate to memory bandwidth, which it calls the **ops:byte ratio**. If the kernel's intensity is below the GPU's ops:byte ratio, memory time is longer and the kernel is memory limited; above it, math limited.

> **warn:** A third limiter exists: latency. If a kernel launches too few threads to keep the GPU busy, it reaches neither the math peak nor the bandwidth peak. NVIDIA's guide lists "latency if there is not sufficient parallelism" as the likely limiter in that case. The max formula above assumes enough parallelism.

The GPU memory hierarchy and coalescing course showed why with Little's law: to sustain bandwidth B against memory latency L, about B x L bytes must be in flight at once, and each warp can only keep so many loads outstanding. Too few warps means too few bytes in flight, so even a perfectly coalesced copy sits below the bandwidth slope.

The figure below is a measurement on an integrated GPU whose 20 GPU cores play the role of SMs and whose 32-thread SIMD groups play the role of warps.

**Animation: One 128 MiB copy at different parallelism (20-core integrated GPU)**
1. One run (best of 3): a Metal grid-stride float4 copy of 128 MiB, launched with 20 to 32,768 SIMD groups in total. With about 1 group per core it reaches 69.7 GB/s; with about 8 it reaches 261.5 GB/s, and more groups add almost nothing.
2. Same data as a share of the rated 307 GB/s: 22.7 percent at 1 group per core, 85.2 percent at 8, 87.9 percent at the largest launch. The first bars are latency bound: not enough bytes in flight. (Groups per core assume an even spread.)

**Quiz:** A kernel does 2 GFLOP and moves 4 GB on an H100 (989.5 TFLOP/s BF16, 3.35 TB/s). Which change would speed it up the most?
A. Fusing it with the next kernel so its output never goes to DRAM
B. Switching from BF16 to FP8 Tensor Cores to double the math rate
C. Raising the SM clock to increase peak FLOP/s
D. Unrolling the inner loop to improve instruction level parallelism

*Answer:* A. Fusing it with the next kernel so its output never goes to DRAM. Math time is 2 GFLOP / 989.5 TFLOP/s = 2 us, memory time is 4 GB / 3.35 TB/s = 1,194 us. The kernel is memory bound, so only cutting bytes (fusion keeps intermediates on chip) helps. Every option that speeds up math leaves the 1,194 us untouched.

**Quiz:** Kernel X has intensity 50 FLOP/byte and kernel Y has 500 FLOP/byte. The GPU's ops:byte ratio is about 295. What can you conclude?
A. Both are compute bound because 50 and 500 are both much larger than 1
B. X is compute bound and Y is memory bound
C. X is memory bound; Y can be compute bound if it has enough parallelism
D. Neither, because intensity says nothing without the clock frequency

*Answer:* C. X is memory bound; Y can be compute bound if it has enough parallelism. Compare each intensity to the machine ratio, not to 1. 50 is below 295, so memory time dominates for X. 500 is above 295, so Y's math time dominates, provided enough threads run to reach the peak at all.

## Lesson 2: The roofline: attainable FLOP/s versus intensity

Williams, Waterman and Patterson turned the max formula into a picture in their 2008 Berkeley report, published in Communications of the ACM in 2009. Performance is F / T. Since T is at least the larger of the math time $F/P_{\text{peak}}$ and the memory time $Q/B_{\text{peak}}$, F / T is at most the smaller of two rates: F divided by the math time, which is $P_{\text{peak}}$, and F divided by the memory time, which is $B_{\text{peak}} \times F/Q$. Writing the intensity as $I = F/Q$ gives the best performance any kernel with intensity I can attain on a given machine.

$$
P_{\text{attainable}}(I) = \min\left(P_{\text{peak}},\ B_{\text{peak}} \times I\right)
$$
*The paper's form: Attainable GFlops/sec = Min(Peak Floating Point Performance, Peak Memory Bandwidth x Operational Intensity).*

On a log-log plot with intensity on the x axis and FLOP/s on the y axis, $B \times I$ is a straight sloped line (its log is $\log B + \log I$, a line of slope 1 lifted by $\log B$) and $P_{\text{peak}}$ is a flat line. Together they form a roof. Any kernel's achieved performance must sit under that roof at its own x position.

The two lines meet at the **ridge point**, at $I^{*} = P_{\text{peak}} / B_{\text{peak}}$. The paper puts it plainly: the ridge point's x coordinate is the minimum intensity needed to reach maximum performance. For the H100 in dense BF16 that is 989.5 / 3.35 = **295.4 FLOP/byte**.

**Animation: Roofline of an H100 SXM (drag peak and bandwidth)**
1. Dense BF16 on Tensor Cores: 989.5 TFLOP/s and 3.35 TB/s put the ridge at 295.4 FLOP/byte. A batch 1 GEMV at 1 FLOP/byte can reach at most 3.35 TFLOP/s, 0.34 percent of peak.
2. Same chip, FP64 (64-bit double precision) on the regular cores: 34 TFLOP/s per the datasheet. The ridge falls to 10.1 FLOP/byte, so far more kernels can reach the FP64 peak. The ridge depends on the precision and unit, not just the chip.
3. Hypothetical: keep 989.5 TFLOP/s but raise bandwidth to 5 TB/s. The slope moves up and the ridge drops to 197.9 FLOP/byte. More bandwidth helps only kernels left of the ridge.
4. Hypothetical: keep 3.35 TB/s and double math to 1979 TFLOP/s. The ridge moves right to 590.7 FLOP/byte. Memory bound kernels gain nothing, and fewer kernels can reach the new peak.

> **key:** The ridge point tells you how hard the machine is to feed. The paper notes that a ridge far to the right means only kernels with very high intensity can reach peak. From the V100, NVIDIA's 2017 data center GPU (125 TFLOP/s of Tensor Core math over about 900 GB/s, a ridge of 138.9), to the H100 in BF16 (295.4), the ridge more than doubled.

**Animation: Ridge points across machines (FLOP/byte)**
1. The paper's 2008 Opteron X2 (a two-socket AMD CPU server): 17.6 GFLOP/s peak and 15 GB/s measured, a ridge of 1.17 (the paper rounds it to 1.0). The H100 FP64 ridge is 10.1; V100 (125 TFLOP/s, about 900 GB/s) is 138.9; H100 BF16 is 295.4.

> **tip:** Terminology: the original paper says **operational intensity** and counts only DRAM traffic after the caches have filtered it. NVIDIA's docs and Nsight Compute say **arithmetic intensity**. In this course the two mean the same thing unless we name a cache level explicitly.

**Quiz:** A vendor releases a GPU with twice the Tensor Core FLOP/s of its predecessor and the same memory bandwidth. Which kernel speeds up the most?
A. A batch 1 GEMV at 1 FLOP/byte
B. A large square GEMM at about 1,365 FLOP/byte
C. A softmax at about 1 FLOP/byte
D. All three speed up by the same 2x

*Answer:* B. A large square GEMM at about 1,365 FLOP/byte. Doubling the flat roof only raises kernels to the right of the old ridge. The GEMV and softmax sit on the sloped bandwidth line, which did not move, so they gain nothing. Only the high intensity GEMM can climb to the new, higher roof.

**Quiz:** On the H100 in dense BF16, a kernel with intensity 100 FLOP/byte achieves 200 TFLOP/s. How close is it to its roofline bound?
A. At 20 percent of the bound, since the peak is 989.5 TFLOP/s
B. Above the bound, so the measurement must be wrong
C. Exactly at the bound because 100 is below the ridge
D. At about 60 percent of the bound, which is 335 TFLOP/s

*Answer:* D. At about 60 percent of the bound, which is 335 TFLOP/s. Left of the ridge the bound is B x I = 3.35 x 100 = 335 TFLOP/s, not the flat peak. 200 / 335 is about 60 percent. Comparing to 989.5 overstates the gap, because no kernel at intensity 100 can reach that height.

## Lesson 3: Measuring achieved bandwidth with a copy kernel

The roofline is only as good as its two numbers. The paper did not take bandwidth from the DRAM spec: the authors wrote progressively optimized microbenchmarks to find **sustainable** DRAM bandwidth, which they describe as the steady state bandwidth of the memory system, not the pin bandwidth of the DRAM chips (the rate their data pins could signal in theory). The same advice applies to GPUs.

The CUDA C++ Best Practices Guide shows how the theoretical number is built from hardware specs. A V100 has HBM2 (second generation HBM) at an 877 MHz memory clock on a 4096-bit interface, double data rate. Double data rate means data moves on both the rising and the falling edge of each clock tick, so there are two transfers per cycle. Each transfer carries 4096 bits, which is 512 bytes, so the peak is 877 million cycles per second x 512 bytes x 2:

$$
B_{\text{theory}} = 0.877\times 10^{9}\ \text{Hz} \times \frac{4096}{8}\ \text{bytes} \times 2 = 898\ \text{GB/s}
$$
*The guide notes the same value is 836.4 GiB/s if you divide by 1024^3 instead of 10^9. Use the same divisor for theory and measurement.*

$$
B_{\text{effective}} = \frac{(B_r + B_w)/10^{9}}{t}\ \text{GB/s}
$$
*From the CUDA guide: bytes read plus bytes written by the kernel, divided by the measured time in seconds.*

A copy kernel `c[i] = a[i]` is the cleanest probe: it does no math, reads each byte of `a` once and writes each byte of `c` once, so $B_r + B_w$ is exactly two arrays. STREAM, written by John McCalpin, is the standard test of sustainable memory bandwidth: it times four simple loops over arrays too big for any cache, Copy (one array into another), Scale (times a constant), Add (sum of two arrays) and Triad (one array plus a constant times another). BabelStream, the GPU take on STREAM from the University of Bristol, does exactly this. By default it uses 33,554,432 doubles per array (268.4 MB), counts Copy as 2 arrays moved, repeats each kernel 100 times and ignores the first run.

Two pieces of the kernel below come from earlier courses. A **grid-stride loop** (from the CUDA and Metal programming model course) starts each thread at its global index and steps by the total number of threads in the grid, so a grid of any size covers the whole array. **CUDA events** (covered in depth in the CPU and GPU co-scheduling course, which is not a prerequisite) are timestamps recorded into a stream on the GPU's own timeline, so the time between two of them measures the GPU work, not host-side launch delays.

**Animation: Timing a copy kernel and computing GB/s**
1. A grid-stride loop, as in BabelStream's CUDA copy: each thread starts at its global index and steps by the grid's total thread count, so any grid covers the array. Consecutive threads touch consecutive doubles, so every warp access is fully coalesced.
2. Count bytes from the algorithm, not from a profiler: one read and one write per element. Each array is 268.4 MB, far larger than the H100's 50 MB L2, so the data really comes from HBM.
3. Run once untimed. The first launch can include one-time startup costs that are not bandwidth; BabelStream likewise discards its first iteration.
4. CUDA events (timestamps the GPU records in its own work stream) bracket the second launch on the GPU timeline. Synchronize on the stop event before reading the elapsed time. Suppose it reports 0.180 ms (an illustrative value).
5. 536.9 MB / 0.180 ms = 2,982.6 GB/s, which is 89.0 percent of the 3.35 TB/s datasheet figure. Repeat many times and report the best or median, not one run.

Real measurements land below the datasheet. The Empirical Roofline Toolkit (ERT) from Lawrence Berkeley National Laboratory, as extended by Yang, Wang, Farrell, Kurth and Williams, measured **828.8 GB/s** of HBM bandwidth on a V100 rated at about 900 GB/s, and 103.7 TFLOP/s on its Tensor Cores against the 125 TFLOP/s headline (lesson 4 shows why the headline is the wrong yardstick). Build your roofline from measured ceilings like these, or you will think kernels are further from the roof than they can ever get.

**Animation: V100 HBM2 bandwidth: three different numbers**
1. The rounded datasheet figure (900), the CUDA guide's formula (898) and a tuned microbenchmark (828.8, 92 percent of 900). The measured number is the real roof for your kernels.

> **warn:** Common traps:
> - **Arrays that fit in L2.** An 8 MB array on an H100 (50 MB L2) measures cache bandwidth, not HBM.
> - **Mixing GB and GiB.** 2,982.6 GB/s is 2,777.8 GiB/s. Use one divisor for both theory and measurement.
> - **Timing the first launch** or using host timers without synchronizing.
> - **Uncoalesced or strided access**, which measures your access pattern, not the memory.

Which tool? The CUDA samples once shipped `bandwidthTest`, but its changelog for CUDA 12.9 removes it as out of date and points to [NVBandwidth](https://github.com/NVIDIA/nvbandwidth), which measures copies across links (host to device, GPU to GPU) with copy engines (dedicated data-movement hardware separate from the SMs) or SM kernels. For on-device HBM bandwidth, a STREAM-style kernel such as [BabelStream](https://github.com/UoB-HPC/BabelStream) is the direct analog of the paper's microbenchmarks.

**Quiz:** A colleague times a copy of two 4 MB float arrays on an H100 and reports 6 TB/s, far above the 3.35 TB/s datasheet. What is the most likely explanation?
A. The arrays fit in the 50 MB L2, so the copy measured cache bandwidth
B. The datasheet understates HBM3 bandwidth for float data
C. They forgot to count the write, so the number should be doubled
D. Coalesced access lets HBM exceed its rated bandwidth

*Answer:* A. The arrays fit in the 50 MB L2, so the copy measured cache bandwidth. After the warm-up run, 8 MB of data sits in the 50 MB L2, so the timed run is served mostly from cache. Arrays must be many times larger than the last level cache. Forgetting the write would make the result too low, not too high.

**Quiz:** Your Triad kernel a[i] = b[i] + s * c[i] on 2^25 doubles takes 0.30 ms. What effective bandwidth do you report?
A. 1,789.6 GB/s, counting only the two arrays read
B. 894.8 GB/s, counting one array
C. 2,684.4 GB/s, counting two reads and one write
D. 3,579.1 GB/s, counting four arrays

*Answer:* C. 2,684.4 GB/s, counting two reads and one write. Triad reads b and c and writes a: three arrays of 268.4 MB, 805.3 MB total. 805.3 MB / 0.30 ms = 2,684.4 GB/s. BabelStream gives Triad a weight of 3 for exactly this reason.

## Lesson 4: Measuring the flat roof and placing your own kernel

Lesson 3 measured the sloped roof with a copy kernel. The flat roof needs its own probe. Start tiny: one thread computes `x = x * a + b` four times. Each step needs the previous x, so the four **FMAs** (fused multiply-adds: one instruction computing a x b + c, counted as 2 FLOPs) run one after another, each waiting for the last result. Give the thread four separate x values instead and the four FMAs are independent, so they can overlap in the pipeline.

Nsight Compute's guide puts a number on the wait: on NVIDIA GPUs a dependent FFMA (FP32 FMA) to FFMA chain has a latency of 4 cycles. A peak-FLOP probe therefore needs many independent chains in flight, from more threads, more chains per thread, or both.

The Empirical Roofline Toolkit (ERT), whose V100 numbers you met in lesson 3, measures both roofs with one kernel. Each thread walks an array with a grid-stride loop. For every element it loads `A[i]`, runs a chain `beta = beta * A[i] + alpha`, and stores the result back. A compile-time constant, `ERT_FLOP`, sets the FLOPs per element (1, 2, 4, up to 1024) while the bytes stay fixed at one read and one write.

So the intensity is `ERT_FLOP` divided by twice the element size, and sweeping `ERT_FLOP` walks the same kernel along the x axis: memory bound at small values, compute bound at large ones. Each element's chain is dependent; the independent work comes from the other threads on a GPU, and from an unrolled loop over neighbouring elements on a CPU.

```
#include <metal_stdlib>
using namespace metal;
// ERT-style probe, NF = FLOPs per element (replaced by a literal before compiling)
kernel void ert(device float* A [[buffer(0)]], constant uint* k [[buffer(1)]],
                uint gid [[thread_position_in_grid]], uint gsz [[threads_per_grid]]) {
    const float alpha = 2.0f;
    for (uint i = gid; i < k[0]; i += gsz) {   // grid-stride loop
        float a = A[i];                         // 4 bytes read
        float b = 1.0f;
        #pragma unroll
        for (int r = 0; r < NF / 2; ++r) b = fma(b, a, alpha);  // NF FLOPs
        A[i] = -b;                              // 4 bytes written: A = -1 stays -1
    }
}
```
*The Metal version we ran on an integrated GPU, modeled on ERT's CUDA kernel. 32 Mi floats (128 MiB), 1 Mi threads, best of 3, timed with command-buffer GPU start and end times. NF = 1 uses one add instead. Compiled with fast math off.*

**Animation: ERT-style sweep on a 20-core integrated GPU (measured)**
1. One sweep, best of 3 per point: 13 builds of one kernel, 1 to 4,096 FLOPs per element. Up to 128 FLOPs per element (16 FLOP/byte) every point sits on a 261 to 272 GB/s slope: the GPU moves bytes at full speed and the math is free.
2. From 256 FLOPs per element (32 FLOP/byte) on, the points flatten at 8.16 to 8.26 TFLOP/s: the measured flat roof. A roof through 266 GB/s and 8,257 GFLOP/s puts the ridge at about 31 FLOP/byte.
3. The vendor rates this chip at 307 GB/s. Drawing the slope at 307 lifts it above every measured point: the measured slope reaches 85 to 89 percent of the rated number. The vendor's spec page gives no FLOP/s figure, so the flat roof is measured only.

**Predict:** A register-only FMA kernel (no memory traffic, 16,384 FMAs per thread, one dependent chain per thread) is launched with only 20 SIMD groups in total, about one per GPU core. Roughly what fraction of the 8.26 TFLOP/s flat roof will it reach?

*Answer:* Measured on the same GPU (best of 3; a rerun matched): **127.5 GFLOP/s, about 1.5 percent**. Neither FLOPs nor bytes limit it: too few independent FMAs are in flight, the latency limiter from lesson 1. More chains per thread help: at 20 groups, 2 chains reached 1,088 (990 on the rerun) and 8 chains 1,681.9 (20 percent). The launch sets a second cap: each GPU core is usually described as four 32-lane units, and one SIMD group runs on only one of them, so 20 groups can reach at most a quarter of the roof, about 2 TFLOP/s, which is where 8 chains level off.

**Animation: Register-only FMA kernel vs work in flight (20-core GPU)**
1. One run. One dependent chain per thread: 20 and 160 groups both take 0.165 ms, as each thread waits on every result. Some single-chain runs were slower than latency alone explains.
2. Eight independent chains per thread: the same small launches reach 1,682, 7,192 and 7,779 GFLOP/s. Independent work inside a thread (ILP) substitutes for more threads. The best register-only run was 8,189 GFLOP/s, just under the 8,257 of the ERT sweep.

> **warn:** Check that a FLOP benchmark did the work. Our first version gave every thread identical inputs, and with 2 or more chains per thread it reported hundreds of TFLOP/s, which is physically impossible. Turning fast math off (Metal's `mathMode = .safe`) did not fix it; making each thread's starting value depend on its index did. We did not dig into what the compiler removed. Compare every result with a CPU reference and with a plausible peak.

Why does a measured flat roof sit below the datasheet? ERT's authors say measured ceilings reflect real power and thermal limits and real programming models. On a V100 their extended ERT measured 15.2 TFLOP/s in FP32, within 5 percent of the advertised 15.7. For Tensor Cores they computed a theoretical 107.5 TFLOP/s at a 1.312 GHz clock (80 SMs x 8 Tensor Cores x 64 FMAs x 2 FLOPs per cycle) and reached 103.7 with cuBLAS, 96.5 percent. The 125 TFLOP/s headline from lesson 2 corresponds to about 1.53 GHz by the same formula: every peak figure assumes a clock.

Each execution unit and precision is its own flat roof, so measure the one your kernel uses.

**Animation: Measured flat roofs on one V100 (extended ERT)**
1. Four flat roofs on the same chip, from Yang et al.: 7.7, 15.2, 29.2 and 103.7 TFLOP/s. A kernel doing FP32 math on the regular cores can never reach the Tensor Core roof, however high its intensity.

To place your own kernel you need three numbers: run time, FLOPs and DRAM bytes. Count FLOPs and bytes by hand first, from the algorithm, as lesson 3 did for the copy kernel. Then cross-check with hardware counters. In Nsight Compute, FP32 FLOPs are the sum of the `fadd` and `fmul` instruction counts plus twice the `ffma` count (each FMA is 2 FLOPs), and DRAM bytes are `dram__bytes_read.sum` plus `dram__bytes_write.sum`.

Two defaults matter: `ncu` flushes all GPU caches before each replay pass (`--cache-control all`) and locks clocks (`--clock-control`, default `boost`), so counters describe the kernel in isolation at a fixed clock; measure the roof and your kernel at the same clock, or use `--clock-control none` to profile at the clocks your application really sees. Profiler workflow in depth belongs to the GPU profiling and speed-of-light course.

```
# Not run here: needs an NVIDIA GPU and Nsight Compute.
ncu --kernel-name tiled_sgemm --launch-count 1 --metrics \
  gpu__time_duration.sum,\
smsp__sass_thread_inst_executed_op_fadd_pred_on.sum,\
smsp__sass_thread_inst_executed_op_fmul_pred_on.sum,\
smsp__sass_thread_inst_executed_op_ffma_pred_on.sum,\
dram__bytes_read.sum,dram__bytes_write.sum ./app

# FLOPs     = fadd + fmul + 2 * ffma
# intensity = FLOPs / (dram read + write bytes)
# FLOP/s    = FLOPs / gpu__time_duration
```
*Not run here (it needs an NVIDIA GPU). Metric names from the Nsight Compute nvprof transition table; check them with ncu --query-metrics on your version.*

Worked example on the same GPU: a naive and a 16 x 16 tiled FP32 matrix multiply (the shared memory tiled kernel from the GPU memory hierarchy and coalescing course, written in Metal) at N = 2048. Both do $2N^3$ = 17.18 GFLOP. Analytic byte counts bracket the truth:

- Naive with no cache: every FMA loads one float of A and one of B, 8 bytes per 2 FLOPs, intensity 0.25.
- Tiled with no cache beyond the tile: each loaded element serves 16 FMAs, intensity 4.
- Ideal, each matrix moved once: 50.3 MB, intensity 341.

Measured (one run, best of 3): naive 24.28 ms, **707.7 GFLOP/s**; tiled 11.82 ms, **1,453.3 GFLOP/s**. Both matched a CPU reference at four checked entries.

**Animation: Placing two matmuls on the measured GPU roof**
1. At their no-cache intensities the points sit far above the slope: 0.25 x 266 allows only 66.5 GFLOP/s, yet the naive kernel ran at 707.7. A point this far above the roof means the byte count is wrong, not the roof.
2. The roof gives a floor on the real intensity: achieved FLOP/s divided by bandwidth, 707.7 / 266 = 2.66 and 1,453.3 / 266 = 5.46. Caches served most of the loads; counters would give the exact bytes.
3. Same FLOPs, different bytes, both far below the flat roof (8.6 and 17.6 percent of 8,257 GFLOP/s). Their real intensities are only bounded below, so only counters can place them against the ridge (31). Next step: register tiling (CUTLASS and CuTe course).

> **key:** A kernel's point needs time, FLOPs and bytes. Count FLOPs and bytes from the algorithm, then compare with counters. Measured bytes below your count mean caches gave you reuse; above it means over-fetch, such as whole 32-byte sectors pulled in for strided accesses. A point well above a measured roof means the byte count is too high; one just above it may only mean the roof was measured low (266 GB/s measured against 307 rated here).

**Quiz:** An analytic count says your kernel moves 10 GB for 5 GFLOP (intensity 0.5). On a GPU with a measured 2 TB/s roof it runs in 1 ms, which is 5 TFLOP/s. What can you conclude?
A. It is memory bound and runs at exactly the roof
B. The roof measurement must be wrong
C. Its real DRAM traffic is under 10 GB: the roof allows only 1 TFLOP/s at intensity 0.5, so caches must be giving reuse
D. It is compute bound because 5 TFLOP/s is a lot

*Answer:* C. Its real DRAM traffic is under 10 GB: the roof allows only 1 TFLOP/s at intensity 0.5, so caches must be giving reuse. At intensity 0.5 the roof allows 2 TB/s x 0.5 = 1 TFLOP/s, but the kernel ran at 5 TFLOP/s. The roof is a hard bound, so the real intensity must be at least 5 / 2 = 2.5 FLOP/byte: at most 5 GFLOP / 2.5 = 2 GB of DRAM traffic. Caches absorbed most of the 10 GB you counted. Counters such as dram__bytes_read.sum would give the exact number.

**Quiz:** Your peak-FLOP kernel keeps one accumulator per thread and launches one 32-thread group per GPU core. It reaches 2 percent of the vendor's FP32 peak. What is the most effective fix?
A. Give each thread several independent accumulators, or launch many more threads
B. Use larger arrays so the data comes from DRAM
C. Count each FMA as 1 FLOP instead of 2
D. Switch to a copy kernel to measure the flat roof

*Answer:* A. Give each thread several independent accumulators, or launch many more threads. A single dependent chain per thread issues one FMA per pipeline latency, and one group per core cannot cover that wait. More independent chains per thread (ILP) or more groups (parallelism) keep the ALUs busy. In our runs at 20 groups, 2 to 8 chains raised 1,088 to 1,682 GFLOP/s. Array size is irrelevant to a register-only kernel.

## Lesson 5: Placing GEMM, softmax and LLM decode on the roofline

To place a kernel, count its FLOPs and its minimum DRAM bytes. NVIDIA's Matrix Multiplication Background guide does this for a GEMM (general matrix multiply) of an M x K matrix by a K x N matrix. General matrix multiply is the name of this routine in BLAS (Basic Linear Algebra Subprograms), the standard library of matrix routines. Each of the M x N outputs is a dot product of length K, so it needs M N K fused multiply-adds. Each FMA (lesson 4) counts as 2 FLOPs, one multiply and one add, giving 2 M N K FLOPs. At minimum it reads both inputs (MK and KN elements) and writes the output (MN elements) once. With 2-byte (FP16 or BF16) elements:

$$
I_{\text{GEMM}} = \frac{2MNK}{2\,(MK + NK + MN)} = \frac{MNK}{MK + NK + MN}
$$
*FLOPs 2MNK over bytes: 2 bytes times the MK + NK + MN elements of both inputs and the output; the 2s cancel. This is the best case: each element moved once. Real kernels move somewhat more, so real intensity is a little lower.*

For a square GEMM with M = N = K the top is $N^3$ and the bottom $3N^2$, so this is simply $N/3$. So on the H100 (ridge 295.4):

- 512 x 512 x 512: intensity 170.7, bound 3.35 x 170.7 = 571.7 TFLOP/s (memory side).
- 1024 x 1024 x 1024: 341.3, just past the ridge.
- 8192 x 8192 x 8192: 2,730.7, comfortably compute bound.
- 8192 x 128 x 8192: 124.1, which the guide calls memory limited even on a V100 (ridge 138.9). One thin dimension drags intensity down.

A large language model (LLM) writes text one token at a time. After the prompt is processed, each **decode** step runs the whole model on just the newest token: that token's activation vector (its d numbers at this layer) is multiplied by every weight matrix. The **batch size** is how many sequences the server advances together in one step. At batch 1 there is a single vector, so the GEMM becomes a GEMV, a matrix-vector product with M = 1.

**Predict:** During LLM decode, each new token multiplies its activation vector by every weight matrix. For a 4096 x 4096 BF16 layer at batch size 1, what is the intensity?

*Answer:* FLOPs: 2 x 4096 x 4096 = 33.6 M. Bytes: the 4096 x 4096 weight matrix is 33.6 MB, plus two tiny 8 KB vectors. Intensity is about **1 FLOP/byte**. NVIDIA's guide makes the same point: matrix-vector products (M = 1 or N = 1) have intensity less than 1 and are always memory limited. Its table lists a batch 1 linear layer at 1 FLOP/B.

Batching changes everything because the weights are read once and reused for every token in the batch. With batch size b and a square d x d layer, the math is $2bd^2$ FLOPs (b vectors, each times the d x d matrix). The bytes are $2d^2$ for the weights, plus $2bd$ for the inputs and $2bd$ for the outputs. Dividing and cancelling gives intensity $b\,d/(d + 2b)$. When b is much smaller than d the bottom is about d, so the intensity is roughly $b$. Drag the sliders to see where decode stops being memory bound.

**Animation: A d x d BF16 linear layer: attainable TFLOP/s vs batch**
1. H100 BF16, d = 4096. Batch 1 reaches at most 3.35 TFLOP/s; batch 64 reaches 207.9. The layer only becomes compute bound at about 345 tokens per step, where b d/(d + 2b) reaches the 295.4 ridge.
2. d = 8192 barely moves the crossover (about 318). For small batches, intensity is set by the batch, not the layer size: the weights dominate the bytes either way.
3. Hypothetical 5 TB/s part with the same math: batch 1 rises to 5.0 TFLOP/s and the crossover drops to about 219. For small batch decode, bandwidth is the spec that matters.

This explains a rule of thumb for single-stream generation. A model with 7 billion BF16 parameters holds 14 GB of weights (2 bytes each), and every decode step must read all of them. At 3.35 TB/s that takes at least 4.18 ms, so batch 1 decode is capped near 1 / 4.18 ms, about **239 tokens per second** on one H100, no matter how fast the Tensor Cores are. (Simplified: this ignores KV cache reads, the attention keys and values of earlier tokens that every step also rereads, which only add bytes; batching does not amortize them, because each sequence reads its own KV cache.)

**Animation: Roofline bound as percent of H100 BF16 peak**
1. Upper bounds from min(989.5, 3.35 x I), each as a share of 989.5 TFLOP/s. Only shapes past the 295.4 ridge can reach 100 percent; real kernels land below these bounds.

Elementwise and normalization kernels sit far left. NVIDIA's guide lists ReLU at 0.25 FLOP/byte (one operation per 2 bytes read and 2 written) and layer normalization (which subtracts each row's mean and divides by its standard deviation) at under 10, both memory limited. It classes softmax (which turns a row of scores into probabilities by exponentiating each one and dividing by their sum) as a reduction that is typically memory limited. A rough count of 5 operations per element (max, subtract, exp, sum, divide) over 4 bytes in and out gives about 1.25 FLOP/byte for a fused single pass. That is why these ops are fused into neighbors, merged into one kernel so the intermediate result stays in registers or shared memory instead of a round trip through DRAM: fusion removes bytes, which is the only lever left of the ridge.

> **warn:** Intensity is not fixed for a given operation. It depends on shape (thin GEMMs fall left), precision (FP8 halves the bytes per element and so doubles intensity), and how well the implementation reuses data. A naive GEMM that rereads its inputs from DRAM is memory bound even at 8192 cubed: each of its $N^3$ FMAs loads one element of A and one of B, so with nothing cached (lesson 4 showed caches recover part of this) it moves $2N^3$ elements of 2 bytes for $2N^3$ FLOPs, 0.5 FLOP/byte in FP16.

**Quiz:** A serving team raises decode batch size from 8 to 64 on a 4096-wide BF16 layer on an H100. Roughly what happens to the time per decode step for that layer?
A. It grows about 8x because there is 8x more math
B. It halves because Tensor Cores are used more efficiently
C. It grows about 64x because each token needs its own weight read
D. It stays nearly the same, because the step is still bound by reading the weights

*Answer:* D. It stays nearly the same, because the step is still bound by reading the weights. At batch 8 and 64 the layer is far left of the ridge (intensity about 8 and 62). Time is set by streaming 33.6 MB of weights, which is the same for both batches. Throughput rises almost 8x for free, which is why servers batch decode requests.

## Lesson 6: Lab: build a roofline for the machine in front of you

Drawing your own roofline is the standard way to learn the model, and it needs no NVIDIA GPU. You need three ingredients: a bandwidth roof from a STREAM-style Triad, a compute roof from a large matrix multiply, and a few kernels placed by their analytic FLOP and byte counts.

Every number in this lesson comes from one stated run on one ARM chip (18 CPU cores; a 20-core GPU; 48 GB of unified memory rated at 307 GB/s). Treat them as illustrative: your machine, and even a second run on the same chip, will differ.

STREAM's rules, from John McCalpin's reference page: each array must be at least 4 times the sum of all last-level caches used, or 1 million elements, whichever is larger. STREAM counts only the bytes the program asks for: Triad `a[i] = b[i] + q*c[i]` is 24 bytes and 2 FLOPs per iteration for doubles, and it reports the best of (typically) 10 trials.

The hardware may move more. Most cached systems perform a **write allocate**: when a store misses, the cache first loads the line it will overwrite. So the real traffic of Triad can exceed 24 bytes per iteration, and the STREAM figure counts only useful bytes.

```
// triad.c (excerpt): STREAM-style Triad on 1 or 2 pthreads
static void *worker(void *p) {
    arg_t *w = p;
    size_t lo = n * w->id / nthreads, hi = n * (w->id + 1) / nthreads;
    for (int r = 0; r < w->reps; r++) {
        barrier_wait(&bar);
        double t0 = now();                        // clock_gettime_nsec_np
        for (int k = 0; k < w->inner; k++) {      // small arrays: many passes
            for (size_t i = lo; i < hi; i++) a[i] = b[i] + s * c[i];   // s = 3.0
            __asm__ volatile("" ::: "memory");
        }
        barrier_wait(&bar);                       // wait for the slowest thread
        double t = (now() - t0) / w->inner;
        if (r > 0 && t < w->best) w->best = t;    // drop the cold first pass
    }
    return NULL;
}
// GB/s = 24.0 * n / best / 1e9, for 16 KiB to 128 MiB per array
// clang -O3 -mcpu=native triad.c -o triad && ./triad 1 && ./triad 2
```
*Run on the CPU with one thread and with two. Arrays of doubles, 12 timed repeats per size, best kept. The 128 MiB case uses three 128 MiB arrays, far above the 16 MB L2 of the fast-core cluster.*

**Animation: CPU Triad bandwidth vs array size (measured)**
1. One thread: about 271 to 275 GB/s while the three arrays sit in the core's nearest caches, then about 124 to 131 GB/s from 256 KiB to 128 MiB per array. From L2 and from DRAM alike, one core pulls only about 124 to 131 GB/s.
2. Two threads: about 516 to 557 GB/s in the smallest sizes, a staircase through the caches, and 205.6 GB/s at 128 MiB. 32 and 64 MiB (159.8) were lower in every run; a recheck at 256 and 512 MiB gave 203 to 206. We did not investigate the dip.

That size sweep is a hierarchical roofline in miniature: each plateau is the slope of one level, the idea lesson 7 develops with Nsight Compute. It also shows why one thread does not measure the machine. The cause is Little's law, recalled in lesson 1: bandwidth is limited by how many cache misses one core can keep in flight (the prefetching and bandwidth course covers this on CPUs). For a DRAM roof, use arrays far beyond the last-level cache and as many cores as your kernels will use. Our lab used 2 threads to stay light, so our 205.6 GB/s is a two-core roof, not the chip's.

For the compute roof, time a large float32 matrix multiply in NumPy and count $2N^3$ FLOPs. This measures what a tuned BLAS library achieves on the cores you give it, an **achievable** roof rather than the hardware peak. Then place three simple operations by analytic counts, float32 throughout:

- Elementwise add `z = x + y`: 1 FLOP per 12 bytes (two reads, one write), intensity 0.083.
- Row sum of a 4096 x 8192 matrix: about 1 FLOP per 4 bytes read, intensity 0.25.
- GEMV, the same matrix times a vector: 2 FLOPs per 4-byte matrix element, intensity 0.5.

```
import time, numpy as np            # OPENBLAS_NUM_THREADS=2 OMP_NUM_THREADS=2
def best(f, reps=7):
    f(); ts = []
    for _ in range(reps):
        t0 = time.perf_counter(); f(); ts.append(time.perf_counter() - t0)
    return min(ts)
N = 2048
A = np.random.rand(N, N).astype(np.float32); B = np.random.rand(N, N).astype(np.float32)
with np.errstate(all="ignore"):      # this OpenBLAS build raised FP warnings here
    t = best(lambda: A @ B)
    err = np.abs(A @ B - A.astype(np.float64) @ B.astype(np.float64)).max()
print(f"max abs error vs float64: {err:.1e}")
print(f"matmul {N}: {t*1e3:.2f} ms, {2*N**3/t/1e9:.1f} GFLOP/s")
n = 1 << 25                           # 32 Mi floats, 128 MiB per array
x = np.ones(n, np.float32); y = np.ones(n, np.float32); z = np.empty(n, np.float32)
t = best(lambda: np.add(x, y, out=z)); print(f"add: {n/t/1e9:.2f} GFLOP/s, {12*n/t/1e9:.1f} GB/s")
M = x.reshape(4096, 8192); v = np.ones(8192, np.float32)
t = best(lambda: M.sum(axis=1)); print(f"row sum: {n/t/1e9:.2f} GFLOP/s, {4*n/t/1e9:.1f} GB/s")
t = best(lambda: M @ v); print(f"gemv: {2*n/t/1e9:.2f} GFLOP/s, {4*n/t/1e9:.1f} GB/s")
```
*Our run (NumPy 2.5.4 with OpenBLAS 0.3.34, 2 threads): max abs error 1.6e-03; matmul 2048: 26.76 ms, 642.1 GFLOP/s; add: 10.26 GFLOP/s, 123.1 GB/s; row sum: 10.14 GFLOP/s, 40.6 GB/s; gemv: 52.22 GFLOP/s, 104.4 GB/s.*

**Predict:** The row sum has 3 times the intensity of the elementwise add (0.25 vs 0.083 FLOP/byte), and both read 128 MiB arrays. On a memory-bound roof, will the row sum reach about 3 times the add's GFLOP/s?

*Answer:* No. Both ran at about **10.2 GFLOP/s**. NumPy runs elementwise ops and sum on one thread (the 2-thread setting only reaches BLAS calls such as matmul and GEMV), so compare with one core. The add moved 123.1 GB/s, right on the one-thread Triad roof of 123.9 GB/s (99 percent of its bound). The row sum moved only 40.6 GB/s, 33 percent of that bound, so something other than DRAM bandwidth limits it. The roofline does not say what; it says where to look: the reduction's instruction stream, not the memory system.

**Animation: CPU roofline on 2 threads (measured)**
1. Roofs: 205.6 GB/s (two-thread Triad) and 642.1 GFLOP/s (matmul on the matrix unit), ridge 3.1. The add and row sum run on one thread: the add sits on that slope, the row sum at 33 percent of it. GEMV reaches 51 percent of its two-thread bound.
2. The matmul at its ideal intensity (each matrix moved once, 341 FLOP/byte) sits on the flat roof by construction: it defined that roof. That roof is the chip's matrix unit (SME, the Scalable Matrix Extension, shared by a cluster of cores), which OpenBLAS uses for large float32 matmuls, not two cores' vector units; vector code sits far lower, which is lesson 4's point: each execution unit is its own roof. A CPU ridge near 3 means far more kernels are compute bound here than on a GPU, whose ridge was about 31.
3. Drag the bandwidth to the rated 307 GB/s: the slope rises, but no two-core kernel will reach it, since one core tops out near 124 GB/s. Build the roof from the resources your code actually uses.

GPU track on the same chip. Our Metal Triad uses float4 loads and a grid-stride loop, encodes many dispatches into one command buffer per timing, and reads the command buffer's GPU start and end times. Tiny arrays show a third effect besides caches and DRAM: at 64 KiB per array each dispatch took about 5 us in the run shown (about 1.1 us in some of our reruns, so this fixed cost varies), however little it moves, so per-dispatch overhead, not bandwidth, sets the rate.

The ERT sweep from lesson 4 gives the flat roof, 8.26 TFLOP/s, and a ridge near 31 FLOP/byte, ten times the CPU's ridge.

**Animation: GPU Triad bandwidth vs array size (measured)**
1. One run. Up to 256 KiB per array a fixed cost per dispatch dominates (about 5 us here, 1.1 us in some reruns). 1 to 8 MiB per array gave 490 to 545 GB/s (up to 1,053 at 1 MiB in reruns). From 16 MiB it falls to DRAM: 270.9 GB/s at 128 MiB, 88 percent of 307.

> **tip:** On an NVIDIA GPU (a hosted notebook works), run the same experiment with published tools, not run here. BabelStream builds one binary per programming model: `cmake -Bbuild -H. -DMODEL=cuda` (plus `-DCMAKE_CUDA_COMPILER=` with the nvcc path and `-DCUDA_ARCH=`, such as sm_70), then `cmake --build build` and `./build/cuda-stream`. ERT, from its Bitbucket repository, sweeps the FMA-chain kernel and working-set sizes from a per-machine config file and plots the result.

```
# Plot your own roofline (matplotlib). Not run here: matplotlib was not installed for these runs.
import matplotlib.pyplot as plt, numpy as np
P, B = 642.1, 205.6                                # your measured roofs (GFLOP/s, GB/s)
I = np.logspace(-2, 3, 200)
plt.loglog(I, np.minimum(P, B * I), label="roofline")
for name, x, y in [("add", 0.0833, 10.26), ("row sum", 0.25, 10.14), ("GEMV", 0.5, 52.22)]:
    plt.scatter([x], [y]); plt.annotate(name, (x, y))
plt.xlabel("FLOP/byte"); plt.ylabel("GFLOP/s"); plt.legend(); plt.savefig("roofline.png")
```
*Log-log axes: the bandwidth slope becomes a straight line of slope 1, as in lesson 2.*

> **warn:** The traps this lab exposes:
> - **Arrays that fit in cache** give cache bandwidth. Size them at least 4x the last-level cache.
> - **One thread** measures a core, not the memory system.
> - **The first pass** includes page faults and cold caches. Drop it and keep the best of many.
> - **GB vs GiB**: STREAM and this course use $10^9$ bytes.
> - **Tiny GPU dispatches** measure launch overhead, not bandwidth.

**Quiz:** Your laptop's Triad gives 3x more GB/s at 4 MiB per array than at 512 MiB per array. Which number belongs on the DRAM slope of your roofline?
A. The 4 MiB result, because it is the best measurement
B. Their average, to balance the two
C. Neither: Triad cannot measure DRAM bandwidth
D. The 512 MiB result; the 4 MiB one is a cache roof for a hierarchical chart

*Answer:* D. The 512 MiB result; the 4 MiB one is a cache roof for a hierarchical chart. At 4 MiB per array the 12 MiB working set likely sits in the last-level cache, so the run measures cache bandwidth. STREAM's rule asks for arrays at least 4x the last-level cache precisely so the data must come from DRAM. Keep the 4 MiB number too: it is the slope for the cache level in a hierarchical roofline.

**Quiz:** On the 2-thread CPU roofline above (ridge 3.1 FLOP/byte), the NumPy GEMV runs at 52.2 GFLOP/s, 51 percent of its 102.8 GFLOP/s bound. Which change most likely speeds it up?
A. A faster matrix unit, since GEMV is a matrix operation
B. More cores or better memory-level parallelism to move bytes faster
C. Counting 2 FLOPs per element instead of 1
D. Nothing: half of the bound is the best any kernel can do

*Answer:* B. More cores or better memory-level parallelism to move bytes faster. At 0.5 FLOP/byte GEMV is far left of the 3.1 ridge, so only bandwidth matters: faster math, matrix unit included, changes nothing. It moved 104.4 GB/s against a 205.6 GB/s two-thread roof, so more cores (more misses in flight) or a better access pattern can raise it. Reaching a high share of the bound is possible, not guaranteed.

## Lesson 7: Ceilings, hierarchical rooflines and Nsight Compute

The roof is a bound you cannot cross. The paper adds **ceilings** below it: lower lines you cannot break through without a specific optimization. For their two-socket Opteron X2 server the compute ceilings were 8.8 GFLOP/s with an unbalanced multiply and add mix and 2.2 GFLOP/s without ILP or SIMD as well. Memory ceilings were 11 GB/s without software prefetching, 4.8 GB/s without memory affinity as well, and 2.7 GB/s relying on unit-stride hardware prefetch alone, with none of the other optimizations.

Each ceiling is named after an optimization the paper describes. **Balancing the floating-point mix** means issuing equal numbers of additions and multiplications at once, which the Opteron's peak required; on today's chips with fused multiply-add, the equivalent ceiling is code that cannot use it, at half the peak. **ILP** (instruction level parallelism) means giving the core independent instructions it can overlap, for example by unrolling loops. **SIMD** (single instruction, multiple data) instructions on those x86 chips operate on pairs of adjacent operands at once; today's vector units handle 4 to 16 lanes, and GPUs run 32-thread warps in lockstep.

On the memory side, **unit stride** access walks consecutive addresses, which engages the hardware prefetcher. **Software prefetching** issues loads early so many memory operations are in flight. **Memory affinity** places data in the DRAM attached to the chip whose threads use it, so accesses rarely cross the link to the other socket.

The gap between one ceiling and the next is the reward for that optimization, and a kernel's intensity tells you which ceilings to look at. On a GPU the analogous ceilings are things like FP32 cores versus Tensor Cores (two flat roofs at very different heights) and coalesced versus strided loads (two slopes).

The classic roofline counts only DRAM bytes. A **hierarchical roofline** draws one sloped roof per memory level (L1, L2, HBM) and plots one point per level for the same kernel, each with its own intensity: FLOPs divided by the bytes moved at that level. Charlene Yang's work at NERSC (the National Energy Research Scientific Computing Center at Lawrence Berkeley National Laboratory) describes it as the extension of roofline to the whole memory hierarchy, used to understand cache reuse and data locality.

**Animation: Hierarchical roofline for a 100 GFLOP kernel (V100 Tensor Core)**
1. Simplified model with round V100 figures (125 TFLOP/s, about 900 GB/s HBM, and about 3.1 TB/s L2, near the 3.0 TB/s that ERT measured). 5 GB of L2 traffic gives L2 intensity 20, bound 62 TFLOP/s; HBM intensity 200 is past its ridge. L2 is the limiter.
2. A streaming kernel: L2 and HBM traffic are both 2 GB, so both points sit at 50. HBM bounds it at 45 TFLOP/s. Points close together mean data is not reused in cache.
3. Back to the first kernel, now with better shared memory tiling: L2 traffic falls to 2.5 GB, L2 intensity rises to 40 and its bound to 124 TFLOP/s, right under the 125 peak. Same FLOPs, same HBM bytes.

> **key:** Read the gaps. In the NERSC study of DeepCAM (a deep learning model that finds extreme weather patterns in climate images), a kernel whose L1, L2 and HBM points sit close together shows a streaming pattern with poor cache locality; a large gap between the L2 and HBM points shows that L2 misses were rare. The binding level is the one whose roof is lowest at that level's own intensity.

Nsight Compute (NVIDIA's kernel profiler, run from the command line as `ncu`) draws these charts for you. Its Profiling Guide describes the parts: a log scale FLOP/s axis, a log scale arithmetic intensity axis, a **memory bandwidth boundary** (the slope), a **peak performance boundary** (the flat part), the **ridge point** where they meet, and an **achieved value** for the profiled kernel. The distance from the achieved point up to the roof is the room for improvement. Hierarchical variants exist for double, single and half precision and for Tensor Cores.

```
# Overview roofline for every kernel in the app
ncu --section SpeedOfLight_RooflineChart -o report ./app

# Hierarchical (L1, L2, DRAM) roofline for Tensor Core kernels
ncu --section SpeedOfLight_HierarchicalTensorRooflineChart -o report ./app

# Everything, including all roofline sections
ncu --set full -o report ./app
```
*Section identifiers from the Nsight Compute Profiling Guide. Open the .ncu-rep report in the Nsight Compute UI to see the charts.*

> **tip:** FLOPs are not the only useful unit of work. Ding and Williams proposed an **Instruction Roofline** for NVIDIA GPUs, for kernels that do more integer than floating-point work. It counts instructions and memory transactions at every level of the hierarchy, and their abstract lists what it exposes: instruction throughput, strided access patterns, bank conflicts and thread predication.

Know what a roofline cannot tell you. NVIDIA's matrix guide calls the intensity comparison a simplified rule of thumb that ignores non-math instructions and the on-chip hierarchy. It also ignores latency limits (too little parallelism), tile and wave quantization, and launch overhead for tiny kernels. A GEMM is split into output tiles, one per thread block. **Tile quantization**: when a matrix dimension is not a multiple of the tile size, the edge tiles do wasted work. **Wave quantization**: in the guide's simplified picture the tiles run in waves of one per SM, so a partly full last wave still takes a full wave's time. In its A100 example (108 SMs), a 9-tile tail wave after a full 108-tile wave takes nearly as long as the full wave. A kernel far below the roof is a prompt to look for one of these, not proof that the roof is wrong.

**Animation: Wave quantization on an A100 (108 SMs), M = 2304, K = 4096**
1. 256x128 tiles, one per SM per wave (the guide's model). N=1536 makes 9 x 12 = 108 tiles, one full wave. N=1544 adds a 13th tile column: 117 tiles, so a 9-tile tail wave runs on 9 of 108 SMs and average use drops to 54.2 percent.
2. Simplified: the same shapes with 128x128 tiles, still one tile per SM per wave. 117 tiles become 234 (3 waves, 72.2 percent) and 225 become 450 (5 waves, 83.3 percent). Smaller tiles shrink the tail, but each tile reuses less data.

**Quiz:** Same A100 model (108 SMs, one tile per SM per wave). M = 2304, N = 1664, K = 4096. Which tile shape keeps the most SMs busy on average?
A. 256x128: 9 x 13 = 117 tiles in 2 waves
B. 128x256: 18 x 7 = 126 tiles in 2 waves
C. 128x128: 18 x 13 = 234 tiles in 3 waves
D. All three are equal, because the FLOP count does not change

*Answer:* C. 128x128: 18 x 13 = 234 tiles in 3 waves. Average use is tiles / (waves x 108): 117/216 = 54.2 percent, 126/216 = 58.3 percent, 234/324 = 72.2 percent. Smaller tiles leave a smaller tail, but the guide notes larger tiles reuse more data per load, so the 128x128 choice is not automatically faster. Libraries pick per shape with heuristics or by timing candidates.

Choosing a tile is a search over this tradeoff. The CUTLASS and CuTe course shows how tile shapes map onto the hardware, and the kernel autotuning course covers how libraries search for the best configuration per problem shape.

**Quiz:** Nsight Compute shows a kernel's L1, L2 and DRAM points almost on top of each other, sitting on the DRAM slope. What is the best next step?
A. Switch to Tensor Cores to raise the flat roof
B. Restructure for reuse (tiling, fusion) so fewer bytes reach DRAM
C. Nothing: being on the DRAM roof means it is already optimal
D. Raise the clock frequency to move the ridge point left

*Answer:* B. Restructure for reuse (tiling, fusion) so fewer bytes reach DRAM. Overlapping points mean almost every byte touched in L1 also came from DRAM: no reuse. The kernel is on the DRAM roof at its current intensity, so the way up is to raise intensity by reusing data in shared memory or registers, or by fusing with neighbors. A higher flat roof does nothing for a memory bound kernel.

**Quiz:** A kernel at intensity 400 FLOP/byte on the H100 reaches only 150 TFLOP/s in BF16. Which explanation fits the roofline picture?
A. It is compute side but far below the flat roof, so suspect too little parallelism, quantization or a non-Tensor Core path
B. It is memory bound, because 150 is less than 3.35 x 400
C. The measurement must be wrong, since kernels right of the ridge always reach peak
D. Its intensity must actually be below 1

*Answer:* A. It is compute side but far below the flat roof, so suspect too little parallelism, quantization or a non-Tensor Core path. 400 is right of the 295.4 ridge, so the bound is the 989.5 TFLOP/s flat roof. Being at 15 percent of it points at in-core issues: not enough tiles to fill the SMs, wave quantization, or math running on regular cores instead of Tensor Cores. Right of the ridge, reaching peak is possible, not guaranteed.

## Sources

- [Williams, Waterman, Patterson: Roofline (UCB/EECS-2008-134, CACM 2009)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.html)
- [NVIDIA: GPU Performance Background User's Guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html)
- [NVIDIA: Matrix Multiplication Background User's Guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html)
- [Nsight Compute Profiling Guide: Roofline Charts](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)
- [CUDA C++ Best Practices Guide: bandwidth calculation](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [NVIDIA H100 Tensor Core GPU specifications](https://www.nvidia.com/en-us/data-center/h100/)
- [NVIDIA Hopper Tuning Guide (HBM3, 50 MB L2)](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)
- [BabelStream (UoB-HPC)](https://github.com/UoB-HPC/BabelStream)
- [NVBandwidth](https://github.com/NVIDIA/nvbandwidth)
- [Yang: Hierarchical Roofline Analysis, How to Collect Data (arXiv)](https://arxiv.org/abs/2009.02449)
- [Yang et al.: Hierarchical Roofline Performance Analysis for Deep Learning Applications (arXiv)](https://arxiv.org/abs/2009.05257)
- [CUDA samples changelog (bandwidthTest removal)](https://github.com/NVIDIA/cuda-samples/blob/master/CHANGELOG.md)
- [Empirical Roofline Toolkit (ERT), Lawrence Berkeley National Laboratory](https://bitbucket.org/berkeleylab/cs-roofline-toolkit)
- [McCalpin: STREAM benchmark reference information](https://www.cs.virginia.edu/stream/ref.html)
- [NERSC: Roofline Performance Model documentation](https://docs.nersc.gov/tools/performance/roofline/)
- [Nsight Compute CLI (cache and clock control)](https://docs.nvidia.com/nsight-compute/NsightComputeCli/index.html)
- [Nsight Compute 2024.1 CLI: nvprof metric transition table](https://docs.nvidia.com/nsight-compute/2024.1/NsightComputeCli/index.html)
- [Ding and Williams: An Instruction Roofline Model for GPUs (PMBS19)](https://www.dcs.warwick.ac.uk/pmbs/pmbs19/PMBS19/abstracts/paper2.html)
