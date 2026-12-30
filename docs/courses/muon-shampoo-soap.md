# Muon, Shampoo and SOAP: optimizers that treat weights as matrices

Why steepest descent under the spectral norm gives orthogonalized updates, how Shampoo, Muon and SOAP compute them, how to run Muon at scale, and how to judge optimizer speedup claims.

LLMs and training · Advanced · 8 lessons · about 125 minutes · https://devdump.katkode.com/courses/muon-shampoo-soap

Why it matters: These optimizers precondition weight matrices, so need optimizer and matrix basics.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md), [Linear algebra intuition: vectors, dot products and matrices](https://devdump.katkode.com/courses/study-linear-algebra-intuition-vectors-matrices-dot-products.md)

## What you will learn

- Explain why equalizing the singular values of an update differs from Adam's elementwise rescaling
- Derive the orthogonalized update U V^T as steepest descent under the spectral norm, and its shape factor
- Derive why accumulation-free Shampoo reduces to U V^T, and what accumulation and grafting change
- Trace how Newton-Schulz maps each singular value through a quintic and why Muon's coefficients trade accuracy for speed
- Describe SOAP as Adam in Shampoo's eigenbasis and why it tolerates infrequent eigenvector refreshes
- Apply Moonlight's update-RMS scaling and QK-clip with real numbers
- Configure torch.optim.Muon with parameter groups and compute Distributed Muon's memory and communication
- Judge an optimizer speedup claim by its tuning, scales, data ratios, checkpoint and unit

## Lesson 1: Why a weight matrix is not a bag of independent numbers

You already know AdamW: it keeps a running mean and a running mean square of the gradient *for every single parameter* and divides one by the square root of the other. To AdamW, a $4096 \times 4096$ weight matrix is just 16.8 million unrelated numbers. This course covers three optimizers that refuse that view: **Shampoo**, **Muon** and **SOAP**. All three look at the gradient of a weight matrix *as a matrix*, with rows, columns and directions.

Why should matrix structure matter? A linear layer computes $y = Wx$. Backpropagation gives the gradient $G = \sum_i \delta_i x_i^\top$: a sum, over the tokens in the batch, of outer products between the error signal $\delta_i$ at the output and the input $x_i$. The outer product $\delta x^\top$ of two vectors is the matrix whose entry $(j, k)$ is $\delta_j x_k$, so every one of these pieces is a rank-1 matrix. Gradients built this way tend, in practice, to be dominated by a few directions. The Muon write-up reports that, on inspection, the updates that SGD with momentum and Adam produce for transformer weight matrices have a very high condition number (the strength of the strongest direction divided by the weakest, made precise below): they are *almost low-rank*. The write-up only *speculates* that the weak, rare directions matter for learning; lesson 3 gives the principled reason to boost them.

To talk about directions we use the **singular value decomposition** (SVD) from the linear-algebra prerequisite: any matrix factors as $G = U S V^\top$, where the columns of $U$ and $V$ are orthonormal directions (unit length and mutually perpendicular) and $S$ is diagonal with the **singular values** $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$. Each term $\sigma_k u_k v_k^\top$ is a rank-1 piece of the matrix, and $\sigma_k$ is how strong that piece is. The **condition number** is $\sigma_1 / \sigma_{\min}$, and the largest singular value $\sigma_1$ is the **spectral norm**.

Here is a tiny $4 \times 4$ gradient that we will reuse all course. Its singular values are 4.00, 1.00, 0.197 and 0.0019, so the condition number is about 2,100. The top direction alone carries 94% of the squared magnitude, $\sum_k \sigma_k^2$. That sum equals the sum of the squares of all 16 entries, and its square root is the **Frobenius norm** $\|G\|_F$, the matrix version of a vector's length. Here $\|G\|_F = \sqrt{16 + 1 + 0.039 + 0.000004} \approx 4.13$, and $16 / 17.05 \approx 0.94$, the 94% above.

**Animation: A 4 x 4 gradient is mostly one rank-1 piece**
1. The raw gradient G. It looks like 16 unrelated numbers, which is exactly how an elementwise optimizer treats it.
2. The top rank-1 piece, 4.00 times u1 v1 transposed. It already reproduces the big entries in the bottom-right corner: one direction explains 94% of the squared magnitude.
3. What is left after removing that piece: the other three directions, with singular values 1.00, 0.197 and 0.0019. A step along G spends almost all of its length on the first direction.
4. Back to G. An SGD step moves 4.00 units along the top direction but only 0.0019 along the weakest, so plain SGD barely explores the weak directions. Lesson 3 shows why giving them equal weight is the right step.

How does Adam treat this matrix? On its first step Adam's moving averages are $m$ equals $g$ times $(1-\beta_1)$ and $v$ equals $g^2$ times $(1-\beta_2)$, because both start at zero. Bias correction divides them by $1-\beta_1$ and $1-\beta_2$ to undo that start, giving $\hat m = g$ and $\hat v = g^2$, so the step $\hat m / \sqrt{\hat v}$ is each entry of $g$ divided by its own absolute value: plus 1 or minus 1.

**Predict:** So Adam's very first step (with bias correction, ignoring epsilon) is the elementwise **sign** of the gradient, $\mathrm{sign}(G)$. What do you expect the singular values of $\mathrm{sign}(G)$ to look like for our matrix?

*Answer:* They are 3.24, 2.00, 1.24 and **0**. Elementwise normalization makes every entry plus or minus 1, which evens out the *entries*, not the *directions*. The update is still lopsided, and for this matrix one direction disappears entirely (the sign matrix has rank 3). Adam rescales in the coordinate basis of the parameters, which is not the basis the gradient lives in.

**Animation: Singular values of three candidate updates for the same G**
1. SGD uses G itself: singular values 4.00, 1.00, 0.197, 0.0019. The update is almost a rank-1 matrix.
2. Adam's first step, sign(G): 3.24, 2.00, 1.24 and 0. Evening out entries does not even out directions, and here it drops one direction.
3. The orthogonalized update U V transposed: every singular value is exactly 1. It keeps the directions of G but gives each one equal weight. This is what Muon approximates and what Shampoo computes in its simplest form.

A **preconditioner** is a matrix $P$ you multiply the gradient by before stepping, $w \leftarrow w - \eta P g$ with learning rate $\eta$: it stretches some directions of the step and shrinks others. **AdaGrad** (Adaptive Gradient; Duchi, Hazan and Singer, 2011) builds $P$ from past gradients. Its common diagonal form divides each coordinate by the square root of the sum of that coordinate's past squared gradients; Adam is the same idea with moving averages plus momentum. Why a square root? Scale every gradient by $c$ and the sum of squares scales by $c^2$, its square root by $c$, so the step does not change: the step size is set by $\eta$, not by the raw gradient scale.

The full-matrix version below needs a power of a matrix, like $H^{-1/2}$. Recall from the prerequisite's eigenvector lesson: a symmetric matrix factors as $H = Q \Lambda Q^\top$ (the **eigendecomposition**), with orthonormal **eigenvectors** (directions $H$ only stretches, $Hq = \lambda q$) as the columns of $Q$ and the **eigenvalues** on the diagonal of $\Lambda$. That gives a recipe for any power: $H^p = Q \Lambda^p Q^\top$. Rotate into the eigenvector axes, raise each eigenvalue to the power $p$, rotate back. The power acts on directions, not on individual entries. The script below checks both facts on our $G$.

```
import numpy as np
np.set_printoptions(precision=4, suppress=True)
G = np.array([[-0.30, 0.89, -1.28, -1.28],
              [-0.19, 0.05,  0.16,  0.50],
              [-0.32, -0.16, 0.79,  1.63],
              [ 0.76, 0.47, -1.42, -2.52]])
U, S, Vt = np.linalg.svd(G)
print("singular values:", S)
lam, Q = np.linalg.eigh(G.T @ G)          # ascending order
print("eigenvalues of G^T G:", lam[::-1])
print("S squared:          ", S**2)
print("Frobenius norm:", round(np.linalg.norm(G), 4), "=", round(np.sqrt((S**2).sum()), 4))
H = G.T @ G + 1e-2 * np.eye(4)            # symmetric, positive definite
w, Q = np.linalg.eigh(H)
H_mhalf = Q @ np.diag(w**-0.5) @ Q.T      # matrix power H^(-1/2)
print("H^-1/2 H H^-1/2 = I?", np.allclose(H_mhalf @ H @ H_mhalf, np.eye(4)))
with np.errstate(invalid="ignore"):
    E = H**-0.5                            # elementwise power: a different thing
print("entries of H that are negative:", (H < 0).sum(), "-> nan entries in E:", np.isnan(E).sum())
print("H^-1/2 [0,0]:", round(H_mhalf[0, 0], 4), " elementwise [0,0]:", round(E[0, 0], 4))
# singular values: [4.0015 0.9984 0.1965 0.0019]
# eigenvalues of G^T G: [16.0119  0.9968  0.0386  0.    ]
# S squared:            [16.0119  0.9968  0.0386  0.    ]
# Frobenius norm: 4.1288 = 4.1288
# H^-1/2 H H^-1/2 = I? True
# entries of H that are negative: 8 -> nan entries in E: 8
# H^-1/2 [0,0]: 2.9426  elementwise [0,0]: 1.107
```
*Real output in the comments. The eigenvalues of G-transpose G are the squared singular values (the last is 3.7e-6, printed as 0). The matrix power undoes H exactly; the elementwise power is not even defined where H has negative entries.*

The textbook fix is **full-matrix AdaGrad**: flatten the gradient into a vector $g$ of length $mn$, accumulate $H_t = H_{t-1} + g_t g_t^\top$, and step by $H_t^{-1/2} g_t$. That preconditioner sees every correlation between every pair of parameters. It is also hopeless: for one $4096 \times 4096$ layer, $H$ has $(mn)^2 \approx 2.8 \times 10^{14}$ entries, and at 4 bytes per fp32 (32-bit float) entry that is about $1.1 \times 10^{15}$ bytes, 1.1 PB (petabytes), and inverting it costs $O(m^3 n^3)$.

$$
H_t = H_{t-1} + g_t g_t^\top, \qquad w_{t} = w_{t-1} - \eta\, H_t^{-1/2} g_t, \qquad g_t = \mathrm{vec}(G_t) \in \mathbb{R}^{mn}
$$
*Full-matrix AdaGrad (Duchi et al., 2011), as restated in the SOAP paper. Adam keeps only the diagonal of something like H.*

Why bother with the off-diagonal terms of $H$? A two-parameter example. Suppose the last four gradients were $[3.1, 2.9]$, $[2.9, 3.1]$, $[-2, -2]$ and $[0.3, -0.3]$: almost all of the motion is along the diagonal direction $[1,1]$, and very little along $[1,-1]$. Summing their outer products gives $H = \begin{bmatrix}22.11&21.89\\21.89&22.11\end{bmatrix}$, with eigenvalue 44.0 along $[1,1]$ and only 0.22 along $[1,-1]$.

Now a new gradient $g = [1.2, 0.8]$ arrives. Its component along the unit vector $[1,1]/\sqrt2$ is 1.414 and along $[1,-1]/\sqrt2$ is 0.283, a ratio of 5 to 1. Diagonal AdaGrad divides each coordinate by $\sqrt{22.11} = 4.70$; both coordinates have the same history, so the ratio stays exactly 5. Full-matrix AdaGrad divides the $[1,1]$ part by $\sqrt{44} = 6.63$ and the $[1,-1]$ part by $\sqrt{0.22} = 0.47$, so the rare direction now dominates: 0.213 versus 0.603.

**Animation: One gradient's two directions, before and after preconditioning**
1. The raw gradient [1.2, 0.8]: five times more along the common direction [1, 1] than along the rare direction [1, -1].
2. Diagonal AdaGrad: divide each coordinate by the root of its own sum of squares (4.70 for both). Everything shrinks, but the 5 to 1 imbalance is untouched, because the correlation lives off the diagonal.
3. Full-matrix AdaGrad, H to the minus 1/2 times g: each eigen-direction is divided by the root of its own eigenvalue. The rarely seen direction [1, -1] is now the larger part of the step.

The three optimizers in this course are cheaper answers to the same question, *how should the update be shaped across directions?*

- **Shampoo** keeps one small matrix per side of the layer ($m \times m$ and $n \times n$) instead of one huge $mn \times mn$ matrix.
- **Muon** throws away accumulated statistics and directly makes each momentum update (approximately) orthogonal, using only matrix multiplies.
- **SOAP** runs Adam inside the rotated coordinate system that Shampoo's matrices define.

> **key:** Treat a weight matrix as a linear map, not a list of numbers. Its gradient has directions with very different strengths, and these optimizers rebalance those directions instead of rebalancing individual entries.

> **warn:** Shampoo and SOAP are often called *second-order*, but they never compute the Hessian, the second-derivative matrix Newton's method uses. They sum gradient outer products. The tie to curvature is indirect: for cross-entropy loss, the Gauss-Newton part of the Hessian (it drops the network's own second derivatives) equals the **Fisher matrix** $E[gg^\top]$ with labels sampled from the model, and with real labels it is the *empirical* Fisher AdaGrad sums, only a rough stand-in for it (Morwani et al., 2024).

