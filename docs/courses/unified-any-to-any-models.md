# Unified multimodal models: one transformer that reads and draws

How Chameleon, Emu3, Transfusion, Show-o, Janus and BAGEL put text and images in one sequence: discrete vs continuous images, autoregressive vs diffusion heads, encoders, masks and evaluation.

Applied AI · Advanced · 6 lessons · about 82 minutes · https://devdump.katkode.com/courses/unified-any-to-any-models

Why it matters: Unified models run a GPT over visual tokens, often with a diffusion head.

Prerequisites: [Visual tokenizers: turning images into discrete tokens](https://devdump.katkode.com/courses/visual-tokenizers.md), [Flow matching and rectified flow](https://devdump.katkode.com/courses/flow-matching-rectified-flow.md), [Build a GPT from scratch](https://devdump.katkode.com/courses/study-build-a-gpt-from-scratch.md)

## What you will learn

- Compute how many sequence positions an image takes for a given resolution and tokenizer downsampling
- Explain why early-fusion training diverges and how QK-Norm, z-loss and norm reordering fix it
- Build a causal and a Transfusion-style attention mask for a mixed sequence and explain when each is legal
- Combine a next-token loss and a diffusion loss with a weight lambda and interpret the result
- Compare shared vs decoupled encoders and read GenEval and understanding results fairly

## Lesson 1: Why one transformer should both read and draw images

Most multimodal systems are two specialists glued together. A **vision-language model** (VLM) such as LLaVA (Large Language and Vision Assistant) puts a vision encoder in front of an LLM: it can *read* an image and answer in text, but it cannot output pixels. A text-to-image **diffusion model** can *draw*, but it cannot hold a conversation or explain what it drew.

The obvious fix is a pipeline: the LLM writes a prompt string and calls a separate image generator as a tool. That works, but everything the generator knows about the conversation has to squeeze through a short text prompt. It cannot see the earlier images in the chat, and the LLM never sees the generator's internal state. A **unified multimodal model** removes the seam: one transformer reads and writes text and images in a single interleaved sequence, so an image can be generated in the middle of a paragraph and then discussed in the next sentence.

**Animation: From glued specialists to one sequence model**
1. A vision-language model: image features flow into the LLM, and only text comes out. It can describe a picture but never produce one.
2. Add a separate generator as a tool. The only link is a short prompt string, so the generator sees none of the earlier images or conversation detail.
3. Unified model: a single transformer consumes and emits both modalities in one sequence and one context. Every design in this course is a different way to build this box.

Three prerequisites carry the whole course. From **building a GPT**: a decoder-only transformer with a causal mask, trained by next-token cross-entropy. From **visual tokenizers**: an encoder that shrinks an image by a downsampling factor $f$ into a grid of latents, either discrete codebook ids (VQ, vector quantization: each latent vector is replaced by the id of its nearest entry in a learned table of vectors, the codebook) or continuous vectors (a VAE). From **flow matching**: a network trained with a mean squared error to turn noise into data over several steps.

The first design question is cost. A tokenizer with downsampling $f$ turns an $H \times W$ image into $(H/f)(W/f)$ positions. With $f = 16$, a $256 \times 256$ image becomes a $16 \times 16$ grid: **256 tokens**, plus a begin-of-image (BOI) and end-of-image (EOI) marker, so 258 positions. Chameleon's tokenizer maps $512 \times 512$ to 1024 tokens (also $f = 16$); Emu3's maps $512 \times 512$ to 4096 tokens ($f = 8$).

$$
N_{\text{img}} = \frac{H}{f} \cdot \frac{W}{f}, \qquad \frac{256}{16} \cdot \frac{256}{16} = 16 \cdot 16 = 256
$$
*Image positions in the sequence for a tokenizer with spatial downsampling f (markers not counted).*

**Animation: Image tokens vs resolution**
1. At f = 16 the curve passes through the toy (256 px, 256 tokens), Janus's 384 px generation grid (576 tokens) and Chameleon (512 px, 1024 tokens).
2. At f = 8 every image costs 4x more tokens: Emu3's 512 px image is 4096 tokens. Doubling the side length always quadruples the count.
3. At f = 32 a 512 px image is only 256 tokens, but each token must now summarize a 32 x 32 pixel patch, so reconstructions lose detail.

> **key:** An image is not one token. It is hundreds to thousands of positions in the same context window as the text, and that count grows with the square of the resolution. Every unified design is constrained by this budget.

**Quiz:** A tokenizer downsamples by 16 in each direction. How many image positions does a 512 x 512 image take, not counting BOI and EOI?
A. 256
B. 1024
C. 4096
D. 32

*Answer:* B. 1024. 512 / 16 = 32 per side, and 32 x 32 = 1024. This matches Chameleon, whose tokenizer turns a 512 x 512 image into 1024 tokens. 32 is only one side; 4096 is what an f = 8 tokenizer gives.

**Quiz:** Why does a unified model beat an LLM that calls a separate image generator through a text prompt, for a request like "make the dog in the previous picture wear a hat"?
A. The unified model has more parameters in total
B. Diffusion models cannot generate dogs
C. The generator only sees the prompt string, not the earlier image, while a unified model attends to the earlier image tokens directly
D. Tool calls are not allowed during generation

*Answer:* C. The generator only sees the prompt string, not the earlier image, while a unified model attends to the earlier image tokens directly. The bottleneck is information, not size. In a pipeline the generator conditions only on what fits in the prompt. In a unified model the earlier image is part of the same context, so the new image can attend to it.

## Lesson 2: Everything is a token: Chameleon and Emu3

The simplest unified model treats an image exactly like text. A VQ tokenizer turns the image into a grid of codebook ids, the ids are read in raster order (left to right, top to bottom), and they are dropped into the same sequence as the text tokens. One vocabulary, one embedding table, one transformer, one loss: next-token cross-entropy over every position. Chameleon (Meta FAIR, 2024) calls this **early fusion**, because the modalities are mixed from the first layer instead of being encoded separately and fused late.

Chameleon's image tokenizer encodes a $512 \times 512$ image into 1024 tokens from a codebook of 8192 entries. Its text vocabulary, built by byte-pair encoding (which makes tokens by repeatedly merging the most frequent adjacent pair of symbols), has 65,536 entries, and that number *includes* the 8192 image codes. So generating an image is literally sampling 1024 more tokens, just from a different slice of the vocabulary. Emu3 (BAAI, 2024) pushes the same idea to video: its tokenizer turns a $512 \times 512$ image (or a 4-frame clip) into 4096 tokens from a 32,768-entry codebook, and the paper's title states the thesis: next-token prediction is all you need.

**Animation: A mixed sequence in one shared vocabulary**
1. Toy sequence: 5 text tokens and a 2 x 2 image (4 codebook ids) wrapped in BOI and EOI markers. Simplified: a real 256 px image at f = 16 has 256 image tokens, not 4.
2. Early fusion: every position, text or image, goes through the same embedding table and transformer. Image ids are just a reserved range of the vocabulary.
3. Training is plain next-token prediction. The output at position 4 (p1) is scored on predicting p2, exactly as the output at 'a' is scored on predicting 'red'.
4. Generation: once the model samples BOI, it samples image ids one at a time (4 here, 1024 for Chameleon at 512 px), then EOI, then text again. The VQ decoder turns ids back into pixels.

The price of discreteness is information. Each Chameleon image token is one of 8192 codes, which is $\log_2 8192 = 13$ bits. 1024 tokens x 13 bits = 13,312 bits, about 1.7 KB, to describe an image whose raw RGB bytes take 786,432 bytes, a ratio of about 473 to 1. The Chameleon paper itself names the weakness: its tokenizer struggles to reconstruct images with a lot of text, which caps the model on tasks that need optical character recognition, reading the text inside an image.

$$
\underbrace{1024}_{\text{tokens}} \times \underbrace{\log_2 8192}_{13\ \text{bits}} = 13{,}312\ \text{bits} \approx 1.7\ \text{KB} \quad \text{vs} \quad 512 \cdot 512 \cdot 3 = 786{,}432\ \text{bytes}
$$
*Upper bound on the information in one Chameleon image, compared with the raw pixels (a JPEG of the same image is still tens of kilobytes, so raw bytes exaggerate the gap).*

Training was not easy. Chameleon reports that with all weights shared, each modality tries to "compete" by slowly growing its norms (the norm is the length of a vector, here the size of the activations and logits each modality produces). Softmax ignores a constant shift, $\mathrm{softmax}(z) = \mathrm{softmax}(z + c)$, so nothing in the loss stops logits from drifting upward until they leave bf16's useful range and training diverges. The format bf16 (brain floating point 16) is the 16-bit number format used to train large models: 1 sign bit, 8 exponent bits and only 7 mantissa bits, so it spans the same range as 32-bit floats but keeps only about 2 to 3 significant decimal digits; between 64 and 128, neighbouring bf16 values are already 0.5 apart. Ablations (training runs with one ingredient removed to test what it does) *without* image generation did not diverge.

To see the drift, name the softmax's normalizer. For logits $z_1, \dots, z_V$, softmax divides each $e^{z_i}$ by $Z = \sum_j e^{z_j}$. Adding $c$ to every logit multiplies every $e^{z_i}$ and $Z$ by the same $e^c$, so the probabilities do not change, but $\log Z$ grows by exactly $c$. That makes $\log Z$ a gauge of the drift the loss cannot see, and the **z-loss** below penalizes it directly.

**Animation: Softmax cannot see a logit shift, z-loss can**
1. Logits (2, 1, 0) give probabilities 0.665, 0.245, 0.090. Here log Z = 2.408 and the z-loss term 1e-5 (log Z)^2 is about 0.00006.
2. Shift every logit by 100: (102, 101, 100). The probabilities are identical, so cross-entropy is identical. But log Z = 102.408 and the z-loss is about 0.105, so the drift is now penalized.

Chameleon's fixes, all from its stability section:

- **QK-Norm**: a layer norm on queries and keys inside attention, which bounds the input to the attention softmax. Without it, Chameleon-7B diverged after about 20% of an epoch.
- **z-loss**: add $10^{-5} \log^2 Z$ to the loss, where $Z$ is the output softmax's normalizer. This targets the final softmax, which QK-Norm does not touch.
- **Dropout** 0.1 for the 7B model, and for the 34B model a **reordered norm** (the Swin Transformer V2 placement, normalizing each block's output before the residual add) to bound the feed-forward block's growth.

> **tip:** Chameleon found that uncontrolled growth of the last layer's output norm predicted a divergence that could appear 20 to 30% into training. Monitor output norms, not just the loss curve.

> **warn:** Misconception: "sharing a vocabulary makes images and text equally easy to model." Image tokens have very different entropy (the average surprise of the next token, $-\sum p \log p$: high when many tokens are about equally likely) from text tokens, and the paper attributes the instability exactly to modalities of different entropy sharing one softmax.

**Quiz:** Chameleon-7B diverged without QK-Norm, and an ablation without image generation did not diverge. Which explanation does the paper give?
A. Sharing all weights across modalities of different entropy lets norms grow, and softmax's shift invariance means the loss does not resist it
B. Image tokens have a larger vocabulary than text tokens
C. The VQ decoder sends exploding gradients back into the transformer
D. Images are longer than text, so the learning rate is too high

*Answer:* A. Sharing all weights across modalities of different entropy lets norms grow, and softmax's shift invariance means the loss does not resist it. Softmax(z) = softmax(z + c), so a uniform growth in logits costs nothing in cross-entropy, and with modalities competing the norms creep up until bf16 runs out of precision and training diverges. QK-Norm and z-loss add the missing resistance. The tokenizer is frozen, so it sends no gradients.

**Quiz:** A product team wants a Chameleon-style model to read dense receipts and screenshots. What is the main risk the Chameleon paper itself points to?
A. Next-token prediction cannot model 2D layouts at all
B. The model cannot attend from text to image tokens
C. The vocabulary has no room for more image codes
D. The discrete tokenizer reconstructs text-heavy images poorly, which upper-bounds OCR quality

*Answer:* D. The discrete tokenizer reconstructs text-heavy images poorly, which upper-bounds OCR quality. With 13 bits per token and 1024 tokens per 512 px image, fine glyph detail is the first thing lost. The paper calls this a core weakness that bounds OCR-heavy tasks. Separate understanding encoders (lesson 5) are one answer.

## Lesson 3: Attention masks for mixed text and image sequences

A GPT uses a **causal mask**: position $i$ may attend to positions $j \le i$. That is required for text, because at generation time token $i+1$ does not exist yet. But an image has no natural left-to-right order. Raster order is a convention, and under a causal mask the top-left patch never sees the bottom-right one.

Transfusion (Meta, Zhou et al., 2024) keeps causal attention for every element but adds **bidirectional attention within each image**: every patch of an image may attend to every other patch of the same image, while still only seeing text and images that came *before* it. This is safe because, as the next lesson shows, Transfusion generates all patches of an image together, so no patch depends on a patch that does not exist yet.

**Predict:** Take the toy sequence: a, red, cube, BOI, p1, p2, p3, p4, EOI, on, sand (11 positions). A causal mask allows 66 query-key pairs. How many pairs does the Transfusion mask allow?

*Answer:* **72.** The causal mask allows $1 + 2 + \dots + 11 = 66$ pairs. Bidirectional attention inside the image adds the pairs where an earlier patch looks at a later one: (p1,p2), (p1,p3), (p1,p4), (p2,p3), (p2,p4), (p3,p4), which is $\binom{4}{2} = 6$. Nothing else changes: text before the image still cannot see it, and text after it sees everything.

**Animation: Causal mask vs Transfusion mask (rows attend to columns)**
1. Causal mask: 66 allowed pairs (1 = may attend). Row p1 sees only a, red, cube, BOI and itself: 5 keys. The first patch is drawn without knowing anything about the other three.
2. Under the causal mask the patches see 5, 6, 7 and 8 keys. Information only flows from earlier patches to later ones, an arbitrary raster order imposed on a 2D grid.
3. Transfusion mask: the 4 x 4 image block is fully open. The 6 highlighted cells are new, giving 72 allowed pairs. Every patch now sees all 8 keys: the text, BOI and all four patches.
4. Rows before the image are unchanged: 'cube' still cannot see any patch. Rows after the image ('on', 'sand') see all of it, so text can describe the image it follows.
5. Show-o's omni-attention gives this same pattern for text-to-image: causal text, full attention among image tokens. Chameleon, Emu3 and Janus keep the plain causal mask throughout.

Three scores appear in the result below. **COCO** (Microsoft Common Objects in Context, Lin et al., 2014) is a dataset of everyday photos, each with five human-written captions. **FID** (Frechet Inception Distance, from the visual tokenizers course) passes real and generated images through the Inception-v3 classifier, fits a Gaussian (mean and covariance) to each set of feature vectors and measures the distance between the two Gaussians, so lower means the generated images look statistically more like real ones; Transfusion's headline results use 30,000 COCO captions, and its ablations, like the one below, use 5,000. **CIDEr** (Consensus-based Image Description Evaluation, Vedantam et al., 2015) scores a generated caption by how many of its word sequences of length 1 to 4 also appear in the human captions, weighting rare, informative words more. **Perplexity** is $e$ to the power of the average next-token cross-entropy: a perplexity of 3 means the model is as unsure as if it picked among 3 equally likely tokens.

Transfusion turns each image patch into a transformer input with a **patch layer**: either one linear layer, or the down blocks of a **U-Net** (a convolutional network shaped like a U that shrinks the image step by step, then grows it back, with skip connections between matching sizes; it is the standard backbone of image diffusion models), with the matching up blocks turning outputs back into patches. Does the mask matter? Transfusion's ablation on a 0.76B model with linear patch layers says yes: switching from causal to intra-image bidirectional attention dropped COCO FID (lower is better) from **61.3 to 20.3** and raised the captioning score CIDEr (higher is better) from 12.7 to 16.0, with text perplexity unchanged. With U-Net patch layers the gap mostly vanished (16.8 vs 16.7 FID), because the U-Net blocks already mix information across the whole image regardless of the transformer's mask.

Masks get richer when a model keeps several copies of an image. BAGEL (ByteDance Seed, 2025) feeds each training image as noised VAE tokens (for the generation loss), clean VAE tokens and ViT tokens (for conditioning; a vision transformer, ViT, cuts an image into patches and runs a transformer over them to produce meaning-rich features). Its **generalized causal attention** lets later tokens attend to the clean and ViT copies of earlier images but never to the noised copy, and inside each split text stays causal while vision tokens are bidirectional.

> **key:** The rule that keeps any mask honest: a position may only attend to what will exist when it is generated. Bidirectional attention inside an image is legal whenever the whole image exists at once: always for an input image, and for a generated one only when it is produced together, as in diffusion, flow or masked prediction. Under token-by-token generation it would leak the answer.

**Quiz:** A colleague changes the mask so the text token 'cube' (before BOI) can attend to p1 to p4 during training. What goes wrong?
A. Nothing, more attention is always better
B. Information leaks: training uses image content that will not exist when 'cube' is generated, so train and inference disagree
C. The model runs out of memory
D. The image patches can no longer see the text

*Answer:* B. Information leaks: training uses image content that will not exist when 'cube' is generated, so train and inference disagree. At inference the caption comes before the image, so when 'cube' is produced there are no patches yet. A mask that lets 'cube' read them teaches the model to rely on information it will never have. The fix is to keep the rows before BOI strictly causal.

**Quiz:** Why can Transfusion open up attention inside an image it is generating, when Chameleon cannot?
A. Transfusion uses a larger context window
B. Chameleon images are smaller
C. Transfusion denoises all patches of an image at once, so every patch exists at every step, whereas Chameleon emits patches one by one
D. Transfusion has no text tokens inside images

*Answer:* C. Transfusion denoises all patches of an image at once, so every patch exists at every step, whereas Chameleon emits patches one by one. In a diffusion step all n patches (noisy versions of them) are in the sequence simultaneously, so a patch attending to a later patch reads something real. In token-by-token generation a later patch has not been sampled yet, so letting an earlier one see it during training would be a leak.

## Lesson 4: Continuous images: one transformer, two losses

Lesson 2 paid for discreteness with 13 bits per token. Transfusion keeps images **continuous**: its autoencoder is still lossy, but its latents are vectors of real numbers, not 13-bit ids. An 86M-parameter VAE turns a $256 \times 256$ image into a $32 \times 32 \times 8$ latent (each 8-dim latent pixel stands for an $8 \times 8$ pixel patch). The latent is cut into $2 \times 2$ patches, giving $16 \times 16 = 256$ patch vectors, each projected into the transformer by a linear layer or U-Net down blocks. Patch sizes of 1, 2, 4 or 8 latent pixels give 1024, 256, 64 or 16 positions per image: larger patches mean fewer positions.

Training adds noise to the whole latent, then the same transformer predicts that noise at the image's patch positions. The recipe is DDPM (denoising diffusion probabilistic models, Ho et al., 2020): pick a random timestep $t$ between 1 and 1000, draw Gaussian noise $\epsilon$, and mix $x_t = \sqrt{\bar\alpha_t}\, x_0 + \sqrt{1 - \bar\alpha_t}\, \epsilon$, where $x_0$ is the clean latent and $\bar\alpha_t$ is set by a fixed **noise schedule** (Transfusion uses a cosine one) that falls from almost 1 at $t = 1$ (nearly clean) to almost 0 at $t = 1000$ (nearly pure noise). The network sees $x_t$ and $t$ and predicts $\epsilon$. Text positions get the usual next-token cross-entropy; image patches get the DDPM loss (mean squared error between true and predicted noise), computed once per image. The two are added, with a weight lambda on the image term:

$$
\mathcal{L}_{\text{Transfusion}} = \mathcal{L}_{\text{LM}} + \lambda \cdot \mathcal{L}_{\text{DDPM}}, \qquad \lambda = 5
$$
*Transfusion's objective. The paper sets lambda to 5 after preliminary experiments and leaves tuning to future work. No loss is computed at the BOI position.*

**Worked example.** Take the toy sequence. Say the model gives the correct next text token probabilities 0.40, 0.25, 0.60, 0.50 and 0.30 at the five text predictions. Cross-entropies are $-\ln p$: 0.916, 1.386, 0.511, 0.693, 1.204, so $\mathcal{L}_{\text{LM}} = 0.942$. The 2 x 2 image has four 2-dim noise vectors; true $\epsilon$ = (0.5, -1.0), (1.2, 0.3), (-0.4, 0.8), (0.0, -0.6) and predicted = (0.3, -0.7), (0.9, 0.5), (-0.1, 0.6), (0.2, -0.2). Squared errors per patch are 0.13, 0.13, 0.13, 0.20, and the mean over all 8 numbers is $\mathcal{L}_{\text{DDPM}} = 0.074$.

**Animation: Combining the losses for the toy sequence**
1. The raw terms: text cross-entropy 0.942 and image noise MSE 0.074. They are on very different scales, so a plain sum would let text dominate the objective.
2. With lambda = 1: total = 0.942 + 0.074 = 1.016. The image term is about 7% of the objective.
3. With Transfusion's lambda = 5: 5 x 0.07375 = 0.369, total = 1.311. The image now contributes about 28% of the loss. Simplified toy numbers, chosen to show the arithmetic.

At inference Transfusion switches modes. In **LM mode** it samples text token by token. When it samples BOI it enters **diffusion mode**: it appends $n$ patches of pure noise and denoises them for $T$ steps, each step overwriting the patches in place, so the model only ever sees the latest noise level. Then it appends EOI and returns to LM mode. The paper samples with 250 diffusion steps (training used 1000 timesteps).

**Animation: Transfusion decoding switches between two modes**
1. LM mode: three forward passes sample 'a', 'red', 'cube', then the model samples BOI.
2. Diffusion mode: append all 4 noisy patches and denoise them together. Each pass updates every patch at once. Simplified: 4 steps here, 250 in the paper.
3. Diffusion done: append EOI and go back to LM mode for 'on' and 'sand', which attend to the clean finished image.

Results from the paper: in a controlled comparison with the Chameleon recipe, Transfusion exceeded Chameleon's text-to-image quality at less than a third of the compute and matched its image captioning at 21.8% of the FLOPs. The 7B model trained on 2T tokens (1T text, about 1T image patches) reached GenEval 0.63 (GenEval, covered in lesson 6, uses an object detector and a color classifier to check whether generated images contain the objects, counts, colors and positions the prompt asked for, scored from 0 to 1). One subtlety: Transfusion puts the caption first in 80% of image-caption pairs and the image first in the other 20%. When an image comes *before* its caption, the caption is learning from a noised image. Capping the noise at $t = 500$ (half the schedule) for those 20% of pairs clearly improved captioning.

Two relatives. **Show-o** (Show Lab NUS and ByteDance, 2024) stays discrete but drops raster order: image tokens (256 per $256 \times 256$ image from an 8192-code quantizer in the style of MAGVIT-v2, the lookup-free quantizer from the visual tokenizers course: each of 13 latent dimensions is reduced to its sign, giving $2^{13} = 8192$ codes) are randomly replaced by a [MASK] token, and the model predicts the masked ones from text and the visible ones, MaskGIT style (the masked generative image transformer, which fills an all-masked grid over a few parallel steps). Its loss is $\mathcal{L}_{\text{MTP}} + \alpha \mathcal{L}_{\text{NTP}}$: MTP is mask token prediction, the cross-entropy on the masked image tokens, NTP is ordinary next token prediction on text, and $\alpha$ is a weight on the text term, playing the role lambda plays in Transfusion.

**BAGEL** uses rectified flow, the flow-matching objective from the prerequisite, on the VAE latents of FLUX (an open text-to-image model from Black Forest Labs; 8x downsampling then 2 x 2 patches), and weights text cross-entropy (CE) against flow MSE in the ratio 0.25 to 1.

**Animation: Show-o fills masked image tokens in parallel**
1. Generation starts with every image token set to [MASK] (M). Toy: 4 tokens; a real 256 px image has 256.
2. One pass predicts all masked positions at once; the most confident predictions are kept (toy codebook ids), the rest are masked again.
3. The next pass conditions on the kept tokens and fills the remaining ones. Image tokens attend to each other fully, as in the Transfusion mask.

> **warn:** Misconception: "lambda is just a weight, any value works." Text cross-entropy and noise MSE live on different scales, and lambda decides how the shared weights split their capacity. Transfusion used 5, BAGEL effectively 4 (0.25 CE + 1 MSE is a quarter of CE + 4 MSE). Change the noise parameterization or schedule and the right value moves.

**Quiz:** A Transfusion-style step has L_LM = 0.942 and L_DDPM = 0.07375. What is the total loss with lambda = 5?
A. 1.016
B. 4.78
C. 0.311
D. 1.311

*Answer:* D. 1.311. 0.942 + 5 x 0.07375 = 0.942 + 0.369 = 1.311. 1.016 is lambda = 1. 4.78 wrongly multiplies the text term by 5 instead (5 x 0.942 + 0.074 is about 4.78).

**Quiz:** Why does capping the diffusion noise at t = 500 for image-before-caption pairs help captioning?
A. The caption tokens attend to the image, and with full noise they would often be describing near-pure noise
B. It halves the number of image tokens
C. It makes the image loss computed per token instead of per image
D. It switches the image to discrete tokens

*Answer:* A. The caption tokens attend to the image, and with full noise they would often be describing near-pure noise. In training the image is noised for its own diffusion loss, and later tokens condition on that noisy version. When the caption follows the image, a heavily noised image hides the content to describe. Limiting noise keeps the image readable; the paper measured better CIDEr with under 1% effect elsewhere.

## Lesson 5: One encoder or two: why Janus splits seeing from drawing

Understanding and generation want different things from an image encoder. To answer "what is on the sign?", the model needs **semantic** features, like those from a contrastively trained ViT such as SigLIP. Contrastive training takes a batch of images and their captions and teaches an image encoder and a text encoder to give matching pairs similar vectors and mismatched pairs dissimilar ones, so the image features end up encoding what a caption would say. SigLIP (sigmoid loss for language-image pre-training, Google, 2023) does this with a separate yes-or-no sigmoid loss on every image-caption pair instead of CLIP's softmax over the whole batch. To draw, it needs a code that a decoder can turn back into exact pixels, which favors a **reconstruction** tokenizer like VQ. Forcing one encoder to serve both, as Chameleon and Show-o do by default, is a compromise.

Janus (DeepSeek-AI, 2024) **decouples visual encoding** while keeping one transformer. For understanding, a SigLIP-Large encoder at 384 px produces features that a 2-layer MLP adaptor maps into the LLM. For generation, a VQ tokenizer (codebook 16,384, downsampling 16) produces ids that another MLP adaptor embeds, and a separate, randomly initialized **image head** predicts the next image id. The LLM is DeepSeek-LLM 1.3B, and the whole model stays autoregressive with an ordinary causal mask.

**Animation: Janus: two visual paths, one transformer**
1. Understanding: the image goes through SigLIP, the text through the LLM tokenizer, and the shared transformer answers through the ordinary text head.
2. Generation: the prompt enters as text; image ids are fed back through the VQ path and the image head predicts the next id. The VQ decoder renders the finished grid.
3. BAGEL keeps the same split (SigLIP2 ViT for understanding, a FLUX VAE for generation) but swaps the VQ path for continuous latents with a rectified-flow loss, and gives each task its own transformer expert with shared self-attention.

The Janus ablation (Table 5) isolates the effect. All rows train on understanding and generation together unless noted. MMBench (MMB) is a multiple-choice understanding benchmark, higher is better; COCO FID measures generation, lower is better.

**Animation: Janus ablation: shared vs decoupled encoders**
1. MMBench. A shared VQ tokenizer scores 35.0. A shared semantic tokenizer reaches 52.7. Decoupled SigLIP + VQ reaches 69.4, close to the understanding-only SigLIP model (E, 70.6).
2. COCO FID (lower is better). Generation barely changes: 8.72, 7.11 and 8.53, and generation-only training (F) gives 8.92. The split mostly rescues understanding without hurting generation.

Janus generates with **classifier-free guidance** (CFG). Earlier guidance methods steered a generator with the gradient of a separate image classifier; CFG (Ho and Salimans, 2022) needs no classifier, because one model learns both conditional and unconditional predictions. During training the caption is replaced by a pad token 10% of the time, so the model also learns unconditional image logits $l_u$, next to its usual conditional logits $l_c$ computed with the prompt. At sampling time each image token uses $l_g = l_u + s(l_c - l_u)$ with $s = 5$ by default: start from what the model would draw with no prompt, find the direction the prompt pushes ($l_c - l_u$), and move $s$ times that far along it.

**Animation: CFG sharpens the next image token**
1. Conditional logits l_c = (2.0, 1.0, 0.5) give probabilities 0.629, 0.231, 0.140.
2. Unconditional logits l_u = (1.5, 1.2, 0.4) give 0.482, 0.357, 0.161. Id B is more likely without the prompt than with it.
3. Guided with s = 5: l_g = (4.0, 0.2, 0.9), so probabilities 0.937, 0.021, 0.042. Tokens the prompt favors are boosted; tokens it argues against (B) are pushed down hard.

Janus-Pro (2025) keeps the architecture and scales data, training schedule and size to 1B and 7B. Janus-Pro-7B reports 79.2 on MMBench (Janus: 69.4) and 0.80 on GenEval (Janus: 0.61).

> **key:** Shared vs separate encoders is a trade between simplicity and specialization. One encoder means one token type and one path, but semantic and reconstruction goals pull against each other. Two encoders let each path pick its best tool while the transformer still sees one sequence.

**Quiz:** In the Janus ablation, replacing the shared VQ tokenizer with decoupled SigLIP + VQ raised MMBench from 35.0 to 69.4 while FID moved from 8.72 to 8.53. What does that suggest?
A. Generation quality was the bottleneck
B. The transformer was too small
C. A reconstruction-oriented tokenizer gives poor semantic features for understanding, and a dedicated understanding encoder fixes that without hurting generation
D. MMBench rewards image resolution only

*Answer:* C. A reconstruction-oriented tokenizer gives poor semantic features for understanding, and a dedicated understanding encoder fixes that without hurting generation. Generation was about the same in both rows, so the gain is almost all understanding. VQ codes are trained to rebuild pixels, not to expose meaning; SigLIP is trained to align images with text.

**Quiz:** With Janus's CFG formula l_g = l_u + s(l_c - l_u), what does s = 1 give?
A. Pure unconditional sampling
B. Twice the guidance
C. Uniform probabilities
D. Exactly the conditional logits, no extra guidance

*Answer:* D. Exactly the conditional logits, no extra guidance. With s = 1, l_g = l_u + l_c - l_u = l_c. s = 0 would be unconditional. Values above 1, like the default 5, push past the conditional distribution toward what the prompt specifically adds.

## Lesson 6: Evaluating unified models and choosing a design

A unified model has to be scored twice. For **understanding**, papers report VLM benchmarks: MMBench (multiple-choice perception and reasoning), POPE (object hallucination), MMMU (college-level multimodal questions), SEED-Bench and others. For **generation**, FID on COCO measures distribution match but rewards matching COCO's photo style, which is why the Show-o authors caution that it may not reflect fidelity well. Prompt-following needs its own test.

**GenEval** (Ghosh et al., 2023) checks whether the image contains what the prompt asked for. It has six tasks: single object, two objects, counting (2, 3 or 4), colors, position (above, below, left, right) and color attribution (binding two colors to two objects). A Mask2Former detector trained on COCO finds objects (confidence above 0.3, raised to 0.9 for counting), and a CLIP model (contrastive language-image pre-training, OpenAI's image-text encoder pair trained the contrastive way described in lesson 5) classifies colors by picking the color word whose text vector best matches the object's crop. The overall score is the mean over tasks, from 0 to 1.

**Animation: GenEval overall, as reported in the papers**
1. Overall GenEval without prompt rewriting: Chameleon 0.39 (quoted by later papers), Emu3 0.54, Janus 0.61, Transfusion 0.63, Show-o 0.68 (its updated paper; Janus-Pro's table lists an earlier 0.53), Janus-Pro-7B 0.80, BAGEL 0.82.
2. With an LLM rewriter, Emu3 reports 0.66 and BAGEL 0.88. Same benchmark, different protocol: compare only like with like.

**Animation: Where models fail: GenEval per task**
1. Show-o (1.3B): near perfect on single objects (0.98) but weak on position (0.31) and color attribution (0.50).
2. Janus-Pro-7B: position jumps to 0.79 and color attribution to 0.66, yet counting (0.59) is below the 0.66 in Show-o's updated paper. One overall number hides these trades.

> **warn:** GenEval prompts are short and templated, and some models are trained mostly on long synthetic captions. Emu3's authors say exactly this and report rewriter numbers too. Before comparing two papers, check the rewriter, the CFG scale, and whether numbers were measured or copied from another paper.

The design axes, side by side:

- **Image representation**: discrete tokens (Chameleon, Emu3, Show-o, Janus generation) give one loss and plain LLM infrastructure, but lose detail. Continuous latents (Transfusion, BAGEL) keep detail but need a second loss and a noise schedule.
- **Generation head**: token-by-token autoregression (Chameleon, Emu3, Janus) needs one pass per image token; masked prediction (Show-o) or diffusion and flow (Transfusion, BAGEL) generate all of an image's positions together over a fixed number of steps.
- **Encoders**: shared (Chameleon, Show-o default) vs separate for understanding and generation (Janus, BAGEL).
- **Attention mask**: plain causal vs causal with bidirectional blocks inside images (Transfusion, Show-o, BAGEL).

> **key:** No axis is free. Discrete plus causal is the simplest to train and serve; continuous plus bidirectional plus separate encoders has led the reported GenEval numbers in these papers (though those models also differ in size and data), at the cost of more moving parts. Pick based on what the product must do well, then evaluate both sides of the model.

**Quiz:** Paper X reports GenEval 0.88 and paper Y reports 0.80. X used an LLM to rewrite prompts and Y did not. What is the right conclusion?
A. The scores are not directly comparable; compare X without the rewriter (if reported) to Y
B. X is clearly better at following prompts
C. Y must have used a weaker detector
D. GenEval scores above 0.8 are always saturated, so they tie

*Answer:* A. The scores are not directly comparable; compare X without the rewriter (if reported) to Y. Rewriting expands short prompts into detailed descriptions, which helps models trained on long captions. BAGEL reports 0.82 without and 0.88 with a rewriter; against Janus-Pro-7B's 0.80 the fair comparison is 0.82.

**Quiz:** A team needs one model that reads screenshots with small text and also generates images that must preserve fine detail, and can afford extra architecture. Which combination best fits the evidence in this course?
A. One shared VQ tokenizer with a causal mask, for simplicity
B. Discrete tokens at f = 32 to save context
C. A separate semantic encoder for understanding plus continuous latents with a diffusion or flow loss for generation
D. Text-only LLM with an external OCR tool and no image generation

*Answer:* C. A separate semantic encoder for understanding plus continuous latents with a diffusion or flow loss for generation. Chameleon's paper flags OCR as a weakness of discrete tokens, Janus shows a dedicated understanding encoder lifts general understanding (MMBench 35.0 to 69.4; for screenshots you would confirm it on a text-reading benchmark such as OCRBench or DocVQA), and Transfusion shows continuous latents beat discrete tokens on generation at equal compute. BAGEL combines these choices.

## Sources

- [Chameleon: Mixed-Modal Early-Fusion Foundation Models (Chameleon Team, 2024)](https://arxiv.org/abs/2405.09818)
- [Transfusion: Predict the Next Token and Diffuse Images with One Multi-Modal Model (Zhou et al., 2024)](https://arxiv.org/abs/2408.11039)
- [Show-o: One Single Transformer to Unify Multimodal Understanding and Generation (Xie et al., 2024)](https://arxiv.org/abs/2408.12528)
- [Janus: Decoupling Visual Encoding for Unified Multimodal Understanding and Generation (Wu et al., 2024)](https://arxiv.org/abs/2410.13848)
- [Janus-Pro: Unified Multimodal Understanding and Generation with Data and Model Scaling (Chen et al., 2025)](https://arxiv.org/abs/2501.17811)
- [Emu3: Next-Token Prediction is All You Need (Wang et al., 2024)](https://arxiv.org/abs/2409.18869)
- [BAGEL: Emerging Properties in Unified Multimodal Pretraining (Deng et al., 2025)](https://arxiv.org/abs/2505.14683)
- [GenEval: An Object-Focused Framework for Evaluating Text-to-Image Alignment (Ghosh et al., 2023)](https://arxiv.org/abs/2310.11513)
- [Small-scale proxies for large-scale Transformer training instabilities (Wortsman et al., 2023)](https://arxiv.org/abs/2309.14322)
- [MaskGIT: Masked Generative Image Transformer (Chang et al., 2022)](https://arxiv.org/abs/2202.04200)
