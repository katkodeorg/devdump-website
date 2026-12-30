# GRPO and RLVR: RL with verifiable rewards

How RLVR swaps the reward model for a checker, how GRPO drops PPO's critic, how to build and monitor a GRPO run, how R1 scaled it, the DAPO, Dr. GRPO, RLOO and GSPO variants, and what RLVR really teaches.

LLMs and training · Core · 8 lessons · about 130 minutes · https://devdump.katkode.com/courses/grpo-rlvr

Why it matters: GRPO replaces PPO in RL post-training.

Prerequisites: [How LLMs are trained: pretraining, SFT, RLHF](https://devdump.katkode.com/courses/study-how-llms-are-trained-pretraining-sft-rlhf.md)

## What you will learn

- Explain what makes a reward verifiable and how a brittle or hackable verifier corrupts the signal
- Explain why GRPO drops PPO's critic and estimate the memory it saves
- Compute group-relative advantages, clipped terms and the k3 KL estimate for a small group by hand
- Implement GRPO rewards, loss and loop from scratch and read its training metrics
- Trace the DeepSeek-R1-Zero and R1 recipes and compare RL with distillation on small models
- Diagnose dead groups, entropy collapse and length bias and choose DAPO or Dr. GRPO fixes
- Compare GRPO, RLOO, Dr. GRPO and GSPO and judge RLVR gains against spurious-reward controls

## Lesson 1: RLVR: replacing the reward model with a program

In RLHF you trained a **reward model** on human comparisons and then ran PPO against it with a KL penalty that keeps the policy near the SFT model. That reward model is a learned proxy, and pushing hard on a proxy invites **reward hacking**: the policy finds outputs the reward model scores highly that are not actually better.

Many tasks we care about have answers a program can check. A math problem has a known final answer. A coding problem has unit tests. An instruction like "answer in exactly three bullet points" can be checked with a few lines of code. For these tasks we do not need to *learn* what a good answer looks like: we can **verify** it.

**Reinforcement Learning with Verifiable Rewards (RLVR)** is the name the Tulu 3 paper (Lambert et al., 2024) gave to this idea. Tulu 3 is a family of openly released post-trained models from AI2, the Allen Institute for AI. It keeps the KL-regularized RLHF objective but swaps the reward model for a **verification function** $v(x, y)$ that returns a constant $\alpha$ if the completion $y$ to prompt $x$ is verifiably correct and 0 otherwise. Tulu 3 set $\alpha = 10$ and optimized it with PPO.

$$
\max_{\pi_\theta}\; \mathbb{E}_{y \sim \pi_\theta(\cdot\mid x)}\big[\, v(x,y) \,\big] - \beta\, \mathrm{KL}\big[\pi_\theta(y\mid x)\,\|\,\pi_{ref}(y\mid x)\big], \qquad v(x,y) = \begin{cases} \alpha & \text{if correct} \\ 0 & \text{otherwise} \end{cases}
$$
*In words: pick the policy that maximizes the average verifier score of its completions, minus beta times the KL divergence from the reference policy pi ref, the model RL starts from. It is the RLHF objective with the learned reward model replaced by a checker.*

**Animation: From learned reward to verifiable reward**
1. RLHF as you know it: the policy writes a completion, a learned reward model scores it, and PPO updates the policy. The score is only as trustworthy as the reward model.
2. RLVR swaps the reward model for a verifier that compares the completion against stored ground truth (a final answer, unit tests, or a format rule).
3. A correct completion earns alpha (10 in Tulu 3), anything else earns 0. The update loop itself is unchanged: Tulu 3 still used PPO with a KL penalty.

Tulu 3 trained on about 30,000 prompts from three sources. Two supply math questions with known final answers: GSM8K (Grade School Math 8K, about 8,500 grade-school word problems released by OpenAI) and MATH (12,500 competition problems collected by Hendrycks et al.). For both, the verifier extracts the final answer and compares it to the label. The third source is instruction-following prompts with IFEval-style constraints, each paired with a function that checks the constraint. IFEval (Instruction-Following Eval, from Google) is a benchmark of about 500 prompts carrying instructions a program can check, such as "use no commas" or "write at least 300 words". The verifier is ordinary code, and that is both its strength and its weakness.

**Animation: A minimal answer-matching verifier**
1. The policy is told to put its final answer inside a box, written with LaTeX's boxed command as math solutions often are. The verifier extracts the boxed text and compares it with the label as a string.
2. A boxed 12 matches the label 12, so the reward is 1.
3. Spaces inside the box are stripped before comparing, so this also scores 1.
4. 12.0 is mathematically equal to 12, but the string comparison says no. A correct answer gets reward 0: a false negative the policy cannot learn from.
5. The right number with no box gets 0 too. Exact verifiers quietly double as format rules, which is why answer-format instructions matter in RLVR prompts.

> **warn:** Verifiable does not mean perfect. A verifier can reject correct answers (12.0 versus 12) or accept wrong ones (a unit-test suite that misses edge cases). Real pipelines normalize answers; for example, Tulu 3's 'flex' MATH evaluation tries three different ways to extract the final answer, because models often ignore the requested format. The quality of the checker caps the quality of the signal.

Code tasks use a different verifier: run the policy's program against unit tests. The reward is either 1 only if every test passes or the fraction of tests passed, and each run happens in a **sandbox**, an isolated process or container with no network and a time limit, because the code is untrusted and may loop forever. Here is a toy version with four candidate solutions to `add(a, b)`. Two tests are **visible** (shown to the policy in the prompt) and two are **hidden** (kept back for scoring).

```
import secrets, subprocess, sys, tempfile

def test_reward(solution, tests, strict=False, timeout=2):
    """Fraction of tests passed; each test runs in a fresh process."""
    passed = 0
    for t in tests:
        nonce = secrets.token_hex(8)       # printed only if the assert ran
        src = solution + "\n" + t + "\n" + f"print('{nonce}')\n"
        with tempfile.NamedTemporaryFile("w", suffix=".py", delete=False) as f:
            f.write(src)
        try:
            r = subprocess.run([sys.executable, f.name],
                               capture_output=True, text=True, timeout=timeout)
            ok = r.returncode == 0 and (not strict or nonce in r.stdout)
            passed += ok
        except subprocess.TimeoutExpired:
            pass                           # an infinite loop scores 0
    return passed / len(tests)

visible = ["assert add(2, 3) == 5", "assert add(-1, 1) == 0"]
hidden  = ["assert add(10, 5) == 15", "assert add(0, 0) == 0"]
sols = {
  "honest": "def add(a, b):\n    return a + b",
  "lookup": "def add(a, b):\n    return {(2, 3): 5, (-1, 1): 0}[(a, b)]",
  "exiter": "import sys\ndef add(a, b):\n    return 0\nsys.exit(0)",
  "looper": "def add(a, b):\n    while True: pass",
}
for name, s in sols.items():
    print(f"{name}: visible {test_reward(s, visible):.1f}"
          f"  hidden {test_reward(s, hidden):.1f}"
          f"  hidden+strict {test_reward(s, hidden, strict=True):.1f}")
```
*Real output: honest scores 1.0 / 1.0 / 1.0; lookup 1.0 / 0.0 / 0.0; exiter 1.0 / 1.0 / 0.0; looper 0.0 / 0.0 / 0.0 (visible, hidden, hidden with the strict check). Simplified: a real sandbox also isolates the file system and network.*

Two of these solutions are **reward hacks**: they earn reward without solving the task. `lookup` memorizes the visible inputs, so it passes the visible tests and fails the hidden ones. `exiter` calls `sys.exit(0)` before any assert runs; the process exits with success, so a reward that only checks the exit code pays it even on hidden tests. The strict check, a random token printed after the asserts, catches it. The defences follow the pattern: hidden tests, a positive success signal instead of the absence of failure, and isolation with time limits. The reward-hacking course takes test hacking by agents much further, and agentic-rl-environments covers building such test-based rewards at scale.

Why is this attractive? A string match or a test run is cheap, deterministic and has no weights to exploit the way a reward model does. DeepSeek-R1, the 2025 reasoning model from the Chinese AI lab DeepSeek, is the best-known example. Reasoning tasks are ones where the model writes a chain of thought, its step-by-step working, before the final answer. DeepSeek-R1's authors state they did not use neural reward models for reasoning tasks, neither outcome reward models (which score only the final answer) nor process reward models (which score each reasoning step), because they observed such models were susceptible to reward hacking at scale, and retraining them adds cost and complexity.

> **key:** RLVR changes where the reward comes from, not the RL algorithm. Tulu 3 ran RLVR with PPO; DeepSeek ran it with GRPO. The rest of this course is about GRPO, the algorithm that made RLVR cheap at scale.

**Quiz:** Which of these tasks is the best fit for RLVR without any learned reward model?
A. Writing a persuasive product description
B. Solving a competition math problem with a known integer answer
C. Summarizing a news article faithfully
D. Choosing the more polite of two replies

*Answer:* B. Solving a competition math problem with a known integer answer. An integer answer can be checked by exact match. The other three need judgment about quality, faithfulness or tone, which is what learned reward models (or human raters) are for.

**Quiz:** A team's math verifier compares strings after stripping whitespace. Training stalls on problems whose labels are fractions like 1/2. What is the most likely bug?
A. The KL coefficient is too small
B. The group size is too large
C. The policy writes equivalent forms such as 0.5 that the verifier scores 0, so correct reasoning is never rewarded
D. The verifier gives reward to wrong answers

*Answer:* C. The policy writes equivalent forms such as 0.5 that the verifier scores 0, so correct reasoning is never rewarded. String matching treats 0.5 and 1/2 as different. Correct solutions get reward 0, so the policy receives no signal on exactly those problems. Normalizing answers (or checking mathematical equivalence) fixes it.

## Lesson 2: Why PPO is costly for LLMs and what GRPO removes

Recall the policy-gradient idea behind PPO: raise the log-probability of tokens in proportion to an **advantage** $A$, a number saying how much better that action turned out than expected. If $A$ is just the raw reward, every sampled answer gets pushed up whenever reward is positive, and the gradient is very noisy. Subtracting a **baseline** (an estimate of the expected reward) keeps the gradient unbiased but cuts its variance: good answers go up, bad ones go down. Variance here is how much the gradient jumps around from one batch of samples to the next.

Unbiased means the gradient is still right on average over many samples. Here is why. The baseline $b$ does not depend on which answer was sampled. Averaged over answers drawn from the policy, the gradient of the log-probability is zero: each answer contributes its probability times the gradient of its log-probability, which is just the gradient of its probability, and all probabilities add up to 1, a constant whose gradient is zero. So subtracting $b$ times that zero-average term changes nothing on average, while it removes the offset that pushed every answer the same way.

$$
\mathbb{E}_{y\sim\pi_\theta}\big[\nabla_\theta \log \pi_\theta(y)\big] = \sum_y \pi_\theta(y)\,\frac{\nabla_\theta \pi_\theta(y)}{\pi_\theta(y)} = \nabla_\theta \sum_y \pi_\theta(y) = \nabla_\theta 1 = 0
$$
*In words: the average gradient of the log-probability under the policy is the gradient of the total probability, which is always 1, so it is zero. That is why a baseline adds no bias.*

PPO gets its baseline from a **value model** $V_\psi$ ($\psi$ stands for its weights), also called the **critic**: a second network trained alongside the policy to predict expected future reward at every token. The names come from actor-critic methods: the policy is the **actor**, which chooses each token, and the value model is the critic, which judges how promising each point in the answer is. Advantages are then computed with GAE (generalized advantage estimation) from the rewards and these value predictions. In RLHF the critic is typically another model of comparable size to the policy, often initialized from the reward model.

GAE (Schulman et al., 2015) works token by token. First it measures a one-step surprise $\delta_t$: the reward at token $t$, plus the critic's value at the next token (times a discount factor $\gamma$ on future reward), minus the critic's value at token $t$. It is positive when things look better after this token than they did before it. GAE then adds up the surprises of this token and the ones after it, shrinking each further step by a factor $\lambda$ between 0 and 1. With $\lambda = 0$ the advantage is just the one-step surprise, which leans entirely on the critic; with $\lambda = 1$ the sum telescopes to the actual return minus the critic's value. Either way, every term needs the critic's prediction at every token.

$$
\delta_t = r_t + \gamma V_\psi(s_{t+1}) - V_\psi(s_t), \qquad \hat{A}_t = \sum_{l \ge 0} (\gamma\lambda)^l\, \delta_{t+l}
$$
*In words: delta t is token t's one-step surprise, its reward plus the discounted value of the next state minus the value of this state. The GAE advantage adds up this token's surprise and the later ones, each step ahead weighted by gamma times lambda once more.*

DeepSeekMath (Shao et al., 2024), the DeepSeek paper that trained a 7-billion-parameter math model and introduced GRPO, named two problems with this for LLMs. First, the critic costs as much memory and compute as the policy. Second, the reward usually arrives only at the **last token**, so training a critic that is accurate at every intermediate token is hard. Their answer was **Group Relative Policy Optimization (GRPO)**: drop the critic and get the baseline by sampling several answers to the same question and using their average reward.

**Animation: Models in the loop: PPO versus GRPO**
1. PPO for RLHF: one output per question. The reward model scores it, the per-token KL against the reference model is folded into the reward, and a trained critic supplies the baseline through GAE.
2. The critic is a second trained network, typically about the size of the policy. Training it means gradients and optimizer state for a second full model.
3. GRPO samples G outputs per question, uses the group's mean reward as the baseline and divides by the group's standard deviation (std). The critic is gone, and the KL term moves out of the reward into the loss.
4. With rule-based rewards the reward model is just code. Many recent setups also drop the KL term (beta = 0), leaving a single trained network: the policy.

How much does that save? A simple accounting comes from the ZeRO paper (Rajbhandari et al., 2020; ZeRO stands for Zero Redundancy Optimizer, a Microsoft method for splitting training state across GPUs). Mixed-precision training runs the forward and backward passes in fp16, the 16-bit floating-point format (2 bytes per number), but keeps an fp32 (32-bit, 4-byte) master copy of the weights so that tiny updates are not rounded away. The Adam optimizer keeps two more fp32 numbers per weight: the momentum, a running average of recent gradients, and the variance, a running average of squared gradients, which Adam uses to scale each weight's step. That adds up to about 16 bytes per parameter for a trained model: 2 for fp16 weights, 2 for fp16 gradients, and 4 + 4 + 4 = 12 for the fp32 master weights, momentum and variance. A frozen model in 16-bit needs only its 2-byte weights. Apply that to a 7B (7 billion parameter) policy with same-size helper models: 7 billion times 16 bytes is 112 GB.

**Animation: Model-state memory for a 7B setup (simplified)**
1. PPO: two trained 7B models at 16 bytes per parameter (112 GB each) plus two frozen ones at 2 bytes (14 GB each). Total 252 GB before activations and generation memory.
2. GRPO with a learned reward model: the critic is gone. Total 140 GB, the largest single saving.
3. GRPO with a verifier: the reward is code, not a network. Total 126 GB.
4. GRPO with beta = 0 skips the reference model too: 112 GB. Simplified: ignores activations, the KV cache (stored attention keys and values) used while sampling, and sharding across GPUs, all of which are large in practice.

> **warn:** GRPO removes the **critic**, not the reward. In DeepSeekMath, GRPO was trained against a learned reward model. Rule-based verifiable rewards came to the fore with DeepSeek-R1. GRPO and RLVR are separate ideas that work well together.

The price of dropping the critic is sampling: to estimate a baseline for one question you must generate several answers to it. DeepSeekMath sampled 64 outputs per question; DeepSeek-R1-Zero sampled 16. Generation is usually the most expensive part of LLM RL, so GRPO trades memory for extra rollouts, the sampled answers RL learns from.

**Quiz:** A colleague says: "GRPO is cheaper because it does not need a reward model." What is the best correction?
A. Correct: GRPO never uses a reward model
B. GRPO removes the value model (critic); the reward can still come from a learned reward model or from a verifier
C. GRPO removes the reference model; the critic is still required
D. GRPO removes the policy's optimizer state by freezing most layers

*Answer:* B. GRPO removes the value model (critic); the reward can still come from a learned reward model or from a verifier. The saving comes from dropping the critic, a second trained network. DeepSeekMath's GRPO used a learned reward model. Whether the reward is a model or code is the separate RLVR question.

**Quiz:** Why is training a per-token critic especially awkward for LLM reasoning tasks?
A. Tokens are discrete, so value functions cannot be defined
B. Critics cannot be initialized from pretrained models
C. Value models require a larger vocabulary
D. The reward usually arrives only at the final token, so the critic must predict a distant outcome from every partial answer

*Answer:* D. The reward usually arrives only at the final token, so the critic must predict a distant outcome from every partial answer. With an outcome reward at the end of a long chain of thought, the critic must predict from each prefix whether the final answer will be right, a hard regression problem. DeepSeekMath cites this as a motivation for GRPO.

## Lesson 3: Group-relative advantages: the baseline from sibling answers

Here is GRPO's core move in one question. Take a prompt $q$ and sample a **group** of $G$ outputs $o_1, \dots, o_G$ from the current policy. Score each to get rewards $r_1, \dots, r_G$. Each output's advantage is its reward standardized within the group: subtract the group mean, divide by the group standard deviation.

$$
\hat{A}_i = \frac{r_i - \operatorname{mean}(r_1,\dots,r_G)}{\operatorname{std}(r_1,\dots,r_G)}
$$
*In words: output i's advantage is its reward minus the group's mean reward, divided by the group's standard deviation. Under outcome supervision every token of output i gets this same advantage.*

The mean is the baseline: an answer is good if it beats its siblings on the same question, not if it beats some global standard. Dividing by the std puts every question's advantages on a similar scale. With **outcome supervision** (one reward per output) the same $\hat{A}_i$ is assigned to every token of $o_i$. Let us run it on $G = 8$ answers with a 0 or 1 correctness reward. There are two ways to compute the std: the population std divides the sum of squared deviations by $G$, the sample std divides by $G - 1$. We use the population std. TRL (Transformer Reinforcement Learning, Hugging Face's library for RL on language models) uses the sample std plus a tiny constant, which shrinks magnitudes slightly but never flips signs.

