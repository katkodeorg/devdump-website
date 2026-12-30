# DPO and its variants: preference tuning without RL

How DPO turns the RLHF objective into a classification loss, how to build and test a real run, why it overfits, shrinks good answers or misses on-policy data, and how IPO, KTO, ORPO, SimPO and online DPO respond.

LLMs and training · Core · 8 lessons · about 120 minutes · https://devdump.katkode.com/courses/dpo-variants

Why it matters: DPO is an alternative to the RLHF step.

Prerequisites: [How LLMs are trained: pretraining, SFT, RLHF](https://devdump.katkode.com/courses/study-how-llms-are-trained-pretraining-sft-rlhf.md)

## What you will learn

- Derive the DPO loss from the KL-regularized RLHF objective and explain why the partition function cancels
- Compute the DPO loss, implicit rewards and gradient weight for a preference pair from sequence log-probs
- Implement masked sequence log-probs and a DPO step, and test it with ln 2 at step 0 and a padding check
- Explain why DPO overfits deterministic or noisy labels and how IPO, cDPO and robust DPO change the target
- Compare KTO, ORPO and SimPO by what data, reference model and normalization each needs
- Diagnose likelihood displacement and length exploitation and apply fixes such as DPOP or an NLL term
- Choose between offline, iterative and online DPO and on-policy RL using coverage, compute and evidence

## Lesson 1: Why DPO skips the reward model and the RL loop

Recall the RLHF recipe from the prerequisite course. First, fit a **reward model** $r_\phi(x, y)$ ($\phi$ stands for its weights) on human comparisons using the **Bradley-Terry** model: the probability that answer $y_w$ beats $y_l$ for prompt $x$ is $\sigma(r(x,y_w) - r(x,y_l))$, where $\sigma$ is the logistic sigmoid. Second, run PPO to maximize that reward while a KL penalty keeps the policy near the SFT model.

The DPO paper (Rafailov et al., 2023) calls this pipeline "complex and often unstable". PPO has to **sample** fresh answers from the current policy during training (called **on-policy** sampling), score them with a separate network, and tune many knobs. **Direct Preference Optimization (DPO)** gets the same optimum from the same preference data, in the idealized case (data that covers every answer and an exactly fitted reward), with a single classification-style loss and no sampling during fine-tuning. This lesson shows why that is possible; lessons 4 and 8 show where real data breaks it.

**Animation: Two routes from preference pairs to an aligned model**
1. Classic RLHF: preferences train a reward model, then PPO optimizes the policy against it with a KL penalty to the SFT model.
2. The expensive part: every PPO step generates new answers from the current policy and scores them, so training includes slow autoregressive sampling.
3. DPO: the same preference pairs and the same SFT starting point feed one loss on log-probabilities. No separate reward network, no sampling during training.

Both routes start from the same goal, the KL-regularized objective. Here $\pi_{\text{ref}}$ is the **reference policy** (the frozen SFT model) and $\beta$ sets how strongly the policy is held near it:

$$
\max_{\pi}\; \mathbb{E}_{x,\, y\sim\pi}\big[r(x,y)\big] - \beta\, \mathrm{KL}\big(\pi(\cdot\mid x)\,\|\,\pi_{\text{ref}}(\cdot\mid x)\big)
$$
*The RLHF objective (DPO paper Eq. 3). In words: maximize the average reward of answers the policy samples, minus beta times the KL divergence of the policy from the reference. Large beta: stay close to the reference. Small beta: chase reward.*

This objective has a known closed-form maximizer: take the reference distribution and reweight every answer by $\exp(r/\beta)$, then renormalize. The normalizer $Z(x)$, called the **partition function**, is a sum over **every possible answer** to $x$, which is why nobody computes it for a real language model.

$$
\pi^*(y\mid x) = \frac{1}{Z(x)}\, \pi_{\text{ref}}(y\mid x)\, \exp\!\Big(\tfrac{1}{\beta} r(x,y)\Big), \quad Z(x) = \sum_{y} \pi_{\text{ref}}(y\mid x)\exp\!\Big(\tfrac{1}{\beta} r(x,y)\Big)
$$
*DPO paper Eq. 4. In words: the optimal policy is the reference probability times e to the power reward over beta, divided by Z, which is that same product summed over every answer.*

Where does this closed form come from? For one prompt, the objective is the sum over answers of $\pi(y)$ times $r(y) - \beta \log\frac{\pi(y)}{\pi_{\text{ref}}(y)}$, because the KL is the average of that log-ratio. Factor out $-\beta$ and move $r$ inside the log: the sum becomes $\pi(y) \log\frac{\pi(y)}{\pi_{\text{ref}}(y)\, e^{r(y)/\beta}}$. The denominator is $Z$ times $\pi^\ast$ of $y$, so the objective equals minus $\beta$ times the KL from $\pi$ to $\pi^\ast$, plus $\beta \log Z$. $Z$ does not depend on $\pi$, and a KL is 0 only when the two distributions are equal, so the best policy is exactly $\pi^*$.

$$
\mathbb{E}_{y\sim\pi}\big[r(x,y)\big] - \beta\,\mathrm{KL}(\pi \| \pi_{\text{ref}}) = -\beta\,\mathrm{KL}(\pi \| \pi^*) + \beta \log Z(x)
$$
*Rewriting the objective (DPO paper Appendix A.1): it equals minus beta times the KL from pi to pi star, plus a constant, so it is largest when pi equals pi star.*

Make it concrete with a toy prompt that has only three possible answers A, B and C. The reference model gives them 50%, 30% and 20%. A reward model scores them 1.0, 2.0 and 0.0. So B is best, but the reference prefers A.

**Predict:** At $\beta = 0.25$ (weak KL leash), roughly how much probability does the optimal policy put on B, which starts at 30%?

*Answer:* About **97%**. Reweighting multiplies B by $e^{2/0.25} = e^8$ and A by only $e^{4}$, so B dominates: 2.96% A, 97.02% B, 0.02% C. The animation below shows how the optimum slides from the reference toward the best answer as $\beta$ shrinks.

**Animation: Optimal policy for the toy prompt as beta shrinks**
1. beta = 10: a strong leash. The optimum is almost the reference: 49.38%, 32.75%, 17.87%.
2. beta = 1: B overtakes A. 36.0%, 58.71%, 5.3%. The policy moves mass toward reward but still respects the reference.
3. beta = 0.5: 18.22%, 80.79%, 0.99%. The worst answer C is almost gone.
4. beta = 0.25: 2.96%, 97.02%, 0.02%. As beta goes to 0 the optimum collapses onto the single highest-reward answer.

Now the key algebra. Take the log of the closed form and solve for the reward:

$$
r(x,y) = \beta \log \frac{\pi^*(y\mid x)}{\pi_{\text{ref}}(y\mid x)} + \beta \log Z(x)
$$
*DPO paper Eq. 5: any reward can be written through its own optimal policy.*

The troublesome $Z(x)$ depends only on the prompt, not on the answer. Bradley-Terry only ever uses a **difference** of two rewards for the same prompt, so $\beta \log Z(x)$ cancels. Check it in the toy at $\beta = 1$: $\beta \log(\pi^*/\pi_{\text{ref}})$ is -0.329 for A, 0.671 for B and -1.329 for C. Each is the true reward minus the same constant 1.329, which is $\beta \log Z$: here $Z = 0.5e + 0.3e^2 + 0.2 = 3.776$ and $\ln 3.776 = 1.329$, so B minus A is still exactly 1.0.

$$
p(y_w \succ y_l \mid x) = \sigma\!\Big(\beta \log \frac{\pi^*(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)} - \beta \log \frac{\pi^*(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)}\Big)
$$
*DPO paper Eq. 6. In words: the chance a person prefers y_w is the sigmoid of beta times its log-ratio to the reference, minus beta times y_l's log-ratio. Only policies appear, no reward network.*

> **key:** DPO swaps variables: instead of learning a reward and then the policy it implies, it learns the policy directly (the trainable $\pi_\theta$, with weights $\theta$) and reads the reward off it as $\hat r(x,y) = \beta \log \frac{\pi_\theta(y\mid x)}{\pi_{\text{ref}}(y\mid x)}$. This is the paper's subtitle: your language model is secretly a reward model.

> **warn:** DPO is not "RLHF without a reward". It fits the same Bradley-Terry reward model, just parameterized through the policy. It also inherits the KL objective's $\beta$. What it removes is the separate reward network and on-policy sampling during training. Equal at the optimum does not mean equal in practice.

**Quiz:** Why can DPO ignore the partition function $Z(x)$, which sums over every possible response?
A. It is always equal to 1 for a normalized language model
B. It depends only on the prompt, so it cancels in the reward difference that Bradley-Terry uses
C. DPO estimates it with Monte Carlo samples from the policy
D. It is absorbed into the learning rate

*Answer:* B. It depends only on the prompt, so it cancels in the reward difference that Bradley-Terry uses. $\beta \log Z(x)$ is the same for every answer to a given prompt. Bradley-Terry compares two answers to the same prompt through $r(y_w) - r(y_l)$, so the term cancels exactly. No sampling or approximation is needed.

**Quiz:** In the toy example, what happens to the optimal policy as $\beta$ grows very large?
A. It approaches the reference distribution: 50%, 30%, 20%
B. It puts all mass on B, the highest reward
C. It becomes uniform over A, B and C
D. It puts all mass on A, the reference's favorite

*Answer:* A. It approaches the reference distribution: 50%, 30%, 20%. Reweighting by $\exp(r/\beta)$ approaches multiplying everything by 1 as $\beta$ grows, so the optimum returns to $\pi_{\text{ref}}$. At $\beta = 10$ it is already 49.38%, 32.75%, 17.87%. Small $\beta$ is what collapses it onto B.

## Lesson 2: The DPO loss on one preference pair, with real numbers

Replace $\pi^*$ in the preference formula with a trainable policy $\pi_\theta$ and maximize the likelihood of the observed human choices. That gives the DPO loss: a binary logistic loss whose logit is the gap between two **implicit rewards**.

$$
\mathcal{L}_{\text{DPO}} = -\,\mathbb{E}_{(x,y_w,y_l)}\Big[\log \sigma\Big(\beta \log \frac{\pi_\theta(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)} - \beta \log \frac{\pi_\theta(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)}\Big)\Big]
$$
*DPO paper Eq. 7. In words: minus the log of the Eq. 6 probability, with pi star replaced by pi theta, averaged over pairs. y_w is the chosen (winning) response, y_l the rejected (losing) one.*

Each $\log \pi(y\mid x)$ is a **sequence log-probability**: the sum of the per-token log-probs of the response, with prompt tokens masked out exactly as in SFT. One training step therefore needs four numbers per pair: policy and reference log-probs for the chosen and rejected responses. The reference model is a frozen copy of the SFT model and the policy starts as an identical copy, so at step 0 every log-ratio is 0. If no SFT model matches the data, the DPO paper first builds one by fine-tuning on the chosen responses; the next lesson shows that step.

A tiny pair: the prompt is "Capital of France?", the chosen answer is "It is Paris." and the rejected answer is "It is Lyon." (4 tokens each, made-up but consistent log-probs).

**Animation: Token log-probs for one pair, before and after training**
1. Reference model (and the policy at step 0). Sum the response tokens: log p(y_w) = -2.8 and log p(y_l) = -4.3. The reference already prefers Paris.
2. The first two tokens are identical in both answers with identical context, so their log-probs cancel in the chosen-minus-rejected difference. Only tokens from the first difference onward matter.
3. Policy after some DPO steps: Paris rises from -0.9 to -0.5, Lyon falls from -2.1 to -3.0, and the period after Lyon drifts to -0.7.
4. New sums: policy log p(y_w) = -2.4 and log p(y_l) = -5.3. Compared with the reference, chosen gained 0.4 nats and rejected lost 1.0 nat.

Now the loss with $\beta = 0.1$, the default in the DPO paper and in Hugging Face TRL (Transformer Reinforcement Learning, Hugging Face's library of post-training trainers). The **implicit reward** of each answer is $\beta$ times its policy-to-reference log-ratio: chosen $0.1 \times 0.4 = 0.04$, rejected $0.1 \times (-1.0) = -0.10$. The **margin** is $0.04 - (-0.10) = 0.14$, so the loss is $-\log \sigma(0.14) = 0.6256$, down from $\ln 2 = 0.6931$ at step 0, where the margin was 0.

**Animation: Tracing the DPO loss on the same pair**
1. Inputs are four sequence log-probs from the trained policy and the frozen reference (sums from the previous figure).
2. The policy prefers chosen by 2.9 nats; the reference already preferred it by 1.5 nats.
3. Only the improvement over the reference counts: 2.9 - 1.5 = 1.4 nats, scaled by beta to a logit of 0.14.
4. Binary logistic loss on that logit. A margin of 0 gives ln 2 = 0.6931; this pair is at 0.6256.
5. The implicit rewards are logged for monitoring, detached from the graph. Their difference is the margin 0.14.

What does a gradient step do? The paper's gradient has a clear reading: push up the chosen log-prob, push down the rejected one, and **weight** the whole pair by how wrong the implicit reward model currently is.

$$
\nabla_\theta \mathcal{L}_{\text{DPO}} = -\beta\, \mathbb{E}\Big[\underbrace{\sigma\big(\hat r_\theta(x,y_l) - \hat r_\theta(x,y_w)\big)}_{\text{weight}} \big(\nabla_\theta \log \pi_\theta(y_w\mid x) - \nabla_\theta \log \pi_\theta(y_l\mid x)\big)\Big]
$$
*In words: the gradient is minus beta times the weight times (the gradient of the chosen log-prob minus that of the rejected one). The implicit reward is beta times the log-ratio to the reference.*

Where does the weight come from? Write the margin as $m$, so one pair's loss is $-\log\sigma(m)$. Its derivative with respect to $m$ is minus the quantity $1 - \sigma(m)$, and $1 - \sigma(m) = \sigma(-m)$, which is exactly $\sigma(\hat r_l - \hat r_w)$. The chain rule through $m$, which is $\beta$ times the chosen log-ratio minus the rejected log-ratio, then brings in $\beta$ and the two log-prob gradients.

For our pair the weight is $\sigma(-0.14) = 0.4651$, a little below the 0.5 it had at step 0. A pair the model already ranks correctly by a wide margin gets almost no gradient; a pair it ranks backwards gets nearly full weight. Drag $\beta$ in the figure to see how it rescales the margin axis.

**Animation: DPO loss and per-pair weight versus log-ratio gap**
1. beta = 0.1. Our pair (gap 1.4 nats) sits near the middle: loss 0.6256, weight 0.4651. Pairs ranked backwards (negative gap) get weight near 1.
2. beta = 0.5: the same gap counts five times more. A 5-nat gap already drives the loss to 0.0789 and the weight to 0.0759, so learning on that pair stops sooner.
3. beta = 0.02: the curves flatten. The policy must move much further from the reference before a pair counts as solved.

> **key:** The weight $\sigma(\hat r_l - \hat r_w)$ is what makes DPO work. The authors report that a naive version without this weighting (push chosen up, rejected down, equally on every pair) can make the language model degenerate.

> **tip:** How to pick $\beta$: the DPO paper used 0.1 for most experiments and 0.5 for TL;DR summarization (Reddit posts paired with their authors' short summaries; TL;DR is internet shorthand for "too long, didn't read"), and TRL defaults to 0.1. TRL documents it as controlling deviation from the reference: higher $\beta$ means less deviation.

The paper reports DPO matching or beating PPO-based RLHF on its tasks: on TL;DR summarization DPO reached about a 61% GPT-4 **win rate** (the share of comparisons in which GPT-4, standing in for human judges, preferred the model's summary) against reference summaries at **temperature** 0 (temperature divides the logits before sampling; 0 means always taking the most likely token), versus 57% for PPO at its best temperature, and it was more robust to sampling temperature.

**Quiz:** At step 0 the policy equals the reference. What is the DPO loss of every pair, and what is each pair's gradient weight?
A. Loss 0 and weight 0, since nothing has changed
B. Loss 1 and weight 1
C. It depends on how strongly the reference prefers y_w
D. Loss ln 2 (about 0.693) and weight 0.5

*Answer:* D. Loss ln 2 (about 0.693) and weight 0.5. All log-ratios are 0, so the margin is 0 for every pair regardless of the reference's own preference. $-\log \sigma(0) = \ln 2 \approx 0.693$ and the weight is $\sigma(0) = 0.5$. The reference's preference cancels because DPO only scores improvement over the reference.

**Quiz:** A pair has policy log-probs chosen -30, rejected -20 and reference log-probs chosen -32, rejected -18, with $\beta = 0.1$. What is the DPO margin, and does the implicit reward rank the pair correctly?
A. -1.0, ranked wrong, because the policy gives the chosen answer lower probability
B. +0.4, ranked correctly, even though the policy still gives the chosen answer lower probability
C. +1.0, ranked correctly
D. 0, because the reference and policy disagree

*Answer:* B. +0.4, ranked correctly, even though the policy still gives the chosen answer lower probability. Chosen log-ratio: -30 - (-32) = +2. Rejected: -20 - (-18) = -2. Margin 0.1 x (2 - (-2)) = +0.4, so the implicit reward ranks it correctly. Yet the policy itself still prefers the rejected text (-20 beats -30). DPO scores improvement relative to the reference, not raw likelihood; lesson 7 shows why this matters.

## Lesson 3: Build it: a DPO run from preference data to evaluation

Lesson 2 traced the loss on one hand-made pair. A real run needs three things that toy skipped: a dataset of pairs, code that turns text into the four sequence log-probs, and a way to tell whether the trained model got better. Start with one record, in the format Hugging Face TRL calls *explicit prompt*: `{"prompt": "The sky is", "chosen": " blue.", "rejected": " green."}`. Chat data uses the same three keys with lists of messages, and the trainer applies the model's chat template (the model-specific text format that marks user and assistant turns).

Where do pairs come from at scale? **UltraFeedback** (Cui et al., 2023) took about 64k prompts, had four different models answer each one, and asked GPT-4 to rate every answer on criteria such as instruction following, honesty and helpfulness. This is AI feedback: a strong model stands in for human raters. The binarized version used for the Zephyr chat model keeps the answer with the highest overall score as **chosen** and one of the other three, picked at random, as **rejected**. The Zephyr authors chose random over lowest-scored "to encourage diversity and make the DPO objective more challenging". The result has 61,135 training pairs.

**Animation: How UltraFeedback becomes DPO pairs**
1. Each prompt is answered by four models chosen from a pool of open and proprietary models, so the answers differ in style and quality.
2. GPT-4 scores every answer. No human labels anywhere: this is AI feedback.
3. Binarize: the top-scored answer becomes chosen, one of the remaining three at random becomes rejected.
4. The triples form the offline dataset. None of these answers came from the model you are about to train, a point lesson 8 returns to.

Next, text to numbers. The prerequisite course masked the prompt out of the SFT loss; DPO needs the same mask, plus care with padding. Tokenize the prompt (through the chat template) and the response **separately**, then concatenate, so you know exactly where the response starts; append the end-of-sequence token. Build a **loss mask**: 0 on prompt tokens, 1 on response tokens. Right-pad every row of the batch to the same length with mask 0 on the padding. Run the model, shift by one position (the logits at position $t$ predict token $t+1$), take `log_softmax`, pick out the log-prob of each actual next token with `gather`, multiply by the mask, and sum.

**Animation: One padded row: which log-probs count**
1. A short chat example, right-padded to the batch's longest row (simplified tokens, illustrative log-probs). Attention ignores the two pad positions.
2. The loss mask marks only the response and its end token. The prompt and template tokens get 0, exactly as in SFT.
3. Each token's log-prob comes from the logits one position earlier, which is why the code drops the last logit and the first label. The first token has no prediction.
4. Sum of masked log-probs: -0.7 - 0.4 - 0.1 = -1.2 nats. Counting the pad positions too would add -9.2 nats of garbage that depends on how long the other rows in the batch are.

```
import torch, torch.nn.functional as F

def encode(tok, prompt_msgs, reply):
    p = tok.apply_chat_template(prompt_msgs, add_generation_prompt=True, return_dict=False)
    r = tok(reply, add_special_tokens=False)["input_ids"] + [tok.eos_token_id]
    return p + r, [0] * len(p) + [1] * len(r)   # ids, loss mask (1 = response)

def seq_logps(model, ids, att, msk):           # right-padded batch, pad has msk 0
    logits = model(input_ids=ids, attention_mask=att).logits[:, :-1]
    tgt, m = ids[:, 1:], msk[:, 1:]             # position t predicts token t+1
    lp = torch.gather(logits.log_softmax(-1), 2, tgt.unsqueeze(-1)).squeeze(-1)
    return (lp * m).sum(-1)                     # summed response log-prob

def dpo_step(policy, ref, ids, att, msk, n, beta=0.1):  # rows 0..n-1 chosen, n.. rejected
    pi = seq_logps(policy, ids, att, msk)
    with torch.no_grad():
        rf = seq_logps(ref, ids, att, msk)
    ch, rj = beta * (pi[:n] - rf[:n]), beta * (pi[n:] - rf[n:])  # implicit rewards
    loss = -F.logsigmoid(ch - rj).mean()
    logs = {"rewards/chosen": ch.detach().mean(), "rewards/rejected": rj.detach().mean(),
            "rewards/margins": (ch - rj).detach().mean(),
            "rewards/accuracies": (ch > rj).float().mean()}
    return loss, logs
```
*The core of a hand-written DPO step (about 25 lines). Chosen and rejected rows go through one forward pass, as TRL also does. The full script, with right-padding collation and a 64-pair UltraFeedback loader, was run on CPU.*

Two unit tests catch most bugs before any GPU time is spent. First, at step 0 the policy is an exact copy of the reference, so every log-ratio is 0, the loss must be exactly $\ln 2 = 0.693147$ and `rewards/accuracies` must be 0 (the comparison is strict, and 0 is not greater than 0). This checks the plumbing but not the masking, because any bug cancels when policy equals reference. Second, a padding test: one example's sequence log-prob must not change when it is batched with a longer example.

```
step0 {'loss': 0.693147, 'chosen': 0.0, 'rejected': 0.0, 'margin': 0.0, 'acc': 0.0} ln2 = 0.693147
padding test: alone -151.7969  batched with longer -151.7969
bug (pad counted as response):  -237.3953
step  0 loss 0.6931 rewards/chosen +0.0000 rewards/rejected +0.0000 margins +0.0000 accuracies 0.000
step  3 loss 0.6958 rewards/chosen -0.0022 rewards/rejected +0.0031 margins -0.0053 accuracies 0.375
step  6 loss 0.7136 rewards/chosen -0.0298 rewards/rejected +0.0100 margins -0.0398 accuracies 0.250
step  9 loss 0.3407 rewards/chosen +0.4387 rewards/rejected -0.5552 margins +0.9939 accuracies 1.000
step 12 loss 0.4517 rewards/chosen +0.2365 rewards/rejected -0.3526 margins +0.5890 accuracies 1.000
step 15 loss 0.3938 rewards/chosen +0.2640 rewards/rejected -0.4673 margins +0.7312 accuracies 1.000
```
*Real output of a tiny CPU toy run: SmolLM2-135M-Instruct as SFT model and frozen reference, 64 UltraFeedback pairs (prompt and reply each cut to 128 tokens), batch 8, AdamW at lr 5e-6 (above real runs, so 16 steps move), beta 0.1, two passes. The bug line counts pad tokens as response tokens.*

Read the log the way you would a real one. Steps 0 to 7 are the first pass: each batch's metrics are measured on pairs the model has not trained on yet, and they hover near zero. Steps 8 to 15 revisit the same 64 pairs, and `rewards/accuracies` jumps to 1.000 with margins near 0.6 to 1.0: the model has fit its training pairs, which says nothing yet about whether it writes better answers. Logged rewards are training-set numbers.

> **warn:** The classic bugs: forgetting the one-position shift (each token is scored by its own logit), counting pad tokens, and tokenizing prompt plus response as one string so a merged token blurs the boundary. A prompt that is not masked is a subtler bug: its log-ratios are identical for chosen and rejected, so the DPO loss itself is unchanged, but the logged rewards are wrong, and variants that divide by response length or add a likelihood loss on the chosen answer (lessons 6 and 7) break.

The same run with TRL. `DPOTrainer` does the tokenizing, masking, reference log-probs and logging for you; `DPOConfig` holds the hyperparameters, with `beta` defaulting to 0.1. This is the setup Zephyr-7B used: starting from a Mistral 7B model fine-tuned on UltraChat dialogues, DPO on UltraFeedback with $\beta = 0.1$, a peak learning rate of 5e-7 with 10% warmup, and global batch 32. The final model had one epoch of SFT and three of DPO.

```
from datasets import Dataset
from trl import DPOConfig, DPOTrainer

# rows: [{"prompt": [{"role": "user", ...}],
#         "chosen": [{"role": "assistant", ...}],
#         "rejected": [{"role": "assistant", ...}]}, ...]  (64 UltraFeedback pairs)
args = DPOConfig(output_dir="trl-out", beta=0.1, learning_rate=5e-6,
                 per_device_train_batch_size=8, max_steps=6, max_length=256,
                 logging_steps=2, logging_first_step=True, use_cpu=True,
                 lr_scheduler_type="constant")
trainer = DPOTrainer(model="HuggingFaceTB/SmolLM2-135M-Instruct",
                     args=args, train_dataset=Dataset.from_list(rows))
trainer.train()
```
*TRL 1.18 on CPU, 6 steps, same model and pairs as above. The logged lines below are the real output.*

```
{'loss': 0.6931, 'rewards/chosen': 0.0, 'rewards/rejected': 0.0, 'rewards/accuracies': 0.0, 'rewards/margins': 0.0, 'step': 1}
{'loss': 0.7051, 'rewards/chosen': -0.0112, 'rewards/rejected': 0.0121, 'rewards/accuracies': 0.375, 'rewards/margins': -0.0233, 'step': 2}
{'loss': 0.7082, 'rewards/chosen': -0.0127, 'rewards/rejected': 0.0166, 'rewards/accuracies': 0.25, 'rewards/margins': -0.0293, 'step': 4}
{'loss': 0.6777, 'rewards/chosen': 0.0017, 'rewards/rejected': -0.0301, 'rewards/accuracies': 0.75, 'rewards/margins': 0.0317, 'step': 6}
```
*Real TRL log (the run took about 31 minutes on a busy CPU). Step 1 shows the step-0 sanity values: loss ln 2, rewards 0, accuracies 0. Later lines average over the logging interval; six steps on fresh pairs barely move the implicit rewards.*

Two facts from the Zephyr paper shape a real run. DPO directly on the base model, with no SFT step, failed: "models are not able to learn at all from feedback". And after one DPO epoch the training accuracy was perfect, a clear overfit, yet scores on MT-Bench and AlpacaEval (chat benchmarks graded by GPT-4) did not suffer: the best model came from three DPO epochs. Training metrics measure the implicit reward on training pairs, not answer quality.

What if no SFT model matches your data? DPO assumes $\pi_{\text{ref}}$ is the model that produced the pairs. For Anthropic HH, whose answers came from an unknown model, the DPO paper first fine-tuned Pythia-2.8B on the **chosen** responses only (it calls this Preferred-FT), $\pi_{\text{ref}} = \arg\max_\pi \mathbb{E}[\log \pi(y_w \mid x)]$, and used that as both the reference and the starting policy. The paper says this "helps mitigate the distribution shift" between the true, unavailable reference and the one DPO uses. UltraFeedback's binarized card ships a matching `train_sft` split for the same purpose.

Finally, evaluation: generate answers to held-out prompts and compare. The usual automatic method is a **win rate** judged by a strong LLM against a fixed baseline, and those judges favor longer answers. On AlpacaEval, only prompting the baseline model to be concise or verbose moved its own win rate from 22.9% to 64.3%; the length-controlled version, which regresses the judgment on the length difference, cut that to 41.9% to 51.6%. **Arena-Hard-Auto** uses 500 hard prompts that its BenchBuilder pipeline curated from crowdsourced data such as Chatbot Arena, with an LLM judge, and offers a style-controlled score that factors out length and markdown. Since DPO tends to lengthen answers (lesson 7), report output length next to any win rate.

> **key:** A DPO run is four steps: pairs (often AI-judged, like UltraFeedback), masked summed log-probs for policy and reference, the loss plus logged implicit rewards, and a length-aware evaluation of generated answers. Test the plumbing with ln 2 at step 0 and a padding-invariance check.

**Quiz:** Your step-0 loss is exactly 0.6931, but a padding test fails: an example's log-prob changes when it is batched with a longer one. What is the most likely bug?
A. The learning rate is too high
B. beta is not 0.1
C. The reference model is not frozen
D. Pad positions are counted in the summed log-prob, or attention is not masking them

*Answer:* D. Pad positions are counted in the summed log-prob, or attention is not masking them. At step 0 policy and reference are identical, so any masking bug cancels and the loss is still ln 2. The padding test is what exposes it: a correct sum over masked response tokens cannot depend on the batch's other rows.

**Quiz:** You have preference pairs from a forum whose answers were written by humans, and only a base model. What does the DPO paper do before DPO?
A. Nothing: use the base model as the reference
B. Train a reward model first
C. Fine-tune on the chosen responses and use that model as the reference and the starting policy
D. Fine-tune on the rejected responses so DPO has something to push away from

*Answer:* C. Fine-tune on the chosen responses and use that model as the reference and the starting policy. The paper's Preferred-FT step maximizes the likelihood of the chosen completions so the reference sits near the data's distribution. Zephyr's ablation also found DPO without an SFT step did not learn at all.

## Lesson 4: When preferences look certain: DPO overfits, IPO holds

Bradley-Terry turns a reward gap into a probability with a sigmoid. Run it backwards and a preference probability of exactly 1 needs an **infinite** reward gap. Azar et al. (2023), the IPO paper, point out that this is common in practice: with only one or a few labeled pairs per prompt, the **empirical preference** (the fraction of the data's labels that favor $y_w$) is often 1 even when the true probability is, say, 0.8.

In DPO the reward is $\beta$ times a log-ratio, so an infinite reward gap means an infinite log-ratio: the rejected answer's probability is driven to 0 **whatever $\beta$ is**. The KL leash that $\beta$ was supposed to provide stops binding. Why does classic RLHF suffer less? Its reward model is a separate network, and in practice it is **underfit**: it is regularized and stopped early (in the DPO paper's IMDb experiment, which tunes a model to write positive movie reviews, the RLHF reward model kept the checkpoint with the best validation accuracy), so it never reaches the infinite gaps that 0-or-1 labels call for. PPO then chases a finite reward and the KL penalty still binds. The IPO paper argues this underfitting is what keeps RLHF policies near the reference, and DPO, having no separate reward model, loses it.

The IPO paper's own toy example makes this precise: two possible answers, a uniform reference (50% each), and data in which $y_1$ always beats $y_2$. The paper solves this case in closed form; we rerun it as a simplified simulation: plain gradient descent (learning rate 0.1) on the two logits of a softmax policy. IPO calls its regularization strength $\tau$; it plays the role of DPO's $\beta$.

**Predict:** Set the regularization strength high: $\beta = \tau = 1$. After 10,000 steps, where is DPO's probability on $y_1$: near 62%, near 73%, or near 100%?

*Answer:* Near **100%** (99.95%). DPO's loss keeps rewarding a larger gap forever; the gradient only shrinks, never reverses. IPO with the same $\tau = 1$ stops at 62.25%, the value its closed form predicts. The figure below compares several strengths.

**Animation: Probability of y1 during training, two-answer toy**
1. Step 10. Everything starts at 50%. IPO moves fast toward its target; DPO is still climbing.
2. Step 100. IPO has settled at 99.33%, 73.11% and 62.25%: stronger regularization (larger tau) keeps it closer to the 50% reference.
3. Step 1,000. DPO is at 99.96%, 99.96% and 99.49%. Its regularization strength changes only how fast it gets there.
4. Step 10,000. DPO is above 99.9% for every tau (99.95% at tau = 1) and still rising. IPO has not moved since step 100.

IPO (Identity Preference Optimization) comes from a general family the paper calls $\Psi$PO (Psi preference optimization). It scores the policy by $\Psi(p)$, where $p$ is the probability that a person prefers the policy's answer $y$ over a comparison answer $y'$ drawn from the data, and $\Psi$ is any non-decreasing function; then it subtracts $\tau$ times the KL from the reference, just like the RLHF objective. So lesson 1's closed form applies, with the reward replaced by $g(y)$, the average of $\Psi(p)$ over comparison answers: $\pi^*(y) \propto \pi_{\text{ref}}(y)\, e^{g(y)/\tau}$.

DPO is the member with $\Psi(q) = \log\frac{q}{1-q}$, the log-odds. Under Bradley-Terry the log-odds of a preference is the reward gap, so this choice recovers the RLHF objective. It is unbounded as $q \to 1$: a certain preference earns an infinite score. IPO uses the identity, $\Psi(q) = q$, which stays between 0 and 1. For a dataset of pairs, the resulting loss is a plain **regression**: push the log-ratio gap $h$ toward a fixed target $\frac{1}{2\tau}$, no further.

$$
h_\pi(y_w, y_l) = \log \frac{\pi(y_w\mid x)\, \pi_{\text{ref}}(y_l\mid x)}{\pi(y_l\mid x)\, \pi_{\text{ref}}(y_w\mid x)}, \qquad \mathcal{L}_{\text{IPO}} = \mathbb{E}\Big[\Big(h_\pi(y_w,y_l) - \frac{1}{2\tau}\Big)^2\Big]
$$
*IPO paper Eq. 17 and Algorithm 1. In words: h is the chosen answer's log-ratio to the reference minus the rejected answer's, and the loss is the squared distance of h from 1 over 2 tau. tau plays the role of DPO's beta.*

Where does $\frac{1}{2\tau}$ come from? In the two-answer toy, draw comparison answers from the uniform reference and count an answer against itself as a tie (preference one half). Then $g(y_1) = \frac{1}{2}\cdot\frac{1}{2} + \frac{1}{2}\cdot 1 = 0.75$ and $g(y_2) = \frac{1}{2}\cdot 0 + \frac{1}{2}\cdot\frac{1}{2} = 0.25$. The closed form makes the log-odds of $y_1$ equal 0.75 minus 0.25, divided by $\tau$, which is $\frac{1}{2\tau}$: the regression target. With DPO's log-odds $\Psi$, $g(y_1)$ is infinite, so no $\tau$ can hold it back.

In the two-answer toy the reference is uniform, so $h$ is just the logit gap and the optimum is $\pi(y_1) = \sigma\big(\frac{1}{2\tau}\big)$: 62.25% at $\tau = 1$, 73.11% at $\tau = 0.5$, 99.33% at $\tau = 0.1$. That matches the simulation exactly. Slide $\tau$ below.

**Animation: Where each method converges in the two-answer toy**
1. IPO's optimum moves smoothly from near-deterministic (small tau) back to the 50% reference (large tau). tau is a real dial.
2. DPO's optimum is a flat line at 1: with a deterministic preference, beta cannot hold the policy near the reference.

> **warn:** Do not read DPO's $\beta$ as a guarantee of staying close to the reference. On pairs the model already separates, DPO's gradient shrinks but never pushes back, so drift continues as long as you keep training. The IPO paper notes that early stopping is the usual extra guard: stop on a held-out generation metric, not on training accuracy (lesson 3).

> **tip:** In TRL, IPO is `loss_type="ipo"` in `DPOConfig`, and the `beta` argument is then IPO's $\tau$. TRL averages each log-ratio over the response tokens before the squared loss, so the target applies to the per-token gap. The squared loss also pushes back if a pair overshoots the target gap, which the logistic loss never does.

Determinism is one problem with real labels; **noise** is the other. Some labels are simply wrong: a rater misclicked or a judge model erred (UltraFeedback's binarized card reports a few hundred mislabeled completions fixed after release). Say each label is flipped with probability $\epsilon$. **Conservative DPO** (cDPO, from a 2023 note by Eric Mitchell) trains toward probability $1 - \epsilon$ instead of 1. This is **label smoothing**, the classifier trick of softening a 0-or-1 target so the model is never pushed to full certainty.

$$
\begin{aligned} \mathcal{L}_{\text{cDPO}} &= (1-\epsilon)\big(-\log\sigma(m)\big) + \epsilon\big(-\log\sigma(-m)\big) \\ \mathcal{L}_{\text{rDPO}} &= \frac{(1-\epsilon)\big(-\log\sigma(m)\big) - \epsilon\big(-\log\sigma(-m)\big)}{1 - 2\epsilon} \end{aligned}
$$
*m is the DPO margin (beta times the log-ratio gap). cDPO: weight 1 minus epsilon on the usual loss, epsilon on the loss with the labels swapped. rDPO (Chowdhury et al. 2024, Eq. 12): the swapped term is subtracted and the sum rescaled.*

Lesson 2's pair has margin 0.14 and plain DPO loss 0.6256. With $\epsilon = 0.1$, cDPO gives $0.9 \times 0.6256 + 0.1 \times 0.7656 = 0.6396$, and its gradient weight falls from 0.4651 to $0.9 - \sigma(0.14) = 0.3651$. The weight reaches 0 where $\sigma(m) = 0.9$, a margin of $\ln 9 = 2.197$ (about 22 nats of log-ratio gap at $\beta = 0.1$), and turns negative beyond it: like IPO, cDPO has a finite target.

**Robust DPO** (rDPO, Chowdhury et al., 2024) instead removes the bias: averaged over random flips at rate $\epsilon$, its loss equals the DPO loss on clean labels. It caps nothing (for our pair the loss is 0.6081 and the weight is $\sigma(-0.14) + \epsilon/(1-2\epsilon) = 0.5901$, never 0); it trusts that flips are a minority. On IMDb sentiment with 40% of labels flipped, the authors report mean reward 0.99 for rDPO versus 0.88 for DPO and 0.83 for cDPO after 1,000 steps. In TRL, rDPO is `loss_type="robust"` with `label_smoothing` as $\epsilon$; the default sigmoid loss in current TRL ignores `label_smoothing`, so cDPO is a two-line custom loss.

**Animation: DPO, cDPO and rDPO loss versus margin**
1. epsilon = 0.1. cDPO bottoms out at m = ln 9 = 2.2 and rises after it, so it stops widening the gap. rDPO keeps falling, below zero, so it keeps pushing.
2. epsilon = 0.25: cDPO's minimum moves in to ln 3 = 1.1, a less confident target. rDPO's slope steepens: it pushes harder on every label it is given.
3. epsilon = 0: both reduce to plain DPO, which never stops rewarding a wider margin.

**Quiz:** With IPO at $\tau = 0.25$ in the two-answer toy, what probability does the policy converge to on $y_1$?
A. 50%, the reference
B. About 73%
C. About 88%
D. 100%

*Answer:* C. About 88%. The target gap is $1/(2\tau) = 2$, so $\pi(y_1) = \sigma(2) \approx 0.881$. Smaller $\tau$ means a bigger target gap and a more confident policy, but never fully deterministic.

**Quiz:** Why does DPO's regularization fail on a pair that appears once in the data?
A. Because DPO forgets to load the reference model
B. Because the empirical preference for that pair is 1, and fitting probability 1 with a sigmoid needs an unbounded log-ratio gap regardless of beta
C. Because beta is too large by default
D. Because the gradient weight grows as the margin grows

*Answer:* B. Because the empirical preference for that pair is 1, and fitting probability 1 with a sigmoid needs an unbounded log-ratio gap regardless of beta. One label means the observed preference is 1. The logistic loss can always be lowered further by widening the gap, so the optimum sits at infinity and beta only changes the speed. The weight actually shrinks with the margin; that slows drift but never stops it.

**Quiz:** You train with cDPO at $\epsilon = 0.1$, $\beta = 0.1$, and a pair already has margin 3. What does its gradient do?
A. It pushes the margin back down toward ln 9, about 2.2
B. Nothing: the loss is already near 0
C. It keeps widening the margin, but more slowly than DPO
D. It flips the label of that pair

*Answer:* A. It pushes the margin back down toward ln 9, about 2.2. cDPO's weight is $(1-\epsilon) - \sigma(m) = 0.9 - 0.9526 = -0.0526$: negative, so the update shrinks the gap toward the target where $\sigma(m) = 0.9$. Plain DPO's weight there would be 0.0474, still widening. rDPO would push harder still.

## Lesson 5: KTO: aligning with thumbs up and thumbs down, no pairs

DPO and IPO need **pairs**: two answers to the same prompt plus a judgment of which is better. Much real feedback is not like that; it is a single answer marked good or bad. **KTO** (Kahneman-Tversky Optimization, Ethayarajh et al., 2024), named after the psychologists Daniel Kahneman and Amos Tversky, learns from that binary signal and, the authors report, matches or beats preference-based methods at scales from 1B to 30B parameters.

The idea comes from their prospect theory (1979): people judge an outcome relative to a **reference point**, and losses loom larger than equal gains. KTO uses the same implicit reward as DPO without $\beta$, $r_\theta(x,y) = \log \frac{\pi_\theta(y\mid x)}{\pi_{\text{ref}}(y\mid x)}$, and asks a different question: is this answer's reward above or below a reference point $z_0$?

$$
\mathcal{L}_{\text{KTO}} = \mathbb{E}_{x,y}\big[\lambda_y - v(x,y)\big], \quad v(x,y) = \begin{cases} \lambda_D\, \sigma\big(\beta (r_\theta(x,y) - z_0)\big) & y \text{ desirable} \\ \lambda_U\, \sigma\big(\beta (z_0 - r_\theta(x,y))\big) & y \text{ undesirable} \end{cases}
$$
*KTO paper Eq. 8. lambda_y is lambda_D for a desirable example and lambda_U for an undesirable one; they weight the two kinds.*

In words: a desirable answer's value is $\lambda_D$ times the sigmoid of $\beta$ times how far its reward sits **above** $z_0$; an undesirable answer's value is $\lambda_U$ times the sigmoid of $\beta$ times how far it sits **below**. The loss is $\lambda_y$ minus the value, so it falls toward 0 as each answer lands on its proper side of $z_0$. The sigmoid stands in for prospect theory's value curve: steep near the reference point, flat far from it.

The reference point is meant to be $z_0 = \mathrm{KL}(\pi_\theta \| \pi_{\text{ref}})$, how far the policy has moved overall. Sampling from the policy to measure that is slow, so KTO uses a cheap, biased estimate: within a **microbatch** of $m$ examples (the small group processed together in one forward pass), pair each prompt with the **next example's** output, average those log-ratios, and clamp at 0. It is not backpropagated (it is treated as a constant, so no gradient flows through it); it only sets where the loss saturates.

$$
\hat z_0 = \max\Big(0,\; \frac{1}{m} \sum_{i=1}^{m} \log \frac{\pi_\theta(y_j\mid x_i)}{\pi_{\text{ref}}(y_j\mid x_i)}\Big), \quad j = (i \bmod m) + 1
$$
*In words: z0 hat is the average, over the microbatch, of the policy-to-reference log-ratio of each prompt x_i paired with the next example's output y_j (the last prompt wraps to the first output), floored at 0.*

**Animation: Estimating the KTO reference point in a microbatch of 4**
1. Four unpaired examples. D marks a desirable output, U an undesirable one. Each prompt has exactly one answer; no pairs anywhere.
2. Shift outputs by one: x1 with y2, x2 with y3, and so on. Mismatched pairs avoid outputs that were hand-picked as canonically good or bad, which have unusually large rewards.
3. Policy-vs-reference log-ratios on the mismatched pairs: 0.3, -0.1, 0.5, 0.1. Mean 0.2, clamp at 0 leaves it: z0 = 0.2.
4. Each example's own log-ratio is compared to z0 = 0.2. y1 (1.0) and y2 (-0.5) are on the right side; y3 (0.1) is a desirable output below z0, and y4 (0.6) is an undesirable output above it.

Per-example losses with $\lambda_D = \lambda_U = 1$. We use $\beta = 1$ first so the differences are easy to see; the paper's default is $\beta = 0.1$.

**Animation: KTO loss per example (z0 = 0.2, lambdas = 1)**
1. beta = 1: losses 0.31, 0.3318, 0.525, 0.5987. The two examples on the wrong side of z0 (y3, y4) carry the largest loss and the largest gradient.
2. beta = 0.1 (default): 0.48, 0.4825, 0.5025, 0.51. Same ordering, but every example sits near the middle of the sigmoid, where it is steep and nothing is saturated yet.

**Animation: KTO loss as a function of an example's log-ratio**
1. Desirable outputs want r above z0, undesirable ones below it. Far from z0 each curve flattens: the loss saturates and that example stops pulling. That includes examples far on the wrong side: KTO effectively ignores them, which the authors argue makes it robust to mislabeled data, at the cost of ignoring hard examples.
2. If the policy drifts everywhere, z0 rises (here to 2). A desirable output must now beat the overall drift, not just the reference, so blunt across-the-board increases earn nothing.
3. beta = 0.1: very gentle slopes. The KTO paper ties beta to risk aversion and recommends 0.1 as a default, with smaller values when the model was already fine-tuned on the same data.

The $\lambda$ weights handle class imbalance. The paper recommends choosing them so that $\frac{\lambda_D n_D}{\lambda_U n_U} \in [1, \frac{3}{2}]$, where $n_D$ and $n_U$ count desirable and undesirable examples: the desirable side's total weight $\lambda_D n_D$ should equal the undesirable side's or exceed it by up to half. With one desirable example for every 10 undesirable ones, set $\lambda_U = 1$ and $\lambda_D$ between 10 and 15. The authors also find KTO wants a learning rate 2x to 10x higher than DPO, since its rewards are smaller in magnitude, and a microbatch of at least 2 so $z_0$ can be estimated.

> **key:** KTO keeps DPO's implicit reward and reference model but drops pairing: each example is scored against a shared reference point (the estimated KL drift) instead of against a sibling answer. That lets it train on binary feedback, and on imbalanced data via $\lambda_D, \lambda_U$.

> **warn:** Turning a pair into one desirable and one undesirable example, as the paper does to compare against DPO, is described by its authors as a naive assumption: a chosen answer is only better than its sibling, not necessarily good.

**Quiz:** Your feedback log has 2,000 thumbs-up and 20,000 thumbs-down responses. Following the KTO paper's guidance with $\lambda_U = 1$, which $\lambda_D$ is in range?
A. 0.1, to down-weight the rare class
B. 1, the default
C. 12
D. 30

*Answer:* C. 12. The ratio $\lambda_D n_D / (\lambda_U n_U)$ should land in [1, 1.5]. With $n_D/n_U = 0.1$, $\lambda_D$ must be between 10 and 15, so 12 fits. Leaving it at 1 lets the undesirable class dominate the gradient.

**Quiz:** Why does KTO estimate $z_0$ from mismatched (prompt, other example's output) pairs instead of each example's own output?
A. Because own outputs are usually chosen to be clearly good or bad, so their rewards are unrepresentatively large
B. Because mismatched pairs need no forward pass
C. Because the own output's log-ratio is always zero
D. Because it makes the estimate unbiased

*Answer:* A. Because own outputs are usually chosen to be clearly good or bad, so their rewards are unrepresentatively large. The paper says matched outputs have often been deliberately picked as canonically good or bad, giving high-magnitude rewards that would skew the reference point. The mismatched estimate still costs an extra forward pass and is explicitly biased (clamping adds upward bias), but it is cheap and stable.

## Lesson 6: ORPO and SimPO: dropping the reference model

Every method so far keeps a frozen reference model: DPO, IPO and KTO all need $\pi_{\text{ref}}$ log-probs for every response. That is a second copy of the model in memory, or an extra precomputation pass. SimPO's authors measured that removing it cut run time by roughly 20% and GPU memory by about 10% versus a vanilla DPO implementation.

> **tip:** TRL's `DPOTrainer` can also precompute reference log-probs once with `precompute_ref_log_probs=True`, which pays the reference cost up front instead of on every step. With LoRA, the reference is the base model with the adapter turned off: an extra forward pass, no second copy. Reference-free methods remove it entirely.

**ORPO** (Odds Ratio Preference Optimization, Hong et al., 2024) starts from an observation about SFT. Fine-tuning OPT-350M (Meta's Open Pre-trained Transformer with 350 million parameters) on only the chosen answers from Anthropic HH (Anthropic's helpful and harmless dataset of human preference pairs), they saw the log-probs of the **rejected** answers rise right along with the chosen ones: cross-entropy never penalizes unwanted outputs. ORPO adds a penalty to the SFT loss so one stage does both jobs, starting from the base model with no separate SFT stage and no reference model.

$$
\mathcal{L}_{\text{ORPO}} = \mathcal{L}_{\text{SFT}} + \lambda\, \mathcal{L}_{\text{OR}}, \quad \mathcal{L}_{\text{OR}} = -\log \sigma\Big(\log \frac{\text{odds}_\theta(y_w\mid x)}{\text{odds}_\theta(y_l\mid x)}\Big), \quad \text{odds}_\theta(y\mid x) = \frac{P_\theta(y\mid x)}{1 - P_\theta(y\mid x)}
$$
*ORPO paper Eqs. 4 to 7. In words: the SFT loss plus lambda times minus log sigmoid of the log of chosen odds over rejected odds, with odds equal to P over 1 minus P. P is the exponential of the average per-token log-prob.*

The **odds** of an event with probability $P$ is $\frac{P}{1-P}$: how many times more likely it is to happen than not. Here $P_\theta(y\mid x)$ is not the sequence probability: ORPO defines its log as the **average** per-token log-prob (paper Eq. 3), so $P$ is the geometric mean of the token probabilities. That keeps it comparable across lengths and well away from 0.

Worked numbers: chosen average token log-prob -0.5 gives $P = 0.6065$ and odds 1.5415; rejected -0.9 gives $P = 0.4066$ and odds 0.6851. The log odds ratio is $0.4328 - (-0.3782) = 0.8109$, so $\mathcal{L}_{\text{OR}} = -\log\sigma(0.8109) = 0.3677$. With the chosen answer's **negative log-likelihood** (NLL, the SFT loss: minus its average token log-prob) of 0.5 and $\lambda = 0.1$, the total is $0.5 + 0.0368 = 0.5368$. The paper used $\lambda$ between 0.1 and 0.25 depending on the model.

Why odds and not the plain probability ratio $P(y_w)/P(y_l)$ that DPO-style losses use (after subtracting the reference's ratio)? The paper's argument (Section 7.1) is about scale: the log-sigmoid loss falls as its input grows, and for the same two probabilities the log odds ratio is larger, so a probability ratio needs a more extreme contrast to reach the same loss. One way to see it: a log probability ratio is capped at $-\log P(y_l)$, because $\log P(y_w)$ can never exceed 0, so a large one needs $P(y_l)$ near 0. A log odds ratio has no such cap: it keeps growing as $P(y_w)$ approaches 1, which the SFT term is already doing. So with the SFT term, a probability ratio drives rejected answers to extreme low likelihood. With the numbers above, the log probability ratio is $-0.5 - (-0.9) = 0.4$ (loss 0.5130 through the same log-sigmoid) versus a log odds ratio of 0.8109 (loss 0.3677).

**Animation: Rejected P needed to bring the ratio loss to 0.0486**
1. Target input 3 (loss 0.0486), chosen P = 0.6065. The probability ratio needs rejected P down to 0.0302; the odds ratio is satisfied at 0.0713. Our illustration with this lesson's numbers, no beta scaling.
2. The SFT term raises chosen P to 0.9. The probability ratio still demands rejected P = 0.0448; the odds ratio now needs only 0.3094. Raising the chosen answer did most of the work.

The paper's ablation (Appendix B) shows the same thing in training on UltraFeedback: with the probability ratio, the rejected responses' log-probs dropped below $-4$ quickly, while with the odds ratio that happened only after the model had overfit.

**SimPO** (Simple Preference Optimization, Meng et al., 2024) attacks a different mismatch. DPO's reward is a log-ratio to the reference, but generation is guided by the policy's own likelihood. The authors found that after DPO training only about 50% of training triples (prompt, chosen, rejected) had the chosen answer ranked above the rejected one by average log-likelihood. SimPO makes the reward the policy's **average** token log-prob, scaled by $\beta$, and asks it to win by a **target margin** $\gamma$.

$$
\mathcal{L}_{\text{SimPO}} = -\,\mathbb{E}\Big[\log \sigma\Big(\frac{\beta}{|y_w|} \log \pi_\theta(y_w\mid x) - \frac{\beta}{|y_l|} \log \pi_\theta(y_l\mid x) - \gamma\Big)\Big]
$$
*SimPO paper Eq. 6. In words: minus log sigmoid of beta times the chosen answer's average token log-prob, minus the same for the rejected answer, minus the margin gamma. |y| is the response length in tokens.*

Why average instead of sum? Summed log-probs fall with length, so they penalize long answers. Take a 120-token chosen answer averaging -0.8 nats per token and a 40-token rejected one averaging -1.1.

**Animation: Summed versus length-normalized scores for one pair**
1. Summed negative log-likelihood: 96 versus 44 nats (lower is more likely). By total probability the short rejected answer looks far better.
2. Per-token average: 0.8 versus 1.1 nats. Normalized, the chosen answer is the more fluent one, matching the label.
3. SimPO rewards with beta = 2.5 are 2.5 x (-0.8) = -2.0 and 2.5 x (-1.1) = -2.75 (shown as magnitudes). Gap 0.75, then gamma is subtracted.

With $\beta = 2.5$ and $\gamma = 1.0$ (the paper suggests $\beta$ of 2.0 to 2.5 and $\gamma$ of 0.5 to 1.5) the logit is $0.75 - 1.0 = -0.25$ and the loss is 0.8259. Although the chosen answer already ranks first, it does not clear the margin, so SimPO keeps pushing. With $\gamma = 0$ the same pair would score a loss of 0.3869. The paper found that win rate first rises then falls as $\gamma$ grows: too large a margin degrades generation.

**Animation: What each loss needs (1 = yes)**
1. DPO and IPO: the same inputs (pairs plus reference), different loss shape: logistic versus squared regression to a target gap.
2. KTO keeps the reference but drops pairing: unpaired good or bad examples are enough.
3. ORPO and SimPO drop the reference model. ORPO folds in the SFT loss so alignment happens in one stage; SimPO uses a length-normalized reward plus a margin.

> **warn:** "Reference-free" also means there is no explicit KL anchor to the starting model. ORPO's SFT term and SimPO's length normalization and margin are what keep these losses from degenerating, and the SimPO authors stress that hyperparameter tuning matters for every **offline** method (one that trains on a fixed dataset instead of sampling new answers from the policy), DPO included.

**Quiz:** For the SimPO pair above ($\beta = 2.0$, $\gamma = 0.5$), what is the logit inside the sigmoid?
A. -0.25
B. 0.1
C. 0.6
D. 52

*Answer:* B. 0.1. Rewards are 2.0 x (-0.8) = -1.6 and 2.0 x (-1.1) = -2.2. Gap 0.6, minus $\gamma = 0.5$, gives 0.1 (loss 0.6444). 52 nats is the summed gap without length normalization (and before beta), the quantity SimPO avoids.

**Quiz:** A team must align a 7B base model on one GPU with tight memory and has paired preference data but no SFT checkpoint yet. Which method fits best?
A. DPO, because it is the most widely used
B. KTO, because it needs no pairs
C. ORPO, because it trains from the base model in one stage with no reference model
D. IPO, because it regularizes better

*Answer:* C. ORPO, because it trains from the base model in one stage with no reference model. ORPO combines the SFT loss with the odds-ratio penalty and trains from the base model in one stage, with no reference model, so the missing SFT checkpoint is what decides it. DPO and IPO assume an SFT model to serve as the reference, and KTO skips SFT only when the base model is already good enough. Memory alone would not rule DPO out: with low-rank adapters, its reference is the base model with the adapter turned off.

## Lesson 7: Failure modes, fixes, and DPO in production recipes

Back to a fact from lesson 2: the DPO loss sees only the **difference** between the chosen and rejected log-ratios. Nothing in it says the chosen answer must become more likely. Pal et al. (2024, the Smaug paper) show the loss can be lowered while the chosen answer's likelihood falls below the reference, as long as the rejected one falls faster. This pattern is now often called **likelihood displacement**. Their fix is **DPO-Positive (DPOP)**; Smaug is the name of the models they trained with it.

**Predict:** With $\beta = 0.3$, which state has lower DPO loss: (a) chosen log-ratio -2, rejected -8 (both less likely than before), or (b) chosen +1, rejected -1?

*Answer:* **(a)**. Its margin is 0.3 x 6 = 1.8 (loss 0.153) versus 0.3 x 2 = 0.6 (loss 0.4375) for (b). DPO happily prefers a model that made its good answer **less** likely, because the gap is wider.

**Animation: DPO versus DPOP on two training states (beta 0.3)**
1. Plain DPO loss: 0.153 for (a) and 0.4375 for (b). Gradient descent moves toward state (a), where the preferred answer lost likelihood.
2. DPOP adds a penalty of lambda x max(0, log ref/policy on y_w) inside the logit. With lambda = 50 (the paper's setting) state (a) costs 28.2 while (b) is unchanged at 0.4375.

$$
\mathcal{L}_{\text{DPOP}} = -\,\mathbb{E}\Big[\log \sigma\Big(\beta\Big(\log \frac{\pi_\theta(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)} - \log \frac{\pi_\theta(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)} - \lambda \max\Big(0, \log \frac{\pi_{\text{ref}}(y_w\mid x)}{\pi_\theta(y_w\mid x)}\Big)\Big)\Big)\Big]
$$
*DPO-Positive (Smaug paper Eq. 3). In words: inside the logit, subtract lambda times how far the chosen answer's log-prob has fallen below the reference's. The penalty is zero while the chosen answer stays at least as likely as under the reference.*

The Smaug paper pinpoints when this bites: pairs with a small **edit distance** (few token positions differ), like "2+2=4" versus "2+2=5". Tokens before the difference cancel, and the differing token gets the intended push, "4" up and "5" down. The surprise is the tokens **after** it. Our Paris and Lyon pair from lesson 2 is exactly this shape (that figure held the chosen period fixed for simplicity; the mechanism below says it would fall too).

At a later position both answers continue with the same token, say ".", but after different contexts ("=4" versus "=5"). Simplify as the paper does: the next-token logits are one shared vector with a softmax on top, plus a fixed offset from each context. The gradient of $\log p(\text{.})$ with respect to logit $j$ is (1 if $j$ is ".") minus $s_j$, the softmax probability of $j$. DPO raises $\log p_w(\text{.})$ and lowers $\log p_l(\text{.})$, so the 1s cancel and the push on logit $j$ is $s^l_j - s^w_j$. After SFT, "." is more likely after the correct "=4" than after "=5", so the push on the "." logit is negative: DPO lowers the correct continuation.

**Animation: Toy: next-token probabilities after '=4' and '=5'**
1. Before the step. After the correct answer, '.' has 73.61%; after the wrong one, 40.18%. Simplified model: shared logits plus a fixed context offset.
2. Push on each shared logit = s(after =5) minus s(after =4): -0.3344 for '.', +0.1647 and +0.1697 for the others. Applying it (unit step) lowers '.' in both contexts.
3. The chosen answer's '.' fell from 73.61% to 62.83% (log-prob -0.306 to -0.465). DPO is satisfied, since the rejected '.' fell further in log terms, but the good answer got less likely.

The paper measured this on MetaMath math pairs (step-by-step solutions to grade-school math problems, a correct and an incorrect one per prompt): the average log-prob of chosen-answer tokens after the first difference was $-0.37$ under the reference, $-0.26$ after DPOP, and $-1.82$ after DPO.

A second failure is **length exploitation**. Park et al. (2024) found that preference datasets show only a small bias toward longer answers (Anthropic HH: 79.6 versus 75.7 tokens mean for preferred versus dispreferred), yet unregularized DPO models produced answers about twice as long on average, far outside the data. Their fix adds $\alpha(|y_w| - |y_l|)$ to the DPO logit, with $\alpha$ a tuned strength and $|y|$ the length in tokens, so a longer chosen answer needs less implicit reward to count as a win. SimPO's length normalization from lesson 6 targets the same bias.

> **warn:** Watch the logged implicit rewards, not just the loss. TRL logs `rewards/chosen`, `rewards/rejected`, `rewards/margins` and `rewards/accuracies`. A rising margin with `rewards/chosen` steadily going negative is the likelihood-displacement pattern above, and growing output length is the second warning sign.

How is DPO used in a frontier recipe? The Llama 3 paper (2024) aligns its models in several rounds, each being SFT then DPO. The team says they also explored on-policy algorithms such as PPO but found DPO needed less compute for large models and performed better, especially on instruction following. Their DPO details: $\beta = 0.1$; preference data mostly from the latest batches collected with the best models of the previous round, so it stays close to the policy being trained; and two changes to the loss.

**Animation: Llama 3 post-training rounds (schematic)**
1. Round 1: collect human preferences, train a reward model (used for rejection sampling to pick the best of K samples as SFT data), then SFT and DPO. Schematic: block lengths are not real durations.
2. Round 2: new preferences are sampled from the best round-1 models, so DPO trains on data close to the current policy. This is how an offline method gets some of the benefit of on-policy RL.

The two loss changes map directly onto this lesson's failure modes:

1. **Mask formatting tokens** (headers, termination tokens) in both chosen and rejected answers. Tokens common to both get pushed up and down at once; the team saw tail repetition and abrupt end-of-turn tokens without this mask.
2. **Add an NLL term** with coefficient 0.2 on the chosen sequences, citing the DPOP paper among others, to keep formatting and stop the chosen log-prob from falling.

> **key:** Choosing among the variants: DPO is the default for paired data with an SFT model. Use IPO-style or early-stopped training when labels are near-deterministic and you need to stay close to the reference; KTO when feedback is unpaired or imbalanced; ORPO or SimPO when a reference model is too costly. Whatever you choose, keep the chosen likelihood and output length under watch. Lesson 8 asks the question that comes first: offline pairs at all, or on-policy data?

**Quiz:** During DPO training your margin and reward accuracy climb steadily, but `rewards/chosen` keeps getting more negative and outputs drift toward degenerate repetitions. Which change most directly targets the cause?
A. Lower beta so the model can move further from the reference
B. Add a term that keeps the chosen log-prob up, such as DPOP's penalty or an NLL loss on chosen answers
C. Train more epochs so the margin saturates
D. Remove the reference model to save memory

*Answer:* B. Add a term that keeps the chosen log-prob up, such as DPOP's penalty or an NLL loss on chosen answers. The pattern is likelihood displacement: the gap widens because both answers fall. DPOP's hinge penalty and Llama 3's NLL term (coefficient 0.2) both directly penalize a falling chosen log-prob. Lowering beta or training longer lets drift continue.

**Quiz:** Why might DPO on preference data collected from an old model work worse than DPO on fresh pairs sampled from the current best model?
A. The implicit reward is only trained on responses near the data, so pairs far from the current policy say little about what it actually generates
B. DPO cannot read old data formats
C. Old data always has longer answers
D. Fresh data removes the need for a reference model

*Answer:* A. The implicit reward is only trained on responses near the data, so pairs far from the current policy say little about what it actually generates. DPO is offline: it only shapes probabilities on the responses in the dataset. If those come from a different distribution than the policy, much of what the policy generates is never scored. Llama 3 collected each round's data with the best recent models for this reason, so the training data better matches the policy being optimized. Lesson 8 shows how far this coverage problem goes.

## Lesson 8: Offline or on-policy: online DPO, and when RL still wins

Start with the smallest possible case, from Xu et al. (2024). There are three answers. The reference gives $y_1$ and $y_2$ 50% each and $y_3$ 0%. The data holds a single pair: $y_1$ beats $y_2$. The DPO loss only looks at $y_1$ and $y_2$, and it reaches its minimum whenever $\pi(y_2) = 0$. So the policy (0.1, 0, 0.9), which puts 90% on an answer nobody ever labeled, is a perfect DPO solution.

**Animation: Xu et al.'s three-answer counterexample**
1. Reference policy: 50%, 50%, 0%. Data: one comparison, y1 beats y2.
2. A minimum of the DPO loss: 10%, 0%, 90%. Nothing in the loss mentions y3, so nothing stops mass from flowing to it.
3. PPO's optimum puts all mass on y1 and y2 and none on y3 (Xu et al. show 100%, 0%, 0% for a reward that separates y1 and y2 strongly). The closed form from lesson 1 multiplies by the reference probability, and the reference gives y3 zero, so PPO cannot put mass there.

Their theorem generalizes this: every policy PPO can reach also minimizes the DPO loss, but not the reverse. The cause is coverage. DPO is **offline**: it trains on a fixed dataset collected before training. It is also **off-policy**: the answers were written by other models (UltraFeedback's came from a pool of models), not by the policy being trained, and even data sampled from the SFT model drifts off-policy as training moves the model. An **on-policy** method samples answers from the current policy; an **online** method also labels them during training. PPO does both, so its reward and KL penalty are applied to what the policy actually generates. In Xu et al.'s small synthetic test, DPO raised the probability of one unlabeled response from 0.11 to 0.23.

Tajwar et al. (2024) sort methods along two axes: **on-policy sampling**, and a **negative gradient**, a loss term that explicitly pushes down the likelihood of specific bad responses. DPO has a negative gradient but no on-policy sampling. Across bandit, synthetic and full LLM tasks, both ingredients beat pure maximum likelihood on chosen answers, and they help each other. They matter most when the best answers lie where the reference puts little probability. The paper calls such methods **mode-seeking**: like the reverse KL, they move probability onto a few high-reward answers fast, while maximum likelihood is **mode-covering**, spreading mass over every answer it is shown.

**Animation: Tajwar et al.'s grouping (1 = yes)**
1. Online RL methods have both: they sample from the current policy, and a below-baseline reward pushes a sampled answer down.
2. DPO and IPO push the rejected answer down but never sample, so they only shape probability on answers in the dataset.
3. Pure likelihood methods have neither, and moved probability toward high-reward answers least effectively. Online best-of-N and ReST (sample, keep the best answers, fine-tune on them, repeat) sample but only ever pull up.

Head to head, tuned PPO can win clearly. Xu et al. compared DPO and PPO on dialogue (Anthropic HH, SafeRLHF) and code (APPS, CodeContests) and report PPO ahead in all cases. On CodeContests, with Code Llama 34B and the 10@1k metric (sample 1,000 programs, submit 10 to the hidden tests), PPO solved 22.4% of test problems, the SFT model 15.2%, iterative DPO 3.2% and DPO 0.0%: the DPO model emitted meaningless code. Their PPO needed three things: advantage normalization, large batches, and a reference model updated as an exponential moving average.

**Animation: CodeContests test pass rate, 10@1k (Xu et al. 2024)**
1. SFT starting point, Code Llama 34B: 15.2%.
2. Offline DPO collapsed to 0.0%, and iterative DPO reached 3.2%, both below SFT. Code has a hard right-or-wrong signal that offline pairs cover poorly.
3. PPO with the tuned recipe: 22.4%, above SFT. One study and one task: on easier chat data the gaps were far smaller.

PPO is not the only online option. Ahmadian et al. (2024) drop PPO's value network and use **RLOO** (REINFORCE Leave-One-Out): sample $k$ answers per prompt and use the average reward of the other $k-1$ as each answer's baseline. Their win rates on TL;DR summarization (judged by GPT-4 against reference summaries) were 77.9% for RLOO with $k = 4$, 67.6% for PPO and 66.6% for DPO. These two studies disagree about PPO, which shows how much tuning matters, but both find a well-run online method ahead of offline DPO. Not every team agrees: Llama 3 (lesson 7) and Tulu 3 (below) found DPO as good as their PPO at far lower cost. A fair reading of the evidence: on-policy data matters most when the best answers are far from what the reference already produces or the task has a hard pass or fail signal like code. **GRPO** (Group Relative Policy Optimization), used in reasoning-model training, builds on the same group-baseline idea (the grpo-rlvr course, not a prerequisite here, covers it).

$$
\nabla J \approx \frac{1}{k}\sum_{i=1}^{k}\Big[R(y^{(i)},x) - \frac{1}{k-1}\sum_{j\ne i} R(y^{(j)},x)\Big]\nabla \log \pi(y^{(i)}\mid x)
$$
*RLOO (Ahmadian et al. 2024, from Kool et al. 2019). In words: each of k sampled answers is pushed up or down by how much its reward beats the mean of the other k minus 1.*

You can keep DPO's loss and still go online. **Online AI Feedback** (OAIF, Guo et al., 2024) samples two answers from the current policy at every step, asks an LLM annotator which is better, and applies the DPO loss to that fresh pair. With PaLM 2-XS as the policy and PaLM 2-L as the annotator, human raters preferred the online versions of DPO, IPO and SLiC (a hinge-loss relative of DPO) over their offline versions about 66% of the time on average. Because the annotator is just prompted, it is steerable: asking it to prefer short answers cut the average length from about 120 to about 40 tokens.

**Animation: One step of online DPO**
1. Take a prompt and sample two answers from the current policy (temperature 0.9 in the OAIF paper), so the pair is on-policy.
2. The annotator, an LLM prompted to compare (or a reward model, as in TRL's example), labels which is preferred. Fresh labels make it online.
3. The ordinary DPO loss on that pair updates the policy; the next step samples from the updated model.
4. Repeat every step. The cost DPO avoided returns: generation and a judge call per step, plus the judge in memory or behind an API.

```
# Not run here: needs generation plus a reward model at every step.
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoModelForSequenceClassification, AutoTokenizer
from trl.experimental.online_dpo import OnlineDPOConfig, OnlineDPOTrainer

model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2-0.5B-Instruct")
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen2-0.5B-Instruct")
reward_model = AutoModelForSequenceClassification.from_pretrained(
    "trl-lib/Qwen2-0.5B-Reward", num_labels=1)
train_dataset = load_dataset("trl-lib/ultrafeedback-prompt", split="train")  # prompts only
trainer = OnlineDPOTrainer(model=model, reward_funcs=reward_model,
                           args=OnlineDPOConfig(output_dir="Qwen2-0.5B-OnlineDPO"),
                           processing_class=tokenizer, train_dataset=train_dataset)
trainer.train()
```
*TRL's quick-start for online DPO, copied from its documentation (the trainer lives in trl.experimental). Not run here: the docs report about one hour on 8 GPUs. It takes prompts only and labels sampled pairs with the reward model.*

The middle ground is **iterative** DPO: train offline, sample new pairs from the improved model, label them, repeat. Llama 3's rounds in lesson 7 are this pattern. Tulu 3 (2024) is a recent open recipe: its preference data mixes off-policy answers from a pool of 22 models with on-policy answers from its own SFT models, judged by GPT-4o, and it trains with **length-normalized DPO**, which divides each log-ratio by the response length in tokens.

$$
\mathcal{L}_{\text{DPO-norm}} = -\,\mathbb{E}\Big[\log\sigma\Big(\frac{\beta}{|y_w|}\log\frac{\pi_\theta(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)} - \frac{\beta}{|y_l|}\log\frac{\pi_\theta(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)}\Big)\Big]
$$
*Tulu 3 Eq. 6. In words: DPO with each answer's log-ratio divided by its length. Unlike SimPO it keeps the reference model. Tulu 3 used beta = 5, one epoch.*

In Tulu 3's ablation on UltraFeedback, the SFT start averaged 55.7 across its benchmarks, SimPO 51.8 to 52.9, plain DPO 55.2, PPO 54.5 to 55.5, and length-normalized DPO 57.3 at its best setting. A later controlled comparison found PPO close to DPO but about 28 hours on two nodes versus about 4 hours on one, so the team kept DPO for preference tuning and used PPO for RL with verifiable rewards.

**Animation: Choosing a preference-tuning setup**
1. Offline DPO: policy and reference only (1 if reference log-probs are precomputed), no sampling, no labeler. Cheapest, but blind to what the policy generates.
2. Iterative DPO: sampling and labeling happen between rounds, not inside the training loop. Data is on-policy as of the start of each round: on-policy per round, but not online.
3. Online DPO and RLOO: generation every step plus a judge or reward model. PPO adds a value network, four models in all.
4. Rule of thumb from the evidence: if the best answers are far from what the reference already produces, or the task has a hard pass or fail signal like code, budget for on-policy data.

> **key:** DPO is a strong, cheap offline baseline, not a strict upgrade over RL. Its blind spot is everything the policy generates that the pairs never covered. Fresh on-policy pairs, whether per round (iterative) or per step (online), close much of the gap; tuned on-policy RL still wins in some settings.

**Quiz:** A team runs offline DPO on pairs collected from GPT-4 and a few open models. Training accuracy hits 100%, but the model's own outputs got worse. Which change most directly targets the cause?
A. Increase beta so the policy stays closer to the reference
B. Switch to SimPO to drop the reference model
C. Sample pairs from the current policy, label them with a judge, and train again in rounds or online
D. Train for more epochs until the margin saturates

*Answer:* C. Sample pairs from the current policy, label them with a judge, and train again in rounds or online. The pairs describe other models' answers, so the loss says little about what this policy generates (the coverage problem). On-policy pairs, per round as in Llama 3 or per step as in OAIF, put the training signal where the policy actually puts probability. A larger beta slows drift but does not cover new outputs.

**Quiz:** In Tajwar et al.'s terms, what does DPO have and lack?
A. Has on-policy sampling, lacks a negative gradient
B. Has both
C. Has neither
D. Has a negative gradient, lacks on-policy sampling

*Answer:* D. Has a negative gradient, lacks on-policy sampling. DPO explicitly pushes down the rejected answer's likelihood (a negative gradient) but trains on a fixed dataset, never sampling from the current policy. PPO and REINFORCE have both; SFT on chosen answers has neither.

**Quiz:** Why can a policy that puts 90% on a never-labeled answer still minimize the DPO loss in Xu et al.'s example?
A. Because the DPO loss depends only on the probabilities of the labeled answers, so unlabeled ones are unconstrained
B. Because beta is too small
C. Because the reference model is wrong
D. Because DPO adds a length penalty

*Answer:* A. Because the DPO loss depends only on the probabilities of the labeled answers, so unlabeled ones are unconstrained. With one pair, the loss depends only on $\pi(y_1)$ and $\pi(y_2)$; it is minimized once $\pi(y_2) = 0$, wherever the rest of the mass goes. PPO's optimum multiplies by the reference probability, which is 0 for $y_3$.

## Sources

- [Rafailov et al. 2023, Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://arxiv.org/abs/2305.18290)
- [Azar et al. 2023, A General Theoretical Paradigm to Understand Learning from Human Preferences (IPO)](https://arxiv.org/abs/2310.12036)
- [Ethayarajh et al. 2024, KTO: Model Alignment as Prospect Theoretic Optimization](https://arxiv.org/abs/2402.01306)
- [Hong et al. 2024, ORPO: Monolithic Preference Optimization without Reference Model](https://arxiv.org/abs/2403.07691)
- [Meng et al. 2024, SimPO: Simple Preference Optimization with a Reference-Free Reward](https://arxiv.org/abs/2405.14734)
- [Pal et al. 2024, Smaug: Fixing Failure Modes of Preference Optimisation with DPO-Positive](https://arxiv.org/abs/2402.13228)
- [Park et al. 2024, Disentangling Length from Quality in Direct Preference Optimization](https://arxiv.org/abs/2403.19159)
- [Llama Team 2024, The Llama 3 Herd of Models (Section 4.1.4, DPO)](https://arxiv.org/abs/2407.21783)
- [Hugging Face TRL, DPO Trainer documentation](https://huggingface.co/docs/trl/dpo_trainer)
- [Tunstall et al. 2023, Zephyr: Direct Distillation of LM Alignment](https://arxiv.org/abs/2310.16944)
- [Cui et al. 2023, UltraFeedback: Boosting Language Models with Scaled AI Feedback](https://arxiv.org/abs/2310.01377)
- [HuggingFaceH4/ultrafeedback_binarized dataset card](https://huggingface.co/datasets/HuggingFaceH4/ultrafeedback_binarized)
- [Dubois et al. 2024, Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators](https://arxiv.org/abs/2404.04475)
- [Li et al. 2024, From Crowdsourced Data to High-Quality Benchmarks: Arena-Hard and BenchBuilder Pipeline](https://arxiv.org/abs/2406.11939)
- [Mitchell 2023, A note on DPO with noisy preferences and relationship to IPO (cDPO)](https://ericmitchell.ai/cdpo.pdf)
- [Chowdhury et al. 2024, Provably Robust DPO: Aligning Language Models with Noisy Feedback](https://arxiv.org/abs/2403.00409)
- [Tajwar et al. 2024, Preference Fine-Tuning of LLMs Should Leverage Suboptimal, On-Policy Data](https://arxiv.org/abs/2404.14367)
- [Xu et al. 2024, Is DPO Superior to PPO for LLM Alignment? A Comprehensive Study](https://arxiv.org/abs/2404.10719)
- [Ahmadian et al. 2024, Back to Basics: Revisiting REINFORCE Style Optimization for Learning from Human Feedback in LLMs](https://arxiv.org/abs/2402.14740)
- [Guo et al. 2024, Direct Language Model Alignment from Online AI Feedback](https://arxiv.org/abs/2402.04792)
- [Hugging Face TRL, Online DPO Trainer documentation](https://huggingface.co/docs/trl/online_dpo_trainer)
- [Lambert et al. 2024, Tulu 3: Pushing Frontiers in Open Language Model Post-Training](https://arxiv.org/abs/2411.15124)
