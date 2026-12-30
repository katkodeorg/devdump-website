# muP: tune a small model, transfer hyperparameters to a large one

Why the best learning rate drifts with width under SP, what 'maximal update' means, how to derive and hand-code muP, and how to transfer HPs across width and depth, token horizon and weight decay.

LLMs and training · Advanced · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/mup

Why it matters: muP transfers hyperparameters across model sizes.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md), [Scaling laws: predicting loss from model size, data and compute](https://devdump.katkode.com/courses/study-scaling-laws.md)

## What you will learn

- Explain why optimal hyperparameters shift with width under the standard parametrization
- Explain the kernel versus feature-learning dichotomy and what 'maximal update' means
- Derive muP init and learning-rate rules for any layer, for Adam and SGD, from the spectral condition
- Implement muP by hand in PyTorch and verify it with a coordinate check
- Compute muP learning rates, init scales and multipliers for a target width from a tuned proxy
- Plan a proxy search and decide which hyperparameters to copy, rescale by rule or retune
- Choose a residual branch scaling (Depth-muP or CompleteP) for transfer across depth
- Correct the learning rate for a longer token horizon and scale weight decay with width

## Lesson 1: Why the best learning rate drifts as models get wider

Tuning hyperparameters (HPs) such as learning rate, initialization scale and output multipliers takes many full training runs. At billions of parameters that is unaffordable, so teams tune a small model and guess. The guess is usually wrong in the standard setup.

Tensor Programs V (Yang, Hu et al., 2022) is the fifth paper in a series on the math of very wide networks. muP itself was defined in the fourth paper; this one showed that it lets hyperparameters transfer across width. In it, a 2-hidden-layer MLP trained on CIFAR-10 (a standard benchmark of 60,000 small 32 x 32 color images in 10 classes) with SGD in the **standard parametrization** saw its best learning rate shift by roughly an order of magnitude as the hidden width grew from 256 to 8192. Using the narrow model's best learning rate on the wide one gave very bad results, if not divergence. Transformers trained with Adam showed the same drift.

A **parametrization** is a rule for how three things scale with width (the hidden size, such as `d_model`): each layer's initialization variance, any constant multiplier applied to a layer's output, and each layer's learning rate. The **standard parametrization (SP)** is what PyTorch does by default: initialization variance proportional to 1/fan_in for every layer and one global learning rate (many GPT-style codebases instead use one fixed init standard deviation, such as 0.02, at every width, and that is also called SP). Here fan_in is a layer's number of inputs, the length of the vector each output unit sums over; dividing the variance by it keeps each output at size about 1 when the layer is first built.

**Maximal Update Parametrization (muP)** is a different rule. Under it, many optimal HPs stay roughly fixed as width grows, so they can be tuned on a small model and copied.

The paper explains the idea with a toy problem. Draw $n$ independent numbers $x_1,\dots,x_n$ with mean 0 and variance 1, scale their sum by a knob $c$, and pay a loss that depends on the result. Variances of independent numbers add, so the sum has variance $n$ and standard deviation (its typical size) $\sqrt{n}$, and by the central limit theorem it is close to a bell-shaped Gaussian. So the best $c$ must shrink like $1/\sqrt{n}$. If instead you tune $\alpha = c\sqrt{n}$, the best $\alpha$ does not depend on $n$ at all.

To make this concrete, pick the loss $f(z) = (z^2-1)^2$. Call the scaled sum $z$ and treat it as exactly Gaussian. Its mean is 0 and its variance is $c^2 n$ (scaling by $c$ multiplies the variance by $c^2$), written $z \sim \mathcal{N}(0, c^2 n)$, where $\mathcal{N}$(mean, variance) names a normal distribution. The expected loss then works out exactly:

$$
L_n(c) = \mathbb{E}\big[(z^2-1)^2\big] = 3c^4n^2 - 2c^2n + 1, \qquad c^* = \frac{1}{\sqrt{3n}}, \qquad \alpha^* = c^*\sqrt{n} = \frac{1}{\sqrt{3}} \approx 0.577
$$
*The expected loss is 3 c to the 4 n squared, minus 2 c squared n, plus 1. Its best c is 1 over the square root of 3n, so the best alpha is 1 over the square root of 3, about 0.577. Our concrete instance of the paper's Section 2 example. The minimum loss is 2/3 at every n.*

Where does that come from? Expand the square: $(z^2-1)^2 = z^4 - 2z^2 + 1$. For a Gaussian with mean 0 and variance $s$, the average of $z^2$ is $s$ and the average of $z^4$ is $3s^2$. With $s = c^2 n$ the expected loss is $3c^4n^2 - 2c^2n + 1$.

As a function of $s$ it is $3s^2 - 2s + 1$. Its slope $6s - 2$ is zero at $s = 1/3$, where the loss is $1/3 - 2/3 + 1 = 2/3$. So the best $c$ satisfies $c^2 n = 1/3$, which gives $c^* = 1/\sqrt{3n}$ (the star marks the best value).

The best alpha is then $c\sqrt{n} = 1/\sqrt{3}$, about 0.577, the same at every $n$.

**Animation: Same problem, two ways to turn the knob**
1. n = 256. Both curves reach the same minimum loss of 2/3. The best c is at log2 c = -4.79 (c = 0.0361); the best alpha is at log2 alpha = -0.79 (alpha = 0.577).
2. n = 1024. The c curve slides left by exactly one unit (best log2 c = -5.79) because every 4x in n halves the best c. The alpha curve does not move.
3. n = 4096. Best log2 c is now -6.79. The c that was optimal at n = 256 now gives loss 75.7 instead of 0.667. The alpha curve is still identical.
4. n = 16384. Best log2 c = -7.79 and the old c gives loss 1323.7. Tuning alpha once at any n would have been enough.

**Predict:** You tuned c on the n = 256 problem and found c* = 0.0361. You copy that c to the n = 4096 problem. Using the formula above, roughly what loss do you get, compared with the best possible 0.667?

*Answer:* Plug c = 0.0361 and n = 4096 into $3c^4n^2 - 2c^2n + 1$: the loss is about **75.7**, more than 100 times the optimum. Copying $\alpha^* = 0.577$ instead gives exactly 0.667 at every n.

This is the paper's whole argument in miniature: SP is like tuning c, muP is like tuning alpha. The fix is not a better guess of the new c, it is choosing a knob whose optimum does not move.

In a real network the "knob" is not one number. Learning rate, initialization variance and output multipliers all interact, and each layer type needs its own width scaling. The paper stresses that reparametrizing only the learning rate is not enough: in its Transformer sweep, wide SP models still did worse than same-width muP models even after their learning rate was tuned.

The paper tests transfer on translation Transformers trained on IWSLT and WMT, two standard German and English translation benchmarks named after the workshops that publish them (the International Workshop, now Conference, on Spoken Language Translation and the Workshop on Statistical Machine Translation, now the Conference on Machine Translation), and on BERT (Bidirectional Encoder Representations from Transformers), a Transformer text encoder pretrained by predicting words hidden from its input.

**Animation: muTransfer: tune small, copy to large**
1. Step 1: write the model you actually want in muP. Nothing is trained yet.
2. Step 2: build a proxy by shrinking width (and optionally depth). It runs the same code with smaller dimensions, so it fits on one GPU.
3. Step 3: tune HPs on the proxy with any search method. Each trial is cheap, and trials run in parallel on separate GPUs.
4. Step 4: copy the HPs unchanged into the full-width muP model and train it once. The paper calls this zero-shot transfer: the target gets zero tuning runs of its own.
5. Copying the same numbers into an SP model is naive transfer. In the paper's IWSLT, WMT and BERT experiments that training diverged.

> **key:** muTransfer has three steps: parametrize the target in muP, tune a smaller version of it, copy the tuned HPs to the target. It works because under muP the optimal HPs approach fixed values as width grows, which the paper conjectures and backs with experiments.

> **warn:** muP is not a formula that predicts the best SP learning rate for a bigger model. It changes how every layer's init and update scale with width, so a wide muP model trains differently from (and in the paper's experiments, better than) a wide SP model.

**Quiz:** In the toy problem, what is the best value of the knob c when n = 4096?
A. 0.00902
B. 0.0361, the same as at n = 256
C. 0.577
D. 0.144

*Answer:* A. 0.00902. $c^* = 1/\sqrt{3n} = 1/\sqrt{12288} \approx 0.00902$. The c knob shrinks like $1/\sqrt{n}$, so 16x the width gives a 4x smaller c. 0.577 is the best alpha, which is the width-independent knob.

**Quiz:** A colleague says: "We don't need muP, we will just tune the global learning rate again at every width in SP." What does the Tensor Programs V evidence say about this plan?
A. It is equivalent to muP, only slower
B. It always diverges at large width
C. It costs a full sweep per size, and even with the best global LR the wide SP model can underperform the same-width muP model
D. It works, because the best learning rate in SP does not depend on width

*Answer:* C. It costs a full sweep per size, and even with the best global LR the wide SP model can underperform the same-width muP model. Retuning per size is expensive, and in the paper's Figure 1 the width-8192 SP Transformer was worse than the width-8192 muP model even after LR tuning. One global LR cannot fix the fact that different layers in SP update at different speeds as width grows.

## Lesson 2: What breaks in SP after a single training step

muP is built from three goals, quoted in the README of `mup`, Microsoft's open-source PyTorch package for muP. At any time during training: 1. every (pre)activation vector has coordinates of size $\Theta(1)$, 2. the network output is $O(1)$, 3. every parameter is updated as much as possible (in its width scaling) without divergence.

$\Theta(1)$ means the typical coordinate size stays the same order as width $n$ grows; it neither blows up nor shrinks to zero. $O(1)$ is weaker: the size stays bounded as $n$ grows but may shrink. These are the big-Theta and big-O notations from running-time analysis, applied to sizes as width grows. A preactivation is a layer's output before its nonlinearity; an activation is the value after it. SP satisfies goal 1 at initialization, which is why it looks fine. The trouble starts after the first update.

Everything hinges on one fact about a matrix $A$ times a vector $v$, both with entries of size about 1:

- If $A$ has independent random entries (like a freshly initialized weight), each entry of $Av$ is a sum of $n$ terms with random signs, so it has size about $\sqrt{n}$ (central limit theorem).
- If $A$ is an outer product built from $v$ itself, it behaves differently. An outer product $u\,v^\top$ is the matrix whose entry $(i, j)$ is $u_i v_j$. A gradient update is one: for a layer $y = Wx$, the gradient of the loss with respect to $W$ is the outer product of the gradient with respect to $y$ and the input $x$. So an update $\Delta W = u\,v^\top$ is computed from the very input it will multiply, and each entry of $Av$ is $u_i (v^\top v)$, and $v^\top v$ is a sum of $n$ positive terms of size 1, so it is about $n$ (law of large numbers).

