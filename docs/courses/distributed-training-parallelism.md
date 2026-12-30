# Distributed training: data, tensor, pipeline parallelism, ZeRO, FSDP

Why large models need many GPUs, and how training is split: data parallelism and DDP buckets, ZeRO stages and FSDP, checkpointing, offload, tensor and pipeline parallelism, and 3D/4D layouts.

LLMs and training · Advanced · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/distributed-training-parallelism

Why it matters: Large models only train when memory and compute are split across many GPUs.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md), [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md)

## What you will learn

- Compute the model-state memory of mixed precision Adam training and explain where activations and buffers add to it
- Explain why averaging gradients across GPUs equals large-batch training, and how DDP buckets overlap the all-reduce
- Estimate all-reduce, reduce-scatter and all-gather cost with the alpha-beta model
- Compute per-GPU memory and traffic for ZeRO stages 1, 2 and 3, FSDP and hybrid sharding
- Choose an activation checkpoint spacing from the c A_in + (l / c) A_int trade-off
- Explain how tensor and pipeline parallelism split a model, and compute the pipeline bubble
- Plan a TP x PP x DP layout that maps each kind of traffic to the right links

## Lesson 1: Why one GPU cannot train a large model: memory and time

Start with a puzzle from the ZeRO paper (Rajbhandari et al., 2020). GPT-2 with 1.5 billion parameters needs only **3 GB** to hold its weights in 16-bit floats, yet it could not be trained on a single GPU with 32 GB of memory. Where did the other 29 GB go?

This course answers that question and then shows every standard way to split training across many GPUs: data parallelism, ZeRO and FSDP sharding, activation checkpointing, offloading, tensor parallelism, pipeline parallelism, and how real runs combine them.

Recall the byte count from the mixed precision lesson of *Training deep nets in practice: init, optimizers, schedules, debugging*. Mixed precision training with Adam keeps, for every parameter:

- a 16-bit copy of the weight (2 bytes) and its 16-bit gradient (2 bytes),
- an fp32 *master* copy of the weight (4 bytes), which the optimizer updates,
- Adam's two running averages $m$ and $v$ in fp32 (4 + 4 bytes).

The ZeRO paper calls these the **model states** and writes the total as $2\Psi + 2\Psi + K\Psi = 16\Psi$ bytes for $\Psi$ parameters, with $K = 12$ for the optimizer part. For GPT-2 1.5B that is 24 GB before a single activation is stored.

**Animation: Model states per parameter group, in GB (16 bytes per parameter)**
1. A 7B-parameter model: 14 GB of 16-bit weights becomes 112 GB of model states. The fp32 optimizer side (master copy, m, v) is 84 GB of it.
2. A 70B model: 1,120 GB in total, 14 times the 80 GB of one H100. No single GPU can even hold the state, let alone the activations.

Model states are not the whole bill. The ZeRO paper groups the rest as **residual states**:

- **Activations**: tensors saved in the forward pass for the backward pass. GPT-2 1.5B with 1K-token sequences and a batch of 32 needs about **60 GB** of them; *activation checkpointing* (lesson 9) cuts that to about 8 GB.
- **Temporary buffers**, such as the flattened buffer a gradient all-reduce works on.
- **Fragmentation**: the paper observed out-of-memory errors with over 30% of memory still free, because no free block was large enough.

Megatron's documentation counts 18 bytes per parameter instead of 16 because it keeps gradients in fp32; *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* uses that variant. The argument is the same.

The second wall is **time**. Kaplan et al. (2020) estimate training compute as about **6 FLOPs per parameter per token**: 2 for the forward pass (one multiply and one add per weight) and about 4 for the backward pass, which computes gradients for both the inputs and the weights.

