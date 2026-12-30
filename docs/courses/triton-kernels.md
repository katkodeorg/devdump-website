# Triton kernels: block-level GPU programming

Write GPU kernels in Triton: blocked programs, masks, fused softmax and layer norm with backward, seeded dropout, tiled matmul, autotuning, debugging on CPU and shipping as PyTorch ops.

GPU and accelerators · Advanced · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/triton-kernels

Why it matters: Triton is mostly used to write fused kernels.

Prerequisites: [Kernel fusion: moving fewer bytes through HBM](https://devdump.katkode.com/courses/kernel-fusion.md)

## What you will learn

- Explain how Triton's blocked-program model differs from CUDA's thread-level model and what the compiler takes over
- Compute the launch grid, per-program offsets and masks for a given N and BLOCK_SIZE
- Write a fused row-wise kernel and choose the right other= value for masked reductions
- Write a chunked row reduction and a backward pass that accumulates across programs with partial buffers
- Generate reproducible in-kernel randomness with tl.rand and explain why counter-based RNG needs no stored mask
- Compute the L2 reuse of grouped program ordering in a tiled matmul
- Choose num_warps, num_stages and autotune configs, and judge a kernel by effective GB/s against the roof
- Debug a kernel in the interpreter, read its IR stages, and ship it as a triton_op with autograd

## Lesson 1: From threads to blocks: the Triton programming model

The kernel fusion course showed that chaining memory-bound operations inside one kernel keeps intermediates on chip and cuts HBM traffic. The catch: a fused kernel is a *custom* kernel. If no library ships your exact chain of operations, someone has to write it.

This course is about Triton, a language and compiler built to make writing those custom kernels practical in Python.

First, the baseline, recalled from gpu-programming-model. In CUDA you write a **scalar program**: code for one thread. The GPU launches a **grid** of **thread blocks**, each block holds many threads, and threads inside a block are grouped into **warps** of 32 that execute together. Each thread computes its own index from `blockIdx`, `blockDim` and `threadIdx` (the block's position in the grid, the number of threads per block, and the thread's position inside its block) and usually handles one element: i is blockIdx.x times blockDim.x plus threadIdx.x, so with 256-thread blocks, thread 5 of block 2 handles element 2 x 256 + 5 = 517.

```
__global__ void add(const float* x, const float* y, float* out, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;  // one element per thread
    if (i < n) out[i] = x[i] + y[i];
}

// host: 256 threads per block, enough blocks to cover n
int threads = 256;
int blocks = (n + threads - 1) / threads;
add<<<blocks, threads>>>(x, y, out, n);
```
*Thread-level CUDA: every thread computes one global index i and guards it with i < n.*

For vector add this is easy. For a matmul or a softmax it is not: you must stage tiles in **shared memory** (fast on-chip memory visible to one thread block), insert `__syncthreads()` barriers so threads do not read a tile before others finish writing it, and arrange accesses so a warp reads neighboring addresses (**coalescing**). NVIDIA's guide gives the cost of getting coalescing wrong. Memory moves in aligned 32-byte sectors, so if 32 threads each read a 4-byte float 32 or more bytes apart, every thread needs a sector of its own: the warp moves 32 x 32 = 1024 bytes to use 32 x 4 = 128, and 128 / 1024 is a 12.5% utilization.

Triton flips the model. The official docs describe it as a variant of SPMD (single program, multiple data) in which **programs, rather than threads, are blocked**. SPMD means many instances run the same code, each on its own piece of the data. You write code for one **program instance**, and that code operates on whole blocks (tiles) of values: `x = tl.load(ptrs)` (`tl` is the usual short name for the `triton.language` module, and `ptrs` is a block of addresses) loads, say, 1024 floats at once. The compiler decides how to spread those values across the threads of the program.

> **key:** CUDA: *scalar program, blocked threads*. Triton: *blocked program, scalar threads*. In Triton you think about which tile each program owns; the compiler thinks about which thread holds which element.

**Animation: Who owns which element: CUDA threads vs Triton programs**
1. CUDA view: 8 elements, 8 threads. Each thread runs the scalar program once and touches exactly one element, chosen by its own index arithmetic.
2. Triton view with BLOCK_SIZE = 4: two program instances. Program 0 owns elements 0 to 3 as one block; program 1 owns 4 to 7. Your code never mentions a thread.
3. Inside program 0 the compiler maps the block onto real threads (num_warps x 32 of them) and chooses a layout that keeps accesses coalesced. Simplified: real layouts give each thread several contiguous elements.

> **warn:** A Triton program instance is not one thread. It is closer to a CUDA thread block: one program becomes `num_warps` warps of 32 threads each, so with the default `num_warps=4` a single program runs on 128 threads.

The next figure lists jobs the Triton compiler takes over. Four of the names need a gloss.

- **Vectorization**: each thread moves several neighboring elements with one wide instruction, for example four floats in one 16-byte load.
- **Swizzling**: permuting which thread or which shared memory address each element maps to, so the threads of a warp do not collide in one shared memory bank. Shared memory is split into 32 banks, and two different addresses in the same bank are served one after the other.
- **Tensor cores**: units on each SM that multiply small matrix tiles in a single instruction.
- **Prefetching and asynchronous copies**: starting the loads for data needed later, as copies that run in the background while the threads compute.

**Animation: What you write vs what the compiler does**
1. You decide the tiling: which tile each program owns (program_id), which addresses it touches, and which lanes are valid (masks).
2. You hand block-level operations to the compiler. Its job, per the Triton docs, is scheduling the work inside each program.
3. The docs list what it does automatically: coalescing, thread swizzling, vectorization, shared memory allocation and synchronization. In CUDA these are all your job.
4. It also selects tensor core instructions and schedules prefetching and asynchronous copies. What it does not choose for you: tile sizes and launch settings, which you tune.

Some history. Philippe Tillet, Hsiang-Tsung Kung and David Cox introduced Triton at MAPL 2019 (the Machine Learning and Programming Languages workshop). It had three parts, all built around **tiles**, statically shaped multi-dimensional sub-arrays: a C-like language (Triton-C); an intermediate representation, the internal program form a compiler analyzes and optimizes, built on LLVM, the open-source compiler framework behind Clang; and a just-in-time compiler, one that compiles code when it is first run rather than ahead of time. On a GTX 1070 (a consumer NVIDIA GPU), Triton and cuBLAS 10.0 (NVIDIA's hand-tuned linear algebra library) were generally on par for matrix multiplication, both above 90% of the device's peak on certain tasks, though cuBLAS stayed faster on shallow transformer shapes. Today's Triton is embedded in Python: you decorate a function with `@triton.jit` (jit for just-in-time), and it is compiled for the GPU the first time you call it.

**Quiz:** A teammate moves a fused kernel from CUDA to Triton. Which of these do they still have to decide themselves in Triton?
A. Where to put __syncthreads() barriers between shared memory writes and reads
B. How large a tile each program instance processes and how the grid maps to tiles
C. Which thread in a warp loads which address so loads are coalesced
D. How much shared memory to allocate for staging operand tiles

*Answer:* B. How large a tile each program instance processes and how the grid maps to tiles. Tile sizes and the program-to-tile mapping are the programmer's job in Triton (often with the autotuner's help). Barriers, coalescing and shared memory allocation are listed in the Triton docs as things the compiler handles automatically.

**Quiz:** A Triton program loads a block of 1024 floats and is compiled with num_warps=4. How many hardware threads share that block?
A. 1, because Triton programs are single-threaded
B. 32, one warp
C. 128, so on average 8 values per thread
D. 1024, one per value

*Answer:* C. 128, so on average 8 values per thread. num_warps=4 means 4 x 32 = 128 threads cooperate on one program instance. The 1024 values are spread over them, 8 per thread on average. The single-threaded view is how you write the code, not how it runs.

## Lesson 2: Your first kernel: program_id, offsets and masks

Here is vector addition from the official Triton tutorial, lightly trimmed. Read it once, then we will run it by hand on a tiny input.

```
import torch
import triton
import triton.language as tl

@triton.jit
def add_kernel(x_ptr, y_ptr, out_ptr, n_elements,
               BLOCK_SIZE: tl.constexpr):
    pid = tl.program_id(axis=0)               # which program am I?
    block_start = pid * BLOCK_SIZE
    offsets = block_start + tl.arange(0, BLOCK_SIZE)
    mask = offsets < n_elements               # guard the ragged tail
    x = tl.load(x_ptr + offsets, mask=mask)
    y = tl.load(y_ptr + offsets, mask=mask)
    tl.store(out_ptr + offsets, x + y, mask=mask)

def add(x: torch.Tensor, y: torch.Tensor):
    out = torch.empty_like(x)
    n = out.numel()
    grid = lambda meta: (triton.cdiv(n, meta["BLOCK_SIZE"]),)
    add_kernel[grid](x, y, out, n, BLOCK_SIZE=1024)
    return out   # launch is asynchronous
```
*Adapted from the Triton vector-add tutorial. torch tensors passed to a jitted kernel become pointers to their first element.*

Four pieces of the API do all the work:

- `tl.program_id(axis)` returns this instance's index along axis 0, 1 or 2 of the launch grid (up to 3D, like CUDA).
- `tl.arange(start, end)` builds a block of consecutive integers in the half-open range [start, end), which includes start and excludes end, so `tl.arange(0, 4)` is 0, 1, 2, 3. The range length must be a power of two, and `BLOCK_SIZE` is marked `tl.constexpr` (constant expression: a value fixed when the kernel is compiled, not passed at run time) because it is used as a shape.
- `x_ptr + offsets` is a **block of pointers**, one per lane. A **lane** here is one position in the block, not a thread of a warp: lane k holds the address of element block_start + k.
- `tl.load` and `tl.store` take an optional boolean `mask` block; lanes where the mask is false are not loaded or stored. `tl.load` also takes an optional `other=` value that masked lanes receive instead of memory contents.

The launch `add_kernel[grid](...)` uses a grid that can be a tuple or a function of the meta-parameters (the `tl.constexpr` arguments such as `BLOCK_SIZE`, which the function reads from its `meta` dict). `triton.cdiv(n, BLOCK_SIZE)` is ceiling division: it computes (n + BLOCK_SIZE - 1) // BLOCK_SIZE, which rounds n / BLOCK_SIZE up, so the last program covers the leftover elements.

**Animation: N = 10, BLOCK_SIZE = 4: three programs**
1. cdiv(10, 4) = 3 programs. Together they cover 12 lanes, but only indices 0 to 9 exist. Indices 10 and 11 are out of bounds (oob).
2. Program 0: block_start = 0, offsets = 0, 1, 2, 3. All four satisfy offsets < 10, so the mask is all true.
3. Program 1: block_start = 4, offsets = 4 to 7. Mask all true again. Programs 0 and 1 run in parallel; neither knows about the other.
4. Program 2: offsets = 8, 9, 10, 11 and mask = T, T, F, F. Lanes 10 and 11 are switched off, so nothing reads or writes past the end of the arrays.

**Animation: Program 2 step by step (N = 10, BLOCK_SIZE = 4)**
1. The grid has 3 instances; this one received index 2.
2. Its tile starts 2 x 4 = 8 elements into the arrays.
3. tl.arange(0, 4) is [0, 1, 2, 3]; adding a scalar broadcasts it to every lane.
4. One comparison builds the whole mask block.
5. Masked loads: lanes 10 and 11 are not read. With no other= argument their values are undefined, which is fine here because the store is masked too.
6. The masked store writes only out[8] and out[9].

**Predict:** Someone writes grid = (n // BLOCK_SIZE,) instead of triton.cdiv. With N = 10 and BLOCK_SIZE = 4, what happens?

*Answer:* 10 // 4 = 2, so only programs 0 and 1 launch. Elements 8 and 9 are **never computed**: out[8] and out[9] keep whatever torch.empty_like left there (it allocates memory without clearing it). No error is raised, and the bug hides whenever N happens to be a multiple of the block size, which is exactly the case most quick tests use.

Now the tutorial's real size: N = 98432 with BLOCK_SIZE = 1024. That gives cdiv(98432, 1024) = 97 programs (98432 / 1024 = 96.125). The last program starts at offset 96 x 1024 = 98304 and covers lanes up to 99327; only 128 of its 1024 lanes are valid and 896 are masked. Across the whole launch, 896 of 99328 lanes (0.9%) do no work.

**Animation: Wasted lanes vs problem size**
1. With BLOCK_SIZE = 1024, a vector of 1025 elements needs 2 programs and wastes almost half the lanes. The waste is a sawtooth that shrinks as N grows.
2. With BLOCK_SIZE = 128 the tail is at most 127 lanes, so small vectors waste far less. Smaller blocks mean more programs, each with less work.
3. BLOCK_SIZE = 2048 on N = 1000 masks 1048 of 2048 lanes (51%). Masked lanes cost almost no memory traffic, but they occupy threads and registers.

> **warn:** `tl.load` with a mask but no `other=` leaves masked lanes **undefined**. That is safe only if those lanes never feed a result. Any reduction (sum, max) over a masked block needs `other=` set to the operation's neutral value: the value that leaves the result unchanged, 0 for a sum (x + 0 = x) and minus infinity for a max (max(x, -inf) = x).

> **tip:** No supported GPU? Every kernel in this course can run on a CPU in Triton's interpreter (`TRITON_INTERPRET=1`), one program instance at a time, on a Linux machine. Lesson 8 shows how, and what the interpreter cannot catch.

**Quiz:** Which version of the store line is a bug when N is not a multiple of BLOCK_SIZE?
A. tl.store(out_ptr + offsets, x + y, mask=mask)
B. tl.store(out_ptr + offsets, x + y, mask=offsets < n_elements)
C. tl.store(out_ptr + offsets, x + y)
D. None of them; tl.store never writes out of bounds

*Answer:* C. tl.store(out_ptr + offsets, x + y). Without a mask the last program writes all BLOCK_SIZE lanes, including addresses past the end of the output buffer. That corrupts neighboring memory or faults. The first two are the same mask written two ways.

**Quiz:** Why is BLOCK_SIZE declared as tl.constexpr instead of a normal int argument?
A. Because tl.arange needs a compile-time shape, so the value is baked into the compiled kernel
B. Because Python ints cannot be passed to GPU kernels
C. Because constexpr arguments are stored in shared memory
D. Because it makes the value changeable while the kernel runs

*Answer:* A. Because tl.arange needs a compile-time shape, so the value is baked into the compiled kernel. Block shapes must be known when the kernel is compiled. Triton includes constexpr values in the kernel's specialization key (the values its cache of compiled kernels is looked up by), so each distinct BLOCK_SIZE gets its own compiled binary. Ordinary ints like n_elements are passed at run time.

## Lesson 3: Fused softmax: one row per program, reductions on chip

Vector add is memory-bound and has nothing to fuse. Softmax is the classic fusion target. Row-wise, numerically stable softmax subtracts the row max, exponentiates, sums, and divides:

$$
y_j = \frac{e^{x_j - \max_k x_k}}{\sum_i e^{x_i - \max_k x_k}}
$$
*In words: each output is e to the (x_j minus the row max), over the sum of that term across the row. Subtracting the max multiplies top and bottom by e to the minus max, which cancels; every exponent is then at most 0, so exp stays at most 1 and cannot overflow.*

Written as five PyTorch ops on an $M \times N$ matrix ($M$ rows of $N$ values), every op reads its input from DRAM (the GPU's off-chip memory, the HBM of the fusion course) and writes its output back. The Triton tutorial counts each op: the row max reads $MN$ and writes $M$; subtracting it reads $MN + M$ and writes $MN$; exp reads $MN$ and writes $MN$; the row sum reads $MN$ and writes $M$; the divide reads $MN + M$ and writes $MN$.

In total that is **reads of $5MN + 2M$ elements and writes of $3MN + 2M$**, or $8MN + 4M$ moved. A fused kernel reads each row once and writes it once: $2MN$ elements in total. Since $M$ is tiny next to $MN$, the ratio is about $8MN / 2MN = 4$, a 4x reduction. In fp32 (32-bit floats) each element is 4 bytes.

**Animation: DRAM traffic for softmax, M = 4096, N = 1024 (fp32)**
1. Naive: 5MN + 2M = 20.98 million elements read, 3MN + 2M = 12.59 million written. In fp32 that is 134.3 MB of traffic.
2. Fused: read MN = 4.19 million, write 4.19 million, 33.6 MB in fp32. Ratio 33.57 / 8.39 = 4.0, the tutorial's expected speedup for a bandwidth-bound op.

The Triton design: give each program a whole row. If `BLOCK_SIZE` is at least the row length, the row fits in one block, the max and sum are computed on chip, and only the final result is stored. Since `tl.arange` needs a power of two, the host picks `BLOCK_SIZE = triton.next_power_of_2(n_cols)` and masks the padding.

```
@triton.jit
def softmax_kernel(out_ptr, in_ptr, in_row_stride, out_row_stride,
                   n_rows, n_cols, BLOCK_SIZE: tl.constexpr,
                   num_stages: tl.constexpr):
    row_start = tl.program_id(0)
    row_step = tl.num_programs(0)      # persistent: loop over rows
    for row_idx in tl.range(row_start, n_rows, row_step,
                            num_stages=num_stages):
        col = tl.arange(0, BLOCK_SIZE)
        mask = col < n_cols
        row = tl.load(in_ptr + row_idx * in_row_stride + col,
                      mask=mask, other=-float("inf"))
        z = row - tl.max(row, axis=0)    # reduction on chip
        num = tl.exp(z)
        den = tl.sum(num, axis=0)
        tl.store(out_ptr + row_idx * out_row_stride + col,
                 num / den, mask=mask)

# host side
BLOCK_SIZE = triton.next_power_of_2(n_cols)   # 781 gives 1024
```
*Condensed from the Triton fused-softmax tutorial. tl.max and tl.sum reduce a block along an axis without touching DRAM.*

**Animation: One row of 5 values in a block of 8**
1. n_cols = 5, so BLOCK_SIZE = next_power_of_2(5) = 8. Lanes 5 to 7 are padding and mask = col < 5 switches them off.
2. Load with other=-inf: masked lanes get minus infinity, the neutral value for max. tl.max returns 3.0, the true row max.
3. Subtract the max: z = -1.0, -2.0, -2.5, 0.0, -4.0. Padding stays at -inf.
4. exp(z): 0.3679, 0.1353, 0.0821, 1.0, 0.0183, and exp(-inf) = 0 in the padding, so the padding adds nothing to the sum 1.6036.
5. Divide by 1.6036: 0.2294, 0.0844, 0.0512, 0.6236, 0.0114 (sums to 1). The masked store writes only lanes 0 to 4.

**Predict:** Suppose the load used other=0.0 instead of -inf. For the same row [2.0, 1.0, 0.5, 3.0, -1.0], what goes wrong?

*Answer:* The max is still 3.0 (0 is smaller), but each padding lane now becomes exp(0 - 3) = 0.0498 instead of 0. The denominator grows from 1.6036 to 1.753, so the five real outputs sum to **0.9148** instead of 1. Worse, for an all-negative row the padded zeros become the max, so each padding lane adds exp(0) = 1 to the sum and can swamp the real terms. The neutral element must match the reduction: -inf for max, 0 for sum.

Two more ideas from the tutorial. First, **persistent programs**: instead of one program per row, the host launches about `NUM_SM x occupancy` programs (capped at `n_rows`), where `NUM_SM` is the GPU's number of SMs, and each loops over rows `pid, pid + num_programs, ...`. That is what persistent means: a fixed set of programs that stay on the GPU and work through all the rows, instead of one short-lived program per row.

Here **occupancy** means how many copies of this program fit on one SM at once. The tutorial computes it from the compiled kernel (the code below shows where each number comes from): registers per SM divided by (registers per thread times 32 threads per warp times `num_warps`), then lowered if shared memory runs out first. For example, with 65,536 registers per SM, 32 registers per thread and 8 warps, 65,536 / (32 x 32 x 8) = 8 programs per SM.

Second, `tl.range(..., num_stages=...)` asks the compiler to **software-pipeline** that loop: start the load for a later iteration before the current one finishes computing, so the next row's load overlaps the current row's math. Lesson 7 works through it.

```
from triton.runtime import driver

props = driver.active.utils.get_device_properties(DEVICE.index)
NUM_SM = props["multiprocessor_count"]
NUM_REGS = props["max_num_regs"]        # registers per block (64K, = per SM on recent GPUs)
SIZE_SMEM = props["max_shared_mem"]     # shared memory one block can opt into
WARP_SIZE = props["warpSize"]

# compile for these arguments without launching, then load the binary
kernel = softmax_kernel.warmup(y, x, x.stride(0), y.stride(0), n_rows, n_cols,
                               BLOCK_SIZE=BLOCK_SIZE, num_stages=num_stages,
                               num_warps=num_warps, grid=(1,))
kernel._init_handles()
n_regs = kernel.n_regs                  # registers per thread chosen by ptxas
size_smem = kernel.metadata.shared      # shared memory bytes per program

occupancy = NUM_REGS // (n_regs * WARP_SIZE * num_warps)
occupancy = min(occupancy, SIZE_SMEM // size_smem)
num_programs = min(NUM_SM * occupancy, n_rows)
kernel[(num_programs, 1, 1)](y, x, x.stride(0), y.stride(0),
                             n_rows, n_cols, BLOCK_SIZE, num_stages)
```
*From the fused-softmax tutorial (NVIDIA branch). warmup compiles without launching; n_regs is the register count per thread that the assembler (ptxas) chose, read when the binary is loaded.*

The tutorial tests on an irregular 1823 x 781 matrix: `next_power_of_2(781) = 1024`, so 243 lanes per row are masked, and the result matches `torch.softmax`. It also notes that `tl.exp` is fast but approximate, like CUDA's `__expf`, a fast hardware exponential that trades some accuracy for speed.

> **warn:** This design assumes a whole row fits in one block; the tutorial targets matrices whose rows fit in on-chip memory. For longer rows the program loops over the row in chunks. Lesson 4 builds that loop for layer norm. For softmax the same shape works as three passes (max, then the sum of exponentials, then normalize); the one-pass online softmax is derived in flashattention-3-4.

> **key:** Fusion in Triton is mostly a matter of keeping a tile in registers between operations. Load once, do every elementwise op and reduction on the block, store once.

**Quiz:** A softmax kernel computes the row sum with tl.sum on a block loaded with mask=col < n_cols and no other= argument. What is the most likely symptom?
A. A compile error, because masks require other=
B. Correct results, because masked lanes are always zero
C. Results that are wrong or NaN only when n_cols is not a power of two
D. Results that are wrong for every input

*Answer:* C. Results that are wrong or NaN only when n_cols is not a power of two. Without other= the masked lanes are undefined, and tl.sum adds them in. When n_cols is a power of two, BLOCK_SIZE equals n_cols and there are no masked lanes, so the bug hides in tests that use round sizes.

**Quiz:** Why does the fused softmax kernel move about 4x fewer bytes than the five-op PyTorch version?
A. Triton compresses data before writing it to DRAM
B. Intermediates (max, shifted values, exponentials, sums) stay in registers instead of round-tripping through DRAM
C. Triton uses fp16 automatically
D. The fused kernel skips the max subtraction

*Answer:* B. Intermediates (max, shifted values, exponentials, sums) stay in registers instead of round-tripping through DRAM. Each separate op reads its input from DRAM and writes its output back. Fusing keeps all intermediates on chip, leaving one read and one write of the matrix: 2MN instead of 8MN + 4M elements.

## Lesson 4: Long rows and backward passes: layer norm in Triton

Softmax fit each row in one block and only ran forward. **Layer norm** needs more. It normalizes each row to mean 0 and variance 1, then multiplies by a learned weight vector w and adds a bias vector b, one value per column.

Take one row x = 1, 2, ..., 10 with w = 1 and b = 0. Its mean is 5.5 and its variance (the mean squared distance from the mean) is 8.25, so x = 1 becomes (1 - 5.5) x 0.3482 = -1.5667, where 0.3482 = 1 / sqrt(8.25) is one over the standard deviation. Triton's layer-norm tutorial teaches three things this course has not: a reduction over a row that need not fit in one block, a backward pass, and many programs adding into one output.

$$
y = \frac{x - \mathrm{E}[x]}{\sqrt{\mathrm{Var}(x) + \epsilon}} \odot w + b \qquad \text{rstd} = \frac{1}{\sqrt{\mathrm{Var}(x) + \epsilon}}
$$
*In words: subtract the row mean, divide by the standard deviation, then scale by w and shift by b elementwise. Epsilon is a small constant (1e-5 here) that keeps the division safe; rstd is the reciprocal standard deviation the kernel saves.*

The forward kernel gives each program one row but walks it in `BLOCK_SIZE` chunks, so nothing assumes the row fits in one block. It makes three passes. Pass 1 adds every chunk into a block of per-lane running sums and folds them with `tl.sum` into the mean. Pass 2 does the same for squared deviations from that mean. Pass 3 normalizes, scales, shifts and stores. Along the way it stores the row's mean and rstd into two small arrays, because backward needs both.

```
@triton.jit
def _layer_norm_fwd_fused(X, Y, W, B, Mean, Rstd, stride, N, eps,
                          BLOCK_SIZE: tl.constexpr):
    row = tl.program_id(0)                 # one program per row
    Y += row * stride
    X += row * stride
    _mean = tl.zeros([BLOCK_SIZE], dtype=tl.float32)
    for off in range(0, N, BLOCK_SIZE):    # pass 1: sum, chunk by chunk
        cols = off + tl.arange(0, BLOCK_SIZE)
        a = tl.load(X + cols, mask=cols < N, other=0.).to(tl.float32)
        _mean += a
    mean = tl.sum(_mean, axis=0) / N
    _var = tl.zeros([BLOCK_SIZE], dtype=tl.float32)
    for off in range(0, N, BLOCK_SIZE):    # pass 2: squared deviations
        cols = off + tl.arange(0, BLOCK_SIZE)
        x = tl.load(X + cols, mask=cols < N, other=0.).to(tl.float32)
        x = tl.where(cols < N, x - mean, 0.)
        _var += x * x
    var = tl.sum(_var, axis=0) / N
    rstd = 1 / tl.sqrt(var + eps)
    tl.store(Mean + row, mean)             # saved for backward
    tl.store(Rstd + row, rstd)
    for off in range(0, N, BLOCK_SIZE):    # pass 3: normalize, scale, shift
        cols = off + tl.arange(0, BLOCK_SIZE)
        mask = cols < N
        w = tl.load(W + cols, mask=mask)
        b = tl.load(B + cols, mask=mask)
        x = tl.load(X + cols, mask=mask, other=0.).to(tl.float32)
        tl.store(Y + cols, (x - mean) * rstd * w + b, mask=mask)
```
*The forward kernel from Triton's layer-norm tutorial, comments added. Statistics are accumulated in fp32 even when x is fp16.*

**Animation: Pass 1 over a row of 10 with BLOCK_SIZE = 4**
1. One program owns the whole row, but only 4 lanes at a time. The accumulator _mean is a block of 4 running sums, one per lane, starting at zero.
2. off = 0: lanes load x[0..3] = 1, 2, 3, 4 and add them into _mean.
3. off = 4: lanes load 5, 6, 7, 8. Lane k now holds x[k] + x[k + 4]: 6, 8, 10, 12.
4. off = 8: cols 8 to 11, mask T, T, F, F. other=0 makes the two padded lanes add nothing: _mean = 15, 18, 10, 12.
5. tl.sum folds the lanes: 55, so mean = 5.5. Pass 2 repeats the loop on (x - 5.5) squared: 82.5 / 10 = variance 8.25, rstd = 0.3482.

> **warn:** In pass 2, masked lanes load 0, but 0 - mean is not neutral: here it is -5.5, which squares to 30.25. Without the `tl.where(cols < N, x - mean, 0.)` the two padded lanes would add 60.5, and the variance would come out (82.5 + 60.5) / 10 = 14.3 instead of 8.25. A neutral `other=` value protects only the first operation applied to it.

**Predict:** Pass 2 re-reads the row. Why not compute the variance in one pass, as the mean of x squared minus the squared mean?

*Answer:* Because in floating point that subtracts two huge, nearly equal numbers. A script with 4096 fp32 values near 10,000 with spread 1 (true variance 1.00586), accumulated in a 1024-lane block like the kernel's, got **-8.0** from the one-pass formula and **1.00586** from two passes. The mean of x squared is about 10^8, where neighboring fp32 values are 8 apart, so the answer is lost in rounding. Two passes subtract the mean first, while values are small.

How big are the chunks in practice? The tutorial's wrapper sets `BLOCK_SIZE = min(65536 // x.element_size(), next_power_of_2(N))` and raises an error if N is larger, so each loop runs once for rows up to 64 KB. It also picks `num_warps = min(max(BLOCK_SIZE // 256, 1), 8)`. The loop form is what lets the same kernel run with a smaller block, at a cost: the code loads each element of x three times, once per pass. Whether the second and third loads reach HBM depends on whether the row is still in L1 or L2. Kernel-fusion's one-kernel count (read x once, write y once: 134.2 MB on its 8192 x 4096 BF16 tensor) assumes it is; a row evicted between passes pays for x up to three times.

**Backward.** Write $\hat{x}$ for the normalized row (before w and b) and $\nabla_y$ for the gradient arriving from the next layer. The tutorial gives the vector-Jacobian products (the gradients of the loss with respect to each input), with $c_1$ and $c_2$ two per-row scalars:

$$
\nabla_x = \text{rstd} \cdot \big(\nabla_y \odot w - c_1 \hat{x} - c_2\big),\quad c_1 = \tfrac{1}{N}\,\hat{x} \cdot (\nabla_y \odot w),\quad c_2 = \tfrac{1}{N}\,\nabla_y \cdot w \qquad \nabla_w = \sum_{\text{rows}} \nabla_y \odot \hat{x},\quad \nabla_b = \sum_{\text{rows}} \nabla_y
$$
*In words: dx for a row needs only that row (its two dot products and its saved mean and rstd). dw and db add one contribution per row, over every row of the batch.*

That last sum is the hard part. With one program per row, dx is local, but all M programs must add into the same two N-long vectors. The simplest fix, `tl.atomic_add` (an indivisible read-add-write on one address) from every program, makes every program fight over the same N addresses, and the order of the float additions changes from run to run, so the result is not bitwise reproducible (deterministic-inference explains why that matters). In a script, adding the same 8 fp32 values forward and backward gave -0.46338162 and -0.46338153.

The tutorial instead spreads the rows over `GROUP_SIZE_M` partial buffers, to cut contention rather than to make the sum reproducible: row r adds into buffer r % GROUP_SIZE_M, guarded by its own lock. `tl.atomic_cas(Lock, 0, 1)` (compare-and-swap: write 1 only if the value is 0, return the old value) spins until this program owns the lock. The first writer of each buffer stores, later ones load, add and store, then `tl.atomic_xchg(Lock, 0)` releases it. A second small kernel sums the buffers per column. The tutorial notes the buffers stay in L2, and uses 64 buffers, 96 if N is at most 8192, 128 if at most 4096, 256 if at most 1024.

```
row = tl.program_id(0)
cols = tl.arange(0, BLOCK_SIZE_N)          # backward holds the whole row
mask = cols < N
lock_id = row % GROUP_SIZE_M               # which partial buffer
Lock += lock_id
Count = Lock + GROUP_SIZE_M                # "buffer already written" flag
DW = DW + lock_id * N + cols
DB = DB + lock_id * N + cols
# ... load x, dy, w, mean, rstd; compute xhat, c1, c2; store dx ...
partial_dw = (dy * xhat).to(w.dtype)
partial_db = (dy).to(w.dtype)
while tl.atomic_cas(Lock, 0, 1) == 1:      # spin until we take the lock
    pass
count = tl.load(Count)
if count == 0:                             # first writer: plain store
    tl.atomic_xchg(Count, 1)
else:                                      # later writers: add
    partial_dw += tl.load(DW, mask=mask)
    partial_db += tl.load(DB, mask=mask)
tl.store(DW, partial_dw, mask=mask)
tl.store(DB, partial_db, mask=mask)
tl.debug_barrier()                         # all threads done storing
tl.atomic_xchg(Lock, 0)                    # release
```
*Stage 1 of the tutorial's backward (_layer_norm_bwd_dx_fused), trimmed. tl.atomic_cas and tl.atomic_xchg both default to acquire-release ordering at GPU scope, so stores made before the releasing xchg are visible to the next program whose cas takes the lock.*

**Animation: dw for 8 rows through 2 partial buffers (N = 4)**
1. Row 0 (lock_id = 0 % 2 = 0) takes lock 0, sees count 0 and stores its dy times xhat without adding. Script-computed values, rounded to 2 decimals.
2. Row 1 maps to buffer 1 (1 % 2) and takes lock 1, so it never waits for row 0. Buffer 1 starts with row 1's contribution.
3. Rows 2 and 3 arrive. Each takes its buffer's lock, loads the partial sum, adds its own row and stores it back.
4. Rows 4 and 5 do the same. Only programs that share a buffer ever wait for each other, so more buffers mean less waiting.
5. After rows 6 and 7, buffer 0 holds the sum over rows 0, 2, 4, 6 and buffer 1 over rows 1, 3, 5, 7. Simplified: on a GPU the rows take the locks in no fixed order, so dw is still not bitwise reproducible; a deterministic version gives each row its own slot and adds them in a fixed order.
6. Stage 2, a second kernel, sums the buffers column by column: dw = -0.46, -4.24, 1.47, 1.77, equal to the NumPy sum over all 8 rows. Column 1's shown values add to -4.25 only because each is rounded: -3.386 - 0.858 = -4.244.

> **key:** Reduce across programs in two stages: many lock-guarded partial buffers so programs rarely wait, then a tiny second kernel that adds the partials. Per-row work (dx) stays local and never touches a lock.

**Quiz:** In the tutorial's backward, what is the Count array (the second half of the lock buffer) for?
A. It counts how many rows have finished so the last program can run stage 2
B. It stores the number of columns each program processed
C. It tells tl.atomic_cas which value to compare against
D. It records whether a partial buffer has been written yet, so the first writer stores instead of adding to uninitialized memory

*Answer:* D. It records whether a partial buffer has been written yet, so the first writer stores instead of adding to uninitialized memory. The partial buffers are allocated with torch.zeros in the wrapper, but the kernel does not rely on that: the first program to take each lock sees count 0, stores its partial sums directly and sets count to 1. Every later program loads the partial sum and adds. Stage 2 is a separate kernel launch, not triggered by a counter.

**Quiz:** You raise GROUP_SIZE_M from 64 to 1024 for a batch of 4096 rows. What changes?
A. Fewer rows share each lock, so less spinning, but the partial buffers take 16x more memory and stage 2 has 16x more rows to add
B. Nothing, because GROUP_SIZE_M only affects stage 2
C. dx becomes inaccurate because each program sees fewer rows
D. The kernel deadlocks because there are more locks than programs

*Answer:* A. Fewer rows share each lock, so less spinning, but the partial buffers take 16x more memory and stage 2 has 16x more rows to add. With 64 buffers, 64 rows share each lock; with 1024, only 4 do, so contention drops. The cost is GROUP_SIZE_M x N partial values for dw and as many for db, all of which stage 2 must read and sum. dx is computed per row and is unaffected.

## Lesson 5: Randomness in a kernel: seeded dropout with tl.rand

Recall dropout from the kernel fusion course: zero each element with probability p and divide the survivors by 1 - p. Backward must zero the same elements, so the fused chain also wrote a 1-byte **keep mask** per element: on the 8192 x 4096 BF16 example that is 5N bytes, 167.8 MB, of which 33.6 MB is the mask.

Triton's low-memory dropout tutorial removes the mask. Its only state is a single int32 **seed**.

The tool is `tl.rand(seed, offsets)`: given a scalar seed and a block of int32 offsets, it returns a block of float32 values uniform in [0, 1). Each value depends only on the seed and that element's offset. Call it again with the same seed and offsets, in forward, in backward, or in a recomputed forward under activation checkpointing (dropping activations in forward and recomputing them during backward to save memory), and you get the same numbers. The tutorial points out that this also sidesteps the RNG state juggling that checkpointing otherwise needs.

```
@triton.jit
def _seeded_dropout(x_ptr, output_ptr, n_elements, p, seed,
                    BLOCK_SIZE: tl.constexpr):
    pid = tl.program_id(axis=0)
    block_start = pid * BLOCK_SIZE
    offsets = block_start + tl.arange(0, BLOCK_SIZE)
    mask = offsets < n_elements
    x = tl.load(x_ptr + offsets, mask=mask)
    random = tl.rand(seed, offsets)        # one uniform float per element
    x_keep = random > p
    output = tl.where(x_keep, x / (1 - p), 0.0)
    tl.store(output_ptr + offsets, output, mask=mask)

# same seed, same mask: backward calls it again instead of reading a mask
out = seeded_dropout(x, p=0.5, seed=123)
```
*The seeded dropout kernel from Triton's tutorial. Compare with lesson 2's vector add: the only new line is tl.rand.*

How can thousands of programs draw random numbers with no shared state? A conventional generator keeps a state that advances one step per number, so parallel threads would have to share or split it. Triton uses **Philox** (Salmon, Moraes, Dror and Shaw, 2011), a **counter-based** generator: output number i is a fixed scrambling function of a key and the counter i, so any lane can compute its own number directly.

In Triton's `random.py` the offset becomes the counter (low 32 bits, and high 32 bits for 64-bit offsets) and the seed becomes the key. Ten rounds (the default) mix the four 32-bit counter words with multiply-high and XOR steps, adding constants to the key each round. `tl.rand` takes the first word, treats it as a signed int32, flips negatives with bitwise NOT and scales by 4.6566127342e-10, just under $2^{-31}$, so the result stays below 1.

**Animation: One block of 8 offsets, seed = 123, p = 0.5**
1. Program 0 with BLOCK_SIZE = 8 holds offsets 0 to 7 and the tutorial's input values (rounded to 3 decimals). No mask tensor exists anywhere in memory.
2. tl.rand(123, offsets) computes one uniform float per lane from (seed, offset) alone. Values from a NumPy port of Triton's random.py.
3. keep = random > p. Only lanes 1 and 5 exceed 0.5, so they survive; the other six are dropped.
4. Survivors are divided by 1 - p = 0.5: -0.479 and -1.430; dropped lanes are 0. These match the tutorial's printed output for seed 123, and running it again with seed 123 gives the same mask.

```
import numpy as np

M32 = 0xFFFFFFFF
def umulhi(a, b): return (a * b) >> 32 & M32         # high 32 bits of a 64-bit product

def philox(seed, c0, c1=0, c2=0, c3=0, n_rounds=10):   # Philox-4x32, as in random.py
    k0, k1 = seed & M32, seed >> 32 & M32             # the seed is the key
    for _ in range(n_rounds):
        _c0, _c2 = c0, c2
        c0 = umulhi(0xCD9E8D57, _c2) ^ c1 ^ k0
        c2 = umulhi(0xD2511F53, _c0) ^ c3 ^ k1
        c1 = 0xCD9E8D57 * _c2 & M32
        c3 = 0xD2511F53 * _c0 & M32
        k0 = k0 + 0x9E3779B9 & M32                    # bump the key each round
        k1 = k1 + 0xBB67AE85 & M32
    return c0

def rand(seed, offset):                               # tl.rand for one offset
    x = np.uint32(philox(seed, offset)).view(np.int32)
    x = ~x if x < 0 else x
    return np.float32(x) * np.float32(4.6566127342e-10)

print([round(float(rand(123, i)), 4) for i in range(8)])
# [0.1339, 0.7207, 0.3446, 0.2375, 0.4584, 0.7887, 0.0447, 0.3794]
```
*A NumPy port of tl.rand from Triton's random.py, which runs without a GPU. It reproduces the tutorial's published table exactly: kept positions 1, 5, 8, 9 for seed 123 and 2, 3, 5, 6 for seed 512.*

**Animation: Fused chain on 8192 x 4096 BF16: mask vs seed**
1. kernel-fusion's fused chain with a stored mask: read x (67.1 MB), write y (67.1 MB), write the 1-byte mask (33.6 MB). 5N = 167.8 MB.
2. Seeded: the mask is regenerated from one int32 seed, so its write disappears. 4N = 134.2 MB, 20% less, and backward skips the 33.6 MB mask read too.

> **warn:** A classic bug. **Same seed, same mask**: two dropout layers with equal shapes and one seed drop exactly the same elements, and so do two training steps, so give every layer and step its own seed.

**Predict:** A kernel calls tl.rand(123, tl.arange(0, 4)) in every program instead of using the global offsets. What does program 1 (elements 4 to 7) draw?

*Answer:* It draws **0.1339, 0.7207, 0.3446, 0.2375**, the same numbers as program 0, because the counter is the lane index 0 to 3 in both. With the global offsets 4 to 7 it would draw 0.4584, 0.7887, 0.0447, 0.3794. Nothing crashes and the overall keep rate still looks right, but the mask repeats every BLOCK_SIZE elements: always pass global offsets, never lane indices.

A quick sanity check worth copying into your tests: in the NumPy port, 20,000 draws for one seed had a mean of about 0.50, and with p = 0.1 the kept fraction was about 0.90. If you need several random streams per element, the source notes that `tl.randint4x` (four 32-bit words per call) is likely faster than calling `tl.randint` four times.

> **key:** Counter-based RNG turns randomness into a pure function of (seed, offset). That is what lets a kernel regenerate a dropout mask in backward instead of storing it, and lets every lane draw independently with no shared state.

**Quiz:** A training script uses seeded dropout and passes the same seed to forward and backward of a layer. Between them, someone changes BLOCK_SIZE for the backward launch from 1024 to 512. Is the regenerated mask still correct?
A. No, the mask depends on which program generated each element
B. Yes, because each value depends only on the seed and the global element offset, not on how elements are grouped into programs
C. Only if the number of programs stays the same
D. No, Philox state advances once per program

*Answer:* B. Yes, because each value depends only on the seed and the global element offset, not on how elements are grouped into programs. tl.rand(seed, offsets) is a function of the seed and each element's global offset. Changing BLOCK_SIZE regroups the elements into different programs but leaves every offset, and so every random value, unchanged. That holds as long as offsets are global indices, not lane indices.

**Quiz:** Two dropout layers in one step are both called with seed = 7, but the second layer's tensor is twice as long. What happens?
A. The first half of the second layer's mask repeats the first layer's mask
B. The masks are independent because the two tensors have different lengths
C. The masks are independent because each layer is a separate kernel launch
D. The second call raises an error because the seed was already used

*Answer:* A. The first half of the second layer's mask repeats the first layer's mask. tl.rand depends only on the seed and each element's global offset. Offsets 0 to N - 1 exist in both tensors, so the second layer drops exactly the same positions there as the first; only its second half is new. Derive a distinct seed per layer and per step (for example from a step counter and a layer index).

## Lesson 6: Tiled matmul: 2D pointer blocks, tl.dot and grouped ordering

Matrix multiplication is where the blocked model pays off most. Write it as $C = AB$ with A of shape M x K and B of shape K x N, so C is M x N and each output is a sum of K products along the shared inner dimension K. Each program computes one `BLOCK_SIZE_M x BLOCK_SIZE_N` tile of C, walking along K in steps of `BLOCK_SIZE_K`: load a tile of A, load a tile of B, multiply-accumulate with `tl.dot`, repeat. The Triton tutorial calls this kernel performance on par with cuBLAS for fp16 (16-bit floats).

The hard part is addressing. For a 2D tensor with strides, element (i, j) lives at a base pointer plus row and column offsets. Triton builds a whole tile of addresses with NumPy-style broadcasting: a column of row offsets `[:, None]` plus a row of column offsets `[None, :]` gives a 2D block of pointers. `[:, None]` adds a size-1 axis, turning a block of row offsets into a column; `[None, :]` turns column offsets into a row. Adding a column of 2 values to a row of 3 values broadcasts both to a 2 x 3 grid in which entry (r, c) is column value r plus row value c.

$$
\&X[i, j] = X + i \cdot s_0 + j \cdot s_1 \qquad \text{ptrs} = X + r[:, \text{None}] \cdot s_0 + c[\text{None}, :] \cdot s_1
$$
*In words: element (i, j) sits at base pointer X plus i times s0 plus j times s1, where s0 and s1 are the strides (elements to skip per row and per column, from tensor.stride()); a row-major M x K matrix has strides (K, 1). The second form does it for whole blocks of rows r and columns c.*

```
pid = tl.program_id(axis=0)
num_pid_m = tl.cdiv(M, BLOCK_SIZE_M)
num_pid_n = tl.cdiv(N, BLOCK_SIZE_N)
num_pid_in_group = GROUP_SIZE_M * num_pid_n
group_id = pid // num_pid_in_group
first_pid_m = group_id * GROUP_SIZE_M
group_size_m = min(num_pid_m - first_pid_m, GROUP_SIZE_M)
pid_m = first_pid_m + ((pid % num_pid_in_group) % group_size_m)
pid_n = (pid % num_pid_in_group) // group_size_m

offs_am = (pid_m * BLOCK_SIZE_M + tl.arange(0, BLOCK_SIZE_M)) % M
offs_bn = (pid_n * BLOCK_SIZE_N + tl.arange(0, BLOCK_SIZE_N)) % N
offs_k = tl.arange(0, BLOCK_SIZE_K)
a_ptrs = a_ptr + offs_am[:, None] * stride_am + offs_k[None, :] * stride_ak
b_ptrs = b_ptr + offs_k[:, None] * stride_bk + offs_bn[None, :] * stride_bn

acc = tl.zeros((BLOCK_SIZE_M, BLOCK_SIZE_N), dtype=tl.float32)
for k in range(0, tl.cdiv(K, BLOCK_SIZE_K)):
    a = tl.load(a_ptrs, mask=offs_k[None, :] < K - k * BLOCK_SIZE_K, other=0.0)
    b = tl.load(b_ptrs, mask=offs_k[:, None] < K - k * BLOCK_SIZE_K, other=0.0)
    acc = tl.dot(a, b, acc)
    a_ptrs += BLOCK_SIZE_K * stride_ak
    b_ptrs += BLOCK_SIZE_K * stride_bk

offs_cm = pid_m * BLOCK_SIZE_M + tl.arange(0, BLOCK_SIZE_M)
offs_cn = pid_n * BLOCK_SIZE_N + tl.arange(0, BLOCK_SIZE_N)
c_ptrs = c_ptr + stride_cm * offs_cm[:, None] + stride_cn * offs_cn[None, :]
c_mask = (offs_cm[:, None] < M) & (offs_cn[None, :] < N)
tl.store(c_ptrs, acc.to(tl.float16), mask=c_mask)
```
*The body of the Triton matmul tutorial kernel (autotune decorator and signature omitted). Accumulation is in fp32; the result is cast to fp16 at the end.*

Edges are handled two ways. Along M and N, offsets wrap with `% M` and `% N`, so an edge tile computes some garbage rows that the final store mask drops. For M = 300 and BLOCK_SIZE_M = 128 there are 3 row tiles; the last covers rows 256 to 383, and `% 300` maps them to 256 to 299 followed by 0 to 83. Along K, garbage would corrupt the sum, so the loads are masked with `other=0.0`: zeros add nothing to a dot product.

**Animation: K loop with K = 100, BLOCK_SIZE_K = 32**
1. cdiv(100, 32) = 4 iterations. On k = 0 the bound K - 0 x 32 is 100, so all 32 lanes of offs_k (0 to 31) are valid.
2. tl.dot multiplies the two tiles on tensor cores where available and adds into acc.
3. Pointers advance by BLOCK_SIZE_K columns of A and rows of B. Iterations k = 1 and 2 have bounds 68 and 36: still all 32 lanes valid.
4. k = 3: bound 100 - 96 = 4, so only offs_k 0 to 3 load real data. Lanes 4 to 31 read as 0.0 and contribute nothing.

Now performance. Programs run in **waves**: the GPU has room for only so many programs at once (a few per SM), so the first batch runs and the next starts as slots free up. Blocks of A and B loaded by one program can be reused from the GPU's **L2 cache** (the cache shared by all SMs, in front of HBM) by other programs running at the same time. So the order in which program ids map to C tiles matters. The plain row-major order (`pid_m = pid // num_pid_n`, `pid_n = pid % num_pid_n`, where `num_pid_n = cdiv(N, BLOCK_SIZE_N)` is the number of tile columns) sweeps across a full row of C before moving down. The tutorial's **grouped ordering** instead walks down `GROUP_SIZE_M` rows of tiles before moving to the next column.

Why order matters: to compute one C tile, a program reads a **row-panel** of A (its `BLOCK_SIZE_M` rows across all of K) and a **column-panel** of B (its `BLOCK_SIZE_N` columns across all of K). Programs that share a panel can share the L2 copy. In the next figure K is 9 blocks long, so each panel is 9 blocks.

**Animation: Launch order of C tiles, 9 x 9 tiles**
1. Row-major: each cell shows the pid that computes that tile. The first 9 programs (highlighted) cover all of row 0. They need 1 row-panel of A and all 9 column-panels of B.
2. Grouped with GROUP_SIZE_M = 3, computed with the tutorial's formula. pids 0, 1, 2 go down column 0, then 3, 4, 5 down column 1, and so on.
3. The first 9 programs now form a 3 x 3 square. They need only 3 row-panels of A and 3 column-panels of B.

**Animation: Blocks loaded so far (each panel = 9 blocks)**
1. After 9 programs: row-major needs 1 A panel + 9 B panels = 90 blocks; grouped needs 3 + 3 panels = 54 blocks. These are the tutorial's numbers.
2. After 18 programs: row-major 2 + 9 panels = 99 blocks, grouped 3 + 6 panels = 81. Simplified model: counts distinct blocks, assumes they stay in L2.
3. After 27 programs both have touched 3 + 9 panels = 108 blocks. The gain is about reuse while blocks are still cached, which is why the order within a wave matters.

The tutorial reports that this reordering alone can improve performance by more than 10% on some hardware, for example from 220 to 245 TFLOPS (trillion floating point operations per second) on an A100. Notice that it costs nothing: it is a few integer operations on `pid` at the top of the kernel.

**Tensor descriptors.** Instead of building pointer blocks by hand, you can describe the whole tensor once with `tl.make_tensor_descriptor(base, shape, strides, block_shape)` and then `load` or `store` a tile at an element offset. Out-of-bounds reads are filled with zeros and out-of-bounds writes are ignored, so the masks disappear. On NVIDIA GPUs with a Tensor Memory Accelerator (TMA), a copy engine added in the Hopper generation that moves whole tiles between global and shared memory without threads computing each address, these loads use that hardware. Older Triton code used **block pointers** (`tl.make_block_ptr` and `tl.advance`); on the current main branch those raise an error saying they were removed in favor of tensor descriptors.

```
@triton.jit
def matmul_desc_kernel(a_ptr, b_ptr, c_ptr, M, N, K,
                       BLOCK_M: tl.constexpr, BLOCK_N: tl.constexpr,
                       BLOCK_K: tl.constexpr):
    pid_m = tl.program_id(0)
    pid_n = tl.program_id(1)
    a_desc = tl.make_tensor_descriptor(a_ptr, shape=[M, K], strides=[K, 1],
                                       block_shape=[BLOCK_M, BLOCK_K])
    b_desc = tl.make_tensor_descriptor(b_ptr, shape=[K, N], strides=[N, 1],
                                       block_shape=[BLOCK_K, BLOCK_N])
    c_desc = tl.make_tensor_descriptor(c_ptr, shape=[M, N], strides=[N, 1],
                                       block_shape=[BLOCK_M, BLOCK_N])
    acc = tl.zeros((BLOCK_M, BLOCK_N), dtype=tl.float32)
    for k in range(0, tl.cdiv(K, BLOCK_K)):
        a = a_desc.load([pid_m * BLOCK_M, k * BLOCK_K])   # out of bounds reads as 0
        b = b_desc.load([k * BLOCK_K, pid_n * BLOCK_N])
        acc = tl.dot(a, b, acc)
    c_desc.store([pid_m * BLOCK_M, pid_n * BLOCK_N], acc.to(tl.float16))

# host: device-side descriptors need a scratch allocator
triton.set_allocator(lambda size, alignment, stream:
                     torch.empty(size, device="cuda", dtype=torch.int8))
```
*Same matmul with tensor descriptors (simple 2D grid, no grouping). The base must be 16-byte aligned, leading strides multiples of 16 bytes (here K and N multiples of 8 in fp16) and the last dimension contiguous; the docs currently support 2D to 5D tensors.*

> **tip:** `tl.dot(a, b, acc)` adds into an fp32 accumulator. For fp32 inputs on NVIDIA GPUs with tensor cores the default `input_precision` is `"tf32"`: TensorFloat-32, a tensor core format that keeps fp32's 8 exponent bits but only 10 mantissa bits, so products are faster but carry about 3 significant decimal digits instead of about 7. Pass `input_precision="ieee"` (fp32 as the IEEE 754 standard defines it) if you need full fp32 products.

**What tl.dot accepts.** The language reference says both blocks must be 2D (or 3D, where the first dimension is a batch) with matching inner dimensions. Inputs may be int8, float8_e5m2, float16, bfloat16 or float32, and the accumulator float16, float32 or int32. On the current main branch the NVIDIA backend also checks a minimum shape: K must be at least 16 for 16-bit inputs, 32 for 8-bit and 8 for 32-bit, while M and N may be small because the compiler pads them for the tensor cores. The reference also warns that TF32 may truncate fp32 inputs without rounding, which can bias results.

**Persistent matmul.** The softmax lesson's persistent loop applies here too. Triton's persistent-matmul tutorial launches `min(NUM_SMS, number of tiles)` programs, where `NUM_SMS` is the SM count from `torch.cuda.get_device_properties`, and each program loops `for tile_id in tl.range(start_pid, num_tiles, NUM_SMS)`, mapping each tile id to (pid_m, pid_n) with the same grouped ordering. The same tutorial adds TMA and warp-specialized variants (warps given separate jobs, some loading tiles while others compute); those mechanisms are taught in cutlass-cute.

**Animation: 12 C tiles: one program each vs 4 persistent programs**
1. Ordinary launch: 12 programs, one per tile. Each program starts, computes its tile and exits; the hardware schedules them in waves.
2. Persistent with NUM_SMS = 4: only 4 programs. Program 0 runs tl.range(0, 12, 4) and computes tiles 0, 4 and 8; program 1 computes 1, 5 and 9, and so on.
3. Each program stays resident for the whole matmul and pays its startup cost once. Simplified: real code maps each tile id through grouped ordering, so a program's tiles are not adjacent in C.

**Quiz:** In the grouped-ordering code, what ordering do you get with GROUP_SIZE_M = 1?
A. Column-major: tiles go down each column of C first
B. Plain row-major: pid_m = pid // num_pid_n and pid_n = pid % num_pid_n
C. A random permutation of tiles
D. Every program computes tile (0, 0)

*Answer:* B. Plain row-major: pid_m = pid // num_pid_n and pid_n = pid % num_pid_n. With G = 1, num_pid_in_group = num_pid_n, so group_id = pid // num_pid_n becomes pid_m and pid_n = pid % num_pid_n. Each group is one full row of tiles: exactly row-major order.

**Quiz:** A colleague removes other=0.0 from the A and B loads in the K loop because "the C store is masked anyway". When does this break?
A. Never, the store mask covers it
B. Only when M is not a multiple of BLOCK_SIZE_M
C. When K is not a multiple of BLOCK_SIZE_K, because undefined values in the last K tile get summed into every output
D. Only on AMD GPUs

*Answer:* C. When K is not a multiple of BLOCK_SIZE_K, because undefined values in the last K tile get summed into every output. The store mask only drops rows and columns outside C. Garbage in the K dimension is not outside C: it is multiplied and accumulated into valid outputs. Masked K lanes must load 0.0, the neutral element of the sum in the dot product.

## Lesson 7: Autotuning, num_warps, num_stages and when to use Triton

A Triton kernel has two kinds of knobs. **Meta-parameters** are your `tl.constexpr` arguments, such as `BLOCK_SIZE_M` or `GROUP_SIZE_M`. **Compilation options** tell the compiler how to build each program: `num_warps` (how many warps of 32 threads run one program) and `num_stages` (how many stages to use when software-pipelining loops). The best values depend on the GPU and the problem shape, so Triton ships an autotuner.

`triton.Config(kwargs, num_warps=4, num_stages=3, ...)` bundles one candidate: its docs give those defaults, note that `num_warps=8` means 8 x 32 = 256 threads per program, and say `num_stages` is mostly useful for matmul on SM80+ GPUs. SM80 means compute capability 8.0, NVIDIA's version number for the Ampere generation (the A100), and the plus means Ampere and newer. `@triton.autotune(configs=..., key=[...])` benchmarks every config the first time it sees a new combination of the `key` arguments, then reuses the winner.

```
@triton.autotune(
    configs=[
        triton.Config({"BLOCK_SIZE_M": 128, "BLOCK_SIZE_N": 256, "BLOCK_SIZE_K": 64,
                       "GROUP_SIZE_M": 8}, num_stages=3, num_warps=8),
        triton.Config({"BLOCK_SIZE_M": 128, "BLOCK_SIZE_N": 128, "BLOCK_SIZE_K": 32,
                       "GROUP_SIZE_M": 8}, num_stages=4, num_warps=4),
        triton.Config({"BLOCK_SIZE_M": 64, "BLOCK_SIZE_N": 32, "BLOCK_SIZE_K": 32,
                       "GROUP_SIZE_M": 8}, num_stages=5, num_warps=2),
    ],
    key=["M", "N", "K"],   # re-benchmark when any of these change
)
@triton.jit
def matmul_kernel(a_ptr, b_ptr, c_ptr, M, N, K,
                  stride_am, stride_ak, stride_bk, stride_bn,
                  stride_cm, stride_cn,
                  BLOCK_SIZE_M: tl.constexpr, BLOCK_SIZE_N: tl.constexpr,
                  BLOCK_SIZE_K: tl.constexpr, GROUP_SIZE_M: tl.constexpr):
    ...

# the grid reads the chosen config's block sizes
grid = lambda META: (triton.cdiv(M, META["BLOCK_SIZE_M"])
                     * triton.cdiv(N, META["BLOCK_SIZE_N"]),)
matmul_kernel[grid](a, b, c, M, N, K, a.stride(0), a.stride(1),
                    b.stride(0), b.stride(1), c.stride(0), c.stride(1))
```
*Three of the tutorial's CUDA configs. The grid is a function of META so it adapts to whichever block sizes win.*

Why does `num_stages` matter? In the K loop each iteration loads two tiles, then runs `tl.dot`. Without pipelining the math units wait for every load. With stages, the compiler issues the load for a later iteration into another buffer while the current one computes. Here is a simplified model: a load takes 3 time units, a dot takes 2, one load at a time, one buffer per stage.

**Animation: Software pipelining of 4 K-iterations (simplified model)**
1. num_stages = 1: one buffer, so load k+1 cannot start until dot k has consumed the buffer. Each iteration costs 3 + 2 units: 20 in total.
2. num_stages = 2: load k+1 goes into the second buffer while dot k runs. Loads run back to back and the math hides behind them: 14 units, 30% less.
3. num_stages = 3 also gives 14 units here: memory was already busy every unit, so a third buffer has nothing to hide. Extra stages only help when there is latency left to cover.

Stages are not free: each one holds its own copy of the A and B tiles in shared memory. A rough estimate of shared memory per program (smem) for fp16 operands (2 bytes each), writing $B_M$, $B_N$, $B_K$ for `BLOCK_SIZE_M`, `BLOCK_SIZE_N` and `BLOCK_SIZE_K`: each stage holds one A tile of $B_M \times B_K$ elements and one B tile of $B_K \times B_N$ elements.

$$
\text{smem} \approx \text{stages} \times (B_M B_K + B_K B_N) \times 2\ \text{bytes}
$$
*Simplified: the compiler may add buffers for layout conversion or the epilogue.*

For the first config above, 128 x 64 + 64 x 256 = 24,576 elements per stage, or 49,152 bytes; with 3 stages that is 147,456 bytes (144 KiB). The small 64 x 32 x 32 config needs 6,144 bytes per stage, 30 KiB for 5 stages. That is why the tutorial's big tiles come with fewer stages: a config that does not fit in the SM's shared memory cannot run.

**Predict:** A kernel adds partial results into its output with tl.atomic_add (an indivisible read-add-write, safe when many programs add to one address). You wrap it in @triton.autotune with 6 configs. The first call returns values far too large, often thousands of times the expected sum. Why?

*Answer:* Autotuning **runs the kernel many times per config** to time it (the default benchmarker, `triton.testing.do_bench`, warms up for 25 ms and then repeats the kernel for about 100 ms), and every run adds into the same output. The autotune docs warn about exactly this and provide `reset_to_zero=["out_ptr"]` to zero the named arguments before each config is tried (and `restore_value` to restore them). Setting `TRITON_PRINT_AUTOTUNING=1` prints the time spent and the chosen config.

> **warn:** Autotuning has costs you do not see in steady state: the first call for each new `key` value compiles and benchmarks every config, and each distinct constexpr combination is a separate compiled kernel. Keep `key` to arguments that really change the best config, and use `prune_configs_by` to drop hopeless candidates.

**Is the kernel any good?** A time alone does not say. `triton.testing.do_bench(fn)`, the same benchmarker the autotuner uses, does the 25 ms warmup and roughly 100 ms of timed runs described above and returns the mean in milliseconds (or quantiles if you ask). On NVIDIA it zeroes a 256 MB buffer before each run so inputs are not already in L2. The softmax tutorial turns the time into **effective bandwidth**: the minimum bytes the operation must move, divided by the time.

```
x = torch.randn(4096, 1024, device="cuda", dtype=torch.float32)
ms = triton.testing.do_bench(lambda: softmax(x))        # mean runtime in ms
gbps = 2 * x.numel() * x.element_size() * 1e-9 / (ms * 1e-3)
# bytes = read x once + write y once = 2 x 4096 x 1024 x 4 = 33.55 MB
```
*The fused-softmax tutorial's benchmark.*

**Animation: Softmax, M = 4096, N = 1024: published effective GB/s**
1. From one build of the tutorial page (its GPU is not named): 1030.4, 1065.5 and 353.0 GB/s. Over 33.55 MB that is 32.6, 31.5 and 95.1 us.
2. Every bar divides the same 2MN bytes by its time, so the naive version scores low even though it really moves about 4.0x more bytes. Effective GB/s measures useful bytes per second.

To judge a kernel, put its effective GB/s next to the bandwidth roof of the GPU you ran it on, ideally a measured copy-kernel bandwidth (roofline-model, lesson 3). The tutorial page does not name its GPU, so its numbers cannot be placed on a roof. A kernel far below the roof of its own GPU has room to improve; one near it does not. For example, if your run measured 1,022 GB/s and a copy kernel on the same GPU reached 3,000 GB/s, the kernel is at 34% of its roof and worth tuning; at 2,700 GB/s it would be at 90% and done. How to search configs systematically, including tuning kernels with side effects, is the subject of kernel-autotuning.

**When to reach for Triton.** It shines for operations no library fuses for you: a matmul with a custom activation applied while the accumulator is still in fp32 (the tutorial's `leaky_relu` epilogue), softmax and normalization variants, or attention variants. You often use Triton without writing it: PyTorch 2's TorchInductor, the default `torch.compile` backend, generates Triton kernels for GPUs ([PyTorch 2 paper](https://pytorch.org/assets/pytorch2-2.pdf)). Vendor libraries remain strong on standard shapes; even the original paper found cuBLAS faster on shallow transformer layers. A practical workflow is the tutorial's: check against a PyTorch reference with `torch.allclose` (true when every element matches within a small tolerance), then benchmark with `triton.testing.do_bench` before trusting a speedup.

> **key:** Triton moves the hard parts of a CUDA kernel (coalescing, shared memory, barriers, pipelining) into the compiler, and leaves you the decisions that need knowledge of the problem: the tiling, the program-to-tile order, the masks, and a short list of configs to autotune.

**Quiz:** A matmul config with BLOCK 128 x 256 x 64 in fp16 is extended from num_stages=3 to num_stages=6. Using the simplified estimate, what is the most likely result on a compute capability 9.0 GPU (228 KB of shared memory per SM, at most 227 KB per thread block)?
A. A 2x speedup because twice as many loads overlap
B. No change, because num_stages only affects registers
C. It needs about 288 KiB of operand buffers, more than the SM has, so the config fails to launch or is unusable
D. The compiler automatically shrinks the tiles to fit

*Answer:* C. It needs about 288 KiB of operand buffers, more than the SM has, so the config fails to launch or is unusable. 6 x 49,152 bytes = 294,912 bytes (288 KiB) of operand buffers, beyond the 227 KB a thread block may use on compute capability 9.0. Even when stages fit, they help only while there is load latency left to hide; after that they just cost memory.

**Quiz:** A kernel is autotuned with key=["M", "N", "K"]. You call it 1000 times with M = N = K = 4096, then once with K = 8192. How many times does it benchmark the full config list?
A. Once, on the very first call only
B. Twice: on the first 4096 call and on the first call with K = 8192
C. 1001 times, once per call
D. Never, configs are chosen at import time

*Answer:* B. Twice: on the first 4096 call and on the first call with K = 8192. Autotuning reruns whenever the values of the key arguments change. The first 4096 call benchmarks and caches the winner, the next 999 reuse it, and the new K value triggers one more round.

## Lesson 8: Debugging: the interpreter, device_print and the compiled IR

A Triton bug rarely crashes. Lesson 3's softmax with `other=0.0` runs, returns numbers and passes any test that uses power-of-two rows. You need three tools: run the kernel somewhere you can step through it, check values from inside it, and see what the compiler produced.

The first tool also answers a practical question. Triton's README lists Linux as the supported platform and NVIDIA GPUs of compute capability 8.0 and newer or AMD GPUs with ROCm 6.2 and newer as supported hardware (CPUs are under development). Without one, you can still run every kernel in this course.

**The interpreter.** Set `TRITON_INTERPRET=1` and kernels skip compilation entirely. The debugging guide says each program instance is simulated **sequentially**, one operation at a time, with NumPy equivalents of Triton's operations. Ordinary Python `print(tensor)` and `pdb` breakpoints work inside the kernel. The Triton-Puzzles exercise set is built on this: its README says the puzzles do not need a GPU because they use the interpreter.

```
# Run on any Linux machine, no GPU needed:
#   TRITON_INTERPRET=1 TRITON_DEBUG=1 python debug_softmax.py
import torch, triton, triton.language as tl

@triton.jit
def softmax_rows(out_ptr, in_ptr, n_cols, BLOCK: tl.constexpr):
    row = tl.program_id(0)
    col = tl.arange(0, BLOCK)
    mask = col < n_cols
    x = tl.load(in_ptr + row * n_cols + col, mask=mask, other=0.0)  # bug: needs -inf
    print("row max", tl.max(x, axis=0))         # interpreter: plain Python print works
    num = tl.exp(x - tl.max(x, axis=0))
    y = num / tl.sum(num, axis=0)
    total = tl.sum(tl.where(mask, y, 0.0), axis=0)
    tl.device_assert(tl.abs(total - 1.0) < 1e-3, "row does not sum to 1")
    tl.store(out_ptr + row * n_cols + col, y, mask=mask)

x = torch.tensor([[2.0, 1.0, 0.5, 3.0, -1.0], [-2.0, -1.0, -3.0, -0.5, -4.0]])
y = torch.empty_like(x)                         # CPU tensors are fine in the interpreter
softmax_rows[(2,)](y, x, 5, BLOCK=8)
```
*Lesson 3's other= bug, caught in the interpreter. The next figure's values are computed without Triton. They come from a small NumPy block emulator that mirrors the interpreter's rules.*

**Animation: Row [-2, -1, -3, -0.5, -4] with other=0.0 vs -inf**
1. With other=0.0 the 3 padding lanes load 0. For an all-negative row, 0 beats every real value, so tl.max returns 0 instead of the true max -0.5.
2. Each padding lane becomes exp(0 - 0) = 1, so the 3 padding lanes lift the real lanes' sum, 1.178, to 4.178. The 5 real outputs sum to 0.2819, so the assert fails here too, but the interpreter run stops earlier, at program 0, whose row sums to 0.9148.
3. Fixed with other=-inf: padding contributes exp(-inf) = 0, the max is -0.5, and the row sums to 1. Values from the NumPy emulator; the interpreter computes the same math.

> **warn:** The interpreter can hide bugs a GPU exposes. Its source fills masked lanes with 0 when `other=` is missing, so a forgotten `other=` in a sum looks correct on CPU but reads undefined values on a GPU. Programs run one at a time, so races and lock bugs never show, and `tl.debug_barrier` does nothing. The guide adds that it does not support bfloat16 or indirect loads (a pointer loaded from memory). While debugging, try `other=float("nan")` so leaked lanes poison a sum.

**Printing and asserting.** The debugging guide lists four operations. `tl.static_print` and `tl.static_assert` run at compile time, so they see constexpr values and block shapes (for example `tl.static_print(f"BLOCK_SIZE={BLOCK_SIZE}")`). `tl.device_print` and `tl.device_assert` run on the device for every program; Python's `print` and `assert` inside a kernel map to them. `device_assert` only does anything when `TRITON_DEBUG=1`. On CUDA, prints go through a buffer of limited size, so huge prints can be dropped.

**Quiz:** A kernel compiled with BLOCK_SIZE=1000 fails with an error about tl.arange. Which tool shows you the BLOCK_SIZE the compiler received, before any GPU work runs?
A. tl.device_print, since it prints every program's values
B. tl.device_assert with TRITON_DEBUG=1
C. compute-sanitizer
D. tl.static_print, which runs during compilation and can print constexpr values

*Answer:* D. tl.static_print, which runs during compilation and can print constexpr values. BLOCK_SIZE is a constexpr, known at compile time, and the arange error is raised during compilation, so device-side tools never run. static_print prints while the kernel is compiled. (1000 is not a power of two, which tl.arange requires.)

**Seeing what the compiler made.** A launch returns the compiled kernel, and its `asm` dictionary holds the text of each compilation stage. The NVIDIA backend defines five: `ttir`, `ttgir`, `llir`, `ptx` and `cubin`. Reading `ttgir` is how you check that your `num_warps`, `num_stages` and `tl.dot` choices did what you expected, without a profiler. If you need to set those layouts yourself, the docs describe [Gluon](https://triton-lang.org/main/gluon/index.html) as Triton's lower-level GPU programming model, exposing layouts, shared memory and warp specialization directly.

**Animation: What the compiler makes: one asm entry per stage**
1. The decorated function is parsed into Triton IR (ttir): operations on whole blocks such as load, dot and reduce, with no threads yet. Passes here inline calls, simplify and unroll loops.
2. ttgir is where your launch settings enter: conversion takes num_warps and 32 threads per warp, and gives every tensor a layout saying which thread holds which element. Coalescing, tensor-core selection and num_stages pipelining run here.
3. The NVIDIA backend then lowers to LLVM IR, emits PTX, NVIDIA's virtual instruction set, and runs ptxas to produce the cubin. Register counts (n_regs) are only known after this last step.

```
k = add_kernel[grid](x, y, out, n, BLOCK_SIZE=1024)  # a launch returns the compiled kernel
print(list(k.asm.keys()))      # on NVIDIA includes 'ttir', 'ttgir', 'llir', 'ptx', 'cubin'
print(k.asm["ttgir"])          # every tensor type carries its layout encoding
print(k.n_regs, k.n_spills)    # registers per thread and spills, from the loaded binary
print(k.metadata.shared)       # shared memory bytes per program

# IR before every MLIR pass, for one kernel only:
#   MLIR_ENABLE_DUMP=add_kernel python vadd.py
# every stage written to files, bypassing the cache:
#   TRITON_ALWAYS_COMPILE=1 TRITON_KERNEL_DUMP=1 TRITON_DUMP_DIR=./dump python vadd.py
```
*Inspecting a compiled kernel. The environment variables come from Triton's README; if a dump stays empty, the README suggests clearing the cache in ~/.triton/cache.*

> **tip:** On an NVIDIA GPU, prepend `compute-sanitizer` to the command to catch out-of-bounds accesses and races; the gpu-programming-model course shows how to read its reports. The debugging guide also points to triton-viz for visualizing a kernel's memory accesses on any machine, and to FpSan (`TRITON_INSTRUMENTATION_MODE=fpsan`), a compiler mode for comparing a kernel against a reference kernel that does not apply in interpreter mode.

> **key:** Debug in the interpreter first: it is the fastest loop and needs no GPU. Then confirm on a GPU, because the interpreter fills masked lanes with zeros and runs programs one at a time, which hides exactly the undefined-lane and race bugs that hurt most.

**Quiz:** A layer-norm backward with the tutorial's lock passes every test in TRITON_INTERPRET=1, but on a GPU dw is occasionally wrong. The lock release was accidentally placed before the stores. Why did the interpreter not catch it?
A. Because the interpreter runs programs one after another, so no two programs ever hold or wait for a lock at the same time
B. Because the interpreter does not support atomics
C. Because the interpreter uses float64
D. Because device_assert is disabled by default

*Answer:* A. Because the interpreter runs programs one after another, so no two programs ever hold or wait for a lock at the same time. Each program instance runs to completion before the next starts, so a release that comes too early can never let another program in mid-update. On a GPU, programs run concurrently and a second program can read the partial buffer before the first program's stores land.

## Lesson 9: Shipping a kernel: autograd, torch.compile and custom ops

A kernel launched from a Python function works in eager PyTorch. A model needs more: gradients, `torch.compile` (which captures a model's graph and compiles it), maybe a CPU fallback or PyTorch's FLOP counter. PyTorch's recipe on user-defined Triton kernels starts small, with a sine kernel turned into an operator `mylib::mysin`, and we will do the same with lesson 4's layer norm.

The recipe compares three ways to integrate a kernel. A **plain call** inside a compiled function works: torch.compile traces into it. **`torch.library.custom_op`** makes an operator that torch.compile treats as opaque: it does not trace into it, and it does not support AOTInductor (ahead-of-time compilation of a whole model). **`torch.library.triton_op`** (added in PyTorch 2.6) defines an operator backed by Triton kernels that torch.compile does trace into, and that also works with subsystems such as FlopCounterMode, CPU fallbacks and tensor subclasses. For a kernel you ship, triton_op is the recipe's answer.

**Animation: One custom op, three consumers**
1. triton_op registers ln_fwd as a PyTorch operator (also reachable as torch.ops.mylib.ln_fwd). Inside it, each kernel launch is wrapped with wrap_triton.
2. register_autograd attaches the backward. The backward may only use PyTorch ops or other triton_ops, so the two backward kernels live in their own op, ln_bwd.
3. Unlike torch.library.custom_op, which torch.compile treats as an opaque call, a triton_op is traced into, so the compiler sees the Triton kernels; the op also works with AOTInductor.

```
import torch, triton
from torch.library import triton_op, wrap_triton

@triton_op("mylib::ln_fwd", mutates_args={})
def ln_fwd(x: torch.Tensor, w: torch.Tensor, b: torch.Tensor,
           eps: float) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    M, N = x.shape
    y = torch.empty_like(x)
    mean = torch.empty(M, dtype=torch.float32, device=x.device)
    rstd = torch.empty(M, dtype=torch.float32, device=x.device)
    BLOCK = triton.next_power_of_2(N)
    wrap_triton(_layer_norm_fwd_fused)[(M,)](x, y, w, b, mean, rstd,
                                              x.stride(0), N, eps, BLOCK_SIZE=BLOCK)
    return y, mean, rstd

@triton_op("mylib::ln_bwd", mutates_args={})
def ln_bwd(dy: torch.Tensor, x: torch.Tensor, w: torch.Tensor, mean: torch.Tensor,
           rstd: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    ...  # allocate locks and partial buffers, then
    ...  # wrap_triton(_layer_norm_bwd_dx_fused)[(M,)](...) and wrap_triton(_layer_norm_bwd_dwdb)[grid](...)
    return dx, dw, db

def setup_context(ctx, inputs, output):
    x, w, b, eps = inputs
    y, mean, rstd = output
    ctx.save_for_backward(x, w, mean, rstd)

def backward(ctx, dy, dmean, drstd):
    x, w, mean, rstd = ctx.saved_tensors
    dx, dw, db = ln_bwd(dy, x, w, mean, rstd)   # a triton_op, not a raw kernel
    return dx, dw, db, None                     # one gradient per input

ln_fwd.register_autograd(backward, setup_context=setup_context)
layer_norm = lambda x, w, b, eps=1e-5: ln_fwd(x, w, b, eps)[0]
```
*Lesson 4's kernels as custom ops. Each op wraps its kernel launches with wrap_triton; the backward calls another triton_op.*

Three rules from the recipe. Wrap every kernel launch inside a triton_op with `wrap_triton`. Attach gradients with `register_autograd(backward, setup_context=...)`, which the recipe prefers to `torch.autograd.Function` because the latter has composability footguns with torch.compile. And keep the backward to PyTorch ops or other triton_ops: a raw Triton launch there is not allowed. For autotuned kernels, torch.compile honors only `configs`, `key`, `restore_value` and `reset_to_zero`, and `triton.heuristics` (a decorator that computes meta-parameters from the arguments instead of tuning them) must be applied before `triton.autotune`: write it below the `triton.autotune` decorator, directly above `triton.jit`.

```
x = (-2.3 + 0.5 * torch.randn(1151, 8192, device="cuda", dtype=torch.float16)).requires_grad_()
w = torch.rand(8192, device="cuda", dtype=torch.float16, requires_grad=True)
b = torch.rand(8192, device="cuda", dtype=torch.float16, requires_grad=True)
dy = 0.1 * torch.randn_like(x)

y_tri = layer_norm(x, w, b)
y_ref = torch.nn.functional.layer_norm(x, (8192,), w, b, 1e-5)
g_tri = torch.autograd.grad(y_tri, (x, w, b), dy)
g_ref = torch.autograd.grad(y_ref, (x, w, b), dy)
torch.testing.assert_close(y_tri, y_ref, atol=1e-2, rtol=0)
for a, r in zip(g_tri, g_ref):
    torch.testing.assert_close(a, r, atol=1e-2, rtol=0)

y_c = torch.compile(layer_norm, fullgraph=True)(x, w, b)   # traced, not a graph break
ms = triton.testing.do_bench(lambda: layer_norm(x, w, b))
print("forward GB/s:", 2 * x.numel() * x.element_size() * 1e-9 / (ms * 1e-3))
```
*Correctness first, then speed. The shapes, input distribution and atol=1e-2 follow the layer-norm tutorial's own test.*

> **warn:** [gradcheck](https://docs.pytorch.org/docs/stable/generated/torch.autograd.gradcheck.gradcheck.html) compares against finite differences, and its docs say the defaults are designed for double precision and will likely fail for lower precision. The tutorial's kernels compute in fp32, so compare the kernel's gradients with the reference op's autograd instead, as above, and gradcheck a float64 model of the math. A NumPy float64 model of the backward matches finite differences to 8.9e-10.

Then report bandwidth, not just a speedup. The layer-norm tutorial converts do_bench times to GB/s with $2 \times$ numel $\times$ element size for forward (read x, write y) and $3 \times$ for backward (read x and dy, write dx), ignoring the small w, b, mean and rstd. Compare that number with the GPU's bandwidth roof as in lesson 7: a kernel already near the roof will not get much faster, and one far below it has room.

**Animation: Layer norm backward, M = 4096, fp16: published GB/s**
1. Short rows: the tutorial's Triton backward reaches 105.9 GB/s at N = 1024 against PyTorch's 372.4. Hand-written does not mean faster. From one build of the tutorial page; its GPU is not named.
2. Long rows: Triton pulls ahead between N = 5120 and 5632 and reaches 759.1 vs 560.1 GB/s at 8192 and 904.8 vs 588.8 at 15872. GB/s here counts reading x and dy and writing dx.

**When not to write one.** The tutorial's own table shows its backward losing to PyTorch at short rows, so measure on your shapes before switching. And if `torch.compile` already fuses your chain into one kernel (the kernel fusion course shows how to check with `TORCH_LOGS`), keep the compiler's kernel: it is maintained for you. Write a Triton op when you need something the compiler does not produce, such as lesson 4's two-stage gradient reduction or lesson 5's seed-only dropout. For searching configs beyond a short list, see kernel-autotuning.

> **key:** Ship a Triton kernel as a `torch.library.triton_op` with `register_autograd`, test its outputs and gradients against PyTorch's reference at its own precision, and report effective GB/s against the bandwidth roof.

**Quiz:** You want torch.compile to see the Triton kernels inside your op, so it can optimize around them, and you need AOTInductor support. Which wrapper fits?
A. torch.library.triton_op, because torch.compile traces into it and it supports AOTInductor
B. torch.library.custom_op, because it is supported in all fullgraph cases
C. torch.autograd.Function with the kernel launched in forward
D. No wrapper: torch.compile cannot handle user-written Triton kernels

*Answer:* A. torch.library.triton_op, because torch.compile traces into it and it supports AOTInductor. The PyTorch recipe's comparison table: custom_op is opaque to torch.compile and lacks AOTInductor support; triton_op is traced into and supports AOTInductor and subsystems like FlopCounterMode. A raw call also works with torch.compile but not with those subsystems.

**Quiz:** A teammate's register_autograd backward launches `_layer_norm_bwd_dx_fused[grid](...)` directly. What does the recipe say to change?
A. Nothing, any Python code is allowed in backward
B. Replace register_autograd with torch.autograd.Function
C. Wrap the backward kernels in their own triton_op (with wrap_triton) and call that op from backward
D. Move the backward kernel into the forward op

*Answer:* C. Wrap the backward kernels in their own triton_op (with wrap_triton) and call that op from backward. The recipe states the backward must be a composition of PyTorch-understood operators, and that a backward calling Triton kernels needs those kernels wrapped in a triton_op too. That is why the example has a separate mylib::ln_bwd.

## Sources

- [Tillet, Kung, Cox: Triton (MAPL 2019)](https://www.eecs.harvard.edu/~htk/publication/2019-mapl-tillet-kung-cox.pdf)
- [Triton docs: Introduction (programming model)](https://triton-lang.org/main/programming-guide/chapter-1/introduction.html)
- [Triton tutorial: Vector Addition](https://triton-lang.org/main/getting-started/tutorials/01-vector-add.html)
- [Triton tutorial: Fused Softmax](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)
- [Triton tutorial: Matrix Multiplication](https://triton-lang.org/main/getting-started/tutorials/03-matrix-multiplication.html)
- [triton.language API reference](https://triton-lang.org/main/python-api/triton.language.html)
- [triton.autotune reference](https://triton-lang.org/main/python-api/generated/triton.autotune.html)
- [triton.Config reference](https://triton-lang.org/main/python-api/generated/triton.Config.html)
- [tl.make_tensor_descriptor reference](https://triton-lang.org/main/python-api/generated/triton.language.make_tensor_descriptor.html)
- [Triton source: language/core.py](https://github.com/triton-lang/triton/blob/main/python/triton/language/core.py)
- [CUDA Programming Guide: Writing CUDA kernels](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)
- [CUDA Programming Guide: Compute capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)
- [Triton tutorial: Layer Normalization](https://triton-lang.org/main/getting-started/tutorials/05-layer-norm.html)
- [Triton tutorial: Low-Memory Dropout](https://triton-lang.org/main/getting-started/tutorials/04-low-memory-dropout.html)
- [Triton tutorial: Persistent Matmul](https://triton-lang.org/main/getting-started/tutorials/09-persistent-matmul.html)
- [Triton docs: Debugging Triton](https://triton-lang.org/main/programming-guide/chapter-3/debugging.html)
- [triton.language.dot reference](https://triton-lang.org/main/python-api/generated/triton.language.dot.html)
- [triton.testing.do_bench reference](https://triton-lang.org/main/python-api/generated/triton.testing.do_bench.html)
- [Triton README (platforms, debug environment variables)](https://github.com/triton-lang/triton/blob/main/README.md)
- [Triton source: language/random.py (Philox)](https://github.com/triton-lang/triton/blob/main/python/triton/language/random.py)
- [Triton source: runtime/interpreter.py](https://raw.githubusercontent.com/triton-lang/triton/main/python/triton/runtime/interpreter.py)
- [Triton source: NVIDIA backend compiler.py (stages, min dot size)](https://github.com/triton-lang/triton/blob/main/third_party/nvidia/backend/compiler.py)
- [PyTorch recipe: User-Defined Triton Kernels with torch.compile](https://docs.pytorch.org/tutorials/recipes/torch_compile_user_defined_triton_kernel_tutorial.html)
- [Triton-Puzzles (interpreter-based exercises)](https://github.com/gpu-mode/Triton-Puzzles)