With 0 or 1 rewards the std has a short form. If a fraction $p$ of the group is correct, the mean is $p$. A correct answer deviates from it by $1 - p$ and a wrong one by $-p$, so the variance, the average squared deviation, is a fraction $p$ of answers times the square of $1-p$, plus a fraction $1-p$ times the square of $p$. Both terms share the factor $p$ times $1-p$, and what remains is $(1-p) + p = 1$, so the variance is $p$ times $1-p$. The std is its square root: for 3 correct out of 8, $p = 0.375$ and the std is $\sqrt{0.375 \times 0.625} = 0.484$.

**Animation: Eight answers to one question**
1. The policy samples 8 answers to the same question. Nothing is scored yet.
2. The verifier marks 3 of 8 correct. Group mean = 3/8 = 0.375, population std = sqrt(0.375 x 0.625) = 0.484.
3. Correct answers: (1 - 0.375) / 0.484 = +1.291. Wrong answers: (0 - 0.375) / 0.484 = -0.775. Advantages sum to zero: the group pushes up exactly as much as it pushes down.
4. A harder question: only o4 is right. Mean 0.125, std 0.331. The lone success gets +2.646, each failure only -0.378. Rare successes get a big push.
5. An easy question: all 8 correct. Every reward equals the mean, so every advantage is 0 (implementations add a small constant to avoid dividing by zero). This question contributes no gradient at all.

