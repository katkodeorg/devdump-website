# Linear algebra intuition: vectors, dot products and matrices

Vectors, dot products and matrices as maps, then rank, inverses, projections and least squares, eigenvectors and the SVD, tensor shapes and broadcasting, and how they power linear layers and attention.

ML foundations · Foundation · 11 lessons · about 140 minutes · https://devdump.katkode.com/courses/study-linear-algebra-intuition-vectors-matrices-dot-products

## What you will learn

- Explain a vector as both a list of numbers and an arrow, and compute sums, scalings, norms and distances
- Compute a dot product and cosine similarity and explain why raw dot products mix direction with length
- Explain a matrix-vector product in both the row view and the column view
- Predict the shape and cost of a matrix product and explain why AB usually differs from BA
- Use span, rank and the determinant to decide if Ax = b is solvable, and solve it without forming the inverse
- Project onto a line or column space and fit least squares with the normal equations
- Compute eigenvectors and the SVD of a 2 x 2 matrix and use them for power iteration, low-rank approximation and PCA
- Predict tensor shapes under batched matmul and broadcasting, and read y = xW^T + b and attention scores as dot products

## Lesson 1: A vector is a list of numbers and an arrow at the same time

Almost everything a neural network touches is stored as a list of numbers: a pixel patch, a user profile, a word's embedding (a learned list of numbers that stands for the word). Linear algebra is the toolkit for doing arithmetic on such lists all at once. This course builds the ideas you need to read ML papers and code: vectors, the dot product and matrices first, then what a matrix can reach and undo (rank and inverses), projections and least squares, eigenvectors and the SVD, and the tensor shapes real code uses.

A **vector** is an ordered list of numbers, called its **components**. The vector $\mathbf{a} = [3, 4]$ has 2 components, so it lives in 2-dimensional space, written $\mathbb{R}^2$. The R in that name stands for the real numbers, every point on the number line including negatives and fractions, and the exponent says how many of them make one vector: $\mathbb{R}^2$ is the set of all pairs. An embedding with 768 components lives in $\mathbb{R}^{768}$. The number of components is the vector's **dimension**.

The same vector has a second reading: an arrow from the origin (the point $(0, 0)$ where the axes cross) to the point $(3, 4)$, going 3 steps along the first axis and 4 along the second. Programmers use the list view; geometry uses the arrow view. The power of linear algebra is that every operation makes sense in both views, so you can compute with lists and reason with arrows.

Two operations are at the heart of every vector space:

- **Addition** works component by component: $[3,4] + [1,2] = [4,6]$. As arrows, you place $\mathbf{b}$ at the tip of $\mathbf{a}$ and the sum points to where you end up.
- **Scalar multiplication** multiplies every component by one number (a **scalar**): $2[3,4] = [6,8]$. As an arrow, it stretches by 2 without turning. A negative scalar flips the arrow to point the opposite way.

**Animation: Component-wise arithmetic on a = [3, 4] and b = [1, 2]**
1. Two vectors in R^2. Index 0 is the first component, index 1 the second. Operations line up components with the same index.
2. a + b: add index 0 (3 + 1 = 4) and index 1 (4 + 2 = 6). As arrows, walking along a and then along b ends at (4, 6).
3. 2a: every component doubles to [6, 8]. Same direction as a, twice as long.
4. a - b = a + (-1)b = [2, 2]. Subtraction gives the arrow that goes from the tip of b to the tip of a.
5. Length of a: sqrt(3^2 + 4^2) = sqrt(25) = 5. The result row now holds the squares 9 and 16 that get summed.

The **length** (or **norm**) of a vector is the Pythagorean distance from the origin to its tip. Here is where it comes from: the arrow to $(3, 4)$ is the long side (the hypotenuse) of a right triangle whose legs are 3 along the first axis and 4 along the second. Pythagoras says the hypotenuse squared equals the sum of the squared legs: $3^2 + 4^2 = 9 + 16 = 25$, so the length is $\sqrt{25} = 5$. For $\mathbf{b} = [1,2]$ it is $\sqrt{1 + 4} = \sqrt{5} \approx 2.236$. In 3 dimensions you apply the same step twice: first the diagonal across the floor, then the hypotenuse up to the tip, which adds a third square. Repeating that gives the rule for any dimension: square every component, add, take the square root.

$$
\|\mathbf{a}\| = \sqrt{a_1^2 + a_2^2 + \cdots + a_n^2}
$$
*The Euclidean (L2) norm: the straight-line length of ordinary geometry, called L2 because it raises each component to the power 2. A unit vector has norm 1; dividing any nonzero vector by its norm gives the unit vector pointing the same way.*

**Predict:** $\|\mathbf{a}\| = 5$ and $\|\mathbf{b}\| \approx 2.236$. Is $\|\mathbf{a}+\mathbf{b}\|$ equal to $5 + 2.236 = 7.236$?

*Answer:* **Almost, but no.** $\mathbf{a}+\mathbf{b} = [4,6]$ and $\sqrt{16+36} = \sqrt{52} \approx 7.211$, slightly less than 7.236. Lengths add exactly only when the arrows point the same way. Otherwise the shortcut is shorter than the two legs: this is the **triangle inequality**, $\|\mathbf{a}+\mathbf{b}\| \le \|\mathbf{a}\| + \|\mathbf{b}\|$. Here a and b point in nearly the same direction (about 10 degrees apart; the next lesson shows how to compute that angle), so the gap is small.

The L2 norm is not the only way to measure size. Goodfellow et al. list the ones ML uses most:

- **L1 norm** (also called the Manhattan norm): add the absolute values, $|3| + |4| = 7$ for $\mathbf{a}$. It grows at the same rate everywhere, even right next to 0, so it is used when telling exactly-zero entries from small nonzero ones matters, as in L1 regularization.
- **Max norm** (L-infinity): the largest absolute component, 4 for $\mathbf{a}$.

The **distance** between two vectors is the norm of their difference. For $\mathbf{a} = [3,4]$ and $\mathbf{b} = [1,2]$, $\mathbf{a} - \mathbf{b} = [2,2]$, so the L2 distance is $\sqrt{8} \approx 2.83$ and the L1 distance is 4. Matrices get a size too: the **Frobenius norm** squares every entry, adds them all and takes the square root, the L2 norm of the matrix read as one long list.

> **warn:** Adding vectors of different dimensions is undefined in math. NumPy and PyTorch will sometimes *broadcast* (silently repeat) a smaller array to fit, so shape bugs can produce a result instead of an error. Always know the shape of every array you add. The tensors lesson gives the exact rule.

> **key:** A vector is an ordered list of $n$ numbers and also an arrow in $n$-dimensional space. Addition and scaling act component by component; the norm is the arrow's length.

**Quiz:** An embedding $\mathbf{v} = [0.6, 0.8]$ is multiplied by the scalar $-2$. What happens to it as an arrow?
A. It points the opposite way and its length becomes 2
B. It rotates 90 degrees and keeps its length
C. It points the opposite way and its length becomes -2
D. It keeps its direction and its length becomes 2

*Answer:* A. It points the opposite way and its length becomes 2. $-2\mathbf{v} = [-1.2, -1.6]$, whose norm is $\sqrt{1.44+2.56} = 2$. The minus sign flips the direction; lengths are never negative, so the length is $|{-2}| \times 1 = 2$. Scaling never rotates by anything other than 0 or 180 degrees.

**Quiz:** You store 1,000 user profiles, each with 32 numeric features, as vectors. Which statement is right?
A. Each profile is a vector in R^1000
B. You cannot add two profiles because their features have different meanings
C. Each profile is a vector in R^32, and you can add two profiles component by component
D. Each feature is a vector in R^32

*Answer:* C. Each profile is a vector in R^32, and you can add two profiles component by component. Each profile has 32 components, so it lives in $\mathbb{R}^{32}$. The math allows adding any two vectors of the same dimension; whether the sum is *meaningful* depends on the features, but averaging profiles (add, then scale by 1/2) is a common and legal operation.

**Quiz:** What is the L2 distance between $[1, 5]$ and $[4, 1]$, and what is the L1 distance?
A. L2 distance 7, L1 distance 5
B. L2 distance 25, L1 distance 7
C. L2 distance 5, L1 distance 7
D. L2 distance 5, L1 distance 5

*Answer:* C. L2 distance 5, L1 distance 7. The difference is $[-3, 4]$. L2: $\sqrt{9 + 16} = 5$. L1: $|{-3}| + |4| = 7$. 25 is the squared L2 distance, before the square root. The L1 distance is never smaller than the L2 distance, because walking along the axes is never shorter than the straight line.

## Lesson 2: The dot product: one number that measures alignment

The **dot product** of two vectors with the same dimension multiplies matching components and adds the results. It turns two vectors into one scalar. For $\mathbf{a}=[3,4]$ and $\mathbf{b}=[1,2]$: $3 \times 1 + 4 \times 2 = 11$.

$$
\mathbf{a}\cdot\mathbf{b} = \sum_{i=1}^{n} a_i b_i = a_1 b_1 + a_2 b_2 + \cdots + a_n b_n
$$
*Algebraic definition. It is symmetric: a.b = b.a.*

Why is this one number so useful? Because it also has a geometric meaning. If $\theta$ is the angle between the two arrows, the dot product equals the product of the lengths times $\cos\theta$. The cosine is 1 when the arrows point the same way, 0 when they are perpendicular, and -1 when they point in opposite directions.

$$
\mathbf{a}\cdot\mathbf{b} = \|\mathbf{a}\|\,\|\mathbf{b}\|\cos\theta
$$
*Geometric form. Both formulas give the same number; the course examples check this with real values.*

Where does the cosine come from? Draw the triangle whose sides are $\mathbf{a}$, $\mathbf{b}$ and the arrow $\mathbf{a}-\mathbf{b}$ joining their tips. The **law of cosines**, Pythagoras extended to any angle, says the squared length of that third side is the squared length of a plus the squared length of b, minus 2 times both lengths times $\cos\theta$; at 90 degrees the extra term is 0 and you get Pythagoras back. Now compute the same squared length from components: each component gives $(a_i - b_i)^2 = a_i^2 + b_i^2 - 2a_ib_i$, so the total is the squared length of a plus the squared length of b, minus 2 times the dot product. Both describe one number, so the dot product must equal the two lengths times $\cos\theta$. With our pair: $\mathbf{a}-\mathbf{b} = [2, 2]$ has squared length 8, so $25 + 5 - 8 = 22$, and half of 22 is 11, exactly the dot product.

$$
\|\mathbf{a}-\mathbf{b}\|^2 = \|\mathbf{a}\|^2 + \|\mathbf{b}\|^2 - 2\|\mathbf{a}\|\,\|\mathbf{b}\|\cos\theta = \|\mathbf{a}\|^2 + \|\mathbf{b}\|^2 - 2\,\mathbf{a}\cdot\mathbf{b}
$$
*The law of cosines (middle) and the component expansion (right) describe the same squared length, so the dot product must equal the two lengths times cos theta.*

Now use it to find the angle. The two lengths multiply to $5 \times 2.236 = 11.18$, so $\cos\theta = 11/11.18 = 0.984$, and $\theta \approx 10.3$ degrees, the angle whose cosine is 0.984 (found with the inverse cosine, arccos): the arrows almost line up. Rotate $\mathbf{a}$ by 90 degrees to $[-4, 3]$ and the dot product with $\mathbf{a}$ is $-12 + 12 = 0$. Flip it to $-\mathbf{a}$ and you get $-25$.

**Animation: Dot product as a function of the angle**
1. With |a||b| = 11.18 (our pair), the dot product is 11 at 10.3 degrees. It falls as the angle opens and crosses 0 at 90 degrees.
2. Two vectors of length 5, like a and a turned copy of a, have |a||b| = 25: the dot product runs from +25 (same direction) to -25 (opposite). At 0 degrees it is a . a = |a|^2 = 25.
3. Short vectors (|a||b| = 2) give small dot products at every angle. The sign tells you the direction; the size mixes direction with length.

