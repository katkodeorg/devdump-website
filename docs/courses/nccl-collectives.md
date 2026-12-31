# Multi-GPU communication: NCCL, all-reduce and NVLink

How GPUs combine data: the collectives, the alpha-beta cost model, ring, tree and in-switch all-reduce, NVLink and network topology. Also how NCCL and PyTorch run, overlap and debug collectives.

GPU and accelerators · Advanced · 15 lessons · about 150 minutes · https://devdump.katkode.com/courses/nccl-collectives

Why it matters: Collective communication is the bottleneck of multi-GPU training and inference.

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md)

## What you will learn

- Explain what each collective (all-reduce, all-gather, reduce-scatter, all-to-all, broadcast) computes, and where training uses it
- Use the alpha-beta model to compute ring, tree and recursive-doubling all-reduce times, and pick one for a message size
- Explain why the ring is bandwidth-optimal, why its latency grows with GPU count, and how double binary trees fix that latency growth
- Compare the bandwidth per direction of NVLink, NVSwitch, PCIe and NICs, and design a hierarchical all-reduce across servers
- Explain how NVLink SHARP reduces data inside the switch to beat the ring's bound
- Describe NCCL communicators, channels and the Simple, LL and LL128 protocols
- Call collectives correctly from NCCL and torch.distributed: streams, groups, async handles and gradient bucketing
- Read the bus bandwidth that nccl-tests reports, and diagnose slow or hung collectives

## Lesson 1: Why multi-GPU training is a communication problem

Start with four GPUs training one model together. Each GPU holds a full copy of the weights. Each GPU takes its own quarter of the batch and runs the forward and backward pass on it. This setup is *data parallelism*. After the backward pass, GPU 0 has a gradient computed from its quarter, GPU 1 from its quarter, and so on.

For one weight, say the four gradients are 0.4, -0.2, 0.1 and 0.3. The gradient of the whole batch is their average, 0.15. Every GPU must apply exactly 0.15 in the optimizer step. If each GPU applied its own number, the four copies of the model would drift apart after the first step.

A real model has billions of weights. So this "average across GPUs" step moves a gradient as large as the model on every training step. Take a model with 1 billion parameters that stores its gradients in BF16 (2 bytes each). Its gradient is 2 GB.

The whole course uses two words:

- A **rank** is one process in the job, numbered 0, 1, 2, ... Usually each rank drives one GPU.
- A **collective** is an operation that every rank in a group calls together. Each rank contributes data, receives data, or both. "Sum these buffers and give everyone the result" is the collective called **all-reduce**.

The obvious way to all-reduce has three parts:

1. Every GPU sends its gradient to GPU 0.
2. GPU 0 adds the gradients.
3. GPU 0 sends the sum back to everyone.

The arithmetic is trivial. The problem is GPU 0's link. With $p$ GPUs, GPU 0 must receive $p-1$ full gradients and then send $p-1$ full gradients, one after another. During that time, every other link sits idle. Double the GPUs and GPU 0's work doubles. The figure contrasts this naive scheme with a ring, where every GPU sends to its neighbour at the same time.

**Animation: Two ways to combine four gradients**
1. Naive step 1: GPUs 1, 2 and 3 each send a full gradient to GPU 0. GPU 0's one incoming link carries all three, so they queue up behind each other.
2. Naive step 2: GPU 0 adds them and sends the sum back three times. Its link is busy the whole time; the other links did almost nothing.
3. Ring: every GPU sends a slice of its buffer to its right-hand neighbour at the same time, so all four links work in parallel. Lesson 4 shows how slices travel until everyone has the full sum.

All-reduce is not only for gradients. You will meet these collectives throughout large-model work:

- **Data parallelism**: all-reduce of gradients after every backward pass.
- **Tensor parallelism**: each GPU holds a slice of a layer and produces a partial sum. The GPUs must all-reduce that partial sum inside every layer. The course *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* explains the layout.
- **Sharded data parallelism (FSDP, ZeRO)**: the framework spreads the weights over the GPUs and gathers them right before use.
- **Mixture of experts**: the framework moves each token to the GPUs that hold its experts.

On NVIDIA GPUs these operations come from **NCCL**, the NVIDIA Collective Communication Library. Its documentation describes NCCL as a library of "inter-GPU communication primitives that are topology-aware". NCCL supports PCIe, NVLink, InfiniBand verbs and IP sockets. PyTorch's `nccl` backend calls NCCL internally.

You have already met this problem in a small form. In the prerequisite course *CUDA and Metal programming model: threads, blocks, warps*, a block summed values from many threads. The block used a tree of partial sums. Here the "threads" are whole GPUs. The scarce resource is the links between the GPUs, not shared memory.

> **key:** Combining gradients is cheap arithmetic but expensive data movement. Every algorithm in this course tries to do three things:
> 
> - keep **all** links busy at once;
> - send as few bytes as possible over the slowest links;
> - take as few sequential steps as possible.

**Quiz:** With the naive gather-to-GPU-0 scheme, what happens to the all-reduce time when you go from 8 to 16 GPUs with the same model?
A. It stays the same, because each GPU still sends one gradient
B. It roughly halves, because each GPU's batch slice is smaller
C. It roughly doubles, because GPU 0's link must carry twice as many full gradients in and out
D. It grows only by the time of one extra addition per element

*Answer:* C. It roughly doubles, because GPU 0's link must carry twice as many full gradients in and out. The gradient size depends on the model, not on the batch slice. GPU 0 receives p - 1 gradients and sends p - 1 back over one link. So the time grows linearly with p. The additions are negligible next to the transfers.

**Quiz:** Why must all data-parallel GPUs apply the same averaged gradient rather than their own local gradient?
A. Otherwise the replicas diverge after the first step and stop being copies of one model
B. NCCL refuses to run if gradients differ between ranks
C. Local gradients are always zero on all but one GPU
D. Only GPU 0 can store the optimizer state

*Answer:* A. Otherwise the replicas diverge after the first step and stop being copies of one model. Data parallelism means every GPU holds the same model. If each GPU applied a different update, the weights would differ after one step. The job would then train several different models on fractions of the data.

## Lesson 2: The collective vocabulary, shown on four GPUs

NCCL offers eight collectives plus point-to-point operations. Learn them on one tiny example: four ranks, each with a 4-element buffer. Rank 0 holds [1, 2, 3, 4] and rank 1 holds [5, 6, 7, 8]. Rank 2 holds [9, 10, 11, 12] and rank 3 holds [13, 14, 15, 16].

The NCCL docs define each collective. With $p$ ranks and $N$ elements per rank:

- **AllReduce**: every rank gets the element-wise reduction, $out[i] = in_0[i] + in_1[i] + \dots + in_{p-1}[i]$.
- **Broadcast**: copies $N$ elements from one *root* rank to all ranks. The root is a rank, not a device number.
- **Reduce**: like AllReduce, but only the root receives the result.
- **AllGather**: each rank contributes $N$ values, and every rank receives all $pN$, ordered by rank index.

- **ReduceScatter**: the same reduction as Reduce, but NCCL cuts the result into $p$ equal blocks, and rank $i$ receives block $i$.
- **AlltoAll**: each rank provides $p$ chunks, and chunk $j$ goes to rank $j$. Rank $i$ receives chunk $i$ from every rank. Chunk $j$ of its output comes from rank $j$.
- **Gather** and **Scatter**: rooted versions. Gather collects everyone's data on the root. Scatter splits the root's buffer across ranks.
- **Send / Recv**: point-to-point transfers between two ranks, and both ranks must call (lesson 12). Since NCCL 2.29 there are also one-sided `ncclPutSignal` and `ncclWaitSignal`. These calls write into a peer's pre-registered memory without a matching call.

The reduction can be a sum, product, minimum, maximum or average. The figure applies each collective to the same starting buffers.

**Animation: Each collective applied to the same four buffers**
1. Starting state: each rank holds its own 4-element buffer. Every scene below starts again from these buffers.
2. Broadcast from root 0: every rank now holds rank 0's buffer.
3. Reduce to root 0 (sum): only rank 0 receives 1+5+9+13 = 28 and so on. The other ranks' buffers are unchanged.
4. AllReduce (sum): every rank receives [28, 32, 36, 40]. Same result as Reduce followed by Broadcast.
5. ReduceScatter (sum): the summed vector is cut into 4 blocks of one element; rank i keeps block i. Each rank holds a quarter of the answer.
6. AllGather of the ReduceScatter result: each rank contributes its block, ordered by rank. Everyone ends with [28, 32, 36, 40]: ReduceScatter then AllGather equals AllReduce.
7. AlltoAll: rank i sends its chunk j to rank j. Rank 0 receives element 0 from everyone: [1, 5, 9, 13]. The data is transposed across ranks; nothing is added.

Two identities from the NCCL docs are worth memorising. The fast algorithms rest on them:

- Reduce followed by Broadcast is equivalent to AllReduce.
- ReduceScatter followed by AllGather is equivalent to AllReduce.

The second identity is the more useful one. ReduceScatter leaves each rank owning one fully reduced piece. AllGather then gives every piece to everyone. Sharded training (FSDP, ZeRO) uses the two halves separately. It keeps only the reduce-scattered gradient shard (the slice of the gradient that one rank owns). It all-gathers weights only when a layer needs them.

> **warn:** Every rank must call the same collective with the same count and the same datatype. The NCCL docs say a mismatch is undefined behaviour, "including hangs, crashes, or data corruption". No error message tells you that rank 3 passed a different size. Usually the job only stops making progress.

A practical note on reductions. PyTorch's `ReduceOp` includes SUM, PRODUCT, MIN, MAX and PREMUL_SUM. It also includes AVG, which divides by the world size (the number of ranks). AVG is only available with the NCCL backend (NCCL 2.10 or later).

PREMUL_SUM multiplies each input by a scalar before the sum. So a framework can fold gradient scaling into the collective. The bitwise operations BAND, BOR and BXOR are not available with NCCL.

**Predict:** Four ranks each hold 4 tokens' worth of data, one token per destination expert, and run AlltoAll. Before looking at the figure's last scene: how many of its own 4 chunks does each rank keep?

*Answer:* **One.** Chunk $j$ of every rank goes to rank $j$. So rank $i$ keeps only its own chunk $i$. It sends the other 3 away and receives 3 in return. In general each rank sends $(p-1)/p$ of its buffer.

Unlike AllReduce, AlltoAll combines nothing, so the output is the same size as the input. AlltoAll is a distributed transpose. Mixture-of-experts layers use exactly this collective to send each token to the GPU that holds its expert.

**Quiz:** In sharded data parallelism, each of 4 GPUs stores only a quarter of a layer's weights. Right before the layer runs, every GPU needs the full weights. Which collective is that?
A. ReduceScatter
B. AllReduce
C. Broadcast from rank 0
D. AllGather

*Answer:* D. AllGather. Each GPU contributes its quarter, and every GPU receives all four quarters, ordered by rank. That is AllGather. AllReduce would add the quarters together, which is wrong for disjoint shards. Broadcast would need one rank to hold everything.

**Quiz:** Which pair of collectives, run one after the other, gives the same result as an AllReduce?
A. AllGather then Reduce
B. ReduceScatter then AllGather
C. Broadcast then ReduceScatter
D. AlltoAll then Broadcast

