# Kernel autotuning and configuration search

A parameterized kernel hides thousands of configurations. Count and prune the space, tune safely, search it with a budget, measure well enough to promote only real wins, and ship tuned tables for dynamic shapes.

GPU and accelerators · Advanced · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/kernel-autotuning

Prerequisites: [Triton kernels: block-level GPU programming](https://devdump.katkode.com/courses/triton-kernels.md), [Microbenchmarking pitfalls: when the number lies](https://devdump.katkode.com/courses/microbenchmarking-pitfalls.md)

## What you will learn

- Count a tiling configuration space and explain why it grows multiplicatively with knobs and shapes
- Prune configurations by arithmetic and by compile-only register reports before measuring them
- Tune kernels with side effects safely and verify every candidate against a reference before timing it
- Choose between exhaustive, random, evolutionary, model-guided and Bayesian search for a given trial budget
- Compute expected improvement for a candidate from a surrogate's mean and uncertainty
- Design a cache key, stored measurement conditions and an interleaved promotion gate
- Explain how bucketed tuned tables and torch.compile max-autotune handle dynamic shapes in production
- Build and run a tuner with pruning, verification, search, a gate and a cache on your own hardware

## Lesson 1: The knobs, and how fast the space grows

A tuned kernel is not one program. It is a family of programs with the same math and different implementation choices: how much of the output each program instance computes, how many warps cooperate, how deep the load pipeline is, how the instances are ordered. You have already written one such kernel in Triton, where a program owns a tile and `triton.autotune` picks the configuration. You have also learned that a microbenchmark lies unless you control the optimizer, the cache state and the noise. This course is about the layer in between: the search over configurations, and how to run it so that the answer is both fast and trustworthy.

Call a single choice of all knobs a **configuration**. The knobs for a tiled matmul are typical of the whole field:

- **Tile sizes** `BLOCK_M`, `BLOCK_N`, `BLOCK_K`: the shape of the output block one program computes, and how much of the reduction dimension (K, the dimension each dot product sums over) it loads per step.
- **num_warps**: how many warps (groups of 32 threads on NVIDIA; AMD's data-center GPUs use 64-thread wavefronts, and Triton's AMD backend adds knobs such as `waves_per_eu`) cooperate on that tile.
- **num_stages**: how many shared memory buffers the compiler uses to software-pipeline the loop, so loads for step $k+1$ overlap the math of step $k$.
- **Swizzling**, in Triton spelled `GROUP_SIZE_M`: the order in which tiles are assigned to program ids, which decides how much L2 reuse neighbouring programs get.
- **Vector width and register caps**: how wide each load is, and `maxnreg`, a ceiling on registers per thread.

In Triton these live in a `triton.Config`. Its defaults are `num_warps=4` and `num_stages=3`, plus `num_ctas=1`, a Hopper-and-newer option for launching thread blocks in clusters that this course leaves at its default. The `triton.autotune` decorator takes the list of configs plus `key`, described in the docs as the list of argument names whose change in value triggers evaluation of all provided configs.

```
@triton.autotune(
    configs=[
        triton.Config({'BLOCK_SIZE_M': 128, 'BLOCK_SIZE_N': 256,
                       'BLOCK_SIZE_K': 64, 'GROUP_SIZE_M': 8},
                      num_stages=3, num_warps=8),
        triton.Config({'BLOCK_SIZE_M': 64, 'BLOCK_SIZE_N': 32,
                       'BLOCK_SIZE_K': 32, 'GROUP_SIZE_M': 8},
                      num_stages=5, num_warps=2),
        # ... 14 more in the tutorial's hand-written list
    ],
    key=['M', 'N', 'K'],
)
@triton.jit
def matmul_kernel(a_ptr, b_ptr, c_ptr, M, N, K, ...):
    ...
```
*Two of the configs from the Triton matmul tutorial, which ships a hand-written list (16 configs when this was written) and keys the cache on M, N and K.*

Sixteen is a human-sized list, not the space. The space is the product of the choices per knob. With five values for $B_M$, five for $B_N$, four for $B_K$, four group sizes, three warp counts and five stage counts, you get the number below, and every extra knob multiplies rather than adds.

$$
|\mathcal{C}| = \prod_{i=1}^{k} n_i = 5 \cdot 5 \cdot 4 \cdot 4 \cdot 3 \cdot 5 = 6000
$$
*The product is 5 x 5 x 4 x 4 x 3 x 5 = 6000 configurations. Values used: B_M and B_N in {16, 32, 64, 128, 256}, B_K in {16, 32, 64, 128}, GROUP_SIZE_M in {1, 2, 4, 8}, num_warps in {2, 4, 8}, num_stages in {2, 3, 4, 5, 6}.*

**Animation: Six knobs, one product**
1. Choices per knob. Each one on its own is a short list that a person could read through.
2. The running product as knobs are added. Six small lists make 6000 configurations, far past what anyone benchmarks by hand.
3. The same product once you tune separately for 20 problem shapes. Shapes multiply the space exactly like another knob.

> **key:** The search space is a product, so it grows exponentially in the number of knobs and linearly in the number of shapes you tune for. Any plan that says "just benchmark them all" has to survive that product.

Vendor libraries carry the same knobs under different names. cuBLASLt (Lt for lightweight: NVIDIA's matmul-only companion to the cuBLAS library, with a more flexible API) exposes `cublasLtMatmulTile_t` (tile size in rows by columns, from 8x8 upward) and `cublasLtMatmulStages_t`, documented as the size and number of shared memory staging buffers, where the "number of staging buffers defines kernel's pipeline depth". CUTLASS (CUDA Templates for Linear Algebra Subroutines) is NVIDIA's open-source C++ template library for building matmul kernels, and its profiler is the tool that instantiates, compiles and times them. Its documentation says that a default build instantiates roughly one tile size per data type, math instruction and layout, while at the maximum instantiation level for recent architectures the kernel count "will be in the order of millions of kernels", and warns that some of those will not even compile or launch.

Spaces in the autotuning literature are far larger still. OpenTuner, an open-source autotuning framework from MIT that can search the configuration space of any program, reports search space sizes per benchmark including $10^{806}$ for GCC and G++ flags (the options of the GNU C and C++ compilers), $10^{176}$ for a Halide bilateral filter and $10^{3657}$ for a PetaBricks Poisson solver. Halide is a language and compiler for image processing pipelines, where the search chooses how each stage is scheduled; PetaBricks is a language in which the programmer writes several ways of solving a problem and the autotuner picks the combination. OpenTuner also notes that full exhaustive search of such spaces "will not complete in human lifetimes". AutoTVM, the autotuner of the TVM deep learning compiler, describes the space of tensor program variants (the different loop orders and tilings that compute one tensor operator, such as a matmul or a convolution) as "over billions of possible program variants".

**Quiz:** You add one more knob to the matmul kernel: a vector width with 3 legal values. Everything else is unchanged. What happens to the 6000-configuration space?
A. It grows by 3 configurations, to 6003
B. It triples, to 18000 configurations
C. It stays at 6000 because vector width is derived from BLOCK_K
D. It grows only if you also add shapes to the key

*Answer:* B. It triples, to 18000 configurations. Knobs combine multiplicatively: every existing configuration is now three configurations, one per vector width. This is why autotuning is a search problem rather than a loop over a list, and why pruning matters before you compile anything.

**Quiz:** Why does the Triton matmul tutorial ship 16 hand-written configs instead of the full grid?
A. Because Triton rejects more than 16 configs per kernel
B. Because the compiler derives the remaining configs automatically
C. Because a curated list is a cheap prior: it costs 16 benchmarks per new shape instead of thousands
D. Because configs outside the list are numerically incorrect

*Answer:* C. Because a curated list is a cheap prior: it costs 16 benchmarks per new shape instead of thousands. The list is a hand-pruned subset chosen to cover the useful corners of the space. It trades the chance of finding the true optimum for a tuning cost that is affordable every time a new shape appears. Nothing in Triton limits the list length, and omitted configs are correct, just unmeasured.

## Lesson 2: Why the winner changes when the shape changes

A tiled kernel splits the output into tiles and hands one tile to each program. Two things then depend jointly on the tile size and on the problem shape. First, **wasted work**: if $M = 16$ and $B_M = 128$, the program still computes a 128-row tile and throws away 112 rows of it. Second, **wave quantization**: the tiles are run in waves across the streaming multiprocessors, and a partial last wave leaves the rest of the machine idle for the length of a full wave.

$$
\text{tiles} = \left\lceil \frac{M}{B_M} \right\rceil \left\lceil \frac{N}{B_N} \right\rceil, \qquad \text{waves} = \left\lceil \frac{\text{tiles}}{S \cdot r} \right\rceil
$$
*The tile count is the ceiling of M over B_M times the ceiling of N over B_N, and the wave count is the ceiling of tiles over S times r. S is the number of SMs and r the number of concurrent blocks each SM holds. Both ceilings are the source of the jumps you see when a shape moves by one element.*

With the lesson's numbers on a 108-SM GPU holding one block per SM: a 4096 square output in 128 x 256 tiles is 32 x 16 = 512 tiles, which is 5 waves, the last one only 80 tiles full. At M = 16 there are only 16 tiles: one wave that uses 16 of the 108 SMs, which is why libraries add split-K, stream-K and persistent kernels, and each of those becomes one more knob in the space.

There is a third effect that pulls the other way. Per step of the K loop, a tile of $B_M \times B_N$ outputs reads a $B_M \times B_K$ slice of A and a $B_K \times B_N$ slice of B, which is $(B_M + B_N) \cdot B_K$ elements, and does $2 B_M B_N B_K$ floating point operations, one multiply and one add per product term. Divide the two and $B_K$ cancels: the tile does $2 B_M B_N / (B_M + B_N)$ operations per element it loads, about 171 for a 128 x 256 tile but only 25.6 for a 16 x 64 tile. This is the tile's arithmetic intensity, the quantity a roofline model is built on, and it grows with tile size: on the roofline, high intensity makes a kernel compute bound and low intensity leaves it memory bound. Large tiles are what make a big matmul compute bound. Small tiles are what keep a skinny matmul from doing useless work. No single configuration can be best at both.

**Predict:** A 128x256 tile with 8 warps is the fastest configuration for a 4096 by 4096 by 4096 matmul. The next request is the same kernel with M = 16 (one short query against a big weight matrix). How much of its peak do you expect that same configuration to keep?

*Answer:* About a fifth. In the model used in the figure below it reaches 0.21 of what the best configuration for that shape achieves. With $M = 16$ and $B_M = 128$, seven eighths of every tile is masked-out work, and the tile count collapses so the machine runs one thin wave. The configuration that wins the big shape is close to the worst choice for the small one.

**Animation: Four winners, four shapes, no overlap**
1. Each cell is one configuration's throughput on one shape, as a fraction of the best configuration for that column. Simplified: a roofline-style model over tiles, waves, pipeline depth and warp efficiency on a 108-SM model GPU, not a measurement.
2. On the square 4096 problem the 128x256 tile wins. It has the highest math-to-bytes ratio and there are plenty of tiles to fill every SM.
3. At M = 16 the winner is a 16x64 tile with 2 warps. The big-tile config keeps only 0.21, and the small-tile config keeps only 0.15 back on the square shape.
4. A narrow N = 256 shape wants a middling 128x128 tile: large enough to be compute bound, small enough that the output still splits into enough tiles to fill the SMs. A 256 wide tile covers N in a single column of 32 tiles and leaves most SMs idle.
5. Rows 3 and 4 differ only in BLOCK_K and num_stages. With K = 64 the row using BLOCK_K = 128 pays for a reduction step twice as long as the whole problem and drops to 0.58.

Picking one configuration to serve all four shapes does not rescue you. In the same model, the configuration with the best worst case (a 64x128 tile, 2 warps, 5 stages) reaches 0.52, 0.42, 0.66 and 0.61 of the per-shape winners. Averaged over the four shapes that is a loss of roughly 45 percent against tuning per shape.

> **key:** A configuration is only ever best **for a shape on a device**. That is why the tuning result has to be stored under a key that contains the shape, and why `triton.autotune` takes `key=['M', 'N', 'K']`: the docs say a change in those values triggers evaluation of all provided configs.

Read Triton's autotuner source and you see the key is slightly wider than the argument list. It collects the values of the named key arguments, then appends `str(arg.dtype)` for every argument that has a dtype (the element data type, such as fp16), and uses that tuple to index `self.cache`. So a tensor switching from fp16 to fp8 (8-bit floats, one byte per element instead of two) re-tunes, as it must, because the shared memory each tile needs halves.

Vendor libraries do the same thing at a different granularity. The cuBLAS docs state that cuBLASLt "uses heuristics to pick the most suitable matmul kernel for execution based on the problem sizes, GPU configuration, and other parameters", that this costs "tens of microseconds" of host work (CPU time on every call that has to run the heuristic), and that a heuristics cache maps matmul problems to previously selected kernels with an LRU-like eviction policy (least recently used: when the cache is full, the entry unused for longest is dropped), thread-safe, with a default capacity of 8192 entries that can be changed with the environment variable `CUBLASLT_HEURISTICS_CACHE_CAPACITY`.

> **warn:** A common bug is a tuning cache keyed on the kernel name alone, or on batch size only. It never misses, so it never re-tunes, and it silently serves a configuration chosen for a different shape. The symptom is a kernel that is fast in the benchmark that tuned it and mediocre everywhere else.

**Quiz:** Your serving stack sees 300 distinct matmul shapes. The cuBLASLt heuristics cache is left at its default. What do the docs suggest you check?
A. Nothing: 300 is far below the default capacity of 8192 entries
B. Set the capacity to exactly 300 so no memory is wasted
C. Disable the cache, because 300 shapes make it a pure overhead
D. Raise the capacity above 8192, since the cache is per shape and per stream

*Answer:* A. Nothing: 300 is far below the default capacity of 8192 entries. The documented default is 8192 entries, and the docs advise sizing capacity to roughly 1.5x to 2x the number of unique matmul problems for a near-perfect hit rate. With 300 unique problems the default is already generous. Setting it to exactly 300 ignores that advice, and setting zero (which the docs say disables the cache) only helps workloads with no steady state.

**Quiz:** A kernel is tuned once at M = 4096 and the winner is cached under the key ['N', 'K'] only. Production then sends M = 16 requests. What is the most likely result?
A. Wrong numerical results, because the tile no longer covers the rows
B. A cache miss, because M changed
C. Correct results at a small fraction of achievable throughput, with no miss and no re-tune
D. A compile error, because the tile is larger than M

*Answer:* C. Correct results at a small fraction of achievable throughput, with no miss and no re-tune. Masking keeps the result correct and the kernel compiles fine. The key simply does not mention M, so the cache hits and reuses a configuration whose tile is eight times taller than the problem. In the model of this lesson that configuration retains about 0.21 of what the right one would achieve.

## Lesson 3: Prune before you measure: shared memory and registers

Every configuration you measure costs a compile plus a benchmark. That is the budget, and most of it is usually spent on configurations that could have been rejected by arithmetic. In the benchmark suite of a published study of GPU autotuning, the convolution kernel space had 18432 points of which 12656 failed to compile, and the GEMM (dense matmul) space had 82944 points of which 64988 failed, both averaged over the nine GPUs tested: "For convolution and GEMM the majority of the points in the kernel space fail to compile, 68% and 78% respectively."

The two limits that reject most tiling configurations are shared memory and registers, and both are documented per compute capability (written cc: NVIDIA's version number for a GPU architecture, such as 9.0 for Hopper). As triton-kernels lesson 7 estimated, the pipelined matmul stages its tiles in shared memory, so the requirement is the tile footprint times the pipeline depth. Each stage holds one step's inputs: a $B_M \times B_K$ slice of A and a $B_K \times B_N$ slice of B, which is $B_K (B_M + B_N)$ elements of $b$ bytes each.

$$
\text{shared bytes} = s \cdot B_K \cdot (B_M + B_N) \cdot b
$$
*s is num_stages, b is bytes per element (2 for fp16). A 128x256 tile with B_K = 64 and 3 stages needs 3 x 64 x 384 x 2 = 147456 bytes, which is 144 KiB (a kibibyte is 1024 bytes, and 147456 / 1024 = 144).*

The CUDA Programming Guide gives the maximum shared memory per thread block as 227 KB at compute capability 9.0 (H100), 163 KB at 8.0 (A100), and 99 KB at 8.6 (the consumer Ampere parts and A10). These KB are units of 1024 bytes, the same as KiB, so the comparison is like for like. So that 144 KiB configuration is legal on a 9.0 device and illegal on an 8.6 device, with no change to the code. The same table fixes the other ceilings: 255 32-bit registers per thread, 64 K registers per block, 1024 threads per block, warp size 32.

The register ceiling bites through the accumulator: the running fp32 sum for one output element, kept in a register for the whole K loop. A program holding a $B_M \times B_N$ tile of fp32 accumulators spreads them over `num_warps` times 32 threads. For 128x256 with 4 warps that is 32768 accumulators over 128 threads, or 256 per thread, already past the hardware maximum of 255 before a single address or pipeline register. The same tile with 8 warps needs 128 per thread, which leaves room. Going past the cap does not always stop the compile: the compiler can spill the excess registers to local memory, slow per-thread storage in device memory, which usually ruins the kernel's speed. The filter below rejects tiles with more than 200 accumulators per thread. The 200 is this course's heuristic, not a documented limit: it leaves about 55 of the 255 registers for addresses, loop counters and loaded values, and the count the compiler really uses can be higher or lower.

**Animation: A validity filter that costs no compiles**
1. First candidate: a large tile with 8 warps and a 3-deep pipeline.
2. Shared memory is 3 x 64 x (128+256) x 2 bytes. It fits in 227 KiB with room to spare.
3. 32768 accumulators over 256 threads is 128 per thread, under the heuristic cap of 200 and the hard ceiling of 255. Keep it.
4. Same tile with 4 warps: 32768 accumulators over 128 threads is 256 per thread, past the documented maximum of 255 registers per thread.
5. A 256x256 tile with BK = 128 and 4 stages wants 512 KiB of staging. No current device has it, and no compile was needed to learn that.

**Animation: What survives the limits, per device**
1. The full 6-knob grid from lesson 1, before any filtering.
2. After the shared memory test alone: 612, 984 and 1800 configurations are impossible on the three devices.
3. After the register test too: 4832, 4532 and 3852 survive. The same source file has a different legal space on each device, which is the first reason a tuning cache must know the device.

> **tip:** Pruning is cheap and compiling is not. On this grid the filter is a few multiplications per configuration and removes 1168 of 6000 candidates on a cc 9.0 device. At an assumed 0.5 s to compile and benchmark one configuration, measuring the 4832 survivors for one shape takes 4832 x 0.5 = 2416 seconds, about 40 minutes, and 20 shapes takes about 13 hours.

Arithmetic only estimates registers. The exact number is known one step later, after compiling but before any benchmark. A plain `@triton.jit` kernel's `warmup(...)` call compiles it for given arguments without launching it, and the compiled kernel carries `n_regs` (registers per thread chosen by ptxas) and `n_spills` (registers spilled to local memory). The fused softmax tutorial uses exactly this to compute occupancy before launching. A second pruning stage therefore compiles each survivor of the arithmetic filter, reads these two numbers, and drops spilling configs before spending any time on measurement. Compiling costs seconds where the arithmetic costs microseconds, which is why it comes second.

```
# Stage 2: compile only, read the register report, never launch.
survivors = []
for cfg in configs_after_arithmetic_filter:
    k = matmul_kernel.warmup(a, b, c, M, N, K, *strides,
                             **cfg.kwargs, num_warps=cfg.num_warps,
                             num_stages=cfg.num_stages, grid=(1,))
    k._init_handles()          # loads the binary; fills n_regs and n_spills
    if k.n_spills == 0:
        survivors.append(cfg)
# Stage 3: benchmark only the survivors
```
*Pattern from the Triton fused softmax tutorial (warmup, _init_handles, n_regs) and CompiledKernel in triton/compiler/compiler.py (n_spills). Arguments abbreviated; matmul_kernel is the plain @triton.jit function (on an autotune wrapper, warmup compiles every config and returns a list).*

Tuners give these filters first-class names. Kernel Tuner (an open-source Python framework for autotuning GPU kernels) takes `restrictions`, predicates over the knobs that remove configurations before compiling. ATF (the Auto-Tuning Framework) is built around constraints between knobs, such as one tile size having to divide another, and comes with its own process for generating, storing and exploring the spaces those constraints define ([pyATF](https://github.com/atf-tuner/pyATF)).

Triton gives you both hooks. `triton.autotune` takes `prune_configs_by`, a dict with `early_config_prune` (a function that filters the config list before anything is benchmarked, and must return at least one config), `perf_model` and `top_k` (score the survivors with a model and benchmark only the best `top_k`). In the source, `top_k` given as a float at or below 1.0 is treated as a fraction of the list, floored at one config, and if a single config survives it is selected without benchmarking at all.

Whatever you miss, the runtime still has to survive. Triton's `_bench` catches `OutOfResources` (the config needs more of a hardware resource, such as shared memory, than the device has), `CompileTimeAssertionFailure` (a static assert in the kernel failed at compile time) and `PTXASError` (an error from ptxas, the assembler that turns PTX, short for Parallel Thread Execution, NVIDIA's virtual instruction set, into machine code) from a candidate and returns infinity for all three of its timings, `[float("inf"), float("inf"), float("inf")]`, so a config that asks for too much shared memory loses the comparison instead of crashing the program. The CUTLASS profiler documentation makes the same warning explicit for its generated kernels: "not all of these configs are tested, and some may fail to compile or fail to launch at runtime".

**Quiz:** A config that uses 144 KiB of shared memory tunes fine on a cc 9.0 GPU. The same tuning job runs on a cc 8.6 GPU and that config is now rejected. What should the tuner do?
A. Reduce num_stages automatically until it fits and keep the measured timing
B. Treat the limit as device state: prune against this device's limit and re-tune, because the legal space itself changed
C. Keep the cc 9.0 result, since the config is still correct code
D. Fail the tuning run, because the config list is invalid

*Answer:* B. Treat the limit as device state: prune against this device's limit and re-tune, because the legal space itself changed. Shared memory per block is a documented per-capability quantity (227 KB at 9.0, 99 KB at 8.6), so the set of legal configurations is part of the device, not the kernel. Silently rewriting num_stages produces a config nobody measured, and carrying the old winner over is exactly the stale-cache failure: a cached winner from a device with different limits.

**Quiz:** Which pruning rule can be applied without compiling anything?
A. Reject configs whose register spill count exceeds zero
B. Reject configs whose measured L2 hit rate is below 50 percent
C. Reject configs whose achieved occupancy is under 25 percent
D. Reject configs whose staged tiles exceed the device's shared memory per block

*Answer:* D. Reject configs whose staged tiles exceed the device's shared memory per block. Shared memory need is pure arithmetic over the config: stages times BLOCK_K times (BLOCK_M + BLOCK_N) times element size, compared against a documented constant. Spills, L2 hit rate and achieved occupancy are all properties you only learn after the compiler has run or the kernel has executed.

## Lesson 4: Tuning safely: side effects, wrong answers and what the timer sees

A tuner runs every candidate many times: a warmup, then repeated timed calls. That is harmless for a kernel that only writes its output. It is not harmless for a kernel that **accumulates** into its output, such as a split-K matmul, which splits the K loop across several programs and has each one add its partial sum into C with `tl.atomic_add` (the order of those adds changes from run to run, so the last bits of C can too). Tiny example: three candidates, each run once as warmup and twice timed, on a C that starts at zero. After tuning, C holds nine copies of the answer.

**Predict:** We ran exactly that on a CPU: a C kernel computing C += A x B, three candidate configs, one warmup and two timed calls each, C zeroed once before tuning. What is C divided by the true product afterwards?

*Answer:* Nine. The measured median of C / (A x B) over all elements was 9.000, and the correctness check failed. Every call of every candidate added one more product. In a real program the next layer would silently consume a tensor nine times too large, and the tuner would have reported a perfectly good winner.

**Animation: One output element during tuning**
1. Candidate 1: a warmup (w) and two timed calls (t). Each call adds A x B into C, so C already holds three products.
2. Candidate 2 starts from the corrupted value and adds three more. Its timings are still valid; its output is not.
3. After three candidates the element is nine times the right value, which is what the real run measured.
4. With C zeroed before every call, which is what reset_to_zero does, each call leaves exactly one product and the output after tuning is correct.

Triton has two arguments for this, met briefly in triton-kernels lesson 7. `reset_to_zero` names tensors that are zeroed before every benchmarked call; `restore_value` names tensors that are copied before each call and copied back after it, for kernels that update an input in place. In the autotuner source both are implemented as a default pre-hook and post-hook wrapped around every `kernel_call`, and after the winner is chosen the pre-hook runs once more with `reset_only=True`, so the real call starts from a clean output. Two details follow from the source: the zeroing happens inside the timed call, so every candidate pays the same extra cost, and a `pre_hook` you pass yourself replaces the default one, so it must do the reset too.

```
@triton.autotune(
    configs=[triton.Config({'BLOCK_M': 64, 'BLOCK_N': 64, 'SPLIT_K': s})
             for s in (1, 2, 4)],
    key=['M', 'N', 'K'],
    reset_to_zero=['c_ptr'],     # zeroed before every benchmarked call
)
@triton.jit
def matmul_splitk(a_ptr, b_ptr, c_ptr, M, N, K, ...):
    ...
    tl.atomic_add(c_ptrs, acc, mask=c_mask)   # accumulates into C
```
*Sketch of a split-K kernel. The argument name in reset_to_zero must match the kernel parameter.*

The second danger is a configuration that compiles, runs and is **wrong**. A `BLOCK_K` that does not divide K in a kernel without a mask on the K loop skips the remainder; a race may appear only at some `num_warps`. Such configs are often fast, because they do less work. We planted the first bug in the blocked CPU matmul that lesson 9 builds and tunes (its BLOCK_K is called KB): a fast path that drops the last partial K tile. With K = 384, tiles of 64 and 128 divide K and are unaffected; a tile of 256 silently skips 128 of the 384 products.

**Animation: Timed alone, the wrong config wins (CPU, 384 cube)**
1. One run, median of 5 timed calls each (a rerun gave 1.16 ms buggy, 1.28 to 1.72 ms correct, same order). The last bar is the KB=64 config again, from the exhaustive pass of lesson 9. The buggy config beats both.
2. Verified against a float64 reference, KB=256 buggy has a relative error of 0.57 and fails. Without the check, the tuner would cache a kernel that skips a third of the work.

So verify each candidate before you time it. Kernel Tuner does this when you pass `answer` (the expected outputs, `None` for inputs): after compiling and before benchmarking it runs the kernel once and compares with `numpy.allclose`, absolute tolerance `atol` defaulting to 1e-6, or your own `verify` function. A mismatch raises "Kernel result verification failed" and stops the run, which is the right default: a wrong config is a bug in the kernel, not just a slow candidate. The CUTLASS profiler, when built with cuBLAS, verifies each GEMM against it by default (`--verification-enabled`, `--epsilon` default 0.05, a relative test against the sum of both magnitudes, not a 5 percent bound). If your tuner must keep going, score the failure as infinity like an `OutOfResources` error and log it loudly.

> **warn:** Verify on shapes that exercise the edges. A check on a 4096 cube passes every remainder bug, because 4096 is divisible by every tile size. Include a K that is not a multiple of the largest BLOCK_K and an M that is not a multiple of the largest BLOCK_M, and scale the tolerance to the dtype and the size of the reduction.

Finally, know what the timer measures. `triton.testing.do_bench` (its basics are in triton-kernels) takes `warmup=25` and `rep=100` in milliseconds, not iterations. In the [source](https://github.com/triton-lang/triton/blob/main/python/triton/testing.py) it runs the function once, times 5 more calls to estimate one call, then derives counts: `n_warmup = max(1, int(warmup / estimate_ms))` and `n_repeat = max(1, int(rep / estimate_ms))`. Before each timed call it clears the L2 by zeroing a 256 MB buffer on NVIDIA, so every candidate is compared cold. The warmup calls do not clear it.

For kernels of a few microseconds, launch overhead can swamp the kernel. `do_bench_cudagraph` records the calls into a CUDA graph (a recorded sequence of GPU work that is launched again with one call; cpu-gpu-coscheduling covers them) and times replays. The autotuner's own `warmup`, `rep` and `use_cuda_graph` arguments are deprecated in the current source; pass a `do_bench` function instead. Warm or cold must match production: a kernel that reads what the previous kernel just wrote sees a warm cache. On the lab's CPU matmul (two runs of each test, 30 to 40 warm and cold pairs per run, threads placed by the operating system on big or small cores), cold runs after streaming 64 MB were 1.2 to 1.4 percent slower than warm at the 384 cube for the tuned winner, and 2 to 3 percent slower at M = 16 for a one-thread config that showed no difference at the 384 cube. The gap is small because this kernel is compute bound.

**Quiz:** A tuner times five matmul configs at the production shape, M = N = 4096 and K = 4000. The output is checked only once, after tuning, on a 4096 x 4096 x 4096 problem. One config has BLOCK_K = 256 and no K mask. What is most likely?
A. It fails to compile on K = 4000, so it is never chosen
B. The final check passes, it may win the tuning because it skips work, and it returns wrong results at K = 4000
C. do_bench clears the L2 before each call, which exposes the bug
D. It runs correctly because masking is automatic in Triton

*Answer:* B. The final check passes, it may win the tuning because it skips work, and it returns wrong results at K = 4000. 4096 is a multiple of 256, so the one check sees nothing wrong. At K = 4000 the last 160 elements of every dot product are skipped: less work, a faster time and a wrong answer. Triton masks only where you write a mask, and cache clearing changes timing, not correctness. Verify every candidate on edge shapes before timing it.

**Quiz:** Your kernel normalizes its input tensor x in place and writes nothing else. Tuning six configs gives a winner, but x is garbage afterwards. Which argument fixes it?
A. reset_to_zero=['x_ptr'], so x starts from zero for every config
B. key=['x_ptr'], so each tensor is tuned separately
C. restore_value=['x_ptr'], so x is copied before each call and restored after
D. cache_results=True, so the kernel runs only once

*Answer:* C. restore_value=['x_ptr'], so x is copied before each call and restored after. The damage is repeated in-place updates of an input, so the input must be put back after every benchmarked call, which is what restore_value does with a clone and a copy. Zeroing x would destroy the input itself. The key and the disk cache do not stop the first tuning pass from running every config.

## Lesson 5: Search strategies and the trial budget

After pruning you still have thousands of candidates and a budget measured in trials, where a trial is one compile plus one timed run: about 23 ms for the CPU kernel of lesson 9, against the 0.5 s per GPU configuration that lesson 3 assumed. Four strategies cover almost everything in use, and open-source tuners such as Kernel Tuner and Helion's autotuner ship several of them to try.

1. **Exhaustive**, when the space is small enough. Triton's hand-written list of 16 is exhaustive over a curated subset.
2. **Random sampling**, the baseline every paper compares against, and surprisingly hard to beat on a small budget.
3. **Evolutionary or local search**, which mutates good configurations and keeps the winners. Local search moves between neighbours, configurations that differ in one knob: a best-improvement variant scans every neighbour and moves to the best, a first-improvement variant moves to the first better neighbour it finds.
4. **Model-guided search**, which scores configurations with a **cost model** (a cheap function, either a formula or a trained predictor, that estimates a configuration's run time without running it) and measures only the top of the ranking. Vendor heuristics are the extreme case: a model and no measurement at all.

Random sampling has an exact answer for how many trials you need. If a fraction $q$ of the space is "good enough", the chance that $n$ independent draws all miss it is $(1-q)^n$, since each draw misses with chance $1-q$. So the chance that at least one draw hits is 1 minus that. Set it equal to the confidence $P$ you want and take logarithms to solve for $n$: $n = \ln(1-P) / \ln(1-q)$. For $P = 0.9$ and $q = 0.01$ that is $\ln 0.1 / \ln 0.99$, about 2.303 divided by 0.01005, which is 229.1, so 230 trials.

$$
P(\text{hit top } q \text{ in } n) = 1 - (1-q)^{n}, \qquad n = \frac{\ln(1-P)}{\ln(1-q)}
$$
*For a 90 percent chance of landing in the top 1 percent you need 230 trials; the top 5 percent needs 45 and the top 10 percent needs 22.*

**Animation: Chance of hitting the top q within n random trials**
1. Top 1 percent. 50 trials give 0.39, 100 give 0.63, and you need 230 to reach 0.90.
2. Top 2 percent. The same 0.90 confidence now costs 114 trials. Doubling the fraction you accept roughly halves the budget.
3. Top 10 percent: 22 trials. If a few percent of peak does not matter to you, random search is nearly free, and this is the honest baseline any smarter method must beat.

Why is random sampling so hard to beat? Bergstra and Bengio found, for hyper-parameter search, that "for most data sets only a few of the hyper-parameters really matter", and that random search found models as good or better than grid search "within a small fraction of the computation time". Kernel knobs behave the same way: a grid spends most of its trials varying knobs that barely move the time, while each random trial tries a fresh value of every knob, including the few that matter.

**Predict:** Lesson 3 left 4832 valid configs on a cc 9.0 device, and the cost model ignores GROUP_SIZE_M, so they collapse to 1208 distinct ones. At a budget of 10 trials, would hill climbing from a random start (try neighbours, move to any better, restart when stuck) beat plain random sampling?

*Answer:* No. In the simulation below, at 10 trials random sampling reaches 59.8 percent of the best configuration's throughput and hill climbing reaches 47.7. The climber spends its first trials on the neighbours of one random point, so it samples a tiny, correlated region. The published benchmark of 16 optimization algorithms over 26 GPU kernel spaces reports the same effect: best-improvement local search, which spends many evaluations scanning a whole neighbourhood, "proved statistically worse than random sampling" on the point-in-polygon kernel at 200 evaluations or fewer. Local search only takes the lead above 200 evaluations, where first-improvement variants share it with simulated annealing.

**Animation: Best-so-far after a given number of trials**
1. Random sampling over the 4832 valid configs of lesson 3, which collapse to 1208 distinct ones because the cost model ignores GROUP_SIZE_M, at a 4096 cube shape. Median of 600 seeded runs. Simplified: a simulated landscape, not hardware.
2. Hill climbing on single-knob neighbours with restarts. Worse than random early, better by 100 trials, because by then it is refining a good region instead of sampling blind.
3. Model-guided: rank all 1208 with a cost model whose error is a factor of about 2, then measure the top n. One trial gets 63 percent, ten get 98.9. A rough model is worth hundreds of blind trials because it only has to rank, not predict.

That last bar is why learned cost models dominate compiler autotuning. AutoTVM ("Learning to Optimize Tensor Programs") trains statistical cost models to guide the search "over billions of possible program variants", and transfers models across workloads. Ansor, a later auto-scheduler that shipped in TVM as `auto_scheduler` (TVM v0.20 removed it and AutoTVM; MetaSchedule is the current tuner), goes further: it samples complete programs from generated sketches (high-level loop structures, such as how many levels of tiling to use, whose details like tile sizes are then filled in at random), then fine-tunes them with evolutionary search guided by a learned cost model, because the model "allows us to compare tens of thousands of programs in the search space in seconds" compared with actual measurement.

Where does a cost model come from? Either it is **analytic**, a formula from the hardware such as the roofline estimate of lesson 2 plus wave and tile counts, or it is **learned**, a regression fitted to configurations already measured, as AutoTVM and Ansor do. Either way, what matters is ranking quality, not absolute error. Two measures are standard: the **Spearman rank correlation** between predicted and measured times (1 means the same order), and **top-k recall**, how many of the truly best k configurations land in the model's top choices. Lesson 9 builds an analytic model for a CPU kernel and measures both: Spearman 0.82, and 6 of the true top 10 in its top 50.

Ansor's mutations, each a small random edit to one decision in a program, are tile size mutation, parallel mutation, pragma mutation, computation location mutation and node-based crossover, which builds a new program from parts of two parents. Its cost model is a gradient boosting decision tree (a sum of many small decision trees, each trained to correct the errors of the ones before it), retrained as measurements arrive.

Ansor's evaluation fixes a concrete budget: search frameworks run "with up to 1000 measurement trials per test case", and the authors state that "using 1000 measurement trials per test case is typically enough for the search to converge". In their ablation study, which reruns the search with one component removed at a time to show what each contributes, the curve climbs steeply to roughly 200 trials and is nearly flat by 1000. For a whole network, they note the number of measured programs when optimizing a DNN (deep neural network) is "typically less than 30,000". Ansor partitions a network into subgraphs, small groups of operators tuned as one program, and a task scheduler decides which subgraph gets the next trials. ResNet-50, a 50-layer image classification network, has 29 unique subgraphs after partitioning.

OpenTuner makes a different bet: rather than one search technique, it runs an **ensemble** (differential evolution, Nelder-Mead and Torczon hill climbers, evolutionary mutation, pattern search, particle swarm, random) and allocates tests between them with an AUC Bandit meta technique, "techniques that perform well will dynamically be allocated a larger proportion of tests".

The members move differently: differential evolution builds new candidates from the differences between existing ones, Nelder-Mead and Torczon move a small set of points (a simplex) downhill, pattern search steps along each knob and shrinks the step when nothing improves, and particle swarm moves candidates toward the best points they and the group have seen.

The meta technique's name has two parts. A multi-armed bandit is the problem of choosing which slot machine arm to pull when each pays out with an unknown probability, trading off using the best known arm against trying the others. AUC means area under the curve: within a sliding window of recent tests, each technique's curve steps up whenever one of its tests produced a new global best and stays flat otherwise, and the area under it is the technique's credit. Each test goes to the technique with the highest credit plus an exploration bonus that shrinks the more often that technique has been used. It reports success "in massively large search spaces, exceeding $10^{3600}$ possible configurations in size, and in smaller search spaces using less than 2% of the tests required for exhaustive search".

At the other end sit pure heuristics with no search. `cublasLtMatmulAlgoGetHeuristic` returns up to `requestedAlgoCount` candidates "in the order of increasing estimated compute time", writing `returnAlgoCount` of them. cuDNN (NVIDIA's CUDA Deep Neural Network library) calls one implementation of an operation an engine, and an engine with all its knobs chosen an engine configuration. It defines a heuristic as "a way to get a list of engine configurations that are intended to be sorted from the most performant to least performant", says "the first engine config with support is expected to have the best performance", and then offers the autotuning step explicitly: you may "iterate over the list and time for each engine config and choose the best one for a particular problem". That is exactly the model-guided bar above: take the ranking, measure the top few.

> **key:** Match the strategy to the budget. Under about 20 trials, use a ranking (a heuristic, a cost model, or a curated list) and measure its top few. From tens to a few hundred, random sampling is a strong and honest baseline. Past a few hundred, evolutionary or local refinement pays off, and a cost model, analytic or transferred from earlier tuning, pays off at every budget.

**Quiz:** You have a 1200-config space and time for 50 trials per shape. Which plan has the best expected outcome?
A. Grid search over the first 50 configs in enumeration order
B. Hill climb from one random start for all 50 trials
C. Rank all 1200 with a rough cost model, then measure the top 50
D. Measure 16 random configs 3 times each, about 50 trials

*Answer:* C. Rank all 1200 with a rough cost model, then measure the top 50. A model only has to rank well, not predict exact times. In the simulation a model with roughly 2x error reaches 100 percent of the optimum by 50 measured candidates, while random sampling and a hill climb with restarts both reach about 84 percent. Enumeration order is an arbitrary slice of the space, and spending the budget on repeats of fewer configs is the right move only when the candidates are within noise of each other.

**Quiz:** Ansor reports that 1000 measurement trials per test case is typically enough to converge. What does that number mainly tell you about a new autotuning project?
A. That 1000 is a universal constant for tensor program search
B. That the budget is set by the search space and the measurement cost, so you should measure your own convergence curve
C. That fewer than 1000 trials cannot find a good program
D. That a cost model is unnecessary once you can afford 1000 trials

*Answer:* B. That the budget is set by the search space and the measurement cost, so you should measure your own convergence curve. The figure is specific to Ansor's search space, cost model and operator set, where the ablation curve is nearly flat well before 1000. The transferable practice is the method: plot best-so-far against trials for your own space and stop where the curve flattens. The cost model is what makes those 1000 trials land on promising candidates in the first place.

**Quiz:** Why does OpenTuner run an ensemble of search techniques instead of picking the best one?
A. Because running techniques in parallel reduces measurement noise
B. Because a technique that is optimal for one kind of configuration landscape can fail on another, so credit is assigned at runtime
C. Because each technique explores a different part of the space by construction
D. Because ensembles guarantee the global optimum is found

*Answer:* B. Because a technique that is optimal for one kind of configuration landscape can fail on another, so credit is assigned at runtime. The paper's argument is that landscapes vary: a hill climber suits a smooth, monotonic space, while a discontinuous one may need evolutionary search. The AUC Bandit meta technique allocates more tests to whichever technique is currently producing new global bests. Nothing about this reduces noise or guarantees optimality.

## Lesson 6: Bayesian optimization: choosing the next trial with a surrogate

The model-guided bar in lesson 5 used a cost model fixed in advance. **Bayesian optimization** (BO) learns the model from the trials as they arrive and uses it to pick each next trial. Tiny example, measured in one run (15 timed calls per value, two threads): the CPU matmul of lesson 9 with every knob fixed except the column tile NB, which has 8 values from 16 to 256. The budget is 4 trials out of 8.

The model is a **surrogate**: a cheap stand-in for the real timing function. The usual one is a **Gaussian process** (GP), which predicts, for every untested config, a mean time and an uncertainty (a standard deviation). Its **kernel** (a covariance function, not a GPU kernel) says how strongly two configs' times are correlated as a function of their distance, and its **length scale** says how far that correlation reaches. At a measured point the uncertainty is near zero (this example ignores timing noise, which would leave some); between and beyond measured points it grows. Here the input is $\log_2$ NB scaled to 0 to 1, the kernel is Matern 5/2 (a standard kernel that assumes less smoothness than the Gaussian kernel) and the length scale is 0.5.

**Animation: GP prediction of the time per NB value**
1. Two trials: NB=32 measured 2.97 ms and NB=96 measured 1.83 ms. The GP mean fills in the other six; uncertainty is 0.12 to 0.39 ms there and near zero at the two measured bars.
2. Trial 3 measured NB=192 at 1.24 ms. The refit mean now extrapolates NB=256 to 1.17 ms, below anything measured, so 256 is the only point left with expected improvement.
3. Trial 4 measured NB=256 at 1.30 ms: worse. All 8 measured values are shown for checking. Four trials found the true best, NB=192, which divides N = 384 into two whole tiles. 192 is not in the 1000-config space of lesson 9.

How did BO choose trial 3? It scores every untested config with an **acquisition function** and measures the maximum. The common one is **expected improvement** (EI): the average amount by which the config would beat the best time so far, $f^*$, under the GP's belief, counting a non-improvement as zero. For minimization with mean $\mu$ and standard deviation $\sigma$ it has the closed form below, where $\Phi$ and $\varphi$ are the standard normal distribution and density functions.

$$
\mathrm{EI} = (f^* - \mu)\,\Phi(z) + \sigma\,\varphi(z), \qquad z = \frac{f^* - \mu}{\sigma}
$$
*The first term rewards a low predicted mean (exploitation); the second rewards uncertainty (exploration).*

**Predict:** After two trials, f* = 1.829 ms. The GP predicts NB=128: mean 1.681, sd 0.127; NB=192: mean 1.655, sd 0.295; NB=256: mean 1.718, sd 0.387. Which does EI pick: the safe bet, the middle, or the most uncertain?

*Answer:* The middle one, NB=192. For 128, $z = 1.165$ and EI = 0.130 + 0.026 = 0.156 ms: likely to improve, but not by much. For 256, $z = 0.287$ and EI = 0.068 + 0.148 = 0.216: mostly exploration. For 192, $z = 0.590$ and EI = 0.126 + 0.099 = 0.225, the best balance of a low mean and real uncertainty. It was also the true optimum.

The loop is: fit the surrogate to all trials so far (the lab of lesson 9 picks the length scale that maximizes the GP's marginal likelihood, a standard fit criterion; the worked example above fixed it at 0.5), compute the acquisition for every untested config, measure the argmax, repeat. Kernel spaces are discrete, so instead of optimizing the acquisition over a continuous domain you can predict every remaining point, which is what Willemsen, van Nieuwpoort and van Werkhoven do in their BO for Kernel Tuner. Most BO runs start with a few random or space-filling trials so that the first fit has something to stand on; theirs uses a Latin hypercube sample, which spreads points evenly over each knob.

A different surrogate handles awkward knobs better. The **tree-structured Parzen estimator** (TPE), the [default sampler](https://optuna.readthedocs.io/en/stable/reference/generated/optuna.study.create_study.html) in Optuna, does not model time as a function of the config. Per the Optuna docs, for each parameter it fits one density $l(x)$ to the values from the best trials and another, $g(x)$, to the rest, and picks the value that maximizes $l(x)/g(x)$. It samples randomly for the first `n_startup_trials=10` and scores `n_ei_candidates=24` candidates per step. Because each knob gets its own density, categorical knobs (a loop order) and conditional knobs (a split factor that exists only when split-K is on) are natural, which is awkward for a GP.

**Animation: TPE's ratio l(x)/g(x) for NB after 20 random trials**
1. Illustration by counting, not Parzen windows: 20 configs drawn with numpy default_rng(3) from the lab's 1000-config table, best 4 good, ratio ((good+1)/9) / ((bad+1)/21). NB=128 has 3 good and 0 bad, so it scores 9.33.
2. In that table, which has no 192, the true best NB is 256, but four of its five samples here ran with one thread and landed among the bad. TPE follows the sample; the same ratio for T=2 is 1.88, so the next trials still move toward the true winner.

```
import optuna

def objective(trial):
    cfg = {k: trial.suggest_categorical(k, vals) for k, vals in KNOBS.items()}
    if not valid(cfg):                 # arithmetic prune of lesson 3
        raise optuna.TrialPruned()
    return measure_verified(cfg)       # median ms, inf if wrong

sampler = optuna.samplers.TPESampler(n_startup_trials=10, seed=0)
study = optuna.create_study(direction='minimize', sampler=sampler)
study.optimize(objective, n_trials=50)
print(study.best_params)
```
*Optuna's TPE sampler driving the same tuner (a sketch, not part of the measured lab). KNOBS, valid and measure_verified are the lab's functions.*

Does BO pay off on real GPU kernels? Willemsen et al. compared their BO against Kernel Tuner's other strategies on GEMM, convolution and point-in-polygon kernels on three GPUs, plus two more kernels (expdist and adding) on the A100. They report that the strongest competitor was a genetic algorithm, that their best acquisition scheme did 49.7 percent better than it on average by their mean deviation factor metric, and that off-the-shelf BO packages that cannot respect the space's constraints did worse than random search on GEMM. Plain EI alone performed worst of all strategies on the adding kernel. The method matters more than the label.

BO struggles in three places. **Invalid configs**: a failed compile has no time to fit, and the paper notes that if you feed it nothing, the acquisition keeps choosing it, while an invented value distorts the model. **Many discrete knobs**: distance between configs is less meaningful. **Cheap trials**: BO's own work grows with the trial count. In the lab, one numpy GP step over the 1000-config space took 11 to 12 ms at 200 observations (two runs), about half the 23 ms a trial cost there.

> **key:** BO spends computation to save measurements. It wins when trials are expensive and the budget is small (tens of trials), it needs a plan for invalid configs, and its advantage fades once trials are cheap or the budget is large enough for random or evolutionary search to cover the good region.

**Quiz:** After 6 trials the GP predicts config A at mean 1.50 ms, sd 0.01, and config B at mean 1.60 ms, sd 0.40. The best so far is 1.52 ms. Which has the larger expected improvement?
A. A, because its mean is below the best so far
B. Neither: EI is zero unless the mean is below the best
C. They are equal, because EI depends only on the mean
D. B, because its large uncertainty gives a real chance of a big improvement

*Answer:* D. B, because its large uncertainty gives a real chance of a big improvement. For A, z = 2 and EI = 0.02 x 0.977 + 0.01 x 0.054, about 0.020 ms: almost certain but tiny. For B, z = -0.2 and EI = -0.08 x 0.421 + 0.40 x 0.391, about 0.123 ms. Uncertainty buys expected improvement even when the mean is worse.

**Quiz:** Your tuning space has a categorical loop order and a SPLIT_K knob that exists only when split-K is enabled. Each trial costs 30 s. Which strategy fits best?
A. Exhaustive search, because 30 s per trial is cheap
B. TPE, because it models each knob with its own densities and handles categorical and conditional knobs naturally
C. A GP with a distance on raw knob values, because loop orders are ordered
D. Hill climbing from one start, because it needs no model

*Answer:* B. TPE, because it models each knob with its own densities and handles categorical and conditional knobs naturally. Expensive trials favour a model-based method, and the conditional and categorical knobs favour TPE: its densities are per knob, and Optuna's group option decomposes conditional spaces. A GP needs a distance between loop orders that does not really exist.

## Lesson 7: Measuring, caching and promoting without regressions

Everything above assumed the measurement told you the truth. You already know from benchmarking hygiene that a single timing is a sample from a noisy distribution shaped by clocks, cache state and neighbours. In a tuner that problem is sharper, because you are not asking "how fast is this kernel" but "is config A faster than config B", and the two often differ by a few percent. Call the configuration now serving in production the **champion** and a newly tuned candidate the **challenger**: the question is whether the challenger is really faster.

Real tuners therefore repeat and use a robust statistic, one that a few outlier timings cannot drag far, such as the median. Triton's autotuner times each candidate with `self.do_bench(kernel_call, quantiles=(0.5, 0.2, 0.8))`, so every config produces a median plus a 20th and 80th percentile, and the winner is `builtins.min(timings, key=timings.get)`, which compares the median first. Kernel Tuner, as the 16-algorithm benchmark of lesson 5 reports, benchmarks "a given configuration 32 times to acquire a mean runtime per configuration". The CUTLASS profiler exposes the same controls as flags: `--warmup-iterations` (default 10), `--profiling-iterations`, `--sleep-duration` between profiling periods, and `--llc-capacity` (LLC is the last-level cache, the L2 on a GPU) to cycle through inputs so the kernel sees L2 capacity misses instead of a warm cache.

How many repeats do you need? Confidence intervals for a mean are in microbenchmarking-pitfalls (lesson 6). With run-to-run noise $c_v$ (standard deviation over mean), the mean of $n$ runs of each config gives a difference whose standard error is $c_v\sqrt{2/n}$. To call a relative difference $\delta$ real with 95 percent confidence it must sit 1.96 standard errors from zero; to catch a real one 80 percent of the time (the **power**) it must sit another 0.84 beyond that, since 80 percent of a normal distribution lies above 0.84 standard deviations below its mean. Solving $\delta \ge 2.8\,c_v\sqrt{2/n}$ for $n$ gives the rule below (the two-sample normal approximation; oss-performance-prs, not a prerequisite, derives it with formal tests). What is specific to tuning is how you collect the samples and what you store with the result.

$$
n \ge 2\,\bigl(z_{1-\alpha/2} + z_{1-\beta}\bigr)^{2} \left(\frac{c_v}{\delta}\right)^{2} \approx 15.7 \left(\frac{c_v}{\delta}\right)^{2}
$$
*Repeats per config: n at least 2 times (1.96 + 0.84) squared times (c_v over delta) squared. The constant 15.7 is 2 times (1.96 + 0.84) squared, for 95 percent confidence and 80 percent power.*

**Animation: Repeats needed to call a difference real**
1. On a quiet, clock-locked GPU with cv near 1.5 percent, separating two configs 3 percent apart takes 4 repeats and 1 percent apart takes 36.
2. On a shared or thermally throttled machine with cv near 5 percent, the same 3 percent question needs 44 repeats and the 1 percent question needs 393. Cost grows with the square of noise.
3. Halving the noise quarters the repeats: at cv 2.5 percent the same 3 percent question needs 11 instead of 44. Locking clocks and pinning the process buys more than any increase in sample count.

**Predict:** You measure a challenger 2 percent faster than the champion. Each was run 30 times, and run-to-run noise is about 5 percent. Do you promote it?

*Answer:* No. The standard error of the difference is $c_v\sqrt{2/n} = 0.05 \times \sqrt{2/30} = 1.29$ percent, so the 95 percent interval around the observed 2 percent is roughly $[-0.5\%, +4.5\%]$ and includes zero. With 200 repeats each the interval tightens to about $[+1.0\%, +3.0\%]$ and the win is real. A tuner that promotes on the point estimate alone will churn its cache on noise.

> **warn:** The most common autotuning self-deception is a "win" smaller than the confidence interval of the comparison. Report the interval, not just the ratio, and treat an interval that straddles 1.0 as "no difference found", not as a win.

**Interleave the two configs.** As microbenchmarking-pitfalls lesson 6 showed, measuring all of A and then all of B puts any slow drift (a neighbour job, a clock change, heat) into the comparison. Alternating A, B, A, B spreads the drift over both. We re-measured two near-tied configurations of a CPU matmul (the lab of lesson 9) both ways. In the first run, 200 interleaved pairs said the challenger was 1.51 percent faster with a 95 percent interval of 0.43 to 2.58, while 200 blocked runs of each said it was 1.71 percent *slower*, interval -2.68 to -0.73. Other jobs were running at the same time, and the CPU ran slower during the challenger's block than during the champion's. A rerun minutes later gave 1.42 and 1.56 percent, agreeing.

**Animation: Same two configs, two orders, two runs**
1. Run 1. Gain is the challenger's speedup over the champion with a 95 percent interval. Interleaved intervals shrink with n and stay positive at 200.
2. The blocked run of the same 200 samples per config reports a confident slowdown. Its interval is narrow because the drift happened between the blocks, where no within-block variance can see it.
3. Run 2, minutes later: every row agrees on a gain near 1.5 percent. Interleaving cost nothing here and saved run 1. You do not get to choose which kind of run you are in.

Once a winner is real, cache it. The cache key has to contain every input that could change the answer: the shape values, the dtypes, the device, and the kernel source. Triton's in-process key holds the `key` values and the dtypes (lesson 2). Its optional on-disk cache (`cache_results`, off by default) goes wider: the stored timings are keyed on a SHA-256 hash of the Triton version, the backend hash (on NVIDIA, the ptxas version and GPU architecture), the kernel's cache key, the relevant environment variables, the tuning key and the config list, and it is skipped when any config has a pre-hook (a function the config runs before each kernel launch).

That list is a checklist for invalidation. A new GPU changes the legal space (lesson 3) and the winner. A compiler upgrade changes codegen (code generation: the machine code emitted for the same kernel), so the hash includes the version. A change to the kernel body changes the kernel's own cache key. A dtype switch halves or doubles the shared memory a tile needs. If your cache key omits any of these, it will serve a stale winner with full confidence and no miss.

**Store the conditions with the result.** A cached winner is a measurement, and a measurement without its conditions cannot be compared with the next one. Next to the key, record how the number was taken: repeats, warmup, thread count, timer, warm or cold cache, measurement order, the OS version, and the champion it replaced. When a later run disagrees, these fields tell you whether the kernel changed or the measurement did. The entry below was written by the lab gate script after the comparison above: the exhaustive winner of lesson 9 replacing a near-tied config. The lesson 9 tuner keeps a smaller entry under a hashed key.

```
{
 "key": {"op": "sgemm", "M": 384, "N": 384, "K": 384, "dtype": "float32",
         "cpu": "arm64 laptop",
         "compiler": "Apple clang version 21.0.0 (clang-2100.4.1.1)",
         "flags": "-O3", "source_sha256_12": "0eb70bb9159d"},
 "config": {"MB": 64, "NB": 256, "KB": 64, "U": 1, "T": 2},
 "median_ms": 1.302,
 "conditions": {"repeats": 200, "warmup_calls": 1, "threads": 2,
                "timer": "CLOCK_MONOTONIC_RAW", "cache_state": "warm",
                "order": "interleaved", "os": "26.7.1"},
 "previous_champion": {"MB": 64, "NB": 256, "KB": 32, "U": 8, "T": 2}
}
```
*A cache entry written by the lab tuner (measured). The key names everything that can change the answer; the conditions say how the number was obtained.*

**Animation: Lookup, search, promotion gate, fallback**
1. The steady state: the key hits and the cached configuration runs. No benchmarking happens on the serving path.
2. A new shape misses. Pruning cuts the grid to the configs this device can actually run, and the search spends its trial budget on those.
3. The search proposes a challenger 1.8 percent faster than the current champion. The gate re-measures both, interleaved, in the same process, because the best of many noisy timings is biased low (the winner's curse).
4. The interval on the difference includes zero, so the challenger is not promoted. Rejecting a noise win costs nothing; promoting one costs a regression.
5. The device changes. Because the key names the GPU, every entry misses and the space is re-pruned and re-searched instead of inheriting winners chosen under different limits.

A promotion gate is the last guard. Before a tuned config replaces the one in production, re-measure champion and challenger together, interleaved, in the same process and on the same device, and require the win to exceed the confidence interval. Run the challenger over the whole shape suite, not just the shape that produced it, so a config that wins one shape and halves another is caught. Keep the previous champion as a recorded fallback, next to the stored conditions.

> **key:** Three defences, in order: prune what cannot run, search within a budget you chose from a convergence curve, and promote only wins that are larger than the noise. A tuner without the third one is a random walk through your performance history.

**Quiz:** Your autotuning cache is keyed on (M, N, K, dtype). The team upgrades the GPU driver and compiler, and performance drops on some shapes. What is the most likely cause?
A. The cached winners were chosen under the old codegen and no key component changed, so nothing re-tuned
B. The new compiler produces slower code for every configuration equally
C. The cache capacity was exceeded and entries were evicted
D. The dtype hash changed, forcing a re-tune that picked worse configs

*Answer:* A. The cached winners were chosen under the old codegen and no key component changed, so nothing re-tuned. Nothing in (M, N, K, dtype) reflects the toolchain, so every lookup still hits and serves a configuration that was optimal for the old compiler. This is why Triton's on-disk autotune cache hashes the Triton version, the backend hash and the relevant environment variables along with the tuning key and the config list.

**Quiz:** A tuning job reports a config 3 percent faster than the champion, measured once each on a shared GPU where run-to-run noise is about 5 percent. What is the cheapest correct response?
A. Promote it: 3 percent exceeds the typical 1 percent reporting threshold
B. Discard it: any difference under 5 percent is meaningless by definition
C. Re-measure both interleaved with about 44 repeats each, then compare the interval against zero
D. Promote it but add a note that the measurement was noisy

*Answer:* C. Re-measure both interleaved with about 44 repeats each, then compare the interval against zero. At cv = 5 percent, detecting a 3 percent difference with 95 percent confidence and 80 percent power needs roughly 15.7 x (5/3)^2 = 44 repeats per config. A difference smaller than the noise is not meaningless, it is simply not yet measured; the fix is more repeats (or less noise), and the decision rule is the interval on the difference, not the point estimate.

## Lesson 8: Autotuning in production: dynamic shapes, buckets and shipped tables

A server running a mixture-of-experts (MoE) layer, which sends each token to a few of many expert feed-forward blocks, sees M, the number of tokens in the current batch, change on every step: 1, then 7, then 200, then 3000. Tuning each exact M on first sight would compile and benchmark every config in the middle of serving. The answer is **bucketing**: tune a grid of M values offline, ship the winners in a table, and at runtime use the config of the nearest tuned M. Tiny example: tuned at 128 and 256, a batch of M = 200 uses the 256 config, because 200 is 56 from 256 and 72 from 128.

vLLM's fused MoE kernel does exactly this. Its `get_moe_configs` docstring says the table "maps an irregular grid of batch sizes to configurations" and that "the closest batch size in the grid should be picked". Each table is a JSON file whose name is the rest of the key: `E` (number of experts), `N` (intermediate size per shard), `device_name`, and when relevant the dtype and a quantization block shape (the same folder holds AMD Instinct tables under the same naming). A folder set by `VLLM_TUNED_CONFIG_FOLDER` is searched first, then the shipped [configs folder](https://github.com/vllm-project/vllm/tree/main/vllm/model_executor/layers/fused_moe/configs). With no file, vLLM falls back to a default config and logs "Using default MoE config. Performance might be sub-optimal!"

**Animation: E=8,N=14336,device_name=NVIDIA_H200.json**
1. The shipped table for Mixtral's experts (8 experts, intermediate size 14336) on an H200: 18 tuned batch sizes, a full Triton config for each. Two of its six fields are shown.
2. Small batches get BLOCK_SIZE_M of 16 or 32: a tall tile would be mostly masked-out rows, the effect of lesson 2.
3. A batch of 200 tokens: the nearest key is 256 (distance 56; 128 is 72 away), so it runs with 128-row tiles and 8 warps.
4. Beyond the grid, the largest key wins: M = 5000 uses the 4096 config. A bucket table never misses, so its coverage is your job.

```
def _get_configured_moe_config(w2_shape, dtype, M, block_shape=None):
    ...
    E, N = _moe_config_shape(w2_shape, dtype)
    configs = get_moe_configs(E, N, dtype, block_n, block_k)  # lru_cache'd
    if configs:
        # Pick the config tuned for the closest batch size
        return configs[min(configs.keys(), key=lambda x: abs(x - M))]
    return None
```
*The runtime lookup in vllm/model_executor/layers/fused_moe/fused_moe.py (abridged). The file is read once per (E, N, dtype, block shape) thanks to functools.lru_cache.*

**Predict:** A batch of M = 192 arrives. The table has keys 128 and 256, both exactly 64 away. Which config runs?

*Answer:* The 128 config. Python's `min` returns the first minimal element in iteration order, and the keys come out of the JSON file in ascending order, so ties go to the smaller batch size. Harmless here, but it shows that the bucket boundary is a property of the lookup code, not of the table.

The tables come from `benchmarks/kernels/benchmark_moe.py --tune`. For NVIDIA GPUs its search space is the full product of BLOCK_SIZE_M in {16, 32, 64, 128, 256}, BLOCK_SIZE_N in {32, 64, 128, 256}, BLOCK_SIZE_K in {64, 128, 256}, GROUP_SIZE_M in {1, 16, 32, 64}, num_warps in {4, 8} and num_stages in {2, 3, 4, 5}, which is 1920 configs, searched exhaustively for each of 18 default batch sizes from 1 to 4096. Each config is timed by capturing 10 kernel calls in a CUDA graph and replaying it 20 times; `OutOfResources` configs are skipped; batch sizes are spread over the available GPUs with Ray (a Python framework for running tasks across processes and machines). The winner is picked by `kernel_time < best_time`, a point estimate with no promotion gate, and the file records `triton_version`.

```
# Needs NVIDIA GPUs. Defaults: --model Mixtral-8x7B-Instruct, --tp-size 2
python benchmarks/kernels/benchmark_moe.py --tune --save-dir ./moe_configs
# writes E=8,N=7168,device_name=<your GPU>.json, then at serve time:
VLLM_TUNED_CONFIG_FOLDER=./moe_configs vllm serve mistralai/Mixtral-8x7B-Instruct-v0.1 -tp 2
```
*Offline tuning, shipped as a file. N=7168 is 14336 split over 2 tensor-parallel ranks, the example given in the configs README.*

Why tune offline? On-line tuning with `triton.autotune` puts the whole compile-and-benchmark pass on the first call of every new key, and with tensor or pipeline parallelism (the model split across GPUs, one process, or rank, per GPU) every rank does it separately. Each rank measures its own noise, so near-tied configs can win on different ranks, and ranks then run different kernels with different summation orders. PyTorch's tuning guide warns about the same thing for cuDNN: "the auto-tuner decisions may be non-deterministic; different algorithm may be selected for different runs". Inductor's [`distributed_max_autotune_gemm`](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py) option has each rank tune only a share of the kernels and then share results. Offline tables, or a warm-up phase that tunes every bucket before traffic, avoid all of this; PyTorch's TunableOp does the same for GEMMs on cuBLASLt, rocBLAS and hipBLASLt, saving its picks to a results file that later runs read back.

`torch.compile(mode="max-autotune")` is the compiler-level version. The docs say it "leverages Triton or template based matrix multiplications on supported devices and Triton based convolutions on GPU" and "enables CUDA graphs by default on GPU"; `max-autotune-no-cudagraphs` drops the graphs. Its mode options switch on `max_autotune`, `coordinate_descent_tuning` (a local search over Triton config values) and CUDA graphs. Inductor's config calls these "slow autotuning passes": each matmul is benchmarked across backends, by default `ATEN,TRITON,CPP` (ATen is PyTorch's own path into the vendor library), results land in a local autotune cache, and by default the Triton GEMM templates are considered only on CUDA GPUs with at least 68 SMs, because "autotuning them costs compile time that only pays off on larger GPUs".

```
import torch
model = build_model().cuda()
fast = torch.compile(model, mode="max-autotune")   # first call: long compile
# to see what the mode turns on:
print(torch._inductor.list_mode_options("max-autotune"))

torch.backends.cudnn.benchmark = True          # per-shape conv algorithm search
torch.backends.cudnn.benchmark_limit = 10      # cap on algorithms tried
```
*Needs a CUDA GPU. The API names come from the torch.compile and torch.backends documentation.*

The simplest built-in tuner is `torch.backends.cudnn.benchmark`: per the docs it "causes cuDNN to benchmark multiple convolution algorithms and select the fastest", and `benchmark_limit` caps how many are tried. The tuning guide describes it as a short benchmark per input size, and adds that "in some rare cases, such as with highly variable input sizes" it is better to leave it off "to avoid the overhead associated with algorithm selection for each input size". That is the bucketing problem again, without the buckets.

> **key:** The file name is the cache key of lesson 7, spelled out: kernel, E, N, device and dtype select the file, and the bucketed M selects the row. A new GPU name finds no file and falls back to defaults, which is the right failure: slower, never stale.

**Quiz:** vLLM serves an MoE model on a GPU model that has no file in the configs folder. What happens?
A. It raises an error at startup
B. It loads the closest device's file, such as H100 for H200
C. It runs with a default config and logs that performance might be sub-optimal
D. It tunes on-line on the first batch

*Answer:* C. It runs with a default config and logs that performance might be sub-optimal. get_moe_configs returns None when no file matches the exact name, and try_get_optimal_moe_config falls back to get_default_config, with the warning "Using default MoE config. Performance might be sub-optimal!". The only device aliasing in the code maps the H200 family to NVIDIA_H200.

**Quiz:** A team enables triton.autotune for a kernel in an 8-rank tensor-parallel job. Outputs differ slightly between runs. What is a likely cause?
A. Each rank tunes independently, near-tied configs win on different ranks and runs, and configs differ in summation order
B. triton.autotune changes the dtype of the output
C. The autotune cache is shared across ranks, so results are overwritten
D. reset_to_zero is applied to the inputs

*Answer:* A. Each rank tunes independently, near-tied configs win on different ranks and runs, and configs differ in summation order. On-line tuning picks a winner from each rank's own noisy timings, so the chosen BLOCK_K and split can differ between ranks and between runs, and floating-point sums in a different order give slightly different results. Offline tables or shared tuning results remove the variation.

## Lesson 9: Build it: a tuner with pruning, search, a gate and a cache

This lesson builds a small tuner and runs it. Everything below ran on the CPU of an ARM laptop, with one or two threads. The kernel is a blocked single-precision matmul in C, $C = A \times B$ at 384 x 384 x 384. Five knobs: tile sizes MB, NB and KB (rows, columns and reduction steps per tile, 5 values each), U, the unroll factor of the k loop (1, 2, 4, 8), and T, the thread count (1 or 2). That is 5 x 5 x 5 x 4 x 2 = 1000 configs. Each number is one run unless two passes are stated, and the operating system decides whether the threads run on the big cores (128 KB L1 data cache) or the small cores (64 KB). The same steps apply to a GPU kernel; only the prune and measure functions change.

```
for (int i = i0; i < i1; i++) {          // rows of the tile
    float *c = C + (size_t)i * N;
    for (int k = k0; k < k1; k += U)     // U-way unrolled (compile-time)
        for (int u = 0; u < U; u++) {
            float a = A[(size_t)i * K + k + u];
            const float *b = B + (size_t)(k + u) * N;
            for (int j = j0; j < j1; j++)  // contiguous: vectorized
                c[j] += a * b[j];
        }
}
// outer loops walk tiles: i0 by MB, k0 by KB, j0 by NB; T=2 splits rows
```
*The inner tile of mm.c (abridged; the real code also handles a k remainder). Built with cc -O3 into a shared library and called from Python with ctypes.*

```
def trial(A, B, ref, cfg, reps=5):
    C = np.zeros((M, N), np.float32)
    t = run(A, B, C, cfg, warm=1, reps=reps)   # timed in C, monotonic clock
    if not correct(C, ref):                    # vs float64 reference
        return float('inf')
    return float(np.median(t))

def valid(c):                                  # zero-cost prune
    return c['KB'] * c['NB'] * 4 <= L1D // 2   # B tile in half of L1D
# L1D = 128 KB on the big cores (queried with sysctl)
```
*Measure, verify, prune: the three functions every strategy shares.*

**Ground truth first.** Measuring all 1000 configs (one warmup and five timed calls each, in random order) took 22.8 s. Every config passed verification. Times ranged from 1.302 ms to 10.886 ms, a factor of 8.4, and the median per-config noise was 0.76 percent. A second full pass in a different order picked the same winner (MB 64, NB 256, KB 64, U 1, T 2), but only 7 of its top 10 matched the first pass: the median config moved by 1.0 percent between passes and the 95th percentile by 5.2 percent. Only 14 configs were within 2 percent of the best.

**Animation: How much each knob can cost (CPU, 384 cube)**
1. For each knob: the best time with that knob at its worst value, divided by the overall best. NB and T matter; unrolling, which the compiler already handles, moves the best time by 4 percent.
2. Few knobs matter, as Bergstra and Bengio found for hyper-parameters. U multiplies a grid by 4 for a knob worth at most 4 percent.

**Prune.** Requiring the KB x NB tile of B to fit in half of the 128 KB L1 data cache of a big core (the small cores have 64 KB, and the operating system does not let the lab choose which cores run it) removes 120 of the 1000 configs at no cost. None of the pruned configs was within 5 percent of the best; the fastest of them took 1.530 ms, 17 percent slower.

**Search.** Exhaustive search gave a table, so each strategy can be replayed against it many times: an evaluation returns one of that config's 10 recorded timings at random, keeping the real noise. The score is the true best time divided by the true median time of the config the strategy believes is best, as a percentage, median over 30 seeds. The cost model is an analytic formula written before seeing any data: work divided by threads, a loop-startup penalty shrinking with NB and KB, and a 1.5x penalty when the B tile overflows L1.

**Animation: Best found, percent of the true best (replayed from the measured table)**
1. 5 trials. Every method is still mostly sampling at random (BO's first 5 trials are random draws), so gaps here are luck of the draw. Local search is stuck near its first point.
2. 10 trials. BO is at 97.6 percent. The best of the cost model's top 10 is only 80 percent: it ranks the space well but misorders the very top.
3. 25 trials. Everything is within 3 percent of the best; first-improvement local search now leads, as the GPU benchmark of lesson 5 reported above a few hundred trials in larger spaces.
4. 100 trials. Every method except random is within 0.2 percent of the optimum; random reaches 98.8 percent. On this small space the strategy matters only below about 25 trials.

Two checks against theory. Random search: 14 of 1000 configs are within 2 percent of the best, so $q = 0.014$ and the formula of lesson 5 gives a 76 percent chance of a hit in 100 trials and 94 percent in 200; the replay reached 98 percent of the best in 80 percent of seeds at 100 trials and 93 percent at 200. The cost model: its Spearman rank correlation with the measured times is 0.82, and its top 50 contains 6 of the true top 10. Good enough to skip most of the space, not good enough to trust its first choice, which is why model-guided tuners measure the top k.

**Animation: Four tuner runs sharing one cache**
1. One session of four runs; a rerun can differ. Run 1: random search, 20 trials (configs written MB/NB/KB/U/T). The key (shape, dtype, CPU, compiler, flags, source hash) misses, so the result is stored.
2. Run 2: BO, 20 trials, finds a config 9 percent faster. The interval is far from zero, so it is promoted.
3. Run 3: another random search reports 1.330 ms, but the interleaved gate finds no real difference. The champion stays: no churn.
4. Run 4 repeats run 2 and here finds the same config, so nothing is re-measured; trials are live timings, so a rerun can land on a near-tie instead. Each search took 0.3 to 0.6 s of wall time.

**Other targets, not measured in this lab.** On a hosted notebook with an NVIDIA GPU, the Triton matmul tutorial takes the same steps: add `prune_configs_by` with your arithmetic filter, set `cache_results=True`, and set `TRITON_PRINT_AUTOTUNING=1` to print the time spent and the winner. The timings then land as `<kernel name>.autotune.json` in Triton's cache directory (`~/.triton/cache` unless `TRITON_CACHE_DIR` is set), under the hash of lesson 7. The CUTLASS profiler and TVM's auto-scheduler expose the same loop as tools.

```
@triton.autotune(configs=get_autotune_config(), key=['M', 'N', 'K'],
                 prune_configs_by={'early_config_prune': smem_filter},
                 cache_results=True)
@triton.jit
def matmul_kernel(...): ...

# CUTLASS: exhaustive search for one shape, sorted by throughput
# cutlass_profiler --kernels=*gemm* --enable-best-kernel-for-fixed-shape \
#   --m=6144 --n=6144 --k=6144 --sort-results-flops-per-sec

# TVM auto-scheduler (Ansor), from the v0.13 matmul tutorial
task = tvm.auto_scheduler.SearchTask(func=matmul_add,
                                     args=(N, L, M, 'float32'), target='llvm')
opts = auto_scheduler.TuningOptions(num_measure_trials=10,
         measure_callbacks=[auto_scheduler.RecordToFile(log_file)])
task.tune(opts)
sch, args = task.apply_best(log_file)
```
*Triton arguments from the autotune docs, the CUTLASS command from the profiler docs, and the TVM calls from its auto_scheduler_matmul_x86 tutorial (v0.13.0); auto_scheduler is gone from TVM v0.20 on, where MetaSchedule tunes instead.*

> **tip:** Deliverable for your own kernel: the best-so-far plot for two strategies and one paragraph choosing a budget. For this CPU kernel it reads: BO with 25 trials reaches about 99 percent in under a second; past that, spend time on the gate, because the top configs differ by less than the run-to-run noise.

**Quiz:** In the lab, 14 of 1000 configs are within 2 percent of the best, and the top 10 differ by about 1.4 percent while run-to-run noise between passes is about 1 percent. What is the best use of a larger budget?
A. Run exhaustive search twice and take the faster winner
B. Raise the random-search budget to 1000 trials
C. Stop searching early and spend the time re-measuring the top few with interleaved repeats in a gate
D. Add more unroll factors to the space

*Answer:* C. Stop searching early and spend the time re-measuring the top few with interleaved repeats in a gate. Search already reaches the top 2 percent in a few dozen trials. Beyond that, choosing between near-ties is a measurement problem, so repeats with interleaving decide it. Taking the faster of two noisy exhaustive passes promotes noise, and U is the knob that does not matter.

## Sources

- [Triton: triton.autotune API reference](https://triton-lang.org/main/python-api/generated/triton.autotune.html)
- [Triton: triton.Config API reference](https://triton-lang.org/main/python-api/generated/triton.Config.html)
- [Triton source: python/triton/runtime/autotuner.py](https://github.com/triton-lang/triton/blob/main/python/triton/runtime/autotuner.py)
- [Triton tutorial: matrix multiplication (autotune config list)](https://triton-lang.org/main/getting-started/tutorials/03-matrix-multiplication.html)
- [CUTLASS Profiler documentation](https://github.com/NVIDIA/cutlass/blob/main/media/docs/cpp/profiler.md)
- [NVIDIA cuBLAS docs: cuBLASLt heuristics, tiles, stages, heuristics cache](https://docs.nvidia.com/cuda/cublas/index.html)
- [NVIDIA cuDNN: graph API heuristics modes and autotuning](https://docs.nvidia.com/deeplearning/cudnn/latest/developer/graph-api.html)
- [CUDA Programming Guide: compute capabilities (shared memory and register limits)](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)
- [Ansor: Generating High-Performance Tensor Programs for Deep Learning](https://arxiv.org/abs/2006.06762)
- [Learning to Optimize Tensor Programs (AutoTVM)](https://arxiv.org/abs/1805.08166)
- [OpenTuner: An Extensible Framework for Program Autotuning](https://commit.csail.mit.edu/papers/2014/ansel-pact14-opentuner.pdf)
- [Benchmarking optimization algorithms for auto-tuning GPU kernels](https://ir.cwi.nl/pub/32274/32274.pdf)
- [Triton: triton.testing.do_bench API reference](https://triton-lang.org/main/python-api/generated/triton.testing.do_bench.html)
- [Triton tutorial: fused softmax (compile-only register query)](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)
- [Kernel Tuner documentation: correctness verification](https://kerneltuner.github.io/kernel_tuner/stable/correctness.html)
- [Willemsen, van Nieuwpoort, van Werkhoven: Bayesian Optimization for auto-tuning GPU kernels](https://arxiv.org/abs/2111.14991)
- [Optuna: TPESampler reference](https://optuna.readthedocs.io/en/stable/reference/samplers/generated/optuna.samplers.TPESampler.html)
- [Bergstra and Bengio: Random Search for Hyper-Parameter Optimization (JMLR 2012)](https://www.jmlr.org/papers/v13/bergstra12a.html)
- [vLLM source: fused_moe.py (tuned config lookup)](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/layers/fused_moe/fused_moe.py)
- [vLLM source: benchmarks/kernels/benchmark_moe.py (offline tuning)](https://github.com/vllm-project/vllm/blob/main/benchmarks/kernels/benchmark_moe.py)
- [PyTorch: torch.compile reference (modes)](https://docs.pytorch.org/docs/stable/generated/torch.compile.html)
- [PyTorch performance tuning guide (cuDNN auto-tuner)](https://docs.pytorch.org/tutorials/recipes/recipes/tuning_guide.html)
- [TVM: An Automated End-to-End Optimizing Compiler for Deep Learning (OSDI 2018)](https://arxiv.org/abs/1802.04799)
- [pyATF: the Auto-Tuning Framework with interdependent tuning parameters](https://github.com/atf-tuner/pyATF)
