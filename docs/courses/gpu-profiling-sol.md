# GPU profiling and speed-of-light analysis with Nsight

Timeline first in Nsight Systems, then Nsight Compute: read Speed Of Light, the memory, compute and stall breakdowns and occupancy, rank kernels by the time they can return, and verify against a baseline.

GPU and accelerators · Core · 9 lessons · about 135 minutes · https://devdump.katkode.com/courses/gpu-profiling-sol

Prerequisites: [GPU memory hierarchy and coalescing](https://devdump.katkode.com/courses/gpu-memory-hierarchy-coalescing.md), [Roofline model and GPU bandwidth measurement](https://devdump.katkode.com/courses/roofline-model.md)

## What you will learn

- Explain why a timeline pass in Nsight Systems comes before any per-kernel counter collection
- Classify a kernel as memory bound, compute bound or latency bound from its Speed Of Light rows
- Read the memory and compute workload sections: sectors per request, hit rates, DRAM bytes against useful bytes, and pipe usage
- Explain the main warp stall reasons and use the source view to find the line that causes them
- Compute occupancy from block size, registers per thread and shared memory, and say which resource limits it
- Compute the SOL gap of each kernel and rank candidates by gap times time share, including when to skip a large gap
- Label framework code with NVTX or torch.profiler, filter ncu to one range, and compare reports against a baseline
- Explain how clock locking, cache flushing, replay and serialization change the numbers the profiler reports

## Lesson 1: Timeline first: where the 14.52 ms actually goes

You have a CUDA application that runs one inference step in 14.52 ms and you want it faster. CUDA is NVIDIA's platform for programming its GPUs (the name began as Compute Unified Device Architecture), and a kernel is a function the GPU runs across many threads at once. The longest kernel in the step is a 4096x4096 FP32 GEMM that takes 2.50 ms, and it is already running at 82 percent of the peak FP32 rate of the GPU. Spending a week on it can return at most a few percent of the step.

The roofline model, from the prerequisite course, already tells you the ceiling for one kernel: its time cannot go below the larger of its work divided by peak compute and its traffic divided by peak bandwidth. Profiling adds the two things roofline cannot give you: the measured position of a real kernel under that ceiling, and the time that is not inside any kernel at all.

NVIDIA ships two separate tools for these two questions, and the Compute Triage Guide in the Nsight Compute documentation (the triage guide from here on) is explicit about the order: use Nsight Systems first if kernel priority is unclear, then use Nsight Compute.

- **Nsight Systems** traces the whole process on a timeline: CPU threads, CUDA API calls, kernels, memory copies, synchronization. It answers *which* GPU work matters and how much time is not GPU work.
- **Nsight Compute** profiles one kernel launch at a time with hardware counters. Hardware counters are registers built into the chip that count events while the kernel runs: cycles, instructions issued, bytes moved through each cache. It answers *why* a chosen kernel is as slow as it is.

Doing it the other way round is the classic beginner mistake: you collect beautiful counters for a kernel that holds 4 percent of the wall time.

**Animation: The two-level loop**
1. Level one. Trace the whole process and look at the timeline before you look at any counter.
2. Two outputs. Everything that is not GPU work (left column of the timeline) is fixed at this level, not with counters. What is left gets ranked by time share.
3. Level two. Only the kernels at the top of that ranking are worth a counter run, one kernel at a time.
4. Then close the loop: make one change, re-measure the kernel duration, and re-run the timeline because the bottleneck often moves somewhere else.

What the Nsight Systems timeline shows, per the user guide: a CUDA API row inside each CPU thread holding the `cuda*` calls (the CUDA runtime API) and `cu*` calls (the lower-level driver API) that thread made, and, near the bottom, a GPU node containing each CUDA context and its streams. A context is the per-device state a process holds: its allocations, streams and loaded kernels. A stream is an in-order queue of GPU work: work in one stream runs one item after another, while work in different streams may overlap. Kernel launches are drawn in blue and memory transfers in red. Ranges from the NVIDIA Tools Extension (NVTX) that you add in your own code are drawn on the CPU threads and projected onto the GPU rows, which is how you label a phase like "attention" or "optimizer step".

The figure below is one iteration of our example application on an H100 SXM5. Three lanes: the CPU thread that drives the GPU, the copy engine, and the SMs.

The copy engine is dedicated data-movement hardware, separate from the SMs, that copies between host memory (the CPU side, called the host) and GPU memory (the device). A plain `cudaMemcpy` blocks the calling CPU thread until the copy is done or staged; `cudaMemcpyAsync` only queues the copy on a stream and returns.

The copy engine can read host memory directly only if it is **pinned**, also called page-locked: the operating system promises not to move those pages or swap them out. From ordinary pageable memory the driver first copies the data into a pinned staging buffer while the host waits, so the async call no longer overlaps with host work.

**Animation: One iteration, as traced**
1. The traced iteration: 14.52 ms of wall time. Host prep, a blocking cudaMemcpy, seven kernels back to back, a copy back, host post-processing.
2. Now mark the SM lane where it is empty: 4.50 ms before the first kernel and 4.10 ms after the last one. The SMs run kernels for 5.92 of 14.52 ms, which is 40.8 percent of the iteration.
3. The copies are the other exposed cost: 3.50 ms of transfer that nothing overlaps, and the host sits blocked inside cudaMemcpy for all 2.40 ms of the upload.
4. Fixed at the timeline level: pinned buffers, cudaMemcpyAsync on a copy stream, host work for the next batch started early. The iteration is now 6.02 ms, a 2.41x speedup, and not one line of kernel code changed.

$$
U_{\text{GPU}} = \frac{\text{time with any GPU operation}}{\text{wall time}} \qquad U_{\text{SM}} = \frac{\text{time running kernels}}{\text{wall time}}
$$
*Two different utilizations. The first counts copies as GPU work, the second does not.*

For this iteration: GPU busy time is 2.40 + 5.92 + 1.10 = 9.42 ms, so $U_{\text{GPU}} = 9.42/14.52 = 0.649$ and $U_{\text{SM}} = 5.92/14.52 = 0.408$. The gaps where the GPU does nothing at all total 5.10 ms, and the exposed copies another 3.50 ms.

So before you open a single counter you already know the budget: 8.60 of 14.52 ms, 59 percent of the iteration, is not kernel execution.

**Predict:** You get to do exactly one of these: (a) make both GEMMs twice as fast, or (b) pin the host buffers, make the copies async, and overlap host work with the GPU. Which one saves more wall time, and by how much?

*Answer:* **(b), by a lot.**

(a) The two GEMMs are 5.00 ms of the 14.52 ms iteration. Halving them saves 2.50 ms: 14.52 goes to 12.02 ms, a 1.21x speedup. And 2x on a kernel already at 82 percent of peak FP32 is not physically available anyway.

(b) With the copies overlapped and the host off the critical path, the iteration becomes about max(host 5.00, kernels 5.92, copies 3.50) + 0.10 launch latency = 6.02 ms, a 2.41x speedup. Same kernels, same code inside them.

> **warn:** The GPU utilization that Nsight Systems reports is **time** utilization, not resource utilization. Its own guide says so: a single running memcpy counts as the same amount of utilization as a huge kernel that takes over all the cores, and concurrent operations in the same chunk can add up to more than 100 percent. A 100 percent busy GPU can still be doing almost nothing useful.

Nsight Systems can also find the standard timeline mistakes for you. `nsys analyze` runs expert-system rules over the exported SQLite database; the shipped rules are:

- **GPU Starvation**: GPU idle for longer than 500 ms (threshold adjustable). It deliberately excludes the gap before the first and after the last GPU operation, and profiling overhead inside a gap.
- **GPU Low Utilization**: splits the active range into chunks and reports the ones below a threshold.
- **Synchronous Memcpy** and **Synchronous Memset**: transfers that block the host; the advice is the `*Async` variants.
- **Asynchronous memcpy with pageable memory**: an async copy that silently becomes synchronous because the memory was not pinned. This is exactly our 2.40 ms upload.
- **Synchronization APIs**: calls that block the host until all issued CUDA work completes.

```
# level one: trace the process, then summarize and run the rules
nsys profile --trace=cuda,nvtx,osrt -o step --force-overwrite true ./app

# where does GPU time go? (these two are in the default stats set)
nsys stats --report cuda_gpu_kern_sum --report cuda_gpu_mem_time_sum step.nsys-rep

# launch call vs queue wait vs kernel execution, per launch
nsys stats --report cuda_kern_exec_trace step.nsys-rep

# the shipped expert rules
nsys analyze --rule gpu_gaps,gpu_time_util,cuda_memcpy_sync,cuda_memcpy_async,cuda_api_sync step.nsys-rep
```
*Nsight Systems CLI. cuda_gpu_kern_sum gives the per-kernel time share that drives the whole ranking in lesson 6.*

One subtlety from the `cuda_kern_exec_trace` documentation that catches people out. The report splits each launch into API time on the CPU, queue time between the launch call and the start of execution, and kernel time on the GPU. Queue time looks like waste, but the guide warns that it is not: queue time means the GPU was busy with other work when the kernel was scheduled. If every launch starts immediately with no queue time, that may indicate an idle GPU with poor utilization. Eliminating queue time is not a goal.

The other common timeline finding is a **launch-bound** stream of tiny kernels. Every launch costs CPU time inside the CUDA API; when that cost is larger than the kernel itself, the GPU finishes each kernel before the CPU has submitted the next one.

An illustrative case: 200 kernels of 5 us each, with 8 us of CPU time inside each launch call (deliberately slow; overlapped launches usually cost a few microseconds). The SM row is busy for 1,000 of 1,605 us, 62 percent, with a 3 us hole before every kernel after the first, and every kernel starts with zero queue time, which is exactly the warning sign from the previous paragraph. `nsys stats --report cuda_api_sum` shows it directly: `cudaLaunchKernel` with 200 calls and 1.6 ms total, against 1.0 ms of kernels in `cuda_gpu_kern_sum`. (The report's Time column is a share of total API time, not of wall time.) The fixes are fewer launches: fuse the kernels (the Kernel fusion course, not a prerequisite here) or capture the sequence in a CUDA graph (the CPU and GPU co-scheduling course, also not a prerequisite, which measures real launch costs).

**Animation: A launch-bound stream of tiny kernels**
1. The first 10 of 200 launches (illustrative numbers). Each launch costs 8 us of CPU time; each kernel runs 5 us and starts the moment its launch completes.
2. Mark the SM row: idle for 3 us before every kernel. Over 200 kernels that is 1,000 us busy out of 1,605 us, and no kernel ever waits in a queue. The CPU is the bottleneck.
3. Simplified picture of the fix: submit the whole sequence once (a CUDA graph, or fewer fused kernels) and the kernels run back to back. Real graph replay keeps a small per-kernel cost.

> **key:** Remember the order. The timeline sets the denominator for everything else: a kernel that is 4 percent of the wall time can never give you more than 4 percent, however bad its counters look.

**Quiz:** The timeline of our iteration shows 5.10 ms of total GPU idle. Which part of it will the GPU Starvation rule report by default?
A. All 5.10 ms, split into the three gaps it found
B. Only the 0.10 ms launch gap, because the other two are at the edges of the iteration
C. None of it: the rule's default threshold is 500 ms of continuous idle, and the largest gap here is 3.00 ms
D. The 4.10 ms gap only, because trailing gaps are the ones the host can fix

*Answer:* C. None of it: the rule's default threshold is 500 ms of continuous idle, and the largest gap here is 3.00 ms. The rule identifies time ranges where a GPU is idle for longer than 500 ms (adjustable). Millisecond-scale gaps inside a single iteration are far below that, so the rule stays silent and you still have to read the timeline yourself. GPU Low Utilization, which works on chunk percentages, is the rule that catches this shape of problem.

**Quiz:** A colleague reports: "Nsight Systems says the GPU is 97 percent utilized, so the GPU is the bottleneck and we need better kernels." What is the hole in that reasoning?
A. Nothing: 97 percent time utilization means the SMs are 97 percent busy
B. Utilization there is time based, so a long exposed memcpy or a tiny kernel occupying one SM counts as full utilization
C. Nsight Systems cannot measure GPU utilization at all, only CPU time
D. It is wrong only if the application uses more than one CUDA stream

*Answer:* B. Utilization there is time based, so a long exposed memcpy or a tiny kernel occupying one SM counts as full utilization. The rule's own notes say the utilization is time utilization, not resource utilization: a single running memcpy counts the same as a huge kernel, and concurrent operations can sum past 100 percent. 97 percent busy could be 97 percent copying, or one kernel with a 1-block grid. Per-kernel counters, not timeline utilization, tell you whether the hardware is actually being used.

## Lesson 2: Reading the Speed Of Light rows

Now level two. `ncu`, the Nsight Compute command line, collects hardware counters for one kernel launch and groups them into **sections**. Without options it collects the `basic` set; `--set full` collects everything, `--section <id>` picks one, `--metrics <name>` picks individual metrics, and the full set also draws the kernel on a roofline chart (section id `SpeedOfLight_RooflineChart`), the same picture as the roofline model.

The first section you read is **GPU Speed Of Light Throughput** (section id `SpeedOfLight`). Speed Of Light (SOL) is NVIDIA's name for the theoretical peak rate of a hardware unit, borrowed from physics, where the speed of light is the limit nothing can beat; a SOL percentage says how close the kernel got to that limit. Its own description: a high-level overview of the throughput for compute and memory resources of the GPU, where for each unit the throughput reports the achieved percentage of utilization with respect to the theoretical maximum, with breakdowns showing the throughput of each individual sub-metric so you can identify the highest contributor.

Two numbers carry the section:

- **Compute (SM) Throughput**, from `sm__throughput.avg.pct_of_peak_sustained_elapsed`
- **Memory Throughput**, from `gpu__compute_memory_throughput.avg.pct_of_peak_sustained_elapsed`

Both are percentages of a peak sustained rate (the most work a unit can complete per cycle, kept up cycle after cycle), averaged over unit instances: the chip has many copies of each unit, such as its 132 SMs, and the row is their mean. `elapsed` normalizes by all cycles in the kernel; the `active` variant normalizes only by cycles when the unit was doing something, so `active` is never lower than `elapsed`.

The critical detail about how they are built, from the metrics guide: **a throughput metric returns the maximum percentage value of its constituent counters.** Memory Throughput is a max over the L1, L2 and DRAM subsystems, not a sum and not an average. That is why the section ships with a breakdown, and why a single number can never be your diagnosis.

$$
\mathrm{SOL}_{\text{mem}} = \frac{\text{achieved bytes per second}}{\text{peak bytes per second}} \qquad \mathrm{SOL}_{\text{comp}} = \frac{\text{achieved FLOP per second}}{\text{peak FLOP per second}}
$$
*SOL for memory is achieved bytes per second divided by peak bytes per second; SOL for compute is achieved FLOP per second divided by peak FLOP per second. Nsight computes these from counters; below we reconstruct them by hand so the row stops being magic.*

Take the four distinct kernels from the iteration, all on 4096x4096 FP32 tensors, on an H100 SXM5 (peak HBM3 bandwidth 3,350 GB/s, peak FP32 67 TFLOP/s). For each one we know the work and the DRAM traffic analytically, so we can compute the two ratios from the measured duration alone.

- `sgemm_4096` (sgemm is the BLAS name for a single precision, that is FP32, GEMM): $2 \cdot 4096^3 = 137.44$ GFLOP, 3 matrices of 4 bytes = 201.33 MB
- `layernorm_fwd` (layer normalization: shift and scale each row to zero mean and unit variance): read and write the tensor = 134.22 MB, about 10 FLOP per element
- `softmax_rows` (turn each row into probabilities: exponentiate, then divide by the row sum): two read passes and one write = 201.33 MB, about 6 FLOP per element
- `bias_add_relu` (add a bias, then ReLU, which sets negatives to zero): read and write = 134.22 MB, 2 FLOP per element

```
PEAK_BW, PEAK_FP32 = 3350e9, 67e12          # H100 SXM5
N = 4096; elems = N * N

# name, FLOP, DRAM bytes, measured duration (s)
k = [('sgemm_4096',    2*N**3,   3*elems*4, 2498.89e-6),
     ('layernorm_fwd', 10*elems, 2*elems*4,   51.62e-6),
     ('softmax_rows',  6*elems,  3*elems*4,  183.02e-6),
     ('bias_add_relu', 2*elems,  2*elems*4,  319.57e-6)]

for name, flop, byt, t in k:
    print(f'{name:14s} {byt/t/1e9:7.1f} GB/s = {byt/t/PEAK_BW*100:5.2f}% of DRAM peak | '
          f'{flop/t/1e12:6.2f} TFLOP/s = {flop/t/PEAK_FP32*100:5.2f}% of FP32 peak')

# sgemm_4096      80.6 GB/s =  2.40% of DRAM peak |  55.00 TFLOP/s = 82.09% of FP32 peak
# layernorm_fwd 2600.1 GB/s = 77.62% of DRAM peak |   3.25 TFLOP/s =  4.85% of FP32 peak
# softmax_rows  1100.0 GB/s = 32.84% of DRAM peak |   0.55 TFLOP/s =  0.82% of FP32 peak
# bias_add_relu  420.0 GB/s = 12.54% of DRAM peak |   0.10 TFLOP/s =  0.16% of FP32 peak
```
*Achieved rate divided by peak rate. These are the same ratios the Speed Of Light section reports, reconstructed from bytes, FLOP and duration.*

**Animation: Percent of peak, four kernels**
1. Compute: achieved FP32 rate as a percent of 67 TFLOP/s. Only the GEMM is anywhere near the math pipes.
2. DRAM: achieved bytes per second as a percent of 3,350 GB/s. The ordering inverts, and layernorm is close to the bus limit.
3. The limiter of each kernel is the larger of its two rows. Two kernels are near a ceiling, two are nowhere near anything.

Before the next question you need the scheduler's words. Each SM is split into four partitions, each with a warp scheduler that, every cycle, can **issue** (send to execution) one instruction from one warp whose inputs are ready. That per-cycle chance is an **issue slot**.

A warp that is not ready is **stalled**, and Nsight Compute records the **stall reason**, such as waiting for a memory load. Issued instructions go to **pipelines**, the execution units for one kind of work: FP32 math, tensor cores, loads and stores.

**Predict:** bias_add_relu reports 12.5 percent memory and 0.16 percent compute, and its achieved occupancy (resident warps as a share of the most the SM can hold, lesson 4) is a healthy 75 percent. Is it memory bound, compute bound, or something else? What would you change first?

*Answer:* **Neither: it is latency bound.** Both throughput rows are low, so no unit is near its ceiling; the warps are resident but not getting work issued or are waiting on memory.

The Nsight Compute triage guide routes exactly this case: both low means go to "what prevents instructions from issuing?", and high occupancy with low pipeline utilization means warps are present but not issuing. Adding more warps will not help. What helps is more work in flight per warp: unroll so each thread handles several elements, use vectorized 16-byte loads (one instruction fetches four floats), issue loads early and consume them late. Raising occupancy is only the other half of the same lever.

The triage guide gives the classification rule with explicit thresholds: below about 60 percent is low (latency-risk regime), above about 80 percent is high (near-limit regime). Compare the two rows:

1. **Both low**: latency bound. Look at issue-slot utilization (`smsp__issue_active.avg.pct_of_peak_sustained_active`; below about 20 percent is severe issue starvation) and at stall reasons (lesson 5).
2. **Memory much higher than compute**: memory bound. Expand the memory breakdown to find which unit, then look at coalescing, sectors per request and bytes per sector (lesson 3).
3. **Compute much higher than memory**: compute bound. Find which pipeline saturates (lesson 3) and reduce instructions on it.
4. **Both high**: you are close to the hardware limits of this algorithm. Further gains need a different algorithm, not a better kernel.

**Animation: Classifying a kernel from two rows**
1. Four branches from two numbers, with the triage guide's thresholds: under about 60 percent is low, over about 80 percent is high.
2. sgemm_4096: 82 compute, 2 DRAM. Compute bound, and already in the near-limit band.
3. layernorm_fwd: 5 compute, 78 DRAM. Memory bound at 78 percent of the bus, which is close to what a well written elementwise kernel can reach.
4. softmax_rows at 33 and bias_add_relu at 13 both land in the both-low branch: latency bound, nothing saturated, and the two largest gaps in the whole profile.

> **warn:** The numbers above are the DRAM constituent, which we can compute by hand. Nsight's Memory Throughput row is the max over L1, L2 and DRAM, so a tiled GEMM that hammers L1 and shared memory can show a high Memory Throughput while its DRAM traffic stays tiny. The triage guide says it directly: a profile showing about 90 percent Memory Throughput can be misleading, so expand the breakdown to see whether DRAM, L2, L1 or the load-store pipeline is the actual limiter.

> **key:** Speed Of Light does not tell you what to fix. It tells you which of four investigations to open, and whether the kernel has any headroom at all.

**Quiz:** A kernel reports Compute (SM) Throughput 88 percent and Memory Throughput 85 percent. What does that combination most likely mean?
A. The measurement is broken, since a kernel cannot be both compute and memory bound
B. It is close to the hardware limits of this algorithm, so the next gain has to come from doing less work, not from a faster kernel
C. It is compute bound, because compute is the larger of the two
D. Occupancy must be 100 percent

*Answer:* B. It is close to the hardware limits of this algorithm, so the next gain has to come from doing less work, not from a faster kernel. Both rows high is the fourth branch: you are near architectural limits for the current algorithm. The triage guide's stop criteria apply, and it adds a caution: both can be high with inefficient compute and inefficient memory operations both contributing, so confirm that the resource you expected to be busy is the one near peak before declaring victory.

**Quiz:** Why does Nsight Compute define Memory Throughput as the maximum over its constituent counters instead of their sum?
A. Because summing could exceed 100 percent and look wrong
B. Because L1, L2 and DRAM counters are collected in different replay passes and cannot be added
C. Because a throughput is meant to say how close some unit got to its own peak, and the binding constraint is the unit nearest its own ceiling
D. Because DRAM always dominates the other memory units

*Answer:* C. Because a throughput is meant to say how close some unit got to its own peak, and the binding constraint is the unit nearest its own ceiling. The metrics guide defines a throughput as how close a portion of the GPU came to peak rate, and says throughput metrics return the maximum percentage of their constituents, chosen to represent the parts of the pipeline that govern peak performance. The slowest relative unit is what limits you, so the max is the meaningful aggregate; the breakdown then names which unit it was.

## Lesson 3: Inside the breakdown: memory and compute workload analysis

Lesson 2 sends a memory-bound kernel to "expand the breakdown". Here is what is inside it. Start tiny: one warp of 32 threads, each loading one 4-byte float. That is 128 bytes, and the memory system moves data in **sectors** of 32 bytes (four per 128-byte cache line), so the best case is 4 sectors for that one load instruction. Why neighboring addresses share sectors is the memory-hierarchy course's topic; here you only read the count.

Nsight Compute reports it in **Memory Workload Analysis** (section id `MemoryWorkloadAnalysis`). Its description names three ways memory limits a kernel: fully using the hardware units (**Mem Busy**), exhausting the bandwidth between units (**Max Bandwidth**), or reaching the maximum rate of issuing memory instructions (**Mem Pipes Busy**).

The section has two views. The **Memory Chart** (`MemoryWorkloadAnalysis_Chart`) draws the kernel on the left, the logical memory spaces it uses (Global, Local, Shared) next to it, and the physical units behind them: the L1/TEX cache and shared memory (one physical array on each SM, split between the two), the L2 cache, and device memory. Links from the kernel carry instruction counts, links into physical units carry requests, and each link is colored by its percentage of peak. A unit often shares one data port between incoming and outgoing traffic, so ports get their own colored rectangles: a port can be saturated while every link through it looks moderate.

The **Memory Tables** (`MemoryWorkloadAnalysis_Tables`) hold the numbers behind the chart, one table per unit.

**Animation: The memory chart, simplified**
1. Simplified from the Profiling Guide's chart: logical spaces in the middle column, physical units on the right. Kernel links count instructions, links into units count requests, and color shows percent of peak.
2. NVIDIA's blog example after its fix: 65,536 global load requests needed 262,144 sectors, 4 per request, the ideal for 32 threads each loading 4 bytes.
3. Before the fix the same 65,536 requests needed 2,097,152 sectors, 32 per request: every thread touched its own sector, so L1 moved 8x the bytes the warps used.
4. softmax_rows in our scenario: DRAM bytes from the counters, 201 MB, exceed the 134 MB the algorithm needs by 1.5x. The extra is a second read pass that misses L2.
5. A tiled sgemm_4096 lives on the shared memory link while its DRAM link sits near 2.4 percent. This is the case where Memory Throughput can read high from on-chip traffic alone.

In the L1/TEX table, read **Sectors/Req** first. The Profiling Guide gives the optimum for warps with 32 active threads: 4 for 32-bit accesses, 8 for 64-bit, 16 for 128-bit; higher numbers mean uncoalesced access and extra traffic. The raw metrics are `l1tex__t_sectors_pipe_lsu_mem_global_op_ld.sum` over `l1tex__t_requests_pipe_lsu_mem_global_op_ld.sum` (`_op_st` for stores). Next to it are **Hit Rate**, the share of requested sectors that did not miss, and **Bytes**, which is sectors x 32 because a sector is the minimum access. The Profiling Guide's own example table: 2,097,152 global load sectors at a 12.5 percent miss rate send 262,144 sector misses to L2.

The **Shared Memory** table counts **wavefronts**, the serialized passes needed to serve one request. Bank conflicts are the wavefronts beyond the ideal count per request; the triage guide flags them above about 10 percent of shared wavefronts.

Then the number lesson 6 asks you to check: how many bytes did the kernel really move to and from DRAM? Read `dram__bytes_read.sum` and `dram__bytes_write.sum` (or `dram__sectors`, which the triage guide says to use directly; L2 misses are not the same count, because one miss can cause both a fill and a write-back). Compute the bytes the algorithm needs, divide both by the duration and compare. The triage guide calls a large gap **overfetch**, typically L2 thrashing that forces refetches from DRAM, and warns that a high raw DRAM throughput with low effective bandwidth is not real efficiency.

```
# 1) NVIDIA's blog sample (matrix_add_2D on a V100), global loads
req = 65_536
for name, sectors in [("before", 2_097_152), ("after", 262_144)]:
    print(f"{name:6s} {sectors / req:4.0f} sectors/req  {sectors * 32 / 1e6:5.1f} MB through L1")

# 2) our softmax_rows scenario on the H100
E, t = 4096 * 4096, 183.02e-6
useful, dram = 2 * E * 4, 3 * E * 4       # needed vs what the counters report
print(f"useful {useful / 1e6:.2f} MB  DRAM {dram / 1e6:.2f} MB  overfetch {dram / useful:.2f}x")
print(f"effective {useful / t / 1e9:.1f} GB/s  raw {dram / t / 1e9:.1f} GB/s")
print(f"row kept on chip, same raw rate: {useful / (dram / t) * 1e6:.2f} us")

# 3) sgemm_4096: FFMA work on the fma pipe (128 FP32 lanes per SM)
clock = 67e12 / (132 * 128 * 2)            # clock implied by the FP32 peak
cycles = 4096**3 / 32 / (132 * 4)          # warp FFMAs / (SMs x 4 per cycle)
print(f"clock {clock / 1e9:.2f} GHz  min {cycles / clock * 1e3:.2f} ms  "
      f"fma pipe {cycles / clock / 2498.89e-6:.1%} busy")
```
*Part 1 uses published counter values, parts 2 and 3 this course's scenario. Output: 32 and 4 sectors/req (67.1 and 8.4 MB through L1); overfetch 1.50x; effective 733.4 vs raw 1100.0 GB/s; 122.01 us on chip; clock 1.98 GHz, min 2.05 ms, fma pipe 82.1% busy.*

**Predict:** softmax_rows moves 201 MB through DRAM by the counters but needs only 134 MB. Each row is 4096 floats, 16 KB. Lesson 2 already blamed a second read pass: which tables would confirm it, and what is the fix?

*Answer:* **The second read pass.** The kernel reads a row to find its max and sum, then reads it again to normalize. In this scenario the second read misses L2, which the L2 table's hit rate and the DRAM read bytes would both show.

A 16 KB row fits in one SM's shared memory, so load it once, do every step on chip, write once: 134.22 MB, and at the same raw rate 122.01 us instead of 183.02 us. A one-pass running max and sum alone does not remove the normalize pass; keeping the row on chip does (the fused-softmax lesson of the Kernel fusion course, not a prerequisite). Caution: on a real GPU a 16 KB row reread at once often hits L2. Read the chart before assuming.

The compute side has a mirror image: **Compute Workload Analysis** (`ComputeWorkloadAnalysis`), the achieved instructions per clock (IPC) and the utilization of each **pipeline**, the execution unit for one class of instruction. The ones you meet most: `fma` (most FP32 arithmetic: FADD, FMUL, FFMA, also integer multiplies), `alu` (logic, bit manipulation, most integer work), `lsu` (loads, stores, atomics and shuffles sent to L1TEX), `xu` (sin, cos, reciprocal square root, conversions) and `tensor` (matrix multiply-accumulate instructions).

Per-pipe utilization is `sm__pipe_<name>_cycles_active.avg.pct_of_peak_sustained_elapsed` or `sm__inst_executed_pipe_<name>.avg.pct_of_peak_sustained_elapsed`. The triage guide calls above about 60 percent high pressure and above about 80 percent likely binding. Pipe names vary by architecture, so list them on your GPU with `ncu --query-metrics` first.

Apply it to `sgemm_4096`. Every FLOP is an FFMA on the `fma` pipe. An H100 SM has 128 FP32 cores, so it can finish 128 / 32 = 4 warp FFMA instructions per cycle, and the 67 TFLOP/s peak implies a clock of $67 \times 10^{12} / (132 \cdot 128 \cdot 2) = 1.98$ GHz. The GEMM needs $4096^3 / 32 = 2.15$ billion warp FFMAs: 4.07 million cycles on 132 SMs, 2.05 ms at that clock. It measured 2.50 ms, so the `fma` pipe is about 82 percent busy, the same as the Speed Of Light compute row, because for this kernel the FMA pipe *is* the compute row.

The triage advice for a hot pipe is fewer instructions on it, not more warps (the occupancy two-by-two that lesson 4 teaches). For an FP32 GEMM the big lever is a different pipe: tensor cores, whose roof is far higher (the roofline course), reached through cuBLAS (NVIDIA's tuned BLAS library) with reduced-precision TF32 math allowed. That last part is a numerics decision, not a profiling one.

> **warn:** A busy pipe is not the same as useful work. The `lsu` pipe also carries shuffles and barrier traffic. In NVIDIA's analysis-driven optimization walkthrough the LSU pipe was the most utilized because of a shared-memory sweep reduction, with shared memory the busiest unit in the memory chart at 49 percent of peak. Read the pipe chart and the memory chart together before deciding which instructions to remove.

```
# Not run: needs an NVIDIA GPU. Section ids from the Profiling Guide.
ncu --section MemoryWorkloadAnalysis --section MemoryWorkloadAnalysis_Chart \
    --section MemoryWorkloadAnalysis_Tables -k softmax_rows -c 1 ./app
ncu --section ComputeWorkloadAnalysis -k sgemm_4096 -c 1 ./app

# or just the counters this lesson used
ncu -k softmax_rows -c 1 --metrics \
dram__bytes_read.sum,dram__bytes_write.sum,\
l1tex__t_sectors_pipe_lsu_mem_global_op_ld.sum,\
l1tex__t_requests_pipe_lsu_mem_global_op_ld.sum ./app
```
*Not run (needs an NVIDIA GPU). --set full also collects all of these sections.*

> **key:** Speed Of Light names the unit; the workload sections name the mechanism. Memory: sectors per request (coalescing), hit rates (reuse), bank conflicts (shared memory), DRAM bytes against useful bytes (overfetch). Compute: which pipe is hot, and whether the instructions on it are needed at all.

**Quiz:** A kernel loads 8-byte doubles, one per thread, with 32 active threads per warp. The L1/TEX table shows 8 sectors per request for global loads. What does that say?
A. Uncoalesced: anything above 4 sectors per request wastes bandwidth
B. Bank conflicts in shared memory are doubling the count
C. The L1 hit rate must be 50 percent
D. Ideal: 32 threads x 8 bytes is 256 bytes, which is exactly 8 sectors

*Answer:* D. Ideal: 32 threads x 8 bytes is 256 bytes, which is exactly 8 sectors. The Profiling Guide lists the optimal ratios for 32 active threads by access size: 4 for 32-bit, 8 for 64-bit, 16 for 128-bit. 4 is only the ideal for 4-byte loads. Bank conflicts belong to the shared memory table, not to global loads.

**Quiz:** For one kernel, DRAM throughput reads 85 percent of peak, but analytically useful bytes divided by duration is only 30 percent of peak. What is the right conclusion?
A. Overfetch: the kernel moves almost 3x the bytes it needs, likely refetching after L2 misses, so cut traffic first
B. The kernel is at the bandwidth limit, so stop optimizing
C. The duration measurement must be wrong
D. Raise occupancy to get closer to 100 percent of peak

*Answer:* A. Overfetch: the kernel moves almost 3x the bytes it needs, likely refetching after L2 misses, so cut traffic first. 85 over 30 is about 2.8x more bytes moved than needed. The triage guide calls this overfetch, typically L2 thrashing forcing refetches, and says a high raw DRAM throughput with low effective bandwidth is not real efficiency. The kernel is near the bus limit only because it is wasting the bus.

## Lesson 4: Occupancy: what it buys and what caps it

A GPU hides latency by switching between resident warps. A warp is **resident** when it has been placed on an SM with its registers and shared memory already allocated, so the scheduler can switch to it in the next cycle at no cost. A load from DRAM takes hundreds of cycles; while one warp waits, the scheduler issues instructions from another ready warp, and the wait stays hidden as long as some warp is ready every cycle. The Nsight Compute Occupancy section defines **occupancy** as the ratio of the number of active warps per multiprocessor to the maximum number of possible active warps: the percentage of the hardware's ability to process warps that is actually in use.

It also states the rule that people get backwards: higher occupancy does not always result in higher performance, however low occupancy always reduces the ability to hide latencies, resulting in overall performance degradation.

$$
\text{occupancy} = \frac{\min(W_{\max},\; B_{\text{SM}} \cdot w)}{W_{\max}}, \qquad B_{\text{SM}} = \min\!\left(B_{\text{slots}},\; \left\lfloor \frac{T_{\max}}{\text{block}} \right\rfloor,\; \left\lfloor \frac{R_{\text{SM}}}{w \cdot r_w} \right\rfloor,\; \left\lfloor \frac{S_{\text{SM}}}{S_{\text{block}}} \right\rfloor \right)
$$
*Blocks per SM is the smallest of four caps, each rounded down: block slots, thread slots over threads per block, registers over registers per block (w warps times r_w each), and shared memory over shared memory per block. Occupancy is blocks times w, over the maximum warps per SM.*

Every term is a hardware limit you can look up. Compute capability is NVIDIA's version number for a GPU generation's feature set and limits; 9.0 is Hopper, the generation of the H100. For compute capability 9.0, from the CUDA compute capability tables and the Hopper tuning guide:

- $W_{\max} = 64$ warps per SM and $T_{\max} = 2048$ threads per SM
- $B_{\text{slots}} = 32$ resident blocks per SM
- $R_{\text{SM}} = 65{,}536$ 32-bit registers per SM (and at most 255 per thread)
- $S_{\text{SM}} = 228$ KB of shared memory per SM

Two allocation rules matter. Registers are allocated to a whole block at once, and register allocations are rounded up per warp (to the nearest 256 registers on compute capability 7.0, per the Best Practices Guide). Shared memory is likewise reserved per resident block, plus 1 KB that CUDA reserves for every block on the H100, so a 48 KB block really takes 49 KB. So the arithmetic is quantized, and a kernel can lose a quarter of its occupancy to one extra register.

```
R_SM, T_SM, W_SM, B_SLOTS, S_SM = 65536, 2048, 64, 32, 228*1024   # cc 9.0

def occupancy(block, regs, smem_kb=0):
    w  = block // 32
    rw = 256 * -(-regs * 32 // 256)            # registers per warp, rounded up
    caps = [B_SLOTS, T_SM // block, R_SM // (w * rw)]
    if smem_kb: caps.append(S_SM // ((smem_kb + 1) * 1024))   # +1 KB per block
    blocks = min(caps)
    warps  = min(W_SM, blocks * w)
    return blocks, warps, 100 * warps / W_SM, caps

for cfg in [(256,32,0), (256,40,0), (256,64,0), (256,32,48), (768,32,0)]:
    print(cfg, occupancy(*cfg))

# (256, 32, 0)  -> (8, 64, 100.0, [32, 8, 8])        nothing binds
# (256, 40, 0)  -> (6, 48,  75.0, [32, 8, 6])        registers bind
# (256, 64, 0)  -> (4, 32,  50.0, [32, 8, 4])        registers bind harder
# (256, 32, 48) -> (4, 32,  50.0, [32, 8, 8, 4])     shared memory binds
# (768, 32, 0)  -> (2, 48,  75.0, [32, 2, 2])        block size binds: 2048/768 = 2.67
```
*Simplified. It reproduces the Best Practices Guide example of 128-thread blocks at 37 registers on compute capability 7.0 (12 blocks, 75 percent) but not the 320-thread case from the same example, where NVIDIA's coarser register allocation granularity gives 4 blocks and 63 percent, not 5 and 78.*

**Animation: One kernel, five launch configurations**
1. 256 threads per block, 32 registers per thread, no shared memory: 8 blocks fit, 64 warps resident, 100 percent occupancy. Nothing binds.
2. Add 8 registers per thread. 40 x 32 = 1280 registers per warp, 10,240 per block, so only 6 blocks fit: 48 warps, 75 percent. The register file is the limiter.
3. At 64 registers per thread a block needs 16,384 registers, so 4 blocks fit: 32 warps, 50 percent. This is what unrolling for more work in flight costs you.
4. Back to 32 registers but 48 KB of shared memory per block: 228/(48 + 1) = 4 blocks (1 KB per block is reserved), so 50 percent. Same occupancy, completely different limiter, and launch__occupancy_limit_shared_mem names it.
5. 768-thread blocks with plenty of registers still cap at 75 percent: 2048 thread slots do not divide by 768, so 512 slots are stranded. Block size is a limiter of its own.

Nsight Compute does not make you guess which cap bound you. The Occupancy and Launch Statistics sections report the limit from each resource separately: `launch__occupancy_limit_registers`, `launch__occupancy_limit_shared_mem`, `launch__occupancy_limit_warps` (the block-size limit), `launch__occupancy_limit_blocks` and `launch__occupancy_limit_barriers`. The smallest of those is your answer.

The figure below sweeps registers per thread for a fixed block size, which is the shape of curve you should have in your head: occupancy is a staircase, not a slope, and each step is one fewer resident block.

**Animation: Occupancy against registers per thread**
1. 256 threads per block. Up to 32 registers per thread you keep 100 percent; the first step down is at 33, and 64 registers costs you half the warps.
2. 128 threads per block: the same first steps (100, then 75 at 33 registers), and slightly finer ones further down, because smaller blocks strand fewer registers.
3. 768 threads per block: 75 percent at best, because 2048 thread slots fit only two such blocks. Above 40 registers one block needs 36,864 registers and only one fits, so the curve drops to 37.5 percent, and above 80 registers it cannot launch.
4. 1024 threads per block: 100 percent up to 32 registers, then straight to 50, and above 64 registers a block needs more than the whole register file, so the launch cannot be resident at all.

One more tool for the next question, recalled from the memory-hierarchy course's latency-hiding lesson: **Little's law** says that to sustain a bandwidth you need about bandwidth times latency bytes requested and not yet returned, the bytes in flight.

With a round 500 ns latency, 3,350 GB/s needs 3,350 GB/s x 500 ns = about 1.7 MB in flight across the chip, and every byte in flight is a load some warp has issued and is waiting on.

**Predict:** A memory-bound kernel sits at 50 percent occupancy because each thread uses 64 registers for an 8-way unrolled load loop. You cut the unrolling to get back to 100 percent occupancy. What happens to the kernel's time?

*Answer:* **It can easily get slower.** Unrolling was what kept many independent loads in flight per warp. Saturating DRAM needs enough bytes in flight, which by Little's law is about achievable bandwidth times memory latency. The triage guide lists two tools for it: more resident warps and more independent loads per warp. You traded one for the other.

The Best Practices Guide makes the same point from the other side: a lower occupancy kernel has more registers per thread, which may mean less spilling to local memory, and with high exposed instruction-level parallelism it is sometimes possible to fully cover latency at low occupancy. Measure the duration, not the occupancy number.

So when is more occupancy the right move? The triage guide's two-by-two is the cleanest version. Pipeline utilization means the per-pipe percentages in Compute Workload Analysis (`sm__pipe_*_cycles_active`, lesson 3), and below about 60 percent counts as low:

- **Low occupancy, low pipeline utilization**: launch more warps or give each warp more independent work.
- **Low occupancy, high pipeline utilization**: more warps are counter-productive, the busy pipe cannot absorb them. Reduce work on that pipe instead.
- **High occupancy, low pipeline utilization**: warps are present but not issuing. Latency bound; chase stalls and in-flight work, not occupancy.
- **High occupancy, high pipeline utilization**: the SM is saturated. Change the algorithm.

There is also a cheap experiment: raise the dynamic shared memory argument of the launch (the third value in `<<<grid, block, bytes>>>`, shared memory reserved per block) without using it; above 48 KB per block the kernel must first opt in with `cudaFuncSetAttribute(kernel, cudaFuncAttributeMaxDynamicSharedMemorySize, bytes)`, or the launch fails. Occupancy drops, nothing else changes, and you measure how sensitive the kernel actually is.

**Theoretical occupancy** (`sm__maximum_warps_per_active_cycle_pct`) is the arithmetic above: what the launch configuration allows. **Achieved occupancy** (`sm__warps_active.avg.pct_of_peak_sustained_active`, the metric that CUPTI's (CUDA Profiling Tools Interface, the library profilers build on) old `achieved_occupancy` maps to) is what the hardware actually averaged over the run. A large discrepancy between them typically indicates highly imbalanced workloads: blocks of very different cost, or a tail where most SMs have already finished.

The tail is worth checking first, with `launch__waves_per_multiprocessor`. A **wave** is one round of blocks that fills every resident slot on every SM, so waves = blocks / (resident blocks per SM x SMs). Our `bias_add_relu`, 65,536 blocks of 256 threads (one element each) at 6 blocks per SM on 132 SMs, runs 65,536 / 792 = 82.7 waves. The **tail** is the last, partly full wave, when some SMs have no block left; here it is 75 percent full, about 0.3 percent idle. A kernel at 0.8 waves per SM has no tail problem to fix; it has a grid problem.

> **warn:** Occupancy is a capability, not an achievement. 100 percent occupancy with 5 percent of peak throughput is a latency-bound kernel with plenty of warps and nothing for them to do, and the fix has nothing to do with occupancy.

> **key:** Low occupancy always costs you latency hiding; high occupancy does not always buy you speed. Use the `launch__occupancy_limit_*` metrics to learn which resource caps you, then decide whether that cap is actually the thing hurting the kernel.

**Quiz:** On an H100, a kernel uses 256-thread blocks, 40 registers per thread and 28 KB of shared memory per block. Which resource limits occupancy?
A. Shared memory: 228 KB over 28 KB plus the 1 KB CUDA reserves per block allows 7 blocks
B. Registers: 10,240 registers per block allows 6 blocks, fewer than the 7 that shared memory and the 8 that thread slots allow
C. Block slots: 32 resident blocks per SM
D. Nothing: the configuration reaches 100 percent occupancy

*Answer:* B. Registers: 10,240 registers per block allows 6 blocks, fewer than the 7 that shared memory and the 8 that thread slots allow. Thread slots allow 2048/256 = 8 blocks; shared memory allows 228/(28 + 1) = 7, because CUDA reserves 1 KB per block on the H100; registers need 40 x 32 = 1280 per warp and 10,240 per block, so 65,536/10,240 = 6. The minimum is 6 blocks, 48 warps, 75 percent: the register file. Nsight Compute shows the same split across launch__occupancy_limit_registers, _shared_mem and _warps.

**Quiz:** Theoretical occupancy is 75 percent but achieved occupancy is 31 percent. What is the most likely explanation?
A. The launch configuration is wrong and should use smaller blocks
B. The register allocation granularity was not accounted for
C. Shared memory is the real limiter rather than registers
D. The work is unbalanced: blocks differ a lot in cost, or most SMs are idle during a long tail

*Answer:* D. The work is unbalanced: blocks differ a lot in cost, or most SMs are idle during a long tail. Theoretical occupancy is what the launch configuration allows; achieved occupancy is the time average the hardware reached. Nsight Compute's own Occupancy section says large discrepancies between theoretical and achieved occupancy typically indicate highly imbalanced workloads. Check waves per SM and the per-SM active-cycle spread before touching registers or block size.

## Lesson 5: Why warps are not issuing: stall reasons and the source view

Take one warp scheduler with 16 resident warps. If each warp waits on average 109.1 cycles between issuing one instruction and the next, the 16 together issue 16 / 109.1 = 0.147 instructions per cycle: one every 6.8 cycles, so the issue slot sits empty most of the time. These are not made-up numbers. They are what Nsight Compute reported on a V100 in Bob Crovella's analysis-driven optimization (ADO) series on NVIDIA's blog, where the tool's rule printed that each scheduler "only issues an instruction every 6.8 cycles".

The **Warp State Statistics** section (`WarpStateStats`) explains the 109.1. It splits each warp's **cycles per issued instruction** into states: the reasons the warp could not issue. This is the section lessons 2 and 4 pointed to for latency-bound kernels.

$$
\text{CPI}_{\text{warp}} = \sum_{r} c_r \qquad\qquad \text{issue rate per scheduler} \approx \frac{W_{\text{active}}}{\text{CPI}_{\text{warp}}}
$$
*Warp cycles per issued instruction is the sum over warp states r of the average cycles spent in that state per issued instruction. W active warps share one issue slot, so the issue rate is W over that latency: Little's law again.*

```
# Published Nsight Compute values from two NVIDIA blog posts (V100)
cases = {                  # active warps per scheduler, warp cycles per issued inst
    "ADO step 1":    (16.00, 109.1),
    "matrix_add_2D": (11.87, 257.51),
}
for name, (warps, cpi) in cases.items():
    rate = warps / cpi
    print(f"{name:13s} {rate:.3f} issued per cycle, one every {1 / rate:5.1f} cycles")

print(f"ADO step 1: LG throttle      {82.8 / 109.1:.1%} of {109.1} cycles")
print(f"ADO step 3: long scoreboard  {15.4 / 33.3:.1%} of {33.3} cycles")
```
*Real output: ADO step 1 0.147 issued per cycle, one every 6.8 cycles; matrix_add_2D 0.046, one every 21.7 cycles (the 2019 blog's report showed 0.05 issued warps per scheduler); LG throttle 75.9%; long scoreboard 46.2% (the tool printed 46.1 from unrounded values).*

The states you will meet most, with the Profiling Guide's meaning and its usual fix. A scoreboard is the hardware's record of which registers still wait for a result; MIO (memory input/output) is the queue that serves shared memory, special math and some branch instructions.

- **Long scoreboard**: waiting on an L1TEX result (global, local, texture). The guide calls the kernel memory-latency bound, which is not necessarily bandwidth bound; prefer ILP, unrolling or pipelining when bandwidth is not saturated.
- **Short scoreboard**: waiting on an MIO result that is not L1TEX, usually shared memory, also special math (MUFU) or dynamic branches. Check bank conflicts.
- **LG throttle**: the queue for local and global memory instructions is full. Too many memory instructions: combine narrow loads into wider ones, look for register spills.
- **MIO throttle**: the MIO queue is full, from shared memory, special math or dynamic branches.
- **Barrier** and **membar**: waiting for sibling warps at `__syncthreads()`, or for a memory fence.

- **Wait**: a fixed-latency dependency, such as the 4 cycles from one FFMA to the next. Usually small; it tops the list only in already well optimized kernels.
- **Math pipe throttle**: the pipe for the next instruction is oversubscribed; usually a compute-pipe-bound kernel.
- **No instruction**: waiting for an instruction fetch or an instruction cache miss, typical of very short kernels with under one wave.
- **Branch resolving**: waiting for a branch target to be computed.
- **Not selected** and **selected**: not stalls. Not selected means the warp was ready but another warp was picked, a sign there are enough warps; selected is the cycle it issued.

Two rules from the guide's interpretation note: the target is issue-slot utilization, not driving every stall counter to zero, and samples land on the *consumer* instruction that waits, not on the producer of the data.

**Animation: ADO series: what the warps waited on, before and after**
1. ADO step 1 (work spread across blocks): 109.1 cycles between instructions, 82.8 of them (75.9 percent) in LG throttle. The global load queue is full of uncoalesced loads.
2. After coalescing the loads and replacing a shared memory reduction with warp shuffles: 33.3 cycles per instruction, top reason long scoreboard at 15.4. What remains is the latency of streaming 4 GB.

Stall totals say *what* the warps wait on. The **Source page** says *where*. Compile with `-lineinfo` (nvcc's flag that embeds the mapping from machine code to source lines), collect with `--import-source yes` so the source travels inside the report, and include the `SourceCounters` section (part of `--set full`). The page shows CUDA C, PTX (NVIDIA's virtual instruction set, compiled to SASS at build time, or by the driver if no matching SASS is embedded) and SASS (the GPU's real machine instructions) side by side, with per-line columns such as **Warp Stall Sampling (All Samples)** and **(Not-issued Samples)**, instructions executed, and for memory lines **Memory L2 Transactions Global** next to **Memory Ideal L2 Transactions Global**.

The triage guide's rules of thumb: one line holding more than about 30 percent of all stall samples is a clear target, and one reason above about 50 percent of a line's samples is a focused root cause.

The ADO series shows the page doing its job. In step 1, for the line `v1 += input[k*M*L+idx*M+i];` the page showed 134,217,728 ideal L2 transactions against 1,073,741,824 actual, 8:1, while the matrix line right after it was exactly 1:1. That ratio named the uncoalesced line. After the fixes the same averaging line dominated the samples again, now as long scoreboard.

One subtlety: stall samples sit on the instruction that waits. The page's **Attributed Stalls** column instead credits long and short scoreboard stalls to the *producer*, the line that issued the load, which is usually the line you have to change.

**Animation: ADO series: kernel duration after each profile-guided step**
1. Published durations on a V100. The original one-block kernel took 2,920 ms and is off this scale; spreading the work over N blocks brought it to 78.9 ms.
2. Step 2: the source page's 8:1 transaction ratio led to coalesced loads, 21.6 ms.
3. Step 3: shared memory pressure from the sweep reduction led to warp shuffles, 12.7 ms.
4. Step 4: splitting out the matrix multiply as a cuBLAS GEMM, 5.53 ms in total. Every step came from one profile and was confirmed by duration.

```
# Not run: needs an NVIDIA GPU.
nvcc -O3 -lineinfo -o app app.cu              # embed source line info
ncu --set full --import-source yes -k bias_add_relu -c 1 -o v1 ./app

# print the per-line source view from the saved report
ncu --import v1.ncu-rep --page source --csv > v1_source.csv

# or only the scheduler and warp state numbers
ncu --section SchedulerStats --section WarpStateStats -k bias_add_relu -c 1 ./app
```
*Not run. Flags from the Nsight Compute CLI and UI guides; the source view needs -lineinfo at compile time.*

Back to the course's own latency-bound kernel. `bias_add_relu` reaches 12.5 percent of DRAM peak at 75 percent occupancy (48 warps per SM), one 4-byte element per thread. Lesson 4's Little's law says how many bytes must be in flight to do better. Simplified model: with a round 500 ns latency, an 80 percent target of 2,680 GB/s needs 2,680 GB/s x 500 ns = 1.34 MB in flight, 10.2 KB per SM. Even if all 48 warps always had their one 128-byte load outstanding, that is 6.1 KB per SM, about 48 percent of peak: not enough in the best case, and the measured 12.5 percent is far below even that, a sign that warps spend much of their short one-element lives with no load outstanding (block launch and retirement, index arithmetic, the store).

Switch to 16-byte vector loads (`float4`) with 4 elements per thread and each warp has 512 bytes in flight from one instruction, 24.6 KB per SM, comfortably above the need. How to write that kernel is the memory-hierarchy course's latency-hiding lesson; here you predict what the profiler will say.

**Predict:** After the float4 change, what do you expect in Warp State Statistics and in the duration, and which of the two decides whether the change worked?

*Answer:* Expect one load instruction per four elements, so fewer issued instructions per byte, and long scoreboard still on top: a streaming kernel always waits on memory. What changes is how much of the bus that waiting keeps busy.

If the model holds and the kernel reaches 80 percent of DRAM peak, each launch drops from 319.57 us to 134.22 MB / 2,680 GB/s = 50.08 us. **Duration is the verdict.** The triage guide treats a stall reduction as success only when kernel duration also improves. (A model, not a measurement; on real hardware, vector loads usually gain much less than this 6.4x, because a plain elementwise kernel already keeps more loads in flight than this example assumes.)

> **warn:** Do not chase the biggest bar in Warp State Statistics for a kernel that already issues on most cycles. The section's own description says stalls are not always impacting performance nor completely avoidable, and to focus on them only if the schedulers fail to issue every cycle. Check issue activity first (`smsp__issue_active.avg.pct_of_peak_sustained_active`, lesson 2).

> **key:** Stall reasons turn "latency bound" into a specific wait: on memory data (long scoreboard), on a full queue (LG or MIO throttle), on shared memory (short scoreboard), on sibling warps (barrier). The source page turns the wait into a line number. Fix that line, re-profile, and judge by duration.

**Quiz:** Warp State Statistics shows "not selected" as the largest state, 40 percent of warp cycles. What should you do about it?
A. Unroll the main loop to cut stalls
B. Raise occupancy so more warps can be selected
C. Nothing urgent: not selected means ready warps waited their turn, so there are enough warps; the guide even suggests fewer warps might improve locality
D. Recompile with -lineinfo, because the samples are misattributed

*Answer:* C. Nothing urgent: not selected means ready warps waited their turn, so there are enough warps; the guide even suggests fewer warps might improve locality. Not selected and selected are scheduler states, not stalls. A warp that was not selected was eligible, so the scheduler had a choice. The Profiling Guide says a high value typically means enough warps to cover latency, and fewer active warps may improve cache locality.

**Quiz:** The source page puts most long scoreboard samples on `acc += v;`, two lines below `float v = in[i];`. Where is the problem most likely?
A. In the load that produced v: samples land on the consumer instruction that waits, and Attributed Stalls credits the producer
B. In the floating point add, which is slow
C. In the loop branch
D. Nowhere: long scoreboard on an add is a sampling artifact

*Answer:* A. In the load that produced v: samples land on the consumer instruction that waits, and Attributed Stalls credits the producer. Long scoreboard means waiting on an L1TEX result. The add cannot run until v arrives, so the sample is taken on the add. The Profiling Guide states that stall samples are attributed to the consumer, and the Source page's Attributed Stalls column moves them to the producing load, which is the line to change.

## Lesson 6: The SOL gap: ranking many kernels by what they can return

A single kernel's Speed Of Light rows tell you whether it has headroom. Across a real application with dozens of kernels and several launch configurations each, you need a number you can sort by. That number is the **SOL gap** converted into time.

Let $L$ be the limiter SOL of a kernel, the larger of its compute and memory throughput expressed as a fraction. If the kernel's limiter ran at 100 percent of peak for the same work, the kernel would take $t \cdot L$ instead of $t$: the limiter did the work at a fraction $L$ of its peak rate, so at the full rate the same work needs only $L$ of the time. The difference is the absolute headroom, in milliseconds, which is the only currency that compares kernels of different sizes.

$$
t_{\mathrm{SOL}} = t \cdot L, \qquad \text{gap} = 1 - L, \qquad \Delta t_{\max} = n \, t \,(1 - L), \qquad \Delta t_{\text{real}} = n \, t \left(1 - \frac{L}{L^{*}}\right)^{+}
$$
*Time at speed of light is t times L; the gap is 1 minus L; the most you can save is n times t times the gap, where n is launches per iteration. The last form replaces the unreachable 100 percent target with an attainable one, L star, and clamps at zero.*

Why the second form matters: nobody reaches 100 percent of a peak sustained rate. A well written elementwise kernel reaches roughly 80 percent of DRAM peak; a tuned GEMM reaches roughly 90 percent of its pipeline. Better, measure them: for DRAM, the rate a plain copy kernel reaches on the same GPU (the roofline course's copy-kernel lesson); for compute, cuBLAS on the same GEMM shape. NVIDIA's ADO blog series did this on a V100: a device-to-device copy test gave about 740 GB/s, the finished kernel moved 4 GiB in 5.22 ms (about 823 GB/s, above the copy test, so treat the copy rate as a guide rather than a hard ceiling), and the author stopped there. Choosing an $L^{*}$ per kernel class turns a theoretical gap into an estimate of what a competent rewrite can win, and it changes the ranking.

Here is the whole profile, ranked three different ways.

```
wall = 14.52                                  # ms per iteration, from the timeline
# name, launches, ms each, limiter SOL, attainable SOL target
rows = [('sgemm_4096',    2, 2.49889, 0.8209, 0.90),
        ('layernorm_fwd', 2, 0.05162, 0.7761, 0.85),
        ('softmax_rows',  1, 0.18302, 0.3284, 0.80),
        ('bias_add_relu', 2, 0.31957, 0.1254, 0.80)]

for name, n, t, L, star in rows:
    tot = n * t
    print(f'{name:14s} {tot:6.3f} ms {100*tot/wall:5.2f}% of wall  '
          f'SOL {100*L:5.1f}  gap {100*(1-L):5.1f}  '
          f'save@100 {tot*(1-L):6.3f}  save@target {tot*max(0,1-L/star):6.3f}')

# sgemm_4096      4.998 ms 34.42% of wall  SOL  82.1  gap  17.9  save@100  0.895  save@target  0.439
# layernorm_fwd   0.103 ms  0.71% of wall  SOL  77.6  gap  22.4  save@100  0.023  save@target  0.009
# softmax_rows    0.183 ms  1.26% of wall  SOL  32.8  gap  67.2  save@100  0.123  save@target  0.108
# bias_add_relu   0.639 ms  4.40% of wall  SOL  12.5  gap  87.5  save@100  0.559  save@target  0.539
# sorted by hand from the columns above:
# by gap alone : bias_add_relu, softmax_rows, layernorm_fwd, sgemm_4096
# by save@100  : sgemm_4096, bias_add_relu, softmax_rows, layernorm_fwd
# by save@target: bias_add_relu, sgemm_4096, softmax_rows, layernorm_fwd
```
*Three rankings of the same four kernels. Only the last one is a work plan.*

**Animation: Time, theoretical headroom, realistic headroom**
1. GPU time per iteration. sgemm_4096 dominates at 4.998 ms of 5.92 ms of kernel time, so the naive plan is to work on it.
2. Gap alone, drawn as a fraction on the same axis (0.875 is 87.5 percent): it would rank bias_add_relu first and sgemm_4096 last at 0.179. The bars in the other scenes are milliseconds. This ranking ignores how long each kernel runs.
3. Gap times time: milliseconds recoverable per iteration at a perfect 100 percent limiter. sgemm_4096 leads with 0.895 ms, because 17.9 percent of a big number beats 87.5 percent of a small one.
4. Now with attainable targets (90 percent for the GEMM pipeline, 85 for layernorm, 80 for the other DRAM-bound kernels): bias_add_relu moves to first at 0.539 ms and the GEMM falls to 0.439 ms. This is the list you work from.

**Predict:** You have one day. From the final ranking, you fix bias_add_relu and win its full 0.539 ms. By how much does the 14.52 ms iteration get faster, and what should you do with the rest of the day?

*Answer:* **By 3.7 percent**, from 14.52 to 13.98 ms. Fixing all four kernels perfectly to target wins 1.095 ms, or 7.5 percent of the iteration.

Meanwhile the timeline from lesson 1 had 8.60 ms of idle plus exposed copies, 59.2 percent of the iteration. Spend the rest of the day there. The SOL gap ranking is the right tool for choosing between kernels, and a terrible tool for deciding whether to work on kernels at all. That is what the timeline pass is for, which is why it comes first.

Three things the ranking also tells you not to do.

1. **layernorm_fwd has a 22.4 percent gap and is worth 0.009 ms.** A big percentage on a kernel holding 0.71 percent of the wall time is noise. Do not chase it.
2. **softmax_rows has a 67.2 percent gap and is worth 0.108 ms.** The gap is real and diagnosable (a two-pass kernel reading the tensor twice), but at 1.26 percent of the iteration you would be rewriting it for a 0.7 percent win.
3. **sgemm_4096 at 82 percent has the largest absolute gap in theory.** The honest version of that gap is 0.439 ms, and reaching it means matching a tuned library. Substituting cuBLAS (NVIDIA's tuned GPU library for BLAS, the Basic Linear Algebra Subprograms) is a cheaper way to collect it than writing a better GEMM.

> **warn:** SOL percentages are not the score you optimize. The triage guide is blunt about it: validate every change against absolute kernel duration, because SOL percentages can drop while the kernel gets faster, for example when you reduce the total work. Duration is the ground truth, not SOL percent.

A gap can also be structurally unreachable, and the ranking cannot see that. Common cases:

- **Underfill.** A kernel at less than one wave per SM has a huge gap that no micro-optimization closes; the grid has to change, or the work has to be fused into a neighbor.
- **Irreducible latency chains.** A small reduction's final steps are serial by construction.
- **Traffic you did not count.** A high DRAM throughput with low effective bandwidth is overfetch, not efficiency; the triage guide suggests comparing analytically useful bytes against raw DRAM throughput (`dram__bytes_read.sum` plus `dram__bytes_write.sum`, lesson 3), and attributing the difference to L2 thrashing and refetches.

And re-rank after every change. Fixing the top kernel usually moves the limiter somewhere else, which is why the triage workflow sends you back to its first decision after each iteration.

> **key:** Rank by gap times time share, with an attainable target instead of 100 percent. The biggest gap and the biggest win are usually different kernels, and a gap on a kernel with a small time share is never worth a rewrite.

**Quiz:** Kernel A: 8.0 ms, limiter SOL 85 percent. Kernel B: 0.6 ms, limiter SOL 10 percent. Which has more absolute headroom at a 100 percent target?
A. Kernel A: 8.0 x 0.15 = 1.20 ms, against kernel B's 0.6 x 0.90 = 0.54 ms
B. Kernel B, because a 90 percent gap is six times larger than a 15 percent gap
C. They are equal, since headroom depends only on the gap
D. Kernel B, because a kernel above 80 percent of peak has no headroom by definition

*Answer:* A. Kernel A: 8.0 x 0.15 = 1.20 ms, against kernel B's 0.6 x 0.90 = 0.54 ms. Headroom in time is gap times duration: 1.20 ms for A against 0.54 ms for B. The gap percentage alone is the trap. A realistic target changes the margin but not the winner here: at 90 percent for A, 8.0 x (1 - 0.85/0.90) = 0.44 ms, and at 80 percent for B, 0.6 x (1 - 0.10/0.80) = 0.53 ms, which is close enough that you would start with whichever is cheaper to change.

**Quiz:** After rewriting a kernel it runs in 0.62 ms instead of 0.90 ms, but its Memory Throughput row fell from 48 percent to 41 percent. What do you conclude?
A. The rewrite is a regression: the kernel now uses the memory system less efficiently
B. The measurement must be wrong, since less time with the same work implies a higher percent of peak
C. The rewrite is a 1.45x win; a SOL row can fall when the work itself shrinks, and duration is the thing you validate against
D. Nothing can be concluded without re-running with cache control disabled

*Answer:* C. The rewrite is a 1.45x win; a SOL row can fall when the work itself shrinks, and duration is the thing you validate against. If the rewrite removed traffic, for example by fusing a pass or improving reuse, the kernel moves fewer bytes in less time, and the percent of peak can fall while the duration improves. The triage guide says to validate every change against absolute kernel duration for exactly this reason. The percentages are for classification, not scoring.

## Lesson 7: From a framework: NVTX, torch.profiler and comparing to a baseline

Most kernels you will profile were launched by PyTorch, not by your own C++. A line like `y = layer(x)` becomes an ATen operator (ATen is PyTorch's C++ tensor library; its ops are named `aten::linear`, `aten::addmm` and so on), which may call a library such as cuBLAS, which launches kernels with names like `sgemm_32x32x32_NN`; the exact names change with the library version and the GPU. On a timeline that is hundreds of kernels with no link to your code. The fix is to label phases so both tools can show, and filter by, your own names.

**NVTX ranges from Python.** `torch.cuda.nvtx.range_push("attention")` opens a range and `range_pop()` closes it; `torch.cuda.nvtx.range("attention")` does both as a context manager. To label every operator at once, wrap the step in `torch.autograd.profiler.emit_nvtx()`, which makes every autograd operation emit an NVTX range and appends `seq=<N>` so a backward op can be matched with the forward op that created it. Nsight Systems can do it with no code change: `--pytorch=autograd-nvtx` turns on `emit_nvtx`, and `--pytorch=functions-trace` annotates forward, backward and optimizer step functions.

On the timeline, ranges on a CPU thread are projected onto the GPU rows, and the `nvtx_gpu_proj_sum` report totals each range's projected GPU time. A GPU operation counts as inside a range if the API call that launched it was inside.

**Animation: How a named range reaches the GPU row**
1. Your code opens an NVTX range. Under Nsight the call is redirected to the tool; without a tool attached it does nothing.
2. Inside the range, one Python call becomes an ATen op, the op calls cuBLAS, and cuBLAS launches a GEMM kernel. The launch call happens while layer1 is open.
3. A second op launches its own kernel directly, with no library in between.
4. The range closes on the CPU, usually long before the kernels finish: launches are asynchronous.
5. The tool projects the range onto the GPU row through the launches it contained, so layer1's GPU time covers both kernels even though they ran after the CPU range closed.

**torch.profiler** records the same correlation from inside PyTorch. With `activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA]` it records operators on the CPU and kernels on the GPU; `key_averages().table(sort_by="self_cuda_time_total")` prints a per-operator table, and `export_chrome_trace("trace.json")` writes a trace that the PyTorch recipe opens in Chrome's trace viewer (`chrome://tracing`). `record_function("name")` adds your own labels, and `schedule(wait=..., warmup=..., active=...)` skips the first steps.

The PyTorch profiler recipe shows the op-to-kernel mapping on ResNet-18 (a small image model): `aten::conv2d` totals 10.484 ms of CUDA time, and listed below it are the kernels it launched, `im2col_kernel` at 3.844 ms, `sgemm_32x32x32_NN` at 3.206 ms and `sgemm_32x32x32_NN_vec` at 3.093 ms. Self time is time in the op itself; total includes its children.

```
# Not run: needs an NVIDIA GPU. model and x are yours.
import torch
from torch.profiler import profile, ProfilerActivity, record_function

for _ in range(3): model(x)                     # warm up
torch.cuda.synchronize()

# 1) labels for Nsight Systems and ncu
torch.cuda.nvtx.range_push("step")
with torch.autograd.profiler.emit_nvtx():       # one range per op
    model(x)
torch.cuda.nvtx.range_pop()

# 2) PyTorch's own view: per-op table and Chrome trace
with profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA]) as p:
    with record_function("step"):
        model(x)
    torch.cuda.synchronize()
print(p.key_averages().table(sort_by="self_cuda_time_total", row_limit=10))
p.export_chrome_trace("step_trace.json")    # open in ui.perfetto.dev
```
*Not run. API names from the PyTorch torch.cuda, autograd and profiler documentation. Under torch.compile, kernels get generated names starting with triton_, so these labels matter even more.*

```
# Not run. Timeline with labels, then GPU time per range
nsys profile --trace=cuda,nvtx,osrt -o run python train.py
nsys stats --report nvtx_gpu_proj_sum --report cuda_gpu_kern_sum run.nsys-rep

# Counters only for kernels launched inside the push/pop range "step".
# The trailing slash marks a push/pop range in ncu's NVTX filter syntax.
ncu --nvtx --nvtx-include "step/" --section SpeedOfLight -c 5 -o step python train.py

# Long jobs: trace only between torch.cuda.profiler.start() and stop();
# node mode shows each kernel inside a CUDA graph (more overhead)
nsys profile --capture-range=cudaProfilerApi --cuda-graph-trace=node -o few python train.py
```
*Not run. NVTX filtering requires --nvtx; --nvtx-include and --nvtx-exclude can be repeated (Nsight Compute CLI guide).*

**Comparing against a baseline.** Profiling is a loop: save a report, change one thing, profile again, compare. In the Nsight Compute UI, **Add Baseline** promotes the current result to a baseline; every other result, from this report or any report opened in the same instance, then shows each metric next to the baseline value or its percent change. With several baselines it shows the difference to their average and a z-score. Baselines are not stored inside a report; save them to an `.ncu-bln` file to keep or share them.

On the command line, give every run its own `-o` name, keep the flags identical (lesson 8), and print both reports with `--import <file> --page raw --csv` to diff them. Bob Crovella's 2019 blog post used a UI baseline to show an 87.5 percent drop in global load sectors after one indexing fix, then about a 68 percent drop in kernel duration.

Here is that loop on the course's 14.52 ms iteration, one change per report, with every number computed from models used earlier in the course:

- **R0, Nsight Systems**: 14.52 ms, of which 8.60 ms is idle or exposed copies (lesson 1).
- **R1, Nsight Systems** after pinned, async, overlapped copies: max(host 5.00, kernels 5.92, copies 3.50) + 0.10 = 6.02 ms. Kernels are now the critical path, so lesson 6's ranking starts to matter.
- **R2, Nsight Compute against a baseline** of `bias_add_relu`: modeled 319.57 to 50.08 us per launch, two launches: kernels 5.38 ms, iteration 5.48 ms.
- **R3**, softmax row kept on chip, 183.02 to 122.01 us: iteration 5.42 ms.
- **R4**, cuBLAS GEMMs at the 90 percent target, saving 0.439 ms: kernels 4.88 ms, iteration 5.10 ms, with the host now on the critical path.

**Animation: One change per report on the 14.52 ms iteration**
1. R0: the traced iteration, 14.52 ms.
2. R1: the timeline fix (pinned buffers, async copies, overlap) gives 6.02 ms, 2.41x, without touching a kernel. Kernels, at 5.92 ms, are now the critical path.
3. R2: bias_add_relu with vector loads (modeled at 80 percent of DRAM peak): 5.48 ms. Confirm the kernel in ncu against the baseline, then the iteration in nsys.
4. R3 and R4: softmax row on chip (5.42 ms), then cuBLAS at 90 percent for the GEMMs (5.10 ms). Total 2.85x. Kernels are now 4.88 ms, below the 5.00 ms of host work: the bottleneck moved again.

**Predict:** After R4 the kernels total 4.88 ms per iteration. You find one more kernel change worth 0.30 ms. How much faster does the iteration get?

*Answer:* **Not at all, to first order.** After R4 the critical path is host work: the iteration is max(5.00, 4.88, 3.50) + 0.10 = 5.10 ms, and shaving the kernels to 4.58 ms leaves it at 5.10 ms.

This is why every round ends with a fresh timeline. The bottleneck moved from copies to kernels to the host, and the next profile to read is the CPU side: Nsight Systems' CPU rows or `torch.profiler`'s CPU table, not another counter run.

> **warn:** A baseline compares whatever you hand it. A different `-k` filter, launch index (`-s`), input size, or clock and cache setting (Nsight Compute locks clocks and flushes caches by default, lesson 8) makes the deltas meaningless. The ADO series ran into exactly this: its first comparison was between runs with very different problem sizes, and the author warned that kernel duration was therefore not directly comparable.

> **key:** Label, filter, compare. NVTX names your phases on the timeline, `--nvtx-include` points the counter run at the kernel the timeline picked, and a baseline turns two reports into per-metric deltas. Re-check the timeline after every kernel win: it only shortens the iteration if that kernel was on the critical path.

**Quiz:** You wrap the attention block in `torch.cuda.nvtx.range_push("attn")` and `range_pop()`, then run `ncu --nvtx --nvtx-include "attn/" python train.py`. What gets profiled?
A. Every kernel in the process, with the attn ones highlighted
B. Only the CPU time spent inside the attn range
C. Nothing, because NVTX ranges only work in Nsight Systems
D. Only kernels launched while the push/pop range attn is open

*Answer:* D. Only kernels launched while the push/pop range attn is open. NVTX filtering in ncu requires --nvtx, and --nvtx-include limits profiling to kernels that satisfy the range condition; the trailing slash marks attn as a push/pop range. Ranges live on the CPU thread, so membership is decided by where the launch call happened, the same rule Nsight Systems uses to project ranges onto GPU rows.

**Quiz:** In torch.profiler's table, an `aten::linear` row shows 0 us of self CUDA time but 2.1 ms of CUDA total. What does that mean?
A. The op ran on the CPU only
B. The op launched no kernel itself; its CUDA time belongs to kernels launched by the ops it called, such as a GEMM
C. The profiler dropped the kernel's timestamps
D. The op was blocked in a synchronize

*Answer:* B. The op launched no kernel itself; its CUDA time belongs to kernels launched by the ops it called, such as a GEMM. Self time counts only the op itself, total includes its children. The PyTorch recipe's ResNet-18 table shows the same shape: model_inference and aten::conv2d have 0 self CUDA time, while the kernels below them (im2col_kernel and the sgemm kernels) carry the self time.

## Lesson 8: How profiling perturbs what it measures

Every number so far came out of a tool that changed the machine in order to read it. Nsight Compute, by default, locks the GPU clocks, flushes the caches, serializes kernel launches, and runs your kernel several times. Each of those is a deliberate choice to make metrics reproducible, and each one moves the kernel away from how it behaves inside your application.

Knowing which default is biting you is the difference between a real finding and a week spent optimizing an artifact.

Start with **replay**, because it drives the rest. Not all metrics can be collected in one pass: the hardware can only read a limited number of counters simultaneously, and software-patched counters would distort the hardware ones. So Nsight Compute groups the requested metrics into passes and replays the kernel once per pass.

In the default **kernel replay**, all GPU memory the kernel can access is saved before the first pass, the subset it writes is identified, and that subset is restored before each later pass, so every pass sees the same input. If one pass suffices, no save or restore happens at all.

**Animation: Kernel replay, two passes**
1. Before anything runs, the tool pins the clocks to their boost value so the kernel's position in the application stops mattering.
2. The application launches the kernel once. The tool intercepts it, saves every byte of GPU memory the kernel can access, and flushes L1 and L2 so the first pass sees cold caches.
3. Pass one runs the kernel and reads the first group of counters. The kernel really executed, and its writes really landed.
4. For pass two the written memory is restored and the caches are flushed again, so the kernel sees identical inputs and an identical cache state. Repeat for every pass the metric set needs.
5. The application sees one launch and one result. It waited for several executions plus the save, restore and flush around each of them.

The consequences are specific and documented.

- **Clock locking.** Metric values depend on the current SM and memory clocks. A kernel that is first in the application usually runs at lower clocks; one that follows a busy phase runs at higher clocks; and with replay the value could even depend on which pass read it. Nsight Compute therefore limits clocks to their boost value (the clock the GPU is rated to reach under load, above its base clock) by default. Nsight Systems does not. `--clock-control none` turns it off.
- **Cache state.** The tool can save and restore device memory but not the contents of L1 and L2, so by default it flushes all GPU caches before each pass. Each pass then behaves as if the kernel ran in complete isolation.

If the kernel in your application reads data a predecessor left warm in L2, that default makes it look slower than it really is. The documented remedy is `--cache-control none` together with `--replay-mode application` or range replay, so the application primes the caches itself. In application replay the tool runs the whole application once per pass and collects one pass per run, so no memory is saved or restored and nothing has to be flushed.

- **Serialization.** Launches are serialized unless you use a dedicated replay mode, because metrics have to be attributable to a specific kernel and because concurrent kernels on one device make values vary widely. If your kernels are meant to run concurrently, that interference disappears from the measurement. **Range replay** captures and replays whole ranges of API calls and kernel launches, so the kernels inside the range run without serialization, with metrics attributed to the range rather than to individual kernels.

```
# Question A: what limits THIS kernel, in isolation? (defaults are right)
ncu --set full -k sgemm_4096 -s 2 -c 1 -o report ./app

# Question B: how does this kernel behave inside the real application?
ncu --replay-mode application --clock-control none --cache-control none \
    --section SpeedOfLight --section Occupancy -k sgemm_4096 ./app

# Kernels that must run concurrently for the measurement to mean anything
ncu --replay-mode range --cache-control none ./app

# Iterating: one representative launch, a small section set
ncu --section SpeedOfLight -k regex:"bias_add" -c 1 ./app
```
*The flags are a statement about which question you are asking. Keep them identical across runs you compare, unless the control itself is the variable.*

Overhead has three sources, and they are not equal. Hardware counters cost very little. Launch and device attributes cost nothing at runtime. Software-patched metrics, which rewrite the kernel's instructions to count things, cost the most, which is why Nsight Compute collects them in separate passes and never measures duration in such a pass.

On top of that, there is a relatively high one-time cost for the first profiled kernel in each CUDA context to build the metric configuration, and that cost does not recur for later kernels in the same context if the metric list is unchanged.

The practical consequence: process wall time can explode while the reported kernel duration does not move at all.

**Animation: Replay passes multiply execution, not reported duration**
1. A 0.32 ms kernel profiled with one pass: it executes once. Reported duration 0.32 ms.
2. Four passes: 1.28 ms of GPU execution, plus a save, three restores and four cache flushes that this bar does not even count. Reported duration: still 0.32 ms.
3. A full section set can need many more. At twelve passes the kernel has run 3.84 ms worth of work to produce one 0.32 ms number. Simplified: real overhead is higher, since memory restore scales with how much the kernel writes.

**Predict:** Nsight Systems reports 0.28 ms for a kernel. Nsight Compute reports 0.33 ms for the same kernel in the same application. Which one is wrong?

*Answer:* **Neither, and the direction is expected.** Nsight Compute inserts a wait-for-idle and a semaphore timestamp after launch setup and before the grid is submitted, so its start timestamp is taken before any block reaches an SM, and another at the end. Nsight Systems times much closer to the first and last instruction, and the documentation states the consequence: Nsight Systems should generally report shorter durations.

Clock locking and cache flushing widen the gap further. The triage guide's rule of thumb: divergence beyond roughly 2x warrants investigation of clock control, cache control or replay-mode effects. 18 percent is not that.

> **warn:** Short kernels are where profiling lies most. Counters for one metric can come from different passes, and if the kernel does not reach a steady state, generally above about 20 microseconds, a derived ratio such as a hit rate can be badly wrong. That is also one of the documented reasons a percent-of-peak metric can read above 100 percent. The fixes: profile a bigger workload, or request fewer metrics per run so related counters land in one pass.

Two smaller hygiene rules worth building into your habits.

- **Warm up, then measure.** Enable persistence mode so the driver stays initialized, and skip the first launches with `-s`/`--launch-skip` so you are not profiling a cold context, a cold allocator and a cold instruction cache.
- **Other engines share the chip.** The display, copy engines and video encoders touch L2, DRAM, PCIe (the bus to the CPU) and NVLink (NVIDIA's direct GPU-to-GPU link). For a short kernel, that traffic shows up in your DRAM numbers and cannot be separated from the SM's own. Profile on a GPU with no active display and no other processes.

And keep capture settings stable across the runs you compare. A before-and-after where one side had cache control on is not a comparison.

> **key:** Decide which question you are asking before you choose the flags. Isolated-kernel analysis wants the defaults: locked clocks, flushed caches, serialized launches. System-representative behavior wants `--replay-mode application --clock-control none --cache-control none`. Mixing the two across runs produces numbers that disagree for reasons that have nothing to do with your code.

**Quiz:** A kernel reads a 40 MB table that the previous kernel in the application just wrote, and the GPU has 50 MB of L2. Under default Nsight Compute settings it looks much slower than in the application. Why?
A. Because clock locking lowers the SM clock for memory-bound kernels
B. Because the tool flushes all GPU caches before each replay pass, so the kernel reads from DRAM instead of the warm L2 it would hit in the application
C. Because kernel replay restores the table's contents, which invalidates it
D. Because serialization prevents the two kernels from overlapping

*Answer:* B. Because the tool flushes all GPU caches before each replay pass, so the kernel reads from DRAM instead of the warm L2 it would hit in the application. The tool can save and restore device memory but not cache contents, so by default it flushes caches before each pass to make counters deterministic: each pass behaves as if the kernel ran in complete isolation. For a cache-sensitive measurement that is the wrong question. Use --replay-mode application with --cache-control none and let the application prime the caches itself.

**Quiz:** You profile with `--set full` and the application takes 30 times longer, but the reported kernel durations are unchanged. What is the right reading?
A. The durations are stale and should be taken from Nsight Systems instead
B. The kernels have become slower and the tool is hiding it
C. Expected: a full metric set needs many replay passes plus save, restore and flush around each, none of which is included in the reported duration
D. Software-patched metrics have inflated the reported duration

*Answer:* C. Expected: a full metric set needs many replay passes plus save, restore and flush around each, none of which is included in the reported duration. More metrics means more passes, and the per-pass preparation and post-processing is explicitly not included in the reported duration. The documentation notes the same thing in reverse: because of that overhead you cannot derive a kernel's duration from host timers or CUDA events while profiling with Nsight Compute. Duration is also never collected in a software-patching pass, so those metrics do not distort it.

**Quiz:** Which single profiling decision most often invalidates a comparison between two versions of a kernel?
A. Changing the capture configuration between the two runs, for example clock, cache or replay settings
B. Profiling on a GPU that has a display attached
C. Using the basic section set instead of the full one
D. Reporting durations in microseconds rather than milliseconds

*Answer:* A. Changing the capture configuration between the two runs, for example clock, cache or replay settings. Both the triage guide and the profiling guide insist on it: keep capture settings stable while comparing runs, and keep cache-control and replay settings identical unless the policy itself is the variable under test. A display-attached GPU adds noise and a smaller section set loses detail, but a changed control turns a measurement into an incomparable one.

## Lesson 9: Lab: the two-level method on the hardware you have

Profiling is learned by doing it once end to end. This lab has three tracks and one deliverable: a ranked list of where the time goes, one change, and a before and after pair from the same tool with the same settings.

- **Track A, any laptop**: the method on the CPU with `torch.profiler` and its Chrome trace. Real output below.
- **Track B, an NVIDIA GPU** (a hosted notebook or a rented VM): Nsight Systems, then Nsight Compute on the top kernel.
- **Track C, Apple silicon**: the same two levels with Instruments and the Xcode Metal debugger.

Only Track A was run; Tracks B and C are steps from the vendors' documentation, marked not run.

**Track A.** A toy step has two labeled phases: `tiny`, 400 elementwise operations on a 4x4 tile (the shape of the launch-bound stream in lesson 1), and `matmul`, one 256x256x256 matrix multiply. The script profiles five steps, exports a Chrome trace, and computes each phase's share of the step by reading the trace JSON directly: complete events have `"ph": "X"` with a start `ts` and a duration `dur` in microseconds. Then it makes one change, rewriting the 200-step update `t = t * a + b` in closed form as two operations, and profiles again with identical settings.

```
import json, torch
from torch.profiler import profile, ProfilerActivity, record_function
torch.set_num_threads(2); torch.manual_seed(0)
x, w = torch.randn(256, 256), torch.randn(256, 256)
a, b, n = 1.0001, 0.0001, 200

def tiny(t):                     # 400 tiny ops on a 4x4 tile
    for _ in range(n): t = t * a + b
    return t
def tiny_fused(t):               # same result in 2 ops (closed form)
    return t * a**n + b * (a**n - 1) / (a - 1)

def run(fn, name):
    for _ in range(3): fn(x[:4, :4]); x @ w           # warm up
    with profile(activities=[ProfilerActivity.CPU]) as p:
        for _ in range(5):
            with record_function("tiny"): fn(x[:4, :4])
            with record_function("matmul"): x @ w
    p.export_chrome_trace(name)
    ev = [e for e in json.load(open(name))["traceEvents"] if e.get("ph") == "X"]
    t = {k: sum(e["dur"] for e in ev if e["name"] == k) / 5 for k in ("tiny", "matmul")}
    step = sum(t.values())
    for k, v in sorted(t.items(), key=lambda kv: -kv[1]):
        print(f"  {k:7s} {v:7.1f} us/step  {100 * v / step:5.1f}% of step")
    return step

print("before:"); s0 = run(tiny, "before.json")
print("after:");  s1 = run(tiny_fused, "after.json")
print(f"step {s0:.1f} us to {s1:.1f} us, {s0 / s1:.2f}x")
print("max abs diff:", (tiny(x[:4, :4]) - tiny_fused(x[:4, :4])).abs().max().item())
```
*Track A, runs on any machine with PyTorch. Two threads, warm-up outside the profile, the same five steps and labels before and after.*

Real output (an ARM CPU, PyTorch 2.15, two threads):

```
before:
  tiny      512.5 us/step   93.0% of step
  matmul     38.4 us/step    7.0% of step
after:
  matmul     26.1 us/step   57.9% of step
  tiny       19.0 us/step   42.1% of step
step 550.9 us to 45.0 us, 12.23x
max abs diff: 8.344650268554688e-06
```

Identical reruns move: the before step ranged from about 475 to 550 us, the after step from about 38 to 46 us, and the speedup from about 10x to 14x, so report a range, not 12.23x. Read it like a GPU profile: the phase with almost no arithmetic held 93 to 94 percent of the step in every run, about 1.1 to 1.3 us of overhead per operation; after the change the matmul leads and is the next item to rank. The closed form also rounds differently (8e-6 here), a reminder that every fusion gets a numerics check too.

**Animation: Track A: one step before and after the change**
1. Before: 512.5 us of tiny operations, then 38.4 us of matmul. The phase that does almost no math owns 93 percent of the step.
2. After the closed form: 19.0 us plus 26.1 us, 45.0 us per step in this run, 12.23x (about 10x to 14x across reruns). Same tool, same flags, same five steps; the matmul is now the larger share.

**Track B, NVIDIA.** Move the script's tensors to `.cuda()` (or use your own model), then:

1. `nsys profile --trace=cuda,nvtx,osrt -o t python lab.py`, then `nsys stats --report cuda_gpu_kern_sum --report cuda_api_sum t.nsys-rep`. If `cudaLaunchKernel`'s total rivals the kernels' total, you are launch bound (lesson 1).
2. Take the top kernel by time share and run `ncu --section SpeedOfLight -k regex:<name> -c 1 python lab.py`.
3. Classify it with lesson 2's tree, open the section the tree points to (lessons 3 and 5), change one thing, and re-run both tools with the same flags.

> **warn:** Hardware counters need permission. If `ncu` fails with `ERR_NVGPUCTRPERM`, the driver limits GPU performance counters to admin users, a restriction NVIDIA added after a 2018 GPU side-channel attack paper. The fix needs `sudo`, `CAP_SYS_ADMIN` (or `CAP_PERFMON` on driver R565 and later), or a container started with `--cap-add=SYS_ADMIN`. Many hosted notebooks cannot grant that, so plan on a VM where you have root for the `ncu` half.

**Track C, Apple silicon.** The two levels map onto Apple's tools, as they do onto AMD's, where the ROCm Compute Profiler (formerly Omniperf) has its own Speed-of-Light view.

- **Timeline.** Wrap the step in `torch.mps.profiler.profile(mode="interval")`, which makes PyTorch's MPS backend emit OS signposts, and record the run in Instruments with the Metal System Trace instrument plus the os_signpost (Logging) instrument, where PyTorch's docs say the signposts appear. `wait_until_completed=True` gives one dispatch per op on the timeline, at a cost in speed. Recording Options can add the **Performance Limiters** counter set.
- **Counters.** Capture one step into a `.gputrace` file with `torch.mps.profiler.metal_capture("step")` or MLX's `mx.metal.start_capture(path)`, both under the environment variable `MTL_CAPTURE_ENABLED=1`. Open it in Xcode's Metal debugger and profile it: the Performance timeline shows each pass, and the Counters timeline includes **Occupancy**, **Limiter** and **Bandwidth**, the closest Apple analogs of this course's occupancy and Speed Of Light sections.

**Animation: The same two levels, two vendors**
1. Level one, the timeline: Nsight Systems on NVIDIA, Instruments with the Metal System Trace instrument on Apple.
2. Labels that make the timeline readable: NVTX ranges, or OS signposts that torch.mps.profiler emits for MPS ops.
3. Level two, counters for one kernel or pass: Nsight Compute sections, or the Metal debugger's Counters timeline with Occupancy, Limiter and Bandwidth.
4. Down to source lines: the ncu Source page with -lineinfo, or the Metal debugger's per-line shader profiling once shader source is included in the build.

> **warn:** The Metal debugger has its own version of lesson 8's serialization trap. It profiles in Concurrent mode by default, overlapping passes as at runtime; Serial mode runs each pass only after the previous one finishes, which makes per-pass data more precise but, in Apple's words, doesn't represent runtime performance. Keep the mode fixed across the runs you compare.

**Deliverable, all tracks.**

1. One timeline with labeled phases, and the share of the step that is not device work.
2. A ranked list: phase or kernel, time share, an attainable target (from a measured copy or library rate, lesson 6), and gap times time share (on the CPU track there is no peak to measure against, so rank phases by time share alone).
3. One change to the top item, a before and after pair from the same tool with the same flags, and a fresh timeline showing where the critical path moved.

If your before and after differ by less than the spread between identical runs, you have shown nothing yet. In Track A identical reruns moved the before step by about 15 percent (about 475 to 550 us) and the speedup between about 10x and 14x, so repeat both sides several times and report the range.

**Quiz:** In Track B, `cuda_api_sum` shows `cudaLaunchKernel` at 1.6 ms over 200 calls, and `cuda_gpu_kern_sum` shows those 200 kernels at 1.0 ms in total. What should you try first?
A. Profile the largest of the 200 kernels with ncu --set full
B. Raise the occupancy of the kernels
C. Cut launches: fuse the small kernels or capture the sequence in a CUDA graph
D. Lock the GPU clocks for a cleaner measurement

*Answer:* C. Cut launches: fuse the small kernels or capture the sequence in a CUDA graph. CPU launch time exceeds GPU kernel time, so the GPU waits for the CPU between kernels: the launch-bound shape from lesson 1. Faster kernels cannot help because they are not the critical path. Fewer launches can: fusion or CUDA graphs (the Kernel fusion and CPU and GPU co-scheduling courses, not prerequisites here).

**Quiz:** Your `ncu` run on a hosted notebook fails with `ERR_NVGPUCTRPERM`. What is the cause, and what is the fix?
A. The user lacks permission for GPU performance counters; profile with admin rights, CAP_SYS_ADMIN or CAP_PERFMON, or on a machine where you have root
B. The kernel crashed during replay; add error checks
C. ncu cannot profile Python programs; rewrite the step in C++
D. The GPU is too new for the installed driver

*Answer:* A. The user lacks permission for GPU performance counters; profile with admin rights, CAP_SYS_ADMIN or CAP_PERFMON, or on a machine where you have root. NVIDIA's page for this error says the user running the tool lacks permission to access GPU performance counters, restricted for non-admin users since a 2018 security notice. Admin rights or the right capability fix it, which a hosted notebook often cannot provide.

## Sources

- [Nsight Compute Kernel Profiling Guide (Speed Of Light, replay, clock and cache control, range and precision)](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)
- [Nsight Compute Compute Triage Guide (decision tree, thresholds, bytes in flight)](https://docs.nvidia.com/nsight-compute/ComputeTriage/index.html)
- [Nsight Compute CLI (sets, sections, metrics, filters, replay modes)](https://docs.nvidia.com/nsight-compute/NsightComputeCli/index.html)
- [Nsight Systems User Guide (timeline, CUDA trace, nsys stats and analyze)](https://docs.nvidia.com/nsight-systems/UserGuide/index.html)
- [Nsight Systems Post-Collection Analysis Guide (expert system rules, kernel exec trace)](https://docs.nvidia.com/nsight-systems/AnalysisGuide/index.html)
- [CUPTI documentation (achieved_occupancy and DRAM metric mapping to PerfWorks)](https://docs.nvidia.com/cupti/main/main.html)
- [CUDA C++ Best Practices Guide (occupancy, register granularity, launch configuration)](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [CUDA Programming Guide: compute capabilities (warps, threads, blocks, registers, shared memory per SM)](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)
- [NVIDIA Hopper Tuning Guide (H100 register file, 228 KB shared memory, HBM3, 50 MB L2)](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)
- [NVIDIA GPU Performance Background User's Guide (math, bandwidth and latency limits, waves)](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html)
- [NVIDIA Hopper Architecture In-Depth (H100 SXM5: 132 SMs)](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
- [NVIDIA H100 Tensor Core GPU (peak FP32 and HBM3 bandwidth)](https://www.nvidia.com/en-us/data-center/h100/)
- [Nsight Compute UI guide (Source page, baselines, memory chart)](https://docs.nvidia.com/nsight-compute/NsightCompute/index.html)
- [Bob Crovella, Using Nsight Compute to Inspect your Kernels (NVIDIA blog, 2019)](https://developer.nvidia.com/blog/using-nsight-compute-to-inspect-your-kernels/)
- [Bob Crovella, Analysis-Driven Optimization with Nsight Compute, Part 2 (NVIDIA blog, 2021)](https://developer.nvidia.com/blog/analysis-driven-optimization-analyzing-and-improving-performance-with-nvidia-nsight-compute-part-2/)
- [Bob Crovella, Analysis-Driven Optimization with Nsight Compute, Part 3 (NVIDIA blog, 2021)](https://developer.nvidia.com/blog/analysis-driven-optimization-finishing-the-analysis-with-nvidia-nsight-compute-part-3/)
- [PyTorch torch.profiler API reference](https://docs.pytorch.org/docs/stable/profiler.html)
- [PyTorch profiler recipe (op-to-kernel table, Chrome trace)](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)
- [PyTorch torch.cuda (NVTX) and torch.autograd (emit_nvtx) docs](https://docs.pytorch.org/docs/stable/autograd.html)
- [PyTorch MPS backend: torch.mps.profiler (signposts, metal_capture)](https://docs.pytorch.org/docs/stable/mps.html)
- [MLX documentation: Metal debugger and GPU capture](https://ml-explore.github.io/mlx/build/html/dev/metal_debugger.html)
- [Apple: Optimizing GPU performance (Metal debugger timeline and counters)](https://developer.apple.com/documentation/xcode/optimizing-gpu-performance)
- [Apple: Analyzing the performance of your Metal app (Metal System Trace, Performance Limiters)](https://developer.apple.com/documentation/xcode/analyzing-the-performance-of-your-metal-app)
- [NVIDIA: ERR_NVGPUCTRPERM, permission for GPU performance counters](https://developer.nvidia.com/nvidia-development-tools-solutions-err_nvgpuctrperm-permission-issue-performance-counters)