**Quiz:** Why is full-matrix AdaGrad not used for a $4096 \times 4096$ linear layer?
A. Its preconditioner has about 2.8 x 10^14 entries (around 1.1 PB in fp32), far beyond any accelerator's memory
B. It diverges on non-convex losses, so it only works for linear models
C. It needs the Hessian, which backpropagation cannot provide
D. It ignores correlations between parameters, so it is no better than Adam

*Answer:* A. Its preconditioner has about 2.8 x 10^14 entries (around 1.1 PB in fp32), far beyond any accelerator's memory. The preconditioner is $mn \times mn$ with $mn \approx 1.68 \times 10^7$, so it has about $2.8 \times 10^{14}$ entries. It uses gradient outer products, not the Hessian, and it captures *all* correlations; the problem is purely size and the $O(m^3 n^3)$ cost of its inverse root.

**Quiz:** You need $H^{-1/2}$ for $H = \begin{bmatrix}2&1\\1&2\end{bmatrix}$ (eigenvalues 3 and 1). A colleague computes it by raising each entry to the power $-1/2$. Why is that wrong?
A. It is right, because H is symmetric, so entry and matrix powers agree
B. It is wrong only for matrices with negative entries; for this H it gives the same answer
C. A matrix power acts on eigen-directions, Q Lambda^(-1/2) Q-transpose; the entrywise result does not satisfy X H X = I
D. It is wrong because inverse roots only exist for diagonal matrices

*Answer:* C. A matrix power acts on eigen-directions, Q Lambda^(-1/2) Q-transpose; the entrywise result does not satisfy X H X = I. The matrix power is $Q\Lambda^{-1/2}Q^\top$, here $\frac12\begin{bmatrix}1+3^{-1/2} & 3^{-1/2}-1\\ 3^{-1/2}-1 & 1+3^{-1/2}\end{bmatrix} \approx \begin{bmatrix}0.789&-0.211\\-0.211&0.789\end{bmatrix}$. The entrywise version gives $\begin{bmatrix}0.707&1\\1&0.707\end{bmatrix}$, which is not even close, and with negative entries it is undefined.

**Quiz:** An update has singular values 4.00, 1.00, 0.197 and 0.0019. What does replacing it with its orthogonalized version $UV^\top$ do?
A. Shrinks every entry toward zero, like weight decay
B. Keeps only the top direction and discards the rest
C. Keeps the same singular directions but sets every singular value to 1, boosting the weak directions relative to the strong one
D. Makes the update elementwise plus or minus 1, exactly like sign descent

*Answer:* C. Keeps the same singular directions but sets every singular value to 1, boosting the weak directions relative to the strong one. $UV^\top$ keeps $U$ and $V$ (the directions) and replaces $S$ with the identity. The strongest direction is scaled down from 4.00 to 1 and the weakest is scaled up from 0.0019 to 1. Sign descent is a different, elementwise operation, and as we saw it gives singular values 3.24, 2.00, 1.24, 0.

## Lesson 2: Shampoo: one preconditioner for the rows, one for the columns

**Shampoo** (Gupta, Koren and Singer, 2018) keeps the spirit of full-matrix AdaGrad but exploits the matrix shape of the gradient. For an $m \times n$ weight it keeps two statistics: a left matrix $L$ ($m \times m$) that accumulates $GG^\top$ and a right matrix $R$ ($n \times n$) that accumulates $G^\top G$. $L$ captures how the output rows of the gradient co-vary; $R$ captures how the input columns co-vary.

$$
L_t = L_{t-1} + G_t G_t^\top,\quad R_t = R_{t-1} + G_t^\top G_t,\quad W_{t+1} = W_t - \eta\, L_t^{-1/4}\, G_t\, R_t^{-1/4}
$$
*Shampoo, matrix case (Algorithm 1 of the paper). In words: L adds G G-transpose, R adds G-transpose G, and the weight steps by eta times L to the minus 1/4, times G, times R to the minus 1/4. L and R start at epsilon times the identity.*

Why the odd-looking $-1/4$ powers? Flatten $G$ row by row into a vector and this update is the same as multiplying by the **Kronecker product** $L^{-1/4} \otimes R^{-1/4}$, an $mn \times mn$ matrix that is never formed. The Kronecker product $A \otimes B$ of an $m \times m$ matrix $A$ and an $n \times n$ matrix $B$ is the block matrix whose block $(i, j)$ is $a_{ij} B$; multiplying the flattened $G$ by it is the same as computing $A G B^\top$, which is $A G B$ here because $R$ is symmetric. The circled-times sign, read aloud here as tensor, is the usual symbol for this product.

Now the exponent. Lemma 8 of the paper proves that $L^{1/2} \otimes R^{1/2}$ is at least $\epsilon I$ plus $H$ divided by $r$, in the matrix sense that the difference is positive semidefinite, where $r$ is the largest rank of any gradient. A symmetric matrix is positive semidefinite when $v^\top A v \ge 0$ for every vector $v$, which is the same as all its eigenvalues being at least 0; so "$A$ is at least $B$" means $A$ stretches every direction at least as much as $B$ does. So $L^{1/2} \otimes R^{1/2}$ stands in for full-matrix AdaGrad's $H$, and AdaGrad's $H^{-1/2}$ becomes the minus one-half power of that product: the minus one-half power of a square root is a minus one-quarter power, giving $L^{-1/4} \otimes R^{-1/4}$. A quick check: scale $G$ by $c$ and $L$, $R$ scale by $c^2$, each $-1/4$ root by $c^{-1/2}$, so $L^{-1/4} G R^{-1/4}$ is unchanged, the same scale invariance as $H^{-1/2} g$.

Why can a Kronecker product of two small matrices stand in for $H$ at all? Look at one token's gradient, which is rank 1: $G = \delta x^\top$. Flattened row by row it is $g = \delta \otimes x$, so $gg^\top = (\delta\delta^\top) \otimes (xx^\top)$, already a Kronecker product. Meanwhile $L = GG^\top = \|x\|^2 \delta\delta^\top$ and $R = G^\top G = \|\delta\|^2 xx^\top$, whose square roots are $\|x\|\,\delta\delta^\top/\|\delta\|$ and $\|\delta\|\,xx^\top/\|x\|$. Their Kronecker product is exactly $gg^\top$.

With $\delta = [1, 2]$ and $x = [3, 0, 4]$ a script confirms $L^{1/2} \otimes R^{1/2} = H$ to rounding error. Sums of such gradients are no longer exactly Kronecker, and Lemma 8 only guarantees that the Kronecker form dominates $H/r$, a guarantee that weakens as the rank $r$ grows. Morwani et al. (2024) sharpen the picture: $L \otimes R$ itself, the *square* of Shampoo's approximation, is one power-iteration step toward the best Kronecker approximation of $H$: a theoretical link to the $-1/2$ exponent, which they say changes understanding, not training speed.

The cost drops from $m^2 n^2$ memory to $m^2 + n^2$, and from $O(m^3 n^3)$ to $O(m^3 + n^3)$ compute for the matrix roots. For a $4096 \times 4096$ layer that is 33.5 million entries (134 MB in fp32) instead of 1.1 PB. The roots themselves come from an eigendecomposition or from coupled Newton, a Newton's-method iteration that converges to the inverse root using only matrix multiplies, carrying a second matrix that converges to the identity. Most large-scale use goes through **Distributed Shampoo**, the PyTorch implementation by Shi and colleagues (2023), which adds the practical changes described below.

