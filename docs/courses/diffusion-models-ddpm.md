# Diffusion models from scratch: DDPM, scores, samplers and guidance

Build a diffusion model from the ground up: the noising process, the bound that becomes noise prediction, score matching and Langevin dynamics, DDIM sampling and guidance, with a toy you train in NumPy.

ML foundations · Core · 14 lessons · about 190 minutes · https://devdump.katkode.com/courses/diffusion-models-ddpm

Why it matters: Image, video, audio and protein generators are diffusion models; the flow-matching and one-step courses assume this foundation.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Compute x_t from x_0 in one jump with alpha-bar, and read the signal-to-noise ratio off a noise schedule
- Derive why the DDPM bound reduces to predicting the added noise, and what the simplified loss reweights
- Explain why noise prediction learns the score and why annealing over noise levels fixes Langevin sampling
- Implement DDPM training and sampling in NumPy and check samples against the true distribution
- Explain why DDIM can sample a DDPM-trained model in 20 to 50 steps and what eta controls
- Apply classifier and classifier-free guidance and predict their effect on fidelity and diversity
- Diagnose schedule and sampler failures such as nonzero terminal SNR and noisy few-step sampling

## Lesson 1: Generating data by learning to undo noise

Start with a tiny problem. You have 10,000 numbers: about 30 percent sit near -1 and 70 percent near +1, each bump with a standard deviation of 0.15. Write a program that prints *new* numbers with the same spread: roughly 30 percent near -1, 70 percent near +1 and almost none in between.

A photo is the same problem with many more numbers. A 32x32 colour image from the CIFAR-10 dataset is 3,072 numbers (32 x 32 pixels x 3 colours), and real photos fill only a tiny, oddly shaped part of that space. A *generative model* is a program that learns such a distribution from examples and then draws new samples from it.

The naive fix fails even in one dimension. Fit a single Gaussian to the 10,000 numbers (mean 0.4, variance 0.8625, the maximum-likelihood fit from the probability course) and sample from it: 37.7 percent of its samples land between -0.5 and 0.5, where the real data has 0.04 percent. One simple shape cannot follow two bumps.

Other model families attack this in different ways. GANs train a generator against a second network that tries to tell real from fake; autoregressive models produce one number at a time, each conditioned on the previous ones. Diffusion models take a third route.

