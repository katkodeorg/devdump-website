# Metric learning and re-identification

Learn embeddings where distance means identity: contrastive, triplet, proxy and margin losses, a strong re-ID baseline, the Market-1501 protocol, tracking association and open-set thresholds.

Applied AI · Advanced · 11 lessons · about 150 minutes · https://devdump.katkode.com/courses/metric-learning-reid

Why it matters: Re-ID learns embeddings for detected objects.

Prerequisites: [Embeddings and representation learning: from IDs to vectors](https://devdump.katkode.com/courses/study-embeddings-and-representation-learning.md), [Object detection and counting](https://devdump.katkode.com/courses/object-detection-counting.md)

## What you will learn

- Explain why re-ID is open-set retrieval and why a closed-set classifier cannot answer it directly
- Compute triplet losses, classify negatives as easy, semi-hard or hard, and apply batch-hard mining on a P x K batch
- Compute ArcFace logits and explain what the scale s and the angular margin m do
- Compare contrastive, triplet, proxy, pair-weighting and margin-softmax losses, and explain why equal tuning shrinks their gaps
- Compute rank-1, AP, mINP and k-reciprocal re-ranking under the Market-1501 cross-camera protocol
- Build a strong re-ID baseline (BNNeck, label smoothing, last stride 1) and evaluate it from scratch on synthetic data
- Combine appearance and motion costs to associate detections with tracks
- Set a verification threshold for a target false accept rate and predict how it degrades with gallery size and new cameras

## Lesson 1: Why re-ID needs an embedding space, not a classifier

A detector (previous course) gives you boxes around people in each camera frame. **Person re-identification** (re-ID) asks the next question: is the person in this crop from camera 1 the same person as that crop from camera 4?

The catch is that the people you must match at test time were never seen in training. In the Market-1501 benchmark (a re-ID dataset filmed by 6 cameras in front of a supermarket at Tsinghua University, named for its 1,501 people), the identities are split into disjoint training and test halves: 751 people for training and 750 for test. A classifier with one output per training identity has no output for a new person, so it cannot answer the question directly.

Metric learning trains a network $f$ that maps an image to a vector (an **embedding**) so that distance encodes identity: crops of the same person land close together, crops of different people land far apart. Re-ID then becomes search.

- The **query** (also called probe) is the crop you want to match.
- The **gallery** is the set of crops to search, usually from other cameras.
- A **positive pair** shows the same identity; a **negative pair** shows two different identities.

For each query you rank the gallery by distance and hope the true matches come first. Comparing the query with every gallery embedding is exact search; for galleries of millions of crops an approximate nearest-neighbour (ANN) index answers the same question much faster, which the separate study-vector-search-and-ann-hnsw course covers.

**Animation: From detector crops to a ranked gallery**
1. Each detected person crop goes through the same network f and comes out as one fixed-length vector.
2. Training: a metric loss looks at pairs or triplets of embeddings with identity labels and moves them closer or further apart.
3. Test: there is no classifier head. The query embedding is compared with every gallery embedding, so a person never seen in training still works.

The first loss built for this was the **contrastive loss** of Hadsell, Chopra and LeCun (CVPR 2006, the IEEE Conference on Computer Vision and Pattern Recognition). Feed two inputs through the same network (a *siamese* setup), let $D$ be the Euclidean distance between their outputs, and let $Y = 0$ for a similar pair and $Y = 1$ for a dissimilar pair. The **margin** $m$ is a distance you choose: dissimilar pairs closer than $m$ are pushed apart, and pairs beyond it are left alone.

$$
L = (1 - Y)\,\tfrac{1}{2} D^2 \; + \; Y\,\tfrac{1}{2} \big(\max(0,\, m - D)\big)^2
$$
*Contrastive loss (Hadsell, Chopra, LeCun 2006). In words: a similar pair costs half its squared distance D, so it is pulled toward 0. A dissimilar pair costs half the square of max(0, m minus D), so it is pushed only while it sits inside the margin m.*

**Animation: Contrastive loss as a function of distance D**
1. Similar pairs pay a cost that grows with distance, so the gradient always pulls them together.
2. Dissimilar pairs pay only when closer than m = 1. Beyond the margin the loss is exactly zero, so far-apart negatives stop contributing.
3. A larger margin m = 1.6 keeps pushing negatives until they are further apart, at the cost of more active pairs to satisfy.

**Predict:** Suppose you train with similar pairs only and drop the dissimilar term. What does the network learn?

*Answer:* **It learns to output a constant.** If every input maps to the same point, every distance is 0 and the loss is 0. Hadsell and colleagues note that minimizing over similar pairs alone usually leads to this collapsed solution, which is why the loss needs an explicit term for dissimilar pairs.

> **warn:** A subtle limit of contrastive loss: it pulls every same-identity pair toward distance 0, so it tries to squash all images of one person onto a single point. The authors of FaceNet (Google's 2015 face recognition system, next lesson) argued that a triplet loss is better suited, because it only asks same-identity images to be closer than other identities, letting one person's images spread out along a region.

> **key:** Re-ID is open-set retrieval: open-set means the people at test time are not among the training classes. You do not predict a label; you learn distances that rank true matches first for people the model has never seen.

> **warn:** Re-identifying people across cameras is a way of tracking individuals, and embeddings used to single out a person can count as biometric data under laws such as the EU's General Data Protection Regulation (GDPR). This course works with toy points and rendered synthetic figures, never real people; lesson 11 covers the legal and consent questions a real deployment must answer first.

**Quiz:** A model trained on the Market-1501 training identities reaches high accuracy on held-out images of those same people. Why does that not tell you it will work for re-ID on Market-1501's test split?
A. Because the test images are smaller than training images
B. Because accuracy is not defined for embeddings
C. Because the test identities are different people, so what matters is whether distances generalize to unseen identities
D. Because re-ID only uses the gallery, never the query

*Answer:* C. Because the test identities are different people, so what matters is whether distances generalize to unseen identities. Re-ID test identities are disjoint from training identities. Closed-set accuracy on known people says little about whether the embedding separates new people. You need a retrieval evaluation on unseen identities.

**Quiz:** With contrastive loss and margin m = 1, a dissimilar pair sits at distance D = 0.4. What is its loss?
A. 0.08
B. 0.18
C. 0.30
D. 0.60

*Answer:* B. 0.18. The dissimilar term is 0.5 x max(0, 1 - 0.4)^2 = 0.5 x 0.36 = 0.18. If the pair were at D = 1.2 the loss would be 0.

## Lesson 2: Triplet loss: the margin and easy, semi-hard, hard negatives

FaceNet (Schroff, Kalenichenko, Philbin 2015) trained face embeddings with a **triplet**: an *anchor* image $a$, a *positive* $p$ of the same identity, and a *negative* $n$ of a different identity. The goal is that the anchor is closer to every positive than to any negative, by at least a margin $m$ (the paper calls it $\alpha$).

$$
L(a, p, n) = \big[\, d(a,p) - d(a,n) + m \,\big]_+ \qquad [z]_+ = \max(0, z)
$$
*Triplet loss. In words: anchor-positive distance minus anchor-negative distance plus the margin, and the bracket with a plus sign means take the max with 0. The loss is zero once the negative is at least m further from the anchor than the positive.*

FaceNet's details: the embedding is L2-normalized, meaning divided by its L2 norm (its Euclidean length, the square root of the sum of its squared entries) so that it has length 1, $d$ is the **squared** Euclidean distance, the margin is $\alpha = 0.2$, and the embedding has 128 dimensions (the paper reports it can be quantized to 128 bytes per face, one byte per dimension). It reached 99.63% on LFW (Labeled Faces in the Wild), a benchmark of face photos collected from the web where the task is verification: deciding whether two photos show the same person.

We use the toy below with plain (non-squared) Euclidean distance, as Hermans and colleagues do (the re-ID paper of the next lesson) and as the pytorch-metric-learning library does by default; the ideas are the same.

**Toy batch.** Three identities A, B, C with two images each. Each embedding is a unit-length 2D vector at the given angle, so $(x, y) = (\cos\theta, \sin\theta)$. A and B look alike (they sit near each other), C is far away. All distances in this course are computed from the exact angles and rounded to 3 decimals; gaps and losses are then computed from those rounded distances. The distance between two unit vectors whose angles differ by $\Delta$ is $2\sin(\Delta/2)$. To see why, draw both radii of length 1 and cut the angle between them in half: each half is a right triangle whose side opposite the half angle is $\sin(\Delta/2)$, and the straight line between the two points is two of those sides. For A1 at 0 degrees and A2 at 30 degrees the half angle is 15 degrees, whose sine is 0.259, so they sit $2 \times 0.259 = 0.518$ apart.

**Animation: Six unit-length 2D embeddings (3 identities x 2 images)**
1. Six crops embedded on the unit circle. Labels: A1 and A2 are person A, and so on.
2. Anchor A1 at 0 degrees, positive A2 at 30 degrees. Their distance is d(A1, A2) = 0.518.
3. Person B sits just below A on the circle (a look-alike), while C is on the far side. Which negatives will produce a loss?

With anchor A1, positive A2 ($d_{ap} = 0.518$) and margin $m = 0.2$, every negative falls into one of three bands:

- **Easy**: $d_{an} > d_{ap} + m = 0.718$. Loss 0, nothing to learn.
- **Semi-hard**: $d_{ap} < d_{an} < d_{ap} + m$. Further than the positive but inside the margin. Small positive loss.
- **Hard**: $d_{an} < d_{ap}$. The negative is closer than the positive. Large loss.

**Predict:** Before looking: of the four negatives B1, B2, C1, C2, how many give a non-zero loss for the triplet (A1, A2, n)?

*Answer:* **Two.** B1 at distance 0.347 is hard (closer than the positive), B2 at 0.618 is semi-hard (inside the 0.718 threshold), and both C images are easy. Half of the possible triplets already carry zero loss, even in this tiny batch.

**Animation: Triplet (A1, A2, n) for each negative n, margin 0.2**
1. Distance from anchor A1 to each negative. The positive sits at 0.518 and the margin line at 0.518 + 0.2 = 0.718.
2. Loss = 0.2 + 0.518 - d(A1, n). B1 costs 0.371, B2 costs 0.100, the C images cost 0.

**Animation: Triplet loss as the negative moves**
1. Left of d(a,p) is the hard band, between the two lines the semi-hard band, right of d(a,p) + m the easy band where the loss is flat zero.
2. Raise the margin to 0.5: the semi-hard band widens and more negatives become active. A margin that is too large makes the constraint hard to satisfy.
3. A tighter positive (d(a,p) = 0.3) shifts both lines left: B2 becomes easy and B1 only semi-hard (the dots keep their original losses). Pulling positives together helps as much as pushing negatives away.

Which negatives should you train on? Most random triplets are easy and give zero gradient, so FaceNet stresses that you must *select* triplets that violate the constraint. But the hardest ones are dangerous: FaceNet reports that selecting the hardest negatives can lead to bad local minima early in training and even a collapsed model ($f(x) = 0$, every input mapped to the same point, as in lesson 1). Their fix is **semi-hard** negatives, chosen online from within each mini-batch (around 1,800 images, with about 40 faces per identity). *Online* means the triplets are picked during training from the embeddings the current model computes for the mini-batch, not from a separate search over the whole dataset.

> **warn:** Hard is not the same as useful. The very hardest negatives in a large dataset are often mislabeled or badly imaged examples (FaceNet names both). Training only on them teaches the network to fit noise.

> **key:** A triplet only produces gradient when the negative is inside d(a,p) + m. Mining decides which of those active triplets you spend compute on.

**Quiz:** Anchor-positive distance is 0.40 and margin is 0.2. A negative sits at 0.50. Which band is it in and what is the loss?
A. Semi-hard, loss 0.10
B. Easy, loss 0
C. Hard, loss 0.30
D. Semi-hard, loss 0.30

*Answer:* A. Semi-hard, loss 0.10. 0.40 < 0.50 < 0.60, so the negative is further than the positive but inside the margin: semi-hard. Loss = 0.40 - 0.50 + 0.2 = 0.10.

**Quiz:** Your triplet loss drops to near zero within the first epoch, but retrieval quality barely improves. What is the most likely cause?
A. The margin is too large
B. The learning rate is too small
C. Triplets are sampled at random, so almost all are easy and give no gradient
D. The embedding is L2-normalized

*Answer:* C. Triplets are sampled at random, so almost all are easy and give no gradient. Random triplets are mostly easy: the negative is already beyond d(a,p) + m, so the loss is zero regardless of how good the embedding is. A low loss here says nothing. Mine harder triplets.

## Lesson 3: Batch hard: mining the hardest pairs inside a P x K batch

Offline mining (embed a large chunk of the dataset with the current model, then search it for hard triplets) is slow: Hermans, Beyer and Leibe report training time growing from 7 h to 20 h in their experiments. Their 2017 paper *In Defense of the Triplet Loss for Person Re-Identification* moves mining inside the batch.

Build each batch from **P identities with K images each** (batch size PK). Then, for every image used as anchor, take its **hardest positive** (the furthest same-identity image in the batch) and its **hardest negative** (the closest other-identity image).

$$
\mathcal{L}_{BH} = \sum_{i=1}^{P}\sum_{a=1}^{K} \Big[\, m + \max_{p} D(x^i_a, x^i_p) - \min_{j \ne i,\, n} D(x^i_a, x^j_n) \,\Big]_+
$$
*Batch hard triplet loss (Hermans et al. 2017). In words: for each of the PK anchors, take the largest distance to an image of the same identity, subtract the smallest distance to an image of another identity, add m and clip at 0. D is the plain Euclidean distance.*

Clipping at 0 (keep a positive value, replace a negative one with 0) is called a *hinge*, after the shape of its graph: flat at zero once the anchor clears the margin, then rising in a straight line. Our toy batch has P = 3 identities and K = 2 images, so each anchor has exactly one positive. Below is the full matrix of pairwise distances, the only thing batch hard needs.

**Animation: Pairwise distances in the P = 3, K = 2 batch**
1. Each cell is the Euclidean distance between two embeddings (diagonal masked). Small values cluster in the A and B corner, where the look-alikes sit; A or B against C gives the largest values.
2. Anchor A1: the only positive is A2 at 0.518 (hardest positive by default).
3. Hardest negative for A1: the minimum over B1, B2, C1, C2 is B1 at 0.347. Loss = 0.2 + 0.518 - 0.347 = 0.371.
4. Anchor A2: positive A1 at 0.518, hardest negative B1 at 0.845. Already 0.327 beyond the positive, more than the 0.2 margin, so loss 0.
5. Anchor B1: positive B2 at 0.278, hardest negative A1 at 0.347. Gap is only 0.069, so loss = 0.2 - 0.069 = 0.131.
6. The other three anchors (B2, C1, C2) clear the margin. Only A1 and B1, the look-alike pair, drive learning in this batch.

**Animation: Per-anchor losses: batch hard vs soft margin**
1. For each anchor, hardest positive distance minus hardest negative distance, read off the matrix. Positive means the negative is closer than the positive.
2. Hinge with m = 0.2: max(0, 0.2 + gap). Two non-zero terms; batch mean = (0.371 + 0.131) / 6 = 0.084.
3. Soft margin replaces the hinge with softplus ln(1 + e^gap), a smooth hinge with no fixed margin. No term is ever exactly zero, so satisfied anchors keep pulling a little; mean 0.543.

The alternative, **batch all**, uses every valid triplet in the batch: $PK(PK - K)(K - 1)$ of them. To count them: each of the $PK$ anchors pairs with its $K - 1$ positives, and each such pair with any of the $PK - K$ images of other identities. Here that is $3 \cdot 2 \cdot 4 \cdot 1 = 24$ triplets, of which only 3 are active (A1-A2-B1 at 0.371, A1-A2-B2 at 0.100, B1-B2-A1 at 0.131). Averaged over all 24 the loss is 0.025; averaged over the 3 non-zero ones it is 0.201.

**Predict:** Hermans and colleagues found batch hard consistently beat batch all. Using the numbers above, why might averaging over all triplets hurt?

*Answer:* **The few useful terms get washed out.** With 21 of 24 triplets at zero, the mean loss (0.025) and its gradient are about 8 times smaller than the signal from the active triplets (0.201). The paper suggests exactly this and shows that averaging only the non-zero terms of batch all performs much better than the plain average.

Two further findings from the same paper:

- **Soft margin.** Replacing the hinge $\max(0, m + x)$, where $x$ is the gap $d(a,p) - d(a,n)$, with the softplus $\ln(1 + e^{x})$ gave the best scores in their comparison, and they used it for all later experiments. Softplus is a smooth hinge: for a very negative gap $e^{x}$ is near 0, so the loss is near $\ln 1 = 0$, and for a large gap $\ln(1 + e^{x})$ is close to $x$ itself.
- **Non-squared distance.** They noticed squared Euclidean distance made training more prone to collapsing, and that plain Euclidean distance keeps the margin interpretable as an actual distance.

Their pretrained **TriNet** (ResNet-50, a widely used 50-layer residual convolutional network, with a 128-d embedding head, P = 18, K = 4, batch 72) reached 84.92% rank-1 and 69.14% mAP on Market-1501 single-query (with test-time augmentation). **Rank-1** is the fraction of queries whose closest gallery image is a true match; **mAP** (mean average precision) also rewards ranking every true match near the top. Lesson 6 works both out step by step. *Single-query* means each query is one image rather than several images of the person pooled together, and *test-time augmentation* means averaging the embeddings of several crops and flips of each test image.

**Choosing P and K.** At a fixed batch size $PK$, more identities $P$ give each anchor more candidate negatives, and more images $K$ give it more candidate positives, so batch hard can find harder ones of each kind. Luo and colleagues (Bag of Tricks, lesson 7) tried P x K from 8 x 3 to 32 x 4 on Market-1501 and found no clear winner, only a slight trend in favour of larger batches. Real datasets also have identities with fewer than $K$ images. pytorch-metric-learning's [`MPerClassSampler`](https://kevinmusgrave.github.io/pytorch-metric-learning/samplers/) builds batches of `batch_size // m` classes with `m` images each, and repeats an example within a batch only when its class has fewer than `m` images; with unequal class sizes, small classes are revisited more often so that every class appears equally often. Its [miners](https://kevinmusgrave.github.io/pytorch-metric-learning/miners/) mostly default to Euclidean distance on normalized embeddings, BatchHardMiner included (MultiSimilarityMiner uses cosine similarity). Lesson 9 measures the P x K trade-off on synthetic data.

```
from pytorch_metric_learning import losses, miners, samplers

# P x K batches: m images per class, batch_size / m classes
sampler = samplers.MPerClassSampler(train_labels, m=4, batch_size=72)
loader = torch.utils.data.DataLoader(train_set, batch_sampler=sampler)  # yields whole batches

miner = miners.BatchHardMiner()              # hardest pos + neg per anchor
loss_func = losses.TripletMarginLoss(margin=0.2)  # FaceNet's margin, the default since v3

for images, labels in loader:
    emb = model(images)                       # (72, 128)
    hard_triplets = miner(emb, labels)        # index tuples (a, p, n)
    loss = loss_func(emb, labels, hard_triplets)
    optimizer.zero_grad(); loss.backward(); optimizer.step()
```
*Batch hard with pytorch-metric-learning, following its current documentation: MPerClassSampler yields whole batches, so it is passed as batch_sampler. Miners are the parts that pick which pairs or triplets to use; BatchHardMiner defaults to L2 (Euclidean) distance on normalized embeddings.*

> **warn:** Batch hard needs K of at least 2, or there is no positive to take a max over. And because it always picks the extreme pair, label noise and outlier crops dominate the loss: Hermans and colleagues show such outliers in Market-1501 and MARS (a video-based re-ID dataset) in their supplementary material.

> **key:** Sample P identities x K images so every batch contains positives and look-alike negatives, then mine within the batch. Mining becomes a max and a min over a distance matrix you already have.

**Quiz:** In a P = 16, K = 4 batch with batch hard mining, how many triplet terms contribute to the loss?
A. 64
B. 16
C. 4
D. 64 x 60 x 3

*Answer:* A. 64. Batch hard produces one triplet per anchor, and every image in the batch is an anchor: P x K = 64 terms. The last option is the batch all count PK(PK - K)(K - 1).

**Quiz:** You switch from batch hard to batch all without changing anything else and validation mAP drops. Which change would most directly test the 'washed out' explanation?
A. Increase the margin to 1.0
B. Average the loss only over triplets with non-zero loss
C. Square the distances
D. Use K = 1

*Answer:* B. Average the loss only over triplets with non-zero loss. If zero-loss triplets dilute the gradient, averaging only the active terms removes the dilution. Hermans and colleagues ran this test and the non-zero average performed much better than the plain average.

## Lesson 4: ArcFace: putting an angular margin inside a classifier

A second family of methods trains a plain classifier over the *training* identities and then throws the classifier away, keeping the features for retrieval. No triplet mining is needed. The problem is that ordinary softmax only asks the correct class to win; it does not ask features of one identity to be tightly grouped, which is what retrieval on new identities needs.

ArcFace (Deng, Guo, Xue, Zafeiriou, CVPR 2019; the name refers to its additive angular margin, an arc on the sphere) fixes this in three steps:

1. Drop the bias and L2-normalize both the feature $x$ and every class weight $W_j$, so the logit (the raw class score that softmax turns into a probability) is $\cos\theta_j$, where $\theta_j$ is the angle between $x$ and class $j$'s weight vector (its center direction).
2. Multiply all logits by a **scale** $s$, so features live on a hypersphere of radius $s$.
3. Add an **angular margin** $m$ to the angle of the true class only: the target logit becomes $s\cos(\theta_y + m)$.

$$
L = -\log \frac{e^{\,s\cos(\theta_{y} + m)}}{e^{\,s\cos(\theta_{y} + m)} + \sum_{j \ne y} e^{\,s\cos\theta_j}}
$$
*ArcFace loss. In words: cross-entropy, minus the log of the true class's softmax probability, where the true class's logit is s times cos(theta_y plus m) and every other class keeps s times cos(theta_j). The paper uses s = 64, m = 0.5 radians (about 28.6 degrees), 512-d features.*

**Toy.** Reuse sample A1 (angle 0 degrees). Give the three training classes center directions $W_A$ at 15, $W_B$ at -28 and $W_C$ at 130 degrees. Then $\theta_A = 15$, $\theta_B = 28$, $\theta_C = 130$ degrees, and $\cos\theta$ = 0.966, 0.883 and -0.643. Use $s = 30$ and $m = 0.5$ rad (multiply radians by 180 over pi to get degrees, so 0.5 rad is about 28.65 degrees). Softmax turns logits into probabilities: raise e to the power of each logit and divide by the sum of those terms, so the results are positive and add up to 1. Only the gaps between logits matter, since, writing $z_A, z_B, z_C$ for the three logits and dividing top and bottom by A's term, we get $p(A) = 1 / (1 + e^{z_B - z_A} + e^{z_C - z_A})$. With $s = 30$ the logits are 30 times the cosines, 28.98, 26.49 and -19.28, so $p(A) = 1 / (1 + e^{-2.49} + e^{-48.26}) = 0.923$. The loss is the cross-entropy: minus the natural log of the probability softmax gives the true class.

**Predict:** With s = 30 and no margin, A1 is classified as A with probability 0.923 (logits 28.98, 26.49, -19.28). Now add m = 0.5 rad to A's angle only. Roughly what happens to p(A)?

*Answer:* **It collapses to 0.008 and the loss jumps from 0.080 to 4.789.** The target angle becomes 15 + 28.65 = 43.65 degrees, so the target logit drops to 30 cos(43.65 degrees) = 21.71, below B's 26.49. Plain softmax was satisfied because A1 is merely closer to A than to B. ArcFace demands that it be closer by a whole margin of about 28.6 degrees, so it keeps pulling A1 toward $W_A$ and away from $W_B$.

**Animation: Class probabilities for sample A1**
1. Normalized softmax with s = 1: logits are just the cosines, all inside [-1, 1], so the right class barely wins (0.472 vs 0.434).
2. Scale s = 30, no margin: same angles, but logits 28.98, 26.49, -19.28 make A confident (0.923). The loss is only 0.080, so training would stop pushing.
3. ArcFace, s = 30, m = 0.5: target logit 30 cos(43.65 deg) = 21.71. Now B wins (0.992) and the loss is 4.789, a strong push to tighten the angle to A.

**Animation: Target logit with and without the angular margin**
1. The margin shifts the target curve left by m: for the same angle, the true class gets a lower logit. A1's target logit falls from 28.98 to 21.71, under B's 26.49.
2. With m = 0 the two curves coincide and ArcFace is a normalized softmax.
3. The paper's setting s = 64: the gap between curves grows with s, so the same angular shortfall costs more. The dots stay at their s = 30 values.

Why an *additive angle*? The paper compares three margins on the normalized hypersphere: SphereFace multiplies the angle ($\cos(m\theta)$), CosFace subtracts from the cosine ($\cos\theta - m$), and ArcFace adds to the angle ($\cos(\theta + m)$). Because on a unit sphere the angle between two points, in radians, equals the length of the shortest path between them along the surface (the geodesic distance), ArcFace's margin is a constant gap in angle between classes, and the paper notes it trained without the extra tricks SphereFace needed to converge.

> **tip:** In pytorch-metric-learning, `losses.ArcFaceLoss(num_classes, embedding_size, margin=0.5, scale=64)` takes the margin in radians (from version 3; older releases took degrees, default 28.6), with the paper's values as defaults. The class weight matrix is a learnable parameter of the loss, so include `loss_func.parameters()` in an optimizer. For angles past $\pi - m$ it switches the target logit to $s(\cos\theta - m \sin m)$ so that it keeps decreasing; lesson 8 shows what happens without that guard.

> **warn:** The class weights only cover training identities. At test time you discard them and compare normalized features with cosine similarity, exactly as with a triplet-trained model. A large classification accuracy on training classes is not the goal.

**Quiz:** Why does ArcFace need the scale s at all?
A. To make the margin m measured in degrees
B. With unit vectors the logits are cosines in [-1, 1], so softmax can never become confident; s widens the logit range
C. To keep the class weights from growing
D. To normalize the features to unit length

*Answer:* B. With unit vectors the logits are cosines in [-1, 1], so softmax can never become confident; s widens the logit range. Cosines are bounded by 1. With s = 1 and 3 classes, even the best case (cosine 1 to the true class, -1 to the others) gives p = 0.787. Scaling by s lets the probabilities approach 1 so the cross-entropy can be driven down.

**Quiz:** A sample sits 20 degrees from its own class center and 35 degrees from the nearest other center. With m = 0.5 rad (28.6 degrees), is the ArcFace target logit above or below that other class's logit?
A. Above, because 20 < 35
B. Equal, because the margin cancels
C. Above, because the margin only applies to other classes
D. Below, because 20 + 28.6 = 48.6 degrees is larger than 35 degrees

*Answer:* D. Below, because 20 + 28.6 = 48.6 degrees is larger than 35 degrees. ArcFace compares cos(theta_y + m) against cos(theta_j). The effective target angle is 48.6 degrees, which exceeds 35 degrees, so the other class has the larger logit and the loss keeps pulling the sample toward its own center.

## Lesson 5: Proxy and pair-weighting losses, and how much the loss really matters

Lesson 3's batch hard spent all of its effort on two anchors of the toy batch, A1 and B1, and ignored everything else. Two further families of losses decide differently where to push.

- **Proxy losses** compare each embedding with one learned vector per training class, called a **proxy** (a stand-in for the whole class), instead of with other embeddings. ArcFace's class weights from the last lesson are proxies in this sense.
- **Pair-weighting losses** keep every pair in the batch but give each pair its own weight, so informative pairs count more and easy pairs count less, without a hard yes or no.

This lesson works one loss from each family on the same six points, then asks the question a reader of the literature needs answered: how much does the choice of loss actually matter?

**Proxy-Anchor** (Kim, Kim, Cho, Kwak, CVPR 2020) turns the proxy around and uses it as the anchor. For each proxy $p$, the batch splits into $X_p^+$ (embeddings of $p$'s class) and $X_p^-$ (all the others). Similarity $s(x, p)$ is the cosine similarity. The loss pulls $X_p^+$ toward $p$ and pushes $X_p^-$ away, and because each sum sits inside a logarithm, the hardest members dominate: **log-sum-exp** (LSE), $\log \sum_i e^{z_i}$, is a smooth version of $\max_i z_i$, close to the largest term when one term is much bigger than the rest. The paper uses scale $\alpha = 32$ and margin $\delta = 0.1$ for all experiments. $P^+$ is the set of proxies whose class appears in the batch, $P$ the set of all proxies.

$$
\ell(X) = \frac{1}{|P^+|}\sum_{p \in P^+} \log\Big(1 + \sum_{x \in X_p^+} e^{-\alpha\,(s(x,p) - \delta)}\Big) + \frac{1}{|P|}\sum_{p \in P} \log\Big(1 + \sum_{x \in X_p^-} e^{\alpha\,(s(x,p) + \delta)}\Big)
$$
*Proxy-Anchor loss. In words: for every proxy, a soft maximum over how far its own class's embeddings fall below similarity delta, plus a soft maximum over how far other classes' embeddings rise above minus delta.*

**Toy.** Reuse the six unit-circle embeddings of lesson 2 and take lesson 4's class centres as the three proxies: $W_A$ at 15, $W_B$ at -28 and $W_C$ at 130 degrees. The cosine similarity of two unit vectors is the cosine of the angle between them, so A1 (0 degrees) has $s = \cos 15° = 0.966$ to its own proxy and $\cos 28° = 0.883$ to $W_B$. All numbers below were computed by a script with $\alpha = 32$, $\delta = 0.1$.

**Animation: Cosine similarity of each embedding to each proxy**
1. Rows are the six embeddings, columns the three proxies. Every embedding already sits within 20 degrees of its own proxy (cosine 0.94 or more).
2. Positive terms: own-proxy similarities 0.966, 0.990 and 0.940 are far above delta = 0.1, so e^(-32 (s - 0.1)) is below 1e-11 and the pull part of the loss is about 0.
3. Negative terms: A1 to W_B (0.883) and B1 to W_A (0.819) are the look-alike pairs. e^(32 (0.883 + 0.1)) is about 4.6e13, so A1 alone dominates W_B's sum.
4. A2 to W_C (-0.174) is a mild negative: its term e^(32 (-0.174 + 0.1)) = 0.095 is small but not zero, so W_C still pushes A2 a little.

**Predict:** Batch hard (lesson 3) gave non-zero loss only to anchors A1 and B1. Which embeddings will receive most of Proxy-Anchor's gradient on this batch?

*Answer:* **The same two, plus a little for A2.** The gradient of the loss with respect to $s(x, p)$ for a negative is $\frac{1}{|P|}\,\alpha\, h / (1 + \sum h)$, where $h = e^{\alpha(s + \delta)}$. A1 gets 10.67 (from $W_B$), B1 gets 10.64 (from $W_A$), A2 gets 0.92 (from $W_C$), B2 gets 0.02 and the C images 0. Each LSE acts like a max, so it rediscovers the look-alike pair, but it is soft: A2's mild negative still counts, which batch hard ignored. The loss is 20.32, all of it from the negative part.

**Animation: Who drives learning: Proxy-Anchor vs batch hard**
1. Proxy-Anchor: total gradient magnitude on each embedding's similarities. A1 (10.67) and B1 (10.64) dominate; A2 gets 0.92 from the mild W_C negative.
2. Batch hard with m = 0.2 (lesson 3), per-anchor loss x 10 to share the axis: 3.71 for A1 and 1.31 for B1, exactly zero elsewhere. Same culprits, but a hard cut.

Proxies also change the cost. A batch of $B$ embeddings has about $B^2$ pairs and $B^3$ triplets, but only $B \times C$ embedding-proxy similarities for $C$ classes, and each proxy summarises its whole class, so a single batch sees every class. The price is that embeddings no longer interact with each other directly; Proxy-Anchor's softmax-like sums bring part of that back, because every embedding's weight depends on the others in the same sum.

**Multi-Similarity loss** (Wang et al., CVPR 2019) is a pair-weighting loss. It argues that a pair's importance depends on three similarities: the pair's own cosine similarity $S_{ij}$ (*self*), how it compares with the anchor's positive pairs (*positive-relative*), and how it compares with the anchor's other negative pairs (*negative-relative*). It works in two steps:

1. **Mine** with the positive-relative similarity: keep a negative pair if $S_{ij} > \min_{\text{pos}} S_{ik} - \epsilon$, keep a positive pair if $S_{ij} < \max_{\text{neg}} S_{ik} + \epsilon$, with $\epsilon = 0.1$.
2. **Weight** the kept pairs with the loss below, whose gradient gives each negative the weight $e^{\beta(S_{ij} - \lambda)} / (1 + \sum_{k} e^{\beta(S_{ik} - \lambda)})$: high for a negative that is very similar to the anchor and high relative to the other negatives.

$$
\mathcal{L}_{MS} = \frac{1}{m}\sum_{i=1}^{m}\Big\{\frac{1}{\alpha}\log\Big[1 + \sum_{k \in \mathcal{P}_i} e^{-\alpha(S_{ik} - \lambda)}\Big] + \frac{1}{\beta}\log\Big[1 + \sum_{k \in \mathcal{N}_i} e^{\beta(S_{ik} - \lambda)}\Big]\Big\}
$$
*Multi-Similarity loss over a batch of m anchors, with P_i and N_i the mined positive and negative pairs of anchor i. The paper uses alpha = 2, beta = 50, lambda = 1; pytorch-metric-learning's default offset is 0.5 (its argument base).*

**Toy, anchor A1.** Cosine similarities: A2 0.866, B1 0.940, B2 0.809, C1 -0.866, C2 -0.342. Mining keeps negatives above $0.866 - 0.1 = 0.766$, so B1 and B2, and drops both C images; the positive A2 is kept because it is below $0.940 + 0.1$. With the paper's $\beta = 50$, $\lambda = 1$, B1 gets weight 0.047 and B2 gets 0.00007, about 690 times less, although B2 also passed the mining test. The positive A2 gets weight 0.567. Batch hard would have used only B1; Multi-Similarity uses both but lets B1 dominate.

**Supervised contrastive loss** (SupCon, [Khosla et al. 2020](https://arxiv.org/abs/2004.11362)) is a third option: an InfoNCE-style softmax (taught in study-embeddings-and-representation-learning) where every same-label image in the batch counts as a positive, with temperature 0.1 in the paper.

**The reality check.** Musgrave, Belongie and Lim (*A Metric Learning Reality Check*, 2020) re-ran 13 losses on CUB200 (birds), Cars196 and Stanford Online Products under one protocol. They found three flaws in the published comparisons:

- **Unfair comparisons**: papers changed the backbone (GoogleNet, BN-Inception, ResNet-50), the embedding size, augmentation and optimizer along with the loss.
- **Training with test-set feedback**: most papers had no validation set and reported the best test accuracy seen during training, tuning hyperparameters on the test set.
- **Weak baselines**: many cited contrastive and triplet numbers came from an implementation that used a tiny fraction of each batch and a triplet margin of 1, where about 0.1 works better.

Their protocol fixes the trunk (BN-Inception, 128-d output), tunes each loss with 50 rounds of Bayesian optimisation (a search that picks each next hyperparameter setting from a model of the results so far) on 4-fold cross-validation over the first half of the classes (class-disjoint folds), and averages 10 runs on the second half.

**Animation: Reality check on CUB200 (concatenated 512-d, mean of 10 runs)**
1. Precision@1 (the nearest neighbour has the query's class). Every loss shown lands between 64.2% and 68.1% (63.2% to 68.1% across all 13); the 2006 contrastive loss is among the best.
2. MAP@R, the metric they recommend: 23.7% to 26.7% for these losses (23.1% to 26.7% across all 13). Gaps of 1 to 3 points, not the doubling many papers claimed over the classic losses.

The bars use the paper's *concatenated* setting: the four models trained on the four folds each give a 128-d embedding, joined into one 512-d vector. Why a new metric? Recall@1 (also called precision@1) only looks at the first result, so a space where each query finds one close match but the rest of its class is scattered scores the same as a tightly clustered one. **R-Precision**: for a query with $R$ same-class references, look at its $R$ nearest neighbours and score the fraction $r/R$ that are correct. **MAP@R** also rewards their order: average precision computed over those first $R$ neighbours, with misses contributing 0. With $R = 10$ and only the 1st and 10th neighbours correct, R-Precision is 0.20 and MAP@R is $\tfrac{1}{10}(\tfrac{1}{1} + \tfrac{2}{10}) = 0.12$; with the 1st and 2nd correct, both are 0.20.

$$
\text{MAP@R} = \frac{1}{R}\sum_{i=1}^{R} P(i), \qquad P(i) = \begin{cases} \text{precision at } i & \text{if the } i\text{-th neighbour is correct} \\ 0 & \text{otherwise} \end{cases}
$$
*MAP@R for one query (Musgrave et al., section 3.2); the reported number is the mean over queries. Unlike re-ID mAP it never looks past the first R results.*

```
from pytorch_metric_learning import losses, miners

# Pair weighting: mine with epsilon, then weight (paper settings)
ms_loss = losses.MultiSimilarityLoss(alpha=2, beta=50, base=1)  # default base is 0.5
ms_miner = miners.MultiSimilarityMiner(epsilon=0.1)
loss = ms_loss(emb, labels, ms_miner(emb, labels))

# Proxy: the proxies are parameters of the loss, so optimise them too
pa_loss = losses.ProxyAnchorLoss(num_classes=751, embedding_size=128,
                                 margin=0.1, alpha=32)   # these are the defaults
opt = torch.optim.Adam(list(model.parameters()) + list(pa_loss.parameters()), lr=1e-4)
loss = pa_loss(emb, labels)
```
*Not run in this course: pytorch-metric-learning is not part of the labs. Signatures and defaults are from the library's current (version 3) loss pages; emb is a batch of embeddings and labels their identities.*

> **warn:** Choosing a loss, a margin or a checkpoint by its score on the test identities is the same test-set feedback the reality check criticised. Hold out some *training* identities as a class-disjoint validation set, tune there, and touch the test split once.

> **key:** Contrastive, triplet, proxy, pair-weighting and margin-softmax losses all reward the same geometry. Under equal backbone, embedding size and tuning they end up within a few points of each other, so the training recipe and the evaluation protocol often matter more than the loss.

**Quiz:** A new paper reports +10 points of Recall@1 over the triplet loss on CUB200. Which detail would most make you doubt that the loss is the cause?
A. The paper also reports Recall@2 and Recall@4
B. The new method used ResNet-50 while the triplet number was copied from a paper that used GoogleNet, and checkpoints were picked by test accuracy
C. The embeddings are L2-normalized before the loss
D. The batch is built from P classes with K images each

*Answer:* B. The new method used ResNet-50 while the triplet number was copied from a paper that used GoogleNet, and checkpoints were picked by test accuracy. A different backbone and test-set checkpoint selection can each produce gains of this size without any change of loss. The reality check found exactly these flaws, and with equal trunks and cross-validated hyperparameters the gaps shrank to a few points.

**Quiz:** A query has R = 4 same-class references. Its nearest neighbours, in order, are correct, wrong, correct, wrong. What are R-Precision and MAP@R?
A. 0.50 and 0.417
B. 0.50 and 0.50
C. 0.25 and 0.417
D. 1.00 and 0.833

*Answer:* A. 0.50 and 0.417. Two of the first four are correct, so R-Precision is 2/4 = 0.50. MAP@R = (1/4)(1/1 + 2/3) = 0.417: precision is recorded only at the correct positions 1 and 3, and the sum is divided by R, not by the number of hits.

## Lesson 6: Measuring re-ID: rank-1, mAP, the Market-1501 protocol, re-ranking

Re-ID is scored per query, on its ranked gallery list.

- **CMC rank-k** (cumulative matching characteristic): the fraction of queries with at least one true match in the top k. Rank-1 is the headline number.
- **Average precision (AP)**: walk down the list; at every true match record the precision so far (matches seen / position); average those over all true matches. **mAP** is the mean AP over queries.

$$
\mathrm{AP} = \frac{1}{R} \sum_{k=1}^{N} P(k)\,\mathrm{rel}(k)
$$
*R is the number of true matches in the gallery, P(k) the precision of the top k, rel(k) is 1 if position k is a true match.*

Zheng and colleagues introduced **Market-1501** (ICCV 2015, the International Conference on Computer Vision) partly to argue for mAP: 1,501 identities, 6 cameras, 32,668 boxes from a DPM (Deformable Part Model) pedestrian detector, a pre-deep-learning detector (so misalignment and missing body parts are common), and 3,368 hand-drawn query boxes. Each query has on average 14.8 cross-camera ground truths, and CMC ignores all but the first. Search is **cross-camera**: gallery images of the query's identity from the *same* camera are marked **junk** and have zero influence on the score, as do bad detections (labelled -1), while distractor boxes (labelled 0000) stay in as wrong answers.

**Toy query.** Query A1 from camera 1, with our earlier embeddings. The gallery holds A1' (same person, same camera, angle 6 degrees), A2 (camera 2), A3 (camera 3, angle 70 degrees), B1, B2, C1, C2.

**Predict:** If you forget the junk rule and leave A1' in the gallery, what happens to rank-1 and AP for this query?

*Answer:* **Both look better than they should.** A1' is a near-duplicate frame at distance 0.105, so it ranks first: rank-1 is a hit and AP = (1/1 + 2/3 + 3/5) / 3 = 0.756. With the junk removed, rank-1 is a miss and AP is 0.500. Same-camera matches are easy because background and lighting match, which is exactly what the cross-camera protocol excludes.

**Animation: Ranked gallery for query A1 (camera 1)**
1. Gallery sorted by distance to the query. True matches are A1' (same camera), A2 and A3.
2. Without the junk rule: hits at positions 1, 3, 5 give precisions 1, 2/3, 3/5, so AP = 0.756 and rank-1 is a hit.
3. Market-1501 protocol: A1' shares the query's camera, so it is junk and removed. Look-alike B1 is now first: rank-1 is a miss.
4. Hits at new ranks 2 and 4 (positions 3 and 5 here): precisions 1/2 and 2/4, so AP = 0.500. CMC is a hit from rank 2 on.

**Quiz:** System X ranks a query's 10 true matches at positions 1, 40, 41, ..., 48. System Y ranks them at positions 2 to 11. Which statement is right?
A. X has the better rank-1 and the better AP
B. Both have the same AP because both find all 10 matches
C. Y has the better rank-1, X the better AP
D. X has the better rank-1, but Y has a much better AP

*Answer:* D. X has the better rank-1, but Y has a much better AP. X's first match is at position 1, so rank-1 is a hit for X and a miss for Y. But X buries 9 matches around position 40, so its precision at those hits is low. AP is about 0.22 for X and 0.80 for Y. AP rewards finding all instances early, which is why Market-1501 reports mAP. mINP (mean inverse negative penalty) looks at the end of the list instead: the number of true matches divided by the rank of the last one, 10/48 = 0.21 for X and 10/11 = 0.91 for Y.

**Re-ranking with k-reciprocal neighbors** (Zhong, Zheng, Cao, Li, CVPR 2017) improves the list after the fact, with no extra training. Let $N(p, k)$ be the top-k neighbors of query $p$. A gallery image $g$ is a **k-reciprocal** neighbor if each is in the other's top-k:

$$
R(p, k) = \{\, g \mid g \in N(p, k) \;\wedge\; p \in N(g, k) \,\}
$$
*A look-alike may be in the query's top-k without the query being in its top-k: its own true matches crowd the query out. The full method compares whole neighborhoods with a Jaccard distance: 1 minus the size of two sets' overlap divided by the size of their union.*

**Animation: 1-reciprocal check for query A1 (simplified)**
1. Four images from the toy (junk A1' excluded). With k = 1 the query's nearest neighbor is the look-alike B1.
2. B1's own nearest neighbor is B2 at 0.278, not the query. So B1 is not a 1-reciprocal neighbor of A1: the match only runs one way.
3. A2 ranks second for the query, but A2's nearest neighbor is A1 itself. Mutual closeness is evidence of a true match that a single distance hides.
4. Simplified: the real method uses k around 20, expands the sets and compares whole neighborhoods with a Jaccard distance rather than single nearest neighbors.

The method expands each reciprocal set, encodes it as a weighted vector, computes a Jaccard distance $d_J$ between query and gallery neighborhoods, and blends it with the original distance: $d^* = (1 - \lambda)\, d_J + \lambda\, d$, where $\lambda$ sets how much of the original distance is kept. On Market-1501 the paper uses $k_1 = 20$ (the k of the reciprocal sets), $k_2 = 6$ (each image's neighborhood vector is averaged with those of its 6 nearest neighbors, a local query expansion that smooths the sets) and $\lambda = 0.3$. The cost is that you need gallery-to-gallery neighbor lists, which grows with gallery size.

**Re-ranking the toy with $k = 2$.** Run the authors' reference code on the 8 toy images (query plus the 7 gallery crops, including the same-camera A1', which stays in the neighbour lists and is only dropped when scoring). It squares the distances and divides each row by its largest value, so the query's distances to A2 and B1 become 0.072 and 0.032. With $k_1 = 2$, each image's top 2 (plus itself) gives:

- query: neighbours A1', B1, both reciprocal, so $R^*(q) = \{q, A1', B1\}$;
- A1': neighbours q and A2 (24 degrees away, closer than B1 at 26), both reciprocal, so $R^*(A1') = \{q, A1', A2\}$;
- A2: $R^*(A2) = \{A1', A2\}$; B1: $R^*(B1) = \{q, B1, B2\}$.

Each set becomes a vector of weights $e^{-d}$, normalized to sum to 1. With $k_2 = 2$, local query expansion averages each image's vector with its nearest neighbour's, so the query's vector also picks up A1''s neighbour A2.

**Animation: Re-ranking the toy query (k1 = 2, k2 = 2, lambda = 0.3)**
1. The original distances from the reference code (squared, divided by the row maximum). Junk A1' aside, look-alike B1 is first and true match A2 second.
2. Jaccard distance: 1 minus the sum of element-wise minima over the sum of maxima of the two weight vectors. A2's vector overlaps the query's on q, A1' and A2 (minima sum 0.668): d_J = 0.498. B1's overlaps on q and B1 (0.328): d_J = 0.804.
3. Blend d* = 0.7 d_J + 0.3 d: A2 gets 0.370 and B1 0.573. After dropping junk A1', A2 is now rank 1: re-ranking turned the miss into a hit.

**Predict:** Run the same code with k2 = 1 (no local query expansion), keeping k1 = 2 and lambda = 0.3. Does A2 still overtake B1?

*Answer:* **No.** Without expansion the query's set is $\{q, A1', B1\}$ and A2's is $\{A1', A2\}$, so their overlap is only A1'; B1's set overlaps the query on $q$ and B1. The final distances are 0.369 for B1 and 0.580 for A2, so B1 stays first. Here the true match is reached only through a neighbour of a neighbour, which is what $k_2$ adds. On real galleries $k_1 = 20$ gives far richer sets than this 8-image toy.

Rank-1, mAP and re-ranking are now defined, which is what you need to judge a full re-ID recipe. The next lesson builds the strong baseline that Bag of Tricks measured with exactly this protocol, and lesson 11 returns to what happens when the cameras change.

> **key:** Report mAP alongside rank-1, follow the cross-camera protocol, and compare methods only with the same tricks and the same re-ranking setting, because training tricks alone can move rank-1 by about 7 points (next lesson).

**Quiz:** Your team wants to add k-reciprocal re-ranking to a live system that searches a gallery growing by millions of crops per day. What is the main concern?
A. It needs labeled data to retrain the model
B. It needs neighbor lists for gallery images too, so its cost grows with the gallery and must be recomputed as it changes
C. It only improves rank-1, never mAP
D. It only works with ArcFace features

*Answer:* B. It needs neighbor lists for gallery images too, so its cost grows with the gallery and must be recomputed as it changes. Re-ranking is unsupervised and needs no retraining, but it computes reciprocal neighbors from the gallery's own top-k lists. That is affordable on a fixed benchmark gallery and costly on a large, changing one.

## Lesson 7: Building a strong re-ID model: backbone, BNNeck and training tricks

Luo and colleagues (*Bag of Tricks and A Strong Baseline for Deep Person Re-identification*, 2019) took a plain ResNet-50 with one global feature (one vector for the whole crop, no separate body-part features), added six cheap changes one at a time, and moved Market-1501 rank-1 from 87.7% to 94.5% and mAP from 74.0% to 85.9%. Most published methods of the time were built on weaker baselines, so this lesson defines every change so you can rebuild the recipe.

The **standard baseline** they start from: an ImageNet-pretrained ResNet-50 whose last fully connected layer outputs one score per training identity; batches of P = 16 identities x K = 4 images; crops resized to 256 x 128 pixels, padded by 10 pixels and randomly cropped back, flipped with probability 0.5; batch-hard triplet loss with margin 0.3 on the feature $f$; Adam with learning rate 0.00035, divided by 10 at epochs 40 and 70, 120 epochs in total.

The second loss is the **ID loss**: plain cross-entropy over the $N$ training identities, computed from the logits of an ordinary linear classifier (weights and a bias, no normalization, no margin, unlike ArcFace in lesson 4). With $p_i$ the predicted probability of identity $i$ and $q_i$ the target, which is 1 for the true identity $y$ and 0 elsewhere:

$$
L_{ID} = \sum_{i=1}^{N} -q_i \log p_i, \qquad q_i^{LS} = \begin{cases} 1 - \frac{N-1}{N}\,\varepsilon & i = y \\ \varepsilon / N & i \ne y \end{cases}
$$
*ID loss, and the label-smoothed target used in place of q_i. In words: take a small share epsilon of the probability mass off the true identity and spread it evenly over all N identities.*

The six tricks, in the order they were added:

1. **Warmup**: start with a small learning rate and raise it linearly, here from $3.5 \times 10^{-5}$ to $3.5 \times 10^{-4}$ over the first 10 epochs, then decay to $3.5 \times 10^{-5}$ at epoch 40 and $3.5 \times 10^{-6}$ at epoch 70. A large rate on a freshly attached head can wreck the pretrained features early on.
2. **Random erasing**: with probability 0.5, pick a rectangle covering 2% to 40% of the crop with aspect ratio between 0.3 and 3.33 and fill it with the image's mean value, imitating occlusion.
3. **Label smoothing** with $\varepsilon = 0.1$. Market-1501 has $N = 751$ training identities, so the true identity's target becomes $1 - \tfrac{750}{751} \times 0.1 = 0.90013$ and each other identity gets $0.1 / 751 = 0.00013$. Re-ID tests on unseen people, so a classifier that is less certain about the training people overfits them less.

**Animation: The warmup learning-rate schedule (Bag of Tricks)**
1. Epochs 1 to 10: linear warmup from 3.5e-5 up to 3.5e-4.
2. Epochs 11 to 40 at the full rate 3.5e-4, the rate the standard baseline used from the first step.
3. Two step decays of 10x: 3.5e-5 for epochs 41 to 70 and 3.5e-6 for 71 to 120.

4. **Last stride 1**: ResNet-50 halves the spatial size five times (total stride 32), so a 256 x 128 crop leaves an 8 x 4 feature map. Setting the stride of the last downsampling step to 1 (total stride 16) keeps a 16 x 8 map, four times as many positions to pool over, with no new parameters and little extra compute.
5. **BNNeck** (below).
6. **Center loss**: learn a centre $c_y$ for each identity and add $L_C = \tfrac{1}{2}\sum_j \lVert f_{t_j} - c_{y_j} \rVert_2^2$ with weight $\beta = 0.0005$, so $L = L_{ID} + L_{Triplet} + \beta L_C$. The motivation: triplet loss only sees differences, so $d_p = 0.3, d_n = 0.5$ and $d_p = 1.3, d_n = 1.5$ both cost 0.1 with margin 0.3, and nothing pins down absolute distances. Center loss pulls each feature toward its identity's centre.

**BNNeck.** ID loss and triplet loss disagree about geometry: a softmax classifier separates classes with hyperplanes (through the origin once its bias is removed), so it shapes *angles* (cosine distance), while the triplet loss shapes *Euclidean* distances. Applied to the same vector $f$, one loss can go down while the other oscillates. BNNeck adds one batch normalization (BatchNorm) layer, which shifts and scales each feature dimension to mean 0 and variance 1 with the statistics of the current batch (then applies a learned scale and shift). The feature before it, $f_t$, gets the triplet loss (and center loss); the feature after it, $f_i$, feeds the classifier, whose bias is removed so its hyperplanes pass through the origin. At test time $f_i$ is used with cosine distance.

**Animation: The modified baseline with BNNeck**
1. Shared trunk: a pretrained ResNet-50 with last stride 1, then global average pooling gives one 2048-d vector f_t per crop.
2. f_t gets the losses that care about Euclidean distance: batch-hard triplet (margin 0.3) and center loss.
3. A BatchNorm layer turns f_t into f_i, which feeds a bias-free classifier trained with label-smoothed ID loss. Each loss now works on its own version of the vector.
4. At test time the classifier is dropped; f_i is compared with cosine distance (94.1% rank-1, 85.7% mAP without center loss).

The paper's ablation of BNNeck (Market-1501, no center loss) shows why the test feature and distance matter: the baseline without BNNeck reaches 92.0% rank-1 and 81.7% mAP with Euclidean distance; with BNNeck, $f_t$ gives 94.2 / 85.5 (Euclidean) and 94.2 / 85.7 (cosine), and $f_i$ gives 93.8 / 83.7 (Euclidean) and 94.1 / 85.7 (cosine). The post-BN feature is shaped by a classifier, so it wants cosine distance.

**Animation: Bag of Tricks on Market-1501, one trick at a time**
1. Rank-1 climbs from 87.7% to 94.5% with training tricks alone; BNNeck (a BatchNorm layer between the triplet feature and the classifier, cosine distance at test) is the second-largest jump, after random erasing (+2.6); in mAP the two are about equal (+4.0 and +4.1).
2. mAP moves more: 74.0% to 85.9%, then k-reciprocal re-ranking lifts it to 94.2% while rank-1 gains under 1 point. Re-ranking mostly recovers the matches lower in the list.

**Predict:** The same paper trained each version on Market-1501 and tested it on DukeMTMC-reID, a different campus with different cameras. One trick that helped in-domain made the cross-domain rank-1 *drop*. Which one, and why might it?

*Answer:* **Random erasing.** Cross-domain rank-1 went from 26.3% (with warmup) to 21.5% after adding it, and the full model trained *without* it reached 41.4% rank-1 and 25.7% mAP instead of 27.5% and 15.0%. The authors infer that erasing regions of training images lets the model learn more about the training domain, which then transfers worse. Warmup, label smoothing and BNNeck helped in both settings.

**Architectures that change what the embedding sees.**

- **PCB** (Part-based Convolutional Baseline; Sun, Zheng, Yang, Tian, Wang) keeps the spatial map instead of pooling it to one vector: with 384 x 128 inputs and the last downsampling removed, the map is 24 x 8, cut into 6 horizontal stripes. Each stripe is pooled, reduced to 256-d and gets its own ID classifier, and the 6 part vectors are concatenated at test time. **Refined part pooling** (RPP) then trains a small part classifier that softly reassigns each column vector to the stripe it resembles most, since a fixed cut leaves outliers in every stripe; it moved Market-1501 from 92.3% to 93.8% rank-1 and 77.4% to 81.6% mAP.

- **OSNet** (Zhou et al., ICCV 2019) is a small network built for re-ID: each block runs several convolution streams with different receptive fields and fuses them with a learned, input-dependent channel gate, so one feature mixes small details (a logo) and whole-body cues. With depthwise separable convolutions (a per-channel spatial filter followed by a 1 x 1 convolution that mixes channels) it has 2.2 million parameters, an order of magnitude fewer than ResNet-50-based models, and reported 94.8% rank-1 and 84.9% mAP on Market-1501.
- **TransReID** (He et al., 2021) uses a vision transformer (a transformer that reads the image as a sequence of patch tokens), adding a jigsaw patch module (shuffled groups of patch tokens for local features) and side information embeddings: learnable vectors for the camera and viewpoint, added to the input tokens to reduce camera bias. It was evaluated on person and vehicle datasets.

**Animation: PCB: six horizontal stripes instead of one pooled vector**
1. With the last downsampling removed, a 384 x 128 crop gives a 24 x 8 map T (stride 16).
2. T is cut into 6 equal horizontal stripes of 4 rows each, roughly head, shoulders, torso, hips, legs, feet, and each stripe is average-pooled separately.
3. Each part vector is reduced to 256-d and trained with its own ID classifier, so every stripe must identify the person alone.
4. At test time the 6 part vectors are concatenated into one 1536-d descriptor. Simplified: RPP later softens the fixed stripe boundaries.

**Build it yourself.** You do not need to write this recipe: the [FastReID](https://github.com/JDAI-CV/fast-reid) toolbox ships it as `configs/Market1501/bagtricks_R50.yml`, and [torchreid](https://github.com/KaiyangZhou/deep-person-reid) (deep-person-reid) offers ResNet and OSNet models with softmax and triplet engines and an identity sampler (`train_sampler='RandomIdentitySampler'`, `num_instances=4`). Both evaluate with the Market-1501 protocol of lesson 6, and torchreid's `engine.run(..., rerank=True)` adds k-reciprocal re-ranking.

```
# FastReID configs/Base-bagtricks.yml (excerpt)
MODEL:
  BACKBONE: { DEPTH: 50x, LAST_STRIDE: 1, PRETRAIN: True }
  HEADS:
    WITH_BNNECK: True
    NECK_FEAT: before          # triplet loss sees the pre-BN feature f_t
  LOSSES:
    NAME: ("CrossEntropyLoss", "TripletLoss",)
    CE:  { EPSILON: 0.1 }      # label smoothing
    TRI: { MARGIN: 0.3, HARD_MINING: True }
INPUT:
  SIZE_TRAIN: [ 256, 128 ]
  REA: { ENABLED: True, PROB: 0.5 }   # random erasing
DATALOADER: { SAMPLER_TRAIN: NaiveIdentitySampler, NUM_INSTANCE: 4 }
SOLVER:
  OPT: Adam
  BASE_LR: 0.00035
  IMS_PER_BATCH: 64            # P = 16 identities x K = 4
  STEPS: [ 40, 90 ]
  WARMUP_ITERS: 2000

# python3 tools/train_net.py --config-file ./configs/Market1501/bagtricks_R50.yml MODEL.DEVICE "cuda:0"
```
*Not run in this course (it needs a GPU and the Market-1501 images). In FastReID's head the evaluation path returns the post-BN feature, and NECK_FEAT picks which feature the triplet loss sees during training. Its decay steps (40, 90) and iteration-based warmup differ slightly from the paper.*

> **warn:** A recipe tuned on one benchmark is tuned to its cameras. Before shipping to a new site, re-check each trick on validation data from that site: random erasing, which gave +2.6 rank-1 in-domain, cost 4.8 points cross-domain in the paper.

> **key:** A strong re-ID baseline is ordinary: a pretrained backbone with last stride 1, P x K batches, label-smoothed ID loss on a BatchNorm-ed feature, batch-hard triplet on the feature before it, and cosine distance at test. Compare any new idea against this, not against a weak baseline.

**Quiz:** You deploy the Bag of Tricks model to a new shopping centre with different cameras, and have no labels there yet. Which training choice is the first suspect to revisit?
A. Last stride 1
B. BNNeck
C. Warmup
D. Random erasing

*Answer:* D. Random erasing. In the paper's Market-1501 to DukeMTMC-reID experiment, random erasing was the trick that lowered cross-domain rank-1 (26.3% to 21.5%), and removing it from the full model gave 41.4% instead of 27.5%. Warmup, label smoothing and BNNeck helped across domains.

**Quiz:** PCB feeds 384 x 128 crops to a ResNet-50 whose last downsampling is removed (total stride 16). What is the size of the feature map, and how many rows does each of the 6 stripes get?
A. 12 x 4, 2 rows each
B. 24 x 8, 4 rows each
C. 48 x 16, 8 rows each
D. 24 x 8, 6 rows each

*Answer:* B. 24 x 8, 4 rows each. 384 / 16 = 24 and 128 / 16 = 8, so T is 24 x 8, the size the PCB paper uses. Six equal horizontal stripes take 24 / 6 = 4 rows each.

## Lesson 8: Lab: a synthetic re-ID set, a from-scratch evaluator and six losses

Time to train real embeddings and score them the Market-1501 way. Real re-ID datasets are photos of people who never agreed to be in a model's test set, so this lab renders its own identities instead: small 48 x 24 pixel figures built from coloured shapes, with no faces and no people.

Each **identity** is a fixed set of attributes: a top colour and a bottom colour drawn from 10 base hues plus a little jitter (so many identities are near look-alikes), a pattern on the top (none, horizontal stripes, vertical stripes or dots), an accessory (none, a hat, a side bag seen only from the front or side, a backpack seen only from behind), a body width and a top-to-bottom split. Each **image** of an identity adds the nuisances re-ID must ignore: viewpoint (front, back, side), a small shift and scale, lighting, a random occluder on 30% of images, and the style of the camera that took it.

**Animation: How one synthetic crop is made**
1. An identity is a fixed recipe. Ten base hues for 2 colours each means many identities share a colour scheme and differ only in pattern, accessory or shape.
2. Every image draws a fresh viewpoint, pose shift, lighting and maybe an occluder. A back view hides the top's pattern and shows a backpack, so views of one identity really differ.
3. Site A cameras (0 to 3) add mild colour casts, gamma, blur and noise. Training and in-domain test use only these.
4. Site B cameras (4 to 6) have stronger casts, more blur and noise, and one low-resolution camera. They are never seen in training: the cross-domain test of lesson 11.

**Splits.** 400 training identities (4,884 images, about 3 site A cameras each), and 250 disjoint test identities rendered twice: under site A cameras (2,295 images) and under site B cameras (1,905 images). As in Market-1501, each test set is split into one **query** per (identity, camera) pair, 765 queries for site A, and a **gallery** of everything else, 1,530 images. When scoring a query, gallery images of the same identity *from the same camera* are junk and removed; every other image of its identity is a true match.

```
def evaluate(dist, q_ids, q_cams, g_ids, g_cams, junk_same_camera=True):
    r1, aps, inps = [], [], []
    for i in range(len(q_ids)):
        order = np.argsort(dist[i], kind='stable')
        same_id = g_ids[order] == q_ids[i]
        same_cam = g_cams[order] == q_cams[i]
        keep = ~(same_id & same_cam) if junk_same_camera else np.ones_like(same_id)
        rel = same_id[keep]               # relevance along the cleaned ranking
        if rel.sum() == 0:
            continue                      # no cross-camera match: skip the query
        hits = np.where(rel)[0]           # 0-based ranks of the true matches
        r1.append(hits[0] == 0)
        aps.append((np.arange(1, len(hits) + 1) / (hits + 1)).mean())
        inps.append(len(hits) / (hits[-1] + 1))   # |G| / rank of hardest match
    return np.mean(r1), np.mean(aps), np.mean(inps)
```
*The evaluator used for every number in this lab (rank-5 bookkeeping trimmed). AP is precision at each hit averaged over all true matches; the last line is mINP, defined in lesson 6. On the toy query of lesson 6 it returns rank-1 0 and AP 0.500, matching the hand calculation.*

**Model and budget.** A small CNN (five 3 x 3 convolution blocks with BatchNorm and ReLU, three max-pools, global average pooling, a linear layer to a 64-d embedding; about 0.2 million parameters). Every run uses the same budget: 750 steps of P = 16 identities x K = 4 images, Adam at learning rate 0.001, random horizontal flips, seed 0, about 43 seconds on 2 CPU threads. Only the loss changes:

- **contrastive** (lesson 1) on all pairs of the batch, unit-length embeddings, margin 1.0;
- **batch-hard triplet** (lesson 3), unit-length embeddings, margin 0.3;
- **softmax**: the plain ID loss of lesson 7, a linear classifier with bias on the raw embedding;
- **normalized softmax**: logits $s\cos\theta_j$ with $s = 30$ and no margin;
- **CosFace** ($s\cos\theta_y - s\,m$, $m = 0.35$) and **ArcFace** ($s\cos(\theta_y + m)$, $m = 0.5$), both $s = 30$.

At test time every model is scored with cosine distance between embeddings.

```
def loss_fn(e, y):                       # e: (64, 64) embeddings, y: identity labels
    if loss in ('triplet', 'contrastive'):
        z = F.normalize(e, dim=1)
        D = torch.cdist(z, z)
        same = y[:, None] == y[None]; eye = torch.eye(len(y), dtype=torch.bool)
        if loss == 'triplet':             # batch hard, Hermans et al.
            hp = (D * (same & ~eye)).max(1).values
            hn = D.masked_fill(same, float('inf')).min(1).values
            return F.relu(m + hp - hn).mean()
        pos, neg = D[same & ~eye], D[~same]   # contrastive, Hadsell et al.
        return 0.5 * (pos**2).mean() + 0.5 * (F.relu(m - neg)**2).mean()
    if loss == 'softmax':                 # plain ID loss
        return F.cross_entropy(e @ W.t() + b, y)
    cos = F.normalize(e, dim=1) @ F.normalize(W, dim=1).t()
    tgt = F.one_hot(y, C).bool()
    if loss == 'nsoftmax':
        return F.cross_entropy(s * cos, y)
    if loss == 'cosface':
        return F.cross_entropy(s * torch.where(tgt, cos - m, cos), y)
    th = torch.acos(cos.clamp(-1 + 1e-6, 1 - 1e-6))      # arcface
    t = torch.cos(th + m)
    t = torch.where(th + m < math.pi, t, cos - m * math.sin(m))  # the guard
    return F.cross_entropy(s * torch.where(tgt, t, cos), y)
```
*The six losses as trained (excerpt of the lab script). W and b are the classifier's learnable parameters, C = 400 training identities.*

**Animation: Site A test, one seed each: which loss wins?**
1. Rank-1 (cross-camera, junk removed). Batch-hard triplet and CosFace are within seed noise of each other; normalized softmax and contrastive follow; plain softmax on raw features trails far behind.
2. mAP tells the same story with wider gaps. One seed on synthetic data: lesson 9 shows that reruns of the triplet model move by up to 3.6 points of rank-1, so close bars are ties.

**What the bars say** (one seed each, synthetic identities). Batch-hard triplet scored 89.4% rank-1 and 75.9% mAP and CosFace 86.3%, a gap inside the 85.8% to 89.4% span of three triplet seeds (lesson 9), so treat them as tied; normalized softmax (83.8%) and contrastive (81.7%) come next, ArcFace with the paper's $m = 0.5$ at $s = 30$ reaches 71.1%, and plain softmax only 58.4%. The plain softmax embeddings have a mean length of 39.4 against 1.8 to 7.4 for the others: the classifier is free to encode confidence in the length, which retrieval by angle ignores. Read the ranking with lesson 5 in mind: no loss had its hyperparameters tuned for this data, and ArcFace's margin of 28.6 degrees is a value tuned for large face datasets, so this is an untuned comparison of exactly the kind the reality check warned about.

Features trained with angle-based logits want cosine distance, as BNNeck's ablation found: ArcFace scores 60.5% rank-1 with Euclidean distance on its raw features against 71.1% with cosine.

**Predict:** Score the triplet model again, but forget the junk rule, so same-camera images of the query's identity stay in the gallery. Which way do rank-1 and mAP move, and by how much?

*Answer:* **Both go up, and they are wrong.** Without the junk rule the triplet model scores 93.1% rank-1 and 78.6% mAP instead of 89.4% and 75.9%: a same-camera view of the same figure, with the same background and colour cast, is the easiest possible match.

> **warn:** Our first ArcFace run used $\cos(\theta_y + m)$ as written, with no guard for $\theta_y > \pi - m$, where that curve turns back up and pushing a feature *away* from its class raises its target logit. It finished training with a loss that looked fine and 2.6% rank-1. Adding the guard of lesson 4 (switch to $\cos\theta - m\sin m$ past $\pi - m$), the run above reached 71.1%. Check retrieval during training, not just the loss.

> **key:** A from-scratch evaluator is twenty lines, and it is worth writing once: it pins down the core of the protocol (one query per identity and camera, same-camera junk removed, AP over all true matches) that every number in a re-ID paper silently depends on. Use cosine distance on normalized features unless a model was trained for something else.

**Quiz:** Your evaluator treats same-camera images of the query's identity as *wrong* answers instead of removing them. Compared with the correct protocol, what happens to the scores?
A. Nothing, because those images are rare
B. Rank-1 and mAP go up, because same-camera matches are easy
C. Rank-1 and mAP go down: easy same-camera matches near the top now count as misses and push the real cross-camera hits down the list
D. Only mINP changes

*Answer:* C. Rank-1 and mAP go down: easy same-camera matches near the top now count as misses and push the real cross-camera hits down the list. Junk images must be removed, not scored. Leaving them in as hits inflates the scores (as the lab shows); counting them as misses deflates them (in the lab, 47.3% rank-1 and 56.6% mAP for the triplet model), because the near-duplicate same-camera views usually rank first. A label-comparison function in a generic retrieval library can mark them irrelevant, but that is this second, wrong behaviour, not removal.

**Quiz:** The plain softmax model's embeddings have a mean length of 39.4, the other models 1.8 to 7.4. Which change would most directly test whether its poor retrieval comes from using raw, unnormalized features during training?
A. Train longer
B. Evaluate the same features with Euclidean instead of cosine distance
C. Retrain with normalized features and a scale, i.e. normalized softmax, and compare
D. Use a larger gallery

*Answer:* C. Retrain with normalized features and a scale, i.e. normalized softmax, and compare. Changing only the loss's normalization is the controlled comparison, and the lab ran it: normalized softmax reached 83.8% rank-1 against 58.4%. Switching the test distance alone barely moved the plain softmax model (58.8% with Euclidean distance), so the training objective, not the test metric, is the problem.

## Lesson 9: Lab: margins, P x K batches, normalization, scale and re-ranking

The previous lab fixed every knob and changed the loss. This one fixes the loss (batch-hard triplet unless stated) and turns the knobs the earlier lessons described: the margin $m$, how a batch of 64 is split into P identities x K images, whether embeddings are normalized, the scale $s$ of a normalized softmax, random erasing, and k-reciprocal re-ranking. Same data, same 750 steps, same evaluator.

First, how big is noise? The default triplet model (m = 0.3, P = 16, K = 4) was trained with three seeds: rank-1 89.4%, 87.6% and 85.8%, mAP 75.9%, 73.5% and 71.7%, and site B rank-1 28.2%, 26.8% and 34.3%. So in-domain gaps under about 3.6 points, and cross-domain gaps under about 7.5 points, can be seed noise. Every other bar below is a single seed.

**Animation: Triplet margin sweep (unit-length embeddings, one seed each)**
1. Site A rank-1: 86.8% to 90.1% across a 20-fold range of margins, a spread close to the 3.6-point seed noise.
2. Site B (unseen cameras) rank-1: 23.9% (m = 0.1) to 40.2% (m = 1.0). Larger margins transferred better here, beyond the seed range at m = 0.3.

On the unit sphere distances run from 0 to 2, so $m = 1.0$ asks every hardest negative to sit 1.0 further than the hardest positive, a demanding constraint that keeps most anchors active. In-domain this barely mattered; on site B the two largest margins gave 37.2% and 40.2% against 26.8% to 34.3% for three seeds of $m = 0.3$. One seed per margin on synthetic data is a hint worth a proper validation sweep, not a rule; Musgrave and colleagues found about 0.1 best for the triplet loss in their benchmark.

**Predict:** Keep 64 images per batch and the triplet margin 0.3, but split them as 32 x 2, 16 x 4, 8 x 8 or 4 x 16 (identities x images). The training identities have 8 to 16 images each. Which split do you expect to do worst, and why?

*Answer:* **4 x 16, by far: 64.4% rank-1 against 89.4% for 16 x 4.** With 4 identities every anchor's negatives come from only 3 other people, so batch hard rarely sees a real look-alike. And K = 16 exceeds the 8 or 12 images most identities have, so the sampler repeats images within a batch (sampling with replacement); a repeat is a near-zero-distance positive, so the batch holds fewer distinct positives than its 16 slots suggest. 32 x 2 (88.8%) does fine: one positive per anchor is enough when there are many negatives. This matches Bag of Tricks' weak preference among sensible splits, and shows that a bad split is not sensible.

**Animation: P x K at a fixed batch of 64 (site A, one seed each)**
1. Rank-1: 88.8%, 89.4%, 83.3% and 64.4%. The first two are within seed noise; then it falls off a cliff.
2. mAP: 74.2%, 75.9%, 69.9% and 47.9%. Few identities per batch means few distinct negatives to mine.

**Normalization and scale.** A normalized softmax computes logits $s \cos\theta_j$; dividing by a temperature $\tau$ is the same thing with $s = 1/\tau$. Lesson 4 argued that cosines alone are too small for softmax to become confident. The sweep below trains five models that differ only in $s$, then two more comparisons on normalization.

**Animation: Normalized softmax: scale s (temperature 1/s), site A rank-1**
1. s = 1 gives 74.1%: cosines in [-1, 1] cannot make a 400-way softmax confident. s = 4 gives 88.5%, s = 16 gives 87.2% and s = 30, the setting of lesson 8, gives 83.8%; s = 64 gives 84.1%, and its site B rank-1 fell to 14.2%.

**Normalization.** The same triplet loss on raw, unnormalized embeddings reached 86.7% rank-1 and 71.6% mAP, against 89.4% and 75.9% on unit-length ones; both gaps (2.7 rank-1 points, 4.3 mAP points) are about the size of the three-seed spread (3.6 and 4.2), so neither is a clear effect. The test distance matters more for classifier-trained features: switching from cosine to Euclidean distance on raw features costs the ArcFace model 10.6 points of rank-1 and the triplet model 1.7.

**Random erasing** (p = 0.5, 2% to 40% of the crop, filled with the image mean, as in lesson 7) gave 85.5% rank-1 in-domain against 89.4% without, and 27.4% against 28.2% on site B. With one seed each, 85.5% sits just below the plain model's three-seed range (85.8% to 89.4%), so at most a small in-domain cost, and site B did not change measurably. One untested guess is that the renderer already occludes 30% of images. Bag of Tricks' cross-domain loss from erasing did not reproduce on this data, a reminder that tricks are dataset-dependent.

**Re-ranking** with the authors' reference code on the lab features (765 queries, 1,530 gallery images). The paper's Market-1501 setting $k_1 = 20, k_2 = 6, \lambda = 0.3$ raised site A mAP from 75.9% to 79.1% and mINP (a score for how far down the list the last true match sits, defined in lesson 6) from 52.7% to 60.8%, while rank-1 moved from 89.4% to 89.2%: like Bag of Tricks' table, the gain is in the matches further down the list. Our queries have only about 7 cross-camera matches each, fewer than Market-1501's 14.8, so a smaller $k_1 = 6, k_2 = 3$ did better (90.6% rank-1, 80.9% mAP); it was tried second, so treat it as a lead for validation, not a result.

**Animation: k-reciprocal re-ranking on the lab gallery (triplet m = 0.3)**
1. Site A, k1 = 20, k2 = 6, lambda = 0.3: rank-1 89.4% to 89.2%, mAP 75.9% to 79.1%. No retraining, only gallery-to-gallery neighbour lists.
2. Site B, same setting: rank-1 28.2% to 29.0%, mAP 27.2% to 30.1%. Re-ranking polishes a list; it cannot fix a domain gap.

> **warn:** Every number in these two labs is one training run on synthetic data, and the settings were reported, not selected. Picking the best margin or $k_1$ from these test scores and quoting that score would be the test-set feedback of lesson 5; choose on held-out training identities instead, and run several seeds before believing a gap of a point or two.

> **key:** Knobs that decide who is in a batch (P x K) or whether the softmax can sharpen (the scale s) moved rank-1 by 14 to 25 points. Margins, normalization and erasing moved it by about the 3.6-point spread between seeds. Measure noise before ranking knobs.

**Quiz:** A new dataset has identities with only 2 to 4 images each. At a batch size of 64, which P x K split does the lab suggest starting from?
A. 4 x 16, to get many positives per anchor
B. 32 x 2 (or 16 x 4): K should not exceed the images most identities have, and many identities give many negatives
C. 64 x 1, to see the most identities
D. 8 x 8, the middle ground

*Answer:* B. 32 x 2 (or 16 x 4): K should not exceed the images most identities have, and many identities give many negatives. K above the images per identity forces repeated images, and few identities starve batch hard of negatives: 4 x 16 fell to 64.4% rank-1. 32 x 2 scored 88.8%, close to 16 x 4. 64 x 1 is impossible for batch hard: with K = 1 there is no positive to take a max over.

**Quiz:** Normalized softmax with s = 1 trained badly in the lab. What is the mechanism?
A. The learning rate was effectively 30 times too large
B. s = 1 makes the embeddings unnormalized
C. s = 1 adds an angular margin
D. With unit vectors the logits are cosines in [-1, 1], so with 400 classes the softmax stays nearly uniform, the loss cannot fall far, and the gradients barely separate classes

*Answer:* D. With unit vectors the logits are cosines in [-1, 1], so with 400 classes the softmax stays nearly uniform, the loss cannot fall far, and the gradients barely separate classes. Lesson 4 computed that even a perfect 3-class configuration gives only p = 0.787 at s = 1. With 400 classes the best possible probability is far lower, so the loss stays high however good the features are. A larger s (a lower temperature) lets the softmax sharpen.

## Lesson 10: Re-ID inside a tracker: appearance features for association

Two people walk toward each other, pass behind a pillar for 30 frames, and come out on the other side. A tracker that matches boxes by position alone predicts each track from its last estimated velocity; if the people moved faster or slower than that while hidden, they reappear already past each other, each nearer the other's predicted box, and the tracker hands each person the other one's identity. A re-ID embedding settles it: the person who went in wearing the striped top is the one who came out wearing it.

Recall from object-detection-counting: a tracking-by-detection system (SORT, ByteTrack) predicts each track's box with a Kalman filter, a constant-velocity motion model that also tracks its own uncertainty, builds a cost between predicted tracks and new detections, and solves the assignment with the Hungarian algorithm. Track creation, deletion and the MOT metrics stay in that course. This lesson is about the appearance part of the cost.

**DeepSORT** (Wojke, Bewley, Paulus, 2017) adds appearance to SORT in three pieces:

- **An embedding network trained as a re-ID model** on MARS, a video re-ID dataset with over 1,100,000 images of 1,261 pedestrians. A final batch normalization and L2 normalization put every 128-d descriptor $r_j$ on the unit sphere, $\lVert r_j \rVert = 1$. The network has 2,800,864 parameters; 32 boxes take about 30 ms on a GeForce GTX 1050 mobile GPU.
- **A per-track gallery** $R_i$ of the last 100 descriptors associated with track $i$.
- **An appearance cost** equal to the *smallest* cosine distance between the detection and anything in that gallery, so one good past view is enough.

$$
d^{(1)}(i,j) = (d_j - y_i)^\top S_i^{-1} (d_j - y_i), \qquad d^{(2)}(i,j) = \min\{\,1 - r_j^\top r_k^{(i)} \mid r_k^{(i)} \in R_i\,\}
$$
*Motion: the squared Mahalanobis distance between detection d_j and track i's predicted measurement y_i with covariance S_i, a distance in standard deviations. Appearance: the smallest cosine distance from the detection's descriptor to the track's gallery.*

$$
c_{i,j} = \lambda\, d^{(1)}(i,j) + (1 - \lambda)\, d^{(2)}(i,j), \qquad b_{i,j} = \mathbb{1}\big[d^{(1)}(i,j) \le 9.4877\big] \cdot \mathbb{1}\big[d^{(2)}(i,j) \le t^{(2)}\big]
$$
*The cost mixes the two with weight lambda, and a pair is admissible only if it passes both gates. 9.4877 is the 95% point of the chi-square distribution with 4 degrees of freedom, one per measured box coordinate (x, y, aspect ratio, height).*

In their MOT16 experiments the authors set $\lambda = 0$: the cost is appearance only, which they found reasonable under substantial camera motion. The Mahalanobis term still acts through the **gate**, vetoing pairs that the motion model says are impossible. A *matching cascade* then solves the assignment in rounds, giving priority to tracks seen most recently, and a last IoU round as in SORT catches tracks whose appearance changed suddenly.

**Toy, after the occlusion.** Three tracks, three detections. Descriptors are unit 2D vectors given by angle: T1's gallery holds views at 0, 8 and -5 degrees, T2's at 60, 70 and 55, T3's at 150 and 160. Detection D1 is at 65 degrees (it is person 2), D2 at 4 degrees (person 1), and D3 at 10 degrees, a new person who looks like person 1 but enters 200 pixels away. The Kalman predictions put T1 at (100, 200) and T2 at (140, 200), but the two people walked further than predicted and crossed, so D1 appears at (102, 198) and D2 at (138, 202). Our toy measures only the box centre with standard deviation 20 pixels, so its gate is the 2-degree-of-freedom 95% point, 5.991. All costs come from a script.

**Animation: Motion cost: squared Mahalanobis distance**
1. Rows are tracks, columns detections. The predicted positions sit right on top of the swapped people: T1 to D1 costs 0.02, T1 to D2 costs 3.62. (Colour scale capped at 20.)
2. Gate at 5.991: only the four T1/T2 by D1/D2 cells pass. Every pair involving D3 or T3 has a squared distance of 45 or more, so none can be paired.
3. Motion only, the Hungarian solution is T1 to D1 and T2 to D2: an identity swap, because the motion model cannot know the two people crossed.

**Predict:** Now use the appearance cost (smallest cosine distance to each track's gallery) and run the Hungarian algorithm *without* the gate. D3, the look-alike, is closest of all to T1's gallery. What goes wrong?

*Answer:* **Two of three assignments are wrong.** Ungated, the cheapest total is T1 to D2 (0.002), T2 to D3 (0.293) and T3 to D1 (0.913): every track must take some detection, and nothing stops T3 from jumping about 300 pixels across the frame. With the Mahalanobis gate, T3 and D3 are infeasible, the solution is T1 to D2 and T2 to D1 (both correct), T3 stays unmatched and D3 starts a new track.

**Animation: Appearance cost: smallest cosine distance to the track gallery**
1. Appearance alone: D2 is 0.002 from T1's gallery and D1 0.004 from T2's, so appearance undoes the swap. But the look-alike D3 is 0.001 from T1, even closer than D2.
2. Ungated Hungarian: T1 to D2, T2 to D3, T3 to D1. Forcing every track onto some detection makes two wrong matches.
3. Gated (DeepSORT, lambda = 0): only the four admissible cells compete, giving T1 to D2 and T2 to D1. T3 waits; D3 becomes a new track.

**StrongSORT** (Du et al., 2023) rebuilt DeepSORT with newer parts and measured each change on the MOT17 validation set:

- a stronger re-ID extractor, the BoT model of lesson 7 (IDF1 77.3 to 79.5; IDF1 is the F1 score of detections matched to the correct identity);
- the gallery replaced by an **exponential moving average** (EMA) of the track's feature, $e_i^t = \alpha e_i^{t-1} + (1 - \alpha) f_i^t$ with $\alpha = 0.9$, because a bank of 100 stored crops also stores noisy detections (+0.4 IDF1, and faster);
- motion used in the cost, not only as a gate: $C = \lambda A_a + (1 - \lambda) A_m$ with $\lambda = 0.98$ (+0.8 IDF1);
- the matching cascade replaced by one global assignment (+1.4 IDF1).

On the toy, T1's EMA feature ends at 0.22 degrees, its cost to D2 is 0.002, and the mixed cost $0.98 A + 0.02 M$ still gives T1 to D2 and T2 to D1.

**BoT-SORT** (Aharon, Orfaig, Bobrovsky, 2022) uses FastReID's SBS-50 re-ID model and the same EMA update ($\alpha = 0.9$), updated only from high-confidence detections. Instead of a weighted sum it gates and takes a minimum: the appearance cost is $0.5\, d^{cos}$ when the cosine distance is below $\theta_{emb} = 0.25$ *and* the IoU distance (1 minus IoU) is below $\theta_{iou} = 0.5$, and 1 otherwise; the final cost is the smaller of the IoU distance and that appearance cost. The [boxmot](https://github.com/mikel-brostrom/boxmot) repository packages BoT-SORT, StrongSORT, ByteTrack and others with swappable re-ID models.

```
import numpy as np
from scipy.optimize import linear_sum_assignment
from scipy.stats import chi2

u = lambda a: np.array([np.cos(np.radians(a)), np.sin(np.radians(a))])
gal  = {'T1': [0, 8, -5], 'T2': [60, 70, 55], 'T3': [150, 160]}
dets = {'D1': 65, 'D2': 4, 'D3': 10}
pred = {'T1': (100, 200), 'T2': (140, 200), 'T3': (400, 120)}
pos  = {'D1': (102, 198), 'D2': (138, 202), 'D3': (300, 210)}
T, D = list(gal), list(dets)
app = np.array([[min(1 - u(g) @ u(dets[d]) for g in gal[t]) for d in D] for t in T])
mah = np.array([[((np.subtract(pos[d], pred[t]))**2).sum() / 20**2 for d in D] for t in T])
gate = mah <= chi2.ppf(0.95, 2)                 # 5.991 for a 2-D measurement

def assign(cost, ok):
    r, c = linear_sum_assignment(np.where(ok, cost, 1e6))
    return [(T[i], D[j]) for i, j in zip(r, c) if ok[i, j]]

print('motion only:', assign(mah, gate))
print('appearance, no gate:', assign(app, np.ones_like(gate)))
print('appearance, gated:', assign(app, gate))
```
*The toy association, run. Output:
motion only: [('T1', 'D1'), ('T2', 'D2')]
appearance, no gate: [('T1', 'D2'), ('T2', 'D3'), ('T3', 'D1')]
appearance, gated: [('T1', 'D2'), ('T2', 'D1')]*

> **warn:** Cosine distance $1 - r_j^\top r_k$ is only a distance when both vectors have length 1; DeepSORT normalizes inside the network for exactly this reason. And the re-ID model must match the deployment: one trained on pedestrian crops at street level can fail on overhead cameras, other frame rates or other object types. BoT-SORT trained its re-ID model on the first half of each MOT17 training video and picked $\theta_{emb}$ on the second, validation half.

> **key:** In a tracker, motion answers *where could this be* and appearance answers *who is this*. Use motion as a gate to veto impossible pairs, appearance to choose among the possible ones, and keep a robust per-track feature (a gallery minimum or an EMA).

**Quiz:** DeepSORT runs with lambda = 0. Which statement is true?
A. Motion is ignored completely, so a track can jump across the frame
B. Appearance is ignored and IoU decides
C. Motion only removes impossible pairs through the gate; the cost that ranks admissible pairs is appearance only
D. The Kalman filter is switched off

*Answer:* C. Motion only removes impossible pairs through the gate; the cost that ranks admissible pairs is appearance only. With lambda = 0 the weighted cost is pure appearance, but the admissibility indicator still multiplies in the Mahalanobis gate at 9.4877, so pairs the motion model rules out are never assigned.

**Quiz:** Why did StrongSORT replace DeepSORT's 100-descriptor gallery with an EMA of the track feature?
A. A minimum over many stored descriptors lets one noisy stored crop (blurred, occluded, wrong box) create a false low cost; an average smooths such noise and is faster
B. The gallery used too much GPU memory
C. EMA features are not normalized, which helps cosine distance
D. The gallery could not handle occlusions

*Answer:* A. A minimum over many stored descriptors lets one noisy stored crop (blurred, occluded, wrong box) create a false low cost; an average smooths such noise and is faster. The StrongSORT authors note the feature bank is sensitive to detection noise. The EMA with alpha = 0.9 averages the recent appearance, which in their ablation gave +0.4 IDF1 and higher speed.

## Lesson 11: Open-world re-ID: thresholds, new identities and new camera sites

Every score so far assumed the query's identity is somewhere in the gallery, so the only job was to rank. A deployed system also meets people (or objects) it has never seen, and the nearest gallery crop is then *someone else*. Ranking cannot say "nobody"; a **threshold** on distance can.

**Verification** is the yes/no version of the task: given two crops, accept them as the same identity if their distance is at most $\tau$. Over many labelled pairs, the **true accept rate** (TAR) is the fraction of same-identity pairs accepted and the **false accept rate** (FAR) the fraction of different-identity pairs accepted. Sweeping $\tau$ traces the ROC curve (receiver operating characteristic), and an operating point is chosen for a target FAR.

**Animation: Lab pair distances (triplet m = 0.3, site A test)**
1. Same-identity, cross-camera pairs (% of 7,857 pairs per cosine-distance bin): 75.4% sit below 0.2, median 0.097.
2. Different-identity pairs (2,622,213 of them): median 0.914, but 0.4% still fall below 0.2. Those look-alikes set how strict the threshold must be.

**The lab's operating points** (one triplet model, seed 0, synthetic identities, site A test pairs; accept when cosine distance is at most $\tau$). For FAR 10% the threshold is $\tau = 0.521$ and TAR is 94.9%; for FAR 1%, $\tau = 0.254$ and TAR 81.9%; for FAR 0.1%, $\tau = 0.130$ and TAR 61.1%. Each tenfold cut in false accepts costs true accepts, because the tails of the two histograms overlap. The figure below applies the same thresholds to the unseen site B cameras.

**Animation: Same threshold, two sites (thresholds set on site A)**
1. Threshold for FAR 1% on site A (tau = 0.254). On site B the FAR stays about the same (0.97%) but TAR falls from 81.9% to 38.4%.
2. Threshold for FAR 0.1% (tau = 0.130): TAR 61.1% on site A, only 11.5% on site B. New cameras push true pairs apart (median 0.097 to 0.317).

**Gallery size.** A FAR is per comparison. A query compared against $N$ gallery identities that are all strangers is falsely matched if *any* of them passes the threshold. If the comparisons were independent with the same FAR, the chance of at least one false match is $1 - (1 - \text{FAR})^N$: at FAR 0.001 that is 0.010 for $N = 10$, 0.095 for 100, 0.632 for 1,000 and above 0.9999 for 10,000. Real comparisons are not independent, but the lesson holds: a threshold tuned on a small gallery is far too loose for a large one.

$$
P(\text{at least one false match}) = 1 - (1 - \text{FAR})^{N}
$$
*For N independent comparisons with the same per-pair false accept rate. Keeping this below 5% for N = 10,000 needs a FAR of about 5 in a million.*

**Animation: Chance of a false match as the gallery grows**
1. FAR = 0.001: one in a thousand per comparison, yet a 1,000-identity gallery gives a false match for 63% of strangers.
2. FAR = 0.0001: the curve shifts right by a factor of 10; 10,000 identities still give 63%.
3. FAR = 1e-6 keeps 100,000 identities near 10%. Large galleries need very strict thresholds, which cost true accepts.

**New identities in the lab** (the same single-seed model on synthetic identities). Remove half of the 250 test identities from the gallery (leaving 744 images of 125 identities), then search with all 765 queries: 372 from enrolled identities and 393 from strangers. A query is *accepted* if its nearest cross-camera gallery crop is within $\tau$. Two rates describe the outcome: the detection and identification rate (DIR), enrolled queries accepted with the right identity, and the false positive identification rate (FPIR), strangers accepted as someone. Closed-set rank-1 on the enrolled queries is 91.9%.

- The pair threshold for FAR 0.1% ($\tau = 0.130$) gives DIR 84.1% but FPIR 21.1%: one stranger in five is matched to someone, because each is compared with 744 crops.
- For FPIR 5.1%, $\tau = 0.077$ and DIR drops to 71.0%; for FPIR 1.0%, $\tau = 0.046$ and DIR is 43.3%.

**Predict:** Train on site A, then search site B, whose three cameras the model never saw. Before looking: what happens to rank-1 and mAP, and what does that do to a threshold calibrated on site A?

*Answer:* **Both collapse, and the threshold breaks.** The same 250 identities score 89.4% rank-1 and 75.9% mAP under site A cameras but 28.2% and 27.2% under site B (three seeds: 26.8% to 34.3% rank-1). With the site A threshold for FAR 0.1%, site B keeps a similar FAR (0.07%) but its TAR drops from 61.1% to 11.5%: the cameras' colour casts, blur and low resolution push images of one identity apart while strangers stay about as far apart as before.

**Bigger and harder benchmarks.** Published cross-domain numbers show the same cliff. Bag of Tricks' full model, 94.5% rank-1 on Market-1501, reached only 27.5% rank-1 when tested on DukeMTMC-reID (a campus filmed by 8 cameras), and random erasing, which helps in-domain, hurt there. MSMT17 (Wei et al., CVPR 2018) was built to be more realistic: 4,101 identities and 126,441 boxes from 15 cameras indoors and outdoors, filmed in the morning, at noon and in the afternoon on several days, so lighting and scenes vary far more than in Market-1501.

**Adapting without labels.** Unsupervised domain adaptation (UDA) uses the labelled source site plus *unlabelled* images from the new site. The common recipe is cluster-then-train: embed the target images, cluster them, treat each cluster as a pseudo-identity, fine-tune, and repeat as features improve. **SpCL** (Ge et al., NeurIPS 2020) refines it with a *hybrid memory* holding source class centroids, target cluster centroids and the features of target images left out of any cluster, and a single contrastive loss over all three (temperature 0.05, memory momentum 0.2). Clusters come from DBSCAN (density-based clustering: points with at least a set number of neighbours within a radius form clusters, isolated points stay outliers), and a *self-paced* rule keeps only reliable clusters, judged by how compact they are and how independent from their neighbours, sending the rest back to the un-clustered pool. It reported 77.5% mAP and 89.7% top-1 for MSMT17 to Market-1501, and 26.8% mAP and 53.7% top-1 for Market-1501 to MSMT17.

**Animation: Cluster-then-train rounds on an unlabelled site**
1. Round 0: train on labelled site A only.
2. Embed the unlabelled site B images with the current network.
3. Cluster the embeddings; each dense cluster becomes a pseudo-identity, scattered points stay unlabelled.
4. Fine-tune on the pseudo-identities, then repeat: better features give purer clusters. Simplified: SpCL also keeps the source data and the outliers in one contrastive loss.

**Cluster-then-train in the lab** (one seed, synthetic data, about 106 seconds). Start from a site A triplet model (a separate run with this script's own sampler: 27.1% on site B, not 28.2%, both within lesson 9's seed range), then use 2,504 *unlabelled* site B images of 250 new identities. DBSCAN clusters their cosine distances with $\varepsilon = 0.08$ (the median same-identity distance on the *labelled source* data, so no target labels are used) and at least 4 images per cluster; points in no cluster are dropped; each round fine-tunes 250 steps of batch-hard triplet on the pseudo-identities. Four rounds were fixed in advance.

- Site B rank-1 / mAP: 27.1% / 25.4% source only, then 38.7 / 33.5, 37.6 / 32.9, 44.7 / 36.3 and 52.4% / 44.2% after rounds 1 to 4.
- The share of images placed in a cluster grew from 46% to 68%, but agreement with the hidden true identities (adjusted Rand index, checked only for this report) fell from 0.31 to 0.09: later clusters merge look-alikes. Retrieval still improved, yet this drift is exactly what SpCL's reliability test is designed to catch.

**Variants you will meet.**

- **Video re-ID**: the unit is a tracklet (a short track of crops) rather than one image; frame features are pooled into one descriptor, as on MARS, the dataset DeepSORT's model came from.
- **Occluded re-ID**: when much of the crop is hidden, one global feature mixes in the occluder; part features (PCB) and transformer patch features are common answers, and TransReID reports results on the Occluded-Duke benchmark.
- **Vehicle and animal re-ID**: the same machinery with different nuisances; TransReID, for example, also reports results on the vehicle datasets VeRi-776 and VehicleID.
- **mINP** (Ye et al., TPAMI): for a query with $|G|$ true matches whose hardest match sits at rank $R^{hard}$, the negative penalty is $NP = (R^{hard} - |G|)/R^{hard}$, and mINP is the mean of $1 - NP = |G| / R^{hard}$. It measures how far an operator must scroll to find *every* appearance. The toy query of lesson 6 has $|G| = 2$ and its last match at rank 4, so INP = 0.5.

**Privacy and consent.** Re-identifying people across cameras is person tracking. Under the EU's GDPR, biometric data is personal data from technical processing of physical or behavioural characteristics that allows or confirms the unique identification of a person, and [Article 9](https://gdpr-info.eu/art-9-gdpr/) prohibits processing it to uniquely identify someone unless an exception such as explicit consent applies. The EU AI Act's [Article 5](https://artificialintelligenceact.eu/article/5/) bans building facial recognition databases by untargeted scraping of facial images from the internet or CCTV footage, and allows real-time remote biometric identification in public spaces for law enforcement only for narrow, listed purposes. Benchmarks are affected too: Duke University [terminated](https://exposing.ai/duke_mtmc/) the DukeMTMC dataset, the source of DukeMTMC-reID used in lesson 7, in 2019 after press reports on how it was used. Rules differ by country.

> **warn:** Before collecting or matching real people: get legal review, define a narrow purpose, obtain consent where the law requires it, minimise what is stored and for how long, and develop on synthetic data like these labs. Assume a re-ID gallery of real people may count as biometric data.

> **key:** Open-world re-ID needs three things a benchmark rank does not give: a threshold chosen for a target false accept rate at the gallery size you will run, evidence from the cameras you will deploy on, and a plan (labels or unsupervised adaptation) for the next site.

**Quiz:** A threshold gives FAR 0.001 on pairs from a pilot with 50 enrolled identities. The system goes live with 5,000. If comparisons were independent, roughly what fraction of searches for a person who is not enrolled return a false match?
A. About 0.1%
B. About 5%
C. About 99%
D. About 50%

*Answer:* C. About 99%. 1 - (1 - 0.001)^5000 = 1 - e^(-5.0) is about 0.993. The per-pair FAR is unchanged, but the number of chances to be wrong grew 100-fold. Re-tune for the live gallery size, or add evidence such as time and location constraints.

**Quiz:** Which query has the lower INP: one whose 3 true matches sit at ranks 1, 2 and 30, or one whose 3 true matches sit at ranks 2, 3 and 4?
A. The first: INP = 3/30 = 0.10, against 3/4 = 0.75 for the second
B. The second, because its first match is not at rank 1
C. They are equal, because both find all 3 matches
D. Neither has an INP, because mINP needs a threshold

*Answer:* A. The first: INP = 3/30 = 0.10, against 3/4 = 0.75 for the second. INP = |G| / R_hard depends only on the rank of the hardest true match: 3/30 for the first query and 3/4 for the second. The first query has the better rank-1, but an operator must scroll to rank 30 to see every appearance.

## Sources

- [Hadsell, Chopra, LeCun: Dimensionality Reduction by Learning an Invariant Mapping (CVPR 2006)](http://yann.lecun.com/exdb/publis/pdf/hadsell-chopra-lecun-06.pdf)
- [Schroff et al.: FaceNet, A Unified Embedding for Face Recognition and Clustering (arXiv 1503.03832)](https://arxiv.org/abs/1503.03832)
- [Hermans, Beyer, Leibe: In Defense of the Triplet Loss for Person Re-Identification (arXiv 1703.07737)](https://arxiv.org/abs/1703.07737)
- [Deng et al.: ArcFace, Additive Angular Margin Loss for Deep Face Recognition (arXiv 1801.07698)](https://arxiv.org/abs/1801.07698)
- [Wang et al.: CosFace, Large Margin Cosine Loss for Deep Face Recognition (arXiv 1801.09414)](https://arxiv.org/abs/1801.09414)
- [Kim, Kim, Cho, Kwak: Proxy Anchor Loss for Deep Metric Learning (arXiv 2003.13911)](https://arxiv.org/abs/2003.13911)
- [Wang et al.: Multi-Similarity Loss with General Pair Weighting for Deep Metric Learning (arXiv 1904.06627)](https://arxiv.org/abs/1904.06627)
- [Musgrave, Belongie, Lim: A Metric Learning Reality Check (arXiv 2003.08505)](https://arxiv.org/abs/2003.08505)
- [Zheng et al.: Scalable Person Re-identification, A Benchmark (Market-1501, ICCV 2015)](https://openaccess.thecvf.com/content_iccv_2015/papers/Zheng_Scalable_Person_Re-Identification_ICCV_2015_paper.pdf)
- [Zhong et al.: Re-ranking Person Re-identification with k-reciprocal Encoding (arXiv 1701.08398)](https://arxiv.org/abs/1701.08398)
- [Luo et al.: Bag of Tricks and A Strong Baseline for Deep Person Re-identification (arXiv 1903.07071)](https://arxiv.org/abs/1903.07071)
- [Sun et al.: Beyond Part Models, Person Retrieval with Refined Part Pooling (PCB, arXiv 1711.09349)](https://arxiv.org/abs/1711.09349)
- [Zhou et al.: Omni-Scale Feature Learning for Person Re-Identification (OSNet, arXiv 1905.00953)](https://arxiv.org/abs/1905.00953)
- [He et al.: TransReID, Transformer-based Object Re-Identification (arXiv 2102.04378)](https://arxiv.org/abs/2102.04378)
- [torchreid (deep-person-reid) repository](https://github.com/KaiyangZhou/deep-person-reid)
- [Wojke, Bewley, Paulus: Simple Online and Realtime Tracking with a Deep Association Metric (DeepSORT, arXiv 1703.07402)](https://arxiv.org/abs/1703.07402)
- [Du, Zhao, Song: StrongSORT, Make DeepSORT Great Again (arXiv 2202.13514)](https://arxiv.org/abs/2202.13514)
- [Aharon, Orfaig, Bobrovsky: BoT-SORT, Robust Associations Multi-Pedestrian Tracking (arXiv 2206.14651)](https://arxiv.org/abs/2206.14651)
- [Ye et al.: Deep Learning for Person Re-identification, A Survey and Outlook (mINP, arXiv 2001.04193)](https://arxiv.org/abs/2001.04193)
- [Ge et al.: Self-paced Contrastive Learning with Hybrid Memory for Domain Adaptive Object Re-ID (SpCL, arXiv 2006.02713)](https://arxiv.org/abs/2006.02713)
- [Wei et al.: Person Transfer GAN to Bridge Domain Gap for Person Re-Identification (MSMT17, arXiv 1711.08565)](https://arxiv.org/abs/1711.08565)
- [pytorch-metric-learning docs: losses](https://kevinmusgrave.github.io/pytorch-metric-learning/losses/)
- [pytorch-metric-learning docs: samplers](https://kevinmusgrave.github.io/pytorch-metric-learning/samplers/)
- [pytorch-metric-learning docs: accuracy calculation](https://kevinmusgrave.github.io/pytorch-metric-learning/accuracy_calculation/)
