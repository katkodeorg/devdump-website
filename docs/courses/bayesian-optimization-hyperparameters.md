# Hyperparameter tuning: GPs, Bayesian optimization, Hyperband and PBT

How tuners choose the next training run: random and quasi-random search, Gaussian processes and acquisition functions, TPE, successive halving, Hyperband, ASHA, BOHB and population-based training, tested on real runs.

ML foundations · Core · 16 lessons · about 185 minutes · https://devdump.katkode.com/courses/bayesian-optimization-hyperparameters

Why it matters: Tuning decides how good a model gets for a fixed budget; random search, Bayesian optimization and early stopping each win in different regimes.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Compute how many random or quasi-random trials give a given chance of landing in a good region
- Derive a Gaussian process posterior mean and variance and fit its length scale by marginal likelihood
- Compute PI, EI and LCB on a posterior and explain how each trades exploration against exploitation
- Explain how TPE turns expected improvement into a ratio of two densities and why it suits conditional spaces
- Lay out successive halving and Hyperband brackets and check whether short runs rank configurations well
- Explain how ASHA, BOHB and population-based training use parallel workers, models and schedules
- Choose a tuner for a given budget, parallelism and search space, and report its result without the winner's curse

## Lesson 1: Tuning is black-box optimization: every query is a training run

You train a small network three times, changing only the learning rate. At $10^{-3.2}$ the validation loss is 0.571, at $10^{-1}$ it is 0.393, and at $10^{-0.2}$ it is 0.679. Where should the fourth run go? If each run takes an hour on a GPU, the answer matters, and you will face the same question again after the fourth run, and the fifth. Choosing the next run, under a budget, is **hyperparameter tuning**. This course is about the algorithms that make that choice well.

Some vocabulary first. **Parameters** are the weights that gradient descent learns. **Hyperparameters** are the settings fixed before training starts: learning rate, weight decay, width, batch size, dropout rate. A full setting of all of them is a **configuration**, written $\lambda$, and one training run with one configuration is a **trial**. The number we want small, usually the validation loss after training, is the **objective** $f(\lambda)$.

$$
\lambda^{*} = \arg\min_{\lambda \in \Lambda} f(\lambda), \qquad f(\lambda) = \mathcal{L}_{\text{val}}\big(\text{train}(\lambda)\big)
$$
*Tuning as optimization: find the configuration in the search space whose trained model has the lowest validation loss.*

Three properties make this optimization unusual. It is a **black box**: you can evaluate $f$ at a configuration but you have no formula and no gradient, and many hyperparameters (width, number of layers, optimizer choice) are not even continuous. It is **expensive**: one evaluation is a whole training run. And it is **noisy**: the same configuration trained with a different random seed gives a different loss. Snoek, Larochelle and Adams put it this way: function evaluations "are very expensive, as they involve running the primary machine learning algorithm to completion", so it pays to spend computation choosing where to evaluate.

The **search space** $\Lambda$ lists each hyperparameter with its range and type. Learning rate and weight decay are continuous and searched on a log scale, as the course *Training deep nets in practice: init, optimizers, schedules, debugging* explained: their effect is multiplicative. Width and depth are integers. The optimizer is **categorical** (a choice from a list with no order). Momentum exists only when the optimizer is SGD, which makes it **conditional**. The **budget** caps the whole search: a number of trials, GPU hours, or wall-clock time with some number of parallel workers.

To see each algorithm's mechanism clearly, lessons 3 to 9 use a **toy objective**: a synthetic validation-loss curve over one hyperparameter, $x = \log_{10}$ of the learning rate in $[-4, 0]$. It has a deep valley at $x = -2.38$ (loss 0.256) and a shallower one at $x = -0.92$ (loss 0.378), so we can watch whether a method gets stuck in the wrong one. Because it is a formula, we can compute the truth exactly; the lab in lesson 15 replaces it with real training runs.

**Animation: The toy objective and the first three trials**
1. The curve is hidden from the tuner; only the three dots are known. The best trial so far, x = -1.0 with loss 0.393, sits in the shallower valley. The deep valley near x = -2.4 has not been sampled at all.
2. Simplified: a real validation curve is noisy and usually has several hyperparameters. One dimension lets every later figure show the whole picture.

**Animation: The tuning loop, and where each family of methods acts**
1. The basic loop: the tuner proposes a configuration, a worker trains and validates it, and the result joins the history the tuner uses for its next proposal.
2. Model-based tuners (Bayesian optimization, TPE; lessons 3 to 9) put their effort into the proposal step: fit a model to the history, then pick the most promising next configuration.
3. Multi-fidelity methods (successive halving, Hyperband, ASHA; lessons 10 to 13) cut runs short: they read the validation loss during training and stop the weak runs early.
4. Population-based training (lesson 14) never restarts: a weak run copies the weights of a strong one and continues with perturbed hyperparameters.

Those are the families in this course. **Random and quasi-random search** (lesson 2) ignore the history and are the baseline every other method must beat. **Bayesian optimization** (lessons 3 to 8) and **TPE** (lesson 9) model the objective to decide where to sample. **Successive halving, Hyperband and ASHA** (lessons 10 to 13) decide how long to train each sample. **Population-based training** (lesson 14) adapts hyperparameters while a run trains. They also combine: BOHB, in lesson 13, is Hyperband with a model choosing its samples.

> **key:** A trial is a whole training run, so tuners spend extra computation to save trials. They differ in which cost they attack: where to sample next (model-based), how long to train each sample (multi-fidelity), or whether to start over at all (population-based).

> **warn:** The validation set you tune on is being optimized against. After many trials the best validation score is an optimistic estimate of how that configuration does on new data, so keep a test set the tuner never sees. Lesson 16 measures the gap.

**Quiz:** Which of these is a hyperparameter rather than a parameter?
A. The model's prediction for one validation example
B. The weights of the first layer
C. The weight decay coefficient used by AdamW
D. The gradient of the loss at step 100

*Answer:* C. The weight decay coefficient used by AdamW. Weight decay is chosen before training and held fixed by the optimizer. Weights and gradients are produced by training itself, and predictions are outputs.

**Quiz:** Why not tune the width of a network by gradient descent on the validation loss?
A. Because width is an integer, and the objective can only be evaluated by running a full training, with no gradient available
B. Because gradient descent cannot handle more than one variable
C. Because the validation loss does not depend on width
D. Because the validation loss is always convex in width

*Answer:* A. Because width is an integer, and the objective can only be evaluated by running a full training, with no gradient available. Width is discrete, and f(width) is defined only through a training run. There is no formula to differentiate, which is exactly what black-box means. That is why tuners treat each trial as a costly query.

## Lesson 2: Random search, quasi-random search and how many trials you need

Start with the baseline every tuner is measured against. On the toy objective, call a trial "good" if its loss is within 0.01 of the best possible, 0.256. That happens for 5.0 percent of the interval $[-4, 0]$, a window about 0.2 decades wide around $x = -2.38$. So one random learning rate is good with probability $q = 0.0497$, and nine random trials all miss with probability $(1 - q)^9 = 0.632$. Nine trials give a 37 percent chance of a good one.

$$
P(\text{at least one good in } n) = 1 - (1-q)^{n}, \qquad n_{P} = \frac{\ln(1-P)}{\ln(1-q)}
$$
*With q = 0.0497, a 90 percent chance needs 46 trials. Loosen "good" to within 0.05 of the best (q = 0.115) and 19 trials suffice.*

Notice what this formula does not contain: the number of hyperparameters. Only the fraction $q$ of the space that is good matters. Dimensions enter through $q$. If three hyperparameters matter and each must land in the best tenth of its range, $q = 0.1^3 = 0.001$. If only one of the three matters, $q = 0.1$ and the other two are free. That is Bergstra and Bengio's low effective dimensionality argument, which the course *Training deep nets in practice: init, optimizers, schedules, debugging* used to show random search beating a grid.

**Animation: Chance that n random trials include a good one**
1. q = 0.0497, the toy's within-0.01 window. Nine trials give 0.37, twenty give 0.64, and 46 are needed for 0.90.
2. q = 0.115, within 0.05 of the best. Nine trials already give 0.67 and 19 give 0.90. How strict you are about "good" moves the budget more than anything else.
3. q = 0.01: a narrow target, as when several hyperparameters must all be right at once. Now 230 trials are needed for 0.90, and smarter search starts to pay.

Random points also clump and leave gaps, purely by chance. **Quasi-random** search replaces them with a **low-discrepancy sequence**: a deterministic sequence built so that every prefix covers the space evenly. The simplest is the **Halton sequence**. Its $i$-th value in base $b$ is the **radical inverse** of $i$: write $i$ in base $b$ and mirror its digits around the point. In base 2, $i = 6$ is 110, which mirrors to 0.011, which is $0.375$. Each dimension uses a different prime base (2, 3, 5, ...).

```
def halton(i, base):
    """i-th Halton number: write i in `base`, mirror the digits after the point."""
    x, scale = 0.0, 1.0
    while i > 0:
        scale /= base
        x += scale * (i % base)
        i //= base
    return x

for i in range(1, 9):
    print(i, round(halton(i, 2), 3), round(halton(i, 3), 3))

# output:
# 1 0.5 0.333
# 2 0.25 0.667
# 3 0.75 0.111
# 4 0.125 0.444
# 5 0.625 0.778
# 6 0.375 0.222
# 7 0.875 0.556
# 8 0.062 0.889
```
*Each new point lands in the largest remaining gap of its axis: 0.5, then 0.25 and 0.75, then the eighths.*

**Animation: 16 points in the unit square, counted per cell of a 4 by 4 grid**
1. 16 uniform random points (NumPy default_rng(0)). Seven of the 16 cells are empty while two hold 3 points each. Over 10,000 random draws, 5.7 cells are empty on average.
2. The first 16 Halton points (bases 2 and 3). Only 2 cells are empty and no cell holds more than 2. Along the x axis (base 2), every quarter holds exactly 4 points; along y (base 3) the quarters hold 4, 5, 4 and 3.

Bousquet and colleagues at Google Brain argued that random search "can be unlucky and produce sets of values that leave some part of the domain unexplored", and reported that low-discrepancy sequences found suitable hyperparameters for LSTM language models and image classifiers "with much fewer runs than random search". Google's *Deep Learning Tuning Playbook* describes quasi-random search as "jittered, shuffled grid search" and prefers it in the **exploration phase**, when the goal is insight into the problem rather than one best configuration.

The playbook's reasons are worth knowing because they are about the workflow, not the optimum. Because quasi-random search is non-adaptive, you can change the objective afterwards (best final error instead of best error during training) without rerunning anything. It is reproducible even if the library changes. Its even coverage makes it easy to see when the best point sits on a boundary of the search space, a sign the range is wrong. And running trials in parallel or in sequence gives statistically the same result, which is not true of adaptive methods.

> **tip:** The same playbook notes, anecdotally (with a footnote crediting Ben Recht and Kevin Jamieson for showing how strong 2x-budget random search is), that "it is very hard for an adaptive algorithm to beat a quasi-random search that has 2X its budget, especially when many trials need to be run in parallel". Bayesian optimization becomes much more attractive when few trials run at once and many run in sequence. Keep that regime split in mind for the rest of the course.

**Predict:** Run 9 random trials on the toy objective. Over 10,000 repetitions, what is the median best loss, compared with the true minimum of 0.256?

*Answer:* The median best is 0.278, and only 37 percent of repetitions land within 0.01 of the minimum, matching $1 - (1 - 0.0497)^9 = 0.368$. With 20 trials the median improves to 0.261. Lesson 7 runs Bayesian optimization on the same toy: with 9 trials it lands within 0.01 of the minimum from all 100 random starts. One smooth dimension is the best case for a model, so treat that as the upper end of what to expect.

> **key:** Random search needs about $\ln(1-P) / \ln(1-q)$ trials, which depends only on the good fraction $q$. Quasi-random sequences cover the space more evenly for the same count, keep the search non-adaptive and parallel-friendly, and are the honest baseline for every method that follows.

**Quiz:** A good region covers 2 percent of the search space. About how many random trials give a 90 percent chance of hitting it?
A. 230
B. 50
C. 45
D. 114

*Answer:* D. 114. n = ln(0.1) / ln(0.98) = 2.303 / 0.0202, which is 114.0. Going from q = 0.0497 (46 trials) to 0.02 multiplies the trial count by about 2.5, since n grows like 1/q; it is not linear in confidence, since 50 trials give only 64 percent.

**Quiz:** Why does the tuning playbook prefer quasi-random search over Bayesian optimization during the exploration phase?
A. Because it always finds a better optimum
B. Because its trials are non-adaptive, so results can be re-analyzed with a different objective, reproduced later, and run fully in parallel
C. Because it needs fewer trials than any adaptive method
D. Because Bayesian optimization cannot handle continuous hyperparameters

*Answer:* B. Because its trials are non-adaptive, so results can be re-analyzed with a different objective, reproduced later, and run fully in parallel. The playbook's case is about insight and workflow: post hoc re-analysis, reproducibility, clear boundary diagnostics and parallelism. It recommends Bayesian optimization later, once the search space is settled and the goal is one best configuration.

