# Consistency models and one-step diffusion

Why one ODE step from noise fails, how consistency models map any trajectory point to its origin, how CD, CT, iCT and sCM train them, hands-on 2D labs, LCM and other distillers, and flow-map models.

Applied AI · Advanced · 11 lessons · about 165 minutes · https://devdump.katkode.com/courses/consistency-models-one-step-diffusion

Why it matters: Consistency models distill multi-step diffusion or flows.

Prerequisites: [Flow matching and rectified flow](https://devdump.katkode.com/courses/flow-matching-rectified-flow.md)

## What you will learn

- Explain why a single ODE solver step from pure noise collapses to the data mean
- Derive the score from a denoiser and write the PF ODE in EDM form
- Compute c_skip and c_out at any noise level and explain why they enforce the boundary
- Contrast consistency distillation and training, including the EMA target and the N curriculum
- Train a consistency model on a 2D toy and measure 1, 2 and 4 step samples with sliced Wasserstein
- Explain iCT's changes and the JVP behind continuous-time consistency models
- Compare LCM, LCM-LoRA, progressive, adversarial and distribution-matching distillation
- Relate shortcut models, MeanFlow and CTM to flow maps and flow matching

## Lesson 1: Why one big ODE step from noise collapses to the mean

From the flow matching course you know the recipe: a network predicts a velocity field, and sampling integrates the ODE $dx/dt = v(x, t)$ from noise to data with many small Euler steps. Each step is one full network evaluation (one **NFE**, number of function evaluations). Diffusion models sample the same way through the **probability flow ODE** (PF ODE), a deterministic ODE whose solutions, started from noise, land on data.

The cost is the number of steps. Song et al. note that iterative diffusion sampling typically needs 10 to 2000 times more compute than single-step generators such as GANs (generative adversarial networks: a generator network makes an image in one pass and is trained against a second network, the discriminator, that tries to tell its images from real ones). The EDM sampler (from Karras et al.'s paper Elucidating the Design space of diffusion Models, hence EDM) that consistency models are built on uses 35 NFE on CIFAR-10 and 79 on ImageNet 64x64 (ImageNet photos shrunk to 64 by 64 pixels). Real-time image generation needs one to four.

To see why you cannot just take bigger steps, we use a toy that has an exact answer. The data is one number drawn from a Gaussian with standard deviation $\sigma_d = 0.5$ (the same $\sigma_{data} = 0.5$ that EDM assumes for the spread of image pixels scaled to [-1, 1]). Noise is added as in EDM: $x_t = x_0 + t\,z$ with $z \sim N(0,1)$, so time $t$ is simply the standard deviation of the added noise, and $x_t$ has variance $\sigma_d^2 + t^2$ because the variances of independent parts add. Note the direction: here small $t$ is data and large $t$ is noise, the reverse of the flow matching course. Time runs from $\epsilon = 0.002$ to $T = 80$, the values that Song et al. use. At $T = 80$ the noise is 160 times the data's spread, so $x_T$ is essentially pure noise; the solver stops at a small $\epsilon$ instead of 0 to avoid numerical instability.

The next lesson derives the PF ODE of this toy from its score. Its solution has a closed form: every trajectory is its value at $\epsilon$ stretched by the factor $\sqrt{(\sigma_d^2 + t^2)/(\sigma_d^2 + \epsilon^2)}$, which grows from 1 at $\epsilon$ to 160 at $T = 80$.

$$
\frac{dx}{dt} = -t\,\nabla_x \log p_t(x) = \frac{t\,x}{\sigma_d^2 + t^2} \quad\Longrightarrow\quad x_t = x_\epsilon \sqrt{\frac{\sigma_d^2 + t^2}{\sigma_d^2 + \epsilon^2}}
$$
*The PF ODE with EDM settings and its closed-form solution: $x_t$ equals the origin $x_\epsilon$ times the square root of $(\sigma_d^2 + t^2)/(\sigma_d^2 + \epsilon^2)$. Each trajectory just stretches its starting value.*

**Animation: Toy PF ODE trajectories (sigma_d = 0.5)**
1. Read time right to left for sampling: start at a noisy value and follow the curve down to t = 0.002. Trajectories never cross, so each noisy point has exactly one origin.
2. The marked points all lie on the trajectory with origin 0.3: x = 0.4243 at t = 0.5, 0.6708 at t = 1, 1.2369 at t = 2 (and 48.0 at t = 80). Every one of them should be mapped back to 0.3.
3. Move the slider: a different origin gives a different curve. At t = 80 the origin 1.0 sits at 160.0, so the sampler must shrink the noise by a factor of 160 along a curved path.

**Predict:** Start from $x_T \sim N(0, 80^2)$ and take one single Euler step of the exact PF ODE from $t = 80$ down to $t = 0.002$. The true samples should have standard deviation 0.5. What standard deviation do the one-step samples have?

*Answer:* About **0.0051**. The Euler step uses the slope at $t = 80$, where $dx/dt \approx x/80$, and extrapolates that straight line all the way down. The result is close to the posterior mean $E[x_0 \mid x_T]$, the average of all clean values that could have produced $x_T$ (an Euler step all the way to $t = 0$ lands exactly on it, std 0.0031), which is near 0 for every input: all samples collapse to the data mean. With 2 steps the spread is 0.098, with 10 steps 0.376, and even 50 Euler steps give 0.472 (computed with numpy on the EDM time grid, rho = 7).

Where 0.0051 comes from: the step multiplies $x_T$ by $1 - 79.998 \times 80/6400.25$, about 0.000064, and 80 times that is 0.0051. The posterior mean has a closed form here: $x_T$ has variance $\sigma_d^2 + T^2$, of which only $\sigma_d^2$ came from the data, so the best guess keeps that fraction, $x_T \times 0.25/6400.25$, and 80 times that is 0.0031. The 2, 10 and 50 step runs place their steps on EDM's time grid, which packs steps near low noise; lesson 5 gives its formula and the role of $\rho$.

**Animation: Std of samples: Euler steps on the exact PF ODE**
1. Target: data has standard deviation 0.5. One Euler step gives 0.0051, so every sample is nearly the mean. The ODE is exact here; the only error is discretization.
2. Simplified: real images have curved, crossing-free but highly nonlinear trajectories, so errors are worse. The point is the same: few steps of a local solver cannot follow a curved path.

> **key:** A diffusion model knows the *local* direction at each point. One-step generation needs the *global* answer: where does the whole trajectory end? A consistency model learns that endpoint directly.

**Quiz:** Why do one-step samples from a single Euler step at t = 80 all look like the dataset average, even with a perfect score model?
A. The score model is undertrained at high noise levels
B. One Euler step extrapolates the slope at t = 80 in a straight line, which lands near the posterior mean instead of following the curved trajectory
C. The initial noise has too small a variance
D. Euler steps are stochastic and average out the samples

*Answer:* B. One Euler step extrapolates the slope at t = 80 in a straight line, which lands near the posterior mean instead of following the curved trajectory. In the toy the score is exact, yet one step gives std 0.0051. The error is pure discretization: the straight-line step from t = 80 ends near $E[x_0 \mid x_T]$, which is close to the mean for any input. Euler on the PF ODE is deterministic, and the initial noise is correctly N(0, 80^2).

## Lesson 2: Scores, denoisers and the probability flow ODE

The flow matching course trained a velocity network and met the score only in passing, in its Gaussian-path lesson. Consistency models are built on diffusion's vocabulary, so this lesson fills that gap with the toy from the last lesson. Start with one noisy reading: $x_t = 1.2369$ at noise level $t = 2$. Two questions can be asked about it. Which clean value most likely produced it? And in which direction would a small move make it more typical of noisy data? The first answer is the **denoiser**, the second the **score**, and the PF ODE is built from either one.

The **score** drives the PF ODE. It is the gradient of the log density, $\nabla_x \log p_t(x)$: an arrow pointing toward where noisy data is denser. For a Gaussian with mean 0 and variance $s^2$, $\log p = -x^2/(2s^2)$ plus a constant, so the score is $-x/s^2$; our $x_t$ has $s^2 = \sigma_d^2 + t^2$. Karras et al. write the PF ODE for any noise schedule $\sigma(t)$ as $dx/dt = -\dot\sigma(t)\,\sigma(t)$ times the score, where $\dot\sigma$ is the rate at which the noise level changes: it is the deterministic flow whose points at every time $t$ have the same distribution as data noised to level $\sigma(t)$, and running it backward follows the score out of the noise.

The **denoiser** $D(x, t)$ is a network trained to predict the clean $x_0$ from $x_t = x_0 + t\,z$ with squared error. For any input the squared error is smallest at the average of the possible targets, so the best denoiser is the **posterior mean** $E[x_0 \mid x_t]$. In the toy it has a closed form by Gaussian conditioning: $x_0$ and $x_t$ are jointly Gaussian, their covariance is $\sigma_d^2$ (only the $x_0$ part is shared) and $x_t$ has variance $\sigma_d^2 + t^2$, so the best linear guess, which for Gaussians is the exact conditional mean, is covariance over variance times $x_t$: $D(x, t) = x\,\sigma_d^2/(\sigma_d^2 + t^2)$.

$$
\nabla_x \log p_t(x) = \frac{D(x, t) - x}{t^2}, \qquad D(x, t) = E[x_0 \mid x_t = x]
$$
*The denoiser-score identity for $x_t = x_0 + t\,z$ (Tweedie's formula (Efron 2011), which EDM uses to write the PF ODE with a denoiser). In words: the score points from $x$ toward the denoiser's guess, scaled by one over the noise variance.*

Check it on the reading $x = 1.2369$, $t = 2$. The denoiser keeps the fraction $0.25/4.25$ of $x$, so $D = 0.0728$. The score of a Gaussian with variance $4.25$ is $-1.2369/4.25 = -0.2910$. The identity gives $(0.0728 - 1.2369)/4 = -0.2910$: the same number. A Monte Carlo check agrees: among 4 million simulated pairs, the 12,995 whose $x_t$ fell within 0.01 of 1.2369 had clean values averaging 0.069, the denoiser's 0.0728 up to sampling noise. So a network trained only to denoise also knows the score, which is why diffusion models are trained as denoisers.

**Animation: Denoiser and score of the toy at one noise level**
1. At t = 2 the denoiser is almost flat: noise dominates, so whatever x is, the best guess of x_0 stays near the data mean 0. The marked point is D = 0.0728 at x = 1.2369.
2. The score is a line through 0 with slope -1/(0.25 + t^2): it points back toward 0, where noisy data is densest. At x = 1.2369 it is -0.2910.
3. The identity curve (D - x)/t^2 lies exactly on the score. Move t: at low noise the denoiser approaches the identity line and the score gets steep, yet the two curves still coincide.

With the noise level equal to time, as in EDM, $\sigma(t) = t$ and $\dot\sigma = 1$, so the PF ODE says $dx/dt$ is minus $t$ times the score; with the score $-x/(\sigma_d^2 + t^2)$ that gives $dx/dt = t\,x/(\sigma_d^2 + t^2)$. Divide both sides by $x$ and integrate: $\log x$ grows by half of $\log(\sigma_d^2 + t^2)$, so $x_t$ is proportional to $\sqrt{\sigma_d^2 + t^2}$. That is the closed-form solution below: each trajectory is its value at $\epsilon$ stretched by that factor.

$$
\frac{dx}{dt} = -t\,\nabla_x \log p_t(x) = \frac{x - D(x, t)}{t}
$$
*The PF ODE in EDM form, written with the denoiser. The NVlabs EDM sampler computes exactly this slope: `d_cur = (x_hat - denoised) / t_hat`. The consistency models code computes the same slope, (x - denoised) / sigma, in the Heun sampler it adapted from the k-diffusion library.*

**Animation: Along the trajectory with origin 0.3**
1. Six points on one PF ODE trajectory, the curve from the last lesson whose origin is 0.3.
2. The denoiser's guess falls from 0.2942 to 0.0019 as noise grows. It is never 0.3: it averages over all origins that could produce x_t.
3. Score = (D - x)/t^2. It is large near the data (-1.177 at t = 0.1) and tiny at high noise (-0.0075 at t = 80), where the noisy density is wide and flat.
4. Slope dx/dt = (x - D)/t grows from 0.118 to 0.600. A local solver only ever sees one of these slopes; a consistency model must map every column to 0.3.

One more reading connects this to the flow matching course. Because $x_t = x_0 + t\,z$, the slope $(x_t - D)/t$ equals $E[z \mid x_t]$, the network's guess of the **noise** that was added. In the same Monte Carlo run the average $z$ of those 12,995 pairs was 0.584, against the slope 0.582. So in EDM's time the PF ODE velocity is a noise prediction, while flow matching's velocity uses a different time and scaling. Converting between noise, data and velocity prediction for a general Gaussian path is taught in the flow matching course's lesson on diffusion as a Gaussian path; this course only needs the EDM form above.

> **key:** One trained denoiser gives three things: the clean-data guess $D$, the score $(D - x)/t^2$, and the PF ODE slope $(x - D)/t$. A diffusion sampler integrates that slope step by step. A consistency model instead learns where the whole trajectory ends.

> **warn:** The denoiser is not the trajectory's origin. On the trajectory above, $D$ at $t = 2$ is 0.0728 while the origin is 0.3. Lemma 1 of the consistency models paper uses exactly the identity here to estimate the score from one clean sample, which is what makes consistency training possible (lesson 5).

**Quiz:** A diffusion network outputs D(x, t) = 0.5 for a noisy input x = 2.5 at noise level t = 2. What is the PF ODE slope dx/dt there, in EDM form?
A. -0.5, the score (D - x)/t^2
B. 0.5, the denoiser output itself
C. 1.0, which is (x - D)/t
D. 2.0, which is (x - D)

*Answer:* C. 1.0, which is (x - D)/t. In EDM form dx/dt = -t times the score = (x - D)/t = (2.5 - 0.5)/2 = 1.0. The score itself is (0.5 - 2.5)/4 = -0.5; multiplying by -t = -2 gives the slope 1.0. The denoiser output is the guess of x_0, not a slope.

**Quiz:** Why can a network trained only with a denoising loss be used to sample through the PF ODE?
A. Because the L2-optimal denoiser is the posterior mean, and the score equals (D - x)/t^2, so the denoiser determines the ODE's slope
B. Because the denoising loss secretly trains a consistency function
C. Because denoisers are invertible
D. It cannot: sampling needs a separate score network

*Answer:* A. Because the L2-optimal denoiser is the posterior mean, and the score equals (D - x)/t^2, so the denoiser determines the ODE's slope. Squared error is minimized by the conditional mean E[x_0 | x_t], and Tweedie's formula turns that mean into the score. The PF ODE needs only the score, so the denoiser is enough. It is not a consistency function: D at t = 2 returns 0.0728 for a point whose origin is 0.3.

## Lesson 3: Self-consistency: every point on a trajectory maps to its origin

Song, Dhariwal, Chen and Sutskever (2023) define the **consistency function** of a PF ODE: for any point $(x_t, t)$ on a solution trajectory, $f(x_t, t) = x_\epsilon$, the trajectory's origin at the smallest time $\epsilon$. A **consistency model** $f_\theta$ is a network trained to approximate it.

$$
f(x_t, t) = f(x_{t'}, t') \quad \text{for all } t, t' \in [\epsilon, T] \text{ on the same trajectory}
$$
*Self-consistency: outputs agree for every pair of points on one trajectory. This is the property the training losses enforce.*

$$
f(x, \epsilon) = x
$$
*Boundary condition: at the smallest time the function is the identity. Every consistency model must satisfy it.*

In the toy, the consistency function is available in closed form by inverting the trajectory: $f(x, t) = x\sqrt{(\sigma_d^2 + \epsilon^2)/(\sigma_d^2 + t^2)}$. Sampling is then one evaluation: draw $x_T \sim N(0, T^2)$ and output $f(x_T, T)$. With the exact $f$, the one-step samples have standard deviation 0.499994, matching the target 0.500004 (the std of $x_\epsilon$) to four decimals; the tiny gap comes from drawing $x_T$ from $N(0, T^2)$ instead of the exact $N(0, \sigma_d^2 + T^2)$.

**Animation: Points on one trajectory all map to the same origin**
1. Four points on the trajectory whose origin is 0.3, at times 0.1, 1, 10 and 80. They look nothing alike: 48.0 at t = 80 is almost pure noise.
2. Apply the consistency function to each point. All four outputs are 0.3, the shared origin. That agreement is self-consistency.
3. One-step sampling only uses the last column: a single evaluation at t = 80 turns noise 48.0 into the data point 0.3.

Compare this with the **denoiser** a diffusion model learns. It is trained with squared error to predict the clean $x_0$ from $x_t$, and the minimizer of squared error is the average of the targets, so $D(x, t) \approx E[x_0 \mid x_t]$, the posterior mean of lesson 2. For the toy, Gaussian conditioning gives $D(x, t) = x\,\sigma_d^2/(\sigma_d^2 + t^2)$ (derived there): it keeps the fraction of $x$'s variance that came from the data. Call the factor that multiplies $x$ the **gain**. At $t = 80$ the denoiser gain is 0.00004 (0.25 / 6400.25), so denoised samples have std 0.0031: the mean again. The consistency gain at $t = 80$ is the square root of 0.250004 / 6400.25, which is 0.00625, about 160 times larger, because it returns one specific sample instead of the average of all plausible ones.

**Animation: Gain applied to x: denoiser vs consistency function**
1. The consistency gain starts at 1 near t = 0.002 (so does the denoiser gain, shown next): with almost no noise, the input is already the answer.
2. The denoiser (posterior mean) shrinks much faster: 0.5 vs 0.707 at t = 0.5, 0.0099 vs 0.0995 at t = 5. The denoiser averages over all origins; the consistency function picks the one on this trajectory.

> **warn:** A consistency model is not a one-step denoiser. A network trained with plain squared-error regression (the L2 loss) to $x_0$ from $x_T$ learns the conditional mean, which is blurry for images and collapses in the toy. The consistency function is a deterministic map along ODE trajectories, so its outputs keep the full data spread.

**Quiz:** A colleague trains a network to predict the clean image from pure noise with an L2 loss on (noise, random training image) pairs, and calls it a one-step consistency model. What will its samples look like?
A. Sharp and diverse, identical to a consistency model
B. Pure noise, because the input has no information
C. A blurry average image, because L2 regression on random pairs learns the conditional mean
D. Exact copies of training images

*Answer:* C. A blurry average image, because L2 regression on random pairs learns the conditional mean. Random pairs carry no link between a given noise and a given image, so the L2-optimal output is the average of all images, like the denoiser gain 0.00004 in the toy. A consistency model is trained on pairs that lie on the same ODE trajectory, which defines a deterministic noise-to-data map.

## Lesson 4: The boundary condition and the c_skip, c_out parameterization

The boundary condition $f(x, \epsilon) = x$ is what makes training work: without it, the constant function $f \equiv 0$ is perfectly self-consistent and would be a trivial minimizer. Song et al. call it the most confining architectural constraint and enforce it with a skip connection, which adds a scaled copy of the input $x$ to the network's output, borrowing the EDM network design:

$$
f_\theta(x, t) = c_{skip}(t)\,x + c_{out}(t)\,F_\theta(x, t), \qquad c_{skip}(\epsilon) = 1,\; c_{out}(\epsilon) = 0
$$
*In words: $f_\theta$ is $c_{skip}(t)\,x$ plus $c_{out}(t)$ times $F_\theta$, any free-form network with output the same shape as $x$. At $t = \epsilon$ the network's output is multiplied by zero, so the boundary condition holds for every $\theta$.*

EDM derived its coefficients from first principles. There the network's job is to output the clean $x_0$, so $F$'s effective target is $(x_0 - c_{skip}\,x)/c_{out}$ with $x = x_0 + t\,z$. Substituting $x$, the target is $((1 - c_{skip})\,x_0 - c_{skip}\,t\,z)/c_{out}$; $x_0$ has variance $\sigma_d^2$, $z$ has variance 1 and they are independent, so the target's variance is $((1 - c_{skip})^2\sigma_d^2 + c_{skip}^2 t^2)/c_{out}^2$. EDM asks that target to have unit variance, which fixes $c_{out}^2 = (1 - c_{skip})^2\sigma_d^2 + c_{skip}^2 t^2$, and then picks $c_{skip}$ to make $c_{out}$ as small as possible, so errors in $F$ are amplified as little as possible.

The derivative of that sum with respect to $c_{skip}$ is $-2(1 - c_{skip})\sigma_d^2 + 2c_{skip}t^2$; setting it to zero gives $c_{skip}(t) = \sigma_d^2/(t^2 + \sigma_d^2)$, the toy denoiser's gain from lesson 3, and substituting back gives $c_{out}(t) = \sigma_d t/\sqrt{\sigma_d^2 + t^2}$. At $t = \epsilon = 0.002$ these give 0.999984 and 0.002, close to but not exactly 1 and 0. Song et al. (Appendix C) shift time by $\epsilon$ so the boundary holds exactly:

$$
c_{skip}(t) = \frac{\sigma_d^2}{(t-\epsilon)^2 + \sigma_d^2}, \qquad c_{out}(t) = \frac{\sigma_d\,(t-\epsilon)}{\sqrt{\sigma_d^2 + t^2}}, \qquad \sigma_d = 0.5
$$
*Used in all experiments of Song et al. (2023). In words: $c_{skip}$ is the EDM formula with $t$ replaced by $t - \epsilon$ in the squared term, and $c_{out}$ has $t - \epsilon$ in its numerator. At $t = \epsilon$ that term is zero, so $c_{skip}$ is exactly 1 and $c_{out}$ exactly 0.*

**Animation: c_skip and c_out at several noise levels (sigma_d = 0.5, eps = 0.002)**
1. Low noise (left): c_skip is 1 and c_out is 0, so the output is the input itself. At t = 0.002 exactly, the network cannot change anything.
2. High noise (right): c_skip falls to 0.0099 at t = 5 and below 0.0001 at t = 80, while c_out rises to 0.5 = sigma_d. The output is almost entirely the network's prediction, scaled to the data's std.
3. Bottom row: what F must output (as a multiple of x) for f to equal the toy's exact consistency function, from F = (f - c_skip x)/c_out. All values stay small (below 0.6): the scalings keep F's job well conditioned at every t.

**Animation: c_skip and c_out across all noise levels**
1. The curves cross at about t = 0.63, just above sigma_d = 0.5 (at t = 0.5, c_skip is 0.502 and c_out 0.352). Below it the model mostly passes x through; above it the network does most of the work.

**Predict:** Suppose an untrained $F_\theta$ outputs random garbage. What does the consistency model output at $t = 0.002$, and at $t = 80$?

*Answer:* At $t = 0.002$ it outputs exactly $x$, because $c_{out} = 0$ and $c_{skip} = 1$: the boundary condition holds from step zero of training, garbage or not. At $t = 80$ it outputs about $0.5 \times$ garbage, since $c_{skip} < 0.0001$ there. Training propagates correctness outward from the boundary, which is why low noise levels are learned first and errors accumulate as $t$ grows.

Later work kept the idea but simplified the coefficients. In **TrigFlow** (Lu and Song, 2024, named for its trigonometric weights) noise is mixed as $x_t = \cos(t)\,x_0 + \sin(t)\,z$ with $z \sim N(0, \sigma_d^2 I)$ for $t \in [0, \pi/2]$. Since $\cos^2 t + \sin^2 t = 1$ and data and noise both have variance $\sigma_d^2$, $x_t$ keeps variance $\sigma_d^2$ at every $t$. The consistency model is $f_\theta(x_t, t) = \cos(t)\,x_t - \sin(t)\,\sigma_d F_\theta(x_t/\sigma_d, t)$, so $c_{skip} = \cos t$ and $c_{out} = -\sigma_d \sin t$. Both equal the boundary values 1 and 0 at $t = 0$. The paper notes TrigFlow is a special case of flow matching, the formulation of the flow matching course.

**Quiz:** A teammate drops c_skip and c_out and uses f(x, t) = F(x, t) directly, trained with the consistency loss only. What is the main risk?
A. Training becomes slower but converges to the same solution
B. Nothing ties the outputs to data, so a constant output such as f = 0 minimizes the loss
C. The model can no longer be sampled in one step
D. The ODE solver in the teacher becomes unstable

*Answer:* B. Nothing ties the outputs to data, so a constant output such as f = 0 minimizes the loss. Self-consistency only says outputs agree along a trajectory; a constant function agrees everywhere. The boundary condition f(x, eps) = x anchors the chain to real data, and the paper states it precludes the trivial solution. (Song et al. also allow a piecewise version that returns x at t = eps, but some anchor is required.)

## Lesson 5: Training: consistency distillation, consistency training, EMA

We cannot compute the true consistency function for images, so training enforces self-consistency between **adjacent** times. Discretize $[\epsilon, T]$ into $N$ points $t_1 = \epsilon < t_2 < \dots < t_N = T$ using the EDM grid $t_i = (\epsilon^{1/\rho} + \tfrac{i-1}{N-1}(T^{1/\rho} - \epsilon^{1/\rho}))^\rho$ with $\rho = 7$. In words: take the $\rho$-th roots of $\epsilon$ and $T$, space $N$ points evenly between them, and raise each back to the power $\rho$; the high power bunches points near $\epsilon$. Karras et al. found $\rho = 3$ nearly equalizes the solver error per step, but $\rho$ from 5 to 10 gives better images because errors at low noise matter most, and settled on $\rho = 7$. With $N = 18$ the grid is 0.002, 0.0075, 0.0229, 0.0599, 0.1395, 0.2964, 0.5853, 1.0882, ..., 80: dense at low noise, sparse at high noise.

**Consistency distillation (CD)** uses a pretrained diffusion model as the teacher: its network $s_\phi$, with its own weights $\phi$, estimates the score, so it supplies the slope of the PF ODE. Take a data point $x$, add noise to get $x_{t_{n+1}} = x + t_{n+1} z$, run *one* ODE solver step with the teacher to get $\hat{x}_{t_n}$, then pull the two model outputs together:

$$
\mathcal{L}_{CD} = \mathbb{E}\big[\lambda(t_n)\, d\big(f_\theta(x_{t_{n+1}}, t_{n+1}),\; f_{\theta^-}(\hat{x}^{\phi}_{t_n}, t_n)\big)\big], \qquad \theta^- \leftarrow \text{stopgrad}(\mu\theta^- + (1-\mu)\theta)
$$
*$f_\theta$ is the online network (gets gradients). $f_{\theta^-}$ is the target network, a slowly trailing copy of it with no gradient. The loss is a weighted distance $d$ between their outputs on the two adjacent points.*

Reading the formula: the expectation averages over data points, step indices $n$ and noise draws, and $\lambda(t_n)$ is a per-step weight; $\lambda \equiv 1$, every step weighted equally, worked well. The distance $d$ is L2 (squared difference), L1 (absolute difference) or **LPIPS** (Learned Perceptual Image Patch Similarity, Zhang et al. 2018): both images go through a pretrained image classifier, and $d$ compares their internal features, with weights fitted to human judgments of which images look alike. The target weights $\theta^-$ are an **exponential moving average** (EMA) of $\theta$: after every update $\theta^-$ becomes $\mu$ times itself plus $1 - \mu$ times $\theta$, so with $\mu$ near 1 it trails the online network slowly, and stopgrad means no gradient flows into it.

**Animation: One consistency distillation update**
1. Sample a data point and a step index n, then noise it to time t_n+1 (the noisier of the two adjacent times).
2. The online network maps the noisy point to its estimate of the origin.
3. The frozen teacher moves the same point one ODE step down to t_n. This is the only place the diffusion model is used: one step, not a full sample.
4. The target network maps the less noisy point to its origin. Both points lie (approximately) on one trajectory, so both outputs should agree.
5. The loss pulls the online output toward the target. Gradients flow only into theta; the target is then updated as an EMA of theta.

**Animation: One CD step on the toy, numbers from numpy**
1. Draw a data point and an adjacent pair of grid times from the N = 18 EDM grid.
2. Noise the data to the higher time. In the toy the teacher score is exact: -x/(0.25 + t^2).
3. One Euler step down to t_lo gives 0.7239. The true trajectory through 1.1705 passes 0.7525 at t_lo: the solver step has error.
4. Plug in the exact consistency function as both networks. The two outputs still differ (0.4887 vs 0.4702) because x_lo is off the trajectory.
5. So the zero-loss solution of discrete CD is not the exact consistency function: it inherits the teacher solver's error, which Theorem 1 bounds by O(dt^p) for a p-th order solver.

How large is that inherited error? In the toy everything is linear, so we can solve for the model that makes the CD loss exactly zero on the N-point grid (a chain of per-step gains starting from 1 at $\epsilon$) and sample from it in one step. The result depends on the teacher's solver and on $N$, exactly as Theorem 1 predicts.

**Animation: One-step sample std of the zero-loss CD model (target 0.5)**
1. With N = 18 and an Euler teacher the distilled model under-spreads samples by 15% (std 0.4230). A second-order Heun teacher cuts the error to 5.5% (0.5276).
2. More grid points shrink both errors (N = 80: 0.4823 and 0.5012). Song et al. found Heun with N = 18 best on CIFAR-10, and CD quality insensitive to N once N is large enough.

**Consistency training (CT)** drops the teacher. Every distillation method in this course needs one, including **progressive distillation** (PD; Salimans and Ho, 2022), which repeatedly trains a student to do in one step what its teacher does in two. CT estimates the score from the data itself. Since $x_t = x + t z$, the score of the Gaussian around the clean $x$ is $-(x_t - x)/t^2$, and averaging it over every clean $x$ that could have produced $x_t$ gives the true score (Song et al., Lemma 1): $\nabla \log p_t(x_t) = -E[(x_t - x)/t^2 \mid x_t]$. Using the one known $x$ is an **unbiased** estimate: right on average, noisy for any single sample. Plug it into the Euler step: the slope, minus $t$ times the score, becomes $(x_t - x)/t = z$, so stepping from $t_{n+1}$ down to $t_n$ gives $x + t_{n+1} z + (t_n - t_{n+1}) z$, and $\hat{x}_{t_n}$ is exactly $x + t_n z$: the same data point noised with the **same** $z$ at the lower level.

$$
\mathcal{L}_{CT} = \mathbb{E}\big[\lambda(t_n)\, d\big(f_\theta(x + t_{n+1} z,\, t_{n+1}),\; f_{\theta^-}(x + t_n z,\, t_n)\big)\big]
$$
*No diffusion model anywhere. In the toy example, the CT pair is (1.1705, 0.7683) versus the CD pair (1.1705, 0.7239); the true trajectory point is 0.7525.*

The single-sample estimate is noisy, so CT has more variance than CD. Theorem 2 shows that as the grid gets finer the two losses agree up to $o(\Delta t)$, a remainder that shrinks faster than the grid spacing $\Delta t$, so CT uses a curriculum that grows $N$ during training ($N$ starts at $s_0 = 2$ and rises to $s_1 + 1 = 151$ with $s_1 = 150$ on CIFAR-10): small $N$ means faster, more biased learning early, large $N$ means less bias at the end.

> **tip:** About the EMA target: the decay $\mu$ of the target network sits inside the loss (separate from the slow EMA of the weights that every paper keeps for sampling), and Song et al. found a slow copy stabilizes training, like the lagging target networks of deep reinforcement learning. Their CIFAR-10 CD run used $\mu = 0$ (the target is a stopgrad copy of $\theta$) and ImageNet used 0.95. Song and Dhariwal (2023) later argued it should be **zero** for CT (an earlier argument was flawed); removing it notably improved FID (defined just below; lower is better). They call this target network the teacher, but it is not a diffusion model.

**FID** (Frechet Inception Distance, recalled from the flow matching course) is the image-quality score behind every result in this course: real and generated images go through the Inception image classifier, a Gaussian is fitted to each set's features, and FID is the distance between the two Gaussians, so lower is better. Lesson 6 runs exactly this CT loss on a 2D toy, where a simpler distance between point clouds replaces FID, and measures what the grid curriculum and the EMA target are for.

**Quiz:** You have no pretrained diffusion model and a large image dataset. Which method can you use, and what replaces the teacher?
A. Consistency distillation, with the online network acting as the teacher
B. Neither: consistency models always need a pretrained diffusion model
C. Progressive distillation, starting from a random teacher
D. Consistency training, where the score is estimated from the known clean image as -(x_t - x)/t^2, giving the pair x + t_n+1 z and x + t_n z

*Answer:* D. Consistency training, where the score is estimated from the known clean image as -(x_t - x)/t^2, giving the pair x + t_n+1 z and x + t_n z. CT needs only data. Using the clean image that generated the noisy point gives an unbiased score estimate, and one Euler step with it lands on x + t_n z with the same noise draw. CD and progressive distillation both need a trained teacher.

**Quiz:** A CD run uses an Euler teacher with N = 18 and reaches near-zero training loss, but one-step samples are slightly too smooth (under-dispersed). What change most directly attacks the cause?
A. Train longer at the same settings
B. Use a higher-order teacher solver (Heun) or more grid points N
C. Increase the EMA decay to 0.99999
D. Set c_out(eps) to 0.5

*Answer:* B. Use a higher-order teacher solver (Heun) or more grid points N. Zero CD loss means the model copies the teacher's one-step solver error, which accumulates along the chain (15% in the toy with Euler, N = 18). Heun or larger N shrinks it (5.5% with Heun, 0.2% with Heun and N = 80). Training longer cannot fix a biased target, and c_out(eps) must stay 0.

## Lesson 6: Build it: consistency training on a 2D toy

Everything so far used closed-form toy functions. This lesson trains a real network with the CT loss of lesson 5, on a 2D toy small enough for a laptop CPU: **two moons**, two interleaved half circles of points, rescaled so each coordinate has std 0.5 to match $\sigma_d$. The network is a 3-layer MLP with 256 units. Every number below comes from one run with one seed on toy data, with 2 CPU threads; treat differences of a few thousandths as noise.

How do we score samples without FID? With the **sliced Wasserstein distance** (SW), written from scratch: project both point clouds onto 256 random directions, sort each projection, and compare the sorted lists point by point (in 1D, optimal transport just matches sorted values). Lower is better, and it is in data units. Two independent held-out sets of 5000 points score 0.0131, the floor any sampler can reach with 5000 samples. As a reference we also trained an ordinary EDM denoiser on the same data (EDM preconditioning, 30000 iterations, noise levels drawn half lognormal (log of the level normally distributed) and half log-uniform on [0.002, 80]); it is the teacher in lesson 9.

```
SD, EPS, T, RHO = 0.5, 0.002, 80.0, 7.0      # sigma_data, eps, T, rho
def cmodel(net, x, t):          # f = c_skip x + c_out F(c_in x, c_noise)
    cs = SD**2 / ((t - EPS)**2 + SD**2)
    co = SD * (t - EPS) / torch.sqrt(SD**2 + t**2)
    cin = 1 / torch.sqrt(t**2 + SD**2)
    F = net(cin[:, None] * x, torch.log(t) / 4)
    return cs[:, None] * x + co[:, None] * F
def grid(N):                    # EDM rho = 7 grid from EPS to T
    i = torch.arange(N, dtype=torch.float64)
    return ((EPS**(1/RHO) + i/(N-1) * (T**(1/RHO) - EPS**(1/RHO)))**RHO).float()
def N_ct(k, K, s0=2, s1=150):   # original CT curriculum (Song et al., App. C)
    return math.ceil(math.sqrt(k/K * ((s1+1)**2 - s0**2) + s0**2) - 1) + 1
def mu_ct(N, s0=2, mu0=0.9):    # EMA decay of the target network
    return math.exp(s0 * math.log(mu0) / N)
def sliced_w2(a, b, dirs):      # from scratch: project, sort, compare
    pa, pb = (a @ dirs.T).sort(0)[0], (b @ dirs.T).sort(0)[0]
    return ((pa - pb)**2).mean().sqrt().item()
```
*Excerpt of the lab script: boundary-exact c_skip and c_out (lesson 4), EDM's c_in and c_noise input scalings, the rho = 7 grid, and the N and EMA schedules in the consistency models paper's form (s0 = 2, s1 = 150, mu0 = 0.9, the paper's CIFAR-10 CT values, reused here).*

```
for k in range(K):
    N = N_ct(k, K); mu = mu_ct(N); ts = grid(N)
    n = torch.randint(0, N - 1, (B,))            # adjacent pair t_n < t_n+1
    t_lo, t_hi = ts[n], ts[n + 1]
    x0 = data[torch.randint(0, len(data), (B,))]
    z = torch.randn_like(x0)                     # ONE noise draw, shared
    out = cmodel(net, x0 + t_hi[:, None] * z, t_hi)
    with torch.no_grad():                        # target network, no grad
        tgt = cmodel(target, x0 + t_lo[:, None] * z, t_lo)
    loss = ((out - tgt)**2).sum(1).mean()        # squared L2, lambda = 1
    opt.zero_grad(); loss.backward(); opt.step()
    with torch.no_grad():                        # target = EMA of online net
        for pt, p in zip(target.parameters(), net.parameters()):
            pt.mul_(mu).add_(p, alpha=1 - mu)

@torch.no_grad()
def sample(net, taus=(), n=5000):                # () = 1 step, (0.8,) = 2 steps
    x = cmodel(net, torch.randn(n, 2) * T, torch.full((n,), T))
    for tau in taus:                             # re-noise to tau, jump again
        x = x + math.sqrt(tau**2 - EPS**2) * torch.randn(n, 2)
        x = cmodel(net, x, torch.full((n,), tau))
    return x
```
*The CT update and the multistep sampler, as run. The lab also keeps a separate slow EMA (0.999) of the weights for evaluation, as the papers do; the target network is the mu_ct EMA above.*

**Animation: One-step CT samples during training (12x12 histogram)**
1. Reference: the EDM teacher sampled with Heun, 18 steps (35 NFE): two interleaved moons. Sliced Wasserstein to held-out data 0.0185; two held-out sets differ by 0.0131.
2. CT after 6666 of 40000 iterations (grid N = 62), one step: 0.1094. One smeared band along the moons' diagonal: only the coarse layout is learned.
3. After 19998 iterations (N = 107): 0.0998. The grid is finer, so targets are less biased, but the band is still blurred.
4. After 39996 iterations (N = 151): 0.0686, in one network evaluation. The band sharpens and the arcs begin to separate; a single step still blurs them. One seed.

**Predict:** The same run sampled with 1, 2 and 4 steps (re-noising to 0.8, then 2.0, 0.8, 0.3; not tuned). Will the extra steps help this learned model? (Lesson 7 shows a closed-form toy model where they do not.)

*Answer:* Yes. One step scores 0.0686, two steps 0.0370, four steps 0.0334. A trained network is less accurate at $T$ than at moderate noise, so the second jump from $\tau = 0.8$ repairs much of the first jump's error, as the next lesson explains. For scale, the teacher needs Heun with 35 NFE to reach 0.0185; plain Euler on the teacher gives 0.4930 in 1 step (the mean collapse of lesson 1, std 0.012), 0.2023 in 4 and 0.0601 in 18.

**Animation: Sliced Wasserstein to held-out data (lower is better)**
1. The EDM teacher needs many steps: one Euler step collapses to the mean, four are still far off, Heun with 35 NFE is close to the floor.
2. CT from scratch, no teacher: one step beats 4 plain Euler steps of the teacher by a wide margin, and 2 to 4 steps close much of the remaining gap to the 35-NFE teacher. One seed on toy data.

Now break things on purpose. **Remove the boundary parameterization** ($f = F$, keeping only the input scaling) and train with the same loss. Lesson 4 predicted that nothing then anchors the chain to data. The run confirms it: one-step SW 0.5000, with sample std 0.003 and 0.004 per coordinate against 0.5 for the data. **Use a coarse fixed grid**, $N = 4$ for the whole run: SW 0.2644, because each adjacent pair spans a huge noise range and the CT target is biased. **Use the final fine grid from the start**, $N = 151$ with no curriculum: 0.4646 in one step, almost as bad as no anchor, yet 0.0632 in two steps. With 151 points each pair is so close that information from the boundary creeps outward slowly: after 40000 iterations the model is good at moderate noise and still poor at $T$. The curriculum gets 0.0686 in one step.

**Animation: Ablations, one-step sliced Wasserstein (one seed)**
1. The full recipe against three broken variants, 40000 iterations each. Same seed, same data, same network.
2. No anchor: samples collapse to a point (std about 0.003). Fixed N = 4 plateaus early because its targets stay biased. Fixed N = 151 has not yet carried the boundary's information up to T. The curriculum avoids both failures.

> **warn:** Do not read these toy numbers as rankings for images. They are one seed on a 2D toy with a small MLP; the papers' own ablations, on CIFAR-10 and ImageNet, are what support each design choice. The lab shows the mechanism: the boundary term anchors the chain, and grid size trades bias for variance.

**Quiz:** Your CT run on a new dataset produces one-step samples that all look nearly identical and the loss is tiny. Which bug fits best?
A. The EMA target decay is slightly too high
B. The grid curriculum ends at N = 150 instead of 200
C. The sliced Wasserstein metric uses too few directions
D. The output wrapper lost c_skip and c_out, so a near-constant function satisfies self-consistency

*Answer:* D. The output wrapper lost c_skip and c_out, so a near-constant function satisfies self-consistency. A tiny loss with collapsed samples is the trivial solution: without the boundary condition, a constant output agrees with itself at every pair of times. The other changes shift quality a little; none produces a collapse with near-zero loss.

**Quiz:** Why does the lab grow N from 2 to 151 during training instead of using N = 151 throughout?
A. Small N gives biased but low-variance targets that teach coarse structure fast; large N reduces the bias later, which is the tradeoff Song et al. describe for the CT curriculum
B. Large N makes each step cheaper
C. N must equal the batch size
D. The EMA decay is undefined for large N

*Answer:* A. Small N gives biased but low-variance targets that teach coarse structure fast; large N reduces the bias later, which is the tradeoff Song et al. describe for the CT curriculum. With few grid points each CT pair spans a big noise gap, so the target is biased but the signal is strong; with many points the target is nearly unbiased but adjacent outputs differ little. Starting coarse and refining combines both.

## Lesson 7: One-step and two-step sampling, and what the steps buy

One-step sampling is $x = f_\theta(x_T, T)$ with $x_T \sim N(0, T^2)$. Consistency models can also trade compute for quality. **Multistep consistency sampling** (Algorithm 1 in Song et al.) alternates denoising and noise injection: after the first jump, add fresh noise to bring the sample back to a chosen time $\tau$, then jump to the origin again.

$$
x \leftarrow f_\theta(x_T, T); \quad \hat{x}_{\tau} = x + \sqrt{\tau^2 - \epsilon^2}\, z; \quad x \leftarrow f_\theta(\hat{x}_{\tau}, \tau), \qquad z \sim N(0, I)
$$
*Two-step sampling. The noise scale $\sqrt{\tau^2-\epsilon^2}$ turns a sample at level $\epsilon$ into one at level $\tau$: independent noise variances add, and $\epsilon^2$ plus $\tau^2 - \epsilon^2$ is $\tau^2$. More times $\tau_1 > \tau_2 > \dots$ give more steps.*

**Animation: Two-step sampling on the toy with the exact f**
1. Draw noise at T = 80. Here x_T = 104, a 1.3-sigma draw (104 is 1.3 times the noise std of 80).
2. One evaluation maps it to its trajectory's origin: 104 times 0.00625 = 0.65. This alone is a valid sample (1 NFE).
3. Re-noise to tau = 2 with z = -0.7: 0.65 + 2.0 x (-0.7) = -0.75. The sample now sits on a different trajectory.
4. Jump again: -0.75 times 0.2425 = -0.1819. With an exact f both outputs are equally valid samples; with a learned f, step 2 can repair step 1's errors.

**Predict:** Take the zero-loss CD model from lesson 5 (Euler teacher, N = 18), whose one-step samples have std 0.4230 instead of 0.5. Does adding a second step at some grid time tau fix it?

*Answer:* No. Computing every grid tau gives a two-step std between 0.4222 and 0.4230. In this toy the model's error is the same 15% shrink at every t above about 3 and is already about 13% at t = 1.09, so step 2 repeats the mistake. Multistep sampling helps only when the model is **more accurate at tau** than at T, which is typical for real networks because errors build up from the boundary outward.

**Animation: Two-step std vs tau (hypothetical: step 1 biased, exact at tau)**
1. Simplified scenario: the first jump has the 15% shrink of the CD Euler model (std 0.4230) but the model is exact at tau. Re-noising to a tiny tau barely helps: 0.4263 at tau = 0.1.
2. Larger tau washes out step 1's error: 0.4958 at tau = 2, 0.4993 at tau = 5. Too large a tau hands the hard jump back to the model; Song et al. pick tau by ternary search on FID (try two taus in a range, drop the third beyond the worse one, repeat).

**Animation: Sequential network evaluations per sample**
1. A 50-step ODE sampler runs the network 50 times in sequence. In the toy, 50 Euler steps still only reach std 0.4724 of the target 0.5.
2. A two-step consistency sampler: 2 NFE, 25 times fewer sequential evaluations.
3. One step: 1 NFE, a 50x saving. Each NFE costs about the same, since the consistency model reuses the diffusion architecture.

On real images the savings come with a quality gap. Song et al. report FID (defined in lesson 5; lower is better) for CD with LPIPS: **3.55** in 1 step and **2.93** in 2 steps on CIFAR-10, against 2.04 for the EDM sampler at 35 NFE. On ImageNet 64x64, CD gets **6.20** and **4.70**, against 2.44 for EDM at 79 NFE. The same multistep procedure also gives zero-shot editing, meaning tasks the model was never trained for: inpainting (filling in missing pixels), colorization and super-resolution (adding detail to a low-resolution image). Algorithm 4 of Song et al. runs the multistep sampler and, after every jump, puts the known parts of the given image back in.

**Quiz:** Your 1-step consistency model makes slightly wrong images, mostly in coarse structure. Which second-step tau is the better first guess?
A. A moderate tau, large enough that fresh noise covers the coarse errors but well below T
B. tau = eps, so the second step changes nothing
C. tau = T, to restart from pure noise
D. No tau can help; use a 50-step ODE sampler

*Answer:* A. A moderate tau, large enough that fresh noise covers the coarse errors but well below T. In the hypothetical toy run, tau = 0.1 barely helped (0.4263) while tau = 2 recovered 0.4958. Fresh noise must be big enough to hide step 1's errors, but tau = T throws away step 1 and repeats the same hard jump. tau = eps adds no noise, so f returns its input.

**Quiz:** The toy's CD Euler model gets no benefit from a second step, while real CD models improve from FID 3.55 to 2.93 on CIFAR-10. What explains the difference?
A. Real models use stochastic ODE solvers
B. The toy uses the wrong noise scale in re-noising
C. The toy's error is a uniform scale bias at all high t, while real networks are more accurate at moderate noise than at T
D. Two-step FID is measured with a different metric

*Answer:* C. The toy's error is a uniform scale bias at all high t, while real networks are more accurate at moderate noise than at T. Re-noising to tau only helps if f is better at tau than at T. In the toy the CD error is about 13% to 15% at every t above 1, so step 2 repeats it. Both cases use the same deterministic Algorithm 1 and the same re-noising formula.

## Lesson 8: Improved and continuous-time consistency training: iCT and sCM

**Improved consistency training (iCT).** Song and Dhariwal (2023) made CT beat CD without any teacher. The changes: remove the EMA from the teacher (the target network of lesson 5), so $\theta^- = \theta$; replace LPIPS (which shares ImageNet features with the FID evaluator) with the **Pseudo-Huber** loss $d(x, y) = \sqrt{\lVert x - y\rVert^2 + c^2} - c$; sample noise levels from a lognormal distribution (mean -1.1, std 2.0) instead of uniformly over the grid; double $N$ at set intervals, from 10 up to 1280; and weight each pair by $\lambda(\sigma_i) = 1/(\sigma_{i+1} - \sigma_i)$, so finer steps count more.

$$
N(k) = \min\big(s_0\, 2^{\lfloor k/K' \rfloor},\, s_1\big) + 1, \qquad K' = \Big\lfloor \frac{K}{\log_2 \lfloor s_1/s_0 \rfloor + 1} \Big\rfloor
$$
*iCT's discretization curriculum: training iteration $k$ of $K$ uses a grid of $N(k)$ points, doubling every $K'$ iterations from $s_0 + 1$ to $s_1 + 1$ ($s_0 = 10$, $s_1 = 1280$ on CIFAR-10, so 8 stages). The original CT schedule grew $N$ along a square-root curve instead.*

Pseudo-Huber is a smooth version of Huber's robust loss: for differences much smaller than $c$ it behaves like squared distance divided by $2c$, for large ones like plain distance, so outliers pull less. The paper sets $c = 0.00054\sqrt{d}$ for images with $d$ pixel values, so $c$ grows with the typical distance between images; CIFAR-10 has $32 \times 32 \times 3 = 3072$ values, $\sqrt{3072} \approx 55.4$, and $c \approx 0.03$. Lognormal means the log of the noise level is normal with mean -1.1 and std 2.0, so a typical level is $e^{-1.1} \approx 0.33$ and high noise gets less weight. Result, with the deeper iCT-deep network (standard iCT gets 2.83 and 2.46 on CIFAR-10): FID **2.51** in 1 step and **2.24** in 2 steps on CIFAR-10, **3.25** and **2.77** on ImageNet 64x64.

**Continuous-time consistency models (sCM, s for simple, stable and scalable).** Taking $N \to \infty$ removes the solver discretization error that lesson 5 measured. The loss then asks that $f_\theta$ stop changing along the trajectory, and its gradient needs the time derivative $df/dt$: how the output moves when $t$ and $x_t$ move together along the PF ODE. That is a **Jacobian-vector product** (JVP), the network's derivative applied to one direction, here $(dx_t/dt, 1)$, computed in one extra forward-mode pass (forward-mode automatic differentiation carries each value's derivative along with it as the network runs forward) without building the full Jacobian. Training this way was unstable.

Lu and Song (2024) fixed this with TrigFlow, time conditioning that feeds $t$ to the network directly (with the earlier transform, the log of $\sigma_d \tan t$, a term in the tangent blows up as $t$ nears $\pi/2$), tangent normalization (dividing $df/dt$ by its norm plus 0.1 so it stays bounded) and adaptive weighting (a small learned function of $t$ that balances the loss across noise levels), and scaled to 1.5B parameters on ImageNet 512x512. Trained from data it is called sCT, distilled from a teacher sCD. Two-step FIDs: **2.06** on CIFAR-10 (teacher 2.01), **1.48** on ImageNet 64x64 (teacher 1.33), **1.88** on ImageNet 512x512 (teacher 1.73), which the paper describes as within 10% of the teacher (on ImageNet 64x64 the ratio is about 11%).

$$
\nabla_\theta\, \mathbb{E}\Big[-w(t)\, \sigma_d \sin(t)\, F_\theta^{\top}\!\big(\tfrac{x_t}{\sigma_d}, t\big)\, \frac{d f_{\theta^-}(x_t, t)}{dt}\Big], \qquad \frac{d f_{\theta^-}}{dt} = \nabla_{x_t} f_{\theta^-}\, \frac{dx_t}{dt} + \partial_t f_{\theta^-}
$$
*The continuous-time CM gradient in TrigFlow form (Lu and Song, Sec. 4.2), with $\theta^-$ = stopgrad($\theta$). The tangent $df/dt$ is one JVP with tangent vector $(dx_t/dt, 1)$; normalization divides it by its norm plus $c = 0.1$; warmup ramps it in over 10k iterations.*

The toy makes $df/dt$ concrete. Take the point $x = 1.2369$ at $t = 2$ on the trajectory with origin 0.3, where the PF ODE slope is 0.5821. Along the true trajectory the exact consistency function never changes, so its total derivative must be 0. A perturbed model that returns 0.32 instead of 0.3 at $t = 2$ (10% times $t/(1+t)$ too large) gives $df/dt = 0.0033$: its output drifts as the point slides down the trajectory, and that nonzero tangent is exactly what the sCM gradient above feeds back into $F_\theta$. The MeanFlow lesson uses the same JVP trick.

```
import torch
sd, eps = 0.5, 0.002
def f_exact(x, t):                     # toy consistency function (lesson 3)
    return x * torch.sqrt((sd**2 + eps**2) / (sd**2 + t**2))
def f_pert(x, t):                      # the same, 10% wrong at high t
    return f_exact(x, t) * (1 + 0.1 * t / (1 + t))
x = torch.tensor(1.2369, dtype=torch.float64); t = torch.tensor(2.0, dtype=torch.float64)
dxdt = t * x / (sd**2 + t**2)          # PF ODE slope at (x, t)
for f in (f_exact, f_pert):
    out, dfdt = torch.func.jvp(f, (x, t), (dxdt, torch.ones_like(t)))
    print(f.__name__, round(out.item(), 4), dfdt.item())
# f_exact 0.3 2.7755575615628914e-17
# f_pert 0.32 0.003333274605959558
```
*Run here (CPU PyTorch). One JVP with tangent (dx/dt, 1) gives df/dt along the trajectory. For the exact consistency function it is zero up to rounding; for a model that is off by a t-dependent factor it is not, and the continuous-time loss pushes it back to zero.*

**Animation: CIFAR-10 FID (lower is better), as reported in the papers**
1. One step. Original CT (8.70) roughly matched progressive distillation (8.34); CD reached 3.55; iCT-deep 2.51 and sCT 2.85, all without adversarial training. EDM shown at 35 NFE as the multi-step reference (2.01 in the sCM paper).
2. Two steps. Everything improves: PD 5.58, CT 5.83, CD 2.93, iCT-deep 2.24, sCT 2.06, almost equal to the 35-step teacher. Numbers are from Song et al. 2023, Song and Dhariwal 2023, and Lu and Song 2024.

Lesson 9 reruns the iCT changes one at a time on the 2D toy. Latent consistency models and the non-consistency distillers (progressive, adversarial, distribution matching) follow in lesson 10.

> **key:** Consistency models learn the end of the ODE trajectory, not its slope. The boundary condition anchors the chain at the data; adjacent-time agreement (from a teacher's ODE step or from the data itself) propagates it to high noise; extra steps re-noise and jump again to trade compute for quality.

**Quiz:** Why did Song and Dhariwal replace LPIPS with a Pseudo-Huber loss in improved consistency training?
A. LPIPS cannot be differentiated
B. Pseudo-Huber is required for one-step sampling
C. LPIPS made training diverge on CIFAR-10
D. LPIPS uses ImageNet-trained features like the FID evaluator, which can inflate FID, and it costs an extra network pass

*Answer:* D. LPIPS uses ImageNet-trained features like the FID evaluator, which can inflate FID, and it costs an extra network pass. The iCT paper names two downsides of LPIPS: possible evaluation bias because LPIPS and the Inception network behind FID both learned from ImageNet, and the compute of backpropagating through an extra network. Pseudo-Huber is robust to outliers and twice differentiable.

**Quiz:** In continuous-time consistency training, what does the JVP compute, and what value should it have for a perfect model?
A. The gradient of the loss with respect to the weights; zero at convergence
B. The score of the data; equal to (D - x)/t^2
C. The total derivative df/dt of the model output along the PF ODE trajectory; zero, because the exact consistency function is constant along a trajectory
D. The second derivative of f with respect to t; one

*Answer:* C. The total derivative df/dt of the model output along the PF ODE trajectory; zero, because the exact consistency function is constant along a trajectory. The JVP with tangent (dx_t/dt, 1) gives df/dt along the trajectory. The exact f maps every point of a trajectory to the same origin, so its tangent is 0 (2.8e-17 in the toy run). A perturbed model has a nonzero tangent (0.0033), which the loss uses as its training signal.

## Lesson 9: Build it: iCT knobs, distillation and a progressive baseline

Lesson 8 listed iCT's changes; this lab turns them on and off on the same two-moons toy, and adds two teacher-based baselines: consistency distillation from the EDM teacher, and progressive distillation. All runs use the same MLP, 40000 iterations, one seed, and the sliced Wasserstein distance (SW) of lesson 6. The teacher is the EDM denoiser from lesson 6.

```
# iCT changes, each one flag in the lab script
N = min(10 * 2 ** (k // Kp), 1280) + 1           # doubling curriculum
lg = torch.log(ts.double())                      # lognormal over grid pairs
e = torch.erf((lg + 1.1) / (math.sqrt(2) * 2.0))  # P_mean -1.1, P_std 2.0
p = (e[1:] - e[:-1]).float()
n = torch.multinomial(p / p.sum(), B, replacement=True)
lam = 1 / (ts[n + 1] - ts[n])                    # lambda = 1/(sigma_i+1 - sigma_i)
c = 0.00054 * math.sqrt(2)                       # Pseudo-Huber c for d = 2
with torch.no_grad():
    tgt = cmodel(net, x_lo, t_lo)                # mu = 0: target = stopgrad(net)
d2 = ((out - tgt) ** 2).sum(1)
loss = (lam * (torch.sqrt(d2 + c**2) - c)).mean()

# CD: the target point comes from one Heun step of the frozen teacher
d = (x_hi - denoiser(teacher, x_hi, t_hi)) / t_hi
x_e = x_hi + (t_lo - t_hi) * d
d2_ = (x_e - denoiser(teacher, x_e, t_lo)) / t_lo
x_lo = x_hi + (t_lo - t_hi) * 0.5 * (d + d2_)
```
*Excerpts of the lab script as run. iCT: N doubling from 11 to 1281 points, lognormal pair sampling, lambda weighting, Pseudo-Huber with c = 0.00054 sqrt(d), no EMA in the target. CD: the target point is one Heun step of the teacher (N = 18, target = stopgrad copy).*

One-step SW (floor 0.0131): original CT 0.0686, full iCT 0.0474. Turning single pieces of iCT back off: squared L2 instead of Pseudo-Huber 0.0529; uniform pair sampling instead of lognormal 0.0349; an EMA target ($\mu_0 = 0.9$ schedule) instead of $\mu = 0$ 0.0684. Consistency distillation from the teacher: 0.0259. With two steps the order changes: iCT 0.0223, L2 0.0161, uniform 0.0231, EMA target 0.0169, CD 0.0285.

**Animation: Sliced Wasserstein, iCT ablations and CD (one seed, toy data)**
1. One step. Full iCT beats original CT without any teacher, and dropping the EMA target (iCT's mu = 0) is the change that matters most at one step: putting it back loses the gain. One seed, and the two-step results show it does not hold there.
2. Not every paper result transfers: on this toy, uniform pair sampling beats lognormal, and L2 is close to Pseudo-Huber. Lognormal and c were tuned on images; one seed cannot rank small gaps.
3. CD with a Heun teacher has the best one-step score: the teacher's ODE step gives low-variance targets on this easy data.
4. Two steps. Every CT variant improves a lot, and the one-step ranking reshuffles. CD barely changes (0.0259 to 0.0285, within noise). Unlike lesson 7's toy, real CD models do gain from a second step.

**Progressive distillation baseline.** Start from the teacher's 64-step Euler sampler on the EDM grid (the deterministic sampler that progressive distillation's DDIM amounts to). Each round trains a student, initialized from its teacher, so that one student step from $t_i$ to $t_{i+2}$ lands where two teacher steps land; the student target is the denoiser value that makes that single step exact. Then halve again: 64, 32, 16, 8, 4, 2, 1, six rounds of about 6,700 iterations each, 40000 in total like the other runs.

**Animation: Progressive distillation: SW after each halving round**
1. On two moons, PD hardly degrades: 0.0154 at 32 steps, 0.0168 at 1 step, level with the 35-NFE teacher. Salimans and Ho's CIFAR-10 table degrades much more (FID 2.57 at 8 steps, 9.12 at 1).

Side by side at one network evaluation: progressive distillation 0.0168, consistency distillation 0.0259, iCT 0.0474, original CT 0.0686. That ordering is a property of this toy, not a law: the two-moons flow is probably simple enough for a 2D MLP to absorb each halving almost perfectly (the lab did not test why), whereas on images every halving compounds error and the papers find CD, iCT and sCT ahead of PD at one step, while original CT only roughly ties it (lesson 8's CIFAR-10 chart). The honest lesson is about cost: PD needed a trained teacher plus six sequential rounds; CT and iCT needed only data. Rectified flow with reflow is the other classic few-step route; it is built and measured in the flow matching course's second build-it lesson (straightening a 2D flow with OT pairs and reflow), so it is not repeated here.

> **key:** Read the lab for mechanisms, not rankings: one seed, a 2D toy, a small MLP. What the papers support: CD's targets are only as good as the teacher's step; CT needs no teacher but has noisier targets; extra steps help both on images (CD 3.55 to 2.93, lesson 7). Toy-only observations: CD barely moved with a second step, and dropping the EMA target helped most at one step but not at two. Tuned constants such as the lognormal schedule may not transfer to a new data type.

**Quiz:** In the lab's iCT code, the target is computed with the online network under no_grad (mu = 0). What exactly does the gradient flow through?
A. Both the online output and the target output
B. Only the target output
C. Neither; the loss is minimized by the EMA update
D. Only the online output at the higher noise level; the target at the lower level is a constant for this step

*Answer:* D. Only the online output at the higher noise level; the target at the lower level is a constant for this step. torch.no_grad makes the target a constant, which is the stopgrad of theta. Song and Dhariwal argue the CT objective is only valid with theta^- = theta, so iCT drops the EMA and keeps this stop-gradient. In the lab, restoring an EMA target was the most damaging one-step change.

**Quiz:** On the toy, progressive distillation reaches teacher quality at 1 step, but on CIFAR-10 its FID goes from 2.57 at 8 steps to 9.12 at 1. What is the best explanation?
A. The toy's PD run used more iterations than the other methods
B. Each halving asks the student to match two teacher steps in one; a 2D MLP on two moons can do that almost exactly, while on images each round leaves error that the next round inherits and compounds
C. PD only works in low dimensions
D. Sliced Wasserstein cannot detect PD's errors

*Answer:* B. Each halving asks the student to match two teacher steps in one; a 2D MLP on two moons can do that almost exactly, while on images each round leaves error that the next round inherits and compounds. All lab runs used 40000 iterations. PD works on images too (3.00 FID at 4 steps), but its error compounds over rounds; the toy is simple enough that each round is nearly exact. SW does detect errors: it separated every other method.

## Lesson 10: Latent consistency models in practice, and other few-step distillers

Lessons 6 and 9 trained consistency models on a 2D toy. Production text-to-image models are distilled from big latent diffusion models instead, and several families compete. This lesson takes them in order: LCM (consistency distillation with guidance built in), LCM-LoRA (the same as a plug-in adapter), progressive distillation, ADD and DMD, each with what it costs and how it fails.

**Latent Consistency Models (LCM)**, Luo et al. 2023, apply CD in the **latent space** of Stable Diffusion. Stable Diffusion runs its diffusion not on pixels but on a compressed code from an autoencoder, which shrinks each side of the image by 8 and keeps 4 channels per position (a 512x512 image becomes a 64x64x4 grid); a decoder turns the code back into an image. The teacher uses **classifier-free guidance** (CFG), taught in the flow matching course's lesson on conditioning and guidance: each step runs the model with and without the prompt and extrapolates past the conditional prediction by a guidance scale, which costs two network passes per step.

$$
\tilde{\epsilon}_\theta(z_t, \omega, c, t) = (1 + \omega)\,\epsilon_\theta(z_t, c, t) - \omega\,\epsilon_\theta(z_t, \varnothing, t)
$$
*LCM's guided noise prediction, which replaces the plain one inside its augmented PF ODE. $c$ is the text prompt, $\varnothing$ the empty prompt, $\omega$ the guidance scale. LCM samples $\omega$ from $[2, 14]$ during training and feeds it to the student as an extra input.*

LCM distills this guided teacher by solving the *augmented* PF ODE above, so the student bakes guidance into one pass, and uses a **skipping-step** target ($t_{n+k}$ to $t_n$ with $k = 20$) instead of adjacent steps on the 1000-step schedule (the 1000 discrete noise levels Stable Diffusion was trained on): that cuts the schedule from 1000 points to 50. A 768x768 LCM for 2 to 4 steps took about 32 A100 GPU hours (the paper's figure caption says 4,000 training steps; the A100 is NVIDIA's data-center graphics card). Sampling uses the same alternate-denoise-and-renoise loop as lesson 7, run in latent space and decoded at the end.

**LCM-LoRA** (Luo et al., second report) trains the distillation not as a full model but as a **LoRA**, a small low-rank update added to the frozen weights. The update has 67.5M trainable parameters for SD v1.5 and 197M for SDXL (Stable Diffusion XL, the larger Stable Diffusion model). The paper calls these weights an *acceleration vector* $\tau_{LCM}$ and shows it plugs into fine-tuned Stable Diffusion models and style LoRAs **without further training**, combined as $\lambda_1 \tau' + \lambda_2 \tau_{LCM}$ for a style LoRA $\tau'$.

```
import torch
from diffusers import DiffusionPipeline, LCMScheduler

pipe = DiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-xl-base-1.0",
    variant="fp16", torch_dtype=torch.float16,
).to("cuda")
pipe.scheduler = LCMScheduler.from_config(pipe.scheduler.config)
pipe.load_lora_weights("latent-consistency/lcm-lora-sdxl")

image = pipe(
    "Self-portrait oil painting, a beautiful cyborg with golden hair, 8k",
    num_inference_steps=4,        # 4 network passes instead of 20 to 50
    guidance_scale=1.0,           # LCM-LoRA: best between 1.0 and 2.0
    generator=torch.manual_seed(42),
).images[0]
```
*From the diffusers LCM guide (not run here: needs an NVIDIA GPU). Only the scheduler and the LoRA change. The guide finds LCM-LoRA sensitive to high guidance_scale, best between 1.0 and 2.0; the full LCM-SDXL UNet was trained with guidance in [3, 13].*

The comparison below names more methods. **DDIM** (denoising diffusion implicit models, Song, Meng and Ermon 2020) is a deterministic diffusion sampler that steps along the same kind of ODE. **ADD** (adversarial diffusion distillation) trains its student with two signals. One is a discriminator, a classifier learning to tell real images from the student's, which the student tries to fool: the GAN idea, here with the hinge loss, which only penalizes scores on the wrong side of a margin. The other is a score distillation loss: noise the student's image, let the frozen teacher denoise it, and pull the student toward the teacher's answer. The discriminator reads features from a frozen vision transformer (ViT), an image network built from transformer layers over image patches.

**Progressive distillation** gets its own numbers too (Salimans and Ho, Table 2): starting from an 8192-step teacher on CIFAR-10, FID is 2.57 at 8 steps, 3.00 at 4, 4.51 at 2 and 9.12 at 1, and the whole halving procedure costs no more than training the original model. The mechanism is the one lesson 9 ran on the 2D toy.

**DMD** (distribution matching distillation) lowers the Kullback-Leibler (KL) divergence from the generator's distribution to the data's, the average over generated samples of $\log p_{fake}(x) - \log p_{real}(x)$, which is zero only when the two distributions match. Moving a generated sample to lower it means following the real score minus the fake score: the teacher supplies the real score, and a second diffusion model, trained on the generator's own outputs, supplies the fake one.

A worked DMD gradient on a 1D toy (our numbers, closed form): data $N(0, 0.5^2)$, a generator that currently outputs too narrow a spread, $N(0, 0.3^2)$. Noise both to level $t$; each stays Gaussian, so the real score at $x$ is $-x/(0.25 + t^2)$ and the fake score $-x/(0.09 + t^2)$. At $x = 0.6$ and $t = 0.5$ they are $-1.2$ and $-1.765$, so real minus fake is $+0.565$: the update pushes the sample **outward**, widening the generator's spread toward the data's. At $t = 1$ the difference is $0.071$ and at $t = 2$ only $0.0055$: high noise blurs the two distributions together, so most of the signal comes from moderate noise levels.

**Animation: DMD direction on a 1D toy: real score minus fake score**
1. Generator std 0.3, data std 0.5, t = 0.5. Positive for x > 0 and negative for x < 0: every sample is pushed away from 0, so the generated spread grows.
2. Same mismatch at t = 2: the curve is almost flat (0.0055 at x = 0.6). Heavy noise hides the difference between the two distributions.
3. Set the generator std to 0.5: the curve is zero everywhere. When the distributions match, the DMD gradient vanishes, which is the fixed point it trains toward.
4. Generator std 0.8, too wide: the sign flips and samples are pulled inward. Simplified: the original DMD also needs a regression loss to the teacher to avoid mode collapse; its follow-up DMD2 (2024) replaces it with a GAN loss and more frequent fake-score updates.

DMD's fake score comes from a second diffusion model, initialized from the teacher and trained with the ordinary denoising loss on the generator's own outputs as they change. On its own the distribution loss is unstable: the paper reports that omitting its **regression loss** (LPIPS distance between the generator's output and the teacher's deterministic ODE output for the same noise, on a precomputed set of noise-image pairs) leads to training instability and a propensity for mode collapse, meaning whole parts of the data distribution stop being generated. For text-to-image it distills Stable Diffusion v1.5 at guidance scale 3 (best FID) or 8 (a high-guidance model).

**Animation: Five ways to distill a diffusion teacher into few steps**
1. Progressive distillation (Salimans and Ho, 2022): train a student so that 1 of its DDIM steps matches 2 teacher steps, then make the student the new teacher. 8192 steps down to 4, FID 3.0 on CIFAR-10 at 4 steps.
2. Consistency distillation needs no multi-stage chain: one model, trained on single-ODE-step pairs, samples in 1 step. LCM is the same idea in Stable Diffusion's latent space with guidance built in.
3. ADD (Sauer et al., 2023): the student gets a score distillation loss from a frozen teacher plus a hinge GAN loss from a discriminator on frozen ViT features. SDXL-Turbo is SDXL distilled with ADD for 1 to 4 steps.
4. DMD (Yin et al., 2023): minimize an approximate KL between generator and data distributions, whose gradient is the difference of a real score and a learned fake score, plus a regression loss to teacher outputs.
5. Consistency training is the one route here that needs no teacher at all, so its quality is not capped by one.

Reported results for the non-consistency methods: DMD reaches FID 2.62 on ImageNet 64x64 in one step and 11.49 on zero-shot COCO-30k (30,000 captions from the MS COCO photo dataset; zero-shot means the model never trained on COCO, and FID compares its images for those captions with the real photos), generating 512x512 images at 20 FPS (images per second) with FP16 inference; their Figure 1 comparison lists 90 ms per image vs 2590 ms for Stable Diffusion. The ADD paper reports that ADD-XL (ADD applied to SDXL) beats LCM-XL (LCM on SDXL) and GAN baselines in one step in user studies and matches its SDXL teacher at four steps. Later few-step distillers mix these families: SDXL-Lightning (Lin, Wang and Yang 2024) combines progressive and adversarial distillation on SDXL at 1024px, Hyper-SD (Ren et al. 2024) runs consistency distillation within time-step segments and adds human feedback learning and score distillation, and TCD (Zheng et al. 2024) extends LCM with a trajectory consistency function and strategic stochastic sampling.

> **warn:** Failure modes and costs: distillation that only copies the teacher (CD, LCM, PD) inherits the teacher's errors, while adding a GAN loss against real data, as CTM does in the next lesson, can even beat the teacher. Adversarial losses (ADD) bring GAN training complexity. The sCM paper notes that variational score distillation methods (the real-minus-fake score family) such as DMD can produce overly smooth samples with limited diversity. Continuous-time CM training was unstable until sCM's fixes. Without such a loss, 1-step quality still trails the multi-step teacher.

**Quiz:** You need a one-step text-to-image model and have no budget for training a new diffusion model, but you do have a strong pretrained latent diffusion model with classifier-free guidance. Which approach fits best?
A. Latent consistency distillation (LCM) or adversarial diffusion distillation from that model
B. Consistency training from scratch on pixels
C. Progressive distillation from 8192 steps in pixel space
D. Plain L2 regression from noise to random images

*Answer:* A. Latent consistency distillation (LCM) or adversarial diffusion distillation from that model. LCM and ADD both start from an existing latent diffusion teacher and target 1 to 4 steps; LCM distills the guided ODE directly (about 32 A100 hours for its 768x768 model). CT from scratch means training a new model; PD takes many halving stages; noise-to-random-image regression learns the mean.

**Quiz:** You have a community fine-tune of SDXL in an anime style and want 4-step generation today, with no GPU budget for training. What is the cheapest route the LCM papers support?
A. Load the published LCM-LoRA for SDXL on top of the fine-tune, switch to the LCM scheduler, and keep guidance_scale near 1 to 2
B. Run full LCM distillation on the fine-tune (about 32 A100 hours)
C. Consistency training from scratch on anime images
D. Raise guidance_scale to 13 with the default scheduler

*Answer:* A. Load the published LCM-LoRA for SDXL on top of the fine-tune, switch to the LCM scheduler, and keep guidance_scale near 1 to 2. LCM-LoRA is a training-free acceleration module: the paper shows it plugs into fine-tuned Stable Diffusion models, and the diffusers guide recommends guidance_scale between 1.0 and 2.0 with it. Full LCM distillation or CT means training; high guidance without the LCM scheduler just runs the slow sampler.

**Quiz:** In DMD, a generated sample sits where the fake score and the real score are equal. What does the distribution-matching term do to it, and why does DMD still add a regression loss?
A. It moves the sample strongly toward the teacher's output; the regression loss is only for speed
B. It adds noise to the sample; regression removes the noise
C. It inverts the sign of the score; regression fixes the sign
D. Nothing at that point, since real minus fake is zero; the regression loss to teacher ODE outputs keeps the generator from collapsing onto a few modes, which the paper reports without it

*Answer:* D. Nothing at that point, since real minus fake is zero; the regression loss to teacher ODE outputs keeps the generator from collapsing onto a few modes, which the paper reports without it. The update direction is real score minus fake score, zero where they agree (as in the toy when the stds match). The paper reports that dropping the regression loss leads to instability and mode collapse.

## Lesson 11: Flow maps: shortcut models, MeanFlow and consistency trajectory models

Back to the flow matching course's 1D toy: noise $N(0, 1)$ at $t = 0$, data two blobs at $\pm 2$ with std 0.5 at $t = 1$. The learned flow preserves order, so the noise sample 0.5 ends at 1.8511 (computed by integrating the exact marginal velocity; the prereq gives it as about 1.85). One Euler step fails here too: at $t = 0$ every noise point is paired with every data point, so the velocity is the data mean minus the point, $0 - 0.5 = -0.5$, and the step lands on 0, between the blobs. A consistency model fixes this by jumping to the end. A **flow map** generalizes it: jump from any time to any other time.

Boffi, Albergo and Vanden-Eijnden define the flow map $X_{s,t}$ of an ODE as the map with $X_{s,t}(x_s) = x_t$ for every trajectory: it carries the point at time $s$ to the same trajectory's point at time $t$. Two properties follow. $X_{s,s}$ is the identity (the boundary condition of lesson 4, at every time). And jumps compose: going from $s$ to $t$ then from $t$ to $\tau$ equals going from $s$ to $\tau$ directly, which is self-consistency with two free times. A consistency model is the special case that always jumps to the data end; the paper shows consistency models and consistency trajectory models are special cases of its framework and relates progressive distillation to it.

$$
X_{t,\tau}\big(X_{s,t}(x)\big) = X_{s,\tau}(x), \qquad X_{s,s}(x) = x, \qquad \partial_t X_{s,t}(x) = b_t\big(X_{s,t}(x)\big)
$$
*Composition, boundary condition, and the link to the velocity field $b_t$: following the flow map in its second time argument moves at the ODE's velocity. For a tiny jump, the flow map's rate of change is the flow matching velocity.*

Two numbers on the toy say what a flow map stores. Define the **average velocity** over a jump as displacement over time. From $t = 0$ to $t = 1$ the point moves from 0.5 to 1.8511, so the average velocity is 1.3511, while the instantaneous velocity at the start is $-0.5$: the trajectory first drifts left, then swings right toward the upper blob. A model that outputs the average velocity for $(0, 1)$ lands exactly on 1.8511 in one step. That is the whole idea of the methods below: learn finite jumps, not just tangents.

**Animation: Prereq toy: the trajectory from noise 0.5**
1. The exact trajectory of the noise sample 0.5 (t = 0 is noise and t = 1 is data, the prereq's convention). It first dips a little (0.4696 at t = 0.25), then climbs to 1.8511.
2. Instantaneous velocity: -0.5 at the start, peaking near 2.17 mid-way. One Euler step uses only the first value and lands at 0.5 - 0.5 = 0.
3. Average velocity from 0 to t, (z_t - 0.5)/t: -0.122, 0.669, 1.154, 1.351. The last one carries 0.5 exactly to 1.8511 in one step: 0.5 + 1 x 1.351.

**Shortcut models** (Frans, Hafner, Levine and Abbeel, 2024) condition one network on the step size $d$: $s(x_t, t, d)$ is the direction such that $x_t + s\,d$ is the correct point at $t + d$ (time runs from noise at 0 to data at 1, as in the prereq). Training mixes two targets. At $d = 0$ the shortcut is the flow, so the ordinary flow matching loss is the base case. For larger steps, self-consistency says one step of size $2d$ equals two steps of size $d$. About a quarter of each batch gets self-consistency targets, computed with EMA weights; the smallest step is 1/128, so there are 8 step sizes from 1/128 to 1. One network, one training run, any step budget from 1 to 128.

$$
s(x_t, t, 2d) = \tfrac{1}{2}\, s(x_t, t, d) + \tfrac{1}{2}\, s(x'_{t+d}, t + d, d), \qquad x'_{t+d} = x_t + s(x_t, t, d)\, d
$$
*The shortcut self-consistency target. On the toy with exact maps: s(0.5, 0, 0.5) = 0.6686 reaches 0.8343, then s(0.8343, 0.5, 0.5) = 2.0336; their average 1.3511 is exactly the size-1 shortcut.*

**MeanFlow** (Geng, Deng, Bai, Kolter and He, 2025) names the target directly: the average velocity $u(z_t, r, t) = \frac{1}{t - r}\int_r^t v(z_\tau, \tau)\,d\tau$. Note its convention: $t = 1$ is noise and $t = 0$ is data, so one-step sampling is $z_0 = z_1 - u(z_1, 0, 1)$. Differentiating $(t - r)\,u = \int_r^t v$ with respect to $t$ gives the **MeanFlow identity** below, which turns the integral into something trainable: the right side needs only the instantaneous velocity (known from the flow matching target) and the total derivative of $u$ along the trajectory.

$$
u(z_t, r, t) = v(z_t, t) - (t - r)\,\frac{d}{dt} u(z_t, r, t), \qquad \frac{d}{dt} u = v\, \partial_z u + \partial_t u
$$
*The MeanFlow identity. The total derivative is a Jacobian-vector product of $u_\theta$ with tangent $(v, 0, 1)$ in its inputs $(z, r, t)$. Check on the toy (prereq time): at t = 0.5, u = 0.66855 and v minus t times du/dt = 0.66855.*

```
import torch
from torch.func import jvp

def meanflow_loss(u_net, x, eps, r, t):
    # MeanFlow time: t = 1 is noise, t = 0 is data; z_t = (1 - t) x + t eps
    z = (1 - t) * x + t * eps
    v = eps - x                      # conditional velocity dz/dt
    fn = lambda z_, r_, t_: u_net(z_, r_, t_)
    u, dudt = jvp(fn, (z, r, t), (v, torch.zeros_like(r), torch.ones_like(t)))
    u_tgt = (v - (t - r) * dudt).detach()   # stop-gradient target
    return ((u - u_tgt) ** 2).mean()

torch.manual_seed(0)
net = torch.nn.Sequential(torch.nn.Linear(4, 64), torch.nn.SiLU(), torch.nn.Linear(64, 2))
u_net = lambda z, r, t: net(torch.cat([z, r, t], 1))
x, eps = torch.randn(8, 2) * 0.5, torch.randn(8, 2)
t = torch.rand(8, 1); r = t * torch.rand(8, 1)   # r <= t; MeanFlow sets most pairs to r = t
print(meanflow_loss(u_net, x, eps, r, t).item())
```
*The MeanFlow loss as in the paper's Algorithm 1 (jvp with tangent (v, 0, 1)), without its adaptive weighting. Run here on an untrained MLP to check it executes: with seed 0 it printed 2.590968132019043. When r = t the target reduces to v, the flow matching loss.*

MeanFlow samples $(r, t)$ from a logit-normal distribution and keeps $r \neq t$ for only 25% of samples (the best setting in its ablation); the rest are plain flow matching. Trained from scratch on ImageNet 256x256, MeanFlow-XL/2 (676M parameters) reaches FID **3.43 with one network evaluation** and 2.93 with two (2.20 for the longer-trained XL/2+). For scale, the shortcut paper reports 10.6 at one step for its DiT-XL on ImageNet 256 (3.8 at 128 steps).

**Consistency trajectory models** (CTM; Kim et al., 2023) came first and work in EDM time like this course. The network outputs $G_\theta(x_t, t, s)$, the jump from $t$ down to any $s \le t$, parameterized as $\frac{s}{t} x_t + (1 - \frac{s}{t})\, g_\theta(x_t, t, s)$, so $s = t$ is the identity. As $s$ approaches $t$, $g$ becomes the denoiser $E[x \mid x_t]$, so one network is both a jumper and a score model. CTM trains with a soft consistency loss against a teacher, a denoising loss, and a GAN loss, and samples by jumping down, re-noising part way, and jumping again ($\gamma$-sampling). One-step FID: 1.73 on CIFAR-10 (class-conditional; 1.98 unconditional) and 1.92 on ImageNet 64x64.

**Animation: The flow map family: which jumps each model learns**
1. A flow map takes a point, a start time and an end time. Every model in this course learns some slice of it.
2. Infinitesimal jumps are the velocity (flow matching, the prereq). Jumps always ending at the data are the consistency function (lessons 3 to 9). Progressive distillation learns jumps between fixed grid times; flow map matching covers it too.
3. Shortcut models and MeanFlow learn every jump size from scratch, with flow matching as the zero-size base case. CTM learns every jump from a teacher and adds a GAN loss.

> **key:** A consistency model learns one column of the flow map: jumps to the data end. Flow-map models learn jumps between any two times, so the step budget becomes a sampling-time choice, and the zero-length jump is just flow matching, which lets them train from scratch in one run.

> **warn:** Mind the time conventions when reading these papers. EDM, consistency models and CTM put data at small $t$. The flow matching course and shortcut models put noise at $t = 0$ and data at $t = 1$. MeanFlow puts noise at $t = 1$. Same ideas, flipped signs.

**Predict:** On the toy, a flow-map model is exact for jumps of size 0.5 but you sample with one jump of size 1 using the shortcut rule. What do you get, and how does it compare with one Euler step of the flow?

*Answer:* Exactly 1.8511. The shortcut self-consistency rule builds the size-1 direction from two exact half-steps: (0.6686 + 2.0336)/2 = 1.3511, and 0.5 + 1.3511 = 1.8511. One Euler step of the true flow uses the start velocity -0.5 and lands on 0, the gap between the blobs. Two Euler steps reach 1.1625, still short. Learning finite jumps removes discretization error that no velocity model can avoid with few steps.

**Quiz:** What does the MeanFlow identity let you train, and what extra computation does it need per step?
A. The instantaneous velocity; it needs an ODE solve per step
B. A discriminator; it needs a GAN loss
C. The average velocity u over [r, t], using the flow matching velocity plus a Jacobian-vector product for du/dt with tangent (v, 0, 1)
D. A teacher's endpoint; it needs a pretrained diffusion model

*Answer:* C. The average velocity u over [r, t], using the flow matching velocity plus a Jacobian-vector product for du/dt with tangent (v, 0, 1). The identity u = v - (t - r) du/dt expresses the average velocity without the integral. v comes from the flow matching target and du/dt is one JVP through the network (the same tool sCM uses for df/dt in lesson 8). No teacher and no GAN: MeanFlow trains from scratch.

**Quiz:** A colleague says CTM, shortcut models and MeanFlow all need a pretrained teacher, like LCM. Which statement is correct?
A. CTM as published distills from a teacher (with denoising and GAN losses), while shortcut models and MeanFlow train from scratch in one run with flow matching as their base case
B. All three need a teacher
C. Only shortcut models need a teacher
D. None of them can sample in one step

*Answer:* A. CTM as published distills from a teacher (with denoising and GAN losses), while shortcut models and MeanFlow train from scratch in one run with flow matching as their base case. CTM's headline results distill a teacher (its soft consistency loss compares teacher and student jumps); the paper also reports a teacher-free variant, 2.39 one-step FID on unconditional CIFAR-10. Shortcut models and MeanFlow bootstrap from their own flow matching term, so they need only data. All three can sample in one step (CTM 1.73 on CIFAR-10, MeanFlow 3.43 on ImageNet 256).

## Sources

- [Song, Dhariwal, Chen, Sutskever: Consistency Models (arXiv 2303.01469)](https://arxiv.org/abs/2303.01469)
- [Song and Dhariwal: Improved Techniques for Training Consistency Models (arXiv 2310.14189)](https://arxiv.org/abs/2310.14189)
- [Lu and Song: Simplifying, Stabilizing and Scaling Continuous-Time Consistency Models (arXiv 2410.11081)](https://arxiv.org/abs/2410.11081)
- [Luo et al.: Latent Consistency Models (arXiv 2310.04378)](https://arxiv.org/abs/2310.04378)
- [Salimans and Ho: Progressive Distillation for Fast Sampling of Diffusion Models (arXiv 2202.00512)](https://arxiv.org/abs/2202.00512)
- [Sauer et al.: Adversarial Diffusion Distillation (arXiv 2311.17042)](https://arxiv.org/abs/2311.17042)
- [Yin et al.: One-step Diffusion with Distribution Matching Distillation (arXiv 2311.18828)](https://arxiv.org/abs/2311.18828)
- [Karras et al.: Elucidating the Design Space of Diffusion-Based Generative Models (arXiv 2206.00364)](https://arxiv.org/abs/2206.00364)
- [SDXL-Turbo model card (Stability AI)](https://huggingface.co/stabilityai/sdxl-turbo)
- [openai/consistency_models reference code](https://github.com/openai/consistency_models)
- [Song et al.: Score-Based Generative Modeling through Stochastic Differential Equations (arXiv 2011.13456)](https://arxiv.org/abs/2011.13456)
- [NVlabs/edm reference sampler (generate.py)](https://github.com/NVlabs/edm/blob/main/generate.py)
- [Luo et al.: LCM-LoRA, A Universal Stable-Diffusion Acceleration Module (arXiv 2311.05556)](https://arxiv.org/abs/2311.05556)
- [Hugging Face diffusers: Latent Consistency Model guide](https://huggingface.co/docs/diffusers/v0.36.0/en/using-diffusers/inference_with_lcm)
- [Kim et al.: Consistency Trajectory Models (arXiv 2310.02279)](https://arxiv.org/abs/2310.02279)
- [Boffi, Albergo, Vanden-Eijnden: Flow map matching with stochastic interpolants (arXiv 2406.07507)](https://arxiv.org/abs/2406.07507)
- [Frans, Hafner, Levine, Abbeel: One Step Diffusion via Shortcut Models (arXiv 2410.12557)](https://arxiv.org/abs/2410.12557)
- [Geng et al.: Mean Flows for One-step Generative Modeling (arXiv 2505.13447)](https://arxiv.org/abs/2505.13447)
- [Liu, Gong, Liu: Flow Straight and Fast, Rectified Flow (arXiv 2209.03003)](https://arxiv.org/abs/2209.03003)
- [Lin, Wang, Yang: SDXL-Lightning, Progressive Adversarial Diffusion Distillation (arXiv 2402.13929)](https://arxiv.org/abs/2402.13929)
- [Ren et al.: Hyper-SD, Trajectory Segmented Consistency Model for Efficient Image Synthesis (arXiv 2404.13686)](https://arxiv.org/abs/2404.13686)
- [Zheng et al.: Trajectory Consistency Distillation (TCD, arXiv 2402.19159)](https://arxiv.org/abs/2402.19159)
