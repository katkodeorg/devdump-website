# slime: RL post-training with Megatron and SGLang

How THUDM's slime wires Megatron, SGLang and a Data Buffer into one RL loop: placement, weight sync, FP8 rollout, custom rollouts, the loss, async, mismatch fixes, launch and recovery.

LLMs and training · Advanced · 10 lessons · about 128 minutes · https://devdump.katkode.com/courses/slime

Why it matters: slime is one concrete RL infra stack.

Prerequisites: [RL post-training infrastructure at scale](https://devdump.katkode.com/courses/rl-infra-at-scale.md)

## What you will learn

- Explain the roles of slime's training, rollout and Data Buffer modules and trace one train.py round
- Choose colocated or separate GPU pools and describe how weights reach SGLang over CUDA IPC, NCCL or disk
- Explain how slime builds and refreshes FP8 rollout weights and compute the KV-cache capacity they free
- Plug agentic logic in with custom generate and reward functions and reason about dynamic sampling
- Trace a batch from reward normalization to the clipped loss and choose estimator, KL and reduction flags
- Compute round-time bounds for fully async rollout and the batch math of an example launch script
- Choose among TIS, IcePop, R3 and score centering and read the mismatch metrics they log
- Evaluate, monitor, checkpoint and resume a long slime run after a training failure

## Lesson 1: Three modules, one loop: how slime is laid out

From the RL infrastructure course you know the generic loop: an inference engine generates rollouts, a reward scores them, a trainer updates the policy, and new weights go back to the inference engine. **slime** is THUDM's open-source framework that implements that loop with **Megatron-LM** for training and **SGLang** for rollout. THUDM is the GitHub name of Tsinghua University's Knowledge Engineering Group and data mining lab, the group behind the GLM family of large language models, now released by Zhipu AI (Z.ai). slime's README lists it as the RL framework behind the GLM releases from GLM-4.5 onward.

This course is about slime's concrete design: which module owns what, how GPUs are placed, how weights move, where you plug in your own code, and how to launch a run.

The two engines in one line each. **Megatron-LM** is NVIDIA's library for training very large transformers: it splits one model across many GPUs (the splitting schemes are named in lesson 3), including mixture of experts (MoE) models, whose feed-forward layer is many separate expert networks of which a small learned router picks a few for each token. **SGLang** is an open-source inference server for large language models: it takes prompts over HTTP and generates text fast. Its main memory cost besides the weights is the **KV cache**: the attention keys and values of every token already processed, kept so each new token does not recompute them. The more GPU memory the KV cache gets, the more requests SGLang can decode at once.

The slime team's launch blog argues against a common pattern: one RL framework for plain math, a fork for multi-turn tool calling, another for fully async rollout, another for agents. Forks drift apart and bug fixes have to be cherry-picked. slime's answer is to keep one training entrypoint and one data path, and to make **data generation** the customizable part.

The README describes three modules:

- **training (Megatron)**: the main training process. Reads data from the Data Buffer and syncs parameters to rollout after training.
- **rollout (SGLang + router)**: generates new data, including rewards and verifier outputs, and stores it in the Data Buffer.
- **Data Buffer**: a bridge that manages prompt initialization, custom data and the rollout generation methods.

Underneath, every process runs on **Ray**, an open-source Python framework for distributed computing. Ray starts long-lived workers called actors on chosen GPUs of a cluster, lets one driver script call methods on them, and keeps large results in its object store, a shared store from which other workers fetch the data through a small handle called an object reference. In slime the Megatron training workers are Ray actors, and in reinforcement learning the model being trained is also called the actor (it acts by generating tokens).

**Animation: The three slime modules in one training round**
1. Three modules: training (Megatron), rollout (SGLang engines behind a router) and the Data Buffer that bridges them. A single driver script, train.py, runs the loop on Ray.
2. Step 1: the driver asks for rollout number rollout_id. The Data Buffer hands prompt groups to the rollout code, which sends HTTP requests to one router endpoint; the router spreads them over SGLang servers.
3. Step 2: finished responses are scored by the reward function (a built-in --rm-type, rm for reward model, or your --custom-rm-path) and stored as groups of n samples per prompt.
4. Step 3: the Megatron actor reads the batch, recomputes log probs, computes advantages and the loss, and takes optimizer steps. Lesson 6 opens this box.
5. Step 4: the trainer pushes its new weights into the SGLang engines so the next rollout samples from the updated policy. Then the loop repeats.

Two properties make this design work. First, SGLang runs in **server mode**: slime launches real SGLang HTTP servers and puts a router in front of them (a small load balancer that forwards each request to one of the servers), so rollout code (or an external agent environment) only talks to one HTTP endpoint. Second, both engines are used **natively**: slime passes their own arguments straight through instead of wrapping them in a new config language.

Arguments therefore come in three groups:

1. **Megatron arguments**, read directly, for example `--tensor-model-parallel-size 2`.
2. **SGLang arguments**, passed through with a `--sglang-` prefix: `--mem-fraction-static` (the fraction of GPU memory SGLang reserves up front for its weights and its KV cache pool) becomes `--sglang-mem-fraction-static`. Router arguments similarly take a `--router-` prefix.
3. **slime-specific arguments**, defined in `slime/utils/arguments.py`, such as `--rollout-batch-size` or `--colocate`.

Two checkpoint flags appear in every launch. `--hf-checkpoint` points to the model in **Hugging Face (HF) format**, the standard layout of config, tokenizer and weight files used on the Hugging Face model hub; this is what SGLang loads. Megatron cannot read that format, so training loads a converted copy in Megatron's **torch_dist** format, which is built on PyTorch's distributed checkpointing: every GPU writes and reads only its own shard, and the shards can be re-split when the number of GPUs changes. Lesson 9 shows the conversion.

**Animation: The train.py loop, simplified**
1. Before the first rollout, the actor pushes its Megatron weights to SGLang, so --hf-checkpoint need not hold the latest trained weights. It initializes SGLang and, for quantized rollout, supplies the quantization config used at every sync (lesson 4).
2. Rollout: the RolloutManager runs the rollout function and returns a Ray reference to the generated, scored data.
3. In colocated runs the SGLang engines release their GPU memory before Megatron trains on the same GPUs.
4. Training: one or more optimizer steps on this rollout's samples, then an optional checkpoint.
5. Megatron frees its memory, SGLang reloads weights memory, the new weights are synced, then the KV cache memory comes back. The next rollout starts with fresh weights.

> **key:** slime is a thin layer: Ray places the workers, SGLang generates, Megatron trains, and slime owns the glue in between (the Data Buffer, the rollout function and weight sync). Most behavior you might want to change is a command-line flag or a function path, not a fork.

> **warn:** The Data Buffer is not a separate server process you deploy. It is the data source object that the rollout side uses to fetch prompts and to hold returned groups (for example partially generated samples). With the default object-store transport it is `RolloutDataSourceWithBuffer`, and `--data-source-path` replaces it. With straw transport, which writes rollout data to shared storage under `--rollout-data-dir` and sends only references through Ray, it is `QueueDataSource`.

**Quiz:** You want to raise SGLang's KV cache budget inside a slime run. SGLang's own flag is `--mem-fraction-static`. What do you pass to slime's train.py?
A. `--sglang-mem-fraction-static 0.8`
B. `--mem-fraction-static 0.8`, since slime forwards unknown flags
C. Nothing: slime fixes SGLang memory internally
D. `--rollout-mem-fraction 0.8`

*Answer:* A. `--sglang-mem-fraction-static 0.8`. SGLang arguments are passed through with a `--sglang-` prefix. Unprefixed flags are interpreted as Megatron or slime arguments, and there is no slime-specific rollout memory flag.

**Quiz:** A colleague changes `--hf-checkpoint` to point at the latest exported checkpoint every time they resume training, "so SGLang starts from the right weights". Is this needed?
A. Yes, otherwise SGLang samples from the original weights for the whole run
B. Only for MoE models
C. No: train.py syncs the Megatron weights into SGLang before the first rollout
D. No, because SGLang reads Megatron's torch_dist checkpoint directly

*Answer:* C. No: train.py syncs the Megatron weights into SGLang before the first rollout. The usage guide says slime synchronizes parameters from Megatron to SGLang before the first training step, so the HF checkpoint initializes SGLang (architecture, tokenizer, initial tensors) rather than carrying trained weights. Its config still matters for quantized rollout (lesson 4). SGLang does not read torch_dist checkpoints.

## Lesson 2: Placing training and rollout: colocated or separate GPUs

Ray owns GPU placement in slime. By default the two roles get **separate pools**: `--actor-num-nodes` x `--actor-num-gpus-per-node` GPUs for Megatron, and `--rollout-num-gpus` GPUs for SGLang, cut into engines of `--rollout-num-gpus-per-engine` GPUs each. Adding `--colocate` puts both roles on the **same** GPUs, which then alternate between rollout and training.

The slime docs give the simplest cost comparison: if training needs $N_T$ GPUs and rollout $N_R$, separate pools reserve $N_T+N_R$, while colocation reuses one pool. With 8 GPUs per role, that is 16 versus 8.

**Animation: One synchronous round: colocated vs separate pools**
1. Colocated (--colocate): the same GPUs alternate. Rollout runs, SGLang offloads, Megatron trains, Megatron offloads, weights are synced. Illustrative times: rollout 300 s, train 120 s, sync 48 s.
2. Separate pools, still synchronous: the trainer waits for the whole rollout, then the rollout GPUs wait for training and sync. Same 468 s round, twice the GPUs.
3. So separate pools only pay off when something overlaps the phases, which is what slime's fully async rollout does (lesson 7). Placement and scheduling are independent choices.

**Predict:** In the colocated case, both Megatron and SGLang must fit on the same 80 GB-class GPUs. Each phase needs its own memory: weights, optimizer state and activations for training; weights and KV cache for rollout. What must happen between phases for this to work?

*Answer:* Each side must give its memory back while the other runs. With `--colocate`, slime turns on `--offload-train` and `--offload-rollout`: SGLang releases its weights and KV cache before training, and Megatron releases its GPU memory before rollout. The usage guide still warns that both sides must leave some memory for each other, so you lower `--sglang-mem-fraction-static` in colocated runs.

Offloading Megatron generically is harder than it sounds. The v0.1.0 blog explains why calling `.to("cpu")` on every tensor fails: the distributed optimizer (Megatron's option that shards optimizer state across the data-parallel GPUs, the GPUs that hold copies of the same model and train on different data) packs parameters into large contiguous buffers that are sliced in many places, and the code changes with each Megatron version.

slime instead uses SGLang's `torch_memory_saver`. Through `LD_PRELOAD` it replaces the `cudaMalloc` and `cudaFree` calls used by PyTorch's caching allocator in the training process with CUDA virtual memory APIs, so physical memory can be released and re-mapped behind the same virtual addresses.

Two pieces of that need unpacking. `LD_PRELOAD` is a Linux environment variable that makes the dynamic linker load a chosen library before all others, so the functions it defines replace the same-named ones (here `cudaMalloc` and `cudaFree`) without changing PyTorch's code. CUDA's virtual memory APIs split allocation in two steps: reserve a range of virtual addresses, then map physical GPU memory into it. Unmapping gives the physical memory back while every tensor's address stays valid, so after remapping, nothing in Megatron's packed buffers has to be rebuilt or re-pointed.

Communication buffers are the other leftover. **NCCL** (NVIDIA Collective Communications Library) is the GPU library behind collectives such as all-reduce (sum a tensor across GPUs and give every GPU the result) and broadcast (copy one GPU's tensor to all the others), and it keeps buffers for each process group, meaning each set of ranks (processes, usually one per GPU) that communicate together. Those buffers (more than 10 GB for large MoE setups, per the blog) are handled by destroying and recreating the process groups. Together this cut Megatron's leftover memory from about 15 to 18 GB to 3 to 5 GB, which let MoE runs raise SGLang's `mem_fraction` to 0.7 to 0.8.

The next figure counts memory per parameter, so the formats first. **bf16** (bfloat16, the brain floating point format from Google Brain) is a 2-byte float that keeps fp32's 8 exponent bits but only 7 mantissa bits, and **fp32** is the ordinary 4-byte float. The **master copy** is an fp32 copy of the weights that the optimizer updates, because small updates would round away in bf16: with 7 mantissa bits, neighbouring bf16 values near 1.0 are 1/128 apart, so an update smaller than about 1/256 of the weight rounds back to the same number. **Adam** keeps two more fp32 numbers per parameter: m, a running average of the gradient, and v, a running average of the squared gradient. **FP8** is a 1-byte float used here for inference only.

**Animation: GPU bytes per parameter: training vs FP8 rollout**
1. The v0.1.0 blog's accounting: training keeps a bf16 parameter, fp32 gradient, fp32 master copy and fp32 Adam m and v, 2+4+4+4+4 = 18 bytes per parameter (the RL infrastructure course's 16 assumed bf16 gradients). FP8 inference needs 1 byte per parameter.
2. For a 355B-parameter model that is about 6.39 TB of training state against 355 GB of FP8 weights. A GPU count that gives rollout enough KV cache may not hold training at all.
3. Megatron's CPU Adam (--optimizer-cpu-offload) keeps optimizer state and computes updates on the host, taking that part off the GPU (simplified: the exact split depends on the optimizer settings).

Why does free memory on the rollout side matter so much? The blog's key observation is that **adding GPUs does not reduce the latency of the slowest sample**, and a KV cache overflow makes it worse. When the KV cache is full, the engine pushes some running requests back to its waiting queue and frees their cache; they resume only when space frees up and must rebuild that cache. So a sample with a 64k-token response that has to wait while 32k tokens of other work are decoded effectively costs 64k + 32k = 96k tokens of decode time, 1.5 times its own length. More KV cache space means more concurrent requests without that kind of eviction.

The GLM-4.5 technical report explains which mode the GLM team used where:

- **Colocated, synchronous** for general RL and reasoning tasks such as math and code: combined with dynamic sampling (dropping prompt groups whose responses all got the same reward, lesson 5), it reduces GPU idle time.
- **Disaggregated, asynchronous** for agentic tasks such as software engineering, where data generation is long and involves complex environment interaction. Rollout is exposed to the agent environment, and training and inference GPUs are scheduled independently, so environments keep producing data without waiting on the training cycle.

> **key:** Colocation saves GPUs and keeps every GPU busy in a synchronous loop, but it forces phases to take turns and requires offloading. Separate pools only win if you also overlap rollout with training; on their own they just double the GPU count.

> **warn:** "Disaggregated" here is about trainer versus rollout GPUs. It is unrelated to PD (prefill-decode) disaggregation (`--prefill-num-servers`), which puts SGLang's prefill (processing the whole prompt in one pass) and decode (generating one token at a time) on different servers, and it does not imply async training by itself.

**Quiz:** You have a fixed 64-GPU budget for a math RLVR run with a synchronous loop and short, similar-length responses. Which placement fits the GLM-4.5 report's guidance?
A. 32 rollout GPUs and 32 training GPUs in separate pools, synchronous
B. Colocated with --colocate, so all 64 GPUs alternate between rollout and training
C. Separate pools with fully async rollout and maximal staleness
D. Rollout-only, with training on CPU

*Answer:* B. Colocated with --colocate, so all 64 GPUs alternate between rollout and training. For reasoning tasks the report uses colocated synchronous training with dynamic sampling. A synchronous loop on split pools leaves each half idle while the other works.

**Quiz:** A colocated run runs out of GPU memory in SGLang right after the first training step, but rollout alone (`--debug-rollout-only`) is fine. Which knob does the usage guide point to first?
A. Increase `--rollout-num-gpus-per-engine`
B. Lower `--sglang-mem-fraction-static` so SGLang leaves room for Megatron's residual memory
C. Disable `--offload-train`
D. Switch `--ckpt-format` to torch

*Answer:* B. Lower `--sglang-mem-fraction-static` so SGLang leaves room for Megatron's residual memory. Offloading is never perfect: Megatron keeps a few GB resident. The guide says that in colocated mode you must reduce SGLang's static memory fraction so both can coexist. Disabling train offload would make it worse.

## Lesson 3: Moving weights from Megatron into SGLang

After every training step, the rollout engines must sample from the new policy. In slime this is `actor.update_weights()`, and it is harder than copying a file: Megatron stores each parameter **sharded** by its parallelism (TP, PP, EP) under Megatron names, while SGLang expects full Hugging Face named tensors laid out for its own parallelism.

So every sync has the same shape: pause the engines, reassemble full tensors, convert names and layouts to Hugging Face format, ship them, resume. What changes between modes is the transport.

Those parallelism names, once. A **rank** is one process of a distributed job, usually one per GPU. **Tensor parallelism (TP)** splits each weight matrix across GPUs. **Pipeline parallelism (PP)** puts consecutive groups of layers on different GPUs; each group is a pipeline stage. **Expert parallelism (EP)** puts different experts of an MoE layer on different GPUs. **Data parallelism (DP)** runs copies of all that on different data. To rebuild a full tensor, the ranks **all-gather**: each contributes its shard and each ends up with the whole tensor.

**Animation: Full weight sync over NCCL (separate pools)**
1. Rank 0 pauses generation on every engine. If the KV cache will be flushed this sync (--flush-cache-interval, lesson 7), unfinished requests are aborted; otherwise they are paused in place.
2. Weights are sharded by tensor parallelism. Each parameter is all-gathered across its TP group so one rank per pipeline stage (DP rank 0, TP rank 0) holds full tensors.
3. Expert weights are also gathered across expert-parallel ranks, then converted from Megatron names and layouts to Hugging Face format. Simplified: the code broadcasts all non-expert buckets before this expert pass starts.
4. Per bucket of up to --update-weight-buffer-size bytes: names, dtypes and shapes go to each engine as a Ray call, and the tensors themselves go by NCCL broadcast.
5. After the last bucket, generation resumes on the new weights, tagged with an increased weight version.

In the NCCL path, slime builds one process group per pipeline stage (named like `slime-pp_0`). Its members are that stage's source rank plus every GPU of every engine, so the world size (the number of ranks in the group) is the total engine GPU count plus one. With 4 engines of 2 GPUs, the group has 4 x 2 + 1 = 9 ranks, and engine $i$ starts at rank offset $2i+1$ (1, 3, 5, 7).

$$
\text{world\_size} = 1 + \sum_{i} g_i,\qquad \text{offset}_i = 1 + \sum_{j<i} g_j
$$
*In words: the group has one source rank plus every engine GPU, and engine i's first rank is 1 plus the GPUs of all engines before it. g_i is engine i's GPU count, so engines of different TP sizes still get correct ranks.*

**Animation: Streaming 8 GiB of weights in 512 MiB buckets**
1. A hypothetical model with 8 GiB of bf16 weights. The default --update-weight-buffer-size is 512 MiB (536870912 bytes), so ideally 8 GiB / 512 MiB = 16 buckets. Buckets close at parameter boundaries, so real syncs can need a few more.
2. Bucket 0 is gathered, converted and broadcast while later parameters are still sharded. Only one bucket of full tensors needs to exist at a time.
3. Halfway: 8 buckets sent. Bigger buckets mean fewer, larger broadcasts; smaller ones cap the temporary memory for full tensors.
4. All 16 buckets sent; the engines continue generation. The v0.1.0 blog reports 48 s for a full bf16 sync of GLM-4.5 355B-A32B (355 billion parameters in total, 32 billion active per token because the router runs only a few experts).

**Animation: Which weight updater slime picks**
1. Colocated run with defaults (full, nccl): weights travel as tensors handed to the local SGLang engine through CUDA IPC, with no network copy.
2. Separate pools with defaults: a NCCL group joins each pipeline stage's source rank with all engine GPUs, and buckets are broadcast.
3. External engines that cannot join a NCCL group: --update-weight-transport disk writes a complete HF checkpoint and SGLang hot-loads it with update_weights_from_disk.
4. Large models or cross-cluster setups: delta mode ships only changed bytes over shared storage. It requires disk transport and is rejected with --colocate.

**Colocated** sync (`UpdateWeightFromTensor`) avoids the network entirely. Its docstring describes the path: gather and convert on GPU, serialize, collect the pieces over a CPU Gloo group (Gloo is Meta's collective communication library for CPUs) from the ranks that share one engine, then hand them to the engine through Ray as CUDA IPC handles. CUDA IPC (inter-process communication) gives another process on the same machine a small handle with which it maps the same GPU memory, so no bytes are copied. The rl-systems guide states it plainly: slime uses CUDA IPC for colocation, while disaggregated full updates use NCCL or disk. Because CUDA IPC cannot share memory allocated through lesson 2's virtual-memory hook, the actor runs the update with torch_memory_saver disabled.

**Delta** sync targets training and inference in different clusters. The trainer diffs each Hugging Face tensor against a CPU snapshot of the previous sync (it copies tensors off the GPU through pinned, or page-locked, staging buffers, which the GPU can copy into directly), encodes the change (XOR by default: bytes that did not change XOR to zero, so the delta is mostly zeros), compresses it with zstd (Zstandard, a fast general-purpose compressor) and publishes it on shared storage. Each engine host applies it to a local checkpoint through a patched `/pull_weights` endpoint, verifies checksums, and reloads with the ordinary `update_weights_from_disk`.

$$
t_W \approx \frac{S_W}{B_W} + t_0
$$
*The docs' rough sync cost: full weight bytes over transfer bandwidth plus fixed control and load overhead. Delta replaces S_W with changed bytes but adds snapshot, diff, encode and reconstruct time.*

> **warn:** The colocated code keeps a comment worth remembering: SGLang returns from the update request after enqueueing GPU copies, not after they finish. Reusing the same flattened IPC buffer for the next bucket right away could overwrite memory SGLang is still reading and corrupt weights, so slime allocates a fresh buffer per bucket.

> **tip:** When generations look wrong after a sync, the debug guide suggests `--check-weight-update-equal`: it compares the weights on the SGLang side with the expected values. A parameter that is all zeros on the SGLang side usually means it was mis-quantized or missing from the checkpoint.

**Quiz:** You move a working colocated job to separate pools and add `--update-weight-mode delta` but keep the default transport. What happens?
A. It fails at startup: delta mode requires `--update-weight-transport disk`
B. It runs, shipping deltas over NCCL
C. It silently falls back to full NCCL sync
D. It uses CUDA IPC because the engines are on the same nodes

*Answer:* A. It fails at startup: delta mode requires `--update-weight-transport disk`. Argument validation rejects it at startup, and `create_weight_updater` asserts the same: delta mode needs disk transport and no colocation. Delta sync works by publishing versioned checkpoint directories that engines pull, not by broadcasting.

**Quiz:** Your trainer runs with PP=4. In the NCCL path, how many weight-update process groups are created, and who sends in each?
A. One group; global rank 0 gathers everything and sends
B. One group per engine; every training rank sends its own shard
C. Four groups, one per pipeline stage; that stage's DP-rank-0, TP-rank-0 rank broadcasts its layers
D. No groups; SGLang pulls from Megatron's checkpoint

*Answer:* C. Four groups, one per pipeline stage; that stage's DP-rank-0, TP-rank-0 rank broadcasts its layers. Each pipeline stage holds different layers, so slime creates a group per stage (`slime-pp_{rank}`), and the stage's source rank (data-parallel rank 0, tensor-parallel rank 0) broadcasts full tensors after the TP and EP gathers.

## Lesson 4: Low-precision rollout: FP8 weights, FP8 KV cache and INT4

Start with one weight matrix of 256 x 384 values in bf16: 98,304 values at 2 bytes, 196,608 bytes. Cut it into tiles of 128 x 128 (a 2 x 3 grid of 6 tiles), store every value as a 1-byte FP8 number, and keep one 4-byte scale per tile. That is 98,304 + 6 x 4 = 98,328 bytes, almost exactly half.

That halving is why slime's [low-precision guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/low-precision.md) names one setup as the recommended production path for large MoE RL jobs: **BF16 training in Megatron plus FP8 rollout in SGLang**. Training keeps its bf16 checkpoint and numerics; only the copy SGLang samples from is quantized, which frees rollout memory for KV cache.

Two terms. **E4M3** is the FP8 format used here: 1 sign bit, 4 exponent bits and 3 mantissa bits, with a largest finite value of 448. Because so few values fit, each tile is first divided by a **scale**: slime's converter takes the tile's largest absolute value and divides it by 448, so the biggest entry lands exactly on FP8's maximum. The scale is stored in FP32 next to the weight under the name `weight_scale_inv`, and the engine multiplies it back in when it uses the tile.

One scale per tile rather than per matrix means a single large value only coarsens its own tile, as the next run shows. Here we follow what slime does with those tiles.

```
# 1. once: convert the BF16 HF checkpoint to block-wise FP8
python tools/convert_hf_to_fp8.py \
    --model-dir $BF16_MODEL \
    --save-dir $FP8_MODEL \
    --strategy block --block-size 128 128 \
    --max-workers 4

# 2. launch: Megatron still trains from the BF16 torch_dist copy
--ref-load /path/to/model_torch_dist
# ...while SGLang serves the FP8 Hugging Face checkpoint
--hf-checkpoint /path/to/model-fp8-hf
```
*From slime's low-precision guide. The only launch change is which Hugging Face checkpoint --hf-checkpoint points at.*

```
# Run on CPU with slime's own converter function (commit 79aa41a)
import importlib.util, torch
torch.manual_seed(0)
spec = importlib.util.spec_from_file_location("conv", "tools/convert_hf_to_fp8.py")
conv = importlib.util.module_from_spec(spec); spec.loader.exec_module(conv)
w = (torch.randn(256, 384) * 0.02).to(torch.bfloat16)
w[5, 300] = 1.0                      # one outlier, in tile (0, 2)
q, s = conv.block_fp8(w.float(), [128, 128])
print(q.dtype, tuple(q.shape), s.dtype, tuple(s.shape))
print([[round(v * 1e5, 2) for v in row] for row in s.tolist()])
print(w.numel() * 2, q.numel() + s.numel() * 4)

# output
# torch.float8_e4m3fn (256, 384) torch.float32 (2, 3)
# [[20.38, 19.4, 223.21], [18.42, 18.86, 19.73]]   (scales x 1e5)
# 196608 98328
```
*One FP32 scale per 128 x 128 tile: a (2, 3) grid. The outlier's tile gets a scale about 11 times larger (1.0 / 448 = 0.00223); the other five tiles are unaffected, which is the point of block scaling.*

The converter quantizes every tensor whose name contains `weight` except those it must leave alone: names containing `embed`, `norm`, `lm_head`, `router` or `mlp.gate.` (the MoE router) and a few model-specific pieces such as linear-attention state parameters. Those stay bf16 and are listed under `modules_to_not_convert`.

It then writes a `quantization_config` into the new `config.json`: `quant_method: fp8`, `fmt: e4m3`, `activation_scheme: dynamic` (activations are scaled on the fly at inference) and `weight_block_size: [128, 128]`. SGLang reads this to know the checkpoint is FP8. So does slime, at every weight update.

**Animation: One FP8 weight update (BF16 trainer, FP8 engines)**
1. When the actor builds its weight updater, it loads config.json from --hf-checkpoint and keeps its quantization_config. This happens once, at startup.
2. Each sync starts as in lesson 3: shards are gathered across TP and EP ranks and converted, bucket by bucket, into full bf16 tensors with Hugging Face names.
3. quantize_params re-quantizes each Linear weight with new per-tile scales, since training changed the values. Embeddings, norms, the router and lm_head pass through in bf16.
4. The FP8 tensors and their scales travel over the same transport as before (CUDA IPC, NCCL or disk) and replace the engine's FP8 weights. Training itself never left bf16.
5. If config.json has no quantization_config, quantize_params returns the bf16 tensors unchanged: nothing in the sync path knows the engine expected FP8 tiles and scales.

So `--hf-checkpoint` matters after startup. The actor reads that checkpoint's config when it creates the weight updater and passes `quantization_config` to it; every sync then quantizes the freshly trained bf16 weights before sending them. The same config is applied by `--save-hf`, which writes Hugging Face checkpoints "with the same quantization config as `--hf-checkpoint`". The guide's one requirement follows: make sure the converted checkpoint's `config.json` contains the correct `quantization_config`.

Now a worked example with a real model shape. Qwen3-30B-A3B's [config.json](https://huggingface.co/Qwen/Qwen3-30B-A3B/blob/main/config.json) gives 48 layers, hidden size 2048, 32 query heads and 4 KV heads of dimension 128, and 128 experts of intermediate size 768 per layer (8 used per token). Counting matrices from those numbers gives 30,532,122,624 parameters, 61,064,245,248 bf16 bytes, which matches the `total_size` in the model's safetensors index exactly.

Of those, 29.90 billion sit in attention and expert Linear weights that the converter quantizes, and 0.635 billion (embeddings, lm_head, routers, norms) stay bf16. The FP8 checkpoint is therefore about 29.90 GB + 1.27 GB + 7.3 MB of scales = 31.17 GB.

$$
b_{KV} = L \cdot H_{kv} \cdot d \cdot 2 \cdot s = 48 \cdot 2 \cdot 128 \cdot 2 \cdot 2 = 49{,}152 \text{ bytes per token per GPU}
$$
*KV-cache bytes per token: layers L, KV heads per GPU (4 heads split over a 2-GPU engine), head dimension d, 2 for keys and values, and s bytes per element (2 in bf16, 1 in fp8).*

**Predict:** One 2-GPU rollout engine on 80 GB GPUs with --sglang-mem-fraction-static 0.7, so 56 GB per GPU for weights plus KV cache (treating each GPU as exactly 80 GB). Switching the weights from bf16 to FP8 halves them. Does the KV cache, and so the number of concurrent 32k-token sequences, double?

*Answer:* No. The KV pool is what is left after the weights: 56 - 30.53 = 25.47 GB per GPU in bf16, and 56 - 15.59 = 40.41 GB with FP8 weights. That is 1.59 times the space, from 15.8 to 25.1 sequences of 32,768 tokens. Halving the bytes per cached token with an FP8 KV cache is what doubles capacity again, to 50.2.

**Animation: Qwen3-30B-A3B on one 2-GPU engine (per GPU, 0.7 x 80 GB)**
1. Weights per GPU in GB: 61.06 / 2 = 30.53 in bf16, 31.17 / 2 = 15.59 in FP8 (simplified: an even split over the 2 GPUs).
2. KV pool per GPU in GB: the 56 GB budget minus the weights. FP8 weights free 14.94 GB. An FP8 KV cache does not change the pool, only what fits in it.
3. Concurrent 32,768-token sequences: pool / (32,768 x bytes per token). 49,152 bytes per token in bf16 KV, 24,576 in FP8: 15.8, 25.1 and 50.2. Simplified: SGLang also reserves workspace, and real pools come from its startup log.

On a single GPU the difference is starker: 61.06 GB of bf16 weights exceeds the 56 GB budget, so the bf16 model does not fit at all, while the 31.17 GB FP8 checkpoint leaves about 24.8 GB of KV cache.

The FP8 KV cache is a pure pass-through flag, `--sglang-kv-cache-dtype fp8_e4m3`. It is rollout-side only and never changes Megatron's precision, and the guide marks it as requiring support from the model, attention backend and GPU. For hybrid models it covers attention-layer KV only: linear-attention recurrent state has its own `--sglang-mamba-ssm-dtype`.

The guide's maturity table, in short:

- **BF16 training + FP8 rollout**: stable, the default for large MoE recipes.
- **FP8 KV cache**: depends on model, attention backend and GPU.
- **INT4 rollout and INT4 QAT** (quantization-aware training: the trainer simulates INT4 rounding in its forward pass so the policy adapts to it): beta. Convert with `tools/convert_hf_to_int4_direct.py` and turn on fake QAT with the `OPEN_TRAINING_INT4_FAKE_QAT_FLAG` environment variable and a group size of 128 (32 for Kimi-K2-Thinking).
- **FP8 training + FP8 rollout**: experimental (`--fp8-format e4m3 --fp8-recipe blockwise`). Weights are dequantized to bf16 and requantized at each sync, checkpoints are saved back as bf16 torch_dist, and `--fp8-param-gather` conflicts with CPU Adam.

> **warn:** INT4 checkpoints use a `compressed-tensors` config whose `ignore` list also steers online quantization. The debug guide's example: if the MoE router `mlp.gate.weight` is not ignored, slime INT4-quantizes it, SGLang does not expect quantized names for the router and silently skips them, and the router weights end up all zeros. `--check-weight-update-equal` (lesson 3) catches this.

> **key:** Low precision in slime is a rollout-side copy: train in bf16, serve FP8 from a converted checkpoint whose `quantization_config` the trainer reuses at every sync. The price is that SGLang now samples from a rounded policy, a gap between rollout and trainer probabilities that lesson 8 measures and corrects.

**Quiz:** In a BF16-train, FP8-rollout run, a teammate says `--hf-checkpoint` only seeds SGLang at startup, so after the first sync it no longer matters what it points to. What is wrong with that?
A. Nothing: weight sync always ships bf16 and SGLang quantizes on load
B. --hf-checkpoint is where Megatron loads its training weights from
C. SGLang reloads --hf-checkpoint from disk after every sync
D. The trainer reads quantization_config from that checkpoint's config.json and uses it to quantize the trained weights at every sync

*Answer:* D. The trainer reads quantization_config from that checkpoint's config.json and uses it to quantize the trained weights at every sync. The weight updater is created with the quantization_config of --hf-checkpoint, and quantize_params applies it to every bucket. Megatron trains from --ref-load or --load, not from the HF checkpoint, and SGLang receives tensors rather than rereading the file (except in disk transport, which writes a new checkpoint).

**Quiz:** After switching an MoE run to an INT4 rollout checkpoint, rewards collapse right after the first weight update and `--check-weight-update-equal` reports the router weights as all zeros on the SGLang side. What is the most likely cause?
A. The KV cache is in FP8
B. The checkpoint's quantization ignore list does not cover `mlp.gate`, so the router was quantized and then skipped by SGLang
C. --sglang-mem-fraction-static is too high
D. Megatron cannot train INT4 models

*Answer:* B. The checkpoint's quantization ignore list does not cover `mlp.gate`, so the router was quantized and then skipped by SGLang. The debug guide describes exactly this: the router weight is a plain 2D tensor but not a Linear layer. Without an ignore entry such as `re:.*mlp\.gate\..*` it is quantized online, SGLang does not load quantized router names, and the router stays zero.

## Lesson 5: Generating data: the rollout loop and your own functions

The default rollout function is `slime.rollout.sglang_rollout.generate_rollout`. For each rollout it must return exactly `--rollout-batch-size` prompt groups, each with `--n-samples-per-prompt` responses. Inside, it keeps pulling groups from the Data Buffer, sends one async HTTP request per sample to the router, scores each finished sample, and collects completed groups.

Two knobs shape that loop. `--over-sampling-batch-size` sets how many groups are fetched whenever the in-flight count drops below the target. `--dynamic-sampling-filter-path` decides whether a finished group is kept, which is how DAPO-style dynamic sampling plugs in. DAPO (Decoupled Clip and Dynamic sAmpling Policy Optimization) is a 2025 variant of group relative policy optimization (GRPO) from ByteDance Seed and Tsinghua; its dynamic sampling over-samples prompts and drops every group whose rewards are all equal, until the batch is full.

Why drop equal-reward groups? In GRPO a response's advantage is its reward minus the mean reward of its group, divided by the group's standard deviation (std). If all four rewards in a group are 0, or all are 1, every reward equals the mean, so every advantage is 0 and the group adds nothing to the gradient while still costing generation and training time. A group with mixed rewards has a non-zero std and carries signal.

**Animation: Dynamic sampling: fill 2 useful groups from 5**
1. Target --rollout-batch-size 2 prompt groups, n = 4 samples each. With --over-sampling-batch-size 5, the loop submits 5 groups at once. Rewards are illustrative 0/1 verifier scores.
2. Group 1 finishes first with rewards 1,0,1,1. Its reward std is 0.5, so check_reward_nonzero_std keeps it. Batch: 1 of 2.
3. Groups 2 and 3 come back all 0 and all 1. Std is 0, so every GRPO advantage would be 0 and the group carries no learning signal: both are dropped.
4. Group 4 returns 0,1,0,0 (std 0.5) and is kept. The batch now has 2 useful groups, so the loop stops waiting.
5. Group 5 is still decoding. slime aborts it through SGLang's abort endpoint. With --partial-rollout, its unfinished samples go back to the Data Buffer and resume in a later rollout instead of being thrown away.

The abort step relies on an SGLang endpoint the slime team designed with the team behind AReaL (another open-source asynchronous reinforcement learning system) and upstreamed: `/abort_request` terminates ongoing requests immediately and returns the partially generated content. That makes oversampling cheap (no waiting for groups you no longer need) and makes **partial rollout** possible: the half-finished samples are recycled to the buffer, which by default returns buffered groups first when the next rollout asks for data.

> **warn:** A resumed partial sample can contain tokens generated by several weight versions. `--mask-offpolicy-in-partial-rollout` removes the old prefix tokens from the loss, but the docs note this does not remove the prefix-distribution mismatch: the newer tokens that are trained were still generated after a prefix the current policy might not have written.

Most real tasks need more than single-turn math. slime's customization guide lists about 20 function-path hooks, but for agentic work it gives a clear rule: **start with `--custom-generate-function-path` plus `--custom-rm-path`**, and replace the whole rollout with `--rollout-function-path` only when per-sample customization is not enough.

- `--custom-generate-function-path`: replaces only the generation step for one sample, signature `async def generate(args, sample, sampling_params) -> Sample | list[Sample]`. Multi-turn tool calls, RAG, sandboxes and browser or terminal interaction live here, while slime's outer loop, filtering and aborts keep working.
- `--custom-rm-path`: `async def custom_rm(args, sample) -> float`, or a batched version over a group when `--group-rm` is on. Built-in `--rm-type` options include `math`, `dapo`, `deepscaler`, `f1` and `remote_rm`.

Those built-in rewards are rule-based checks against the sample's label: `math` and `dapo` extract the final answer and compare it with the label (dapo with the DAPO paper's checker), `deepscaler` follows the DeepScaleR project's rule and scores the answer after the reasoning, `f1` scores word overlap with the label, as in question answering, and `remote_rm` posts the sample to your own reward service at `--rm-url`.

**Animation: A 2-turn tool trajectory through examples/retool (abridged)**
1. The prompt is rendered with the tool specs and tokenized once. Toy token ids here; the values in every scene come from running slime's real Sample.append_response_tokens on CPU.
2. Turn 0: the request carries token ids, not text, to the router's /generate endpoint, with return_logprob so SGLang reports each sampled token's log probability.
3. The model writes 3 tokens ending in a code call. Their ids and log probs are taken straight from output_token_logprobs and appended as trainable.
4. The sandbox runs the code; its output is tokenized and appended with trainable=False: loss mask 0 and placeholder log probs 0.0, so lengths stay aligned.
5. Turn 1 sends all 8 ids back. The model sees exactly the ids it sampled plus the tool ids, never a re-tokenized transcript. It answers in 2 more trainable tokens.
6. The answer ends the episode. The sample now holds 10 tokens, response_length 7, 5 trainable. The custom reward function scores it later from sample.prompt + sample.response.

```
# CPU check of the Sample contract (slime commit 79aa41a)
from argparse import Namespace
from slime.utils.types import Sample
args = Namespace(use_score_centering=False, rollout_top_p=1.0)
s = Sample(prompt="p", tokens=[101, 102, 103])
s.append_response_tokens(args, tokens=[11, 12, 13], log_probs=[-0.2, -0.5, -0.1])
s.append_response_tokens(args, tokens=[901, 902], trainable=False)
s.append_response_tokens(args, tokens=[14, 15], log_probs=[-0.3, -0.05])
print(s.response_length, s.loss_mask, s.rollout_log_probs)
s.append_response_tokens(args, tokens=[16])     # trainable, but no log probs

# output
# 7 [1, 1, 1, 0, 0, 1, 1] [-0.2, -0.5, -0.1, 0.0, 0.0, -0.3, -0.05]
# ValueError: trainable response tokens require rollout log probabilities.
```
*append_response_tokens keeps tokens, loss mask and rollout log probs the same length, and refuses trainable tokens without log probs: lesson 8's corrections need them.*

The shipped [retool generate function](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/examples/retool/generate_with_retool.py) adds the parts a real loop needs: it clamps each turn's `max_new_tokens` to the remaining context budget, trims tool output that would overflow and marks the sample `TRUNCATED`, and aborts the sample if SGLang returns no log probs. Its reward function scores the final boxed answer with the DAPO math checker and, when the answer is wrong, gives a slightly less negative score to trajectories that called the tool more.

Note the payload: retool sends `input_ids`, so turn 1 conditions on the exact ids sampled in turn 0. The search-r1 example sends text instead and lets the server re-tokenize, which works but can drift from the ids it trained on (the RL infrastructure course, lesson 9, explains token-in, token-out).

If the agent already exists in a framework, slime's [agent roadmap](https://github.com/THUDM/slime/blob/main/docs/en/get_started/agent.md) recommends adapters instead of rewriting it. `slime.agent.adapters.AnthropicAdapter` (Messages API, as used by Claude Code style agents) and `OpenAIAdapter` (Chat Completions and Responses APIs) expose an HTTP app your agent client talks to: messages in, sampled tokens out. They render the chat template, call SGLang with `input_ids` and `return_logprob=True`, and `finish_session` returns trainable segments without re-tokenizing. A stable `session_id` is sent as a routing key so one session's turns hit the same worker and reuse its prefix cache.

A custom generate function may also return a **list** of samples, for example when a subagent and the main agent should both be trained, or when context compaction splits a trajectory. The contract is that siblings share the same `rollout_id`, so GRPO counts them as one rollout. If the trajectory has a single outcome reward, every segment gets that same reward; the docs warn that dividing it by the segment count would underweight trajectories split into more segments.

> **key:** Put per-sample agent logic in a custom generate function and scoring in a custom reward function. You keep slime's batching, dynamic sampling, abort and partial-rollout machinery for free, and your code works unchanged under fully async rollout.

**Quiz:** Your agent calls a code interpreter between model turns and appends the interpreter output to the response. Training loss starts rewarding the model for "predicting" interpreter output. What is the bug?
A. The reward function should return a list
B. You need --rollout-function-path instead of a custom generate function
C. The router should be bypassed for tool calls
D. Tool output tokens were appended with trainable=True instead of trainable=False, so they are in the loss mask

*Answer:* D. Tool output tokens were appended with trainable=True instead of trainable=False, so they are in the loss mask. Only model-generated tokens should carry loss. The search-r1 example appends observation tokens with `trainable=False` (loss mask 0). Swapping hook types does not fix a wrong mask.

**Quiz:** With --rollout-batch-size 3, --over-sampling-batch-size 6 and the zero-std filter, all 6 groups finish and only 2 have non-zero reward std. What does the default loop do?
A. Trains on the 2 groups it has
B. Pads the batch with dropped groups
C. Fetches another 6 groups from the Data Buffer, since kept plus in-flight groups fell below the target of 3
D. Raises an error immediately

*Answer:* C. Fetches another 6 groups from the Data Buffer, since kept plus in-flight groups fell below the target of 3. Each dropped group lowers the in-flight count; when it falls below the target, the loop submits another --over-sampling-batch-size groups. It returns only when it has exactly rollout_batch_size kept groups.

## Lesson 6: The trainer side: from scored samples to a policy-gradient step

Lesson 1's diagram had a box that said the Megatron actor "recomputes log probs, computes advantages and the loss". This lesson opens it, using the group from lesson 5: one prompt, four responses with rewards 1, 0, 1, 1.

Where those samples start: `--prompt-data` is a JSONL or Parquet file, and each record holds a prompt under `--input-key` (default `input`) and a label under `--label-key`. With `--apply-chat-template` the prompt is an OpenAI-style message list that the tokenizer's chat template renders into text; `--metadata-key` carries extra fields to custom functions. The example script reads `prompt` and `label` from dapo-math-17k, and the label is what the reward function compares answers against.

What reaches the trainer is not text. [BatchBuilder.convert](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/slime/data/batch_builder.py) turns each finished Sample into training fields: `tokens` (prompt plus response ids), `response_lengths`, `loss_masks` (1 for model tokens, 0 for tool or masked tokens), `rewards`, `raw_reward`, `rollout_ids`, and `rollout_log_probs` when the engine returned them. Megatron later adds three per-token arrays of its own: reference log probs, old log probs and, during the step, the trainable policy's log probs.

**Animation: Where each piece of the update is computed**
1. Rewards are group-normalized before Megatron sees them, in the rollout manager's BatchBuilder. The batch is then split across data-parallel ranks and packed into micro-batches by token budget.
2. If a KL term is configured, the reference weights are swapped into the same Megatron model for one no-gradient forward pass that records ref_log_probs.
3. The actor weights come back and another no-gradient pass records the old log probs p0. slime skips this pass when the training forward would produce the same numbers anyway.
4. Advantages are computed for every response token from the normalized rewards (and, for some estimators, KL or a critic).
5. Only now does the gradient pass run: it computes p_theta, the clipped policy loss and optional entropy and KL terms, then one optimizer step per global batch.

**Step 1, rewards.** For the estimators `grpo`, `gspo`, `cispo` and `reinforce_plus_plus_baseline`, BatchBuilder subtracts each prompt group's mean reward; for the first three it also divides by the group's standard deviation plus 1e-6. `--disable-grpo-std-normalization` drops the division (the flag's help cites Dr. GRPO, [Liu et al. 2025](https://arxiv.org/abs/2503.20783)), and `--disable-rewards-normalization` drops both. The code uses PyTorch's default `std()`, the sample standard deviation that divides by $G-1$, not by $G$.

$$
A_i = \frac{R_i - \bar R}{s + 10^{-6}},\qquad s = \sqrt{\frac{1}{G-1}\sum_{j=1}^{G}(R_j-\bar R)^2}
$$
*For rewards 1, 0, 1, 1: mean 0.75, centered 0.25, -0.75, 0.25, 0.25, s = 0.5, so A = 0.5, -1.5, 0.5, 0.5. With the population convention (divide by G), used in the GRPO and RLVR course, s would be 0.433. The experiment guide quotes the same convention: sqrt(2/7) for four 1s and four 0s.*

**Step 2, reference and old log probs.** The reference model is loaded from `--ref-load` only when `--use-kl-loss` is set or `--kl-coef` is non-zero. It is not a second model on the GPU: the actor keeps a pinned CPU copy of every parameter per tag ("actor", "ref") and copies the reference tensors into the live model for one forward pass, then copies the actor back. `--ref-update-interval N` refreshes the reference from the actor every N rollouts.

The old log probs p0 are recomputed by the actor, not taken from SGLang. slime skips that extra forward when there is one training step per rollout and nothing else needs p0 separately (among the conditions: no reward-side KL, no mismatch metrics, no critic, not GSPO): the training forward then sees the same weights, so its detached values are p0. The catch: first-step `ppo_kl` is then 0 by construction, so it can only expose non-deterministic kernels in runs where the separate pass does run. `--use-rollout-logprobs` skips it too, by using SGLang's numbers as the old policy (lesson 8).

**Step 3, advantages.** For `grpo`, `gspo` and `cispo` every token of a response gets the response's normalized reward. Two KL knobs are easy to confuse. `--kl-coef` shapes the reward with a per-token KL penalty, which only the `ppo` and REINFORCE++ estimators use: GRPO's returns ignore it. GRPO's KL belongs in the loss through `--use-kl-loss --kl-loss-coef`, as in DeepSeekMath, and slime refuses to set both coefficients; `--kl-loss-type low_var_kl` is the $k_3$ estimator from the GRPO course. `--normalize-advantages` whitens advantages over the whole data-parallel group.

**Step 4, the loss.** `policy_loss_function` in [loss.py](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/slime/backends/megatron_utils/loss.py) computes `ppo_kl = old - new` per token and the PPO clipped surrogate with `--eps-clip` (default 0.2) below and `--eps-clip-high` above (defaults to the same value; set it higher for DAPO's clip-higher). Why the clip keeps the larger loss is worked through in the GRPO and RLVR course, lesson 4. Here are slime's lines on one response.

**Animation: slime's policy loss on one response (A = +0.5, eps 0.2)**
1. A correct response (advantage +0.5) with 3 tokens. p0 log probs -1.20, -0.90, -2.00; after some updates the policy gives -1.10, -0.50, -2.40.
2. Unclipped terms are -ratio x A. The clipped ratios are 1.105, 1.2 and 0.8, so the clipped terms are -0.553, -0.600 and -0.400.
3. Taking the larger (pessimistic) loss: token 2 already rose past 1.2, so it is capped; token 3 moved the wrong way and keeps its full correction. One of three tokens is counted as clipped.
4. Optional behavior correction multiplies each token's loss by a detached weight; it is off in this example.
5. The reducer turns token losses into one number. Then entropy and KL terms are added; with both coefficients 0 the loss is just the policy term.
6. At the first step of a rollout the weights still equal those that produced p0, so ppo_kl is 0, every ratio is 1, nothing clips, and each token's loss is exactly -A = -0.5.

The reducer is where two otherwise identical runs differ. By default slime averages each sample's tokens and then averages samples: the per-sample denominator is the loss-mask total of that sample's rollout (the `rollout_mask_sums` field, so segments a custom generate function returned under one `rollout_id` share one denominator), and Megatron's scaling turns the sum over samples into a mean. `--calculate-per-token-loss` instead sums every token's loss and divides by the total token count.

$$
L_{\text{sample}} = \frac{1}{N}\sum_{i=1}^{N}\frac{1}{T_i}\sum_{t=1}^{T_i}\ell_{i,t}\qquad L_{\text{token}} = \frac{\sum_i\sum_t \ell_{i,t}}{\sum_i T_i}
$$
*N responses, T_i loss-masked tokens in response i, token loss l. The worked example: response A above (3 tokens, sum -1.488) and a wrong response B with advantage -1.5 and 9 tokens at ratio 1 (loss 1.5 each). Per sample: (-0.496 + 1.5) / 2 = 0.502. Per token: (-1.488 + 13.5) / 12 = 1.001.*

**Animation: How much each token counts: per-sample vs per-token loss**
1. Default per-sample mean: each response weighs 1/2, split over its own tokens. A short response's tokens count 1/6 each, a long one's 1/18.
2. --calculate-per-token-loss: every token weighs 1/12, so the 9-token response carries three quarters of the update. Long wrong answers are penalized harder than under the default.

The other `--advantage-estimator` values, one line each:

- `gspo` ([GSPO](https://arxiv.org/abs/2507.18071)): one ratio per sequence, the exponential of the mean token log ratio, shared by all its tokens.
- `cispo` (MiniMax-M1): clips the ratio under stop-gradient and multiplies it into the log probability, so clipped tokens still pass gradient.
- `reinforce_plus_plus` ([REINFORCE++](https://arxiv.org/abs/2501.03262)): no critic; the reward sits on the last token, the KL penalty on every token, and returns are discounted with `--gamma`.
- `reinforce_plus_plus_baseline`: the group-mean-centered reward minus the per-token KL penalty.
- `ppo`: a critic with GAE (`--gamma`, `--lambd`); actor and critic share the training GPUs and must use identical parallel topology, and `--num-critic-only-steps` warms the critic up first.

Separately, `--pg-loss-type reinforce` replaces the clipped surrogate with $-A \log p_\theta$: no ratio, no clip, `pg_clipfrac` always 0. Score centering requires it and lesson 9's script uses it; at ratio 1 its gradient equals PPO's.

> **key:** In slime the update is split across two places: reward normalization happens in the rollout manager, everything else on the Megatron actor in the order reference log probs, old log probs, advantages, loss. Most algorithm changes are flags on that path (estimator, normalization, clip bounds, KL placement, reducer); `--custom-advantage-function-path` and `--loss-type custom_loss` replace a stage outright.

**Quiz:** slime's CI asserts that `ppo_kl` at the first training step of every rollout is below 1e-8. Why should it be zero there?
A. Before the first optimizer step of a rollout the trainable weights are the ones that produced p0, so new and old log probs come from the same weights and inputs
B. Because the reference model is reloaded at every rollout
C. Because GRPO advantages sum to zero within a group
D. Because the PPO clip forces the ratio to 1 at the first step

*Answer:* A. Before the first optimizer step of a rollout the trainable weights are the ones that produced p0, so new and old log probs come from the same weights and inputs. ppo_kl is old minus new log probs per token. At the first step nothing has been updated since p0 was computed, so only non-deterministic kernels or a bug can make it non-zero (and only when p0 came from a separate pass; otherwise it is 0 by construction). The reference model and advantages do not enter ppo_kl, and the clip limits the loss, not the ratio.

**Quiz:** A run uses `--advantage-estimator grpo --kl-coef 0.05`, hoping to keep the policy near the reference. The reference model loads and slime computes a per-token KL, yet training behaves exactly like a run without KL. Why?
A. The KL is computed against the wrong checkpoint
B. --kl-coef is ignored unless --colocate is set
C. The coefficient is too small to matter
D. --kl-coef only shapes rewards for ppo and REINFORCE++; GRPO's advantages ignore it. Use --use-kl-loss --kl-loss-coef instead

*Answer:* D. --kl-coef only shapes rewards for ppo and REINFORCE++; GRPO's advantages ignore it. Use --use-kl-loss --kl-loss-coef instead. compute_advantages_and_returns computes the KL whenever kl_coef is non-zero, but get_grpo_returns copies only the reward to every token. GRPO's KL term goes into the loss, and slime asserts that kl_coef and kl_loss_coef are not both set.

## Lesson 7: Fully async rollout and the price of staleness

A synchronous round waits for its slowest sample. For agentic tasks, where one trajectory may run many tool calls in a sandbox, that tail can dominate. slime's answer does **not** add a second training loop: train.py stays the only entrypoint, and fully async behavior lives in a different rollout function:

`--rollout-function-path slime.rollout.fully_async_rollout.generate_rollout_fully_async`

On first call it starts an `AsyncRolloutWorker`: a background thread with its own asyncio loop that keeps generating groups across rollout boundaries. Each `generate_rollout` call just drains the ready queue until it has `--rollout-batch-size` groups; the surplus stays queued for the next call ("the queue stays warm").

$$
t_{\rm sync}=t_R+t_T+t_W,\qquad t_{\rm async}\gtrsim\max(t_R,t_T)+t_W
$$
*From slime's rl-systems guide. A synchronous round costs rollout plus training plus weight update. Overlapped, it costs at least the longer of rollout and training, plus the update. t_R is rollout plus reward time, t_T training, t_W weight update.*

**Animation: Round time: synchronous vs ideal overlap**
1. Lesson 2's illustrative round: t_R = 300 s, t_T = 120 s, t_W = 48 s. Serial: 468 s. Perfect overlap: max(300, 120) + 48 = 348 s, at most 1.345x faster.
2. When training is as long as rollout (t_T = 300 s at t_R = 300 s), overlap helps most: 648 s serial versus 348 s, about 1.86x. The two marked points still show the t_T = 120 s case from the first scene.
3. Weight sync is paid in both curves. With t_W = 0 the bound becomes max(t_R, t_T); a slow sync shrinks the gain. These are optimistic lower bounds, not predictions.

How much work is in flight? The worker's budget is `--sglang-server-concurrency` (default 512) times the number of engines, divided by `n_samples_per_prompt` to get prompt-group slots. With 8 rollout GPUs in 2-GPU engines (4 engines) and n = 8, that is 512 x 4 / 8 = 256 groups generating at once. `--fully-async-group-prefetch-factor` can enlarge the group pool so slow group members do not leave sample slots idle.

That worker lives inside the rollout manager process. For larger agentic jobs the [rollout-scheduling guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/rollout-scheduling.md) describes a second mode with the same rollout function path: select straw transport and it uses `DistributedRollout`, one CPU generation actor on every eligible Ray node, all sending requests to the same SGLang engines. They are producers, not model replicas. The group-slot budget $K = \lfloor CE/G \rfloor$ (concurrency $C$, engines $E$, samples per prompt $G$) is split across the $W$ workers, and each needs at least one group, so $CE \ge WG$: in the example above, at most 256 producer nodes.

**Animation: Distributed fully async rollout with straw**
1. Prompt groups and partial rollouts are tasks in a queue on shared storage. Each producer takes tasks under a renewable lease, so work held by a lost producer becomes available again when its lease expires.
2. Producers drive generation, tools and rewards against the shared SGLang engines; their concurrency comes out of the K group slots.
3. Finished groups and their tensors (tokens, log probs, R3 routes) are written to storage in packed files, about 1 GiB each by default, instead of travelling through Ray's object store.
4. The collector builds a batch from completed groups first, then partial ones, then fresh prompts, older weight versions first. Fast producers can fill a batch without waiting for slow ones. Stale samples are ordered, not dropped.

straw is enabled with `--rollout-data-transport straw --rollout-data-dir /shared/.../rollout_data --rollout-queue-run-id my-run`. Multi-node runs also need `--rollout-storage-profile juicefs` and `--rollout-storage-declaration` (a JSON file describing the mount): JuiceFS, mounted at the same path on every node, is the supported shared filesystem, and the default profile, `local`, is for development. Because tasks, partial and ready groups, training batches and packed tensors are all on disk, two things become possible: producers can be lost and replaced through leases, and a failed trainer can replay the batches after its last checkpoint (lesson 10). It does not restore GPU KV cache or guarantee identical future random generations.

**Animation: Fully async: generation keeps running across steps**
1. Same illustrative times on separate pools. A background worker keeps a fixed pool of in-flight generations; groups that finish go to a ready queue.
2. Training on batch 1 starts as soon as enough groups are ready, while generation for the next batch continues on the same weights v1.
3. Admission pauses for the sync. With --flush-cache-interval 0 unfinished requests pause in place and continue on v2; the default 1 aborts them and requeues their groups. Samples begun under v1 and finished under v2 are stale by one version.

The cost of overlap is **staleness**. If a sample was generated with weight version $v_s$ and trained at version $v_t$, its age is $d = v_t - v_s$. slime logs `staleness/mean` and `staleness/max`. The rl-systems guide splits the log-prob gap into two parts:

$$
\log p_{v_t}(a\mid h)-\log q_{v_s}(a\mid h)=\underbrace{\log p_{v_t}-\log p_{v_s}}_{\text{parameter staleness}}+\underbrace{\log p_{v_s}-\log q_{v_s}}_{\text{same-version engine mismatch}}
$$
*In words: the trainer-versus-rollout gap for token a after history h is how far the weights moved since v_s plus how far the engine differs from the trainer at v_s. p is the trainer, q the engine. Deterministic kernels shrink only the second.*

Two related details from the source. Groups that contain an aborted sample are pushed back to the Data Buffer instead of being sent to training. And `--flush-cache-interval` controls the KV cache at each sync: the default 1 aborts in-flight requests and flushes every sync; 0 or less always pauses in place and keeps unfinished sequences across the update (the PipelineRL style, after a ServiceNow system that updates weights in the middle of generation); and N greater than 1 does the same except for a full flush every N syncs. The argument help says values other than 1 select fully async rollout by default and require separate GPUs.

> **warn:** Fully async needs separate rollout and training GPUs to overlap anything, and its README lists no evaluation mode (it would conflict with the continuously running model), so evaluate with a separate path or job. Importance-sampling corrections such as TIS (lesson 8) help with mismatch, but the docs say they do not justify an unlimited stale queue.

> **key:** Async in slime means: same train.py, different rollout function, separate GPU pools. You trade a bounded amount of policy staleness for not waiting on the slowest trajectory.

**Predict:** A 64k-token response must wait while 32k tokens of other requests are decoded because its KV cache was evicted. Async rollout hides waiting between phases. Does it fix this case too?

*Answer:* Not by itself. The v0.1.0 blog counts this as 64k + 32k = 96k tokens of decode time, 1.5x the sample's own length, and the cause is KV cache overflow inside one engine, not the training barrier. The fixes it names are on the inference side: more KV cache (higher `mem_fraction` after offload), FP8 rollout, DeepEP (DeepSeek's library for the GPU-to-GPU traffic that sends tokens to their experts and back) and speculative decoding (a cheap draft proposes several tokens and the model checks them in one pass) to raise per-sample decode speed.

**Quiz:** Rollout takes 300 s, training 300 s and sync 48 s per round on separate pools. Ignoring all overheads, what is the best case for fully async?
A. 348 s per round, about 1.86x faster than 648 s
B. 648 s per round, the same as sync
C. 300 s per round
D. 48 s per round

*Answer:* A. 348 s per round, about 1.86x faster than 648 s. The bound is max(t_R, t_T) + t_W = 300 + 48 = 348 s against 300 + 300 + 48 = 648 s serial. Weight sync is not hidden in this model, so the round cannot drop to 300 s.

**Quiz:** A teammate enables fully async rollout on a colocated 8-GPU job and sees no speedup. Why?
A. Fully async only works with PPO
B. The default --sglang-server-concurrency is too low
C. With colocation rollout and training share GPUs and must take turns, so there are no independent resources to overlap
D. Fully async requires delta weight sync

*Answer:* C. With colocation rollout and training share GPUs and must take turns, so there are no independent resources to overlap. The docs say fully async needs separate GPUs for meaningful overlap. On shared GPUs the phases still alternate, so the async bound does not apply.

## Lesson 8: Train-rollout mismatch in slime: TIS, IcePop, R3 and score centering

One token, two numbers. SGLang sampled it and reported log probability -1.70; Megatron, recomputing the same token with the same weights, gets -0.31. Their ratio is $e^{-0.31-(-1.70)} = e^{1.39} = 4.0$: the trainer thinks this token is four times likelier than the engine that actually picked it.

Why two correct programs disagree (kernels, reduction order, FP8 rollout, MoE routing flips) and why sampling from one policy breaks the on-policy assumptions of another are taught in the RL post-training infrastructure course, lessons 7 and 8. This lesson is about the switches slime ships for the gap and what each one logs.

slime's [policy-mismatch guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/policy-mismatch.md) names three policies, and each maps to a field you have already met:

- $q$: the behavior distribution that actually sampled the token, including quantization and possibly older weights. In slime, `rollout_log_probs` from SGLang's `output_token_logprobs` (lesson 5).
- $p_0$: the frozen trainer before the update, the old log probs Megatron recomputes (lesson 6).
- $p_\theta$: the trainable policy in the gradient pass.

PPO's ratio $r = p_\theta / p_0$ limits how far one update moves. A separate behavior ratio $\rho = p_0 / q$ corrects for who sampled. Before any clipping their product is $p_\theta / q$.

$$
\rho_t = e^{\log p_0(a_t) - \log q(a_t)},\qquad w_{\text{TIS}} = \operatorname{clip}(\rho_t, L, U),\qquad w_{\text{ice}} = \rho_t\,\mathbf{1}[L \le \rho_t \le U],\qquad \ell_t \leftarrow \operatorname{sg}(w)\,\ell_t
$$
*The per-token behavior weight and slime's two built-in rules. sg is stop-gradient: the weight scales the token's PPO loss but is not itself differentiated.*

**TIS** (truncated importance sampling) is `--use-tis`. The built-in `vanilla_tis_function` computes $\rho$ from the old log probs and `rollout_log_probs`, clips it to [`--tis-clip-low`, `--tis-clip`] (defaults 0 and 2) and multiplies each token's loss by it. With `--pg-loss-type reinforce`, as in lesson 9's script, the numerator is the detached current policy instead of $p_0$. Capping weights limits outliers but is biased: the guide derives the bias as the mass above $U$ that is cut off, and notes that a per-token weight never corrects the distribution of the prefix that led to the token.

**IcePop**, from the Ling team's [Ring-1T report](https://arxiv.org/abs/2510.18855), keeps $\rho$ inside the band and sets it to zero outside. slime ships it as a TIS callback: `--use-tis --custom-tis-function-path slime.backends.megatron_utils.loss.icepop_function --tis-clip-low 0.5 --tis-clip 2`. The callback zeroes weights but does not renormalize: masked tokens still count in the loss denominator.

**Predict:** Take the token above with rho = 4.0 and the guide's lab settings (TIS clipped to [0, 2], IcePop band [0.5, 2]). What weight does each rule give it?

*Answer:* TIS gives it 2: the weight is capped at U but the token still pushes, with half the correction it asked for. IcePop gives it 0: the token is treated as untrustworthy and contributes nothing. The guide calls these distinct estimators, not two settings of one.

**Animation: Five tokens, three rules (computed with slime's importance_weights)**
1. p0 log probs -0.50, -1.00, -2.00, -0.31, -3.00; SGLang's q log probs -0.50, -1.20, -1.70, -1.70, -2.00. No correction: every token weighs 1, total 5.0.
2. TIS [0, 2]: only token 4 is cut, from 4.01 to 2.0. Total weight 5.33, tis_clipfrac 0.2. Token 5 keeps its small weight 0.37 because the lower bound is 0.
3. IcePop [0.5, 2]: tokens 4 and 5 fall outside the band and get weight 0. Total 2.96 from 3 surviving tokens, clipfrac 0.4, and the denominator still counts 5.

What gets logged: `tis` (the mean $\rho$), `tis_clipfrac` (fraction of tokens whose weight differs from $\rho$), `tis_abs` (mean of $|\rho - 1|$), `ois` (the mean of $p_\theta / p_0$) and `train_rollout_logprob_abs_diff`, the mean of $|\log p_0 - \log q|$, which is 0.578 for the five tokens above. IcePop reuses the same metric names.

Three related switches. `--get-mismatch-metrics` logs the gap without changing the loss; startup asserts that it comes with a `--custom-tis-function-path` such as the helper below. `--use-rollout-logprobs` bypasses the recompute and uses $q$ itself as the old policy. And [examples/train_infer_mismatch_helper](https://github.com/THUDM/slime/blob/main/examples/train_infer_mismatch_helper/README.md) plugs in through `--custom-tis-function-path` with token, sequence or geometric-mean weights, truncate, mask or clip modes, rejection sampling, and a veto that drops a whole sequence if any token's ratio falls below a threshold such as 1e-4.

**R3** (rollout routing replay, [Ma et al. 2025](https://arxiv.org/abs/2510.11370)) is `--use-rollout-routing-replay`. For an MoE model, slime-managed SGLang returns the experts it routed each token to; external engines must be launched with `--enable-return-routed-experts`. Samples carry them as `rollout_routed_experts`, one row per token position except the last, holding the top-k expert ids of every layer as int32 (the dtype slime decodes from SGLang), and the trainer forces those routes in its forward passes. That removes the expert-selection part of the gap, not the numerical part, and means nothing for a dense model.

Storage is concrete: Qwen3-30B-A3B routes 8 experts in each of 48 layers, so 384 int32 ids or 1,536 bytes per token, about 50.3 MB for a 32,768-token sample. Do not confuse it with `--use-routing-replay`, the GSPO paper's variant, which records routes during the trainer's own old-log-prob pass and replays them in the gradient pass without involving SGLang.

**Score centering** (`--use-score-centering`, [the paper](https://arxiv.org/abs/2609.20807)) attacks a different symptom: under $q$ the expected score $\nabla \log p$ is no longer zero, so the baseline stops cancelling. slime stores the sampler's top 128 log probs per token (`--score-centering-top-k`), or the full top-p support, and adds a correction that re-centers the weighted score. It requires the REINFORCE objective (`--pg-loss-type reinforce`, no PPO clip, no GSPO or CISPO), positive temperature, `top_k -1`, `min_p 0`, no sampling penalties or constrained decoding, and an SGLang image built with slime's top-p patch. Lesson 9's example script turns it on together with TIS.

Determinism is related but not the same. `--sglang-enable-deterministic-inference` plus Megatron's `--deterministic-mode` make each side repeatable; making the two sides agree bit for bit is currently supported only for the GLM-5 structure with a patched stack.

> **warn:** A falling `train_rollout_logprob_abs_diff` is not proof of better learning, and a rising `tis_clipfrac` is not fixed by widening the clip: under IcePop every clipped token is lost signal, and under TIS a wider band lets rare tokens dominate. The guide's protocol: hold data, seed and evaluation fixed, change one mechanism at a time, and read reward alongside the mismatch metrics and, when async, staleness.

> **key:** slime treats SGLang as a behavior policy q. TIS caps the correction, IcePop drops out-of-band tokens, R3 removes MoE routing flips at the source, and score centering repairs the baseline. All need rollout log probs on every sample, and all are judged by the same few metrics.

**Quiz:** An FP8-rollout run on an MoE model shows `tis_clipfrac` climbing from 0.002 to 0.1 over a few hundred rollouts while reward stalls. Following slime's guidance, which change comes first?
A. Raise --tis-clip to 20 so fewer tokens are clipped
B. Switch to --use-rollout-logprobs to skip the trainer recompute
C. Enable --use-rollout-routing-replay to remove routing flips at the source, keep TIS, and compare clipfrac and log-prob gap with that single change
D. Turn TIS off, since clipping shows it is not working

*Answer:* C. Enable --use-rollout-routing-replay to remove routing flips at the source, keep TIS, and compare clipfrac and log-prob gap with that single change. On an MoE model a large share of the gap comes from expert selection, which R3 removes; it is independent of TIS. Widening the clip only lets outliers through, bypassing the recompute removes the correction (slime even refuses it with `--use-tis` under the PPO loss), and turning TIS off leaves the gap uncorrected. Change one mechanism at a time and watch the metrics.

**Quiz:** You move an R3 run from slime-managed engines to an external SGLang deployment. Batch conversion now fails with "Rollout routed experts are missing for live sample indices". What fixes it?
A. Drop --use-tis
B. Launch the external engines with --enable-return-routed-experts so responses carry the routes
C. Set --rollout-top-p below 1
D. Convert the model to FP8

*Answer:* B. Launch the external engines with --enable-return-routed-experts so responses carry the routes. slime-managed engines request routed experts automatically; external engines keep their own launch flags. BatchBuilder raises this error when R3 is on and live samples lack rollout_routed_experts.

## Lesson 9: Launching and debugging a slime run

The quick start uses a prebuilt Docker image (`slimerl/slime:latest` or `slimerl/slime:latest-cu130`, both CUDA 13.0 builds) that pins compatible SGLang, Megatron and patch versions; a conda script (`build_conda.sh`) exists for installs without Docker. The model needs two copies: a Hugging Face checkpoint for SGLang and a Megatron **torch_dist** checkpoint for training, because Megatron cannot read Hugging Face checkpoints directly. torch_dist is the recommended format since it re-shards automatically when parallelism changes.

```
# on the host
docker pull slimerl/slime:latest-cu130
git clone https://github.com/THUDM/slime.git && cd slime
# inside the container: install your checkout, then fetch the model
pip install -e . --no-deps
hf download Qwen/Qwen3-4B-Instruct-2507 --local-dir /root/Qwen3-4B-Instruct-2507
# convert HF weights to Megatron torch_dist for --ref-load
source scripts/models/qwen3-4B-Instruct-2507.sh
PYTHONPATH=/root/Megatron-LM python tools/convert_hf_to_torch_dist.py \
    ${MODEL_ARGS[@]} \
    --hf-checkpoint /root/Qwen3-4B-Instruct-2507 \
    --save /root/Qwen3-4B-Instruct-2507_torch_dist
# start Ray and submit train.py (colocated, 8 GPUs)
bash scripts/run-qwen3-4B.sh
```
*Commands from the slime quick start and the search-r1 README; the example script expects the dapo-math-17k data (about 17,000 math problems with integer answers, released with DAPO) and the paths it names.*

The script also uses two more Megatron parallelism flags. **Sequence parallelism** splits the activations of layers such as layer norm and dropout along the sequence across the tensor-parallel GPUs, so each GPU stores only its slice. **Context parallelism (CP)** splits each long sequence across GPUs, each holding a slice of the tokens and exchanging keys and values for attention. A **micro-batch** is the chunk of sequences processed in one forward and backward pass.

**Animation: Reading scripts/run-qwen3-4B.sh (abridged)**
1. Checkpoints: SGLang starts from the HF checkpoint, the reference model loads the converted torch_dist copy, and the actor resumes from --load if it holds a checkpoint, else from --ref-load. A checkpoint is saved every 20 rollouts.
2. Each rollout takes 32 prompts from the prompt and label fields, rendered with the chat template, and samples 8 responses for each, scored by the deepscaler rule-based reward: 32 x 8 = 256 samples.
3. --global-batch-size counts samples, not prompts. 256 samples / 256 per step = 1 optimizer step per rollout, so this run is fully on-policy within a rollout.
4. Every 20 rollouts the policy is evaluated on AIME 2024 and logged under eval/aime (lesson 10).
5. Megatron parallelism passes straight through: TP 2 with sequence parallelism and CP 2. Dynamic batching packs sequences up to 9216 tokens per GPU instead of a fixed micro-batch.
6. The objective (lessons 6 and 8): group-centered rewards without std division, a REINFORCE loss with score centering and TIS, per-token reduction. --use-kl-loss with coefficient 0 adds no penalty but loads the reference model, so its KL is still logged.
7. SGLang runs 2-GPU engines with 70 percent static memory; with --colocate on 8 GPUs that means 4 engines that share GPUs with the Megatron actor.

**Animation: Optimizer steps per rollout (32 prompts x 8 samples)**
1. steps = rollout_batch_size x n_samples_per_prompt / global_batch_size. The example script uses 256, one step per rollout.
2. Halving the global batch doubles the steps. Later steps in the same rollout train on data from an older policy, which is mildly off-policy. --num-steps-per-rollout sets this directly.

Two practical details from the usage guide. First, slime trains on packed variable-length sequences, so you do not set `--seq-length`. Second, the model shape flags (`--num-layers`, `--hidden-size` and so on) come from a model file in `scripts/models/`, which is why the script sources a model file before building its argument arrays.

Because rollout and training are separate engines, slime lets you debug them separately:

- `--debug-rollout-only`: does not load Megatron; only SGLang starts. Use it to tune inference or check that a checkpoint generates sensible text.
- `--debug-train-only`: does not load SGLang; only Megatron starts.
- `--save-debug-rollout-data` then `--load-debug-rollout-data`: freeze one rollout to disk and replay it into training, for example while trying different parallelism settings.

The v0.1.0 blog also lists two CI invariants worth checking in your own runs: on the first rollout the recomputed log probs must exactly equal the reference model's, and the `ppo_kl` of the first training step within each rollout must be exactly 0. `ppo_kl` is the mean over tokens of the old log prob minus the new one, an estimate of the KL (Kullback-Leibler) divergence, a measure of how far one probability distribution is from another that is 0 only when they match. That divergence, from the old policy to the new one, is the average of log old minus log new over tokens drawn from the old policy; the rollout tokens were drawn from that policy (up to lesson 8's engine mismatch), so the plain mean of the difference estimates it. Both invariants follow from the setup: the actor starts from the reference model's weights, and the first step of each rollout trains on data from exactly the current weights, so any non-zero gap points to a bug.

> **tip:** Both invariants need pieces from lesson 6: a reference model, which slime loads only with `--use-kl-loss` or a non-zero `--kl-coef`, and the old log probs recomputed on the actor. Today's CI asserts first-step `ppo_kl` below 1e-8 and, on the very first step, the reference KL loss below 1e-8, skipping the latter with R3 or top-p replay, where the actor and reference legitimately see different routes or supports.

> **tip:** To move this example to separate pools, drop `--colocate` and set `--rollout-num-gpus` (plus actor nodes and GPUs) so the two pools add up to your cluster. To go agentic, add `--custom-generate-function-path` and `--custom-rm-path`; to go fully async, set `--rollout-function-path` to the fully async rollout. Lesson 10 covers how to tell whether the run is working.

**Quiz:** The actor's `--load` directory is empty on the first launch. What does the actor initialize from?
A. Random weights
B. The `--hf-checkpoint`, converted on the fly
C. The `--ref-load` torch_dist checkpoint
D. It refuses to start

*Answer:* C. The `--ref-load` torch_dist checkpoint. The usage guide: if `--load` is unset, missing, or lacks `latest_checkpointed_iteration.txt`, the actor is initialized from the `--ref-load` checkpoint. The HF checkpoint only initializes SGLang.

**Quiz:** Generations look like garbage, and you suspect either the FP8 rollout checkpoint or the weight sync. Which first step isolates the inference side cheaply?
A. Run with `--debug-train-only`
B. Run with `--debug-rollout-only` on a few GPUs to see whether SGLang alone generates coherent text from the checkpoint
C. Increase `--global-batch-size`
D. Disable `--colocate`

*Answer:* B. Run with `--debug-rollout-only` on a few GPUs to see whether SGLang alone generates coherent text from the checkpoint. The debug guide suggests `--debug-rollout-only` with few GPUs to test the quantized checkpoint alone; if it is fine, look at the sync with `--check-weight-update-equal`.

## Lesson 10: Is the run working? Evaluation, metrics, checkpoints and recovery

A run that launches is not a run that works. slime's [experiment guide](https://github.com/THUDM/slime/blob/main/docs/en/get_started/experiment-guide.md) gives an order for deciding:

1. Read generated responses first.
2. Check reward and the reference and trainer log probs.
3. Then inspect train-rollout mismatch and correction clipping or masking.
4. With fully async rollout, inspect staleness.

"A fast run with meaningless rewards is not progress." This lesson covers the tools for each step and what to do when a long run dies.

Metrics go to W&B with `--use-wandb` or TensorBoard with `--use-tensorboard`. Four families matter: `rollout/` (per-rollout means such as `raw_reward`, `response_lengths`, `log_probs`, `ref_log_probs`, and dynamic-sampling drop ratios), `train/` (`loss`, `pg_loss`, `pg_clipfrac`, `ppo_kl`, `kl_loss`, `entropy_loss`, `grad_norm`, and when on, `tis_clipfrac` and `train_rollout_logprob_abs_diff`), `eval/` per held-out dataset, and `perf/` timings (`perf/step_time`, `perf/actor_train_time`, and SGLang request latencies aggregated once per rollout). Fully async runs add `staleness/mean` and `staleness/max`.

To read responses, dump rollouts with `--save-debug-rollout-data /path/rollout_{rollout_id}.pt`; `tools/trace_timeline_viewer.py` renders the per-request timing in those dumps.

**Animation: Four illustrative runs, logged every 20 rollouts**
1. Columns are rollouts 0, 20, 40, 60, 80 and 100. A healthy run (invented numbers for practice, not a measurement): reward and eval rise together, length grows slowly, first-step ppo_kl is exactly 0, mismatch clipping stays tiny.
2. Run B: everything looks fine except first-step ppo_kl, which should be 0 by construction (lesson 6). Something makes the same weights give different log probs.
3. Run C: reward stays near zero while responses keep getting longer and eval falls. The numbers say something is wrong; only the responses say what.
4. Run D: --hf-checkpoint switched to an FP8 checkpoint at rollout 60. tis_clipfrac jumps from 0.001 to 0.09 and keeps rising while reward and eval flatten.

Diagnosing them with the [debug guide](https://github.com/THUDM/slime/blob/main/docs/en/developer_guide/debug.md):

- **Run B.** First-step KL can be non-zero only when p0 comes from a separate pass (lesson 6); then the guide points to non-deterministic kernels, for example Transformer Engine's fused attention under CP (fixed with `--attention-backend flash`) or MoE without `--moe-permute-fusion`. Check that log probs and reference log probs were exactly equal on the first rollout.
- **Run C.** Read responses before touching the algorithm. With almost every group scoring all zeros, those groups carry zero advantage (or are dropped by dynamic sampling) and a few mixed groups steer training. Common causes: an answer format the reward never parses, the wrong `--label-key`, a missing `--apply-chat-template`, or responses cut off at the length limit before they answer.
- **Run D.** The FP8 switch widened the gap between q and p0. Check the checkpoint's `quantization_config` and `--check-weight-update-equal` (lesson 4), then apply lesson 8's corrections one at a time.

Held-out evaluation is built into the synchronous loop. The example script uses:

`--eval-interval 20 --eval-prompt-data aime /root/aime-2024/aime-2024.jsonl --n-samples-per-eval-prompt 16`

`--eval-prompt-data` takes name and path pairs, so several datasets log separately under `eval/`; `--eval-config` takes a YAML file instead. Evaluation has its own sampling flags (`--eval-temperature`, `--eval-top-p`, `--eval-max-response-len`). train.py evaluates once before rollout 0 (not on a resume) unless `--skip-eval-before-train`, then after the weight update of every rollout whose number plus one is a multiple of the interval, and at epoch boundaries. The fully async rollout implements no evaluation, so async runs need a separate evaluation job.

Serving-side metrics are different. slime stores no per-second Prometheus data: SGLang and the router only expose `/metrics` and `/engine_metrics`, so for queue lengths and latency histograms over time you run Prometheus next to the job, scraping the router, with `--storage.tsdb.path` on persistent storage ([observability guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/observability.md)).

**Checkpoints.** `--save DIR --save-interval N` saves after rollout `r` whenever $(r+1)$ is a multiple of N, and also after the last rollout and at epoch boundaries. `--load DIR` resumes from the latest checkpoint there at rollout saved + 1 (lesson 9: if `--load` is empty, the actor starts from `--ref-load`). Recovery needs torch_dist checkpoints with RNG and optimizer state; `--no-save-optim` makes checkpoints smaller but disables resumption unless the optimizer is stateless.

**Retaining recovery data.** The [fault-tolerance guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/fault-tolerance.md) asks for one of two things from the first launch: straw transport (`--rollout-data-transport straw --rollout-data-dir ...`, lesson 7) or `--save-debug-rollout-data` with `{rollout_id}` in the path. Either keeps the generated samples, tokens and reward results of every batch after the last checkpoint.

**Animation: Resubmitting after a Megatron failure (save interval 50)**
1. Rollout 299 finishes: (299 + 1) is a multiple of 50, so the model, optimizer, scheduler and RNG state are saved. Every later batch is persisted by straw as it is built.
2. Training on rollout 340 runs out of GPU memory. The driver and trainers exit, but the Ray cluster, SGLang engines and routers stay up.
3. You change TP, CP, micro-batch or the token budget and resubmit train.py to the same Ray cluster. It finds ServingCluster, the named, detached Ray actor that owns routers and engines and outlives the job, by session identity.
4. New trainers load checkpoint 299 with RNG and optimizer state. Retained batches from 300 on are repartitioned for the new layout and retrained, without regenerating samples or rerunning reward postprocessing.
5. Training catches up, weights are pushed to the retained engines (serving weight versions keep increasing across restarts), and new rollouts continue.

Rules for that resubmission: keep the model, rollout configuration, global batch size and session identity; do not stop Ray, recreate the serving container or run `pkill sglang` between attempts. That matters because example scripts such as run-qwen3-4B.sh begin with exactly those cleanup commands, so skip them when restarting. The session identity is `--rollout-session-id` if set, otherwise derived from the straw directory and run id, the debug-data path, the `--save` path, or the model and rollout configuration, in that order.

Engines are watched too: slime polls SGLang's `/health_generate` (interval, first wait and timeout default to 600 s each, plus a check whenever a rollout finishes), removes failed engines from the router and restarts them before the next weight update.

> **warn:** Recovery has limits. Without straw or rollout dumps you keep the engines but cannot replay batches after the last checkpoint. If the ServingCluster actor or the whole Ray cluster is lost, you start serving again and resume from the checkpoint; node loss and preemption need your scheduler's help. A resume with a different TP or PP layout reinitializes RNG, so it is not bitwise identical.

> **key:** Judge a run in order: responses, reward and log probs, mismatch, staleness, with a held-out eval from the start. Save on an interval you can afford to lose, keep straw or rollout dumps for the batches in between, and resubmit failed training to the same Ray cluster instead of tearing it down.

**Quiz:** A run with `--save-interval 50`, straw transport and no epoch boundary nearby dies while training rollout 340. You resubmit to the same Ray cluster. Where does training resume, and what is lost?
A. From the checkpoint saved after rollout 299; the batches from 300 on are retrained from retained straw data, so no generated samples are lost
B. From rollout 340, because the engines kept their weights
C. From the checkpoint after rollout 300; batch 340 is regenerated
D. From the beginning, because the optimizer state is not saved

*Answer:* A. From the checkpoint saved after rollout 299; the batches from 300 on are retrained from retained straw data, so no generated samples are lost. Saves happen after rollout r when r + 1 is a multiple of 50, so the last one followed rollout 299. The new trainer loads it and retrains every batch after it, including batches that finished training but were never saved. straw kept their samples and rewards; only the training compute since the checkpoint is repeated.

**Quiz:** A fully async agentic run sets `--eval-interval 20` and an AIME eval set, but no eval/ metrics ever appear. Why, and what should you do?
A. Eval runs only every 20 epochs
B. The eval set must be Parquet
C. --n-samples-per-eval-prompt defaults to 0
D. The fully async rollout implements no evaluation, so evaluate saved checkpoints in a separate job

*Answer:* D. The fully async rollout implements no evaluation, so evaluate saved checkpoints in a separate job. The experiment guide and the fully async README both say the continuous queue does not implement evaluation, which would conflict with the continuously running model. Evaluate saved checkpoints separately. --n-samples-per-eval-prompt defaults to 1.

## Sources

- [THUDM/slime on GitHub (README, architecture)](https://github.com/THUDM/slime)
- [slime documentation](https://thudm.github.io/slime/)
- [LMSYS blog: slime, an SGLang-native post-training framework](https://lmsys.org/blog/2025-07-09-slime/)
- [slime v0.1.0 release blog](https://thudm.github.io/slime/blogs/release_v0.1.0.html)
- [slime usage guide](https://github.com/THUDM/slime/blob/main/docs/en/get_started/usage.md)
- [slime customization guide](https://github.com/THUDM/slime/blob/main/docs/en/get_started/customization.md)
- [slime: understand the RL system (placement, async, staleness)](https://github.com/THUDM/slime/blob/main/docs/en/advanced/rl-systems.md)
- [slime delta weight sync](https://github.com/THUDM/slime/blob/main/docs/en/advanced/delta-weight-sync.md)
- [slime weight updater selection (source)](https://github.com/THUDM/slime/blob/main/slime/backends/megatron_utils/update_weight/__init__.py)
- [slime fully async rollout example](https://github.com/THUDM/slime/blob/main/examples/fully_async/README.md)
- [Example launch script run-qwen3-4B.sh](https://github.com/THUDM/slime/blob/main/scripts/run-qwen3-4B.sh)
- [GLM-4.5 technical report (RL infrastructure section)](https://arxiv.org/abs/2508.06471)
- [slime low-precision training and rollout guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/low-precision.md)
- [slime: from policy gradients to train-rollout consistency](https://github.com/THUDM/slime/blob/main/docs/en/advanced/policy-mismatch.md)
- [slime experiment guide (diagnostic order, evaluation)](https://github.com/THUDM/slime/blob/main/docs/en/get_started/experiment-guide.md)
- [slime fault tolerance and recovery](https://github.com/THUDM/slime/blob/main/docs/en/advanced/fault-tolerance.md)
- [slime rollout scheduling: partial, async, distributed](https://github.com/THUDM/slime/blob/main/docs/en/advanced/rollout-scheduling.md)
- [slime observability guide](https://github.com/THUDM/slime/blob/main/docs/en/advanced/observability.md)
- [slime loss.py: policy loss, TIS and IcePop (commit 79aa41a)](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/slime/backends/megatron_utils/loss.py)
- [slime batch_builder.py: reward normalization (commit 79aa41a)](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/slime/data/batch_builder.py)
- [slime retool example generate function (commit 79aa41a)](https://github.com/THUDM/slime/blob/79aa41a884ab0bf65222c94418f6357d3c31192b/examples/retool/generate_with_retool.py)
- [Qwen3-30B-A3B config.json](https://huggingface.co/Qwen/Qwen3-30B-A3B/blob/main/config.json)
- [Ling Team: Every Step Evolves (Ring-1T, IcePop)](https://arxiv.org/abs/2510.18855)
- [Ma et al.: Stabilizing MoE RL by Aligning Training and Inference Routers (R3)](https://arxiv.org/abs/2510.11370)