*Answer:* B. ReduceScatter then AllGather. ReduceScatter leaves each rank with one fully reduced block. AllGather then gives every rank all the blocks. The NCCL docs state this equivalence, and ring AllReduce works exactly this way.

## Lesson 3: Counting the cost: latency, bandwidth and the alpha-beta model

To compare algorithms we need a cost model. Take two numbers for one link. Sending a 4 KB message takes about 5.16 microseconds. Sending a 100 MB message takes about 4 milliseconds. A message about 24,000 times larger took only about 776 times longer. Why?

Every message pays a fixed startup cost before the first byte arrives. It also pays a cost per byte. Roger Hockney (1994) used the standard model for this, and so did Thakur, Rabenseifner and Gropp in their study of MPI collectives. The model writes the time to send $n$ bytes between two nodes as:

$$
T(n) = \alpha + n\beta, \qquad \beta = \frac{1}{B}
$$
*In this formula, alpha is the latency (startup time) per message, and it does not depend on size. Beta is the transfer time per byte, the inverse of the link bandwidth B.*

The numbers above came from assumed values $\alpha = 5\,\mu s$ and $B = 25$ GB/s, roughly one 200 Gb/s InfiniBand port (200 Gb/s divided by 8 bits per byte). Then:

- 4 KB: $5 + 4096 / 25000 = 5.16\,\mu s$. About 97% of it is latency.
- 100 MB: $5\,\mu s + 4$ ms. Latency is about 0.1%.

A useful crossover is the size where both terms are equal: $n_{1/2} = \alpha B = 125{,}000$ bytes. Well below this size, a message is **latency-bound**: more bandwidth does nothing. Well above it, the message is **bandwidth-bound**: a lower latency does nothing. Drag the sliders to see how the crossover moves.