**Animation: One Shampoo step for one weight matrix**
1. Each step, the gradient updates two small statistics: L sees correlations among the m output rows, R among the n input columns.
2. Computing inverse fourth roots needs an eigendecomposition (or an iterative root solver such as coupled Newton), O(m^3 + n^3) work. Practical implementations only redo it every f steps (the preconditioning frequency) and reuse stale roots in between.
3. The gradient is multiplied by the left root on one side and the right root on the other. Rows and columns are rescaled along their own principal directions.
4. Distributed Shampoo calls layer-wise learning rate grafting a major requirement in practice: each layer's Shampoo direction is rescaled to the norm of another method's step (for example Adam's), so the learning rate schedule carries over.

**Predict:** Take a single step with no accumulation and $\epsilon \to 0$: $L = GG^\top$, $R = G^\top G$. Using $G = USV^\top$, what is $L^{-1/4} G R^{-1/4}$?

*Answer:* It is $UV^\top$, the orthogonalized gradient. Since $GG^\top = US^2U^\top$, its $-1/4$ power is $US^{-1/2}U^\top$, and likewise on the right. So the update is $U S^{-1/2} S S^{-1/2} V^\top = UV^\top$. For our $4 \times 4$ example, all four singular values become exactly 1. Bernstein and Newhouse (2024) pointed out this identity; it is the bridge from Shampoo to Muon.

$$
(GG^\top)^{-1/4}\,G\,(G^\top G)^{-1/4} = (U S^{-1/2} U^\top)(U S V^\top)(V S^{-1/2} V^\top) = U V^\top
$$
*Accumulation-free Shampoo is orthogonalization.*

The $\epsilon$ in $L_0 = \epsilon I$ is not just numerical safety. With one step and $\epsilon$ on both sides, each singular value becomes $\sigma / \sqrt{\sigma^2 + \epsilon}$. Directions much stronger than $\sqrt{\epsilon}$ are pushed to 1; directions much weaker are left nearly as small as they were. For our weakest direction ($\sigma = 0.0019$): $\epsilon = 10^{-4}$ gives 0.19, and $\epsilon = 10^{-2}$ gives 0.019. The other three come out at 1.00, 1.00 and 0.999 for $\epsilon = 10^{-4}$.

**Animation: How epsilon decides which directions get equalized**
1. Tiny epsilon (1e-8): every direction above about 1e-4 is pushed to 1. Pure orthogonalization, including directions that may be noise.
2. Epsilon 1e-4: the cutoff sits at sigma near 0.01. Our weakest direction (0.0019) is lifted to 0.19, not to 1.
3. Epsilon 1e-2: only directions above about 0.1 are equalized; the 0.0019 direction stays at 0.019. Simplified: real Shampoo accumulates many steps, so L and R mix many gradients.

Real Shampoo accumulates many steps, and that changes the answer. We added Gaussian noise (standard deviation 0.3 per entry) to our $G$ five times, accumulated $L$ and $R$ with $\epsilon = 10^{-4}$, and took the singular values of each step's update $L^{-1/4} G_t R^{-1/4}$. After the first step the update is orthogonal, as the identity says. After that it is not: directions that have been strong in *every* past gradient sit in large eigenvalues of $L$ and $R$ and get damped, and the whole update shrinks as the statistics grow, the familiar AdaGrad decay.

**Animation: Singular values of the Shampoo update as statistics accumulate**
1. Step 1: L and R hold one gradient, so the update is (almost) U V-transpose. The fourth value is 0.693 only because that noisy gradient's weakest direction (0.01) is near the epsilon cutoff.
2. Step 2: the statistics now mix two gradients. The update is no longer orthogonal: 0.90, 0.83, 0.71, 0.36.
3. Step 3: the spread widens and everything shrinks, because L and R keep growing while each new gradient has about the same size.
4. Step 5: 0.57, 0.48, 0.37, 0.04. The direction that was weak in this gradient (0.052) stays weak. Accumulation buys memory of which directions are consistently large, at the cost of a shrinking step, which grafting fixes.

$$
P_t = \frac{\|P_{t,\text{graft}}\|_F}{\|P_{t,\text{Shampoo}}\|_F}\; P_{t,\text{Shampoo}}, \qquad P_{t,\text{graft}} = \frac{G_t}{\sqrt{A_t} + \epsilon}
$$
*Grafting as defined in the Distributed Shampoo paper: keep Shampoo's direction, take the step length (Frobenius norm) from another method. Here the grafted method is AdaGrad, whose A_t sums the squared gradients entry by entry.*

Grafting with numbers. In the one-step case, Adam's first step $\mathrm{sign}(G)$ has 16 entries of size 1, so Frobenius norm 4, while $UV^\top$ has four singular values of 1, Frobenius norm 2: grafting doubles the Shampoo step. At step 5 of the accumulated run above, AdaGrad's step $G_5/\sqrt{A_5}$ has Frobenius norm 1.761 while Shampoo's has 0.833, so the Shampoo direction is scaled by 2.11 and its singular values become 1.21, 1.01, 0.79 and 0.09. The *shape* across directions comes from Shampoo and the *size* from AdaGrad, so a learning-rate schedule tuned for AdaGrad or Adam carries over.

Real implementations change the textbook algorithm in several ways, which is part of Shampoo's reputation for being fiddly:

- **Statistics**: an exponential moving average of $GG^\top$ and $G^\top G$ instead of a plain sum.
- **Exponent**: Anil et al. (2020) found that an exponent of $-1/2$ on each side (that is, $L^{-1/2} G R^{-1/2}$) can beat the original $-1/4$; the Distributed Shampoo authors report that an exponent of $-1/2$ or about $-1/2.2$ (multiplier 1.82 on $-1/4$) is often effective.
- **Stale roots**: inverse roots are recomputed every $f$ steps.
- **Grafting**: each layer's step is rescaled to the norm of an Adam or AdaGrad step.
- **Blocking**: tensors with a dimension above a size limit (the `max_preconditioner_dim` setting) are split into blocks, each with its own small $L$ and $R$.

> **tip:** Shampoo has strong evidence behind it: in AlgoPerf, the benchmark from MLCommons (the industry group behind the MLPerf benchmarks) that times how fast training algorithms reach fixed targets on a set of workloads, a Distributed Shampoo submission won the external-tuning ruleset, beating Adam-style entries and cutting wall-clock time by 28% (as reported in the SOAP paper). The Distributed Shampoo paper reports at most about 10% per-step overhead versus diagonal methods such as Adam at scale.

> **warn:** A frequent mistake is to read $L^{-1/4}$ as an elementwise power. It is a *matrix* power: eigendecompose $L = Q \Lambda Q^\top$ and take $Q \Lambda^{-1/4} Q^\top$. That needs float32 (or better) and an eigensolver, which is why roots are only refreshed every $f$ steps.

**Quiz:** A layer has weight shape $16384 \times 4096$. Which part of Shampoo's state dominates memory and root-computation cost?
A. The right factor R, because it multiplies the inputs
B. The momentum buffer, because it is the same size as the weight
C. Both factors equally, since Shampoo is symmetric
D. The left factor L: it is 16384 x 16384 (268M entries) and its eigendecomposition costs on the order of 16384^3

*Answer:* D. The left factor L: it is 16384 x 16384 (268M entries) and its eigendecomposition costs on the order of 16384^3. $L$ is $m \times m$ with $m = 16384$, so it has $2.7 \times 10^8$ entries versus $1.7 \times 10^7$ for $R$, and eigendecomposition scales as the cube of the side. This is why implementations block large dimensions, and why SOAP and its variants sometimes skip the larger side.

**Quiz:** With one step of statistics and $\epsilon$ much smaller than every $\sigma^2$, the Shampoo update $L^{-1/4} G R^{-1/4}$ equals:
A. $UV^\top$, the gradient with every singular value set to 1
B. $G$ divided by its Frobenius norm
C. $\mathrm{sign}(G)$
D. $U S^{-1} V^\top$, the pseudo-inverse direction

*Answer:* A. $UV^\top$, the gradient with every singular value set to 1. $L^{-1/4} = US^{-1/2}U^\top$ and $R^{-1/4} = VS^{-1/2}V^\top$, so the product is $US^{-1/2}SS^{-1/2}V^\top = UV^\top$. (With the $-1/2$ exponent on each side you would instead get $US^{-1}V^\top$, which is why the exponent matters; implementations that use $-1/2$ rely on accumulated statistics, epsilon and grafting to keep weak directions from blowing up.)

## Lesson 3: Why orthogonalize: steepest descent under the spectral norm

Start with two numbers. The gradient is $g = [3, 1]$, and you may take one step $d$ of size 1. Which step lowers the loss fastest? To first order the loss changes by $g \cdot d$, so you want to make $g \cdot d$ as negative as possible, but the answer depends on how you measure size. If size is ordinary length, the best unit step points straight down the gradient, $-[0.949, 0.316]$, and lowers the linear term by $\|g\| = 3.16$. If size is the largest entry, $\max_i |d_i| \le 1$, the best step is $-[1, 1]$, the negative sign of the gradient, and lowers it by $3 + 1 = 4$.

Same gradient, two different best steps. Every optimizer in this course is one answer to this question, with a different ruler.

For a weight matrix the first-order change in loss from an update $\Delta W$ is the **Frobenius inner product** $\langle G, \Delta W\rangle = \sum_{ij} G_{ij}\,\Delta W_{ij}$, the matrix version of a dot product. **Steepest descent** under a norm $\|\cdot\|$ picks the $\Delta W$ that makes this most negative among all updates of a given size. Bernstein and Newhouse (2024) write it with a penalty instead of a hard limit, which splits the answer into a step size and a direction:

$$
\arg\min_{\Delta W}\Big[\langle G, \Delta W\rangle + \tfrac{\lambda}{2}\|\Delta W\|^2\Big] = -\frac{\|G\|^{\dagger}}{\lambda}\cdot \arg\max_{\|T\| = 1}\langle G, T\rangle
$$
*Proposition 1 of Old Optimizer, New Norm. The direction is the unit-size matrix most aligned with G; the length is the dual norm of G (the largest alignment a unit matrix can reach) divided by the sharpness lambda.*

Three rulers for matrices give three familiar optimizers (Table 1 and Propositions 2, 3 and 5 of the paper):

- **Frobenius norm** (the length of the flattened matrix): the best direction is $G/\|G\|_F$, plain gradient descent, as in SGD.
- **Largest entry**, $\max_{ij}|\Delta W_{ij}|$: the best direction is $\mathrm{sign}(G)$, sign descent. That is Adam with its moving averages switched off ($\beta_1 = \beta_2 = 0$).
- **Spectral norm**, the largest singular value: the best direction is $UV^\top$, the orthogonalized gradient. That is Shampoo without accumulation, and what Muon approximates.

The spectral case can be checked in two lines. Write $G = \sum_i \sigma_i u_i v_i^\top$. For any $T$ with spectral norm at most 1, $\langle G, T\rangle = \sum_i \sigma_i\, u_i^\top T v_i$, and each $u_i^\top T v_i$ is at most 1 because $T$ cannot stretch the unit vector $v_i$ beyond length 1. So $\langle G, T\rangle \le \sum_i \sigma_i$, and $T = UV^\top$ reaches it since $u_i^\top UV^\top v_i = 1$. The best achievable decrease is the sum of the singular values, called the **nuclear norm**.

**Predict:** Score three unit-size steps on our $4 \times 4$ gradient by how much they lower the linear term, $\langle G, T\rangle$ per unit of *spectral* norm: $G$ itself, $\mathrm{sign}(G)$, and $UV^\top$. Which wins, and by how much over $G$?

*Answer:* $UV^\top$ wins with $4.00 + 1.00 + 0.197 + 0.0019 = 5.20$, the nuclear norm. The gradient itself, scaled to spectral norm 1, scores $\|G\|_F^2/\sigma_1 = 17.05/4.00 = 4.26$, and $\mathrm{sign}(G)$ scores $12.72/3.24 = 3.93$. Plain gradient descent spends its spectral budget almost entirely on the top direction; spreading it equally over all directions buys 22% more first-order decrease per unit step on this matrix.

**Animation: Decrease of the linear term per unit step, under three rulers**
1. Frobenius ruler: each step is scaled to Frobenius norm 1. The gradient direction wins (4.13 = the Frobenius norm of G), as steepest descent promises.
2. Spectral ruler: each step is scaled to spectral norm 1. Now U V-transpose wins with 5.20, the sum of the singular values. The gradient scores 4.26.
3. Largest-entry ruler: each step is scaled so its biggest entry is 1. Sign descent wins with 12.72, the sum of the absolute entries. Each ruler crowns its own optimizer.

So which ruler fits a linear layer? Bernstein's *Deriving Muon* argues from what the layer does. A hidden layer maps a dense input $x$ (entries around size 1) to $y = Wx$, and an update changes the output by $\Delta y = \Delta W x$. Measure vectors by their **RMS norm**, $\|v\|_{\text{RMS}} = \|v\|_2/\sqrt{d}$, the typical entry size. The most a matrix can grow the RMS norm is its **RMS-to-RMS operator norm**, a rescaled spectral norm. Bounding the output change by bounding this norm of $\Delta W$ is exactly steepest descent in (a scaled) spectral norm.

$$
\|\Delta y\|_{\text{RMS}} \le \|\Delta W\|_{\text{RMS}\to\text{RMS}}\,\|x\|_{\text{RMS}},\qquad \|W\|_{\text{RMS}\to\text{RMS}} = \sqrt{\tfrac{\text{fan-in}}{\text{fan-out}}}\;\sigma_1(W)
$$
*From Deriving Muon. Fan-in is the input width, fan-out the output width. Limiting the update in this norm caps how far any layer's outputs can move in one step.*

Solving that problem gives $\Delta W = -\eta\sqrt{\text{fan-out}/\text{fan-in}}\; UV^\top$: orthogonalize, then scale by the shape. For a $4096 \times 1024$ weight (4096 outputs, 1024 inputs) the factor is $\sqrt{4} = 2$, the same as the reference code's $\sqrt{\max(1, \text{rows}/\text{cols})}$. For the transposed $1024 \times 4096$ shape they differ: 0.5 from the derivation, 1 from the code, which clamps at 1. PyTorch's `torch.optim.Muon` offers the derivation's version as `adjust_lr_fn="spectral_unclamped"`. The same width rule is the spectral condition behind muP, the parametrization (a rule for scaling initialization and learning rates with width) that makes learning rates transfer across width.

**Animation: Shape factor on the orthogonalized update**
1. The derived factor grows with the square root of the output-to-input ratio: a layer that fans out gets a bigger spectral step, so its RMS output change matches its input's.
2. The reference implementation clamps the factor at 1 for wide matrices (more inputs than outputs). For tall matrices the two agree.

A whole network is a list of layers, and the same idea composes. Large et al. (2024) define a **modular norm** that combines each layer's own norm; with a max over layers, steepest descent gives every hidden matrix its own $UV^\top$ with one shared step size (Proposition 5 of the anthology). Embeddings need a different ruler: their input is a one-hot token, so its natural size is the $\ell_1$ norm, and the $\ell_1$-to-RMS operator norm of a matrix is the largest RMS norm of any column (a one-hot input picks out one column). Steepest descent under it normalizes each token's column separately, not the matrix as a whole: one reason the embedding is not given to Muon.

> **key:** Pick the ruler, get the optimizer. Frobenius gives gradient descent, the largest-entry norm gives sign descent (Adam without moving averages), the spectral norm gives the orthogonalized update. For a hidden linear layer the spectral norm is the one that bounds how much its outputs move.

> **warn:** This argument explains the *direction* of a single step, with moving averages switched off. It says nothing about momentum: Bernstein and Newhouse treat the averages as smoothing against mini-batch noise, and call their exact role an open question. Muon adds momentum for empirical reasons.

**Quiz:** Under which norm on the update is the steepest-descent direction equal to $\mathrm{sign}(G)$?
A. The Frobenius norm
B. The spectral norm (largest singular value)
C. The nuclear norm (sum of singular values)
D. The largest-entry norm, max over i, j of the absolute entry

*Answer:* D. The largest-entry norm, max over i, j of the absolute entry. Under a cap on every entry, each entry should go as far as allowed against its gradient: $\Delta W_{ij} = -\mathrm{sign}(G_{ij})$. That is sign descent, Adam with the averages off. Frobenius gives $G$ itself, and the spectral norm gives $UV^\top$; the nuclear norm is the *decrease* the spectral step achieves, not a ruler used here.

**Quiz:** A weight has 1024 outputs and 4096 inputs. Using the RMS-to-RMS derivation, what factor multiplies $UV^\top$, and what does the reference Muon code use?
A. Derived 0.5, code 1
B. Derived 2, code 2
C. Derived 0.5, code 0.5
D. Derived 1, code 2

*Answer:* A. Derived 0.5, code 1. The derived factor is $\sqrt{\text{fan-out}/\text{fan-in}} = \sqrt{1024/4096} = 0.5$. The code uses $\sqrt{\max(1, 1024/4096)} = 1$ because it clamps at 1. They agree only for tall matrices.

## Lesson 4: Muon: orthogonalize the momentum with a few matrix multiplies

**Muon** (MomentUm Orthogonalized by Newton-Schulz), introduced by Keller Jordan and collaborators in late 2024, takes lesson 2's identity and lesson 3's argument seriously. Drop Shampoo's accumulated statistics entirely. Run ordinary SGD with momentum, then replace each 2D momentum update by the nearest semi-orthogonal matrix $\mathrm{Ortho}(M) = UV^\top$. Semi-orthogonal means the matrix may be rectangular but its rows (or columns, whichever are fewer) are orthonormal, so every singular value is exactly 1. If you add momentum before orthogonalizing accumulation-free Shampoo, you get Muon.

$$
M_t = \mu M_{t-1} + \nabla \mathcal{L}_t(W_{t-1}),\qquad O_t = \mathrm{NewtonSchulz}(M_t) \approx U V^\top,\qquad W_t = W_{t-1} - \eta_t O_t
$$
*The Muon update as written in the Moonlight paper (Moonshot AI's 2025 report, covered in lesson 6): accumulate momentum, orthogonalize it, step. The reference code uses Nesterov momentum (step along a blend of the fresh gradient and the momentum) with mu = 0.95 (the share of old momentum kept).*

Computing $UV^\top$ with an SVD is far too slow on GPUs, and the coupled Newton iterations Shampoo uses for matrix roots need float32 to stay stable. Muon instead uses a **Newton-Schulz iteration** that needs only matrix multiplies and runs stably in **bfloat16** (brain floating point: 16 bits with float32's 8 exponent bits but only 7 fraction bits, so a huge range at only 2 to 3 significant decimal digits). The name comes from numerical linear algebra: Newton's method for the orthogonal factor replaces $X$ by the average of $X$ and the transpose of its inverse, and Schulz's multiply-only trick approximates that inverse transpose by $X$ times $(2I - X^\top X)$, which is accurate when $X$ is close to orthogonal. That gives the classic step $X \leftarrow 1.5X - 0.5 X X^\top X$, which maps each singular value $s$ to $1.5s - 0.5s^3$ and has $s = 1$ as a fixed point.

Muon uses a degree-5 version of that step. First divide by the Frobenius norm: since $\|M\|_F^2 = \sum_k \sigma_k^2 \ge \sigma_1^2$, every singular value lands in $[0, 1]$, and $\mathrm{Ortho}(cM) = \mathrm{Ortho}(M)$, so this rescaling costs nothing. Then repeat:

$$
X \leftarrow aX + b\,(XX^\top)X + c\,(XX^\top)^2 X \;=\; U\,\varphi(S)\,V^\top,\qquad \varphi(s) = a s + b s^3 + c s^5
$$
*Since X X-transpose X equals U S cubed V-transpose, each step keeps U and V and maps every singular value s to phi(s) = a s + b s cubed + c s to the fifth: one odd (only odd powers) quintic (degree 5) polynomial.*

So the whole matrix problem reduces to a 1D question: choose $(a, b, c)$ so that repeatedly applying $\varphi$ drives every $s$ in $(0, 1]$ toward 1. The simple choice $(2, -1.5, 0.5)$ has $\varphi(1) = 1$ and converges, but slowly for small $s$, because near zero $\varphi(s) \approx a s$. Muon's tuned coefficients $(3.4445, -4.7750, 2.0315)$ were chosen to make the slope $a$ as large as possible while only requiring the limit to stay in about $[0.7, 1.3]$; the Muon post reports that errors that large do not hurt the loss curve.

Where do such coefficients come from, and could you reproduce them? Turn the constraint into a check: spread starting values from $10^{-4}$ to 1, apply $\varphi$ 60 times so they settle, then record the range they bounce in over 40 more steps. A triple $(a, b, c)$ passes if that range stays inside $[0.7, 1.3]$. Then, for each slope $a$, search a grid of $b$ and $c$.

The script finds passing triples up to about $a = 3.65$, and none at $a = 3.7$. By the same check Muon's published triple settles into $[0.682, 1.134]$, a hair below 0.7. So the published numbers are a good hand-tuned point (the post says it used an ad hoc gradient-based search), not the exact optimum of the stated problem. The limit is not even what Muon runs, since it stops after 5 steps; lesson 8 shows a method that optimizes the 5 steps themselves.

```
import numpy as np
xs = np.logspace(-4, 0, 400)            # singular values after normalization
def band(a, b, c, burn=60, keep=40):    # range the iterates settle into
    x = xs.copy()
    for t in range(burn + keep):
        x = a*x + b*x**3 + c*x**5
        if np.abs(x).max() > 10: return None
        if t == burn: lo, hi = x.min(), x.max()
        if t > burn: lo, hi = min(lo, x.min()), max(hi, x.max())
    return round(float(lo), 3), round(float(hi), 3)
def feasible(a):                        # some (b, c) with band inside [0.7, 1.3]?
    for b in np.arange(-6, -2, 0.02):
        for c in np.arange(0.5, 3, 0.02):
            r = band(a, b, c)
            if r and r[0] >= 0.7 and r[1] <= 1.3:
                return round(float(b), 2), round(float(c), 2), r
    return None
for a in [3.0, 3.5, 3.6, 3.65, 3.7]:
    print("a =", a, "first feasible (b, c, band):", feasible(a))
print("Muon's (3.4445, -4.7750, 2.0315) band:", band(3.4445, -4.7750, 2.0315))
```
*Real output: a = 3.0 passes with (-5.18, 2.96), band (0.704, 0.817); 3.5 with (-5.76, 2.98), band (0.7, 0.976); 3.6 with (-5.04, 2.16), band (0.702, 1.152); 3.65 with (-4.54, 1.7), band (0.706, 1.278); 3.7 finds nothing. Muon's triple: band (0.682, 1.134).*

**Animation: The Newton-Schulz polynomial applied to one singular value**
1. Basic coefficients (2, -1.5, 0.5): phi(1) = 1 exactly and phi stays below 1.002 on [0, 1]. But phi(0.1) = 0.199, so a small singular value only doubles per step.
2. Muon's tuned coefficients: phi(0.1) = 0.340 and phi(0.25) = 0.788, so small values grow about 3.44 times per step. The price: phi(1) = 0.701 and phi peaks at 1.202 near s = 0.555.
3. For s between 0.2 and 1, the tuned phi stays between 0.65 and 1.21, so values bounce around inside a band instead of converging to exactly 1. Try sliding a higher and watch the band break.

**Predict:** Run 5 Newton-Schulz steps on our $4 \times 4$ example. After normalization its singular values are 0.969, 0.242, 0.048 and 0.0005. Which coefficient set leaves the weakest direction larger after 5 steps, and by roughly how much?

*Answer:* The tuned set, by about 15 times: it ends at 0.226 versus 0.015 for the basic set. Near zero each step multiplies by about $a$, and $3.4445^5 \approx 485$ while $2^5 = 32$. In exchange, the tuned set leaves the strong directions at 0.739 to 0.758 rather than exactly 1. Muon bets that lifting weak directions matters more than exactness.

**Animation: Singular values during 5 Newton-Schulz steps (tuned vs basic)**
1. Step 0: G divided by its Frobenius norm (4.13). Singular values 0.969, 0.242, 0.048, 0.0005, all at most 1. Both iterations start here.
2. After 1 step. Tuned: slope 3.44 at zero lifts sigma 2 from 0.242 to 0.767, but pulls sigma 1 down to 0.729. Basic: sigma 1 is already at its fixed point 1, sigma 2 only reaches 0.463.
3. After 2 steps. Tuned overshoots sigma 1 to 1.08 and sigma 2 to 1.026; sigma 3 jumps to 0.542. Basic is still crawling: 0.788 and 0.189.
4. After 3 steps. Tuned values bounce inside roughly 0.7 to 1.2 instead of settling at 1; that is by design. Basic: 1, 0.994, 0.368.
5. After 4 steps. Tuned: 1.126, 1.13, 0.944. The weakest direction has grown from 0.0005 to 0.066, about 3.44 times per step.
6. After 5 steps (what Muon uses). Tuned: 0.739, 0.745, 0.758, 0.226. Basic: 1, 1, 0.953, 0.015. Tuned is less exact for strong directions but far stronger on weak ones.

> **warn:** Muon does not produce an exactly orthogonal matrix. The reference implementation's docstring says the result is closer to $US'V^\top$ with the entries of $S'$ roughly uniform in $[0.5, 1.5]$, and that this does not hurt model performance. The Moonlight team also found 10 steps gave a more accurate result than 5 but no better training.

Three terms for the step-by-step figure. The RMS of a matrix is lesson 3's RMS norm applied to all of its entries: the square root of the average squared entry, which is $\|X\|_F / \sqrt{\text{number of entries}}$. The spectral norm from lesson 1 is $\sigma_1$, the most the matrix can stretch any input vector, so an orthogonalized update has spectral norm 1. And $XX^\top$, the matrix of dot products between the rows of $X$, is called a **Gram matrix**.

**Animation: One Muon step, following the reference implementation**
1. Only one state buffer per matrix: the momentum, updated as an exponential moving average of gradients. AdamW keeps two.
2. Nesterov-style: blend the fresh gradient toward the momentum. The Muon post reports Nesterov works a bit better than plain momentum in every case tested.
3. Cast to bfloat16 and divide by the Frobenius norm so every singular value is in [0, 1], where phi behaves.
4. Five quintic steps. The reference code also transposes tall matrices first (omitted here) so X X-transpose is the smaller Gram matrix.
5. An orthogonal 4096 x 1024 matrix has RMS sqrt(1/4096) = 0.0156. The factor sqrt(max(1, rows/cols)) = 2 raises it to 0.031, so tall matrices get larger steps.
6. Decoupled weight decay, then the step. The reference default learning rate is 0.02, measured in units of spectral norm per update.

How expensive is this? For an $n \times m$ matrix with $m \le n$, each Newton-Schulz step costs $4nm^2 + 2m^3$ matmul FLOPs (a multiply-add counts as 2), at most $6nm^2$. Where that comes from: with $X$ arranged as $m \times n$, forming $XX^\top$ costs $2nm^2$, combining the $m \times m$ results costs $2m^3$, and multiplying back by $X$ costs another $2nm^2$. A forward plus backward pass through the same linear layer costs $6nmB$ for $B$ tokens: $2nm$ per token forward, and twice that backward for the input and weight gradients. Dividing $T \cdot 6nm^2$ by $6nmB$, Muon's overhead is at most $Tm/B$ with $T = 5$ steps, provided each matrix is orthogonalized once across the cluster rather than on every device.

The **NanoGPT speedrun** is a public competition, started by Keller Jordan, to train a GPT-2-small-sized model (124M parameters) to 3.28 validation loss, the average next-token cross-entropy on held-out text, on the FineWeb dataset (Hugging Face's large corpus of cleaned web pages) as fast as possible on 8 Nvidia H100 GPUs; Muon set records there. For that run ($m = 768$, $B = 524{,}288$ tokens) the overhead is 0.73%; for a run like Meta's Llama 3.1 405B, whose hidden width is 16384 ($m = 16384$, $B \approx 16$ million) it is 0.51%.

> **key:** Muon = SGD with momentum + a post-processing step that equalizes the singular values of each 2D update, done with 5 bf16 Newton-Schulz iterations. Memory: one buffer. Extra compute: under 1% of a typical LLM training step, if the Newton-Schulz work is split across devices (lesson 7 quotes 1% to 3% measured latency).

**Quiz:** Why does Muon divide the momentum by its Frobenius norm before running Newton-Schulz?
A. To act as gradient clipping, which keeps training stable
B. Because the Frobenius norm upper-bounds the largest singular value, so all singular values start in [0, 1] where phi drives them toward 1; and orthogonalization ignores scale anyway
C. Because bfloat16 cannot represent values above 1
D. To make the update's RMS match AdamW's

*Answer:* B. Because the Frobenius norm upper-bounds the largest singular value, so all singular values start in [0, 1] where phi drives them toward 1; and orthogonalization ignores scale anyway. $\varphi$ is only designed to behave on $[0, 1]$ (for inputs well above 1 the $s^5$ term takes over: the tuned $\varphi(1.5) \approx 4.5$). Dividing by $\|M\|_F \ge \sigma_1$ guarantees the start is in range, and since $\mathrm{Ortho}(cM) = \mathrm{Ortho}(M)$ the division changes nothing about the result. RMS matching is a separate, later scaling.

**Quiz:** A colleague raises Muon's Newton-Schulz steps from 5 to 10 to get a more exactly orthogonal update. Based on the Moonlight report, what should they expect?
A. Noticeably lower loss, since the update is now exactly U V-transpose
B. Divergence, because the tuned polynomial is unstable after 5 steps
C. A more accurate orthogonalization but no better model, at twice the Newton-Schulz cost
D. No change at all in the update, because the iteration converged after 5 steps

*Answer:* C. A more accurate orthogonalization but no better model, at twice the Newton-Schulz cost. Moonlight reports that $N = 10$ gives a more accurate orthogonalization than $N = 5$ but does not improve performance, so they kept 5. With the tuned coefficients the values keep bouncing within roughly $[0.7, 1.2]$, so the update does change, just not in a way that helps.

## Lesson 5: SOAP: run Adam in the coordinates Shampoo discovers

Shampoo works, but it comes with extra hyperparameters (exponent, epsilon, grafting, preconditioning frequency), and its quality degrades as you recompute the expensive matrix roots less often. **SOAP** (ShampoO with Adam in the Preconditioner's eigenbasis; Vyas, Morwani and colleagues at Harvard, 2024) fixes both with one observation about what Shampoo is secretly doing.

The observation: in an idealized form (exponent $-1/2$, dataset averages for $L$ and $R$, and a per-layer scalar correction), Shampoo is *exactly* **Adafactor** run in the eigenbasis of $L$ and $R$. **Adafactor** (Shazeer and Stern, 2018) is a memory-saving version of Adam that stores a rank-1 approximation of Adam's second-moment matrix $V$: it keeps only moving averages of the row sums and column sums of the squared gradient, and rebuilds each entry as row sum times column sum divided by the total, so it stores $m + n$ numbers instead of $mn$. In other words, Shampoo first rotates the gradient into a coordinate system where its structure is (nearly) diagonal, then does cheap per-coordinate scaling there.

Why is that true? Take eigenvectors $u_i$ of $L = E[GG^\top]$ (eigenvalues $\lambda_i$) and $v_j$ of $R = E[G^\top G]$ (eigenvalues $\mu_j$), and rotate: $G'_{ij} = u_i^\top G v_j$. Adafactor's row statistic for row $i$ is the expected sum of squares along that row, and because the $v_j$ form an orthonormal basis, summing over $j$ just measures the length of $u_i^\top G$. That length squared is $u_i^\top GG^\top u_i$, whose average is $\lambda_i$. The columns give $\mu_j$ the same way. Adafactor then rebuilds entry $(i, j)$ as $\lambda_i \mu_j / \sum_k \lambda_k$, while Shampoo with power $1/2$ and the trace correction divides entry $(i, j)$ of $G'$ by $\sqrt{\lambda_i \mu_j / \sum_k \lambda_k}$. Same scaling, so the same step (Claim 1 of the SOAP paper).

$$
A_i = E\Big[\sum_j (u_i^\top G v_j)^2\Big] = E\big[\|u_i^\top G\|^2\big] = u_i^\top E[GG^\top]\,u_i = \lambda_i
$$
*The row sums of the rotated second moment are the eigenvalues of L; the column sums are the eigenvalues of R.*

```
import numpy as np
rng = np.random.default_rng(0)
G0 = np.array([[-0.30, 0.89, -1.28, -1.28], [-0.19, 0.05, 0.16, 0.50],
               [-0.32, -0.16, 0.79, 1.63], [0.76, 0.47, -1.42, -2.52]])
batch = [G0 + 0.3 * rng.standard_normal((4, 4)) for _ in range(1000)]
L = np.mean([g @ g.T for g in batch], axis=0)        # E[G G^T]
R = np.mean([g.T @ g for g in batch], axis=0)        # E[G^T G]
lam, QL = np.linalg.eigh(L)
mu, QR = np.linalg.eigh(R)
V = np.mean([(QL.T @ g @ QR) ** 2 for g in batch], axis=0)  # E[G' * G']
print("row sums of V:   ", V.sum(axis=1).round(3))
print("eigenvalues of L:", lam.round(3))
print("col sums of V:   ", V.sum(axis=0).round(3))
print("eigenvalues of R:", mu.round(3))
Vhat = np.outer(V.sum(1), V.sum(0)) / V.sum()          # Adafactor's rank-1 estimate
Hhat = np.outer(lam, mu) / lam.sum()                    # Shampoo (power 1/2) scaling
print("max |Vhat - Hhat| below 1e-12:", np.abs(Vhat - Hhat).max() < 1e-12)
# row sums of V:    [ 0.355  0.399  1.364 16.372]
# eigenvalues of L: [ 0.355  0.399  1.364 16.372]
# col sums of V:    [ 0.361  0.394  1.368 16.367]
# eigenvalues of R: [ 0.361  0.394  1.368 16.367]
# max |Vhat - Hhat| below 1e-12: True
```
*A numeric check on 1000 noisy copies of our gradient (real output in the comments). Adafactor's rank-1 estimate in the rotated basis equals Shampoo's per-coordinate scaling to rounding error.*

Let $Q_L$ and $Q_R$ hold the eigenvectors of $L$ and $R$. The rotated gradient is $G' = Q_L^\top G Q_R$. To see why rotating helps, we built $L$ and $R$ as moving averages ($\beta_2 = 0.95$) over 10 noisy copies of our running example, then rotated an 11th noisy gradient. Elementwise scaling only makes sense if each coordinate is a meaningful, roughly independent axis, and the rotated coordinates are much closer to that.

**Animation: The same gradient in the original basis and in Shampoo's eigenbasis**
1. A fresh gradient in the original coordinates. Its energy is spread over many entries: the diagonal holds only 42% of the squared magnitude, and the biggest entry 39%.
2. The same gradient after rotation, Q_L-transpose G Q_R, using eigenvectors estimated from the previous 10 steps. Now the diagonal holds 99% of the squared magnitude and the top-left entry alone holds 93%.
3. Each rotated coordinate now corresponds to a pair of principal directions (u_i, v_j). Giving each coordinate its own Adam step size equalizes directions, which is what Shampoo and Muon aim for.

$$
G' = Q_L^\top G Q_R,\quad M' = Q_L^\top M Q_R,\quad V \leftarrow \beta_2 V + (1-\beta_2)\, G' \odot G',\quad W \leftarrow W - \eta\, Q_L \frac{M'}{\sqrt{V} + \epsilon} Q_R^\top
$$
*One SOAP step for an m x n layer (Algorithm 3 of the paper, without bias correction and weight decay, which SOAP applies as in AdamW). M is the momentum, kept in the original basis.*

The full step for one $m \times n$ layer:

1. Rotate the gradient and the momentum into the current eigenbasis.
2. Run an ordinary Adam step there: update the second moment $V$ elementwise and divide.
3. Rotate the result back with $Q_L$ and $Q_R^\top$ and apply it.
4. Update the moving averages $L \leftarrow \beta_2 L + (1-\beta_2) GG^\top$ and $R$ likewise.
5. Every $f$ steps, refresh $Q_L$ and $Q_R$ with one step of power iteration and a QR decomposition, $Q \leftarrow \mathrm{QR}(PQ)$ with $P$ being $L$ or $R$, which is cheaper than a fresh eigendecomposition (only the very first one uses a full `eigh`, the standard routine for eigendecomposing a symmetric matrix). Power iteration multiplies the current eigenvector guesses by the matrix, which pulls them toward its top eigenvectors; the QR decomposition (an orthonormal matrix times an upper-triangular one, unrelated to the statistic $R$) then makes the columns orthonormal again.

**Animation: What is refreshed when: SOAP vs Shampoo (f = 10)**
1. SOAP: the cheap per-coordinate statistics V update every step. Only the rotation Q_L, Q_R is refreshed every f = 10 steps, by one power-iteration step plus QR.
2. Shampoo: the inverse roots are recomputed every 10 steps and then held fixed, so all of its adaptivity is frozen between refreshes (grafting only adapts one scalar per layer).
3. At step 15 Shampoo is using a preconditioner computed from step-10 statistics, while SOAP's V already reflects the last 5 gradients in a basis that changes slowly. This is why SOAP tolerates larger f.

**Predict:** The SOAP paper compares SOAP and Shampoo while varying the preconditioning frequency $f$ from 1 to 100. At $f = 1$ (refresh every step), how big do you expect the gap between them to be?

*Answer:* Small. The paper reports that at frequency 1 SOAP and Shampoo are *quite close*, and both beat AdamW at every frequency tried. As $f$ grows both degrade, but SOAP degrades significantly more slowly. That matches the mechanism: SOAP's advantage is the per-step adaptivity it keeps between refreshes, which does not matter when you refresh every step.

Results reported in the paper, on 360M and 660M-parameter language models trained for about 20 tokens per parameter (the compute-optimal ratio from DeepMind's 2022 Chinchilla study: for a fixed compute budget, loss is lowest when the training tokens number about 20 times the parameters) with a 2M-token batch and $f = 10$: at least 40% fewer iterations and at least 35% less wall-clock time than AdamW to reach the same loss, and about 20% fewer of both than a tuned Distributed Shampoo. At a smaller 256K-token batch (with $f = 80$), the gain shrinks to about 25% fewer iterations than AdamW. SOAP also stayed closer to ideal linear batch-size scaling than AdamW, meaning a larger **critical batch size**: the batch size beyond which doubling the batch no longer roughly halves the number of steps needed, so extra hardware stops buying speed.

Practical details from the paper: 1D parameters use plain AdamW, and for very large dimensions such as the embedding and output layers the rotation on that side is fixed to the identity. If both $Q_L$ and $Q_R$ are the identity, SOAP is exactly Adam. Compared to AdamW it adds only one hyperparameter, the frequency $f$.

> **warn:** SOAP is not cheap in memory. Per $m \times n$ layer it stores $L$, $Q_L$, $R$, $Q_R$, $M$, $V$ plus the gradient: $2m^2 + 2n^2 + 3mn$ numbers, the same as Distributed Shampoo, against $3mn$ for AdamW. For a $4096 \times 4096$ layer that is 117.4M versus 50.3M floats. Variants with a one-sided rotation and Adafactor's factored $V$ cut this to $2\min(m,n)^2 + 2mn$.

> **key:** SOAP = rotate into Shampoo's eigenbasis, run Adam there, rotate back. Refresh the rotation rarely; update Adam's statistics every step.

**Quiz:** In SOAP, what happens if you force $Q_L = I$ and $Q_R = I$ for a layer?
A. The layer is trained with plain Adam
B. The layer is trained with Muon
C. The layer is frozen
D. The layer is trained with full-matrix AdaGrad

*Answer:* A. The layer is trained with plain Adam. With identity rotations, $G' = G$ and SOAP's inner step is an ordinary Adam step in the original coordinates. That is exactly what the paper does on very large sides such as the vocabulary dimension: it skips the rotation there because an $m \times m$ eigenbasis would be too costly.

**Quiz:** Why does SOAP lose less than Shampoo when eigenvectors are recomputed only every 100 steps?
A. SOAP uses a more accurate eigensolver than Shampoo
B. SOAP keeps updating Adam's second moment every step in the slowly changing basis, while Shampoo's preconditioner is frozen between refreshes
C. SOAP does not use L and R at all
D. SOAP uses a larger learning rate that hides the staleness

*Answer:* B. SOAP keeps updating Adam's second moment every step in the slowly changing basis, while Shampoo's preconditioner is frozen between refreshes. Both compute their expensive rotation or roots rarely. Between refreshes Shampoo applies a fixed preconditioner (grafting adapts only a scalar per layer), whereas SOAP's $V$ keeps tracking per-coordinate scale. The paper's explanation is exactly this continual second-moment update in the current basis.

**Quiz:** You need to estimate SOAP's optimizer memory for a $4096 \times 4096$ matrix, counting state plus the gradient as the paper does. Which is closest?
A. 33.6M floats, one buffer like Muon
B. 50.3M floats, the same as AdamW
C. 117.4M floats
D. 281 trillion floats, like full-matrix AdaGrad

*Answer:* C. 117.4M floats. $2m^2 + 2n^2 + 3mn$ with $m = n = 4096$ is $33.6 + 33.6 + 50.3 \approx 117.4$ million. AdamW uses $3mn = 50.3$M (gradient, first and second moment); Muon uses about $2mn = 33.6$M (gradient and one momentum buffer).

## Lesson 6: Scaling Muon to LLMs: weight decay, update RMS and QK-clip

Muon first won on small, short runs (the NanoGPT speedrun and a CIFAR-10 speedrun, which races to 94% accuracy on the CIFAR-10 set of 60,000 small 32 x 32 images in 10 classes). Moonshot AI's 2025 report *Muon is Scalable for LLM Training* asked what breaks when you scale it to billions of parameters and trillions of tokens. They found two necessary fixes, both about the *size* of the update rather than its direction.

**Fix 1, weight decay.** Without it, Muon converged faster early on, but in an 800M-parameter, 100B-token run the weights and layer outputs kept growing in RMS (root mean square) until they exceeded the range where bf16 is precise, and AdamW caught up. Adding AdamW-style decoupled decay, $W_t = W_{t-1} - \eta(O_t + \lambda W_{t-1})$, made Muon beat both vanilla Muon and AdamW in that over-trained regime: 100B tokens is 125 tokens per parameter, far past the roughly 20 tokens per parameter that compute-optimal scaling suggests.

**Fix 2, consistent update size.** An exactly orthogonal $A \times B$ matrix has $\min(A,B)$ singular values equal to 1, so its RMS is $\sqrt{1/\max(A,B)}$. A big MLP matrix (in the feed-forward block of each transformer layer) therefore gets tiny updates and a small per-head matrix gets large ones. Moonlight multiplies every update by $0.2 \cdot \sqrt{\max(A,B)}$, which cancels the $1/\sqrt{\max(A,B)}$ and leaves every update's RMS at exactly 0.2, inside the 0.2 to 0.4 range they observe for AdamW. That lets Muon reuse AdamW's tuned learning rate and weight decay.

$$
W_t = W_{t-1} - \eta_t\left(0.2\cdot O_t\cdot\sqrt{\max(A,B)} + \lambda W_{t-1}\right)
$$
*Moonlight's update for an A x B matrix (their equation 4). The original Muon code instead scales by sqrt(max(1, A/B)), which matches this up to a global constant when all matrices share the second dimension.*

**Animation: Update RMS vs matrix size, with and without Moonlight's scaling**
1. Unscaled, the RMS falls as 1 over the square root of the larger side: 0.0156 for a 4096-wide matrix, 0.0078 for a 16384-wide MLP matrix. One learning rate cannot suit both.
2. Moonlight multiplies by 0.2 sqrt(max(A, B)), so every matrix gets RMS 0.2 regardless of shape, roughly matching AdamW. Their sweep of target RMS from 0.05 to 0.8 found 0.2 and 0.4 performed similarly and much better than the rest.

With both fixes, Moonlight's scaling-law runs (a series of training runs of growing size, fitted to a curve of loss against compute) found Muon reaching AdamW's loss with about 52% of the training FLOPs, which they report as roughly 2x compute efficiency. They then trained **Moonlight**, a Mixture-of-Experts (MoE) model with 3B activated and 16B total parameters (each token is routed to a few expert sub-networks, so only 3B of the 16B weights run per token), on 5.7T tokens with Muon (weight decay 0.1). Muon-trained weight matrices also had higher SVD entropy (the entropy of the normalized singular values, high when they are spread evenly) than AdamW-trained ones for over 90% of matrices, consistent with updates spreading across more directions.

Later, Moonshot's Kimi K2 (32B activated, 1T total) used **MuonClip**, Muon plus a QK-clip technique for attention logits, and pretrained on 15.5T tokens with zero loss spikes, by Moonshot's report. Attention logits are the query-key scores that go into the softmax. After each optimizer step, QK-clip checks each head's largest logit in the batch, and if it exceeds a threshold (100 for K2) it scales that head's query and key weights down so the logit falls back to the threshold. A loss spike is a sudden jump in training loss, often a sign of instability.

QK-clip with numbers. For head $h$, let $S^h_{\max}$ be the largest attention logit in the batch, the query-key dot product divided by $\sqrt{d}$. If it exceeds the threshold $\tau$, set $\gamma = \tau / S^h_{\max}$ and multiply both that head's query weights and key weights by $\sqrt{\gamma}$. Every logit is a query times a key, so every logit of that head shrinks by exactly $\gamma$ for the same input, and the largest lands on $\tau$.

One head with max logit 150 and $\tau = 100$: $\gamma = 100/150 = 0.667$, so $W_q$ and $W_k$ are each scaled by $\sqrt{0.667} = 0.816$ and the max logit becomes $150 \times 0.667 = 100$. A head at 80 is below the threshold and is left alone. The clip only rescales weights *after* the optimizer step, guided by the logits the forward pass already computed; this step's forward and backward are unchanged.

$$
\gamma_h = \min\!\Big(1, \frac{\tau}{S^h_{\max}}\Big),\qquad W^h_q \leftarrow \sqrt{\gamma_h}\, W^h_q,\qquad W^h_k \leftarrow \sqrt{\gamma_h}\, W^h_k
$$
*Per-head QK-clip from the Kimi K2 report, for ordinary multi-head attention. For MLA (multi-head latent attention, used in K2), head-specific parts get sqrt(gamma) each, the head-specific rotary (position-encoding) query gets the full gamma, and the rotary key shared by all heads is left untouched.*

```
import numpy as np
rng = np.random.default_rng(0)
T, d_model, d, tau = 16, 32, 8, 100.0
X = rng.standard_normal((T, d_model))
def max_logit(Wq, Wk):
    return ((X @ Wq) @ (X @ Wk).T / np.sqrt(d)).max()
heads = []
for target in [150.0, 80.0, 120.0, 40.0]:            # four heads, made-up sizes
    Wq, Wk = rng.standard_normal((d_model, d)), rng.standard_normal((d_model, d))
    s = np.sqrt(target / max_logit(Wq, Wk))          # rescale so max logit = target
    heads.append([Wq * s, Wk * s])
for h, (Wq, Wk) in enumerate(heads):
    S = max_logit(Wq, Wk)
    if S > tau:                                      # QK-clip, per head
        gamma = tau / S
        Wq *= np.sqrt(gamma); Wk *= np.sqrt(gamma)
        print(f"head {h}: max logit {S:.1f}, gamma {gamma:.4f}, "
              f"sqrt(gamma) {np.sqrt(gamma):.4f}, after {max_logit(Wq, Wk):.1f}")
    else:
        print(f"head {h}: max logit {S:.1f}, untouched")
# head 0: max logit 150.0, gamma 0.6667, sqrt(gamma) 0.8165, after 100.0
# head 1: max logit 80.0, untouched
# head 2: max logit 120.0, gamma 0.8333, sqrt(gamma) 0.9129, after 100.0
# head 3: max logit 40.0, untouched
```
*Four made-up heads on random inputs; real output in the comments. Scaling queries and keys by the square root of gamma each scales every logit by gamma.*

**Animation: Max attention logit per head, before and after QK-clip (tau = 100)**
1. After an optimizer step, two heads have max logits above the threshold of 100 on this batch.
2. Per-head clip: heads 0 and 2 are scaled by gamma 0.667 and 0.833 (their query and key weights by the square roots), landing exactly on 100. Heads 1 and 3 are untouched.

> **key:** Both Moonlight fixes control the *size* of Muon's update, not its direction: decay keeps weights from drifting out of bf16's precise range, and 0.2 sqrt(max(A, B)) gives every matrix the same update RMS as AdamW. QK-clip then caps the one quantity, attention logits, that still grew.

**Quiz:** You switch a 7B model's hidden matrices from AdamW to Muon with Moonlight's $0.2 \cdot \sqrt{\max(A,B)}$ scaling. What learning rate and weight decay should you start from?
A. Muon's reference default, lr 0.02 with no weight decay
B. AdamW's tuned learning rate and weight decay
C. Ten times AdamW's learning rate, because orthogonal updates are small
D. A fresh sweep is mandatory: no setting transfers

*Answer:* B. AdamW's tuned learning rate and weight decay. The point of matching the update RMS to about 0.2 is that Muon's steps have the same size as AdamW's, so Moonlight reuses AdamW's learning rate and weight decay directly. The 0.02 default belongs to the original Muon scaling, which uses different units.

**Quiz:** A head's max logit in this batch is 200 and $\tau = 100$. By what factor does QK-clip multiply that head's query weights?
A. 0.5, and the key weights are left alone
B. 0.25, because logits are quadratic in the weights
C. 0.5 for queries and 0.5 for keys
D. About 0.707, and the key weights by the same factor

*Answer:* D. About 0.707, and the key weights by the same factor. $\gamma = 100/200 = 0.5$. Both $W_q$ and $W_k$ are scaled by $\sqrt{0.5} \approx 0.707$, so each logit, a query-key product, is scaled by $0.707^2 = 0.5$ and the max becomes 100. Scaling both by 0.5 would overshoot to 50.

## Lesson 7: Muon in a real training stack: parameter groups, sharding and code

A concrete model first. A two-layer transformer language model has these parameters: a token embedding `emb.weight` ($16 \times 128$, 16 tokens of width 128), per layer the attention matrices `q`, `k`, `v`, `o` ($128 \times 128$ each) and the MLP matrices `up` ($512 \times 128$) and `down` ($128 \times 512$), two RMSNorm gain vectors per layer, a final norm, and the output head `head.weight` ($16 \times 128$). Twelve of them are hidden 2D matrices. Which go to Muon?

**Animation: Which optimizer handles which parameters in a Muon setup**
1. Muon is defined for 2D hidden-layer weights. The Muon post also found it works better when Q, K and V are treated as separate matrices rather than one fused QKV matrix.
2. Scalars and vectors have no singular directions to equalize, so they go to AdamW.
3. The embedding and output head are 2D, but the Muon authors found AdamW works better for them. For embeddings this follows from modular-norm theory; for the head it is empirical.

Two rules decide it. Muon needs a matrix, so vectors (norm gains, biases) go to AdamW; `torch.optim.Muon` raises a `ValueError` if handed a parameter that is not 2D (convolution filters still work if you flatten each one to 2D first, as the CIFAR-10 speedrun does). And the input and output layers go to AdamW even though they are matrices: for the embedding, lesson 3's argument applies (one-hot inputs call for a column-wise norm, not the spectral norm); for the output head the Muon post calls the preference purely empirical. In attention, Q, K and V are the query, key and value projections; the post found Muon works better on them as three separate matrices than as one fused QKV weight.

```
import torch

def split_params(model):
    """Hidden 2D matrices go to Muon; everything else to AdamW."""
    muon, adamw = [], []
    for name, p in model.named_parameters():
        hidden_matrix = p.ndim == 2 and name.startswith("blocks.")
        (muon if hidden_matrix else adamw).append((name, p))
    return muon, adamw

muon_named, adamw_named = split_params(model)     # model: your transformer
print("Muon: ", [n for n, _ in muon_named][:6], "...", len(muon_named))
print("AdamW:", [n for n, _ in adamw_named])
opt_muon = torch.optim.Muon(
    [p for _, p in muon_named], lr=3e-3, weight_decay=0.1, momentum=0.95,
    nesterov=True, ns_steps=5,
    adjust_lr_fn="match_rms_adamw")               # scale by 0.2 sqrt(max(A, B))
opt_adamw = torch.optim.AdamW([p for _, p in adamw_named], lr=3e-3, weight_decay=0.1)
# each step: zero both, loss.backward(), then opt_muon.step(); opt_adamw.step()
```
*On the two-layer model above it prints: Muon gets q, k, v, o, up and down of blocks 0 and 1 (12 matrices); AdamW gets emb.weight, the four per-layer norm gains, norm.weight and head.weight.*

What `torch.optim.Muon` does, from its documentation: momentum $B_t = \mu B_{t-1} + g_t$ (default $\mu = 0.95$), a Nesterov blend $g_t + \mu B_t$ by default, 5 Newton-Schulz steps with Keller Jordan's coefficients, decoupled weight decay (default 0.1), then the step scaled by `adjust_lr_fn`:

- `"original"` (the default): $\sqrt{\max(1, A/B)}$ for an $A \times B$ weight, as in the reference code.
- `"match_rms_adamw"`: $0.2\sqrt{\max(A, B)}$, Moonlight's scaling from lesson 6, so AdamW's learning rate and weight decay can be reused.
- `"spectral_unclamped"`: $\sqrt{A/B}$, the derived factor from lesson 3.

The documentation writes the momentum as a sum, $B_t = \mu B_{t-1} + g_t$, but the code keeps the same moving average as the reference (`buf.lerp_(grad, 1 - momentum)`). The two differ only by an overall factor, and Newton-Schulz divides by the norm first, so the update is the same.

Newton-Schulz itself is ten lines, and you can check what it does with `torch.linalg.svdvals`, which returns singular values. The test matrix below is gradient-like: four strong directions plus a little noise, so its singular values after dividing by the Frobenius norm run from 0.0005 to 0.57.

```
import torch
torch.manual_seed(0)
def newton_schulz(G, steps=5, a=3.4445, b=-4.7750, c=2.0315):
    X = G.bfloat16()
    tall = X.size(0) > X.size(1)
    if tall: X = X.mT                       # work on the short side
    X = X / (X.norm() + 1e-7)               # every singular value <= 1
    for _ in range(steps):
        A = X @ X.mT
        X = a * X + (b * A + c * A @ A) @ X
    return X.mT if tall else X
# a gradient-like matrix: a few strong directions plus noise
G = torch.randn(512, 4) @ torch.randn(4, 256) + 0.05 * torch.randn(512, 256)
s_in = torch.linalg.svdvals(G)
s_out = torch.linalg.svdvals(newton_schulz(G).float())
n = s_in / G.norm()                         # what Newton-Schulz starts from
print("normalized input sigma:", round(n.min().item(), 5), "to", round(n.max().item(), 3))
print("output sigma range:  ", round(s_out.min().item(), 3), "to", round(s_out.max().item(), 3))
print("output sigma median: ", round(s_out.median().item(), 3))
# normalized input sigma: 0.00049 to 0.572
# output sigma range:   0.24 to 1.109
# output sigma median:  0.665
```
*Real output in the comments. Five tuned steps lift the weakest direction from 0.0005 to 0.24 (about 3.44 to the fifth power, 485 times) while the strong ones land between about 0.7 and 1.1: approximately, not exactly, orthogonal.*

We ran exactly this split on a toy. The task: predict the next token of a fixed random chain over 16 tokens in which each token depends on the previous two, so the model must use attention; the best possible loss is about 1.15 nats. The model is the 400K-parameter one above, trained 600 steps (32 sequences of 64 tokens, warmup then linear decay, weight decay 0.1) on a laptop GPU, 2 seeds per setting. Setup A is AdamW on everything; setup B is Muon (`match_rms_adamw`) on the 12 hidden matrices plus AdamW on the rest, with Muon and AdamW inside B sharing one learning rate (which `match_rms_adamw` allows), swept separately for each setup.

Best A: 1.280 at learning rate 0.007 (we added 0.005, 0.007 and 0.014 around its optimum). Best B: 1.201 at 0.02, and B stayed within 0.04 of its best from 0.01 to 0.05, where A rose to 2.1. A toy this small shows that the code runs and how much the sweep matters; it says nothing about LLM scale, which lesson 8 weighs.

**Animation: Toy run: final loss vs learning rate (mean of 2 seeds)**
1. Setup A, AdamW on every parameter. Best of these at 0.01 (1.287); a finer sweep found 1.280 at 0.007. Past 0.01 the loss climbs fast.
2. Setup B, Muon on the hidden matrices plus AdamW on the rest. Best 1.201 at 0.02, and a much wider good range. Toy task, real numbers: about 0.05 nats above the 1.15 floor versus 0.13 for A.

Now the cluster. In **data parallelism** each of the data-parallel ranks (GPUs) holds the full model and processes its own slice of the batch; **ZeRO-1** saves memory by giving each rank only a shard of the optimizer state. A **reduce-scatter** sums gradients across ranks and leaves each rank only its shard of the sum; an **all-gather** gives every rank the full tensor. Moonlight's Distributed Muon keeps this layout and adds one gather, because orthogonalization needs the whole matrix.

**Animation: Distributed Muon on ZeRO-1 (simplified, two data-parallel ranks)**
1. ZeRO-1 shards optimizer state across data-parallel ranks. As with ZeRO-1 AdamW, each rank ends up with the averaged gradient for only its shard of the parameters and keeps only that shard's optimizer state (one momentum buffer).
2. Momentum is elementwise, so each rank updates its shard locally. AdamW could now finish locally too, but Newton-Schulz needs the whole matrix.
3. The extra step: gather the momentum shards into the full matrix. It is sent in bf16, half the bytes of the fp32 collectives.
4. Each rank runs Newton-Schulz on the full matrix, keeps the slice of the update that matches its shard, and discards the rest.
5. Finally the usual ZeRO-1 all-gather of updated parameters. Per element traffic is at most 4 bytes (fp32 gradient reduce-scatter) + 2 (bf16 momentum gather) + 4 (fp32 parameter all-gather) = 10 bytes versus 4 + 4 = 8 for AdamW, so between 1x and 1.25x.

Bytes per rank for one $4096 \times 4096$ matrix (16.8M entries) on 8 data-parallel ranks. In a ring, each rank sends $(N-1)/N = 7/8$ of the tensor for a reduce-scatter or an all-gather (from the performance notes of nccl-tests, NVIDIA's benchmarks for its NCCL collective-communication library).

- **AdamW, ZeRO-1**: fp32 gradient reduce-scatter, $16.8\text{M} \times 4 \times 7/8 = 58.7$ MB, plus fp32 parameter all-gather, another 58.7 MB: 117.4 MB.
- **Distributed Muon**: the same two, plus the bf16 momentum gather, $16.8\text{M} \times 2 \times 7/8 = 29.4$ MB: 146.8 MB, 1.25 times AdamW.

That is Moonlight's upper bound, $(4 + 2 + 4)/(4 + 4)$. They quote the workload as just above 1 up to 1.25 times AdamW's, and report that in practice, with many data-parallel ranks, the extra cost sits close to the lower end.

Moonlight reports that the extra gather and Newton-Schulz work add an optimizer latency that is small next to forward and backward (typically 1% to 3%), and that in their cluster Distributed Muon had no noticeable overhead versus AdamW. Memory is lower than AdamW because Muon keeps one buffer instead of two.

**Animation: Optimizer memory per matrix (millions of floats, incl. gradient)**
1. A 4096 x 4096 matrix. AdamW: gradient plus two moments (3mn). Muon: gradient plus one momentum (2mn). Shampoo and SOAP add two m x m and two n x n matrices: 2m^2 + 2n^2 + 3mn.
2. A 16384 x 4096 MLP matrix. The 16384 x 16384 factors make full SOAP 3.8x AdamW. Rotating only the smaller side and factoring V brings it to 167.8M, below AdamW.

> **key:** Give Muon the hidden 2D matrices (Q, K, V kept separate), AdamW everything else. In PyTorch that is two optimizers stepped together. Distributed, Muon costs one extra bf16 gather per matrix and every rank's Newton-Schulz on the full matrix, against one fewer state buffer than AdamW.

**Quiz:** A team adds Muon to *every* 2D parameter, including the token embedding and the LM head, and sees worse loss than their Muon-plus-AdamW baseline. What is the most likely explanation?
A. Newton-Schulz in bf16 is inaccurate for very wide matrices
B. Muon cannot handle matrices with more rows than columns
C. The embedding and output layers train better with AdamW; Muon is meant for hidden-layer matrices
D. They forgot to normalize by the Frobenius norm

*Answer:* C. The embedding and output layers train better with AdamW; Muon is meant for hidden-layer matrices. Both the Muon post and the reference implementation say input and output layers should use AdamW even though they are 2D. The post links the embedding's different dynamics to modular-norm theory and calls the head's preference for AdamW empirical. Nothing is wrong with the Newton-Schulz math itself.

**Quiz:** With ZeRO-1, why does Distributed Muon need an extra collective that distributed AdamW does not?
A. Newton-Schulz needs the full momentum matrix, but each rank only holds a shard of it
B. Muon's momentum is stored in fp64 and must be broadcast
C. Muon recomputes gradients on every rank
D. Muon needs the Hessian, which is sharded across ranks

*Answer:* A. Newton-Schulz needs the full momentum matrix, but each rank only holds a shard of it. AdamW's update is elementwise, so a rank can update its shard alone. Orthogonalization mixes all entries of the matrix, so Moonlight adds a bf16 DP gather of the momentum, runs Newton-Schulz on the full matrix and keeps only the local slice.

**Quiz:** A model uses one fused $3d \times d$ QKV weight, and the team gives it to Muon. What changes if they split it into three $d \times d$ matrices?
A. Nothing: orthogonalizing the stack is the same as orthogonalizing each block
B. Muon fails on the fused weight because it is not square
C. Splitting only matters for memory: the update is identical but stored differently
D. Each projection gets its own orthogonalized update, so a strong direction in, say, the query gradient no longer dictates the singular directions shared by all three

*Answer:* D. Each projection gets its own orthogonalized update, so a strong direction in, say, the query gradient no longer dictates the singular directions shared by all three. Orthogonalizing a stacked matrix equalizes singular values of the *stack*, so the three blocks share one set of right singular vectors and one budget. Separately, each gets $U_q V_q^\top$, $U_k V_k^\top$, $U_v V_v^\top$. The Muon post reports the split version trains transformers better. Rectangular matrices are fine for Muon.

## Lesson 8: Choosing an optimizer: how much faster is it really?

A paper says its optimizer is 2x faster than AdamW. Faster at what? Suppose it reaches loss 3.0 in 5,000 steps where AdamW needs 10,000: 2x in steps. If each of its steps costs 1.1 times as much wall-clock time, the real speedup is $10{,}000 / (5{,}000 \times 1.1) = 1.82$x. And if the AdamW run used a learning rate nobody tuned, the 2x may be mostly a weak baseline. Reading optimizer claims is a skill of its own.

> **warn:** Do not judge an optimizer by a single untuned comparison. The Muon post argues that the most common reason optimizers that claimed to beat AdamW never caught on is an undertuned AdamW baseline, and proposes competitive benchmarks (like the NanoGPT speedrun record, where anyone can revert to AdamW) as the standard of evidence.

Wen, Hall, Ma and Liang (2025) put the claims to an independent test. They compared AdamW with many alternatives (among them Muon, SOAP, Kron, a Kronecker-factored preconditioner; Lion, a sign-of-momentum method; Sophia, which uses a Hessian-diagonal estimate; and MARS, a variance-reduced AdamW) at 130M to 1.2B parameters and 1 to 8 times the Chinchilla data ratio (about 20 tokens per parameter), tuning each optimizer's hyperparameters separately by coordinate descent (sweep one hyperparameter at a time, keep the best, repeat until no single change helps) and extrapolating the tuned values to 1.2B with a fitted scaling law. Their findings:

- Tuning matters on its own: changing just AdamW's learning rate in the widely copied GPT-3 recipe gave up to a 2x speedup on a 130M model.
- No optimizer reached the claimed 2x. The matrix-based ones (Muon, SOAP, Kron) beat the elementwise ones, about 1.3x to 1.4x for models up to 520M, but the gain fell to about 1.1x at 1.2B.
- The ranking depends on data: Muon was best at 1 to 4x Chinchilla, while SOAP and Kron overtook it at 8x and beyond.

**Animation: Claimed versus independently measured speedup over AdamW**
1. Claims as Wen et al. summarize them: Moonlight reported Muon reaching AdamW's loss with about 52% of the FLOPs (about 2x); the SOAP paper about 1.4x. The other bars are the 1x baseline.
2. Wen et al., with every optimizer tuned: matrix-based optimizers reach about 1.4x at 130M and 1.3x up to 520M (at most 1.4x in any setting) and about 1.1x at 1.2B. Approximate values from the paper's text, not read off a table.

Three habits follow from the paper, and they apply to any optimizer claim:

1. **Equal tuning.** Each method, baseline included, gets its own sweep. Hyperparameters do not transfer between optimizers: Lion's best weight decay was about 0.6 against AdamW's 0.1.
2. **Several scales and data ratios.** A gain at 130M and 1x Chinchilla says little about 1.2B or 8x.
3. **Compare at the end of training.** Loss curves of different optimizers can cross several times while the learning rate decays, so a mid-run checkpoint can rank them the wrong way. Wen et al. point out that Moonlight's MoE comparison used checkpoints whose learning rates were not fully decayed, and a low AdamW learning rate in its scaling runs.

Also check the unit: steps, tokens, FLOPs and wall-clock time are four different speedups.

A different question is what an optimizer does for *time* when you add hardware. Essential AI (2025) measured how many devices and hours each optimizer needs to reach a target loss. Muon stayed data efficient at batch sizes far beyond the critical batch size from lesson 5, so it reaches the same loss with more devices in less time: it expands the compute-time frontier. The ratio of tokens AdamW needed to Muon's stayed above 1 and did not shrink as batches grew; at 1B, 2B and 4B parameters, AdamW needed about 2B extra tokens to reach a loss of 3.2 nats. They also tuned Muon's hyperparameters with muP (which carries tuned settings from narrow to wide models) plus a telescoping search, which re-sweeps a shrinking grid at each larger width to absorb what muP gets wrong.

One warning from the Moonlight report concerns fine-tuning. They pretrained with Muon and with AdamW to 1.2T tokens, then did supervised fine-tuning (SFT), further training on curated prompt and answer pairs, with each optimizer. Muon pretraining followed by Muon SFT scored best on every benchmark they list, but mixing optimizers gave no consistent advantage to Muon SFT, and Muon SFT on the AdamW-pretrained Qwen2.5-7B (an open 7B model from Alibaba) was only on par with Adam SFT.

The figure scores three benchmarks. **MMLU** (Massive Multitask Language Understanding) is multiple-choice questions across 57 subjects, asked here 0-shot (no worked examples in the prompt) with chain of thought (the model writes its reasoning before answering). **HumanEval** is 164 Python programming problems checked by unit tests; pass@1 is the fraction solved by the first sample. **GSM8K** is about 8,500 grade-school math word problems.

**Animation: Moonlight SFT ablation: pretraining optimizer then SFT optimizer**
1. MMLU (0-shot, chain of thought). Muon then Muon scores 55.7, the best of the four.
2. HumanEval pass@1. Muon then Muon leads with 57.3; the other three are within about 1.3 points of each other.
3. GSM8K. Muon then Muon is best at 68.0, but Muon SFT on an AdamW-pretrained model is the worst (62.1). The benefit comes mostly from pretraining with Muon.

The Newton-Schulz polynomial itself is still being improved. **Polar Express** (Amsel, Persson, Musco and Gower, 2025) asks for the best composition of odd quintics for a fixed number of steps: given bounds $[\ell, u]$ on the singular values, pick each step's polynomial to map the current interval as close to 1 as possible in the worst case (a minimax problem), and they prove that this greedy choice is optimal for the whole composition. So the coefficients change every step. They use $\ell = 10^{-3}$ for bfloat16, add a safety factor of 1.01 (each polynomial is applied to $x/1.01$, and the input is normalized by 1.01 times its Frobenius norm), and report lower validation loss than Muon's fixed coefficients when training GPT-2 on FineWeb.

**Animation: Our 4 x 4 example after 5 steps: fixed coefficients vs Polar Express**
1. Muon's fixed (3.4445, -4.7750, 2.0315), 5 steps, from the normalized values 0.969, 0.242, 0.048, 0.0005: 0.739, 0.745, 0.758, 0.226.
2. Polar Express's first five polynomials: 1.064, 1.086, 0.894, 0.439. Closer to 1 everywhere. The weakest value (0.0005) starts below the assumed bound of 0.001, so it is still catching up.

Over every starting value from 0.001 to 1, five fixed-coefficient steps end anywhere between 0.47 and 1.20, while five Polar Express steps end between 0.84 and 1.12 (our script, using the coefficients printed in the paper). The intermediate steps of Polar Express swing further, since its first polynomial has slope 8.2 at zero, but only the final result is used as the update.

How to choose, based on what these sources show:

- **Muon** for the hidden matrices of a transformer you pretrain from scratch, with AdamW for the rest. Cheapest state, under 1% extra FLOPs (1% to 3% measured latency at scale), a PyTorch implementation, the most LLM-scale evidence (Moonlight, Kimi K2) and, in one study, a gain that holds at large batch sizes. Expect something nearer 1.1x to 1.3x than 2x against a well-tuned AdamW.
- **SOAP** when you can afford $O(m^2 + n^2)$ extra memory per layer, want Adam-like hyperparameters, or train far past the Chinchilla ratio, where Wen et al. found it overtaking Muon.
- **Distributed Shampoo** when you want the AlgoPerf-winning, production-hardened implementation and will tune its exponent, epsilon, grafting and frequency.
- **AdamW** remains the safe default for fine-tuning a model pretrained with AdamW.

> **key:** An optimizer claim is only as good as its baseline. Ask: was the baseline tuned as hard, at more than one scale and data ratio, compared at the end of training, and in which unit (steps, tokens, FLOPs or hours)? Independent tests put matrix optimizers ahead of AdamW, by less than first reported.

**Quiz:** A paper compares its optimizer to AdamW at the halfway checkpoint of a run with cosine learning-rate decay and reports 1.8x fewer steps to reach AdamW's halfway loss. What is the main problem?
A. Nothing, as long as both runs used the same batch size
B. Mid-run, neither learning rate has finished decaying, and loss curves can cross during the decay, so the ranking at the end may differ
C. Speedups must be measured in FLOPs, never in steps
D. Cosine decay is not allowed for second-order optimizers

*Answer:* B. Mid-run, neither learning rate has finished decaying, and loss curves can cross during the decay, so the ranking at the end may differ. Wen et al. show loss curves of different optimizers crossing several times while the learning rate decays, so intermediate checkpoints can mislead. Compare at the end of each run's planned budget, ideally across several budgets. The unit matters too, but steps are a legitimate unit if reported as such.

**Quiz:** Which comparison gives the most trustworthy estimate of an optimizer's speedup over AdamW?
A. The new optimizer with a swept learning rate against AdamW with the learning rate from the GPT-3 recipe
B. Both optimizers with the same fixed learning rate and weight decay, to keep the comparison controlled
C. A single 1.2B run with each optimizer's default settings
D. Each optimizer tuned separately, at several model sizes and data ratios, compared at the end of training

*Answer:* D. Each optimizer tuned separately, at several model sizes and data ratios, compared at the end of training. Shared hyperparameters are not neutral: Lion's best weight decay is about 0.6 versus AdamW's 0.1, so fixing them favors one side. An untuned baseline can inflate a gain by up to 2x. A single run at one scale says little about others.

## Sources

- [Keller Jordan et al., Muon: An optimizer for hidden layers in neural networks (2024)](https://kellerjordan.github.io/posts/muon/)
- [KellerJordan/Muon reference implementation (GitHub)](https://github.com/KellerJordan/Muon)
- [Liu et al., Muon is Scalable for LLM Training (Moonlight, 2025)](https://arxiv.org/abs/2502.16982)
- [Gupta, Koren, Singer, Shampoo: Preconditioned Stochastic Tensor Optimization (2018)](https://arxiv.org/abs/1802.09568)
- [Vyas et al., SOAP: Improving and Stabilizing Shampoo using Adam (2024)](https://arxiv.org/abs/2409.11321)
- [Shi et al., A Distributed Data-Parallel PyTorch Implementation of the Distributed Shampoo Optimizer (2023)](https://arxiv.org/abs/2309.06497)
- [Bernstein and Newhouse, Old Optimizer, New Norm: An Anthology (2024)](https://arxiv.org/abs/2409.20325)
- [Anil et al., Scalable Second Order Optimization for Deep Learning (2020)](https://arxiv.org/abs/2002.09018)
- [Kimi Team, Kimi K2: Open Agentic Intelligence (2025)](https://arxiv.org/abs/2507.20534)
- [nikhilvyas/SOAP reference implementation (GitHub)](https://github.com/nikhilvyas/SOAP)
- [Jeremy Bernstein, Deriving Muon (2025)](https://jeremybernste.in/writing/deriving-muon)
- [Large et al., Scalable Optimization in the Modular Norm (2024)](https://arxiv.org/abs/2405.14813)
- [Morwani et al., A New Perspective on Shampoo's Preconditioner (2024)](https://arxiv.org/abs/2406.17748)
- [PyTorch documentation, torch.optim.Muon](https://docs.pytorch.org/docs/stable/generated/torch.optim.Muon.html)
- [NVIDIA nccl-tests, performance notes (collective bandwidth factors)](https://github.com/NVIDIA/nccl-tests/blob/master/doc/PERFORMANCE.md)
- [Wen, Hall, Ma, Liang, Fantastic Pretraining Optimizers and Where to Find Them (2025)](https://arxiv.org/abs/2509.02046)
- [Essential AI, Practical Efficiency of Muon for Pretraining (2025)](https://arxiv.org/abs/2505.02222)
- [Amsel et al., The Polar Express: Optimal Matrix Sign Methods and Their Application to the Muon Algorithm (2025)](https://arxiv.org/abs/2505.16932)