**Animation: Entry size of Av: random A versus update-like A**
1. We measure the mean absolute entry of Av at four widths (one random draw each, computed with NumPy). First, the reference columns.
2. Random A: entries are 6.2, 13.9, 25.3, 52.3. Each is about 0.8 x sqrt(n) (0.8 is the mean absolute value of a unit Gaussian). Growth is like sqrt(n).
3. Update-like A = u v^T: entries are 44.3, 232.1, 797.3, 3393.2, about 0.8 x n. Growth is like n, so an update needs a 1/n factor where an init needs only 1/sqrt(n).

This explains why one rule cannot serve both initialization and updates. Initialization with variance $1/\text{fan\_in}$ (standard deviation $1/\sqrt{n}$) cancels the $\sqrt{n}$ growth of random weights. But an update $\Delta W$ is aligned with the activations it multiplies, so $\Delta W\,x$ grows like $n$ times the entry size of $\Delta W$.

Adam makes this concrete. Adam divides each gradient entry by its own running scale (the square root of a running average of that entry's squared gradients), so every entry of $\Delta W$ is roughly $\pm\eta$, where $\eta$ is the learning rate, no matter how wide the layer is. Then the entries of $\Delta W\,x$ are about $\eta n$. To keep them $\Theta(1)$, a hidden layer's Adam learning rate must scale like $1/\text{fan\_in}$.

The paper's smallest example shows SP failing. Take a linear network with scalar input and output, $f(x) = V^\top U x$, with $U, V \in \mathbb{R}^n$. In SP, each coordinate $U_i \sim \mathcal{N}(0,1)$ and each $V_i \sim \mathcal{N}(0,1/n)$, so $f$ is order 1 at init. One SGD step with learning rate 1 gives $V' = V + \theta U$ and $U' = U + \theta V$ for some order-1 scalar $\theta$ that depends on the data and loss. Here is why: the gradient of $f$ with respect to $V$ is $xU$ and with respect to $U$ is $xV$, so each vector moves along the other one, and $\theta = -x\,L'(f)$, where $L'(f)$ is the slope of the loss at the current output. Multiplying out $(V + \theta U)^\top (U + \theta V)\,x$ gives four terms:

$$
f'(x) = (V^\top U + \theta\, U^\top U + \theta\, V^\top V + \theta^2\, U^\top V)\,x
$$
*Equation 5 of Tensor Programs V. The term $\theta U^\top U$ is a sum of n squares, so it grows like n.*

**Predict:** Now switch to muP for this network: $V_i \sim \mathcal{N}(0, 1/n^2)$, learning rate $1/n$ for $V$ and $n$ for $U$. After one step $f'/x = V^\top U + \theta n^{-1} U^\top U + \theta n V^\top V + \theta^2 U^\top V$. With $\theta = 1$, what value does it approach as $n$ grows?

*Answer:* About **2**. The learning rates give $V' = V + \theta U/n$ and $U' = U + n\theta V$, and multiplying out as before gives those four terms. $n^{-1} U^\top U \approx 1$ and $n V^\top V \approx n \cdot n \cdot (1/n^2) = 1$, while $V^\top U$ and $U^\top V$ shrink toward 0. The simulation in the next figure gives 1.97, 1.98, 2.00, 2.00 at widths 64 to 4096. Both layers moved by an order-1 amount, and nothing blew up. These are SGD rates: $U$ is an input weight and $V$ an output weight, and lesson 4's SGD row gives them learning rates fan_out $= n$ and $1/\text{fan\_in} = 1/n$; lesson 5 derives both.

**Animation: Output of f(x) = V^T U x before and after one SGD step**
1. SP at init: mean |f/x| over 200 seeds is about 0.8 at every width. Initialization looks healthy. (The bar scale resets in each scene.)
2. SP after one step with theta = 1: f/x averages 63.8, 256.1, 1019.6, 4089.2. That is about n + 1, because theta U^T U grows like n. Wider is worse.
3. muP at init: |f/x| is 0.10, 0.053, 0.025, 0.012. It shrinks like 1/sqrt(n) because V has variance 1/n^2. This is expected and harmless.
4. muP after one step: f/x is 1.97, 1.98, 2.00, 2.00. Both U and V contributed an order-1 change, and the result is the same at every width.

The same imbalance appears in real Transformers trained with Adam. The paper's Figure 5 tracks how far values move from their initial values over 4 Adam steps. Logits are raw scores before a softmax: the output logits score each vocabulary token, and the attention logits are the query-key dot products inside attention. In SP, both change by amounts that grow with width, while the word embeddings change by a width-independent amount.

So shrinking the global learning rate to tame the logits makes the embeddings effectively stop learning in wide models. Some layers update too fast, others too slow, and no single learning rate fixes both. muP gives each layer type its own width scaling so that all hidden activations update at the same speed.

> **warn:** Common misconception: "SP is broken only because the learning rate is too large for big models." Lowering it uniformly fixes the exploding layers but freezes others, such as the input embeddings. The issue is the *relative* scaling between layers.

> **key:** Random weights times activations grow like sqrt(n); updates times activations grow like n, because updates are correlated with the activations they act on. muP sets each layer's init and learning rate so that both effects stay order 1.

**Quiz:** You train a hidden d x d layer with Adam. You widen d from 1024 to 4096 and want the per-coordinate change of $\Delta W\,x$ after one step to stay the same. What should the layer's learning rate do?
A. Stay the same, because Adam already normalizes gradients
B. Be divided by 4, the width ratio
C. Be divided by 2, the square root of the width ratio
D. Be multiplied by 4

*Answer:* B. Be divided by 4, the width ratio. Adam makes each entry of $\Delta W$ about $\pm\eta$ regardless of width, and $\Delta W$ is aligned with $x$, so $\Delta W\,x$ entries scale like $\eta \cdot \text{fan\_in}$. Keeping them fixed when fan_in grows 4x means dividing $\eta$ by 4. The square-root rule would be right for random, uncorrelated matrices, not for updates.

**Quiz:** In the SP perceptron $f = V^\top U x$, which term in $f'$ is responsible for the blow-up after one step?
A. $V^\top U$, the initial output
B. $\theta\, V^\top V$
C. $\theta^2\, U^\top V$
D. $\theta\, U^\top U$

*Answer:* D. $\theta\, U^\top U$. $U$ has unit-variance entries, so $U^\top U$ is a sum of n squares of size 1, about n. $V^\top V$ is about 1 because V has variance 1/n, and the cross terms average out. The blow-up comes from the output layer's update $\theta U$, whose entries are order 1 while V was initialized at order $1/\sqrt{n}$. The input-side update $\theta V$ is tiny, which is the paper's point that SP's input layer learns too slowly.

## Lesson 3: Why 'maximal': kernel, mean-field and feature-learning limits

Lesson 2 stopped the SP perceptron from blowing up by changing its init and learning rates. That is not the only way to stop a blow-up. The cheapest fix is to shrink SP's learning rate like $1/n$: nothing explodes any more, but, as this lesson shows, the hidden features then stop moving as the network gets wider.

Tensor Programs IV (Yang and Hu, 2020), the paper that defined muP, maps out every such choice and shows that they fall into two families. The name "maximal update" only makes sense against that map.

The paper writes each weight matrix of a width-$n$ network with three exponents, an **abc-parametrization**. The weight the network uses is a fixed multiplier $n^{-a}$ times a trainable matrix $w$; $w$ starts with independent entries of variance $n^{-2b}$; and the SGD learning rate is $\eta\,n^{-c}$ with $\eta$ independent of width. Each layer gets its own $a$ and $b$; $c$ is shared.

Multipliers and learning rates trade off: raising $a$ by $\theta$, lowering $b$ by $\theta$ and lowering $c$ by $2\theta$ leaves training exactly unchanged (the paper's Eq. 5). That is why muP can be written with multipliers (Tensor Programs IV) or without them (Tensor Programs V, Table 3, used in this course).

$$
W^l = n^{-a_l}\,w^l, \qquad w^l_{ij} \sim \mathcal{N}(0,\, n^{-2b_l}), \qquad \text{SGD LR} = \eta\, n^{-c}
$$
*The abc-parametrization of an MLP (Tensor Programs IV, Section 3.2). SP: all a = 0, b = 0 for the first layer and 1/2 after, c = 0. The NTK parametrization: b = 0, a = 1/2 after the first layer, c = 0.*

Two requirements cut this space down. **Stable**: (pre)activations are order 1 at init and neither they nor the output blow up during training. **Nontrivial**: the function actually changes during training. The paper proves that the stable, nontrivial choices form a polyhedron (a region bounded by flat faces, cut out by linear inequalities on the exponents) and then proves the **Dynamical Dichotomy**: as $n \to \infty$, every one of them ends up in exactly one of two regimes.

- **Kernel regime**: training reduces to *kernel gradient descent* in function space. A kernel is a fixed similarity score between pairs of inputs; the output at each input moves by a fixed kernel-weighted sum of the errors, the way a kernel regression model learns. The hidden features stay at their random initial values.
- **Feature-learning regime**: the last hidden layer's features change by order 1.

The best-known kernel limit is the **neural tangent kernel** (NTK) of Jacot, Gabriel and Hongler (2018). In the NTK parametrization, each layer's output is divided by the square root of its fan_in in the forward pass and every layer uses the same order-1 learning rate. As width grows, the kernel formed by the network's parameter gradients converges to a fixed kernel and stays constant during training, so training is kernel gradient descent with that one kernel. The weights move so little that the network stays close to its linearization around the initial weights, which Chizat and Bach called *lazy training*: the model fits the data without its features adapting.

**Predict:** Lesson 2's perceptron in the NTK parametrization is $U_i \sim \mathcal{N}(0,1)$, $V_i \sim \mathcal{N}(0, 1/n)$, learning rate 1 for $U$ and $1/n$ for $V$. After one step with $\theta = 1$, how much does each coordinate of the hidden feature $h = Ux$ move at width 4096, compared with width 64?

*Answer:* It moves 8 times less. The step is $\Delta U = \theta V$, and $V$'s coordinates have size $1/\sqrt{n}$, so $|\Delta h_i| \approx 0.8/\sqrt{n}$: 0.0987 at $n = 64$ and 0.0125 at $n = 4096$ in our simulation (next figure). The output still changes by about 2 at every width, so the network learns, but only by reweighting features that are frozen in place as width grows.

**Animation: Perceptron after one SGD step: feature change and output**
1. NTK parametrization, mean |change| of each hidden coordinate h_i: 0.099, 0.050, 0.025, 0.0125. It halves every time width grows 4x, like 1/sqrt(n). (NumPy, 200 seeds, x = 1, theta = 1. The bar scale resets per scene.)
2. NTK output after the step, f'/x: 1.77, 1.91, 2.07, 1.99. The function does change by order 1, so this parametrization is stable and nontrivial, but kernel-like.
3. muP (V variance 1/n^2, learning rate n for U and 1/n for V): each h_i moves by 0.80 at every width. The features keep learning no matter how wide the model is.
4. muP output after the step: 2.00, 2.00, 2.01, 2.00, the same order-1 change as NTK. SP with learning rate 1 moved h_i about as little as NTK (0.100 down to 0.0125) and its output blew up to n + 1 (lesson 2).

Why does this matter? Pretraining exists to learn features. Tensor Programs IV shows that in any kernel-regime limit, pretraining is useless for transfer: if you keep the features and train a new linear classifier on them, you get what you would have got from the random features at init. In its Word2Vec (word embeddings) and Omniglot few-shot (classifying new characters from a handful of examples) experiments, the feature-learning limit beat NTK baselines.

SP itself sits in this picture too. With an order-1 learning rate it is unstable as width grows; to stay stable its learning rate must shrink like $1/n$, and then, in the infinite-width limit, it is in the kernel regime (the paper's Table 1 lists SP's minimal stable $c$ as 1).

So what is maximal? The paper says a weight matrix is **updated maximally** if its accumulated update, applied to that layer's input, $\Delta W\,x$, has order-1 coordinates: a larger update blows up with width, a smaller one vanishes. In muP every hidden layer is updated maximally (Proposition 5.3), and the output layer is both updated and initialized at the largest scale stability allows.

muP is the parametrization in which every layer learns as much as it can without blowing up. For a network with one hidden layer it is the **mean-field** parametrization, studied earlier as a different infinite-width limit; muP extends it to any depth.

**Animation: The space of abc-parametrizations (simplified)**
1. Some exponent choices blow up as width grows, others never change the function. SP with a width-independent learning rate is in the first group.
2. Stable and nontrivial choices form a region. The Dynamical Dichotomy splits it: everything inside is in the kernel regime.
3. Shrinking SP's learning rate like 1/n makes it stable, but it lands in the kernel regime next to the NTK parametrization: features freeze as width grows.
4. Only part of the region's boundary learns features. muP is a vertex of it where every layer is updated maximally; with one hidden layer it is the mean-field parametrization.

> **warn:** The dichotomy is about the limit as width goes to infinity. A finite SP network does learn features (the paper says so explicitly). The problem is the trend: as you widen an SP model at a stable learning rate, its feature learning fades, and the optimum HPs move. muP keeps feature learning the same at every width, which is why its HPs transfer.

> **key:** Every stable parametrization is, at large width, either a kernel machine with frozen features or a feature learner. muP is the feature learner in which every layer moves as much as stability allows: that is what "maximal update" means.

**Quiz:** A parametrization keeps activations and outputs bounded at every width, and the function changes during training, but the per-coordinate change of the hidden features shrinks like $1/\sqrt{n}$. Which regime is it in?
A. The feature-learning regime, because the output still changes
B. The kernel regime: as width grows it trains like a fixed-feature kernel machine
C. Unstable, because something shrinks with width
D. Trivial, because nothing changes

*Answer:* B. The kernel regime: as width grows it trains like a fixed-feature kernel machine. A changing output with features that freeze in the limit is the signature of the kernel regime, as in the NTK parametrization. It is stable (nothing grows) and nontrivial (the function moves), so by the Dynamical Dichotomy it cannot also be feature learning.

**Quiz:** Your SP model diverges at width 8192 with the LR tuned at width 512. A colleague proposes dividing the LR by 16, the width ratio, for every layer. What does Tensor Programs IV predict?
A. It is exactly muP
B. It stays unstable
C. It becomes stable, but as width keeps growing it drifts into the kernel regime, where features stop learning
D. It turns the model into the mean-field parametrization

*Answer:* C. It becomes stable, but as width keeps growing it drifts into the kernel regime, where features stop learning. SP with a learning rate of order 1/n is stable but in the kernel regime (Table 1 of the paper). muP differs layer by layer: hidden and input weights get different scalings, and the output layer is initialized smaller, so every layer keeps learning features.

## Lesson 4: The muP rules, layer by layer

To apply muP you first sort every dimension into **infinite** (grows with width: the model width `d_model`, the hidden size `d_ffn` of each block's feed-forward MLP, the size `d_head` of each attention head, and the number of heads `n_head`) or **finite** (fixed: vocabulary size, context length, input pixels). Then sort every parameter tensor by how many infinite dimensions it has:

- **Matrix-like** (two infinite dims): hidden weights such as attention's query, key, value and output projections (Q, K, V, O; this V is not lesson 2's vector) and the MLP matrices.
- **Vector-like** (one infinite dim): input weights such as the token embedding, output weights such as the unembedding (the matrix that turns the last hidden vector into one logit per vocabulary token), all biases, and LayerNorm gains (the learned per-coordinate scale of each LayerNorm).
- **Scalar-like** (none): hold their init, multiplier and learning rate constant with width.

Tensor Programs V, Table 3, gives the rules for SGD and for Adam (SP in parentheses where it differs). Recall that fan_in is the input dimension of the weight; for a bias it is 1.

$$
\begin{array}{l|c|c|c} & \text{input wts, biases} & \text{output wts} & \text{hidden wts} \\ \hline \text{init var} & 1/\text{fan\_in} & 1/\text{fan\_in}^2\ (1/\text{fan\_in}) & 1/\text{fan\_in} \\ \text{SGD LR} & \text{fan\_out}\ (1) & 1/\text{fan\_in}\ (1) & 1 \\ \text{Adam LR} & \eta & \eta/\text{fan\_in}\ (\eta) & \eta/\text{fan\_in}\ (\eta) \end{array}
$$
*Width scaling only; in practice each entry gets a tunable constant. The SGD row is the one lesson 2's perceptron used: U is an input weight (LR fan_out = n) and V an output weight (LR 1/fan_in = 1/n). Under SGD, hidden weights keep a constant LR.*

In words: input weights and biases keep SP's init, variance 1/fan_in. Hidden weights keep SP's init too, but their Adam learning rate becomes $\eta$ divided by fan_in: lesson 2's $1/n$ update factor. Output weights change both: init variance 1/fan_in squared instead of 1/fan_in, and Adam learning rate $\eta$/fan_in instead of $\eta$.

Why must the output start smaller? Training moves the last hidden vector $x$ by order-1 amounts per coordinate, in a direction correlated with the output weights $w$, because the gradient that reaches $x$ is computed through $w$. So $w^\top \Delta x$ is a sum of $n$ aligned terms, about $n$ times $w$'s entry size (Tensor Programs IV, Section 5.1). With SP's entries of size $1/\sqrt{n}$ that is $\sqrt{n}$ and blows up; entries of size $1/n$ (variance $1/n^2$) keep it order 1. The random output at init then shrinks like $1/\sqrt{n}$, which is harmless (lesson 2's muP bars).

Two more rules complete muP for Transformers.

1. **Attention uses $q^\top k / d$ instead of $q^\top k/\sqrt{d}$**, where $q$ and $k$ are one head's query and key vectors and $d$ is the head dimension. At init q and k are independent, so $q^\top k$ grows like $\sqrt{d}$. During training they become correlated, so by the law of large numbers $q^\top k$ grows like $d$. If a model family grows width by adding heads and keeps $d$ fixed, $1/d$ and $1/\sqrt{d}$ differ only by a constant factor, so this rule matters only when the head dimension itself grows.
2. **Output weights can use an equivalent form** (the paper's Table 8): init variance constant, a forward multiplier of $1/\text{fan\_in}$ on the logits, and a constant Adam LR. This lets the output layer share weights with the input embedding, and it is what the `mup` package implements as `MuReadout`.

**Predict:** Give $q$ and $k$ coordinates of size 1 and give $k$ a correlation of 0.5 with $q$: $k = 0.5\,q + \sqrt{0.75}\,z$ with $z$ independent. As the head dimension $d$ grows from 64 to 4096, what happens to $q^\top k/\sqrt{d}$, the SP attention logit?

*Answer:* It grows like $\sqrt{d}$: about 4, 8, 16, 32 (next figure). The aligned half contributes $0.5\,q^\top q \approx 0.5d$, a law-of-large-numbers sum, so dividing by $\sqrt{d}$ leaves $0.5\sqrt{d}$. Dividing by $d$ gives 0.50 at every size. For independent $q$ and $k$, $q^\top k$ is a random-sign sum of size about $0.8\sqrt{d}$, which is what $1/\sqrt{d}$ was designed for.

**Animation: Attention logit size: independent versus aligned q and k**
1. Mean |q.k| over 2000 random draws per size (NumPy), for independent q and k, and for k = 0.5 q + sqrt(0.75) z.
2. Independent: 6.4, 12.8, 25.6, 52.3, about 0.8 sqrt(d). Dividing by sqrt(d) gives about 0.80 at every size (0.82 at 4096): the init-time rule works.
3. Aligned: 32.2, 128.3, 511.8, 2047, about 0.5 d. Dividing by sqrt(d) still leaves 4.0, 8.0, 16.0, 32.0, growing like sqrt(d).
4. Dividing aligned q.k by d gives 0.50 at every size. Training makes q and k aligned, so muP uses 1/d.

In practice you choose a **base width** $n_0$ (often the proxy's width) and scale by the width multiplier $m = n/n_0$. At $n = n_0$ every width factor is 1, so init, multipliers and learning rates match an SP model (only the attention scale differs, see below). As $n$ grows: hidden-weight init variance is divided by $m$, hidden-weight Adam LR is divided by $m$, the output logits are multiplied by $1/m$, and the embedding and other vector-like parameters keep their learning rate. The `mup` README writes the attention scale as `8/d` so it equals $1/\sqrt{d}$ at the common head size $d = 64$ (8/64 = 0.125).

**Animation: Which rule applies to which Transformer parameter**
1. Classify first. Q, K, V, O and the MLP matrices map width to width: matrix-like. Embedding, unembedding, LayerNorm gains and biases have one width dimension: vector-like.
2. Adam learning rates for a proxy of width 256 tuned to eta = 6e-3, scaled to width 4096 (m = 16). Only matrix-like weights get eta/m = 3.75e-4; the unembedding uses the Table 8 form (constant LR, logits x 1/m).
3. Init: hidden weights get variance divided by m, so std 0.08 / sqrt(16) = 0.02. The embedding keeps std 0.08. The unembedding output is multiplied by 1/m = 0.0625 in the forward pass.
4. Attention: logits use q.k / d instead of q.k / sqrt(d). With d_head = 128 that is a scale of 0.0078 instead of 0.088.
5. Optional but recommended (Appendix D.2): zero-init the unembedding and the query projection, so the proxy and the target start from the same function (output 0, attention logits 0).

The worked example below reuses three numbers from Cerebras-GPT, a 2023 family of open GPT-style language models from the chip maker Cerebras: learning rate $\eta = 6\times10^{-3}$, init standard deviation $\sigma = 0.08$, and embedding multiplier $m_{emb} = 10$, a constant that multiplies the embedding layer's output. The proxy also used weight decay 0.1, the factor in AdamW's per-step shrink of each weight by learning rate times weight decay.

**Animation: Worked example: from a 256-wide proxy to a 4096-wide target**
1. These three values are the ones Cerebras-GPT found with a random search on its 40M-parameter muP proxy (d_model 256). We reuse them as inputs.
2. The width multiplier is the only new number the target needs: 4096 / 256 = 16.
3. Matrix-like weights: Adam LR 6e-3 / 16 = 3.75e-4 and init std 0.08 / 4 = 0.02 (variance divided by 16).
4. Output logits are multiplied by 1/16. Embeddings keep the tuned LR and std, and m_emb still multiplies the embedding output unchanged.
5. Attention scale 1/128 = 0.0078125 (SP would use 1/sqrt(128) = 0.0884).
6. MuAdamW's default (decoupled_wd=False) assumes the shrink is lr x wd, as in PyTorch AdamW, so it multiplies hidden wd by m to cancel the 1/m on lr: 3.75e-4 x 1.6 = 6e-3 x 0.1 = 6e-4.

**Predict:** Same tuned values, but now the target is 8192 wide. What is the hidden-weight Adam LR, and what happens to the embedding LR?

*Answer:* $m = 8192/256 = 32$, so the hidden LR is $6\times10^{-3}/32 = 1.875\times10^{-4}$, the hidden init std is $0.08/\sqrt{32} \approx 0.0141$, and the logit multiplier is $1/32$. The embedding LR stays $6\times10^{-3}$: vector-like parameters do not get the $1/m$ factor under Adam in this formulation.

> **tip:** Zero-initializing the output layer and the query projection (Appendix D.2) removes a width-dependent mismatch at init: a muP network starts close to a random function whose variance shrinks with width, so a narrow proxy starts from a noisier function than the wide target. Starting both at zero output lines them up.

> **warn:** Every piece is needed. Keeping $1/\sqrt{d}$ attention, using plain `torch.optim.Adam` instead of `MuAdam`, or forgetting to scale `d_ffn` along with `d_model` silently breaks transfer while the model still trains. Lesson 7 shows how to catch this.

**Quiz:** Which of these is a vector-like parameter in a Transformer whose width is d_model?
A. A LayerNorm gain vector of length d_model
B. The query projection W_q (d_model x d_model)
C. The MLP up-projection (d_model x 4 d_model)
D. A scalar temperature applied to the logits

*Answer:* A. A LayerNorm gain vector of length d_model. A LayerNorm gain has exactly one dimension that grows with width, so it is vector-like and keeps a constant Adam LR. W_q and the MLP matrices have two infinite dimensions (matrix-like). A scalar has none, so it is scalar-like and held constant.

**Quiz:** Your model ties the input embedding and output unembedding weights. Which muP formulation from the paper fits best?
A. Table 3, because it is the main table
B. Neither; muP cannot be used with tied embeddings
C. Table 8, which gives input and output weights the same init and LR scaling and puts a 1/fan_in multiplier on the logits
D. SP with a smaller global learning rate

*Answer:* C. Table 8, which gives input and output weights the same init and LR scaling and puts a 1/fan_in multiplier on the logits. Table 3 initializes output weights with variance $1/\text{fan\_in}^2$ but input weights with $1/\text{fan\_in}$, which conflicts if they are the same tensor. Table 8 is an equivalent formulation where all vector-like parameters share one rule and the width factor moves into a forward multiplier, so tying works. `MuSharedReadout` implements this.

## Lesson 5: Deriving the rules from one condition, and muP by hand

Lesson 4's table is easy to apply and hard to extend: a new layer type or a new optimizer is not in it. Yang, Simon and Bernstein (2023) showed that the whole table follows from one condition on matrix sizes, using only linear algebra. This lesson derives every row with it, then implements muP in plain PyTorch without the `mup` package.

The condition uses the **spectral norm** $\|A\|_*$ of a matrix: the most it can stretch any vector, the largest ratio of output length to input length. A tiny example: $\mathrm{diag}(3, 1)$ stretches $(1, 0)$ to length 3 and $(0, 1)$ to length 1, so its spectral norm is 3.

$$
\|W\|_* = \Theta\!\left(\sqrt{\tfrac{\text{fan\_out}}{\text{fan\_in}}}\right) \quad\text{and}\quad \|\Delta W\|_* = \Theta\!\left(\sqrt{\tfrac{\text{fan\_out}}{\text{fan\_in}}}\right)
$$
*The spectral scaling condition (Condition 1 of Yang, Simon and Bernstein), for every weight matrix and every update to it.*

Where it comes from: lesson 2's goal is order-1 coordinates everywhere. An input with fan_in coordinates of size 1 has length $\sqrt{\text{fan\_in}}$; the output should have fan_out coordinates of size 1, so length $\sqrt{\text{fan\_out}}$. A matrix that stretches its input by its full spectral norm must therefore have spectral norm about the ratio, and so must each update, which has to move the output by an order-1 amount per coordinate.

The paper justifies "stretches by its full spectral norm" with two facts. A random init with fan_out at least fan_in stretches every input by about its spectral norm. And a gradient update is an outer product built from the input, $\Delta W = -\eta\, g\, x^\top$, so it is exactly aligned with $x$: $\|\Delta W x\| = \|\Delta W\|_*\,\|x\|$. That alignment is lesson 2's "grows like $n$" fact, stated in norms.

To turn the condition into init scales and learning rates you need the norm of two kinds of matrices.

- A fan_out x fan_in matrix with independent entries of standard deviation $\sigma$ has spectral norm about $\sigma(\sqrt{\text{fan\_in}} + \sqrt{\text{fan\_out}})$, a standard random-matrix result. For a 4096 x 4096 standard Gaussian matrix, NumPy gives 127.5 against the predicted 128.
- An Adam update has entries of size about $\eta$ (lesson 2), and it has very low rank: the paper finds that gradient updates of its CIFAR-10 MLPs have stable rank (a soft count of the large singular values) below 10 even at large batch, and Adam's entrywise processing keeps its size within a constant factor. So its spectral norm is within a small factor of its Frobenius norm (the square root of the sum of squared entries): about $\eta\sqrt{\text{fan\_in}\cdot\text{fan\_out}}$. A 4096 x 4096 rank-one matrix of signs has spectral norm exactly 4096.

Set each equal to $\sqrt{\text{fan\_out}/\text{fan\_in}}$ and solve. The Adam case gives $\eta = 1/\text{fan\_in}$ for every layer.

**Animation: Deriving Table 3 from the spectral condition**
1. The goal for a layer's spectral norm is the square root of fan_out / fan_in. Everything else is solving for it.
2. Init: a Gaussian matrix has spectral norm about std x (sqrt(fan_in) + sqrt(fan_out)), so divide the goal by that.
3. Adam: entries of size lr in a near rank-one matrix give spectral norm lr x sqrt(fan_in x fan_out). Solving gives lr = 1 / fan_in.
4. Width 256, input dim 32, 10 outputs. Hidden Adam LR is 1/256 = 0.00391; output LR is the same 1/fan_in; input LR 1/32 does not depend on width.
5. Width 4096 (16x): hidden and output Adam LR fall 16x, input LR stays. Hidden init variance falls 16x (1/fan_in); output variance falls 196x, heading to 16^2 = 256x as width grows (1/fan_in squared, Table 3); input std barely moves.
6. SGD gives a different row: lr = fan_out / fan_in. Input LR grows like n (128 = 4096/32), hidden stays 1, output shrinks like 1/n. These are lesson 2's perceptron rates: n for U, 1/n for V.

The SGD row comes from the gradient instead of the update. For a near rank-one gradient, a first-order Taylor expansion of the loss gives a gradient of spectral norm about $\sqrt{\text{fan\_in}/\text{fan\_out}}$ (the paper's Eq. 20). SGD's update is $\eta$ times the gradient, so reaching the target needs $\eta = \text{fan\_out}/\text{fan\_in}$, the paper's Parametrization 1.

The same condition also says what SP gets wrong. SP's init std $1/\sqrt{\text{fan\_in}}$ is larger than the condition allows whenever fan_out is smaller than fan_in, which is the output layer of any wide network: once training aligns the last hidden layer with that matrix, the output blows up (Section 5.2 of the paper).

**Quiz:** You add a new input layer: a learned embedding whose fan_in is the vocabulary size $V$ (finite) and whose fan_out is $d_{model}$ (grows with width). You train with Adam. How should its learning rate scale as $d_{model}$ grows?
A. Like $1/d_{model}$, as for hidden weights
B. Like $1/\sqrt{d_{model}}$
C. Constant in width: Adam LR is $1/\text{fan\_in} = 1/V$, and $V$ does not grow
D. Like $d_{model}$, as SGD would

*Answer:* C. Constant in width: Adam LR is $1/\text{fan\_in} = 1/V$, and $V$ does not grow. With Adam the spectral condition gives $\eta \propto 1/\text{fan\_in}$ for every layer. The fan_in here is the vocabulary, which is finite, so the LR is constant in width, matching the input-weights column of Table 3. (For one-hot inputs the paper also replaces the input length $\sqrt{V}$ by 1, which changes constants, not the width scaling.) Under SGD the answer would instead grow like fan_out.

You do not need the `mup` package. The EleutherAI and Cerebras practitioner's guide (2024) notes that complex training codebases such as Megatron-LM (NVIDIA's) and GPT-NeoX (EleutherAI's) make the package hard to adopt, and that targeted edits to an existing model were simple. Those edits, for a Transformer trained with Adam:

1. Hidden weights: init variance divided by $m$ = width / base width, Adam LR divided by $m$. At large width, also check that Adam's $\epsilon$ stays far below $\sqrt{v}$; if it does not, scale it down with width.
2. Embedding, unembedding, biases, LayerNorm gains: unchanged init and LR (the Table 8 form, so embeddings can be tied).
3. Logits multiplied by $1/m$ in the forward pass.
4. Attention logits scaled by $1/d_{head}$, written $\sqrt{d_{head,0}}/d_{head}$ so the base model is unchanged.

The code below does exactly this for a small GPT.

```
def is_hidden(name, p):          # matrix-like: both dims grow with width
    return p.ndim == 2 and not name.startswith(("emb", "unemb"))

def init_(model, sigma):
    for name, p in model.named_parameters():
        if p.ndim == 2:          # emb, unemb: std sigma; hidden: std sigma / sqrt(m)
            std = sigma / math.sqrt(model.m) if is_hidden(name, p) else sigma
            nn.init.normal_(p, 0.0, std)
        elif name.endswith("bias"):
            nn.init.zeros_(p)    # LayerNorm gains keep their default 1

def param_groups(model, lr, wd):
    hid = [p for n, p in model.named_parameters() if is_hidden(n, p)]
    vec = [p for n, p in model.named_parameters() if not is_hidden(n, p)]
    return [{"params": hid, "lr": lr / model.m, "weight_decay": wd * model.m},
            {"params": vec, "lr": lr, "weight_decay": wd}]

# inside GPT.__init__ and GPT.forward:
s.m = width / base if mup else 1.0
scale = math.sqrt(dh0) / dh if mup else 1 / math.sqrt(dh)  # 1/d_head, = SP at base
x = s.m_emb * s.emb(idx)
...
return s.unemb(s.ln_f(x)) / s.m                              # output multiplier 1/m
```
*The muP-specific parts of our small pre-LN GPT (LayerNorm on each block's input, inside the residual branch) (full script: 2 blocks, 4 heads, AdamW). Everything else is ordinary PyTorch. With mup=False the same code is an SP model with one LR and a fixed init std.*

**Animation: Lesson 4's Cerebras-GPT numbers in the hand-written version**
1. Build the 4096-wide target on PyTorch's meta device: parameters have shapes but no storage, enough to form groups for a model too big to fit in memory.
2. Cerebras-GPT's proxy values: eta = 6e-3, weight decay 0.1, base width 256. The hidden group gets 3.75e-4 and weight decay 1.6, as in lesson 4; the vector group keeps 6e-3.
3. Hidden init std 0.08 / 4 = 0.02 and logits x 1/16, as in lesson 4. This model has 4 heads, so d_head = 1024 against 64 at the base, and the attention scale is sqrt(64)/1024 = 1/128.
4. Schedules must be relative. LambdaLR multiplies each group's own initial LR by the factor, so for the first warmup step both groups run at 1/100 and their 16x ratio survives.

**Animation: Coord check of the hand-written GPT after 4 AdamW steps**
1. Our run (CPU, base width 64, random tokens, AdamW lr 0.01, 3 seeds). SP is the same code with mup=False, the GPT-style setup: init std fixed at 0.08 (not 1/fan_in), so its stream is already 0.63 to 12.3 at init. Mean |residual stream| after 4 steps: 1.2, 3.1, 11.9, 50.8, 264.1.
2. muP version, same quantity: 1.22, 1.17, 1.10, 1.01, 1.00. Flat across a 16x width range, so the hand-written rules are right. (The bar scale resets per scene.)
3. muP logits: 0.51, 0.35, 0.25, 0.18, 0.13 at init, shrinking like 1/sqrt(width) as lesson 7 says they should. After 4 steps they are 0.69, 0.64, 0.60, 0.57, 0.55 (shown).

> **warn:** Three bugs the coord check catches in hand-written muP: forgetting that the fused QKV matrix (3d x d) and the MLP matrices are hidden weights; putting the unembedding in the hidden group while also dividing its logits by $m$ (double scaling); and a scheduler that assigns absolute LRs. With PyTorch's AdamW the shrink per step is lr x wd, so dividing the hidden LR by $m$ without multiplying wd by $m$ silently weakens weight decay in wide models (lesson 9).

> **key:** One rule generates muP: every weight and every update should have spectral norm about the square root of fan_out over fan_in. For Adam that means learning rate 1/fan_in for every layer; for SGD, fan_out/fan_in. An optimizer whose update has a known spectral norm gets its rule from the same equation: Muon orthogonalizes each update so its singular values are near 1, which is why Muon implementations scale its learning rate by a shape factor such as the square root of fan_out over fan_in (see the Muon, Shampoo and SOAP course).

**Quiz:** A colleague's hand-written muP uses `{'params': hidden, 'lr': lr / m}` for hidden weights and computes logits as `self.unemb(h) / m`, but initializes the unembedding with std $\sigma/\sqrt{m}$ and puts it in the hidden group. What does the coord check show?
A. Flat curves, because the 1/m factors cancel
B. Exploding hidden activations
C. Nothing; the unembedding has no width dimension
D. Logits whose updates shrink with width, because the output layer is scaled down twice: by the forward multiplier and again by the hidden-group LR

*Answer:* D. Logits whose updates shrink with width, because the output layer is scaled down twice: by the forward multiplier and again by the hidden-group LR. Table 8 puts the width factor for output weights in the forward multiplier and keeps their LR and init constant. Also dividing the LR by $m$ makes the unembedding's updates, and so the logit changes, shrink like $1/m$: the output layer stops learning at large width.

## Lesson 6: muTransfer in practice: what transfers and what it saved

Not every HP should transfer. The paper sorts them into three groups (its Table 1):

- **Transferable**: optimization HPs (learning rate, momentum, Adam betas, LR schedule), initialization scales and parameter multipliers, including per-layer versions.
- **Not transferable**: regularization HPs such as dropout and weight decay. How much regularization you need depends on model size and data size together, and muP only accounts for model size.
- **Transferred across**: width (with theory behind it), plus depth, batch size, training time and sequence length (validated empirically on Transformers only).

Transfer has caveats. In the paper's Transformer experiments, HPs transferred once the proxy met some minimums (examples given: width 256, depth 4, batch size 32, sequence length 128, 5000 training steps) and the target stayed in a reasonable range. Depth transfer worked only for pre-LayerNorm Transformers (LayerNorm applied to each block's input, inside the residual branch, rather than after the residual addition; the paper gives no reason, and lesson 8 shows the setting the depth rules assume), and the best init std did not transfer well across depth, so the authors fixed it while tuning other HPs. The exact optimum can shift slightly with scale, but the loss cost of that shift was much smaller than in SP.

**BERT.** The authors tuned a roughly 13M-parameter proxy (shrunk in width and depth) by sampling 256 HP combinations and trained each for $10^5$ steps. The total tuning compute was about the same as one full BERT-large pretraining. One proxy served both BERT-base and BERT-large (about 110M and 340M parameters). The baseline is Megatron BERT, NVIDIA's pre-LayerNorm BERT implementation, with its published HPs. Models were also fine-tuned on MNLI (Multi-Genre Natural Language Inference), where the model reads two sentences and decides whether the first implies, contradicts or is neutral to the second; it reports accuracy on a matched set (same genres as training) and a mismatched set. Naive transfer (the same HPs in SP) diverged for both.

**Animation: BERT pretraining test loss (lower is better)**
1. BERT-base: muTransfer from the 13M proxy reached test loss 1.970 against 1.995 for the published Megatron HPs (Table 6).
2. BERT-large: 1.683 against 1.731, with MNLI 87.0/86.5 vs 86.3/86.2. No HP was ever tuned on BERT-large itself.

**GPT-3 6.7B.** The target had 32 blocks of width 4096. The proxy kept the depth and shrank width to 256, about 40M parameters, which the paper describes as 168 times smaller. A random search on the proxy tuned learning rate, init scale, attention and output temperatures (constant multipliers on the attention logits and the output logits), and embedding multipliers. Tuning cost was 7% of the pretraining cost. The resulting model beat the published 6.7B GPT-3 and was comparable to the 13B model on the paper's evaluation suite.

Read the caveats too: the re-run baseline mistakenly used absolute attention while the muP model used relative attention (they differ in how token positions enter the model: a vector per position added to the input, versus terms in attention that depend on the distance between two tokens), and the muP model was trained in FP32 because of numerical divergences, while the baselines used FP16.

**Cerebras-GPT** (2023) is an independent use. It tuned a 40M-parameter muP proxy (d_model 256, 32 layers) with a 200-sample random search on 600M tokens and got $\eta = 6\times10^{-3}$, init standard deviation $\sigma = 0.08$, embedding multiplier 10. It reused them for models from 111M to 2.7B parameters with no other changes. All its models were trained on the Pile, EleutherAI's open, roughly 800 GB English text dataset drawn from 22 sources.

**Animation: Cerebras-GPT: how far each model lands from the scaling-law fit**
1. Standard deviation of each model's Pile loss around the SP scaling-law fit: 0.66% for SP models. That is larger than the 0.35% run-to-run noise from seeds alone.
2. muP models deviated by only 0.04%, about 16x less, and averaged 0.43% better loss than the SP fit. Predictable models make scaling-law extrapolation more reliable.

```
import torch.nn as nn
from mup import MuReadout, set_base_shapes, MuAdamW

class Net(nn.Module):
    def __init__(self, width, d_in=32, d_out=10):
        super().__init__()
        self.inp = nn.Linear(d_in, width)
        self.hid = nn.Linear(width, width)
        self.out = MuReadout(width, d_out, readout_zero_init=True)
    def forward(self, x):
        return self.out(self.hid(self.inp(x).relu()).relu())

base = Net(width=256)    # shapes only, never trained
delta = Net(width=512)   # tells mup which dims scale
model = Net(width=4096)
set_base_shapes(model, base, delta=delta)  # before optimizer creation
opt = MuAdamW(model.parameters(), lr=6e-3)  # hidden groups get lr / 16
```
*Minimal use of the microsoft/mup package, following its README. At width 256 this model is identical to SP; at 4096 the readout is scaled by 1/16 and the hidden weight's LR is divided by 16.*

> **tip:** Reverse muTransfer (Appendix I): take the HPs of an unstable large run, apply them to a small muP model, and reproduce the instability cheaply. The authors traced a width-8192 divergence to exploding attention logits this way, and reproduced a 6B model's blow-ups on a 100M model.

> **warn:** Don't expect dropout or weight decay tuned on a small proxy to be optimal for a much larger model trained on different amounts of data. The paper also notes that muTransfer may not be enough for fine-tuning on small datasets, where regularization matters most.

**Running the proxy search yourself.** Choose the HPs: EleutherAI and Cerebras's guide searches four, the base init std, base LR, embedding multiplier and output-logit multiplier; the GPT-3 search above also tuned the attention temperature. Build the proxy at width 256 or more, so the averages behind muP have settled, with depth close to the target's, and train it at least as long and with as large a batch as the paper's minimums. The guide trains the proxy for 20 tokens per parameter and warns that a proxy batch below the critical batch size (the size beyond which larger batches stop speeding up training) gives LRs that transfer poorly.

Then run a random search: Cerebras-GPT used 200 samples, the BERT proxy 256. Before spending the target's compute, confirm transfer.

**Animation: The transfer test: LR sweeps at three widths (loss minus 1.7)**
1. Our run: the lesson 5 GPT (2 blocks) trained 150 AdamW steps on a synthetic bigram language; bars show final loss minus 1.7, lower is better. SP is mup=False, the GPT-style setup with a fixed init std of 0.08 at all widths. At width 64, the base, the two are identical: best LR 2^-8.
2. SP at width 256: the best LR has moved to 2^-9 (2^-10 is only 0.0015 worse, within noise), and 2^-6 is now clearly worse.
3. SP at width 1024: best LR 2^-10, and the best loss (1.871) is worse than at width 64 (1.796). Two factors of 2 of drift over a 16x width range. (Width 1024 ran on a GPU, the others on CPU.)
4. muP at width 256: best LR 2^-8, the same as the base, and loss 1.782.
5. muP at width 1024: best LR still 2^-8, loss 1.780. Same minimum at every width, and the wider models are at least as good: transfer works. One seed per point, so treat differences under about 0.005 as noise.

That confirmation is the integration test the guide recommends after the coord check: sweep the LR at three or more widths and check that the curves share a minimum. If they do not, a width rule is wrong somewhere, and the coord check (next lesson) usually points to which layer. Re-run the whole search after any change to the architecture (attention, nonlinearity, position embeddings, vocabulary) or the training procedure, such as the LR schedule.

**Quiz:** You tuned a muP proxy and want to copy its HPs to the target. Which HP is the paper's Table 1 least confident will transfer?
A. The learning rate schedule shape
B. The output-layer multiplier
C. The Adam beta2
D. The dropout rate

*Answer:* D. The dropout rate. Dropout is a regularization HP. The right amount depends on model size and dataset size together, and muP only reparametrizes model size. Schedules, multipliers and Adam betas are optimization or parametrization HPs, which the paper lists as transferable.

**Quiz:** A team tunes a width-256 muP proxy, then launches the 4096-wide target with the same HPs but builds it with plain `nn.Linear` output and `torch.optim.AdamW`. What should they expect?
A. Identical results, since the HPs are the same
B. Behaviour like naive SP transfer: logits that grow with width and a learning rate that is too large for hidden layers, often divergence
C. Better results, since SP is more flexible
D. Slower but stable training

*Answer:* B. Behaviour like naive SP transfer: logits that grow with width and a learning rate that is too large for hidden layers, often divergence. The tuned numbers only mean something inside muP. Without the 1/m logit multiplier and the 1/m hidden Adam LR, the target is an SP model with a proxy-sized learning rate, which is exactly the naive transfer that diverged in the paper's IWSLT, WMT and BERT experiments.

**Quiz:** Your proxy LR sweeps at widths 128, 512 and 2048 (all muP) have minima at $2^{-8}$, $2^{-9}$ and $2^{-11}$. What should you do before training the target?
A. Use $2^{-11}$, the widest proxy's value
B. Treat it as a failed transfer test: run a coord check to find the mis-scaled layer, since muP minima should not keep sliding with width
C. Average the three values
D. Nothing; muP minima always drift by about one factor of 2 per 4x width

*Answer:* B. Treat it as a failed transfer test: run a coord check to find the mis-scaled layer, since muP minima should not keep sliding with width. A steady slide toward smaller LRs as width grows is SP's signature. Small shifts happen (Tensor Programs V notes the optimum can move slightly), but a consistent trend over a 16x range means some layer is still scaled like SP. The coord check localizes it.

## Lesson 7: Verifying a muP implementation, and where muP stops

muP is easy to get subtly wrong, and a wrong implementation still trains. The paper's answer is the **coordinate check**, which plays the role gradient checking (comparing autograd's gradients with finite-difference estimates) plays for autograd: for several widths, train for a few steps and record the average coordinate size of every activation vector. The README uses `l1 = x.abs().mean()`.

If muP is implemented correctly the curves are flat across width. If some activation grows or shrinks with width after a step or two, something is mis-scaled. The README suggests using a learning rate larger than in real training, so that any exploding coordinates show up quickly.

**Animation: A coordinate check, step by step**
1. Simplified sketch (the mup package's get_coord_data does this for every module). Build a model and its optimizer at one width.
2. t = 0 is initialization, before any update. Record the mean absolute value of the second hidden pre-activation.
3. Take one optimizer step, then measure again at t = 1.
4. Repeat at the widest model. Compare l1 at t = 1 across widths: SP gives 10.775 at width 4096, muP gives 0.605.

**Animation: Coord check: mean |h2| across widths, SP vs muP**
1. Our NumPy run (simplified: 2-hidden-layer ReLU MLP, input 32, output 10, batch 64, MSE, Adam lr 0.01, base width 128, 3 seeds). At init both are flat near 0.55.
2. SP after 1 Adam step: 0.59, 0.83, 1.38, 2.67, 5.27, 10.78. Doubling width roughly doubles it, the Adam update effect from lesson 2. The bar scale resets per scene.
3. muP after 1 Adam step: 0.592 to 0.609 at every width. Flat curves are the sign of a correct implementation.
4. muP after 3 steps: still flat, 0.640 to 0.670. In SP after 3 steps the width-4096 value has reached 18.36.

**Predict:** In the same muP run, the network *output* at init has mean |o| of 0.366, 0.327, 0.199, 0.156, 0.102, 0.074 from width 128 to 4096. Does that mean the implementation is broken?

*Answer:* No. The README lists two quantities that are expected to shrink at init in muP, at a $1/\sqrt{\text{width}}$ rate: the network output and the attention logits. They are transient: after one step our output values were 0.47 to 0.53 at every width. Zero-initializing the readout (`readout_zero_init=True`) and the query projection removes the discrepancy entirely. Growth after a few steps, or shrinking that persists, would indicate a bug.

A second cheap check is **wider is better**. In muP, with HPs held fixed, a wider model should reach equal or lower training loss at every point in training. The paper stress-tested this on a 4-layer GPT-3-style model from width 256 to 32,768. In SP the pattern can break: wider models start doing worse past some width. If a wider muP model does worse early in training, suspect the implementation first.

Some vocabulary first. `set_base_shapes(model, base, delta)` compares each parameter's shape in three models: a base model at the base width, a delta model at a different width, and your model. Any dimension whose size differs between base and delta is marked infinite, and mup stores the result on each parameter as an `infshape` attribute, which `MuReadout` and `MuAdamW` read to apply the width scaling.

Practical pitfalls listed in the `mup` README:

- Call `set_base_shapes` before any custom re-initialization and before creating the optimizer, and use `mup.init` functions for custom init.
- The delta model must differ in every dimension you scale (for example `d_ffn` as well as `d_model`).
- `torch.nn.DataParallel` drops the `infshape` attributes mup attaches; use `DistributedDataParallel`. Beyond the README: with FSDP, build the per-width optimizer groups from the original parameters (FSDP2, or `use_orig_params=True` in FSDP1), and with tensor parallelism scale by the full layer width, not one shard's.
- `torch.save` does not keep `infshape`. After loading, call `set_base_shapes(..., rescale_params=False)`.
- Custom schedulers must change `lr` relatively (`pg['lr'] *= 2`), never absolutely, or the per-group width scaling is erased.

muP has known edges. Its theory covers width. Depth transfer in Tensor Programs V is empirical and was seen only in pre-LN Transformers; lesson 8 covers the depth rules that followed (Depth-muP and CompleteP), and lesson 9 covers what no width or depth rule handles: the training horizon, weight decay, and the evidence for alternatives.

The spectral condition from lesson 5 doubles as a debugging tool. When one layer's curve grows in the coord check, compare its init std and learning rate with what the square root of fan_out / fan_in gives for that layer's shape: a hidden-like matrix needs Adam LR 1/fan_in, a matrix into a finite output needs a 1/fan_in multiplier.

> **key:** Before trusting muTransfer, run a coord check over a wide range of widths with a large learning rate. Flat curves after a few steps (apart from the output and attention logits at init) mean the parametrization is right.

**Quiz:** A coord check of your muP Transformer shows the attention logits growing roughly like the square root of width after two steps, while every other curve is flat. What is the most likely bug?
A. Attention still divides q.k by sqrt(d_head) instead of d_head
B. The base width is too small
C. Weight decay is not scaled
D. The learning rate is too small for a coord check

*Answer:* A. Attention still divides q.k by sqrt(d_head) instead of d_head. Once q and k become correlated during training, $q^\top k$ grows like $d$, so a $1/\sqrt{d}$ scale leaves logits growing like $\sqrt{d}$ times their target size as heads widen, while the rest of the network is fine. Switching to $1/d$ (or 8/d as in the README) fixes it.

**Quiz:** Your training loop sets the learning rate with `for pg in opt.param_groups: pg['lr'] = base_lr * warmup(step)`, using a MuAdamW optimizer. What goes wrong?
A. Nothing; MuAdamW recomputes width scaling every step
B. Only the embedding learning rate changes
C. Every group, including the hidden-weight groups, gets the same learning rate, so the 1/m width scaling is lost and the model behaves like SP
D. Training becomes deterministic

*Answer:* C. Every group, including the hidden-weight groups, gets the same learning rate, so the 1/m width scaling is lost and the model behaves like SP. MuAdamW encodes muP by splitting parameters into groups whose `lr` was already divided by the width multiplier. Assigning an absolute value overwrites that. The README's rule is to set lr relative to the group's current value (`pg['lr'] *= 2`); for warmup, store each group's initial lr and multiply it by the warmup factor.

## Lesson 8: Transferring across depth: branch multipliers, Depth-muP, CompleteP

Model families grow deeper as well as wider, and muP's theory is about width only. In a residual network each block adds its output, the *branch*, to a running sum called the **residual stream**: $x_{l+1} = x_l + F_l(x_l)$. With $L$ blocks the stream is the input plus $L$ branch outputs.

Tiny example: if every branch adds an independent vector of unit-size coordinates, variances add, so after 4 blocks the stream's coordinates have variance 5 and after 64 blocks variance 65. The fix people tried first is to scale each branch by a multiplier before adding it.

**Animation: Residual stream size at init after L pre-norm blocks**
1. Simplified model (NumPy, width 512, 5 seeds): each block adds s x W x_l / rms(x_l) with a random W of variance 1/n. We measure the RMS of the stream's coordinates; it starts at 1.
2. Multiplier 1: RMS 2.21, 3.00, 4.11, 5.73, 8.24, which is about sqrt(1 + L). The stream keeps growing with depth.
3. Multiplier 1/sqrt(L): RMS 1.40, 1.41, 1.42, 1.40, 1.41, close to sqrt(2) at every depth. The L branches add L x (1/L) = 1 unit of variance in total.
4. Multiplier 1/L: RMS 1.10, 1.05, 1.02, 1.00, 0.99. At init the branches barely touch the stream. This is only initialization; what matters for transfer is what happens to updates.

Training is where depth bites. Each block's *update* changes the stream in a direction correlated with the other blocks' updates, so the changes add up like lesson 2's aligned sums: $L$ correlated contributions give $L$ times one, not $\sqrt{L}$ times. A learning rate that is right for 8 blocks is then too large for 64, and the best LR drifts with depth even when width transfer is perfect.

**Depth-muP** (Tensor Programs VI, Yang, Yu, Zhu and Hayou, 2023) and Bordelon et al. (2023) both scale each branch by $a/\sqrt{L}$. In Tensor Programs VI each block's update then contributes order $1/L$, and the $L$ correlated contributions sum to order 1. With Adam the branch weights' LR becomes $\eta/\sqrt{L}$; with SGD it stays $\eta$, because the multiplier already shrinks the gradient.

$$
x_{l+1} = x_l + L^{-\alpha}\, F_l(x_l), \qquad \text{AdamW LR of block weights} \propto L^{\alpha - 1}
$$
*The family studied by CompleteP (its Eq. 1 and Table 1, with L measured relative to a base depth). alpha = 1/2 is Depth-muP, alpha = 1 is CompleteP. Width rules from lesson 4 still apply on top.*

Bordelon et al. combined the $1/\sqrt{L}$ branch scale with muP and showed the best LR transferring across depth and width at once for convolutional ResNets and Vision Transformers on CIFAR-10, Tiny ImageNet and ImageNet; plain muP and SP did not transfer across depth. Tensor Programs VI found a limit: its theory works when each block has one layer, but a Transformer block has two or more (attention, or the MLP's two matrices). Then the layers inside a block are forced to interact additively, performance falls and the best HPs shift with depth. On a Megatron Transformer, $1/\sqrt{L}$ transferred HPs at the end of training but not in the middle, which the authors called likely to be brittle.

**CompleteP** (Dey et al., 2025, *Don't be lazy*) argues for $\alpha = 1$. Borrowing lesson 3's word, a layer is *lazy* with respect to some parameters if their effect on it is, in the limit, the same as the effect on its linearization. With $\alpha = 1/2$ the layers inside each block converge to their linearization at rate $1/\sqrt{L}$, so deep blocks stop learning nonlinear features; $\alpha = 1$ is the unique choice that keeps every layer non-lazy, which they call *complete feature learning*. With AdamW the block LRs then need no depth factor ($L^{\alpha-1} = 1$); LayerNorm gains and biases follow the same depth rule, and Adam's $\epsilon$ is scaled too.

On pre-LN GPT-style models they report that under SP, muP and $\alpha = 1/2$ the optimal LR and init std moved with depth, while $\alpha = 1$ transferred them across depths from 2 to 128 layers, and for 1.9B-parameter models 11.8% FLOP savings over muP at the best shape and 34.4% for 179-layer models.

To see the drift and the fix at small scale, we trained lesson 5's GPT at 2, 8 and 32 pre-LN blocks with an LR sweep, under three rules: width-only muP (no branch multiplier), the $\alpha = 1/2$ rule and the $\alpha = 1$ rule from the equation above, all with base depth 2. In the depth-aware runs every block parameter, including LayerNorm gains and biases, gets the $L^{\alpha - 1}$ LR factor, as CompleteP's Table 1 prescribes; we left $\epsilon$ at its default. This is a toy (width 64, 100 steps, one seed) that shows the direction of the effect, not its size at scale.

**Animation: Best LR versus depth in our small GPT (loss minus 1.8)**
1. Lesson 5's GPT at width 64, 100 AdamW steps on the bigram data, one seed; lower is better. 2 blocks: 2^-8 and 2^-7 tie (1.821). The same 2-block model serves as base for every rule.
2. Width-only muP, 8 blocks: best LR 2^-8, loss 1.848, already worse than with 2 blocks.
3. Width-only muP, 32 blocks: the best LR has slid to 2^-9, and the best loss (1.902) is worse still. Deeper is worse and the optimum moves.
4. Depth-muP rule (alpha = 1/2: branches x (L/2)^-1/2, block LRs x (L/2)^-1/2), 32 blocks: best LR back at 2^-8, loss 1.831.
5. CompleteP rule (alpha = 1: branches x 2/L, block LRs unchanged), 32 blocks: 2^-9 and 2^-8 tie at 1.839. At this tiny scale both depth rules hold the optimum; in CompleteP's much larger runs only alpha = 1 did.

**Predict:** You use width-only muP (no branch multiplier, no depth rule for the LR) and tuned the LR at 24 blocks. You now train 48 blocks. What do you expect of the optimal LR?

*Answer:* It moves, most likely down: the extra blocks add more correlated update contributions to the stream, so the same LR moves the output further per step. Bordelon et al. show this drift for plain muP, and our small run above shows the best LR shifting with depth without a branch rule. With a depth-aware rule the base LR is meant to stay put while the rule adjusts the per-block values; CompleteP found this held for $\alpha = 1$, while Depth-muP's $\alpha = 1/2$ (Adam LR $\eta/\sqrt{L}$) still let the optimum move in pre-LN Transformers.

Back to lesson 6's puzzle: why did Tensor Programs V's depth transfer work only for pre-LN Transformers? None of these papers explains post-LN's failure. What they share is the setting: all three analyse a pre-LN stream $x_{l+1} = x_l + (\text{scaled branch})$ that is never renormalized, so the multiplier alone sets how much each block contributes. A post-LN block renormalizes the stream after every addition, $x_{l+1} = \mathrm{LN}(x_l + F(x_l))$, so none of these depth rules apply to it as derived.

> **warn:** A branch multiplier changes the model, not just its HPs. Pick $\alpha$ before tuning, use the same $\alpha$ and base depth in the proxy and the target, and keep the proxy deep enough that the depth rule is in its intended regime (EleutherAI's guide keeps the proxy's depth close to the target's for exactly this reason).

> **key:** Width-only muP leaves the best LR drifting with depth. Scaling each residual branch by $L^{-\alpha}$, with AdamW block LRs scaled by $L^{\alpha-1}$, is the fix: Depth-muP's $\alpha = 1/2$ is one choice, but in CompleteP's pre-LN Transformer runs only $\alpha = 1$ kept the optimal HPs fixed across depth, and it keeps every layer learning features.

**Quiz:** Under CompleteP ($\alpha = 1$) with AdamW, you go from a 2-block proxy to a 32-block target at the same width. What happens to the residual branch multiplier and to the hidden-weight LR?
A. Multiplier 1/16, hidden LR divided by 4
B. Multiplier 1/16 (L/L_base = 16), hidden LR unchanged, since $L^{\alpha-1} = L^0$
C. Multiplier 1/4, hidden LR unchanged
D. No change to either; CompleteP only affects width

*Answer:* B. Multiplier 1/16 (L/L_base = 16), hidden LR unchanged, since $L^{\alpha-1} = L^0$. CompleteP multiplies each branch by $(L/L_{base})^{-1} = 1/16$ and scales AdamW block LRs by $(L/L_{base})^{\alpha - 1} = 1$. Depth-muP ($\alpha = 1/2$) would instead use multiplier 1/4 and divide the block LRs by 4.

**Quiz:** Why does Tensor Programs VI say its $1/\sqrt{L}$ rule is no longer optimal for Transformers?
A. Transformers use LayerNorm
B. Attention is not a residual branch
C. Transformers are trained with Adam rather than SGD
D. Each Transformer block contains two or more layers, and with block depth 2 or more the layers inside a block interact additively, hurting performance and shifting the optimum

*Answer:* D. Each Transformer block contains two or more layers, and with block depth 2 or more the layers inside a block interact additively, hurting performance and shifting the optimum. The theory is clean for blocks with one layer. With block depth 2 or more, keeping feature diversity forces the layers within a block to interact additively instead of multiplicatively, so performance drops and HPs shift with depth (Section 9 of the paper). CompleteP's $\alpha = 1$ is one response to this.

## Lesson 9: What muP does not transfer: horizon, weight decay, the SP debate

muP and its depth extensions answer one question: how should HPs change when the *model* grows? A real scale-up changes more than the model. A proxy tuned on 2 billion tokens is often used for a target trained on hundreds of billions, with weight decay, and on a modern architecture the original muP papers never tested.

This lesson covers what the evidence since 2022 says about those gaps, then ends with a checklist.

**Training horizon.** Bjorck et al. (2025, ICLR), *Scaling Optimal LR Across Token Horizons*, ran more than 250 training runs of GPT-3-style models from 50M to 2.7B parameters and found that the best LR falls as the number of training tokens $D$ grows. For their 50M model the best LR went from $1.54\times10^{-3}$ at 25B tokens to $1.71\times10^{-4}$ at 800B. The fall follows a power law that can be fitted on short runs and extrapolated, with 10 to 15% error against more than 250% for reusing the 100B-token LR at 800B.

This also holds under muP: on a 50M muP model trained for 25B, 50B and 100B tokens they found that the optimal LR does not transfer across horizons.

$$
\eta^*(D) = B\,D^{-\beta} \qquad\Rightarrow\qquad \eta^*_{\text{target}} \approx \eta^*_{\text{proxy}} \left(\frac{D_{\text{target}}}{D_{\text{proxy}}}\right)^{-0.32}
$$
*Bjorck et al., Eq. 1 and the rule of thumb of their Section 6. The joint fit over models of 760M parameters and up gave beta of about 0.32; the smallest models had larger beta (0.65 to 0.70).*

**Animation: LR correction for a longer training horizon**
1. Proxy tuned on 2B tokens. With beta = 0.32, a 200B-token target should use about 100^-0.32 = 0.23 times the proxy's LR, and a 1T-token target 0.14 times.
2. With beta = 0.42, the value fitted for their 2.7B model alone, the 200B factor drops to 0.14. Fit beta on your own short runs at two or three horizons rather than copying it.
3. Small models had beta near 0.7 in the paper. The horizon correction is large either way: copying the proxy's LR to a 100x longer run overshoots by roughly 4x or more.

The paper applies the law to LLaMA-1: sweeping the LLaMA-1 7B architecture at 25B to 100B tokens and extrapolating gives an optimal LR of $1.15\times10^{-4}$ at 1T tokens, while LLaMA-1 used $3\times10^{-4}$, too large by more than 2.5x (they estimate the loss penalty at no more than 0.027). The authors note that both Tensor Programs V and Everett et al. assume a fixed training horizon.

**Weight decay.** Wang and Aitchison (2025, ICML) read AdamW with PyTorch's convention, where each step shrinks the weights by $\eta\lambda$ ($\lambda$ is the weight decay), as an exponential moving average (EMA): the weights are a decaying average of recent updates, with a timescale of $\tau_{iter} = 1/(\eta\lambda)$ steps. Divided by the steps per epoch $M$, that is $\tau_{epoch}$. Their finding is that the optimal $\tau_{epoch}$ stays roughly constant as model and dataset size change.

$$
\tau_{iter} = \frac{1}{\eta\lambda}, \qquad \tau_{epoch} = \frac{\tau_{iter}}{M}, \qquad \eta = \frac{\eta_{base}}{s} \;\Rightarrow\; \lambda = s\,\lambda_{base}
$$
*Wang and Aitchison, Eqs. 10 and 15 to 16, with s = fan_in / base fan_in. Keeping the timescale fixed means multiplying weight decay by s whenever muP divides the LR by s.*

Two consequences. With a fixed LR schedule, more data means more steps per epoch, so the optimal $\lambda$ scales like 1 over the dataset size. And when muP divides a hidden layer's LR by $s$, keeping $\lambda$ fixed stretches the timescale by $s$, which the paper shows breaks muP's LR transfer; the fix is $\lambda \propto$ fan_in. That is exactly what `MuAdamW` does by default (lesson 4: hidden weight decay 1.6 = 0.1 x 16).

Their experiments are multi-epoch (ResNet, ViT and a 124M NanoGPT), so treat the constant-timescale rule as a starting point for single-epoch LLM pretraining, not a law.

**Predict:** One of Lingle's ablations (next block) trained muP models with PyTorch-style AdamW and a *fixed* weight decay of 0.1 at every width. Given Wang and Aitchison's analysis, what do you expect for LR transfer?

*Answer:* It breaks. Each width divides the hidden LR by $m$, so the product $\eta\lambda$, and with it the decay timescale, changes with width. Lingle indeed reports that with this PyTorch-style decay (which Lingle, like Loshchilov and Hutter, calls decoupled) at $\lambda = 0.1$ the best LR "did not transfer from the smallest model to the larger ones". The fixes are to scale $\lambda$ with $m$ (as `MuAdamW` does), use independent decay (shrink by $\lambda$, not $\eta\lambda$), or, Lingle's heuristic, leave decay out of the proxy and add it only on the target.

**How well does muTransfer hold up?** Lingle (*An Empirical Study of muP Learning Rate Transfer*, 2024) ran over a dozen ablations up to 1.2B parameters and a large run up to 10B parameters and 190B tokens. The best LR transferred from a model 4000x smaller, with a slight drift visible in a finer sweep.

Transfer held with **SwiGLU** and **squared ReLU** (MLP activations that multiply two projections of the input, or square the ReLU output), with **multi-query attention** (all heads share one key and one value projection, to save inference memory) and with 4x smaller or larger batches. It failed with trainable RMSNorm gains (RMSNorm is LayerNorm without the mean subtraction), with PyTorch-style decay at a fixed $\lambda$, and, on single seeds, with **Lion** (an optimizer that steps each weight by the sign of a momentum average) and with the $1/\sqrt{d}$ attention scale. Lingle kept $d$ fixed across widths, so that last failure is about constants and precision, not lesson 4's $1/d$ rule.

Everett et al. (*Scaling Exponents Across Parameterizations and Optimizers*, ICML 2024) trained tens of thousands of models up to 26.8B parameters with SGD, Adam and **Adafactor** (a memory-saving relative of Adam that stores row and column averages of the squared gradients instead of one value per weight) under four parametrizations. They found that *every* parametrization can transfer HPs if each layer's LR exponent is right, and that the best per-layer exponents were often ones that earlier derivations, which assume updates stay strongly aligned with the data, would have ruled out.

Their recommended recipe for Adam was a **per-layer SP**: standard init, with Adam LRs scaling as $O(1)$ for the embedding and $O(1/n)$ for hidden and readout layers, plus per-layer constants tuned at small scale. A 15.3B model trained this way beat their largest 26.8B muP model. They also found Adam's $\epsilon$ (the small constant added to the denominator) must shrink with width, because per-coordinate gradients shrink until $\epsilon$ dominates the denominator (the paper calls this epsilon underflow), and proposed Adam-atan2, which replaces $m/(\sqrt{v}+\epsilon)$ by $\operatorname{atan2}(m, \sqrt{v})$ and removes $\epsilon$.

**u-muP** (Blake et al., 2024) combines muP with *unit scaling*, which makes activations, weights and gradients start with scale 1. That removes the base-width and init-scale HPs, keeps tensors in the range of FP8 (8-bit floating point) so most matrix multiplies run in FP8 by a plain cast, and makes defaults near-optimal: in the proxy search for their 1B to 7B runs, the LR and one residual ratio (attention versus MLP branches) mattered most, and the other HPs could stay at their default of 1.

**Animation: A practitioner's checklist for scaling up**
1. Transferable by design: base LR, Adam betas, schedule shape, init scale and multipliers, once the model is written in muP.
2. Then apply the width rules from lessons 4 and 5, and a depth rule if depth changes (lesson 8; CompleteP or Depth-muP, matched to the proxy).
3. Correct what muP ignores: lower the LR for a longer token horizon, and keep the weight-decay timescale fixed as LRs change. If the target's batch size differs much from the proxy's, check the LR again: the best LR depends on batch size, and muP's width rules do not cover it.
4. Regularization that depends on data size, such as dropout, is not transferred (Table 1 of Tensor Programs V). And after any architecture or schedule change, retune the proxy (EleutherAI's guide). For a new codebase, hand edits as in lesson 5 are the common path (EleutherAI's nanoGPT-mup is a reference port); the `mup` package and the unit-scaling library for u-muP are the packaged options.

> **warn:** "Per-layer SP beat muP" does not mean muP is wrong. Everett et al. also tune per-layer constants at small scale and transfer them, with per-layer LR exponents; the debate is about which exponents and alignment assumptions hold in practice. Both camps agree that one global LR with SP init is the thing that does not transfer.

> **key:** muP transfers across width; depth needs a branch rule; the token horizon needs an LR correction (about $D^{-0.32}$ at large scale); weight decay needs its $\eta\lambda$ timescale held fixed; regularization needs retuning.

**Quiz:** You tuned a muP proxy on 2B tokens and found base LR $4\times10^{-3}$. The target is the same family, 16x wider, trained for 200B tokens. Which adjustment does the evidence say you are most likely missing if you only apply muP's width rules?
A. Multiply the LR by 16 for the longer run
B. Nothing; muP makes the LR independent of every scale
C. Lower the LR for the 100x longer horizon, to roughly 0.23x by the fitted law
D. Double the dropout

*Answer:* C. Lower the LR for the 100x longer horizon, to roughly 0.23x by the fitted law. muP covers width. Bjorck et al. show the optimal LR keeps falling with the token horizon, also under muP, roughly like $D^{-0.32}$ for large models: $100^{-0.32} \approx 0.23$. Fit the exponent on two or three short horizons if you can.

**Quiz:** With PyTorch's `AdamW` and a muP model, you widen from base width to 8x and divide hidden LRs by 8. What should happen to the hidden-layer weight decay to keep Wang and Aitchison's timescale $1/(\eta\lambda)$ unchanged?
A. Multiply it by 8
B. Divide it by 8
C. Leave it unchanged
D. Set it to zero

*Answer:* A. Multiply it by 8. The timescale is $1/(\eta\lambda)$. Dividing $\eta$ by 8 stretches it 8x unless $\lambda$ is multiplied by 8, which is what `MuAdamW` does when `decoupled_wd=False`. Leaving $\lambda$ fixed is the setting in which Lingle saw LR transfer fail.

## Sources

- [Yang, Hu et al. 2022, Tensor Programs V: Tuning Large Neural Networks via Zero-Shot Hyperparameter Transfer](https://arxiv.org/abs/2203.03466)
- [Yang and Hu 2020, Feature Learning in Infinite-Width Neural Networks (Tensor Programs IV)](https://arxiv.org/abs/2011.14522)
- [microsoft/mup: PyTorch package, README and source](https://github.com/microsoft/mup)
- [Dey et al. 2023, Cerebras-GPT: Open Compute-Optimal Language Models](https://arxiv.org/abs/2304.03208)
- [Yang, Simon, Bernstein 2023, A Spectral Condition for Feature Learning](https://arxiv.org/abs/2310.17813)
- [Yang et al. 2023, Tensor Programs VI: Feature Learning in Infinite-Depth Neural Networks](https://arxiv.org/abs/2310.02244)
- [Jacot, Gabriel, Hongler 2018, Neural Tangent Kernel: Convergence and Generalization in Neural Networks](https://arxiv.org/abs/1806.07572)
- [Dey, Anthony, Hestness 2024, The Practitioner's Guide to the Maximal Update Parameterization (EleutherAI blog)](https://blog.eleuther.ai/mutransfer/)
- [Bordelon et al. 2023, Depthwise Hyperparameter Transfer in Residual Networks: Dynamics and Scaling Limit](https://arxiv.org/abs/2309.16620)
- [Dey et al. 2025, Don't be lazy: CompleteP enables compute-efficient deep transformers](https://arxiv.org/abs/2505.01618)
- [Bjorck et al. 2025, Scaling Optimal LR Across Token Horizons](https://arxiv.org/abs/2409.19913)
- [Wang and Aitchison 2025, How to set AdamW's weight decay as you scale model and dataset size](https://arxiv.org/abs/2405.13698)
- [Lingle 2024, An Empirical Study of muP Learning Rate Transfer](https://arxiv.org/abs/2404.05728)
- [Everett et al. 2024, Scaling Exponents Across Parameterizations and Optimizers](https://arxiv.org/abs/2407.05872)
- [Blake et al. 2024, u-muP: The Unit-Scaled Maximal Update Parametrization](https://arxiv.org/abs/2407.17465)
- [PyTorch docs: torch.optim.lr_scheduler.LambdaLR](https://docs.pytorch.org/docs/stable/generated/torch.optim.lr_scheduler.LambdaLR.html)
