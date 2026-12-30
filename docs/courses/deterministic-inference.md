# Deterministic inference: bitwise equivalence and reproducibility

Why float addition is not associative, how batch size, collectives, MoE routing and precision move your logits, how batch-invariant kernels and seeded sampling fix it, and how to test and use it.

Inference and serving · Advanced · 8 lessons · about 150 minutes · https://devdump.katkode.com/courses/deterministic-inference

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md), [LLM inference systems and KV-cache memory management](https://devdump.katkode.com/courses/llm-inference-kv-cache.md)

## What you will learn

- Explain why floating-point addition is not associative, with two orderings of three float32 values that differ by one ulp
- Locate where a GPU inference stack loses determinism: reduction shape, atomics, kernel selection, FMA and TF32, library version
- Explain how batch size and batch position change logits and flip a greedy token at a near-tie
- Explain how batch-invariant RMSNorm, matmul and attention fix their reduction order, including chunked prefill and fixed-size split-KV
- Explain how tensor-parallel all-reduce, MoE routing and bfloat16 change results, and which knobs pin or shrink each effect
- Separate sampling determinism from kernel determinism, and make sampling above temperature 0 reproducible with hashed Gumbel noise
- Design a cache-hit equivalence test with a justified tolerance and the right level of equality: logits, tokens or text
- Decide when RL training and evaluation need bitwise equality, and what deterministic modes in vLLM and SGLang cost

## Lesson 1: Two orderings, two answers: float addition is not associative

You ship a prefix cache for your inference server, hypothetically. The test looks easy: send the same prompt twice, once cold and once warm, and check that the completions match. They match 19 times out of 20. The twentieth time the two completions agree for 102 tokens and then one says Queens and the other says New York City.

Nothing is broken in the usual sense. No memory was corrupted, no index was off by one, no seed was left unset. At every step the model gives each token in its vocabulary a raw score, called a logit, and greedy decoding (what temperature 0 means) emits the token with the largest one, the argmax. The two runs added the same numbers in a different order, one logit moved by about one part in ten million, and a greedy argmax turned that into a different word.

This course is about that failure: where it comes from, which parts of it you can remove, what removing them costs, and how to write a test that can tell a real cache bug apart from it.

Start with the arithmetic, because every later problem is a consequence of it.

IEEE 754 is the floating-point standard nearly all hardware follows. A float is scientific notation in base 2: a sign, a *significand* holding the significant binary digits, and an *exponent* saying which power of two to scale them by. IEEE 754 binary32 (float32) stores a sign, an 8-bit exponent and a 24-bit significand, of which 23 bits are stored and the leading bit is implicit for normal numbers. That is roughly 7 decimal digits, because 24 bits carry 24 times log base 10 of 2, about 7.2, decimal digits. An ulp (unit in the last place) is the gap between neighbouring representable numbers at a given magnitude: at 1.0 in float32 that gap is $2^{-23}$, about 1.19e-07, because the last of the 23 stored bits after the binary point is worth $2^{-23}$ times the leading power of two, here 1. binary16 (float16) has an 11-bit significand and bfloat16 (brain floating point, a format from Google Brain that keeps float32's 8-bit exponent) has an 8-bit significand, which will matter when we pick tolerances.

The standard requires each basic operation (add, subtract, multiply, divide, square root) to be *correctly rounded*: form the exact mathematical result, then round it to the nearest representable number, with ties going to the candidate whose last significand bit is even. That is a strong guarantee about one operation. It says nothing at all about a sequence of operations.

$$
\mathrm{fl}(a+b) = (a+b)(1+\delta), \qquad |\delta| \le u
$$
*One correctly rounded addition: fl(a+b) is the float the hardware returns and delta its relative error. The unit roundoff u is $2^{-24}$ (about 5.96e-08) for float32, half the gap at 1.0: rounding to nearest is never off by more than half a gap. Reordering a sum produces different deltas.*

**Predict:** Three float32 values: a = 1.0 and b = c = $2^{-24}$ (about 5.96e-08). You add them two ways, as (a+b)+c and as a+(b+c). Every addition is correctly rounded IEEE 754. How far apart can the two results be?

*Answer:* They differ by $2^{-23}$ = 1.1920929e-07, exactly one ulp at 1.0.

(a+b)+c returns 1.0 (bits 3f800000): the exact value 1 + $2^{-24}$ sits precisely halfway between 1.0 and the next float32, so round-to-nearest-even returns 1.0, and c is then lost the same way.

a+(b+c) first forms $2^{-23}$ exactly, which is large enough to survive the addition, giving 1.0000001192092896 (bits 3f800001).

Nothing here is a bug. Both orderings used only correctly rounded additions.

**Animation: One ulp lost and found, in three float32 adds**
1. Three ordinary float32 values. b and c are one half ulp at 1.0, the smallest thing that can still matter next to 1.
2. a + b is exactly halfway between 1.0 and the next float32. Round-to-nearest-even breaks the tie downwards, so b is gone.
3. c meets the same fate against the same accumulator. The running sum never moves.
4. Order 2 adds the two tiny values to each other first. Their sum is 2^-23, which is exactly representable, so nothing is rounded away.
5. Now the small contribution is big enough to change the significand of 1.0. The last bit flips from 0 to 1.
6. Same three inputs, same dtype, same machine, only the parentheses differ. The gap is one ulp at 1.0, and nothing rounded incorrectly.

The classic example of the same effect is in Goldberg's survey of floating-point arithmetic: with $x = 10^{30}$, $y = -10^{30}$ and $z = 1$, the expression $(x+y)+z$ evaluates to 1 while $x+(y+z)$ evaluates to 0. In the first order the two huge values cancel exactly and the 1 survives. In the second order $y+z$ rounds straight back to $-10^{30}$, because 1 is far below the last significand bit at that magnitude, and then the cancellation leaves nothing.

Goldberg draws the conclusion directly: *due to roundoff errors, the associative laws of algebra do not necessarily hold for floating-point numbers*, and so *the importance of preserving parentheses cannot be overemphasized*.

That example is deliberately extreme. The trace above is not: three unremarkable float32 values, one full ulp of disagreement. A transformer logit is the end of a chain of millions of such additions.

> **key:** Floating-point addition is commutative but not associative. Reordering a sum is not a refactor, it is a different computation. Every other idea in this course follows from that sentence.

**Quiz:** Both orderings in the trace used only correctly rounded IEEE 754 additions, yet they disagree by one ulp. What does that tell you?
A. One of the two orderings violated the standard and the library has a bug.
B. float32 cannot represent 1.0 exactly, so every sum involving it is approximate.
C. Correct rounding applies to each operation separately; rounding discards information, and which information is discarded depends on the order.
D. The two lines were executed on different hardware units, so they rounded differently.

*Answer:* C. Correct rounding applies to each operation separately; rounding discards information, and which information is discarded depends on the order.. Correct rounding is a per-operation guarantee. Each add returns the nearest representable value to its own exact result, but the intermediate values differ between the two orders, so the discarded bits differ. 1.0 is exactly representable, and no standard was violated.

**Quiz:** A kernel sums 4096 float32 products. You pin the reduction so that every run uses the same tree in the same order. What have you guaranteed?
A. The result now equals the exact mathematical sum.
B. The same inputs give the same bits on every run of the same build and hardware, although the result is still not the exact sum.
C. The result is now within one ulp of the exact sum.
D. Any other implementation of the same sum will now agree with you bitwise.

*Answer:* B. The same inputs give the same bits on every run of the same build and hardware, although the result is still not the exact sum.. Fixing the order buys reproducibility, not accuracy. The rounding errors are still there; they are simply the same errors every time. A different kernel with a different tree is equally valid IEEE 754 and will generally give different bits.

## Lesson 2: Where a GPU inference stack loses bitwise equality

Before hunting a bug, split determinism into two claims, because they fail for different reasons.

- *Run-to-run determinism*: the same process, same inputs, same shapes, run twice, give the same bits. Most inference kernels already have this.
- *Invariance*: the result does not move when something you consider irrelevant moves, such as the batch size, your request's position in the batch, the number of active streams, or the library version.

Almost every surprise in a serving system is a broken invariance, not a broken run-to-run guarantee. cuBLAS (NVIDIA's CUDA Basic Linear Algebra Subprograms library, which supplies the matrix multiplies) states its own guarantee in exactly those terms: all its routines from a given toolkit version *generate the same bit-wise results at every run when executed on GPUs with the same architecture and the same number of SMs* (streaming multiprocessors, the GPU's many independent processors), while bit-wise reproducibility *is not guaranteed across toolkit versions because the implementation might differ*.

**Animation: Every box with a sum in it has a reduction order**
1. One decode step: a layer's kernels, then the LM head (the last matmul, which turns the hidden state into one logit per token), then the argmax. The small text under each box names what can change its arithmetic without changing its mathematics.
2. Three kernels choose how to split a reduction based on how much parallelism the launch shape gives them. Different split, different parenthesisation, different last bits.
3. Build-level choices move results for every request at once: a fused multiply-add (FMA) that rounds once instead of twice, tensor cores (the matrix-multiply units) rounding float32 inputs to TF32, or a new library version.
4. Batch size and your position in the batch pick the kernel, the tile and the split count. This one is per request and changes with the traffic around you.
5. At the very end a hard argmax converts a last-bit difference into a different token id, and every later token is conditioned on that choice.

The picture above assumes one GPU and a dense model, and so does the rest of this lesson. Tensor-parallel collectives, mixture-of-experts routing and the choice of bfloat16 are three more sources of lost invariance; lesson 6 covers them.

*Source 1: the shape of the reduction.* A matrix multiply is a pile of dot products and a dot product is a sum. The hardware splits that sum across lanes (single threads), warps (groups of 32 threads run together) and blocks (groups of threads sharing one SM) and combines partial sums in a tree. The NVIDIA floating point white paper says the quiet part out loud: *changing the number of threads per block reorganizes the reduction; if the reduction is addition, then the change rearranges parentheses in the long string of additions*. The same paper works through serial, FMA and divide-and-conquer dot products, all three purely IEEE 754, and notes that the serial result may differ from the other two while any one of the three is reproducible across systems.

Split-K is the same idea at kernel level: when a GEMM (general matrix multiply) is skinny (few rows, as with a small batch, so too few output tiles to fill every SM), the kernel cuts the reduction dimension into chunks, has separate blocks compute partial sums, and combines them. More chunks, more parallelism, a different tree.

**Animation: One dot product, eight reduction orders, eight answers**
1. 4096 float32 products of fixed pseudorandom data. Each bar is the magnitude of the error against a float64 reference; the signs differ. Serial accumulation first: 1.70e-05 off.
2. Now split the reduction into 2, 4 and 8 chunks and add the partial sums. Same inputs, same dtype, same machine. The error wanders, it does not shrink monotonically.
3. All eight orders: seven split counts from 1 to 128 plus numpy's pairwise order, which sums halves recursively. Every one of them is correct IEEE 754 arithmetic.
4. Counting signs, the eight results span 4.0e-05 from lowest to highest: 21 ulps of the result, 1.3e-06 relative. Being luckiest (k = 32) is a property of this data, not of the algorithm.

*Source 2: atomics.* A CUDA atomic function performs a *read-modify-write atomic operation*, and the atomics in the programming guide have ordering `cuda::memory_order_relaxed`. Atomic means the read, the add and the write happen as one indivisible step, so no update is lost; relaxed means it promises nothing about whose update lands first. Separately, thread blocks *can be scheduled on any of the available multiprocessors within a GPU, in any order, concurrently or sequentially*. So when several blocks accumulate into one float with `atomicAdd`, the order in which their contributions land is not fixed, and two runs of the same kernel on the same data can produce different sums.

This is real where it appears. cuBLAS warns that for routines such as `cublas<t>symv` (symmetric matrix times vector) the faster path selected by `cublasSetAtomicsMode` is *not guaranteed to be bit-wise reproducible because atomics are used for the computation*. FlashAttention is a fused attention kernel that computes attention tile by tile in fast on-chip memory. PyTorch documents that FlashAttention's backward pass *uses non-deterministic atomic operations by default* and that memory-efficient attention backward *may split work across keys*, both nondeterministic unless you force the deterministic path.

> **warn:** The folk explanation that GPU nondeterminism equals atomics is mostly wrong for inference. Thinking Machines Lab's 2025 post on nondeterminism in LLM inference reports that in the typical forward pass of an LLM there is *usually not a single atomic add present*, and that repeating the same matmul on the same data gives bitwise identical results. Where atomics do appear in LLM work it is mostly in backward passes, FlashAttention backward above all. For a serving bug, look at the batch first.

*Source 3: algorithm selection by heuristic.* cuDNN (NVIDIA's CUDA Deep Neural Network library) can benchmark several convolution algorithms and keep the fastest for each shape. PyTorch's reproducibility note warns that *due to benchmarking noise and different hardware, the benchmark may select different algorithms on subsequent runs, even on the same machine*, and that `torch.backends.cudnn.benchmark = False` makes the choice deterministic *possibly at the cost of reduced performance*. Any autotuned GEMM or attention backend has the same property. Note also that disabling benchmarking only pins which algorithm is chosen; PyTorch is explicit that the chosen algorithm *itself may be nondeterministic* unless `torch.use_deterministic_algorithms(True)` or `torch.backends.cudnn.deterministic = True` is also set.

*Source 4: contraction and precision.* The compiler may merge `a * b + c` into a single fused multiply-add with one rounding instead of two. That is more accurate, and it is a different number: the white paper's decimal example gives 1.6006e-04 with an FMA and 1.6000e-04 with a separate multiply and add. You can keep them apart with explicit intrinsics such as `__fmul_rn` and `__fadd_rn` (one multiply, one add, each rounded to nearest), which are *guaranteed to remain independent*, or with `--fmad=false` for nvcc, NVIDIA's CUDA compiler. In TF32 (TensorFloat-32) mode the tensor cores go further: they round float32 inputs *to have 10 bits of mantissa* (mantissa is another name for the stored significand bits, so about 3 decimal digits instead of 7) while accumulating in float32, controlled in PyTorch by `torch.backends.cuda.matmul.allow_tf32` and the newer `fp32_precision` settings.

*Source 5: the library and the stream count.* cuBLAS adds that its reproducibility guarantee *no longer holds when multiple CUDA streams are active*, since it may pick different internal implementations when streams share a handle. A workspace is scratch GPU memory the library uses for intermediate results. The documented fixes are a workspace per stream, a handle per stream, or the debug variable `CUBLAS_WORKSPACE_CONFIG` set to `:16:8` or `:4096:8`.

**Quiz:** cuBLAS promises the same bit-wise results at every run on GPUs with the same architecture and the same number of SMs. Which of these breaks that promise, by the same document?
A. Calling the identical GEMM twice back to back in one stream.
B. Upgrading the CUDA toolkit, or running several CUDA streams that share one cuBLAS handle.
C. Passing the same matrices from pinned rather than pageable host memory.
D. Writing the result into a different output buffer.

*Answer:* B. Upgrading the CUDA toolkit, or running several CUDA streams that share one cuBLAS handle.. The guarantee is scoped to one toolkit version and is void across versions because implementations change. cuBLAS also states that it no longer holds when multiple CUDA streams are active, because workspace selection among concurrent streams can pick different internal implementations. Host memory kind and output buffer address are not part of the scope.

**Quiz:** A team sets torch.backends.cudnn.benchmark = True and finds that two runs of the same model on the same machine give different outputs. What is happening?
A. cuDNN silently drops to a lower precision while benchmarking.
B. Benchmarking reseeds the RNG, so the weights initialize differently.
C. Timing noise can make the benchmark pick a different algorithm on a later run, and different algorithms accumulate in different orders.
D. The GPU clock frequency changes the hardware rounding mode.

*Answer:* C. Timing noise can make the benchmark pick a different algorithm on a later run, and different algorithms accumulate in different orders.. The benchmark times candidate algorithms and keeps the winner per shape. Noise in that timing can crown a different winner on another run, and two algorithms with different reduction trees give different bits. Setting benchmark = False pins the choice, but the pinned algorithm may itself be nondeterministic unless the deterministic flags are set too.

## Lesson 3: Batch-dependent numerics and the token that flips

Here is the fact that surprises people most: in a server, your logits depend on who shared the batch with you.

Not because requests leak into each other. Masks and layouts keep them separate, and the forward pass is run-to-run deterministic. The problem is that the kernel computing your rows picks its reduction strategy from the shape of the whole launch. With one sequence in the batch, a GEMM may cut the reduction dimension into many chunks just to fill the GPU. With 64 sequences there is already plenty of parallelism, so it splits differently, or picks a different tile, or dispatches to a different kernel altogether. Your rows get summed in a different order and your logits move in the last few bits.

That makes the nondeterminism *per request and load dependent*, which is why it feels random: the thing that varies is the queue, and you do not control the queue.

Call a kernel *batch-invariant* if the result for each element does not depend on the batch size, which requires the reduction order for each element to be fixed regardless of the batch size of the kernel. Following the Thinking Machines analysis, the three offenders in a transformer are:

- *RMSNorm* (root mean square normalization) divides each row of activations by the square root of the mean of its squared entries, so each row needs a sum of squares, a reduction. With a healthy batch, one block per row gives enough parallelism and the reduction order is fixed. With a tiny batch the kernel splits each row's reduction across blocks to keep the GPU busy, and that changes the order.

- *Matmul*: split-K changes the parenthesisation, and the tensor core instruction and tile shape are chosen from the shape. Stream-K style decompositions, which give every SM an equal share of the total multiply-add work and so split different output tiles' reductions at different points, are not even invariant to a request's *position* in the batch.
- *Attention*: the reduction runs over the KV length, the cache and the current tokens are reduced separately, and Split-KV, also called FlashDecoding, cuts that sum over cached keys and values into chunks run in parallel and then merged, choosing the number of chunks from the shape. Fixing the number of splits is not enough; the fix is to fix the *size* of each split (say 256 keys) and accept a varying count, so the chunk boundaries never move. Lesson 4 builds all three fixes and shows why a fixed count fails.

**Predict:** A server runs one prompt 1000 times at temperature 0, with the same weights, the same GPU and the same build. The only thing that differs between runs is the other traffic sharing the batch. How many of the 1000 completions do you expect to be byte-identical?

*Answer:* In the published experiment (Qwen3-235B-A22B-Instruct-2507, a mixture-of-experts model with 235 billion parameters of which 22 billion are active per token; greedy, 1000 tokens per completion, prompt asking about Richard Feynman) the 1000 completions contained **80 unique** results. The most common one appeared 78 times.

The divergence is also late and local: the first 102 tokens were identical in all 1000, all of them ending with *Feynman was born on May 11, 1918, in*. At token 103, 992 completions continued with Queens, New York and 8 continued with New York City.

With batch-invariant kernels, all 1000 completions were identical.

**Animation: 1000 greedy runs, one prompt, token 103**
1. Temperature 0, same weights, same GPU, same build. Every one of the 1000 completions agrees up to and including token 102. Simplified: the word to token split shown is illustrative.
2. 992 completions take Queens as token 103. Nothing in the request chose this; it is the majority batch shape winning the near-tie.
3. 8 completions take New instead and go on to say New York City. One token differs, and every token after it is conditioned on a different prefix.
4. With batch-invariant kernels every one of the 1000 completions was identical. The fix is in the reduction order, not in the sampler.

Why does a difference in the last few bits of a logit ever reach the output? Because greedy decoding is a hard argmax, and an argmax has no tolerance.

Take a constructed near-tie of the kind that example produces: two candidate tokens with logits 18.246139 and 18.246138, a gap of 1.0e-06, compared in float64. In float32 they could not be that close: 18.2 lies between 16 and 32, so the $2^{-23}$ step at 1.0 is scaled by $2^4$ to one ulp of $2^{-19}$, about 1.9e-06, and a float32 near-tie is one ulp or wider. Softmax turns logits into probabilities by exponentiating each one and dividing by the total. Their softmax probabilities are 0.4887002 and 0.4886998, a difference of 4.9e-07. Now add 2e-06 to the second logit, well inside what a different reduction order can produce, and the argmax switches. The largest probability change anywhere in the distribution is 5.0e-07, which no dashboard would ever surface, and yet a different token is emitted.

**Animation: The distribution does not move; the token does**
1. Softmax over a five-token toy vocabulary. Logits 18.246139 and 18.246138 give probabilities 0.4887002 and 0.4886998. Greedy picks Queens, by 1.0e-06 of logit.
2. Add 2e-06 to the second logit. The bars are unchanged to four decimals, the largest probability change is 5.0e-07, and the emitted token is now New.

Near-ties are rare per step and common per completion. If you model each decoded position as flipping independently with probability p, the chance that a run of N tokens has no flip anywhere is 1 minus p, raised to the power N: each position avoids a flip with probability 1 minus p, and independent events multiply. The model is crude, since near-ties cluster at genuinely ambiguous positions rather than arriving independently, but it shows the shape of the problem: a per-token flip rate too small to measure turns into a visible rate of differing completions once N is in the hundreds.

$$
\Pr[\text{the same } N \text{ tokens}] = (1-p)^{N}
$$
*Simplified model: p is the probability that one decoded position flips, N the number of tokens; 1 minus p multiplied by itself N times. Real flips are correlated with ambiguity in the text, so treat this as a shape, not a prediction.*

**Animation: A tiny per-token flip rate, a visible per-answer rate**
1. At p = 1e-05 per token, a 1000-token answer still matches 99.0% of the time. This is the regime where a flaky test gets closed as unreproducible.
2. At p = 1e-04, 1000 tokens match only 90.5% of the time: about one answer in ten differs, with no single step you can point at.
3. At p = 1e-03, only 36.8% of 1000-token answers match. Measured reality is worse: the published run's most common completion appeared 78 times in 1000, which this model needs p near 2.5e-03 to explain, a sign of how strongly real flips cluster.

**Quiz:** A server at temperature 0 returns different text for the same prompt under load, even though every kernel is run-to-run deterministic. What is the mechanism?
A. Temperature 0 still draws from the RNG, so the seed matters after all.
B. The KV cache quantizes older entries when memory gets tight.
C. The scheduler truncates long prompts differently under load.
D. Load changes the batch size and your position in it, which changes the reduction shape inside the kernels and perturbs your logits.

*Answer:* D. Load changes the batch size and your position in it, which changes the reduction shape inside the kernels and perturbs your logits.. Run-to-run determinism says a fixed launch gives fixed bits. Under load the launch is not fixed: batch size and position change the split count, the tile and sometimes the kernel. The logits move by a few last bits, and a greedy argmax at a near-tie turns that into a different token.

**Quiz:** You must guarantee that one request gets the same tokens no matter what else is in the batch. Which property is the one you actually need?
A. Batch invariance: each output element's reduction order is fixed regardless of batch size and of the request's position in the batch.
B. Run-to-run determinism of every kernel.
C. A fixed random seed attached to each request.
D. Greedy decoding instead of sampling.

*Answer:* A. Batch invariance: each output element's reduction order is fixed regardless of batch size and of the request's position in the batch.. Run-to-run determinism is already true of a typical forward pass and does not help, because the batch changes between runs. A seed fixes the sampler, not the logits. Greedy removes the RNG but leaves the near-tie as fragile as ever. Only batch invariance pins the arithmetic your request sees.

## Lesson 4: Building batch-invariant kernels: RMSNorm, matmul and attention

Lesson 3 named the three kernels that lose batch invariance. This lesson builds each one so that it cannot. The whole method is one rule: **choose the reduction strategy from the work of one output element (its row length, its K, its number of keys), never from how many elements share the launch.** A kernel that follows the rule may be slow at some batch sizes. It will never give a request different bits because of its neighbours.

Start with a toy: a pretend GPU with 8 cores, and an RMSNorm over rows of 4096 values. Each row needs one reduction, its sum of squares.

**RMSNorm.** The batch-invariant version is the plain *data-parallel* one: each row goes to one core, and that core adds all of the row's squares in a fixed order. With more rows than cores, each core takes several rows one after another, so the order inside a row never changes.

The trouble is the small batch. With 2 rows and 8 cores, 6 cores sit idle, and the tempting fix is to split each row across the idle cores, or to accumulate with atomic adds. Both change the order in which the row is summed. Thinking Machines' answer is to accept the idle cores, since a small batch runs quickly anyway, or to use a strategy with enough parallelism at every batch size, at decent rather than peak speed. Note what the rule does not forbid: a model with a different hidden size may use a different strategy, because the row length belongs to the element, not to the batch.

```
import numpy as np
f32 = np.float32
CORES = 8                          # a pretend GPU with 8 cores

def seq_sum(v):                    # one core: strict left-to-right float32 sum
    return np.cumsum(v, dtype=f32)[-1]

def sumsq_split(row, batch):       # fill idle cores by splitting the row
    parts = max(1, CORES // batch)
    chunks = np.array_split(row * row, parts)
    return seq_sum(np.array([seq_sum(c) for c in chunks], f32))

def sumsq_dp(row, batch):          # one row per core, whatever the batch
    return seq_sum(row * row)

def rmsnorm(X, sumsq):
    return np.array([r / np.sqrt(sumsq(r, len(X)) / f32(r.size) + f32(1e-6))
                     for r in X], f32)

X = np.random.default_rng(0).standard_normal((64, 4096)).astype(f32)
for name, k in [("split", sumsq_split), ("data-parallel", sumsq_dp)]:
    bits = [hex(k(X[0], B).view(np.int32)) for B in (1, 2, 4, 8, 64)]
    print(f"{name:13s} row-0 sum of squares at batch 1,2,4,8,64:", bits)
    y1, y64 = rmsnorm(X[:1], k)[0], rmsnorm(X, k)[0]
    print(f"{'':13s} RMSNorm row 0, batch 1 vs 64 bitwise equal:",
          np.array_equal(y1.view(np.int32), y64.view(np.int32)))
    y2 = rmsnorm(X[:2], k)[0]
    print(f"{'':13s} RMSNorm row 0, batch 2 vs 64 elements differing:",
          int((y2 != y64).sum()))
```
*Runs on CPU with numpy. Output: the splitting kernel's sums of squares at batch 1, 2, 4, 8, 64 are 0x457ed114, 0x457ed110, 0x457ed10c, 0x457ed115, 0x457ed115; batch 1 vs 64 equal: True; batch 2 vs 64: 4096 elements differ. Data-parallel: 0x457ed115 at every batch, 0 elements differ.*

Read the output closely. The splitting kernel produced four different sums of squares for the same row as the batch changed. At batch 1 the sum was one ulp away from the batch-64 sum, yet the final RMSNorm happened to round to the same bits: a difference can vanish downstream. At batch 2 it did not vanish, and all 4096 outputs of the row changed. Luck absorbs some differences and not others; the data-parallel kernel never creates one.

**Matmul.** A standard GEMM cuts the output matrix into 2D tiles, gives each tile to one core, and lets that core do the whole reduction over K for its tile. That alone is batch-invariant, as long as the reduction over K (its K-tile size, its instruction's K step and its accumulation order) never changes. The problem is parallelism. Thinking Machines' example: a [1024, K] by [K, 1024] product with 128 x 128 tiles has only 64 tiles to hand out, and an H100 SXM5 has 132 SMs. In decode, M (the number of tokens in the batch) is often far smaller still.

Libraries fill the idle SMs with *split-K*, which cuts each tile's reduction over K across several cores, or *stream-K*, which spreads the total work evenly and so splits different tiles at different points, breaking even batch-position invariance. The instruction matters too: a tensor-core instruction such as `wgmma.mma_async.sync.aligned.m64n128k16` has its own internal reduction order, and at batch 1 the fastest kernels often skip tensor cores entirely.

**Animation: Busy SMs out of 132 for a GEMM with N = 1024 and 128 x 128 tiles**
1. Simplified model: one tile (or one K-slice of a tile) per SM. A decode batch of 8 rows makes 8 output tiles, so 8 of 132 SMs work and 124 wait.
2. Split-K multiplies the work items: 4 slices of K give 32 busy SMs, 16 give 128. The price is a different summation tree for every split count.
3. Large batches fill the GPU on their own: 64 tiles at M = 1024 (the Thinking Machines example), 128 at M = 2048. They need no split, so a heuristic stops splitting and the bits change.
4. A batch-invariant GEMM keeps the M = 8 bar: no split-K at any size. Same tree for every batch, and idle SMs at small batch are the accepted cost.

The batch-invariant fix is blunt: compile one kernel configuration and use it for every shape. No split-K, no stream-K, one K-tile size, one instruction K step. Thinking Machines report losing only about 20% against cuBLAS, mostly at very small batch sizes (an oversized instruction and too little parallelism) and from a jigsaw pattern of tile and wave quantization as the batch grows (work that does not divide evenly into tiles, or tiles that do not divide evenly over the SMs). Split-K matters most when both M and N are small, and N, the model dimension, is usually large. What must stay fixed is each element's reduction over K; vLLM's docs now say its batch-invariant mode takes tile configurations from tuned tables that follow the runtime batch size. The toy below plays a library that picks its split count from M.

```
import numpy as np
f32 = np.float32

def dot(a, b, splits):             # split K into chunks, sum each, then combine
    parts = [np.cumsum(x * y, dtype=f32)[-1]
             for x, y in zip(np.array_split(a, splits), np.array_split(b, splits))]
    return np.cumsum(np.array(parts, f32), dtype=f32)[-1]

def heuristic_splits(M):           # a library-style choice: small M, more split-K
    return 16 if M <= 8 else 4 if M <= 64 else 1

rng = np.random.default_rng(1)
A = rng.standard_normal((256, 4096)).astype(f32)
W = rng.standard_normal((4096, 8)).astype(f32)
for M in (1, 8, 64, 256):
    h = [dot(A[0], W[:, j], heuristic_splits(M)) for j in range(8)]
    fixed = [dot(A[0], W[:, j], 1) for j in range(8)]
    print(f"M={M:3d} splits={heuristic_splits(M):2d} row0 col0 {h[0]:.7f}  "
          f"fixed-config {fixed[0]:.7f}")
ref = [dot(A[0], W[:, j], heuristic_splits(256)) for j in range(8)]
for M in (1, 8, 64):
    h = [dot(A[0], W[:, j], heuristic_splits(M)) for j in range(8)]
    print(f"heuristic, M={M}: row 0 columns differing from M=256: "
          f"{sum(x != y for x, y in zip(h, ref))} of 8")
```
*Runs on CPU with numpy. Output: row 0, column 0 is 54.0675125 at M = 1 and 8 (16 splits), 54.0675201 at M = 64 (4 splits), 54.0675545 at M = 256 (no split); the fixed configuration gives 54.0675545 every time. All 8 columns of row 0 differ from M = 256 at M = 1, 8 and 64.*

One caution about this toy. On an ARM laptop CPU, plain `torch.mm` in float32 happened to be batch-invariant: row 0 of a 64 x 1024 by 1024 x 1024 product had the same bits at every M from 1 to 64, and the Thinking Machines linspace test below printed a difference of 0.0. On their GPU the same test printed 1669.25. Invariance belongs to one library's kernel choices on one device, so measure it.

The [batch_invariant_ops](https://github.com/thinking-machines-lab/batch_invariant_ops) library swaps PyTorch kernels through `torch.library`. It replaces `torch.mm`, `torch.addmm`, `torch.log_softmax` and `torch.mean`, and is enabled with the `set_batch_invariant_mode` context manager. Its README reports a vLLM proof of concept going from 18 unique outputs in 1000 random length-100 completions to 1.

```
# batch_invariant_ops needs a GPU with Triton support.
import torch
from batch_invariant_ops import set_batch_invariant_mode
torch.set_default_device("cuda")

B, D = 2048, 4096
a = torch.linspace(-1000, 1000, B * D).reshape(B, D)
b = torch.linspace(-1000, 1000, D * D).reshape(D, D)

for on in (False, True):
    with set_batch_invariant_mode(on):
        one = torch.mm(a[:1], b)          # batch 1
        full = torch.mm(a, b)[:1]         # batch 2048, then take row 0
        print("invariant mode" if on else "default",
              "max diff:", (one - full).abs().max().item())
```
*The blog's batch 1 versus full batch test, wrapped in the library's mode switch. Published output for the default path on their GPU: a max difference of 1669.25. The library's own test (linspace from -100 to 100) checks for a difference of exactly 0 and reports whether invariant mode achieves it.*

**Attention** reduces over keys: each query's output is a softmax-weighted sum over every key and value it can see. FlashAttention 2 parallelizes over queries and keeps each query's reduction on one core, so a plain prefill is fine. Two engine features break it.

The first is *cached versus new keys*. With prefix caching, or chunked prefill (a long prompt processed in pieces over several steps), some keys are already in the KV cache and some arrive with this step. A kernel that reduces the two parts separately ends a block at the boundary between them. The rule Thinking Machines state: token 1000 must get the same numerics whether 0 or 999 of its keys were cached. Their fix is to write the new K and V into the cache and page table (the block table of the prerequisite course) *before* the attention kernel runs, so the kernel always sees one uniform layout.

**Animation: 128 keys in blocks of 32: one layout versus cached plus new**
1. Each cell is 16 keys, labelled by its first position. Processed together, the 128 keys fall into 4 blocks of 32, and the reduction adds the 4 block results.
2. Now 80 keys are cached and 48 are new. Reduced separately, the cached part takes blocks of 32, 32 and 16, and the new part 32 and 16: five blocks instead of four.
3. Same keys, same values, a different parenthesisation. The fix writes the new keys into the cache first, so the kernel always sees the top row whatever was cached.

The second is *split-KV*, also called FlashDecoding. In decode each sequence has one query, so the kernel splits the keys into pieces to keep cores busy and merges the partial results. Choosing the *number* of splits from the work in flight breaks invariance: FlashInfer's balanced scheduling, for example, picks the largest split size that still saturates the cores. Even a count that never changes fails, because even splits place their boundaries relative to however many keys the launch covers. Fix the *size* instead. Thinking Machines' example: 1000 keys in 4 equal splits of 250, versus fixed splits of 256, 256, 256 and 232. The count varies with the length, but the boundaries sit at multiples of 256 whatever the launch. In a float32 toy of one decode step (1000 keys, head dimension 64), 4 and 2 even splits gave outputs differing from the 256-key result in 58 and 59 of 64 dimensions. Engines do this by default: vLLM's Triton backend picks, from the batch shape, a 2D kernel or a 3D one that splits each request's keys into a fixed number of segments (16 by default) (see vllm-attention-backends).

SGLang's deterministic mode (`--enable-deterministic-inference`) applies these ideas per attention backend: FlashInfer (an attention kernel library) gets a fixed split size (`fixed_split_size`, with `disable_kv_split`), FA3 (FlashAttention 3) uses a single split, and the Triton backend (kernels written in the Triton language) fixes the decode split size.

Chunked prefill needs one more step. The SGLang blog's example uses a split size of 2048 keys and a maximum chunk of 8192 tokens, so a 6000-token prompt in one chunk is reduced in units of 2048, 2048 and 1904. Default best-effort chunking cuts a chunk wherever the step's token budget runs out, which can put a cut in the middle of a unit. SGLang instead truncates each chunk at an integer multiple of the split size. The script below computes the units for a cut at 3072, a budget we picked for illustration.

```
SPLIT = 2048                        # fixed split-KV size

def units(seq_len, chunk_ends):
    """KV reduction units when each chunk's keys are split from the chunk start
    (simplified: cached keys and new keys are reduced as separate pieces)."""
    out, start = [], 0
    for end in chunk_ends:
        s = start
        while s < end:
            e = min(s + SPLIT, end); out.append((s, e)); s = e
        start = end
    return out

L = 6000
one   = units(L, [L])                       # whole prompt in one chunk (budget 8192)
naive = units(L, [3072, L])                 # best-effort: chunk cut where the budget ran out
align = units(L, [(3072 // SPLIT) * SPLIT, L])  # truncate the chunk to a multiple of 2048
print("one chunk   :", one)
print("cut at 3072 :", naive)
print("aligned 2048:", align)
print("aligned == one chunk:", align == one, "| naive == one chunk:", naive == one)
```
*Runs as is. Output: one chunk gives (0, 2048), (2048, 4096), (4096, 6000); a cut at 3072 gives (0, 2048), (2048, 3072), (3072, 5120), (5120, 6000); truncating to 2048 gives the one-chunk units again. Simplified: it assumes the kernel restarts its splits at each chunk start.*

**Animation: A 6000-token prompt, split size 2048, three ways to chunk it**
1. Each cell is 256 keys, labelled by its first position; the last cell is only partly used. One chunk: units of 2048, 2048 and 1904 keys, shown as alternating colours.
2. Best-effort chunking cut the prompt at 3072. Splits restart at the cut, so the units become 2048, 1024, 2048 and 880: different boundaries, different bits for every later token.
3. Truncating the first chunk to 2048, a multiple of the split size, makes the cut land on a unit boundary. The units match the one-chunk case exactly.

The same rule explains a speculative-decoding surprise. In speculative decoding a small draft model proposes several tokens and the large model checks them all in one verify pass, a single forward that is a small prefill. If attention or a GEMM picks its strategy from the number of tokens in flight, greedy decoding with speculation can drift from plain greedy decoding in the last bits. The speculative-decoding course notes that speculative sampling is exact in math, not bit for bit, for this reason.

> **key:** A kernel is batch-invariant when every output element is reduced in an order fixed by that element alone. RMSNorm: one row per core, idle cores accepted. Matmul: one K-reduction order for every shape, no split-K or stream-K. Attention: one KV layout written before the kernel, and a fixed split size, never a fixed split count.

**Quiz:** A kernel always uses exactly 4 split-KV pieces, spread evenly over the keys in the launch. Token 600 of a prompt is computed once inside a 1000-token prefill chunk and once on its own in decode. Why can its output bits differ?
A. They cannot: the number of splits is fixed, so the reduction is identical.
B. Decode uses a different softmax formula from prefill.
C. The KV cache stores keys at lower precision than the prefill path.
D. Even splits put boundaries at 250 and 500 inside the 1000-key chunk but at 150, 300 and 450 for 600 keys alone; a fixed size of 256 puts them at 256 and 512 both times.

*Answer:* D. Even splits put boundaries at 250 and 500 inside the 1000-key chunk but at 150, 300 and 450 for 600 keys alone; a fixed size of 256 puts them at 256 and 512 both times.. A fixed count still places the boundaries relative to the extent of the launch, and that extent depends on how many keys the launch covers, which differs between prefill and decode. A fixed split size places them at multiples of the size from position 0, so the same token always sees the same tree. Nothing in the question involves precision or a different formula.

**Quiz:** Your data-parallel RMSNorm leaves 6 of 8 cores idle at batch 2. A teammate proposes splitting each row across the idle cores, but only when the batch is below 8. What happens?
A. Nothing changes numerically, since the same squares are added.
B. Small batches now sum each row in a different order from large batches, so a request's outputs change with the load: the batch dependence you had removed.
C. The kernel becomes nondeterministic from run to run.
D. Only the speed changes, because RMSNorm divides rather than reduces.

*Answer:* B. Small batches now sum each row in a different order from large batches, so a request's outputs change with the load: the batch dependence you had removed.. Splitting a row changes the parenthesisation of its sum of squares. Doing it only for small batches makes the order a function of the batch size, which is exactly the broken invariance. Each run is still deterministic for a fixed batch, and RMSNorm does contain a reduction. The lab above shows batch 2 changing all 4096 outputs.

## Lesson 5: Seeds and RNG state: a different problem from kernels

Everything so far was about kernels. A seed is the starting value of a random number generator (RNG): the same seed makes the generator produce the same sequence of numbers. Seeds are a separate axis, and conflating the two burns a lot of debugging time.

- *Kernel determinism* decides **which logits** you get for a given prompt and batch.
- *Sampling determinism* decides **which token** you draw from a given set of logits.

You can have either without the other. A perfectly batch-invariant server with an unseeded sampler returns different text every time. A perfectly seeded sampler on top of batch-varying kernels also returns different text, because the distribution it is sampling from moved under it. Two independent failures, two independent tests.

Seeding is mechanical and well documented. In PyTorch, `torch.manual_seed()` seeds the generator for all devices, CPU and CUDA, and the reproducibility note is explicit that you must separately seed everything else that draws numbers: Python's `random`, NumPy's global RNG, any NumPy `Generator` objects a library holds, and your own custom operators. The same page opens with the limit of the whole exercise: *completely reproducible results are not guaranteed across PyTorch releases, individual commits, or different platforms*, and results may differ between CPU and GPU even with identical seeds.

A server adds its own layer. In vLLM V1, the current version of vLLM's engine, the `seed` parameter *defaults to 0*, which sets the random state for each worker, *so the results will remain consistent for each vLLM run even if temperature > 0*; the docs note that it is *impossible to un-specify a seed for V1*, because different workers have to sample the same outputs for workflows such as speculative decoding (lesson 4). A request can also carry its own seed through `SamplingParams.seed`.

There is one trap that no seed value can fix on its own: *where the RNG state lives*.

Suppose the sampler draws from a single generator shared by all in-flight requests. Request B's draw is the second number in that stream if A was served first, and the first number if B was. The seed is fixed, the logits are fixed, and the token still depends on the traffic around it. That is the same load-dependent nondeterminism as batching, arriving through a completely different door.

The fix is structural rather than numerical: give each request its own generator state, keyed by its own seed, so the numbers a request consumes depend only on that request. This is why a per-request seed is a different API from a server-wide seed, and why replaying one request should not require replaying the whole queue.

**Animation: Shared RNG stream versus per-request state**
1. Two requests arrive with the same seed and the same temperature. A fair expectation: identical sampling behaviour.
2. The sampler asks the shared generator for a number for A and gets the first draw of the stream.
3. B asks next and gets the second draw, only because A happened to arrive first. Same seed, different number, possibly a different token.
4. The structural fix: build a generator per request, seeded from the request's own seed, instead of sharing one stream.
5. Now B consumes the first draw of its own stream. Its tokens no longer depend on who else is in flight, whatever the queue does.

One asymmetry is worth keeping in mind, because it runs against intuition. Greedy decoding (vLLM documents temperature 0 as greedy sampling) draws no random numbers at all, so it is immune to every RNG bug in the previous paragraph. It is also the *most* sensitive mode to numerics, because a hard argmax amplifies a 1.0e-06 logit gap into a different token.

Sampling with a temperature T (logits divided by T before the softmax, then a random draw) is the opposite. The sampler draws a uniform number u between 0 and 1, lays the token probabilities end to end along that interval, and emits the token whose stretch contains u: inverse cumulative distribution sampling. The same 2e-06 logit perturbation moves probability mass by about 5.0e-07, so the drawn token changes only if u happens to land inside that sliver. Per step, sampling is less sensitive to reduction order than greedy, not more. It is simply exposed to a second source of variation that greedy is not.

Per-request generators fix the shared stream, but they still carry state: the number a request receives depends on how many draws it has already made, so anything that changes that count (a recomputed step, a different sampling path) shifts every later token. Engines that want reproducible sampling at a temperature above 0 under batching remove the state altogether.

SGLang's deterministic mode replaces `torch.multinomial` with `multinomial_with_seed`. It hashes three integers, the request's seed, the token's position and each vocabulary id, into a uniform number $u$, turns $u$ into Gumbel noise $-\log(-\log u)$, adds that to the log-probabilities and takes the argmax. The noise a request sees is a pure function of its own seed and position; SGLang exposes the seed per request as `sampling_seed`, with 42 as the default in deterministic mode.

$$
\arg\max_i \left( \frac{\ell_i}{T} + g_i \right) \;\sim\; \mathrm{softmax}\!\left(\frac{\ell}{T}\right)_i , \qquad g_i = -\log(-\log u_i), \quad u_i \sim \mathrm{Uniform}(0,1)
$$
*The Gumbel-max trick, in the form Jang and colleagues stated it in 2016: adding independent Gumbel noise to the scaled logits and taking the argmax draws exactly one sample from the softmax. Sampling becomes an argmax over noisy scores.*

**Animation: One Gumbel-max draw: seed 7, position 5, T = 0.8**
1. Four logits 2.0, 1.5, 0.3 and -1.0 divided by T = 0.8. Greedy would pick token 0, which the softmax gives probability 0.596.
2. Hashing (seed 7, position 5, token id) gives u = 0.2645, 0.8300, 0.5214, 0.4927, so g = -0.285, 1.681, 0.429, 0.345. No generator state is read or advanced.
3. The argmax of the sum is token 1 (3.556). Any request with seed 7 at position 5 gets this same noise, whatever else is in the batch.

```
import numpy as np
np.seterr(over="ignore")       # uint64 wraparound is intended

def mix(z):                      # splitmix64 finalizer: a counter-based hash
    z = (z ^ (z >> np.uint64(30))) * np.uint64(0xBF58476D1CE4E5B9)
    z = (z ^ (z >> np.uint64(27))) * np.uint64(0x94D049BB133111EB)
    return z ^ (z >> np.uint64(31))

def uniform(seed, pos, vocab):   # u in (0,1) from (seed, position, token id) only
    ids = np.arange(vocab, dtype=np.uint64)
    h = mix(mix(np.uint64(seed) * np.uint64(1_000_003) + np.uint64(pos)) ^ ids)
    return ((h >> np.uint64(11)).astype(np.float64) + 0.5) / 2.0 ** 53

def sample(logits, T, seed, pos):  # Gumbel-max: argmax(logits/T + Gumbel noise)
    g = -np.log(-np.log(uniform(seed, pos, len(logits))))
    return int(np.argmax(logits / T + g))

logits = np.array([2.0, 1.5, 0.3, -1.0])
p = np.exp(logits / 0.8); p /= p.sum()
print("softmax at T=0.8:", p.round(4))
draws = [sample(logits, 0.8, s, 0) for s in range(200_000)]
print("Gumbel-max freq :", (np.bincount(draws, minlength=4) / len(draws)).round(4))

reqs = {"A": 7, "B": 7, "C": 123}   # request -> seed
for order in (["A", "B", "C"], ["C", "B", "A"]):
    print("batch order", order, "->",
          {r: sample(logits, 0.8, reqs[r], pos=5) for r in order})
for order in (["A", "B", "C"], ["C", "B", "A"]):
    rng = np.random.default_rng(0)  # contrast: one shared stream
    print("shared RNG", order, "->",
          {r: int(rng.choice(4, p=p)) for r in order})
```
*Runs on CPU with numpy; splitmix64 stands in for SGLang's murmur hash. Output: softmax [0.5959 0.3189 0.0712 0.014], Gumbel-max frequencies over 200,000 seeds [0.5948 0.3194 0.072 0.0138]; hashed draws A 1, B 1, C 0 in both orders; shared stream A 1 first, A 0 last.*

Two things to read off the output. Over 200,000 seeds the draws match the softmax to within sampling noise (0.5948 against 0.5959 for the top token), so nothing about the distribution changed. And a request's token depends only on its seed and position: A and B share seed 7 and both get token 1 whichever order the batch is in, while with one shared stream request A gets token 1 when it is first and token 0 when it is last.

One detail from SGLang's implementation: it computes the Gumbel noise in float64 and notes in a comment that this is critical to avoid numerical instability. The sampler does not fix the logits, though. Hashed noise makes sampling reproducible only on top of batch-invariant kernels.

**Quiz:** Why does a counter-based hash of (seed, position, token id) beat a per-request stateful generator for reproducible sampling in a batched engine?
A. A hash produces higher-quality random numbers than a generator.
B. A hash makes the sampled token batch-invariant even when the kernels are not.
C. Each draw's noise is a pure function of the request's seed and the token's position, so it cannot depend on draw order, batch layout or how many draws came before.
D. A hash lets temperature 0 sample randomly.

*Answer:* C. Each draw's noise is a pure function of the request's seed and the token's position, so it cannot depend on draw order, batch layout or how many draws came before.. A generator, even a per-request one, hands out numbers in sequence, so the value used at a position depends on everything drawn earlier. A hash has no sequence. It does nothing for the logits: if the kernels move the logits, the argmax of logits plus noise can move too, so batch-invariant kernels are still needed. Quality and temperature 0 are not the point.

> **warn:** A fixed seed proves nothing about kernel determinism, and batch-invariant kernels prove nothing about the sampler. Run two separate experiments: hold the batch fixed and vary the seed to test sampling, and hold the seed fixed while varying batch size and position to test the kernels. A test that varies both at once cannot attribute a failure.

**Quiz:** Two requests arrive with the same seed and the same temperature, and the sampler draws from one shared RNG stream. What does request B's token depend on?
A. How many draws the sampler already consumed for other requests, so B's token depends on the traffic around it.
B. Nothing beyond its own seed, since the seed fully determines the stream.
C. Only the temperature, because the seed is consumed once at startup.
D. The order in which atomic adds landed in the final GEMM.

*Answer:* A. How many draws the sampler already consumed for other requests, so B's token depends on the traffic around it.. A shared stream makes the position in the stream part of the request's input, and that position is set by the queue. Seeding the stream fixes the sequence of numbers, not which element of it your request receives. Per-request generator state is what removes the dependency.

**Quiz:** Greedy decoding at temperature 0 consumes no random numbers. Does that make a server reproducible?
A. Yes. With no RNG in the path, the output is a pure function of the prompt and the weights.
B. Yes, as long as the seed is also pinned for the workers.
C. No, because temperature 0 is implemented as a very small positive temperature and still samples.
D. No. It removes the RNG, but the hard argmax turns an arbitrarily small logit difference into a different token.

*Answer:* D. No. It removes the RNG, but the hard argmax turns an arbitrarily small logit difference into a different token.. Greedy is a pure function of the logits, and the logits are not a pure function of the prompt in a batching server. Removing the RNG removes one source and makes the remaining one maximally visible, since argmax has no tolerance at a near-tie.

## Lesson 6: Beyond one GPU and one dtype: collectives, MoE routing and precision

Everything so far assumed one GPU and a dense model. Production servers are rarely either: big models run tensor-parallel across several GPUs, many are mixture-of-experts (MoE) models, and most run in bfloat16. Each adds a source of lost invariance that batch-invariant kernels do not touch, and each is easy to misread as a cache bug or a batch bug.

A tiny example first. Four GPUs each hold one partial result, x0 to x3, and all four need the total. The total is a sum of four floats, and lesson 1 says the answer depends on the parentheses. The question is who chooses them.

**Tensor parallelism (TP)** splits a weight matrix across GPUs; the megatron-core course covers the layout. In a row-parallel layer each GPU multiplies its slice of the K dimension and produces a partial sum, and an *all-reduce* (a collective that leaves the sum of every GPU's buffer on every GPU) adds the partials. That all-reduce is the last stage of the matmul's reduction, so its order is part of the parenthesisation. Changing TP from 1 to 2 is like switching from no split-K to split-K with 2 pieces, with the partials rounded to the model's dtype in between.

The collective's algorithm also picks the order. In a ring all-reduce each chunk of the buffer starts at a different GPU and gathers the others in ring order, so neighbouring chunks are summed in different orders. A tree adds pairs, then pairs of pairs.

**Animation: Who adds first: chunk 0 in a ring versus a tree**
1. Ring reduce-scatter, chunk 0. It starts at GPU 1 and moves around the ring, each GPU adding its own piece to what it received.
2. GPU 0 adds its piece last: ((x1 + x2) + x3) + x0. Chunk 1 starts at GPU 2 instead, so its elements get a different order again.
3. A tree pairs neighbours first. GPU 1 sends to GPU 0 and GPU 3 to GPU 2, and the two pairs are added in parallel.
4. Result: (x0 + x1) + (x2 + x3). Same four numbers as the ring, a different tree, so generally different last bits.

```
import torch
torch.manual_seed(0)
P, n = 8, 4096                          # 8 GPUs, each holds a partial vector
parts32 = torch.randn(P, n)

def ring(parts):                        # reduce-scatter on a ring: chunk c starts
    out = torch.empty_like(parts[0])    # at rank c+1 and travels around once
    for c, idx in enumerate(torch.arange(n).chunk(P)):
        acc = parts[(c + 1) % P][idx]
        for k in range(2, P + 1):
            acc = acc + parts[(c + k) % P][idx]
        out[idx] = acc
    return out

def tree(parts):                        # pairwise: ((0+1)+(2+3))+((4+5)+(6+7))
    level = list(parts)
    while len(level) > 1:
        level = [level[i] + level[i + 1] for i in range(0, len(level), 2)]
    return level[0]

exact = parts32.double().sum(0)
for dt in (torch.bfloat16, torch.float32):
    p = parts32.to(dt)
    r, t = ring(p), tree(p)
    diff = (r != t)
    gap = (r.double() - t.double()).abs()
    print(f"{str(dt):15s} elements where ring != tree: {int(diff.sum())}/{n}  "
          f"max |ring - tree| = {gap.max().item():.3g}  "
          f"max |ring - exact| = {(r.double() - p.double().sum(0)).abs().max().item():.3g}")
```
*Runs on CPU with PyTorch, 8 simulated GPUs. Output: bfloat16, ring and tree differ in 2323 of 4096 elements, by up to 0.0625; float32, 2268 of 4096 elements, by up to 9.54e-07. Simplified: real collectives also pipeline chunks over channels.*

Two things in that output. Changing only the collective's algorithm moved more than half of the elements. And the size of the move tracks the dtype: the bfloat16 gaps are about 65,000 times the float32 ones, which is $2^{16}$, the ratio of the two formats' last-bit sizes (8 versus 24 significant bits).

**The knobs.** NCCL, NVIDIA's collective library, chooses the algorithm automatically from the node topology and architecture when `NCCL_ALGO` is unset. Setting it, for example `NCCL_ALGO=Ring`, restricts the choice; the docs list it under debugging variables to use with caution. `NCCL_PROTO` restricts the protocols (LL, LL128, Simple), and NVIDIA discourages setting it except to disable one when a bug is suspected. The reproducible RL recipe from SGLang and slime (an RL post-training framework that pairs SGLang rollouts with Megatron training) sets `NCCL_ALGO=Ring`.

vLLM's batch-invariant mode takes a different route: it keeps its custom all-reduce, which sums ranks in a fixed order and reduces large inputs in fixed-size chunks, and disables the FlashInfer, AITER and QuickReduce all-reduces. Where the custom kernel cannot run (tensors not aligned to 16 bytes, PCIe or multi-node setups, more than 8 GPUs), its docs say it falls back to an all-gather followed by a fixed-order sum, so the collective never becomes batch dependent. And TP size itself is part of the numerics, so compare runs at the same TP.

**Mixture of experts.** An MoE layer's router scores every expert for each token and sends the token to the top k (routing is not covered by the prerequisites; the optional fine-grained-moe course goes deeper). Top-k is an argmax with more winners, so it has the same zero tolerance as greedy decoding. A last-bit change in a router score can swap an expert, and then the token runs through a different sub-network: a far bigger jump than a near-tie in the output logits, and it happens in every MoE layer, not only at the end.

Capacity limits add a non-numerical door. When each expert takes at most a fixed number of tokens per batch and drops the rest, whether your token is dropped depends on how many other tokens in the same batch chose that expert. The rl-infra-at-scale course shows the training-side cure for routing gaps, router replay.

```
import torch
torch.set_num_threads(2); torch.manual_seed(0)
T, F, d, E, k = 20000, 2048, 1024, 8, 2   # tokens, MLP width, hidden, experts, top-k
a = torch.randn(T, F).bfloat16()          # activations entering a row-parallel layer
Wo = (torch.randn(F, d) / F ** 0.5).bfloat16()
Wr = (torch.randn(d, E) / d ** 0.5).bfloat16()   # the next MoE layer's router

h1 = a @ Wo                               # TP 1: one reduction over F
H = F // 2                                # TP 2: each GPU sums half of F, rounds to
h2 = a[:, :H] @ Wo[:H] + a[:, H:] @ Wo[H:]    # bf16, the all-reduce adds in bf16
s1, s2 = h1 @ Wr, h2 @ Wr                 # identical router, different inputs

pick = lambda s: s.topk(k).indices.sort().values
changed = (pick(s1) != pick(s2)).any(1)
srt = s1.float().sort(descending=True).values
tie = srt[:, 1] == srt[:, 2]              # exact bf16 tie for second place
print("hidden values differing:", int((h1 != h2).sum()), "of", T * d)
print("top-2 expert set changed:", int(changed.sum()), "of", T,
      "| ties under TP 1 among them:", int((changed & tie).sum()))
i = int((changed & ~tie).nonzero()[0])
for name, s in (("TP 1", s1), ("TP 2", s2)):
    print(name, "token", i, [round(v, 4) for v in s[i].float().tolist()], "top-2", pick(s)[i].tolist())
```
*Output (other CPUs or builds can give other counts): 7674178 of 20480000 hidden values differ; the top-2 set changed for 74 of 20000 tokens, 28 of them bf16 ties under TP 1. Token 28: experts 5 and 6 score 0.918 and 0.9219 under TP 1, swapped under TP 2.*

**Animation: Token 28's top router scores: TP 1 versus TP 2**
1. TP 1. Expert 0 wins clearly; second place goes to expert 6 at 0.921875 over expert 5 at 0.91796875, a gap of one bf16 ulp (0.00390625). The other four experts score below 0.16.
2. TP 2: the same router on a hidden state that differs in a few last bits. Experts 5 and 6 swap by exactly one ulp, so the token now runs through expert 5.

Precision changes the odds sharply. In one run (other CPUs give other counts), 91 of the 20,000 tokens had an exact bfloat16 tie for second place under TP 1, and ties are where a one-ulp nudge decides. With float32 activations and weights in the same setup, 19,532,461 hidden values still differed in their bits, but not one of the 20,000 tokens changed its expert set.

The 2025 study [Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference](https://arxiv.org/abs/2506.09501) measured this at scale. With bfloat16 and greedy decoding, DeepSeek-R1-Distill-Qwen-7B's accuracy varied by up to 9% and its response length by up to 9,000 tokens across GPU count, GPU type and batch size. On AIME'24 (the 30 problems of the 2024 American Invitational Mathematics Examination) the standard deviation of accuracy across 12 configurations was 9.15% in BF16, 5.74% in FP16 and 0 in FP32. The authors trace divergence to near-equal top-1 and top-2 probabilities, which reasoning models produce often, and to BF16's 7 stored mantissa bits against FP16's 10.

**Animation: AIME'24 accuracy spread across 12 GPU setups, greedy decoding**
1. DeepSeek-R1-Distill-Qwen-7B, 2 or 4 GPUs, L40S or A100, batch 8, 16 or 32. In BF16 the standard deviation of accuracy is 9.15 percentage points.
2. FP16 keeps 3 more mantissa bits and roughly halves the spread to 5.74. FP32 gives 0: the setups agree.
3. LayerCast stores weights in BF16 and computes in FP32. In the appendix (6 A100 setups) it matches FP32 exactly: 0 here, and near zero elsewhere for both (0.44 points on LiveCodeBench-Hard).

LayerCast is the paper's middle road: weights are stored in BF16 and each one is cast up to FP32 just before its matrix multiply, so all arithmetic runs in FP32. It saves 34% of memory against full FP32 and kept divergence rates below 3.4%. The paper's advice for a single greedy evaluation run is FP32; with enough compute, sample several runs at a non-zero temperature and report the mean with error bars (lesson 8 returns to evaluation).

> **warn:** Higher precision is not determinism. FP32 shrinks every gap by about $2^{16}$ and makes flips rare, but the order of the additions still differs between TP sizes, collectives and batch shapes, and even FP32 and LayerCast are near zero rather than zero on some benchmarks. Order gives bitwise equality; precision only lowers the odds that a difference shows.

**Quiz:** With batch-invariant kernels on, your greedy equivalence test passes at TP 1 and fails at TP 2 on the same GPUs. What is the most likely cause?
A. At TP 2 the row-parallel layers add partial sums through an all-reduce, a different reduction tree from TP 1, so the logits move in their last bits.
B. Batch-invariant kernels are disabled when more than one GPU is used.
C. The KV cache is shared between the two GPUs and one of them reads stale entries.
D. TP 2 halves the batch size seen by each GPU, which changes the sampler's seed.

*Answer:* A. At TP 2 the row-parallel layers add partial sums through an all-reduce, a different reduction tree from TP 1, so the logits move in their last bits.. Batch invariance pins each kernel's order for a given shape. Splitting K across two GPUs and summing with a collective is a different parenthesisation, so TP size is part of the numerics; compare at the same TP and pin the collective (a fixed-order all-reduce, or NCCL_ALGO). Nothing about TP changes a seed, and stale cache reads would be a real bug with a much larger signature.

**Quiz:** An MoE model and a dense model of similar size both show one-ulp logit differences between two serving setups. Why does the MoE model diverge much sooner?
A. MoE models use a larger vocabulary, so near-ties in the output are more common.
B. MoE experts are run with atomics, which the dense model does not use.
C. MoE models sample at a higher default temperature.
D. Every MoE layer has a top-k router, and a one-ulp change in a score can send a token to a different expert, a whole different sub-network, long before the output argmax.

*Answer:* D. Every MoE layer has a top-k router, and a one-ulp change in a score can send a token to a different expert, a whole different sub-network, long before the output argmax.. The dense model can only flip at the final argmax. The MoE model has a discrete decision in every MoE layer for every token, and in this lesson's lab a one-ulp change swapped an expert for 74 of 20,000 tokens in BF16. Vocabulary size and temperature are not properties of MoE, and the forward pass uses no atomics here.

## Lesson 7: Testing equivalence: bitwise, tolerance and the cache-hit test

Now the practical question that started the course: how do you test that two paths are equivalent? First choose the level of equality, because the three available levels are three different claims.

- *Logit level*: compare the output distribution at the same position. Bitwise equality here is the strongest statement available and the one that localizes bugs, because it fails at the first position that differs rather than 100 tokens later.
- *Token level*: compare the emitted token ids. This is what a user-visible regression looks like, but it is a lossy view of the numerics: a run can be numerically off and still emit the same tokens for a while.
- *Text level*: compare the detokenized strings. Different token id sequences can detokenize to the same text, so this is the weakest check. It is the right level for a user-facing contract and the wrong level for finding a kernel bug.

Bitwise comparison means comparing bit patterns, not values. Reinterpret the tensor as integers and compare exactly; that also catches the cases a numeric comparison hides, such as 0.0 against -0.0, and NaN against NaN. Print the raw hex of the top few logits in the test output so a failure is diagnosable from the log alone, without a rerun that may not reproduce it.

```
import torch

def raw_bits(t):
    # compare bit patterns, not values: catches signed zero and NaN too
    return t.detach().contiguous().to(torch.float32).view(torch.int32)

def check(cold, warm):
    """cold, warm: one position's logits, shape [vocab], from the two paths."""
    print("bitwise equal:", torch.equal(raw_bits(cold), raw_bits(warm)))
    top5 = cold.topk(5).indices                  # top-5 by value, printed as raw bits
    print("top-5 cold hex:", [hex(x & 0xFFFFFFFF) for x in raw_bits(cold)[top5].tolist()])

    d = (cold.double() - warm.double()).abs().max().item()
    top2 = cold.double().topk(2).values
    margin = (top2[0] - top2[1]).item()

    print("max abs logit diff:", d)      # the thing a tolerance bounds
    print("top-2 margin:", margin)       # the thing the argmax depends on
    print("argmax provably safe:", margin > 2 * d)
```
*A logit-level check for one position: pass the logits from your two paths (the harness later in this lesson produces them). The last two lines are the part most tests omit: a tolerance d means nothing about tokens unless the top-2 margin, the gap between the two largest logits, exceeds 2d.*

If you cannot get bitwise equality, you need a tolerance, and a tolerance you cannot derive is just a knob you turned until the test went green. Derive it from the arithmetic instead. For a sum of n terms accumulated one at a time, the standard worst-case bound is below, with u the unit roundoff of the *accumulator*: $2^{-24}$ for float32 accumulation, which tensor cores use even for float16 and bfloat16 inputs. In words: the computed sum S hat differs from the true sum S by at most gamma n times the sum of the absolute values of the terms, and gamma n, which is n u over 1 minus n u, is about n u.

Where n u comes from: by the rounding model of lesson 1, each addition multiplies what it touches by a factor 1 plus delta, with delta at most u. In a running sum the first term passes through n minus 1 additions, so it picks up n minus 1 such factors, and their product stays within about n u of 1, so each term carries a relative error of at most about n u. A balanced tree of depth $\log_2 n$ sends each term through only $\log_2 n$ additions, so it replaces the factor n by $\log_2 n$. If instead you keep the sequential sum and model its roundings as independent random errors, the expected error is about u times $\sqrt{n}$: far below the worst case, but above the tree bound once n is past 16. Independent errors partly cancel, like the steps of a random walk, so their total grows like the square root of their count.

$$
\left|\hat{S} - S\right| \;\le\; \gamma_n \sum_{i=1}^{n} |a_i|, \qquad \gamma_n = \frac{n\,u}{1 - n\,u}
$$
*Worst-case bound for sequential summation. Note what it is relative to: the sum of absolute terms, not the result. When terms cancel, as they do in a dot product of signed activations, the bound is much larger than the result itself.*

**Animation: Relative error bounds, float32 accumulation, in units of 1e-06**
1. The worst case grows linearly in n: at n = 16384 it allows a relative error of 9.8e-04. Any tolerance derived from this column is useless as a test threshold.
2. A tree reduction pays only the depth, so its bound barely grows with n. GPU kernels use trees across threads and warps, but a GEMM tile still accumulates along K step by step, so real kernels sit between this column and the first.
3. Modelling the roundings as independent random errors gives the square-root column. It beats the worst case by a factor of 64 at n = 4096, but is still looser than the tree bound and about 250 times above what you measure.
4. For the n = 4096 dot product from lesson 2 the real spread between reduction orders was 1.5e-08 relative to the sum of absolute terms, or 0.015 in these units.

Those bounds are loose on purpose. Measured, in one run: 4096 float32 products of fixed pseudorandom data, summed with 1, 2, 4, 8, 16, 32 and 128 split-K chunks plus numpy's pairwise order. The eight results span 4.0e-05 absolute, which is 21 ulps of the result and 1.3e-06 relative to it. Normalized the way the bounds are, by the sum of the absolute terms (2606 for this data), the spread is 1.5e-08: about 46 times below the tree-depth bound and about 250 times below the independence bound.

So treat a bound as a safety net and not as a threshold. A usable tolerance is the measured spread of *your* stack across the dimensions you have decided to allow to vary (batch size, batch position, split count), with headroom, recorded in the test next to the measurement that produced it. If the tolerance has no measurement attached, the test is documentation, not a check.

A logit tolerance only implies token equality when the top-2 gap is wide enough. If the two runs' logits differ by at most d, the top two are guaranteed to keep their order when the gap exceeds 2d, because each logit can move by d in the unhelpful direction. A narrower gap may survive anyway, but nothing proves it will.

`allclose` passes when every pair of values differs by at most `atol`, the absolute tolerance, plus a relative term. So a passing `allclose(atol=1e-3)` says nothing about tokens unless every decoded position had a top-2 margin above 2e-03. The near-tie from lesson 3 had a margin of 1.0e-06, which would need a tolerance under 5.0e-07 to be safe. Report the distribution of top-2 margins alongside the diff: that converts a vague claim into a falsifiable one, and it tells you honestly how often your model is one bit away from a different answer.

$$
g = \ell_{(1)} - \ell_{(2)} > 2d \;\Longrightarrow\; \text{argmax preserved}, \qquad d = \max_i \left| \ell_i - \ell_i' \right|
$$
*The margin rule. g is the top-2 logit gap in one run, d the largest logit difference between the two runs. Equality of tokens follows from a tolerance only when this holds at every decoded position.*

Now design the test that opened the course: proving that a cache-hit path matches the uncached path.

The trap is that if the two runs differ in anything besides the cache, you are measuring batch-dependent numerics rather than the cache. So pin everything else:

1. *Fix the shape*: batch size 1, one request in flight, the same maximum batch size and the same padding on both runs.
2. *Turn invariance on*: with vLLM, `VLLM_BATCH_INVARIANT=1`, and for the offline path `VLLM_ENABLE_V1_MULTIPROCESSING=0`, which the docs say makes scheduling deterministic.
3. *Hold the environment*: same GPU, same build, same weights. vLLM states plainly that it *only provides reproducibility when it runs on the same hardware and the same vLLM version*.
4. *Compare logits bitwise at the first position after the cached prefix*. That position is exactly the one the cache changes, so a cache bug shows up there and nowhere earlier.
5. *Then compare token ids* for N positions and report the top-2 margin at each one.

**Animation: A cache-hit equivalence test that can only fail for one reason**
1. The same prompt down two paths: one that prefills it and one that reuses a cached prefix. This difference is the only one the test is allowed to contain.
2. Pin the rest: batch size 1, one request in flight, batch-invariant kernels on, deterministic scheduling, same GPU, same build, same weights.
3. Compare the logits bitwise at the first position after the cached prefix. That is the position the cache changes, so a failure is attributable.
4. Then compare token ids over N positions and log the top-2 margin at each. The margins tell you how much of your passing test is luck.

A cache test with everything pinned proves something narrow, and that is the point: it is now a cache test. But production is not pinned, so run two more experiments with the cache held constant and the batch varied:

- the same prompt at batch position 0 versus position 7 of a batch of 8;
- the same prompt at batch size 1 versus batch size 64.

If those fail while the pinned cache test passes, your cache is correct and your kernels are not batch-invariant. That is a different ticket with a different owner, and the only reason you can tell is that you varied one thing at a time.

Here is that experiment as a script you can run on a laptop. It generates 48 greedy tokens from SmolLM2-135M-Instruct, a 135-million-parameter model, in bfloat16 on a CPU. Then it recomputes the logits of that exact token path three ways: at position 7 of a batch of 8 filler prompts, at row 0 of a batch of 64, and token by token with a KV cache, which is the prefill-versus-decode question a prefix cache raises. For each it reports how many positions differ bitwise, the largest difference and where the argmax flips.

```
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM
torch.set_num_threads(2); M = "HuggingFaceTB/SmolLM2-135M-Instruct"
tok = AutoTokenizer.from_pretrained(M)
lm = AutoModelForCausalLM.from_pretrained(M, dtype=torch.bfloat16).eval()
P = tok("Richard Feynman was born on").input_ids; n = len(P)
fill = [tok(f"Filler {i} is about rain.").input_ids for i in range(63)]
path = lm.generate(torch.tensor([P]), max_new_tokens=48, do_sample=False)[0].tolist()

@torch.no_grad()
def forced(others=(), slot=0):  # path at batch row slot
    rows = list(others); rows.insert(slot, path); L = max(map(len, rows))
    ids = torch.zeros(len(rows), L, dtype=torch.long); att = torch.zeros_like(ids)
    for i, r in enumerate(rows): ids[i, :len(r)] = torch.tensor(r); att[i, :len(r)] = 1
    return lm(ids, attention_mask=att).logits[slot, n-1:len(path)-1].float()

@torch.no_grad()
def decoded():  # prefill, then one token per step
    o = lm(torch.tensor([P])); kv = o.past_key_values; rows = [o.logits[0, -1]]
    for t in path[n:-1]:
        o = lm(torch.tensor([[t]]), past_key_values=kv); rows.append(o.logits[0, -1])
    return torch.stack(rows).float()

ref = forced()
for name, got in [("pos 7 of 8", forced(fill[:7], 7)), ("batch 64", forced(fill)),
                  ("KV decode", decoded())]:
    bad = (ref.view(torch.int32) != got.view(torch.int32)).any(1).nonzero().flatten()
    flips = (ref.argmax(1) != got.argmax(1)).nonzero().flatten().tolist()
    print(name, "| differing:", len(bad), "of", len(ref), f"| max |d|: {(ref - got).abs().max():.3g} | flips at:", flips)
```
*Output with OMP_NUM_THREADS=2 (other CPUs can differ): pos 7 of 8, 0 of 48 positions differ; batch 64, 0 of 48; KV decode, 48 of 48, max |d| 0.625, flips at [31]. In float32 the KV decode path also differed at all 48 positions, by at most 8.7e-05, no flip.*

The result is a useful surprise. In this run the batch did not matter at all: the kernels happened to be batch-invariant for these shapes. What mattered was prefill versus decode. Every position differed, and at generated token 31 the one-shot forward ranked ' studied' (24.5) above ' was' (24.375), one bfloat16 ulp apart, while the cached decode tied them at 24.5. Generating without the cache, recomputing the whole prefix at every step, gave a different continuation near the end of the 48 tokens ('interest in physics' against 'academic record'). A warm prefix-cache path computes its first new position against cached keys, much as decode does, so this mechanism alone can fail step 4 even when the cache holds the right values; read such a failure with that in mind. Engine deterministic modes target this case: SGLang's checker has a radix_cache mode that compares cached and uncached prefill (lesson 8). On a GPU server the batch usually matters too; lesson 8 runs the same comparison through vLLM.

Finally, the price. Determinism costs throughput, and the published numbers are moderate rather than catastrophic. On one GPU serving 1000 sequences of 90 to 110 output tokens: 26 s with default vLLM kernels, 55 s with an unoptimized deterministic configuration, and 42 s after the attention kernel was improved. That is about 2.1x and then about 1.6x. The batch-invariant matmul was reported to give up roughly 20% against cuBLAS.

The small knobs cost too. PyTorch warns that *deterministic operations are often slower than nondeterministic operations*, and that filling uninitialized memory, which the deterministic flag enables, is *detrimental to performance*. The cuBLAS workaround `CUBLAS_WORKSPACE_CONFIG=:16:8` *may limit overall performance*, while `:4096:8` costs about 24 MiB of GPU memory. vLLM says enabling batch invariance *may impact performance compared to the default non-deterministic mode*.

**Animation: What determinism cost on one published benchmark**
1. Baseline: 1000 sequences of 90 to 110 output tokens on one GPU, default kernels, 26 s.
2. Switching on the batch-invariant kernels before any tuning: 55 s, about 2.1 times slower.
3. After work on the attention kernel alone (vLLM's FlexAttention backend, which the post calls not yet heavily optimized): 42 s, about 1.6 times the baseline. Other engines report other costs; lesson 8 compares them.

> **key:** Determinism is not one property. Pin the reduction order and you get run-to-run equality. Pin it independently of batch size and position and you get the property a server actually needs. Keep RNG state per request and you get reproducible sampling. Test each one with its own experiment, compare at the logit level, and either go bitwise or attach a measurement to your tolerance.

**Quiz:** Your equivalence test asserts allclose on the logits with atol = 1e-3 and it passes. What has it established about the generated tokens?
A. They must be identical, since the logits agree to within 1e-3.
B. Very little on its own: a 1e-3 tolerance only protects an argmax whose top-2 margin exceeds 2e-3, and near-ties are far smaller than that.
C. They are identical as long as the temperature is 0.
D. Nothing, because allclose is never a valid comparison for logits.

*Answer:* B. Very little on its own: a 1e-3 tolerance only protects an argmax whose top-2 margin exceeds 2e-3, and near-ties are far smaller than that.. A tolerance d on logits preserves the top-2 ordering only when the gap exceeds 2d. With atol = 1e-3 the test is blind to every position whose margin is under 2e-3, and near-ties can be around 1e-06. A tolerance is usable when it is paired with the margin distribution; the problem is the missing margin check, not allclose itself.

**Quiz:** A cached and an uncached run emit different token ids but detokenize to the same text. Which conclusion is justified?
A. The cache is broken and the test should fail.
B. The test should only ever compare at the text level, since text is what users receive.
C. Users are unaffected, but the numerics genuinely differ, so a logit-level or bitwise test is the one that will localize the cause.
D. The tokenizer is nondeterministic and should be reseeded.

*Answer:* C. Users are unaffected, but the numerics genuinely differ, so a logit-level or bitwise test is the one that will localize the cause.. Identical text with different ids is possible, so text equality is the weakest of the three levels. It is the right contract to promise a user and the wrong instrument for finding the cause, which lives in the logits. Compare at the logit level to localize, then state the guarantee at the level you actually promise.

**Quiz:** On the published benchmark, 1000 sequences took 26 s by default, 55 s with deterministic kernels, and 42 s after the attention kernel was improved. What is the fair reading?
A. On that one benchmark determinism cost about 2.1x, falling to about 1.6x after one round of kernel work: a real cost, not a fixed law.
B. Deterministic kernels are inherently about twice as slow.
C. Determinism is free once the kernels have been tuned.
D. The slowdown comes from disabling atomics in the forward pass.

*Answer:* A. On that one benchmark determinism cost about 2.1x, falling to about 1.6x after one round of kernel work: a real cost, not a fixed law.. The two deterministic numbers differ only in how much optimization went into the attention kernel, so neither is the cost of determinism in general. The last option is also a trap: a typical LLM forward pass contains essentially no atomic adds, so there were none to disable.

## Lesson 8: Why it matters: true on-policy RL and reproducible evaluation

Who pays roughly 30 to 60% extra time for bitwise equality once the attention kernels are tuned, and about double before that? Debuggers, a little. The main customers are reinforcement learning and evaluation.

In RL for LLMs an inference engine (the *sampler*) generates rollouts and reports each token's log-probability, and a trainer recomputes the log-probabilities of the same tokens to build the loss. The policy-gradient maths assumes both numbers come from the same policy. If the two programs add in different orders, they are two slightly different policies, and training is silently off-policy. The rl-infra-at-scale course owns the practice: measuring the gap per token, and correcting it with truncated importance sampling, masking or router replay. This lesson asks what bitwise equality adds.

Thinking Machines ran the experiment end to end: RLVR (reinforcement learning with verifiable rewards) on Bigmath (math problems with checkable answers), starting from a Qwen 2.5-VL instruct model (the post calls it 8B), rollouts up to 4096 tokens.

- **No correction:** reward collapses partway through training, with a loss spike around step 318 that coincides with a spike in sampler-trainer KL.
- **Importance weighting** (reweighting each token by trainer probability over sampler probability): training is smooth, and the KL stays around 0.001 with occasional spikes.
- **Bitwise-identical sampler and trainer** (batch-invariant kernels on both sides): the KL is exactly 0, flat, and training is smooth with no correction at all.

KL here is the Kullback-Leibler divergence between the two programs' next-token distributions, averaged over sampled tokens: 0 when they agree exactly, larger as they drift.

How does last-bit noise turn into a KL of 0.001? Model the trainer's logits as the sampler's plus independent noise of standard deviation $\sigma$ on every vocabulary entry. Expanding the KL to second order in the noise gives half the variance of the noise under the sampler's distribution. Its expected value is below, where $\sum_i p_i^2$ is the probability that two draws pick the same token: the noise that matters is the noise on tokens the model actually considers. This is a simplified model. Real mismatch is neither independent nor equal across tokens, which is why the rl-infra-at-scale course measures it directly.

$$
\mathrm{KL}(p \,\|\, q) \approx \tfrac{1}{2}\,\mathrm{Var}_{p}(\varepsilon) , \qquad \mathbb{E}\left[\mathrm{KL}\right] \approx \tfrac{1}{2}\,\sigma^2 \Big(1 - \sum_i p_i^2\Big)
$$
*p is the sampler's softmax, q the trainer's, and epsilon the per-token logit noise with standard deviation sigma. KL grows with the square of the noise: 10 times less noise gives 100 times less KL.*

```
import numpy as np
rng = np.random.default_rng(0)
V = 1000                                     # toy vocabulary
z = rng.standard_normal(V) * 3.0             # sampler logits for one position
p = np.exp(z - z.max()); p /= p.sum()
s2 = (p ** 2).sum()                          # collision probability
print(f"top prob {p.max():.3f}, sum p^2 = {s2:.3f}")
def kl(p, q): return float((p * (np.log(p) - np.log(q))).sum())
for sigma in [0.0, 1e-3, 3e-3, 1e-2, 3e-2, 0.045, 0.1]:
    ks = []
    for _ in range(200):
        zq = z + rng.standard_normal(V) * sigma   # trainer logits = sampler + noise
        q = np.exp(zq - zq.max()); q /= q.sum()
        ks.append(kl(p, q))
    print(f"sigma {sigma:7.4f}  mean KL {np.mean(ks):.3e}  "
          f"approx 0.5*sigma^2*(1-sum p^2) {0.5 * sigma**2 * (1 - s2):.3e}")
```
*Runs on CPU with numpy. Output for a 1000-token toy vocabulary (top probability 0.234, sum of p squared 0.075): sigma 0.001 gives KL 4.8e-07, 0.01 gives 4.5e-05, 0.045 gives 8.9e-04, 0.1 gives 4.8e-03; the formula predicts 4.6e-07, 4.6e-05, 9.4e-04 and 4.6e-03.*

**Animation: Sampler-trainer KL against logit noise**
1. The toy vocabulary from the script: simulated points sit on the formula. On log axes KL is a straight line of slope 2.
2. Under this model a KL around 0.001, the importance-weighted level Thinking Machines report, corresponds to logit noise near 0.045 for a spread-out distribution.
3. A confident model (sum of p squared near 0.9) feels the same noise ten times less, because noise on tokens it never picks costs nothing. Rare uncertain positions dominate.
4. Bitwise equality is not a point on this line; it is sigma = 0 exactly, where the KL is 0 and no correction is needed.

**When is importance weighting enough?** Reweighting corrects the bias that small, frequent gaps introduce, and the Thinking Machines run trained smoothly with it. Its weakness is the rare token with a large gap, whose weight is huge or must be truncated, and MoE routing makes such tokens common (lesson 6). Bitwise equality removes the question rather than answering it: the off-policy term is zero, so there is nothing to tune. It costs a deterministic engine and a trainer that uses the same kernels.

Reproducibility is a separate goal. The SGLang and slime team ran RL on Qwen3-8B twice and got identical training curves, with SGLang's deterministic inference on the rollout side (slime's `--sglang-enable-deterministic-inference`), FlashAttention 2 instead of 3 for deterministic backward passes, Megatron's `--deterministic-mode`, `NCCL_ALGO=Ring`, `NVTE_ALLOW_NONDETERMINISTIC_ALGO=0`, `CUBLAS_WORKSPACE_CONFIG=:4096:8` and `torch.use_deterministic_algorithms(True, warn_only=False)`. That proves run 2 equals run 1. It does not by itself prove the sampler equals the trainer.

**Animation: Published slowdowns of deterministic modes (percent over default)**
1. Thinking Machines, vLLM, Qwen3-8B on one GPU, 1000 sequences: 26 s became 55 s (111% slower), then 42 s (61.5%) after improving the FlexAttention backend's kernel.
2. SGLang, end-to-end latency, Qwen3-8B, TP 1, one H200, 256 requests, three workloads averaged: FA3 31.0%, FlashInfer 37.7%, Triton 48.2%. FA3 and FlashInfer together average 34.35%.
3. Different engines, hardware and workloads: compare within a source only. The spread comes from how much work went into each deterministic kernel and whether features such as CUDA graphs still run.

SGLang reports its deterministic mode working together with chunked prefill and CUDA graphs, which matters for cost: on Qwen3-8B with 1024 input and 1024 output tokens, deterministic mode had about 2.8 times the throughput with CUDA graphs as without. Its docs list radix (prefix) cache support for the FA3 and Triton backends but not FlashInfer. In SGLang's own test of 50 trials per mode, normal mode gave up to 18 unique outputs depending on backend and test, and deterministic mode gave exactly 1 everywhere.

The hands-on version, on a machine with a supported GPU:

```
# Needs an NVIDIA GPU. Commands as documented by each project.

# vLLM: batch invariance is an environment variable (beta)
VLLM_BATCH_INVARIANT=1 vllm serve Qwen/Qwen3-8B

# SGLang: a launch flag; attention backend fa3, flashinfer or triton
python3 -m sglang.launch_server --model-path Qwen/Qwen3-8B \
    --attention-backend fa3 --enable-deterministic-inference

# SGLang's own checker: same prompt in different batches, count unique outputs
python3 -m sglang.test.test_deterministic --test-mode single --n-trials 50
python3 -m sglang.test.test_deterministic --test-mode prefix --n-trials 50
python3 -m sglang.test.test_deterministic --test-mode radix_cache   # cached vs uncached prefill
# expected in deterministic mode: Unique samples: 1

# Temperature above 0 stays reproducible with a per-request seed:
# SGLang: sampling_params {"temperature": 0.7, "sampling_seed": 7}
# vLLM:   SamplingParams(temperature=0.7, seed=7)
```
*Flags, test modes and seed parameters as given in the vLLM and SGLang docs.*

Lesson 7's harness ported to vLLM's offline API is below; run it once with `VLLM_BATCH_INVARIANT=0` and once with `=1`. vLLM returns log-probabilities rather than raw logits, but within one run the gap between two tokens' log-probabilities equals the gap between their logits, so the top-2 margin reads the same way.

```
# Needs an NVIDIA GPU (compute capability 8.0+) and vLLM.
# Run twice: VLLM_BATCH_INVARIANT=0 python h.py, then VLLM_BATCH_INVARIANT=1 python h.py
import os
os.environ["VLLM_ENABLE_V1_MULTIPROCESSING"] = "0"   # deterministic scheduling
from vllm import LLM, SamplingParams

llm = LLM(model="Qwen/Qwen3-8B", enable_prefix_caching=False)  # vary only the batch
sp = SamplingParams(temperature=0.0, max_tokens=256, logprobs=2)
prompt = "Tell me about Richard Feynman."
fill = [f"Write a haiku about the number {i}." for i in range(63)]

def run(prompts, slot):   # token ids and, per position, {token_id: Logprob}
    out = llm.generate(prompts, sp)[slot].outputs[0]
    return out.token_ids, out.logprobs

ref_ids, ref_lps = run([prompt], 0)
for name, prompts, slot in [("pos 7 of 8", fill[:7] + [prompt], 7),
                            ("batch 64", [prompt] + fill, 0)]:
    ids, lps = run(prompts, slot)
    first = next((i for i, (t, lp) in enumerate(zip(ids, lps))
                  if t != ref_ids[i] or lp[t].logprob != ref_lps[i][t].logprob), None)
    if first is None:
        print(name, ": same tokens, same logprobs"); continue
    top2 = sorted((v.logprob for v in ref_lps[first].values()), reverse=True)[:2]
    print(name, ": first difference at position", first,
          "| top-2 margin there", top2[0] - top2[1])
```
*Same prompt at batch 1, at position 7 of 8 and at row 0 of 64, comparing token ids and log-probabilities and reporting the first difference. It needs an NVIDIA GPU. With batch invariance on, both lines should report the same tokens and logprobs.*

**Evaluation** has the same problem without a trainer. A benchmark score is a function of the outputs, and lesson 6 showed a reasoning model's greedy accuracy moving by up to 9% between GPU setups in BF16. A one-point gain measured on 30 AIME problems with one greedy run can be pure numerics.

The study behind those numbers recommends: with enough compute, sample several runs at a non-zero temperature and report mean accuracy, average answer length and error bars, using more trials with 16-bit precision and small datasets; for a single greedy run, use FP32. Add what this course has shown matters: the GPU type and count, TP size, batch size, dtype, engine version and whether a deterministic mode was on. A deterministic mode makes a run repeatable on that setup; it does not make the score independent of the setup.

> **key:** Determinism earns its cost where a second program must agree with the first: a trainer recomputing a sampler's log-probabilities (KL exactly 0, no correction needed), a replayed RL run, or an evaluation you must reproduce. Elsewhere, measure the gap, correct for it, and report variance.

**Quiz:** Your RL sampler and trainer differ by small, frequent logit gaps (KL near 1e-3) on a dense model. When is importance weighting a sufficient fix, and when would you pay for bitwise equality?
A. Importance weighting is never sufficient; any nonzero KL eventually collapses training.
B. Bitwise equality is only needed for MoE models; dense models never need it.
C. Weighting suffices while gaps are small and corrected every step, as in the Thinking Machines run; pay for bitwise equality when large-gap tokens are common or you need a strict on-policy baseline.
D. Neither: lowering the learning rate removes the off-policy bias.

*Answer:* C. Weighting suffices while gaps are small and corrected every step, as in the Thinking Machines run; pay for bitwise equality when large-gap tokens are common or you need a strict on-policy baseline.. The importance-weighted run trained smoothly at KL near 0.001, so weighting can be enough. Its weak spot is the rare token with a large gap, which MoE routing makes frequent, and any study of off-policy effects needs a true on-policy reference. Bitwise equality makes the off-policy term zero. A smaller learning rate shrinks the step but does not remove the bias.

**Quiz:** Two teams report AIME'24 accuracy for the same BF16 checkpoint, each from one greedy run, 4 points apart. What should you ask before believing either number?
A. Which tokenizer version each team used, since greedy decoding is otherwise exact.
B. Their GPU type and count, TP size, batch size, dtype and engine settings, plus the spread across several runs: BF16 greedy accuracy alone can vary by several points across setups.
C. Whether either team set a random seed, since seeds control greedy outputs.
D. Nothing: a 4-point gap is far outside measurement noise.

*Answer:* B. Their GPU type and count, TP size, batch size, dtype and engine settings, plus the spread across several runs: BF16 greedy accuracy alone can vary by several points across setups.. Greedy decoding uses no random numbers, so a seed does not help, and BF16 greedy results move with GPU count, type and batch size (a 9.15-point standard deviation on AIME'24 in the study). Report the setup and a spread over runs, or use FP32 for a single greedy run.

## Sources

- [Goldberg, What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
- [NVIDIA, Floating Point and IEEE 754 Compliance for NVIDIA GPUs](https://docs.nvidia.com/cuda/floating-point/index.html)
- [CUDA C++ Programming Guide 12.6 (archived): atomic functions and block scheduling](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html)
- [cuBLAS documentation: Results Reproducibility and atomics mode](https://docs.nvidia.com/cuda/cublas/index.html)
- [nvcc reference: the --fmad option](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html)
- [PyTorch: Reproducibility notes](https://docs.pytorch.org/docs/stable/notes/randomness.html)
- [PyTorch: torch.use_deterministic_algorithms](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.html)
- [PyTorch: CUDA semantics, TensorFloat-32](https://docs.pytorch.org/docs/stable/notes/cuda.html)
- [Thinking Machines, Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)
- [vLLM: Reproducibility](https://docs.vllm.ai/en/latest/usage/reproducibility.html)
- [vLLM: Batch invariance](https://docs.vllm.ai/en/latest/features/batch_invariance/)
- [vLLM: SamplingParams API reference](https://docs.vllm.ai/en/latest/api/vllm/sampling_params.html)
- [Thinking Machines Lab, batch_invariant_ops (GitHub)](https://github.com/thinking-machines-lab/batch_invariant_ops)
- [LMSYS, Towards Deterministic Inference in SGLang and Reproducible RL Training](https://lmsys.org/blog/2025-09-22-sglang-deterministic/)
- [SGLang docs: Deterministic inference](https://docs.sglang.io/docs/advanced_features/deterministic_inference)
- [SGLang source: multinomial_with_seed in sampler.py](https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/layers/sampler.py)
- [Yuan et al. 2025, Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference](https://arxiv.org/abs/2506.09501)
- [NCCL documentation: environment variables (NCCL_ALGO, NCCL_PROTO)](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)
- [Jang, Gu and Poole 2016, Categorical Reparameterization with Gumbel-Softmax](https://arxiv.org/abs/1611.01144)
- [NVIDIA, Hopper architecture in depth (H100 SM counts)](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
- [Hugging Face, SmolLM2-135M-Instruct model card](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct)
