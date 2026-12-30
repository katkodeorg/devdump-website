# Calculus and gradients: from slopes to backpropagation

Build derivatives from secant slopes, chain them, integrate, extend to gradients, Hessians and Jacobians, use them for gradient descent, and compute them efficiently with backpropagation.

ML foundations · Foundation · 9 lessons · about 120 minutes · https://devdump.katkode.com/courses/study-calculus-and-gradients

## What you will learn

- Explain a derivative as a local rate of change and use it for a linear approximation
- Compute derivatives of nested functions with the chain rule, including sigmoid, ReLU and softplus
- Compute an integral as a limit of sums and with the fundamental theorem, and read a density's area as a probability
- Compute a gradient and explain why its negative is the steepest descent direction
- Apply the multivariable chain rule by summing over paths, including fan-out in a graph
- Choose a stable learning rate for gradient descent and recognise divergence
- Use the Hessian to classify critical points and predict the largest stable learning rate
- Compute the Jacobians of a layer and explain why backprop uses vector-Jacobian products
- Run a forward and backward pass by hand on a small computational graph and check it numerically

## Lesson 1: A derivative is the slope you see when you zoom in

Training a neural network means adjusting millions of numbers (the **parameters**) so that one number, the **loss**, goes down. The loss measures how wrong the model is. The question every training step must answer is: if I nudge this parameter a little, does the loss go up or down, and by how much? That rate of change is a **derivative**, and this course builds it up from scratch.

Start with the smallest possible example: $f(x) = x^2$ at the point $x = 3$, where $f(3) = 9$. Pick a second point a distance $h$ away and draw the straight line through both points. That line is a **secant**, and its slope is rise over run:

$$
\text{slope}(h) = \frac{f(3+h) - f(3)}{h} = \frac{(3+h)^2 - 9}{h} = 6 + h
$$
*The secant slope for f(x) = x^2 at x = 3, simplified by expanding the square.*

**Predict:** Compute the secant slope for $h = 1$, $h = 0.1$ and $h = 0.01$. What number is it heading toward?

*Answer:* $7$, then $6.1$, then $6.01$. The slope approaches **6**. As $h$ shrinks, the two points merge and the secant turns into the **tangent line**, the line that just touches the curve at $x = 3$. Its slope, 6, is the derivative $f'(3)$.

**Animation: Secant lines turning into the tangent of x^2 at x = 3**
1. With h = 2 the secant joins (3, 9) and (5, 25). Its slope is 8, steeper than the curve at x = 3 because x^2 keeps bending upward.
2. h = 1: slope 7. The second point slides toward x = 3 and the secant tilts down.
3. h = 0.1: slope 6.1. Near x = 3 the secant and the curve are almost indistinguishable.
4. The limit as h goes to 0 is the tangent with slope exactly 6. Drag h yourself: the secant always has slope 6 + h.

The general definition just says the same thing for any function and any point: the derivative is the limit of the secant slope as the gap goes to zero. It exists when that limit exists (a function with a sharp corner, like the absolute value $|x|$ at 0, a V shape, has no single tangent there). Two notations name the same thing: $f'(x)$, read "f prime of x", and $df/dx$, a tiny change in $f$ divided by the tiny change in $x$ that caused it. The word lim, short for limit, means the value the fraction settles toward as $h$ shrinks to 0.

$$
f'(x) = \frac{df}{dx} = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
$$
*In words: f prime of x, also written d f over d x, is the limit, as h goes to 0, of f of x plus h minus f of x, all over h.*

Why this matters for learning: the derivative is a **local linear approximation**. Close to $x$, the function behaves like its tangent line, so a small change $\Delta x$ changes the output by about $f'(x)\,\Delta x$. For $x^2$ at 3, moving to 3.1 predicts $9 + 6 \times 0.1 = 9.6$; the true value is $9.61$. The sign of $f'$ says which way is uphill and its size says how sensitive the output is.

$$
f(x + \Delta x) \approx f(x) + f'(x)\,\Delta x
$$
*Accurate for small steps; the error grows with the square of the step for smooth functions. For x^2 at 3 it is exactly the step squared, since 3 plus s, squared, expands to 9 plus 6s plus s squared: a step of 0.1 misses by 0.01.*

> **warn:** The derivative is not the change in $f$ over a big step. It is a rate at one point. For $x^2$ at 3, a step of $+2$ actually raises $f$ by 16, not $6 \times 2 = 12$, because the slope itself changes along the way. This is exactly why **gradient descent**, the training method that repeatedly moves every parameter a small step downhill (lesson 6), takes small steps.

> **key:** $f'(x)$ answers: if I nudge $x$ by a tiny amount, how many times that amount does $f$ change? Positive means $f$ rises to the right, negative means it falls, zero means the tangent is flat.

**Quiz:** A loss $L(w)$ has derivative $L'(w) = -4$ at the current weight. Which small change to $w$ lowers the loss?
A. Decrease w, because the derivative is negative
B. Increase w slightly: the slope is negative, so L falls as w grows
C. Neither: a negative derivative means you are at a minimum
D. Any change, because the loss is already decreasing over time

*Answer:* B. Increase w slightly: the slope is negative, so L falls as w grows. A negative slope means $L$ goes down as $w$ goes up, so a small increase in $w$ lowers $L$ by about $4$ times the step. A minimum is where the derivative is zero, not negative.

**Quiz:** Using only the tangent line of $f(x) = x^2$ at $x = 3$, what do you predict for $f(3.5)$, and is the true value higher or lower?
A. Predict 12; the true value 12.25 is higher because x^2 curves upward
B. Predict 12.25; it is exact
C. Predict 12; the true value is lower
D. Predict 9.5; derivatives add to the input

*Answer:* A. Predict 12; the true value 12.25 is higher because x^2 curves upward. $9 + 6 \times 0.5 = 12$. The true value is $12.25$. Since $x^2$ bends upward, the tangent line sits below the curve, so the linear prediction undershoots.

## Lesson 2: Derivative rules and the chain rule for nested functions

Taking limits by hand every time is slow, so we use a few rules that follow from the definition. With them you can differentiate any expression built from simple pieces. These are the ones machine learning uses constantly:

- **Power**: $\frac{d}{dx} x^n = n x^{n-1}$, so $x^2$ has derivative $2x$ (and at 3 that is 6, matching lesson 1).
- **Constant multiple and sum**: $\frac{d}{dx}(a\,f + g) = a\,f' + g'$.
- **Product**: $(f g)' = f' g + f g'$.
- **Quotient**: $(f/g)' = (f'g - f g')/g^2$ wherever $g \neq 0$. For $x/(x^2 + 1)$ at $x = 2$: $(1 \cdot 5 - 2 \cdot 4)/5^2 = -0.12$.
- **Exponential and log**: $\frac{d}{dx} e^x = e^x$ and $\frac{d}{dx} \ln x = 1/x$.

Here $e$ is Euler's number, about 2.718: the one base whose exponential curve has a slope equal to its own height everywhere. The log rule is for the logarithm with base $e$, called the natural log.

Models are not single functions, they are functions of functions: a **layer** (weighted sums of its inputs) feeds an **activation** (a fixed nonlinear function, such as the sigmoid below, applied to each sum), which feeds another layer, which feeds the loss. For a composition $f(g(x))$, the **chain rule** says the rates multiply. If $u = g(x)$ changes 3 times as fast as $x$, and $f$ changes 14 times as fast as $u$, then $f$ changes $3 \times 14 = 42$ times as fast as $x$.

$$
\frac{d}{dx} f(g(x)) = f'(g(x))\, g'(x) \qquad \text{or} \qquad \frac{df}{dx} = \frac{df}{du}\,\frac{du}{dx}
$$
*In words: the derivative of f of g of x is the outer derivative, evaluated at the inner value g(x), times the inner derivative. With u = g(x), the rate of f per u times the rate of u per x gives the rate of f per x.*

Worked example: $f(x) = (3x + 1)^2$ at $x = 2$. Name the inner piece $u = 3x + 1$, so the outer piece is $f = u^2$. Evaluate forward first, then multiply the local rates. The trace below does exactly this and then checks the answer numerically.

**Animation: Chain rule for (3x + 1)^2 at x = 2, step by step**
1. Forward: the inner function turns x = 2 into u = 7.
2. Forward: the outer function squares u, giving f = 49.
3. Local rate of the outer piece: d(u^2)/du = 2u = 14, evaluated at the u we just computed.
4. Local rate of the inner piece: d(3x + 1)/dx = 3, the same everywhere.
5. Chain rule: multiply the local rates. df/dx = 14 x 3 = 42.
6. A centered finite difference (the secant slope from x minus h to x plus h, with h = 0.00001) agrees to nine decimal places (42.0000000009), a cheap way to catch a wrong derivative.

> **warn:** A common slip is evaluating the outer derivative at $x$ instead of at the inner value. Here $f'(u) = 2u$ must use $u = 7$, giving 14, not $2 \times 2 = 4$. That is why the forward values are computed and stored first: the backward step needs them.

Now a function every ML engineer meets: the **sigmoid** $\sigma(z) = 1 / (1 + e^{-z})$, which squashes any number into a value between 0 and 1, never quite reaching either end. Applying the chain rule to it gives a famously tidy result: its derivative can be written using its own output.

