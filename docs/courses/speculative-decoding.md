# Speculative decoding: draft fast, verify in one pass, lose nothing

Why decoding is memory bound, how a cheap draft plus one target pass keeps the target's exact distribution, the speedup math, a working implementation, Medusa, EAGLE, self-speculation, and serving at scale.

Inference and serving · Core · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/speculative-decoding

Why it matters: Speculation attacks the memory-bound decode loop.

Prerequisites: [GPU and inference basics](https://devdump.katkode.com/courses/study-gpu-and-inference-basics.md)

## What you will learn

- Explain why verifying several guessed tokens costs about one decode step at small batch size
- Prove with numbers that min(1, p/q) acceptance plus residual resampling yields exactly the target distribution
- Compute expected tokens per round and walltime speedup from alpha, gamma, the cost ratio c and the measured verify cost
- Implement speculative sampling with KV-cache rollback and test it for exactness and speed
- Explain how Medusa heads, token trees and EAGLE's feature-level drafter raise acceptance
- Compare self-speculative drafts: MTP modules, layer skipping and lookahead decoding
- Predict when speculation helps or hurts a batched server from batch size, context length and gamma

## Lesson 1: Why decoding is slow and why checking guesses is cheap

Recall from GPU and inference basics: generating text runs the model once per new token, and at small batch sizes each of those decode steps is limited by memory bandwidth, not arithmetic. Every step streams all the weights (and the KV cache) from GPU memory to produce a single token per sequence.

Chen et al. (DeepMind) put a number on this ceiling: since all parameters must pass through the chips once per step, *model size divided by total memory bandwidth* is a hard lower bound on time per token for plain autoregressive sampling (one token per forward pass, each new token fed back in as input for the next). In their setup Chinchilla 70B (DeepMind's 70-billion-parameter language model) on 16 TPU v4 chips (Google's machine learning accelerators) took **14.1 ms per token**.

The key observation behind speculative decoding is about *scoring*, not generating. Call the big model whose outputs we want the **target**, and a much smaller, cheaper model that proposes guesses the **draft** model. Given a prefix plus a short guessed continuation of $K$ tokens, one forward pass of the big model returns the next-token distribution at every one of those positions, exactly as it does during training or prefill. Chen et al. argue this costs about the same as producing one token when $K$ is small, because each part of the step stays memory bound:

- **Linear layers**: the weights are read once whether they multiply 1 or 5 token vectors.
- **Attention**: the dominant cost is reading the KV cache, which does not grow with $K$. The $K$ extra query rows do add arithmetic, about $4\,n_{\text{layer}}\,n_{\text{ctx}}\,d$ FLOPs each (the count from GPU and inference basics): 2.15 GFLOP per row for LLaMA-7B at 4,096 tokens of context, against 2.15 GB of cache read once. That is about $K$ FLOPs per byte, far below an A100's ridge of about 153, so for one sequence it is noise. It starts to cost real time once batch x $(K+1)$ rows in the linear layers approach that ridge (lesson 9).
- **All-reduces** between chips: each of the 16 chips holds a slice of every weight matrix, so the chips must exchange and sum their partial results, an operation called an all-reduce that leaves every chip with the total. For a handful of token vectors the messages are tiny, so the time is set by the fixed delay of each exchange (latency bound), not by message size, either way.

**Animation: Five tokens: plain decoding vs one speculative round**
1. Plain decoding: five sequential target steps at 14.1 ms each (Chinchilla 70B timing from Chen et al.) give five tokens in 70.5 ms.
2. Speculative round: a small draft model (1.8 ms per token in Chen et al.) guesses 4 tokens in 7.2 ms. Nothing is output yet; these are only guesses.
3. One target pass scores all 4 guesses plus one extra position, assumed to cost one ordinary step (14.1 ms). The round ends at 21.3 ms and yields between 1 and 5 tokens. Simplified: real verification is slightly slower than one step.
4. If all 5 tokens are kept, that is 4.26 ms per token against 14.1 ms. If the first guess is wrong, the round still gives 1 token, at 21.3 ms instead of 14.1 ms. The payoff depends on how often guesses survive.

This is speculative execution, the CPU trick of doing work before you know it is needed, applied to language models. Two groups published it independently: Leviathan, Kalman and Matias at Google (**speculative decoding**, 2022) and Chen et al. at DeepMind (**speculative sampling**, 2023).

Why not simply use a smaller model? Because it changes the answers. Distillation (training a small student model to imitate the big model's outputs) and quantization (storing the weights in fewer bits, say 8 instead of 16) trade quality for speed: each gives you a different model whose answers can differ. Speculative decoding makes a stronger promise: the tokens you get are distributed **exactly** as if the target had generated them alone. The draft only decides how many target steps you can skip.

> **key:** Decoding is slow because each step moves all the weights to produce one token. Checking $K$ guessed tokens in one target pass moves the weights once, so every accepted guess is a target step you did not pay for.

**Predict:** A draft guesses 4 tokens and the target rejects the very first one. How many tokens does that round output: 0, or at least 1?

*Answer:* At least 1. The verify pass already computed the target's own distribution at the first position, so on a rejection the algorithm samples a replacement token from it (lesson 3 shows exactly which distribution). A round therefore never produces fewer tokens than a plain decode step; the risk is only the wasted draft time.

**Quiz:** Why can the target model score 5 guessed tokens in roughly the time it takes to generate 1 token at batch size 1?
A. The target skips attention for guessed tokens
B. Guessed tokens use a lower precision path
C. The GPU runs 5 separate copies of the model in parallel
D. At small batch the step is memory bound: weights and KV cache are read once either way, and 5 token vectors add little arithmetic

*Answer:* D. At small batch the step is memory bound: weights and KV cache are read once either way, and 5 token vectors add little arithmetic. The cost of a small-batch decode step is dominated by reading weights and KV cache from memory. Multiplying those weights by 5 vectors instead of 1 adds arithmetic the chip has to spare, so latency barely changes (Chen et al.'s argument for linear layers, attention and all-reduces).

**Quiz:** Which claim about speculative decoding is correct?
A. It speeds up decoding by letting a smaller model answer the easy prompts
B. It trades a small amount of quality for latency, like quantization
C. It produces the same output distribution as the target model and only changes how many target passes are needed
D. It only works with greedy decoding

*Answer:* C. It produces the same output distribution as the target model and only changes how many target passes are needed. Both original papers prove the sampled tokens follow the target's distribution for any draft. Quality is unchanged; speed depends on how well the draft guesses. Lesson 3 covers sampling, not just greedy.

## Lesson 2: Draft, verify, keep: the loop with greedy decoding

Start with greedy decoding (temperature 0), where the target always picks its most likely token. Temperature $T$ divides the model's raw scores (logits) before the softmax: $T$ above 1 flattens the distribution, $T$ below 1 sharpens it, and as $T$ goes to 0 all probability lands on the top score, so sampling becomes taking the argmax, the token with the largest probability. Then verification is just a comparison: a guessed token is correct if and only if it equals the target's argmax at that position. One round of the loop with lookahead $\gamma$ (Leviathan's name; Chen calls it $K$) goes like this:

1. **Draft**: run the draft model $\gamma$ times autoregressively to get guesses $x_1, \dots, x_\gamma$.
2. **Score**: run the target once on prefix plus all $\gamma$ guesses. Because attention is causal, position $i$ sees only the prefix and $x_1..x_{i-1}$, so the pass returns $\gamma + 1$ next-token distributions $p_1, \dots, p_{\gamma+1}$.
3. **Verify** left to right: keep guesses while they match the target; stop at the first mismatch.
4. **Fix up**: append the target's own token at the first mismatch, or if every guess matched, a **bonus** token from $p_{\gamma+1}$.

**Animation: Two rounds of speculative decoding with gamma = 4**
1. The engine asks the draft for 4 guesses after the prefix 'the cat'. The draft runs 4 cheap sequential steps.
2. One target forward pass over prefix plus 4 guesses returns 5 distributions: one for each guess position and one extra after 'mat'.
3. Compare: 'sat' and 'on' match, 'a' does not. Keep 2 guesses, replace 'a' with the target's 'the', and drop 'mat'. Three tokens from one target pass.
4. Next round starts from the longer prefix. Both caches drop their entries for rejected positions: the target's verify pass also wrote keys and values for 'a' and 'mat', and they must be cut off (lesson 5 shows the call).
5. All 4 guesses match, so the algorithm also takes the bonus token 'warm' from the fifth distribution: 5 tokens from one target pass, the maximum of gamma + 1.

**Animation: Round 1 position by position**
1. The target pass gives its argmax at all 5 positions at once. Position 4 (the bonus slot) has no guess; it is only used if every guess survives.
2. Positions 0 and 1 match, so both guesses are accepted. They cost one draft step each and no extra target step.
3. Position 2 mismatches: 'a' is rejected and the target's 'the' is written instead. Everything after it, 'mat' and the target's 'floor', is thrown away because it was computed for the wrong prefix.

Two properties fall out of the structure. First, every round outputs **at least one** target token, so the number of sequential target passes can never exceed plain decoding. Second, a round outputs **at most** $\gamma + 1$ tokens. The cost you risk on a bad round is the $\gamma$ draft steps plus any slowdown of the wider verify pass.

The idea of checking several predicted tokens with one pass is older than both 2022 papers: Stern, Shazeer and Uszkoreit's blockwise parallel decoding (2018) did it for greedy decoding: predict several steps in parallel, then keep the longest prefix the scoring model validates. What Leviathan et al. and Chen et al. added is a verification rule that works for **sampling** at any temperature, which is the next lesson.

> **warn:** A common bug: after a rejection, keeping the target's distributions for later positions. Those were computed with the rejected guess in the context, so they condition on a token that is no longer in the output. Only the distribution at the first rejected position is valid. Cache state has the same trap: the verify pass appended keys and values for every guess to the target's KV cache, so after a rejection the cache must be cut back to the accepted length before the next round.

**Quiz:** A round with gamma = 5 finds the first mismatch at guess 4 (1-based). How many tokens does it append?
A. 3
B. 4
C. 5
D. 6

*Answer:* B. 4. Guesses 1 to 3 are accepted and the target's own token replaces guess 4, giving 4 tokens. Guess 5 and the bonus slot are discarded because they were computed after a rejected token.

**Quiz:** Why does the target pass produce gamma + 1 distributions rather than gamma?
A. Causal attention gives a next-token distribution after every input token, including after the last guess, which supplies a bonus token when all guesses pass
B. One extra position is needed to check the prefix
C. The draft also returns one distribution that is reused
D. It is an implementation detail that is never used

*Answer:* A. Causal attention gives a next-token distribution after every input token, including after the last guess, which supplies a bonus token when all guesses pass. The forward pass over prefix plus gamma guesses outputs a distribution after each of them. The last one, after guess gamma, is a free target prediction used only when all guesses are accepted, raising the maximum to gamma + 1 tokens per round.

## Lesson 3: Speculative sampling: guesses that keep the target's distribution

With sampling, 'does the guess match' no longer makes sense: the target might have produced several tokens. We need a rule that accepts a guess $x$ drawn from the draft distribution $q$ in such a way that the final token is drawn from the target distribution $p$. Notation follows Leviathan et al.: $p$ is the target, $q$ the draft. (Chen et al. use the opposite letters, so read carefully when comparing.)

The rule is a modified **rejection sampler**. Classic rejection sampling draws from an easy distribution and keeps each draw with a carefully chosen probability, so that the kept draws follow a harder one; here the easy one is the draft and the hard one is the target. Sample $x \sim q$. Accept it with probability $\min(1, p(x)/q(x))$: always if the target likes $x$ at least as much as the draft does, otherwise in proportion. In code you draw a uniform random number $u$ between 0 and 1 and accept when $u$ is below that ratio. If rejected, sample a replacement from the **residual** distribution, the part of $p$ that the draft under-covers:

$$
P(\text{accept } x) = \min\!\left(1, \frac{p(x)}{q(x)}\right), \qquad p'(x) = \frac{\max(0,\, p(x) - q(x))}{\sum_{y} \max(0,\, p(y) - q(y))}
$$
*In words: accept x with probability p(x) over q(x), capped at 1. On rejection, take p minus q wherever it is positive, set the rest to 0, and divide by the total so it sums to 1.*

Temperature, top-k and nucleus sampling are applied to both $p$ and $q$ first; the rule works on whatever adjusted distributions you sample from: the output follows the adjusted p, and q's adjustment changes only the acceptance rate. **Top-k** keeps only the k most likely tokens and rescales them to sum to 1. **Nucleus** sampling (also called top-p, a different p from the target's) keeps the smallest set of most likely tokens whose probabilities add up to at least a threshold such as 0.9, then rescales.

A concrete case on a 4-token vocabulary {the, a, cat, dog}. Target $p = (0.5, 0.2, 0.2, 0.1)$, draft $q = (0.3, 0.4, 0.1, 0.2)$. The draft over-proposes 'a' and 'dog', so those are the only tokens that can be rejected, each with acceptance probability $0.5$. The draft under-proposes 'the' and 'cat', so the residual puts all its mass there.

**Animation: Toy vocabulary: how acceptance plus residual rebuilds p**
1. Target distribution p, the one we must sample from: 0.5, 0.2, 0.2, 0.1.
2. Draft distribution q: 0.3, 0.4, 0.1, 0.2. Cheap to sample but wrong. Acceptance probabilities min(1, p/q) are 1, 0.5, 1, 0.5.
3. Probability of proposing x AND accepting it: q(x) min(1, p/q) = min(p, q) = 0.3, 0.2, 0.1, 0.1. Total acceptance probability is 0.7.
4. Rejection happens with probability 0.3. The residual max(0, p - q) = (0.2, 0, 0.1, 0) also sums to 0.3, normalized to (2/3, 0, 1/3, 0). Mass contributed: 0.2, 0, 0.1, 0.
5. Accepted mass plus residual mass: 0.3 + 0.2, 0.2 + 0, 0.1 + 0.1, 0.1 + 0 = 0.5, 0.2, 0.2, 0.1. Exactly p. A 200,000-sample simulation gives 0.501, 0.201, 0.199, 0.099.
6. Contrast a plausible wrong rule: accept only if q(x) is at most p(x), else resample from p. It outputs 0.6, 0.12, 0.22, 0.06, biased toward 'the'. This rule changes the acceptance test too, so rejected mass lands back on 'the', which was already accepted whenever proposed.

The general proof is the same two terms. The chance of outputting $x$ is the chance of proposing and accepting it, plus the chance of rejecting anything times the residual's probability of $x$. For every token, $\max(0, p - q) = p - \min(p, q)$ (if $p$ is larger both sides are $p - q$, otherwise both are 0), and $p$ sums to 1, so $\sum_y \max(0, p - q) = 1 - \sum_y \min(p, q)$. That is exactly the rejection probability, so the residual's normalizer cancels it:

$$
P(X = x) = \underbrace{\min(p(x), q(x))}_{\text{accepted}} + \Big(1 - \sum_y \min(p, q)\Big)\frac{p(x) - \min(p(x), q(x))}{1 - \sum_y \min(p, q)} = p(x)
$$
*In words: the accepted mass min(p, q), plus the rejection probability times the residual. The rejection probability cancels the normalizer, leaving min(p, q) plus p minus min(p, q), which is p. Works for any q, however bad. A bad draft only lowers the acceptance probability, never the quality.*

Leviathan et al. call this per-position acceptance probability $\beta = \sum_x \min(p(x), q(x))$ and its average over the text $\alpha = E[\beta]$, the **acceptance rate**. It is one minus the total variation distance between $p$ and $q$ (half the sum of the absolute differences $|p(x) - q(x)|$). The smaller of two numbers is half of their sum minus the gap between them, and each distribution sums to 1, so the summed minimums are 1 minus half the summed gaps: $\sum_x \min(p, q) = 1 - \frac{1}{2}\sum_x |p(x) - q(x)|$. So it is 1 when the models agree and 0 when their supports (the tokens each gives nonzero probability) are disjoint. For our toy pair, half of $0.2 + 0.2 + 0.1 + 0.1$ is 0.3, so $\beta = 0.7$.

**Predict:** Greedy decoding is the special case where p and q are one-hot (all probability on a single token). What does the acceptance rule reduce to?

*Answer:* With one-hot distributions, $p(x)/q(x)$ is 1 when the draft's token is the target's argmax and 0 otherwise, so the guess is accepted exactly when it matches. The residual $\max(0, p - q)$ is then one-hot on the target's argmax. That is the comparison rule from lesson 2, so greedy is not a separate algorithm.

**Animation: Verifying the round 'sat on a mat' with sampling**
1. Guess 0 'sat': q = 0.6, p = 0.7. The target likes it more than the draft, so the ratio is clipped to 1 and it is always accepted.
2. Guess 1 'on': q = 0.8, p = 0.6, ratio 0.75. The uniform draw 0.42 is below 0.75, so it is accepted.
3. Guess 2 'a': q = 0.5, p = 0.2, ratio 0.4. The draw 0.81 exceeds 0.4: reject.
4. Residual at position 2. Over {the, a, my, his}: p = (0.6, 0.2, 0.1, 0.1), q = (0.3, 0.5, 0.1, 0.1), so max(0, p - q) = (0.3, 0, 0, 0). Normalized, 'the' has probability 1.
5. The fix-up token 'the' is appended and the round returns 3 tokens. 'mat' and the bonus distribution are never examined.

> **warn:** Speculative sampling is exact in math, not bit for bit. Chen et al. note samples match the target 'within hardware numerics': different batching, kernels and random number streams change floating point results, so a fixed seed will not reproduce plain decoding token for token.

> **key:** Accept with $\min(1, p/q)$, on rejection sample from $\text{norm}(\max(0, p - q))$, where norm rescales to sum to 1. Accepted mass is $\min(p, q)$ and residual mass is $p - \min(p, q)$; they add up to $p$ for any draft.

**Quiz:** Draft q = (0.7, 0.3) and target p = (0.4, 0.6) over two tokens {cat, dog}. The draft proposes cat. What is the probability cat is kept, and if not, what is sampled?
A. Kept with probability 0.4; otherwise sample from p
B. Kept with probability 4/7; otherwise output dog with probability 1
C. Kept with probability 0.7; otherwise output dog
D. Always kept, since cat has nonzero target probability

*Answer:* B. Kept with probability 4/7; otherwise output dog with probability 1. Acceptance is min(1, p(cat)/q(cat)) = 0.4/0.7 = 4/7. The residual max(0, p - q) = (0, 0.3) normalizes to dog with probability 1. Check: P(cat) = 0.7 x 4/7 = 0.4 and P(dog) = 0.3 + 0.7 x 3/7 = 0.6.

**Quiz:** A teammate 'simplifies' the sampler: on rejection, sample the replacement from p instead of the residual. What happens?
A. Nothing; p and the residual are the same distribution
B. Outputs become biased toward tokens the draft under-proposes
C. Outputs become biased toward tokens the draft over-proposes
D. Acceptance rate drops but outputs stay exact

*Answer:* C. Outputs become biased toward tokens the draft over-proposes. Rejection still happens with probability 0.3 in the toy example, but the replacement now follows p, so each token gets min(p, q) + 0.3 p(x): 0.45, 0.26, 0.16, 0.13 instead of 0.5, 0.2, 0.2, 0.1. 'a' and 'dog', which the draft over-proposes, gain mass. Unlike the earlier wrong rule, this one keeps the min(1, p/q) test, so it is the over-proposed tokens that gain. The residual sends rejected mass only to under-covered tokens, adding exactly the missing p(x) - q(x).

**Quiz:** Which pair of models has the higher acceptance rate beta for a single position?
A. p = (0.5, 0.5), q = (0.9, 0.1)
B. p = (0.5, 0.5), q = (0.6, 0.4)
C. Both are equal because both drafts put most mass on the first token

*Answer:* B. p = (0.5, 0.5), q = (0.6, 0.4). beta = sum of min(p, q). First pair: 0.5 + 0.1 = 0.6. Second pair: 0.5 + 0.4 = 0.9. What matters is overlap with the target, not agreeing on the top token.

## Lesson 4: How many tokens per round, and what speedup to expect

Leviathan et al. model each guess as accepted independently with probability $\alpha$ (a simplification; real acceptance varies with context). A round then keeps guesses until the first rejection, capped at $\gamma$, and always adds one target token. The number of tokens per round is a **capped geometric** variable: geometric because it counts trials until the first failure, like flipping a biased coin until it lands tails, and capped because a round stops after $\gamma$ guesses.

**Animation: Tokens produced by one round, alpha = 0.8, gamma = 4**
1. First guess rejected: probability 1 - 0.8 = 0.2, and the round still yields 1 target token.
2. k guesses accepted then a rejection has probability 0.8^k x 0.2: 0.16, 0.128, 0.1024 for k = 1, 2, 3.
3. All 4 accepted: 0.8^4 = 0.4096, giving 4 + 1 bonus = 5 tokens. The cap makes this the most likely outcome. Expected tokens: 3.36 per target pass.

Where 3.36 comes from: a round yields at least $k + 1$ tokens exactly when its first $k$ guesses are all accepted, which has probability $\alpha^k$, for $k$ from 0 to $\gamma$. The expected value of a count is the sum of the chances that it reaches 1, 2, 3 and so on, so the expected tokens are $S = 1 + \alpha + \alpha^2 + \dots + \alpha^\gamma$. For $\alpha = 0.8$ and $\gamma = 4$ that is $1 + 0.8 + 0.64 + 0.512 + 0.4096 = 3.36$. To close the sum, multiply $S$ by $\alpha$ and subtract it from $S$: every term cancels except the first and the last, leaving $1 - \alpha^{\gamma+1}$; divide that by $1 - \alpha$ and you get the formula below.

$$
E[\text{tokens per round}] = \sum_{k=0}^{\gamma} \alpha^k = \frac{1 - \alpha^{\gamma+1}}{1 - \alpha}
$$
*In words: expected tokens equal one minus alpha to the power gamma plus 1, over one minus alpha (Leviathan et al., Equation 1). For alpha = 0.8 and gamma = 4 this is 3.36; as gamma grows, alpha to the power gamma plus 1 shrinks to 0, so it can never exceed 1 / (1 - alpha).*

**Animation: Expected tokens per target pass vs lookahead gamma**
1. alpha = 0.6: diminishing returns arrive fast. gamma = 2 gives 1.96 tokens, gamma = 10 only 2.49, close to the ceiling of 2.5.
2. alpha = 0.8: gamma = 2 gives 2.44, gamma = 5 gives 3.69 (matching Table 1 of the paper), and the ceiling is 5.
3. alpha = 0.9: the ceiling rises to 10 and long drafts keep paying: gamma = 10 gives 6.86 tokens per pass. Acceptance rate is the lever that matters most.

Tokens per pass is not yet speed, because drafting costs time. Leviathan et al. define the **cost coefficient** $c$ as the time of one draft step divided by one target step. A round costs $\gamma c + 1$ target-step units: $\gamma$ draft steps of $c$ each, then one target pass that needs their guesses (assuming the wide verify pass costs one step). Plain decoding makes 1 token per target step, so the expected walltime improvement is the expected tokens per round divided by this cost:

$$
\text{speedup}(\alpha, \gamma, c) = \frac{1 - \alpha^{\gamma+1}}{(1 - \alpha)(\gamma c + 1)}
$$
*Theorem 3.8. Assumes enough spare compute to verify gamma + 1 positions in one step, and long generations. Lesson 5 measures how far a real verify pass is from one step, and lesson 9 shows when batching breaks it.*

**Animation: Walltime speedup vs gamma for a draft costing c target steps**
1. alpha = 0.8, c = 0.05: the speedup peaks at gamma = 8 with 3.09x, then falls because each extra draft step costs more than the expected gain.
2. Same alpha with c = 0.128, the ratio of Chen et al.'s 1.8 ms draft to 14.1 ms target: the best gamma drops to 5 and the speedup to 2.25x.
3. alpha = 0.6, c = 0.05: best gamma 4, only 1.92x. A weaker draft wants shorter rounds.
4. alpha = 0.2, c = 0: like Leviathan's bigram drafter for translation (alpha about 0.2, free to run). gamma = 3 gives 1.25x, as the paper reports.

Two consequences from the paper. **Break-even**: if $\alpha > c$ some $\gamma$ gives a speedup, of at least $(1+\alpha)/(1+c)$ (Corollary 3.9): with $\gamma = 1$ a round yields $1 + \alpha$ tokens on average for $1 + c$ steps of time, a ratio above 1 exactly when $\alpha > c$. **Compute is not free**: each round the target processes $\gamma + 1$ positions and the draft $\gamma$ positions at $\hat c$ each, where $\hat c$ is the draft's arithmetic per token relative to the target. Dividing that work by the expected tokens per round, and comparing with 1 unit per token for plain decoding, total arithmetic grows by $(1-\alpha)(\gamma \hat{c} + \gamma + 1)/(1-\alpha^{\gamma+1})$. With a free draft, $\alpha = 0.8$ and $\gamma = 5$ give 3.69x speed for 1.63x the operations: 6 units of work per round over 3.69 tokens.

Measured numbers line up. On T5-XXL (11B) with a T5-small (77M) draft (T5 is Google's family of encoder-decoder transformers that cast every task as text in, text out), batch 1 on a TPU v4, Leviathan et al. measured $\alpha$ = 0.75 and a 3.4x speedup for English-German translation at temperature 0, and $\alpha$ = 0.62 and 2.6x at temperature 1. Chen et al. measured 1.92x to 2.46x on Chinchilla 70B with $K = 4$. Leviathan et al. saw higher acceptance at temperature 0 than at 1, and Chen et al. saw their largest gain on code (HumanEval, OpenAI's set of 164 Python programming problems checked by unit tests).

> **warn:** Speedup is not tokens per pass. A draft that is accurate but slow (high alpha, high c) can lose to a weaker but nearly free one. Leviathan et al. found drafts about two orders of magnitude smaller than the target usually balanced alpha and c best.

**Quiz:** Your draft has alpha = 0.6 and c = 0.05. A colleague sets gamma = 10 'to get more tokens per pass'. Using the speedup formula, what happens?
A. Speedup rises to about 2.5x, the ceiling
B. Speedup is unchanged; gamma only affects throughput
C. Speedup falls to about 1.66x, below the 1.92x at gamma = 4
D. Decoding becomes slower than plain decoding

*Answer:* C. Speedup falls to about 1.66x, below the 1.92x at gamma = 4. Tokens per pass barely grow past gamma = 4 (2.31 to 2.49), but draft cost grows linearly: (1 - 0.6^11)/(0.4 x 1.5) = 1.66 versus 1.92 at gamma = 4. Still above 1, so not slower than plain decoding.

**Quiz:** Which change raises the maximum achievable speedup when the draft is free (c = 0)?
A. Increasing gamma beyond 20
B. Lowering the target's temperature has no effect
C. Using a bigger GPU for the draft
D. Raising alpha, because the speedup is capped by 1/(1 - alpha)

*Answer:* D. Raising alpha, because the speedup is capped by 1/(1 - alpha). With c = 0 the speedup is the expected tokens per pass, bounded by 1/(1 - alpha) however large gamma gets. Only better acceptance raises the cap; lower temperature helps when the draft and target share the top token, because it sharpens both distributions.

## Lesson 5: Build it: speculative sampling with two real models

Time to turn lessons 2 and 3 into code and test lesson 4's formula on real models. The pair comes from Hugging Face's SmolLM2 family: **SmolLM2-135M** drafts and **SmolLM2-360M** is the target. They share one tokenizer with 49,152 tokens, which the rule needs, because $p$ and $q$ must be distributions over the same vocabulary. Everything in this lesson ran on a CPU (2 threads, PyTorch 2.15, transformers 5.24), so you can rerun it without a GPU; GPU speedups in this course come from the papers.

Both models keep a **KV cache** (GPU and inference basics, lesson 5): the keys and values of every token already processed, so a forward pass only runs new tokens. The loop keeps one invariant: each cache holds every token of the accepted text except the last. `feed` runs exactly the tokens a cache has not seen yet, and `rollback` cuts a cache back to a given length. Rollback is the step the theory lessons skipped: the verify pass writes cache entries for every guess, rejected ones included, and so does the draft.

```
import torch
from transformers import AutoModelForCausalLM, DynamicCache
torch.set_num_threads(2)
load = lambda name: AutoModelForCausalLM.from_pretrained(name, dtype=torch.float32).eval()
draft, target = load("HuggingFaceTB/SmolLM2-135M"), load("HuggingFaceTB/SmolLM2-360M")

def probs(logits, T):          # T = 0 means greedy: one-hot on the argmax
    if T == 0:
        return torch.nn.functional.one_hot(logits.argmax(-1), logits.shape[-1]).float()
    return torch.softmax(logits / T, dim=-1)

def sample(p, g):
    return torch.multinomial(p, 1, generator=g).item()

@torch.no_grad()
def feed(model, cache, seq):   # run only the tokens this cache has not seen
    new = torch.tensor([seq[cache.get_seq_length():]])
    return model(input_ids=new, past_key_values=cache, use_cache=True).logits[0]

def rollback(cache, keep):     # keep the first `keep` positions, drop the rest
    extra = cache.get_seq_length() - keep
    if extra > 0:
        cache.crop(-extra)     # transformers 5: crop(-n) removes the last n
```
*Helpers. In transformers 4.x, crop(n) with a positive n kept n entries (a negative n already removed entries); current releases reject a positive n, so crop(-n) is the way to remove the last n.*

**Animation: One real round: SmolLM2 pair, gamma = 4, temperature 1**
1. Prompt 'The history of the printing press begins in' is 8 tokens. Prefill puts the first 7 in both caches; the last one is fed with the guesses.
2. The draft runs 4 times, sampling one guess per step from its q. Its cache grows to 11: the last prompt token plus the first 3 guesses.
3. One target pass over 5 tokens (the last prompt token and the 4 guesses) returns 5 distributions and writes 5 cache entries.
4. Guess 0 'ancient': p = 0.0020, q = 0.0111, ratio 0.177. The uniform draw u = 0.05 is below it: accepted. Guess 1 'civilizations' has p above q (0.0063 vs 0.0046), ratio 1: accepted.
5. Guess 2 ':' has p = 0.0087, q = 0.0178, ratio 0.491, and u = 0.775: rejected. The residual max(0, p - q) has total mass 0.126; sampling it gives ','.
6. Three tokens are appended. Rollback: the target cache drops 2 entries (':' and the newline), the draft cache drops 1 (':'). Both now hold 10 = len(seq) - 1.

Two details in the loop. The `for ... else` branch runs only when no guess was rejected, and takes the bonus token from the last distribution. And after a fully accepted round the draft's cache is one token short (it never ran its own last guess), so the next round's first `feed` runs two tokens for it; the invariant makes that automatic.

**Predict:** Delete the target's rollback (line 22) and let the next verify pass write after the stale entries, as if the cache were clean. At temperature 0, does the output still equal target.generate?

*Answer:* No. We ran this broken version on four prompts with gamma = 4: all four greedy outputs differed from `target.generate`, two of them at the second token. One drifted after 12 good tokens into 'Johannes Gutenberg invented a book a printing press was used in 140000.0.0.0'. The stale keys and values sit in the attention context as if they were text, and every later position index is shifted, so the target scores guesses after a context that never happened. Nothing crashes; quality just quietly collapses.

Now check exactness two ways.

1. **Greedy equality**: at temperature 0, with gamma = 4 and 48 new tokens on each of four prompts (prose, a Python docstring, biology, physics), the loop's output was token for token identical to `target.generate(do_sample=False)`.
2. **Distribution test**: at temperature 1, we ran the loop 4,000 times on 'Photosynthesis is the process by which plants' and counted the first output token. The yardstick is total variation (TV) distance, half the summed absolute differences. The loop's frequencies were 0.042 from $p$; 4,000 draws made directly from $p$ were 0.041 from it, which is the noise floor of 4,000 samples. The draft's own $q$ is 0.273 from $p$, so $\beta = 0.727$ at this position.

**Animation: First token after 'Photosynthesis is the process by which plants'**
1. The target's p at temperature 1 for its six most likely tokens, plus all other tokens together.
2. The draft's q: it under-proposes 'and' (0.115) and over-proposes 'convert' (0.253). Sampling q alone would be wrong.
3. First token of 4,000 runs of the loop: 0.283, 0.162, 0.138, 0.096, 0.066, 0.026. It tracks p, not q, within sampling noise.

Now speed. Same four prompts, 64 new tokens each, temperature 0, gamma from 1 to 8. The pooled acceptance rate (accepted guesses over guesses tested) was 0.84 to 0.86 for every gamma, and the per-position rates stayed between 0.76 and 0.96. Lesson 4's capped-geometric formula predicts tokens per round well: from $\alpha = 0.845$ at gamma = 4 it gives 3.67, and the run averaged 3.73.

Then the two costs, as medians of 40 forward passes at a 33-token context. CPU timings move with machine load, so these are ranges from several runs: a target step took 15 to 35 ms and a draft step about half as long, so $c$ was 0.45 to 0.53 (0.47 in the run plotted below), far from the hundredfold size gap Leviathan et al. recommend, because the 135M draft has 30 layers to the target's 32 and on a CPU each layer's fixed overhead dominates. And a target pass over 5 positions took **2.3 to 2.7** plain steps in quiet runs (more under load), never close to 1.

**Animation: Speedup vs gamma on a CPU: predicted and measured**
1. Lesson 4's formula with the measured alpha and c = 0.47 from the same run, assuming a verify pass costs one step: 1.05x to 1.33x, a modest win.
2. Measured wall time against plain decoding with the same code, in one quiet run: 0.54x to 0.76x. Exact values shift with machine load, but every run was slower at every gamma.
3. Same formula with that run's verify cost (2.4 to 2.7 steps; quiet reruns gave 2.3 to 2.7, more under load) in the denominator: 0.62x to 0.83x, within about 10% of the measurement.

$$
\text{speedup} = \frac{(1 - \alpha^{\gamma+1}) / (1 - \alpha)}{\gamma\, c + T_V(\gamma) / T_T}
$$
*Lesson 4's formula with the verify cost measured instead of assumed: T_V(gamma) is the time of one target pass over gamma + 1 positions, T_T one plain step. MagicDec writes the speedup this way (lesson 9).*

Why is verifying so expensive here? Timing one of the target's MLP matrices (960 by 2,560) shows it: about 18 microseconds for 1 row, but roughly ten to twenty times that (170 to 340 microseconds across runs) for 2 to 16 rows. The CPU library likely has a fast path for a single vector, so the assumption from lesson 1, that a few rows cost the same as one, fails in this setup. On a GPU at small batch it holds much better, which is where the papers' 2x to 3x come from; other CPU runtimes, such as llama.cpp with its own draft-model mode, may fare differently, so measure the one you use. The remaining 10% gap is likely Python overhead and the draft's occasional two-token step. A second run under background load was slower overall but gave the same shape, with every gamma below 1.

In practice you rarely write this loop. In transformers, speculative decoding is one argument to `generate`, `assistant_model=draft`, and prompt lookup is `prompt_lookup_num_tokens=n`; the docs say speculative decoding supports greedy search and sampling but not batched inputs, and show prompt lookup with both greedy search and sampling. Timed on the same CPU at temperature 0 with 64 new tokens, in three runs:

- Open-ended prompt ('The history of the printing press begins in'): 0.57x to 0.61x with the draft model and 0.48x to 0.73x with prompt lookup. Slower, as the measured costs predict.
- Copy prompt (a paragraph, then 'The same paragraph again, word for word:'): 1.32x to 1.75x with the draft model and **2.31x to 3.40x** with prompt lookup, whose $c$ is nearly 0 and whose guesses are almost always right when the output repeats the input.

Every output was identical to plain greedy generation.

```
x = tok(prompt, return_tensors="pt")
plain  = target.generate(**x, max_new_tokens=64, do_sample=False)
assist = target.generate(**x, max_new_tokens=64, do_sample=False, assistant_model=draft)
lookup = target.generate(**x, max_new_tokens=64, do_sample=False, prompt_lookup_num_tokens=5)
assert assist.tolist() == plain.tolist() == lookup.tolist()   # held on both prompts
```
*The library versions of this lesson's loop and of the n-gram drafter from lesson 7, as used for the timings above (tok is the shared SmolLM2 tokenizer).*

> **key:** An implementation is four steps: draft with the draft's cache, one target pass, accept or fix up, then roll **both** caches back to the accepted length. Test exactness with greedy equality and a distribution check, then plug measured alpha, c and verify cost into the formula. The verify cost is the term most often assumed and least often checked.

**Quiz:** After a rejection, an implementation forgets to roll back the target's KV cache and appends the next round's tokens after the stale entries. What happens?
A. It crashes with a shape mismatch on the next verify pass
B. Outputs stay correct, but each round wastes a few cache slots
C. Only sampling is affected; greedy output still matches the target
D. Outputs silently diverge: the target attends to rejected guesses as if they were text, at shifted positions, so its distributions are wrong

*Answer:* D. Outputs silently diverge: the target attends to rejected guesses as if they were text, at shifted positions, so its distributions are wrong. Nothing checks that cache contents match the accepted text. The stale keys and values change every later attention result and push position indices forward. In our run all four greedy test outputs diverged from target.generate, two at the second token.

**Quiz:** Your measured alpha is 0.85 and c is 0.47, so the formula predicts about 1.3x, but you measure 0.76x. Which measurement most likely explains the gap?
A. The time of one target pass over gamma + 1 positions compared with a one-token step
B. The TV distance between the output and p
C. The vocabulary size of the tokenizer
D. The per-position acceptance rate at position 1

*Answer:* A. The time of one target pass over gamma + 1 positions compared with a one-token step. The formula assumes a verify pass costs one plain step. On this CPU it cost 2.3 to 2.7 steps in quiet runs; putting that into the denominator predicts about 0.81x to 0.89x at gamma = 4, far closer to the measured 0.76x. Acceptance and TV distance were already accounted for.

## Lesson 6: Drafting without a second model: Medusa heads and token trees

A separate draft model is awkward in practice: you need one with the same tokenizer, it has its own KV cache and serving setup, and for a small target there may be no smaller sibling. **Medusa** (Cai et al., 2024) removes the draft model. It adds $K$ extra **decoding heads** (here $K$ counts heads, not Chen's lookahead) on the target's last hidden state $h_t$, the vector the final transformer layer outputs at position $t$. Normally the **LM head** (a linear layer from the hidden size to one score per vocabulary token, then a softmax) turns $h_t$ into the next-token distribution. With Medusa the original LM head still predicts token $t+1$, and head $k$ predicts token $t+k+1$, all from the same forward pass.

Each head is small. It multiplies $h_t$ by its own matrix $W_1$, applies SiLU (the activation $x \cdot \text{sigmoid}(x)$, a smooth version of ReLU), adds $h_t$ back (a residual connection), then multiplies by a second matrix $W_2$ to get one score per vocabulary token, and a softmax turns the scores into the head's distribution, which plays the role of the draft's $q$.

$$
p_t^{(k)} = \operatorname{softmax}\!\Big(W_2^{(k)} \big(\operatorname{SiLU}(W_1^{(k)} h_t) + h_t\big)\Big)
$$
*Each Medusa head is one feed-forward layer with a residual connection. W2 starts as a copy of the LM head and W1 at zero, so heads start out predicting what the base model predicts.*

Two training recipes follow. The **backbone** is the target's own stack of transformer layers, everything below the heads; **frozen** means its weights are not updated during training. The paper's test models are Vicuna chat models, which LMSYS fine-tuned from Meta's LLaMA on ShareGPT, a public collection of ChatGPT conversations that users shared.

**Animation: Medusa: extra heads on the frozen backbone**
1. A normal decode step: the backbone produces h_t and the LM head predicts the next token.
2. Medusa heads read the same h_t and guess further ahead. No extra backbone pass: drafting costs only a few small matrix multiplies.
3. Medusa-1 trains only the heads on a frozen backbone (5 hours for Vicuna-7B on one A100, 60k ShareGPT samples). Medusa-2 also fine-tunes the backbone with a combined loss for better heads.

Head $k$ is guessing a token several positions out without seeing the tokens in between, so its top-1 guess is often wrong. Medusa therefore takes the **top-$s_k$** guesses of each head and forms their Cartesian product, a **token tree**: with $s_1 = 2$ and $s_2 = 3$ there are 2 first-level nodes and $2 \times 3 = 6$ second-level nodes. Level $k$ has $s_1 \times \dots \times s_k$ nodes, because every node on level $k-1$ branches into $s_k$ children, so in general the tree has $\sum_{k=1}^{K} \prod_{i=1}^{k} s_i$ nodes.

To verify all branches in one target pass, flatten the tree into one sequence and replace the causal mask with a **tree attention mask**: each node may attend to the cached prefix and to its own ancestors only, and its position index is its depth. This idea appears in SpecInfer (Miao et al.) and Medusa, and EAGLE uses it too.

**Animation: Tree attention mask for 2 x 3 candidates (1 = may attend)**
1. Rows are queries, columns keys, for the 8 tree nodes after the prefix (the prefix itself is visible to all). Level 1 holds head 1's top 2 'It' and 'I'; level 2 holds head 2's top 3 under each.
2. 'is', 'was', 'has' attend to 'It' and themselves, not to 'I' or each other. Each row is exactly the causal mask of one candidate path, so 8 positions verify 6 full paths.
3. 'think' sees only 'I' and itself. Position ids follow depth (0 for It and I, 1 for the rest), so positional encodings match what each path would get as a plain sequence.
4. Without the tree, these 6 paths would need 6 sequences of length 2, i.e. 12 positions and a batch of 6. The shared first-level tokens are computed once.

After the pass, the engine picks the **longest accepted path**. With greedy decoding that is the deepest branch whose tokens all match the target's argmax. With sampling you need a tree version of the rejection rule. SpecInfer's multi-step speculative sampling tries a node's children one at a time: accept child $x$ with probability $\min(1, p(x)/q(x))$; on rejection, replace $p$ by $\text{norm}(\max(0, p - q))$ and try the next child; if all children fail, sample from what is left of $p$. SpecInfer proves this still yields exactly the target distribution.

A worked example, reusing the toy vocabulary from lesson 3: target $p = (0.5, 0.2, 0.2, 0.1)$ over {the, a, cat, dog} and draft $q = (0.3, 0.4, 0.1, 0.2)$. The node has **two** candidate children, each an independent sample from $q$, and SpecInfer tries them one at a time. Say child 1 is 'a' and child 2 is 'dog'.

1. Test 'a' against $p$: accept with $\min(1, 0.2/0.4) = 0.5$. Suppose it is rejected.
2. Replace $p$ by the residual $p_1 = \text{norm}(\max(0, p - q)) = (2/3, 0, 1/3, 0)$.
3. Test 'dog' against $p_1$, not $p$: $p_1(\text{dog}) = 0$, so it is always rejected. Update again: $p_2 = \text{norm}(\max(0, p_1 - q)) = (0.611, 0, 0.389, 0)$.
4. No children left: sample the output from $p_2$.

**Animation: Two children, one node: multi-step speculative sampling**
1. Target p = (0.5, 0.2, 0.2, 0.1) and draft q = (0.3, 0.4, 0.1, 0.2), the pair from lesson 3. Both children are independent samples from q.
2. Child 1 'a' is rejected (it had a 0.5 chance). The target is replaced by the residual p1 = (2/3, 0, 1/3, 0): exactly the mass the draft under-covers.
3. Child 2 is tested against p1 with min(1, p1/q) = (1, 0, 1, 0). 'the' or 'cat' would be kept for sure; 'dog' is rejected, and p1 shrinks again to p2 = (0.611, 0, 0.389, 0).
4. Over all draws the output is exactly p. A 200,000-run simulation gives 0.5004, 0.1998, 0.1996, 0.1001. With two children some child is accepted 82% of the time, against 70% with one.

Why the second child is tested against $p_1$: once child 1 is rejected, the output must follow the residual, so the second test is an ordinary speculative-sampling step whose target is $p_1$. Each step is exact for its own target, so the chain is exact for $p$. The gain is acceptance: the chance that some child survives rises from 0.7 to $0.7 + 0.3 \times 0.4 = 0.82$, where 0.4 is $\sum_x \min(p_1(x), q(x))$. SpecInfer reports that this beats naive sampling (sample from $p$, then look for the token in the tree), verifying 1.2x to 1.3x more tokens per step.

Medusa also offers a shortcut that is not exact. **Entropy** $H(p) = -\sum_x p(x) \log p(x)$ measures how spread out a distribution is: 0 when one token holds all the probability, and the log of the vocabulary size when every token is equally likely. Medusa's **typical acceptance** compares the target's probability of a candidate with a threshold built from two tuned constants, a hard threshold $\epsilon$ and an entropy-dependent threshold $\delta$ times $e^{-H}$. When the target is unsure, $H$ is large, the bar drops, and more candidates pass.

> **warn:** Not every tree method is lossless. Medusa's optional **typical acceptance** keeps a candidate if the target's probability exceeds $\min(\epsilon, \delta e^{-H(p)})$, a threshold that depends on the entropy $H$. It raises speed at higher temperatures but no longer samples from the target's distribution. Medusa-2 also changes the backbone weights, so outputs differ from the original model.

Reported results: Medusa-1 gives about 2.2x speedup on Vicuna models without changing outputs, and Medusa-2 gives 2.3x to 2.8x (Cai et al., on MT-Bench, a benchmark of 80 multi-turn conversation questions from LMSYS). The paper recommends training 5 heads and tuning a sparse tree, one that keeps only the most promising branches instead of the full Cartesian product; their tuned tree for Medusa-2 Vicuna-7B has 64 nodes and depth 4.

**Quiz:** With s1 = 3, s2 = 2, s3 = 2, how many tree nodes must the target verify in one pass?
A. 7
B. 12
C. 21
D. 24

*Answer:* C. 21. Level sizes are 3, 3 x 2 = 6 and 3 x 2 x 2 = 12, for 3 + 6 + 12 = 21 nodes. Twelve full candidate paths share their prefixes, which is why tree attention is cheaper than 12 separate sequences of length 3.

**Quiz:** In multi-step speculative sampling, child 1 was rejected. A teammate tests child 2 with min(1, p(x)/q(x)) using the original p. What is wrong?
A. Nothing; every child is compared with the same target p
B. Child 2 should be compared with q only
C. After the rejection the output must follow the residual p1, so child 2 must be tested against p1; using p over-weights tokens the draft over-proposes
D. Child 2 should always be accepted after a rejection

*Answer:* C. After the rejection the output must follow the residual p1, so child 2 must be tested against p1; using p over-weights tokens the draft over-proposes. The rejection already spent the accepted mass min(p, q). What remains to be produced is the residual p1 = norm(max(0, p - q)). Testing against p would add min(p, q) a second time, the same mistake as resampling from p in the lesson 3 quiz.

**Quiz:** A tree-attention kernel accidentally uses the ordinary causal mask on the flattened tree. What goes wrong?
A. Nothing; causal masking is a superset of tree masking
B. Only the position ids are off by one
C. The pass becomes slower but results are identical
D. Each node also attends to earlier sibling branches, so the target scores tokens in contexts that never occur and verification becomes wrong

*Answer:* D. Each node also attends to earlier sibling branches, so the target scores tokens in contexts that never occur and verification becomes wrong. Under a causal mask 'think' would attend to 'It', 'is', 'was' and so on, a context that is not its real prefix. Its distribution is then wrong and so are the accept and reject decisions. The mask must restrict attention to ancestors.

## Lesson 7: EAGLE drafts and prompt lookup decoding

**EAGLE** (Li et al., 2024) keeps a small autoregressive drafter but feeds it the target's own **features**, the second-to-top-layer hidden states before the LM head. The drafter is one FC (fully connected, that is, linear) layer plus one transformer decoder layer, and it reuses the target's embedding and LM head. It is trained to predict the target's next feature vector, scored by a regression loss (smooth L1, a distance between predicted and true features), plus a cross-entropy loss on the token that the predicted feature gives through the LM head.

Its input is the feature sequence together with the token sequence shifted one step ahead, so it knows which token was actually sampled. Why that matters: a feature fixes a distribution, not a token. After 'I' the target might sample 'am' or 'always', and the next feature differs between the two, so features alone leave the drafter guessing which branch happened. The paper reports this fixes the uncertainty of predicting features alone.

The EAGLE drafter is cheap to build: 0.24B trainable parameters for a 7B target and 0.99B for 70B, trained on a fixed ShareGPT dataset in 1 to 2 days on four A100 (40 GB) GPUs, even for the 70B models. It drafts a tree and verifies with tree attention and the lossless sampling rule, reporting 2.7x to 3.5x latency speedup for LLaMA2-Chat 70B.

**EAGLE-2** observed that the drafter is well calibrated (its confidence matches how often it is right): draft tokens with confidence below 0.05 were accepted about 4% of the time, those above 0.95 about 98%. So it grows a **dynamic tree**: the value of a node is the product of confidences along its path (an estimate that the whole path is accepted), it expands the top-k nodes per level, then reranks all nodes and keeps the top m. Reported speedups are 3.05x to 4.26x, 20% to 40% faster than EAGLE-1.

**Animation: EAGLE-2 dynamic draft tree (example from the paper)**
1. Layer 1: the drafter proposes 'is' (confidence 0.6) and 'has' (0.2). A node's value is the product of confidences on its path.
2. Layer 2 values: a 0.48, the 0.06, to 0.14, a 0.02. EAGLE-2 expands only the top 2 by value, 'a' and 'to', instead of every node.
3. Layer 3 values: good 0.336, nice 0.048, be 0.084, do 0.028. Deeper nodes have lower values because every factor is at most 1.
4. Rerank: keep the 8 highest values, counting the root 'It' (value 1) as the paper's figure does. The shallow 'the' (0.06) beats the deeper 'nice' (0.048) and 'do'. A child never outranks its parent, so the kept set is a connected tree.

**EAGLE-3** found that adding training data helped EAGLE little, and blamed the feature-prediction loss (the regression term above). It drops that loss and predicts tokens directly, and instead of the top layer it concatenates **low, middle and high** layer features of the target (3 times the hidden size) and projects them back with an FC layer. Because drafted positions have no target features, training feeds the drafter its own outputs, a technique the authors call **training-time test**. The paper reports up to 6.5x speedup, about 1.4x over EAGLE-2, and 1.38x throughput at batch size 64 in SGLang, an open-source LLM serving engine (vLLM, used in lesson 9, is another).

What training-time test fixes is a form of **exposure bias**: a model trained only on ground-truth inputs is tested on its own outputs. In the EAGLE-3 paper's example the text so far is 'How can' and the target has just sampled 'I'. Step 1 reads the target's features $g$ for 'How' and 'can' plus the embedding of 'I', and outputs a vector $a_{\text{I}}$ that gives the draft token 'do'. At step 2 the target has not processed 'I' yet, so there is no target feature for it; the drafter must use its own $a_{\text{I}}$ in its place. A drafter trained only on target features meets inputs at step 2 that it never saw in training, and the paper shows EAGLE's acceptance rate falling as more of its input comes from its own estimates.

**Animation: What the drafter reads at each step (example from EAGLE-3)**
1. Plain training: every input is a target feature g, because the whole training sequence has already been through the target.
2. Inference, step 2: the target sampled 'I' but has not run on it yet, so the slot for 'I' holds the drafter's own output a_I. Training never showed the drafter such an input.
3. Step 3 is worse: two of the inputs are the drafter's own estimates. Errors compound, so later draft positions are accepted less often.
4. Training-time test runs the drafter's own steps during training too: its outputs a are fed back in, with matching attention masks, so the inputs at steps 2 and 3 look like inference.

The cheapest drafter is no model at all. **Prompt lookup decoding** (an n-gram drafter) takes the last few generated tokens, searches for the same n-gram (a run of n consecutive tokens) earlier in the prompt or output, and proposes the tokens that followed it. Its cost ratio $c$ is essentially 0, so speedup is just tokens per pass. It shines when outputs copy the input: summarization, document QA, code edits.

**Animation: Prompt lookup with a 3-token n-gram**
1. The generated text ends with 'total cost of'. Take this 3-token suffix as the search key.
2. An earlier occurrence sits at positions 0 to 2. No model ran; this is a string search over token ids.
3. Copy the 4 tokens that followed the match as draft guesses. The target verifies them exactly as it would a model's guesses, so a wrong copy costs one round but never changes the output.

The prompt-lookup reference implementation reports about 2.4x average speedup on summarization and context QA with Mistral-7B-Instruct at greedy decoding on one A100, and much less on open-ended chat with short prompts. It ships in Hugging Face transformers as `prompt_lookup_num_tokens` and in vLLM as the `ngram` method.

> **key:** All variants share one loop: draft cheaply (small model, extra heads, feature-level head, or string lookup), verify a chain or tree in one target pass, keep the accepted prefix plus one target token. They differ only in how they guess, and that sets alpha and c.

**Quiz:** Which drafter fits best for an assistant that rewrites long user-provided code files with small edits, given no budget to train anything?
A. Prompt lookup (n-gram) drafting
B. A freshly trained EAGLE-3 head
C. Medusa-2 with a fine-tuned backbone
D. Typical acceptance with a high threshold

*Answer:* A. Prompt lookup (n-gram) drafting. The output copies long spans of the input, which is exactly what n-gram lookup predicts, and it needs no training and costs almost nothing per guess (c near 0). Medusa-2 and typical acceptance also change outputs.

**Quiz:** Medusa's typical acceptance, Medusa-2, EAGLE-2 and prompt lookup: which of these can change the output distribution compared to the original target model?
A. Only EAGLE-2
B. Typical acceptance and Medusa-2
C. Prompt lookup, because copied tokens skip the target
D. All four

*Answer:* B. Typical acceptance and Medusa-2. Typical acceptance replaces rejection sampling with a threshold, and Medusa-2 fine-tunes the backbone itself. EAGLE-2 and prompt lookup only change how drafts are proposed; verification with the standard rule keeps the target's distribution.

**Quiz:** An EAGLE-1-style drafter has a high acceptance rate at draft position 1 but much lower at positions 3 and 4. Which explanation fits best?
A. The target's LM head is less accurate deep into a draft
B. Exposure bias: from step 2 on, the drafter's inputs include its own predicted features, which it never saw in training, and errors compound
C. Tree attention masks hide earlier draft tokens
D. Position 1 is always accepted because it is the bonus token

*Answer:* B. Exposure bias: from step 2 on, the drafter's inputs include its own predicted features, which it never saw in training, and errors compound. Each later step feeds the drafter its own estimates instead of target features. EAGLE-3's training-time test simulates those steps during training, and the paper reports its acceptance rate stays almost flat as more inputs come from the drafter.

## Lesson 8: Self-speculation: MTP heads, layer skipping and lookahead

Every drafter so far except prompt lookup is something extra to train, store and serve. **Self-speculation** drafts with the target itself, using a cheaper partial pass of the same network. A tiny example: a 32-layer model guesses the next 4 tokens using only its first 8 layers, then runs all 32 layers once to check them. Three families do this, each with its own trade-off between acceptance rate $\alpha$ and cost ratio $c$: extra prediction modules trained into the model, skipping layers, and guessing many positions at once with Jacobi iteration.

**Animation: Where the draft comes from**
1. Every method feeds the same verify step. They differ only in where guesses come from, which sets alpha and c.
2. Lessons 1 to 7: a separate model, or small heads added beside a frozen or fine-tuned target. All but prompt lookup add parameters that must be trained.
3. MTP modules are trained together with the model in pretraining, so they ship with the checkpoint and cost little to run as a drafter.
4. Layer skipping drafts with part of the target's own stack: no new weights at all. Draft & Verify needs no training; LayerSkip retrains the model to make early exits accurate.
5. Lookahead decoding drafts from n-grams collected while the target itself runs Jacobi iterations in the same pass: no draft model, no training.

**Multi-token prediction (MTP)** is covered in depth by the optional *Multi-token prediction* course (DeepSeek-V3's modules in its lesson 4, decoding with them in its lesson 7); here is all this course needs. DeepSeek-V3 trains **sequential** MTP modules: module $k$ combines the representation from depth $k-1$ (the main model's hidden state when $k = 1$) with the embedding of the token $k$ positions ahead, keeping the causal chain. Medusa's heads, by contrast, all read the same $h_t$ in parallel (lesson 6). At inference the module can be dropped or reused as a drafter. The report gives an 85% to 90% acceptance rate for the second token and about 1.8x the tokens per second. With $\gamma = 1$, lesson 4's formula gives $1 + 0.85 = 1.85$ tokens per target pass at the low end, so the measured 1.8x is close to the ceiling.

**Layer skipping** needs no new weights. **Draft & Verify** (Zhang et al., 2023) drafts by running the target with some intermediate attention and MLP layers skipped, chosen by Bayesian optimization (a search method for expensive black-box functions) to minimize time per verified token on a development set. It also stops drafting early when the draft's confidence falls below a threshold that adapts to the observed acceptance. The method needs no training and no extra memory and reports up to 1.99x on LLaMA-2 models.

**LayerSkip** (Elhoushi et al., 2024) drafts with the first $E$ of $L$ layers, then runs the remaining $L - E$ layers to verify. Draft and verify share the first $E$ layers, so there is **one KV cache**, and an exit query cache lets verification continue from layer $E$ instead of recomputing the early layers. It reports 1.34x to 2.16x depending on the task.

The catch: an LM head is trained to read the **last** layer. Exiting early from an unmodified model gives poor guesses. We measured this on SmolLM2-360M (32 layers): over 191 tokens of its own greedy text, we applied the final norm and LM head to the hidden state after $E$ layers and counted how often the argmax matched the full model's, which is the greedy acceptance rate of a one-token early-exit draft.

**Animation: Early exit on an untrained model: agreement with the last layer**
1. Exiting after 8 or 16 layers agrees with the full model on only 8% and 13% of tokens: useless as a draft.
2. Agreement climbs only near the end: 28% after 24 layers, 47% after 28, 64% after 31 of 32. A draft cheap enough to help is too inaccurate.

That is why LayerSkip changes training. **Layer dropout** skips each layer at random during training, with low rates for early layers and higher rates for later ones, so the network learns not to depend on every layer. An **early exit loss** applies the shared LM head to every layer's output, so early layers learn to produce readable predictions. The result is one set of weights with accurate sub-models at many depths. Like Medusa-2, this changes the backbone weights: the model you serve is the retrained one, and speculation is exact with respect to it.

**Animation: Layer-skip drafting: speedup vs draft depth E / L**
1. Simplified: draft cost proportional to depth, alpha held fixed. With alpha = 0.8 and gamma = 4, drafting with a quarter of the layers gives 1.68x; reusing those layers in verification lifts it to 1.92x.
2. In reality alpha rises with E. With the untrained exits measured above (alpha about 0.47 at E / L = 0.875), even the shared version stays below 1.
3. A well-trained early exit (alpha 0.9) at a quarter depth: 2.34x with shared layers. Training for early exits is what makes self-drafting pay.

**Jacobi decoding** removes the drafter entirely. Greedy decoding solves $m$ equations one at a time: $y_1$ is the argmax after the prompt, $y_2$ the argmax after the prompt and $y_1$, and so on. Jacobi iteration instead guesses all $m$ tokens, runs one forward pass over all of them, replaces every guess with the argmax at its position, and repeats until nothing changes. After each pass the first wrong position has a fully correct prefix, so it becomes right; every pass fixes at least one more token, so Jacobi never takes more than $m$ passes and ends at exactly the greedy output. We ran it on SmolLM2-360M with 8 positions, all initialised to '.', after 'The three laws of motion described by Isaac Newton are':

**Animation: Jacobi iterations on SmolLM2-360M (8 positions)**
1. Start: 8 placeholder tokens. The bottom row is what plain greedy decoding produces (NL is a newline).
2. Pass 1: every position gets the argmax given the guesses before it. Only position 0 is right; the rest condition on placeholders.
3. Pass 2: positions 0 and 1 are right. Later positions hold fragments such as 'Newton' that are plausible but in the wrong place.
4. Pass 5: five right. Each pass fixed exactly one more token, so 8 passes for 8 tokens: no fewer steps than greedy decoding.
5. Pass 8: converged to the greedy answer. The lookahead paper reports the same: plain Jacobi decoding can hardly reduce the number of steps, because the tokens it gets right often land in the wrong positions.

**Lookahead decoding** (Fu et al., 2024) keeps Jacobi's parallel guessing but stops expecting tokens to land in the right place. Its **lookahead branch** runs Jacobi-style updates over a window of $W$ future positions, using the last $N - 1$ steps of the trajectory, and collects the $n$-grams that appear along it into an **n-gram pool**. Its **verification branch** takes up to $G$ pool entries that start with the current last token and verifies them like draft continuations. Both branches run in the same forward pass, so the spare compute of a memory-bound step pays for them. No draft model, no training, exact output (sampling is supported too). The paper reports 1.8x on MT-Bench and up to 4x on code completion with Lookahead Parallelism on 8 GPUs.

Lesson 3 showed that $\alpha = 1 - $ the average TV distance between $p$ and $q$, and lesson 4 that $\alpha$ is the lever that matters most. **DistillSpec** (Zhou et al., 2023) raises it by distilling the draft toward the target before speculating. Its two design choices: train on **on-policy** data, sequences generated by the draft itself and scored by the target, and tune the divergence to the task and decoding mode, since minimizing TV directly was not always best. It reports 10% to 45% speedups over standard speculative decoding across a range of benchmarks. How on-policy distillation works is in lesson 7 of the *Knowledge distillation* course.

> **key:** Self-speculation trades a separate draft for a cheaper pass of the target: MTP modules built into training, a subset of layers, or n-grams harvested from Jacobi iterations. Cheap drafts only help if they agree with the full model, so the methods that pay off either train for it (MTP, LayerSkip) or search for it (Draft & Verify, lookahead).

**Quiz:** Which two methods need no extra parameters and no training at all?
A. Medusa-1 and EAGLE-3
B. MTP drafting and LayerSkip
C. Lookahead decoding and prompt lookup
D. DistillSpec and Medusa-2

*Answer:* C. Lookahead decoding and prompt lookup. Lookahead builds its n-gram pool from the target's own Jacobi iterations, and prompt lookup copies n-grams from the context. Medusa and EAGLE train heads, MTP modules are trained with the model, LayerSkip retrains it, and DistillSpec trains the draft.

**Quiz:** Which method changes the weights of the backbone you end up serving?
A. Draft & Verify, because it skips layers
B. LayerSkip, whose layer dropout and early exit loss retrain the model, much like Medusa-2's fine-tuning
C. Lookahead decoding, because it updates the n-gram pool
D. Prompt lookup decoding

*Answer:* B. LayerSkip, whose layer dropout and early exit loss retrain the model, much like Medusa-2's fine-tuning. Draft & Verify only skips layers at inference time, and lookahead and prompt lookup change no weights. LayerSkip trains (or continues pretraining) the model itself, so outputs are exact with respect to the retrained model, not the original one.

**Quiz:** A team drafts with the first 16 of 32 layers of an off-the-shelf model, with no retraining, and sees almost no accepted tokens. What is the most likely reason?
A. The LM head was trained to read only the last layer's output, so early hidden states give poor predictions
B. Early layers cannot use the KV cache
C. The verify pass must also stop at layer 16
D. Greedy decoding cannot be used with layer skipping

*Answer:* A. The LM head was trained to read only the last layer's output, so early hidden states give poor predictions. On SmolLM2-360M an exit after 16 of 32 layers matched the full model on 13% of tokens. LayerSkip adds an early exit loss so the shared LM head learns to read earlier layers.

## Lesson 9: Speculation in a serving system: batch size, long context and tuning

Everything so far assumed one request. A server decodes a **batch** of requests in every step and refills it as requests finish (continuous batching, lesson 6 of GPU and inference basics; the *LLM inference systems and KV-cache memory management* course covers the scheduler). Speculation changes what a step contains: each sequence now brings $\gamma + 1$ positions to verify instead of 1, so a batch of $B$ requests sends $B(\gamma + 1)$ token rows through every weight matrix. Whether that is still nearly free depends on where the step sits on the roofline.

When does it pay off? The vLLM docs say speculative decoding reduces inter-token latency (the time between consecutive output tokens) for **medium-to-low QPS** (queries per second), **memory-bound** workloads. At high load the batch already keeps the GPU busy with useful arithmetic, so the extra verification work (lesson 4: 1.63x the operations at alpha 0.8, gamma 5) competes with other requests instead of filling idle cycles.

$$
t_{\text{verify}}(B) \approx \max\left(\frac{2N\,B\,(\gamma+1)}{\text{peak}},\ \frac{2N + B\, n_{\text{ctx}}\, s_{\text{kv}}}{\text{bandwidth}}\right)
$$
*The step model from GPU and inference basics (lesson 6) with B(gamma + 1) token rows instead of B. The memory term does not change: weights and each sequence's KV cache are read once however many positions are verified. Attention FLOPs and overheads ignored.*

Numbers from that course: LLaMA-7B in FP16 on an A100 reads 13.4 GB of weights per step (6.57 ms), and each token row costs 0.043 ms of math at peak. Take $\gamma = 4$, so 5 rows per sequence, and ignore context for now:

- $B = 1$: 5 rows, 0.21 ms of math against 6.57 ms of reads. Verify costs one step.
- $B = 16$: 80 rows, 3.44 ms of math. Still one step.
- $B = 64$: 320 rows, 13.7 ms of math. The verify pass is now compute bound and costs 2.09 plain steps, while plain decoding at $B = 64$ (2.75 ms of math) is still memory bound.

The crossover is where $B(\gamma + 1)$ reaches the ridge of about 153 rows: $B \approx 31$ for $\gamma = 4$. Plain decoding would stay memory bound until $B \approx 153$, so speculation runs out of free compute five times sooner.

**Predict:** Same setup, with alpha = 0.8 (3.36 tokens per round, lesson 4) and a draft costing c = 0.05 per step. Using speedup = tokens per round / (gamma c + T_verify / T_step), estimate the speedup at B = 64 and at B = 128.

*Answer:* At $B = 64$ the verify pass costs 2.09 steps: $3.36 / (0.2 + 2.09) = 1.47$x, about half of the 2.80x at small batch. At $B = 128$ the pass does 640 rows, 27.5 ms against a 6.57 ms plain step, a ratio of 4.18: $3.36 / (0.2 + 4.18) = 0.77$x. Speculation now makes every user **slower**, although the acceptance rate never changed.

**Animation: Modelled speedup vs batch size: LLaMA-7B, A100, gamma = 4**
1. No context: flat at 2.80x until B is about 31, where verifying 5 rows per sequence hits the compute roof. It crosses 1 near B = 97. Simplified: c fixed at 0.05, overheads ignored.
2. 1,024 tokens of context: each sequence's 512 MiB cache read (0.26 ms) outweighs its 0.21 ms of verify math, so the step stays memory bound at every batch size and the speedup holds.
3. Weaker draft, alpha = 0.6, no context: 2.31 tokens per round. The small-batch speedup is lower and the curve falls below 1 sooner, near B = 65.
4. The model ignores memory capacity: at 4,096 tokens only about 31 sequences fit on an 80 GB A100 (GPU basics, lesson 5), so the right part of this curve is not reachable there.

The second scene is the counter-case that **MagicDec** (Sadhukhan et al., 2024) measured. With long sequences the KV cache, not the weights, dominates each step, and every sequence brings its own cache, so the bytes grow with batch size as fast as the FLOPs do. Verify and plain decoding read the same cache, so their ratio stays near 1 even at large batch. In the model above, verification stays memory bound at any batch once $n_{\text{ctx}}\, s_{\text{kv}} / \text{bandwidth} \ge (\gamma + 1)\, 2N / \text{peak}$: about 835 tokens of context for LLaMA-7B with $\gamma = 4$. Grouped-query attention shrinks $s_{\text{kv}}$, which raises this threshold; the paper notes that GQA models need longer sequences for the effect.

**Animation: MagicDec on 8 A100s: LLaMA-2-7B-32K, TinyLlama draft, gamma 2**
1. Verify time over plain decode time (T_V / T_AR) from the paper's raw table. At 1,024 tokens it rises with batch to 1.35; at 8,000 tokens it stays near 1.1 and even falls.
2. Measured speedup. Short sequences: 0.94x to 1.01x, no gain. Long sequences: 1.27x at batch 32 rising to 1.60x at batch 128, because the draft's small fixed KV cache gets relatively cheaper as the target's grows.

MagicDec's drafts use a small, fixed KV budget instead of the whole context, for example 512 tokens chosen StreamingLLM-style (the first few tokens, which attention leans on as 'sinks', plus a window of the most recent ones), so drafting does not grow with context length. In the bars above (the paper's appendix, measured on 8 A100s) the target is LLaMA-2-7B-32K and the draft is TinyLlama-1.1B, a small open model that shares LLaMA 2's tokenizer. With the target itself as the draft (self-speculation with a sparse KV cache) the paper reports up to 2.51x for LLaMA-3.1-8B on 8 H100s at batch sizes 32 to 256.

Batching also makes the bookkeeping ragged. In one step, request A may accept 0 drafts, B 2 and C all 4, so their sequences grow by 1, 3 and 5 tokens. Each request keeps its own length, so the engine tracks acceptance per request. Before the step every draft needs a cache slot: in vLLM's KV manager a step's new tokens include the unverified drafts, and extra lookahead slots are reserved for drafters with their own cache, such as EAGLE. After it, rollback is cheap: in vLLM's scheduler it is one subtraction, `num_computed_tokens -= num_rejected`, so the rejected entries sit past the sequence's end and the next step overwrites them. Prefix caching (reusing stored keys and values when a new request shares a prefix with an earlier one) only stores verified tokens. How blocks and block tables work is the subject of the *PagedAttention and prefix caching* course.

**Animation: One batched verify step: three requests accept 1, 3 and 5 tokens**
1. Each request scores 5 positions: its 4 drafts plus the bonus position after them. Its last accepted token and the 4 drafts go in as 5 rows (15 in all, one pass) and write 5 cache entries.
2. Verification: A rejects its first draft (1 token: the fix-up), B keeps 2 drafts plus a fix-up (3 tokens), C keeps all 4 plus the bonus (5 tokens).
3. Rollback is bookkeeping: each request's length advances by 1, 3 or 5, and the slots past it are free for the next step to overwrite. The fix-up and bonus tokens get their cache entries in the next pass.

Because the best $\gamma$ falls as the batch grows, engines adjust it online. vLLM's dynamic speculative decoding takes a schedule of concurrency ranges, each with its own number of draft tokens. The docs give the reason in one line: verification turns batch size $B$ into an effective $B \times K$, and past a critical batch size speculation slows decoding (TPOT). Their EAGLE example drafts 3 tokens up to 64 concurrent requests, 1 token from 65 to 128, and none beyond 128.

In vLLM you enable speculation with a `speculative_config`. Among the methods the docs list are model-based ones (EAGLE; MTP heads, the multi-token prediction layers that some models such as DeepSeek-V3 are trained with to predict several future tokens; a separate draft model) and model-free ones (n-gram; suffix decoding, which matches the current text against suffix trees built from the prompt and earlier responses). The examples below follow the vLLM docs (SGLang and TensorRT-LLM have similar speculative options); check them for current options and supported model pairs.

```
from vllm import LLM, SamplingParams

# EAGLE-3 draft head (example from the vLLM docs)
llm = LLM(
    model="meta-llama/Meta-Llama-3-8B-Instruct",
    tensor_parallel_size=2,
    speculative_config={
        "model": "RedHatAI/Llama-3.1-8B-Instruct-speculator.eagle3",
        "draft_tensor_parallel_size": 2,
        "num_speculative_tokens": 2,
        "method": "eagle3",
    },
)

# Draft-free alternative: prompt lookup (n-gram)
llm_ngram = LLM(
    model="Qwen/Qwen3-8B",
    speculative_config={
        "method": "ngram",
        "num_speculative_tokens": 5,
        "prompt_lookup_max": 4,
    },
)
out = llm.generate(["Summarize: ..."], SamplingParams(temperature=0.8))
```
*num_speculative_tokens is gamma. The draft head is trained for a specific target model family; the vLLM EAGLE page lists pre-trained heads for common targets. tensor_parallel_size=2 splits each weight matrix across 2 GPUs, which is where lesson 1's all-reduces come from.*

```
# Dynamic speculation length (vLLM dynamic speculative decoding docs)
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config '{
    "method": "eagle",
    "model": "yuhuili/EAGLE-LLaMA3.1-Instruct-8B",
    "num_speculative_tokens": 3,
    "num_speculative_tokens_per_batch_size": [[1, 64, 3], [65, 128, 1], [129, 512, 0]]
  }'

# What to watch on /metrics (counters, one value per draft position;
# Prometheus adds a _total suffix to counter names)
#   vllm:spec_decode_num_accepted_tokens_per_pos
#   vllm:spec_decode_num_verified_tokens_per_pos
# per-position acceptance = accepted / verified at that position
```
*Not run here (needs an NVIDIA GPU). Config from the vLLM dynamic speculative decoding page, metric names from the vLLM metrics page; both change between releases, so check the current docs.*

What to monitor:

- **Mean acceptance length**: tokens emitted per verify step including the bonus, $1 + \text{accepted} / \text{steps}$. vLLM can return it per request (`--per-request-spec-decode-metrics`). It measures the draft, not the speedup.
- **Per-position acceptance rate**: accepted over verified at draft position 1, 2, 3 and so on. A steep fall with position says a shorter $\gamma$ would waste less.
- **ITL (TPOT) at a fixed request rate, with and without speculation.** This is the number users feel. Acceptance can stay constant while ITL gets worse, because load moved the verify pass across the ridge.

> **tip:** vLLM documents its rejection sampler as lossless up to hardware numerics, tested with convergence tests (samples match the target distribution) and greedy-equality tests (greedy output is identical with and without speculation), while noting that batch size changes can shift logprobs (the per-token log probabilities a server can return). Its FLy verification mode deliberately relaxes verification and is explicitly not distribution preserving, like Medusa's typical acceptance.

> **key:** Speculation spends spare compute to save sequential steps. At small batch or long context the verify pass rides on memory reads that happen anyway; once $B(\gamma + 1)$ token rows reach the ridge, every rejected draft costs real time. Shrink $\gamma$ under load, and judge by ITL at fixed load, not by acceptance alone.

**Quiz:** A chat service with short prompts runs EAGLE with gamma = 4. After traffic doubled, the mean acceptance length is unchanged but the ITL gain from speculation disappeared. What is the most likely cause?
A. The draft head drifted and now proposes worse tokens
B. Larger batches pushed B x (gamma + 1) token rows past the ridge, so each verify pass now costs several plain steps
C. The KV cache of rejected tokens is no longer freed
D. Acceptance length always falls when traffic rises, so the metric must be broken

*Answer:* B. Larger batches pushed B x (gamma + 1) token rows past the ridge, so each verify pass now costs several plain steps. Acceptance length measures the draft, and it did not change. What changed is the cost of a verify pass: with short contexts the step becomes compute bound once B(gamma + 1) approaches about 153 rows on an A100. Lowering gamma under load (dynamic speculation) or disabling it at high concurrency recovers the loss.

**Quiz:** A service runs a 70B chat model at very high request rate with large batches and the GPUs are compute bound. Would enabling EAGLE likely cut cost per token?
A. Yes, speculation always reduces work per token
B. Probably not: the batch already uses the compute, and rejected draft tokens add verification work that competes with other requests
C. Yes, because EAGLE heads replace the target's LM head
D. No, because EAGLE cannot run with batch sizes above 1

*Answer:* B. Probably not: the batch already uses the compute, and rejected draft tokens add verification work that competes with other requests. Speculation turns idle compute into fewer sequential steps. When the GPU is already compute bound, wasted verification is real cost. vLLM documents the biggest gains at medium-to-low QPS; EAGLE-3 still reports some throughput gain at batch 64 in SGLang, so measure your workload.

**Quiz:** Two deployments of the same 8B model see heavy traffic with large batches. One serves 32K-token document QA, the other 200-token chat turns. Where is speculation more likely to still help, and why?
A. Chat, because short sequences have higher acceptance
B. Neither; speculation never helps at large batch
C. Both equally, because acceptance rate is all that matters
D. Document QA: KV-cache reads dominate each step, so the verify pass stays memory bound and costs about one step even at large batch

*Answer:* D. Document QA: KV-cache reads dominate each step, so the verify pass stays memory bound and costs about one step even at large batch. At long context each sequence's cache read is far larger than the extra verify arithmetic, so the step stays memory bound as the batch grows (MagicDec's measurements show speedup rising with batch at 8K tokens and above). Short chat turns hit the compute roof first.

## Sources

- [Leviathan, Kalman, Matias: Fast Inference from Transformers via Speculative Decoding (ICML 2023)](https://arxiv.org/abs/2211.17192)
- [Chen et al.: Accelerating Large Language Model Decoding with Speculative Sampling (2023)](https://arxiv.org/abs/2302.01318)
- [Cai et al.: Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads (2024)](https://arxiv.org/abs/2401.10774)
- [Miao et al.: SpecInfer: Accelerating Large Language Model Serving with Tree-based Speculative Inference and Verification (2023)](https://arxiv.org/abs/2305.09781)
- [Li et al.: EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty (2024)](https://arxiv.org/abs/2401.15077)
- [Li et al.: EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees (2024)](https://arxiv.org/abs/2406.16858)
- [Li et al.: EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test (2025)](https://arxiv.org/abs/2503.01840)
- [Saxena: Prompt Lookup Decoding (reference implementation)](https://github.com/apoorvumang/prompt-lookup-decoding)
- [vLLM docs: Speculative Decoding](https://docs.vllm.ai/en/latest/features/speculative_decoding/)
- [vLLM docs: EAGLE draft models](https://docs.vllm.ai/en/latest/features/speculative_decoding/eagle/)
- [Stern, Shazeer, Uszkoreit: Blockwise Parallel Decoding for Deep Autoregressive Models (2018)](https://arxiv.org/abs/1811.03115)
- [DeepSeek-AI: DeepSeek-V3 Technical Report (2024)](https://arxiv.org/abs/2412.19437)
- [Zhang et al.: Draft & Verify: Lossless Large Language Model Acceleration via Self-Speculative Decoding (2023)](https://arxiv.org/abs/2309.08168)
- [Elhoushi et al.: LayerSkip: Enabling Early Exit Inference and Self-Speculative Decoding (2024)](https://arxiv.org/abs/2404.16710)
- [Fu et al.: Break the Sequential Dependency of LLM Inference Using Lookahead Decoding (2024)](https://arxiv.org/abs/2402.02057)
- [Zhou et al.: DistillSpec: Improving Speculative Decoding via Knowledge Distillation (2023)](https://arxiv.org/abs/2310.08461)
- [Sadhukhan et al.: MagicDec: Breaking the Latency-Throughput Tradeoff for Long Context Generation with Speculative Decoding (2024)](https://arxiv.org/abs/2408.11049)
- [Hugging Face transformers docs: Assisted decoding](https://huggingface.co/docs/transformers/main/en/assisted_decoding)
- [Hugging Face: SmolLM2-360M model card](https://huggingface.co/HuggingFaceTB/SmolLM2-360M)
- [vLLM docs: Dynamic speculative decoding](https://docs.vllm.ai/en/latest/features/speculative_decoding/dynamic_speculative_decoding/)
- [vLLM docs: Metrics](https://docs.vllm.ai/en/latest/usage/metrics/)
- [vLLM source: v1 scheduler (rejected-token rollback)](https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/v1/core/sched/scheduler.py)
