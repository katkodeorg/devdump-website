# Flow matching and rectified flow

Train a network to carry noise to data along straight lines by plain regression, then sample it with Euler and Heun, straighten it with reflow and OT pairs, relate it to diffusion, guide it, and scale it as SD3 does.

Applied AI · Advanced · 12 lessons · about 156 minutes · https://devdump.katkode.com/courses/flow-matching-rectified-flow

Why it matters: Flow matching trains a network to transport noise distributions to data.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Explain the conditional flow matching objective, why it needs no ODE simulation and why its gradients equal the marginal loss
- Explain why crossing training lines make learned paths curve and why that raises the number of solver steps
- Compute Euler, midpoint and Heun steps and compare samplers at equal NFE
- Train a 2D flow from scratch and measure sample quality, path straightness and the effect of OT pairing and reflow
- Convert between noise, data and velocity predictions on OT, VP and VE Gaussian paths
- Apply classifier-free guidance and explain its cost and its quality-diversity tradeoff
- Explain latent flows, DiT and MM-DiT backbones, token counts and SD3's timestep sampling and resolution shift

## Lesson 1: Generating data by following a velocity field from noise

A generative model has to turn samples from an easy distribution (call it $\pi_0$, usually a standard Gaussian) into samples that look like the data distribution $\pi_1$. Flow models do this with an ordinary differential equation (ODE): start at a noise point $z_0$ and move it for one unit of time with a velocity that depends on where you are and when. An ODE gives the rate of change $dz/dt$ as a function of the current point and time; solving it means starting at $z_0$ and adding up many small moves of size velocity times time.

The velocity is a neural network $v_\theta(z, t)$, where $\theta$ stands for the network's weights, the numbers training adjusts. If it is right, the point lands on something that looks like data at $t = 1$. This course uses the convention of the flow matching and rectified flow papers: $t = 0$ is noise and $t = 1$ is data.

$$
\frac{dz_t}{dt} = v_\theta(z_t, t), \qquad z_0 \sim \pi_0 = \mathcal{N}(0, I), \qquad z_1 \approx \text{a sample from } \pi_1
$$
*A continuous normalizing flow (CNF): the network only predicts a velocity; an ODE solver turns velocities into a path. z starts as Gaussian noise with mean 0 and identity covariance I. Normalizing flows are invertible maps between data and a normal distribution; a CNF builds one by following an ODE.*

The old way to train such a model was maximum likelihood, which needs the ODE to be solved (and backpropagated through) on every training step. To score how likely a data point is, the model must run the ODE between that point and noise while also tracking how much the flow stretches or squeezes volume along the way (the instantaneous change of variables formula of Chen et al., 2018). That is slow, and it is why CNFs stayed small for years.

