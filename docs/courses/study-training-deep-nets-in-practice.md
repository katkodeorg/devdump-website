# Training deep nets in practice: init, optimizers, schedules, debugging

Why deep nets fail to train and what fixes it: careful init, residual connections, Adam and AdamW, learning rate limits and schedules, mixed precision, normalization, tuning, and the measurements that catch bugs.

ML foundations · Foundation · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/study-training-deep-nets-in-practice

Why it matters: Practical training tricks assume you know how a network and backprop work.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md)

## What you will learn

- Compute the weight variance that keeps ReLU signals stable with depth and explain how residual connections keep gradients alive
- Trace Adam's moment estimates and bias correction, and explain why AdamW decouples weight decay
- Explain the stability limit lr < 2 / h and design a warmup, cosine decay and gradient clipping setup
- Explain fp16 underflow and update swamping, and order loss scaling, unscale_ and clipping correctly
- Compute BatchNorm, LayerNorm and RMSNorm outputs and explain why BatchNorm and dropout differ in train and eval mode
- Find a learning rate with a range test and random search, and accumulate gradients without changing the step size
- Debug a training run with loss-at-init, overfit-one-batch and train vs validation curve checks
- Diagnose a run from gradient norms, update-to-weight ratios and activation statistics

## Lesson 1: Initialization: keeping signals alive through 30 layers

You already know how a network computes a forward pass and how backpropagation sends gradients back through it. This course is about the gap between that math and a run that actually trains. The first place runs fail is before step one: the **initialization**, the random values the weights start with.

Take a plain stack of 30 fully connected layers, each 256 units wide, with ReLU between them. Feed in 512 random inputs whose features have standard deviation 1, and watch the standard deviation of the pre-activations $z = Wh$ (the values going into each ReLU) as you go deeper. Each layer multiplies the signal by a random matrix, so whatever scale change happens in one layer compounds 30 times.

**Predict:** Suppose every weight is drawn from a normal distribution with standard deviation 0.01, a common choice in older code. What happens to the pre-activation scale by layer 30?

*Answer:* It collapses to about $4 \times 10^{-29}$. Our simulation gives 0.16 at layer 1, $3 \times 10^{-5}$ at layer 5 and $3.9 \times 10^{-29}$ at layer 30. Each layer shrinks the signal by a factor of about 0.11, and $0.11^{29}$ is astronomically small. The backward pass is a product of the same matrices, so the gradients reaching the early layers vanish too and the network cannot learn. He et al. (2015) describe exactly this: a too-small scale makes deep networks *stall*, a too-large one makes them *diverge*.

Why the factor? A pre-activation is a sum of $n$ terms $w_i h_i$. If the weights are independent with mean 0 and variance $\mathrm{Var}(w)$, the variances of the $n$ terms add. Each term has mean 0, so its variance is the average of $w_i^2 h_i^2$, which is $\mathrm{Var}(w)$ times the average of $h_i^2$ because $w$ and $h$ are independent. So $\mathrm{Var}(z)$ is $n \, \mathrm{Var}(w)$ times the mean square of the inputs $h$. ReLU zeroes the negative half of a symmetric $z$, which halves its mean square. So each layer multiplies the variance by $n \, \mathrm{Var}(w) / 2$. For the predict above, that is $256 \times 0.01^2 / 2 = 0.0128$, and since the standard deviation is the square root of the variance, the scale shrinks by $\sqrt{0.0128} \approx 0.11$ per layer. Layer 1 skips the halving because its inputs are raw features, not ReLU outputs: $\sqrt{256 \times 0.0001} = 0.16$.

$$
\mathrm{Var}(z_l) = \frac{n\,\mathrm{Var}(w)}{2}\,\mathrm{Var}(z_{l-1}) \quad\Longrightarrow\quad \mathrm{Var}(w) = \frac{2}{n} \text{ keeps it constant}
$$
*He (Kaiming) initialization for ReLU networks, with n the fan-in (number of inputs to the layer). Simplified: assumes independent weights and symmetric pre-activations.*

Write $\mathrm{Var}(w) = g/n$. Then the variance factor per layer is $g/2$, and after $L$ layers the scale has been multiplied by $(g/2)^{L/2}$: the scale is the standard deviation, the square root of the variance, hence the power $L/2$. The older **Xavier/Glorot** rule, named after Xavier Glorot, first author of the 2010 paper with Yoshua Bengio, was derived for symmetric activations like tanh. Keeping the forward signal steady needs $\mathrm{Var}(w) = 1/n_{\text{in}}$. A gradient flowing back into a unit sums over the $n_{\text{out}}$ units the layer feeds, its **fan-out**, so keeping gradients steady needs $1/n_{\text{out}}$. As a compromise, Glorot and Bengio use one over the average of the two fans, $\mathrm{Var}(w) = 2/(n_{\text{in}} + n_{\text{out}})$.

With equal fan-in and fan-out, Xavier gives $g = 1$, which loses half the variance at every ReLU. **He initialization**, named after Kaiming He, first author of the 2015 paper, uses $g = 2$ to cancel exactly that halving. He et al. also derive the backward-pass version, $\mathrm{Var}(w) = 2/\text{fan-out}$, and note that either condition alone is enough. In PyTorch, `kaiming_normal_` uses `mode='fan_in'` by default, which preserves the variance in the forward pass, and `mode='fan_out'` preserves it in the backward pass.

**Animation: Activation scale vs depth for Var(w) = g / n**
1. g = 1 (Xavier with equal fans). Each ReLU halves the variance, so the std falls by about 1.41x per layer: the simulation reaches 0.047 at layer 10 and 0.00003 at layer 30.
2. g = 2 (He). The factor per layer is exactly 1, so the scale stays flat near 1.4. The simulated He points wander a little (0.96 at layer 30) because a finite 256-wide layer is random.
3. g = 2.5, only 25 percent too large. The variance grows 1.25x per layer, so by layer 30 the std is about 40, 25x its layer-1 value. Small errors in scale grow exponentially with depth in both directions.

> **key:** Initialization is about **variance, not values**. Pick the weight scale so that each layer multiplies the activation variance (and the gradient variance) by about 1. For ReLU that means $\mathrm{Var}(w) = 2/\text{fan-in}$; with depth, any other factor compounds exponentially.

