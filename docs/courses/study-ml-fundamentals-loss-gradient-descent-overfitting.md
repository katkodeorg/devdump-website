# ML fundamentals: loss, gradient descent, overfitting

How a model learns: losses as negative log-likelihoods, gradient descent in matrix form, logistic and softmax classifiers, bias and variance, regularization, honest evaluation and a full training loop.

ML foundations · Foundation · 12 lessons · about 165 minutes · https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting

Why it matters: Losses are probabilistic, models are matrices, and training follows gradients.

Prerequisites: [Linear algebra intuition: vectors, dot products and matrices](https://devdump.katkode.com/courses/study-linear-algebra-intuition-vectors-matrices-dot-products.md), [Calculus and gradients: from slopes to backpropagation](https://devdump.katkode.com/courses/study-calculus-and-gradients.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Compute mean squared error and cross-entropy by hand and explain both as negative log-likelihoods
- Run gradient descent by hand and predict from curvature when a learning rate converges, zig-zags or diverges
- Write the matrix-form gradient and normal equations, and explain why feature scaling speeds up training
- Train logistic and softmax classifiers and read their decision boundaries and gradients
- Decompose test error into bias, variance and noise and diagnose under- and overfitting
- Choose between validation, L2, L1, early stopping and more data to reduce overfitting
- Evaluate with precision, recall, ROC AUC and cross-validation without leaking data
- Build a complete minibatch training loop with early stopping and a single test evaluation

## Lesson 1: Loss: turning "fits the data" into one number

Machine learning in its simplest form: you have examples $(x_i, y_i)$, a model with adjustable numbers called **parameters**, and you want the model's predictions $\hat y_i$ to match the targets $y_i$. Training is the search for good parameter values. To search, you first need a way to score a candidate, and that score is the **loss**: one number that is small when predictions match and large when they do not.

Take the smallest possible example, used through this whole lesson and the next. Four points:

- $x = 1, 2, 3, 4$
- $y = 2.1, 3.9, 6.2, 7.8$

The model is a line through the origin, $\hat y = w x$, with a single parameter $w$. Each candidate $w$ makes four errors $w x_i - y_i$. The **mean squared error** (MSE) squares each error, so misses in either direction count, and averages them.

$$
L(w) = \frac{1}{n}\sum_{i=1}^{n} (w x_i - y_i)^2
$$
*Mean squared error over n examples. Here n = 4.*

**Predict:** Try three guesses: $w = 1$, $w = 2$, $w = 3$. The data look like roughly $y = 2x$. Is the loss at $w = 1$ (too shallow by 1) the same as at $w = 3$ (too steep by 1)?

*Answer:* Close but not equal: $L(1) = 7.375$, $L(3) = 7.675$, and $L(2) = 0.025$. The best slope is not exactly 2, it is slightly below 2, so $w = 1$ is a tiny bit closer. Notice how the point at $x = 4$ dominates: its error is multiplied by the largest $x$, and squaring amplifies big errors.

**Animation: Squared error of each point for different slopes w**
1. w = 1: every prediction is too low. Squared errors 1.21, 3.61, 10.24, 14.44; their mean, the loss, is 7.375.
2. w = 1.5: errors shrink everywhere. The loss drops to 1.825. Large-x points still carry most of it.
3. w = 2: squared errors 0.01, 0.01, 0.04, 0.04, loss 0.025. Almost every point is fit, though not perfectly: the data are noisy.
4. w = 3: now every prediction is too high, and the far point again dominates (17.64). Loss 7.675, slightly worse than w = 1.

Expanding the square turns the loss into a parabola in $w$. Each term expands as $(w x_i - y_i)^2 = x_i^2 w^2 - 2 x_i y_i w + y_i^2$, so summing over the four points needs only three totals. With $\sum x_i^2 = 30$, $\sum x_i y_i = 59.7$ and $\sum y_i^2 = 118.9$:

$$
L(w) = \tfrac{1}{4}\left(30w^2 - 2(59.7)w + 118.9\right) = 7.5w^2 - 29.85w + 29.725
$$
*Its lowest point is at $w^*$ = 59.7 / 30 = 1.99, where $L(w^*)$ = 0.02425.*

Where does 59.7 over 30 come from? An upward-opening parabola $a w^2 + b w + c$ (with $a$ positive) is lowest where its slope $2 a w + b$ is zero, that is at $w = -b/(2a)$. Here that is $29.85 / 15 = 1.99$, the same as $\sum x_i y_i / \sum x_i^2 = 59.7 / 30$. We call this best value $w^*$, the best slope for these four points.

**Animation: The loss landscape L(w) for the four-point dataset**
1. Every candidate w is a point on this curve. Training means finding the bottom of the bowl. Drag the slider to try candidates.
2. w = 3 sits on the right wall at 7.675. The bowl is a parabola because the model is linear in w and the loss is squared.
3. The minimum is at w* = 1.99 with loss 0.024. It is not zero: no single slope passes through all four noisy points.

Why squares and not absolute values or something else? A clean answer comes from probability. If you assume each target is the prediction plus Gaussian noise, $y = wx + \epsilon$, then maximizing the likelihood of the data is the same as minimizing squared error (Goodfellow et al., section 5.5.1). The loss is the negative log-likelihood, minus constants that do not depend on $w$.

Here is what that means. The noise $\epsilon$ is a random amount drawn from a normal bell curve with mean 0 and a fixed standard deviation $\sigma$, and Goodfellow et al. is the textbook Deep Learning by Goodfellow, Bengio and Courville, this course's main reference. The likelihood is how probable the observed targets are under a given $w$; with independent noise it is a product of one bell-curve density per point, each highest when the target equals the prediction and falling off with the squared miss. Taking the log turns the product into a sum (and never moves the best $w$, since the log only ever increases), and flipping the sign gives something to minimize.

$$
-\ln \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi}\,\sigma}\, e^{-\frac{(y_i - w x_i)^2}{2\sigma^2}} = \frac{1}{2\sigma^2}\sum_{i=1}^{n} (w x_i - y_i)^2 + n\ln\left(\sqrt{2\pi}\,\sigma\right)
$$
*Negative log-likelihood under Gaussian noise: the log turns the product of bell curves into a sum of squared errors scaled by 1 over 2 sigma squared, plus a constant that does not depend on w. So the best w is the one with the smallest squared error.*

For classification the model outputs a probability $p$ for the correct class, and the same recipe (negative log-likelihood) gives the **cross-entropy** loss $-\ln p$. The recipe: the likelihood of one observed label is just the probability the model gave it, $p$, so its negative log is $-\ln p$, and averaging over examples gives the formula below. The name comes from information theory (probability course, lesson 10): the cross-entropy between a true distribution $q$ over classes and the model's predicted probabilities $p_k$ is $-\sum_k q_k \ln p_k$, and when $q$ puts all its weight on the correct class every term but one vanishes, leaving $-\ln p$. How a model turns its raw scores into class probabilities (the sigmoid for two classes, softmax for more) is the subject of lesson 5.

Some values: $p = 0.99$ costs 0.010, $p = 0.9$ costs 0.105, $p = 0.6$ costs 0.511, $p = 0.1$ costs 2.303, $p = 0.01$ costs 4.605. Confident wrong answers are punished hard, and a perfect $p = 1$ costs 0.

$$
L_{\text{CE}} = -\frac{1}{n}\sum_{i=1}^{n} \ln p_\theta(y_i \mid x_i)
$$
*Cross-entropy: the average negative log-probability the model assigns to the correct label. Theta stands for all of the model's parameters, so p theta of y given x is the probability the model gives label y for input x.*

> **key:** A loss turns "fit the data" into one number that depends on the parameters. Squared error is the negative log-likelihood under Gaussian noise; cross-entropy is the negative log-likelihood for class probabilities. Training means minimizing it.

> **warn:** The loss you minimize is computed on the **training** data, but what you actually care about is performance on new data. Lessons 6 to 9 show how these two come apart, and what to do about it.

**Quiz:** A classifier gives the correct class probability 0.9 on one example and 0.1 on another. Roughly how do their cross-entropy losses compare?
A. The 0.1 example costs about 22 times more (2.303 vs 0.105)
B. They are equal, since both are 0.4 away from 0.5
C. The 0.1 example costs exactly 9 times more
D. The 0.9 example costs more because it is more confident

*Answer:* A. The 0.1 example costs about 22 times more (2.303 vs 0.105). Cross-entropy is $-\ln p$: $-\ln 0.9 = 0.105$ and $-\ln 0.1 = 2.303$, a ratio of about 22. The log makes the cost grow without bound as the probability of the right answer goes to 0, which is exactly the confident-wrong case.

**Quiz:** In the four-point example, you double every target $y_i$ (so the data look like $y = 4x$). Where does the minimum of the MSE move?
A. It stays at 1.99
B. It moves to 2.99
C. It moves to 3.98
D. It moves to 7.96

*Answer:* C. It moves to 3.98. $w^* = \sum x_i y_i / \sum x_i^2$. Doubling every $y_i$ doubles the numerator, so $w^* = 119.4 / 30 = 3.98$. The minimum loss quadruples too, since every residual doubles before squaring.

## Lesson 2: Gradient descent: stepping downhill, and how big a step

For the four-point line we could solve for the minimum directly ($w^* = 1.99$, the same answer the linear algebra course got for these four points from the normal equations). For most models there is no closed form. A closed form is a formula you can evaluate directly, like $w^* = \sum x_i y_i / \sum x_i^2$. Logistic regression, for example, has none, and neither does a typical neural network. Logistic regression is the simplest classifier: it turns a weighted sum of the inputs into a probability with the sigmoid function (lesson 5 works through it), and setting its gradient to zero gives equations with exponentials in them that algebra cannot solve. So instead of solving, we **search**: start somewhere, look at which way the loss slopes, and take a step downhill.

From the calculus prerequisite: the derivative $dL/dw$ is the slope of the loss at the current $w$. If it is negative, increasing $w$ lowers the loss; if positive, decreasing $w$ does. **Gradient descent**, introduced in the calculus course (lesson 6), moves against the slope, scaled by a small positive number $\eta$ called the **learning rate** (the step size). With many parameters the derivative becomes the gradient vector $\nabla L$, and the same rule applies to every coordinate at once. Its entries are the partial derivatives of the loss, one per parameter, so each parameter moves against its own slope.

$$
w_{t+1} = w_t - \eta\, \frac{dL}{dw}(w_t), \qquad \frac{dL}{dw} = \frac{1}{n}\sum_i 2x_i(wx_i - y_i) = 15w - 29.85
$$
*The update rule: the next w is the current w minus eta times the slope there. For our MSE parabola 7.5w^2 - 29.85w + 29.725 the slope is 15w - 29.85, since the derivative of 7.5w^2 is 15w.*

**Animation: Four steps of gradient descent with learning rate 0.05**
1. Start at w = 0. The loss there is 29.725, the far end of the bowl.
2. The gradient at w = 0 is -29.85: strongly negative, so the loss falls if w increases.
3. Step: w = 0 - 0.05 x (-29.85) = 1.4925. One step cut the loss from 29.725 to 1.8805.
4. Step 1: the slope is gentler now (-7.4625), so the step is smaller. Gradient descent slows down automatically as it nears the bottom.
5. Steps 2 and 3: w = 1.9589 then 1.9822, loss 0.0315 then 0.0247, within 0.0005 of the minimum 0.02425.

