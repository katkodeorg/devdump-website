# NeMo RL: NVIDIA's Ray-based post-training library

How NeMo RL runs GRPO, SFT, DPO and distillation: a Ray single controller, worker groups and interfaces, custom environments, Megatron and vLLM backends, colocation, and running at scale.

LLMs and training · Advanced · 8 lessons · about 125 minutes · https://devdump.katkode.com/courses/nemo-rl

Why it matters: NeMo RL is one concrete RL infra stack.

Prerequisites: [RL post-training infrastructure at scale](https://devdump.katkode.com/courses/rl-infra-at-scale.md)

## What you will learn

- Explain how RayVirtualCluster, RayWorkerGroup and the single controller resource, isolate and coordinate RL Actors
- Write a custom dataset, environment and config for GRPO, including multi-component rewards for GDPO
- Choose training and generation backends and size vLLM parallelism and memory for a given model
- Compare colocated, non-colocated and async generation, and trace staleness and importance weights
- Run the GRPO math example, read its config and compute leave-one-out advantages and packed micro-batches
- Configure SFT, DPO and on-policy distillation on the same workers, with their data formats and losses
- Monitor, checkpoint, resume and export a run, and read a multi-node MoE recipe

## Lesson 1: One controller, many RL Actors: the NeMo RL architecture

You already know the generic RL post-training loop from the previous course: generate rollouts with a fast inference engine, score them, compute log-probabilities, take a training step, then push the new weights back to the inference engine. NeMo RL is NVIDIA's open-source post-training library in the NeMo Framework that implements this loop, from one GPU to many nodes.

This course is about how NeMo RL organizes that loop: its components, its interfaces, its two ways of placing generation on GPUs, and how to run and read its GRPO example config.

NeMo RL calls every piece of software in the loop an **RL Actor**: the policy model inside a training framework, the fast inference engine (vLLM, SGLang and others), and reward environments or critics. Its design doc says that managing RL Actors needs four capabilities:

1. **Resource** them: give them GPUs and CPUs.
2. **Isolate** them: separate processes with their own dependencies, so global state or package versions cannot clash.
3. **Coordinate** them: decide who runs when.
4. **Communicate** between them: move data and weights.

Each capability maps to one abstraction, all built on [Ray](https://docs.ray.io/en/latest/ray-core/actors.html), a framework for distributed Python processes:

- **Resourcing:** `RayVirtualCluster`, a thin layer over Ray placement groups. A placement group reserves a set of **bundles** (a bundle is a resource unit, for example 1 GPU plus some CPU) so that a group of workers can run as if it had its own small cluster.
- **Isolation:** `RayWorkerGroup`, which starts one worker process (a Ray actor) per small resource unit (usually 1 CPU, or 1 CPU plus 1 GPU), sets rank and world-size variables (each worker's index, 0 to N - 1, and the total worker count N, which distributed libraries use to know who sends to whom), and calls methods on all workers in parallel.
- **Coordination:** a single Python process, the **single controller**, that drives everything.
- **Communication:** data goes through the controller, or through channels the controller sets up, such as NCCL collectives or multiprocess queues.

Recall from rl-infra-at-scale: NCCL, the NVIDIA Collective Communications Library, runs **collectives** such as broadcast or all-reduce, in which every GPU of a group takes part and the data moves directly between GPUs, not through the controller.

**Animation: The NeMo RL building blocks for one GRPO run**
1. Start with resources. A RayVirtualCluster reserves GPU bundles through Ray placement groups. Nothing runs yet; it is a reservation that worker groups will be placed on.
2. Two RayWorkerGroups are placed on that cluster: policy workers (training framework) and generation workers (vLLM). Each worker is its own process, so the two frameworks never share global state.
3. The environment is another Ray actor with its own CPU workers. For math, it checks answers with a verifier and returns rewards.
4. One controller process drives them all. It pulls prompts, asks generation for rollouts, sends them to the environment, then asks the policy for log-probabilities and a training step.
5. After training, the policy pushes updated weights to the generation workers (refit). Lesson 5 shows how this differs when the two share GPUs versus when they do not.

The payoff of the single controller is that the algorithm reads like single-GPU code. The design doc shows the GRPO main loop in this simplified form (data processing omitted). Every call on `policy`, `policy_generation` or `environment` fans out to many Ray workers behind the scenes.

**Animation: The GRPO loop as the single controller sees it (simplified)**
1. A batch of prompts arrives. With the default 1B math config, that is 32 prompts.
2. Each prompt is repeated once per sample in its group: 32 prompts x 16 generations = 512 rollouts.
3. One call, but it runs on every generation worker. The controller does not care how many GPUs vLLM uses.
4. The environment actor scores all 512 responses. For math the reward is 1.0 for a verified-correct answer and 0.0 otherwise.
5. The policy workers recompute log-probabilities under the current and the reference policy, in the training framework.
6. Advantages and the loss inputs are assembled, then one train call runs the update on all policy workers. The real grpo_train adds validation, checkpointing, memory movement and refit.

GRPO is one of several algorithms on this machinery. The README lists GRPO and its variants GSPO and DAPO, SFT (with LoRA), DPO, on-policy distillation, reward-model (RM) training, and off-policy distillation across tokenizers; recent releases also add PPO (proximal policy optimization, GRPO's ancestor, which trains a separate critic model to estimate advantages). You met GRPO, GSPO and DAPO in the GRPO course; in this course, lesson 6 shows the config switch for each, and lesson 7 runs SFT, DPO and on-policy distillation on the same workers.

Each algorithm has its own entry script in `examples/` (for example `run_grpo.py`, `run_sft.py`, `run_dpo.py`) and its own exemplar YAML in `examples/configs/`.

> **key:** NeMo RL separates *what the algorithm does* (a single-controller loop written as if on one GPU) from *where it runs* (RayVirtualCluster plus RayWorkerGroups). Swapping vLLM for another engine, or changing GPU counts, should not change the algorithm code.

> **warn:** The single controller does not mean all tensors flow through one process. Large transfers, especially weight refit, go over channels the controller sets up (CUDA IPC or NCCL), not through the controller itself. A CUDA IPC (inter-process communication) handle is a small token that lets another process on the same machine open the same GPU memory without copying it.

**Quiz:** Why does NeMo RL run the vLLM engine and the training framework as separate RayWorkerGroups instead of importing both into one process per GPU?
A. To isolate processes, so global state and dependency versions of each RL Actor cannot conflict
B. Because Ray cannot schedule two libraries on the same GPU
C. Because vLLM only runs on CPUs in NeMo RL
D. To avoid using placement groups

*Answer:* A. To isolate processes, so global state and dependency versions of each RL Actor cannot conflict. The design doc lists isolation as one of the four needs: RL Actors need separate process environments with configurable dependencies to avoid global-variable or dependency conflicts. They can still share GPUs (colocation), as lesson 5 shows.

**Quiz:** A teammate wants to move a GRPO run from 1 GPU to 64 GPUs. Which part should not need to change?
A. The cluster section of the YAML config
B. The resource reservation made by RayVirtualCluster
C. The body of the grpo_train loop
D. The number of worker processes in each RayWorkerGroup

*Answer:* C. The body of the grpo_train loop. The loop calls interfaces such as generate, get_logprobs and train. Scaling changes the cluster config, the placement groups and the number of workers, but the controller logic stays the same.

## Lesson 2: The three contracts: policy, generation and environment interfaces

The controller talks to RL Actors only through abstract interfaces defined in the repo. Learning these three is most of what you need to read NeMo RL code or plug in something new.

**PolicyInterface** (in `nemo_rl/models/policy/interfaces.py`) is everything needed to train a model: `get_logprobs`, `get_reference_policy_logprobs`, `get_topk_logits` (for distillation), `train`, `prepare_for_training`, `finish_training`, `save_checkpoint` and `shutdown`. The GRPO guide describes the concrete Policy object as holding a RayWorkerGroup of SPMD (single program, multiple data) processes that run Hugging Face or Megatron Core models, coordinated so they look like one GPU. SPMD means every process runs the same code on its own slice of the batch, one process per GPU.

**ColocatablePolicyInterface** extends it with what a policy needs when it shares GPUs or ships weights: `offload_before_refit`, `offload_after_refit`, `offload_to_cpu`, `prepare_refit_info`, `stream_weights_via_ipc_zmq` and `broadcast_weights_for_collective`. In these names, ipc is CUDA IPC, zmq is ZeroMQ (a lightweight library for sending messages between processes over sockets), and collective means an NCCL collective.

**GenerationInterface** (in `nemo_rl/models/generation/interfaces.py`) is what every rollout backend implements: `generate(data, greedy)`, `prepare_for_generation` and `finish_generation`, plus refit hooks such as `update_weights_via_ipc_zmq` and `update_weights_from_collective`. Its input is a `GenerationDatumSpec` (right-padded `input_ids` plus `input_lengths`) and its output a `GenerationOutputSpec` (`output_ids`, `generation_lengths`, `unpadded_sequence_lengths`, `logprobs`). Both travel as a `BatchedDataDict`, NeMo RL's dictionary of tensors that share a batch dimension, so the controller can split it into one shard per worker.

A deliberate rule from the generation design doc: backends exchange **token ids only**, never text. The tokenizer lives on the controller side, which removes the risk that the trainer and the inference engine tokenize the same string differently.

**EnvironmentInterface** (in `nemo_rl/environments/interfaces.py`) has two methods. `step(message_log_batch, metadata)` receives a batch of OpenAI-style message logs (lists of `{role, content}` turns) plus per-sample metadata such as ground-truth answers, and returns an `EnvironmentReturn`. `global_post_process_and_metrics(batch)` runs once after all rollouts of a batch and returns metrics such as accuracy.

```
class EnvironmentReturn(NamedTuple):
    observations: list[dict[str, str]]   # next message(s), e.g. tool output
    metadata: list                       # updated per-sample state
    next_stop_strings: list              # per-turn stop strings, or None
    rewards: Tensor | dict[str, Tensor]  # Tensor[B], or named components
    terminateds: Tensor                  # did the episode end this turn?
    answers: list[str | None] | None     # extracted answers, optional
```
*Abridged from nemo_rl/environments/interfaces.py. Every field is batched.*

The same `step` works for single-turn and multi-turn tasks. For math, the message log is just the user problem and the assistant answer, the reward is 1.0 or 0.0 from the `math-verify` checker (Hugging Face's Math-Verify library, which extracts the final answer and checks that it is mathematically equivalent to the ground truth rather than string-equal), and every episode terminates after one turn. For a code task with feedback or a game, the environment returns an observation (such as a code-execution result) that is appended to the conversation as a new message with the role the environment chooses (often user), and generation continues until the environment says `terminated` or `grpo.max_rollout_turns` is reached. The repo ships a multi-turn sliding-puzzle game example (`examples/run_grpo_sliding_puzzle.py`).

**Animation: A two-turn rollout through the interfaces (one sample)**
1. The controller tokenizes the prompt and sends token ids to the generation backend, which samples a response and returns output ids plus generation log-probs.
2. The controller decodes the response into the message log and calls step. The environment has not finished: it returns an observation, a 0 reward for this turn and terminated = false.
3. The observation is appended to the conversation as a new message. The whole conversation is sent back for the next assistant turn.
4. This time the environment ends the episode and returns the reward. A math task would have done this already after turn 1.
5. With rewards for the whole batch, the controller asks the policy workers for log-probs and a training step on the token sequences.

Three more environment features are documented:

- **Multiple rewards.** `rewards` may be a dict of named tensors whose keys start with `reward/` (for example `reward/correctness`, `reward/format`). The rollout stores their sum as `total_reward` and keeps each component, which the GDPO advantage estimator uses. GDPO (Group reward-Decoupled normalization Policy Optimization, NVIDIA, 2026) normalizes each reward component within its group before combining them, because summing first can give different mixes of components the same advantage.
- **Task mapping.** Each dataset names an `env_name` in the data config; the controller builds a `task_to_env` dict so different datasets can be scored by different environments in one run.
- **NeMo Gym.** With `env.should_use_nemo_gym: true`, NeMo RL exposes its vLLM engine as an OpenAI-compatible HTTP server (it accepts OpenAI's chat request format) and NeMo Gym, a CPU-only set of HTTP environments and agents, calls it during multi-step rollouts. This needs `vllm_cfg.async_engine: true` and `vllm_cfg.expose_http_server: true`.

> **tip:** Built-in environments include Math, Code (sandboxed Python execution), Code Jaccard (no sandbox: it splits the response and the reference answer into whitespace-separated tokens and scores the shared tokens divided by all distinct tokens, with a length penalty) and Reward Model (scores with a trained reward model). Each is a Ray actor created with `.remote(env_config)` and usually fans work out to `num_workers` helper workers.

**Predict:** An environment's `step` returns rewards of shape [B] for a single-turn math task. The response was cut off at `max_new_tokens` before it finished. What reward does the built-in math environment's metric code use for such a sample?

*Answer:* In `global_post_process_and_metrics`, the math environment multiplies rewards by `is_end`, so **any sequence that did not end properly counts as reward 0** for its accuracy metric. A related training-side switch, `grpo.overlong_filtering`, can exclude truncated samples from the loss; it is off in the default config.

**Quiz:** You write a custom environment that runs unit tests. It returns `rewards` as a dict `{"tests": ..., "style": ...}`. GDPO training fails to find the components. What is the most likely bug?
A. Environments may only return a single Tensor
B. The keys must use the reward/ prefix, for example reward/tests
C. Rewards must be Python lists, not tensors
D. Multi-reward environments must set terminateds to all zeros

*Answer:* B. The keys must use the reward/ prefix, for example reward/tests. The environments guide states that each key of a multi-reward dict must use the reward/ prefix. The rollout then stores the summed total_reward and each named component for GDPO.

**Quiz:** Why do generation backends in NeMo RL exchange token ids rather than strings with the trainer?
A. Token ids compress better over NCCL
B. vLLM cannot return text
C. Strings cannot be stored in a BatchedDataDict
D. So the trainer and the inference engine can never disagree because of different tokenizer versions or settings

*Answer:* D. So the trainer and the inference engine can never disagree because of different tokenizer versions or settings. The generation design doc says backends process tokens directly without involving the tokenizer, which removes inconsistencies between tokenizer versions or specifications in the two frameworks. The log-probs the trainer recomputes are then for exactly the tokens that were sampled.

## Lesson 3: Build it yourself: a custom environment and dataset for GRPO

Suppose you want a model that solves word problems and replies in a strict format, `{"answer": 33}`, so a downstream program can parse it. No built-in environment checks that format. You need three pieces: a dataset that turns your file into prompts plus ground truth, an environment that scores replies, and a config that connects them by name. This lesson builds all three and runs the environment for real, as a Ray actor on a laptop CPU, against four sample replies. Environment design in general (resets, sandboxes, reward design) is a topic of its own; here we stick to NeMo RL's API.

**Step 1: the data.** Write a JSONL file, one JSON object per line: `{"question": "Ana has 3 boxes of 14 pencils and gives away 9. How many are left?", "answer": "33"}`. Point `ResponseDataset` at it with `input_key: question` and `output_key: answer`. Its `format_data` turns each line into a two-message chat (user = question, assistant = answer) and names the task after the last two path parts, so `data/json_math/train.jsonl` becomes task `json_math-train`.

The processor `math_hf_data_processor` then moves the assistant text into `extra_env_info` as `ground_truth`, applies the tokenizer's chat template to the system prompt plus question, and returns a `DatumSpec` (the per-example record from the GRPO guide: message log, length, `extra_env_info`, `loss_multiplier`, task name). The answer is never shown to the model; it travels beside the prompt to the environment.

```
task_name: json_math-train
extra_env_info: {'ground_truth': '33'} | prompt tokens: 52 | loss_multiplier: 1.0
'<|im_start|>system\nSolve the problem. Reply with only a JSON object:
 {"answer": <number>}<|im_end|>\n<|im_start|>user\nAna has 3 boxes of 14
 pencils and gives away 9. How many are left?<|im_end|>\n<|im_start|>assistant\n'
```
*Real output (long line wrapped): format_data and math_hf_data_processor copied verbatim from the repo and run on CPU with the Qwen2.5-1.5B-Instruct tokenizer. The prompt ends with the assistant header, so generation starts the reply.*

Two details from the processor code. A prompt at or over `max_input_seq_length` is not dropped: it is cut to a few tokens and gets `loss_multiplier` 0, so it takes a slot but trains nothing. And anything else a checker needs (unit tests, a numeric tolerance) can ride in `extra_env_info` if you write your own processor with the same signature and add it with `register_processor(name, fn)`.

**Step 2: the environment.** An environment is a Ray actor that implements `EnvironmentInterface` from lesson 2. Here `step` takes the last assistant message of each log, tries `json.loads`, and returns two named reward components: `reward/correctness` (the `answer` value equals the ground truth as a string) and `reward/format` (a JSON object whose only key is `answer`). Every episode ends after one reply, so `terminateds` is all ones, and the observations are empty because nothing comes next. The built-in math environment fans checks out to `num_workers` helper actors; a JSON parse is cheap enough to do inline.

```
import json, ray, torch
from nemo_rl.environments.interfaces import EnvironmentInterface, EnvironmentReturn

def score(text, truth):
    try:
        obj = json.loads(text.strip())
    except ValueError:
        return 0.0, 0.0                      # not JSON at all
    ok_format = isinstance(obj, dict) and set(obj) == {"answer"}
    value = obj.get("answer") if isinstance(obj, dict) else None
    correct = str(value).strip() == str(truth).strip()
    return float(correct), float(ok_format)

@ray.remote
class JsonMathEnvironment(EnvironmentInterface):
    def __init__(self, cfg):
        self.cfg = cfg

    def step(self, message_log_batch, metadata):
        cor, fmt = [], []
        for log, meta in zip(message_log_batch, metadata):
            reply = [m["content"] for m in log if m["role"] == "assistant"][-1]
            c, f = score(reply, meta["ground_truth"])
            cor.append(c); fmt.append(f)
        n = len(message_log_batch)
        return EnvironmentReturn(
            observations=[{"role": "environment", "content": ""}] * n,
            metadata=metadata,
            next_stop_strings=[None] * n,
            rewards={"reward/correctness": torch.tensor(cor).cpu(),
                     "reward/format": torch.tensor(fmt).cpu()},
            terminateds=torch.ones(n).cpu(),
            answers=None,
        )

    def global_post_process_and_metrics(self, batch):
        acc = (batch["reward/correctness"] * batch["is_end"]).mean().item()
        return batch, {"accuracy": acc,
                       "format_rate": batch["reward/format"].mean().item()}
```
*json_math_env.py, the complete environment. It follows the pattern of MathMultiRewardEnvironment in nemo_rl/environments/math_environment.py.*

**Animation: step() scoring one prompt's group of four replies**
1. Reply A parses as JSON, but it has two keys. The checker reads the answer and the key set separately.
2. A: the value "33" matches, the extra key fails the format check. Right number, wrong shape: (1.0, 0.0).
3. Reply B is clean JSON with the wrong number. str(42) is "42", not "33": (0.0, 1.0).
4. Reply C, {"answer": 31}, is the same story: well formed, wrong. (0.0, 1.0).
5. Reply D says 33 in prose. json.loads raises a JSONDecodeError (a ValueError), so both components are 0.
6. The batch goes back as two CPU tensors of shape [4] under reward/ keys, and every episode is marked terminated.

```
'{"answer": "33", "work": "42-9"}'   correctness=1 format=0
'{"answer": 42}'                     correctness=0 format=1
'{"answer": 31}'                     correctness=0 format=1
'The answer is 33.'                  correctness=0 format=0
terminateds: [1.0, 1.0, 1.0, 1.0] device: cpu
metrics: {'accuracy': 0.25, 'format_rate': 0.5}
```
*Real output: ray.init(num_cpus=2), JsonMathEnvironment.remote({}), then ray.get on step.remote and on global_post_process_and_metrics.remote for the four replies (is_end all 1).*

**Step 3: register it and point a run at it.** NeMo RL creates environments by name from `ENV_REGISTRY`, and `register_env(name, "module.Class")` adds yours. The actor also needs a Python environment: `create_env` looks the class up in `ACTOR_ENVIRONMENT_REGISTRY` and stops with "No actor environment registered" if it is missing. `PY_EXECUTABLES.SYSTEM` (the plain interpreter, no extra packages) is enough for an actor that only needs json and torch. Both lines go at the top of your copy of `examples/run_grpo.py`, before setup, and the module must be importable on every node (its folder on PYTHONPATH). The data config's `env_name` then routes task `json_math-train` to this environment.

```
# my_run_grpo.py: a copy of examples/run_grpo.py with these lines first
from nemo_rl.environments.utils import register_env
from nemo_rl.distributed.ray_actor_environment_registry import ACTOR_ENVIRONMENT_REGISTRY
from nemo_rl.distributed.virtual_cluster import PY_EXECUTABLES
register_env("json_math", "json_math_env.JsonMathEnvironment")
ACTOR_ENVIRONMENT_REGISTRY["json_math_env.JsonMathEnvironment"] = PY_EXECUTABLES.SYSTEM

# examples/configs/json_math.yaml
defaults: grpo_math_1B.yaml
grpo:
  adv_estimator: {name: gdpo, normalize_rewards: true, use_leave_one_out_baseline: false}
policy:
  model_name: Qwen/Qwen2.5-1.5B-Instruct
data:
  _override_: true          # replace the parent's data block, do not merge
  max_input_seq_length: ${policy.max_total_sequence_length}
  shuffle: true
  num_workers: 1
  use_multiple_dataloader: false
  train: {data_path: data/json_math/train.jsonl, split_validation_size: 0.05}
  validation: null
  default: {dataset_name: ResponseDataset, input_key: question, output_key: answer,
            prompt_file: null, system_prompt_file: prompts/json_answer.txt,
            processor: math_hf_data_processor, env_name: json_math}
env:
  json_math: {}

# launch (needs a GPU)
uv run python my_run_grpo.py --config examples/configs/json_math.yaml
```
*The YAML mirrors gdpo_math_1B.yaml, which also replaces its parent's data block with _override_. Without it, the parent's dataset_name: OpenMathInstruct-2 would merge into train and win over ResponseDataset.*

**What GDPO does with the two components.** Take the four replies above as one prompt's group: correctness [1, 0, 0, 0], format [0, 1, 1, 0]. Summed, A, B and C all score 1, so GRPO on the sum cannot tell a right answer in the wrong shape (A) from a well-formed wrong answer (B, C). GDPO (lesson 2) normalizes each component within the group first, adds the parts, then normalizes the result over the batch. Both estimators below use the `gdpo_math_1B.yaml` settings: normalization on, leave-one-out off, so the baseline is the plain group mean.

$$
A_i = \mathrm{norm}_{\text{batch}}\Big(\sum_k w_k\,\frac{r_{i,k} - \bar r_k}{\sigma_k + \epsilon}\Big)
$$
*From GDPOAdvantageEstimator: per component k, the group mean and sample standard deviation; weights w_k from reward_weights (default 1 each); then the sum is centered and divided by its standard deviation over the batch. A component whose group values are all equal contributes 0, with no division.*

**Animation: GDPO versus GRPO on the summed reward, one group of four**
1. Replies A, B, C, D as (correctness, format). Only A is correct; B and C are well formed. A, B and C each total 1.
2. Correctness alone: mean 0.25, sample std 0.5. A gets (1 - 0.25) / 0.5 = 1.5; the others get -0.5.
3. Format alone: mean 0.5, std 0.577. B and C get +0.866, A and D get -0.866.
4. GDPO adds the parts (0.634, 0.366, 0.366, -1.366) and normalizes over the batch. A, the only correct reply, ranks first.
5. GRPO on the summed reward [1, 1, 1, 0]: A, B and C get the same 0.5. The correct answer earns no more than a tidy wrong one.

```
reward/correctness baseline 0.25  std 0.5    A_k [1.5, -0.5, -0.5, -0.5]
reward/format      baseline 0.5   std 0.577  A_k [-0.866, 0.866, 0.866, -0.866]
GDPO advantages [0.69, 0.398, 0.398, -1.486]
GRPO on summed reward [0.5, 0.5, 0.5, -1.5]
GRPO on sum, 1B defaults (leave-one-out) [0.577, 0.577, 0.577, -1.0]
one component: GDPO requires multiple reward components (reward/name1, reward/name2, ...).
```
*Real output: GDPOAdvantageEstimator, GRPOAdvantageEstimator and calculate_baseline_and_std_per_prompt copied verbatim from the repo and run with torch on CPU. The last line is the error GDPO raises for a single component.*

**Predict:** Before reading on: A (right number, extra key) and B (clean JSON, wrong number) both have a total reward of 1. Which gets the larger GDPO advantage, and why?

*Answer:* A, with 0.690 against 0.398. Correctness is the rarer success in this group (1 of 4, std 0.5), so being correct moves its component by 1.5 standard deviations, while format succeeded 2 of 4 times and moves only 0.866. GDPO pays more for whichever component is scarce within the group. GRPO on the sum gives A, B and C the same 0.5.

**A two-turn variant.** Give the model one retry. On a first wrong reply, `step` returns an observation, a hint such as `Hint: recheck your arithmetic and answer again.`, and `terminated` 0; set `grpo.max_rollout_turns: 2`. The rollout (`run_multi_turn_rollout` in `nemo_rl/experience/rollouts.py`) appends the observation to the message log as plain text, tokenized with no chat template, and the next assistant turn continues right after it; the sliding-puzzle example wraps its observations in its own `<environment>` tags for that reason. A sample still open at the turn limit simply stops.

```
# JsonMathHintEnvironment.step, the per-sample part
replies = [m["content"] for m in log if m["role"] == "assistant"]
c, f = score(replies[-1], meta["ground_truth"])
first_miss = c == 0.0 and len(replies) == 1
hint = "\nHint: recheck your arithmetic and answer again.\n"
obs.append({"role": "environment", "content": hint if first_miss else ""})
cor.append(c); fmt.append(f); done.append(0.0 if first_miss else 1.0)

# real output: sample 0 right first time, sample 1 wrong then right
turn1 terminateds [1.0, 0.0] cor [1.0, 0.0]
turn2 terminateds [1.0] cor [1.0] fmt [1.0]
summed over turns for sample 1: correctness 1.0 format 2.0
```
*Run on CPU through the same Ray actor setup. The rollout adds each turn's rewards, which is where the bug below comes from.*

> **warn:** Rewards add up across turns: the rollout does `reward_dict[name][active_indices] += r` on every turn. This variant pays `reward/format` on both turns, so a reply that needed the hint ends with correctness 1 and format 2, a total of 3, more than a first-try success (1 and 1). The model is paid to miss once. Return zeros on non-final turns, or score only when you terminate.

**Quiz:** Your environment computes rewards with `torch.tensor(scores).cuda()` inside its CPU-only Ray actor. What goes wrong?
A. Nothing: Ray serializes the tensor and the controller reads it as usual, so only speed changes
B. GDPO skips reward components that are not on the CPU and quietly falls back to GRPO
C. The rollout treats the episode as unterminated, so it runs until max_rollout_turns
D. The tensor lands on a GPU Ray never reserved for the actor, and the controller then fails when it adds that GPU tensor into its CPU reward tensors

*Answer:* D. The tensor lands on a GPU Ray never reserved for the actor, and the controller then fails when it adds that GPU tensor into its CPU reward tensors. Ray 2.58, which NeMo RL pins, no longer hides GPUs from an actor that requests none, and create_env copies the driver's environment into it. So .cuda() works and puts a CUDA context and the rewards on a GPU the policy and vLLM workers own. The controller's run_multi_turn_rollout then adds them into CPU tensors (torch.zeros(batch_size)) and raises a device-mismatch RuntimeError. The built-in environments end with .cpu() for this reason.

**Quiz:** You call `register_env("json_math", "json_math_env.JsonMathEnvironment")` and nothing else. Setup fails with "No actor environment registered for json_math_env.JsonMathEnvironment". What is missing?
A. Assign ACTOR_ENVIRONMENT_REGISTRY["json_math_env.JsonMathEnvironment"] = PY_EXECUTABLES.SYSTEM before setup
B. Rename the environment to math so the built-in entry is used
C. Set env.json_math.num_workers to at least 1
D. Return rewards as a single tensor instead of a dict

*Answer:* A. Assign ACTOR_ENVIRONMENT_REGISTRY["json_math_env.JsonMathEnvironment"] = PY_EXECUTABLES.SYSTEM before setup. create_env resolves both a class (ENV_REGISTRY, filled by register_env) and a Python executable for the actor (ACTOR_ENVIRONMENT_REGISTRY). Classes outside the repo must add themselves to the second one, as the repo's research template project does; SYSTEM is the plain interpreter.

## Lesson 4: Training backends (Automodel, Megatron) and generation backends

Behind the policy interface sits a **training backend**, and behind the generation interface a **generation backend**. NeMo RL picks both from the YAML config; the algorithm code does not change.

**Automodel backend** (PyTorch-native). Training goes through NVIDIA NeMo Automodel with PyTorch-native parallelism: FSDP2 (fully sharded data parallel), plus tensor parallelism (TP), sequence parallelism (SP), context parallelism (CP) and expert parallelism (EP). It is enabled with `policy.automodel_cfg.enabled: true` and is the default in `grpo_math_1B.yaml`. It loads the Hugging Face checkpoint directly, and the same checkpoint configures vLLM, so both sides use matching model implementations.

A short reminder of what each parallelism splits (the Megatron Core course covers them in depth). PyTorch's FSDP2, the second version of its sharding API, gives each GPU a different slice of the batch and also shards the weights, gradients and optimizer state across those GPUs, gathering a layer's full weights just before the layer runs. Tensor parallelism splits each weight matrix across GPUs. Sequence parallelism splits, along the sequence, the activations of the layers tensor parallelism leaves whole, such as layer norm. Context parallelism splits a long sequence across GPUs through every layer, attention included. Expert parallelism puts different experts of a mixture-of-experts layer on different GPUs. All of them exist so that a model, its optimizer state and its activations fit when one GPU cannot hold them.

History you will see in older material: NVIDIA's August 2025 blog describes the initial release as training through **PyTorch DTensor** (FSDP2). DTensor, short for distributed tensor, is PyTorch's tensor whose data is sharded or replicated across GPUs; FSDP2 is built on it. The current code treats the old `dtensor_cfg` key as renamed to `automodel_cfg` and raises an error that says so if an old config uses it.

**Megatron backend.** Training goes through Megatron Core (NVIDIA's library of GPU-optimized transformer layers and model-parallel training) via NeMo Megatron Bridge (the library that converts checkpoints between Hugging Face and Megatron formats and connects NeMo RL to Megatron Core), with its GPU-optimized kernels and TP, PP, CP, SP, EP and FSDP; the README positions it for larger models with longer sequences. Of these, only pipeline parallelism (PP) is new here: it places consecutive layers on different GPUs, so each GPU holds a slice of the model's depth. To use it: add `policy.megatron_cfg` with `enabled: true`; the exemplar `grpo_math_1B_megatron.yaml` also sets `automodel_cfg.enabled: false`. Optimizer and learning-rate schedule then live under `policy.megatron_cfg.optimizer` and `policy.megatron_cfg.scheduler`.

Inputs are still Hugging Face checkpoints. NeMo RL does a one-time conversion to Megatron format, stored in `NRL_MEGATRON_CHECKPOINT_DIR` if set, otherwise `HF_HOME/nemo_rl`, otherwise `~/.cache/huggingface/nemo_rl`. HF stands for Hugging Face, and `HF_HOME` is the environment variable that sets its cache directory. It must be on storage visible to all nodes, and it is reused unless `force_reconvert_from_hf: true`.

**Animation: How config keys choose the backends**
1. The default 1B GRPO config: Automodel training loads the Hugging Face checkpoint directly, and vLLM generates. Weights are refit from the trainer into vLLM after each step.
2. grpo_math_1B_megatron.yaml flips megatron_cfg.enabled. The HF checkpoint is converted once to Megatron format; vLLM is still configured from the HF checkpoint.
3. With generation.backend: megatron, rollouts use Megatron Core's inference engine inside the Megatron policy worker, so no weight format conversion is needed between training and generation.
4. All options together. Per the refit guide, SGLang works with either policy backend when colocated, and with a Megatron policy when not; the repo also has TensorRT-LLM (NVIDIA's compiled inference engine) and Dynamo (its serving framework) backends.

**Generation backends.** The README names vLLM and Megatron as the generation backends, and the feature list adds SGLang. vLLM is wrapped by `VllmGeneration`, which starts `VllmGenerationWorker` Ray actors, distributes inputs, collects outputs and supports sleep and wake so that vLLM can release GPU memory between rollouts. A custom vLLM worker extension receives weight updates from IPC handles.

Megatron generation runs Megatron Core's `DynamicInferenceEngine` (with CUDA graphs, which record a decode step's many GPU kernel launches once and replay them as one launch, cutting the per-token launch overhead that can dominate decode when each step does little work) inside the `MegatronPolicyWorker`, which removes weight conversion and is tuned through `mcore_generation_config` under `policy.generation` (for example `buffer_size_gb`, `num_cuda_graphs`, `max_tokens`).

```
policy:
  automodel_cfg:
    enabled: false
  megatron_cfg:
    enabled: true
    tensor_model_parallel_size: 2
    pipeline_model_parallel_size: 1
  generation:
    backend: vllm          # or megatron, sglang
    vllm_cfg:
      tensor_parallel_size: 2
      gpu_memory_utilization: 0.6
```
*Sketch of the keys that choose backends. Training and generation have independent parallelism settings.*

> **warn:** Training parallelism and generation parallelism are separate settings. For example vLLM's `tensor_parallel_size` is unrelated to Megatron's `tensor_model_parallel_size`. Refit must reshape weights from the trainer's layout into the engine's layout, which is part of why refit transports matter (lesson 5).

**Sizing generation for a model.** Take `grpo_math_8B.yaml`: Llama-3.1-8B-Instruct on one node of 8 GPUs, colocated, vLLM `tensor_parallel_size: 1`, `gpu_memory_utilization: 0.6`, `max_total_sequence_length: 4096`. vLLM reads 0.6 as the fraction of the GPU's memory this instance may use ([engine arguments](https://docs.vllm.ai/en/latest/configuration/engine_args.html)): 48 GB of an 80 GB H100. The BF16 weights take about 16.1 GB (8.03 billion parameters x 2 bytes). The KV cache stores, for every token, a key and a value vector for each of 32 layers and 8 KV heads of 128 numbers ([Llama 3 paper](https://arxiv.org/abs/2407.21783), Table 3; 128 = 4,096 / 32 heads): 2 x 32 x 8 x 128 x 2 bytes = 128 KiB per token.

With TP 1 every GPU holds a full copy of the weights and has 31.9 GB left for KV: about 244,000 tokens, or 59 sequences of the full 4,096 tokens, per engine, 472 across the node's 8 engines. With TP 2 each GPU holds half the weights (8.0 GB) and half of every token's KV heads, so a 2-GPU engine fits about 610,000 tokens: 148 full-length sequences per engine, 592 per node. A step asks for 64 x 32 = 2,048 rollouts, so either way vLLM runs them in waves unless responses are short. TP 2 stores the weights 4 times per node instead of 8 and buys about 25% more concurrent sequences, at the cost of tensor-parallel communication in every layer of every decode step.

**Animation: Llama-3.1-8B on 8 GPUs at gpu_memory_utilization 0.6 (simplified)**
1. KV room per GPU in GB: 48 GB minus that GPU's share of the 16.1 GB of weights. Higher TP leaves more room on each GPU.
2. Full-length (4,096-token) sequences the whole node can hold at once: 472, 592, 654. The gain shrinks as the weight share does.

> **tip:** Simplified: vLLM also keeps activation and CUDA graph memory inside the 0.6, and most responses are shorter than the maximum. The sums also take 80 GB as 80 billion bytes; vLLM uses 0.6 of the reported total, about 85 billion on an H100, so about 3 GB more per GPU. Read the real number from vLLM's startup log line, "GPU KV cache size: N tokens, Maximum concurrency for 4,096 tokens per request: X" (printed by `vllm/v1/core/kv_cache_utils.py`), then set TP and `gpu_memory_utilization` from it.

**Quiz:** You want to post-train a model with hundreds of billions of parameters and 16k-token sequences. Which choice matches what the docs recommend?
A. Megatron backend, configured under policy.megatron_cfg, with its optimizer under megatron_cfg.optimizer
B. Automodel backend with vLLM, since it is the default
C. Hugging Face generation backend for rollouts
D. Convert to a Megatron checkpoint by hand and point NeMo RL at it

*Answer:* A. Megatron backend, configured under policy.megatron_cfg, with its optimizer under megatron_cfg.optimizer. The training-backends doc positions Megatron for scaling to very large models, and the README lists larger models with longer sequences under Megatron Core parallelisms. NeMo RL takes only HF checkpoints as input and converts them itself, so a hand-made Megatron checkpoint is not the documented path.

**Quiz:** A multi-node Megatron run crashes on node 2 because it cannot find the converted checkpoint that node 1 created. What is the documented fix?
A. Set force_reconvert_from_hf: true on every step
B. Switch to the Automodel backend
C. Point NRL_MEGATRON_CHECKPOINT_DIR (or HF_HOME) at shared storage visible to all nodes
D. Lower gpu_memory_utilization

*Answer:* C. Point NRL_MEGATRON_CHECKPOINT_DIR (or HF_HOME) at shared storage visible to all nodes. The converted Megatron checkpoint directory must be accessible from all nodes, for example on NFS (Network File System, a shared disk that every node mounts). The docs recommend a shared HF_HOME, which yields HF_HOME/nemo_rl.

**Quiz:** In the TP 1 setup each engine holds about 59 sequences of 4,096 tokens. You raise max_total_sequence_length to 8,192 and change nothing else. About how many full-length sequences fit per engine now?
A. About 118, because longer limits make vLLM allocate more blocks
B. Still about 59, because the KV budget is per sequence
C. About 29, because each full-length sequence now needs twice the KV memory
D. Zero, because 8,192 tokens exceed gpu_memory_utilization

*Answer:* C. About 29, because each full-length sequence now needs twice the KV memory. The KV room (31.9 GB, about 244,000 tokens) does not change; each full-length sequence needs twice as many tokens, so 244,000 / 8,192 is about 29. Shorter real responses still pack more.

## Lesson 5: Colocated vs non-colocated generation, and how weights are refit

Training and generation both want GPUs. NeMo RL offers two placements, chosen by `policy.generation.colocated.enabled`.

- **Colocated** (`true`, the default in `grpo_math_1B.yaml`): training and generation share the same GPUs and take turns. One RayVirtualCluster is created and up to two worker groups are placed on it (policy and vLLM). With Megatron generation, the engine lives inside the policy worker, so only one worker group is needed.
- **Non-colocated** (`false`): generation gets dedicated GPUs given by `colocated.resources.gpus_per_node` and `colocated.resources.num_nodes`, and two separate virtual clusters are created, one for training and one for inference.

How the GPUs are split in non-colocated mode, from the setup code in `grpo.py`:

- **One node:** you must set `resources.gpus_per_node` (> 0); training gets the rest. On an 8-GPU node with 2 generation GPUs, training gets 8 - 2 = 6.
- **Several nodes:** generation takes whole nodes. `resources.gpus_per_node` must equal `cluster.gpus_per_node`, and training gets `cluster.num_nodes - resources.num_nodes` nodes. With 4 nodes of 8 GPUs and 1 inference node, training gets 3 nodes (24 GPUs) and generation 8 GPUs.

Both counts must end up positive, or setup fails with an assertion.

**Animation: GPU split for three placements on 8-GPU nodes**
1. Colocated on 1 node: both phases use all 8 GPUs, in turn.
2. Non-colocated on 1 node with colocated.resources.gpus_per_node = 2: training keeps 6, vLLM gets 2. Both can be busy at once.
3. Non-colocated on 4 nodes with colocated.resources.num_nodes = 1: training gets 3 nodes (24 GPUs), generation 1 node (8 GPUs).

**Animation: What runs when, under each placement (illustrative)**
1. Colocated: training and generation take turns on the same GPUs. Every phase uses all GPUs, but phases never overlap. Durations are illustrative units, not measurements.
2. Non-colocated, synchronous: generation has its own GPUs and training its own. Without async mode each side still waits for the other, so each pool idles part of the time.
3. Async GRPO (needs non-colocated vLLM): generation keeps producing into a replay buffer while training consumes slightly older trajectories, bounded by max_trajectory_age_steps. Both pools stay busy.

**Refit** copies the updated policy weights into the generation engine after a training step. Colocated and non-colocated runs use different transports, selected by `policy.generation.refit_transport` (default `null` picks by topology):

- **Colocated, default:** CUDA IPC. The trainer streams CUDA IPC handles in chunks (over ZeroMQ for vLLM), and the engine rebuilds the tensors on the same GPU without a network copy. By default the staging buffers take 30% of the trainer's free GPU memory (`NRL_REFIT_BUFFER_MEMORY_RATIO`), split into two ping-pong buffers so one chunk is sent while the next is packed.
- **Non-colocated, default:** an NCCL broadcast from training workers to inference workers.
- **Other options** for non-colocated runs include `nccl_reshard` (the docs recommend it for models in the hundreds of billions of parameters), Megatron-native `mcore`, sparse-delta transports (sending only the weights that changed) over ZeroMQ or S3 object storage, and NIXL over a fast UCX or RDMA fabric.

NIXL is the NVIDIA Inference Xfer Library, a point-to-point transfer library from NVIDIA Dynamo. UCX (Unified Communication X) is an open-source communication framework that picks the best transport available. RDMA (remote direct memory access) lets a network card write straight into another machine's memory without that machine's CPU copying the data.

**Animation: Colocated refit with vLLM, step by step**
1. Training just finished on these GPUs. First the policy materializes any deferred parameter gathers so its weights are final.
2. The policy offloads what it does not need (for example optimizer state) to make room, then vLLM wakes up only its weight memory, not its KV cache yet.
3. Weights move in chunks as CUDA IPC handles: the bytes stay on the same GPU, so this is a handoff, not a network transfer.
4. The policy offloads the rest, and only now does vLLM allocate its KV cache. Ordering memory this way is what lets two large frameworks share one GPU.

**Predict:** In the colocated default config, vLLM's `gpu_memory_utilization` is 0.6. Training runs on the same GPUs. Why does vLLM not simply keep its memory all the time?

*Answer:* Because the trainer needs that memory during its phase. vLLM workers support **sleep and wake**: after rollouts, `finish_generation` releases vLLM's GPU memory so the policy can load its optimizer and activations; before the next rollout, refit wakes vLLM's weights, copies new weights, then wakes the KV cache. The 0.6 caps how much vLLM takes while it is awake.

**Async GRPO** overlaps the two phases. The async guide requires: `vllm_cfg.async_engine: true`; importance sampling correction in the loss (`use_importance_sampling_correction: true`), because training data comes from a slightly older policy: it multiplies each token's loss by that token's probability under the trainer's old policy divided by its probability under the policy that generated it; non-colocated inference for the vLLM backend (the Megatron backend has a colocated async recipe); and `grpo.async_grpo.enabled: true` with `max_trajectory_age_steps` bounding how many training steps old a trajectory may be. A background trajectory collector fills a replay buffer that the trainer samples from. The repo also has a beta Single-Controller (SC) async runtime (`run_grpo_single_controller.py`, with a TransferQueue data plane); despite its name it is a separate async path, not lesson 1's single-controller design.

**How the replay buffer decides what to train on.** Every trajectory carries two numbers: the weight version that generated it and the training step it is meant for (its target). With `max_trajectory_age_steps` = a, weights vk generate for steps k+1 up to k+a (the initial weights also for step 0). At step s the buffer returns only groups targeted at s, stalls the trainer if not enough are ready, and evicts anything generated before version s - a. Its size is `num_prompts_per_step` x a x 2. The guide's example for a = 1: a trajectory from v10 is inside the age window at steps 10 and 11 (it is generated for step 11) and is discarded at step 12.

**Animation: Async GRPO with max_trajectory_age_steps 1 (illustrative times)**
1. Start: generation runs the initial weights v0 and fills the batches targeted at steps 0 and 1. The trainer waits for the step-0 batch.
2. Step 0 trains on its batch (age 0) while v0 is still generating the step-1 batch. Both pools are busy.
3. Refit pushes v1. Generation pauses for it, then v1 generates for step 2. Step 1 trains on the v0 batch: age 1, the most a = 1 allows.
4. Step 2 trains on the v1 batch. Any v0 trajectory still in the buffer is now older than 2 - 1 = 1 and is evicted, never trained on.

Which policy is which, in the decoupled objective from the previous course: the **behavior** policy is vLLM's (its `generation_logprobs`, weights v0 for the step-1 batch), the **proximal** policy is the trainer's old policy, recomputed at the start of the step (`prev_logprobs`, weights v1), and the clip ratio is current over proximal. With `use_importance_sampling_correction: true`, the loss multiplies each token's term by exp(`prev_logprobs` - `generation_logprobs`), the proximal-over-behavior weight. It is not truncated unless you set `truncated_importance_sampling_type`.

**Animation: Importance weights for three tokens of a step-1 trajectory**
1. vLLM sampled these tokens with weights v0 and reported their probabilities (illustrative values).
2. At step 1 the trainer recomputes them under v1, its old policy for this step. One step of training moved them.
3. Weight = v1 prob / v0 prob = exp(prev_logprobs - generation_logprobs): 1.10, 0.50, 1.00. Token 1 counts half, since v1 would pick it half as often.

> **key:** Colocated means no idle GPUs between phases (within generation they still wait for the longest responses) but strictly sequential phases and careful memory handoffs; non-colocated means dedicated pools, a network refit (NCCL by default) and idle time unless you turn on async GRPO.

**Quiz:** You turn on `grpo.async_grpo.enabled: true` but leave colocated generation on (`colocated.enabled: true`) with the vLLM backend. What does the async guide say?
A. It works; async only changes the loss
B. Set max_trajectory_age_steps to 0 instead
C. Switch the training backend to Automodel
D. Disable colocated inference: async mode with vLLM needs dedicated generation resources

*Answer:* D. Disable colocated inference: async mode with vLLM needs dedicated generation resources. Async mode overlaps generation and training, which cannot happen on GPUs that must take turns. The async guide lists disabling colocated inference as required for the vLLM backend.

**Quiz:** A single node has 8 GPUs. You set colocated.enabled: false and colocated.resources.gpus_per_node: 8. What happens?
A. Training and generation each get 8 GPUs
B. Setup fails because training would get 8 - 8 = 0 GPUs
C. NeMo RL falls back to colocated mode
D. Generation gets 4 and training gets 4

*Answer:* B. Setup fails because training would get 8 - 8 = 0 GPUs. On one node, training gets cluster.gpus_per_node minus the inference GPUs. The setup asserts that the result is greater than 0, so this config is rejected.

**Quiz:** Async GRPO runs with max_trajectory_age_steps: 1. At training step 7 the buffer still holds a group generated with weights v5. What happens to it?
A. It is evicted: at step 7 only versions 6 and 7 are within the age window
B. It trains at step 7 with an importance weight to correct it
C. It waits in the buffer until step 8
D. The trainer stalls until it is regenerated with v7

*Answer:* A. It is evicted: at step 7 only versions 6 and 7 are within the age window. The minimum valid version is the current step minus max_trajectory_age_steps, 7 - 1 = 6. ReplayBuffer.sample evicts anything older, so the importance weight only ever corrects up to one step of staleness here.

## Lesson 6: Running the GRPO math example and reading its config

The GRPO entry point is `examples/run_grpo.py`. Without `--config` it uses `examples/configs/grpo_math_1B.yaml`: `Qwen/Qwen2.5-1.5B` trained on the OpenMathInstruct-2 dataset (5% split off for validation; NVIDIA's 14 million math problem-solution pairs written by Llama-3.1-405B-Instruct from the GSM8K and MATH training problems, each with an expected answer the math environment checks against), rewarded by the math environment, with the Automodel backend and colocated vLLM, on 1 GPU. Commands are launched through `uv run`, which keeps the environment in sync with the lock file: uv is a fast Python package manager, and `uv run` first makes the project's virtual environment match its pinned dependency versions, then runs the command inside it.

```
# default: grpo_math_1B.yaml on 1 GPU
uv run python examples/run_grpo.py

# same config on 8 GPUs of one node
uv run python examples/run_grpo.py cluster.gpus_per_node=8

# Megatron training backend instead of Automodel
uv run python examples/run_grpo.py \
  --config examples/configs/grpo_math_1B_megatron.yaml

# quick install check: GSM8K, 10 steps
uv run examples/run_grpo.py --config examples/configs/grpo_smoke.yaml
```
*From the README. Any YAML key can be overridden on the command line with dotted paths.*

Configs compose. `grpo_smoke.yaml` starts with `defaults: grpo_math_1B.yaml` and overrides only what changes: model `Qwen/Qwen3-0.6B`, dataset gsm8k (GSM8K, about 8.5 thousand grade-school math word problems released by OpenAI), 2 prompts x 4 generations, `train_global_batch_size: 8`, 10 steps, no checkpointing. The repo treats `examples/configs/*.yaml` as documented exemplars holding defaults, and `examples/configs/recipes/` as snapshots of working setups.

For multi-node runs on Slurm (the job scheduler many GPU clusters use to hand out nodes), the README launches the same command through `ray.sub` with `sbatch`, passing `COMMAND`, `CONTAINER` and `MOUNTS` as environment variables and overriding `cluster.num_nodes`. `ray.sub` is the repo's Slurm batch script that starts a Ray cluster on the allocated nodes, and `sbatch` is Slurm's command for submitting such a script.

The key fields of `grpo_math_1B.yaml`, by section:

- `grpo`: `num_prompts_per_step: 32`, `num_generations_per_prompt: 16`, `max_rollout_turns: 1`, `normalize_rewards: true`, `use_leave_one_out_baseline: true`, `val_period: 10`, `max_num_steps`, `async_grpo.enabled: false`.
- `loss_fn`: `reference_policy_kl_penalty: 0.01` (KL type k3), `ratio_clip_min` and `ratio_clip_max` both 0.2, `normalization: null` (the default, global token mean), `use_importance_sampling_correction: false`.
- `policy`: `model_name`, `train_global_batch_size: 512`, `train_micro_batch_size: 4`, `max_total_sequence_length: 512`, `precision: bfloat16`, `automodel_cfg` (enabled), `megatron_cfg` (disabled), `sequence_packing` (enabled), `optimizer`, `scheduler`.
- `policy.generation`: `backend: vllm`, `temperature: 1.0`, `max_new_tokens` tied to the max sequence length, `vllm_cfg` (`tensor_parallel_size: 1`, `gpu_memory_utilization: 0.6`, `async_engine: false`), `colocated.enabled: true`.
- `data`, `env.math` (`num_workers: 8`), `checkpointing`, `logger`, `cluster` (`gpus_per_node: 1`, `num_nodes: 1`).

What the less obvious fields mean. `reference_policy_kl_penalty` is the weight on the Kullback-Leibler term that keeps the policy near the frozen reference, and k3 names which per-token estimate of that divergence is used. With r the sampled token's probability under the reference divided by its probability under the policy, k3 equals r - 1 - ln r. It is zero when the two models agree, never negative, and its average over sampled tokens is an unbiased estimate of the true divergence, which is why GRPO uses it (used as a loss, its gradient only approximates the divergence's gradient). The ratio clips of 0.2 keep each token's probability ratio between 0.8 and 1.2 in the clipped objective.

`normalization` left at null means `global_token_mean`: the loss is averaged over every token in the batch, so tokens of long responses are not down-weighted, as DAPO recommends (older configs wrote this as `token_level_loss: true`; current NeMo RL rejects that key and asks for `normalization: global_token_mean`). `temperature: 1.0` samples from the model's unmodified probabilities, which is what the policy-gradient math assumes. `val_period: 10` runs validation every 10 steps.

`train_micro_batch_size: 4` reads as 4 sequences per forward and backward pass, but with `sequence_packing.enabled: true` (the default here) the count stops mattering. The packer fills bins of `sequence_packing.train_mb_tokens` = 512 x 4 = 2,048 tokens with as many whole sequences as fit, using `modified_first_fit_decreasing` (rl-infra-at-scale, lesson 5, teaches the algorithm and the attention boundaries). Peak activation memory is set by that 2,048-token budget; the number of micro-batches per step varies with response lengths. Gradients accumulate over all of them before the single optimizer step.

**Animation: 12 rollouts: fixed micro-batches of 4 vs packed 2,048-token bins**
1. Twelve sequences, prompt plus response, 3,031 real tokens in all.
2. Without packing: 3 micro-batches of 4, every row padded to the batch's longest sequence (505 tokens). 6,060 slots, 50.0% padding.
3. NeMo RL's MFFD packer with capacity 2,048 (real run): bin 1 holds the five long ones (2,045 tokens), bin 2 the seven short ones (986). Two passes instead of three.

**Animation: Rollouts per step must match the training batch**
1. Default 1B config: 32 prompts x 16 generations = 512 rollouts per step, which equals train_global_batch_size 512, so one step trains once on the whole batch. On 1 GPU there is one data-parallel rank, so it holds all 512.
2. The smoke config keeps the same relation at tiny scale: 2 x 4 = 8 rollouts and train_global_batch_size 8.
3. With 8 data-parallel training ranks, the Automodel worker splits the 512 rollouts into a local batch of 512 / 8 = 64 per rank (local_gbs = gbs // dp_size).

> **warn:** The loss config notes that `force_on_policy_ratio`, which fixes the probability ratio at 1.0 (valid only when the policy being trained is the one that sampled the data), requires the training batch to equal prompts per step times generations per prompt. If you raise `num_generations_per_prompt` without adjusting the batch size, the step no longer trains on exactly one batch of rollouts, which changes how on-policy the update is.

**How advantages are computed with these defaults.** With `use_leave_one_out_baseline: true`, rollout $i$ in a group of $N$ is compared against the mean of the *other* $N-1$ rewards, and with `normalize_rewards: true` it is divided by their sample standard deviation:

$$
b_i = \frac{1}{N-1}\sum_{j \neq i} r_j, \qquad A_i = \frac{r_i - b_i}{\sigma_i + \epsilon}, \quad \epsilon = 10^{-6}
$$
*From the GRPO guide. sigma_i is the sample standard deviation of the other N-1 rewards. If those N-1 rewards are all equal, NeMo RL skips the division and uses A_i = r_i - b_i. The epsilon of one millionth only guards against dividing by zero.*

**Animation: Leave-one-out advantages for a group of 4 math rollouts**
1. Four sampled answers to one prompt; two are verified correct. Rewards are 1 or 0.
2. Each baseline uses only the other three rewards. Rollout 0 sees [0, 0, 1]: mean 0.333. Rollout 1 sees [1, 0, 1]: mean 0.667.
3. Sample standard deviation of the other three is 0.577 for every rollout here, since each set holds one 1 and two 0s or two 1s and one 0.
4. A = (r - b) / std: correct answers get +1.155, wrong ones -1.155. The group's advantages are symmetric because rewards are balanced.
5. Now only rollout 0 is right: r = [1, 0, 0, 0]. Its peers [0, 0, 0] are all equal, so no division: A = 1 - 0 = 1.0. The others see [1, 0, 0] and get (0 - 0.333) / 0.577 = -0.577.
6. If all four are wrong, every baseline is 0 and every advantage is 0: the group carries no learning signal, whatever the normalization.

**Predict:** In the r = [1, 0, 0, 0] group, the one correct answer gets A = 1.0 while each wrong answer gets -0.577. Before reading on: is that 1.0 on the same scale as the -0.577 values?

*Answer:* No. The GRPO guide states the consequence directly: when the division is skipped, that rollout's advantage stays on the **raw reward scale** while its peers are on the **normalized** scale. The skip exists because the standard deviation of identical values computed in FP32 can be tiny rounding noise, and dividing by it would create exploding advantages.

Where to go next with the same config: switch `grpo.adv_estimator.name` to `reinforce_plus_plus` (REINFORCE++, which normalizes advantages across the whole batch instead of within each prompt's group) or to `gdpo` for several reward components (lesson 3); set `loss_fn.sequence_level_importance_ratios: true` with `normalization: sequence_mean` for GSPO's one ratio per response; for DAPO, enable `use_dynamic_sampling` (drop groups whose rewards are all equal), raise `ratio_clip_max` (for example to 0.28) and turn on overlong `reward_shaping`; or turn on async GRPO. The GRPO course explains each variant; the GRPO and DAPO guides and the exemplar YAML comments document the switches.

> **tip:** When a run misbehaves, check the config before the code: batch-size relations, `colocated` settings, `gpu_memory_utilization`, and `max_total_sequence_length` (which also caps generation through `max_new_tokens` and vLLM's `max_model_len`).

**Quiz:** You change only `grpo.num_generations_per_prompt` from 16 to 8 in the default config. Which other field should you revisit so that each step still trains once on exactly its rollouts?
A. policy.train_global_batch_size, from 512 to 256
B. cluster.gpus_per_node
C. loss_fn.reference_policy_kl_penalty
D. env.math.num_workers

*Answer:* A. policy.train_global_batch_size, from 512 to 256. Rollouts per step become 32 x 8 = 256. The default pairing keeps train_global_batch_size equal to that product, and force_on_policy_ratio explicitly requires the equality.

**Quiz:** A group of 4 rollouts has rewards [1, 1, 1, 0]. With the default leave-one-out and normalization settings, what advantage does the wrong rollout get?
A. -1.155
B. 0
C. -1.0, because its three peers are all 1 so the division is skipped
D. -0.577

*Answer:* C. -1.0, because its three peers are all 1 so the division is skipped. Its peers [1, 1, 1] are identical, so b = 1 and NeMo RL skips the std division: A = 0 - 1 = -1.0. Each correct rollout sees [1, 1, 0], mean 0.667 and sample std 0.577, so A = 0.333 / 0.577 = 0.577.

## Lesson 7: SFT, DPO and distillation on the same machinery

A GRPO step has four parts: generate, score with an environment, compute log-probs, train. Remove parts and you get the other algorithms. SFT keeps only the train step, on fixed text. DPO adds one extra forward pass with a frozen reference model. On-policy distillation keeps generation but scores with a teacher model instead of a reward. Each has its own entry script and exemplar YAML, and all of them reuse the same `Policy` object and its RayWorkerGroup from lesson 1.

**Animation: Which RL Actors each algorithm creates**
1. GRPO from lesson 1: policy, vLLM and an environment, plus a reference model for the KL term.
2. SFT: one Policy, created with init_reference_model=False, on a one-group cluster. No sampling, no rewards, no reference.
3. DPO: the same single worker group with init_reference_model=True. The reference weights sit on CPU and are swapped in for one forward pass.
4. On-policy distillation: the student generates with vLLM (so refit returns), the environment runs the rollout, and a teacher Policy scores the samples.

**SFT** (`examples/run_sft.py`, default config `examples/configs/sft.yaml`). Data is chat format: each example is a `messages` list of role and content turns, from `ResponseDataset` (input and output keys, as in lesson 3) or an `openai_format` JSONL with tool calls. `policy.tokenizer.chat_template` picks the rendering: omit it (or write `default`) for the tokenizer's own template, set it to null for a passthrough that concatenates messages you already formatted offline, or give a Jinja string; `sft.yaml` uses a custom one.

`sft_processor` tokenizes a conversation one message at a time: it renders the template for messages 1 to i and keeps only the new suffix, so every token belongs to exactly one message. `add_loss_mask_to_message_log` then sets the mask to 1 on assistant messages and 0 elsewhere, or only on the last message with `sft.only_unmask_final: true`. The loss is the negative log-likelihood of the masked-in tokens, averaged over all of them in the global batch. Packing is the same switch as in GRPO (lesson 6): `policy.sequence_packing.enabled` fills `train_mb_tokens` bins with whole conversations; `sft.yaml` leaves it off.

**Animation: Loss mask for a two-turn conversation, per message**
1. Qwen2.5 chat template, 52 tokens in all (real tokenization). Each message's tokens include its own template markup.
2. Default: both assistant turns are trained, 14 of 52 tokens. The prompt turns only condition the prediction.
3. only_unmask_final: true trains just the last reply, 7 tokens. Use it when earlier assistant turns are context you do not want imitated.

```
system    tokens=12 mask=0 '<|im_start|>system\nYou are a terse math tutor.<|im_end|>\n'
user      tokens=13 mask=0 '<|im_start|>user\nWhat is 7 x 8?<|im_end|>\n'
assistant tokens= 7 mask=1 '<|im_start|>assistant\n56<|im_end|>\n'
user      tokens=13 mask=0 '<|im_start|>user\nAnd 56 / 4?<|im_end|>\n'
assistant tokens= 7 mask=1 '<|im_start|>assistant\n14<|im_end|>\n'
total 52 trained 14
only_unmask_final trained: 7
```
*Real output: get_formatted_message_log and add_loss_mask_to_message_log copied verbatim from nemo_rl/data/llm_message_utils.py, run with the Qwen2.5-1.5B-Instruct tokenizer and sft_processor's defaults.*

> **tip:** Look at what the assistant message contains: `<|im_start|>assistant`, a newline, the reply, then `<|im_end|>`. Because `sft_processor` renders without a generation prompt, the header and the end-of-turn token belong to the assistant message and are trained too. Training on the end token is how the model learns to stop.

**DPO** (`examples/run_dpo.py`, `examples/configs/dpo.yaml`). Each example has a `context` (the prompt turns) and two ranked `completions`, rank 0 preferred; `BinaryPreferenceDataset` reads flat `prompt`, `chosen` and `rejected` keys instead. DPO trains on these pairs directly, with a frozen copy of the starting model as reference and no separate reward model; here is how NeMo RL's config names map onto its loss. A sequence's implicit reward r is the sum over its response tokens of policy minus reference log-probs (the mean if `preference_average_log_probs: true`), and the loss is:

$$
\mathcal{L} = w_p \cdot \big(-\log \sigma(\beta\,(r_c - r_r))\big) + w_s \cdot \mathcal{L}_{\text{SFT}}(\text{chosen})
$$
*From DPOLossFn: beta is dpo.reference_policy_kl_penalty (0.05 in dpo.yaml), w_p is preference_loss_weight (1) and w_s is sft_loss_weight (0). The SFT term is the negative log-likelihood of the chosen response.*

Where the reference comes from: `Policy(..., init_reference_model=True)` keeps a CPU copy of the starting weights inside each policy worker, and `get_reference_policy_logprobs` swaps them into the model for one forward pass (`use_reference_model`), then swaps back. So DPO is one worker group on one cluster: per pair, a reference forward pass, then a policy forward and backward, and no generation at all. Each batch interleaves chosen and rejected rows, which is why the Megatron path doubles `train_iters`. Sequence packing and dynamic batching are not supported for DPO (issue 719): both reorder rows, and the loss needs each chosen row paired with its rejected one.

**Animation: One preference pair through DPOLossFn (illustrative log-probs)**
1. Per-token log-probs of a 4-token chosen response (c1 to c4) and a 4-token rejected one (r1 to r4), under the policy and the frozen reference.
2. Chosen: the policy now likes every token a bit more than the reference. r_c = 0.2 + 0.3 + 0.1 + 0.1 = 0.7.
3. Rejected: it likes every token less. r_r = -0.6, so the margin r_c - r_r is 1.3.
4. Loss -log sigmoid(0.05 x 1.3) = 0.661, down from ln 2 = 0.693 at the start. With beta 0.1 it is 0.630; averaged log-probs shrink the margin to 0.325 and the loss to 0.685.

```
avg=False beta=0.05: r_c=0.700 r_r=-0.600 margin=1.300 pref_loss=0.6612
avg=False beta=0.1:  r_c=0.700 r_r=-0.600 margin=1.300 pref_loss=0.6303
avg=True  beta=0.05: r_c=0.175 r_r=-0.150 margin=0.325 pref_loss=0.6851
sft term 3.30; total with sft_loss_weight 0.1: 0.9912 (pref 0.6612 + 0.3300)
ln2 0.6931
```
*Real output of a 10-line script that does the same arithmetic as DPOLossFn on these values: masked sums of policy minus reference log-probs, -logsigmoid(beta x margin), and the summed chosen NLL for the SFT term.*

**Predict:** At step 0 the policy and the reference are the same weights. What preference loss does every pair have, whatever beta is, and what does the accuracy metric read?

*Answer:* Every margin is 0, so the loss is -log sigmoid(0) = ln 2 = 0.693 for every pair, and the logged `accuracy` (the fraction of pairs with r_c > r_r, a strict inequality) starts at 0. Both are useful sanity checks on the first validation step.

`sft_loss_weight` adds the NLL of the chosen response. With summed log-probs that is 3.3 nats here, so a weight of 0.1 adds 0.33, half again the preference loss, and it grows with response length. `sft_average_log_probs` (by default it follows `preference_average_log_probs`) switches the SFT term to a per-token mean.

**On-policy distillation** (`examples/run_distillation.py`, `examples/configs/distillation_math.yaml`: student Qwen3-1.7B-Base, teacher Qwen3-4B). The student samples with vLLM, so this path keeps generation and refit. A second Policy, named teacher, runs `get_topk_logits`, the PolicyInterface method from lesson 2, for the `topk_logits_k: 64` most likely tokens at every position of the student's samples. The loss is a KL divergence between the two top-k distributions, `kl_type` forward, reverse or mixed (`mixed_kl_weight: 0.5`). The setup places up to three worker groups on one cluster: student, teacher and vLLM. Training on the student's own samples means the teacher corrects the mistakes the student actually makes, not only text the student would never write.

**LoRA** (low-rank adaptation: the base weights stay frozen and each chosen linear layer learns a small update $BA$ of rank `dim`) works with SFT, DPO and GRPO on both backends: `policy.automodel_cfg.lora_cfg.enabled: true` (rank `dim: 8`, `alpha: 32`, so adapter updates are scaled by alpha / dim = 4) or `policy.megatron_cfg.peft` for Megatron. With Automodel and synchronous vLLM, GRPO's refit sends only the small A and B adapter matrices into an in-memory vLLM adapter, not the full weights.

**Quiz:** Why does a DPO run create no vLLM RayWorkerGroup?
A. Because vLLM cannot load the frozen reference model alongside the policy
B. Because DPO runs only on the Megatron backend, which generates in-process
C. Because DPO only scores fixed chosen and rejected text with forward passes; it never samples
D. Because the reference model, not the policy, produces the responses in DPO

*Answer:* C. Because DPO only scores fixed chosen and rejected text with forward passes; it never samples. DPO's inputs are complete preference pairs from the dataset. It needs log-probs of those tokens under the policy and the reference, both computed by the policy workers (the reference by swapping in its CPU weights). Nothing is generated, so there is nothing to refit either.

**Quiz:** A colleague trains SFT on multi-turn tutoring logs and sees the model imitate the tutor's early clarifying questions, which they only meant as context. Which switch matches their intent?
A. sft.only_unmask_final: true, so only the last assistant message is trained
B. tokenizer.chat_template: null, so the template stops marking assistant turns
C. policy.sequence_packing.enabled: true, so each turn becomes its own sequence
D. dpo.sft_loss_weight: 0.1, so imitation is down-weighted

*Answer:* A. sft.only_unmask_final: true, so only the last assistant message is trained. add_loss_mask_to_message_log masks in every assistant message by default; only_unmask_final keeps the mask on the final message alone (7 of 52 tokens in the example). A passthrough template changes rendering, not masking.

## Lesson 8: Running for real: metrics, checkpoints, export and a multi-node recipe

Lesson 6 got the 1-GPU example running. A real run lasts days on many nodes, so three questions come next: is it healthy, will it survive a crash and ship a model, and how do the large configs differ from the exemplar? NeMo RL answers all three with config keys and the files a run writes.

**Logging.** The single controller gathers every worker's metrics and writes them to the backends you enable: `logger.wandb_enabled`, `tensorboard_enabled`, `mlflow_enabled` and `swanlab_enabled` (all off in the exemplar; the console always prints a step summary), plus GPU utilization with `monitor_gpus`. Keys land under prefixes: `train/` per step, `validation/` for validation runs, `timing/train/` for the step's phases.

What to watch in a GRPO run:

- `train/reward` and validation `accuracy`: the learning signal itself.
- `train/mean_gen_tokens_per_sample` and `train/truncation_rate`: responses that grow until they hit `max_new_tokens` count as wrong in the math environment's accuracy (lesson 2), usually lose their final answer, and stretch every generation phase.
- `train/token_mult_prob_error` and `train/gen_kl_error`: the gap between vLLM's and the trainer's log-probs for the same tokens. Lesson 8 of rl-infra-at-scale explains them; mult error should sit near 1, and when it passes 1.05 NeMo RL also logs a plot of the worst sample (`train/token_mult_prob_error_plot_sample`).

The `timing/train/` keys measure the prerequisite course's step economics directly: `generation`, `policy_and_reference_logprobs`, `policy_training`, `prepare_for_generation/total` (the refit), `reward_calculation` and `total_step_time`. The console prints each as seconds and as a percent of the step. NVIDIA published such breakdowns for its Megatron backend; they are plotted below.

**Animation: Published GRPO step-time breakdowns, Megatron backend**
1. Llama 3.1 8B Instruct, 1 node of 8 GPUs: 112 s per step. Generation is 58 s, more than half. (NVIDIA blog, NeMo RL v0.3, average of steps 22 to 29.)
2. Llama 3.1 70B Base, 8 nodes, TP 4 and PP 4: 147 s. Refit grows to 14 s with the model; generation is still the largest part at 84 s.
3. Qwen3 30B-A3B (MoE), 8 nodes, EP 8 and TP 2: 167 s, with about 3,250 generated tokens per sample. All runs: 4,096 max length, 2,048 rollouts, batch 512, packing on.

> **key:** In all three published runs generation takes about half the step or more. Read your own `timing/train/` split before tuning: if generation dominates, the levers are vLLM parallelism and memory (lesson 4), non-colocated async generation (lesson 5) and response length, not the training backend.

**Checkpoints and resume.** With `checkpointing.enabled: true`, every `save_period` steps (10 in the exemplar) a run writes `checkpoint_dir/step_N/`: `policy/weights`, `policy/optimizer` (when `save_optimizer`), `policy/tokenizer`, `config.yaml`, `training_info.json` and the dataloader state. `keep_top_k: 3` keeps the 3 best periodic checkpoints by `metric_name` (`val:accuracy`, `higher_is_better: true`), and the newest is always kept. To resume, rerun the same command with the same `checkpoint_dir`: setup finds the latest `step_N` and restores weights, optimizer, step counter and dataloader position. Async GRPO also saves `replay_buffer.pt`.

**Export.** Checkpoints are sharded: PyTorch distributed checkpoint (DCP) files for Automodel, Megatron's `torch_dist` format for Megatron. The docs recommend this format during training and a Hugging Face export at the end, since Hugging Face format keeps only the weights. Automodel can also write Hugging Face weights itself with `policy.automodel_cfg.checkpoint.save_consolidated` set to `"every"` (at each save) or `"final"` (once, after a completed run).

```
# these need the checkpoint and, for Megatron, the mcore extra
CKPT_DIR=results/grpo/step_100

# Automodel (DCP) checkpoint to Hugging Face, then copy the tokenizer
uv run examples/converters/convert_dcp_to_hf.py --config=$CKPT_DIR/config.yaml \
  --dcp-ckpt-path=$CKPT_DIR/policy/weights --hf-ckpt-path=${CKPT_DIR}-hf
rsync -ahP $CKPT_DIR/policy/tokenizer ${CKPT_DIR}-hf/

# Megatron checkpoint to Hugging Face
uv run --extra mcore examples/converters/convert_megatron_to_hf.py \
  --config=$CKPT_DIR/config.yaml \
  --megatron-ckpt-path=$CKPT_DIR/policy/weights/iter_0000000/ \
  --hf-ckpt-path=${CKPT_DIR}-hf

# Megatron LoRA: merged model, or --adapter-only for a PEFT adapter
uv run --extra mcore python examples/converters/convert_lora_to_hf.py \
  --base-ckpt <base>/iter_0000000 --adapter-ckpt <run>/iter_0000000 \
  --hf-model-name Qwen/Qwen2.5-7B --hf-ckpt-path <out>
```
*From the checkpointing design doc. For Megatron LoRA, the adapter-only mode still needs the base checkpoint to rebuild the model before exporting.*

**Reading a large recipe.** `examples/configs/recipes/llm/grpo-qwen3-30ba3b-8n8g-megatron-cp2-r3.yaml` runs GRPO on Qwen3-30B-A3B, a mixture-of-experts model (30.5 billion parameters, 128 experts per layer, 8 active per token), on 8 nodes of 8 GPUs. Its `defaults` chain is `grpo_math_1B.yaml`, then `grpo_math_1B_megatron.yaml`, then `grpo_math_qwen30ba3b_megatron.yaml`, then the recipe, each overriding a few keys. The departures from the 1B exemplar, by what they change:

- **Training backend**: `megatron_cfg.enabled: true` with TP 4, PP 2, CP 2 and EP 4 (the megatron-core course covers what each splits).
- **Generation**: still colocated (inherited), vLLM `tensor_parallel_size: 4` with `expert_parallel_size: 4`, `max_new_tokens: 2048`, `max_model_len: 4096`.
- **Batch**: 16 prompts x 8 generations = 128 rollouts = `train_global_batch_size: 128`, micro-batch 1.
- **Packing**: on, with `make_sequence_length_divisible_by: 16` = 2 x CP x TP, the per-sequence padding rl-infra-at-scale lesson 5 derives for context parallelism.
- **Router replay**: `router_replay.enabled: true` with vLLM `enable_prefix_caching: true`. vLLM returns each token's experts and the trainer reuses them (rl-infra-at-scale lesson 8); vLLM refuses to return routes with prefix caching off, and NeMo RL rejects that combination.

**Animation: GPU layout of the Qwen3-30B-A3B recipe and its async variant**
1. Training: 16-GPU model-parallel groups (TP 4, PP 2, CP 2), replicated DP 4 times over the 64 GPUs. Expert layers instead split over EP 4.
2. Generation is colocated: the same 64 GPUs host 16 vLLM instances of 4 GPUs each, 128 / 16 = 8 rollouts per instance per step.
3. After training, refit hands weights over on the same GPUs with CUDA IPC, as in lesson 5.
4. The 10-node async variant adds 2 nodes of non-colocated vLLM (TP 4, EP 8, so 2 instances of 8 GPUs), turns on async GRPO with in-flight weight updates (a response can span two weight versions) and importance-sampling correction, and refits over NCCL.

```
experts 28.991B dense 1.541B total 30.532B (checkpoint 61.064 GB / 2 = 30.532B)
world 64 dense DP 4 expert DP 8
params/GPU 3.817B, d=8, bytes/param 7.5, model state 28.6 GB
rollouts/step 128 train_global_batch_size 128, per DP rank 32
vLLM engines colocated (TP4, EP4, 4 GPUs each): 16 rollouts per engine 8.0
async 10n8g: train 64 gen 16 vLLM TP4 EP8, 8 GPUs per engine: 2 engines
make_sequence_length_divisible_by 2*CP*TP = 16 train_mb_tokens = 4096
```
*Computed by a script from the recipe and the model's config.json (48 layers, hidden 2048, 128 experts of width 768, untied 151,936-token embeddings). The parameter total matches the checkpoint's size.*

Training state per GPU, with the megatron-core course's distributed-optimizer formula: the experts (29.0B of the 30.5B parameters) split over EP 4 and PP 2, the rest (attention, router, embeddings: 1.54B) over TP 4 and PP 2, so about 3.82B parameters per GPU. Optimizer state shards over 8 ranks for both parts (dense DP 4 x CP 2; expert data parallel 64 / (PP 2 x EP 4 x expert TP 1, inherited from grpo_math_qwen30ba3b_megatron.yaml) = 8), giving 6 + 12/8 = 7.5 bytes per parameter and about 28.6 GB per GPU before activations. The formula assumes FP32 gradient buffers, so read it as an upper estimate. Colocation works because the optimizer part is moved off the GPU before vLLM wakes (lesson 5).

To launch, wrap the same command in the repo's `ray.sub` with Slurm's `sbatch`, as lesson 6 showed for the 1B run, asking for 8 nodes:

```
# 8 nodes of 8 GPUs on Slurm, from the repo root
COMMAND="uv run ./examples/run_grpo.py \
  --config examples/configs/recipes/llm/grpo-qwen3-30ba3b-8n8g-megatron-cp2-r3.yaml \
  logger.wandb_enabled=True" \
CONTAINER=YOUR_CONTAINER \
MOUNTS="$PWD:$PWD" \
sbatch --nodes=8 --account=YOUR_ACCOUNT --job-name=YOUR_JOBNAME \
  --partition=YOUR_PARTITION --time=4:0:0 --gres=gpu:8 ray.sub
```
*Pattern from the README and the distillation guide. ray.sub starts a Ray cluster on the allocated nodes and runs COMMAND inside CONTAINER.*

**Quiz:** A run on Qwen3-30B-A3B shows `train/token_mult_prob_error` spiking to huge values on some steps, while the same settings on a dense 8B model stay near 1. What is the documented fix?
A. Raise vLLM gpu_memory_utilization so fewer sequences are preempted
B. Turn off sequence packing so every sequence is scored on its own
C. Switch the training backend to Automodel to match vLLM's kernels
D. Enable policy.router_replay.enabled and keep vLLM prefix caching on

*Answer:* D. Enable policy.router_replay.enabled and keep vLLM prefix caching on. On MoE models a few tokens can be routed to different experts by vLLM and by the trainer, which blows up the mean mult error. Router replay reuses vLLM's routing in the trainer; the router-replay guide reports mult error staying near 1.010 with it on a Nemotron MoE recipe. vLLM only returns routes with prefix caching on.

**Quiz:** A run with save_period: 10 crashes at step 37. You rerun the same command with the same checkpoint_dir. What happens?
A. It starts again from step 0 because the run did not finish
B. It resumes from step_30: weights, optimizer, step counter and dataloader position, so steps 31 to 37 are redone
C. It resumes from the best checkpoint by val:accuracy, which may be older than step_30
D. It resumes at step 37 from the logs

*Answer:* B. It resumes from step_30: weights, optimizer, step counter and dataloader position, so steps 31 to 37 are redone. Setup calls get_latest_checkpoint_path and restores the newest step_N, which retention always keeps. keep_top_k decides which older checkpoints survive, not where training resumes. Work after the last save is lost.

## Sources

- [NVIDIA-NeMo/RL GitHub repository (README)](https://github.com/NVIDIA-NeMo/RL)
- [NeMo RL documentation](https://docs.nvidia.com/nemo/rl/latest/index.html)
- [NeMo RL design doc: Design and Philosophy](https://docs.nvidia.com/nemo/rl/latest/design-docs/design-and-philosophy.html)
- [NeMo RL design doc: Generation Interface](https://docs.nvidia.com/nemo/rl/latest/design-docs/generation.html)
- [NeMo RL design doc: Training Backends](https://docs.nvidia.com/nemo/rl/latest/design-docs/training-backends.html)
- [NeMo RL guide: GRPO walkthrough](https://docs.nvidia.com/nemo/rl/latest/guides/grpo.html)
- [NeMo RL guide: Environments](https://docs.nvidia.com/nemo/rl/latest/guides/environments.html)
- [NeMo RL guide: Async GRPO](https://docs.nvidia.com/nemo/rl/latest/guides/async-grpo.html)
- [NeMo RL guide: Weight refit transports (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/refit.md)
- [Exemplar config: examples/configs/grpo_math_1B.yaml](https://github.com/NVIDIA-NeMo/RL/blob/main/examples/configs/grpo_math_1B.yaml)
- [Source: GRPO setup and loop (nemo_rl/algorithms/grpo.py)](https://github.com/NVIDIA-NeMo/RL/blob/main/nemo_rl/algorithms/grpo.py)
- [NVIDIA blog: NeMo-RL Megatron-Core support for optimized training throughput](https://developer.nvidia.com/blog/reinforcement-learning-with-nvidia-nemo-rl-megatron-core-support-for-optimized-training-throughput/)
- [NeMo RL guide: Environments, multi-reward and register_env (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/environments.md)
- [Source: advantage estimators, including GDPO (nemo_rl/algorithms/advantage_estimator.py)](https://github.com/NVIDIA-NeMo/RL/blob/main/nemo_rl/algorithms/advantage_estimator.py)
- [Source: multi-turn rollouts (nemo_rl/experience/rollouts.py)](https://github.com/NVIDIA-NeMo/RL/blob/main/nemo_rl/experience/rollouts.py)
- [GDPO: Group reward-Decoupled Normalization Policy Optimization (arXiv 2601.05242)](https://arxiv.org/abs/2601.05242)
- [NeMo RL guide: Supervised fine-tuning (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/sft.md)
- [NeMo RL guide: DPO (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/dpo.md)
- [NeMo RL guide: LoRA (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/lora.md)
- [Rafailov et al., Direct Preference Optimization (arXiv 2305.18290)](https://arxiv.org/abs/2305.18290)
- [NeMo RL design doc: Logger (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/design-docs/logger.md)
- [NeMo RL design doc: Checkpointing and export (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/design-docs/checkpointing.md)
- [NeMo RL guide: Router Replay (repo)](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/router-replay.md)
- [Recipe: grpo-qwen3-30ba3b-8n8g-megatron-cp2-r3.yaml](https://github.com/NVIDIA-NeMo/RL/blob/main/examples/configs/recipes/llm/grpo-qwen3-30ba3b-8n8g-megatron-cp2-r3.yaml)