A second geometric reading: $\mathbf{a}\cdot\mathbf{b} / \|\mathbf{a}\|$ is the **projection** length, how far $\mathbf{b}$ reaches along the direction of $\mathbf{a}$. To see why, drop a perpendicular from the tip of $\mathbf{b}$ onto the line through $\mathbf{a}$: it makes a right triangle whose hypotenuse is the length of b, so the side along $\mathbf{a}$ is the length of b times $\cos\theta$, which by the geometric form is the dot product divided by the length of a. For our pair it is $11/5 = 2.2$. If you think of $\mathbf{a}$ as a unit-length detector of some pattern, the dot product reports how much of that pattern $\mathbf{b}$ contains.

Now a toy embedding example (made-up 4-dimensional vectors; real embeddings are learned and have hundreds of components). Query: *cat* $=[0.8, 0.6, 0.1, 0]$. Candidates: *kitten* $=[0.4, 0.3, 0.05, 0]$, which is exactly half of cat, *dog* $=[0.6, 0.7, 0.2, 0.1]$ and *car* $=[0.1, 0, 0.9, 0.7]$.

**Animation: Computing cat . dog one component at a time**
1. Line up components with the same index. Nothing computed yet.
2. Index 0: 0.8 x 0.6 = 0.48. Both vectors are large here, so this pair contributes most.
3. Index 1: 0.6 x 0.7 = 0.42, running sum 0.90.
4. Index 2: 0.1 x 0.2 = 0.02. Index 3: 0 x 0.1 = 0, because cat has nothing in that component.

**Predict:** Rank kitten, dog and car by their **dot product** with cat. Does the winner match your intuition that kitten is the closest word?

*Answer:* Dot products: dog **0.92**, kitten **0.505**, car **0.17**. Dog wins, even though kitten points in *exactly* the same direction as cat. Kitten loses only because it is a shorter vector (norm 0.50 versus 0.95 for dog). The raw dot product mixes *direction* with *length*.

The fix is to divide out the lengths. **Cosine similarity** is the dot product of the two vectors after scaling each to unit length, which is exactly $\cos\theta$. It ignores length and keeps only direction, so it always lies between -1 and 1.

$$
\cos(\mathbf{a},\mathbf{b}) = \frac{\mathbf{a}\cdot\mathbf{b}}{\|\mathbf{a}\|\,\|\mathbf{b}\|}
$$

**Animation: Similarity to cat: raw dot product versus cosine**
1. Raw dot product with cat. Dog (0.92) beats kitten (0.505) because dog's vector is longer.
2. Cosine similarity: kitten 1.000 (same direction), dog 0.965, car 0.148. Dividing out the lengths restores the intuitive ranking.

> **warn:** A dot product of 0 does not mean the vectors are unrelated in every sense; it means they are **perpendicular** (orthogonal). And a big dot product does not by itself mean similar direction: it can come from long vectors. When you want direction only, normalize first or use cosine.

> **tip:** Many vector databases (stores that hold embeddings and return the ones nearest a query) and embedding pipelines normalize every vector to unit length once, at write time. After that, the cheap dot product *is* the cosine similarity, because both norms are 1.

> **key:** $\mathbf{a}\cdot\mathbf{b} = \sum_i a_i b_i = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta$. Its sign says whether two vectors point the same way (positive), at right angles (zero), or opposite (negative). Cosine similarity is the dot product with lengths divided out.

**Quiz:** Two unit vectors have a dot product of 0.5. What is the angle between them?
A. 30 degrees
B. 60 degrees
C. 45 degrees
D. It depends on their dimension

*Answer:* B. 60 degrees. For unit vectors the dot product equals $\cos\theta$, and the cosine of 60 degrees is 0.5. The formula holds in any dimension, because any two vectors lie in one flat plane (the plane of all their combinations), and the angle is measured inside it.

**Quiz:** A search system ranks documents by raw dot product with the query embedding. Users complain that long, rambling documents always win. Which change most directly targets the cause?
A. Use more embedding dimensions
B. Square every dot product before ranking
C. Add a constant to every component of the query
D. Rank by cosine similarity, or normalize all embeddings to unit length

*Answer:* D. Rank by cosine similarity, or normalize all embeddings to unit length. If document vectors grow longer with document length, the dot product rewards that length. Dividing by the norms (cosine) keeps only direction. More dimensions or squaring the score keeps the length effect; adding a constant changes the query's direction, not the bias.

## Lesson 3: A matrix is a function that moves every vector

A **matrix** is a rectangular grid of numbers with $m$ rows and $n$ columns, called an $m \times n$ matrix. Its most important job: multiplying it by a vector with $n$ components produces a new vector with $m$ components. So a matrix *is* a function from $\mathbb{R}^n$ to $\mathbb{R}^m$, and a special kind, a **linear map**: it sends sums to sums and scaled vectors to scaled vectors.

There are two equivalent ways to compute $A\mathbf{x}$, and you should know both.

1. **Row view:** output component $i$ is the dot product of row $i$ of $A$ with $\mathbf{x}$.
2. **Column view:** the output is a weighted sum of the columns of $A$, with weights $x_1, x_2, \ldots$

$$
A\mathbf{x} = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}\begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 2\cdot 1 + 1\cdot 2 \\ 1\cdot 1 + 3\cdot 2 \end{bmatrix} = 1\begin{bmatrix} 2 \\ 1 \end{bmatrix} + 2\begin{bmatrix} 1 \\ 3 \end{bmatrix} = \begin{bmatrix} 4 \\ 7 \end{bmatrix}
$$
*Row view (middle) and column view (right) give the same answer.*

**Animation: Row view then column view of A x with x = [1, 2]**
1. A is 2 x 2. It will act on x = [1, 2].
2. Row view, output 1: row 1 dot x = 2 x 1 + 1 x 2 = 4.
3. Row view, output 2: row 2 dot x = 1 x 1 + 3 x 2 = 7. Output: [4, 7].
4. Column view: take 1 copy of column 1, [2, 1] ...
5. ... plus 2 copies of column 2, [1, 3]: [2, 1] + [2, 6] = [4, 7]. Same answer, different story.

The column view gives the key geometric fact. Feed in the **basis vectors** $\mathbf{e}_1 = [1,0]$ and $\mathbf{e}_2 = [0,1]$ (unit arrows along each axis). They are called a **basis** because every vector in the plane is built from them in exactly one way (the span and rank lesson says precisely what that takes). $A\mathbf{e}_1$ picks out column 1 and $A\mathbf{e}_2$ picks out column 2. Every other vector is a combination $x_1\mathbf{e}_1 + x_2\mathbf{e}_2$, and linearity means it lands on $x_1(\text{col }1) + x_2(\text{col }2)$. **The columns tell you where the axes land, and that determines where everything lands.**

**Animation: Three matrices acting on x = [3, 4]**
1. Rotation by 90 degrees counterclockwise: columns [0, 1] and [-1, 0] are where e1 and e2 land. [3, 4] goes to [-4, 3]. Length stays 5, and x . Ax = 0.
2. Scaling diag(2, 0.5), the matrix with 2 and 0.5 on its diagonal and 0 elsewhere: stretch axis 1 by 2, squash axis 2 by half. [3, 4] goes to [6, 2]. Different stretch per axis changes direction too.
3. Shear [[1, 1], [0, 1]]: e1 stays, e2 tilts to [1, 1]. [3, 4] goes to [3 + 4, 4] = [7, 4]. Grid lines stay parallel and evenly spaced.

In code, the row view is a double loop: for each output component, accumulate a dot product. An $m \times n$ matrix times a vector costs $m \times n$ multiply-adds. Step through it below with the same $A$ and $\mathbf{x}$.

**Animation: Matrix-vector product as a double loop**
1. Set up A (2 x 2), the input x and an output y of zeros, one slot per row of A.
2. i = 0, j = 0: y[0] += A[0][0] x x[0] = 2 x 1.
3. i = 0, j = 1: y[0] += 1 x 2. Row 1 dot x is finished: 4.
4. i = 1, j = 0: y[1] += 1 x 1.
5. i = 1, j = 1: y[1] += 3 x 2. Four multiply-adds for a 2 x 2 matrix.
6. Result matches the column view: [4, 7].

**Predict:** A matrix $B$ sends $\mathbf{e}_1$ to $[2, 0]$ and $\mathbf{e}_2$ to $[0, 3]$. Without writing $B$, where does $[1, 1]$ go?

*Answer:* $[1,1] = \mathbf{e}_1 + \mathbf{e}_2$, so it lands on $[2,0] + [0,3] = [2, 3]$. That is all linearity means: knowing where the basis vectors go determines the whole map. Here $B = \begin{bmatrix}2&0\\0&3\end{bmatrix}$, its columns are those two images.

