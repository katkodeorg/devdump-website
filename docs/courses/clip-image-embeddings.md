# CLIP and image embeddings: learning vision from captions

How CLIP aligns image and text encoders, why temperature matters, training a small CLIP, zero-shot prompts, SigLIP, data curation, measuring retrieval, the modality gap, and choosing an image embedding.

Applied AI · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/clip-image-embeddings

Why it matters: CLIP learns shared embeddings with transformer encoders.

Prerequisites: [Embeddings and representation learning: from IDs to vectors](https://devdump.katkode.com/courses/study-embeddings-and-representation-learning.md), [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md)

## What you will learn

- Explain why a contrastive objective on image-caption pairs learns faster than predicting the caption text
- Compute the symmetric CLIP loss for a small batch and its gradient, and explain how temperature concentrates it on hard negatives
- Train a small two-tower contrastive model with a learned, clamped logit scale and track held-out recall@K
- Build a zero-shot classifier from prompt templates and explain why ensembling helps
- Compute the SigLIP sigmoid loss and explain how sharded softmax and SigLIP's ring avoid the full similarity matrix
- Explain how filtering and balancing image-text data (LAION, DataComp, MetaCLIP) changes model quality at fixed compute
- Compute image-text recall@K in both directions and diagnose the modality gap and compositional failures
- Choose between CLIP-family and self-supervised (DINOv2) image embeddings for a search product

## Lesson 1: Why CLIP learns from captions instead of fixed labels

A standard image classifier is trained on a fixed label set. ImageNet has 1000 classes and about 1.28 million hand-labeled training images. If you later need a class the dataset never had, say *forklift* or *a whiteboard sketch*, you collect and label new data and train again.

The web already pairs billions of images with free text: alt text, titles, captions. That text names far more concepts than any label set. CLIP (Contrastive Language-Image Pre-training, Radford et al., OpenAI, 2021) asks: can a model learn visual concepts from this natural language supervision, then recognize new categories just from their names? Recognizing a class from its name alone, with zero labeled examples of it, is called **zero-shot** classification.

The CLIP team built a dataset of **400 million (image, text) pairs** from the internet, which the paper calls WIT (WebImageText). To cover many concepts they searched for pairs whose text contains one of 500,000 queries: every word that occurs at least 100 times in English Wikipedia, two-word phrases (bigrams) whose words co-occur far more than chance (high PMI, from the embeddings course), titles of often-searched Wikipedia articles, and WordNet synsets. WordNet is a hand-built dictionary of English that groups words into sets of synonyms, one set per concept, called synsets. They kept up to 20,000 pairs per query to balance the result.

The obvious way to use these pairs is to train an image model to *generate* the caption word by word, like an image captioner. The paper tried that first, along with a looser target: the caption's **bag of words**, which words it contains with their order thrown away.

**Predict:** The paper compared three objectives by how fast each learns ImageNet zero-shot: (a) a transformer predicting the exact caption, (b) a model predicting the caption's bag of words, (c) a contrastive model that only picks which caption in the batch fits the image. Rank them slowest to fastest.

*Answer:* Slowest to fastest: **exact caption, then bag of words, then contrastive.** In the paper's Figure 2, a 63M-parameter caption transformer learned ImageNet recognition 3x slower than the bag-of-words predictor, and swapping the predictive objective for a contrastive one gave a further 4x efficiency gain.

The reason: predicting the exact words is hard because the same photo can be described in endless ways. Picking which text *as a whole* goes with which image is an easier proxy task that still forces the model to learn what the image shows.

So CLIP uses two separate encoders, one per modality (a *modality* is a kind of input: images or text). The **image encoder** is one of two kinds:

- A **ResNet** (residual network, He et al., 2015): a convolutional network, a stack of small learned filters slid across the picture, with the skip connections you met as residual connections in the transformer course. ResNet-50 is the 50-layer version.
- A **Vision Transformer** (ViT, Dosovitskiy et al., 2020), which cuts the image into square patches, turns each patch into a vector as if it were a token, and runs a transformer over them. The name gives size and patch: ViT-B/32 is the Base model with 32 by 32 pixel patches, ViT-L/14 the Large model with 14 by 14 patches, so a 224 pixel image becomes 16 x 16 = 256 tokens.

The **text encoder** is a transformer like GPT-2's. The base model is 12 layers, 512 wide, 8 heads, 63M parameters. It reads byte-pair tokens (the subword pieces from the transformer course) from a 49,152-token vocabulary. The text is wrapped in a start token [SOS] and an end token [EOS]; the released code gives the encoder 77 positions with both included, so a caption keeps at most 75 tokens (the paper states the cap as 76). The encoder uses masked self-attention, so each token sees only the tokens before it; the [EOS] token at the end is therefore the one position that has seen the whole caption, and its top-layer activation is the text's feature vector.

Each encoder's output goes through one **linear projection** (a learned matrix multiply) into a shared embedding space, then is **L2-normalized**: divided by its length, the square root of the sum of its squared entries, so its length becomes 1. Cosine similarity is the dot product divided by both lengths, so once both lengths are 1, a plain dot product between an image vector and a text vector *is* their cosine similarity.

**Animation: CLIP's two towers meet in one embedding space**
1. A batch of N images goes through the image encoder. A single linear layer maps each feature vector into the shared space, and normalization puts it on the unit sphere.
2. The N captions from the same batch go through the text transformer in parallel. The paper uses only a linear projection here too, not the nonlinear head common in self-supervised vision.
3. Every image vector is dotted with every text vector, giving an N x N matrix of cosine similarities. Only the N diagonal pairs actually came together on the web.
4. The loss rewards high similarity for the N true pairs and low similarity for the N squared minus N wrong pairings. Gradients flow back into both encoders, so they learn one shared space.

Training details from the paper: both encoders start from scratch (no ImageNet weights, no pretrained language model), the only data augmentation is a random square crop, every model trains for 32 epochs (32 full passes over the 400 million pairs) with Adam (the adaptive optimizer from the transformer course), and the batch is **32,768 pairs**. The largest models were a ViT-L/14 and a ResNet scaled up EfficientNet-style, growing its width, depth and input resolution together, to about 64x the compute of ResNet-50 (RN50x64).

> **key:** CLIP does not learn to describe images. It learns two encoders whose outputs agree: a matching image and caption land close together in one shared vector space, and non-matching ones land apart. Everything else in this course (zero-shot classification, retrieval, the failure modes) follows from that geometry.

**Quiz:** Why does CLIP project both encoders into one shared space and L2-normalize the result?
A. So images can be decoded back into captions
B. So a single dot product directly measures image-text similarity on a fixed scale
C. So the text encoder can reuse the image encoder's weights
D. Because normalization is what makes the encoders train from scratch

*Answer:* B. So a single dot product directly measures image-text similarity on a fixed scale. With both vectors in the same space and of unit length, their dot product is their cosine similarity, a number between -1 and 1 that is comparable across every pair. CLIP has no decoder, the two towers share no weights, and training from scratch is a separate choice.

**Quiz:** A teammate proposes training CLIP to generate each image's exact caption word by word, arguing it gives a richer signal than picking a caption from the batch. What did the CLIP paper find?
A. Exact-caption generation learned fastest, since every word is a target
B. Bag-of-words prediction learned fastest, since word order adds noise
C. Picking the right caption learned fastest; exact words are hard to guess
D. All three learned at the same speed once model size was matched

*Answer:* C. Picking the right caption learned fastest; exact words are hard to guess. In the paper's Figure 2, the caption transformer learned ImageNet zero-shot 3x slower than a bag-of-words predictor, and the contrastive objective was a further 4x more efficient. The same photo can be described in endless ways, so predicting the exact words spends effort on wording; choosing which caption fits still forces the model to learn what the image shows.

## Lesson 2: The contrastive loss on a 4 x 4 batch

Recall from the embeddings course that a softmax turns scores into probabilities, and cross-entropy is the negative log of the probability given to the right answer. CLIP applies both to a similarity matrix.

Take a toy batch of N = 4 pairs: photos of a dog, a cat, a red car and a bird, with captions *a dog running on grass*, *a cat asleep on a sofa*, *a red car parked outside*, *a small bird on a branch*. Suppose the encoders currently give the cosine similarities below (made-up toy numbers; rows are images, columns are captions).

Call the cosine of image $i$ and caption $j$ $s_{ij}$. Before the softmax, each cosine is divided by a **temperature** $\tau$, the knob from the embeddings course's contrastive loss. CLIP starts at $\tau = 0.07$, which multiplies every cosine by $1/0.07 = 14.29$; lesson 3 explains why. The scaled scores that go into a softmax are called **logits**.

Every off-diagonal cell is a **negative**, a wrong pairing of an image with another image's caption. A **hard negative** is a negative that scores almost as high as the true pair, so it is the one most likely to be confused with it.

**Animation: Image-to-text similarities and their softmaxes (tau 0.07)**
1. Raw cosine similarities s_ij. Each true pair sits on the diagonal. Note the cat photo scores 0.26 with the dog caption, close to its own 0.29: a hard negative.
2. The training signal: for each row, the diagonal cell is the right answer among 4 choices. The same holds for each column.
3. Divide by the temperature tau = 0.07 (CLIP's starting value), which multiplies every cosine by 14.29. These are the logits.
4. Softmax over each row: for each image, a probability over the 4 captions. The cat row gives only 0.55 to its caption and 0.36 to the dog caption.
5. Softmax over each column instead: for each caption, a probability over the 4 images. The dog caption gives 0.63 to the dog photo and 0.31 to the cat photo.
6. The loss reads only the diagonal of each softmax. The lowest diagonal probabilities (cat row 0.55, cat column 0.61, dog column 0.63) produce most of the loss and the largest gradients.

$$
\mathcal{L}_{\text{img}} = -\frac{1}{N}\sum_{i=1}^{N}\log\frac{e^{s_{ii}/\tau}}{\sum_{j=1}^{N}e^{s_{ij}/\tau}},\qquad \mathcal{L}_{\text{txt}} = -\frac{1}{N}\sum_{i=1}^{N}\log\frac{e^{s_{ii}/\tau}}{\sum_{j=1}^{N}e^{s_{ji}/\tau}},\qquad \mathcal{L}=\tfrac{1}{2}\left(\mathcal{L}_{\text{img}}+\mathcal{L}_{\text{txt}}\right)
$$
*For each image, minus the log of the softmax probability its own caption gets among all N captions, averaged over images; the same for each caption among all N images; the loss is the mean of the two. s_ij is the cosine of image i and caption j, tau the temperature.*

Work it through for the batch at $\tau = 0.07$. For the dog row, the logits are 4.43, 3.43, 1.43 and 2.00. Their exponentials are 83.8, 30.8, 4.2 and 7.4, which sum to 126.2, so the softmax gives the dog caption $83.8 / 126.2 = 0.664$, and that row's loss is $-\ln 0.664 = 0.409$. All row losses, each $-\ln$ of the diagonal row probability: 0.409 (dog), 0.594 (cat), 0.082 (car), 0.259 (bird), mean $\mathcal{L}_{\text{img}} = 0.336$. Column losses: 0.466, 0.491, 0.102, 0.277, mean $\mathcal{L}_{\text{txt}} = 0.334$. The total is their average, **0.335**.

The two directions are not identical. The cat row is hurt by one confusable caption, while the dog and cat columns are each hurt by one confusable image, the other pet photo. Using both directions trains the image tower to separate captions and the text tower to separate images.

The paper calls this a symmetric cross-entropy over the similarity scores and traces it to the multi-class N-pair loss (Sohn, 2016), popularized as the **InfoNCE** loss by Oord et al. (2018): one positive scored against $N - 1$ negatives with a softmax cross-entropy. NCE stands for noise-contrastive estimation, learning by telling real pairs from noise, and the Info refers to the mutual-information bound you met in the embeddings course. The other N squared minus N pairs in the batch act as free *negatives*: no one labels them, they are simply the captions that came with other images.

```
# Figure 3 of the CLIP paper, lightly trimmed (numpy-like pseudocode)
I_f = image_encoder(I)   # [n, d_i]
T_f = text_encoder(T)    # [n, d_t]

I_e = l2_normalize(np.dot(I_f, W_i), axis=1)   # [n, d_e]
T_e = l2_normalize(np.dot(T_f, W_t), axis=1)   # [n, d_e]

# scaled pairwise cosine similarities [n, n]
logits = np.dot(I_e, T_e.T) * np.exp(t)

labels = np.arange(n)
loss_i = cross_entropy_loss(logits, labels, axis=0)
loss_t = cross_entropy_loss(logits, labels, axis=1)
loss = (loss_i + loss_t) / 2
```
*t is a learned scalar; exp(t) is 1/tau. The labels are just 0..n-1 because pair i sits on the diagonal.*

> **warn:** A common misreading: the off-diagonal pairs are not known to be unrelated. Two captions in a batch may both describe dogs. The loss still pushes them apart, so duplicates and near-duplicates in a batch become false negatives. With 32,768 pairs per batch this is noise the model tolerates, not something the loss detects.

**Quiz:** In the toy batch, which single change would lower the image-to-text loss the most?
A. Raise the car photo's similarity to its caption from 0.33 to 0.40
B. Lower the bird photo's similarity to the car caption from 0.10 to 0.05
C. Lower the cat photo's similarity to the dog caption from 0.26 to 0.15
D. Raise every similarity in the matrix by 0.05

*Answer:* C. Lower the cat photo's similarity to the dog caption from 0.26 to 0.15. The cat row has the highest row loss (0.594) because the dog caption competes at 0.26 vs 0.29. Removing that hard negative helps most. The car row is already at 0.92 probability, the bird-car cell is tiny after the exponential, and adding the same constant to a whole row leaves its softmax unchanged.

**Quiz:** A teammate computes only the row-wise softmax loss (image to text) and drops the column-wise term. What does training lose?
A. The column term: no softmax ever asks each caption to pick its own image out of the batch, so text-to-image retrieval gets no direct signal
B. Nothing, because the column softmax is the transpose of the row softmax
C. The temperature, because it only appears in the column term
D. The negatives, because rows contain only the positive pair

*Answer:* A. The column term: no softmax ever asks each caption to pick its own image out of the batch, so text-to-image retrieval gets no direct signal. Row and column softmaxes normalize over different sets (captions per image vs images per caption), so their values differ, as the toy shows (0.66 vs 0.63 for the dog pair). The temperature scales both terms, and each row has N minus 1 negatives.

## Lesson 3: Temperature: why CLIP multiplies cosines by up to 100

Cosine similarities live in $[-1, 1]$, and in practice the gaps between them are small, a few hundredths in our toy. Fed straight into a softmax, such small gaps produce almost uniform probabilities. The **temperature** $\tau$ fixes this: the logits are $s_{ij}/\tau$, so a small $\tau$ stretches small cosine gaps into large logit gaps.

CLIP does not hand-tune $\tau$. The paper learns it directly as a log-parameterized scalar: it stores $t = \ln(1/\tau)$ and the pseudocode multiplies the cosines by $e^t$, which stays positive whatever value a gradient step gives $t$. It starts at the equivalent of $\tau = 0.07$, so $t = \ln 14.29 = 2.66$ and the logit scale is about 14.3, and it is clipped so the logits are never scaled by more than 100, which the authors found necessary for training stability.

**Predict:** Same 4 x 4 batch, but with no temperature ($\tau = 1$, logits equal the raw cosines). What will the total loss be, roughly?

*Answer:* About **1.26**, barely below $\ln 4 = 1.386$, the loss of a model that guesses uniformly among 4 captions: it gives the right caption $1/4$, and $-\ln(1/4) = \ln 4$. Every row softmax lands between 0.22 and 0.30, because $e^{0.31}$ and $e^{0.24}$ are nearly equal.

The embeddings already rank every true pair first in its row, yet the loss says the model knows almost nothing. Without a temperature the gradient keeps pushing even on pairs that are ranked correctly, and it cannot focus on the hard negatives.

**Animation: Row softmax of the same batch at three temperatures**
1. tau = 1: probabilities are nearly uniform. Total symmetric loss 1.26, close to ln 4 = 1.386.
2. tau = 0.07 (CLIP's initial value, logit scale 14.29): the diagonal stands out, the cat row still splits 0.55 vs 0.36. Total loss 0.335.
3. tau = 0.01 (logit scale 100, the cap): a 0.03 cosine gap becomes a 3-logit gap, so even the cat row gives 0.95 to its caption. Total loss 0.008.

Why not just fix $\tau$ very small from the start? The gradient answers it. For one row, let $p_j$ be the softmax probability of caption $j$ and $y_j$ the target (1 for the true caption, 0 otherwise). The derivative of the row loss with respect to each cosine is $p_j$ minus $y_j$, divided by $\tau$: every negative is pushed down in proportion to the probability it steals, and the true pair is pulled up by the probability it is missing.

$$
\frac{\partial \mathcal{L}_i}{\partial s_{ij}} = \frac{p_{ij} - y_{ij}}{\tau},\qquad p_{ij} = \frac{e^{s_{ij}/\tau}}{\sum_{k} e^{s_{ik}/\tau}}
$$
*Derivative of row i's loss with respect to cosine s_ij: the softmax probability minus the one-hot target, divided by the temperature. The derivative of cross-entropy with respect to its logits is p minus y, and each logit is s_ij divided by tau.*

**Animation: Size of the gradient on each cosine, one row of the toy batch**
1. Dog row at tau = 1: pushes on the negatives are 0.260 (cat), 0.226 and 0.235. The hard negative gets only 36% of the total push on negatives; the gradient is spread almost evenly.
2. Dog row at tau = 0.07: the cat caption now takes 3.49 of the 4.80 total push on negatives, 73%. The loss concentrates on the confusable pair.
3. Dog row at tau = 0.01: the row is already right (p = 0.999), so the whole gradient shrinks to 0.091, all of it on the cat caption. Easy rows saturate and stop teaching.
4. Cat row at tau = 0.01: its margin over the dog caption is only 0.03, so the push stays large, 4.74 on each of the two pet cells and 0 elsewhere. Small tau spends the gradient on the hardest pairs only.

So a smaller $\tau$ concentrates the gradient on the few most confusable pairs and lets already-correct rows saturate. That is good once the embeddings are decent, but at initialization almost every pair is confusable at random, and a tiny $\tau$ would amplify whichever noise happens to rank first (and any mislabeled pair, as the plot below shows). Learning $\tau$ lets the model sharpen the distribution as its embeddings improve (that is one way to see it; the paper's stated reason is simpler: a learned $\tau$ need not be tuned as a hyperparameter).

The modality gap paper (Liang et al., 2022; lesson 8 explains the gap) reports that CLIP's final learned temperature is $\tau = 1/100$, the clip value. That is why CLIP code multiplies cosines by 100 before a softmax at inference time, as in the README example of OpenCLIP, an open-source reimplementation of CLIP covered in lesson 6. Lesson 4 trains a small model and watches the learned scale move.

**Animation: Dog-row loss as the logit scale grows**
1. The dog row: the true caption beats the cat caption by m = 0.07 and the others by 0.21 and 0.17. Loss falls from 1.28 at scale 1 to 0.41 at scale 14.3 and near 0 at 100.
2. Shrink the margin to 0.01 (a much harder negative). The loss stays high far longer: the larger the scale, the more a small margin is rewarded or punished.
3. Make the margin negative (-0.03): the wrong caption now scores higher, as with a mislabeled web pair. Loss grows roughly linearly with the scale, so a large scale amplifies noisy pairs.

> **key:** The temperature turns a ranking of small cosine gaps into a confident probability. Its value decides how sharply the loss concentrates on hard negatives, which is why CLIP learns it and caps the logit scale at 100 for stability.

**Quiz:** You fine-tune CLIP on your own data and freeze the logit scale at 1 (tau = 1) by mistake. What will you most likely observe?
A. Training diverges because the logits are too large
B. The loss converges to zero quickly
C. Zero-shot accuracy is unchanged because ranking ignores the scale
D. The loss stays near ln N and learns slowly, since tiny cosine gaps give almost uniform softmaxes

*Answer:* D. The loss stays near ln N and learns slowly, since tiny cosine gaps give almost uniform softmaxes. With cosines in [-1, 1] and no scaling, the softmax over N items stays close to uniform, so the loss sits near ln N, as the toy showed (1.26 vs ln 4 = 1.386). Ranking at inference does ignore the scale, but training dynamics do not.

**Quiz:** Why does a larger logit scale make the loss more sensitive to mislabeled pairs?
A. Because the scale changes which caption has the highest cosine
B. Because when the wrong caption wins by a margin m, the row loss grows about linearly in scale times m
C. Because scaling by 100 overflows float16
D. Because the scale is applied only to the off-diagonal entries

*Answer:* B. Because when the wrong caption wins by a margin m, the row loss grows about linearly in scale times m. Multiplying all logits by s does not change the ranking, but for a row where a wrong caption beats the right one by m, the loss behaves like s times m for large s (see the plot with m = -0.03). The scale multiplies every entry, and overflow is avoided by subtracting the max.

**Quiz:** At tau = 0.01 the dog row's total gradient is 0.091 while the cat row's is 4.74. What explains the difference?
A. The cat row has more negatives
B. The temperature is applied only to the cat row
C. The dog row already gives its true caption probability 0.999, so p minus y is nearly zero everywhere; the cat row's 0.03 margin still leaves the dog caption with 0.047
D. Gradients are clipped at 0.1 in CLIP

*Answer:* C. The dog row already gives its true caption probability 0.999, so p minus y is nearly zero everywhere; the cat row's 0.03 margin still leaves the dog caption with 0.047. The gradient on each cosine is (p - y) / tau. In the dog row p is almost exactly the target, so even dividing by 0.01 leaves 0.091. In the cat row the dog caption keeps p = 0.047, and 0.047 / 0.01 = 4.74. Both rows have three negatives and the same tau.

## Lesson 4: Build a small CLIP: frozen text tower, trained projection, real recall

Three lessons of math; now train one. A full CLIP needs hundreds of GPUs, so we shrink every part but the objective. The images are synthetic scenes with two shapes, one in the left half and one in the right, drawn from 8 colors and 5 shapes: 1,560 distinct scenes. Each caption reads like *a red circle on the left and a blue square on the right*, sometimes with the two clauses in the other order. We render 6,144 training images of randomly chosen scenes at 64 x 64 pixels, and for testing draw 500 fresh images of 500 different scenes (shapes at new sizes and positions; most of these scenes also occur in training).

The setup borrows from **LiT** (Locked-image Tuning, Zhai et al., 2022). LiT names each tower L (locked: pretrained and frozen), U (unlocked: pretrained and trained) or u (trained from random weights), and found that a locked pretrained image tower with an unlocked text tower, Lu, works best.

On a CPU we have the opposite asset: a small pretrained *text* encoder, all-MiniLM-L6-v2 (a 6-layer sentence-embedding transformer that outputs 384-dimensional vectors), and no small pretrained image model. So our setup is uL: the text tower is MiniLM, frozen, followed by one trained linear projection from 384 to 128 dimensions; the image tower is a small CNN (four convolution blocks, then a linear layer to 128 dimensions) trained from scratch. The learnable logit scale is stored as $t = \ln(1/\tau)$, starts at $\tau = 0.07$ and is clamped at 100, exactly as in lesson 3. Everything else is the symmetric loss of lesson 2.

We score it with **recall@K** (R@K): a caption query scores 1 if its own image is among the K most similar of the 500 test images, else 0, averaged over queries, so chance R@1 is 1/500. Image to caption is the same with images as queries. Lesson 9 covers the protocol in full.

```
img = SmallCNN(out_dim=128)               # image tower, trained from scratch
txt_proj = nn.Linear(384, 128)            # on top of frozen MiniLM vectors E
t = nn.Parameter(torch.tensor(math.log(1 / 0.07)))   # log logit scale
opt = torch.optim.Adam([*img.parameters(), *txt_proj.parameters(), t], lr=1e-3)

for epoch in range(10):
    for idx in batches(n_train, batch_size=256):
        I = F.normalize(img(images[idx]), dim=-1)
        T = F.normalize(txt_proj(E[caption_ids(idx)]), dim=-1)
        scale = t.exp().clamp(max=100)
        logits = scale * I @ T.T
        labels = torch.arange(len(idx))
        loss = (F.cross_entropy(logits, labels) +
                F.cross_entropy(logits.T, labels)) / 2
        opt.zero_grad(); loss.backward(); opt.step()
        with torch.no_grad():
            t.clamp_(max=math.log(100))   # cap the logit scale at 100
    print(epoch + 1, recall_at_k(test_images, test_captions), t.exp().item())
```
*The core of train_tiny.py (helpers omitted). It takes about 15 seconds per epoch on 2 CPU threads; the numbers below are its real output.*

**Animation: Held-out recall while training (500 test scenes)**
1. Epoch 0: random towers, recall at chance (1/500 = 0.002 at R@1). Caption-to-image R@1 0.002, R@5 0.006.
2. Epoch 2: mean training loss 3.92, logit scale 14.4. Caption-to-image R@1 0.054, R@5 0.270.
3. Epoch 4: mean training loss 1.42, logit scale 15.2. Caption-to-image R@1 0.120, R@5 0.582.
4. Epoch 7: mean training loss 0.60, logit scale 16.5. Caption-to-image R@1 0.704, R@5 0.998.
5. Epoch 10: mean training loss 0.47, logit scale 17.5. Caption-to-image R@1 0.686, R@5 0.998.

Two things to read off the run (one seed on synthetic scenes, like every training result in this course). First, recall climbs from chance to caption-to-image R@1 **0.686** and R@5 **0.998** after 10 epochs, with a dip at epoch 6 that recovers. Per-epoch recall on 500 test images is jumpy, so judge a run by its trend, not one epoch.

Second, the learned logit scale moves only from 14.3 to **17.5** ($\tau$ from 0.070 to 0.057): it dips to 14.2 in epoch 1, then rises every epoch. Raising the scale lowers a row's loss only when the true pair's cosine beats the probability-weighted average cosine of its row, and raises it when a wrong caption wins (the plot in lesson 3), so the scale can grow only as fast as the embeddings improve. CLIP's 32 epochs over 400 million pairs ended at the cap of 100; our 240 steps are nowhere near that.

**Predict:** We train the same model with batch sizes 32, 64, 256 and 1024 for the same 10 epochs over the same 6,144 images, with one learning rate. Which batch size gives the best held-out recall here?

*Answer:* In our runs the best caption-to-image R@1 came from **batch 256** (batch 32: 0.264, batch 64: 0.500, batch 256: 0.686, batch 1024: 0.032). Neither extreme wins. Batch 32 had the lowest training loss (0.063), since picking 1 caption of 32 is easy, yet its recall swung between 0.17 and 0.63 across epochs. Batch 1024 got only 60 optimizer steps (batch 256 got 240, batch 32 got 1,920) and was barely trained (R@1 0.032, chance 0.002). At fixed epochs on a small dataset, batch size trades negatives per step against the number of steps (one learning rate for all), so this compares step counts as much as batch sizes: at equal steps and a tuned learning rate, larger batches give each row more negatives. CLIP's regime differs: with hundreds of millions of pairs even a 32k batch gets many steps, and SigLIP found gains saturate near 32k.

**Animation: Batch size vs held-out caption-to-image recall (10 epochs)**
1. Recall@1 after 10 epochs for each batch size, same data and learning rate. Final-epoch R@1: batch 256 is best at 0.686. Batch 64 ends at 0.500 (0.718 one epoch earlier), batch 32 at 0.264, and batch 1024, with only 60 steps, barely trained at 0.032.
2. Recall@5 for the same runs. Recall@5 tells the same story: 0.772, 0.956, 0.998 and 0.152. One seed per run, so treat small differences as noise.

> **warn:** Our scene set is small, so a batch holds repeats. With 1,560 scenes, a batch of 256 contains about 21 pairs of images with the same scene on average, and a batch of 1,024 about 336. Each repeat is a false negative: the loss pushes apart an image and a caption that actually match. Web data has the same problem with near-duplicates, which is one reason curation (lesson 7) matters.

Scaling this to many GPUs adds one step, covered in lesson 6: each device must collect every other device's embeddings (an *all-gather*) so that each row's softmax can see the whole batch. Lesson 6 also runs that step on two CPU processes and checks that it reproduces the single-process loss and gradients.

SigLIP's sigmoid loss (also lesson 6) can avoid the all-gather.

> **key:** A working contrastive trainer is about 20 lines: two towers, L2 normalization, a log-parameterized and clamped logit scale, and the symmetric cross-entropy. What decides the result is everything around it: the data, the batch (its size and its false negatives), and how you measure recall.

**Quiz:** In the code, the logit scale is stored as t = ln(1/tau) and clamped with t.clamp_(max=ln 100) after each step. What would go wrong if you instead stored tau directly as a parameter starting at 0.07?
A. Nothing, it is the same parameter
B. A large gradient step could push tau to zero or below, making the logits infinite or flipping their sign; exp(t) is always positive
C. The model would ignore the temperature entirely
D. Adam cannot optimize scalars

*Answer:* B. A large gradient step could push tau to zero or below, making the logits infinite or flipping their sign; exp(t) is always positive. Storing the log keeps the scale positive whatever value the optimizer gives t, which is why the CLIP paper parameterizes it that way. A raw tau near 0.07 is one bad step from zero or a negative value. The clamp then enforces CLIP's cap of 100 on the scale.

**Quiz:** Our tiny model keeps the MiniLM text tower frozen. According to the LiT paper, which variant would usually transfer best if a good pretrained image tower were available?
A. uu: both towers from scratch
B. UU: both pretrained and both trained
C. Lu: a locked pretrained image tower with a text tower trained during contrastive tuning
D. Uu: a pretrained image tower trained further, with a text tower from scratch

*Answer:* C. Lu: a locked pretrained image tower with a text tower trained during contrastive tuning. LiT compared the settings and found that a locked pretrained image model with an unlocked text model works best, naming it Locked-image Tuning. Training the pretrained image tower further (U) did worse in their runs, and training both towers from scratch (uu) needs far more data to catch up.

## Lesson 5: Zero-shot classification with prompts, probes and robustness

Because images and text share one space, a set of class names *becomes* a classifier. To classify an image among classes dog, cat and car:

1. Write each class into a prompt, such as *a photo of a dog.*
2. Encode each prompt with the text encoder and normalize it. These vectors are the classifier's weights.
3. Encode and normalize the image, take its cosine with each class vector, multiply by the logit scale and apply a softmax.

No labeled examples of the task are used, hence *zero-shot*. The text vectors can be computed once and cached, so classification costs one image encoding plus a small matrix multiply.

$$
p(c \mid x) = \frac{\exp\big(s\cdot \cos(f(x), w_c)\big)}{\sum_{k}\exp\big(s\cdot\cos(f(x), w_k)\big)},\qquad w_c = \frac{g(\text{prompt}(c))}{\lVert g(\text{prompt}(c))\rVert}
$$
*The probability of class c is a softmax, over all classes, of s times the cosine between the image embedding f(x) and w_c, the normalized text embedding of class c's prompt. f is the image encoder, g the text encoder, s the logit scale (100 for trained CLIP).*

Toy example. A dog photo has these cosines with three prompts built from the template *a photo of a {label}.*: dog 0.30, cat 0.26, car 0.12. At scale 100 the logits are 30, 26 and 12, so the softmax gives **dog 0.982, cat 0.018, car 0.000**. At scale 1 the same cosines would give 0.358, 0.344 and 0.299: the ranking is identical, but the scale decides how confident the output looks.

Now a second template, *a sketch of a {label}.*, gives dog 0.24, cat 0.26, car 0.15, and the softmax picks **cat** (0.881). One template can be unlucky.

CLIP's fix is **prompt ensembling**: average the normalized text embeddings of several templates per class, normalize again, and use that as the class vector (the OpenAI prompt-engineering notebook does exactly this). Suppose the two template embeddings $a$ and $b$ of each class have cosine 0.9 with each other. Their sum has squared length $\|a\|^2 + \|b\|^2 + 2\,a \cdot b = 1 + 1 + 1.8 = 3.8$, so the average has length $\sqrt{3.8}/2 = 0.975$. Renormalizing divides the sum by $\sqrt{3.8}$, so if the image has cosines $c_A$ and $c_B$ with the two templates, its cosine with the class vector is $(c_A + c_B)/\sqrt{3.8}$: dog 0.277, cat 0.267, car 0.139. At scale 100 that is **dog 0.736, cat 0.264**, back to the right answer.

**Animation: Zero-shot probabilities for one dog photo**
1. Template A (a photo of a {label}.) at logit scale 1: nearly uniform, 0.358 / 0.344 / 0.299, though dog already ranks first.
2. Same template at the trained scale 100: dog 0.982. The scale changes confidence, not the ranking.
3. Template B (a sketch of a {label}.) at scale 100 prefers cat, 0.881. A single prompt can mislead the classifier.
4. Ensemble of A and B, averaged in embedding space and renormalized: dog 0.736, cat 0.264. Averaging smooths out one template's quirks.

What the paper measured:

- The template *A photo of a {label}.* alone improves ImageNet zero-shot accuracy by 1.3% over bare class names, since web captions are rarely a single word.
- Ensembling 80 templates adds another 3.5%, almost 5% together. Averaged over 36 datasets, prompt engineering and ensembling gain almost 5 points, similar to using 4x more compute.
- Bare names suffer from **polysemy**, a word with several meanings: ImageNet has both construction cranes and the bird, and *boxer* in Oxford Pets (photos of 37 cat and dog breeds) is a dog breed, not an athlete.

The best CLIP model reaches **76.2%** zero-shot **top-1** accuracy on ImageNet (the share of images whose single highest-scoring class is correct), matching the original fully supervised ResNet-50 without using any of its 1.28 million labeled training images.

**Measured on a real model.** The same effect appears on a real model with toy data. We drew 240 single shapes (8 colors x 5 shapes, 6 images each) and classified them zero-shot into the 40 color-and-shape classes with SigLIP 2 (ViT-B/16), an open image-text model from Google in CLIP's family (lesson 6 covers its loss, lesson 10 the model). Bare class names such as *red circle* scored **96.3%** (231 of 240); each of six templates, including the Hugging Face pipeline's *this is a photo of {label}.*, scored between 99.2% and 100.0%; the ensemble of all seven prompts scored 100.0%. Clean synthetic shapes are an easy task, so the gap is small, but the direction matches the paper: a sentence-like prompt beats a bare name.

Zero-shot is not the only way to use the image encoder. A **linear probe** freezes the encoder and fits a logistic-regression classifier on its embeddings using labeled data. On the paper's 27-dataset suite, zero-shot CLIP beat a fully supervised linear probe on ResNet-50 features on 16 datasets, while CLIP's best linear probe beat the strongest ImageNet model then available (Noisy Student EfficientNet-L2: a large EfficientNet trained by self-training, where a teacher model labels about 300 million unlabeled images and a bigger, deliberately noised student learns from them) on 21 of 27.

Zero-shot is weak where web captions rarely go: on satellite images, tumor detection, synthetic object counting (CLEVRCounts: rendered 3D scenes of simple shapes, where the task is to count them) and traffic signs it trails the ResNet-50 probe by a wide margin.

The paper also tested **distribution shift**: images of ImageNet's classes collected differently from ImageNet itself. **ImageNetV2** is a fresh test set gathered by repeating ImageNet's collection process. **ImageNet-R** holds renditions such as paintings, cartoons and sculptures. **ObjectNet** photographs objects in unusual poses, backgrounds and viewpoints. **ImageNet Sketch** is black-and-white drawings. **ImageNet-A** keeps real photos that a standard ResNet-50 gets wrong, so it is adversarially filtered. The **robustness gap** is how far a model's accuracy on such sets falls below its ImageNet accuracy.

**Animation: Accuracy under distribution shift (paper Figure 13)**
1. A supervised ResNet-101 trained on ImageNet: 76.2% on ImageNet, but it falls apart on renditions (37.7%), ObjectNet (32.6%), sketches (25.2%) and adversarially filtered photos (2.7%).
2. Zero-shot CLIP with the same 76.2% on ImageNet keeps far more accuracy on every shifted set, for example 88.9% on ImageNet-R and 77.1% on ImageNet-A, closing up to 75% of the robustness gap.

> **warn:** Robustness does not survive adapting CLIP to ImageNet. Fitting a logistic-regression classifier on CLIP features with ImageNet labels raised ImageNet accuracy by 9.2% to 85.4%, yet average accuracy across the shifted datasets slightly decreased. Gains on the training distribution and robustness are different things.

**Quiz:** You build a zero-shot classifier for 3 product categories and it often confuses two of them. Which change follows CLIP's recipe and costs nothing per prediction?
A. Average the normalized embeddings of several prompt templates per class, renormalize, and cache them
B. Run the image encoder once per prompt and average the image embeddings
C. Lower the logit scale from 100 to 1 so the softmax is less confident
D. Replace the softmax with an argmax over raw cosines

*Answer:* A. Average the normalized embeddings of several prompt templates per class, renormalize, and cache them. Ensembling in embedding space gives one cached vector per class, so inference cost equals a single prompt, and the paper reports it reliably helps. The image is encoded once regardless of prompts. Changing the scale or using argmax leaves the ranking, and so the confusions, unchanged.

**Quiz:** Zero-shot CLIP and an ImageNet-trained ResNet-101 both score 76.2% on ImageNet. On ImageNet Sketch, which outcome matches the paper?
A. Both drop to about 25%, since accuracy on ImageNet predicts accuracy under shift
B. ResNet-101 does better because it saw ImageNet labels
C. CLIP keeps 60.2% while ResNet-101 falls to 25.2%
D. CLIP drops to near chance because sketches are rare on the web

*Answer:* C. CLIP keeps 60.2% while ResNet-101 falls to 25.2%. Figure 13 shows zero-shot CLIP at 60.2% on ImageNet Sketch vs 25.2% for ResNet-101 despite equal ImageNet accuracy. Models trained on one dataset's labels learn shortcuts specific to it; CLIP's zero-shot classifier never fits ImageNet's distribution.

## Lesson 6: SigLIP's sigmoid loss and how CLIP training scales

The softmax loss couples every pair in the batch: to normalize one row you need the similarity of that image with *every* caption. Big batches are trained **data-parallel**: each of many devices (GPUs, or TPUs, Google's tensor processing unit chips) holds a copy of the model and encodes its own slice of the batch. Each device must then **all-gather** the embeddings, a collective step in which every device receives a copy of every other device's embeddings, before it can normalize. The SigLIP paper notes this usually materializes a memory-heavy $B \times B$ similarity matrix, where $B$ is the batch size. The softmax is also computed twice, once per direction.

CLIP already avoided the full matrix on each GPU: the paper says the similarity calculation was **sharded**, each GPU computing only the pairwise similarities needed for its local batch. OpenCLIP's `ClipLoss` shows how. With $D$ devices and $b = B/D$ pairs per device:

1. All-gather the image and text embeddings, so every device holds all $B$ of each.
2. With `local_loss=True`, device $d$ computes only its own $b$ rows: its $b$ images against all $B$ texts, and its $b$ texts against all $B$ images. That is $b \times B$ logits per direction instead of $B \times B$.
3. The labels are offset by the device's position: local pair $i$ sits in column $i + d \cdot b$.
4. With `gather_with_grad=True` the gather passes gradients back, so device 1's loss also updates device 0's embeddings through the copies it received.

**Animation: Who computes which logits: 8 pairs on 2 devices**
1. Unsharded: one device builds all 64 logits (value 1 = computed here). At a real batch of 32k that is about a billion entries per device.
2. Sharded softmax (OpenCLIP local_loss): device 0 owns images 0 to 3 and computes their rows against all 8 gathered texts. Its targets are the diagonal cells in columns 0 to 3.
3. Device 1 computes rows 4 to 7 (value 2). Each row needs every column for its softmax denominator, so every device still needs all texts: the all-gather stays.
4. SigLIP's ring: device 0 scores its 4 images against the 4 texts it holds now, then passes the texts on. Only one 4 x 4 block is in memory, and no all-gather is needed.

```
import torch, torch.nn.functional as F, torch.distributed.nn
# on each of D devices: I, T are this device's b normalized embeddings
allI = torch.cat(torch.distributed.nn.all_gather(I))   # [B, d], keeps grad
allT = torch.cat(torch.distributed.nn.all_gather(T))
logits_i = scale * I @ allT.T          # [b, B]: my images vs all texts
logits_t = scale * T @ allI.T          # [b, B]: my texts vs all images
labels = torch.arange(b) + rank * b    # my pairs sit at these columns
loss = (F.cross_entropy(logits_i, labels) +
        F.cross_entropy(logits_t, labels)) / 2
loss.backward()   # DistributedDataParallel then averages gradients over devices
```
*Run as two processes on one computer (gloo backend): per-device losses 5.600 and 6.502 average to the full-batch loss 6.051, and averaged gradients match to within 2.4e-7. PyTorch 2.15 marks this all_gather deprecated; OpenCLIP prefers all_gather_tensor_autograd.*

**SigLIP** (Sigmoid loss for Language-Image Pre-training, Zhai et al., 2023) replaces the softmax with a **sigmoid loss** that treats every (image, text) cell as an independent yes-or-no question: is this a matching pair? Recall from the embeddings course that the sigmoid $\sigma(x) = 1/(1+e^{-x})$ turns any score into a probability between 0 and 1, and binary cross-entropy charges $-\ln \sigma$ of the score when the answer is yes. Diagonal cells have label $z_{ij} = +1$, all others $-1$.

$$
\mathcal{L} = -\frac{1}{|B|}\sum_{i=1}^{|B|}\sum_{j=1}^{|B|}\log\sigma\big(z_{ij}\,(t\,x_i\cdot y_j + b)\big),\qquad z_{ij}=\begin{cases}1 & i=j\\ -1 & i\neq j\end{cases}
$$
*For every cell, the logit is t times the cosine x_i dot y_j plus b; the loss is minus log sigma of the label z times that logit, summed over all cells and divided by the batch size. t = exp(t') is a learned temperature, b a learned bias.*

The bias $b$ matters because a batch of $B$ pairs has $B$ positives and $B^2 - B$ negatives. Without it, the paper notes, the many negatives dominate early training and cause large initial steps to correct that imbalance. SigLIP initializes $t' = \ln 10$ (so $t = 10$) and $b = -10$, which starts the model close to the prior, the base rate before seeing any data, that almost every pair is a non-match: a cosine near 0 gives logit $-10$, and $\sigma(-10) \approx 0.00005$.

Apply that to our toy batch: the logits are $10 s_{ij} - 10$, between $-9.3$ and $-6.7$. Every pair gets match probability of at most about 0.001 (from 0.0001 to 0.0012). The losses below are in nats, the unit you get when the log is natural.

**Animation: SigLIP match probabilities on the same batch**
1. At initialization (t = 10, b = -10) every cell has sigmoid probability of at most about 0.001 of being a match. Negatives are already right; only the 4 positives are wrong.
2. Illustrative later values t = 50, b = -12 (chosen by hand, not from the paper): positives rise to 0.97, 0.92, 0.99 and 0.88.
3. But two negatives are now judged matches: the dog caption for the cat photo (0.73) and the cat caption for the dog photo (0.50). Each cell is graded alone, with no row or column normalization.

**Animation: Per-pair sigmoid loss, -log sigma(z times logit)**
1. At initialization the loss sits entirely on the diagonal: about 7 nats per positive, almost 0 per negative. Total loss divided by the batch size, 4, is 6.98.
2. At t = 50, b = -12 the positives cost little (0.03 to 0.13). The two dog/cat confusions now carry most of the loss, 1.31 and 0.69. Total over 4 is 0.57, of which 0.51 comes from negatives.

Because each cell's loss needs only its own logit, the sum can be computed block by block. SigLIP's chunked implementation keeps each device's images in place and passes text embeddings around the devices in a ring: each device scores its local images against the visiting texts, adds to its loss, and passes the texts on. There is no all-gather, and only one small per-device block is in memory at any time; what shrinks is peak memory, not traffic, since every text chunk still visits every device.

Findings from the paper:

- In a batch-size sweep with Locked-image Tuning (LiT, lesson 4: a frozen pretrained image tower, only the text tower trains; **SigLiT** is LiT with the sigmoid loss), the sigmoid loss is significantly better than softmax when the batch is **smaller than 16k**; as the batch grows, the gap closes.
- They trained at batch sizes up to **one million**, but gains saturate: around **32k** is sufficient.
- A SigLiT model reached 84.5% ImageNet zero-shot on four TPUv4 chips (fourth-generation TPUs) in two days.

**Predict:** SigLIP with a batch of 32k computes about a billion independent binary losses per step. Softmax CLIP with the same batch computes 2 x 32k cross-entropy terms. Which one is harder to split into independent blocks across devices?

*Answer:* **Only softmax CLIP.** Each softmax term needs the sum of exponentials over a whole row or column, so in the straightforward implementation every device gathers all the embeddings before the term can be finished (a row can be built block by block, as in online softmax, but each block must then carry a running max and sum).

SigLIP's binary terms are independent, so devices can each compute a block, swap text chunks and add partial sums, never materializing the whole matrix. More terms, but simpler and more memory-friendly ones.

**Open reproductions and scaling.** OpenAI released CLIP weights but not WIT. **OpenCLIP** is an open-source reimplementation, and Cherti et al. (2022) used it with the public **LAION** datasets, from the nonprofit Large-scale Artificial Intelligence Open Network: image-text pairs taken from the Common Crawl web archive and kept only when an existing CLIP model scores the image and its text as similar (LAION-5B has about 5.85 billion pairs; LAION withdrew it in December 2023 after links to child sexual abuse material were found in it, and released a cleaned Re-LAION-5B in 2024) to train models on up to 2 billion pairs. They found **power-law** improvements (error falls like the scale raised to a small negative power, a straight line on log-log axes) in zero-shot classification, retrieval, linear probing and fine-tuning as model size, data and samples seen grow.

Their ViT-L/14 on LAION-2B scored 75.2% zero-shot on ImageNet vs 75.5% for OpenAI's on WIT-400M, but 71.1 vs 61.1 recall@5 (lesson 4's recall@K with K = 5, text queries) on MS-COCO image retrieval (Microsoft Common Objects in Context: everyday photos, each described by five human-written captions). OpenAI's models scaled better on classification and OpenCLIP's on retrieval; the authors attribute this to the training data, since architecture and recipe were matched and batch-size changes did not explain it.

> **tip:** When choosing a pretrained image-text model, look at results on your task type. The scaling paper shows the same architecture trained on different web data can rank differently on classification and on retrieval.

**Quiz:** Your team trains an image-text model on 8 GPUs and can only fit a batch of 4,096 pairs. Based on the SigLIP paper, which loss should you prefer and why?
A. Softmax, because sigmoid needs batches over one million to work
B. Sigmoid, because it beat softmax clearly at batch sizes below 16k
C. Softmax, because sigmoid ignores negatives
D. Either, since both losses are identical below 32k

*Answer:* B. Sigmoid, because it beat softmax clearly at batch sizes below 16k. The paper reports sigmoid significantly outperforming softmax when the batch is under 16k, with the gap closing at larger batches. Sigmoid uses all negatives, as independent binary terms, and does not need huge batches; one million was tested to show saturation.

**Quiz:** In the SigLIP toy at t = 50 and b = -12, the cat photo and the dog caption have cosine 0.26, giving a logit of +1.0. What would lowering the bias b from -12 to -14 do to that cell?
A. Nothing, because the bias cancels in the sigmoid
B. It raises its match probability, increasing the loss
C. It changes only the positive cells
D. It lowers its logit to -1.0, so the pair is now judged a non-match and its loss falls

*Answer:* D. It lowers its logit to -1.0, so the pair is now judged a non-match and its loss falls. The logit is t times cosine plus b: 50 x 0.26 - 14 = -1.0, so sigma gives 0.27 match probability and the negative's loss drops from 1.31 to about 0.31. The bias shifts every cell, which is why SigLIP learns it: it sets the threshold between match and non-match.

## Lesson 7: The data is the model: WIT, ALIGN, LAION, DataComp and MetaCLIP

Scraped image-text pairs are noisy. Some alt texts describe the picture (*a red car parked outside*), some are file names (*img_0042.jpg*), some are shop boilerplate (*click here for free shipping*), and some describe a different picture. Every bad pair is a mislabeled positive, and lesson 3 showed that a large logit scale makes a wrong pair cost more and more.

So the question of *which* pairs to train on matters as much as the loss. This lesson follows how the field answered it, from CLIP's dataset to benchmarks that hold the model fixed and change only the data.

**CLIP's WIT (2021).** Recall from lesson 1: 400 million pairs found by searching for 500,000 queries and keeping **at most 20,000 pairs per query**. That cap is a balancing step: common concepts cannot crowd out rare ones.

**ALIGN (Jia et al., Google, 2021)** went the other way: 1.8 billion pairs with only simple filters: basic image checks (size, aspect ratio, pornography) and frequency-based text rules. It dropped alt texts shared by more than 10 images (such as *1920x1080* or *alt img*), texts containing rare tokens outside the 100 million most frequent unigrams and bigrams, and texts shorter than 3 or longer than 20 unigrams. The paper's claim is that the scale of the corpus can make up for its noise.

**LAION-5B (Schuhmann et al., 2022)** filtered Common Crawl pairs with a model: it kept an English pair only if OpenAI's CLIP ViT-B/32 gave the image and text a cosine of at least **0.28** (other languages: 0.26, scored with a multilingual CLIP model). That removed about 90% of roughly 50 billion candidates, leaving 5.85 billion pairs, 2.32 billion of them English; in December 2023 LAION withdrew the set after audits found links to child sexual abuse material, released a cleaned Re-LAION-5B in August 2024, and any web-scraped set needs the same safety filtering before use.

Filtering by CLIP score means the filter is itself a CLIP model, so the new dataset keeps what that model already likes. The LAION-5B paper says so itself: cosine similarity is only a heuristic, and filtering by it might exacerbate biases already contained in CLIP.

To see the trade-off, here are 10 toy pairs: synthetic images of two shapes with mostly correct captions and four bad ones. A real SigLIP 2 model (ViT-B/16) scored each pair by cosine. The question is where to put the threshold.

**Animation: CLIP-score filtering on 10 toy pairs (SigLIP 2 cosines)**
1. Green bars are correct captions, red are bad ones (a file name, an ad, a wrong-color caption, a dog caption). Bad pairs mostly score lower, but not all of them.
2. Threshold 0.10 drops the file name (0.042), the ad (0.050) and the dog caption (-0.005), and keeps all 6 good pairs. But the color-swapped caption survives: 7 kept, 6 correct.
3. Threshold 0.21 keeps 4 pairs and throws away 3 good ones (0.204 to 0.208), yet the swapped caption, at 0.251 the highest score of all, is still kept. Stricter is not cleaner here.
4. Threshold 0.24 keeps a single pair, and it is the wrong one. A scorer that behaves like a bag of words cannot see swapped attributes, so no threshold removes that error (lesson 8 measures this).

**Predict:** DataComp gives every entrant the same pool of 12.8 billion pairs and the same training budget, measured in samples seen. Would you expect a strict filter that keeps 1.4 billion pairs, seen about nine times each, to beat training on the whole unfiltered pool once?

*Answer:* **Yes, by a lot.** At the 12.8B scale, training on the unfiltered pool gives 72.3% ImageNet zero-shot. The best baseline, the intersection of an image-based filter and a CLIP-score filter (1.4B pairs), gives **79.2%** with the same compute. The paper's summary: smaller, more stringently filtered datasets can lead to models that generalize better than larger datasets from the same pool.

**DataComp (Gadre et al., 2023)** turned data into the experiment. For each of four scales the pool is fixed (up to 12.8 billion Common Crawl pairs), the training code is fixed, and the number of samples seen is fixed; only the filtering changes. Each resulting model is scored on **38** classification and retrieval test sets. Baselines include CLIP-score thresholds, text filters that keep captions containing ImageNet class names, and an image-based filter that keeps images whose embedding clusters lie near ImageNet training images.

Its best baseline set, **DataComp-1B**, trained a ViT-L/14 to 79.2% zero-shot ImageNet accuracy, 3.7 points above OpenAI's CLIP ViT-L/14 with the same training procedure and compute.

**Animation: Same pool, same compute, different filters (DataComp xlarge)**
1. ImageNet zero-shot accuracy at the 12.8B-samples-seen scale (DataComp Table 3); pairs kept in brackets. Keeping the top 30% by CLIP ViT-L/14 score beats using every pair: 76.4% vs 72.3%.
2. The best filter, image-based plus CLIP score, keeps 1.4B pairs, about 11% of the pool, and wins by 6.9 points: how pairs are chosen beats raw quantity here.

**MetaCLIP (Xu et al., Meta, 2023)** asked how OpenAI's curation worked and rebuilt it without using any CLIP model as a filter:

1. Rebuild the **metadata**: 500,000 entries from the same four sources as WIT's queries (WordNet synsets, frequent Wikipedia words, high-PMI bigrams, popular Wikipedia titles).
2. **Substring-match** every caption in the pool against the entries, and build an inverted index from each entry to the pairs that contain it.
3. **Balance**: keep at most $t = 20{,}000$ pairs per entry by subsampling the entries above the cap; a pair that matches several entries gets several chances to be kept.

The counts are extremely skewed. In a pool of 1.6 billion pairs, only 16,000 entries matched more than 20,000 texts, 3.2% of entries, yet they held 94.5% of all matches. The entry *photo* alone matched 54 million texts, and only 20,000 are kept.

**Animation: Balancing with a cap per entry (toy counts, cap t = 3)**
1. Toy pool: matches per metadata entry before balancing. A generic word like photo dominates, as it does at real scale.
2. After capping each entry at t = 3: head entries shrink, entries at or under the cap keep all they had. Pairs fall from 19 to 10, and those entries' share rises from 4 of 19 (21%) to 4 of 10 (40%).
3. An entry with no matches stays at zero: balancing cannot invent concepts the pool lacks. MetaCLIP found 114,000 of its 500,000 entries had no matches.

With the model and training settings held fixed, MetaCLIP's 400 million pairs reached **70.8%** ImageNet zero-shot against **68.3%** for CLIP's own data on ViT-B models, and 72.4% with 1 billion pairs at the same training budget. The authors' stated conclusion: the main ingredient of CLIP's success is its data, not the architecture or the objective.

One more data question decides whether a zero-shot claim is honest: did the test images leak into the web crawl? The CLIP paper ran a near-duplicate detector against each test set. Median overlap was 2.2%, and accuracy rarely shifted by more than 0.1%; the largest overlap, 21.5% on Country211, raised accuracy by only 0.2%. Check overlap for your own benchmark (the eval-overfitting course covers contamination; near-duplicate image search covers the detectors).

> **key:** With the model, loss and compute held fixed, changing only which pairs you train on moved ImageNet zero-shot by 6.9 points in DataComp and beat OpenAI's own data in MetaCLIP. Curation (filtering, balancing, deduplication) is the largest lever most teams have.

> **warn:** A CLIP-score threshold is not a quality score you can carry between models. LAION's 0.28 was set for OpenAI's ViT-B/32; other models have different cosine ranges, as the SigLIP 2 cosines above show. Recalibrate any threshold on a hand-labeled sample for the model you actually use.

**Quiz:** A team filters its crawl by keeping pairs that its current CLIP model scores above a threshold, retrains, and repeats. Which risk do the LAION-5B authors themselves point out?
A. The dataset grows too large to train on
B. The filter keeps what the existing model already likes, so its biases and blind spots can be reinforced
C. Filtering removes all hard negatives from the batch
D. The threshold changes the temperature of the new model

*Answer:* B. The filter keeps what the existing model already likes, so its biases and blind spots can be reinforced. The paper calls cosine similarity only a heuristic and warns that filtering by it might exacerbate biases already in CLIP. Pairs the current model misjudges are dropped, so the next model never learns from them. Dataset size shrinks, not grows, and the filter does not touch the loss or temperature.

**Quiz:** MetaCLIP caps each metadata entry at t = 20,000 pairs. What does that cap mainly change about the training data?
A. It removes all captions that contain stopwords
B. It doubles the number of pairs for rare concepts
C. It removes duplicate images
D. It flattens the distribution: head entries like photo are cut down while tail entries keep all their pairs

*Answer:* D. It flattens the distribution: head entries like photo are cut down while tail entries keep all their pairs. Balancing subsamples only entries above the cap, so frequent web terms (photo matched 54 million texts) shrink to 20,000 while rare entries are untouched. It does not create pairs for rare concepts, does not deduplicate, and stopword entries are kept, just capped like any other.

## Lesson 8: Image search with CLIP, the modality gap, and where it fails

The most common production use of CLIP embeddings is **search**. Offline, encode every image in the collection once, normalize, and store the vectors in a nearest-neighbor index (FAISS, Facebook AI Similarity Search, Meta's open-source library, is a common choice; with unit vectors, maximum inner product equals maximum cosine). Large collections use an **approximate nearest neighbor** (ANN) index, which returns almost all of the true top matches while comparing the query with only a small fraction of the stored vectors. Online, encode the query with the text encoder for text-to-image search, or with the image encoder for image-to-image search, normalize it, and fetch the top k neighbors.

Since the softmax scale does not change the ranking, retrieval needs no temperature at all: just cosines.

**Animation: A CLIP image search pipeline**
1. Offline: every photo is embedded once and stored. Re-embedding is needed only if you switch models, because vectors from different models live in different spaces.
2. Online text-to-image search: one text encoding per query, then a nearest-neighbor lookup. This is zero-shot classification turned around, with the photos as the candidates.
3. Image-to-image search reuses the image encoder for the query. Scores from this path are image-image cosines, which sit on a different scale than text-image cosines.

Why different scales? **The modality gap** (Liang et al., 2022): in CLIP's shared space, image embeddings and text embeddings occupy two separate regions. On 5,000 MS-COCO pairs, the distance between the mean image embedding and the mean text embedding is 0.82, on a unit sphere. The paper traces this to two causes:

1. A *cone effect*: a deep network, even with random weights, maps all inputs into a narrow cone, and two separately initialized encoders produce two different cones, so the gap exists at initialization.
2. The contrastive loss at CLIP's low temperature ($\tau = 1/100$) has its minimum near the existing gap and pushes back against closing it; at high temperatures the gap tends to close.

Lesson 2's made-up cosines (true pairs near 0.3) were picked to look like this; a real SigLIP 2 measurement below finds 0.24.

> **warn:** Do not compare scores across modalities with one threshold. Image-image cosines and text-image cosines come from different regions of the space, so a cutoff tuned for text queries will not transfer to image queries, and a mixed index of image and text vectors will tend to rank same-modality items together.

To see what the gap does to a search, take a simplified 3-D toy: three images and their three captions on the unit sphere. The images sit in an upper band, the captions in a lower band, each caption roughly below its image. The centroid distance, the length of the difference between the mean image vector and the mean text vector, was set to 0.82 to match CLIP's value on COCO.

**Animation: Cosines among 3 images and 3 captions (3-D toy)**
1. Within each modality cosines are high (img A vs img B 0.81). Each image's own caption is only 0.65, 0.66 and 0.63: true pairs score below neighbouring same-modality items.
2. Image A as a query over a mixed index of all 5 other items: img B (0.81) outranks its own caption (0.65), and for query img C, its caption (0.63) also loses to img B (0.81).
3. Center each modality (subtract its own mean vector) and renormalize. Now img A's best match is its caption at 0.97 and img B drops to -0.12. Simplified: a 3-point toy exaggerates what centering does in 768 dimensions.

**Measured on real models.** We ran SigLIP 2 (ViT-B/16) on 200 of the two-shape scenes from lesson 4, drawn at 224 pixels. It gives a centroid distance of **1.15**. Mean cosine between two different images is 0.86, between two different captions 0.68, but between an image and its own caption only 0.24 (and 0.12 for a wrong caption). Querying a mixed index with an image, **100%** of the top-10 results were images; after centering each modality, 86%. Centering also raised caption-to-image recall@1 from 0.760 to 0.835.

A gap also shows up in our tiny model of lesson 4 before any training: the random image tower and the text side (frozen MiniLM through a random projection) already sit **1.40** apart. After 10 epochs (one seed) the gap is 0.30, smaller but still open; it moved between 0.20 and 0.66 from epoch to epoch. Our learned scale only reached 17.5 ($\tau \approx$ 0.057, far warmer than CLIP's 0.01), and Liang et al. found that fine-tuning CLIP at higher temperatures shrinks the gap.

> **tip:** For a mixed image and text index, or for comparing image-image with text-image scores, subtract each modality's mean embedding (computed on a sample of your own data) and renormalize before indexing. It is cheap and reversible, but measure recall before and after: Liang et al. show that changing the gap can help some tasks and hurt others.

**Failure modes** to test before shipping:

- **Counting and systematic tasks.** The CLIP paper reports that CLIP struggles to count objects (CLEVRCounts) and is near random on novel tasks like classifying the distance to the nearest car in a photo. It also gets only 88% on MNIST (70,000 small grayscale images of handwritten digits), below logistic regression on raw pixels, because such images are almost absent from its training data.
- **Fine-grained classes** such as car models, flower species and aircraft variants are weak zero-shot compared with task-specific models.

- **Composition and word order.** The ARO benchmark (Attribution, Relation and Order; Yuksekgonul et al., 2023) asks models to choose between captions like *the horse is eating the grass* and *the grass is eating the horse*. CLIP scored 56% on the spatial-relation subset and 62% on attribute binding (matching each adjective to its noun, as in *a red cube and a blue ball* versus *a blue cube and a red ball*), near the 50% chance level. The authors argue contrastive training on retrieval data rewards a bag-of-words shortcut: matching which words appear while ignoring their order, the same bag of words from lesson 1.

**Swap test.** We scored each of the 200 SigLIP 2 scenes against its true caption and a swapped one. With the two colors swapped (*a red circle ... and a blue square* vs *a blue circle ... and a red square*), the true caption won **56%** of the time; with left and right swapped, **56%**. Chance is 50%. SigLIP 2's text embeddings explain it: a caption and its position-swapped version have mean cosine 0.978, the same as a caption and its own paraphrase with the clauses reordered (0.978).

The ARO paper's fix, **NegCLIP**, fine-tunes CLIP with composition-aware hard negatives: for each caption it generates a swapped version and adds it to the batch as an extra negative column (no column loss for it, since no image matches it). Its Table 6 against the original CLIP: VG-Relation 59% to 81%, VG-Attribution 62% to 71%, COCO Order 46% to 86%, Flickr30k Order 59% to 91%, while ImageNet fell only from 75% to 72%. A CLIP fine-tuned on the same COCO data without hard negatives got 63%, 65%, 36% and 50%. NegCLIP also adds each image's nearest-neighbour images to the batch.

**Animation: Does the true caption beat a swapped one? (our models)**
1. Pretrained SigLIP 2 and our tiny CLIP of lesson 4 (small CNN, frozen MiniLM with a trained projection; one seed) both sit near the 50% chance line when only the binding of colors to shapes, or left and right, changes.
2. Retrained with each caption's color-swapped version as an extra negative column (NegCLIP style): color-swap accuracy rises from 55.5% to 80.1%. Left/right swaps, never used as negatives, only reached 62.6%. One seed.

**Typographic attacks.** CLIP learned to read rendered text, and text in an image can override what the image shows. In OpenAI's Multimodal Neurons article (Goh et al., 2021, in the online journal Distill), a zero-shot CLIP classifier labels a photo of an apple *Granny Smith* with probability 0.856. Stick a handwritten paper note saying *iPod* on the same apple and the prediction becomes *iPod* with probability 0.997.

For retrieval this means a query for a product can surface images that merely contain the product's name, such as signs, packaging or memes.

**Animation: A typographic attack on zero-shot CLIP**
1. A photo of an apple: zero-shot CLIP says Granny Smith with probability 0.856 and iPod with 0.004 (numbers from the Distill article's figure data).
2. The same apple with a handwritten paper label reading iPod: iPod 0.997, Granny Smith 0.001. The written word outweighs the visual evidence.

```
import torch, open_clip
from PIL import Image

model, _, preprocess = open_clip.create_model_and_transforms(
    'ViT-B-32', pretrained='laion2b_s34b_b79k')
model.eval()
tokenizer = open_clip.get_tokenizer('ViT-B-32')

with torch.no_grad():
    imgs = torch.stack([preprocess(Image.open(p)) for p in paths])
    img_emb = model.encode_image(imgs)
    img_emb /= img_emb.norm(dim=-1, keepdim=True)   # unit vectors

    q = model.encode_text(tokenizer(['a red bicycle leaning on a wall']))
    q /= q.norm(dim=-1, keepdim=True)

scores = (q @ img_emb.T).squeeze(0)      # cosine similarities
top = scores.topk(5)
print([(paths[i], round(s.item(), 3)) for s, i in zip(top.values, top.indices)])
```
*Text-to-image search with OpenCLIP (model names as in the OpenCLIP README). At scale, store img_emb in an ANN index instead of a dense matrix.*

**Quiz:** A photo search built on CLIP returns, for the query 'three dogs on a beach', many images with one or two dogs. Which explanation is best supported by the sources?
A. The index is approximate, so it drops the best matches
B. The logit scale was not applied at query time
C. CLIP embeddings encode counts poorly; the paper reports it struggles with counting objects
D. The text encoder truncates queries longer than 3 words

*Answer:* C. CLIP embeddings encode counts poorly; the paper reports it struggles with counting objects. The CLIP paper lists counting among its systematic weaknesses (CLEVRCounts). The logit scale does not affect the ranking, the text encoder accepts 77 positions (75 caption tokens), and an approximate index would not systematically return the wrong count.

**Quiz:** You index both product photos and product descriptions in one CLIP vector index and query it with a photo. What does the modality gap predict?
A. Results skew toward other photos, because image embeddings sit in a separate region from text embeddings
B. Results are evenly mixed, because the space is shared
C. Results skew toward descriptions, because text embeddings are closer to every image
D. The query fails, because image queries need the text encoder

*Answer:* A. Results skew toward other photos, because image embeddings sit in a separate region from text embeddings. Liang et al. show image and text embeddings form separate regions (mean distance 0.82 on MS-COCO for CLIP). An image query is therefore closer to images in general than to text, so same-modality items crowd the top results even when a description matches better.

## Lesson 9: Measuring image embeddings: retrieval recall, zero-shot suites, probes

Papers report numbers like *recall@5 of 62.4 on MS-COCO*. Before you trust such a number, or compare two models on your own photos, you need to know exactly how it is computed. Search evaluation (covered in depth by the search evaluation course) uses **recall@K** (the share of relevant items found in the top K) and **MRR** (the mean of 1 over the rank of the first relevant result); here we apply them to image-text retrieval, where one detail changes the numbers.

The standard protocol uses the MS-COCO **5k test split**: 5,000 images, each with five human-written captions, so 25,000 captions. Retrieval runs in both directions:

- **Text retrieval** (image to text): each image is a query, the 25,000 captions are the candidates.
- **Image retrieval** (text to image): each caption is a query, the 5,000 images are the candidates.

The names follow what is *retrieved*, which trips people up: *text retrieval* uses image queries.

In CLIP-style papers, recall@K for a query is 1 if *at least one* correct item is in the top K, else 0, averaged over queries. That is a hit rate, not the textbook recall. The CLIP_benchmark code says so in a comment and computes it that way: for an image with five captions, finding one of them in the top K already counts as full credit.

Toy example: 5 images (A to E) and 10 captions, two per image. Image C and image D are both cat photos, and some captions are vague.

**Animation: Toy retrieval: 5 images x 10 captions (cosines)**
1. Made-up cosines. Each image's own two captions are its correct answers. Read rows for image queries and columns for caption queries.
2. Image queries: the top caption of each row. Images A, C, D and E hit one of their own captions at rank 1; image B's best is A1 (0.23 vs B1 0.21). Recall@1 = 4/5 = 0.8.
3. Caption queries: the top image of each column. A2, B2 and C2 rank their own image second (D, E and D win). Recall@1 = 7/10 = 0.7.
4. At K = 2 every query hits: recall@2 is 1.0 both ways. The gap between directions comes from having two chances per image query but one target per caption query.

**Predict:** On MS-COCO 5k, zero-shot CLIP's recall@1 is 58.4 for text retrieval and 37.8 for image retrieval. Using the toy, why is image-to-text easier?

*Answer:* An image query has **five** correct captions and needs only one of them in the top K, so the best of five decides. A caption query has exactly **one** correct image among 5,000. Vague captions (*a cat*) also fit many images, which hurts the caption query but not the image query, since some other caption of that image is usually specific. The CLIP paper's Table 13 shows the same pattern at R@5 (81.5 vs 62.4) and R@10 (88.1 vs 72.2).

Two more protocols complete the standard picture:

- **Zero-shot classification suites**: the prompt-template classifier of lesson 5, run on many datasets. The CLIP paper used 27 datasets for its main comparisons, DataComp uses 38 classification and retrieval sets.
- **Linear probe**: freeze the encoder, extract features, and fit logistic regression on labeled training data. The CLIP paper's protocol: scikit-learn's L-BFGS solver, at most 1,000 iterations, and the L2 regularization strength swept from $10^{-6}$ to $10^{6}$ on a *validation* split, never on the test set.

The CLIP paper reports that zero-shot CLIP matches the average performance of a 4-shot linear probe on the same features: a few labeled examples per class are worth about as much as the class names. Choosing between a probe and fine-tuning the encoder is covered in the vision fine-tuning course (optional here).

```
# CLIP_benchmark (LAION-AI) runs all three protocols with one command each
clip_benchmark eval --dataset=mscoco_captions --task=zeroshot_retrieval \
    --model=ViT-B-32-quickgelu --pretrained=laion400m_e32 --output=coco.json
clip_benchmark eval --dataset=cifar10 --task=zeroshot_classification \
    --model=ViT-B-32-quickgelu --pretrained=laion400m_e32 --output=zs.json
clip_benchmark eval --dataset=cifar10 --task=linear_probe \
    --model=ViT-B-32-quickgelu --pretrained=laion400m_e32 --fewshot_k 5 \
    --fewshot_lr 0.1 --fewshot_epochs 20 --batch_size 512 \
    --train_split train --test_split test --output=probe.json
```
*Commands as given in the CLIP_benchmark README (running them downloads models and datasets). Retrieval output keys are image_retrieval_recall@5 and text_retrieval_recall@5.*

**Lab on a real model.** We ran SigLIP 2 (ViT-B/16) over 200 of the two-shape scenes from lesson 4, drawn at 224 pixels, one caption per image:

- Text retrieval (image query): recall@1 **0.865**, recall@5 1.00.
- Image retrieval (caption query): recall@1 **0.760**, recall@5 1.00.

With one caption per image neither direction gets extra chances, yet they still differ, because a row (one image against all captions) and a column (one caption against all images) face different competitors. On 240 single-shape images over 40 color-and-shape classes, scored on a held-out half of 120, zero-shot with an ensemble of 7 prompts scored 100%, while a logistic-regression probe trained on one labeled image per class scored 98.3% to 99.2% across five regularization strengths, and two or three per class reached 100%. The task is too easy to separate the two methods, but it shows the shape of the comparison: the class names were worth about as much as a few labeled images, in line with the paper's 4-shot finding.

**Build an in-domain test before choosing a model.** Public numbers tell you how a model ranks on COCO captions and ImageNet classes, and lesson 6 showed the same architecture can rank differently on classification and retrieval depending on its training data. Your users' photos and queries are a different distribution again.

A practical recipe (the search evaluation course, optional here, covers test collections in depth): sample real queries (text queries, or query images) from logs; for each, pool the top results of every candidate model; have people judge relevance with written guidelines; then compute recall@K and MRR per model with confidence intervals over queries. Keep the test set sealed: if you pick a model or setting by its test score, the best of many tries looks better than it really is (the eval-overfitting course goes deeper). Also check that test images are not near-duplicates of anything a model trained on.

> **warn:** Read the direction and the definition before comparing two retrieval numbers. Text retrieval and image retrieval on the same benchmark differ by 20 points for CLIP, and a paper's recall@K is usually a hit rate (any correct item in the top K), not the fraction of all correct items found.

**Quiz:** A vendor reports recall@5 = 0.92 for their model and your team measured 0.71 for another model, both on MS-COCO 5k. What should you check first?
A. Whether the vendor used float16
B. Whether both numbers are the same direction: 0.92 may be text retrieval (image queries, five correct captions) and 0.71 image retrieval
C. Whether the vendor used an ANN index
D. Nothing; recall@5 is defined the same way everywhere

*Answer:* B. Whether both numbers are the same direction: 0.92 may be text retrieval (image queries, five correct captions) and 0.71 image retrieval. On COCO the image-query direction is much easier because each image has five correct captions; CLIP itself scores 81.5 vs 62.4 at R@5. Comparing across directions can invent a 20-point gap. Precision and the index type matter far less than this.

**Quiz:** You tune the logistic-regression regularization strength of a linear probe by picking the value with the best test accuracy, and report that accuracy. What is wrong?
A. Nothing, as long as the encoder stays frozen
B. The probe should use the projected embedding, not the penultimate features
C. The test set was used for model selection, so the reported number is optimistically biased; the CLIP protocol sweeps on a validation split
D. Logistic regression cannot be regularized

*Answer:* C. The test set was used for model selection, so the reported number is optimistically biased; the CLIP protocol sweeps on a validation split. Choosing a hyperparameter by test accuracy leaks the test set into training decisions: the best of many tries on the same test set is biased upward. CLIP sweeps the L2 strength on a validation split and reports test accuracy once. (The CLIP paper does use penultimate features for its probes, so that option describes their protocol, not a bug.)

## Lesson 10: Beyond CLIP: DINOv2, SigLIP 2 and choosing an image embedding

Everything so far learned images from captions. That choice decides what the embedding notices: whatever web captions mention (object names, styles, written text) is encoded well, and whatever they rarely mention (the exact pattern of a particular building, the stitching of one specific handbag) is encoded weakly.

Tiny example. A user photographs a lamp in a shop and wants the *same* lamp in your catalog, not just any lamp. A caption-trained model was rewarded for putting every lamp near the word *lamp*; nothing in its loss asked it to tell two lamps of the same style apart. This lesson covers the alternatives and how to choose.

**Self-supervised image embeddings** are trained on images alone, with no text. **DINOv2** (Oquab et al., Meta, 2023) is a widely used example. It trains a student network to match a teacher network's output for different crops of the same image (self-distillation), so it learns what stays the same across views of one picture. Its abstract states the goal as *general-purpose visual features*, features that work across image distributions and tasks *without fine-tuning*.

The paper's recipe has the same theme as the data lesson: it builds a curated set, **LVD-142M** (142 million images), by deduplicating a large uncurated pool with a copy-detection model and then retrieving uncurated images that are close to images from curated datasets, using no captions or metadata. It trains a ViT with about 1.1 billion parameters and distills it into smaller ViT-S, ViT-B and ViT-L models.

**Instance-level recognition** asks whether two photos show the *same* object or place, not just the same category. The DINOv2 paper tests frozen features with no training at all: rank a database by cosine similarity to a query image and score the ranking with **mAP** (mean average precision: for each query, average the precision at the rank of every relevant result, then average over queries). Oxford and Paris are landmark benchmarks; their *Hard* split keeps the most difficult query-database pairs.

**Animation: Frozen features on landmark retrieval (DINOv2 paper, Table 9)**
1. Oxford-Hard, mAP of image-to-image search with cosine similarity. The large caption-trained OpenCLIP model scores 19.7; even the small DINOv2 ViT-S/14 scores 43.2.
2. Paris-Hard, same protocol: 60.2 for OpenCLIP ViT-G/14 against 68.5 to 83.5 for DINOv2. Telling one landmark from similar ones is where image-only training pays off.

The same paper reports the other side. On linear-probe classification over 12 fine-grained datasets DINOv2 is competitive with OpenCLIP on most, but behind on SUN scenes (-5.3%) and Stanford Cars (-4.7%), categories that captions name well. And DINOv2 has **no text encoder**: it cannot embed the query *a red bicycle*, so it cannot do text-to-image search or zero-shot classification at all.

The contrastive family also kept growing:

- **CoCa** (Contrastive Captioner, Yu et al., 2022) adds a captioning loss to the contrastive loss: a decoder that cross-attends to the image predicts the caption token by token. It reports 86.3% zero-shot ImageNet top-1, and 90.6% with a frozen encoder plus a learned classification head.
- **SigLIP 2** (Tschannen et al., 2025) keeps SigLIP's sigmoid loss and adds captioning-based pretraining, self-supervised losses (self-distillation and masked prediction) and online data curation. Its title promises multilingual encoders with better semantic understanding, localization and dense features.

SigLIP 2 details that matter in practice, from the paper and the Hugging Face docs: checkpoints come in four sizes, ViT-B (86M), L (303M), So400m (400M) and g (1B); training used WebLI, 10 billion images and 12 billion alt-texts in 109 languages; the text tower reads at most **64 tokens** from the multilingual Gemma tokenizer (256k vocabulary), lowercased, so the paper and docs tell you to pad to `max_length=64` and lowercase your labels.

Text length is a real limit for the whole family. Original CLIP models take at most 77 positions, start and end tokens included (lesson 1), and the Long-CLIP paper (Zhang et al., 2024) found the *effective* length is under 20 tokens: retrieval stops improving as captions grow past about 20 tokens. With original CLIP models, a long product description used as a query is mostly ignored after its first sentence; Long-CLIP stretches the positional embeddings to accept longer text.

**Animation: Choosing an image embedding for a search feature**
1. Start from the query. A text query needs a text encoder in the same space as the images, so only the CLIP family qualifies.
2. An image query asking for the same object or landmark favors self-supervised features: DINOv2 beat a far larger OpenCLIP model on Oxford-Hard, 54.0 vs 19.7 mAP.
3. Exact or near-exact copies (resized, recompressed, lightly cropped) are cheaper to find with perceptual hashes; deep crops need a copy detector or local features; the near-duplicate image search course covers those.
4. Queries in many languages need a multilingual text tower. Whatever you pick, a new model means re-embedding every stored image, since spaces from different models do not mix.

> **warn:** Two embeddings cannot share one index. A DINOv2 vector and a SigLIP 2 vector have different sizes and unrelated coordinates, and even two checkpoints of the same model family are not interchangeable. Switching models means re-embedding the whole collection and rebuilding the index (lesson 8), so run the evaluation of lesson 9 on your own data before committing.

> **key:** Caption-trained embeddings (CLIP, SigLIP 2) are the only choice when the query is text, and are strong on categories that captions name. Image-only embeddings (DINOv2) are stronger for finding the same object or place, and cannot read a text query. Many products store both.

**Quiz:** A furniture marketplace wants a 'find this exact chair' button: the user uploads a photo and expects the identical product, not similar chairs. Which embedding does the evidence in this lesson favor?
A. A self-supervised model such as DINOv2, because instance-level retrieval is where it beat OpenCLIP by a wide margin
B. A CLIP text-image model, because it was trained on more data
C. A perceptual hash, because the user's photo is a copy of the catalog photo
D. Any of them, since all image embeddings rank the same way

*Answer:* A. A self-supervised model such as DINOv2, because instance-level retrieval is where it beat OpenCLIP by a wide margin. The user's photo is a new photo of the same item, not a copy of the catalog image, so a hash will not match it. DINOv2's instance retrieval results (Oxford-Hard 54.0 vs 19.7 mAP for OpenCLIP ViT-G/14) show image-only training is stronger at telling one object from similar ones. Different embeddings rank differently, which is why you evaluate.

**Quiz:** Your SigLIP 2 search works well for short queries, but product managers paste 120-word descriptions as queries and results look generic. What is the most likely cause?
A. SigLIP 2 cannot embed text at all
B. The image index is approximate
C. Long queries change the modality gap
D. The text tower reads at most 64 tokens, so most of the description is cut off before encoding

*Answer:* D. The text tower reads at most 64 tokens, so most of the description is cut off before encoding. SigLIP 2 was trained with a 64-token text length, and the docs say to pad to max_length 64. A 120-word description is well over 64 tokens, so the rest is truncated. CLIP has a similar 77-token limit and, per Long-CLIP, an effective length under 20 tokens. Shorten queries or extract the key phrase.

## Sources

- [Radford et al. 2021, Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020)
- [Zhai et al. 2023, Sigmoid Loss for Language Image Pre-Training (SigLIP)](https://arxiv.org/abs/2303.15343)
- [Cherti et al. 2022, Reproducible scaling laws for contrastive language-image learning](https://arxiv.org/abs/2212.07143)
- [Liang et al. 2022, Mind the Gap: the modality gap in multi-modal contrastive learning](https://arxiv.org/abs/2203.02053)
- [Yuksekgonul et al. 2023, When and why vision-language models behave like bags-of-words (ARO)](https://arxiv.org/abs/2210.01936)
- [Goh et al. 2021, Multimodal Neurons in Artificial Neural Networks (Distill, typographic attacks)](https://distill.pub/2021/multimodal-neurons/)
- [OpenAI CLIP prompt engineering and ensembling notebook](https://github.com/openai/CLIP/blob/main/notebooks/Prompt_Engineering_for_ImageNet.ipynb)
- [OpenCLIP repository (mlfoundations/open_clip)](https://github.com/mlfoundations/open_clip)
- [Hugging Face Transformers CLIP documentation](https://huggingface.co/docs/transformers/model_doc/clip)
- [Zhai et al. 2022, LiT: Zero-Shot Transfer with Locked-image text Tuning](https://arxiv.org/abs/2111.07991)
- [Jia et al. 2021, Scaling Up Visual and Vision-Language Representation Learning With Noisy Text Supervision (ALIGN)](https://arxiv.org/abs/2102.05918)
- [Schuhmann et al. 2022, LAION-5B: An open large-scale dataset for training next generation image-text models](https://arxiv.org/abs/2210.08402)
- [Gadre et al. 2023, DataComp: In search of the next generation of multimodal datasets](https://arxiv.org/abs/2304.14108)
- [Xu et al. 2023, Demystifying CLIP Data (MetaCLIP)](https://arxiv.org/abs/2309.16671)
- [Oquab et al. 2023, DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193)
- [Yu et al. 2022, CoCa: Contrastive Captioners are Image-Text Foundation Models](https://arxiv.org/abs/2205.01917)
- [Tschannen et al. 2025, SigLIP 2: Multilingual Vision-Language Encoders](https://arxiv.org/abs/2502.14786)
- [Zhang et al. 2024, Long-CLIP: Unlocking the Long-Text Capability of CLIP](https://arxiv.org/abs/2403.15378)
- [CLIP_benchmark (LAION-AI): zero-shot, retrieval and linear-probe evaluation](https://github.com/LAION-AI/CLIP_benchmark)
- [OpenCLIP loss.py: ClipLoss, gather_features and local_loss](https://github.com/mlfoundations/open_clip/blob/main/src/open_clip/loss.py)
- [Hugging Face Transformers SigLIP 2 documentation](https://huggingface.co/docs/transformers/model_doc/siglip2)