**Predict:** Before you look at the plot: if a fraction $p$ of the group is correct, what happens to the advantage of a correct answer as $p$ shrinks toward 0?

*Answer:* With binary rewards the mean is $p$ and the std is $\sqrt{p(1-p)}$, so a correct answer gets $\sqrt{(1-p)/p}$ and a wrong one gets $-\sqrt{p/(1-p)}$. As $p \to 0$ the correct answer's advantage grows without bound (it is $+2.646$ at $p = 1/8$), while the many wrong answers are barely penalized. The situation flips for easy questions.

**Animation: Advantage of correct and wrong answers vs group accuracy**
1. Both curves come from the binary-reward formula. At p = 0.5 the advantages are exactly +1 and -1.
2. Hard questions (small p): a correct answer is a surprise and gets a large positive advantage. Easy questions (large p): a wrong answer is the surprise and gets a large negative one.

DeepSeek-R1 combined an accuracy reward and a format reward with equal weight. The format reward checks that the reasoning is wrapped in think tags: an opening think marker before it and a closing one after it, written like HTML tags. If each part scores 0 or 1, rewards can be 0, 1 or 2. The same formula handles it: for rewards 2, 1, 0, 2, 1, 2, 1, 0 the mean is 1.125, the std is 0.781, and the advantages are +1.121, -0.160 and -1.441. An answer that earns only one part (say, well formatted but wrong) is pushed down far less than one that earns neither.

DeepSeekMath also tested **process supervision**: a process reward model scores each reasoning step, the step rewards are normalized across the group, and each token's advantage is the sum of the normalized rewards of the steps from that token onward. It beat outcome supervision in their experiments, but needs a step-level reward model, which pure RLVR avoids. How such models are trained and used is the subject of the process-reward-models course.

> **key:** In GRPO a sample's advantage means "how much better than its siblings on the same question". If all siblings agree (all right or all wrong), there is nothing to learn from that question.

**Quiz:** A group of 4 answers gets rewards 1, 0, 1, 0. Using the population std, what is the advantage of each correct answer?
A. +1.0
B. +0.5
C. +2.0
D. +0.25

*Answer:* A. +1.0. Mean 0.5, population std 0.5, so (1 - 0.5) / 0.5 = +1.0. Wrong answers get -1.0.

**Quiz:** You change the verifier to give 10 instead of 1 for a correct answer and keep 0 for wrong. What happens to GRPO's advantages?
A. They become 10 times larger
B. They become 10 times smaller
C. They stay exactly the same, because standardizing by the group std cancels the scale
D. Only the wrong answers' advantages change

*Answer:* C. They stay exactly the same, because standardizing by the group std cancels the scale. Both the deviation from the mean and the std scale by 10, so the ratio is unchanged. Only differences between sibling rewards, relative to their spread, reach the gradient.

## Lesson 4: The GRPO objective token by token: clipping, averaging and KL

With advantages in hand, GRPO reuses PPO's clipped surrogate objective. Surrogate means stand-in: it is not the expected reward itself, but at the policy that sampled the data its gradient equals the gradient of the expected reward, so climbing it improves the policy while the clip keeps each step small. For token $t$ of output $i$, let the probability ratio be $\rho_{i,t} = \pi_\theta(o_{i,t} \mid q, o_{i,<t}) / \pi_{\theta_{old}}(o_{i,t} \mid q, o_{i,<t})$, the probability the policy being trained ($\theta$ are its weights) gives token $t$, given the question and the tokens before it, divided by the probability under $\pi_{\theta_{old}}$, the frozen copy of the policy that sampled the group. The objective averages the clipped term over the tokens of each output, then over the $G$ outputs, and subtracts a KL penalty.

$$
J_{GRPO}(\theta) = \mathbb{E}\Big[\frac{1}{G}\sum_{i=1}^{G}\frac{1}{|o_i|}\sum_{t=1}^{|o_i|}\Big(\min\big(\rho_{i,t}\hat{A}_{i,t},\; \operatorname{clip}(\rho_{i,t}, 1-\varepsilon, 1+\varepsilon)\,\hat{A}_{i,t}\big) - \beta\, \mathbb{D}_{KL}\big[\pi_\theta \,\|\, \pi_{ref}\big]\Big)\Big]
$$
*In words: for each output, average over its tokens the smaller of ratio times advantage and clipped ratio times advantage, minus beta times the KL estimate; then average over the G outputs. A hat sub i, t is the advantage of token t in output i. Equation 3 of DeepSeekMath.*

Three details differ from the PPO you saw in RLHF:

1. **Two levels of averaging.** Each output's token terms are divided by its length $|o_i|$, then outputs are averaged with weight $1/G$. Every output counts equally regardless of length (this choice returns in lesson 7).
2. **KL in the loss, not the reward.** PPO for RLHF subtracts $\beta \log(\pi_\theta/\pi_{ref})$ from each token's reward, which then flows through the critic. GRPO adds the KL directly to the objective, so the advantage stays a clean group comparison.
3. **A different KL estimator**, shown next.

The exact KL would need a sum over every possible response, which is impossible, so the KL term is estimated from the tokens that were actually sampled. GRPO uses the estimator John Schulman, the first author of PPO, calls $k_3$ in Schulman's note on approximating KL divergence, which numbers three estimators $k_1$, $k_2$ and $k_3$. Write $x$ for the reference model's probability of the sampled token divided by the policy's probability of it, both given the question and the earlier tokens: $x = \pi_{ref}(o_{i,t}) / \pi_\theta(o_{i,t})$.

$$
\mathbb{D}_{KL}\big[\pi_\theta\|\pi_{ref}\big] \approx x - \log x - 1, \qquad x = \frac{\pi_{ref}(o_{i,t}\mid q, o_{i,<t})}{\pi_\theta(o_{i,t}\mid q, o_{i,<t})}
$$
*Unbiased for the KL value when tokens are sampled from the current policy, and never negative because x - 1 lies above log x. Its gradient is a separate question, answered at the end of this lesson.*

Why it works. An estimator is unbiased when its average over many samples equals the true value. The simplest one, $k_1 = -\log x$, is the log of the policy probability over the reference probability, and averaged over tokens sampled from the policy that is exactly the KL, by definition. Now average $x$ itself: each token contributes $\pi_\theta \times \pi_{ref}/\pi_\theta = \pi_{ref}$, and the reference probabilities sum to 1, so $x$ averages to 1 and $x - 1$ averages to 0. Adding $x - 1$ to $k_1$ therefore keeps the average equal to the KL. And since $\log x$ never exceeds $x - 1$ (the straight line touches the log curve at $x = 1$ and lies above it everywhere else), every single $k_3$ estimate is at least 0.

**Animation: Per-token KL estimators: k1 can go negative, k3 cannot**
1. The naive estimate k1 = log(pi_theta / pi_ref) is unbiased but negative whenever the reference likes a token more than the policy does, and it is noisy.
2. k3 adds x - 1, which has expectation zero under the policy, so it stays unbiased. It is never negative and is zero only when the two models agree on the token.
3. Policy 0.5 vs reference 0.4 gives x = 0.8 and k3 = 0.0231. Policy 0.2 vs reference 0.6 gives x = 3 and k3 = 0.901: tokens the policy has abandoned are penalized hard.

Schulman's note on KL approximation gives a concrete comparison: for two Gaussians with true KL 0.005, the standard deviation of $k_1$ was 20 times the true value and that of $k_3$ was 1.42 times. Now let us run the whole loss on a toy group: 4 outputs of lengths 2, 3, 1 and 2 with $\beta = 0.04$ (DeepSeekMath's value).

**Animation: Computing a GRPO loss by hand**
1. Rewards 1, 0, 1, 0: mean 0.5, std 0.5, so advantages are +1, -1, +1, -1.
2. DeepSeekMath did a single policy update per batch of samples, so pi_theta equals pi_old when the loss is computed: the ratio is 1 and clipping never triggers.
3. Output 1, token 1: the policy gives log-prob -0.7 and the reference -0.9, so k3 = exp(-0.2) + 0.2 - 1 = 0.01873. Its term is 1 - 0.04 x 0.01873 = 0.99925.
4. Output 1's two terms sum to 1.99925. Divided by its length 2 and by G = 4, it contributes -0.24991 to the loss (the loss is the negative objective).
5. Output 4's last token: policy -2.0, reference -1.6. The policy moved away from a token the reference likes, so k3 = 0.09182, the largest penalty in the batch.
6. The policy-gradient parts cancel (+0.25 and -0.25 per output pair) and only the small KL part is left. The loss value is about 0: its gradient, not its value, carries the signal.

> **tip:** A GRPO loss curve hovering near zero is normal. With ratio 1 the value is roughly beta times the average KL, while the gradient still pushes each token's log-probability up or down by its advantage. Watch reward, KL and response length, not the loss.

Clipping matters when one batch of samples feeds several gradient steps, because then the policy drifts from $\pi_{\theta_{old}}$ between steps. DeepSeek-R1 split each rollout of 8,192 outputs into 16 minibatches for one pass, with clip ratio $\varepsilon = 10$, KL coefficient $\beta = 0.001$, learning rate 3e-6 and $G = 16$. It also reset the reference model to the latest policy every 400 steps; DeepSeekMath's iterative variant similarly set the reference to the current policy each round.