> **warn:** Not every useful function is linear. $f(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ with $\mathbf{b} \ne 0$ is **affine**: it moves the origin, so $f(\mathbf{0}) = \mathbf{b}$ instead of $\mathbf{0}$. Neural network layers are affine, and their activation functions (like ReLU, explained next) are not linear at all. That nonlinearity is what lets a deep network do more than one big matrix could.

An **activation function** is a fixed function applied to every component after a layer's affine step. The most common is ReLU, short for rectified linear unit, which outputs the larger of 0 and its input, written $\max(0, x)$: positive values pass through and negatives become zero. Its graph is a line bent at 0, and that bend breaks linearity: ReLU of -1 plus ReLU of 1 is 1, but ReLU of their sum, 0, is zero. Without such a bend, depth would buy nothing: applying one affine map after another is again a single affine map, one matrix plus one bias, as the next lesson's rule for composing matrices shows.

> **key:** $A\mathbf{x}$ is both a stack of dot products (one per row) and a weighted sum of columns. The columns of $A$ are the images of the basis vectors, so they fully describe the map.

**Quiz:** $A$ has shape $3 \times 5$. Which input can it multiply, and what comes out?
A. A vector with 5 components; out comes a vector with 3
B. A vector with 3 components; out comes a vector with 5
C. Any vector; out comes a 3 x 5 matrix
D. A vector with 15 components; out comes a scalar

*Answer:* A. A vector with 5 components; out comes a vector with 3. Each row has 5 entries and is dotted with $\mathbf{x}$, so $\mathbf{x}$ needs 5 components. There are 3 rows, so 3 output components. An $m \times n$ matrix maps $\mathbb{R}^n$ to $\mathbb{R}^m$.

**Quiz:** Is $f(\mathbf{x}) = A\mathbf{x}$ guaranteed to satisfy $f(2\mathbf{x}) = 2f(\mathbf{x})$ for every matrix $A$?
A. Only if A is square
B. Only if A is a rotation
C. Yes, for every matrix A
D. No, only if A has no negative entries

*Answer:* C. Yes, for every matrix A. Each output component is $\sum_j A_{ij}(2x_j) = 2\sum_j A_{ij}x_j$. Scaling passes through any matrix. This is half of the definition of linearity; the other half is $f(\mathbf{x}+\mathbf{y}) = f(\mathbf{x}) + f(\mathbf{y})$.

## Lesson 4: Matrix multiplication: composing maps and checking shapes

If a matrix is a function, multiplying two matrices is **composing** two functions. $(AB)\mathbf{x}$ means: first apply $B$, then apply $A$. The product $AB$ is a single matrix that does both in one step. That is why the rule for computing it looks the way it does. Derive it from the matrix-vector lesson: column $j$ of $AB$ is where $AB$ sends the basis vector $\mathbf{e}_j$. $B$ sends $\mathbf{e}_j$ to its own column $j$, and $A$ then moves that column, so column $j$ of $AB$ is $A$ times column $j$ of $B$. By the row view, entry $i$ of that result is the dot product of row $i$ of $A$ with column $j$ of $B$.

$$
C = AB, \qquad C_{ij} = \sum_{k} A_{ik} B_{kj}
$$
*Entry (i, j) is the dot product of row i of A with column j of B.*

Shapes must chain. If $A$ is $m \times n$ and $B$ is $n \times p$, the inner sizes match ($n$) and $C$ is $m \times p$. If the inner sizes differ, the product is undefined, and NumPy's `@` raises an error. Computing $C$ takes $m \times n \times p$ multiply-adds: $mp$ entries, each a dot product of length $n$.

Worked example. $M = \begin{bmatrix}1&2&0\\0&1&3\end{bmatrix}$ is $2 \times 3$ and $N = \begin{bmatrix}1&0\\2&1\\0&4\end{bmatrix}$ is $3 \times 2$. The inner sizes are both 3, so $MN$ is $2 \times 2$.

**Animation: Filling C = MN one dot product at a time**
1. C will be 2 x 2: one entry per (row of M, column of N) pair. All entries start at 0 as placeholders.
2. C11 = [1, 2, 0] . [1, 2, 0] = 1 + 4 + 0 = 5.
3. C12 = [1, 2, 0] . [0, 1, 4] = 0 + 2 + 0 = 2.
4. C21 = [0, 1, 3] . [1, 2, 0] = 0 + 2 + 0 = 2.
5. C22 = [0, 1, 3] . [0, 1, 4] = 0 + 1 + 12 = 13. Total work: 2 x 3 x 2 = 12 multiply-adds.

**Predict:** $M$ is $2 \times 3$ and $N$ is $3 \times 2$. Is $NM$ the same as $MN$?

*Answer:* **Not even the same shape.** $NM$ is $3 \times 3$: $\begin{bmatrix}1&2&0\\2&5&3\\0&4&12\end{bmatrix}$, while $MN$ is $2 \times 2$. Matrix multiplication is **not commutative**: order matters, just like putting on socks then shoes is different from shoes then socks.

Even square matrices usually do not commute. Take the rotation $R$ by 90 degrees and the scaling $S = \text{diag}(2, 0.5)$ from the last lesson and apply both to $\mathbf{x} = [3,4]$. Rotate then scale ($SR\mathbf{x}$) gives $[-8, 1.5]$. Scale then rotate ($RS\mathbf{x}$) gives $[-2, 6]$.

**Animation: Order matters: S R x versus R S x for x = [3, 4]**
1. Both paths start at x = [3, 4].
2. Path 1 rotates first: R x = [-4, 3]. Path 2 scales first: S x = [6, 2].
3. Path 1 now scales: S [-4, 3] = [-8, 1.5]. Path 2 now rotates: R [6, 2] = [-2, 6]. Different results, so SR is not RS.

$$
SR = \begin{bmatrix}0&-2\\0.5&0\end{bmatrix} \ne RS = \begin{bmatrix}0&-0.5\\2&0\end{bmatrix}
$$
*Multiply each by [3, 4] to reproduce the two paths.*

Two properties do hold and you will use them constantly. Multiplication is **associative**: $A(BC) = (AB)C$. In words, multiplying $B$ by $C$ first and then applying $A$ gives the same matrix as multiplying $A$ by $B$ first and then applying that to $C$, because both describe one composition: apply $C$, then $B$, then $A$. So you may group a chain however is cheapest. And the **transpose** $A^\top$ (rows become columns, so entry $(i, j)$ moves to $(j, i)$) reverses order across a product: $(AB)^\top = B^\top A^\top$, the transpose of $A$ times $B$ is $B$ transpose times $A$ transpose. Reason: entry $(i, j)$ of the left side is row $j$ of $A$ dotted with column $i$ of $B$, and that is row $i$ of $B^\top$ dotted with column $j$ of $A^\top$. A dot product is itself a tiny matrix product: treat a vector as an $n \times 1$ column, so its transpose is a $1 \times n$ row, and $\mathbf{x}\cdot\mathbf{y} = \mathbf{x}^\top\mathbf{y}$, a $1 \times n$ times an $n \times 1$.

Cost grows fast. Two $4096 \times 4096$ matrices need $4096^3 \approx 6.87 \times 10^{10}$ multiply-adds, about $1.37 \times 10^{11}$ floating-point operations if you count the multiply and the add separately. This is why GPUs (graphics processing units, chips with thousands of arithmetic units working in parallel) are built around fast matrix multiplication and why ML performance discussions count FLOPs.

> **warn:** `A * B` in NumPy and PyTorch is the **element-wise** (Hadamard, after the mathematician Jacques Hadamard) product, which multiplies entries in matching positions, not matrix multiplication. Matrix multiplication is `A @ B` (or `np.matmul`). With two same-shape square matrices both run without error and give different answers, so this bug is silent.

> **key:** $(m \times n)(n \times p) = (m \times p)$. Each entry is a row-column dot product, the product means apply the right matrix first, and order matters.

**Quiz:** Q is $8 \times 64$ and K is $8 \times 64$. Which expression is a valid matrix product, and what is its shape?
A. Q @ K, shape 8 x 64
B. Q.T @ K.T, shape 64 x 64
C. Q @ K.T, shape 64 x 64
D. Q @ K.T, shape 8 x 8

*Answer:* D. Q @ K.T, shape 8 x 8. Inner sizes must match. $Q$ is $8\times64$ and $K^\top$ is $64\times8$, so $QK^\top$ is $8\times8$. $Q$ @ $K$ fails ($64 \ne 8$). $Q^\top K^\top$ would be $(64\times8)(64\times8)$, which also fails. This exact product returns in the last lesson, as attention scores.

**Quiz:** You need $ABx$ where $A$ and $B$ are $1000 \times 1000$ and $x$ is a vector. Which order of evaluation is cheaper?
A. (AB)x, because multiplying matrices first is faster
B. A(Bx), because two matrix-vector products cost about 2 million multiply-adds versus about 1 billion for AB
C. They cost the same because multiplication is associative
D. Neither; you must invert A first

*Answer:* B. A(Bx), because two matrix-vector products cost about 2 million multiply-adds versus about 1 billion for AB. Associativity guarantees the same answer, not the same cost. $AB$ alone is $1000^3 = 10^9$ multiply-adds. $B\mathbf{x}$ then $A(B\mathbf{x})$ is $2 \times 1000^2 = 2\times10^6$.

## Lesson 5: Span, independence and rank: what a matrix can reach

The column view says $A\mathbf{x}$ is a weighted sum of the columns of $A$. Turn that around and ask which outputs a matrix can produce at all. Tiny example: with $A = \begin{bmatrix}2&1\\1&3\end{bmatrix}$, can some input land on $[5, 0]$? Yes: $\mathbf{x} = [3, -1]$ gives $3[2,1] - 1[1,3] = [5, 0]$. With $B = \begin{bmatrix}1&2\\2&4\end{bmatrix}$ no input does, and this lesson explains why.

A **linear combination** of some vectors multiplies each by a number and adds the results, which is exactly what $A\mathbf{x}$ does with the columns. The **span** of a set of vectors is everything reachable this way, the set of all their linear combinations. So the outputs of $A\mathbf{x}$ are the span of the columns of $A$, called its **column space** (or range), and $A\mathbf{x} = \mathbf{b}$ has a solution exactly when $\mathbf{b}$ lies in it. $A$'s columns $[2,1]$ and $[1,3]$ do not lie on one line, and together they reach the whole plane.

Now look at $B$. Its second column $[2,4]$ is 2 times its first column $[1,2]$, so $B\mathbf{x} = x_1[1,2] + x_2[2,4] = (x_1 + 2x_2)[1,2]$. Every output is a multiple of $[1,2]$: $B$ squashes the whole plane onto one line through the origin, and the second column adds nothing to the span. Vectors like these are **linearly dependent**: one of them is a linear combination of the others. A set is **linearly independent** when none of them is, so each vector adds a new direction.

**Animation: Five inputs sent through A and through B**
1. Five inputs, written as pairs. The first two are the basis vectors e1 and e2.
2. Under A, e1 and e2 land on its columns [2, 1] and [1, 3], and the outputs point in many directions, including [5, 0]. A's outputs fill the plane.
3. Under B every output is a multiple of [1, 2]: [1, 2], [2, 4] and [3, 6]. The whole plane collapses onto one line.
4. Worse, [1, 0] and [3, -1] both land on [1, 2], and [2, -1] lands on [0, 0]. Different inputs give the same output, so B loses information.

Now the basis claim from the matrix-vector lesson can be made precise. A **basis** of a space is a set of vectors that is linearly independent and whose span is the whole space. Then every vector is a combination of them in exactly one way: if two different combinations gave the same vector, subtracting them would give a combination equal to zero, and one vector could be written in terms of the others. $\mathbf{e}_1, \mathbf{e}_2$ are a basis of the plane, and so are $A$'s columns.

The **rank** of a matrix is the dimension of its column space: how many independent directions its outputs can take, which equals the largest number of linearly independent columns. $A$ has rank 2; $B$ has rank 1, because its outputs fill only a line. Shape caps rank. A $3 \times 2$ matrix takes 2 numbers in, so its outputs are combinations of only 2 columns: at most a plane inside $\mathbb{R}^3$, and most targets in $\mathbb{R}^3$ are out of reach. In general an $m \times n$ matrix has rank at most the smaller of $m$ and $n$.

What does $B$ destroy? The inputs it sends to zero form its **null space**. Column by column, $B[2,-1] = 2[1,2] - 1[2,4] = [0,0]$, and every multiple of $[2,-1]$ also goes to zero. Adding a null-space vector to an input leaves the output unchanged: $[1,0] + [2,-1] = [3,-1]$, and both give $[1,2]$. So from $B\mathbf{x}$ alone you cannot tell which input you started with. A matrix keeps all information exactly when its null space holds only the zero vector, because a nonzero $\mathbf{x}$ with $B\mathbf{x} = \mathbf{0}$ is a combination of the columns that cancels, which is another way of saying the columns are dependent.

**Predict:** A $4 \times 4$ weight matrix has columns $\mathbf{c}_1, \ldots, \mathbf{c}_4$ with $\mathbf{c}_4 = \mathbf{c}_1 + \mathbf{c}_2$. What is its rank at most? Name one nonzero input it sends to zero.

*Answer:* **Rank at most 3**: $\mathbf{c}_4$ adds no direction that $\mathbf{c}_1$ and $\mathbf{c}_2$ do not already give. The input $[1, 1, 0, -1]$ gives $\mathbf{c}_1 + \mathbf{c}_2 - \mathbf{c}_4 = \mathbf{0}$, and so does every multiple of it. The layer therefore cannot tell $\mathbf{x}$ apart from $\mathbf{x} + t[1,1,0,-1]$ for any number $t$.

Rank is also a way to save parameters. Multiply a $d \times r$ matrix by an $r \times d$ matrix and the product is $d \times d$, but every output is the first matrix times an $r$-component vector, so it lies in the span of just $r$ columns: rank at most $r$. Storing the two factors costs $2dr$ numbers instead of $d^2$. **LoRA** (low-rank adaptation, Hu et al., 2021) fine-tunes large models this way: it freezes the pretrained weight $W_0$ and trains only an update $\Delta W = BA$, with $B$ of shape $d \times r$, $A$ of shape $r \times k$ and $r$ much smaller than $d$ and $k$ (the paper's letters, not this lesson's $A$ and $B$). For $d = k = 4096$ and $r = 8$ that is 65,536 trainable numbers instead of 16,777,216, 256 times fewer.

```
import numpy as np
A = np.array([[2., 1.], [1., 3.]])
B = np.array([[1., 2.], [2., 4.]])       # column 2 = 2 x column 1
print(np.linalg.matrix_rank(A), np.linalg.matrix_rank(B))
print(B @ [1, 0], B @ [3, -1], B @ [2, -1])  # two inputs, one output

d, r = 4096, 8                           # LoRA-style update: (d x r) @ (r x d)
rng = np.random.default_rng(0)
dW = rng.normal(size=(d, r)) @ rng.normal(size=(r, d))
print(dW.shape, np.linalg.matrix_rank(dW))
print(d * d, 2 * d * r)                  # numbers stored: full vs factored
# output:
# 2 1
# [1. 2.] [1. 2.] [0. 0.]
# (4096, 4096) 8
# 16777216 65536
```
*matrix_rank counts independent directions. A product of 4096 x 8 and 8 x 4096 random factors is a 4096 x 4096 matrix of rank 8.*

> **warn:** Rank counts independent directions, not nonzero entries. $B$ has no zeros at all and rank 1, while the identity matrix is mostly zeros and has full rank. In floating point a matrix can also be *nearly* dependent, so `numpy.linalg.matrix_rank` counts singular values (from the SVD lesson) above a small tolerance.

> **key:** The outputs of $A\mathbf{x}$ are the span of $A$'s columns. Columns that are combinations of others add nothing; the rank counts the independent directions that remain. Rank below the number of columns means a nonzero null space: different inputs collide and information is lost.

**Quiz:** Three vectors in $\mathbb{R}^2$: $[1,0]$, $[0,1]$ and $[1,1]$. Which statement is right?
A. They are linearly independent, because no two of them are parallel
B. Their span is 3-dimensional, one dimension per vector
C. They are linearly dependent, and their span is the whole plane
D. They are dependent, so their span is only a line

*Answer:* C. They are linearly dependent, and their span is the whole plane. $[1,1] = [1,0] + [0,1]$, so the set is dependent, but the first two already reach every point of the plane. No two being parallel is not enough for independence. The plane has dimension 2, so no set of 3 vectors in it can be independent, and no span inside it can be 3-dimensional.

**Quiz:** A layer has a $1024 \times 1024$ weight. You train only a low-rank update $\Delta W = BA$ with $B$ of shape $1024 \times 4$ and $A$ of shape $4 \times 1024$. How many trainable numbers, and what is the rank of $\Delta W$ at most?
A. 8,192 numbers, rank at most 4
B. 1,048,576 numbers, rank at most 4
C. 8,192 numbers, rank at most 1024
D. 4,096 numbers, rank at most 8

*Answer:* A. 8,192 numbers, rank at most 4. $B$ has $1024 \times 4$ and $A$ has $4 \times 1024$ entries: 8,192 in total. $\Delta W$ is $1024 \times 1024$, but every output passes through only 4 numbers ($A\mathbf{x}$), so its rank is at most 4. 1,048,576 is the full matrix you avoided training.

## Lesson 6: Determinant and inverse: undoing a map and solving Ax = b

The matrix-vector lesson computed $A\mathbf{x} = [4, 7]$ for $A = \begin{bmatrix}2&1\\1&3\end{bmatrix}$ and $\mathbf{x} = [1, 2]$. The everyday problem runs the other way: you know the output $\mathbf{b} = [4, 7]$ and want the input. That is solving the **linear system** $A\mathbf{x} = \mathbf{b}$, here the two equations $2x_1 + x_2 = 4$ and $x_1 + 3x_2 = 7$. The last lesson showed how this fails: a matrix that squashes the plane onto a line cannot reach most outputs, and reaches the rest from many inputs. This lesson measures squashing with one number and builds the map that undoes $A$.

The **identity matrix** $I$ is the map that does nothing: 1s on the main diagonal (top left to bottom right) and 0s everywhere else, so $I\mathbf{x} = \mathbf{x}$ for every $\mathbf{x}$. Its columns are $\mathbf{e}_1$ and $\mathbf{e}_2$: the axes stay where they are.

Now watch areas. The unit square, with corners $(0,0)$, $(1,0)$, $(0,1)$ and $(1,1)$, has area 1. $A$ sends its sides $\mathbf{e}_1$ and $\mathbf{e}_2$ to the columns $[2,1]$ and $[1,3]$, so the square becomes the parallelogram with those two sides. Because $A$ is linear, every little square of the grid changes the same way, so all areas are multiplied by one common factor. That factor, with a sign attached, is the **determinant** $\det A$.

$$
\det\begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc, \qquad \det\begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix} = 2\cdot 3 - 1\cdot 1 = 5
$$
*Where it comes from (positive entries): the parallelogram with sides [a, c] and [b, d] sits in an (a + b) by (c + d) box. Removing two triangles of area ac/2, two of area bd/2 and two rectangles of area bc leaves ad - bc. For A: 12 - 2 - 3 - 2 = 5.*