Each step here shrinks the distance to the minimum by the same factor. The slope can be rewritten as $15w - 29.85 = 15(w - w^*)$, because $29.85 = 15 \times 1.99$. Subtract $w^*$ from both sides of the update, and the new gap is the old gap minus $15\eta$ times the old gap. Substituting the derivative into the update gives $w_{t+1} - w^{\ast} = (1 - 15\eta)(w_t - w^{\ast})$. With $\eta = 0.05$ the factor is $0.25$: each step removes 75 percent of the remaining gap. The number 15 is the second derivative (curvature) of the loss, $L''(w) = 15$. It is the derivative of the slope $15w - 29.85$: how fast the slope changes as $w$ moves, so a larger number means a more sharply bent bowl.

$$
w_t - w^* = (1 - 15\eta)^t\,(w_0 - w^*)
$$
*The error after t steps for our parabola: the starting gap multiplied by the factor 1 - 15 eta once per step. Converges when |1 - 15 eta| < 1, that is when the factor lies between minus 1 and 1, which gives 0 < eta < 2/15.*

**Predict:** What happens with $\eta = 0.12$ and with $\eta = 0.14$? Compute the factor $1 - 15\eta$ for each before revealing.

*Answer:* For $\eta = 0.12$ the factor is $-0.8$: each step **overshoots** to the other side of the minimum, but lands a bit closer, so $w$ zig-zags (3.582, 0.716, 3.009, ...) and slowly converges. For $\eta = 0.14$ the factor is $-1.1$: each overshoot lands **further** away, and the loss grows every step (29.7, 36.0, 43.5, ...). That is divergence. The threshold is $2/15 \approx 0.133$.

**Animation: w after each step, for five learning rates (start w = 0, w* = 1.99)**
1. Step 0: every run starts at w = 0. The target is w* = 1.99.
2. Step 1. Learning rate 1/15 (the inverse of the curvature) lands exactly on 1.99 in one step. Rates 0.12 and 0.14 jump past the minimum.
3. Steps 2 and 3. The small rate 0.02 creeps (factor 0.7 per step). 0.12 oscillates around 1.99. 0.14 swings wider: -0.418 then 4.639.
4. Step 6. Rate 0.05 has converged, 0.02 is still at 1.756, 0.12 is closing in slowly, and 0.14 has diverged to -1.535 with the loss growing every step.

**Animation: Loss above the minimum after t steps, as a function of learning rate**
1. After 5 steps from w = 0. Too small a rate leaves you far from the minimum, the best rate (1/15) gets there at once, and past 2/15 the loss explodes.
2. After 1 step: rates near 1/15 have already cut the excess loss sharply (0.05 takes it from 29.7 to 1.86), small rates have barely moved, and past 2/15 it has already grown.
3. After 20 steps the valley of good rates is deep, but the right side is a cliff: just past 2/15 the excess loss grows with every step.

Real models have many parameters, and the loss can curve differently along different directions. Take the smallest case, two parameters and a bowl that is steep one way and shallow the other: $L(w_1, w_2) = 7.5 w_1^2 + 0.5 w_2^2$, with its minimum at $(0, 0)$. Its partial derivatives are $15 w_1$ and $w_2$, so one gradient step updates each coordinate on its own: $w_1 \leftarrow (1 - 15\eta) w_1$ and $w_2 \leftarrow (1 - \eta) w_2$. Each coordinate is the one-parameter story above, with curvature 15 for $w_1$ and 1 for $w_2$.

**Predict:** Start at $(w_1, w_2) = (1, 4)$ with $\eta = 0.12$, safely below $2/15$. Compute both per-step factors. Which coordinate is still far from 0 after 10 steps?

*Answer:* The factors are $1 - 15(0.12) = -0.8$ for $w_1$ and $1 - 0.12 = 0.88$ for $w_2$. So $w_1$ flips sign every step while shrinking (1, -0.8, 0.64, ...) and $w_2$ creeps down from one side (4, 3.52, 3.098, ...). After 10 steps $w_1 = 0.107$ but $w_2 = 1.114$: the **flat** direction is the bottleneck. Getting $w_2$ to 1 percent of its start takes about 36 steps, and raising $\eta$ to speed it up would make $w_1$ diverge past $2/15$.

**Animation: Gradient descent on a bowl with curvatures 15 and 1 (eta = 0.12)**
1. The dots are the iterates, numbered by step, on top of contour lines (curves of equal loss; only the upper halves are drawn). Step 0 sits on the L = 15.5 contour at (1, 4).
2. Steps 1 to 3: w1 flips from side to side (factor -0.8) while w2 barely moves (factor 0.88). The path zig-zags across the narrow direction of the valley.
3. By step 6 the zig-zag in w1 has almost died out, but w2 is still at 1.858. From here on the progress is set by the flat direction alone.
4. Step 10: w1 = 0.107, w2 = 1.114. The loss has fallen from 15.5 to 0.71, and almost all of what is left lies along the flat w2 direction.

Recall from the calculus course (lesson 7) that the table of second partial derivatives is the **Hessian** matrix. For this bowl it is $\begin{pmatrix} 15 & 0 \\ 0 & 1 \end{pmatrix}$: the diagonal holds the curvature along each axis, and the zeros say the two coordinates do not interact. Now tilt the same bowl by 45 degrees: $L = 4w_1^2 + 7w_1w_2 + 4w_2^2$ has Hessian $H = \begin{pmatrix} 8 & 7 \\ 7 & 8 \end{pmatrix}$, and the cross term couples the coordinates, so a step on $w_1$ now depends on $w_2$.

The coupling hides two special directions. Multiply $H$ by $(1, 1)$: you get $(15, 15)$, which is $15 \times (1, 1)$. Multiply by $(1, -1)$: you get $(1, -1)$. Along these directions the matrix only stretches, never turns. These are the **eigenvectors** of $H$ from the linear algebra course (lesson 8): directions $v$ with $Hv = \lambda v$, which the matrix only stretches, by the **eigenvalue** $\lambda$. Here they are 15 and 1, the same curvatures as before, now along the diagonals instead of the axes.