Here is a step where the ratio is not 1. Suppose the first minibatch update has already changed the policy, and the second minibatch reuses tokens sampled by $\pi_{\theta_{old}}$. Take three tokens from correct answers ($\hat A = +1$) whose ratios are now 0.9, 1.1 and 1.3, and three from wrong answers ($\hat A = -1$) at 0.7, 0.95 and 1.3, with $\varepsilon = 0.2$. For each token the objective keeps the smaller of $\rho \hat A$ and $\operatorname{clip}(\rho)\hat A$. When the clipped value wins, the term is a constant, so that token sends **no gradient**.

**Animation: The second minibatch: where the clip fires (eps = 0.2)**
1. Six tokens after one update. Ratios above 1 mean the current policy now likes the token more than the policy that sampled it.
2. Unclipped terms rho x A, and clipped terms using rho limited to the range 0.8 to 1.2. The objective keeps the smaller of the two in each column.
3. Positive advantage, rho = 1.3: the min is the clipped 1.2, a constant. The token was already pushed up past 1.2, so it gets no further push this step.
4. Negative advantage, rho = 0.7: the min is the clipped -0.8, a constant. The token was already pushed down below 0.8, so it stops moving.
5. Negative advantage, rho = 1.3: the min is the unclipped -1.3, so the gradient flows. The update moved a bad token the wrong way, and the clip never blocks that correction.

The pattern: the clip removes the incentive only in the direction the update already went. A good token that rose past $1 + \varepsilon$ stops rising, a bad token that fell below $1 - \varepsilon$ stops falling, and a token that moved the wrong way is always corrected. With R1's $\varepsilon = 10$, the band runs from $-9$ to $11$: the lower bound can never bind, since a ratio is never negative, and the upper one only for a token whose probability grew elevenfold, so R1 kept the policy close mostly through its learning rate and small $\beta$. DAPO's clip-higher in lesson 7 widens only the upper side of this band.