## Lesson 3: A Gaussian process: a probability distribution over functions

Bayesian optimization needs a model that says, for every untried configuration, both a guess and how unsure the guess is. The standard choice is a Gaussian process. Start small. Take two learning rates half a decade apart, $x_1 = -2.5$ and $x_2 = -2.0$. Before running either, you expect their losses to be similar, because nearby settings usually behave alike. Put that belief in numbers: in standardized units (mean 0, standard deviation 1), say the two losses have correlation $\rho = 0.61$.

Now run the first trial and observe $f(x_1) = +1$, one standard deviation worse than average. What does that say about $x_2$? One way to build two standardized values with correlation $\rho$ is $f(x_2) = \rho f(x_1) + \sqrt{1-\rho^2}\,e$, with $e$ an independent standard normal (check: the variance is $\rho^2 + 1 - \rho^2 = 1$ and the covariance with $f(x_1)$ is $\rho$). Fix $f(x_1) = 1$ and only $e$ stays random: the untried point now has mean $\rho \cdot 1 = 0.61$ and variance $1 - \rho^2 = 0.632$, a standard deviation of 0.795. One trial moved the guess at its neighbor and shrank the uncertainty. Had the points been a full decade apart, with correlation 0.135, the mean would move only to 0.135 and the variance would stay at 0.982.

$$
f(x_2) \mid f(x_1) = y_1 \;\sim\; \mathcal{N}\big(\rho\, y_1,\; 1 - \rho^{2}\big)
$$
*Two standardized, jointly Gaussian values: observing one shifts the mean of the other by rho times the observation and removes a fraction rho squared of its variance.*

