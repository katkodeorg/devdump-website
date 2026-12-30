# RL post-training infrastructure at scale

How RL systems pair an inference engine with a trainer: controllers and placement, long-tail rollouts, packing, weight sync, async staleness, training-inference mismatch and multi-turn agent rollouts.

LLMs and training · Advanced · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/rl-infra-at-scale

Why it matters: RL systems couple a training engine with a rollout inference engine.

Prerequisites: [GRPO and RLVR: RL with verifiable rewards](https://devdump.katkode.com/courses/grpo-rlvr.md), [Megatron-Core performance: TP, PP, CP, MoE, FP8 and MFU](https://devdump.katkode.com/courses/megatron-core.md), [SGLang: RadixAttention, cache-aware scheduling, compressed FSMs](https://devdump.katkode.com/courses/sglang.md)

## What you will learn

- Explain the five stages of an RL step and why rollout, not training, usually dominates wall-clock time
- Explain how one controller drives SPMD worker groups on Ray placement groups, and where batch data flows
- Compute GPU idle time and slot utilization caused by long-tail response lengths, and how partial rollouts reduce it
- Compare colocated and disaggregated placement by memory budget and step time, and size the two pools
- Compute padding waste and rank imbalance, and pack sequences without changing the token-mean loss
- Estimate weight-sync bytes and time for a model and link, and compare resharding with full broadcast
- Explain staleness bounds and the decoupled importance ratio that make asynchronous RL train correctly
- Measure training-inference logprob mismatch, choose a correction, and keep multi-turn rollouts token-exact

## Lesson 1: One RL step is five workloads on two kinds of engine

Recall GRPO: for each prompt you sample a group of $G$ responses, score them, turn the scores into group-relative advantages, and update the policy with a clipped objective that compares the new policy to the old one, plus a KL term to a frozen reference. That term is the Kullback-Leibler divergence: the average, over the tokens the policy samples, of $\log(\pi_\theta / \pi_{ref})$, so it is zero when the two models agree and grows as the policy drifts from where it started. That is one line of math per step. This course is about the machinery that runs that line on hundreds of GPUs, and why the machinery, not the loss, decides how long training takes. *On-policy* means every update learns from responses sampled by the current weights; data sampled by older weights is *off-policy*.

One step of on-policy RL post-training has five stages:

1. **Rollout** (generation): the current policy samples responses with an *inference engine* (a server program built only to generate text fast) such as vLLM or SGLang.
2. **Reward**: a verifier (answer matcher, unit tests run in a sandbox, format checker) or a reward model scores each response.
3. **Logprobs**: the training engine runs forward passes to get per-token log-probabilities under the old policy $\pi_{old}$ (for the importance ratio $\pi_\theta / \pi_{old}$, how much more or less likely the new weights make each sampled token) and under the frozen reference $\pi_{ref}$ (for KL).
4. **Train**: forward, backward and optimizer step on a training engine such as Megatron-Core or PyTorch's FSDP (Fully Sharded Data Parallel), which splits weights, gradients and optimizer state across GPUs and gathers each layer's weights just before it runs.
5. **Weight sync** (also called *refit*): copy the updated weights into the inference engine so the next rollout samples from the new policy.

The plumbing has names you will hear all course. A *controller* is one driver process that tells every GPU worker what to run next; verl and NeMo RL build it on Ray, an open-source Python framework for starting and coordinating processes across a cluster. Bulk tensors move with NCCL (the NVIDIA Collective Communications Library), which runs group operations between GPUs, such as broadcast (one rank, meaning one process in the job, sends a tensor to all others) and all-gather (every rank ends up with every rank's piece), over NVLink inside a node or the network between nodes. RDMA (remote direct memory access) lets a network card write straight into another machine's memory without that machine's CPU copying anything.

The systems this course cites: verl (ByteDance's open-source RL library, the code behind the HybridFlow paper), NeMo-Aligner and its successor NeMo RL (both NVIDIA), DeepSpeed-Chat (Microsoft's RLHF pipeline), OpenRLHF (an open-source RLHF framework built on Ray and vLLM) and AReaL (an open-source asynchronous RL system). Kimi k1.5 and DeepSeek-R1 are reasoning models whose papers describe the infrastructure that trained them.

**Animation: The RL loop: data flows forward, weights flow back**
1. Rollout: prompts go to the inference engine, which samples G responses per prompt. With long chain-of-thought this is thousands of sequential decode steps.
2. Scoring: responses go to the reward (a program for RLVR, a model for RLHF), and token ids go to the training engine for old-policy and reference logprobs. Both are batch forward passes, not sequential decoding.
3. Training: rewards become advantages, logprobs become ratios and KL, and the optimizer updates the policy weights held by the training engine.
4. Weight sync: the inference engine still holds the old weights. Until they are copied over (and resharded to the engine's layout), the next rollout cannot start on-policy.
5. A single controller (a Ray-based driver in verl and NeMo RL) runs this loop and sends small control messages; the bulk data and weights move between workers over NCCL or RDMA.

Why two engines instead of one? A training engine's forward pass is tuned for large compute-bound matrix multiplies: thousands of tokens share every weight it reads, so arithmetic sets the speed. Generation is one token per forward pass, yet each decode step must still read all the weights from GPU memory. A 7B model in BF16, a 16-bit number format with 2 bytes per parameter, is about 15 GB (Qwen2.5-7B has 7.6B parameters), and an NVIDIA H100 SXM GPU reads memory at about 3.35 TB/s, so a step takes at least 15 GB divided by 3350 GB per second, about 4.5 ms, almost the same for 1 sequence or 64: memory bandwidth sets the speed. The step is also made of many small kernels, and each pays launch latency, the few microseconds the CPU needs to start a GPU kernel. So NeMo-Aligner describes its kernels as "launch latency and memory bandwidth bound" and says reusing the training forward pass "results in very poor performance".

Inference engines attack both costs. A KV cache keeps each token's attention keys and values so earlier tokens are never recomputed; a *paged* KV cache stores it in small fixed-size blocks, like virtual memory pages, so memory is handed out as a sequence grows instead of reserved for the maximum length. *Continuous batching* adds a waiting request to the running batch at any decode step, as soon as another one finishes. *CUDA graphs* record a step's chain of kernel launches once and replay it with a single launch, removing most launch latency. The price is two copies of the model in two different layouts that must be kept in sync.

**Animation: The GRPO loop as the controller sees it**
1. Weight sync comes first in each iteration so the engine samples from the current policy. In a synchronous loop nothing else runs while it happens.
2. Each prompt is repeated G times and sent to the inference engine. This is the slow, sequential part: the loop blocks until the longest response finishes.
3. Rewards come from an environment interface. For math this is an answer matcher; for code it runs unit tests in a sandbox, which can be slow but needs no GPU.
4. Two forward passes on the training engine: logprobs under the policy that generated the data (the old policy) and under the frozen reference.
5. Advantages are computed from the rewards and the policy is updated. The weights are now version k+1, and the engine is stale again.

Where does the time go? NeMo-Aligner reports a per-step breakdown for PPO (proximal policy optimization), the method GRPO simplifies: its *actor* is the policy and its *critic* a value model that predicts the reward still to come. The run used a Llama 3 70B actor and a 70B critic (70 billion parameters each) on 8 + 4 nodes of 8 H100 GPUs (rollout batch 128, in BF16). Of 53.7 s per step, response generation took 35.8 s, logprob computation 4.0 s, refitting weights into the TensorRT-LLM engine (NVIDIA's inference engine, which NeMo-Aligner generates with) 3.1 s, other rollout work 2.3 s, and the actual training update 8.5 s.

**Animation: Measured step time, Llama 3 70B PPO (NeMo-Aligner)**
1. 8 + 4 nodes: generation is 66.7% of the 53.7 s step and training is 15.8%. The remaining 2.3 s of rollout time is not itemized in the paper (apart from a 0.01 s critic wait).
2. Same model at batch 1024 on 16 + 8 nodes (Table 2): 190.4 s per step, of which generation is 131.3 s (69.0%) and training 38.8 s. Other rollout here includes the 0.02 s critic wait.

**Predict:** NeMo-Aligner doubled from 8 + 4 to 16 + 8 nodes at batch 128. The overall step sped up 1.80x. Which stage do you expect sped up the most, and which the least?

*Answer:* Generation sped up the most (2.05x, 35.8 s to 17.5 s); of the big stages, logprob computation sped up least (1.43x), and the small weight refit only 1.35x (3.1 s to 2.3 s). Training sped up 1.77x: the paper notes fewer micro-batches per data-parallel rank as nodes grow, so pipeline overheads weigh more. Generation scales well here because the work is independent responses spread across more engines.

DeepSpeed-Chat made the same point from the other side: in its benchmark, generation was about 20% of the *computation* but a large share of the *time*, because each of the 256 generated tokens needs a full forward pass of the actor, which is memory-bandwidth bound. OpenRLHF's paper puts it more strongly for long chain-of-thought: inference "often accounts for over 90%" of RLHF or RLVR runtime.

> **key:** Rollout is the bottleneck. FLOPs are dominated by training, but wall-clock time is dominated by sequential decoding. Most RL infrastructure ideas (fast inference engines, placement, resharding, asynchrony, partial rollouts) are ways to make generation faster or to keep the other GPUs busy while it runs.

> **warn:** A common misconception is that a bigger training cluster speeds up RL roughly linearly. Training is often a minority of the step. If generation is two-thirds of the time, even infinitely fast training saves at most a third.

> **tip:** Read these numbers off a dashboard. Watch four things: rollout tokens per second per GPU, trainer tokens per second per GPU, per-stage step time, and the fraction of the step each GPU pool sits idle. verl, for example, logs `timing_s/` plus a stage name for each stage and `perf/throughput` as tokens per second per GPU. The breakdown above is exactly such a per-stage timing; lessons 3 and 4 turn it into idle time.

**Quiz:** A team switches its GRPO run from a 4k to a 32k maximum response length. Training time per token is unchanged. Which stage's share of the step most likely grows?
A. Rollout, because decode steps are sequential and the batch waits for its longest response
B. The optimizer step, because more tokens produce larger gradients
C. Reference logprobs, because the reference model is frozen
D. Weight sync, because longer responses need more weight bytes

*Answer:* A. Rollout, because decode steps are sequential and the batch waits for its longest response. Rollout grows most: each extra token is one more sequential decode step, and a synchronous batch waits for its longest member. The optimizer step and weight sync do not depend on response length, and the logprob passes are parallel over tokens.

**Quiz:** Why does NeMo-Aligner keep a separate TensorRT-LLM engine for generation instead of reusing the training forward pass?
A. Training kernels cannot compute softmax over the vocabulary
B. Generation must run in FP32 for numerical stability
C. Decode is one token per pass, so it is latency and bandwidth bound and needs inference-specific kernels and KV caching
D. The reward model requires TensorRT

*Answer:* C. Decode is one token per pass, so it is latency and bandwidth bound and needs inference-specific kernels and KV caching. Decode runs one token per forward pass, so it is bound by launch latency and memory bandwidth. Compute-optimized training kernels do badly there. The price is keeping a second copy of the weights and refitting it every step.

## Lesson 2: The controller layer: one driver, SPMD workers and Ray placement

Picture lesson 1's GRPO loop on 16 GPUs. Something must decide that generation runs now, on which GPUs, and that the logprob pass starts when generation ends. There are two ways to write that something. A **single controller** is one central process that runs the algorithm and tells every worker what to do. A **multi-controller** program gives every GPU process its own copy of the control logic: the *SPMD* style (single program, multiple data), in which all processes run the same program on their own slice of the data and coordinate only through collectives such as all-reduce. Megatron-Core and `torchrun` jobs are SPMD.

HybridFlow, the paper behind verl, weighs the two. A single controller has a global view, so placement and execution order are easy to change, but it would drown in dispatch overhead if it sent every GPU operator to every worker. Multi-controller has almost no dispatch overhead, which is why training and serving engines use it, but an RLHF loop written that way mixes computation, collectives and point-to-point sends between models inside every worker's program. HybridFlow's observation: the RL dataflow has only a few nodes (generate, score, logprobs, train), so a single controller issuing *one call per node per step* costs nothing next to the work, while each model runs SPMD inside. That hybrid is what verl and NeMo RL build.

**Animation: One controller, three worker groups, two GPU pools**
1. The algorithm lives in one process: the loop, the advantage math and the order of calls. It owns no GPU itself.
2. Each model is a worker group: one process per GPU, all running the same program (SPMD). The controller sends one call per group; the processes inside talk to each other over NCCL.
3. Worker groups sit on pools of reserved GPUs. Actor, rollout and reference share pool A and take turns (colocated, lesson 4); the reward model has pool B and can score responses as pool A finishes them.
4. Data does not have to pass through the controller: responses can move from pool A's processes to the reward workers directly while the controller holds only references.

Ray supplies the processes. A Ray **actor** is a class instance running in its own worker process; the Ray docs call it "essentially a stateful worker", so a model loaded in `__init__` stays on its GPU between calls. Calling `actor.method.remote(args)` returns at once with an `ObjectRef`, a future naming a result that will appear in Ray's object store (one per node). `ray.get(ref)` blocks and fetches the value. When a ref is passed as a top-level argument to another call, Ray fetches the data for the process that runs it, not for the caller.

A **placement group** reserves GPUs before any actor starts. It is a list of *bundles*, each a set of resources such as {"GPU": 1, "CPU": 1} that must fit on one node, and Ray reserves all bundles atomically or none (gang scheduling), so a job never starts with half its workers. A strategy places the bundles: `STRICT_PACK` (all on one node or fail), `PACK` (one node if possible), `STRICT_SPREAD` (one node each or fail) and `SPREAD` (best effort). A tensor-parallel group belongs in one NVLink node, hence `STRICT_PACK`. NeMo RL wraps placement groups as a `RayVirtualCluster`; verl calls the reserved set a resource pool. Ray warns that bundle order need not match physical GPU order.

```
import ray
from ray.util.placement_group import placement_group
from ray.util.scheduling_strategies import PlacementGroupSchedulingStrategy as PG

ray.init(num_cpus=4, include_dashboard=False, log_to_driver=False)
pg = placement_group([{"CPU": 1}] * 4, strategy="STRICT_PACK")
ray.get(pg.ready())        # all 4 bundles reserved together, or none

@ray.remote(num_cpus=1)
class Worker:              # one process; keeps state between calls
    def __init__(self, rank):
        self.rank = rank
    def generate(self, prompts):
        return [f"{p}:ans{self.rank}" for p in prompts]
    def score(self, responses):
        return [f"scored by {self.rank}: {r}" for r in responses]

group = [Worker.options(scheduling_strategy=PG(
            placement_group=pg, placement_group_bundle_index=i)).remote(i)
         for i in range(4)]

prompts = [f"q{i}" for i in range(8)]
shards = [prompts[2 * i: 2 * i + 2] for i in range(4)]       # dispatch
refs = [w.generate.remote(s) for w, s in zip(group, shards)]  # returns at once
print(type(refs[0]).__name__)
# pass futures straight on: worker 3 scores worker 0's output, etc.
scored = [w.score.remote(r) for w, r in zip(group[::-1], refs)]
print(ray.get(refs))       # collect
print(ray.get(scored)[0])
```
*Runs on a laptop CPU with Ray installed: four 1-CPU bundles stand in for four GPUs. Real worker groups add NCCL setup, ranks and environment variables.*

**Predict:** The script prints three lines: the type of `refs[0]`, the gathered responses, and the first result of `scored`. What is `refs[0]`, and which worker scores q0's answer?

*Answer:* Real output:

```
ObjectRef
[['q0:ans0', 'q1:ans0'], ['q2:ans1', 'q3:ans1'], ['q4:ans2', 'q5:ans2'], ['q6:ans3', 'q7:ans3']]
['scored by 3: q0:ans0', 'scored by 3: q1:ans0']
```

`generate.remote` returned a future immediately, so all four workers ran in parallel. Worker 3 scored worker 0's answers because `group[::-1]` paired them, and the answers reached it from the object store as an argument: the driver called `ray.get` on them only for printing. This is the dispatch, execute, collect pattern every RL framework wraps.

A worked placement. Sixteen GPUs on two nodes of 8. Actor training, rollout and reference share pool A, 12 GPUs: all 8 of node 1 and 4 of node 2. The reward model gets pool B, the other 4 GPUs of node 2. Each pool is one `STRICT_PACK` placement group per node with 1-GPU bundles, and a role-to-pool map tells the controller where to create each worker group:

```
pools = {                     # GPUs per node, one placement group per entry
    "pool_a": [8, 4],          # node 1: 8 GPUs, node 2: 4 GPUs
    "pool_b": [4],             # node 2: the other 4 GPUs
}
roles = {
    "actor": "pool_a", "rollout": "pool_a", "reference": "pool_a",
    "reward_model": "pool_b",
}
# worker group per role: len(pool) processes, one per bundle;
# roles that share a pool are colocated and run in turn
```
*A sketch, not any framework's exact API. The verl and nemo-rl courses show their real configuration and worker-group classes.*

**Animation: One GRPO step from the controller's point of view**
1. Dispatch: the controller splits the prompts by data-parallel rank and makes one call to the rollout group. It gets back futures at once.
2. The responses go to the reward group, as references the reward workers resolve (HybridFlow's design) or as data the controller forwards (common in practice).
3. Old-policy and reference logprobs are batch forward passes on pool A, after the rollout engine has released its memory.
4. Advantages are a few arithmetic operations per response, done by the controller (or a worker). Then one call runs the whole SPMD update; only metrics come back.
5. Weight sync: the controller only triggers it. The bytes go from actor processes to rollout processes over CUDA IPC or NCCL (lesson 6).

Where does the batch travel? Weights never pass through the controller, but in many implementations the batch does: verl's classic trainer and NeMo RL both route data through the single controller or through channels it sets up. That is modest per step. 512 responses of 8192 tokens are 4.19 million tokens; at 28 bytes per token (an int64 token id plus float32 rollout, old and reference logprobs, advantage and loss mask) that is 117 MB, serialized by one Python process. It grows with batch, length and images, and the controller becomes a bottleneck. verl's [TransferQueue](https://github.com/verl-project/verl/blob/main/docs/data/transfer_queue.md) moves samples into distributed storage units and leaves the controller only metadata; its docs report one adopter cutting the master node's data-plane peak memory by 91% on 32 nodes.

> **key:** Single controller describes who decides, not where the bytes go. One process holds the algorithm and makes one call per worker group; each group runs SPMD on GPUs reserved by placement groups; bulk data moves worker to worker as object references, NCCL or a data plane.

**Quiz:** A colleague objects to a single-controller RL design: "every tensor will funnel through one Python process". What is the best answer?
A. They are right, which is why large systems use multi-controller RL loops
B. Tensors are small in RL, so it does not matter
C. Ray copies every tensor to the driver, but compresses it first
D. The controller passes references and makes one call per worker group; weights move over NCCL or IPC and batches can move worker to worker or through a data plane such as TransferQueue

*Answer:* D. The controller passes references and makes one call per worker group; weights move over NCCL or IPC and batches can move worker to worker or through a data plane such as TransferQueue. HybridFlow keeps control centralized but lets each GPU fetch only its slice of another model's output, so the transfer happens between workers. Weights never go through the driver. Batch data sometimes does in practice, which is why newer designs add a data plane, but it is a design choice, not a property of single control.

**Quiz:** A rollout engine uses tensor parallelism 8 and must sit on one 8-GPU NVLink node. Which placement-group strategy matches that requirement?
A. STRICT_PACK with eight 1-GPU bundles
B. SPREAD with eight 1-GPU bundles
C. PACK, because it always succeeds on one node
D. STRICT_SPREAD, so each GPU gets its own node

*Answer:* A. STRICT_PACK with eight 1-GPU bundles. STRICT_PACK places all bundles on a single node or fails to create the group. PACK is only best effort and may spill bundles to another node, which would put tensor-parallel all-reduces on the slower network. SPREAD and STRICT_SPREAD do the opposite of what is needed.

## Lesson 3: The long tail: why one response can idle a whole cluster

In synchronous on-policy RL, training cannot start until every response has finished: each group's advantages need all G of its responses, and a synchronous step trains on the whole batch at once. Reasoning models make response lengths wildly uneven: DeepSeek-R1-Zero sampled 16 outputs per question with a maximum of 32,768 tokens, raised to 65,536 tokens later in training. Most responses are far shorter than the cap, but a few run long.

A toy model makes the cost concrete. Four rollout engines each decode 4 responses of one batch (16 in total, a GRPO group of 16). Assume each decode step (one forward pass that adds one token to every running sequence) takes 20 ms and that step time does not depend on how many sequences are still running (simplified: real engines get a bit faster as the batch thins). Lengths in tokens:

- Engine 1: 1800, 2500, 3100, 4200
- Engine 2: 2200, 2900, 3600, 5000
- Engine 3: 1500, 2600, 3300, 6100
- Engine 4: 2000, 2700, 3900, 16000

The mean length is 3962 tokens. One response is 4x the mean.

**Animation: Synchronous rollout with one long response (toy model)**
1. Each engine runs until its longest response ends: 4200 x 20 ms = 84 s for engine 1, 100 s for engine 2, 122 s for engine 3.
2. Engine 4 is still decoding its 16,000-token response. Engines 1 to 3 have nothing to do: the batch is not complete, so training cannot start.
3. Training (60 s, colocated on the same GPUs) starts at 320 s. The step takes 380 s and 84.2% of it is rollout. Across the four engines, 51.1% of engine-time in the rollout phase was idle.

Engine idleness hides a second loss: inside each engine, finished sequences leave empty batch slots. Each engine decodes its 4 responses side by side, one *slot* per response, and a slot whose response has ended sits empty until the engine's longest response is done. A useful summary is *slot utilization* $U$, the fraction of sequence-slots doing useful decoding during the rollout phase. With response lengths $L_i$ and $n$ responses, the useful work is $\sum_i L_i$ slot-tokens, and the phase pays for $n$ slots for as long as the longest response, $n \cdot \max_i L_i$.

$$
U = \frac{\sum_i L_i}{n \cdot \max_i L_i} = \frac{63{,}400}{16 \times 16{,}000} = 24.8\%
$$
*Useful work is the sum of all lengths, 63,400 tokens; the phase pays for 16 slots for 16,000 tokens, 256,000 slot-tokens, so U is 24.8%. If the 16,000-token response had stopped at 4000 tokens, the rollout would end at 122 s and U would be 52.7%.*

How bad is the tail in general? $U$ is just the mean length divided by the longest, so ask how the longest grows with $n$. A simple model: lengths are *exponentially distributed* with mean $\bar L$, the memoryless distribution in which a running response is equally likely to end at the next token however long it has already run. Then the first of $n$ running responses ends after $\bar L / n$ on average ($n$ chances to stop at every token). By memorylessness the $n-1$ still running start fresh, so the next ends $\bar L/(n-1)$ later, and so on down to $\bar L / 1$. Adding the gaps, the expected longest is $\bar L \cdot (1 + 1/2 + \dots + 1/n) = \bar L \cdot H_n$. $H_n$ is the $n$-th harmonic number, about $\ln n + 0.577$, where 0.577 is the Euler-Mascheroni constant, the limit of $H_n - \ln n$.

So the ratio of mean to longest falls like $1/\ln n$: about 14.7% for $n = 512$, DeepSeek-R1's training batch per update (each of its rollouts generated 8192 outputs at once, for which the model gives about 10.4%). Real length distributions are not exactly exponential; the model only shows the trend. A length cap $c$ (in multiples of the mean) bounds the longest response, which is why the cap curve flattens.

**Animation: Mean over longest response vs batch size (exponential lengths)**
1. Without a cap, the expected longest of 512 exponential lengths is 6.8x the mean, so a synchronous batch keeps slots busy only about 14.7% of the time.
2. Capping at 2x the mean bounds the longest response at 2x, raising the ratio to about 43% at n = 512. The approximation treats the capped longest as min(c, H_n), which is rough for small n.
3. A loose cap (8x the mean) barely helps at n = 512, because the expected longest (6.8x) rarely reaches it. But a cap truncates real answers, which usually then fail the verifier.

**Predict:** Cutting the maximum length is cheap to implement. Why don't systems just set a tight cap and move on?

*Answer:* A truncated response has no final answer, so a verifier usually scores it as wrong. The model is then punished for the long reasoning it may need on hard problems, which pushes it toward shorter, shallower answers. DeepSeek-R1-Zero's length budget was *raised* mid-training, and the paper reports that performance and response length both jumped after the increase. The systems goal is to keep long responses without letting them idle the cluster.

**Partial rollouts** (Kimi k1.5) keep the long responses but stop them from blocking: each iteration has a fixed output token budget per *trajectory* (RL's word for one sampled response, token by token). If a trajectory is not done when it hits the budget, its unfinished part is saved to a *replay buffer* (RL's name for a store of past samples kept for later use) and continued in a later iteration, while rollout workers pick up new, shorter tasks. Previous segments are reused from the buffer; only the current segment is generated by the current policy. Kimi also detects repeated text and ends those rollouts early.

**Animation: Partial rollouts with a 4000-token budget (toy model)**
1. Same 16 responses, but each iteration stops decoding at 4000 tokens (80 s). The 12 responses shorter than 4000 tokens finish; 4200, 5000, 6100 and 16000 are paused and saved.
2. Training runs on finished responses. Slot utilization inside the 80 s rollout is 75.2% (48,100 of 64,000 slot-tokens), versus 24.8% when waiting for the full 16k response.
3. Next iteration: freed slots take new prompts and the paused responses resume from the buffer. The 16,000-token response needs 4 iterations, so its 4 segments come from 4 different policy versions.

Three terms first. *Speculative decoding* lets a cheap drafter guess the next few tokens; the full model checks all the guesses in one forward pass and keeps them up to the first one it rejects, so one memory-bound pass can emit several tokens, with the same output distribution as normal sampling. DeepSeek's models carry a *multi-token prediction* (MTP) head, a small extra module trained to predict the token after next, which can serve as that drafter: *self*-speculative, because the drafter is part of the model. In a mixture of experts (MoE) model, each token is routed to a few expert sub-networks, and an expert that receives many tokens is *hot* and slows the GPU that holds it.

Other ways real systems attack the tail:

- **Make the longest responses decode faster.** DeepSeek-R1's rollout module uses the model's multi-token prediction head for self-speculative decoding, which the paper says minimizes "the completion time for the longest samples", and replicates heavily loaded (hot) experts to balance load.
- **Balance work across engines.** NeMo-Aligner lets data-parallel generation workers pull from a shared pool, so workers with short responses get more work (its paper saw no meaningful speedup at batch 128 and expects gains on larger runs).
- **Hide CPU-side reward latency.** DeepSeek-R1 runs rule-based rewards (code execution, answer matching) asynchronously, overlapped with rollout and inference; AReaL runs reward computation in separate threads, pipelined with generation.
- **Stop waiting entirely** with asynchronous training (lesson 7).

> **warn:** Partial rollouts are not free. A trajectory stitched from segments generated by several policy versions is off-policy data. Kimi notes some segments can be excluded from the loss; AReaL's interruptible rollouts face the same issue and handle it with a modified PPO objective.

Which logprobs belong to which segment? The inference engine returns each sampled token's log-probability as it generates it, and a resumed trajectory keeps the tokens and logprobs recorded for its earlier segments: verl's async client, for example, retains the tokens and log probabilities produced before an abort and continues decoding with a newer model version. So the *behavior* policy of a token is whichever version sampled it, and the trainer receives one stored logprob per token, from mixed versions. Lesson 7's objective divides by exactly this per-token behavior logprob; recomputing every segment under a single version would mislabel the older segments.

**Quiz:** In the toy model, the 16,000-token response is replaced by one of 4000 tokens. What happens to the synchronous rollout time?
A. It drops to 80 s, because every engine now finishes at 4000 tokens
B. It drops from 320 s to 122 s, because engine 3's 6100-token response becomes the longest
C. It stays at 320 s, because the batch size is unchanged
D. It drops to about 79 s, the mean length times 20 ms

*Answer:* B. It drops from 320 s to 122 s, because engine 3's 6100-token response becomes the longest. A synchronous batch ends when its longest response ends. Without the 16k response the longest is 6100 tokens on engine 3, so 6100 x 20 ms = 122 s. The mean sets throughput only if nothing waits for the tail.

**Quiz:** A colleague proposes doubling the number of rollout engines, each still decoding a share of one synchronous batch, to fix 51% engine idleness. What is the main flaw?
A. More engines need more weight-sync bandwidth, which is the real bottleneck
B. Doubling engines doubles the length of every response
C. Engines cannot run in parallel on one batch
D. The idle time is set by the longest response, and one response cannot be split across engines, so the phase still lasts as long as that response

*Answer:* D. The idle time is set by the longest response, and one response cannot be split across engines, so the phase still lasts as long as that response. Autoregressive decoding of one response is sequential. Adding engines shortens the time to finish the short responses, but the phase still waits for the longest one, so idleness goes up. verl's fully async docs make the same point: in the colocated case, adding rollout resources cannot remove long-tail idleness.

## Lesson 4: Colocated or disaggregated: where the engines live

The trainer and the inference engine need GPUs. There are two basic placements:

- **Colocated** (time-shared): both run on the same GPUs, taking turns. verl's hybrid engine, DeepSpeed-Chat's Hybrid Engine, NeMo RL's colocated mode and Kimi k1.5's hybrid deployment all do this. DeepSeek-R1's framework offloads each module's models from GPU memory to CPU memory or disk when its phase ends.
- **Disaggregated** (split): separate GPU pools for rollout and training, connected by a network. OpenRLHF assigns GPUs to rollout engines and training engines; AReaL gives three-quarters of its GPUs to inference; NeMo RL calls this non-colocated.

**Animation: Two placements of the same models**
1. Colocated: every node runs the trainer, then the inference engine, in turn. Between phases, the idle side's memory is offloaded to the host or freed so the active side can use it.
2. Disaggregated: nodes 1 and 2 become a training pool, nodes 3 and 4 a rollout pool. Each pool can use its own parallelism or even its own GPU type, but weights must cross the network each sync.

Colocation turns into a memory problem. Take Qwen2.5-7B (7.62B parameters, 15.23 GB of BF16 weights per its checkpoint index) trained on 8 GPUs with 80 GB each. Mixed-precision Adam needs about 16 bytes per parameter: 2 for BF16 weights, 2 for BF16 gradients, 4 for FP32 master weights (a 32-bit copy the optimizer updates, because tiny updates would round away in BF16) and 4 + 4 for Adam's two moments (running averages of the gradient and of its square). That is 121.8 GB in total, or 15.2 GB per GPU when fully sharded. The megatron-core course counted 18 bytes because it kept gradients in FP32 (4 bytes); this budget assumes BF16 gradients. With FP32 gradients the state is 137.1 GB, 17.1 GB per GPU, and the KV space with the training state resident shrinks by about 1.9 GB. For generation with tensor parallelism 1, each GPU holds a full 15.2 GB BF16 replica plus the KV cache.

Qwen2.5-7B has 28 layers and uses grouped-query attention: its 28 query heads share 4 KV heads of dimension 128. Per token, the KV cache stores a key and a value (2) for each of 28 layers, 4 KV heads and 128 numbers per head, at 2 bytes each in BF16: $2 \times 28 \times 4 \times 128 \times 2 = 57{,}344$ bytes (56 KiB) per token. We reserve 8 GB per GPU for the CUDA context (the memory the CUDA driver and runtime keep for each process), graphs and buffers (an assumption).

**Animation: One 80 GB GPU across phases (each cell is about 4 GB)**
1. Training phase: the sharded training state (15.2 GB) plus activations and workspace for the forward and backward passes.
2. Generation with the training state left resident: 15.2 GB of state plus a 15.2 GB inference replica leave 41.5 GB for KV cache, about 724,000 tokens or 44 full 16k-token sequences.
3. Generation with the training state offloaded to host memory: 56.8 GB for KV cache, about 990,000 tokens or 60 full 16k sequences. More concurrent sequences per engine means more decode throughput.

Inference engines expose hooks for this. vLLM's `sleep(level=1)` offloads weights to CPU and discards the KV cache; `level=2` discards both, for when new weights are coming anyway; `wake_up()` restores. SGLang's engine has `release_memory_occupation()` and `resume_memory_occupation()`. Freeing memory completely is harder than it sounds: Kimi k1.5 reports that CUDA graphs, NCCL buffers and driver allocations made full offload difficult, so it halts vLLM after each rollout and restarts it for the next one, starting from dummy weights and loading the new ones. It reports under a minute to switch from training to inference and about ten seconds back.

Now time. A simplified model with 64 GPUs: one step's rollout needs 6144 GPU-seconds (work that would take one GPU 6144 s, so 96 s on all 64) and training needs 2048 GPU-seconds, and both scale linearly with GPUs (an optimistic assumption, especially for decode). Colocated, a phase switch costs 5 s each way. Disaggregated with AReaL's 75/25 split (48 rollout GPUs, 16 training GPUs), a weight sync costs 4 s.

**Animation: One step on 64 GPUs under three schedules (simplified model)**
1. Colocated: all 64 GPUs roll out (96 s), switch (5 s), train (32 s), switch back (5 s). Step time 138 s, and no pool ever waits for the other.
2. Disaggregated but still synchronous: rollout on 48 GPUs takes 128 s, then training on 16 GPUs takes 128 s, then a 4 s sync. Step time 260 s; each pool idles 49% of the step.
3. Disaggregated and overlapped: the rollout pool generates the next batch while the trainer trains on the previous one. Step time 132 s, but the training data is now one step stale.

**Predict:** In the model, a disaggregated synchronous step costs 260 s versus 138 s colocated. Disaggregation only wins in this model when the two pools overlap. What does overlapping force you to give up?

*Answer:* Strict on-policy training. If the trainer updates while the rollout pool is still generating, the data it trains on was sampled by an older policy. Systems therefore pair disaggregation with *bounded staleness*, a cap on how many updates old the data may be (one step in verl's one-step off-policy mode and in NeMo RL's example `max_trajectory_age_steps: 1`, a configurable bound in AReaL) and with importance-ratio corrections. That is lesson 7.

The tradeoffs:

- **Colocated** keeps every GPU on the current phase and needs no cross-network weight transfer, but pays switch costs, squeezes the KV cache, cannot overlap phases, and the long tail idles the whole cluster.
- **Disaggregated** lets each side pick its own parallelism, hardware and scale, and enables overlap, but needs network weight sync, careful pool sizing (AReaL found 75/25 gave higher throughput than 50/50 in early experiments) and tolerance for stale data.

HybridFlow's placement study shows the answer depends on scale: for PPO with a 13B actor and 70B critic and reward models, colocating everything beat other placements by 44.8% on average up to 64 GPUs, a split placement won at 96 GPUs, and at 128 GPUs the best plan colocated actor, reference and reward model on 64 GPUs and gave the critic the other 64.

> **key:** Colocation trades memory and switch time for zero idle pools. Disaggregation trades network sync and staleness for overlap and freedom to size each pool. The long tail pushes large reasoning runs toward disaggregated, asynchronous designs.

> **tip:** The linear-scaling assumption flatters bigger rollout pools. AReaL notes that spreading generation over all devices shrinks each GPU's decode batch and pushes decoding further into the memory-bound regime, so throughput stops improving with more devices.

**Quiz:** In the memory example, offloading the training state raised KV capacity from about 44 to 60 full-length sequences per GPU. Why does that speed up rollout rather than just saving memory?
A. Offloading makes each decode step use FP32, which is more accurate
B. A larger KV cache lets each engine decode more sequences per step, and decode steps cost nearly the same at larger batch, so tokens per second rise
C. The KV cache stores model weights, so a larger cache means fewer weight reads
D. It removes the need for weight sync

*Answer:* B. A larger KV cache lets each engine decode more sequences per step, and decode steps cost nearly the same at larger batch, so tokens per second rise. Decode is memory-bandwidth bound: each step reads all the weights whatever the batch size, so packing more sequences into a step raises tokens per second. The KV cache limits how many sequences fit, so freeing memory for it raises rollout throughput.

**Quiz:** A team runs disaggregated pools with strict on-policy synchronous training and sees each pool idle about half the time. Which change most directly fixes this?
A. Switch to FP8 weights for the rollout engine
B. Increase the KV cache size
C. Either colocate the pools or let rollout of the next batch overlap training on the current one with bounded staleness
D. Add more training GPUs

*Answer:* C. Either colocate the pools or let rollout of the next batch overlap training on the current one with bounded staleness. Strict alternation between two separate pools means each pool waits for the other. Colocation lets one pool do both phases; overlap keeps both pools busy at the cost of one or more steps of staleness. The other changes speed up one phase but keep the alternation.

## Lesson 5: Variable-length sequences on the trainer: packing and balance

The long tail from lesson 3 lands on the trainer too. Take 8 responses arriving in this order, in tokens: A 3100, B 300, C 1500, D 4000, E 450, F 2200, G 700, H 1000, 13,250 real tokens in all. A simple trainer pads every sequence to the maximum length, 4096, and runs *micro-batches* of 2 (a micro-batch is the slice one forward and backward pass processes; gradients accumulate across micro-batches before the optimizer step). That is 32,768 token slots, 59.6% of them padding. Padding only to the longest sequence in each micro-batch still wastes 35.7%. NeMo RL's docs put the waste for skewed RL lengths at 50 to 70% of computation.

**Animation: Padded versus packed micro-batches (cell = about 512 tokens)**
1. Padded: each micro-batch holds two rows of 4096 tokens (8 cells each), one sequence per row. Red cells are padding the GPU still multiplies: 4 micro-batches for 13,250 real tokens.
2. Packed with first-fit decreasing into 4096-token rows: D alone, A with G, F with C and B, H with E. Two micro-batches carry every real token; the other two are never computed.
3. The row holding F, C and B gets cu_seqlens = [0, 2200, 3700, 4000], marking where each sequence starts, so attention and positions restart at every boundary.

**Sequence packing** concatenates several sequences into one row with no padding between them. Tokens must still never attend across a boundary, so the attention kernel gets `cu_seqlens`, the cumulative sequence lengths ([0, 2200, 3700, 4000] for the row holding F, C and B), and a variable-length kernel such as FlashAttention's varlen interface treats each span as its own causal sequence; position ids restart per sequence too. The result equals running each sequence alone. NeMo RL passes these as `cu_seqlens_q` and `cu_seqlens_kv` to Megatron-Core or Automodel and requires FlashAttention-2; verl's `use_remove_padding=True` does the same for FSDP. NeMo RL reports 2 to 3x speedups from packing.

Choosing rows is bin packing. **First-fit decreasing** (FFD) sorts sequences longest first and puts each into the first row with room. Here: D 4000 opens row 1; A 3100 does not fit there and opens row 2; F 2200 opens row 3; C 1500 joins F; H 1000 opens row 4; G 700 joins A; E 450 joins H; B 300 fills row 3 to exactly 4000. NeMo RL recommends *modified* FFD (Johnson and Garey, 1985) by default: it first gives each item larger than half a row its own row, then adds medium items, then pairs of small ones, then fills greedily.

**Dynamic batching** is the fallback when a model's attention cannot pack: sort by length, then cut micro-batches by a token budget instead of a fixed count, padding only within each micro-batch. verl turns it on with `use_dynamic_bsz=True` and a budget `ppo_max_token_len_per_gpu` (its tuning guide says at least 2 x (max prompt length + max response length)); NeMo RL calls the budget `train_mb_tokens`. NeMo RL makes packing and dynamic batching mutually exclusive, notes dynamic batching cannot run with Megatron pipeline parallelism (which needs a fixed buffer shape), and finds it almost always slower than packing.

```
lens = [3100, 300, 1500, 4000, 450, 2200, 700, 1000]   # arrival order
real = sum(lens)

def ffd(items, cap=4096):        # first-fit decreasing
    rows = []
    for x in sorted(items, reverse=True):
        for r in rows:
            if sum(r) + x <= cap:
                r.append(x); break
        else:
            rows.append([x])
    return rows

print("pad all to 4096: waste %.1f%%" % (100 - 100 * real / (8 * 4096)))
pairs = [lens[i:i + 2] for i in range(0, 8, 2)]
slots = sum(2 * max(p) for p in pairs)
print("pad per micro-batch of 2: waste %.1f%%" % (100 - 100 * real / slots))
print("packed rows:", ffd(lens))

ranks = [[], []]                 # balance over 2 DP ranks, 4 each
for x in sorted(lens, reverse=True):
    min((r for r in ranks if len(r) < 4), key=sum).append(x)
print("naive tokens per rank:", sum(lens[:4]), sum(lens[4:]))
print("balanced tokens per rank:", [sum(r) for r in ranks])
```
*Runs as is. Output:

pad all to 4096: waste 59.6%
pad per micro-batch of 2: waste 35.7%
packed rows: [[4000], [3100, 700], [2200, 1500, 300], [1000, 450]]
naive tokens per rank: 8900 4350
balanced tokens per rank: [6650, 6600]*

Packing within a GPU is half the job. Data-parallel ranks meet at the gradient all-reduce, so every step waits for the rank with the most work. Split the 8 sequences by arrival order, 4 per rank, and rank 0 gets 8,900 tokens while rank 1 gets 4,350 and idles about half the time. Assigning longest first to the lighter rank gives 6,650 and 6,600. verl's trainer balances by default (`balance_batch`) with the Karmarkar-Karp partitioning method, and its balancing code estimates the workload of a sequence as $24576\,s + s^2$ for length $s$, because attention cost grows with the square of length; NeMo RL's dynamic batching strides length-sorted sequences across ranks. DeepSeek-R1's trainer does all three steps: sort the global batch by length and deal it across DP ranks, Best-Fit pack within each rank, then equalize the number of packed chunks per rank.

**Animation: Tokens per data-parallel rank**
1. Arrival order: rank 0 holds A, B, C, D (8,900 tokens), rank 1 holds E to H (4,350). Rank 1 finishes early and waits at the all-reduce.
2. Balanced: rank 0 gets D, C, G, E and rank 1 gets A, F, H, B. Each then packs its own 4 sequences into 2 rows.

Packing has one trap. The token-mean loss is a sum over every loss token in the **global** batch divided by their count $N$ (per-sequence or constant normalizers are other algorithm choices, set in verl by `loss_agg_mode`; whichever you pick must be computed over the global batch). If each micro-batch instead takes its own mean and the gradients are averaged, a token's weight depends on who shares its row. Rank 0's rows above are [4000] and [1500, 700, 450] = 2650 tokens. Run each row as its own micro-batch: averaging the two micro-batch means weights each token of the second row by $1/(2 \times 2650)$ and each token of the first by $1/(2 \times 4000)$, 1.51x apart. Switching packing on reshuffles rows, so the gradient changes. The fix is to sum within each micro-batch and divide by the global token count: verl's `agg_loss` divides by the global `batch_num_tokens` (and multiplies by the DP size, because data-parallel gradient averaging divides by the number of ranks) so the loss is invariant to the parallelism. Hugging Face Transformers shipped the same bug in gradient accumulation until 2024, when Unsloth and Benjamin Marie reported it and the team [fixed it](https://huggingface.co/blog/gradient_accumulation).

$$
\underbrace{\frac{1}{N}\sum_{m}\sum_{t \in m} \ell_t}_{\text{correct: global token mean}} \quad\ne\quad \underbrace{\frac{1}{M}\sum_{m}\frac{1}{N_m}\sum_{t\in m}\ell_t}_{\text{mean of micro-batch means}}
$$
*N is the number of loss tokens in the whole batch, M the number of micro-batches and N_m the tokens in micro-batch m. The two agree only when every micro-batch holds the same number of tokens, which packing never guarantees.*

Very long responses need one more tool. *Context parallelism* (CP, megatron-core lesson 5) splits one sequence's tokens across GPUs and balances causal attention by cutting the sequence into $2 \times$ CP chunks, rank $r$ taking chunks $r$ and $2\,\text{CP} - 1 - r$. Packing breaks that recipe if the packed row is split as if it were one sequence, because the row holds several causal triangles that restart at every boundary. So NeMo RL CP-shards every sequence individually, padded to a multiple of $2 \times \text{CP} \times \text{TP}$, and then packs each rank's pieces. The logprob passes reuse all of this with their own, usually larger, token budgets (NeMo RL's `logprob_mb_tokens`, verl's `log_prob_max_token_len_per_gpu`), since a forward-only pass keeps no activations for backward.

**Animation: Packing meets CP = 2: shard each sequence, not the row**
1. Sequences A (8 tokens) and B (4) packed into one row. Attention restarts at B, so B's first token attends to 1 key, not 9: the row holds two causal triangles.
2. Split the row as if it were one sequence (4 chunks of 3, CP0 takes chunks 0 and 3): CP0 reads 1+2+3 + 2+3+4 = 15 keys, CP1 reads 31. The balanced split assumed one triangle.
3. Per sequence: A in 4 chunks of 2, B in 4 chunks of 1, each rank taking chunks r and 3 - r of every sequence. CP0 reads 18 + 5 = 23 keys and CP1 23. Each rank then packs its own pieces.

> **key:** Variable lengths waste trainer compute three ways: padding inside a row, empty rows, and idle ranks. Pack rows (with `cu_seqlens`), balance tokens across ranks, and normalize the loss by the global token count so none of this changes the gradient.

**Quiz:** A team turns on sequence packing. Throughput doubles, but the loss curve shifts and the reward curve no longer matches the unpacked baseline. Which bug best explains it?
A. Packing changes the model's weights
B. FFD drops the longest sequences
C. The tokens moved to different GPUs, and floating point is not associative
D. The loss averages per-micro-batch means, so a token's weight depends on how many tokens share its row

*Answer:* D. The loss averages per-micro-batch means, so a token's weight depends on how many tokens share its row. With a mean of micro-batch means, each token is weighted by 1 over its micro-batch's token count, and packing changes those counts. Dividing the summed loss by the global token count makes the gradient independent of how sequences are packed or split across ranks. Reduction-order noise is real but far too small to shift the curves.

**Quiz:** Someone packs F (2200), C (1500) and B (300) into one row but runs plain causal attention over the row without `cu_seqlens`. What goes wrong?
A. Nothing; causal masking already stops tokens from seeing other sequences
B. B's tokens attend to all of F and C and its positions start at 3700, so its logprobs differ from those of B alone
C. The row exceeds 4096 tokens
D. Only the last sequence's loss is computed

*Answer:* B. B's tokens attend to all of F and C and its positions start at 3700, so its logprobs differ from those of B alone. A causal mask only hides future tokens. Without boundaries, every token of C and B also sees the earlier sequences in the row, and their position ids continue from the previous sequence. The trainer would then compute logprobs for contexts the policy never saw.

## Lesson 6: Weight sync: resharding and moving the bytes every step

After each optimizer step, the rollout engine holds stale weights. Syncing them has two parts: **resharding** (the trainer and engine split the model differently) and **transport** (moving the bytes). The bytes are easy to estimate: in BF16 the full model is 2 bytes per parameter. Qwen2.5-32B's checkpoint index lists 65,527,752,704 bytes (32.76B parameters); HybridFlow cites 140 GB for a 70B actor.

$$
t_{sync} \approx \frac{2\,\text{bytes} \times N_{params}}{B_{eff}}
$$
*B_eff is the bandwidth the transfer actually achieves. The estimate ignores latency, gather time and loading into the engine, so treat it as a lower bound.*

Worked numbers for Qwen2.5-32B (65.5 GB), at line rate (the link's full rated speed, the best case):

- **Through shared storage** at 5 GB/s (an assumed figure): write 13.1 s, read 13.1 s, so 26.2 s per step.
- **NCCL broadcast from one trainer rank** over one 400 Gb/s NIC (network interface card), which carries 400 gigabits per second, or 50 GB/s at 8 bits per byte: 1.31 s. A pipelined broadcast costs about the same however many receivers there are: NCCL cuts the tensor into chunks and passes them along a chain of GPUs, each forwarding one chunk while receiving the next, so every extra receiver adds only a small delay.
- **All 8 NICs of a trainer node** sending disjoint shards in parallel (400 GB/s): 0.164 s.

AReaL's cluster of NVIDIA H800 GPUs reports 3.2 Tb/s of inter-node bandwidth, with RDMA running over Ethernet, the same as 8 x 400 Gb/s NICs per node.

**Animation: Full-weight sync time vs model size (BF16, line rate)**
1. At line rate, a 32B model syncs in 1.31 s over one NIC and 0.164 s over eight. Against a step of minutes, the network is rarely the problem by itself.
2. At half of line rate, every curve doubles. Going through storage adds tens of seconds per step for a 32B model, which is why systems stream weights directly between GPUs.

Measured costs are larger than these line-rate estimates, because transport is only part of the job: NeMo-Aligner's in-place TensorRT-LLM refit took 3.1 s per step for Llama 3 70B (5.8% of the step); HybridFlow reports baselines whose train-to-generate transition for 70B models took tens of seconds, and cut it by up to 89.1% (78.2 s); Kimi k1.5 reports under a minute from training to inference. The hard part is resharding.

**Why reshard?** Training wants large model parallelism for memory; generation is memory-bandwidth bound and prefers smaller tensor parallelism with more data-parallel replicas. HybridFlow measured that on 16 GPUs with training groups 1-8-2 (pipeline-tensor-data), using generation TP 2 for a 7B model and TP 4 for 13B cut generation latency by 60.3% and 36.4% compared with keeping TP 8. So the weights must be regrouped between phases.

The naive way all-gathers the full model on every GPU and then keeps the slice it needs. HybridFlow's 3D-HybridEngine (3D for the three parallelism dimensions: pipeline, tensor and data) instead chooses the generation groups so that each GPU's training shard is *part of* its generation shard, then all-gathers only within small *micro data-parallel* groups: the few GPUs whose training shards together make up one generation shard.

**Animation: Resharding 8 GPUs: training TP 4 to generation TP 2 (HybridFlow)**
1. Training uses TP 4: groups G1-G4 and G5-G8 each split the weights into quarters s1 to s4, and DP pairs (G1, G5) hold the same quarter. Generation needs halves: A = s1 + s2 and B = s3 + s4.
2. Vanilla grouping uses consecutive ranks for generation TP: [G1, G2] get A and B. G2 holds s2 but needs B; G3 holds s3 but needs A. Those GPUs must keep a separate copy of their training shard: redundant memory.
3. HybridFlow picks generation TP groups at a stride ([G1, G3], [G2, G4], ...) so G1 and G2 both get A, which contains s1 and s2. Every training shard is reused in place.
4. Each GPU completes its half with one all-gather inside its micro DP group of 2: G1 fetches s2 from G2, G3 fetches s4 from G4. The four gathers run concurrently.

HybridFlow's Table 2 gives per-GPU transition costs for a model of size $M$ (bytes of weights) trained with $p$-$t$-$d$ groups ($p$ pipeline stages, $t$ tensor shards, $d$ data-parallel copies) and generated with $p_g$-$t_g$ groups. With Qwen2.5-7B ($M$ = 15.23 GB), training 1-8-2 on 16 GPUs and generation TP $t_g = 2$ ($p_g = 1$), each GPU holds a training shard of $M/(tp) = M/8$ and needs a generation shard of $M/(t_g p_g) = M/2$. HybridFlow fetches only the difference, $M/2 - M/8 = 3M/8 = 5.71$ GB; in general, the generation shard minus the training shard, $M/(t_g p_g) - M/(tp)$. The baselines rebuild the full model first, so they fetch everything except what they hold: DeepSpeed-Chat holds a 1/16 shard and fetches $15M/16 = 14.28$ GB; vanilla HybridFlow holds 1/8 and fetches $7M/8 = 13.33$ GB.

$$
V_{\text{DS-Chat}} = \tfrac{tpd-1}{tpd}M = 14.28\text{ GB},\quad V_{\text{HF-V}} = \tfrac{tp-1}{tp}M = 13.33\text{ GB},\quad V_{\text{HF}} = \tfrac{tp-t_g p_g}{t_g p_g\, tp}M = 5.71\text{ GB}
$$
*Volume each GPU must gather. DeepSpeed-Chat all-gathers across all 16 GPUs; vanilla HybridFlow (HF-V) within training TP and PP groups; HybridFlow only within micro DP groups, the gap between its training and generation shards.*

**Animation: Per-GPU resharding cost, Qwen2.5-7B, 16 GPUs (Table 2 formulas)**
1. Communication volume per GPU: HybridFlow moves 5.71 GB, 2.5x less than DeepSpeed-Chat's full all-gather (14.28 GB).
2. Peak parameter memory per GPU during the transition: the baselines materialize the full model (15.23 GB); HybridFlow peaks at the generation shard, M / t_g = 7.62 GB.
3. Redundant memory (training weights that must be kept separately during generation): M/tpd = 0.95 GB, M/tp = 1.90 GB, and zero for HybridFlow.

Transports in current frameworks (NeMo RL's refit guide lists them side by side):

- **Colocated**: CUDA IPC (inter-process communication) handles, which name a GPU buffer so another process on the same GPU can map it; the engine maps the trainer's GPU buffers without a network copy.
- **NCCL broadcast** of full tensors from trainer to every engine (NeMo RL's non-colocated default; SGLang's `init_weights_update_group` plus `update_weights_from_distributed`).
- **Shard-to-shard NCCL reshard**: each trainer rank sends only its shard and each engine rank receives only its own differently-parallelized shard. NeMo RL's profiling of large MoE models found the MoE FFN layers are 97% to 98% of the bytes.
- **Peer-to-peer RDMA**: Kimi k1.5 converts checkpoints to Hugging Face format (the standard checkpoint layout inference engines load) in shared memory and moves shards over RDMA with Mooncake (the transfer engine from Moonshot AI's serving platform).
- **Sparse deltas**: send only changed values, compressed, when the link is slow.

**A trillion-parameter case: Kimi K2's checkpoint engine.** K2 (1.04 trillion parameters, 32 billion active per token) trains colocated, and its report says a network file system is impractical at that scale. Instead, a *checkpoint engine* worker runs on every training node. To update, each one copies its node's local parameters from the training engine, then the **full** parameter set is broadcast across all checkpoint-engine workers, parameter by parameter in a pipeline so memory stays small, and each inference worker takes only the shard it needs. K2 reports a full parameter update in under 30 seconds. NeMo RL ships a comparable checkpoint-engine refit for non-colocated vLLM, moving weights with NIXL over UCX or RDMA.

That design deliberately sends more bytes than needed. A toy comparison: Qwen2.5-32B (65.5 GB in BF16) served by an engine that splits the model into 8 shards on 8 nodes. Shard-to-shard resharding delivers each node its 8.2 GB; a full broadcast delivers all 65.5 GB to every node, 8x the minimum (at 400 GB/s per node, 0.16 s versus 0.02 s of transfer). K2's report says broadcasting everything transfers several times more data than the optimal approach but fully decouples the training and inference engines, and in practice beats transfer-what-you-need because there is less synchronization and better use of the bandwidth. It is the same trade as HybridFlow's in reverse: fewer bytes and more coupling, or more bytes and simpler code.

> **warn:** Low-precision rollout halves the sync but changes the policy. Serving FP8 weights (1 byte per parameter) sends half the BF16 bytes, but every sync now runs a quantization step (a scale factor per tensor or per block of weights maps values into FP8's narrow range), and the engine samples from a rounded copy of the trainer's weights. That gap is a deliberate source of training-inference mismatch, the subject of lesson 8.

```
# trainer side (rank 0 of the weight-update group)
for name, tensor in gathered_hf_state_dict():      # full BF16 tensors
    dist.broadcast(tensor, src=0, group=update_group)

# engine side (SGLang), called by the controller
engine.init_weights_update_group(
    master_address=addr, master_port=port,
    rank_offset=1, world_size=1 + n_engine_ranks,
    group_name="weight_update_group", backend="nccl")
engine.update_weights_from_distributed(
    names=names, dtypes=dtypes, shapes=shapes,
    group_name="weight_update_group",
    flush_cache=True)   # drop KV/prefix cache built with old weights
```
*Sketch of a full-weight NCCL refit into SGLang. The engine method names and arguments are from SGLang's Engine class; the trainer loop is simplified.*

> **warn:** After new weights land, cached KV entries are wrong: they were computed by the old weights. SGLang's `update_weights_from_distributed` flushes the cache by default, and AReaL's interruptible workers discard KV caches and recompute them with the new weights before continuing unfinished sequences.

> **key:** Sync cost = bytes / bandwidth + resharding. The bytes are fixed by model size and precision; good systems avoid gathering the full model anywhere, send each rank only its shard, and keep the transfer off the critical path.

**Quiz:** Training uses TP 8, and generation could reuse TP 8 (the setting HybridFlow attributes to NeMo-Aligner). Why might a system still choose to reshard to TP 2 for generation, despite the transition cost?
A. TP 2 uses less weight-sync bandwidth across the network
B. Larger TP is not supported by vLLM
C. Resharding makes the weights smaller
D. Generation is memory-bound; fewer shards per replica means more independent replicas, each decoding a large batch, and HybridFlow measured 60.3% lower generation latency for 7B at TP 2

*Answer:* D. Generation is memory-bound; fewer shards per replica means more independent replicas, each decoding a large batch, and HybridFlow measured 60.3% lower generation latency for 7B at TP 2. With TP 8 a 7B model's decode steps are tiny per GPU and spend time on communication. Smaller TP gives 4x more independent replicas with large batches. HybridFlow found TP 2 best for 7B; going lower failed to help because at TP 1 the full weights leave less room per GPU for KV cache.

**Quiz:** A disaggregated run broadcasts a 70B BF16 model (140 GB) from one trainer rank over a single 400 Gb/s NIC every step. Roughly how long is the transfer at line rate, and what is the cheapest big improvement?
A. 0.35 s; nothing to improve
B. 2.8 s; send disjoint shards from many trainer ranks in parallel so many NICs carry the load
C. 28 s; switch to FP32 to avoid conversions
D. 280 s; checkpoint to shared storage instead

*Answer:* B. 2.8 s; send disjoint shards from many trainer ranks in parallel so many NICs carry the load. 140 GB at 50 GB/s is 2.8 s. The transfer is limited by one NIC. Sending shards from many trainer ranks in parallel (8 NICs gives 0.35 s), shard-to-shard resharding, or overlapping the sync with generation all help; FP32 doubles the bytes.

**Quiz:** Kimi K2 broadcasts the full parameter set to every checkpoint-engine worker, although each inference worker needs only a shard. Why accept several times more bytes?
A. Inference engines cannot accept shards, only whole checkpoints
B. Broadcasting compresses the weights, so it moves fewer bytes in the end
C. It decouples the trainer's and engine's sharding from each other, and the simpler pipelined broadcast used the bandwidth better than transfer-what-you-need
D. It is required for FP8 rollout

*Answer:* C. It decouples the trainer's and engine's sharding from each other, and the simpler pipelined broadcast used the bandwidth better than transfer-what-you-need. The report trades bytes for simplicity: each engine slices what it needs from a complete copy, so neither engine has to know the other's layout. It also says this beat the shard-exact approach in practice because of reduced synchronization overhead and higher bandwidth utilization, giving updates under 30 s for a 1T model.

## Lesson 7: Asynchronous RL: staleness, importance ratios and the speedup

Overlapping rollout and training breaks a simple assumption: that the data was sampled by the policy being trained. Three policies are in play, following AReaL's decoupled PPO and verl's rollout-correction docs:

- $\pi_{behav}$: the **behavior** policy, the weights the rollout engine actually sampled with (possibly several versions for one trajectory).
- $\pi_{prox}$: the **proximal** policy, a recent version that anchors the *trust region*: the band of ratios from $1-\epsilon$ to $1+\epsilon$ around it (the clip range $\epsilon$ is typically 0.2), inside which PPO's clip lets an update move each token's probability. Synchronous PPO and GRPO call this $\pi_{old}$.
- $\pi_\theta$: the policy being optimized now.

**Staleness** is how many optimizer steps separate the behavior policy from the current one.

Even "synchronous" training is slightly off-policy. DeepSeek-R1-Zero generated 8192 outputs per rollout and split them into 16 mini-batches of 512, training a single inner epoch (one pass over the 8192 outputs, one update per mini-batch): by the 16th mini-batch, the policy has taken 15 updates since the data was sampled. Another source is numerical: verl's docs list differences in precision (FP8, BF16) and backends (vLLM, SGLang, FSDP, Megatron) that make $\pi_{rollout}$ (verl's name for the behavior policy, as the rollout engine computes it) differ from the trainer's $\pi_{old}$ even with identical weights, and warn that ignoring this mismatch can lead to training collapse. Lesson 8 measures that gap and corrects it.

**Animation: Three schedules and the policy version behind each batch**
1. Synchronous: batch 1 is sampled by v0, then trained into v1, then synced. Staleness is 0, but each pool idles while the other works (128 s rollout, 128 s train, 4 s sync, as in lesson 4).
2. One-step overlap: while the trainer turns b1 into v1, the rollout pool samples b2 with v0. b2 is then trained into v2 although it came from v0: staleness 1. Both pools stay busy.
3. Fully async, AReaL style, in steady state: generation never stops and the trainer consumes batches made earlier. When new weights arrive, in-flight sequences pause, reload, recompute their KV cache and continue, so one trajectory can mix versions.

Systems bound staleness explicitly. NeMo RL's async GRPO tags each trajectory with the weight version that generated it; with `max_trajectory_age_steps: 1`, a trajectory from v10 may be used at training step 10 or 11 and is discarded at step 12. AReaL limits how far generation may run ahead: with policy version $i$, $N_r$ trajectories generated so far, training batch $B$ and maximum staleness $\eta$, the rollout controller only submits new requests while

$$
\left\lfloor \frac{N_r - 1}{B} \right\rfloor \le i + \eta \quad\Rightarrow\quad N_r \le (i + \eta + 1)\,B = (10 + 2 + 1)\times 512 = 6656
$$
*In words: the batch the newest trajectory falls into, floor((N_r - 1) / B) counting from 0, may be at most eta versions ahead of i, so N_r is at most (i + eta + 1) B. At i = 10, B = 512, eta = 2: at most 6656, 1536 (3 batches) beyond the 5120 consumed. eta = 0 is synchronous.*

The objective must account for staleness. AReaL uses a decoupled PPO objective: the clip is centered on the recent proximal policy, and a separate importance weight corrects from the behavior policy to the proximal one. In AReaL the proximal policy is simply the parameters before each update, so the trainer recomputes $\pi_{prox}$ logprobs on each batch.

Why keep a separate proximal policy at all? Hilton, Cobbe and Schulman (2021) pointed out that PPO's $\pi_{old}$ does two jobs. It is the policy that sampled the data, which the importance correction needs, and it is the anchor that limits how far one update moves, which only needs to be *some recent* policy. Fusing the two makes PPO sensitive to how the data was batched and how old it is. In their words, "it matters how old the proximal policy is, but it does not matter whether or not the proximal policy was used for sampling". Decoupling them lets stale data be reweighted while the trust region stays around a fresh policy.

Why a ratio corrects anything: *importance sampling*. To average a quantity $f$ under a policy $p$ using samples drawn from a different policy $q$, weight each sample by $p/q$: the average under $q$ of $(p/q) \cdot f$ is $\sum q \cdot (p/q) \cdot f = \sum p \cdot f$, which is the average under $p$. Tokens that $p$ likes more than $q$ did count more, and the average comes out as if $p$ had sampled. Engines return log-probabilities, so each ratio is computed as $e$ to the power of a difference of logprobs, $\exp(\log p - \log q)$. In the objective below, $a_t$ is token $t$, $s_t$ the prompt and the tokens before it, $\hat A_t$ the token's advantage and $\epsilon$ the clip range.

$$
J(\theta) = \mathbb{E}_{a_t \sim \pi_{behav}}\Big[\sum_t \frac{\pi_{prox}}{\pi_{behav}} \min\big(u_t \hat A_t,\ \mathrm{clip}(u_t, 1-\epsilon, 1+\epsilon)\hat A_t\big)\Big],\quad u_t = \frac{\pi_\theta(a_t\mid s_t)}{\pi_{prox}(a_t\mid s_t)}
$$
*AReaL equation 5. Each token's term is the importance weight pi_prox / pi_behav times PPO's clipped term, with u comparing the current and proximal policies. Naive PPO would instead clip the single ratio pi_theta / pi_behav, centering the trust region on the stale policy.*

**Animation: Four tokens from a stale trajectory, advantage +1, eps 0.2**
1. Each token has three logprobs: under the behavior policy that sampled it, the proximal policy (weights before this update) and the current policy.
2. w = exp(prox - behav) corrects for the policy having moved since sampling: 1.051, 0.905, 1.000, 1.492. AReaL does not clip it.
3. u = exp(theta - prox) is the trust-region ratio: 1.051, 1.350, 0.951, 1.105. Token 1 exceeds 1 + eps = 1.2, so with a positive advantage its term is clipped.
4. Decoupled terms w x min(u, clip(u)) for A = +1: 1.105, 1.086, 0.951, 1.649. Token 1 becomes 0.905 x 1.2; only token 1 loses its gradient.
5. Naive PPO clips exp(theta - behav) instead: 1.105, 1.200, 0.951, 1.200. Token 3 is now clipped too, although the current policy is only 10.5% above the proximal one on it.

**Predict:** Token 3 has logprobs -2.0 (behavior), -1.6 (proximal) and -1.5 (current). Naive PPO uses the ratio exp(-1.5 - (-2.0)) = 1.649. With advantage +1 and eps = 0.2, does naive PPO still push this token's probability up? Does the decoupled objective?

*Answer:* Naive PPO: the ratio 1.649 exceeds 1.2, so the clipped term wins and the token contributes a constant 1.2 with **no gradient**. The policy is held near a stale version it has already moved past. Decoupled: $w = e^{0.4} = 1.492$ reweights the sample, and $u = e^{0.1} = 1.105$ is inside $[0.8, 1.2]$, so the term is $1.492 \times 1.105 = 1.649$ and still has a gradient. The trust region is measured from where the policy is now, not from where it was when the data was sampled.

What does it buy? Reported results, each on its authors' own setup:

- **AReaL**: up to 2.77x less end-to-end training time than synchronous systems on the same GPUs, with matched or better accuracy on math and code (models up to 32B, max staleness 4 for code and 8 for math).
- **Asynchronous RLHF** (Noukhovitch et al., ICLR 2025): a Llama 3.1 8B chatbot trained about 40% faster than a synchronous run with matching final performance; online DPO (direct preference optimization), which trains on pairs of responses marked better and worse instead of on scalar rewards, with online meaning the pairs are fresh samples from the current policy, was the most robust to off-policy data among the methods tested.
- **verl's fully async recipe** ([docs](https://github.com/verl-project/verl-recipe/tree/main/fully_async_policy), now in the verl-recipe repository) reports 2.35x to 2.67x for Qwen2.5-7B on 128 GPUs, combining staleness control, streaming and partial rollout.

Two newer designs show how far disaggregation goes. **StreamRL** (Zhong et al., 2025) is disaggregated from the start. *Stream generation* sends each sample to the trainer as soon as it finishes, so training starts once it has enough samples to fill its GPUs. For the long tail, a small fine-tuned *ranker* model predicts which prompts will produce long outputs (it recalls the top 20% longest with nearly 90% accuracy), and those go to dedicated instances with small batches, where each token decodes faster; regular samples share large batches. Separate pools also allow different GPUs: the paper notes an H20 has more memory bandwidth than an H800 for about 35% of the cost. Reported: up to 2.66x throughput, and up to 1.33x cost-effectiveness across datacenters.

**LlamaRL** (Meta, 2025) is a single-controller framework on native PyTorch that moves generation to its own GPUs, trains asynchronously with 1 to n steps of delay corrected by an importance-weighted objective (AIPO), and syncs weights GPU to GPU over NVLink and InfiniBand in about 2 seconds for terabyte-scale models. Reported: up to 10.7x speedup over DeepSpeed-Chat-like systems for a 405B policy.

How big should each pool be? Use lesson 4's model: one step needs $W_r$ = 6144 GPU-seconds of rollout and $W_t$ = 2048 of training on 64 GPUs. With $x$ rollout GPUs and $64 - x$ trainer GPUs running overlapped, the step takes as long as the slower pool, $\max(W_r/x,\ W_t/(64-x))$, which is smallest when both are equal: $x = 64\,W_r/(W_r+W_t) = 48$, a 128 s step. In throughput terms, if a rollout GPU produces $g$ tokens per second and a trainer GPU consumes $h$, the rollout share of GPUs is $h/(g+h)$. Responses lengthen during reasoning RL, so $W_r$ grows and a fixed split drifts out of balance, which is why StreamRL rescales its generation pool.

**Animation: Sizing the rollout pool on 64 GPUs (simplified model)**
1. With 6144 and 2048 GPU-seconds the curves cross at 48 rollout GPUs, AReaL's 75/25 split: both pools take 128 s and neither waits.
2. Responses get 1.5x longer (Wr = 9216). At 48 rollout GPUs the step is now 192 s while the trainer idles a third of it; the new balance point is about 52 GPUs and 176 s.
3. Simplified: both pools scale linearly and switching costs are ignored. Real decode throughput per GPU drops as each GPU's batch shrinks (lesson 4's last tip).

> **warn:** Staleness is a dial, not a free lunch. Too tight a bound and the system stalls behind long trajectories again (AReaL notes small eta slows generation and recommends a large one); too loose and updates use data from much older policies, which prior work shows can degrade learning. Importance weights can also explode for tokens the behavior policy found unlikely, which is why verl truncates or rejects extreme ratios (lesson 8).

> **key:** Asynchrony converts idle GPU time into staleness. Every async system pairs a staleness bound (versions tracked per trajectory) with an objective that knows which policy sampled each token: an importance weight from behavior to proximal policy, and a trust region around a recent policy.

**Quiz:** NeMo RL async GRPO runs with max_trajectory_age_steps: 1. A trajectory was generated with weights v10. At which training steps can it be used?
A. Steps 10 and 11; at step 12 it is discarded
B. Only step 10
C. Steps 9, 10 and 11
D. Any step, as long as importance sampling correction is on

*Answer:* A. Steps 10 and 11; at step 12 it is discarded. The docs' own example: a trajectory generated with v10 can be used for training steps v10 or v11, and at step v12 it is too old and is discarded. Importance correction handles the remaining mismatch; it does not remove the age limit.

**Quiz:** In an async system, the rollout engine returns its own token logprobs. A developer uses them directly as pi_old in a standard PPO loss and skips recomputing anything on the trainer. Which problem does verl's rollout-correction doc warn about?
A. None: rollout logprobs are always identical to trainer logprobs
B. The KL penalty becomes negative
C. It silently assumes pi_rollout equals pi_old, but precision and backend differences (and staleness) make them differ, which can destabilize training
D. Rollout logprobs are in base 2 instead of base e

*Answer:* C. It silently assumes pi_rollout equals pi_old, but precision and backend differences (and staleness) make them differ, which can destabilize training. verl calls this a common implementation mistake: treating the rollout policy as the PPO anchor without accounting for the gap between pi_rollout and pi_old. Its fixes are a decoupled mode with an importance weight from rollout to old policy, or a bypass mode that uses the rollout policy as the anchor explicitly.

**Quiz:** Your synchronous colocated run spends 80% of each step in rollout, and one response in each batch runs to the 32k cap. Which plan addresses the root cause with the least algorithmic risk first?
A. Fully async with staleness 16 and no importance correction
B. Add training GPUs
C. Partial rollouts or a one-step overlap with bounded staleness and decoupled importance weights, then measure accuracy against a synchronous baseline
D. Lower the cap to 2k tokens

*Answer:* C. Partial rollouts or a one-step overlap with bounded staleness and decoupled importance weights, then measure accuracy against a synchronous baseline. The root cause is waiting on the long tail. Partial rollouts or a small, bounded staleness keep GPUs busy while keeping data nearly on-policy, and the decoupled objective corrects what remains. Large unbounded staleness risks learning quality; more trainers do not touch rollout; a tight cap truncates real reasoning.

**Quiz:** A disaggregated async run uses 48 rollout and 16 trainer GPUs. Over training, average response length doubles while training cost per step only rises 10%. What happens, and what is the fix?
A. Nothing changes: asynchrony hides any imbalance
B. The rollout pool becomes the bottleneck and the trainer waits for data; move GPUs from training to rollout (or scale rollout out), as StreamRL does elastically
C. The trainer becomes the bottleneck; add trainer GPUs
D. Staleness drops to zero, so the importance weights can be turned off

*Answer:* B. The rollout pool becomes the bottleneck and the trainer waits for data; move GPUs from training to rollout (or scale rollout out), as StreamRL does elastically. Overlap only hides the faster pool. Rollout work roughly doubles, so W_r/x grows past W_t/(64-x) and the trainer idles. The balanced split is x = 64 W_r/(W_r + W_t), which moves toward rollout as W_r grows; StreamRL monitors both stage times and scales generation out when it falls behind.

## Lesson 8: Training-inference mismatch: same weights, different logprobs

Weight sync just finished, so engine and trainer hold bit-identical weights. The engine samples a token and reports its logprob as -4.00. The trainer recomputes it for the loss and gets -3.00. Both are correct programs. The root is numerical (the deterministic-inference course goes deeper): floating-point addition is not associative, and kernels pick reduction orders from tensor shapes, so the same input in a different batch gives different bits (Thinking Machines sampled one prompt 1000 times at temperature 0 and got 80 distinct completions). RL adds a bigger gap: the sampler and the trainer are different programs.

Sources of mismatch, all with identical weights:

- **Different kernels and reduction orders**: vLLM or SGLang versus Megatron or FSDP, plus the serving engine's batch-dependent numerics.
- **Precision**: an FP8 rollout engine samples from a rounded copy of a BF16 trainer.
- **MoE routing**: a router picks its top-k experts by comparing scores, so a tiny numeric difference can switch which experts run. On Qwen3-30B-A3B the R3 paper measured about 10% of router decisions differing between training and inference, and 94% of tokens using a different expert in at least one layer.

Staleness from lesson 7 adds a further gap on top. To the trainer they all look the same: the behavior policy is not the policy it recomputes.

Why it bites: the trainer's PPO ratio assumes the data came from its own $\pi_{old}$, so a mismatch is an off-policy gap that nothing corrects, the "common implementation mistake" verl's docs name. Thinking Machines show it end to end on an RLVR run (the blog's Qwen 2.5-VL 8B run, 4096-token rollouts): without an off-policy correction the reward collapses, with a loss spike around step 318 and a matching spike in sampler-trainer KL. With an importance-weight correction training proceeds smoothly, and with bitwise-identical sampler and trainer (batch-invariant kernels) the KL stays exactly 0.

Measure it before fixing it. Return the engine's per-token logprob with every sample, recompute it on the trainer, and log the gap. NeMo RL logs `token_mult_prob_error`, the mean of $e^{|\Delta|}$ over tokens, which should sit near 1: its guide says a steep upward trend past about 1 to 2% usually means a problem with how weights are updated, and spikes suggest an engine bug or a buggy refit. It also logs `gen_kl_error`, the KL from generation to policy, which it reports is empirically about 1e-3, treating values below 1e-3 as acceptable and spikes above it as worth investigating. verl's rollout correction has a metrics-only mode logging `rollout_corr/kl`, `rollout_corr/log_ppl_abs_diff` and `rollout_corr/chi2_token`.

$$
\rho_t = \frac{\pi_{train}(a_t \mid s_t)}{\pi_{roll}(a_t \mid s_t)} = e^{\,\log\pi_{train} - \log\pi_{roll}},\qquad \text{mult error} = \frac{1}{n}\sum_t e^{|\log\pi_{train} - \log\pi_{roll}|},\qquad k_3 = \frac{1}{n}\sum_t \big(\rho_t - \log\rho_t - 1\big)
$$
*rho is the per-token importance ratio from rollout to trainer. k3 is Schulman's KL estimator: every term is at least 0, and its average equals the KL from the rollout to the trainer distribution in expectation.*

**Animation: Five tokens: engine versus trainer logprobs**
1. Same weights, two programs. The gaps are exaggerated for the toy; real dense-model gaps give a mult error near 1.01.
2. ratio = exp(trainer - engine): 0.980, 1.051, 1.350, 2.718, 0.407. Token 3 is e times likelier under the trainer; token 4 is 0.41 times as likely.
3. Truncated importance sampling caps each weight at C = 2: only token 3 changes. Every token still contributes, with bounded variance and some bias.
4. Rejection (masking) with the band [0.5, 2] drops tokens 3 and 4 from the loss instead. Fewer samples, but no token outside the band can steer the update.

```
import math
roll  = [-0.10, -2.30, -0.70, -4.00, -1.20]  # engine logprobs
train = [-0.12, -2.25, -0.40, -3.00, -2.10]  # trainer, same weights
rho = [math.exp(t - r) for r, t in zip(roll, train)]
print("ratio", [round(x, 3) for x in rho])
print("TIS  ", [round(min(x, 2.0), 3) for x in rho])          # cap C = 2
print("keep ", [0.5 <= x <= 2.0 for x in rho])                # reject band
print("mult error", round(sum(math.exp(abs(t - r))
      for r, t in zip(roll, train)) / 5, 3))
print("k3 KL", round(sum(x - math.log(x) - 1 for x in rho) / 5, 4))
print("k1 KL", round(sum(r - t for r, t in zip(roll, train)) / 5, 4))
```
*Runs as is. Output: ratio [0.98, 1.051, 1.35, 2.718, 0.407], TIS [0.98, 1.051, 1.35, 2.0, 0.407], keep [True, True, True, False, False], mult error 1.72, k3 KL 0.2152, k1 KL -0.086. A negative k1 on five tokens shows its variance: k1 is unbiased but can go below zero, while k3 is also unbiased, never negative and lower-variance when the two policies are close.*

The fixes, roughly from cheapest to most thorough:

1. **Truncated importance sampling (TIS)**: weight each token by $\min(\rho_t, C)$. verl's docs use $C = 2$ as the example and give 1.5 to 5 as typical for token level. Token-level weights are low-variance but biased when the gap is large.
2. **Masked importance sampling or rejection**: drop tokens or whole sequences whose ratio leaves a band. A sequence ratio is the product of its token ratios, so verl also offers a *geometric-mean* filter, $(\prod_t \rho_t)^{1/T}$, with tight bounds such as 0.999 to 1.001.
3. **Sequence-level ratios** (GSPO, taught in the grpo-rlvr course), motivated by MoE instability.
4. **Remove the cause**: router replay for MoE (below), batch-invariant kernels for a bitwise match, or FP16 instead of BF16 on both sides, which [Qi et al. (2025)](https://arxiv.org/abs/2510.26788) report largely eliminates the mismatch.

In verl these are presets of one rollout-correction module, in decoupled (three-policy) or bypass mode.

**Animation: Why long sequences need a per-token (geometric) test**
1. With a 1% average gap per token, the sequence ratio passes 2 at 70 tokens and reaches about 20,959 at 1000. A sequence cap would reject every long chain of thought.
2. Even a 0.2% gap crosses 2 at about 347 tokens. The geometric mean stays at r for any length, so its bounds can be tight and fair to long answers.
3. A trainer that finds tokens 1% less likely shrinks the product toward 0 just as fast, so a lower bound such as 0.5 has the same length trap.

**Router replay (R3)** removes the MoE part at the source. The engine records, for every token and MoE layer, which experts it routed to, and returns them with the sample. In the trainer's logprob and training forward passes, each router uses that recorded top-k as its mask but still computes the softmax gate weights from its own router logits, so gradients keep flowing into the router. Routing masks for a shared prefix are identical, so they can be cached alongside the prefix KV cache, which keeps multi-turn rollouts cheap. The paper reports only a 3.45% end-to-end throughput cost. NeMo RL asks vLLM for the experts with `enable_return_routed_experts=True` and requires prefix caching to stay on. Do not confuse R3 with the *Routing Replay* the GSPO paper used (grpo-rlvr course): that one reuses the trainer's routing from the logprob pass in the update, to cancel routing changes caused by updates. R3 replays the engine's routing in both trainer passes, so it also removes the engine-versus-trainer gap.

$$
g^{replay}_i = \frac{I^{infer}_i \, e^{s^{train}_i}}{\sum_{j=1}^{M} I^{infer}_j \, e^{s^{train}_j}}, \qquad y^{replay} = \sum_{i=1}^{M} g^{replay}_i \, E_i(x^{train})
$$
*R3, equations 9 and 10. I^infer is the 0/1 mask of the K experts the engine chose, s^train the trainer's router logits, E_i the i-th of M experts. The mask comes from inference; the weights and gradients come from training.*

**Animation: Training-inference KL with and without router replay**
1. R3 paper: estimated token KL of 15.35e-4 for Qwen3-30B-A3B versus 6.4e-4 for dense Qwen3-8B. Replay brings the MoE model to 7.5e-4, near the dense one.
2. NeMo RL's Nemotron-3.5 recipe, a different model and metric (gen_kl_error): 8.6e-4 without replay, 3.7e-4 with it. Compare bars within each source only.

Averages hide the damage, which comes from rare tokens. NeMo RL's guide shows one token that vLLM gave a logprob near -5 and the trainer near -15: a 10-nat gap, a ratio of $e^{-10} = 4.5 \times 10^{-5}$. With the $k_3$ estimator that single token contributes about 9 to the generation-side KL and about 22,015 to the policy-side KL, dominating every average. Without router replay, in NeMo RL's Nemotron recipe, 0 to 2 tokens per step disagreed by 10 to 31 nats and spiked the mean `token_mult_prob_error` to 1e6 to 3e9 on about 20% of steps; with replay it stayed near 1.010.

> **warn:** "Same checkpoint" does not mean on-policy. Two engines with identical weights are two different policies at the level of logprobs, and the gap grows with FP8 rollout, MoE routing and long sequences. Treat the rollout engine as a behavior policy and log the gap every step.

> **key:** Log engine and trainer logprobs per token; watch mult error and KL; correct with truncation or masking (geometric for long sequences); remove the causes you can, with router replay for MoE and batch-invariant kernels when a bitwise match is worth the speed.

**Quiz:** A run with FP8 rollout and a BF16 trainer collapses after about 300 steps; the same run with BF16 rollout does not. What should you do first?
A. Raise the learning rate so the policy moves past the noise
B. Switch the trainer to FP8 so both sides match exactly
C. Increase the clip range epsilon
D. Log per-token engine and trainer logprobs (mult error, KL), then add a rollout correction such as token-level TIS or masking

*Answer:* D. Log per-token engine and trainer logprobs (mult error, KL), then add a rollout correction such as token-level TIS or masking. FP8 rollout makes the behavior policy a rounded copy of the trainer's, an uncorrected off-policy gap that can grow until training collapses, as in the Thinking Machines run. Measure the gap first; then truncate or mask extreme ratios. A trainer in FP8 does not make the two programs bitwise equal, and a wider clip range lets more of the mismatch through.

**Quiz:** An MoE policy shows a few tokens per step with 10+ nat gaps between engine and trainer, while dense models trained on the same stack do not. Which fix targets the cause?
A. Router replay: record the engine's routed experts and use them as the trainer's top-k mask
B. A larger TIS cap
C. Longer responses
D. More reference-model KL

*Answer:* A. Router replay: record the engine's routed experts and use them as the trainer's top-k mask. Different expert choices mean the two sides ran different sub-networks for that token, which produces gaps far beyond rounding noise. Replay makes the trainer use the experts the engine actually used, while gate weights still come from training logits. Truncation only limits the damage of each bad token.

**Quiz:** A rejection filter drops sequences whose ratio product leaves [0.5, 2]. Per-token gaps are tiny, but the run stops learning from long answers. Why, and what helps?
A. Long answers are wrong more often
B. The product of many near-1 ratios drifts past the bounds as length grows; use the geometric-mean ratio with tight bounds
C. The filter only looks at the first token
D. Rejection needs FP32 logprobs

*Answer:* B. The product of many near-1 ratios drifts past the bounds as length grows; use the geometric-mean ratio with tight bounds. A sequence ratio is a product over tokens, so a 1% average gap compounds to about 2.7x at 100 tokens. Long sequences get rejected for being long, not for being off-policy. The geometric mean normalizes by length, so the same per-token gap scores the same at any length.

## Lesson 9: Multi-turn agentic rollouts: tools, servers and token-in, token-out

So far a rollout was one long generation. An agentic rollout interleaves generation with tools: the model writes 600 tokens and a code call, a sandbox runs it for 8 seconds, the output is appended, the model writes again. While the sandbox runs, that trajectory has nothing for the GPU. The agentic-rl-environments course covers what the environment does and how the loss treats tool text; this lesson covers the infrastructure that keeps GPUs busy and the token ids exact.

A toy model, generated by a seeded script: 16 trajectories, 3 turns each. Each turn decodes 150 to 1500 tokens at 20 ms per step (3 to 30 s), and after turns 1 and 2 a tool call takes 1 to 20 s. As in lesson 3, decode step time is assumed not to depend on how many sequences run. Two schedulers:

- **Batch per turn**: decode turn 1 for all 16, wait for the slowest, run all tool calls, wait for the slowest, and so on.
- **Independent coroutines**: each trajectory runs its own loop against an inference server with continuous batching, which takes any sequence that is ready.

**Predict:** Under batch per turn the turns take 30, 27 and 29 s of decoding and the tool phases 19 and 20 s. The longest single trajectory needs 87 s end to end. How long does each scheduler take, and how busy is the GPU?

*Answer:* Batch per turn: 30 + 19 + 27 + 20 + 29 = **125 s**, and the GPU decodes for 86 s of it, **68.8%**; during each tool phase no sequence is decoding. Independent coroutines: every trajectory proceeds as soon as its own tool returns, so the batch ends when the longest trajectory does, **87 s**, 30% sooner, and some sequence is almost always decoding.

**Animation: Three of the 16 trajectories under both schedulers (toy model)**
1. Batch per turn: each turn starts only when every trajectory's previous step is done. Gaps are waiting; during tool phases the GPU has nothing to decode (125 s, 68.8% busy).
2. Independent coroutines: each trajectory alternates on its own clock. Trajectory 11 finishes at 33 s; the batch ends at 87 s and the GPU almost always has someone to decode.

```
import asyncio, random, time
random.seed(7)
N, TURNS, SCALE = 16, 3, 0.01   # 1 simulated second = 10 ms
dec = [[round(random.randint(150, 1500) * 0.02) for _ in range(TURNS)] for _ in range(N)]
tool = [[random.randint(1, 20) for _ in range(TURNS - 1)] for _ in range(N)]

async def generate(i, k):        # server call; continuous batching assumed
    await asyncio.sleep(dec[i][k] * SCALE)

async def run_tool(i, k):        # sandbox or web call, no GPU
    await asyncio.sleep(tool[i][k] * SCALE)

async def batch_per_turn():
    for k in range(TURNS):
        await asyncio.gather(*(generate(i, k) for i in range(N)))
        if k < TURNS - 1:
            await asyncio.gather(*(run_tool(i, k) for i in range(N)))

async def agent_loop(i):         # one coroutine per trajectory
    for k in range(TURNS):
        await generate(i, k)
        if k < TURNS - 1:
            await run_tool(i, k)

async def independent():
    await asyncio.gather(*(agent_loop(i) for i in range(N)))

for name, fn in [("batch per turn", batch_per_turn), ("independent", independent)]:
    t0 = time.perf_counter(); asyncio.run(fn())
    print(f"{name}: {(time.perf_counter() - t0) / SCALE:.0f} simulated s")
```
*Runs as is with Python's asyncio, time scaled so 1 simulated second is 10 ms. Output: batch per turn: 126 simulated s, independent: 88 simulated s (the extra second is event-loop overhead over the model's 125 and 87).*

Real systems split this into **clients and servers**. Agent loops are clients: cheap CPU coroutines that call tools and keep the conversation. Inference engines are servers. In verl, an `AgentLoop` per prompt calls `LLMServerClient.generate`, which sends the first turn to the server with the fewest requests and every later turn of the same request id to the *same* server (a sticky session). Stickiness matters because that server already holds the conversation's prefix in its KV cache, so with prefix caching only the new tool output and the next turn need prefill (the paged-attention-prefix-caching course explains the cache). [Agent Lightning](https://arxiv.org/abs/2508.03680) goes further: the trainer exposes an OpenAI-like endpoint per task, and the agent runs anywhere, without GPUs, while the endpoint still records the token ids the trainer needs.

**Animation: Server-based rollout for agents**
1. Turn 1 of conversation 7 goes to the least-loaded server. Server 1 now holds its prefix in KV cache.
2. Turn 2 of conversation 7 returns to server 1 (sticky), so only the tool output and new tokens need prefill. Other conversations keep server 2 busy.
3. Tools run in their own pools. Kimi K2 deploys heavy environments as dedicated services that scale independently and runs many concurrent rollouts to hide slow interactions.
4. Finished trajectories go to the trainer as exact token ids with a loss mask. Long ones can be paused and resumed in the next iteration (K2 uses partial rollouts here too).

**Token-in, token-out.** Most agent frameworks call an LLM through a chat API: messages in, text out. That is fine for serving and wrong for training. verl's agent-loop docs report that the token ids from re-applying the chat template to the final messages may not equal the ids actually sampled, for two reasons. A tool parser rewrites content: it lifts the text inside `<tool_call>` tags into a structured field, and encoding the edited message does not reproduce the original tokens. And decode then encode is not reversible: in the Agent-R1 report verl links, the model sampled `<`, `think`, `>` as three tokens and re-encoding the text produced `<th`, `ink`, `>`. The trainer would then compute logprobs for tokens the policy never sampled. verl observed that applying the chat template to the final history kept PPO from converging even in single-turn training, so its servers take prompt token ids and return response token ids.

**Animation: One trajectory as the trainer must see it (toy tokens and ids)**
1. Prompt, a tool call, the tool's output, then the answer: one sequence. The ids are invented for the toy.
2. Each token has an author. Prompt and tool output were written by the environment; the rest was sampled by the policy.
3. The loss mask is 1 on sampled tokens and 0 on prompt and tool tokens (verl's response_mask). The model still reads tool tokens as context.
4. The model sampled "1" then "2" (ids 16, 17). Re-encoding the text could produce a single token "12" instead: every later position shifts and the trainer scores a token the policy never chose.

Tool tokens get mask 0 because the policy did not choose them: training on them would push the model to predict tool output instead of improving its own actions (the agentic-rl-environments course, lesson 2, goes deeper). Here the point is plumbing: the client keeps prompt ids, response ids and a response mask in step with what the server returned, turn by turn, along with the engine's logprobs for each sampled token. Those logprobs are the behavior policy for lesson 8's corrections, and they matter more in multi-turn runs, where a trajectory can span many minutes, partial rollouts and weight versions.

> **key:** Agentic rollouts move the bottleneck from decode length to tool latency. Run each trajectory as its own coroutine against continuous-batching servers, route a conversation's turns to the same server, scale tools as separate services, and pass exact token ids and logprobs to the trainer.

> **warn:** A common misconception is that storing the chat transcript is enough, because the trainer can tokenize it again. Tokenizing is not the inverse of sampling: the policy may have sampled a non-canonical split, and tool parsers edit messages. Train on the ids the engine returned.

**Quiz:** A multi-turn trainer stores each conversation as chat messages and re-applies the chat template to build training tokens. Why can this silently make training off-policy?
A. The chat template adds a system prompt, which doubles the loss
B. The re-encoded ids can differ from the sampled ids (parser edits, non-canonical splits, special tokens), so the loss scores tokens the policy never produced
C. Chat templates cannot represent tool calls
D. Re-tokenizing is too slow for training

*Answer:* B. The re-encoded ids can differ from the sampled ids (parser edits, non-canonical splits, special tokens), so the loss scores tokens the policy never produced. The gradient should raise or lower the probability of choices the policy actually made. If the ids differ, logprobs and masks refer to a different sequence, and the importance ratios compare two policies on tokens neither sampled. verl saw PPO fail to converge this way, hence token-in, token-out APIs.

**Quiz:** In the toy model, tool waits grow from 1 to 20 s to 10 to 60 s. Which change keeps the inference GPUs busiest?
A. Batch per turn with a larger batch
B. A tighter maximum response length
C. Move tools onto the GPU servers
D. Run many more concurrent trajectories as independent coroutines, so some are always decoding while others wait on tools

*Answer:* D. Run many more concurrent trajectories as independent coroutines, so some are always decoding while others wait on tools. With independent loops, GPU idleness comes only from too few trajectories being ready to decode. More concurrent trajectories fill the gaps, which is what Kimi K2 does with a large number of concurrent rollouts; batch per turn keeps a global idle phase for every tool round.

## Sources

- [Sheng et al., HybridFlow: A Flexible and Efficient RLHF Framework (EuroSys 2025, verl)](https://arxiv.org/abs/2409.19256)
- [Hu et al., OpenRLHF: An Easy-to-use, Scalable and High-performance RLHF Framework](https://arxiv.org/abs/2405.11143)
- [Yao et al., DeepSpeed-Chat: Easy, Fast and Affordable RLHF Training](https://arxiv.org/abs/2308.01320)
- [Shen et al., NeMo-Aligner: Scalable Toolkit for Efficient Model Alignment (COLM 2024)](https://arxiv.org/abs/2405.01481)
- [Fu et al., AReaL: A Large-Scale Asynchronous RL System for Language Reasoning](https://arxiv.org/abs/2505.24298)
- [Kimi Team, Kimi k1.5: Scaling Reinforcement Learning with LLMs (Section 2.6)](https://arxiv.org/abs/2501.12599)
- [DeepSeek-AI, DeepSeek-R1 (Supplementary B.1, RL infrastructure)](https://arxiv.org/abs/2501.12948)
- [Noukhovitch et al., Asynchronous RLHF: Faster and More Efficient Off-Policy RL (ICLR 2025)](https://arxiv.org/abs/2410.18252)
- [NeMo RL: Design and Philosophy](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/design-docs/design-and-philosophy.md)
- [NeMo RL: Weight Refit, Choosing a Transport](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/refit.md)
- [NeMo RL: Train with Async GRPO](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/async-grpo.md)
- [verl: Rollout Correction (training-inference mismatch)](https://github.com/verl-project/verl/blob/main/docs/algo/rollout_corr.md)
- [Ray docs: Placement Groups](https://docs.ray.io/en/latest/ray-core/scheduling/placement-group.html)
- [NeMo RL: Sequence Packing and Dynamic Batching](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/design-docs/sequence-packing-and-dynamic-batching.md)
- [verl: Mathematical Formulations of Rollout Correction Methods](https://github.com/verl-project/verl/blob/main/docs/algo/rollout_corr_math.md)
- [NeMo RL: GRPO guide (mismatch metrics and loss normalization)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/grpo.md)
- [NeMo RL: Router Replay](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/router-replay.md)
- [Ma et al., Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers (R3)](https://arxiv.org/abs/2510.11370)
- [He and Thinking Machines Lab, Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)
- [Hilton, Cobbe and Schulman, Batch size-invariance for policy optimization](https://arxiv.org/abs/2110.00641)
- [Kimi Team, Kimi K2: Open Agentic Intelligence (Section 3.3, RL infrastructure)](https://arxiv.org/abs/2507.20534)
- [Zhong et al., StreamRL: Scalable, Heterogeneous, and Elastic RL for LLMs with Disaggregated Stream Generation](https://arxiv.org/abs/2504.15930)
- [Meta GenAI, LlamaRL: A Distributed Asynchronous RL Framework for Large-scale LLM Training](https://arxiv.org/abs/2505.24034)
- [verl: Agent Loop (server-based rollout, token-in token-out)](https://github.com/verl-project/verl/blob/main/docs/advance/agent_loop.rst)
