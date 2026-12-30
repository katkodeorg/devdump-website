# Diffusion language models: generating text in parallel

Instead of writing one token at a time, a diffusion LM starts from a block of blanks and fills many in at once. Here is how masked diffusion went from a curiosity to 100B-parameter open models and commercial APIs.

## One token per forward pass is the bottleneck

An autoregressive (AR) language model writes left to right: each new token needs a full forward pass through the network, conditioned on everything before it. At small batch sizes that pass is dominated by reading the weights from memory, so most of the GPU's arithmetic sits idle while the model emits a single token. Long answers, and especially long reasoning traces, are slow for this reason alone.

A **diffusion language model** changes the generation order. It starts from a sequence (or block) of placeholder tokens and repeatedly predicts all of them in parallel, keeping the predictions it is confident about and revisiting the rest. Each pass can finalize many tokens. Google's DiffusionGemma model card reports roughly 15 to 20 tokens per forward pass; NVIDIA reports that its Nemotron-Labs-Diffusion 8B model decodes 5.9 times more tokens per forward pass than Qwen3-8B.

The cost is that the model must learn to predict tokens whose neighbours are also unknown, and parallel guesses can disagree with each other. The research story is about making that trade worth it.

## From image noise to masked tokens

Diffusion models began with Sohl-Dickstein and colleagues (2015): slowly destroy data with a fixed noising process, then train a network to reverse it step by step. That works naturally for continuous pixels, but text is a sequence of discrete symbols, so "add a little Gaussian noise" has no direct meaning.

Two routes followed. The **discrete** route replaced Gaussian noise with random token corruption. Hoogeboom et al. (2021) introduced *multinomial diffusion*, which resamples tokens toward a uniform distribution. Austin et al. (2021) generalized this as **D3PM**, where any transition matrix defines the corruption, including an *absorbing state*: each token is independently replaced by a special `[MASK]` token, and once masked it stays masked. The D3PM paper noted that this absorbing version connects diffusion to masked language models such as BERT (2018), which already learned to fill in masked words.

The **continuous** route, Diffusion-LM from Li et al. (2022), ran Gaussian diffusion over word embeddings and rounded back to tokens at the end. It enabled gradient-based control of syntax and other attributes, but rounding was fragile and likelihoods lagged far behind AR models.

Meanwhile MaskGIT (Chang et al., 2022) showed in images what parallel decoding could buy: a bidirectional transformer predicts every masked token at once, keeps the most confident ones, and remasks the rest. The paper reports up to 64x faster decoding than raster-order AR generation. That confidence-based unmasking loop is essentially the sampler most text diffusion models still use.

## Closing the likelihood gap, 2023 to 2024

For years discrete diffusion trailed AR models badly on perplexity. Lou, Meng and Ermon's **SEDD** (2023) attacked the training objective: they proposed *score entropy*, a discrete analogue of score matching that learns ratios between the probabilities of neighbouring sequences. The authors report 25 to 75 percent lower perplexity than earlier diffusion LMs and results competitive with GPT-2, plus a direct compute and quality dial (similar quality with 32x fewer network evaluations).

In mid-2024 three groups independently showed the absorbing (masked) case is much simpler than it looked. **MDLM** (Sahoo et al.) and **MD4** (Shi et al.) derived that the continuous-time training bound is just a weighted average of ordinary masked-LM cross-entropy losses over different masking rates. **RADD** (Ou et al.) showed the model does not even need to know the noise level: the quantity it estimates equals the conditional probability of clean tokens times a known scalar, which links masked diffusion to *any-order* autoregressive models. With modern training recipes, MDLM approached AR perplexity at GPT-2 scale.

The practical upshot: a masked diffusion LM is a bidirectional transformer trained with a randomly varying mask ratio, sampled by iterative unmasking. That made it easy to scale with standard LLM infrastructure.

## Scaling up: LLaDA, AR conversion and block diffusion