A **Gaussian process** (GP) extends this from two points to every point at once. Rasmussen and Williams define it as "a collection of random variables, any finite number of which have a joint Gaussian distribution". It is specified by a **mean function** $m(x)$, the expected loss before any data, and a **covariance function** or **kernel** $k(x, x')$, the covariance between the losses at $x$ and $x'$. Pick any finite set of configurations and their losses are jointly Gaussian with means $m(x_i)$ and covariance matrix $K_{ij} = k(x_i, x_j)$.

$$
f \sim \mathcal{GP}\big(m(x),\, k(x,x')\big), \qquad k_{\text{SE}}(x,x') = \sigma_f^{2}\exp\!\Big(-\frac{(x-x')^{2}}{2\ell^{2}}\Big)
$$
*The squared exponential (SE) kernel, also called the radial basis function (RBF) kernel: variance sigma_f squared at every point, and correlation that decays with distance on the scale of the length scale ell.*

The kernel has two knobs. The **signal variance** $\sigma_f^2$ says how far the function typically wanders from its mean. The **length scale** $\ell$ says how far apart two inputs can be and still be strongly correlated: at distance $\ell$ the correlation is $e^{-1/2} = 0.61$, at $2\ell$ it is $e^{-2} = 0.135$, at $3\ell$ it is 0.011. The opening example used $\ell = 0.5$ decades: points 0.5 apart had correlation 0.61, points 1.0 apart had 0.135.

**Animation: SE kernel: correlation as a function of distance**
1. Length scale 0.5 decades: correlation 0.61 at distance 0.5 and 0.135 at distance 1. Trials more than about 1.5 decades apart tell you almost nothing about each other.
2. Halve the length scale and the same distances lose their correlation four times faster in the exponent. This model expects a wiggly objective and needs dense sampling.
3. Length scale 1 decade: a trial still says a lot about configurations 1 decade away (0.61). This model expects a smooth, slowly changing objective.

**Animation: Prior correlation matrix for five learning rates**
1. Length scale 0.5. Neighbors 0.5 decades apart correlate at 0.61, two steps apart at 0.14, three steps at 0.01. Each row says what one trial would teach about the others.
2. Length scale 0.25: the matrix is nearly diagonal (neighbors 0.14). Each trial is almost independent of the others, so the model generalizes very little between them.
3. Length scale 1.0: neighbors 0.88, two steps 0.61, the two ends still 0.14. One trial informs the whole range.

A GP is a distribution over whole functions, so you can draw sample functions from it before seeing any data. On a grid of points, compute $K$, factor it as $K = LL^\top$ (the **Cholesky factorization**, a lower-triangular square root), draw a vector $z$ of independent standard normals, and set $f = m + Lz$. The result has exactly covariance $K$. Using the same $z$ with different length scales shows what each prior believes a typical objective looks like.

**Animation: One prior sample at 9 learning rates, three length scales**
1. Length scale 0.3 (prior mean 0.5, sigma_f 0.15, NumPy default_rng(1)). Neighbors 0.5 decades apart are only weakly tied, so the sample jumps around: 0.32 next to 0.58.
2. Length scale 1.0, same random draw. The sample is now a gentle wave between 0.50 and 0.64.
3. Length scale 3.0: almost a straight line, 0.55 to 0.61. The length scale decides how much structure the model is willing to believe in.

> **warn:** A GP is not a curve of fixed shape, like a parabola, fitted to the points. It is **nonparametric**: it puts a probability on every function, and the kernel only says which functions are more plausible (smooth ones, with a given length scale). The data then decide the shape.

> **key:** A Gaussian process turns "nearby configurations behave alike" into a covariance. The kernel's length scale sets how far one trial's information reaches, and any finite set of points is just a multivariate Gaussian, so everything later is Gaussian conditioning.

**Quiz:** With an SE kernel of length scale 0.4 decades, what is the prior correlation between the losses at two learning rates 0.8 decades apart?
A. 0.135
B. 0.37
C. 0.011
D. 0.61

*Answer:* A. 0.135. 0.8 decades is two length scales, and exp(-d^2 / (2 ell^2)) = exp(-4/2) = exp(-2) = 0.135.

**Quiz:** You expect the validation loss to change sharply within a tenth of a decade of learning rate. Which kernel setting expresses that belief?
A. A large signal variance with any length scale
B. A zero mean function
C. A long length scale, such as 2 decades
D. A short length scale, such as 0.05 decades

*Answer:* D. A short length scale, such as 0.05 decades. The length scale is the distance over which values stay correlated. Sharp changes within 0.1 decades need correlations that fade within that distance. The signal variance controls the size of the swings, not how quickly they happen.

## Lesson 4: Conditioning on trials: the GP posterior mean and uncertainty

Back to the three trials of lesson 1: losses 0.571, 0.393 and 0.679 at $x = -3.2, -1.0, -0.2$. Condition a GP with an SE kernel of length scale 0.3 decades on them (lesson 5 explains where 0.3 comes from). Just left of the best trial, at $x = -1.22$, the model now predicts a loss of 0.427 with standard deviation 0.076. Far from every trial, at $x = -2.4$, it predicts 0.548 with standard deviation 0.118: it has learned nothing there. The true losses are 0.501 and 0.256.

Notation for the general rule. $X$ holds the $n$ tried configurations and $y$ their losses. $K = k(X, X)$ is the $n \times n$ kernel matrix, $k_* = k(X, x_*)$ is the vector of kernel values between the trials and a new point $x_*$, and $\sigma_n^2$ is the **noise variance**, how much repeated runs of the same configuration scatter. Conditioning the joint Gaussian of $(y, f(x_*))$ on $y$ gives Rasmussen and Williams' equations 2.25 and 2.26.

$$
\mu(x_*) = k_*^{\top}\,(K + \sigma_n^{2} I)^{-1}\, y, \qquad \sigma^{2}(x_*) = k(x_*,x_*) - k_*^{\top}\,(K + \sigma_n^{2} I)^{-1}\, k_*
$$
*Posterior mean and variance at a new point x_* (zero prior mean). The mean is a weighted sum of the observed losses; the variance is the prior variance minus what the trials explain.*

Read the two pieces. The mean is linear in the observations, with weights that come from how correlated $x_*$ is with each trial: a trial far away (tiny $k_*$ entry) gets almost no weight, and the prediction falls back to the prior mean. The variance starts at the prior variance $k(x_*, x_*)$ and drops by the part the trials explain. Rasmussen and Williams point out that the variance "does not depend on the observed targets": where you have looked, not what you saw, decides how sure the model is.

Two practical details explain the numbers above. Implementations usually **standardize** the losses first (subtract their mean, divide by their standard deviation), fit a zero-mean GP with unit signal variance, then transform back. So far from all trials, our model returns to the average observed loss, 0.548, with the observed spread, 0.118, as its uncertainty. And with no noise ($\sigma_n^2$ near 0) the mean passes exactly through each trial and the uncertainty there drops to zero.

**Animation: Posterior after two trials: drag the length scale**
1. Two trials, at -3.2 and -1.0, prior mean 0.482 and prior standard deviation 0.15 (fixed for this figure). The band is mean plus or minus 2 standard deviations. It pinches to zero at each trial and returns to the prior within about 1 decade.
2. Short length scale: each trial informs only its immediate neighborhood. Between the trials the model is back at the prior, 0.482 plus or minus 0.30.
3. Length scale 1: the model now draws a downhill trend between the trials and predicts 0.398 at x = -0.5, with a narrower band. Confidence comes from the assumption of smoothness.
4. Length scale 2: the model is sure of a straight-ish line, predicting 0.482 plus or minus 0.063 at x = -2.1, where the truth is 0.33. Too long a length scale makes the model confidently wrong.

Computing the inverse directly is slow and numerically fragile, so Rasmussen and Williams' Algorithm 2.1 uses the Cholesky factor $L$ of $K + \sigma_n^2 I$ and two triangular solves. Its cost is about $n^3/6$ operations for the factorization and $n^2/2$ per test point. For tuning, $n$ is the number of trials, rarely more than a few hundred, so a GP step costs milliseconds next to a training run. The cubic growth still matters for multi-fidelity methods that make thousands of cheap evaluations (lesson 13).

```
import numpy as np

def k(a, b, ell):                       # squared exponential, sigma_f = 1
    return np.exp(-(a[:, None] - b[None, :])**2 / (2 * ell**2))

def gp_posterior(X, y, Xs, ell, noise=1e-6):
    mu0, sd0 = y.mean(), y.std()        # standardize the losses
    z = (y - mu0) / sd0
    L = np.linalg.cholesky(k(X, X, ell) + noise * np.eye(len(X)))
    alpha = np.linalg.solve(L.T, np.linalg.solve(L, z))
    Ks = k(Xs, X, ell)
    v = np.linalg.solve(L, Ks.T)
    mean = Ks @ alpha
    var = 1.0 - np.sum(v * v, axis=0)
    return mu0 + sd0 * mean, sd0 * np.sqrt(np.maximum(var, 0))

X = np.array([-3.2, -1.0, -0.2])
y = np.array([0.5714, 0.3927, 0.6786])
m, s = gp_posterior(X, y, np.array([-2.4, -1.22, -1.0]), ell=0.3)
print(np.round(m, 4), np.round(s, 4))
# output: [0.5482 0.4267 0.3927] [1.179e-01 7.600e-02 1.000e-04]
```
*Algorithm 2.1 of Rasmussen and Williams in 15 lines, run on the three trials. Plain np.linalg.solve is used for brevity; a triangular solver is faster.*

**Animation: Posterior after three trials (length scale 0.3) at 8 candidates**
1. Mean and standard deviation where no trial has been run. Far from the trials (x = -4.0, -2.4, -2.0) the model sits at the prior: mean 0.548, sd 0.118.
2. Near the best trial (x = -1.0) the predictions drop: 0.427 at -1.22 and 0.417 at -0.86, with smaller uncertainty (0.076 and 0.052). This is where the model expects good losses.
3. The hidden truth. At x = -2.4 the real loss is 0.256, 2.5 standard deviations below the model's mean. The deep valley is invisible to a model that has never sampled near it.

> **warn:** The posterior standard deviation measures uncertainty under the model's assumptions, chiefly the kernel and its length scale. It is not a guarantee. A model with the wrong length scale can be confidently wrong, as the length scale 2 scene showed. That is why lesson 5 fits the kernel to the data.

> **key:** The GP posterior mean is a correlation-weighted combination of the observed losses, and the posterior variance shrinks only near tried configurations. Together they give, for every untried configuration, a guess and an honest-under-the-model error bar, computed with one Cholesky factorization.

**Quiz:** You rerun the same three configurations and get different losses (new seeds). What happens to the GP posterior standard deviation at x = -2.4, with the kernel held fixed?
A. It grows, because the losses changed
B. It shrinks, because there is more data
C. It stays exactly the same, because the posterior variance depends only on where the trials are, not on their values
D. It becomes zero

*Answer:* C. It stays exactly the same, because the posterior variance depends only on where the trials are, not on their values. In the variance formula only k_*, K and the noise appear; y does not. The mean changes with the new losses; the variance does not. (If the kernel is refitted to the new values, its length scale can change, and then the variance would too.)

**Quiz:** A GP tuner's Cholesky step takes 2 ms at 100 trials. Roughly how long at 400 trials?
A. 32 ms
B. 128 ms
C. 2 ms
D. 8 ms

*Answer:* B. 128 ms. Factorization cost grows as n cubed: 4 times as many trials costs 4^3 = 64 times more, about 128 ms. Still small next to a training run, but it is why GP-based methods are paired carefully with thousands of cheap evaluations.

## Lesson 5: Choosing the kernel and fitting its length scale

Lesson 4 showed that the length scale decides whether the posterior is useful or confidently wrong. So how do you pick it? Score each candidate length scale by how probable the observed losses are under the GP with that setting. Tiny example: nine evenly spaced trials on the toy, from $x = -4$ to $0$ in steps of 0.5. A length scale of 0.1 scores $-12.77$ on the log scale, 0.43 scores $-11.50$, 0.7 scores $-40.6$ and 1.0 scores $-1822$. The best is 0.43 decades.

The score is the **marginal likelihood** $p(y \mid X, \theta)$, the probability of the observed losses with the unknown function integrated out (marginalized), where $\theta$ collects the kernel's own settings: length scales, signal variance, noise. These are the GP's **hyperparameters**, a second level of hyperparameters distinct from the ones being tuned, as Snoek et al. point out. For a GP with $K_y = K + \sigma_n^2 I$, the log marginal likelihood has a closed form (Rasmussen and Williams, eq. 5.8).

$$
\log p(y \mid X, \theta) = \underbrace{-\tfrac{1}{2}\, y^{\top} K_y^{-1} y}_{\text{data fit}} \;\underbrace{-\tfrac{1}{2}\log |K_y|}_{\text{complexity}} \;-\; \tfrac{n}{2}\log 2\pi
$$
*Three terms: how well the model explains the observed losses, a penalty that depends only on the kernel and the inputs, and a constant.*

Rasmussen and Williams describe the roles: "the only term involving the observed targets is the data-fit", while $\log|K_y|/2$ "is the complexity penalty depending only on the covariance function and the inputs". A short length scale makes the model flexible: it can explain any data, but it spreads its probability over so many possible functions that each particular dataset gets little. A long length scale is simple but may fail to fit. Maximizing the sum balances the two. Choosing $\theta$ this way is called **type II maximum likelihood** (ML-II).

**Animation: Log marginal likelihood of the nine toy trials, by length scale**
1. Short length scales: the data-fit term is stuck near -4.5, which is n/2 for nine standardized losses; each trial is explained on its own and nothing is shared. The complexity term is near 0.
2. As the length scale grows, the complexity term rewards the simpler model (up to 6.58 at 0.7), while the data fit holds until about 0.4 and then collapses: a smooth, noise-free function cannot pass through the valleys.
3. The sum peaks at length scale 0.4 (a finer search finds 0.43, score -11.50). Measured against the true curve, that posterior has a root mean square error of 0.019, versus 0.050 at length scale 0.15 and 0.030 at 1.0.

> **warn:** With few trials ML-II is unreliable. Fit the three trials of lesson 4 and the score keeps rising as the length scale shrinks toward zero ($-4.26$ at 0.05, $-4.30$ at 0.3, $-7.90$ at 1.0): three points cannot reveal a length scale. Tuners bound it or put a prior on it; our toy runs require at least 0.3 decades. Snoek et al. average the acquisition over kernel settings sampled by MCMC (Markov chain Monte Carlo), a "fully Bayesian treatment" they call "of critical importance to robust results".

The kernel's shape matters too. Samples from the SE kernel are infinitely differentiable, and Snoek et al. found them "unrealistically smooth for practical optimization problems". They proposed the **Matérn 5/2** kernel instead, whose sample functions are twice differentiable. Rasmussen and Williams note that for machine learning the most interesting Matérn cases are $\nu = 3/2$ and $\nu = 5/2$: rougher choices give very rough functions, and smoother ones are hard to tell apart from SE with finite noisy data.

$$
k_{5/2}(r) = \sigma_f^{2}\Big(1 + \frac{\sqrt{5}\,r}{\ell} + \frac{5r^{2}}{3\ell^{2}}\Big)\exp\!\Big(-\frac{\sqrt{5}\,r}{\ell}\Big), \qquad r = |x - x'|
$$
*The Matern 5/2 kernel (Rasmussen and Williams eq. 4.17). Same two knobs as SE, but a heavier tail and a sharper peak.*

**Animation: SE versus Matern 5/2 at the same length scale**
1. Length scale 1. At distance 0.5 the SE correlation is 0.882 and Matern's is 0.829; at distance 2 both are about 0.14. Matern drops faster near zero, which allows rougher functions.
2. Length scale 0.4: the same shapes, compressed. A length scale has the same meaning for both kernels (distance over which correlation fades), but the curves are not identical, so a fitted value does not carry over between them.

With several hyperparameters, give each its own length scale: $r^2 = \sum_d (x_d - x'_d)^2/\ell_d^2$. This is the **automatic relevance determination** (ARD) kernel. Snoek et al. count $D + 3$ GP hyperparameters for $D$ tuned hyperparameters: $D$ length scales, the amplitude, the noise and a constant mean. A fitted length scale much longer than the input range means the model found that hyperparameter barely matters. Inputs are usually rescaled to $[0, 1]$, with log-scaled hyperparameters such as learning rate taken in log space first, so one length scale can describe the whole range.

> **key:** Fit the kernel by maximizing the marginal likelihood: data fit plus a complexity penalty. Prefer Matern 5/2 with one length scale per hyperparameter, put inputs on [0, 1] in log space where appropriate, and be wary of the fit when you have only a handful of trials.

**Quiz:** Which term of the GP log marginal likelihood keeps the fit from always choosing the most flexible model (the shortest length scale)?
A. None: the most flexible model always wins
B. The data-fit term, -1/2 y^T K_y^-1 y
C. The complexity term, -1/2 log|K_y|
D. The constant -n/2 log 2 pi

*Answer:* C. The complexity term, -1/2 log|K_y|. Flexible kernels make K_y close to the identity and the determinant large, so -1/2 log|K_y| drops. The complexity term depends only on the kernel and the inputs, and it rewards models that concentrate their probability on fewer functions.

**Quiz:** You fit an ARD Matern kernel over inputs scaled to [0, 1]. The fitted length scale is 0.08 for log learning rate and 40 for dropout. What does that suggest?
A. Learning rate changes the loss over short distances and dropout barely affects it in this range
B. The GP fit failed and both should be discarded
C. Both hyperparameters matter equally
D. Dropout matters a lot and learning rate barely matters

*Answer:* A. Learning rate changes the loss over short distances and dropout barely affects it in this range. A length scale of 40 on a range of width 1 means the loss is nearly constant along that axis, so dropout is close to irrelevant here. A short length scale means small changes matter, as is typical for learning rate.

## Lesson 6: Acquisition functions: PI, EI, UCB and Thompson sampling

The three-trial posterior of lesson 4 offers a real dilemma. At $x = -1.01$, right next to the best trial, the model is nearly certain (mean 0.392, standard deviation 0.004): a safe, tiny gain. At $x = -2.4$ it knows nothing (0.548, 0.118): a long shot. At $x = -1.22$ it is in between (0.427, 0.076). Picking the next trial means trading **exploitation** (sample where the model predicts low loss) against **exploration** (sample where it is unsure). An **acquisition function** scores every candidate, and the tuner runs the highest-scoring one.

The oldest score is the **probability of improvement** (PI), due to Kushner (1964): the chance that the loss at $x$ beats the best loss so far, $f^*$. Under the Gaussian posterior that probability is a normal CDF. Write $\Phi$ and $\varphi$ for the standard normal cumulative distribution and density, and $\gamma(x) = (f^* - \mu(x))/\sigma(x)$, the number of standard deviations by which the predicted mean beats the best.

$$
a_{\text{PI}}(x) = \Phi(\gamma), \qquad a_{\text{EI}}(x) = \big(f^{*} - \mu(x)\big)\,\Phi(\gamma) + \sigma(x)\,\varphi(\gamma), \qquad \gamma = \frac{f^{*} - \mu(x)}{\sigma(x)}
$$
*Probability of improvement and expected improvement for minimization (Snoek et al., eqs. 1 and 2).*

**Expected improvement** (EI) asks how much better, on average. Frazier's tutorial derives it from a thought experiment: if this were your last trial, the gain from sampling $x$ would be the improvement $\max(f^* - f(x), 0)$, and since $f(x)$ is unknown you take its expectation under the posterior. Integrating gives the closed form above. Its first term rewards a low mean; its second rewards uncertainty. EI is never negative, and it is zero only where the model is certain the point cannot beat $f^*$.

The **lower confidence bound** (LCB) scores $\mu(x) - \kappa\,\sigma(x)$ and picks the minimum: an optimistic guess at how low the loss could plausibly be. For maximization it is the upper confidence bound (UCB), which Srinivas et al. call GP-UCB. The knob $\kappa$ sets the balance. Srinivas et al. proved that, with high probability if the objective really behaves like the GP, with $\kappa$ growing slowly with the trial count (on the order of the square root of $\log t$) the total **regret** (the summed gap between each trial's loss and the best possible loss) grows sublinearly, so the average loss of the trials approaches the optimum. Snoek et al. preferred EI because, unlike GP-UCB, "it does not require its own tuning parameter".

**Animation: Three acquisition scores on the three-trial posterior**
1. The model's mean and standard deviation at seven candidates. Far points sit at the prior (0.548, 0.118); points near x = -1.0 have lower means and smaller uncertainty.
2. Probability of improvement peaks at x = -1.01 (0.525): a near-coin-flip chance of beating 0.393, by a tiny margin. PI rewards being likely to improve and ignores by how much.
3. Expected improvement peaks at x = -1.22 (0.0163), where both terms contribute. At x = -1.01 EI is only 0.0017: almost certain, but worth almost nothing. The far points score 0.0051.

**Predict:** Lesson 7 runs a full loop with each acquisition. From these three trials, what do you expect PI to do over the next several trials?

*Answer:* PI keeps choosing the point that is most likely to beat the current best, which is always the next tiny step along the shallow valley: in our run it sampled $-1.01, -0.99, -0.98, \dots$, improving 0.393 to 0.378 over eight trials and never visiting the deep valley at $-2.4$. EI left the shallow valley at its third proposal. A common fix is to demand improvement by a margin, but EI builds the magnitude in.

**Animation: LCB: the optimistic bound mean - kappa sd, as kappa changes**
1. kappa = 2: the bound is lowest at x = -1.32, just left of the best trial, where the mean is falling and uncertainty is still large. The deep valley near -2.4 looks no better than any other unexplored point.
2. kappa = 0.5: nearly pure exploitation. The minimum moves to x = -1.12, hugging the best trial.
3. kappa = 4: more weight on uncertainty pulls the choice to -1.45. A larger kappa explores more, but only where uncertainty and a decent mean coincide.

**Thompson sampling** is a randomized alternative, borrowed from multi-armed bandits (repeatedly choosing among options whose payoffs are unknown). Draw one whole function from the posterior and evaluate wherever that sample is lowest. A point gets picked with probability equal to the model's belief that it is the minimizer. Kandasamy et al. showed it parallelizes simply: each free worker draws its own sample, so workers naturally spread out, and their analysis found that "making n evaluations distributed among M workers is essentially equivalent to performing n evaluations in sequence".

**Animation: Where Thompson sampling would sample next (4,000 posterior draws)**
1. Share of posterior samples whose minimum falls in each bin. 69 percent land between -1.5 and -0.5, near the best trial; 8 percent fall in the bin with the deep valley; the edge bin gets 9.5 percent, as uncertainty peaks at the boundary.

> **warn:** PI looks reasonable but is greedy: it prefers a coin-flip chance (0.525) of a tiny improvement over a 33 percent chance of a much larger one. Snoek et al. focused on EI because it "has been shown to be better-behaved than probability of improvement". If you use PI, require improvement by a margin.

> **key:** Every acquisition function combines the posterior mean (exploitation) and standard deviation (exploration). EI weighs how much a point could improve and needs no tuning knob; LCB exposes the trade-off as kappa; Thompson sampling randomizes it and parallelizes naturally.

**Quiz:** The best loss so far is 0.393. At a candidate, the GP predicts mean 0.400 and standard deviation 0.050. Using Phi(-0.14) = 0.444 and phi(-0.14) = 0.395, what is EI?
A. About 0.444
B. About 0.050
C. 0 because the mean is worse than the best
D. About 0.017

*Answer:* D. About 0.017. gamma = (0.393 - 0.400)/0.050 = -0.14. EI = (-0.007)(0.444) + 0.050(0.395) = -0.0031 + 0.0198 = 0.0166. A worse mean does not make EI zero: the uncertainty gives a real chance of improving.

**Quiz:** What happens to LCB's choices as kappa grows very large?
A. It always picks the current best trial
B. It picks the point with the largest posterior standard deviation, almost regardless of the mean
C. It becomes identical to EI
D. It stops changing between iterations

*Answer:* B. It picks the point with the largest posterior standard deviation, almost regardless of the mean. With a huge kappa, mean - kappa sd is dominated by -kappa sd, so the minimizer is wherever the model is most uncertain: pure exploration. With kappa = 0 it picks the lowest mean: pure exploitation.

## Lesson 7: The Bayesian optimization loop, step by step

Now assemble the pieces into a tuner. Frazier's tutorial gives the whole algorithm in a few lines: place a GP prior on the objective; evaluate it at $n_0$ points from an "initial space-filling experimental design, often consisting of points chosen uniformly at random"; then repeat until the budget runs out: update the posterior with all data, evaluate the maximizer of the acquisition function, add the result. Finally return "either the point evaluated with the largest $f(x)$, or the point with the largest posterior mean" (for us, smallest loss).

Below is that loop run on the toy, starting from lesson 1's three trials. Each iteration refits the length scale by marginal likelihood (lesson 5), bounded to $[0.3, 2]$ decades because three points cannot pin it down, then scores 401 evenly spaced candidates with EI (lesson 6) and runs the best one. The helper functions are the ones from lessons 4 to 6; `train_and_validate` stands for a full training run, here the toy formula.

**Animation: Expected improvement on the toy, from three starting trials**
1. Iteration 1: with three trials the length scale fit hits its lower bound, 0.3. EI picks x = -1.22, beside the best trial. The run returns 0.501: worse.
2. Iteration 2: EI tries the other side, x = -0.86, and finds 0.386, a small improvement in the shallow valley. Best is now 0.386.
3. Iteration 3: the shallow valley is now well measured, so its EI is small. The unexplored middle wins with EI 0.0077, and x = -2.27 returns 0.269: a much deeper valley.
4. Iteration 4: EI probes x = -2.08 inside the new valley (0.336), mapping its right wall.
5. Iteration 5: x = -2.47 gives 0.264. The refitted length scale grows to 0.318 as evidence of smooth structure accumulates.
6. Iteration 6: x = -2.39 gives 0.2562, within 0.0001 of the true minimum (0.2562 at -2.38). Nine trials in total.

Watch the trade-off play out. The first two proposals exploit the shallow valley around the best trial, because that is where the model expects low losses. Once both sides of $x = -1$ are measured, the uncertainty there is used up and EI there is small, while the untouched middle still has prior-sized uncertainty. EI then jumps to $x = -2.27$ and discovers the deep valley, and three more proposals refine it. This is exactly the behavior PI lacked in lesson 6.

**Predict:** After iteration 6 the best trial is essentially optimal and every point near it has tiny EI. Where does iteration 7 go?

*Answer:* To the far edge, $x = -4.0$: posterior mean 0.429, standard deviation 0.139, EI 0.0071, the largest anywhere, because the boundary is the least explored region. The trial returns 0.710, a wasted run in hindsight, and iteration 8 goes back to $-2.38$. Once exploitation stops paying, EI spends trials on residual uncertainty. That is the right behavior for finding a global minimum and a reason to stop when the best EI becomes tiny relative to the gains you care about.

**Animation: Chance of being within 0.01 of the best loss, by trial count**
1. Random search (10,000 runs): 0.23 at 5 trials, 0.37 at 9, 0.64 at 20, matching 1 - (1 - 0.0497)^n from lesson 2.
2. GP with PI, each run started from 3 random grid points: 0.53 at 9 trials and 0.72 at 20. Better than random, but runs that start in the shallow valley creep along it.
3. GP with EI: 0.78 at 7 trials and 1.00 from 9 trials on, in all 100 starts. On a smooth one-dimensional objective a model-based tuner is far more sample-efficient than random search.
4. GP with LCB (kappa = 2): 0.76 at 7, 0.96 at 9, 1.00 by 12. Close to EI here; the choice between them matters less than having a model at all.

Two implementation details hide in the loop. First, maximizing the acquisition: in one dimension scoring a dense grid is fine, but in ten dimensions a grid is hopeless. The acquisition is cheap to evaluate and differentiable, so Frazier recommends gradient-based optimization; one technique that "has worked well" for the author is the quasi-Newton method L-BFGS-B. Because the acquisition has many local maxima, implementations restart that optimizer from many points, often seeded by random candidates and by points near the best trial.

Second, stopping and reporting. A fixed trial budget is the usual stopping rule. With noise-free evaluations you report the best trial. With noisy ones the best observed loss is biased low (lesson 16), and Frazier's algorithm allows reporting the point with the best posterior mean instead, which averages over nearby trials. The course *Kernel autotuning and configuration search* shows the same loop over a finite, discrete space of kernel configurations, where every candidate can simply be scored.

> **warn:** One smooth dimension with no noise is the best case for Bayesian optimization. Frazier's tutorial describes Bayesian optimization (BO) as best suited to continuous domains "of less than 20 dimensions". With many hyperparameters, categorical choices, noise and parallel workers the advantage over random search shrinks, as the lab in lesson 15 shows.

> **key:** The loop is: initial space-filling design, fit the GP (including its length scales), maximize the acquisition, run that trial, repeat. EI exploits until a region is well measured, then spends trials on whatever uncertainty remains.

**Quiz:** Why does the loop set the acquisition of already-tried candidates to minus infinity?
A. Because with noise-free evaluations, rerunning a configuration returns the same loss and wastes a trial
B. Because EI is always largest at tried points
C. Because the kernel matrix would have fewer rows
D. Because the GP cannot predict at tried points

*Answer:* A. Because with noise-free evaluations, rerunning a configuration returns the same loss and wastes a trial. With no noise the posterior at a tried point has zero uncertainty and EI there is already near zero, so the mask is a safeguard against ties and rounding. With noisy objectives repeating a configuration can be worthwhile, and the noise term keeps the GP from being certain there.

**Quiz:** A colleague's BO run spent trial 12 at a corner of the search space and got a terrible loss. What is the most likely explanation?
A. EI always samples corners first
B. The acquisition function was being minimized instead of maximized
C. The GP is broken and must be refitted with a shorter length scale
D. EI found little left to gain near the best trial, and the corner had the largest remaining uncertainty

*Answer:* D. EI found little left to gain near the best trial, and the corner had the largest remaining uncertainty. This is EI behaving as designed: once the region around the incumbent is well measured, the expected gain there is tiny, and unexplored boundaries offer more. If such probes are not worth their cost, stop earlier or narrow the search space.

## Lesson 8: BO on real tuning jobs: parallel workers, cost, noise and failures

You have three GPUs, so you ask the tuner of lesson 7 for three proposals at once. It returns $x = -1.22$ three times. Nothing is wrong with the code: the acquisition function only changes when new results arrive, and none have. Snoek et al. state the problem plainly: while evaluations are pending, "we cannot use the same acquisition function again, or we will repeat one of the pending experiments". Real tuning jobs also have trials of different cost, noisy results and runs that crash. This lesson covers the standard fixes.

Snoek et al.'s fix for pending trials is to **fantasize** their outcomes: draw possible results for the pending points from the GP posterior, compute the acquisition as if those results were real, and average over many draws (their eq. 7, a Monte Carlo estimate). Cheaper single-fantasy versions are common. Pretend each pending trial returned its posterior mean, or a fixed made-up value, a constant liar; Optuna's TPE sampler has a `constant_liar` option, on by default in current versions, that in the docs' words will "penalize running trials to avoid suggesting parameter configurations nearby".

**Animation: Three proposals for three workers, from the same three trials**
1. Plain EI: all three workers get x = -1.22, because nothing in the model changed between requests. Two GPUs are wasted.
2. Fantasy at the posterior mean: after proposing -1.22, pretend it returned its predicted 0.427, refit, and ask again. The pretend result shrinks uncertainty near -1.22, so the next proposals spread to -2.11 and -0.82. The worker at -2.11 finds 0.323.
3. Constant liar, pretending each pending trial returned the best loss so far (0.393): proposals -1.22, -1.68, -2.03. Different lie, different spread; the worker at -2.03 finds 0.359.

**Animation: Three workers: wait for the batch, or refill each worker when free**
1. Synchronous batches: propose three trials, wait for all three, repeat. A slow trial (here 8 time units, illustrative) idles the other two workers. After 16 units, 6 trials are done.
2. Asynchronous: whenever a worker frees, propose one trial using the finished results plus fantasies for the ones still running. The same three workers finish 8 trials by time 16, with 2 more still running, and nobody waits.

Trials also differ in cost: a network with 10 hidden units trains faster than one with 1,000, an example Snoek et al. use. They propose **EI per second**: model the logarithm of each trial's duration with a second GP and divide expected improvement by predicted duration, so cheap promising trials go first. The same idea works for any budgeted resource, including money. On their structured SVM problem it needed more trials than plain EI but found better parameters sooner in wall-clock time, by learning to use a looser convergence tolerance early on.

**Noise.** Two runs of one configuration differ by seed. The GP absorbs this with the noise variance $\sigma_n^2$, fitted as one more hyperparameter; Frazier notes it is usually assumed constant across the space. Plain EI then has a conceptual gap, since the "best observed loss" is itself noisy. Frazier describes the usual heuristic, replacing $f^*$ with the best posterior mean among evaluated points, and notes that the **knowledge gradient**, an acquisition that values a trial by how much it would improve the best posterior mean, can do substantially better when noise is large.

**Failures.** Some configurations diverge to NaN or crash out of memory. The tuning playbook warns that if a search space has a non-trivial volume of divergent points, you need tools that handle them properly; it points to Gelbart et al.'s Bayesian optimization with unknown constraints, which models the probability that a trial succeeds, and notes that Open-Source Vizier can mark trials infeasible. Feeding the GP an invented huge loss instead distorts the fit near the boundary.

**Awkward spaces.** A GP needs a distance between configurations. For a categorical choice such as the optimizer, the common workaround is one-hot encoding with a length scale per indicator, and conditional hyperparameters need special kernels. The BOHB authors summarize the limits: GPs "do not typically scale well to high dimensions and exhibit cubic complexity in the number of data points" and "do not apply to complex configuration spaces without special kernels". That gap is what TPE, in lesson 9, was built for.

> **tip:** When it works, it works well. Snoek et al. tuned nine hyperparameters of a three-layer convolutional network on CIFAR-10 (learning rate, epochs, four weight costs and three response normalization settings). The expert-tuned setting gave 18 percent test error; their GP EI MCMC method found one giving 14.98 percent.

> **warn:** Never impute a made-up penalty such as loss 100 for a crashed trial without thinking. The GP will bend its whole surface to fit that outlier, inflate the noise or shrink the length scale, and mislead the acquisition near every boundary. Model feasibility separately, or at least clip to a plausible worst value.

> **key:** Real tuners extend the loop of lesson 7: fantasies for pending trials (to keep parallel workers apart), cost-aware acquisition, a noise term with a posterior-mean incumbent, explicit handling of failed trials, and encodings or other models for categorical spaces.

**Quiz:** Your BO service hands out proposals to 8 workers asynchronously but ignores running trials. What symptom do you expect?
A. EI becomes negative
B. Each worker gets a different, well-spread proposal
C. Several workers receive the same or nearly the same configuration, wasting compute
D. The GP crashes because of duplicate rows

*Answer:* C. Several workers receive the same or nearly the same configuration, wasting compute. Until a result arrives the posterior is unchanged, so the acquisition maximizer is unchanged too. Fantasies (or a constant liar) update the model with pretend results for running trials so the next maximizer moves elsewhere.

**Quiz:** Trials are noisy (seed-to-seed standard deviation about 0.01). Which incumbent should EI compare against?
A. The single lowest observed loss
B. The lowest posterior mean among evaluated configurations
C. The highest observed loss
D. Zero

*Answer:* B. The lowest posterior mean among evaluated configurations. The lowest observation is biased low by noise: it is partly a lucky seed. The posterior mean at evaluated points smooths over neighboring trials and the noise term, which is the substitute Frazier describes.

## Lesson 9: Tree-structured Parzen estimators: model the good and the bad

A different way to use the history. Run 12 random trials on the toy (NumPy default_rng(4)) and sort them by loss. Call the best 3 "good": they sit at $x = -2.49, -2.09, -1.95$ with losses 0.268, 0.331, 0.394. The other 9 are "bad". Instead of modeling the loss as a function of $x$, as the GP did, model *where good trials live* and *where bad trials live*, as two densities over $x$. Then sample next where good trials are dense and bad ones are sparse. That is the **tree-structured Parzen estimator** (TPE) of Bergstra, Bardenet, Bengio and Kegl (2011).

Formally, pick a threshold $y^*$ so that a fraction $\gamma$ of the observed losses fall below it (here $\gamma = 0.25$: 3 of 12). TPE models $p(x \mid y)$ with two densities: $\ell(x)$ fitted to the configurations whose loss beat $y^*$ and $g(x)$ fitted to the rest. Bergstra et al. then show that expected improvement over $y^*$ is a decreasing function of $g(x)/\ell(x)$, so, under TPE's own model, maximizing EI means maximizing the ratio $\ell(x)/g(x)$.

$$
p(x \mid y) = \begin{cases}\ell(x) & y < y^{*}\\ g(x) & y \ge y^{*}\end{cases}, \qquad \mathrm{EI}_{y^{*}}(x) \;\propto\; \Big(\gamma + \frac{g(x)}{\ell(x)}(1-\gamma)\Big)^{-1}
$$
*Bergstra et al. (2011), eqs. 2 and 3: TPE never models the loss surface itself, only the two densities and the quantile gamma.*

Each density is a **Parzen estimator**, also called a kernel density estimate: a mixture with one Gaussian bump centered on each observation, plus a bump for the prior (here a uniform density over $[-4, 0]$ with the weight of one observation). In the original paper each bump's width, its **bandwidth**, is "the greater of the distances to the left and right neighbor, but clipped to remain in a reasonable range", with the interval ends counting as neighbors. With only 3 good points the bumps are wide: bandwidths 1.51, 1.00 and 1.96 decades (our clip keeps each at least the range divided by one plus the number of points, which lifts the middle point's 0.40 to 1.00).

**Animation: The two densities after 12 random trials**
1. l(x), from the 3 good trials (and the uniform prior), is a broad hump centered near -2.2. g(x), from the 9 bad trials, piles up near 0 where four bad trials sit close together, with a smaller bump near -3.7.
2. Simplified: one hyperparameter and the original bandwidth rule. Optuna's current implementation uses different bandwidth and weighting heuristics, described in Watanabe's TPE tutorial.

**Animation: The ratio l(x) / g(x) that TPE maximizes**
1. The ratio peaks at x = -2.61 (2.58), left of the best trial, and falls below 1 for x above about -1.1. Values near 0 score 0.3: TPE has learned that high learning rates are bad without modeling a single loss value.

**Predict:** The ratio peaks at $x = -2.61$, not at the best trial ($-2.49$). Why does TPE prefer a point slightly left of its best observation?

*Answer:* Because the ratio depends on the bad trials too. The good density is broad and nearly flat between $-2.8$ and $-2.0$, but only two bad trials lie left of $-2.5$ (at $-3.68$ and $-3.30$), while two sit near $-1.8$ and $-1.6$. So $g$ is lower on the left, and the ratio is highest where good points are plausible and bad points are scarce. In practice TPE does not scan a grid: it draws candidates from $\ell(x)$ and keeps the best, and here the best of 24 draws was $x = -2.44$, which has a true loss of 0.260.

How does TPE pick among infinitely many points? It draws candidates *from* $\ell(x)$, which already concentrates them in good regions, scores each by $\ell(x)/g(x)$, and runs the best. Bergstra et al. drew 100 candidates per step with $\gamma = 0.15$; Optuna's `TPESampler` defaults to `n_ei_candidates=24`, samples at random for the first `n_startup_trials=10`, and by default (per its source code) puts the best `ceil(0.1 n)` of $n$ finished trials, at most 25, in the good group.

The "tree-structured" part is about search spaces. TPE fits a density per hyperparameter, using only the trials in which that hyperparameter existed, so conditional choices (momentum only for SGD, a third layer's width only if there are three layers) fit naturally, and categorical choices get reweighted counts. Its cost grows linearly with trials and dimensions. In Bergstra et al.'s 2011 neural network experiment, after 200 trials one GP proposal took about 150 seconds and one TPE proposal about 10.

```
import optuna

def objective(trial):
    lr = trial.suggest_float("lr", 1e-4, 1e-1, log=True)
    opt = trial.suggest_categorical("optimizer", ["sgd", "adamw"])
    momentum = None
    if opt == "sgd":                      # conditional hyperparameter
        momentum = trial.suggest_float("momentum", 0.0, 0.99)
    width = trial.suggest_int("width", 16, 512, log=True)
    return train_and_validate(lr, opt, momentum, width)

sampler = optuna.samplers.TPESampler(n_startup_trials=10, seed=0)
study = optuna.create_study(direction="minimize", sampler=sampler)
study.optimize(objective, n_trials=50)
print(study.best_params)
```
*Optuna's define-by-run style: the search space is whatever the objective asks for, so conditional branches are ordinary if statements. train_and_validate stands for your training run; with a stub objective this runs unchanged on Optuna 5.1.*

> **warn:** The original TPE models each hyperparameter independently, so it cannot see interactions: if a high learning rate is good only with a large batch, the per-dimension densities can still propose a high rate with a small batch. Current Optuna (version 5) uses **multivariate** TPE by default for single-objective studies, which its documentation reports outperforms the independent version, and BOHB (lesson 13) uses one multidimensional density for the same reason.

> **key:** TPE splits the trials at a loss quantile, fits a density to the good configurations and one to the rest, and proposes the candidate with the highest ratio, which, under its own model, is equivalent to maximizing expected improvement. It is cheap, handles categorical and conditional hyperparameters naturally, and is Optuna's default sampler.

**Quiz:** You raise TPE's gamma from 0.1 to 0.5, so half of all trials count as good. What changes?
A. Nothing: gamma only affects the number of startup trials
B. TPE starts modeling the loss values directly
C. l(x) becomes broader and closer to g(x), so proposals become less focused and more exploratory
D. l(x) becomes narrower, focusing more tightly on the best trial

*Answer:* C. l(x) becomes broader and closer to g(x), so proposals become less focused and more exploratory. With half the trials in the good group, l(x) includes many mediocre configurations, and the two densities look more alike. The ratio flattens and the search explores more. A small gamma makes l(x) a tight model of only the best few trials.

**Quiz:** Why does TPE handle a hyperparameter that exists only when another is set (momentum only for SGD) more naturally than a standard GP?
A. Because TPE fits each hyperparameter's densities only on the trials where it was defined, with no need for a distance between configurations that have different sets of hyperparameters
B. Because TPE ignores categorical hyperparameters
C. Because a GP cannot model more than one hyperparameter
D. Because TPE uses a deeper neural network

*Answer:* A. Because TPE fits each hyperparameter's densities only on the trials where it was defined, with no need for a distance between configurations that have different sets of hyperparameters. A GP needs a kernel, hence a distance, between any two configurations, which is awkward when one has a momentum value and the other has none. TPE's per-hyperparameter densities simply use the trials where the value exists.

## Lesson 10: Learning curves: when a short run predicts a long one

Everything so far paid full price for every trial. But a training run reports its validation loss along the way, and a run that is hopeless after a few epochs could be stopped. Here are four configurations of the small network used in the lab (lesson 15), each trained for 27 epochs, the full budget. After 1 epoch the best of the four, a high learning rate of 0.166, has loss 0.852 and the configuration with learning rate 0.0017 has 1.052. After 27 epochs their order has flipped: 0.405 against 0.116. Can short runs be trusted?

The lab network is deliberately small so that every number here is measured, not quoted: a two-hidden-layer ReLU network written in NumPy, trained with AdamW at a constant learning rate on a three-class spiral dataset (1,500 training and 1,500 validation points). The three tuned hyperparameters are learning rate ($10^{-4}$ to $10^{-0.5}$), weight decay ($10^{-5}$ to $10^{-0.5}$), both log-scaled, and width (8 to 256 units).

**Animation: Validation loss of four configurations as training continues**
1. After 1 epoch the high learning rate (lr 0.166) leads clearly; the other three sit at 1.02 to 1.30, close to or worse than guessing among three classes (ln 3 = 1.10).
2. After 3 epochs lr 0.0064 has started to learn (0.837) and edges past the lr 0.166 run (0.856). lr 0.0017 still looks hopeless at 1.044.
3. After 9 epochs: lr 0.0064 at 0.211, lr 0.0017 has woken up (0.463), and the early leader has slowed to 0.623.
4. After 27 epochs: lr 0.0017 is best at 0.116, then lr 0.0064 at 0.127. The early leader ends at 0.405, and lr 0.0004 never learned (0.947). The ranking after 1 epoch was almost backwards.

A cheaper, approximate evaluation of a configuration is called a **low-fidelity** evaluation, and the knob that sets its cost is the **resource** or **fidelity**: training epochs or iterations, the size of the training subset, the number of features, image resolution. The Hyperband paper frames tuning as allocating "a predefined resource like iterations, data samples, or features" to sampled configurations. A low-fidelity result is useful only to the extent that it ranks configurations the way the full-fidelity result would.

Measure that directly. Sample 60 random configurations, train each for 27 epochs, and record the loss at epochs 1, 3, 9 and 27. Compare rankings with the **Spearman rank correlation**: the ordinary correlation between the ranks of two lists, 1 for identical orderings, 0 for unrelated ones. Rankings at epoch 1 correlate 0.544 with the final ranking, at epoch 3 0.675, at epoch 9 0.885. And 75 percent of the 60 configurations are still above 1.0 after one epoch, so at that point most of the good ones look like most of the bad ones.

**Animation: How well an early ranking predicts the epoch-27 ranking**
1. Spearman rank correlation with the final losses. One epoch is weakly informative (0.544); nine epochs, a third of the budget, are strongly informative (0.885).
2. Keep the best third (20 of 60) at each checkpoint. How many of the 6 truly best configurations survive? 2 of 6 at epoch 1 or 3, but 5 of 6 at epoch 9. The single best configuration after 1 epoch (lr 0.226) finishes 33rd of 60.

Why do curves cross? A large learning rate makes fast early progress and then bounces around a worse loss; a small one, or strong regularization, starts slowly and ends lower. The Hyperband authors formalize the requirement: intermediate losses converge to a terminal loss, and two configurations can be told apart once their "envelopes", bands bounding the deviation of intermediate from terminal losses, stop overlapping. That happens later when envelopes are wide or when terminal losses are close, which is exactly the situation near the top of a good search space.

**Predict:** Successive halving with a minimum resource of 1 epoch keeps the best third of 60 configurations after epoch 1. Will the eventual best configuration (final loss 0.094) survive?

*Answer:* Probably not: only 2 of the true top 6 survive a cut at epoch 1, and the best-after-1-epoch configuration ends 33rd. With a minimum of 9 epochs, 5 of the top 6 survive. The choice of minimum resource decides whether early stopping saves compute or throws away the answer; lesson 15 runs Hyperband with minimum resources of 1, 3 and 9 epochs on this network.

> **warn:** Early stopping assumes a run's first few epochs are a prefix of its full run. That holds for a constant learning rate, as in our lab, but not for schedules tied to a horizon. A run with cosine decay planned over 27 epochs (see *Training deep nets in practice: init, optimizers, schedules, debugging*) still has a high learning rate at epoch 9, so its epoch-9 loss understates what it will reach. Either use schedules that do not depend on the total length, or treat each fidelity as its own run.

> **key:** Partial training is a cheap, noisy proxy for full training. Check how well it ranks configurations before relying on it: on our network the epoch-1 ranking was nearly useless and the epoch-9 ranking was good. The minimum resource is the most important setting of every multi-fidelity method.

**Quiz:** At epoch 3 the Spearman correlation with final rankings is 0.675. What does that number measure?
A. The average epoch-3 loss divided by the final loss
B. The probability that the epoch-3 leader wins
C. The fraction of configurations whose loss improves after epoch 3
D. How similar the ordering of configurations by epoch-3 loss is to their ordering by final loss

*Answer:* D. How similar the ordering of configurations by epoch-3 loss is to their ordering by final loss. Spearman's coefficient is the correlation between ranks. 1 means the epoch-3 ordering equals the final ordering exactly; 0 means no relation. It says nothing directly about loss values or about who wins.

**Quiz:** You tune image models and use 32 by 32 pixel images as the low-fidelity version of 224 by 224 training. When is this likely to mislead?
A. Never, resolution has no effect on ranking
B. When some hyperparameters only help at high resolution (say a deeper network or larger receptive field), so low-resolution runs rank them below configurations that win only at low resolution
C. Only when the learning rate is constant
D. Only when you use more than 3 epochs

*Answer:* B. When some hyperparameters only help at high resolution (say a deeper network or larger receptive field), so low-resolution runs rank them below configurations that win only at low resolution. A fidelity is useful only if it preserves the ranking. Hyperparameters whose benefit appears only at full fidelity interact with the resource itself, and early stopping on that resource will systematically discard them.

## Lesson 11: Successive halving: spend more on what looks good

Take the first 9 of lesson 10's 60 configurations and a simple plan. Train all 9 for 3 epochs. Keep the best third (3 configurations) and continue them to 9 epochs. Keep the best third of those (1 configuration) and continue it to 27 epochs, the full budget. Each round gives exponentially more training to fewer configurations. That is **successive halving** (SH); with a keep fraction of $1/3$ rather than $1/2$, "halving" is a slight misnomer, but the name stuck.

**Animation: Successive halving on 9 configurations: 3, then 9, then 27 epochs**
1. Round 0: all 9 configurations get 3 epochs (27 epochs of compute). Most losses are still near 1.0; c5 (0.837), c4 (0.856) and c9 (1.001) are the best three and survive.
2. Round 1: the 3 survivors continue to 9 epochs (6 more each, 18 epochs). c5 reaches 0.211, far ahead of c4 (0.623) and c9 (0.703). Only c5 continues.
3. Round 2: c5 trains to 27 epochs (18 more) and ends at 0.127. Total cost: 27 + 18 + 18 = 63 epochs, against 243 to train all nine fully.
4. The hidden truth, from training all 9 fully: c2 was best (0.116) but ranked 6th at epoch 3 and was eliminated. SH returned the second best, 0.011 worse, for 26 percent of the compute.

Jamieson and Talwalkar (2016) brought the algorithm to hyperparameter tuning from Karnin et al.'s (2013) work on best-arm identification: "uniformly allocate the budget to a set of arms for a predefined amount of iterations, evaluate their performance, throw out the worst half, and repeat until just one arm remains". An **arm** is a configuration and pulling it means training it a bit more, the vocabulary of multi-armed bandits. Their contribution was an analysis for the **non-stochastic** setting: a configuration's loss is not a noisy sample around a fixed mean but a sequence that converges to a final value, with no assumption on how fast.

$$
n_i = \Big\lfloor \frac{n}{\eta^{i}} \Big\rfloor, \qquad r_i = r_0\,\eta^{i}, \qquad n_i\, r_i \approx n\, r_0 \;\text{ for every round } i
$$
*Round i keeps n_i configurations at resource r_i. Each round costs about the same, so the total is about the per-round cost times the number of rounds, floor(log_eta n) + 1.*

The equal cost per round is the design's core. Rounds with many configurations get little resource each; rounds with few get a lot; and the best candidates receive almost all of the compute in the end. In our example each round could have used 27 epochs if every round restarted from scratch (9 x 3, 3 x 9, 1 x 27). With checkpoints, a survivor resumes where it stopped, so the later rounds cost only the extra epochs: 18 and 18.

Why can it work at all? If a configuration is truly bad, its losses are worse than the good ones' after some amount of training, and once they are, eliminating it is safe. The analysis bounds the budget SH needs in terms of how fast intermediate losses approach final ones and how far apart the final losses are. When the gap is small or convergence slow, as for c2 against c5, early rounds make mistakes, and nothing ever brings an eliminated configuration back.

**Predict:** A colleague runs SH with 27 configurations, eta = 3, a minimum of 1 epoch and a maximum of 27, resuming from checkpoints. How many epochs does one run cost, and how many configurations are fully trained?

*Answer:* Rounds: 27 x 1, then 9 more configurations from 1 to 3 epochs (18), then 3 from 3 to 9 (18), then 1 from 9 to 27 (18). Total 27 + 18 + 18 + 18 = 81 epochs, the cost of only 3 full trainings, and just 1 configuration is fully trained. Lesson 10 found that 1 epoch is a weak signal on this network, so this cheap run is likely to discard the eventual winner in round 0.

SH has one awkward input: $n$, the number of starting configurations, for a given budget. Start too many and each gets too little training to be judged fairly; start too few and you are close to plain random search. Lesson 12's Hyperband addresses exactly this.

> **warn:** Elimination is irreversible. A configuration that starts slowly, like c2 here, is gone after round 0 even if it would have won. If you suspect slow starters matter, raise the minimum resource or use Hyperband's less aggressive brackets.

> **key:** Successive halving trains many configurations briefly, keeps the best 1/eta, multiplies their resource by eta and repeats, so every round costs about the same and the survivors get most of the compute. It wins when early rankings are trustworthy and loses slow starters when they are not.

**Quiz:** In successive halving with eta = 3, round 0 trains 81 configurations for 1 epoch each, restarting every round from scratch. What does round 2 cost?
A. 9 configurations x 9 epochs = 81 epochs
B. 27 configurations x 3 epochs = 81 epochs
C. 3 configurations x 27 epochs = 81 epochs
D. 9 configurations x 3 epochs = 27 epochs

*Answer:* A. 9 configurations x 9 epochs = 81 epochs. Round i keeps 81 / 3^i configurations at 3^i epochs: round 1 is 27 x 3, round 2 is 9 x 9 = 81 epochs. Every round costs the same 81 epochs; resuming from checkpoints would make round 2 cost 9 x 6 = 54.

**Quiz:** Why does successive halving give each round roughly the same total budget?
A. Because all configurations are trained for the full budget
B. Because the budget is split evenly among all configurations ever started
C. Because eta must be 2
D. Because the number of configurations falls by eta while the resource per configuration rises by eta, so their product stays constant

*Answer:* D. Because the number of configurations falls by eta while the resource per configuration rises by eta, so their product stays constant. n_i = n / eta^i and r_i = r_0 eta^i, so n_i r_i = n r_0 in every round. That geometric trade is what lets the final survivor receive a large share of the compute.

## Lesson 12: Hyperband: hedging over how aggressively to stop

Successive halving (lesson 11) needs one decision up front: how many configurations $n$ to start with. With a fixed budget $B$, a large $n$ means each gets little training at first (aggressive early stopping), and a small $n$ means each gets a fair amount. Li, Jamieson, DeSalvo, Rostamizadeh and Talwalkar call this the "n versus B/n" problem, and it has no universal answer: it depends on how early the learning curves reveal quality, which you do not know in advance. **Hyperband** sidesteps the choice by running successive halving several times with different $n$, from most to least aggressive.

Hyperband has two inputs. $R$ is the maximum resource one configuration can receive, in units of the minimum useful resource (one epoch, say), so it is the ratio of maximum to minimum. $\eta$ is the elimination factor, default 3: each round keeps the best $1/\eta$. It computes $s_{\max} = \lfloor \log_\eta R \rfloor$ and a per-bracket budget $B = (s_{\max} + 1) R$, then runs one **bracket** of successive halving for each $s$ from $s_{\max}$ down to 0.

$$
n = \Big\lceil \frac{B}{R}\,\frac{\eta^{s}}{s+1} \Big\rceil, \quad r = R\,\eta^{-s}, \qquad \text{round } i = 0,\dots,s:\; n_i = \lfloor n\,\eta^{-i} \rfloor,\; r_i = r\,\eta^{i}
$$
*Algorithm 1 of the Hyperband paper. Bracket s starts n configurations at resource r and keeps the best n_i / eta after each round.*

**Animation: Hyperband's brackets for R = 81, eta = 3 (from Algorithm 1)**
1. Configurations n_i per round, from Algorithm 1. Bracket s = 4 narrows 81, 27, 9, 3, 1; s = 0 trains just 5, all for 81 epochs. The paper's Table 1 prints 27, 9 and 6 starters for s = 3, 2 and 1, fewer than its own formula gives.
2. Resource per configuration r_i in each round (epochs). Every bracket ends at r = 81, so every bracket produces at least one fully trained configuration; they differ only in how much early screening precedes it.

Read the table by column. The most aggressive bracket, $s = 4$, bets that one epoch already separates good from bad. The least aggressive, $s = 0$, is plain random search with full training: "this bracket simply performs classical random search". The brackets in between hedge. Each uses roughly the same total resource $B$ (if partial runs are restarted rather than resumed), so a full pass of Hyperband costs about $s_{\max} + 1$ times one run of successive halving. The authors recommend repeating it indefinitely.

Does the hedge work? On the paper's LeNet example on MNIST ($R = 81$ epochs, 70 repetitions), neither extreme bracket was best; the best single bracket was $s = 3$, and Hyperband did "nearly as well as the optimal bracket" while beating random search. Across their deep learning and kernel benchmarks they report that Hyperband "can provide over an order-of-magnitude speedup over our competitor set", which included Bayesian optimization methods.

**Animation: The lab's brackets: R = 27 epochs, eta = 3 (configurations x epochs)**
1. s_max = 3 and B = 4 x 27 = 108. Bracket s = 3 starts 27 configurations at 1 epoch; s = 2 starts 12 at 3 epochs; s = 1 starts 6 at 9; s = 0 trains 4 for all 27.
2. With checkpoints a promoted run continues instead of restarting, so the brackets cost 81, 78, 90 and 108 epochs: 357 per pass, against 423 with restarts. The lab's 837 epochs buy 2.3 passes and 137 configurations (random search: 31).

**Predict:** Hyperband's two knobs are $R$ and $\eta$. If you raise $\eta$ from 3 to 4 with $R = 81$, what happens to the number of brackets and to how much each round keeps?

*Answer:* $s_{\max} = \lfloor \log_4 81 \rfloor = 3$, so there are 4 brackets instead of 5, and each round keeps only the best quarter instead of the best third: fewer, more aggressive rounds. The paper stresses that results "are not very sensitive to the choice of" $\eta$; its theory suggests $\eta = e \approx 2.718$, and in practice they pick $\eta$ to get about 5 brackets. The minimum resource matters far more, as lesson 15's lab shows.

> **warn:** Hyperband inherits successive halving's assumption that a short run says something about a long one; its hedge only limits the damage when that assumption fails. And it samples configurations at random: it never learns which regions of the space are good. BOHB (lesson 13) fixes the second limitation.

> **key:** Hyperband runs successive halving in several brackets, from many configurations with little training each to a few with full training (plain random search). It costs about s_max + 1 times one bracket and protects you from betting on the wrong level of early stopping.

**Quiz:** With R = 27 and eta = 3, how many configurations does Hyperband's bracket s = 2 start, and at what resource?
A. 4 configurations at 27 epochs
B. 27 configurations at 1 epoch
C. 12 configurations at 3 epochs
D. 6 configurations at 9 epochs

*Answer:* C. 12 configurations at 3 epochs. s_max = 3, so B = 4 x 27 = 108. For s = 2: n = ceil((108/27) x 9/3) = ceil(12) = 12 and r = 27 / 9 = 3 epochs. Its rounds are 12 x 3, 4 x 9, 1 x 27.

**Quiz:** Why does Hyperband include the bracket s = 0, which is just random search with full training?
A. Because random search is always the best bracket
B. To cover the case where early results are misleading, so that aggressive early stopping would discard the best configurations
C. To estimate the noise level
D. Because the formula for n breaks for s greater than 0

*Answer:* B. To cover the case where early results are misleading, so that aggressive early stopping would discard the best configurations. If learning curves cross late, every aggressive bracket can drop the eventual winner after a few epochs. The s = 0 bracket guarantees that some configurations get full training regardless, which is the hedge.

## Lesson 13: Asynchronous halving and model-based Hyperband: ASHA and BOHB

Run successive halving on 3 workers with 9 configurations, rungs at 1, 3 and 9 units of training, keeping the best third. The first rung is busy: 9 short jobs. The second has 3 jobs. The last has 1 job of 6 more units, and two workers sit idle while it runs. Worse, nothing in round two can start until the slowest round-one job finishes. Li, Jamieson, Rostamizadeh and colleagues designed **ASHA** (asynchronous successive halving) for this: "promote configurations to the next rung whenever possible instead of waiting for a rung to complete".

A **rung** is one level of training resource. ASHA's whole scheduler is one rule, run whenever a worker is free. Look at the rungs from the top down; in each, take the best $1/\eta$ of the configurations that have finished it so far; if one of those has not been promoted yet, promote it (continue its training to the next rung). If nothing is promotable anywhere, start a fresh random configuration in the bottom rung. There is no fixed $n$: the bottom rung simply grows for as long as the budget lasts.

**Animation: Successive halving on 3 workers: synchronous versus ASHA**
1. Synchronous successive halving, n = 9, eta = 3, rungs at 1, 3 and 9 units, resumed from checkpoints. Simulated: each configuration gets one random loss, ranked the same at every rung. From time 5 to 11 two workers idle while c8 finishes.
2. ASHA with the same workers and the same simulated losses. Nobody waits: free workers either promote or start new configurations. By time 11 it has started 13 configurations and fully trained one (c5 at time 10); c8, promoted at time 7, finishes at 13.
3. The cost of not waiting: at time 1 only c1 to c3 had finished rung 0, so c3 was the best third and got promoted. In hindsight c3 is not in the top third of the 13 configurations. The ASHA paper calls these incorrect promotions.

How many mistakes does asynchrony cost? The ASHA paper argues that in the first rung with $n$ configurations the number of mispromoted ones is roughly $\sqrt{n}$, by analogy with how fast an empirical distribution converges to the true one, so the mispromoted fraction vanishes as $n$ grows. The payoff is latency. In their example with 9 machines, ASHA returns a fully trained configuration in $13/9$ of the time to train one model, and "when training is iterative, ASHA can return an answer in time(R)" by checkpointing and resuming.

In the paper's experiments on CIFAR-10 with 25 workers, ASHA evaluated over 1,000 configurations in just over 40 minutes and found a good one (error below 0.21) in about the time needed to train a single model. It is also what most libraries ship: Optuna's `SuccessiveHalvingPruner` is documented as an implementation of asynchronous successive halving, with `reduction_factor=4` as its default $\eta$, and Ray Tune's `ASHAScheduler` is an alias of its `AsyncHyperBandScheduler`.

Hyperband and ASHA still sample configurations blindly. **BOHB**, by Falkner, Klein and Hutter, keeps Hyperband's budgets and successive halving but "replaces the random selection of configurations at the beginning of each HB iteration by a model-based search". The model is TPE-like (lesson 9) with one multidimensional density instead of one per hyperparameter, "to better handle interaction effects". It is fitted at the largest budget with enough data: at least $N_{\min} + 2$ results, where $N_{\min} = d + 1$ for $d$ hyperparameters.

Three details make BOHB robust. A fraction $\rho$ of configurations is still drawn uniformly at random, so BOHB keeps Hyperband's guarantees: in the worst case, when low budgets mislead, it is at most a constant factor slower than random search. Candidates are drawn from the good density with bandwidths multiplied by a factor to encourage exploration. And because the model always uses the *largest* budget with enough observations, wrong conclusions from short runs are eventually overridden. The authors report it is quite insensitive to its own settings.

> **tip:** The BOHB paper's headline figure, for six hyperparameters of a neural network, shows the pattern that motivates combining methods: Hyperband is fast early but plateaus near random search; Bayesian optimization starts slowly, like random search, but converges further; BOHB starts fast and keeps improving. In their words it "often finds good solutions over an order of magnitude faster than Bayesian optimization" and converges "orders of magnitudes faster than Hyperband".

> **warn:** Asynchronous promotion and model-based sampling both trust short runs. If early losses rank configurations differently from final losses, ASHA promotes the wrong ones quickly and BOHB fits its model to misleading data until enough full-budget results arrive. Choosing the minimum resource is the decision that matters most, as the BOHB authors stress: an evaluation at the smallest budget should already contain some information about quality at larger budgets.

> **key:** ASHA removes successive halving's synchronization: promote whenever the top 1/eta of a rung has an unpromoted member, otherwise start a new configuration. BOHB replaces Hyperband's random sampling with a TPE-style model fitted on the largest budget with enough data, keeping a random fraction for safety.

**Quiz:** An ASHA worker becomes free. Rung 1 has 6 finished configurations, and its best 2 are already promoted; rung 0 has 30 finished, 9 already promoted (all still among its best 10). With eta = 3, what does the worker do?
A. Starts a new configuration in rung 0
B. Waits for rung 1 to fill up
C. Checks rung 1 first: its top 2 (6/3) are both promoted, so it checks rung 0, whose top 10 include an unpromoted one, and promotes that
D. Promotes the worst configuration of rung 1

*Answer:* C. Checks rung 1 first: its top 2 (6/3) are both promoted, so it checks rung 0, whose top 10 include an unpromoted one, and promotes that. ASHA scans rungs from the top down. Rung 1's best third (2 configurations) is already promoted, so nothing to do there. Rung 0's best third is 10 configurations, only 9 promoted, so one remains and it is promoted to rung 1. A new configuration starts only if no rung has a promotable member.

**Quiz:** Early in a BOHB run, no budget has N_min + 2 results yet. How does BOHB choose configurations?
A. It samples uniformly at random, exactly like Hyperband
B. It uses a GP instead
C. It reuses the best configuration from the previous bracket
D. It waits until enough results exist

*Answer:* A. It samples uniformly at random, exactly like Hyperband. Algorithm 2 of the BOHB paper returns a random configuration whenever no budget has enough observations to fit the densities. The model takes over only once at least d + 3 results exist at some budget, and even then a fraction rho of proposals stays random.

## Lesson 14: Population-based training: tune while you train

Every method so far picks a configuration and then trains with it, fixed, to the end. Population-based training (PBT), from Jaderberg and colleagues at DeepMind, starts a population of runs with random hyperparameters and lets them learn from each other *during* training. Their toy example: maximize $Q(\theta) = 1.2 - (\theta_0^2 + \theta_1^2)$, but you may only climb a surrogate $\hat Q(\theta \mid h) = 1.2 - (h_0\theta_0^2 + h_1\theta_1^2)$ whose weights $h$ are the hyperparameters. Two workers start at $\theta = (0.9, 0.9)$, one with $h = (1, 0)$, one with $h = (0, 1)$.

With fixed hyperparameters each worker shrinks only one coordinate, and both get stuck at $Q = 1.2 - 0.81 = 0.39$; the paper reports this as about 0.4. With PBT, every 4 steps the weaker worker copies the stronger one's $\theta$ and $h$ and then perturbs $h$. In our reproduction (gradient step 0.05, 40 steps, Gaussian perturbation with standard deviation 0.1, all our choices since the paper does not list them) the PBT workers reach $Q = 0.94$, and 0.96 on average over 100 random seeds. The perturbed $h$ drifts toward weighting both coordinates.

**Animation: PBT toy: best Q over time, fixed hyperparameters versus PBT**
1. Both approaches climb at first. Fixed h = (1, 0) and h = (0, 1) each shrink one coordinate only, so their best Q flattens toward 0.39.
2. PBT (seed 0): copy plus perturbation gives the copied worker h = (0.01, 0.99), then (0.02, 1.03), then (0.21, 1.09): weight on both coordinates, so both shrink. Best Q reaches 0.94 by step 40.

The general algorithm (Algorithm 1 of the paper) runs each population member asynchronously: `step` trains for a while with its hyperparameters $h$, `eval` measures it, and when it is `ready` (enough steps since its last change) it calls `exploit` and `explore`. **Exploit** decides whether to abandon its own weights and hyperparameters for a better member's. **Explore** proposes new hyperparameters for the copied weights. The paper stresses that this needs no central coordinator, only shared access to each member's performance, weights and hyperparameters.

The paper tried two exploit rules. **T-test selection** compares the member with one randomly chosen other using Welch's t-test (a t-test that allows the two groups different variances) on their last 10 results and copies if the other is significantly better. **Truncation selection** ranks everyone; a member in the bottom 20 percent copies a random member of the top 20 percent. For explore, **perturb** multiplies each hyperparameter by 1.2 or 0.8 at random, and **resample** draws a fresh value from the original prior with some probability. Ray Tune's `PopulationBasedTraining` defaults to `quantile_fraction=0.25`, `resample_probability=0.25` and perturbation factors (1.2, 0.8).

**Animation: Lineage of the winning member of a PBT run on the lab network**
1. 31 members, ready every 3 epochs. Hyperparameters in force in each 3-epoch block, including blocks inherited from copied members: learning rate 0.0063, then 0.0076 from epoch 9, 0.0014 from epoch 12, 0.0011 from epoch 21. A decay nobody specified.
2. Validation loss along the lineage: 0.874 after 3 epochs, 0.128 at 9, then about 0.096 once the learning rate dropped. The final model scored 0.096 on validation and 0.096 on the test set. Width (192) never changes: copied weights fix the architecture.

The same pattern appears at scale. On DeepMind Lab, a suite of 3D game-like tasks, with UNREAL reinforcement learning agents and a population of 40, PBT raised average performance from 93 to 106 percent of human, against a strong random-search baseline with the same number of workers. On WMT English to German translation with a small Transformer (reduced batch size, so not state of the art), BLEU (a translation quality score) rose from 23.71 to 24.23 on the validation set and from 22.30 to 22.65 on test, and PBT found a learning rate schedule that "remarkably resembles" the hand-tuned one.

Why does it work? Three reasons, visible above. The budget is just the population size times one training run, with no restarts. Hyperparameters can follow a **schedule**, which a fixed configuration cannot. And copying weights is selection on trained models, so lucky seeds and good early decisions spread through the population. The output is therefore not a configuration but a model plus a **lineage** of hyperparameters; to reproduce it you replay that schedule.

**Predict:** PBT selects on current validation loss every 3 epochs. Using lesson 10's learning curves, what kind of member does this risk favoring early on?

*Answer:* Fast starters. After 1 to 3 epochs, a high learning rate looked best on our network but finished far worse; truncation selection at that moment would have copied such members over slow starters that would have won. Two things soften this: the `ready` interval (longer intervals let slow starters catch up) and explore, which keeps mutating the copies, including turning a high learning rate down. Still, PBT optimizes greedily over short horizons.

> **warn:** PBT can only change hyperparameters that make sense mid-run. Learning rate, weight decay, dropout and augmentation strength are fine. Width, depth or tokenizer cannot change, because exploit copies weights and the copy must fit the architecture: in the lab run, the surviving widths were whatever members happened to start with.

> **key:** PBT trains a population once, periodically lets weak members copy the weights and hyperparameters of strong ones (exploit) and perturbs the copies (explore). It finds hyperparameter schedules at the cost of one training run per member, and its result is a model with a lineage, not a single configuration.

**Quiz:** A PBT population of 40 uses truncation selection as in the paper. At a ready point, how many members copy someone, and from where?
A. The bottom 20 copy the top 20
B. Only the worst member copies the best
C. All 40 copy the single best member
D. The bottom 8 (20 percent) each copy a random member of the top 8

*Answer:* D. The bottom 8 (20 percent) each copy a random member of the top 8. Truncation selection ranks the population; members in the bottom 20 percent (8 of 40) copy the weights and hyperparameters of a member sampled uniformly from the top 20 percent, then explore perturbs the copy. Ray Tune's default fraction is 25 percent.

**Quiz:** Why can PBT discover a learning-rate schedule while Bayesian optimization over the same search space cannot?
A. Because PBT uses a better surrogate model
B. Because a PBT member's hyperparameters change during training through exploit and explore, so its lineage is a sequence of values, while BO evaluates one fixed value per trial
C. Because BO cannot tune learning rates
D. Because PBT uses more compute per trial

*Answer:* B. Because a PBT member's hyperparameters change during training through exploit and explore, so its lineage is a sequence of values, while BO evaluates one fixed value per trial. BO's search space here contains constant learning rates only. PBT changes the hyperparameters of a running model each time it exploits and explores, so the hyperparameters a model actually experiences over time form a schedule. BO can tune a schedule only if you parameterize it, such as with a decay rate.

## Lesson 15: Lab: six tuners, one budget, one small network

Time to compare the methods on real training runs rather than the toy. The network is lesson 10's: a NumPy two-hidden-layer ReLU network trained with AdamW at a constant learning rate on three-class spirals, with learning rate, weight decay and width to tune. Full training is 27 epochs. Every tuner gets the same budget, **837 epochs**, the cost of 31 full training runs, and is repeated 10 times with different random seeds. A tuner's result is the model it picks; we report that model's validation loss and its loss on a separate test set of 3,000 points.

The contestants, all written in NumPy for this lab. **Random search**: 31 configurations, fully trained. **GP-BO**: 5 random configurations, then expected improvement with an ARD Matern 5/2 kernel whose length scales and noise are chosen by marginal likelihood (best of 300 random settings), maximized over 2,000 random candidates plus 500 near the best. **TPE**: 10 random, then independent Parzen densities, 24 candidates, the best `ceil(0.1 n)` trials as good. **Hyperband**: $R = 27$, $\eta = 3$, runs resumed from checkpoints, with minimum resource 1, 3 or 9 epochs. **BOHB**: Hyperband (minimum 1) with TPE-style sampling, a third of samples random. **PBT**: 31 members, ready every 3 epochs, bottom quarter copies top quarter, perturb by 0.8 or 1.2, resample with probability 0.25.

```
def hyperband(rng, R=27, eta=3, budget=837):
    used, best = 0, (float("inf"), None)
    smax = int(math.log(R, eta) + 1e-9)          # 3 brackets after s = 0
    B = (smax + 1) * R
    while True:                                  # repeat passes until budget
        for s in range(smax, -1, -1):
            n = math.ceil(B / R * eta**s / (s + 1))
            runs = [Run(**decode(rng.random(3)), seed=int(rng.integers(1e9)))
                    for _ in range(n)]
            for i in range(s + 1):
                r_i = round(R * eta**(i - s))   # epochs for this round
                scored = []
                for run in runs:
                    if used + r_i - run.epochs > budget:
                        return best
                    used += r_i - run.epochs     # resume, do not restart
                    run.train(r_i - run.epochs)
                    scored.append((run.val(), run))
                    if r_i == R:
                        best = min(best, (run.val(), run), key=lambda t: t[0])
                scored.sort(key=lambda t: t[0])
                keep = math.floor(n * eta**-i) // eta
                runs = [run for _, run in scored[:keep]]

# seed 0: best val 0.1019, test 0.0976; 837 epochs used,
# 137 configurations sampled, 17 trained for all 27 epochs
```
*The lab's Hyperband, slightly condensed (the BOHB variant replaces the random draw with a TPE proposal). With a minimum resource of 1 epoch one pass costs 357 epochs, so the budget buys about 2.3 passes.*

**Animation: Best validation loss found so far, by epochs spent (median of 10 runs)**
1. After 108 epochs (4 full trainings' worth). Random, GP-BO and TPE share their first random draws, so they tie at 0.132. Hyperband with a 9-epoch minimum already reaches 0.118; with a 1-epoch minimum it has fully trained just one configuration (0.165).
2. After 216 epochs. GP-BO's model starts to pay (0.114); TPE is still in its 10 random startup trials (0.118). Hyperband with a 1-epoch minimum is stuck at 0.151: its first rungs rank configurations almost at random (lesson 10).
3. After 432 epochs: Hyperband with 9-epoch minimum leads (0.106), ahead of GP-BO (0.109) and TPE (0.110).
4. Full budget, 837 epochs: GP-BO 0.104, Hyperband (9-epoch minimum) 0.105, TPE 0.106, random 0.113, BOHB 0.113, Hyperband (1-epoch minimum) 0.114. A model or a well-chosen minimum resource helps; a bad minimum resource hurts more than a model helps.

The anytime picture follows lesson 10 directly. With a 1-epoch minimum, Hyperband's aggressive brackets rank configurations by a signal that correlates only 0.54 with the final ranking, and its first fully trained configuration appears only after 81 epochs. With a 9-epoch minimum (correlation 0.89), it screens reliably and becomes the best method early. BOHB inherits the 1-epoch problem: its model is fitted to the largest budget with enough results, which early on means the misleading short runs.

**Animation: Test loss of the model each tuner picked (mean of 10 runs)**
1. Bootstrap 95 percent intervals: random 0.110 to 0.120, GP-BO 0.102 to 0.113, TPE 0.101 to 0.113, Hyperband min 9 0.102 to 0.110, PBT 0.096 to 0.100. PBT is best (0.098) and most consistent (standard deviation 0.003).

How much of this is real? Train one configuration (learning rate 0.01, weight decay 0.001, width 64) with 10 different seeds and its validation loss ranges from 0.114 to 0.172, a standard deviation of 0.020. That seed noise is bigger than most gaps between tuners. With 10 repetitions only two conclusions are solid: PBT beat everything, and random search finished at or near the bottom. GP-BO, TPE and Hyperband with a 9-epoch minimum are within noise of each other.

**Predict:** Why might PBT win so clearly on this problem, given everything else was tuned over constant learning rates?

*Answer:* Two reasons, from lesson 14. PBT's lineages follow schedules: the winning run in lesson 14 dropped its learning rate from 0.0063 to 0.0011, which a constant-learning-rate configuration cannot do. And copying weights selects on trained models, so lucky seeds propagate instead of being thrown away. A fair follow-up would give the other tuners a decay schedule to tune; we did not run that, so part of PBT's lead may be the schedule rather than the search.

> **warn:** Read this lab as an illustration of mechanisms, not a ranking of methods. It has three hyperparameters, cheap trials, one dataset and 10 repetitions, and the BO and TPE here are short NumPy versions, not BoTorch, Optuna or Vizier. Published comparisons (Snoek et al., Hyperband, BOHB, ASHA) run many more problems and repetitions, and even they disagree depending on the regime.

> **key:** On this network: a model-based tuner beat random search by less than half of one seed's standard deviation; the minimum resource decided whether Hyperband was the best or the worst early performer; and PBT, which could follow a schedule and select trained models, came out ahead.

**Quiz:** Hyperband with a 1-epoch minimum resource had the worst early results in the lab. Which explanation fits the evidence from lesson 10?
A. One epoch ranks configurations poorly (Spearman 0.54 with the final ranking), so the aggressive brackets discard good configurations, and few runs reach full training early
B. The checkpointing code was wrong
C. Eta = 3 is too small for 27 epochs
D. Hyperband is always worse than random search

*Answer:* A. One epoch ranks configurations poorly (Spearman 0.54 with the final ranking), so the aggressive brackets discard good configurations, and few runs reach full training early. Lesson 10 measured weak rank agreement after one epoch and found the true top configurations mostly eliminated by a cut there. Raising the minimum to 9 epochs (correlation 0.89) turned the same algorithm into the best early performer.

**Quiz:** GP-BO's mean test loss was 0.1075 and TPE's 0.1065, over 10 runs each, while one configuration's seed-to-seed standard deviation is about 0.02. What can you conclude?
A. Both are worse than random search
B. TPE is better than GP-BO on this problem
C. GP-BO is better because its validation loss was lower
D. The difference is well within noise; this experiment cannot rank them

*Answer:* D. The difference is well within noise; this experiment cannot rank them. The gap, 0.001, is tiny next to run-to-run variation, and the bootstrap intervals (0.102 to 0.113 and 0.101 to 0.113) overlap almost completely. Ranking them would need many more repetitions or problems.

## Lesson 16: Choosing a tuner, and not fooling yourself with the result

In lesson 10's sweep of 60 random configurations, the best one scored a validation loss of 0.094 (learning rate 0.0034, weight decay 0.00012, width 120). Retrain exactly that configuration with 5 fresh seeds and the validation losses are 0.150, 0.112, 0.097, 0.106 and 0.104: a mean of 0.114. The runner-up, at 0.104, averages 0.124 on retraining. The best score of a search is the maximum of many noisy measurements, so part of what made it the best was luck. This is the **winner's curse**.

**Animation: Top 3 of 60 configurations: sweep score versus 5 fresh retrainings**
1. The scores that made them the top three in the sweep: 0.094, 0.104 and 0.116.
2. Mean validation loss over 5 new seeds: 0.114, 0.124 and 0.124. All three got worse, the winner by 0.019, about one seed's standard deviation. Their order also changed: the gap between second and third vanished.

For tuning, three habits follow. Rerun the best few configurations with several seeds before declaring a winner, since one seed's standard deviation (0.02 on our network) can exceed the gaps you are trying to measure. Report the mean of the reruns, not the search's best score. And measure the final choice once on a test set the tuner never saw; the tuning playbook suggests checking the test set only after exploration concludes.

Now the choice of tuner. The methods differ in which resource they spend and which assumption they need, so the right one depends on the regime rather than on a ranking. Four questions decide most cases. How many trials can run at once, and how many rounds in sequence? Are trials expensive enough that a model's overhead is negligible? Does a short run rank configurations well, and can runs be paused and resumed? Are the hyperparameters continuous and few, or categorical, conditional and many?

**Animation: A rough decision guide (start at the top)**
1. Many trials in parallel and few rounds, or still exploring the space? Quasi-random search: non-adaptive, reproducible, easy to analyze (lesson 2). The playbook finds it hard to beat with 2x its budget when parallelism is high.
2. Iterative training where a short run ranks configurations well (check the rank correlation, lesson 10)? Add early stopping: ASHA for parallel workers, Hyperband to hedge the minimum resource, BOHB to add a model (lessons 11 to 13).
3. Few, continuous hyperparameters and trials that run mostly in sequence? GP-based Bayesian optimization with EI or a similar acquisition (lessons 3 to 8). Many categorical or conditional ones? TPE (lesson 9).
4. Hyperparameters that should change during training (learning rate, regularization, augmentation) and a population that can run concurrently? PBT (lesson 14). It finds schedules but returns a lineage, not a configuration.

The branches combine rather than exclude. Optuna pairs a sampler (TPE by default) with a pruner; its default pruner is a median-stopping rule, and its `SuccessiveHalvingPruner` and `HyperbandPruner`, set explicitly, stop weak trials early, which is the model-plus-early-stopping recipe of BOHB. Ray Tune provides `ASHAScheduler` and `PopulationBasedTraining` as schedulers alongside search algorithms. Open-Source Vizier, which the playbook recommends, implements quasi-random search and Bayesian optimization. Optuna also ships a GP sampler, [GPSampler](https://optuna.readthedocs.io/en/stable/reference/samplers/generated/optuna.samplers.GPSampler.html), with the Matern 5/2 ARD kernel of lesson 5 fitted by marginal likelihood with a prior on its settings. BoTorch, from Balandat and colleagues, builds Monte Carlo acquisition functions, including the fantasy-based handling of pending trials of lesson 8.

Whatever the tool, the search space matters more than the algorithm. A search over the wrong ranges finds the best of bad options, which is why the playbook explores with quasi-random search first and watches for best points on a boundary. Log-scale the multiplicative hyperparameters, fix what is not being studied, and re-tune nuisance hyperparameters such as the learning rate whenever the model changes, the discipline from *Training deep nets in practice: init, optimizers, schedules, debugging*.

> **warn:** A tuning curve that keeps improving can mean you are fitting the validation set rather than finding better models. If hundreds of trials separate the leaders by less than one seed's standard deviation, stop tuning and rerun the leaders with more seeds instead.

> **key:** Pick the tuner by regime: quasi-random for wide parallel exploration, GP-BO for few continuous hyperparameters and sequential trials, TPE for awkward spaces, ASHA or Hyperband when short runs rank well, PBT for schedules. Then rerun the winners with fresh seeds and test once.

**Quiz:** You have 64 GPUs for one day; each training run takes 6 hours and cannot be checkpointed usefully. Which approach fits best?
A. PBT with a population of 2
B. GP Bayesian optimization proposing one trial at a time
C. Quasi-random search over a well-chosen space, about 256 trials in 4 waves of 64
D. Successive halving with a 1-hour minimum resource

*Answer:* C. Quasi-random search over a well-chosen space, about 256 trials in 4 waves of 64. Only about 4 sequential rounds are possible, so an adaptive method gets few chances to use its results, which is the playbook's high-parallelism case for quasi-random search. Early stopping needs resumable, informative partial runs, and a population of 2 wastes 62 GPUs.

**Quiz:** Your search's best trial scored 0.094. What is the most honest number to report for that configuration?
A. 0.094, since it was measured
B. The mean over several fresh retrainings of that configuration, and the test loss of the final model
C. The average over all trials of the search
D. The best score minus one standard deviation

*Answer:* B. The mean over several fresh retrainings of that configuration, and the test loss of the final model. The search's best is selected for luck and is biased low: on our network the 0.094 configuration averaged 0.114 on 5 fresh seeds. Rerunning gives an unbiased estimate of the configuration, and a single test-set evaluation checks the final model.

## Sources

- [Rasmussen and Williams: Gaussian Processes for Machine Learning, ch. 2 (regression)](http://gaussianprocess.org/gpml/chapters/RW2.pdf)
- [Rasmussen and Williams: GPML ch. 4 (covariance functions, Matern)](http://gaussianprocess.org/gpml/chapters/RW4.pdf)
- [Rasmussen and Williams: GPML ch. 5 (marginal likelihood, model selection)](http://gaussianprocess.org/gpml/chapters/RW5.pdf)
- [Snoek, Larochelle, Adams: Practical Bayesian Optimization of Machine Learning Algorithms](https://arxiv.org/abs/1206.2944)
- [Frazier: A Tutorial on Bayesian Optimization](https://arxiv.org/abs/1807.02811)
- [Srinivas et al.: Gaussian Process Optimization in the Bandit Setting (GP-UCB)](https://arxiv.org/abs/0912.3995)
- [Kandasamy et al.: Asynchronous Parallel Bayesian Optimisation via Thompson Sampling](https://arxiv.org/abs/1705.09236)
- [Bergstra, Bardenet, Bengio, Kegl: Algorithms for Hyper-Parameter Optimization (TPE, NeurIPS 2011)](https://papers.nips.cc/paper_files/paper/2011/hash/86e8f7ab32cfd12577bc2619bc635690-Abstract.html)
- [Watanabe: Tree-Structured Parzen Estimator: Understanding Its Algorithm Components](https://arxiv.org/abs/2304.11127)
- [Bergstra and Bengio: Random Search for Hyper-Parameter Optimization (JMLR 2012)](https://www.jmlr.org/papers/v13/bergstra12a.html)
- [Bousquet et al.: Critical Hyper-Parameters: No Random, No Cry](https://arxiv.org/abs/1706.03200)
- [Google Research: Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook)
- [Jamieson and Talwalkar: Non-stochastic Best Arm Identification and Hyperparameter Optimization](https://arxiv.org/abs/1502.07943)
- [Li et al.: Hyperband: A Novel Bandit-Based Approach to Hyperparameter Optimization](https://arxiv.org/abs/1603.06560)
- [Li et al.: A System for Massively Parallel Hyperparameter Tuning (ASHA)](https://arxiv.org/abs/1810.05934)
- [Falkner, Klein, Hutter: BOHB: Robust and Efficient Hyperparameter Optimization at Scale](https://arxiv.org/abs/1807.01774)
- [Jaderberg et al.: Population Based Training of Neural Networks](https://arxiv.org/abs/1711.09846)
- [Akiba et al.: Optuna: A Next-generation Hyperparameter Optimization Framework](https://arxiv.org/abs/1907.10902)
- [Optuna docs: TPESampler](https://optuna.readthedocs.io/en/stable/reference/samplers/generated/optuna.samplers.TPESampler.html)
- [Optuna docs: SuccessiveHalvingPruner](https://optuna.readthedocs.io/en/stable/reference/generated/optuna.pruners.SuccessiveHalvingPruner.html)
- [Optuna source: samplers/_tpe/sampler.py (default_gamma)](https://github.com/optuna/optuna/blob/master/optuna/samplers/_tpe/sampler.py)
- [Ray Tune docs: PopulationBasedTraining](https://docs.ray.io/en/latest/tune/api/doc/ray.tune.schedulers.PopulationBasedTraining.html)
- [Ray Tune docs: ASHAScheduler](https://docs.ray.io/en/latest/tune/api/doc/ray.tune.schedulers.ASHAScheduler.html)
- [Balandat et al.: BoTorch: A Framework for Efficient Monte-Carlo Bayesian Optimization](https://arxiv.org/abs/1910.06403)