This is not luck. As the linear algebra course showed, every real symmetric matrix, and a Hessian is symmetric, has a full set of perpendicular eigenvectors (Goodfellow et al., section 2.7). Rotate your coordinates to line up with them and the cross terms vanish, so on a quadratic loss gradient descent splits into independent one-parameter problems, one per eigenvector, each with its own factor $1 - \eta\lambda$ ([Goh, Why momentum really works](https://distill.pub/2017/momentum/) animates this). Our one-parameter loss has a 1 by 1 Hessian, the number 15, which is its own eigenvalue.

The learning rate must stay below $2/\lambda_{\max}$ (the sharpest direction) or the iteration diverges along it, while progress along the flattest direction scales with $\lambda_{\min}$. Both follow from that factor. The sharpest direction needs its factor $1 - \eta\lambda_{\max}$ to stay above minus 1, which means $\eta < 2/\lambda_{\max}$. With $\eta$ below that limit, the flattest direction's factor $1 - \eta\lambda_{\min}$ stays above $1 - 2\lambda_{\min}/\lambda_{\max}$, which is very close to 1 when the sharpest curvature is much larger than the flattest. The ratio $\lambda_{\max}/\lambda_{\min}$, the **condition number** (calculus course, lesson 7), measures how badly one shared step size fits all directions (Goodfellow et al., section 4.3). In the two-parameter bowl the condition number is 15. The best single step size balances the two extremes, $\eta = 2/(\lambda_{\max} + \lambda_{\min}) = 2/16$, and even then both factors have size $(15 - 1)/(15 + 1) = 0.875$ (Goh).

> **warn:** "My loss went to NaN" or "my loss increases every step" usually means the learning rate is above the stability limit for the sharpest direction. A smaller rate is the first thing to try. Too small a rate fails quietly instead: the loss keeps falling, just very slowly.

> **key:** Gradient descent: $w \leftarrow w - \eta \nabla L$. On a quadratic, each step multiplies the error by $1 - \eta\lambda$ per direction, so it converges only if $\eta < 2/\lambda$ for every curvature $\lambda$, and the sharpest direction sets the limit.

**Quiz:** A loss is quadratic with curvature 40 along its sharpest direction. Which learning rate makes plain gradient descent diverge?
A. 0.01
B. 0.06
C. 0.025
D. 0.045

*Answer:* B. 0.06. Stability needs $\eta < 2/40 = 0.05$. At 0.06 the factor is $1 - 40(0.06) = -1.4$, so the error grows by 40 percent per step with alternating sign. 0.025 is the one-step optimum $1/40$; 0.045 oscillates but still converges (factor -0.8).

**Quiz:** On the two-parameter bowl (curvatures 15 and 1) you switch from $\eta = 0.12$ to $\eta = 1/15$. What happens?
A. Both coordinates now converge in one step
B. $w_1$ lands on 0 in one step, but $w_2$ shrinks by only 0.933 per step, so the run is no faster overall
C. The run diverges, because 1/15 is above the limit for the flat direction
D. $w_2$ converges in one step and $w_1$ oscillates

*Answer:* B. $w_1$ lands on 0 in one step, but $w_2$ shrinks by only 0.933 per step, so the run is no faster overall. The factors are $1 - 15/15 = 0$ for $w_1$ and $1 - 1/15 = 0.933$ for $w_2$. The steep direction is solved at once, but the flat one now shrinks more slowly than with 0.12 (0.88). The limit $2/\lambda$ is set by the sharpest direction, 2/15, and 1/15 is below it.

**Quiz:** During full-batch gradient descent, $w$ lands on alternating sides of the minimum every step, each time a little closer. What is the most likely situation?
A. The learning rate is far too small
B. The model has too few parameters
C. The gradient is computed with the wrong sign
D. The learning rate is slightly below the divergence limit, so updates overshoot and zig-zag across the valley

*Answer:* D. The learning rate is slightly below the divergence limit, so updates overshoot and zig-zag across the valley. This is the $\eta = 0.12$ case: factor $-0.8$, so each step overshoots but lands a little closer (on this quadratic the loss still falls every step). A smaller learning rate would converge without the zig-zag. A wrong sign would push $w$ steadily away from the minimum, and a tiny rate creeps toward it from one side.

## Lesson 3: Many features: linear regression in matrix form and feature scaling

So far every model had one input. Real predictions use many. A tiny example: predict a house price (in thousand USD) from the number of rooms and the distance to the city center in kilometers.

- 2 rooms, 1 km: 262
- 4 rooms, 1 km: 355
- 2 rooms, 3 km: 184
- 4 rooms, 3 km: 279

The model is $\hat y = w_1 x_1 + w_2 x_2 + b$: one weight per **feature** (input column) plus a **bias** $b$, a constant that shifts every prediction.

Stack the examples as rows of a **design matrix** $X$, one column per feature, and add a column of ones so that the bias becomes just another weight. Then all four predictions are one matrix-vector product, $\hat y = Xw$, exactly the batch of dot products from the linear algebra course. Row $i$ of $X$ dotted with $w = (w_1, w_2, b)$ is the prediction for example $i$.

$$
X = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 1 & 1 \\ 2 & 3 & 1 \\ 4 & 3 & 1 \end{pmatrix}, \quad y = \begin{pmatrix} 262 \\ 355 \\ 184 \\ 279 \end{pmatrix}, \quad L(w) = \frac{1}{n}\lVert Xw - y \rVert^2
$$
*Columns: rooms, kilometers, the constant 1. The loss is the same mean squared error as lesson 1, written as the squared length of the residual vector Xw - y.*

The gradient follows from the one-feature version. There, $dL/dw = \frac{1}{n}\sum_i 2x_i(\hat y_i - y_i)$. With several features, the partial derivative for weight $j$ is the same sum with $x_i$ replaced by that example's feature $j$, written $x_{ij}$. Collecting all $j$ at once, "multiply each residual $\hat y_i - y_i$ by feature $j$ and sum over examples" is exactly row $j$ of $X^\top$ times the residual vector.

$$
\nabla L(w) = \frac{2}{n} X^\top (Xw - y)
$$
*The vectorized gradient used by real code: one matrix product gives the partial derivative for every weight. Its length equals the number of columns of X.*

**Animation: Checking the rooms entry of the gradient at w = 0**
1. At w = 0 every prediction is 0, so each residual (prediction minus target) is minus the price.
2. Each example contributes 2 times its rooms times its residual: the one-feature gradient term from lesson 2, using the rooms column.
3. Their mean is -1714, the first entry of the matrix formula. The kilometers and bias entries come out as -1003 and -540 the same way.

Because this loss is a bowl, its minimum is where the gradient is zero. Setting $\frac{2}{n}X^\top(Xw - y) = 0$ gives the **normal equations** $X^\top X w = X^\top y$, the system the linear algebra course (lesson 7) reached through projections (lecture notes of CS229, Stanford University's machine learning course, section 1.2): a square system with one equation per weight. Here $X^\top X$ is 3 by 3 and the solution is $w_1 = 47$, $w_2 = -38.5$, $b = 206$: each room adds about 47 thousand USD and each kilometer from the center subtracts 38.5. The residuals are $\pm 0.5$, so the minimum MSE is 0.25.

```
import numpy as np
#             rooms  km  bias
X = np.array([[2,    1,  1],
              [4,    1,  1],
              [2,    3,  1],
              [4,    3,  1]], dtype=float)
y = np.array([262, 355, 184, 279], dtype=float)   # thousand USD

grad = 2 / len(y) * X.T @ (X @ np.zeros(3) - y)   # gradient at w = 0
print("gradient at 0:", grad)

w, *_ = np.linalg.lstsq(X, y, rcond=None)         # solves the least-squares problem
print("w:", w.round(3))
print("residuals:", (y - X @ w).round(3))

# Output:
# gradient at 0: [-1714. -1003.  -540.]
# w: [ 47.  -38.5 206. ]
# residuals: [ 0.5 -0.5 -0.5  0.5]
```
*Real output (NumPy 2.5). np.linalg.lstsq minimizes the squared residual directly; when several solutions tie, as when features are linearly dependent and X^T X has no inverse, it returns the one with the smallest weights.*

> **tip:** Do not compute $(X^\top X)^{-1}$ yourself. CS229 notes that it does not exist when features are linearly dependent (say, the same distance recorded in both km and miles). A least-squares solver such as `np.linalg.lstsq` handles that case, and gradient descent remains the tool when $n$ or the number of features is too large to solve at all.

**Predict:** Same houses, same model, but distance recorded in **meters** (1000 and 3000) instead of kilometers. The best fit is the same line with $w_2 = -0.0385$. Does gradient descent still find it in a reasonable number of steps?

*Answer:* No. The Hessian of this loss is $\frac{2}{n}X^\top X$ (differentiate the gradient $\frac{2}{n}X^\top(Xw - y)$ once more; $w$ appears only in $Xw$). In kilometers its eigenvalues are 29.9, 2.0 and 0.134 (condition number 223). In meters they are 10,000,016, 5.86 and 0.136: a condition number of about 73 million. Lesson 2's limit forces $\eta < 2/\lambda_{\max} = 2 \times 10^{-7}$, and with that step the shallowest direction shrinks by a factor of only about $1 - 2.6 \times 10^{-8}$ per step. After a **million** steps the MSE is still 4,930 (the minimum is 0.25).

**Animation: Training MSE after t steps of gradient descent (minimum 0.25)**
1. Distance in meters, step size just under the stability limit (1.9 / largest eigenvalue). The loss stalls in the tens of thousands for a million steps.
2. The same data in kilometers, same rule for the step size: the minimum is reached by step 1,000. Only the units changed.
3. Standardized features (below) make every eigenvalue equal to 2, and a step of 1/2 lands on the minimum in a single step.

The fix is **feature scaling**. The most common form is the **z-score**: for each feature, subtract its mean and divide by its standard deviation, $z = (x - \mu)/\sigma$, so every feature has mean 0 and spread 1 (Google's Machine Learning Crash Course; `StandardScaler` in scikit-learn, the standard Python library for classical machine learning). Here rooms have mean 3 and standard deviation 1, kilometers mean 2 and standard deviation 1, so the scaled columns are just $\pm 1$. The Hessian becomes $2I$, a perfectly round bowl with condition number 1, and the fitted weights convert back to exactly $47$, $-38.5$ and $206$ in the original units.

Real features are rarely this tidy: correlated features still leave the bowl somewhat elongated after scaling, but the gap shrinks from millions to a modest ratio. Adaptive optimizers such as Adagrad and Adam, which change each parameter's effective learning rate during training, partly compensate for unscaled features (Google ML Crash Course), yet scaling remains the cheap first step.

Categorical features need a different treatment. A neighborhood column with values north, south and east becomes three 0 or 1 columns, exactly one of which is 1 per row: **one-hot encoding** (`OneHotEncoder` in scikit-learn). Coding them as 1, 2, 3 instead would tell a linear model that east is "three times" north.

> **warn:** Compute $\mu$ and $\sigma$ on the **training** data only and reuse those same numbers for validation, test and production inputs. Computing them on all the data leaks information from the held-out rows into training (lesson 11).

> **key:** With many features, predictions are $\hat y = Xw$ and the MSE gradient is $\frac{2}{n}X^\top(Xw - y)$. Its minimum solves the normal equations $X^\top Xw = X^\top y$. Features on very different scales stretch the bowl, so gradient descent crawls; standardizing them rounds it out.

**Quiz:** $X$ has 500 rows (examples) and 20 columns (19 features plus the ones column). What is the shape of $\nabla L = \frac{2}{n}X^\top(Xw - y)$?
A. 500 by 1, one entry per example
B. 20 by 20, like the Hessian
C. 20 by 1, one partial derivative per weight
D. 500 by 20, like X

*Answer:* C. 20 by 1, one partial derivative per weight. $Xw - y$ has one residual per example (500). $X^\top$ is 20 by 500, so the product has 20 entries: one partial derivative for each of the 20 weights, including the bias. The 20 by 20 matrix is $X^\top X$, which appears in the Hessian and the normal equations.

**Quiz:** A model uses income in USD (values around 50,000) and age in years (around 40). Gradient descent needs a tiny learning rate and the age weight barely moves. What is the best first fix?
A. Use a much larger learning rate
B. Drop the age feature
C. Train for more epochs
D. Standardize both features using training-set means and standard deviations

*Answer:* D. Standardize both features using training-set means and standard deviations. Income's huge scale makes its curvature, and so the largest Hessian eigenvalue, enormous, which caps the safe learning rate; age then crawls. Standardizing equalizes the scales. A larger rate would diverge along the income direction, and more epochs only wait out the crawl.

## Lesson 4: Mini-batches: noisy gradients and the training loop

The gradient of an average loss is the average of per-example gradients. Computing it exactly costs one pass over all $n$ examples for every single step. With millions of examples that is far too slow. **Minibatch stochastic gradient descent** (SGD) estimates the gradient from a small random subset of $B$ examples, called a **minibatch**, and steps on that estimate. Stochastic means random: the step depends on which examples happened to be drawn.

$$
g_{\mathcal B} = \frac{1}{B}\sum_{i\in\mathcal B} \nabla_w \ell(x_i, y_i; w), \qquad w \leftarrow w - \eta\, g_{\mathcal B}
$$
*Minibatch gradient: average the per-example gradients over a random batch, then take the usual step. Script B is the set of examples in the batch, B is its size, and ell is the loss on one example.*

Back to the four points at $w = 0$. Each example's own gradient is $2x_i(wx_i - y_i)$, which at $w = 0$ is $-4.2, -15.6, -37.2, -62.4$. That is the chain rule on one squared error: the square contributes $2(wx_i - y_i)$ and the inside, $wx_i$, contributes $x_i$. Their average is $-29.85$, the full gradient from lesson 2. A batch of one example gives one of those four numbers; a batch of two gives the average of a pair. Averaged over every possible batch, the estimate equals the full gradient exactly; an estimate with that property is called unbiased.

**Animation: Gradient estimates at w = 0 (magnitude; all point toward larger w)**
1. Batch size 1: estimates range from 4.2 to 62.4 around the true 29.85. Standard deviation 22.2. Each is noisy, but all four agree on the direction.
2. Batch size 2: the six possible pairs give 9.9 to 49.8. Their average is still exactly 29.85 (unbiased) and the spread falls to 12.8.
3. Both together. Bigger batches cluster closer to 29.85, but each one costs more to compute. With B = 4 here you would get exactly 29.85.

How much does a bigger batch help? The standard error of a mean of $B$ independent samples is $\sigma/\sqrt B$. Here $\sigma$ is the standard deviation of a single example's gradient. The square root comes from adding variances: the sum of $B$ independent gradients has variance $B\sigma^2$, dividing by $B$ to get the mean divides the variance by $B^2$, leaving $\sigma^2/B$, and its square root is $\sigma/\sqrt B$.

So a batch of 10,000 costs 100 times more than a batch of 100 but only cuts the noise by a factor of 10 (Goodfellow et al., section 8.1.3). Many cheap, noisy steps usually beat a few exact ones in total compute. (Our tiny example samples pairs without replacement from only 4 points, so its numbers do not follow $\sigma/\sqrt B$ exactly.)

**Animation: One step of the minibatch training loop**
1. Draw the next B examples from the shuffled training set.
2. Forward pass: the model computes predictions with the current parameters, then the loss averages over the batch.
3. Backward pass: differentiate the batch loss with respect to every parameter (backpropagation, from the last lesson of the calculus course, does this for neural networks).
4. Update: one gradient step changes the parameters. That is one iteration.
5. Repeat until every example has been used once: one epoch. Then reshuffle and start the next epoch.

Two terms: one **iteration** is one minibatch update, and one **epoch** is one pass over the whole training set. Shuffle the data: if examples are stored in a meaningful order (sorted by class, by time, by patient), consecutive minibatches are not representative, and Goodfellow et al. note that never shuffling can seriously reduce the effectiveness of the algorithm. One more practical rule: minibatch noise does not vanish at the minimum, so SGD with a fixed learning rate keeps jittering around it, and in practice the learning rate is gradually decreased over training (Goodfellow et al., section 8.3.1).

> **tip:** Optimizers such as momentum and Adam change how the step is computed from the history of gradients, but they all consume the same minibatch gradient you just saw. A later course in this track, Training deep nets in practice (not needed here), covers them in depth, along with AdamW's decoupled weight decay.

> **key:** SGD steps on an unbiased but noisy gradient estimate from a minibatch. Noise falls only as $1/\sqrt B$, so moderate batches with many steps are usually the efficient choice.

**Quiz:** You switch from batch size 100 to batch size 10,000 on a huge dataset. What happens to one step's gradient estimate?
A. Its standard deviation drops about 10 times while each step costs about 100 times more
B. It becomes exact
C. Its standard deviation drops about 100 times, matching the 100 times extra compute
D. Nothing changes, because the minibatch gradient is unbiased at any batch size

*Answer:* A. Its standard deviation drops about 10 times while each step costs about 100 times more. Standard error scales as $\sigma/\sqrt B$: $\sqrt{10000/100} = 10$. Unbiasedness means the estimate is right on average at any batch size, but its noise still depends on $B$. Only the full dataset gives the exact gradient.

**Quiz:** A training set is stored sorted by label: all cats first, then all dogs. You take minibatches in that order without shuffling. What goes wrong?
A. Nothing, since every example is still used once per epoch
B. The loss becomes non-differentiable
C. Each minibatch contains a single class, so consecutive gradients pull the model back and forth instead of estimating the full gradient
D. The learning rate becomes effectively zero

*Answer:* C. Each minibatch contains a single class, so consecutive gradients pull the model back and forth instead of estimating the full gradient. A minibatch gradient is a good estimate only if the batch is a random sample. All-cat batches push toward 'always cat', then all-dog batches push the other way. Shuffling once per epoch fixes it.

## Lesson 5: Classification end to end: logistic regression, boundaries and softmax

Regression predicts a number; **classification** predicts a category. Take 8 points in the plane, each with a label: class 1 at (1, 3), (2, 4), (3, 3), (4, 1) and class 0 at (0, 0), (1, 1), (2, 0), (0, 2). We want a rule that labels new points, and we want it to say how sure it is.

A classifier must output a probability, not any real number. **Logistic regression** computes a score $z = w \cdot x + b$, a dot product of the weights with the features plus a bias, turns it into a probability $p = \sigma(z) = 1/(1 + e^{-z})$ for class 1, and pays $-\ln p$ if $y = 1$ or $-\ln(1-p)$ if $y = 0$. This $\sigma$ is the **sigmoid**, also called the logistic function, which gives the method its name; it squashes any score into the range 0 to 1, with $\sigma(0) = 0.5$. Since $p$ is the probability of class 1, class 0 gets $1 - p$. The chain rule collapses to prediction minus target times input.

Step by step: the derivative of the loss with respect to $p$ is $-y/p + (1-y)/(1-p)$. The sigmoid's own slope is $p$ times one minus $p$. Multiplying the two cancels both denominators and leaves minus $y$ times one minus $p$, plus one minus $y$ times $p$, which simplifies to $p - y$. Finally $z = w \cdot x + b$ changes with each weight $w_j$ at rate $x_j$ (and with $b$ at rate 1), giving $(p - y)x$.

$$
\ell = -y\ln p - (1-y)\ln(1-p), \quad p = \sigma(w \cdot x + b) \quad\Longrightarrow\quad \nabla_w \ell = (p - y)\,x, \quad \frac{\partial \ell}{\partial b} = p - y
$$
*Binary cross-entropy with a sigmoid output: the gradient is the prediction error times the input, one entry per feature. The bias acts like a feature that is always 1.*

One-feature example: $x = 2$, $w = 0.5$, $b = 0$ gives $z = 1$, $p = 0.731$. If $y = 1$ the loss is 0.313 and the gradient is $(0.731 - 1) \times 2 = -0.538$; if $y = 0$ the loss is 1.313 and the gradient is $+1.462$.

**Predict:** A sigmoid unit is confidently wrong: $z = -4$, so $p = 0.018$, but $y = 1$. Compare $\partial\ell/\partial z$ under cross-entropy and under squared error $(p - y)^2$. Which loss pushes harder to fix the mistake?

*Answer:* Cross-entropy: $\partial\ell/\partial z = p - y = -0.982$, a strong push. Squared error: $\partial/\partial z\,(p-y)^2 = 2(p - y)\,p(1-p) = -0.035$, about 28 times weaker, because the flat (saturated) sigmoid multiplies in $p(1-p) = 0.018$. The log in cross-entropy undoes the exponential in the sigmoid. This is one reason cross-entropy is preferred for classification (Goodfellow et al., section 6.2).

Where does the model switch its answer? It predicts class 1 when $p > 0.5$, which happens exactly when $z > 0$. So the **decision boundary** is the set of points with $w \cdot x + b = 0$: with two features, a straight line, and the weight vector $w$ points across it toward class 1. Logistic regression is a linear classifier: it can only split the plane with a line (a flat plane or hyperplane with more features).

One full-batch step by hand from $w = (0, 0)$, $b = 0$. Every $p$ is 0.5, so each example's error $p - y$ is $-0.5$ for class 1 and $+0.5$ for class 0. Averaging $(p - y)x$ over the 8 points gives the gradient $(-0.4375, -0.5)$, and the bias gradient is 0 because the classes are balanced. With $\eta = 0.5$ the new weights are $w = (0.219, 0.25)$, $b = 0$. The boundary $0.219x_1 + 0.25x_2 = 0$ passes through the origin, so (1, 1) still gets $p = 0.615$, a wrong answer.

**Animation: The decision boundary w.x + b = 0 during training (eta = 0.5)**
1. After step 1 the boundary goes through the origin. Everything above it is called class 1, including three of the four class-0 points. Loss 0.574, accuracy 5 of 8.
2. Step 5: the bias has turned negative (-0.353), sliding the line up. Its tilt barely changes, because the first gradient already pointed the right way. Still 5 of 8.
3. Step 20: the line now separates the classes, all 8 correct, loss 0.341. Above the line p > 0.5.
4. Step 1000: the line sits in the middle of the gap and the weights have grown to (2.77, 3.29), so the probabilities are near 0 and 1. Loss 0.019.

The threshold 0.5 is a choice, not a law (Google ML Crash Course, thresholds). Flagging only when $p > 0.8$ means $z > \ln(0.8/0.2) = 1.39$: the same tilt, a line shifted toward class 1, fewer positives flagged. Lesson 10 shows how to choose the threshold from the costs of each kind of mistake.

Keep training these 8 points and something odd happens. They are **linearly separable**: a line splits them perfectly. Then doubling $w$ and $b$ keeps the same line but pushes every $p$ closer to 0 or 1, which always lowers the loss, so gradient descent grows the weights forever (Goodfellow et al., section 7.3). The weight length $\lVert w \rVert$ is 0.84 after 20 steps, 4.3 after 1,000 and 10.4 after 100,000, still climbing.

**Animation: Length of w versus training steps on the 8 separable points**
1. No penalty: the weight length keeps growing (0.84, 1.86, 4.30, 7.23, 10.35) while the loss creeps toward 0 (0.0002 at 100k steps). The model becomes absurdly confident.
2. With an L2 penalty 0.01 times the squared weight length (lesson 8) the growth stops at 2.63: past that, the penalty outweighs the tiny gain in fit.

More than two classes, say cat, dog and bird, needs one score per class, $z_k = w_k \cdot x + b_k$. These raw scores are called **logits**. The **softmax** function turns them into probabilities: exponentiate each score so it is positive, then divide by the total so they sum to 1 (CS229 notes, section 2.3). The loss is again the negative log-probability of the correct class, and its gradient with respect to the scores is the vector of probabilities minus the **one-hot** label (1 for the correct class, 0 elsewhere).

$$
p_k = \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}}, \qquad \ell = -\ln p_y, \qquad \frac{\partial \ell}{\partial z_k} = p_k - \mathbb{1}[k = y]
$$
*Softmax, cross-entropy and its gradient. The gradient for class k's weights is that number times x, the same prediction-minus-target pattern as the sigmoid.*

```
import numpy as np
z = np.array([2.0, 1.0, -1.0])        # scores (logits) for 3 classes
p = np.exp(z) / np.exp(z).sum()
print("p =", p.round(3), "loss if class 1 =", round(-np.log(p[1]), 3))
grad_z = p - np.array([0, 1, 0])      # p minus one-hot(y)
print("dloss/dz =", grad_z.round(3))

big = np.array([1000.0, 999.0, 997.0])
naive = np.exp(big) / np.exp(big).sum()        # overflows
m = big.max()
lse = m + np.log(np.exp(big - m).sum())        # log-sum-exp trick
print("naive:", naive, " stable:", np.exp(big - lse).round(3))

# Output (NumPy also prints overflow warnings for the naive line):
# p = [0.705 0.259 0.035] loss if class 1 = 1.349
# dloss/dz = [ 0.705 -0.741  0.035]
# naive: [nan nan nan]  stable: [0.705 0.259 0.035]
```
*Real output. Scores 2, 1, -1 with the correct class second (index 1): the gradient pushes that score up and the others down. The second half shows why libraries subtract the largest score first.*

The last line is the reason libraries take logits, not probabilities. $e^{1000}$ overflows, but softmax does not change if you subtract the same constant from every score, so subtracting the largest score first (the **log-sum-exp** trick, also in the CS231n notes) gives the right answer. That is why `CrossEntropyLoss` in PyTorch, a widely used Python deep-learning library, expects "unnormalized logits for each class" and applies the log-softmax itself, in a stable way.

> **warn:** Do not apply softmax before passing scores to `CrossEntropyLoss`. It would softmax them a second time, squashing the probabilities toward each other and weakening the gradients. Pass the raw logits.

> **key:** Logistic regression scores $z = w \cdot x + b$, squashes with the sigmoid, and learns from the gradient $(p - y)x$. Its decision boundary is the line $z = 0$. Softmax generalizes it to K classes with gradient $p - \text{onehot}(y)$. On separable data, weights grow without bound unless you regularize.

**Quiz:** Logistic regression on two features learns $w = (2, -1)$, $b = 0$. Which point does it classify as class 1 at threshold 0.5?
A. (1, 3)
B. (0, 1)
C. (-1, 0)
D. (2, 1)

*Answer:* D. (2, 1). Class 1 needs $z = 2x_1 - x_2 > 0$. For (2, 1): $4 - 1 = 3 > 0$. The others give $-1$, $-1$ and $-2$. Equivalently, the boundary is the line $x_2 = 2x_1$, and class 1 lies below it.

**Quiz:** A softmax classifier gives probabilities (0.7, 0.2, 0.1) and the correct class is the third. What is the gradient of the loss with respect to the three scores?
A. (0.7, 0.2, -0.9)
B. (-0.3, -0.8, 0.9)
C. (0, 0, -0.9)
D. (0.7, 0.2, 0.1)

*Answer:* A. (0.7, 0.2, -0.9). The gradient is $p$ minus the one-hot label (0, 0, 1): $(0.7, 0.2, 0.1 - 1) = (0.7, 0.2, -0.9)$. Gradient descent subtracts it, so the wrong classes' scores go down and the correct one goes up, most strongly where the model was most wrong.

## Lesson 6: Overfitting: when the training loss lies

The goal of training is not a low loss on the examples you already have; it is low loss on new examples from the same source. The loss on fresh, held-out data is the **test error** (or generalization error). Linking the two requires the **i.i.d. assumptions**: examples are independent, and training and test data come from the same distribution (Goodfellow et al., section 5.2).

A classic experiment makes the gap visible. Take 10 inputs evenly spaced on $[0, 1]$ and targets $y = \sin(2\pi x)$ plus Gaussian noise with standard deviation 0.3. Fit polynomials $\hat y = w_0 + w_1x + \dots + w_Mx^M$ of degree $M$ by minimizing squared error on these 10 points.

Score with RMS error, $\sqrt{\text{MSE}}$, on the 10 training points and on 100 fresh test points. RMS stands for root mean square; taking the square root puts the error back in the units of $y$, so it compares directly with the noise, whose standard deviation is 0.3 in the units of $y$. All numbers below come from one simulated dataset, computed with exact least squares. Least squares means choosing the coefficients that minimize the sum of squared errors; the polynomial is linear in its coefficients, so the loss is a bowl like lesson 1's and its minimum solves the normal equations $X^\top X w = X^\top y$ from lesson 3, where column $j$ of $X$ holds $x^j$, with no gradient descent.

**Predict:** Degree $M = 9$ has 10 coefficients for 10 points. What will its training error be, and will it have the lowest test error of all the degrees?

*Answer:* Its training RMS is **exactly 0**: 10 coefficients can pass a polynomial through any 10 points. Each point gives one linear equation in the 10 unknown coefficients, and with 10 distinct $x$ values those 10 equations always have exactly one solution, which fits every point. But its test RMS is 0.707, much worse than degree 3 (0.406). The curve threads every noisy point by wiggling wildly between them. Perfect training fit, poor generalization: that is **overfitting**.

**Animation: Polynomial fits of degree M to 10 noisy points**
1. The 10 training points scattered around the true curve sin(2 pi x). The noise (standard deviation 0.3) is what a model should ignore.
2. M = 1, a straight line: too simple to bend with the sine. Train RMS 0.593, test RMS 0.584. Both high: underfitting.
3. M = 3 follows the sine's shape without chasing every point. Train RMS 0.240, test RMS 0.406.
4. M = 9 passes exactly through all 10 points (train RMS 0) but swings down to about -2.1 near x = 0.03. Test RMS 0.707: overfitting.

**Animation: RMS error versus polynomial degree M (10 training points)**
1. Training error falls every time capacity grows: 0.696, 0.593, 0.240, 0.162, then 0 at M = 9. Judged by training loss alone, M = 9 wins.
2. Test error on 100 fresh points: 0.755, 0.584, 0.406, 0.407, 0.707. A U shape: underfitting on the left, overfitting on the right.
3. The true function itself scores 0.33 test RMS on these test points: that is the noise floor (noise standard deviation 0.3), and no model can beat it on average. Degree 3 is within 0.08 of it.

**Animation: Fitted coefficients w0 to wM**
1. Low degrees use modest coefficients (largest magnitude 34 for M = 3).
2. M = 9 needs coefficients in the hundreds of thousands, of alternating sign, cancelling almost exactly to hit each noisy point. Huge weights are a symptom of overfitting.

The vocabulary: a model's **capacity** is how wide a range of functions it can fit. Too little capacity gives **underfitting**: training error itself stays high ($M = 0, 1$). Too much capacity for the amount of data gives **overfitting**: training error is low but the gap to test error is large ($M = 9$). A model that passes exactly through every training point, as degree 9 does here, is said to **interpolate** the data.

Was our dataset unlucky? Across 39 independent noise draws, median test RMS was 0.755, 0.571, 0.374 and 0.707 for $M = 0, 1, 3, 9$, and $M = 9$ was worse than $M = 3$ in 38 of 39. Lesson 7 explains where this U shape comes from.

Capacity is relative to data. Keep $M = 9$ but use more evenly spaced training points; across 40 noise draws per size, median test RMS is:

**Animation: Degree-9 polynomial: median test RMS versus training set size**
1. With 10 points degree 9 interpolates the noise (median test RMS 0.643). With 15 points it already falls to 0.415.
2. With 100 points it reaches 0.340, close to the 0.33 noise floor. The same model stops overfitting when data constrain it.

> **key:** Watch the **gap** between training and test (or validation: a held-out split used for tuning, see lesson 8) error. A small gap with high error means underfitting; a low training error with a large gap means overfitting. Training loss alone cannot tell you which you have.

> **warn:** Zero training error is not proof of a good model, and not proof of a bad one either. The degree-9 fit has zero training error and poor test error; lesson 9 shows that large modern networks can also hit zero training error and still generalize.

**Quiz:** A model gets training RMS 0.05 and test RMS 0.90; a second gets 0.45 and 0.48. The noise floor is about 0.3. Which diagnosis fits?
A. Both are underfitting
B. The first underfits; the second overfits
C. The first is best because its training error is lowest
D. The first overfits; the second slightly underfits

*Answer:* D. The first overfits; the second slightly underfits. The first has a huge train/test gap (0.05 vs 0.90) and fits below the noise floor on training data, the signature of overfitting. The second has a small gap but both errors sit above the 0.3 floor, so a bit more capacity might help.

**Quiz:** You can't change the degree-9 model. Which change most directly reduces its overfitting?
A. Train longer to reach exactly zero training loss
B. Collect more training data from the same distribution
C. Evaluate on the training set instead
D. Increase the learning rate

*Answer:* B. Collect more training data from the same distribution. More data constrains the same model: median test RMS fell from 0.643 at N = 10 to 0.340 at N = 100. Training longer only drives it further into the noise, and evaluating on training data hides the problem.

## Lesson 7: Bias and variance: where the U-shaped test curve comes from

Lesson 6 showed that test error is U-shaped in the polynomial degree. To see why, run a thought experiment the real world never allows: draw a **fresh** training set many times. Keep the 10 inputs and the true curve $\sin(2\pi x)$, draw new noise each time, refit, and watch how the fitted curves vary. We did it 1,000 times for each degree.

Look at one test input, $x = 0.25$, where the truth is $\sin(\pi/2) = 1$. Two quantities describe the 1,000 predictions there. The **bias** is the average prediction minus the truth: a systematic miss that no amount of redrawing removes. The **variance** is how much the predictions scatter around their own average (the square of their standard deviation): how much the fit depends on which noise you happened to get.

**Animation: Predictions at x = 0.25 from five fresh training sets (truth = 1)**
1. Degree 1 on five redrawn datasets: 0.28, 0.35, 0.10, 0.15, 0.30. All far below 1. Over 1,000 draws the average is 0.338 (bias -0.662) and the standard deviation only 0.121.
2. Degree 9 on the same five datasets: 0.79, 0.96, 0.83, 0.52, 0.49. Over 1,000 draws the average is 0.994 (bias -0.006), but the spread is 0.302, larger than degree 1's.
3. Side by side: the line is consistently wrong (high bias, low variance), the degree-9 polynomial is right on average but erratic (low bias, high variance).

For squared error these two, plus the noise, add up exactly to the expected test error. Write $\bar f(x)$ for the average prediction over training sets and $\sigma^2$ for the noise variance (here $0.3^2 = 0.09$). Add and subtract $\bar f(x)$ inside the square: the cross terms average to zero, because the test point's noise is independent of the training set and each fit's deviation from $\bar f$ averages to zero by definition. Three terms survive (Goodfellow et al., section 5.4.4; the scikit-learn bias-variance example).

$$
\mathbb{E}\big[(y - \hat f(x))^2\big] = \underbrace{\big(\bar f(x) - f(x)\big)^2}_{\text{bias}^2} + \underbrace{\mathbb{E}\big[(\hat f(x) - \bar f(x))^2\big]}_{\text{variance}} + \underbrace{\sigma^2}_{\text{noise}}
$$
*The expectation is over training sets and the test point's noise. f is the true function, f hat the fit from one training set. Noise is the floor: even the true function pays it.*

**Animation: Expected test MSE split into bias^2, variance and noise**
1. Bias squared, averaged over x in [0, 1]: 0.500, 0.221, 0.007, then about 0 for degrees 6 and 9 (the 0.0001 and 0.0006 measured are leftover noise, variance over 1,000 draws). From degree 3 on, the average fit is essentially the truth.
2. Variance: 0.009, 0.016, 0.029, 0.059, then 0.586 at degree 9. More capacity means the fit follows each draw's noise more closely.
3. Total = bias squared + variance + 0.09 noise: 0.599, 0.327, 0.126, 0.149, 0.677. The U of lesson 6, now explained. Our simulation matches a direct test-error average to 4 decimals.

**Animation: Average fit versus single fits (1,000 training sets of 10 points)**
1. Degree 1's average over 1,000 fits is still a straight line: the gap between it and the sine is pure bias.
2. Degree 9's average fit lies almost on the truth: almost no bias.
3. But any single degree-9 fit (two typical draws shown) swings around it, worst near the ends of the interval: 83 percent of its variance comes from the outer fifth of [0, 1].

**Predict:** Keep degree 9. Which of these lowers its expected test MSE of 0.677 more: an L2 penalty (a cost on the squared size of the weights, with strength $\lambda$; lesson 8 covers it) with $\ln\lambda = -8$ on the same 10 points, or 100 training points with no penalty? And which term does each one attack?

*Answer:* Both attack **variance**. The penalty brings variance from 0.586 to 0.035 at the price of a little bias (from about 0 to 0.003): total 0.128. A hundred points bring variance down to 0.009 with no bias at all: total 0.099, close to the 0.09 floor. Regularization trades a little bias for a lot of variance; more data reduces variance for free, when you can get it.

This vocabulary maps onto lesson 6: underfitting is high bias, overfitting is high variance, and capacity, regularization and data size are the dials between them. Two caveats. The decomposition is exact for squared error; for other losses such as cross-entropy the split is not this clean. And it averages over training sets you do not have, so in practice you never measure bias and variance directly: you estimate the total with a validation set (lesson 8). Lesson 9 also shows that very large models can break the classical U shape (double descent).

> **key:** Expected test error = bias squared + variance + noise. Simple models miss systematically (bias), flexible models chase noise (variance), and the noise sets a floor nobody can beat. Regularization and more data mainly cut variance.

> **warn:** High variance is not the same as high training error. The degree-9 fit has zero training error and the largest variance; its errors show up only on new data.

**Quiz:** A model's training error and validation error are both high and close to each other, well above the noise floor. Which term most likely dominates, and what helps?
A. Variance; add more data
B. Noise; nothing helps
C. Bias; add capacity or better features
D. Variance; add regularization

*Answer:* C. Bias; add capacity or better features. A small train/validation gap with high error is the signature of underfitting, which is high bias. More data and more regularization mainly cut variance, so they will not help much. A more flexible model or better features can.

**Quiz:** In the decomposition, what happens to the noise term $\sigma^2$ when you collect 10 times more training data?
A. It stays the same: it belongs to the data, not the model
B. It falls by a factor of 10
C. It falls by a factor of $\sqrt{10}$
D. It becomes part of the variance

*Answer:* A. It stays the same: it belongs to the data, not the model. The noise is the irreducible randomness in $y$ given $x$; the true function itself pays it (0.09 here). More data shrinks variance, as degree 9 with 100 points showed, but the noise term is unchanged.

## Lesson 8: Validation and penalties: choosing lambda, L2 and L1

Degree, penalty strength and training length are **hyperparameters**: settings you choose rather than learn by gradient descent. Choosing them by test error would leak the test set into training, and the test number would then be optimistic. The standard fix is a third split: carve a **validation set** out of the training data (Goodfellow et al. suggest about 80 percent train, 20 percent validation), tune on it, and touch the test set once at the end.

The first tool is **L2 regularization**, also called ridge regression or **weight decay**. **Regularization** means any change to training meant to lower test error rather than training error (Goodfellow et al., section 5.2.2). L2 refers to the L2 norm from the linear algebra prerequisite, the length of the weight vector; the penalty is its square, the sum of squared weights $\sum_j w_j^2$, and ridge regression is the statistics name for least squares with this penalty.

Since overfit models need huge weights, add a penalty on their size to the loss. The strength $\lambda$ trades fit against simplicity. Careful with the symbol: in this lesson $\lambda$ is the penalty strength, while $\lambda_{\max}$ in the next lesson keeps its meaning from lesson 2, the largest eigenvalue of the Hessian. In the gradient step, the penalty contributes $2\lambda w$, so every update first shrinks the weights by a constant factor, which is where the name weight decay comes from. The steps: the derivative of $\lambda w_j^2$ is $2\lambda w_j$, so the update subtracts $\eta$ times the loss gradient and also $2\eta\lambda$ times $w$. Gathering the terms in $w$ gives $w$ times one minus $2\eta\lambda$, minus $\eta\nabla L$: a shrink by the factor $1 - 2\eta\lambda$ followed by the usual step.

$$
\tilde L(w) = L(w) + \lambda\lVert w\rVert_2^2 \quad\Longrightarrow\quad w \leftarrow (1 - 2\eta\lambda)\,w - \eta\,\nabla L(w)
$$
*Ridge objective and its gradient step: shrink, then step. In words: the new loss L tilde is the old loss plus lambda times the sum of squared weights. In this lesson's experiments L is the sum (not the mean) of squared errors.*

**Predict:** Refit the degree-9 polynomial with the penalty, sweeping $\ln\lambda$ from -25 to 0. What happens to training error as $\lambda$ grows, and what shape does test error trace?

*Answer:* Training error only rises (0 with no penalty, then 0.059, 0.156, 0.170, 0.193, 0.400, 0.581), because the penalty pulls the fit away from the training points. Test error traces another U: 0.707 unregularized, best around $\ln\lambda = -8$ (0.392, close to degree 3), then 0.617 at $\ln\lambda = 0$ where the weights are crushed toward zero and the model underfits.

**Animation: Degree-9 fit with L2 penalty: RMS error versus ln(lambda)**
1. Training RMS rises steadily with lambda: the penalty stops the polynomial from threading every noisy point.
2. Test RMS: 0.707 with no penalty, 0.392 at ln lambda = -8 (best of this sweep), 0.617 at ln lambda = 0 (underfitting). On a real project, pick lambda by validation error, not test error.

**Animation: Degree 9 with and without weight decay (same 10 points)**
1. Unregularized: exact interpolation with large swings, coefficients up to about 380,000.
2. With ln lambda = -8 the same 10 coefficients stay below 14 in magnitude and the curve follows the sine. Same capacity, constrained use of it.
3. Both together: the penalty removed the wiggles that only existed to hit noise. Simplified: here the penalty also shrinks w0; implementations often exclude the bias (the constant term w0).

The second classic penalty is **L1 regularization**: add $\lambda\sum_j |w_j|$, the L1 norm (sum of absolute values), instead of the sum of squares. In statistics, least squares with this penalty is called the **lasso**, short for least absolute shrinkage and selection operator (Tibshirani, 1996). Its gradient for a nonzero weight is $\lambda$ times the sign of $w_j$: a pull of constant size toward zero, however small the weight already is. L2's pull, $2\lambda w_j$, fades as the weight shrinks. So L1 drives many weights to **exactly** zero while L2 only makes them small (Goodfellow et al., section 7.1.2), which is why L1 is used to select features.

$$
\tilde L(w) = \frac{1}{2n}\lVert Xw - y\rVert^2 + \alpha\lVert w\rVert_1, \qquad \lVert w\rVert_1 = \sum_j |w_j|
$$
*The lasso objective as scikit-learn writes it (alpha is its name for the penalty strength). The intercept w0 is not penalized. |w| has a kink at 0, so solvers use coordinate descent rather than plain gradient steps.*

**Animation: Degree-9 coefficients w1 to w9: L2 versus L1 (same 10 points)**
1. The L2 fit from above: all nine weights are small but none is zero.
2. L1 with alpha = 0.0001 (scikit-learn Lasso): 4 of the 9 weights are exactly 0. Training RMS 0.179, and against the true curve it does about as well as the L2 fit.
3. Ten times stronger, alpha = 0.001: only 4 weights survive and training RMS rises to 0.256. Stronger L1 means fewer features in use.

How do you pick $\lambda$ or $\alpha$ for real? Not from the test sweep above: that was for illustration. Fit the model for each candidate on the training split, score each on the validation split, keep the best, and only then evaluate once on test. Search strengths on a log scale (0.0001, 0.001, 0.01, ...), as in the sweep, because their useful range spans orders of magnitude. With little data a single validation split is noisy; lesson 10 replaces it with cross-validation.

> **key:** Choose capacity and penalty strength by **validation** error and keep the test set for one final check. L2 (weight decay) shrinks every weight a little each step; L1 pins weak weights at exactly zero and so selects features.

**Quiz:** A teammate tunes lambda by picking the value with the lowest test error, then reports that test error as the expected performance. What is wrong?
A. Lambda was chosen to fit the test set, so the reported test error is optimistically biased; tune on a validation split instead
B. Nothing: the test set is the most honest measure
C. L2 penalties cannot be tuned, only fixed at 1
D. They should have picked the lambda with the lowest training error

*Answer:* A. Lambda was chosen to fit the test set, so the reported test error is optimistically biased; tune on a validation split instead. Selecting on the test set makes it part of training. Tune on validation data; report test error once at the end. Picking by training error would always choose lambda = 0, the overfit model.

**Quiz:** You fit a lasso on 200 features and 180 of the learned weights come out exactly 0. What is the most reasonable reading?
A. The solver failed to converge
B. The L1 penalty judged those 180 features not worth their cost, so the model uses only 20
C. L1 always zeroes 90 percent of the weights
D. The features must have been standardized wrongly

*Answer:* B. The L1 penalty judged those 180 features not worth their cost, so the model uses only 20. Exact zeros are what L1 is for: its constant-size pull pins weak weights at 0, giving a sparse model that effectively selects 20 features. How many survive depends on alpha, chosen on validation data. L2 would have kept all 200 small but nonzero.

**Quiz:** With SGD and learning rate 0.1, an L2 term $\lambda\lVert w\rVert^2$ with $\lambda = 0.0005$ shrinks each weight by what factor before the gradient step?
A. 0.9995
B. 0.9999
C. 0.9990
D. 0.95

*Answer:* B. 0.9999. The step is $w \leftarrow (1 - 2\eta\lambda)w - \eta\nabla L$, and $2 \times 0.1 \times 0.0005 = 0.0001$, so the factor is $0.9999$. Note the factor 2 from differentiating $\lambda w^2$; many libraries define the penalty with a $\tfrac{1}{2}$ to cancel it.

## Lesson 9: Early stopping and why big models still generalize

A penalty is not the only brake. The second tool costs nothing extra: **early stopping**. Track validation error during training, keep a copy of the parameters whenever it improves, and return the best copy once it has not improved for a set number of steps (the **patience**). Goodfellow et al. call it probably the most commonly used form of regularization in deep learning, and show that for a linear model with squared error and plain gradient descent it is approximately equivalent to L2 regularization, with the number of steps acting like an inverse penalty (section 7.8).

Why would stopping early help? Run full-batch gradient descent on our degree-9 problem from $w = 0$ with $\eta = 1/\lambda_{\max} \approx 0.245$, using the mean squared error. Its Hessian $\frac{2}{n}X^\top X$ (lesson 3) does not depend on $w$, so we can compute its eigenvalues once, below. They span from 4.07 down to about $1.8 \times 10^{-14}$. Along a direction of curvature $\lambda$, the gap to the minimum shrinks by the factor $1 - \lambda/\lambda_{\max}$ per step (lesson 2): to 0 at once for the sharpest direction, but by only about $4 \times 10^{-15}$ of itself per step for the flattest, so even 3 million steps leave it essentially untouched.

```
import numpy as np
x = np.linspace(0, 1, 10)                  # the 10 training inputs
X = np.vander(x, 10, increasing=True)      # columns 1, x, x^2, ..., x^9
H = 2 / len(x) * X.T @ X                   # Hessian of the mean squared error
lam = np.linalg.eigvalsh(H)[::-1]          # eigenvalues, largest first
print(np.array2string(lam, precision=2))
print("condition number: %.1e" % (lam[0] / lam[-1]))

# Output:
# [4.07e+00 9.19e-01 1.01e-01 7.42e-03 3.83e-04 1.34e-05 2.96e-07 3.53e-09
#  1.71e-11 1.76e-14]
# condition number: 2.3e+14
```
*Real output. eigvalsh is NumPy's eigenvalue routine for symmetric matrices; each eigenvalue is roughly 4 to 1,000 times smaller than the one before, and the gap widens down the list.*

What do these directions look like? Each eigenvector $v$ is a set of 10 coefficients, so it is itself a polynomial. What matters for the fit is what it does at the 10 training inputs, the vector $Xv$. Scaled to length 1, the sharpest direction is all positive and smooth; each next one changes sign once more across the points, and the flattest alternates almost every point. Smooth shapes have high curvature, wiggly shapes almost none.

**Animation: Hessian eigen-directions as shapes over the 10 training points**
1. Each row is one eigen-direction, labeled by its eigenvalue; each column is a training input x. Color shows the direction's value there, its sign and size.
2. The top three rows (eigenvalues 4.1 to 0.1) change sign 0, 1 and 2 times: smooth, slowly varying shapes. Their half-lives under gradient descent are 1, 3 and 28 steps.
3. The bottom rows flip sign 7, 8 and 9 times: zig-zags from point to point, the shape of noise. Their half-lives start at about 800 million steps.

Now split the targets into these directions. The true sine has sizable components only along the first five (between 0.47 and 1.52 in size) and nearly none along the last five (at most 0.09). The noise spreads over all ten (0.05 to 0.46). So the last five directions carry **only noise**. Their half-lives under gradient descent are about 210,000 steps for the sixth and over 9 million for the seventh, against 7,400 for the fifth. Stopping at 31,000 steps fits the first four completely, all but 5 percent of the fifth, and leaves the noise-only directions almost untouched.

**Animation: Gradient descent on the degree-9 fit: error versus step count**
1. Training RMS falls throughout: 0.696, 0.504, 0.388, 0.237, 0.188, 0.177, 0.170. It would reach 0 only after an astronomically long run.
2. Held-out RMS bottoms out at 0.391 around 31,000 steps, then creeps up to 0.400 by 3 million steps. Stopping at the minimum keeps the smooth fit (the exact interpolant scores 0.707).

A caveat on the classical picture. Zhang et al. showed that standard image-classification networks trained with SGD can fit completely **random labels** to zero training error, and that explicit regularization, meaning added techniques such as weight decay, does not qualitatively change this. So capacity alone does not explain why such networks generalize on real labels. Belkin et al. describe **double descent**: past the point where a model can interpolate the training data, test error can fall again as capacity keeps growing. Hence the name: test error goes down, rises near the point where the model can just interpolate, then goes down a second time.

These results do not repeal bias and variance; they say that for huge models, the training algorithm itself (SGD, early stopping, the starting point) decides which of the many interpolating solutions you get, and some generalize well. The practical rule survives unchanged: the validation set remains the referee.

> **tip:** Early stopping, L2 and L1 combine. In deep learning it is common to use weight decay and early stopping together. With adaptive optimizers such as Adam, adding the penalty to the loss and decaying the weights directly are not equivalent; AdamW decouples them (Loshchilov and Hutter), covered in a later course, Training deep nets in practice.

> **key:** Gradient descent fits high-curvature, smooth directions first and nearly flat, wiggly ones last. Noise lives mostly in the flat directions, so stopping at the best validation error keeps the signal and skips the noise. That is why early stopping acts like an L2 penalty.

**Quiz:** Training loss keeps decreasing, while validation loss has risen for the last 20 epochs. Which action matches early stopping?
A. Keep training until training loss reaches zero
B. Raise the learning rate so the model escapes
C. Restore the parameters saved at the lowest validation loss and stop
D. Shrink the validation set so its loss is less noisy

*Answer:* C. Restore the parameters saved at the lowest validation loss and stop. Early stopping keeps a copy of the best-validation parameters and returns them once validation stops improving. Continuing only widens the train/validation gap.

**Quiz:** In the degree-9 run, why does held-out error start rising again after about 31,000 steps?
A. The learning rate becomes too large late in training
B. Gradient descent starts fitting directions that hold mostly noise
C. The Hessian changes during training
D. The training loss starts increasing

*Answer:* B. Gradient descent starts fitting directions that hold mostly noise. By then the smooth, signal-carrying directions are fitted. Further progress comes from flatter directions, where the targets' components are mostly noise, so the fit gets better on training points and worse elsewhere. For a linear-in-parameters model the Hessian is fixed, and training loss keeps falling throughout.

## Lesson 10: Measuring a model: metrics, thresholds and cross-validation

A bank screens 1,000 transactions, of which 10 are fraud. A model that answers "never fraud" is right 990 times: **99 percent accuracy**, and completely useless. Accuracy, the fraction of correct answers, hides everything that matters when one class is rare. We need to count the kinds of mistakes separately.

Call fraud the **positive** class. Every prediction falls in one of four cells of the **confusion matrix**: a **true positive** (TP, fraud flagged), a **false positive** (FP, legitimate flagged, a false alarm), a **false negative** (FN, fraud missed) and a **true negative** (TN, legitimate passed). The numbers below come from a simulated classifier that outputs a fraud probability for each transaction, flagged at threshold 0.5.

**Animation: Confusion matrix on 1,000 transactions (10 fraud)**
1. "Never fraud": TP 0, FN 10, FP 0, TN 990. Accuracy 0.990, yet every fraud gets through.
2. The simulated model at threshold 0.5: TP 6, FN 4, FP 3, TN 987. Accuracy 0.993, barely higher, but it catches 6 of the 10 frauds.

Two numbers describe the flagged column and the fraud row. **Precision** is the fraction of flags that were real fraud, $TP/(TP + FP) = 6/9 = 0.667$. **Recall** (also called the true positive rate) is the fraction of frauds that were flagged, $TP/(TP + FN) = 6/10 = 0.6$. The **F1 score** combines them as their harmonic mean, $2PR/(P + R) = 0.632$ (Google ML Crash Course); it is high only when both are.

$$
\text{precision} = \frac{TP}{TP + FP}, \qquad \text{recall} = \frac{TP}{TP + FN}, \qquad F_1 = \frac{2\,TP}{2\,TP + FP + FN}
$$
*None of these uses TN, which is why they are not swamped by the 987 easy legitimate transactions.*

**Animation: Moving the threshold on the same fraud scores**
1. Recall: 1.0, 0.9, 0.6, 0.5, 0.1. A low threshold flags almost everything suspicious and catches every fraud.
2. Precision: 0.069, 0.474, 0.667, 1.0, 1.0. At t = 0.1 the 10 frauds come with 135 false alarms; at t = 0.7 every flag is real but half the frauds slip by.
3. F1: 0.129, 0.621, 0.632, 0.667, 0.182. Raising the threshold trades recall for precision; the right point depends on what a missed fraud costs compared with a false alarm.

**Predict:** Each missed fraud costs the bank about 100 times more than reviewing a false alarm. Which threshold from the figure would you pick: 0.3 or 0.7?

*Answer:* **0.3.** At 0.3 the model misses 1 fraud and raises 10 false alarms; at 0.7 it misses 5 frauds and raises none. With misses 100 times as costly, 1 miss plus 10 reviews (cost about 110 review-units) beats 5 misses (about 500). F1 would have picked 0.7, because it weighs precision and recall equally. Pick the threshold from the costs, on validation data.

To compare models without picking a threshold first, sweep all thresholds. The **ROC curve** (receiver operating characteristic, a name held over from [World War II radar engineering](https://en.wikipedia.org/wiki/Receiver_operating_characteristic), where it measured how well a receiver picked out enemy targets) plots recall against the **false positive rate** $FP/(FP + TN)$. The area under it, **AUC**, is the probability that a randomly chosen positive gets a higher score than a randomly chosen negative (Google ML Crash Course). Our model's AUC is 0.991: across all 10 x 990 = 9,900 fraud and legitimate pairs, the fraud scores higher 99.1 percent of the time.

That sounds near perfect, yet at the threshold that catches every fraud, precision is 0.069. The false positive rate there is only 135/990 = 0.136 because the 990 negatives are a huge denominator. Under heavy imbalance, precision-recall curves show this better (Google ML Crash Course); their area, average precision, is 0.818 here.

For regression, **MSE** is in squared units of $y$, while **RMSE** (its square root) and **MAE** (mean absolute error) are in the units of $y$. Errors (1, -1, 1, -5) give MSE 7, RMSE 2.65 and MAE 2: squaring lets the one big miss dominate.

A probability should also mean what it says. A model is **calibrated** if, among transactions it scores near 0.8, about 80 percent really are fraud ([scikit-learn, probability calibration](https://scikit-learn.org/stable/modules/calibration.html)). Ranking metrics such as AUC ignore this, so check it separately when downstream decisions use the probability itself.

Now the other half of measuring: with small data, a single validation split is a noisy judge. **k-fold cross-validation** splits the training data into $k$ equal parts (folds), trains $k$ times, each time holding out a different fold for validation, and averages the $k$ scores (Goodfellow et al., algorithm 5.1). Every example is used for validation exactly once. A separate test set is still held out for the final evaluation (scikit-learn user guide).

**Animation: 5-fold cross-validation of a degree-3 fit on 30 points**
1. Round 1: train on folds 2 to 5 (24 points), validate on fold 1 (6 points). RMS 0.269.
2. Round 2: fold 2 is held out instead. RMS 0.420. Same model, a different 6 points, a quite different score.
3. After all five rounds: 0.269, 0.420, 0.178, 0.474, 0.216. Mean 0.312, standard deviation 0.116 across folds.

Use it to choose the degree on 30 noisy points from the sine. Mean validation RMS (plus or minus the standard deviation across folds): degree 1, 0.561 (0.085); degree 3, 0.312 (0.116); degree 6, 0.321 (0.122); degree 9, 0.404 (0.044). Degree 3 wins, but its lead over degree 6 is far smaller than the fold-to-fold spread, so the data cannot really tell them apart; the simpler model is the safer pick.

Rare classes need care when splitting. With 10 frauds in 1,000 rows and 5 random folds of 200, in 47 percent of random splits at least one fold contains **no fraud at all**, so its recall is undefined. **Stratified** k-fold keeps each class's proportion in every fold (scikit-learn `StratifiedKFold`): exactly 2 frauds per fold here.

> **warn:** Accuracy on imbalanced data is close to meaningless: always compare it with the "always the majority class" baseline. Report precision and recall (or a PR curve) for the rare class.

> **key:** Choose metrics that match the costs: precision and recall for rare positives, AUC for ranking, RMSE or MAE in the units of $y$. Choose the threshold from the cost of each mistake. Use k-fold (stratified for classes) cross-validation when data are scarce, and still touch the test set once.

**Quiz:** A disease screen is positive for 50 of 10,000 patients. Model A has AUC 0.97; at its chosen threshold it flags 500 patients, 45 of them sick. What are its precision and recall?
A. Precision 0.97, recall 0.97
B. Precision 0.09, recall 0.90
C. Precision 0.90, recall 0.09
D. Precision 0.45, recall 0.90

*Answer:* B. Precision 0.09, recall 0.90. Precision = 45/500 = 0.09: 91 percent of flags are false alarms. Recall = 45/50 = 0.90. A high AUC says the model ranks well, not that its flags are mostly right when positives are this rare.

**Quiz:** You ran 5-fold cross-validation to choose lambda, picked the best value, and want to report expected performance. What should you report?
A. The mean cross-validation score of the chosen lambda
B. The best single fold's score
C. The training score of the final model
D. The score on a test set that was never used for choosing lambda

*Answer:* D. The score on a test set that was never used for choosing lambda. The chosen lambda won partly by luck on those folds, so its cross-validation score is optimistic. The scikit-learn guide keeps a test set aside for exactly this final evaluation.

## Lesson 11: Data pitfalls: leakage, distribution shift and baselines

Most disappointing models are not under- or overfit; they were evaluated wrongly. **Data leakage** means information that would not be available at prediction time was used to build the model. The result is an optimistic validation score and a model that does worse on genuinely new data (scikit-learn, common pitfalls). The general rule: never call `fit` on anything but the training data.

The mild version: standardizing with a mean and standard deviation computed on all rows, test included (lesson 3 said not to). The severe version: any step that looks at the **labels** of held-out rows. A classic example is selecting the features most correlated with the label on the full dataset and only then cross-validating.

**Predict:** 100 examples, 10,000 features of pure random noise, and random labels, so there is nothing to learn and the true accuracy is 50 percent. You keep the 20 features most related to the label (using all 100 rows) and then run 5-fold cross-validation of logistic regression. What accuracy will it report?

*Answer:* About **0.87**. Among 10,000 noise features, some match the 100 labels well by pure chance, and the selection step picked them using the validation rows' labels too. Doing the selection inside each training fold, where it cannot see validation labels, reports **0.48**: chance level, the truth.

```
import numpy as np
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import make_pipeline

rng = np.random.default_rng(0)
X = rng.normal(size=(100, 10_000))   # 10,000 features of pure noise
y = rng.integers(0, 2, size=100)     # random labels: nothing to learn

# Wrong: pick the 20 features most related to y using ALL rows, then cross-validate
X_sel = SelectKBest(f_classif, k=20).fit_transform(X, y)
leaky = cross_val_score(LogisticRegression(), X_sel, y, cv=5)

# Right: selection is a step of the model, refit inside each training fold
pipe = make_pipeline(SelectKBest(f_classif, k=20), LogisticRegression())
honest = cross_val_score(pipe, X, y, cv=5)

print(f"leaky  accuracy: {leaky.mean():.2f}")
print(f"honest accuracy: {honest.mean():.2f}")

# Output:
# leaky  accuracy: 0.87
# honest accuracy: 0.48
```
*Real output (scikit-learn 1.9). make_pipeline chains steps into one estimator, so cross_val_score refits the selector on each training fold only.*

**Animation: Where the preprocessing is fit decides whether the score is honest**
1. Leaky order: the selector is fit on every row, so it has already seen the labels of rows that later act as validation data.
2. Honest order: split first, then fit the selector (or scaler) and the model on the training folds only, and apply them unchanged to the validation fold.
3. A scikit-learn Pipeline enforces the honest order automatically: every step inside it is refit within each training fold.

Leakage also hides in how rows relate. **Group leakage**: several rows come from the same patient, user or device; if the same patient lands in both training and validation, the model can recognize the person instead of learning the disease. Split by group (scikit-learn `GroupKFold` keeps each group on one side). **Time leakage**: on time series, a random split trains on the future to predict the past. Split by time so that validation always comes after training (`TimeSeriesSplit`).

Lesson 6 rested on the **i.i.d. assumption**: training and future data come from the same distribution. Deployment often breaks it, which is called **distribution shift**. Under **covariate shift** the inputs change but the rule linking them to labels does not, for example a classifier trained on photos and then shown cartoons. Under **label shift** the class frequencies change while each class still looks the same, for example a diagnosis model trained before a disease became more common (Dive into Deep Learning, section 4.7). No validation split from the old data can reveal either; monitor live inputs and outcomes.

Finally, always compare with a **baseline** that needs no learning: predict the training mean for regression, or the most frequent class for classification (scikit-learn's `DummyClassifier`, documented under [dummy estimators](https://scikit-learn.org/stable/modules/model_evaluation.html#dummy-estimators)). On the fraud data of lesson 10 that baseline scores 99 percent accuracy. A model that cannot clearly beat it has learned nothing useful, however good its number looks.

> **warn:** Suspiciously good validation results are a bug report until proven otherwise. Check that every preprocessing step was fit on training rows only, that no group or time period straddles the split, and that no feature is recorded after the outcome it predicts.

> **key:** Fit everything (scalers, feature selection, imputation) inside the training fold, ideally with a Pipeline. Split by group or by time when rows are related. Expect distribution shift in deployment, and always report a trivial baseline next to your model.

**Quiz:** A team predicts hospital readmission. Each patient has several visits, and they split the visits randomly into train and validation. Validation AUC is 0.95; on new patients it is 0.70. What is the most likely cause?
A. Visits from the same patient appear on both sides of the split, so validation rewards recognizing patients
B. The learning rate was too high
C. AUC is the wrong metric for readmission
D. The model is underfitting

*Answer:* A. Visits from the same patient appear on both sides of the split, so validation rewards recognizing patients. This is group leakage: patient-specific details let the model match validation visits to training visits of the same person. Splitting by patient (GroupKFold) would have shown the 0.70 before deployment.

**Quiz:** A spam filter trained last year sees a new wave of spam that uses image attachments instead of text. The meaning of 'spam' has not changed, and the share of spam is unchanged. What kind of problem is this?
A. Label shift
B. Covariate shift: the input distribution moved
C. Group leakage
D. Overfitting to the training set

*Answer:* B. Covariate shift: the input distribution moved. The inputs (what spam looks like) changed while the rule from content to label did not: covariate shift. Label shift would be the share of spam changing while each class still looks the same.

**Quiz:** Before splitting, you fill missing values in a column with the mean of the whole dataset. Is that leakage?
A. No, means are harmless
B. Only if the column is the label
C. Yes: the fill value used held-out rows; compute it on the training fold only
D. Only for time series

*Answer:* C. Yes: the fill value used held-out rows; compute it on the training fold only. Imputation is a fitted preprocessing step like scaling. Its fill value should be learned from training rows and reused for validation and test. The effect is usually small for a mean, but the habit matters, and a Pipeline makes it automatic.

## Lesson 12: Build it: a complete training loop in NumPy

Time to put every piece together in about 40 lines of NumPy: synthetic data, a train/validation/test split, standardization fit on the training rows, logistic regression trained by minibatch SGD with an L2 penalty, early stopping on validation loss, and one final evaluation on the test set with precision and recall. Each line maps to a lesson of this course.

The data: 600 points in two classes, each a cloud of two features. The second feature is measured on a scale 40 times larger than the first, on purpose, so that scaling matters. The split is 60/20/20: 360 training, 120 validation and 120 test rows.

```
import numpy as np
rng = np.random.default_rng(6)
n = 600                                   # two overlapping clouds
y = rng.integers(0, 2, n)
X = rng.normal(size=(n, 2)) * [1.0, 40.0] + np.c_[y*1.5, y*60.0]
idx = rng.permutation(n)                  # split 60 / 20 / 20
tr, va, te = idx[:360], idx[360:480], idx[480:]
mu, sd = X[tr].mean(0), X[tr].std(0)      # statistics from TRAIN only
Z = (X - mu) / sd

def loss(w, b, i, lam=0.0):
    p = 1 / (1 + np.exp(-(Z[i] @ w + b)))
    p = np.clip(p, 1e-12, 1 - 1e-12)
    ce = -np.mean(y[i]*np.log(p) + (1-y[i])*np.log(1-p))
    return ce + lam * w @ w
```
*Part 1: data, split, standardization with training statistics only (lessons 3 and 11), and the cross-entropy loss with an optional L2 term (lessons 1 and 8). np.clip avoids taking the log of exactly 0.*

```
w, b = np.zeros(2), 0.0
lr, lam, B, patience = 0.1, 1e-3, 32, 5
best, wait = np.inf, 0
for epoch in range(200):
    order = rng.permutation(tr)           # reshuffle every epoch
    for k in range(0, len(order), B):
        i = order[k:k+B]
        p = 1 / (1 + np.exp(-(Z[i] @ w + b)))
        g = p - y[i]                      # (p - y) per example
        w -= lr * (Z[i].T @ g / len(i) + 2*lam*w)
        b -= lr * g.mean()
    v = loss(w, b, va)
    if epoch % 5 == 0:
        print(epoch, round(loss(w, b, tr), 4), round(v, 4))
    if v < best - 1e-4:
        best, wait, keep = v, 0, (w.copy(), b)
    else:
        wait += 1
        if wait == patience: break
w, b = keep                               # restore best validation weights
pred = (Z[te] @ w + b) > 0                # threshold p = 0.5
tp = np.sum(pred & (y[te] == 1)); fp = np.sum(pred & (y[te] == 0))
fn = np.sum(~pred & (y[te] == 1))
print("stopped at epoch", epoch, "w", w.round(3), "b", round(b, 3))
print("test precision", round(tp/(tp+fp), 3), "recall", round(tp/(tp+fn), 3))
```
*Part 2: minibatch SGD with reshuffling (lesson 4), the (p - y)x gradient plus 2 lam w (lessons 5 and 8), early stopping with patience 5 (lesson 9), then a single test evaluation (lesson 10).*

```
0 0.553 0.5565
5 0.3884 0.4017
10 0.3592 0.3768
15 0.3483 0.3682
20 0.3432 0.3642
25 0.3407 0.3629
30 0.3392 0.3617
35 0.3383 0.3616
stopped at epoch 35 w [1.841 1.488] b 0.078
test precision 0.794 recall 0.885
```
*Real output of the two parts run together (NumPy 2.5). Columns: epoch, training loss, validation loss.*

**Animation: Learning curves: cross-entropy per epoch**
1. Training loss falls fast in the first 10 epochs (0.553 to 0.359), then flattens near 0.338.
2. Validation loss tracks it a little higher and stops improving: its last gain of more than 0.0001 is 0.3617 at epoch 30. Epoch 35 dips to 0.3616, too small to count, so after five such epochs early stopping fires and restores the epoch-30 weights.

Reading the result. The training and validation curves stay close, so this 3-parameter model is not overfitting; early stopping here simply ends training once it stops paying off. On a high-capacity model the validation curve would turn upward, as in lesson 9, and the same code would catch it. On the 120 test rows (61 positives) the model flags 68, of which 54 are right: precision 54/68 = 0.794 and recall 54/61 = 0.885.

**Animation: The learned boundary in the original feature units**
1. Converted back from standardized units, the boundary is x2 = -49.3 x1 + 64.9: a line that separates the two cloud centers.
2. Points above and to the right get p > 0.5. Raising the threshold would slide this line toward the class 1 center, trading recall for precision (lesson 10).

**Predict:** Delete the standardization (use the raw features) and run the same code with learning rate 0.1. What do you expect?

*Answer:* Training breaks. The second feature's scale of about 40 makes its curvature roughly 1,600 times larger (40 squared, lesson 3), so a step of 0.1 is far above the stability limit along it. In our run the training loss jumps to 6.2 at epoch 0 and then swings between about 2.7 and 10.4 from epoch to epoch (the printed epochs 5, 10 and 15 show 7.4, 7.1 and 7.5), early stopping fires at epoch 17 on noise, and test precision falls to 0.64.

> **key:** A complete training loop is: split, fit preprocessing on train, shuffle each epoch, step on minibatch gradients plus the penalty gradient, watch validation loss, keep the best weights, and evaluate on test once. Many bugs in later, bigger models are violations of one of these steps.

**Quiz:** Someone runs this code with lam = 1.0 instead of 0.001. Validation loss stalls at about 0.63 and the weights end near (0.13, 0.13). What happened?
A. The penalty dominates the loss, shrinking the weights so much that predictions stay near 0.5: underfitting
B. The model overfits because lambda is large
C. Early stopping fired too late
D. The data were not shuffled

*Answer:* A. The penalty dominates the loss, shrinking the weights so much that predictions stay near 0.5: underfitting. With $\lambda = 1$ the term $\lambda\lVert w\rVert^2$ outweighs the gain from fitting, so the weights stay tiny, every $p$ stays near 0.5, and the loss stays close to $\ln 2 = 0.693$. Strong regularization trades variance for bias, and here bias wins. Choose $\lambda$ on validation data.

**Quiz:** A teammate deletes the line w, b = keep, so the test evaluation uses the weights from epoch 35 instead of the saved epoch-30 copy. What changes in this run, and when would it matter?
A. Almost nothing here, since validation loss barely moved after epoch 30; on a model whose validation loss turns upward, it would test the overfit weights early stopping was meant to avoid
B. The test precision becomes undefined
C. Training would never stop
D. Standardization would start using test statistics

*Answer:* A. Almost nothing here, since validation loss barely moved after epoch 30; on a model whose validation loss turns upward, it would test the overfit weights early stopping was meant to avoid. Early stopping has two halves: stop, and return the best saved copy. Here epochs 30 to 35 differ by under 0.0001 in validation loss, so the weights are nearly the same. On a high-capacity model the last patience epochs are exactly the ones where validation loss rose (lesson 9), so skipping the restore keeps the worse weights.

**Quiz:** A teammate computes mu and sd on all 600 rows instead of the training rows. The test precision barely changes. Why is it still a bug?
A. It is not a bug, since the effect is small
B. It makes training slower
C. It changes the decision threshold
D. Test rows influenced the model, so the test score is no longer a clean estimate; on other data or steps the leak can be large

*Answer:* D. Test rows influenced the model, so the test score is no longer a clean estimate; on other data or steps the leak can be large. Preprocessing fit on held-out rows is leakage (lesson 11). For a mean and standard deviation on 600 similar rows the effect happens to be small, but the test score is no longer computed on data the pipeline never saw, and the same habit with feature selection inflated accuracy from 0.48 to 0.87.

## Sources

- [Goodfellow, Bengio, Courville: Deep Learning, ch. 4 Numerical Computation](https://www.deeplearningbook.org/contents/numerical.html)
- [Deep Learning, ch. 5 Machine Learning Basics](https://www.deeplearningbook.org/contents/ml.html)
- [Deep Learning, ch. 6 Deep Feedforward Networks (cost functions)](https://www.deeplearningbook.org/contents/mlp.html)
- [Deep Learning, ch. 7 Regularization (weight decay, early stopping)](https://www.deeplearningbook.org/contents/regularization.html)
- [Deep Learning, ch. 8 Optimization for Training Deep Models](https://www.deeplearningbook.org/contents/optimization.html)
- [Stanford CS229 lecture notes (linear and logistic regression)](https://cs229.stanford.edu/main_notes.pdf)
- [Stanford CS231n: Optimization and gradient descent](https://cs231n.github.io/optimization-1/)
- [Google ML Crash Course: Gradient descent](https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent)
- [scikit-learn example: Underfitting vs. Overfitting](https://scikit-learn.org/stable/auto_examples/model_selection/plot_underfitting_overfitting.html)
- [Zhang et al. (2016), Understanding deep learning requires rethinking generalization](https://arxiv.org/abs/1611.03530)
- [Belkin et al. (2018), Reconciling modern machine learning practice and the bias-variance trade-off](https://arxiv.org/abs/1812.11118)
- [Loshchilov and Hutter (2017), Decoupled Weight Decay Regularization](https://arxiv.org/abs/1711.05101)
- [Google ML Crash Course: Normalization (z-score scaling)](https://developers.google.com/machine-learning/crash-course/numerical-data/normalization)
- [scikit-learn: Preprocessing data (StandardScaler, OneHotEncoder)](https://scikit-learn.org/stable/modules/preprocessing.html)
- [Stanford CS231n: Linear classification (softmax, numeric stability)](https://cs231n.github.io/linear-classify/)
- [PyTorch: torch.nn.CrossEntropyLoss](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html)
- [scikit-learn example: bias-variance decomposition](https://scikit-learn.org/stable/auto_examples/ensemble/plot_bias_variance.html)
- [scikit-learn: Linear models (lasso objective)](https://scikit-learn.org/stable/modules/linear_model.html)
- [Google ML Crash Course: Thresholds and the confusion matrix](https://developers.google.com/machine-learning/crash-course/classification/thresholding)
- [Google ML Crash Course: Accuracy, precision, recall](https://developers.google.com/machine-learning/crash-course/classification/precision-and-recall)
- [Google ML Crash Course: ROC and AUC](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc)
- [scikit-learn: Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)
- [scikit-learn: Common pitfalls (data leakage)](https://scikit-learn.org/stable/common_pitfalls.html)
- [Dive into Deep Learning, 4.7 Environment and distribution shift](https://d2l.ai/chapter_linear-classification/environment-and-distribution-shift.html)