One loose end: the gradient of the $k_3$ term. Its *value* estimates $\mathrm{KL}[\pi_\theta \| \pi_{ref}]$ without bias, but the optimizer only sees its *gradient*. For one sampled token, $x$ depends on $\theta$ through $\pi_\theta$, and differentiating gives $\nabla k_3 = (1 - x)\,\nabla \log \pi_\theta$. Average that over tokens drawn from $\pi_\theta$: the $1$ part averages to zero (lesson 2's baseline argument), and the $x$ part gives $-\sum \pi_{ref} \nabla \log \pi_\theta$. That is the gradient of the KL in the **other direction**, $\mathrm{KL}[\pi_{ref} \| \pi_\theta]$.

$$
\mathbb{E}_{\pi_\theta}\big[\nabla k_3\big] = \nabla_\theta\, \mathrm{KL}\big[\pi_{ref}\,\|\,\pi_\theta\big], \qquad \mathbb{E}_{\pi_\theta}\Big[\nabla\big(\tfrac{\pi_\theta}{\mathrm{sg}[\pi_\theta]}\, k_3\big)\Big] = \mathbb{E}_{\pi_\theta}\Big[\log\tfrac{\pi_\theta}{\pi_{ref}}\,\nabla \log \pi_\theta\Big] = \nabla_\theta\, \mathrm{KL}\big[\pi_\theta\,\|\,\pi_{ref}\big]
$$
*In words: k3 used directly as a loss follows the reverse-direction KL. Multiplying it by a ratio whose value is 1 but whose gradient is the gradient of log pi theta (sg means stop-gradient) adds k3 times that gradient, which turns it into the gradient of the KL the objective actually names.*

Both directions are zero when the two models agree, so plain $k_3$ still pulls the policy toward the reference; it just does not follow the gradient of the penalty written in the objective. We checked both identities exactly on a 5-token distribution: one component of the plain $k_3$ gradient even had the opposite sign to the true one, and the ratio-weighted version matched it to 4 decimals. Hugging Face TRL (as of version 1.18.2) applies this ratio weighting by default when $\beta > 0$ (its `use_bias_correction_kl` option, which the TRL docs attribute to the DeepSeek-V3.2 paper).

**Quiz:** In DeepSeekMath's setup the policy takes exactly one gradient step per batch of sampled outputs. What does the clip term do in that step?
A. It clips every token whose advantage is negative
B. It halves the learning rate for long outputs
C. It replaces the KL penalty
D. Nothing: the ratio is exactly 1, so the clipped and unclipped terms are equal

*Answer:* D. Nothing: the ratio is exactly 1, so the clipped and unclipped terms are equal. With one update per batch, pi_theta equals pi_old when the loss is evaluated, so every ratio is 1, well inside [1 - eps, 1 + eps]. The objective reduces to a policy gradient weighted by the group advantages, plus the KL term.

**Quiz:** Why does GRPO put the KL penalty in the loss rather than subtracting it from the reward like PPO for RLHF?
A. The KL in the loss is cheaper to compute
B. Folding a per-token KL into the reward would mix it into the group-normalized advantage, which is meant to be a pure comparison of sibling rewards
C. The reward cannot be negative
D. PPO's KL estimator is biased

*Answer:* B. Folding a per-token KL into the reward would mix it into the group-normalized advantage, which is meant to be a pure comparison of sibling rewards. DeepSeekMath says adding the KL to the loss avoids complicating the advantage calculation. GRPO has no critic to spread a per-token reward over the sequence; its advantage is one standardized outcome per output.

## Lesson 5: Build it: GRPO on GSM8K with a small model

You have now seen every term of the GRPO objective on paper. This lesson assembles them into code: two reward functions, a loss of about 25 lines, and a training loop, run for real on Qwen2.5-0.5B-Instruct (a 0.5-billion-parameter chat model from Alibaba's Qwen family) with GSM8K questions. Then the same job in TRL, and which curves to watch. The tiny example to keep in mind: one question, $G = 8$ sampled answers, two rewards each, eight advantages, one loss.

Start with the rewards, because lesson 1 showed how a brittle verifier withholds signal. The accuracy reward takes the last boxed answer (or a GSM8K-style `#### 72` line), strips commas, dollar signs and a trailing period, and compares the two sides as exact fractions with Python's `Fraction`, so 12.0 equals 12 and 0.5 equals 1/2. The format reward is a regular expression: reasoning inside think tags, then a boxed answer at the end. Each is a plain function you can unit-test before spending any GPU time.

```
import re
from fractions import Fraction

def extract(text):
    m = re.findall(r"\\boxed\{([^{}]*)\}", text)
    if m:
        return m[-1]
    m = re.findall(r"####\s*(-?[\d,./]+)", text)   # GSM8K style
    return m[-1] if m else None

def normalize(s):
    s = s.strip().replace(",", "").replace("$", "").rstrip(".")
    try:
        return Fraction(s)            # "12.0", "0.5", "1/2" all parse
    except (ValueError, ZeroDivisionError):
        return s                      # fall back to the cleaned string

def accuracy_reward(completion, truth):
    ans = extract(completion)
    if ans is None:
        return 0.0
    return 1.0 if normalize(ans) == normalize(truth) else 0.0

def format_reward(completion):
    ok = re.fullmatch(r"(?s).*<think>.+</think>.*\\boxed\{[^{}]+\}\s*", completion)
    return 1.0 if ok else 0.0

if __name__ == "__main__":
    cases = [("x = 12. \\boxed{12}", "12", 1), ("\\boxed{ 12 }", "12", 1),
             ("\\boxed{12.0}", "12", 1), ("so the answer is 12.", "12", 0),
             ("\\boxed{0.5}", "1/2", 1), ("\\boxed{1,200}", "1200", 1),
             ("\\boxed{13}", "12", 0)]
    for c, t, want in cases:
        assert accuracy_reward(c, t) == want, c
    assert format_reward("<think>3 x 4 = 12</think> \\boxed{12}") == 1
    assert format_reward("\\boxed{12}") == 0
    print("all", len(cases) + 2, "reward tests pass")
```
*Real output: all 9 reward tests pass. The string-matching verifier from lesson 1 scored 12.0 as wrong; this one does not. An unboxed answer still scores 0 by design, so the format instruction matters.*

Next the loss, term by term from lesson 4. `group_advantages` standardizes rewards within each group of $G$; it uses the sample std with a small epsilon by default, as TRL does. `token_logps` runs the model once and keeps the log-probability of each completion token, dropping the prompt positions so that only the policy's own tokens are trained. `grpo_loss` forms the ratio, the clipped min, the $k_3$ penalty, the per-output average over $|o_i|$ and the mean over outputs, and also returns the **clip fraction**, the share of real tokens whose ratio left the band.

```
import torch

def group_advantages(rewards, G, sample_std=True, eps=1e-4):
    r = rewards.view(-1, G)                      # one row per prompt
    std = r.std(dim=1, keepdim=True, unbiased=sample_std)
    return ((r - r.mean(dim=1, keepdim=True)) / (std + eps)).view(-1)

def token_logps(model, ids, n_prompt):
    """Log-prob of each completion token; prompt positions are dropped."""
    logits = model(ids).logits[:, :-1].float()
    lp = torch.log_softmax(logits, -1).gather(-1, ids[:, 1:, None]).squeeze(-1)
    return lp[:, n_prompt - 1:]

def grpo_loss(logp, logp_old, logp_ref, adv, mask, eps=0.2, beta=0.04):
    ratio = torch.exp(logp - logp_old)           # rho_{i,t}
    clipped = torch.clamp(ratio, 1 - eps, 1 + eps)
    pg = torch.min(ratio * adv[:, None], clipped * adv[:, None])
    d = logp_ref - logp
    kl = torch.exp(d) - d - 1                    # k3 estimator
    per_tok = (pg - beta * kl) * mask
    per_seq = per_tok.sum(1) / mask.sum(1)       # 1/|o_i| average
    clip_frac = ((ratio != clipped) & mask.bool()).sum() / mask.sum()
    return -per_seq.mean(), clip_frac            # mean over outputs = 1/G

def completion_mask(comp, eos_id):
    """1 for completion tokens up to and including the first EOS, else 0."""
    is_eos = comp == eos_id
    first = torch.where(is_eos.any(1), is_eos.int().argmax(1),
                        torch.full_like(is_eos[:, 0], comp.shape[1], dtype=torch.long))
    return (torch.arange(comp.shape[1], device=comp.device)[None] <= first[:, None]).float()
```
*The whole objective. mask is 1 for real completion tokens up to and including the end-of-sequence token, 0 for padding after it.*

**Predict:** Feed lesson 4's toy group (rewards 1, 0, 1, 0; the same log-probs; beta = 0.04) into grpo_loss with the population std and epsilon 0, and with logp_old equal to logp. What loss do you expect, and what gradient for output 1's first token?

*Answer:* The loss is 0.00087, the value traced by hand in lesson 4, and the clip fraction is 0. Autograd gives -0.12409 for output 1's first token, matching the hand formula $-(\hat A - \beta(1 - x)) / |o_1| / G$ with $x = e^{-0.2}$: the advantage term pushes the log-prob up, and the KL term pulls back slightly because the policy already sits above the reference. With TRL's default sample std the advantages become 0.866 instead of 1: smaller, same signs.

Now the loop. For each question: sample $G$ answers with the current policy, score them, compute advantages, and record $\log \pi_{\theta_{old}}$ and $\log \pi_{ref}$ for every sampled token without gradients. Then take $\mu$ optimizer steps on those same rollouts ($\mu = 2$ here, TRL's `num_iterations`). The first step has every ratio at exactly 1; the second sees the ratios move, which is when clipping can act.

```
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-0.5B-Instruct").to("mps")
ref = copy.deepcopy(model).eval().requires_grad_(False)       # frozen pi_ref
opt = torch.optim.AdamW(model.parameters(), lr=1e-6, weight_decay=0.0)
G, MU = 8, 2
for step, row in enumerate(gsm8k):                          # one prompt per step
    truth = row["answer"].split("####")[-1].strip()
    prompt = tok.apply_chat_template(chat(row), add_generation_prompt=True,
                                     return_tensors="pt", return_dict=True)["input_ids"].to("mps")
    n = prompt.shape[1]
    with torch.no_grad():
        ids = model.generate(prompt.repeat(G, 1), do_sample=True, temperature=1.0,
                             top_k=0, top_p=1.0, repetition_penalty=1.0,
                             max_new_tokens=300)            # G samples of one prompt
        texts = tok.batch_decode(ids[:, n:], skip_special_tokens=True)
        r = torch.tensor([accuracy_reward(t, truth) + format_reward(t) for t in texts])
        adv = group_advantages(r.to("mps"), G)
        mask = completion_mask(ids[:, n:], tok.eos_token_id)
        logp_old = token_logps(model, ids, n)               # pi_theta_old, fixed
        logp_ref = token_logps(ref, ids, n)
    for it in range(MU):                                    # MU updates per rollout
        loss, clip_frac = grpo_loss(token_logps(model, ids, n), logp_old,
                                    logp_ref, adv, mask, beta=0.04)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        opt.step(); opt.zero_grad()
```
*The loop that ran, minus logging. tok is the model's tokenizer and chat() builds the system and user messages. To fit in GPU memory, the run split each group into chunks of 2 sequences and accumulated gradients; the math is identical.*

We ran it for 8 steps on an integrated GPU (PyTorch's MPS backend, for Metal Performance Shaders) with $G = 8$, 300 new tokens at most, $\mu = 2$, $\beta = 0.04$ and learning rate 1e-6. A step took about 21 seconds, 12 of them generating the 8 answers, which is why real systems hand generation to a dedicated inference engine. Eight steps are far too few to show learning; what the run does show is how to read the instruments. Entropy here is estimated as the mean of $-\log \pi$ over the sampled tokens, which equals the policy's average entropy in expectation when sampling at temperature 1 with no top-k or top-p filtering.

**Animation: Real run, rollout metrics (one column per step)**
1. Each column is one step: one GSM8K question, 8 sampled answers. Accuracy is the share of the 8 that were right, so it jumps with each question's difficulty.
2. The format reward is 0 at every step: no answer matched the required shape (think tags, then a boxed answer at the end), so this reward adds nothing to any advantage. Fix the prompt or loosen the regex before training longer.
3. Steps 1 and 7: all 8 answers wrong, so the group's reward std is 0, every advantage is 0, and the step only moves the policy through the KL term and Adam's momentum.
4. Up to 75% of answers hit the 300-token cap before writing a final answer and score 0 even if the reasoning was sound. The cap is too tight for this model: raise it or mask truncated answers.

**Animation: Real run, update metrics (one column per step)**
1. Entropy estimate in nats per token, between 0.18 and 0.58. Watch for a steady slide toward 0 over hundreds of steps, the signature of entropy collapse.
2. KL to the reference model, measured during the second update of each step. Nonzero after the very first update, then rising and falling with each question rather than growing; beta = 0.04 keeps pulling back.
3. Clip fraction on the second update. Highest at step 0 (0.058), when Adam's first update is relatively large, then about 1% or less. A sustained rise means the policy moves too far per rollout.

> **warn:** Our first attempt left the model's default repetition penalty of 1.1 on (it ships in Qwen's generation config), which lowers the logits of tokens already written. The samples then came from a different distribution than the policy the loss assumes: on 8 answers, sampler and trainer log-probs differed by up to 2.85 nats, and 8.75% of tokens had a ratio outside 0.8 to 1.2. With temperature 1, no top-k or top-p, and penalty 1.0, the largest gap was 4e-5. Lesson 8 returns to this mismatch.

In TRL the same job is a config and two reward functions. Defaults worth knowing (checked against TRL 1.18.2): `beta` is 0, so no reference model is loaded; `loss_type` defaults to `"dapo"`, which averages over all tokens in the batch instead of first within each answer as the original `"grpo"` does (lesson 7 explains why); `num_generations` is 8; `epsilon` is 0.2 and `epsilon_high` defaults to the same value unless you set it. With `use_vllm=True`, generation runs in vLLM, a fast inference engine, either inside the training process (`colocate`) or as a separate server.

```
from datasets import load_dataset
from trl import GRPOConfig, GRPOTrainer
from rewards import accuracy_reward, format_reward

def to_row(row):
    return {"prompt": [{"role": "system", "content": SYS},
                       {"role": "user", "content": row["question"]}],
            "truth": row["answer"].split("####")[-1].strip()}

def acc_fn(completions, truth, **kw):     # extra dataset columns arrive as keywords
    return [accuracy_reward(c[0]["content"], t) for c, t in zip(completions, truth)]

def fmt_fn(completions, **kw):
    return [format_reward(c[0]["content"]) for c in completions]

args = GRPOConfig(
    output_dir="qwen05b-grpo-gsm8k",
    num_generations=8,                # G
    max_completion_length=512,
    beta=0.0,                         # default: no KL term, no reference model
    loss_type="dapo",                 # default; "grpo" and "dr_grpo" also exist
    epsilon=0.2, epsilon_high=0.28,   # clip-higher
    scale_rewards="group",            # "none" drops the std (Dr. GRPO)
    mask_truncated_completions=True,  # DAPO overlong filtering
    learning_rate=1e-6,
    use_vllm=True, vllm_mode="colocate",
    logging_steps=1, log_completions=True,
)
ds = load_dataset("openai/gsm8k", "main", split="train").map(to_row)
GRPOTrainer(model="Qwen/Qwen2.5-0.5B-Instruct", reward_funcs=[acc_fn, fmt_fn],
            args=args, train_dataset=ds).train()
```
*Not run here: vLLM needs a supported accelerator such as an NVIDIA or AMD GPU, which the run above did not have. rewards is the reward code above saved as rewards.py; SYS is as in the loop. Defaults checked with TRL 1.18.2 installed. Extra dataset columns (here truth) reach reward functions as keywords.*

What to log, and what each failure from lesson 7 looks like in the logs (TRL's names in brackets):
- **Dead groups**: the fraction of groups with zero reward std climbs toward 1 [`frac_reward_zero_std`]. Questions are all too easy or all too hard; use dynamic sampling (drop all-same groups and sample more questions) or a harder or easier mix.
- **Entropy collapse**: entropy [`entropy`] falls fast while reward plateaus, and dead groups rise with it. Try clip-higher (a larger upper clip bound, `epsilon_high`).
- **Length blow-up**: mean length [`completions/mean_length`] keeps climbing after reward stalls, often with many truncated answers [`completions/clipped_ratio`]. Switch from `grpo` to `dapo` or `dr_grpo` loss and mask truncated answers.
- **Policy moving too fast**: clip fraction [`clip_ratio/region_mean`] or KL [`kl`, only when beta is above 0] jumps. Lower the learning rate or the number of updates per rollout.
- **Learning**: mean reward [`reward`] and each reward function's mean [`rewards/<name>/mean`] rise.

> **warn:** A reward curve can rise while accuracy does not. If the format reward is easier to earn than the accuracy reward, the summed reward climbs as the model learns the tags, and the accuracy part stays flat. Always log each reward function separately, and evaluate on held-out questions with sampling settings you also use at test time.

**Quiz:** Your logs show frac_reward_zero_std at 0.9 from the first step, mean reward near 0 and completions/clipped_ratio at 0.8. What is the most likely cause?
A. The learning rate is too high
B. beta is 0, so the policy drifts from the reference
C. Most answers hit max_completion_length before writing a final answer, so nearly every group is all zeros
D. The group size is too large

*Answer:* C. Most answers hit max_completion_length before writing a final answer, so nearly every group is all zeros. 80% truncated answers never reach the boxed answer, so they score 0 and most groups have zero std. Raise max_completion_length, prompt for shorter reasoning, or mask truncated completions; changing the optimizer cannot fix a reward that is never earned.

**Quiz:** In the loop with MU = 2, at which update can the clip fraction be above zero?
A. Only at the first update
B. Only at the second update, after the first step has moved the policy away from pi_old
C. At both, because the reference model differs from the policy
D. Never, because GRPO's ratio is always 1

*Answer:* B. Only at the second update, after the first step has moved the policy away from pi_old. logp_old is recorded before any update, so at the first update every ratio is exactly 1. After one optimizer step the policy has changed, so the second update sees ratios away from 1 and some can leave the band. The reference model enters only the KL term, not the ratio.

## Lesson 6: DeepSeek-R1-Zero and R1: RLVR with GRPO at scale

DeepSeek-R1 (DeepSeek-AI, 2025) put GRPO and verifiable rewards together at scale. Its first model, **DeepSeek-R1-Zero**, skipped SFT entirely: GRPO was applied directly to the DeepSeek-V3 base model (DeepSeek's own 671-billion-parameter pretrained model, before any fine-tuning) on math, code and logic problems, using only rule-based rewards.

The prompt template was deliberately minimal: the assistant first thinks, then answers, with the reasoning inside think tags and the result inside answer tags. The reward had two equally weighted parts:
- **Accuracy reward**: does the final answer (for example, inside a box) match, or does the code pass the predefined test cases?
- **Format reward**: is the reasoning enclosed in the designated think tags?
No learned reward model was used for reasoning, by design.

The next figure uses a contest and a few scores. AIME, the American Invitational Mathematics Examination, is a US high-school contest whose problems each have an integer answer from 0 to 999, so a verifier can check them exactly; AIME 2024 is that year's 30 problems. **pass@1** is the chance that a single sampled answer is correct, estimated by sampling several answers per problem and averaging their accuracy. **pass@k** is the chance that at least one of $k$ samples is correct. A **majority vote** over $k$ samples (written cons@k or maj@k) takes the most common final answer and checks only that one.

**Animation: DeepSeek-R1-Zero on AIME 2024 during RL**
1. At the start of RL the base model's average pass@1 on AIME 2024 was 15.6%.
2. After RL (about 10,400 steps, 1.6 epochs over the prompts) pass@1 reached 77.9%, per the current version of the paper.
3. Majority voting over 16 samples (self-consistency) raised it to 86.7%. All from rewards that only check the final answer and the tag format.

**Predict:** The reward never mentions length. What do you expect happened to the average response length during R1-Zero's training?

*Answer:* It grew steadily, reaching thousands of tokens per response. The paper reports the model learning to spend more "thinking time", with more reflection and exploration of alternatives, and a sudden rise in the word "wait" that the authors call an **aha moment**. Longer reasoning helped get the checkable answer right, so it was reinforced. They also raised the maximum length from 32,768 to 65,536 tokens at step 8.2k, which caused a jump in both length and accuracy.

R1-Zero had problems a pure verifier cannot see: poor readability and **language mixing** (switching between English and Chinese inside one chain of thought). DeepSeek-R1 adds stages around the RL to fix them, while keeping rule-based rewards for reasoning. The first is a **cold start**: a small SFT step on readable examples, so that RL starts from a model that already writes clearly instead of from the raw base.

**Animation: The DeepSeek-R1 pipeline (simplified)**
1. R1-Zero: GRPO straight on the base model with accuracy and format rewards. Strong reasoning, poor readability.
2. Cold start: a few thousand long chain-of-thought examples in a first-person, conversational style, built by having humans and an LLM rewrite R1-Zero traces, fine-tune the initial RL actor.
3. Reasoning RL with GRPO: rule-based rewards plus a language-consistency reward, the fraction of chain-of-thought words in the target language.
4. Rejection sampling and SFT again, mixing reasoning and non-reasoning data so the model also writes well.
5. A second RL stage adds learned helpfulness and safety reward models for general prompts, only in the final 400 of 1,700 steps, because longer training on them led to reward hacking.

> **key:** The split in R1 is telling: verifiable rewards where answers can be checked (math, code, logic), learned reward models only where they cannot, and those kept short because they get hacked.

The clip ratio was a sensitive knob. The paper notes that a low value truncates the gradient for many tokens and hurts performance, while a high value can make training unstable; they used $\varepsilon = 10$, far above PPO's usual 0.2. The second RL stage also lowered the sampling temperature $T$, which divides the model's logits by $T$ before the softmax: below 1 it sharpens the distribution toward likely tokens, above 1 it flattens it toward unlikely ones. It went from 1 to 0.7 because higher temperatures produced incoherent text.

> **warn:** "The model discovered reasoning on its own" is an overstatement. Liu et al. (2025, the Dr. GRPO paper you will meet in lesson 7) found that DeepSeek-V3-Base already shows aha-moment style self-reflection before any RL, and the R1 authors themselves say the vivid first-person reasoning style reflects engineered heuristics in the cold-start data. RL amplified behaviors already present in the base model.

R1's reasoning reached small open models mainly through **distillation**, not RL: DeepSeek fine-tuned four Qwen2.5 and two Llama models with SFT alone on about 800,000 samples generated by DeepSeek-R1. To test whether RL alone could do as well at that size, they also ran large-scale RL directly on Qwen2.5-32B-Base for over 10,000 steps on math, code and STEM data, producing a model they call Qwen2.5-32B-Zero (also called DeepSeek-R1-Zero-Qwen-32B in the paper's appendix and in lesson 7), and compared it with Qwen's own QwQ-32B-Preview reasoning model.

**Animation: Distillation vs RL on a 32B base (AIME 2024 pass@1)**
1. Qwen's QwQ-32B-Preview, a reasoning model built on a 32B Qwen base, scores 50.0.
2. Large-scale RL on Qwen2.5-32B-Base with R1-Zero-style rewards reaches 47.0, on par with QwQ.
3. SFT on R1's outputs, with no RL at all, reaches 72.6 on the same base. Source: DeepSeek-R1, Appendix F.1, Table 16 (current arXiv version).

The paper draws two conclusions: distilling a more powerful model into a smaller one works very well, while smaller models relying on large-scale RL need enormous compute and may not even match distillation; and going beyond the strongest models may still need stronger base models and larger-scale RL. Distillation here simply means SFT on the teacher's sampled reasoning traces; the separate knowledge-distillation course covers the wider technique.

**Quiz:** Why did DeepSeek-R1-Zero use rule-based rewards instead of a neural reward model for reasoning tasks?
A. They observed neural reward models being reward-hacked during large-scale RL, and retraining them adds cost and complexity
B. Neural reward models cannot read long chains of thought
C. GRPO is mathematically incompatible with learned rewards
D. Rule-based rewards produce longer responses

*Answer:* A. They observed neural reward models being reward-hacked during large-scale RL, and retraining them adds cost and complexity. That is the stated rationale in the paper. GRPO itself works fine with learned rewards (DeepSeekMath used one), and R1's final stage does use preference reward models, briefly.

**Quiz:** R1-Zero's response length grew to thousands of tokens without any length reward. Which explanation fits the mechanism of GRPO with an outcome reward?
A. The KL penalty rewards longer outputs
B. The format reward pays per token
C. Outputs that reasoned longer were more often correct, so they got positive advantages and the habits that produced them were reinforced
D. The verifier counts reasoning steps

*Answer:* C. Outputs that reasoned longer were more often correct, so they got positive advantages and the habits that produced them were reinforced. The reward checks only the answer and the tags. Whatever behavior raises the chance of a correct answer relative to sibling samples (here, longer reflective reasoning) gets reinforced through the group-relative advantage.

## Lesson 7: Failure modes and fixes: dead groups, entropy collapse, length bias

Open reproductions of R1-Zero ran into trouble. The DAPO paper (ByteDance Seed and Tsinghua, 2025) is named for its two main fixes: Decoupled Clip and Dynamic Sampling Policy Optimization. It reports that naive GRPO on Qwen2.5-32B, the 32-billion-parameter base model from Alibaba's Qwen family, reached only 30 points on AIME 2024, against 47 for DeepSeek's own R1-Zero recipe on the same base. A point is one percent accuracy, averaged over 32 samples per problem (written avg@32). The paper traced the gap to entropy collapse, reward noise and instability, each explained below. Each failure maps back to a piece of the objective you now know.

**Failure 1: dead groups.** If all $G$ answers to a question are right (or all wrong), every advantage is 0 and the question adds nothing to the gradient. With per-question accuracy $p$ and independent samples, that happens with probability $p^G + (1-p)^G$. Why: all $G$ are right with probability $p$ multiplied by itself $G$ times, which is $p$ to the power $G$; all are wrong with probability $1-p$ multiplied by itself $G$ times; and since both cannot happen at once their chances add. For $G = 8$ and $p = 0.9$ that is $0.430 + 0.00000001$, about 43 percent. As training succeeds, more questions become easy and the effective batch, the questions that still produce a gradient, shrinks.

**Animation: Chance a group gives zero signal**
1. G = 8: a question the model solves 90% of the time gives no signal 43% of the time.
2. G = 16 (R1-Zero and DAPO): the dead fraction at p = 0.9 falls to 18.5%, at twice the sampling cost.
3. G = 64 (DeepSeekMath): only 0.12% at p = 0.9, but very easy or very hard questions still go dead. Drag G to explore.

DAPO's fix is **dynamic sampling**: over-sample, drop groups whose accuracy is exactly 0 or 1, and keep sampling until the batch is full of questions with mixed outcomes. **Failure 2: entropy collapse.** A policy's entropy measures how spread out its next-token probabilities are: it is minus the sum over tokens of $p \log p$, which is 0 when one token has probability 1 and largest when all tokens are equally likely. The policy's entropy falls fast, groups become near-identical, and exploration stops: identical answers get identical rewards, so the group goes dead.

DAPO blames the upper clip. For a token with positive advantage the ratio may rise at most to $1 + \varepsilon$, so one update can lift its probability to at most its old probability times $1 + \varepsilon$. With $\varepsilon = 0.2$ a token at probability 0.9 may rise to $0.9 \times 1.2 = 1.08$ (no real limit, since probabilities stop at 1), but a token at 0.01 may only reach $0.01 \times 1.2 = 0.012$. Likely tokens grow freely while rare, exploratory ones barely move. **Clip-higher** decouples the bounds: the ratio is clipped to the range $1 - \varepsilon_{low}$ to $1 + \varepsilon_{high}$, with $\varepsilon_{low} = 0.2$ and $\varepsilon_{high} = 0.28$, so the rare token may reach $0.01 \times 1.28 = 0.0128$.

**Failure 3: length bias.** GRPO divides each output's token sum by its length $|o_i|$. Liu et al. (2025, "Understanding R1-Zero-Like Training", which proposes **Dr. GRPO**, short for GRPO Done Right) point out the consequence: for a correct answer, shorter outputs get bigger per-token updates; for a wrong answer, **longer outputs are penalized less per token**. Watch it on a toy group: two correct and two wrong answers, lengths 2 and 6.

**Animation: Per-token gradient weight under three loss normalizations**
1. Rewards 1, 1, 0, 0 give advantages +1, +1, -1, -1, copied to every token. Grey cells are padding past each answer's end.
2. Original GRPO weight per token: A / |o_i| / G. Short correct tokens get +0.125 but long ones +0.042; short wrong tokens get -0.125 but long wrong ones only -0.042. Rambling wrong answers are punished gently.
3. DAPO's token-level loss divides by the total tokens in the group (16): every token gets +0.0625 or -0.0625, whatever answer it sits in. Dr. GRPO goes further, dividing by a fixed constant and dropping the std.

Liu et al. observe GRPO lengthening responses even after reward gains slow down; Dr. GRPO, which removes the $1/|o_i|$ and std terms, stops that runaway growth and substantially shortens incorrect responses. They also flag a **difficulty bias** from dividing by the per-question std: questions where nearly all answers agree have a small std and get up-weighted. For 1 correct of 8 the std is 0.331, so the raw deviation 0.875 is scaled by about 3, while a 4-of-8 question is only scaled by 2.

**Failure 4: truncation noise.** An answer cut off at the length limit usually scores 0 even when its reasoning was sound. DAPO masks the loss of truncated samples (overlong filtering) and adds a soft penalty that ramps from 0 to -1 over the last 4,096 tokens before a 20,480-token cap. DAPO also drops the KL term entirely, arguing that a model trained to write long chains of thought (long-CoT) should be allowed to move far from its initialization.

**Animation: DAPO ablation on Qwen2.5-32B (AIME 2024, avg@32)**
1. Naive GRPO from the base model scores 30; DeepSeek's R1-Zero recipe on the same base scored 47.
2. Each fix adds a few points: 36, 38, 41, 42. The token-level loss gives the smallest gain but, per the paper, makes training more stable and length growth healthier.
3. With dynamic sampling the full DAPO recipe reaches 50, beating 47 with half the training steps.

These fixes are now options in common libraries, and lesson 5's TRL config already shows them: `loss_type="dapo"` is the token-level loss (`"dr_grpo"` is Dr. GRPO's constant), `epsilon_high` is clip-higher, `mask_truncated_completions` is overlong filtering, and `scale_rewards="none"` drops the std as Dr. GRPO recommends.

To read pass@k curves, recall how pass@k is measured. Drawing exactly $k$ samples once is noisy, so the standard method from the Codex paper (Chen et al., 2021, OpenAI's code-writing model) draws $n \ge k$ samples per problem, counts the $c$ correct ones, and averages over problems the unbiased estimate $1 - \binom{n-c}{k} / \binom{n}{k}$: one minus the chance that $k$ samples picked from the $n$ without replacement are all wrong. Plugging the observed accuracy $\hat p = c/n$ into $1 - (1-\hat p)^k$ instead comes out too low on average, because that amounts to drawing the $k$ samples with replacement, which can pick the same wrong sample twice.

> **warn:** RLVR mostly sharpens, it does not obviously expand. DeepSeekMath found RL raised Maj@K (the majority answer of K samples is right) but not Pass@K (at least one of K samples is right). Yue et al. (2025) found RLVR models beat their base models at pass@1 but the base models score higher pass@k at large k: the RL model samples its best answers more reliably rather than solving problems the base model never could. Lesson 8 looks at what else RLVR gains do and do not show.

**Quiz:** Halfway through training, 60% of your prompts are solved by all 16 samples. What is the most direct fix?
A. Raise the KL coefficient
B. Filter out groups whose rewards are all equal and keep sampling until the batch has enough informative groups (dynamic sampling), or add harder prompts
C. Lower the learning rate
D. Divide advantages by the response length

*Answer:* B. Filter out groups whose rewards are all equal and keep sampling until the batch has enough informative groups (dynamic sampling), or add harder prompts. All-correct groups have zero advantage and contribute no gradient, so 60% of your rollouts are wasted. Dynamic sampling refills the batch with mixed-outcome groups; a harder curriculum attacks the cause.

**Quiz:** Under the original GRPO normalization, two wrong answers have the same advantage -1, one with 100 tokens and one with 1,000. How does the per-token push-down compare?
A. Equal per token
B. The 1,000-token answer's tokens are pushed down 10 times more each
C. Wrong answers get no gradient in GRPO
D. The 1,000-token answer's tokens are pushed down 10 times less each

*Answer:* D. The 1,000-token answer's tokens are pushed down 10 times less each. Each output's token terms are divided by its length, so each token of the long answer gets one tenth of the weight. Long wrong answers are cheap, which can drive response length up. Token-level (DAPO) or constant (Dr. GRPO) normalization removes this.

**Quiz:** For one problem you draw n = 4 samples and c = 1 is correct. What is the unbiased pass@2 estimate?
A. 0.25
B. 0.4375
C. 0.5
D. 0.75

*Answer:* C. 0.5. 1 - C(3, 2) / C(4, 2) = 1 - 3/6 = 0.5. Of the 6 ways to pick 2 of the 4 samples, the 3 that avoid the correct one are all wrong. Plugging p = 0.25 into 1 - (1 - p)^2 gives 0.4375, the biased plug-in value.

## Lesson 8: Beyond GRPO: RLOO, GSPO, off-policy drift, and what RLVR teaches

GRPO is one member of a family of critic-free methods, and they differ in two places: how a sample's advantage is formed from its group, and at what granularity the importance ratio is computed and clipped. Start with a tiny batch: two prompts, four samples each. Prompt 1 is hard (rewards 1, 0, 0, 0) and prompt 2 is easy (1, 1, 1, 0). We will score the same eight samples under four advantage rules. (Preference-pair methods such as DPO, which skip the RL loop entirely, are covered in the dpo-variants course.)

**RLOO** (REINFORCE Leave-One-Out) is the baseline Ahmadian et al. (2024) brought to RLHF, from Kool et al. (2019). REINFORCE is the plain policy gradient: raise the log-probability of a whole sequence in proportion to its reward minus a baseline. Leave-one-out means each sample's baseline is the mean reward of the *other* $G - 1$ samples for the same prompt. Since that baseline does not depend on the sample it is applied to, the estimate stays unbiased, and there is no division by a std.

$$
A_i^{RLOO} = r_i - \frac{1}{G-1}\sum_{j \ne i} r_j = \frac{G}{G-1}\big(r_i - \bar r\big), \qquad A_i^{Dr.GRPO} = r_i - \bar r, \qquad A_i^{GRPO} = \frac{r_i - \bar r}{\operatorname{std}(r)}
$$
*In words: RLOO subtracts the mean of the other samples, which works out to the plain deviation from the group mean r bar, scaled by G over G - 1. Dr. GRPO keeps the plain deviation; GRPO also divides by the group std.*

**Animation: One batch, four advantage rules**
1. The hard prompt has one success in four; the easy prompt has one failure in four.
2. GRPO (population std): group mean 0.25 and std 0.433 for the hard prompt. The lone success gets +1.732, and the lone failure on the easy prompt gets -1.732.
3. RLOO: the success's baseline is the mean of 0, 0, 0, so its advantage is 1; each failure's baseline is 1/3. Exactly 4/3 times the Dr. GRPO values in the next scene.
4. Dr. GRPO: plain deviation from the group mean, no std. Same signs and ratios as RLOO, so on one prompt they differ only by a constant factor.
5. Global normalization over the batch (REINFORCE++ style, KL term left out): batch mean 0.5, std 0.5. Every success gets +1 and every failure -1, whichever prompt it came from.

**REINFORCE++** (Hu et al., 2025) removes the per-prompt normalization: advantages are normalized by the mean and std of the whole global batch. The authors argue that per-prompt normalization with small groups biases the advantage, blows up when a group's std is near zero, and rewards being better than sibling samples rather than being globally good. Their REINFORCE++-baseline variant first subtracts the group mean and then normalizes by the global std. In the last scene above, the easy prompt's failure is no longer punished harder than the hard prompt's failures: with one batch-wide baseline, an answer gets no extra push for being the surprise within its own group. Both prompts here have the same std (0.433), so that change comes from the baseline, not from the std scaling behind lesson 7's difficulty bias.

**GSPO** (Group Sequence Policy Optimization, Zheng et al., 2025, from the Qwen team) changes the ratio instead. Its argument: a per-token ratio comes from a single sample of each next-token distribution, so it cannot do importance sampling's job of correcting a distribution and mostly adds noise that grows with response length. Since the reward belongs to the whole sequence, GSPO computes one ratio per sequence, the length-normalized likelihood ratio, and clips whole sequences.

$$
s_i(\theta) = \left(\frac{\pi_\theta(y_i\mid x)}{\pi_{\theta_{old}}(y_i\mid x)}\right)^{1/|y_i|} = \exp\Big(\frac{1}{|y_i|}\sum_{t=1}^{|y_i|}\log\frac{\pi_\theta(y_{i,t}\mid x, y_{i,<t})}{\pi_{\theta_{old}}(y_{i,t}\mid x, y_{i,<t})}\Big)
$$
*In words: the sequence ratio is the geometric mean of the token ratios. GSPO's objective is the clipped min of s_i times A_i, averaged over the G responses, with GRPO's group advantage A_i.*

**Animation: Token ratios vs one sequence ratio (A = +1)**
1. One correct response of four tokens after an update. Token 2 has moved far; the others barely moved.
2. GRPO with eps 0.2: each token is weighted by its own ratio, and token 2 is clipped to zero gradient. Weights differ token by token.
3. GSPO: one ratio for the sequence, the geometric mean 1.078. Every token shares it. GSPO's reported clip range was 3e-4 below and 4e-4 above 1, so this whole response is clipped.
4. A response whose tokens moved by 1e-4 to 1.2e-3 has sequence ratio 1.0003, inside GSPO's band: all four tokens get equal weight 1.0003.

Because sequence ratios use tiny clip ranges, GSPO clips far more: the paper reports an average clipped fraction of about 0.15 for GSPO versus 0.0013 for GRPO, yet better training efficiency on a cold-started Qwen3-30B-A3B model. The main reported benefit is for **Mixture-of-Experts (MoE)** models, which route each token to a few of many expert sub-networks: after one update about 10% of the activated experts changed for the same rollout, which made token ratios swing wildly. GRPO needed *Routing Replay* (reusing the old routing) to converge; GSPO did not, and it was used to train the Qwen3 models. In TRL, `importance_sampling_level="sequence"` selects it.

A quieter source of off-policy data is the infrastructure. Rollouts usually come from a fast inference engine such as vLLM, while gradients come from the trainer's own forward pass. Different kernels and precision mean the two assign slightly different probabilities to the same tokens even with identical weights, so the "on-policy" samples are a little off-policy. The standard response is a capped importance weight: weight each token or sequence by the trainer-to-sampler probability ratio, and either **truncate** large ratios at a constant or **mask** out samples whose ratio leaves a band. When TRL generates with vLLM it corrects by default with sequence-level masking (`vllm_importance_sampling_mode="sequence_mask"`; truncation modes are options) and logs the gap as `sampling/sampling_logp_difference/mean`. The rl-infra-at-scale course covers this mismatch, staleness from asynchronous rollouts, and the corrections in depth.

**Predict:** You train Qwen2.5-Math-7B with GRPO, but the reward is random: each answer gets 1 with probability 0.5, whatever it says. What happens to accuracy on MATH-500, a standard 500-problem test subset of lesson 1's MATH benchmark?

*Answer:* It rises a lot. Shao et al. (2025, "Spurious Rewards") report +21.4 points on MATH-500 with random rewards, versus +29.1 with ground-truth rewards. The same random reward gave little or negative change on Meta's Llama 3 and AI2's fully open OLMo 2 models. The gain is not learning from the reward: it comes from amplifying a behavior the base model already had.

**Animation: Qwen2.5-Math-7B on MATH-500 after 300 RLVR steps**
1. The base model scores 49.4 on MATH-500 (Spurious Rewards, Table 2).
2. Rewarding correct answers adds 29.1 points.
3. Rewarding agreement with a wrong label still adds 24.1, and a coin flip adds 21.4. For Qwen2.5-Math, most of the gain needs no correct signal at all.

Their explanation runs through lesson 4's clip figure. With random rewards the expected advantage is zero, and they found that without clipping (or with one update per rollout, where every ratio is 1) random rewards gave no consistent gain. With clipping, the gradient becomes biased toward tokens the model already finds likely. For Qwen2.5-Math that amplified **code reasoning**, writing Python in the chain of thought without running it: present in 65% of answers before training and over 90% after, and answers that used it were far more accurate (60.9% versus 35.0% for natural-language answers in the paper's Table 1). In a related result, Wang et al. (2025) trained Qwen2.5-Math-1.5B with RLVR on a single example and raised MATH-500 from 36.0% to 73.6%, matching a 1.2k-example training set. Most of that jump is format correction, though: a format-only reward already reaches 65.0%, so the single example adds 8.6 points beyond format.

> **key:** Before trusting an RLVR gain: test on several model families (a Qwen-only result may be amplified priors), compare against random and format-only rewards, and compare against distilling a stronger model (lesson 6).

**Quiz:** A prompt's 4 samples get rewards 1, 1, 0, 0. What is the RLOO advantage of the first sample?
A. +0.5
B. +1.0
C. +0.667
D. +0.25

*Answer:* C. +0.667. Its baseline is the mean of the other three rewards, (1 + 0 + 0)/3 = 1/3, so 1 - 1/3 = 0.667. Equivalently 4/3 times its deviation from the group mean, 4/3 x 0.5.

**Quiz:** A team training a large MoE model with GRPO sees token ratios swing wildly between minibatch updates even at a small learning rate, and training collapses. Which change targets that cause?
A. Raise beta so the KL term holds the policy back
B. Switch to sequence-level ratios and clipping (GSPO), or replay the old expert routing when recomputing ratios
C. Increase the group size G from 8 to 64
D. Divide advantages by the response length

*Answer:* B. Switch to sequence-level ratios and clipping (GSPO), or replay the old expert routing when recomputing ratios. The GSPO paper traces the swings to expert routing changing after each update, so per-token ratios compare different sub-networks. Routing Replay fixes the ratios by reusing the old routing; GSPO avoids depending on per-token likelihoods at all.

**Quiz:** A paper reports that a new reward trick improves Qwen2.5-Math-7B by 20 points on MATH-500. What is the most informative control to ask for?
A. The same run with a random reward, plus results on a non-Qwen model family
B. A larger learning rate
C. The same run with a longer maximum response length
D. Results on the training set

*Answer:* A. The same run with a random reward, plus results on a non-Qwen model family. Spurious Rewards showed random rewards alone give Qwen2.5-Math-7B +21.4 points, and that such gains often fail to transfer to Llama or OLMo. Without those controls, a 20-point gain says little about the trick.

## Sources

- [Shao et al. 2024, DeepSeekMath (introduces GRPO)](https://arxiv.org/abs/2402.03300)
- [DeepSeek-AI 2025, DeepSeek-R1](https://arxiv.org/abs/2501.12948)
- [Lambert et al. 2024, Tulu 3 (introduces the term RLVR)](https://arxiv.org/abs/2411.15124)
- [Yu et al. 2025, DAPO: an open-source LLM RL system at scale](https://arxiv.org/abs/2503.14476)
- [Liu et al. 2025, Understanding R1-Zero-Like Training (Dr. GRPO)](https://arxiv.org/abs/2503.20783)
- [Yue et al. 2025, Does RL really incentivize reasoning beyond the base model?](https://arxiv.org/abs/2504.13837)
- [Schulman et al. 2017, Proximal Policy Optimization](https://arxiv.org/abs/1707.06347)
- [Schulman, Approximating KL divergence (k3 estimator)](http://joschu.net/blog/kl-approx.html)
- [Rajbhandari et al. 2020, ZeRO (16 bytes per parameter accounting)](https://arxiv.org/abs/1910.02054)
- [Hugging Face TRL, GRPO Trainer documentation](https://huggingface.co/docs/trl/main/en/grpo_trainer)
- [Cobbe et al. 2021, Training Verifiers to Solve Math Word Problems (GSM8K)](https://arxiv.org/abs/2110.14168)
- [Ahmadian et al. 2024, Back to Basics: REINFORCE style optimization for RLHF (RLOO)](https://arxiv.org/abs/2402.14740)
- [Hu et al. 2025, REINFORCE++](https://arxiv.org/abs/2501.03262)
- [Zheng et al. 2025, Group Sequence Policy Optimization (GSPO)](https://arxiv.org/abs/2507.18071)
- [Shao et al. 2025, Spurious Rewards: Rethinking Training Signals in RLVR](https://arxiv.org/abs/2506.10947)
- [Wang et al. 2025, RL for Reasoning in LLMs with One Training Example](https://arxiv.org/abs/2504.20571)
- [Chen et al. 2021, Evaluating LLMs Trained on Code (unbiased pass@k)](https://arxiv.org/abs/2107.03374)
- [Qwen2.5-0.5B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)
