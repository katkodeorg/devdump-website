# CUDA and Metal programming model: threads, blocks, warps

How a kernel launch becomes blocks of threads, how a full CUDA program allocates, copies and checks errors, how warps diverge, how threads combine results, what limits occupancy, and Metal's names.

GPU and accelerators · Core · 9 lessons · about 135 minutes · https://devdump.katkode.com/courses/gpu-programming-model

Why it matters: CUDA is C++ and kernels make sense once you know why GPUs run inference.

Prerequisites: [GPU and inference basics](https://devdump.katkode.com/courses/study-gpu-and-inference-basics.md), [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md)

## What you will learn

- Compute a thread's global index and the block count for any N with ceiling division, and explain why the bounds check is needed
- Write a complete CUDA host program with copies and error checks, and find out-of-bounds and race bugs with Compute Sanitizer
- Explain how blocks split into warps of 32 and predict which branches make a warp diverge
- Use shared memory and __syncthreads correctly, and explain why blocks cannot wait on each other except within a cluster
- Combine values across threads with atomics, a shared-memory tree reduction and warp shuffles, and explain what each costs
- Compute SM occupancy from registers, shared memory and per-SM limits, and explain how more warps or more ILP hide latency
- Translate CUDA grids, blocks, warps and barriers into Metal threadgroups, SIMD-groups and dispatch calls, and run a Metal kernel

## Lesson 1: One kernel, many threads: grids, blocks and SMs

On a CPU you add two vectors with a loop: one thread walks `i` from 0 to `n-1`. A GPU has tens to hundreds of **Streaming Multiprocessors** (SMs), each able to keep hundreds of threads in flight, so a single loop would use a tiny sliver of the chip. An SM is one of the GPU's compute units, with its own instruction schedulers, a large file of registers and fast on-chip memory; the chip is built by repeating it many times.

**CUDA** (NVIDIA's platform for programming its GPUs in C++; the name began as Compute Unified Device Architecture) turns the loop inside out. You write the *body* once as a **kernel** (a function marked `__global__`, the keyword that says it runs on the GPU and is launched from the CPU), and a **kernel launch** starts many threads that all run that same body. Each thread asks "which element am I?" and does just that one.

The CPU side is the **host** and the GPU side is the **device**. Applications always start on the host; the host allocates device memory (the GPU's own DRAM, which kernels call **global memory** because every thread of every block can read and write it), launches kernels and waits for them. A launch is *asynchronous*: the host call returns before the kernel finishes (or even starts), so you must synchronize, for example with `cudaDeviceSynchronize()`, before reading results.

Threads come in a fixed hierarchy:

- A **thread block** is a group of threads that run together on *one* SM and can share that SM's fast on-chip **shared memory**. On current GPUs a block holds at most 1024 threads. Inside the SM the hardware runs a block's threads in groups of 32 called **warps** (lesson 4).
- A **grid** is all the blocks of one launch. Every block in a grid has the same size and shape.
- Grids and blocks can be 1, 2 or 3 dimensional, which is purely a convenience for mapping threads onto arrays and images.

The launch syntax `kernel<<<blocks, threadsPerBlock>>>(args)` is called the **execution configuration**: the kernel's name, then the number of blocks and the threads per block between triple angle brackets, then the ordinary arguments.

```
__global__ void vecAdd(float* A, float* B, float* C)
{
    // body runs once per thread (index math in the next lesson)
}

int main()
{
    // allocate A, B, C (1024 floats each) and copy: lesson 3
    vecAdd<<<4, 256>>>(A, B, C);   // 4 blocks x 256 threads = 1024 threads
    cudaDeviceSynchronize();        // wait: the launch was asynchronous
}
```
*The CUDA Programming Guide's running example: 4 thread blocks of 256 threads add two 1024-element vectors.*

**Animation: From a kernel launch to blocks on SMs**
1. The host launches vecAdd with an execution configuration of 4 blocks of 256 threads. The call returns to the CPU right away.
2. The launch creates a grid of 4 identical thread blocks, 1024 threads in total. Every thread will run the same kernel body.
3. Each whole block is placed on one SM, which gives each of its threads its own registers and the block its shared memory. Which SM gets which block, and when, is up to the hardware.

That last point is the key design decision. A grid may hold millions of blocks while the GPU has only tens or hundreds of SMs, so blocks are queued and handed to SMs as space frees up. CUDA gives **no guarantee about the order** in which blocks run or which SM they land on. In exchange, the same program runs on a GPU with one SM or thousands.

**Animation: The same 8-block grid on a 2-SM and a 4-SM GPU**
1. Simplified: each block takes one time unit and an SM runs one block at a time (real SMs keep several blocks resident). With 2 SMs the grid needs 4 waves.
2. The unchanged program on a GPU with 4 SMs finishes in 2 waves. Blocks are independent, so the hardware is free to spread them out; with 9 blocks a third wave would hold a single block and leave the other 3 SMs idle, the **tail effect**.
3. The order is not guaranteed either: here block 5 runs first and block 4 last. A correct kernel must give the same answer for any placement and order.

> **key:** Blocks must not depend on each other. A thread may not wait for, or read results produced by, a thread in a different block of the same grid, because that block may not have been scheduled yet. (Thread block clusters, in lesson 5, and cooperative launches, which make the whole grid resident, are the opt-in exceptions.)

**Quiz:** Block 0 of a kernel spins in a loop waiting for a flag that block 1 sets. On a big GPU it works; on a small GPU it hangs. Why?
A. The small GPU has a smaller warp size, so the flag write is lost
B. Blocks may run in any order and need not be resident together; if block 0 occupies the only free slot, block 1 never starts
C. Global memory is not visible across blocks until the kernel ends, on any GPU
D. The small GPU runs blocks in reverse order, so block 1 always finishes first

*Answer:* B. Blocks may run in any order and need not be resident together; if block 0 occupies the only free slot, block 1 never starts. CUDA promises nothing about block scheduling order or co-residency. On a GPU with spare SMs both blocks happen to run at once; when resources are tight, block 0 can sit on the SM forever while block 1 waits in the queue. Correct code never makes one block wait on another, and even a spin loop that works needs an atomic or volatile read of the flag.

**Quiz:** A, B and C are allocated with cudaMallocManaged (unified memory, readable by host and device). The host launches `vecAdd<<<4, 256>>>(A, B, C)` and on the very next line prints `C[0]`. What is wrong?
A. Nothing: a kernel launch blocks until the kernel finishes
B. The launch is asynchronous, so the host may read C before the kernel has written it; call cudaDeviceSynchronize() first
C. Only block 0 has finished by then, but C[0] belongs to block 0 so it is fine
D. Unified memory cannot be read by the host after a launch

*Answer:* B. The launch is asynchronous, so the host may read C before the kernel has written it; call cudaDeviceSynchronize() first. The guide states that kernel launches are asynchronous with respect to the host thread: the kernel may not have finished, or even started. Its unified memory example calls cudaDeviceSynchronize() before the host touches the results. Blocks also have no guaranteed order, so 'block 0 finishes first' is not a safe assumption either.

## Lesson 2: Computing a thread's global index: vector add end to end

Inside a kernel every thread can read four built-in variables, each a 3-component vector with `.x`, `.y`, `.z`:

- `threadIdx`: this thread's index inside its block, from 0 to `blockDim.x - 1`.
- `blockIdx`: this block's index inside the grid, from 0 to `gridDim.x - 1`.
- `blockDim`: the block size from the launch.
- `gridDim`: the grid size from the launch.

Dimensions you do not specify default to 1. The values differ per thread only for `threadIdx` and `blockIdx`; a fifth built-in, `warpSize`, holds the number of threads in a warp (lesson 4).

$$
i = \text{blockIdx.x} \times \text{blockDim.x} + \text{threadIdx.x}
$$
*The global index for a 1D launch: skip the threads of all earlier blocks, then add your position inside your own block.*

With `vecAdd<<<4, 256>>>`, block 0 covers elements 0 to 255, block 1 starts at 256, block 2 at 512 and block 3 at 768. Thread 37 of block 1 handles element $1 \times 256 + 37 = 293$.

Real sizes rarely divide evenly. To cover $N$ elements with blocks of $b$ threads you need the **ceiling** of $N/b$ blocks, which integer code writes as `(N + b - 1) / b` (or `cuda::ceil_div(N, b)`).

$$
\text{blocks} = \left\lceil \frac{N}{b} \right\rceil = \left\lfloor \frac{N + b - 1}{b} \right\rfloor
$$
*Adding b - 1 before the integer division rounds up, adding one more block only when there is a remainder.*

**Predict:** You need to add two vectors of N = 10 elements using blocks of 4 threads. How many blocks do you launch, how many threads run, and what must the kernel do about the extras?

*Answer:* $\lceil 10/4 \rceil = 3$ blocks, so 12 threads run for 10 elements. Threads with global index 10 and 11 would read and write past the end of the arrays, so the kernel must check `if (i < N)` and let those threads do nothing.

**Animation: N = 10, 4 threads per block: who computes what**
1. 3 blocks of 4 threads: 12 threads, each with a (blockIdx.x, threadIdx.x) pair. No thread knows its element yet.
2. Each thread computes i = blockIdx.x x 4 + threadIdx.x. Block 1 starts at 4 and block 2 at 8, so the 12 threads get the distinct indices 0 to 11.
3. The bounds check: threads with i < 10 are active, threads 10 and 11 (the last two of block 2) fail i < N and exit without touching memory.
4. Active threads write C[i] = A[i] + B[i] in parallel, with A = 3,1,4,1,5,9,2,6,5,3 and B = 2,7,1,8,2,8,1,8,2,8. Two of the 12 threads did no work.

**Animation: Two threads of vecAdd with N = 1000 and 256-thread blocks**
1. Host side: (1000 + 255) / 256 = 4 blocks, so 1024 threads launch for 1000 elements.
2. Thread 231 of block 3: i = 231 + 256 x 3 = 999, the last valid element.
3. 999 < 1000, so this thread performs the add for element 999.
4. Thread 232 of block 3: i = 232 + 768 = 1000. The check fails and the thread exits. Block 3 has 232 active threads and 24 idle ones.

> **tip:** Launching a few extra threads is cheap; the bounds check is what makes it safe. The guide warns against launching whole blocks in which no thread does useful work.

**Two and three dimensions.** For an image or matrix, launch 2D blocks and a 2D grid with `dim3` (CUDA's built-in type holding an x, y and z size, where parts you leave out are 1), and compute a column and a row with the same formula per axis: `col = blockIdx.x * blockDim.x + threadIdx.x`, `row = blockIdx.y * blockDim.y + threadIdx.y`. In words, the column is blockIdx.x times blockDim.x plus threadIdx.x, and the row is the same sum with y in place of x. The guide's `MatAdd` example uses `dim3 grid(16,16)` and `dim3 block(8,8)`: a 128 by 128 thread layout, 16,384 threads.

Inside a block the threads are linearized with **x fastest**, then y, then z: the linear thread id is `threadIdx.x + threadIdx.y * blockDim.x + threadIdx.z * blockDim.x * blockDim.y`. In words: x, plus y times the block's width, plus z times its width times its height, so each step in y skips one full row of x. That linear id decides which warp a thread joins (lesson 4).

**Animation: An 8 x 8 thread layout: 2 x 2 blocks of 4 x 4 threads**
1. Each cell is one thread, colored by its block's linear id (blockIdx.x + 2 x blockIdx.y). The grid is gridDim = (2, 2) and each block is blockDim = (4, 4).
2. The thread with blockIdx = (1, 0) and threadIdx = (2, 3): col = 1 x 4 + 2 = 6 and row = 0 x 4 + 3 = 3.
3. Values now show the row-major element index row x 8 + col. The highlighted thread handles element 3 x 8 + 6 = 30 of the 8 x 8 matrix.

**Quiz:** A kernel uses `int i = threadIdx.x + blockDim.x * blockIdx.x;` and is launched with 4,000 blocks of 256 threads on an array of 1,000,000 floats, with no bounds check. What happens?
A. Fine: 4,000 x 256 is close enough to one million
B. Threads with i from 1,000,000 to 1,023,999 access memory past the end of the arrays
C. Only the first 3,907 blocks run; the runtime drops the rest automatically
D. The compiler inserts the bounds check because N is known

*Answer:* B. Threads with i from 1,000,000 to 1,023,999 access memory past the end of the arrays. 4,000 x 256 = 1,024,000 threads, so 24,000 threads have an index at or beyond N. Only 3907 blocks were needed (ceil of 1,000,000 / 256), and even then the last block would have 192 idle threads that need the `if (i < N)` check. Nothing drops blocks or adds checks for you.

**Quiz:** In a 2D launch with blockDim = (16, 16), which pair of threads in the same block are neighbors in the linear thread order?
A. threadIdx (3, 5) and (3, 6)
B. threadIdx (3, 5) and (5, 3)
C. No pair: 2D blocks have no linear order
D. threadIdx (3, 5) and (4, 5)

*Answer:* D. threadIdx (3, 5) and (4, 5). x moves fastest. (3, 5) has linear id 3 + 5 x 16 = 83 and (4, 5) has 84. Moving one step in y jumps by blockDim.x = 16.

## Lesson 3: A complete CUDA program: allocate, copy, launch, check, run

Lesson 2's `vecAdd` takes three pointers, and lesson 1's host code skipped where they come from. The GPU has its own DRAM, separate from the host's: a pointer returned by `malloc` points into host memory, and on most systems a kernel cannot use it. A complete program therefore does five things in order:

1. allocate device memory with `cudaMalloc`, the GPU's `malloc`, which returns a **device pointer**;
2. copy the inputs across with `cudaMemcpy(dst, src, bytes, cudaMemcpyHostToDevice)`;
3. launch the kernel on the device pointers;
4. copy the result back with `cudaMemcpyDeviceToHost`;
5. release the device memory with `cudaFree`.

The guide's other option is **unified memory**, the kind lesson 1's last quiz used: `cudaMallocManaged` returns one pointer that host and device code can both dereference, and the NVIDIA driver moves the data to whichever side touches it. It is shorter; explicit copies give you control over when data moves and where it lives. This lesson uses explicit copies because every step is visible.

`cudaMemcpy` is **synchronous**: it does not return until the copy has completed. Overlapping copies with kernels needs pinned host memory, streams and asynchronous copies, which the *CPU and GPU co-scheduling* course covers.

**Animation: The five steps of a CUDA host program**
1. Step 1: cudaMalloc reserves three buffers in device DRAM and hands back device pointers. Host code must not dereference them; they are handles for copies and kernels.
2. Step 2: cudaMemcpy with cudaMemcpyHostToDevice copies A and B into dA and dB. When the call returns, the host buffer can be reused, and later work on the device sees the copied data.
3. Step 3: the launch returns at once. Threads read dA and dB and write dC in device memory. cudaGetLastError right after the launch catches a bad launch configuration.
4. Steps 4 and 5: cudaDeviceSynchronize waits for the kernel (and reports faults inside it), cudaMemcpy with cudaMemcpyDeviceToHost brings C back, and cudaFree releases the buffers.

```
#include <cstdio>
#include <cstdlib>
#define CUDA_CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    fprintf(stderr, "%s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

__global__ void vecAdd(const float* A, const float* B, float* C, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) C[i] = A[i] + B[i];
}

int main()
{
    const int n = 1000000;
    size_t bytes = n * sizeof(float);
    float *A = (float*)malloc(bytes), *B = (float*)malloc(bytes), *C = (float*)malloc(bytes);
    for (int i = 0; i < n; ++i) { A[i] = i % 97; B[i] = 0.5f * (i % 13); }

    float *dA, *dB, *dC;                                  // device (GPU DRAM) pointers
    CUDA_CHECK(cudaMalloc(&dA, bytes));
    CUDA_CHECK(cudaMalloc(&dB, bytes));
    CUDA_CHECK(cudaMalloc(&dC, bytes));
    CUDA_CHECK(cudaMemcpy(dA, A, bytes, cudaMemcpyHostToDevice));
    CUDA_CHECK(cudaMemcpy(dB, B, bytes, cudaMemcpyHostToDevice));

    int threads = 256, blocks = (n + threads - 1) / threads;
    vecAdd<<<blocks, threads>>>(dA, dB, dC, n);
    CUDA_CHECK(cudaGetLastError());       // bad launch configuration shows up here
    CUDA_CHECK(cudaDeviceSynchronize());  // faults inside the kernel show up here

    CUDA_CHECK(cudaMemcpy(C, dC, bytes, cudaMemcpyDeviceToHost));
    int bad = 0;
    for (int i = 0; i < n; ++i) bad += (C[i] != A[i] + B[i]);
    printf("mismatches: %d\n", bad);
    cudaFree(dA); cudaFree(dB); cudaFree(dC); free(A); free(B); free(C);
}
```
*A complete program in the shape of the guide's explicit-memory vecAdd, with its CUDA_CHECK macro (here it also exits on error). Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**Two kinds of error, two places to look.** Every CUDA runtime call returns a `cudaError_t`, but a `<<<...>>>` launch returns nothing. The guide's rule:

- Right after the launch, `cudaGetLastError()` reports problems with the launch itself, such as an execution configuration no GPU can run (the guide's example asks for 4096 threads per block). Success there only means the launch was accepted, not that the kernel ran, or even started.
- A fault *inside* the kernel, such as an invalid memory access, happens later and asynchronously. It is reported by the next call that returns the error state, typically `cudaDeviceSynchronize()`.

The runtime keeps one error state per host thread; `cudaGetLastError` returns it and resets it. A fault inside a kernel, such as an illegal memory access, is worse: it is *sticky*. The runtime API reference says it leaves the process in an inconsistent state and every further CUDA call returns the same error, so the program can only report it and exit. The call that reports an error is often not the one that caused it.

**Quiz:** A kernel writes out of bounds and faults. The host calls `CUDA_CHECK(cudaGetLastError())` right after the launch, then `CUDA_CHECK(cudaMemcpy(..., cudaMemcpyDeviceToHost))` with no explicit synchronize. Which check fires?
A. The cudaGetLastError right after the launch, because the launch failed
B. Neither: errors inside kernels are never reported to the host
C. cudaFree at the end, because device errors surface when memory is released
D. The cudaMemcpy: the launch was accepted, and the fault is reported by the next call that returns the error state

*Answer:* D. The cudaMemcpy: the launch was accepted, and the fault is reported by the next call that returns the error state. At launch time the configuration was fine and the kernel had not run yet, so cudaGetLastError returns success. The fault is recorded asynchronously and the next runtime call that returns an error, here the copy back, reports it. That is why the guide checks right after the launch and again at the synchronize: the two checks catch different errors.

**Compiling.** `nvcc vecadd.cu -o vecadd -arch=sm_90` builds the program. nvcc splits the file: host code goes to the host C++ compiler, and device code is compiled to **PTX** (Parallel Thread Execution), NVIDIA's virtual instruction set (here `compute_90`), which the `ptxas` tool then turns into **cubin**, machine code for one real GPU architecture (`sm_90`, compute capability 9.0; compute capability is NVIDIA's version number for a GPU's hardware features, explained in lesson 4). `-arch=sm_XY` generates PTX and cubin for that architecture; `-arch=native` detects the GPU in the machine; with no flag, nvcc targets the oldest architecture the toolkit supports. Several PTX and cubin targets can be packed into one fat binary, so one executable runs on several GPU generations.

**Finding the bugs this course warns about.** **Compute Sanitizer** is the correctness checker in the CUDA Toolkit; it runs your unmodified program and watches its accesses. Two of its tools matter here:

- `compute-sanitizer --tool memcheck ./vecadd` (memcheck is the default tool) detects out-of-bounds and misaligned accesses to global, local (per-thread memory that lives in device DRAM) and shared memory and reports hardware exceptions.
- `compute-sanitizer --tool racecheck ./app` detects shared memory hazards, two threads touching the same shared address with nothing ordering them: write after write (WAW), write after read (WAR) or read after write (RAW).

Build with `nvcc -lineinfo` so reports can name source lines without changing optimization; for timing rather than correctness, Nsight Systems draws a timeline of the host's calls, the copies and the kernels.

**Predict:** Run lesson 2's quiz kernel under memcheck: 4,000 blocks of 256 threads, no bounds check, arrays of 1,000,000 floats. Which thread makes the lowest out-of-range access, and what does a memcheck record contain?

*Answer:* Index 1,000,000 is the first past the end, and $1{,}000{,}000 = 3906 \times 256 + 64$, so it is thread 64 of block 3906; every thread up to index 1,023,999 is also out of range. Each record, per the Compute Sanitizer docs, names the memory segment, read or write and size (`Invalid __global__ read of size 4 bytes`), then the kernel and source line, then the thread and block (`by thread (64,0,0) in block (3906,0,0)`), then the address and whether it is out of bounds or misaligned. The `--padding` option adds a guard region after each allocation, where any access counts as invalid, to catch more overruns. Not run here.

Lesson 5 builds `blockSum`, where every thread of a block stores one value into a shared array `s[]` and thread 0 then sums it, with a block-wide barrier, `__syncthreads()`, in between. Lesson 5 also shows what goes wrong when that barrier is missing; racecheck is the tool that catches it. It reports each hazard with a severity (ERROR for likely races), its type, the shared memory offset and the block, then the two conflicting threads and source lines in the order they happened, in the format of the docs' sample `ERROR: Potential WAW hazard detected at __shared__ 0x0 in block (0,0,0)`. Its suggested fix is to order the accesses with a barrier: `__syncthreads()` for the block, or `__syncwarp()` (lesson 4) inside one warp. Racecheck does no bounds checking, so the docs say to run memcheck first.

> **key:** Check twice: once right after the launch for launch errors, once at the synchronize for faults inside the kernel. A clean check after the launch says nothing about whether the kernel worked.

**Grid-stride loops.** One thread per element ties the grid size to $N$. The alternative from NVIDIA's *CUDA Pro Tip: Write Flexible Kernels with Grid-Stride Loops* is a **grid-stride loop**: each thread starts at its global index and jumps by the total number of threads in the grid, `blockDim.x * gridDim.x`, until it passes $N$. Any grid size now covers any $N$, so you can size the grid to the GPU (the post launches 32 blocks per SM) and reuse each thread for several elements. In every pass neighboring threads still touch neighboring elements, so memory access stays as efficient as in the one-pass kernel, and a launch of one block of one thread runs the whole loop serially, which helps debugging.

```
__global__ void vecAddGS(const float* A, const float* B, float* C, int n)
{
    int stride = blockDim.x * gridDim.x;          // total threads in the grid
    for (int i = blockIdx.x * blockDim.x + threadIdx.x; i < n; i += stride)
        C[i] = A[i] + B[i];
}

// host: size the grid to the GPU, not to n
// int numSMs;
// cudaDeviceGetAttribute(&numSMs, cudaDevAttrMultiProcessorCount, 0);
// vecAddGS<<<32 * numSMs, 256>>>(dA, dB, dC, n);
```
*Grid-stride vector add after the CUDA Pro Tip post. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**Animation: Grid-stride loop: N = 10, 2 blocks of 4 threads**
1. 10 elements (indices on top), a grid of 2 blocks of 4 threads. The stride is blockDim.x x gridDim.x = 4 x 2 = 8 threads.
2. Pass 1: global thread g takes element g, so elements 0 to 7 are done by blocks 0 and 1. Elements 8 and 9 are still open.
3. Pass 2: every thread adds 8. Threads 0 and 1 of block 0 reach 8 and 9; the other six reach 10 to 15, fail i < 10 and leave the loop.
4. Thread 1 of block 1 starts at 1 x 4 + 1 = 5, handles element 5, then jumps to 13, past the end: it does one element. Every element is covered exactly once.

**Quiz:** A grid-stride kernel is launched as `<<<3, 4>>>` with n = 20. Which elements does thread 2 of block 1 handle?
A. 6, 10, 14 and 18
B. 6 and 18
C. 6 only
D. 2, 6 and 10

*Answer:* B. 6 and 18. Its first index is 1 x 4 + 2 = 6 and the stride is the whole grid, 3 x 4 = 12 threads, so it handles 6, then 18, then stops at 30. Stepping by blockDim.x (4) instead of the grid size would make different blocks redo each other's elements.

> **tip:** **Lab.** On any machine with an NVIDIA GPU and the CUDA Toolkit (a cloud GPU instance, or a hosted notebook with a GPU runtime), build vecadd.cu with nvcc and confirm `mismatches: 0`. Then remove the `if (i < n)`, launch 4,000 blocks and watch memcheck flag it. On an Apple Silicon Mac, lesson 9 runs the same vector add in Metal.

## Lesson 4: Warps and SIMT: 32 threads, one instruction, and divergence

A thread is the unit you program, but it is not the unit the hardware schedules. Inside an SM each block is split into **warps** of 32 threads. A **warp scheduler** picks a warp that is ready and issues its next instruction to all of its threads at once.

The split is deterministic: warp 0 holds linear thread ids 0 to 31, warp 1 holds 32 to 63, and so on. Inside a warp each thread has a **lane** number from 0 to 31.

$$
\text{warps per block} = \left\lceil \frac{T}{32} \right\rceil
$$
*T is the number of threads per block; the CUDA guide gives this rule with warp size 32.*

**Predict:** You launch blocks of 100 threads. How many warps does each block occupy, and how busy is the last one?

*Answer:* $\lceil 100/32 \rceil = 4$ warps. The last warp contains only 4 real threads; its other 28 lanes stay inactive for the whole kernel but still occupy a warp slot (one of the limited places for resident warps on an SM, lesson 8). That is why the guide recommends block sizes that are a multiple of 32.

NVIDIA calls this execution style **SIMT** (single instruction, multiple threads). Each thread has its own registers and its own logical program counter, so the code reads like ordinary scalar C++. But a warp executes **one common instruction at a time**. Full efficiency needs all 32 threads to agree on the path.

If a data-dependent `if` sends some lanes one way and some the other, the warp **diverges**: it runs each taken path in turn, with the lanes that are not on that path masked off (a per-lane on or off bit disables them, so they compute and write nothing). Divergence happens only *within* a warp; different warps run independently.

**Animation: Active lanes of one warp (lanes 0 to 31, 8 per row)**
1. Straight-line code: all 32 lanes are active (1) and every issued instruction does 32 threads' worth of work.
2. `if (threadIdx.x % 2 == 0) { pathA(); }`: while pathA runs, only the 16 even lanes are active. The odd lanes are masked off (0) but the warp still spends the issue slots.
3. `else { pathB(); }`: now the warp runs pathB with only the 16 odd lanes. Both paths were executed by the warp, each at half utilization.
4. A block of 100 threads: its last warp has only 4 real threads, so lanes 4 to 31 are inactive for the entire kernel.

**Animation: Divergent vs warp-aligned branches (simplified cost model)**
1. Simplified model: pathA is 10 instructions, pathB is 20, one instruction issued per step. With the condition x % 2, every warp contains both even and odd lanes.
2. So every warp runs both paths back to back: 10 + 20 = 30 instruction steps, half the lanes idle throughout.
3. Same work, condition (x / 32) % 2: the branch now splits along warp boundaries. Warp 0 runs only pathA (10 steps), warp 1 only pathB (20 steps), all 32 lanes busy. No warp diverges.

NVIDIA's CUDA C++ Best Practices Guide, its performance tuning manual, gives exactly this advice: when the condition depends on the thread id, write it so it lines up with warps, for example a condition on `threadIdx.x / 32`. For very short branches the compiler may instead use **predication**: it issues both sides and a per-thread predicate decides which threads write results, so small divergent `if`s are often cheap.

> **warn:** SIMT is not the same as SIMD. In CPU SIMD one instruction works on several values packed into one wide vector register (8 floats in a 256-bit AVX register, for example), and the software sees the vector width and manages lanes itself. In SIMT you write scalar per-thread code and the hardware groups it. Plain per-thread code never depends on warps for correctness; its performance does, much like cache lines. Code that talks across lanes, like the warp functions of lesson 7, must be written for warps.

**Compute capability**, met in lesson 3's `sm_90` flag, is written major.minor: the major number is the architecture generation and the minor number a variant within it. It decides which features and limits a GPU has; 7.0 is the generation code-named Volta and 9.0 is Hopper.

**Independent thread scheduling.** Before compute capability 7.0 (Volta), a warp shared one program counter plus an active mask (32 bits, one per lane, saying which lanes are enabled), so threads in different branches of the same warp could not wait on each other, and spin locks inside a warp could deadlock. From 7.0 on, the GPU keeps a program counter and call stack *per thread* and can interleave diverged paths, so threads can diverge and reconverge at sub-warp granularity.

The flip side: old **warp-synchronous** code that assumed the 32 lanes always move in lockstep (for example a reduction, which combines many values into one such as a sum, done through shared memory with no synchronization) is no longer safe. Use `__syncwarp()`, a barrier for one warp (no lane passes it until all the warp's lanes have arrived), to make the lanes reconverge and to order their memory accesses.

```
// sum 64 values in shared memory s[] with the first warp (lanes 0..31)
if (threadIdx.x < 32) {
    float v = s[threadIdx.x] + s[threadIdx.x + 32];
    s[threadIdx.x] = v;
    __syncwarp();          // all 32 lanes have written before anyone reads
    for (int off = 16; off > 0; off /= 2) {
        if (threadIdx.x < off) v += s[threadIdx.x + off];
        __syncwarp();      // reads finish before the next writes
        if (threadIdx.x < off) s[threadIdx.x] = v;
        __syncwarp();
    }
}
```
*A warp-level tree reduction for independent thread scheduling: each step adds the upper half of the remaining values onto the lower half, so 32 partial sums become 1 in 5 steps (16, 8, 4, 2, 1), each fenced with __syncwarp(). Lessons 6 and 7 build this properly.*

**Quiz:** A block of 256 threads executes `if (threadIdx.x < 96) heavy(); else light();`. How many of its 8 warps diverge on this branch?
A. 0: 96 is a multiple of 32, so the split falls on a warp boundary
B. 3: warps 0 to 2 run heavy()
C. 8: any if statement makes every warp run both paths
D. 1: only the warp containing thread 96

*Answer:* A. 0: 96 is a multiple of 32, so the split falls on a warp boundary. Threads 0 to 95 are exactly warps 0, 1 and 2; threads 96 to 255 are warps 3 to 7. Every warp's 32 threads agree, so no warp has to run both paths. Divergence is a per-warp property, not a per-block one.

**Quiz:** Code written for older GPUs reduces values within a warp through shared memory with no barriers, relying on the 32 threads moving in lockstep. On a compute capability 9.0 GPU it sometimes returns wrong sums. What is the fix?
A. Make the block size 32 so the warp is the whole block
B. Use __syncthreads() inside `if (threadIdx.x < 16)`
C. Add __syncwarp() between the dependent shared memory steps
D. Nothing can be done; warp-level reductions are unsupported after Volta

*Answer:* C. Add __syncwarp() between the dependent shared memory steps. Since compute capability 7.0, threads of a warp can diverge and reconverge at sub-warp granularity, so lockstep is not guaranteed. The guide says to make such code explicit with __syncwarp(). Calling __syncthreads(), the block-wide barrier of the next lesson, under a condition that only some threads satisfy is itself undefined behavior.

## Lesson 5: Cooperating inside a block: shared memory, barriers and clusters

Threads of one block can cooperate because they live on the same SM. Two tools make that possible:

- **Shared memory**: an on-chip scratchpad declared with `__shared__`, visible to all threads of the block and alive for the block's lifetime. It is carved out of the same physical storage as the L1 cache (the SM's own first-level cache) and has much higher bandwidth and lower latency than global memory, the GPU's main DRAM from lesson 1.
- **`__syncthreads()`**: a block-wide barrier. No thread passes it until every non-exited thread of the block has reached it, and all memory writes before the barrier are visible to all participating threads after it.

```
// assumes blockDim.x == 128
__global__ void blockSum(int* input, int* output)
{
    __shared__ int s[128];
    s[threadIdx.x] = input[blockDim.x * blockIdx.x + threadIdx.x];
    __syncthreads();                    // every write to s is now visible
    if (threadIdx.x == 0) {
        int sum = 0;
        for (int i = 0; i < blockDim.x; ++i) sum += s[i];
        output[blockIdx.x] = sum;       // one result per block
    }
}
```
*Adapted from the CUDA guide's __syncthreads example: each thread stages one value, then thread 0 sums the block.*

**Predict:** Delete the `__syncthreads()` line. Thread 0 is in warp 0, which may run well ahead of warps 1 to 3. What can thread 0 read?

*Answer:* Some of `s[32..127]` may not have been written yet, so thread 0 can add stale or garbage values. This is a **data race**: one thread reads a location while another may still be writing it, and nothing orders the two. Racecheck (lesson 3) reports it as a read-after-write (RAW) or write-after-read (WAR) hazard, depending on which access happened first. The bug is timing dependent: it may pass every test on one GPU and fail on another. Shared memory is not initialized for you.

**Animation: A data race in shared memory (8-thread toy block)**
1. Simplified to 8 threads in 2 groups of 4 (think: two warps). Shared memory starts with unknown contents.
2. No barrier: the first group has stored its values, the second has not, and thread 0 already starts summing. It reads 1 + 2 + 3 + 4 plus four garbage values.
3. With __syncthreads(): nobody passes the barrier until all 8 stores are done, so thread 0 reads every value and gets 36.

**Animation: Warps of one 128-thread block meeting at __syncthreads()**
1. Illustrative timings: the 4 warps finish their stores at different times because the scheduler interleaves them.
2. Early warps wait at the barrier (muted) until the last warp arrives at step 7. Only then does thread 0 in warp 0 start the sum.
3. Bug: the barrier sits inside `if (threadIdx.x < 64)`. Warps 2 and 3 never reach it, so warps 0 and 1 may wait forever. The guide calls this undefined behavior: it may hang or misbehave.

> **warn:** `__syncthreads()` may appear in conditional code only if the condition evaluates the same way for every thread in the block. Otherwise execution may hang or produce unintended side effects. Hoist the barrier out of the branch.

**Thread block clusters.** Compute capability 9.0 (Hopper) added an optional level between block and grid. A **cluster** groups adjacent blocks of the grid (in 1, 2 or 3 dimensions) and guarantees they are scheduled *at the same time* on SMs of one **GPC** (graphics processing cluster, a group of SMs). That co-scheduling is what makes cross-block cooperation safe inside a cluster:

- `cluster.sync()` is a barrier across all blocks of the cluster. It comes from Cooperative Groups, CUDA's library for naming a group of threads (a warp, a block, a cluster) and synchronizing it.
- **Distributed shared memory** (DSMEM): a block can read, write and do atomic operations (a read-modify-write such as an add done as one indivisible step, so simultaneous updates are not lost) on the shared memory of other blocks in its cluster, via `cluster.map_shared_rank()`, which takes an address and a block's rank (its index inside the cluster) and returns the matching address in that block's shared memory.

The maximum *portable* cluster size, the size guaranteed to launch on every GPU that supports clusters (GPUs or partitions with fewer than 8 SMs allow less), is 8 blocks; H100, NVIDIA's Hopper data-center GPU, allows 16 with an explicit non-portable opt-in. Clusters do not change the grid's dimensions or block indices.

```
// compile-time cluster shape: pairs of blocks along x
__global__ void __cluster_dims__(2, 1, 1) kernel(float* p)
{
    namespace cg = cooperative_groups;
    cg::cluster_group cluster = cg::this_cluster();
    unsigned rank = cluster.block_rank();   // 0 or 1 inside the pair
    // ... use shared memory, then make it visible cluster-wide:
    cluster.sync();
}
// host: grid of 4 blocks (a multiple of the cluster size) = 2 clusters
// kernel<<<4, 32>>>(p);
```
*Cluster syntax from the guide's language extensions chapter; sizes can also be set at runtime with cudaLaunchKernelEx, the launch call that accepts extra launch attributes such as the cluster size.*

**Animation: A grid of 4 blocks launched as 2 clusters of 2**
1. Same grid as before: 4 blocks. Specifying a cluster size of 2 groups adjacent blocks 0 and 1, and 2 and 3. Block indices are unchanged.
2. Each cluster's blocks are launched together on SMs of a single GPC, so they are guaranteed to be running at the same time.
3. Inside a cluster, blocks can access each other's shared memory and meet at cluster.sync(). Across clusters (block 1 and block 2) the old rule still holds: no ordering, no waiting.

**Quiz:** A kernel uses a 48 KB shared-memory tile and `__syncthreads()`. A teammate proposes having block 7 read the tile that block 3 just loaded, to save a global memory read. When is that allowed?
A. Always: shared memory is shared by the whole grid
B. Never, under any launch configuration
C. Only if blocks 3 and 7 are in the same thread block cluster, using distributed shared memory and cluster.sync() on compute capability 9.0 or later
D. Only if both blocks call __syncthreads() first

*Answer:* C. Only if blocks 3 and 7 are in the same thread block cluster, using distributed shared memory and cluster.sync() on compute capability 9.0 or later. Ordinary shared memory is private to one block. Clusters (compute capability 9.0 and later) let blocks in the same cluster map each other's shared memory, because the cluster's blocks are co-scheduled. With a portable cluster size of at most 8, blocks 3 and 7 would need a cluster shape that contains both, which a 1D cluster of 8 starting at block 0 does. __syncthreads() never reaches across blocks.

**Quiz:** Which barrier placement is valid?
A. `if (blockIdx.x % 2 == 0) { __syncthreads(); }`
B. `if (threadIdx.x % 2 == 0) { __syncthreads(); }`
C. `if (threadIdx.x < 64) { __syncthreads(); }`
D. `for (int k = 0; k < threadIdx.x; ++k) __syncthreads();`

*Answer:* A. `if (blockIdx.x % 2 == 0) { __syncthreads(); }`. blockIdx.x is the same for every thread in a block, so the condition is uniform across the block and either all of its threads reach the barrier or none do. The other three depend on threadIdx, so some threads of the block skip or repeat the barrier: undefined behavior.

## Lesson 6: Atomics and parallel reduction: combining results across threads

Every kernel so far had each thread write its own output element. Many real computations instead combine values from many threads into one: a sum, a maximum, a loss, the normalizer of a softmax. Combining many values into one with an associative operation is a **reduction**. Start with the obvious version: every thread adds its element into one global variable with `*sum += x[i]`.

```
__global__ void sumRacy(const int* x, int* sum, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) *sum += x[i];          // load, add, store: three steps, not one
}

__global__ void sumAtomic(const int* x, int* sum, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) atomicAdd(sum, x[i]);  // one indivisible read-modify-write
}
```
*The racy sum and the atomic fix. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**Predict:** Launch `sumRacy` over 8 elements that each hold 1, with `*sum` starting at 0. What can `*sum` end up as?

*Answer:* Anything from 1 to 8. `*sum += x[i]` is three steps: load the old value, add, store. Two threads that both load before either stores each write old + 1, and one update vanishes: a **lost update**. CUDA does not order the threads of a grid, and the guide adds that when several threads of a warp write one location with a non-atomic instruction, which write lands last is undefined.

**Animation: A lost update, then the same two adds with atomicAdd**
1. Simplified two-thread view, sum starts at 0. Thread A loads sum and gets 0.
2. Before A stores, thread B also loads sum and gets 0. Both now hold the same stale value.
3. A stores 0 + 5.
4. B stores 0 + 3 over it. The right answer is 8; A's update is lost. This interleaving is legal, so the bug comes and goes with timing.
5. Reset sum to 0 and use atomicAdd: load, add and store happen as one indivisible step, and the call returns the old value. A's atomicAdd(5) returns 0.
6. B's atomicAdd takes its turn after A's, sees 5 and leaves 8. Atomics to one address are serialized in an undefined order, but none is lost.

**Fix 1: atomics.** `atomicAdd(address, val)` reads the old value at a global or shared memory address, computes old + val and stores it back in one atomic transaction, then returns the old value. It exists for `int`, `unsigned`, `unsigned long long`, `float`, `double` and half-precision types. The guide spells out the price: when many threads of a warp atomically update one global address, every update happens, but they are serialized, in an undefined order. A million threads hitting one counter take turns. Plain `atomicAdd` is atomic across the whole device with relaxed memory ordering, meaning it guarantees atomicity but orders no other memory accesses; what relaxed means in general is the subject of the *Memory ordering* course. The guide now recommends libcu++'s atomics, such as `cuda::atomic_ref`, which state scope and ordering explicitly, for new code.

**On real hardware.** We ran the same experiment on an Apple GPU in **Metal**, Apple's GPU API (lesson 9), where a thread block is a **threadgroup** and a warp a **SIMD-group**: 65,536 threads (256 threadgroups of 256) each incremented one `device uint` (a buffer in GPU-visible memory), once with a plain read, add and write and once with `atomic_fetch_add_explicit`, Metal's atomic add, which accepts only `memory_order_relaxed`. The plain version kept 1 of the 65,536 increments in every trial, so the final count was 1 each time. Beyond the race, the MSL spec says plain device memory is by default coherent only within a threadgroup, so one threadgroup's stores need not be visible to another's loads at all. The atomic version was exact every time.

```
kernel void racy_count(device uint* c [[buffer(0)]],
                       uint i [[thread_position_in_grid]]) {
    c[0] = c[0] + 1;                       // plain read, add, write: not atomic
}
kernel void atomic_count(device atomic_uint* c [[buffer(0)]],
                         uint i [[thread_position_in_grid]]) {
    atomic_fetch_add_explicit(c, 1u, memory_order_relaxed);
}

// output, 65,536 threads in threadgroups of 256:
// trial 1: 65536 increments, plain += gives 1, atomic gives 65536
// trial 2: 65536 increments, plain += gives 1, atomic gives 65536
// trial 3: 65536 increments, plain += gives 1, atomic gives 65536
```
*Metal kernels and real output from one Apple GPU, three trials, via a small Swift host that compiles the MSL at run time.*

**Fix 2: reduce inside each block first.** Threads of one block can cooperate through shared memory and `__syncthreads()` (lesson 5), so let each block combine its own elements into one partial sum, then have one thread per block issue a single `atomicAdd`. A grid of 4,096 blocks then makes 4,096 updates to the contended address instead of a million.

Mark Harris's *Optimizing Parallel Reduction in CUDA* builds the in-block part as a **tree**: each step adds pairs of values in parallel, halving the count, so $n$ values need $\log_2 n$ steps and $n - 1$ additions in total, the same work as a serial loop. Harris walks through seven versions; the first four change only the addressing and how inputs are loaded, not the arithmetic, and that alone decides much of the speed.

**Animation: Version 1, interleaved addressing: Harris's 8 values**
1. Simplified to one block of 8 threads, thread t holding sdata[t]. These are the values in Harris's slides; their sum is 25.
2. Stride 1: `if (tid % 2 == 0) sdata[tid] += sdata[tid + 1]`. Threads 0, 2, 4 and 6 add their right neighbor; the odd threads sit out.
3. Stride 2: only threads with tid % 4 == 0 (0 and 4) work, each adding a partial sum 2 slots away.
4. Stride 4: thread 0 adds sdata[4] and holds 25 after 3 steps. In a 128-thread block the busy threads are spread out, so all 4 warps diverge in each of the first 5 steps.

```
// version 1: interleaved addressing (divergent warps)
for (unsigned s = 1; s < blockDim.x; s *= 2) {
    if (tid % (2 * s) == 0) sdata[tid] += sdata[tid + s];
    __syncthreads();
}
// version 2: strided index (no divergence, bank conflicts)
for (unsigned s = 1; s < blockDim.x; s *= 2) {
    unsigned index = 2 * s * tid;
    if (index < blockDim.x) sdata[index] += sdata[index + s];
    __syncthreads();
}
// version 3: sequential addressing (conflict free)
for (unsigned s = blockDim.x / 2; s > 0; s >>= 1) {
    if (tid < s) sdata[tid] += sdata[tid + s];
    __syncthreads();
}
```
*The inner loops of Harris's versions 1 to 3 (banks and bank conflicts are explained just below) (sdata is the block's shared array, tid = threadIdx.x). Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

Version 2 gives the work to the *first* threads instead. At stride 1, threads 0 to 63 of a 128-thread block are busy, filling warps 0 and 1 completely while warps 2 and 3 skip the step, so no warp diverges until fewer than 32 threads are left. But thread t now touches `sdata[2*s*t]`. Shared memory is split into 32 **banks**, successive 32-bit words in successive banks, and lanes of one warp that hit different words in the same bank take turns: a **bank conflict**. At stride 1 lanes 0 and 16 hit words 0 and 32, both in bank 0, a 2-way conflict; at stride 2 it is 4-way. In a 128-thread block it then stays at 4-way or less, because fewer threads remain active; larger blocks reach 8-way and beyond (bank mechanics are in the *GPU memory hierarchy and coalescing* course).

Version 3, **sequential addressing**, starts with the stride at half the block and halves it each step: thread t adds `sdata[t + s]` into `sdata[t]`, so a warp reads 32 consecutive words, one per bank, and the active threads stay packed at the front.

**Animation: Version 3, sequential addressing, and version 4's first add**
1. Same 8 values. Sequential addressing starts with stride s = blockDim.x / 2 = 4.
2. s = 4: threads 0 to 3 each add the value 4 slots up: 3+4, 1+1, 7+6, 0+3. The busy threads are contiguous, and so are the addresses.
3. s = 2: threads 0 and 1 add 13 and 3 onto 7 and 2.
4. s = 1: thread 0 adds 5 onto 20 and holds 25, the same total as version 1 in the same 3 steps.
5. Version 4: in step s = 4 half the threads idled. Instead launch 4 threads that each add two inputs while loading: x[t] + x[t + 4] gives 7, 2, 13, 3 directly, half the threads for the same work.

**Animation: Harris's published times: 4M ints on a G80, 128-thread blocks**
1. Measured by Harris on NVIDIA's G80 (not run here). The first four versions change only addressing and loading, and the time falls from 8.054 ms to 0.965 ms, 8.34x.
2. Versions 5 and 6 unroll the last warp and drop its barriers by assuming lockstep, which lesson 4 showed is no longer safe; lesson 7 does it with shuffles. Version 7 sums many inputs per thread: 0.268 ms, 30x version 1.

**Where the barrier goes.** Every level reads partial sums that other threads wrote in the level before, so each level ends with `__syncthreads()`. It must sit *outside* the `if (tid < s)`: threads with nothing to add this level still have to arrive, because a barrier that only some threads of the block reach is undefined behavior (lesson 5). The `if` decides who adds; the barrier is for everyone.

```
// one block of 256 threads reduces 512 inputs; one atomicAdd per block
__global__ void blockReduce(const int* x, int* sum, int n)
{
    __shared__ int s[256];
    unsigned tid = threadIdx.x;
    unsigned i = blockIdx.x * (blockDim.x * 2) + tid;
    int v = 0;                                        // first add during load
    if (i < n) v = x[i];
    if (i + blockDim.x < n) v += x[i + blockDim.x];
    s[tid] = v;
    __syncthreads();
    for (unsigned st = blockDim.x / 2; st > 0; st >>= 1) {   // sequential addressing
        if (tid < st) s[tid] += s[tid + st];
        __syncthreads();                              // outside the if: every thread reaches it
    }
    if (tid == 0) atomicAdd(sum, s[0]);               // combine blocks
}
// host: blockReduce<<<(n + 511) / 512, 256>>>(dX, dSum, n);  dSum zeroed first
```
*Versions 3 and 4 combined, with bounds checks so any n works and one atomicAdd per block to combine blocks. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**In Metal.** The same kernel uses threadgroup memory, `threadgroup_barrier(mem_flags::mem_threadgroup)` and `atomic_fetch_add_explicit(out, v, memory_order_relaxed)` on a `device atomic_int*`. We ran exactly that, sequential addressing in 256-thread threadgroups, on an Apple GPU over $2^{20}$ integers: the GPU result matched the CPU sum (-5) using 4,096 atomics, one per threadgroup.

> **warn:** Changing the tree changes the order of the additions, and floating-point addition is not associative, so a float sum can differ in its last bits between versions, block sizes, or runs that combine blocks with atomics in arrival order. Integer sums are exact. Why that matters for inference, and how to build bitwise-reproducible kernels, is the subject of the *Deterministic inference* course.

**Quiz:** In version 3, a teammate moves `__syncthreads()` inside the `if (tid < s)` so that idle threads skip the wait. What happens?
A. It is faster and still correct, since idle threads have nothing to wait for
B. It breaks only when blockDim.x is not a power of two
C. The compiler hoists the barrier out of the if automatically
D. Undefined behavior: the condition differs across the block, so the barrier is reached by only some threads; it can hang or let threads read partial sums that are not written yet

*Answer:* D. Undefined behavior: the condition differs across the block, so the barrier is reached by only some threads; it can hang or let threads read partial sums that are not written yet. A barrier in conditional code is allowed only when the condition is the same for every thread of the block. tid < s is true for some threads and false for others, so the guide calls this undefined: some hardware hangs, some lets the active threads race ahead. Keep the if for the add and the barrier for everyone.

**Quiz:** A kernel sums a million floats with one atomicAdd per thread on a single address, and it is slow. Which change removes most of the contention and still gives the full sum?
A. Reduce within each block in shared memory, then one atomicAdd per block
B. Replace atomicAdd with atomicAdd_block
C. Copy the sum back with cudaMemcpy more often
D. Use larger blocks so the atomics run in parallel

*Answer:* A. Reduce within each block in shared memory, then one atomicAdd per block. Updates to one address are serialized however you launch, so the fix is to issue fewer of them: one per block cuts a million updates to a few thousand. atomicAdd_block is only atomic among threads of the same block, so updates from different blocks could still be lost. Block size and copies do not change how many updates hit the address.

## Lesson 7: Warp-level primitives: shuffles, votes and the active mask

The last levels of a block reduction are the wasteful part. Once 32 or fewer values remain, only one warp is working, yet every level still pays a shared memory write, a barrier and a read. Inside one warp there is a shortcut: a **warp shuffle** lets a lane read a register of another lane in the same warp directly, with no shared memory and no barrier. `__shfl_down_sync(mask, v, off)` returns the value of `v` held by the lane whose number is the caller's lane plus `off`.

NVIDIA's post *Using CUDA Warp-Level Primitives* sums a warp's 32 values with five shuffles:

`for (int off = 16; off > 0; off /= 2) v += __shfl_down_sync(0xffffffff, v, off);`

At offset 16, lane 0 adds lane 16's value, lane 1 adds lane 17's, and so on, so 32 values become 16 partial sums in lanes 0 to 15. Offsets 8, 4, 2 and 1 halve the count again, so after $\log_2 32 = 5$ steps lane 0 holds the total. The source lane does not wrap around: a lane whose source would be 32 or above gets its own value back, so the upper lanes end with meaningless numbers and only lane 0's result is the answer.

**Animation: A 32-lane shuffle reduction, step by step (real run)**
1. Real run on an Apple GPU: 32 integers in one Metal SIMD-group (width 32). Their sum is 122. A CPU simulation of __shfl_down_sync, which has the same no-wrap rule, gives the same numbers at every step.
2. Offset 16: lane k adds lane k + 16's value, so lanes 0 to 15 now hold 16 partial sums of two inputs each (lane 0: 1 + 5 = 6). Lanes 16 to 31 have no source and add their own value.
3. Offset 8: lanes 0 to 7 hold partial sums of four inputs. The other lanes' numbers are leftovers that nothing will use.
4. Offset 4: 4 meaningful partial sums remain, in lanes 0 to 3.
5. Offset 2: lane 0 now holds the sum of the 16 even lanes' inputs (59) and lane 1 the sum of the 16 odd lanes' inputs (63). Offset 1 adds the two.
6. Offset 1: lane 0 adds lane 1 and holds 122, the full sum, after 5 shuffles and no shared memory. The other lanes hold junk (lane 31 doubled itself five times).
7. simd_sum (Metal) does the whole reduction in one call and gives every active lane the result. CUDA's __reduce_add_sync is the integer-only analog on compute capability 8.0 and later.

```
__device__ int warpSum(int v)                  // all 32 lanes must call this
{
    for (int off = 16; off > 0; off /= 2)
        v += __shfl_down_sync(0xffffffff, v, off);
    return v;                                  // only lane 0 holds the full sum
}

__global__ void blockReduceShfl(const int* x, int* sum, int n)
{
    __shared__ int partial[32];                // one slot per warp (up to 1024 threads)
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    int lane = threadIdx.x % 32, warp = threadIdx.x / 32;
    int v = (i < n) ? x[i] : 0;                // out-of-range lanes add 0 but stay in
    v = warpSum(v);
    if (lane == 0) partial[warp] = v;
    __syncthreads();
    if (warp == 0) {
        int nw = (blockDim.x + 31) / 32;
        v = (lane < nw) ? partial[lane] : 0;
        v = warpSum(v);
        if (lane == 0) atomicAdd(sum, v);
    }
}
```
*Each warp reduces itself with shuffles, lane 0 of each warp writes one partial, then warp 0 reduces the partials. Assumes blockDim.x is a multiple of 32 so every lane can join the full mask. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**The mask.** The first argument names the lanes that take part, one bit per lane. The guide's rules: every calling lane must have its bit set, lanes that do not call must have it clear (lanes that have exited are ignored), and every named lane must reach the same call with the same mask; otherwise the behavior is undefined or the warp may hang. A lane may also only read from a lane that is taking part. `0xffffffff` is right when the whole warp reaches the call, which is why `blockReduceShfl` keeps out-of-range lanes in the loop with a value of 0 instead of letting them leave.

Why not simply pass `__activemask()`? It returns the lanes that happen to be executing together at that instant, and the guide says it cannot be used to determine which lanes execute a given branch. Since compute capability 7.0, independent thread scheduling (lesson 4) lets diverged lanes run separately, so inside `if (threadIdx.x < n)` the lanes that took the branch need not be converged when `__activemask()` runs, and NVIDIA's post shows the result: partial sums instead of the total. Compute the mask from the program's logic before the branch instead, for example `__ballot_sync(0xffffffff, threadIdx.x < n)`. This is also why CUDA 9 deprecated the old mask-free `__shfl` and `__ballot`: the `_sync` versions exist because lockstep is no longer guaranteed.

**Votes.** `__ballot_sync(mask, pred)` hands every participating lane a 32-bit word whose bit k is set when lane k's predicate is true; `__all_sync` and `__any_sync` reduce the same predicate to one yes or no. A ballot turns per-lane decisions into a bitmap the whole warp can count with `__popc` (population count, the number of set bits).

That is enough for **stream compaction**, keeping only the elements that pass a test and packing them together. The warp reserves `__popc(m)` output slots with one atomic, and each kept lane's position inside the warp's slots is the number of kept lanes below it, `__popc(m & ((1u << lane) - 1))`.

```
// keep x[i] > 50; each warp packs its survivors contiguously
__global__ void compactWarp(const int* x, int* out, int* count, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    int lane = threadIdx.x % 32;
    bool keep = (i < n) && (x[i] > 50);
    unsigned m = __ballot_sync(0xffffffff, keep);    // bit k set if lane k keeps
    int base = 0;
    if (lane == 0) base = atomicAdd(count, __popc(m));  // reserve popc(m) slots
    base = __shfl_sync(0xffffffff, base, 0);         // broadcast lane 0's base
    int rank = __popc(m & ((1u << lane) - 1));       // survivors in lower lanes
    if (keep) out[base + rank] = x[i];
}
```
*Warp-level stream compaction with one atomic per warp. Order inside a warp is preserved; the order between warps follows atomic arrival. Assumes blockDim.x is a multiple of 32, as the full mask needs. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

**Animation: Ballot compaction of 32 values (keep x > 50, real run)**
1. 32 values in one SIMD-group, one per lane. Each lane evaluates x > 50 for its own value.
2. simd_ballot(x > 50) gives every lane the same mask, 0xa5b4b4b4: bit k is set when lane k passes. 16 lanes pass (green).
3. Each passing lane counts the passing lanes below it: popcount(mask & ((1 << lane) - 1)). Lane 2 is first (slot 0), lane 31 last (slot 15). No shared memory, no barrier.

**Metal.** The SIMD-group functions are the same ideas without a mask: they act on the active threads. `simd_shuffle_down(v, delta)` follows the same no-wrap rule (and delta must be the same for every thread), `simd_sum(v)` returns the sum over all active threads to every one of them, and `simd_ballot(expr)` returns a `simd_vote` bitmask of the active threads where expr is true. The spec adds that a thread should only read data from another active thread. Its own reduction example combines `simd_shuffle_down`, threadgroup memory, `threadgroup_barrier` and one `atomic_fetch_add_explicit` per threadgroup: lessons 6 and 7 in one kernel.

```
kernel void shuffle_trace(device const int* x [[buffer(0)]], device int* trace [[buffer(1)]],
                          uint lane [[thread_index_in_simdgroup]], uint w [[threads_per_simdgroup]]) {
    int v = x[lane];
    trace[lane] = v;
    uint step = 1;
    for (uint off = w / 2; off > 0; off /= 2, ++step) {
        v += simd_shuffle_down(v, (ushort)off);
        trace[step * w + lane] = v;
    }
    trace[step * w + lane] = simd_sum(x[lane]);   // the one-call version
}
```
*The MSL kernel behind the shuffle figure, run on an Apple GPU (threads_per_simdgroup = 32).*

**Quiz:** What happens with `if (threadIdx.x % 32 < 16) { v += __shfl_down_sync(0xffffffff, v, 8); }`?
A. It works: lanes 16 to 31 are skipped automatically
B. It is correct, only slower, because the warp diverges
C. Undefined: the mask names lanes 16 to 31, which are alive but never reach the call, so the warp may hang or return garbage
D. It does not compile: shuffles are not allowed inside branches

*Answer:* C. Undefined: the mask names lanes 16 to 31, which are alive but never reach the call, so the warp may hang or return garbage. Every non-exited lane named in the mask must reach the same call. Shuffles in divergent code are fine on Volta and later, but the mask must be 0x0000ffff here. Even then lanes 8 to 15 would read lanes 16 to 23, which are not taking part, so their values are undefined; pass the optional fourth argument, width = 16, so the source stays inside lanes 0 to 15.

**Quiz:** After the five-step `__shfl_down_sync` loop over a full warp, which lanes hold the warp's total?
A. All 32 lanes, since every lane ran the same loop
B. Lanes 0 to 15, the ones that read real values at offset 16
C. Lane 31, the last lane added
D. Only lane 0; broadcast it with `__shfl_sync(0xffffffff, v, 0)` if the other lanes need it

*Answer:* D. Only lane 0; broadcast it with `__shfl_sync(0xffffffff, v, 0)` if the other lanes need it. Each step only makes the lower half meaningful, and lanes without a source keep adding their own value, as the figure's junk in the upper lanes shows. If every lane needs the result, broadcast from lane 0, or use __shfl_xor_sync, where each lane reads lane (its lane XOR off), so every lane ends with the total; the guide notes it is used for tree reduction and broadcast.

## Lesson 8: Occupancy: how many warps fit on an SM at once

An SM hides the latency of a slow operation by switching to another warp. NVIDIA's Nsight Compute guide describes the machinery: each SM is split into four **sub-partitions**, each with its own warp scheduler, register file and execution units, and a warp stays on one sub-partition from launch to completion. Every cycle each scheduler checks its warps; those not stalled waiting for something are **eligible**, and it issues an instruction from one of them. A cycle with no eligible warp is a skipped issue slot. Every resident warp keeps its registers and program counter on chip, so switching costs nothing. That only works if enough warps are **resident** (assigned to the SM at the same time).

**Occupancy** is the ratio of active warps on an SM to the maximum it can hold. It is capped by several per-SM budgets, and whichever runs out first decides how many blocks fit.

How long are the waits? The Best Practices Guide gives about 4 cycles for most arithmetic instructions on compute capability 7.0 and hundreds of clock cycles for a load from global memory. An instruction that uses a result cannot issue until that result exists, so a lone warp is ineligible most of the time. The figure is a toy model of one scheduler with a short 16-cycle load, small enough to count by hand.

**Animation: One scheduler hiding a 16-cycle load (toy model)**
1. Toy model: one scheduler issues one instruction per cycle; a load's result arrives 16 cycles after issue. One warp issues LD and two independent instructions, then USE must wait: 13 of its 17 cycles issue nothing.
2. Two warps: while warp 0 waits, warp 1 is eligible and issues its three. Idle slots before the first result drop from 13 to 10, and 8 instructions finish in 20 cycles.
3. Four warps: only cycles 12 to 15 idle before warp 0's load returns. 16 instructions in 26 cycles, 0.62 per cycle against 0.24 for one warp.
4. Six warps: 6 x 3 = 18 independent instructions cover the 16-cycle wait, so no slot idles before the first result. Warps needed is about latency over independent instructions per warp: 16 / 3, rounded up to 6.
5. Or one warp with more independent work: 4 independent loads issued back to back wait together. 4 loads and 4 uses take 20 cycles; one load at a time, each followed by its use, takes 68.

The last scene is **instruction-level parallelism** (ILP): independent instructions inside one warp hide latency just as extra warps do. Vasily Volkov's GTC 2010 talk *Better performance at lower occupancy* measured it on a GTX 480 running chains of `a = a * b + c`: an SM needed 576 threads to reach peak arithmetic throughput with one independent chain per thread, 320 with two, 256 with three and 192 with four. The same talk shows NVIDIA's own CUBLAS and CUFFT kernels getting faster at lower occupancy. For memory, the same counting is done in bytes in flight (Little's law), which the *GPU memory hierarchy and coalescing* course develops; telling apart a kernel short of warps from one short of independent work, from its stall reasons, is in *GPU profiling and speed-of-light analysis with Nsight*.

**Animation: Threads per SM to reach peak FMA throughput (Volkov, GTX 480)**
1. Published measurements from Volkov's talk, not run here. With no ILP the SM needs 576 threads (18 warps) in flight to keep its arithmetic units busy.
2. Each extra independent chain per thread lowers the threads needed: 320, 256, then 192 with four chains, a third of the no-ILP figure. The talk found no further gain past four.

The budgets for compute capability 9.0 (H100), from the CUDA guide's compute capability tables and the Hopper tuning guide:

- at most **64 resident warps** (2048 threads) per SM;
- at most **32 resident blocks** per SM;
- **65,536** 32-bit registers per SM, at most 255 per thread;
- **228 KB** of shared memory per SM, with 1 KB reserved by CUDA for each block (so one block can use up to 227 KB);
- at most 1024 threads per block.

Other GPUs differ: compute capability 8.6 and 8.9 parts allow 48 warps and 1536 threads per SM, for example. Look up your device instead of memorizing.

To find how many blocks fit, divide each per-SM budget by what one block uses, round down because only whole blocks can be resident, and take the smallest result. Occupancy is then those blocks' warps out of the 64 warp slots. The model below is simplified: it ignores allocation granularity, the fact that real hardware hands out registers and shared memory in fixed-size chunks.

$$
\text{blocks per SM} = \min\left(\left\lfloor\frac{64}{\text{warps/block}}\right\rfloor,\ 32,\ \left\lfloor\frac{65536}{b \cdot r}\right\rfloor,\ \left\lfloor\frac{228\,\text{KB}}{s + 1\,\text{KB}}\right\rfloor\right)
$$
*b = threads per block, r = registers per thread, s = shared memory per block. Blocks per SM is the smallest of 64 over warps per block, 32, 65,536 over b times r, and 228 KB over s plus 1 KB, each rounded down. Occupancy = blocks x warps per block / 64.*

**Predict:** 256-thread blocks, 32 registers per thread, no shared memory. Then the compiler grows the kernel to 64 registers per thread. What happens to occupancy?

*Answer:* At 32 registers a block needs 256 x 32 = 8,192 registers, so 65,536 / 8,192 = 8 blocks fit: 8 x 8 = 64 warps, **100%**. At 64 registers a block needs 16,384, so only 4 blocks fit: 32 warps, **50%**. The Best Practices Guide's rule of thumb follows: 65,536 / 2,048 = 32 registers per thread (2,048 being the threads of 64 full warps) is the most you can use at full occupancy.

**Animation: Occupancy on a compute capability 9.0 SM (simplified model)**
1. Baseline: 8 blocks of 8 warps fill all 64 warp slots. Registers (8 blocks) and the warp limit (8 blocks) bind at the same time.
2. Doubling registers to 64 halves the blocks that fit (4), so 32 of 64 warps: 50%. Registers are allocated per block, all at once.
3. 48 KB of shared memory per block (49 KB with the reserved 1 KB): 228 / 49 rounds down to 4 blocks, 50%. Shared memory is the binding budget here.
4. Tiny blocks of 32 threads: the 32-blocks-per-SM limit binds first, giving 32 warps, 50%, even though registers would allow far more.
5. Huge blocks are coarse: 1024 threads x 40 registers = 40,960 registers, so only 1 block (32 warps) fits. With 256-thread blocks at 40 registers, 6 blocks fit: 48 warps, 75%.

**Animation: Occupancy vs registers per thread (compute capability 9.0)**
1. 256-thread blocks, no shared memory: occupancy stays at 100% up to 32 registers per thread, then falls in steps as fewer whole blocks fit.
2. Add 48 KB of shared memory per block: the curve is capped at 50% (4 blocks) no matter how few registers you use.
3. 1024-thread blocks: the steps are coarse. Above 32 registers occupancy drops straight to 50% because a second block no longer fits, and above 64 the block exceeds the 64 K registers an SM has, so it cannot launch at all.
4. 64-thread blocks: finer steps, since the SM can top up with small blocks. Try other sizes; the model ignores register allocation granularity.

Real allocation is a bit coarser than this model. The Best Practices Guide notes that registers are rounded up to the nearest 256 per warp. Its compute capability 7.0 example: at 37 registers per thread, 128-thread blocks reach 75% occupancy (12 blocks) but 320-thread blocks only 63%, because just four of them fit. Use the occupancy calculator in Nsight Compute (NVIDIA's kernel profiler), `nvcc --ptxas-options=-v` to see register counts, or `cudaOccupancyMaxActiveBlocksPerMultiprocessor` at runtime. That flag makes ptxas, the stage from lesson 3 that turns PTX into machine code and assigns registers, report each kernel's register count. The runtime function returns how many blocks of a given kernel fit on one SM; all of these give theoretical occupancy, and Nsight Compute also reports the achieved occupancy measured during the run, which can be lower.

**Asking the compiler for occupancy.** `__launch_bounds__(maxThreadsPerBlock, minBlocksPerMultiprocessor)` on a kernel promises the largest block size you will ever launch it with and, optionally, how many blocks you want resident per SM. The compiler derives a register limit from that and keeps each thread under it. With `(256, 4)` on compute capability 9.0, 4 x 256 = 1,024 threads must share 65,536 registers, so at most 64 per thread before allocation granularity. The guide recommends at least the one-argument form: without it, a kernel can end up needing too many registers for a large block and fail with too many resources requested for launch.

```
// promise: never launched with more than 256 threads per block,
// and ask the compiler to fit at least 4 such blocks on an SM
__global__ void __launch_bounds__(256, 4)
scaleKernel(float* y, const float* x, float a, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) y[i] = a * x[i];
}
```
*__launch_bounds__ as in the guide's language extensions chapter; launching with more than 256 threads per block would fail. Syntax-checked with clang against a stub header; not run on an NVIDIA GPU.*

> **key:** Higher occupancy is not automatically faster. Low occupancy hurts latency hiding, but past some point extra warps add nothing, and a lower-occupancy kernel can keep more data in registers and avoid spilling (storing values that do not fit in registers out in slower memory). Measure.

**Quiz:** A kernel uses 256-thread blocks, 32 registers and 100 KB of shared memory per block on a compute capability 9.0 GPU. What limits occupancy, and to what?
A. Shared memory: 228 / (100 + 1) gives 2 blocks, 16 warps, 25%
B. Registers, to 100%
C. The 32-blocks-per-SM limit, to 50%
D. Threads per block: 256 is too small, so 12.5%

*Answer:* A. Shared memory: 228 / (100 + 1) gives 2 blocks, 16 warps, 25%. Registers alone would allow 8 blocks, the warp limit 8, the block limit 32. Shared memory allows floor(228 / 101) = 2 blocks, which is the minimum: 2 x 8 = 16 warps of 64, 25%.

**Quiz:** Profiling shows a memory-bound kernel at 50% occupancy. A teammate forces registers down from 64 to 32 per thread so it reaches 100%, and it gets slower. What is the most likely explanation?
A. Occupancy above 50% is impossible on compute capability 9.0
B. Capping registers made the compiler spill values to local memory, which lives in device memory, adding traffic that outweighed the extra warps
C. Higher occupancy always increases bank conflicts
D. The warp size changed to 64

*Answer:* B. Capping registers made the compiler spill values to local memory, which lives in device memory, adding traffic that outweighed the extra warps. Register caps (the -maxrregcount compiler flag or the __launch_bounds__ kernel attribute) trade per-thread registers for more resident warps. If the kernel needs those registers it spills to local memory, which has global-memory latency and bandwidth. The guide warns that more occupancy does not always mean more performance. Bank conflicts (lanes of a warp taking turns at one shared memory bank) depend on access patterns, not occupancy.

## Lesson 9: The same model in Metal: threadgroups, SIMD-groups and dispatch

Apple's **Metal** is its interface for programming its GPUs, and kernels are written in the Metal Shading Language (MSL), a C++-based language. MSL uses the same three-level model under different names. A compute **kernel** runs over a 1D, 2D or 3D **grid** of threads; the grid is divided into **threadgroups** (CUDA's thread blocks), which share **threadgroup memory** (CUDA's shared memory); and a compute unit (the GPU's counterpart of an SM) executes a threadgroup in smaller **SIMD-groups** (CUDA's warps, called wavefronts on AMD GPUs, where AMD's HIP, a near copy of CUDA, runs the same model with 64-wide wavefronts on its data-center GPUs).

On the host, written in Swift or Objective-C, the compiled kernel becomes a compute **pipeline** state object, and launching it is called a **dispatch**.

**Animation: CUDA terms and their Metal counterparts**
1. Left: CUDA. Right: Metal. The hierarchy maps one to one: a grid of threadgroups of threads.
2. The warp maps to the SIMD-group. CUDA fixes the warp at 32 on its GPUs; Metal tells you to query the width (threadExecutionWidth on the pipeline, threads_per_simdgroup in the kernel).
3. Cooperation inside a group: shared memory becomes the threadgroup address space (Metal marks every pointer with the memory it points into, such as device or threadgroup), and the block barrier becomes threadgroup_barrier(mem_flags::mem_threadgroup).
4. Thread block clusters are a CUDA (compute capability 9.0+) feature; the MSL kernel attribute table lists no cluster level.

Index variables are attributes on kernel parameters rather than globals: a double-bracketed tag on a parameter asks Metal to fill it with that value.

- `threadIdx` is `[[thread_position_in_threadgroup]]` (and `[[thread_index_in_threadgroup]]` for the linear id);
- `blockIdx` is `[[threadgroup_position_in_grid]]`;
- `blockDim` is `[[threads_per_threadgroup]]` and `gridDim` is `[[threadgroups_per_grid]]`;
- the global index you computed by hand in CUDA is built in: `[[thread_position_in_grid]]`;
- lanes: `[[thread_index_in_simdgroup]]` and `[[simdgroup_index_in_threadgroup]]`.

The MSL spec defines the grid position the same way CUDA code computes it: $g_x = w_x S_x + l_x$, where $w$ is the threadgroup position, $S$ the threadgroup size and $l$ the thread's position in its threadgroup. The linear index in a threadgroup is $l_y S_x + l_x$, x fastest again.

```
#include <metal_stdlib>
using namespace metal;

kernel void add_arrays(device const float* A [[buffer(0)]],
                       device const float* B [[buffer(1)]],
                       device float*       C [[buffer(2)]],
                       uint i [[thread_position_in_grid]])
{
    C[i] = A[i] + B[i];   // no bounds check needed with dispatchThreads
}

// Swift host side (abridged):
// let n = arrayLength
// let tg = min(pipeline.maxTotalThreadsPerThreadgroup, n)
// encoder.dispatchThreads(MTLSize(width: n, height: 1, depth: 1),
//     threadsPerThreadgroup: MTLSize(width: tg, height: 1, depth: 1))
```
*Vector add in MSL, modeled on Apple's Performing Calculations on a GPU sample, which sizes the grid to exactly the array length.*

**Run it here.** Metal is the GPU API you may have on your own machine. The program below is a complete Swift host for `add_arrays`: it compiles the MSL source at run time, allocates three buffers, dispatches exactly $n$ threads with `dispatchThreads`, waits, and checks every element against the CPU. Save it as add.swift on any Apple Silicon Mac with the Xcode command-line tools, then run `swiftc -O add.swift -o add && ./add`. In one run on an Apple GPU it printed:

```
GPU: width 32, max tg 1024
n = 1000003, mismatches vs CPU: 0, C[n-1] = 30.5
```

So this GPU's SIMD-group width is 32, and n = 1,000,003, a size that no threadgroup width divides, needed no bounds check.

```
import Metal
let src = """
#include <metal_stdlib>
using namespace metal;
kernel void add_arrays(device const float* A [[buffer(0)]],
                       device const float* B [[buffer(1)]],
                       device float* C [[buffer(2)]],
                       uint i [[thread_position_in_grid]]) { C[i] = A[i] + B[i]; }
"""
let dev = MTLCreateSystemDefaultDevice()!
let lib = try! dev.makeLibrary(source: src, options: nil)  // MSL compiled at run time
let pso = try! dev.makeComputePipelineState(function: lib.makeFunction(name: "add_arrays")!)
let n = 1_000_003
let a = (0..<n).map { Float($0 % 97) }, b = (0..<n).map { Float($0 % 13) * 0.5 }
let len = n * MemoryLayout<Float>.stride
let bA = dev.makeBuffer(bytes: a, length: len)!, bB = dev.makeBuffer(bytes: b, length: len)!
let bC = dev.makeBuffer(length: len)!
let cb = dev.makeCommandQueue()!.makeCommandBuffer()!
let enc = cb.makeComputeCommandEncoder()!
enc.setComputePipelineState(pso)
for (k, buf) in [bA, bB, bC].enumerated() { enc.setBuffer(buf, offset: 0, index: k) }
let tg = pso.maxTotalThreadsPerThreadgroup
enc.dispatchThreads(MTLSize(width: n, height: 1, depth: 1),
                    threadsPerThreadgroup: MTLSize(width: tg, height: 1, depth: 1))
enc.endEncoding(); cb.commit(); cb.waitUntilCompleted()
let c = bC.contents().bindMemory(to: Float.self, capacity: n)
let bad = (0..<n).filter { c[$0] != a[$0] + b[$0] }.count
print("GPU: width \(pso.threadExecutionWidth), max tg \(tg)")
print("n = \(n), mismatches vs CPU: \(bad), C[n-1] = \(c[n-1])")
```
*A complete Swift host for the vector add, the one that printed the output above. Here the CPU reads the result straight from the buffer through contents(), with no copy-back step; for profiling, Xcode's GPU frame capture and the Metal System Trace template in Instruments play the role of NVIDIA's Nsight tools.*

**Two ways to dispatch.** `dispatchThreadgroups(_:threadsPerThreadgroup:)` is CUDA's model: you give a count of whole threadgroups, the grid is a multiple of the threadgroup size, and your kernel must bounds-check. `dispatchThreads(_:threadsPerThreadgroup:)` takes the *total* thread count; on GPUs that support **nonuniform threadgroups** (the Apple4 GPU family, which begins with the A11 chip, and later families, per Apple's Metal feature set tables), Metal computes the number of threadgroups itself and makes the edge threadgroups smaller, so no thread lands outside the data. CUDA's `<<<>>>` has no such mode, which is why every CUDA kernel carries the `if (i < N)`.

**Predict:** An image of 1920 x 1080 pixels is processed with 32 x 16 threadgroups using dispatchThreadgroups. How many threadgroups are needed, and how many threads fall outside the image?

*Answer:* $\lceil 1920/32 \rceil = 60$ and $\lceil 1080/16 \rceil = 68$ (1080 / 16 = 67.5), so 60 x 68 = 4,080 threadgroups covering 1920 x 1088 threads. The extra 8 rows add 15,360 threads that must exit early. With dispatchThreads, Metal would instead make the bottom row of threadgroups only 8 threads tall.

**Animation: Apple's example: one thread in a 16 x 16 grid of 8 x 4 threadgroups**
1. From Apple's Creating Threads and Threadgroups article: a 16 x 16 grid split into 2 x 4 threadgroups of 8 x 4 threads. Our thread sits at position (1, 2) in threadgroup (1, 2).
2. Grid position: x = 1 x 8 + 1 = 9, y = 2 x 4 + 2 = 10. This is what [[thread_position_in_grid]] delivers directly.
3. Linear index in the threadgroup: ly x Sx + lx = 2 x 8 + 1 = 17.
4. With a thread execution width of 16 (Apple's hypothetical example), the 32-thread group has 2 SIMD-groups of two rows each: index 17 is SIMD-group 1, lane 1.

**Sizing a threadgroup.** Apple's guidance is to make the threadgroup a multiple of `threadExecutionWidth` and to stay within the pipeline's `maxTotalThreadsPerThreadgroup`, which can differ between two pipelines on the same device because it depends on the kernel's resource use. Apple's example: with a maximum of 512 and a width of 16, use a threadgroup of 16 x 32. The [feature set tables](https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf) list a theoretical maximum of 1024 threads and 32 KB of threadgroup memory per threadgroup on Apple4 and later GPUs.

Synchronization works like CUDA's: `threadgroup_barrier` must be reached by every thread of the threadgroup, and if it sits inside a conditional or loop, all threads must take the same path to it. `simdgroup_barrier` is the SIMD-group analog of `__syncwarp()`.

> **key:** Portable rule for both APIs: never hard-code 32. In CUDA read `warpSize` when it matters; in Metal read `threadExecutionWidth` or `threads_per_simdgroup`. Write correct code that ignores the width, then tune block or threadgroup sizes as multiples of it.

**Quiz:** You port a CUDA kernel to Metal and dispatch it with `dispatchThreads` for exactly N threads. The CUDA version had `if (i >= N) return;` at the top. What should you do with that check?
A. Keep it: Metal always rounds the grid up to whole threadgroups
B. It becomes redundant: with nonuniform threadgroups Metal launches exactly N threads, though keeping it is harmless
C. Replace it with threadgroup_barrier, which skips out-of-range threads
D. Change it to `if (i >= N * threadExecutionWidth)`

*Answer:* B. It becomes redundant: with nonuniform threadgroups Metal launches exactly N threads, though keeping it is harmless. dispatchThreads takes the total thread count and creates smaller edge threadgroups, so no thread position exceeds the data. Apple notes you do not need the position check in that case. With dispatchThreadgroups you would need it, just as in CUDA.

**Quiz:** A Metal kernel assumes a SIMD-group is 32 wide and uses `thread_index_in_threadgroup / 32` to pick a SIMD-group's slot in threadgroup memory. What is the portable fix?
A. Nothing: every Metal GPU uses 32-wide SIMD-groups by specification
B. Use [[thread_position_in_grid]] / 32
C. Add threadgroup_barrier before the division
D. Use [[simdgroup_index_in_threadgroup]] (or divide by threads_per_simdgroup) instead of the constant 32

*Answer:* D. Use [[simdgroup_index_in_threadgroup]] (or divide by threads_per_simdgroup) instead of the constant 32. MSL defines the SIMD-group width as a property you query (threads_per_simdgroup, or threadExecutionWidth on the host) and says the threadgroup is divided into SIMD-groups in an implementation-defined way. The built-in simdgroup_index_in_threadgroup gives the right answer on any GPU.

## Sources

- [CUDA Programming Guide: Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)
- [CUDA Programming Guide: Intro to CUDA C++ (vecAdd)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/intro-to-cuda-cpp.html)
- [CUDA Programming Guide: Writing SIMT Kernels](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)
- [CUDA Programming Guide: Advanced Kernel Programming (SIMT, scheduling)](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html)
- [CUDA Programming Guide: C/C++ Language Extensions](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html)
- [CUDA Programming Guide: Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)
- [CUDA C++ Best Practices Guide (occupancy, divergence)](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [NVIDIA Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)
- [Metal Shading Language Specification (PDF)](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
- [Apple: Creating threads and threadgroups](https://developer.apple.com/documentation/metal/creating-threads-and-threadgroups)
- [Apple: Calculating threadgroup and grid sizes](https://developer.apple.com/documentation/metal/calculating-threadgroup-and-grid-sizes)
- [Hwu, Kirk, El Hajj: Programming Massively Parallel Processors, 4th ed.](https://shop.elsevier.com/books/programming-massively-parallel-processors/hwu/978-0-323-91231-0)
- [CUDA Programming Guide: NVCC, the CUDA compiler (PTX, cubin, -arch)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html)
- [Compute Sanitizer documentation (memcheck, racecheck)](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html)
- [Mark Harris: CUDA Pro Tip, Write Flexible Kernels with Grid-Stride Loops](https://developer.nvidia.com/blog/cuda-pro-tip-write-flexible-kernels-grid-stride-loops/)
- [Mark Harris: Optimizing Parallel Reduction in CUDA (PDF)](https://developer.download.nvidia.com/assets/cuda/files/reduction.pdf)
- [Yuan Lin and Vinod Grover: Using CUDA Warp-Level Primitives](https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/)
- [Nsight Compute Profiling Guide (SM sub-partitions, eligible warps)](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)
- [Vasily Volkov: Better Performance at Lower Occupancy, GTC 2010 (PDF)](https://www.nvidia.com/content/GTC-2010/pdfs/2238_GTC2010.pdf)
- [Apple: Performing Calculations on a GPU (sample)](https://developer.apple.com/documentation/metal/performing-calculations-on-a-gpu)