$$
\sigma(z) = \frac{1}{1 + e^{-z}}, \qquad \sigma'(z) = \sigma(z)\,\bigl(1 - \sigma(z)\bigr)
$$
*In words: the sigmoid is 1 over the quantity 1 plus e to the minus z, and its slope is the sigmoid times 1 minus the sigmoid.*

Here is where that comes from. Write $\sigma = 1/u$ with the inner piece $u = 1 + e^{-z}$. The outer rate is $-1/u^2$ (the power rule with $n = -1$). The inner rate is $-e^{-z}$ (the chain rule once more: the derivative of $e^{-z}$ is $e^{-z}$ times the derivative of $-z$, which is $-1$). The two minus signs cancel, so $\sigma'(z) = e^{-z} / u^2$. Split that into $1/u$ times $e^{-z}/u$. The first factor is $\sigma$. Since $u = 1 + e^{-z}$, the top $e^{-z}$ equals $u - 1$, so the second is $(u - 1)/u = 1 - 1/u$, which is $1 - \sigma$. (The quotient rule, with top 1 and bottom $u$, gives the same $e^{-z}/u^2$ in one step.)

$$
\sigma'(z) = \left(-\frac{1}{u^2}\right)\left(-e^{-z}\right) = \frac{1}{u}\cdot\frac{u - 1}{u} = \sigma(z)\,\bigl(1 - \sigma(z)\bigr), \qquad u = 1 + e^{-z}
$$
*Outer rate times inner rate, then e to the minus z is rewritten as u minus 1, so the result splits into sigma times one minus sigma.*

**Predict:** At $z = 1$, $\sigma(1) \approx 0.7311$. At $z = 5$, $\sigma(5) \approx 0.9933$. Before reading on, estimate $\sigma'$ at each point using $\sigma(1 - \sigma)$.

*Answer:* At $z = 1$: $0.7311 \times 0.2689 \approx 0.1966$. At $z = 5$: $0.9933 \times 0.0067 \approx 0.0066$, about 30 times smaller. Once the sigmoid **saturates** (flat near 0 or 1), its slope is almost zero, and by the chain rule that tiny factor multiplies everything passing through it.

**Animation: Sigmoid and its derivative: the slope vanishes in the flat tails**
1. The sigmoid rises fastest at z = 0, where its slope is 0.25, the largest it ever gets.
2. Its derivative is a bump centered at 0. At z = 1 the slope is about 0.197.
3. At z = 5 the curve is nearly flat and the slope is about 0.007. Gradients that flow through a saturated sigmoid get multiplied by this tiny number.

Two more activations come up constantly. The **ReLU** (rectified linear unit, where rectified means negative values are cut to zero) is $\max(0, z)$. Its derivative is 1 for $z > 0$ and 0 for $z < 0$, but at $z = 0$ it has a corner, like $|x|$, and no single tangent. A **subgradient** at a corner is the slope of any line through the corner that stays on or below the graph; for ReLU at 0, every slope from 0 to 1 qualifies. The documentation of PyTorch (a Python library for deep learning, lesson 9) says that at such a point of a function that bends upward, its autograd engine (the part that computes derivatives automatically, lesson 9) uses the subgradient of minimum norm, the one closest to zero. For ReLU at exactly 0 that is 0.

The **softplus** $\zeta(z) = \ln(1 + e^z)$ is, as Goodfellow, Bengio and Courville put it in their textbook Deep Learning, a smoothed or softened version of $\max(0, z)$, which is where the name comes from. The chain rule gives its derivative in two lines: the outer piece $\ln u$ has rate $1/u$ with $u = 1 + e^z$, and the inner piece has rate $e^z$. So $\zeta'(z) = e^z / (1 + e^z)$. Multiply top and bottom by $e^{-z}$ and you get $1/(e^{-z} + 1)$, which is exactly the sigmoid. At $z = 1$ the slope of softplus is $\sigma(1) \approx 0.7311$. A close relative of the sigmoid, **tanh** (hyperbolic tangent) $\tanh(z) = (e^z - e^{-z})/(e^z + e^{-z})$, squashes into $(-1, 1)$; the quotient rule gives $\tanh'(z) = 1 - \tanh^2(z)$, which is 1 at $z = 0$.

**Animation: ReLU, its smooth cousin softplus, and the slope of softplus**
1. ReLU is flat at 0 for negative z and has slope 1 for positive z. At z = 0 the two pieces meet in a corner, so there is no derivative there; PyTorch uses 0.
2. Softplus follows ReLU far from 0 but rounds off the corner. At z = 0 it equals ln 2, about 0.693, instead of 0.
3. The slope of softplus at every z is the sigmoid: near 0 on the left, 1 on the right, 0.731 at z = 1. It is the smooth version of ReLU's jump from slope 0 to slope 1.

> **key:** Chain rule: the derivative of a pipeline is the **product of the local derivatives** of its stages, each evaluated at the value that stage actually saw. Backpropagation is this rule applied systematically.

**Quiz:** A network stacks 4 sigmoid units in a chain, each operating near $z = 0$ where its slope is at most 0.25. Ignoring the weights, by what factor at most can the sigmoids scale a gradient flowing from the end back to the start?
A. 0.25 + 0.25 + 0.25 + 0.25 = 1, so nothing changes
B. 0.25, because only the last sigmoid matters
C. 0.25^4, which is about 0.0039
D. 4, because each sigmoid adds its slope

*Answer:* C. 0.25^4, which is about 0.0039. The chain rule multiplies local derivatives, so the factor is at most $0.25^4 \approx 0.0039$. Products of numbers below 1 shrink quickly with depth, one reason deep sigmoid networks were hard to train (the vanishing gradient problem).

**Quiz:** Someone computes $\frac{d}{dx}\ln(x^2 + 1)$ at $x = 1$ and gets $1/2$. What went wrong?
A. Nothing; 1/2 is correct
B. They used 1/u with u = 2 but forgot to multiply by du/dx = 2x = 2; the answer is 1
C. They should have used 1/x, giving 1
D. The log has no derivative at 1

*Answer:* B. They used 1/u with u = 2 but forgot to multiply by du/dx = 2x = 2; the answer is 1. Outer: $d\ln(u)/du = 1/u = 1/2$ at $u = 2$. Inner: $du/dx = 2x = 2$. The chain rule multiplies them: $1/2 \times 2 = 1$. Forgetting the inner factor is the most common chain-rule error.

**Quiz:** What is the derivative of softplus $\ln(1 + e^z)$ at $z = 0$?
A. 0, because ReLU has slope 0 to the left of 0
B. 1, because softplus is a version of ReLU
C. 0.5, because the slope of softplus is the sigmoid and $\sigma(0) = 0.5$
D. About 0.693, the value of softplus at 0

*Answer:* C. 0.5, because the slope of softplus is the sigmoid and $\sigma(0) = 0.5$. The chain rule gives $\zeta'(z) = e^z/(1 + e^z) = \sigma(z)$, and $\sigma(0) = 1/2$. 0.693 is $\ln 2$, the height of softplus at 0, not its slope. Unlike ReLU, softplus has no corner, so its slope at 0 is well defined.

## Lesson 3: Integrals: accumulated change and area under a curve

Derivatives answer: how fast is something changing right now? The opposite question is just as common: given the rate at every moment, how much has built up in total? A car's speedometer reading over time gives the distance traveled; a probability density gives the chance of landing in a range. Both are **integrals**. Start small: how much area lies under the line $f(x) = 2x$ between $x = 0$ and $x = 3$?

The shape is a triangle with base 3 and height 6, so the answer is $\frac{1}{2} \cdot 3 \cdot 6 = 9$. But curved shapes have no such formula, so use a method that works for any curve: cut the range into $n$ strips of width $\Delta x = 3/n$, approximate each strip by a rectangle, and add the areas. A **left sum** takes each rectangle's height from the strip's left edge; a **right sum** uses the right edge. Such sums are called **Riemann sums**, after the nineteenth century German mathematician Bernhard Riemann.

**Predict:** With $n = 3$ strips of width 1, the left edges are $x = 0, 1, 2$ and the right edges are $x = 1, 2, 3$. What are the left and right sums for $f(x) = 2x$?

*Answer:* Left: heights $0, 2, 4$, so $1 \cdot (0 + 2 + 4) = 6$. Right: heights $2, 4, 6$, so $12$. The true area 9 lies between them. Since $2x$ rises, left rectangles undershoot and right ones overshoot. With 6 strips the sums are 7.5 and 10.5, with 30 strips 8.7 and 9.3: both squeeze toward 9.

**Animation: Left rectangles under f(x) = 2x converging to the area 9**
1. n = 3: the rectangle tops form a staircase under the line, with heights 0, 2 and 4. Their total area is 6.
2. n = 6: the steps are half as wide and hug the line more closely. The left sum rises to 7.5.
3. n = 30: the staircase is almost the line itself, and the left sum is 8.7. As n grows without limit the sum reaches 9 exactly.
4. The green curve is the area from 0 up to each x: A(x) = x^2, reaching 9 at x = 3. The height of the blue line, 2x, is how fast that area grows, which is A'(x).

**Animation: Left and right sums for the area under 2x from 0 to 3**
1. 3 strips: left 6, right 12. They bracket the true area 9 but are far from it.
2. 6 strips: left 7.5, right 10.5. The gap between them halved when the strips halved.
3. 30 strips: left 8.7, right 9.3. The gap is 0.6, one tenth of the 3-strip gap.

