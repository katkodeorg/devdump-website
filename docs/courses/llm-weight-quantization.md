# LLM weight quantization: GPTQ, AWQ and GGUF

How 4-bit and 3-bit LLM checkpoints are made and run: grids and groups, outliers, GPTQ's error repair, AWQ's activation-aware scaling, fast W4A16 kernels, and GGUF k-quants with an importance matrix.

Inference and serving · Advanced · 15 lessons · about 168 minutes · https://devdump.katkode.com/courses/llm-weight-quantization

Why it matters: Quantized weights let large models fit and run fast on smaller GPUs and laptops.

Prerequisites: [GPU and inference basics](https://devdump.katkode.com/courses/study-gpu-and-inference-basics.md), [LLM inference systems and KV-cache memory management](https://devdump.katkode.com/courses/llm-inference-kv-cache.md)

## What you will learn

- Compute bits per weight and decode-floor gains for a quantized format from its group size and block layout
- Explain why outlier activations make round-to-nearest fail and why output error, not weight error, is the right objective
- Trace GPTQ's column-by-column rounding and inverse-Hessian repair on a small example
- Explain how AWQ picks and folds per-channel scales, and when it beats GPTQ
- Predict when a W4A16 kernel speeds up decode and when batching makes it compute-bound
- Read a GGUF file and a llama.cpp block format, and judge a quant by KL divergence rather than its name

## Lesson 1: Why weight bytes decide where a model fits and how fast it decodes

Start with one number: LLaMA-2-7B has 6.74 billion parameters, so in 16-bit floats its weights take 13.5 GB. Store each weight in 4 bits plus a little bookkeeping and the same model takes about 3.5 GB. Nothing about the network changed, only how many bits each weight occupies.

That is **weight quantization**: replacing each 16-bit weight with a small integer code plus a few shared numbers that turn the codes back into real values. This course is about doing it to a trained large language model (LLM) without retraining it and without wrecking its answers.

Two facts carry over from the prerequisites. From *GPU and inference basics*: generating one token at batch 1 reads every weight once, so time per token is at least weight bytes over memory bandwidth (the **decode floor**), and a weight-only kernel (written W4A16: 4-bit weights, 16-bit activations) expands the codes to 16-bit inside the matrix multiply, so it cuts bytes, not FLOPs: decode gets faster, prefill barely moves. From *LLM inference systems and KV-cache memory management*: memory the weights do not use becomes KV cache, which is what lets a server batch many requests.

That first course stopped at round to nearest with one scale per group of weights. This one is about how good 4-bit and 3-bit codes are chosen, stored and run.

Fit matters as much as speed. The llama.cpp quantize README lists an original size of 280.9 GB for Llama 3.1 70B, which is 4 bytes per parameter, so about 140 GB in 16 bits: more than one 80 GB GPU holds. Its `Q4_K_M` file is 43.1 GB, which fits on a single 48 GB card. The GPTQ paper made the same point at 175B parameters: 3-bit OPT-175B takes about 63 GB and runs on one 80 GB A100, where 16-bit inference needed five.

Three different things in an LLM can be quantized, and they behave differently:

- **Weights**: fixed after training, so you can spend minutes or hours choosing the best codes once. This course.
- **Activations**: the inputs to each matrix multiply, different for every token. Quantizing them too (for example W8A8: 8-bit weights and 8-bit activations) lets the multiply itself run on integer or FP8 tensor cores, which speeds up compute-bound prefill. Lesson 15 sketches it; the bit formats live in *FP8 and FP4 training*.
- **The KV cache**: owned by *KV cache compression and quantization*.

**Animation: What gets quantized, and which course owns it**
1. Weight-only (W4A16): the weights travel from memory as 4-bit codes, the most expensive transfer during decode.
2. The kernel expands the codes to 16-bit in registers and multiplies with 16-bit activations. Same FLOPs as before, far fewer bytes.
3. Activation quantization and KV-cache quantization are separate techniques with their own failure modes; this course points to them but stays with weights.

The catch is accuracy. Rounding 6.74 billion weights to 16 levels each moves every layer's output a little, and those errors compound through dozens of layers. The GPTQ paper shows plain rounding of OPT-175B to 4 bits raising perplexity on WikiText-2, a standard set of Wikipedia articles (perplexity is the exponential of the average next-token loss; lower is better) from 8.34 to 10.54, worse than the 10x smaller 13B model in 16 bits. GPTQ itself got 8.37. Most of this course is about how the good methods close that gap.

> **key:** Weight-only quantization is a trade of bytes for a small, measurable loss of accuracy. Bytes set both whether a model fits and its decode floor; the method you use to choose the codes sets how much accuracy you pay.

**Quiz:** The llama.cpp README lists Llama 3.1 70B at about 140 GB in 16 bits and 43.1 GB as Q4_K_M. A team has one 48 GB GPU. What does the 4-bit file buy them?
A. The model fits on one card, with under 5 GB left for the KV cache and activations
B. Nothing: the codes are expanded to 16-bit in GPU memory at load time, so it still needs about 140 GB
C. Room for more than 100 GB of KV cache
D. Prefill becomes about 4x faster, but the model still does not fit

*Answer:* A. The model fits on one card, with under 5 GB left for the KV cache and activations. Fast kernels expand codes in registers and never keep a 16-bit copy, so the resident size is roughly the 43.1 GB file. That leaves under 5 GB, which limits context length and batch size. Fitting is the first prize; weight-only quantization does not speed up compute-bound prefill.

**Quiz:** Why do 4-bit formats report 4.1 to 4.9 bits per weight instead of exactly 4?
A. Each weight needs a sign bit on top of its 4 bits
B. Files are padded to 32-byte alignment, which adds about 10%
C. The 4-bit codes are stored in bytes, so each one really uses 8 bits
D. Groups of weights share extra numbers (scales, sometimes zero points or mins), and some tensors are kept at higher precision

*Answer:* D. Groups of weights share extra numbers (scales, sometimes zero points or mins), and some tensors are kept at higher precision. A group of, say, 128 weights shares one 16-bit scale, adding 16/128 = 0.125 bits per weight; mixtures such as Q4_K_M also keep some tensors at 6 bits. Codes are packed two per byte, so no space is wasted there, and alignment padding is negligible at model scale.

## Lesson 2: Grids, groups and packing: what a 4-bit checkpoint stores

Take eight weights from one row of a layer: 0.12, -0.07, 0.31, -0.22, 0.05, 0.18, -0.29, 0.02. With 4 bits we get 16 codes, 0 to 15, and we need a rule that maps codes back to real numbers. The standard rule is the affine map $r = S(q - Z)$ with a **scale** $S$ (the step between neighbouring levels) and a **zero point** $Z$ (the code that stands for 0). Here is how LLM weight quantizers apply it.

$$
S = \frac{\max(w_{max},0) - \min(w_{min},0)}{2^b - 1}, \qquad Z = \mathrm{round}\!\left(\frac{-\min(w_{min},0)}{S}\right), \qquad q = \mathrm{clamp}\!\left(\mathrm{round}(w/S) + Z,\ 0,\ 2^b-1\right)
$$
*The asymmetric min-max grid used by the GPTQ reference code. The range always includes 0.*

**Animation: One group of 8 weights on a 4-bit asymmetric grid**
1. Range [-0.29, 0.31], width 0.60. Fifteen steps between codes 0 and 15 give S = 0.60 / 15 = 0.04; Z = round(0.29 / 0.04) = 7.
2. Each code is round(w / 0.04) + 7. The smallest weight lands on code 0 and the largest on 15, so all 16 levels are in play.
3. Dequantize: 0.04 x (q - 7). Every weight is now a multiple of 0.04.
4. Errors are at most half a step, 0.02. Root-mean-square error is 0.014. With a shared scale per group, that is the whole storage: 8 codes of 4 bits plus S and Z.

The alternative is a **symmetric** grid: no zero point, codes centred on 0, scale set by the largest magnitude. llama.cpp's `Q4_0` does this with a twist from its source code: it takes the weight with the largest magnitude *including its sign* and sets $d = \text{that weight} / {-8}$, so that weight lands exactly on the end code -8 and codes run from -8 to 7. For our group, $d = 0.31/{-8} = -0.03875$ (a negative scale is fine; it just flips which end is which). RMSE comes out at 0.0125, about the same as the asymmetric grid here, because this group is nearly balanced around zero. For lopsided groups the zero point wins; for balanced ones the symmetric grid saves storing $Z$.

Now the **group size**. One $(S, Z)$ per whole row is cheap but lets one large weight stretch the grid for thousands of others. One per group of $g$ consecutive weights in a row limits the damage to $g$ weights. Every method in this course uses groups; GPTQ and AWQ checkpoints commonly use $g = 128$, llama.cpp uses blocks of 32 or 256.

What does a group cost? Count the extra bits and spread them over the group:

$$
\text{bits per weight} = b + \frac{\text{bits of } S + \text{bits of } Z}{g}, \qquad 4 + \frac{16 + 4}{128} = 4.156, \qquad 4 + \frac{16+4}{32} = 4.625
$$

**Animation: 4-bit storage cost per weight by group size**
1. FP16 scale only (symmetric): 4.125, 4.25 and 4.5 bits per weight. Smaller groups track local ranges better but cost more.
2. FP16 scale plus a 4-bit zero point (asymmetric): 4.156, 4.313 and 4.625.
3. Storing the zero point in 16 bits as well (gpt-fast's INT4 path keeps a BF16 scale and a BF16 zero point) costs a full extra bit at g = 32: 5.0 bits per weight.

Finally, **packing**. Memory has no 4-bit type, so two codes share a byte. Where each code goes is part of the format, because the kernel must unpack it fast. In `Q4_0` a block is 32 weights: a 2-byte FP16 scale, then 16 bytes. Byte $j$ holds weight $j$ in its low 4 bits (a **nibble**) and weight $j + 16$ in its high nibble. That is 18 bytes per 32 weights, $18 \times 8 / 32 = 4.5$ bits per weight. GPU formats pick other orders so that one 32-bit load feeds a tensor-core instruction directly (lesson 11).

**Animation: Q4_0 packing: weights j and j + 16 share byte j**
1. The 32 codes of a block split into two halves: the first 16 fill low nibbles, the last 16 fill high nibbles.
2. Unpacking byte j: (qs[j] AND 0x0F) minus 8 is weight j, and (qs[j] shifted right by 4) minus 8 is weight j + 16, each multiplied by the block scale d.

```
# llama.cpp dequantize_row_q4_0, transcribed to Python
def dequant_q4_0(d, qs):           # d: block scale, qs: 16 bytes
    out = [0.0] * 32
    for j in range(16):
        out[j]      = ((qs[j] & 0x0F) - 8) * d
        out[j + 16] = ((qs[j] >> 4)   - 8) * d
    return out
```
*The same loop as the C source, minus SIMD. The offset of 8 turns unsigned nibbles 0 to 15 into signed codes -8 to 7.*

> **key:** A 4-bit checkpoint is codes plus per-group parameters plus a packing order. Group size trades accuracy for bits: about 0.125 to 0.6 extra bits per weight for typical choices.

**Quiz:** A checkpoint stores 4-bit codes in groups of 64, each group with an FP16 scale and an FP16 zero point. How many bits per weight is that?
A. 4.25
B. 4.5
C. 4.0625
D. 5.0

*Answer:* B. 4.5. Each group adds 16 + 16 = 32 bits shared by 64 weights, 0.5 bits each, so 4 + 0.5 = 4.5. With a 4-bit zero point instead it would be 4 + 20/64 = 4.3125.

**Quiz:** Why do LLM quantizers use groups of 32 to 256 weights instead of one scale per row?
A. Rows are too long to fit one scale in 16 bits
B. Groups let the kernel skip dequantization
C. A single large weight stretches the grid for the whole row; groups confine that damage to a few dozen weights
D. Groups make the codes signed instead of unsigned

*Answer:* C. A single large weight stretches the grid for the whole row; groups confine that damage to a few dozen weights. With one scale per row of 4,096 weights, one outlier sets the step size for all 4,096. With groups of 128 it affects only its own 128, at a cost of a fraction of a bit per weight.

## Lesson 3: Outliers: why plain rounding breaks large models

Put one large value into our group of eight: replace 0.31 with 1.90. The asymmetric grid now has to cover [-0.29, 1.90], so $S = 2.19/15 = 0.146$ and $Z = 2$. The outlier is stored almost perfectly (1.898), but the other seven weights now share levels 0.146 apart.

**Animation: One outlier stretches the grid for its whole group**
1. Same group as lesson 2, with 0.31 replaced by an outlier of 1.90.
2. S = 0.146. Three small weights become exactly 0, the rest snap to plus or minus 0.146 or 0.292. RMSE on the seven normal weights: 0.046, up from 0.014.

That is the basic failure. In LLMs it has a sharper form, documented by Dettmers et al. in the LLM.int8() paper (2022). In transformers at and beyond about 6.7B parameters, a handful of **hidden dimensions** (feature channels of the activations) carry values up to 20x larger than the rest. They are systematic: at 6.7B, about 150,000 outliers occur per sequence but they are concentrated in only 6 feature dimensions across the whole transformer. Zeroing those dimensions, about 0.1% of the features, degrades perplexity by 600 to 1000%.

Note where those outliers live: in the **activations**, the inputs $x$ to each linear layer, not mostly in the weights. Why should a weight-only quantizer care? Because a layer computes $y = \sum_j w_j x_j$. A rounding error $\delta_j$ on weight $j$ moves the output by $\delta_j x_j$. If channel $j$ carries activations 20x larger than its neighbours, the same rounding error on its weights does 20x more damage. Which weights are important depends on the data flowing through them.

$$
y - \hat{y} = \sum_j (w_j - \hat{w}_j)\, x_j = \sum_j \delta_j\, x_j
$$
*The error a layer passes on is weighted by its inputs. Large-activation channels amplify weight errors; correlated channels can make errors cancel or add up.*

Here is the same effect in a small open model. We hooked Qwen2.5-0.5B (24 layers, hidden size 896) on 4,096 WikiText-2 tokens and recorded the largest absolute activation entering two layers per block.

**Animation: Largest input activation per channel, Qwen2.5-0.5B**
1. Input to q_proj: the typical channel. Median over the 896 channels of each channel's largest value: 0.16, 2.41, 2.98, 3.56, 2.6.
2. The loudest channel in the same layers: 3.7, 46.6, 39.2, 31.9, 37.6, 9 to 23 times the median. In blocks 6, 12 and 18, channels 62, 208 and 646 are all among the top four, and 646 again in block 23: the same few dimensions recur.
3. The MLP's down projection, loudest input channel per block: 7.9, 13.4, 8.5, 31.3 and 152, growing toward the output; in block 23 the median channel maximum is 6.46. Simplified: 4,096 tokens of one corpus.

LLM.int8() handles activation outliers by **mixed-precision decomposition**: columns of $X$ with any value above a threshold $\alpha = 6.0$ go through a 16-bit multiply, the other 99.9% through an 8-bit one. It works, but the irregular split costs speed. The GPTQ paper notes LLM.int8() reduces memory with the same runtime as FP16. GPTQ and AWQ take a different route: keep the activations in 16 bits and choose the weight codes so that the errors that matter stay small.

How bad is plain **round-to-nearest** (RTN), rounding every weight independently? The GPTQ paper's Table 3 quantizes the OPT family with one asymmetric scale per row. At 4 bits RTN is tolerable on some sizes and bad on others; at 3 bits it collapses everywhere.

**Animation: OPT WikiText-2 perplexity, one scale per row (GPTQ paper, Table 3)**
1. OPT-6.7B: 10.86 in FP16, 12.10 with 4-bit RTN. OPT-175B: 8.34 and 10.54.
2. 3-bit RTN: 5.8e3 for 6.7B and 7.3e3 for 175B, hundreds of times off this scale, so the bars are cut off at the top. A perplexity in the thousands means the model emits nonsense.

**Predict:** Our own run quantizes every linear layer of Qwen2.5-0.5B with RTN, asymmetric, groups of 128 (lesson 10 has the details). Full-precision perplexity on a WikiText-2 slice is 14.37. Guess the perplexity at 4 bits and at 3 bits.

*Answer:* 4-bit RTN: 17.22, up 20% from 14.37. 3-bit RTN: 52.43, more than 3.5 times the original. Small models are less robust than the 175B models of the table, but the pattern is the same: one bit fewer turns a noticeable loss into a broken model. The data-aware methods of the next lessons recover most of it: GPTQ reaches 15.41 at 4 bits and 21.36 at 3 bits on the same model.

> **warn:** Misconception: if the weights themselves have no outliers, rounding them is safe. The damage of a weight error is its size times the activation it multiplies. Activation outliers and correlations between channels decide which weight errors matter, so a good quantizer must look at data, not just at the weights.

**Quiz:** Two weights in the same layer get the same rounding error of 0.01. Weight A multiplies a channel whose activations are typically 0.5; weight B multiplies an outlier channel with activations around 10. Compare their typical effect on the output.
A. B moves the output about 20x more than A
B. Same effect, since the errors are equal
C. A matters more, because small activations are more common
D. Neither matters, because errors average out over a row

*Answer:* A. B moves the output about 20x more than A. The output error is the weight error times the activation: 0.01 x 10 = 0.1 versus 0.01 x 0.5 = 0.005, a factor of 20. This is why AWQ ranks channels by activation size and why GPTQ weights errors by input statistics.

**Quiz:** What did LLM.int8() find about the large activation values in models of 6.7B parameters and up?
A. They appear randomly in different dimensions for every token
B. They are concentrated in a few feature dimensions, consistently across layers, and removing them badly damages the model
C. They only appear in the embedding layer
D. They are numerical noise that can be clipped safely

*Answer:* B. They are concentrated in a few feature dimensions, consistently across layers, and removing them badly damages the model. The outliers are systematic: at 6.7B, 150,000 per sequence but in only 6 feature dimensions. Zeroing those dimensions raised perplexity by 600 to 1000%, so they carry real signal and cannot simply be clipped.

## Lesson 4: The layer-wise objective: judge rounding by output error

Rounding each weight to its nearest level minimizes each weight's own error. But the model never sees weights; it sees layer outputs. So the methods in this course ask a different question: which codes make the layer's **output** on real inputs closest to the original? Concretely, take a small calibration set, a few hundred sequences of ordinary text, run it through the model, and record the inputs $X$ of each linear layer.

$$
\hat{W}^{\star} = \arg\min_{\hat{W} \text{ on the grid}} \; \lVert W X - \hat{W} X \rVert_2^2
$$
*The layer-wise reconstruction problem as written in the GPTQ paper. W is d_row by d_col; X holds one column per calibration token.*

This splits nicely by rows: output $i$ only depends on row $i$ of $W$, so each row can be solved on its own. For one row $w$ with rounding error $\delta = w - \hat{w}$, the squared output error summed over tokens is a quadratic form in $\delta$:

$$
\lVert \delta X \rVert^2 = \delta \,(X X^\top)\, \delta^\top = \tfrac{1}{2}\, \delta H \delta^\top, \qquad H = 2 X X^\top
$$
*H is the Hessian (matrix of second derivatives) of this squared error with respect to the row's weights. It depends only on the inputs, so every row of the layer shares it.*

Read $XX^\top$ entry by entry. Its diagonal entry $j$ is the summed square of input channel $j$: large for outlier channels, so errors there cost more (lesson 3). Its off-diagonal entry $(j, k)$ is large when channels $j$ and $k$ rise and fall together. Then errors on weights $j$ and $k$ of opposite sign cancel in the output, and errors of the same sign add up. Rounding each weight independently ignores both effects.

**Predict:** Suppose all input channels were uncorrelated and had equal variance, so $XX^\top$ is a multiple of the identity. Can any choice of grid codes beat plain round-to-nearest on this objective?

*Answer:* No. Then $\delta (XX^\top) \delta^\top = c \sum_j \delta_j^2$, a sum of independent per-weight terms, and each term is smallest when that weight is rounded to its nearest level. Round-to-nearest is optimal exactly when channels are uncorrelated and equally scaled. Real LLM activations are neither, which is the opening GPTQ exploits.

A toy example makes this concrete. One row of four weights, $w = (0.65, 0.39, -0.87, 0.38)$, on a grid with step 0.25. The four input channels have covariance $\Sigma$ below (unit variances, neighbours strongly correlated), so the expected squared output error per token is $\delta \Sigma \delta^\top$.

**Animation: Input covariance of the toy row (proportional to H)**
1. Diagonal: each channel has variance 1, so no channel is an outlier here. The structure is all in the correlations.
2. x0 and x1 move together (0.8), as do x2 and x3 (0.7). An error of +e on w0 can be offset by an error of about -e on w1.

**Animation: Round-to-nearest versus the best grid point**
1. Rounding each weight to its nearest multiple of 0.25 gives errors w - q of -0.10, -0.11, -0.12 and -0.12. All have the same sign, and the channels are positively correlated, so the errors add up. Output error: 0.1292.
2. Searching all nearby grid points finds (0.75, 0.25, -0.75, 0.25): w1 and w3 round the 'wrong' way. Output error: 0.0142, 9x lower.
3. Why it works: w0 is rounded up by 0.10, and w1, which moves with it, is rounded down by 0.14, so their effects on the output largely cancel. Same for w2 and w3.

Exhaustive search is fine for four weights and hopeless for a 4096-column row: with even 2 candidates per weight there are $2^{4096}$ combinations. The next two lessons build the greedy method that finds the same answer on this toy and scales to 175B parameters. It quantizes one weight at a time and, after each, shifts the not-yet-quantized weights to absorb the error.

> **key:** The objective that matters is the layer's output error on real inputs. It is a quadratic form in the rounding errors, with matrix $H = 2XX^\top$ built from calibration activations. Its diagonal says which channels are loud; its off-diagonal says which errors can cancel.

**Quiz:** Why can every row of a layer share the same matrix H = 2 X X^T?
A. Because all rows have the same weights
B. Because H is approximated as the identity
C. Because rows are quantized jointly with one shared scale
D. Because H depends only on the layer's inputs X, which are the same for every output row

*Answer:* D. Because H depends only on the layer's inputs X, which are the same for every output row. Each output is a dot product of one row with the same input vector, so the second derivative of the squared error with respect to that row's weights is 2 X X^T for every row. GPTQ relies on this to share all the inverse-Hessian work across rows.

**Quiz:** In the toy row, round-to-nearest gives output error 0.1292 and the best grid point gives 0.0142. What made the improvement possible?
A. A finer grid step for the best solution
B. Making every individual weight error smaller than with rounding
C. Choosing codes so that errors on correlated channels have opposite signs and cancel in the output
D. Ignoring the off-diagonal entries of the covariance

*Answer:* C. Choosing codes so that errors on correlated channels have opposite signs and cancel in the output. Both use the same 0.25 grid, and the best solution actually has larger individual errors on w1 and w3 (0.14 and 0.13). It wins because those errors offset the errors of their correlated neighbours.

## Lesson 5: Optimal Brain Quantization: round one weight, repair the rest

Here is the greedy idea in plain words. Pick one weight of the row and snap it to the grid. That creates an error. The other weights are still free real numbers, so move them a little to cancel as much of that error as possible, given what the inputs look like. Repeat with the next weight, until all are on the grid.

This is **Optimal Brain Quantization** (OBQ), from Frantar, Singh and Alistarh (2022), which adapts the classic Optimal Brain Surgeon pruning method. Because the error is the quadratic $\tfrac{1}{2}\delta H \delta^\top$, the best repair has a closed form. If weight $q$ is rounded and $F$ is the set of weights still in full precision, the GPTQ paper writes the update as:

$$
\delta_F = -\,\frac{w_q - \mathrm{quant}(w_q)}{[H_F^{-1}]_{qq}} \cdot (H_F^{-1})_{:,q}
$$
*Move every remaining weight along column q of the inverse Hessian, scaled by the rounding error of w_q. The added error of this step is (w_q - quant(w_q))^2 / (2 [H_F^{-1}]_qq).*

Where does this come from? Minimize $\tfrac{1}{2}\delta H \delta^\top$ subject to one constraint: the change of weight $q$ must equal its rounding error, $e_q^\top \delta = \mathrm{quant}(w_q) - w_q$. A Lagrange multiplier gives $\delta \propto H^{-1} e_q$, the $q$-th column of the inverse Hessian, and the constraint fixes the factor. Intuition: $H^{-1}$ tells you how to move the other weights so that the output changes as little as possible. Correlated channels get large compensating moves; independent channels get almost none.

After weight $q$ is fixed, it leaves the free set, so the next step needs the inverse of $H$ with row and column $q$ removed. OBQ does not invert again. It updates the existing inverse with one step of Gaussian elimination:

$$
H_{-q}^{-1} = \left( H^{-1} - \frac{1}{[H^{-1}]_{qq}}\, H^{-1}_{:,q}\, H^{-1}_{q,:} \right)_{-q}
$$

**Animation: OBQ on the toy row, first step**
1. Column 0 of the inverse Hessian for H = 2 Sigma. It is large and negative for w1, because x1 is strongly correlated with x0.
2. Round w0 = 0.65 to 0.75: error w0 - q = -0.10. The factor is -0.10 / 1.417 = -0.0706, and every weight moves by -(-0.0706) x H^-1 column 0.
3. w1 falls from 0.39 to 0.314, w2 from -0.87 to -0.8825, w3 rises to 0.3915. w1 now sits closer to 0.25, so the next rounding will go down.

The original OBQ also picks *which* weight to quantize next greedily: the one whose rounding adds the least error, $\arg\min_q (\mathrm{quant}(w_q)-w_q)^2/[H_F^{-1}]_{qq}$. Each row gets its own order, so each row needs its own sequence of inverse updates. For a $d_{row} \times d_{col}$ matrix that costs $O(d_{row} \cdot d_{col}^3)$.

For a ResNet-50 (25M parameters), OBQ quantizes the whole model in about an hour on one GPU. For a single $4096 \times 4096$ LLM layer, $d_{row} \cdot d_{col}^3 = 4096^4 \approx 2.8 \times 10^{14}$ operations, and a 7B model has 224 such matrices or larger. That cost is the problem GPTQ solves.

> **key:** OBQ's update: after rounding one weight, shift all free weights along the corresponding column of the inverse Hessian. It is exact for the quadratic layer objective, and it is what makes greedy rounding beat independent rounding.

**Quiz:** After OBQ rounds weight q, which free weights move the most?
A. The weights whose input channels are most correlated with channel q, as measured by column q of the inverse Hessian
B. The weights with the largest magnitudes
C. All free weights move by the same amount
D. Only the weight immediately after q in the row

*Answer:* A. The weights whose input channels are most correlated with channel q, as measured by column q of the inverse Hessian. The update is proportional to (H^-1)_{:,q}. Its entries are large for channels whose inputs are tied to channel q, so those weights can best cancel the new error.

**Quiz:** Why is the original OBQ too slow for a 7B LLM?
A. It needs gradients from backpropagation through the whole model
B. It can only quantize to 8 bits
C. It needs the full training set as calibration data
D. Each row picks its own order, so inverse-Hessian updates are repeated per row, costing O(d_row d_col^3) per layer

*Answer:* D. Each row picks its own order, so inverse-Hessian updates are repeated per row, costing O(d_row d_col^3) per layer. OBQ needs no backpropagation and little data. Its cost comes from per-row orders: d_row separate sequences of d_col inverse updates, each O(d_col^2). For 4096 x 4096 layers that is about 2.8e14 operations per layer.

## Lesson 6: GPTQ: one order for all rows, lazy batches and Cholesky

GPTQ (Frantar, Ashkboos, Hoefler and Alistarh, ICLR 2023) keeps OBQ's update and changes three things so it runs on a 175B model in a few GPU hours. Each change is simple once you see what it removes.

**Step 1, arbitrary order.** The authors found that OBQ's greedy choice of the next weight helps little on large layers compared with any fixed order. Their explanation: weights with large errors that get postponed end up quantized last, when few free weights remain to absorb them. So GPTQ quantizes column 0 of every row, then column 1, and so on. Now the set of free weights $F$ is the same for all rows, and $H_F^{-1}$ depends only on $X$, so the inverse update happens once per column instead of once per weight. Cost drops from $O(d_{row} \cdot d_{col}^3)$ to $O(\max\{d_{row} \cdot d_{col}^2,\ d_{col}^3\})$: for a $4096 \times 4096$ layer, from about $2.8 \times 10^{14}$ to $6.9 \times 10^{10}$, a factor of 4,096.

**Animation: All rows advance through the columns together**
1. Simplified picture of one layer. Light cells are weights still in full precision.
2. Column 0 of every row is rounded at once (dark). The same inverse-Hessian row repairs columns 1 to 7 in every row.
3. Columns 0 to 3 done. Because all rows share the order, one sequence of d_col inverse updates serves the whole matrix.

**Step 2, lazy batch updates.** Applying the update after every column touches the whole remaining matrix for a handful of FLOPs per entry: memory-bound work that wastes a GPU. But the final rounding of column $i$ depends only on updates to column $i$. So GPTQ processes $B = 128$ columns at a time, applying updates only inside that block, and then updates all later columns in one large matrix multiply. Same arithmetic, far fewer passes over memory; the paper reports an order of magnitude speedup on very large models.

**Step 3, Cholesky reformulation.** Repeating the inverse update thousands of times accumulates floating-point error, and on models beyond a few billion parameters $H_F^{-1}$ sometimes became indefinite, sending weights off in wrong directions. The fix: the only part of $H_F^{-1}$ each step needs is row $q$ from the diagonal onward, and those rows, taken over all steps, are exactly the rows of the upper **Cholesky factor** of $H^{-1}$ (the triangular matrix $U$ with $U^\top U = H^{-1}$), up to a division by $\sqrt{[H_F^{-1}]_{qq}}$. So GPTQ computes $U$ once with a stable library routine and never updates an inverse again. It also adds **dampening**: $\lambda$ equal to 1% of the average diagonal of $H$ is added to the diagonal before inverting.

$$
\text{for } j = 0, 1, \dots:\quad q_j = \mathrm{quant}(w_j), \quad e_j = \frac{w_j - q_j}{U_{jj}}, \quad w_{j:} \leftarrow w_{j:} - e_j\, U_{j,\,j:}
$$
*Algorithm 1 of the paper for one row (block structure omitted). U is the upper Cholesky factor of H^{-1}.*

**Animation: GPTQ's inner loop on the toy row**
1. The upper Cholesky factor of H^-1. Its diagonal is 1.190, 0.904, 0.990, 0.707.
2. Column 0: 0.65 rounds to 0.75. Error divided by U[0,0]: -0.10 / 1.190 = -0.0840.
3. Repair: w1 drops to 0.314, w2 to -0.8825, w3 rises to 0.3915. Same numbers as the OBQ step in lesson 5.
4. Column 1: 0.314 rounds to 0.25 (plain rounding of 0.39 would have given 0.5). err = 0.0708; w2 and w3 move to -0.8335 and 0.3765.
5. Column 2: -0.8335 rounds to -0.75; err = -0.0844 pushes w3 down to 0.318.
6. Column 3: 0.318 rounds to 0.25. Result (0.75, 0.25, -0.75, 0.25), output error 0.0142: the same point the exhaustive search found, versus 0.1292 for rounding.

Notice two things in the trace. First, each repair pushes later weights toward a grid point that cancels earlier errors, which is how 0.39 ended up at 0.25. Second, the loop has no search: one pass, one rounding per weight. Greedy does not guarantee the optimum in general; it happens to find it on this toy.

**Predict:** GPTQ rounds the columns in a fixed order. When it rounds the last column of a row, how many free weights remain to absorb its error?

*Answer:* None. The last column's error is simply kept. That is the weakness behind the paper's remark about late weights, and it motivates the act-order heuristic of the next lesson: put the columns whose errors matter most first, while many free weights remain to compensate.

> **key:** GPTQ = OBQ's error-repair update + one shared column order (so the inverse work is shared by all rows) + lazy block updates (so the GPU does matrix multiplies, not memory sweeps) + a precomputed Cholesky factor with 1% dampening (so it stays numerically stable).

**Quiz:** Why does using the same column order for every row make GPTQ so much cheaper than OBQ?
A. It lets GPTQ skip the inverse Hessian entirely
B. The free set F is identical for all rows, so H_F^{-1} is computed once per column and shared, instead of once per weight
C. It halves the number of weights that need rounding
D. It allows rows to be quantized on different GPUs

*Answer:* B. The free set F is identical for all rows, so H_F^{-1} is computed once per column and shared, instead of once per weight. H depends only on the inputs, and with a shared order the free set is the same for every row, so a single sequence of d_col updates replaces d_row separate ones: a factor of min(d_row, d_col) less work.

**Quiz:** What problem does the Cholesky reformulation solve?
A. It makes the quantization grid non-uniform
B. It removes the need for calibration data
C. Repeated inverse updates accumulate numerical error that can make H^-1 indefinite on large models; precomputing a stable factor avoids that
D. It converts GPTQ into gradient descent

*Answer:* C. Repeated inverse updates accumulate numerical error that can make H^-1 indefinite on large models; precomputing a stable factor avoids that. The paper reports the indefinite-inverse failure becomes almost certain for at least a few layers on models above a few billion parameters. Reading the needed rows from a Cholesky factor computed once, plus mild dampening, makes the method robust.

## Lesson 7: Running GPTQ: calibration, groups, act-order and results

A real GPTQ run is a loop over transformer blocks. The paper loads one block (6 linear layers in OPT) at a time onto the GPU, runs the calibration inputs through it to accumulate $H = 2XX^\top$ for each layer, quantizes the layers, and then sends the inputs through the now-quantized block to produce inputs for the next block. So later layers are calibrated on what a partly quantized model actually feeds them, which the authors found noticeably better at negligible cost.

**Animation: GPTQ walks the model one block at a time**
1. Calibration inputs run through block 1 in full precision. Hooks record each linear layer's inputs and add them into its H.
2. Each layer of block 1 is quantized with Algorithm 1, using its own H.
3. The same inputs go through the quantized block 1; its outputs become block 2's calibration inputs. Errors from block 1 are visible to block 2, which can partly compensate.
4. Repeat to the last block. Only one block's weights and the activations of the calibration set need to be in GPU memory at once.

**Calibration data.** The paper uses 128 random segments of 2,048 tokens from C4, a large crawl of generic web text, and stresses that no task-specific data is involved. In Hugging Face Transformers, `GPTQConfig(bits=4, dataset="c4", tokenizer=...)` does the same; its documented defaults are `group_size=128`, symmetric quantization (`sym=True`), `damp_percent=0.1` (10% of the mean Hessian diagonal, more conservative than the paper's 1%) and `desc_act=False`.

**Groups.** GPTQ works with any grid, including groups of $g$ consecutive columns, and the group's scale and zero point are computed at the moment its first column is reached, from the *already repaired* weights. On OPT-175B and BLOOM-176B at 3 bits, groups of 1024 columns (about 0.02 extra bits) improved perplexity by about 0.2 on average and groups of 128 (about 0.15 extra bits) by another 0.1.

**Act-order.** The fixed order can be any permutation. The `--act-order` option in the reference repository sorts columns by decreasing $\mathrm{diag}(H)$, which is the summed squared activation of each input channel: loud channels are quantized first, while many free weights remain to absorb their errors. The repository reports it fixed GPTQ's oddly bad result on LLaMA-7B (WikiText-2 perplexity from 7.15 to 6.09, together with `--true-sequential`, which quantizes the layers of a block in sequence) and on OPT-66B at 3 bits (14.16 to 9.95).

There is a catch when act-order and groups are combined. Groups are defined over the *permuted* column order, so a group's members are scattered across the original row, and the kernel needs a per-column group index (`g_idx` in GPTQ checkpoints) to find each weight's scale. Hugging Face notes act-order can improve accuracy and slow down inference. The reference code's `--static-groups` option computes all group grids up front, in the original order, which keeps groups contiguous so act-order needs no inference changes.

**Animation: Act-order: quantize loud input channels first**
1. Illustrative diagonal of H for 8 input channels. Channel 1 is an activation outlier, channel 4 is loud too.
2. Sorting by decreasing diag(H) gives the order 1, 4, 7, 2, 5, 6, 0, 3. The outlier channel goes first, with 7 free weights left to compensate its error.
3. With groups of 4 in this permuted order, group A is channels 1, 4, 7, 2 and group B is 5, 6, 0, 3: scattered in memory, so each column needs a stored group index unless groups are fixed beforehand (static groups).

**Results.** On the OPT family (one scale per row, no groups), GPTQ at 4 bits stays close to FP16 for large models, and at 3 bits it still works where round-to-nearest produced perplexities in the thousands. Quantizing OPT-175B took 4.2 hours on a single A100; OPT-13B took 20.9 minutes and BLOOM-1.7B 2.9 minutes.

**Animation: WikiText-2 perplexity: FP16, RTN and GPTQ (GPTQ paper, Table 3)**
1. OPT-6.7B: 10.86 in FP16; 4-bit RTN 12.10, 4-bit GPTQ 11.39. At 3 bits GPTQ gives 14.86, where RTN gave 5.8e3.
2. OPT-175B: 8.34 in FP16; 4-bit RTN 10.54, 4-bit GPTQ 8.37 (0.03 from FP16). 3-bit GPTQ 8.68, versus 7.3e3 for RTN.

Going lower needs groups. With an FP16 scale and a 2-bit zero point per group, 2-bit GPTQ on OPT-175B gave 9.58 with groups of 128 (about 2.2 bits per weight) and 8.94 with groups of 32 (about 2.6), against 8.34 in FP16. With groups of 8, even ternary weights (-1, 0, +1 times a scale) reached 9.20.

> **warn:** Misconception: GPTQ needs data from the task you will deploy on. The paper calibrates on 128 generic web-text segments and evaluates zero-shot. Calibration data affects the result (lesson 9 compares GPTQ and AWQ on this), but generic text is the standard choice.

**Quiz:** Why does GPTQ feed each block the outputs of the already-quantized previous block, instead of full-precision activations?
A. So each layer is calibrated on the inputs it will really see, letting later layers partly compensate for earlier quantization error
B. Because the full-precision model does not fit in memory
C. Because the Hessian cannot be computed from full-precision activations
D. To make the calibration set smaller

*Answer:* A. So each layer is calibrated on the inputs it will really see, letting later layers partly compensate for earlier quantization error. The paper reports this brings noticeable improvements at negligible extra cost: the inputs to block 2 already include block 1's quantization error, and block 2's repairs take it into account.

**Quiz:** A GPTQ checkpoint was made with desc_act=True and dynamic groups of 128. What does the inference kernel need that a desc_act=False checkpoint does not?
A. A second copy of the weights in FP16
B. A larger calibration set at load time
C. Nothing; act-order only affects quantization time
D. A per-column group index, because each group's columns are scattered across the original row

*Answer:* D. A per-column group index, because each group's columns are scattered across the original row. Groups follow the permuted order, so neighbouring columns can belong to different groups. Kernels must look up each column's scale through the stored index (g_idx), which costs some speed. Static groups avoid this by fixing groups in the original order before quantizing.

## Lesson 8: AWQ: protect the channels with large activations

GPTQ repairs errors after the fact. AWQ, Activation-aware Weight Quantization (Lin et al., MLSys 2024), asks a simpler question first: are all weights equally important? Their experiment on OPT models at 3 bits with groups of 128 says no. Keep just 1% of the input channels of each layer in FP16 and quantize the rest, and the result depends entirely on *which* 1% you keep.

**Animation: OPT-6.7B, INT3 groups of 128: which 1% to keep in FP16 (AWQ, Table 1)**
1. WikiText-2 perplexity: 10.86 in FP16, 23.54 after 3-bit round-to-nearest.
2. Keeping the 1% of channels whose weights have the largest norm barely helps (22.37), no better than a random 1% (24.23).
3. Keeping the 1% whose input activations are largest: 11.39. Even 0.1% gives 11.58. Importance is set by the data flowing in, as lesson 3 predicted.

Mixed precision is awkward for kernels, so AWQ protects those channels without leaving them in FP16. The trick: multiply the weights of input channel $j$ by a factor $s_j > 1$ and divide the matching activation by $s_j$. In exact arithmetic nothing changes, since $(w s)(x/s) = wx$. With quantization, the paper writes the quantizer as $Q(w) = \Delta \cdot \mathrm{Round}(w/\Delta)$ with $\Delta = \max|w| / 2^{N-1}$ (N bits) and compares the errors:

$$
\mathrm{Err}\big(Q(w)\,x\big) = \Delta \cdot \mathrm{RoundErr}\!\left(\tfrac{w}{\Delta}\right) \cdot x, \qquad \mathrm{Err}\!\left(Q(w s)\,\tfrac{x}{s}\right) = \Delta' \cdot \mathrm{RoundErr}\!\left(\tfrac{w s}{\Delta'}\right) \cdot x \cdot \tfrac{1}{s}
$$
*RoundErr is the rounding error in units of the step, roughly uniform with mean 0.25 in both cases.*

If scaling one channel does not change the group maximum, then $\Delta' = \Delta$ and the error on that channel shrinks by a factor $1/s$. The step size is the same, but the weight is now spread over $s$ times as many steps, and its output contribution is divided by $s$ on the way out. The cost appears only when $s$ is large enough to make the scaled weight the new group maximum: then $\Delta'$ grows and *every other* weight in the group gets a coarser grid.

A toy group shows it. Eight weights (0.21, -0.35, 0.08, 0.44, -0.12, 0.30, -0.27, 0.15) multiply eight input channels; channel 2 carries activations about 10 times larger than the others (mean absolute value 7.9 against about 0.8). We quantize to 4 bits with the asymmetric grid of lesson 2 and measure the output error on 4,096 sampled inputs.

**Animation: Toy group: output error after scaling the salient channel by s**
1. Plain rounding: step 0.0527, weight 0.08 is stored as 0.1053, an error of 0.025 that is multiplied by activations near 10. Mean squared output error 0.0650.
2. Scaling channel 2 by s leaves the group max (0.44) unchanged, so the step stays 0.0527. Errors: 0.0031, 0.0107 and 0.0014. Not monotone: for one weight it depends where w times s lands on the grid.
3. Averaged over many channels the effect is smooth. AWQ measured the average error ratio on OPT-6.7B's salient channels: 0.804 at s = 1.25, 0.676 at 1.5, 0.519 at 2, close to 1/s.

On the real model the same trade-off shows up. Scaling OPT-6.7B's 1% salient channels by $s$ changed the group step $\Delta$ in 2.8% of groups at $s = 1.25$, 8.2% at $s = 2$ and 21.2% at $s = 4$. Perplexity improved from 23.54 to 12.87 at $s = 1.25$ and 11.92 at $s = 2$, then got worse again (12.36) at $s = 4$, because the coarser grids started to hurt the non-salient weights.

**Predict:** Scaling a channel's weights by s requires dividing that channel's activations by s at run time. Where can that division go so that inference does no extra work?

*Answer:* Into whatever produced those activations. In a Llama-style block, the inputs of the query, key and value projections come out of an RMSNorm whose per-channel weight can simply be divided by s; the inputs of the MLP's down projection come out of the up projection, whose output rows can be divided by s. The next lesson draws exactly where each scale is folded.

> **key:** AWQ's core move: weight importance is set by activation magnitude, and a weight can be protected by scaling it up before quantization and scaling its input down by the same factor. As long as the group step does not grow, that channel's error shrinks by about 1/s.

**Quiz:** AWQ keeps 1% of channels in FP16 as an experiment. How does it choose them, and why does that choice work?
A. Largest weight norm, because big weights carry the most information
B. At random, because any 1% gives the same benefit
C. Largest input activation magnitude, because weight errors are multiplied by the activations they meet
D. Largest gradient during fine-tuning

*Answer:* C. Largest input activation magnitude, because weight errors are multiplied by the activations they meet. Table 1 shows choosing by weight norm (22.37) is no better than random (24.23), while choosing by activation magnitude gives 11.39. The output error of a weight is its rounding error times its input, so loud input channels matter most.

**Quiz:** Why does a very large scale (s = 4 on OPT-6.7B) give worse perplexity than s = 2?
A. The scaled salient weights become the group maximum more often, enlarging the step for every other weight in those groups
B. Large s overflows FP16
C. The activations become too small to represent
D. AWQ stops working above 3 bits

*Answer:* A. The scaled salient weights become the group maximum more often, enlarging the step for every other weight in those groups. When w times s exceeds the group's previous maximum, the step Delta' grows. At s = 4, 21.2% of groups changed Delta, and the coarser grid hurt the non-salient weights more than the salient ones gained.

## Lesson 9: AWQ in full: scale search, folding and clipping

A good scale for each channel depends on the trade-off the last lesson ended on, so AWQ searches for it. To keep the search small it ties every channel's scale to its average activation magnitude $s_X$ through a single exponent $\alpha$, and picks the $\alpha$ that minimizes the block's output error on calibration data:

$$
s = s_X^{\,\alpha}, \qquad \alpha^\star = \arg\min_{\alpha \in [0,1]} \big\lVert Q\big(W \mathrm{diag}(s)\big)\big(\mathrm{diag}(s)^{-1} X\big) - W X \big\rVert
$$
*alpha = 0 means no scaling; alpha = 1 the most aggressive. The paper uses a grid of 20 values.*

The reference code (`auto_scale.py` in mit-han-lab/llm-awq) adds two details. It normalizes the scales so that $\max(s) \cdot \min(s) = 1$, which keeps the overall magnitude unchanged. And it measures the error not on a single linear layer but on the module the scaled layers feed: for the query, key and value projections, the output of the whole attention block. There is no backpropagation and no per-weight regression, only 20 forward passes per group of layers.

**Animation: Where AWQ folds its scales in a Llama or Qwen2 block**
1. Group 1: one scale vector for q, k and v, which share the same input. The division by s is folded into the RMSNorm's per-channel weight, so it costs nothing at run time.
2. Group 2: gate and up share the post-attention RMSNorm output; same folding.
3. Group 3: the down projection's input is gate times up, so its scale is folded into the rows of the up projection. o proj can be folded into v proj only when their shapes match, which grouped-query attention usually prevents.

After scaling, AWQ also **clips**. For each group of weights it tries shrinking the quantization range to between 100% and 55% of the largest magnitude, in 5% steps (ten candidates), and keeps the range that minimizes the output error on calibration inputs. Clipping one large weight sacrifices it slightly to give everyone else a finer grid, the same trade as in lesson 3 but chosen by data. The reference code skips clipping for the query and key projections because their outputs are multiplied together in attention, which makes the per-layer error a poor proxy.

Because AWQ fits only a few numbers per layer (one exponent applied to the average activation magnitudes, plus clipping ratios) and never adjusts individual weights to the calibration outputs, it needs less calibration data and is less tied to its domain. The paper's Figure 8 (OPT-6.7B, INT3, groups of 128) shows AWQ reaching better perplexity with 16 calibration sequences than GPTQ with 192. And when the calibration set comes from a different domain than the evaluation text, AWQ loses less:

**Animation: Calibrate on one domain, evaluate on another (AWQ, Figure 8b)**
1. Perplexity increase versus calibrating on the evaluation domain itself. Calibrated on PubMed abstracts and evaluated on Enron emails, GPTQ loses 4.89 and AWQ 0.50.
2. The other direction, calibrated on Enron and evaluated on PubMed: GPTQ loses 2.33, AWQ 0.60. GPTQ fits the layer outputs on the calibration inputs closely, which helps in-domain and hurts out of domain.

On Llama models the two methods end up close at 4 bits and AWQ pulls ahead at 3 bits. From the AWQ paper's Table 4 (WikiText-2 perplexity, groups of 128): Llama-2-7B is 5.47 in FP16; at INT4, RTN gives 5.73, GPTQ 5.69, GPTQ with reordering 5.63 and AWQ 5.60; at INT3, 6.66, 6.43, 6.42 and 6.24. The authors also note the methods are orthogonal: combining AWQ with GPTQ improved their INT2 results.

Our own lab run in the next lesson searched $\alpha$ for every block of Qwen2.5-0.5B. At 4 bits the chosen exponent averaged 0.28 for the query-key-value group, 0.34 for gate-up and 0.34 for the down projection, ranging from 0.00 to 0.95 across blocks. The search clearly needs the data: the best exponent differs from block to block.

> **key:** AWQ = per-channel scales $s = s_X^\alpha$ found by a 20-point grid search on block outputs, folded into the preceding norm or linear layer so inference is unchanged, plus a per-group clipping search. No backpropagation and no regression, so it needs little calibration data and generalizes across domains.

**Quiz:** Why can AWQ's per-channel scaling be applied with zero extra work at inference time?
A. Because the scales are stored in the GGUF metadata and applied by the runtime
B. Because the division by s is folded into the previous RMSNorm weight or linear layer, and the multiplication into the quantized weights
C. Because the scales are all equal to 1 after normalization
D. Because activations are quantized to the same grid

*Answer:* B. Because the division by s is folded into the previous RMSNorm weight or linear layer, and the multiplication into the quantized weights. Both halves of the transformation are absorbed offline: the weights are stored already multiplied by s (then quantized), and the operator producing the activations has its output divided by s. The network computes exactly the same function before quantization.

**Quiz:** A team calibrates on chat logs and deploys on legal documents. Based on the AWQ paper's Figure 8, which method's quality should be less affected by this mismatch, and why?
A. GPTQ, because it uses the full Hessian
B. Both are equally affected
C. Neither; calibration data has no effect on either method
D. AWQ, because it fits only a few scaling numbers per layer from average activation magnitudes, which transfer better across domains than GPTQ's layer-output fitting

*Answer:* D. AWQ, because it fits only a few scaling numbers per layer from average activation magnitudes, which transfer better across domains than GPTQ's layer-output fitting. In Figure 8b a domain mismatch cost GPTQ 2.33 to 4.89 perplexity and AWQ only 0.50 to 0.60. GPTQ's repairs fit the calibration inputs closely; AWQ's statistics are coarser and so more portable.

## Lesson 10: Lab: RTN, GPTQ and AWQ on a real 0.5B model

Time to run all three. The model is Qwen2.5-0.5B: 24 transformer blocks, hidden size 896, MLP size 4864, 14 query heads sharing 2 key-value heads. We quantize every linear layer in every block (7 per block, 168 in all) to 4 or 3 bits, asymmetric, groups of 128, and leave the embedding table (shared with the output head) in full precision.

Setup, identical for every method: calibration on 64 random 512-token segments of WikiText-2 *train*; evaluation on the first 40,920 predicted tokens of WikiText-2 *test* in windows of 1,024. Besides perplexity we report the mean **KL divergence** from the full-precision model's next-token distribution (0 means identical predictions) and how often both models put the same token on top. Everything ran on a CPU with 2 threads in float32.

```
def gptq_quant(W, H, bits, blocksize=128, percdamp=0.01):
    W = W.clone(); n = W.shape[1]; maxq = 2 ** bits - 1
    H[range(n), range(n)] += percdamp * torch.mean(torch.diag(H))
    Hinv = torch.linalg.cholesky(
        torch.cholesky_inverse(torch.linalg.cholesky(H)), upper=True)
    Q = torch.zeros_like(W)
    for i1 in range(0, n, blocksize):
        i2 = min(i1 + blocksize, n)
        W1, E1 = W[:, i1:i2].clone(), torch.zeros_like(W[:, i1:i2])
        Hi = Hinv[i1:i2, i1:i2]
        for i in range(i2 - i1):
            if (i1 + i) % 128 == 0:          # new group: grid from repaired weights
                g = W1[:, i:i + 128]
                mx, mn = g.amax(1).clamp(min=0), g.amin(1).clamp(max=0)
                scale = ((mx - mn) / maxq).clamp(min=1e-8)
                zero = torch.round(-mn / scale)
            w = W1[:, i]
            q = scale * (torch.clamp(torch.round(w / scale) + zero, 0, maxq) - zero)
            Q[:, i1 + i] = q
            err = (w - q) / Hi[i, i]
            W1[:, i:] -= err.unsqueeze(1) @ Hi[i, i:].unsqueeze(0)
            E1[:, i] = err
        W[:, i2:] -= E1 @ Hinv[i1:i2, i2:]   # lazy update of later blocks
    return Q
```
*The GPTQ core used in the lab, a condensed form of the reference gptq.py: Cholesky factor, dampening 1%, blocks of 128, group grids taken from repaired weights. The full script also accumulates H per layer with hooks and walks the blocks in order.*

**Animation: Qwen2.5-0.5B, WikiText-2 perplexity (our run)**
1. 4 bits, groups of 128: RTN 17.22, GPTQ 15.41, AWQ 16.00, against 14.37 unquantized.
2. 3 bits: RTN 52.43, GPTQ 21.36, AWQ 26.97. Plain rounding loses most of the model; both calibrated methods keep it usable but clearly degraded.

At 4 bits, RTN raises perplexity by 20%. GPTQ cuts that to 7% and AWQ to 11%. At 3 bits the gap between methods is far larger: RTN 52.43, GPTQ 21.36, AWQ 26.97. At 4 bits, quantization time on 2 CPU threads: GPTQ 2.9 minutes, AWQ 3.7 minutes, RTN under a second.

The KL divergence from the original model's predictions tells the same story in finer detail: 0.197 for RTN, 0.083 for GPTQ and 0.120 for AWQ at 4 bits; 1.331, 0.425 and 0.666 at 3 bits.

**Animation: How often the quantized model's top token matches full precision**
1. Share of the 40,920 positions where the quantized model's most likely next token equals the original's: 4-bit 77.4%, 85.7%, 82.4%; 3-bit 46.2%, 69.1%, 62.4%.

Compare with the papers. On Llama-2-7B at 4 bits the AWQ paper's methods all land within 0.26 perplexity of FP16 (5.47 versus 5.60 to 5.73), a far smaller relative loss than ours. A 0.5B model has less redundancy to absorb rounding error, matching the GPTQ paper's observation that larger models are generally easier to quantize.

In our run GPTQ came out ahead at both bit widths. Two things favour it here: calibration and test text come from the same corpus, which suits GPTQ's close fit (lesson 9), and our AWQ is a simplified re-implementation that searches on 16 sequences. The AWQ paper reports the opposite order on Llama models, so treat one run as one data point.

> **warn:** Simplified honestly: both GPTQ and AWQ here are our own re-implementations from the papers and reference code (AWQ searches on 16 sequences, skips clipping for q and k, and cannot scale o_proj because grouped-query attention makes v_proj narrower); calibration text comes from the same corpus as the test text; and perplexity on 41k tokens of one corpus is a narrow test. Before shipping a quantized model, measure it on your own tasks.

**Quiz:** In the lab, 4-bit RTN gave perplexity 17.22 and 4-bit GPTQ 15.41, with the identical grid and group size. What explains the difference?
A. GPTQ used more bits per weight for its scales
B. GPTQ skipped quantizing the attention layers
C. GPTQ chose different codes on the same grid, using calibration activations to repair each rounding error in the not-yet-quantized weights
D. RTN used symmetric quantization and GPTQ asymmetric

*Answer:* C. GPTQ chose different codes on the same grid, using calibration activations to repair each rounding error in the not-yet-quantized weights. Both runs use the same asymmetric grid with groups of 128 and quantize the same 168 layers, so storage is identical. GPTQ only changes which grid point each weight gets, steering the rounding so the layer outputs on calibration data stay close to the original.

**Quiz:** Why report KL divergence and top-token agreement in addition to perplexity?
A. They compare the quantized model's predictions with the original token by token, so they catch changes that average out in perplexity
B. Perplexity cannot be computed for quantized models
C. They are cheaper to compute than perplexity
D. They measure speed rather than quality

*Answer:* A. They compare the quantized model's predictions with the original token by token, so they catch changes that average out in perplexity. Perplexity only scores the probability of the correct next token, averaged. KL divergence compares the whole next-token distribution with the original's, and top-1 agreement counts how often the greedy choice changes. llama.cpp's perplexity tool reports both for this reason (lesson 14).

## Lesson 11: Making 4-bit fast: dequantize inside the matrix multiply

A 4-bit file saves memory the moment it loads. Saving *time* is a kernel problem. The naive way, expanding the whole weight matrix back to FP16 in memory and calling a normal matrix multiply, reads the 4-bit weights, writes 16-bit ones, and reads them again: more traffic than plain FP16. Fast weight-only kernels never materialize the FP16 matrix. Each thread block loads packed codes and their scales from memory, expands them in registers, and feeds them straight to the multiply units.

The expansion itself has to be cheap, because it runs for every weight on every call. Converting an integer to a float with a normal instruction is slow; the Marlin paper (Frantar, Castro, Chen, Hoefler and Alistarh, 2024) uses a variant of a bit trick from earlier work. The simplest version: the FP16 number 1024.0 has bit pattern `0x6400`, and its last 10 mantissa bits count in steps of exactly 1. OR a 4-bit code $q$ into the low bits and the result *is* the float $1024 + q$. One subtraction finishes the job, and subtracting 1032 instead of 1024 also applies the signed offset of 8.

**Animation: Turning a 4-bit code into FP16 with one OR and one subtract**
1. Four codes ORed into the bit pattern of 1024.0. No conversion instruction yet, just bit operations (Marlin fuses mask and OR into one lop3 instruction, which computes any logic function of three inputs).
2. Read as FP16, the patterns are 1024, 1027, 1032 and 1039: the code sits in the mantissa, which has unit steps in this range.
3. Subtract 1032: -8, -5, 0, 7, the signed codes. Two codes in one 32-bit register can be converted together, since GPUs do paired 16-bit arithmetic.

Because weights are static, a kernel can also demand any layout it likes, prepared once offline. Marlin reshuffles each tile so that the 16-byte vector one thread loads contains exactly the 8 weights it needs for each of four 16 x 16 tensor-core blocks (32 four-bit codes), and stores codes inside each 32-bit word in an interleaved order so two of them come out of each conversion step already in place. This is why a GPTQ checkpoint is often repacked at load time into a kernel-specific layout.

How long does the speedup last as the batch grows? Use the roofline from *GPU and inference basics*. Per weight and per token, a matrix multiply does 2 FLOPs. Marlin's example GPU, an NVIDIA A10, can do about 200 FLOPs per byte loaded, so in the time it loads one 4-bit weight (half a byte) it can do 100 FLOPs, enough for 50 tokens. Below about 50 tokens per batch the 4-bit kernel is memory-bound and should be close to 4x faster than FP16; above that, compute takes over and the advantage shrinks until both kernels are compute-bound.

**Animation: Ideal W4A16 speedup over FP16 versus batch size**
1. Ideal model with 200 FLOPs per byte (A10): flat 4x up to 50 tokens, then falling as 200 / batch, reaching 1x at 200 tokens.
2. A GPU with a higher FLOPs-per-byte ratio keeps the full 4x to larger batches. Real kernels fall short of this ideal; Marlin reports close to 4x up to batch 16 to 32 and decreasing gains up to 64 to 128.

Measured numbers follow this shape. GPTQ's own simple kernel ran 3-bit OPT-175B at batch 1 on one A100 at 71 ms per token versus 230 ms for FP16 on five A100s (3.24x), and on two A6000s at 130 ms versus 589 ms on eight (4.53x). Marlin, integrated into vLLM, reports end-to-end generation up to 2.8x faster than vLLM's 16-bit kernel at batch 16. vLLM's documentation describes Marlin kernels serving weight-only checkpoints such as GPTQ and AWQ, always with 16-bit activations.

**Predict:** A server runs a 4-bit model with continuous batching at 256 concurrent decode requests on a GPU like the A10. Using the ideal plot, what speedup should the team expect from 4-bit weights over FP16 during decode, and what do they still gain?

*Answer:* Close to none in raw step time: at 256 tokens per step both kernels are compute-bound in this model, so the ideal speedup is 1x. Attention also reads every request's KV cache, which stays memory-bound and is not helped by quantizing weights. They still gain memory: the 4-bit weights leave far more room for the KV cache, which is often what made 256 concurrent requests possible in the first place. For a faster step at large batch you need lower-precision *math*, such as W8A8 or FP8 (lesson 15).

> **key:** A weight-only kernel is only fast if the codes are expanded in registers, with cheap bit tricks and a layout prepared offline, and only while the batch is small enough to be memory-bound. Past the point where compute dominates, 4-bit weights save memory but not time.

**Quiz:** Why do fast W4A16 kernels avoid dequantizing the whole weight matrix to FP16 before the multiply?
A. FP16 cannot represent the dequantized values exactly
B. Tensor cores cannot multiply FP16 values
C. It would change the model's outputs
D. Writing and re-reading an FP16 copy costs more memory traffic than the FP16 baseline, wiping out the saving

*Answer:* D. Writing and re-reading an FP16 copy costs more memory traffic than the FP16 baseline, wiping out the saving. The whole point is reading fewer bytes. A full FP16 copy means reading 4-bit, writing 16-bit and reading 16-bit again. Expanding in registers keeps memory traffic at the 4-bit level.

**Quiz:** With 2 FLOPs per weight per token and a GPU that does 200 FLOPs per byte, up to roughly what batch size is a 4-bit weight-only matmul memory-bound?
A. About 4
B. About 50
C. About 200
D. About 800

*Answer:* B. About 50. Loading one 4-bit weight takes 0.5 bytes, time for 0.5 x 200 = 100 FLOPs, which covers 100 / 2 = 50 tokens. Marlin's paper gives the same estimate, b_opt of about 50, for the A10.

## Lesson 12: GGUF: one file with metadata, a tensor index and aligned data

So far the checkpoints were Hugging Face folders: weights in safetensors files, plus a config that says which quantization method produced them. llama.cpp, the C/C++ inference engine built on the ggml tensor library, uses a single self-describing file instead: **GGUF**. Its specification lists the goals: single-file deployment, extensible metadata, loading by `mmap` (mapping the file straight into memory without copying), and full information, so nothing outside the file is needed to run the model.

A GGUF file has four parts, all little-endian by default:

1. **Header**: the magic bytes `GGUF`, a version (3 in the current spec), the number of tensors and the number of metadata key-value pairs.
2. **Metadata**: typed key-value pairs such as `general.architecture = "llama"`, hyperparameters, the tokenizer's vocabulary, and `general.quantization_version`. Keys are dotted lower-case names; values have one of 13 types, including strings and arrays.
3. **Tensor infos**: for each tensor its name (at most 64 bytes), number of dimensions, the dimensions, its `ggml_type` (for example 8 for `Q8_0`, 12 for `Q4_K`), and its offset inside the data section.
4. **Padding, then tensor data**, with every tensor starting at a multiple of `general.alignment` (32 if the key is absent).

**Animation: Layout of a GGUF file**
1. Everything a loader needs to build the model comes first: header, then metadata including the tokenizer.
2. The tensor index gives each tensor's type and an offset relative to the start of the data section, not the file.
3. Padding brings the data section to an aligned position, and each tensor is aligned too, so the file can be memory-mapped and each tensor used in place.

The type code is the important link to the next lesson: GGUF itself has no notion of GPTQ or AWQ, only of tensor types. Each type is a fixed **block format**, so a reader that knows the type knows the byte size of every tensor and how to decode it. Different tensors in one file can have different types, which is how mixtures like `Q4_K_M` work.

Writing a valid GGUF by hand takes about 20 lines. The script below writes one tensor of two rows, each row one `Q8_0` block (an FP16 scale followed by 32 signed 8-bit codes), and reports where everything lands.

```
import struct, numpy as np
ALIGN = 32
def gstr(s): b = s.encode(); return struct.pack("<Q", len(b)) + b

# one tensor: 2 rows x 32 values as Q8_0 (type 8): fp16 scale + 32 int8 per block
w = np.random.default_rng(0).normal(0, 0.02, (2, 32)).astype(np.float32)
data = b""
for row in w:
    d = np.abs(row).max() / 127
    data += np.float16(d).tobytes() + np.round(row / d).astype(np.int8).tobytes()

kv  = gstr("general.architecture") + struct.pack("<I", 8) + gstr("llama")
kv += gstr("general.alignment") + struct.pack("<II", 4, ALIGN)
header = b"GGUF" + struct.pack("<IQQ", 3, 1, 2) + kv   # version, tensors, kv pairs
info = (gstr("blk.0.ffn_down.weight") + struct.pack("<I", 2)
        + struct.pack("<QQ", 32, 2)                   # ne[0] = row length first
        + struct.pack("<IQ", 8, 0))                   # type Q8_0, offset 0
pos = len(header) + len(info)
pad = (ALIGN - pos % ALIGN) % ALIGN
blob = header + info + b"\x00" * pad + data
print("header", len(header), "tensor info", len(info), "padding", pad,
      "data starts at", pos + pad, "file bytes", len(blob))
```
*Following the struct definitions in the GGUF spec. Dimensions are listed fastest-varying first, so a 2-row, 32-column matrix is written as (32, 2).*

Output from the run, plus a reader that walks the same bytes back:

```
header 102 tensor info 61 padding 29 data starts at 192 file bytes 260
magic b'GGUF' version 3 tensors 1 kv pairs 2
 kv general.architecture type 8 = llama
 kv general.alignment type 4 = 32
 tensor blk.0.ffn_down.weight dims (32, 2) type 8 offset 0 absolute 192
 first block scale 0.000366 first 4 codes [7, -7, 35, 6]
 dequant 0.00256 -0.00256 0.01282 0.00220 orig 0.00251 -0.00264 0.01281 0.00210
```

The header and tensor info end at byte 163, so 29 zero bytes pad the data to byte 192, a multiple of 32. Each row costs 34 bytes for 32 weights: 8.5 bits per weight.

Two more details from the spec matter in practice. Tensor names follow a convention, such as `token_embd`, `output`, and `blk.N.attn_q`, `blk.N.attn_v`, `blk.N.ffn_down`, which is what lets the quantizer apply per-tensor rules by name. And file names follow `<BaseName>-<SizeLabel>-<FineTune>-<Version>-<Encoding>`, so a file like `Hermes-2-Pro-Llama-3-8B-F16.gguf` tells you the encoding before you open it.

> **key:** GGUF = header + typed metadata (including the tokenizer) + a tensor index with per-tensor types and offsets + aligned data. The quantization lives in the per-tensor block types, not in the container.

**Quiz:** A GGUF reader finds a tensor info with type 12 (Q4_K), dimensions (4096, 4096) and offset 1,048,576. Where does the tensor's data start?
A. At byte 1,048,576 of the file
B. At byte 1,048,576 after the start of the tensor data section, which begins at the aligned position after the tensor infos
C. At byte 1,048,576 times 32
D. Immediately after its tensor info entry

*Answer:* B. At byte 1,048,576 after the start of the tensor data section, which begins at the aligned position after the tensor infos. The spec says offsets are relative to the start of tensor_data, to make writing easier. The data section starts after the header and tensor infos, padded up to the alignment.

**Quiz:** Why is GGUF's alignment and offset scheme useful for loading?
A. It compresses the file
B. It encrypts the weights
C. It lets the loader mmap the file and use each tensor in place, since every tensor starts at an aligned position
D. It allows tensors to be stored in any order without an index

*Answer:* C. It lets the loader mmap the file and use each tensor in place, since every tensor starts at an aligned position. Aligned, fixed-position tensors can be mapped into memory and read directly by compute kernels without parsing or copying, which is one of GGUF's stated design goals.

## Lesson 13: llama.cpp block formats: legacy quants and k-quant super-blocks

Every llama.cpp quant type is a C struct describing one block, defined in `ggml-common.h`, with a static assert on its exact size. The k-quants pull request (#1684, by Iwan Kawrakow) named the two basic patterns:

- **type-0**: $w = d \cdot q$, one scale per block, like the symmetric grid of lesson 2. `Q4_0`, `Q5_0`, `Q8_0`.
- **type-1**: $w = d \cdot q + m$, a scale and a minimum per block, like the asymmetric grid (a min plays the role of the zero point). `Q4_1`, `Q5_1`.

The **legacy** types use blocks of 32: `Q8_0` is an FP16 scale plus 32 int8 codes (34 bytes), `Q4_0` an FP16 scale plus 16 bytes of nibbles (18 bytes), `Q4_1` adds an FP16 min (20 bytes). The **k-quants** use **super-blocks** of 256 weights with a second level of quantization: the scales of the small blocks inside are themselves stored as 4, 6 or 8-bit integers, multiplied by one FP16 super-block scale.

**Animation: One Q4_K super-block: 256 weights in 144 bytes**
1. 256 weights split into 8 sub-blocks of 32. Each sub-block has its own scale and min, as in Q4_1.
2. Those 8 scales and 8 mins are stored as 6-bit integers, packed into 12 bytes (16 values x 6 bits = 96 bits).
3. Two FP16 numbers turn them back into reals: sub-block scale = d x sc_j and min = dmin x m_j. A weight is d x sc_j x q minus dmin x m_j.
4. Total 2 + 2 + 12 + 128 = 144 bytes for 256 weights: 144 x 8 / 256 = 4.5 bits per weight, the same as Q4_0, but with a min per 32 weights.

$$
w_i = d \cdot sc_j \cdot q_i \;-\; d_{min} \cdot m_j, \qquad q_i \in \{0,\dots,15\},\quad sc_j, m_j \in \{0,\dots,63\}
$$
*Q4_K dequantization for weight i in sub-block j, as in dequantize_row_q4_K.*

How are the scales chosen? Not by a plain min-max. For each sub-block of 32, `quantize_row_q4_K_ref` calls `make_qkx2_quants`, which weights each element by $\bar{x} + |x_i|$ (the block's RMS plus the element's magnitude, so large weights count more), then tries 21 slightly different scales and for each solves a small weighted least-squares problem for the best scale and min. Only then are the 8 scales and 8 mins quantized to 6 bits against their maxima.

**Animation: Bits per weight, computed from the block structs**
1. Bytes per block x 8 / weights per block: Q4_0 18 bytes per 32 = 4.5; Q4_K 144 per 256 = 4.5; Q8_0 34 per 32 = 8.5.
2. The other k-quants: Q2_K 84 bytes per 256 = 2.625, Q3_K 110 = 3.4375, Q5_K 176 = 5.5, Q6_K 210 = 6.5625.
3. i-quants go lower per bit: IQ2_XXS is 66 bytes per 256 = 2.0625 bits, IQ4_XS 136 bytes = 4.25.

Does the extra structure pay off at the same 4.5 bits? We ported the reference `Q4_0` and `Q4_K` quantizers (no importance matrix) to NumPy and ran them on one real layer, the MLP down projection of block 12 of Qwen2.5-0.5B ($896 \times 4864$). At the same 4.5 bits per weight, Q4_0 leaves a relative weight error of 9.2% and Q4_K 7.5%, and the output error on random inputs falls by the same proportion. In the first super-block the eight 6-bit scales come out as 63, 43, 55, 35, 46, 43, 36, 37: each 32-weight sub-block gets its own step, chosen by the weighted search.

The **i-quants** go further. `IQ4_NL` keeps 32-weight blocks with an FP16 scale but maps the 16 codes to a fixed non-uniform table, from -127 to 113 in steps that are finer near zero, where most weights sit (the same motivation as NF4, the 4-bit NormalFloat type whose levels follow a normal distribution, taught in *LoRA, QLoRA and parameter-efficient fine-tuning*). The 2-bit i-quants borrow from QuIP#: they encode groups of 8 weights jointly as points of the $E_8$ lattice (a regular grid of points in 8 dimensions, the densest way to pack spheres there, so a codebook of its points covers the space evenly) and force an even number of negative signs per group so 7 bits record 8 signs, flipping the sign of the least important weight when needed. The 3-bit i-quants use the same sign trick with a grid built on the $D_4$ lattice. With one FP16 scale per 256 weights on top, `IQ2_XXS` comes to 2.0625 bits per weight.

**Predict:** A model's hidden size is 896, so many weight rows are 896 values long. Q4_K needs rows that are a multiple of 256. What should llama-quantize do with those tensors when asked for Q4_K_M?

*Answer:* 896 = 3.5 x 256, so Q4_K cannot be used. The current llama-quant.cpp falls back to a 32-block type: Q4_K becomes Q5_0, Q6_K becomes Q8_0, and Q2_K or Q3_K become Q4_0, logging a warning for each tensor. A Qwen2.5-0.5B 'Q4_K_M' file is therefore mostly Q5_0 for its 896-wide rows; only rows of length 4864 (the down projection, 19 x 256) can be true k-quants. Always check the per-tensor types, not just the file name.

> **key:** llama.cpp types are fixed blocks: type-0 (scale) or type-1 (scale and min), blocks of 32 (legacy) or super-blocks of 256 with quantized sub-block scales (k-quants), or lattice and lookup-table codes (i-quants). Bits per weight follow directly from the struct size.

**Quiz:** Q4_0 and Q4_K both use 4.5 bits per weight. What does Q4_K get for the same budget?
A. A per-32 scale and a per-32 min, both stored as 6-bit integers under FP16 super-block factors, chosen by a weighted least-squares search
B. Nothing; they are the same format with different names
C. 8-bit codes instead of 4-bit codes
D. A per-weight sign bit

*Answer:* A. A per-32 scale and a per-32 min, both stored as 6-bit integers under FP16 super-block factors, chosen by a weighted least-squares search. Q4_0 spends its 0.5 extra bits on one FP16 scale per 32 weights. Q4_K spends the same on 6-bit scales and mins per 32 plus two FP16 numbers per 256, so it gets an asymmetric grid per sub-block for the same size.

**Quiz:** How many bits per weight is Q6_K, given its struct: 128 bytes of low 4 bits, 64 bytes of high 2 bits, 16 int8 scales and one FP16 super-block scale, for 256 weights?
A. 6.0
B. 6.25
C. 6.5625
D. 7.0

*Answer:* C. 6.5625. 128 + 64 + 16 + 2 = 210 bytes; 210 x 8 / 256 = 6.5625 bits per weight. The 6 bits of each code plus 16 one-byte scales and one 2-byte scale per 256.

## Lesson 14: Q4_K_M mixtures, the importance matrix and measuring quality

A name like `Q4_K_M` is not one type but a recipe. The k-quants pull request introduced the idea that some tensors deserve more bits than others, and `llama-quant.cpp` encodes it per tensor name. For `Q4_K_M`, the base type is Q4_K, the output projection gets Q6_K, and half of the `attn_v` and `ffn_down` tensors get Q6_K. Which half is decided by a small function, `use_more_bits`:

```
def use_more_bits(i_layer, n_layers):     # from llama-quant.cpp
    return (i_layer < n_layers // 8
            or i_layer >= 7 * n_layers // 8
            or (i_layer - n_layers // 8) % 3 == 2)

print([i for i in range(32) if use_more_bits(i, 32)])
# [0, 1, 2, 3, 6, 9, 12, 15, 18, 21, 24, 27, 28, 29, 30, 31]
```
*The first and last eighth of the layers, plus every third layer in between. For 32 layers that is 16 layers, exactly half.*

**Animation: Which ffn_down layers get Q6_K in Q4_K_M (32-layer model)**
1. The first 4 and last 4 layers always get Q6_K: errors there are hardest for the rest of the network to absorb.
2. In between, every third layer (6, 9, 12, ..., 27) also gets Q6_K. The same rule picks the attn_v tensors.

Mixtures choose bits per tensor. The **importance matrix** (imatrix) improves the rounding inside each tensor. Kawrakow's pull request #4861 derives it from the same objective as lesson 4. For one weight row $w$ and activation vector $a$, the output error is $(\sum_j (q_j - w_j) a_j)^2$. The pull request approximates by dropping the cross terms $\langle a_i a_j \rangle$, arguing that averaged over calibration data they are smaller than the diagonal $\langle a_i^2 \rangle$. That is cheap, but it gives up the correlation effect GPTQ uses (lesson 4). Keep only the diagonal and you get one number per input channel: its mean squared activation.

$$
F \approx \sum_j \langle a_j^2 \rangle \,(q_j - w_j)^2
$$
*The imatrix is the vector of mean squared activations per input channel: the diagonal of H / 2 from lesson 4, divided by the number of tokens. It becomes the weights of a weighted least-squares fit when choosing scales and codes.*

`llama-imatrix -m model-f16.gguf -f calibration.txt` runs text through the model and saves these per-channel averages; `llama-quantize --imatrix imatrix.gguf ...` passes them into the quantizers, where for Q4_K they replace the default per-element weights with $\langle a_j^2\rangle \cdot \sqrt{\sigma^2 + x_j^2}$. It is the diagonal-only cousin of GPTQ's full $H$ and close in spirit to AWQ's activation statistics. By default it is not applied to the output tensor, which the README says usually works better.

How do you know a quant is good? The llama.cpp perplexity tool can save the FP16 model's full output distributions and compare a quantized model against them. Besides perplexity it reports the **KL divergence** (how far the whole next-token distribution moved; 0 means identical), the change in the probability of the correct token, and **same top p**: how often both models rank the same token first. Its README warns that perplexity numbers are not comparable across projects or tokenizers; compare quants of the same model in the same tool.

**Animation: Llama 3 8B in llama.cpp: KL divergence from FP16 (perplexity README)**
1. Mean KL divergence on WikiText-2: 0.0014 for q8_0, 0.0055 for q6_K, 0.0108 for q5_K_M, 0.0313 for q4_K_M.
2. q4_0 at a similar size (4.34 GiB versus 4.58) has more than twice q4_K_M's divergence: 0.0719. q3_K_M 0.1019, q2_K 0.4451.
3. An imatrix from WikiText tokens lowers q4_K_M to 0.0282 at the same size. The README also measured q2_K imatrices from 1k to 10m tokens and saw no consistent gain from more tokens.

The same table in plainer terms: for Llama 3 8B, q4_K_M picks the same top token as FP16 91.9% of the time and q2_K 71.1%; q8_0 97.7%. Perplexity rises from 6.23 (FP16) to 6.41 (q4_K_M) and 9.75 (q2_K). Notice, too, that the README's imatrices were built from WikiText tokens and evaluated on WikiText, so the in-domain gain is a best case.

> **warn:** Misconception: the file name tells you the quality. Q4_K_M is a per-tensor recipe whose result depends on the model's shapes (fallbacks), the imatrix and its calibration text. Measure KL divergence or task accuracy against the original model, in the same tool, before trusting a quant.

**Quiz:** How does llama.cpp's importance matrix relate to GPTQ's Hessian?
A. It is the full matrix 2 X X^T, stored per layer
B. It is a matrix of weight gradients from fine-tuning
C. It is unrelated; it measures token frequencies
D. It keeps only the diagonal, the mean squared activation of each input channel, and uses it to weight the rounding error

*Answer:* D. It keeps only the diagonal, the mean squared activation of each input channel, and uses it to weight the rounding error. PR #4861 starts from the output error of a row, drops the cross terms <a_i a_j> as small, and keeps <a_i^2>: exactly the diagonal of X X^T divided by the number of tokens. GPTQ uses the full matrix, including correlations.

**Quiz:** A Q4_K_M quant of a 32-layer model: which ffn_down layers get Q6_K?
A. Only layers 0 and 31
B. Every even layer
C. Layers 0 to 3 and 28 to 31, plus every third layer from 6 to 27
D. None; Q4_K_M uses Q4_K everywhere

*Answer:* C. Layers 0 to 3 and 28 to 31, plus every third layer from 6 to 27. use_more_bits returns true for the first eighth (0 to 3), the last eighth (28 to 31) and layers where (i - 4) mod 3 = 2, which are 6, 9, ..., 27. That is 16 of 32 layers.

## Lesson 15: Choosing a method, and what comes after: W8A8, rotations, FP4

You now know three families: GPTQ (second-order error repair), AWQ (activation-aware scaling) and llama.cpp's block formats with mixtures and an importance matrix. They overlap more than their names suggest: all three look at calibration activations, and all three store group-wise low-bit codes. The practical choice is usually driven by where the model runs.

**Animation: A rough decision guide**
1. First question: the runtime. GPU servers load Hugging Face checkpoints; llama.cpp and the tools built on it load GGUF.
2. GPU serving at small to moderate batch: a 4-bit GPTQ or AWQ checkpoint, run with Marlin-type kernels, cuts memory and decode time.
3. When large batches make the step compute-bound (lesson 11), weight-only stops helping speed; quantizing activations too lets the math itself run in 8 bits.
4. Local inference: pick a GGUF type that fits your memory (Q4_K_M is a common middle ground), preferably made with an importance matrix.

**W8A8 and SmoothQuant.** Quantizing activations runs into the outlier channels of lesson 3, now in the very values being rounded. SmoothQuant (Xiao et al., 2023) uses the same scaling algebra as AWQ, in the other direction: divide activation channel $j$ by $s_j$ and multiply the weight column by $s_j$, with $s_j = \max|X_j|^{\alpha} / \max|W_j|^{1-\alpha}$ and $\alpha = 0.5$ as a balanced default, so both sides become easy to quantize to 8 bits. It reports up to 1.56x speedup and 2x memory reduction over FP16. The FP8 and FP4 number formats and their scaling recipes are taught in *FP8 and FP4 training*.

$$
s_j = \frac{\max |X_j|^{\alpha}}{\max |W_j|^{1-\alpha}}, \qquad Y = \big(X \mathrm{diag}(s)^{-1}\big)\big(\mathrm{diag}(s) W\big)
$$
*SmoothQuant migrates quantization difficulty from activations to weights. alpha is the migration strength.*

**Rotations.** A different way to kill outliers is to rotate them away. If $R$ is an orthogonal matrix ($R R^\top = I$), then $W x = (W R)(R^\top x)$ exactly, and a rotation such as a scaled **Hadamard matrix** (entries $\pm 1/\sqrt{n}$) spreads one large coordinate evenly over all coordinates. QuIP# calls this **incoherence processing** and pairs it with lattice codebooks; QuaRot applies Hadamard rotations throughout the network so that weights, activations and the KV cache can all be 4-bit, reporting at most 0.47 WikiText-2 perplexity loss on Llama 2 70B.

**Animation: An 8-value activation vector before and after a Hadamard rotation**
1. Magnitudes of x = (0.1, -0.2, 0.15, 6.0, -0.05, 0.1, 0.2, -0.1). One outlier: largest value over RMS is 2.82. Symmetric 4-bit rounding with step 6/7 turns every small value into 0 (error norm 0.367).
2. After multiplying by the 8 x 8 Hadamard matrix over the square root of 8, all magnitudes are between 1.91 and 2.33 (max over RMS 1.10). Quantize, rotate back: error norm 0.260. Dot products with rotated weights are unchanged.

**Other neighbours, owned elsewhere.** Training with ternary weights from scratch instead of quantizing afterwards: *1.58-bit LLMs: ternary weights, BitLinear and bitnet.cpp*. Fine-tuning adapters on top of a 4-bit NF4 base: *LoRA, QLoRA and parameter-efficient fine-tuning*. Quantizing the KV cache: *KV cache compression and quantization*. Quantization-aware training and integer-only inference on small devices: *Edge AI: quantization, pruning and small models for devices*. Two more things are current practice. Weights can also be stored as 4-bit floats with a shared scale per small block (MXFP4, NVFP4): OpenAI's [gpt-oss](https://huggingface.co/openai/gpt-oss-20b) models ship their MoE weights in MXFP4, and GPTQ works on these grids too, since it only needs a quant() function. To produce checkpoints for vLLM, its docs point to [LLM Compressor](https://github.com/vllm-project/llm-compressor), which implements GPTQ and AWQ; Transformers runs GPTQ through GPTQModel and no longer supports AutoGPTQ.

Some failure modes worth remembering:

- **Requantizing** an already quantized model compounds errors; the llama-quantize README warns that `--allow-requantize` can severely reduce quality. Start from 16-bit weights.
- **Calibration mismatch**: chat or code models calibrated on encyclopedia text can lose more on their real workload (lesson 9).
- **Small models suffer more**: the GPTQ paper found larger models generally easier to quantize, and our 0.5B lab model lost far more at 3 bits than 175B models did.
- **Comparing numbers across tools**: perplexity depends on tokenizer, context length and implementation; compare quants of one model in one harness.

> **key:** Weight-only 4-bit with group scales and a data-aware method (GPTQ, AWQ or an imatrix k-quant) is the default for memory-bound inference. When batches get large, the bottleneck moves to compute and the next step is quantizing activations, with smoothing or rotations to tame outliers.

**Quiz:** A service runs a 70B model on GPUs at high batch sizes, and profiling shows the decode step is compute-bound. Which change is most likely to make steps faster?
A. Use a W8A8 or FP8 scheme so the matrix multiplies themselves run at lower precision
B. Re-quantize the weights from 4 bits to 3 bits
C. Switch from GPTQ to AWQ
D. Add an importance matrix

*Answer:* A. Use a W8A8 or FP8 scheme so the matrix multiplies themselves run at lower precision. Weight-only methods reduce bytes, which no longer limit a compute-bound step. Lower-precision arithmetic (8-bit integer or FP8 tensor cores) raises the compute roof, which requires quantizing activations too.

**Quiz:** Why does multiplying activations by an orthogonal matrix R before quantization not change the layer's exact output?
A. Because R is the identity
B. Because W x = (W R)(R^T x) when R R^T = I, so the rotation can be folded into the weights
C. Because quantization error is always zero after rotation
D. Because Hadamard matrices only contain zeros and ones

*Answer:* B. Because W x = (W R)(R^T x) when R R^T = I, so the rotation can be folded into the weights. Orthogonality means R R^T = I, so inserting R R^T between W and x changes nothing in exact arithmetic. The rotated activations simply have no single huge coordinate, which makes rounding them much less damaging.

## Sources

- [Frantar et al., GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers (ICLR 2023)](https://arxiv.org/abs/2210.17323)
- [Lin et al., AWQ: Activation-aware Weight Quantization for On-Device LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978)
- [Dettmers et al., LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339)
- [Frantar, Singh and Alistarh, Optimal Brain Compression (OBQ)](https://arxiv.org/abs/2208.11580)
- [Xiao et al., SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models](https://arxiv.org/abs/2211.10438)
- [Frantar et al., MARLIN: Mixed-Precision Auto-Regressive Parallel Inference on Large Language Models](https://arxiv.org/abs/2408.11743)
- [Ashkboos et al., QuaRot: Outlier-Free 4-Bit Inference in Rotated LLMs](https://arxiv.org/abs/2404.00456)
- [Tseng et al., QuIP#: Even Better LLM Quantization with Hadamard Incoherence and Lattice Codebooks](https://arxiv.org/abs/2402.04396)
- [IST-DASLab/gptq reference implementation (gptq.py, quant.py, README)](https://github.com/IST-DASLab/gptq)
- [mit-han-lab/llm-awq reference implementation (auto_scale.py, auto_clip.py)](https://github.com/mit-han-lab/llm-awq)
- [GGUF specification (ggml docs/gguf.md)](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
- [llama.cpp ggml-common.h: block structs for every quant type](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-common.h)
- [llama.cpp ggml-quants.c: reference quantize and dequantize routines](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-quants.c)
- [llama.cpp llama-quant.cpp: per-tensor type selection and fallbacks](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-quant.cpp)
- [llama.cpp llama-quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
- [llama.cpp llama-imatrix README](https://github.com/ggml-org/llama.cpp/blob/master/tools/imatrix/README.md)
- [llama.cpp perplexity README (KL divergence, Llama 3 8B scoreboard)](https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md)
- [llama.cpp PR 1684: k-quants](https://github.com/ggml-org/llama.cpp/pull/1684)
- [llama.cpp PR 4861: importance matrix calculation](https://github.com/ggml-org/llama.cpp/pull/4861)
- [llama.cpp PR 4773: 2-bit i-quants](https://github.com/ggml-org/llama.cpp/pull/4773)
- [Hugging Face Transformers docs: GPTQ](https://huggingface.co/docs/transformers/main/en/quantization/gptq)
- [vLLM docs: quantization](https://docs.vllm.ai/en/latest/features/quantization/)
- [Qwen2.5-0.5B model card (lab model)](https://huggingface.co/Qwen/Qwen2.5-0.5B)