Llama 3 405B was trained on 15.6T tokens: $6 \times 405 \times 10^9 \times 15.6 \times 10^{12} = 3.79 \times 10^{25}$ FLOPs, matching the $3.8 \times 10^{25}$ the Llama 3 paper reports. An H100 SXM peaks at 989 TFLOP/s of dense BF16 math (NVIDIA's 1,979 figure assumes sparsity). Real training reaches a fraction of peak, the **model FLOPs utilization (MFU)**; Llama 3 reports 38 to 43%.

$$
T_{\text{train}} \approx \frac{6\,P\,D}{n \cdot F_{\text{peak}} \cdot \text{MFU}}
$$
*P parameters, D training tokens, n GPUs each with peak F. A simplified model: it ignores restarts, evaluation and changes in GPU count during the run.*

**Animation: Days to train vs number of GPUs (H100 dense BF16 peak)**
1. Llama 3 405B on 15.6T tokens at 40% MFU: one GPU would need about 1.1 million days (3,000 years). The curve falls as 1/n.
2. At 16,384 GPUs and 41% MFU (a Llama 3 configuration) the same formula gives about 66 days. Only parallelism makes the run finish.
3. A 7B model on 2T tokens at 40% MFU: about 2,460 days on one GPU, under 10 days on 256. Smaller models also need many GPUs to finish quickly.

So we split the work. There are only a few things to split, and each technique in this course splits one of them:

- **The batch**: every GPU runs the whole model on different examples (*data parallelism*, lessons 2 to 4).
- **The model states**: each GPU stores only a slice of the weights, gradients and optimizer state (*ZeRO and FSDP*, lessons 5 to 8), or moves them to CPU memory (*offloading*, lesson 10).
- **The activations**: recompute instead of store (lesson 9).
- **The computation of one layer** across GPUs (*tensor parallelism*, lesson 11) or **the layers** across GPUs (*pipeline parallelism*, lesson 12).

Lessons 13 and 14 combine them and plan a real run.

**Animation: What each technique splits**
1. One training step needs model states, activations and compute. Each technique attacks one of these.
2. Data parallelism and ZeRO/FSDP split along the batch: every GPU runs the full model on its own examples; FSDP also slices the stored state.
3. Checkpointing and offload trade compute or PCIe traffic for activation and state memory on one GPU.
4. Tensor and pipeline parallelism split the model itself: matrices inside a layer, or whole layers, live on different GPUs.

> **key:** Two walls force distributed training: **memory** (16 bytes per parameter of model state plus activations must fit) and **time** (about $6PD$ FLOPs must finish in weeks). Every technique in this course moves one of those walls, and each one pays for it with communication or extra compute.

**Quiz:** A 13B-parameter model is trained with mixed precision Adam. Ignoring activations, how much memory do its model states need?
A. 208 GB: 16 bytes per parameter
B. 26 GB: two bytes per parameter for the 16-bit weights
C. 52 GB: weights plus gradients in 16 bits
D. 104 GB: 8 bytes per parameter

*Answer:* A. 208 GB: 16 bytes per parameter. Weights (2) + gradients (2) + fp32 master (4) + Adam m (4) + Adam v (4) = 16 bytes, so 13B x 16 = 208 GB. Counting only the weights is the GPT-2 puzzle: 3 GB of weights, 24 GB of model states.

**Quiz:** Training compute is about 6PD FLOPs. A team doubles the number of GPUs but MFU falls from 40% to 30% because communication is now exposed. How does the training time change?
A. It halves
B. It stays the same
C. It falls to about two thirds of the original
D. It rises

*Answer:* C. It falls to about two thirds of the original. Time scales as 1/(n x MFU). The product goes from 0.4n to 0.3 x 2n = 0.6n, 1.5 times larger, so time is 1/1.5 = 0.67 of the original. Scaling out only pays as far as utilization holds up, which is why later lessons care about hiding communication.

## Lesson 2: Data parallelism: same model, different data, averaged gradients

A tiny example first. One weight $w = 1$, loss $\tfrac12 (w x)^2$ per example, and four examples $x = 1, 2, 3, 4$. The gradient for one example is $w x^2$: 1, 4, 9 and 16. Averaged over the batch: **7.5**.

Now give examples 1 and 2 to worker 0 and examples 3 and 4 to worker 1. Worker 0's mean gradient is $(1 + 4)/2 = 2.5$, worker 1's is $(9 + 16)/2 = 12.5$. Average the two: $(2.5 + 12.5)/2 = 7.5$. Exactly the full-batch gradient.

$$
g = \frac{1}{B}\sum_{i=1}^{B} \nabla \ell_i = \frac{1}{N}\sum_{r=1}^{N} \underbrace{\frac{N}{B}\sum_{i \in \text{shard } r} \nabla \ell_i}_{\text{worker } r\text{'s mean gradient}}
$$
*With equal shards of B/N examples, the average of the N workers' mean gradients is the mean gradient of the whole batch.*

That identity is all of **data parallelism (DP)**. Each of $N$ GPUs holds a full copy of the model and processes a different slice of the batch. After the backward pass, the GPUs average their gradients, and every GPU applies the same optimizer step to the same weights with the same averaged gradient. The copies therefore stay identical, step after step.

Two conditions make it exact, and the PyTorch DDP paper (Li et al., 2020) states them directly: all processes must **start from the same model state** and **consume the same gradients** every iteration. The **global batch** is the per-GPU batch times $N$ (times the number of accumulation steps, if you accumulate).

**Animation: Four GPUs average their gradients (the all-reduce)**
1. After backward, each GPU holds a different gradient for the same 4 parameters, because each saw different examples.
2. An all-reduce sums elementwise across GPUs, and dividing by 4 gives the mean: (1 + 5 + 9 + 13) / 4 = 7 for the first parameter. Every GPU receives the same result.
3. Same weights plus same gradient plus same optimizer means the same update, so the four model copies never drift apart.

Each GPU must also see **different** examples. PyTorch's `DistributedSampler` gives each rank (the integer id of a process in the job, 0 to $N-1$) its own slice of the dataset. Its docs say two things worth knowing. With `drop_last=False` (the default) it **adds repeated indices** so the data divides evenly across ranks. And you must call `sampler.set_epoch(epoch)` at the start of every epoch; otherwise "the same ordering will be always used".

The figure shows its real output for 10 examples on 4 ranks with `seed=0`.

**Animation: DistributedSampler: 10 examples on 4 ranks (real output)**
1. Epoch 0: 12 slots for 10 examples, so examples 4 and 1 appear twice (padding to make 10 divisible by 4). Each rank still gets a disjoint set of slots.
2. Epoch 1 after set_epoch(1): a fresh shuffle. Without set_epoch every epoch would repeat the epoch 0 order.

Here is the identity checked with PyTorch's `DistributedDataParallel` (DDP) on two CPU processes, using the `gloo` communication backend (a CPU library; GPUs use NCCL, the NVIDIA Collective Communications Library). Each rank computes the loss on 4 of 8 examples; a separate single-process model computes the loss on all 8. Launch it with `torchrun --nproc_per_node=2 ddp_equiv.py`; `torchrun` starts one process per rank and tells each its rank and world size (the number of processes).

```
import torch, torch.distributed as dist, torch.nn as nn
from torch.nn.parallel import DistributedDataParallel as DDP
dist.init_process_group("gloo")
rank = dist.get_rank()
torch.manual_seed(0)
model = nn.Sequential(nn.Linear(4, 8), nn.ReLU(), nn.Linear(8, 1))
ref = nn.Sequential(nn.Linear(4, 8), nn.ReLU(), nn.Linear(8, 1))
ref.load_state_dict(model.state_dict())
x = torch.randn(8, 4); y = torch.randn(8, 1)      # same global batch everywhere
ddp = DDP(model)
shard = slice(rank * 4, rank * 4 + 4)              # each rank: 4 of 8 examples
loss = ((ddp(x[shard]) - y[shard]) ** 2).mean()
loss.backward()                                    # DDP all-reduces the grads
((ref(x) - y) ** 2).mean().backward()              # one process, whole batch
g_ddp = torch.cat([p.grad.flatten() for p in ddp.parameters()])
g_ref = torch.cat([p.grad.flatten() for p in ref.parameters()])
print(f"rank {rank}: local loss {loss.item():.4f}  "
      f"max |grad diff| {(g_ddp - g_ref).abs().max().item():.2e}")
```
*Real output: rank 0: local loss 0.6013, max |grad diff| 2.98e-08; rank 1: local loss 0.8905, max |grad diff| 2.98e-08. Different local losses, identical gradients up to fp32 rounding.*

> **warn:** DDP **averages** gradients across ranks. That matches one GPU only if your loss is a **mean** over examples. If each rank **sums** its loss, the DDP docs warn the gradient is $N$ times smaller than one GPU summing over the whole batch. In the tiny example the summed worker gradients are 5 and 25; DDP's average gives 15, while one worker summing all four examples gets 30.

> **warn:** Layers that look across examples break the "same as one GPU" story. **BatchNorm** computes its statistics over each GPU's local batch only. PyTorch offers `torch.nn.SyncBatchNorm` to compute them across ranks, at the cost of extra communication in every forward pass.

**Quiz:** 8 GPUs each run micro-batches of 4 sequences and accumulate gradients over 2 micro-batches before every optimizer step. What is the global batch size?
A. 4 sequences
B. 64 sequences
C. 8 sequences
D. 32 sequences

*Answer:* B. 64 sequences. Global batch = per-GPU micro-batch x accumulation steps x number of GPUs = 4 x 2 x 8 = 64 sequences. Changing any factor changes the effective batch, and with it the learning rate you may need.

**Quiz:** A run uses DistributedSampler with shuffle=True but never calls set_epoch. What happens?
A. Each rank sees the whole dataset every epoch
B. The ranks receive overlapping examples
C. Training hangs at the end of the first epoch
D. Every epoch visits the examples in the same order

*Answer:* D. Every epoch visits the examples in the same order. The shuffle is seeded by seed plus epoch. Without set_epoch the epoch stays 0, so the same permutation is reused every epoch. The ranks still get disjoint slices; only the reshuffle between epochs is lost.

## Lesson 3: All-reduce, reduce-scatter and all-gather, and what they cost

Distributed training talks in **collectives**: operations that every rank in a *process group* (a set of ranks that communicate together) calls at the same time. Four of them carry almost all the traffic in this course:

- **all-reduce**: every rank contributes a tensor and every rank receives the elementwise sum (DDP then divides by $N$).
- **reduce-scatter**: like all-reduce, but rank $r$ receives only the $r$-th piece of the sum.
- **all-gather**: every rank contributes one piece and every rank receives all pieces, concatenated.
- **broadcast**: one rank's tensor is copied to all others (DDP uses it at start-up so every replica begins with rank 0's weights).

The algorithms behind them (rings, trees, and the topology of NVLink, NVIDIA's direct GPU-to-GPU links inside a server) belong to *Multi-GPU communication: NCCL, all-reduce and NVLink*. Here we need only what they compute and roughly what they cost.

**Animation: All-reduce = reduce-scatter, then all-gather (4 ranks)**
1. Each rank holds 4 values, one per chunk. We want every rank to end with the elementwise sum.
2. Reduce-scatter: rank r ends with the full sum of chunk r only (1 + 5 + 9 + 13 = 28 on rank 0). Grey cells are no longer needed.
3. All-gather: each rank shares its finished chunk, so all ranks hold [28, 32, 36, 40]. Reduce-scatter plus all-gather is an all-reduce.

The ZeRO paper describes exactly this decomposition: state-of-the-art all-reduce is a reduce-scatter followed by an all-gather, each moving about $\Psi$ elements per rank for a $\Psi$-element tensor, so an all-reduce moves about $2\Psi$. Precisely, in a ring each half takes $N-1$ steps and each step sends $1/N$ of the tensor, so each rank sends $2(N-1)/N$ times the tensor size. NVIDIA's `nccl-tests` documentation uses the same factor, $2(n-1)/n$, to convert measured all-reduce speed into "bus bandwidth"; reduce-scatter and all-gather use $(n-1)/n$.

A simple cost model, often called the alpha-beta model, adds a fixed latency $\alpha$ per step to the bandwidth term:

$$
T_{\text{all-reduce}}(N, S) \approx 2(N-1)\,\alpha \;+\; \frac{2(N-1)}{N}\cdot\frac{S}{B}
$$
*S bytes per rank, per-rank link bandwidth B, per-step latency alpha. Simplified: real libraries switch algorithms (for example trees) and overlap steps.*

Read the two terms separately. The **bandwidth term** barely depends on $N$: $2(N-1)/N$ is 1.5 at $N = 4$ and approaches 2, so a large tensor costs about $2S/B$ no matter how many GPUs join. The **latency term** grows linearly in $N$, so small tensors get slower as the job grows. The TorchTitan paper (Liang et al., 2024) names this as the limit of plain FSDP at scale: "collective latency increases linearly with the world size".

Numbers, with an illustrative $\alpha = 10\,\mu s$ and $B = 50$ GB/s (a 400 Gb/s link, the per-GPU network speed in the Llama 3 clusters). The 3 GB of 16-bit gradients of a 1.5B model: 0.105 s on 8 GPUs, 0.130 s on 512. A 1 MB tensor: 0.18 ms on 8 GPUs but 10.3 ms on 512, almost all latency.

**Animation: Ring all-reduce time vs number of GPUs (alpha-beta model)**
1. A 3 GB gradient: the time is nearly flat in N. Bandwidth dominates, and the factor 2(N - 1)/N saturates at 2.
2. A 1 MB tensor: latency 2(N - 1) alpha dominates and the time grows linearly with N. This is why libraries bucket small gradients together.
3. The same 3 GB over 400 GB/s of NVLink-class bandwidth: about 8 times faster on 8 GPUs, which is why the most talkative parallelism stays inside one server.

Is 0.105 s a lot? Compare it with the compute it must accompany. With 16K tokens per GPU per step, the 1.5B model needs $6 \times 1.5 \times 10^9 \times 16{,}384 = 1.47 \times 10^{14}$ FLOPs per GPU, about **0.37 s** at an achieved 400 TFLOP/s. If the all-reduce waits until the backward pass ends, the step takes about 0.47 s and the GPUs idle 22% of the time. If it runs *during* the backward pass it can hide almost entirely. Hiding it is the job of DDP's buckets, the next lesson.

> **key:** Per GPU, an all-reduce sends about **2 x the tensor size**, almost independent of $N$; reduce-scatter and all-gather each send about **1 x**. Latency adds roughly $2(N-1)\alpha$, so big messages scale well and small ones do not.

**Quiz:** A 3 GB gradient all-reduce runs on 64 GPUs. The team moves to 128 GPUs on the same network. By the alpha-beta model, what happens to the all-reduce time?
A. It doubles, because twice as many GPUs must be reached
B. It halves, because each GPU sends a smaller piece
C. It rises only slightly: the bandwidth term goes from 1.97 to 1.98 times S/B and the latency term adds 128 more alpha steps
D. It stays exactly the same

*Answer:* C. It rises only slightly: the bandwidth term goes from 1.97 to 1.98 times S/B and the latency term adds 128 more alpha steps. Each rank sends 2(N - 1)/N x S: 1.969 S at N = 64, 1.984 S at N = 128. The latency term grows from 126 to 254 alpha steps, 1.3 ms more at 10 us. For a 3 GB tensor (about 0.12 s) that is a small increase.

**Quiz:** Which collective leaves each rank holding only its own piece of the elementwise sum?
A. Reduce-scatter
B. Broadcast
C. All-gather
D. All-reduce

*Answer:* A. Reduce-scatter. Reduce-scatter sums across ranks and scatters the result, so rank r keeps chunk r of the sum. ZeRO and FSDP are built on it: a rank that only updates its slice of the parameters only needs that slice of the gradient.

## Lesson 4: Inside PyTorch DDP: gradient buckets, overlap and no_sync

Two naive designs for averaging gradients both fail. **One all-reduce at the end** of the backward pass leaves the network idle while the GPU computes, then the GPU idle while the network works. **One all-reduce per parameter** starts early but sends many tiny messages, and lesson 3 showed tiny messages are latency-bound. The DDP paper measured it: all-reducing 60M parameters took far less total time when sent in larger tensors; on CPUs Gloo peaked at about 500K parameters per tensor, and NCCL over NVLink was still improving at 20M.

DDP's answer sits between the two: group gradients into **buckets** and all-reduce each bucket as soon as all of its gradients exist.

What `DistributedDataParallel(model)` does, from the DDP paper and the PyTorch source:

1. **At construction**, it broadcasts parameters and buffers from rank 0 (the `init_sync` step), so all replicas start identical.
2. It assigns parameters to buckets in **reverse order of `model.parameters()`**, because the backward pass produces gradients roughly from the last layer to the first. After the first iteration, DDP rebuilds the buckets in the order the gradients actually arrived. The default cap is **25 MiB** per bucket (`bucket_cap_mb`); with default settings the source makes the first bucket only 1 MiB, so the first all-reduce can start sooner.
3. It registers an **autograd hook** on each parameter. When a gradient is ready, the hook marks it; when every gradient in a bucket is marked, DDP launches an asynchronous all-reduce on that bucket.
4. At the end of backward it waits for all buckets and writes the averaged gradients into each `.grad`.

So communication for the last layers overlaps with backward computation of the earlier layers.

**Animation: Backward with and without bucket overlap (simplified, 4 buckets)**
1. No overlap: backward runs 8 time units, then the four bucket all-reduces run 6 more. The step ends at 14.
2. Overlap: each bucket's all-reduce starts the moment its last gradient is ready. Only the final bucket's 1.5 units remain exposed; the step ends at 9.5.

**Why the order must match.** NCCL matches collectives by the order in which ranks call them. The DDP paper shows the failure: if rank 0 finishes gradients in one order and rank 1 in another, and each launched buckets as they became ready, they would sum *different* buckets together. DDP therefore fixes one bucket order for all ranks and launches bucket $k$ only after buckets before it.

**Why unused parameters break training.** If some parameter gets no gradient (a branch the forward pass skipped), its hook never fires and its bucket never becomes ready. If every rank skipped it, DDP raises an error at the start of the next iteration that points to `find_unused_parameters`; if only some ranks skipped it, those ranks fail at their next forward while the others hang in that bucket's all-reduce until a timeout. `find_unused_parameters=True` makes DDP traverse the autograd graph after each forward and mark parameters outside it as ready, at the cost of that traversal every iteration.

**Gradient accumulation.** The prerequisite course showed accumulation: several backward passes add into `.grad` before one optimizer step. Under DDP every backward would all-reduce, wasting bandwidth on partial sums. The `no_sync()` context manager disables the hooks; gradients accumulate locally, and the first backward outside the context all-reduces the accumulated total. The docs warn that the **forward pass must also be inside** the context.

The trace below is the pattern we ran on two CPU ranks, with a communication hook counting bucket all-reduces (the tiny model has one bucket).

**Animation: no_sync: one all-reduce per optimizer step, not per micro-batch**
1. Micro-batch 1 of 4: not the last, so we enter no_sync. Forward and backward run; gradients accumulate locally, no communication.
2. Micro-batches 2 and 3 do the same. Each adds its loss / accum gradient into .grad.
3. Micro-batch 4 runs outside no_sync, so DDP's hooks fire and the accumulated gradient is all-reduced once. Then one optimizer step.
4. Real output after 8 micro-batches (2 optimizer steps): 2 bucket all-reduces, instead of 8 without no_sync.

> **tip:** Two more knobs from the DDP docs. `gradient_as_bucket_view=True` makes each `.grad` a view into the communication bucket, saving memory equal to the total gradient size and a copy. `bucket_cap_mb` sets the bucket size; the DDP paper found the best value for both ResNet50 and BERT "somewhere in the middle" and advises measuring.

**Quiz:** A model has an auxiliary head that only runs on every tenth step. Under DDP with default settings, training stops with an error right after the first step that skips the head. Why?
A. The auxiliary head's weights drift apart between ranks
B. NCCL cannot all-reduce tensors that contain zeros
C. The optimizer refuses to step parameters with no gradient
D. The skipped head's parameters get no gradients, so their bucket never becomes ready

*Answer:* D. The skipped head's parameters get no gradients, so their bucket never becomes ready. DDP launches a bucket only when every gradient in it is ready. A parameter with no gradient never fires its hook; PyTorch reports it at the next forward pass, and TORCH_DISTRIBUTED_DEBUG=DETAIL names the parameters. find_unused_parameters=True marks such parameters ready after each forward pass.

**Quiz:** Why does a bucket size of 0 (one all-reduce per gradient) and a single huge bucket both tend to be slower than about 25 MiB?
A. Tiny buckets use more GPU memory; huge buckets use less bandwidth
B. Tiny buckets pay per-message latency many times; one huge bucket cannot start until backward ends, so nothing overlaps
C. NCCL rejects messages smaller than 1 MiB
D. Huge buckets change the gradient values

*Answer:* B. Tiny buckets pay per-message latency many times; one huge bucket cannot start until backward ends, so nothing overlaps. The trade-off from the DDP paper: larger buckets amortize the fixed cost per collective, but each bucket waits for more gradients before it can start, which shrinks the overlap with backward.

## Lesson 5: ZeRO stage 1: shard the optimizer state across data-parallel ranks

Data parallelism keeps a full copy of everything on every GPU. With 64 GPUs training a 7.5B model, each holds the same 120 GB of model states, 64 identical copies. The ZeRO paper (the name stands for *Zero Redundancy Optimizer*) starts from this waste and one observation: the optimizer state is touched only during the optimizer step, and Adam updates every parameter **independently**. Nothing forces every GPU to update every parameter.

So split the parameters into $N$ equal slices and make rank $r$ responsible for slice $r$. Rank $r$ keeps fp32 master weights, $m$ and $v$ **only for its slice**. The ZeRO paper calls this $P_{os}$ (partitioned optimizer states); DeepSpeed calls it **ZeRO stage 1**.

**Animation: One ZeRO-1 step on 4 ranks, 8 parameters (each rank owns 2)**
1. Backward: every rank computes a full gradient g for all 8 parameters from its own data, as in plain data parallelism.
2. Reduce-scatter: rank r receives the averaged gradient only for its own 2 parameters. The rest is discarded.
3. Each rank runs Adam on its own slice, using the fp32 master, m and v it alone stores. New weights w' exist only on the owning rank.
4. All-gather the 16-bit weights: every rank again holds all 8 updated parameters, ready for the next forward pass.

Count the traffic. The reduce-scatter moves about $\Psi$ elements per rank and the all-gather another $\Psi$: in total $2\Psi$, **exactly what DDP's all-reduce moves**, because an all-reduce *is* a reduce-scatter plus an all-gather (lesson 3). ZeRO-1 just puts the optimizer step in the middle and does the update on one slice instead of everywhere.

Memory per GPU drops from $16\Psi$ to $4\Psi + 12\Psi/N_d$, where $N_d$ is the data-parallel degree: the 2-byte weights and 2-byte gradients stay whole, the 12 optimizer bytes are split. For 7.5B on 64 GPUs the ZeRO paper's table gives **31.4 GB** instead of 120 GB.

$$
M_{\text{ZeRO-1}} = 2\Psi + 2\Psi + \frac{12\Psi}{N_d}
$$
*Approaches 4 Psi for large N_d: up to a 4 times saving. The ZeRO paper writes K = 12 for the optimizer multiplier of mixed precision Adam.*

Is the result really identical to plain data parallelism? Adam is elementwise, so each parameter's update depends only on its own gradient, $m$ and $v$. Here is a simulation in NumPy: 4 ranks, 12 parameters, 5 Adam steps, once with every rank updating everything and once ZeRO-1 style.

```
import numpy as np
rng = np.random.default_rng(0)
N, P, steps = 4, 12, 5
lr, b1, b2, eps = 1e-2, 0.9, 0.999, 1e-8
def adam(w, m, v, g, t):
    m = b1 * m + (1 - b1) * g; v = b2 * v + (1 - b2) * g * g
    return w - lr * (m / (1 - b1**t)) / (np.sqrt(v / (1 - b2**t)) + eps), m, v
w0 = rng.normal(size=P)
w_dp, m_dp, v_dp = w0.copy(), np.zeros(P), np.zeros(P)     # full state
w_z = w0.copy(); sl = [slice(r * 3, r * 3 + 3) for r in range(N)]
m_z = [np.zeros(3) for _ in range(N)]; v_z = [np.zeros(3) for _ in range(N)]
for t in range(1, steps + 1):
    grads = [rng.normal(size=P) for _ in range(N)]         # per-rank grads
    w_dp, m_dp, v_dp = adam(w_dp, m_dp, v_dp, sum(grads) / N, t)
    new = w_z.copy()
    for r in range(N):                # reduce-scatter: rank r gets its slice
        g_r = sum(g[sl[r]] for g in grads) / N
        new[sl[r]], m_z[r], v_z[r] = adam(w_z[sl[r]], m_z[r], v_z[r], g_r, t)
    w_z = new                         # all-gather the updated slices
print("max |w_dp - w_zero1|:", np.abs(w_dp - w_z).max())
print("optimizer floats per rank: DP", m_dp.size + v_dp.size,
      " ZeRO-1", m_z[0].size + v_z[0].size)
```
*Real output: max |w_dp - w_zero1|: 0.0, then optimizer floats per rank: DP 24, ZeRO-1 6. Bit-identical weights with a quarter of the optimizer state per rank.*

> **warn:** Anything in the optimizer step that needs **all** parameters at once now needs communication. Clipping by the global gradient norm is the common case: each rank computes the sum of squares over its own slice, and a small all-reduce of one number per rank produces the global norm. Optimizers that are not elementwise (for example ones that treat each weight matrix as a whole) need the slices to respect matrix boundaries or must gather them.

> **tip:** Megatron Core's **distributed optimizer** is this idea: it shards fp32 master weights and Adam moments across data-parallel ranks, with reduce-scatter before the step and all-gather after. *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* covers its bucket layout and how it overlaps the parameter all-gather with the next forward pass.

**Quiz:** With ZeRO-1 on 8 data-parallel GPUs, how many bytes of model state does each GPU hold per parameter?
A. 5.5
B. 16
C. 2
D. 3.75

*Answer:* A. 5.5. 4 bytes (16-bit weight and gradient) stay whole, and the 12 optimizer bytes are split 8 ways: 4 + 12 / 8 = 5.5. ZeRO-2 would give 2 + 14 / 8 = 3.75 and ZeRO-3 16 / 8 = 2.

**Quiz:** Compared with DDP's all-reduce, how much gradient and parameter traffic per step does ZeRO-1 add?
A. Twice as much, because there are two collectives
B. 1.5 times as much
C. None: reduce-scatter plus all-gather moves the same 2 times the model size as one all-reduce
D. Half as much, because each rank only receives its slice

*Answer:* C. None: reduce-scatter plus all-gather moves the same 2 times the model size as one all-reduce. An all-reduce is a reduce-scatter followed by an all-gather. ZeRO-1 performs the same two halves, only with the optimizer step between them, so the volume is unchanged at about 2 times the parameter count per rank.

## Lesson 6: ZeRO stages 2 and 3: shard gradients, then the weights themselves

After ZeRO-1, each rank still stores a full 16-bit gradient ($2\Psi$) even though, after the reduce-scatter, it only uses its own slice. **ZeRO-2** ($P_{os+g}$ in the paper) stops keeping the rest: as backward produces gradients, they are reduce-scattered bucket by bucket and each rank keeps only the averaged gradient for its slice, freeing the remainder. Traffic is unchanged ($2\Psi$), and memory becomes $2\Psi + 14\Psi/N_d$.

**ZeRO-3** ($P_{os+g+p}$) shards the 16-bit weights too, so each rank permanently stores only $1/N_d$ of everything: $16\Psi/N_d$. But a layer cannot run without its full weights. So right before a layer runs, the ranks **all-gather** its weights, compute, and then **discard** the gathered copy.

**Animation: ZeRO-3 on 3 ranks: one layer, seen from rank 0**
1. Forward: rank 0 stores only shard 0 of layer k. Ranks 1 and 2 send their shards (an all-gather), so rank 0 briefly has the full layer.
2. After the forward pass of layer k, rank 0 frees shards 1 and 2. Peak memory holds one gathered layer, not the whole model.
3. Backward: the full weights are needed again to compute input gradients, so the layer is all-gathered a second time.
4. Reduce-scatter the full weight gradient: each rank keeps the averaged gradient for its own shard only, then frees the gathered weights.

Count ZeRO-3's traffic per step: one all-gather of all weights in the forward pass ($\Psi$), a second one in the backward pass ($\Psi$), and the gradient reduce-scatter ($\Psi$). The paper's total is **$3\Psi$, 1.5 times plain data parallelism**, in exchange for memory that keeps falling as you add GPUs.

The ZeRO paper's Table 1 shows the effect for a 7.5B model. At 64-way data parallelism: plain DP 120 GB, $P_{os}$ 31.4 GB, $P_{os+g}$ 16.6 GB, $P_{os+g+p}$ **1.88 GB** per GPU.

$$
M_{\text{DP}} = 16\Psi \qquad M_{\text{ZeRO-1}} = 4\Psi + \frac{12\Psi}{N_d} \qquad M_{\text{ZeRO-2}} = 2\Psi + \frac{14\Psi}{N_d} \qquad M_{\text{ZeRO-3}} = \frac{16\Psi}{N_d}
$$
*Model-state bytes per GPU for Psi parameters and N_d data-parallel ranks (mixed precision Adam). Activations are extra.*

**Animation: Model-state bytes per parameter vs data-parallel degree**
1. At N_d = 1 all four are 16 bytes. ZeRO-1 flattens out at 4 bytes and ZeRO-2 at 2, because the 16-bit weights and gradients they keep whole never shrink.
2. Only ZeRO-3 keeps falling as 16 / N_d: 2 bytes at 8 GPUs, 0.25 at 64. Its memory is like model parallelism, but each GPU still runs the whole model.

**Animation: 7.5B model: model-state memory per GPU (ZeRO paper, Table 1)**
1. 64 GPUs: 120, 31.4, 16.6 and 1.88 GB. Stage 1 would leave almost nothing of a 32 GB V100 (the paper's GPU) for activations.
2. 1,024 GPUs: 120, 30.1, 15.1 and 0.12 GB. Stages 1 and 2 barely move; stage 3 shrinks 16 times more.

What ZeRO-3 does **not** shrink matters as much:

- **Compute per GPU** is unchanged. Each GPU still runs every layer on its own share of the batch.
- **Activations** are unchanged for the same reason. Lesson 9 handles them.
- **One gathered layer** (or a few, with prefetching) must fit at full size at any moment.

And every layer's all-gather sits right before that layer's computation. Unless it is fetched early, the GPU waits for the network at every layer. The next lesson shows how PyTorch's FSDP schedules these gathers so they overlap with compute.

> **warn:** Misconception: "ZeRO-3 is model parallelism." It is still **data parallelism**: each GPU computes the full model on different examples, and weights are only *stored* in pieces. Tensor and pipeline parallelism (lessons 11 and 12) actually split the computation, so each GPU does a fraction of the FLOPs for the same examples.

**Quiz:** A 7.5B model trains on 16 GPUs with 32 GB each and needs about 8 GB for activations. Which is the lowest ZeRO stage whose model states (ZeRO paper Table 1) leave room for them?
A. Stage 1: 35.6 GB
B. Stage 2: 21.6 GB
C. Stage 3: 7.5 GB
D. Plain DP: 120 GB

*Answer:* B. Stage 2: 21.6 GB. At 16-way DP the table gives 35.6 GB (stage 1, already over 32), 21.6 GB (stage 2) and 7.5 GB (stage 3). Stage 2 leaves about 10 GB for activations without paying stage 3's extra 50% traffic.

**Quiz:** Why is ZeRO-3's traffic 3 times the parameter count instead of 2?
A. The gradients are all-reduced twice
B. Each rank sends its optimizer state to every other rank
C. Adam needs an extra collective for m and v
D. The weights are all-gathered once in the forward pass and again in the backward pass, plus the gradient reduce-scatter

*Answer:* D. The weights are all-gathered once in the forward pass and again in the backward pass, plus the gradient reduce-scatter. The gathered weights are discarded after each layer's forward pass to save memory, so backward must gather them again. Forward gather, backward gather and gradient reduce-scatter each move about Psi per rank.

## Lesson 7: FSDP in PyTorch: units, sharded parameters, prefetching

**Fully Sharded Data Parallel (FSDP)** is PyTorch's implementation of ZeRO-3, described by Zhao et al. (2023). Its central idea is the **unit**: a group of parameters, usually one transformer block, that is all-gathered with one collective and resharded together.

Units set a memory and speed trade-off. The FSDP paper gives peak parameter memory as $O(\sum_i \psi_i / F + \max_i \psi_i)$ for units of size $\psi_i$ and *sharding factor* $F$ (the number of ranks the parameters are split across): every shard is always resident, plus the largest unit while it is gathered. Smaller units lower that peak but mean more collectives per step, each paying latency.

Two generations of the API exist.

- **FSDP1** (`FullyShardedDataParallel`) builds a **FlatParameter** per unit: all parameters flattened and concatenated into one 1D tensor, padded on the right to a multiple of $F$, then split into $F$ equal chunks. The layout matches what all-gather and reduce-scatter expect, so no copies are needed.
- **FSDP2** (`fully_shard`) represents each parameter as a **DTensor** (PyTorch's distributed tensor, which records how a tensor is split across a mesh of devices) **sharded on dimension 0**. Each `fully_shard` call still forms one communication group, so a block's parameters travel in one collective. On Llama 2 7B, the TorchTitan paper reports FSDP2 used on average 7% less memory per GPU than FSDP1, with 1.5% higher throughput. The FSDP1 docs now say new code should prefer `fully_shard`.

The docs say `fully_shard` should be called **bottom-up**: on each block first, then on the root model.

```
import torch, torch.distributed as dist, torch.nn as nn
from torch.distributed.fsdp import fully_shard
from torch.distributed.device_mesh import init_device_mesh
dist.init_process_group("gloo"); rank = dist.get_rank()
mesh = init_device_mesh("cpu", (2,))
torch.manual_seed(0)
make = lambda: nn.Sequential(nn.Linear(6, 10), nn.ReLU(), nn.Linear(10, 1))
model, ref = make(), make(); ref.load_state_dict(model.state_dict())
for layer in (model[0], model[2]):
    fully_shard(layer, mesh=mesh)      # one unit per layer, bottom-up
fully_shard(model, mesh=mesh)          # then the root
for name, p in model.named_parameters():
    print(f"rank {rank} {name}: full {tuple(p.shape)}, "
          f"local {tuple(p.to_local().shape)}")
opt = torch.optim.AdamW(model.parameters(), lr=1e-2)
ref_opt = torch.optim.AdamW(ref.parameters(), lr=1e-2)
torch.manual_seed(1); x, y = torch.randn(8, 6), torch.randn(8, 1)
mine = slice(rank * 4, rank * 4 + 4)
for step in range(3):
    ((model(x[mine]) - y[mine]) ** 2).mean().backward(); opt.step(); opt.zero_grad()
    ((ref(x) - y) ** 2).mean().backward(); ref_opt.step(); ref_opt.zero_grad()
full = {k: v.full_tensor() for k, v in model.state_dict().items()}
diff = max((full[k] - v).abs().max().item() for k, v in ref.state_dict().items())
local = sum(p.to_local().numel() for p in model.parameters())
print(f"rank {rank}: holds {local} of 81 params; max weight diff {diff:.2e}")
```
*Run with torchrun --nproc_per_node=2 on CPU (gloo). Output lines are grouped by rank in the next block.*

Real output, grouped by rank:

```
rank 0 0.weight: full (10, 6), local (5, 6)
rank 0 0.bias: full (10,), local (5,)
rank 0 2.weight: full (1, 10), local (1, 10)
rank 0 2.bias: full (1,), local (1,)
rank 0: holds 46 of 81 params; max weight diff 1.49e-08
rank 1 0.weight: full (10, 6), local (5, 6)
rank 1 0.bias: full (10,), local (5,)
rank 1 2.weight: full (1, 10), local (0, 10)
rank 1 2.bias: full (1,), local (0,)
rank 1: holds 35 of 81 params; max weight diff 1.49e-08
```

Three things to notice. The 10-row weight splits into 5 rows per rank. The 1-row output layer cannot split on dimension 0, so rank 0 holds it and rank 1 holds an **empty** shard: dim-0 sharding can be uneven. And after 3 AdamW steps the sharded model matches the single-process model to about $10^{-8}$.

**When to free gathered weights.** `reshard_after_forward` controls it (from the `fully_shard` docs):

- `True`: free after forward and all-gather again in backward. This is ZeRO-3, with $3\Psi$ traffic.
- `False`: keep the gathered weights until backward, skipping the second all-gather. Traffic like ZeRO-2, memory higher.
- `None` (default): `True` for inner units, `False` for the root, since the root is needed again as soon as backward begins.
- an integer: reshard to a smaller group, such as the 8 GPUs of one server, so the backward all-gather stays on fast links.

Llama 3's training used the second option: the paper says it did not reshard after forward, to avoid the extra all-gather.

**Animation: FSDP forward and backward with prefetching, 3 units (simplified)**
1. Forward: unit 1 must be gathered before anything can run. While unit 1 computes, unit 2's all-gather is already in flight, so later gathers hide behind compute.
2. Backward: unit 3 is re-gathered (an exposed wait from 7 to 8), then each next unit's gather is issued before the current reduce-scatter. Exposed overall: the first gather of each pass and the last reduce-scatter.

Two scheduling details from the FSDP paper make this work.

- **Prefetching.** In backward, FSDP issues the next unit's all-gather *before* the current unit's reduce-scatter, since a single communication stream would otherwise make the next gather wait behind it. In forward, it can replay the previous iteration's module order and issue the next gather early.
- **The rate limiter.** PyTorch's CUDA caching allocator (see *GPU memory allocators and suballocation*) cannot safely reuse a memory block across streams while kernels that use it are still pending. If the CPU runs far ahead, gathers in the communication stream keep claiming new blocks, which can force slow `cudaMalloc` retries. The original FSDP implementation therefore allows **at most two all-gathers in flight**, the minimum that still overlaps communication with compute.

> **warn:** Calling `fully_shard` only on the root puts the whole model in **one unit**: it is gathered in full before the first layer runs, so peak memory is the full model and nothing overlaps. The docs say users "generally should not" do this. Shard each block, then the root.

**Quiz:** A team wraps each pair of transformer blocks into one FSDP unit instead of each block. What changes?
A. Total traffic per step halves
B. The model no longer matches single-GPU training
C. Peak memory rises (larger gathered unit) but there are half as many collectives, each larger
D. Prefetching stops working

*Answer:* C. Peak memory rises (larger gathered unit) but there are half as many collectives, each larger. Peak parameter memory includes the largest unit at full size, so doubling unit size raises the peak. Total bytes moved stay the same; they are just sent in fewer, larger collectives, which pay less latency.

**Quiz:** With reshard_after_forward=False on every unit, which ZeRO stage does FSDP's communication resemble?
A. ZeRO-2: no backward all-gather, so about 2 times the parameter count per step
B. ZeRO-1, because nothing is sharded
C. ZeRO-3 with 3 times the parameter count
D. Plain DDP with one all-reduce

*Answer:* A. ZeRO-2: no backward all-gather, so about 2 times the parameter count per step. Weights gathered in forward stay until backward, so only the forward gather and the gradient reduce-scatter remain, about 2 Psi like ZeRO-2. The price is holding every gathered unit from its forward pass until its backward pass.

## Lesson 8: Hybrid sharding (HSDP) and mixed precision inside FSDP

FSDP across every GPU of a large job sends every all-gather and reduce-scatter across the whole network. Data-center networks are much slower between servers than inside them (NVIDIA lists 900 GB/s of NVLink per H100 (450 each way), against the 400 Gb/s (50 GB/s each way) per GPU network links of the Llama 3 clusters), and lesson 3 showed collective latency grows with group size.

**Hybrid sharding** (HSDP) splits the GPUs two ways. Within a **shard group** of $F$ GPUs, for example one 8-GPU server, parameters are fully sharded as in FSDP. Across the $W/F$ shard groups, the shards are **replicated** as in plain DP. The FSDP paper introduced it with this gradient identity.

$$
\sum_{r=1}^{W} g_r \;=\; \sum_{i=1}^{W/F}\; \sum_{r \in S_i} g_r
$$
*Reduce-scatter inside each shard group S_i, then all-reduce each shard across the replica groups. The total is the same sum over all W ranks.*

**Animation: HSDP on 2 servers x 4 GPUs**
1. Eight GPUs in two servers. Fast NVLink inside each server, slower network between them.
2. Shard groups: the 4 GPUs of each server split the parameters 4 ways. All-gathers and reduce-scatters stay on NVLink.
3. Replica groups: GPUs with the same local index hold the same shard. Only they talk across servers, all-reducing 1/4 of the gradients.

How much traffic leaves each server? For a model of $M$ bytes on $W$ GPUs, the FSDP paper compares per-GPU cross-host traffic of full replication, $2M(W-1)/W$, and full sharding, $3M(W-1)/W$, with hybrid sharding inside hosts of $G$ GPUs. In hybrid sharding only the replica all-reduce crosses hosts: it reduces a shard of $M/G$ bytes over $W/G$ replicas, so by lesson 3 it sends $2 \cdot \tfrac{M}{G} \cdot \tfrac{W/G - 1}{W/G} = \tfrac{2M(W-G)}{GW}$.

With $W = 64$ and $G = 8$: **1.97M** for replication, **2.95M** for full sharding, **0.22M** for hybrid, about 13 times less than full sharding. (The paper prints the hybrid cost as $2M(W-1)/(GW)$, 0.25M here; either way it is about a tenth of full sharding.) The paper adds that collectives over smaller groups also suffer less from stragglers and network interference.

**Animation: Per-GPU traffic across servers, in units of model size M**
1. 64 GPUs in 8-GPU servers: hybrid sharding sends 0.22M per GPU across servers, against 2.95M for full sharding.
2. 512 GPUs: replication and full sharding approach 2M and 3M, while hybrid stays near 2M / G = 0.25M.

The price is memory: model states now divide by the shard-group size $F$, not by $W$. A 70B model sharded 8 ways still needs $16 \times 70 / 8 = 140$ GB of model states per GPU, which does not fit an 80 GB GPU. The FSDP paper presents hybrid sharding for **medium-sized models**: too big for full replication, not big enough to need sharding across the whole cluster. TorchTitan uses HSDP to scale FSDP to larger jobs.

In FSDP2 you get HSDP by passing a **2D device mesh**. The `fully_shard` docs: with a 2D mesh, parameters are "sharded across the 1st dim and replicated across the 0th dim", placement `(Replicate(), Shard(0))`.

**Mixed precision inside FSDP.** `fully_shard` takes a `MixedPrecisionPolicy` with `param_dtype` (the dtype used to all-gather and compute) and `reduce_dtype` (the dtype of the gradient reduce-scatter). A common choice is bf16 parameters, so all-gathers move half the bytes of fp32, with fp32 reduction, so summing many ranks' gradients does not lose precision. The sharded parameters themselves stay in their original dtype, typically fp32, and serve as the optimizer's master copy.

Llama 3 did exactly this for stability: the paper reports FP32 gradient accumulation across micro-batches and reduce-scattering gradients **in FP32** across FSDP ranks.

```
import torch
from torch.distributed.device_mesh import init_device_mesh
from torch.distributed.fsdp import fully_shard, MixedPrecisionPolicy

# 64 GPUs = 8 replica groups x 8-GPU shard groups (one per server)
mesh = init_device_mesh("cuda", (8, 8), mesh_dim_names=("replicate", "shard"))
mp = MixedPrecisionPolicy(param_dtype=torch.bfloat16, reduce_dtype=torch.float32)
for block in model.layers:
    fully_shard(block, mesh=mesh, mp_policy=mp)
fully_shard(model, mesh=mesh, mp_policy=mp)
```
*API sketch (needs 64 GPUs; not run here). A 2D mesh gives HSDP: shard along the second dimension, replicate along the first.*

> **key:** HSDP keeps the frequent, per-layer all-gathers and reduce-scatters inside a fast group and sends only one gradient all-reduce of $M/G$ bytes across the slow network. Memory then divides by the shard group, not the whole job, so it fits models whose states fit in one group.

**Quiz:** A 13B model (208 GB of model states) trains on 128 GPUs in 8-GPU servers with 80 GB each. Which configuration fits the model states and keeps sharding collectives on NVLink?
A. DDP across all 128 GPUs
B. HSDP with shard groups of 2
C. Full FSDP across 128 GPUs is the only option
D. HSDP with shard groups of 8 (one server): 26 GB of states per GPU

*Answer:* D. HSDP with shard groups of 8 (one server): 26 GB of states per GPU. 208 / 8 = 26 GB per GPU, leaving room for activations, and all per-layer gathers stay inside a server. Shard groups of 2 give 104 GB (too much). Full FSDP also fits but sends every gather across the network.

**Quiz:** Why reduce-scatter gradients in fp32 even when the forward and backward passes run in bf16?
A. fp32 collectives are faster on NVLink
B. Summing many ranks' gradients in bf16, with only 8 significant bits, can lose small contributions; fp32 keeps the sum accurate
C. NCCL does not support bf16
D. The optimizer only accepts fp32 gradients

*Answer:* B. Summing many ranks' gradients in bf16, with only 8 significant bits, can lose small contributions; fp32 keeps the sum accurate. bf16 has fp32's range but only 7 stored mantissa bits. A reduction adds many values, and rounding at each addition can swamp small terms. Llama 3 reports reduce-scattering in FP32 to keep training stable.

## Lesson 9: Activation memory and activation checkpointing

ZeRO-3 can push model states toward zero per GPU, but every GPU still stores the activations of its own examples, and they grow with tokens per GPU, model width and depth. Recall from lesson 1: GPT-2 1.5B with 1K-token sequences and batch 32 needs about 60 GB of activations, more than its 24 GB of model states.

**Activation checkpointing** (also called *recomputation*) stores only some tensors in the forward pass, typically the inputs of chosen blocks, and recomputes everything inside those blocks during the backward pass. Chen et al. (2016) showed that with checkpoints every $\sqrt{n}$ layers, an $n$-layer network trains in $O(\sqrt{n})$ activation memory for the cost of **one extra forward pass** per step.

Why one extra forward is about 33% more compute: the backward pass costs about twice the forward pass (lesson 1's 2 + 4 FLOPs per parameter per token), so a step is about 3 forward-units, and recomputation adds one more. The ZeRO paper quotes the same 33% overhead.

Let's measure it. Sixteen MLP blocks of width 256 (each `Linear(256, 1024)`, GELU, `Linear(1024, 256)`) process 512 tokens. A `saved_tensors_hooks` callback counts the bytes autograd saves for backward, skipping the weights, and a hook counts block forward calls.

```
import torch, torch.nn as nn
from torch.utils.checkpoint import checkpoint
L, h, n = 16, 256, 512
blocks = nn.ModuleList(nn.Sequential(nn.Linear(h, 4 * h), nn.GELU(),
                                     nn.Linear(4 * h, h)) for _ in range(L))
calls = [0]
for b in blocks:
    b.register_forward_pre_hook(lambda m, i: calls.__setitem__(0, calls[0] + 1))
def run(seg):                                 # seg = blocks per checkpoint
    saved, params = [], {p.data_ptr() for p in blocks.parameters()}
    def pack(t):
        if t.data_ptr() not in params: saved.append(t.untyped_storage().nbytes())
        return t
    x = torch.randn(n, h, requires_grad=True); calls[0] = 0
    with torch.autograd.graph.saved_tensors_hooks(pack, lambda t: t):
        for s in range(0, L, seg or L):
            f = lambda z, g=blocks[s:s + (seg or L)]: [z := b(z) for b in g][-1]
            x = checkpoint(f, x, use_reentrant=False) if seg else f(x)
    fwd = calls[0]; x.sum().backward()
    return sum(saved) / 2**20, fwd, calls[0] - fwd
for seg in (0, 1, 2, 4, 8):
    print(seg, run(seg))
```
*Real output, tidied: none: 72.0 MiB saved, 16 block forwards + 0 recomputed. Checkpoint every 1, 2, 4, 8 blocks: 8.0, 4.0, 2.0, 1.0 MiB saved, 16 + 16 recomputed each time.*

Read the output carefully. Without checkpointing, autograd saves **72 MiB**: 4.5 MiB per block (the 0.5 MiB block input, the 2 MiB GELU input and the 2 MiB second-linear input, all fp32). With checkpoints, only block inputs are kept: 16 of them is 8 MiB, 4 of them is 2 MiB. And whatever the segment size, each block runs **once more** in backward: 16 + 16 forward calls, Chen's "one extra forward pass".

The saved bytes are not the peak, though. During backward, one segment is recomputed and its internals live briefly: $k$ blocks of 4.5 MiB for a segment of $k$ blocks. Narayanan et al. (2021) write the total for $c$ checkpoints over $l$ layers as below, minimized at $c^* = \sqrt{l \cdot A_{\text{int}} / A_{\text{in}}}$.

$$
\text{memory}(c) \approx c \cdot A_{\text{in}} + \frac{l}{c}\cdot A_{\text{int}} \qquad c^{*} = \sqrt{\frac{l \, A_{\text{int}}}{A_{\text{in}}}}
$$
*A_in: one checkpointed input. A_int: the intermediate activations of one layer. With A_in = A_int this is Chen's 2 sqrt(l).*

**Animation: Peak activation memory vs number of checkpoints (16 blocks)**
1. Our blocks: A_in = 0.5 MiB, A_int = 4.5 MiB. The optimum is c* = sqrt(16 x 4.5 / 0.5) = 12: checkpointing every block (c = 16, 12.5 MiB) is near-optimal, and c = 4 already costs 20 MiB.
2. Chen's setting: every layer's input as large as its interior (A_in = A_int = 1). Now c* = sqrt(16) = 4 and the peak is 8 units instead of 16 without checkpointing.

Results at scale: Chen et al. cut a 1,000-layer residual network's memory on ImageNet from 48 GB to 7 GB. The ZeRO paper's GPT-2 example falls from about 60 GB to 8 GB.

Full recomputation is not the only choice. *Selective* recomputation recomputes only cheap-to-redo, memory-heavy pieces such as attention scores (fused attention kernels such as FlashAttention already avoid storing them); *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* covers it in its lesson on activation memory. TorchTitan offers both full checkpointing and selective checkpointing (per operator, or every $x$ transformer blocks).

> **warn:** Recomputation must reproduce the forward pass exactly. **Dropout** draws random masks, so `torch.utils.checkpoint` saves and restores the random-number state by default (`preserve_rng_state=True`). The docs also warn that if the function behaves differently in backward (for example it reads a global variable that changed), the checkpointed result may be wrong. They recommend `use_reentrant=False`.

**Quiz:** In our measurement, why was checkpointing every block better than checkpointing every 4 blocks, even though it stores 4 times more checkpoints?
A. Each checkpoint (0.5 MiB) is small compared with one block's internals (4.5 MiB), so short segments keep the recompute working set small
B. Smaller segments run faster
C. Checkpointing every block skips recomputation
D. PyTorch frees checkpoints earlier for single blocks

*Answer:* A. Each checkpoint (0.5 MiB) is small compared with one block's internals (4.5 MiB), so short segments keep the recompute working set small. Peak is about c x A_in + (l / c) x A_int. Every 4 blocks: 4 x 0.5 + 4 x 4.5 = 20 MiB. Every block: 16 x 0.5 + 1 x 4.5 = 12.5 MiB. The optimum c* = sqrt(l A_int / A_in) = 12 favours many checkpoints when inputs are small.

**Quiz:** A step takes 300 ms without checkpointing, with backward costing twice forward. Roughly how long with full activation checkpointing?
A. 300 ms
B. 600 ms
C. 400 ms
D. 350 ms

*Answer:* C. 400 ms. Forward is about 100 ms and backward about 200 ms. Full checkpointing adds one more forward (100 ms) during backward, so about 400 ms: the 33% overhead the ZeRO paper quotes. Chen et al. describe it as one extra forward pass and measured about 30% extra running time.

## Lesson 10: Offloading: using CPU memory and NVMe when GPUs run out

Sharding needs many GPUs to divide by. With one GPU, or a few, the only spare memory is on the host: CPU DRAM is far larger and cheaper than GPU memory. **Offloading** keeps some model state there.

The design question is what to move. ZeRO-Offload (Ren et al., 2021) chose by compute cost: the forward and backward passes are $O(\text{model} \times \text{batch})$ work and must stay on the GPU, while the optimizer step is only $O(\text{model})$. So ZeRO-Offload keeps the **fp16 parameters on the GPU** and runs forward and backward there, but stores the **fp16 gradients and all optimizer states on the CPU** and **runs Adam on the CPU**.

**Animation: ZeRO-Offload for a 13B model: where the bytes live**
1. Without offload, one GPU would need 208 GB of model states.
2. With ZeRO-Offload: 26 GB of fp16 weights on the GPU; 26 GB of fp16 gradients plus 156 GB of fp32 master weights, m and v (12 bytes per parameter) in CPU memory.

The paper reports training models of **over 13 billion parameters on a single GPU**, 10 times more than PyTorch alone. Two pieces make it fast enough:

- **CPU-Adam**, a vectorized CPU implementation the paper reports as up to 6 times faster than the PyTorch CPU optimizer.
- **One-step delayed parameter update (DPU)**: the CPU's Adam step for step $i$ overlaps the GPU's forward and backward for step $i+1$, so step $i+1$ uses weights that are one update behind. Because this changes the training math, the paper turns it on only after the first few dozen steps and reports no accuracy loss when introduced that way.

**Animation: Offloaded step, without and with delayed parameter update (simplified)**
1. Without DPU: the GPU waits while gradients go to the CPU, Adam runs, and new weights come back.
2. With DPU: the GPU starts step 2 at once with the old weights while the CPU updates from step 1's gradients. A step now costs about the larger of the GPU time and the PCIe plus CPU time, not their sum.

The bottleneck is the **PCIe** link between CPU and GPU. NVIDIA lists 128 GB/s for PCIe Gen5 on the H100 SXM against 900 GB/s for NVLink. Every step, ZeRO-Offload moves the fp16 gradients down and the fp16 weights up: for 13B parameters that is 26 GB each way, about 0.4 s per direction if we assume half the listed figure, 64 GB/s, in each direction. Offloading pays when each step has enough GPU compute (large batches) to cover that traffic and the CPU Adam step.

**ZeRO-Infinity** (Rajbhandari et al., 2021) extends offloading to **NVMe** SSDs as well as CPU memory and builds it into ZeRO-3. The paper reports fitting 32 trillion parameters on 512 V100 GPUs, and fine-tuning trillion-parameter models on a single DGX-2 node (one NVIDIA server with 16 V100 GPUs). In DeepSpeed both are configuration switches (`offload_optimizer` and `offload_param`); in FSDP2, `fully_shard` accepts an `offload_policy` such as `CPUOffloadPolicy`.

> **key:** Offloading trades GPU memory for PCIe traffic and CPU work. It is the tool for fitting a big model on few GPUs; with many GPUs, sharding across their memory is usually faster because NVLink and the network are faster than PCIe.

**Quiz:** Why does ZeRO-Offload keep forward and backward on the GPU but run Adam on the CPU?
A. Adam does not support GPUs
B. Forward and backward cost work proportional to model size times batch size, while the optimizer step is only proportional to model size, so the CPU can afford it
C. CPU memory is faster than GPU memory
D. Gradients are smaller on the CPU

*Answer:* B. Forward and backward cost work proportional to model size times batch size, while the optimizer step is only proportional to model size, so the CPU can afford it. The paper places the O(model x batch) forward and backward on the GPU and the O(model) optimizer on the CPU, where the 12 bytes per parameter of optimizer state already live. Moving the cheap step avoids moving the expensive one.

**Quiz:** A team enables delayed parameter update from step 0 of a new pretraining run. What risk does the ZeRO-Offload paper point to?
A. None: DPU is mathematically identical to normal training
B. The GPU runs out of memory
C. The CPU cannot keep up with Adam
D. Early in training gradients change rapidly, and using one-step-stale weights can destabilize it; the paper starts DPU after a few dozen steps

*Answer:* D. Early in training gradients change rapidly, and using one-step-stale weights can destabilize it; the paper starts DPU after a few dozen steps. DPU changes the semantics: step i + 1 runs on weights updated only through step i - 1. The paper runs the first N - 1 steps without DPU to avoid destabilizing the early phase, and reports no accuracy loss when introduced that way.

## Lesson 11: Tensor parallelism: splitting one layer's matrices across GPUs

Everything so far was data parallelism: each GPU runs the whole model. **Tensor parallelism (TP)** instead splits the matrix multiplies *inside* a layer, so several GPUs work on the same examples at once, each doing a fraction of the FLOPs. Megatron-LM (Shoeybi et al., 2019) introduced the standard recipe for transformers.

Tiny example: one token $X = [1, 2]$ goes through an MLP $Z = \text{ReLU}(XA)\,B$. The $2 \times 4$ matrix $A$ has rows [1, 0, 2, 1] and [0, 1, 1, 3]; the $4 \times 2$ matrix $B$ has rows [1, 0], [0, 1], [1, -1] and [-1, 1]. On one GPU, $XA = [1, 2, 4, 7]$, ReLU leaves it unchanged, and $Z = [-2, 5]$.

**Animation: The MLP split over 2 GPUs: columns of A, rows of B**
1. Both GPUs hold the same input X. GPU 0 has columns 1-2 of A, GPU 1 columns 3-4. Each computes its half of XA with no communication: [1, 2] and [4, 7].
2. ReLU acts elementwise, so each GPU applies it to its own half. This is why A is split by columns: the nonlinearity needs no communication.
3. B is split by rows to match. GPU 0 multiplies [1, 2] by rows 1-2 of B, GPU 1 multiplies [4, 7] by rows 3-4. Each holds a partial sum: [1, 2] and [-3, 3].
4. One all-reduce adds the partial sums: [1 - 3, 2 + 3] = [-2, 5] on both GPUs, exactly the single-GPU answer.

**Predict:** Could we split A by rows instead (GPU 0 takes the first input feature, GPU 1 the second) and still avoid communication before the ReLU?

*Answer:* No. A row split makes each GPU compute a **partial sum** of every pre-activation: GPU 0 gets $1 \cdot [1, 0, 2, 1]$ and GPU 1 gets $2 \cdot [0, 1, 1, 3]$. The true pre-activation is their sum, and a nonlinearity does not distribute over sums: if the two partial sums were 3 and $-2$, then $\text{ReLU}(3) + \text{ReLU}(-2) = 3$ but $\text{ReLU}(3 - 2) = 1$. So the GPUs would have to all-reduce *before* the ReLU, adding a collective. Column-then-row needs only one all-reduce per MLP in the forward pass.

The same trick covers attention: the query, key and value projections are split by columns, giving each GPU whole attention heads, and the output projection by rows. A transformer layer therefore needs **two all-reduces in the forward pass and two in the backward pass**, each of an activation tensor of size batch x sequence x hidden. *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* works through the details: the $f$ and $g$ operators, the vocabulary-parallel loss, the communication volume, and sequence parallelism, which also splits the layer norms and dropouts.

What TP buys: weights, gradients and optimizer state of the split layers divide by the TP degree $t$, as do the activations inside the split blocks, and each GPU does $1/t$ of the layer's FLOPs.

PyTorch expresses TP with DTensor too. `parallelize_module` applies `ColwiseParallel` and `RowwiseParallel` plans to submodules. We ran a 2-way TP MLP on two CPU ranks and compared it with an unsplit copy. One detail: `nn.Linear` stores its weight as (out features, in features), so a "column" split of the math, which divides output features, shards the weight's **first** dimension.

```
import torch, torch.distributed as dist, torch.nn as nn
from torch.distributed.device_mesh import init_device_mesh
from torch.distributed.tensor.parallel import (parallelize_module,
                                               ColwiseParallel, RowwiseParallel)
dist.init_process_group("gloo"); rank = dist.get_rank()
class MLP(nn.Module):
    def __init__(self, h=4):
        super().__init__()
        self.w1 = nn.Linear(h, 4 * h, bias=False)
        self.w2 = nn.Linear(4 * h, h, bias=False)
    def forward(self, x):
        return self.w2(torch.relu(self.w1(x)))
torch.manual_seed(0)
tp, ref = MLP(), MLP(); ref.load_state_dict(tp.state_dict())
mesh = init_device_mesh("cpu", (2,))
parallelize_module(tp, mesh, {"w1": ColwiseParallel(), "w2": RowwiseParallel()})
print(f"rank {rank}: w1 local {tuple(tp.w1.weight.to_local().shape)} of (16, 4), "
      f"w2 local {tuple(tp.w2.weight.to_local().shape)} of (4, 16)")
x = torch.randn(3, 4)                      # same input on both ranks
print(f"rank {rank}: max |output diff| {(tp(x) - ref(x)).abs().max().item():.2e}")
```
*Real output: on each rank, w1 local (8, 4) of (16, 4) and w2 local (4, 8) of (4, 16); max |output diff| 5.96e-08 on both ranks.*

Why TP usually stays inside one server: its all-reduces sit **on the critical path** of every layer. The next layer cannot start until the sum arrives, so unlike DDP's gradient buckets there is little to overlap it with. Modern stacks such as Megatron-Core and TorchTitan hide part of it by splitting each matrix multiply into chunks that overlap with the communication (async TP), but TP still needs the fastest links. The TorchTitan paper notes TP "introduces blocking collectives" and is "typically limited to intra-node scaling (e.g., NVLink), with degrees usually capped at 8". Narayanan et al.'s first takeaway says the same: use TP up to the GPUs in one server, then pipeline parallelism across servers.

TP also lets a job use **fewer examples per step**: $t$ GPUs share one batch slice. TorchTitan points out this enables strong scaling, growing GPU count at a fixed global batch size, which pure data parallelism cannot do.

**Quiz:** In the 2-GPU example, which single collective does the forward pass of the MLP need?
A. An all-gather of X before the first matrix multiply
B. A reduce-scatter after the ReLU
C. An all-reduce of the partial sums after the second matrix multiply
D. None at all

*Answer:* C. An all-reduce of the partial sums after the second matrix multiply. X is already replicated, the first matmul and ReLU are local thanks to the column split, and the row-split second matmul leaves partial sums that one all-reduce combines. In the backward pass, a mirror-image all-reduce is needed for the gradient of X.

**Quiz:** A team runs TP = 16 across two 8-GPU servers. What is the most likely result?
A. Slower per GPU: the blocking per-layer all-reduces now cross the inter-server network, which is several times slower than NVLink
B. Faster than TP = 8, since each GPU does less work
C. Identical speed, since the communication volume per GPU is unchanged
D. The model will not converge

*Answer:* A. Slower per GPU: the blocking per-layer all-reduces now cross the inter-server network, which is several times slower than NVLink. TP communication happens in every layer and blocks the next computation. Inside a server it runs on NVLink (900 GB/s on H100); across servers it hits the much slower network, so per-GPU throughput usually drops. This is why TP degree is usually capped at the server size.

## Lesson 12: Pipeline parallelism: stages, microbatches and the bubble

**Pipeline parallelism (PP)** gives each GPU a contiguous slice of the layers, called a **stage**. GPU 1 runs layers 1 to 8, GPU 2 layers 9 to 16, and so on; each stage sends its output activations to the next stage, and gradients flow back the same way in the backward pass.

Run one batch straight through and only one stage is ever busy. GPipe (Huang et al., 2019) fixed this by cutting the batch into $m$ **microbatches** that follow each other down the pipeline like cars on an assembly line. The optimizer still steps once per batch, after every microbatch's gradients have been accumulated, so the math is the same as one GPU running the whole batch (except for layers such as BatchNorm that look across examples, lesson 2).

**Animation: 4 stages, 4 microbatches: forward 1 unit, backward 2 units (simulated)**
1. GPipe forward phase: microbatch 1 enters stage 1 at time 0 and reaches stage 4 at time 3. Stages wait at the start: the pipeline is filling.
2. GPipe full step: all forwards, then all backwards in reverse stage order. The step ends at 21 against 12 units of work per stage: 9 units of idle bubble per stage.
3. 1F1B: after a few warm-up forwards, each stage alternates one forward and one backward. Same end time of 21, so the same bubble, but backwards start earlier and free activations sooner.

Count the idle time. The last stage cannot start until $p - 1$ forward steps have happened upstream, and the first stage sits idle through $p - 1$ backward steps at the end. With per-microbatch forward and backward times $t_f$ and $t_b$, the **bubble** is $(p-1)(t_f + t_b)$ per stage, against useful work $m(t_f + t_b)$. In the figure: $3 \times 3 = 9$ idle units against 12 useful, so the step takes 21.

Narayanan et al. (2021) write the bubble relative to the ideal time as $(p-1)/m$. Make $m$ large compared with $p$ and the bubble shrinks; GPipe reports the bubble overhead was negligible in their experiments when $m \ge 4p$.

$$
\frac{\text{bubble}}{\text{ideal}} = \frac{p-1}{m} \qquad \frac{\text{bubble}}{\text{total}} = \frac{p-1}{m + p - 1}
$$
*p stages, m microbatches, equal stage times. For p = 4, m = 4: 3/4 of the ideal time, 3/7 = 43% of the step.*

**Animation: Share of the step spent in the bubble vs microbatches**
1. p = 4 stages: 43% of the step idle with 4 microbatches, 27% with 8, 16% with 16 (the GPipe paper's m = 4p).
2. p = 16 stages, the PP degree of Llama 3 405B's runs: you need many more microbatches for the same efficiency, 64 microbatches still leave 19% of the step idle.

If both schedules have the same bubble, why prefer 1F1B? **Activation memory.** GPipe runs all $m$ forwards before any backward, so every stage holds activations for all $m$ microbatches. In 1F1B (the *PipeDream-Flush* schedule that Megatron uses) stage $d$, counting from 0, does $p - d - 1$ warm-up forwards and then alternates, so no stage ever holds more than $p$ microbatches in flight. Our simulation of $p = 4, m = 8$ gives the counts below.

PyTorch ships these schedules in `torch.distributed.pipelining` (`ScheduleGPipe`, `Schedule1F1B`, and interleaved and zero-bubble variants). *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* covers the interleaved schedule, which divides the bubble by the number of model chunks per GPU, and how to balance uneven stages.

**Animation: Peak microbatches held per stage (p = 4, m = 8, simulated)**
1. GPipe: every stage holds all 8 microbatches' activations before the first backward.
2. 1F1B: at most p = 4 on the first stage, fewer further down (3, 2, 1). Raising m now shrinks the bubble without raising memory.

What PP sends is cheap: only the activation tensor at each stage boundary, point to point, once per microbatch per direction. TorchTitan describes PP as reducing bandwidth requirements and being effective against FSDP's communication latency at large scale or on bandwidth-limited clusters, which is why it is often the dimension that crosses servers.

Its costs are the bubble and imbalance. The Llama 3 paper lists both problems it hit: the first stage uses more memory (the embedding plus warm-up microbatches) and the last stage more compute (the output layer and loss), making it the latency bottleneck.

**Quiz:** p = 8 pipeline stages and m = 32 microbatches with equal stage times. What fraction of the ideal time is the bubble?
A. 7/8, about 88%
B. 8/32 = 25%
C. 7/39, about 18%
D. 7/32, about 22%

*Answer:* D. 7/32, about 22%. (p - 1) / m = 7 / 32 = 21.9% of the ideal time. As a share of the whole step it is 7 / 39 = 18%, which is the other formula; read carefully which one a paper reports.

**Quiz:** A team switches from GPipe to 1F1B with the same p and m. What improves?
A. The bubble shrinks
B. Peak activation memory per stage: at most p microbatches in flight instead of m
C. Point-to-point traffic between stages halves
D. The optimizer steps more often

*Answer:* B. Peak activation memory per stage: at most p microbatches in flight instead of m. Both schedules have bubble (p - 1)/m. 1F1B starts each microbatch's backward as early as possible, so a stage stores activations for at most p microbatches, which lets you raise m to shrink the bubble without running out of memory.

## Lesson 13: Composing 2D, 3D and 4D parallelism on a device mesh

Real large runs combine the techniques, because each one hits a limit alone: TP stops at the server size, PP needs many microbatches, FSDP's collectives get slower as the job grows. Arrange the GPUs as a multidimensional grid, a **device mesh**, and give each dimension one kind of parallelism. The GPU count is the product:

$$
N_{\text{GPU}} = \text{TP} \times \text{CP} \times \text{PP} \times \text{DP}
$$
*CP, context parallelism, splits each sequence across GPUs for very long contexts; see Long context: RoPE scaling, YaRN and Ring Attention. Mixture-of-experts models add expert parallelism (EP).*

The Llama 3 paper calls its version **4D parallelism** and orders the dimensions **[TP, CP, PP, DP]** from innermost to outermost, where DP is FSDP. Innermost means neighbouring ranks: the paper explains that the innermost dimension needs the highest bandwidth and lowest latency and so stays inside one server, while the outermost may cross a multi-hop network. FSDP goes outermost because it tolerates latency by prefetching weights and reducing gradients asynchronously.

The figure numbers 16 GPUs this way, as in the paper's 16-GPU illustration with every dimension of size 2.

**Animation: 16 GPUs as TP 2 x CP 2 x PP 2 x DP 2 (TP varies fastest)**
1. Each rank has a coordinate in every dimension. TP changes from rank to rank, DP only every 8 ranks.
2. TP group of rank 0: ranks 0 and 1, adjacent, so on the same server. They all-reduce in every layer.
3. CP group of rank 0: ranks 0 and 2. They hold different parts of the same sequences and exchange keys and values.
4. PP group of rank 0: ranks 0 and 4, stage 1 and stage 2. They pass activations point to point.
5. DP (FSDP) group of rank 0: ranks 0 and 8, farthest apart. They gather weights and reduce-scatter gradients, and can prefetch to hide latency.

Llama 3 405B's real configurations (Table 4 of the paper) on H100s:

- 8,192 GPUs: TP 8, CP 1, PP 16, DP 64, 8K-token sequences, 43% BF16 MFU.
- 16,384 GPUs: TP 8, CP 1, PP 16, DP 128, 41% MFU.
- 16,384 GPUs for long-context training: TP 8, CP 16, PP 16, DP 8, 131,072-token sequences, 38% MFU.

Each product is the GPU count ($8 \times 1 \times 16 \times 64 = 8{,}192$), and each keeps 16M tokens per batch. The paper attributes the drop from 43% to 41% to the smaller batch per DP group needed to keep the global batch fixed at 16M tokens.

**Animation: Llama 3 405B parallelism degrees (paper, Table 4)**
1. 8,192 GPUs: TP 8 inside each 8-GPU server, PP 16 and DP 64 across servers.
2. 16,384 GPUs: only DP doubles, to 128. Global batch stays 16M tokens, so each DP group gets half as many sequences.
3. Long context (131,072 tokens): CP 16 splits each sequence, and DP falls to 8 to keep the GPU count and the 16M-token batch.

In PyTorch the mesh is a `DeviceMesh`, and each technique takes one of its dimensions. TorchTitan, PyTorch's reference stack for LLM pretraining, composes them this way: TP on the inner dimension, FSDP2 on the outer one. A 2D sketch for 64 GPUs as 8 servers of 8:

```
from torch.distributed.device_mesh import init_device_mesh
from torch.distributed.tensor.parallel import (parallelize_module,
                                               ColwiseParallel, RowwiseParallel)
from torch.distributed.fsdp import fully_shard

mesh = init_device_mesh("cuda", (8, 8), mesh_dim_names=("dp", "tp"))
for block in model.layers:
    parallelize_module(block, mesh["tp"], {          # inner dim: NVLink
        "mlp.up": ColwiseParallel(), "mlp.down": RowwiseParallel()})
    fully_shard(block, mesh=mesh["dp"])               # outer dim: network
fully_shard(model, mesh=mesh["dp"])
```
*API sketch (needs 64 GPUs; not run here). Attention projections get the same column and row plans; module names depend on the model.*

TorchTitan's guidance on when to add each dimension:

- **FSDP alone** is general and "often sufficient as the first degree of parallelism when communication is faster than computation (e.g., up to 512 GPUs)".
- **Add TP** (2D) when FSDP's collective latency grows with world size, or to cut per-GPU batch and peak memory; keep it inside the server, usually at most 8.
- **Add PP** (3D) to reduce bandwidth needs at larger scale; the paper says scaling beyond 4,192 GPUs requires combining TP with PP.
- **Add CP** (4D) for long contexts, placed just outside TP.

Mixture-of-experts layers add **expert parallelism**: different GPUs hold different experts and tokens move between them with an all-to-all, a collective in which every rank sends a different slice to every other rank. *Fine-grained MoE, shared experts, aux-loss-free load balancing* covers it in its lesson on MoE hardware.

> **key:** Map the most talkative parallelism to the fastest links: TP inside the server, then CP, then PP, with data parallelism (FSDP) outermost because its traffic can be prefetched and overlapped. The product of the degrees must equal the GPU count.

**Quiz:** A job has 512 GPUs in 8-GPU servers and uses TP 8 and PP 4. What is the data-parallel degree?
A. 16
B. 8
C. 32
D. 64

*Answer:* A. 16. N = TP x PP x DP, so DP = 512 / (8 x 4) = 16. Each of the 16 replicas is a 32-GPU model copy (4 servers), and FSDP or DDP runs across those 16.

**Quiz:** Why does Llama 3 put FSDP (DP) as the outermost dimension rather than TP?
A. FSDP needs the most bandwidth
B. TP does not work across servers at all
C. FSDP can hide latency by prefetching weights and reducing gradients asynchronously, while TP's per-layer collectives block computation and need the fastest links
D. The order does not matter for performance

*Answer:* C. FSDP can hide latency by prefetching weights and reducing gradients asynchronously, while TP's per-layer collectives block computation and need the fastest links. The paper places dimensions by bandwidth and latency needs. TP's collectives sit on the critical path of every layer, so it gets NVLink. FSDP traffic can overlap with compute, so it tolerates the multi-hop network.

## Lesson 14: Planning a run: a memory calculator, a decision path, failure modes

Put it together on a concrete case: a model shaped like Llama 3 70B (80 layers, hidden size 8,192) on 64 GPUs with 80 GB each, one 8K-token sequence per GPU per microbatch. Which configurations fit?

The script below adds model states (lessons 5 to 8), activations with full checkpointing (lesson 9: one 16-bit layer input per layer, plus one layer's internals while it is recomputed, estimated as $34\,sbh$ bytes: Korthikanti et al.'s 16-bit count for a GPT layer, minus the attention-score term that fused attention kernels avoid), and one gathered layer for FSDP. It is deliberately rough: no buffers, fragmentation or embeddings.

```
P, L, h = 70e9, 80, 8192          # Llama 3 70B shape
s, b = 8192, 1                    # one 8K-token sequence per GPU
W, HBM = 64, 80                   # 64 GPUs, 80 GB each

def plan(name, dp_shard, tp=1, opt_only=False, grads_too=False):
    if opt_only:    states = 4 * P + 12 * P / dp_shard          # ZeRO-1
    elif grads_too: states = 2 * P + 14 * P / dp_shard          # ZeRO-2
    else:           states = 16 * P / (dp_shard * tp)           # FSDP (+TP)
    if dp_shard == 1 and tp == 1: states = 16 * P               # DDP
    ckpt = 2 * s * b * h * L / tp     # bf16 input of every layer
    work = 34 * s * b * h / tp        # one layer being recomputed
    unit = 0 if (opt_only or grads_too or dp_shard == 1) else 4 * P / L / tp
    total = (states + ckpt + work + unit) / 1e9
    print(f"{name:22s} {total:7.1f} GB  {'fits' if total < HBM else 'OOM'}")

plan("DDP", 1)
plan("ZeRO-1 over 64", 64, opt_only=True)
plan("ZeRO-2 over 64", 64, grads_too=True)
plan("FSDP over 64", 64)
plan("HSDP: shard 8, rep 8", 8)
plan("TP 8 x FSDP 8", 8, tp=8)
```
*The gathered unit is one layer's bf16 weights plus its bf16 gradient (4 bytes per parameter), divided by TP. Dividing activations by TP assumes sequence parallelism; with plain TP the layer inputs are replicated on every TP rank and TP 8 x FSDP 8 needs about 29.5 GB, which still fits.*

**Animation: Estimated memory per GPU: Llama 3 70B shape on 64 x 80 GB**
1. Real output: DDP 1,133 GB, ZeRO-1 306 GB, ZeRO-2 168 GB: all out of memory, because they keep full 16-bit weights on every GPU.
2. FSDP over 64 fits at 34 GB: 17.5 GB of states, 13 GB of activations, 3.5 GB for one gathered layer. HSDP with 8-way sharding needs 156.5 GB: 140 GB of states.
3. TP 8 x FSDP 8 fits at 19.6 GB: TP with sequence parallelism divides activations and the gathered layer by 8, and FSDP shards the states across the 8 replicas.

Both survivors are reasonable, and they differ in more than memory. **FSDP over 64** processes 64 sequences (512K tokens) per microbatch step, and every layer's gathers cross the network. **TP 8 x FSDP 8** processes only 8 sequences per step, because each group of 8 GPUs shares one sequence, and its FSDP collectives span 8 ranks instead of 64; the price is TP's blocking all-reduces, which stay on NVLink. If the target global batch is small, or the job grows to hundreds of GPUs, the 2D layout is the one that still scales.

**Animation: A decision path for a new run (simplified)**
1. Start with the simplest thing: if model states plus activations fit on one GPU, use DDP and add GPUs for speed.
2. If states do not fit, shard them: ZeRO-2 if 2 bytes per parameter plus the shards fit, otherwise FSDP / ZeRO-3, wrapped per block, with activation checkpointing if needed.
3. With few GPUs and plenty of host memory, offload optimizer state to the CPU instead.
4. At hundreds of GPUs, or with a small global batch, add TP inside each server (2D), or HSDP if the model fits in one server's shards.
5. At thousands of GPUs or on slow networks, add PP across servers (3D); for long sequences add CP; for MoE add expert parallelism.

What goes wrong in practice, and why, given what this course has shown:

- **Hangs.** Collectives must be called by every rank in the same order. A rank that skips one (a branch taken only on rank 0, a parameter that gets a gradient on some ranks but not others, uneven numbers of batches per rank) leaves the others waiting until a timeout.
- **Out of memory despite free memory.** All-gathered units and communication buffers fragment the caching allocator; the ZeRO paper saw OOMs with over 30% of memory free, and FSDP's rate limiter exists for this reason.
- **Stragglers.** Synchronous collectives run at the speed of the slowest rank. The FSDP paper notes collectives over smaller groups suffer less from straggler effects and network interference.

- **Numerical drift between configurations.** Different parallel layouts sum gradients in different orders and precisions. The Llama 3 team compared training loss across parallelism setups to find numerical issues, and fixed some by accumulating and reduce-scattering gradients in FP32.
- **Checkpoints.** With sharded state, each rank saves its own shard; Llama 3 reports 1 MB to 4 GB per GPU. Restarts are routine at scale: *Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU* cites 466 interruptions in a 54-day Llama 3 snapshot, and covers checkpoints that reload on a different GPU count.

> **key:** Plan from memory first (states, activations, gathered units must fit), then pick the layout whose communication you can hide: data-parallel traffic overlaps with compute, TP traffic needs NVLink, PP traffic is small but costs a bubble. Measure before trusting any estimate.

**Quiz:** In the planner, why do ZeRO-1 and ZeRO-2 fail for the 70B model even with 64-way sharding?
A. Their communication volume is too high
B. They keep full 16-bit weights on every GPU (140 GB for 70B), more than an 80 GB GPU holds
C. They cannot be combined with activation checkpointing
D. They only shard across 8 GPUs

*Answer:* B. They keep full 16-bit weights on every GPU (140 GB for 70B), more than an 80 GB GPU holds. ZeRO-1 keeps 4 bytes per parameter whole (weights and gradients) and ZeRO-2 keeps 2 (weights). For 70B that is at least 140 GB per GPU before any optimizer shard or activation. Only sharding the weights (ZeRO-3 / FSDP) or splitting them with TP gets below 80 GB.

**Quiz:** A 64-GPU job hangs at the first optimizer step. Only rank 0 computes a validation metric that includes a dist.all_reduce inside an if rank == 0 branch. What is happening?
A. Rank 0 is slower than the others
B. The validation metric overflows in bf16
C. NCCL does not allow collectives during training
D. Rank 0 calls a collective that the other ranks never call, so it waits forever for partners (and the other ranks' next collective is mismatched)

*Answer:* D. Rank 0 calls a collective that the other ranks never call, so it waits forever for partners (and the other ranks' next collective is mismatched). Every rank in a process group must call the same collectives in the same order. A collective inside a rank-dependent branch is the classic distributed-training deadlock; compute the metric on all ranks or use point-to-point and local-only code on rank 0.

## Sources

- [Rajbhandari et al., ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (2019)](https://arxiv.org/abs/1910.02054)
- [Li et al., PyTorch Distributed: Experiences on Accelerating Data Parallel Training (2020)](https://arxiv.org/abs/2006.15704)
- [Zhao et al., PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel (2023)](https://arxiv.org/abs/2304.11277)
- [Liang et al., TorchTitan: One-stop PyTorch native solution for production ready LLM pretraining (2024)](https://arxiv.org/abs/2410.06511)
- [Shoeybi et al., Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism (2019)](https://arxiv.org/abs/1909.08053)
- [Narayanan et al., Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM (2021)](https://arxiv.org/abs/2104.04473)
- [Korthikanti et al., Reducing Activation Recomputation in Large Transformer Models (2022)](https://arxiv.org/abs/2205.05198)
- [Huang et al., GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism (2018)](https://arxiv.org/abs/1811.06965)
- [Chen et al., Training Deep Nets with Sublinear Memory Cost (2016)](https://arxiv.org/abs/1604.06174)
- [Ren et al., ZeRO-Offload: Democratizing Billion-Scale Model Training (2021)](https://arxiv.org/abs/2101.06840)
- [Rajbhandari et al., ZeRO-Infinity: Breaking the GPU Memory Wall for Extreme Scale Deep Learning (2021)](https://arxiv.org/abs/2104.07857)
- [Llama Team, The Llama 3 Herd of Models (2024)](https://arxiv.org/abs/2407.21783)
- [Kaplan et al., Scaling Laws for Neural Language Models (2020)](https://arxiv.org/abs/2001.08361)
- [PyTorch docs: DistributedDataParallel](https://docs.pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html)
- [PyTorch docs: fully_shard (FSDP2)](https://docs.pytorch.org/docs/stable/distributed/fsdp.fully_shard.html)
- [PyTorch docs: Tensor Parallelism (torch.distributed.tensor.parallel)](https://docs.pytorch.org/docs/stable/distributed/tensor.parallel.html)
- [PyTorch docs: torch.distributed.pipelining](https://docs.pytorch.org/docs/stable/distributed/pipelining.html)
- [PyTorch docs: torch.utils.checkpoint](https://docs.pytorch.org/docs/stable/utils/checkpoint.html)
- [PyTorch docs: torch.utils.data (DistributedSampler)](https://docs.pytorch.org/docs/stable/utils/data.html)
- [PyTorch recipe: Getting Started with DeviceMesh](https://docs.pytorch.org/tutorials/recipes/distributed_device_mesh.html)
- [NVIDIA nccl-tests: Performance reported by NCCL tests (bus bandwidth)](https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md)
- [DeepSpeed: Zero Redundancy Optimizer tutorial](https://www.deepspeed.ai/tutorials/zero/)
- [NVIDIA H100 Tensor Core GPU specifications](https://www.nvidia.com/en-us/data-center/h100/)