The limit of these sums as the strips get infinitely thin is the **definite integral**, written $\int_a^b f(x)\,dx$. As Grant Sanderson's 3Blue1Brown lesson explains, the symbol $\int$ is a stretched S, for sum; $a$ and $b$ are the ends of the range; and $dx$ is the strip width, shrinking toward 0. Each term $f(x)\,dx$ is one thin rectangle.

Now the key observation from the last scene of the plot. Call $A(x)$ the area under $2t$ from 0 up to $x$. Widen the range by a sliver $dx$ and the area grows by a thin strip of height $2x$, so $A$ grows at rate $2x$: the derivative of the accumulated area is the curve itself. Lesson 2 told you which function has derivative $2x$: it is $x^2$. This link, that integration undoes differentiation, is the **fundamental theorem of calculus**.

$$
\int_a^b f(x)\,dx = F(b) - F(a) \quad \text{whenever } F'(x) = f(x), \qquad \int_0^3 2x\,dx = 3^2 - 0^2 = 9
$$
*F is called an antiderivative of f: any function whose derivative is f. Adding a constant to F changes nothing, because it cancels in F(b) minus F(a).*

Reading the derivative rules of lesson 2 backward gives an **antiderivative** table for the functions this course has met:

- $x^n$ has antiderivative $x^{n+1}/(n+1)$, for any $n \neq -1$.
- $1/x$ (the $n = -1$ case) has antiderivative $\ln x$, for $x > 0$. So $\int_1^e \frac{1}{x}\,dx = \ln e - \ln 1 = 1$.
- $e^x$ is its own antiderivative, so $\int_0^1 e^x\,dx = e - 1 \approx 1.71828$.

Each line can be checked by differentiating the right side.

Why ML needs this. A continuous random quantity, such as a measurement with noise, is described by a **probability density** $p(x)$. The density is not itself a probability: the probability that $x$ lands in $[a, b]$ is the area $\int_a^b p(x)\,dx$. A valid density is never negative and has total area $\int p(x)\,dx = 1$. The **expectation** (average value) of some $f(x)$ is $\int p(x) f(x)\,dx$, the integral version of a weighted average. These definitions are from chapter 3 of the Deep Learning textbook.

$$
p(x) = \frac{1}{\sqrt{2\pi}}\, e^{-x^2/2}, \qquad \int_{-1}^{1} p(x)\,dx \approx 0.6827, \qquad \int_{-\infty}^{\infty} p(x)\,dx = 1
$$
*The standard normal density, the bell curve. Most functions, this one included, have no antiderivative written with familiar functions, so these areas are computed numerically.*

**Animation: Area under the standard normal density over wider ranges**
1. About 68.3 percent of the area lies within 1 of the center. That is the probability that a standard normal value lands there.
2. Widening the range adds area quickly at first: 0.9545 within 2, then 0.9973 within 3.
3. From -8 to 8 the numerical area is 1.0000 to many digits: the whole density integrates to 1, as every density must. Computed with the trapezoid rule, 2000 strips per range.

To compute an integral numerically, the **trapezoid rule** improves on rectangles by joining neighboring points with straight lines, so each strip is a trapezoid whose area is the strip width times the average of its two edge heights. It is the average of the left and right sums, and because $2x$ is a straight line the trapezoids fit it exactly (the average of 8.7 and 9.3 is 9). On a curve it is still approximate, and halving the strip width cuts its error by about four. NumPy implements it as `numpy.trapezoid` (versions before 2.0 call it `numpy.trapz`):

```
import numpy as np

x = np.linspace(0, 1, 11)              # 10 strips of width 0.1
print(np.trapezoid(np.exp(x), x))       # area under e^x from 0 to 1
x = np.linspace(0, 1, 101)             # 100 strips
print(np.trapezoid(np.exp(x), x))
print(np.e - 1)                        # exact: e^1 - e^0

z = np.linspace(-1, 1, 2001)           # standard normal density
p = np.exp(-z**2 / 2) / np.sqrt(2 * np.pi)
print(np.trapezoid(p, z))              # P(-1 <= Z <= 1)
```
*Output: 1.7197134913893146, 1.7182961474504175, 1.718281828459045, 0.6826894518086306. Ten times more strips made the error 100 times smaller (0.00143 to 0.0000143).*

> **warn:** A density value is not a probability, so it can be larger than 1. A density squeezed onto a narrow range must be tall to keep its total area at 1: spread evenly over an interval of width 0.5, its height is 2. Only areas under a density are probabilities.

> **key:** An integral adds up infinitely many thin slices $f(x)\,dx$. To evaluate one, find an antiderivative and subtract its values at the ends; when no antiderivative is available, add up trapezoids numerically.

**Quiz:** A density is $p(x) = 2x$ on $[0, 1]$ and 0 elsewhere. What is the probability that $x$ lands in $[0, 0.5]$?
A. 0.5, because the range is half of [0, 1]
B. 1, because p(0.5) = 1
C. 0.25, the area $0.5^2 - 0^2$
D. 0.75, because the density is larger on the right half

*Answer:* C. 0.25, the area $0.5^2 - 0^2$. The probability is the area $\int_0^{0.5} 2x\,dx = x^2$ evaluated from 0 to 0.5, which is $0.25$. The density's value at a point, $p(0.5) = 1$, is not a probability. Half the range gets only a quarter of the area because the density is low near 0. Check: $\int_0^1 2x\,dx = 1$, so this is a valid density.

**Quiz:** The left sum for $\int_0^3 2x\,dx$ with 30 strips is 8.7 and the right sum is 9.3. A colleague says more strips can never fix the left sum, because each rectangle sits under the line. Who is right?
A. The colleague: the left sum stays below 9 forever, so the limit is less than 9
B. Neither: the limit depends on whether left or right edges are used
C. The left sum is 8.7 for every n
D. The limit is still 9: each sum is below 9, but the shortfall shrinks toward 0 as n grows

*Answer:* D. The limit is still 9: each sum is below 9, but the shortfall shrinks toward 0 as n grows. With $n$ strips the left sum misses by a total of $9/n$ (3 for $n = 3$, 0.3 for $n = 30$). Every finite sum is below 9, but the limit is exactly 9. For a smooth curve, left, right and trapezoid sums all converge to the same integral.

## Lesson 4: Many inputs: partial derivatives and the gradient vector

A real loss depends on many parameters at once. Take a two-parameter toy loss $f(x, y) = x^2 + 3y^2$, a bowl that is steeper in $y$ than in $x$. Its lowest point is $(0, 0)$. We will stand at $(x, y) = (2, 1)$, where $f = 4 + 3 = 7$.

A **partial derivative** asks the one-variable question while freezing all the others. The curly d, read "partial", marks it: $\partial f / \partial x$ treats $y$ as a constant and differentiates in $x$; $\partial f / \partial y$ does the reverse. Each is an ordinary derivative along one axis.

$$
\frac{\partial f}{\partial x} = 2x = 4, \qquad \frac{\partial f}{\partial y} = 6y = 6 \qquad \text{at } (2, 1)
$$
*In words: at the point (2, 1), the slope along x is 2x, which is 4, and the slope along y is 6y, which is 6.*

Stack the partials into a vector and you get the **gradient**, written $\nabla f$ (read "grad f"). For a function of $n$ parameters it has $n$ entries, one per parameter. Here $\nabla f(2, 1) = (4, 6)$.

**Animation: The bowl x^2 + 3y^2 sampled on a grid**
1. Each cell is f(x, y). The minimum 0 sits at the center; values grow faster moving up or down (y) than left or right (x), because of the 3 in front of y^2.
2. Our point (2, 1) has f = 7.
3. Freeze y = 1 and look along the row. The neighbors are 4 at x = 1 and 12 at x = 3, so the centered estimate of the x slope is (12 - 4) / 2 = 4, matching 2x.
4. Freeze x = 2 and look along the column. The neighbors are 4 at y = 0 and 16 at y = 2, so the y slope is (16 - 4) / 2 = 6, matching 6y. The gradient is (4, 6).

What does the gradient vector mean geometrically? Move from $(2, 1)$ a tiny distance in some unit direction $u$. The rate at which $f$ changes is the **directional derivative**. Here is how to compute it: after walking a distance $t$ you stand at $x = 2 + t u_1$, $y = 1 + t u_2$, so by the multivariable chain rule (the next lesson derives it: when two inputs move at once, their effects add) $f$ changes at rate $\partial f/\partial x$ times $u_1$ plus $\partial f/\partial y$ times $u_2$. That sum is the **dot product** of the gradient with the direction (multiply matching entries and add: $(4, 6) \cdot (1, 0) = 4$). The length of a vector $v$, written $\|v\|$ with double bars, is $\sqrt{v_1^2 + v_2^2}$, and a unit direction has length 1:

$$
D_u f = \nabla f \cdot u = \|\nabla f\|\,\|u\| \cos\theta
$$
*The left side is the directional derivative along u. A dot product also equals the two lengths multiplied together times the cosine of theta, the angle between u and the gradient (a geometry fact, from the law of cosines). With u of length 1, this is largest when theta = 0, where the cosine is 1.*

**Predict:** At $(2, 1)$ with $\nabla f = (4, 6)$: walking due east $u = (1, 0)$ raises $f$ at rate 4 and due north $(0, 1)$ at rate 6. Is there a direction steeper than 6?

