# verl: the HybridFlow RL training stack for LLMs

How verl runs RL post-training: one controller drives SPMD WorkerGroups, the V1 trainer moves data through TransferQueue, rollouts are agent loops, and weights stream into sleeping rollout servers.

LLMs and training · Advanced · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/verl

Why it matters: verl is one concrete RL infra stack.

Prerequisites: [RL post-training infrastructure at scale](https://devdump.katkode.com/courses/rl-infra-at-scale.md)

## What you will learn

- Explain why verl runs the RL loop in one controller process but each model's computation SPMD across GPUs
- Trace how @register dispatch modes split a DataProto across a WorkerGroup and gather the results
- Prepare a parquet dataset, route it to a scorer, launch a run, read its metrics and export a Hugging Face model
- Compute responses, mini-batches and optimizer steps per RL step from verl's batch-size config
- Trace a weight update into a sleeping rollout server and size the GPU memory budget of a colocated run
- Choose a V1 trainer mode and staleness bound, and keep separate_async's batch invariant
- Write an agent loop whose response mask trains only on model tokens, with tools configured in verl
- Pick an advantage estimator and rollout-correction mode in config, and compute GAE for a PPO critic

## Lesson 1: Why verl splits the RL loop from the GPU programs

From the RL infrastructure course you know the shape of one RL step for an LLM: the actor **generates** responses, other models **score** them (reward, reference log-probs, values), then the actor (and critic, if any) **trains**. verl is one concrete system for running that loop. It is the open-source implementation of the **HybridFlow** paper (Sheng et al., EuroSys 2025), started by the ByteDance Seed team and now maintained by the verl community under the `verl-project` GitHub organization.

HybridFlow describes RL as a **dataflow graph**. In classic deep RL a node is a small network that fits in one process. In RL for LLMs every node is itself a **distributed program**: training, inference or generation of a multi-billion-parameter model sharded with tensor, pipeline or data parallelism. Every edge becomes a **many-to-many reshard**, because the producer and consumer models can be split across GPUs in different ways.

There are two classic ways to run such a graph.

- **Single controller**: one central process tells every worker what to do. It has a global view, so changing the algorithm is easy, but dispatching every operation of a sharded LLM from one process is too slow.
- **Multi-controller** (SPMD, as in `torchrun` with Megatron-LM; `torchrun` is PyTorch's launcher, which starts one copy of the training script per GPU): every GPU runs its own copy of the program. Dispatch is cheap, but the RL loop must be woven into each model's program as explicit send and receive calls (usually through NCCL, pronounced nickel: NVIDIA's Collective Communications Library, which moves tensors between GPUs), so changing one model's inputs means editing every model that talks to it.

**Animation: Single, multi and hybrid controllers for one PPO step**
1. Multi-controller: each model runs its own SPMD program, and the programs coordinate with point-to-point sends. Computation and data movement are nested in the same code.
2. Pure single controller: one process drives every worker. Easy to change the algorithm, but per-operation dispatch to hundreds of GPUs becomes the bottleneck for LLM-sized models.
3. Hybrid: the controller issues one call per stage (generate, compute values, ...). Inside each WorkerGroup the work runs SPMD, so kernels never wait on the controller.
4. Because the loop only names stages, swapping the actor's engine (say FSDP plus vLLM for Megatron-LM plus SGLang) leaves the controller code untouched.

verl's programming guide frames the same split as **control flow** versus **computation flow**. Control flow is the RL algorithm: roll out, compute advantages, train. Computation flow is the neural network work: forward, backward, optimizer step. verl runs the control flow in a single process and the computation flow in many processes, so the training loop reads like a single-process script:

```
for prompt in dataloader:
    output = actor_rollout_ref_wg.generate_sequences(prompt)
    old_log_prob = actor_rollout_ref_wg.compute_log_prob(output)
    ref_log_prob = actor_rollout_ref_wg.compute_ref_log_prob(output)
    values = critic_wg.compute_values(output)
    rewards = reward_wg.compute_scores(output)
    # runs on the controller process itself
    advantages = compute_advantages(values, rewards)
    output = output.union(old_log_prob).union(ref_log_prob)
    output = output.union(values).union(rewards).union(advantages)
    actor_rollout_ref_wg.update_actor(output)
    critic_wg.update_critic(output)
```
*The PPO loop as written in verl's HybridFlow programming guide (lightly condensed). Each call on a WorkerGroup fans out to many GPU processes. Lesson 9 works through compute_advantages with a critic (GAE).*

> **key:** The controller decides **what runs and in what order**; each WorkerGroup decides **how** it runs on its GPUs. That is why a new algorithm is mostly a change to one Python loop, and a new backend or placement mostly a change to the workers or the config; the two rarely touch.

> **warn:** The split is not free; verl's docs name the cost: data must travel between the controller and the worker processes at every stage. verl runs these processes on Ray, a framework for distributed Python. The controller itself is one remote Ray process (`TaskRunnerV1` in `main_ppo.py`, a `@ray.remote` class) that runs the trainer's `fit`. In the classic trainer whole batches passed through it; the V1 trainer keeps batch tensors in a separate store and hands workers keys (lesson 7).

**Quiz:** A researcher wants to add a second, greedy generation pass per prompt (as ReMax does) to compute a baseline. In verl's design, what has to change?
A. Every worker's SPMD program, because each must know when the extra pass happens
B. Only the controller loop: one more call to the existing generate_sequences with sampling turned off
C. The NCCL communicator setup between actor and critic
D. Nothing: verl decides which passes to run from the model architecture

*Answer:* B. Only the controller loop: one more call to the existing generate_sequences with sampling turned off. Stages are named calls on WorkerGroups, so a new dataflow is a new sequence of calls in the controller. The HybridFlow paper shows PPO, ReMax and Safe-RLHF (which adds a cost model that scores harmfulness) differing only in these few lines. In a multi-controller design the extra pass would have to be threaded through every model's program.

**Quiz:** Why doesn't HybridFlow simply use a single controller for everything, as classic RL frameworks such as RLlib do?
A. Single controllers cannot express data dependencies between models
B. Ray does not support GPU workers
C. Dispatching every operation of a sharded LLM from one central process adds too much overhead; SPMD inside each model avoids it
D. A single controller forces all models to use the same parallelism

*Answer:* C. Dispatching every operation of a sharded LLM from one central process adds too much overhead; SPMD inside each model avoids it. The paper's diagnosis: single-controller frameworks were built for networks of at most hundreds of MB. For LLMs with complex parallelism the central dispatch overhead is too high, so HybridFlow keeps central control only between nodes and lets each node run multi-controller.

## Lesson 2: WorkerGroups, resource pools and DataProto dispatch

verl builds the controller side on **Ray**, which can expose a Python class's methods as remote calls. Ray calls such an object an **actor**: a stateful instance living in its own worker process (unrelated to the RL actor). Three pieces turn Ray's one-call-one-process model into one call that fans out to many GPUs:

- A **Worker** is a Ray actor process bound to one GPU. It owns a model shard and exposes methods such as `init_model`, `compute_log_prob`, `compute_ref_log_prob` and `update_actor`.
- A **ResourcePool** is a set of GPUs, described as a list of processes per node, for example `[8, 8]` for 8 processes on each of 2 nodes.
- A **RayWorkerGroup** launches one Worker per GPU in a pool and acts as a proxy: calling a method on the group calls it on every worker.

Placement is just a mapping. A `ResourcePoolManager` maps each role (actor and rollout, critic, reference, reward model) to a named pool. Roles on the **same** pool are colocated on the same GPUs; roles on **different** pools run on disjoint GPUs. For colocated roles, `create_colocated_worker_cls` fuses several role classes into one Ray actor per GPU, which saves the redundant CUDA and distributed contexts that separate processes would create. A CUDA context is the state the GPU driver keeps for each process (loaded kernels, memory pools), and it costs GPU memory; the distributed context is the process's torch.distributed groups and NCCL communicators.

In PPO the biggest fused role is **ActorRolloutRef**: actor training, rollout generation and the reference policy in one worker class. The docs give two reasons: actor and rollout share GPUs so new weights move fast, and with LoRA (which freezes the base weights and trains only small low-rank matrices added to them) the reference policy is simply the base model with the adapters switched off, so it can live in the same process.

How does one call become many? A worker method is decorated with `@register(dispatch_mode=...)`. The decorator only attaches metadata. When the WorkerGroup is built, `_bind_worker_method` reads it and generates a group-level method from three functions: a **dispatch_fn** that splits the arguments per worker, an **execute_fn** that calls every worker remotely, and a **collect_fn** that merges the results.

**Animation: One call to generate_sequences with DP_COMPUTE_PROTO**
1. The controller calls the method once, as in a single-process script, passing one DataProto with 4 prompts. This is the docs' example; current workers generate via the agent loop and use the N-D dispatch below.
2. dispatch_fn for DP_COMPUTE_PROTO calls DataProto.chunk to split the batch into world_size pieces (world_size is the number of workers in the group), one per worker.
3. execute_fn (execute_all) invokes the method remotely on every worker. Each worker runs its SPMD program on its own chunk.
4. collect_fn concatenates the outputs back into one DataProto, so the controller sees a single result in the original order.

The unit of exchange is **DataProto** (`verl/protocol.py`). It has three fields:

- `batch`: a `TensorDict` (from PyTorch's tensordict library: a dict of tensors that is indexed and split along the batch dimension as one object) whose tensors share the first (batch) dimension, such as `input_ids`, `responses`, `old_log_probs`, `advantages`.
- `non_tensor_batch`: a dict of NumPy arrays with the same length, such as `uid`, `data_source` or ground-truth strings.
- `meta_info`: a plain dict for per-batch facts such as metrics or `global_token_num`.

The controller builds a step's batch by repeatedly calling `union`, which merges keys and raises an error on conflicting values or mismatched batch sizes. The V1 trainer (lesson 7) stores these tensors in TransferQueue and dispatches keys; DataProto still appears where the controller does arithmetic, such as advantages.

**Predict:** The controller has a DataProto of 10 samples for a WorkerGroup of 4 workers with DP_COMPUTE_PROTO. What happens, and how do you make it work?

*Answer:* Each worker gets **3** samples, but only after the caller pads the batch. 10 is not divisible by 4, so `pad_dataproto_to_divisor(data, 4)` appends $4 - (10 \bmod 4) = 2$ copies of the first samples, giving 12. After collecting, `unpad_dataproto(output, 2)` drops the last 2 outputs, so the controller gets back exactly 10 results. Without that padding, `DataProto.chunk` asserts that the length divides evenly and the call fails.

**Animation: Padding before a DP split (simplified from protocol.py's pad_dataproto_to_divisor)**
1. 10 samples arrive for 4 workers.
2. 10 mod 4 is 2, so 2 padding samples are needed to make equal chunks.
3. Padding repeats samples from the front of the batch.
4. Each worker gets 3 samples.
5. After execution, the padded tail is dropped so the controller sees 10 results.

Plain data parallelism is not enough when a worker group also uses tensor or pipeline parallelism, because GPUs in the same tensor-parallel group must see the **same** data. verl's engine workers therefore use `make_nd_compute_dataproto_dispatch_fn(mesh_name)`. Each worker registers its **data-parallel rank** and whether it is a **collect rank**. The batch is split into as many chunks as there are DP ranks, each worker receives its DP rank's chunk, and outputs are gathered only from collect ranks. For the Megatron engine a collect rank is tensor-parallel rank 0 on the last pipeline stage (and context-parallel rank 0; context parallelism splits each sequence across GPUs).

**Animation: Dispatch on 8 GPUs with tensor parallel size 2**
1. 8 workers, TP size 2, so ranks pair up into 4 tensor-parallel groups. The batch must be split by DP rank, not by global rank.
2. dp_rank_mapping is [0,0,1,1,2,2,3,3]: the controller makes 4 chunks and both members of a TP pair receive the same chunk.
3. Both TP ranks compute the same logical output, so only TP rank 0 of each pair is collected. 4 outputs come back and are concatenated in DP order.

> **warn:** Do not read `world_size` as the data-parallel size. On 8 GPUs with TP 2 a WorkerGroup has 8 workers but only 4 data shards. Splitting the batch 8 ways would hand different samples to two GPUs that must run the same sharded matmul together.

**Quiz:** `init_model` is registered with Dispatch.ONE_TO_ALL. What does the controller send to each worker when it calls `wg.init_model()`?
A. A different slice of the arguments to each worker
B. The same arguments, replicated once per worker
C. Arguments only to rank 0, which then broadcasts them
D. Nothing; ONE_TO_ALL methods run on the controller process

*Answer:* B. The same arguments, replicated once per worker. dispatch_one_to_all copies every argument world_size times, so every worker runs the same call. It suits setup methods like init_model. DP_COMPUTE_PROTO is the mode that splits a DataProto into per-worker chunks.

**Quiz:** Two roles are mapped to the same ResourcePool and fused with create_colocated_worker_cls. What is the main effect?
A. Both roles run in one Ray actor per GPU and share one CUDA and distributed context
B. Both roles get disjoint halves of the pool's GPUs
C. The roles run concurrently on the GPU with separate memory pools
D. The roles are forced to use the same model weights

*Answer:* A. Both roles run in one Ray actor per GPU and share one CUDA and distributed context. Same pool means same GPUs; fusing the classes avoids one process per role per GPU. The roles still run one after another in the order the controller calls them. Disjoint GPUs require different pools.

## Lesson 3: Quickstart, end to end: data, reward, launch, logs and export

Before the internals, run a job. Take one row of GSM8K (Grade School Math 8K, OpenAI's set of 7,473 training and 1,319 test word problems with numeric answers): the question "Natalia sold clips to 48 of her friends in April, and then she sold half as many clips in May..." and an answer that ends `#### 72`. verl cannot train on that row directly. It needs a record that says which scorer to use, what chat message to send, and what the right answer is, stored in **Parquet**, a columnar table file format that is fast to read.

verl's data guide asks for five fields per row:

1. `data_source`: the dataset's name, which selects the reward function.
2. `prompt`: a list of chat messages in Hugging Face chat format; the dataset class applies the model's chat template and tokenizes it.
3. `ability`: a task category label.
4. `reward_model`: `style` ("rule" here) and `ground_truth`, the extracted answer the scorer compares against.
5. `extra_info`: anything else about the row, such as split and index.

Each dataset gets a small script whose `make_map_fn` builds these records; verl ships scripts for GSM8K, MATH, HellaSwag and others in `examples/data_preprocess/`.

**Animation: make_map_fn on the first GSM8K training row**
1. datasets.map calls process_fn once per row with its index. Row 0 of the train split arrives.
2. The prompt asks for the answer after four hashes, which is exactly what the scorer will look for.
3. extract_solution runs the regex '#### (number)' on the reference answer and strips commas.
4. The record: data_source picks the scorer, prompt is one user message, ground_truth is 72. extra_info in the real script also keeps the raw question and answer.

```
columns: ['data_source', 'prompt', 'ability', 'reward_model', 'extra_info']
openai/gsm8k | user | Natalia sold clips to 48 of her friends in April, and then s... | {'style': 'rule', 'ground_truth': '72'} | 0
openai/gsm8k | user | Weng earns $12 an hour for babysitting. Yesterday, she just ... | {'style': 'rule', 'ground_truth': '10'} | 1
```
*Real output: the make_map_fn from examples/data_preprocess/gsm8k.py run on the first two training rows (CPU), written to train.parquet with pyarrow and read back. The full dataset is the same call: python3 examples/data_preprocess/gsm8k.py --local_save_dir ~/data/gsm8k.*

At training time each finished response is scored by `default_compute_score`, which dispatches on the row's `data_source`: `openai/gsm8k` goes to the `gsm8k` scorer, the MATH sources to `math_reward`, `aime*` and `math_dapo` to `math_dapo`, and so on. The GSM8K scorer is strict by default: it looks in the last 300 characters for `#### number` and compares the last match with `ground_truth` as a string. An unmapped `data_source` raises `NotImplementedError` unless you set a fallback with `reward.preset=<name>`. For your own rule, write a function and point `reward.custom_reward_function.path` (and `.name`, default `compute_score`) at it.

```
# my_reward.py
def compute_score(data_source, solution_str, ground_truth, extra_info=None):
    # 1.0 if the last line contains the reference answer, else 0.0
    last = solution_str.strip().splitlines()[-1] if solution_str.strip() else ""
    return 1.0 if ground_truth in last else 0.0
```
*The documented signature for a custom reward function. data_source and ground_truth come from the parquet columns.*

```
correct, #### format         -> 1.0
right number, no ####        -> 0.0
wrong number, #### format    -> 0.0
'#### 1,072' vs gt '1072'    -> 1.0
unmapped data_source         -> NotImplementedError: Reward function is not implemented for data_source='my_math_set'
```
*Real output of verl's own default_compute_score on sample responses (ground truth 72 unless noted), run on CPU. A correct number without the four hashes earns nothing.*

Launch with `python3 -m verl.trainer.main_ppo` and overrides. The config uses Hydra, Meta's open-source config framework: defaults live in YAML files, and each `key.subkey=value` argument overrides one of them. The config tree has a few groups: `data` (files, batch size, prompt and response lengths), `actor_rollout_ref` (`model` path, `actor` optimizer and mini-batches, `rollout` engine and sampling, `ref`), `critic` (only when the algorithm uses one), `reward`, `algorithm` (advantage estimator, KL) and `trainer` (GPUs, logging through `trainer.logger` to the console, wandb, swanlab, mlflow or tensorboard, checkpoints). The quickstart trains Qwen2.5-0.5B-Instruct with PPO on one GPU with at least 24 GB. On several nodes, start a Ray cluster first (`ray start --head` on one node, `ray start --address=<head address>` on each other node), then submit the same command with `ray job submit` to the head's dashboard address (port 8265) and set `trainer.nnodes`.

```
python3 -m verl.trainer.main_ppo \
  data.train_files=$HOME/data/gsm8k/train.parquet \
  data.val_files=$HOME/data/gsm8k/test.parquet \
  data.train_batch_size=256 \
  data.max_prompt_length=512 data.max_response_length=512 \
  actor_rollout_ref.model.path=Qwen/Qwen2.5-0.5B-Instruct \
  actor_rollout_ref.actor.optim.lr=1e-6 \
  actor_rollout_ref.actor.ppo_mini_batch_size=64 \
  actor_rollout_ref.actor.ppo_micro_batch_size_per_gpu=4 \
  actor_rollout_ref.rollout.name=vllm \
  actor_rollout_ref.rollout.gpu_memory_utilization=0.4 \
  critic.model.path=Qwen/Qwen2.5-0.5B-Instruct critic.optim.lr=1e-5 \
  critic.ppo_micro_batch_size_per_gpu=4 \
  algorithm.kl_ctrl.kl_coef=0.001 \
  trainer.logger=console trainer.n_gpus_per_node=1 trainer.nnodes=1 \
  trainer.save_freq=10 trainer.test_freq=10 trainer.total_epochs=15
```
*The quickstart PPO command, condensed from the docs. It needs an NVIDIA GPU with at least 24 GB.*

The batch arithmetic, by the rules lesson 4 uses. PPO samples one response per prompt (`rollout.n` defaults to 1), so a step has 256 responses. A mini-batch of 64 gives $256 / 64 = 4$ actor optimizer steps per RL step, and the critic's mini-batch defaults to the actor's, so 4 critic steps too. With 4 sequences per micro-batch on one GPU, each optimizer step accumulates gradients over $64 / 4 = 16$ micro-batches. An epoch is $\lfloor 7473 / 256 \rfloor = 29$ steps (the train loader drops the last partial batch), so 15 epochs are 435 steps. Checkpoints happen every 10 steps and on the last one: 44 of them, the last at step 435.

Read the logs by stage. **Reward**: `critic/score/mean` is the average scorer output (`critic/rewards/mean` adds any in-reward KL). **Length**: `response_length/mean`, and `response_length/clip_ratio`, the fraction of responses that hit `max_response_length`, which were cut off before they could answer. **Policy**: `actor/pg_clipfrac`, the fraction of tokens where the PPO clip was active; `actor/ppo_kl`, the mean gap between the old and current log-probs; `actor/entropy`, the policy's average token entropy. **Time**: `timing_s/<stage>` per stage (`gen`, `old_log_prob`, `ref`, `values`, `adv`, `update_critic`, `update_actor`, `update_weights`, `step`) and `perf/throughput`, tokens per second per GPU. Validation scores appear under `val-core/<data_source>/` every `test_freq` steps.

**Animation: Where one quickstart PPO step's time went (sample log)**
1. Step 0 of the sample log printed in verl's quickstart doc (older metric names timing/...; now timing_s/...). Generation is the largest single stage even for a 0.5B model.
2. The two updates together (36 s) exceed generation here because PPO trains a critic as large as the actor. Advantage math on the controller is about 0.1 s.

> **warn:** Watch for runs that look busy but learn nothing. A `critic/score/mean` stuck at 0 means no response ever matched the scorer; `response_length/clip_ratio` near 1 means most responses are truncated before the `#### answer`, so even correct reasoning scores 0; and in GRPO (lesson 4) a group whose responses all get the same reward gives zero advantage. The GRPO and RLVR course's lesson 7 covers entropy collapse and the other training-dynamics failures.

Checkpoints go to `checkpoints/<project_name>/<experiment_name>/global_step_<N>/actor` (and `critic`), as per-rank model, optimizer and extra-state shards for FSDP, with `latest_checkpointed_iteration.txt` at the top. `trainer.resume_mode` is `auto` by default (resume from the latest checkpoint in that directory), `disable`, or `resume_path` with `trainer.resume_from_path`. The shards are not a Hugging Face model; `verl.model_merger` converts them, for FSDP or Megatron checkpoints (either engine can also write a Hugging Face copy at save time by adding `hf_model` to `checkpoint.save_contents`; Megatron needs megatron-bridge for it).

```
python3 -m verl.model_merger merge \
    --backend fsdp \
    --local_dir checkpoints/verl_examples/gsm8k/global_step_435/actor \
    --target_dir checkpoints/verl_examples/gsm8k/global_step_435/actor/huggingface
```
*Merging the last FSDP actor checkpoint into a Hugging Face model (verl_examples and gsm8k are the default project and experiment names). Use --backend megatron for Megatron shards.*

**Quiz:** A new GSM8K-style run shows critic/score/mean at exactly 0 from step 1 while response_length looks normal. Which two things should you check first?
A. The learning rate and the KL coefficient
B. Whether data_source routes to the scorer you meant, and whether responses contain the answer in the form that scorer extracts
C. The number of GPUs and the rollout tensor-parallel size
D. Whether the checkpoint directory exists

*Answer:* B. Whether data_source routes to the scorer you meant, and whether responses contain the answer in the form that scorer extracts. A score of exactly 0 before any learning means the scorer never matched. Either data_source sent rows to a different scorer (say GSM8K's strict '#### number' rule for data that answers in LaTeX boxes), or the prompt never asks for the format the scorer extracts. Optimizer settings cannot make step 1 zero.

**Quiz:** You rerun the quickstart with a new trainer.experiment_name and the default resume_mode. Where does it start?
A. From the latest checkpoint of the previous experiment
B. From step 435, because total_epochs is unchanged
C. It fails because resume_mode requires resume_from_path
D. From step 1: auto looks only in this experiment's checkpoint directory, which is empty

*Answer:* D. From step 1: auto looks only in this experiment's checkpoint directory, which is empty. default_local_dir is checkpoints/<project>/<experiment>, so a new experiment name points auto at an empty directory and training starts fresh. To continue another run, use resume_mode=resume_path with trainer.resume_from_path set to its global_step folder.

## Lesson 4: One GRPO step through the V1 trainer, call by call

The `main_ppo` entry point from lesson 3 starts `TaskRunnerV1`, a Ray actor (lesson 2) that picks a trainer by `trainer.v1.trainer_mode` (default `sync`, the `PPOTrainerSync` class) and calls its `fit()`: the single controller. The classic `RayPPOTrainer` has been removed from main (`trainer.use_v1` survives only as a deprecated compatibility flag). V1 runs the same stages as the classic trainer, but batch tensors live in TransferQueue and each WorkerGroup call carries keys (lesson 7 explains the store); this lesson follows the stages. PPO and GRPO share the trainer; GRPO is mostly configuration. The official GRPO example for Qwen3-8B on 8 GPUs sets, among others:

```
python3 -m verl.trainer.main_ppo \
  algorithm.adv_estimator=grpo \
  algorithm.use_kl_in_reward=False \
  data.train_batch_size=1024 \
  data.max_prompt_length=1024 \
  data.max_response_length=2048 \
  actor_rollout_ref.model.path=Qwen/Qwen3-8B \
  actor_rollout_ref.actor.optim.lr=1e-6 \
  actor_rollout_ref.actor.ppo_mini_batch_size=256 \
  actor_rollout_ref.actor.use_kl_loss=True \
  actor_rollout_ref.actor.kl_loss_coef=0.001 \
  actor_rollout_ref.actor.kl_loss_type=low_var_kl \
  actor_rollout_ref.rollout.name=vllm \
  actor_rollout_ref.rollout.tensor_model_parallel_size=2 \
  actor_rollout_ref.rollout.gpu_memory_utilization=0.6 \
  actor_rollout_ref.rollout.n=5 \
  trainer.n_gpus_per_node=8 trainer.nnodes=1
```
*Selected overrides from examples/grpo_trainer/run_qwen3_8b_fsdp.sh (GPU defaults).*

Batch sizes are counted in **prompts**. `data.train_batch_size=1024` with `rollout.n=5` yields $1024 \times 5 = 5120$ responses per step. `ppo_mini_batch_size=256` is also in prompts: the trainer multiplies it by `n`, so each optimizer step sees $256 \times 5 = 1280$ responses, and with `ppo_epochs=1` (one pass over the step's responses) the actor takes $5120 / 1280 = 4$ optimizer steps per RL step. Micro-batch settings (`ppo_micro_batch_size_per_gpu`, or `use_dynamic_bsz`, where bsz is short for batch size, with `ppo_max_token_len_per_gpu`) only cap memory per forward pass; the GRPO docs note they should not change the algorithm.

**Animation: Order of work in one synchronous GRPO step**
1. Schematic durations, not measurements. The controller registers each prompt's uid in TransferQueue and hands the batch to the agent loop manager, which starts n sessions per prompt against vLLM or SGLang servers on the same GPUs.
2. Rule-based rewards are scored by reward workers as each trajectory finishes. Once the batch is ready, the rollout replicas sleep: KV cache and weights leave GPU memory.
3. The actor recomputes old log-probs under its training engine, then the reference model computes reference log-probs for the KL loss. Both are forward passes only.
4. compute_advantage runs on the controller itself: cheap arithmetic over the gathered batch, grouped by each prompt's uid.
5. update_actor runs the 4 mini-batch optimizer steps computed above on the training engine (FSDP or Megatron).
6. update_weights wakes the rollout's weight memory, streams the new actor parameters into it, and only then restores the KV cache, ready for the next step.

Rollout goes through the **agent loop**. The trainer calls `AgentLoopManager.generate_sequences`; the manager splits the prompts across `AgentLoopWorker`s, and each worker starts `rollout.n` coroutines per prompt, one `AgentLoopBase.run` session each. Generation requests go to vLLM or SGLang **server** instances, choosing the server with the fewest requests on the first turn and sticking to it for later turns. A single-turn prompt is just the simplest agent loop; lesson 8 writes a multi-turn one with tools.

Rewards come from the **reward loop**, verl's default reward path: as each trajectory finishes, its agent loop worker sends it to one of `reward.num_workers` (default 8) reward workers, so scoring overlaps the rest of rollout. Lesson 3 showed how a row's `data_source` picks the scorer and how to plug in your own `compute_score`. A reward model colocated on the training GPUs is the exception: the trainer scores the sampled batch in a separate step (`_compute_reward_colocate`).

When the dataloader yields a batch, the controller gives each prompt a unique `uid`. The agent loop worker runs n sessions for it and stores each result in TransferQueue under the key `{uid}_{session}_{index}`, so the n responses share their prompt's uid. `compute_grpo_outcome_advantage` sums each response's token rewards into one score, groups scores by `uid`, and computes $(r - \text{mean}) / (\text{std} + 10^{-6})$ with PyTorch's sample standard deviation, which divides the summed squared deviations by n minus 1 instead of n. The $10^{-6}$ keeps the division finite when every response in a group gets the same reward and std is 0. With `norm_adv_by_std_in_grpo=False` it computes only $r - \text{mean}$, the advantage Dr. GRPO uses.

For the figure's first prompt, rewards 1, 0, 0, 1, 0 give mean 0.4. The squared deviations 0.36, 0.16, 0.16, 0.36, 0.16 sum to 1.2; 1.2 over 4 is 0.3, and its square root is 0.548. A correct answer gets 0.6 over 0.548, about 1.095.

**Animation: From 2 prompts to 10 GRPO advantages**
1. Two prompts enter the step, each tagged with a uid.
2. The agent loop worker starts 5 sessions per prompt; the 10 responses are stored under keys such as p0_0_0 to p0_4_0, so each keeps its prompt's uid.
3. Rule-based rewards: p0 gets 2 of 5 right; p1 gets all 5 right.
4. p0: mean 0.4, sample std 0.548, so correct answers get 1.095 and wrong ones -0.730. p1: every reward equals the mean, so all 5 advantages are 0 and the group gives no gradient.

**Predict:** Before computing log-probs, the V1 trainer reorders the batch (`_balance_batch`) so every DP rank gets a similar number of tokens. Does this reordering scramble GRPO's groups?

*Answer:* No. Reordering changes which samples land on which rank and in which mini-batch, but advantages are grouped by `uid`, not by position, so each response still gets its own group's mean and std. What reordering can change is mini-batch composition, which affects the loss computation, not the advantages. (The balancing algorithm itself is the RL infrastructure course's lesson 5.)

> **warn:** Read the source, not just the prose. verl's GSM8K example page says the scorer gives 0.1 for a well-formatted wrong answer, but in the current `gsm8k.py` the default `format_score` is 0.0 (the quickstart page also says 0.0). A silent difference like that changes what the policy is rewarded for.

> **tip:** Old log-probs are recomputed by the training engine by default, because the inference engine's numbers can differ slightly. `algorithm.rollout_correction` can instead reuse the rollout's own log-probs (**bypass mode**) and can reweight or drop tokens whose engine and trainer probabilities disagree. Lesson 9 gives the formulas and the presets.

**Quiz:** data.train_batch_size=512, rollout.n=8, actor.ppo_mini_batch_size=128, ppo_epochs=1. How many actor optimizer steps happen per RL step?
A. 32
B. 1
C. 4
D. 8

*Answer:* C. 4. 512 prompts x 8 = 4096 responses. The mini-batch is 128 prompts, which the trainer scales to 128 x 8 = 1024 responses. 4096 / 1024 = 4 optimizer steps. Reading ppo_mini_batch_size as responses would give 32, the common mistake.

**Quiz:** You halve actor.ppo_micro_batch_size_per_gpu to fix an out-of-memory error. What happens to the learning dynamics?
A. Nothing in principle: micro-batches only split each mini-batch into smaller forward and backward passes with gradient accumulation
B. Each optimizer step now sees half as many responses
C. The number of optimizer steps per RL step doubles
D. GRPO groups get split across micro-batches, which corrupts the advantages

*Answer:* A. Nothing in principle: micro-batches only split each mini-batch into smaller forward and backward passes with gradient accumulation. Micro-batching is like gradient accumulation: it trades speed for memory. The mini-batch size, which sets samples per optimizer step, is unchanged. Advantages were already computed on the controller before update_actor, so splitting groups across micro-batches does not affect them.

## Lesson 5: Weight handoff: from 3D-HybridEngine to sleep, wake and streaming

The actor does two very different jobs. **Training** needs gradients and optimizer states, so it uses large model-parallel groups to fit. **Generation** holds only weights and KV cache, and the paper found it usually runs best with smaller tensor-parallel (TP) and pipeline groups and more data-parallel replicas. The HybridFlow paper measured this on 16 GPUs with training groups 1-8-2 (pipeline 1, tensor 8, data parallel 2, always in that order): a generation TP of 2 cut 7B generation latency by 60.3%, and keeping training's TP of 8 gave the worst latency.

HybridFlow's answer was the **3D-HybridEngine**: run both stages on the same GPUs and reshard in place, choosing the generation groups so that each GPU's generation shard already contains its training shard, so the only traffic is one all-gather inside small groups and no GPU keeps a second copy. The RL infrastructure course (lesson 6) derives that design and its per-GPU volumes from the paper's Table 2, so they are not repeated here. Today's verl takes a different route. Its rollout is a separate vLLM or SGLang server with its own tensor parallelism, colocated on the training GPUs (`actor_rollout_ref.hybrid_engine: true`), and the two take turns: the server **sleeps** while the trainer works and **wakes** to receive new weights.

In the synchronous V1 trainer the turns are two hooks. When a batch has been sampled, `on_sample_end` calls `sleep_replicas()`: the inference engine frees its KV cache and weights (vLLM's sleep mode and SGLang's memory release, covered in the RL infrastructure course's lesson 4). When the actor update ends, `on_step_end` calls `update_weights`. With colocated rollout the checkpoint-engine backend is `naive`: each training rank hands weights straight to the inference worker on its own GPU. The figure follows one GPU.

**Animation: update_weights on one colocated GPU (naive backend)**
1. After sampling, the controller puts the rollout replicas to sleep, so the KV cache and rollout weights leave GPU memory before training starts.
2. The actor trains with the GPU to itself: log-probs, advantages and the optimizer steps of lesson 4.
3. update_weights first re-allocates only the rollout's weight memory. The KV cache stays freed, because it is the largest allocation and is not needed yet.
4. The engine yields one parameter at a time; FSDP all-gathers it to a full tensor, copies it into a fixed bucket, and passes the bucket by CUDA IPC handle. vLLM's loader takes its own TP slice.
5. The stream ends by clearing the server's cached prefixes, since entries computed by old weights are stale. With param_offload the trainer moves its parameters to CPU, then all trainer ranks meet at a barrier.
6. Only now does the KV cache come back. The barrier guarantees no GPU wakes its KV cache while a peer rank still holds training memory. The servers are ready for the next rollout.

```
async def update_weights(self, global_steps=None):      # verl/workers/engine_workers.py, condensed
    if self.config.rollout.free_cache_engine:
        await self.rollout.resume(tags=["weights"])          # 1. weights memory only
    params, peft_config = self.actor.engine.get_per_tensor_param()   # generator, one tensor at a time
    await self.rollout.update_weights(params, peft_config=peft_config,
                                      global_steps=global_steps)     # 2. bucketed IPC stream
    if self.actor.engine.is_param_offload_enabled:
        self.actor.engine.to("cpu", model=True, optimizer=False, grad=False)  # 3. free trainer weights
    torch.cuda.empty_cache()
    if self.config.rollout.free_cache_engine:
        await asyncio.to_thread(torch.distributed.barrier)  # all ranks offloaded
        await self.rollout.resume(tags=["kv_cache"])         # 4. KV cache last
```
*The naive (colocated) path of update_weights, condensed from the source; LoRA branches and logging removed. It needs GPUs and a running rollout server.*

The stream is bounded by a **bucket**: one GPU buffer of `rollout.checkpoint_engine.update_weights_bucket_megabytes` (2048 MB in the shipped rollout config). The sender shares the buffer's CUDA IPC handle once over a local ZMQ socket (ZeroMQ, a messaging library), then copies tensors into it at aligned offsets. When the next tensor does not fit, it sends the bucket's metadata (names, shapes, offsets) and waits for the receiver to acknowledge before reusing the buffer. A tensor bigger than the whole bucket is sent on its own. So the extra memory during a handoff is about one bucket plus one full tensor, never a second copy of the model.

**Animation: Filling buckets (simplified from bucketed_weight_transfer.py)**
1. Toy sizes, bucket capacity 8 units. Tensor A (3 units) fits in the empty bucket.
2. B (4 units) still fits: 3 + 4 = 7 is at most 8.
3. C (2 units) would make 9, so the bucket holding A and B is flushed first, then C starts a new one.
4. D (9 units) does not fit, so [C] is flushed; D is larger than the whole bucket, so it is sent directly.
5. E (1 unit) goes into the empty bucket, which is flushed when the stream ends.

Worked numbers for Qwen3-8B (8,190,735,360 parameters; 36 layers; vocabulary 151,936 by hidden size 4,096), from a script that replays the bucket rule over the model's real tensor shapes. In bf16 the stream is 16.4 GB: 8 buckets at 2048 MB, and the largest tensors (the embedding and the output head) are 1,187 MiB each. That is the size for bf16 weights, but it is not the default. verl's FSDP engine keeps parameters in fp32 (`model_dtype: fp32`), its exporter yields them as stored, and the sender deliberately does not cast them (some parameters, such as MoE gates, must stay fp32; the rollout casts on load). So by default the stream is 32.8 GB: 14 buckets, and the two 2,374 MiB tensors exceed the bucket and go directly. The engine all-gathers one parameter at a time, so the transient peak is the rollout's own weights plus one bucket plus one full tensor.

**Animation: Qwen3-8B weight stream: number of filled buckets**
1. Computed by replaying the bucket rule over Qwen3-8B's tensor shapes; bars count filled buckets. Smaller buckets mean more round trips; fp32 doubles the bytes. In every case except bf16 at 2048 MB, the two largest tensors also go as direct sends.

**Predict:** A colocated run crashes with out-of-memory during `update_weights`, not during rollout or training. The order of moves is: wake weights, stream, offload trainer parameters, barrier, wake KV cache. Which step would run out first if the barrier were removed, and why?

*Answer:* Waking the **KV cache**. It is the largest allocation (most of the rollout's `gpu_memory_utilization` budget). Every trainer rank first frees what it can (its parameters only if `param_offload` is on, which is off by default, plus cached blocks via `empty_cache`), but ranks finish at different times; without the barrier, one rank's leader could wake the rollout's KV cache on GPUs whose trainer rank has not offloaded yet. The source comment says exactly this: local synchronization alone cannot prevent OOM on peers. Lesson 6 sizes the budget that has to fit.

Disaggregated runs (rollout on its own GPUs, lesson 7) cannot pass CUDA IPC handles, so the checkpoint engine sends weights over the network. Backends: `naive` (colocated only), `nccl` (all-gather then broadcast over NCCL, fixed clusters), `nixl` and `mooncake` (ring point-to-point; nixl targets elastic rollout), `hccl` for Ascend NPUs, and `kimi_ckpt_engine`. The checkpoint-engine README reports about 7 s, or 8.25 GB/s, to push Qwen3-30B-A3B weights with NCCL across 4 x 8 H100s on 400 Gbps InfiniBand.

**Delta weight sync** (`checkpoint_engine.backend=delta_sharded`) exploits how little an RL step changes. The doc reports that over 99% of bf16 weight bytes are unchanged step over step (about 1 to 3% change for dense models). Each trainer rank byte-compares **its own shard** against a pinned CPU snapshot, gathers only the changed (position, value) pairs to rank 0, and broadcasts them in buckets; the receiver applies them and verifies a checksum, so the update is bit-exact. The first sync is a dense seed. It applies to disaggregated bf16 SGLang rollout (vLLM uses `vllm_sparse_nccl` instead) with FSDP1, FSDP2 or TorchTitan trainers; Megatron support is on the roadmap.

**Animation: Weight sync per step: full NCCL broadcast versus delta_sharded**
1. Full-weight NCCL broadcast, per step, as measured in verl's delta-sync doc. Rows come from different sessions and hardware, so compare each row only with itself.
2. delta_sharded on the same rows: 0.59, 6.2, 7.1 and 2.24 s. The tiny model on one NVLink node gains nothing (1.0x); gains grow with model size, network distance and MoE sparsity.

> **key:** Today's handoff in one line: sleep frees the rollout, the trainer updates, then weights come back first, stream in by bucket and are sliced by the inference engine's own loader, the trainer's memory leaves, and the KV cache comes back last. Across GPU pools the same stream goes over a checkpoint engine, optionally as a sparse delta.

**Quiz:** You raise `update_weights_bucket_megabytes` from 512 to 4096 on a colocated run. What changes?
A. The rollout keeps two full copies of the weights during the handoff
B. The KV cache is restored before the weights
C. Fewer bucket round trips, at the cost of a larger transient buffer on every GPU during the handoff
D. Each tensor is cast to bf16 before sending

*Answer:* C. Fewer bucket round trips, at the cost of a larger transient buffer on every GPU during the handoff. The bucket is one reusable buffer: a bigger one means fewer metadata-and-acknowledge round trips but more GPU memory held while streaming. Nothing about the order of moves or the dtype changes, and no second copy of the model is ever built.

**Quiz:** Which run gains least from `delta_sharded` weight sync?
A. Qwen3-235B-A22B MoE with trainer and rollout on separate nodes
B. Qwen3-0.6B with trainer and rollout on one NVLink node
C. Qwen2.5-72B with trainer and rollout on separate nodes
D. Qwen3-8B with FSDP2 across 2 trainer and 2 rollout nodes

*Answer:* B. Qwen3-0.6B with trainer and rollout on one NVLink node. The doc measured 0.59 s versus 0.61 s for the 0.6B model inside one node: a full broadcast is already cheap on a fast local link with a small model. The multi-node runs saw about 1.3x to 21x because the full broadcast pays a full-model materialization that grows with size.

## Lesson 6: Backends, placement and tuning verl in practice

verl separates the **training engine** from the **rollout engine**, and you choose each in config.

- Training: the default `model_engine: dp` uses PyTorch FSDP (`actor.strategy` is `fsdp` or `fsdp2`). `model_engine=megatron` switches the actor, reference and critic to Megatron-LM, set with fields such as `actor_rollout_ref.actor.megatron.tensor_model_parallel_size` and `pipeline_model_parallel_size`. The repo also ships torchtitan (PyTorch's own large-scale training library) and VeOmni (ByteDance's training framework for multimodal models) engines.
- Rollout: `actor_rollout_ref.rollout.name` picks the inference engine, such as `vllm` or `sglang`, with its own `tensor_model_parallel_size`.

The README pitches Megatron for scale: its news section reports the Megatron backend running large MoE models such as DeepSeek-671B and Qwen3-235B, and it also lists AMD and Huawei Ascend hardware next to NVIDIA, vision-language models such as Qwen2.5-VL, and multi-GPU LoRA RL to save memory. The GRPO examples reflect the split: the Qwen3-8B FSDP script uses rollout TP 2, while the Qwen3-8B Megatron script defaults to actor TP 2 and PP 2 with rollout TP 2. Training and rollout parallelism are configured independently, which is why lesson 5's handoff must let the inference engine slice weights itself.

Where each model runs is a grouping problem. PPO has 4 models (actor, critic, reference, reward model), and a placement says which of them share GPUs: a partition of the 4 into groups. The number of ways to partition n items is the **Bell number** $B_n$. For 4 items: 1 way with all together, 4 ways as 3 plus 1, 3 ways as 2 plus 2, 6 ways as 2 plus 1 plus 1, and 1 way all apart, so $B_4 = 1 + 4 + 3 + 6 + 1 = 15$.

verl does **not** search these placements: the paper's auto-mapping algorithm is not in the code. The V1 trainer builds a `ResourcePoolManager` from a fixed mapping. Actor, rollout, reference and critic all go on `global_pool` (`trainer.nnodes` x `trainer.n_gpus_per_node`); a reward model gets its own `reward_pool` only if `reward.reward_model.enable_resource_pool` is set; distillation adds a teacher pool; and `separate_async` (the V1 trainer's mode that generates on its own GPUs while training runs, lesson 7) adds a standalone rollout pool sized by `actor_rollout_ref.rollout.nnodes` and `n_gpus_per_node`. You pick one of these placements in config and size the pools yourself.

**Animation: Placement: colocated versus split resource pools**
1. Default (hybrid_engine: true): every role shares one pool and the stages time-share the GPUs. This is DeepSpeed-Chat's placement in the paper's taxonomy.
2. The paper counts every way to group PPO's 4 models into colocated sets: the Bell number B4 = 15 placements, from all-colocated to all-separate (OpenRLHF's original design).
3. Async modes give rollout its own GPUs: the V1 trainer's separate_async mode (lesson 7), with rollout nodes set by actor_rollout_ref.rollout.nnodes. New weights reach the rollout servers through a checkpoint engine such as NCCL.

Why split at all? In synchronous training the update must wait for the **longest** response. The README of verl's one-step-off recipe reports that in DAPO 32B training (DAPO, Decoupled Clip and Dynamic Sampling Policy Optimization, is a GRPO variant from ByteDance Seed; 32B is the model size), rollout took about 70% of total time, and adding GPUs did not shorten it. The one-step-off trainer generates batch $k+1$ while training on batch $k$, so samples come from weights one step old: a deliberate, bounded staleness. That recipe and the fully async one now live in the separate verl-recipe repository, pinned to verl v0.9.1; mainline async training is the V1 modes of lesson 7.

**Animation: Synchronous colocated versus one-step-off (schematic)**
1. Schematic, using the 70/30 rollout-to-train split from the DAPO 32B note. Colocated: generate, then train, strictly alternating on the same GPUs.
2. One-step-off: rollout GPUs start batch 2 while trainer GPUs train on batch 1. Batch 2 used pre-update weights, so it is one step stale. Durations are reused only for illustration; real phase times depend on how the GPUs are split.

The paper reported large end-to-end gains from the whole design (hybrid controller, 3D-HybridEngine and auto-mapping, the paper's algorithm that searches placements and GPU counts for each model and keeps the fastest predicted plan) over the RLHF systems of its time, measured on PPO across 7B to 70B models.

**Animation: HybridFlow PPO throughput speedups reported in the paper**
1. Average PPO speedups: 3.67x over DeepSpeed-Chat, 3.25x over OpenRLHF and 12.52x over NeMo-Aligner. NeMo-Aligner's gap came mainly from generation without a KV cache, up to 81.2% of its iteration time.
2. Best cases: up to 7.84x, 5.93x and 20.57x. These are 2024 baselines; all of these systems have changed since, so treat the numbers as evidence for the design, not a current ranking.

Rollout knobs, as the config and performance-tuning docs describe them:

- `rollout.gpu_memory_utilization` (default 0.5): for vLLM, the fraction of **total** GPU memory the engine may use; for SGLang, the fraction of free memory for static allocations. The tuning guide suggests 0.5 to 0.7 when training state is not offloaded.
- `rollout.max_num_batched_tokens` (default 8192) and `max_num_seqs`: raise them when the engine's cache utilization is low, so more requests decode together; the guide recommends more than 2048.
- A smaller `rollout.tensor_model_parallel_size` gives more replicas (higher throughput) but each holds more weights per GPU.
- `rollout.free_cache_engine` (default True) frees the KV cache after generation; `actor.fsdp_config.param_offload` and `optimizer_offload` trade speed for memory, and the config doc recommends offloading the reference model above 7B.

Worked budget, Qwen3-8B GRPO on 8 x 80 GB GPUs, colocated, rollout TP 2 (the example script's GPU defaults), computed by script with a simplified model: weights, Adam state and KV cache only. Without offload the trainer keeps fp32 parameters plus two fp32 Adam moments, 12 bytes per parameter sharded 8 ways: 12.29 GB per GPU during rollout. The rollout holds half the bf16 weights, 8.19 GB, and each token's KV cache on one GPU of the pair costs $2 \times 36 \times 4 \times 128 \times 2 = 73{,}728$ bytes (K and V, 36 layers, 4 of the 8 KV heads, head size 128, 2 bytes). At `gpu_memory_utilization=0.6` vLLM may use 48 GB, leaving 39.8 GB of KV cache: 540k tokens, or about 175 full 3,072-token sequences per replica, and 60.3 GB in total with the training state.

**Animation: Qwen3-8B on one 80 GB GPU: what gpu_memory_utilization buys**
1. The vLLM budget is the fraction times 80 GB: 32, 48 and 68 GB. Simplified: activations, CUDA graphs and fragmentation are ignored.
2. KV cache room after the 8.19 GB weight shard: 23.8, 39.8 and 59.8 GB, which is 323k, 540k and 811k tokens per replica.
3. Add the 12.29 GB of training state that stays on the GPU without offload: 44.3 and 60.3 GB fit; 80.3 GB at 0.85 exceeds the 80 GB card before any activation memory.

Trainer knobs, each with the number that sizes it:

- `model.use_remove_padding=True`: sequence packing for FSDP (the RL infrastructure course's lesson 5 explains packing), so no compute is spent on pad tokens.
- `actor.use_dynamic_bsz=True` with `ppo_max_token_len_per_gpu`: micro-batches are cut by token count. The guide says use at least 2 x (max prompt + max response) = 2 x 3,072 = 6,144; the Qwen3-8B script uses 24,576, eight full-length sequences. A mini-batch puts 256 x 5 / 8 = 160 responses on each GPU: at a mean of 1,200 tokens that is 192,000 tokens, at least 8 micro-batches; at the full 3,072 it is at least 20.
- `fsdp_config.ulysses_sequence_parallel_size` > 1: Ulysses sequence parallelism for long responses: each GPU holds a slice of the sequence, and inside attention an all-to-all swaps that for a slice of the heads. verl asserts the 32 attention heads divide by it and that it divides or is divided by the 8 KV heads; on the 8-GPU example it must also divide the GPU count, leaving 2, 4 or 8.

When FSDP stops fitting, switch the engine. With `model_engine=megatron` the actor, reference and critic take `megatron.tensor_model_parallel_size`, `pipeline_model_parallel_size`, `expert_model_parallel_size` and `context_parallel_size` (the Megatron Core course explains each). Large MoE models are the usual reason: the V1 benchmark in lesson 7 trains Qwen3.5-35B-A3B with Megatron at TP 2, PP 2, CP 2 and EP 4 while vLLM rolls out at TP 4.

> **warn:** Colocation means **time-sharing**, not free memory. Training states, rollout weights and KV cache take turns on the same GPUs, and sleep and wake are what make the turns possible. A rollout that sets `gpu_memory_utilization` as if it owned the GPU, or a training engine that never offloads, will run out of memory at the transition, not inside either stage.

> **key:** verl in one sentence: a single Python controller expresses the RL algorithm as calls on WorkerGroups; each WorkerGroup runs a training or inference engine SPMD on a resource pool; batches move as DataProto or as TransferQueue keys; and actor and rollout share GPUs by sleeping and streaming weights instead of keeping two copies.

**Quiz:** Your synchronous run's step time is dominated by a few very long responses, and the GPUs idle while waiting for them. Which verl option targets exactly this, and what does it cost?
A. Raise ppo_mini_batch_size; it costs more memory
B. Switch model_engine to megatron; it costs a checkpoint conversion
C. Lower rollout.n; it costs nothing
D. Overlap generation with training (one-step-off style, which the V1 trainer offers as async modes, lesson 7); training then uses samples partly generated by older weights

*Answer:* D. Overlap generation with training (one-step-off style, which the V1 trainer offers as async modes, lesson 7); training then uses samples partly generated by older weights. The async modes stop waiting for the tail: stragglers keep generating, or are aborted and resumed, while training proceeds. The price is bounded staleness, which lesson 7 shows how to cap. Lowering n changes the algorithm, and mini-batch or engine changes do not touch the rollout tail.

**Quiz:** Same Qwen3-8B setup: 12.29 GB of training state stays on each GPU. Which change lets you run vLLM at gpu_memory_utilization 0.85 without exceeding 80 GB in this simplified budget?
A. Enable actor param_offload and optimizer_offload, which move the training state to CPU between updates
B. Raise ppo_max_token_len_per_gpu
C. Set rollout.free_cache_engine=False
D. Lower data.train_batch_size

*Answer:* A. Enable actor param_offload and optimizer_offload, which move the training state to CPU between updates. At 0.85 vLLM alone takes 68 GB, and 68 + 12.29 = 80.3 GB. Offloading parameters and optimizer state frees that 12.29 GB during rollout at the cost of copy time each step. The token budget affects only the trainer's micro-batches, keeping the KV cache makes things worse, and the batch size does not change either allocation.

**Quiz:** A colocated run trains fine but crashes with out-of-memory right when the first rollout starts after an update. Which setting is the most likely culprit?
A. rollout.gpu_memory_utilization is set too high for GPUs that also hold training state
B. data.train_batch_size is not divisible by the number of GPUs
C. algorithm.adv_estimator is set to grpo
D. trainer.balance_batch is enabled

*Answer:* A. rollout.gpu_memory_utilization is set too high for GPUs that also hold training state. At the transition the rollout reclaims its weight and KV cache memory on GPUs where the training engine may still hold parameters or optimizer state. For vLLM, gpu_memory_utilization is a fraction of total memory, so a value that ignores the colocated trainer overcommits. Lowering it or enabling offload addresses the transition.

## Lesson 7: The V1 trainer: TransferQueue, sync and async modes, partial rollout

Start with the size of one step's data. The Qwen3-8B GRPO example makes 1,024 x 5 = 5,120 sequences of up to 3,072 tokens (1,024 prompt plus 2,048 response). Their int64 token ids alone are 126 MB, and every fp32 field over the response tokens (old log-probs, reference log-probs, advantages) adds about 42 MB. In the classic trainer each stage returned such fields to the controller, which merged them and sent them to the next stage: the cost lesson 1 warned about, all through one process. The V1 trainer moves the bytes into a separate store and lets the controller pass names.

That store is **TransferQueue** (from the AsyncFlow paper, now an Ascend open-source project). Its control plane tracks, for every sample, which fields have been produced and which tasks have consumed them; its data plane is a set of storage units, each a table whose rows are samples and columns are fields. verl uses its key-value API (`kv_batch_put`, `kv_batch_get` with a field selection, `kv_clear`). Agent loop workers write each trajectory under `{uid}_{session}_{index}`. WorkerGroup calls carry a `KVBatchMeta` (keys plus small tags), and a bridge on each worker fetches just the fields it needs and writes its outputs back. The controller reads fields only when it computes something itself, such as advantages.

**Animation: Control flow through the controller, data through TransferQueue**
1. Rollout: the controller submits prompts with uids; agent loop workers talk to the servers and write each finished trajectory into TransferQueue, not back to the controller.
2. Training stages: the controller calls compute_log_prob or update_actor with keys only. Each worker pulls its fields, computes, and writes results such as old_log_probs back.
3. Advantages run on the controller, so it pulls just uid, response_mask, scores and log-probs, then writes advantages back. After the step, kv_clear drops the batch's keys.

`trainer.v1.trainer_mode` picks one of three schedules, all under the same entry point:

- `sync`: rollout replicas colocated with the trainer; sample a full batch, sleep, train, update weights.
- `colocate_async`: same GPUs, but a watermark keeps about two batches of sessions in flight (`watermark_batches`, default 2), and when a batch is ready the unfinished requests are aborted rather than waited for, then resumed after the weight update.
- `separate_async`: standalone rollout GPUs generate continuously; the trainer GPUs run no inference engine by default. `hybrid_rollout.enable_switch=True` also creates rollout replicas on the trainer GPUs and lends them to generation while the trainer would otherwise wait.

**Animation: Three V1 schedules over two steps (schematic)**
1. sync: every step waits for the slowest response, then trains with the rollout asleep. Durations are illustrative, not measured.
2. colocate_async: training starts as soon as a batch's worth of groups has finished; stragglers are aborted, keep their tokens, and resume under the next weight version (v1), so some trajectories mix versions.
3. separate_async: rollout GPUs never stop; the trainer trains one mini-batch at a time as groups become ready and pushes weights after parameter_sync_step mini-batches.

All modes run the same number of PPO mini-batches per global step, `data.train_batch_size / ppo_mini_batch_size`. `sync` and `colocate_async` sample the whole batch and let the actor split it; `separate_async` streams one mini-batch through the controller at a time and must satisfy the invariant below. The doc's example: 64 = 4 x 16. For the Qwen3-8B GRPO settings, 1,024 prompts with mini-batches of 256 also need `parameter_sync_step=4`, and each streamed mini-batch is 256 groups, 1,280 responses at n = 5.

$$
\texttt{train\_batch\_size} = \texttt{parameter\_sync\_step} \times \texttt{ppo\_mini\_batch\_size}
$$
*The separate_async invariant: weights are pushed to the rollout once per global step, after parameter_sync_step mini-batch updates.*

Streaming mini-batches has a cost when old log-probs are recomputed. The actor changes after every mini-batch, but the proximal policy $\pi_{old}$ must stay the same for the whole cycle, so the trainer parks weights in CPU memory: for $N$ mini-batches it makes $N$ saves and $2(N-1)$ restores. With $N = 4$ that is 4 saves and 6 restores, and with $N = 8$, 8 and 14. Bypass mode (lesson 9) skips both the transfers and the recomputation.

**Partial rollout** is built into the async client (`FullyAsyncLLMServerClient`), not a switch. When a request is aborted at a mode transition, the tokens and log-probs produced so far are kept, the client retries the rest through the load balancer under the newer weights, and the server rebuilds the KV cache for the kept prefix (extra prefill). One trajectory can therefore span several model versions; the RL infrastructure course's lessons 3 and 7 explain why that is off-policy and how importance weights correct it. V1 bounds it with `trainer.v1.sampler.max_off_policy_threshold` (default 8 versions): with `drop` (default) a group that gets too old is evicted and the continuous refill keeps new prompts coming; with `wait` sampling blocks until it finishes.

**Animation: One trajectory across weight versions**
1. Three chunks of tokens are decoded under weights v3, then the request is aborted at a mode switch. Its tokens and log-probs are kept.
2. The client retries; the server re-prefills the kept prefix and continues under v4, then another abort hands it to v5.
3. Trained at version 6: trajectory_spans = 3 versions, trajectory_staleness = 6 - 5 = 1 (newest), trajectory_staleness_worst = 3 (oldest). All are logged under training/off_policy/.

The V1 doc compared the three modes for 150 steps on the same four nodes: Qwen3.5-35B-A3B (Megatron TP 2, PP 2, CP 2, EP 4; vLLM TP 4), DAPO-Math-17k with responses up to 32,768 tokens, `train_batch_size=64`, `ppo_mini_batch_size=16`, decoupled PPO on. `separate_async` used 2 trainer and 2 rollout nodes.

**Animation: 150 training steps on four nodes, by V1 mode (reported)**
1. Wall-clock time for 150 steps: 22.79, 14.72 (35.4% less) and 14.10 h (38.1% less). Aggregate throughput rose from 12,053 to 18,852 and 18,829 tokens/s.

`separate_async` with switching targets the one gap left: the trainer waiting for enough groups when the rollout-to-trainer split is not quite right. Lent replicas help generate until the buffer reaches `switch_threshold_ratio` (default 0.4 of a batch, adapted from measured idle time). The doc's 100-step test on 3 x 8 H100s went from 13.15 to 11.79 h (10.3% less) at the same mean reward. Before V1, verl's async options were the one-step-off and fully async recipes; they now live in verl-recipe, pinned to v0.9.1's V0 trainer, and the doc points mainline users to these modes.

> **warn:** Async is not free. Every async mode trains on tokens from older weights, so pair it with a staleness bound and a correction mode, and watch `training/off_policy/*`. `separate_async` also needs a network checkpoint engine (`nccl`, `nixl` or `mooncake`, not `naive`) and its batch invariant, or startup fails.

**Quiz:** A 32B DAPO run has long-tail response lengths, and your cluster cannot be split evenly between rollout and training nodes: any fixed split leaves one side idle. Which V1 setting fits best?
A. sync with a larger rollout.n
B. colocate_async with watermark_batches=1
C. separate_async with hybrid_rollout.enable_switch=True
D. separate_async with max_off_policy_threshold=null

*Answer:* C. separate_async with hybrid_rollout.enable_switch=True. The doc's table names exactly this case for switching: it reduces trainer idle time when it is hard to set a perfect rollouter-to-trainer ratio, because trainer GPUs lend rollout replicas while they would otherwise wait. Removing the staleness bound does not fix the split, and sync keeps waiting for the tail.

**Quiz:** In separate_async you set data.train_batch_size=96 and ppo_mini_batch_size=32. What must parameter_sync_step be, and how many pi_old saves and restores happen per cycle when old log-probs are recomputed?
A. 32; no saves
B. 3; 1 save and 1 restore
C. 96; 3 saves and 6 restores
D. 3; 3 saves and 4 restores

*Answer:* D. 3; 3 saves and 4 restores. 96 = 3 x 32, so parameter_sync_step is 3. With N = 3 mini-batches the trainer makes N = 3 saves and 2(N - 1) = 4 restores to keep the same pi_old for the whole cycle. Bypass mode would skip them.

## Lesson 8: Agent loops: multi-turn rollouts and tool calling in verl

A tiny agentic trajectory: the model writes four tokens ending in a tool call, a tool replies with three tokens, and the model writes three more tokens with the answer. The trainer must see all ten response tokens in order, because the model's second turn was conditioned on the tool's reply, yet only seven of them were chosen by the policy. The RL infrastructure course's lesson 9 explains why rollouts like this run as client coroutines against inference servers and why they must pass token ids, not text. This lesson is verl's API for writing one.

The pieces, from verl's agentic RL and agent loop docs:

- **AgentLoopManager** splits a batch across **AgentLoopWorker**s (Ray actors). Each worker runs many asyncio coroutines at once, one `AgentLoopBase.run` per session (n per prompt).
- **LLMServerClient** is the gateway an agent loop calls. On a session's first turn it picks the server with the fewest active requests; later turns with the same `request_id` stick to that server, so its prefix cache is reused.
- **Async servers**, one per data-parallel group of the inference engine (vLLM or SGLang), expose a token-in, token-out `generate` next to the usual chat-completions API.

Which loop a row uses comes from its `agent_name` field: `single_turn_agent` is the default and `tool_agent` is the built-in multi-turn tool loop.

**Animation: One two-turn agent loop**
1. Turn 1: the loop sends token ids, not messages. The client routes the new session to the least-loaded server and remembers the choice for this request_id.
2. The server returns the sampled token ids and their log-probs, stopping at the tool parser's stop token.
3. The loop parses the tool call and awaits the tool. While it waits, the worker's other coroutines keep the server busy.
4. Turn 2 goes to the same server, whose cache already holds the earlier tokens. The final answer ends the loop, which returns an AgentLoopOutput.

Why token ids? verl's docs found that the ids from applying the chat template to the final message list may differ from the ids the model actually sampled: a tool parser rewrites the assistant message, and text-to-token conversion is not reversible (their example: the tokens for `<think>` re-encoded from text differ from those the model generated). They report that re-templating the final messages kept PPO from converging even in single turn. So a loop returns `prompt_ids`, `response_ids` (model and tool tokens interleaved) and a `response_mask` with 1 on model tokens and 0 on tool tokens, plus optional `response_logprobs`.

```
from uuid import uuid4
from verl.experimental.agent_loop.agent_loop import AgentLoopBase, AgentLoopOutput, register

@register("calc_agent")                       # rows with agent_name="calc_agent" use this loop
class CalcAgentLoop(AgentLoopBase):
    async def run(self, sampling_params, **kwargs) -> AgentLoopOutput:
        ids = await self.ct_build_initial_tokens(list(kwargs["raw_prompt"]))   # chat template once
        n_prompt, mask, rid, turns = len(ids), [], uuid4().hex, 1   # user turn counted
        for _ in range(4):                    # turn limit
            out = await self.server_manager.generate(
                request_id=rid, prompt_ids=ids, sampling_params=sampling_params)
            ids += out.token_ids; turns += 1
            mask += [1] * len(out.token_ids)  # model tokens are trained
            call = parse_calc_call(out.token_ids)          # your parser
            if call is None:
                break
            tool_ids = self.tokenizer.encode(run_calc(call))   # simplified: see note
            ids += tool_ids; turns += 1
            mask += [0] * len(tool_ids)       # tool tokens are context only
        return AgentLoopOutput(prompt_ids=ids[:n_prompt], response_ids=ids[n_prompt:],
                               response_mask=mask, num_turns=turns, metrics={})
```
*A minimal custom loop against verl's agent-loop API (it needs a rollout server). The built-in ToolAgentLoop appends tool turns with ct_merge_context_msg so the chat template's role markers stay exact; encoding raw tool text, as here, skips them.*

```
prompt_ids    [11, 12, 13]
response_ids  [21, 22, 23, 24, 31, 32, 33, 41, 42, 43]
response_mask [1, 1, 1, 1, 0, 0, 0, 1, 1, 1]
advantage a   [0.707, 0.707, 0.707, 0.707, 0.0, 0.0, 0.0, 0.707, 0.707, 0.707]
advantage b   [-0.707, -0.707, -0.707, -0.707, -0.0, -0.0, -0.0, -0.707, -0.707, -0.707]
8 trajectories sequential 1.64 s, concurrent 0.21 s
```
*Real output of a CPU toy: the same loop shape with a scripted fake server and tool (id 24 ends the tool call), returning verl's AgentLoopOutput, then verl's compute_grpo_outcome_advantage for a group of 2 with rewards 1 and 0. Sleeps: 0.05 s per generate, 0.1 s per tool.*

**Animation: The trajectory the trainer sees**
1. Ten response tokens: four from turn 1 (24 ends the tool call), three from the tool, three from turn 2.
2. The loop wrote 1 for every token the model sampled and 0 for the tool's tokens.
3. GRPO over a group of 2 (rewards 1 and 0) gives this trajectory +0.707. The estimator multiplies by response_mask, so the tool tokens get 0 and the loss ignores them.

Configure the built-in tool loop under `actor_rollout_ref.rollout.multi_turn`: `enable`, `format` (the tool-call syntax the parser expects, default `hermes`), `max_assistant_turns` and `max_user_turns`, `max_parallel_calls` (default 1), and `max_tool_response_length`. Tools come from two places. `function_tool_path` points at a Python file of `@function_tool` functions whose JSON schema verl infers from type hints and a Google-style docstring; sync functions run in a thread so they do not block the event loop. `tool_config_path` points at a YAML list of `BaseTool` subclasses for tools that need per-trajectory state with `create` and `release` hooks, such as a code sandbox (the in-tree Sandbox Fusion tool was removed; its docs now describe the pattern for your own `BaseTool`). Before the first rollout, workers check that the token builder matches the chat template (`tokenization_sanity_check_mode`, default `strict`).

```
from verl.experimental.agent_loop.tools.function_tool import function_tool

@function_tool("calculator")
def calculator(expression: str) -> str:
    """Evaluate a Python-style arithmetic expression.

    Args:
        expression: A Python-style arithmetic expression, e.g. "(3+4)*5".
    """
    return str(eval(expression, {"__builtins__": {}}, {}))

# config: actor_rollout_ref.rollout.multi_turn.enable=True
#         actor_rollout_ref.rollout.multi_turn.function_tool_path=path/to/tools.py
#         actor_rollout_ref.rollout.agent.default_agent_loop=tool_agent
```
*A stateless tool, from verl's multi-turn docs. A missing docstring Args entry or type hint fails at registration. eval with empty builtins is the doc's toy; a real code tool belongs in a sandbox.*

Tool latency is why every session is a coroutine. While one trajectory awaits a tool, the worker's event loop runs the others, and the inference server keeps batching their decode steps. In the CPU toy above, 8 trajectories that each spend 0.1 s in generation and 0.1 s in a tool took 1.64 s one after another and 0.21 s with `asyncio.gather`. Real servers add contention, but the shape holds: tool time overlaps instead of adding up.

**Animation: 8 toy trajectories: awaited one by one versus as coroutines**
1. Measured on the CPU toy (sleeps stand in for decode and tool time). Concurrency turns the sum of waits into roughly the longest single wait.

> **warn:** A mask bug is silent. If tool tokens get mask 1, the loss pushes the policy to predict tool output, which it never chose, and advantages credit or blame the model for text it did not write. If a parser rewrites the assistant turn and the loop re-encodes text, the trained ids differ from the sampled ones. Log a few decoded trajectories with their masks (`trainer.rollout_data_dir`) before a long run.

**Quiz:** Why does verl's response_mask put 0 on tool-output tokens?
A. The tool output is too long to fit in the context
B. Tool tokens have no log-probs, so the KL term would be undefined
C. The policy did not choose them; training on them would teach the model to predict tool output and misassign credit, so they stay as context only
D. vLLM cannot generate tool tokens

*Answer:* C. The policy did not choose them; training on them would teach the model to predict tool output and misassign credit, so they stay as context only. Tool tokens are observations, like the prompt. They must stay in the sequence because later model tokens depend on them, but their loss weight is 0. verl's estimators multiply advantages by response_mask, and the loss averages only over mask-1 tokens.

**Quiz:** What does LLMServerClient's sticky session buy in a multi-turn rollout?
A. It guarantees the same random seed for every turn
B. Each turn of a session goes to the server that already holds its earlier tokens in the prefix cache, so the next turn's prefill is mostly reused
C. It lets two servers split one sequence's KV cache
D. It forces all sessions of a prompt onto one GPU so GRPO groups stay together

*Answer:* B. Each turn of a session goes to the server that already holds its earlier tokens in the prefix cache, so the next turn's prefill is mostly reused. The first turn picks the least-loaded server; later turns with the same request_id go back to it. Its prefix cache already holds the conversation, so only the new tokens need prefill. Group membership is tracked by uid, not by server.

## Lesson 9: Algorithms as config: critics, estimators and rollout correction

Take the group from lesson 4: one prompt, five responses, rewards 1, 0, 0, 1, 0, plus a second prompt whose five responses all scored 1. Changing one line, `algorithm.adv_estimator`, changes every advantage. In `core_algos.py` each estimator is a function registered with `@register_adv_est(name)`; the trainer looks the name up and calls it with token rewards, the response mask and the uid index. You can register your own the same way.

The main registered estimators and what each uses as a baseline (core_algos also registers vectorized grpo and rloo and two optimal-token-baseline estimators):

- `gae`: a learned critic's values (PPO); needs a critic.
- `grpo`: group mean, divided by group std (`norm_adv_by_std_in_grpo`).
- `rloo`: mean of the other responses in the group.
- `reinforce_plus_plus`: none per group; discounted return, whitened (shifted and scaled to mean 0 and std 1) over the whole batch.
- `reinforce_plus_plus_baseline`: group mean, then batch whitening.
- `remax`: the reward of an extra greedy response, so it needs one more generation per prompt.
- `opo`: length-weighted group mean. `gpg`: group mean, scaled by batch size over the count of nonzero rewards.
- `grpo_passk`: only each group's best response gets an advantage, the best minus the second best.
- `gdpo`: normalizes each reward dimension separately before combining.

The GRPO and RLVR course's lesson 8 derives RLOO and REINFORCE++; here they are just names.

**Animation: One batch, five estimators (computed with verl's core_algos)**
1. Prompt p0 (first five) gets 2 of 5 right; prompt p1 (last five) gets all 5 right.
2. grpo: (r - 0.4) / 0.548 gives 1.095 and -0.730 for p0; p1's rewards all equal the mean, so its advantages are 0.
3. With norm_adv_by_std_in_grpo=False only the mean is subtracted: 0.6 and -0.4. rloo uses the other four responses' mean, which scales the same gap by 5/4: 0.75 and -0.5.
4. reinforce_plus_plus whitens returns over the whole batch (3 tokens per response here): p1's correct answers now get +0.644 because 1 is above the batch mean of 0.7, while p0's wrong answers get -1.502.

PPO with a critic, the loop of lesson 1, is `algorithm.adv_estimator=gae` plus a `critic` group: `critic.model.path`, `critic.optim.lr` and its own micro-batch or token budget. The critic is a separate `TrainingWorker` WorkerGroup on the global pool, so it costs a second model's sharded weights, gradients and optimizer state on the same GPUs, and two extra stages per step (`values` before the advantage, `update_critic` after). Recall GAE from the GRPO and RLVR course's lesson 2: a per-token surprise $\delta_t$, summed backward with decay $\gamma\lambda$. verl's defaults are $\gamma = 1$ and $\lambda = 1$.

$$
\delta_t = r_t + \gamma V_{t+1} - V_t, \qquad A_t = \delta_t + \gamma\lambda A_{t+1}, \qquad R_t = A_t + V_t
$$
*The backward recursion in compute_gae_advantage_return. V after the last token is 0. R_t (returns) are the critic's regression targets.*

**Animation: GAE on a 4-token response (terminal reward 1, gamma 1)**
1. A stated critic and an outcome reward on the last token only, as with a verifier.
2. delta_t = r_t + V_(t+1) - V_t: 0.6 - 0.5 = 0.1, 0.4 - 0.6 = -0.2, 0.8 - 0.4 = 0.4, and 1 + 0 - 0.8 = 0.2 at the end.
3. lambda 1 sums every later delta, so A_t = 1 - V_t: 0.5, 0.4, 0.6, 0.2. Each token is credited with the final reward minus what the critic expected there.
4. lambda 0.95 discounts later deltas: 0.4425, 0.3605, 0.59, 0.2 (verl's returns minus V_t, before whitening; shown rounded). A GRPO advantage for this response would instead be one number on every token, such as lesson 4's 1.095.

Two details from the source. After the recursion, verl whitens advantages over all response tokens in the batch (`masked_whiten`: subtract the mean, divide by the std), so the numbers above are pre-whitening. The critic then regresses its new predictions $v$ on the returns with a clipped loss: $\tfrac{1}{2}\max\big((v - R)^2, (\mathrm{clip}(v, V_{old} \pm c) - R)^2\big)$ with `critic.cliprange_value` $c = 0.5$ by default. Watch `critic/vf_loss`, `critic/vf_clipfrac` and `critic/vf_explained_var` (1 means the critic predicts returns perfectly; the quickstart's sample log starts with `critic/vf_loss` near 15).

Variants of the policy loss are also config. DAPO's switches: `actor.clip_ratio_low` and `clip_ratio_high` (the DAPO doc's example is 0.2 and 0.28, clip-higher), `actor.loss_agg_mode` (`token-mean`, the default; the original GRPO paper's `seq-mean-token-mean`; Dr. GRPO's `seq-mean-token-sum-norm`), and `algorithm.filter_groups.enable` for dynamic sampling, which in V1 evicts a group whose responses all score the same and samples fresh prompts to replace it (up to two per evicted group in sync; the async modes simply keep refilling to their watermark). GSPO's sequence-level ratio is `actor.policy_loss.loss_mode=gspo`; its example scripts clip at 3e-4 and 4e-4 with `seq-mean-token-mean`. Why these help is the GRPO and RLVR course's lessons 7 and 8.

```
# DAPO-style GRPO
algorithm.adv_estimator=grpo
actor_rollout_ref.actor.clip_ratio_low=0.2
actor_rollout_ref.actor.clip_ratio_high=0.28
actor_rollout_ref.actor.loss_agg_mode=token-mean
algorithm.filter_groups.enable=True

# GSPO instead
actor_rollout_ref.actor.policy_loss.loss_mode=gspo
actor_rollout_ref.actor.clip_ratio_low=3e-4
actor_rollout_ref.actor.clip_ratio_high=4e-4
actor_rollout_ref.actor.loss_agg_mode=seq-mean-token-mean
```
*Overrides taken from verl's DAPO doc and the GSPO example scripts. The DAPO recipe also shapes rewards for overlong responses, which lives in its reward function.*

Last, **rollout correction** (`algorithm.rollout_correction`), for when the engine that sampled a token ($\pi_{rollout}$) and the trainer disagree (the RL infrastructure course's lesson 8 explains the causes). Two operating modes. **Decoupled** (`bypass_mode=false`, default) keeps three policies: the trainer recomputes $\pi_{old}$, the PPO clip is centered on it, and optional importance-sampling (IS) weights correct $\pi_{rollout}$ to $\pi_{old}$. **Bypass** (`bypass_mode=true`) sets $\pi_{old} = \pi_{rollout}$ and skips the recomputation: with `loss_type=ppo_clip` the PPO ratio itself does the correction, and with `reinforce` explicit IS weights $\pi_\theta / \pi_{rollout}$ replace clipping. Both need the engine's log-probs (`rollout.calculate_log_probs`, default true).

$$
w_t = \min\Big(\frac{\pi_{old}(y_t)}{\pi_{rollout}(y_t)},\, C\Big) \;\;\text{(token)}, \qquad w = \min\Big(\prod_t \frac{\pi_{old}(y_t)}{\pi_{rollout}(y_t)},\, C\Big) \;\;\text{(sequence)}
$$
*Truncated importance sampling in decoupled mode, C = rollout_is_threshold (default 2.0). Rejection sampling (rollout_rs) instead sets the mask to 0 where a ratio or divergence leaves a band.*

**Animation: Four tokens: token TIS, sequence TIS and token rejection**
1. Toy log-probs for one response. Token 2 is the outlier: the engine gave it -2.0, the trainer -0.9.
2. Ratios exp(trainer - rollout): 1.051, 0.951, 3.004 and 1.0. Their product, the sequence ratio, is also 3.004.
3. rollout_is=token, threshold 2.0: weights 1.051, 0.951, 2.0, 1.0; only the outlier is capped. With rollout_is=sequence every token would get min(3.004, 2) = 2.0.
4. rollout_rs=token_k1 with band 0.5_2.0 drops the outlier instead: mask 1, 1, 0, 1. Values computed with verl's compute_rollout_correction_and_rejection_mask.

`RolloutCorrectionConfig` ships presets that the docs say were validated over tens of thousands of GPU hours: `decoupled_token_is`, `decoupled_seq_is`, `decoupled_seq_is_rs`, `decoupled_geo_rs` (rejects a whole sequence whose geometric-mean ratio leaves 0.999 to 1.001 by default), K3-based variants, `bypass_ppo_clip` and its RS variants, and `bypass_pg_is`. Whatever you pick, read the diagnostics under `rollout_corr/`: `kl` (mean rollout minus trainer log-prob, -0.275 for the toy above), `k3_kl` (0.227, never negative), `chi2_token` (mean squared ratio minus 1, 2.009) and `chi2_seq` (8.025), and `ppl_ratio`. Rising chi-squared means the IS weights' variance is growing: time to tighten rejection or fix the mismatch at its source.

**Quiz:** You switch a working GRPO run to PPO with GAE. Which change in config and resources does that require?
A. Only algorithm.adv_estimator=gae; the actor doubles as the critic
B. Set rollout.n to at least 2, because GAE needs groups
C. Disable the reference model, because GAE replaces the KL term
D. adv_estimator=gae plus a critic group (model path, optimizer, token budget); the critic WorkerGroup needs its own weights and optimizer state and adds the values and update_critic stages

*Answer:* D. adv_estimator=gae plus a critic group (model path, optimizer, token budget); the critic WorkerGroup needs its own weights and optimizer state and adds the values and update_critic stages. GAE needs value estimates, so verl adds a critic TrainingWorker on the global pool with its own memory and two stages per step. PPO does not need groups (the quickstart uses n = 1), and the KL setting is independent of the estimator.

**Quiz:** Which estimator costs an extra generation pass per prompt?
A. rloo
B. remax
C. reinforce_plus_plus
D. grpo_passk

*Answer:* B. remax. ReMax's baseline is the reward of a greedy response to the same prompt, so the trainer must generate one more response with sampling turned off. RLOO, REINFORCE++ and pass@k GRPO build their baselines from the sampled responses or the batch.

**Quiz:** A run sets algorithm.rollout_correction.bypass_mode=true with loss_type=ppo_clip. What changes per step?
A. The old_log_prob stage is skipped: the rollout's log-probs become pi_old, and the PPO ratio pi_theta / pi_rollout handles the correction
B. Rollout log-probs are no longer needed
C. IS weights are now applied twice
D. The reference model is skipped

*Answer:* A. The old_log_prob stage is skipped: the rollout's log-probs become pi_old, and the PPO ratio pi_theta / pi_rollout handles the correction. Bypass mode sets pi_old equal to pi_rollout, so the trainer copies rollout_log_probs into old_log_probs instead of running compute_log_prob, saving a forward pass (and, in separate_async, the pi_old CPU transfers). It still needs the engine's log-probs; the reference model is unrelated.

## Sources

- [HybridFlow: A Flexible and Efficient RLHF Framework (arXiv 2409.19256)](https://arxiv.org/abs/2409.19256)
- [verl GitHub repository (verl-project/verl)](https://github.com/verl-project/verl)
- [verl docs: HybridFlow programming guide](https://verl.readthedocs.io/en/latest/hybrid_flow.html)
- [verl docs: design of verl.single_controller](https://verl.readthedocs.io/en/latest/single_controller.html)
- [verl docs: config explanation](https://verl.readthedocs.io/en/latest/examples/config.html)
- [verl docs: prepare data for post-training](https://verl.readthedocs.io/en/latest/preparation/prepare_data.html)
- [verl docs: implement reward function](https://verl.readthedocs.io/en/latest/preparation/reward_function.html)
- [verl docs: quickstart, PPO on GSM8K](https://verl.readthedocs.io/en/latest/start/quickstart.html)
- [verl docs: checkpoints and model merger](https://verl.readthedocs.io/en/latest/advance/checkpoint.html)
- [verl docs: V1 async trainer](https://verl.readthedocs.io/en/latest/advance/v1_async_trainer.html)
- [verl docs: TransferQueue](https://verl.readthedocs.io/en/latest/data/transfer_queue.html)
- [AsyncFlow: An Asynchronous Streaming RL Framework for Efficient LLM Post-Training (arXiv 2507.01663)](https://arxiv.org/abs/2507.01663)
- [verl docs: delta weight sync](https://verl.readthedocs.io/en/latest/advance/delta_weight_sync.html)
- [verl docs: performance tuning guide](https://verl.readthedocs.io/en/latest/perf/perf_tuning.html)
- [verl docs: Agent Loop](https://verl.readthedocs.io/en/latest/advance/agent_loop.html)
- [verl docs: agentic RL training](https://verl.readthedocs.io/en/latest/start/agentic_rl.html)
- [verl docs: GRPO](https://verl.readthedocs.io/en/latest/algo/grpo.html)
- [verl docs: rollout correction](https://verl.readthedocs.io/en/latest/algo/rollout_corr.html)
- [Source: verl/trainer/ppo/core_algos.py](https://github.com/verl-project/verl/blob/main/verl/trainer/ppo/core_algos.py)
- [Source: verl/trainer/ppo/v1/trainer_base.py](https://github.com/verl-project/verl/blob/main/verl/trainer/ppo/v1/trainer_base.py)
- [Source: verl/workers/engine_workers.py](https://github.com/verl-project/verl/blob/main/verl/workers/engine_workers.py)
- [verl-recipe: one-step-off policy recipe](https://github.com/verl-project/verl-recipe/tree/main/one_step_off_policy)
- [High-Dimensional Continuous Control Using Generalized Advantage Estimation (arXiv 1506.02438)](https://arxiv.org/abs/1506.02438)
- [verl docs: DAPO recipe](https://verl.readthedocs.io/en/latest/algo/dapo.html)