**Animation: Where four matrices send the corners of the unit square**
1. The unit square, area 1. Each corner will be multiplied by a matrix; the images of (1, 0) and (0, 1) are the matrix's columns.
2. A = [[2, 1], [1, 3]] moves the corners to (2, 1), (1, 3) and (3, 4): a parallelogram of area 5, so det A = 5.
3. B = [[1, 2], [2, 4]] sends every corner onto the line through [1, 2]. The square is flattened to zero area: det B = 1 x 4 - 2 x 2 = 0, matching its rank of 1.
4. The swap [[0, 1], [1, 0]] exchanges the axes. Area is kept but the square is turned over like a page: det = 0 x 0 - 1 x 1 = -1. A negative determinant means orientation is reversed.
5. Rotation by 90 degrees, [[0, -1], [1, 0]], turns the square without stretching or flipping it: det = 0 x 0 - (-1) x 1 = 1.

**Animation: Area factor of [[2, 1], [1, c]] as c changes**
1. At c = 3 the matrix is A and areas grow 5 times.
2. At c = 1 the determinant is 2 - 1 = 1: shapes are skewed but areas are kept.
3. At c = 0.5 the columns [2, 1] and [1, 0.5] are parallel. The plane collapses onto a line and the determinant is 0.
4. At c = 0 the determinant is -1: the columns have passed through each other, so the map now flips orientation.

Two facts follow from the picture. A determinant of 0 means some direction is squashed flat, which is the same as rank below $n$ and a nonzero null space. And determinants multiply under composition, $\det(AB) = \det A \cdot \det B$: applying $B$ scales areas by $\det B$, then $A$ scales them by $\det A$. In 3 dimensions the determinant scales volumes, and in $n$ dimensions $n$-dimensional volume.

The **inverse** $A^{-1}$ is the matrix that undoes $A$: $A^{-1}A = I$. Then $A\mathbf{x} = \mathbf{b}$ gives $\mathbf{x} = A^{-1}\mathbf{b}$. For a $2 \times 2$ matrix there is a closed form: swap the two diagonal entries, negate the other two, and divide by the determinant. For our $A$, $A^{-1} = \frac{1}{5}\begin{bmatrix}3&-1\\-1&2\end{bmatrix}$, and $A^{-1}[4,7] = \frac{1}{5}[12 - 7, -4 + 14] = [1, 2]$: the input is recovered.

$$
A^{-1} = \frac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}, \qquad \frac{1}{5}\begin{bmatrix} 3 & -1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix} = \frac{1}{5}\begin{bmatrix} 5 & 0 \\ 0 & 5 \end{bmatrix} = I
$$
*The formula divides by the determinant, so it breaks exactly when det A = 0.*

So an inverse exists exactly when $\det A \ne 0$, which is the same as $A$ being square with independent columns (full rank). A square matrix with dependent columns, and so no inverse, is called **singular**. The picture explains why: once $B$ has flattened the plane, each output comes from many inputs, and no map can know which one to return. One more rule, by the same socks-and-shoes logic as the transpose: $(AB)^{-1} = B^{-1}A^{-1}$. To undo apply $B$, then $A$, you first undo $A$, then $B$.

**Predict:** $R$ rotates the plane 90 degrees counterclockwise. Without using the formula, what is $R^{-1}$, and what is $\det R$?

*Answer:* $R^{-1}$ rotates 90 degrees **clockwise**: $\begin{bmatrix}0&1\\-1&0\end{bmatrix}$, which happens to be $R^\top$. And $\det R = 1$, because a rotation keeps every area and does not flip anything. The next lesson shows why the inverse of every rotation is its transpose.

In code, do not compute $A^{-1}$ to solve a system. Goodfellow et al. call the inverse mainly a theoretical tool: it is stored with limited precision, and algorithms that work with $\mathbf{b}$ directly usually get more accurate answers. `numpy.linalg.solve(A, b)` calls the routine `gesv` (general solve) from LAPACK (Linear Algebra PACKage, the standard library of dense linear algebra routines), which factors $A$ into triangular pieces (an LU factorization with partial pivoting), solves with those, and raises `LinAlgError` if $A$ is singular.

Nearly singular is the practical danger. $M = \begin{bmatrix}1&1\\1&1.0001\end{bmatrix}$ has almost parallel columns. Solving $M\mathbf{x} = [2, 2.0001]$ gives $[1, 1]$, but moving the second entry of $\mathbf{b}$ by 0.0001, to 2.0002, gives $[0, 2]$. The **condition number** measures this sensitivity: NumPy defines it as the norm of $M$ times the norm of $M^{-1}$, and it is about 40,002 here, versus 2.6 for $A$. Goodfellow et al. put it this way: when the condition number is large, matrix inversion is particularly sensitive to error in the input, so rounding errors in $\mathbf{b}$ become large errors in $\mathbf{x}$.

```
import numpy as np
A = np.array([[2., 1.], [1., 3.]])
b = np.array([4., 7.])
print(np.linalg.det(A))           # area factor
print(np.linalg.solve(A, b))      # x with A x = b, no inverse formed
print(np.linalg.inv(A) * 5)       # 5 A^-1 = [[3,-1],[-1,2]]

M = np.array([[1., 1.], [1., 1.0001]])   # nearly parallel columns
print(np.linalg.cond(M))
print(np.linalg.solve(M, [2., 2.0001]))
print(np.linalg.solve(M, [2., 2.0002]))  # b moved by 0.0001
# output:
# 5.000000000000001
# [1. 2.]
# [[ 3. -1.]
#  [-1.  2.]]
# 40002.00007491523
# [1. 1.]
# [0. 2.]
```
*solve finds x without forming the inverse; the last two lines show an ill-conditioned system amplifying a tiny change in b.*

> **warn:** A tiny determinant does not by itself mean trouble. $0.1I$ in 10 dimensions has determinant $10^{-10}$ yet condition number 1: it shrinks every direction equally and is trivial to undo. Ill-conditioning is about *unequal* stretching, which the condition number (and the SVD lesson) measures.

> **key:** $\det A$ is the factor by which $A$ scales areas (negative if it flips orientation). $\det A = 0$ means a direction is squashed flat: no inverse. Otherwise $A^{-1}A = I$ and $\mathbf{x} = A^{-1}\mathbf{b}$, but in code you call `solve`, and you watch the condition number, not the determinant.

**Quiz:** For which matrix does $A\mathbf{x} = \mathbf{b}$ have exactly one solution for every $\mathbf{b}$?
A. [[1, 2], [2, 4]]
B. [[2, 3], [4, 5]]
C. [[3, 6], [1, 2]]
D. [[0, 0], [1, 1]]

*Answer:* B. [[2, 3], [4, 5]]. The determinants are $4 - 4 = 0$, $10 - 12 = -2$, $6 - 6 = 0$ and $0 - 0 = 0$. Only the second is nonzero, so only it is invertible. A negative determinant is fine: it means the map flips orientation, not that it loses information.

**Quiz:** $\det A = 3$ and $\det B = -2$ for two $2 \times 2$ matrices. What is $\det(AB)$, and is $AB$ invertible?
A. -6, and AB is invertible
B. 1, and AB is invertible
C. -6, and AB is not invertible because its determinant is negative
D. 6, and AB is invertible

*Answer:* A. -6, and AB is invertible. Determinants multiply under composition: $3 \times (-2) = -6$. Any nonzero determinant means no direction is squashed flat, so $AB$ has an inverse, $B^{-1}A^{-1}$. The sign only records the orientation flip that $B$ introduces.

## Lesson 7: Orthogonality, projections and least squares

Four measurements: at $x = 1, 2, 3, 4$ you observe $y = 2.1, 3.9, 6.2, 7.8$, and you want the slope $w$ in $y \approx wx$. That is four equations in one unknown ($1w = 2.1$, $2w = 3.9$, and so on), and no single $w$ satisfies all four. A tall system like this almost never has an exact solution, so the question becomes which $w$ comes closest. The answer is a projection, and projections are built from perpendicular vectors.

Two vectors are **orthogonal** when their dot product is 0, which the dot product lesson showed means perpendicular. A set of vectors is **orthonormal** when every pair is orthogonal and each has length 1. A square matrix whose columns are orthonormal is called an **orthogonal matrix** $Q$. Entry $(i, j)$ of $Q^\top Q$ is column $i$ dotted with column $j$: 1 on the diagonal and 0 elsewhere. So $Q^\top Q = I$, and the inverse is simply the transpose, $Q^{-1} = Q^\top$.

