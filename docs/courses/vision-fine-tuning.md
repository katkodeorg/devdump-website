# Fine-tuning a vision model (ViT)

How ViT turns an image into patch tokens, how to pick a checkpoint, and how to adapt it: new head, resized position embeddings, schedules, LoRA, VPT, LP-FT and WiSE-FT, with a runnable lab.

Applied AI · Core · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/vision-fine-tuning

Why it matters: ViTs are transformers fine-tuned with standard training practice.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md), [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md)

## What you will learn

- Compute a ViT's sequence length and parameter counts from image size, patch size and model width
- Choose a pretrained checkpoint (supervised AugReg, CLIP-style, MAE, DINOv2) and test the choice with a quick linear probe
- Explain why position embeddings must be interpolated to fine-tune at a higher resolution, and why bicubic is used
- Set up a fine-tuning recipe with the right optimizer and learning rate, warmup, cosine decay, augmentation and layer-wise decay
- Run a fine-tune end to end with clean splits, and diagnose preprocessing, learning-rate, imbalance and resolution failures
- Choose between linear probing, LoRA, VPT, full fine-tuning and LP-FT for a given data and deployment setting
- Explain why fine-tuning distorts features and how WiSE-FT and FLYP keep zero-shot robustness

## Lesson 1: Turning an image into a sequence of patch tokens

Say you have 4,000 labeled food photos in 101 classes and want a classifier. Training a Vision Transformer (ViT) from scratch on that is a bad bet. Dosovitskiy et al. (2020) note that ViT has much less image-specific **inductive bias** than a CNN. Inductive bias means the assumptions an architecture builds in before it sees any data. A CNN slides small filters over the image, so it assumes that nearby pixels belong together and that a pattern means the same thing wherever it appears. In ViT, locality and 2D neighborhood structure are not built into its layers, so it has to learn them from data, and learning them takes many images.

