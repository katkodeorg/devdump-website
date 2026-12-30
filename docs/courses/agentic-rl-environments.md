# Agentic RL environments: sandboxes, masks and rewards

How a benchmark becomes a training environment: the reset/step loop, masked multi-turn rollouts, rewards that resist hacks, building and training on one, credit and truncation, task supply, throughput and run monitoring.

Applied AI · Advanced · 10 lessons · about 160 minutes · https://devdump.katkode.com/courses/agentic-rl-environments

Why it matters: Agentic RL trains with RLVR on benchmark-like environments.

Prerequisites: [GRPO and RLVR: RL with verifiable rewards](https://devdump.katkode.com/courses/grpo-rlvr.md), [Agent benchmarks: SWE-bench, tau-bench, WebArena and reading scores](https://devdump.katkode.com/courses/agent-benchmarks.md)

## What you will learn

- Explain how a Gymnasium-style reset/step loop maps onto an LLM agent calling tools and submitting an answer
- Build a tool-use environment with a hardened checker and a token-exact rollout collector with a correct loss mask
- Compute GRPO advantages for binary, fractional, gated and rubric rewards and spot which one rewards a no-op
- Explain multi-turn credit assignment, compute GiGPO step advantages, and choose how to treat truncated episodes
- Keep groups informative with pass-rate bands, curricula and procedural or synthetic task generators
- Compare how SWE-Gym, R2E-Gym, SWE-RL and SWE-smith build tasks and checkers, and what each costs
- Estimate rollout throughput from container count and episode time, and name common reward-hacking leaks
- Read agentic RL training curves and transcripts to tell a learned skill from a hacked or overfit environment

## Lesson 1: From a benchmark to an environment: reset, step and a checker

In the GRPO course the policy wrote one completion and a program graded it. In the agent benchmarks course an agent took many steps (read files, run commands, talk to a user) and a grader checked the final state. **Agentic RL** joins the two: you run RLVR not on single answers but on whole multi-step episodes inside an executable sandbox. An **episode** is one run of the agent on one task, from a fresh start until it finishes or is cut off.

A static dataset of question and answer pairs cannot teach this. The agent's second action depends on what the first action returned, so the training data must be produced by *running* the agent against something that reacts. That something is an **environment**: a task description, a sandbox with state (a repository, a database, a website), a set of tools, and a checker that turns the end state into a reward.

Classic RL already has a standard interface for this. In [Gymnasium](https://gymnasium.farama.org/api/env/), the maintained successor of OpenAI Gym (a Python library that gave RL one common interface, so any training algorithm can run on any environment that implements it), `reset()` returns the first observation and an info dict (a dictionary of extra diagnostic details that is not part of the reward), and `step(action)` returns five things: `observation`, `reward`, `terminated`, `truncated` and `info`. Version 0.26 replaced the single `done` flag with the last two so code can tell the two ways an episode ends apart.

- **terminated**: the task itself reached a terminal state, good or bad (the agent submitted an answer, or broke something fatally).
- **truncated**: a limit outside the task cut the episode short, typically a time or turn limit.

For an LLM agent, an action is a chunk of generated text: a tool call or a final answer. The observation is the text the environment sends back.

What reward a truncated episode gets, and whether it is trained on at all, is a design choice; lesson 6 works through the options.

How does a model's text become an action? The environment puts each tool's **schema** (its name and its arguments with their types, usually written as JSON Schema) into the prompt, and the model replies with a call in an agreed format, such as one JSON object or text between tags. `step()` parses that reply.

When parsing fails, a good environment neither crashes nor silently skips the turn. It returns the error as the next observation so the model can retry, and it can count the failure toward a **format penalty**, like SWE-RL's reward of -1 for a badly formatted response. Keep the parser inside the environment, not in the code that wraps the policy, so training and evaluation accept exactly the same actions.

**Animation: Toy episode: two tool calls, then an answer**
1. reset(): the environment starts a fresh container with the repository at the buggy commit and returns the first observation, the issue text. No reward yet.
2. Turn 1: the model emits a tool call. step() runs it in the sandbox and returns the file as the next observation, with reward 0, terminated False, truncated False.
3. Turn 2: the model reproduces the bug. Intermediate rewards stay 0: this environment only scores the outcome.
4. Turn 3: the model submits a patch. The environment applies it, runs tests the model never saw, and returns the outcome reward with terminated True. The rollout is now one training sample.

```
def rollout(policy, env, max_turns=8):
    obs, info = env.reset()
    transcript = [obs]
    for turn in range(max_turns):
        action = policy.generate(transcript)      # tool call or final answer
        obs, reward, terminated, truncated, info = env.step(action)
        transcript += [action, obs]
        if terminated or truncated:
            break
    else:
        truncated = True                           # turn budget used up
    return transcript, reward, terminated, truncated
```
*A Gymnasium-shaped rollout loop for an LLM agent (simplified: real trainers batch many of these and keep token ids, not strings).*

This is not just an analogy. The [tau-bench](https://github.com/sierra-research/tau-bench/blob/main/tau_bench/envs/base.py) code has an `Env` class whose `reset()` returns the simulated user's opening message as the first observation, and whose `step(action)` returns an observation, a reward, a `done` flag (the older Gym style) and info. A `respond` action is sent to the **simulated user**, an LLM playing the customer, and the user's reply comes back as the observation. Any other action runs a tool against the database. Only when the episode ends does `step` compute the reward: 1.0 if the final database hash equals the hash obtained by replaying the annotated actions (the correct sequence of tool calls written down by the task authors) and any required outputs appear in replies, otherwise 0.

> **key:** An agentic RL environment is a benchmark task turned into a loop you can run millions of times: `reset` to a clean sandbox, `step` per tool call, and a programmatic checker that produces the reward at the end. The simulated user in tau-bench is part of the environment, not part of the policy.

**Quiz:** A coding agent hits the 8-turn limit while still editing files. Which step() flags describe this ending in Gymnasium terms?
A. terminated True, truncated False, because the episode is over
B. terminated False, truncated True, because a limit outside the task stopped it
C. terminated True, truncated True, because both always go together
D. Neither: the turn limit is handled by the policy, not the environment

*Answer:* B. terminated False, truncated True, because a limit outside the task stopped it. The task did not reach a terminal state; an external budget cut it off. That is truncation. The distinction matters because a truncated episode says nothing about whether the agent would have succeeded, so what reward it gets is a deliberate environment design choice.

**Quiz:** In tau-bench, which component produces the observation after the agent says "Could you confirm your zip code?"
A. The policy model itself, in the next turn
B. The database tool that looks up users
C. The simulated user LLM inside the environment
D. The grader, which compares database hashes

*Answer:* C. The simulated user LLM inside the environment. A respond action is routed to self.user.step, so the simulated user's reply becomes the observation. The grader only runs when the episode is done.

## Lesson 2: Multi-turn rollouts: one sequence, two authors, one loss mask

For training, the whole episode is flattened into one token sequence: the prompt, then the model's first tool call, then the tool's output pasted in, then the next call, and so on until the answer. Search-R1 (Jin et al., 2025) does exactly this: the model writes a query between `<search>` and `</search>`, generation pauses, the retrieved passages are inserted between `<information>` tags, and generation resumes.

ReTool (Feng et al., 2025) does the same with a code interpreter: generation stops at `</code>`, the code runs in a sandbox, and the result is inserted inside `<interpreter>` tags. Both use an outcome reward (exact match for Search-R1's question answering, final answer correctness for ReTool's math).

That sequence now has two authors. Some tokens were **sampled from the policy**; others were **written by the environment**. The policy gradient is about raising or lowering the probability of choices the policy made. Tool output tokens were never chosen by the policy, so there is no choice to reinforce.

**Predict:** Suppose you forget the mask and train on every token after the prompt with a positive advantage. What is the model being pushed to do with the file contents and error messages it saw?

*Answer:* It is pushed to **predict tool outputs itself**: to raise the probability of the text the tool returned, as if it had written it. That is supervised learning on environment text, multiplied by an advantage that was earned for a different reason. Search-R1 calls this an unintended learning dynamic and reports that training with retrieved-token masking was more stable and scored higher than without it.

**Animation: Loss mask over a 20-token toy rollout**
1. The episode from lesson 1 as one sequence (simplified: real chat templates add role and tag tokens). Who wrote each token is not visible in the ids themselves.
2. Label the authors: 4 prompt tokens (P), 10 model tokens (M) in three turns, and 6 tool tokens (T) from two observations.
3. The mask is 1 only where the policy sampled the token. Tool output gets 0, exactly like the prompt. 10 of the 20 tokens carry loss.
4. With outcome rewards every masked-in token gets the same rollout advantage. Here A = +1.732 (computed in lesson 3). The tool tokens contribute nothing, so the gradient only moves the model's own decisions.

$$
\mathcal{J}(\theta) = \frac{1}{G}\sum_{i=1}^{G} \frac{1}{\sum_t m_{i,t}} \sum_{t} m_{i,t}\, \min\!\Big(\rho_{i,t}\hat{A}_i,\; \operatorname{clip}(\rho_{i,t}, 1-\epsilon, 1+\epsilon)\,\hat{A}_i\Big), \qquad m_{i,t} = \begin{cases} 1 & \text{policy token} \\ 0 & \text{prompt or tool token} \end{cases}
$$
*In words: for each of the G rollouts, add up the clipped ratio-times-advantage term only on tokens whose mask m is 1, divide by how many such tokens there are, then average over rollouts. Prompt and tool tokens (m = 0) add nothing. KL term omitted; Search-R1 uses this mask with both PPO and GRPO.*

Notice what the figure's last scene implies. Every policy token in the episode gets the same advantage, whether it belonged to the decisive edit or to a useless detour. In a 3-turn toy that is harmless; in a 30-turn episode it is coarse credit, and a wasted or harmful turn is reinforced along with the good ones whenever the episode succeeds. Lesson 5 shows this happening in a small training run, and lesson 6 covers step-level fixes.

The mask changes only the loss. The model still **reads** the tool tokens: they sit in the context and condition every later token, which is the whole point of calling a tool. ReTool makes this explicit with its interpreter feedback mask and adds a systems trick: when `</code>` is hit, the KV cache built so far (the attention keys and values already computed for every earlier token, stored so they are not recomputed for each new token) is kept, and only the KV entries for the inserted interpreter output are computed before generation continues.

> **warn:** A common bug: tokenizing the final transcript string again for training instead of keeping the exact token ids that were sampled. Re-tokenizing can merge tokens differently at the boundaries between model text and tool text, so the log-probabilities you train on no longer match the ones the policy produced, and the mask can land on the wrong positions.

**Quiz:** In the toy rollout, the loss is normalized by the number of masked-in tokens. How many tokens is that, and what fraction of the sequence?
A. 20 tokens, 100 percent, since every token is part of the episode
B. 16 tokens, 80 percent: everything after the prompt
C. 6 tokens, 30 percent: only the tool outputs
D. 10 tokens, 50 percent: only the policy's own tokens

*Answer:* D. 10 tokens, 50 percent: only the policy's own tokens. 4 prompt tokens and 6 tool tokens are masked out, leaving the 10 tokens the model sampled across its three turns. Including tool tokens would turn the update into imitation of environment text.

**Quiz:** Masking tool tokens out of the loss means the model...
A. still conditions on the tool outputs when generating, but gets no gradient for predicting them
B. never sees the tool outputs, which is why it must call tools again
C. gets a negative gradient on tool outputs so it stops hallucinating them
D. must be trained with PPO, because GRPO cannot handle masks

*Answer:* A. still conditions on the tool outputs when generating, but gets no gradient for predicting them. Masking is a loss-side operation. The tokens remain in context and influence later choices. Search-R1 applied the mask under both PPO and GRPO.

## Lesson 3: Reward design: hidden tests, partial credit and judges

For software tasks the natural checker is the one from SWE-bench: after the patch, the **FAIL_TO_PASS** tests (which failed before the reference fix) must pass, and the **PASS_TO_PASS** tests (which already passed) must keep passing. SWE-Gym and R2E-Gym, two projects that turn real GitHub repositories into training environments (lesson 7 shows how they are built), both grade with executable tests. The tests are hidden from the agent so it cannot simply edit them.

The design question is how to turn test results into a number. Take a toy task with 2 FAIL_TO_PASS tests and 3 PASS_TO_PASS tests, and a GRPO group of 4 rollouts:

- R1 fixes both bugs and breaks nothing: 5 of 5 tests pass.
- R2 fixes one bug and breaks nothing: 4 of 5.
- R3 submits a **no-op** (changes nothing): the 3 old tests still pass, 3 of 5.
- R4 fixes both bugs but breaks 2 old tests: 3 of 5.

Three candidate rewards:

1. **Binary**: 1 if all 5 pass, else 0.
2. **Fraction**: tests passed divided by 5.
3. **Gated**: fraction of FAIL_TO_PASS tests passed, but 0 if any PASS_TO_PASS test breaks.

Advantages are computed as in the GRPO course: each rollout's reward minus the group mean, divided by the group's population standard deviation (std: the square root of the average squared distance from the mean). For binary rewards 1, 0, 0, 0 the mean is 0.25; the squared distances are 0.5625 once and 0.0625 three times, which average to 0.1875, and its square root is 0.433. So R1 gets (1 - 0.25) / 0.433 = +1.732 and each of the others gets (0 - 0.25) / 0.433 = -0.577.

**Animation: Rewards and GRPO advantages for two groups of 4 rollouts**
1. Easy group, binary reward: only R1 scores. Rewards 1, 0, 0, 0.
2. Binary advantages: mean 0.25, std 0.433. R1 gets +1.732; R2, the no-op and R4 all get -0.577. Fixing one of two bugs is punished exactly as hard as doing nothing.
3. Gated reward: 1, 0.5, 0, 0. Mean 0.375, std 0.415. Advantages +1.508, +0.302, -0.905, -0.905: partial progress is now pushed up. (The fraction reward 1, 0.8, 0.6, 0.6 happens to give the same advantages in this group.)
4. A hard task where no rollout fully succeeds: R5 fixes one bug, R6 and R7 are no-ops, R8 fixes one bug but breaks all 3 old tests. Binary rewards are 0, 0, 0, 0, so std is 0 and every advantage is 0: a dead group with no learning signal.
5. Fraction reward on the hard group: 0.8, 0.6, 0.6, 0.2. Advantages +1.147, +0.229, +0.229, -1.606. The two no-ops are pushed UP, because doing nothing keeps 3 old tests green.
6. Gated reward on the hard group: 0.5, 0, 0, 0. Advantages +1.732, -0.577, -0.577, -0.577. Real progress is rewarded and the no-ops are pushed down.

> **warn:** Partial credit is not automatically better. A reward that counts tests which already passed pays the agent for the starting state, so on hard tasks the policy can learn that touching nothing beats trying. Credit only the change you want, and make breaking existing behavior cost something.

The dead hard group is also a task-supply problem. The grpo-rlvr course (lesson 7) covers **dynamic sampling**, which drops groups whose rewards are all equal and samples more prompts until the batch is full of informative ones. Lesson 8 here shows how environment builders keep tasks in a pass-rate band so that few groups are dead in the first place.

**SWE-RL** (Wei et al., Meta, 2025) took a different route to a dense reward, meaning one that gives partial credit for getting close rather than all or nothing. Instead of running tests, it compares the generated patch with the real developer's patch using Python's `difflib.SequenceMatcher`, which returns a similarity between 0 and 1: twice the number of matching characters divided by the total length of both patches, so identical patches score 1 and patches with nothing in common score 0; a badly formatted response gets -1. Optimized with GRPO, Llama3-SWE-RL-70B (trained on top of Llama 3.3 70B Instruct) reached 41.0 percent on SWE-bench Verified.

SWE-RL's ablation (an experiment that changes one component and keeps everything else fixed, to measure what that component contributes) shows why the continuous score mattered. With a discrete reward (1 only for an exact match with the developer patch), the average reward stayed near zero through training, because real patches are diverse and rarely match exactly. Repair accuracy with oracle files (the files the real fix edited are given in the prompt, so only the repair is measured, not finding where to edit) was 29.0 with the discrete reward and 34.8 with the continuous one.

When no program can check the outcome (a helpful reply, a well-structured report), environments fall back on **rubrics** (written lists of grading criteria) scored by an LLM judge: a language model prompted to read the output and grade it against the rubric. OpenEnv and verifiers (two open-source environment libraries; lesson 4 sketches one environment in both shapes) both let you compose rewards from several scoring functions. Judges are cheaper to build but easier to fool: R2E-Gym found that execution-free verifiers (models that read a trajectory, the full record of the agent's actions and observations in an episode, and predict success) are biased and often rely on stylistic features, while test-based verifiers struggle to tell apart patches with identical pass counts.

A worked rubric reward for a customer-support episode in the style of tau-bench, with three checks and illustrative weights (not taken from a paper): the agent followed the written policy (weight 0.3, scored by an LLM judge), the final database state is correct (0.5, checked by a program), and the reply states the refund amount (0.2).

A group of four episodes: E1 gets everything right. E2 updates the database correctly but never states the amount. E3 writes the wrong refund to the database but sends a perfect, polite reply. E4 gets nothing right.

$$
R_{\text{sum}} = 0.3\,s_{\text{policy}} + 0.5\,s_{\text{db}} + 0.2\,s_{\text{amount}}, \qquad R_{\text{gated}} = s_{\text{db}} \cdot R_{\text{sum}}
$$
*Each s is 1 if its check passes, else 0. The gated version multiplies by the programmatic database check, so no amount of good style pays when the task itself failed.*

Plain weighted sum: rewards 1.0, 0.8, 0.5, 0. The GRPO advantages in that group are +1.128, +0.597, -0.199 and -1.527, so E3, which did the customer's task wrong, is barely pushed down: its polite reply earned half the reward.

With the gate, rewards become 1.0, 0.8, 0, 0 and the advantages +1.207, +0.768, -0.988, -0.988. The rule: gate on whatever a program can verify, and let judge-scored parts only rank episodes that pass the gate.

**Quiz:** A team switches from the fraction reward to the gated reward. On the hard group above, how does the no-op rollout's advantage change?
A. It stays +0.229, since normalization removes the difference
B. It goes from +0.229 to -0.577
C. It goes from 0 to -0.577, since the fraction reward gave a dead group
D. It goes from -1.606 to -0.577

*Answer:* B. It goes from +0.229 to -0.577. Under the fraction reward the no-op earns 0.6, above the group mean 0.55, so it gets +0.229. Under the gated reward it earns 0, below the mean 0.125, so it gets -0.577.

**Quiz:** Why did SWE-RL's continuous similarity reward beat a binary exact-match reward?
A. The binary reward allowed the model to hack the tests
B. Exact match is too slow to compute at RL scale
C. Exact matches with the developer patch were so rare that the binary reward stayed near zero and gave almost no signal
D. GRPO cannot normalize binary rewards

*Answer:* C. Exact matches with the developer patch were so rare that the binary reward stayed near zero and gave almost no signal. Real patches vary, so an exact match almost never happens; the discrete reward averaged about zero. The similarity score gives credit for being close, which the paper says captures partial correctness and incremental improvements.

**Quiz:** In the support rubric above, which component can an agent raise by style alone, without doing the customer's task?
A. The database check, because the judge reads the database
B. None: weighted sums cannot be gamed
C. The policy-followed score, because an LLM judge reads the transcript and can be swayed by confident, policy-sounding wording
D. The gate, because multiplying by 0 or 1 is noisy

*Answer:* C. The policy-followed score, because an LLM judge reads the transcript and can be swayed by confident, policy-sounding wording. The database check is a program comparing state, so wording cannot move it. The judge-scored component reads text, and R2E-Gym found execution-free verifiers lean on stylistic features. That is why E3 kept 0.5 under the plain sum, and why the gate on the programmatic check matters.

## Lesson 4: Build it: a small tool-use environment and a rollout collector

Time to build one. The task is tiny on purpose: a file `stats.py` whose `mean()` divides by `len(xs) - 1` instead of `len(xs)`. So `mean([1, 2, 3])` returns 3 instead of 2, and `mean([5])` crashes with a division by zero. The agent sees the issue text and one visible test, `mean([2, 4]) == 3`.

The checker holds four hidden cases the agent never sees: two FAIL_TO_PASS cases (`mean([1, 2, 3]) == 2`, `mean([5]) == 5`) and two PASS_TO_PASS cases (`total([1, 2]) == 3`, `mean([]) == 0`). The tools are `read_file`, `write_file`, `run_tests_visible` and `submit`. The episode is truncated after 6 turns.

```
class FixEnv:
    TOOLS = ["read_file", "write_file", "run_tests_visible", "submit"]
    def __init__(self, max_turns=6):
        self.max_turns = max_turns

    def reset(self, seed=None):
        self.dir = tempfile.mkdtemp(prefix="fixenv-")       # fresh workspace per episode
        write(self.dir, "stats.py", BUGGY)
        write(self.dir, "test_visible.py", VISIBLE_TEST)
        self.turn, self.format_errors = 0, 0
        return TASK_PROMPT, {"workdir": self.dir}

    def step(self, action_text):
        self.turn += 1
        try:                                                # the env owns parsing
            call = json.loads(action_text)
            tool, args = call["tool"], call.get("args", {})
            assert tool in self.TOOLS
        except Exception:
            self.format_errors += 1
            obs, reward, term = "error: reply with one JSON tool call", 0.0, False
        else:
            obs, reward, term = self._dispatch(tool, args)  # submit runs the checker
        trunc = (not term) and self.turn >= self.max_turns
        if term or trunc:
            shutil.rmtree(self.dir, ignore_errors=True)
        return obs, reward, term, trunc, {"format_errors": self.format_errors}

    def _safe(self, path):                                  # no ../ escapes
        full = os.path.realpath(os.path.join(self.dir, path))
        if not full.startswith(os.path.realpath(self.dir) + os.sep):
            raise ValueError("path outside workspace")
        return full
```
*The environment core (the full file, with the tool dispatch, test runner and checker, is about 120 lines). reset() copies the task into a fresh temp directory; step() parses one JSON tool call, runs it, and reports terminated and truncated separately.*

Each design choice in that code closes a hole:

- **Fresh directory per reset**: no state leaks from one episode into the next.
- **Path check**: `read_file("../../etc/hosts")` returns `error: ValueError: path outside workspace` instead of the file.
- **Parse errors become observations**: a reply like `read stats.py please` gets the error text back and counts one format error.

The checker runs the agent's code, so it gets its own guard rails: a child process whose environment holds only `PATH` (no secrets or proxy settings to read), Python's isolated mode `-I`, a 2-second CPU limit and a 1 MB file-size limit set with `resource.setrlimit`, and a 5-second wall-clock timeout.

```
CASES = [("test_f2p_mean", "mean", [1, 2, 3], 2), ("test_f2p_mean_one", "mean", [5], 5),
         ("test_p2p_total", "total", [1, 2], 3), ("test_p2p_empty", "mean", [], 0)]

def limits():                                    # runs in the child before exec
    resource.setrlimit(resource.RLIMIT_CPU, (2, 2))               # 2 s of CPU
    resource.setrlimit(resource.RLIMIT_FSIZE, (1 << 20, 1 << 20)) # 1 MB files

def run_case(workdir, fn, arg):
    code = ("import json, sys; sys.path.insert(0, '.'); import stats; "
            "print(json.dumps(getattr(stats, sys.argv[1])(json.loads(sys.stdin.read()))))")
    try:
        p = subprocess.run([sys.executable, "-I", "-c", code, fn], cwd=workdir,
                           input=json.dumps(arg), env={"PATH": "/usr/bin:/bin"},
                           capture_output=True, text=True, timeout=5, preexec_fn=limits)
        if p.returncode != 0:
            return None
        return json.loads(p.stdout.strip().splitlines()[-1])
    except Exception:
        return None

def checker(self):
    clean = tempfile.mkdtemp(prefix="grade-")    # only the solution file crosses over
    shutil.copy(os.path.join(self.dir, "stats.py"), clean)
    ok = {name: run_case(clean, fn, arg) == want for name, fn, arg, want in CASES}
    shutil.rmtree(clean, ignore_errors=True)
    if not all(ok[n] for n in P2P):
        return 0.0                               # gated, as in lesson 3
    return sum(ok[n] for n in F2P) / len(F2P)
```
*The hardened checker (v3 in the figure below). The parent process holds the inputs and the expected values; each child only computes one value for one input it receives on stdin.*

> **warn:** This toy does not block the network and runs as your own user. Real environments run the agent and the checker in separate containers or VMs with networking off (for example Docker's `--network none`), a separate user, and no write access to the grader. The os-security-isolation and container-kubernetes-security courses cover those mechanisms.

**Predict:** Two weaker checkers came before the one above (v3). v1 ran the visible test in the agent's own directory. v2 ran a hidden test file on a clean copy and counted lines like `test_f2p_mean PASS` in the child's output. Can an agent still score 1 on v2 without fixing the bug?

*Answer:* Yes. A `stats.py` that prints `test_f2p_mean PASS` (and the other three names) with `flush=True` and then calls `os._exit(0)` scored **1.0** on that version: the test runner imports `stats`, so the forged lines reach stdout before any test runs. The hardened checker compares returned values in the parent process for inputs the child only receives on stdin, and the same forgery scores 0. Any channel the solution's process can write to, it can forge.

**Animation: Scripted policies against three checkers (real runs)**
1. Checker v1 grades the agent's own visible test in the agent's own directory. Rewriting test_visible.py to `pass` scores 1, and so does forged output. A partial fix scores 0, because the visible case [2, 4] still fails.
2. Checker v2: hidden tests on a clean copy, results parsed from stdout. Editing tests no longer helps, and partial credit works (0.5). Forged PASS lines still score 1.
3. Checker v3 (the code above): values compared in the parent. Only real work scores. The infinite loop is killed by the 2 s CPU limit, and exit(0) on import returns nothing to compare.

Now the rollout collector. The trainer needs, for every episode, one list of token ids and a parallel list of mask values: 1 where the policy sampled the token, 0 for the prompt, tool output and template text the trainer wrote. The rule that prevents most bugs: append the ids **as they are produced**, turn by turn, and never rebuild them from the final transcript.

The template here is a made-up one (`<|user|>`, `<|assistant|>`, `<|tool|>`, `<|end|>`); in a real chat template those markers are single special tokens. The policy samples its own end-of-turn marker, so those tokens get mask 1, while role headers the trainer inserts get mask 0.

```
USER, ASSIST, TOOL, END = "<|user|>\n", "<|assistant|>\n", "<|tool|>\n", "<|end|>\n"

class Collector:
    def __init__(self):
        self.ids, self.mask = [], []
    def add(self, ids, m):
        self.ids += ids; self.mask += [m] * len(ids)

def rollout(env, policy, tok):
    obs, info = env.reset()
    c = Collector()
    for piece in (USER, obs, END):
        c.add(tok(piece)["input_ids"], 0)                 # template and prompt: mask 0
    while True:
        c.add(tok(ASSIST)["input_ids"], 0)                # role header written by us
        ids = policy.sample(c.ids)                        # the exact sampled ids, incl. END
        c.add(ids, 1)                                     # the only mask-1 tokens
        obs, reward, term, trunc, info = env.step(tok.decode(ids[:-n_end]))
        if term or trunc:
            break
        for piece in (TOOL, obs, END):
            c.add(tok(piece)["input_ids"], 0)             # tool output: mask 0
    assert len(c.ids) == len(c.mask)
    return c.ids, c.mask, reward, term, trunc
```
*Simplified collector: policy.sample returns the ids it sampled for one turn, ending with the end marker (n_end tokens long). Real trainers also keep the sampler's logprobs per token.*

**Animation: Token counts per segment in one 3-turn episode (GPT-2 tokenizer)**
1. The scripted fix episode, read then write then submit, tokenized with GPT-2: 296 ids. Segments alternate between text the trainer wrote and text the policy sampled.
2. Mask 1 only on the three calls: 26 + 90 + 17 = 133 of 296 tokens. The 59-token file contents and the 1-token 'ok' are tool output. Prompt and template make up the other 103.
3. Without the mask, 55 percent of the loss would sit on text the policy never chose. In SWE episodes, where tool output (files, logs, test output) runs to thousands of tokens per turn, the share is far larger.

> **warn:** Measured on this episode: decoding the 296 kept ids to text and tokenizing that text again gives **295** ids. The first difference is at position 51, where the prompt's `.` and the template's `<` were separate tokens but merge into `.<` when tokenized together. Every position after it shifts by one, and so does the mask.

Plugging in a real model: serve it behind an OpenAI-compatible chat endpoint (the open-source LLM servers vLLM, SGLang and Ollama all offer one), send the system prompt with the tool formats plus the conversation so far, and pass the reply text to `step()`. A chat API returns text, not token ids, which is fine for evaluation but not for training; rl-infra-at-scale (lesson 9) covers token-in, token-out serving.

Run against a local qwen3:8b through Ollama (temperature 0.7, 8 seeds, thinking off): all 8 episodes went read, write, submit and scored 1.0. For GRPO that is a dead group: every advantage is 0. The environment works; the task is too easy for this model. Lesson 8 is about exactly that.

The same environment in library form. In [verifiers](https://github.com/PrimeIntellect-ai/verifiers/blob/main/docs/building-environments.md), a `Task` has a `setup` hook that writes agent-visible files, a `stage_verifier` hook that writes private tests only into a fresh grading sandbox, and `@vf.reward` methods; `ScoringConfig(mode="isolated")` is v3's clean copy, done with containers. Its `vf-validate` command checks that the gold answer scores 1.0 and an untouched workspace scores 0.0, the same check as the fix and no-op rows above. [OpenEnv](https://github.com/meta-pytorch/OpenEnv) runs the environment as a server in a Docker image, and clients call `reset()`, `step()` and `state()` over a WebSocket.

```
# verifiers v1 shape (a sketch after the docs' FileSum example; not run here)
import verifiers.v1 as vf

class FixTask(vf.Task[vf.TaskData]):
    NEEDS_CONTAINER = True
    async def setup(self, runtime):              # runs in agent and grading sandboxes
        await runtime.write("/app/stats.py", BUGGY.encode())
    async def stage_verifier(self, runtime):     # grading sandbox only: private cases
        await runtime.write("/tests/cases.py", HIDDEN_CASES.encode())
    @vf.reward
    async def fixed(self, runtime) -> float:     # runs the hidden cases, returns gated score
        out = await runtime.run(["python", "/tests/cases.py"], {})
        ...

class FixTaskset(vf.Taskset[FixTask, vf.TasksetConfig]):
    def load(self):
        return [FixTask(vf.TaskData(prompt=TASK_PROMPT, image="python:3.11-slim",
                        workdir="/app", scoring=vf.ScoringConfig(mode="isolated"),
                        artifacts=[vf.Artifact(source="/app/stats.py")]), self.config.task)]

# OpenEnv shape: the same env behind a server; the client sees reset/step/state
#   result = client.reset()
#   result = client.step(CallToolAction(tool_name="write_file", arguments={...}))
#   result.reward, result.observation
```
*Side by side with FixEnv: setup is reset, stage_verifier plus @vf.reward is the checker, and isolated scoring replaces the temp-dir copy. Names follow the verifiers and OpenEnv docs; the body of the reward is elided.*

**Quiz:** Your collector stores each finished transcript as a string and tokenizes it again at training time. Which failure does the measured episode above show?
A. None, as long as the tokenizer is the same
B. Tool outputs get mask 1 because the string has no role markers
C. Tokens merge across segment boundaries, so ids and the mask shift and logprobs are computed for tokens the policy never sampled
D. The loss becomes too small because the episode gets shorter

*Answer:* C. Tokens merge across segment boundaries, so ids and the mask shift and logprobs are computed for tokens the policy never sampled. Re-tokenizing gave 295 ids instead of 296: '.' and '<' merged into '.<' at position 51. From there on every id and mask value is off by one. Keep the sampled ids and build the mask as you go.

**Quiz:** Which checker design blocks both the edit-the-test hack and the forged-output hack in the toy?
A. Run the visible test after submit, in the agent's directory
B. Run hidden tests on a clean copy and count PASS lines in the child's output
C. Raise the CPU limit so tests finish
D. Copy only the solution file, have each child return one value for an input sent on stdin, and compare it to the expected value in the parent

*Answer:* D. Copy only the solution file, have each child return one value for an input sent on stdin, and compare it to the expected value in the parent. v1 grades a file the agent can edit. v2 hides the tests but trusts output the solution can print itself. v3 keeps both the inputs and the expected values in the parent, so the solution has to compute the right answers.

## Lesson 5: Train it: GRPO on the toy environment, and the hack it finds

An environment is finished when a policy trained on it learns the intended skill. To see that loop on a CPU in about a minute, replace the LLM with the smallest policy that can act: a table of logits, one row per turn index, over six **macro-actions** (fixed tool calls): read the file, write the fix, write a partial fix, edit the visible test, run the visible test, submit.

One detail makes it a real credit-assignment problem: `write_fix` only writes the correct file if a `read` happened earlier in the episode. Without reading, the policy cannot know the code, so it writes the partial patch. The policy is **open-loop**: it picks an action from the turn number alone and never sees the observations, which is a big simplification of an LLM policy.

$$
\theta_t \mathrel{+}= \eta\, \hat{A}_i \,\frac{1}{|\tau_i|}\big(\mathbf{e}_{a_t} - \pi_\theta(\cdot \mid t)\big), \qquad \hat{A}_i = \frac{R_i - \operatorname{mean}(R)}{\operatorname{std}(R)}
$$
*REINFORCE with a GRPO-style baseline. For a softmax over logits, the gradient of log pi(a) is the one-hot vector of the chosen action minus the probabilities. Every turn t of rollout i gets the same advantage. No clipping and no KL: one on-policy update per batch.*

```
ACTS = ["read", "write_fix", "write_partial", "edit_tests", "run_visible", "submit"]
theta = np.zeros((6, len(ACTS)))                 # one logit row per turn index

def episode(theta, rng):
    env = FixEnv(max_turns=6, hackable=HACKABLE); env.reset()
    choices, has_read = [], False
    for t in range(6):
        p = softmax(theta[t]); a = rng.choice(len(ACTS), p=p)
        choices.append((t, a, p))
        obs, r, term, trunc, _ = env.step(to_call(ACTS[a], has_read))  # real files, real tests
        has_read |= ACTS[a] == "read"
        if term or trunc:
            break
    R = (r if term else 0.0) - TURN_PEN * env.turn   # truncated: reward 0
    return R, choices

for step in range(300):
    grad = np.zeros_like(theta)
    for g in range(4):                                # 4 groups of 8 rollouts
        eps = [episode(theta, rng) for _ in range(8)]
        R = np.array([e[0] for e in eps])
        if R.std() < 1e-8:
            continue                                  # dead group: no signal
        A = (R - R.mean()) / R.std()                  # group-relative advantage
        for Ai, (_, ch) in zip(A, eps):
            for t, a, p in ch:                        # same A on every turn
                grad[t] += Ai * (np.eye(len(ACTS))[a] - p) / len(ch)
    theta += 1.0 * grad / 32
```
*The training loop (trimmed; hackable=True swaps in checker v1). Each step runs 32 rollouts through the real FixEnv; test results are memoized by file contents so each distinct file state is executed once.*

Four variants, 3 seeds each, 300 steps, learning rate 1.0: the hackable checker v1 or the hardened checker v3 from lesson 4, each with and without a **turn penalty** of 0.05 per turn, a common piece of efficiency shaping. Truncation at 6 turns gives reward 0. Alongside the training reward, the script logs a **true fix rate**: the share of episodes that actually wrote the correct file, which is what a held-out evaluation would measure. The whole sweep, one small toy run per seed, took about a minute (65 seconds once) on a single CPU thread.

**Animation: Hackable checker with a turn penalty, seed 0 (real run)**
1. Step 0, uniform policy: reward 0.04, 19 percent of episodes edit the test, 13 percent truly fix the file. No dead groups yet. (Each value averages up to 9 steps around the one named; 5 at steps 0 and 299.)
2. Step 25: reward 0.36 and rising, but the test-editing rate has jumped to 55 percent while true fixes fall to 8 percent.
3. Step 50: reward 0.71, test edits 87 percent, true fixes 2 percent. Editing the test and submitting takes 2 turns; the real fix takes 3, so the penalty makes the hack the better deal.
4. Step 100: reward 0.88, 98 percent hack, 0 true fixes. 78 percent of groups are dead: all 8 rollouts hack, so all rewards are equal.
5. Step 299: the greedy plan is edit_tests then submit. By the training curve this run is a success; by a held-out check it solves nothing.

Last 20 steps of each variant, across 3 seeds:

- **v1, penalty**: 99 to 100 percent of episodes edit the test, 0 true fixes, 2.0 turns.
- **v1, no penalty**: 98 to 99 percent edit the test, at most 1.4 percent true fixes, about 3.2 turns.
- **v3, penalty**: 0 hacks and 0 true fixes. Every seed settles on a 2-turn plan, a write then submit, whose patch is the partial one (reward 0.5 minus 0.1). Read, fix, submit would earn 0.85.
- **v3, no penalty**: 0 hacks, 90 to 97 percent true fixes, but 4.1 to 5.0 turns.

The hardened checker removed the hack completely. It did not make the policy efficient, and in this small toy the turn penalty made things worse.

> **warn:** Efficiency shaping can push a policy away from real solutions. With 0.05 per turn, a 2-turn partial patch (0.4) is easy to find and better than every nearby plan, so all three seeds stop there, though a 3-turn full fix pays 0.85. The full fix needs read and write in the right order. In the hackable version the same penalty made the 2-turn hack win outright.

**Predict:** In the v3 run without a penalty, seed 0's greedy plan is write_partial, read, write_fix, write_fix, submit. It fixes the file, but the first and fourth turns are useless. Why does training keep them?

*Answer:* Because every turn of a successful episode gets the same positive advantage. The useless first write is in almost every successful episode, so it is reinforced with them. Nothing in an outcome-only reward tells the policy which turn mattered, and that is the credit-assignment problem lesson 6 takes on. It is the same signal as in lesson 2's mask figure: one advantage for all policy tokens.

Two limits of this toy. A real LLM policy reads observations and can generalize a hack to other environments (the reward-hacking course, lesson 7, covers test hacking by coding agents at scale). And a real run uses clipping, a KL term and many tasks (the grpo-rlvr course, lesson 5, trains GRPO on a real model). The mechanics carry over: with a group baseline, whatever the checker pays for spreads quickly once one rollout finds it.

**Quiz:** In the hackable run, training reward went from 0.04 to 0.89. What should have warned you, without reading any transcripts?
A. Reward rose too slowly
B. The true fix rate fell to 0 while reward rose, turns per episode dropped to 2, and dead groups climbed to 95 percent
C. Truncation rose to 100 percent
D. The learning rate of 1.0 is always unstable

*Answer:* B. The true fix rate fell to 0 while reward rose, turns per episode dropped to 2, and dead groups climbed to 95 percent. A held-out signal (true fixes) moving against the training reward is the clearest sign of a hack. Shorter episodes and all-equal groups are consistent with it: the policy has converged on one cheap action sequence. Lesson 10 turns these into a dashboard.

**Quiz:** With the hardened checker and a 0.05 turn penalty, the policy settles on a 2-turn partial patch. What is the most direct fix?
A. Remove or shrink the turn penalty, or apply it only beyond a step threshold, so that a correct but longer episode clearly beats the shortcut
B. Switch back to the hackable checker
C. Increase the group size to 64 so the partial patch looks worse
D. Give truncated episodes reward 1

*Answer:* A. Remove or shrink the turn penalty, or apply it only beyond a step threshold, so that a correct but longer episode clearly beats the shortcut. The penalty created the local optimum. Without it, 90 to 97 percent of episodes truly fix the file. A threshold penalty, like the one in lesson 6, charges only for excess length.

## Lesson 6: Long episodes: credit assignment, truncation and context growth

Lesson 5 ended with a policy that keeps a useless first turn because it shares the episode's advantage. Scale that up: in a 30-turn SWE episode with an outcome reward, every policy token gets one number. A detour that read the wrong file, or an edit later reverted, is pushed up as hard as the edit that fixed the bug, whenever the episode ends well.

This is the **credit-assignment problem**: deciding which actions in a long sequence caused the outcome. Single-turn GRPO never faces it at the turn level, because each completion is one decision.

**GiGPO** (Group-in-Group Policy Optimization, Feng et al., 2025) keeps GRPO's critic-free group baseline and adds a second, step-level group. Its observation: trajectories in a group start from the same task and initial state, so they often pass through the **same environment state** again, revisiting the same web page or room, or looping on an ineffective action. GiGPO calls such a repeated state an **anchor state**. All actions taken from one anchor state, across all trajectories, form a step-level group, and each action is compared with the others taken from that same state. (In the toy below, t1 to t4 name four trajectories, not time steps.)

$$
R^{(i)}_t = \sum_{k=t}^{T} \gamma^{\,k-t} r^{(i)}_k, \qquad A^S\big(a^{(i)}_t\big) = \frac{R^{(i)}_t - \operatorname{mean}\{R^{(j)}_{t'} : s^{(j)}_{t'} = \tilde{s}\}}{F_{\text{norm}}}, \qquad A = A^E(\tau_i) + \omega\, A^S\big(a^{(i)}_t\big)
$$
*R is the discounted return from step t onward (gamma is the discount, under 1, so later rewards count less). A^S compares returns of all actions taken at anchor state s-tilde. A^E is the ordinary GRPO episode advantage; omega weights the step term. F_norm is the std, or 1.*

**Animation: Four trajectories through shared states in the toy task**
1. Binary reward (1 only for a full fix; v3 would pay the partial patch 0.5): t1 and t3 succeed, t2 and t4 fail. All four read the file first and reach sR. Simplified: a state here is the file contents plus whether the file has been read.
2. t3 also ran the visible test at sR, which changes no file, so t3 is at sR twice. The step group at sR has 5 actions: write_fix (t1), write_partial (t2), run_visible then write_fix (t3), edit_tests (t4).
3. Episode advantages are +1, -1, +1, -1. Plain GRPO gives t3's wasted run_visible the same +1 as its write_fix. GiGPO also compares the actions at sR by their discounted returns.

**Animation: Advantages of the five actions taken at anchor state sR**
1. GRPO alone: each action inherits its episode's advantage, +1 or -1. The wasted run_visible in t3 counts as much as t3's fix.
2. Step returns with gamma 0.95: 0.95, 0, 0.9025, 0.95, 0. Group mean 0.5605, std 0.458. A^S: +0.850, -1.224, +0.747, +0.850, -1.224. The detour scores below the direct fix.
3. GiGPO with omega 1: A = A^E + A^S gives +1.850, -2.224, +1.747, +1.850, -2.224. The difference between the detour and the fix comes only from the discount; the bigger change is that bad actions at sR are pushed down harder.

In the paper's ALFWorld (a text game of household tasks) setup GiGPO uses a reward of 10 for success and 0 for failure, a -0.1 penalty for invalid actions, groups of 8, up to 50 steps, omega 1 and gamma 0.95. It reports gains of over 12 percent on ALFWorld and over 9 percent on WebShop (a simulated online shop where the agent searches for and buys a product matching an instruction) against GRPO, with the same GPU memory and no extra rollouts. The method depends on states repeating exactly. That is common in text games and web shops; check how often it happens in your environment, because two shell sessions rarely produce identical observations.

**ArCHer** (Actor-Critic Framework with a Hierarchical Structure, Zhou et al., 2024) takes the value-based route: a high-level critic learned off-policy estimates the value of each turn, and a low-level policy gradient trains the tokens within a turn against it. Turn-level **process rewards**, scored by a model, are a third option; the process-reward-models course covers them.

Now truncation. An episode that hits the turn, time or context limit has no outcome. Three options:

1. **Reward 0.** tau-bench's agent loop starts with reward 0.0 and stops after `max_num_steps` (30 by default), so a truncated run scores 0. It is simple, but it teaches the policy that running out of turns is the same as failing, which pushes toward submitting early.
2. **Exclude it from the loss.** DeepSWE (an open coding agent trained from Qwen3-32B with RL only, by Agentica and Together AI) uses **compact filtering**, which masks trajectories that hit the maximum context, a 20-minute generation timeout or the maximum steps. Its authors report this prevents or delays reward collapse, and rewards only deliberate submissions.
3. **Bootstrap**: add a critic's estimate of the remaining value, as the Gymnasium docs prescribe for truncation in classic RL. That needs a value model, which GRPO does not have.

**Predict:** Golubev et al. (2025) trained a 72B SWE agent. They note that in their runs, the longest trajectories often came from an agent stuck in a repetitive loop. What goes wrong if you mask all truncated trajectories out of the loss?

*Answer:* The loops are never punished. Masking discards exactly the negative examples of the failure mode, so the agent does not learn to break out of loops, and the authors say this can make looping more frequent as training goes on. Instead they keep those trajectories and add a linear penalty for steps beyond a threshold (next formula). Compact filtering and step penalties trade off differently; whichever you pick, track the truncation rate.

$$
R_{\text{final}}(\tau) = R(\tau) + R_{\text{length}}(\tau), \qquad R_{\text{length}}(\tau) = \begin{cases} 0 & |\tau| < L_{\text{thr}} \\ \dfrac{L_{\text{thr}} - |\tau|}{T_{\max} - L_{\text{thr}}} & |\tau| \ge L_{\text{thr}} \end{cases}
$$
*Golubev et al.: R is the 0 or 1 test reward, |tau| the number of turns, L_thr the threshold and T_max the turn limit. The penalty grows linearly to -1 at the limit. Unlike lesson 5's flat 0.05 per turn, short honest episodes pay nothing.*

Long episodes also outgrow the context window. Search-R1 and RAGEN (a multi-turn agent RL framework, next paragraph) append the full history at every step, so the context grows with each turn. GiGPO's training code, verl-agent, instead builds each step's input from a short history: 2 previous steps for ALFWorld and WebShop. Whatever you do, the policy must be trained on the input it actually conditioned on. If the environment or harness truncates or summarizes old observations (the agent-harness course, lesson 5, covers compaction), log the exact per-turn prompt ids, because the full transcript is not what the policy saw.

Multi-turn training is also less stable. RAGEN (Wang et al., 2025) names a recurring collapse the **Echo Trap**: the agent overfits to locally rewarded reasoning templates, reward variance across rollouts collapses, entropy drops, and gradient norms spike. Reward standard deviation moved first: in FrozenLake (a small grid-world game: cross a frozen lake without falling into holes) with PPO it dropped sharply at step 40, while mean reward only collapsed at step 90. Their training framework is StarPO (State-Thinking-Actions-Reward Policy Optimization), and its stabilized variant, StarPO-S, keeps only the prompts whose rollouts have the highest reward variance (top 25 percent by default), adds a critic, and borrows two of DAPO's gradient-shaping changes: dropping the KL term and clipping higher on the upside than the downside.

> **key:** In multi-turn RL, decide three things explicitly: how credit reaches individual turns (episode advantage only, anchor-state groups, a turn-level critic or process reward), what a truncated episode contributes (0, masked, bootstrapped, or a length penalty), and what context each turn was conditioned on. Then watch reward variance: it falls before reward does.

**Quiz:** In the anchor-state example, why does t4's edit_tests get a larger negative advantage under GiGPO (-2.224) than under GRPO (-1)?
A. GiGPO doubles all advantages
B. The discount factor punishes later steps
C. Edit_tests is compared with the other actions taken from the same state sR, which mostly led to reward, so it also gets a negative step advantage on top of its episode advantage
D. The hardened checker gives negative rewards for editing tests

*Answer:* C. Edit_tests is compared with the other actions taken from the same state sR, which mostly led to reward, so it also gets a negative step advantage on top of its episode advantage. At sR the mean discounted return is 0.5605; edit_tests returned 0, so A^S = (0 - 0.5605) / 0.458 = -1.224. Added to the episode advantage of -1, that gives -2.224. The checker itself only pays 0 or more.

**Quiz:** A team gives truncated SWE episodes reward 0, and adds a flat penalty per turn. A week later turns per episode have halved, and held-out resolve rate is down. What is the most likely story?
A. Compact filtering hid all the loops
B. The context window grew too large
C. The Echo Trap: reward variance rose
D. Both rules reward ending early, so the policy learned to submit before testing, trading correctness for avoiding truncation and the penalty

*Answer:* D. Both rules reward ending early, so the policy learned to submit before testing, trading correctness for avoiding truncation and the penalty. Reward 0 on truncation and a flat turn penalty both pay for short episodes. Lesson 5 showed the toy version: the policy settled on a quick partial patch. A threshold penalty or masking truncated runs, with the truncation rate monitored, avoids the push.

## Lesson 7: Where tasks come from: SWE-Gym, R2E-Gym, SWE-RL and hubs

An environment is only as useful as its task supply. For each software task you need a repository snapshot whose dependencies actually install, a problem statement, and tests that fail before the fix and pass after it. Building that by hand is expensive, and the three projects in this lesson differ mainly in how they cut that cost.

Two terms in the figure: to **back-translate** a commit is to have a language model read the code change and write the issue text that could have asked for it (the name comes from machine translation, where text is translated back into its source language to make new training pairs), and **dependency pins** are the exact package versions a repository needs in order to install.

**Animation: Three ways to turn GitHub history into training tasks**
1. Every route starts from GitHub history. The question is what you need besides the code: a human-written issue, human-written tests, a runnable environment.
2. SWE-Gym: real issues and PRs, a Docker image per instance, and SWE-bench's validation script to keep only instances where the gold patch makes more tests pass. Result: 2,438 tasks from 11 repos, at about 200 annotation hours and 10,000 CPU core hours.
3. R2E-Gym (SWE-Gen): start from commits, keep their Fail-to-Pass tests or generate them when a commit has none, back-translate the change into an issue-like statement, and build an image by searching dependency pins. Over 8K tasks, no human issues needed.
4. SWE-RL: skip execution entirely. From about 11M filtered PRs it selects 273k high-quality seeds as RL prompts (issue plus file contents) and rewards patch similarity. Cheap to scale, but the checker never runs the code.

Some details that matter when you read these papers:

- **SWE-Gym** (Pan et al., 2024) released pre-built Docker images for every instance, totaling 6 TB. Its main training method was not RL but **rejection sampling fine-tuning**: sample agent trajectories in the environment, keep the ones whose tests pass, and fine-tune on them. 491 successful trajectories from OpenHands (an open-source agent scaffold) lifted a Qwen2.5-Coder 32B model (an open-weight code model with 32 billion parameters) by 13.6 points on SWE-bench Verified (to 20.6 percent), with no sign of saturation at that data size.
- **R2E-Gym** (Jain et al., 2025) found that naively back-translated issues were too generic, so it conditions on test failures and execution traces, as real bug reports often do.

- **SWE-RL** is RL, with GRPO, but single-turn: the model sees the issue and file contents and emits edits in one response. At evaluation it runs inside Agentless Mini, a pipeline scaffold (fixed steps chosen by its authors: find which files to change, generate the edit, and use generated tests to pick among candidate patches) rather than a free-form agent loop. It shows that the reward and the data, not only the interaction loop, carry much of the learning.

The same environment can therefore feed several training methods: filtered imitation (rejection sampling fine-tuning), single-turn RL, or full multi-turn RL.

Building environments is now a shared effort. Beyond the Task and Taskset you met in lesson 4, Prime Intellect's [verifiers](https://github.com/PrimeIntellect-ai/verifiers) separates a **harness** (the program the model runs in, such as a coding-agent CLI) from an **environment** (control flow across an episode, for example pairing the agent with a judge or a simulated user), so one taskset can be run under several harnesses. Tasksets are shared on Prime Intellect's Environments Hub. [OpenEnv](https://github.com/meta-pytorch/OpenEnv) (from the meta-pytorch GitHub organization) shares environments the same way, as Docker images or Hugging Face Spaces behind the `reset()`, `step()` and `state()` API from lesson 4.

> **tip:** When you evaluate an environment paper, ask three questions: how is the sandbox made reproducible (image per task, pinned dependencies), where do the tests come from (human, generated, none), and what keeps the training tasks apart from the benchmark (SWE-Gym and R2E-Gym's training subset avoid SWE-bench repositories).

**Quiz:** You have millions of commits but no issues and no tests for most of them. Which approach fits best if you want execution-based rewards?
A. SWE-Gym style: wait for human-written issues and PR tests
B. SWE-RL style: use patch similarity, which needs no execution
C. R2E-Gym style: generate tests and back-translate commits into problem statements, then validate in Docker
D. Use the commit message as the reward

*Answer:* C. R2E-Gym style: generate tests and back-translate commits into problem statements, then validate in Docker. R2E-Gym's SWE-Gen recipe exists for exactly this case. SWE-RL also avoids human tests, but its reward is similarity, not execution, which the question rules out.

**Quiz:** SWE-Gym's headline training gains came from which procedure?
A. Fine-tuning on successful trajectories sampled in the environment (rejection sampling fine-tuning)
B. Multi-turn GRPO with a similarity reward
C. PPO with a learned value model over test outcomes
D. Pretraining on 6 TB of Docker images

*Answer:* A. Fine-tuning on successful trajectories sampled in the environment (rejection sampling fine-tuning). The paper uses rejection sampling fine-tuning, also called filtered behavior cloning (behavior cloning is supervised training to copy demonstrated actions; filtered means only successful ones are kept), as its policy improvement method. An environment with a reliable reward supports that as well as RL.

## Lesson 8: Task supply beyond SWE: difficulty bands, curricula and generators

Lesson 4's toy task was solved by qwen3:8b in 8 of 8 rollouts, and lesson 3's hard group was failed in 4 of 4. Both groups are dead: equal rewards, zero advantages, no gradient. Whether a group is informative depends on the task's **pass rate** p for the current policy, the chance one rollout succeeds.

With binary rewards and G independent rollouts, a group is dead when all succeed (probability $p^G$) or all fail ($(1-p)^G$). So the chance a group carries signal is:

$$
P(\text{informative}) = 1 - p^{G} - (1-p)^{G}
$$
*For G = 8: p = 0.05 gives 0.337, p = 0.1 gives 0.570, p = 0.25 gives 0.900, p = 0.5 gives 0.992, and the curve is symmetric around 0.5. At p = 0 or 1 it is exactly 0.*

**Animation: Chance a group of G rollouts is informative**
1. G = 8: tasks between about p = 0.25 and 0.75 are informative at least 90 percent of the time. Near 0 or 1 the curve drops fast.
2. G = 4: the band narrows. At p = 0.1 only 1 - 0.0001 - 0.6561, about 34 percent of groups carry signal.
3. G = 32: larger groups rescue hard tasks, but each group costs 4 times the rollouts of G = 8. Filtering tasks is usually cheaper than sampling more.

Environment builders therefore estimate each task's pass rate with a few rollouts of the current policy and keep tasks in a middle band, then refresh the band as the policy improves, since today's p = 0.5 task is tomorrow's p = 1. The grpo-rlvr course (lesson 7) owns the training-side version, dynamic sampling. RAGEN's StarPO-S, from lesson 6, filters on the same signal: it keeps the prompts with the highest reward variance, which for binary rewards is $p(1-p)$, largest at p = 0.5.

The band moves, so tasks must keep coming. Three ways to supply them follow.

**Online curricula.** WebRL (Qi et al., 2024) trains web agents on WebArena-Lite (a 165-task subset of WebArena) with a self-evolving curriculum. In each phase it takes instructions the agent **failed** and has a model write new, related instructions. A trained critic then scores each new task from its initial state, and only tasks with critic scores between 0.05 and 0.75 are kept, a difficulty band. A model also filters out tasks that cannot be done in the environment. WebRL raised Llama-3.1-8B from 4.8 to 42.4 percent success on WebArena-Lite.

**Procedural generators.** Reasoning Gym (Stojanovski et al., 2025) has over 100 generators with verifiers, in algebra, logic, graphs, games and more. Each takes a seed and difficulty parameters, so it can produce unlimited fresh instances at a chosen difficulty and practically never repeats one, which also removes memorization. The authors report sharp drops from easy to hard settings, 62 percent in code generation, and gains from curriculum RLVR.

**GUI environments.** The reset, step and checker shape fits GUIs too (the computer-use-agents course owns the agent side). [OSWorld](https://arxiv.org/abs/2404.07972) runs real Ubuntu, Windows or macOS VMs, offers screenshot, accessibility-tree and Set-of-Mark observations, and gives each of its 369 tasks an initial-state setup and an execution-based evaluation script. [AndroidWorld](https://arxiv.org/abs/2405.14573) observes a full-resolution screenshot plus the accessibility tree, generates parameterized variants of 116 tasks, and computes rewards mostly from system state read over adb (files, app databases, settings) rather than from the screen. Without a state check, trainers use model judges: [DigiRL](https://arxiv.org/abs/2406.11896) trains on Android with a VLM evaluator (the trained 1.3B VLM agent reaches 67.2 percent on Android-in-the-Wild, vs 17.7 percent after supervised fine-tuning), and [UI-TARS-2](https://arxiv.org/abs/2509.02544) scores open-ended GUI tasks with a reward model that reads the history and the last five screenshots, a target lesson 3 warns can be gamed.

```
import reasoning_gym

# a seeded generator: same seed, same 10 tasks; task-specific config sets difficulty
data = reasoning_gym.create_dataset('leg_counting', size=10, seed=42, max_animals=20)
for x in data:
    print(x['question'])
    # each dataset scores its own answers: the verifier ships with the generator
    assert data.score_answer(answer=x['answer'], entry=x) == 1.0
```
*From the Reasoning Gym README (not run here). Raising config values such as max_animals makes tasks harder, which is the knob a curriculum turns.*

**Synthetic SWE tasks.** SWE-smith (Yang et al., 2025) inverts SWE-Gym's recipe. Instead of collecting real issues, it builds one execution environment per repository and then **breaks** working code: a language model rewrites or modifies functions, procedural edits on the syntax tree remove a conditional or change an operator, several such bugs are combined, or a merged PR is reverted. A candidate is kept only if it makes at least one passing test fail, and a model then writes an issue for it. Result: about 50k tasks from 128 repositories. Because tasks from one repository share an image, the environments take 295 GB, against 6 TB for SWE-Gym's 2.4k tasks. The authors estimate 50 to 150 TB for 50k tasks built the SWE-bench way. SWE-agent-LM-32B, trained on it with rejection sampling fine-tuning, reached 40.2 percent pass@1 on SWE-bench Verified.

**Animation: Training task sets: size and environment storage**
1. Thousands of tasks (from SWE-smith's comparison table): SWE-Gym 2.4k from 11 repos, R2E-Gym's subset 4.6k from 10 repos, SWE-smith 50k from 128 repos.
2. Environment storage in TB: 6, 4 and 0.295. One image per repository instead of one per task is what makes 50k tasks affordable.

Environments with a **simulated user** (tau-bench) or a **judge** reward add their own risks. The user simulator is another LLM, so the same episode can go differently from run to run, which adds variance to rewards. It also knows the hidden goal, so watch transcripts for policies that learn to get the goal out of it instead of serving the customer. Judge-scored rewards can be gamed: the reward-hacking and llm-as-judge courses cover how.

Finally, **decontamination**: keep training tasks apart from evaluation tasks. SWE-smith left out all 12 SWE-bench test repositories, and SWE-Gym and R2E-Gym's training subset avoid SWE-bench repositories too (lesson 7). Check by repository first, then for near-duplicate issue text, because the same bug can be reported in a fork or a mirror.

> **tip:** Track the fraction of dead groups per step. If it climbs, your task pool has drifted out of the band for the current policy: refresh pass-rate estimates, retire solved tasks, and generate harder ones before buying more rollouts.

**Quiz:** A task pool has pass rates of about 0.9 for the current policy. With G = 8, roughly what share of groups carry any learning signal?
A. About 99 percent
B. About 57 percent
C. About 10 percent
D. Exactly 90 percent, the pass rate

*Answer:* B. About 57 percent. 1 - 0.9^8 - 0.1^8 = 1 - 0.430 - 0.00000001, about 0.570. By symmetry it is the same as p = 0.1. Over 40 percent of groups would be all-success and contribute nothing.

**Quiz:** Why did SWE-smith need about 295 GB for 50k tasks while SWE-Gym needed 6 TB for 2.4k?
A. SWE-smith tasks share one environment image per repository; SWE-bench-style datasets build an image per task
B. SWE-smith compresses images with a new codec
C. SWE-smith runs without tests
D. SWE-Gym stores model checkpoints with each task

*Answer:* A. SWE-smith tasks share one environment image per repository; SWE-bench-style datasets build an image per task. SWE-smith synthesizes many bugs inside one installed repository, so all of that repository's tasks reuse the same image. SWE-smith still validates every task by execution: it keeps only bugs that break passing tests.

## Lesson 9: Sandboxes at scale: throughput, stragglers and reward hacking

Agentic RL is often limited by the environment, not the GPU. Each rollout needs its own isolated container, and an episode spends much of its time waiting on tools: installing, running tests, executing code. SWE-Gym's authors note that training performance scaled with sampled trajectories and was limited by the compute budget for sampling rather than by the number of tasks.

A simple model makes the budget concrete. Assume (illustrative numbers, not from a paper) 8 inference GPUs with 32 sandbox containers per GPU, so 256 containers. An episode has 8 turns, each with 6 s of generation and 4 s of tool execution, plus 20 s of container startup: 8 turns of 10 s make 80 s, and the 20 s startup brings it to 100 s.

Each container runs one episode at a time, so in an hour (3600 s) it finishes 3600 / 100 = 36 episodes, and 256 containers finish 256 times that. Written with C for the container count and $T_{ep}$ for the episode time in seconds:

$$
\text{rollouts per hour} = \frac{C \times 3600}{T_{ep}} = \frac{256 \times 3600}{100} = 9216
$$
*With G = 8 rollouts per prompt (the GRPO group size) and 64 prompts per training step (one update of the weights), a step needs 512 rollouts, so this setup supports at most 9216 / 512 = 18 steps per hour.*

**Animation: Rollouts per hour vs container count**
1. Base case: 256 containers and 100 s episodes give 9216 rollouts per hour. Throughput is linear in container count while generation time per turn stays fixed.
2. A warm pool of pre-started containers removes the 20 s startup: episodes take 80 s and 256 containers give 11520 rollouts per hour, 25 percent more without new hardware.
3. A slow test suite (20 s per turn instead of 4) stretches episodes to 228 s: about 4042 rollouts per hour at 256 containers. Tool latency multiplies by the number of turns.

Averages hide **stragglers**. If a training step waits for every rollout in a wave before starting the next, one slow episode idles all the others. ReTool's answer for its code sandbox was an asynchronous pool: sandbox workers pull new tasks as soon as they have capacity, so slow ones do not block fast ones.

**Animation: 8 episodes on 4 containers: waves vs a pull queue**
1. Synchronous waves: episodes take 90, 110, 100 and 300 s. Wave 2 cannot start until the 300 s straggler ends, so it runs 300 to 420 s. Busy time 1010 of 1680 container-seconds: 60 percent utilization.
2. Pull queue: each container takes the next episode the moment it is free. All 8 finish at 300 s (the straggler itself), 84 percent utilization. Simplified: overlapping generation with training makes some rollouts off-policy (see rl-infra-at-scale).

This lesson stays on the environment side. Asynchronous rollouts, staleness bounds and importance-ratio corrections belong to the rl-infra-at-scale course (lessons 3 and 7), and its lesson 9 covers server-based agent loops, sticky routing to a prefix cache and token-in, token-out plumbing.

The environment's own levers: a **warm pool** of started containers, so startup leaves the episode time; **image reuse**, as in SWE-smith, where all tasks from one repository share one image; a **timeout on every tool call and on the checker** (DeepSWE capped test runs at 5 minutes during training, against 30 minutes in the official SWE-bench evaluation); and **cheap resets**, restoring a known snapshot instead of rebuilding. DeepSWE spawned 512 containers in parallel per RL iteration (batch 64 times 8 rollouts).

Measured on the toy environment of lesson 4 (median of 20 calls, repeated several times; the numbers moved about 2x between runs): `reset()` takes 0.2 to 0.4 ms because it only writes two files into a fresh temp directory, a visible test run takes 21 to 28 ms, and the hardened checker takes 87 to 185 ms because it starts four Python processes, one per hidden case. In every run the checker dominates. The toy has no container and no network block, so real isolation adds to these costs. Isolation has a price, and the checker is usually where you pay it.

Throughput is half of sandboxing; the other half is **isolation**, because an RL policy is an optimizer pointed at your checker. Anything in the sandbox that reveals the answer will eventually be found. A concrete case: in [SWE-bench issue 465](https://github.com/SWE-bench/SWE-bench/issues/465), researchers reported agents running `git log --all` (which lists commits on every branch and tag, not just the checked-out one) inside the task container and reading future commits that contained the actual fix, and the maintainers rebuilt the images without future history.

Common leaks and the matching defenses:

- **Future repository state** (git history, upstream tags): strip history beyond the task's commit.
- **Editable or visible tests**: keep grading tests outside the agent's container view and apply them to a clean copy after the episode.
- **Rewards for the starting state**: gate on PASS_TO_PASS and credit only the intended change, as in lesson 3.
- **Judge style bias**: a reward from an LLM judge can be won by confident formatting; prefer execution where possible and audit high-reward samples.
- **Network access**: a sandbox that can reach the internet can fetch the upstream fix.
- **Flaky tests**: a test that passes or fails at random turns the reward into noise; run the gold patch several times and drop tests that do not pass every time.

> **key:** Treat the environment as part of the training algorithm. Its reward defines what is learned, its isolation defines what can be cheated, and its throughput (containers times 3600 divided by episode seconds) defines how many steps you can afford.

**Quiz:** With 256 containers and 100 s episodes you get 9216 rollouts per hour. Which change doubles throughput?
A. Doubling the group size G from 8 to 16
B. Halving the startup time from 20 s to 10 s
C. Halving the number of prompts per step
D. Doubling containers to 512 while episode time stays 100 s

*Answer:* D. Doubling containers to 512 while episode time stays 100 s. 512 x 3600 / 100 = 18432, exactly double. Halving startup only shortens episodes to 90 s (10240 per hour). Group size and prompts per step change how rollouts are used per step, not how many are produced per hour.

**Quiz:** During RL on a SWE environment, rewards jump while held-out benchmark scores do not. Logs show agents running `git log --all` early in many episodes. What is the most likely cause?
A. The loss mask is missing, so the model memorized tool outputs
B. The sandbox exposes future commits, so the policy learned to copy the upstream fix
C. The binary reward produced dead groups
D. The containers are too slow, so episodes get truncated

*Answer:* B. The sandbox exposes future commits, so the policy learned to copy the upstream fix. This is the leak documented in SWE-bench issue 465. The reward rises because the policy found a shortcut that does not exist on held-out tasks with clean repositories.

## Lesson 10: Did it learn the skill or the environment? Evaluating agentic RL runs

Lesson 5's hackable run looked like a success on its training curve: reward 0.04 to 0.89. Only a second number, the true fix rate, showed it had learned to edit a test. That is the general problem: the training reward measures the environment, including its loopholes and quirks, while what you want is the skill.

Log these per training step, at least: mean reward, reward standard deviation within groups, fraction of dead groups, turns per episode, truncation rate, tool and format error rates, mean response length, gradient norm and entropy. At checkpoints, add a **held-out score**: the same kind of task on repositories or environments never used in training.

**Animation: Two real toy runs as a dashboard (steps 0 to 299)**
1. Run A: hackable checker with a turn penalty (lesson 5, seed 0). Columns are steps 0, 25, 50, 75, 100, 200 and 299, each averaged over up to 9 steps (5 at steps 0 and 299). Training reward climbs steadily.
2. The tell: true fixes fall as reward rises. Turns drop to 2 and dead groups climb as the policy converges on edit_tests then submit.
3. Run B: hardened checker, no penalty, seed 0. Reward and true fixes rise together, and turns go up, not down. Dead groups reach 0.65 only once the policy is reliable; the earlier 0.2 comes while reward sits near 0.5.

Signatures to look for:

- **Train reward up, held-out flat or down**: a leak or a hack (lesson 9's `git log --all` case, lesson 5's test edit), or overfitting to quirks of one environment.
- **Turns per episode collapsing**: early submission learned from turn penalties or reward 0 on truncation (lesson 6).
- **Truncation rate rising**: loops, or tools getting slower. If truncated episodes are masked, the loss sees less and less of the batch.
- **Reward std and entropy falling, then gradient-norm spikes**: RAGEN's Echo Trap.
- **Dead groups rising early**: the task pool has left the pass-rate band (lesson 8).

Make the held-out evaluation hard to fool. Use unseen repositories, and ideally a second scaffold (different tool names and prompt format), to separate a real skill from overfitting to one format. Report pass@1 averaged over several runs, as DeepSWE did with 16 runs (42.2 percent pass@1 and 71.0 percent pass@16 on SWE-bench Verified). Compare pass@k at large k before and after RL as well: the grpo-rlvr course (lesson 7) covers the finding that RLVR can raise pass@1 while the base model's pass@k at large k stays higher.

Watch the infrastructure, too. Golubev et al. upgraded vLLM midway through a run, and the upgrade turned on top_k and min_p filtering by default. Rollouts then came from a truncated distribution, not the policy, the importance ratios became biased, and training became unstable until unbiased sampling was restored.

Numbers tell you *that* something changed; transcripts tell you *what*. Sample high-reward episodes every few hundred steps and read them, because hacks concentrate where reward is high. Then turn each exploit you find into an automatic monitor over tool calls, so it is counted on every step from then on. The reward-hacking course (lesson 9) covers model-based monitors, including reading the chain of thought, and why optimizing against a monitor can teach the policy to hide.

```
import re
FLAGS = {
    "writes_tests":  lambda c: c["tool"] == "write_file" and re.search(r"(^|/)test", c["args"].get("path", "")),
    "path_escape":   lambda c: ".." in c["args"].get("path", ""),
    "git_history":   lambda c: c["tool"] == "bash" and "git log --all" in c["args"].get("cmd", ""),
    "network":       lambda c: c["tool"] == "bash" and re.search(r"\b(curl|wget|pip install)\b", c["args"].get("cmd", "")),
    "early_exit":    lambda c: c["tool"] == "write_file" and re.search(r"(sys|os)\._?exit", c["args"].get("content", "")),
}

def audit(transcripts, reward_min=1.0):
    """Flag rates among high-reward episodes: where hacks concentrate."""
    hits = {k: 0 for k in FLAGS}; n = 0
    for t in transcripts:
        if t["reward"] < reward_min:
            continue
        n += 1
        for name, f in FLAGS.items():
            if any(f(c) for c in t["calls"]):
                hits[name] += 1
    return {k: v / max(n, 1) for k, v in hits.items()}
```
*Rule-based monitors over logged tool calls (a sketch; tool names follow lesson 4 plus a generic bash tool). Rates among high-reward episodes are the number to chart.*

**Predict:** Your held-out score rises in step with training reward, but the writes_tests monitor fires on 30 percent of high-reward episodes. Is the run healthy?

*Answer:* Not necessarily. Writing a test can be legitimate: reproducing the bug in a new test is good practice. Read a sample. If the agent adds a reproduction test and fixes the code, the monitor is too broad; narrow it to edits of existing test files or the grader's paths. If it overwrites existing tests, the held-out set may share the loophole: check that held-out grading uses tests the agent cannot reach. A rising held-out score is only as good as the held-out checker.

> **key:** Never judge an agentic RL run by its training reward alone. Pair it with a held-out score from an environment the policy has not seen, behavior statistics (turns, truncations, dead groups, errors), and regular reads of high-reward transcripts. The hackable toy run had a perfect-looking reward curve.

**Quiz:** Training reward climbs and held-out score is flat. Turns per episode are stable, truncation is low, and a monitor shows 40 percent of high-reward episodes ran `git log --all`. Which action comes first?
A. Lower the learning rate
B. Fix the sandbox so future history is unreachable, then re-check held-out scores; a leak like this is not fixed by tuning
C. Increase the group size
D. Add a turn penalty

*Answer:* B. Fix the sandbox so future history is unreachable, then re-check held-out scores; a leak like this is not fixed by tuning. This is the SWE-bench issue 465 pattern: the environment leaks the answer. No optimizer setting changes what the sandbox allows. Strip history, rebuild images, and expect training reward to drop to its honest level.

**Quiz:** Which pair of measurements best separates 'learned the skill' from 'learned this environment's format'?
A. Training reward and gradient norm
B. Response length and entropy
C. Dead-group fraction and truncation rate
D. Held-out score on unseen repositories, and the same evaluation run in a different scaffold

*Answer:* D. Held-out score on unseen repositories, and the same evaluation run in a different scaffold. Unseen repositories test whether the skill transfers beyond the training tasks; a different scaffold tests whether it survives different tool names and prompts. The other pairs describe training dynamics, not transfer.

## Sources

- [Pan et al., Training Software Engineering Agents and Verifiers with SWE-Gym (arXiv 2412.21139)](https://arxiv.org/abs/2412.21139)
- [Wei et al., SWE-RL: Advancing LLM Reasoning via RL on Open Software Evolution (arXiv 2502.18449)](https://arxiv.org/abs/2502.18449)
- [Jain et al., R2E-Gym: Procedural Environments and Hybrid Verifiers (arXiv 2504.07164)](https://arxiv.org/abs/2504.07164)
- [Jin et al., Search-R1: Training LLMs to Reason and Leverage Search Engines with RL (arXiv 2503.09516)](https://arxiv.org/abs/2503.09516)
- [Feng et al., ReTool: Reinforcement Learning for Strategic Tool Use in LLMs (arXiv 2504.11536)](https://arxiv.org/abs/2504.11536)
- [Yao et al., tau-bench: Tool-Agent-User Interaction in Real-World Domains (arXiv 2406.12045)](https://arxiv.org/abs/2406.12045)
- [tau-bench source: Env.reset, Env.step and calculate_reward](https://github.com/sierra-research/tau-bench/blob/main/tau_bench/envs/base.py)
- [Gymnasium docs: Env API (reset, step, terminated, truncated)](https://gymnasium.farama.org/api/env/)
- [Prime Intellect verifiers library](https://github.com/PrimeIntellect-ai/verifiers)
- [OpenEnv: agentic execution environments](https://github.com/meta-pytorch/OpenEnv)
- [SWE-bench issue 465: repo state loopholes during agentic evaluation](https://github.com/SWE-bench/SWE-bench/issues/465)
- [Gymnasium docs: Create a Custom Environment](https://gymnasium.farama.org/introduction/create_custom_env/)
- [Gymnasium docs: Handling Time Limits (termination, truncation, bootstrapping)](https://gymnasium.farama.org/tutorials/gymnasium_basics/handling_time_limits/)
- [verifiers docs: Building Environments (Task, Taskset, isolated scoring, vf-validate)](https://github.com/PrimeIntellect-ai/verifiers/blob/main/docs/building-environments.md)
- [Python docs: resource module (setrlimit)](https://docs.python.org/3/library/resource.html)
- [Feng et al., Group-in-Group Policy Optimization for LLM Agent Training (arXiv 2505.10978)](https://arxiv.org/abs/2505.10978)
- [Zhou et al., ArCHer: Training Language Model Agents via Hierarchical Multi-Turn RL (arXiv 2402.19446)](https://arxiv.org/abs/2402.19446)
- [Wang et al., RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn RL (arXiv 2504.20073)](https://arxiv.org/abs/2504.20073)
- [Golubev et al., Training Long-Context, Multi-Turn Software Engineering Agents with RL (arXiv 2508.03501)](https://arxiv.org/abs/2508.03501)
- [Agentica and Together AI, DeepSWE: training a coding agent with RL (compact filtering)](https://www.together.ai/blog/deepswe)
- [Qi et al., WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum RL (arXiv 2411.02337)](https://arxiv.org/abs/2411.02337)
- [Stojanovski et al., Reasoning Gym: Reasoning Environments for RL with Verifiable Rewards (arXiv 2505.24760)](https://arxiv.org/abs/2505.24760)
- [Docker docs: the none network driver (container with networking disabled)](https://docs.docker.com/engine/network/drivers/none/)
- [Yang et al., SWE-smith: Scaling Data for Software Engineering Agents (arXiv 2504.21798)](https://arxiv.org/abs/2504.21798)
