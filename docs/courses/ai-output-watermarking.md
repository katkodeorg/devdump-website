# Watermarking AI outputs

How watermarks bias token sampling (green lists, Gumbel, SynthID tournaments, unbiased, semantic, multi-bit schemes), how detectors test them, how attacks break them, and how images, audio and C2PA fit in.

LLMs and training · Core · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/ai-output-watermarking

Why it matters: Text watermarks bias the token sampling step of a GPT.

Prerequisites: [Build a GPT from scratch](https://devdump.katkode.com/courses/study-build-a-gpt-from-scratch.md)

## What you will learn

- Explain how a keyed green list and a logit bonus delta plant a watermark without retraining the model
- Compute z, exact binomial p-values and false positive rates, and explain why repeated pairs must be scored once
- Build a green-list watermark and detector for GPT-2 and debug tokenizer and normalization mismatches
- Explain why exponential minimum sampling and two-competitor tournaments keep each token's distribution exact
- Choose among unbiased, semantic, entropy-aware, multi-bit and publicly detectable schemes for a use case
- Predict when a text watermark fails: low entropy, paraphrase, emoji attacks, spoofing, distillation and stealing
- Compare image, audio and video watermarks (HiDDeN, Stable Signature, Tree-Ring) and their regeneration weaknesses
- Explain how watermarks act as C2PA soft bindings and why regulation pushes providers to ship both

## Lesson 1: Why AI text needs a planted signal

Suppose a teacher, a platform or a lab wants to know whether a passage came from a particular language model. There are three broad options. A **post hoc detector** is a classifier trained to tell human from machine text. A **retrieval** system stores every output the model ever produced and searches it later. A **watermark** plants a hidden statistical signal in the text while it is being generated.

Post hoc detectors rely on differences between human and machine text, and those differences shrink as models improve. Both the original LLM watermark paper (Kirchenbauer et al., 2023) and the SynthID-Text paper (Nature, 2024) point out that such detectors can have higher false positive rates for groups such as non-native English writers. Retrieval needs the provider to store and search every interaction, which raises privacy and scale concerns.

A watermark sidesteps both problems by changing the one step the provider fully controls: **sampling**. In the GPT you built, each step produces logits over the vocabulary, a softmax turns them into probabilities, and a token is drawn. A watermark replaces that random draw with a draw biased by a **secret pseudorandom rule**. Anyone holding the rule can later re-derive it from the text alone and count how often the text obeys it.

**Animation: Where a text watermark lives**
1. Plain generation: the model turns the context into logits and the sampler draws the next token at random. Nothing about the draw can be checked later.
2. Watermarked generation: a keyed hash of the recent context decides which tokens the sampler should favor at this step. The model itself is unchanged and needs no retraining.
3. Detection needs only the text, the tokenizer, the hash rule and the key. It re-derives the favored set at every position, counts hits and runs a test. The language model is never loaded. Only whoever holds the key, normally the provider, can run it.

Start with the simplest version, the **hard red list** (Algorithm 1 in Kirchenbauer et al.). Take a toy vocabulary of 8 tokens. Before generating each token, hash the *previous* token together with the secret key, use the hash to seed a random number generator, and use that generator to split the vocabulary into a **green list** and a **red list** of equal size. Then sample only from the green list. The fraction of the vocabulary that is green is called $\gamma$; here $\gamma = 0.5$.

**Animation: Green lists for a toy 8-token vocabulary**
1. Each row is the green list (1) and red list (0) produced by hashing that previous token. Every row has exactly 4 green tokens, so gamma = 0.5. Simplified: real vocabularies have 50,000 or more tokens.
2. After "the", the green tokens are the, sat, on and slept. A hard red list model that has just written "the" can never write "cat", "dog" or "mat" next.
3. After "cat", a different pseudorandom split applies. Because the split depends on the previous token, no word is banned everywhere, and a detector can recompute each split from the text alone.
4. "the" followed by "mat" is red. In "sat on the mat", the obvious last word is forbidden. This is the core weakness of the hard rule.

**Predict:** A human who knows nothing about the rule writes 16 tokens. Each token lands in the green list of its predecessor with probability 0.5. What is the chance that all 16 are green, as the hard-rule model's output always is?

*Answer:* $0.5^{16} = 1/65{,}536 \approx 1.5 \times 10^{-5}$. A human almost never produces a long all-green run by accident, so even a tweet-length passage gives strong evidence. The watermark is a statistical signal, not a hidden message: no single token proves anything, but the count over many tokens does.

> **warn:** The hard rule damages **low-entropy** text, where one continuation is nearly forced. **Entropy** measures how spread out the next-token distribution is: $H = -\sum_k p_k \log_2 p_k$, counted in bits. It is 0 when one token is certain and $\log_2 N$ for $N$ equally likely tokens. The paper's example: "Barack" is almost always followed by "Obama", yet "Obama" may be on the red list. Code and memorized text have the same problem. The next lesson fixes this with a soft bias.

> **key:** A text watermark is a keyed, pseudorandom preference applied at sampling time. Detection re-derives the preference from the text and asks whether the text agrees with it far more often than chance.

**Quiz:** Why does the scheme derive each green list from the previous token instead of using one fixed green list for the whole vocabulary?
A. A fixed list would ban half the vocabulary everywhere and be easy to spot by word counts; a context-dependent list changes every position yet is recomputable from the text
B. It makes generation faster because the model already computes the previous token's embedding
C. It makes the watermark immune to paraphrasing
D. The detector needs the model's hidden state, which depends on the previous token

*Answer:* A. A fixed list would ban half the vocabulary everywhere and be easy to spot by word counts; a context-dependent list changes every position yet is recomputable from the text. With a fixed list, half the vocabulary would never appear in watermarked text, which hurts quality and is easy to detect by counting word frequencies. Seeding from the previous token gives a fresh split at every position that anyone with the rule can recompute. It does not help against paraphrasing, and detection never needs the model.

**Quiz:** Which output would be hardest to watermark, whatever scheme you use?
A. A short story written from an open-ended prompt
B. A list of brainstormed product names
C. The first 50 digits of pi, written out exactly
D. A casual email reply

*Answer:* C. The first 50 digits of pi, written out exactly. A watermark can only act where the model has real choices. The digits of pi are fully determined, so the watermarked model must produce the same tokens a human would, leaving no room for a signal. Open-ended prose has high entropy and is easy to mark.

## Lesson 2: The soft watermark: add delta to the green logits

The **soft red list** rule (Algorithm 2 in Kirchenbauer et al.) keeps red tokens available but makes green tokens more likely. At each step it computes the logits, hashes the previous token to get a green list $G$ covering a fraction $\gamma$ of the vocabulary, adds a constant $\delta > 0$ to every green logit, and samples from the softmax of the modified logits. Since $e^{l + \delta} = e^{l} \cdot e^{\delta}$, adding $\delta$ to a logit multiplies that token's softmax weight by $e^{\delta}$ before the weights are renormalized.

$$
\hat p_k = \frac{\exp(l_k + \delta\,[k \in G])}{\sum_{i \in R} \exp(l_i) + \sum_{i \in G} \exp(l_i + \delta)}
$$
*The watermarked distribution. In words: e to each token's logit, plus delta if it is green, divided by the same quantity summed over all tokens. [k in G] is 1 for green tokens and 0 for red ones.*

Take the toy vocabulary from the previous lesson with the context "the cat". The previous token is "cat", so the green list is {the, cat, ran, slept}. Suppose the model's logits are sat 2.0, ran 1.9, slept 1.7, on 0.2, the -0.5, mat -1.0, dog -1.5, cat -2.0. These logits are made up for illustration; the probabilities below are computed from them exactly.

**Animation: High-entropy step: next token after "the cat"**
1. No watermark (delta = 0). Three tokens are plausible: sat 0.334, ran 0.302, slept 0.248. Green tokens hold 0.584 of the probability mass.
2. delta = 2 multiplies every green token's weight by e^2 = 7.39 before renormalizing. ran rises to 0.473, slept to 0.387, and sat (red) falls to 0.071. Green mass is now 0.912.
3. The text is still fluent: the model was nearly indifferent between sat, ran and slept, so nudging it toward the green ones costs little quality while leaving a strong trace.

**Predict:** Now the context is "the cat sat on the". The model is very confident: mat has logit 6.0, cat 1.0, dog 0.5 and every other token -2.0. After "the", mat is red. With delta = 2, what happens to the chance of writing mat?

*Answer:* Almost nothing. mat drops from 0.988 to 0.979, and green mass rises only from 0.001 to 0.010. A logit lead of 5 over every other token dwarfs a bonus of 2. The soft rule steps aside when there is one clear answer, which protects quality but means this token carries almost no watermark evidence.

**Animation: Low-entropy step: next token after "sat on the"**
1. No watermark: mat has 0.988 of the mass. Entropy here is 0.12 bits, versus 2.13 bits in the high-entropy example.
2. delta = 2: mat still gets 0.979. The rule barely changes the output, so quality is preserved and almost no evidence is added.

The paper makes this precise with **spike entropy**, $S(p, z) = \sum_k p_k / (1 + z p_k)$, a softened count of how many tokens have meaningful probability. It is smallest, $1/(1+z)$, when all mass sits on one token, and it approaches 1 as the mass spreads over many tokens. Theorem 4.2 lower-bounds the expected number of green tokens in a watermarked sequence of length $T$, with $\alpha = e^{\delta}$ and $S^\star$ a lower bound on the average spike entropy computed with $z = (1-\gamma)(\alpha-1)/(1+(\alpha-1)\gamma)$. Here $\alpha$ is the factor each green weight gets multiplied by, and this $z$ is just a constant the theorem plugs in, not the detection z-score of the next lesson:

$$
\mathbb{E}\,|s|_G \;\ge\; \frac{\gamma\,\alpha\,T}{1 + (\alpha - 1)\gamma}\, S^\star
$$
*More entropy (larger $S^*$) and a larger delta both raise the expected green count. With all mass on one token, $S^*$ is at its minimum and the bound falls to gamma T, the chance level of human text.*

Where does the best case come from? Suppose the model spreads its probability evenly over $N$ tokens, each with weight 1. The $\gamma N$ green tokens get weight $e^{\delta} = \alpha$ and the red ones keep weight 1. The green share of the total weight is $\gamma N \alpha / (\gamma N \alpha + (1-\gamma) N)$, and dividing top and bottom by $N$ gives $\gamma\alpha / (1 + (\alpha - 1)\gamma)$. That is the factor in front of $S^\star$ in the theorem; for a wide flat distribution $S^\star$ is close to 1, so the bound becomes this fraction times $T$.

**Animation: Green fraction for a perfectly flat distribution**
1. If the model spreads probability evenly over many tokens, the green fraction is gamma e^delta / (1 + (e^delta - 1) gamma). With gamma = 0.25 and delta = 2 it is 0.711, against 0.25 for human text.
2. gamma = 0.5: delta = 2 gives 0.881 and delta = 5 gives 0.993. This is a best case; real text mixes high- and low-entropy steps, so the observed fraction is lower. Drag gamma to explore.

The cost is quality. OPT (Open Pre-trained Transformer) is Meta's family of open models, and the suffix is the parameter count: OPT-1.3B has 1.3 billion. Quality is measured by **perplexity**, $e$ raised to the average per-token loss under a scoring model: the number of equally likely choices the scorer is torn between, so lower means more natural text. In the paper's experiments with OPT-1.3B on 200-token news continuations, perplexity measured by a larger OPT-2.7B rose from 5.1 without a watermark to 6.2 at $\delta = 2, \gamma = 0.5$, and to 11.6 at $\delta = 10, \gamma = 0.5$. **Beam search** keeps the few highest-scoring partial sequences at every step, instead of drawing one token at a time, and returns the best finished one. Using it helps: it picks whole sequences with many green tokens, which the authors describe as "ironing in" the watermark with little perplexity cost.

```
from transformers import AutoModelForCausalLM, AutoTokenizer, WatermarkingConfig

tok = AutoTokenizer.from_pretrained("openai-community/gpt2")
model = AutoModelForCausalLM.from_pretrained("openai-community/gpt2")

# green list fraction gamma = 0.25, logit bonus delta = 2.0 (the library defaults),
# green list seeded from 1 previous token ("lefthash")
cfg = WatermarkingConfig(greenlist_ratio=0.25, bias=2.0, seeding_scheme="lefthash", context_width=1)

inputs = tok(["Alice and Bob are"], return_tensors="pt")
out = model.generate(**inputs, watermarking_config=cfg, do_sample=True, max_new_tokens=60)
```
*Hugging Face Transformers ships this scheme as WatermarkingConfig, a logits processor: a hook that edits the logits after the model computes them and before sampling. This one adds delta to the green tokens.*

> **key:** $\delta$ trades watermark strength against quality; $\gamma$ sets how often human text hits green by chance. The detector depends only on $\gamma$ and the hash rule, never on $\delta$, so a provider can change $\delta$ per product without changing the detector.

**Quiz:** A model's next-token distribution is spread evenly over many tokens. With gamma = 0.5 and delta = 2, about what fraction of its tokens will be green?
A. 0.50
B. 0.88
C. 0.73
D. 1.00

*Answer:* B. 0.88. e^2 = 7.39, so the fraction is 0.5 x 7.39 / (1 + 6.39 x 0.5) = 0.881. 0.73 is the answer for delta = 1, 0.50 is human text, and 1.00 would require the hard rule (infinite delta).

**Quiz:** In the paper, the watermarked generations that went undetected at 200 tokens mostly had what in common?
A. They used rare words that were often red
B. They were generated with beam search
C. They used gamma = 0.25 instead of 0.5
D. They were near-copies of memorized human text or followed rigid templates, so the model had few real choices

*Answer:* D. They were near-copies of memorized human text or followed rigid templates, so the model had few real choices. Low entropy is the main failure mode. Memorized passages and templated text (such as repeated date and time formats) give the model large, confident logits, and a soft bonus of 2 cannot redirect them. Beam search actually made detection stronger.

## Lesson 3: Detection is a z-test on the green count

Detection tests a **null hypothesis**: the text was written with no knowledge of the green list rule. Under the null, each token is like a coin flip that lands in its green list with probability $\gamma$; one such flip has variance $\gamma(1-\gamma)$, and variances of independent flips add, so the green count $|s|_G$ over $T$ scored tokens behaves like a Binomial$(T, \gamma)$ count with mean $\gamma T$ and variance $T\gamma(1-\gamma)$. The standard deviation is the square root of that variance, and the detector measures how many standard deviations the observed count sits above that mean.

$$
z = \frac{|s|_G - \gamma T}{\sqrt{T\,\gamma\,(1-\gamma)}}
$$
*Equation 3 of Kirchenbauer et al. In words: the green count minus the gamma T expected by chance, over the standard deviation under the null. Flag the text if z exceeds a threshold. The one-sided p-value, the chance human text scores at least this z, is the upper tail of a standard normal.*

The formula treats every scored token as an independent coin flip. That fails when the same (previous token, token) pair appears many times: its color is fixed by the hash, so every repeat copies the same outcome instead of flipping a new coin. Take a 200-token human document with $\gamma = 0.25$: 120 pairs that never repeat, 30 of them green (exactly chance), plus a 4-pair phrase, such as a bullet-list prefix, repeated 20 times. Suppose 3 of its 4 pairs happen to be green, which a fixed phrase does about 5% of the time.

- Counting every pair: 90 green out of 200, $z = 6.53$. A confident false accusation.
- Scoring each distinct pair once: 33 green out of 124 against 31 expected, $z = 0.41$.

This is not a corner case. Fernandez et al. (Three Bricks, 2023) ran the green list test on 100,000 Wikipedia texts of 256 tokens with 10 different keys, a million detections on human text, and found the empirical false positive rates far above the theoretical ones; formatted text such as bullet lists, where the same tokens repeat line after line, was a typical culprit. Two fixes closed the gap: exact p-values instead of the normal approximation, and scoring a token only if its (context, token) tuple has not been scored before. With both, empirical and theoretical rates matched, except for a slight underestimate at $h = 0$, a context width of zero: one fixed green list instead of one seeded by previous tokens. The reference implementation's detector ignores repeated bigrams by default.

**Animation: Scoring a 10-token sentence with the toy green lists**
1. Pair (the, cat): the green list after "the" is {the, sat, on, slept}, so cat is red. T = 1, green = 0.
2. Pair (cat, ran): ran is green after cat. T = 2, green = 1.
3. Pair (the, dog): red again. After 5 pairs, 3 green, close to the 2.5 a coin flip predicts.
4. Last pair (the, mat): red. Over all 9 scored pairs, 6 are green.
5. Under the null, green ~ Binomial(9, 0.5): expected 4.5, standard deviation 1.5. z = (6 - 4.5) / 1.5 = 1.0, far below 4. Not flagged: 9 tokens cannot carry much evidence either way.
6. The detector returns z = 1.0, not flagged. The first token is never scored (no predecessor), and the pair (on, the) was counted twice. Scoring each pair once, as the repeat rule says, gives 5 green of 8 and z = 0.71.

Now a realistic size. Take $T = 200$ tokens and $\gamma = 0.25$. Under the null the expected green count is 50 with standard deviation $\sqrt{200 \times 0.25 \times 0.75} = 6.12$. To pass $z > 4$ the text needs at least $50 + 4 \times 6.12 = 74.5$, so 75 green tokens.

- 62 green gives $z = 1.96$, p = 0.025: suggestive, not conclusive.
- 80 green gives $z = 4.90$, p = $4.8 \times 10^{-7}$.
- 100 green gives $z = 8.16$, p = $1.6 \times 10^{-16}$.

**Animation: How fast evidence grows with length**
1. z grows like the square root of T. With gamma = 0.25 and half the tokens green, z crosses 4 at T = 48 tokens.
2. A stronger watermark (70% green) crosses 4 after only about 15 tokens. A weaker one needs many more: at 40% green it takes 133 tokens.
3. With gamma = 0.5 the same margin is harder to reach: 80% green needs 44 tokens and 70% needs 100. Drag both sliders.

In the paper's main setting ($\gamma = 0.5$, $\delta = 2$, $T = 200$, OPT-1.3B with multinomial sampling, meaning ordinary random draws from the softmax), the threshold $z = 4$ corresponds to $100 + 4 \times \sqrt{200 \times 0.25} = 100 + 4 \times 7.07 = 128.3$ green tokens. Theorem 4.2 guaranteed at least 142.2 on average; the empirical average was 159.5 ($z \approx 8.4$), and 98.4% of generations were detected. The misses came from low-entropy generations: all 375 of the 500 generations above the 25th percentile of spike entropy were detected.

> **warn:** A tiny false positive rate is not zero at scale. $z > 4$ means a one-sided p of $3.2 \times 10^{-5}$: scan a million human documents and expect about 32 false flags. Hugging Face's `WatermarkDetector` defaults to $z > 3$, where the rate is $1.3 \times 10^{-3}$. Pick the threshold for the cost of a false accusation.

> **warn:** The normal approximation is optimistic for short texts. For $T = 50$, $\gamma = 0.25$ and 25 green tokens, $z = 4.08$ and the normal tail is $2.2 \times 10^{-5}$, but the exact binomial tail is $1.2 \times 10^{-4}$, about 5.5 times larger. Use the exact binomial when T is small.

One more detail matters in practice. A short watermarked passage pasted into a long human document gets diluted; the follow-up paper on reliability (Kirchenbauer et al., ICLR 2024, the International Conference on Learning Representations) adds **WinMax**, which searches for the window with the highest z-score. The next lesson puts all of this into code you can run.

**Quiz:** A 100-token text is checked with gamma = 0.5 and 65 tokens are green. What does a detector with threshold z = 4 report?
A. Flagged: 65% is far above 50%
B. Not flagged: z = 3.0, which corresponds to p of about 0.0013
C. Not flagged: z = 1.5
D. Flagged: z = 6.5

*Answer:* B. Not flagged: z = 3.0, which corresponds to p of about 0.0013. Expected 50, standard deviation sqrt(100 x 0.25) = 5, so z = 15 / 5 = 3.0. That is unusual for human text (p = 0.00135) but below 4. If the same 65% rate held over 200 tokens, z would be 3.0 x sqrt(2) = 4.24 and the text would be flagged.

**Quiz:** A provider offers schools a detection service and promises fewer than 1 false accusation per 100,000 essays. Which change to the detector achieves that most directly?
A. Raise delta during generation
B. Raise the z threshold to about 4.3 and use exact binomial p-values for short essays
C. Lower gamma to 0.1
D. Use a larger language model for detection

*Answer:* B. Raise the z threshold to about 4.3 and use exact binomial p-values for short essays. The false positive rate is set by the detector's threshold on the null distribution, which does not involve delta or any model. z = 4.26 gives a one-sided p of 1e-5, and exact binomial tails avoid the normal approximation's optimism on short texts. Raising delta only helps detect watermarked text.

## Lesson 4: Build it yourself: a green-list watermark and detector in 60 lines

The library calls in the soft watermark lesson hide a mechanism small enough to own. With GPT-2 small (124 million parameters, the model whose weights you loaded in the GPT course) you can write the whole thing, generator and detector, in about 60 lines of PyTorch, and it runs on a laptop CPU in a few seconds. The tiny version of the idea: before each new token, take the previous token's id, say 262, multiply it by a secret key, use the product to seed a random number generator, shuffle the 50,257 token ids with it, and call the first quarter of the shuffled list green.

```
import math, torch
from scipy.stats import norm, binom
from transformers import AutoModelForCausalLM, AutoTokenizer

tok = AutoTokenizer.from_pretrained("gpt2")
model = AutoModelForCausalLM.from_pretrained("gpt2").eval()
V = model.config.vocab_size              # 50257
KEY = 15485863                           # secret key (lm-watermarking's default prime)

def green_list(prev_id, gamma):
    g = torch.Generator().manual_seed(KEY * prev_id)  # seed = key x previous token id
    return torch.randperm(V, generator=g)[: int(gamma * V)]

@torch.no_grad()
def generate(prompt, n_new, gamma=0.25, delta=2.0, watermark=True, seed=0):
    torch.manual_seed(seed)
    ids = tok(prompt, return_tensors="pt").input_ids
    past, x, out = None, ids, []
    for _ in range(n_new):
        o = model(x, past_key_values=past, use_cache=True)
        past, logits = o.past_key_values, o.logits[0, -1].clone()
        if watermark:
            prev = out[-1] if out else ids[0, -1].item()
            logits[green_list(prev, gamma)] += delta      # the whole watermark
        nxt = torch.multinomial(torch.softmax(logits, -1), 1).item()
        out.append(nxt)
        x = torch.tensor([[nxt]])
    return ids[0].tolist(), out
```
*The generator. `green_list` is the keyed shuffle; `generate` is the GPT course's sampling loop with a KV cache (`past_key_values`) plus one line that adds delta to the green logits. The key 15485863 is the default prime in the lm-watermarking repository; a real deployment keeps its key secret.*

Three details matter. The seed uses the **token id**, an integer the tokenizer defines, so the detector can recompute it from tokenized text alone. `torch.Generator` with `manual_seed` gives the same permutation for the same seed (on the same PyTorch build, which a provider controls on both sides), which is what makes the list reproducible; the sampling draw uses a separate global seed. And the bonus is added to the logits before the softmax, exactly the soft red list rule, so a red token with a large logit can still win.

```
def detect(token_ids, gamma=0.25):
    seen, green, T = set(), 0, 0
    for prev, cur in zip(token_ids, token_ids[1:]):
        if (prev, cur) in seen:          # score each (previous, token) pair once
            continue
        seen.add((prev, cur))
        green += int(cur in set(green_list(prev, gamma).tolist()))
        T += 1
    z = (green - gamma * T) / math.sqrt(T * gamma * (1 - gamma))
    return dict(green=green, T=T, z=round(z, 2),
                p_normal=norm.sf(z),                     # normal approximation
                p_exact=binom.sf(green - 1, T, gamma))   # P(Binomial(T, gamma) >= green)

prompt = "The history of the printing press begins"
for wm in (True, False):
    p_ids, gen = generate(prompt, 200, watermark=wm, seed=1)
    print(detect([p_ids[-1]] + gen))      # score all 200 new tokens
    text = tok.decode(gen)
    print(detect(tok(text).input_ids))    # what a detector sees: re-tokenized text
```
*The detector, with the two fixes from the last lesson built in: each (previous, token) pair is scored once, and the p-value is reported both from the normal approximation and from the exact binomial tail, `binom.sf(green - 1, T, gamma)`, which is the probability of at least `green` hits.*

**Animation: The detector on the first 10 generated tokens of the real run**
1. The first generated token, " with", is scored against the green list seeded by the last prompt token, " begins". It is red. T = 1, green = 0.
2. " a" after " with" and " Cas" after " a" are both green: the bonus of 2 tipped close calls toward the keyed list.
3. " Prize" after " Prize" is green. GPT-2 small repeated a word; the watermark does not care about fluency, only about which list each token fell in.
4. Two newline tokens: the pair (".", two newlines) is green, the next pair (two newlines, one newline) is red. Formatting tokens are scored like any other token.
5. After 10 pairs, 7 are green against 2.5 expected at gamma = 0.25: z = (7 - 2.5) / 1.37 = 3.29 already. Human text drifts around 2 or 3 green per 10.
6. Over all 200 tokens, 17 pairs repeat (mostly runs of blank lines) and are skipped. 112 of the 183 distinct pairs are green: z = 11.31.

**Predict:** The same prompt and sampling seed, but `watermark=False`. About how many of the roughly 190 distinct pairs should land in their green lists?

*Answer:* About $0.25 \times 190 \approx 47$. The run gave 44 green out of 190 distinct pairs, $z = -0.59$, p = 0.72. Unwatermarked text is a coin that lands green 1 time in 4, and its z wanders around 0 as the text grows.

The full run, prompt "The history of the printing press begins", 200 new tokens, $\gamma = 0.25$, $\delta = 2$, sampling seed 1:

- **Watermarked:** 112 green of 183 distinct pairs, $z = 11.31$. Normal p-value $5.9 \times 10^{-30}$; exact binomial $4.6 \times 10^{-25}$.
- **Unwatermarked:** 44 green of 190, $z = -0.59$, p = 0.72 (exact 0.75).
- Counting repeats too would have given 124 of 200 and $z = 12.08$ for the watermarked text: the repeated blank-line pairs were mostly green, so counting them overstates the evidence.

The watermarked text reads like GPT-2 small always does ("with a Caswell Prize Prize."); at 124 million parameters, quality is not the point here.

**Animation: z as the detector reads more of the real run**
1. Points are the detector's z on the first 10, 25, 50, 100, 150 and 200 tokens of the watermarked run; it crosses 4 between 10 and 25 tokens. The curve is the square-root growth a steady 61% green rate predicts.
2. The points marked plain are the unwatermarked run, which stays between -0.6 and 0.7 all the way to 200 tokens. Drag f to 0.25 and the curve flattens onto them: chance level gives no growth.

> **warn:** The two p-values for the watermarked run differ by a factor of about 78,000 ($5.9 \times 10^{-30}$ versus $4.6 \times 10^{-25}$). Both are tiny here, but the same gap at a borderline score decides whether someone is accused. Three Bricks reports exact tests because the normal tail is too optimistic exactly where thresholds sit, deep in the tail.

A detector never sees token ids, only text, so it must re-tokenize. Decoding the 200 watermarked tokens and encoding the text again gives 199 tokens: the model had sampled " as" followed by "pect", and the tokenizer's own encoding of that text is the single token " aspect". That replaces three scored pairs with two, the pair (" begins", " with") drops out because the prompt is not in the text, and z moves from 11.31 to 11.29. Other edits measured on the same text:

- collapsing all runs of whitespace into single spaces and trimming the ends (common when text is pasted into a form): 177 tokens, $z = 10.46$;
- lowercasing everything: $z = 9.91$;
- scoring with a BERT tokenizer instead of GPT-2's: $z = -0.21$, no signal at all.

So a detector must use the generation tokenizer and normalize text the same way at generation and detection; the reference repository offers Unicode, homoglyph and truecasing normalizers for this. On 200 tokens a little drift is harmless, but on a 30-token reply every changed pair is a real share of the evidence.

What production versions add on top of these 60 lines: wider contexts and the self-hash variant from the attacks lesson, the WinMax window search, batching over many texts, and calibrated thresholds. The [lm-watermarking repository](https://github.com/jwkirchenbauer/lm-watermarking) implements all of them, and Hugging Face's `WatermarkingConfig` and `WatermarkDetector` implement the same paper's scheme. Writing the small version first is how you learn which of those knobs change the false positive rate (the scoring rules) and which only change the strength of the signal (delta).

**Quiz:** A teammate rewrites only the detector to seed each green list from the previous token's text, using `(hash(prev_text) % 2**32) * KEY` with Python's built-in hash. Generation still seeds from token ids. What will the detector report on watermarked text?
A. The same z as before, because the token text and the token id identify the same token
B. A higher z, because text hashes spread seeds more evenly
C. A z near 0: every green list now differs from the one used at generation, and Python salts string hashes per process, so the lists would not even repeat across runs
D. An error, because hash() cannot be multiplied by an integer

*Answer:* C. A z near 0: every green list now differs from the one used at generation, and Python salts string hashes per process, so the lists would not even repeat across runs. The detector must re-derive exactly the generator's lists. A different seed gives an unrelated permutation, so watermarked tokens land in the new green lists only by chance (probability gamma) and z falls to about 0. Python's hash() of a string is also randomized per interpreter process unless PYTHONHASHSEED is fixed, so even using it on both sides would not reproduce.

**Quiz:** A 40-token reply has 21 green tokens at gamma = 0.25 (no repeated pairs). The normal approximation gives z = 4.02 and p = 3.0e-5. Your policy is to flag only below p = 1e-4. What should the detector do?
A. Not flag it: the exact binomial tail is 1.7e-4, about 6 times the normal value, which is above the policy threshold
B. Flag it: z is above 4
C. Flag it: 21 of 40 is more than half
D. Not flag it: 40 tokens can never be tested

*Answer:* A. Not flag it: the exact binomial tail is 1.7e-4, about 6 times the normal value, which is above the policy threshold. Short texts are where the normal tail is most optimistic. P(Binomial(40, 0.25) >= 21) = 1.7e-4, so the honest p-value misses the policy line. Short texts can be tested; they just need the exact tail.

## Lesson 5: Distortion-free sampling: the Gumbel trick and SynthID tournaments

The green list watermark changes the output distribution: with $\delta = 2$, "sat" fell from 0.334 to 0.071. A different idea keeps the distribution exactly the same and hides the signal in *which* random numbers drive the sampler. Sampling always consumes randomness; if that randomness comes from a keyed pseudorandom function of the context, someone with the key can later check whether the chosen tokens line up with it.

Scott Aaronson described such a scheme in a 2022 talk transcript, with a prototype built by OpenAI engineer Hendrik Kirchner. Kuditipudi et al. (2023) formalize it as **exponential minimum sampling**: for each vocabulary token $i$, derive a pseudorandom number $r_i \in [0,1]$ from the key and context, then output the token that minimizes $-\ln(r_i)/p_i$, which is the same as maximizing $r_i^{1/p_i}$. This is a close relative of the Gumbel-max trick, so the scheme is often called **Gumbel sampling**. The Gumbel-max trick samples from $p$ by adding independent Gumbel noise, $-\ln(-\ln u)$ for a uniform $u$, to each log-probability and taking the largest. With $u$ set to $r_i$, $\ln p_i - \ln(-\ln r_i)$ is largest exactly when $-\ln(r_i)/p_i$ is smallest, which is the rule above.

$$
x_t = \arg\max_i \; r_i^{1/p_i}, \qquad \text{score}(x) = \sum_{t=1}^{T} -\ln\!\big(1 - r_{x_t}\big)
$$
*Generation and the detection score used in practice. Output the token whose keyed r to the power 1 over p is largest; detect by adding minus the natural log of 1 minus r over the chosen tokens, so chosen tokens with high r score high. With truly uniform r, the chosen token is an exact sample from p, averaged over the key; for one fixed key and context the output is fixed.*

**Animation: One step of exponential minimum sampling**
1. The model's distribution over four candidates: sat 0.40, ran 0.30, slept 0.20, on 0.10 (a simplified, renormalized toy).
2. The keyed hash of the context gives one uniform number per token: r = 0.23, 0.71, 0.32, 0.66. Nobody without the key can predict these.
3. Raise each r to the power 1/p: 0.025, 0.319, 0.003, 0.016. ran wins although sat was more likely, because ran drew a high r. Its detection score term is minus the natural log of 1 minus 0.71, which is 1.24.

**Predict:** Over many contexts the r values look uniformly random. How often will this rule output sat, the token with probability 0.40?

*Answer:* Exactly 40% of the time. Maximizing $r_i^{1/p_i}$ over independent uniforms picks token $i$ with probability $p_i$. Why: for a uniform $r$, $-\ln r$ follows an Exponential distribution with rate 1, and dividing it by $p_i$ gives an Exponential with rate $p_i$. The smallest of independent exponentials belongs to token $i$ with probability its rate over the total rate, $p_i / 1 = p_i$. A simulation with 200,000 random draws gave 0.399, 0.302, 0.199, 0.100. So each token is **distortion-free**: the user sees an ordinary sample. The bias shows up only when you look at the r values, because the winner tends to be a token whose r was high.

Detection sums $-\ln(1 - r_{x_t})$. For human text the chosen token is independent of the r values, so each term is an Exponential(1) variable with mean 1: $1 - r$ is uniform too, and minus the log of a uniform number has exactly that distribution. For the four-token distribution above, the mean term for watermarked text is about 2.0 (simulated). For a spiky distribution (0.97, 0.01, 0.01, 0.01) it is only about 1.14: the same entropy limit as before.

> **warn:** Distortion-free per token is not the same as diverse. Because r is a deterministic function of the key and the last few tokens, the same prompt and context always produce the same output, which a user who asks twice can notice. The next block shows Kuditipudi et al.'s fix.

How Kuditipudi et al. make it robust. The key is a long sequence of $n$ random vectors (they use $n = 256$), each holding one uniform number per vocabulary token. Every response starts at a random offset $\tau$ in the key and uses key position $\tau + i$ for its $i$-th token, so repeated calls give different texts. The detector does not know $\tau$, so it tries every offset and keeps the best alignment. The edit-distance version (EXP-edit) may also skip a token or a key position for a fixed gap cost, found by dynamic programming. The p-value comes from rerunning the same search against many fresh random keys and counting how often they do as well, so it stays valid however clever the search is. The toy below uses 8 key positions, 4 tokens and a gap cost of 0.5.

**Animation: Aligning text with a key sequence, before and after an insertion**
1. The key: 8 positions (columns), each with one uniform number per token. With p = (sat 0.4, ran 0.3, slept 0.2, on 0.1) at every step, this response starts at offset 3.
2. Exponential minimum sampling with key positions 3 to 7 writes: on, sat, slept, sat, slept. Each chosen token sits on a high number: 0.95, 0.90, 0.76, 0.90, 0.85.
3. Score: the sum of minus ln(1 - r) is 3.00 + 2.30 + 1.43 + 2.30 + 1.90 = 10.93. A random key averages 1 per token, and the best of 8 offsets on random keys averages 8.14. Simulated: 10% of random keys still reach 10.93, so 5 tokens prove nothing yet.
4. A user inserts on after the second word: on, sat, on, slept, sat, slept. Scored position by position from offset 3, every later token meets the wrong key column: r = 0.18, 0.82, 0.24 and 0.14 (wrapping to column 0). The score falls to 7.64.
5. The edit-distance search may skip the inserted token for a gap cost of 0.5 and re-sync: on, sat, (skip), slept, sat, slept meet columns 3 to 7 again. Score 10.93 - 0.5 = 10.43. The search keeps the best alignment it finds, so it scores at least this well.

**Repeated contexts.** Any scheme that seeds from the last few tokens repeats its bias whenever a context window recurs, and the SynthID paper notes this can cause repeating loops. Its fix is **repeated context masking**: do not watermark step $t$ if the window $(x_{t-H}, \dots, x_{t-1})$ of the last $H$ tokens that seed the hash was already used to watermark, either earlier in this response ($K = 1$) or in the last $K$ responses. The paper shows this makes the scheme non-distortionary over one or more whole sequences, not just per token. Its experiments use the single-sequence setting, which keeps quality but gives up some diversity between responses to the same prompt. It is the generation-side twin of the detector rule from the z-test lesson: never count the same (context, token) twice.

**SynthID-Text** (Dathathri et al., Nature 2024) is Google DeepMind's production scheme. It has three parts: a random seed generator (a hash of the last $H = 4$ tokens and a secret key), a sampling algorithm called **Tournament sampling**, and a scoring function. The seed feeds $m$ **watermarking functions** $g_1, \dots, g_m$ that assign each token a pseudorandom g-value. The paper mainly uses Bernoulli(0.5) g-values: 0 or 1 with probability 0.5 each.

Tournament sampling draws $2^m$ candidate tokens from the model's distribution (repeats allowed), pairs them up, and in layer 1 keeps the candidate with the higher $g_1$ value, breaking ties at random. Winners are re-paired and judged by $g_2$, and so on until one token remains. The example below uses $m = 3$ and the same four-token distribution.

**Animation: A 3-layer tournament**
1. Eight samples from p = (sat 0.4, ran 0.3, slept 0.2, on 0.1). Each adjacent pair will play one match.
2. Layer 1 g-values from the keyed seed: sat 0, ran 1, slept 1, on 1. on beats sat, slept beats sat, on beats sat. slept and ran tie at 1, and a coin flip picks ran.
3. Layer 2 uses a different function, g2: on 0, slept 1, ran 1 (green and red in the layer 1 row). slept beats on and ran beats on.
4. Layer 3 uses g3, where slept and ran both score 0, so a coin flip decides and slept is the output. Its g-values are 1, 1, 0: above the 0.5 average a human token would show.

**Predict:** Consider one layer: two candidates drawn from p, the one with g = 1 wins, ties broken by a coin. Averaged over random g-values, what is the probability that token x is the output?

*Answer:* Exactly $p(x)$. Both candidates are x with probability $p(x)^2$. Otherwise x is one of two different candidates with probability $2p(x)(1-p(x))$ and wins half the time (its g is independent of the opponent's), contributing $p(x)(1-p(x))$. The total is $p(x)^2 + p(x) - p(x)^2 = p(x)$. With two competitors per match the tournament is **single-token non-distortionary**; the paper proves this and notes that more than two competitors per match makes it distortionary but stronger.

The same reasoning shows how much evidence one layer adds. The two candidates are the same token with probability $\sum_i p_i^2$, and then the output's g-value is a fair coin with mean 1/2. Otherwise their g-values are independent coins and the winner shows a 1 unless both are 0, so the mean is 3/4. Adding the two cases, one half of $\sum_i p_i^2$ plus three quarters of $(1 - \sum_i p_i^2)$ simplifies to one half plus one quarter times $(1 - \sum_i p_i^2)$:

$$
\mathbb{E}\big[g_1(x_t)\big] = \frac{1}{2} + \frac{1}{4}\Big(1 - \sum_i p_i^2\Big)
$$
*Expected layer-1 g-value of the output. For p = (0.4, 0.3, 0.2, 0.1) the sum of squares is 0.30, giving 0.675 instead of 0.5. A fully confident model gives 0.5: no evidence.*

Detection computes the mean g-value over all $T$ tokens and $m$ layers, $\text{Score}(x) = \frac{1}{mT}\sum_t \sum_\ell g_\ell(x_t, r_t)$. Under the null, with repeated contexts skipped, the g-values are independent Bernoulli(0.5) bits, because the $g_\ell$ are independent pseudorandom functions, so the mean has standard deviation $0.5/\sqrt{mT}$ and the sum is Binomial$(mT, 0.5)$. A score of 0.53 over 200 tokens and 30 layers: $mT = 6000$, standard deviation 0.00645, $z = 4.65$, p about $1.7 \times 10^{-6}$ (the exact binomial tail agrees, $1.8 \times 10^{-6}$). With one layer the same 0.53 gives only $z = 0.85$. The paper turns this mean into a p-value, and also proposes a weighted mean, because later layers carry less evidence, and a learned Bayesian score that does better. Experiments generally use $m = 30$ layers.

Production results reported in the paper:

- A live Gemini experiment over about 20 million watermarked and unwatermarked responses found thumbs-up rates differing by 0.01% and thumbs-down by 0.02%, both statistically insignificant. SynthID-Text was then used to watermark Gemini and Gemini Advanced.
- On Gemma 7B-IT (the instruction-tuned, 7-billion-parameter Gemma model) served on 4 TPU v5e chips, latency rose from 15.527 to 15.615 ms per token with 30-layer tournaments (0.57%), versus 0.26% for Gumbel and 0.28% for Soft Red List sampling.
- An algorithm combines watermarking with **speculative sampling**, which production systems use for speed: a small draft model proposes several tokens, and the large model checks them all in one pass, accepting or resampling so the output still follows the large model's distribution.

```
from transformers import AutoModelForCausalLM, AutoTokenizer, SynthIDTextWatermarkingConfig

tok = AutoTokenizer.from_pretrained("repo/id")
model = AutoModelForCausalLM.from_pretrained("repo/id")

cfg = SynthIDTextWatermarkingConfig(
    keys=[654, 400, 836, 123, 340, 443, 597, 160, 57],  # one key per tournament layer; use 20-30, keep secret
    ngram_len=5,                                        # seed from the previous 4 tokens
)
inputs = tok(["your prompt"], return_tensors="pt")
out = model.generate(**inputs, watermarking_config=cfg, do_sample=True, max_new_tokens=200)
```
*Open-source release in Hugging Face Transformers (v4.46.0 onward). The blog recommends 20 to 30 random keys and ngram_len 5 (a hash window of 5 tokens: the 4 previous ones plus the scored one); detection uses a Bayesian detector you train on your own watermarked and unwatermarked outputs.*

> **key:** Green lists shift probabilities toward a keyed subset (distortionary). Gumbel sampling and two-competitor tournaments keep each token's distribution exact and hide the signal in correlations between chosen tokens and keyed random values. All of them need entropy to work.

**Quiz:** A SynthID-style tournament is run with 3 candidates per match instead of 2, to strengthen the watermark. What changes?
A. Nothing: any tournament preserves the model's distribution
B. The watermark gets weaker because ties are more common
C. Detection now requires running the language model
D. The watermark gets stronger but the output distribution is no longer exactly the model's, so quality can drop

*Answer:* D. The watermark gets stronger but the output distribution is no longer exactly the model's, so quality can drop. The paper proves two competitors per match is single-token non-distortionary and that more competitors make tournament sampling distortionary, with a stronger watermark. That is SynthID's distortionary configuration. Detection still only needs the key and the g-functions.

**Quiz:** A watermarked model answers "What is 17 x 3?" with "51". Why will SynthID's mean g-value for this answer be close to 0.5?
A. The tournament only runs on outputs longer than 200 tokens
B. The model is almost certain of each token, so all candidates in the tournament are the same token and every match is decided by a coin flip
C. Numbers are excluded from the vocabulary hash
D. g-values are reset at the start of each response

*Answer:* B. The model is almost certain of each token, so all candidates in the tournament are the same token and every match is decided by a coin flip. When p is concentrated on one token, all 2^m candidates are that token, so the output is fixed regardless of the g-values. The output's g-values are then just the token's pseudorandom values, averaging 0.5. Factual, low-entropy answers carry little watermark.

## Lesson 6: Second-generation text watermarks: unbiased, semantic, code, multi-bit

The schemes so far leave four gaps that the attacks lesson will make concrete. Green lists change the output distribution. Paraphrases swap tokens and erase token-level evidence. Code is mostly forced tokens, so there is little entropy to mark. And a detector answers only yes or no, never which user or which model. Since 2023 each gap has its own family of schemes. Tiny example to keep in mind throughout: the four-token distribution sat 0.4, ran 0.3, slept 0.2, on 0.1.

**Unbiased watermarks** (Hu et al., 2023) make the same promise as Gumbel sampling, in a form that fits any sampler: averaged over the random watermark key $E$, the reweighted distribution $R_E(P)$ must equal $P$ exactly. **delta-reweight** uses the keyed uniform number to do inverse transform sampling (lay the probabilities end to end on [0, 1] and output the token whose interval holds the number), so for one key the output is a single certain token, yet across keys each token appears with its original probability. **gamma-reweight** shuffles the vocabulary with the key, lays the probabilities end to end on [0, 1] in that order, rejects the left half and doubles the right half.

$$
\mathbb{E}_{E}\big[R_E(P)\big] = P \qquad \text{gamma-reweight: } F'(i) = \max\big(2F(i) - 1,\, 0\big)
$$
*The unbiased condition, and the gamma-reweight rule: F(i) is the cumulative probability up to token i in the keyed order; the new probability of each token is the jump in F' across its interval.*

**Animation: gamma-reweight on sat 0.4, ran 0.3, slept 0.2, on 0.1**
1. The model's distribution before watermarking.
2. Key order slept, on, sat, ran: slept and on fill [0, 0.3], inside the rejected left half, so they drop to 0. sat covers [0.3, 0.7] and keeps 0.4; ran covers [0.7, 1] and doubles to 0.6.
3. Key order sat, ran, slept, on: now sat is rejected and the others gain: ran 0.4, slept 0.4, on 0.2. Each single key distorts a lot.
4. Averaged over all 24 key orders (computed exactly), the distribution is 0.4, 0.3, 0.2, 0.1 again. That is all unbiased means: the bias is invisible only when you average over keys.

Unbiasedness has a price at detection, and this is the real difference from Gumbel sampling, which scores with the key alone. Hu et al.'s strongest test is a log likelihood ratio of watermarked versus original probabilities, which needs the language model (and ideally the prompt) at detection time. Like every scheme here, it also has nothing to work with at zero entropy: the authors list this as the main limitation.

**Undetectable watermarks** (Christ, Gunn and Zamir, 2023) make the strongest promise: without the key, no efficient algorithm can tell watermarked outputs from the model's, even when it chooses prompts adaptively, assuming one-way functions exist (the standard cryptographic assumption). The construction samples normally until the response has collected enough **empirical entropy** (minus the log probability of what was actually generated), then uses that text as a seed for a pseudorandom function that drives later tokens. Contrast this with seeding from the last few tokens: the same context then always gives the same output, which a user who queries twice can notice.

> **warn:** Unbiased per token over keys (Gumbel, delta- and gamma-reweight, two-competitor tournaments; lost when a context repeats unless it is masked), distortion-free over whole responses (Kuditipudi's random offsets, SynthID with repeated-context masking) and undetectable to an adaptive querier (Christ et al.) are three different promises. None of them makes a watermark harder to remove: Christ et al. show that any undetectable watermark can be removed if the user can choose the start of the response, by generating one token at a time.

**Unigram-Watermark** (Zhao et al., 2023) goes the other way: one fixed green list for every position: context width $h = 0$, meaning no previous token seeds the list. The authors prove it is twice as robust to edits as context-seeded green lists, since an edit can only change the edited token's color, and it shrugs off the emoji attack because no list depends on a neighbor. The cost is the one from the first lesson's quiz: a fixed list is the easiest to estimate from word counts. In the [paper's](https://arxiv.org/abs/2306.17439) own test, comparing token frequencies over 0.7 million watermarked tokens with human text gave useful but imperfect guesses; even knowing every green token, automated synonym swaps only cut detection AUC (the chance a random watermarked text outscores a random human one; 1 is perfect, 0.5 guessing) to 0.84, while raising perplexity from 45 to 193.

**SemStamp** (Hou et al., 2023) moves the watermark from tokens to sentence meaning. A sentence encoder maps each sentence to a vector. **Locality-sensitive hashing** (LSH) with $d$ random hyperplanes turns the vector into $d$ bits, one per side of each hyperplane, so similar sentences tend to get the same bits and the space splits into $2^d$ regions. The previous sentence's bits seed a split of those regions into valid and blocked ones, a fraction $\gamma$ valid. The model then proposes whole sentences, by rejection sampling, until one lands in a valid region and away from the hyperplane boundaries (a margin). Detection is a z-test on the count of valid sentences. With $d = 3$ there are 8 regions and 2 are valid at $\gamma = 0.25$. A paraphrase that keeps the meaning keeps the region, so the signal survives; the price was generation about 20.9 times slower in the paper's setting with margin 0.02.

**Animation: SemStamp: rejection sampling sentences into valid regions**
1. The previous sentence is encoded and hashed to 3 bits; those bits seed which 2 of the 8 semantic regions count as valid for the next sentence.
2. The model proposes a full sentence. If its region is blocked, or it sits too close to a hyperplane, it is thrown away and the model samples again. This loop is why generation is slower.
3. An accepted sentence sits in a valid region. A detector with the encoder and the LSH key recomputes each sentence's region and counts how many are valid, exactly like counting green tokens, but per sentence.

**SWEET** (Lee et al., 2023) targets code, where most tokens are forced by syntax. It applies the green list bonus only at steps whose next-token entropy is above a threshold, and the detector recomputes those entropies with the code model and runs the z-test only on the high-entropy tokens. On HumanEval (164 hand-written Python problems with unit tests) with the open StarCoder code model, when each method could lose up to about 10% of pass@1 (the share of problems whose first sampled program passes the tests), SWEET reached detection AUROC 0.943 while losing only 2.4%, against 0.822 for the plain green list. A simplified example shows why: a 60-token function where 45 tokens are forced and land green at chance (11 of them), and 15 are real choices the watermark pushed green (12 of them).

**Animation: Simplified code example: what entropy filtering does to z**
1. Scoring all 60 tokens: 23 green against 15 expected at gamma 0.25, z = 2.39. The 45 forced tokens add noise but no signal.
2. Scoring only the 15 high-entropy tokens: 12 green against 3.75 expected, z = 4.92 (exact binomial p = 1.2e-5). Same text, same key; the filter removes coin flips that could never carry evidence.

**Multi-bit watermarks** answer which user, not just whether. Three Bricks turns any zero-bit scheme into a multi-bit one with a key per message: decode by testing every key and take the lowest p-value $p$; the global p-value becomes $1 - (1-p)^M$ for $M$ possible messages. Simulating users of Guanaco-7B, the authors identified the right one among $10^5$ users half the time at a false positive rate of $10^{-6}$. [MPAC](https://arxiv.org/abs/2308.00221) (Yoo et al.) splits the work by position instead: the context hash picks which part of the message this token carries, and the vocabulary is cut into $r = \lfloor 1/\gamma \rfloor$ colored lists, so with $\gamma = 0.25$ each token carries one base-4 digit. An 8-bit message such as 10 01 11 00 becomes four digits, 2 1 3 0, at four positions. The decoder counts, for each position, how many tokens fell in each colored list and takes the largest.

**Animation: MPAC decoding: token counts per position and colored list**
1. Simplified simulation: 48 tokens, each assigned a random position; with probability 0.6 it falls in the list that position's digit favors, otherwise in a random list. Each cell counts tokens.
2. Take the largest count in each row: lists 2, 1, 3, 0. That is the message 10 01 11 00, recovered from 48 tokens.
3. Position 0 won only 6 to 4 on 10 tokens. With fewer tokens per position, digits flip; bit accuracy grows with text length, and more bits need more text.

**Publicly detectable watermarks** (Fairoze et al., 2023) remove the shared secret from detection. The generator signs a hash of the first stretch of tokens with a private signing key, adds error correction, and then embeds each bit of the result into the next block of tokens by rejection sampling, so that a hash of each block equals the wanted bit. Anyone with the public key can recover the bits and verify the signature, but nobody without the private key can forge it. The cost is length: a BLS signature plus error correction is a few hundred bits, and every bit needs its own block of tokens with enough entropy.

Pang et al. (*No Free Lunch in LLM Watermarking*, NeurIPS 2024) show the design choices fight each other. A watermark robust to edits allows **piggyback spoofing**: take watermarked text, change a few tokens to make it false or toxic, and it still detects as the provider's. Using many keys resists stealing the watermark pattern but makes removal easier. A public detection API helps users but lets attackers probe it to remove or spoof. Their guidelines: do not use a robust watermark alone as proof of authenticity; pair it with signatures; rate-limit queries, watch for anomalies and verify users; and add noise to public detection answers, a defense inspired by differential privacy.

**Animation: Which scheme gives which property (1 = yes)**
1. Exact dist.: the output distribution is unchanged on average over keys (Gumbel, SynthID's two-competitor setting, Hu), under an entropy assumption (Fairoze) or to any efficient observer (Christ et al.).
2. LM to detect: Hu et al.'s likelihood ratio and SWEET's entropy filter need the language model at detection. The rest need only the text, a tokenizer or encoder, and a key.
3. Only MPAC here carries a message such as a user id, and only Fairoze et al. can be checked by anyone without a secret. SemStamp is the only one marking sentences instead of tokens, which is where its paraphrase robustness comes from.

**Quiz:** A code assistant provider must detect its own outputs in 30-line functions submitted to a coding contest. It keeps the model and the key private. Which scheme family fits best?
A. Unigram-Watermark, because one fixed list works on any length
B. Publicly detectable signatures, because contests are public
C. Entropy-aware green lists such as SWEET: watermark and score only high-entropy tokens, using the provider's own model to recompute entropies at detection
D. SemStamp, because code is written in sentences

*Answer:* C. Entropy-aware green lists such as SWEET: watermark and score only high-entropy tokens, using the provider's own model to recompute entropies at detection. Short code is dominated by forced tokens, so scoring everything drowns the signal. SWEET needs the model at detection, which is fine for a provider detecting its own outputs. Public signatures need hundreds of bits of entropy, more than a short function has, and code has no natural sentences.

**Quiz:** A watermark is made very robust to edits. What new risk does No Free Lunch point out?
A. The watermark becomes easy to remove with paraphrasing
B. Piggyback spoofing: an attacker can edit a few words of watermarked text to change its meaning, and the result is still detected as the provider's
C. The detector needs the language model
D. Text quality always drops

*Answer:* B. Piggyback spoofing: an attacker can edit a few words of watermarked text to change its meaning, and the result is still detected as the provider's. Robustness means small edits keep the signal, including malicious edits. So a robust watermark can be made to vouch for text the provider never wrote. That is why the authors pair robust watermarks with signature-based, fragile ones for authenticity.

> **key:** Each second-generation scheme buys one property with another: exact distributions with model-dependent tests or zero robustness gains, paraphrase robustness with slow rejection sampling, code detection with model access, user ids with more text, public verification with long outputs. Pick the property your use case cannot live without.

## Lesson 7: Attacks on text watermarks: edits, paraphrase, spoofing and stealing

A watermark has to survive a user who wants to remove it. Kirchenbauer et al. group attacks into **insertions**, **deletions** and **substitutions** of tokens. Because each green list depends on the previous token, a single edit can hurt twice: the edited token may be red, and the token after it now gets a different, freshly randomized green list.

The cleverest attacks make the model do the work. In the **emoji attack** (credited to Riley Goodside), the user asks the model to put an emoji after every word, then deletes the emojis. Each real word's green list was seeded by an emoji, so after deletion every word is rescored against a list seeded by a different predecessor.

**Animation: The emoji attack on a 1-token-context watermark**
1. The model was asked to write an emoji (E) after every word. It generated with the watermark on, so each word was chosen to be green given the E before it.
2. The user deletes every E. The detector now scores cat given the, ran given cat, and so on: pairs that never appeared during generation. Each word is green only by chance, with probability gamma, and z falls to around 0.

Other surface tricks include **homoglyphs** (Cyrillic letters that look Latin), zero-width characters, and edits that change how neighboring words tokenize. The paper's defense is to normalize text before hashing. Generative attacks like the emoji trick can be discouraged by training the model to refuse them, but they remain the strongest attacks the authors list.

**Paraphrasing** is the most practical attack. Krishna et al. (2023) built DIPPER (discourse paraphraser), an 11B-parameter paraphraser. On GPT2-XL generations it cut watermark detection from 100% to 57.2% at a 1% false positive rate, and DetectGPT from 70.3% to 4.6%. DetectGPT is a post hoc detector that needs no training: machine text tends to sit at a peak of the model's log-probability, so it flags a passage whose log-probability drops sharply when small pieces are rewritten. They still found watermarking the most resilient of the detectors they attacked. Kirchenbauer et al. measured an automated attack that swaps words using T5-Large, Google's Text-to-Text Transfer Transformer, trained to fill in masked spans of text. They score detection by **AUC**, the area under the ROC (receiver operating characteristic) curve, which plots the detection rate against the false positive rate as the z threshold moves. That area equals the probability that a randomly chosen watermarked text gets a higher z than a randomly chosen human one, so 1 is perfect and 0.5 is guessing:

**Animation: Detection AUC under a T5 word replacement attack**
1. Detection AUC as the attacker replaces a growing fraction of words: 0.998, 0.988, 0.954, 0.838, 0.696. Replacing 10% barely matters.
2. The price: perplexity of the attacked text rises from 6.3 (no attack) to 13.1, 21.2, 28.4 and 33.9. Scrubbing the watermark with a weaker model visibly degrades the text.

Paraphrases also leak. In the ICLR 2024 reliability study, even strong human paraphrases of watermarked text were detected after about 800 tokens on average at a $10^{-5}$ false positive rate, because rewrites keep n-grams of the original. When 150 watermarked tokens were pasted into a 600-token human passage, detection AUC stayed above 0.95.

> **warn:** The context width $h$ (how many previous tokens seed the green list) is a tradeoff. With $h = 1$ an attacker can learn many red lists by querying a detector; brute force needs about $|V|^{1+h}$ queries ($|V|$ is the vocabulary size). But with $h = 5$, one edited token re-randomizes 5 downstream lists, adding about 2.5 red tokens in expectation at $\gamma = 0.5$ (**attack amplification**). The paper suggests $h = 2$ or 3, or its variant that also hashes the candidate token itself (later named SelfHash).

Watermarks have structural limits too. Sadasivan et al. (2023) show **recursive paraphrasing** can sharply lower detection, and that an attacker can infer the hidden signature well enough to **spoof** it, making human text look watermarked. The SynthID paper lists stealing, spoofing and scrubbing as open problems. A watermark only covers providers who apply it, and open-weight models can be run with it switched off. A missing watermark never proves a human wrote the text.

**Stealing by querying.** Jovanovic, Staab and Vechev ([ICML 2024](https://arxiv.org/abs/2402.19361)) showed the green-list rules can be approximately reverse-engineered through the API alone. The attacker collects many watermarked responses and compares how often each token follows a short context there with how often it does in non-watermarked text, which can come from the attacker's own model: tokens much more frequent in watermarked text are probably green after that context. The same estimate helps **spoofing** and, a finding the authors were first to report, **scrubbing**, by steering a rewrite away from likely-green tokens. They report both against state-of-the-art schemes for under 50 US dollars of queries, with average success over 80%. On defences, rotating among a few secret keys per response did not stop their attacker; they suggest distortion-free schemes (lesson 5) may resist better, since the attack relies on seeing the watermark's effect on the token distribution.

Watermarks can also be learned. Gu et al. (ICLR 2024) show **watermark distillation**: fine-tune a student on a watermarked teacher's outputs, or on its watermarked next-token distributions, and the student emits the watermark with no special decoder; strongly distorting settings were learned with median p-values of $10^{-4}$ or less. Their spoofing proof of concept fine-tuned Alpaca-7B on Llama 2-Chat 7B's watermarked answers (green list, $h = 1$, $\gamma = 0.25$, $\delta = 2$): the victim answered 0% of harmful questions, the copy 71%, and those harmful answers detected as the victim's with a median p-value of 0.002. The flip side is **radioactivity** (Sander et al., 2024): a model fine-tuned on watermarked text keeps a measurable trace, detected with p below $10^{-5}$ when only 5% of the fine-tuning data was watermarked, when the tester can read the suspect model's output logits (open-weight access).

**Quiz:** A provider uses a green list seeded by the previous 5 tokens (h = 5, gamma = 0.5). An attacker edits 1 token in the middle of a long text. Roughly how many extra red tokens does that one edit create, in expectation?
A. 2.5
B. 0.5
C. 1
D. 5

*Answer:* A. 2.5. The edited token changes the seed for the next 5 positions, and each of those tokens is then green only by chance (probability 0.5), so about 2.5 extra red tokens. That is what the paper calls attack amplification, and why a small h or the self-hash scheme is suggested.

**Quiz:** A provider notices that a competitor's open-weight model emits text with the provider's watermark at p = 1e-8 over many prompts. What is the most defensible conclusion?
A. The competitor's model was very likely trained or fine-tuned on the provider's watermarked outputs
B. Every text that model writes was generated by the provider
C. The provider's key has leaked, so detection is now useless for everyone
D. Nothing: watermarks cannot pass through training

*Answer:* A. The competitor's model was very likely trained or fine-tuned on the provider's watermarked outputs. Radioactivity and watermark distillation both say the signal survives training, so a strong, consistent signal is evidence of training on the provider's outputs. It does not make the provider the author of any single text: the same mechanism is what makes spoofing possible.

> **key:** Text watermarks fail in four ways: edits that re-randomize the seeds, meaning-preserving rewrites, spoofing that plants the signal in text the provider never wrote, and stealing by learning the pattern. Treat a positive detection as statistical evidence about origin, not proof of authorship, and a negative one as weak evidence at best: it says nothing about other models or about edited text.

## Lesson 8: Watermarking images, audio and video

Images, audio and video have no tokens to choose between, so watermarks work in a different place. A **post-hoc** watermark adds a small, learned change to the finished pixels or samples. An **in-model** watermark changes the generator itself, so every output carries the mark with no separate step. Both usually carry a short bit string, say the 16 bits 1011 0010 1110 0101, and detection compares the bits read back with the bits expected. The question in every design is the same as for text: which edits must the signal survive, and how do you set a threshold with a known false positive rate.

**HiDDeN** (Zhu et al., 2018) is the template for learned post-hoc marks. An **encoder** network takes a cover image and an $L$-bit message, copied across every spatial position so each filter sees the whole message, and outputs an encoded image of the same size. A **noise layer** then distorts it: dropout, cropout, crops, Gaussian blur, and two differentiable stand-ins for JPEG (JPEG-Mask and JPEG-Drop, which zero high-frequency coefficients), because real JPEG rounding has no useful gradient. A **decoder** recovers the bits through convolutions and global average pooling, so it accepts any image size. An **adversary** network tries to tell encoded from cover images, which pushes the changes toward invisibility. The paper trained on 128 by 128 images with $L = 30$ bits; a combined model, with a different noise layer for each minibatch, became robust to all the distortions at once.

$$
\min_{\theta,\phi}\; \mathbb{E}\Big[\tfrac{1}{L}\lVert M_{in} - M_{out}\rVert_2^2 \;+\; \lambda_I\,\tfrac{1}{CHW}\lVert I_{co} - I_{en}\rVert_2^2 \;+\; \lambda_G \log\big(1 - A(I_{en})\big)\Big]
$$
*HiDDeN's loss for encoder (theta) and decoder (phi): recover the message, keep the encoded image close to the cover, and fool the adversary A. The paper used lambda_I = 0.7 and lambda_G = 0.001.*

**Animation: HiDDeN: train the mark to survive the noise you expect**
1. The encoder mixes the message into the cover image and outputs an image that should look unchanged.
2. During training a noise layer attacks the encoded image with the distortions the mark must survive. Whatever the decoder can still read after this is, by construction, robust to those edits.
3. The adversary scores how detectable the change is. Gradients from all three losses train the encoder and decoder together; the noise layer itself has no parameters.

[StegaStamp](https://arxiv.org/abs/1904.05343) (Tancik et al., 2019) pushes the noise layer to the physical world: perspective warps, motion and defocus blur, color shifts, noise and JPEG, so a mark survives being printed and photographed. It encodes 100 bits and keeps 56 after BCH error-correcting codes, recovering 95% of the encoded bits in real-world captures. **Stable Signature** (Fernandez et al., 2023) is in-model: it fine-tunes only the decoder of a latent diffusion model, the network that turns latents into pixels, so every image it produces carries one fixed 48-bit signature that a pre-trained HiDDeN-style extractor reads. The fine-tuning uses under 500 images and takes about a minute on one GPU. Detection counts the matching bits $M$ and flags the image if $M \ge \tau$. For an unwatermarked image each extracted bit matches by chance, so $M$ is Binomial(48, 0.5).

**Animation: Reading 16 bits back after an edit (illustration)**
1. Straight after generation the extractor reads all 16 bits correctly. For an unrelated image, all 16 matching happens with probability 0.5^16 = 1.5e-5.
2. After a heavy JPEG and crop, two bits flip (made-up positions; this is an illustration, not a measurement). 14 of 16 match.
3. Is 14 of 16 evidence? A random image matches at least 14 bits with probability 0.0021: about 1 in 480 unrelated images would pass. Sixteen bits cannot reach a false positive rate in the millionths even with all 16 matching (1.5e-5); Stable Signature uses 48.

$$
\text{FPR}(\tau) = P(M \ge \tau) = \sum_{j=\tau}^{48} \binom{48}{j} 2^{-48}, \qquad P(M \ge 41) = 3.1 \times 10^{-7}, \quad P(M \ge 44) = 7.6 \times 10^{-10}
$$
*Computed by script. tau = 41 is the smallest threshold below a 1e-6 false positive rate, the paper's choice for one model. Tracing 1000 users needs about 1e-9 per user, giving tau = 44.*

At a false positive rate of $10^{-9}$ (for one model, tau = 44) the paper reports: on unmodified images Stable Signature detects 99% of generated images while flagging only 1 vanilla image in $10^9$; at the same false positive rate it detects 84% after a crop that keeps 10% of the image, and 65% after a crop combined with a color shift and JPEG compression.

**Tree-Ring** (Wen et al., 2023) leaves the pixels alone and marks the starting point. A diffusion model makes an image by starting from random Gaussian noise and removing noise step by step. Tree-Ring writes a key into the **Fourier transform** (the frequency view) of that starting noise, inside a circular mask around the low frequencies. The Rings variant uses concentric rings with a constant value per ring, drawn from a Gaussian so the noise still looks like noise. Generation then runs unchanged with **DDIM**, a deterministic sampler that can also be run backwards. To detect, run DDIM inversion on the image to estimate the starting noise, take its Fourier transform, and measure the L1 distance to the key inside the mask; under the null the recovered noise is Gaussian, which gives a p-value. Rotating an image rotates its Fourier transform, so rings survive rotation.

**Animation: Tree-Ring: a key in the frequencies of the starting noise**
1. Start from ordinary Gaussian noise and move to the frequency view with a Fourier transform.
2. Overwrite a small circle of low frequencies with the ring key. Each ring has one value, so rotating the pattern leaves it unchanged.
3. Transform back and run the normal DDIM sampler. Nothing in the model changes; the image looks like any other sample, because the mark lives in the starting point, not in added pixels.
4. Someone crops, rotates or recompresses the image.
5. The owner runs DDIM backwards to estimate the starting noise, takes its Fourier transform and compares the circle with the key. A small L1 distance means a tiny p-value. Detection needs the diffusion model, so only its owner can run it.

**Regeneration attacks** (Zhao et al., 2023) add noise to an image and rebuild it with a VAE (a network that compresses an image to a latent and decodes it back) or a diffusion model. The authors prove this removes any watermark that is only a small pixel perturbation, and measured over 99% removal for DwtDctSvd, RivaGAN and an SSL watermark; StegaStamp held out longest because its perturbation is larger and more visible. Tree-Ring stayed detected at a true positive rate of at least 0.994 at 1% false positives under every regeneration attack they ran, because it changes what is drawn. The [WAVES](https://arxiv.org/abs/2401.08573) benchmark (An et al., 2024) then stress-tested StegaStamp, Stable Signature and Tree-Ring with 26 attacks. Stable Signature fell to almost all regeneration attacks, since a VAE with a different decoder bypasses the fine-tuned one that holds the mark. Unlike Zhao et al., WAVES found a single diffusion or VAE regeneration also cut Tree-Ring's detection at a 0.1% false positive rate, and adversarial attacks (a surrogate detector, or an embedding attack through the same public VAE) hurt it most.

**Audio** has its own twist: a clip may be partly synthetic. [AudioSeal](https://arxiv.org/abs/2401.17264) (San Roman et al., 2024) trains a generator and a detector jointly with a localization loss, so the detector scores every sample and can mark AI-generated segments at a resolution of 1/16,000 of a second; its single-pass detector is up to two orders of magnitude faster than WavMark, which searches for a synchronization pattern repeated every second. **Video** adds codecs and cost: [Video Seal](https://arxiv.org/abs/2412.09492) (Fernandez et al., 2024) trains with differentiable augmentations including H.264 compression, and uses temporal watermark propagation, embedding only every $k$-th frame and copying that frame's watermark change to the next $k - 1$ frames. In production, Google's [SynthID](https://deepmind.google/models/synthid/) page describes watermarks across images, video, audio and text, with checks for images, video and audio in Gemini and a public SynthID Detector portal.

> **key:** Post-hoc pixel marks are cheap and model-agnostic but live in a thin perturbation that regeneration can wash out. In-model marks are tied to one generator: Stable Signature to its decoder, which a different VAE bypasses; Tree-Ring to the starting noise, which resists mild regeneration better but needs the model to detect. Every image scheme sets its threshold with the same binomial or Gaussian null as text.

**Quiz:** An attacker noises a generated image and re-denoises it with an off-the-shelf diffusion model. Which watermark is most likely to still be detected?
A. A pixel-domain post-hoc watermark such as DwtDctSvd, because it is spread across every pixel
B. Stable Signature, because it is built into the generator
C. Tree-Ring, because it is encoded in the starting noise that determines the image's content, and regeneration keeps the content
D. None can survive: regeneration provably removes all watermarks

*Answer:* C. Tree-Ring, because it is encoded in the starting noise that determines the image's content, and regeneration keeps the content. The proof covers watermarks that are small pixel perturbations; regeneration keeps content and drops such perturbations. Stable Signature's mark sits in the original VAE decoder's output, so a different decoder washes it out. Tree-Ring changes the content itself and held near 1 in Zhao et al.'s tests, though WAVES found regeneration and latent attacks can still cut it.

**Quiz:** A platform traces images to 1000 user accounts, each with its own 48-bit Stable Signature, and wants a global false positive rate below 1e-6. Roughly how many of the 48 bits must match the best user's signature?
A. At least 24, the chance level
B. At least 41, the single-model threshold
C. All 48
D. At least 44, because the per-user rate must be near 1e-9 so that 1000 tests still total under 1e-6

*Answer:* D. At least 44, because the per-user rate must be near 1e-9 so that 1000 tests still total under 1e-6. Testing 1000 signatures multiplies the chances of a false match by about 1000, so each test needs about 1e-9. P(M >= 44) = 7.6e-10 meets it and P(M >= 43) = 6.8e-9 does not. The paper uses tau = 44 for N = 1000. Requiring all 48 would reject too many genuinely watermarked but edited images.

## Lesson 9: Provenance in practice: soft bindings, C2PA and the EU AI Act

A watermark is statistical evidence; a signature is a cryptographic statement. Deployments use both, and the place they meet is the C2PA standard. The osint-investigations course (lesson 8, on verifying images and claims; optional, not a prerequisite here) covers how an investigator should read Content Credentials and why a missing manifest proves nothing; this lesson covers the part specific to watermarks: how an invisible mark lets a stripped file find its credentials again.

In the C2PA specification, a **manifest** holds **assertions** (for example an action `c2pa.created` with the IPTC (International Press Telecommunications Council) digital source type `trainedAlgorithmicMedia` for generative AI output). The assertions go into a **claim** that the signer signs with an X.509 certificate, the standard public key certificate format used on the web, and a **hard binding** (a cryptographic hash) ties the manifest to the exact bytes of the asset. Manifests are stored in JUMBF (JPEG Universal Metadata Box Format) boxes inside JPEG, PNG, MP4 and other formats. A **soft binding** is a content identifier that is either not statistically unique, a **fingerprint** such as a perceptual hash, or embedded as an invisible watermark; it lets a validator find the manifest again in a repository when the embedded copy is stripped or the file is re-encoded.

```
// One manifest, simplified to its parts (the real store is CBOR in JUMBF boxes)
assertions:
  c2pa.actions.v2:
    actions: [{ action: "c2pa.created",
                digitalSourceType: "http://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia" },
              { action: "c2pa.watermarked.bound" }] // watermark inserted for soft binding
  c2pa.hash.data:                                   // hard binding: exact bytes
    alg: "sha256", hash: <32 bytes>, exclusions: [<byte range holding the manifest>]
  c2pa.soft-binding:                                // required with c2pa.watermarked.bound
    alg: <id from the C2PA soft binding algorithm list>
    blocks: [{ scope: {}, value: <watermark payload, e.g. a lookup id> }]
claim (c2pa.claim.v2):
  instanceID, claim_generator_info,
  created_assertions: [<hashed URI of each assertion above>]
signature: COSE_Sign1 over the claim, with the signer's X.509 certificate chain
```
*A simplified manifest for a generated image, labels from the current C2PA 2.5 specification (2.2 used c2pa.watermarked, now deprecated). CBOR is a binary JSON-like encoding; COSE_Sign1 is a signed-message format for it. Fingerprints are taught in the near-duplicate-image-search course.*

A validator checks these things (section 15 of the 2.2 specification, section 14 of the current 2.5, which lists the phases in no particular order): locate the active manifest; locate and validate the claim; validate the claim signature against the certificate chain and the trust list; check the time-stamp and certificate revocation information; check that every assertion's hash matches the hashed URI in the claim; validate ingredients; and finally validate the asset's content with the hard binding. If the pixels changed, the last step fails with `assertion.dataHash.mismatch`; if the manifest was stripped, there is nothing to locate. The specification says a soft binding shall not be used as a hard binding: a recovered manifest describes a file whose content is close to this one, found through the watermark, not these exact bytes. A **Durable Content Credential** is one with at least one soft binding that makes it discoverable in a manifest repository.

**Animation: Content credentials through an upload that strips metadata**
1. The tool builds a manifest saying the image was created by a generative model, hashes the image bytes (hard binding), signs the claim, and embeds the manifest in the file. It also registers the manifest under a soft binding.
2. The image is uploaded. Like many pipelines, the platform re-encodes it and drops the embedded metadata, so the manifest no longer travels with the file.
3. The validator finds no embedded manifest but reads the invisible watermark, looks up the matching manifest, and checks its signature against trusted certificates. Simplified: the spec also covers time-stamps, revocation and ingredient checks.

Policy is why providers ship both. [Article 50(2)](https://artificialintelligenceact.eu/article/50/) of the EU AI Act (Regulation (EU) 2024/1689) requires providers of AI systems that generate synthetic audio, image, video or text to ensure the outputs are **marked in a machine-readable format and detectable** as artificially generated or manipulated, with solutions that are effective, interoperable, robust and reliable as far as technically feasible. The duty does not apply where a system only assists standard editing or does not substantially alter the input, or where use is authorised by law to fight crime. Recital 133 names the candidate techniques: watermarks, metadata identifications, cryptographic methods for proving provenance and authenticity, logging methods and fingerprints, alone or combined. These duties apply from 2 August 2026 (generative systems already on the market before then had until 2 December 2026, under the 2026 AI Omnibus), and the Commission's voluntary Code of Practice on marking and labelling AI-generated content (final, 10 June 2026) helps show compliance. No technique meets all four adjectives: metadata strips easily; watermarks are statistical and spoofable.

> **key:** Watermarks are statistical evidence woven into content; content credentials are signed claims attached to a file. Metadata is easy to strip but cryptographically strong; watermarks survive some edits but can be scrubbed, spoofed or never applied. Real deployments combine them.

**Quiz:** A news site wants to show readers whether a photo came from a generative model. Which combination best matches what each tool can and cannot do?
A. Use only an invisible watermark: it proves who made the image and cannot be removed
B. Use only C2PA metadata: the hard binding hash survives re-encoding
C. Use C2PA for signed, detailed provenance, plus a watermark as a soft binding to recover the manifest when metadata is stripped, and treat a missing signal as unknown rather than human-made
D. Run a post hoc AI-image classifier instead, since it needs no cooperation from the generator

*Answer:* C. Use C2PA for signed, detailed provenance, plus a watermark as a soft binding to recover the manifest when metadata is stripped, and treat a missing signal as unknown rather than human-made. A hard binding hash breaks when bytes change, which is why C2PA defines soft bindings. Watermarks can be scrubbed or spoofed and say little on their own. Post hoc classifiers lack calibrated false positive guarantees. Absence of any signal is not evidence of human authorship.

**Quiz:** A generated image with a C2PA manifest and an invisible watermark is uploaded to a platform that re-encodes it and drops all metadata. A validator later reads the watermark and recovers the manifest from a repository. What can it truthfully report?
A. The file is byte-for-byte the signed original
B. A signed manifest was found through the watermark; it describes a closely matching original, not these exact bytes, and the watermark is statistical evidence that could be spoofed
C. Nothing, because a re-encoded file can never be linked to its credentials
D. The image is human-made, since its embedded manifest is gone

*Answer:* B. A signed manifest was found through the watermark; it describes a closely matching original, not these exact bytes, and the watermark is statistical evidence that could be spoofed. The hard binding cannot match re-encoded bytes, and the specification forbids treating a soft binding as a hard one. The recovered manifest is still validly signed, so it says who made the original and how. How much to trust the link depends on how hard the watermark is to forge.

## Sources

- [Kirchenbauer et al., A Watermark for Large Language Models](https://arxiv.org/abs/2301.10226)
- [Kirchenbauer et al., On the Reliability of Watermarks for Large Language Models (ICLR 2024)](https://arxiv.org/abs/2306.04634)
- [lm-watermarking reference implementation](https://github.com/jwkirchenbauer/lm-watermarking)
- [Kuditipudi et al., Robust Distortion-free Watermarks for Language Models](https://arxiv.org/abs/2307.15593)
- [Scott Aaronson, My AI Safety Lecture for UT Effective Altruism (2022)](https://scottaaronson.blog/?p=6823)
- [Dathathri et al., Scalable watermarking for identifying large language model outputs (Nature 2024)](https://www.nature.com/articles/s41586-024-08025-4)
- [Hugging Face, Introducing SynthID Text](https://huggingface.co/blog/synthid-text)
- [google-deepmind/synthid-text](https://github.com/google-deepmind/synthid-text)
- [Krishna et al., Paraphrasing evades detectors of AI-generated text, but retrieval is an effective defense](https://arxiv.org/abs/2303.13408)
- [Sadasivan et al., Can AI-Generated Text be Reliably Detected?](https://arxiv.org/abs/2303.11156)
- [Wen et al., Tree-Ring Watermarks for diffusion images](https://arxiv.org/abs/2305.20030)
- [C2PA Technical Specification 2.2 (Content Credentials)](https://c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html)
- [Fernandez et al., Three Bricks to Consolidate Watermarks for Large Language Models](https://arxiv.org/abs/2308.00113)
- [Hu et al., Unbiased Watermark for Large Language Models](https://arxiv.org/abs/2310.10669)
- [Christ, Gunn and Zamir, Undetectable Watermarks for Language Models](https://arxiv.org/abs/2306.09194)
- [Hou et al., SemStamp: A Semantic Watermark with Paraphrastic Robustness for Text Generation](https://arxiv.org/abs/2310.03991)
- [Lee et al., Who Wrote this Code? Watermarking for Code Generation (SWEET)](https://arxiv.org/abs/2305.15060)
- [Fairoze et al., Publicly-Detectable Watermarking for Language Models](https://arxiv.org/abs/2310.18491)
- [Pang et al., No Free Lunch in LLM Watermarking: Trade-offs in Watermarking Design Choices](https://arxiv.org/abs/2402.16187)
- [Gu et al., On the Learnability of Watermarks for Language Models](https://arxiv.org/abs/2312.04469)
- [Sander et al., Watermarking Makes Language Models Radioactive](https://arxiv.org/abs/2402.14904)
- [Zhu et al., HiDDeN: Hiding Data With Deep Networks](https://arxiv.org/abs/1807.09937)
- [Fernandez et al., The Stable Signature: Rooting Watermarks in Latent Diffusion Models](https://arxiv.org/abs/2303.15435)
- [Zhao et al., Invisible Image Watermarks Are Provably Removable Using Generative AI](https://arxiv.org/abs/2306.01953)