Example: $Q = \begin{bmatrix}0.6&-0.8\\0.8&0.6\end{bmatrix}$. Its columns have length $\sqrt{0.36+0.64} = 1$ and dot product $-0.48 + 0.48 = 0$. It rotates $[3,4]$ to $[-1.4, 4.8]$, still of length 5. That holds in general: $\|Q\mathbf{x}\|^2 = (Q\mathbf{x})^\top Q\mathbf{x} = \mathbf{x}^\top Q^\top Q\mathbf{x} = \mathbf{x}^\top\mathbf{x}$, so an orthogonal matrix keeps every length, and by the same algebra every dot product and angle. Rotations are the familiar example, which is why the rotation $R$ in the last lesson had $R^{-1} = R^\top$.

The dot product lesson found how far $\mathbf{b}$ reaches along $\mathbf{a}$: the projection length $\mathbf{a}\cdot\mathbf{b}/\|\mathbf{a}\|$. To get the projection as a vector, walk that length along the unit vector $\mathbf{a}/\|\mathbf{a}\|$. With $\mathbf{a} = [3,4]$ and $\mathbf{b} = [1,2]$: $\mathbf{p} = \frac{11}{25}[3,4] = [1.32, 1.76]$, of length 2.2 as before. The leftover $\mathbf{e} = \mathbf{b} - \mathbf{p} = [-0.32, 0.24]$ is the **residual**, and $\mathbf{e}\cdot\mathbf{a} = -0.96 + 0.96 = 0$: it is perpendicular to $\mathbf{a}$. That is what makes $\mathbf{p}$ the closest point on the line: any other point adds a step along $\mathbf{a}$ to that perpendicular error, and by Pythagoras the distance only grows.

$$
\mathbf{p} = \frac{\mathbf{a}\cdot\mathbf{b}}{\mathbf{a}\cdot\mathbf{a}}\,\mathbf{a}, \qquad (\mathbf{b} - \mathbf{p})\cdot\mathbf{a} = 0
$$
*Projection of b onto the line through a. The residual b - p is orthogonal to a.*

**Animation: Squared distance from b = [1, 2] to the point t a on the line**
1. At t = 0 the candidate is the origin, at squared distance 1 + 4 = 5 from b.
2. At t = 0.2 the candidate [0.6, 0.8] is at squared distance 1.6. Moving along a helps.
3. At t = 0.44 = a.b / a.a the squared distance bottoms out at 0.16, the squared length of the residual [-0.32, 0.24]. This is the projection.
4. At t = 0.8 the candidate overshoots: squared distance 3.4. Only the projection makes the error perpendicular to a.

Least squares is the same idea with a column space in place of a line. Put the inputs as the columns of a tall matrix $X$, one row per measurement. Every weight vector $\mathbf{w}$ gives predictions $X\mathbf{w}$, a point in the column space of $X$. Closest means the smallest $\|\mathbf{y} - X\mathbf{w}\|^2$, the sum of squared errors, hence the name **least squares**. The best $X\mathbf{w}$ is the projection of $\mathbf{y}$ onto the column space, so the residual $\mathbf{y} - X\mathbf{w}$ must be orthogonal to every column. Writing all those dot products at once gives $X^\top(\mathbf{y} - X\mathbf{w}) = \mathbf{0}$, the **normal equations**.

$$
X^\top X\,\mathbf{w} = X^\top \mathbf{y}
$$
*The normal equations. When the columns of X are independent, X^T X is invertible and there is exactly one best w.*

With one column $X = [1,2,3,4]$: $X^\top X = 1 + 4 + 9 + 16 = 30$ and $X^\top\mathbf{y} = 2.1 + 7.8 + 18.6 + 31.2 = 59.7$, so $w = 59.7/30 = 1.99$. The residuals are $[0.11, -0.08, 0.23, -0.16]$, and their dot product with $[1,2,3,4]$ is $0.11 - 0.16 + 0.69 - 0.64 = 0$, as promised. Add a column of ones for an intercept $c$ in $y \approx wx + c$ and the normal equations become $2 \times 2$, with $X^\top X = \begin{bmatrix}30&10\\10&4\end{bmatrix}$, $X^\top\mathbf{y} = [59.7, 20]$ and solution $w = 1.94$, $c = 0.15$. The sum of squared errors drops from 0.097 to 0.082: an extra column can only enlarge the column space, so the projection gets closer or stays where it was.

**Animation: Least-squares lines through four points**
1. One column: the best line through the origin has slope 1.99. Squared errors sum to 0.097.
2. Adding the intercept column lets the line shift up by 0.15 and tilt to 1.94; the squared errors fall to 0.082. Both residual vectors are orthogonal to their columns.

```
import numpy as np
x = np.array([1., 2., 3., 4.])
y = np.array([2.1, 3.9, 6.2, 7.8])
X = np.column_stack([x, np.ones(4)])      # columns: x and an intercept of ones
w = np.linalg.solve(X.T @ X, X.T @ y)     # normal equations
print(w)
r = y - X @ w                             # residual
print(np.round(r, 2), np.allclose(X.T @ r, 0))  # orthogonal to both columns
print(np.linalg.lstsq(X, y, rcond=None)[0])   # library route, same answer
# output:
# [1.94 0.15]
# [ 0.01 -0.13  0.23 -0.11] True
# [1.94 0.15]
```
*The normal equations and numpy.linalg.lstsq agree. The residual is orthogonal to both columns.*

Orthonormal bases are so convenient that there is a standard recipe for building one, **Gram-Schmidt** orthogonalization (after the mathematicians Jorgen Pedersen Gram and Erhard Schmidt): keep the first vector, scaled to length 1; from each next vector subtract its projections onto the ones already kept, then scale what is left to length 1. From $[3,4]$ and $[1,2]$: $\mathbf{q}_1 = [0.6, 0.8]$; $[1,2]$ minus its projection $2.2\,\mathbf{q}_1 = [1.32, 1.76]$ leaves $[-0.32, 0.24]$, of length 0.4, so $\mathbf{q}_2 = [-0.8, 0.6]$. These are exactly the columns of the rotation $Q$ above.

> **warn:** The normal equations are the clearest derivation but not the best code. The condition number of $X^\top X$ is the square of that of $X$ (the SVD lesson shows why), so a mildly ill-conditioned $X$ becomes a badly conditioned system. Call `numpy.linalg.lstsq(X, y)`, which takes $X$ itself. Its answer equals $X^+\mathbf{y}$, where $X^+$ is the **Moore-Penrose pseudoinverse**, the stand-in for an inverse when $X$ is not square.

> **key:** Orthogonal matrices keep lengths and angles, and $Q^{-1} = Q^\top$. Projecting $\mathbf{b}$ onto a line or a column space leaves a residual orthogonal to it, and that orthogonality condition, $X^\top(\mathbf{y} - X\mathbf{w}) = \mathbf{0}$, is least squares.

**Quiz:** After a least-squares fit, the residual is $\mathbf{r} = \mathbf{y} - X\mathbf{w}$. Which statement must hold?
A. r is the zero vector
B. r points in the same direction as y
C. r is orthogonal to every column of X
D. r has the same length as y

*Answer:* C. r is orthogonal to every column of X. The best fit is the projection of $\mathbf{y}$ onto the column space, so the leftover is perpendicular to that space: $X^\top\mathbf{r} = \mathbf{0}$. It is zero only if $\mathbf{y}$ was already reachable, which a tall noisy system almost never is.

**Quiz:** Project $\mathbf{b} = [2, 1]$ onto the line through $\mathbf{a} = [1, 1]$. What is $\mathbf{p}$?
A. [3, 3]
B. [1, 1]
C. [2, 0]
D. [1.5, 1.5]

*Answer:* D. [1.5, 1.5]. $\mathbf{a}\cdot\mathbf{b} = 3$ and $\mathbf{a}\cdot\mathbf{a} = 2$, so $\mathbf{p} = 1.5[1,1]$. Check: $\mathbf{b} - \mathbf{p} = [0.5, -0.5]$, whose dot product with $[1,1]$ is 0. $[3,3]$ forgets to divide by $\mathbf{a}\cdot\mathbf{a}$, which you may skip only when $\mathbf{a}$ has length 1.

## Lesson 8: Eigenvectors and eigenvalues: directions a matrix only stretches

Apply $S = \begin{bmatrix}2&1\\1&2\end{bmatrix}$ to three vectors. $[1,0]$ goes to $[2,1]$: it turns. $[1,1]$ goes to $[3,3]$: same direction, 3 times longer. $[1,-1]$ goes to $[2-1, 1-2] = [1,-1]$: unchanged. Most vectors are knocked off their line, but a few special directions are only stretched. Those directions explain what happens when a matrix is applied again and again, which networks and training algorithms do all the time.

An **eigenvector** of a square matrix $A$ is a nonzero vector $\mathbf{v}$ that $A$ only scales: $A\mathbf{v} = \lambda\mathbf{v}$. The scale factor $\lambda$ (the Greek letter lambda) is its **eigenvalue**. Eigen is a German word meaning characteristic, self or own: these are the matrix's own directions. Any nonzero multiple of an eigenvector is also one, with the same eigenvalue, so what matters is the line. For $S$, $[1,1]$ has eigenvalue 3 and $[1,-1]$ has eigenvalue 1. A negative eigenvalue flips vectors along their line; an eigenvalue of 0 means the direction is squashed to zero, so it lies in the null space.

$$
S\begin{bmatrix}1\\1\end{bmatrix} = 3\begin{bmatrix}1\\1\end{bmatrix}, \qquad S\begin{bmatrix}1\\-1\end{bmatrix} = 1\begin{bmatrix}1\\-1\end{bmatrix}
$$

How do you find them? $A\mathbf{v} = \lambda\mathbf{v}$ is the same as $(A - \lambda I)\mathbf{v} = \mathbf{0}$ with $\mathbf{v}$ nonzero, so $A - \lambda I$ must squash a direction to zero: by the determinant lesson, $\det(A - \lambda I) = 0$. For $S$ that is $(2-\lambda)^2 - 1 = 0$, so $\lambda = 3$ or $\lambda = 1$. For the 90 degree rotation it is $\lambda^2 + 1 = 0$, which has no real solution: a rotation turns every vector off its own line, so it has no real eigenvectors. A shear $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ has just one eigenvector line, the first axis.

Eigenvectors turn repeated multiplication into simple powers. Write $[1,0]$ in eigenvector pieces, $[1,0] = 0.5[1,1] + 0.5[1,-1]$. Each application of $S$ multiplies each piece by its own eigenvalue, so after $k$ steps $S^k[1,0] = 0.5 \cdot 3^k[1,1] + 0.5[1,-1]$. The first piece grows like $3^k$ while the second stays put, so the direction swings toward $[1,1]$, which points at 45 degrees.

**Animation: Applying S = [[2, 1], [1, 2]] to [1, 0] again and again**
1. k = 0: the start [1, 0], at 0 degrees.
2. k = 1: [2, 1] = 1.5[1, 1] + 0.5[1, -1]. Already 26.6 degrees.
3. k = 2: [5, 4] = 4.5[1, 1] + 0.5[1, -1]. The [1, 1] piece grew 3 times, the other did not.
4. k = 3: [14, 13], 42.9 degrees.
5. k = 5: [122, 121] = 121.5[1, 1] + 0.5[1, -1], 44.8 degrees. The direction has locked onto the top eigenvector while the length explodes like 3^k.

This is **power iteration**: multiply by the matrix, rescale to length 1, repeat. It converges to the eigenvector whose eigenvalue is largest in absolute value, provided that eigenvalue is strictly the largest and the start has some component along it; the MML book recommends it when only the top eigenvector is needed. The unwanted piece shrinks relative to the wanted one by the ratio of the eigenvalues, here 1/3 per step. The same arithmetic explains exploding and vanishing values in recurrent networks (networks that apply the same weight matrix at every step of a sequence) (Goodfellow et al., section 10.7): repeated multiplication by one matrix grows along eigenvalues above 1 in absolute value and decays along those below 1.

