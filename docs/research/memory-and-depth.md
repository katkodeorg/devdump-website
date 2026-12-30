# Learned memory and adaptive depth: test-time training and looped models

Two ideas loosen the fixed shape of a Transformer: layers whose memory is a small model trained while it reads, and blocks reused in a loop so a model can think for more steps without more parameters.

## Two fixed budgets a Transformer cannot change

A standard Transformer has two budgets set at design time. The first is **memory**: attention keeps every past key and value, so recall is exact but each new token costs time proportional to the context. Recurrent layers keep a fixed-size state instead, which is cheap but fills up. The TTT paper (Sun et al., 2024) shows what that limit looks like: on long documents, a Transformer's perplexity keeps falling as context grows to 32k tokens, while Mamba's stops improving after about 16k.

The second budget is **depth**. A token passes through each of $L$ layers exactly once, so the model gets a fixed number of sequential steps of computation before it must predict. Problems that need many steps, such as following a chain of references or adding many numbers, either need more layers (more parameters) or explicit chain-of-thought tokens.

This thread follows two lines of work that attack these budgets with the same tool, **reuse with learning**:

- **Learned memory.** Make the recurrent state the weights of a small model, and update it by gradient descent on the context as it streams in. This is test-time training (TTT), and Titans is its best-known descendant.
- **Adaptive depth.** Apply one block of layers many times, so depth becomes a knob you set at inference. This runs from Universal Transformers to today's looped language models.

Both trade wall-clock time and training complexity for flexibility, and both are still mostly tested at small scale.

## Memory as a model you train while reading

The roots are **fast weights**. Schlag, Irie and Schmidhuber (2021) showed linear attention is a fast weight memory: a matrix rewritten at every token by adding outer products of values and keys. They also proposed a delta-rule write that corrects what is stored instead of only adding.

**TTT layers** (Sun et al., 2024) generalized that view. The hidden state is the weights $W$ of a small model $f$, linear in TTT-Linear or a two-layer MLP in TTT-MLP. Each token takes one gradient step on a self-supervised loss, $\lVert f(\theta_K x_t; W) - \theta_V x_t\rVert^2$, and the output is $f(\theta_Q x_t; W)$. The projections play the roles of key, value and query, and they are learned in an outer loop by ordinary next-token training, a form of meta-learning. With a linear model and batch size 1, one gradient step is exactly the delta rule. For speed the paper takes gradients in mini-batches of 16 tokens and computes each block with matmuls.

**Titans** (Behrouz, Zhong and Mirrokni, Google Research, December 2024) asked what a good long-term memory needs. Its memory is a deeper MLP trained the same way, but the update uses momentum, so a surprising event keeps being written for several tokens after it, and a forget gate that decays old content. Titans pairs this memory with attention, which acts as precise short-term memory, and with learned persistent tokens. The authors report better results than Transformer++ and recent linear recurrent baselines at 340M to 760M parameters, and needle-in-a-haystack retrieval beyond 2M tokens.

The same group's **Miras** framework (April 2025) then described linear attention, DeltaNet, Gated DeltaNet, TTT and Titans as choices along four axes: memory architecture, inner objective ("attentional bias"), retention or forgetting, and the inner optimizer.

## Depth as a loop: from Universal Transformers to latent reasoning

**Adaptive Computation Time** (Graves, DeepMind, 2016) let an RNN learn how many internal steps to take per input, using a halting probability and a small "ponder" cost. **Universal Transformers** (Dehghani, Gouws, Vinyals, Uszkoreit and Kaiser, 2018) brought this to Transformers: one block with shared weights is applied repeatedly to all positions, each position can halt on its own with ACT, and a timestep embedding tells the block which step it is on. The authors showed UTs generalize better on algorithmic tasks and are Turing-complete under certain assumptions. **ALBERT** (Lan et al., Google, 2019) used cross-layer parameter sharing mainly to shrink BERT, citing UT as a related strategy.

Interest returned with reasoning models. **Relaxed Recursive Transformers** (Bae et al., Google DeepMind and KAIST, 2024) converted pretrained LLMs into looped models with a shared block plus small per-loop LoRA adapters. **Huginn** (Geiping et al., 2025) pretrained a 3.5B-parameter recurrent-depth model on 800B tokens: a prelude embeds the input, a 4-layer core block is looped a random number of times during training, and a coda decodes. Re-injecting the input at every loop and not telling the block its step number made it extrapolate to more loops. The authors report reasoning gains up to compute equivalent to 50B parameters, and per-token early exit without special training.

**Saunshi et al.** (Google Research, 2025) gave the theory and controlled evidence: on many reasoning tasks a $k$-layer block looped $L$ times nearly matches a $kL$-layer model, while gains on memorization-heavy tasks are much smaller. The pattern repeats across papers: looping adds depth for reasoning, not capacity for facts.

## Where it is now: scaling, honest accounting, and end-to-end TTT

**Learned memory.** *Test-Time Training Done Right* (LaCT, Zhang et al., May 2025) found earlier TTT layers often used under 5% of GPU peak FLOPs, so it updates fast weights once per huge chunk (2K to 1M tokens) with window attention inside the chunk. The paper reports up to 70% GPU utilization and nonlinear fast weights as large as 40% of model parameters. Google's **Nested Learning** work (NeurIPS 2025, blog November 2025) treats a model as nested optimization problems updated at different frequencies; its proof-of-concept **Hope** extends Titans with multi-frequency memory blocks and self-modification. **TTT-E2E** (Tandon, Dalal et al., December 2025) goes furthest: a standard Transformer with sliding-window attention keeps training on the context by next-token prediction at test time, with an initialization meta-learned for that. For 3B models on 164B tokens, the authors report it scales with context like full attention, unlike Mamba 2 and Gated DeltaNet, while running 2.7x faster than full attention at 128K tokens.

**Adaptive depth.** **Mixture-of-Recursions** (Bae et al., July 2025) adds routers that give each token its own number of loops and caches KV only for active tokens. **Ouro** (Zhu et al., October 2025) pretrained looped models on 7.7T tokens with an entropy-regularized learned depth; the authors report 1.4B and 2.6B models matching up to 12B models on many benchmarks, with the advantage coming from knowledge manipulation rather than capacity. Then came the accounting. An iso-depth scaling-law study (Schwethelm, Rueckert and Kaissis, April 2026) estimates one loop of a block is worth $r^{0.46}$ unique blocks: at $r = 4$ a 410M looped model matched a 580M plain one but cost as much to train as a 1B model. In July 2026 the **Loopie** authors claimed the opposite outcome for their looped MoE models, reporting they beat compute-matched vanilla baselines. Whether loops pay for their training compute is now the central empirical question.
