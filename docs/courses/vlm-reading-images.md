# Vision-language models for reading images

How a VLM turns an image into tokens: patches, projectors, Q-Formers and pixel shuffle, tiling, boxes and coordinate frames, token costs, extraction, hallucination, evals and fine-tuning.

Applied AI · Core · 12 lessons · about 148 minutes · https://devdump.katkode.com/courses/vlm-reading-images

Why it matters: VLMs pair a CLIP-style encoder with a prompted LLM.

Prerequisites: [CLIP and image embeddings: learning vision from captions](https://devdump.katkode.com/courses/clip-image-embeddings.md), [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Compute how many visual tokens a ViT, a tiling scheme or a 2 x 2 merge produces for a given image and pixel budget
- Compare LLaVA's projector, Flamingo's resampler, BLIP-2's Q-Former and pixel shuffle, citing what ablations found
- Convert boxes and points between a model's coordinate frame and the original image, and score them with IoU
- Estimate image token costs from Anthropic and OpenAI documented formulas, including resizing and multi-image requests
- Design a receipt extraction prompt with arithmetic validation and name known VLM failure modes
- Measure object hallucination with POPE-style probes and explain why a yes-biased model fails adversarial negatives
- Build an eval with exact match, ANLS, relaxed accuracy and an image-free control, and plan a LoRA fine-tune

## Lesson 1: Turning an image into tokens a language model can read

Suppose you want a program that reads a photo of a receipt and answers "what was the total?". The classic route is a pipeline: an OCR engine finds text boxes, then hand-written rules guess which number is the total. Every new receipt layout breaks a rule.

A **vision-language model** (VLM) is a language model that also accepts images. You send the photo plus a question, and it writes the answer as text. This course explains how the image gets into the model, what that costs, and where it goes wrong.

From the CLIP course you know a vision encoder can map a whole image to **one** embedding vector. One vector is great for search but far too coarse to read a price on line 3. A language model, meanwhile, only consumes a *sequence* of vectors, one per token.

The trick behind LLaVA, short for Large Language and Vision Assistant ([Liu et al., 2023](https://arxiv.org/abs/2304.08485)), is to skip the single pooled vector (the one summary vector the encoder squeezes the whole image into) and keep the encoder's **grid features**: one vector per image patch. Each of those becomes one *visual token* in the language model's input.

Start tiny. A Vision Transformer (ViT) cuts the image into square **patches** and embeds each one. Take an 84 x 84 pixel image and 14 x 14 pixel patches: $84 / 14 = 6$, so the grid is 6 x 6 and the encoder outputs 36 patch vectors, read row by row.

**Animation: An 84 x 84 image cut into 14 x 14 patches**
1. Each cell is one 14 x 14 pixel patch, numbered in raster order (left to right, top to bottom). 6 x 6 = 36 patches in total.
2. The encoder reads the first row of patches as positions 0 to 5. The flattened order is how the patches will later sit in the token sequence.
3. Patch 14 sits at row 2, column 2. After flattening, the model only knows it is token 14; any sense of 2D layout must come from position information the encoder learned.
4. All 36 patch vectors leave the encoder. In LLaVA each one is projected into the language model's embedding space and becomes one visual token.

**Predict:** LLaVA-1.5 uses a CLIP ViT-L/14 encoder at 336 x 336 pixels, with 14 x 14 patches. How many visual tokens does one image become?

*Answer:* $336 / 14 = 24$, so the grid is 24 x 24 = **576** patch tokens. CLIP also outputs a summary (CLS) vector, but LLaVA's code selects only the patch features, so the language model sees 576 visual tokens per image. The original LLaVA used 224 x 224 input: 16 x 16 = 256 tokens.

$$
N_{\text{visual}} = \frac{H}{P}\cdot\frac{W}{P} = \frac{336}{14}\cdot\frac{336}{14} = 24 \cdot 24 = 576
$$
*Visual tokens for an H x W image with P x P patches (no pooling or merging).*

Those 576 vectors live in CLIP's space (1024 numbers each for ViT-L), not the language model's word-embedding space (4096 numbers for the 7B Vicuna model LLaVA-1.5 uses; 7B means 7 billion parameters, and Vicuna is a chat model fine-tuned from Meta's Llama 2). A small trainable **projector** maps one space to the other. The original LLaVA used a single matrix $W$; LLaVA-1.5 swapped in a two-layer MLP (multilayer perceptron: linear, GELU, linear). Gaussian error linear unit (GELU) is a smooth cousin of ReLU: it multiplies each input $x$ by the probability that a standard normal variable is below $x$, so the projector can learn a curved mapping instead of only a straight one.

$$
H_v = W \cdot Z_v, \quad Z_v = g(X_v)
$$
*LLaVA, Eq. 1: image X_v goes through the vision encoder g to grid features Z_v, then the projection W gives visual tokens H_v in the word-embedding space.*

Which layer's features? Not the encoder's last one. [LLaVA's code](https://github.com/haotian-liu/LLaVA/blob/main/llava/model/multimodal_encoder/clip_encoder.py) reads `hidden_states[mm_vision_select_layer]`, and its training scripts set `-2`, the **second-to-last** transformer layer, and then drops the summary (CLS) token with `[:, 1:]`. The LLaVA paper's ablation on ScienceQA (multiple-choice science questions, many with an image) found last-layer features scored 89.96% against 90.92% for the layer before it; the authors suggest CLIP's last layer focuses on global, abstract properties (the ones its contrastive objective rewards), while the layer before keeps more localized detail. Two models you will meet in lesson 3 made the same call: BLIP-2 removes the ViT's last layer and uses the second-to-last, and InternVL found the fourth-to-last layer of its encoder worked best for multimodal tasks and discarded the last three.

**Animation: LLaVA: from pixels to an answer**
1. The image enters a pretrained CLIP vision encoder, the same kind of model you met in the CLIP course.
2. Instead of one pooled embedding, keep the grid: 576 patch vectors of 1024 numbers each.
3. The projector translates each patch vector into a 4096-number vector, the same width as a word embedding in the language model.
4. Visual tokens and prompt tokens form one sequence. The language model attends over both with ordinary self-attention and writes the answer one token at a time.

> **key:** A VLM in the LLaVA style is just a language model whose input sequence contains extra tokens that came from an image. Every visual token costs context length and compute exactly like a text token.

> **warn:** Misconception: the model "sees" the image at full resolution. It sees whatever grid the encoder produced. A 4000 x 3000 phone photo squeezed into 336 x 336 loses most of its pixels before the language model ever runs.

**Quiz:** A ViT with 14 x 14 patches runs on a 448 x 448 input with no pooling. How many patch tokens does it produce?
A. 1,024
B. 576
C. 32
D. 2,048

*Answer:* A. 1,024. $448 / 14 = 32$ patches per side, and $32 \cdot 32 = 1024$. 32 is only the side length, and 576 is the count for 336 x 336 input. Token count grows with the square of the side length.

**Quiz:** Why does LLaVA feed the language model the patch grid rather than CLIP's single pooled image embedding?
A. The pooled embedding is not differentiable
B. The language model requires exactly 576 inputs
C. CLIP's pooled embedding is in the wrong numeric format
D. A single vector cannot hold fine details such as which number sits on which line, while a grid keeps local information

*Answer:* D. A single vector cannot hold fine details such as which number sits on which line, while a grid keeps local information. A pooled vector summarizes the whole image, which works for retrieval. Reading and answering questions needs local detail, so LLaVA keeps one vector per patch. The token count is a design choice, not a requirement of the language model.

## Lesson 2: Training the bridge: LLaVA's two stages and Flamingo's cross-attention

A freshly initialized projector outputs vectors that mean nothing to the language model. LLaVA fixes this with **two training stages**, both using the language model's normal next-token loss on the answer text: the cross-entropy, minus the log of the probability the model gave each correct answer token.

**Stage 1, feature alignment.** 595K image-caption pairs filtered from the CC3M dataset (Conceptual Captions, about 3.3 million web images paired with their alt-text, released by Google in 2018), each turned into a one-turn chat ("describe this image briefly", answer: the caption). The vision encoder and the language model are **frozen**, meaning their weights receive no updates; only the projection $W$ is trained. The paper describes this as training a compatible visual tokenizer for the frozen LLM.

**Stage 2, end-to-end instruction tuning.** The vision encoder stays frozen, while the projector **and** the language model are updated on 158K instruction-following samples (58K conversations, 23K detailed descriptions, 77K complex reasoning). These were generated by prompting text-only GPT-4 with captions and bounding boxes of COCO (Microsoft Common Objects in Context) images, so GPT-4 never saw pixels.

LLaVA-1.5 kept this recipe's two stages but used the 336 px CLIP encoder, the MLP projector, a 558K caption set for stage 1 and a 665K instruction mix for stage 2 that adds academic VQA (visual question answering) datasets; the paper reports about 6 hours of pretraining and 20 hours of instruction tuning on 8 NVIDIA A100 GPUs.

**Animation: What is frozen and what learns in each stage**
1. Before training: two strong pretrained models and an untrained projector between them.
2. Stage 1: 595K captioned images. Encoder and LLM frozen; gradients from the loss update only the projector, so its outputs drift toward vectors the LLM can interpret.
3. Stage 2: 158K instruction-following chats. The encoder stays frozen; projector and LLM both train, teaching the model to follow visual instructions.

**Quiz:** In LLaVA's stage 1, which parameters receive gradient updates?
A. The vision encoder only
B. The projection matrix only
C. The projection matrix and the language model
D. All three components

*Answer:* B. The projection matrix only. Stage 1 keeps both pretrained models frozen and trains only $W$, aligning image features with the word-embedding space. Updating the LLM as well is what stage 2 does, and the vision encoder stays frozen throughout.

Putting visual tokens directly into the sequence is not the only design. **Flamingo** ([Alayrac et al., 2022](https://arxiv.org/abs/2204.14198)) keeps the language model's input text-only and lets text tokens *look at* the image through new **cross-attention** layers. In self-attention a token's query, key and value all come from the same sequence; in cross-attention the queries come from one sequence (here the text) and the keys and values from another (here the image features), so text can read the image without the image entering the text sequence.

1. A frozen NFNet (Normalizer-Free Network, a ResNet-style convolutional image network that trains without batch normalization) vision encoder produces a variable-size grid of features.
2. A **Perceiver Resampler** uses a fixed set of learned queries (64 vectors trained as parameters) to cross-attend to those features, so it always outputs 64 visual tokens however large the grid. The name comes from DeepMind's Perceiver, which reads a large input through a small set of learned queries.
3. New GATED XATTN-DENSE blocks (a gated cross-attention layer, XATTN, followed by a gated dense feed-forward layer), trained from scratch, are inserted between the frozen language model layers. Text queries attend to the 64 visual tokens as keys and values. Each block adds its output onto $y$, the text tokens' running hidden state (the residual stream that flows through every layer), after multiplying it by a gate.

$$
y \leftarrow y + \tanh(\alpha)\,\text{attention}(q{=}y,\ kv{=}x)
$$
*Flamingo's gating: the text hidden state y gets cross-attention over the visual tokens x added, scaled by tanh(alpha). Alpha is a learnable scalar initialized to 0, and tanh of 0 is 0, so at the start the model behaves exactly like the original language model.*

**Animation: Two ways to plug an image into a language model**
1. Both designs start with a pretrained vision encoder turning pixels into feature vectors.
2. LLaVA style: project features into the token sequence. Simple, and the LLM's own self-attention mixes image and text, but every visual token lengthens the sequence.
3. Flamingo style: compress to 64 tokens, then let text attend to them through new gated cross-attention blocks placed between frozen LM layers. The text sequence stays the same length.
4. Side by side. LLaVA and Qwen2-VL (an open model from Alibaba's Qwen team, met in lesson 4) both use the token-sequence route; the tradeoff is context length versus extra architecture.

**Animation: Visual tokens for one image, by design**
1. Flamingo's resampler always emits 64 tokens. LLaVA keeps every patch: 16 x 16 = 256 at 224 px, 24 x 24 = 576 at 336 px.
2. Qwen2-VL merges each 2 x 2 block of patches into one token and adds start and end markers: 224 px gives 256 / 4 + 2 = 66 (as the paper states), 336 px gives 576 / 4 + 2 = 146.

> **tip:** Fewer visual tokens means cheaper and faster inference but a tighter bottleneck. Reading dense text rewards more tokens, which is why lesson 3 looks at other bridges and token compression and lesson 4 at resolution.

**Quiz:** Flamingo initializes each gate scalar alpha to 0. What does that buy at the start of training?
A. The visual features are ignored forever unless alpha is reset
B. It forces the Perceiver Resampler to output 64 tokens
C. The new blocks contribute nothing, so the model initially behaves exactly like the pretrained language model, which stabilizes training
D. It makes cross-attention cheaper to compute

*Answer:* C. The new blocks contribute nothing, so the model initially behaves exactly like the pretrained language model, which stabilizes training. $\tanh(0) = 0$, so the added block's output is multiplied by zero and the residual stream is untouched. Alpha is learnable, so the model gradually opens the gate as it learns to use the image; the paper reports this improves stability and final performance.

## Lesson 3: Other bridges and fewer tokens: Q-Former, pixel shuffle, ablations

Lesson 2 showed two bridges. LLaVA passes every patch through a projector; Flamingo's resampler squeezes any grid into 64 tokens. Most open VLMs sit somewhere between them, and the question they answer is the same: **how many visual tokens should the language model read per image, and what decides what goes into them?**

Tiny example. A 448 x 448 tile with 14 px patches gives 32 x 32 = 1,024 patch vectors. Feed them all and ten tiles fill 10,240 positions of context before the question is even asked. There are three common answers: learned queries that summarize the grid, merging neighbouring patches, or keeping everything.

**BLIP-2** ([Li et al., 2023](https://arxiv.org/abs/2301.12597)) puts a **Querying Transformer** (Q-Former) between a frozen image encoder and a frozen LLM. It holds **32 learned query vectors** of 768 numbers each; like Flamingo's latents, the queries are model parameters, not inputs. The queries talk to each other through self-attention and read the frozen image features through cross-attention layers inserted every other block. The Q-Former starts from BERT-base weights (the cross-attention layers start random) and has 188M parameters in total.

Its output is 32 x 768, against 257 x 1024 for a ViT-L/14 at 224 px (256 patches plus the summary token). The paper calls this an **information bottleneck**: the queries must pick what matters, because there is no room for the rest.

BLIP-2 trains the Q-Former in **two stages**.

1. *Representation learning*, with only the frozen image encoder attached. Three losses share the same queries, each with its own attention mask: **ITC** (image-text contrastive, the CLIP-style loss), **ITM** (image-text matching, a yes or no classifier on whether a caption fits the image) and **ITG** (image-grounded text generation: the text decoder can see the image only through the queries, so the queries are forced to carry everything the caption needs).
2. *Generative learning*. One fully connected layer maps the 32 query outputs to the LLM's embedding width and they are **prepended to the text** as soft visual prompts. The LLM stays frozen and the usual language-modeling loss trains the Q-Former and that layer.

The paper reports beating Flamingo80B by 8.7% on zero-shot VQAv2 with 54x fewer trainable parameters.

**Animation: BLIP-2: a learned-query bridge between two frozen models**
1. The frozen ViT turns the image into 257 feature vectors. Nothing in it will change during training.
2. 32 learned queries enter the Q-Former and read the image features through cross-attention. Whatever the image size, 32 vectors come out.
3. Stage 1: three losses (contrastive, matching, generation) train the Q-Former to pull out the visual information that text describes.
4. Stage 2: an FC layer maps the 32 outputs into the frozen LLM's embedding space, where they sit in front of the text. Only the Q-Former and FC layer learn.

The second family keeps every patch's information but packs it tighter. **Pixel shuffle** (InternVL's name for it; the operation is space-to-depth, the inverse of the original pixel shuffle) takes the grid of patch vectors, of shape height x width x channels, and folds each 2 x 2 neighbourhood into one vector by **concatenating** the four. The grid halves in each direction and each vector becomes four times as long. Nothing is averaged away: the four vectors sit side by side in one longer vector. An MLP then projects that long vector to the LLM's width, so that is where compression happens: four patches must fit into one token's width.

**InternVL 1.5** ([Chen et al., 2024](https://arxiv.org/abs/2404.16821)) uses exactly this. Its 448 x 448 tiles give 32 x 32 = 1,024 patch features, and pixel shuffle reduces them to one quarter: **256 visual tokens per tile**. It splits an image into 1 to 12 tiles of 448 x 448 during training (up to 40 at test time, which the paper calls 4K resolution) and adds a 448 x 448 thumbnail of the whole image for global context.

**Animation: Pixel shuffle on a 4 x 4 patch grid**
1. A 4 x 4 grid of patch vectors, read row by row: p0 to p3 is the top row, p4 to p7 the second, and so on. Each vector has C numbers.
2. Group each 2 x 2 neighbourhood. The top-left block is p0, p1, p4, p5: neighbours in the image, but not next to each other in the flattened order.
3. Concatenate each group into one vector. 16 patch vectors of width C become 4 tokens of width 4C: a quarter of the tokens, with every number kept.
4. An MLP then maps each 4C-wide vector to the LLM's embedding width. On a real 448 px tile the same step turns 32 x 32 = 1,024 patches into 256 tokens.

$$
(H, W, C) \;\to\; \left(\tfrac{H}{2}, \tfrac{W}{2}, 4C\right): \quad 32 \times 32 = 1024 \;\to\; 16 \times 16 = 256 \text{ tokens per tile}
$$
*Pixel shuffle with a 2 x 2 factor: four times fewer tokens, each four times wider, before the MLP projects to the LLM width.*

**Predict:** InternVL 1.5's paper gives a worked example: an 800 x 1300 image is matched to a 2 x 3 tile grid and resized to 896 x 1344. With 256 tokens per tile and one thumbnail, how many visual tokens does it cost? And without pixel shuffle?

*Answer:* 896 / 448 = 2 tiles across and 1344 / 448 = 3 down, so **6 tiles plus 1 thumbnail = 7 images x 256 = 1,792 tokens**. Without pixel shuffle each of the 7 would cost 1,024 tokens, 7,168 in total. The paper's own ranges follow the same arithmetic: 256 to 3,328 tokens during training (1 tile, up to 12 tiles plus a thumbnail) and up to 10,496 at test time (40 tiles plus a thumbnail = 41 x 256).

Which bridge works best? **"What matters when building vision-language models?"** ([Laurençon et al., 2024](https://arxiv.org/abs/2405.02246)), the Idefics2 paper, ran controlled ablations with the same data and backbones (a SigLIP-SO400M encoder and a Mistral-7B language model). It compares the **fully autoregressive** design (visual tokens go into the LLM's input sequence, as in LLaVA; FA below) with Flamingo-style **cross-attention**. Its findings, quoted from the paper:

- With both backbones frozen, cross-attention scores higher (66.7 against 60.3 average), though it trains 1.3B more parameters.
- When the backbones are also adapted with LoRA (low-rank adaptation: small trainable matrices added beside frozen weights), fully autoregressive wins (69.5 against 67.3). Fully unfreezing them made the fully autoregressive runs diverge; LoRA kept training stable.
- A Perceiver resampler that pools the encoder's 729 tokens down to 64 raised the average by 8.5 points, and 128 tokens did no better than 64 (71.2 against 71.7).

**Animation: Idefics2 ablation: architecture and training (Table 3)**
1. Average score over the paper's ablation benchmarks. FA = fully autoregressive. With frozen backbones, pooling 729 tokens to 64 adds 8.5 points, and cross-attention beats both.
2. Adapting the backbones with LoRA flips the order: fully autoregressive 69.5 against cross-attention 67.3. This is why Idefics2 uses the fully autoregressive design.

> **warn:** Ablation numbers belong to one setup. The same paper notes that other work (MM1, among others) found more visual tokens gave higher scores, and that its own 64-token result might change with more training. It also found that splitting an image into 4 crops plus the original (320 tokens) helps reading: TextVQA rose from 70.4 to 73.0 with the same weights. For dense documents, do not assume 64 tokens is enough.

The connector families side by side:

- **Linear or MLP projector** (LLaVA, LLaVA-1.5): one token per patch, 576 at 336 px. Stage 1 trains the projector; stage 2 adds the LLM.
- **Perceiver resampler** (Flamingo, Idefics2): a fixed number of learned latents, 64 in both. Flamingo trains the resampler and gated cross-attention; Idefics2 feeds the 64 tokens into the LLM's sequence.
- **Q-Former** (BLIP-2): 32 learned queries; the Q-Former and one FC layer train, both big models stay frozen.
- **Pixel shuffle plus MLP** (InternVL 1.5): a quarter of the patches, 256 per 448 px tile. InternVL 1.5 first trains the ViT and MLP, then fine-tunes all 26 billion parameters.
- **2 x 2 merge MLP** (Qwen2-VL, Qwen2.5-VL): a quarter of the patches at whatever resolution the image has; lesson 4 shows the dimensions.

> **key:** Learned queries give a fixed token budget whatever the image holds: cheap for many images, risky for a dense page. Merging neighbours cuts tokens by 4 and keeps every number until the projector compresses it. Plain projection keeps everything. When a model card says 256 tokens per 448-pixel tile, that usually means a 2 x 2 merge of a 32 x 32 patch grid; check how the count was reached.

**Quiz:** A ViT with 14 px patches and 1,024-wide features encodes one 448 x 448 tile, followed by a 2 x 2 pixel shuffle. What enters the MLP projector?
A. 1,024 vectors of 1,024 numbers
B. 256 vectors of 1,024 numbers; the other three quarters of each block are dropped
C. 256 vectors of 4,096 numbers
D. 64 vectors of 16,384 numbers

*Answer:* C. 256 vectors of 4,096 numbers. 448 / 14 = 32, so 32 x 32 = 1,024 patches. The 2 x 2 shuffle concatenates each block of four into one vector: 16 x 16 = 256 vectors, each 4 x 1,024 = 4,096 wide. Nothing is dropped; the MLP then maps 4,096 to the LLM width.

**Quiz:** You must send 20 page images in one prompt to a model with an 8K-token context, and the questions are about overall page type, not small print. Which bridge fits the budget best?
A. A fixed set of learned queries (32 to 64 tokens per image), accepting that fine text may be lost
B. LLaVA-1.5's projector, 576 tokens per image
C. InternVL-style tiling with up to 12 tiles per page
D. Native-resolution input with no token cap

*Answer:* A. A fixed set of learned queries (32 to 64 tokens per image), accepting that fine text may be lost. 20 images x 64 tokens = 1,280 tokens fits easily; 20 x 576 = 11,520 does not, and tiling multiplies that further. Learned-query bridges trade detail for a fixed small budget, which suits coarse questions over many images.

## Lesson 4: Small text needs pixels: AnyRes tiling and dynamic resolution

A fixed 336 x 336 input is fine for "is there a dog?" but bad for a receipt. Squeeze a 1344 x 672 receipt scan into 336 x 336 and every 4 pixels of width become 1. The LLaVA-1.5 paper notes that open CLIP encoders then topped out at 336 x 336, so you cannot just swap in a bigger encoder.

The LLaVA-1.5 paper's answer (LLaVA-1.5-HD) is to **split the image into tiles** of the size the encoder was trained on, encode each tile separately, merge the feature maps, and also append the features of a **downsampled whole image** for global context. LLaVA-NeXT (released as LLaVA-1.6, the January 2024 successor to LLaVA-1.5) calls this **AnyRes**, short for any resolution.

**Animation: AnyRes on a 1344 x 672 receipt (toy grid allowing 4 x 2 tiles)**
1. Start with a 1344 x 672 scan: exactly 4 x 2 blocks of 336 x 336 pixels.
2. Cut it into 8 tiles at native resolution. Each tile is a 336 x 336 image the encoder already knows how to read, so no retraining for a new input size.
3. Tiles lose the big picture: a line item can be cut across two tiles. A thumbnail of the whole image adds global context.
4. All 9 images pass through the same encoder and projector: 9 x 576 = 5,184 visual tokens, nine times the single-image cost. Simplified: LLaVA-NeXT also removes padding and adds row-separator tokens.

$$
N = (n_{\text{tiles}} + 1)\cdot 576 = (4\cdot 2 + 1)\cdot 576 = 5184
$$
*Visual tokens for the toy 4 x 2 AnyRes grid plus one thumbnail, before any padding removal or separator tokens.*

**Predict:** LLaVA-NeXT does not allow every grid. Its blog lists grid configurations of 2 x 2, 1 x {2,3,4} and {2,3,4} x 1 tiles (up to 672 x 672, 336 x 1344 or 1344 x 336 pixels). Which grid do you think it picks for the 1344 x 672 receipt, and how many pixels survive?

*Answer:* Run the selection rule on the next slide. The wide and square grids (672 x 672, 672 x 336, 1008 x 336, 1344 x 336) all give the same downscaled area, 672 x 336 = 225,792 pixels, because the 2:1 image must shrink by half to fit them; the tall grids are only 336 px wide and keep a quarter of that. The tie is broken by **least wasted (padded) area**, which picks the 2 x 1 grid of 672 x 336. Only 25% of the original pixels survive, and the image costs (2 + 1) x 576 = 1,728 visual tokens.

**Animation: LLaVA-NeXT's grid choice, traced**
1. The rule from the LLaVA code: for each allowed grid, scale the image to fit, measure the effective pixels kept and the padded waste.
2. Candidate 672 x 672: the scale is limited by width, 0.5, so the image becomes 672 x 336. It keeps 225,792 pixels and wastes the same amount as padding. First candidate, so it becomes the best.
3. Candidate 1344 x 336: height limits the scale to 0.5, same 672 x 336 content, same waste. Not strictly better, so best is unchanged.
4. Candidate 672 x 336: same effective pixels but zero waste, so it wins the tie-break.
5. Result: a 2 x 1 grid. Two tiles plus a thumbnail give 1,728 visual tokens, but small text is now drawn at half its original size.

> **warn:** Tiling only helps up to the largest grid the model was trained with. Beyond that the image is downscaled again, and text that was 10 px tall becomes 5 px tall. Check the preprocessing config of the model you deploy, not just the paper.

**Qwen2-VL** ([Wang et al., 2024](https://arxiv.org/abs/2409.12191)) drops fixed tiles altogether with **naive dynamic resolution**. Its ViT has no absolute position embeddings (one learned vector per patch index, which only exist for the grid size seen in training); it uses 2D rotary embeddings (2D-RoPE) instead. Rotary position embedding (RoPE) rotates pairs of numbers inside each query and key by an angle proportional to the token's position, so the attention score between two tokens depends on how far apart they are rather than on a fixed table of slots. The 2D version gives half the pairs the patch's row and half its column, so the model can encode an image at (nearly) its own size. The released preprocessor rounds each side to a multiple of 28 pixels (a 14 px patch times the 2 x 2 merge, so patches always group evenly), cuts 14 x 14 patches, and merges each 2 x 2 block of neighbouring patches into one token (next paragraph), with `<|vision_start|>` and `<|vision_end|>` markers around them.

The merge is lesson 3's pixel shuffle. In the released code ([`PatchMerger`](https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen2_vl/modeling_qwen2_vl.py) in Hugging Face transformers) each patch vector is normalized, the four vectors of a 2 x 2 block are **concatenated**, 4 x 1,280 = 5,120 numbers for the 1,280-wide ViT, and a two-layer MLP (linear 5,120 to 5,120, GELU, linear to the LLM width) projects the result. For the 7B models the LLM width is 3,584, as the Qwen2.5-VL-7B config shows. The Qwen2.5-VL report describes the same step: group four spatially adjacent patch features, concatenate, and pass them through a two-layer MLP. Qwen2.5-VL also changes the ViT itself: most layers use **window attention** inside 112 x 112 pixel windows (8 x 8 patches), and only 4 layers (indexes 7, 15, 23 and 31 of 32 in the 7B config) attend over the whole image, so most of the encoder's cost grows linearly with the number of patches (the 4 full-attention layers stay quadratic).

For the 1344 x 672 receipt: 96 x 48 = 4,608 patches, merged to 1,152 tokens, plus 2 markers = **1,154 tokens**, with no pixels thrown away. Each merged token covers 28 x 28 = 784 pixels, which is why Qwen2-VL writes its pixel limits as a token count times 28 x 28.

Long sequences need positions. Qwen2-VL's **M-RoPE** (multimodal rotary position embedding) splits each position into three ids: temporal, height and width. Text tokens use the same value for all three, which makes it ordinary 1D RoPE. Image tokens share one temporal id and get height and width ids from their row and column. The next modality starts at the largest id used so far plus one.

**Animation: Position ids for 2 text tokens, a 2 x 3 image, 1 text token**
1. Plain 1D positions just count. Patch r1c0 sits directly below r0c0 in the image, yet its position (5) is 3 steps away, the same distance as two unrelated tokens.
2. M-RoPE, text first: tokens 0 and 1 get identical ids on all three axes, so text behaves like 1D RoPE.
3. The image starts at id 2. All six patches share temporal id 2; height is 2 + row and width is 2 + column. Now r0c0 and r1c0 differ only in height, by 1.
4. The following text starts at the largest id used so far (4) plus one, so it gets 5 on all axes. Simplified: the real sequence also has vision start and end marker tokens.

> **key:** Resolution is the main lever for reading text. Fixed-size models downscale, AnyRes adds tiles up to a grid limit, and dynamic-resolution models spend tokens in proportion to pixels. In every case more legible pixels means more visual tokens.

**Quiz:** Qwen2-VL's model card says the default visual-token range is 4 to 16,384 per image and suggests setting max_pixels to 1280 x 28 x 28 to save memory. What happens to a 12-megapixel phone photo under that setting?
A. It is resized, keeping its aspect ratio, so that it fits the pixel budget, and costs about 1,230 tokens instead of about 15,500
B. It is rejected because it exceeds max_pixels
C. It is cut into 336 x 336 tiles and every tile is kept
D. Nothing changes because Qwen2-VL uses native resolution

*Answer:* A. It is resized, keeping its aspect ratio, so that it fits the pixel budget, and costs about 1,230 tokens instead of about 15,500. The resize rule scales the image down, preserving aspect ratio, until it fits within max_pixels, then rounds each side to a multiple of 28. A 3024 x 4032 photo becomes 840 x 1148: 1,230 merged tokens plus 2 markers. Native resolution only holds inside the configured pixel range.

**Quiz:** A team switches from LLaVA-1.5 (one 336 px image) to an AnyRes model with up to 3 x 3 tiles plus a thumbnail. Accuracy on small text improves. What should they expect for cost?
A. Roughly the same, since the encoder is the same
B. Fewer tokens, because tiles are compressed
C. Exactly double
D. Up to about 10 times as many visual tokens per image (9 tiles plus 1 thumbnail), so higher latency and context use

*Answer:* D. Up to about 10 times as many visual tokens per image (9 tiles plus 1 thumbnail), so higher latency and context use. Each tile and the thumbnail is a full 336 px image of 576 tokens, so a 3 x 3 grid plus thumbnail is up to 10 x 576 = 5,760 visual tokens. Better reading is bought with tokens.

## Lesson 5: Asking where: boxes, points and coordinate frames

Ask a VLM "where is the total on this receipt?" and it has no detection head to answer with. Like everything else, a location comes out as **text**: numbers written as tokens, for example `[1000, 600, 1200, 680]`. A **bounding box** is usually written `[x1, y1, x2, y2]`, the top-left and bottom-right corners, with the origin at the top-left of the image, x growing to the right and y growing **down**. A **point** is one `(x, y)` pair.

Those four numbers mean nothing until you know the **frame**: which image they refer to (your original, or the resized copy the model saw), which units (pixels, or a fixed range such as 0 to 1000), and which axis comes first. Get any of them wrong and every box lands somewhere else.

Frames differ by model, even within one family:

- **Qwen2-VL** normalizes box coordinates to [0, 1000) and writes them as `(x1,y1),(x2,y2)` between `<|box_start|>` and `<|box_end|>` tokens.
- **Qwen2.5-VL** switched to **absolute pixel coordinates** of the (resized) input image. Its report argues that relative coordinates cannot represent an object's real size, and it trained on boxes and points in XML, JSON and custom formats.
- **Molmo** ([Deitke et al., 2024](https://arxiv.org/abs/2409.17146)) writes points as plain text scaled to 0 to 100, in an HTML-like tag such as `<point x="63.5" y="..." alt="...">`, ordered top-down and left to right.
- **Claude** returns pixel positions in the image *after* its resize; the docs say it works best when asked for absolute pixel coordinates, not a 0 to 1000 range.
- **Gemini** returns boxes **y first**, as `[ymin, xmin, ymax, xmax]` scaled to 0 to 1000, so check the axis order as well as the units.

The [Qwen3-VL README](https://github.com/QwenLM/Qwen3-VL) describes its grounding cookbook as using relative coordinates again. Read the current model's docs; never assume.

The most common bug is the **resize trap**. Claude's standard tier shrinks a 1920 x 1080 screenshot to 1456 x 819 (its limits: long edge 1568 px, 1568 visual tokens; lesson 6 gives the full rule). A box returned for that screenshot is in the 1456 x 819 frame. Multiply by 1920 / 1456 = 1.3187 on both axes to get back to your original.

Two details from Anthropic's [coordinates guide](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates): the image is also padded to a multiple of 28 on the bottom and right (819 becomes 840 here), and you must rescale by the **resized** size, not the padded one. The guide's alternative is simpler: resize the image yourself to the size the model would choose, so the returned coordinates need no conversion.

```
W, H = 1920, 1080  # the original screenshot

def from_pixels(box, seen_w, seen_h):
    # box in pixels of the image the model saw
    sx, sy = W / seen_w, H / seen_h
    return [round(v * s, 1) for v, s in zip(box, (sx, sy, sx, sy))]

def from_normalized(box, scale):
    # box in a 0..scale frame (1000 for Qwen2-VL, 100 for Molmo points)
    return [round(v * s / scale, 1) for v, s in zip(box, (W, H, W, H))]

print(from_pixels([1000, 600, 1200, 680], 1456, 819))  # Claude, standard tier
print(from_pixels([500, 300, 620, 340], 1316, 728))    # Qwen2.5-VL, 1280-token cap
print(from_normalized([412, 550, 510, 622], 1000))     # Qwen2-VL
print(from_normalized([52.1, 61.3, 52.1, 61.3], 100))  # a Molmo point, twice

# [1318.7, 791.2, 1582.4, 896.7]
# [729.5, 445.1, 904.6, 504.4]
# [791.0, 594.0, 979.2, 671.8]
# [1000.3, 662.0, 1000.3, 662.0]
```
*Converting model outputs back to a 1920 x 1080 original. The boxes are illustrative inputs; the printed lines are the real output of this script.*

**Predict:** Qwen2.5-VL with `max_pixels = 1280 x 28 x 28` resizes a 1920 x 1080 screenshot to 1316 x 728 (lesson 4's rule: scale under the pixel cap, round each side to a multiple of 28; lesson 11 checks it against the released config). Can you convert its boxes back with one scale factor for both axes?

*Answer:* No. 1920 / 1316 = **1.459** but 1080 / 728 = **1.484**. Rounding each side to a multiple of 28 changes the aspect ratio slightly, so the two axes need separate factors. Using 1.459 for y would put a box near the bottom of the screen about 1.7% (roughly 18 px) too high. Always scale x by width ratio and y by height ratio.

**Animation: One Qwen2.5-VL box, back to the original screenshot**
1. Start from the two frames: your original and the resized image the processor actually fed to the model.
2. The model answers in the resized frame. These numbers are not yet positions on your screen.
3. Two different scale factors, because rounding to multiples of 28 nudged the aspect ratio.
4. Scale x values by sx and y values by sy.
5. The box in original pixels. Skip this step and the top-left corner is off by about 230 px horizontally and 145 px vertically (the bottom-right by 285 and 164).

**Measuring grounding.** For a box, compare it with the gold box using **IoU**, intersection over union, the overlap area divided by the combined area (the object-detection course derives it). Referring-expression benchmarks such as RefCOCO count a prediction correct when IoU is above 0.5 ([Yu et al., 2016](https://arxiv.org/abs/1608.00272)). For a point, a natural check is whether it lands inside the target's region: Molmo's pointing evaluation counts a predicted point as a true positive when it falls inside the segmentation mask of the ground-truth object it is matched to.

Tiny eval: 10 receipts, gold box for the total line at `[300, 900, 420, 940]` in original pixels, and 10 hypothetical predictions already converted to that frame.

**Animation: IoU of 10 hypothetical total-line boxes against gold**
1. IoU per receipt, computed by script. Bars above 0.5 count as hits: 6 of 10, so accuracy at IoU 0.5 is 0.6.
2. R3 and R9 landed one line up or down (IoU 0): wrong line, right shape. R7 (0.091) barely overlaps. R5 at 0.484 is a near miss. Look at the failures, not just the rate.

**Ask for structure.** Request a JSON object with an explicit coordinate format, for example `{"label": string, "box": [x1, y1, x2, y2]}` in pixel coordinates of the image as sent, and enforce it with a schema (the structured-output course). State the frame in the prompt; Anthropic's guide says accuracy is best when the expected format is stated.

**Count by pointing.** Asking "how many?" makes the model produce a number in one step. Asking it to point at each instance and then counting the points in code turns the answer into a list you can check. Molmo's ablation found point-then-count beat count-only: 89.4 against 87.9 on CountBenchQA and 86.3 against 80.2 on the harder PixMo-Count. Qwen2.5-VL-72B reached 93.6 on CountBench with a detect-then-count style prompt.

> **tip:** For small targets, crop. Send the region of interest at full resolution, then add the crop's top-left offset to every returned coordinate. Anthropic's guide recommends this because small elements lose precision when the full image is downscaled.

> **warn:** Coordinates from a VLM are approximate, and both provider docs say so. Use them to crop, highlight or route a page, then verify: draw the boxes on a sample of images before trusting them at scale.

**Quiz:** Claude (standard tier) returns a point (728, 410) for a 1920 x 1080 screenshot that you sent unchanged. Where is it on your original?
A. (728, 410), since Claude saw the screenshot
B. About (960, 541): scale by 1920/1456 and 1080/819
C. About (960, 527): scale by 1920/1456 and by the padded height 1080/840
D. (0.379, 0.380) of the image size, since Claude uses a 0 to 1 frame

*Answer:* B. About (960, 541): scale by 1920/1456 and 1080/819. The model saw the 1456 x 819 resize, so x = 728 x 1920/1456 = 960.0 and y = 410 x 1080/819 = 540.7. Dividing by the padded height (840) is the mistake the docs warn about; Claude does not use a normalized frame.

**Quiz:** Why might point-then-count beat asking a VLM for a count directly?
A. Points are cheaper tokens than digits
B. Counting tokens are masked during decoding
C. The model must commit to each instance's location in order, turning one hard guess into a sequence of local decisions you can also verify
D. The vision encoder outputs one token per object

*Answer:* C. The model must commit to each instance's location in order, turning one hard guess into a sequence of local decisions you can also verify. Pointing works like chain of thought for counting: each point is a small, checkable step. Molmo's ablations show point-then-count beats count-only answers, and that training on ordered points (top-down, left to right) beats unordered ones.

## Lesson 6: What an image costs: provider token formulas and resizing rules

Hosted APIs bill images as input tokens, and the rules differ by provider and model. The formulas below are taken from the Anthropic vision docs and OpenAI vision guide as of December 2026; check them again before you budget, since they change with new models.

**Anthropic (Claude).** The docs say Claude views images in 28 x 28 pixel patches, each one a visual token. The cost is the number of patches needed to cover the image.

$$
\text{tokens} = \left\lceil \frac{w}{28} \right\rceil \cdot \left\lceil \frac{h}{28} \right\rceil
$$
*Claude's documented visual-token count for a w x h image after any resizing.*

Each model has a resolution tier with two limits: a maximum long edge and a maximum visual-token count. The docs list a standard tier (1568 px long edge, 1568 tokens) and a high-resolution tier for newer models (2576 px, 4784 tokens). If an image breaks either limit, it is scaled down, keeping aspect ratio, to the largest size that fits both. The image is then padded on the bottom and right to a multiple of 28 pixels.

The docs give a reference implementation. Running it reproduces their table, for example 1920 x 1080 resizes to 1456 x 819 (1,560 tokens) on the standard tier.

```
import math

def count_image_tokens(w, h):
    return math.ceil(w / 28) * math.ceil(h / 28)

# Toy sizes, standard tier (max edge 1568, max 1568 tokens)
print(count_image_tokens(1344, 672))  # 48 * 24 = 1152, fits: no resize
print(count_image_tokens(3024, 4032)) # 108 * 144 = 15552, too many
# The reference resized_size() shrinks 3024 x 4032 to 952 x 1270:
print(count_image_tokens(952, 1270))  # 34 * 46 = 1564 tokens
```
*Token counts for the receipt scan and a 12-megapixel phone photo, using the formula from Anthropic's docs. The resized size comes from the docs' reference resize function.*

**Predict:** A 3024 x 4032 phone photo of a receipt on the high-resolution tier (2576 px edge, 4784 tokens): is it resized, and roughly how many tokens does it cost?

*Answer:* Raw cost is 108 x 144 = 15,552 tokens, far over 4,784, so it is resized. The reference function gives **1659 x 2212**, costing 60 x 79 = **4,740** tokens. On the standard tier the same photo becomes 952 x 1270 for 1,564 tokens. Higher tiers keep more pixels and charge for them.

**OpenAI.** The guide documents two schemes, chosen per model.

- *Tile-based* (for example gpt-4o): with `detail` set to `low`, a flat base cost (85 tokens for gpt-4o). Otherwise, fit the image in 2048 x 2048, shrink so the shortest side is at most 768 px, count 512 x 512 tiles, and pay 170 tokens per tile plus the 85 base.
- *Patch-based* (newer models): count 32 x 32 patches, shrink to a per-detail patch budget if needed, then multiply by a model-specific multiplier.

The `detail` parameter takes `low`, `high`, `auto` and, on some models, `original`; the guide recommends `original`, where supported, for OCR, small objects and computer use.

**Animation: Tokens for the same two images under documented rules**
1. 1344 x 672 receipt scan. Claude: 48 x 24 = 1,152 on both tiers (under every limit). OpenAI tile rule: shortest side 672 needs no shrink, 3 x 2 = 6 tiles, 85 + 6 x 170 = 1,105. Low detail: 85.
2. 3024 x 4032 phone photo. Claude standard resizes to 952 x 1270 (1,564); high-res to 1659 x 2212 (4,740). OpenAI tile rule: fit to 1536 x 2048, then shortest side to 768 gives 768 x 1024, 2 x 2 tiles, 85 + 680 = 765.
3. Note the inversion: under the tile rule the large photo costs less than the small scan, because it is shrunk harder. Cheaper here means fewer pixels of your receipt reach the model.

**Animation: Token cost of a square image as its side grows**
1. Patch-based cost grows with area, so doubling the side roughly quadruples the tokens. The slider changes the patch size of the uncapped curve.
2. Claude's tiers cap the cost by downscaling. The flat part is approximate: after resizing, the count lands at or just under the cap.
3. OpenAI's tile rule has one step for squares: 255 tokens (1 tile) up to 512 px, then 765 (2 x 2 tiles) for any larger side, because a shortest side over 768 px is shrunk to 768. Simplified: square images only.

> **warn:** Resizing is silent by default. If your receipt is downscaled, small digits may become unreadable and any coordinates the model returns refer to the resized image. Anthropic's docs recommend resizing yourself first; OpenAI's guide notes images may be resized even with original detail.

> **tip:** Crop before you scale. Sending only the region that matters (the totals block of a receipt) gives the model more pixels per character at the same token cost.

**Several images in one request.** Each image is resized and billed by its own rule, so costs add up: three receipt photos at 1,564 tokens each on Claude's standard tier cost 4,692 visual tokens before any text. Anthropic's docs recommend introducing each image with a short label (`Image 1:`, `Image 2:`) so the prompt and later turns can refer to them by name.

Limits differ by provider and change over time; at the time of writing Anthropic's API accepts up to 100 images per request for models with a 200K-token context window and 600 for others, and once a request holds more than 20 images a stricter per-image size limit applies (the docs suggest keeping both sides at or under 3,000 px). Images from earlier turns that you resend count again. OpenAI's guide lists up to 1,500 images and 512 MB per request. For video frames, see the video-LLMs course.

**Quiz:** Using Claude's formula, how many tokens does a 560 x 280 image cost (no resizing needed)?
A. 200
B. 784
C. 56
D. 156,800

*Answer:* A. 200. $\lceil 560/28 \rceil \cdot \lceil 280/28 \rceil = 20 \cdot 10 = 200$. 784 is $28^2$, and 156,800 is the raw pixel count.

**Quiz:** You must read 6 pt text on scanned invoices with an OpenAI model that uses the tile rule. Which choice best protects accuracy?
A. Set detail to low to save tokens
B. Send the full 4000 px scan and trust the model
C. Crop the text region (or split the page) so that after the 768 px shortest-side rule the text stays legible
D. Convert the image to grayscale

*Answer:* C. Crop the text region (or split the page) so that after the 768 px shortest-side rule the text stays legible. With the tile rule a big page is shrunk until its shortest side is 768 px, which can make small print illegible. Low detail is even coarser. Cropping or splitting keeps more pixels per character.

**Quiz:** You send 30 screenshots of 3200 x 2000 pixels in one request to Claude, and the same request also resends 10 screenshots from earlier turns. What should you expect from the docs' rules?
A. The request may be rejected: with more than 20 images a stricter per-image dimension limit applies, so resize each to at most 3,000 px per side or send fewer images
B. Each image is billed once per conversation, so the resent ones are free
C. All 40 images are silently merged into one image
D. Nothing special: each image is resized to the standard tier independently

*Answer:* A. The request may be rejected: with more than 20 images a stricter per-image dimension limit applies, so resize each to at most 3,000 px per side or send fewer images. All image blocks in the request count, including resent ones, so this request holds 40. Above 20 images the docs apply a stricter per-image size limit and reject oversized images with a many-image error; keeping each side at or under 3,000 px avoids it. Every resent image is input again and billed again.

## Lesson 7: Reading a receipt into validated JSON

Now combine everything into a real task: extract a receipt as JSON. From the structured-output course you know how to ask for a schema and why you must validate. Images add a new error source: the model can produce perfectly valid JSON containing a **misread digit**. Schema validation cannot catch that. Arithmetic on the receipt itself can.

Our toy receipt: 2 flat whites at 4.50, 1 croissant at 3.80, 1 granola bowl at 8.75. Printed subtotal 21.55, tax 1.72 (8%), total 23.27. Prices are in USD.

Prompt structure, following Anthropic's vision docs (which say Claude works best when images come before text): the image first, then the task, the schema, and rules for what to do with unreadable fields.

```
[image: receipt.jpg]

Extract this receipt as JSON matching the schema below.
Rules:
- Copy numbers exactly as printed; do not compute missing ones.
- If a field is unreadable, use null. Never guess.
- unit_price is the price for one item.

Schema:
{"merchant": string,
 "items": [{"name": string, "qty": integer,
            "unit_price": number}],
 "subtotal": number, "tax": number, "total": number}
```
*A prompt template, not run against a model here. Ask for printed values only and allow null, so the model has a sanctioned way to say it cannot read something.*

**Predict:** The model returns valid JSON, but reads the granola bowl as 3.75 instead of 8.75 (a 3 and an 8 look alike in small print). Which check catches it, and by how much is it off?

*Answer:* The schema check passes: 3.75 is a number. The arithmetic check fails: the item lines sum to 9.00 + 3.80 + 3.75 = **16.55**, while the printed subtotal is **21.55**, a gap of exactly 5.00. Subtotal plus tax still equals the total (21.55 + 1.72 = 23.27), so that check alone would have missed it.

**Animation: Validating the extracted receipt**
1. Illustrative scenario, not a recorded model run: the reply parsed and matched the schema, so the structural check is done. Now the receipt checks itself.
2. Recompute each line: 2 x 4.50 = 9.00, 1 x 3.80 = 3.80, and the misread 1 x 3.75 = 3.75.
3. The line sum is 16.55, but the printed subtotal is 21.55. A difference of 5.00 flags the error.
4. Subtotal plus tax equals the total (21.55 + 1.72 = 23.27), so the second check passes. Only the line items are wrong.
5. Retry with a crop of the item lines (more pixels per digit) and the error message, or send to a person. The second reply reads 8.75, the sum is 21.55, and the receipt is saved.

**Animation: Extract, check, retry**
1. The app sends the image first, then the instructions and schema.
2. The model returns JSON. It parses, so structure is fine.
3. The validator recomputes the sums and finds the gap of 5.00.
4. The app crops the item lines and asks again, quoting the failed check.
5. Now every check passes. If the retry had failed again, the right move is a human review queue, not a third guess.

> **key:** Validate meaning, not just shape. Documents carry their own checksums: line items sum to a subtotal, subtotal plus tax equals the total, dates fall in a plausible range. Use them.

> **warn:** Do not ask the model to fill in a missing total by computing it. Then the arithmetic check compares the model with itself and can never fail.

**Quiz:** Which extraction error would the two arithmetic checks in this lesson NOT catch?
A. A unit price misread from 8.75 as 3.75
B. The merchant name misread as a similar name
C. A subtotal misread from 21.55 as 27.55
D. A total misread from 23.27 as 28.27

*Answer:* B. The merchant name misread as a similar name. Price, subtotal and total errors all break one of the sums. The merchant name takes part in no arithmetic, so it needs another check, such as matching against a known merchant list, or human review.

## Lesson 8: Where VLMs fail and how they are evaluated

Both providers' docs list the same weak spots: **counting** (approximate, especially many small objects), **rotated or very small images and text**, and **spatial reasoning** (precise positions; OpenAI's guide gives chess positions as an example). Anthropic's docs add that coordinates returned are approximate and refer to the resized image.

The paper "Vision language models are blind" ([Rahmanzadehgervi et al., 2024](https://arxiv.org/abs/2407.06581)) made this concrete with BlindTest: 7 simple tasks such as whether two circles overlap, how many times two lines cross, and which letter in a word is circled.

**Animation: BlindTest: tasks that are trivial for people**
1. Across the 7 tasks, the four VLMs tested (GPT-4o, Gemini-1.5 Pro, Claude 3 Sonnet, Claude 3.5 Sonnet) averaged 58.07% accuracy. The best, Claude 3.5 Sonnet, scored 77.84%.
2. The authors report near-100% accuracy when much more space separates the shapes and letters. Failures concentrate where primitives overlap or sit close together.

Why? The paper's linear-probing experiments (as in the CLIP course, a simple linear classifier trained on the encoder's features: if it succeeds, the information is in the features) found the vision encoders' features contain enough information to solve BlindTest, but the language model fails to decode it into the right words. Combine that with what you now know: patches are flattened into a sequence, images may be downscaled, and fine positions must be recovered from position embeddings and then written out as numbers in some coordinate frame (lesson 5). Overlapping thin lines are exactly the case where this is fragile.

**Animation: Where a fine detail can be lost**
1. Downscaling: a thin line or 6 px digit may shrink below one patch. Fix: crop, or use a higher tier or detail setting.
2. Patching: two close shapes can fall in the same 14 or 28 px patch, so their relation is packed inside one vector.
3. Decoding: BlindTest's probes suggest the information often survives the encoder, but the language model fails to turn it into the right answer.

**Benchmarks** measure different skills, so pick the one that matches your task.

**DocVQA** (document visual question answering) has 50,000 questions on 12,000+ document images. It is scored with ANLS, average normalized Levenshtein similarity (the OCR course covers it in depth; here is the short version). The Levenshtein distance is the fewest single-character insertions, deletions and substitutions that turn one string into another; dividing by the longer string's length gives a value from 0 to 1. Each answer scores 1 minus that value, or 0 if the value is 0.5 or more, and the scores are averaged. So a near-miss caused by an OCR typo is not scored as zero: reading 23.27 as 23.21 is 1 edit in 5 characters and scores 1 minus 0.2 = 0.8.

- **[ChartQA](https://arxiv.org/abs/2203.10244)**: 9.6K human-written and 23.1K generated questions about charts that need visual and logical reasoning. Numeric answers count as correct within 5% of the gold value, the reference answer (relaxed accuracy).
- **MMMU** (Massive Multi-discipline Multimodal Understanding and Reasoning): 11.5K college-level questions across 6 disciplines and 30 subjects, with charts, diagrams, maps and chemical structures.

> **warn:** A high benchmark score does not mean the model looked at the image. The BlindTest paper cites prior work finding that 42.9% of MMMU questions can be answered without the image. Build a small eval from your own documents, with the image-free baseline as a control.

**Quiz:** Your receipt extractor scores well on DocVQA-style questions but often miscounts the number of line items on long receipts. What is the most effective fix?
A. Ask the model to count more carefully
B. Switch to detail low to reduce noise
C. Do not rely on the model's count: extract the item list and count it in code, and validate against the printed subtotal
D. Report the DocVQA score instead

*Answer:* C. Do not rely on the model's count: extract the item list and count it in code, and validate against the printed subtotal. Counting is a documented weakness. Turning the count into an extraction task (list every item) and doing the arithmetic in code removes the weak step and gives you a checksum.

**Quiz:** A model scores 70% on a multiple-choice visual benchmark. With the images removed, it scores 62%. What does this tell you?
A. The model is excellent at vision
B. Most of the score comes from text priors and answer options, so the benchmark says little about its visual reading for your use case
C. The benchmark is broken and should be ignored entirely
D. Removing images always lowers scores to chance

*Answer:* B. Most of the score comes from text priors and answer options, so the benchmark says little about its visual reading for your use case. The image-free score is a baseline: only the gap above it (8 points here) can be attributed to looking at the image. This is why image-free controls matter.

> **key:** Treat a VLM as a strong but fallible reader: it can lose detail in the resize or fail to decode what its encoder kept, so give it legible pixels, ask for fields it can copy rather than compute, and verify with rules the document itself provides.

## Lesson 9: Hallucination: describing what is not there

Show a VLM a photo of a dining table with plates, cups, a bottle and one person, and ask for a description. A typical failure: *"A person eats at a table set with plates, a cup, a fork and a glass of wine."* There is no fork and no wine glass. This is **object hallucination**: the output names objects that are not in the image.

It is the failure that most often reaches users of captioning and extraction systems, because the sentence reads perfectly. Lesson 8 covered errors of *perception* (miscounting, losing a thin line). Hallucination is different: the model adds content the image never supported.

Why does it happen? A VLM's language model was trained to predict likely next words, and in its training text "dining table" is very often followed by "fork". [Rohrbach et al. (2018)](https://arxiv.org/abs/1809.02156) studied captioning models and found that models which hallucinate more tend to make errors driven by **language priors**, the words the text alone makes likely.

[POPE](https://arxiv.org/abs/2305.10355) (Li et al., 2023) checked this for instruction-tuned VLMs on MSCOCO and found that objects which **appear frequently** in visual instruction data, or **co-occur** with objects that are in the image, are the ones most prone to be hallucinated. In the paper's example, among the ten objects that most often co-occur with "dining table", hallucinations in images that really contain a dining table drop notably as co-occurrence frequency drops, for all four models plotted.

**CHAIR** (Caption Hallucination Assessment with Image Relevance), from Rohrbach et al., measures this on captions. Map the caption's words to the 80 MSCOCO object classes (with a synonym list, so "man" maps to person), then compare with the image's annotated objects. **CHAIR**$_i$ is the fraction of mentioned object instances that are hallucinated; **CHAIR**$_s$ is the fraction of captions (sentences) with at least one.

Worked example. Annotated objects: person, dining table, cup, chair. Caption: "A man sits at a dining table with a cup, a fork and a laptop." Mentioned: person, dining table, cup, fork, laptop. Hallucinated: fork, laptop. CHAIR$_i$ = 2 / 5 = **0.4**, and this one sentence counts toward CHAIR$_s$.

$$
\text{CHAIR}_i = \frac{|\{\text{hallucinated objects}\}|}{|\{\text{all objects mentioned}\}|} \qquad \text{CHAIR}_s = \frac{|\{\text{sentences with a hallucinated object}\}|}{|\{\text{all sentences}\}|}
$$
*Both are lower-is-better. They need a fixed object vocabulary (MSCOCO's 80 classes) and annotations of what is really in each image.*

CHAIR depends on how you prompt: the POPE authors found its results move with the wording of the instruction and the length of the captions. **POPE** (Polling-based Object Probing Evaluation) replaces free captions with yes or no questions: *"Is there a <object> in the image?"*

- Half the questions use objects that are present (answer yes), half use absent objects (answer no).
- Absent objects are sampled three ways: **random** (any absent class), **popular** (the most frequent classes in the dataset) and **adversarial** (the classes that most often co-occur with the image's real objects).
- Report accuracy, precision, recall and F1 with yes as the positive class, plus the **yes ratio**, the share of questions answered yes. On MSCOCO the paper used 500 images with more than 3 annotated objects and 6 questions per image.

**Animation: A 10-question POPE poll on the dining-table photo (toy)**
1. Random negatives: absent objects drawn from any class. Model A answers all 10 correctly: accuracy 1.0, yes ratio 0.5.
2. Adversarial negatives: absent objects that usually co-occur with a dining table. Same image, same five yes questions.
3. Model A says yes to fork, knife, spoon and bowl: 4 false positives. Accuracy drops to 0.6 and the yes ratio jumps to 0.9.

**Predict:** Model B is more cautious: it misses the bottle (says no), and on the adversarial set it says yes only to fork. Compute accuracy, precision, recall and yes ratio for model B on the adversarial set. Which model would you ship for a system that must not invent objects?

*Answer:* Model B adversarial: TP = 4, FN = 1, FP = 1, TN = 4. Accuracy 8/10 = **0.8**, precision 4/5 = **0.8**, recall 4/5 = 0.8, F1 0.8, yes ratio **0.5**. Model A: accuracy 0.6, precision 5/9 = 0.556, recall 1.0, F1 0.714, yes ratio 0.9. Model A looked perfect under random sampling, but its precision collapses exactly where language priors push. For a system that must not invent objects, B is the safer choice.

**Animation: Toy POPE scores: random versus adversarial negatives**
1. Accuracy. Under random sampling model A beats model B (1.0 against 0.9). Under adversarial sampling the order flips (0.6 against 0.8).
2. Precision of the yes answers: when the model says an object is there, how often is it? A falls from 1.0 to 0.556; B holds 0.8 or better.
3. Yes ratio. With balanced questions an honest model sits near 0.5. A's 0.9 on the adversarial set is the tell-tale sign of a yes bias.

The real numbers in POPE's Table 3 show the same pattern. The original LLaVA answered yes to over 95% of questions in all three settings, so its accuracy stayed near chance (54.43 random, 50.77 adversarial). InstructBLIP (BLIP-2 from lesson 3 with instruction tuning) was the strongest model tested, yet its accuracy fell from 88.73 under random sampling to 74.37 under adversarial sampling while its yes ratio rose from 55.20% to 68.97%.

The yes ratio is cheap to compute and worth adding to any yes or no eval you build.

> **warn:** POPE probes only whether one of 80 everyday object classes is present. It says nothing about attributes, relations, counts or misread text. In document work hallucination looks different: a plausible total that is not printed, or a field filled in from what receipts usually say. Build probes for your own failure (lesson 11 does this for receipts).

What helps in practice:

- **Ask for evidence.** Have the model quote the exact text it read or return a box for it (lesson 5), so you can crop and check.
- **Allow absence.** Give the schema a null value and say when to use it (lesson 7). Molmo's authors collected "not present" pointing examples so the model learns to answer that an object is absent.
- **Verify against something the model did not write:** the document's own arithmetic (lesson 7), an OCR pass, or a second reading of a crop.
- **Keep outputs short and greedy.** Long free-form descriptions give the prior more room; ask for the fields you need, with deterministic decoding.
- **Give it legible pixels.** Crops and higher resolution (lesson 4) remove the ambiguity that priors fill in.
- **Run the image-free control** from lesson 8: if the answer does not change when the image is blank, it came from the prior.

> **key:** Hallucination is the language model's prior winning over weak visual evidence. Measure it with balanced yes or no probes that include co-occurring negatives, watch the yes ratio, and design outputs (quotes, boxes, nulls) that can be checked.

**Quiz:** A team reports 96% accuracy on POPE with random negatives and concludes their VLM does not hallucinate. What is the most important thing to check next?
A. Accuracy on the popular and adversarial splits, together with the yes ratio
B. Whether the model was trained on MSCOCO
C. The CHAIR score with a longer caption prompt
D. Accuracy with a larger batch size

*Answer:* A. Accuracy on the popular and adversarial splits, together with the yes ratio. Random negatives are the easiest: absent objects are unrelated to the scene. Hallucination shows up when the absent object co-occurs with what is there, so the adversarial split and the yes ratio reveal it. POPE's own table shows accuracy dropping from random to adversarial for every model.

**Quiz:** Your receipt extractor sometimes returns a tip amount on receipts that have no tip line. Which change most directly targets this?
A. Raise the image resolution
B. Make tip nullable, tell the model to use null when no tip line is printed, and add a check that a non-null tip appears in the subtotal and total arithmetic
C. Ask the model to be more careful
D. Switch to a model with a higher POPE adversarial score

*Answer:* B. Make tip nullable, tell the model to use null when no tip line is printed, and add a check that a non-null tip appears in the subtotal and total arithmetic. This is document hallucination driven by the prior that receipts often have tips. A sanctioned null plus a check grounded in the receipt's own arithmetic catches it. Higher resolution helps misreads, not invented fields; POPE measures everyday objects, not receipt fields.

## Lesson 10: Lab: what a contrastive image encoder can and cannot tell apart

Most open VLMs start from a CLIP-family encoder: LLaVA from CLIP ViT-L, Idefics2 from SigLIP-SO400M. The [SigLIP 2 paper](https://arxiv.org/abs/2502.14786) lists "extracting visual representations for VLMs" among the uses it improves. So before blaming the language model for a misread chart, check what the encoder's features even contain.

This lab runs **SigLIP 2 base** (patch 16, 224 x 224 input, so 14 x 14 = 196 patch tokens of 768 numbers) on CPU with 2 threads, on seven synthetic images rendered with Pillow: a bar chart (North 30, South 70), the same chart with the **values swapped**, with the **labels swapped**, with **red bars**, a **line chart** of the same data, and two copies of lesson 7's receipt that differ only in the total, **23.27 and 28.27**. No VLM runs here.

```
import torch
from PIL import Image
from transformers import AutoModel, AutoProcessor
torch.set_num_threads(2)
mid = "google/siglip2-base-patch16-224"
model, proc = AutoModel.from_pretrained(mid).eval(), AutoProcessor.from_pretrained(mid)
names = ["bar_n30_s70", "bar_n70_s30", "receipt_2327", "receipt_2827"]
ims = [Image.open(f"imgs/{n}.png").convert("RGB") for n in names]
with torch.no_grad():
    out = model.vision_model(**proc(images=ims, return_tensors="pt"))
pooled = torch.nn.functional.normalize(out.pooler_output, dim=-1)
grid = out.last_hidden_state                       # (4, 196, 768): 14 x 14 patches
for a, b in [(0, 1), (2, 3)]:
    pc = torch.nn.functional.cosine_similarity(grid[a], grid[b], dim=-1)
    print(names[a], names[b], "pooled cos", round(float(pooled[a] @ pooled[b]), 4),
          "patches below 0.9:", int((pc < 0.9).sum()), "min", round(float(pc.min()), 3))

# bar_n30_s70 bar_n70_s30 pooled cos 0.9992 patches below 0.9: 87 min 0.097
# receipt_2327 receipt_2827 pooled cos 0.9999 patches below 0.9: 2 min 0.795
```
*Pooled embedding versus the patch grid for two pairs of images. The comment lines are the real output of one run on synthetic images (CPU, 2 threads). The full script also scores captions and the other pairs.*

**Predict:** The bar chart and its value-swapped twin say opposite things: South leads in one, North in the other. Guess the cosine similarity of their pooled SigLIP 2 embeddings (1.0 means identical direction).

*Answer:* **0.9992.** Swapping the labels instead gives 0.9996, and changing the receipt total from 23.27 to 28.27 gives **0.9999**. For comparison, recolouring the bars gives 0.9827, switching to a line chart 0.9533, and chart against receipt 0.6703. The pooled vector encodes what kind of image this is, not which bar is taller.

**Animation: Pooled SigLIP 2 similarity for six image pairs**
1. Cosine similarity of pooled embeddings. Five pairs look almost identical; only chart against receipt stands out.
2. The same data as distance, 1 minus cosine. Colour and chart type move the embedding 20 to 60 times more than swapping which bar is taller does.

Captions tell the same story. Scoring each image against two candidate captions with SigLIP's sigmoid (probability that the caption matches):

- "South bar is taller" against "North bar is taller": 0.972 against 0.975 on the chart where South **is** taller, and 0.974 against 0.976 on the swapped chart. Both pick the same caption, by a hair: no information.
- "blue bars" against "red bars": 0.80 against 0.12 on the blue chart, 0.08 against 0.88 on the red one. Clear.
- "a bar chart" against "a line chart": 0.84 against 0.13 on the bar chart, 0.30 against 0.66 on the line chart. Clear.
- "total of 23.27" against "total of 28.27": 0.172 against 0.156 on the 23.27 receipt, 0.157 against 0.149 on the 28.27 one. Both lean the same way: no information.

Colour and chart type are the kind of thing web alt-text mentions; which bar is taller and the exact digits of a total rarely are.

**Animation: Patch-by-patch similarity: chart versus value-swapped chart**
1. One run on synthetic images. Cosine between matching patch tokens of the two charts, the 12 x 12 interior of the 14 x 14 grid (four hidden border cells also dip, to 0.39 to 0.75). Faint cells changed; full colour means near 1.
2. 32 interior cells fall below 0.5, nearly all in the plot area where the bars and value labels moved; one sits in background by the title. The North and South labels at the bottom stay near 1.
3. Some changed cells lie in empty background near the bars: every transformer layer mixes information across patches, so a local change spreads to neighbours.

The grid tells a different story from the pooled vector. Between the two charts, 87 of the 196 patch tokens have cosine below 0.9 (64 below 0.8, minimum 0.10): the information about which bar is taller **is** in the patch features. This is why lesson 1 keeps the grid instead of the pooled vector, and why the BlindTest paper of lesson 8 could recover answers with linear probes.

The receipts are harder. Only 2 patches fall below 0.9 (minimum 0.795). The image was rendered at 448 x 448 with 28 px text and the processor shrinks it to 224 x 224, so each digit is about 10 px tall, smaller than one 16 px patch. The 3-to-8 change falls on one column of patches and straddles two rows, and those two patches are the only ones below 0.9. Resolution, lesson 4's lever, decides whether the encoder sees the digit at all.

> **key:** A pooled contrastive embedding keeps what captions talk about (type, colour, topic) and nearly erases what they do not (which bar is taller, the exact digits). The patch grid keeps more, but only at enough pixels per character. A VLM can read a chart only if all three hold: grid features, enough resolution, and a language model trained to decode them.

> **warn:** Limits: one run of one small encoder at 224 px on seven synthetic images, with no VLM. These numbers show what changes in the features, not what a full VLM would answer. Larger encoders and VLM-specific ones (higher resolution, native aspect ratio) will do better on the receipt. Re-run the script with your own images before drawing conclusions.

**Quiz:** You plan to find duplicate charts in a report archive with pooled SigLIP 2 embeddings and a cosine threshold of 0.99. What does this lab predict?
A. It will separate charts whose bars are swapped, since their patches differ
B. It will treat many charts with the same layout but different values as duplicates, because pooled similarity stays above 0.999
C. It will fail only on colour changes
D. It will work if you lowercase the captions

*Answer:* B. It will treat many charts with the same layout but different values as duplicates, because pooled similarity stays above 0.999. Values swapped gave 0.9992 and a different total 0.9999, both above 0.99. Pooled embeddings find same-looking charts, not same-data charts. Compare extracted values (or patch features) instead.

**Quiz:** Why did the receipt digit change move only 2 of 196 patches, while the bar swap moved 87?
A. SigLIP 2 ignores text
B. Receipts use a different tokenizer
C. The receipt's total is in the last row, which the encoder masks
D. The receipt was shrunk to 224 px, so each digit covers less than one 16 px patch and the change is tiny in pixel terms; the bars cover large areas

*Answer:* D. The receipt was shrunk to 224 px, so each digit covers less than one 16 px patch and the change is tiny in pixel terms; the bars cover large areas. Swapping bars changes thousands of pixels; changing one 10 px digit changes a few dozen. Patch features can only reflect what survives the resize, which is why document VLMs spend tokens on resolution.

## Lesson 11: Lab: an eval for your own images, pixel budgets and baselines

Before trusting any VLM on your documents, build a small eval: gold answers, metrics that match the business cost of an error, several conditions, and controls. This lab builds four pieces:

1. **Pixel budgets**: compute Qwen2.5-VL's visual-token count for any image from its released config.
2. **The VLM call**: code for running Qwen2.5-VL with a pixel budget, labelled *not run*, because no VLM was run for this course.
3. **Scoring**: exact match, ANLS and relaxed accuracy, computed by hand.
4. **A baseline that did run**: OCR-then-LLM, a local 8B text model (qwen3:8b through Ollama) reading OCR-style text with injected errors.

Qwen2.5-VL's `preprocessor_config.json` holds the budget: `patch_size` 14, `merge_size` 2, `min_pixels` 3,136 and `max_pixels` 12,845,056. Divide by 28 x 28 = 784 pixels per merged token and those are **4 and 16,384 tokens**, the default range the model card states. The model's `config.json` gives the vision width (1,280, so a 2 x 2 merge is 5,120 numbers) and the language model width (3,584).

The processor's `smart_resize` rounds each side to the nearest multiple of 28. If the area exceeds `max_pixels` it scales both sides down by the same factor and floors to 28; if the area is below `min_pixels` it scales up and rounds up. Then tokens = (height / 28) x (width / 28).

```
import math, json
pp = json.load(open('preprocessor_config.json'))  # from the Qwen2.5-VL checkpoint
F = pp['patch_size'] * pp['merge_size']           # 14 * 2 = 28

def smart_resize(h, w, mn, mx):                   # as in transformers' Qwen2-VL processor
    hb, wb = round(h / F) * F, round(w / F) * F
    if hb * wb > mx:
        b = math.sqrt(h * w / mx)
        hb, wb = max(F, math.floor(h / b / F) * F), max(F, math.floor(w / b / F) * F)
    elif hb * wb < mn:
        b = math.sqrt(mn / (h * w))
        hb, wb = math.ceil(h * b / F) * F, math.ceil(w * b / F) * F
    return hb, wb

def visual_tokens(w, h, mn=pp['min_pixels'], mx=pp['max_pixels']):
    hb, wb = smart_resize(h, w, mn, mx)
    return (wb, hb), (hb // F) * (wb // F)        # one token per 28 x 28 block

print(pp['min_pixels'] // F**2, pp['max_pixels'] // F**2)
for w, h in [(1920, 1080), (3024, 4032), (1344, 672), (40, 30)]:
    print((w, h), visual_tokens(w, h), visual_tokens(w, h, 256 * F * F, 1280 * F * F))

# 4 16384
# (1920, 1080) ((1932, 1092), 2691) ((1316, 728), 1222)
# (3024, 4032) ((3024, 4032), 15552) ((840, 1148), 1230)
# (1344, 672) ((1344, 672), 1152) ((1344, 672), 1152)
# (40, 30) ((84, 56), 6) ((532, 392), 266)
```
*Visual tokens (excluding the two vision start and end markers) under the default budget and under min 256 / max 1280 tokens. Real output, using the config file from the Qwen2.5-VL-7B-Instruct checkpoint.*

**Predict:** With the default config, does Qwen2.5-VL downscale a 12-megapixel 3024 x 4032 phone photo? How many visual tokens does it cost?

*Answer:* No. Both sides are already multiples of 28 and 3024 x 4032 = 12,192,768 pixels is under the 12,845,056 cap, so it keeps native resolution and costs 108 x 144 = **15,552** tokens (plus 2 markers). With `max_pixels` = 1280 x 28 x 28 it becomes 840 x 1148 and **1,230** tokens. Note also the tiny 40 x 30 image: the 256-token *minimum* scales it **up** to 532 x 392. Budgets work in both directions.

**Animation: Qwen2.5-VL visual tokens under three pixel budgets**
1. Default budget (4 to 16,384 tokens): every image keeps roughly its native size, so the photo costs 15,552 tokens.
2. min 256, max 1280 tokens (the model card's example): large images are shrunk to about 1,230 tokens; the receipt already fits and is unchanged.
3. max 512 tokens: everything shrinks, including the receipt (896 x 448). Reading small print is now at risk. Measure accuracy at each budget before choosing.

```
# NOT RUN: a template, not a recorded model run.
# Based on the Qwen2.5-VL-7B-Instruct model card (transformers + qwen-vl-utils).
from transformers import Qwen2_5_VLForConditionalGeneration, AutoProcessor
from qwen_vl_utils import process_vision_info

mid = "Qwen/Qwen2.5-VL-7B-Instruct"
model = Qwen2_5_VLForConditionalGeneration.from_pretrained(mid, torch_dtype="auto", device_map="auto")
proc = AutoProcessor.from_pretrained(mid, min_pixels=256 * 28 * 28, max_pixels=1280 * 28 * 28)

def ask(image_path, question):
    msgs = [{"role": "user", "content": [{"type": "image", "image": image_path},
                                         {"type": "text", "text": question}]}]
    text = proc.apply_chat_template(msgs, tokenize=False, add_generation_prompt=True)
    images, videos = process_vision_info(msgs)
    inputs = proc(text=[text], images=images, videos=videos, return_tensors="pt").to(model.device)
    n_visual = int(inputs["image_grid_thw"].prod()) // 4   # patches / (2 x 2 merge)
    out = model.generate(**inputs, max_new_tokens=128, do_sample=False)
    answer = proc.batch_decode(out[:, inputs["input_ids"].shape[1]:], skip_special_tokens=True)[0]
    return answer, n_visual
```
*How the VLM half of the eval would run. Not run here; it follows the model card. image_grid_thw holds (frames, height/14, width/14), so its product over 4 is the visual-token count to log next to every answer.*

**Eval design.** Take 20 of your own receipts or forms and write gold values per field. Normalize before comparing: strip currency symbols and thousands separators, fix the decimal format. Then run each image under several conditions and log answer, visual tokens and latency:

- low budget (`max_pixels` = 256 x 28 x 28),
- high budget (1280 x 28 x 28 or more),
- the totals block cropped at full resolution,
- the **image-free control** from lesson 8: the same question with a blank image. Anything it gets right was answerable from priors.

Plot accuracy against tokens and latency per condition. That curve, not a benchmark score, chooses your budget.

**Metrics.** Field **exact match** after normalization is the business metric for money and IDs. **ANLS** (recalled from lesson 8; the OCR course defines it in full) gives partial credit to near-miss strings. ChartQA's **relaxed accuracy** counts a number correct when it is within 5% of the gold value, which [its authors](https://arxiv.org/abs/2203.10244) adopted because their chart data was extracted automatically. Each metric forgives different errors, so compute all three and know which one you report.

```
def lev(a, b):                         # edit distance, one row at a time
    prev = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        cur = [i]
        for j, cb in enumerate(b, 1):
            cur.append(min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (ca != cb)))
        prev = cur
    return prev[-1]

def anls(pred, gold, tau=0.5):         # DocVQA style, one gold answer
    p, g = pred.strip().lower(), gold.strip().lower()
    nl = lev(p, g) / max(len(p), len(g))
    return 1 - nl if nl < tau else 0.0

def num(s):
    try: return float(s.replace(",", ""))
    except ValueError: return None

def relaxed(pred, gold, tol=0.05):     # ChartQA: numbers within 5 percent
    p, g = num(pred), num(gold)
    if p is None or g is None: return float(pred.strip().lower() == gold.strip().lower())
    return float(abs(p - g) <= tol * abs(g))

def exact(pred, gold):                 # the business metric for money
    p, g = num(pred), num(gold)
    return float(p is not None and g is not None and abs(p - g) < 0.005)

for pred, gold in [("23.21", "23.27"), ("24.4", "23.27"), ("5319", "53.19"), ("28.75", "29.75")]:
    print(pred, gold, exact(pred, gold), round(anls(pred, gold), 2), relaxed(pred, gold))

# 23.21 23.27 0.0 0.8 1.0
# 24.4 23.27 0.0 0.0 1.0
# 5319 53.19 0.0 0.8 0.0
# 28.75 29.75 0.0 0.8 1.0
```
*The three metrics by hand. Real output: columns are exact match, ANLS, relaxed accuracy. Relaxed accuracy accepts 24.4 for 23.27 (4.9% off); ANLS gives 0.8 to a total 100 times too large.*

**The baseline that ran.** OCR-free models (Donut, introduced in the OCR course's lesson 10, and Pix2Struct, which pretrains by parsing masked web screenshots into simplified HTML) compete with the older route: OCR the page, then let a text model read the OCR output. The OCR course's lab runs that route at scale (30 invoices, three error rates); here it is a small baseline for the VLM eval, asking what the reading model does with OCR **errors**.

Setup: 10 fictional receipts with random items, 8% tax, and gold subtotal, tax and total. Each is rendered as OCR-style text twice: clean, and with one injected error type (2 receipts each): a confusable digit in the total, the decimal point dropped from the total, letters for digits in the subtotal (O for 0, l for 1), the total split onto a later line, and the total line missing. qwen3:8b ran with thinking off, temperature 0 and JSON output, one request at a time.

```
import json, urllib.request

PROMPT = '''Below is OCR text from a receipt. Extract JSON {"subtotal": string or null, "tax": string or null, "total": string or null}.
Rules: copy each number exactly as printed in the OCR text; do not compute or correct anything; if a field is missing or unreadable use null.

OCR text:
"""
%s
"""'''

def extract(ocr_text):   # one request at a time to a local Ollama server
    body = {"model": "qwen3:8b", "stream": False, "think": False, "format": "json",
            "options": {"temperature": 0, "seed": 0},
            "messages": [{"role": "user", "content": PROMPT % ocr_text}]}
    req = urllib.request.Request("http://localhost:11434/api/chat",
                                 data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    reply = json.loads(urllib.request.urlopen(req).read())
    return json.loads(reply["message"]["content"])

def consistent(d):       # subtotal + tax == total, all three parseable
    try: s, t, T = (float(d[k]) for k in ("subtotal", "tax", "total"))
    except (TypeError, ValueError): return False
    return abs(s + t - T) < 0.005
```
*The extraction call and the arithmetic check used in the run (the receipt generator and error injection are omitted for space).*

**Animation: OCR-then-LLM on 10 receipts: clean versus injected errors**
1. One run (temperature 0) on 10 synthetic receipts. Clean OCR text: all 10 totals exact, and the subtotal + tax = total check flags nothing.
2. One injected error per receipt: exact match falls to 0.4, but ANLS (0.72) and relaxed accuracy (0.5) hide part of the damage. The check flags 8 of 10 receipts.

What the model did, receipt by receipt: it **copied every misread faithfully**, as told (28.75 for 29.75, 17.31 for 12.31, 5319 and 3078 with the decimal lost, 5O.25 with a letter O). It joined the split total line correctly, and returned **null** for both missing totals.

The metrics disagree. Relaxed accuracy counts 28.75 as correct for 29.75 (3.4% off). ANLS gives 0.8 to 5319, a total 100 times too large. Exact match says 4 of 10, which is the truth for a payments system. The arithmetic check flagged all 6 wrong totals, plus the 2 receipts whose subtotal held letters; the 2 unflagged noisy receipts were correct.

The text model cannot recover what OCR destroyed. A VLM reading the pixels skips the OCR stage and so avoids these injected errors, but it can still misread a digit itself (lesson 7's 8 read as 3). No VLM ran here; which route errs less on your documents is what your eval should measure.

**Predict:** Same 10 noisy texts, but a loose prompt: "What is the receipt total? Answer as JSON." with no copy-exactly or null rules. Predict what happens to the two receipts whose total line is missing, and to the dropped decimals.

*Answer:* In one run, the model **computed** the missing totals: 60.97 and 53.78, equal to subtotal + tax and to the gold values, but not printed anywhere. It repaired one dropped decimal (53.19) and left the other (3078). Exact match now looks better, yet the numbers are no longer readings, and the arithmetic check becomes circular (lesson 7's warning): a computed total always passes. Rules in the prompt change what your metrics mean.

> **warn:** Pick the metric by the cost of an error. ANLS and relaxed accuracy are fair for benchmarks whose gold answers are themselves noisy; for money, dates and IDs report exact match after normalization, plus the share of outputs your checks flag.

> **tip:** Reuse the harness unchanged when you swap the extractor: OCR-then-LLM, a VLM at three budgets, a fine-tuned VLM (next lesson). Same gold file, same normalization, same metrics, plus visual tokens and latency per call.

**Quiz:** Your VLM eval shows 0.93 ANLS on receipt totals. The finance team asks whether it is safe to auto-approve. What should you report first?
A. The ANLS score, since 0.93 is high
B. Relaxed accuracy, since totals are numbers
C. Exact match after normalization, and how many errors the arithmetic check catches
D. The POPE score of the model

*Answer:* C. Exact match after normalization, and how many errors the arithmetic check catches. ANLS gives 0.8 credit for a dropped decimal and relaxed accuracy forgives 5%. For money only exact values count, and the check's catch rate tells you how many wrong totals would slip through.

**Quiz:** In the image-free control, the model answers 30% of your questions correctly with a blank image. What does that mean?
A. The vision encoder is broken
B. The model is 30% accurate on images
C. You should lower the pixel budget
D. About 30% of the eval is answerable from priors or the question itself, so improvements on those items say nothing about reading

*Answer:* D. About 30% of the eval is answerable from priors or the question itself, so improvements on those items say nothing about reading. Questions that a blank image answers (a currency code, a common tax rate) test the language prior. Report accuracy on the items the control gets wrong, or remove the giveaways.

## Lesson 12: Fine-tuning a VLM for your documents

Prompting, crops and validation fix a lot. Fine-tuning is worth it when your eval shows a failure that persists: one form type the base model keeps misreading, a script or language it reads poorly, an output format it will not follow, or a cost target that only a smaller model meets. The eval from lesson 11 is both the reason to start and the measuring stick for the result.

Tiny example: a few hundred labelled receipts from your stores, each an image plus the gold JSON. You want a small open VLM to output that JSON, exactly.

**Data format.** Each example is a chat: the user turn holds an image placeholder and the instruction, the assistant turn holds the gold answer. **Loss only on the answer tokens**, as in LLaVA, which trains the model to predict the assistant's answers and where to stop (lesson 2).

Hugging Face TRL's `SFTTrainer` accepts vision datasets with an `image` or `images` column. For prompt-completion data, loss on the completion only is the default. Its docs warn that truncating a VLM example can cut image tokens and break training, and recommend `max_length=None` unless you have checked that truncation never removes them. TRL also allows mixing text-only examples into a vision dataset.

```
# One training example in TRL's conversational vision format (prompt-completion).
example = {
    "images": [receipt_image],                       # a PIL image
    "prompt": [{"role": "user", "content": [
        {"type": "image"},
        {"type": "text", "text": "Extract subtotal, tax and total as JSON. "
                                 "Copy numbers exactly; use null if unreadable."}]}],
    "completion": [{"role": "assistant", "content": [
        {"type": "text", "text": '{"subtotal": "21.55", "tax": "1.72", "total": "23.27"}'}]}],
}
```
*The image goes in the images column; the placeholder in the prompt marks where its visual tokens go. The completion is exactly the string you want back.*

**What to train.** Lesson 3's ablations and lesson 2's recipes give the options:

- **Projector only** (like LLaVA's stage 1): cheapest, aligns features to the LLM, leaves the reading skill of both big models unchanged.
- **LoRA on the language model** (the LoRA course covers the mechanics): the common choice for teaching output format and field semantics. Idefics2 found adapting the backbones with LoRA beat keeping them frozen (69.5 against 60.3 average) and stayed stable where full unfreezing diverged.
- **The vision encoder too**: when the problem is seeing, not saying. For InternVL 1.2 the authors trained the vision encoder together with the MLP specifically to add high-resolution processing and OCR ability. The vision fine-tuning course covers ViT fine-tuning recipes such as per-layer learning rates.

**Animation: Three ways to fine-tune Qwen2.5-VL on receipts**
1. All parts start frozen. Whatever you train, the loss is computed only on the answer tokens.
2. Option 1: train only the merger. Cheap, but the encoder's reading and the LLM's output habits stay as they were.
3. Option 2: add LoRA adapters to the language model; merger and encoder stay frozen, as in the code below. Teaches format and field meaning; the frozen base weights limit forgetting.
4. Option 3: also adapt the vision encoder, when the failure is perception (a script or print style it cannot see). Most memory, most risk of forgetting.

**Memory follows sequence length**, and images dominate it. Lesson 11's receipt at native size costs 1,152 visual tokens; the JSON answer is a few dozen text tokens. At the batch size of 2 in the code below that is about 2,300 visual tokens per forward pass, and a batch of 8 would be over 9,000. Cap the budget during training with the processor's `min_pixels` and `max_pixels`, and train at the budget you will serve at: the budget sets how many pixels each character gets, and lesson 11's harness is how you measure accuracy at each budget (this course ran no VLM, so it reports no such measurement).

```
# Not a recorded training run: illustrative settings, not tuned.
from peft import LoraConfig
from transformers import AutoProcessor
from trl import SFTConfig, SFTTrainer

mid = "Qwen/Qwen2.5-VL-3B-Instruct"
# Train at the pixel budget you will serve at (lesson 11).
proc = AutoProcessor.from_pretrained(mid, min_pixels=256 * 28 * 28, max_pixels=1280 * 28 * 28)

trainer = SFTTrainer(
    model=mid,
    processing_class=proc,
    train_dataset=train_ds,              # examples like the one above
    args=SFTConfig(
        output_dir="receipts-lora",
        max_length=None,                 # never truncate away image tokens
        num_train_epochs=2,
        per_device_train_batch_size=2,
        gradient_accumulation_steps=8,
        learning_rate=1e-4,
        bf16=True,
    ),
    # LoRA on the language model's attention projections only; the Qwen2.5-VL
    # vision blocks name theirs qkv and proj, so these names do not match them.
    peft_config=LoraConfig(r=16, lora_alpha=32,
                           target_modules=["q_proj", "k_proj", "v_proj", "o_proj"]),
)
trainer.train()
```
*A LoRA fine-tune with TRL and PEFT, following TRL's SFTTrainer docs. Not run here. Check argument names against the TRL version you install; these APIs move quickly.*

**A worked plan.**

1. Split by **merchant**, not by receipt: two receipts from one shop share a layout, and splitting them across train and test inflates scores.
2. Run lesson 11's harness on the test split *before* training: exact match per field, flagged share, image-free control.
3. Train LoRA at your serving pixel budget; keep a validation split for stopping.
4. Re-run the harness on the test split, and on a **held-out general set** (a few hundred mixed questions the base model answered well) to check for forgetting. BLIP-2 kept its LLM frozen partly to avoid catastrophic forgetting; with LoRA the base weights stay frozen too, but measure rather than assume.
5. Read the remaining errors. If they are misread digits, more pixels or option 3 may help; if they are format slips, more examples of the format.

> **warn:** Synthetic receipts are useful for format and arithmetic coverage, but a model tuned only on clean renders can learn your renderer's font. Keep real scans in the test split, and report results on them separately.

**Quiz:** You fine-tune on 600 receipts from 40 merchants, splitting 80/20 at random by receipt. Test exact match is 0.98, but on receipts from a newly onboarded merchant it is 0.71. What went wrong?
A. Layout leakage: test receipts shared merchants (and layouts) with training, so the test split measured memorized layouts, not reading
B. The learning rate was too high
C. LoRA cannot learn new layouts
D. The pixel budget was too high

*Answer:* A. Layout leakage: test receipts shared merchants (and layouts) with training, so the test split measured memorized layouts, not reading. Receipts from one merchant share a template. A random split puts the same templates in train and test, so the score overstates generalization. Split by merchant so test layouts are unseen.

**Quiz:** A colleague sets max_length=1024 in SFTConfig to speed up training on full-page invoice images. What risk does TRL's documentation warn about?
A. The learning rate schedule resets
B. The model will only output 1,024 characters
C. LoRA adapters cannot be saved
D. Truncation can cut image tokens out of the sequence, causing errors during training

*Answer:* D. Truncation can cut image tokens out of the sequence, causing errors during training. A full page can cost thousands of visual tokens (lesson 11). Truncating to 1,024 tokens can remove part of them. The docs recommend max_length=None unless you have verified truncation never removes image tokens.

> **key:** Fine-tune only after an eval shows a persistent failure, train the smallest part that fixes it (usually LoRA on the LLM), split data by layout, train at the pixel budget you will serve, and re-run the same eval plus a general set to catch forgetting.

## Sources

- [Liu et al., Visual Instruction Tuning (LLaVA), arXiv 2304.08485](https://arxiv.org/abs/2304.08485)
- [Liu et al., Improved Baselines with Visual Instruction Tuning (LLaVA-1.5), arXiv 2310.03744](https://arxiv.org/abs/2310.03744)
- [LLaVA-NeXT blog: improved reasoning, OCR, and world knowledge](https://llava-vl.github.io/blog/2024-01-30-llava-next/)
- [LLaVA source code (AnyRes grid selection in mm_utils.py)](https://github.com/haotian-liu/LLaVA/blob/main/llava/mm_utils.py)
- [Alayrac et al., Flamingo: a Visual Language Model for Few-Shot Learning, arXiv 2204.14198](https://arxiv.org/abs/2204.14198)
- [Wang et al., Qwen2-VL, arXiv 2409.12191](https://arxiv.org/abs/2409.12191)
- [Anthropic docs: Vision](https://platform.claude.com/docs/en/build-with-claude/vision)
- [Anthropic docs: Coordinates and bounding boxes (resize rule)](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates)
- [OpenAI guide: Images and vision](https://developers.openai.com/api/docs/guides/images-vision)
- [Rahmanzadehgervi et al., Vision language models are blind, arXiv 2407.06581](https://arxiv.org/abs/2407.06581)
- [Mathew et al., DocVQA: A Dataset for VQA on Document Images, arXiv 2007.00398](https://arxiv.org/abs/2007.00398)
- [Yue et al., MMMU benchmark, arXiv 2311.16502](https://arxiv.org/abs/2311.16502)
- [Li et al., BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and LLMs, arXiv 2301.12597](https://arxiv.org/abs/2301.12597)
- [Chen et al., How Far Are We to GPT-4V? (InternVL 1.5), arXiv 2404.16821](https://arxiv.org/abs/2404.16821)
- [Laurençon et al., What matters when building vision-language models? (Idefics2), arXiv 2405.02246](https://arxiv.org/abs/2405.02246)
- [Bai et al., Qwen2.5-VL Technical Report, arXiv 2502.13923](https://arxiv.org/abs/2502.13923)
- [Deitke et al., Molmo and PixMo, arXiv 2409.17146](https://arxiv.org/abs/2409.17146)
- [Li et al., Evaluating Object Hallucination in Large Vision-Language Models (POPE), arXiv 2305.10355](https://arxiv.org/abs/2305.10355)
- [Rohrbach et al., Object Hallucination in Image Captioning (CHAIR), arXiv 1809.02156](https://arxiv.org/abs/1809.02156)
- [Tschannen et al., SigLIP 2, arXiv 2502.14786](https://arxiv.org/abs/2502.14786)
- [Masry et al., ChartQA, arXiv 2203.10244](https://arxiv.org/abs/2203.10244)
- [Qwen2.5-VL-7B-Instruct model card (pixel budgets, transformers usage)](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct)
- [Hugging Face TRL docs: SFT Trainer (vision-language models)](https://huggingface.co/docs/trl/sft_trainer)
- [Lee et al., Pix2Struct: Screenshot Parsing as Pretraining, arXiv 2210.03347](https://arxiv.org/abs/2210.03347)