Their own numbers show the effect. The name ViT-B/16 means the Base model size, cutting images into 16x16-pixel patches. The same ViT-B/16, fine-tuned and evaluated on ImageNet, scores 77.91% top-1 (the share of test images whose highest-scoring class is the correct one) when pre-trained on ImageNet-1k (1.3M images, 1,000 classes), 83.97% when pre-trained on ImageNet-21k (about 14M images, 21k classes), and 84.15% on JFT-300M (Google's internal set of about 300M images, 18k classes). Pretraining data size moves accuracy by 6 points.

So the practical recipe is **transfer learning**: start from a checkpoint (a saved copy of a trained model's weights) someone pre-trained on a large dataset, replace its classification layer, and continue training (**fine-tune**) on your small labeled set. Before we can fine-tune well, we need to know exactly what is inside the checkpoint, starting with how an image becomes something a transformer can read.

Recall from the prerequisite: a transformer encoder maps a sequence of vectors to a sequence of vectors of the same size, using attention to mix information between positions. ViT's only new idea is how to make that sequence from pixels.

**Animation: A toy 64x64 image becomes 17 tokens**
1. Toy: a 64x64 RGB image cut into 16x16 patches gives a 4x4 grid, so 16 patches. Each patch holds 16 x 16 x 3 = 768 pixel values. Colors mark the four grid rows.
2. Flatten the grid in raster order (row by row) and project each 768-number patch to a D-dimensional vector with one shared matrix E. The 2D layout is now gone: the transformer sees a list.
3. Prepend one learnable [class] vector (CLS). It belongs to no patch; its job is to collect information from all patches through attention. The sequence is now 16 + 1 = 17 tokens.
4. Add a learnable position embedding to each slot (e0 for CLS, e1 to e16 for patches). Without it, attention could not tell r0c0 from r3c3, because attention treats its inputs as an unordered set.

$$
N = \frac{H W}{P^2}, \qquad \mathbf{z}_0 = [\mathbf{x}_{\text{class}};\, \mathbf{x}_p^1 \mathbf{E};\, \dots;\, \mathbf{x}_p^N \mathbf{E}] + \mathbf{E}_{pos}
$$
*Eq. 1 of the ViT paper. In words: there are N = HW/P^2 patches, and the input z0 is the class vector followed by each flattened patch times E, plus the position table E_pos. Image H x W with C channels, patch size P. E has shape (P^2 C) x D and E_pos has shape (N+1) x D.*

**Predict:** A standard ViT-B/16 checkpoint takes 224x224 RGB images with 16x16 patches. How many tokens does the encoder see, and how many numbers are in one flattened patch?

*Answer:* 224 / 16 = 14 patches per side, so $N = 14 \times 14 = 196$ patches, plus 1 CLS token: **197 tokens**.

One patch is $16 \times 16 \times 3 = 768$ numbers. For ViT-Base the model width is also $D = 768$, so E happens to be a square 768 x 768 matrix. That is a coincidence of this configuration, not a rule: ViT-L/16 (the Large model) also has 768-number patches but $D = 1024$.

Three design choices from the paper matter later when we fine-tune:

- **CLS token.** Like the [class] token of BERT (Bidirectional Encoder Representations from Transformers, Devlin et al., 2018, a transformer encoder for text), a learnable vector is prepended. Its state at the output of the last layer, after a final LayerNorm, is the image representation $\mathbf{y}$. The classification head reads only this vector.
- **Learnable 1D position embeddings.** One learned D-vector per slot (197 of them at 224). The authors report no significant gain from 2D-aware variants.
- **Head.** An MLP with one hidden layer during pre-training, a single linear layer at fine-tuning time.

**Animation: The ViT forward pass, end to end**
1. Input side: a 224x224 image becomes 196 flattened patches, each projected by the same matrix E, then CLS is prepended and position embeddings are added. Result: 197 vectors of size D.
2. The encoder is the pre-norm transformer from the prerequisite course: LayerNorm then multi-head attention, LayerNorm then a 2-layer MLP with GELU (a smooth ReLU), each with a residual add. Every patch can attend to every other patch from layer 1.
3. Only the CLS position is read out. Its final state goes through LayerNorm and then the head. During pre-training the head is an MLP with one hidden layer; for fine-tuning it is a single linear layer.
4. Fine-tuning swaps exactly one box: the pretrained head is thrown away and a fresh D x K layer for your K classes takes its place. Everything else starts from pretrained weights.

> **tip:** In code, the projection E is usually a convolution with kernel size = stride = patch size, for example `nn.Conv2d(3, 768, kernel_size=16, stride=16)` in Hugging Face's `ViTPatchEmbeddings`. Non-overlapping 16x16 windows times one shared weight is exactly a linear map applied to each flattened patch.

**Quiz:** You feed a 384x384 image to a ViT-B/16 (patch size stays 16). How long is the sequence the encoder processes?
A. 197, because the model was built for 224x224 and the extra pixels are cropped
B. 577: a 24x24 grid of patches plus the CLS token
C. 576: one token per patch, since the CLS token is only used at 224
D. 1153, because the patch count scales with the image side length times 3 channels

*Answer:* B. 577: a 24x24 grid of patches plus the CLS token. 384 / 16 = 24 patches per side, so 576 patches, plus CLS: 577. The transformer itself accepts any sequence length (up to memory); what does not fit is the table of 197 position embeddings, which is the subject of lesson 4.

**Quiz:** In Hugging Face's `ViTForImageClassification`, which vector does the classifier read?
A. The average of all 197 output vectors
B. The output at the last patch position, like a decoder LLM
C. The final hidden state at position 0, the CLS token
D. A concatenation of all 196 patch outputs

*Answer:* C. The final hidden state at position 0, the CLS token. The source takes `sequence_output[:, 0, :]` (position 0 is CLS) and passes it to `self.classifier`, a single `nn.Linear(hidden_size, num_labels)`. Averaging patch outputs is a valid alternative design (global average pooling), but it is not what this class does.

## Lesson 2: Where ViT-B/16's 86 million parameters live

Every fine-tuning decision later in this course (which parameters to train, how much memory you need, what a resolution change touches) is easier once you know where the weights sit. ViT-Base, per Table 1 of the paper, has 12 layers, hidden size $D = 768$, MLP size 3072 and 12 attention heads, about 86M parameters. Let's recover that number from the architecture alone.

$$
\underbrace{3(D^2 + D)}_{\text{Q,K,V}} + \underbrace{D^2 + D}_{\text{out}} + \underbrace{(DM + M) + (MD + D)}_{\text{MLP}} + \underbrace{4D}_{\text{2 LayerNorms}}
$$
*Per block, with M = 3072 the MLP width: Q, K, V are three D x D matrices with biases, the output projection is one more, the MLP maps D to M and back, and each of the 2 LayerNorms has a scale and a shift of size D. The number of heads does not appear: heads split the D columns.*

**Animation: Parameters in one ViT-B/16 encoder block**
1. Attention side. Q, K and V are three D x D matrices with biases: 3 x (768 x 768 + 768) = 1,771,776. The output projection adds 590,592. Each LayerNorm has a scale and a shift: 2 x 768 = 1,536.
2. MLP side. fc1 maps 768 to 3072 (2,362,368 with bias) and fc2 maps back (2,360,064). The MLP holds 4,722,432 parameters, about two thirds of the block's 7,087,872.
3. Simplified view of where LoRA will act in lesson 8: it adds a small update next to the query and value matrices only, two of the 768 x 768 weights in this block.

**Predict:** Before the full count: what fraction of all ViT-B/16 parameters do you think sit in the patch projection, CLS token and position embeddings combined?

*Answer:* Under 1%. Embeddings total $590{,}592 + 768 + 151{,}296 = 742{,}656$, which is 0.87% of the 85,798,656 backbone parameters. The 12 encoder blocks hold 99.1%. This is why changing the image resolution (which only reshapes the position table) is cheap in parameters but, as lesson 4 shows, not free in compute.

**Animation: Counting every ViT-B/16 parameter**
1. The four numbers from Table 1 of the ViT paper (layers 12, width 768, MLP 3072; the 12 heads split D and add no parameters) plus patch size 16.
2. Embedding side: E is 768 x 768 plus bias, one CLS vector, and 197 position vectors of size 768.
3. One encoder block, as in the bar chart: two LayerNorms, attention, MLP.
4. Twelve blocks dominate: 85,054,464 of the backbone's 85,798,656 parameters (99.1%). Position embeddings are only 0.18% of it.
5. With a 1000-class head the total is 86,567,656, the paper's "86M". For 101 food classes the head is 768 x 101 + 101 = 77,669 and the total is 85,876,325.

> **key:** A ViT-B/16 backbone is 85.8M parameters, 99% of them in 12 identical blocks of 7.09M each, and two thirds of each block is MLP. The classification head is tiny: 77,669 parameters for 101 classes.

> **warn:** Library checkpoints may differ slightly from this count. Hugging Face's `ViTModel` can include an extra pooler layer (a D x D dense plus tanh); `ViTForImageClassification` builds the backbone without it and reads the raw CLS state. Always check with a parameter count on the actual model rather than trusting a model card.

**Quiz:** You switch from 224x224 to 384x384 inputs on ViT-B/16. Which parameter tensor has to change shape?
A. Every Q, K and V matrix, because the sequence is longer
B. The patch projection E, because there are more patches
C. Only the position embedding table, from 197 x 768 to 577 x 768
D. None: the model handles any resolution without changes

*Answer:* C. Only the position embedding table, from 197 x 768 to 577 x 768. Attention and MLP weights act on each token's D-vector, so their shapes depend on D, not on sequence length. E acts on each 16x16x3 patch, unchanged. Only the learned table has one row per slot, so it must grow from 197 to 577 rows.

**Quiz:** A colleague proposes ViT-B with 16 heads instead of 12 (D stays 768) to get more capacity. How does the parameter count of a block change?
A. It stays the same: each head gets 48 dims instead of 64
B. It grows by one third, since each head has its own Q, K, V
C. It doubles, because attention cost is quadratic
D. It shrinks, because the MLP gets smaller

*Answer:* A. It stays the same: each head gets 48 dims instead of 64. Multi-head attention splits the D = 768 output columns of Q, K and V among the heads. With 16 heads each head has 768 / 16 = 48 dims; the matrices are still 768 x 768. More heads changes how capacity is used, not how many weights exist.

## Lesson 3: Choosing the checkpoint: what pretraining put into the features

Two files can both be called ViT-B/16, have the same 85.8M backbone parameters counted in lesson 2, and still behave very differently when you fine-tune them. Lesson 1 showed that the pretraining *data* moves fine-tuned ImageNet accuracy by 6 points. The pretraining *method* matters as much: it decides whether the frozen features already separate your classes (so a cheap probe works) or only become good once the backbone itself is trained.

This lesson compares four families you will meet on model hubs, then gives a cheap test to run before committing to a long fine-tune.

**Supervised ImageNet-21k, and AugReg.** The original ViT checkpoints were trained to predict ImageNet-21k labels. Steiner et al. ("How to train your ViT?") ran a systematic study of data, augmentation and regularization (AugReg for short) and found that more compute plus AugReg can match models trained on an order of magnitude more data: their ViTs trained on the public ImageNet-21k match or beat counterparts trained on the private JFT-300M. They also found that on a small dataset (Oxford-IIIT Pets, about 3,000 training images) no amount of training time brought a ViT trained from scratch anywhere near a transferred one.

In timm (PyTorch Image Models, a library of pretrained vision models), the part of a model name after the dot is the pretrained tag: `vit_base_patch16_224.augreg_in21k` means the AugReg recipe on ImageNet-21k.

**CLIP and SigLIP (a CLIP variant trained with a sigmoid loss) image towers.** These are trained to match images with their captions; the clip-image-embeddings course covers how. Their frozen features are strong enough that CLIP reports a linear probe as its standard evaluation, and they classify zero-shot from class names. The catch, from Wortsman et al.: standard fine-tuning substantially improves accuracy on the target distribution but often *reduces* robustness to distribution shift. Lessons 8 and 9 are about avoiding that loss. SigLIP 2 ships such towers at four sizes, starting with ViT-B at 86M parameters.

**MAE (masked autoencoders).** He et al. mask a random 75% of the patches, run the encoder on the visible 25% only, and train a small decoder to reconstruct the missing pixels. No labels are used. The resulting features are meant to be fine-tuned: on ImageNet-1k, MAE ViT-B reaches 83.6% fine-tuned but only 68.0% with a linear probe, and the authors note that probe and fine-tune accuracy are largely uncorrelated. Tuning even one block helps a lot: for the 800-epoch ViT-L of their Figure 9, fine-tuning only the last block lifts 73.5% (probe) to 81.0%.

**DINOv2.** Oquab et al. train self-supervised (no labels, no text) on 142M curated images, then distill a 1B-parameter ViT into smaller ones. The stated goal is all-purpose features that work *without* fine-tuning. A linear probe on frozen features reaches 81.1% on ImageNet-1k for ViT-S/14 and 86.5% for ViT-g/14, and full fine-tuning of ViT-g adds only 2.0 points (to 88.5%). The authors conclude that for their models fine-tuning is optional.

**Animation: ImageNet-1k top-1: linear probe vs fine-tuned, by pretraining**
1. MAE ViT-B: 68.0% with a linear probe on frozen features, 83.6% when fine-tuned end to end. A 15.6-point gap: the features are good, but not linearly ready.
2. MAE ViT-L closes some of the gap (75.8% probe, 85.9% fine-tuned) but it is still 10.1 points. Figures from MAE Tables 3 and 12, all at 224 px.
3. DINOv2 ViT-g: 86.5% probe and 88.5% fine-tuned (DINOv2 Table 5), a 2.0-point gap. The pretraining method, not the architecture, sets how much fine-tuning buys.

> **key:** The gap between probe accuracy and fine-tuned accuracy is a property of the checkpoint. A small gap (DINOv2, CLIP-style towers) means frozen features, a probe or a light adapter may be all you need. A large gap (MAE) means plan to train at least the top blocks.

**Animation: A first pass at picking a checkpoint family**
1. Simplified heuristic built from the papers above, not a law. If you need one frozen backbone serving many tasks, start from features designed to work without fine-tuning.
2. If deployment images will drift from your training set and your classes have names, a text-aligned tower keeps a zero-shot head you can fall back on; lessons 8 and 9 show how to fine-tune it without losing robustness.
3. If you will fine-tune end to end anyway, supervised AugReg checkpoints and MAE are strong starting points; MAE in particular needs it, given its weak probe numbers.
4. Whatever the diagram says, confirm on your data: a probe on a few hundred labeled images per candidate takes minutes and catches a bad fit before a long run.

Steiner et al. studied exactly this choice. Adapting every candidate and keeping the best is expensive; picking one checkpoint by its upstream validation score is cheap, and in most of their cases worked as well, with a few notable outliers where trying several paid off. A middle ground costs almost nothing: embed a small labeled slice with each frozen candidate and fit a logistic regression on top. That is a linear probe (lesson 8 treats it as an adaptation method in its own right).

We ran that check with three backbones, on a synthetic task this course uses from lesson 6 on: 5 shape classes, 200 training images, an in-distribution test set and a shifted test set with striped fills and gradient backgrounds. The candidates: our own tiny ViT (207,944 parameters, pretrained on 8 other shapes at 32 px), the SigLIP 2 ViT-B/16 image tower (92,884,224 parameters: its 12 blocks hold exactly the 85,054,464 counted in lesson 2, and instead of a CLS token it pools the 196 patch outputs with a 7.09M-parameter attention head), and the ViT-S/14 encoder from the Depth Anything V2 Small checkpoint (22,056,576 parameters), whose config declares a DINOv2 backbone that was further trained for depth estimation.

```
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler

@torch.no_grad()
def embed(encode, X, bs=50):          # encode: images -> one vector each
    return torch.cat([encode(X[i:i+bs]) for i in range(0, len(X), bs)]).numpy()

def probe(encode, tr, va, tests):
    Ftr, Fva = embed(encode, tr[0]), embed(encode, va[0])
    sc = StandardScaler().fit(Ftr)
    best = max((LogisticRegression(C=C, max_iter=3000)
                .fit(sc.transform(Ftr), tr[1]) for C in [0.01, 0.1, 1, 10]),
               key=lambda clf: clf.score(sc.transform(Fva), va[1]))
    return {k: best.score(sc.transform(embed(encode, X)), y)
            for k, (X, y) in tests.items()}

sig = SiglipVisionModel.from_pretrained("google/siglip2-base-patch16-224")
print(probe(lambda x: sig(pixel_values=(x - .5) / .5).pooler_output,
            tr, va, {"id": te_id, "shifted": te_ood}))
```
*The probe we ran (abridged). Large models get the lab's 32-px images upsampled to 224 (bicubic), so every candidate sees the same pixels, each with its own normalization (SigLIP 0.5/0.5, DINOv2 ImageNet stats). C is picked on validation, as in CLIP.*

**Animation: Linear probe on frozen features, synthetic 5-shape task**
1. Measured on this task, 200 training images. Our tiny ViT was pretrained on 8 other shapes in both styles, so it is a specialist: 74.8% in distribution, 73.4% shifted. (Lesson 6's AdamW-trained probe on the same backbone gets 73.7% on larger test sets.)
2. SigLIP 2's frozen tower, never trained on these shapes, fed the same 32-px images upsampled to 224: 100.0% and 99.6%.
3. The DINOv2-derived encoder, same inputs: 100.0% in distribution but 90.6% shifted. One run per backbone on one synthetic task.

Three lessons from a two-minute experiment. First, in this one run both large towers separated these unseen shapes almost perfectly from frozen features, while our in-domain tiny model, pretrained on similar shapes, stopped near 74.8%. That is no controlled test of pretraining (the towers have 100 to 450 times more parameters and see 224-px inputs); it shows only that an in-domain checkpoint is not automatically the best pick. Second, in-distribution accuracy did not rank the two large candidates; the shifted set did (99.6% vs 90.6%), so include drifted examples in the slice if you expect drift. Third, cost differs: embedding 1,400 images took about 55 s for SigLIP 2 and 21 s for the smaller encoder on two threads of a CPU other jobs were sharing (one run each, so rough). (Rendered natively at 224 px instead of upsampled, the scores were 100.0% and 97.2% shifted.)

**Quiz:** A colleague probes an MAE ViT-B checkpoint on your data and gets far lower accuracy than a DINOv2 probe. They conclude MAE features are useless for your task. What is the better reading?
A. The colleague is right: probe accuracy predicts fine-tuned accuracy
B. The probe needs a higher learning rate
C. MAE features are not linearly ready; MAE reports 68.0% probe vs 83.6% fine-tuned on ImageNet, so fine-tune (even a few top blocks) before judging
D. MAE only works on masked images, so unmask at test time

*Answer:* C. MAE features are not linearly ready; MAE reports 68.0% probe vs 83.6% fine-tuned on ImageNet, so fine-tune (even a few top blocks) before judging. He et al. stress that linear-probe and fine-tuned accuracy are largely uncorrelated for MAE: its features are strong but nonlinear, and tuning one block of ViT-L already lifts 73.5% to 81.0%. A probe is the right first test for checkpoints meant to be used frozen (DINOv2, CLIP), not a verdict on ones meant to be fine-tuned.

**Quiz:** You must embed product photos for 12 different classifiers and a similarity search, using one shared frozen backbone. Which checkpoint family fits the job description best?
A. A self-supervised all-purpose model such as DINOv2 (or a CLIP-style tower), since they are built to work without fine-tuning
B. MAE, because it has the best fine-tuned ImageNet accuracy
C. Any supervised ImageNet-1k model, since ImageNet has products
D. Train a ViT from scratch on the product photos

*Answer:* A. A self-supervised all-purpose model such as DINOv2 (or a CLIP-style tower), since they are built to work without fine-tuning. With one frozen backbone serving many tasks, frozen-feature quality is what counts. DINOv2 is designed and evaluated for exactly that (81.1% probe for ViT-S/14, only 2 points gained by fine-tuning ViT-g). MAE needs fine-tuning, and training from scratch on a small set falls far behind transfer, as Steiner et al. found on Pets.

## Lesson 4: A new head and a higher resolution

Fine-tuning starts with surgery on the checkpoint. The ViT paper removes the whole pre-training head (two linear layers) and attaches a single **zero-initialized** D x K linear layer, where K is the number of target classes. The authors report this was a little more robust than re-initializing only the very last layer.

With all-zero weights and biases every class gets logit 0 at step one, so the first prediction is uniform over K classes. Libraries may initialize the new head differently (Hugging Face prints a warning that `classifier.weight` and `classifier.bias` are newly initialized). Either way, that layer has seen none of your data yet.

The second common change is resolution. Following earlier CNN work, the paper notes that it is often beneficial to fine-tune at a *higher* resolution than pre-training, and by default it fine-tunes at 384x384 after pre-training at 224. The patch size stays 16, so the grid grows from 14x14 to 24x24 and the sequence from 197 to 577 tokens.

The transformer accepts the longer sequence, but the 196 learned patch position embeddings were trained for a 14x14 layout. The paper's fix: **2D interpolation of the pre-trained position embeddings, according to their location in the original image**. Reshape the 196 vectors back to a 14x14 grid of 768 channels, resize the grid like an image to 24x24, and flatten again.

Resizing like an image means each new slot's center is mapped back onto the old 14x14 grid, and the slot gets a weighted average of the old embeddings around that point. **Bilinear** interpolation uses the 2 nearest old slots along each axis (4 in 2D), weighted by how close each one is. **Bicubic** interpolation uses the 4 nearest along each axis (16 in 2D) with weights from a cubic curve, some of them negative, which keeps shapes sharper. The next figure does this for one row of one channel.

**Animation: One row of one position-embedding channel, 14 to 24**
1. Toy: one channel of the position embeddings along one grid row, made smooth on purpose (sin values, rounded). A real ViT-B/16 table has 768 channels on a 14x14 grid; the operation is the same per channel.
2. At 384 the grid is 24 wide. Slot i's center is i + 0.5 new cells in; a new cell is 14/24 of an old one; old slot j's center is at j + 0.5. So slot i sits at old coordinate (i + 0.5) times 14/24 minus 0.5: slot 5 lands at 2.71, between old slots 2 and 3.
3. Bicubic interpolation (PyTorch's convention, weights from 4 neighbors) fills all 24 slots. The wave keeps its shape: largest error against the true sine at the new positions is 0.05.
4. Done in 2D for all 768 channels, this yields 576 patch embeddings. The CLS slot has no grid position, so libraries keep its embedding unchanged and concatenate it back in front: 577 rows.

**Predict:** Interpolation is just averaging neighbors. Why might the choice between bilinear and bicubic resizing matter for a pretrained transformer?

*Answer:* Because the network was trained on embeddings of a certain size. DeiT (Touvron et al.) observes that bilinear interpolation of a vector from its neighbors reduces its $\ell_2$ norm (its length) compared to those neighbors, that these low-norm vectors are not adapted to the pretrained transformer, and that accuracy drops significantly if used without fine-tuning. DeiT therefore uses **bicubic** interpolation, which approximately preserves the norm. Hugging Face's `interpolate_pos_encoding` always uses bicubic, and timm's (the PyTorch Image Models library) `resample_abs_pos_embed` uses it by default.

**Animation: Average vector length after resizing a 14x14 grid to 24x24**
1. Simplified stress test: 196 random 64-dim vectors (no spatial smoothness), mean length 7.93. Learned embeddings are much smoother, so real losses are smaller.
2. Bilinear output is a weighted average of 4 neighbors. Averaging vectors that point in different directions shortens them: mean length falls to 5.38 (68% of the original).
3. Bicubic uses 16 neighbors with some negative weights, which partly cancels the shrinkage: 6.83 (86%). This is the norm argument DeiT gives for preferring bicubic.

> **warn:** The longer sequence costs compute. Linear layers scale with token count, so 577 vs 197 tokens is about 2.9x more work per layer, while the attention score matrix grows with the square, about $(577/197)^2 \approx 8.6$x. Simplified: real step time also depends on kernels and memory traffic. Higher-resolution fine-tuning buys accuracy with a large jump in cost.

```
from transformers import AutoModelForImageClassification
import timm

# Hugging Face: new 101-way head, interpolate pos-emb at forward time
model = AutoModelForImageClassification.from_pretrained(
    "google/vit-base-patch16-224-in21k",
    num_labels=101, id2label=id2label, label2id=label2id)
out = model(pixel_values=x384, interpolate_pos_encoding=True)

# timm: new head and a 384 position table resampled at load time
m = timm.create_model("vit_base_patch16_224.augreg_in21k",
                      pretrained=True, num_classes=101, img_size=384)
```
*Two common ways to get a new head and a 384x384 model. x384 is a batch of 384x384 images, normalized like the checkpoint expects.*

> **warn:** Preprocessing must match the checkpoint. `google/vit-base-patch16-224-in21k` normalizes with mean 0.5 and std 0.5 per channel, while many timm ImageNet models use mean (0.485, 0.456, 0.406). Load the checkpoint's own settings (`AutoImageProcessor` in Transformers, `resolve_data_config` in timm) instead of copying numbers from another model.

**Quiz:** Why does DeiT resize position embeddings with bicubic rather than bilinear interpolation?
A. Bicubic is faster on GPUs
B. Bilinear interpolation shrinks the vectors' norm, and short embeddings hurt the pretrained network
C. Bilinear cannot resize a 14x14 grid to 24x24 because 24 is not a multiple of 14
D. Bicubic interpolates the CLS embedding too, which bilinear cannot

*Answer:* B. Bilinear interpolation shrinks the vectors' norm, and short embeddings hurt the pretrained network. DeiT's stated reason is the norm: averaging neighbors shortens vectors, and those low-norm embeddings are out of distribution for the pretrained blocks. Both methods handle any target size, and the CLS embedding is not interpolated at all; it is kept as is.

**Quiz:** After loading a 224 checkpoint, you fine-tune at 384 but forget `interpolate_pos_encoding=True` in Hugging Face. What happens?
A. Training silently runs at 224 because the processor crops
B. The model interpolates anyway, the flag only changes the method
C. It fails: the 197-row position table does not fit a 577-token sequence
D. Accuracy is identical, because position embeddings matter little

*Answer:* C. It fails: the 197-row position table does not fit a 577-token sequence. Without the flag, the Hugging Face embedding layer checks the input size and raises a ValueError (input 384 x 384 does not match model 224 x 224); the 197-row table could not be added to 577 tokens anyway. Interpolation happens only when you ask for it.

## Lesson 5: The recipe: schedule, augmentation, per-layer learning rates

The training loop is the one from the prerequisite course: forward pass, cross-entropy loss, backward pass, optimizer step. What changes for fine-tuning is the settings. The ViT paper fine-tunes with SGD with momentum 0.9, batch size 512, cosine learning-rate decay, no weight decay, gradient clipping at global norm 1, and a small learning-rate sweep (for example 0.001 to 0.03). Runs are short: 500 steps for Oxford-IIIT Pets (photos of 37 cat and dog breeds) and Flowers-102 (102 flower species), 10,000 for CIFAR (tiny 32x32 photos in 10 or 100 classes), 20,000 for ImageNet.

The Hugging Face image classification guide fine-tunes `google/vit-base-patch16-224-in21k` on a 5,000-image slice of Food-101 (photos of 101 dishes, 1,000 per dish) with the Trainer (Hugging Face's ready-made training loop), `learning_rate=5e-5`, a short warmup and 3 epochs. Both follow the same shape: a warmup, then a decaying rate.

Which recipe applies to you? The two learning rates differ by 20x to 600x because they belong to different optimizers. SGD's step is the learning rate times the gradient, so its rate has to suit the gradient's scale. Adam's step is about the learning rate in size whatever the gradient scale (prerequisite lesson 3), so Adam rates are much smaller. The Hugging Face `Trainer` uses AdamW unless told otherwise, with a default rate of 5e-5, and that is what most library fine-tuning runs use. Copy the rate together with its optimizer, never alone.

The rate also scales with **what you train** and with **batch size**:

- Fewer trainable parameters tolerate larger rates. A new head on frozen features, LoRA adapters (small low-rank matrices beside frozen weights) or VPT prompts (learned input tokens), both in lesson 8, start from zero or random values and have nothing pretrained to damage: Hugging Face's PEFT (parameter-efficient fine-tuning) guide uses 5e-3 for LoRA, 100x the full fine-tuning rate. The lab in lesson 6 uses 1e-2 for the probe, 3e-3 for LoRA and prompts, and 3e-4 for full fine-tuning.
- The paper's batch of 512 is 8x the guide's effective batch of 64 (16 per device times 4 accumulation steps). The linear scaling rule from the prerequisite (multiply batch by k, multiply the rate by k) says to change the rate when you change the batch, within limits.

Whatever the starting point, run a small sweep like the paper's (rates about 3x apart) and pick on validation data.

$$
\eta(t) = \eta_{\max} \cdot \min\!\left(\tfrac{t}{w}, 1\right) \cdot \tfrac{1}{2}\left(1 + \cos\frac{\pi \max(t - w, 0)}{T - w}\right)
$$
*Linear warmup for w steps to the peak rate, then cosine decay to 0 at step T. In words: after warmup the rate is the peak times one half of (1 plus the cosine of pi times the fraction of the decay phase done), so it falls from the peak, through half the peak at the midpoint, to 0.*

**Animation: Linear warmup then cosine decay over 1000 steps**
1. Peak 5e-5 (the Hugging Face guide's learning rate), 100 warmup steps. The rate climbs linearly from 0 to 5e-5, so at step 50 it is 2.5e-5.
2. Cosine decay: halfway through the decay phase (step 550) the rate is exactly half the peak, 2.5e-5; at step 325 it is still 4.27e-5. It stays high longer than linear decay, then flattens near 0.
3. Why warm up at all: the new head starts with no knowledge of your classes, so early gradients are large and poorly aimed. A small rate for the first steps limits how far they push the pretrained blocks. Try w = 1.
4. Longer warmup, higher peak: a recipe closer to LoRA or linear probing, where few parameters train and larger rates are normal (the PEFT guide uses 5e-3 for LoRA, far off this chart).

**Augmentation** fights overfitting when you have few images. The Hugging Face guide applies `RandomResizedCrop` (crop a random region covering 8% to 100% of the image, at a random aspect ratio, and resize it to the model input) and normalization during training. DeiT (Touvron et al., 2020) showed how far augmentation can go: it trains ViT-B on ImageNet-1k alone, without extra data, to 81.8% at 224 and 83.1% after fine-tuning at 384, and concludes that transformers require strong augmentation. Its recipe includes RandAugment, Mixup, CutMix, random erasing, repeated augmentation, stochastic depth and label smoothing 0.1 (dropout was excluded).

What the recipe's parts do:

- **RandAugment** (Cubuk et al.) replaces AutoAugment's policy, which was found by an expensive search, with two numbers: apply N operations chosen uniformly from a list of 14 (rotate, shear, contrast, solarize, which inverts bright pixels, and so on), all at one global magnitude M. Larger N and M mean stronger regularization.
- **Random erasing** (Zhong et al.) picks a random rectangle and overwrites its pixels with random values, so the model cannot rely on any one region.
- **Repeated augmentation** puts several copies of each image in the same batch, each with different random augmentations.
- **Stochastic depth** (Huang et al.) skips residual blocks at random during training, leaving only the shortcut, so no block can be relied on alone; at test time every block runs.
- **Label smoothing** 0.1, from the prerequisite: the target puts 0.9 on the correct class and spreads 0.1 evenly over all classes.

- **Mixup** (Zhang et al.) trains on blends of two examples and their labels:

$$
\tilde{x} = \lambda x_i + (1 - \lambda) x_j, \qquad \tilde{y} = \lambda y_i + (1 - \lambda) y_j, \qquad \lambda \sim \mathrm{Beta}(\alpha, \alpha)
$$
*Lambda is drawn from Beta(alpha, alpha), a distribution on 0 to 1 symmetric around 0.5; alpha = 1 makes every lambda equally likely. With one-hot labels: lambda = 0.7 on a cat image and a dog image gives a 70/30 pixel blend with target 0.7 cat, 0.3 dog.*

**CutMix** (Yun et al.) is the patch version of Mixup: instead of blending whole images, it pastes a random rectangle from image j onto image i and mixes the labels by area. A pasted rectangle covering 30% of the image gives the target 0.7 for i and 0.3 for j.

> **warn:** Augmentation is a training-time tool. At evaluation use only the checkpoint's deterministic resize, center crop and normalization; random crops or Mixup at test time just add noise to your accuracy estimate.

**Layer-wise learning-rate decay** (LLRD) gives each depth its own rate. Lower layers learn generic features (edges, textures) that transfer well, so they should move less than the top layers and the new head. BEiT (Bao et al.; the name stands for Bidirectional Encoder representation from Image Transformers, a BERT-style pre-training method for ViT) fine-tunes with this and lists decay 0.65 for ViT-Base and 0.75 for ViT-Large. In the [BEiT fine-tuning code](https://github.com/microsoft/unilm/blob/master/beit/run_class_finetuning.py), with L blocks, group i (0 = embeddings, 1 to L = blocks, L+1 = head) gets multiplier $d^{\,L+1-i}$. timm's training script exposes the same idea as `--layer-decay`.

**Animation: Layer-wise LR decay: multiplier on the base learning rate**
1. Without layer decay every parameter group uses the base rate (multiplier 1).
2. Decay d = 0.75 (BEiT's value for ViT-Large): head 1, block 12 gets 0.75, block 8 0.237, block 1 0.032, embeddings 0.024.
3. Decay d = 0.65 (BEiT's value for ViT-Base): block 1 now learns at 0.0057 of the head's rate, about 176x slower, and the patch and position embeddings at 0.0037. Early, generic features barely move.

**Predict:** With BEiT's ViT-Base setting (d = 0.65, 12 blocks) and a base rate of 4e-3, what learning rate does the first encoder block get?

*Answer:* Block 1 is group $i = 1$, so its multiplier is $0.65^{12} \approx 0.00569$. Its rate is $4 \times 10^{-3} \times 0.00569 \approx 2.3 \times 10^{-5}$, while the head trains at the full $4 \times 10^{-3}$. One base rate, a 176x spread across depth.

**Quiz:** A Mixup example blends image A (class 3) with image B (class 7) using lambda = 0.7. What is the training target?
A. Class 3 only, since lambda > 0.5
B. A vector with 0.7 at class 3 and 0.3 at class 7
C. A vector with 0.5 at class 3 and 0.5 at class 7
D. Class 7 only, since the second image is on top

*Answer:* B. A vector with 0.7 at class 3 and 0.3 at class 7. Mixup blends labels with the same lambda as the pixels: $\tilde{y} = 0.7\, y_3 + 0.3\, y_7$. The loss is cross-entropy against this soft target, which discourages overconfident predictions between classes.

**Quiz:** You fine-tune with LLRD (d = 0.65) and see that the new head learns well but validation accuracy plateaus early and well below a full fine-tune with no decay. What is the most likely cause?
A. The decay is too strong for a dataset far from the pretraining data, so lower blocks can barely adapt
B. Warmup is too long, so the head never trains
C. Cosine decay is incompatible with LLRD
D. Position embeddings were not interpolated

*Answer:* A. The decay is too strong for a dataset far from the pretraining data, so lower blocks can barely adapt. With d = 0.65 the bottom blocks get under 1% of the base rate. That is a good prior when pretrained features fit your task, but for a large domain gap (say, microscopy after natural images) the low layers need to move. Raise d toward 1 or raise the base rate. The other options do not match the symptom of a well-trained head with capped accuracy.

**Quiz:** You switch a ViT fine-tune from the paper's SGD recipe (learning rate 0.01) to AdamW, keeping everything else. What learning rate should your sweep be centered on?
A. 0.01, since the schedule and data are unchanged
B. 0.1, since AdamW's weight decay shrinks updates
C. It does not matter: warmup will correct any rate
D. Around 1e-4 to 1e-5, because Adam's steps are about the learning rate in size regardless of gradient scale

*Answer:* D. Around 1e-4 to 1e-5, because Adam's steps are about the learning rate in size regardless of gradient scale. SGD multiplies the gradient by the rate, so its rate absorbs the gradient's scale; Adam divides by the gradient's running RMS, so a rate of 0.01 would move every weight by about 0.01 per step, which wrecks pretrained features. Library recipes for full fine-tuning with AdamW sit around 1e-5 to 1e-4 (the HF guide uses 5e-5). Warmup only shapes the start; it does not fix a peak that is 100x too high.

## Lesson 6: Lab: fine-tune a small ViT end to end and read its errors

Time to run a fine-tune end to end and measure it. A real ViT-B/16 on Food-101 needs a GPU for comfort, so the numbers in this lesson come from a scaled-down setup that runs on a laptop CPU in about 5 to 10 seconds per run (timed once, on a CPU other jobs were sharing), and the same pipeline for Food-101 is given at the end (not run for this course).

**The checkpoint.** A tiny ViT: 32x32 images, patch size 4, width 64, 4 blocks, 4 heads, MLP 256. We pretrained it for about 3 minutes (one run, on a CPU other jobs shared) on 8 synthetic shapes (disk, square, triangle, plus, ring, diamond, bar, x-cross), drawn in two styles, solid fill and striped fill on a gradient background. It reaches 98.2% on held-out pretraining images. That is our stand-in for a downloaded checkpoint.

**Animation: Lesson 2's counting, applied to the tiny ViT**
1. Same formulas as for ViT-B/16, smaller numbers. A 32x32 image with 4x4 patches gives an 8x8 grid: 64 patch tokens plus CLS, 65 tokens.
2. Embeddings: a 48-number patch (4 x 4 x 3) projected to 64 dims, plus 65 position vectors.
3. One block: 2 LayerNorms, Q, K, V and output projections, and the MLP. 49,984 parameters; four of them hold 96% of the backbone.
4. Backbone 207,424 parameters. With the 8-way pretraining head (520) the checkpoint has 207,944; with a fresh 5-way head (325) the downstream model has 207,749.

**The downstream task.** Five *new* shapes the checkpoint never saw: frame (hollow square), tee, ell, half-disk and hourglass, with 200 labeled training images, 34 to 46 per class (labels are drawn at random). Three held-out sets, each rendered from its own random seed so no image appears twice:

- **validation**, 200 images, solid style: every choice (learning rate, epoch, method) is made here;
- **test**, 1,000 images, solid style: reported once at the end;
- **shifted test**, 1,000 images in the striped, gradient style that the downstream training set never shows.

The shifted set plays the role of deployment drift, like scanner B in lesson 8's X-ray quiz.

```
model = ViT(ncls=8); model.load_state_dict(torch.load("pretrained.pt"))
model.head = nn.Linear(64, 5)                   # new head for 5 classes

opt = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.05)
for t in range(300):                            # 300 steps, batch 32
    for g in opt.param_groups:                  # warmup 30 steps, then cosine
        g["lr"] = lr_at(t, 300, peak=3e-4, warm=30)
    idx = torch.randint(0, len(Xtr), (32,))
    x = augment(Xtr[idx]) if use_aug else Xtr[idx]
    loss = F.cross_entropy(model(norm(x)), Ytr[idx])  # norm: mean .5, std .5
    opt.zero_grad(); loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    opt.step()

model.eval()                                    # eval mode; accuracy() uses no_grad
print(accuracy(model, Xval, Yval))              # choose on validation only
```
*The core of the lab loop (abridged from the script we ran). `augment` is a random shift of up to 3 pixels plus a horizontal flip; the linear probe uses the same loop with the backbone frozen.*

**Predict:** Before looking: with only 200 labeled images, how will three models compare on the test set? (a) the same architecture trained from scratch, (b) a linear probe on the frozen pretrained backbone, (c) full fine-tuning of the pretrained model from a random head.

*Answer:* From scratch is far behind: **49.5%**. Both transfer methods land near **73.7%** (probe) and **73.3%** (fine-tune), means of 3 seeds.

The surprise is that full fine-tuning from a random head does *not* beat the probe here (with a zero-initialized head it does, by 1.4 points: lesson 8). A plausible reason, not tested here: with about 40 images per class and a random head, fine-tuning has little to gain over features that already separate these shapes reasonably well. This is exactly the comparison worth running before any long training job.

**Animation: Test accuracy with 200 training images (mean of 3 seeds)**
1. The same ViT from random weights reaches 49.5% on the test set and 36.6% on the shifted set: 200 images cannot teach a ViT what shapes are.
2. Transfer: the probe gets 73.7% and full fine-tuning 73.3%. Pretraining is worth about 24 points here; the choice of method so far is worth less than 1.
3. Probing first, then fine-tuning (LP-FT, lesson 8) reaches 75.7%, the best of the three methods on every seed.

**Animation: Learning-rate sweep for full fine-tuning (2 seeds, test accuracy)**
1. Same 300-step run, peak rate changed by about 3x each time. Test accuracy climbs from 71.6% to 74.6% at 1e-3; validation (68.5%, 70.5%, 73.8%), where the choice is made, picks the same rate.
2. One more step up, to 3e-3, and accuracy falls to 64.7%, well below the 73.7% probe. A fine-tune that ends below its own probe is the classic sign of a rate too high for pretrained weights (lesson 7).

**Warmup and layer-wise decay.** At the peak rate 1e-3, removing the 30-step warmup gave 72.6% against 74.6%, but the two seeds disagree (3.5 points on one, 0.5 on the other), so this lab cannot say warmup helps. The first 10 training losses averaged lower without warmup, as expected when the full rate applies from step 1. Layer-wise decay (lesson 5) with $d = 0.5$ at the same base rate raised test accuracy to 75.8% and shifted accuracy from 70.0% to 73.8%: the 4 blocks got multipliers 0.0625 to 0.5 of the head's rate. Two seeds each, so differences of a point or two are within noise; the LLRD gain on the shifted set held on both seeds.

**Animation: Augmentation on 200 images (2 seeds)**
1. Plain fine-tuning at 3e-4: 73.6% on test, 69.5% shifted.
2. Add random shifts of up to 3 px and horizontal flips: 82.0% and 76.8%. The largest gain from any recipe change in the lab, from two lines of code.
3. Augmentation and LP-FT together: 82.5% and 80.3%, the gain over FT + aug mostly on the shifted set. Data size was not varied here; DeiT found ViTs need strong augmentation without extra data.

Accuracy is one number; the errors tell you what to fix. A **confusion matrix** counts, for every true class (row), how often the model predicted each class (column). The diagonal is correct predictions. Large off-diagonal cells are the class pairs the model mixes up, and they are where to look at images first. Per-class **recall** (diagonal divided by row total) shows which classes suffer.

**Animation: LP-FT confusion matrix (rows: true, columns: predicted)**
1. Test set, 1,000 images, one seed. Half-disk is nearly solved (207 of 209), hourglass close behind (162 of 182). Tee is the weak class: only 95 of 199 right.
2. The biggest error: 64 tees predicted as ell. An ell and a tee are both a long bar plus a short bar at a right angle; at 4x4-pixel patches only their junction differs.
3. Frame and ell also trade errors (33 and 26). Hollow and L-shaped outlines share edges. Fixes worth trying: more tee and ell examples, or higher resolution.
4. Shifted set: same pattern, worse. Tee to ell stays the top error (46), and ell to tee grows to 41. Stripes break up the thin bars that separate these classes.

Reading the errors gave three concrete next steps that no accuracy number would: collect more of the confusable pairs, try a higher input resolution so thin bars span more patches (lesson 7 tries it once, without a matched control), and look at a sample of misclassified tees to check the labels. For Food-101 the same reading means printing the 10 most confused class pairs and opening 20 misclassified photos; you will usually find look-alike dishes and some wrong labels.

```
from datasets import load_dataset
from transformers import (AutoImageProcessor, AutoModelForImageClassification,
                          TrainingArguments, Trainer, DefaultDataCollator)
ckpt = "google/vit-base-patch16-224-in21k"
ds = load_dataset("ethz/food101", split="train[:5000]")
ds = ds.train_test_split(test_size=0.2, stratify_by_column="label", seed=0)
tv = ds["train"].train_test_split(test_size=0.125, stratify_by_column="label", seed=0)
train, val, test = tv["train"], tv["test"], ds["test"]   # 3500 / 500 / 1000

proc = AutoImageProcessor.from_pretrained(ckpt)       # mean/std 0.5, 224 px
# train: RandomResizedCrop + normalize; val/test: resize, center crop, normalize
model = AutoModelForImageClassification.from_pretrained(
    ckpt, num_labels=101, id2label=id2label, label2id=label2id)
args = TrainingArguments("food-vit", learning_rate=5e-5, warmup_steps=0.1,
    lr_scheduler_type="cosine", num_train_epochs=3, bf16=True,
    per_device_train_batch_size=16, gradient_accumulation_steps=4,
    eval_strategy="epoch", save_strategy="epoch", load_best_model_at_end=True,
    metric_for_best_model="accuracy", remove_unused_columns=False)
trainer = Trainer(model=model, args=args, train_dataset=train, eval_dataset=val,
    data_collator=DefaultDataCollator(), compute_metrics=compute_metrics)
trainer.train()
pred = trainer.predict(test)            # report on test once, at the end
```
*Not run for this course: the Hugging Face guide's Food-101 run, plus a stratified validation split and cosine decay. bf16 is the prerequisite's mixed precision; add gradient_checkpointing=True (recompute activations, do not store them) if memory is tight. Transforms and compute_metrics as in the guide.*

> **warn:** The Hugging Face guide evaluates on `food["test"]` every epoch and keeps the best checkpoint by that score (`load_best_model_at_end`). That is fine for a tutorial, but the reported accuracy is then chosen on the same images it is measured on. Keep a validation split for every decision and touch the test split once.

**Quiz:** In this lab, fine-tuning at learning rate 3e-3 scored 64.7% while the frozen probe scored 73.7%. Which first fix is best supported by the measurements?
A. Train for more steps at 3e-3
B. Switch to training from scratch, which avoids the pretrained weights
C. Remove augmentation, since it adds noise
D. Lower the peak rate (1e-3 scored best of the sweep) or add layer-wise decay so the lower blocks move less

*Answer:* D. Lower the peak rate (1e-3 scored best of the sweep) or add layer-wise decay so the lower blocks move less. The sweep shows accuracy rising up to 1e-3 and collapsing at 3e-3, and LLRD at 1e-3 did better still. From scratch scored 49.5%, and augmentation was the biggest single gain, so removing it goes the wrong way. More steps at a destructive rate only moves the weights further from the pretrained ones.

## Lesson 7: When a fine-tune goes wrong: transfer-specific failures

A fine-tune that underperforms rarely crashes. It trains, the loss falls, and the number at the end is a few points worse than it should be, or fine on your test set and bad after deployment. The generic debugging recipe from the prerequisite (loss at init, overfit one batch, read the curves) still applies. This lesson covers the failures specific to *transfer*, each with a symptom, a check and a fix, using the lesson-6 lab as the worked example.

The single most useful check runs first: a **linear probe on the untouched backbone**. It needs no tuning, takes minutes, and gives a floor. A full fine-tune that lands below its own probe is telling you something went wrong.

**1. Preprocessing mismatch.** *Symptom:* everything trains, but accuracy is a few to many points low, and the probe is low too. *Cause:* the images reaching the model are not scaled the way the checkpoint saw them in pretraining (lesson 4: mean and std, resize policy). *Check:* evaluate the probe with the checkpoint's own processor, then with yours. In the lab the backbone expects mean 0.5 and std 0.5. The same trained probe scored 73.9% with that, 61.3% when fed ImageNet statistics instead, and 51.7% with no normalization at all.

**Animation: One probe, three preprocessing pipelines (lab, test set)**
1. The probe was trained with the checkpoint's preprocessing: 73.9% (one seed).
2. Same weights, wrong statistics at test time: 61.3%. Forgetting normalization entirely: 51.7%. Nothing crashes; the inputs are just off the distribution the backbone learned.
3. Retraining the head with the wrong statistics hides most of the damage (71.4%), which is why the bug is easy to miss: train and test agree with each other, but both disagree with pretraining.

**2. Learning rate too high: forgetting.** *Symptom:* validation accuracy ends below the linear probe, often after falling early and never recovering. *Cause:* large early updates overwrite the pretrained features (catastrophic forgetting) before the new head knows where to point them. *Check:* compare with the probe, and measure the old task if you can. In the lab we put the saved 8-shape head back after fine-tuning: the backbone that scored 98.2% on the old task kept 76.4% after fine-tuning at 1e-4, 58.7% at 1e-3 and 42.2% at 3e-3. *Fix:* a lower peak rate with warmup, layer-wise decay (82.5% kept at 1e-3 with $d = 0.5$), or LP-FT (90.6%, against 67.7% for plain fine-tuning at its same rate of 3e-4; 3 seeds, the rest 2).

**Animation: Old-task accuracy after fine-tuning on the new task (lab)**
1. The pretrained backbone recognizes the 8 old shapes 98.2% of the time. Fine-tuning from a random head at rising rates erodes that.
2. Layer-wise decay and LP-FT both keep far more of the old skill, and in this lab they were also more accurate on the new task. Forgetting is a symptom worth monitoring even when you do not care about the old task.

**3. Small data: noisy scores and choosing the checkpoint.** With about 40 images per class, every score is noisy: on the lab's 200-image validation set, one image is half a point. Pick the best of many runs on such a set and you partly pick luck. Keep three splits: train on train, choose everything (learning rate, epoch, which run to keep) on validation, and look at the test set once at the end. Choosing on test turns it into a second validation set and its number into an overestimate. Steiner et al. hit a version of this at scale: ImageNet-21k contains the ImageNet-1k training images, so a validation slice carved from the training set rewarded memorization, and they switched to the independently collected ImageNetV2 for model selection.

> **warn:** Near-duplicate photos across splits (bursts from one phone, the same product shot twice) inflate validation and test accuracy, because the model has effectively seen the test image. Deduplicate before splitting, or split by source (photographer, patient, scanner). The near-duplicate-image-search course covers perceptual hashing and embedding-based dedup.

**4. Class imbalance.** *Symptom:* good overall accuracy, one class almost never predicted. *Check:* per-class recall, not accuracy. We rebuilt the lab training set keeping only 4 of its 34 frames and all 37 to 46 images of each other class, then ran LP-FT. Overall test accuracy was 66.1%, but frame recall fell to 21.0%. *Fixes:* collect more of the rare class first. Otherwise weight the loss by inverse class frequency (each class's weight is total count divided by 5 times its own count) or sample batches class-balanced. The weighted loss raised frame recall to 30.4% and overall accuracy to 68.5%: better, but no substitute for the missing 30 images.

**Animation: Per-class recall with 4 training frames (LP-FT, test set)**
1. Plain cross-entropy: the rare class is mostly predicted as something else; frame recall 21.0%. Overall accuracy (66.1%) does not reveal which class failed.
2. Class-weighted loss: frame recall 30.4%, the others nearly unchanged. One run each, so read the direction, not the decimals.

**5. Resolution mismatch.** Lesson 4 showed how to fine-tune at a higher resolution. The failure is serving at a different one than you trained at. In the lab, rendering the test set at 48x48 (same classes and renderer, fresh random draws) gives a 12x12 grid (145 tokens instead of 65), and the model interpolates its 8x8 position table on the fly. The 32-px LP-FT model fed 48-px images without retraining scored 48.5% (bicubic), 48.2% (bilinear), down from 75.9% at 32 (one seed). The interpolation method barely mattered, so most of the drop likely comes from each shape now covering more patches than in training. Fine-tuned for 150 more steps on 200 freshly drawn 48-px training images, it reached 80.7% at 48. That is not a resolution comparison: the model also got extra steps and 200 new images, and no 32-px model got the same extra training. Served back at 32 it fell to 53.4%. Train and serve at one resolution, or fine-tune briefly on the new one.

The lab also checks DeiT's norm argument (lesson 4) on a *learned* table instead of random vectors. Resizing our 8x8 table to 12x12, the mean length of a patch position vector went from 0.509 to 0.496 with bicubic (2.5% shorter) and 0.446 with bilinear (12.3% shorter). Smaller than the random-vector stress test, as lesson 4 predicted, but the same direction.

**6. Label noise.** A few mislabeled training images are hard to see in accuracy but easy to see in the errors. When the confusion matrix shows one off-diagonal cell much larger than the rest, look at those images before touching the model: if many of the "errors" are images whose label is wrong or ambiguous (a dish that genuinely looks like two Food-101 classes), the fix is in the data or in the class definitions, not in the learning rate.

> **key:** Run the probe first and keep it as your floor. A fine-tune that ends below it, or a deployed model that ends below it on fresh data, points to one of a short list: preprocessing, a learning rate too high for pretrained weights, selection on the wrong split, imbalance, a resolution change, or bad labels.

**Quiz:** Your fine-tuned ViT scores 92% on validation but 81% on photos from production. The production pipeline resizes to 224 with a different library and skips normalization. What do you check first?
A. Run the production preprocessing on the validation images and re-score: a mismatch shows up immediately
B. Retrain with a larger model
C. Lower the learning rate and retrain
D. Collect more training data

*Answer:* A. Run the production preprocessing on the validation images and re-score: a mismatch shows up immediately. Preprocessing differences are cheap to test and common: in the lab, dropping normalization alone took a probe from 73.9% to 51.7%. Scoring validation images through the production path separates a pipeline bug from a real distribution shift before any retraining.

**Quiz:** A 37-class pet classifier reports 94% accuracy, chosen as the best of 40 runs by test-set accuracy. A colleague retests the chosen model on newly collected images and gets 90%. What is the most likely explanation?
A. The new images are corrupted
B. The model forgot its pretraining
C. Selecting the best of 40 runs on the test set made 94% an optimistic estimate; selection belongs on a validation split
D. Test accuracy is always 4 points above real accuracy

*Answer:* C. Selecting the best of 40 runs on the test set made 94% an optimistic estimate; selection belongs on a validation split. Picking the maximum of many noisy scores on the same images rewards runs that happened to fit those images. The fix is procedural: choose on validation, report on a test set touched once. Steiner et al. hit a related trap when their validation slice overlapped the pretraining data.

## Lesson 8: Linear probe, LoRA or full fine-tune: choosing what to train

Four ways to adapt a pretrained ViT, from cheapest to most flexible:

- **Linear probe (LP)**: freeze the backbone, compute the CLS features once, train only a linear classifier on them. CLIP (Radford et al., 2021: an image encoder and a text encoder trained together on 400M image and caption pairs from the web) uses this as its standard evaluation of representation quality: scikit-learn logistic regression with L-BFGS (limited-memory BFGS, an optimizer that estimates curvature from recent gradients) on frozen image features, with the L2 strength (the weight of a penalty on squared weights) swept on validation data.
- **Parameter-efficient fine-tuning** such as **LoRA**: freeze the backbone, add a small trainable low-rank update $BA$ to some weight matrices (for a D x D weight, B is D x r and A is r x D, with rank r much smaller than D).
- **Visual Prompt Tuning (VPT)**: freeze the backbone, add a few trainable tokens to the input.
- **Full fine-tuning (FT)**: train every parameter, starting from the checkpoint.

**Animation: Trainable parameters for a 101-class ViT-B/16**
1. Full fine-tuning trains all 85,876,325 parameters. The other two bars are there but under 1% of this height, which is the point.
2. Linear probe: freeze the backbone, train only the 768 x 101 + 101 = 77,669 head parameters (0.09% of the model).
3. LoRA r = 16 on query and value in all 12 blocks: 12 x 2 x 16 x (768 + 768) = 589,824 adapter parameters, plus the head: 667,493 (0.77% of 86,466,149). This matches the PEFT guide's printout.

LoRA (Hu et al., 2021) freezes each chosen weight $W_0$ and trains a low-rank update $BA$ beside it, which can be merged into $W_0$ after training so inference costs nothing extra; the lora-peft course derives rank, the alpha over r scale, why B starts at zero, and merging. What is specific to ViT is where the adapters go: the Hugging Face PEFT image classification guide targets the attention projections (`target_modules=["query", "value"]`, the choice the LoRA paper used in most experiments) and trains the new `classifier` fully via `modules_to_save`.

> **tip:** Fewer trainable parameters means no gradients or Adam moments (the two running averages, of each gradient and of its square, that Adam keeps per trainable parameter) for the frozen weights, so memory drops and larger batches fit. As lesson 5 noted, LoRA also tolerates a much larger learning rate than full fine-tuning.

**Visual Prompt Tuning (VPT)** (Jia et al., 2022) adapts the *input* instead of the weights. It adds $p$ learnable D-dimensional vectors, called prompts, to the token sequence and freezes the whole backbone; only the prompts and the head train. VPT-shallow inserts them before the first block only. VPT-deep gives each block its own fresh set. Prompts are inserted after the position embeddings, so they have no position and their slot in the sequence does not matter. For ViT-B with $p = 50$: shallow adds $50 \times 768 = 38{,}400$ parameters (0.04%), deep $12 \times 38{,}400 \approx 0.46$M (0.53%).

On 24 tasks with a supervised ImageNet-21k ViT-B/16 (5 fine-grained tasks plus VTAB-1k, 19 tasks with 1,000 training examples each), VPT-deep beat full fine-tuning on 20 of 24, and beat the other parameter-efficient methods they compared (adapters, bias-only tuning, partial tuning) in every task group; with self-supervised masked-autoencoder or MoCo v3 backbones instead, they found VPT no longer the best. The memory saving is real but the compute saving is not: every forward pass now processes $p$ extra tokens.

We ran all of these on the lab setup from lesson 6 (tiny ViT pretrained on 8 shapes, 200 labeled images of 5 new shapes, 300 AdamW steps each, 3 training seeds on one fixed set of synthetic images; LoRA r = 4 on query and value; VPT-shallow with 8 prompts). Two extra measurements matter for choosing: accuracy on the shifted test set, and **forgetting**, the accuracy on the original 8-shape task when we put the saved pretraining head back on the adapted backbone. It started at 98.2%.

**Animation: Five ways to adapt the same tiny ViT (mean of 3 seeds)**
1. In-distribution test accuracy. LP-FT is best (75.7%), plain fine-tuning from a random head (73.3%) does not beat the probe (73.7%). Seeds differed by up to 1.4 points.
2. Shifted test set: LP-FT still leads (73.7%), now followed by the probe (71.8%). The gaps are small here; Kumar et al. (below) report the big flip when features are good and the shift is large.
3. Forgetting: the old 8-shape task. Probe 98.2% (backbone untouched), FT from a random head 67.7%, LP-FT 90.6%. LoRA and VPT score 86.6% and 89.5% while active, and exactly 98.2% once removed.

Trainable parameters in that run: probe 325, VPT 837, LoRA 4,421, full fine-tuning 207,749. Note the zero-initialized head (the ViT paper's choice, lesson 4) already helps plain fine-tuning: with all-zero head weights the first gradients reaching the backbone are zero, so the head gets a head start, a mild version of LP-FT.

Is full fine-tuning always the accuracy winner? Kumar et al. (2022) tested this under **distribution shift**: the test images differ from the training images, for example sketches or cartoons of the same classes. Accuracy on test images like the training data is called in-distribution; accuracy on shifted test sets is out-of-distribution (OOD). They used 10 such shifts, among them ImageNet-R (renditions such as paintings, cartoons and sculptures of 200 ImageNet classes) and ImageNet-Sketch (sketches of all 1,000 classes).

Their backbones had strong pretrained features: MoCo-v2 ResNets (convolutional networks with residual connections, pre-trained by MoCo-v2, a self-supervised method that learns without labels by matching two augmented views of each image against other images) and CLIP models, including a CLIP ViT-B/16 for ImageNet. Their finding: full fine-tuning **distorts** pretrained features. While a randomly initialized head is still wrong, its large gradients reshape the features of the training images, and features of out-of-distribution images change less, so the tuned head no longer fits them. They compare linear probing, full fine-tuning, and LP-FT, short for linear probe then fine-tune.

Why would the features of shifted images change *less*? Kumar et al. prove it for a two-layer linear network: features $B x$ (this $B$ is the feature extractor, not LoRA's $B$), prediction $v^\top B x$, squared loss on training inputs $X$. The gradient with respect to the feature extractor is $\nabla_B L = 2 v (X B^\top v - Y)^\top X$, and every row of that matrix is a combination of training inputs. So for any direction $u$ orthogonal to all training inputs, $\nabla_B L \, u = 0$: fine-tuning never changes $B u$. Features move only inside the span of the training data. Meanwhile the head $v$ moves to fit the *changed* ID features, so it no longer matches the untouched OOD features.

**Animation: Kumar et al.'s mechanism, computed on a 3-D toy**
1. Toy: inputs in 3-D, 2 features. Training inputs all have third coordinate 0; the OOD input is (0, 0, 1), true output 3. Pretrained features are exactly right; the head starts at (0.3, 0.8).
2. All three methods fit the training data perfectly after 4,000 gradient steps: training error is 0 to within rounding for LP, FT and LP-FT.
3. OOD input: LP predicts 3.0 (right). FT predicts 1.93: its features for (0,0,1) never changed, but the head ended at (0.61, 1.32) instead of the true (1, 2), fitted to ID features that did shift.
4. LP-FT starts from the probe's exact head, so the loss is already 0, nothing moves, and the OOD prediction stays 3.0. Simplified: real networks are nonlinear, but the paper's experiments show the same pattern.

**Animation: LP vs FT vs LP-FT, averages from Kumar et al. (2022)**
1. In-distribution (average of 6 datasets): fine-tuning beats linear probing, 85.1% vs 82.9%. This is the well-known result.
2. Out of distribution (average of 10 shifts such as ImageNet-R and ImageNet-Sketch): the order flips. Linear probing 66.2%, fine-tuning 59.3%.
3. LP-FT, linear probe first and then fine-tune everything, is best on both: 85.7% in distribution and 68.9% OOD.

Their fix, **LP-FT**, is a two-step recipe: first train the head with the backbone frozen (a linear probe), then fine-tune everything starting from that head. Because the head is already good, gradients into the backbone are smaller; the paper measures feature changes about 20 times smaller than plain fine-tuning (and far smaller on some datasets). In their ImageNet runs each LP-FT stage got half the epochs of plain fine-tuning, so the compute was the same. Our lab does not reproduce this mechanism: relative change of the CLS features was about 1.2 under plain fine-tuning and 0.74 under LP-FT (1.6 times less), and shifted-image features moved as much as in-distribution ones. That fits its small shift gaps.

```
# LP-FT in plain PyTorch (model.head is the new linear layer)
for p in model.parameters():
    p.requires_grad = False
for p in model.head.parameters():
    p.requires_grad = True
train(model, lr=1e-2, epochs=E // 2)    # stage 1: linear probe

for p in model.parameters():            # stage 2: full fine-tune,
    p.requires_grad = True              # head starts from stage 1
train(model, lr=1e-4, epochs=E // 2)
```
*Schematic: `train` is your usual loop. The learning rates echo the paper's ImageNet sweep ranges (larger for probing, smaller for fine-tuning); tune them for your data.*

> **key:** Decide with a procedure, not a rule of thumb about dataset size. 1) Probe the frozen backbone: minutes, and it is your floor. 2) Fine-tune with a zero or probe-initialized head (LP-FT) at a low rate, 3 seeds. 3) Keep fine-tuning only if it beats the probe on validation by more than the seed spread. Then choose by deployment: many tasks on one backbone or tight memory, LoRA or VPT; shift expected, LP-FT (plus WiSE-FT for zero-shot models, lesson 9).

> **warn:** Kumar et al. note fine-tuning can still beat linear probing out of distribution when the pretrained features are weak or the shift is small (CIFAR-10 to CIFAR-10.1, a fresh test set collected the same way as the original). LP-FT is a strong default, not a law.

**Quiz:** A hospital fine-tunes an ImageNet-21k ViT on 3,000 X-rays from scanner A; it will be deployed on scanner B, which produces visibly different images. Which plan best matches the evidence in this lesson?
A. Full fine-tune with a randomly initialized head, since it has the highest in-distribution accuracy
B. Train only the position embeddings
C. LP-FT: fit the head on frozen features first, then fine-tune all layers
D. Skip training and use the ImageNet head directly

*Answer:* C. LP-FT: fit the head on frozen features first, then fine-tune all layers. Deployment shift is exactly where Kumar et al. found fine-tuning from a random head loses to probing, and where LP-FT won on 10 of 10 OOD datasets. The ImageNet head predicts ImageNet classes, and position embeddings alone cannot learn new classes.

**Quiz:** You train LoRA (r = 16 on query and value) for ViT-B/16 and then merge the adapters with W = W0 + (alpha/r)BA (alpha is LoRA's fixed scale setting, not lesson 9's alpha). Compared with the original model, the merged model at inference has:
A. The same parameter count and the same latency
B. About 590K more parameters and a slightly slower forward pass
C. Half the parameters, since A and B replace W0
D. Lower accuracy, because merging rounds the update to low rank

*Answer:* A. The same parameter count and the same latency. Merging adds BA into the existing matrices, so shapes are unchanged and so is the forward cost. The LoRA paper stresses this property: no additional inference latency compared with a fully fine-tuned model. The update was low rank during training too, so merging loses nothing.

**Quiz:** Your linear probe on frozen ViT features gets 91% on your validation set; full fine-tuning gets 90%. What does this most likely tell you?
A. Fine-tuning code has a bug, because FT always wins in distribution
B. The pretrained features already separate your classes well; fine-tuning (maybe with too high a learning rate or too little data) is not adding much
C. Linear probing is overfitting, since it has fewer parameters
D. You should switch to a larger patch size

*Answer:* B. The pretrained features already separate your classes well; fine-tuning (maybe with too high a learning rate or too little data) is not adding much. Probing is a strong baseline whenever the features are good, which is why CLIP reports it. FT usually wins slightly in distribution, but not always: with little data or an aggressive learning rate it can distort useful features. Try a lower learning rate, LLRD or LP-FT before concluding anything.

**Quiz:** You serve 30 classification tasks from one frozen ViT-B/16 and must store as little per task as possible. Which per-task artifact is smallest while still adapting more than the head?
A. A full fine-tuned copy of the backbone per task
B. A merged LoRA model per task
C. A separate position-embedding table per task
D. VPT-shallow: about 38K prompt values plus the head per task

*Answer:* D. VPT-shallow: about 38K prompt values plus the head per task. VPT-shallow with 50 prompts stores 50 x 768 = 38,400 numbers plus the head, 0.04% of ViT-B, and shares one frozen backbone. Merging LoRA into the weights produces a full-size model per task; keeping LoRA unmerged would also be small (about 590K at r = 16 on Q and V), but VPT-shallow is smaller still. Position tables alone cannot learn new classes.

## Lesson 9: Robust fine-tuning of zero-shot models: WiSE-FT and FLYP

Lesson 8 introduced LP-FT: fit the head first so fine-tuning distorts the features less. For CLIP-style models there is a second, almost free trick. Start with two models that share an architecture: the **zero-shot** model you downloaded and the model you **fine-tuned** from it. Now average their weights, number by number, and use the average as a single model.

That sounds like it should fail. Averaging two independently trained networks usually gives garbage, because their hidden units are arranged differently. Wortsman et al. found that a model and its own fine-tuned descendant are different: accuracy stays high along the straight line between them.

$$
\theta_\alpha = (1 - \alpha)\, \theta_{\text{zero-shot}} + \alpha\, \theta_{\text{fine-tuned}}, \qquad \alpha \in [0, 1]
$$
*WiSE-FT (weight-space ensembles for fine-tuning), Eq. 1: alpha = 0 is the zero-shot model, alpha = 1 the fine-tuned one, anything between is one ordinary model of the same size.*

Where does a zero-shot model get a classification head? From the text tower, CLIP's second encoder, trained to place a caption near its matching image (the clip-image-embeddings course covers it): embed a caption such as "a photo of a {class}" for every class and stack the text embeddings as the columns of $W_{\text{zero-shot}}$. The image's embedding dotted with each column gives the logits. Fine-tuning starts from that model, so both endpoints have a head of the same shape, and the head is averaged with everything else.

If only the head was fine-tuned (backbone frozen), the weight average is exactly an average of the two models' logits, because the logits are linear in the head. With end-to-end fine-tuning it is not, and the result is a genuinely new model.

Their headline numbers, for CLIP ViT-L/14 at 336 px on ImageNet: end-to-end fine-tuning raises ImageNet accuracy from 76.2% (zero-shot) to 86.2% but drops the average over five shifted test sets (ImageNetV2, -R, -Sketch, ObjectNet, -A) from 73.3% to 68.6%. WiSE-FT at $\alpha = 0.5$ gets 86.8% on ImageNet and 76.9% on the shifts, better than *both* endpoints on both. The abstract summarizes: 4 to 6 points better under distribution shift than prior work, plus 1.6 points on ImageNet, at no extra cost in training or inference.

**Animation: CLIP ViT-L/14@336: ImageNet vs average of 5 shifts (WiSE-FT Table 1)**
1. Zero-shot CLIP: 76.2% on ImageNet, 73.3% averaged over the five shifted sets. Robust, but not specialized.
2. End-to-end fine-tuning on ImageNet: 86.2% on ImageNet, but the shifts fall to 68.6%, below zero-shot. This is the robustness loss.
3. Average the two models' weights at alpha 0.5: 86.8% and 76.9%. One model, same size and speed, better than either endpoint on both.

**Predict:** You have the zero-shot and fine-tuned weights. How should you choose alpha, and what does trying 11 values cost?

*Answer:* Each alpha is just a different average of the same two weight files, so trying values costs only evaluation, no training. Pick alpha on held-out data. The paper recommends **alpha = 0.5** when you have no information about the shift, since it was close to optimal across their experiments. If you can afford a small labeled sample of the shifted data, choose on that; if you only have in-distribution validation data, that choice will lean toward alpha = 1.

We can watch the same curve on the lesson-6 lab. Our tiny ViT has no text tower, so the closest stand-in for the zero-shot model is the pretrained backbone with its linear-probe head ($\theta_0$, accuracy 73.9% in distribution, 71.7% shifted). For $\theta_1$ we take the LP-FT model trained from it. The paper itself draws the parallel: its zero-shot head plays the role the probe head plays in LP-FT, as the starting point for end-to-end fine-tuning. Same idea, but not CLIP.

**Animation: Weight interpolation in the lab: probe (alpha 0) to LP-FT (alpha 1)**
1. Test accuracy along the line. Every mixed model is at least as good as the probe end (73.9%); alpha 0.5 gives 75.8%, level with LP-FT's 75.9%.
2. Shifted test set: the middle beats both ends. Alpha 0.5 reaches 74.7% versus 71.7% (probe) and 73.8% (LP-FT). Small gains, one seed, but the shape WiSE-FT predicts.
3. Old 8-shape task: alpha 0.5 keeps 97.4% against 91.1% for this seed's LP-FT (3-seed mean 90.6%). Pulling weights back toward the pretrained ones undoes most of the forgetting.

Now the counterexample (one seed). Interpolate from the same probe model to the fine-tune that started from a *random* head instead of the probe head. The two heads have nothing in common, so the straight line between them passes through models whose head no longer matches their features: validation accuracy dips to 69.5% at alpha 0.4, below both ends (73.5% and 71.0%), and shifted accuracy to 68.0% at alpha 0.7, below both ends (71.7% and 68.7%). WiSE-FT works because fine-tuning *starts from* the zero-shot model, head included. Average only a model with its own descendant.

> **warn:** WiSE-FT is not a fix for any pair of checkpoints. It needs the fine-tuned model to have started from the other endpoint, the same architecture and head layout, and an alpha chosen on held-out data. Averaging two unrelated fine-tunes, or a fine-tune with a re-initialized head, can be worse than either.

**FLYP** (Finetune Like You Pretrain, Goyal et al.) changes the fine-tuning loss instead of averaging afterwards. Turn each labeled image into an image and caption pair, with the caption made from its class name ("a photo of a {class}"), and keep training both towers with CLIP's own contrastive loss (in each batch, every image must pick out its own caption among all the batch's captions, via cross-entropy over their similarities). Prediction works exactly like zero-shot: compare the image embedding with the fine-tuned text embeddings of the class prompts. Averaged over 7 out-of-distribution sets (2 from WILDS, a benchmark of real-world shifts such as new regions or new camera locations, and 5 ImageNet shifts), FLYP gains 4.2 points over standard fine-tuning and beats LP-FT by more than 1 point both ID and OOD; it also combines with weight ensembling.

The authors checked the obvious explanations. Updating the text tower with cross-entropy, or using text embeddings of class names as a cross-entropy head, both still did worse than FLYP. Their conclusion: fine-tuning *the same way you pretrained* is what matters. The mechanics of the contrastive loss itself belong to the clip-image-embeddings course.

**Animation: Robust fine-tuning options for a zero-shot model**
1. LP-FT changes how training starts: a fitted head first, so gradients distort the features less. Needs only an image model; costs one cheap extra stage.
2. FLYP changes the loss: train both towers contrastively on class-name captions. Needs the text tower during training, and predicts with text embeddings afterwards.
3. WiSE-FT happens after training, whichever way you fine-tuned: average with the zero-shot weights and choose alpha on held-out data. No training or inference cost, so it is worth trying whenever shift is expected.

> **key:** For a zero-shot model facing distribution shift: fine-tune from the zero-shot head (or LP-FT for an image-only model), consider FLYP if you can train the text tower, and always try WiSE-FT afterwards. It is free at inference, and alpha 0.5 is the paper's default when you cannot measure the shift.

**Quiz:** WiSE-FT averages the weights of a zero-shot CLIP model and its fine-tuned version. Why does averaging work here when averaging two independently trained networks usually fails?
A. Because CLIP has no nonlinearities
B. Because averaging is done on the logits, not the weights
C. Because both models were trained on the same data
D. Because the fine-tuned model started from the zero-shot one, and the two are joined by a linear path in weight space along which accuracy stays high

*Answer:* D. Because the fine-tuned model started from the zero-shot one, and the two are joined by a linear path in weight space along which accuracy stays high. The paper notes that ensembling all layers of unrelated networks typically gives no better than random accuracy, but a model and its own fine-tuned descendant share part of their optimization trajectory, and empirically accuracy stays high along the straight line between them. Only when just the head is fine-tuned is the weight average the same as a logit average.

**Quiz:** You fine-tuned a CLIP model on product photos and found that WiSE-FT at alpha 0.5 is best on a small labeled sample of next quarter's photos. What does serving that model cost compared with serving the fine-tuned model?
A. The same: it is one model of the same size, with averaged weights
B. Twice the compute, since two models run
C. Half the compute, because the weights are halved
D. Extra text-tower calls at every request

*Answer:* A. The same: it is one model of the same size, with averaged weights. WiSE-FT averages the weights once, offline. The result has exactly the architecture of either endpoint, so inference cost does not change; the paper stresses no extra compute in fine-tuning or inference. An output-space ensemble would run two models, which is the cost WiSE-FT avoids. The zero-shot head is already a matrix inside the model, so no text tower runs at inference.

**Quiz:** FLYP fine-tunes CLIP with the contrastive loss on (image, "a photo of a {class}") pairs. Which ingredient did its authors find mattered beyond simply updating the text encoder or using text-derived heads?
A. Using a larger batch size than pretraining
B. Freezing the image encoder
C. The loss itself: fine-tuning the same way as pretraining beat cross-entropy even with those other factors matched
D. Removing the temperature parameter

*Answer:* C. The loss itself: fine-tuning the same way as pretraining beat cross-entropy even with those other factors matched. Their ablations matched the other factors: updating the language encoder with cross-entropy, and a cross-entropy head built from class-name text embeddings, both still did worse than FLYP. They conclude that fine-tuning exactly as you pretrain is what drives the gain.

## Sources

- [Dosovitskiy et al. 2020, An Image is Worth 16x16 Words (ViT)](https://arxiv.org/abs/2010.11929)
- [Touvron et al. 2020, Training data-efficient image transformers (DeiT)](https://arxiv.org/abs/2012.12877)
- [Kumar et al. 2022, Fine-Tuning can Distort Pretrained Features (LP-FT)](https://arxiv.org/abs/2202.10054)
- [Hu et al. 2021, LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [Bao et al. 2021, BEiT: BERT Pre-Training of Image Transformers](https://arxiv.org/abs/2106.08254)
- [Cubuk et al. 2019, RandAugment](https://arxiv.org/abs/1909.13719)
- [Zhang et al. 2017, mixup: Beyond Empirical Risk Minimization](https://arxiv.org/abs/1710.09412)
- [Radford et al. 2021, CLIP (linear probe evaluation)](https://arxiv.org/abs/2103.00020)
- [Hugging Face Transformers: image classification fine-tuning guide](https://huggingface.co/docs/transformers/tasks/image_classification)
- [Hugging Face Transformers: ViT model docs](https://huggingface.co/docs/transformers/model_doc/vit)
- [Hugging Face PEFT: LoRA for image classification](https://huggingface.co/docs/peft/main/en/task_guides/image_classification_lora)
- [timm quickstart (create_model, num_classes, data config)](https://huggingface.co/docs/timm/quickstart)
- [Steiner et al. 2021, How to train your ViT? Data, Augmentation, and Regularization in Vision Transformers](https://arxiv.org/abs/2106.10270)
- [He et al. 2021, Masked Autoencoders Are Scalable Vision Learners (MAE)](https://arxiv.org/abs/2111.06377)
- [Oquab et al. 2023, DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193)
- [Wortsman et al. 2021, Robust fine-tuning of zero-shot models (WiSE-FT)](https://arxiv.org/abs/2109.01903)
- [Goyal et al. 2022, Finetune like you pretrain (FLYP)](https://arxiv.org/abs/2212.00638)
- [Jia et al. 2022, Visual Prompt Tuning](https://arxiv.org/abs/2203.12119)
- [Tschannen et al. 2025, SigLIP 2: Multilingual Vision-Language Encoders](https://arxiv.org/abs/2502.14786)
- [Hugging Face: google/siglip2-base-patch16-224 model card](https://huggingface.co/google/siglip2-base-patch16-224)
- [Hugging Face: depth-anything/Depth-Anything-V2-Small-hf model card](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf)
- [Hugging Face Transformers: Trainer and TrainingArguments](https://huggingface.co/docs/transformers/main_classes/trainer)
