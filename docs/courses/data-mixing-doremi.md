# Data mixing and curation: how DoReMi learns the pretraining mixture

How the share of web, code, books and papers in a pretraining corpus is chosen: DoReMi's learned weights, repetition limits, regression-based mixing laws, staged mixtures, and the filtering that comes first.

LLMs and training · Core · 10 lessons · about 170 minutes · https://devdump.katkode.com/courses/data-mixing-doremi

Why it matters: Data mixing tunes the pretraining corpus.

Prerequisites: [How LLMs are trained: pretraining, SFT, RLHF](https://devdump.katkode.com/courses/study-how-llms-are-trained-pretraining-sft-rlhf.md)

## What you will learn

- Explain what domain weights are and why token-count or hand-tuned mixtures can be far from optimal
- Compute excess loss per domain and explain why it beats picking the hardest or easiest domains
- Trace the Group DRO update (exponentiate, renormalize, smooth, average) on concrete numbers and in code
- Describe the 3-step DoReMi pipeline, its cost, what it changed on The Pile, and its scale assumptions
- Convert domain weights into epochs per domain and cap repetition when reusing weights at a larger budget
- Fit a mixing law or RegMix-style regression from small runs, and judge data choices with small models
- Plan a staged mixture with an annealing or mid-training phase, and use short anneals to test new data
- Choose between heuristic rules, perplexity filters, deduplication and classifiers, and spot their biases

## Lesson 1: Why the pretraining mixture is a decision you cannot skip

From the pretraining course you know that a language model reads trillions of tokens and learns by minimizing next-token loss. Those tokens do not come from one place. They come from **domains**: web crawls, Wikipedia, books, GitHub code, arXiv papers, forums, subtitles. A domain here simply means a source of data, defined by where it came from (its provenance).

The Pile, a public 800GB corpus, has 22 such domains. Before training, someone must decide what fraction of each training batch comes from each domain. Those fractions are the **domain weights** (also called the mixture proportions). DoReMi (short for Domain Reweighting with Minimax Optimization, Xie et al. 2023) is a method that learns these weights automatically; the paper calls them $\alpha$: a vector of $k$ non-negative numbers that sum to 1, one per domain.

$$
P_\alpha = \sum_{i=1}^{k} \alpha_i \cdot \mathrm{unif}(D_i), \qquad \alpha_i \ge 0,\; \sum_i \alpha_i = 1
$$
*The training distribution: pick domain i with probability alpha_i, then pick an example uniformly from that domain's data D_i.*

**Animation: Hierarchical sampling: first a domain, then an example**
1. Each domain is stored separately. The domain weights alpha are the only knob that decides how often each one is read.
2. For every slot in the batch the sampler first draws a domain using alpha, say ArXiv.
3. Then it draws a random chunk from inside that domain. Chunks within a domain are treated uniformly.
4. Repeat 512 times to fill a batch. Over 200k steps, alpha alone decides how many billions of tokens each domain contributes.

Make that concrete with the DoReMi paper's setup: batches of 512 sequences of 1024 tokens, so 524,288 tokens per step, and 200k steps, about 104.9 billion tokens in total. With ArXiv at weight 0.1052, an average batch holds 53.9 ArXiv sequences and the whole run reads about 11.0 billion ArXiv tokens. Change that one number and billions of tokens move to other domains.

**Animation: The Pile's default weights for 8 of its 22 domains**
1. The Pile's default weights. The DoReMi paper computed them from each domain's size times its epoch count: how many full passes over its unique data The Pile's authors chose, 1 to 3. Heuristic, not optimized; lesson 5 does the epoch math.
2. Expected sequences per 512-sequence batch: weight x 512. ArXiv and PubMed Central get about as many slots as the whole web crawl.

How do people choose $\alpha$ today? Three naive options, all flawed:

- **Natural proportions** (by token count): big domains dominate, whether or not they teach much; temperature sampling, which raises each share to a power below 1, only softens this (lesson 5's UniMax was built to replace it).
- **Heuristic weights**: The Pile upweighted domains its authors judged high quality. Reasonable, but nobody checked whether it was close to the best choice.
- **Tune on downstream tasks**: GLaM (Google's 1.2-trillion-parameter mixture-of-experts language model, 2021) and PaLM (Google's 540-billion-parameter language model, 2022) tuned weights using downstream benchmark results, meaning scores on the tasks a finished model is later tested on, such as question answering. That needs many full training runs and risks overfitting the mixture to the chosen benchmarks.

**Predict:** Suppose you tried a brute-force search: 3 candidate levels (low, medium, high) for each of The Pile's 22 domains, one training run per combination. Roughly how many runs is that?

*Answer:* $3^{22} = 31,381,059,609$, about 31 billion runs, before even normalizing the weights to sum to 1. Each run is a full pretraining job. Search over mixtures has to be **much** smarter than a grid, which is the gap DoReMi targets: it uses two small training runs.

> **key:** The mixture is a vector of $k$ probabilities chosen **before** training, and it silently allocates billions of tokens. DoReMi's question: can we choose it automatically, cheaply, and without looking at downstream benchmarks?

**Quiz:** A team doubles the weight of Wikipedia in a fixed 100B-token run. What must also happen?
A. Other domains must lose weight, because the weights sum to 1 and the token budget is fixed
B. Nothing else changes, because Wikipedia is a small domain
C. The run must be extended so the other domains keep their token counts
D. The tokenizer must be retrained for the new mixture

*Answer:* A. Other domains must lose weight, because the weights sum to 1 and the token budget is fixed. Domain weights are a probability vector over a fixed budget. Raising one weight necessarily lowers others, so every reweighting is a trade, and the interesting question is whether a trade can help everything (lesson 4 shows it can).

**Quiz:** Why is tuning the mixture directly on downstream benchmarks risky, beyond its cost?
A. Benchmarks are measured in accuracy, not loss
B. Downstream tuning always picks uniform weights
C. The mixture can overfit to the specific benchmarks used, which may not reflect the many tasks the model will face

*Answer:* C. The mixture can overfit to the specific benchmarks used, which may not reflect the many tasks the model will face. A pretrained model is used for many tasks nobody listed in advance. A mixture tuned to a handful of benchmarks can trade away performance elsewhere. DoReMi deliberately uses no downstream data.

## Lesson 2: Excess loss: measuring how much a domain can still be learned

If we cannot search, we need a signal that says which domain deserves more data. A tempting signal is plain loss: give more data to the domain where the model does worst. Here is a running example: a small model trained on four made-up domains, with average per-token loss in nats. Recall from pretraining: a token's loss is minus the natural log of the probability the model gave it, and a nat is the unit you get when the log is natural (0.69 nats is a coin flip, ln 2).

**Animation: Four domains: proxy loss, reference loss, excess loss**
1. Loss of a small model in training (the proxy). Hashes, random hex strings, have the highest loss by far.
2. Picking the hardest domain would pour data into hashes. But random strings are pure noise: no model can predict them, so extra data teaches nothing.
3. Loss of a reference model trained normally. It estimates how low each domain's loss can realistically go. Hashes stay high: their floor is high.
4. Picking the easiest domain (lowest reference loss) would favor boilerplate, like license headers. They are already learned, so extra data is wasted too.
5. Excess loss = proxy loss minus reference loss. Code has the most learnable headroom (0.80 nats); hashes and boilerplate have almost none (0.05).

**Excess loss** is the gap between the model you are training and a reference model on the same example: $\ell_\theta(x) - \ell_{\text{ref}}(x)$, where $\theta$ stands for the parameters of the small model being trained (the **proxy**), and $\ell(x) = -\log p(x)$ is negative log-likelihood. The paper's intuition: an example has high excess loss when the reference model finds it learnable (low reference loss) but the proxy has not learned it yet (high proxy loss). Very noisy data has high reference loss, and very easy data has low proxy loss, so both have low excess loss.

> **warn:** High loss is not the same as high value. A domain can have high loss because it is **unpredictable** (high entropy, like hashes), and no amount of data fixes that. Entropy is the average of minus log p under the data's true distribution: the lowest average loss any model can reach. Random hex has 16 equally likely characters, so its floor is ln 16, about 2.77 nats per character, and a token holding two hex characters floors at about 5.5 nats, which is where the reference sits. Excess loss subtracts out that irreducible part using a reference model.

DoReMi turns this into a two-player game borrowed from **distributionally robust optimization (DRO)**, which trains a model to do well under the worst mixture of groups rather than the average one. Here the groups are domains. One player picks domain weights $\alpha$ to make the weighted excess loss as large as possible; the other picks proxy parameters $\theta$ to make it small:

$$
\min_{\theta}\; \max_{\alpha \in \Delta^k}\; \sum_{i=1}^{k} \alpha_i \cdot \frac{1}{\sum_{x \in D_i} |x|} \sum_{x \in D_i} \big[\ell_\theta(x) - \ell_{\text{ref}}(x)\big]
$$
*DoReMi Eq. 1. Delta^k is the set of probability vectors over k domains; |x| is the number of tokens in x, so each domain term is a per-token average.*

Read it from the inside out. For a fixed proxy, the inner max would put all weight on the domain with the largest per-token excess loss. The outer min then trains the proxy to shrink that worst gap. Neither player wins outright: as the proxy learns the favored domain, its excess falls and weight shifts elsewhere. DoReMi's key twist is what it keeps from this game. How do we score a mixture? The paper uses **log-perplexity** on held-out text: perplexity is e raised to the mean per-token loss, so its log is simply that mean loss in nats, and lower is better. Earlier DRO work kept the robust **model**; DoReMi throws the proxy away and keeps the **weights** $\alpha$. The closest ancestor is DRO-LM (Oren et al. 2019, distributionally robust language modeling), which also subtracted a reference loss but used a tiny bigram model, one that predicts each token from only the token before it, as the reference.

**Predict:** The paper ablated the objective: run the same procedure using only the proxy loss (prefer hardest domains) or only the negative reference loss (prefer easiest). With 280M models, baseline average log-perplexity over 22 domains was 2.32 and DoReMi got 2.13. What do you expect for hardest and easiest?

*Answer:* Both were **worse than the baseline** on all 22 domains: hardest gave 2.62 and easiest 4.18 average log-perplexity (paper Table 7). Neither half of the excess loss is enough on its own; you need the difference.

**Quiz:** A domain has proxy loss 2.0 and reference loss 2.0 nats per token. Another has proxy 1.2 and reference 0.6. Which gets upweighted, and why?
A. The first, because its loss is higher
B. Neither, because both losses are below 3 nats
C. The second, because it has 0.6 nats of excess loss while the first has none
D. The first, because equal losses mean the proxy has converged and needs fresh data

*Answer:* C. The second, because it has 0.6 nats of excess loss while the first has none. Excess loss is 0.0 for the first domain and 0.6 for the second. The reference shows the second domain can be learned much better, so that is where extra data pays off. The first is already as good as the reference.

**Quiz:** Why does DoReMi use a reference model of the same size and architecture as the proxy, rather than a tiny bigram model as DRO-LM did?
A. So the two losses are on a similar scale and their difference is meaningful
B. Because bigram models cannot compute log-likelihood
C. To make the reference model share weights with the proxy

*Answer:* A. So the two losses are on a similar scale and their difference is meaningful. The paper says it uses a same-size reference so the losses are on a similar scale. A much weaker reference would leave large excess loss everywhere and blur the signal.

## Lesson 3: The domain-weight update, step by step

DoReMi solves the min-max game with the **Group DRO optimizer** of Sagawa et al. (2019; published at ICLR 2020), built for training on several groups at once: interleave one update of the weights $\alpha$ with one ordinary gradient step on the proxy. Each step:

1. Sample a minibatch with **uniform** domain weights (not the current $\alpha$).
2. Compute each domain's per-token excess loss on that minibatch, clipped at zero.
3. Multiply each weight by $e^{\eta \lambda_i}$, where $\lambda_i$ is the clipped excess loss of domain $i$ from step 2 and $\eta$ is a step size, then renormalize to sum 1 and mix in a small fraction $c$ of the uniform weights.
4. Take a gradient step on the proxy with each domain's loss scaled by its new weight. The objective is weighted *excess* loss, but the frozen reference's loss does not depend on $\theta$, so its gradient is zero: the step is ordinary next-token loss, reweighted by domain.

$$
\lambda_t[i] = \frac{\sum_{x \in B \cap D_i} \sum_{j=1}^{|x|} \max\{\ell_{\theta_{t-1},j}(x) - \ell_{\text{ref},j}(x),\, 0\}}{\sum_{x \in B \cap D_i} |x|}
$$
*Per-domain excess loss at step t: token-level excess, clipped at 0, averaged over all tokens from domain i in the minibatch B.*

$$
\alpha'_t = \alpha_{t-1} \odot \exp(\eta \lambda_t), \qquad \alpha_t = (1-c)\,\frac{\alpha'_t}{\sum_i \alpha'_t[i]} + c\,u, \qquad \bar\alpha = \frac{1}{T}\sum_{t=1}^{T} \alpha_t
$$
*Algorithm 1 of the paper. In words: multiply the old weights by e to the eta lambda, divide by their sum, blend with the uniform vector u using fraction c, and finally average the weights over all T steps. eta = 1 and c = 1e-3 in all their experiments.*

The first step is **exponentiated gradient ascent**. Where does the name come from? The objective is $\sum_i \alpha_i \lambda_i$, so its gradient with respect to $\alpha_i$ is just $\lambda_i$. Plain gradient ascent would add $\eta \lambda_i$; this update instead multiplies by $e^{\eta \lambda_i}$, a gradient step taken in the exponent. Weights grow multiplicatively with excess loss, so they always stay positive, and renormalizing keeps them on the probability simplex, the set $\Delta^k$ of vectors with non-negative entries that add up to one.

Now run it on the four toy domains from lesson 2. The excess-loss inputs per step are given (simplified: in a real run they come from measuring the proxy, and they shrink as it learns).

**Animation: Four steps of the DoReMi weight update**
1. Start: uniform weights, 0.25 each. Step size 1 and smoothing 0.001 as in the paper.
2. Step 1 excess is [0.30, 0.80, 0.05, 0.05]. Multiplying by exp(excess) gives raw weights summing to 1.419.
3. Renormalize and smooth. Code jumps from 0.25 to 0.392 in a single step; the two near-zero-excess domains drop to 0.185.
4. The proxy now trains with code's loss scaled up, so its code excess will fall. This is the feedback that stops weights running away.
5. Step 2: code excess has fallen to 0.60 but is still the largest, so code keeps growing.
6. Step 3: code excess 0.40.
7. Step 4: code (0.25) and web (0.26) excess are now about equal, so their ratio barely moves.
8. The output is the average of the weights over all steps, not the last value. Averaging smooths the noisy per-step weights.

**Animation: Domain weights after each update**
1. t = 0: uniform.
2. t = 1: code jumps because its excess loss (0.80) is far above the others.
3. t = 2.
4. t = 3.
5. t = 4: hashes and boilerplate have sunk to 0.092; their tiny excess never earns weight.
6. Averaged weights over the 4 steps: [0.227, 0.512, 0.131, 0.130]. These, not the proxy model, are what DoReMi hands to the big run.

**Predict:** One minibatch has four code tokens with excess losses 0.6, -0.4, 0.2 and 0.0 nats. What is code's lambda for this step?

*Answer:* Clip first, then average: (0.6 + 0 + 0.2 + 0) / 4 = **0.20**. Averaging first would give 0.10. The paper clips at the token level because the Group DRO optimizer needs a non-negative loss, so tokens where the proxy already beats the reference cannot cancel tokens where it lags.

> **tip:** Why smoothing? Feed the toy update the same excess [0.3, 0.8, 0, 0] for 100 steps. Without smoothing, the zero-excess domains fall to about 1e-35, numerically dead. With c = 0.001 they keep a floor of at least c/k = 0.00025 (here 0.00045), so they still appear in minibatches and can recover if their excess rises.

Three implementation details from the paper and the reference code. First, the minibatch is drawn uniformly over domains, so in the proxy's loss each domain's term is scaled by its weight (the public PyTorch code divides the current weights by the sampling weights and renormalizes, which for uniform sampling is the same as using $\alpha$). Second, the output is the average of the weights over all steps, not the last value; the paper follows Nemirovski et al. (2009), whose analysis of this kind of stochastic min-max optimization guarantees the averaged iterate. Third, the step size $\eta$ controls how aggressive the update is. With $\eta = 5$ instead of 1, the same four steps leave code at 0.989, nearly all the mass.

```
import torch

def doremi_step(proxy_loss, ref_loss, dom, mask, alpha, eta=1.0, c=1e-3):
    # losses, mask: [batch, seq] per token; dom: [batch] domain of each sequence
    k = alpha.numel()
    d = dom[:, None].expand_as(mask).flatten()
    n = torch.zeros(k).index_add(0, d, mask.flatten()).clamp(min=1)
    exc = ((proxy_loss.detach() - ref_loss).clamp(min=0) * mask).flatten()
    lam = torch.zeros(k).index_add(0, d, exc) / n    # clipped excess per domain
    a = alpha * torch.exp(eta * lam)
    alpha = (1 - c) * a / a.sum() + c / k            # renormalize and smooth
    dl = torch.zeros(k).index_add(0, d, (proxy_loss * mask).flatten()) / n
    return (alpha * dl).sum(), alpha                 # ref_loss: no gradient

torch.manual_seed(0)
alpha, avg = torch.full((4,), 0.25), torch.zeros(4)
dom = torch.tensor([0, 1, 2, 3, 0, 1, 2, 3])     # uniform sampling
mask, ref = torch.ones(8, 16), torch.rand(8, 16) + 1
gap = torch.tensor([0.0, 0.1, 0.2, 0.4])[dom][:, None]  # domain 3 lags most
for t in range(1, 4):
    w = torch.zeros(8, 16, requires_grad=True)       # stand-in for proxy weights
    proxy = ref + gap * torch.rand(8, 16) + w
    loss, alpha = doremi_step(proxy, ref, dom, mask, alpha)
    loss.backward()                                  # then optimizer.step()
    avg += (alpha - avg) / t                         # running mean of weights
    print(t, [round(x, 3) for x in alpha.tolist()], round(loss.item(), 3))
print("avg", [round(x, 3) for x in avg.tolist()])
```
*One DoReMi step in PyTorch, with a toy demo where domain 3 lags the reference most. Real output: step 1 alpha [0.229, 0.239, 0.251, 0.281], step 3 [0.187, 0.218, 0.249, 0.347], averaged [0.208, 0.228, 0.25, 0.314].*

**Quiz:** A colleague's DoReMi port returns the domain weights from the final step instead of the average over steps. What is the likely effect?
A. The output is noisier and reflects only the end of training, while the method (following Nemirovski et al.) returns the average over the trajectory
B. None, because the weights converge to a fixed point after a few steps
C. Weights will no longer sum to 1
D. The proxy model will diverge

*Answer:* A. The output is noisier and reflects only the end of training, while the method (following Nemirovski et al.) returns the average over the trajectory. Per-step weights react to one minibatch and keep moving as the proxy learns. The paper returns the average over all T steps, which is smoother and integrates the whole run, including the early phase when weights change most.

**Quiz:** In the update, why are weights multiplied by exp(eta x excess) rather than having eta x excess added to them?
A. Addition would be slower to compute on accelerators
B. Exponentials make the excess loss smaller
C. Multiplying keeps weights positive and, after renormalizing, a valid probability vector; adding could push weights negative

*Answer:* C. Multiplying keeps weights positive and, after renormalizing, a valid probability vector; adding could push weights negative. Exponentiated gradient ascent is the standard update on the probability simplex. Multiplicative updates never cross zero, and renormalization restores the sum to 1.

## Lesson 4: The 3-step pipeline and what it did to The Pile

DoReMi wraps the update in a pipeline with three training runs. Only the last one is big.

**Animation: DoReMi: two small runs choose the mixture for one big run**
1. Step 1: train a small reference model normally on reference weights (The Pile's defaults, or uniform). It sets a baseline difficulty per example.
2. Step 2: train a same-size proxy with Group DRO, using the frozen reference's per-token losses to compute excess loss each step.
3. Keep the averaged domain weights and discard the proxy model itself.
4. Step 3: resample the data with the new weights and train the large model the standard way, no DRO machinery. This assumes weights found at 280M still suit a model 30x larger.

In the paper, every model trains for 200k steps at batch size 512 and sequence length 1024 on The Pile, and the reference and proxy have 280M parameters. The main model has 8B, about 30x larger. The two small runs cost 8% of the FLOPs of the 8B run, by the paper's count. A quick check with the usual $C \approx 6ND$ rule from the pretraining course: training compute $C$ in FLOPs is about 6 times the parameter count $N$ times the token count $D$, because each parameter costs about 2 FLOPs per token in the forward pass (a multiply and an add) and about 4 in the backward pass. With the same $D$ for all three runs, the two small runs over the big one give $2 \times 0.28 / 8 = 0.07$, about 7%; counting the frozen reference's forward pass inside the proxy run (about $2ND$ more) brings it to about 8%.

> **warn:** Using 280M-proxy weights for an 8B model is an empirical bet that good weights transfer across a 30x jump in scale. It paid off here, but the paper lists why weights transfer, and how far, as open questions, and its 1B proxy produced a worse 8B model than the 280M one (lesson 6). Weights also assume a token budget: lesson 5 shows what happens when you reuse them for a longer run.

**Animation: Pile weights before and after DoReMi (280M proxy)**
1. Baseline: The Pile's default weights.
2. DoReMi (280M): Pile-CC web text rises from 0.112 to 0.606. YoutubeSubtitles goes from 0.004 to 0.050.
3. ArXiv drops from 0.1052 to 0.0036, 29x less; PubMed Central from 0.1071 to 0.0046. Academic text was heavily downweighted.

**Predict:** ArXiv now gets about 29x fewer tokens in the 8B run. What happens to the 8B model's perplexity on ArXiv held-out text compared with the baseline 8B model?

*Answer:* It **improves**: log-perplexity goes from 1.64 to 1.38 (paper Table 4). In fact the DoReMi 8B model beats the baseline on all 22 domains, including every domain it downweighted. Average log-perplexity falls from 1.64 to 1.40 and the worst domain from 1.71 to 1.46.

**Animation: Per-domain log-perplexity of 8B models**
1. Baseline 8B model trained on default weights.
2. DoReMi (280M to 8B): lower on every domain shown, including ArXiv, PubMed Central and Github whose weights were cut.

Downstream, the paper used five one-shot generative tasks from the GPT-3 paper: one solved example is shown in the prompt, the model writes its answer, and it scores only if the answer matches the reference exactly (exact-match accuracy). TriviaQA asks trivia questions; NaturalQuestions uses real Google search questions answered from Wikipedia; WebQuestions uses questions from Google Suggest answered from the Freebase knowledge base; SQuADv2 asks about a given Wikipedia paragraph, some questions unanswerable; LAMBADA asks for the last word of a passage that needs the whole passage to guess. Average exact-match accuracy rose from 20.03 to 26.56, a gain of 6.53 points. The DoReMi model reached the baseline's final accuracy within 75k steps instead of 200k, which the paper reports as 2.6x faster (lesson 7 shows that later independent comparisons found smaller and less consistent gains).

How can cutting a domain's data improve it? The paper's hypothesis: the lowest-entropy domains need few samples to learn, and the highest-entropy domains are close to the near-uniform predictions a model starts with, so both can be downweighted cheaply. The freed tokens go to medium-entropy domains, and positive transfer between domains (training on one domain also lowers loss on related ones) helps everything. Appendix D makes this exact with a toy model. Each domain is a unigram model, a fixed probability for each token that ignores context. It is estimated by counting n samples and adding a pseudo-count of 1/3 to each of the 3 tokens before dividing (a uniform prior worth s = 1 sample). Error means the expected squared distance between the estimate and the true probabilities. It has two parts: random counting noise, which shrinks as n grows, and the pull of the prior toward uniform. For a domain that really is uniform, that pull is exactly right, so its error is zero with no samples.

**Animation: Toy model: estimation error vs samples for 3 domains**
1. Three domains over 3 tokens, each estimated as a unigram with a uniform prior (pseudo-count 1/3 per token). Domain 1 always emits token 1: zero entropy, error falls fast.
2. Domain 2 has probabilities 0.7, 0.2, 0.1. It is in between: error keeps falling with more samples, but slowly.
3. Domain 3 is uniform noise. The uniform prior is already exactly right, so with 0 samples its error is 0. Any samples only add noise to the estimate.
4. Budget of 30 samples. Uniform 10/10/10 gives errors 0.0055, 0.0397, 0.0551. Moving to 12/18/0 gives 0.0039, 0.0235, 0.0: every domain improves, so there is no tradeoff.

> **key:** Domain weights are not a zero-sum allocation of quality. Because very easy and very noisy domains need few samples, and domains transfer to each other, a better mixture can lower loss on **every** domain at once, including the ones it shrinks.

> **warn:** The toy curves are the paper's closed-form error formula, $(n H + s^2 \Delta)/(n+s)^2$ with $s = 1$, for unigram models. Here $H = \sum_x p(x)(1-p(x))$ is the paper's difficulty term (not Shannon entropy) and $\Delta$ is the squared distance of the uniform prior from the truth. The first term is the variance of the counts; the second is the bias from the prior's pull. Real LMs are not unigram estimators; the toy shows that a no-tradeoff reweighting is possible, not that it always exists.

**Quiz:** Which step of DoReMi needs the Group DRO optimizer?
A. Only step 3, the large main model
B. Steps 1 and 3
C. All three steps
D. Only step 2, the small proxy model

*Answer:* D. Only step 2, the small proxy model. Step 1 is ordinary training of the reference model, and step 3 is ordinary training of the main model on resampled data. Only the small proxy in step 2 uses the min-max objective, which is why the expensive run needs no special code.

**Quiz:** A reviewer says: 'DoReMi just upweights web text, so it must trade away academic domains.' Which result refutes this most directly?
A. Pile-CC's weight rose to 0.6057
B. The 8B DoReMi model has lower log-perplexity than the baseline on all 22 domains, including ArXiv and PubMed Central
C. The two small models cost only 8% of the main model's FLOPs

*Answer:* B. The 8B DoReMi model has lower log-perplexity than the baseline on all 22 domains, including ArXiv and PubMed Central. The claim is about a tradeoff on academic domains. Table 4 shows held-out perplexity improved on every domain, including the most heavily downweighted ones.

## Lesson 5: Upweighting means repeating: epochs, data limits and domain weights

A domain holds a fixed amount of unique text. Suppose a domain has 1B unique tokens and DoReMi gives it weight 0.05 in a 100B-token run. The run reads $0.05 \times 100 = 5$B tokens from it, so every document is read 5 times. One full pass over a domain's unique data is an **epoch**, so this domain is trained for 5 epochs. Lesson 1 showed that a weight decides how many tokens a domain contributes; dividing those tokens by the domain's size tells you how often each of its documents repeats.

$$
\text{epochs}_i = \frac{\alpha_i \, T}{U_i}
$$
*alpha_i is the domain weight, T the total training tokens and U_i the number of unique tokens in domain i. The weight is fixed, so epochs grow in proportion to the budget T.*

The Pile's authors made this choice explicitly. Each of its 22 components has an epoch count: Pile-CC (web) is read once, Wikipedia 3 times, most academic sets twice. They upweighted academic text and small sets so those would have more effect, *strictly disallowed* more than 3 epochs and avoided more than 2 where they could. The DoReMi paper's baseline weights come from these counts: number of 1024-token examples per domain times its epoch count, normalized to sum to 1. So the default mixture already encodes a repetition decision. DoReMi's learned weights do not: the method never looks at how much unique data a domain has.

**Animation: Epochs per domain under DoReMi's 280M weights**
1. Unique tokens per domain in billions, from The Pile's sizes and its GPT-2 tokens-per-byte table. Simplified: DoReMi's 256k tokenizer splits text differently, so read the epochs below as estimates.
2. Epochs at the paper's budget, 104.9B tokens. Most domains stay under 2; Wikipedia (4.5) and PhilPapers (4.2) are just past 4.
3. Same weights at 1T tokens: Wikipedia 43, PhilPapers 40, YoutubeSubtitles 29, Enron Emails 24 epochs. Even Pile-CC, the biggest domain, is read 11 times.

**Predict:** At 1T tokens, DoReMi's 280M weights would read PhilPapers about 40 times. The weight was learned at 104.9B tokens, where it meant about 4 epochs. Will PhilPapers still give the model what the weight intended?

*Answer:* No. Repeated tokens are worth less than fresh ones. Muennighoff et al. (2023) trained about 400 models and found that up to about **4 epochs** changed loss negligibly compared with unique data, that the value of extra repetition then decays, and that at **40 epochs** repeating was worthless. The weight asks for 27.4B PhilPapers tokens, but the run would get the learning value of far fewer while spending the full compute.

Muennighoff et al. turned this into an **effective data** size $D'$: the number of fresh tokens that a set of repeated tokens is worth. They fitted it to hundreds of training runs and used it to split compute between parameters and epochs; here we only apply it per domain, although the fit comes from repeating a whole dataset, and Hernandez et al. (2022) found that repeating a small slice of data many times inside otherwise fresh data can actively hurt a model. With $U$ unique tokens read for $R$ extra passes (epochs minus 1), each pass is worth a little less than the one before, and the total can never exceed about $16.4\,U$.

$$
D' = U + U R^{*}\left(1 - e^{-R/R^{*}}\right), \qquad R = \text{epochs} - 1, \quad R^{*} \approx 15.4
$$
*Muennighoff et al.'s fitted decay for repeated data ($R^*$ = 15.39 in their fit on C4 web text). For small R the bracket is about R / $R^*$, so D' is about U (1 + R): repeats count fully.*

**Animation: Effective tokens per unique token vs epochs**
1. If repeated tokens were as good as fresh ones, effective data would equal tokens read: the diagonal.
2. The fitted curve. At 4 epochs it gives 3.73 units for 4 read, 93 percent of the value: repetition is nearly free up to here.
3. At 1T tokens, Pile-CC's 10.8 epochs are worth 8.3 fresh passes (76 percent), YoutubeSubtitles' 28.8 are worth 13.9 (48 percent) and PhilPapers' 39.9 only 15.2 (38 percent).

This gives a second reason behind a warning in lesson 6 that DoReMi's weights depend on the training budget (there, because weights move most early in a run). At the paper's 104.9B tokens almost every domain stays near or under 4 epochs, so the weights mean what the proxy measured. Reuse them at 1T and the small domains they favored are repeated far past the point where repetition helps, while the run believes it is still getting their value. DoReMi assumes every domain has unlimited data. RegMix (lesson 7) names the same gap as the *infinite data assumption* shared by most mixing methods.

The practical fix is to **cap epochs per domain** when applying learned weights to a budget. UniMax (Chung et al., 2023), a sampling method for multilingual pretraining, does this for languages: it sets a maximum number of epochs $N$ per language, gives any language that would exceed it exactly $N$ epochs, and spreads the remaining budget over the others. Applied to learned weights:

1. Convert each weight to tokens, $\alpha_i T$.
2. Any domain above $N$ epochs gets exactly $N U_i$ tokens.
3. Share the freed budget among the uncapped domains in proportion to their learned weights, and repeat until none exceeds the cap.

UniMax shares leftover budget uniformly because its starting point is uniform; sharing in proportion keeps as much of the learned mixture as possible.

```
def cap_epochs(weights, unique, budget, max_epochs=4.0):
    """Cap each domain at max_epochs; give the freed tokens to the rest
    in proportion to their weights. Returns new weights summing to 1."""
    fixed = {}                                   # domain: tokens, capped
    while True:
        free = {d: w for d, w in weights.items() if d not in fixed}
        left = budget - sum(fixed.values())
        total = sum(free.values())
        over = [d for d, w in free.items()
                if w / total * left > max_epochs * unique[d]]
        if not over:
            tokens = {**fixed, **{d: w / total * left for d, w in free.items()}}
            return {d: tokens[d] / budget for d in weights}
        for d in over:
            fixed[d] = max_epochs * unique[d]

unique = {"web": 100e9, "wiki": 2e9, "code": 50e9, "papers": 1e9}   # tokens
learned = {"web": 0.60, "wiki": 0.20, "code": 0.15, "papers": 0.05}
budget = 200e9
for d, w in learned.items():
    print(f"{d:6s} learned {w:.2f} = {w * budget / unique[d]:5.1f} epochs")
capped = cap_epochs(learned, unique, budget)
for d, w in capped.items():
    print(f"{d:6s} capped  {w:.3f} = {w * budget / unique[d]:5.2f} epochs")
```
*Output: web learned 0.60 = 1.2 epochs, wiki 0.20 = 20.0, code 0.15 = 0.6, papers 0.05 = 10.0. Capped: web 0.752 = 1.50 epochs, wiki 0.040 = 4.00, code 0.188 = 0.75, papers 0.020 = 4.00.*

**Animation: DoReMi's Pile weights at 500B tokens, before and after a 4-epoch cap**
1. DoReMi (280M) weights as learned. At 500B tokens they mean 5.4 epochs of Pile-CC, 21.5 of Wikipedia, 19.9 of PhilPapers and 14.4 of YoutubeSubtitles.
2. After capping every domain at 4 epochs. Twelve of the 22 domains hit the cap; Pile-CC falls to 0.447 and Wikipedia to 0.013.
3. The freed tokens flow to big domains with room left, in proportion to their learned weights: Github rises from 0.018 to 0.061 and ArXiv from 0.004 to 0.012, both still under 1 epoch.

> **warn:** A learned weight is a share of a budget, not a property of the domain. Copying published weights to a run 10 times longer silently multiplies every domain's epochs by 10. Always convert weights to epochs for your own budget and data sizes before training.

> **key:** Epochs = weight x budget / unique tokens. Up to about 4 epochs repetition costs almost nothing; beyond that each pass is worth less, by about 40 it adds nothing, and inside a mixture it can start to hurt. Cap epochs per domain and give the surplus to domains that still have unique data.

**Quiz:** A domain has 2B unique tokens and gets weight 0.03 in a 400B-token run. How many epochs is that?
A. 0.15 epochs
B. 1.5 epochs
C. 12 epochs
D. 6 epochs

*Answer:* D. 6 epochs. Tokens read are 0.03 x 400B = 12B. Divided by 2B unique tokens that is 6 epochs, past the roughly 4 epochs where repetition is nearly free, so the domain is a candidate for a cap.

**Quiz:** DoReMi assigns 5 percent to a domain with 1B unique tokens, and you plan a 2T-token run. What happens, and what should you do?
A. Nothing: 5 percent is a small weight, so the domain cannot be over-read
B. The domain is read 10 times, which is fine because repeated data is as good as new
C. The domain is read 100 times, worth about 16 fresh passes by Muennighoff et al.'s fit; cap it near 4 epochs (weight 0.002) and give the rest to domains with unique data left
D. Drop the domain, because any repetition hurts the model

*Answer:* C. The domain is read 100 times, worth about 16 fresh passes by Muennighoff et al.'s fit; cap it near 4 epochs (weight 0.002) and give the rest to domains with unique data left. 0.05 x 2T = 100B tokens from a 1B-token domain: 100 epochs. The fit gives an effective size of about 16.4 units for 100 read, so most of that compute is wasted. Capping at 4 epochs keeps 4B tokens (weight 0.002). Some repetition is fine, so dropping the domain throws away useful data.

## Lesson 6: Knobs, failure modes, and what came after DoReMi

DoReMi has few hyperparameters, but its output depends on choices that are easy to get wrong. The paper's own ablations show where.

**The reference weights.** The reference model is trained on some starting mixture, and that shapes every excess loss. On the GLaM dataset (the 8-domain training corpus built for GLaM and also used for PaLM) the paper started from uniform weights and used **iterated DoReMi**: run DoReMi, train a new reference on the result, repeat until no weight changes by more than 1e-3. It took 3 rounds, and round 2's weights already matched the downstream accuracy of the GLaM authors' weights, which were tuned on downstream tasks.

**Animation: Iterated DoReMi on the GLaM dataset**
1. Round 1 (reference trained on uniform weights).
2. Round 2 (reference trained on round 1's weights). Biggest change: conversations 0.10 to 0.22, forums 0.16 to 0.04 (0.12 each).
3. Round 3 is identical to round 2 at two decimals, so the iteration has converged.
4. GLaM's downstream-tuned weights for comparison. Same pattern, found without any downstream data.

**Proxy size.** Bigger is not better. With an 8B main model, average log-perplexity was 1.53 with a 70M proxy, 1.52 with 150M, 1.40 with 280M, and 1.54 with 1B. The paper hypothesizes Group DRO works worse at larger scale; the 1B proxy model itself was worse than a normally trained 1B model.

**Animation: 8B main model quality vs proxy size**
1. Average log-perplexity over 22 Pile domains (lower is better). Every proxy size beats the baseline; 280M is best.
2. Average one-shot accuracy in % (higher is better): same story, 280M gives 26.56 vs 20.03 baseline.

**Different proxies, different answers.** The 1B proxy put most weight on OpenWebText2 (0.3289), The Pile's web pages linked from upvoted Reddit posts, and only 0.1199 on Pile-CC, The Pile's cleaned Common Crawl web text, the reverse of the 280M proxy (0.1019 and 0.6057). The rest of the pattern was similar. The paper reads this as multiple local optima in weight space, so treat any single DoReMi output as one good mixture, not the unique answer.

> **warn:** Weights depend on the setup that produced them. Domain weights are measured in tokens, so they shift with the **tokenizer** (the paper used a 256k-token vocabulary built with SentencePiece, Google's library that learns subword pieces from raw text; the repo warns this changes mixtures). They also depend on the **training budget**: weights moved fast in the first 50k steps, so a shorter run may want a different mix. Rerun DoReMi in your own setup rather than copying published weights.

**Domain granularity.** DoReMi only controls whole domains, so it cannot remove bad documents inside a good domain. Gains were larger on The Pile's 22 domains than on GLaM's 8, and the paper suggests finer domains (for example clusters) could help, while warning that very fine groups make DRO too pessimistic, putting all weight on a few worst-case examples.

**Reweighting vs resampling.** The proxy reweights losses, but the main model resamples data; both target the same mixture on average, but reweighting a uniformly sampled batch gives noisier gradients. The paper suspects this mismatch is part of why large proxies underperform.

Later methods attack the same problem differently. **RegMix** trains hundreds of tiny models on random mixtures and fits a regression from mixture to loss; **data mixing laws** fit a formula for loss as a function of the proportions. Lesson 7 works through both on a toy you can check, and shows a study where none of these methods reliably beat equal weights.

**Quiz:** You start DoReMi from uniform reference weights. After one round, results are no better than baseline. What is the paper's recommended next move?
A. Run iterated DoReMi: train a new reference model on the round-1 weights and run again
B. Increase the proxy to 1B parameters
C. Set the smoothing c to 0 so weak domains disappear
D. Copy the published Pile weights

*Answer:* A. Run iterated DoReMi: train a new reference model on the round-1 weights and run again. On GLaM, round 1 from uniform weights was only comparable to the baseline, and round 2 matched downstream-tuned weights. A suboptimal reference gives a suboptimal excess loss; iterating fixes the reference. Bigger proxies did worse in the paper.

**Quiz:** Two teams run DoReMi on the same corpus, one with a 50k-vocabulary tokenizer and one with a 256k vocabulary, and get noticeably different weights. Is something broken?
A. Yes, DoReMi should be tokenizer-independent
B. Yes, one of them forgot to average over steps
C. No, weights are token proportions and per-token losses, both of which change with the tokenizer

*Answer:* C. No, weights are token proportions and per-token losses, both of which change with the tokenizer. Domain weights are defined by token counts and excess loss is per token. Different tokenizers split domains into different numbers of tokens, so the weights legitimately differ. The DoReMi repo calls this out explicitly.

## Lesson 7: Fitting a mixing law: RegMix, data mixing laws, judging a mixture

DoReMi finds weights by playing a game inside one proxy run. A different idea treats the mixture as an ordinary input. Train a few small models on different mixtures, write down each mixture and the loss it reached, fit a function from mixture to loss, then search that function for the best mixture. With 3 domains a mixture is just 3 numbers such as (0.3, 0.5, 0.2), and the loss is one number, so this is plain regression. Two families do this: **RegMix**, which fits a general-purpose regression model, and **data mixing laws**, which fit a specific formula.

RegMix (Liu et al., 2024) has four steps:

1. Sample many mixtures and train a tiny proxy on each. They used 512 models of 1M parameters, each on 1B tokens. Mixtures come from a Dirichlet distribution (a standard way to draw random probability vectors) centred on each domain's share of tokens and scaled by a factor from 0.1 to 5.0, so runs cover extreme and near-uniform mixes but never lean hard on a domain too small to supply the tokens.
2. Fit a regression from mixture weights to a target, here validation loss on Pile-CC. They tried linear regression and LightGBM, a library of gradient-boosted decision trees.
3. Predict the target for 1,000,000 simulated mixtures, which takes under 10 CPU seconds, and average the top 100.
4. Train the large model on that average.

**Animation: RegMix: many tiny runs, one regression, one big run**
1. Draw random mixtures. Centring the draw on each domain's token share keeps runs away from mixtures the data could not supply.
2. Train a tiny model on each mixture and record its validation loss. The runs are independent, so they run in parallel.
3. Fit the regression, then score a million candidate mixtures with it. Prediction is nearly free compared with training.
4. Average the 100 best-scoring mixtures for robustness and train the large model on that mix. In the paper it beat all 64 other 1B models trained on other mixtures.

Why should 1M-parameter models say anything about a 1B model trained 25 times longer? RegMix rests on a **rank invariance** hypothesis: the *order* of mixtures from best to worst stays the same across model size and training length, even though the losses themselves change. They measured it with **Spearman's rank correlation**, which compares two rankings (1 means identical order). The LightGBM regression fitted on 1M models ranked unseen mixtures for 1B models with 97.12 percent correlation; linear regression reached 88.01 percent. Their abstract reports matching or beating DoReMi with 10 percent of the compute. Unlike DoReMi, the target can be any number you can measure, such as loss on one domain or a benchmark score.

Now run the idea on a toy you can check. Three domains (web, code, books) live in a made-up world where each domain's validation loss depends on the mixture $r = (r_{web}, r_{code}, r_{books})$ as below, and the target is the average of the three losses. Twelve small runs draw mixtures from a uniform Dirichlet and record their losses with a little noise (standard deviation 0.005). The true best mixture, found by checking every mixture on a 0.01 grid, is (0.39, 0.45, 0.16) with average loss 2.507; uniform weights give 2.526.

$$
L_{web} = 2.9 + 0.8\,e^{-3r_{web} - 0.5 r_{books}}, \quad L_{code} = 1.2 + 1.5\,e^{-4 r_{code}}, \quad L_{books} = 2.6 + 0.7\,e^{-2.5 r_{books} - 0.8 r_{web}}
$$
*The toy's true losses (made up for this example). Web and books help each other a little; code only learns from code.*

**Animation: Twelve small runs: mixture and measured average loss**
1. Each column is one small training run: the mixture it used (rounded to 2 decimals) and the average validation loss it reached.
2. Run 0 is the best of the twelve at 2.509, only 0.003 above the true optimum. Random search alone already gets close here.
3. The worst runs starve a domain: run 11 has no code (2.812) and run 1 almost none (2.778). Code's loss falls steeply with its first few percent.

**Predict:** Fit a linear regression, loss = a x r_web + b x r_code + c x r_books, to these twelve runs, then pick the mixture with the lowest predicted loss. What does it recommend?

*Answer:* **100 percent code.** The fitted coefficients are 2.618, 2.481 and 2.773, and a linear function over mixtures is always smallest at a corner, here the one with the smallest coefficient. The true average loss of pure code is 2.742, far worse than uniform (2.526). This is why RegMix uses a nonlinear model such as LightGBM and averages the top 100 predictions instead of trusting one extreme point.

**Data mixing laws** (Ye et al., 2024) fit a formula instead of a generic model. With two domains they found that a domain's validation loss follows $L_i = c_i + k_i \exp(t_{ii} r_i)$ in its own share $r_i$. For more domains they compared four ways to combine such terms and kept the one with few coefficients that predicted held-out mixtures well (fitted on 24 mixtures, checked on 8):

$$
L_i(r_1, \dots, r_M) = c_i + k_i \exp\Big(\sum_{j=1}^{M} t_{ij}\, r_j\Big)
$$
*Ye et al. Eq. 7: loss on validation domain i as a function of all M training proportions r_j. c_i, k_i and t_ij are fitted; the total loss weights each by its share of the validation set. A negative t_ij means training domain j helps domain i.*

**Animation: Toy: code's loss vs code's share, true curve and fitted law**
1. Measured code losses from the small runs (7 of 12 shown). Loss falls fast for the first 20 percent of code, then flattens.
2. Eq. 7 fitted to the twelve runs by least squares. Its exponent is about 0.2 x (1 - code share) - 3.8 x code share, almost the true -4 x code share.
3. Fit the same law for web and books, average the three, and search the grid: it picks (0.38, 0.45, 0.17), true loss 2.507, the optimum to within 0.0001.

**Animation: Toy: how far each method's pick lands above the best mixture**
1. True average loss of each pick minus the optimum 2.507, in thousandths of a nat. Uniform is 19.0 above.
2. The linear fit's corner pick is 235.6 above, far worse than doing nothing. A quadratic fit (a simple nonlinear stand-in for LightGBM) gives 10.0, and averaging its top 100 mixtures 5.6.
3. The mixing law lands on the optimum (0.0). Simplified: the toy was generated from that same exponential family, so the law's form is exactly right here. Real losses only approximately follow it.

On real data, Ye et al. combined their law with scaling laws over steps and model size, so small runs could predict a large model's loss per mixture. Optimizing the mixture of RedPajama (an open reproduction of Llama 1's training data) for a 1B model on 100B tokens matched the default mixture trained for 48 percent more steps. Both families need the right *form*. Aioli (Chen et al., 2024) put DoReMi, data mixing laws and online methods (which adjust proportions during the run) into one framework: each minimizes average loss under its own assumed **mixing law**, a model of how loss responds to proportions. Training 160M models on groups from SlimPajama (a deduplicated RedPajama), they found no existing method beat **stratified sampling** (equal weight per group, no extra runs) on average test perplexity everywhere, because the methods set their laws' parameters inaccurately. Skill-It and DoGE (in the figure) also adjust weights from training signals. Aioli estimates the law's parameters during the run and beat stratified sampling in all 6 settings, by 0.27 perplexity on average.

**Animation: Aioli's comparison with stratified sampling (6 data settings)**
1. In how many of 6 data settings each method beat stratified sampling on average test perplexity. Only Aioli, which estimates its law's parameters during training, won all 6.
2. Worst case: perplexity points worse than stratified in the method's worst setting (0 = never worse). DoReMi was 6.90 points worse on Common Crawl, GitHub and Wikipedia.

How do you know a mixture, or any data choice, is actually better without paying for the big run? DataDecide (Magnusson et al., 2025) trained models on 25 corpora at sizes up to 1B parameters and 100B tokens, with 3 random seeds, to test exactly that. Ranking two corpora by models at a single small size (150M parameters) picked the winner at 1B in about 80 percent of comparisons, and none of 8 scaling-law extrapolation methods beat that for the same compute. Using **continuous likelihood metrics** (for example the probability the model assigns to the correct answer) instead of accuracy made benchmarks including MMLU, ARC and HellaSwag (knowledge, science and commonsense multiple choice) and the Python coding tests MBPP and HumanEval over 80 percent predictable at 1B with 0.01 percent of the compute.

> **key:** Regression methods learn mixture to loss from many cheap runs and search the fit. They work when the fitted function has the right shape and accurate parameters: a linear fit picks a corner, and mis-set laws can lose to uniform weights. Always compare against stratified sampling, and judge data choices with small models scored on continuous metrics.

**Quiz:** Your linear regression over 5 domains recommends putting 100 percent of the budget on Wikipedia. What is the most likely explanation?
A. Wikipedia really is the best data and the other domains add nothing
B. A linear function over mixtures always has its minimum at a corner, so the pick reflects the model's form, not the data
C. The regression has too many runs and is overfitting
D. The proxy models were too large

*Answer:* B. A linear function over mixtures always has its minimum at a corner, so the pick reflects the model's form, not the data. A linear function on the probability simplex is minimized at a vertex, a single-domain mixture. Mixture effects are nonlinear (the first few percent of a domain matter most), which is why RegMix prefers LightGBM and averages the top 100 predicted mixtures.

**Quiz:** Aioli found DoReMi 6.9 perplexity points worse than uniform (stratified) weights in one data setting. What did its analysis blame?
A. DoReMi's implicit mixing law has a reasonable form, but its parameters were set inaccurately for that data
B. Stratified sampling secretly uses more compute
C. The 160M models were too small for any method to work
D. DoReMi was run without a reference model

*Answer:* A. DoReMi's implicit mixing law has a reasonable form, but its parameters were set inaccurately for that data. Aioli writes every method as minimizing average loss under a method-specific mixing law. The laws fit real training runs well, but the parameter values the methods use differ from the best-fit ones, and that gap tracked their losses against stratified sampling.

**Quiz:** You must choose between two filtered web corpora for a 1B model and can afford only small runs. What does DataDecide suggest?
A. Train ten 10M models and extrapolate a scaling law to 1B
B. Compare raw accuracy of 20M models on MMLU
C. Pick the larger corpus, since size predicts quality
D. Train one 150M model per corpus and compare continuous likelihood metrics such as the probability of correct answers

*Answer:* D. Train one 150M model per corpus and compare continuous likelihood metrics such as the probability of correct answers. A single small scale picked the 1B winner about 80 percent of the time, and no scaling-law method beat it for the same compute. Continuous likelihood metrics are far more predictable than accuracy, which is near chance for tiny models on hard benchmarks.

## Lesson 8: Mixtures that change during training: annealing data and mid-training

Everything so far chose one weight vector for the whole run. Most recent recipes use at least two. Take OLMo 2 7B, from the fully open OLMo 2 family by Ai2 (the Allen Institute for AI): it first trained on about 4T tokens of a broad, mostly web mixture (OLMo 2 Mix 1124, 3.90T tokens, so slightly more than one pass), then on a separate 50B-token mixture of much higher-quality sources while the learning rate fell to zero. The second stage is about 1.2 percent of the tokens, yet it raised the model's average over ten benchmarks from 53.0 to 62.9, and GSM8K grade-school math from 24.1 to 67.5.

Two terms. **Annealing** here means the end of training where the learning rate is decayed toward zero (Llama 3's name for its final phase). **Mid-training** is OLMo 2's name, adopted from Microsoft's phi-3 report and OpenAI, for a short second stage, 5 to 10 percent of training FLOPs in OLMo 2, that both anneals the learning rate and switches to a new data mixture. Why put the best data at the end? The loss drops sharply while the learning rate decays, because the model settles into whatever it is reading then, so that data shapes the final model most. How to shape the decay itself is a separate topic; this lesson is about which data goes into it.

**Animation: OLMo 2 7B: two stages, three anneals, one average (not to scale)**
1. Stage 1: about 4T tokens of OLMo-Mix-1124, mostly web data, with warmup then a cosine decay cut off early. This is over 90 percent of training compute.
2. Stage 2 (mid-training): 50B tokens of Dolmino Mix 1124 while the learning rate decays linearly to zero.
3. The anneal is repeated three times from the same checkpoint with different random data orders.
4. The three annealed models are averaged weight by weight (a model soup). Across six candidate mixes the soup usually beat the best single run, though for one mix it scored 17.5 points lower on a GSM8K subset.

Dolmino Mix 1124 is built from a few sources: web pages from DCLM-Baseline (a classifier-filtered Common Crawl dataset, lesson 10) that pass a stricter quality filter (752B tokens available), FLAN instruction data (many NLP tasks rewritten as instructions, 17.0B), peS2o academic papers (58.6B), Wikipedia and Wikibooks (3.7B), curated Stack Exchange Q&A (1.26B), and a math mix of mostly synthetic problems (10.7B). The 50B-token version gives filtered web 47.2 percent, math 20.8, FLAN 16.6, Wikipedia 7.11, peS2o 5.85 and Stack Exchange 2.45. Multiply each share by 50B and divide by the source's size to see how much of each source the stage reads, the same epoch arithmetic as lesson 5.

**Animation: Dolmino Mix 1124, 50B-token version**
1. Tokens read from each source in billions: share x 50B. Web is still about half of the stage.
2. Epochs over each source: tokens read / source size. The small curated sources (math, Wikipedia, Stack Exchange) are read about once; the 752B-token web pool only 3 percent.

**Predict:** OLMo 2 also built 100B and 300B versions of the mix for its larger models with filtered web still about half of each mix. The math sources hold only 10.7B tokens. What must happen to them in the 300B mix?

*Answer:* They are **repeated**: the paper's table uses the math data 4 times (400 percent) in the 300B mix, along with Stack Exchange and Wikipedia, while FLAN is used twice. Four passes is the range lesson 5 called nearly free. OLMo 2's own small anneal tests agree: two copies of the math data scored better on GSM8K than one, and four copies were no better than two.

Llama 3 (Meta, 2024) anneals too, as the pretraining course showed. Over the final 40M tokens of its 405B pretraining the learning rate fell linearly to 0 while the mix upsampled very high-quality sources, and checkpoints from this phase were averaged into the base model. The main run's mix also changed along the way: more non-English data, more math, more recent web pages, and less of subsets later judged low quality. An experiment shows the size of the effect: annealing on the GSM8K and MATH training sets raised a pretrained Llama 3 8B's scores on their validation sets by 24.0 and 6.4 percent, but the gains on the 405B model were negligible. Its final annealing data excludes the training sets of common benchmarks, so scores measure generalization.

Annealing is also a cheap **test** for data. Llama 3 judged a small candidate dataset by taking an 8B model 50 percent of the way through pretraining, decaying its learning rate linearly to 0 over 40B tokens with 30 percent of the mix from the new data and 70 percent from the default mix, and measuring the gain. That is far cheaper than scaling-law experiments for every small dataset. OLMo 2 shrank this into **microanneals**: half candidate math data, half general web data, run as a short anneal. Its 19 microanneals used 130B tokens in total, less than its three 50B anneals, and showed differences after under 10B tokens. Watch the epoch math: 30 percent of 40B is 12B tokens, so a hypothetical 3B-token dataset is read for 4 epochs.

A third option changes weights continuously. **Online** mixing methods update the proportions during the main run from signals such as per-domain loss, instead of fixing them from a proxy beforehand (DoReMi is offline: the main run uses one fixed vector, though Aioli counts it as online because its proxy updates weights as it trains). Aioli, from lesson 7, is online. In a setting where other methods could only learn proportions on shortened runs, letting Aioli keep adjusting those proportions through the full run improved test perplexity by up to 12 points. MiniCPM (Hu et al., 2024) applied the staged idea to small models: it mixed high-quality and instruction data into the final decay stage of its warmup-stable-decay (WSD) learning-rate schedule rather than waiting for fine-tuning.

> **warn:** A gain from an anneal is not proof that the data would help as much over a full pretraining run, or at a larger scale. Llama 3's math annealing helped the 8B model a lot and the 405B model hardly at all. Use anneals to rank candidate datasets, then confirm at the scale you care about.

> **key:** Modern mixtures are schedules. A long first stage uses a broad mix; a short final stage, run while the learning rate decays to zero, upweights the best small sources (repeated a few times if needed). The same short anneal doubles as a cheap test of whether a new dataset is worth adding.

**Quiz:** Why test a new 5B-token dataset with a short anneal from a half-trained checkpoint instead of a full pretraining run that includes it?
A. Anneals are the only way to measure benchmark scores
B. Full runs cannot include datasets smaller than 10B tokens
C. A full run would repeat the dataset too often
D. The anneal costs a few percent of a full run, and the decay phase is where a small, high-quality source shows its effect

*Answer:* D. The anneal costs a few percent of a full run, and the decay phase is where a small, high-quality source shows its effect. Llama 3 anneals an 8B checkpoint over 40B tokens with 30 percent new data; OLMo 2's microanneals were even smaller. Both rely on the decay phase being where data changes show up, at a small fraction of the compute of a scaling study or a full run. Repetition is not the issue: the anneal's 30 percent of 40B reads 5B tokens over twice.

**Quiz:** In OLMo 2's 50B-token mid-training mix, which of these sources is read closest to one full epoch?
A. Filtered DCLM web data, the largest share at 47 percent
B. The math mix: about 10.4B of its 10.7B tokens
C. peS2o papers, at 5.85 percent of the mix
D. None: every source is read under 10 percent

*Answer:* B. The math mix: about 10.4B of its 10.7B tokens. 20.8 percent of 50B is 10.4B tokens, 0.97 of the 10.7B-token math mix. Web has the largest share but its pool is 752B tokens, so the stage reads only 3 percent of it. Stack Exchange and Wikipedia are also read about once.

## Lesson 9: Cleaning the crawl: heuristic rules, perplexity filters, exact dedup

Mixing assumes each domain is already clean. For web data that takes work. The pretraining course (lesson 3, *From web crawl to training tokens*) followed one page through FineWeb's pipeline: text extraction, language identification, C4 and FineWeb's line rules, and near-duplicate removal with MinHash. This lesson opens three tools that lesson only named or skipped: Gopher's document-quality rules, perplexity filters, and exact-substring deduplication with suffix arrays. Picture three crawled pages about bread: a short article, a page of clickbait teasers, and a page of hashtags. Only the first should survive.

**Animation: Where the cleaning steps sit, cheapest first**
1. Extraction and language identification come first: everything later needs clean text in a known language.
2. Heuristic rules only count things (words, symbols, line endings), so they are cheap enough to run on every page and remove obvious junk early.
3. A perplexity filter scores text with a small language model; deduplication removes copies. Orders vary: CCNet dedups paragraphs before language identification, Gopher filters quality before dedup.
4. The most expensive model-based filters run on what is left (lesson 10), and only then are domain weights chosen, because every step changes each domain's size.

**Heuristic quality rules** are simple statistics with thresholds. The Gopher paper (DeepMind, 2021) applied these to MassiveWeb, the web part of its MassiveText corpus. A document is removed if:

- it has fewer than 50 or more than 100,000 words, or a mean word length outside 3 to 10 characters;
- its ratio of hash symbols or of ellipses to words is above 0.1;
- over 90 percent of its lines start with a bullet, or over 30 percent end with an ellipsis;
- under 80 percent of its words contain a letter;
- it contains fewer than 2 of the **stop words** *the, be, to, of, and, that, have, with* (stop words are the most common function words of a language; a real English text cannot avoid them).

A separate repetition filter removes documents with too many repeated lines or n-grams.

**Animation: Gopher's rules on three toy bread pages**
1. Columns: word count, mean word length, hashes per word, ellipses per word, fraction of lines ending in an ellipsis, distinct stop words found. Computed by script on three short pages.
2. The article passes every rule: 82 words, mean length 4.16, no hashes or ellipses, 6 of the 8 stop words.
3. The teaser list fails twice: 10 ellipses in 72 words is 0.139, above 0.1, and every line ends in an ellipsis, above 30 percent.
4. The hashtag page has exactly 50 words and a normal mean word length, but one hash per word (above 0.1) and no stop words at all.

Rules catch junk you can describe. Perplexity scoring catches text that does not look like a reference corpus. CCNet (Wenzek et al., 2019, Facebook AI) trained a 5-gram language model for each language on Wikipedia, using KenLM, a fast n-gram toolkit, with Kneser-Ney smoothing, a standard way to give unseen word sequences some probability. It scored every paragraph and split each language into three equal parts by perplexity: **head**, **middle** and **tail**. CCNet only labelled the buckets; it removed nothing by score. A **perplexity filter** goes one step further and drops the high-perplexity part: DCLM (lesson 10) tested one that keeps only low-perplexity text. Recall from lesson 2 that log-perplexity is the mean per-token loss, so a low perplexity means the reference model finds the text predictable. The toy below scores text with a character bigram model, one that predicts each character from the previous one, trained on six encyclopedia-style sentences.

```
import math
from collections import Counter
ref = ("the river flows north through the valley and reaches the sea near the old port. "
"the town was founded in the twelfth century and grew around its market. "
"the bridge over the river was rebuilt after a flood destroyed the earlier one. "
"the region has a mild climate with wet winters and warm summers. "
"farmers in the valley grow wheat, grapes and olives on the lower slopes. "
"the cathedral in the centre of the town is known for its painted ceiling. ")
docs = {
 "encyclopedic": "the castle stands on a hill above the town and was built to guard the river crossing.",
 "forum slang": "lol ngl that build is mid af, gg tho, brb gotta grind xp b4 raid tmrw",
 "keyword spam": "cheap flights cheap hotels cheap deals best price buy now buy now free free",
 "random hex": "9f3a77c0e1b24d5a8c6e0f1b2d3c4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4",
}
V = len(set(ref) | set("".join(docs.values()).lower()))  # alphabet size
big = Counter(zip(ref, ref[1:])); uni = Counter(ref)
k = 0.1
def ppl(s):
    s = s.lower(); nll = 0
    for a, b in zip(s, s[1:]):
        nll -= math.log((big[(a, b)] + k) / (uni[a] + k * V))
    return math.exp(nll / (len(s) - 1))
for name, d in docs.items(): print(f"{name:14s} {ppl(d):6.2f}")
```
*Output: encyclopedic 12.07, forum slang 22.46, keyword spam 19.99, random hex 71.74. Lower means more like the reference text.*

**Predict:** The forum post is real human writing; the keyword list is spam. Which one does the perplexity filter rank as worse?

*Answer:* The **forum post** (22.46) ranks below the spam (19.99), because spam is made of ordinary English words while slang and abbreviations are unlike encyclopedia text. CCNet saw the same bias at scale: well-written journalistic text landed in the head, while keyword lists that slipped past deduplication got high perplexity, but so did valid text with a vocabulary far from Wikipedia, such as spoken-style blog comments and specialised forums. That is why CCNet chose not to delete anything by its score.

> **warn:** A perplexity filter keeps text that resembles its reference corpus, not text that is good. Using Wikipedia as the reference quietly downweights dialects, jargon and informal writing. Thresholds should be checked by training models on the result, not set by eye.

Then **deduplication**. The prereq lesson covered near-duplicate documents with MinHash. Lee et al. (2021, Google) added **exact substring** deduplication, which catches a long span copied inside otherwise different documents, such as a template paragraph. Concatenate the whole dataset into one token sequence $S$ and build its **suffix array**: the start positions of all suffixes of $S$, sorted alphabetically. Any span that occurs twice puts two suffixes that start with it next to each other in that order, so one linear scan comparing neighbours finds every repeat. They flagged repeats of at least 50 tokens; for C4 that was 7.18 percent of the training tokens, which were removed. A suffix array takes 8 bytes per token, 10 to 100 times less memory than a suffix tree, and it can be built in linear time.

**Animation: Finding a repeated span with a suffix array**
1. Two short documents joined into one sequence; | marks the boundary. Positions 0 to 15.
2. Sort every suffix alphabetically and keep its start position. Suffix 15 ('all') sorts first, then suffix 7 ('all | great ...').
3. Compare each suffix with its neighbour: how many tokens match before they differ (stopping at the boundary)? Suffixes 11 and 3 are neighbours and share 5 tokens.
4. So 'get free gifts on all' starts at both 3 and 11: a repeated span found in one pass. Real runs use 50 tokens as the minimum, not 4.

Lee et al.'s near-duplicate method used MinHash over 5-grams with 9,000 hashes, grouped as 450 bands of 20 (a pair is a candidate if all 20 minimums in any band agree), then confirmed candidates by edit similarity. It found near-duplicates in 3.04 percent of C4's documents and 13.63 percent of RealNews's (a large crawl of news articles). Their released ExactSubstr code is written in Rust; its README notes that deduplicating C4 (about 300GB) needed over 600GB of RAM. What does all this buy? RefinedWeb (Penedo et al., 2023, the Falcon LLM team) showed that web data alone, filtered and deduplicated thoroughly enough, trained models that significantly beat models trained on The Pile at equal compute, and still yielded five trillion tokens from Common Crawl.

> **key:** Clean before you mix. Cheap rules remove describable junk, a perplexity filter keeps text resembling a reference (with its biases), and exact plus near deduplication removes copies. Pipelines also remove documents that overlap evaluation sets, usually by matching long n-grams (GPT-3 used 13-grams), so benchmark scores measure generalization rather than memorization. Each step shrinks domains, so redo the epoch math of lesson 5 and rerun the mixing step on the cleaned data.

**Quiz:** Two pages share 85 percent of their shingles (Jaccard 0.85). Their MinHash signatures are split into 20 bands of 5 hashes; a pair becomes a candidate if all 5 minimums agree in at least one band. How likely is it that they are compared?
A. About 44 percent, the chance one band matches
B. About 85 percent, the Jaccard similarity itself
C. About 5 percent
D. Over 99.99 percent

*Answer:* D. Over 99.99 percent. One band matches with probability 0.85 to the 5th = 0.444. All 20 bands miss with probability (1 - 0.444) to the 20th, about 8 in a million, so the pair is compared with probability 1 - 0.000008, over 99.99 percent. Banding turns a moderate per-band chance into near certainty for very similar pairs.

**Quiz:** Why do pipelines run heuristic rules before a perplexity filter or a model-based classifier?
A. Rules are more accurate than models
B. The order does not matter for cost
C. Rules only count words and symbols, so they cheaply remove obvious junk before the expensive model-based steps run
D. Perplexity filters only work on text that has been deduplicated

*Answer:* C. Rules only count words and symbols, so they cheaply remove obvious junk before the expensive model-based steps run. A rule is a few counts per page; a language model or classifier must process every token. Removing describable junk first shrinks what the costly steps must score. Orders still vary between pipelines.

**Quiz:** After exact and near deduplication, your forum domain shrinks from 20B to 8B unique tokens. You keep its learned weight of 0.04 in a 1T-token run. What changed?
A. Its epochs went from 2 to 5, past the roughly 4 where repetition is nearly free, so recompute the weights or cap the domain
B. Nothing, because the weight is unchanged
C. Its epochs halved, because duplicates no longer count
D. The domain is now read less than once

*Answer:* A. Its epochs went from 2 to 5, past the roughly 4 where repetition is nearly free, so recompute the weights or cap the domain. 0.04 x 1T = 40B tokens. Before dedup that was 40 / 20 = 2 epochs; now it is 40 / 8 = 5 epochs. Dedup removes copies from the data, but a fixed weight brings the repetition straight back through extra epochs.

## Lesson 10: Curation inside a domain: quality filters from phi-1 to FineWeb-Edu

Mixing decides **how much** of each domain to read. Curation decides **which documents** inside a domain are worth reading at all. They are complementary: DoReMi cannot drop a useless file from GitHub, and a document filter cannot tell you whether code should be 5% or 20% of the mix.

**phi-1** (Microsoft Research, 2023), a small 1.3B-parameter Python coding model, made the case for aggressive filtering. Starting from about 35B tokens of Python from The Stack (BigCode's dataset of permissively licensed GitHub source code) and StackOverflow, the authors had GPT-4 rate about 100k samples for their *educational value for a student whose goal is to learn basic coding concepts*. They then trained a random forest (an ensemble of decision trees) on embeddings from CodeGen, Salesforce's open code language model, to predict that rating for every file, and kept about 6B tokens. The same pattern later reappeared as **FineWeb-Edu** (Hugging Face, 2024), a filtered slice of FineWeb, Hugging Face's 15-trillion-token dataset of cleaned Common Crawl web pages.

**Animation: Classifier-based quality filtering (phi-1, FineWeb-Edu pattern)**
1. Take a small random sample of the corpus: about 100k files for phi-1, 460k web pages for FineWeb-Edu.
2. A large model labels the sample (GPT-4 for phi-1; Llama-3-70B-Instruct scoring 0 to 5 for FineWeb-Edu). Too expensive to run on everything.
3. Train a cheap model to imitate the labels: a random forest on CodeGen embeddings (phi-1), a linear regressor on a frozen embedding model (FineWeb-Edu).
4. Run the cheap model over the full corpus. FineWeb-Edu needed 6,000 H100 GPU hours to score 15 trillion tokens.
5. Keep documents above a threshold. FineWeb-Edu keeps score 3 or more: 1.3T of 15T tokens, about 9%.

**Animation: phi-1: HumanEval pass@1 for a 350M model by training data**
1. pass@1: share of HumanEval coding problems solved by one sample. Unfiltered deduplicated Python plus StackOverflow saturates at 12.19% even after 96k steps (about 200B tokens).
2. The filtered subset reaches 17.68% after only 36k steps.
3. Adding GPT-3.5-generated synthetic textbooks to the filtered data reaches 20.12%.

The full 1.3B phi-1 model, trained on under 7B tokens of filtered and synthetic data for about 8 passes and then finetuned on about 180M tokens of synthetic exercises, reported 50.6% pass@1 on HumanEval, OpenAI's set of 164 hand-written Python problems checked by unit tests. Its base model before finetuning reported 29%.

**FineWeb-Edu** applied the same idea to general web text at scale. Llama-3-70B-Instruct (Meta's 70B instruction-tuned model) scored 460k pages from 0 to 5 on an additive rubric aimed at grade-school to middle-school knowledge. A linear regressor on frozen embeddings from Snowflake-arctic-embed-m, a small open text embedding model, was trained on 410k of them and validated on 50k (F1 82% at threshold 3; F1 is the harmonic mean of precision and recall, 2PR/(P+R), for the keep-or-drop decision). In a 1.71B-parameter, 350B-token ablation (a controlled training run where only the data changes), MMLU rose from 33% to 37% and ARC from 46% to 57% compared with unfiltered FineWeb. MMLU (Massive Multitask Language Understanding) is multiple-choice questions over 57 school and professional subjects; ARC (AI2 Reasoning Challenge) is grade-school science multiple choice. The authors also tracked OpenBookQA (elementary science questions that need a fact from a small book of facts) and HellaSwag (picking the commonsense ending of a short scene).

Which filter is best? DCLM (DataComp for Language Models, Li et al., 2024) built a testbed to answer that under fixed conditions: a 240T-token pool from Common Crawl, fixed training recipes at five scales from 412M to 7B parameters, and 53 downstream evaluations. Filters are compared by training the same model on each filtered set and scoring **CORE**, an average over 22 low-variance tasks rescaled so 0 is random guessing and 1 is perfect. Model-based filtering turned out to be the key step. The winner was a **fastText** classifier (a fast linear text classifier over word and character n-grams) trained to separate instruction-style data (OpenHermes 2.5 and top r/ExplainLikeImFive posts) from random web pages, keeping the top 10 percent. The resulting DCLM-Baseline trained a 7B model to 64 percent 5-shot MMLU on 2.6T tokens.

**Animation: DCLM: filters compared at the 1B scale (CORE score)**
1. Every filter runs on the same RefinedWeb-rules data; same 1.4B model and 28.8B-token budget, only the data changes. CORE on a 0 to 100 scale.
2. Perplexity filtering (29.0) beats rule-only RefinedWeb filtering (27.5), and the fastText classifier is best at 30.2. The classifier leads the rules by 2.7 points.

**Predict:** Why did FineWeb-Edu settle on threshold 3 rather than keeping only the very best pages (score 4 or 5), which would look even more educational?

*Answer:* Because filtering is a tradeoff, not a free win. The authors tried several thresholds and chose 3 as the best balance between knowledge and reasoning benchmarks (MMLU, ARC, OpenBookQA) and others like HellaSwag. A stricter threshold throws away more data and more kinds of text; what the classifier calls 'educational' is not everything a general model needs.

> **warn:** A quality classifier encodes someone's definition of quality and, like lesson 9's perplexity filter, inherits the biases of the examples it was trained to prefer. If that definition was tuned by watching a benchmark, the filtered data can look great on that benchmark and lose breadth elsewhere. DoReMi's appeal is the opposite stance: it uses no downstream data at all. phi-1's authors also had to analyze possible HumanEval contamination in their data, meaning test problems or near-copies leaking into the training set.

> **key:** Think in two levels. **Within** a domain, clean and filter documents (lesson 9's rules, deduplication and benchmark decontamination, then a classifier). **Across** domains, choose weights with a method like DoReMi or a fitted mixing model. Then rerun the mixing step, because filtering changes each domain's size and difficulty.

**Quiz:** Your GitHub domain is full of auto-generated config files. Which tool addresses this directly?
A. DoReMi, by lowering GitHub's domain weight
B. A document-level quality filter that drops low-value files inside the domain
C. Raising the smoothing parameter c
D. Iterated DoReMi with more rounds

*Answer:* B. A document-level quality filter that drops low-value files inside the domain. DoReMi can only scale the whole GitHub domain up or down, which also cuts the good code. Removing specific bad documents is a curation job, like phi-1's educational-value classifier.

**Quiz:** After filtering removes 90% of your web domain, should you reuse the domain weights DoReMi produced before filtering?
A. No, filtering changes the domain's size, difficulty and excess losses, so the weights should be recomputed
B. Yes, weights are a property of the domain's name
C. Yes, as long as the tokenizer is unchanged

*Answer:* A. No, filtering changes the domain's size, difficulty and excess losses, so the weights should be recomputed. DoReMi's weights come from per-domain excess losses measured on the actual data. A filtered domain is different data with a different loss profile, and a 90% smaller domain may now be repeated many times at the old weight.

## Sources

- [Xie et al. 2023, DoReMi: Optimizing Data Mixtures Speeds Up Language Model Pretraining](https://arxiv.org/abs/2305.10429)
- [DoReMi reference implementation (GitHub)](https://github.com/sangmichaelxie/doremi)
- [Sagawa et al. 2019, Distributionally Robust Neural Networks for Group Shifts (Group DRO)](https://arxiv.org/abs/1911.08731)
- [Oren et al. 2019, Distributionally Robust Language Modeling](https://arxiv.org/abs/1909.02060)
- [Gao et al. 2020, The Pile: An 800GB Dataset of Diverse Text for Language Modeling](https://arxiv.org/abs/2101.00027)
- [Gunasekar et al. 2023, Textbooks Are All You Need (phi-1)](https://arxiv.org/abs/2306.11644)
- [Penedo et al. 2024, The FineWeb Datasets (FineWeb-Edu)](https://arxiv.org/abs/2406.17557)
- [Liu et al. 2024, RegMix: Data Mixture as Regression for Language Model Pre-training](https://arxiv.org/abs/2407.01492)
- [Ye et al. 2024, Data Mixing Laws](https://arxiv.org/abs/2403.16952)
- [Muennighoff et al. 2023, Scaling Data-Constrained Language Models](https://arxiv.org/abs/2305.16264)
- [Chung et al. 2023, UniMax: Fairer and More Effective Language Sampling for Large-Scale Multilingual Pretraining](https://arxiv.org/abs/2304.09151)
- [Chen et al. 2024, Aioli: A Unified Optimization Framework for Language Model Data Mixing](https://arxiv.org/abs/2411.05735)
- [Magnusson et al. 2025, DataDecide: How to Predict Best Pretraining Data with Small Experiments](https://arxiv.org/abs/2504.11393)
- [Llama Team, Meta 2024, The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
- [OLMo Team 2024, 2 OLMo 2 Furious (OLMo 2 and Dolmino Mix 1124)](https://arxiv.org/abs/2501.00656)
- [Hu et al. 2024, MiniCPM: Unveiling the Potential of Small Language Models with Scalable Training Strategies](https://arxiv.org/abs/2404.06395)
- [Rae et al. 2021, Scaling Language Models: Methods, Analysis and Insights from Training Gopher](https://arxiv.org/abs/2112.11446)
- [Wenzek et al. 2019, CCNet: Extracting High Quality Monolingual Datasets from Web Crawl Data](https://arxiv.org/abs/1911.00359)
- [Lee et al. 2021, Deduplicating Training Data Makes Language Models Better](https://arxiv.org/abs/2107.06499)
- [deduplicate-text-datasets: ExactSubstr suffix-array deduplication code (GitHub)](https://github.com/google-research/deduplicate-text-datasets)
- [Penedo et al. 2023, The RefinedWeb Dataset for Falcon LLM](https://arxiv.org/abs/2306.01116)
- [Li et al. 2024, DataComp-LM: In Search of the Next Generation of Training Sets for Language Models (DCLM)](https://arxiv.org/abs/2406.11794)
- [Hernandez et al. 2022, Scaling Laws and Interpretability of Learning from Repeated Data](https://arxiv.org/abs/2205.10487)