**LLaDA** (Nie et al., Renmin University and Ant Group, 2025) trained an 8B masked diffusion model from scratch with the standard pretrain then SFT pipeline. The authors report it is competitive with LLaMA3 8B on in-context learning and, notably, handles the *reversal curse* (it beat GPT-4o at completing reversed poem lines), a task where left-to-right training is structurally weak.

Training from scratch is expensive, so a parallel line converts AR checkpoints. Gong et al. (2024) turned GPT-2 and LLaMA models up to 7B into DiffuGPT and DiffuLLaMA with under 200B tokens of continued pretraining. **Dream 7B** (HKUNLP, 2025) used the same AR-initialization idea plus token-level noise rescheduling.

Two problems remained for speed. Bidirectional attention breaks the KV cache, because every position can change every step; and full-sequence diffusion needs a fixed output length. **Block diffusion** (Arriola et al., 2025) splits the output into blocks generated left to right, with diffusion inside each block, so finished blocks can be cached and lengths are flexible. **Fast-dLLM** (Wu et al., NVIDIA and HKU, 2025) added an approximate block-wise KV cache and a confidence threshold for parallel unmasking; the authors report up to 27.6x throughput on LLaDA and Dream. Their diagnosis of quality loss is worth remembering: decoding several tokens at once assumes they are independent given the context, which is false when they depend on each other.

## Where it is now: block-wise, converted, and in products

Commercial use started with Inception Labs, whose technical report lists diffusion researchers Stefano Ermon, Aditya Grover and Volodymyr Kuleshov among its authors. The **Mercury** report (2025) describes Mercury Coder Mini and Small at 1109 and 737 tokens per second on H100s in independent measurements by Artificial Analysis. Google DeepMind showed **Gemini Diffusion** as an experimental demo in May 2025, listing 1479 tokens per second sampling speed and coding scores close to Gemini 2.0 Flash-Lite, with weaker science and reasoning scores. ByteDance's **Seed Diffusion Preview** (2025) reports 2,146 tokens per second on H20 GPUs for code.

The recent trend is convergence on block-wise generation from converted AR models. **LLaDA2.0** (Ant Group, December 2025) converts AR MoE models into 16B and 100B diffusion models with a warm-up, stable, decay schedule over block size. **Mercury 2** (Inception, February 2026) is a reasoning model; Inception reports 1,009 tokens per second on Blackwell GPUs and 128K context; **Mercury 3** (October 2026) scales the same approach to over 40 times Mercury 1's parameters, again with vendor-reported speeds above 1,000 tokens per second. NVIDIA's **Nemotron-Labs-Diffusion** (May 2026) trains one model jointly for AR and diffusion and uses diffusion to draft and AR to verify, a form of self-speculative decoding. **DiffusionGemma** (June 2026) is an open Apache 2.0 model built on Gemma 4 26B A4B that denoises 256-token canvases with up to 48 steps each.

The research side is questioning masking itself. Sahoo et al.'s 2026 scaling study finds that *uniform-state* diffusion (tokens are swapped for random tokens, so the model can revise any position) can be preferable despite worse perplexity, because it samples faster in few steps. Their follow-up, **Uno** (September 2026), keeps an AR model and adds small diffusion weights that draft tokens the AR distribution accepts losslessly; the authors report up to 3x speedups over the base model.

## The honest tradeoffs

Speed claims depend heavily on setting. Diffusion wins most at low batch size, where AR decoding is memory bound and parallel token prediction uses idle compute. At high concurrency an AR server is already compute bound, so the advantage shrinks; that is why Nemotron-Labs-Diffusion keeps an AR mode and picks a mode by load.

Quality per token still usually trails the best AR models of the same size on reasoning-heavy benchmarks; Google's own Gemini Diffusion table shows it behind Flash-Lite on GPQA Diamond and BIG-Bench Extra Hard, and the DiffusionGemma card shows 69.1 versus 88.3 percent for its AR parent on AIME 2026. Most headline throughput numbers come from the model developers. And the field has quietly moved back toward AR structure (blocks, KV caches, AR initialization), so today's production diffusion LMs are best read as *semi-autoregressive*: sequential across blocks, parallel within them.