**Animation: Time to send one message: latency plus size over bandwidth**
1. With 5 us and 25 GB/s, the total curve hugs the flat latency line until about 125 KB, then follows the bandwidth line. Small messages cost alpha no matter how fast the link is.
2. Raise bandwidth to 450 GB/s (an H100's NVLink in one direction). Large messages get 18 times faster, but messages under about 10 KB barely change: they were latency-bound.
3. Now cut latency to 1 us at 25 GB/s. Small messages get about 5 times faster and large ones not at all. Which knob matters depends entirely on message size.

Thakur et al. use two more assumptions to complete the model:

- A node can send one message and receive another at the same time at full speed. Such a link is full-duplex.
- Transfers between disjoint pairs of nodes do not slow each other down.

Reductions add a compute cost $\gamma$ per byte. On GPUs this cost is usually small next to $\beta$. So this course mostly omits it, as many analyses do.

Now price the naive all-reduce from lesson 1. GPU 0 gathers $p-1$ messages of $n$ bytes over one link, which takes $(p-1)(\alpha + n\beta)$. GPU 0 then sends the sum back, which takes the same time again:

$$
T_{\text{naive}} = 2(p-1)(\alpha + n\beta)
$$
*For p = 8 GPUs and a 100 MB gradient at 5 us and 25 GB/s: 2 x 7 x (5 us + 4 ms) = 56.07 ms. Every term grows linearly with p.*

> **warn:** Misconception: "communication speed is about bandwidth." Many real collectives are small. Take tensor-parallel decoding of one sequence: it all-reduces one hidden vector per layer. 4,096 BF16 values is 8 KB, far below $n_{1/2}$. So its cost is almost entirely latency multiplied by the number of sequential steps. For those small collectives, an algorithm with fewer steps wins even if it sends more bytes.

**Quiz:** With alpha = 5 us and B = 25 GB/s, roughly where does a single message switch from latency-bound to bandwidth-bound?
A. Around 125 bytes
B. Around 125 KB
C. Around 125 MB
D. There is no crossover; time is always proportional to size

*Answer:* B. Around 125 KB. Set alpha = n/B and solve: n = alpha x B = 5e-6 s x 25e9 B/s = 125,000 bytes. Below that size, the fixed startup dominates. Above it, the per-byte term dominates.

**Quiz:** You upgrade a cluster's links from 25 GB/s to 50 GB/s with the same latency. Which workload sees close to a 2x speedup in its collectives?
A. A data-parallel job all-reducing a 2 GB gradient every step
B. Tensor-parallel decoding that all-reduces 8 KB per layer
C. A barrier that sends zero-byte messages
D. All three get the same 2x speedup

*Answer:* A. A data-parallel job all-reducing a 2 GB gradient every step. The 2 GB transfer is bandwidth-bound, so halving beta nearly halves its time. An 8 KB message is below n1/2 = 125 KB, so alpha dominates its time. A barrier is pure latency.

## Lesson 4: Ring all-reduce, step by step

The ring fixes the bottleneck of the naive scheme. It gives every GPU the same job. Arrange the $p$ GPUs in a logical circle. Each GPU sends only to its right-hand neighbour and receives only from its left-hand neighbour. Cut each buffer into $p$ equal chunks.

The algorithm is the identity from lesson 2, run on the ring:

1. **Reduce-scatter**, $p-1$ steps. In each step, every GPU sends one chunk to the right. It adds the chunk that arrives from the left into its own copy. After $p-1$ steps, each GPU holds one chunk with contributions from all $p$ GPUs.
2. **All-gather**, $p-1$ more steps. Every GPU passes complete chunks to the right. The receiver copies them over its stale partial sums.

**Animation: Ring all-reduce on 4 GPUs (values from the simulator below)**
1. Start: rank r holds [1, 2, 3, 4] x 10^r, so each digit of a sum shows who contributed. The target is [1111, 2222, 3333, 4444] on every rank. Each buffer is cut into 4 chunks, one per column.
2. Reduce-scatter step 1: rank r sends chunk r to rank r+1 (rank 3 wraps to rank 0), which adds it to its own copy. Rank 0's chunk 3 becomes 4000 + 4 = 4004. All 4 links carry one chunk at once.
3. Step 2: each rank forwards the partial sum it just made. Rank 0 now holds 3303 = 3000 + 300 + 3 in chunk 2: three contributions so far.
4. Step 3: after p - 1 = 3 steps, each rank owns one complete chunk (green): rank 0 has 2222, rank 1 has 3333, rank 2 has 4444, rank 3 has 1111. That is a finished ReduceScatter.
5. All-gather step 1: each rank sends its complete chunk to the right; the receiver overwrites its stale partial instead of adding. Rank 0 gets 1111 from rank 3.
6. All-gather step 2: complete chunks keep moving one hop per step. Uncoloured cells like rank 0's 3303 are leftover partials that will be overwritten.
7. Step 3: after 2(p - 1) = 6 steps, every rank holds [1111, 2222, 3333, 4444]. Each rank sent 6 chunks of 1 element: 1.5 times its buffer, which is 2(p-1)/p.

Now count. In every one of the $2(p-1)$ steps, each GPU sends one chunk of $n/p$ bytes. At the same time it receives one chunk, and all links are busy in parallel. So the time is $2(p-1)$ message latencies plus $2(p-1)$ chunk transfers:

$$
T_{\text{ring}} = 2(p-1)\,\alpha + 2\,\frac{p-1}{p}\,n\beta
$$
*Each GPU sends (and receives) 2(p-1)/p times its buffer in total. Thakur et al. include the reduction cost and add (p-1)/p n gamma.*

With the lesson 3 numbers ($p = 8$, $n = 100$ MB, $\alpha = 5\,\mu s$, $B = 25$ GB/s): latency $2 \times 7 \times 5 = 70\,\mu s$, bandwidth $2 \times \tfrac{7}{8} \times 4$ ms $= 7.0$ ms, total **7.07 ms**. The naive scheme took 56.07 ms. Nothing got faster. The ring stopped wasting seven of the eight links.

The simulator below produced the figure. It runs the two phases exactly as described and counts what each rank sends.

```
import numpy as np

def ring_allreduce(bufs):
    p = len(bufs)
    data = [b.copy() for b in bufs]
    idx = np.array_split(np.arange(len(data[0])), p)   # p chunks
    sent = 0
    for s in range(p - 1):            # reduce-scatter: add what arrives
        out = [(r, (r - s) % p) for r in range(p)]
        msgs = [(r, c, data[r][idx[c]].copy()) for r, c in out]
        for r, c, v in msgs:
            data[(r + 1) % p][idx[c]] += v
        sent += len(idx[0])
    for s in range(p - 1):            # all-gather: copy what arrives
        out = [(r, (r + 1 - s) % p) for r in range(p)]
        msgs = [(r, c, data[r][idx[c]].copy()) for r, c in out]
        for r, c, v in msgs:
            data[(r + 1) % p][idx[c]] = v
        sent += len(idx[0])
    return data, sent

g = [np.array([1, 2, 3, 4]) * 10**r for r in range(4)]
out, sent = ring_allreduce(g)
print(out[2].tolist(), "on every rank:", all((o == out[0]).all() for o in out))
print("elements each rank sent:", sent)

n = 1_200_000
for p in (2, 4, 8, 16):
    bufs = [np.random.default_rng(r).integers(0, 9, n) for r in range(p)]
    out, sent = ring_allreduce(bufs)
    ok = all((o == sum(bufs)).all() for o in out)
    print(f"p={p:2d} correct={ok} sent/n={sent / n:.4f} 2(p-1)/p={2*(p-1)/p:.4f}")
```
*Python 3 with NumPy. Each step first builds all messages and then delivers them. So every rank sends before any rank receives, as on real links.*

```
[1111, 2222, 3333, 4444] on every rank: True
elements each rank sent: 6
p= 2 correct=True sent/n=1.0000 2(p-1)/p=1.0000
p= 4 correct=True sent/n=1.5000 2(p-1)/p=1.5000
p= 8 correct=True sent/n=1.7500 2(p-1)/p=1.7500
p=16 correct=True sent/n=1.8750 2(p-1)/p=1.8750
```
*Output of the run.*

NCCL's ring kernel follows the same plan. The *Demystifying NCCL* paper is by Hu et al., with NVIDIA's Sylvain Jeaugey among the authors. The paper lists the primitives that one loop of Ring AllReduce runs on $p$ GPUs, as $2p-1$ entries:

- step 0: `send` (push one chunk to the next GPU);
- steps 1 to $p-2$: `recvReduceSend` (receive, add, forward);
- step $p-1$: `recvReduceCopySend` (the final add produces a complete chunk; the GPU copies it to the output and forwards it);
- steps $p$ to $2p-3$: `recvCopySend` (store a finished chunk and forward it);
- step $2p-2$: `recv`.

The list has $2p-1$ entries because it counts the first send and the last receive separately. There are still $2(p-1)$ transfers per chunk. The same comments appear in NCCL's source, `src/device/all_reduce.h`.

> **tip:** PyTorch's docs promise that after `all_reduce` the tensor is bitwise identical on all ranks. The ring explains why. One GPU sums each chunk once, and after that the GPUs only copy the chunk. But the ring sums different chunks in different orders (chunk 2 started at rank 2). So the result can differ in the last bits from a single-GPU sum. The course *Deterministic inference: bitwise equivalence and reproducibility* covers that question.

**Predict:** A ring of 8 GPUs has one link that runs at half speed, because the link crosses a slower connection. Roughly how long does a large all-reduce take, compared with an all-fast ring?

*Answer:* **About twice as long.** Every step moves one chunk over every link at once. The next step cannot start until the slowest transfer has arrived. So the ring runs at the speed of its slowest link, for all $2(p-1)$ steps.

That is why ring order matters. NCCL searches the topology for rings that avoid slow hops. Lesson 9 shows how multi-node jobs keep the traffic on slow network hops as small as possible.

**Quiz:** In the reduce-scatter phase on p GPUs, how many bytes does each GPU send per step, for an n-byte buffer?
A. n, the whole buffer
B. n/2
C. n/p, one chunk
D. n x (p - 1)

*Answer:* C. n/p, one chunk. We cut each buffer into p chunks, and each step moves exactly one chunk per link. Over 2(p-1) steps, each GPU sends 2(p-1)/p x n bytes in total.

**Quiz:** Why does the all-gather phase copy arriving chunks instead of adding them?
A. Copying is faster on GPUs than adding
B. NCCL only supports addition in the first phase
C. The receiving GPU has no local copy of that chunk
D. Arriving chunks are already complete sums; adding again would count contributions twice

*Answer:* D. Arriving chunks are already complete sums; adding again would count contributions twice. After reduce-scatter, each chunk that circulates in phase 2 already contains all p contributions. The receiver's own copy is a stale partial sum, so the receiver overwrites it. Adding would count contributions twice.

## Lesson 5: Why the ring is bandwidth-optimal, and where it breaks

Look at the ring's bandwidth term again: $2\frac{p-1}{p} n\beta$. With 2 GPUs it is $1 \times n\beta$; with 8, $1.75\,n\beta$; with 1,000, about $2\,n\beta$. So the term barely grows.

Andrew Gibiansky wrote a 2017 post on Baidu's work, which brought the ring from high-performance computing into deep learning. The post put it this way: the communication cost "is constant and independent of the number of GPUs". The Horovod library (Sergeev and Del Balso, 2018) then built on ring reduction.

Can any algorithm send less? Patarasuk and Yuan (2009) proved it cannot.

Their argument applies to a reduction that is associative and commutative:

1. Consider an all-reduce of a single item on $p$ processes. They prove that the processes must communicate at least $2(p-1)$ partial results. Intuitively, $p-1$ messages are necessary to fold $p$ contributions into one sum. Then $p-1$ more messages are necessary to deliver the sum to everyone else.
2. With $X$ independent items and no compression, the total becomes $2(p-1)X$ item transfers, shared among $p$ processes. So at least one process must send at least $2\frac{p-1}{p}X$ items.

The ring makes every process send exactly that amount. So in this model the ring is **bandwidth-optimal**. Patarasuk and Yuan also show that you can lay out a ring on any tree-shaped network so that no two transfers share a link. They note that the ring is "only optimal in the bandwidth term, but not the latency term".

That last point is the weakness of the ring. The latency term $2(p-1)\alpha$ grows linearly with $p$. NVIDIA's NCCL 2.4 announcement states the problem directly: "latency scales linearly with the number of GPUs, preventing scaling above hundreds of GPUs."

The model with $\alpha = 5\,\mu s$ and $B = 25$ GB/s gives these times for a 100 MB all-reduce:

- 8 GPUs take 7.07 ms, of which latency is 1%.
- 512 GPUs take 13.09 ms, with 39% latency.
- 4,096 GPUs take 48.95 ms, with 84% latency.

For a 64 KB all-reduce, latency is already 94% of the time at 8 GPUs. Use the sliders to find where your own message sizes fall.

**Animation: Ring all-reduce time as the GPU count grows**
1. 100 MB: the bandwidth term (flat at about 8 ms) dominates up to a few hundred GPUs. The latency line, rising linearly, crosses it near p = 800.
2. 64 KB: the bandwidth term is microseconds. The total is the latency line almost everywhere: 2(p-1) sequential steps of 5 us each.
3. 100 MB on 450 GB/s links: the bandwidth term drops 18 times, so latency starts to dominate at a much smaller p, around 45 GPUs. Faster links make step count matter more.

**Predict:** Using the same model (100 MB, 5 us, 25 GB/s), a job grows from 512 to 1,024 GPUs. The 512-GPU ring all-reduce takes 13.09 ms. What does the 1,024-GPU one take?

*Answer:* **18.22 ms.** The bandwidth term barely moves. It is $2 \times \tfrac{1023}{1024} \times 4$ ms $= 7.99$ ms, against 7.98 ms before. But the latency term doubles, from $2 \times 511 \times 5\,\mu s = 5.11$ ms to $2 \times 1023 \times 5\,\mu s = 10.23$ ms. "Constant bandwidth cost" did not mean constant time. Lessons 6 and 7 reduce the latency term.

> **warn:** "The ring's cost is independent of the number of GPUs" is true only for the bytes each GPU sends. The number of sequential steps grows with every GPU you add, and so does the latency paid. At scale, or for small messages, the latency term dominates.

**Quiz:** The lower bound says some process must send at least 2(p-1)/p of the data. Which assumption, if broken, would let a system beat it?
A. That GPUs have more than 1 GB of memory
B. That the reduction is a sum rather than a maximum
C. That the ring has an even number of GPUs
D. That only the endpoints combine data: if a switch in the network adds partial sums, each GPU can send its data once

*Answer:* D. That only the endpoints combine data: if a switch in the network adds partial sums, each GPU can send its data once. The proof counts partial results exchanged between the processes that do the reducing. If the network itself reduces (lesson 10: NVLink SHARP, InfiniBand SHARP), each GPU can send its buffer once and receive the result once, about n each way instead of 2(p-1)/p x n.

## Lesson 6: Fewer steps: recursive doubling, halving and trees

The ring takes $2(p-1)$ steps because data moves only one hop per step. If ranks can talk to partners farther away, $\log_2 p$ steps are enough.

**Recursive doubling** works this way. Take a tiny example: 8 ranks each hold one number, 1 to 8.

1. In step 1, rank $i$ swaps its whole buffer with rank $i \oplus 1$ (XOR: 0 with 1, 2 with 3, ...). Both ranks add.
2. In step 2, the partner is $i \oplus 2$.
3. In step 3, the partner is $i \oplus 4$.

Each step doubles the number of contributions that every rank holds. After $\log_2 8 = 3$ steps, every rank has 36.

**Animation: Recursive doubling all-reduce on 8 ranks**
1. Start: rank i holds i + 1. Every rank needs the total, 36.
2. Step 1, partner = rank XOR 1: pairs (0,1), (2,3), (4,5), (6,7) swap and add. Each rank now holds the sum of 2 values.
3. Step 2, partner = rank XOR 2: rank 0 swaps with rank 2 (3 + 7), rank 4 with rank 6 (11 + 15). Each rank holds 4 contributions.
4. Step 3, partner = rank XOR 4: 10 + 26 = 36 everywhere after log2(8) = 3 steps. A ring would need 14. But every step moved the whole buffer.

The price is bandwidth. Every step sends the **whole** buffer, so the bandwidth term is $n \log_2 p\,\beta$ instead of the ring's $2\frac{p-1}{p}n\beta$. Thakur, Rabenseifner and Gropp list the costs of the main all-reduce algorithms. Their list ignores the compute term:

- Ring: $2(p-1)\alpha + 2\frac{p-1}{p}n\beta$.
- Recursive doubling: $\log_2 p\,\alpha + n\log_2 p\,\beta$.
- **Rabenseifner's algorithm**: a reduce-scatter by *recursive halving*, then an all-gather by recursive doubling: $2\log_2 p\,\alpha + 2\frac{p-1}{p}n\beta$. In recursive halving, a rank exchanges half the buffer with a partner and keeps the other half. The partner distance halves each step.
- Binomial-tree reduce, then broadcast: $2\log_2 p\,(\alpha + n\beta)$.

```
from math import log2
a, B = 5e-6, 25e9            # assumed: 5 us per message, 25 GB/s per direction
def ring(p, n):   return 2*(p-1)*a + 2*(p-1)/p * n/B
def recdbl(p, n): return log2(p)*a + log2(p) * n/B
def raben(p, n):  return 2*log2(p)*a + 2*(p-1)/p * n/B
def tree(p, n):   return 2*log2(p) * (a + n/B)   # binomial reduce + bcast

p = 64
print(f"{'bytes':>11} {'ring':>8} {'rec-dbl':>8} {'raben':>8} {'b-tree':>8}  (ms)")
for n in (1024, 65536, 1_000_000, 16_000_000, 100_000_000):
    row = [f(p, n) * 1e3 for f in (ring, recdbl, raben, tree)]
    print(f"{n:>11,} " + " ".join(f"{t:8.3f}" for t in row))

lp = log2(p)   # where recursive doubling and ring cost the same
n_eq = (2*(p-1) - lp) * a / ((lp - 2*(p-1)/p) / B)
print(f"recursive doubling beats ring below {n_eq/1e6:.2f} MB")
```
*Python 3. We use the same assumed link as before: 5 us per message, 25 GB/s. The formulas come from Thakur et al. (2005), without the compute term.*

```
      bytes     ring  rec-dbl    raben   b-tree  (ms)
      1,024    0.630    0.030    0.060    0.060
     65,536    0.635    0.046    0.065    0.091
  1,000,000    0.709    0.270    0.139    0.540
 16,000,000    1.890    3.870    1.320    7.740
100,000,000    8.505   24.030    7.935   48.060
recursive doubling beats ring below 3.72 MB
```
*Output of the run.*

Read the table. For 1 KB and 64 KB, recursive doubling is 14 to 21 times faster than the ring: 6 steps instead of 126. At 100 MB it is almost 3 times slower, because it sends the full buffer 6 times. On paper, Rabenseifner's algorithm beats the ring at every size: it has ring bandwidth with logarithmic latency.

In practice it does not, and the sources give two reasons. First, the algorithm is built for powers of two. Other process counts need extra steps, and Thakur et al. estimate that these steps roughly double its bandwidth term. Second, its butterfly pattern makes every rank talk to a distant partner at the same moment. On real clusters, this pattern causes network contention (the central point of Patarasuk and Yuan).

MPICH's own measurements found the ring faster than recursive doubling for long-message all-gather (the second half of an all-reduce). Thakur et al. attribute this result to the ring's nearest-neighbour pattern.

> **key:** No single algorithm is best. Few steps win for small messages, and few bytes win for large ones. The network's shape decides whether the model's assumptions hold. Real libraries pick an algorithm per call. MPICH picks by message size and process count. NCCL uses a tuning model over message size, topology and GPU type (lesson 11).

**Quiz:** Why does recursive doubling lose to the ring for a 100 MB all-reduce on 64 GPUs?
A. It needs more sequential steps than the ring
B. Each of its log2(p) steps sends the full buffer, so each GPU sends 6 x 100 MB instead of 1.97 x 100 MB
C. It cannot handle floating-point sums
D. It only works for 8 or fewer GPUs

*Answer:* B. Each of its log2(p) steps sends the full buffer, so each GPU sends 6 x 100 MB instead of 1.97 x 100 MB. Recursive doubling has fewer steps (6 versus 126), so it wins for small messages. But its bandwidth term is n log2 p beta. Here that term is 600 MB per GPU, against the ring's 2(p-1)/p x 100 MB = 197 MB.

**Quiz:** A job uses 48 GPUs and all-reduces 4 KB messages. Which concern would make you hesitate to use plain recursive doubling?
A. 48 is not a power of two, so the exchange pattern needs extra steps to fold in the leftover ranks
B. 4 KB is too large for a latency-optimal algorithm
C. Recursive doubling cannot run on NVLink
D. It uses more GPU memory than the ring

*Answer:* A. 48 is not a power of two, so the exchange pattern needs extra steps to fold in the leftover ranks. Recursive doubling and halving pair ranks by XOR, and XOR pairing is exact only for powers of two. Thakur et al. handle other counts with extra preliminary and final steps. These extra steps add latency.

## Lesson 7: NCCL's double binary tree: log latency at ring bandwidth

A tree is the natural shape for low latency. First, reduce up the tree: each node adds its children's data to its own and passes the result to its parent. Then broadcast the total back down. With pipelining, the buffer moves as many small chunks that flow up the tree one behind another. So the latency is about $\log_2 p$ hops rather than $p$.

But a single binary tree wastes bandwidth. A leaf sends its data up once and receives once. An interior node receives from two children and sends to its parent. Then it receives from its parent and sends to two children. So an interior node handles about twice as much as a leaf. The leaves leave half their link capacity unused.

NCCL 2.4 (Sylvain Jeaugey, NVIDIA, 2019) fixed the bandwidth problem with **two** binary trees. The design builds on the two-tree algorithms of Sanders, Speck and Träff. The two trees are complementary: "each rank is at most a node in one tree and a leaf in the other". Each tree carries half of the data. So each rank "will at most receive half of the data twice and send half of the data twice, which is as optimal as rings in terms of data sent/received", while the latency stays logarithmic.

NVIDIA measured up to 180 times lower latency than flat rings at 24,576 GPUs on the Summit supercomputer. For large messages, NCCL "automatically switches back to rings" when rings give more bandwidth.

**Animation: The two trees NCCL builds for 8 nodes**
1. Tree 0, from NCCL's ncclGetBtree: root 0 has one child, 4. Interior nodes are 0, 2, 4, 6; the odd nodes are leaves. This tree carries half of the buffer.
2. Reduce phase in tree 0: chunks flow from the leaves up through 2 and 6, then 4, to the root 0. Pipelining keeps every level busy with a different chunk.
3. Tree 1 is tree 0 mirrored (rank r becomes 7 - r) because 8 is even. Now the odd nodes 7, 3, 1, 5 are interior and the even nodes are leaves.
4. Tree 1 (drawn) runs at the same time as tree 0, on the other half of the data. No node is interior in both, so every node's links carry roughly equal traffic: ring-like bandwidth with about log2(p) hops of latency.

The construction is a few lines of bit manipulation in NCCL's `src/graph/trees.cc`. In tree 0, with root 0, a rank's parent and children come from its lowest set bit. The second tree reuses the same function. When the node count is even, the second tree is the **mirror** of the first ($r \to n-1-r$). When the count is odd, the second tree is the first tree **shifted by one** rank. The Python port below reproduces the source and prints the 8-node trees drawn above.

```
# Python port of ncclGetBtree / ncclGetDtree (NCCL src/graph/trees.cc)
def btree(n, r):
    bit = 1
    while bit < n and not (bit & r):
        bit <<= 1
    if r == 0:
        return -1, [bit >> 1] if n > 1 else []
    up = (r ^ bit) | (bit << 1)
    if up >= n:
        up = r ^ bit
    low = bit >> 1
    kids = [r - low] if low else []
    d1 = r + low if low else -1
    while d1 >= n:            # shrink until the right child exists
        d1 = r + low if low else -1
        low >>= 1
    return up, kids + ([d1] if d1 != -1 else [])

def dtree(n, r):              # second tree: mirror (n even) or shift (n odd)
    if n % 2 == 0:
        f = lambda x: n - 1 - x
        up, kids = btree(n, f(r))
    else:
        f = lambda x: (x + 1) % n
        up, kids = btree(n, (r - 1) % n)
    return btree(n, r), (-1 if up == -1 else f(up), [f(k) for k in kids])

n = 8
for r in range(n):
    (u0, k0), (u1, k1) = dtree(n, r)
    print(f"node {r}: tree0 up={u0:2d} kids={k0}  tree1 up={u1:2d} kids={k1}")
inner = [{r for r in range(n) if dtree(n, r)[t][1]} for t in (0, 1)]
print("interior in both trees:", inner[0] & inner[1] or "none")
```
*Python 3 port of ncclGetBtree and ncclGetDtree. We checked it against a line-by-line port for every node count from 1 to 199.*

```
node 0: tree0 up=-1 kids=[4]  tree1 up= 1 kids=[]
node 1: tree0 up= 2 kids=[]  tree1 up= 3 kids=[2, 0]
node 2: tree0 up= 4 kids=[1, 3]  tree1 up= 1 kids=[]
node 3: tree0 up= 2 kids=[]  tree1 up= 7 kids=[5, 1]
node 4: tree0 up= 0 kids=[2, 6]  tree1 up= 5 kids=[]
node 5: tree0 up= 6 kids=[]  tree1 up= 3 kids=[6, 4]
node 6: tree0 up= 4 kids=[5, 7]  tree1 up= 5 kids=[]
node 7: tree0 up= 6 kids=[]  tree1 up=-1 kids=[3]
interior in both trees: none
```
*Output of the run.*

The *Demystifying NCCL* analysis adds two details. First, NCCL builds the branching tree only **across nodes**. Inside a node, NCCL links the local GPUs in a simple chain. The reason: NVLink inside the node is fast, and a chain needs no extra fan-in. Second, each role runs its own primitives:

- A leaf runs `send` then `recv`.
- A middle GPU runs `recvReduceSend` (up) then `recvCopySend` (down).
- The root runs `recvReduceCopySend`.

Tree AllReduce is a *pipelined* pattern, so consecutive chunks overlap across levels.

Trees serve AllReduce. For AllGather and ReduceScatter at scale, NCCL 2.23 added **PAT** (Parallel Aggregated Trees, Jeaugey 2025). PAT is a logarithmic algorithm built on the Bruck algorithm. At first, PAT was for one GPU per node.

**Predict:** In tree 0 above, node 4 is interior. In tree 1, what is node 4, and why does that matter for its links?

*Answer:* **A leaf** (its parent in tree 1 is node 5). In tree 0, node 4 is interior for its half of the data: it receives from two children and sends to one parent. In tree 1, it only sends its half up and receives the result down. Every node is interior in one tree and a leaf in the other. So, summed over both trees, every node carries the same load, and every link stays evenly loaded. With one tree, interior nodes would carry about twice the traffic of leaves, and they would limit the speed of everyone.

**Quiz:** Why does NCCL use two binary trees instead of one?
A. A single tree loads interior nodes with about twice the traffic of leaves; two complementary trees, each with half the data, balance every rank
B. One tree cannot reach all ranks when the count is odd
C. Two trees halve the number of steps compared with one tree
D. The second tree is a backup in case a node fails

*Answer:* A. A single tree loads interior nodes with about twice the traffic of leaves; two complementary trees, each with half the data, balance every rank. Interior nodes handle data from two children plus a parent. NCCL makes every rank interior in at most one tree and gives each tree half the data. That design evens the load, so per-rank traffic matches the ring while latency stays logarithmic.

**Quiz:** Take a 2 GB gradient all-reduce on the 8 GPUs of one NVLink server without NVLink SHARP (an A100 server, say). Which algorithm would you expect NCCL's tuner to choose, and why?
A. Tree, because trees always beat rings
B. Recursive doubling, because 8 is a power of two
C. Ring, because the message is large and bandwidth-bound and 8 ranks add little latency
D. No collective at all, since the GPUs share memory

*Answer:* C. Ring, because the message is large and bandwidth-bound and 8 ranks add little latency. Large messages are bandwidth-bound. For such messages, the ring's simple neighbour pattern reaches peak bandwidth. Its latency term with 8 ranks is tiny next to the transfer time. The NCCL blog and the Demystifying NCCL benchmarks both find rings best for large messages and trees for small ones. On Hopper and later NVSwitch systems, NCCL would usually pick NVLink SHARP instead (lesson 10).

## Lesson 8: The wires: PCIe, NVLink, NVSwitch and the network card

The cost model needs real $\alpha$ and $B$, and those values come from the wires. Here is a simple guide: inside a server, GPUs connect through links roughly ten times faster than the network between servers. That gap shapes every multi-GPU design.

Inside a server, there are two kinds of GPU-to-GPU path:

- **PCIe** is the general-purpose bus that also connects NICs (network interface cards) and SSDs. GPUs can read each other's memory over PCIe (*GPUDirect peer-to-peer*), through PCIe switches or through the CPU.
- **NVLink** is NVIDIA's dedicated GPU-to-GPU link.

The course *RDMA: kernel-bypass networking with verbs* covers PCIe topology and GPUDirect RDMA for the NIC side. This lesson stays with the numbers.

From NVIDIA's Hopper architecture post: an H100 has **18 NVLink links**, each giving 25 GB/s in each direction, for **900 GB/s total**. An A100 has 12 links and 600 GB/s total. NVIDIA's NVLink page lists 1,800 GB/s per GPU for Blackwell (fifth-generation NVLink). It lists 3,000 GB/s over 36 links for Vera Rubin (sixth generation, preliminary). The Hopper post gives a x16 PCIe Gen 5 slot as 128 GB/s total, 64 GB/s each way. So H100 NVLink is 7 times PCIe Gen 5.

Between servers, each GPU typically gets a network card. A DGX H100 has 8 H100 GPUs, 4 NVSwitch chips and 8 ConnectX-7 InfiniBand cards. Each card runs at up to 400 Gb/s, which is 50 GB/s per direction.

> **warn:** "900 GB/s" is the sum of both directions: 18 links x 25 GB/s x 2. A ring sends and receives at the same time. Also, nccl-tests' bus bandwidth (lesson 15) is a number to compare with the hardware's bottleneck speed. So for H100 NVLink, compare against about 450 GB/s per direction. If you compare a measured 400 GB/s with 900, a healthy system looks broken.

**Animation: Bandwidth per GPU, one direction (GB/s)**
1. Per-direction bandwidth, halved from NVIDIA's bidirectional totals. One H100's NVLink is 9 times its 400 Gb/s network card, so traffic that leaves the server is the expensive part.
2. The lesson 3 rule applies here too: these are only the bandwidth term. Small collectives on any of these links are still latency-bound.

With 8 GPUs, direct links between every pair would split each GPU's 18 links seven ways. Instead, an **NVSwitch** sits in the middle. Each GPU connects all its links to the switches, and then any GPU can talk to any other at full NVLink speed. The third-generation NVSwitch has 64 NVLink ports. Importantly for lesson 10, it also has hardware for multicast and in-network reductions.

NVIDIA's larger systems extend one NVLink domain (a group of GPUs that all connect over NVLink) beyond one server. The NVLink page lists domains of 8 or 72 GPUs for Blackwell and for Vera Rubin.

**Animation: One server and the paths NCCL can choose (simplified)**
1. Simplified: a DGX H100 has 8 GPUs, 4 NVSwitch chips and 8 NICs; 4 GPUs and 1 NIC are drawn. Each GPU's NVLinks go to the switch fabric, so any pair talks at full speed.
2. GPU 0 to GPU 3 inside the server: NCCL's P2P transport over NVLink through the switch, GPU memory to GPU memory with no host copy.
3. GPU 0 to another server with GPUDirect RDMA: the NIC under the same PCIe switch reads GPU memory directly. A CPU proxy thread posts the RDMA work but does not copy the data.
4. Without GPUDirect RDMA (for example, when the platform does not support it), data is staged through a host buffer in CPU memory: one extra trip over PCIe on this side.

NCCL picks a **transport** (the type of path for data) per pair of GPUs. It bases the choice on the topology it detects at startup. The *Demystifying NCCL* paper describes the transports:

- **P2P**: direct GPU-to-GPU copies over NVLink or PCIe.
- **SHM**: copies through a shared buffer in host memory. NCCL uses SHM when P2P is unavailable or slow, for example PCIe peer-to-peer across CPU sockets.
- **NET**: InfiniBand or RoCE verbs, or plain TCP sockets. NET uses GPUDirect RDMA when the NIC and GPU share a PCIe switch.

`NCCL_P2P_LEVEL` sets how far apart two GPUs can be and still use P2P: `LOC` (never), `NVL` (NVLink only), `PIX` (same PCIe switch), `PXB` (through PCIe switches), `PHB` (same NUMA node, through the CPU) or `SYS` (across sockets). If you leave it unset, NCCL chooses.

**Quiz:** nccl-tests reports an all-reduce bus bandwidth of 400 GB/s on an 8 x H100 NVLink server. What is the right reading?
A. Poor: less than half of the 900 GB/s NVLink figure
B. About 89% of the roughly 450 GB/s per-direction NVLink bandwidth, which is healthy
C. Impossible: NVLink cannot exceed PCIe Gen 5 speed
D. It means only 4 of the 8 GPUs participated

*Answer:* B. About 89% of the roughly 450 GB/s per-direction NVLink bandwidth, which is healthy. 900 GB/s counts both directions. Bus bandwidth is a number to compare with the bottleneck link's speed. For H100 NVLink, that speed is about 450 GB/s per direction. 400 / 450 is 89%.

**Quiz:** A team spreads an 8-way tensor-parallel group across two DGX H100 servers, 4 GPUs in each. What is the main cost?
A. NVSwitch cannot route between 4-GPU groups
B. NCCL refuses communicators that span servers
C. Tensor parallelism needs exactly 8 GPUs in one server or it computes wrong results
D. Half of the per-layer all-reduce traffic must cross 50 GB/s network cards instead of 450 GB/s NVLink, and the ring runs at its slowest hop

*Answer:* D. Half of the per-layer all-reduce traffic must cross 50 GB/s network cards instead of 450 GB/s NVLink, and the ring runs at its slowest hop. Results stay correct, but the slowest link paces each all-reduce step. The ring's network hops are 9 times slower than NVLink. That is why teams usually keep tensor parallelism inside one NVLink domain.

## Lesson 9: Across servers: hierarchical all-reduce and network rails

Now take 4 servers with 8 GPUs each, 32 GPUs in all. They all-reduce a 100 MB gradient. Inside a server, GPUs use NVLink, at an assumed 450 GB/s and 2 us per step. Between servers, each GPU has one 400 Gb/s NIC: 50 GB/s and an assumed 5 us per step.

A **flat ring** goes through all 32 GPUs, ordered server by server. It has 28 fast NVLink hops and 4 slow network hops. Every step waits for the slowest hop, so the whole ring runs at network speed. Also, only 8 of the 32 NICs carry anything (on each server, one sends and one receives). The other 24 sit idle.

The **hierarchical** (two-dimensional) version applies the lesson 2 identity in layers. NVIDIA's NCCL 2.4 post describes it:

1. **Reduce-scatter inside each server** over NVLink. Each GPU now owns a fully reduced 1/8 of the server's gradient (12.5 MB).
2. **All-reduce across servers**, separately for each slice. GPU $i$ of every server all-reduces its 12.5 MB slice with GPU $i$ of the other servers. Eight of these all-reduces run at once, each over its own NIC.
3. **All-gather inside each server** over NVLink, so every GPU gets the full result.

A **rail** is the set of NICs with the same local index on every server, wired to the same network switches. Step 2 keeps each slice on its own rail.

```
# 4 nodes x 8 GPUs. Assumed: NVLink 450 GB/s and 2 us per step inside a node;
# one 400 Gb/s NIC per GPU (50 GB/s) and 5 us per step between nodes.
nodes, g, n = 4, 8, 100e6
nv_a, nv_B, net_a, net_B = 2e-6, 450e9, 5e-6, 50e9

def ring_rs(p, n, a, B): return (p-1)*a + (p-1)/p * n/B    # reduce-scatter (same for all-gather)
def ring_ar(p, n, a, B): return 2 * ring_rs(p, n, a, B)

p = nodes * g   # one flat ring: every step waits for the slowest hop, a network hop
flat = ring_ar(p, n, net_a, net_B)
print(f"flat ring over {p} GPUs: {flat*1e3:.3f} ms, network bytes per crossing GPU = {2*(p-1)/p*n/1e6:.1f} MB")

rs = ring_rs(g, n, nv_a, nv_B)               # 1. reduce-scatter inside each node
ar = ring_ar(nodes, n/g, net_a, net_B)       # 2. all-reduce n/8 across nodes, 8 rails at once
ag = rs                                      # 3. all-gather inside each node
print(f"hierarchical: RS {rs*1e3:.3f} + AR {ar*1e3:.3f} + AG {ag*1e3:.3f} = {(rs+ar+ag)*1e3:.3f} ms")
print(f"network bytes per GPU = {2*(nodes-1)/nodes*n/g/1e6:.2f} MB, all 8 NICs busy")
```
*Python 3. The ring formulas from lesson 4 apply to each phase. The comments state the link numbers, which are assumptions, not measurements.*

```
flat ring over 32 GPUs: 4.185 ms, network bytes per crossing GPU = 193.8 MB
hierarchical: RS 0.208 + AR 0.405 + AG 0.208 = 0.822 ms
network bytes per GPU = 18.75 MB, all 8 NICs busy
```
*Output of the run.*

**Animation: One 100 MB all-reduce on 4 servers x 8 GPUs (model)**
1. Flat ring over 32 GPUs: 62 steps, each paced by a 50 GB/s network hop: 4.19 ms. Only 8 of the 32 NICs, one sending and one receiving per server, carry traffic.
2. Hierarchical: reduce-scatter on NVLink (0.21 ms), then an all-reduce of only 12.5 MB per GPU across servers on all 8 rails at once (0.41 ms), then all-gather on NVLink (0.21 ms).
3. Side by side: 0.82 ms against 4.19 ms in this model. The network now carries 18.75 MB per GPU spread over all NICs, instead of 194 MB through each of a few.

> **warn:** Our model simplifies one thing: NCCL does not run one flat ring. NCCL splits each collective over several **channels**, each with its own ring or tree. Different channels can leave the server through different NICs (lesson 11). Channels recover much of the gain shown here, so treat the model's 5x gap as an upper bound.
> 
> The three-phase picture explains *why* the hierarchical version works. Keep the large volumes on NVLink, and spread a small, equal share over every NIC.

Some NCCL settings exist because of rails:

- `NCCL_CROSS_NIC` decides whether one ring or tree can use different NICs on different servers. The default, 2, tries to keep the same NIC but allows others. The value 0 always uses the same NIC "to avoid crossing network rails".
- **PXN** (since NCCL 2.12) lets a GPU send through a NIC that is not its own. The GPU first moves the data over NVLink to a GPU near that NIC. `NCCL_PXN_DISABLE=1` turns PXN off.
- For trees, the double binary tree of lesson 7 spans servers. Inside each server, the GPUs form a chain over NVLink.

**Quiz:** In the hierarchical scheme above, how much data does each GPU send over the network for the 100 MB all-reduce?
A. 100 MB
B. 175 MB
C. 18.75 MB
D. 12.5 MB

*Answer:* C. 18.75 MB. Step 2 all-reduces a 12.5 MB slice among 4 servers with a ring. So each GPU sends 2 x 3/4 x 12.5 MB = 18.75 MB. The full 100 MB never crosses the network from any one GPU.

**Quiz:** Why does the cross-server phase operate on only 1/8 of the data?
A. Because the reduce-scatter inside the server already summed the 8 local gradients and left each GPU owning a distinct 1/8 of the result
B. Because NCCL compresses gradients 8 to 1 before sending them
C. Because only 1 GPU per server takes part in the cross-server phase
D. Because the network can only carry 1/8 of NVLink's bandwidth

*Answer:* A. Because the reduce-scatter inside the server already summed the 8 local gradients and left each GPU owning a distinct 1/8 of the result. After the reduce-scatter inside the server, the server's 8 GPUs together hold one fully reduced copy. The copy consists of 8 disjoint slices. Each slice only needs combining with the same slice on other servers. All 8 slices travel in parallel over 8 NICs.

## Lesson 10: Letting the switch add: NVLink SHARP and in-network reduction

Lesson 5's lower bound contains an assumption: the processes that hold the data do all the adding. Now drop that assumption. Suppose the switch between the GPUs could add:

1. Each GPU sends its buffer into the switch once.
2. The switch sums the contributions as they pass through.
3. Each GPU receives the result once.

That is about $n$ bytes each way, instead of $2\frac{p-1}{p}n$.

The third-generation NVSwitch does this in-switch reduction. NVIDIA's Hopper post says it "provides hardware acceleration of collective operations with multicast and NVIDIA SHARP in-network reductions". SHARP stands for Scalable Hierarchical Aggregation and Reduction Protocol. The post reports "up to 2x throughput gain" for small collectives over NCCL on the previous-generation A100. It also reports a much lighter load on the GPUs' SMs (streaming multiprocessors, the GPU's compute units).

**Animation: All-reduce with the switch doing the sum (idealized)**
1. Each GPU pushes its buffer into the switch once. With values 1, 10, 100 and 1000 for one element, nothing is added on any GPU.
2. The switch's reduction engine adds the four contributions as they arrive.
3. Multicast: the switch writes the one result to all four GPUs. Each GPU sent n and received n: about 1 x n each way, against 1.5 x n for a 4-GPU ring.

How does a kernel reach the switch's adder? It uses **multimem** addresses. A multimem address is one virtual address that maps to the same buffer on several GPUs. The PTX instruction set has three operations on these addresses:

- `multimem.ld_reduce` loads from all the memory locations the address points to and returns their reduction (for example the sum).
- `multimem.st` stores one value to all of those locations.
- `multimem.red` performs a reduction into all of them.

In NCCL's implementation, each GPU pulls the reduced value for its own slice with `multimem.ld_reduce`. Then it multicasts the value with `multimem.st`. The bytes per GPU are the same as in the figure.

NCCL wraps this method as the **NVLS** algorithm (NVLink SHARP, since NCCL 2.17) and **NVLSTree** (2.18). NVLSTree combines NVLS with trees across servers. NCCL's docs say both "enable NVLink SHARP offload". On the InfiniBand side, the **CollNet** algorithms offload reductions to SHARP-capable network switches through a plugin (`NCCL_COLLNET_ENABLE=1`).

**Animation: Bytes each GPU sends per all-reduce, as a multiple of n**
1. Ring traffic per GPU is 2(p-1)/p x n: 1.0, 1.5, 1.75 and 1.97. It approaches 2 as p grows.
2. Idealized in-switch reduction: each GPU sends its n bytes once, whatever p is. The ratio approaches 2 for large p. (NVIDIA's 'up to 2x' is versus NCCL on A100, a different GPU.) Simplified: real kernels move a little more and pay switch latency.

The second benefit is SMs. NCCL's ring kernels run on the GPU's own streaming multiprocessors, one CUDA block per channel (lesson 11). While communication overlaps compute, those SMs are not available for compute. NVIDIA's NCCL 2.27 post says: "Traditional ring-based implementations can consume 16 or more SMs", while "with NVLink and IB SHARP, this demand is reduced to 6 SMs or fewer".

That release also brought SHARP to AllGather and ReduceScatter. With NVLink SHARP and InfiniBand SHARP together, the support is end to end.

NCCL's docs say that `NCCL_NVLS_ENABLE` defaults to using NVLink SHARP on third-generation NVSwitch systems (Hopper and later) where the system supports it. Set it to 0 to compare runs without it. NCCL 2.27 also added low-latency kernels for *symmetric memory*. Symmetric memory is buffers registered collectively with `ncclCommWindowRegister`, so they have identical virtual addresses on every GPU. NVIDIA reports that these kernels cut small-message latency by up to 9 times inside one NVLink domain.

> **key:** "Bandwidth-optimal" is only optimal under its assumptions. When the network itself reduces, each GPU's traffic drops from about $2n$ to about $n$. The GPU also stops spending SMs on additions and copies. Hardware changes the best algorithm. That is why NCCL re-tunes for every system it runs on.

**Predict:** On an 8-GPU NVSwitch server, a large all-reduce is bandwidth-bound. In the idealized model, how much faster can in-switch reduction be than the ring?

*Answer:* **About 1.75 times.** The ring makes each GPU send $2 \times 7/8 = 1.75\,n$, but in-switch reduction needs about $1\,n$. At 72 GPUs the ratio would be about 1.97. Real gains depend on message size, switch latency and the kernel's exact access pattern. Also, NVIDIA measured its "up to 2x" against NCCL on A100, not against a ring on the same switch. For many jobs, the bigger practical win is the SMs that it frees for compute.

**Quiz:** Patarasuk and Yuan proved that the ring is bandwidth-optimal. Why can in-switch reduction beat the ring?
A. It compresses gradients to FP8 before sending
B. The proof assumes the endpoints do the reducing; when the switch adds, each GPU only sends its data once and receives the result once
C. The ring proof only covers CPUs, not GPUs
D. It skips GPUs whose gradients are zero

*Answer:* B. The proof assumes the endpoints do the reducing; when the switch adds, each GPU only sends its data once and receives the result once. The lower bound counts partial results exchanged among the reducing processes. An adder inside the switch is outside that model. So the per-GPU traffic can drop from 2(p-1)/p x n toward n.

## Lesson 11: Inside NCCL: communicators, channels and protocols

Everything in NCCL happens inside a **communicator**. A communicator is an object that names a fixed set of GPUs and gives each one a rank from 0 to $p-1$. It also holds the rings, trees and connections that NCCL builds for those GPUs. Each participating GPU has its own communicator object and passes it to every call.

Creating a communicator is a small distributed handshake:

1. One rank calls `ncclGetUniqueId`. The call returns an ID that "has to be broadcast to all participating threads and processes".
2. Any CPU-side mechanism can carry the ID: a pointer passed between threads, MPI, or a launcher's key-value store.
3. Every rank calls `ncclCommInitRank(&comm, nranks, id, rank)`.

Inside one process, `ncclCommInitAll` creates all the communicators at once. But `ncclCommInitAll` "does not permit inter-node communication".

**Animation: Bootstrapping a 3-rank communicator**
1. Rank 0 creates the unique ID and publishes it through a CPU-side channel; here, a launcher's key-value store.
2. The other ranks fetch the same ID. NCCL itself does not care how it travels, only that every rank gets identical bytes.
3. All three call ncclCommInitRank with the ID and their rank. NCCL exchanges addresses, detects the topology, and builds rings and trees that it reuses for every later call.

The docs give some rules that are worth knowing:

- One CUDA device may not appear as two ranks of the same communicator ("not supported and may lead to hangs"). NCCL 2.30 added an experimental opt-in, `NCCL_MULTI_RANK_GPU_ENABLE`.
- `ncclCommSplit` makes sub-communicators from an existing communicator. Frameworks use it to build separate groups for tensor parallelism and data parallelism.
- When something fails, `ncclCommAbort` cancels outstanding work. Then you can destroy the communicator and create it again. `ncclCommDestroy` is for clean shutdown.

NCCL then splits each collective call into **channels**. The *Demystifying NCCL* paper explains why. One SM cannot saturate NVLink or InfiniBand on its own, so NCCL divides the buffer across channels. Each channel runs as a separate CUDA block on its own SM, with its own ring or tree and possibly its own NIC.

Inside a channel, data moves through a buffer split into slots (usually 8). So receiving, reducing and sending different chunks overlap.

Each transfer also uses one of three **protocols**. A protocol sets how the receiver learns that data has arrived. The three protocols trade latency for bandwidth in different ways:

- **Simple**: large chunks, with memory fences that make data visible before NCCL sets a flag. Bandwidth is near peak, but each handoff is slow.
- **LL** (low latency): every 8-byte store carries 4 bytes of data and a 4-byte flag, written together. The receiver polls the flag and needs no fence. Handoffs are fast, but at most half the bytes are data.
- **LL128**: the same idea in 128-byte units, with 120 bytes of data plus an 8-byte flag. LL128 relies on 128-byte writes that are never split or reordered. So NCCL enables LL128 only where the hardware guarantees that property.

**Animation: NCCL's three protocols**
1. Approximate latency per hop in microseconds, from the table in Demystifying NCCL: about 6 for Simple, 1 for LL, 2 for LL128.
2. Share of each transfer unit that is payload, in percent: Simple about 100, LL 4 of 8 bytes = 50, LL128 120 of 128 = 93.75. The paper (citing Jeaugey's 2019 Summit talk) reports LL at 25 to 50% of peak and LL128 near 95%.

For every call, NCCL picks an (algorithm, protocol) pair and a channel count. A tuning model makes the choice from the message size, the topology and the GPU architecture. The *Demystifying NCCL* benchmarks on 16 GH200 nodes show the pattern:

- Across nodes, LL and LL128 were best below about 64 KiB, and Simple won for very large messages.
- Inside a node, LL128 stayed strong at all sizes over NVLink.
- Rings won large messages, and trees won small ones.

For most cases, the paper advises you to rely on NCCL's autotuning.

`NCCL_BUFFSIZE` sets the per-channel buffer for Simple (default 4 MiB). Older knobs such as `NCCL_NTHREADS` are discouraged. The paper notes that recent versions typically ignore them.

> **warn:** `NCCL_ALGO` and `NCCL_PROTO` restrict NCCL's choices. They do not make NCCL faster. The docs discourage setting `NCCL_PROTO`, except to disable a protocol when you suspect a bug. The docs also warn that "enabling LL128 on platforms that don't support it can lead to data corruption". Use these variables to debug or to test a hypothesis, then remove them.

**Quiz:** Why can the LL protocol never exceed about half of a link's bandwidth?
A. It only uses half of the GPU's SMs
B. Each 8-byte store carries 4 bytes of data and a 4-byte flag, so half of every transfer is flag
C. It sends every message twice for reliability
D. It is limited to PCIe links

*Answer:* B. Each 8-byte store carries 4 bytes of data and a 4-byte flag, so half of every transfer is flag. LL pairs each 4-byte data word with a 4-byte flag in one 8-byte write. The receiver can then poll without a fence. The flags halve the payload rate. LL128 recovers most of the rate with one 8-byte flag per 128 bytes.

**Quiz:** What does one NCCL channel map to on the GPU?
A. One CUDA block running on its own SM, handling a slice of the buffer with its own ring or tree
B. One CUDA stream
C. One NVLink link
D. One process

*Answer:* A. One CUDA block running on its own SM, handling a slice of the buffer with its own ring or tree. The Demystifying NCCL analysis says that the kernel grid has one block per active channel. Each block processes a contiguous part of the buffer. More channels means more SMs that move data in parallel. But more channels also take more SMs away from compute.

## Lesson 12: Calling collectives: streams, groups and torch.distributed

An NCCL collective looks like this:

`ncclAllReduce(sendbuff, recvbuff, count, datatype, op, comm, stream)`

The last argument is a CUDA stream, and the stream is the key to the whole API. The docs say: "The NCCL call returns when the operation has been effectively enqueued to the given stream". The collective "is then executed asynchronously on the CUDA device". So a returned call means *queued*, not *done*.

Synchronize as with any GPU work, with `cudaStreamSynchronize` or CUDA events. The overview adds that each collective runs as a single kernel. That kernel does both the communication and the reduction arithmetic.

**Group calls.** `ncclGroupStart()` and `ncclGroupEnd()` bracket several NCCL calls that should start as one. The docs give three uses:

1. One thread that drives several GPUs must group its per-GPU calls. Without a group, the first call can block. That call waits for ranks whose calls the same thread has not issued yet.
2. Aggregation: several collectives in one group become "a single NCCL launch". The single launch cuts launch overhead.
3. Point-to-point: sends and receives that must progress together have to be in one group.

**Animation: Two ranks exchange buffers: why send/recv need a group**
1. Ungrouped: each rank enqueues ncclSend to the other first, then ncclRecv, on one stream. The sends start, and a send may need its peer to be receiving before it can finish.
2. But each rank's recv is queued behind its own send on the same stream. Each side waits for the other: a deadlock, with no error message.
3. Grouped: ncclGroupStart, send, recv, ncclGroupEnd. The docs say calls in a group progress independently and never block each other, so both transfers complete.

```
// All-to-all from point-to-point calls, as in the NCCL docs (not run here).
ncclGroupStart();
for (int r = 0; r < nranks; r++) {
  ncclSend(sendbuff[r], sendcount, sendtype, r, comm, stream);
  ncclRecv(recvbuff[r], recvcount, recvtype, r, comm, stream);
}
ncclGroupEnd();
```
*Every rank posts a send to every rank and a receive from every rank, inside one group. Calls to the same peer within a group run in order. Calls to different peers progress concurrently.*

**From PyTorch.** `torch.distributed` wraps NCCL as the `nccl` backend. Its docs recommend this backend for distributed training on CUDA GPUs ("the only backend that currently supports InfiniBand and GPUDirect"). `dist.all_reduce(tensor, op=ReduceOp.SUM)` works in place: the tensor is both the input and the output.

The sync rules mirror the NCCL rules. In the default mode, "In the case of CUDA operations, it is not guaranteed that the CUDA operation is completed" when the function returns. Work on the same stream will see the result. With `async_op=True`, you get a work handle. For NCCL, "calling wait() is the same as calling synchronize(): letting the current stream block on the completion of the NCCL work". The CPU does not wait, only the stream.

**Animation: An async all-reduce as seen by rank 2 of 4 (not run here)**
1. torchrun starts 4 processes and sets RANK, WORLD_SIZE, LOCAL_RANK and the store address. init_process_group reads them and creates the NCCL process group.
2. Each rank fills its gradient with rank + 1, so rank 2 holds 3s. Across ranks the buffers are all 1s, 2s, 3s and 4s.
3. all_reduce with async_op=True enqueues the NCCL kernel and returns a handle at once. g's contents are not final yet.
4. Independent work (here a matmul) is enqueued meanwhile. Whether it actually overlaps depends on free SMs; NCCL's channels occupy some.
5. work.wait() makes the current stream wait for the collective. The sum is 1 + 2 + 3 + 4 = 10 on every rank.
6. Dividing by the world size gives the average, 2.5. tolist() copies to the CPU, which waits for the stream, so the printed values are final.

> **tip:** Call `torch.cuda.set_device` before the first collective. The PyTorch docs warn that batched point-to-point calls with the NCCL backend can hang without that call. You can also pass `device_id` to `init_process_group`. Then the communicator forms immediately, not lazily on the first collective. The `device_id` argument also lets sub-groups use `ncclCommSplit`.

**Quiz:** You time an all-reduce with time.time() right before and after dist.all_reduce(t) on CUDA tensors. You get 0.05 ms for 1 GB. What happened?
A. NVLink really moves 1 GB in 0.05 ms
B. The call only enqueued the collective on a stream and returned; the transfer had not finished, so the timer measured launch overhead
C. NCCL skipped the all-reduce because the tensors were equal
D. The tensor was too large and NCCL silently truncated it

*Answer:* B. The call only enqueued the collective on a stream and returned; the transfer had not finished, so the timer measured launch overhead. NCCL calls return once the work is in the queue. Time GPU work with CUDA events, or synchronize the stream before you read the clock. 1 GB in 0.05 ms would be 20,000 GB/s.

**Quiz:** Rank 0 and rank 1 each call ncclSend to the other, then ncclRecv from the other. Both ranks use one stream and no group. What is the risk?
A. None: NCCL buffers every send
B. Data corruption from both sends writing at once
C. A deadlock: each send waits for its peer's receive, which is queued behind the peer's own send
D. NCCL reorders the calls automatically

*Answer:* C. A deadlock: each send waits for its peer's receive, which is queued behind the peer's own send. The docs say that calls that must progress concurrently have to be merged in one group to avoid deadlocks. When the send and the receive are in one group, both can progress independently.

## Lesson 13: Hiding communication behind the backward pass

The backward pass computes gradients from the last layer to the first. The last layer's gradient is ready long before the first layer's gradient. So the all-reduce for the last layer could start while the rest of the backward pass is still running. If the overlap works well, most communication disappears behind compute.

PyTorch's DistributedDataParallel (DDP) builds on this idea. Li et al.'s 2020 paper on DDP starts from a measurement. All-reducing 60M parameters takes much less total time in a few large calls than in many small ones. On two NVLink-connected GPUs, NCCL showed "no clear saturation signal" even at 20M parameters per call. That measurement is lesson 3's $\alpha$ at work: every call pays the fixed cost.

So DDP groups gradients into **buckets** (default 25 MB, `bucket_cap_mb`). DDP fills the buckets in the reverse order of `model.parameters()`. DDP launches an asynchronous all-reduce on each bucket as soon as all of the bucket's gradients are ready. The course *Distributed training: data, tensor and pipeline parallelism, ZeRO and FSDP* teaches how DDP does this (hooks, bucket order, `no_sync`).

Here we look only at the communication side. One giant bucket would wait for the whole backward pass, so "no communication can start before the computation is over". Also, every rank must launch the buckets in the same order. The reason is that a collective pairs whatever each rank passes in.

**Animation: Backward pass and gradient all-reduce, 1 bucket versus 4 (toy model)**
1. One bucket: the backward pass (12 ms) must finish before the single all-reduce (8 ms of bandwidth time plus 0.3 ms fixed cost) starts. The step's tail ends at 20.3 ms.
2. Four buckets: each 2.3 ms all-reduce starts as soon as its 3 ms of backward is done, and runs while the next bucket is computed. Only the last one sticks out: 14.3 ms.

More buckets is not always better. Each collective pays a fixed cost (launch plus latency). At some point, the per-bucket all-reduce takes longer than the per-bucket compute. Then communication becomes the critical path (the chain of steps that sets the total step time), and the fixed costs accumulate. The toy model below shows the effect with concrete numbers: 12 ms of backward compute, 8 ms of all-reduce bandwidth time and an assumed 0.3 ms fixed cost per collective.

```
# Toy model: backward takes C ms and produces gradients at a steady rate.
# Gradients are cut into k equal buckets; bucket i is ready at i*C/k.
# All-reducing every gradient costs W ms of bandwidth time, plus a0 ms
# fixed cost per collective. Collectives run one at a time on one stream.
C, W, a0 = 12.0, 8.0, 0.3

def step_time(k):
    done = 0.0
    for i in range(1, k + 1):
        ready = i * C / k
        done = max(done, ready) + W / k + a0
    return done

for k in (1, 2, 4, 8, 12, 16, 32):
    print(f"k={k:2d} buckets: backward+comm ends at {step_time(k):6.2f} ms")
print(f"no overlap at all: {C + W + a0:.2f} ms")
```
*Python 3. A toy model, not DDP's code. Buckets become ready at a steady rate, and their all-reduces run one at a time.*

```
k= 1 buckets: backward+comm ends at  20.30 ms
k= 2 buckets: backward+comm ends at  16.30 ms
k= 4 buckets: backward+comm ends at  14.30 ms
k= 8 buckets: backward+comm ends at  13.30 ms
k=12 buckets: backward+comm ends at  12.97 ms
k=16 buckets: backward+comm ends at  13.55 ms
k=32 buckets: backward+comm ends at  17.98 ms
no overlap at all: 20.30 ms
```
*Output of the run.*

**Animation: Step tail versus number of buckets (same toy model)**
1. With these numbers the best is about 13 buckets (12.92 ms; 12 buckets give 12.97 ms). Left of it the last bucket's all-reduce sticks out; right of it fixed costs per collective dominate.
2. Make the fixed cost tiny (0.05 ms) and many small buckets become cheap: the optimum moves right and the tail approaches the 12 ms of compute.
3. If communication takes longer than compute (W = 16 ms), no bucketing can hide it all: the tail can never fall below about W.

Overlap has two practical limits.

First, communication and compute share the GPU. NCCL's kernels occupy SMs (one block per channel), so overlapping kernels compete for those SMs. The course *CPU and GPU co-scheduling: streams, pinned memory and overlap* covers streams and priorities. That course also explains why a second kernel only runs where SMs are free.

Second, overlap needs independent work. The optimizer step needs every gradient, so the all-reduce of the last bucket is always exposed.

Sharded data parallelism (FSDP, ZeRO) extends this pattern to weights, with all-gathers before each layer and reduce-scatters after. The course *Distributed training: data, tensor and pipeline parallelism, ZeRO and FSDP* teaches how.

**Quiz:** A custom training loop builds buckets in the order that parameters are registered on each rank. One rank registers modules in a different order. What goes wrong?
A. Nothing; NCCL matches buckets by name
B. Ranks all-reduce different buckets against each other, so gradients are mixed up or the job hangs on mismatched sizes
C. Only that rank trains more slowly
D. The model trains correctly but uses more memory

*Answer:* B. Ranks all-reduce different buckets against each other, so gradients are mixed up or the job hangs on mismatched sizes. A collective pairs whatever each rank passes in, position by position. Li et al. stress that all processes must use the same bucketing order. With different orders, the ranks sum unrelated gradients, or the job hangs if the bucket sizes differ.

**Quiz:** In the toy model, why does going from 12 to 32 buckets make the step slower?
A. Smaller buckets use more GPU memory
B. NCCL cannot run more than 16 collectives per step
C. Each all-reduce pays a fixed cost, and once a bucket's all-reduce takes longer than its compute, the fixed costs add up on the critical path
D. The backward pass itself slows down with more buckets

*Answer:* C. Each all-reduce pays a fixed cost, and once a bucket's all-reduce takes longer than its compute, the fixed costs add up on the critical path. With 32 buckets, each all-reduce takes 8/32 + 0.3 = 0.55 ms per bucket. But each bucket has only 0.375 ms of compute. So communication becomes the bottleneck, and the step pays the 32 fixed costs (9.6 ms) in series.

## Lesson 14: Which collectives real models run, and what they cost

Every parallelism strategy maps to collectives. Here is a one-line map. Each line points to the course that owns the strategy:

- **Data parallelism**: all-reduce of gradients (lesson 13).
- **FSDP / ZeRO-3**: all-gather of weight shards before a layer runs, reduce-scatter of gradients after (*Distributed training: data, tensor and pipeline parallelism, ZeRO and FSDP*).
- **Tensor parallelism**: all-reduce of partial sums inside each layer, or reduce-scatter plus all-gather with sequence parallelism (*Megatron-Core performance*).
- **Expert parallelism (MoE)**: all-to-all to send tokens to their experts and back (*Fine-grained MoE, shared experts, aux-loss-free load balancing*).
- **Pipeline parallelism and ring-style context parallelism**: point-to-point send and receive between neighbours.

Their costs differ in who talks to whom. Picture a **traffic matrix**: row $i$, column $j$ holds the bytes that rank $i$ sends to rank $j$ in one collective. For an $n$-byte buffer on 4 ranks:

- Ring all-reduce: each rank sends $2 \times 3/4 \times n = 1.5n$, all to its right neighbour.
- Recursive doubling: $n$ to each of $\log_2 4 = 2$ partners.
- All-to-all: $n/4$ to each of the 3 other ranks, $0.75n$ in total, but to *everyone*.

**Animation: Bytes sent from rank (row) to rank (column), in units of n**
1. Ring all-reduce: 1.5n per rank, all to the next rank. Only 4 of the 12 possible pairs carry traffic, which suits a ring of neighbouring links.
2. Recursive doubling: n to the XOR 1 partner and n to the XOR 2 partner. Fewer steps, but more bytes, and partners at distance 2 may sit across a slower link.
3. All-to-all: n/4 to every other rank, 0.75n in total. Little data per pair, but every pair talks, so the traffic crosses whatever links separate the ranks.

The everyone-talks shape is what makes all-to-all hard at scale. On servers of 8 GPUs, a rank's partners on other servers get $(p-8)/p$ of its buffer. With 2 servers ($p = 16$), half the buffer crosses the network. With 8 servers ($p = 64$), 87.5% of the buffer crosses. The ring and the hierarchical schemes of lesson 9 can keep most traffic on NVLink, but all-to-all cannot. For this reason, the placement of expert-parallel groups matters so much.

There is also an implementation reason. The *Demystifying NCCL* paper notes that NCCL's primitives are tuned for one source and one destination (up to three in trees). The paper says the primitives are "less effective for patterns like all-to-all, which require handling N sources and N destinations".

To compare measurements, nccl-tests converts the speed of each collective into a **bus bandwidth**. The conversion uses a per-collective factor (lesson 15): $2(p-1)/p$ for all-reduce, $(p-1)/p$ for reduce-scatter, all-gather and all-to-all, and 1 for broadcast and reduce. The factors are the per-rank traffic counts from this lesson. So a healthy system shows a similar bus bandwidth for every collective on the same links. The exception is all-to-all, which usually reads lower.

> **key:** A collective's cost comes from its per-rank bytes and its communication pattern. Ring all-reduce and all-gather keep traffic between neighbours. All-to-all sends a slice to every rank, so at scale most of the all-to-all traffic crosses the slowest links.

**Quiz:** FSDP all-gathers each layer's weights in the forward pass, again in the backward pass, and reduce-scatters the gradients. Plain data parallelism runs one gradient all-reduce. For weights and gradients of the same size, roughly how many bytes per GPU does FSDP move in comparison?
A. The same
B. About 1.5 times as much
C. About 3 times as much
D. About half as much

*Answer:* B. About 1.5 times as much. Each all-gather or reduce-scatter sends (p-1)/p of the data per GPU. So three of them send 3(p-1)/p, against 2(p-1)/p for one all-reduce: a ratio of 1.5. The distributed training course covers the memory that FSDP saves in exchange.

**Quiz:** An MoE model runs expert-parallel all-to-all over 64 GPUs on 8 servers of 8. Roughly what fraction of each GPU's all-to-all buffer crosses the network?
A. 1/8
B. Half
C. 7/8
D. None, NCCL routes all-to-all over NVLink

*Answer:* C. 7/8. Each rank sends equal slices to all 64 ranks. 56 of those ranks are on other servers, so 56/64 = 87.5% of the buffer leaves the server. That is why all-to-all scales worse than ring-based collectives.

## Lesson 15: Measuring, tuning and debugging NCCL

Measure the collectives alone before you tune anything. NVIDIA's **nccl-tests** sweeps message sizes and reports time and bandwidth. Its README gives this example for one node with 8 GPUs:

`./build/all_reduce_perf -b 8 -e 128M -f 2 -g 8`

- `-b` and `-e` set the smallest and largest message.
- `-f 2` doubles the size each step.
- `-g 8` uses 8 GPUs per thread.

With MPI, `mpirun -np 64 -N 8 ./build/all_reduce_perf -b 8 -e 8G -f 2 -g 1` runs one process per GPU over 8 nodes.

nccl-tests prints two bandwidths. **Algorithm bandwidth** is the buffer size over the time, $S/t$. **Bus bandwidth** multiplies the algorithm bandwidth by the collective's factor, $2(p-1)/p$ for all-reduce. The nccl-tests documentation derives this factor exactly as lesson 5 did: each element needs $2(p-1)$ transfers spread over $p$ links.

The point of bus bandwidth is that it "should reflect the speed of the hardware bottleneck" (NVLink, PCI, the network) whatever the rank count. So you can compare bus bandwidth straight against the link's speed.

With NVLink SHARP, the switch does part of the work, so all-reduce bus bandwidth can read above the link speed. Set `NCCL_NVLS_ENABLE` to 0 for the ring baseline. The code below converts model times for an 8-GPU, 450 GB/s system.

```
# nccl-tests reports time t for a collective on S bytes, then
#   algbw = S / t        busbw = algbw * factor(n)
factor = {
    "all_reduce":     lambda n: 2 * (n - 1) / n,
    "reduce_scatter": lambda n: (n - 1) / n,
    "all_gather":     lambda n: (n - 1) / n,
    "alltoall":       lambda n: (n - 1) / n,
    "broadcast":      lambda n: 1.0,
}
# Times from the ring model (not a measurement): 8 GPUs, 450 GB/s, 2 us per step.
n, B, a = 8, 450e9, 2e-6
def model_t(S): return 2 * (n - 1) * a + 2 * (n - 1) / n * S / B

for S in (1 << 20, 64 << 20, 1 << 30):
    t = model_t(S)
    algbw = S / t / 1e9
    busbw = algbw * factor["all_reduce"](n)
    print(f"S={S / 2**20:6.0f} MiB  t={t * 1e6:8.1f} us  algbw={algbw:6.1f} GB/s  busbw={busbw:6.1f} GB/s")
```
*Python 3. Times come from the lesson 4 ring model with assumed parameters, not from a real run.*

```
S=     1 MiB  t=    32.1 us  algbw=  32.7 GB/s  busbw=  57.2 GB/s
S=    64 MiB  t=   289.0 us  algbw= 232.2 GB/s  busbw= 406.4 GB/s
S=  1024 MiB  t=  4203.7 us  algbw= 255.4 GB/s  busbw= 447.0 GB/s
```
*Output of the run.*

**Predict:** In that output, bus bandwidth climbs from 57 GB/s at 1 MiB to 447 GB/s at 1 GiB. Suppose a real H100 server plateaued at 150 GB/s bus bandwidth for large all-reduces. What would you suspect first?

*Answer:* **A transport or topology problem, not the algorithm.** Large all-reduces should approach the per-direction NVLink speed (about 450 GB/s) minus overheads. A plateau near PCIe speeds suggests that traffic is not using NVLink. For example, P2P may be disabled (`NCCL_P2P_DISABLE`, `NCCL_P2P_LEVEL`), or data may be staged through host memory (SHM). Run with `NCCL_DEBUG=INFO` and read which transport each connection chose. The low numbers at 1 MiB are normal: the per-step latency dominates.

**Logs.** `NCCL_DEBUG=INFO` prints debug information, including the detected topology and the rings, trees and transports that NCCL chose. `WARN` prints only errors, and `TRACE` prints replayable traces of every call. `NCCL_DEBUG_SUBSYS` filters by subsystem. The default is INIT, BOOTSTRAP and ENV; others include GRAPH for topology search, TUNING, NET and COLL. `NCCL_TOPO_DUMP_FILE` writes the detected topology to a file.

**Hangs.** The most common multi-GPU failure is not a crash but a hang. Lesson 2's rule is the usual cause. The ranks issued different collectives, in a different order, or with different sizes. NCCL treats that case as undefined behaviour.

**Animation: How a mismatched collective becomes a crash 10 minutes later**
1. Rank 0 takes one code path and all-reduces gradient A; rank 1, after a data-dependent branch, all-reduces gradient B, a different size. Both calls return at once: they are only enqueued.
2. On the GPUs, each kernel waits for data its peer will never send in the expected shape. The CPU code keeps running until something reads a result, then stalls.
3. After the process group's timeout (default 10 minutes for NCCL), the collectives are aborted and the process crashes, because CUDA work after a failed NCCL operation may read corrupted data.

Tools for finding the culprit:

- `init_process_group(timeout=...)` sets that watchdog timeout. With `TORCH_NCCL_BLOCKING_WAIT` set, the process instead blocks and waits for the timeout.
- `TORCH_DISTRIBUTED_DEBUG` (with `TORCH_CPP_LOG_LEVEL=INFO`) adds logging and collective synchronization checks that ranks are in step. `DETAIL` is the most verbose level and can slow the job.
- PyTorch's **Flight Recorder** keeps a ring buffer of recent collectives on each rank, with metadata and timing. Its debug server can collect these records from every rank at once. So you can see which rank issued which call last.
- In NCCL itself, `ncclCommAbort` cancels a stuck communicator so that you can create it again. NCCL 2.27 added `ncclCommShrink` to drop failed GPUs from a communicator. `ncclCommGrow` now adds new ranks to a running communicator.

> **tip:** Use this short checklist when collectives are slow:
> 
> 1. Run nccl-tests on the same nodes. Compare bus bandwidth with the per-direction link speed.
> 2. Read `NCCL_DEBUG=INFO` for the transport and NIC that each connection uses.
> 3. Check that ring or group members sit inside one NVLink domain where you expect.
> 4. Profile whether NCCL kernels overlap compute or sit on the critical path.
> 
> Change `NCCL_ALGO` or `NCCL_PROTO` only to test a hypothesis.

**Quiz:** nccl-tests shows an all-gather on 8 GPUs taking t = 1 ms for S = 400 MB total. What bus bandwidth does it report?
A. 400 GB/s
B. 700 GB/s
C. 350 GB/s
D. 50 GB/s

*Answer:* C. 350 GB/s. algbw = S / t = 400 GB/s. For all-gather the factor is (p-1)/p = 7/8, so busbw = 350 GB/s. Each rank received 7/8 of the total from its peers.

**Quiz:** A 64-GPU job hangs at step 1,200 with no error, then crashes 10 minutes later. Which cause fits best?
A. One rank took a data-dependent branch and issued a different collective (or size) than the others
B. The model's loss became NaN
C. NVLink bandwidth dropped by half
D. NCCL ran out of channels

*Answer:* A. One rank took a data-dependent branch and issued a different collective (or size) than the others. A collective only completes when every rank calls the matching operation. Suppose one rank takes a different code path. The other ranks then wait inside a kernel until the watchdog timeout aborts them (10 minutes by default for NCCL in PyTorch). Flight Recorder dumps show which rank diverged.

## Sources

- [NCCL User Guide: Overview](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/overview.html)
- [NCCL User Guide: Collective operations](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/collectives.html)
- [NCCL User Guide: Creating a communicator](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/communicators.html)
- [NCCL User Guide: Group calls](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/groups.html)
- [NCCL User Guide: Point-to-point communication](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/p2p.html)
- [NCCL User Guide: CUDA stream semantics](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/streams.html)
- [NCCL User Guide: Environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)
- [nccl-tests: Performance reported (algbw and busbw)](https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md)
- [nccl-tests README](https://github.com/NVIDIA/nccl-tests)
- [NCCL source: src/graph/trees.cc (double binary tree)](https://github.com/NVIDIA/nccl/blob/master/src/graph/trees.cc)
- [Hu et al. (2025): Demystifying NCCL, an in-depth analysis of GPU communication protocols and algorithms](https://arxiv.org/abs/2507.04786)
- [Jeaugey (2019): Massively scale your deep learning training with NCCL 2.4](https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4/)
- [Jeaugey (2025): PAT, a new algorithm for all-gather and reduce-scatter at scale](https://arxiv.org/abs/2506.20252)
- [Thakur, Rabenseifner and Gropp (2005): Optimization of collective communication operations in MPICH](https://www.cs.umd.edu/class/fall2019/cmsc714/readings/Thakur-MPICH.pdf)
- [Patarasuk and Yuan (2009): Bandwidth optimal all-reduce algorithms for clusters of workstations](https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf)
- [Gibiansky (2017): Bringing HPC techniques to deep learning](https://andrew.gibiansky.com/blog/machine-learning/baidu-allreduce/)
- [Sergeev and Del Balso (2018): Horovod](https://arxiv.org/abs/1802.05799)
- [Li et al. (2020): PyTorch Distributed, experiences on accelerating data parallel training](https://arxiv.org/abs/2006.15704)
- [PyTorch docs: torch.distributed](https://docs.pytorch.org/docs/stable/distributed.html)
- [NVIDIA Hopper architecture in depth (NVLink 4, NVSwitch, SHARP)](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
- [NVIDIA NVLink and NVLink Switch](https://www.nvidia.com/en-us/data-center/nvlink/)
- [NVIDIA DGX H100 User Guide: introduction](https://docs.nvidia.com/dgx/dgxh100-user-guide/introduction-to-dgxh100.html)
- [PTX ISA: multimem.ld_reduce, multimem.st, multimem.red](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html)
- [NVIDIA (2025): Enabling fast inference and resilient training with NCCL 2.27](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27)