Flow matching ([Lipman et al., 2022](https://arxiv.org/abs/2210.02747)) and rectified flow ([Liu, Gong and Liu, 2022](https://arxiv.org/abs/2209.03003)) are *simulation-free*: training is plain regression of $v_\theta$ onto a velocity you can write down in closed form. The ODE is solved only when you sample, or when you want an exact likelihood at evaluation time.

**Animation: Training is regression; sampling is integration**
1. Training, step 1: draw a noise point, a data point and a random time t, then mix them into a point x_t on the straight line between them. No ODE is solved.
2. Training, step 2: the network sees only x_t and t and is regressed onto the velocity of that line, x1 - x0. This is ordinary supervised learning with a squared loss.
3. Sampling: start from fresh noise and repeatedly step along the network's velocity. Only here do we integrate the ODE, and the number of steps sets the cost.

To see every quantity with real numbers, the course uses a 1D toy problem throughout:

- Source $\pi_0$: standard Gaussian $\mathcal{N}(0, 1)$.
- Target $\pi_1$: two equally likely Gaussian blobs, $\mathcal{N}(-2, 0.5^2)$ and $\mathcal{N}(+2, 0.5^2)$.

$\mathcal{N}(\mu, \sigma^2)$ means a Gaussian with mean $\mu$ and variance $\sigma^2$, so each blob is centred at minus or plus 2 with standard deviation 0.5.

In 1D we can compute the best possible velocity field exactly, so the figures show what a perfectly trained network would do. All numbers come from a NumPy script with fixed seeds.

> **key:** A flow model is a learned velocity field plus an ODE solver. Flow matching makes the *training* of that field as cheap as regression; the *sampling* cost is the number of solver steps.

**Quiz:** Why was maximum-likelihood training of continuous normalizing flows expensive compared with flow matching?
A. The loss required simulating the ODE (and backpropagating through it) on every training step
B. The network had to output a full probability density instead of a velocity
C. Maximum likelihood cannot be used with Gaussian noise
D. It needed a discriminator network as in a GAN

*Answer:* A. The loss required simulating the ODE (and backpropagating through it) on every training step. Likelihood training of a CNF integrates the ODE inside the training loop. Flow matching regresses the network onto a closed-form target velocity at a sampled point, so no simulation happens during training.

## Lesson 2: The training target: straight lines and their velocity

Pick a noise sample $x_0$ and a data sample $x_1$ independently. Rectified flow joins them with the straight line $x_t = (1-t)x_0 + t\,x_1$. The name says what it is after: to rectify means to straighten, and the method aims for a flow whose paths are straight lines. Differentiate with respect to $t$: $(1-t)x_0$ gives $-x_0$ and $t\,x_1$ gives $x_1$, so the velocity along that line is a constant, $x_1 - x_0$.

The network sees a point $x_t$ and the time $t$, and is trained to output that velocity:

$$
\mathcal{L}(\theta) = \mathbb{E}_{t \sim U[0,1],\; x_0 \sim \pi_0,\; x_1 \sim \pi_1} \big\| (x_1 - x_0) - v_\theta\big((1-t)x_0 + t x_1,\; t\big) \big\|^2
$$
*The rectified flow objective (Liu et al., eq. 1): for a uniform random time t and a noise and data pair, square the gap between the line's velocity x1 minus x0 and the network's output at the point on the line, and average. It is also conditional flow matching with straight paths, explained next.*

**Animation: Four seeded pairs at t = 0, 0.25, 0.5, 0.75, 1**
1. Four pairs from the toy (seed 0). Columns are t = 0, 0.25, 0.5, 0.75, 1. Each row starts at its noise value x0; where it ends depends only on the data point it was randomly paired with.
2. Halfway: each point is the average of its two endpoints. Pair A started at 0.13 and is heading down; pair B started at -0.13 and is heading up.
3. At t = 1 every row reaches its data point. The constant step between columns is the velocity divided by 4, because the columns are 0.25 apart.
4. Bottom row: the regression target of pairs A to D, left to right (not times). Pairs A and B swapped order before t = 0.25 (0.13 vs -0.13, then -0.24 vs 0.52): their lines cross, with targets of opposite sign. Lesson 3 shows why that matters.

Flow matching arrives at the same recipe from a more general angle. Lipman et al. define a *conditional* probability path $p_t(x \mid x_1)$, read "where the moving point is at time $t$, given that it is heading to data point $x_1$". It starts as noise and ends concentrated on that one data point, with a known velocity $u_t(x \mid x_1)$.

The quantity you really want to regress onto is the *marginal* velocity $u_t(x)$ that moves the whole noise distribution to the whole data distribution. Marginal means averaged over data points: $u_t(x)$ is the average of the conditional velocities of all paths passing through $x$ at time $t$, weighted by how likely each is to be there. That average is an intractable integral over the dataset.

Their key result (Theorem 2): the conditional flow matching (CFM) loss, which uses the per-sample target $u_t(x \mid x_1)$, has the same gradients as the intractable marginal flow matching (FM) loss. The whole proof is one expansion of a square, $\|v - u\|^2 = \|v\|^2 - 2\langle v, u\rangle + \|u\|^2$, applied to both losses at a fixed $t$ (then averaged over $t$). Here $\langle a, b\rangle$ is the dot product.

$$
\begin{aligned}\mathcal{L}_{FM} &= \mathbb{E}_{x}\|v_\theta(x)\|^2 - 2\,\mathbb{E}_{x}\langle v_\theta(x), u_t(x)\rangle + \mathbb{E}_{x}\|u_t(x)\|^2 \\ \mathcal{L}_{CFM} &= \mathbb{E}_{x_1, x}\|v_\theta(x)\|^2 - 2\,\mathbb{E}_{x_1, x}\langle v_\theta(x), u_t(x \mid x_1)\rangle + \mathbb{E}_{x_1, x}\|u_t(x \mid x_1)\|^2\end{aligned}
$$
*Both losses expanded. The first terms are the same number, because a point x drawn by first picking a data point x1 has the marginal distribution p_t(x). The last terms do not involve the weights theta at all.*

$$
\mathbb{E}_{x_1, x}\langle v_\theta(x), u_t(x \mid x_1)\rangle = \mathbb{E}_{x}\Big\langle v_\theta(x),\; \underbrace{\mathbb{E}\big[u_t(x \mid x_1) \,\big|\, x\big]}_{=\;u_t(x)}\Big\rangle
$$
*The cross terms match: average first over the data points x1 that could have produced x (their posterior given x), and that inner average is by definition the marginal velocity (Lipman et al., equation 8). So the two losses differ by a constant and have equal gradients.*

Lesson 3's bars figure checks the inner average with numbers: at $x = 0.5$, $t = 0.5$, posterior weights 0.961 and 0.039 times the per-blob mean targets 2.60 and -3.80 give $0.961 \cdot 2.60 - 0.039 \cdot 3.80 = 2.35$, the marginal velocity. The leftover constant is the spread of the targets around that average, which is why the CFM loss stays above zero.

Any Gaussian conditional path fits this framework. The paths of diffusion models, which generate data by learning to undo a gradual addition of Gaussian noise (lesson 9), are one choice. The straight one comes from optimal transport (OT): the problem of moving one distribution onto another with the least average cost, here squared distance. Between two Gaussians the cheapest plan moves every point along a straight line at constant speed, so Lipman et al. call the straight path the OT path. A point on it is $x_t = t\,x_1 + \sigma_t x_0$, and differentiating in $t$ gives its target velocity.

$$
\mu_t(x_1) = t\,x_1, \quad \sigma_t = 1 - (1-\sigma_{\min})t \;\Rightarrow\; \text{target} = x_1 - (1-\sigma_{\min})\,x_0
$$
*Lipman et al.'s OT conditional path: a Gaussian whose mean moves linearly from 0 to x1 and whose width shrinks linearly from 1 to sigma_min, a small width kept at t = 1 so the path ends as a narrow Gaussian around x1. With sigma_min = 0 it is exactly rectified flow's line and target.*

```
# one training step (PyTorch-style), t=0 noise, t=1 data
x1 = next(data_iter)                    # batch of data, shape (B, D)
x0 = torch.randn_like(x1)               # independent Gaussian noise
t  = torch.rand(x1.shape[0], 1)         # t ~ U[0, 1], one per sample
xt = (1 - t) * x0 + t * x1              # point on the straight line
target = x1 - x0                        # velocity of that line
loss = ((model(xt, t) - target) ** 2).mean()
opt.zero_grad(); loss.backward(); opt.step()
```
*The whole training loop. No ODE solver appears anywhere.*

> **warn:** The training loss does not go to zero even for a perfect network. Different pairs pass through the same $(x_t, t)$ with different targets, and a regression can only output their average. That average is the field you want, as lesson 3 shows.

**Quiz:** A pair has $x_0 = 0.1$ and $x_1 = 1.37$. At $t = 0.75$, what input does the network get and what target is it regressed onto?
A. Input 1.37, target 1.27
B. Input 1.05, target 0.32 (the distance still to go)
C. Input 0.1, target 1.37
D. Input 1.05, target 1.27

*Answer:* D. Input 1.05, target 1.27. $x_{0.75} = 0.25 \cdot 0.1 + 0.75 \cdot 1.37 = 1.05$ (pair D in the figure) and the target velocity is constant along the line: $1.37 - 0.1 = 1.27$. The target does not shrink with t; it is a velocity, not a remaining distance.

**Quiz:** Which statement about conditional flow matching is correct?
A. It needs the marginal velocity field computed over the whole dataset at every step
B. It only works with straight-line paths
C. Regressing onto per-sample conditional velocities gives the same gradient as regressing onto the intractable marginal velocity
D. It trains by maximizing the log-likelihood of the data under the ODE

*Answer:* C. Regressing onto per-sample conditional velocities gives the same gradient as regressing onto the intractable marginal velocity. Lipman et al. Theorem 2: the CFM and FM losses differ by a constant independent of the parameters, so their gradients match. Straight OT paths are one choice; diffusion-style Gaussian paths also fit the framework.

## Lesson 3: Crossing lines and why the learned paths curve

Take two training pairs whose lines cross: pair P goes from $x_0 = -1$ to $x_1 = +2$ and pair Q from $x_0 = +1$ to $x_1 = -2$. Both lines pass through $x = 0$ at $t = 1/3$, with velocities $+3$ and $-3$.

An ODE cannot follow both: at a given point and time it has exactly one velocity. So what does the trained network output there?

**Predict:** In the toy, by symmetry, pairs heading to the +2 blob and to the -2 blob pass through $(x = 0, t = 1/3)$ equally often. What velocity does the loss-minimizing network output at that point?

*Answer:* **Zero.** The squared loss is minimized by the conditional mean of the targets, $v^*(x,t) = \mathbb{E}[x_1 - x_0 \mid x_t = x]$ (Liu et al., equation 2). Why the mean: at one input the network outputs one number $c$, and the average of $(y - c)^2$ over the targets $y$ there has derivative $-2(\bar y - c)$, which is zero only at $c = \bar y$, their average. At the symmetric crossing point the upward and downward targets cancel. The learned flow does not pick one line; it averages them, and the averaged paths are no longer straight.

$$
v^*(x, t) = \mathbb{E}\big[x_1 - x_0 \,\big|\, x_t = x\big] = \sum_k P(k \mid x_t = x)\,\mathbb{E}[x_1 - x_0 \mid x_t = x, k]
$$
*The marginal velocity, split over the two blobs k: the probability that a point at x at time t is heading to blob k (a posterior, by Bayes' rule) times the mean target of pairs heading there, summed over both blobs. In the toy both factors have closed forms, which is how the figures are computed.*

**Animation: Velocity targets versus the learned average**
1. At x = 0, t = 1/3: the expected target for pairs heading to the +2 blob is +2.82, for the -2 blob -2.82. Each is equally likely here (posterior 0.50), so v* = 0.
2. At x = 0.5, t = 0.5: pairs heading up have mean target 2.60, pairs heading down -3.80. But 96.1 percent of the pairs passing here are heading up, so v* = 2.35.

**Animation: The exact marginal velocity field of the toy**
1. Early (t = 0.05): almost nothing is known about where a point is going, so v* is close to -x, pulling every point toward 0, the average of the two blobs.
2. At t = 1/3 the field starts to commit: near 0 it is still a blend of the two blob targets, but further out it follows one of them.
3. At t = 0.5 the switch near x = 0 is steep: a point slightly above 0 is almost surely heading up, slightly below heading down. Paths that drifted to the middle now bend sharply.
4. Late (t = 0.9) v* follows one target almost everywhere. The path of a single point is therefore curved: first toward the middle, then out to a blob. Drag t to explore.

This is the rectified flow paper's *non-crossing* picture. Paths of a well-defined ODE cannot cross, so the learned flow *rewires* crossing straight lines at their intersections, while keeping the same distribution at every time (Liu et al., Theorem 3.3, the marginal preserving property).

In 1D the consequence is stark: the flow preserves order, so a noise sample at 0.5 must end at the matching quantile of the target, about 1.85, no matter which data point it was paired with during training. The matching quantile is the target value with the same fraction of probability below it: 69.1 percent of a standard Gaussian lies below 0.5. Below 1.85 lie all of the lower blob (half the target) and 38.3 percent of the upper blob, since 1.85 is 0.3 standard deviations under its centre: 0.5 plus 0.5 times 0.383 is 0.691.

> **warn:** Straight training targets do not mean straight sampling paths. Each conditional path is a line, but the marginal flow, which is what the network learns and what sampling follows, curves wherever many lines cross.

**Quiz:** You train a rectified flow on a dataset with many well-separated modes. Training loss plateaus well above zero even with a huge network. What is the most likely explanation?
A. The learning rate is too high
B. Many line pairs with different targets pass through the same (x_t, t), so the irreducible error of the conditional mean remains
C. The network is underfitting because the target x1 - x0 changes along each line
D. The time t should be sampled from noise to data in reverse

*Answer:* B. Many line pairs with different targets pass through the same (x_t, t), so the irreducible error of the conditional mean remains. The optimal predictor is the conditional mean of the targets; their spread around that mean is irreducible. The target is constant along each line, so it is not a moving target.

## Lesson 4: Sampling with Euler steps: why curved paths need more steps

To sample, integrate the learned ODE from $t=0$ to $t=1$. The simplest solver is Euler: with $N$ steps of size $h = 1/N$, repeat $z \leftarrow z + h\,v_\theta(z, t)$. Each step is one network call, so $N$ is the number of function evaluations (NFE), the main cost of generation.

Euler assumes the velocity stays fixed for a whole step. On a straight path at constant speed that is exact; on a curved path it overshoots or undershoots. The miss in one step grows like $h^2$ (the next term of a Taylor expansion), and there are $1/h$ steps, so the total error at $t = 1$ shrinks like $h$: halving the step roughly halves the error. A solver whose total error shrinks like $h^p$ is called order $p$, so Euler is first order.

```
@torch.no_grad()
def sample(model, shape, steps):
    z = torch.randn(shape)              # t = 0: pure noise
    h = 1.0 / steps
    for i in range(steps):
        t = torch.full((shape[0], 1), i * h)
        z = z + h * model(z, t)         # one Euler step = one network call
    return z                            # t = 1: sample
```
*Euler sampler. Higher-order solvers (next lesson) spend more network calls per step for less error.*

**Predict:** Start the toy at $z_0 = 0.5$ and take a single Euler step with the exact field $v^*$. Where does it land? (Hint: at $t = 0$, $v^*(x, 0) = -x$.)

*Answer:* At **0**, exactly between the blobs: $0.5 + 1 \cdot (-0.5) = 0$. At $t=0$ the field points toward the *mean* of the data, because nothing yet distinguishes where a point is going. One step of a curved flow produces the average of the data, which for images looks like a blur. The correct endpoint is about 1.85.

**Animation: Euler paths from z0 = 0.5 versus the exact flow**
1. The exact flow (fine RK4 solve, drawn through samples every 0.1) dips toward the middle and then curves up to 1.85. Simplified: the field is the exact optimum, standing in for a trained network.
2. One Euler step follows the initial velocity -0.5 for the whole interval and lands at 0: error 1.85.
3. Two steps: the second step starts at t = 0.5 from 0.25, where v* = 1.82, and lands at 1.16. Error 0.69.
4. Four steps track the bend much better and land at 1.58. Error 0.27. The remaining gap comes from the sharp turn between about t = 0.2 and 0.5.

**Animation: Endpoint error versus number of Euler steps**
1. Error of the single path from z0 = 0.5. Beyond 4 steps the error roughly halves each time the steps double, the first-order behavior expected from Euler.
2. Mean error over 4000 noise samples (seed 1), measured against each sample's exact endpoint. Same pattern: 1 step is useless, 16 steps is within 0.09.

Real models show the same tradeoff. Lipman et al. report that on ImageNet 32x32 (ImageNet's 1.28 million training photos in 1,000 classes, shrunk to 32 by 32 pixels) their flow matching model with OT paths needed roughly 60 percent of the function evaluations of models trained with diffusion paths to reach the same numerical error with fixed-step solvers (their plot uses the midpoint method, a second-order solver from the next lesson; diffusion paths are lesson 9). Liu et al. show that a first rectified flow taken in one Euler step produces the mean of the data, but after the straightening of lesson 6 a single Euler step gives good results. Both fixes there, reflow and OT couplings, change the coupling: the rule that decides which noise sample is paired with which data point.

> **key:** Sampling cost is set by how curved the learned paths are. A perfectly straight, constant-speed flow is solved exactly by one Euler step.

**Quiz:** A flow model gives sharp images at 50 Euler steps but blurry, averaged-looking images at 1 step. Which change most directly attacks the cause?
A. Train longer with the same objective
B. Use a larger batch size
C. Make the learned paths straighter, for example with reflow or an OT-based coupling
D. Lower the learning rate at the end of training

*Answer:* C. Make the learned paths straighter, for example with reflow or an OT-based coupling. A single step follows the initial velocity, which points toward the data mean wherever paths are curved. Training the same objective better converges to the same curved field; straightening the paths is what lets few steps work.

**Quiz:** Doubling Euler steps from 8 to 16 on the toy cut the endpoint error from about 0.135 to about 0.067. What does that ratio indicate?
A. Error is roughly proportional to step size, so Euler is first order
B. Euler is a second-order method
C. The flow is straight
D. The network is overfitting

*Answer:* A. Error is roughly proportional to step size, so Euler is first order. Halving h roughly halved the error, which is first-order behavior: global error proportional to h. A second-order method like Heun would cut it by about 4x.

## Lesson 5: Better solvers: midpoint, Heun and how NFE is counted

Euler's weakness shows in its first step: from $z_0 = 0.5$ it reads the velocity -0.5 at $t = 0$ and keeps it for the whole step, although the field turns positive soon after. A better solver *looks ahead* before committing.

*Heun's method* first takes the Euler step as a trial, reads the velocity again at the trial end point, then redoes the step with the average of the two velocities. The *midpoint method* takes half an Euler step, reads the velocity there, and uses that one velocity for the full step. Both cost two network calls per step.

$$
\tilde z = z_i + h\,v(z_i, t_i), \qquad z_{i+1} = z_i + \tfrac{h}{2}\big(v(z_i, t_i) + v(\tilde z,\, t_i + h)\big)
$$
*Heun's method, also called improved Euler or the explicit trapezoidal rule. Karras et al. (EDM, 2022) found in extensive tests that it gives an excellent tradeoff between truncation error and network calls, and made it their sampler.*

$$
z_{i+1} = z_i + h\,v\Big(z_i + \tfrac{h}{2}\,v(z_i, t_i),\;\; t_i + \tfrac{h}{2}\Big)
$$
*The midpoint method. Lipman et al. used it for their fixed-step comparisons, and the flow_matching library's examples sample with method='midpoint'.*

**Animation: Four Heun steps from z0 = 0.5 with the exact field**
1. Step 1 (t = 0): the start slope is -0.5, so the trial lands at 0.375. The slope there at t = 0.25 is already +0.37, so the average, -0.07, barely moves the point: z = 0.483.
2. Step 2 (t = 0.25): slope 0.45 at the start, 2.35 at the trial end, where the field has committed to the upper blob. The average 1.40 carries z to 0.833.
3. Step 3 (t = 0.5): both slopes are near 2.1, the path is nearly straight here, and z reaches 1.359.
4. Step 4 lands at 1.848; the exact endpoint is 1.851. That is error 0.003 for 8 network calls. Euler with the same 8 calls lands at 1.716, error 0.135.

**Animation: Euler and Heun with 4 steps each, from z0 = 0.5**
1. Euler with 4 steps (lesson 4) overshoots the dip and then lags the climb, ending at 1.58.
2. Heun with 4 steps hugs the exact path because every step already knows how the slope changes across it. It ends at 1.848. Simplified: the field is the exact optimum, not a trained network.

Why the average helps: Euler's error in one step comes from ignoring how the slope changes during the step. Averaging the slopes at both ends cancels that leading term, so the local error per step drops from order $h^2$ to order $h^3$ (EDM, section 3). Over $1/h$ steps the total error shrinks like $h^2$: Heun and midpoint are *second order*, so halving the step cuts the error about four times instead of two. RK4, the classic fourth-order Runge-Kutta method, blends 4 slopes per step and is fourth order.

**Animation: Mean endpoint error at an equal budget of network calls**
1. 4 calls (Euler 4 steps, midpoint and Heun 2 steps, RK4 1 step), mean over 4000 noise samples, seed 1 as in lesson 4. The second-order methods are 3x better than Euler; one big RK4 step is only 2x better.
2. 8 calls: Euler 0.173, midpoint 0.030, Heun 0.023, RK4 0.028. The gap to Euler has grown to about 7x.
3. 16 calls: Euler 0.087, midpoint 0.008, Heun 0.009, RK4 0.005. With small steps the higher-order methods pull away; Euler still only halves its error per doubling.

**Predict:** With a budget of only 2 network calls, which is more accurate on the toy: 2 Euler steps, or 1 Heun step?

*Answer:* **2 Euler steps.** Mean error 0.74 against 1.60 for one Heun step. From $z_0 = 0.5$ the Heun trial lands at 0 at $t = 1$, exactly between the blobs, where the field is 0. The average of -0.5 and 0 is -0.25, so the step ends at 0.25. A higher-order method only pays off when the step is short enough for the field to be smooth across it.

Papers therefore compare samplers by *NFE* (number of function evaluations, the network calls per sample), not steps. EDM's Heun sampler skips the correction on its final step, where its formulation would divide by a zero noise level, so $N$ steps cost $2N - 1$ NFE: their 256-step runs are NFE 511, and their CIFAR-10 results (CIFAR-10 is a benchmark of 60,000 color images of 32 by 32 pixels in 10 classes) at NFE 35 correspond to 18 steps. EDM also spaces the steps unevenly, shorter near the data, with a grid set by $\rho = 7$; the consistency models course covers that grid.

*Adaptive* solvers choose their own step sizes to keep an error estimate under a tolerance, so NFE becomes a measured outcome. Lipman et al. report results with dopri5 (Dormand-Prince, a fifth-order Runge-Kutta method that estimates its own error) at tolerance 1e-5: on CIFAR-10 it needed 142 NFE on average for their OT-path model against 274 for DDPM, the classic diffusion model of lesson 9 (Table 1). EDM tried the adaptive RK45 method with their schedule and found its cost outweighs its benefits.

Plain Euler is still common. When paths are nearly straight the slope hardly changes within a step, so a second call buys little. SD3 samples with Euler in all its comparisons, at 5 to 50 steps, and a perfectly straight flow (lesson 6) is solved exactly by one Euler step.

> **key:** Compare samplers at equal NFE, not equal steps. Second-order methods win once each step is short enough for the velocity to change smoothly across it; at 1 or 2 calls total, plain Euler can be better.

**Quiz:** Paper A reports samples at 20 Euler steps. Paper B uses 10 steps of EDM's Heun sampler, which skips the correction on its last step. Which uses fewer network calls per sample?
A. A, because Euler is cheaper per step
B. They are equal at 20 calls each
C. B: 10 calls, one per step
D. B: 19 calls against 20 for A

*Answer:* D. B: 19 calls against 20 for A. Heun costs 2 calls per step except EDM's final Euler step: 2 x 10 - 1 = 19. Euler costs 1 per step: 20. Steps alone hide a factor of two.

**Quiz:** You replace a 16-step Euler sampler with a 16-step Heun sampler on a smooth, curved flow. What happens?
A. Cost doubles to 32 NFE and the error drops by much more than half
B. Same cost, error halves
C. Cost doubles and the error is unchanged, since the field is the same
D. Cost halves because Heun converges faster

*Answer:* A. Cost doubles to 32 NFE and the error drops by much more than half. Heun makes 2 calls per step, so 16 steps are 32 NFE. On the toy, 16 Heun steps give mean error 0.003 against 0.087 for 16 Euler steps, and even at equal NFE (Heun 8 steps) it is 10x better. The fair comparison is at equal NFE.

## Lesson 6: Reflow and OT couplings: making the paths straight

The paths curve because noise and data were paired at random, so lines cross. Rectified flow's fix is *reflow*: after training the first flow (1-rectified flow), use it to generate new pairs. Draw noise $z_0$, run the ODE to get $z_1$, and train a second flow on the pairs $(z_0, z_1)$ with the same straight-line loss.

The paths of an ODE flow never cross (lesson 3), so the straight lines between its start and end points cross far less often (in 1D, never), the new training lines barely conflict and the new flow, the 2-rectified flow, follows them almost exactly.

$$
Z^{k+1} = \mathrm{RectFlow}\big((Z^k_0, Z^k_1)\big), \qquad (Z^0_0, Z^0_1) = (X_0, X_1)
$$
*Liu et al., Algorithm 1. RectFlow means: train a rectified flow on the given pairs, then pair each start point with where its ODE ends. Round 0 uses independent noise and data pairs. Each reflow trains on the input and output pairs of the previous flow.*

**Animation: Re-pairing the four seeded noise samples**
1. Original random pairing (lesson 2). Mean squared transport cost (average squared distance between paired points) over these four pairs: 2.89. Several lines cross (A with B and D, B with C and D).
2. Reflow: each noise value is paired with where the 1-rectified flow sends it (in 1D, the matching quantile of the target). Order is preserved and the cost drops to 1.57; in 1D this order-preserving pairing is the exact optimal one, while in 2D and above reflow only reduces crossings.
3. Minibatch OT (Tong et al.) instead re-pairs within the batch to minimize squared distance; in 1D that is sorting both lists. Cost 2.19 for the original data points (reflow ends at different, generated points), no crossings, and no ODE needed.

**Animation: After reflow, one Euler step is enough**
1. Before reflow: the 1-rectified flow from z0 = 0.5 curves, and one Euler step lands at 0.
2. After reflow the pair (0.5, 1.85) is trained as a straight line with constant velocity 1.35. One Euler step lands exactly on 1.85. Simplified: a real reflowed network is only nearly straight.

Two guarantees from the rectified flow paper make this sound:

- **Marginals are preserved** (Theorem 3.3): the new pairs are still a valid coupling of noise and data.
- **Transport cost does not increase** for any convex cost of the move $x_1 - x_0$, such as its length or squared length (Theorem 3.5). In the toy, over 200,000 samples, the mean squared distance $\mathbb{E}\|x_1 - x_0\|^2$ drops from 5.25 (random pairs) to 1.48 (reflowed pairs).

Repeated reflow provably drives a straightness measure toward zero. Liu et al. measure straightness as the average squared gap between a path's actual velocity and the straight-line velocity $Z_1 - Z_0$ of its endpoints; it is zero only for straight, constant-speed paths. In practice one reflow already makes paths nearly straight; Liu et al. then distilled the 2-rectified flow into a one-step model and report a one-step CIFAR-10 FID of 4.85.

Distillation trains a student network to output, in one step, the endpoint the teacher's ODE reaches from the same noise. FID (Frechet Inception Distance) passes real and generated images through a pretrained classifier, Inception-v3, fits a Gaussian to each set's features and measures the distance between the two Gaussians; lower is better.

Reflow costs a full extra training run plus generating many pairs with the first model, and errors in the first flow are baked into the second. [Tong et al.](https://arxiv.org/abs/2302.00482) offer a cheaper route, OT-CFM (optimal transport conditional flow matching): inside each training minibatch, solve a small optimal transport problem between the noise and data samples and train on those pairs. With independent pairs (their I-CFM, for independent CFM, equivalent to rectified flow when the path has no noise) paths cross; with minibatch OT they cross less, giving straighter flows and faster inference. The batch only approximates the global OT plan, the pairing of all noise with all data that minimizes the average squared distance.

**Quiz:** Why does training a new flow on pairs $(z_0, z_1)$ generated by the first flow give straighter paths than training on random pairs?
A. The generated z1 are higher quality than real data
B. Reflow uses a smaller learning rate
C. Reflow switches to a second-order ODE solver
D. The lines between generated pairs cross far less often, so the conditional-mean averaging that bends paths largely disappears

*Answer:* D. The lines between generated pairs cross far less often, so the conditional-mean averaging that bends paths largely disappears. ODE trajectories cannot cross, so the coupling they define is largely untangled. With few crossings, each point (x_t, t) is reached by essentially one line, its target is unambiguous, and the learned field matches that straight line.

**Quiz:** A team has a large text-to-image flow model and a tight compute budget. Which is the main cost they accept if they choose reflow over minibatch OT-CFM?
A. Reflow changes the data distribution the model generates
B. Reflow requires simulating the first model to generate many training pairs and then a second training run
C. Reflow cannot be combined with Euler sampling
D. Reflow increases transport cost

*Answer:* B. Reflow requires simulating the first model to generate many training pairs and then a second training run. Reflow preserves marginals and does not increase convex transport costs, but each round needs a trained model, a large batch of ODE simulations to create pairs, and another training run. Minibatch OT only re-pairs samples inside each training batch.

## Lesson 7: Build it: train a 2D flow and measure quality per step

Time to train a real network instead of using the exact field. The target is a 2D toy, *8 Gaussians*: eight blobs of standard deviation 0.3 on a circle of radius 3, each picked with equal probability. The source is a 2D standard Gaussian. The toy is small enough to train on a laptop CPU in seconds and hard enough to show curved paths: every noise point must decide which of eight blobs it heads for.

```
import math, numpy as np, torch, torch.nn as nn
torch.set_num_threads(2)

def eight_gaussians(n, rng):          # 8 blobs on a circle of radius 3
    k = rng.integers(0, 8, n); a = 2 * np.pi * k / 8
    c = 3.0 * np.stack([np.cos(a), np.sin(a)], 1)
    return (c + 0.3 * rng.standard_normal((n, 2))).astype(np.float32)

class Net(nn.Module):                 # MLP on (x, sin/cos features of t)
    def __init__(s, h=256):
        super().__init__()
        s.freqs = torch.arange(1, 9).float() * math.pi
        s.f = nn.Sequential(nn.Linear(18, h), nn.SiLU(), nn.Linear(h, h),
                            nn.SiLU(), nn.Linear(h, h), nn.SiLU(), nn.Linear(h, 2))
    def forward(s, x, t):
        te = torch.cat([torch.sin(t * s.freqs), torch.cos(t * s.freqs)], 1)
        return s.f(torch.cat([x, te], 1))

rng = np.random.default_rng(0); torch.manual_seed(0)
net = Net(); opt = torch.optim.Adam(net.parameters(), lr=1e-3)
sched = torch.optim.lr_scheduler.CosineAnnealingLR(opt, 10000)
for it in range(10000):
    x1 = torch.from_numpy(eight_gaussians(512, rng))
    x0 = torch.randn(512, 2)
    t = torch.rand(512, 1)
    xt = (1 - t) * x0 + t * x1
    loss = ((net(xt, t) - (x1 - x0)) ** 2).mean()
    opt.zero_grad(); loss.backward(); opt.step(); sched.step()
```
*The full training run, the lesson 2 recipe with a time embedding: t enters through sin and cos features so the MLP can vary its output smoothly in t. 10,000 steps of batch 512 took 11.5 s on 2 CPU threads (one run).*

To turn "looks right" into a number we need a distance between two clouds of 2D points. The *sliced Wasserstein-2 distance* (SW2) projects both clouds onto many random directions. On each line, the 1D Wasserstein-2 distance is easy: sort both projected samples and compare them in order, the same quantile matching as lesson 3. SW2 is the root mean square of those gaps over directions. Zero means the clouds match; generated samples are compared with 5,000 held-out data points.

```
def sw2(a, b, nproj=256, seed=123):
    # sliced Wasserstein-2 between two equal-size 2D samples
    g = np.random.default_rng(seed)
    th = g.uniform(0, np.pi, nproj)
    d = np.stack([np.cos(th), np.sin(th)], 1)      # random unit directions
    pa = np.sort(a @ d.T, 0); pb = np.sort(b @ d.T, 0)  # 1D projections, sorted
    return float(np.sqrt(np.mean((pa - pb) ** 2)))   # 1D W2 = matched quantiles

@torch.no_grad()
def solve(net, z, n, method):
    h = 1.0 / n
    v = lambda x, t: net(x, torch.full((x.shape[0], 1), t))
    for i in range(n):
        t = i * h
        if method == 'euler':
            z = z + h * v(z, t)
        elif method == 'midpoint':
            z = z + h * v(z + 0.5 * h * v(z, t), t + 0.5 * h)
        elif method == 'heun':
            d = v(z, t); z = z + 0.5 * h * (d + v(z + h * d, t + h))
    return z

test = eight_gaussians(5000, np.random.default_rng(999))   # held-out data
torch.manual_seed(7); z0 = torch.randn(5000, 2)
for nfe in [1, 2, 4, 8, 16, 32, 64]:
    print(nfe, sw2(solve(net, z0, nfe, 'euler').numpy(), test))
```
*SW2 from scratch, and the three solvers from lesson 5 applied to the trained network. All runs below use the same 5,000 noise points (seed 7) and the same 256 directions.*

**Predict:** Two independent sets of 5,000 real samples from the toy are not identical, so their SW2 is not zero. Before looking at the model: why does that number matter for reading the results?

*Answer:* It is the **noise floor** of the metric: 0.0544 for two held-out sets here. A model cannot be judged better than that, and a gap of 0.01 near the floor is mostly sampling noise. The trained model levels off at about 0.078 with many steps: that remaining gap is the network's own error, which no solver can remove.

**Animation: SW2 to held-out data versus NFE (I-CFM, 8 Gaussians)**
1. Euler. One step gives SW2 2.10: every sample lands near the centre, as in lesson 4. Two steps 0.61, four 0.23, then a slow approach to 0.078 at 64. One seed on toy data.
2. Heun at equal NFE (NFE 1 is not possible). At NFE 2 it is worse than Euler (1.67 against 0.61), at NFE 4 better (0.171 against 0.227), and from NFE 8 or 16 Heun sits near the network's error floor (Euler is still at 0.092 at NFE 16). One seed on toy data.
3. Midpoint at equal NFE: 0.119 at NFE 4, clearly the best of the three there, and 0.082 at NFE 8, level with Heun's 0.087. One seed on toy data.

Three lessons from one run (one seed on toy data, so read the shape, not the third decimal):

- Quality saturates. Midpoint and Heun reach SW2 near 0.078 by 16 NFE and Euler by 32 (0.081); that level is set by the network, while the metric's floor is 0.054.
- Second-order solvers win in the middle range (4 to 8 NFE) and lose at 2 NFE, as the exact-field toy of lesson 5 predicted.
- The trained flow is curved. Liu et al.'s straightness (lesson 6) measured along 200 fine Euler steps is 2.10, against a mean squared displacement $\mathbb{E}\|Z_1 - Z_0\|^2$ of 3.29: the paths are far from straight lines.

> **warn:** A sample metric needs a floor and a ceiling to be read. Report the SW2 (or FID) of real data against real data, and the many-step value of the model, next to every few-step number; otherwise a small difference can be noise or a limit of the network, not of the sampler. The ceiling here: untouched noise scores about 1.22 and a collapse to the centre about 2.1, so a value near those is not a sample.

**Quiz:** In this lab, going from 32 to 64 Euler steps changes SW2 from 0.0808 to 0.0783. What is the best next step to improve sample quality?
A. Switch to RK4 with 64 steps
B. Use 256 Euler steps
C. Improve the network or its training, since the solver error is already below the model error
D. Lower the SW2 projection count

*Answer:* C. Improve the network or its training, since the solver error is already below the model error. The curve has flattened: the solver is accurate and what remains (about 0.078 against a data floor of 0.054) is the learned field's own error. More or better solver steps cannot fix the field.

## Lesson 8: Build it: straighten the 2D flow with OT pairs and reflow

The 2D flow from lesson 7 needs about 8 Euler steps for good samples because its paths curve. Lesson 6 gave two fixes that change the coupling: pair noise with data by minibatch optimal transport during training (OT-CFM), or retrain on pairs produced by the first flow (reflow). Both are a few lines on top of the same training loop.

```
from scipy.optimize import linear_sum_assignment

# inside the training loop, after drawing x0 and x1:
C = torch.cdist(x0, x1) ** 2                  # 512 x 512 squared distances
r, c = linear_sum_assignment(C.numpy())       # exact minibatch OT, a permutation
x0, x1 = x0[r], x1[c]                         # re-paired batch, then train as usual
```
*OT-CFM in four lines. linear_sum_assignment solves the exact assignment problem for the batch's squared-distance matrix. torchcfm's OT-CFM uses the POT (Python Optimal Transport) library's exact solver (ot.emd) and then samples pairs from the plan; it also ships a variant built on this SciPy call.*

```
@torch.no_grad()
def straightness(net, z0, n=200):
    # Liu et al. eq. 3: S = integral of E||(Z1 - Z0) - v(Z_t, t)||^2 dt
    h = 1.0 / n; z = z0.clone(); vs = []
    for i in range(n):
        v = net(z, torch.full((z.shape[0], 1), i * h)); vs.append(v); z = z + h * v
    disp = z - z0
    return np.mean([((disp - v) ** 2).sum(1).mean().item() for v in vs])

# reflow: pair fresh noise with where the trained flow sends it
torch.manual_seed(11); zz = torch.randn(50000, 2)
z1 = solve(net, zz, 50, 'heun')               # 100 NFE per pair
# train the next flow on (zz, z1) with the same straight-line loss,
# starting from the current weights, for another 10,000 steps
```
*Straightness as defined by Liu et al. (their eq. 3), and one reflow round. The 2-rectified flow is trained on 50,000 generated pairs starting from the 1-rectified weights; a third round repeats this on the 2-rectified flow's pairs.*

**Predict:** The independent-pair flow (I-CFM) needs about 8 Euler steps. With minibatch OT pairs and with one reflow round, what do you expect one Euler step to give?

*Answer:* Both become nearly one-step models. One Euler step gives SW2 0.123 for OT-CFM and 0.080 for the 2-rectified flow, against 2.10 for I-CFM. Straightness falls from 2.10 to 0.0044 (OT-CFM) and 0.0003 (reflow). One seed on toy data.

**Animation: SW2 versus Euler NFE for three couplings**
1. I-CFM (independent pairs, lesson 7): 2.10 at 1 step, 0.132 at 8. One seed on toy data.
2. OT-CFM: 0.123 at 1 step and nearly flat after that, 0.100 from 4 steps on. That sits above I-CFM's 0.078, but a gap this size could be seed noise: one run cannot say whether the OT pairing hurts the fit. One seed on toy data.
3. 2-rectified flow after one reflow round: 0.080 at 1 step, essentially its many-step value 0.078, which matches the first flow's limit because reflow can only copy what the first flow learned. One seed on toy data.

**Animation: Straightness S (lower is straighter)**
1. Liu et al.'s straightness for the four flows: 2.10, 0.0044, 0.0003, 0.0001. The values below I-CFM are tiny on this scale: both fixes make the paths nearly straight. One seed on toy data.
2. A third round (3-rectified) lowers S further, to 0.0001; one-step SW2 is 0.078 against 0.080, a difference within noise. As Liu et al. report, one reflow already does most of the straightening. One seed on toy data.

The costs differ. OT-CFM's assignment on a 512 by 512 cost matrix runs every step: in one run each (2 CPU threads), OT-CFM training took 266 s against 12 s for I-CFM. The exact assignment gets expensive quickly as the batch grows, which is one reason Tong et al. study the effect of the OT batch size and why approximate plans (Sinkhorn: entropy-regularized OT, solved by fast iterative rescaling) exist in torchcfm. Reflow instead needs a trained first model, 50,000 ODE solves (100 NFE each here) and another training run, but costs nothing extra per training step. Tong et al. report that OT-CFM consistently needs fewer function evaluations than I-CFM for the same sample quality; this lab reproduces the straightening on one seed, and its higher many-step SW2 for OT-CFM (0.100 against 0.078) is a single-run gap that seed noise could explain, not a result.

> **key:** Straight paths, not better solvers, are what make one-step sampling possible. Minibatch OT straightens during training at a per-step cost; reflow straightens afterwards, inheriting the first flow's errors.

**Quiz:** Your 2-rectified flow gives SW2 0.080 at 1 step and 0.078 at 64 steps. A colleague suggests another reflow round to improve the 64-step quality. What do you expect?
A. A large improvement, because each reflow improves sample quality
B. Worse one-step samples
C. It would remove the need for a first flow
D. Little change in quality: reflow straightens paths but its pairs come from the previous flow, so the fit to the data cannot get better than the first flow's

*Answer:* D. Little change in quality: reflow straightens paths but its pairs come from the previous flow, so the fit to the data cannot get better than the first flow's. Reflow preserves the previous flow's marginals, including its errors. Here the 1-rectified flow levels off at 0.078 and the reflowed flows stay at that level. Liu et al. even saw many-step CIFAR-10 FID rise with each round (2.58, 3.36, 3.96) as estimation errors pile up. Reflow buys speed (fewer steps), not fidelity.

## Lesson 9: Diffusion as a Gaussian path: noise, data and velocity prediction

Diffusion models such as DDPM (denoising diffusion probabilistic models, [Ho et al., 2020](https://arxiv.org/abs/2006.11239)) also move between data and Gaussian noise, by mixing a data sample with a standard Gaussian noise sample $\epsilon$ under curved weight schedules, and train a network to predict the noise $\epsilon$. Below, the noise sample is written $x_0$ and the two weights $\alpha_t$ (signal) and $\sigma_t$ (noise), as in the rest of the course.

DDPM samples by undoing the noise in many small steps, each adding a little fresh randomness. [Song et al.](https://arxiv.org/abs/2011.13456) wrote both directions as stochastic differential equations (SDEs): ODEs with a random noise term added at every instant. They showed that the stochastic reverse process has a deterministic *probability flow ODE* with the same marginal distributions (the same spread of points at every time), so a diffusion model can also be sampled as an ODE.

In this course's convention ($t = 0$ noise, $t = 1$ data) all of these models use a *Gaussian path*: the point at time $t$ is a weighted sum of a data sample $x_1$ and a noise sample $x_0$. Only the two weight curves differ. Differentiating gives the velocity target, exactly as the straight line gave $x_1 - x_0$ in lesson 2.

$$
x_t = \alpha_t\,x_1 + \sigma_t\,x_0, \qquad u_t = \dot\alpha_t\,x_1 + \dot\sigma_t\,x_0, \qquad \alpha_0 = 0,\; \sigma_0 = 1,\; \alpha_1 = 1,\; \sigma_1 = 0
$$
*An affine Gaussian path (Flow Matching Guide, section 4.8, loss 4.53). alpha is the signal weight, sigma the noise weight, and a dot means the derivative in t. The straight path is alpha = t, sigma = 1 - t, so u = x1 - x0.*

The three classic choices, written in flow matching time:

- **OT path** (rectified flow): $\alpha_t = t$, $\sigma_t = 1 - t$.
- **VP path** (variance preserving, DDPM-style; Lipman et al. eq. 18): $\alpha_t = e^{-T(1-t)/2}$ and $\sigma_t = \sqrt{1 - \alpha_t^2}$, with $T(s) = \beta_{\min} s + \tfrac{1}{2} s^2 (\beta_{\max} - \beta_{\min})$ and Song et al.'s $\beta_{\min} = 0.1$, $\beta_{\max} = 20$. Since $\alpha_t^2 + \sigma_t^2 = 1$, unit-variance data keeps unit variance at every $t$.
- **VE path** (variance exploding; eq. 16): $\alpha_t = 1$ and $\sigma_t$ falls from a large $\sigma_{\max}$ to 0. The signal is never shrunk; the noise starts much wider than the data.

**Animation: Signal and noise weights of the OT and VP paths**
1. OT path: signal rises and noise falls linearly, so the mix is half and half at t = 0.5.
2. VP path: the signal weight is only 0.06 at t = 0.25 and 0.28 at t = 0.5, then climbs to 0.72 at t = 0.75. Most of the denoising is squeezed into the last part of the path.
3. At t = 0 the VP signal weight is 0.0066, not 0: diffusion paths never reach pure noise in finite time, and sampling starts from an approximating Gaussian (Lipman et al., section 4.1).

On any Gaussian path, $x_t$, the noise $x_0$ and the data $x_1$ are tied by one linear equation. So a network that sees $x_t$ and $t$ can be trained to predict any one of three things, and each determines the other two:

- the noise $x_0$ (*noise prediction* or $\epsilon$-prediction, DDPM's choice);
- the clean data $x_1$ (*data prediction*, also called a denoiser);
- the velocity $u_t$ (flow matching's choice).

A trained network outputs conditional averages such as $\mathbb{E}[x_0 \mid x_t]$, and the same linear relations hold for the averages (Flow Matching Guide, equations 4.55 to 4.57).

$$
v = x_1 - x_0, \qquad x_1 = x_t + (1-t)\,v, \qquad x_0 = x_t - t\,v, \qquad v = \frac{x_t - x_0}{t} = \frac{x_1 - x_t}{1 - t}
$$
*Conversions on the straight path, from x_t = (1 - t) x0 + t x1. Note the divisions: converting a noise prediction to a velocity divides by t, and a data prediction divides by 1 - t.*

**Animation: Pair D at t = 0.3: three predictions, one answer**
1. Pair D from lesson 2 has x0 = 0.10, x1 = 1.37. At t = 0.3 the network sees x_t = 0.7 x 0.10 + 0.3 x 1.37 = 0.481 (left column).
2. A velocity model outputs 1.27. Then x1 = 0.481 + 0.7 x 1.27 = 1.37 and x0 = 0.481 - 0.3 x 1.27 = 0.10.
3. A noise model outputs 0.10 instead; the velocity follows as (0.481 - 0.10) / 0.3 = 1.27. Same information, different output head.
4. Right column, t = 0.02: x_t = 0.1254. A noise prediction off by only 0.01 (0.11) gives v = (0.1254 - 0.11) / 0.02 = 0.77 instead of 1.27. Dividing by t multiplies the error by 50 near the noise end.

Those singular divisions are one practical reason the choice of prediction target matters even though the information is the same: each target weights errors at different $t$ differently. SD3's comparison of 61 formulations included noise prediction and v-prediction on linear and cosine schedules, next to rectified flow's velocity prediction. Salimans and Ho's *v-prediction* outputs $\alpha_t x_0 - \sigma_t x_1$ in this course's notation; on the cosine path $\alpha_t = \sin(\pi t/2)$, $\sigma_t = \cos(\pi t/2)$ that is the velocity $dx_t/dt$ times $-2/\pi$ (their time runs the other way and is rescaled), so it coincides with velocity prediction for that particular path (Flow Matching Guide, section 1). The noise prediction is also a scaled *score*, the gradient of the log density: $\nabla \log p_t(x) = -\mathbb{E}[x_0 \mid x_t = x] / \sigma_t$ (Guide, eq. 4.77). That identity is why noise-prediction diffusion models are called score-based.

Flow matching places these in one family. Lipman et al. show that the VE and VP diffusion paths above are particular Gaussian conditional paths, while the OT path is the straight one. Their diffusion-path trajectories can overshoot and backtrack; the OT trajectories stay straight.

[Albergo and Vanden-Eijnden's stochastic interpolants](https://arxiv.org/abs/2209.15571), developed at the same time, take the same view: pick any time-dependent interpolation between two densities, learn the velocity with a simple quadratic loss, and skip the diffusion SDE entirely. Flow matching, rectified flow and stochastic interpolants are three routes to essentially the same simulation-free recipe.

Does the path choice matter for a trained network? The lab of lesson 7 was rerun with one change: the VP path above (with $\beta_{\min} = 0.1$, $\beta_{\max} = 20$) instead of the straight one, same network, data, seed and 10,000 steps, velocity target $\dot\alpha_t x_1 + \dot\sigma_t x_0$.

**Animation: Straight (OT) path versus VP path, SW2 versus Euler NFE**
1. OT path (lesson 7): 2.10, 0.61, 0.23, 0.132, 0.092, 0.078. One seed on toy data.
2. VP path: 1.22, 0.71, 0.21, 0.129, 0.115, 0.113. At 1 step the VP model barely moves the noise, and untouched noise happens to score 1.22 on this metric, better than the straight model's collapse to the centre; neither is a usable sample. It is worse at 2, level with the OT path at 4 and 8 (gaps of 0.02 and 0.003), and worse from 16 on: 0.113 against 0.078. One seed on toy data.

Straightness tells the same story: 4.08 for the VP flow against 2.10 for the OT flow, consistent with Lipman et al.'s observation that diffusion-path trajectories bend more. The VP target also has a singularity: $\dot\sigma_t = -\alpha_t\dot\alpha_t/\sigma_t$ blows up as $\sigma_t \to 0$ at the data end, so its regression targets are huge near $t = 1$ (the final training loss was about 5, against about 2.8 for the OT path). Lipman et al. likewise found the diffusion-path model needed more NFE than the OT path. One seed on toy data.

**Quiz:** On the straight path at $t = 0.5$, a noise-prediction network sees $x_t = 1.0$ and outputs $x_0 = -0.4$. What velocity does that imply, and what clean data point?
A. v = 1.4, x1 = 1.7
B. v = 2.8, x1 = 1.4
C. v = 2.8, x1 = 2.4
D. v = -0.4, x1 = 1.0

*Answer:* C. v = 2.8, x1 = 2.4. $v = (x_t - x_0)/t = 1.4 / 0.5 = 2.8$ and $x_1 = x_t + (1-t)v = 1.0 + 0.5 \cdot 2.8 = 2.4$. Check: $0.5 \cdot (-0.4) + 0.5 \cdot 2.4 = 1.0$.

**Quiz:** Which statement best describes the relation between diffusion models and flow matching?
A. They are unrelated; diffusion requires an SDE and cannot be sampled with an ODE
B. Diffusion paths are Gaussian conditional paths within the flow matching framework, and diffusion models can be sampled with the probability flow ODE
C. Flow matching is a special case of DDPM with a different noise schedule
D. Flow matching can only learn straight paths, diffusion can learn curved ones

*Answer:* B. Diffusion paths are Gaussian conditional paths within the flow matching framework, and diffusion models can be sampled with the probability flow ODE. Lipman et al. recover VE and VP diffusion paths as Gaussian conditional paths, and Song et al.'s probability flow ODE gives diffusion models a deterministic sampler. The marginal flow of any of these, including OT paths, can be curved.

## Lesson 10: Rectified flow at scale: Stable Diffusion 3's training recipe

[Stable Diffusion 3](https://arxiv.org/abs/2403.03206) (SD3, Esser et al., 2024) trains a large text-to-image transformer (lesson 12 shows its architecture) with the rectified flow objective (the straight-line target with random pairs and no reflow, so its paths still curve), in the latent space of an autoencoder. Note the flipped time convention: SD3 writes $z_t = (1-t)x_0 + t\epsilon$, so $t=0$ is data and $t=1$ is noise, and the velocity target is $\epsilon - x_0$.

Their main training change is *where* in time to spend the loss. Predicting the velocity is trivial near both ends and hardest in the middle, the authors argue, so instead of sampling $t$ uniformly between 0 and 1, they sample it from a logit-normal distribution: draw $u \sim \mathcal{N}(m, s^2)$ and set $t = 1/(1+e^{-u})$. That squashing function is the logistic sigmoid, and its inverse is the logit, $\log(t/(1-t))$: the name logit-normal says the logit of $t$ is normally distributed, so most samples land near the middle. SD3 labels this choice rf/lognorm(m, s), rectified flow with location $m$ and scale $s$.

**Animation: Logit-normal timestep density versus uniform**
1. rf/lognorm(0.00, 1.00), the setting that ranked best overall in SD3's comparison. Peak density 1.60 at t = 0.5; only about 1.4 percent of samples fall in each of the last tenths near 0 and 1.
2. Positive m shifts training toward the noise end (here m = 1, s = 0.6, peak near t = 0.77). The paper's ablation ranked it second overall, behind rf/lognorm(0.00, 1.00).
3. Negative m shifts training toward the data end. Use the sliders: the density always vanishes at both endpoints, which is why the paper also tested a heavy-tailed mode sampler, whose density stays above zero at both ends.

SD3's ablation, a controlled comparison that changes one design choice at a time (61 formulations across two datasets and many sampler settings) found:

- Rectified flow with logit-normal timesteps, rf/lognorm(0.00, 1.00), consistently ranked well and beat plain rectified flow with uniform timesteps.
- Rectified flow formulations held up better than other formulations when sampling with fewer steps.
- At 1024x1024 they shift timesteps toward more noise, because more pixels need more noise to destroy the signal; they used a shift of 3.0 during training and sampling at that resolution. A shift $\alpha$ maps each time $t$ to $\alpha t / (1 + (\alpha - 1)t)$, so with $\alpha = 3$, $t = 0.5$ becomes $1.5 / 2 = 0.75$. The paper motivates $\alpha$ as the square root of the ratio of pixel counts between resolutions and picked 3.0 with a human preference study.

How are SD3-class models scored? The paper tracks four kinds of number. *Validation loss*, measured separately at eight evenly spaced values of $t$ because its size varies so much with $t$. *CLIP score*: the similarity between the prompt and the generated image in CLIP L/14's shared embedding space (CLIP is a pair of image and text encoders trained so that an image and its caption get similar vectors). *FID* (lesson 6), here computed on CLIP L/14 image features against COCO-2014 validation images (a dataset of captioned everyday photos). And *GenEval* (prompts that test object counts, colours and positions) plus human preference studies for the final models. The paper reports that validation loss tracks GenEval and human preference closely as models scale.

A toy check of the timestep density, using the 2D lab of lesson 7: the same run with $t$ drawn from rf/lognorm(0, 1) instead of uniformly (the density is symmetric, so the time-convention flip does not matter). On images SD3 found the logit-normal better; a 2D toy has no perceptual detail, so this only shows *what* reweighting time does.

**Animation: Uniform versus logit-normal timesteps, SW2 versus Euler NFE**
1. Uniform t (lesson 7): 2.10, 0.61, 0.227, 0.132, 0.092, 0.078. One seed on toy data.
2. Logit-normal t: 1.60 at 1 step is again a partial collapse, not a usable sample; better at 2 (0.41), slightly better at 4 (0.195), level at 8, and higher from 16 on (0.099 against 0.078 at 64), a gap the size one seed cannot settle. One seed on toy data.

> **tip:** When reading code or papers, check the time convention before the sign of anything. Rectified flow and flow matching papers use noise at $t=0$ and target $x_1 - x_0$; SD3 and its descendants use data at $t=0$ and target $\epsilon - x_0$. The math is the same with $t$ replaced by $1 - t$.

**Quiz:** Why does SD3 sample training timesteps from a logit-normal instead of uniformly?
A. The velocity regression is easiest near t = 0 and t = 1, so spending more training samples on intermediate t gives a better model
B. Uniform sampling makes the ODE solver unstable at test time
C. Logit-normal sampling removes the need for classifier-free guidance
D. It makes the paths straight without reflow

*Answer:* A. The velocity regression is easiest near t = 0 and t = 1, so spending more training samples on intermediate t gives a better model. Esser et al. argue that near the ends the target is easy to predict (close to pure data or pure noise), and confirm experimentally that rf/lognorm(0.00, 1.00) beats uniform rectified flow. It reweights the loss over time; it does not change the paths or the sampler.

**Quiz:** Your codebase follows SD3: $z_t = (1-t)x_0 + t\epsilon$ with $x_0$ data. A colleague plugs in a rectified flow sampler that starts at $t=0$ from noise and adds $h \cdot v$. What goes wrong?
A. Nothing, the conventions are identical
B. Only the step size needs to double
C. It starts from noise at the data end of time and steps in the wrong direction; it must start at t = 1 and integrate toward t = 0 (subtracting h times the predicted velocity)
D. It works but needs logit-normal sampling at inference

*Answer:* C. It starts from noise at the data end of time and steps in the wrong direction; it must start at t = 1 and integrate toward t = 0 (subtracting h times the predicted velocity). Under SD3's convention noise lives at t = 1 and the network predicts the velocity toward noise, epsilon - x0. Sampling must run t from 1 down to 0, i.e. z goes to z - h v. Mixing conventions silently produces garbage.

## Lesson 11: Conditioning and classifier-free guidance

So far the model generates *some* sample. Products need *this kind* of sample: a class, or an image that matches a prompt. Give the network a third input, a condition $y$, and train $v_\theta(x, t, y)$ on (data, label) pairs.

Tiny example: in the 1D toy let $y$ say which blob a data point came from. Training only on pairs heading to the +2 blob, the conditional field is the single-blob field $v(x, t \mid +) = 2 + c_t\,(x - 2t)$ with $c_t = (0.25t - (1-t))/((1-t)^2 + 0.25t^2)$, the same per-blob mean target as the +2 curve in lesson 3. Following it from noise gives exactly $\mathcal{N}(2, 0.5^2)$.

*Classifier-free guidance* (CFG; [Ho and Salimans, 2022](https://arxiv.org/abs/2207.12598)) trains one network for both the conditional and the unconditional field: with probability $p_{\text{uncond}}$ the label is replaced by a null token $\varnothing$. Ho and Salimans tried $p_{\text{uncond}}$ of 0.1, 0.2 and 0.5; 0.1 and 0.2 did about equally well and 0.5 was worse. SD3 zeros the output of each of its three text encoders (pretrained networks that turn the prompt into vectors: two CLIP models and T5, lesson 12) independently with probability 46.4 percent, so all three are dropped together in about 10 percent of steps ($0.464^3 = 0.0999$).

$$
\tilde v_\theta(x, t, y) = (1 - w)\,v_\theta(x, t, \varnothing) + w\,v_\theta(x, t, y) = v_\theta(x, t, \varnothing) + w\,\big(v_\theta(x, t, y) - v_\theta(x, t, \varnothing)\big)
$$
*CFG in velocity form (Flow Matching Guide, eq. 4.93). Here the condition is a label y, not the data point x1 of lesson 2's conditional paths. w = 0 is unconditional, w = 1 plain conditional, w > 1 extrapolates away from the unconditional field.*

> **warn:** Check the convention for $w$. Ho and Salimans write $(1+w)\,\epsilon(z, c) - w\,\epsilon(z)$, so their $w = 0$ means no guidance and their $w$ equals this course's $w$ minus 1. DiT (the transformer image model of lesson 12) and SD3 report scales in this course's convention (1.0 is no guidance).

Guidance gives the same result in noise space and velocity space. At fixed $x$ and $t$ the conversion from a noise prediction to a velocity is affine, $v = A_t x + B_t \epsilon$ (lesson 9), with the same $A_t, B_t$ for the conditional and unconditional outputs. Because the weights $(1 - w)$ and $w$ add up to 1, $(1-w)(A_t x + B_t\epsilon_u) + w(A_t x + B_t \epsilon_c) = A_t x + B_t\big((1-w)\epsilon_u + w\epsilon_c\big)$: guiding the noise and then converting equals converting and then guiding.

```
# training: one network, label dropped with probability p_uncond
NULL = num_classes                                   # extra embedding row
drop = torch.rand(B) < p_uncond                      # 0.1 to 0.2 typical
y_in = torch.where(drop, torch.full_like(y, NULL), y)
loss = ((model(xt, t, y_in) - (x1 - x0)) ** 2).mean()

# sampling: two calls per step, mixed with guidance weight w
def guided_v(z, t, y, w):
    v_u = model(z, t, torch.full_like(y, NULL))      # unconditional
    v_c = model(z, t, y)                             # conditional
    return v_u + w * (v_c - v_u)                     # w = 1: no guidance
```
*Training adds three lines; sampling needs two network calls per step, so CFG doubles the NFE (in practice the two calls are often run as one batch of size 2B).*

**Animation: Unconditional, conditional and guided velocity in the 1D toy**
1. At t = 0.3 the conditional field already pushes everything toward the +2 blob: at x = 0 it is 2.73 while the unconditional field is 0.
2. Guided with w = 2: at x = 0 the velocity is 0 + 2 x 2.73 = 5.46. Guidance doubles the push wherever the two fields disagree most, which is on the side of the other blob.
3. w = 4: at x = -0.5 the guided velocity is 15.9 against 3.34 conditional. Points near the wrong blob are flung hard toward the right one. Drag t and w to explore.

**Predict:** With $w = 1$ every toy sample already lands in the +2 blob. What do you expect $w = 4$ to change about where samples land?

*Answer:* Not *which* blob (already 100 percent at $w = 1$) but the *shape*. Integrating the exact fields from 4000 noise samples (seed 2): the mean endpoint moves from 1.99 ($w = 1$) to 2.32 ($w = 2$) and 2.68 ($w = 4$), and the spread shrinks from 0.50 to 0.36 and 0.29. Guided samples are more typical of the class and less diverse, and they no longer follow the true conditional distribution $\mathcal{N}(2, 0.5^2)$.

**Animation: Exact guided endpoints in the 1D toy (4000 samples, seed 2)**
1. Fraction of samples landing on the +2 side. Unconditional (w = 0) splits 50/50; any w of 1 or more gives 100 percent.
2. Mean endpoint: -0.01, 1.99, 2.32, 2.68. Guidance pushes past the blob's centre, 2, away from the other blob.
3. Standard deviation of endpoints: 2.06 (both blobs), 0.50 (the true blob width), then 0.36 and 0.29. Higher guidance trades diversity for typicality.

On real images this is the quality-diversity tradeoff. On class-conditional ImageNet at 64x64 and 128x128, Ho and Salimans got the best FID with a little guidance (their $w$ of 0.1 or 0.3 depending on the dataset, that is 1.1 or 1.3 here) and the best Inception Score, which rewards confident, class-typical images, with strong guidance (their $w \geq 4$), with a clear tradeoff in between. DiT-XL/2 (lesson 12's class-conditional transformer) improves from FID 9.62 without guidance to 2.27 at scale 1.5. SD3 evaluated its formulations at guidance scales 1.0, 2.5 and 5.0. The Flow Matching Guide notes that the exact distribution CFG samples from is unknown.

The 2D lab with labels: the 8-Gaussians model of lesson 7 now also takes the blob index (0 to 7) through a learned embedding, with $p_{\text{uncond}} = 0.2$ and a ninth embedding row as the null token. Sampling uses 32 Heun steps per class for 1,000 noise points each; 'correct' means the nearest blob centre is the requested one.

**Animation: Guided 2D samples: four measurements per guidance weight**
1. Fraction landing in the requested blob: 0.12 unconditional (about 1 in 8, as expected), then 1.00 for every w of 1 or more. One seed on toy data.
2. Mean distance from the origin: real blobs sit at 3.02. w = 1 gives 3.01; guidance pushes samples outward, away from the unconditional field's pull toward the middle: 3.19, 3.32, 3.65. One seed on toy data.
3. SW2 to that blob's real samples (floor 0.032): 0.027 at w = 1, then 0.16, 0.26 and 0.51. Unguided conditional sampling is the faithful one; guidance moves away from the true class distribution. One seed on toy data.
4. Mean distance to the blob centre (real: 0.37): 0.37 at w = 1, a tighter 0.31 at w = 1.5, then 0.36 and 0.66 as samples overshoot the blob. One seed on toy data.

> **key:** CFG trains one network with labels randomly dropped, then samples with $v(\varnothing) + w\,(v(y) - v(\varnothing))$. It costs two network calls per step, and larger $w$ buys typicality at the price of diversity and fidelity to the true conditional distribution.

**Quiz:** A text-to-image flow samples with 28 Euler steps and classifier-free guidance. How many network evaluations does one image cost?
A. 28
B. 29, one extra for the unconditional pass
C. 56
D. 14, because guidance lets you halve the steps

*Answer:* C. 56. Each step evaluates the network twice, once with the prompt and once with the null condition: 2 x 28 = 56 (often run as one batch of two, which saves latency but not compute).

**Quiz:** A colleague trained a conditional flow with $p_{\text{uncond}} = 0$ and now wants to sample with guidance scale 3. What is the problem?
A. Nothing; guidance only needs the conditional output
B. Guidance scale 3 is too low to matter
C. Guidance only works with noise prediction, not velocity
D. The network never learned the unconditional field, so its output for the null token is meaningless

*Answer:* D. The network never learned the unconditional field, so its output for the null token is meaningless. CFG extrapolates from the unconditional field toward the conditional one. With labels never dropped, the null input was never trained. Ho and Salimans found 0.1 to 0.2 enough.

## Lesson 12: Latent flows and transformer backbones (DiT, MM-DiT)

A 256x256 RGB image is $256 \cdot 256 \cdot 3 = 196{,}608$ numbers. The latent autoencoder used by DiT turns it into a $32 \times 32 \times 4$ array: 4,096 numbers, 48 times fewer. Running a flow on the small array instead of pixels makes every network call far cheaper.

That is the idea of *latent diffusion* ([Rombach et al., 2022](https://arxiv.org/abs/2112.10752)): first train an autoencoder (encoder $E$, decoder $D$) once, then train the generative model on latents $z = E(x)$ and decode its samples with $D$. The flow math of this course is unchanged; only the data are latents.

Rombach et al. separate *perceptual compression*, removing high-frequency detail people barely see (the autoencoder's job), from *semantic compression*, learning what the image depicts (the generative model's job). Their downsampling-factor study found pixel space ($f = 1$) trains far slower, factors 4 to 16 balance cost and quality, and $f = 32$ compresses so much that quality suffers. Their generative network is a UNet (a convolutional encoder-decoder with skip connections between matching resolutions), and text enters it through cross-attention layers: each image position scores every vector of the encoded prompt by a dot product and reads a weighted mix of them (attention, defined below).

The autoencoder caps quality: the decoder cannot produce detail the latent lost. SD3 (with $f = 8$) raised latent channels from 4 to 16 and its reconstruction FID fell from 2.41 to 1.06.

**Animation: A latent flow: train in latent space, decode at the end**
1. Training: images are encoded once by the frozen encoder; the flow is trained on 32x32x4 latents with the usual straight-line target.
2. Sampling: start from a noise latent of the same shape, integrate the learned ODE, and decode the final latent into pixels. Only the decoder ever touches full resolution.

*Diffusion Transformers* (DiT, [Peebles and Xie, 2023](https://arxiv.org/abs/2212.09748)) replace the UNet with a transformer: a stack of blocks in which every token mixes in information from all other tokens through attention (weights from dot products between tokens), followed by a small per-token MLP. The latent $I \times I \times C$ is cut into $p \times p$ patches, each patch becomes one token, giving $T = (I/p)^2$ tokens. DiT tried $p = 2, 4, 8$: a smaller patch means more tokens and more compute, with almost no change in parameter count.

$$
T = \left(\frac{I}{p}\right)^2: \qquad I = 32,\; p = 2 \;\Rightarrow\; T = 256; \qquad p = 4 \Rightarrow 64; \qquad p = 8 \Rightarrow 16
$$
*Token count for a 256x256 image whose latent is 32x32. DiT-XL/2 means the XL model size with p = 2.*

Time and class must reach every block. DiT compared three ways: extra input tokens, cross-attention, and *adaptive layer norm* (adaLN), where the summed embeddings of $t$ and the class regress each block's layer-norm scale and shift. *adaLN-Zero* also regresses a scale on each residual branch and initializes it to zero, so every block starts as the identity function. adaLN-Zero won at every stage of training.

The headline finding: models with more Gflops (billions of floating-point operations) per forward pass, from bigger models or more tokens, consistently reach lower FID. DiT-XL/2 (118.6 Gflops) reaches FID 2.27 on class-conditional ImageNet 256x256 with guidance scale 1.5 (lesson 11).

**Animation: One MM-DiT block in SD3**
1. Two token streams: text from CLIP and T5 (a large pretrained language model) encoders, and 2x2 patches of the 16-channel latent. Each stream has its own weights, including the query, key and value (QKV) projections attention uses.
2. The streams are concatenated for one attention operation, so image tokens read the text and text tokens read the image. SD3 calls this equivalent to two transformers joined at attention.
3. The timestep and a pooled text vector modulate every block, as adaLN does in DiT, then each stream goes through its own MLP.

SD3's MM-DiT builds on DiT. Text and image embeddings are conceptually different, so the two token streams keep *separate weights* and meet only in attention. Model size is set by the depth $d$: hidden size $64d$, $d$ attention heads, $d$ blocks; the largest SD3 model has $d = 38$.

Worked token count: a 1024x1024 image with SD3's $f = 8$ autoencoder is a $128 \times 128 \times 16$ latent, and 2x2 patches give $64 \cdot 64 = 4096$ image tokens. At 256x256 it is $16 \cdot 16 = 256$ tokens, 16 times fewer, the same 16x ratio of pixel counts that drives lesson 10's resolution shift. Its formula $\alpha = \sqrt{m/n}$ gives 4 for that ratio; SD3's preference study settled on 3.0.

> **tip:** Reading a model card: 'latent' tells you the autoencoder's factor and channels, the '/2' in DiT-XL/2 is the patch size, and token count is $(H/(f p))^2$. Compute and memory per step grow with that count, which is why resolution is the expensive knob.

**Quiz:** A 512x512 image goes through an $f = 8$ autoencoder and a transformer with patch size 2. How many image tokens does the transformer see?
A. 1024
B. 4096
C. 256
D. 262144

*Answer:* A. 1024. The latent is 512/8 = 64 on a side; 2x2 patches make it 32 x 32 = 1024 tokens. 4096 would be the 1024x1024 case.

**Quiz:** Why does DiT initialize the adaLN-Zero residual scales to zero?
A. To remove the need for timestep conditioning
B. To make the model's first outputs equal to the data mean
C. To make every block start as the identity function, which helps large-scale training
D. To reduce the Gflops of each block

*Answer:* C. To make every block start as the identity function, which helps large-scale training. With the residual scale at zero, each block initially passes its input through unchanged, the same trick as zero-initializing the last layer of a ResNet block. adaLN-Zero adds negligible Gflops and beat cross-attention and in-context conditioning in DiT's comparison.

**Quiz:** SD3 grew its autoencoder from 4 to 16 latent channels. What does that buy and what does it cost?
A. Faster sampling at no cost
B. Fewer image tokens
C. It removes the need for a decoder
D. Better reconstruction (FID 2.41 to 1.06), so a higher ceiling on image quality, but the latent is harder to model and needs bigger flow models

*Answer:* D. Better reconstruction (FID 2.41 to 1.06), so a higher ceiling on image quality, but the latent is harder to model and needs bigger flow models. The autoencoder bounds achievable quality. SD3 found 16-channel latents reconstruct much better and that the flow model needs more capacity to exploit them, which its scaling results confirmed.

## Sources

- [Lipman et al., Flow Matching for Generative Modeling (2022)](https://arxiv.org/abs/2210.02747)
- [Liu, Gong, Liu, Flow Straight and Fast: rectified flow (2022)](https://arxiv.org/abs/2209.03003)
- [Albergo, Vanden-Eijnden, Building Normalizing Flows with Stochastic Interpolants (2022)](https://arxiv.org/abs/2209.15571)
- [Tong et al., Improving flow-based generative models with minibatch OT (2023)](https://arxiv.org/abs/2302.00482)
- [Esser et al., Scaling Rectified Flow Transformers (Stable Diffusion 3, 2024)](https://arxiv.org/abs/2403.03206)
- [Song et al., Score-Based Generative Modeling through SDEs (2020)](https://arxiv.org/abs/2011.13456)
- [Ho, Jain, Abbeel, Denoising Diffusion Probabilistic Models (2020)](https://arxiv.org/abs/2006.11239)
- [Karras et al., Elucidating the Design Space of Diffusion-Based Generative Models (EDM, 2022)](https://arxiv.org/abs/2206.00364)
- [Lipman et al., Flow Matching Guide and Code (2024)](https://arxiv.org/abs/2412.06264)
- [flow_matching library (Meta), GitHub](https://github.com/facebookresearch/flow_matching)
- [torchcfm: conditional flow matching library (Tong et al.), GitHub](https://github.com/atong01/conditional-flow-matching)
- [Ho, Salimans, Classifier-Free Diffusion Guidance (2022)](https://arxiv.org/abs/2207.12598)
- [Rombach et al., High-Resolution Image Synthesis with Latent Diffusion Models (2022)](https://arxiv.org/abs/2112.10752)
- [Peebles, Xie, Scalable Diffusion Models with Transformers (DiT, 2023)](https://arxiv.org/abs/2212.09748)
- [SciPy linear_sum_assignment documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html)
- [Salimans and Ho (2022): Progressive Distillation for Fast Sampling of Diffusion Models (v-prediction)](https://arxiv.org/abs/2202.00512)
