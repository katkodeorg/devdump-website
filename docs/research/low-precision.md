# Low precision: FP8 and FP4 training and 1.58-bit models

Every halving of bits roughly halves memory traffic and can double matmul throughput. The field went from FP32 to BF16 to FP8, is now pretraining in 4-bit formats, and some models use only three weight values.

## Bits are the cheapest speedup

Training and serving a large model is dominated by matrix multiplications and by moving weights and activations through memory. Both scale with the number of bits per number. A 32-bit float (FP32) costs twice the memory and bandwidth of a 16-bit one, and on recent GPUs the tensor cores run 8-bit and 4-bit matmuls at higher peak rates than 16-bit ones.

The catch is numerical. A floating-point number splits its bits between an **exponent** (range: how big or small it can be) and a **mantissa** (precision: how many distinct values in each power of two). Fewer bits means values underflow to zero, overflow, or get rounded so coarsely that gradient updates vanish. Each step down the ladder needed a trick to keep training stable, and the tricks are the story of this thread.

The payoff is concrete. OpenAI's gpt-oss model card reports that quantizing the MoE weights (90 percent of parameters) to MXFP4, at 4.25 bits per parameter, lets the 120B model fit on a single 80GB GPU.

## 16 bits: master weights, loss scaling and bfloat16

**Mixed precision training** (Micikevicius et al., Baidu and NVIDIA, 2017) made FP16 work. Weights, activations and gradients are stored in FP16, but an FP32 *master copy* of the weights accumulates updates, because many updates are too small to change an FP16 number. FP16 has a narrow exponent range, so small gradients underflow; **loss scaling** multiplies the loss by a large constant before backpropagation and divides it out afterwards. The paper reports nearly 2x lower memory use.

**bfloat16** (BF16) takes the other trade: 8 exponent bits like FP32 and only 7 mantissa bits. Kalamkar et al. (Intel and Facebook, 2019) showed BF16 training matches FP32 across domains with no hyperparameter changes, because the FP32-sized range removes the need for loss scaling. BF16 with FP32 master weights became the default recipe for LLMs.

## 8 bits: E4M3, E5M2 and finer-grained scaling

FP8 is too narrow for one global format. Micikevicius et al. (NVIDIA, Arm and Intel, 2022) proposed two encodings: **E4M3** (4 exponent, 3 mantissa bits) with extended range for weights and activations, and **E5M2** for gradients, which need range more than precision. Each tensor gets a scale factor so its values land inside the representable range. The authors matched 16-bit quality on models up to 175B parameters with unchanged hyperparameters. Microsoft's **FP8-LM** (Peng et al., 2023) extended FP8 to gradients, optimizer states and distributed communication, reporting a 39 percent memory reduction and 75 percent speedup over BF16 Megatron-LM on a 175B model.

Long runs exposed new failures. Fishman et al. (Intel and Technion, 2024) trained in FP8 to 2T tokens and found instabilities only after long training, traced to SwiGLU amplifying outliers; their Smooth-SwiGLU fix trained a 7B model on par with BF16 at up to about 34 percent higher throughput.

**DeepSeek-V3** (December 2024) was the first to validate FP8 training on an extremely large model, per its authors. The key change was granularity: instead of one scale per tensor, activations get a scale per 1x128 tile and weights per 128x128 block, with higher-precision accumulation. That let it use E4M3 everywhere, and the authors note the idea matches microscaling formats.

## 4 bits: microscaling, MXFP4 and NVFP4

At 4 bits a float (E2M1) has only a handful of values, so the scale must follow the data closely. The **microscaling (MX)** formats (Rouhani et al., 2023, with authors from Microsoft, AMD, Intel, Meta, NVIDIA and Qualcomm) attach a shared scale to every block of 32 elements. In MXFP4 that scale is a power of two stored in 8 bits (UE8M0). The paper showed the first generative LM training with sub-8-bit weights, activations and gradients at minimal accuracy loss.

NVIDIA's **NVFP4**, supported on Blackwell, refines this: blocks of 16, an E4M3 block scale with real mantissa bits, and a second FP32 scale per tensor. NVIDIA's NVFP4 pretraining paper (2025) adds random Hadamard transforms to spread outliers, 2D block scaling so forward and backward passes see consistent values, stochastic rounding for gradients, and keeps some layers in BF16. They trained a 12B model on 10T tokens in NVFP4 with loss and accuracy comparable to FP8. In an 8B ablation, MXFP4 needed 36 percent more tokens to match NVFP4's loss.

In parallel, **Quartet** (Castro et al., 2025) ran all linear-layer matmuls in MXFP4 on Blackwell kernels and fitted a low-precision scaling law showing where fully FP4 training is compute-optimal.

## 1.58 bits: ternary weights with BitNet

A different line asks how few weight values a model needs. Microsoft Research's **BitNet** (Wang et al., 2023) replaced linear layers with `BitLinear`, training 1-bit weights from scratch. **BitNet b1.58** (Ma et al., 2024) allowed three values, {-1, 0, +1}, which is $\log_2 3 \approx 1.58$ bits. Weights are scaled by their mean absolute value and rounded; activations use 8 bits. The authors report matching an FP16 LLaMA-style baseline from 3B parameters, with 3.55x less memory and 2.71x lower latency at 3B. The authors note that matrix multiplication with such weights needs only integer additions, no multiplications.

**BitNet b1.58 2B4T** (April 2025) is the first open native ternary model at 2B parameters, trained on 4T tokens, which the authors report performs on par with full-precision open models of similar size. BitNet models are trained from scratch with quantization in the loop (the original BitNet keeps full-precision latent weights and uses a straight-through estimator for gradients), so they do not save training compute the way FP8 or FP4 matmuls do; the gains are at inference. Whether the approach holds at much larger scale is not yet publicly demonstrated.

## Where it is now: FP4 pretraining goes to production

FP8 is standard for large training runs, and 4-bit formats are moving from research into flagship models.

**Nemotron 3 Super** (NVIDIA, April 2026), a 120B-total MoE trained on 25T tokens, is the first model in its family pretrained in NVFP4, with all linear layers in NVFP4 except the final 15 percent of the network and some projections kept in BF16. **Nemotron 3 Ultra** (June 2026), a 550B-total MoE, reused the same recipe on 20T tokens; NVIDIA reports an average relative train loss gap under 0.4 percent against BF16 branches. Moonshot's **Kimi K2 Thinking** (November 2025) shipped INT4 MoE weights learned with QAT. **DeepSeek-V4** (April 2026) applies MXFP4 quantization-aware training to MoE expert weights and to the query-key path of its attention indexer (a small scorer that picks which past tokens each query attends to) during post-training. The authors report that the FP4 weights dequantize losslessly to FP8, since E4M3 has enough extra exponent range to absorb the fine-grained FP4 block scales (a condition they verify), so the existing FP8 training framework is reused unchanged.

Research is now focused on why FP4 training diverges and how to simplify the recipe. A May 2026 study on AMD MI355X GPUs with native MXFP4 found quantizing *weight gradients* is the main cause of divergence, and that deterministic Hadamard rotations fix it where stochastic rounding does not. A July 2026 paper traces instability to forward and backward passes scaling the same values differently after transposition and enforces 2D blocks, reporting stable FP4 training up to a 30B MoE. A September 2026 report pairs FP4 with wider UE5M3 block scales so it can drop Hadamard transforms and BF16 final layers, a simpler recipe with less work outside the FP4 matmuls. These are recent single-group results, mostly at 8B scale or below.