```
import numpy as np
S = np.array([[2., 1.], [1., 2.]])
x = np.array([1., 0.])
for k in range(6):
    x = S @ x
    x = x / np.linalg.norm(x)            # keep only the direction
print(np.round(x, 4))                    # close to [1, 1]/sqrt(2)
print(np.round(x @ S @ x, 4))            # stretch along x: close to 3
vals, vecs = np.linalg.eigh(S)           # for symmetric matrices
print(vals)
print(np.round(vecs, 4))
# output:
# [0.7081 0.7061]
# 3.0
# [1. 3.]
# [[-0.7071  0.7071]
#  [ 0.7071  0.7071]]
```
*Six steps of power iteration on S, then numpy.linalg.eigh, which returns eigenvalues in ascending order and unit eigenvectors as columns (their signs are arbitrary).*

**Predict:** Start power iteration on $S$ from $[1,-1]$ instead of $[1,0]$. Where does it end up?

*Answer:* **It never moves.** $[1,-1]$ is itself an eigenvector, with eigenvalue 1, and it has no component along $[1,1]$ for the factor 3 to amplify, so every step returns $[1,-1]$ exactly. This is why power iteration starts from a random vector: a random start has some component along the top eigenvector.

Symmetric matrices, equal to their own transpose like $S$, are the well-behaved case and the one ML meets most: Hessians (matrices of curvatures, used below), covariance matrices (which record how pairs of features vary together) and $X^\top X$ are all symmetric. The **spectral theorem** (spectrum is the name for a matrix's set of eigenvalues, hence also spectral norm later) says a real symmetric matrix has real eigenvalues and an orthonormal basis of eigenvectors. Put those eigenvectors as the columns of an orthogonal $Q$ and the eigenvalues on the diagonal of $\Lambda$ (capital lambda), and $S = Q\Lambda Q^\top$: rotate into the eigenvector axes, stretch each axis by its eigenvalue, rotate back.

$$
S = Q\Lambda Q^\top = \tfrac{1}{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}\begin{bmatrix}3&0\\0&1\end{bmatrix}\tfrac{1}{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}
$$
*Q holds the unit eigenvectors [1, 1]/sqrt(2) and [1, -1]/sqrt(2). Also det S = 3 x 1 = 3 and the trace (sum of the diagonal) 2 + 2 = 3 + 1: for any square matrix the determinant is the product of the eigenvalues and the trace their sum, counting complex eigenvalues and repeats.*

A preview of where this returns in training. **Gradient descent** fits a model by repeatedly nudging its numbers downhill on the loss (the number that scores how wrong the model is), with step size set by the **learning rate** $\eta$. Near a minimum the loss is shaped like a bowl, and the **Hessian** $H$, a symmetric matrix of curvatures saying how sharply the bowl bends in each direction, describes it. On such a quadratic bowl one step multiplies the error vector by $I - \eta H$. If $H\mathbf{v} = \lambda\mathbf{v}$, then $(I - \eta H)\mathbf{v} = (1 - \eta\lambda)\mathbf{v}$: same eigenvectors, eigenvalues $1 - \eta\lambda$. With $H = S$ and $\eta = 0.6$ the factors are $1 - 1.8 = -0.8$ and $0.4$, so both directions shrink. At $\eta = 0.7$ the factor along $[1,1]$ is $-1.1$: the error flips sign and grows every step. Stability needs $\eta < 2/\lambda_{\max}$, here $2/3$. A symmetric matrix whose eigenvalues are all positive is called **positive definite**: for a Hessian that means a true bowl, curving up in every direction.

**Animation: Per-step error factor 1 - eta lambda along each eigenvector**
1. H = S has eigenvalues 3 and 1. The sharp direction's factor crosses -1 at eta = 2/3; beyond that its error grows.
2. Make the sharp curvature 4 and the limit drops to 0.5, while the flat direction (eigenvalue 1) still shrinks by only 1 - eta per step. The largest eigenvalue sets the step size for every direction.

> **key:** $A\mathbf{v} = \lambda\mathbf{v}$: eigenvectors are the directions $A$ only stretches, eigenvalues the stretch factors, found from $\det(A - \lambda I) = 0$. Repeated multiplication is dominated by the largest $|\lambda|$. Symmetric matrices have real eigenvalues and perpendicular eigenvectors: $S = Q\Lambda Q^\top$.

**Quiz:** A $2 \times 2$ matrix has eigenvalues 0.5 and 1.2 with independent eigenvectors. You apply it 50 times to a random vector. What happens?
A. The vector shrinks toward 0 because one eigenvalue is below 1
B. The vector stays about the same length, because 0.5 x 1.2 is close to 1
C. The vector grows and turns toward the eigenvector with eigenvalue 1.2
D. The vector turns toward the eigenvector with eigenvalue 0.5

*Answer:* C. The vector grows and turns toward the eigenvector with eigenvalue 1.2. The two components are scaled by $1.2^{50} \approx 9100$ and $0.5^{50} \approx 9 \times 10^{-16}$. The first dominates, so the vector grows and aligns with that eigenvector. The product of the eigenvalues (the determinant) tracks areas, not the length of one vector.

**Quiz:** A quadratic loss has a Hessian with eigenvalues 8 and 0.5. Which of these learning rates is the largest that still converges along every direction?
A. 4
B. 0.24
C. 1
D. 0.125

*Answer:* B. 0.24. Stability needs $\eta < 2/\lambda_{\max} = 2/8 = 0.25$, so 0.24 works (factor $1 - 8 \times 0.24 = -0.92$). 4 is $2/0.5$, the limit for the flat direction only, and 1 also diverges along the sharp one. 0.125 converges but is not the largest.

## Lesson 9: The SVD: rotate, stretch, rotate, then keep what matters

Eigenvectors need a square matrix and are only guaranteed perpendicular when it is symmetric. Take the non-symmetric $A = \begin{bmatrix}3&0\\4&5\end{bmatrix}$. Its eigenvalues are 3 and 5 (from $\det(A - \lambda I) = (3-\lambda)(5-\lambda)$), yet it stretches some vectors by more than 5: the unit vector $[1,1]/\sqrt2$ goes to $[3,9]/\sqrt2$, of length 6.708. The **singular value decomposition** (SVD) describes the stretching correctly, and Goodfellow et al. note that every real matrix has one, square or not.

$$
A = U\Sigma V^\top = \sum_i \sigma_i\,\mathbf{u}_i\mathbf{v}_i^\top
$$
*U and V are orthogonal; Sigma (capital sigma) is diagonal, holding the singular values sigma_1 >= sigma_2 >= ... >= 0. Read right to left: rotate (V^T), stretch each axis (Sigma), rotate (U).*

Read the factors right to left, as with any product. $V^\top$ is orthogonal, so it only rotates (or reflects) the input, lining up special input directions $\mathbf{v}_i$, the **right singular vectors**, with the axes. $\Sigma$ stretches axis $i$ by the **singular value** $\sigma_i$. $U$ rotates the result onto output directions $\mathbf{u}_i$, the **left singular vectors**. So $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$: perpendicular input directions go to perpendicular output directions, stretched. The circle of unit vectors becomes an ellipse whose semi-axes are $\sigma_1$ and $\sigma_2$ long.

How to find them: $A^\top A = V\Sigma^\top U^\top U\Sigma V^\top = V\Sigma^2V^\top$ is symmetric, so the $\mathbf{v}_i$ are its eigenvectors and the $\sigma_i$ the square roots of its eigenvalues. Here $A^\top A = \begin{bmatrix}25&20\\20&25\end{bmatrix}$, with eigenvectors $[1,1]$ and $[1,-1]$ and eigenvalues 45 and 5. So $\sigma_1 = \sqrt{45} \approx 6.708$ and $\sigma_2 = \sqrt5 \approx 2.236$, and $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ gives $\mathbf{u}_1 = [1,3]/\sqrt{10}$ and $\mathbf{u}_2 = [3,-1]/\sqrt{10}$. Check: $\sigma_1\sigma_2 = 15 = \det A$.

**Animation: A v1 in three moves: rotate, stretch, rotate**
1. Start with v1 = [1, 1]/sqrt(2), a unit vector.
2. V^T turns v1 onto the first axis: [1, 0]. With v2 = [1, -1]/sqrt(2), V (and U below) is a reflection, the "or reflects" case; like a rotation it keeps the length at 1.
3. Sigma stretches axis 1 by sigma_1 = 6.708 (axis 2 would be stretched by 2.236).
4. U (a reflection here, like V) turns the result onto u1 = [1, 3]/sqrt(10): [2.121, 6.364], exactly A v1 = [3, 9]/sqrt(2).
5. The same three moves send v2 = [1, -1]/sqrt(2) to [2.121, -0.707], of length 2.236 = sigma_2. Its dot product with A v1 is 4.5 - 4.5 = 0: the ellipse's axes are perpendicular.

Singular values are not eigenvalues in general: $A$ has eigenvalues 5 and 3 but singular values 6.708 and 2.236. They agree for symmetric matrices with nonnegative eigenvalues; for $S$ from the last lesson both are 3 and 1. The largest singular value is the most any unit vector can be stretched, the **spectral norm** $\|A\|_2 = \sigma_1$, which bounds how much a layer can amplify its input. The ratio $\sigma_1/\sigma_n$ is the condition number from the determinant lesson: 3 for this $A$. Since $A^\top A = V\Sigma^2V^\top$, its singular values are the $\sigma_i^2$ and its condition number is the square, 9 here: the reason the least-squares lesson warns against forming $X^\top X$. And the rank is the number of nonzero singular values, which is how `matrix_rank` counts it.

The sum form $A = \sum_i \sigma_i\mathbf{u}_i\mathbf{v}_i^\top$ writes any matrix as a stack of rank-1 pieces (each $\mathbf{u}\mathbf{v}^\top$ is a column times a row, so all its columns are multiples of $\mathbf{u}$), ordered from most to least important. Keeping the first $r$ pieces gives a rank-$r$ matrix, and the **Eckart-Young theorem** says no rank-$r$ matrix is closer (the mathematicians Carl Eckart and Gale Young proved it in 1936 for the Frobenius norm; Leon Mirsky extended it to the spectral norm in 1960). In the spectral norm the error is exactly $\sigma_{r+1}$, the first singular value you dropped.

Example: 6 users rate 4 items (made-up data). Users 1 to 3 like items 1 and 2, users 4 and 5 like items 3 and 4, and user 6 rates everything 3. The singular values are 13.32, 8.63, 1.58 and 1.22: two large and two small, because the table is mostly two tastes. Keeping two pieces reproduces every rating within 0.53, the Frobenius error is 12.5 percent of the table's own Frobenius norm, and the spectral error is 1.58, exactly $\sigma_3$. A rank-$r$ approximation of an $m \times n$ matrix stores $r(m+n)$ numbers (fold each $\sigma_i$ into $\mathbf{u}_i$): 20 instead of 24 here, a small saving, but 65,536 instead of 16.8 million for a $4096 \times 4096$ matrix at $r = 8$.

**Animation: A 6 x 4 ratings table and its low-rank approximations**
1. The original ratings. Two blocks of taste plus one user who likes everything equally.
2. Rank 1, sigma_1 u1 v1^T: one average taste. Every user gets roughly the same pattern, scaled. Spectral error 8.63 = sigma_2.
3. Rank 2 (shown rounded): both tastes are back and every entry is within 0.53 of the original. Spectral error 1.58 = sigma_3, the best any rank-2 matrix can do.
4. Back to the original for comparison: what rank 2 dropped is the small noise inside each block.

```
import numpy as np
A = np.array([[3., 0.], [4., 5.]])
U, s, Vt = np.linalg.svd(A)
print(s)                                  # singular values
print(np.allclose(U @ np.diag(s) @ Vt, A))
print(np.linalg.eigvals(A).real)          # eigenvalues differ

R = np.array([[5, 4, 1, 1], [4, 5, 1, 0], [5, 5, 0, 1],
              [1, 0, 5, 4], [0, 1, 4, 5], [3, 3, 3, 3]], float)
U, s, Vt = np.linalg.svd(R, full_matrices=False)
print(np.round(s, 3))
R2 = U[:, :2] * s[:2] @ Vt[:2]            # keep the top 2 pieces
print(round(np.linalg.norm(R - R2, 2), 3))  # spectral error = s[2]
print(round(np.linalg.norm(R - R2) / np.linalg.norm(R), 3))
# output:
# [6.70820393 2.23606798]
# True
# [5. 3.]
# [13.321  8.635  1.58   1.224]
# 1.58
# 0.125
```
*The 2 x 2 example and the ratings table. The spectral error of the rank-2 approximation equals the third singular value, as Eckart-Young says.*

**Principal component analysis** (PCA) is the SVD applied to data. Put $N$ data points as the rows of a matrix, subtract the mean point from every row (**centering**), and take the SVD. The first right singular vector $\mathbf{v}_1$ is the direction along which the points spread the most, the share of the spread (the variance) along $\mathbf{v}_i$ is $\sigma_i^2/\sum_j\sigma_j^2$, and projecting each centered point onto $\mathbf{v}_1$, one dot product, compresses it to a single number with the least possible squared reconstruction error. Goodfellow et al. derive PCA in exactly these terms, as the best linear compression onto orthonormal directions.

Example: the six points $(1,2), (2,3), (3,3), (4,5), (5,5), (6,6)$ have mean $(3.5, 4)$. After centering, the SVD gives $\mathbf{v}_1 = [0.772, 0.635]$, about 39 degrees up from the first axis, carrying 98.4 percent of the variance. Each point becomes one number, its dot product with $\mathbf{v}_1$: $-3.201, -1.794, -1.021, 1.021, 1.794, 3.201$. Mapping those back onto the line puts every point within 0.46 of where it started.

**Animation: PCA on six points: the direction of greatest spread**
1. The first principal direction passes through the mean along v1 = [0.772, 0.635]. The points hug it: 98.4 percent of the variance lies along this line.
2. The second direction v2 = [0.635, -0.772] is perpendicular and carries the remaining 1.6 percent. Dropping it is the 1D compression.

```
import numpy as np
P = np.array([[1, 2], [2, 3], [3, 3], [4, 5], [5, 5], [6, 6]], float)
C = P - P.mean(axis=0)                    # center: subtract the mean point
U, s, Vt = np.linalg.svd(C, full_matrices=False)
v = Vt[0] * np.sign(Vt[0, 0])             # top direction (sign is arbitrary)
print(P.mean(axis=0), np.round(v, 3))
print(np.round(s**2 / np.sum(s**2), 3))   # share of variance per direction
print(np.round(C @ v, 3))                 # 1D code for each point
# output:
# [3.5 4. ] [0.772 0.635]
# [0.984 0.016]
# [-3.201 -1.794 -1.021  1.021  1.794  3.201]
```
*PCA in four lines: center, SVD, read the top direction and the variance shares, project.*

Where the SVD returns later: LoRA's updates (rank lesson) are low-rank matrices, the kind the truncated SVD approximates best. **Muon**, an optimizer for weight matrices, takes each update $G = U\Sigma V^\top$ and replaces it with $UV^\top$, the nearest semi-orthogonal matrix (orthonormal rows or columns, the non-square version of an orthogonal matrix), with every singular value set to 1. It is computed approximately by a Newton-Schulz iteration, a short loop of matrix multiplications that pushes every singular value toward 1 (from the write-up by Keller Jordan, who introduced Muon). Spectral norms and condition numbers are the largest singular value and a ratio of singular values.

> **warn:** Singular vectors come with arbitrary signs: flipping both $\mathbf{u}_i$ and $\mathbf{v}_i$ gives the same product, so libraries and runs can disagree on the sign. Compare reconstructions or subspaces, not raw vectors. And center before PCA: on the six points above, the uncentered top direction is $[0.676, 0.737]$, pulled toward the mean's direction instead of the spread's.

> **key:** Every matrix is rotate, stretch, rotate: $A = U\Sigma V^\top$. $\sigma_1$ is the spectral norm, $\sigma_1/\sigma_n$ the condition number, the count of nonzero $\sigma_i$ the rank. Truncating to the top $r$ terms is the best rank-$r$ approximation, and PCA is the SVD of centered data.

**Quiz:** A $1000 \times 1000$ weight matrix has singular values $\sigma_1 = 50$, $\sigma_2 = 20$, $\sigma_3 = 4$, and all others below 0.5. What is the spectral-norm error of its best rank-2 approximation?
A. 0.5
B. 20
C. Unknown without the singular vectors
D. 4

*Answer:* D. 4. By Eckart-Young, the error of the best rank-$r$ approximation in spectral norm is $\sigma_{r+1}$, here $\sigma_3 = 4$. 20 is the error at rank 1. The singular vectors decide *which* matrix is best, not how far away it is.

**Quiz:** PCA on centered 2D data gives singular values 9 and 3. What share of the variance does the first component capture?
A. 75 percent
B. 90 percent
C. 81 percent
D. 97 percent

*Answer:* B. 90 percent. Variance shares use squared singular values: $81/(81 + 9) = 0.9$. 75 percent comes from using $9/(9+3)$ without squaring.

## Lesson 10: Tensors, batches and broadcasting: shapes in real code

A matrix has two axes, rows and columns. Real models stack more. Tiny example: 2 sentences, 4 **tokens** each (a token is a word or a piece of a word, the unit a language model reads), each token stored as a vector of 8 numbers. That is a block of numbers with **shape** (2, 4, 8): size 2 along axis 0 (the batch), 4 along axis 1 (tokens), 8 along axis 2 (features, the model width often called `d_model`). Goodfellow et al. call an array of numbers on a regular grid with any number of axes a **tensor**; vectors and matrices are the 1-axis and 2-axis cases.

`@` on tensors treats them as stacks of matrices that live in the last two axes, per NumPy's `matmul` documentation. So `X @ W`, with `X` of shape (2, 4, 8) and `W` of shape (8, 16), applies the same matrix to every token of every sentence and returns (2, 4, 16): eight matrix-vector products in one call. With two stacks, (2, 4, 8) @ (2, 8, 4) pairs them batch by batch and returns (2, 4, 4): for each sentence, every token's dot product with every other token, which is the attention score matrix of the next lesson.

**Animation: Broadcasting: line up shapes from the right**
1. X (32, 10) plus a bias b of shape (10,). Align from the right: 10 meets 10. b has no axis 0, which counts as size 1 and is stretched to 32. Result (32, 10).
2. The NumPy docs example: an RGB image (256, 256, 3) times one scale per colour, shape (3,). Trailing sizes match; the missing axes become 1 and stretch.
3. A bias of shape (8,) added to activations (2, 4, 8): one bias vector reaches every token of every sentence.
4. (3, 4) plus (3,): the trailing sizes 4 and 3 differ and neither is 1, so NumPy raises ValueError: operands could not be broadcast together.
5. The silent bug: targets (3,) and predictions (3, 1). Axis by axis, 1 meets 3 and 3 meets 1, so both stretch and the result is (3, 3): every prediction minus every target. No error, wrong answer.

The rule, from the NumPy documentation: compare the two shapes starting at the trailing (rightmost) axis and moving left. Two sizes are compatible when they are equal or one of them is 1, and a missing axis counts as size 1. Each size-1 axis is stretched to match the other, conceptually only: NumPy reuses the same values without copying them. If any pair is incompatible you get an error, and otherwise the result takes the larger size on every axis. PyTorch documents the same semantics.

**Reductions** such as sum, mean and max collapse an axis. For `X` of shape (2, 3), `X.sum(axis=0)` adds down the rows and returns the 3 column sums; `X.sum(axis=1)` adds across each row and returns 2 row sums. The axis you name is the one that disappears. `keepdims=True` keeps it with size 1, giving (2, 1) instead of (2,), so the result broadcasts back correctly against `X`. That is how you scale each row to sum to 1, the same step softmax (next lesson) uses.

```
import numpy as np
X = np.array([[1., 2., 3.],
              [4., 5., 6.]])             # shape (2, 3)
b = np.array([10., 20., 30.])            # shape (3,)
print((X + b).shape)                     # bias added to every row
print(X - X.mean(axis=0))                # center each column
print(X.sum(axis=0), X.sum(axis=1))      # collapse rows, collapse columns
print(X / X.sum(axis=1, keepdims=True))  # (2,3) / (2,1): rows sum to 1

y = np.array([1., 2., 3.])               # shape (3,)
pred = np.array([[1.], [2.], [3.]])      # shape (3, 1)
print((pred - y).shape)                  # silent bug: (3, 3), not (3,)
# output:
# (2, 3)
# [[-1.5 -1.5 -1.5]
#  [ 1.5  1.5  1.5]]
# [5. 7. 9.] [ 6. 15.]
# [[0.16666667 0.33333333 0.5       ]
#  [0.26666667 0.33333333 0.4       ]]
# (3, 3)
```
*Bias add, centering, both reductions, row normalization with keepdims, and the (3, 1) minus (3,) bug.*

**Predict:** `X` has shape (32, 10). You write `X - X.mean(axis=1)` to center each row. What happens?

*Answer:* `X.mean(axis=1)` has shape (32,). Aligned from the right, 10 meets 32 and neither is 1, so NumPy **raises an error**. You are lucky here. With a square (10, 10) batch the same line runs and is wrong: the means line up along the last axis, so entry $(i, j)$ gets row $j$'s mean subtracted. The fix is `X.mean(axis=1, keepdims=True)`, shape (32, 1).

When shapes get hard to follow, `einsum` (short for Einstein summation, a notation from physics) names every axis with a letter. For two arrays Q and K of shape (B, T, d), one vector per token each (the next lesson calls them queries and keys), `np.einsum('btd,bsd->bts', Q, K)` reads: for each batch b, query token t and key token s, multiply along d and sum it away, because d does not appear in the output labels after `->`. It gives the same (B, T, T) scores as `Q @ K.transpose(0, 2, 1)`, where `transpose(0, 2, 1)` swaps the last two axes of K so each sentence's keys become columns.

```
import numpy as np
B, T, d = 2, 4, 8                        # batch, tokens, model width
rng = np.random.default_rng(0)
X  = rng.normal(size=(B, T, d))          # activations
Wq = rng.normal(size=(d, d))
Wk = rng.normal(size=(d, d))
Q, K = X @ Wq, X @ Wk                    # (B,T,d) @ (d,d): same matrix for every token
S = Q @ K.transpose(0, 2, 1) / np.sqrt(d)    # (B,T,d) @ (B,d,T) = (B,T,T)
assert S.shape == (B, T, T)
S2 = np.einsum('btd,bsd->bts', Q, K) / np.sqrt(d)
print(S.shape, np.allclose(S, S2))
print(Q.shape, K.transpose(0, 2, 1).shape)
# output:
# (2, 4, 4) True
# (2, 4, 8) (2, 8, 4)
```
*Build it: batched attention scores for 2 sentences of 4 tokens, checked by assert and by einsum.*

> **warn:** Broadcasting checks sizes, never meaning. A loss computed from (3, 1) predictions and (3,) targets averages 9 differences instead of 3 and raises nothing. Assert shapes where arrays from different places meet: `assert pred.shape == y.shape`.

> **key:** Tensors are arrays with any number of axes; `@` multiplies the last two and broadcasts the rest. Broadcasting aligns shapes from the right, and sizes must be equal or 1. Name the axis a reduction removes, and keep it with `keepdims=True` when you broadcast back.

**Quiz:** Arrays of shape (8, 1, 6) and (7, 6) are added. What is the result's shape?
A. An error, because they have different numbers of axes
B. (8, 7, 1)
C. (56, 6)
D. (8, 7, 6)

*Answer:* D. (8, 7, 6). Pad the shorter shape on the left: (1, 7, 6). Compare from the right: 6 and 6 match, 1 and 7 give 7, 8 and 1 give 8. Result (8, 7, 6). Different numbers of axes are fine; missing axes count as size 1.

**Quiz:** Q and K have shape (16, 128, 64): batch, tokens, features per token. Which line gives the per-sequence score matrices, and with what shape?
A. Q @ K, shape (16, 128, 64)
B. Q @ K.transpose(0, 2, 1), shape (16, 128, 128)
C. Q * K, shape (16, 128, 64)
D. Q.T @ K, shape (64, 128, 64)

*Answer:* B. Q @ K.transpose(0, 2, 1), shape (16, 128, 128). Swapping the last two axes of K gives (16, 64, 128), and the stacked product (16, 128, 64) @ (16, 64, 128) is (16, 128, 128): one 128 x 128 score matrix per sequence. Q @ K fails (64 is not 128); Q * K is element-wise; Q.T in NumPy reverses all axes, giving (64, 128, 16), which does not line up with K.

## Lesson 11: Where it shows up: linear layers, batches and attention scores

You now have everything needed to read the two most common lines in deep learning code. A **linear layer** (also called dense or fully connected, because every output is connected to every input through its own weight) multiplies its input by a learned weight matrix and adds a learned bias vector. PyTorch documents `nn.Linear` as computing $y = xA^\top + b$, where $A$ is the layer's weight matrix, stored as shape `(out_features, in_features)`. Below we call that weight $W$.

Why the transpose? Because inputs arrive as a **batch**: a matrix $X$ whose rows are samples. If $X$ is $B \times n$ (B samples, n features) and the weight $W$ is $m \times n$, then $XW^\top$ is $B \times m$. Each row of the output is one sample's result, and each entry is the dot product of a sample with one weight row. The bias $b$ (length $m$) is added to every row, which NumPy and PyTorch do by broadcasting (the rule from the tensors lesson).

**Animation: A 3-input, 2-output linear layer as dot products**
1. Each output neuron (one output component) owns one row of W: y1 uses [0.5, -1, 0], y2 uses [1, 0, 0.5]. Each edge carries one weight.
2. Sample 1, x = [1, 0, 2]. y1 = 0.5 x 1 + (-1) x 0 + 0 x 2 + 0.1 = 0.6.
3. y2 = 1 x 1 + 0 x 0 + 0.5 x 2 - 0.2 = 1.8. One sample, two dot products.
4. Sample 2, x = [0, 1, 1]: y1 = -1 + 0.1 = -0.9 and y2 = 0.5 - 0.2 = 0.3. A batch does all these dot products as one matrix product.

```
import numpy as np
X = np.array([[1., 0., 2.],
              [0., 1., 1.]])   # batch of 2 samples, 3 features
W = np.array([[0.5, -1., 0. ],
              [1.,  0.,  0.5]]) # (out_features, in_features), as in nn.Linear
b = np.array([0.1, -0.2])
Y = X @ W.T + b                  # (2,3) @ (3,2) = (2,2); b added to each row
print(Y)
# [[ 0.6  1.8]
#  [-0.9  0.3]]
```
*The diagram above as one line of matrix math.*

The second place is **attention**, the core of the **Transformer**, the neural network architecture introduced in 2017 that modern language models are built on. Its input is a sequence of tokens (from the tensors lesson), each represented by an embedding vector. Each token produces a query vector $\mathbf{q}$ and a key vector $\mathbf{k}$ by multiplying its embedding by two learned weight matrices, exactly like the linear layer above: the query describes what the token is looking for and the key what it offers. The score for how much token $i$ should attend to token $j$ is the dot product $\mathbf{q}_i\cdot\mathbf{k}_j$: alignment again. Stack the queries as rows of $Q$ and keys as rows of $K$ and every score at once is $QK^\top$. A third learned matrix gives each token a **value** vector $\mathbf{v}$, the content it passes on to whoever attends to it; stacked, they form $V$.

$$
\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$
*From Attention Is All You Need (Vaswani et al., 2017). d_k is the key dimension; softmax turns each row of scores into weights that sum to 1.*

In words: score every query against every key, divide by the square root of $d_k$, turn each row of scores into weights with softmax, and use those weights to mix the value vectors. **Softmax** is computed in two steps: raise $e$ to each score, which makes every number positive and keeps their order, then divide each by the row's total so they sum to one. For scores $[1, 2, 3]$: $e^1$, $e^2$ and $e^3$ are 2.718, 7.389 and 20.09, the total is 30.19, and the weights are 0.090, 0.245 and 0.665. Adding the same constant to every score multiplies every $e^s$ by the same factor, which cancels in the division, so softmax depends only on the differences between scores.

**Animation: Three tokens: dot-product scores to attention weights**
1. QK^T for 3 tokens with d_k = 2 (simplified: here Q = K; real models compute them with separate learned matrices). q1 . k2 = 0 because the vectors are perpendicular.
2. Divide by sqrt(d_k) = sqrt(2) = 1.414: row 1 becomes 0.707, 0, 0.707, and token 3's score with itself becomes 1.414. Same ranking, smaller spread.
3. Softmax each row: token 1 puts 0.401 on itself, 0.198 on token 2 and 0.401 on token 3. Each row now sums to 1.
4. Token 3 = [1, 1] aligns with every key and most with itself (0.503). These weights then mix the value vectors V.

Why divide by $\sqrt{d_k}$? The argument uses a few probability rules; here is the sketch. The **variance** of a random number is the average squared distance from its mean, and the **standard deviation**, its square root, is the typical size of that distance. The paper's reasoning: if the components of $\mathbf{q}$ and $\mathbf{k}$ are independent with mean 0 and variance 1, their dot product has mean 0 and variance $d_k$, so its typical size grows like $\sqrt{d_k}$. Each term $q_ik_i$ has mean 0, and its variance is the average of $q_i^2k_i^2$, which for independent numbers is the average of $q_i^2$ times the average of $k_i^2$, so the variance is 1 times 1, which is one. Variances of independent terms add, so $d_k$ terms give variance $d_k$. A simulation with 20,000 random pairs, drawn from the standard normal (Gaussian, bell-shaped) distribution with mean 0 and variance 1, gives standard deviations of 2.00, 8.03 and 22.54 for $d_k$ = 4, 64 and 512, close to $\sqrt{d_k}$ = 2, 8 and 22.6.

**Animation: Typical size of a random dot product grows like sqrt(d)**
1. Unscaled scores: the spread grows like sqrt(d_k). Dots are simulated standard deviations from 20,000 random Gaussian pairs.
2. After dividing by sqrt(d_k) the spread is about 1 at every dimension, so softmax sees scores of a similar size whether d_k is 4 or 512. The dots still mark the unscaled simulation.

**Predict:** Softmax of the scores $[1, 2, 3]$ is $[0.090, 0.245, 0.665]$. What happens if every score is 8 times larger, $[8, 16, 24]$?

*Answer:* Softmax becomes about $[0.000, 0.0003, 0.9997]$: nearly all weight on one token. Large scores push softmax into a near one-hot regime (one-hot means a single 1 and 0 everywhere else) where, as the paper suggests, gradients are extremely small, so learning stalls. Scaling by $1/\sqrt{d_k}$ keeps scores in a range where softmax stays soft.

Why does a peaky softmax stall learning? A **gradient** measures how much the training loss (the number that scores how wrong the model is) changes when one of the model's numbers is nudged, and training moves each number against its gradient, so a tiny gradient means a tiny update. The rate at which a softmax weight $p$ changes with its own score is $p$ times one minus $p$. For the soft weights that is $0.665 \times 0.335 \approx 0.22$; for the peaky weight 0.9997 it is about 0.0003, hundreds of times smaller, so almost no learning signal flows back through that score.

The third place is **embedding search**, which you already met: retrieval systems embed a query and many documents, then rank by dot product or cosine similarity. Stacking $N$ normalized document embeddings as rows of a matrix $D$ scores all of them at once as $D\mathbf{q}$, a single matrix-vector product.

Every later ML idea in this track reuses one of the lessons you have now finished:

- A linear layer is a batched matrix product (matrix multiplication) plus a broadcast bias (tensors and broadcasting).
- LoRA fine-tunes a model with low-rank updates (span and rank).
- Fitting by least squares is a projection onto a column space (orthogonality).
- The learning-rate limit $2/\lambda_{\max}$ comes from the Hessian's largest eigenvalue (eigenvectors).
- PCA, spectral norms and Muon's orthogonalized updates are the SVD (the SVD lesson).

> **warn:** Shape errors are the most common bug in ML code. Before running a line like `X @ W.T + b`, write the shapes next to it, `(B,n) @ (n,m) + (m,)`, and check that inner sizes match and the bias length equals the output size.

> **key:** Linear layers are batched dot products ($XW^\top + b$). Attention scores are dot products between queries and keys ($QK^\top/\sqrt{d_k}$). Similarity search is a matrix-vector product. Vectors, dot products and matrix multiplication cover all three.

**Quiz:** An `nn.Linear(in_features=768, out_features=3072)` receives a batch of 32 token vectors, shape $32 \times 768$. What are the weight shape and the output shape?
A. Weight 3072 x 768, output 32 x 3072
B. Weight 768 x 3072, output 32 x 768
C. Weight 3072 x 768, output 3072 x 32
D. Weight 32 x 3072, output 32 x 3072

*Answer:* A. Weight 3072 x 768, output 32 x 3072. PyTorch stores the weight as (out_features, in_features) = $3072\times768$ and computes $XW^\top$: $(32\times768)(768\times3072) = 32\times3072$. The batch size never appears in the weight.

**Quiz:** A colleague removes the $1/\sqrt{d_k}$ factor and raises $d_k$ from 64 to 1024. What do you expect?
A. Nothing changes, because softmax only depends on the ranking of scores
B. Scores shrink toward 0, so attention becomes uniform
C. Scores spread about 4 times wider, softmax gets much peakier and training can slow because gradients shrink
D. The product QK^T becomes undefined

*Answer:* C. Scores spread about 4 times wider, softmax gets much peakier and training can slow because gradients shrink. Typical score size grows like $\sqrt{d_k}$: $\sqrt{1024}/\sqrt{64} = 4$. Softmax depends on score *differences*, not just their ranking, so wider scores mean near one-hot weights and tiny gradients. Shapes still match, so nothing errors.

## Sources

- [3Blue1Brown, Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)
- [Goodfellow, Bengio, Courville, Deep Learning, Ch. 2: Linear Algebra](https://www.deeplearningbook.org/contents/linear_algebra.html)
- [Deisenroth, Faisal, Ong, Mathematics for Machine Learning](https://mml-book.github.io/)
- [Gilbert Strang, MIT 18.06 Linear Algebra (OCW)](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/)
- [Gilbert Strang, Introduction to Linear Algebra](https://math.mit.edu/~gs/linearalgebra/)
- [NumPy docs: numpy.matmul](https://numpy.org/doc/stable/reference/generated/numpy.matmul.html)
- [PyTorch docs: torch.nn.Linear](https://docs.pytorch.org/docs/stable/generated/torch.nn.Linear.html)
- [Vaswani et al., Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [3Blue1Brown: Linear combinations, span, and basis vectors](https://www.3blue1brown.com/lessons/span)
- [3Blue1Brown: The determinant](https://www.3blue1brown.com/lessons/determinant)
- [3Blue1Brown: Inverse matrices, column space and null space](https://www.3blue1brown.com/lessons/inverse-matrices)
- [3Blue1Brown: Eigenvectors and eigenvalues](https://www.3blue1brown.com/lessons/eigenvalues)
- [Deisenroth, Faisal, Ong, Mathematics for Machine Learning (PDF)](https://mml-book.github.io/book/mml-book.pdf)
- [Goodfellow, Bengio, Courville, Deep Learning, Ch. 4: Numerical Computation](https://www.deeplearningbook.org/contents/numerical.html)
- [Goodfellow, Bengio, Courville, Deep Learning, Ch. 10: Sequence Modeling](https://www.deeplearningbook.org/contents/rnn.html)
- [Gilbert Strang, MIT 18.065 Matrix Methods in Data Analysis, Signal Processing, and Machine Learning](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/)
- [NumPy docs: Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- [NumPy docs: numpy.linalg.solve](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve.html)
- [NumPy docs: numpy.linalg.cond](https://numpy.org/doc/stable/reference/generated/numpy.linalg.cond.html)
- [NumPy docs: numpy.einsum](https://numpy.org/doc/stable/reference/generated/numpy.einsum.html)
- [LAPACK dgesv: LU factorization with partial pivoting](https://www.netlib.org/lapack/double/dgesv.f)
- [PyTorch docs: Broadcasting semantics](https://docs.pytorch.org/docs/stable/notes/broadcasting.html)
- [Hu et al., LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [Keller Jordan, Muon: An optimizer for hidden layers in neural networks](https://kellerjordan.github.io/posts/muon/)