*Answer:* Yes. The dot product is maximized when $u$ points along the gradient itself: $u = (4, 6)/\sqrt{52} \approx (0.555, 0.832)$, giving a rate equal to the length of the gradient, $\sqrt{4^2 + 6^2} = \sqrt{52} \approx 7.21$. A step of 0.01 that way raises $f$ by 0.0723 in reality versus 0.0721 predicted. Walking the opposite way lowers $f$ fastest, at rate $-7.21$.

**Animation: Rate of change of f at (2, 1) for different unit directions**
1. Moving along an axis gives back the partial derivatives: 4 east and 6 north.
2. The 45 degree diagonal does better, about 7.07, because it combines both partials.
3. Pointing exactly along the gradient gives the maximum, the gradient's length sqrt(52) = 7.21. Perpendicular to it, f does not change at all (that is the contour line, the curve where f keeps one value, like a height line on a map).
4. Against the gradient, f falls at rate 7.21, the steepest possible descent. Shown as its magnitude; the actual rate is negative.

> **key:** The gradient points in the direction of **steepest ascent**, and its length is that steepest rate. So $-\nabla f$ is the direction of steepest descent, the direction every gradient-based **optimizer** (the algorithm that updates the parameters during training) starts from.

> **warn:** Steepest descent is a local statement. $-\nabla f(2, 1) = (-4, -6)$ does not point at the minimum $(0, 0)$, which lies in direction $(-2, -1)$. In an elongated bowl the gradient mostly points across the narrow valley, which is why plain gradient descent (repeatedly stepping against the gradient, lesson 6) zig-zags.

**Quiz:** A model has 7 billion parameters and a scalar loss. How many numbers are in the gradient of the loss?
A. 1, because the loss is a single number
B. 7 billion, one partial derivative per parameter
C. About 49 billion billion (7 billion squared), one per pair of parameters
D. It depends on the batch size

*Answer:* B. 7 billion, one partial derivative per parameter. The gradient has one entry per input to the function: here, one partial derivative per parameter. Pairs of parameters appear in the matrix of second derivatives (the Hessian: each entry differentiates one partial derivative again with respect to another parameter; lesson 7), which is far too large to form for such models.

**Quiz:** At some point the gradient of a loss is $(0, 0)$. What can you conclude?
A. It is the global minimum
B. It is a local minimum
C. It is a critical point (for example a minimum, a maximum, or a saddle); the gradient alone cannot tell which
D. The loss must be constant everywhere

*Answer:* C. It is a critical point (for example a minimum, a maximum, or a saddle); the gradient alone cannot tell which. A local minimum is lower than every nearby point; the global minimum is the lowest point anywhere. A zero gradient only says that no direction has a slope, as measured by first derivatives. Points like that are called critical points. $x^2 - y^2$ at the origin has zero gradient but is a saddle: it rises along $x$ and falls along $y$. Lesson 7 shows how second derivatives tell these apart.

## Lesson 5: The multivariable chain rule: summing over every path

Lesson 2's chain rule handles a pipeline where each value feeds exactly one next step. Real computations branch: one parameter can affect the loss through several routes at once. Tiny example: $f = u \cdot v$, where both $u = t^2$ and $v = 3t$ depend on a single input $t$. At $t = 2$: $u = 4$, $v = 6$ and $f = 24$. How fast does $f$ change with $t$?

