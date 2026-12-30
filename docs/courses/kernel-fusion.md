# Kernel fusion: moving fewer bytes through HBM

Why elementwise chains are memory bound, how fusion cuts HBM bytes and launches, vertical, horizontal, epilogue and prologue fusion, fused cross-entropy, the limits, and a lab on what torch.compile fuses.

GPU and accelerators · Core · 7 lessons · about 98 minutes · https://devdump.katkode.com/courses/kernel-fusion

Why it matters: Fusion is justified by moving memory-bound kernels up the roofline.

Prerequisites: [Roofline model and GPU bandwidth measurement](https://devdump.katkode.com/courses/roofline-model.md)

## What you will learn

- Explain why elementwise ops are memory bound using arithmetic intensity and the roofline ridge
- Compute bytes moved and a bandwidth-bound speedup for an op chain before and after fusion
- Distinguish vertical, horizontal, epilogue and prologue fusion and give a real example of each
- Compute the bytes saved by dequantizing in a GEMM's load step and the memory saved by chunked linear plus cross-entropy
- Explain the limits of fusion: on-chip capacity, reductions, recomputation and saved activations
- Describe how TorchInductor scores and applies fusions and how XLA defines a fusion
- Read torch.compile output to count kernels, spot graph breaks and explain why fused BF16 results differ from eager

## Lesson 1: Why chains of elementwise ops are memory bound

Take a chain of the kind that follows a linear layer in a transformer's MLP block: scale each element by a per-channel weight, add a bias, apply GELU, apply dropout. Each step is **elementwise** (also called pointwise): output element i depends only on input element i.

In PyTorch eager mode (the default, where each operation runs the moment Python reaches it, with no view of the ops that follow), every one of those ops is a separate GPU **kernel** (a function launched on the GPU). A kernel reads its inputs from **HBM** (the GPU's off-chip high bandwidth memory), computes, and writes its output back to HBM. The next kernel starts by reading that output again.

**GELU** (Gaussian error linear unit) is the activation function: $\text{GELU}(x) = x \cdot \Phi(x)$, where $\Phi(x)$ is the standard normal cumulative distribution function, the probability that a standard normal random value is below x, so each input is weighted by how likely a typical value falls below it: large positive inputs pass almost unchanged and large negative ones go to about zero. The tanh version that this course uses computes one half of x, times (1 plus the tanh of the square root of 2 over pi, times (x plus 0.044715 times x cubed)): two multiplies for the cube, then one multiply, add, multiply, tanh, add, and two more multiplies, 9 operations if tanh counts as one.

**Dropout** is a training trick against overfitting: it zeroes each element with probability $p$ and scales the survivors by $1/(1-p)$. Backward must zero the same elements, so dropout also saves which ones it kept: a 1-byte-per-element **keep mask**.

The GPU chip holds many **streaming multiprocessors** (the A100 has 108), each a group of cores with its own fast storage: **registers**, private to one thread, and **shared memory**, a small scratchpad shared by a block of threads. Together they are only a few hundred kilobytes per SM, and neither survives the end of a kernel. So a kernel cannot hand its results to the next kernel on chip: everything it passes on goes through HBM, apart from what the L2 cache (40 MB on an A100) happens to keep, and our tensors, 64 MiB each, are too big to stay there.

Our running example: `x` has shape 8192 x 4096 in BF16 (2 bytes per element), so $N = 33{,}554{,}432$ elements and 64 MiB per full tensor. A mebibyte is $2^{20} = 1{,}048{,}576$ bytes, and $33{,}554{,}432 \times 2 = 67{,}108{,}864$ bytes is exactly 64 MiB; bandwidth is quoted in decimal units, so the bandwidth arithmetic writes the same tensor as 67.1 MB (millions of bytes). The weight `w` and bias `b` are per-channel vectors of 4096 elements (8 KiB each), small enough to ignore in most of the arithmetic.

We run it on a model GPU with the A100 80GB datasheet numbers: 2,039 GB/s of HBM bandwidth and 19.5 TFLOPS of non-tensor-core FP32 math. **Tensor cores** are separate units that only do small matrix multiply-accumulate steps (312 TFLOPS in BF16 on the A100); elementwise ops cannot use them, so the regular cores' 19.5 TFLOPS of FP32 is the math roof that applies here.

**Animation: Eager mode: every op is a round trip through HBM**
1. Kernel 1 loads all of x (64 MiB of BF16) from HBM, multiplies each element by its channel weight, and writes the full result t1 back to HBM.
2. Kernel 2 reads t1 straight back from HBM just to add the bias, then writes t2. The data made a full trip off chip and back for one addition per element.
3. Kernel 3 reads t2, applies GELU, writes t3. Each kernel starts from HBM because kernels cannot hand registers or shared memory to the next kernel.
4. Kernel 4 reads t3 and writes the output y plus a 1-byte-per-element keep mask for the backward pass. Four launches, four full reads, four full writes plus a half-size mask write.
5. Fused: one kernel reads x once, keeps every intermediate in registers, and writes only y and the mask. t1, t2 and t3 never exist in HBM.

From the roofline course: a kernel's **arithmetic intensity** is FLOPs per byte moved, and a kernel whose intensity is below the GPU's ridge point (peak FLOP/s divided by peak bytes/s) is limited by memory bandwidth, not math.

NVIDIA's performance guide lists ReLU at 0.25 FLOP/B and says elementwise layers tend to be memory limited because they do few operations per byte. FlashAttention's background section makes the same split: activation, dropout, softmax and layer norm (normalizing each row to zero mean and unit variance) are memory bound; big matmuls are compute bound.

**Animation: Arithmetic intensity of each kernel vs the A100 FP32 ridge**
1. Simplified FLOP counts: GELU is 9 ops with tanh as one, dropout 3 ops per 5 bytes, random number generation ignored. The mul and add kernels do 1 FLOP per 4 bytes moved: 0.25 FLOP/B, the same figure NVIDIA lists for ReLU.
2. The ridge is 19.5 TFLOPS FP32 / 2,039 GB/s = 9.56 FLOP/B. Every eager kernel sits far left of it, so each one runs at memory speed and the math units mostly wait.
3. Fusing does about 14 FLOPs per 5 bytes: 2.8 FLOP/B. Still memory bound, but the bytes are now the minimum possible, so the kernel is as fast as this chain can be.

**Predict:** The GELU kernel does 9 times more math per element than the add kernel. If you replaced the add kernel's body with GELU's, roughly how much slower would that kernel get?

*Answer:* **Almost not at all.** Both kernels move the same 4 bytes per element (read 2, write 2). At 2.25 FLOP/B GELU is still four times below the 9.56 ridge, so the extra math hides under the memory traffic. Time is set by bytes: 134 MB / 2,039 GB/s = 66 microseconds (written us) either way.

This is the key insight behind fusion: in a memory-bound kernel, extra arithmetic is nearly free and extra bytes are what cost time.

> **key:** For memory-bound kernels, runtime is roughly bytes moved / bandwidth. Elementwise ops do so little math per byte that the only lever that matters is how many bytes cross the HBM boundary. Fusion cuts bytes, not FLOPs.

> **warn:** Misconception: "the GPU is slow at GELU because tanh is expensive". Profile first. A standalone GELU kernel on a large tensor is limited by the read and the write of the tensor, not by tanh.

**Quiz:** A colleague profiles the eager chain and sees the GPU's math units are about 5 percent busy during the four elementwise kernels. What does that most likely mean?
A. The kernels are badly written and should use tensor cores
B. The kernels are bandwidth bound: they spend their time waiting on HBM, which is expected at intensities far below the ridge
C. The GPU is thermally throttling
D. The tensor is too small to fill the GPU

*Answer:* B. The kernels are bandwidth bound: they spend their time waiting on HBM, which is expected at intensities far below the ridge. At 0.25 to 2.25 FLOP/B versus a 9.56 ridge, the math units must idle most of the time while memory streams. Tensor cores do not help elementwise ops; the fix is moving fewer bytes, which is what fusion does.

**Quiz:** Which of these operations is most likely compute bound on a modern GPU?
A. Adding a bias to a 64 MiB activation
B. Dropout on a 64 MiB activation
C. An 8192 x 4096 by 4096 x 4096 matrix multiply
D. Layer norm over 4096 channels

*Answer:* C. An 8192 x 4096 by 4096 x 4096 matrix multiply. An M by K matrix times a K by N matrix does M times N times K multiply-adds, each 2 FLOPs, so 2MNK FLOPs: 2 x 8192 x 4096 x 4096 = 275 GFLOP here. Its minimum traffic is reading A (67.1 MB) and B (33.6 MB) and writing C (67.1 MB), about 168 MB, so around 1,600 FLOP/B, far above even the BF16 tensor-core ridge of 312 TFLOPS / 2,039 GB/s, about 153 FLOP/B. The other three are elementwise or reductions with intensity well under 10.

## Lesson 2: Counting bytes: the chain before and after fusion

Now count exactly. Write $N$ for the number of elements and assume BF16 (2 bytes). Each of mul, add and GELU reads one full tensor and writes one: $4N$ bytes each. Dropout reads one tensor, writes the output ($2N$) and writes a boolean keep mask ($N$, 1 byte per element) that backward will need.

**Animation: HBM traffic per kernel (MB), eager vs fused**
1. Eager: mul, add and GELU each read one 67.1 MB tensor and write one (plus 8 KiB for w or b): 134.2 MB each.
2. Dropout reads t3 (67.1 MB), writes y (67.1 MB) and writes a 1-byte keep mask (33.6 MB): 167.8 MB. Eager total: 570.4 MB, or 17 bytes per element.
3. Fused: read x once (67.1 MB), write y (67.1 MB) and the mask (33.6 MB). 167.8 MB total, 5 bytes per element. The three 64 MiB temporaries vanish.

$$
\text{bytes}_{\text{eager}} = 3(2N + 2N) + (2N + 2N + N) = 17N \qquad \text{bytes}_{\text{fused}} = 2N + 2N + N = 5N
$$
*Eager: mul, add and GELU each read 2N and write 2N bytes; dropout reads 2N, writes 2N and writes the N-byte mask: 17N. Fused: read x, write y and the mask: 5N. With N = 33,554,432 (ignoring the 8 KiB w and b) that is 570.4 MB vs 167.8 MB.*

$$
t \approx \frac{\text{bytes}}{\text{bandwidth}}: \quad \frac{570.4\ \text{MB}}{2039\ \text{GB/s}} = 279.8\ \mu s, \quad \frac{167.8\ \text{MB}}{2039\ \text{GB/s}} = 82.3\ \mu s
$$
*Speedup bound = 17N / 5N = 3.4x. Real kernels reach less than peak bandwidth, but the ratio is what fusion buys.*

**Predict:** The chain has four ops. Will fusing it give a 4x speedup?

*Answer:* **About 3.4x in the bandwidth model, not 4x.** Fusion removes the intermediate traffic but not the unavoidable traffic: you must still read x and write y, and the mask write (1 byte per element) is extra output that does not shrink. 17 / 5 = 3.4.

The general rule: speedup = (bytes eager) / (bytes fused), and the fused number is set by the inputs you must read and the outputs you must keep.

**Animation: Bandwidth-only time model at 2,039 GB/s**
1. Eager, if each kernel streams at full bandwidth: 65.8 + 65.8 + 65.8 + 82.3 = 279.8 us. Launch gaps between kernels are ignored here (simplified).
2. Fused: 167.8 MB / 2,039 GB/s = 82.3 us, the same time eager spends on the dropout kernel alone. Speedup 279.8 / 82.3 = 3.40x.

Bytes are not the only cost. Each kernel launch has a fixed CPU and GPU overhead, and on a small tensor the four launches can take longer than the data movement itself. Fusion removes launches too, which is why it helps even tiny tensors. The exact launch cost depends on the system, so the next figure treats it as a slider rather than a fact. Two names you will meet from here on. `torch.compile` is PyTorch 2's one-call compiler for a model, and **TorchInductor** is its default backend: it captures the graph of ops, decides what to fuse, and on GPUs writes each fused kernel in **Triton**, OpenAI's Python-based language for GPU kernels.

Separately, CUDA Graphs attack launch overhead without fusing. CUDA is NVIDIA's GPU programming platform, and a CUDA graph records a sequence of kernel launches once, then replays the whole sequence with a single launch from the CPU. TorchInductor uses them when static analysis shows it is safe and they are enabled. How capture and replay work, and what they cannot handle, is taught in cpu-gpu-coscheduling (lesson 6).

**Animation: Eager vs fused time as tensor size grows (model)**
1. With no launch cost, both lines are pure bandwidth: the fused line is always 17/5 = 3.4x lower (tensors that fit in the L2 cache, 40 MB on an A100, pay less per round trip, so the real gap is smaller there). The points mark our 33.5M element example.
2. Add an assumed 5 us per launch. On small tensors the curves flatten at 20 us vs 5 us: launches dominate and fusion saves launches, approaching a 4x ratio.
3. Raise bandwidth to 8 TB/s. Bytes get cheaper, so fixed launch costs matter up to larger sizes. Fusion helps in both regimes, for different reasons.

```
import torch
import torch.nn.functional as F

def chain(x, w, b):
    h = F.gelu(x * w + b, approximate="tanh")
    return F.dropout(h, p=0.1, training=True)

x = torch.randn(8192, 4096, device="cuda", dtype=torch.bfloat16)
w = torch.randn(4096, device="cuda", dtype=torch.bfloat16)
b = torch.randn(4096, device="cuda", dtype=torch.bfloat16)

y = chain(x, w, b)                # eager: one kernel per op
fast = torch.compile(chain)       # TorchInductor emits Triton for the GPU
y2 = fast(x, w, b)
# Lesson 7's lab runs this chain with TORCH_LOGS to read the fused kernel
```
*The same chain in eager mode and under torch.compile. Dropout uses random numbers, so y and y2 will not be bitwise equal.*

> **key:** Fused bytes = what you must read + what you must keep. Everything in between is the saving. For a chain of k unary elementwise ops on the same tensor with no side outputs, eager moves about k times the fused bytes.

**Quiz:** Same chain, but at inference (dropout disabled, so no mask and no dropout kernel). What is the bandwidth-model speedup from fusing scale, shift and GELU?
A. 3x
B. 1.5x
C. 3.4x
D. 4x

*Answer:* A. 3x. Eager: three kernels at 4N bytes each = 12N. Fused: read x (2N) and write the output (2N) = 4N. 12N / 4N = 3x.

**Quiz:** You fuse the chain but your profiler shows the fused kernel at 140 us instead of the 82 us model. Which explanation fits best?
A. Fusion added too many FLOPs and made it compute bound
B. Fused kernels cannot use HBM
C. BF16 math is emulated in FP32 and is slow
D. The model assumed peak HBM bandwidth; real kernels reach less than peak, so compare against eager measured the same way

*Answer:* D. The model assumed peak HBM bandwidth; real kernels reach less than peak, so compare against eager measured the same way. At 2.8 FLOP/B the fused kernel is still far below the 9.56 ridge, so it is not compute bound. The model is an upper bound on speed: achieved bandwidth is below the datasheet peak. Compare against eager measured the same way.

## Lesson 3: Vertical and horizontal fusion

Lesson 2 fused a straight chain where each op consumes the previous op's output. That is **vertical fusion** (producer-consumer fusion). The intermediate value lives in a register between ops instead of in HBM.

A second kind exists. **Horizontal fusion** merges ops that do *not* depend on each other but run over the same data or the same shape, or are simply batched into one launch, even over different tensors: siblings. The PyTorch 2 paper calls these consumer/consumer fusions, and TorchInductor's scheduler does both kinds.

**Animation: Vertical (producer to consumer) vs horizontal (siblings)**
1. A small graph. Top: a producer-consumer chain. Bottom: two independent reductions that both read x and do not depend on each other.
2. Vertical fusion merges a producer with its consumer: scale, shift and GELU become one kernel, and the values pass between them in registers.
3. Horizontal fusion merges siblings that share an input: one kernel reads x once and computes both sums. Saves one full read of x and one launch.

Horizontal fusion's savings come from two places. If siblings read the same input, the shared read happens once: for our 64 MiB `x`, computing the sum of x and the sum of its squares (each element times itself) in separate kernels reads 134.2 MB, while one kernel reads 67.1 MB (32.9 us instead of 65.8 us at 2,039 GB/s). Matmuls get the same treatment: attention's Q, K and V projections all read the same input, so serving engines such as vLLM concatenate the three weights and run one GEMM.

If siblings read different inputs, there are no shared bytes, but there are fewer launches. That case matters when there are many small tensors, which is exactly the shape of an optimizer step.

**Animation: Two reductions over x: separate vs horizontally fused**
1. Separate kernels: each reduction streams the full 67.1 MB tensor. 134.2 MB total.
2. Fused: one pass loads each element once and updates both accumulators. 67.1 MB total, half the traffic. The outputs are tiny, so writes do not matter here.

**Optimizers are the classic case.** An Adam step applies the same handful of elementwise updates to every parameter tensor, often hundreds of separate tensors. A plain for-loop launches several kernels per tensor.

**Adam**, the most widely used optimizer, keeps two running averages for every weight: $m$ of its gradients $g$ and $v$ of its squared gradients. Each step updates them, $m \leftarrow \beta_1 m + (1-\beta_1)g$ and $v \leftarrow \beta_2 v + (1-\beta_2)g^2$, with decay rates $\beta_1 = 0.9$ and $\beta_2 = 0.999$ by default, then moves the weight by about $\text{lr} \cdot m/(\sqrt{v}+\epsilon)$ after a small bias correction, where lr is the learning rate and $\epsilon$ a tiny constant that avoids division by zero. Every one of those operations is elementwise, so one step is a short elementwise chain run over every parameter tensor.

- `foreach=True` (PyTorch's default on CUDA when you set neither flag) uses multi-tensor kernels that process a list of tensors per launch: horizontal fusion across parameters.
- `fused=True` also merges the elementwise update math into one kernel. PyTorch's docs describe it as theoretically fastest, with both vertical and horizontal fusion.
- NVIDIA's Apex library (a PyTorch extension for mixed precision and fused kernels) has a `FusedAdam` that describes the same two fusions: the update's elementwise ops, and a multi-tensor apply launch that batches all parameters into one or a few launches.

```
import torch
model = torch.nn.Linear(4096, 4096).cuda()

# for-loop: several kernels per parameter tensor
opt_loop = torch.optim.Adam(model.parameters(), lr=1e-3, foreach=False)
# foreach: multi-tensor kernels, horizontal fusion across params
opt_each = torch.optim.Adam(model.parameters(), lr=1e-3, foreach=True)
# fused: one kernel does the whole update (vertical + horizontal)
opt_fuse = torch.optim.Adam(model.parameters(), lr=1e-3, fused=True)
```
*The three Adam implementations in torch.optim. The math is the same; the number of launches and HBM passes differs.*

**Predict:** The foreach Adam is usually faster than the for-loop version. Is there any cost?

*Answer:* **Yes: memory.** PyTorch's docs note that the foreach implementation uses about sizeof(params) (the total size of all parameters) more peak memory than the for-loop, because its intermediates are whole lists of tensors rather than one tensor at a time. Horizontal fusion often trades peak memory for fewer launches.

> **tip:** Quick test for which kind you are looking at: if op B reads op A's output, fusing them is vertical. If A and B are independent but iterate over the same data or the same index space, or are batched into one launch, fusing them is horizontal.

**Quiz:** Which pair is a horizontal fusion opportunity?
A. GELU applied to the output of a bias add
B. Updating 300 parameter tensors with the same Adam formula in one launch
C. A softmax whose output feeds a matmul
D. A dropout applied after GELU

*Answer:* B. Updating 300 parameter tensors with the same Adam formula in one launch. The 300 parameter updates are independent of one another and run the same code, so batching them into one launch is horizontal. The other three are producer-consumer pairs, which is vertical fusion.

**Quiz:** Two sibling kernels each read a different 1 KB tensor. What does horizontal fusion mainly save?
A. Half of the HBM traffic
B. Nothing; fusion only helps when inputs are shared
C. One kernel launch's fixed overhead
D. Register pressure

*Answer:* C. One kernel launch's fixed overhead. No bytes are shared, so traffic is unchanged. With tiny tensors the runtime is dominated by fixed launch cost, and merging two launches into one removes one of those costs.

## Lesson 4: Epilogue fusion, fused softmax and FlashAttention

Elementwise chains are easy to fuse with each other. The harder and very common case is an elementwise op right after a **matmul**, such as a linear layer followed by bias and GELU. The matmul is a library call (cuBLAS, NVIDIA's CUDA linear algebra library) or a carefully tiled template, not a simple loop a compiler can merge into. **Tiled** means each block of threads loads a small tile of each input matrix (here x and W) from HBM into shared memory, multiplies them on tensor cores, and adds the result into its own tile of the output held in registers, so every byte loaded is reused many times. That reuse is what makes a big matmul compute bound.

The answer is **epilogue fusion**. CUTLASS (NVIDIA's open-source CUDA C++ template library for matmuls) describes, in its GEMM design, the **epilogue** as a separate phase after the main loop, where results held in registers are written out and where linear scaling and other elementwise operations can conveniently be applied.

**Animation: Epilogue fusion: finish the math before the tile leaves the chip**
1. A GEMM kernel streams tiles of A and B through tensor cores and accumulates one output tile in registers. This is the compute-bound part.
2. Unfused: the tile is stored to HBM as plain D, then a second kernel reads all of D back, adds bias, applies GELU and writes it again: 134.2 MB of extra traffic.
3. Fused epilogue: bias and GELU are applied to the accumulator tile while it is still in registers, then stored once. The separate kernel and its round trip disappear.

Vendor libraries expose this too. cuBLASLt (a lightweight cuBLAS interface for matmuls with more options) takes an epilogue setting: `CUBLASLT_EPILOGUE_BIAS`, `CUBLASLT_EPILOGUE_RELU_BIAS`, `CUBLASLT_EPILOGUE_GELU_BIAS`, and `CUBLASLT_EPILOGUE_GELU_AUX_BIAS`, where AUX stands for an auxiliary output: it also outputs the GELU input as a separate matrix, described as useful for training. Backward variants such as `CUBLASLT_EPILOGUE_DGELU_BGRAD` apply the GELU gradient and compute the bias gradient in the same call.

TorchInductor can generate matmuls from its own Triton templates with pointwise epilogue fusion instead of calling cuBLAS; its autotuner (`mode="max-autotune"`, which times several candidate kernels and keeps the fastest) chooses when to use them.

**Animation: Linear layer 8192x4096 by 4096x4096 + bias + GELU (model)**
1. 2MNK = 274.9 GFLOP at 312 TFLOPS BF16 = 881.0 us. Its 167.8 MB of minimum traffic would take only 82.3 us, so math dominates.
2. A separate bias + GELU kernel moves 134.2 MB: 65.8 us more, 947 us total. About 7 percent of the layer is pure round trip.
3. Epilogue fused: the extra kernel is gone. For training, a GELU_AUX style epilogue also writes the GELU input for backward: one extra 67.1 MB write, 32.9 us, still half the unfused cost.

> **warn:** Epilogue fusion matters less than elementwise fusion for big GEMMs: the matmul is compute bound and dominates, so removing a 66 us kernel from a 947 us layer saves about 7 percent. It matters more for small or skinny matmuls, where the GEMM itself is short.

**Reductions can be fused too, if the data fits on chip.** Triton's fused softmax tutorial counts that a naive PyTorch softmax over an M x N matrix reads $5MN + 2M$ elements and writes $3MN + 2M$, because max, subtract, exp, sum and divide are separate kernels. A fused kernel loads each row once into SRAM (an SM's on-chip shared memory and registers), does all five steps on chip and writes once: $MN$ reads and $MN$ writes, a theoretical speedup of about 4x. The catch, in the tutorial's own framing: it works for matrices whose rows fit in the GPU's SRAM.

**FlashAttention is fusion of the whole attention block.** In attention, $Q$, $K$ and $V$ (queries, keys and values) are matrices with one row per token: $N$ rows (here $N$ is the sequence length, not lesson 2's element count) and $d$ columns, the head dimension. Standard attention computes the $N \times N$ score matrix $S = QK^T$, writes it to HBM, reads it for softmax, writes $P$, reads $P$ for $PV$. FlashAttention computes matmul, softmax, optional masking and dropout, and the second matmul in one CUDA kernel.

Rows of $S$ are far too long to fit in SRAM, so it adds tiling with a running (online) softmax: it walks a row's keys one tile at a time, keeps a running max and running sum, and rescales the partial output whenever a new tile raises the max. This is a preview: flashattention-3-4 (lesson 1) derives online softmax step by step. It also recomputes attention blocks in the backward pass instead of storing the $N \times N$ matrix. Its paper proves standard attention needs $\Theta(Nd + N^2)$ HBM accesses versus $\Theta(N^2 d^2 M^{-1})$ for FlashAttention, where $M$ is SRAM size (a new meaning for $M$). The paper notes that for typical values, $d$ of 64 to 128 and $M$ around 100 KB, $d^2$ is many times smaller than $M$, so FlashAttention needs many times fewer HBM accesses.

**Predict:** Why could a generic elementwise fuser not have produced FlashAttention on its own?

*Answer:* Attention contains **two matmuls and a row reduction (softmax) whose rows are longer than SRAM**. Merging ops into one kernel is not enough when an intermediate (a full row of S) does not fit on chip. FlashAttention needed an algorithm change: tile over keys, keep a running max and sum, rescale partial outputs, and recompute in backward. Fusion opportunities are limited by what fits on chip, not just by the graph.

**Quiz:** A training step uses `CUBLASLT_EPILOGUE_GELU_AUX_BIAS` instead of `CUBLASLT_EPILOGUE_GELU_BIAS`. Why?
A. AUX makes the forward GELU more accurate
B. AUX disables the bias for the backward pass
C. AUX is required for BF16 outputs
D. Backward needs the GELU input, and AUX writes it out in the same kernel instead of a separate pass

*Answer:* D. Backward needs the GELU input, and AUX writes it out in the same kernel instead of a separate pass. GELU's derivative depends on its input. Without saving the pre-activation, backward would have to recompute it from the matmul. The AUX epilogue writes it as a side output while the tile is already on chip.

**Quiz:** Using the Triton tutorial's count, what is the softmax speedup bound for M = N = 4096?
A. About 2x
B. About 3x
C. About 4x
D. About 8x

*Answer:* C. About 4x. Naive: (5MN + 2M) + (3MN + 2M) = 8MN + 4M element accesses. Fused: 2MN. Ratio (8MN + 4M) / 2MN = 4.0005 for M = N = 4096.

## Lesson 5: Prologue fusion and never materializing the logits

Epilogue fusion finishes work on a matmul's output before it leaves the chip. Its mirror image is **prologue fusion**: work applied to a matmul's *inputs* as each tile is loaded, before the multiply. The prologue here means the load step of the GEMM main loop, where tiles travel from HBM into shared memory and registers.

A tiny example. When an LLM generates one token, a linear layer such as Llama 3 8B's attention output projection multiplies a single 4096-element vector by a 4096 x 4096 weight. Every weight is used once, for 2 FLOPs, so this matrix-vector product (a **GEMV**) is limited by reading the weight. Store the weight in fewer bits and the step gets faster, but only if the narrow weight is widened on chip.

**Weight quantization** stores each weight as a small integer plus a shared scale. With 4-bit integers (int4), groups of 128 consecutive weights in a column share one FP16 scale (some formats also store a zero point), and a weight is rebuilt as scale times integer. Turning the integer back into a 16-bit float is **dequantization**. MARLIN (Frantar, Castro, Chen, Hoefler and Alistarh) describes this grouped layout and the key move: weights are loaded from GPU memory in compressed form and then decompressed in registers right before the multiplication.

**Animation: Dequantize in a separate kernel, or in the GEMV's load step**
1. Unfused: kernel 1 reads the int4 weight and its scales (8.65 MB) and writes a full BF16 copy (33.6 MB) to HBM.
2. Kernel 2, an ordinary BF16 GEMV, reads that 33.6 MB copy back. The narrow format saved nothing: the wide weight crossed HBM twice.
3. Prologue fused: the GEMV loads int4 tiles and scales, widens them in registers and multiplies at once. The BF16 weight never exists in HBM; only 8.65 MB is read.

$$
\underbrace{8.65}_{\text{read int4}} + \underbrace{33.55}_{\text{write BF16}} + \underbrace{33.55}_{\text{GEMV reads}} = 75.76\ \text{MB} \qquad \text{vs} \qquad 8.39 + 0.26 = 8.65\ \text{MB fused}
$$
*A 4096 x 4096 weight is 33.55 MB in BF16 and 8.39 MB in int4; 32 x 4096 FP16 group scales add 0.26 MB. The 8 KiB input and output vectors are ignored.*

**Predict:** You quantize a layer's weight to int4 but dequantize it with a separate kernel before a normal BF16 GEMV. Is this decode step faster than never quantizing at all?

*Answer:* **No, it is slower.** In the bandwidth model at 2,039 GB/s, the unfused pair moves 75.76 MB, 37.2 us, while a plain BF16 GEMV reads 33.55 MB, 16.5 us. Only the fused GEMV reads just 8.65 MB, 4.2 us: 3.9x faster than BF16.

Quantization saves time only if the full-precision weight never exists in HBM. That is a fusion question, not a quantization question.

**Animation: One decode GEMV, 4096 x 4096 weight (bandwidth model)**
1. Baseline: a BF16 GEMV reads 33.55 MB of weight, 16.5 us at 2,039 GB/s (the A100 80GB figure this course uses).
2. Separate dequant kernel: read 8.65 MB, write 33.55 MB, read 33.55 MB again: 37.2 us, more than twice the unquantized time.
3. Dequant in the GEMV's load step: 8.65 MB, 4.2 us. The 3.9x gain over BF16 is the ratio of bytes, 33.55 / 8.65.

MARLIN reports this in practice: for 4-bit weights it measures about 3.9x over FP16 on an NVIDIA A10 for batch sizes up to 16 to 32, falling toward 1.5x at batch 128 as the problem becomes compute bound. Its estimate of why: each input token costs 2 FLOPs per weight, and the GPU can execute 100 FLOPs in the time it takes to load one 4-bit weight, so memory dominates until the batch reaches about 50. To keep the dequantization from becoming the new bottleneck, MARLIN converts two int4 values at once with bit tricks instead of plain type casts, and overlaps the dequantization of the next tile with tensor-core math on the current one.

Compilers have the same hook. TorchInductor's config has a `prologue_fusion` option, commented "fuse pointwise into template prologues": a pointwise op on a matmul input can be folded into the loads of a generated Triton matmul.

A second, even bigger saving in LLM training sits at the very end of the model, and it is on the matmul's output side, not the prologue: the matmul is fused with the loss that consumes its output, chunk by chunk. The **LM head** is the final linear layer that turns each token's hidden vector into one score per vocabulary entry: the **logits**. In torchtune's Llama 3 8B builder the hidden size is 4,096 and the vocabulary has 128,256 entries. Training then applies **cross-entropy**: a softmax over each row of logits, and the loss is minus the log of the probability given to the correct next token.

For 8,192 tokens, the logits are 8,192 x 128,256 BF16 values: 2.10 GB in a single tensor, from a layer whose input (the hidden states) is only 67.1 MB.

In eager PyTorch, `F.cross_entropy` runs `log_softmax` and then a negative log-likelihood (NLL) loss, and autograd (PyTorch's automatic differentiation engine) saves log_softmax's *output* for backward (its backward formula takes the result, not the input). So eager writes the 2.10 GB logits and a 2.10 GB log-probability tensor that stays alive until backward. Backward then makes two more: NLL's backward writes a full 2.10 GB gradient of the log-probabilities (zero except at the targets), and log_softmax's backward combines it with the saved result into a 2.10 GB gradient of the logits. At that moment three logit-sized tensors (6.30 GB) are alive even if the logits were freed, and four (8.40 GB) if the model also returns the logits.

The Liger Kernel paper (Hsu et al., LinkedIn) gives a bigger case: Gemma's 256k vocabulary with batch 8 and sequence 4,096 makes a 16.8 GB BF16 logit tensor, a huge spike in peak memory.

Liger's **FusedLinearCrossEntropy** (FLCE) fuses the LM head matmul with the loss and never builds the full logit matrix. It flattens batch and sequence into rows of hidden states, then handles one chunk of rows at a time:

1. compute the chunk's logits with the LM head weight (a smaller matmul);
2. run Liger's cross-entropy kernel on them, which computes the loss and, in the same pass, the logit gradient (softmax probabilities minus the one-hot target, a vector that is 1 at the correct token and 0 elsewhere), stored in place over the logits;
3. use that gradient at once: multiply by the weight to get the chunk's hidden-state gradient, and add the chunk's share into the weight gradient.

The gradient work moves into the forward pass, so nothing logit-sized waits around for backward.

$$
x = W^{\top} h, \quad \nabla_x L = y - t, \quad \nabla_h L = W \nabla_x L, \quad \nabla_W L = \sum_h h\,(\nabla_x L)^{\top}, \qquad \text{chunk} = 2^{\lceil \log_2 \lceil BT / \lceil V/H \rceil \rceil \rceil}
$$
*Liger's formulas: W is H x V, h one row of hidden states, y the softmax, t the one-hot target. With BT = 8,192 rows, V = 128,256 and H = 4,096, V/H rounds up to 32, so the chunk is 256 rows and there are 32 chunks.*

**Animation: Chunked linear plus cross-entropy (simplified from Liger)**
1. The weight gradient is allocated once: 128,256 x 4,096 in BF16 is 1.05 GB, the same size as W, and any training step needs it anyway.
2. Take the first 256 rows and compute their logits only: 256 x 128,256 BF16 is 65.7 MB, not 2.10 GB.
3. The cross-entropy kernel returns this chunk's loss and writes the gradient y minus t over the logits, so the chunk never holds logits and gradient at once.
4. Use the gradient immediately: this chunk's hidden-state gradient, and its share of the weight gradient. Simplified: Liger also rescales chunk gradients when the loss is a mean over all rows.
5. Next chunk reuses the same 65.7 MB of space. After 32 chunks the loss and all gradients exist and no full logit matrix ever did.

**Animation: Peak logit-sized memory for one loss, 8,192 tokens (GB)**
1. Eager with the logits kept: during log_softmax's backward the logits, saved log-probabilities, their gradient and the logit gradient are all alive: 4 x 2.10 = 8.40 GB.
2. Even if the logits are freed after log_softmax, that backward step holds the saved log-probabilities, their gradient from NLL and the new logit gradient: 3 x 2.10 = 6.30 GB.
3. FLCE holds one 256-row chunk at a time: 0.066 GB, 32 times less than one full logit tensor.

> **key:** This fusion is about capacity more than time. The LM head matmul is 2 x 8,192 x 4,096 x 128,256 = 8.6 TFLOP per pass, about 27.6 ms at 312 TFLOPS, while writing 2.10 GB of logits takes about 1.0 ms at 2,039 GB/s. Chunking keeps the FLOPs the same; what it buys is gigabytes of peak memory for bigger batches, longer sequences or bigger vocabularies.

> **tip:** Liger's cross-entropy kernel computes the softmax with online softmax, a running max and normalizer in one streaming pass over the row. flashattention-3-4 (lesson 1) derives it; this lesson only counts bytes. In code, Liger exposes FLCE as `LigerFusedLinearCrossEntropyLoss()`, called as `loss_fn(model.weight, hidden, target)`.

**Quiz:** A team stores LLM weights in int4, but decode is no faster than with BF16 weights. The profiler shows a dequantize kernel before every matmul. What is the fix?
A. Use int8 instead, since int4 is too slow to decode
B. Increase the batch size so the matmul becomes compute bound
C. Run the dequantize kernels on a separate stream
D. Dequantize inside the matmul's load step so the BF16 weight is never written to HBM

*Answer:* D. Dequantize inside the matmul's load step so the BF16 weight is never written to HBM. The separate kernel writes the full BF16 weight and the matmul reads it back, so HBM traffic exceeds plain BF16 (75.76 MB vs 33.55 MB in this lesson's example). Fusing the dequantization into the prologue reads only the 8.65 MB of int4 and scales. A larger batch changes the regime but does not remove the wasted round trip.

**Quiz:** You halve FLCE's chunk from 256 rows to 128. What happens to peak logit memory and to the LM head's total FLOPs?
A. Peak logit memory halves; total FLOPs stay the same
B. Both halve
C. Peak memory stays the same; FLOPs halve
D. Peak memory halves; FLOPs double because of recomputation

*Answer:* A. Peak logit memory halves; total FLOPs stay the same. Each chunk's logits are chunk x V values, so 128 rows hold half of 65.7 MB. Every row is still projected once and its gradients computed once, so the total matmul work is unchanged; smaller chunks only mean more, smaller matmuls, which can lower GPU utilization. That is why Liger sizes the chunk so its logits are about as large as the hidden-state input (BT x H), not smaller.

## Lesson 6: Limits of fusion and how compilers decide

If fusion is so good, why not fuse a whole model into one kernel? Because a kernel has hard limits:

- **On-chip capacity and register pressure.** Every value kept live across fused ops occupies registers or shared memory. Too many live values means fewer threads resident per SM (lower occupancy) or spills to slower memory. Triton's softmax tutorial targets rows that fit in SRAM for exactly this reason.
- **Reductions and different shapes.** A reduction changes the iteration space; its consumers need the finished result. Fusing reduction, broadcast and another reduction (layer norm's pattern) needs backend support; the PyTorch 2 paper notes Inductor supports it for its Triton (GPU) backend but not its C++ (CPU) backend.
- **Access order.** If a producer writes in forward order but the consumer reads in reverse, the paper's example, the two cannot be fused.

**Worked count: layer norm.** Layer norm normalizes each row and then applies a per-channel affine map: $y = \frac{x - \text{E}[x]}{\sqrt{\text{Var}(x) + \epsilon}} \cdot w + b$, as Triton's layer norm tutorial writes it. Ivanov et al. call softmax and layer norm statistical normalizations: one or more reductions whose result is then applied by a map. In their BERT training measurements, matmuls were over 99% of the FLOPs but only 61% of the runtime, and 37% went to memory-bound operators like these.

Written op by op over our 8192 x 4096 BF16 tensor, layer norm is four kernels. The mean kernel reads x ($2N$ bytes), the variance kernel reads x again ($2N$), normalize reads x and writes $\hat{x}$ ($4N$), and the affine kernel reads $\hat{x}$ and writes y ($4N$): $12N$ in all, plus tiny per-row statistics. PyTorch's own `layer_norm` is already one native kernel (for aligned inputs like ours); the four-kernel version is what writing it op by op costs.

**Animation: Layer norm over 8192 x 4096 BF16: HBM traffic (MB)**
1. Four kernels: mean and variance each read x (67.1 MB), normalize reads x and writes x-hat (134.2 MB), affine reads x-hat and writes y (134.2 MB). Total 402.7 MB, 197.5 us at 2,039 GB/s.
2. One kernel per row: read x once, write y once, plus the per-row mean and 1/std in FP32 (64 KiB) that backward reuses. 134.3 MB, 65.9 us: a 3.0x bound, like the inference chain in lesson 2.

The fused version depends on the row fitting on chip. A 4096-wide BF16 row is 8 KiB. Triton's tutorial kernel walks the row three times (mean, variance, then normalize and store), and the count above treats the second and third passes as hits in on-chip cache, not HBM reads (simplified). The tutorial's wrapper refuses rows wider than 64 KB. Wider rows still work with the same loop, but each pass may then stream the row from L2 or HBM again; the other option is to split the reduction across several programs and combine partial statistics afterwards. Both cost extra traffic. Writing these kernels, including the backward pass, belongs to the triton-kernels course; here only the counting matters.

- **Library boundaries.** XLA (Accelerated Linear Algebra, the machine learning compiler used by JAX and TensorFlow) notes in its GPU docs that vendor libraries such as cuBLAS and cuDNN (NVIDIA's deep neural network library) are fast and verified but often preclude complex fusion; that is why epilogues and Triton templates exist.
- **Recomputation.** Merging a producer into several consumers duplicates its work in each one. TorchInductor's inlining does this deliberately for cheap pointwise bodies when thresholds are met.
- **Training needs saved activations.** The FlashAttention paper points out that intermediates still have to be written to HBM for the backward pass, which reduces the benefit of naive fusion.

**Animation: Training the chain: save the GELU input or recompute it?**
1. Backward needs GELU's input t2. Eager already wrote t2 to HBM, so it costs no extra traffic there: 570.4 MB.
2. A fused kernel never stores t2. Writing it as a side output adds 67.1 MB: 234.9 MB, speedup over eager falls from 3.40x to 2.43x.
3. Since x is saved anyway (the weight gradient needs it), backward can recompute t2 = x times w plus b for 2 FLOPs per element. Forward stays at 167.8 MB.

PyTorch automates that last choice. AOTAutograd (ahead-of-time autograd: the part of `torch.compile` that builds the backward graph at compile time) traces a joint forward and backward graph and splits it with a min-cut algorithm that optimizes memory: it chooses the set of tensors handed from forward to backward that costs the fewest bytes, and as part of it rematerializes (recomputes in backward) activations that are cheap to recompute. FlashAttention makes the same trade by hand: store the output and softmax statistics, recompute attention blocks in backward.

**Then who fuses a whole model?** Some systems now do, for low-batch decoding. Hazy Research's [Llama-1B megakernel](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles) (2025) merges a forward pass that engines run as around a hundred kernels into one, because each boundary stalls weight loading: straggler blocks of the previous kernel, launch cost (CUDA Graphs shrink it but do not remove it) and the wait for the next kernel's first loads. It works within the limits above rather than lifting them: an on-GPU interpreter runs a per-SM instruction list scheduled ahead of time (such as fused RMS norm, QKV and RoPE), shared memory is split into pages handed to the next instruction so its loads start early, and counters in global memory replace the ordering kernels gave for free. On an H100 they report 78% of memory bandwidth, where vLLM and SGLang used at most 50%. [Mirage Persistent Kernel](https://github.com/mirage-project/mirage/tree/mpk) is a compiler and runtime that does this automatically, computation and communication of multi-GPU inference in one launch.

**How TorchInductor decides.** After lowering (translating each PyTorch op into Inductor's own loop-level description of what it computes), the scheduler wraps each buffer (a tensor the generated code writes) in a node and derives dependency edges from memory reads and writes. Two functions drive fusion: `can_fuse(a, b)` (legality plus heuristics; the paper's example is that with `config.aggressive_fusion=False` it refuses nodes that share no memory accesses, which current source enforces with a minimum shared-bytes threshold) and `score_fusion(a, b)` (ranks by category, estimated bytes saved, then graph distance). A greedy loop applies the best legal fusions until none remain.

**Animation: TorchInductor's greedy fusion loop (simplified)**
1. Start with one scheduler node per buffer. Simplified: Inductor usually inlines pointwise ops during lowering, so a real graph arrives partly fused.
2. can_fuse checks dependency edges and legality. sum_x shares a read of x with scale, so it is a horizontal candidate.
3. score_fusion orders by fusion category, then estimated bytes of memory traffic saved, then shorter distance in the original graph. Producer-consumer pairs save a whole 64 MiB write and read.
4. Apply each candidate that is still legal. Pending candidates that pointed at merged nodes are rewired to the new fused node.
5. Fusions can open new opportunities, so the loop runs again until a round finds nothing. Here the pointwise group and sum_x may merge horizontally.
6. Next round: no candidates remain, so the loop exits. Each remaining node becomes one generated Triton kernel.

**XLA** takes the same view and calls fusion its single most important optimization. Its GPU docs state two invariants: a fusion always compiles to exactly one GPU kernel, and no intermediate inside a fusion is materialized in HBM. For more advanced fusions that include a matmul or softmax, XLA:GPU generates code through Triton.

**Animation: PyTorch 2 ablation: geomean speedup over eager (A100, HF fp16)**
1. Inference, geometric mean (geomean) over HuggingFace (HF) models in 16-bit floats; the ablation switches off one pass at a time. Fusion off: 1.91x drops to 1.68x; inlining off: 1.58x. The passes overlap heavily, so either alone recovers most of the benefit.
2. Training: 1.45x, 1.27x, 1.31x. Without both passes, compiled code is slower than eager (0.80x and 0.59x) because decompositions split big ops into small primitives that only fusion recombines.

> **key:** A fusion is worth it when it removes HBM round trips or launches without blowing the on-chip budget or recomputing expensive work. Compilers estimate bytes saved, check legality, and fuse greedily; in training they also choose between saving and recomputing activations.

**Quiz:** A compiler fuses an expensive producer (many FLOPs per element) into 6 different consumers by inlining it into each. What is the risk?
A. None, fusion never adds work
B. It always breaks numerical correctness
C. The producer's math now runs 6 times, which can turn a memory-bound saving into a compute cost
D. It forces the output into FP32

*Answer:* C. The producer's math now runs 6 times, which can turn a memory-bound saving into a compute cost. Inlining duplicates the producer body into every consumer. For cheap pointwise ops the duplicated math is free under the memory bound; for expensive ones it can cost more than the HBM round trip it saved. Inductor inlines only when thresholds are met.

**Quiz:** In the PyTorch 2 ablation, disabling both fusion and inlining made compiled models slower than eager. Why?
A. torch.compile adds Python overhead per op
B. Inductor decomposes large operators into many primitives and relies on fusion to recombine them
C. Triton kernels are slower than CUDA kernels
D. Graph breaks increase without fusion

*Answer:* B. Inductor decomposes large operators into many primitives and relies on fusion to recombine them. The paper explains that decompositions break large optimized operators into smaller primitive ops, and fusion recombines them. Without fusion and inlining each primitive becomes its own kernel with its own HBM round trip, so the result is slower than eager's hand-written kernels.

**Quiz:** A fused kernel for a long row-wise reduction starts spilling registers and runs slower than two unfused kernels. Which fix matches what FlashAttention and Triton tutorials do?
A. Tile the reduction so each block of the row fits on chip, carrying running statistics between tiles
B. Fuse even more ops into the kernel
C. Switch to FP64 to get more registers
D. Disable the GPU's L2 cache

*Answer:* A. Tile the reduction so each block of the row fits on chip, carrying running statistics between tiles. Fusion is bounded by on-chip capacity. Tiling with running statistics (as in FlashAttention's online softmax) keeps the working set small while still avoiding HBM round trips for intermediates.

## Lesson 7: Lab: watching torch.compile fuse, break and differ

Time to watch a compiler fuse. This lab takes the chain from lessons 1 and 2 (scale, shift, GELU, dropout) and asks three questions. How many kernels did `torch.compile` make? What happens when a **graph break** splits the chain? Do fused results match eager bit for bit?

How it was run: the PyTorch scripts were not run for this course, so they are labelled *not run here* and the PyTorch output shown is the output published in PyTorch's own docs. The byte models are computed by script, and the CPU and numerics demos were run in C and NumPy on one CPU thread.

```
# not run here. Needs PyTorch 2.x: on a CPU Inductor emits C++, on a CUDA GPU Triton.
# Run as: TORCH_LOGS="graph_breaks,fusion,output_code" python lab.py
import torch
import torch.nn.functional as F

def chain(x, w, b):
    h = F.gelu(x * w + b, approximate="tanh")
    return F.dropout(h, p=0.1, training=True)

dev = "cuda" if torch.cuda.is_available() else "cpu"
x = torch.randn(8192, 4096, device=dev, dtype=torch.bfloat16)
w = torch.randn(4096, device=dev, dtype=torch.bfloat16)
b = torch.randn(4096, device=dev, dtype=torch.bfloat16)

# Python equivalent of the env var:
# torch._logging.set_logs(graph_breaks=True, fusion=True, output_code=True)
fast = torch.compile(chain)
y = fast(x, w, b)   # first call compiles and prints the generated code
```
*Not run here. fusion and output_code come from the PyTorch TORCH_LOGS recipe (Inductor's fusion decisions, the generated Triton or C++ code); graph_breaks is another TORCH_LOGS option that prints every break and its reason.*

What to look for, using the published run in PyTorch's TORCH_LOGS recipe. It compiles a two-op function, `z = x + y` then `z + 2`, on a CUDA GPU. The output code holds a single Triton kernel, `triton_poi_fused_add_0`, with a comment listing both source nodes it absorbed (`[z, add_1]`), and the wrapper's call function launches it once with `triton_poi_fused_add_0.run(...)`.

So the recipe for counting is: read the call function at the bottom of the output code and count the launches (`.run(` lines on a GPU, calls into generated C++ on a CPU). For our chain, look for one kernel that loads x, w and b, does the multiply, the add, the tanh and dropout's random keep test, and stores y (the lab's tensors do not require gradients, so no keep mask is saved). A tiny extra call that draws dropout's random seed may also appear; it moves a few bytes. Any other full-size kernel the call function launches is a separate HBM round trip.

**Animation: The fused kernel from the PyTorch recipe's published log**
1. The signature is the first clue: two input pointers (x, y) and one output pointer. The intermediate z has no pointer at all, so it can never be written to memory.
2. Each program instance handles XBLOCK consecutive elements; the mask turns off lanes past the 4 elements of the 2 x 2 tensor.
3. One load per input. These are the only reads from global memory in the whole function.
4. z = x + y is tmp2, a register value. The second add uses it straight away. This is vertical fusion as it appears in generated code.
5. One store of the final result. Two ops, one launch, 2 reads and 1 write per element instead of 2 reads and 2 writes plus a re-read.

On a laptop without a GPU the same lab still works, because TorchInductor also has a CPU backend. The PyTorch 2 paper describes it: it generates C++ with OpenMP (compiler directives that split a loop across CPU threads), in a vectorized variant that maps most operations to PyTorch's `at::vec::Vectorized` class (several elements at a time, 16 floats with AVX-512) and a plain variant, both parallelized with `#pragma omp for`. The scheduler is shared, though some fusion rules are backend specific (lesson 6 notes reduction-broadcast-reduction fusion is Triton only), so for this pointwise chain a CPU run shows one fused C++ loop where a GPU run shows one Triton kernel.

To see the effect of such a loop without PyTorch, the next demo is hand-written C that mimics it (it is not Inductor output): three separate loops over FP32 arrays versus one fused loop, on 16,777,216 elements (67.1 MB per array) on one CPU core.

```
#define C 4096   /* channels; n = 4096 rows x 4096 */
void k_mul(const float*x,const float*w,float*o,long n){
  for(long r=0;r<n;r+=C) for(int c=0;c<C;c++) o[r+c]=x[r+c]*w[c]; }
void k_add(const float*x,const float*b,float*o,long n){
  for(long r=0;r<n;r+=C) for(int c=0;c<C;c++) o[r+c]=x[r+c]+b[c]; }
void k_relu(const float*x,float*o,long n){
  for(long i=0;i<n;i++) o[i]=x[i]>0?x[i]:0; }
void fused_relu(const float*x,const float*w,const float*b,float*o,long n){
  for(long r=0;r<n;r+=C) for(int c=0;c<C;c++){
    float v=x[r+c]*w[c]+b[c]; o[r+c]=v>0?v:0; } }
static inline float gelu(float v){
  return 0.5f*v*(1.f+tanhf(0.7978845608f*(v+0.044715f*v*v*v))); }
/* k_gelu and fused_gelu: the same pattern with gelu() in place of ReLU.
   Unfused: k_mul(x,w,t1); k_add(t1,b,t2); k_relu(t2,y)  (or k_gelu)
   Each function is noinline; timed best of 5 repetitions.
   Built with: cc -O2 fuse.c -lm   (Apple clang 21, one thread) */
```
*Run on one CPU thread. FP32 arrays: three loops move 24 bytes per element (each reads 4 and writes 4), the fused loop moves 8, so the bandwidth bound is 3x.*

**Animation: Measured on one CPU core, 16.8M FP32 elements (ms)**
1. ReLU chain: 3.52 ms for three loops (they stream about 114 GB/s) versus 1.29 ms fused. Three runs gave 2.70x to 2.76x, close to the 3x byte bound.
2. GELU chain: 31.1 ms versus 30.1 ms, only 1.03x. The fused loop spends about 1.8 ns per element, while streaming its 8 bytes takes under 0.1 ns.

Why the GELU chain barely moved: this build calls the C library's `tanhf` one element at a time, so the loop is limited by math, not memory. Rebuilt with `-fveclib=Accelerate` so the compiler can call a vectorized tanh, the same loops took 14.4 ms and 13.0 ms: faster, but still only 1.11x from fusion.

This is lesson 1's rule seen from the other side. Fusion removes bytes, so it pays only when a kernel sits below the ridge. In this course's A100 model, GELU at 2.25 FLOP/B is far below the ridge and fusion wins; on one CPU core with a slow tanh, the same op sits above it. Check which side of the ridge a kernel is on before expecting a fusion speedup.

**Predict:** While debugging, you add `print("shifted")` between the shift and the GELU inside the compiled function. It still runs. What happens to the fused kernel and to the HBM traffic?

*Answer:* **The chain splits in two.** Printing is a graph break: Dynamo (TorchDynamo, the front end of `torch.compile` that traces Python code into graphs) compiles the graph traced so far, runs the print in normal Python, then resumes tracing in a new graph (PyTorch docs). Graph 1 (scale, shift) must hand its result t2 to graph 2 (GELU, dropout) through memory.

In lesson 2's training model (with the keep mask): graph 1 reads x and writes t2 ($4N$), graph 2 reads t2 and writes y and the mask ($5N$): $9N$ = 302.0 MB, 148.1 us, against $5N$ = 167.8 MB, 82.3 us for the unbroken chain. Still faster than eager's 279.8 us, but one stray print cost 1.8x.

**Animation: A graph break forces an HBM round trip**
1. Dynamo hits the print and compiles what it has so far: graph 1 computes scale and shift, and its output t2 must be stored in HBM because the graph ends there.
2. Control returns to normal Python, which runs the print. No tensor work happens here, but the fused chain has already been cut.
3. Dynamo resumes in graph 2, which reads t2 back to apply GELU and dropout. 9N bytes in total instead of 5N.
4. Remove the print and the whole chain is one graph again: one kernel, x in, y and mask out, no t2.

```
# not run here; continues lab.py (x, w, b and chain come from there)
import torch, torch.nn.functional as F

def chain_dbg(x, w, b):
    t = x * w + b
    print("shifted")            # graph break
    return F.dropout(F.gelu(t, approximate="tanh"), p=0.1, training=True)

torch._logging.set_logs(graph_breaks=True)   # same as TORCH_LOGS="graph_breaks"
torch.compile(chain_dbg)(x, w, b)            # runs, and logs the break and its reason
torch._dynamo.reset()                        # drop cached graphs so the next call recompiles
try:
    torch.compile(chain_dbg, fullgraph=True)(x, w, b)  # errors at the break instead
except Exception as e:
    print("fullgraph:", type(e).__name__)

# count launched kernels (reading profiles is taught in gpu-profiling-sol)
from torch.profiler import profile, ProfilerActivity
fast = torch.compile(chain); fast(x, w, b)   # compile outside the profile
acts = [ProfilerActivity.CPU] + ([ProfilerActivity.CUDA] if torch.cuda.is_available() else [])
with profile(activities=acts) as prof:
    fast(x, w, b)
print(prof.key_averages().table(row_limit=15))
```
*Not run here. PyTorch's docs recommend fullgraph=True to find and remove graph breaks: it always captures a single graph or raises an error.*

Prints are one common break. PyTorch's list of common graph breaks also names data-dependent operations: control flow that depends on tensor values, and direct reads of tensor data such as `.item()`. For `.item()` the docs suggest `torch._dynamo.config.capture_scalar_outputs = True`. Every break is a place where fusion stops and a tensor goes through memory.

For a visual map from each original op to the kernel that absorbed it, PyTorch documents provenance tracking: run with `TORCH_TRACE=<dir> INDUCTOR_PROVENANCE=1`, then open the log with the tlparse tool and its `--inductor-provenance` flag.

Fused code also rounds differently. TorchInductor's config file explains why: PyTorch eager computes BF16 and FP16 ops by upcasting the inputs to FP32 and downcasting the result, and when two low-precision ops are fused, Inductor drops the downcast and upcast pair between them. Its comment adds that Inductor's results should typically be closer to an FP64 reference. Setting `emulate_precision_casts` (environment variable `TORCHINDUCTOR_EMULATE_PRECISION_CASTS=1`) keeps those roundings to match eager.

To see the size of the effect, a NumPy script emulated both orders for scale, shift and GELU on 1,048,576 BF16 inputs (256 x 4096). Eager-style rounds t1, t2 and the output to BF16; fused-style keeps t1 and t2 in FP32 and rounds once. 36.91% of outputs differed bitwise, the largest difference was 0.03125, and on all but 11 of the 387,026 elements where they differed, the fused value was the closer one to FP64.

**Animation: Error against an FP64 reference (NumPy emulation)**
1. Mean absolute error over 1,048,576 outputs: 10.44e-4 when every intermediate is rounded to BF16, 5.67e-4 when only the output is. Simplified: real kernels use their own tanh.
2. Worst case: 266.1e-4 versus 155.7e-4. Fused is not less correct than eager; it is more accurate and different.

> **warn:** `torch.testing.assert_close` defaults for BF16 are rtol 1.6e-2 and atol 1e-5. In the emulation, eager vs fused failed them on 1.16% of elements, all small outputs. Example: x times w plus b is -0.000160 in FP32, but eager's rounded t1 cancels exactly against b, so eager outputs 0 where fused gives -8.01e-5 (FP64 agrees with fused). Compare both against a higher-precision reference. Bitwise equality is the deterministic-inference course's topic.

**Quiz:** A compiled training step logs a graph break every step at `loss.item()`, used to print the loss. What is the best fix?
A. Set fullgraph=False so the break is allowed
B. Lower the BF16 tolerance in the tests
C. Move the .item() call outside the compiled function, or set capture_scalar_outputs as the docs suggest, so the step compiles as one graph
D. Disable fusion so the break no longer matters

*Answer:* C. Move the .item() call outside the compiled function, or set capture_scalar_outputs as the docs suggest, so the step compiles as one graph. fullgraph=False is already the default and is what allows the break. A data read like .item() ends the graph, so the tensors around it go through memory. Moving it out of the compiled region (or capturing scalar outputs) keeps the step as one graph. Tolerances and disabling fusion do not address the break.

**Quiz:** At inference (no dropout), compiled BF16 outputs differ from eager in about a third of elements, by at most a few BF16 steps. What is the most likely cause?
A. The fused kernel keeps intermediates in FP32 and rounds once, while eager rounds after every op
B. Dropout masks differ between runs
C. Inductor has a bug and the compiled model must not be used
D. BF16 is not supported by fused kernels

*Answer:* A. The fused kernel keeps intermediates in FP32 and rounds once, while eager rounds after every op. Inductor elides the downcast and upcast between fused low-precision ops, so it rounds once where eager rounds per op. Differences of a few BF16 steps in many elements are expected. Check both against an FP32 or FP64 reference, or enable emulate_precision_casts if you need eager's numerics.

**Quiz:** On one CPU core, fusing the ReLU chain gave 2.7x but fusing the GELU chain gave 1.03x. Why?
A. The GELU chain has more ops, so fusion saves fewer bytes
B. With a scalar tanh, the GELU loop is limited by math, so removing bytes barely changes its time
C. The CPU cache is too small for the GELU loop
D. The compiler already fused the three GELU loops

*Answer:* B. With a scalar tanh, the GELU loop is limited by math, so removing bytes barely changes its time. Both chains move the same 24 versus 8 bytes per element. The GELU loop spends about 1.8 ns per element on math, far more than its bytes cost, so it sits above the CPU core's ridge. Fusion only removes memory traffic, so it helps kernels below the ridge.

## Sources

- [Ansel et al., PyTorch 2: Faster Machine Learning Through Dynamic Python Bytecode Transformation and Graph Compilation (ASPLOS 2024)](https://docs.pytorch.org/assets/pytorch2-2.pdf)
- [PyTorch recipe: Using TORCH_LOGS with torch.compile (fusion decisions, output code)](https://docs.pytorch.org/tutorials/recipes/torch_logs.html)
- [NVIDIA: GPU Performance Background User's Guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html)
- [NVIDIA A100 datasheet](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet-us-nvidia-1758950-r4-web.pdf)
- [OpenXLA: XLA GPU architecture overview (fusion)](https://openxla.org/xla/gpu_architecture)
- [Dao et al., FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)
- [Tillet, Kung, Cox, Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations (MAPL 2019)](https://www.eecs.harvard.edu/~htk/publication/2019-mapl-tillet-kung-cox.pdf)
- [Triton tutorial: Fused Softmax](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)
- [NVIDIA Apex optimizers: FusedAdam](https://nvidia.github.io/apex/optimizers.html)
- [cuBLAS docs: cublasLtEpilogue_t](https://docs.nvidia.com/cuda/cublas/index.html)
- [CUTLASS: Efficient GEMM in CUDA (epilogue)](https://github.com/NVIDIA/cutlass/blob/main/media/docs/cpp/efficient_gemm.md)
- [PyTorch docs: torch.optim.Adam (foreach and fused)](https://docs.pytorch.org/docs/stable/generated/torch.optim.Adam.html)
- [Hsu et al., Liger Kernel: Efficient Triton Kernels for LLM Training](https://arxiv.org/abs/2410.10989)
- [Liger Kernel repository (LigerFusedLinearCrossEntropyLoss)](https://github.com/linkedin/Liger-Kernel)
- [Frantar et al., MARLIN: Mixed-Precision Auto-Regressive Parallel Inference on Large Language Models](https://arxiv.org/abs/2408.11743)
- [torchtune: Llama 3 model builders (vocab_size 128_256, embed_dim 4096)](https://github.com/pytorch/torchtune/blob/main/torchtune/models/llama3/_model_builders.py)
- [PyTorch derivatives.yaml (log_softmax backward uses its result)](https://github.com/pytorch/pytorch/blob/main/tools/autograd/derivatives.yaml)
- [TorchInductor config.py (prologue_fusion, emulate_precision_casts)](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py)
- [Triton tutorial: Layer Normalization](https://triton-lang.org/main/getting-started/tutorials/05-layer-norm.html)
- [Ivanov et al., Data Movement Is All You Need: A Case Study on Optimizing Transformers](https://arxiv.org/abs/2007.00072)
- [PyTorch docs: Common graph breaks](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/compile/programming_model.common_graph_breaks.html)
- [PyTorch docs: Use fullgraph=True to identify and eliminate graph breaks](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/compile/programming_model.fullgraph_true.html)
- [PyTorch docs: TorchInductor and AOTInductor provenance tracking](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/torch.compiler_inductor_provenance.html)
- [PyTorch docs: torch.testing.assert_close default tolerances](https://docs.pytorch.org/docs/stable/testing.html)
