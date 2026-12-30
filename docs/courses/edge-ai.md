# Edge AI: quantization, pruning and small models for devices

Fit a model into a phone or microcontroller: device budgets, int8 quantization and its repairs, efficient blocks, pruning that speeds things up, runtimes and delegates, 4-bit LLMs, and two CPU labs.

Applied AI · Core · 11 lessons · about 145 minutes · https://devdump.katkode.com/courses/edge-ai

Why it matters: Edge models are shrunk with distillation and quantization.

Prerequisites: [Knowledge distillation: teaching a small model with a big one](https://devdump.katkode.com/courses/knowledge-distillation.md)

## What you will learn

- Compute a model's flash size, peak activation memory and latency on a microcontroller from its shape
- Compute the scale and zero point that quantize a tensor to int8 and bound the rounding error
- Explain how an int8 layer runs with int32 accumulation and a fixed-point requantization multiplier
- Choose between per-tensor and per-channel scales, static and dynamic calibration, and PTQ and QAT
- Diagnose a PTQ accuracy drop layer by layer and repair it with equalization, bias correction or AdaRound
- Compute the MAC savings of separable convs and channel pruning, and say when pruning saves space or time
- Explain how delegates, partitions and QDQ graphs change latency, and time a model with warm-up and percentiles
- Compute bits per weight of group-wise int4 and the decode-speed ceiling it buys, and pick an LLM format for a device and runtime

## Lesson 1: The three budgets a model must fit on a small device

**Edge AI** means running a model's inference on the device that collects the data: a phone, a Raspberry Pi, or a microcontroller inside a sensor. A microcontroller (MCU) is a single cheap chip that holds a small processor together with its own memory and input and output pins. Doing it locally removes the network round trip, works offline, saves bandwidth and cloud cost, and keeps raw data on the device. The catch is that the model was usually trained on a server with gigabytes of memory and a power budget of hundreds of watts.

How small is small? The TensorFlow Lite Micro (TFLM) paper (David et al., 2020) describes the range: a big embedded system has a few megabytes of flash ROM and at most a megabyte of SRAM, while a small one has a few hundred kilobytes or fewer, split between ROM and RAM. Flash ROM is the chip's non-volatile storage: it keeps its contents with the power off and is only read while the program runs. Static random-access memory (SRAM) is the small, fast working memory on the chip, and its contents vanish when power is removed. Such chips cost less than a few US dollars and may run on a few milliwatts, where phone and desktop CPUs draw watts.

**Animation: Where a model lives on a microcontroller**
1. Three resources matter. Flash holds the model file and the program, SRAM holds the working tensors, and the CPU does the multiply-adds.
2. Storage budget: every weight sits in flash for the device's whole life, so model size in bytes must fit beside the code.
3. Working-memory budget: activations are written and read back during one inference. They need fast RAM, which is the scarcest resource.
4. Latency and energy budget: the number of multiply-adds and the bytes moved per inference set how long it takes and how much battery it costs.

**Storage** is the easy one to compute: parameters times bytes per parameter. A 32-bit float (fp32) takes 4 bytes, a 16-bit float (fp16) takes 2, and an 8-bit integer (int8) takes 1. Take a hypothetical model with 250,000 parameters (all sizes here use 1 KB = 1024 bytes). Several numbers in this course come from the docs of on-device runtimes: **LiteRT** is Google's (formerly TensorFlow Lite), **ONNX Runtime** is Microsoft's engine for models saved in the ONNX (Open Neural Network Exchange) format, and **ExecuTorch** is PyTorch's.

**Animation: Size of a 250,000-parameter model**
1. fp32: 250,000 x 4 bytes = 976.6 KB. On a chip with 1 MB of flash this leaves almost nothing for the program.
2. fp16 halves it to 488.3 KB. LiteRT documents float16 quantization as up to 50% smaller.
3. int8 stores one byte per weight: 244.1 KB, a 4x cut. This is the 'up to 75%' smaller in the LiteRT docs.
4. Prune 80% of weights (set the smallest to zero, lesson 7), then store each survivor as an int8 value plus an 8-bit gap counting the zeros before it: 50,000 x 2 bytes = 97.7 KB, 10x below fp32. Simplified: ignores the small per-layer metadata.

**Working memory** is subtler. Activations do not all live at once: a tensor is needed only from the operator that writes it until the last operator that reads it. The paper behind MobileNetV2, a family of small image-classification networks built for phones (Sandler et al., 2018), writes the memory needed by a chain-structured network as the largest combined input plus output size over all operators:

$$
M(G) = \max_{op \in G} \Big( \sum_{A \in op_{inp}} |A| + \sum_{B \in op_{out}} |B| + |op| \Big)
$$
*In words: for each operator, add the sizes of every tensor it reads, every tensor it writes and its own scratch memory |op|; the network needs the largest of those sums. Weights are excluded: they stay in flash.*

**Animation: Peak activation memory of a toy int8 network (KB)**
1. A 96x96x1 int8 image goes through a conv (stride 2, 8 channels), depthwise and pointwise layers (two cheap convolution types from lesson 6), pooling and a 2-class output. Each cell is that operator's input plus output in KB.
2. The pointwise layer that turns a 48x48x8 tensor into 48x48x16 needs 18 + 36 = 54 KB at once. That is the peak.
3. Keeping every activation alive would need 108 KB. Reusing buffers whose lifetimes do not overlap needs only 54 KB, which is what TFLM's memory planner does inside one fixed arena: a single SRAM buffer reserved at startup.

**Latency** on a microcontroller is roughly cycles divided by clock rate. The TFLM paper ran the Visual Wake Words person detector on an Arm Cortex-M4 (a common microcontroller processor core) at 96 MHz. Visual Wake Words is a benchmark from Chowdhery et al. (2019), built from photos in COCO (Common Objects in Context, a public Microsoft dataset of everyday scenes with labelled objects) relabelled person or not-person; it is named after audio wake words, because the device should wake up when a person appears. A **kernel** is the code that runs one operator: TFLM's plain portable reference kernels took 18,990.8K cycles (divided by 96 million cycles per second, 197.8 ms), and Arm's CMSIS-NN kernels, hand-optimized for Cortex-M processors, took 4,857.7K cycles (50.6 ms). CMSIS is Arm's Common Microcontroller Software Interface Standard.

**Energy** is dominated by moving data: Han et al. (2016) cite, for 45 nm CMOS (a 45-nanometer chip manufacturing process), 0.9 pJ for a 32-bit float add, 5 pJ for a 32-bit SRAM read and 640 pJ for a 32-bit DRAM read. A picojoule (pJ) is a trillionth of a joule, and dynamic random-access memory (DRAM) is the large main memory off the processor chip, so one read from it costs 128 times an SRAM read. Fewer and smaller bytes save battery directly.

The toolbox for fitting these budgets has four tools: **quantization** (fewer bits per number, lessons 2 to 5), **efficient architectures** (fewer multiply-adds per layer, lesson 6), **pruning** (fewer weights, lesson 7) and **distillation**. You already know distillation from its own course: train a small student on a large teacher's temperature-softened outputs plus the true labels. In edge work it usually produces the small float model that the other three tools then compress.

A concrete case: [DistilBERT](https://arxiv.org/abs/1910.01108) (Sanh et al., 2019) is 40% smaller than BERT, keeps 97% of its language understanding and runs 60% faster. In the authors' phone app on an iPhone 7 Plus it answered questions 71% faster than a BERT-base model, and the whole model weighed 207 MB, which they note quantization could shrink further. Lesson 10 distills a tiny CNN on your own CPU.

> **key:** A model fits a device only if three numbers fit: bytes of weights versus flash, peak bytes of live activations versus RAM, and cycles per inference versus the latency target. Check all three before training anything.

**Quiz:** A model has 250,000 int8 weights (244 KB) and its largest operator reads a 40 KB tensor and writes a 40 KB tensor. The target has 256 KB of flash and 64 KB of SRAM. What is the problem?
A. Nothing, both fit
B. The weights do not fit in flash
C. The peak activations (80 KB) do not fit in SRAM
D. The model must be fp32 to run on a CPU

*Answer:* C. The peak activations (80 KB) do not fit in SRAM. Weights live in flash: 244 KB is under 256 KB, though tight once code is added. Activations need the peak of input plus output, 80 KB, which is more than 64 KB of SRAM. You would shrink the largest feature map (fewer channels or lower resolution), not the weights.

**Quiz:** Two candidate models have the same parameter count. Model B has half the multiply-adds but twice the peak activation size. On a battery sensor with very little SRAM, which statement is right?
A. B is always better because it does less arithmetic
B. Parameter count alone decides, so they are equivalent
C. B may not run at all, because peak activation memory is a separate hard limit
D. A is always better because activations dominate energy

*Answer:* C. B may not run at all, because peak activation memory is a separate hard limit. Parameters, multiply-adds and peak activation memory are three independent budgets. If B's peak activations exceed the arena, it cannot run no matter how few operations it has.

## Lesson 2: Affine quantization: storing reals as int8 plus a scale

A trained layer's weights are real numbers in a narrow range, for example between -0.62 and 0.95. Spending 32 bits on each is wasteful: 8 bits give 256 levels, and if we spread those levels evenly across the range actually used, each weight is off by at most half a step.

Jacob et al. (2018), the scheme adopted by TensorFlow Lite, define this as an **affine map** (a multiply plus an offset, a straight line that need not pass through zero) from an integer $q$ to a real $r$ with two constants per array: a **scale** $S$ (a positive real, the step size) and a **zero point** $Z$ (an integer, the code that stands for real 0).

$$
r = S\,(q - Z)
$$
*Equation 1 of Jacob et al. One (S, Z) pair is shared by a whole weight or activation array.*

$$
S = \frac{r_{max} - r_{min}}{q_{max} - q_{min}}, \qquad Z = \mathrm{round}\Big(q_{min} - \frac{r_{min}}{S}\Big), \qquad q = \mathrm{clamp}\big(\mathrm{round}(r/S) + Z,\ q_{min},\ q_{max}\big)
$$
*For int8, q_min = -128 and q_max = 127. The range is first widened to include 0 so that Z is a valid code.*

Read it left to right. $S$ is the real range divided by the 255 steps between -128 and 127, so neighbouring codes are $S$ apart. $Z$ comes from requiring that $r_{min}$ land on code $q_{min}$: solving $r_{min} = S(q_{min} - Z)$ gives $Z = q_{min} - r_{min}/S$, rounded to an integer. Quantizing inverts equation 1: divide by $S$, round to the nearest step, add $Z$, and clamp anything outside the range to the end codes.

Why insist that 0 is exactly representable? Convolutions pad borders with zeros, and ReLU, the activation that outputs the larger of 0 and its input (so every negative input becomes 0), produces many exact zeros. If 0 landed between two levels, every padded pixel would carry a small bias. Choosing $Z$ as the integer code for 0 makes real 0 round-trip with no error.

**Animation: Quantizing six weights to int8**
1. Range [-0.62, 0.95]. S = 1.57 / 255 = 0.006157 and Z = round(-128 + 0.62 / 0.006157) = round(-27.3) = -27.
2. Divide by S and add Z. The ends land near -128 and 127, and real 0 lands exactly on -27.
3. Round to the nearest integer and clamp to [-128, 127]. These six bytes plus (S, Z) are what gets stored.
4. Dequantize with S(q - Z). The values come back close but not equal.
5. Every error is below S/2 = 0.0031 (the largest is 0.0023), and 0 is exact. Rounding error is bounded by half a step for any value inside the range.

**Predict:** Now replace the largest weight 0.95 with an outlier, 9.5, and requantize all six. What happens to the error on the other five weights?

*Answer:* The range becomes [-0.62, 9.5], so S grows 6.4x to 0.0397 and Z becomes -112. The five ordinary weights now map to codes -128, -117, -112, -110 and -104: they share a handful of levels, and their worst error rises from 0.0023 to 0.0184, about 8x. One outlier coarsens the grid for every value in the array. This is why calibration, measuring each tensor's range on sample inputs, often clips rare extremes instead of using the raw min and max: percentile calibration takes, say, the 99.99th percentile, and entropy calibration picks the clip point whose quantized histogram loses the least information versus the float one.

A common simplification is the **symmetric** quantizer: force $Z = 0$ and set $S = \max|r| / 127$. LiteRT stores weights this way, as int8 in [-127, 127] with zero point 0, while activations keep an asymmetric zero point. Symmetric is cheaper in the integer math (next lesson) but wastes levels when the range is lopsided: for our six weights $S = 0.95/127 = 0.00748$, the codes run from -83 to 127, and codes -127 to -84 are never used. The worst error grows from 0.0023 to 0.0033.

**Animation: Worst-case rounding error versus bit width**
1. With range 1.57 (our six weights), 8 bits give a worst error of 0.0031. Each extra bit halves it.
2. With the outlier the range is 10.12: at 8 bits the worst error is about 0.02, larger than a typical small weight of 0.01. Those weights are effectively noise.
3. At 4 bits even the clean range has a step of 0.105 (worst error 0.052, the curve), which is why 4-bit weights usually need the finer granularity and retraining from lesson 4.

> **warn:** Misconception: int8 means the model can only represent values between -128 and 127. The integers are codes; the scale maps them to any real range. What int8 limits is the number of distinct levels (256) inside that range, so the range you pick matters more than the bit width alone.

**Quiz:** An activation tensor after ReLU has range [0, 6]. Using asymmetric int8 with q_min = -128, what are S and Z?
A. S = 6/255, Z = -128
B. S = 6/127, Z = 0
C. S = 6/256, Z = 128
D. S = 12/255, Z = 0

*Answer:* A. S = 6/255, Z = -128. S = (6 - 0) / (127 - (-128)) = 6/255 = 0.0235, and Z = round(-128 - 0/S) = -128. Real 0 maps to the lowest code, so all 256 levels cover [0, 6]. The symmetric choice (S = 6/127, Z = 0) would waste the 128 negative codes on values ReLU never produces.

**Quiz:** Why does the quantization scheme require that real 0 maps exactly to an integer code?
A. Because int8 cannot store negative numbers
B. Because zero padding and ReLU zeros would otherwise all carry the same rounding error, acting as a systematic bias
C. Because the scale S must be an integer
D. Because dequantization divides by zero otherwise

*Answer:* B. Because zero padding and ReLU zeros would otherwise all carry the same rounding error, acting as a systematic bias. Zero padding inserts many zeros at borders and ReLU creates many exact zeros. If 0 were not on the grid, they would all round to the same nonzero value, a biased error repeated across the tensor. Jacob et al. and the ONNX Runtime docs both call this requirement out.

## Lesson 3: Integer-only inference: int8 multiplies, int32 accumulators

Storing weights as int8 already cuts size by 4x. The bigger prize is computing in integers, since most CPUs, digital signal processors (DSPs) and neural processing units (NPUs, chips built for neural network math) process 8-bit data faster and some microcontrollers and accelerators have no fast floating point at all. Jacob et al. show that a whole layer can run with integer arithmetic only, even though the scales are real numbers.

Take a matrix product $r_3 = r_1 r_2$ where $r_1$ are weights, $r_2$ activations and $r_3$ the output, each with its own $(S_\alpha, Z_\alpha)$. Substitute $r = S(q - Z)$ into each entry and solve for the output code:

$$
q_3^{(i,k)} = Z_3 + M \sum_{j=1}^{N} \big(q_1^{(i,j)} - Z_1\big)\big(q_2^{(j,k)} - Z_2\big), \qquad M = \frac{S_1 S_2}{S_3}
$$
*Equations 4 and 5 of Jacob et al. Everything is an integer except the single constant M, known before inference.*

Here is the derivation. Each output entry is a sum over $j$ of a weight times an activation. Writing every real as $S(q - Z)$ gives $S_3(q_3 - Z_3) = \sum_j S_1(q_1 - Z_1)\,S_2(q_2 - Z_2)$: the output's scale times its shifted code equals the sum, over $j$, of each weight's scale times shifted code times the matching activation's scale times shifted code. The scales are constants, so pull them out of the sum and divide by $S_3$: the output code is $Z_3$ plus $M = S_1 S_2 / S_3$ times an integer dot product of the shifted codes. $M$ is the only real number left, and it is computed once at conversion.

Three engineering details make this fast and exact enough:

1. **Accumulate in int32.** One product of an int8 weight and a shifted 8-bit activation can be as large as 127 x 255 = 32,385, so just two of them overflow int16 (max 32,767). The paper's inner loop is `int32 += uint8 * uint8` (uint8 is an unsigned 8-bit integer, 0 to 255, the format the paper stores codes in).
2. **Bias in int32** with scale $S_1 S_2$ and zero point 0, so it adds straight into the accumulator. It is kept wide because a bias error is added to every output and would act as a systematic shift.
3. **Requantize with a fixed-point multiplier.** $M$ is empirically in (0, 1), so write $M = 2^{-n} M_0$ with $M_0 \in [0.5, 1)$, store $M_0$ as the int32 nearest to $2^{31} M_0$, multiply, then do a rounding right shift by $n$.

Why this works: a **fixed-point** number is an integer read as if the binary point sat at a fixed place. The int32 value $2^{31} M_0$ stands for $M_0$ with 31 fractional bits, and keeping $M_0$ at 0.5 or above uses all 31 bits for precision. Multiplying the accumulator by it and shifting right by $31 + n$ bits computes $acc \cdot M_0 \cdot 2^{-n} = acc \cdot M$ with integers only.

**Animation: One output of a quantized layer, step by step**
1. Float weights [0.40, -0.25, 0.10, 0.55] become symmetric int8 with S1 = 0.55/127 = 0.00433, so 0.55 maps to 127.
2. Inputs [0.80, 0.20, 1.50, 0.60] use the range [0, 2] measured during calibration: S2 = 0.00784, Z2 = -128.
3. The output range [0, 1.5] was also calibrated. The bias 0.05 is stored as an int32 at scale S1 x S2.
4. Integer multiply-accumulate. Each term is a weight code times a shifted activation code (q2 - Z2). First term: 0.40 / S1 rounds to 92 and 0.80 / S2 to 102, so the accumulator holds 92 x 102 = 9,384.
5. After all four terms: 9,384 - 1,508 + 4,393 + 9,652 = 21,921. No float has been touched.
6. Add the int32 bias: 23,393.
7. M = S1 S2 / S3 = 0.005774 = 0.7391 x 2^-7, so M0 = 1,587,221,510 as int32 and n = 7. acc x M = 135.08 rounds to 135, plus Z3 gives 7.
8. Saturate to int8 (this clamp also performs ReLU, since Z3 = -128 means real 0). Dequantized: 0.00588 x 135 = 0.794 versus the float answer 0.800, one output step away.

Simplified: real kernels do the multiply by $M_0$ as an integer doubling high-multiply (one instruction that doubles the 64-bit product and keeps its upper 32 bits, which performs the shift by 31) and the shift as an integer rounding shift, and Jacob et al. also expand the zero-point terms so the core loop is a plain integer product. Expanding $(q_1 - Z_1)(q_2 - Z_2)$ splits the sum into a plain dot product of the codes, two correction sums ($Z_1$ times a sum of $q_2$, $Z_2$ times a sum of $q_1$) and a constant $N Z_1 Z_2$; the extra sums cost $O(N^2)$ against the $O(N^3)$ matrix multiply. Symmetric weights ($Z_1 = 0$) remove one of those correction terms, which is why weights are usually symmetric.

**Animation: A fused int8 convolution layer**
1. 8-bit operands go in. The weights were quantized once at conversion; the input was produced by the previous int8 layer.
2. Products accumulate in int32 and the int32 bias is added with no rescaling, because its scale is exactly S1 x S2.
3. The single fixed-point multiply and shift converts to the output scale, then a saturating cast to int8 also applies ReLU or ReLU6 (ReLU capped at 6) as a clamp.

LiteRT exposes this as a ladder of **post-training quantization** (PTQ) options, which convert an already trained model without retraining it. **Dynamic range** quantization stores weights as int8 and quantizes activations on the fly, but outputs stay float. **Full integer** quantization also fixes activation ranges ahead of time from a **representative dataset** (the docs suggest roughly 100 to 500 samples), giving 3x or more speedup and compatibility with integer-only hardware such as microcontrollers and the Edge TPU (Google's small accelerator chip for int8 networks). **Float16** halves size and suits GPUs, but is dequantized to fp32 on CPU.

```
import tensorflow as tf

def representative_dataset():
    for x in calibration_images.take(200):   # unlabeled samples
        yield [tf.cast(x, tf.float32)]

converter = tf.lite.TFLiteConverter.from_saved_model(saved_model_dir)
converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.representative_dataset = representative_dataset
converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS_INT8]
converter.inference_input_type = tf.int8
converter.inference_output_type = tf.int8
tflite_model = converter.convert()
```
*Integer-only conversion following the LiteRT post-training quantization docs. Without supported_ops, ops with no integer kernel fall back to float, which an int8-only device cannot run, and without the last two the model's inputs and outputs stay float.*

**Quiz:** A team accumulates int8 x int8 products in an int16 register to save space. What goes wrong?
A. Nothing, products of 8-bit numbers always fit in 16 bits
B. Sums overflow: one product can reach about 32,000, so two products can already exceed the int16 maximum
C. The zero point can no longer be represented
D. The scale M stops being in (0, 1)

*Answer:* B. Sums overflow: one product can reach about 32,000, so two products can already exceed the int16 maximum. A single product fits in 16 bits, but the dot product adds hundreds or thousands of them. Jacob et al. use an int32 accumulator for exactly this reason. ONNX Runtime documents a related issue with VPMADDUBSW, an x86 vector instruction (AVX2, AVX-512) that adds pairs of 8-bit products into 16 bits and clamps on overflow.

**Quiz:** Why is the bias quantized to int32 with scale S1 x S2 instead of int8 with its own scale?
A. So it can be added directly into the int32 accumulator, and so its error does not become a systematic shift on every output
B. Because biases are larger than weights
C. Because int8 cannot represent negative biases
D. Because the bias is applied after dequantization to float

*Answer:* A. So it can be added directly into the int32 accumulator, and so its error does not become a systematic shift on every output. The accumulator's scale is S1 x S2, so a bias at that scale is added with no conversion. Each bias value is added to many outputs, so any rounding error in it is a nonzero-mean error; 32 bits make it negligible, and biases are a tiny fraction of parameters.

## Lesson 4: Per-channel scales, calibration, and quantization-aware training

So far one $(S, Z)$ covered a whole tensor: **per-tensor** (or per-layer) quantization. Jacob et al. list two common failure modes of simple post-training quantization: outlier weights (lesson 2) and output channels whose weight ranges differ by more than 100x. With one shared scale, the small-range channel is crushed onto a few levels.

Toy example: a conv layer with two output channels, each with six weights. Channel 0 is tiny (max |w| = 0.021), channel 1 is large (max |w| = 2.6), a 124x range ratio. Quantize with symmetric int8, first with one scale, then with one scale per output channel (**per-channel** or per-axis).

**Animation: int8 codes for a 2-channel weight tensor**
1. Per-tensor: S = 2.6/127 = 0.0205 for both channels. Channel 1 uses the full code range, but channel 0's weights all become -1, 0 or 1.
2. Per-channel: channel 0 gets its own S = 0.021/127 = 0.000165 and now spreads over -127 to 115. Channel 1 is unchanged.

**Animation: Relative error of the dequantized weights**
1. Relative L2 error (norm of error over norm of weights). Per-tensor destroys channel 0: 38.4% error, versus 0.27% for channel 1.
2. Per-channel brings channel 0 down to 0.32%. The cost is one extra scale per output channel, which is negligible storage.

This is not a contrived case. Krishnamoorthi's whitepaper (2018) traces it to batch normalization, which rescales each output channel differently and so causes extreme range variation across the kernels of one layer. Batch normalization divides each channel by its standard deviation and then multiplies by a learned per-channel scale; for inference the combined factor, learned scale over standard deviation, is folded into the conv weights, so each output channel's weights are multiplied by a different factor. Its post-training results on ImageNet (the 1,000-class image benchmark; top-1 accuracy is the share of images whose highest-scoring class is correct; MobileNetV2 1.0 224 means full width at 224 by 224 pixel input) show per-tensor weight quantization collapsing MobileNets while per-channel works:

**Animation: MobileNetV2 1.0 224, ImageNet top-1, 8-bit weights and activations**
1. Float baseline: 71.9%.
2. Post-training quantization (PTQ) with one asymmetric scale per weight tensor: 0.1%. The model is destroyed.
3. PTQ with symmetric per-channel weights: 69.8%, within about 2 points of float, matching the whitepaper's headline.
4. Quantization-aware training (QAT) recovers per-tensor to 70.9% and per-channel to 71.1%. Numbers from Tables 3 and 4 of Krishnamoorthi (2018).

The whitepaper's recommendation, which LiteRT follows, is **per-channel weights and per-tensor activations**. Activations stay per-tensor because a per-channel activation scale would complicate the inner product: each term would need its own rescale inside the accumulation.

Weights are constants, so their ranges are known. Activations depend on the input, which leaves two choices:

- **Static** quantization runs **calibration data** through the model once, records ranges, and freezes $(S, Z)$ into the file. ONNX Runtime offers MinMax, Entropy and Percentile calibration.
- **Dynamic** quantization computes the scale and zero point of each activation on the fly, so every input gets a range fitted to its own values. The ONNX Runtime docs say it usually achieves higher accuracy, but those extra calculations increase the cost of inference, and the range computation needs float values, so an integer-only chip cannot run it.

ONNX Runtime recommends dynamic for RNNs and transformers and static for CNNs. The docs give no reason, but the trade explains it: one frozen range per tensor suits CNN activations, while Nagel et al. (2021) found a few BERT activation tensors with ranges so extreme that they had to keep them at 16 bits for static quantization to work.

When post-training quantization loses too much, **quantization-aware training (QAT)** fine-tunes the model with the rounding in the loop. Weights stay float, but the forward pass inserts **fake quantization** nodes that quantize and immediately dequantize, so the loss sees exactly the error inference will see:

$$
\hat{x} = S\Big(\mathrm{clamp}\big(\mathrm{round}(x/S) + Z,\ q_{min},\ q_{max}\big) - Z\Big), \qquad \frac{\partial \hat{x}}{\partial x} \approx \begin{cases} 1 & x_{min} \le x \le x_{max} \\ 0 & \text{otherwise} \end{cases}
$$
*In words: x hat is x quantized to a code and dequantized again, so it carries the rounding error. Round() has zero gradient almost everywhere, so the backward pass uses the straight-through estimator: gradient 1 inside the real range the codes cover, 0 outside.*

**Animation: Post-training quantization versus quantization-aware training**
1. Start with post-training quantization: no retraining, only unlabeled calibration samples.
2. Always measure the quantized model; accuracy loss depends on the model and is hard to predict, and small models like MobileNets lose the most.
3. If the drop is too large, switch to QAT: fine-tune with simulated quantization on labeled data, then convert again.

> **tip:** Below 8 bits the gap widens. In the whitepaper, 4-bit weights after post-training quantization collapse many networks, while QAT brings losses to between 2% and 10% versus float, worse for smaller networks. Treat 4-bit as a QAT project.

**Quiz:** A post-training int8 model loses 30 points of accuracy. Inspecting one conv layer, you find output channel ranges from 0.003 to 4.0, and the converter used one scale per tensor. What is the cheapest fix to try first?
A. Switch to quantization-aware training
B. Increase the calibration set from 200 to 20,000 images
C. Quantize activations per channel
D. Use per-channel weight scales

*Answer:* D. Use per-channel weight scales. A 1,300x range spread across channels is the classic per-tensor failure. Per-channel weight scales fix it with no training, and the whitepaper shows they recover MobileNetV2 to within about 2 points. More calibration data affects activation ranges, not weight ranges. QAT works too but costs a training run.

**Quiz:** Why do the gradients in QAT use the straight-through estimator instead of the true derivative of round()?
A. The true derivative is zero almost everywhere, so no gradient would reach the weights
B. round() is not implemented on GPUs
C. The estimator makes training faster but changes the final model format
D. It removes the need for calibration

*Answer:* A. The true derivative is zero almost everywhere, so no gradient would reach the weights. round() is a step function: its derivative is zero except at the jumps, where it is undefined. Treating the quantizer as identity inside the clipping range lets gradients flow so the float weights can move to positions that quantize well.

## Lesson 5: When PTQ still loses accuracy: equalization, bias fix, AdaRound

Per-channel scales (lesson 4) fix the most common post-training failure, but not every accelerator supports them, and at 4-bit weights even per-channel PTQ can lose points. Before paying for a QAT run, Nagel et al.'s quantization white paper (2021) gives a debugging workflow and three repairs that need no labels: **cross-layer equalization**, **bias correction** and **AdaRound**. Start by finding which tensor hurts.

The paper's debugging steps, in order:

1. **FP32 sanity check**: set every quantizer to 32 bits (or bypass it) and confirm accuracy equals the float model, which catches pipeline bugs.
2. **Weights or activations**: quantize only the weights, then only the activations, to see which group causes the drop.
3. **Per-layer analysis**: set one quantizer at a time to the target bit width with everything else at 32 bits, and look at the tensors whose quantization hurts most, for example by plotting their per-channel ranges.

**Animation: Per-layer sensitivity: one layer at 4 bits, the rest float**
1. The tiny CNN student from the lab (lesson 10): 91.2% test accuracy in float, five conv layers and a classifier.
2. Quantize one layer's weights to 4 bits with one scale per tensor. Measured in one run: conv0 drops to 84.3% and pw2 to 87.0%, while fc is harmless.
3. Those two layers are where to spend effort. Their per-channel weight ranges after batch-norm folding differ by 4.5x (conv0) and 11x (pw2).

**Cross-layer equalization** (CLE, Nagel et al., 2019) attacks unequal channel ranges without per-channel hardware. It rests on one property of ReLU: for any $s > 0$, $f(sx) = s f(x)$, called **positive scaling equivariance** (it holds for any piecewise-linear activation such as ReLU6 if its breakpoints are rescaled too). So you can divide output channel $i$ of one layer by $s_i$ and multiply the matching input channel of the next layer by $s_i$, and the network computes exactly the same function.

$$
y = W^{(2)} f\big(W^{(1)}x + b^{(1)}\big) = W^{(2)} S\, f\big(S^{-1}W^{(1)}x + S^{-1}b^{(1)}\big), \qquad s_i = \frac{1}{r^{(2)}_i}\sqrt{r^{(1)}_i r^{(2)}_i} = \sqrt{r^{(1)}_i / r^{(2)}_i}
$$
*S is the diagonal matrix of the s_i. r1_i is the range of output channel i in layer 1, r2_i the range of input channel i in layer 2. Equation 22 of the white paper.*

Why that $s_i$: after scaling, channel $i$ of layer 1 has range $r^{(1)}_i / s_i = \sqrt{r^{(1)}_i r^{(2)}_i}$ and channel $i$ of layer 2 has $r^{(2)}_i s_i$, the same value. Each channel's range becomes the geometric mean of its two ranges, and Nagel et al. prove this choice maximizes their measure of total precision across both layers. A channel that is tiny in layer 1 but read by large weights in layer 2 grows, and the large weights shrink.

**Animation: Equalizing the two channels from lesson 4**
1. Layer 1 has the 124x range spread of lesson 4. A 1x1 layer 2 reads channel 0 with weights up to 1.1 and channel 1 with weights up to 0.04. Per-tensor int8 leaves channel 0 at 38.4% error, as in lesson 4.
2. s_i = sqrt(r1 / r2): 0.138 for channel 0 and 8.06 for channel 1.
3. Both layers now have ranges 0.152 and 0.322 for the two channels: a 2.1x spread instead of 124x. The float outputs are unchanged: in a test with ReLU between the layers they differ by under 1e-15.
4. Per-tensor int8 again: channel 0 codes now span -60 to 54 and its error falls to 0.61%. The two-layer block's output error drops from 14.0% to 0.33%, below per-channel scales without CLE (9.3%).

Why does CLE beat per-channel here? Per-channel scales follow the output channels of each layer, but layer 2's problem is in its input columns: each output row mixes a large weight (1.1) and a tiny one (0.03 or 0.04). Only moving scale across the layer boundary fixes both layers at once. The same holds on a real network: on MobileNetV2 the white paper reports CLE plus bias absorption with per-tensor int8 above per-channel int8. **Bias absorption** is a companion step that moves part of a large bias into the next layer's bias, which narrows the activation range that bias would otherwise stretch.

**Animation: MobileNetV2, ImageNet top-1, int8 PTQ (white paper Tables 3 and 4)**
1. Plain per-tensor int8 PTQ: 0.12%, effectively random, the same collapse Krishnamoorthi reported (lesson 4).
2. Analytic bias correction alone lifts it to 52.02%, which shows how much of the damage is a shift in the mean output.
3. CLE alone: 69.91%. Adding bias absorption: 70.92%, above per-channel int8 at 70.65%.
4. All three together: 71.19%, half a point from float, with no data at all. Float drops slightly to 71.57% after absorption, which is an approximation.

**Bias correction** targets a different symptom. Quantization error is often biased: the quantized layer's average output differs from the float one. With quantized weights $\widetilde{W} = W + \Delta W$, the expected output gains $\Delta W\, \mathbb{E}[x]$, a vector the size of the bias, so it can be subtracted from the bias at no runtime cost. **Empirical** bias correction measures it on calibration data; **analytic** correction computes $\mathbb{E}[x]$ from the previous layer's batch-norm statistics with no data. The paper notes the effect is worst in depthwise layers, where each output sums only 9 weights.

$$
\mathbb{E}[\hat{y}] = \mathbb{E}[\widetilde{W}x] = \mathbb{E}[Wx] + \Delta W\,\mathbb{E}[x], \qquad \hat{y}_{corr} = \widetilde{W}x - \Delta W\,\mathbb{E}[x]
$$
*Equations 25 and 26 of the white paper. Example: channel 0 of lesson 4 at per-tensor int8 has codes 1, 0, 1, -1, 0, -1, which sum to zero, so its quantized output averages 0 where the float one averaged -0.0045 for inputs averaging 0.5. The correction restores that mean.*

**AdaRound** (Nagel et al., 2020) questions rounding itself. Rounding each weight to the nearest grid point minimizes the error of the weights, not of the layer's output. The authors quantized the first layer of ResNet18 (an 18-layer residual image network) to 4 bits with 100 random up-or-down choices, and the best one beat rounding to nearest by more than 10%. AdaRound picks up or down for every weight by minimizing the layer's output error on a few unlabeled inputs, $\lVert Wx - \widetilde{W}x \rVert^2$, relaxed to a continuous variable per weight that a regularizer pushes to 0 or 1. With 1,024 unlabeled images it takes about 10 minutes for ResNet18 on one GPU, and it puts ResNet18 and ResNet50 weights at 4 bits within 1% of float.

**Animation: Rounding to nearest versus the best rounding (toy)**
1. Four weights on a grid of step 0.25. Rounding to nearest gives weight error 0.12 each and an output mean squared error of 0.065 on 256 correlated inputs (inputs 0, 2 and 3 move together, input 1 opposite).
2. Trying all 16 up-or-down choices, nearest ranks only 10th. The best rounds 0.12 up to 0.25 instead of down to 0.
3. Its weight error is slightly larger (MSE 0.0150 versus 0.0144), but the output error is 13x smaller: 0.0050 versus 0.065. AdaRound searches for this with gradient descent instead of enumeration.

**Predict:** Why can rounding 0.12 up to 0.25, a larger error on that weight, shrink the output error by 13x?

*Answer:* The output error is the sum of each weight's error times its input: $e \cdot x$. With nearest rounding the errors are +0.12, -0.12, +0.12 and -0.12, and since input 1 moves opposite to the others, the first three errors all push the output the same way: about 0.36 times the shared signal, minus 0.12 from the last, so roughly 0.24. Rounding the third weight up flips its error to -0.13, and the sum becomes about -0.01: the errors cancel. Only data on the inputs reveals which choices cancel, which is why AdaRound needs a small unlabeled set.

> **key:** The white paper's standard PTQ pipeline: apply CLE first (it matters most for depthwise layers and per-tensor scales), use symmetric per-channel weights where the hardware allows, then AdaRound if you have a small unlabeled set (usually 500 to 1,000 images suffice), or analytic bias correction if you have none. If accuracy is still short, debug per layer, keep a stubborn tensor at 16 bits, and only then move to QAT.

> **warn:** CLE has preconditions. It needs ReLU-like activations between the two layers and no branch that bypasses them, so the paper applies it only inside residual blocks. Equalize every consecutive pair, iterating: in the lab (lesson 10), equalizing only two of the four pairs pushed the imbalance into a pointwise layer and dropped 4-bit accuracy from 81.4% to 67.0%, while equalizing the whole chain raised it to 86.4%.

**Quiz:** Your NPU supports only per-tensor int8, a MobileNet-style model collapses after PTQ, and the data cannot leave the customer: you have no calibration images. What should you try first?
A. Quantization-aware training on public data
B. AdaRound with a calibration set of 1,024 images
C. Cross-layer equalization plus analytic bias correction
D. Per-channel weight scales

*Answer:* C. Cross-layer equalization plus analytic bias correction. Both CLE and analytic bias correction are data-free: CLE only rescales weights, and analytic correction estimates the input mean from batch-norm statistics. On MobileNetV2, CLE with bias absorption and correction takes per-tensor int8 from 0.12% to 71.19%. AdaRound needs unlabeled data, per-channel is not supported by this NPU, and QAT needs labeled training data.

**Quiz:** Layer 1's output channel 3 has weight range 0.5, and layer 2's input channel 3 has range 2.0, with a ReLU between them. What does cross-layer equalization do to channel 3?
A. s = 0.5: layer 1's channel range becomes 1.0 and layer 2's becomes 1.0
B. s = 4: both ranges become 2.0
C. s = 2: layer 1 becomes 0.25 and layer 2 becomes 4.0
D. Nothing, CLE only changes biases

*Answer:* A. s = 0.5: layer 1's channel range becomes 1.0 and layer 2's becomes 1.0. s = sqrt(r1 / r2) = sqrt(0.5 / 2.0) = 0.5. Dividing layer 1's channel by 0.5 gives range 1.0, and multiplying layer 2's input channel by 0.5 gives 1.0: both become the geometric mean sqrt(0.5 x 2.0) = 1.0, and ReLU's scaling equivariance keeps the function identical.

**Quiz:** AdaRound's chosen rounding has a larger mean squared error on the weights than rounding to nearest, yet the quantized network is more accurate. Why?
A. AdaRound also retrains the weights with labels
B. Rounding to nearest is biased, and AdaRound only removes that bias
C. It uses a finer quantization grid than rounding to nearest
D. It minimizes the layer's output error on real inputs, where the rounding errors of correlated inputs can cancel

*Answer:* D. It minimizes the layer's output error on real inputs, where the rounding errors of correlated inputs can cancel. The grid is the same and no labels are used. What matters to the network is the error of $Wx$, not of $W$; AdaRound optimizes that layer-wise reconstruction loss on unlabeled inputs, so it can accept a slightly larger weight error whose effects cancel in the output.

## Lesson 6: Efficient architectures: separable convs, inverted residuals, TinyNAS

Quantization makes each number cheaper. The other lever is to need fewer numbers and fewer operations in the first place. The standard building block for this on phones and microcontrollers is the **depthwise separable convolution**, used by MobileNets.

A standard $k \times k$ convolution mixes space and channels at once: each of $d_j$ output channels looks at a $k \times k$ window over all $d_i$ input channels. The separable version splits the job in two: a **depthwise** convolution applies one $k \times k$ filter per input channel (spatial filtering only), then a **pointwise** 1x1 convolution mixes channels.

$$
\text{standard: } h\,w\,d_i\,d_j\,k^2 \qquad \text{separable: } h\,w\,d_i\,(k^2 + d_j) \qquad \text{ratio} = \frac{k^2 d_j}{k^2 + d_j}
$$
*Multiply-accumulates (MACs) for an h x w output, from Sandler et al. (MobileNetV2), equation 1 and its footnote.*

Where the counts come from. A standard convolution produces $h \cdot w \cdot d_j$ outputs, each a dot product over a $k \times k$ window across all $d_i$ input channels, so $k^2 d_i$ MACs each. The depthwise step produces $h \cdot w \cdot d_i$ outputs at $k^2$ MACs each, and the pointwise step produces $h \cdot w \cdot d_j$ outputs, each a dot product over $d_i$ channels. Dividing the totals cancels $h \cdot w \cdot d_i$, leaving a ratio close to $k^2 = 9$ when $d_j$ is large.

**Predict:** A layer has a 56x56 output, 64 input channels, 128 output channels and 3x3 kernels. How many times fewer MACs does the separable version need?

*Answer:* Standard: 56 x 56 x 64 x 128 x 9 = 231.2 million MACs. Depthwise: 56 x 56 x 64 x 9 = 1.8 million. Pointwise: 56 x 56 x 64 x 128 = 25.7 million. Separable total 27.5 million, so 8.4x fewer, matching $9 \cdot 128/(9 + 128) = 8.41$. Weights drop from 73,728 (9 x 64 x 128) to 8,768 (9 x 64 + 64 x 128). The MobileNetV2 paper sums this up as 8 to 9 times less computation for 3x3 kernels at a small accuracy cost.

**Animation: MACs for one 56x56, 64 to 128 channel, 3x3 layer**
1. Standard convolution: 231.2 million multiply-accumulates.
2. Depthwise part: 1.8 million. It is cheap because it never mixes channels.
3. Pointwise part: 25.7 million. Now almost all the cost is in the 1x1 channel mixing.
4. Total 27.5 million, 8.4x less. MobileNetV2 reaches 72.0% ImageNet top-1 with 3.4M parameters and 300M multiply-adds built from such blocks.

MobileNetV2 (Sandler et al., 2018) stacks these separable convolutions into an **inverted residual** block. A 1x1 convolution first expands a thin input by an **expansion factor** $t$ (6 in the paper's main experiments, so a 64-channel input becomes 384 channels), a 3x3 depthwise convolution filters that wide tensor, and a second 1x1 convolution projects it back down. The residual shortcut connects the thin ends, the opposite of a classic residual block, which is why it is called inverted. The block costs $h \cdot w \cdot d' \cdot t(d' + k^2 + d'')$ multiply-adds for $d'$ input and $d''$ output channels.

The last 1x1 convolution has no ReLU: it is a **linear bottleneck**. The paper argues that a ReLU applied inside a low-dimensional tensor destroys information, and its experiments show non-linear bottlenecks hurt accuracy by several percent. The bigger edge benefit is memory. Section 5 of the paper treats the whole block as one operator: the depthwise step and its activations work per channel, so the wide inner tensor can be computed a few channels at a time and accumulated into the output. Peak memory is then set by the thin input and output tensors, not by the expansion, but only with a kernel that fuses the block; a runtime that runs the three ops separately pays the naive peak. Its Table 3 puts the largest tensors that must be held at 1600 Kb for MobileNetV1 versus 400 Kb for MobileNetV2 (16-bit activations).

**Animation: Peak int8 activation memory of one inverted residual block**
1. A 56x56 block with 24 channels in and out and t = 6. The int8 input is 56 x 56 x 24 bytes = 73.5 KB, but the expanded tensor is 441 KB.
2. Run naively, the depthwise step reads and writes the wide tensor: 882 KB, and the shortcut input must stay alive too, 955.5 KB. Three times the 320 KB of SRAM on an STM32F746.
3. Computed one inner channel at a time, only the input, the output and two 56x56 single-channel planes live at once: 153.1 KB. Simplified: ignores im2col and kernel scratch buffers.

Choosing widths, depths and resolution by hand for each chip is slow, so **neural architecture search** (NAS) automates it. MCUNet (Lin et al., 2020) targets microcontrollers such as the STM32F746, a Cortex-M7 with 320 kB of SRAM and 1 MB of flash, where even int8 MobileNetV2 exceeds the memory limit by 5.3x. Its **TinyNAS** searches in two stages: first it picks the search space, by scaling the input resolution and width multiplier and keeping the space whose memory-fitting networks have the highest average computation (FLOPs, floating-point operations per inference), on the insight that more computation under the same memory tends to mean higher accuracy. Then it searches for the best network inside that space. TinyNAS was designed together with **TinyEngine**, a memory-efficient inference library (lesson 8).

**Animation: ImageNet top-1 at 320 kB SRAM and 1 MB flash (MCUNet Table 2)**
1. The best scaled-down MobileNetV2 that fits, run with Arm's CMSIS-NN kernels: 35.2%.
2. A leaner runtime frees memory for a bigger model (47.4%), and a searched architecture with the old runtime reaches 55.5%.
3. Co-designing both gives 61.8%. Elsewhere the paper reports 70.7% top-1 on the larger STM32H743 with 4-bit weights and activations, which it calls the first over 70% on a commercial microcontroller.

> **key:** Multiply-adds, parameters and peak activation memory are separate budgets. Depthwise separable convolutions cut multiply-adds and weights, inverted residuals executed in chunks cut peak memory, and hardware-aware search picks the network that fits all three on one chip. Pruning (lesson 7) and the runtime (lesson 8) come after.

**Quiz:** You replace every 3x3 conv in a model with depthwise separable blocks and the MAC count drops 8x, but measured latency on your phone CPU drops only 2x. Which explanation is most plausible?
A. The MAC formula is wrong
B. Depthwise layers do few MACs per byte moved, so they are limited by memory traffic and kernel efficiency rather than arithmetic
C. Separable convolutions use more parameters
D. Latency always scales exactly with MACs, so the measurement must be wrong

*Answer:* B. Depthwise layers do few MACs per byte moved, so they are limited by memory traffic and kernel efficiency rather than arithmetic. MAC counts ignore memory traffic and kernel quality. A depthwise layer does only k x k MACs per input value, so it is often bound by memory bandwidth rather than arithmetic. This is why the pipeline ends with measurement on the device.

**Quiz:** An inverted residual block has a 28x28x32 input and output and expansion factor 6. Implemented as MobileNetV2's Section 5 suggests, what dominates its peak activation memory?
A. The 28x28x192 expanded tensor, because the depthwise convolution must read all of it at once
B. The weights of the two 1x1 convolutions
C. The thin 28x28x32 input and output, because the expanded tensor is produced and consumed a few channels at a time
D. The residual shortcut, which doubles every tensor

*Answer:* C. The thin 28x28x32 input and output, because the expanded tensor is produced and consumed a few channels at a time. The inner operations work per channel, so the block can expand, filter and project a few channels at a time and add each slice into the output. Only the input, the output and a small slice are alive together, which is why the paper says memory is dominated by the bottleneck tensors. Weights live in flash, not SRAM.

## Lesson 7: Pruning that speeds things up: structured, channel and 2:4 sparsity

There are three shapes of pruning. **Unstructured** pruning zeroes individual weights anywhere in a tensor. **Structured** pruning removes whole filters or channels, so the layer itself gets smaller. **Semi-structured** pruning zeroes a fixed number of weights in every small group, such as 2 of every 4. Only the second and third change what a dense kernel has to compute, and this lesson shows why.

**Pruning** removes weights. Han et al. (Deep Compression, 2016) train normally, remove every connection whose weight magnitude is below a threshold, then retrain the survivors; this cut connections 9x for AlexNet and 13x for VGG-16, two classic large ImageNet networks with about 61 million and 138 million weights. Combined with weight sharing (8 bits per weight in conv layers and 5 in fully connected layers: weights are clustered, and each stores a short index into a small table of shared values) and Huffman coding (a lossless code that gives frequent values shorter bit strings), storage shrank 35x for AlexNet (240 MB to 6.9 MB) and 49x for VGG-16 (552 MB to 11.3 MB) without accuracy loss.

A pruned layer saves space only if it is stored sparsely. Deep Compression stores the nonzero values plus, for each, the index difference from the previous nonzero (8 bits for conv layers), inserting a filler zero if it does not fit. The figure stores the equivalent count of zeros skipped, the **gap**, which is that difference minus 1. Here 12 weights are pruned at threshold 0.1:

**Animation: Magnitude pruning and sparse storage**
1. Twelve trained weights. Magnitude pruning keeps only |w| of at least 0.1.
2. Four survive, at positions 1, 5, 8 and 11. The others become exact zeros (retraining then adjusts the survivors).
3. Store values and how many zeros precede each: 4 values + 4 gaps = 8 bytes at int8, versus 12 bytes dense. At 80% sparsity the same scheme gives the 10x in lesson 1.

> **warn:** Pruning does not automatically make a model smaller or faster. The LiteRT docs state that pruned models are the same size on disk and have the same latency; they only compress better. You get size savings from a sparse format or compression, and speed only from kernels or hardware that skip zeros. With 8-bit values plus 8-bit gaps, sparse storage only wins once more than half the weights are zero.

Unstructured sparsity can be extreme. Frankle and Carbin's **lottery ticket hypothesis** (2019) starts from the observation that pruning can cut over 90% of a trained network's parameters, and finds subnetworks less than 10% to 20% of the original size that, reset to their original initial weights and trained alone, match the full network's test accuracy. That says the zeros are learnable, but it is a result about training: a 90%-sparse tensor stored densely still costs a dense kernel every multiply.

Li et al. (2017) note that magnitude pruning removes most parameters from fully connected layers and may not reduce convolution cost much, because the zeros are scattered. They prune whole **filters** instead (a filter is the stack of $k \times k$ kernels that produces one output channel), ranked by the sum of absolute weights, the **L1 norm** $s_j = \sum |K|$. Dropping $m$ filters of layer $i$ removes their output feature maps and also the matching input kernels of layer $i+1$, cutting $m / n_{i+1}$ of the computation of both layers, where $n_{i+1}$ is layer $i$'s number of filters. The result is a smaller dense network that needs no sparse library; they cut inference cost by up to 34% for VGG-16 and 38% for ResNet-110 on CIFAR-10 with retraining.

**Animation: Removing 25% of the filters of a 64 to 128 channel 3x3 conv**
1. The layer from lesson 6: 56x56 output, 64 to 128 channels, 3x3, 231.2M MACs. It feeds a 128 to 128 channel 3x3 layer at the same size: 462.4M MACs.
2. Drop the 32 filters with the smallest L1 norm. Layer 1 now has 96 outputs: 56 x 56 x 64 x 96 x 9 = 173.4M MACs, and 55,296 weights instead of 73,728.
3. Layer 2 loses the 32 matching input channels: 346.8M MACs. Both layers shrink by 25%, 693.6M to 520.2M, and both stay dense, so any ordinary kernel runs them faster.

**Predict:** Removing filters from layer 1 does not touch layer 2's 128 output channels. Why does layer 2's cost still drop by 25%?

*Answer:* Each of layer 2's filters has one $3 \times 3$ kernel per input channel. With 96 instead of 128 input channels, every filter has 96 kernels, so its weights and its multiply-adds both fall by 32/128 = 25%: 56 x 56 x 96 x 128 x 9 = 346.8M. This coupling is what makes channel pruning pay twice, and also what makes it harder: residual connections and concatenations force connected layers to drop the same channels.

**2:4 semi-structured sparsity** (Mishra et al., 2021) requires that every group of 4 consecutive weights holds at least 2 zeros. Only the 2 kept values are stored, plus a 2-bit index for each telling its position in the group. NVIDIA's Ampere GPUs added **Sparse Tensor Cores** that use those indices to fetch the matching activations and run the multiply at twice the math throughput of dense, with large matrix multiplies getting close to 2x in their measurements. The recipe is simple: train dense, prune the 2 smallest-magnitude weights of every 4 in one shot, then retrain with the same optimizer and schedule while keeping the mask (NVIDIA's ASP library automates it).

**Animation: Pruning 8 weights to 2:4 and storing them**
1. Two groups of 4. In each, keep the 2 weights with the largest magnitude.
2. The other two in each group become zero, so every group of 4 has exactly 2 nonzeros: 50% sparsity, spread evenly.
3. Store 4 values and their positions within each group (0 and 3, then 0 and 1). At int8 that is 2 x 8 + 2 x 2 = 20 bits per group instead of 32, a 37.5% saving.

Because every group has the same sparsity, the hardware knows where each value lives without the data-dependent index lookups of an unstructured format, which the paper notes can add up to 200% storage overhead at 8-bit values. The catch for edge work is the hardware: the 2x needs Sparse Tensor Cores (on the edge, NVIDIA's Jetson Orin modules have them), while the CPU and microcontroller runtimes in this course run dense kernels, so the warning above applies. On those targets, remove channels. The lab in lesson 11 measures unstructured zeros and removed channels on a laptop CPU.

**Quiz:** After magnitude pruning 50% of weights, the exported LiteRT file is exactly as large as before. What happened?
A. Pruning failed and should be repeated with a higher threshold
B. The zeros are still stored densely; you need compression or a sparse format to see savings
C. int8 quantization undid the pruning
D. LiteRT does not support models with zero weights

*Answer:* B. The zeros are still stored densely; you need compression or a sparse format to see savings. A pruned dense tensor still stores every zero. The LiteRT docs say pruned models are the same size on disk and only compress better. With 8-bit values plus 8-bit gaps, sparse storage only wins once well over half the weights are zero.

**Quiz:** Your phone app runs a CNN with LiteRT's dense int8 CPU kernels. Which pruning can reduce its latency without a new runtime?
A. Unstructured magnitude pruning to 90% sparsity
B. 2:4 semi-structured sparsity
C. Any of them, since zeros are skipped automatically
D. Removing the filters with the smallest L1 norm, plus the matching input channels of the next layer

*Answer:* D. Removing the filters with the smallest L1 norm, plus the matching input channels of the next layer. Removing filters produces smaller dense layers, which dense kernels run faster. Unstructured zeros are still multiplied by a dense kernel, and 2:4 sparsity needs hardware such as Ampere's Sparse Tensor Cores to pay off.

**Quiz:** A tensor of 4,096 fp16 weights is pruned to 2:4 and stored in the compressed format. How many bits does it take?
A. 36,864 bits
B. 65,536 bits, the same as dense
C. 40,960 bits
D. 16,384 bits

*Answer:* A. 36,864 bits. There are 1,024 groups of 4. Each stores 2 values of 16 bits and 2 indices of 2 bits: 36 bits. 1,024 x 36 = 36,864 bits versus 65,536 dense, the roughly 44% saving the paper gives for 16-bit operands.

## Lesson 8: Shipping: runtimes, delegates, NPUs and measuring on the device

**Animation: A typical edge deployment pipeline**
1. Distill a teacher into a student built from cheap blocks such as depthwise separable convolutions. This fixes the MAC and parameter count.
2. Optionally prune and fine-tune, if the runtime or a compression step can exploit the zeros.
3. Quantize: post-training first, quantization-aware training if accuracy drops too far. Then convert to the runtime's format.
4. Measure all three budgets on the real device, since kernel support, not the paper math, decides the final latency.

Each runtime packages these steps differently. **LiteRT** (formerly TensorFlow Lite) quantizes in its converter, and **LiteRT for Microcontrollers** (the new name of TFLM from lesson 1) runs the result without an operating system or dynamic allocation, in a core runtime that fits in 16 KB on a Cortex-M3. **ONNX Runtime** provides `quantize_dynamic` and `quantize_static`, can write the QDQ format (QuantizeLinear and DequantizeLinear pairs around ops), and recommends signed int8 for both activations and weights first. **ExecuTorch** uses torchao (PyTorch's quantization library) and its PT2E flow, short for PyTorch 2 Export: `torch.export` captures the model as a graph, `prepare_pt2e` inserts observers that record tensor ranges during calibration, and `convert_pt2e` swaps them for quantize and dequantize steps. A backend is the hardware-specific library that will run the model, such as XNNPACK, Google's optimized CPU kernels, and the quantizer is chosen per backend:

```
from torchao.quantization.pt2e.quantize_pt2e import prepare_pt2e, convert_pt2e

graph = torch.export.export(model, sample_inputs).module()
prepared = prepare_pt2e(graph, quantizer)   # e.g. an XNNPACKQuantizer
for sample in calibration_data:             # calibrate observers
    prepared(sample)
quantized = convert_pt2e(prepared)          # then lower to the backend
```
*The PT2E flow from the ExecuTorch quantization overview. The quantizer, not you, decides which ops and granularities the target backend supports.*

What do those quantize and dequantize steps look like in the file? ONNX Runtime documents two equivalent forms. **QOperator** uses dedicated integer operators such as `QLinearConv`. **QDQ** keeps the original float operators and inserts `DequantizeLinear(QuantizeLinear(tensor))` around them; in static quantization those nodes carry the scale and zero point, and in dynamic quantization a function computes them on the fly. PT2E's `convert_pt2e` produces the same kind of graph, and QDQ is also how QAT exports and LiteRT conversions arrive in ONNX.

**Animation: A QDQ graph and what an int8 backend does with it**
1. In QDQ form the int8 tensors and their scales are explicit, but the conv itself is still a float op between DequantizeLinear and QuantizeLinear nodes.
2. Executed literally, this only simulates rounding, like the fake-quant nodes of QAT in lesson 4: dequantize, compute in float, quantize again.
3. A backend with an int8 conv kernel matches the pattern DQ, Conv, Q and replaces all three with one integer conv that uses the scales on those nodes: the int32 accumulator and requantize step of lesson 3.

So a QDQ model is a promise, not a speedup: it states which tensors are int8 and at what scale, and leaves the kernel choice to the runtime. [XNNPACK's docs](https://docs.pytorch.org/executorch/stable/backends/xnnpack/xnnpack-quantization.html) list the quantized operators it runs (linear, convolution, add, mul, cat and adaptive average pooling) and recommend graph transforms that expose supported patterns to its partitioner. An op without an integer kernel runs in float with explicit conversions around it, which is the quantize and dequantize overhead the ONNX Runtime FAQ warns can eat the gain.

Phones add accelerators, and the runtime decides which ops each one runs. A LiteRT **delegate** hands part of the graph to a GPU, a DSP or an NPU (for example the Core ML delegate for the Apple Neural Engine). LiteRT puts the ops a delegate can handle into **partitions** that respect the graph's dependencies and replaces each with one delegate node. ExecuTorch does the same ahead of time: a backend's **partitioner** tags nodes, `to_backend` lowers each connected group of tagged nodes, and the program calls it as one `call_delegate` instruction, possibly using several backends.

**Animation: One unsupported op splits the graph into three partitions**
1. A six-op graph (hypothetical). The accelerator's delegate supports convolutions, add and fc, but not customOp.
2. The runtime groups connected supported ops: partition 1 is conv1 and conv2, partition 2 is customOp on the CPU, partition 3 is conv3, add and fc.
3. Each partition becomes one delegate node. The two boundaries each copy a tensor between accelerator and CPU memory and synchronize, which can cost more than the accelerator saves.
4. Replace customOp with supported ops (or implement it in the delegate) and the whole graph is one partition with no copies in the middle.

The docs are blunt about the cost. [LiteRT warns](https://ai.google.dev/edge/litert/performance/implementing_delegate) that each switch between a delegate and the main graph passes results through memory copies, for example GPU to CPU, which can offset the gain, and that a [GPU delegate](https://ai.google.dev/edge/litert/performance/gpu) running only part of a graph is often slower than the CPU alone because of CPU and GPU synchronization; it logs warnings such as `op code #42 cannot be handled by this delegate`. Model type matters too: a delegate that only supports 8-bit operations rejects every op of a float model, and the Core ML delegate accelerates float32 and float16 models but not full-integer ones.

Microcontrollers often have no accelerator to delegate to, so the runtime itself is the lever (newer ones add a small neural processing unit such as Arm's Ethos-U, which LiteRT for Microcontrollers reaches through one compiled custom operator, much like a phone delegate). LiteRT for Microcontrollers interprets the model from a static tensor arena. MCUNet's **TinyEngine** instead generates code for one model at compile time, which removes the interpreter's runtime metadata (2.1x less memory than CMSIS-NN and 22% faster), plans memory across the whole network instead of layer by layer, and runs depthwise convolutions **in place**. Together the paper reports 3.4x lower peak memory and 1.7 to 3.3x faster inference than TF-Lite Micro and CMSIS-NN, and code up to 4.5x smaller than TF-Lite Micro.

**Animation: Activation memory of one depthwise layer on 48x48x8 int8**
1. The depthwise layer of the lesson 1 toy network: 48 x 48 x 8 bytes = 18 KB in and 18 KB out.
2. A standard kernel holds both: 36 KB.
3. Depthwise channels are independent, so TinyEngine writes each output channel over an input channel already used, with one 2.25 KB channel buffer: 20.25 KB. The toy network's peak (54 KB, a pointwise layer) is unchanged.

Finally, measure on the device. LiteRT's `benchmark_model` tool reports average latency, initialization overhead and memory footprint, with flags such as `--use_gpu` to compare delegates, and the docs recommend benchmarking because a delegate's speedup depends on the model and the device. Warm up before timing (the first calls include initialization), report the median and a high percentile over many runs, record peak RAM and energy, and use the thread count and delegate you will ship. Benchmark rigor in general belongs to the microbenchmarking-pitfalls course; lesson 11 applies it to the lab model.

Common failure modes to check before shipping:

- **Float fallback.** Ops without integer kernels silently stay float, which breaks on integer-only targets.
- **Sensitive activations.** LiteRT reports DeepSpeech 0.5.1, Mozilla's open speech-to-text model, at 6.13% character error rate (the share of characters the transcript gets wrong) in float, 43.67% with int8 activations, and 6.52% with 16-bit activations and int8 weights (its experimental 16x8 mode).
- **Small models lose most.** MobileNets are hit harder than ResNets (larger image networks with many more weights) by the same quantization scheme, so measure rather than assume.

**Quiz:** A wake-word model meets its accuracy target in float but loses 6 points after full-integer PTQ with per-channel weights. Calibration data is representative. What should you try next?
A. Quantization-aware training, or 16-bit activations if the runtime supports them
B. Per-tensor weights instead of per-channel
C. Remove calibration and use dynamic range quantization on a microcontroller with no float unit
D. Prune the model to 90% sparsity

*Answer:* A. Quantization-aware training, or 16-bit activations if the runtime supports them. Per-channel weights and good calibration are already in place, so the remaining error likely comes from activations or from a small model's sensitivity. QAT lets the model adapt to rounding, and 16x8 mode reduces activation error. Per-tensor would be worse, and dynamic range keeps float outputs that an integer-only MCU cannot run.

**Quiz:** A model runs at 12 ms on the phone CPU. With the GPU delegate it takes 15 ms, and the log shows one `cannot be handled by this delegate` warning for an op in the middle of the network. What is the most likely cause?
A. The GPU is slower than the CPU for every op
B. The delegate quantized the model to int8
C. The warning means the op produced wrong results
D. The graph is split into GPU, CPU and GPU partitions, and the copies and synchronization at the two boundaries cost more than the GPU saves

*Answer:* D. The graph is split into GPU, CPU and GPU partitions, and the copies and synchronization at the two boundaries cost more than the GPU saves. One unsupported op in the middle creates three partitions. LiteRT documents that such split execution is often slower than running the whole network on the CPU because of CPU and GPU synchronization and memory copies. Replacing or implementing the op so the graph is one partition is the fix.

**Quiz:** You hand a float32 model to a delegate whose accelerator only runs 8-bit quantized operations. What happens?
A. The delegate rejects all its operations and the whole model runs on the CPU
B. The delegate quantizes it automatically
C. The model fails to load
D. Half the ops run on the accelerator

*Answer:* A. The delegate rejects all its operations and the whole model runs on the CPU. The LiteRT docs say exactly this: a delegate that only supports 8-bit quantized operations rejects every op of a floating-point model, which then runs entirely on the CPU. Match the model type to the delegate before measuring.

## Lesson 9: Small language models on phones: weight-only 4-bit, choosing a format

A different edge workload now runs on phones and laptops: a language model generating text. Llama 3.1 8B is 32.1 GB in fp32 and 4.9 GB at llama.cpp's Q4_K_M, and the MobileLLM paper puts phone DRAM at 6 to 12 GB. As the study-gpu-and-inference-basics course shows, each generated token reads every weight once, so decode speed is bounded by memory bandwidth divided by the bytes of weights. AWQ's analysis puts the generation stage at about 1 FLOP per byte with 16-bit weights: firmly memory-bound.

**Animation: Upper bound on decode speed when weights dominate**
1. An 8B model at a hypothetical 50 GB/s: 3.1 tokens per second at fp16 and 11.1 at 4.5 bits per weight. Simplified: ignores reads of the KV cache (the keys and values stored for earlier tokens) and compute.
2. A 1B model at the same bandwidth: 25 tokens per second at fp16, 89 at 4.5 bits. Fewer bytes per weight raise the ceiling in direct proportion.
3. A 350M model at 8 bits: 143 tokens per second. Replace B with your device's measured bandwidth; the shape of the curve is the point, not these values.

That is why on-device LLMs use **weight-only** quantization: weights are stored in 3 to 8 bits, activations stay 16-bit float, and each weight is dequantized inside the matrix multiply right before use. The integer-only path of lessons 2 to 5 suits CNNs on chips without fast float; for an LLM the prize is bytes moved, and 4-bit weights quadruple AWQ's 1 FLOP per byte to 4. To keep 4 bits accurate, weights get **group-wise** scales: one scale per block of $g$ consecutive weights in a row, commonly 32 to 128, which costs a little extra storage.

$$
\text{bits per weight} = b + \frac{16}{g}\quad\text{(one fp16 scale per group)}, \qquad 4 + \tfrac{16}{32} = 4.5, \qquad 4 + \tfrac{16}{128} = 4.125
$$
*Add another 16/g if each group also stores an fp16 zero point or minimum. This overhead is what you pay on the device's flash and RAM for the accuracy that small groups buy.*

Which 4-bit code each weight gets is decided offline, before deployment. Round-to-nearest is the baseline; **GPTQ** and **AWQ** use a small calibration set to choose codes (GPTQ) or per-channel scales (AWQ) that keep each layer's output close to the original, and llama.cpp's **importance matrix** plays a similar role for its formats. The course *LLM weight quantization: GPTQ, AWQ and GGUF* teaches the outlier problem, the math and both algorithms in depth. For deployment, the point is that these methods change which values are stored, not the storage format the device decodes: at the same bits and group size the on-device cost is essentially the same, and what you choose on the device side is the format your runtime supports and the accuracy you measure.

On laptops and phones the most common tool is **llama.cpp**. Its `llama-quantize` README describes two phases: convert the original model to the GGUF file format, then quantize it to a type such as `Q4_K_M`. Names like `Q4_K_M` are recipes that mix block formats across tensors, and an optional [importance matrix](https://github.com/ggml-org/llama.cpp/blob/master/tools/imatrix/README.md) from calibration text reduces the error at a given size. The simplest type, Q8_0, stores blocks of 32 int8 values with one fp16 scale. For a device, the useful column is size: it has to fit in the RAM the app can use, next to the KV cache. The README's table for Llama 3.1 8B:

**Animation: llama.cpp quant types for Llama 3.1 8B (bits per weight)**
1. From the llama-quantize README: F16 is 16.0 bits per weight, 14.96 GiB on disk. Q8_0 is 8.5, exactly int8 plus one fp16 scale per 32 weights.
2. Q4_K_M, a common default, is 4.89 bits per weight, 4.58 GiB. The M mix keeps a few sensitive tensors at higher precision, so the average is not a round number.
3. IQ2_XXS is 2.38 bits per weight (2.23 GiB), and the table's IQ1_S goes as low as 2.0 (1.87 GiB). Each step down trades accuracy, measured as perplexity or KL divergence against the original.

Other runtimes follow the same pattern: ONNX Runtime quantizes MatMul weights block-wise to int4 (`MatMulNBits`, with round-to-nearest, GPTQ or HQQ, half-quadratic quantization), and ExecuTorch's XNNPACK backend pairs 4-bit grouped weights with 8-bit dynamic activations for LLM linears. Architecture matters as much as bits at this size. MobileLLM (Liu et al., 2024) found deep-and-thin models beat wide-and-shallow ones under 1B parameters, and that a 512-dimension, 32k-vocabulary model spends 16M parameters on each of its input and output embeddings, together over 20% of a 125M model, so it shares them. With those choices and grouped-query attention (several query heads share one key and value head; kv-cache-compression lesson 2), it gained 2.7 and 4.3 accuracy points over prior 125M and 350M models. It also estimates 0.7 J per token for a 7B model versus 0.035 J for a 350M 8-bit model.

> **warn:** Misconception: 4-bit weights make the matrix multiply 4-bit. In weight-only schemes the activations stay 16-bit and weights are dequantized on the fly, so the gain is fewer bytes read per token. Prefill, which processes the whole prompt at once, has far higher arithmetic intensity (AWQ notes that on an RTX 4090 anything below about 165 floating-point operations per byte is memory-bound, and decode sits near 1), so it gains much less than decode.

> **key:** Two regimes: integer-only W8A8 (8-bit weights and activations) for CNNs on microcontrollers and NPUs (lessons 2 to 5), and weight-only 3 to 8-bit with group scales for memory-bound LLM decode, where you pick the format your runtime runs and measure accuracy and tokens per second on the device. Related courses: *LLM weight quantization: GPTQ, AWQ and GGUF* covers how GPTQ, AWQ and llama.cpp choose the rounding, kv-cache-compression quantizes the KV cache and lora-peft fine-tunes on a 4-bit base.

**Quiz:** A model stores int4 weights in groups of 64, each with an fp16 scale and an fp16 zero point. How many bits per weight is that?
A. 4.0
B. 4.25
C. 4.5
D. 5.0

*Answer:* C. 4.5. Each group of 64 weights carries 32 extra bits (two fp16 numbers), so 4 + 32/64 = 4.5 bits per weight. With a scale only it would be 4.25, and with groups of 32 and both numbers, 5.0.

**Quiz:** A phone measures 60 GB/s of usable memory bandwidth. Ignoring the KV cache and compute, what is the decode ceiling for a 3B-parameter model stored at 4.5 bits per weight?
A. About 10 tokens per second
B. About 36 tokens per second
C. About 53 tokens per second
D. About 120 tokens per second

*Answer:* B. About 36 tokens per second. Weights take 3 billion x 4.5 / 8 bytes = 1.69 GB, and every token reads them once, so 60 / 1.69 is about 36 tokens per second. At fp16 (6 GB) the ceiling would be 10; real speed is lower because of KV-cache reads and overheads.

**Quiz:** You move an on-device LLM from fp16 to weight-only 4-bit. Which phase should speed up the most?
A. Prefill, because it does the most arithmetic
B. Both phases equally, since every matrix multiply becomes 4-bit
C. Decode, because it is bound by reading the weights from memory
D. Neither, unless the activations are also quantized to 4 bits

*Answer:* C. Decode, because it is bound by reading the weights from memory. Weight-only schemes dequantize to 16-bit inside the multiply, so the arithmetic is unchanged. Decode reads every weight per token at about 1 FLOP per byte, so cutting bytes raises its ceiling almost in proportion; compute-bound prefill gains much less.

## Lesson 10: Lab: distill, then quantize a tiny CNN (PTQ, CLE, QAT)

Time to run the course on a real model you can train in a few minutes. The data is synthetic: 24x24 grayscale images of six stroke shapes (horizontal, vertical, two diagonals, a box and a plus) at random sizes, positions and brightness, with Gaussian noise and a random bright blob as a distractor; 8,000 training and 3,000 test images. Everything runs on CPU PyTorch with 2 threads. Every number below is **one run with fixed seeds** on this toy task, so read it for the mechanism, not as a benchmark.

```
import numpy as np, torch, torch.nn as nn, torch.nn.functional as F
torch.set_num_threads(2)
H, NCLS = 24, 6   # hline, vline, diag, anti-diag, box, plus

def draw(cls, rng):
    img = np.zeros((H, H), np.float32)
    L, a = rng.integers(6, 11), rng.uniform(0.35, 1.0)
    r, c = rng.integers(2, H - L - 1, size=2)
    if cls == 0: img[r + L // 2, c:c + L] = a
    elif cls == 1: img[r:r + L, c + L // 2] = a
    elif cls == 2: img[r + np.arange(L), c + np.arange(L)] = a
    elif cls == 3: img[r + np.arange(L), c + L - 1 - np.arange(L)] = a
    elif cls == 4:
        img[[r, r + L - 1], c:c + L] = a; img[r:r + L, [c, c + L - 1]] = a
    else: img[r + L // 2, c:c + L] = a; img[r:r + L, c + L // 2] = a
    br, bc = rng.integers(0, H - 2, size=2)            # distractor blob
    img[br:br + 2, bc:bc + 2] += rng.uniform(0.2, 0.8)
    return img + rng.normal(0, 0.25, img.shape).astype(np.float32)

def block(ci, co, k=3, s=1, g=1):
    return nn.Sequential(nn.Conv2d(ci, co, k, s, k // 2, groups=g, bias=False),
                         nn.BatchNorm2d(co), nn.ReLU())

class Student(nn.Module):          # conv, then two depthwise separable blocks
    def __init__(s, a=12, b=24, c=48):
        super().__init__()
        s.f = nn.Sequential(block(1, a), block(a, a, s=2, g=a), block(a, b, k=1),
                            block(b, b, s=2, g=b), block(b, c, k=1))
        s.fc = nn.Linear(c, NCLS)
    def forward(s, x):
        return s.fc(s.f(x).mean((2, 3)))
```
*The data generator and the MobileNet-style student: a 3x3 conv, then two depthwise plus pointwise pairs, global average pooling and a 6-way classifier. 2,406 parameters.*

The teacher is a plain 4-layer CNN with 32 to 128 channels: 130,662 parameters and about 10.8 million multiply-adds, against the student's 2,406 parameters and 168,768 multiply-adds. Distillation is recalled from its own course in one line: the student matches the teacher's temperature-softened outputs as well as the labels.

```
def kd_loss(student_logits, teacher_logits, labels, T=4.0, alpha=0.9):
    soft = F.kl_div(F.log_softmax(student_logits / T, 1),
                    F.softmax(teacher_logits / T, 1), reduction="batchmean") * T * T
    return alpha * soft + (1 - alpha) * F.cross_entropy(student_logits, labels)

# 10 epochs of Adam with a one-cycle schedule, batch 64, for teacher and students
for x, y in batches(xtr, ytr):
    with torch.no_grad():
        t = teacher(x)
    loss = kd_loss(student(x), t, y)
    opt.zero_grad(); loss.backward(); opt.step(); sched.step()
```
*The distillation loss used, with T = 4 and alpha = 0.9 (the T squared factor keeps the soft gradients at a comparable scale).*

**Animation: Test accuracy: teacher, student, distilled student**
1. With all 8,000 labels: teacher 92.87%, student 91.00%, distilled student 91.20%. A 54x smaller model loses under 2 points, and the teacher adds only 0.2, too small to tell from seed noise, which was not measured (one seed per model).
2. With only 800 labelled images (40 epochs), the soft targets matter: 80.60% without the teacher, 85.23% with it. Distillation helps most when labels are scarce.

Now quantize the distilled student. Batch norm is folded into the convolutions first (lesson 4 explains why that creates unequal channel ranges), then weights and activations are **fake-quantized**: rounded to the integer grid and immediately dequantized, so the float model sees exactly the rounding error an int8 kernel would. Activation ranges come from min-max calibration.

```
def fold(conv, bn):                 # Conv + BatchNorm into one conv with bias
    g = (bn.weight / torch.sqrt(bn.running_var + bn.eps)).detach()
    return conv.weight.detach() * g[:, None, None, None], (bn.bias - bn.running_mean * g).detach()

def qw(w, bits, per_channel):          # symmetric weights, codes in [-m, m]
    m = 2 ** (bits - 1) - 1
    s = (w.abs().amax(dim=(1, 2, 3), keepdim=True) if per_channel else w.abs().max()) / m
    return torch.clamp(torch.round(w / s), -m, m) * s

def qa(x, lo, hi):                     # asymmetric int8 activations (lesson 2)
    lo, hi = min(lo, 0.0), max(hi, 0.0)
    s = (hi - lo) / 255; z = round(-128 - lo / s)
    return (torch.clamp(torch.round(x / s) + z, -128, 127) - z) * s

# calibration: run n images through the float model and keep each tensor's min and max;
# evaluation: qa() on every layer input, qw() on every weight, float math in between
```
*Simulated quantization, the same math as lessons 2 and 4. After folding, the five conv layers have per-channel weight ranges that differ by 4.5x, 5.3x, 11.0x, 10.0x and 3.2x.*

**Animation: Weight bits and scale granularity (activations int8)**
1. At 8 bits the granularity hardly matters: 91.10% per-tensor and 91.07% per-channel against 91.20% float. The white paper reports the same for W8A8 on ImageNet models.
2. At 4 bits it does: per-tensor falls to 81.37%, per-channel keeps 88.73%. A 15-level grid (codes -7 to 7) cannot absorb an 11x range spread.

**Predict:** Activation ranges are calibrated by running n training images through the model and keeping each tensor's min and max. Predict what happens to W8 per-channel accuracy as n goes from 1 to 1,024.

*Answer:* Three random draws per size: with n = 1 the results are 91.53%, 90.27% and 87.73%, so one image can be lucky or can miss the range badly. From n = 16 on, every draw lands between 90.97% and 91.43%. Meanwhile the measured range of the final pooled features keeps widening, from a maximum of 1.24 with one image to 4.36 with 1,024, because more images give min-max more chances to see an extreme value. On this model wider ranges did not hurt, but with a rare outlier they would (lesson 2): that is when percentile or entropy calibration pays. The LiteRT docs suggest roughly 100 to 500 samples, and the white paper says 500 to 1,000 unlabeled images usually suffice for its pipeline.

4-bit per-tensor lost 10 points, so apply lesson 5's workflow. The per-layer check (its first figure) blamed the first conv and the first pointwise layer. Then try the repairs, each measured on the same test set: CLE with an iterative pass over all four consecutive conv pairs, empirical bias correction from 256 calibration images, both together, and finally quantization-aware training.

**Animation: Repairing 4-bit per-tensor weights (activations int8)**
1. Baseline: 81.37%. Equalizing only the two depthwise-pointwise pairs made it worse, 66.97%: the first pointwise layer alone at 4 bits fell from 86.97% to 76.30%.
2. Equalizing the whole chain brings every layer's channel spread to 1.5x to 2.1x and accuracy to 86.40%. Bias correction alone scored 2 points lower in this run (79.37%, one calibration set).
3. CLE plus bias correction: 89.07%, level with per-channel scales (88.73%); the 0.3-point gap is inside the 0.46-point spread from calibration draws alone. On MobileNetV2 the white paper found CLE ahead. No labels used.
4. QAT from the plain 4-bit model, with labels: 87.13%, 89.60% and 89.43% after epochs 1 to 3. It closes most of the gap, at the cost of a training run.

```
def ste(x, xq):                     # straight-through estimator (lesson 4)
    return x + (xq - x).detach()       # forward: quantized value; backward: identity

params = [p for L in layers for p in (L["w"], L["b"])] + [fc_w, fc_b]
for p in params: p.requires_grad_(True)
opt = torch.optim.Adam(params, lr=5e-4)
for epoch in range(3):
    for x, y in batches(xtr, ytr):
        for i, L in enumerate(layers):
            x = ste(x, qa(x, *ranges[i]))                      # frozen calibrated ranges
            w = ste(L["w"], qw(L["w"], bits=4, per_channel=False))
            x = F.relu(F.conv2d(x, w, L["b"], L["stride"], L["pad"], 1, L["groups"]))
        x = x.mean((2, 3))
        x = ste(x, qa(x, *ranges[len(layers)]))
        loss = F.cross_entropy(F.linear(x, ste(fc_w, qw4_2d(fc_w)), fc_b), y)
        opt.zero_grad(); loss.backward(); opt.step()
```
*Quantization-aware training on the folded model: fake quantization in the forward pass, straight-through gradients in the backward pass. Simplified: BN stays folded during QAT; qw4_2d is qw for the 2-D fc weight.*

> **tip:** Reproduce it with 2 CPU threads: the teacher and four students train in about 3 minutes, the quantization runs in under 1. One seed per model was run, so seed noise is unknown; three calibration draws alone moved W8 accuracy by up to 0.46 points from n = 16 on. The 0.2-point distillation gain cannot be told from noise. The 4.6-point gain with 800 labels and the 10-point 4-bit drop are far above 0.46, but 800-image training may vary more by seed; only repeated seeds would confirm them.

**Quiz:** In the lab, per-channel weight scales made no difference at 8 bits but were worth 7.4 points at 4 bits. Why?
A. Per-channel scales only work with 4-bit kernels
B. Calibration was better in the 4-bit runs
C. With 255 levels (codes -127 to 127) even the smallest-range channel keeps enough steps under one shared scale; with 15 levels it is crushed onto a few codes
D. The 8-bit result was measured with float activations

*Answer:* C. With 255 levels (codes -127 to 127) even the smallest-range channel keeps enough steps under one shared scale; with 15 levels it is crushed onto a few codes. Channel ranges differed by up to 11x. At 8 bits the smallest channel still gets about 127/11, roughly 11 levels per side, which is enough for this model; at 4 bits it gets about 7/11, less than one level, so its weights round to -1, 0 or 1.

**Quiz:** Equalizing only some conv pairs made 4-bit accuracy drop from 81.4% to 67.0%, while equalizing all pairs raised it to 86.4%. What is the best explanation?
A. Partial equalization moved the range imbalance into the output channels of the first pointwise layer, which no pair equalized
B. CLE changed the float function
C. CLE always hurts depthwise layers
D. The calibration set was too small

*Answer:* A. Partial equalization moved the range imbalance into the output channels of the first pointwise layer, which no pair equalized. The float accuracy after CLE was unchanged (91.20%), so the function is the same. Scaling a layer's input columns changes its output-channel ranges too, so a layer left out of the chain can end up more unequal than before. The white paper equalizes every consecutive pair, iterating until the ranges settle.

## Lesson 11: Lab: prune, time on a CPU, and check a microcontroller budget

Same distilled student, three more questions: how much can it be pruned, what do size and latency look like on a real CPU, and would it fit a microcontroller? Pruning is applied per layer to every conv and the classifier, followed by a 2-epoch fine-tune with the masks held fixed.

```
def magnitude_masks(model, p):        # per-layer threshold, every conv and the fc
    masks = []
    for m in model.modules():
        if isinstance(m, (nn.Conv2d, nn.Linear)):
            w = m.weight.detach().abs()
            k = int(round(p * w.numel()))
            thr = w.flatten().kthvalue(k).values if k else -1.0
            masks.append((w > thr).float())
    return masks

def prune_channels_l1(conv_weight, keep_frac):     # Li et al.: rank filters by L1 norm
    score = conv_weight.abs().sum(dim=(1, 2, 3))
    n = int(round(keep_frac * len(score)))
    return score.argsort(descending=True)[:n].sort().values   # indices of filters to keep

# fine-tune 2 epochs with Adam (lr 1e-3), re-applying the masks after every step;
# for channel pruning, copy the kept filters, their BN entries, the matching depthwise
# channels and the next layer's input columns into a narrower Student(12, b, c)
```
*Unstructured magnitude masks, and L1-norm filter selection for channel pruning (lesson 7).*

**Animation: Accuracy versus unstructured sparsity (2,406-parameter student)**
1. Without fine-tuning: 91.20% dense, 84.47% at 30% zeros, then 30.70% at 50%. Chance is 16.7% for six classes.
2. After a 2-epoch fine-tune (the dense model, fine-tuned the same way, rises to 91.60%): 91.07% at 30%, 88.40% at 50%, 55.27% at 70% and chance level from 90%. Each number is one run.

This is far from the 9x and 13x of Deep Compression (lesson 7), and the reason is redundancy. AlexNet and VGG-16 have tens of millions of weights, mostly in fully connected layers; this student has 2,406, and its first conv has only 108. A model already sized to the task by distillation has little to give, which is one reason edge pipelines prefer choosing a small architecture over pruning a big one.

**Animation: Channel pruning of the two pointwise layers, then 2-epoch fine-tune**
1. Removing the lowest-L1 filters before fine-tuning: 50.00%, 47.13% and 19.33%. Structured cuts remove more at once than scattered zeros.
2. After fine-tuning (dense: 91.60%): 90.53% with 1,656 parameters, 86.83% with 1,050 and 76.67% with 588. Multiply-adds fall from 168,768 to 138,240, 112,896 and 92,736.

Size on disk, measured with `torch.save` and zlib:

- The fp32 student has 2,406 parameters, 9,624 bytes of raw floats, but its `torch.save` file is 20,227 bytes: the container's metadata outweighs the weights at this size. The teacher's file is 533,013 bytes.
- 80% unstructured zeros leave the `torch.save` file at exactly 20,227 bytes, as LiteRT warns. Compressed with zlib, the conv and fc weights shrink from 8,640 bytes to 8,056 dense and 2,529 pruned: pruned models only compress better.
- The real int8 model (torch.ao eager mode with qnnpack, PyTorch's int8 CPU kernels for mobile, per-tensor) saves to 11,285 bytes and scores 91.23%, against 91.20% in float: one test image apart.

```
import time, numpy as np
torch.set_num_threads(1)
def latency_us(model, x, n=2000, warm=100):
    model.eval()
    with torch.inference_mode():
        for _ in range(warm):               # warm-up: allocation, caches, kernel selection
            model(x)
        ts = []
        for _ in range(n):
            t = time.perf_counter_ns(); model(x); ts.append(time.perf_counter_ns() - t)
    ts = np.array(ts) / 1e3
    return np.percentile(ts, [50, 90, 99])

# real int8 for comparison: torch.ao eager mode with the qnnpack engine
import torch.ao.quantization as tq
torch.backends.quantized.engine = "qnnpack"
qm = QStudent(student).eval()                 # QuantStub, the same layers, DeQuantStub
for blk in qm.f: tq.fuse_modules(blk, ["0", "1", "2"], inplace=True)   # conv+bn+relu
qm.qconfig = tq.get_default_qconfig("qnnpack")                      # per-tensor
tq.prepare(qm, inplace=True); qm(xtr[-256:]); tq.convert(qm, inplace=True)
```
*Batch-1 latency with warm-up and percentiles, and the real int8 conversion. Recent PyTorch prints a deprecation notice for torch.ao eager quantization and points to torchao, which ExecuTorch uses (lesson 8).*

**Animation: Median batch-1 latency, 1 thread, one run on a laptop CPU**
1. One run in PyTorch eager mode, so per-call framework overhead is included: 100 warm-up calls, then 2,000 timed calls. The teacher does 64x the student's multiply-adds but takes only 1.7x as long: 187.3 versus 109.5 microseconds.
2. 80% unstructured zeros: 109.4 microseconds, no change, because dense kernels multiply the zeros. Removing half the pointwise channels: 91.6.
3. Real int8: 102.7 microseconds, 6% below fp32 in this one run, a gap too small to call without repeated runs. p99 stayed within 25 microseconds of the median for every model. At this size per-call framework overhead, not arithmetic, sets the time.

Two lessons from the timing. First, latency is not proportional to multiply-adds for small models: Python and operator dispatch cost microseconds per layer whatever the layer computes, which is why the 64x larger teacher is only 1.7x slower and int8 barely helps here; on a microcontroller with no framework and an int8 kernel library the picture differs, which is why lesson 8 insists on measuring on the target. Second, each number is a single run: the warm-up and percentiles describe the spread inside that run, but run-to-run variation was never measured, so a gap as small as int8's 6% may be noise. Comparing two configurations properly needs repeated runs and the statistics of microbenchmarking-pitfalls (its lesson 6).

**Animation: MCU budget of the student, int8 (bytes)**
1. Lesson 1's rule: each operator needs its input plus output alive. The first conv reads 24 x 24 x 1 and writes 24 x 24 x 12 bytes: 7,488.
2. The peak is the first depthwise layer, 6,912 bytes in and 1,728 out: 8,640 bytes of SRAM, before the arena's alignment and scratch buffers.
3. Flash holds 2,160 bytes of int8 weights plus 504 bytes of int32 biases. The teacher needs 130,080 bytes of weights but a peak of only 27,648 bytes: weights grew 60x, peak SRAM 3.2x.

Against lesson 1's quiz target, 256 KB of flash and 64 KB of SRAM, both models fit: the student uses about 1% of the flash and 13% of the SRAM, the teacher about half the flash and 42% of the SRAM. Against MCUNet's STM32F746 (320 kB SRAM, 1 MB flash) there is room for a much larger student. The point of computing it is that the two budgets scale differently: widening layers grows weights quadratically in channels, while peak SRAM follows the largest feature map, which is set by resolution and the early layers.

```
# Shown as the ONNX and ONNX Runtime docs describe it; this step was not
# executed in the lab, so no file size is reported for it.
import torch
torch.onnx.export(student.eval(), (torch.zeros(1, 1, 24, 24),), "student.onnx", dynamo=False)
# Static int8 with ONNX Runtime, QDQ format (lesson 8):
from onnxruntime.quantization import quantize_static, QuantFormat, QuantType
quantize_static("student.onnx", "student.int8.onnx", calibration_reader,
                quant_format=QuantFormat.QDQ, per_channel=True,
                activation_type=QuantType.QInt8, weight_type=QuantType.QInt8)
```
*Exporting to ONNX and quantizing to QDQ with ONNX Runtime, as the docs describe. This step was not executed in the lab, so no file size or accuracy is reported for it.*

> **key:** Order of operations for edge models: pick an efficient architecture and distill into it, quantize to int8 with per-channel weights, try equalization, bias correction or AdaRound before QAT if accuracy drops, prune channels only when your runtime benefits, and verify accuracy, latency and peak RAM on the actual device.

**Quiz:** In the lab, 80% unstructured pruning left latency unchanged while removing 50% of the pointwise channels cut it from 109.5 to 91.6 microseconds. Which change would make the unstructured model faster?
A. Pruning to 95% instead
B. Saving it with torch.save compression
C. Quantizing it to int8
D. Running it on a kernel or accelerator that skips zeros, or converting the sparsity into removed channels

*Answer:* D. Running it on a kernel or accelerator that skips zeros, or converting the sparsity into removed channels. Dense kernels do every multiply whatever the values, so more zeros change nothing. Speed needs a sparse kernel, hardware such as 2:4 Sparse Tensor Cores, or structure that makes the dense layer smaller.

**Quiz:** The teacher has 60x the student's int8 weight bytes but only 3.2x its peak activation bytes. On a chip with ample flash but 16 KB of SRAM, which model runs?
A. Both, since SRAM only stores weights
B. Only the student: its 8,640-byte peak fits, while the teacher's 27,648-byte peak does not
C. Only the teacher, because more weights mean fewer activations
D. Neither, since int8 needs 32 KB of SRAM

*Answer:* B. Only the student: its 8,640-byte peak fits, while the teacher's 27,648-byte peak does not. Weights sit in flash, activations in SRAM. The student's peak of 8,640 bytes fits in 16 KB (with some headroom for the arena's overhead); the teacher's 27,648 bytes does not, no matter how much flash is available.

## Sources

- [Jacob et al.: Quantization and Training of NNs for Efficient Integer-Arithmetic-Only Inference (2017)](https://arxiv.org/abs/1712.05877)
- [Krishnamoorthi: Quantizing deep convolutional networks for efficient inference, a whitepaper (2018)](https://arxiv.org/abs/1806.08342)
- [Sandler et al.: MobileNetV2, Inverted Residuals and Linear Bottlenecks (2018)](https://arxiv.org/abs/1801.04381)
- [David et al.: TensorFlow Lite Micro, Embedded Machine Learning on TinyML Systems (2020)](https://arxiv.org/abs/2010.08678)
- [Han, Mao, Dally: Deep Compression (2015)](https://arxiv.org/abs/1510.00149)
- [Hinton, Vinyals, Dean: Distilling the Knowledge in a Neural Network (2015)](https://arxiv.org/abs/1503.02531)
- [LiteRT: Post-training quantization](https://ai.google.dev/edge/litert/models/post_training_quantization)
- [LiteRT: Model optimization](https://ai.google.dev/edge/litert/models/model_optimization)
- [LiteRT for Microcontrollers overview](https://ai.google.dev/edge/litert/microcontrollers/overview)
- [ONNX Runtime: Quantize ONNX models](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html)
- [ExecuTorch: Quantization overview](https://docs.pytorch.org/executorch/stable/quantization-overview.html)
- [Nagel et al.: A White Paper on Neural Network Quantization (2021)](https://arxiv.org/abs/2106.08295)
- [Nagel et al.: Data-Free Quantization Through Weight Equalization and Bias Correction (2019)](https://arxiv.org/abs/1906.04721)
- [Nagel et al.: Up or Down? Adaptive Rounding for Post-Training Quantization (2020)](https://arxiv.org/abs/2004.10568)
- [Li et al.: Pruning Filters for Efficient ConvNets (2016)](https://arxiv.org/abs/1608.08710)
- [Mishra et al.: Accelerating Sparse Deep Neural Networks (2021)](https://arxiv.org/abs/2104.08378)
- [Frankle, Carbin: The Lottery Ticket Hypothesis (2018)](https://arxiv.org/abs/1803.03635)
- [Lin et al.: MCUNet, Tiny Deep Learning on IoT Devices (2020)](https://arxiv.org/abs/2007.10319)
- [LiteRT: Delegates](https://ai.google.dev/edge/litert/performance/delegates)
- [ExecuTorch: Backends and delegates, partitioner](https://docs.pytorch.org/executorch/stable/compiler-delegate-and-partitioner.html)
- [Frantar et al.: GPTQ, Accurate Post-Training Quantization for Generative Pre-trained Transformers (2022)](https://arxiv.org/abs/2210.17323)
- [Lin et al.: AWQ, Activation-aware Weight Quantization for LLM Compression and Acceleration (2023)](https://arxiv.org/abs/2306.00978)
- [llama.cpp: llama-quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
- [Liu et al.: MobileLLM, Optimizing Sub-billion Parameter Language Models for On-Device Use Cases (2024)](https://arxiv.org/abs/2402.14905)