Follow each route separately with the one-variable rule, holding the other route fixed. Through $u$: the partial derivative $\partial f/\partial u = v = 6$ (lesson 4's partial derivative, $v$ held constant), times $du/dt = 2t = 4$, gives 24. Through $v$: $\partial f/\partial v = u = 4$, times $dv/dt = 3$, gives 12.

**Predict:** The route through $u$ contributes 24 and the route through $v$ contributes 12. What is $df/dt$ at $t = 2$? Check it by substituting: $f = t^2 \cdot 3t$.

*Answer:* **36**, the sum. Substituting gives $f = 3t^3$, so $df/dt = 9t^2 = 36$ at $t = 2$. Neither route alone is the answer: a small change in $t$ moves $u$ and $v$ at the same time, and both movements change $f$.

$$
\frac{df}{dt} = \frac{\partial f}{\partial u}\,\frac{du}{dt} + \frac{\partial f}{\partial v}\,\frac{dv}{dt} = 6 \cdot 4 + 4 \cdot 3 = 36
$$
*The multivariable chain rule: multiply the local rates along each path from t to f, then add the paths. With more intermediate values the sum simply has more terms, one per path.*

**Animation: Two paths from t to f, each contributing to df/dt**
1. Forward pass at t = 2: u = 4, v = 6, f = 24. Each edge is labeled with its local derivative, evaluated at these values.
2. Path through u: 4 x 6 = 24. This is how much f would change per unit of t if v stayed frozen.
3. Path through v: 3 x 4 = 12, the change in f if u stayed frozen.
4. Both paths act at once, so their contributions add: df/dt = 24 + 12 = 36, matching the derivative of 3t^3.

Why add? Just as lesson 1's tangent line approximates a one-input function, near a point a smooth function of two inputs is almost linear, with one partial derivative per input: $\Delta f \approx \frac{\partial f}{\partial u}\Delta u + \frac{\partial f}{\partial v}\Delta v$. A small step $\Delta t$ moves $u$ by about $\frac{du}{dt}\Delta t$ and $v$ by about $\frac{dv}{dt}\Delta t$. Substitute and divide by $\Delta t$: the two terms of the rule appear. The Deep Learning textbook (section 6.5.2) writes the general form for many intermediate values $y_j$: $\frac{\partial z}{\partial x_i} = \sum_j \frac{\partial z}{\partial y_j}\frac{\partial y_j}{\partial x_i}$.

This is the step lesson 4 used without naming it. Walking from $(2, 1)$ along a unit direction $u = (u_1, u_2)$ puts you at $x = 2 + t u_1$, $y = 1 + t u_2$, so $t$ reaches $f$ through two paths, $x$ and $y$. The path through $x$ gives $\frac{\partial f}{\partial x} \cdot u_1 = 4u_1$ and the path through $y$ gives $6u_2$. Their sum, $4u_1 + 6u_2$, is the dot product $\nabla f \cdot u$: the directional derivative.

A special case matters most for backprop: **fan-out**, one value used in two places. Take $y = x \cdot x$ at $x = 3$. A multiply node sends each input the other input (lesson 9), so each use of $x$ receives 3. Treating the two uses as two paths, the total is $3 + 3 = 6$, which is $2x$, the power rule. In general, a value's gradient is the **sum** of the gradients sent back by every operation that consumed it. The back-propagation algorithm in the Deep Learning textbook (algorithm 6.6) does exactly this, summing one term per consumer.

```
class Value:
    def __init__(self, data, parents=()):
        self.data, self.grad, self.parents = data, 0.0, parents
    def __mul__(self, other):
        # local derivatives of a product: each input gets the other input
        return Value(self.data * other.data,
                     ((self, other.data), (other, self.data)))
    def backward(self, upstream=1.0):
        self.grad += upstream                   # add up every path
        for parent, local in self.parents:
            parent.backward(upstream * local)   # multiply along a path

t = Value(2.0)
u = t * t                 # u = t^2 = 4
v = Value(3.0) * t        # v = 3t = 6
f = u * v                 # f = 24
f.backward()
print(f.data, t.grad)     # 24.0 36.0

x = Value(3.0)
y = x * x                 # x feeds the same node twice
y.backward()
print(y.data, x.grad)     # 9.0 6.0, which is 2x
```
*Output: 24.0 36.0, then 9.0 6.0. A toy autograd: backward walks every path, multiplying local derivatives along it, and adds what arrives with +=. Simplified: real systems visit each node once, in reverse order, instead of walking each path separately.*

> **warn:** Writing `self.grad = upstream` instead of `+=` is a classic autograd bug. Each path then overwrites the last one: the same script prints a gradient of 12 instead of 36 for $t$, and 3 instead of 6 for $x \cdot x$. PyTorch adds in the same way across calls: its docs say `backward()` accumulates gradients into the `.grad` of the leaves (the inputs you asked gradients for, lesson 9), so you may need to zero them before the next call.

> **key:** Multiply local derivatives along each path, then add over all paths from the input to the output. Fan-out in the forward pass becomes a sum in the backward pass.

**Quiz:** $f = x y + x$ with $x = 2$, $y = 5$. What is $\partial f / \partial x$?
A. 5, from the product term only
B. 6: the path through the product gives y = 5 and the added x gives 1
C. 1, from the added x only
D. 7, which is x + y

*Answer:* B. 6: the path through the product gives y = 5 and the added x gives 1. $x$ reaches $f$ by two paths. Through $xy$ the local rate is $y = 5$; through the bare $+ x$ term it is 1. The paths add: $5 + 1 = 6$. Keeping only one path is the fan-out mistake.

**Quiz:** In a network, one hidden value $h$ feeds two later layers. Backprop sends back a contribution of 0.3 from the first and $-0.5$ from the second. What gradient should $h$ pass further back?
A. 0.3, the first one to arrive
B. -0.5, the last one to arrive
C. -0.1, their average
D. -0.2, their sum

*Answer:* D. -0.2, their sum. The loss depends on $h$ through both layers, so the multivariable chain rule adds the two contributions: $0.3 + (-0.5) = -0.2$. Keeping only the first or last is the overwrite bug; averaging has no basis in the chain rule.

## Lesson 6: Gradient descent: walking downhill and choosing the step size

Now we can minimize. **Gradient descent** repeats one update: compute the gradient at the current parameters $\theta$ (all the parameters stacked in one vector) and take a small step against it. The step size $\eta$ (eta) is the **learning rate**, a positive number you choose. Goodfellow, Bengio and Courville, in their textbook Deep Learning, trace the method back to the mathematician Augustin-Louis Cauchy in 1847.

$$
\theta \leftarrow \theta - \eta\, \nabla f(\theta)
$$
*The arrow means replace: the new theta is the old theta minus eta times the gradient measured at the old theta.*

Run it on the bowl $f(x, y) = x^2 + 3y^2$ from $(2, 1)$ with $\eta = 0.1$. The gradient is $(2x, 6y)$, so each step does $x \leftarrow x - 0.1 \cdot 2x = 0.8x$ and $y \leftarrow y - 0.1 \cdot 6y = 0.4y$. Each coordinate shrinks by a constant factor per step.

**Animation: Five steps of gradient descent with learning rate 0.1**
1. Step 0: start at (2, 1) with loss 7. The gradient here is (4, 6).
2. Step 1: x = 2 - 0.1 x 4 = 1.6 and y = 1 - 0.1 x 6 = 0.4. The loss drops to 3.04.
3. Step 2: x shrinks by 0.8, y by 0.4. The steep y direction is being fixed faster.
4. Steps 3 to 5: y is almost 0 already, but x is still 0.655. Progress is now limited by the shallow x direction.

Why not just take a huge step? In general, a term $a\,y^2$ has partial derivative $2ay$, so the update $y - \eta \cdot 2ay$ multiplies $y$ by $(1 - 2a\eta)$. If that factor's size is below 1 the coordinate shrinks; above 1 it grows every step. For our $3y^2$ term the factor is $1 - 6\eta$. It turns negative once $6\eta > 1$, so $y$ overshoots and flips sign once $\eta > 1/6$. It drops below $-1$ once $6\eta > 2$, so $y$ blows up once $\eta > 1/3$. Treating each coordinate on its own works here only because this bowl is axis-aligned: no term mixes $x$ and $y$. Lesson 7 handles tilted bowls.

**Predict:** Try $\eta = 0.3$ and $\eta = 0.35$ on the same bowl. The x factor is $1 - 2\eta$ and the y factor is $1 - 6\eta$. Which one converges?

*Answer:* With $\eta = 0.3$ the y factor is $-0.8$: $y$ flips sign every step (1, -0.8, 0.64, ...) but still shrinks, so it converges while zig-zagging. With $\eta = 0.35$ the y factor is $-1.1$: each step overshoots further, and after 10 steps the loss is 20.18, almost **three times** the starting 7.

**Animation: Loss per step for different learning rates (same bowl, same start)**
1. eta = 0.05: steady but slow, loss 0.49 after 10 steps. Drag the slider to explore.
2. eta = 0.1: loss 0.046 after 10 steps, ten times lower.
3. eta = 0.2: the y factor is -0.2 and the x factor 0.6, so both shrink fast. Loss is about 0.00015 after 10 steps, the best of these settings.
4. eta = 0.3: y oscillates with factor -0.8, so the loss falls slowly (0.035 after 10 steps). Bigger was worse.
5. eta = 0.35: past the 1/3 limit for the steep y direction. The loss climbs (20.2 after 10 steps) and grows without bound. Simplified: plotted from the closed form, not a training run.

**Animation: Loss after 10 steps versus learning rate**
1. Too small wastes steps; the middle settings are fast; and the curve is not monotonic in eta.
2. Note the cliff: 0.32 still converges (0.57), 0.35 diverges (20.2). The safe limit is set by the most sharply curved direction, 1/3 here.

You can rerun this table yourself and try other learning rates. The loop below is plain gradient descent, ten steps from $(2, 1)$:

```
import numpy as np

def f(p):    return p[0]**2 + 3*p[1]**2
def grad(p): return np.array([2*p[0], 6*p[1]])

for eta in [0.05, 0.1, 0.2, 0.3, 0.35]:
    p = np.array([2.0, 1.0])
    for k in range(10):
        p = p - eta * grad(p)          # the gradient descent update
    print(f"eta={eta}: loss after 10 steps = {f(p):.4g}")
```
*Output: five lines such as 'eta=0.05: loss after 10 steps = 0.4887'. The losses are 0.4887, 0.04612, 0.0001462, 0.03459 and 20.18 for eta 0.05, 0.1, 0.2, 0.3 and 0.35, matching the bars above.*

> **key:** The gradient gives the direction; the learning rate decides the distance. The largest stable learning rate is set by the **most sharply curved** direction of the loss, while progress in the **shallowest** direction decides how long training takes.

> **warn:** A rising loss does not always mean a bug in your gradients. With a correct gradient, too large a learning rate alone makes training diverge, as $\eta = 0.35$ did here. Lowering $\eta$ is the first thing to try.

Real training differs in two ways worth knowing now. First, the loss is an average over many examples, and **stochastic gradient descent** (stochastic means random) estimates that gradient at each step from a **minibatch**, a small random subset of the examples, which is cheaper and noisier. Second, practical optimizers adapt the step per parameter or add **momentum**, which steps along a running average of recent gradients so that parts that flip sign every step cancel out and the zig-zag is damped; Adam and AdamW, the optimizers behind most large models today, do both, and they still start from the gradient.

Diverging is not the only way gradient descent goes wrong. Near a **saddle point** (lesson 4's quiz: flat, but uphill in some directions and downhill in others) or in a nearly flat region, the gradient is tiny, so the steps are tiny and progress stalls. And on a bumpy loss the method can settle into a **local minimum** that is higher than the best one. The Deep Learning textbook (section 4.3) notes that the losses of deep networks may have many local minima that are not optimal and many saddle points surrounded by very flat regions, so in practice training settles for a value that is very low rather than provably minimal. Lesson 7 shows how second derivatives tell these points apart.

**Quiz:** Training loss is going down very slowly and smoothly, and you know the gradients are correct. Which change most directly speeds things up?
A. Increase the learning rate moderately and watch for oscillation
B. Flip the sign of the update so you move along the gradient
C. Decrease the learning rate
D. Stop training; slow progress means a minimum was reached

*Answer:* A. Increase the learning rate moderately and watch for oscillation. Smooth, slow decrease is the signature of a learning rate that is too small (like $\eta = 0.05$ here). Raise it gradually; if the loss starts to oscillate or climb you have passed the stable limit. Moving along the gradient would increase the loss.

**Quiz:** Two losses are $x^2 + 3y^2$ and $x^2 + 30y^2$. Compared with the first, what happens to the largest stable learning rate for plain gradient descent on the second?
A. It stays 1/3 because the x term is unchanged
B. It increases, because the bowl is steeper so it is easier to find the bottom
C. It drops to 1/30, because the most sharply curved direction now has a = 30
D. It is unlimited, because the minimum is still at the origin

*Answer:* C. It drops to 1/30, because the most sharply curved direction now has a = 30. Using the factor $1 - 2a\eta$, the $30y^2$ term needs $\eta < 1/30$. The most sharply curved direction caps the step size for all parameters, so the shallow $x$ direction now crawls. This mismatch is called poor conditioning.

## Lesson 7: Second derivatives, the Hessian and the shape of a minimum

Lesson 6 found that the learning rate limit for the bowl $x^2 + 3y^2$ is set by its most sharply curved direction. Sharply curved does not mean the largest slope: it means the slope that **changes fastest**. That is a derivative of a derivative, the **second derivative**, written $f''(x)$ or $\frac{d^2 f}{dx^2}$. For $f(x) = x^2$: $f'(x) = 2x$ and $f''(x) = 2$ at every point. A positive second derivative means the slope keeps increasing, so the graph bends upward.

The Deep Learning textbook (section 4.3) describes the second derivative as measuring **curvature**. With zero curvature the gradient alone predicts how much a step lowers the function; with positive curvature (bending up) the actual drop is smaller than predicted and a big enough step goes back uphill; with negative curvature the drop is larger. Adding a curvature term to lesson 1's tangent line gives the second-order **Taylor approximation**:

$$
f(x + s) \approx f(x) + f'(x)\,s + \tfrac{1}{2} f''(x)\,s^2
$$
*A parabola that matches the function's value, slope and curvature at x. For x^2 at 3 it is 9 + 6s + s^2, which is exact: this is lesson 1's 'a step of 0.1 misses by 0.01', the curvature term with f'' = 2.*

**Animation: Tangent line versus second-order approximation of e^x at 0**
1. e^x at 0 has value 1, slope 1 and second derivative 1. The tangent 1 + x uses only the slope. At s = 0.5 it predicts 1.5; the truth is 1.6487.
2. Adding the curvature term s^2/2 gives 1.625 at s = 0.5, much closer. The parabola bends the same way as the curve.
3. At s = 1 the tangent predicts 2, the parabola 2.5, the truth 2.718. Both approximations are local: they drift apart from the curve as the step grows.

Second derivatives classify **critical points**, the points where $f' = 0$. If also $f'' > 0$, the graph bends up on both sides: a local minimum. If $f'' < 0$, a local maximum. If $f'' = 0$ the test is inconclusive: $x^3$ at 0 has $f' = 0$ and $f'' = 0$ but is neither (it keeps rising). The textbook calls this the **second derivative test**.

With several inputs there is a second derivative for every pair of inputs: differentiate $\partial f/\partial x_j$ again with respect to $x_i$. Arranged in a square grid (a **matrix**) they form the **Hessian** $H$, named after the German mathematician Ludwig Otto Hesse. For smooth functions the order of differentiation does not matter, so $H$ is symmetric: the entry in row $i$, column $j$ equals the one in row $j$, column $i$. The off-diagonal entries, the **mixed partials**, measure how the slope in one direction changes as you move in another.

$$
H = \begin{pmatrix} \frac{\partial^2 f}{\partial x^2} & \frac{\partial^2 f}{\partial x \partial y} \\ \frac{\partial^2 f}{\partial y \partial x} & \frac{\partial^2 f}{\partial y^2} \end{pmatrix}, \qquad x^2 + 3y^2:\ \begin{pmatrix} 2 & 0 \\ 0 & 6 \end{pmatrix}, \qquad x^2 - y^2:\ \begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}
$$
*The bowl curves up in both directions (2 and 6): a minimum at the origin. x^2 minus y^2 curves up along x and down along y: a saddle.*

**Animation: The saddle x^2 - y^2 sampled on a grid**
1. Each cell is x^2 - y^2. The center is a critical point: the gradient (2x, -2y) is zero there and f = 0.
2. Along the row y = 0 the values are 4, 1, 0, 1, 4: a minimum at the center. That is the Hessian entry 2, curving up.
3. Along the column x = 0 the values are -4, -1, 0, -1, -4: a maximum at the center. That is the entry -2, curving down.
4. So the center is a saddle: uphill one way, downhill the other. Exactly at the center the gradient is zero, so gradient descent does not move. Started slightly off the x axis it drifts away along y, but near the saddle the gradient is tiny and progress crawls.

For a tilted bowl the axes stop being special. Take $f = x^2 + xy + y^2$, whose mixed term $xy$ gives $H = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. Along the axes the curvature is 2. But walk along the diagonal $x = y = t/\sqrt{2}$ (unit speed) and $f = 1.5t^2$, curvature 3; along the other diagonal $x = -y$ it is $0.5t^2$, curvature 1. To multiply $H$ by a vector $v$, take the dot product (lesson 4) of each row of $H$ with $v$: $H(1, 1) = (3, 3)$, which is 3 times $(1, 1)$, and $H(1, -1) = (1, -1)$, 1 times itself. Directions like these, where $H$ only stretches a vector without turning it, are the **eigenvectors** of $H$ (from the German eigen, own), and the stretch factors (3 and 1) are its **eigenvalues**. Every symmetric matrix has a full set of them at right angles to each other, and the largest eigenvalue is the steepest curvature in any direction.

**Predict:** Gradient descent on the tilted bowl $x^2 + xy + y^2$, from $(2, 1)$ where $f = 7$. Both diagonal entries of $H$ are 2, so treating coordinates separately (lesson 6) suggests any $\eta < 2/2 = 1$ is stable. Does $\eta = 0.7$ converge?

*Answer:* No. After 10 steps the loss is **45.4** and climbing. Along the diagonal the curvature is 3, and the per-step factor there is $1 - 0.7 \times 3 = -1.1$: an overshoot that grows. The true limit is $\eta < 2/3$. With $\eta = 0.6$ the loss falls to 0.078 after 10 steps; with $\eta = 0.65$ the factor is $-0.95$, so it converges but slowly (2.42).

$$
\text{factor along eigenvector } i = 1 - \eta\,\lambda_i, \qquad |1 - \eta\,\lambda_i| < 1 \text{ for all } i \iff 0 < \eta < \frac{2}{\lambda_{\max}}
$$
*On a quadratic bowl gradient descent acts independently along each eigenvector, shrinking that component by its own factor each step (as in Gabriel Goh's article 'Why Momentum Really Works'). Lesson 6's 1 minus 2a eta is this rule with lambda = 2a.*

**Animation: Tilted bowl x^2 + xy + y^2: loss after 10 steps**
1. 0.6 is below 2/3: the diagonal factor is -0.8 and the loss falls from 7 to 0.078.
2. 0.65 is just below the limit: factor -0.95, so the loss only reaches 2.42 in 10 steps.
3. 0.7 is past 2/3 = 0.667 although it is well under the axis-based guess of 1. The loss grows to 45.4. Computed by running the updates.

The ratio of the largest to the smallest curvature is the Hessian's **condition number**. For $x^2 + 3y^2$ it is $6/2 = 3$, and for $x^2 + 30y^2$ it is 30. The largest curvature caps the learning rate, and with that rate the flattest direction moves slowly, so a large condition number means slow, zig-zagging progress: lesson 6's poor conditioning, now with a number. This is what Goh's article and the textbook both point to as the main difficulty for plain gradient descent.

Finally, **convex** functions are those whose curvature is never negative in any direction, everywhere (the Hessian's eigenvalues are all at least 0 at every point). The textbook notes they have no saddle points and every local minimum is a global minimum, which is why convex problems are well understood. The losses of neural networks are in general not convex, so none of these guarantees apply to them.

> **warn:** Positive diagonal entries do not make a minimum. $x^2 + 4xy + y^2$ has diagonal 2 and 2, but along $x = -y$ it equals $-2x^2$ and curves down: its Hessian's eigenvalues are 6 and -2, a saddle. Mixed partials can overturn what the axes suggest.

> **key:** The Hessian holds the curvature in every direction. Its eigenvalues classify a critical point (all positive: minimum; all negative: maximum; mixed signs: saddle; any zero: the test cannot decide), the largest one sets the stable learning rate $2/\lambda_{\max}$, and their ratio sets how slowly gradient descent converges.

**Quiz:** At a critical point the Hessian has eigenvalues 4 and -1. What kind of point is it?
A. A saddle point: the function curves up along one eigenvector and down along the other
B. A local minimum, because the larger eigenvalue is positive
C. A local maximum, because one eigenvalue is negative
D. Cannot tell without the gradient

*Answer:* A. A saddle point: the function curves up along one eigenvector and down along the other. Mixed signs mean the point is a minimum along one direction and a maximum along another: a saddle. All positive eigenvalues guarantee a local minimum; a minimum only requires that none is negative. The gradient is already known to be zero at a critical point, so it adds nothing.

**Quiz:** A loss is roughly quadratic near its minimum, with Hessian eigenvalues 50, 10 and 0.5. What is the largest stable learning rate for plain gradient descent, and which direction will be slowest?
A. 2/0.5 = 4; the 50 direction is slowest
B. 1/50 = 0.02; all directions converge at the same speed
C. 2/50 = 0.04; the direction with eigenvalue 0.5 is slowest
D. 2/10 = 0.2, using the middle eigenvalue

*Answer:* C. 2/50 = 0.04; the direction with eigenvalue 0.5 is slowest. Stability needs $|1 - \eta\lambda| < 1$ for every eigenvalue, so $\eta < 2/50 = 0.04$. At $\eta = 0.04$ the 0.5 direction shrinks by $1 - 0.02 = 0.98$ per step, very slowly. The condition number $50/0.5 = 100$ measures this mismatch.

## Lesson 8: Jacobians: derivatives of vector-valued functions

So far every function had one output. A network layer has many: it takes a vector in and gives a vector out. Small example: $f(x_1, x_2) = (x_1 x_2,\ x_1 + 3x_2)$ at $(2, 1)$, where $f = (2, 5)$. Each output has its own gradient. Output 1, $x_1 x_2$, has partials $(x_2, x_1) = (1, 2)$; output 2 has partials $(1, 3)$.

Stack those gradients as rows of a grid and you get the **Jacobian** matrix $J$, named after the mathematician Carl Gustav Jacob Jacobi. A function with $n$ inputs and $m$ outputs has an $m \times n$ Jacobian (m rows, n columns); the entry in row $i$, column $j$ is $\partial f_i / \partial x_j$, how much output $i$ moves per unit of input $j$. Here $J = \begin{pmatrix} 1 & 2 \\ 1 & 3 \end{pmatrix}$.

The Jacobian plays the role $f'(x)$ played in lesson 1: it gives the best linear approximation, $f(x + \Delta x) \approx f(x) + J\,\Delta x$. Here $J\,\Delta x$ is a **matrix-vector product**, met in lesson 7: entry $i$ of the result is the dot product of row $i$ of $J$ with $\Delta x$.

**Predict:** Step from $(2, 1)$ by $\Delta x = (0.1, 0.1)$. Use $J$ to predict how each output changes, then compare with the true values $f(2.1, 1.1) = (2.31, 5.4)$.

*Answer:* Row 1: $(1, 2) \cdot (0.1, 0.1) = 0.3$. Row 2: $(1, 3) \cdot (0.1, 0.1) = 0.4$. Predicted $f \approx (2.3, 5.4)$. Output 2 is linear, so it is exact; output 1 misses by $0.01$, the product of the two small steps, a second-order effect like the curvature term of lesson 7.

Three Jacobians build every standard layer:

- A linear map $z = Wx + b$ has Jacobian $\partial z/\partial x = W$, since $z_i = \sum_j W_{ij} x_j + b_i$ gives $\partial z_i/\partial x_j = W_{ij}$. The bias shifts the output but not the rates.
- An elementwise activation $a_i = g(z_i)$ has a **diagonal** Jacobian $\mathrm{diag}(g'(z))$: output $i$ depends only on input $i$, so every off-diagonal entry is 0.
- A scalar loss of $n$ values has a $1 \times n$ Jacobian: the gradient written as a row.

The Hessian of lesson 7 is also a Jacobian: the Jacobian of the gradient.

For a pipeline of vector functions, the chain rule keeps its lesson 2 form, with each rate now a Jacobian and the multiplication now a **matrix product**: entry $(i, j)$ of $AB$ is the dot product of row $i$ of $A$ with column $j$ of $B$. Justin Johnson's CS231n handout on derivatives states it this way. An $(m \times n)$ matrix times an $(n \times p)$ matrix is $m \times p$: the inner sizes must match, so the shapes chain like dominoes. Each entry of the product is a sum over paths, which is lesson 5's rule.

$$
\underbrace{\frac{\partial L}{\partial x}}_{1 \times 2} = \underbrace{\frac{\partial L}{\partial a}}_{1 \times 2}\ \underbrace{\frac{\partial a}{\partial z}}_{2 \times 2}\ \underbrace{\frac{\partial z}{\partial x}}_{2 \times 2}, \qquad z = Wx + b,\quad a = \sigma(z),\quad L = a_1 + a_2
$$
*A tiny layer: a linear map, a sigmoid applied to each entry, and a sum as the loss. The chain rule multiplies the three Jacobians.*

Worked example with $W = \begin{pmatrix} 1 & -1 \\ 0.5 & 1 \end{pmatrix}$, $b = (-0.5, 0)$ and $x = (1, 0.5)$. Forward: $Wx = (0.5, 1)$, so $z = (0, 1)$, then $a = (\sigma(0), \sigma(1)) = (0.5, 0.7311)$ and $L = 1.2311$. The sigmoid's slopes are $\sigma(1 - \sigma) = (0.25, 0.1966)$ (lesson 2), so the middle Jacobian is $\mathrm{diag}(0.25, 0.1966)$, and the loss Jacobian is the row $(1, 1)$.

**Animation: Vector-Jacobian products: a row vector walks back through the layer**
1. Start at the loss. L = a1 + a2, so its Jacobian is the row (1, 1): each output adds 1 times itself to L.
2. Multiply the row by diag(0.25, 0.1966). A diagonal Jacobian just scales each entry, so this is an elementwise multiply: (0.25, 0.1966).
3. Multiply the row by W: entry j is the dot product of (0.25, 0.1966) with column j of W. 0.25 x 1 + 0.1966 x 0.5 = 0.3483 and 0.25 x (-1) + 0.1966 x 1 = -0.0534.
4. Check with finite differences: 0.34831 and -0.05339. At no point was more than a row of 2 numbers carried backward. Simplified: values rounded to fit the cells.

The order of multiplication matters. Starting from the loss's $1 \times n$ row and multiplying it by one Jacobian at a time, left to right, every intermediate result is a single row: a **vector-Jacobian product**. Multiplying the Jacobians together first, starting from $J_1$ on the right, builds full matrices. Johnson's handout gives the scale: for a linear layer with a batch of 64 inputs of size 4096 and outputs of size 4096, the Jacobian of the output with respect to the input has more than 68 billion entries, about 275 GB (256 GiB) in 32-bit floats. Nobody forms it; each layer computes the row-times-Jacobian product directly, as the elementwise multiply above did for the diagonal one.

The weights need gradients too. Since $z_i = \sum_j W_{ij} x_j + b_i$, the weight $W_{ij}$ affects only output $z_i$, at rate $x_j$. So $\frac{\partial L}{\partial W_{ij}} = \frac{\partial L}{\partial z_i}\, x_j$: the column $\frac{\partial L}{\partial z}$ times the row $x^\top$ (the transpose, $x$ laid out as a row). That product of a column and a row is called an **outer product**, and it has the same shape as $W$. Here it is $\begin{pmatrix} 0.25 & 0.125 \\ 0.1966 & 0.0983 \end{pmatrix}$. The bias gradient is just $\frac{\partial L}{\partial z}$.

$$
\frac{\partial L}{\partial W} = \frac{\partial L}{\partial z}\, x^\top, \qquad \frac{\partial L}{\partial x} = \Bigl(\frac{\partial L}{\partial z}\Bigr) W \ \text{(as a row)} \ \text{ or } \ W^\top \frac{\partial L}{\partial z} \ \text{(as a column)}
$$
*The two shape rules of a linear layer. Texts differ in layout (Parr and Howard discuss the choice). Writing gradients as columns turns the row-times-W product into W transpose times the column: the same numbers.*

```
import numpy as np
sigmoid = lambda z: 1 / (1 + np.exp(-z))

W = np.array([[1.0, -1.0], [0.5, 1.0]])
b = np.array([-0.5, 0.0])
x = np.array([1.0, 0.5])
loss = lambda x, W: sigmoid(W @ x + b).sum()

z = W @ x + b                      # forward: z = (0, 1)
a = sigmoid(z)
dL_da = np.ones(2)                 # Jacobian of sum: a row of ones
dL_dz = dL_da * a * (1 - a)        # times diag(sigma'(z)), done elementwise
dL_dx = dL_dz @ W                  # times W, from the left
dL_dW = np.outer(dL_dz, x)         # (dL/dz) x^T
print(dL_dx, dL_dW, sep="\n")

h = 1e-6                           # centered finite-difference check
print([float((loss(x + h*e, W) - loss(x - h*e, W)) / (2*h)) for e in np.eye(2)])
```
*Output: [ 0.34830597 -0.05338807], then [[0.25 0.125] [0.19661193 0.09830597]], then the finite-difference check [0.3483059665132515, -0.05338806685628583].*

> **key:** The Jacobian generalizes the derivative to vector outputs, and the chain rule becomes a product of Jacobians. Backprop never forms those matrices: it carries one row (the loss gradient) backward and multiplies it into each layer's Jacobian, giving $W^\top$ products for inputs and outer products for weights.

**Quiz:** A linear layer maps 512 inputs to 256 outputs, $z = Wx + b$. What are the shapes of the Jacobian $\partial z/\partial x$ and of the gradient $\partial L/\partial W$ for a scalar loss $L$?
A. Both 512 x 256
B. Jacobian 256 x 512; dL/dW 256 x 512, the shape of W
C. Jacobian 256 x 512; dL/dW 512 x 1
D. Jacobian 512 x 512; dL/dW 256 x 256

*Answer:* B. Jacobian 256 x 512; dL/dW 256 x 512, the shape of W. The Jacobian has one row per output (256) and one column per input (512), and it equals $W$, which is $256 \times 512$. The gradient of a scalar loss with respect to $W$ has one entry per weight, so it matches $W$'s shape; it is the outer product of the 256-entry $\partial L/\partial z$ with the 512-entry $x$.

**Quiz:** Three layers have Jacobians $J_3 J_2 J_1$, each $1000 \times 1000$, and the loss gradient is a $1 \times 1000$ row $g$. Which evaluation order of $g J_3 J_2 J_1$ is cheapest?
A. Compute $J_3 J_2 J_1$ first, then multiply by $g$
B. Any order; matrix multiplication gives the same cost
C. Left to right: $((g J_3) J_2) J_1$, so every step is a row times a matrix
D. Right to left, starting from $J_1$

*Answer:* C. Left to right: $((g J_3) J_2) J_1$, so every step is a row times a matrix. Left to right keeps a single row: three row-matrix products of about $10^6$ multiplications each. Multiplying two $1000 \times 1000$ matrices takes about $10^9$. The result is the same in any order, but the cost is not. This left-to-right order is reverse mode, the subject of the next lesson.

## Lesson 9: Backpropagation: the chain rule run backward through a graph

Gradient descent needs $\nabla L$ with respect to every parameter. The naive way is numerical: nudge each parameter by $h$ and re-evaluate the loss. That costs at least one extra **forward pass** (one evaluation of the model and the loss, from inputs to output) **per parameter**, hopeless for millions of parameters, and it is only approximate. **Backpropagation** computes the exact gradient for all parameters with one forward pass plus one **backward pass**, which walks from the loss back toward the parameters and costs a small constant multiple of the forward pass.

The idea is to write the computation as a **computational graph**: each node is a simple operation whose local derivatives we know. Our example is a one-weight linear model (its prediction $\hat{y}$ is the straight line $w x + b$) with a **squared-error loss** (the square of prediction minus target, the correct answer, so a miss twice as big costs four times as much). Input $x = 2$, target $y = 7$, weight $w = 1.5$, bias (a constant added to the prediction) $b = 0.5$.

$$
\hat{y} = w x + b, \qquad d = \hat{y} - y, \qquad L = d^2
$$
*y-hat is the prediction, d the error and L the loss.*

**Animation: Forward then backward through a tiny model**
1. The graph: parameters w and b, data x and y, and four simple operations. Each operation knows only its own local derivative.
2. Forward pass: w x = 3, plus b gives y-hat = 3.5, minus the target 7 gives d = -3.5, squared gives L = 12.25. Every intermediate value is stored.
3. Backward starts at the output with dL/dL = 1. The square node's local derivative is 2d = -7, so dL/dd = -7.
4. Subtract passes the gradient through unchanged to y-hat (local derivative 1). Add then copies it to both inputs: the product and b each get -7. So dL/db = -7.
5. Multiply swaps its inputs: dL/dw = -7 x x = -14 and dL/dx = -7 x w = -10.5. We only need the parameter gradients.
6. Update with learning rate 0.05: w = 1.5 + 0.7 = 2.2 and b = 0.5 + 0.35 = 0.85. A new forward pass gives y-hat = 5.25 and L = 3.0625, a quarter of 12.25.

Notice three reusable patterns, all described in the notes for CS231n, Stanford's course on neural networks for computer vision. An **add** node distributes its incoming gradient unchanged to every input. A **multiply** node sends each input the incoming gradient times the *other* input. A **max** node (it outputs the larger of its inputs) routes the whole gradient to whichever input was larger. Every node does only local work: multiply the gradient arriving from above by its own local derivative and pass the result down.

$$
\frac{\partial L}{\partial w} = \frac{\partial L}{\partial d}\,\frac{\partial d}{\partial \hat{y}}\,\frac{\partial \hat{y}}{\partial w} = (2d)(1)(x) = (-7)(1)(2) = -14
$$
*The chain rule along one path: the rate of L per d (2d = -7), times the rate of d per y-hat (1), times the rate of y-hat per w (x = 2), gives -14. Backprop computes the shared prefix once and reuses it for every parameter.*

> **key:** Backpropagation is the chain rule evaluated from the output backward, reusing each intermediate gradient for everything below it. That reuse is why one backward pass yields the gradient for every parameter. **Automatic differentiation** is the general technique: a program computes exact derivatives of another program by applying the chain rule to each elementary operation it runs. Run from the output backward it is **reverse mode**, which is what backpropagation is.

Why run the chain rule backward at all? Automatic differentiation also has a **forward mode**: it carries, alongside each value, its derivative with respect to **one chosen input**, and both move forward together. One forward-mode pass gives the derivatives of every output with respect to that one input, so a gradient over $n$ parameters needs $n$ passes. Reverse mode carries the derivative of **one output** backward to every input. The Baydin et al. survey puts the cost of an $m \times n$ Jacobian at about $n$ times a constant times the cost of the function in forward mode and $m$ times that constant in reverse mode, with the constant below 6 and typically 2 to 3. A loss is one output and a model has millions of inputs, so reverse mode wins; this is lesson 8's left-to-right order. The price is memory: reverse mode must store the forward values (the badges above) until the backward pass uses them.

**Animation: Work to get the gradient of one loss over 3 parameters**
1. Forward mode, pass 1: evaluate the model while carrying the derivative with respect to w1. It yields dL/dw1 only. Simplified: each pass costs 2 units here, with the evaluation itself 1 unit.
2. Two more passes for w2 and w3. Forward-mode work grows with the number of parameters: a million parameters, a million passes.
3. Reverse mode: one forward pass that stores the intermediate values, then one backward pass that delivers dL/dw for all parameters at once. The number of passes does not grow with the parameter count.

Frameworks do this for you. PyTorch (lesson 2) has an automatic differentiation engine called autograd. It records every operation as you run the forward pass, building a directed acyclic graph (edges point one way and never loop back) whose leaves are the input tensors (a tensor is PyTorch's multi-dimensional array) and whose roots are the outputs, then traces it from roots to leaves with the chain rule. The same example in PyTorch:

```
import torch

x, y = torch.tensor(2.0), torch.tensor(7.0)
w = torch.tensor(1.5, requires_grad=True)
b = torch.tensor(0.5, requires_grad=True)

L = (w * x + b - y) ** 2   # forward pass records the graph
L.backward()               # reverse pass fills .grad
print(L.item(), w.grad.item(), b.grad.item())  # 12.25 -14.0 -7.0

with torch.no_grad():       # one gradient descent step
    w -= 0.05 * w.grad
    b -= 0.05 * b.grad
print(w.item(), b.item())   # 2.2 0.85 (up to float32 rounding)
```
*requires_grad marks the leaves we want gradients for; backward() runs reverse mode.*

When you write a gradient by hand (a custom layer, say), check it numerically. The **centered difference** $[f(x+h) - f(x-h)] / 2h$ is much more accurate than the one-sided version $[f(x+h) - f(x)] / h$. The gap between a secant slope and the true slope is called **truncation error**. For the one-sided version it shrinks in proportion to $h$; in the centered version the curve's bend affects both sides equally and cancels, so its error shrinks in proportion to $h^2$. For the sigmoid at $z = 1$ in float64 (64-bit floating point, also called double precision, about 16 significant digits) with $h = 10^{-5}$, the one-sided error is about $4.5 \times 10^{-7}$ while the centered error is about $1.8 \times 10^{-12}$. PyTorch ships this check as `torch.autograd.gradcheck`, whose defaults are designed for double precision inputs.

**Predict:** If smaller $h$ is more accurate, why not use $h = 10^{-12}$?

*Answer:* Because floating point **rounding** takes over. $f(x+h)$ and $f(x)$ become nearly equal, their difference keeps only a few correct digits, and dividing by a tiny $h$ magnifies that error. For the sigmoid at $z = 1$, $h = 10^{-12}$ gives an error near $8.6 \times 10^{-6}$ for both formulas, worse than $h = 10^{-5}$. The best $h$ balances truncation error against rounding error.

> **warn:** Gradient checks can fail for honest reasons: at a kink (a sharp corner) such as ReLU at 0 (lesson 2) or a max with ties, the function is not differentiable and the two sides disagree. Check at random points away from kinks, and in double precision.

**Quiz:** In a graph, a node computes $p = u \cdot v$ with forward values $u = 3$, $v = -2$. The gradient arriving from above is $\partial L / \partial p = 5$. What gradients does it send to $u$ and $v$?
A. To u: 5 x (-2) = -10; to v: 5 x 3 = 15
B. To u: 5 x 3 = 15; to v: 5 x (-2) = -10
C. 5 to each, like an add node
D. -6 to each, the product of the inputs

*Answer:* A. To u: 5 x (-2) = -10; to v: 5 x 3 = 15. For a product, $\partial p / \partial u = v$ and $\partial p / \partial v = u$: each input receives the upstream gradient times the **other** input. So $u$ gets $5 \times (-2) = -10$ and $v$ gets $5 \times 3 = 15$.

**Quiz:** A model has 1 million parameters. Roughly how many forward evaluations of the loss does a centered finite-difference gradient need, compared with backprop?
A. About 2, the same as backprop
B. About 2 million, versus one forward plus one backward pass for backprop
C. About 1000, the square root of the parameter count
D. Exactly 1 million, versus 1 million backward passes for backprop

*Answer:* B. About 2 million, versus one forward plus one backward pass for backprop. Centered differences need two evaluations per parameter, $2 \times 10^6$ forward passes. Reverse-mode differentiation gets the whole gradient of a scalar loss from one forward and one backward pass, which is why finite differences are only used to spot-check gradients.

## Sources

- [Goodfellow, Bengio, Courville: Deep Learning, ch. 4 Numerical Computation](https://www.deeplearningbook.org/contents/numerical.html)
- [Goodfellow, Bengio, Courville: Deep Learning, ch. 6 (back-propagation)](https://www.deeplearningbook.org/contents/mlp.html)
- [CS231n notes: Optimization, gradient descent and numerical gradients](https://cs231n.github.io/optimization-1/)
- [CS231n notes: Backpropagation, intuitions](https://cs231n.github.io/optimization-2/)
- [Baydin et al.: Automatic differentiation in machine learning: a survey (arXiv 1502.05767)](https://arxiv.org/abs/1502.05767)
- [PyTorch docs: Autograd mechanics](https://docs.pytorch.org/docs/stable/notes/autograd.html)
- [PyTorch docs: torch.autograd.gradcheck](https://docs.pytorch.org/docs/stable/generated/torch.autograd.gradcheck.gradcheck.html)
- [MIT OCW 18.01SC Single Variable Calculus](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/)
- [MIT OCW 18.02SC Multivariable Calculus](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/)
- [Goodfellow, Bengio, Courville: Deep Learning, ch. 3 Probability (densities, expectation, softplus)](https://www.deeplearningbook.org/contents/prob.html)
- [3Blue1Brown: Integration and the fundamental theorem of calculus](https://www.3blue1brown.com/lessons/integration)
- [3Blue1Brown: Higher order derivatives](https://www.3blue1brown.com/lessons/higher-order-derivatives)
- [NumPy docs: numpy.trapezoid](https://numpy.org/doc/stable/reference/generated/numpy.trapezoid.html)
- [Justin Johnson: Derivatives, Backpropagation, and Vectorization (CS231n handout)](https://cs231n.stanford.edu/handouts/derivatives.pdf)
- [Parr, Howard: The Matrix Calculus You Need For Deep Learning (arXiv 1802.01528)](https://arxiv.org/abs/1802.01528)
- [Gabriel Goh: Why Momentum Really Works (Distill)](https://distill.pub/2017/momentum/)
- [PyTorch docs: torch.Tensor.backward](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.backward.html)
- [Wikipedia: Riemann sum](https://en.wikipedia.org/wiki/Riemann_sum)
- [Wikipedia: Jacobian matrix and determinant](https://en.wikipedia.org/wiki/Jacobian_matrix_and_determinant)
- [Wikipedia: Hessian matrix](https://en.wikipedia.org/wiki/Hessian_matrix)