The idea comes from [Sohl-Dickstein et al., 2015](https://arxiv.org/abs/1503.03585): *systematically and slowly destroy structure* in the data with a fixed forward process that adds a little Gaussian noise at each step, then *learn the reverse process* that restores it. After enough steps nothing of the data is left, only a standard Gaussian, which is easy to sample. To generate, start from Gaussian noise and run the learned reverse steps.

[Ho, Jain and Abbeel, 2020](https://arxiv.org/abs/2006.11239) (DDPM, *denoising diffusion probabilistic models*) made this produce high quality images: an FID of 3.17 on CIFAR-10. FID (Frechet Inception Distance) compares statistics of image features from a pretrained classifier between generated and real images; lower is better.

**Animation: The toy data being noised, step by step (percent of samples per bin)**
1. Step 0: the data. 30 percent of the mass sits in the two bins around -1 and 70 percent in the two bins around +1. Nothing lies between -0.5 and 0.5.
2. Step 50 of 1000 (DDPM's schedule, lesson 2): the bumps have widened a little and a trickle of mass has leaked into the middle bins.
3. Step 200: the two bumps have blurred into one lopsided hill. The 30/70 split is still visible as a heavier right side.
4. Step 400: almost a single bell curve, slightly shifted to the right.
5. Step 1000: a standard Gaussian, symmetric about 0 (1.2 percent falls outside the plotted range). Generation runs this film backwards, starting here.

**Animation: Two chains: a fixed one adds noise, a learned one removes it**
1. The forward process q runs left to right on the top row. Each arrow shrinks the value a little and adds a little Gaussian noise. It has no learned parameters.
2. Generation runs on the bottom row: draw pure Gaussian noise, then apply a learned reverse step T times. Each step is a small denoising move.
3. Every reverse step calls the same neural network, told the current noise level t. Training teaches it one task: given a noisy value at level t, predict the noise that was added.

> **key:** A diffusion model never learns to make a sample in one go. It learns one small, well-posed task (remove a little noise at a known noise level) and repeats it hundreds of times.

The plan: lessons 2 to 4 build the forward process and its reverse, lesson 5 derives the training loss, lessons 6 and 7 sample and build a working model in NumPy. Lesson 8 covers noise schedules, lessons 9 to 11 the score-based view (Langevin dynamics, score matching, SDEs), lesson 12 fast sampling with DDIM, lesson 13 guidance and lesson 14 real systems.

You need Gaussians, KL divergence and maximum likelihood from *Probability and statistics basics for machine learning*, and gradient training from *Neural networks and backpropagation*. The courses *Flow matching and rectified flow* and *Consistency models and one-step diffusion* build on this one.

**Quiz:** Why does a diffusion model add noise in many small steps instead of one jump straight to pure noise?
A. When each step adds only a little noise, each reverse step is close to a simple Gaussian, so the network only has to predict its mean
B. Small steps use less GPU memory than one big step
C. A jump to pure noise in one step has no closed-form formula
D. Noise must be added one pixel at a time, which takes many steps

*Answer:* A. When each step adds only a little noise, each reverse step is close to a simple Gaussian, so the network only has to predict its mean. Lesson 4 shows it on the toy: one small reverse step is a near-perfect Gaussian, while undoing a big jump needs a two-bump distribution. The forward jump itself does have a closed form (lesson 3); the small steps are needed for the reverse direction.

## Lesson 2: The forward process: shrink a little, add a little noise

Take one pixel value $x_0 = 0.9$. DDPM scales pixel integers 0 to 255 linearly to the range -1 to 1, so 0.9 is a bright pixel. One forward step with noise amount $\beta = 0.1$ does two things: multiply by $\sqrt{1 - 0.1} = 0.9487$, then add $\sqrt{0.1} = 0.3162$ times a fresh draw from a standard Gaussian. With the draw 0.35 the result is $0.9487 \times 0.9 + 0.3162 \times 0.35 = 0.96$.

$$
q(x_t \mid x_{t-1}) = \mathcal{N}\big(x_t;\ \sqrt{1-\beta_t}\,x_{t-1},\ \beta_t I\big) \quad\Longleftrightarrow\quad x_t = \sqrt{1-\beta_t}\,x_{t-1} + \sqrt{\beta_t}\,\epsilon_t,\ \ \epsilon_t \sim \mathcal{N}(0, I)
$$
*DDPM equation 2. The list beta_1 to beta_T is the variance schedule, fixed before training.*

Reading the formula: $\mathcal{N}(x; m, v)$ is a Gaussian density in $x$ with mean $m$ and variance $v$. $I$ is the identity matrix, which means every pixel gets its own independent noise. The chain is a *Markov chain*: $x_t$ depends only on $x_{t-1}$, not on anything earlier. The numbers $\beta_t$ are small and grow with $t$, so later steps add more noise. Nothing here is learned.

**Animation: Six large noising steps on one pixel (toy schedule)**
1. Start: x_0 = 0.9. This toy schedule uses large betas (0.1 to 0.6) so the effect shows in six steps; the noise draws z are fixed in advance.
2. Step 1: 0.9487 x 0.9 + 0.3162 x 0.35 = 0.96. The shrink pulled the value toward 0; the noise happened to push it up.
3. Steps 2 and 3: positive draws push x above 1. Single values wander; only their distribution follows a rule.
4. Steps 4 to 6: a draw of -1.3 at step 4 drops x to 0.11, then it drifts back up to 0.81.
5. The last row is how much of the original 0.9 survives at each step: 0.9 times the product of all the shrink factors. By step 6 only 0.22 of x_6 = 0.81 comes from the data; the rest is accumulated noise.

Why shrink by $\sqrt{1-\beta_t}$ before adding noise? Look at the variance. Scaling a variable by $c$ scales its variance by $c^2$, and the variances of independent parts add. So if $x_{t-1}$ has variance 1, then $x_t$ has variance $(1-\beta_t) \cdot 1 + \beta_t = 1$: the shrink exactly makes room for the new noise. Song et al. call this *variance preserving* (VP). Data with any other variance is pulled toward variance 1 step by step.

The older score-based models of Song and Ermon (NCSN, lesson 9) only add noise without shrinking, so the variance keeps growing; Song et al. call that *variance exploding* (VE).

$$
\operatorname{Var}[x_t] = (1-\beta_t)\,\operatorname{Var}[x_{t-1}] + \beta_t
$$

**Animation: Variance of x_t over DDPM's 1000 steps: shrink-and-add vs add-only**
1. Start at the toy's variance 0.8625. Shrink-and-add (VP) moves to 1 and stays there. Add-only (VE) grows by the sum of all betas, ending above 10.
2. Start at variance 2: VP still settles at 1 because each step keeps only a fraction 1 - beta of the old variance.
3. Start at 0 (every sample identical): VP climbs to 1 as noise accumulates. Simplified: the curves use a smooth approximation of the product of the (1 - beta) factors, off by at most 0.0008.

The real schedule in DDPM: $T = 1000$ steps with $\beta_t$ rising linearly from $\beta_1 = 10^{-4}$ to $\beta_T = 0.02$. The first step barely touches the pixel: 0.9 becomes a Gaussian with mean 0.89995 and standard deviation 0.01. Ho et al. chose these constants to be small relative to data scaled to [-1, 1], so that reverse steps keep the same simple Gaussian form (lesson 4) while the signal at step $T$ is almost gone.

> **warn:** The forward process is not learned. In DDPM the betas are constants, so the forward chain has no trainable parameters (Ho et al., section 3.1). Only the reverse process is a neural network.

**Quiz:** In one forward step, $x_{t-1}$ has variance 0.5 and $\beta_t = 0.2$. What is the variance of $x_t$?
A. 0.70
B. 0.40
C. 0.50
D. 0.60

*Answer:* D. 0.60. Var = (1 - 0.2) x 0.5 + 0.2 = 0.4 + 0.2 = 0.6. The shrink factor sqrt(0.8) scales the variance by 0.8, and the noise adds 0.2. Starting below 1, the variance moves up toward 1.

**Quiz:** Why does the forward step multiply by $\sqrt{1-\beta_t}$ rather than by $1-\beta_t$?
A. Because square roots are cheaper to compute on GPUs
B. Because the noise term already uses a square root, and the two must match in units
C. Because variance scales with the square of the multiplier, so sqrt(1 - beta) leaves exactly 1 - beta of the old variance to add to the new beta
D. Because 1 - beta would make the mean grow instead of shrink

*Answer:* C. Because variance scales with the square of the multiplier, so sqrt(1 - beta) leaves exactly 1 - beta of the old variance to add to the new beta. Scaling by c multiplies variance by c squared. With c = sqrt(1 - beta), the old variance becomes (1 - beta) times itself, and adding noise of variance beta keeps a unit-variance input at exactly 1.

## Lesson 3: Jumping straight to step t with alpha-bar

Training (lesson 5) needs noisy versions $x_t$ at random steps $t$. Running 500 forward steps to get one $x_{500}$ would be wasteful, and it is not needed. Write $\alpha_t = 1 - \beta_t$ and combine two steps by hand, with $\beta_1 = 0.1$ and $\beta_2 = 0.2$:

$x_2 = \sqrt{\alpha_2}\,(\sqrt{\alpha_1}\,x_0 + \sqrt{\beta_1}\,\epsilon_1) + \sqrt{\beta_2}\,\epsilon_2$.

The data part is $\sqrt{\alpha_1\alpha_2}\,x_0 = \sqrt{0.72}\,x_0$. The two noise terms are independent Gaussians, so their sum is one Gaussian with variance $\alpha_2\beta_1 + \beta_2 = 0.8 \times 0.1 + 0.2 = 0.28$, which is exactly $1 - 0.72$. The same argument repeated step by step gives the general rule.

$$
\bar\alpha_t = \prod_{s=1}^{t} \alpha_s, \qquad q(x_t \mid x_0) = \mathcal{N}\big(x_t;\ \sqrt{\bar\alpha_t}\,x_0,\ (1-\bar\alpha_t) I\big), \qquad x_t = \sqrt{\bar\alpha_t}\,x_0 + \sqrt{1-\bar\alpha_t}\,\epsilon
$$
*DDPM equation 4. Alpha-bar is the product of all shrink factors up to step t; epsilon is one standard Gaussian draw.*

Check it against lesson 2's six steps. There $\bar\alpha_6 = 0.9 \times 0.8 \times 0.7 \times 0.6 \times 0.5 \times 0.4 = 0.0605$, so the data part is $0.9\sqrt{0.0605} = 0.22$ and the noise part has standard deviation $\sqrt{1 - 0.0605} = 0.97$. The chain's $x_6 = 0.81$ is $0.22$ plus a noise part of $0.59$: one draw from that Gaussian. Writing $x_t$ as a fixed function of $x_0$ and one draw $\epsilon$ is the *reparameterization* used everywhere below.

```
import numpy as np
abar = np.cumprod(1 - np.linspace(1e-4, 0.02, 1000))
def q_sample(x0, t, eps):                     # t in 1..1000
    a = abar[t - 1]
    return np.sqrt(a) * x0 + np.sqrt(1 - a) * eps
print(abar[[0, 249, 499, 999]])
print(q_sample(1.0, 500, 0.5).round(4))
```
*Output: [9.99900000e-01 5.24085374e-01 7.85872429e-02 4.03582977e-05] then 0.7603. These are alpha-bar at steps 1, 250, 500 and 1000 of DDPM's linear schedule, and one noisy sample.*

**Animation: DDPM's linear schedule at selected steps**
1. Signal coefficient sqrt(alpha-bar) and noise coefficient sqrt(1 - alpha-bar). Their squares always add to 1 (variance preserving).
2. Step 1: the signal is 0.9999 and the noise 0.0100. Step 100: still mostly signal (0.947 against 0.321).
3. Signal-to-noise ratio (SNR) crosses 1 between steps 259 and 260: after that each pixel is more noise than signal.
4. Step 1000: the signal coefficient is 0.0064, small but not zero. Lesson 8 shows why the leftover matters.

The *signal-to-noise ratio* is $\mathrm{SNR}(t) = \bar\alpha_t / (1 - \bar\alpha_t)$, the ratio of the data's share of the variance to the noise's share for unit-variance data ([Kingma et al., 2021](https://arxiv.org/abs/2107.00630) describe diffusion schedules by it). It falls monotonically from about $10^4$ at step 1 to $4.0 \times 10^{-5}$ at step 1000. A noise schedule is really a choice of how SNR falls over the steps.

**Animation: Signal and noise coefficients across DDPM's 1000 steps**
1. Signal falls slowly at first (betas start tiny), then quickly in the middle. The curves cross near step 260 where SNR = 1.
2. From about step 700 on, the signal coefficient is below 0.084: the last 300 steps all look like nearly pure noise. Simplified: smooth approximation of the product, off by at most 0.001.

**Predict:** At step 500 the signal coefficient is 0.2803 and the noise variance 0.9214. You see $x_{500} = 0.5$ and know only that $x_0$ was either +1 or -1 (equally likely beforehand). How strongly does 0.5 favour +1?

*Answer:* Only weakly. Under $x_0 = +1$ the mean is 0.2803; under $x_0 = -1$ it is -0.2803; both have variance 0.9214. The log of the likelihood ratio is $((0.5 + 0.2803)^2 - (0.5 - 0.2803)^2)/(2 \times 0.9214) = 0.304$, a ratio of 1.36. So the posterior is about 58 percent for +1. Mid-chain samples carry a little information about the data; most of the value is noise. A denoiser at this step can only output a soft average guess, which is exactly what lesson 5's network learns to do.

> **key:** Training never simulates the chain. Pick a step t, draw one Gaussian epsilon, and compute $x_t = \sqrt{\bar\alpha_t}x_0 + \sqrt{1-\bar\alpha_t}\epsilon$ in one line.

**Quiz:** Suppose $\bar\alpha_t = 0.36$, $x_0 = 0.5$ and the noise draw is $\epsilon = -1$. What is $x_t$?
A. 0.18 - 0.64 = -0.46
B. 0.3 - 0.8 = -0.5
C. 0.5 - 0.36 = 0.14
D. 0.6 - 0.8 = -0.2

*Answer:* B. 0.3 - 0.8 = -0.5. sqrt(0.36) = 0.6 multiplies x_0: 0.6 x 0.5 = 0.3. sqrt(1 - 0.36) = 0.8 multiplies epsilon: 0.8 x (-1) = -0.8. Total -0.5. The first option forgets the square roots.

**Quiz:** Two schedules both have $T = 1000$. Schedule A reaches SNR = 1 at step 260, schedule B at step 500. What does that tell you?
A. B destroys information more slowly, so more of its steps work on partly visible data
B. A will always give better samples because it reaches pure noise sooner
C. They are the same, since only the final SNR matters
D. B needs more training data than A

*Answer:* A. B destroys information more slowly, so more of its steps work on partly visible data. The step where SNR = 1 is where noise starts to dominate. B keeps the signal above the noise for half the steps, A for about a quarter. Lesson 8 shows this is exactly the argument for the cosine schedule.

## Lesson 4: Running it backwards: the reverse step and its posterior

To generate we need the opposite direction: given $x_t$, sample $x_{t-1}$. Bayes' rule gives $q(x_{t-1} \mid x_t) = q(x_t \mid x_{t-1})\,q(x_{t-1}) / q(x_t)$. The first factor is the known forward step, but $q(x_{t-1})$ is the distribution of *all* data noised to step $t-1$. Knowing it is the whole problem, so this exact reverse step is out of reach.

It becomes easy if you also know the clean $x_0$. Then $q(x_{t-1} \mid x_t, x_0) \propto q(x_t \mid x_{t-1})\,q(x_{t-1} \mid x_0)$ is a product of two Gaussians in $x_{t-1}$ (the forward step, and lesson 3's closed form). A product of Gaussian densities is again Gaussian: the precisions (inverse variances) add, and the mean is the precision-weighted average. Working that out gives DDPM's posterior.

$$
q(x_{t-1} \mid x_t, x_0) = \mathcal{N}\big(\tilde\mu_t, \tilde\beta_t I\big), \quad \tilde\mu_t = \frac{\sqrt{\bar\alpha_{t-1}}\,\beta_t}{1-\bar\alpha_t}\,x_0 + \frac{\sqrt{\alpha_t}\,(1-\bar\alpha_{t-1})}{1-\bar\alpha_t}\,x_t, \quad \tilde\beta_t = \frac{1-\bar\alpha_{t-1}}{1-\bar\alpha_t}\,\beta_t
$$
*DDPM equations 6 and 7: the posterior mean mixes the clean value and the current noisy value; its variance is a bit smaller than beta_t.*

Numbers at $t = 500$ with $x_0 = 1$ and noise draw $\epsilon = 0.5$: lesson 3 gives $x_{500} = 0.2803 + 0.9599 \times 0.5 = 0.7603$. The weights are 0.00307 on $x_0$ and 0.99411 on $x_t$, so $\tilde\mu = 0.00307 + 0.99411 \times 0.7603 = 0.7589$, and $\tilde\beta = 0.01003$ (standard deviation 0.100), just below $\beta_{500} = 0.01004$. One reverse step moves the value only slightly, because one forward step only added a little.

The learned reverse step mimics this with a Gaussian whose mean comes from a network: $p_\theta(x_{t-1} \mid x_t) = \mathcal{N}(\mu_\theta(x_t, t), \sigma_t^2 I)$, where $\theta$ stands for the network's weights. Is a Gaussian good enough when the true $q(x_{t-1} \mid x_t)$ involves the whole data distribution? When the steps are small, yes: forward and reverse steps then have the same functional form (DDPM section 2, citing Sohl-Dickstein et al.). The toy shows it with exact numbers.

**Animation: Exact reverse distributions in the toy, all starting from x_600 = 0.2**
1. One step back, x_599 given x_600 = 0.2: a single narrow Gaussian (std 0.110). The best Gaussian fit differs from it by a KL of about 1e-12: a Gaussian reverse step is essentially exact.
2. 100 steps back, x_500 given x_600: wider (std 0.82) and still almost Gaussian (KL to the best Gaussian fit below 1e-5).
3. All the way back, x_0 given x_600 = 0.2: two separate bumps with 29 and 71 percent of the mass. No single Gaussian fits (KL 1.21 nats). A one-shot reverse step would need this whole shape.

> **key:** Small steps make every reverse step nearly Gaussian, so its mean is all the network has to predict. That is why this sampler uses hundreds of steps, and why skipping steps naively (lesson 12) needs care.

**Predict:** The exact posterior mean $\tilde\mu_t$ needs $x_0$, which the network does not have at sampling time. What is the best thing it can output instead?

*Answer:* Its best guess of $x_0$ given $x_t$, plugged into the same formula. $\tilde\mu_t$ is linear in $x_0$, so the mean that minimizes squared error is $\tilde\mu_t$ evaluated at the conditional average $E[x_0 \mid x_t]$. Lesson 5 turns this into a loss, and shows it is equivalent to guessing the noise $\epsilon$ that was added.

**Quiz:** The formula gives $\tilde\beta_1 = 0$ because $\bar\alpha_0 = 1$. What does a zero posterior variance at $t = 1$ mean?
A. The model cannot be trained at step 1
B. Given $x_1$ and $x_0$, the earlier step is $x_0$ itself, so nothing is uncertain
C. Step 1 adds no noise in the forward process
D. The variance formula is wrong at the boundary

*Answer:* B. Given $x_1$ and $x_0$, the earlier step is $x_0$ itself, so nothing is uncertain. Going back from step 1 lands on step 0, which is x_0, and x_0 is given in this posterior. Step 1 does add noise (beta_1 = 1e-4), so the third option is wrong. This is why DDPM's sampler adds no fresh noise on its final step (lesson 6).

**Quiz:** In the toy, why is $x_0$ given $x_{600} = 0.2$ two-humped while $x_{599}$ given $x_{600}$ is a single narrow Gaussian?
A. Because step 600 has a larger beta than step 599
B. Because one step adds so little noise that $x_{599}$ must lie very close to 0.2, while 600 steps of noise could have come from either data bump
C. Because the network is not trained well enough at step 600
D. Because Gaussians cannot have two humps in one dimension

*Answer:* B. Because one step adds so little noise that $x_{599}$ must lie very close to 0.2, while 600 steps of noise could have come from either data bump. No network is involved: both curves are exact. One forward step only adds variance about 0.012, which pins x_599 near 0.2. Hundreds of steps blur both bumps into the same region, so 0.2 is consistent with both origins, weighted 29 and 71 percent.

## Lesson 5: The training loss: from the ELBO to predicting the noise

The goal is maximum likelihood, as in the probability course: make $\log p_\theta(x_0)$ large for training data. But a diffusion model only defines $p_\theta(x_0)$ as an integral over every possible path $x_1, \dots, x_T$, which cannot be computed. The standard way out, used by VAEs too, is a *variational bound* (also called the ELBO, evidence lower bound): average over paths drawn from the forward process $q$ and apply Jensen's inequality (for a concave function such as log, the log of an average is at least the average of the logs). The result is an upper bound on $-\log p_\theta(x_0)$ that splits into one term per step (DDPM equation 5).

$$
\mathbb{E}[-\log p_\theta(x_0)] \le \mathbb{E}_q\Big[\underbrace{D_{KL}(q(x_T|x_0)\,\|\,p(x_T))}_{L_T} + \sum_{t>1} \underbrace{D_{KL}(q(x_{t-1}|x_t,x_0)\,\|\,p_\theta(x_{t-1}|x_t))}_{L_{t-1}} \underbrace{-\log p_\theta(x_0|x_1)}_{L_0}\Big]
$$

Each term has a plain meaning. $L_T$ asks whether fully noised data matches the standard Gaussian you sample from; it has no trainable parts (DDPM measured about $10^{-5}$ bits per dimension, the unit for likelihoods here: negative log-likelihood in bits divided by the number of pixel values). $L_0$ scores the final step back to pixels. The middle terms compare the learned reverse step with lesson 4's exact posterior, and both are Gaussians.

For two Gaussians with fixed variances, the KL divergence is the squared distance between their means divided by $2\sigma^2$, where $\sigma^2$ is the second one's variance, plus a term that depends only on the variances. So with both variances fixed (the learned one to $\sigma_t^2$), each middle term is a mean-matching loss plus a constant that does not depend on the network.

$$
L_{t-1} = \mathbb{E}_q\Big[\frac{1}{2\sigma_t^2}\,\big\|\tilde\mu_t(x_t, x_0) - \mu_\theta(x_t, t)\big\|^2\Big] + C
$$

Now use the reparameterization of lesson 3: $x_0 = (x_t - \sqrt{1-\bar\alpha_t}\,\epsilon)/\sqrt{\bar\alpha_t}$. Substituting it into $\tilde\mu_t$ collapses the posterior mean to $\frac{1}{\sqrt{\alpha_t}}\big(x_t - \frac{\beta_t}{\sqrt{1-\bar\alpha_t}}\epsilon\big)$. The network sees $x_t$; the only unknown is $\epsilon$. So DDPM gives $\mu_\theta$ the same form with a network $\epsilon_\theta(x_t, t)$ that predicts the noise, and the mean error becomes a scaled noise error.

$$
\mu_\theta(x_t,t) = \frac{1}{\sqrt{\alpha_t}}\Big(x_t - \frac{\beta_t}{\sqrt{1-\bar\alpha_t}}\,\epsilon_\theta(x_t,t)\Big), \qquad L_{t-1} - C = \frac{\beta_t^2}{2\sigma_t^2\,\alpha_t\,(1-\bar\alpha_t)}\,\mathbb{E}\big\|\epsilon - \epsilon_\theta(\sqrt{\bar\alpha_t}x_0 + \sqrt{1-\bar\alpha_t}\epsilon,\ t)\big\|^2
$$
*DDPM equations 11 and 12.*

Check with lesson 4's numbers: $t = 500$, $x_t = 0.7603$, true noise 0.5. The formula gives $(0.7603 - \frac{0.01004}{0.9599} \times 0.5)/\sqrt{0.98996} = 0.7589$, the same posterior mean computed there from $x_0$ directly. A network that predicts the noise exactly would produce the exact posterior mean.

Ho et al. then simplify: drop the weight in front and sample $t$ uniformly. The result, $L_{\text{simple}}$, is plain mean squared error between the true and predicted noise (DDPM equation 14). How much does dropping the weight change? With $\sigma_t^2 = \beta_t$ the weight is $\beta_t / (2\alpha_t(1-\bar\alpha_t))$. The bars below compute it for the linear schedule.

$$
L_{\text{simple}}(\theta) = \mathbb{E}_{t \sim \mathcal{U}\{1..T\},\ x_0,\ \epsilon \sim \mathcal{N}(0,I)}\Big[\big\|\epsilon - \epsilon_\theta(\sqrt{\bar\alpha_t}\,x_0 + \sqrt{1-\bar\alpha_t}\,\epsilon,\ t)\big\|^2\Big]
$$

**Animation: Per-step weight on the noise error: true bound vs L_simple**
1. True bound (sigma squared = beta): step 1 gets weight 0.50, step 10 gets 0.074, and steps 100 to 1000 get about 0.005 to 0.01. The bound cares most about the nearly clean steps.
2. L_simple gives every step weight 1. Relative to the bound, step 1 now counts about 49 times less compared with step 1000, so training effort shifts to the noisier, harder steps.

Does it matter? DDPM's ablation on CIFAR-10 (Table 2): predicting the posterior mean directly with the true bound and fixed variances gave FID 13.22; predicting the mean with unweighted squared error was unstable; predicting $\epsilon$ with the true bound gave 13.51; predicting $\epsilon$ with $L_{\text{simple}}$ gave 3.17. FID also depends on the number of samples (papers use 50,000) and on the implementation, so compare only numbers computed the same way. Learning the variances in that setup was unstable or worse. Ho et al. explain the gain as down-weighting the easy small-$t$ steps so the network focuses on harder denoising at larger $t$.

**Animation: DDPM ablation on CIFAR-10: FID by target and loss (lower is better)**
1. With the true variational bound, predicting the mean or predicting the noise ends up about the same (13.22 vs 13.51).
2. The big gain comes from predicting noise and dropping the weights: FID 3.17. The same simplification applied to mean prediction was unstable to train.

```
# one training step (DDPM Algorithm 1), batch of B examples
x0 = sample_batch(B)                       # data scaled to [-1, 1]
t = rng.integers(1, T + 1, B)              # t ~ Uniform{1..T}
eps = rng.standard_normal(x0.shape)
a = abar[t - 1].reshape(-1, *[1] * (x0.ndim - 1))
xt = np.sqrt(a) * x0 + np.sqrt(1 - a) * eps
loss = np.mean((eps_model(xt, t) - eps) ** 2)  # L_simple
# backprop the loss and take an optimizer step
```
*Sketch of the step; lesson 7 runs a complete version. Each example gets its own random t, so one batch trains many noise levels at once.*

> **warn:** $L_{\text{simple}}$ is not a likelihood. It is a reweighted bound tuned for sample quality; Ho et al. report that training on the true bound gives better log-likelihoods while $L_{\text{simple}}$ gives better samples. Do not read its value as bits per dimension.

**Quiz:** What does the DDPM network output during training with $L_{\text{simple}}$?
A. The clean image $x_0$
B. The previous step $x_{t-1}$
C. The variance $\sigma_t^2$
D. The noise $\epsilon$ that was mixed into $x_t$

*Answer:* D. The noise $\epsilon$ that was mixed into $x_t$. The network epsilon_theta(x_t, t) predicts the Gaussian noise used to make x_t. The reverse mean, the clean-image guess and (lesson 10) the score are all computed from that prediction with fixed formulas.

**Quiz:** Compared with the true variational bound, which steps does $L_{\text{simple}}$ give relatively less weight?
A. The noisiest steps near t = T
B. The nearly clean steps at small t
C. All steps equally, so nothing changes
D. Only step t = 1, which it removes

*Answer:* B. The nearly clean steps at small t. The bound's weight is about 0.5 at t = 1 and about 0.01 at t = 1000. Setting all weights to 1 lowers the small-t steps relative to the rest. Step 1 is still trained; it corresponds to the decoder term L_0 in DDPM's derivation.

## Lesson 6: Sampling: running the learned reverse chain

Sampling is lesson 5's mean formula plus fresh noise, applied $T$ times (DDPM Algorithm 2). Start from $x_T \sim \mathcal{N}(0, I)$. At each step ask the network for $\epsilon_\theta(x_t, t)$, move to the predicted mean $\mu_\theta$, then add Gaussian noise with variance $\sigma_t^2$. On the last step ($t = 1$) add no noise and return the result.

$$
x_{t-1} = \frac{1}{\sqrt{\alpha_t}}\Big(x_t - \frac{\beta_t}{\sqrt{1-\bar\alpha_t}}\,\epsilon_\theta(x_t,t)\Big) + \sigma_t z, \qquad z \sim \mathcal{N}(0, I)\ \text{if } t > 1, \text{ else } z = 0
$$

Two choices of $\sigma_t^2$ appear in DDPM: $\beta_t$ and lesson 4's $\tilde\beta_t$. Ho et al. found similar results with both. They are nearly equal except at the very first steps: $\beta_2 = 0.00012$ against $\tilde\beta_2 = 0.000055$, while at $t = 100$ it is 0.002072 against 0.002035. To trace real numbers below we use the toy's *perfect* noise predictor: since the toy data is a known two-bump mixture, $E[\epsilon \mid x_t]$ has a closed form, which is what an ideal network would output.

**Animation: DDPM sampling, traced for one sample of the toy**
1. t = 1000: x_T = 1.039 is pure noise. The predictor says almost all of it is noise (eps = 1.037), and the implied clean guess x0_hat is 0.406, close to the data mean 0.4.
2. The update moves x to the mean 1.029, then adds sqrt(0.02) x z with z = -0.366: x_999 = 0.977.
3. t = 600: x = 0.705 and x0_hat = 0.495. The guess is still near the middle: at this noise level the sample has not chosen a bump.
4. t = 400: a run of negative noise draws has carried x to -1.844, and x0_hat drops to -0.545. The sample is drifting toward the -1 bump.
5. t = 300: x0_hat = -0.980. The choice is made; the remaining steps refine the exact value.
6. t = 100: x = -1.493 still carries noise, but x0_hat = -1.094 barely moves any more.
7. t = 1: the last step uses z = 0, so the output is the mean: -0.934, a normal draw from the -1 bump.

The variable `x0_hat` is DDPM's equation 15: the network's current guess of the final sample, computed by solving lesson 3's formula for $x_0$. Watching it shows how generation proceeds. At pure noise every chain guesses the data mean, the best answer when $x_T$ says nothing. Then each chain commits to a bump, then refines. Ho et al. saw the same on images: large-scale features appear first and fine details last.

**Animation: The clean-image guess x0_hat for four chains as t falls**
1. At t = 1000 and 800 every chain guesses about 0.4, the data mean: the noisy input carries almost no information.
2. Between t = 600 and 300 the chains split: a and b head to +1, c and d to -1. Chain d is still undecided at t = 400 (0.18).
3. From t = 200 down the guesses move only by details. Final samples: 0.89, 0.70, -0.93, -1.16, two from each bump in this run.

Run with 20,000 chains, this sampler and the perfect predictor reproduce the data: 69.8 percent of samples land above 0 (the truth is 70) and the +1 bump has standard deviation 0.150 with $\sigma_t^2 = \beta_t$, or 0.145 with $\tilde\beta_t$.

The cost is the catch: 1000 network calls, one after another, because each step needs the previous result. Ho et al. report 17 seconds for a batch of 256 CIFAR-10 images and 300 seconds for 128 images at 256x256, on a TPU v3-8. Lesson 12 cuts the step count.

**Predict:** Suppose you delete the noise term $\sigma_t z$ but keep the same mean update. What happens to the 20,000 samples?

*Answer:* They collapse. In the toy every chain ended at the same value, 0.987, all in the +1 bump (standard deviation 0.0004). The mean update alone pulls toward high-density regions; the injected noise is what spreads samples out to match the data. Making a sampler deterministic needs a *different* update rule, which is exactly what DDIM (lesson 12) derives.

**Quiz:** A batch of 64 images is sampled with DDPM's Algorithm 2 and $T = 1000$. How many sequential network evaluations does it take?
A. 64
B. 1000
C. 64,000
D. 1

*Answer:* B. 1000. All 64 images go through the network together in one batched call per step, so the count is the number of steps: 1000. The steps cannot run in parallel because each needs the previous x.

**Quiz:** Why does every chain's x0_hat start near 0.4 at t = 1000?
A. Because the network has not been trained on large t
B. Because the starting noise always has mean 0.4
C. Because the sampler clips values to [-0.5, 0.5] early on
D. Because x_1000 contains almost no signal, so the best squared-error guess of x_0 is the data mean, 0.3 x (-1) + 0.7 x (+1) = 0.4

*Answer:* D. Because x_1000 contains almost no signal, so the best squared-error guess of x_0 is the data mean, 0.3 x (-1) + 0.7 x (+1) = 0.4. With a signal coefficient of 0.0064, x_T says almost nothing about x_0, and the minimizer of squared error with no information is the mean of the data. As the signal grows the guess sharpens.

## Lesson 7: Build it: a tiny DDPM in NumPy

Everything from lessons 2 to 6 fits in about 70 lines of NumPy. The data is the toy from lesson 1. The noise predictor is a small MLP: input is $x_t$ plus a 16-number sinusoidal embedding of $t$ (the same idea as DDPM's Transformer-style time embedding), then two hidden layers of 128 ReLU units, then one output. Backpropagation is written by hand, as in the autograd lesson of the backprop course. All numbers below are real output from these files, run on 2 CPU threads.

```
import numpy as np
rng = np.random.default_rng(0)
T = 1000
beta = np.linspace(1e-4, 0.02, T)              # DDPM's linear schedule
alpha = 1 - beta
abar = np.cumprod(alpha)                      # abar[t-1] for t = 1..T

def data(n):                                  # 30% near -1, 70% near +1
    k = rng.random(n) < 0.3
    return np.where(k, -1.0, 1.0) + 0.15 * rng.standard_normal(n)

def embed(t):                                 # sinusoidal time embedding
    f = np.exp(-np.log(1000) * np.arange(8) / 8)
    a = t[:, None] * f
    return np.concatenate([np.sin(a), np.cos(a)], 1)

H = 128
P = {"W1": rng.normal(0, 17**-0.5, (17, H)), "b1": np.zeros(H),
     "W2": rng.normal(0, H**-0.5, (H, H)), "b2": np.zeros(H),
     "W3": rng.normal(0, H**-0.5, (H, 1)), "b3": np.zeros(1)}

def forward(x, t):                            # eps_theta(x_t, t)
    h0 = np.concatenate([x[:, None], embed(t)], 1)
    z1 = h0 @ P["W1"] + P["b1"]; h1 = np.maximum(z1, 0)
    z2 = h1 @ P["W2"] + P["b2"]; h2 = np.maximum(z2, 0)
    return (h2 @ P["W3"] + P["b3"])[:, 0], (h0, z1, h1, z2, h2)
```
*lab.py: schedule, data, time embedding and the network's forward pass.*

```
from lab import *
M = {k: np.zeros_like(v) for k, v in P.items()}; V = {k: np.zeros_like(v) for k, v in P.items()}
B, steps, run = 512, 30000, 0.0
for step in range(1, steps + 1):
    x0 = data(B)
    t = rng.integers(1, T + 1, B)             # t ~ Uniform{1..T}
    eps = rng.standard_normal(B)
    a = abar[t - 1]
    xt = np.sqrt(a) * x0 + np.sqrt(1 - a) * eps
    pred, (h0, z1, h1, z2, h2) = forward(xt, t)
    loss = np.mean((pred - eps) ** 2)         # L_simple
    run = 0.99 * run + 0.01 * loss            # smoothed loss
    g = (2 / B * (pred - eps))[:, None]       # backprop by hand
    G = {"W3": h2.T @ g, "b3": g.sum(0)}
    g = (g @ P["W3"].T) * (z2 > 0)
    G["W2"], G["b2"] = h1.T @ g, g.sum(0)
    g = (g @ P["W2"].T) * (z1 > 0)
    G["W1"], G["b1"] = h0.T @ g, g.sum(0)
    for k in P:                               # Adam
        M[k] = 0.9 * M[k] + 0.1 * G[k]
        V[k] = 0.999 * V[k] + 0.001 * G[k] ** 2
        mh, vh = M[k] / (1 - 0.9**step), V[k] / (1 - 0.999**step)
        lr = 1e-3 * (1 - step / steps)       # linear decay to 0
        P[k] -= lr * mh / (np.sqrt(vh) + 1e-8)
    if step in (1, 1000, 5000, 10000, 20000, 30000):
        print(step, round(run / (1 - 0.99**step), 4))
np.savez("weights.npz", **P)
```
*lab_train.py: L_simple with a fresh random t per example, manual backprop, Adam with a linearly decaying learning rate. About 3 minutes.*

Output: the smoothed loss is 0.980 at step 1, 0.181 at step 1,000, 0.169 at 5,000, 0.170 at 10,000, 0.174 at 20,000 and 0.171 at the end. It stops falling well above zero, and that is expected. Many different $(x_0, \epsilon)$ pairs produce the same $x_t$, so even a perfect network can only output the average $E[\epsilon \mid x_t]$ and still misses the rest.

For this toy that floor can be computed exactly from the closed-form predictor: 0.168 averaged over 2 million samples. By step range it is 0.51 for $t < 100$, 0.38 for 100 to 300, 0.14 for 300 to 600 and 0.004 above 600. The noise is hardest to predict at small steps, even though those steps are the easy ones for denoising the sample itself (lesson 5): when the added noise is much smaller than a bump's own width of 0.15, $x_t$ reveals almost nothing about which noise was drawn.

**Animation: Training loss of the NumPy DDPM against the exact floor**
1. The loss drops from 0.98 to about 0.18 in the first 1,000 steps and then hovers just above the floor.
2. The last bar is the best any network could do on this toy (0.168). The trained net ends 0.003 above it.

```
from lab import *
P.update(np.load("weights.npz"))

def ddpm_sample(n):                           # Algorithm 2, sigma_t^2 = beta_t
    x = rng.standard_normal(n)
    for t in range(T, 0, -1):
        eps, _ = forward(x, np.full(n, t))
        z = rng.standard_normal(n) if t > 1 else 0
        x = (x - beta[t-1] / np.sqrt(1 - abar[t-1]) * eps) / np.sqrt(alpha[t-1])
        x = x + np.sqrt(beta[t-1]) * z
    return x

def report(x, ref):
    pos = x[x > 0]
    w1 = np.mean(np.abs(np.sort(x) - np.sort(ref)))
    print(f"frac>0 {np.mean(x > 0):.3f}  mean+ {pos.mean():.3f}  "
          f"std+ {pos.std():.3f}  W1 {w1:.4f}")

if __name__ == "__main__":
    n = 10000
    ref = data(n)
    report(ref, data(n))                      # two real batches: noise floor
    x = ddpm_sample(n)
    report(x, ref)
    np.save("ddpm_samples.npy", x)
```
*lab_sample.py: Algorithm 2 with sigma_t squared = beta_t, plus a report against fresh real data.*

Output, first for two independent batches of real data (to show the noise level of the metrics), then for 10,000 generated samples:

```
frac>0 0.705  mean+ 0.999  std+ 0.153  W1 0.0117
frac>0 0.694  mean+ 0.998  std+ 0.155  W1 0.0214
```

*W1* is the Wasserstein-1 distance; in one dimension it is the average gap between the sorted samples, so it says how far each generated point must move, on average, to match the reference. The model gets the 30/70 split (69.4 percent above 0), the bump centre (0.998) and the bump width (0.155 against 0.15). It never saw the weights explicitly; they come from the data through the loss.

**Animation: Real data vs 10,000 NumPy DDPM samples (percent per bin)**
1. The true distribution: 15 percent in each bin around -1 and 35 percent in each bin around +1.
2. Generated: 15.3, 15.3, then 0.1 percent stray samples between the bumps, then 35.1 and 34.2. The gap between the bumps is almost empty, which a single Gaussian could never do.

> **tip:** When a diffusion loss plateaus, compare it with a floor before tuning. On real data you cannot compute the floor, but you can watch samples or a sample metric instead of the raw loss, as Ho et al. did by tracking FID during training.

**Quiz:** Your training loss settles at 0.171 and will not go lower. On this toy the exact optimum is 0.168. What is the right reading?
A. The network is badly underfitting and needs to be 10 times larger
B. The learning rate is too high
C. The model is within 0.003 of the best possible loss; the rest is irreducible because x_t does not determine the noise
D. The loss should reach 0 once training runs long enough

*Answer:* C. The model is within 0.003 of the best possible loss; the rest is irreducible because x_t does not determine the noise. The best possible predictor outputs E[eps | x_t], and the variance left over averages to 0.168 here. A loss of 0.171 means the network is close to optimal. Only a model that could see x_0 could get lower.

**Quiz:** Which part of `lab_train.py` makes one network handle all 1000 noise levels?
A. The Adam optimizer
B. Drawing a fresh random t for every example and feeding its embedding to the network
C. The learning-rate decay
D. Initialising the weights with small random values

*Answer:* B. Drawing a fresh random t for every example and feeding its embedding to the network. The network gets t as an input (through the sinusoidal embedding) and every batch mixes all noise levels, so the same weights learn the whole family eps(x_t, t). DDPM shares parameters across time in the same way.

## Lesson 8: Noise schedules: linear, cosine and the terminal SNR bug

The schedule $\beta_1, \dots, \beta_T$ decides how fast signal turns into noise. Lesson 3 showed that the linear schedule leaves very little signal late in the chain. Count it: 327 of its 1000 steps have $\bar\alpha_t < 0.01$, meaning the signal coefficient is below 0.1. Those steps all see nearly pure noise, so they teach the network little.

**Animation: Alpha-bar over the steps: linear vs cosine schedule**
1. Linear (DDPM): alpha-bar falls to 0.52 by step 250 and 0.08 by step 500. The last quarter is almost pure noise.
2. Cosine (Improved DDPM): alpha-bar stays near 1 at the start, falls almost linearly through the middle (0.49 at step 500), and flattens again at the end. Only 65 steps have alpha-bar below 0.01.

[Nichol and Dhariwal, 2021](https://arxiv.org/abs/2102.09672) found the linear schedule worked well for high-resolution images but was sub-optimal at 64x64 and 32x32: the end of the forward process is too noisy to contribute much. As evidence, a model trained with the linear schedule barely got worse in FID when up to 20 percent of the reverse process was skipped. They defined the schedule through $\bar\alpha_t$ directly.

$$
\bar\alpha_t = \frac{f(t)}{f(0)}, \qquad f(t) = \cos^2\!\Big(\frac{t/T + s}{1 + s}\cdot\frac{\pi}{2}\Big), \qquad \beta_t = \min\Big(1 - \frac{\bar\alpha_t}{\bar\alpha_{t-1}},\ 0.999\Big)
$$
*Improved DDPM equation 17 with s = 0.008. The clip at 0.999 avoids a singularity at t = T.*

The small offset $s = 0.008$ keeps the first betas from being too tiny (they chose it relative to the pixel bin size 1/127.5), and the clip at 0.999 prevents $\beta_T = 1$. Nichol and Dhariwal say the cosine shape itself was an arbitrary choice and other functions of similar shape should work. A useful view is the log of the SNR: the cosine schedule spends its steps more evenly across noise levels.

**Animation: log10 SNR over the steps**
1. Linear: log10 SNR runs from 4 at step 1 down to -4.4 at step 1000, dropping fastest early on.
2. Cosine: nearly a straight line through the middle, then a plunge in the last few steps; with the 0.999 clip the final step sits at -8.6. Simplified: the linear curve uses a smooth approximation of alpha-bar.

Now the bug. Training at $t = T$ uses $x_T = \sqrt{\bar\alpha_T}x_0 + \sqrt{1-\bar\alpha_T}\epsilon$, but sampling starts from pure noise. If $\bar\alpha_T > 0$ the two differ. [Lin et al.](https://arxiv.org/abs/2305.08891) checked common schedules with $T = 1000$; a script reproduces their numbers: linear has $\sqrt{\bar\alpha_T} = 0.006353$, cosine $4.93 \times 10^{-5}$, and Stable Diffusion's schedule ($\sqrt{\beta}$ spaced linearly from $\sqrt{0.00085}$ to $\sqrt{0.012}$) gives $x_T = 0.068265\,x_0 + 0.997667\,\epsilon$, an SNR of 0.0047.

**Animation: Signal left at the last step, sqrt(alpha-bar_T), for three schedules**
1. Linear leaves 0.6 percent of x_0 and cosine almost none (its clip at 0.999 stops it from reaching exactly zero).
2. Stable Diffusion's schedule leaves 6.8 percent: enough to carry the image's average brightness into training at t = T.

Lin et al. explain the symptom. The leaked signal holds the lowest frequencies, such as each channel's mean. The model learns to keep whatever mean it sees at $t = T$; at inference the pure noise always has mean zero, so images come out with medium brightness and the model struggles with very bright or dark prompts. Their fixes: rescale the schedule so the terminal SNR is exactly zero, train with v prediction, where the network predicts $v = \sqrt{\bar\alpha_t}\epsilon - \sqrt{1-\bar\alpha_t}x_0$ instead of $\epsilon$ (at zero SNR predicting $\epsilon$ from $x_T = \epsilon$ is trivial, while $v_T = -x_0$ still asks for the data), always start sampling from the last timestep, and rescale classifier-free guidance (lesson 13).

> **warn:** A noise schedule is part of the model. Train and sample with the same schedule and timesteps, and check that the final step really is pure noise. A small leftover signal becomes a mismatch between training and sampling.

**Quiz:** With Stable Diffusion's schedule, what fraction of $x_0$ remains in $x_T$, and which prompts suffer most?
A. About 0.6 percent; prompts with fine textures
B. About 6.8 percent; prompts asking for very bright or very dark images
C. Zero; no prompts suffer
D. About 50 percent; all prompts equally

*Answer:* B. About 6.8 percent; prompts asking for very bright or very dark images. sqrt(alpha-bar_T) = 0.068265. The leftover carries mean brightness, so a model trained this way, but sampled from zero-mean noise, drifts to medium brightness.

**Quiz:** Why did Nichol and Dhariwal test skipping a prefix of the reverse process?
A. To show that the noisiest 20 percent of the linear schedule adds little: skipping it barely changed FID, so those steps were wasted
B. To make sampling deterministic
C. To measure how long training takes
D. To show that cosine schedules cannot skip any steps

*Answer:* A. To show that the noisiest 20 percent of the linear schedule adds little: skipping it barely changed FID, so those steps were wasted. If dropping up to 20 percent of the reverse steps (the noisiest ones) hardly changes FID, those steps carried almost no useful signal. The cosine schedule spreads the noise levels so fewer steps are wasted that way.

## Lesson 9: Scores and Langevin dynamics: sampling with only a gradient

A second road leads to the same models, and it explains why diffusion works so well. The *score* of a density $p$ is the gradient of its log, $\nabla_x \log p(x)$: an arrow at every point that points toward where the data is denser. Tiny example: for a standard Gaussian, $\log p(x) = -x^2/2$ plus a constant, so the score is $-x$. At $x = 3$ the score is -3, a strong push back toward 0; at $x = 0$ it is 0.

The score has one big practical advantage. Many flexible models are only known up to a normalizing constant, $p(x) = \phi(x)/Z$, where $Z$ is an integral nobody can compute. But $\log p = \log\phi - \log Z$, and $\log Z$ does not depend on $x$, so it disappears from the gradient: the score needs only $\phi$. That observation is the starting point of [Hyvarinen's score matching (2005)](https://jmlr.org/papers/v6/hyvarinen05a.html).

Given only the score you can still draw samples, with *Langevin dynamics*: take a small step up the score and add a little Gaussian noise, over and over. With step size $\epsilon \to 0$ and infinitely many steps the samples follow $p$ exactly; with a small finite $\epsilon$ the error is usually ignored in practice ([Song and Ermon, 2019](https://arxiv.org/abs/1907.05600), equation 4).

$$
\tilde x_k = \tilde x_{k-1} + \frac{\epsilon}{2}\,\nabla_x \log p(\tilde x_{k-1}) + \sqrt{\epsilon}\, z_k, \qquad z_k \sim \mathcal{N}(0, I)
$$

**Animation: Langevin dynamics on a standard Gaussian, from x = 3**
1. Start at x = 3, three standard deviations out. The score -3 pulls toward 0 with a step of 0.05 x 3 = 0.15.
2. Step 1: z = -0.65, so x = 3 - 0.15 + 0.3162 x (-0.65) = 2.644. Drift and noise both pushed down.
3. Steps 2 and 3: z = -0.17 gives 2.458, then a large draw z = 1.66 pushes x back up to 2.860. The noise can undo the drift.
4. Steps 4 to 6: 2.926, 2.261, 2.145. Over many steps the drift wins on average: 5,000 chains from x = 3 have mean 1.08 after 20 steps and mean 0.02, std 1.02 after 200, matching N(0, 1).

Song and Ermon found two obstacles to plugging a learned score into Langevin dynamics.

1. **The score is unreliable where data is rare.** It is learned from samples, so far from the data it is barely trained. Real data also concentrates near low-dimensional surfaces (the *manifold hypothesis*), off which the score is not even well defined.

2. **Langevin dynamics mixes badly between separated modes.** If two modes barely overlap, the score inside each mode ignores how heavy that mode is (the mixture weight only adds a constant to $\log p$ there), so the sampler cannot recover the relative weights in reasonable time.

**Animation: Share of samples in the left mode of 0.2 N(-5, 1) + 0.8 N(5, 1)**
1. The truth: 20 percent of samples belong in the left mode. All runs start from 1,280 points spread uniformly over [-8, 8] and use the exact score.
2. Plain Langevin, 1,000 steps of size 0.1: 46.6 percent end up left, about the share that started on the left side. Each point just falls into the nearer mode.
3. Even 100,000 steps leave 48.6 percent on the left: the gap between the modes is almost never crossed.
4. Annealed Langevin (10 noise levels from 20 down to 1, 100 steps each) gives 22.4 percent: close to the true 20. A 1D version of Song and Ermon's 2D experiment, same settings, computed here.

The fix, *annealed Langevin dynamics*, is the key idea that diffusion inherited. Add Gaussian noise of standard deviation $\sigma$ to the data. Large noise fills the empty space between modes, so the noised density has a well-defined, well-trained score everywhere, and samples spread across modes in proportion to their weight. Train one network $s_\theta(x, \sigma)$ for a sequence of noise levels from large to small (NCSN: *noise conditional score network*), and run Langevin at each level in turn with step size $\alpha_i = \epsilon\,\sigma_i^2/\sigma_L^2$, starting each level where the previous one ended.

One caveat shows in the toy: the final samples come from data plus the smallest noise. With $\sigma_L = 1$ (the setting of Song and Ermon's toy) the right mode ends with standard deviation 1.418, close to $\sqrt{1 + 1} = 1.414$, not 1. For CIFAR-10 they used 10 levels from $\sigma_1 = 1$ to $\sigma_{10} = 0.01$, 100 steps per level and $\epsilon = 2 \times 10^{-5}$, and reached an Inception score of 8.87 and FID 25.32 (Inception score is another image-quality metric from a pretrained classifier; higher is better).

> **key:** Diffusion is annealing over noise levels. DDPM's step t plays the role of NCSN's noise level, and DDPM's sampler is a Langevin-like chain whose step sizes come from the schedule instead of being tuned by hand (DDPM, appendix C).

**Quiz:** For a Gaussian with mean 2 and standard deviation 0.5, what is the score at $x = 3$?
A. -4
B. -2
C. +4
D. -1

*Answer:* A. -4. log p = -(x - 2)^2 / (2 x 0.25) + const, so the score is -(x - 2)/0.25 = -(3 - 2)/0.25 = -4. It points back toward the mean and is steep because the Gaussian is narrow.

**Quiz:** Why can plain Langevin dynamics, even with the exact score, fail to find the 20/80 split between two well-separated modes?
A. Because the exact score is too expensive to evaluate
B. Because Langevin dynamics only works in two or more dimensions
C. Because inside each mode the score does not depend on the mixture weight, and crossing the near-empty gap between modes takes impractically many steps
D. Because the step size 0.1 is too large to converge at all

*Answer:* C. Because inside each mode the score does not depend on the mixture weight, and crossing the near-empty gap between modes takes impractically many steps. The weight only adds a constant to log p inside a mode, so it vanishes from the gradient there. Points stay in whichever mode they fell into first. Large noise connects the modes, which is why annealing fixes it.

## Lesson 10: Score matching: why predicting noise learns the score

To use Langevin dynamics we need a network $s_\theta(x)$ close to the data's score, but the true score is unknown. Hyvarinen showed the regression $\tfrac12 E\|s_\theta(x) - \nabla_x \log p(x)\|^2$ equals, up to a constant, an objective with no true score in it. The catch is the trace of the Jacobian $\nabla_x s_\theta$: the sum of how much each output changes with its own input. Song and Ermon note this is not scalable to deep networks and high-dimensional data, roughly one backward pass per dimension.

$$
\mathbb{E}_{p_{\text{data}}}\Big[\operatorname{tr}\big(\nabla_x s_\theta(x)\big) + \tfrac12\,\|s_\theta(x)\|^2\Big]
$$
*Hyvarinen's score matching objective, as written in Song and Ermon equation 1.*

*Denoising score matching* (Vincent, 2011) avoids the Jacobian. Corrupt a data point, $\tilde x = x + \sigma\epsilon$, and regress the network on the score of the corruption, which is known: $\nabla_{\tilde x} \log q(\tilde x \mid x) = -(\tilde x - x)/\sigma^2 = -\epsilon/\sigma$. The minimizer is the score of the *noised* data distribution $q_\sigma$, which is close to the data score only when $\sigma$ is small.

Why it works: squared error is minimized by the conditional mean. For any guess $c$, $E[(Y-c)^2] = \operatorname{Var}[Y] + (E[Y]-c)^2$, smallest at $c = E[Y]$; applying this separately at each $\tilde x$ gives $E[Y \mid \tilde x]$. And the average of $-\epsilon/\sigma$ over all clean points that could have produced $\tilde x$ is exactly $\nabla \log q_\sigma(\tilde x)$.

$$
\tfrac12\,\mathbb{E}\Big\|s_\theta(x + \sigma\epsilon) + \frac{\epsilon}{\sigma}\Big\|^2 \ \text{ is minimized by } \ s^*(\tilde x) = \mathbb{E}\Big[-\frac{\epsilon}{\sigma}\ \Big|\ \tilde x\Big] = \nabla_{\tilde x}\log q_\sigma(\tilde x)
$$

Now look at DDPM. Its noisy input is $x_t = \sqrt{\bar\alpha_t}x_0 + \sqrt{1-\bar\alpha_t}\epsilon$, so the corruption score is $-\epsilon/\sqrt{1-\bar\alpha_t}$. Predicting $\epsilon$ with squared error is denoising score matching with a rescaled output: the optimal noise predictor is minus $\sqrt{1-\bar\alpha_t}$ times the score of $q(x_t)$. $L_{\text{simple}}$ is denoising score matching at 1000 noise levels at once, with a weighting Ho et al. call analogous to NCSN's.

$$
s_\theta(x_t, t) = -\frac{\epsilon_\theta(x_t, t)}{\sqrt{1-\bar\alpha_t}}, \qquad \mathbb{E}[x_0 \mid x_t] = \frac{x_t + (1-\bar\alpha_t)\,\nabla_{x_t}\log q(x_t)}{\sqrt{\bar\alpha_t}}
$$
*Left: noise prediction is a scaled score. Right: Tweedie's formula, the best guess of the clean data from the score (Luo's tutorial, section on score-based interpretation).*

Verify both on the toy with a Monte Carlo experiment. Draw 4 million $(x_0, \epsilon)$ pairs at $t = 300$ ($\bar\alpha = 0.3964$) and keep the 15,663 whose $x_t$ falls within 0.005 of 0.2. Their noise draws average -0.1953; the closed-form score at 0.2 is 0.2466, and $-0.7769 \times 0.2466 = -0.1916$. Their clean values average 0.5586; Tweedie's formula gives 0.5540. Both match up to sampling noise.

**Animation: Monte Carlo check at t = 300, x_t = 0.2**
1. Average of the true noise over the 15,663 kept samples, against minus sqrt(1 - alpha-bar) times the exact score.
2. Average clean value of the same samples, against Tweedie's formula. The network trained on noise is implicitly learning both quantities.

The plot shows the score of the toy data after adding Gaussian noise of standard deviation $\sigma$, computed exactly. With large $\sigma$ the score is a gentle, nearly straight line: easy to learn, and it points the right way everywhere. With small $\sigma$ it is very steep near each bump and swings sharply in the gap between them, where there is almost no data to learn it from. Training at many noise levels gives the sampler reliable directions early and precise ones late.

**Animation: Score of the toy data after adding noise of size sigma**
1. sigma = 1: a smooth, almost linear pull toward x of about 0.85, the peak of the blurred density, like the score of one wide Gaussian.
2. sigma = 0.4: the curve crosses zero going down near -1 and +1, the two bumps, and going up near -0.1 in the gap between them; it now encodes both bumps.
3. sigma = 0.1: very steep near each bump (slope about -1/0.0325, roughly -31) and a sharp switch in the empty middle. Only well-trained scores at many levels make this usable.

> **key:** One trained network gives three equivalent answers at every step: the noise in $x_t$, the clean-data guess (Tweedie), and the score. They are related by known formulas that also use $x_t$. The *Consistency models* course builds on the denoiser view; the *Flow matching* course converts the same prediction into a velocity.

**Quiz:** At $t = 300$ ($\sqrt{1-\bar\alpha_t} = 0.777$) a trained network outputs $\epsilon_\theta = -0.19$ at $x_t = 0.2$. What score does that imply?
A. -0.245
B. +0.148
C. +0.245
D. -0.148

*Answer:* C. +0.245. s = -eps / sqrt(1 - alpha-bar) = 0.19 / 0.777 = +0.245. A negative noise guess means the point sits below where the data would put it, so the score points upward.

**Quiz:** What does denoising score matching avoid, compared with Hyvarinen's original objective?
A. Computing the trace of the network's Jacobian, which costs about one backward pass per input dimension
B. Using a neural network at all
C. Needing samples from the data distribution
D. Choosing a noise level

*Answer:* A. Computing the trace of the network's Jacobian, which costs about one backward pass per input dimension. DSM regresses on the known score of the corruption, -eps/sigma, so it needs one ordinary forward and backward pass. The price is that it learns the score of noised data, which is why a small final noise level (or many levels) is needed.

## Lesson 11: The continuous view: SDEs and the probability flow ODE

Let the number of steps grow without limit while each step shrinks. [Song et al., 2021](https://arxiv.org/abs/2011.13456) showed that DDPM's chain then becomes a *stochastic differential equation* (SDE): an ODE that also receives an infinitesimal random kick at every instant. The kick is written $dw$, the increment of a *Wiener process* (Brownian motion). DDPM's chain becomes the variance preserving (VP) SDE below, and NCSN's noise-only chain becomes the variance exploding (VE) SDE $dx = \sqrt{d[\sigma^2(t)]/dt}\,dw$.

$$
\text{forward (VP): } dx = -\tfrac12\beta(t)\,x\,dt + \sqrt{\beta(t)}\,dw \qquad \text{reverse: } dx = \big[f(x,t) - g(t)^2\,\nabla_x\log p_t(x)\big]dt + g(t)\,d\bar w
$$
*Song et al. equations 11 and 6, with drift f and noise scale g of the forward SDE. For VP, f = -beta(t) x / 2 and g = sqrt(beta(t)); in the reverse, time runs backward.*

A result from Anderson (1982) says the reverse of such a diffusion is again a diffusion, and its only unknown is the score of the noised data at each time. So the recipe of lessons 9 and 10 carries over directly: train $s_\theta(x, t)$ by denoising score matching over continuous $t$, then simulate the reverse SDE with any numerical solver. DDPM's sampler is one particular discretization. Song et al. also add *predictor-corrector* samplers: after each solver step, a few Langevin steps at the new noise level correct the error.

$$
\frac{dx}{dt} = f(x,t) - \tfrac12\,g(t)^2\,\nabla_x\log p_t(x)
$$
*The probability flow ODE: no random kick, half the score term.*

The same paper derives a deterministic ODE, the *probability flow ODE*, whose solutions have the same distribution $p_t$ at every time as the reverse SDE. Run backward from noise, it maps each starting point to exactly one sample. That allows exact likelihood computation (in practice with a trace estimator) and reuse of standard ODE solvers. With these tools Song et al. reported FID 2.20 and Inception score 9.89 on CIFAR-10, and, with a different model and SDE, 2.99 bits per dimension.

**Animation: One score network, two samplers**
1. The forward SDE turns data into noise. It is fixed and never simulated during training, thanks to the closed form of lesson 3.
2. The score network is trained by denoising score matching at every noise level. Both samplers call it at every step.
3. Reverse SDE: noise back to data with a random kick at every instant (DDPM-style ancestral sampling, predictor-corrector).
4. Probability flow ODE: the same distribution at every time, but deterministic. One noise point gives the same sample every time.

The toy makes the difference concrete. Take five starting points $x_T$ and solve the probability flow ODE twice with different random seeds: the endpoints are identical. Run the stochastic sampler twice and the endpoints differ. In one dimension the ODE can never let two paths cross, so it maps noise to data *in order*: the lowest 30 percent of starting values go to the -1 bump. The switch happens at $x_T = -0.522$, and the 30 percent point of a standard Gaussian is -0.524.

**Animation: Five starting points through the ODE and the SDE (toy, exact score)**
1. Two runs of the probability flow ODE with different seeds: identical endpoints, because no randomness enters after x_T.
2. Order is kept: -1.5 and -0.6 lie below the switch point -0.522 and land in the -1 bump; -0.5, 0 and 1.5 land in the +1 bump.
3. Two runs of the stochastic sampler from the same starts: different endpoints, and in run 1 the start -0.5 even lands at -1.01. The starting point does not decide the sample.

> **tip:** The ODE here was solved with DDIM's deterministic update (lesson 12) in 1000 steps. Solving ODEs with fewer, smarter steps (Euler, Heun, how to count network evaluations) is taught in the *Flow matching and rectified flow* course; the denoiser form of the ODE in the *Consistency models* course.

**Quiz:** What do the probability flow ODE and the reverse-time SDE have in common?
A. They produce the same sample from the same starting noise
B. They have the same distribution of x at every time t, though individual paths differ
C. Neither needs the score
D. Both add fresh noise at every step

*Answer:* B. They have the same distribution of x at every time t, though individual paths differ. Song et al. construct the ODE so that its marginals p_t match the SDE's. Individual paths differ: the ODE is deterministic, the SDE random. Both need the score.

**Quiz:** In the 1D toy, the ODE maps $x_T = -0.6$ to the -1 bump and $x_T = -0.5$ to the +1 bump. Why must the switch point sit near -0.524?
A. Because the network was trained with a threshold at that value
B. It is a coincidence of the random seed
C. Because DDIM clips values below -0.5
D. ODE paths in 1D cannot cross, so the map keeps order: the lowest 30 percent of noise must go to the -1 bump, and 30 percent of a standard Gaussian lies below -0.524

*Answer:* D. ODE paths in 1D cannot cross, so the map keeps order: the lowest 30 percent of noise must go to the -1 bump, and 30 percent of a standard Gaussian lies below -0.524. Two solutions of the same 1D ODE that crossed would have to agree from then on, so order is preserved. An order-preserving map that turns N(0, 1) into the toy must send the 30 percent quantile of the noise to the gap between the bumps.

## Lesson 12: DDIM: sampling the same model in 20 steps

DDPM needs 1000 sequential network calls. [Song, Meng and Ermon (2021)](https://arxiv.org/abs/2010.02502) noticed something about the training loss: $L_{\text{simple}}$ only ever uses the marginals $q(x_t \mid x_0)$ from lesson 3. It never uses how $x_{t-1}$ and $x_t$ are linked step to step. So any other process with the same marginals is trained by exactly the same loss, and a network trained for DDPM already works for it.

DDIM (*denoising diffusion implicit models*) builds such a family. Its forward process is no longer a Markov chain (each $x_t$ may depend on $x_0$ too), and its sampler can jump between any two noise levels, so it can visit only a subsequence of the 1000 steps.

> **warn:** Notation trap: the DDIM paper writes $\alpha_t$ for what DDPM calls $\bar\alpha_t$ (the cumulative product). The formulas below are converted to this course's DDPM notation.

$$
\hat x_0 = \frac{x_t - \sqrt{1-\bar\alpha_t}\,\epsilon_\theta(x_t,t)}{\sqrt{\bar\alpha_t}}, \qquad x_{t'} = \sqrt{\bar\alpha_{t'}}\,\hat x_0 + \sqrt{1-\bar\alpha_{t'}-\sigma^2}\;\epsilon_\theta(x_t,t) + \sigma z
$$
*One DDIM step from step t to an earlier step t' (DDIM equation 12).*

$$
\sigma = \eta\,\sqrt{\frac{1-\bar\alpha_{t'}}{1-\bar\alpha_t}}\,\sqrt{1-\frac{\bar\alpha_t}{\bar\alpha_{t'}}}
$$
*DDIM equation 16. eta = 1 gives a DDPM-like stochastic step; eta = 0 gives the deterministic DDIM sampler.*

Read the update in words: guess the clean sample $\hat x_0$, then re-noise it to level $t'$, reusing the predicted noise direction for most of the noise and adding fresh noise $\sigma z$ only if $\eta > 0$. With $\eta = 0$ the whole sampler is deterministic, a discretization of lesson 11's probability flow ODE. The DPM-Solver paper shows DDIM is exactly a first-order solver of that ODE.

Worked step with the toy's perfect predictor, jumping from $t = 1000$ to $t' = 900$ at $x = 0.5$: $\epsilon = 0.4975$ and $\hat x_0 = 0.4027$. With $\sqrt{\bar\alpha_{900}} = 0.0166$ and $\sqrt{1 - \bar\alpha_{900}} = 0.9999$, $x_{900} = 0.0166 \times 0.4027 + 0.9999 \times 0.4975 = 0.5041$. One network call covered 100 steps.

**Animation: DDIM paper: CIFAR-10 FID by steps S and eta (lower is better)**
1. Rows are eta (0 = deterministic DDIM, 1 = DDPM-like), columns the number of sampling steps. All use the same trained model with 1000 training steps.
2. With 10 steps DDIM gets FID 13.36 while eta = 1 gets 41.07. Fresh noise hurts most when steps are few.
3. By 50 to 100 steps DDIM (4.67, 4.16) is close to its 1000-step value 4.04: a 10x to 20x speed-up here; the paper reports 10x to 50x.

The table leaves out one more DDPM variant: a larger noise, $\hat\sigma^2 = 1 - \bar\alpha_t/\bar\alpha_{t'}$ (equal to $\beta_t$ for consecutive steps), which Ho et al.'s code used for its CIFAR-10 samples. It reaches 3.17 at 1000 steps but 367.43 at 10 steps and 32.72 at 50, so it is ill-suited to short trajectories. DDIM also has a *consistency* property: with the same $x_T$, samples from 20 and 1000 steps share their high-level features, so $x_T$ acts like a latent code that can be interpolated.

```
from lab_sample import *

def ddim_sample(n, S, eta=0.0):               # DDIM on a subsequence of S steps
    ts = np.linspace(T, 1, S).round().astype(int)
    x = rng.standard_normal(n)
    for i, t in enumerate(ts):
        a = abar[t-1]
        a_prev = abar[ts[i+1]-1] if i + 1 < S else 1.0
        eps, _ = forward(x, np.full(n, t))
        x0 = (x - np.sqrt(1 - a) * eps) / np.sqrt(a)       # predicted x_0
        sig = eta * np.sqrt((1 - a_prev) / (1 - a) * (1 - a / a_prev))
        x = (np.sqrt(a_prev) * x0 + np.sqrt(1 - a_prev - sig**2) * eps
             + sig * rng.standard_normal(n))
    return x

if __name__ == "__main__":
    n = 10000
    ref = data(n)
    for S in (10, 20, 50, 100, 1000):
        for eta in (0.0, 1.0):
            print(f"S={S:4d} eta={eta}  ", end="")
            report(ddim_sample(n, S, eta), ref)
```
*lab_ddim.py: DDIM on the network trained in lesson 7, no retraining. Steps are spaced evenly from 1000 down to 1.*

Output (10,000 samples per row; W1 against real data, smaller is better):

```
S=  10 eta=0.0  frac>0 0.734  mean+ 0.943  std+ 0.181  W1 0.0968
S=  10 eta=1.0  frac>0 0.746  mean+ 0.940  std+ 0.168  W1 0.1341
S=  20 eta=0.0  frac>0 0.717  mean+ 0.984  std+ 0.134  W1 0.0564
S=  20 eta=1.0  frac>0 0.723  mean+ 0.981  std+ 0.126  W1 0.0765
S=  50 eta=0.0  frac>0 0.698  mean+ 0.990  std+ 0.140  W1 0.0256
S=  50 eta=1.0  frac>0 0.704  mean+ 0.994  std+ 0.119  W1 0.0305
S=1000 eta=0.0  frac>0 0.699  mean+ 0.999  std+ 0.153  W1 0.0126
S=1000 eta=1.0  frac>0 0.703  mean+ 0.999  std+ 0.145  W1 0.0076
```

(Rows for S = 100 are omitted here.) Two real batches differ by W1 of about 0.01, so only gaps larger than that mean anything.

**Animation: W1 to real data by sampler and step count (toy, one seed)**
1. The trained NumPy network. At 10 and 20 steps the deterministic sampler (eta 0) beats the stochastic one, as in the DDIM table; by 1000 steps both are at the noise floor.
2. The same samplers with the perfect closed-form predictor: the same pattern (0.080 vs 0.125 at 10 steps). So the few-step error comes from the sampler's large jumps, not from the network.

Faster samplers followed. Nichol and Dhariwal learned the reverse variances, which kept quality with about 100 steps; in their comparison DDIM was better below 50 steps and worse at 50 or more. [DPM-Solver](https://arxiv.org/abs/2206.00927) solves the probability flow ODE with higher-order steps and reports FID 4.70 with 10 network evaluations and 2.87 with 20 on CIFAR-10. Going down to one to four steps needs a different, distilled model: see the *Consistency models* course.

**Quiz:** You have a model trained with DDPM's $L_{\text{simple}}$ and $T = 1000$. Can you sample it with 50-step DDIM?
A. No, DDIM needs a model trained with the DDIM objective
B. Only after fine-tuning on 50 steps
C. Yes, unchanged: the loss depends only on the marginals q(x_t | x_0), which DDIM keeps
D. Only if eta = 1

*Answer:* C. Yes, unchanged: the loss depends only on the marginals q(x_t | x_0), which DDIM keeps. DDIM's family shares DDPM's marginals, so its training objective is the same L_simple (up to weights that do not change the optimum when the network is flexible enough). The DDIM paper uses the same pretrained models for every row of its table.

**Quiz:** With 10 sampling steps, why does $\eta = 1$ score so much worse than $\eta = 0$ (FID 41.07 vs 13.36)?
A. Because each big jump re-injects a lot of fresh noise that the few remaining steps cannot remove, while eta = 0 reuses the predicted noise and follows the ODE
B. Because random numbers are slow to generate
C. Because eta = 1 uses a different network
D. Because FID cannot be computed for stochastic samplers

*Answer:* A. Because each big jump re-injects a lot of fresh noise that the few remaining steps cannot remove, while eta = 0 reuses the predicted noise and follows the ODE. Stochastic samplers rely on many small steps to cancel the injected noise. With 10 steps each jump adds much fresh noise and the error does not average out. The deterministic update follows a smooth ODE path that tolerates larger steps.

## Lesson 13: Guidance: steering samples toward a label

So far the model generates *some* sample. Usually you want a particular kind: a class label or a text prompt $y$. Bayes' rule on scores shows what is needed. Since $p(x \mid y) = p(y \mid x)\,p(x)/p(y)$ and $p(y)$ does not depend on $x$, the conditional score is the unconditional score plus the gradient of a classifier.

$$
\nabla_x \log p(x \mid y) = \nabla_x \log p(x) + \nabla_x \log p(y \mid x)
$$

*Classifier guidance* ([Dhariwal and Nichol, 2021](https://arxiv.org/abs/2105.05233)) uses this directly. Train a classifier $p_\phi(y \mid x_t, t)$ on noisy images, and at every sampling step shift the noise prediction by its gradient, multiplied by a *guidance scale* $s$ (lesson 10's conversion between noise and score gives the factor $\sqrt{1-\bar\alpha_t}$).

$$
\hat\epsilon(x_t) = \epsilon_\theta(x_t) - s\,\sqrt{1-\bar\alpha_t}\;\nabla_{x_t}\log p_\phi(y \mid x_t)
$$
*Dhariwal and Nichol equation 14 with the gradient scale s.*

They found $s = 1$ was not enough for their unconditional ImageNet model: the classifier gave the intended class about 50 percent probability, yet the images did not look like it. With scale 10 their corgi samples became class-consistent (FID 33.0 at scale 1 against 12.0 at scale 10 in their Figure 3). Scaling by $s$ is the same as guiding with $p(y \mid x)^s$ renormalized, a sharper classifier. At 256x256, adding guidance to their conditional model improved FID from 10.94 to 4.59, with precision (the share of samples that look like real data, a fidelity measure) rising from 0.69 to 0.82 and recall (the share of real data the samples cover, a diversity measure) falling from 0.63 to 0.52.

*Classifier-free guidance* (CFG; [Ho and Salimans, 2022](https://arxiv.org/abs/2207.12598)) drops the separate classifier. Train one network on (data, label) pairs, but replace the label with a null token $\varnothing$ with probability $p_{\text{uncond}}$, so the same network learns conditional and unconditional noise predictions. They tried 0.1, 0.2 and 0.5: 0.1 and 0.2 did about equally well and 0.5 was worse. At sampling time, extrapolate from the unconditional prediction past the conditional one.

$$
\tilde\epsilon_\theta(x_t, c) = (1+w)\,\epsilon_\theta(x_t, c) - w\,\epsilon_\theta(x_t, \varnothing)
$$
*Ho and Salimans equation 6. The difference of the two predictions acts like the gradient of an implicit classifier p(c | x) proportional to p(x | c)/p(x).*

> **warn:** Check the convention. In Ho and Salimans, $w = 0$ means plain conditional sampling with no extra guidance. Many libraries and the *Flow matching* course write a scale equal to $1 + w$ instead, where 1.0 means no guidance.

A toy shows the trade-off. Two overlapping classes: A is $\mathcal{N}(-0.4, 0.4^2)$ and B is $\mathcal{N}(0.4, 0.4^2)$, equally likely, so 15.9 percent of real A samples lie on B's side of 0. Using exact conditional and unconditional predictors and DDPM sampling (20,000 samples per row), guide toward A with increasing $w$.

**Animation: Guiding toward class A in the overlapping-classes toy**
1. w = 0 reproduces class A: mean -0.397, std 0.401, 16.5 percent past 0 (the truth is -0.4, 0.4 and 15.9 percent).
2. w = 1 pushes samples away from class B: the mean moves to -0.59 and only 2.7 percent remain past 0.
3. w = 2 and 4: the mean keeps moving left and the spread shrinks from 0.40 to 0.29. Samples become more typical of A and unlike B, and less diverse.

That is the fidelity versus diversity trade, the same shape as Dhariwal and Nichol's precision rising while recall falls. In this exact toy, classifier guidance with $s = 3$ produced the same samples as CFG with $w = 2$, as the algebra predicts when every score is exact. With learned networks they differ: Ho and Salimans point out that CFG's combination is not, in general, the gradient of any actual classifier.

CFG costs two network evaluations per step, one with the label and one with the null token, usually run together as one batch of two. Lin et al. note that strong guidance can overexpose images, especially with zero terminal SNR, and propose rescaling the guided prediction.

**Animation: One classifier-free guidance step**
1. The same network is called twice on the same noisy input: once with the condition c, once with the null token.
2. The two noise predictions are combined: (1 + w) times the conditional minus w times the unconditional.
3. The guided prediction goes into an ordinary DDPM or DDIM update. Nothing else in the sampler changes.

> **tip:** Text-to-image systems, guidance in velocity space and published guidance scales are covered in the *Flow matching and rectified flow* course, lesson *Conditioning and classifier-free guidance*.

**Quiz:** A colleague trained a conditional diffusion model with $p_{\text{uncond}} = 0$ and now wants classifier-free guidance with $w = 3$. What is the problem?
A. Nothing; any conditional model supports CFG
B. The network never saw the null token, so its unconditional prediction is untrained and the guided combination is meaningless
C. w = 3 is too small to have any effect
D. CFG only works with DDIM, not DDPM

*Answer:* B. The network never saw the null token, so its unconditional prediction is untrained and the guided combination is meaningless. CFG needs the same network to have learned both predictions. With the label never dropped, eps(x_t, null) is whatever an untrained embedding produces. Retrain (or fine-tune) with the label dropped 10 to 20 percent of the time.

**Quiz:** In the exact toy, classifier guidance with scale $s$ matched CFG with which $w$?
A. w = s
B. w = s + 1
C. w = s - 1
D. w = 1/s

*Answer:* C. w = s - 1. With exact models, the classifier gradient is the conditional score minus the unconditional score, so in noise space classifier guidance gives eps_uncond + s (eps_cond - eps_uncond), which equals (1 + w) eps_cond - w eps_uncond when 1 + w = s. The run with s = 3 and w = 2 gave identical samples.

## Lesson 14: Diffusion in real systems: networks, latents and failure modes

On images the noise predictor is a large network. DDPM used a U-Net, a convolutional network that downsamples the image through several resolutions and upsamples it back, with *skip connections* that pass each resolution's features straight across to the matching upsampling stage. Its blocks are residual blocks with group normalization, self-attention at the 16x16 resolution, and the time step added into every residual block as a Transformer sinusoidal embedding. The CIFAR-10 model has 35.7 million parameters; the 256x256 LSUN and CelebA-HQ models have 114 million (plus a larger LSUN Bedroom variant with about 256 million). DDPM and the first latent diffusion models used this U-Net; many recent systems instead use a diffusion transformer over latent patches (Peebles and Xie, 2023), with the same noise-prediction interface.

**Animation: DDPM's U-Net noise predictor (32x32 version, simplified)**
1. Down path: the noisy image is processed at 32x32, then 16x16 (with self-attention), 8x8 and 4x4, each with two residual blocks.
2. Up path: features are upsampled back to 32x32 and combined with the skip connections from the matching down stage, then mapped to the noise prediction.
3. The step t enters every residual block through a sinusoidal embedding, so one set of weights serves all 1000 noise levels.

DDPM's training recipe, for reference: Adam with learning rate $2 \times 10^{-4}$ ($2 \times 10^{-5}$ for 256x256, which was unstable at the higher rate), batch size 128 (64 for 256x256), dropout 0.1 on CIFAR-10, random horizontal flips (except on LSUN Bedroom), and an exponential moving average (EMA) of the weights with decay 0.9999. The CIFAR-10 model trained for 800,000 steps at 21 steps per second, 10.6 hours on a TPU v3-8.

Denoising pixels directly gets expensive at high resolution, since the network runs on the full image at every step. *Latent diffusion* ([Rombach et al., 2022](https://arxiv.org/abs/2112.10752)) first trains an autoencoder: an encoder that maps an $H \times W \times 3$ image to a smaller $h \times w \times c$ latent, downsampling by a factor $f = H/h$, and a decoder that maps it back. The diffusion model then runs entirely on latents. In their ImageNet comparison, small factors ($f$ = 1 or 2) trained slowly, very large factors lost fidelity, and $f$ = 4 to 16 struck a good balance; $f$ = 4 and 8 gave the best results overall, with a FID gap of 38 between pixel-based diffusion and $f = 8$ after 2 million training steps.

**Animation: Numbers the denoiser processes per 256x256 image (examples)**
1. Pixel space: 256 x 256 x 3 = 196,608 numbers per network call, at every one of the sampling steps.
2. With f = 4 and 3 latent channels: 64 x 64 x 3 = 12,288 numbers, 16 times fewer. With f = 8 and 4 channels: 32 x 32 x 4 = 4,096, 48 times fewer. The channel counts here are illustrative arithmetic.

Libraries package these choices. In Hugging Face diffusers, the `DDPMScheduler` source currently defaults to 1000 training steps, a linear beta schedule from 0.0001 to 0.02, `variance_type="fixed_small"` (lesson 6's $\tilde\beta_t$), `clip_sample=True` (clip $\hat x_0$ to [-1, 1]) and `prediction_type="epsilon"`. It also offers `"v_prediction"` and a `"squaredcos_cap_v2"` schedule (the cosine schedule with betas capped at 0.999). Lin et al.'s fixes are opt-in: `rescale_betas_zero_snr=True` and `timestep_spacing="trailing"`. Check the documentation of your version, since defaults change.

A checklist of failure modes from this course:

- **Schedule mismatch.** Sampling with different betas or timesteps than training breaks the marginals the network learned.

- **Nonzero terminal SNR** (lesson 8): leaked signal at $t = T$ gives washed-out, medium-brightness images.

- **Stochastic sampler with few steps** (lesson 12): $\eta = 1$ at 10 steps scored FID 41 where DDIM scored 13; the large DDPM variance scored 367.

- **Too much guidance** (lesson 13): diversity collapses and images can overexpose.

- **Misreading the loss** (lesson 7): $L_{\text{simple}}$ has a nonzero floor; judge progress by samples.

> **key:** A diffusion model is three separable choices: a noise schedule, a network that predicts noise (or an equivalent target) at every level, and a sampler. Most practical improvements change one of the three while reusing the others, which is why DDIM, DPM-Solver and guidance all work on already-trained models.

**Quiz:** Images from your model all come out with medium brightness, even for the prompt 'a black cat in a dark cellar'. Which fix from this course addresses that?
A. Increase the classifier-free guidance scale
B. Switch from DDIM to DDPM sampling
C. Rescale the noise schedule to zero terminal SNR (and train with v prediction)
D. Use more dropout

*Answer:* C. Rescale the noise schedule to zero terminal SNR (and train with v prediction). Lin et al. trace exactly this symptom to signal leaking into x_T during training while sampling starts from zero-mean noise. Rescaling to zero terminal SNR removes the mismatch; v prediction keeps the loss meaningful at that step.

**Quiz:** Why does latent diffusion make each sampling step cheaper than pixel-space diffusion?
A. It skips the time embedding
B. The denoiser runs on a latent with far fewer numbers than the image, for example 4,096 instead of 196,608
C. It needs only one sampling step
D. It removes the need for a noise schedule

*Answer:* B. The denoiser runs on a latent with far fewer numbers than the image, for example 4,096 instead of 196,608. The autoencoder is run once to decode at the end, while the denoiser runs at every step. Shrinking what the denoiser processes by a factor of 16 to 48 cuts the cost of every step.

## Sources

- [Sohl-Dickstein et al., Deep Unsupervised Learning using Nonequilibrium Thermodynamics (2015)](https://arxiv.org/abs/1503.03585)
- [Ho, Jain, Abbeel, Denoising Diffusion Probabilistic Models (DDPM, 2020)](https://arxiv.org/abs/2006.11239)
- [DDPM reference implementation (GitHub)](https://github.com/hojonathanho/diffusion)
- [Nichol and Dhariwal, Improved Denoising Diffusion Probabilistic Models (2021)](https://arxiv.org/abs/2102.09672)
- [Song, Meng, Ermon, Denoising Diffusion Implicit Models (DDIM, 2021)](https://arxiv.org/abs/2010.02502)
- [Song and Ermon, Generative Modeling by Estimating Gradients of the Data Distribution (NCSN, 2019)](https://arxiv.org/abs/1907.05600)
- [Hyvarinen, Estimation of Non-Normalized Statistical Models by Score Matching (JMLR 2005)](https://jmlr.org/papers/v6/hyvarinen05a.html)
- [Song et al., Score-Based Generative Modeling through Stochastic Differential Equations (2021)](https://arxiv.org/abs/2011.13456)
- [Luo, Understanding Diffusion Models: A Unified Perspective (2022)](https://arxiv.org/abs/2208.11970)
- [Kingma et al., Variational Diffusion Models (2021)](https://arxiv.org/abs/2107.00630)
- [Lin et al., Common Diffusion Noise Schedules and Sample Steps are Flawed (2023)](https://arxiv.org/abs/2305.08891)
- [Lu et al., DPM-Solver: A Fast ODE Solver for Diffusion Probabilistic Model Sampling in Around 10 Steps (2022)](https://arxiv.org/abs/2206.00927)
- [Dhariwal and Nichol, Diffusion Models Beat GANs on Image Synthesis (2021)](https://arxiv.org/abs/2105.05233)
- [Ho and Salimans, Classifier-Free Diffusion Guidance (2022)](https://arxiv.org/abs/2207.12598)
- [Rombach et al., High-Resolution Image Synthesis with Latent Diffusion Models (2022)](https://arxiv.org/abs/2112.10752)
- [Hugging Face diffusers: DDPMScheduler documentation](https://huggingface.co/docs/diffusers/api/schedulers/ddpm)
- [Hugging Face diffusers: scheduling_ddpm.py source](https://github.com/huggingface/diffusers/blob/main/src/diffusers/schedulers/scheduling_ddpm.py)