In PyTorch, `torch.nn.init.kaiming_normal_(w, nonlinearity='relu')` draws from $\mathcal{N}(0, \text{gain}^2/\text{fan-in})$, a normal distribution with mean 0 and variance gain squared over fan-in, with gain $\sqrt{2}$, which is exactly He's $2/\text{fan-in}$. Be aware that `nn.Linear` does **not** use that by default: its `reset_parameters` calls `kaiming_uniform_` with `a=sqrt(5)`, which the source notes equals a uniform draw in $\pm 1/\sqrt{\text{fan-in}}$. Here `a` is the negative slope of a leaky ReLU (one that passes negative inputs multiplied by $a$), which lowers the gain to $\sqrt{2/(1+a^2)} = \sqrt{1/3}$. A uniform draw on $\pm b$ has variance $b^2/3$, so this is a variance of $1/(3\,\text{fan-in})$, a gain $g = 1/3$ instead of He's 2. That is fine for shallow models; normalization layers (lesson 6) and residual connections (lesson 2: skip paths that add a block's input back to its output, $x + F(x)$) are what let modern deep models tolerate it.

> **warn:** He et al. report that their 30-layer plain ReLU network trained with He initialization while the Xavier-initialized version *completely stalled*, with all gradients diminishing. Yet on their 22-layer model both converged (He init just started reducing error earlier), and on a smaller model the final accuracies were about the same. A bad init does not always crash; past some depth it silently stops learning.

**Quiz:** A 50-layer ReLU MLP uses weights with $\mathrm{Var}(w) = 1/\text{fan-in}$. Without normalization layers, what do you expect at initialization?
A. Activations shrink by about a factor of 2 in variance per layer, so early-layer gradients become tiny
B. Activations keep roughly constant scale, since 1/fan-in is the textbook choice
C. Activations explode because ReLU outputs are always positive
D. Nothing depends on initialization because Adam rescales every step

*Answer:* A. Activations shrink by about a factor of 2 in variance per layer, so early-layer gradients become tiny. Var(w) = 1/n gives g = 1, so the variance factor per layer is g/2 = 1/2. After 50 layers the variance is multiplied by about $2^{-49}$. The backward pass has the same product, so early gradients vanish. Adam, the adaptive optimizer of lesson 3, rescales update sizes, but it cannot repair a forward pass whose signal has already disappeared.

**Quiz:** Why does He initialization use 2 / fan-in rather than Xavier's 1 / fan-in (equal fans) for ReLU layers?
A. ReLU doubles the gradient on the positive side
B. The factor 2 accounts for the bias term
C. ReLU zeroes about half of a symmetric pre-activation, halving the mean square, and the factor 2 cancels that
D. Larger weights train faster, so 2 is a safe speed-up

*Answer:* C. ReLU zeroes about half of a symmetric pre-activation, halving the mean square, and the factor 2 cancels that. With zero-mean symmetric pre-activations, ReLU keeps only the positive half, so the average of $\mathrm{relu}(z)^2$ is $\mathrm{Var}(z)/2$. Multiplying Var(w) by 2 restores a per-layer factor of exactly 1.

## Lesson 2: Residual connections: why 56 layers trained worse than 20

Lesson 1 kept a plain stack trainable by choosing the weight scale. Push depth further and a different failure appears. He et al. (2015) trained plain convolutional networks on CIFAR-10, a dataset of 50,000 small training images in 10 classes, and found that a 56-layer network had **higher training error** than a 20-layer one (their Figure 1), and so higher test error too. That is not overfitting, which shows up as low training error with high test error. The deeper network is simply worse at fitting its own training data.

In principle that should be impossible. Take the trained 20-layer network, add 36 layers that each compute the **identity** (output equals input), and you have a 56-layer network with exactly the same training error. A solution at least as good exists; the optimizer just does not find it. He et al. call this the **degradation problem**. Their plain networks already used He initialization and BatchNorm (lesson 6), and they checked that neither the forward signals nor the gradients vanished, so this is not lesson 1's failure. They conjecture that deep plain networks converge exponentially slowly; making a stack of nonlinear layers act like the identity is hard to learn.

$$
y = x + F(x)
$$
*A residual block. F is a small stack of layers, the residual branch; the input x skips around it on an identity shortcut and is added back. Simplified: when the shapes of x and F(x) differ, the shortcut becomes a learned projection W_s x.*

He et al.'s fix is the **residual connection**, also called a skip or shortcut connection. Instead of asking a block to learn the whole mapping $H(x)$, let it learn the **residual** $F(x) = H(x) - x$, the difference from its input, and add $x$ back. If the identity is what the block should do, the optimizer only has to push $F$'s weights toward zero, which is easy. The best block is rarely exactly the identity, but if it is closer to the identity than to zero, learning a small correction is easier than learning the function from scratch. The identity shortcut adds no parameters and no compute beyond one addition.

**Animation: A plain block vs a residual block**
1. A plain block must learn the whole mapping H(x). To behave like the identity, its two nonlinear layers would have to learn the identity exactly.
2. A residual block learns only F(x) = H(x) - x and adds x back through a shortcut with no weights.
3. If the branch's last layer starts at zero, F(x) = 0 and the block outputs exactly x. A stack of such blocks starts as one identity map.
4. Backward, the gradient arriving at + is copied unchanged down the shortcut to x, on top of whatever flows back through the branch.

The backward pass shows the second benefit. Differentiate $y = x + F(x)$ with the chain rule: $\frac{\partial L}{\partial x} = \frac{\partial L}{\partial y}\left(I + \frac{\partial F}{\partial x}\right)$, where $I$ is the identity matrix and $\partial F/\partial x$ is the branch's **Jacobian**, the matrix of partial derivatives of its outputs with respect to its inputs. The gradient at the output is passed down unchanged along the shortcut, plus whatever the branch adds. Chain 30 blocks and multiply out the 30 factors $(I + \partial F/\partial x)$: you get a sum over paths through the network, and one path is pure identity, straight from the loss to layer 1. A plain stack has a single path, the product of all its layer Jacobians.

**Predict:** Lesson 1's 30-layer, 256-wide ReLU stack with weight std 0.01 shrank the forward signal to about $4 \times 10^{-29}$. Build 30 residual blocks, same width and init, each $F(x) = W_2\,\mathrm{relu}(W_1 x)$. Relative to the top, how large is the gradient at layer 1?

*Answer:* Plain stack: $3.1 \times 10^{-28}$ of the top gradient. Each layer multiplies it by about $\sqrt{256 \times 0.01^2 / 2} = 0.113$, and $0.113^{29} \approx 3.6 \times 10^{-28}$. Residual stack: **1.004**. With weights this small every branch contributes almost nothing, so each block is nearly the identity in both directions. (Our simulation: 512 random inputs, float64, one draw of weights.)

**Animation: Gradient size per layer, relative to the top (30 layers)**
1. Plain stack, s = 0.01. The gradient shrinks by 0.113x per layer on the way down; the dots are our simulation: 1e-19 at layer 10 and 3e-28 at layer 1.
2. Add the residual stack at the same s = 0.01: the gradient at layer 1 is 1.004 times the top one. The identity path carries it down untouched.
3. He init for the plain stack (s = sqrt(2/256) = 0.088) also keeps its gradient near 1 at init (simulated 0.86 at layer 1). The dots are from the s = 0.01 run. He et al.'s plain nets were in this regime and still degraded.

Residual stacks have their own scale problem, on the forward side. A block adds $x$ and $F(x)$; if the branch output is about as large as its input and roughly uncorrelated with it, the variances add, so every block **doubles** the activation variance. Our simulation with He-initialized branches (the second layer at variance $1/n$, since no ReLU follows it): standard deviation 1.4 after block 1, 29 after block 10, 985 after block 20 and 32,000 after block 30, which is $\sqrt{2}^{30} \approx 32{,}768$. The gradient grows by the same kind of factor on the way back.

The standard fix is to start every branch at zero, so each block begins as the identity. Goyal et al. (2017) initialize the scale $\gamma$ of the last BatchNorm in each residual block (the learned per-feature multiplier BatchNorm applies after normalizing, lesson 6) to 0, which makes the forward and backward signal initially propagate through the identity shortcut; they found it eases optimization early in training and helps most with very large batches. Without BatchNorm, zero-initializing the branch's last weight matrix does the same: in our simulation the standard deviation then stays at 1 through all 30 blocks and the gradient ratio is exactly 1. The branch is not stuck: its last layer gets a nonzero gradient on the first step, and once it is nonzero the earlier layer starts learning too.

> **key:** A residual block computes $x + F(x)$. The identity path makes doing nothing easy to learn and gives the gradient a direct route to every layer. Start each branch near zero so that a deep stack begins as one identity map rather than a variance amplifier.

Transformers, the architecture behind modern language models, put a residual connection around each of their two kinds of sublayer (attention and feed-forward), together with LayerNorm (lesson 6), which rescales each example's activations to mean 0 and variance 1. Where the norm goes matters. The original **Post-LN** design normalizes after the addition, $x_{l+1} = \mathrm{LN}(x_l + F(x_l))$, so the norm sits on the main path. **Pre-LN** normalizes inside the branch, $x_{l+1} = x_l + F(\mathrm{LN}(x_l))$, leaving the identity path clean. Xiong et al. (2020) show that at initialization Post-LN has large expected gradients for the parameters near the output, which is why it needs learning rate warmup (lesson 4), while Pre-LN's gradients are well-behaved: without warmup it reached comparable results in less training time. GPT-2 moved its LayerNorms to the input of each sublayer, the Pre-LN layout.

**Quiz:** A 56-layer plain network ends training with higher *training* error than a 20-layer one built the same way. What does that tell you?
A. It is overfitting, so it needs more regularization
B. The deeper net is harder to optimize: a solution as good as the 20-layer one exists, but SGD does not find it
C. The 56-layer net has too few parameters to fit the data
D. The test set is too small to compare the two

*Answer:* B. The deeper net is harder to optimize: a solution as good as the 20-layer one exists, but SGD does not find it. Overfitting lowers training error and raises test error. Higher training error despite more capacity is an optimization failure: copying the 20-layer net and adding identity layers would match it. Residual connections make that identity solution easy to reach.

**Quiz:** You stack 100 residual blocks with He-initialized branches and see the activation scale grow about 1.4x per block at init. What is the standard fix?
A. Replace every identity shortcut with a learned projection
B. Lower the learning rate by 100x
C. Initialize the last layer (or last BatchNorm gamma) of each branch to zero, so every block starts as the identity
D. Remove the ReLU from each branch

*Answer:* C. Initialize the last layer (or last BatchNorm gamma) of each branch to zero, so every block starts as the identity. Adding a branch output about as large as the input doubles the variance, so the scale grows by sqrt 2 per block. Zero-initializing the branch's last scale makes F(x) = 0 at the start; Goyal et al. do this with the last BatchNorm gamma. A lower learning rate does not change the forward pass at init.

## Lesson 3: Optimizers: momentum, Adam and decoupled weight decay

Plain stochastic gradient descent (SGD) moves every weight by $-\eta g$, where $\eta$ is the **learning rate** and $g$ the gradient of the loss on a mini-batch. Two problems show up in practice. Gradients are noisy from batch to batch, and different weights get gradients of wildly different size, so one learning rate is too large for some weights and too small for others.

**Momentum** handles the noise. PyTorch's `SGD` keeps a buffer $b$ per weight: $b_t = \mu b_{t-1} + g_t$ (with $b_1 = g_1$), then steps by $-\eta b_t$. The name comes from physics: like a ball rolling downhill, $b$ acts as a velocity that keeps its old direction, and the momentum coefficient $\mu$ sets how much of it survives each step. Gradient components that point the same way every step add up; components that flip sign cancel out. With a constant gradient, the buffer after $t$ steps is $g$ times the geometric series $1 + \mu + \dots + \mu^{t-1}$, which sums to $(1-\mu^t)/(1-\mu)$ and grows toward $g/(1-\mu)$, so $\mu = 0.9$ amplifies a consistent direction up to 10 times.

**Animation: Momentum buffer under a constant gradient (in units of g)**
1. mu = 0: no memory, every step is just the current gradient.
2. mu = 0.9: the buffer is 1.9 g at step 2, 6.5 g at step 10 and 9.95 g at step 50, approaching the limit 10 g. The effective learning rate along a steady direction is 10x the nominal one.
3. mu = 0.95 doubles the ceiling to 20 g and takes longer to get there. Raising momentum is partly the same as raising the learning rate.

**Adam** (Kingma and Ba, 2014; the name comes from *adaptive moment estimation*) handles the scale problem. Per weight it keeps two **exponential moving averages**: $m$ of the gradient and $v$ of the squared gradient. The update $m_t = \beta_1 m_{t-1} + (1-\beta_1) g_t$ keeps a fraction $\beta_1$ of the old average and mixes in $1-\beta_1$ of the new gradient, so a gradient from $k$ steps ago counts with weight shrinking like $\beta_1^k$. The average therefore covers roughly the last $1/(1-\beta)$ steps: about 10 for $\beta_1 = 0.9$, about 1000 for $v$'s $\beta_2 = 0.999$. In statistics terms $m$ estimates the gradient's mean, its first moment, and $v$ its mean square, its second moment, hence the name. Adam steps along $m/\sqrt{v}$, the average gradient divided by its typical size.

Both averages start at 0, which biases them toward 0 early on. With a constant gradient $g$, $m_t$ is $(1-\beta_1)\,g$ times the geometric series $1 + \beta_1 + \dots + \beta_1^{t-1}$, which sums to $(1-\beta_1^t)/(1-\beta_1)$, so $m_t = (1-\beta_1^t)\,g$. Dividing by $1-\beta_1^t$ gives back exactly $g$; $v$ is corrected the same way with $1-\beta_2^t$. This division is **bias correction**. The small $\epsilon$ keeps the division safe when $v$ is near 0. The paper's defaults, also PyTorch's, are $\eta = 10^{-3}$, $\beta_1 = 0.9$, $\beta_2 = 0.999$, $\epsilon = 10^{-8}$.

$$
m_t=\beta_1 m_{t-1}+(1-\beta_1)g_t,\quad v_t=\beta_2 v_{t-1}+(1-\beta_2)g_t^2,\quad \theta_t=\theta_{t-1}-\eta\,\frac{m_t/(1-\beta_1^t)}{\sqrt{v_t/(1-\beta_2^t)}+\epsilon}
$$
*Adam, per weight. The ratio is roughly mean gradient over RMS gradient, so the step has size about eta whatever the gradient's units.*

**Animation: Three Adam steps on one weight (lr 0.001)**
1. Step 1, g = 0.5. The raw averages are tiny: m = 0.05 and v = 0.00025, because they start at 0 and only 10 percent and 0.1 percent of g got in.
2. Bias correction divides by 1 - 0.9 = 0.1 and 1 - 0.999 = 0.001, recovering m_hat = 0.5 and v_hat = 0.25. The step is lr x 0.5 / 0.5 = 0.001. Without correction it would be 0.00316, over 3x too large.
3. Step 2, g = -0.1. The sign flipped, so m drops to 0.035 (m_hat 0.184) while v_hat stays 0.130. The step shrinks to 0.000511: disagreeing gradients mean a smaller, more cautious move.
4. Step 3, g = 0.4. m_hat = 0.264 and v_hat = 0.140 give a step of 0.000705. Each step here stays at or below about lr; in general Adam's step is typically about lr, whatever the raw gradient size.

**Predict:** Two weights get gradients of 100 and 0.01 on the first step. With lr = 0.001, how big is each one's step under SGD and under Adam?

*Answer:* SGD steps $0.1$ and $0.00001$, a 10,000x difference. Adam steps $0.001$ for both: on step 1 bias correction gives $\hat m = g$ and $\hat v = g^2$, so the step is exactly $\eta \, g/(|g|+\epsilon)$. The paper calls this invariance to diagonal rescaling of the gradients: multiplying one weight's gradients by a constant does not change its step size. This is why Adam is forgiving about the learning rate.

**Weight decay** shrinks weights toward zero every step to fight overfitting. With SGD, adding the L2 penalty $\tfrac{\lambda}{2}\|\theta\|^2$ (the strength $\lambda$ times half the sum of the squared weights $\theta$) to the loss is the same as shrinking weights directly: its gradient is $\lambda\theta$, so each step subtracts $\eta\lambda\theta$, which multiplies every weight by $1 - \eta\lambda$. Loshchilov and Hutter showed this equivalence breaks for Adam: the penalty gradient $\lambda\theta$ gets divided by $\sqrt{v}$ like everything else, so weights with large gradients are barely decayed. **AdamW**, Adam with decoupled weight decay, separates the two: it applies $\theta \leftarrow \theta - \eta\lambda\theta$ separately, outside the adaptive ratio. In PyTorch, `Adam(weight_decay=...)` is the coupled L2 form and `AdamW` (default `weight_decay=0.01`) is the decoupled one.

**Animation: How much decay each weight gets in 1000 steps (lr 1e-3, lambda 0.01)**
1. Adam with L2 in the gradient. Simulated average shrink of a weight starting at 1, with zero-mean noisy gradients. A weight with tiny gradients loses 74 percent; one with large gradients is not decayed at all (about 0 percent).
2. AdamW. Every weight shrinks by the same 0.995 percent, which is 1 - (1 - lr x lambda)^1000, independent of its gradient scale. Simplified: real training adds a loss gradient on top.

> **key:** Adam's step is about **lr in size regardless of gradient scale**. That is its strength, and also why L2 regularization inside Adam misbehaves. Use AdamW when you want weight decay with an adaptive optimizer.

Adam's per-weight adaptivity costs memory: it stores two extra numbers for every parameter, $m$ and $v$. In fp32 that is 4 bytes for the weight, 4 for its gradient and 8 for Adam's state, **16 bytes per parameter**; SGD with momentum keeps one buffer, 12 bytes. Lesson 5 shows that mixed precision does not shrink this count.

Weight decay is normally applied to weight matrices only. Biases and the scale and shift parameters of normalization layers (lesson 6) are usually left alone: Goyal et al. did not decay BatchNorm's $\gamma$ and $\beta$, and PyTorch's optimizer docs show a bias group with `weight_decay` 0. Every PyTorch optimizer accepts **parameter groups**, a list of dicts, each with its own settings:

```
decay    = [p for n, p in model.named_parameters() if p.ndim >= 2]
no_decay = [p for n, p in model.named_parameters() if p.ndim < 2]
opt = torch.optim.AdamW([
    {"params": decay, "weight_decay": 0.01},
    {"params": no_decay, "weight_decay": 0.0},  # biases, norm gamma and beta
], lr=3e-4)
# model = Linear(784, 256), LayerNorm(256), ReLU, Linear(256, 10):
# decay: 2 matrices, 203,264 numbers; no_decay: 4 vectors, 778 numbers
```
*The ndim rule: matrices (2 or more dimensions) get decay, vectors do not. The counts in the comment come from running it on that model.*

> **tip:** **SGD with momentum or AdamW?** Adam-family optimizers are forgiving, which is why Karpathy's recipe starts baselines with Adam at 3e-4. For ConvNets Karpathy notes a well-tuned SGD almost always slightly beats Adam, but its good learning-rate region is narrower. ResNets were trained with SGD and momentum 0.9; the original Transformer was trained with Adam. `SGD(..., nesterov=True)` gives **Nesterov momentum**, which takes the gradient where momentum is about to carry the weights.

**Quiz:** You switch from `torch.optim.Adam(params, lr=1e-3, weight_decay=0.01)` to `torch.optim.AdamW(params, lr=1e-3, weight_decay=0.01)`. What changes?
A. Nothing; the two classes are aliases
B. Decay is now applied directly as w -= lr x 0.01 x w, instead of being added to the gradient and rescaled by 1/sqrt(v)
C. AdamW disables bias correction
D. AdamW applies decay only to biases

*Answer:* B. Decay is now applied directly as w -= lr x 0.01 x w, instead of being added to the gradient and rescaled by 1/sqrt(v). Adam's weight_decay adds lambda x w to the gradient, which then passes through the m/sqrt(v) ratio. AdamW shrinks the weights in a separate step, so every weight decays at the rate lr x lambda regardless of its gradient history.

**Quiz:** Early in training you notice Adam without bias correction takes steps about 3x larger than lr on step 1. Why?
A. The squared-gradient average v starts near 0 much more strongly than m, so m / sqrt(v) is inflated
B. Momentum accumulates over the first steps
C. epsilon is too large
D. The learning rate warms up automatically

*Answer:* A. The squared-gradient average v starts near 0 much more strongly than m, so m / sqrt(v) is inflated. On step 1, m = 0.1 g and v = 0.001 g squared, so m / sqrt(v) = 0.1 / 0.0316 = 3.16. Dividing by 1 - beta_1 and 1 - beta_2 restores the ratio to 1.

**Quiz:** You train a Transformer with AdamW and weight_decay 0.1 applied to every parameter. Which parameters would you normally move to a group with weight_decay = 0?
A. The attention weight matrices
B. The embedding matrix only
C. None: decay should apply uniformly
D. Biases and the LayerNorm gamma and beta

*Answer:* D. Biases and the LayerNorm gamma and beta. Decay is meant to shrink weight matrices. Biases and normalization gains and shifts are small vectors that set offsets and scales; Goyal et al. excluded BatchNorm's gamma and beta, and PyTorch's docs show a bias group with weight_decay 0. The ndim >= 2 rule separates them.

## Lesson 4: Learning rate: the stability limit, warmup, decay and clipping

The learning rate is the single most important knob. Recall from the ML fundamentals course why too large is fatal: on a 1D quadratic $f(w) = \tfrac{h}{2} w^2$ with curvature $h$ (its second derivative), one gradient step gives $w \leftarrow (1 - \eta h)\,w$, so every step multiplies $w$ by the same factor and the run converges only while that factor stays between -1 and 1. We use $h = 10$ below. This lesson builds on that limit to explain warmup, decay and clipping.

$$
w_t = (1-\eta h)^t\, w_0 \qquad\text{converges iff } |1-\eta h|<1 \iff \eta < \frac{2}{h}
$$
*Stability limit of gradient descent on a quadratic. In words: each step multiplies w by 1 minus eta h, which shrinks w only if its size is below 1: eta below 2 over h, 0.2 here.*

A network has millions of weights, so its loss curves differently in different directions. The ML fundamentals course worked this out on a two-weight bowl: the curvatures are the eigenvalues of the **Hessian**, the matrix of second derivatives, and along each eigenvector gradient descent multiplies the error by its own factor $1 - \eta\lambda$. The sharpest direction therefore sets the limit, $\eta < 2/\lambda_{\max}$. A network's Hessian is enormous and changes as training moves, but the same rule holds locally, with $h$ standing for the current largest curvature.

**Predict:** A two-weight bowl $f = 5w_1^2 + 0.5w_2^2$ has curvatures 10 and 1. Run gradient descent with $\eta = 0.21$ from $(1, 1)$. Where is each coordinate after 10 steps?

*Answer:* The stiff coordinate is multiplied by $1 - 0.21 \times 10 = -1.1$ per step, so $|w_1| = 1.1^{10} = 2.59$ and growing: it diverges. The flat one is multiplied by $1 - 0.21 = 0.79$, so $w_2 = 0.79^{10} = 0.095$, converging nicely. One direction past its limit is enough to blow up the whole loss, which is why the largest curvature sets the learning rate.

**Animation: Distance from the minimum on f(w) = 5 w^2 (h = 10)**
1. lr = 0.05: factor 0.5. w goes 1, 0.5, 0.25, 0.125: smooth, steady convergence.
2. lr = 0.15: factor -0.5. w overshoots and flips sign each step (1, -0.5, 0.25) but still shrinks just as fast.
3. lr = 0.19: factor -0.9. Barely stable: after 6 steps w is still 0.53. Training near the limit looks like a loss that bounces and decreases slowly.
4. lr = 0.21: factor -1.1. Past 2 / h = 0.2, every step overshoots further: 1, -1.1, 1.21, -1.33. This is divergence, the loss going to NaN.

Two practical consequences follow. First, the best learning rate is usually just below the edge of stability, so a factor of 2 too high can be the difference between fast training and NaN: once values overflow to infinity, operations like infinity minus infinity produce a value that is not a number, and it then spreads to every weight. Second, the network changes most rapidly early in training, when weights are random, and a learning rate that is fine later can be too large then. That is the motivation for **warmup**: start with a small learning rate and ramp up.

Goyal et al. (2017) trained ResNet-50, a 50-layer residual image classifier, on ImageNet, about 1.28 million training images labelled with 1000 classes, using mini-batches up to 8192. They used the **linear scaling rule**: multiply the batch size by $k$, multiply the learning rate by $k$. The reasoning: $k$ small steps at rate $\eta$ move the weights by $\eta$ times the *sum* of $k$ batch gradients, while one step on a batch $k$ times larger uses their *average*, $k$ times smaller. To move as far, the big step needs rate $k\eta$, provided the gradient changes little over those $k$ steps.

From a reference of 0.1 at batch 256, batch 8192 ($k = 32$) gets 3.2. Jumping straight to 3.2 (no warmup) trained but ended about 1.2 points worse in **top-1 error**, the share of validation images whose single highest-scoring class is wrong (24.84 percent, against 23.60 for the batch-256 baseline). So they used **gradual warmup**: start at 0.1 and increase linearly to 3.2 over the first 5 epochs. With it, large-batch training matched small-batch accuracy (23.74 percent top-1 error). Early training is exactly where the rule's assumption fails, because the network is changing fast.

After warmup, the learning rate is usually **decayed** so the model can settle into a minimum instead of bouncing around it. A common choice is cosine annealing (annealing is the metalworking term for cooling slowly) from SGDR, *stochastic gradient descent with warm restarts* (Loshchilov and Hutter), implemented by PyTorch's `CosineAnnealingLR`: it follows half a cosine from the peak down to a floor $\eta_{min}$.

$$
\eta_t=\eta_{min}+\tfrac12(\eta_{max}-\eta_{min})\left(1+\cos\frac{\pi\,T_{cur}}{T_{max}}\right)
$$
*Cosine annealing. Here T_cur counts steps since warmup ended, T_max is the decay length and eta_max is the peak rate. At the start cos 0 = 1 gives the peak, halfway cos(pi/2) = 0 gives the midpoint, and at the end cos(pi) = -1 gives the floor.*

**Animation: Linear warmup then cosine decay (10,000 steps)**
1. Warmup of 500 steps: lr is 0.5 of peak at step 250 and reaches the peak at step 500. Then cosine decay gives 0.85 at step 2875, 0.5 at the midpoint 5250, 0.15 at 7625 and 0 at 10,000.
2. Warmup of 3000 steps. Longer warmup trades early progress for stability; Goyal et al. report their result was robust to the exact warmup length.

A third tool protects against rare huge gradients, for example from an outlier batch: **gradient clipping by norm** (analyzed by Pascanu et al. for recurrent nets, which apply the same weights at every time step and so can multiply a gradient up many times over). PyTorch's `clip_grad_norm_(params, max_norm)` computes one total norm, the square root of the sum of every squared gradient entry, over *all* gradients together and, if it exceeds `max_norm`, multiplies every gradient by `max_norm / (total_norm + 1e-6)`, where the 1e-6 only guards against dividing by zero. The direction of the update is kept; only its length is capped.

**Animation: Clipping by global norm, max_norm = 1**
1. Raw gradients. Layer A has norm 3, layer B has norm 4, so the global norm is sqrt(9 + 16) = 5, five times the limit.
2. clip_grad_norm_ scales everything by 1 / 5 = 0.2. A becomes (0.4, 0.2, -0.4) and B (0.8, 0): global norm 1, same direction as before.
3. Contrast clamping each value to [-1, 1] (clip_grad_value_): A becomes (1, 1, -1) and B (1, 0). The direction changes (cosine similarity, the cosine of the angle to the true gradient: 9 / (5 x 2) = 0.9), and A now dominates.

> **warn:** Clipping must go **after** `loss.backward()`, which computes the gradients, and **before** `optimizer.step()`, which applies the update. Andrej Karpathy (whose training recipe is lesson 8) keeps a list of silent bugs that includes clipping the *loss* instead of the gradients, which simply ignores outlier examples instead of taming their updates.

**Quiz:** Your loss is fine for 200 steps, then spikes to NaN. Halving the learning rate fixes it, but training is now slow. Which change best addresses the cause while keeping speed?
A. Add linear warmup and global-norm gradient clipping, then return to the original peak learning rate
B. Increase the batch size without changing the learning rate
C. Switch the cosine decay to a constant learning rate
D. Lower the momentum to 0

*Answer:* A. Add linear warmup and global-norm gradient clipping, then return to the original peak learning rate. A late spike at an otherwise good learning rate points to occasional oversized steps. Clipping caps those rare steps without slowing ordinary ones, and warmup keeps the early, fast-changing phase stable. Halving the rate everywhere pays the cost on every step.

**Quiz:** Each layer has a single gradient entry: 3 for layer A and 4 for layer B, and max_norm = 1. What does clip_grad_norm_ produce, and what would clip_grad_value_ with a limit of 1 produce?
A. (1, 1) for both: each caps every entry at 1
B. (0.75, 1) and (1, 1): norm clipping divides by the largest entry
C. (0.6, 0.8) and (1, 1): norm clipping keeps the direction, value clipping turns it
D. (0.6, 0.8) for both

*Answer:* C. (0.6, 0.8) and (1, 1): norm clipping keeps the direction, value clipping turns it. The global norm is sqrt(9 + 16) = 5, so clip_grad_norm_ multiplies everything by 1 / 5, giving (0.6, 0.8): norm 1, same direction. clip_grad_value_ clamps each entry to [-1, 1], giving (1, 1), which points at 45 degrees instead of 53 and gives A as much weight as B.

## Lesson 5: Mixed precision: fp16, bf16 and loss scaling

So far every number has been a 32-bit float (fp32). **Mixed precision** training runs most of the math in 16-bit floats instead. Micikevicius et al. (2017) report that this nearly halves memory requirements and, on GPUs with fast 16-bit math, speeds up arithmetic, with no loss of accuracy, provided you handle a few numerical traps. To see the traps you need to know how a float stores a number.

A floating-point number has three fields. A **sign** bit. An **exponent** that picks a power of 2: more exponent bits mean a wider *range*, from tiny to huge. A **mantissa**, the fraction bits that fill in values between consecutive powers of 2: more mantissa bits mean finer *precision*, smaller gaps between neighbouring numbers. The value is roughly $\pm 1.m \times 2^{e}$ for mantissa bits $m$ and exponent $e$.

**Animation: The same numbers in fp32, bf16 and fp16 (bits)**
1. The number 1.0. Sign (c), exponent (a), mantissa (b): fp32 has 1, 8 and 23 bits (the 16 low mantissa bits are not shown), bf16 has 1, 8 and 7, fp16 has 1, 5 and 10. bf16 is fp32 rounded to its top 16 bits.
2. A gradient of 1e-8. fp32 stores it; bf16 stores it as 1.0012e-8. fp16 rounds it to 0: its smallest positive number is 2^-24, about 6e-8.
3. Multiply the loss, and so every gradient, by 1024 first: 1.024e-5 fits in fp16 (as a subnormal, 1.0252e-5). Divided by 1024 in fp32 it gives back 1.0012e-8, 0.1 percent off instead of lost.

The numbers that matter, from `torch.finfo`. **fp16** (IEEE half precision) has a largest value of 65,504 and a smallest *normal* value of $2^{-14} \approx 6.1 \times 10^{-5}$. Below that, **subnormal** numbers, which give up leading mantissa bits and so precision, reach down to $2^{-24} \approx 6.0 \times 10^{-8}$; anything smaller rounds to 0. **bf16** (bfloat16) keeps fp32's 8 exponent bits, so its range matches fp32, up to about $3.4 \times 10^{38}$, but with 7 mantissa bits the gap between 1 and the next number is $2^{-7} = 0.0078$, against $2^{-10} \approx 0.00098$ for fp16 and $1.2 \times 10^{-7}$ for fp32.

**Trap 1: gradients underflow** (round to zero because they are too small). In Micikevicius et al.'s histogram of activation gradients from the SSD (Single Shot Detector) object detection network, 67 percent were exactly zero and much of the rest lay below fp16's range, yet values between $2^{-27}$ and $2^{-24}$ mattered for training. The fix is **loss scaling**: multiply the loss by a factor $S$ before `backward()`. By the chain rule every gradient is multiplied by the same $S$, which shifts them up into fp16's range for the cost of one multiply. Before the optimizer uses them, divide the gradients by $S$ again (**unscale**) in fp32. That SSD network diverged without scaling and matched fp32 accuracy with $S = 8$; across their networks the authors used constants from 8 to 32K, and many networks needed none.

Too large an $S$ overflows instead: a gradient times $S$ above 65,504 becomes infinity, and an update containing inf or NaN would wreck the weights. Because the right $S$ drifts during training, PyTorch's `GradScaler` adjusts it automatically, as the paper suggested. It starts at $S = 65{,}536$ ($2^{16}$). Whenever the gradients contain an inf or NaN it **skips** that optimizer step and halves $S$; after 2,000 consecutive clean steps it doubles $S$. A few skipped steps at the start, while $S$ calibrates, are normal ([GradScaler source](https://github.com/pytorch/pytorch/blob/main/torch/amp/grad_scaler.py)).

**Predict:** Gradients survive now. Next the optimizer adds an update of $10^{-4}$ to a weight equal to 1.0. If the weight itself is stored in fp16, what is the result? And after 1,000 such updates?

*Answer:* Still exactly 1.0, both times. Near 1, consecutive fp16 numbers are $2^{-10} \approx 0.00098$ apart, so $1 + 10^{-4}$ rounds back to 1, every time. In fp32 the 1,000 updates give 1.1000. Micikevicius et al. point out that once a weight is about 2,048 times larger than its update, the update can vanish in fp16. bf16 is worse here: with a spacing of 0.0078, even an update of $10^{-3}$ is lost.

**Animation: Adding 1e-4 per step to a weight of 1.0**
1. Both copies start at 1.0. The update is 1e-4, about a tenth of the gap between neighbouring fp16 numbers near 1.
2. Three steps. The fp32 master moves to 1.0001, 1.0002, 1.0003. The fp16 weight rounds back to 1.0 after every addition.
3. After 1,000 steps the fp32 copy has moved by 0.1; the fp16 copy has not moved at all. Computed with PyTorch on CPU.

**Trap 2: updates get swamped.** The fix is an **fp32 master copy** of the weights: the forward and backward passes use a 16-bit copy, but the optimizer adds each update to the fp32 master, which can hold $1 + 10^{-4}$. On a Mandarin speech recognition model, updating fp16 weights directly cost about 80 percent relative accuracy, while the fp32 master matched fp32 training. **Trap 3**, long sums losing digits, is handled by hardware that multiplies in 16 bits but accumulates the running sum in fp32. In PyTorch, `torch.autocast` does the bookkeeping: the model's parameters stay fp32 (do not call `.half()` on the model), and inside the autocast region ops such as matrix multiplies run in 16 bits while ops like reductions stay in fp32.

```
scaler = torch.amp.GradScaler("cuda")         # S starts at 65536
for x, y in loader:
    opt.zero_grad()
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = F.cross_entropy(model(x), y)  # matmuls run in fp16
    scaler.scale(loss).backward()            # grads are S times too big
    scaler.unscale_(opt)                     # divide by S, in place
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    scaler.step(opt)    # skips the step if any grad is inf or NaN
    scaler.update()     # halve S after a skip, double after 2000 clean steps
    sched.step()
```
*The mixed precision step, following the PyTorch AMP examples. We ran it with device "cpu" (fp16 autocast on CPU, no timings measured); on an NVIDIA GPU you use "cuda" as shown.*

> **warn:** Clip **after** `scaler.unscale_(opt)`, or `clip_grad_norm_` sees gradients multiplied by $S$. In our CPU run the true norm 0.534 looked like 35,015 (0.534 x 65,536); clipping cut it to 1 and the scaler divided by 65,536 again, leaving norm $1.5 \times 10^{-5}$. With this bug SGD was still at validation loss 2.31 (chance) after 300 steps, against 0.18 done right. AdamW hid most of it (0.28 vs 0.26), since its step ignores gradient scale.

**bf16 usually needs no loss scaler.** Its exponent range is fp32's, so a gradient of $10^{-8}$ survives (1.0012e-8 above) and underflow is rarely a problem; PyTorch's AMP docs note that bf16 mixed precision on CPU uses only `autocast`, no `GradScaler`. The price is precision, 7 mantissa bits instead of fp16's 10, so the fp32 master weights matter even more, and autocast keeps them.

Now the memory arithmetic. Training with Adam in fp32 keeps the weight, its gradient and Adam's $m$ and $v$ (lesson 3), 4 bytes each: **16 bytes per parameter** before any activations. Mixed precision does not shrink this. The ZeRO paper (Rajbhandari et al.) counts an fp16 copy of the weights (2 bytes), fp16 gradients (2), and in fp32 the master weights, $m$ and $v$ (12): again **16 bytes**. With `torch.autocast` as above the layout differs but not the total: parameters and their gradients stay fp32 (4 + 4) and the 16-bit copies are made on the fly. So GPT-2's 1.5 billion parameters need at least 24 GB, against 3 GB for the fp16 weights alone. The saving is in the **activations** stored for the backward pass (the prereq course's activation memory), which are kept in 16 bits; Micikevicius et al. note that activations dominate training memory, so the total roughly halves.

**Quiz:** In an fp16 AMP loop you call `clip_grad_norm_(params, 1.0)` right after `scaler.scale(loss).backward()`, then `scaler.step(opt)`, with no `unscale_`. The scale is 65,536. What happens?
A. Nothing: scaler.step unscales before anything else touches the gradients
B. The step is skipped because clipping scaled gradients produces NaN
C. Clipping only changes behaviour once the scale drops below 1
D. Clipping sees gradients 65,536 times too large, cuts nearly every step to norm 1, and after unscaling the optimizer gets gradients of norm about 1/65,536

*Answer:* D. Clipping sees gradients 65,536 times too large, cuts nearly every step to norm 1, and after unscaling the optimizer gets gradients of norm about 1/65,536. clip_grad_norm_ reads whatever is in .grad. Before unscale_ that is S times the true gradient, so the norm almost always exceeds 1 and gets cut to 1; scaler.step then divides by S. With SGD the steps become tiny and training stalls; Adam's scale invariance hides much of it.

**Quiz:** Your gradients include many values around 1e-9 and you want to avoid a loss scaler. Which format works, and what does it give up?
A. fp16, because subnormals reach down past 1e-9
B. bf16: fp32's exponent range keeps 1e-9 representable, at the cost of only 7 mantissa bits (spacing 0.0078 near 1)
C. fp16, because it has more mantissa bits than bf16
D. Either one: both have 8 exponent bits

*Answer:* B. bf16: fp32's exponent range keeps 1e-9 representable, at the cost of only 7 mantissa bits (spacing 0.0078 near 1). fp16's smallest positive number is 2^-24, about 6e-8, so 1e-9 rounds to 0 unless the loss is scaled. bf16 keeps fp32's 8 exponent bits, so range is not the problem; precision is, which is why the weights stay in fp32.

**Quiz:** Roughly how much memory do the weights, gradients and Adam state of a 7-billion-parameter model need in mixed precision training, before activations?
A. 14 GB
B. 28 GB
C. 112 GB
D. 56 GB

*Answer:* C. 112 GB. 16 bytes per parameter: fp16 weights and gradients (2 + 2) plus fp32 master weights, m and v (4 + 4 + 4). 16 x 7e9 = 112e9 bytes. Only the fp16 weights alone would be 14 GB.

## Lesson 6: BatchNorm, LayerNorm, RMSNorm and dropout: train vs eval mode

**Normalization layers** re-standardize activations inside the network (shift them to mean 0 and scale them to variance 1), which makes training much less sensitive to initialization and learning rate. Ioffe and Szegedy's Batch Normalization paper reports that it allows much higher learning rates and matched the accuracy of their baseline image classifier in 14 times fewer training steps. The trick is in *which* numbers get averaged.

Take a mini-batch of 4 examples with 3 features each (rows are examples, columns are features). **Batch norm** normalizes each feature (column) using the mean and variance over the batch. **Layer norm** (Ba, Kiros, Hinton) normalizes each example (row) over its own features. Both then apply a learned per-feature scale $\gamma$ and shift $\beta$ (a new $\beta$, unrelated to Adam's) so the network can undo the normalization if it helps.

$$
\hat{x}=\frac{x-\mu}{\sqrt{\sigma^2+\epsilon}},\qquad y=\gamma\,\hat{x}+\beta
$$
*Shared form of BatchNorm and LayerNorm: subtract the mean mu (not lesson 3's momentum), divide by the standard deviation, then rescale. They differ only in what mu and sigma squared are averaged over. PyTorch default eps is 1e-5, which keeps a zero variance from dividing by zero.*

**Animation: BatchNorm, LayerNorm and RMSNorm on a 4 x 3 batch**
1. Raw activations. Feature f3 lives on a scale 5 to 10 times larger than f1 and f2.
2. BatchNorm: per column, mean (4, 3, 25) and biased variance (5, 5, 125), dividing by 4. Every column now has mean 0 and variance 1, so the features are comparable.
3. LayerNorm: per row instead. Example 1 has mean 5 and variance 14, giving (-1.07, -0.27, 1.34). Each example is normalized on its own; no other example in the batch affects it.
4. RMSNorm: per row like LayerNorm, but without subtracting the mean. Example 1 is divided by its root mean square sqrt((1 + 16 + 100) / 3) = 6.24, giving (0.16, 0.64, 1.60). Nothing is re-centered, so no entry turns negative.

BatchNorm's dependence on the batch creates a train/eval difference. During training it uses the current batch's statistics and also updates running averages: `running = (1 - momentum) * running + momentum * batch_stat`, with PyTorch's default momentum 0.1. This is an exponential moving average like Adam's, but here `momentum` is the weight on the *new* batch value, the opposite of the optimizer's $\mu$. From initial values 0 and 1, our batch moves the running mean to $0.9 \times 0 + 0.1 \times (4, 3, 25) = (0.4, 0.3, 2.5)$. PyTorch normalizes with the biased batch variance but stores the unbiased one, dividing by 3 instead of 4, because deviations from a mean fitted to those same 4 values come out slightly too small on average. For f1 that is $20/3 = 6.67$, so the running variance becomes $0.9 \times 1 + 0.1 \times 6.67 = 1.57$, and (1.57, 1.57, 17.57) over the three features. At **eval** time the layer uses these running averages, never the batch.

> **warn:** Forgetting `model.eval()` before validation or inference leaves BatchNorm using batch statistics, so predictions change with whatever else is in the batch. With a single example, BatchNorm1d (for flat feature vectors) in train mode raises `Expected more than 1 value per channel when training`. LayerNorm has no such split: its paper notes it performs exactly the same computation at training and test time, which is one reason Transformers (lesson 2) use it.

**RMSNorm** (Zhang and Sennrich, 2019) simplifies LayerNorm: it skips the mean subtraction and the shift $\beta$, divides each example's features by their **root mean square**, $\mathrm{RMS}(x) = \sqrt{\tfrac{1}{n}\sum_i x_i^2}$ (plus a small $\epsilon$ inside the root), then multiplies by $\gamma$. The authors hypothesized that LayerNorm's re-centering is dispensable and found comparable accuracy with 7 to 64 percent less running time. When the features already have mean 0, RMSNorm and LayerNorm agree. PyTorch provides it as `torch.nn.RMSNorm`.

For images, `BatchNorm2d` takes a tensor of shape (N, C, H, W): N examples, C channels (feature maps), height H and width W. It computes one mean and variance **per channel** over the N, H and W positions. With a batch of 8 images, 16 channels and 32 by 32 pixels, each channel's statistics come from 8 x 32 x 32 = 8,192 numbers, and the layer holds 16 values each of $\gamma$, $\beta$, running mean and running variance. PyTorch's docs call this Spatial Batch Normalization.

> **tip:** Why BatchNorm helps is still debated. Ioffe and Szegedy motivated it as reducing *internal covariate shift*, the drift in each layer's input distribution as earlier layers change. Santurkar et al. (2018) found that this distributional stability has little to do with its success and argue instead that BatchNorm makes the loss landscape significantly smoother, so gradients are more predictive and training is faster and more stable.

**Dropout** (Srivastava et al.) is a regularizer: during training it zeroes each activation independently with probability $p$, so the network cannot rely on any single unit. PyTorch implements *inverted* dropout: survivors are scaled by $1/(1-p)$ during training. Each unit survives with probability $1-p$, so its expected output is $(1-p) \times x/(1-p) = x$: the expected value of each activation is unchanged and eval mode is just the identity. The default is $p = 0.5$.

**Animation: Inverted dropout with p = 0.5**
1. Six activations from one example; they sum to 6.3.
2. Training: a fresh random mask keeps units 0, 2 and 3 and drops the rest (each with probability 0.5).
3. Survivors are scaled by 1 / (1 - 0.5) = 2: output (2.4, 0, 4.0, 1.6, 0, 0). This sample sums to 8.0, but averaged over masks each unit's expected output equals its input.
4. Eval mode (model.eval()): dropout is the identity and the output equals the input. No rescaling is needed at test time because it was done during training.

> **key:** BatchNorm and Dropout behave **differently in train and eval mode**. `model.train()` and `model.eval()` flip that switch for every such layer at once; forgetting either one is among the most common silent bugs in practice.

**Quiz:** You validate a model with BatchNorm but forget `model.eval()`. Validation accuracy changes when you change the validation batch size. Why?
A. Dropout is still active and BatchNorm is unaffected
B. The running averages are reset at every forward pass
C. Gradients are being computed during validation
D. BatchNorm normalizes with each validation batch's own statistics, so each prediction depends on the other examples in its batch

*Answer:* D. BatchNorm normalizes with each validation batch's own statistics, so each prediction depends on the other examples in its batch. In train mode BatchNorm uses the current batch mean and variance, so changing the batch composition or size changes each example's output. It also keeps updating the running statistics with validation data. In eval mode it uses the fixed running averages.

**Quiz:** You train a model whose batches have only 2 examples per GPU and see unstable results. Which normalization is the natural fix?
A. BatchNorm with momentum 0.01
B. LayerNorm, since its statistics come from each example alone
C. Increase dropout to 0.9
D. Remove the learned gamma and beta

*Answer:* B. LayerNorm, since its statistics come from each example alone. Batch statistics from 2 examples are extremely noisy. LayerNorm's mean and variance are computed over one example's features, so batch size does not matter. The LayerNorm paper names batch-size dependence as the limitation it was designed to remove. For convolutional nets, GroupNorm or BatchNorm synchronized across GPUs are the usual alternatives.

## Lesson 7: Batch size, gradient accumulation and tuning hyperparameters

Three practical questions come before a real run: how big a batch, what to do when that batch does not fit in memory, and how to find a learning rate without guessing. Start with the batch. The ML fundamentals course showed that mini-batch gradient noise falls only as $1/\sqrt{B}$ in the batch size $B$. Larger batches also use the hardware better: as long as it is not saturated, doubling the batch adds little time per step, so the number of examples processed per second goes up.

Google Research's *Deep Learning Tuning Playbook* sums up the trade-off. Doubling the batch can halve the number of steps needed, **perfect scaling**, but only up to a **critical batch size**; beyond it extra examples per step bring diminishing returns, and eventually no reduction in steps at all. So batch size governs training *speed*; the playbook advises against tuning it for validation accuracy and calls the largest batch the hardware supports a good rule of thumb. Two caveats. Goyal et al.'s linear scaling rule (lesson 4) held on ImageNet up to about 8,192 images per batch, beyond which accuracy degraded rapidly. And Keskar et al. present evidence that large-batch training tends to converge to **sharp minima**, narrow valleys of the loss that generalize worse. Changing the batch size means re-tuning the learning rate and regularization.

When the batch you want does not fit in memory, **gradient accumulation** fakes it: run $N$ smaller **micro-batches**, call `backward()` on each (gradients add up in `.grad`, the same accumulation behind lesson 8's missing `zero_grad` bug), then take one optimizer step and zero the gradients. The catch is scale. Each micro-batch loss is already a mean over its own examples, so to get the mean over all of them you must divide each micro-batch loss by $N$.

**Animation: Accumulating two micro-batches, with and without dividing by N**
1. Reference: the loss 0.5 (w x)^2 averaged over all 4 examples has gradient mean(w x^2) = (1 + 4 + 9 + 16) / 4 = 7.5 at w = 1.
2. Micro-batch (1, 2): its mean loss has gradient (1 + 4) / 2 = 2.5. Divided by N = 2, it adds 1.25 to w.grad.
3. Micro-batch (3, 4): gradient (9 + 16) / 2 = 12.5, halved to 6.25. w.grad = 7.5, exactly the full-batch gradient, and one step is taken.
4. Forget the division and w.grad = 2.5 + 12.5 = 15, twice the true gradient: SGD steps as if lr were 0.2. With N = 8 micro-batches it would be 8x.

> **warn:** Accumulation is exactly equivalent only for layers that treat examples independently. **BatchNorm** computes statistics per micro-batch: with examples (1, 2, 3, 4) in one batch it normalizes the value 2 to -0.45, but in the micro-batch (1, 2) it becomes +1.00. The playbook also notes that accumulation gives no throughput benefit, since it runs the same small batches; it only changes the effective batch size.

Now the learning rate, the hyperparameter to tune first. Search it on a **log scale**: the CS231n notes sample `learning_rate = 10 ** uniform(-6, 1)` because its effect is multiplicative; adding 0.01 changes everything at 0.001 and almost nothing at 10. A quick way to find the right decade is the **learning rate range test** (Smith, 2015): one short run in which the learning rate rises steadily from tiny to huge, noting where the training metric starts to improve and where it turns ragged or gets worse. Smith ramps linearly over a few epochs and reads accuracy. Below we ramp geometrically (multiply by a constant every step), so each decade gets equal time, and watch the smoothed loss.

```
model = make_mlp()                       # 784-256-256-10, ReLU
opt = torch.optim.AdamW(model.parameters(), lr=1e-6)
lo, hi, steps = 1e-6, 1.0, 300
gamma = (hi / lo) ** (1 / (steps - 1))   # lr grows by this factor per step
avg, best, log = 0.0, float("inf"), []
for i in range(steps):
    lr = lo * gamma ** i
    for g in opt.param_groups:
        g["lr"] = lr
    x, y = next(batches)                 # random batches of 128
    loss = F.cross_entropy(model(x), y)
    opt.zero_grad(); loss.backward(); opt.step()
    avg = 0.9 * avg + 0.1 * loss.item()  # smooth the noisy loss
    smooth = avg / (1 - 0.9 ** (i + 1))  # bias correction, as in Adam
    log.append((lr, smooth)); best = min(best, smooth)
    if i > 10 and smooth > 4 * best:     # loss has blown up: stop
        break
```
*LR range test on MNIST, run on CPU. It stopped after 239 steps, at a learning rate of 0.06.*

**Animation: Range test vs real runs on MNIST (AdamW)**
1. Range test (one run, lr rising every step): smoothed training loss when the rate passed each value. Little happens below 1e-4; the loss drops fastest around 1e-3, bottoms out near 8e-3, and blew up past 0.06.
2. Check: separate 1-epoch runs at each fixed rate (391 steps of 128), validation loss. 3e-3 wins with 0.125; 1e-2 is already worse (0.165), and 0.1 (not shown) reached only 1.57.

**Predict:** The range test's smoothed loss bottomed out at lr = 0.008 and blew up by 0.06. Why not just train at 0.008?

*Answer:* The loss at each point of the test includes all the progress made at earlier, smaller rates, and the loss lags behind the rising rate, so the minimum sits near the edge of instability rather than at the best constant rate. Pick something several times lower, here 1e-3 to 3e-3; the separate runs confirm that 3e-3 beat 1e-2 (validation loss 0.125 vs 0.165). Smith also quotes a rule of thumb that the best rate is within a factor of two of the largest one that converges; treat it as a heuristic, since in our runs 3e-2 still converged (0.261) yet 3e-3, 10 times lower, was clearly better.

With several hyperparameters, how should you spread trials? Bergstra and Bengio (2012) showed that **random search** beats grid search: for most datasets only a few hyperparameters really matter, and which ones differs between datasets. A 3 by 3 grid of 9 trials tests only 3 distinct values of the important one; 9 random trials test 9. We ran exactly that on the MNIST MLP: log10 learning rate in [-4.5, -1], log10 weight decay in [-5, -1], 300 AdamW steps per trial, scored by validation loss. Weight decay barely mattered in such short runs (at a stable learning rate the grid's three decay values changed the loss by less than 0.01), so the search was effectively one-dimensional.

**Animation: 9 grid trials vs 9 random trials, sorted by learning rate**
1. The 3 by 3 grid: 9 trials, but only 3 distinct learning rates. Each value is repeated 3 times with different weight decays.
2. Grid results: at the two stable learning rates the three decays score almost the same, so most of the budget re-measured the same 3 rates. Best: 0.159 at 10^-2.75.
3. 9 random trials (NumPy default_rng(0)): 9 distinct learning rates, 4 of them in the good region between 10^-2.6 and 10^-1.9.
4. Random search found 0.133 at 10^-2.38, better than the grid's best 0.159, for the same 9 trials.

The playbook also gives a discipline for *what* to tune. For each round of experiments, sort the hyperparameters into **scientific** ones, whose effect you are measuring (say, the number of layers); **nuisance** ones, which must be re-optimized for every value of the scientific ones to make the comparison fair (the learning rate almost always, since its best value depends on the architecture); and **fixed** ones, held constant, which limit what you can conclude. Start from a simple configuration and add one change at a time, keeping it only when the evidence supports it, the same incremental spirit as lesson 8's recipe.

> **key:** Batch size sets the speed; the learning rate decides whether you train at all. Tune the learning rate first, on a log scale: a range test finds the decade, random trials refine it. When you accumulate gradients, divide each micro-batch loss by the number of micro-batches.

**Quiz:** You accumulate gradients over 8 micro-batches but forget to divide each loss by 8. What is the effect with SGD?
A. Each step uses 8 times the mean gradient, so the effective learning rate is 8 times higher
B. Nothing, since each micro-batch loss is already a mean
C. The gradient is 8 times smaller than intended
D. BatchNorm statistics become averages over all 8 micro-batches

*Answer:* A. Each step uses 8 times the mean gradient, so the effective learning rate is 8 times higher. backward() adds into .grad, so 8 undivided micro-batch means sum to 8 times the mean gradient. SGD's step is lr times that, as if lr were 8x. Adam would mostly hide it, because its step ignores gradient scale.

**Quiz:** Of three hyperparameters, only the learning rate matters much. With 27 trials, how many distinct learning rates does a 3 x 3 x 3 grid try, and how many does random search try?
A. 3 and 27
B. 27 and 27
C. 9 and 27
D. 3 and 9

*Answer:* A. 3 and 27. The grid repeats each of its 3 learning rates for all 9 combinations of the other two. Random search draws a fresh value of every hyperparameter per trial, so all 27 learning rates differ. That is Bergstra and Bengio's low effective dimensionality argument.

**Quiz:** You double the batch size from 256 to 512 and keep everything else. According to the tuning playbook, what most needs re-tuning?
A. Nothing: batch size only affects speed
B. Only the number of epochs
C. Only the random seed
D. The optimizer hyperparameters (learning rate, momentum) and the regularization strength

*Answer:* D. The optimizer hyperparameters (learning rate, momentum) and the regularization strength. The playbook says the best values of most hyperparameters are sensitive to the batch size, and names optimizer and regularization hyperparameters as the ones that interact most strongly with it.

## Lesson 8: A debugging recipe: loss at init, overfit one batch, read the curves

Karpathy's essay *A Recipe for Training Neural Networks* starts from an uncomfortable observation: neural net training *fails silently*. A wrong flip in data augmentation (randomly flipping, cropping or otherwise altering training inputs to get more varied examples), a forgotten `zero_grad` (the call that clears the previous step's gradients), a misconfigured learning rate decay usually does not throw an exception; the model just trains a bit worse. The defense is a sequence of small checks, each of which has a known correct answer.

**Animation: The recipe: grow complexity one verified step at a time**
1. Look at the data first: duplicates, label noise, class balance. Most bugs downstream are cheaper to find here.
2. Build the full train/eval loop with a simple model. Fix the random seed, verify the loss at init, and train an input-independent baseline (inputs set to zero) that the real model must beat.
3. Overfit a single batch of as few as two examples to near-zero loss as part of the skeleton, then make a model big enough to overfit the whole training set. If it cannot, there is a bug or too little capacity.
4. Only then trade training loss for validation loss: more data, augmentation, dropout, weight decay, early stopping. Then tune, and ensemble: average the predictions of several trained models.

**Verify the loss at init.** A classifier's final layer outputs **logits**, one raw score $z_i$ per class (the name is borrowed from logistic regression, where the score is the log-odds, or logit, of the probability). The **softmax** turns them into probabilities, $p_i = e^{z_i} / \sum_j e^{z_j}$: exponentiate so every score is positive, then divide by the total so they sum to 1. If the final layer is initialized so the logits are near zero, every $e^{z_i}$ is about 1, so each of the $C$ classes gets $1/C$, and the cross-entropy, minus the log probability of the correct class, is $-\ln(1/C) = \ln C$: 2.303 for 10 classes, 6.908 for 1000. This one number checks your loss function, your labels and your output layer at once.

**Predict:** A 10-class classifier starts at loss 7.97 instead of 2.30. In our simulation that is what you get when the initial logits have standard deviation 5. What does it tell you, and is it harmful?

*Answer:* The output layer is initialized too large, so the network starts out *confidently wrong* on most examples. The first many steps are spent shrinking the logits rather than learning features; Karpathy calls these hockey-stick loss curves: a steep early drop, then a long flat tail. Our simulation gives mean losses 2.30, 2.73, 7.97 and 15.6 for logit std 0.01, 1, 5 and 10. Scale down the last layer's init (or zero it) until the starting loss is about ln 10.

**Overfit one batch.** Take as few as two examples and train on them repeatedly with a big enough model. The loss should go to (nearly) zero. If it plateaus, something in the pipeline is broken: labels misaligned with inputs, a frozen layer, a wrong sign, or gradients that do not reach the weights. This test costs seconds and rules out a whole class of bugs before you spend hours on full runs.

**Animation: A missing zero_grad silently turns SGD into something else**
1. The loss 0.5 (w - 3)^2 has gradient w - 3 and its minimum at w = 3. Step 1: grad = -2, w moves to 1.2, exactly as intended.
2. Step 2: backward() accumulates, as the PyTorch docs warn. The true gradient is -1.8, but w.grad becomes -2 + -1.8 = -3.8, so w jumps to 1.58 instead of the correct 1.38.
3. Step 3: w.grad = -3.8 + -1.42 = -5.22 and w = 2.10 (correct: 1.54). The stale sum acts like momentum with mu = 1; by step 5 w is 3.35, past the minimum, and it keeps oscillating.

Put together, a correct training step has a fixed order. Each line below exists because of a lesson in this course.

```
model = Net()
for m in model.modules():
    if isinstance(m, nn.Linear):
        nn.init.kaiming_normal_(m.weight, nonlinearity='relu')  # lesson 1
decay = [p for p in model.parameters() if p.ndim >= 2]     # lesson 3:
no_decay = [p for p in model.parameters() if p.ndim < 2]   # no decay on
opt = torch.optim.AdamW([{"params": decay, "weight_decay": 0.01},  # biases, norms
                         {"params": no_decay, "weight_decay": 0.0}], lr=3e-4)

def warmup_then_cosine(opt, warmup, total):  # lesson 4, floor eta_min = 0
    def factor(step):
        if step < warmup:
            return step / warmup
        return 0.5 * (1 + math.cos(math.pi * (step - warmup) / (total - warmup)))
    return torch.optim.lr_scheduler.LambdaLR(opt, factor)
sched = warmup_then_cosine(opt, warmup=500, total=10_000)

for x, y in train_loader:
    model.train()                       # lesson 6: batch stats, dropout on
    opt.zero_grad()
    loss = F.cross_entropy(model(x), y)
    loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)  # lesson 4
    opt.step()
    sched.step()                        # once per step, not per epoch

model.eval()                            # lesson 6: running stats, dropout off
with torch.no_grad():
    val_loss = sum(F.cross_entropy(model(x), y) for x, y in val_loader) / len(val_loader)
```
*Sketch of a training loop. LambdaLR scales the base rate 3e-4 (Karpathy's safe starting point for Adam baselines) by factor(step): 0.5 at step 250, 1 at 500, 0.5 at 5,250, 0 at 10,000, as in lesson 4's plot. Lesson 5 adds mixed precision; lesson 7 shows how to pick the rate.*

**Read the curves.** Plot training and validation loss on the same axes. Both high and flat means underfitting or a bug (go back to overfitting one batch). Training falling while validation turns upward means overfitting (regularize, or stop early on validation loss). Loss going to NaN or spiking means steps too large (lower the learning rate, add warmup or clipping). Karpathy also advises disabling learning rate decay while building baselines, because epoch-based defaults copied from another dataset can silently drive the rate to zero too early.

> **key:** Every check has a **known right answer**: loss at init equals $\ln C$, one batch overfits to about zero, the real model beats an input-independent baseline. Add one piece of complexity at a time and re-check, so when something breaks you know which change did it.

**Quiz:** Your model cannot get the loss on a single batch of 2 examples below 2.1 (10 classes), even with a large model and many steps. What is the most likely conclusion?
A. The model needs dropout
B. There is a bug in the pipeline, such as labels misaligned with inputs or gradients not reaching the weights
C. The learning rate schedule needs a longer cosine decay
D. The validation set is too small

*Answer:* B. There is a bug in the pipeline, such as labels misaligned with inputs or gradients not reaching the weights. A large model should memorize 2 examples almost perfectly. A loss stuck near ln 10 = 2.30 means it is learning almost nothing, which points to a bug in data, loss or gradient flow, not to regularization or tuning.

**Quiz:** Training loss keeps falling, but after epoch 12 validation loss rises steadily. What is the recipe's next move?
A. Increase the learning rate to escape the minimum
B. Re-initialize with He init
C. Regularize: more data or augmentation, dropout, weight decay, or stop early at the best validation loss
D. Remove model.eval() so validation uses batch statistics

*Answer:* C. Regularize: more data or augmentation, dropout, weight decay, or stop early at the best validation loss. Diverging train and validation curves are overfitting, which is exactly what stage 4 (regularize) addresses. Early stopping on validation loss keeps the epoch-12 model while you try stronger regularization.

**Quiz:** You forgot `opt.zero_grad()`. Which symptom matches the codetrace above?
A. Training raises an exception on the second step
B. Steps grow as stale gradients accumulate, acting like momentum with mu = 1, so the weight overshoots and oscillates
C. Gradients become zero after the first step
D. Nothing changes because SGD clears gradients itself

*Answer:* B. Steps grow as stale gradients accumulate, acting like momentum with mu = 1, so the weight overshoots and oscillates. PyTorch's backward() adds into .grad. Without zeroing, each step uses the sum of all past gradients, so on the quadratic w reaches 3.35 by step 5, past the minimum at 3, and no error is raised.

## Lesson 9: Instrumenting a run: gradient norms, update ratios, activation stats

Lesson 8's checks happen before or at the very start of training. Once a run is going, the loss curve is a slow, noisy signal: by the time it shows NaN, the cause is many steps old. A handful of cheap numbers logged every step give earlier and more specific signals. To see them we trained one small network three ways and recorded everything: an MLP with 6 hidden layers of 256 ReLU units on MNIST, SGD with momentum 0.9, batches of 128, 300 steps, on CPU.

**1. Global gradient norm**: the square root of the sum of all squared gradient entries, the same number `clip_grad_norm_` computes and returns (with `max_norm=float('inf')` it measures without clipping). Sudden jumps in it come before divergence.

**2. Update-to-weight ratio** per layer: $\|\Delta W\| / \|W\|$, the size of the step actually taken relative to the weights. Measure the real change by copying the weights before `opt.step()`, since momentum and Adam make it differ from the learning rate times the gradient. The CS231n notes give about $10^{-3}$ as a rough healthy value: much lower suggests the learning rate is too low, much higher that it is too high.

**3. Activation statistics** per layer: the standard deviation of each ReLU's output (lesson 1's signal scale) and the fraction of **dead units**, ReLUs that output 0 for every example in the batch, so their incoming weights get no gradient from it. PyTorch's [forward hooks](https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html) collect these without touching the model: `register_forward_hook(fn)` calls `fn(module, args, output)` every time the module's forward pass runs.

```
stats = {}
def watch(name):
    def hook(module, args, out):
        stats[name] = (out.std().item(),                       # scale
                       (out.amax(0) == 0).float().mean().item())  # dead
    return hook
relus = [m for m in model.modules() if isinstance(m, nn.ReLU)]
for i, r in enumerate(relus):
    r.register_forward_hook(watch(f"relu{i + 1}"))
linears = [m for m in model.modules() if isinstance(m, nn.Linear)]

for step, (x, y) in enumerate(loader):
    loss = F.cross_entropy(model(x), y)      # hooks fill stats
    opt.zero_grad(); loss.backward()
    gnorm = nn.utils.clip_grad_norm_(model.parameters(), float("inf"))
    before = [l.weight.detach().clone() for l in linears]
    opt.step()
    ratios = [((l.weight.detach() - b).norm() / b.norm()).item()
              for l, b in zip(linears, before)]
    log(step, loss.item(), gnorm.item(), ratios, stats,
        opt.param_groups[0]["lr"])
```
*The collector used for the runs below. Each ReLU must be its own module instance for the hooks to tell the layers apart.*

**Animation: Three runs, three dashboards (columns are layers)**
1. Healthy run (He init, lr 0.01), step 299, validation loss 0.19. Activation scale stays between 0.37 and 0.98, few dead units, update ratios 4e-4 to 2e-3, near the 1e-3 guide. The 7th ratio is the output layer, which has no ReLU.
2. Init too small (std 0.01), step 299: the loss is still 2.30, ln 10. The scale shrinks 8 to 9x per layer through layer 4, as lesson 1 predicts; updates are 1e-8 of the weights (frozen), and 88 percent of layer 6 is dead.
3. Learning rate 0.3 (30x the healthy run), step 30, six steps before the loss becomes infinite. Update ratios are 2e-2, 20x the guide, and 40 to 79 percent of units are dead. The activation scale looks fine: no single number catches everything.

The lr 0.3 run also shows the gradient norm's warning. For 30 steps it wandered between 0.4 and 20 while the loss never got below about 1.8. Then it ran away: 3.8 at step 30, then 7.3, 46, 317, 5,620, $1.3 \times 10^{9}$, and infinity at step 36. A gradient norm that multiplies several times over on consecutive steps is worth an alert: here it grew 2x to 7x per step from step 30 to step 33, while the loss stayed under 5 until step 33. By the time the loss prints NaN it is too late.

**Animation: The last steps of the lr 0.3 run**
1. Steps 29 to 31: the loss has only crept from 1.8 to 3.5, but the gradient norm has gone from 1.1 to 7.3 in two steps.
2. Steps 32 and 33: the norm jumps 6x and then 7x per step, and only now does the loss leave its usual range.
3. Steps 34 to 36: overflow. The loss hits infinity at step 36, and the next update would turn every weight into NaN.

What would have saved it? With `clip_grad_norm_(..., max_norm=1.0)` (lesson 4) the same lr 0.3 run trained to validation loss 0.29, but its update ratios stayed around $10^{-2}$ and it finished worse than the healthy run's 0.19: clipping removed the spikes, not the cause. At 10x the healthy rate (0.1) the run survived without clipping (validation loss 0.23), yet 45 percent of layer 1's units were dead by step 299. In both cases the ratio and dead-unit numbers flagged the problem long before the loss did.

Log the **learning rate** itself, too. A scheduler written for epochs but stepped every batch, or the reverse, stretches or squeezes the schedule by the number of batches per epoch, and only the logged rate shows it (lesson 8's warning about copied decay schedules). PyTorch's docs add that calling `scheduler.step()` before `optimizer.step()` skips the first value of the schedule.

**Fix the seed** with `torch.manual_seed`, which seeds every device, but do not expect bit-identical reruns everywhere: PyTorch's [reproducibility notes](https://docs.pytorch.org/docs/stable/notes/randomness.html) say results are not guaranteed across releases, platforms, or CPU versus GPU. On one machine, `torch.backends.cudnn.benchmark = False` and `torch.use_deterministic_algorithms(True)` remove further sources of nondeterminism.

**Checkpoint** the whole training state, not just the weights: the model's `state_dict`, the optimizer's (it holds Adam's $m$ and $v$ and the momentum buffers), the scheduler's, the GradScaler's if you use one, and the step counter. Resuming with fresh optimizer state restarts Adam's averages from zero and the schedule from step 0. With everything saved, a run that spikes at step 50,000 can restart from the step 48,000 checkpoint, perhaps with a lower peak rate or the bad batch skipped, instead of from scratch.

```
torch.save({"step": step,
            "model": model.state_dict(),
            "opt": opt.state_dict(),        # Adam's m and v live here
            "sched": sched.state_dict(),
            "scaler": scaler.state_dict()}, "ckpt.pt")

ckpt = torch.load("ckpt.pt")
model.load_state_dict(ckpt["model"]); opt.load_state_dict(ckpt["opt"])
sched.load_state_dict(ckpt["sched"]); scaler.load_state_dict(ckpt["scaler"])
step = ckpt["step"]
```
*A resumable checkpoint, following the PyTorch tutorial on saving a general checkpoint (which saves the optimizer's state_dict alongside the model's).*

> **key:** Log per step: loss, global gradient norm and learning rate. Log per layer: update-to-weight ratio (about 1e-3), activation std and dead fraction. Each failure in this course has a signature: shrinking scale with depth and ratios near 1e-8 for a bad init; ratios near 1e-2, dead units and a climbing gradient norm for too high a rate.

**Quiz:** A run's loss sits at 2.30 (10 classes) for 300 steps. Every layer's update-to-weight ratio is about 1e-8, and the activation std drops about 8x per layer. Most likely cause?
A. Weights initialized far too small, so the signal and gradients vanish
B. A learning rate 30x too high
C. model.eval() was never called
D. Dropout is too strong

*Answer:* A. Weights initialized far too small, so the signal and gradients vanish. A constant ln 10 loss means the network predicts uniformly. The per-layer scale collapse matches lesson 1's analysis of a too-small init, and ratios of 1e-8 mean the weights are effectively frozen. A too-high rate gives large ratios and climbing gradient norms instead.

**Quiz:** Which logged signal most directly catches a scheduler, written for per-step use, being stepped only once per epoch?
A. The global gradient norm
B. The dead ReLU fraction
C. The learning rate itself
D. The last layer's activation std

*Answer:* C. The learning rate itself. The other signals change only indirectly and slowly. The logged learning rate shows immediately that warmup is crawling or the decay is far too slow.

**Quiz:** You resume a crashed AdamW run from a checkpoint that contains only `model.state_dict()`. What goes wrong?
A. Nothing: AdamW keeps no state between steps
B. The weights are reloaded in fp16
C. Gradients from before the crash are added to the first new step
D. Adam's m and v, its step count and the schedule all restart, so the first steps behave like the start of a new run

*Answer:* D. Adam's m and v, its step count and the schedule all restart, so the first steps behave like the start of a new run. Adam's state lives in the optimizer's state_dict and the schedule's position in the scheduler's. Without them the moment estimates restart at zero and warmup starts over, a different trajectory from the one you interrupted.

## Sources

- [He et al., Delving Deep into Rectifiers (He initialization), 2015](https://arxiv.org/abs/1502.01852)
- [Glorot and Bengio, Understanding the difficulty of training deep feedforward neural networks, 2010](https://proceedings.mlr.press/v9/glorot10a.html)
- [Kingma and Ba, Adam: A Method for Stochastic Optimization, 2014](https://arxiv.org/abs/1412.6980)
- [Loshchilov and Hutter, Decoupled Weight Decay Regularization (AdamW)](https://arxiv.org/abs/1711.05101)
- [Goyal et al., Accurate, Large Minibatch SGD: Training ImageNet in 1 Hour](https://arxiv.org/abs/1706.02677)
- [Loshchilov and Hutter, SGDR: Stochastic Gradient Descent with Warm Restarts](https://arxiv.org/abs/1608.03983)
- [Pascanu et al., On the difficulty of training Recurrent Neural Networks (gradient clipping)](https://arxiv.org/abs/1211.5063)
- [Ioffe and Szegedy, Batch Normalization, 2015](https://arxiv.org/abs/1502.03167)
- [Ba, Kiros and Hinton, Layer Normalization, 2016](https://arxiv.org/abs/1607.06450)
- [Srivastava et al., Dropout: A Simple Way to Prevent Neural Networks from Overfitting (JMLR)](https://jmlr.org/papers/v15/srivastava14a.html)
- [Karpathy, A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/)
- [PyTorch docs: torch.optim.AdamW (with nn.init, BatchNorm, Dropout, clip_grad_norm_ sources)](https://docs.pytorch.org/docs/stable/generated/torch.optim.AdamW.html)
- [He et al., Deep Residual Learning for Image Recognition (ResNet), 2015](https://arxiv.org/abs/1512.03385)
- [Xiong et al., On Layer Normalization in the Transformer Architecture, 2020](https://arxiv.org/abs/2002.04745)
- [Micikevicius et al., Mixed Precision Training, 2017](https://arxiv.org/abs/1710.03740)
- [PyTorch docs: Automatic Mixed Precision examples (GradScaler, unscale_ and clipping)](https://docs.pytorch.org/docs/stable/notes/amp_examples.html)
- [Rajbhandari et al., ZeRO: Memory Optimizations Toward Training Trillion Parameter Models](https://arxiv.org/abs/1910.02054)
- [Zhang and Sennrich, Root Mean Square Layer Normalization, 2019](https://arxiv.org/abs/1910.07467)
- [Santurkar et al., How Does Batch Normalization Help Optimization?, 2018](https://arxiv.org/abs/1805.11604)
- [Smith, Cyclical Learning Rates for Training Neural Networks (LR range test)](https://arxiv.org/abs/1506.01186)
- [Bergstra and Bengio, Random Search for Hyper-Parameter Optimization (JMLR 2012)](https://www.jmlr.org/papers/v13/bergstra12a.html)
- [Google Research, Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook)
- [Keskar et al., On Large-Batch Training for Deep Learning: Generalization Gap and Sharp Minima](https://arxiv.org/abs/1609.04836)
- [CS231n notes: Neural Networks Part 3 (update ratios, hyperparameter search)](https://cs231n.github.io/neural-networks-3/)
