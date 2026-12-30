# Attention and the Transformer

Why recurrence limited sequence models, how scaled dot-product and multi-head attention mix tokens, how positions are encoded (sinusoids, RoPE, ALiBi), and one full layer computed, coded and decoded.

LLMs and training · Foundation · 8 lessons · about 125 minutes · https://devdump.katkode.com/courses/study-attention-and-the-transformer

Why it matters: Attention mixes token embeddings with learned dot products.

Prerequisites: [Embeddings and representation learning: from IDs to vectors](https://devdump.katkode.com/courses/study-embeddings-and-representation-learning.md)

## What you will learn

- Explain why RNN encoder-decoders were hard to parallelize and how attention shortens the path between distant tokens
- Compute scaled dot-product attention by hand for a few tokens, including the causal mask
- Explain why scores are divided by the square root of d_k, contrasting additive and dot-product scoring
- Compute a two-head attention output and explain what separate heads represent that one head cannot
- Compute one Transformer layer end to end (residuals, LayerNorm, FFN) and write it in PyTorch
- Explain how RoPE and ALiBi encode relative position and how they differ from sinusoidal encodings
- Describe how an encoder-decoder generates output with greedy and beam search decoding
- Estimate where attention's quadratic cost dominates and explain post-LN vs pre-LN gradients and decoder-only variants

## Lesson 1: Why recurrence was the bottleneck for sequence models

In 2017 the best systems for **sequence transduction** (turning one sequence into another, such as translating English to German) were recurrent neural networks (RNNs), usually long short-term memory (LSTM) networks or gated recurrent units (GRUs), arranged as an **encoder** that reads the source and a **decoder** that writes the target.

An RNN computes a hidden state $h_t = f(h_{t-1}, x_t)$: the state at position $t$ needs the state at $t-1$. Both are RNNs whose $f$ contains learned gates: at each step they decide how much of the old state to keep and how much of the new input to write in, which lets information survive over more steps. You already know how tokens become embedding vectors $x_t$; the question here is how to mix information *between* those vectors.

That recurrence causes three problems:

1. **No parallelism inside a sequence.** Position 50 cannot start until position 49 is done, so the work inside one sentence cannot be spread across a GPU's many cores.
2. **Long paths.** Information from token 1 must pass through every intermediate state to reach token 50, and long paths make long-range dependencies harder to learn.
3. **A fixed-size bottleneck.** In the basic encoder-decoder, the whole source sentence is squeezed into one fixed-length vector before decoding starts.

**Animation: From a fixed vector to attention over every state**
1. An RNN encoder reads one token at a time. Each hidden state h depends on the previous one, so the four states are computed strictly in order.
2. Basic encoder-decoder: only the last state becomes the fixed vector c that the decoder sees. A 4-word and a 40-word sentence get the same number of numbers.
3. Path length: a signal from 'the' must cross h1, h2, h3 and h4 before it reaches c. The longer the sentence, the longer this path.
4. Bahdanau et al. (2014): at every decoder step, score all encoder states and take a weighted sum. The decoder now looks back at every word directly instead of through c.
5. The remaining problem is the h1 to h4 chain itself: it is still sequential. The Transformer (2017) removes it and lets every position attend to every other position in one step.

Bahdanau, Cho and Bengio called the fixed-length vector "a bottleneck" and let the decoder *(soft-)search* the source: for each output word it computes a score for every encoder state, turns the scores into weights that sum to 1, and uses the weighted sum. That is **attention**.

Attention was still bolted onto an RNN. Vaswani et al. asked what happens if attention is the *only* way positions exchange information. Their model, the **Transformer**, "dispenses with recurrence and convolutions entirely". Convolutions were the other 2017 option: models such as ByteNet and ConvS2S slide small learned filters along the sequence, each filter reading a few neighbouring tokens at a time.

$$
\begin{array}{ll} \text{additive (Bahdanau)} & e_{ij} = v_a^{\top}\tanh(W_a s_{i-1} + U_a h_j) \\ \text{general (Luong)} & \text{score}(h_t,\bar h_s) = h_t^{\top} W_a\, \bar h_s \\ \text{dot (Luong)} & \text{score}(h_t,\bar h_s) = h_t^{\top} \bar h_s \end{array}
$$
*Three ways to score a decoder state (s or h_t) against an encoder state (h_j or h-bar_s). W_a, U_a and v_a are learned. Additive runs a small network with one hidden layer; general and dot are dot products.*

In Bahdanau et al.'s **additive** score, the decoder state $s_{i-1}$ and the encoder state $h_j$ are each multiplied by a learned matrix and added. The sum goes through tanh, which squashes every number into the range -1 to 1, and a learned vector $v_a$ reduces it to one number. That is a small network with one hidden layer. Luong, Pham and Manning (2015) compared it with two simpler scores: *general*, a learned matrix between the two states, and *dot*, the plain dot product.

The Transformer paper (Section 3.2.1) picks the dot product. The two are "similar in theoretical complexity", but dot-product attention "is much faster and more space-efficient in practice", because a whole score matrix is one matrix multiplication. The paper adds that additive attention beats dot products *without scaling* when $d_k$ is large. That observation is the reason for the $1/\sqrt{d_k}$ factor you will compute in Lesson 2.

**Animation: Sequential steps: one RNN layer vs one self-attention layer**
1. Simplified model: one time unit per dependent step. An RNN layer over 6 tokens needs 6 steps, each waiting for the last.
2. A self-attention layer computes all 6 outputs from matrix products that do not depend on each other, so the number of sequential steps does not grow with length.
3. The catch: attention compares every pair of positions (36 here), so its work grows with n squared, but it is work a GPU can run in parallel. Lesson 8 returns to that cost.

$$
\begin{array}{lccc} \text{layer} & \text{work per layer} & \text{sequential ops} & \text{max path} \\ \text{self-attention} & O(n^2 d) & O(1) & O(1) \\ \text{recurrent} & O(n d^2) & O(n) & O(n) \end{array}
$$
*From Table 1 of Attention Is All You Need. n is sequence length, d is the representation size. Self-attention: n squared times d work, a constant number of sequential steps and a path of length 1. Recurrent: n times d squared work, n sequential steps and a path of length n.*

Where do those entries come from? A recurrent layer takes $n$ steps, and each step multiplies a $d$-sized state by a d-by-d weight matrix, about $d^2$ multiply-adds, so $n d^2$ in total; step $t$ waits for step $t-1$, so the steps are sequential. Self-attention takes one dot product of length $d$ for every pair of positions, $n \times n$ pairs, so $n^2 d$ in total, but no pair waits for another. Big O drops the constant factors, such as the extra projections each layer also does.

**Predict:** A sentence has 50 tokens. How many dependent (sequential) steps does one RNN layer need, and how many does one self-attention layer need? How many steps does a signal cross to get from token 1 to token 50 in each?

*Answer:* The RNN layer needs **50** sequential steps and a signal from token 1 crosses up to **49** recurrent transitions to reach token 50. A self-attention layer needs a **constant** number of sequential steps (a few matrix multiplications), and token 50 reads token 1 **directly** in one layer. That is the *max path length* column: $O(n)$ vs $O(1)$.

> **key:** The Transformer's core bet: replace the recurrent chain with attention, so every position can read every other position in one layer and the whole layer runs as parallel matrix multiplications.

> **warn:** Attention did not start with the Transformer. Additive attention over RNN states dates to Bahdanau et al. (2014). What was new in 2017 was using attention *alone*, with no recurrence or convolution.

**Quiz:** Which problem of the basic RNN encoder-decoder did Bahdanau-style attention fix, and which did it leave in place?
A. It fixed sequential computation but kept the fixed-length vector
B. It removed the fixed-length vector bottleneck but kept the sequential recurrent chain
C. It fixed both, which is why the Transformer only changed the training recipe
D. It fixed neither; it only made the model more interpretable

*Answer:* B. It removed the fixed-length vector bottleneck but kept the sequential recurrent chain. The decoder could now look at every encoder state through a weighted sum, so the single fixed vector stopped being a bottleneck. The encoder and decoder were still RNNs, so computation inside a sequence stayed sequential. The Transformer removed that remaining chain.

**Quiz:** Per Table 1 of the paper, for which sequences is one self-attention layer cheaper in total work than one recurrent layer?
A. Always, because it has O(1) sequential operations
B. When the sequence length n is larger than the model width d
C. When n is smaller than d, which is typical for sentence-length inputs
D. Never; it is only faster because of parallelism

*Answer:* C. When n is smaller than d, which is typical for sentence-length inputs. Self-attention costs about $n^2 d$ and a recurrent layer about $n d^2$, so attention does less total work when $n < d$. The paper notes this is most often the case for sentence representations in machine translation (the base model has d = 512). Sequential operations are a separate column: they measure parallelism, not total work.

**Quiz:** Why did the Transformer use scaled dot-product scores instead of Bahdanau's additive scores?
A. Both cost about the same in theory, but the dot product runs as one fast matrix multiplication; scaling fixes its weakness at large d_k
B. Additive scores cannot be trained with gradient descent
C. Dot products need no learned parameters at all, so the model is smaller
D. Additive scores only work with RNN hidden states

*Answer:* A. Both cost about the same in theory, but the dot product runs as one fast matrix multiplication; scaling fixes its weakness at large d_k. Section 3.2.1 says the two have similar theoretical complexity and that dot-product attention is much faster and more space-efficient in practice. Without scaling, additive attention wins for large d_k, so the paper divides by the square root of d_k. The queries and keys are still produced by learned projections.

## Lesson 2: Scaled dot-product attention, computed on four tokens

The paper defines attention as "mapping a query and a set of key-value pairs to an output". Think of a soft dictionary lookup:

- the **query** $q$ says what this position is looking for,
- each **key** $k_j$ advertises what position $j$ contains,
- each **value** $v_j$ is what position $j$ hands over if selected.

The output is a weighted sum of the values, where the weight on $v_j$ comes from how well $q$ matches $k_j$. In **self-attention** all three come from the same sequence.

Each token embedding $x_i$ (a row of the matrix $X$) is projected three ways by learned matrices. We use a toy: 4 tokens, embeddings of size 3, and projections to size $d_k = 2$ ($d_k$ is the length of each query and key vector; k for key). The weights are small integers so you can check the arithmetic; real models learn them. The superscripts in $W^Q$, $W^K$, $W^V$ are names (the matrix that makes queries, keys or values), not powers.

$$
X=\begin{bmatrix}1&1&0\\0&0&1\\1&1&1\\1&0&0\end{bmatrix},\; W^Q=\begin{bmatrix}-1&1\\1&0\\1&0\end{bmatrix},\; W^K=\begin{bmatrix}-1&1\\-1&0\\1&1\end{bmatrix},\; W^V=\begin{bmatrix}2&2\\1&2\\1&0\end{bmatrix}
$$
*Rows of X are the tokens the, cat, sat, down. Q, K and V are X multiplied by the query, key and value matrices shown.*

**Animation: Projecting four tokens into queries, keys and values**
1. Every token gets its own query, key and value. They are just X multiplied by three different learned matrices.
2. Example: sat has x = (1,1,1), so q = (1,1,1)W^Q = (1,1). The same row of X gives k = (-1,2) and v = (4,4).
3. To compute the output for sat, its query is compared with every key. The best match is cat's key (1,1): dot product 1x1 + 1x1 = 2.

$$
\text{Attention}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V
$$
*Equation 1 of the paper. Row i of the score matrix, Q times K transposed, holds query i dotted with every key; softmax is applied to each row.*

**Animation: Scores, scaling and softmax for the toy sentence**
1. Step 1: raw scores QK^T. Row = the query's token, column = the key's token. Row sat is (-1, 2, 1, 0): sat's query matches cat's key best.
2. Step 2: divide every score by the square root of d_k = 2 (about 1.41). The order inside each row is unchanged; only the spread shrinks.
3. Step 3: softmax each row so it is positive and sums to 1 (values rounded to 2 decimals). sat now puts weight 0.54 on cat, 0.27 on itself, 0.13 on down and 0.06 on the.
4. Every row is its own distribution. down splits its weight between the and sat (0.38 each); cat mostly reads itself (0.62).

**Animation: One row of softmax for the query of sat**
1. Scaled scores for sat (rounded): -0.71, 1.41, 0.71, 0.00.
2. Exponentiate each score. Everything becomes positive and the gap widens; the sum is 7.63.
3. Divide by that sum. These are the attention weights of sat; they sum to 1.

$$
o_{\text{sat}} = 0.06\,(3,4) + 0.54\,(1,0) + 0.27\,(4,4) + 0.13\,(2,2) = (2.06,\ 1.58)
$$
*The output for sat is the weighted sum of all four value vectors. It is a new vector that blends what sat found relevant.*

**Predict:** We divided the scores by the square root of d_k. If we had skipped that step for sat's row, would the weight on cat go up or down?

*Answer:* It goes **up**, from 0.54 to 0.64. Without scaling the raw scores (-1, 2, 1, 0) are more spread out, and softmax turns a larger spread into a sharper, more one-hot distribution. With $d_k = 2$ the effect is mild. With $d_k = 64$ it is severe, as the next figure shows.

Why divide by $\sqrt{d_k}$? The paper's footnote assumes the components of $q$ and $k$ are independent with mean 0 and variance 1. Then each product $q_i k_i$ has mean 0 and variance 1 (the mean of $q_i^2 k_i^2$ is the mean of $q_i^2$ times the mean of $k_i^2$, so 1 times 1), and variances of independent terms add, so $q \cdot k = \sum_{i=1}^{d_k} q_i k_i$ has mean 0 and **variance $d_k$**. Its standard deviation, the square root of the variance, is $\sqrt{d_k}$, which is 8 when $d_k = 64$. A Monte Carlo check (draw 200,000 random pairs at $d_k = 64$ and measure) gives variance 63.8, so typical scores are about $\pm 8$.

Large scores push softmax into a region where it is nearly one-hot and its gradients are tiny. The next figure measures this with the softmax **Jacobian**: the grid of derivatives of each output weight $p_i$ with respect to each input score $s_j$. It works out to $p_i(1-p_i)$ on the diagonal and $-p_i p_j$ off it, so when one weight is near 1 and the rest are near 0, every entry is near 0 and almost no gradient reaches the scores. Dividing every score by $\sqrt{d_k}$ divides the variance by $d_k$ (scaling by $c$ scales variance by $c^2$), which brings it back to 1.

**Animation: Softmax over 5 random keys at d_k = 64**
1. Unscaled: raw scores of one random query with 5 random keys (d_k = 64) are 1.0, -9.4, 7.5, -4.8, 2.5. Key 3 takes 0.992 of the weight and the softmax Jacobian (sum of absolute entries) is only 0.033: almost no gradient.
2. Softmax after dividing by 8 (the square root of 64): weights spread to 0.19, 0.05, 0.43, 0.09, 0.23 and the Jacobian total rises to 1.42, about 43 times larger.

> **warn:** Scaling by the square root of d_k is not mainly about float overflow (implementations subtract the row max before exponentiating anyway). It keeps softmax out of its saturated, near one-hot region so gradients stay usable as d_k grows.

> **key:** Attention output for a position = softmax(its query dotted with every key, divided by the square root of d_k), used as weights on the value vectors. Every step is a matrix multiply or a row-wise softmax, so all positions are computed at once.

**Quiz:** In the toy example, which statement about the attention weights of sat is correct?
A. sat attends most to itself because a token always matches its own key best
B. sat attends most to cat because q_sat dotted with k_cat = 2 is the largest score in its row
C. All four weights are equal because the values are different sizes
D. The weights depend on the value vectors

*Answer:* B. sat attends most to cat because q_sat dotted with k_cat = 2 is the largest score in its row. Weights come only from query-key dot products: sat's row is (-1, 2, 1, 0) and the 2 belongs to cat. A token does not automatically match itself best, because W^Q and W^K are different matrices. Values only enter after the weights are fixed.

**Quiz:** You double d_k from 64 to 128 but forget to change the scale factor (still dividing by 8). What happens to the attention weights at initialization?
A. Nothing; the scale factor only matters for d_k below 64
B. They become flatter, because more dimensions average out
C. They become negative for half the keys
D. They become sharper (closer to one-hot), because score variance doubled while the divisor stayed the same

*Answer:* D. They become sharper (closer to one-hot), because score variance doubled while the divisor stayed the same. With unit-variance components, score variance equals d_k. At d_k = 128 the scaled scores have variance 128/64 = 2 instead of 1, so softmax is more peaked and gradients shrink. Dividing by the square root of 128 restores variance 1.

## Lesson 3: Causal masks, teacher forcing and cross-attention

A translation decoder produces the target one token at a time, and each prediction may use only earlier tokens. During training we feed the whole target sentence at once, shifted right by one position: a start token goes first, so the input at position $i$ is target token $i-1$ and the output at position $i$ is trained to predict target token $i$. Feeding the true previous tokens, rather than the model's own guesses, is called **teacher forcing**, and it trains every position in one pass. But the input then contains the answers, so we must stop position $i$ from reading positions after $i$.

The paper does this inside the attention function: before softmax, scores for illegal connections are set to $-\infty$. Since $e^{-\infty} = 0$, those keys get exactly zero weight. Because the mask covers everything above the diagonal, it is called a **causal** (or look-ahead) mask.

**Animation: Applying a causal mask to the toy attention weights**
1. Unmasked weights from the last lesson (rounded). The query of the also reads cat, sat and down, which all come later.
2. Mask every cell above the diagonal: its score becomes minus infinity before softmax, so it gets weight 0.
3. Softmax renormalizes over the allowed keys only. the can only read itself (1.00). cat now splits 0.11 / 0.89 between the and cat.
4. sat keeps the same ratios as before over the three allowed keys: 0.07, 0.62, 0.31. down, the last token, is unchanged.

**Predict:** Before looking at the last scene: does the causal mask change the weights of down, the last token?

*Answer:* No. down already comes after every other token, so nothing in its row is masked: its weights stay (0.38, 0.05, 0.38, 0.19). Masking only changes rows that had weight on later tokens, and each such row renormalizes over the keys that remain.

**Animation: Masked attention in NumPy, step by step**
1. Q, K, V are the toy matrices from Lesson 2: 4 tokens, d_k = 2.
2. One matrix product computes all 16 query-key scores at once, then they are scaled.
3. np.triu with k=1 marks the cells strictly above the diagonal: the future.
4. Future scores become -inf. The softmax subtracts the row max first, which is safe because every row keeps its diagonal entry.
5. Weighted sum of values. Row 1 (cat) is 0.11 x (3,4) + 0.89 x (1,0).

The Transformer uses the same attention function in **three places**:

1. **Encoder self-attention**: queries, keys and values all come from the previous encoder layer; no mask, every source position sees every other.
2. **Masked decoder self-attention**: the same, over the target tokens, with the causal mask.
3. **Encoder-decoder (cross) attention**: queries come from the decoder, keys and values come from the encoder output. This is the Bahdanau-style lookup from Lesson 1, rebuilt with dot products.

Batches add one more mask: sentences of different lengths are padded to the same length, and pad positions are masked as keys (score minus infinity) so no query reads them. So far each of these is a single attention function. The next lesson splits it into several heads.

> **key:** A causal mask sets the scores of future positions to minus infinity before softmax, so with teacher forcing every target position trains in one pass without seeing its own answer. Cross-attention is the same function with queries from the decoder and keys and values from the encoder.

**Quiz:** In encoder-decoder (cross) attention, where do the queries, keys and values come from?
A. Queries, keys and values all come from the encoder output
B. Queries from the encoder; keys and values from the decoder
C. Queries from the decoder; keys and values from the encoder output
D. Queries and keys from the decoder; values from the encoder

*Answer:* C. Queries from the decoder; keys and values from the encoder output. The decoder is asking questions about the source, so it supplies the queries. The encoder output supplies the keys (what each source position offers) and the values (what gets copied). This lets every decoder position attend over all input positions.

**Quiz:** A bug report: a decoder trains to near-zero loss quickly, but generates garbage at inference. Which bug is most likely?
A. The scale factor uses d_model instead of d_k
B. The causal mask is missing, so during training each position could read the token it was supposed to predict
C. The model uses 8 heads instead of 1
D. The softmax is applied over columns instead of rows

*Answer:* B. The causal mask is missing, so during training each position could read the token it was supposed to predict. With teacher forcing the whole target is fed in at once. Without the causal mask, position i can attend to position i+1 (its own answer), so training is trivially easy. At inference those future tokens do not exist yet, and the model has never learned to predict without them.

## Lesson 4: Multi-head attention by hand: two heads, two patterns

One attention function gives each position one row of weights, and that row sums to 1. Suppose a word needs two things at once: the word just before it, and a word that shares its content. One row cannot put most of its weight in two places, and an average of both blurs each one. The paper puts it in one line: "With a single attention head, averaging inhibits this."

The fix is **multi-head attention**: run $h$ attention functions, called **heads**, in parallel, each with its own smaller projections, then concatenate their outputs and project back.

The paper's **base model** (its smaller configuration; Lesson 8 meets the big one) gives every token a vector of width $d_{\text{model}} = 512$ at every layer and uses $h = 8$ heads, each with query and key size $d_k$ and value size $d_v$ equal to $512/8 = 64$. Because each head is 8 times narrower, the total cost is similar to one full-width head.

$$
\text{head}_i=\text{Attention}(QW_i^Q,\,KW_i^K,\,VW_i^V),\qquad \text{MultiHead}=\text{Concat}(\text{head}_1,\dots,\text{head}_h)\,W^O
$$
*Each head runs attention on its own projections. Each head's query, key and value matrices are 512 by 64, and the output matrix, marked O in the formula, is 8 times 64 (that is 512) rows by 512 columns: it maps the concatenated heads back to width 512.*

**Animation: How 512 dimensions are split into 8 heads**
1. Each position starts as one 512-dimensional vector.
2. Eight separate learned projections map it to eight 64-dimensional queries (and keys and values). Each head computes its own attention pattern over the sequence.
3. The eight 64-dimensional outputs are concatenated back to 512 and mixed by W^O. 8 x 64 = 512, so the per-layer cost matches one 512-wide head.

Now by hand. Take the toy sentence from Lesson 2 (rows of $X$: the, cat, sat, down) and give it $h = 2$ heads, A and B, each with $d_k = 2$. The paper sets $d_k = d_{\text{model}}/h$; our toy has $d_{\text{model}} = 3$, which 2 does not divide, so it simply concatenates two 2-wide heads into 4 numbers and lets a 4 by 3 output matrix $W^O$ map them back to width 3. Each head has its own query and key matrices (small integers so you can check them):

$$
W^Q_A=\begin{bmatrix}-2&2\\-1&-1\\2&-2\end{bmatrix},\; W^K_A=\begin{bmatrix}0&2\\2&1\\-2&1\end{bmatrix},\qquad W^Q_B=\begin{bmatrix}-2&1\\2&2\\2&-1\end{bmatrix},\; W^K_B=\begin{bmatrix}-2&2\\2&1\\2&-1\end{bmatrix}
$$
*Same X as Lesson 2, two different pairs of projections. Head A's raw scores QK^T for the query of sat are (-5, 1, -4, -2); head B's are (6, 2, 8, 0).*

**Animation: Two heads on the same four tokens, then one head**
1. Head A after dividing by the square root of 2 and softmax. cat puts 0.76 on the, sat 0.86 on cat, down 0.76 on sat: each word reads the word before it. the has no earlier word and lands on cat.
2. Head B, same input, different matrices: every word mostly reads itself (0.81, 0.89, 0.79, 0.89). A second, unrelated pattern computed in parallel.
3. One head of width 4 built from both heads' matrices side by side. Its raw score is A's plus B's, scaled by the square root of 4, and one softmax must compromise: cat and down follow B, sat splits 0.32 and 0.53, the jumps to sat (0.64).

Each head then takes a weighted sum of its own values. With $W^V_A$ rows (1,0), (0,1), (1,1) and $W^V_B$ rows (0,1), (1,0), (0,1), and $W^O$ the 3 by 3 identity with a fourth row (1,1,1) underneath, the output for down comes out as follows (our script, rounded):

**Animation: Concatenate the heads, then project with W^O (token down)**
1. Head A's output for down is mostly sat's value (weight 0.76); head B's is mostly down's own value (weight 0.89).
2. Concatenate: the two 2-wide outputs sit side by side as one 4-wide vector. Nothing is averaged, so both patterns survive.
3. Multiply by the 4 by 3 W^O. Its fourth row (1,1,1) adds head B's second number into every output, so the heads' results mix only here, in a learned way.

**Predict:** Could a single head learn both patterns at once if we trained it longer?

*Answer:* No. A single head gives each query **one** row of weights that sums to 1, so it can follow one pattern, or split its weight and return an average of two values. That is the compromise in the last matrix scene. Separate heads keep separate rows and separate outputs, and $W^O$ combines them afterwards. Note the cost: our two heads have 48 weights in $W^Q, W^K, W^V, W^O$, exactly as many as the single 4-wide head.

> **warn:** Head A only *looks* like a previous-token head. It matches content: these four words happen to be distinct and in this order. Shuffle the sentence and it follows the words, not the positions. A real positional head needs the position information that Lesson 5 adds.

How do we know heads help? The paper scores translations with **BLEU** (BiLingual Evaluation Understudy, Papineni et al. 2002). For each $n$ from 1 to 4 it measures what fraction of the system's n-grams (runs of $n$ consecutive words) also appear in a human reference translation, with each n-gram counted at most as often as the reference has it. It takes the geometric mean of those four precisions and multiplies by a brevity penalty so that very short outputs cannot score well. It is reported times 100: higher is better.

**Perplexity** is $e$ to the power of the average negative log-probability the model gives each correct next token (its cross-entropy). If every correct token got probability 1/5, the average is $\ln 5$ and the perplexity is 5: the model is as unsure as a uniform pick among 5 tokens. Lower is better. Both are measured on the dev (development) set, held-out data used to compare settings.

**Animation: Table 3 (A): changing the number of heads at fixed compute**
1. BLEU (n-gram overlap with reference translations, higher is better) on the English-German dev set for the base model, keeping h x d_k = 512. One head is 0.9 BLEU worse than the best.
2. Dev perplexity (lower is better) tells the same story: 8 or 16 heads are best, while 1 head and 32 tiny 16-dimensional heads both lose quality.

What do heads learn in trained models? Voita et al. (2019) studied the encoder heads of translation Transformers and found that the most important and confident heads play consistent, often interpretable roles, and named three: **positional** (attend to an adjacent token), **syntactic** (attend to a word in a particular grammatical relation, such as a verb's subject) and **rare words** (attend to the least frequent tokens). Pruning with a learned gate per head, they removed 38 of 48 encoder heads of an English-Russian model for a drop of only 0.15 BLEU; the specialised heads were the last to go.

Michel, Levy and Neubig (2019) found that many layers of a 16-head English-French translation model (trained on WMT 2014, the translation benchmark of the 2014 Workshop on Statistical Machine Translation) can be cut to a single head at test time with little loss. Not all: reducing the last encoder-decoder attention layer to one head cost at least 13.5 BLEU, and pruning more than 60% of cross-attention heads was catastrophic. Heads matter, but unevenly.

> **key:** Multi-head attention = several narrow attention functions in parallel, each free to learn a different pattern, at roughly the cost of one wide head.

**Quiz:** In "the cat sat because it was tired", the query row for "it" puts 0.85 on "because" in head 1, and 0.70 on "cat" in head 2. Which head helps the model work out what "it" refers to?
A. Head 2, because it links the pronoun to the noun it stands for
B. Head 1, because its weight is higher, so it is more confident
C. Neither, because attention weights cannot carry meaning between words
D. Both equally, because the head outputs are concatenated

*Answer:* A. Head 2, because it links the pronoun to the noun it stands for. Resolving "it" means finding its noun, and head 2 sends most of the weight there. Head 1 is a previous-token pattern: useful for local structure, not for reference. A higher weight only says the head is confident, not that it is doing this job. Concatenation keeps the heads' outputs separate; it does not make them equal.

**Quiz:** Michel et al. pruned attention heads from a trained translation model, one type of attention at a time. Which type lost quality fastest?
A. Encoder self-attention, because it sees the most tokens
B. Decoder self-attention, because of the causal mask
C. Encoder-decoder (cross) attention, which collapsed after more than 60% of its heads were removed
D. None; every layer could be cut to one head with no loss

*Answer:* C. Encoder-decoder (cross) attention, which collapsed after more than 60% of its heads were removed. Their Figure 4 shows BLEU falls much faster when heads are pruned from encoder-decoder attention; beyond 60% pruned it is catastrophic, while the self-attention layers still translate reasonably with 20% of their heads. Many single layers can be cut to one head, but not all.

**Quiz:** With d_model = 512, how many parameters are in the four projection matrices (W^Q, W^K, W^V for all heads, plus W^O) of one multi-head attention layer, ignoring biases?
A. 8 x 512 x 64 = 262,144
B. 8 x 4 x 512 x 512 = 8,388,608
C. 512 x 512 = 262,144
D. 4 x 512 x 512 = 1,048,576

*Answer:* D. 4 x 512 x 512 = 1,048,576. Each of W^Q, W^K, W^V is 8 heads x (512 x 64) = 512 x 512 in total, and W^O is 512 x 512. That gives 4 x 512^2 = 1,048,576 weights. Splitting into heads does not multiply the parameter count.

## Lesson 5: Positional encoding and the full encoder-decoder stack

Attention has a blind spot: it ignores order. Each output is a weighted sum where the weights depend only on query-key dot products, and nothing in that formula mentions where a token sits.

Formally, self-attention is **permutation equivariant**: shuffle the input rows and the output rows are shuffled the same way, with identical values (this holds without a mask, as in the encoder; a causal mask already leaks some order).

**Predict:** Feed the toy sentence in reverse order (down, sat, cat, the) through the same attention layer with no positional information. What is the output vector for sat?

*Answer:* Exactly the same as before: (2.06, 1.58). Our script checks all four rows: reversing the input just reverses the output rows. To the layer, "the cat sat down" and "down sat cat the" are the same bag of tokens. Word order has to be injected separately.

The paper adds a **positional encoding** to each input embedding at the bottom of the encoder and decoder stacks. It has the same size $d_{\text{model}}$ so the two can simply be summed. Each pair of dimensions is a sine and cosine at its own frequency:

$$
PE_{(pos,\,2i)}=\sin\!\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right),\qquad PE_{(pos,\,2i+1)}=\cos\!\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)
$$
*pos is the token position and i indexes dimension pairs. Pair i is the sine and cosine of pos divided by 10000 to the power 2i over d_model. Wavelengths form a geometric progression from 2 pi to 10000 x 2 pi.*

Read it pair by pair. For $i = 0$ the divisor is 1, so the angle grows by 1 radian per position and the pair repeats every $2\pi$ positions (about 6.3). Each next pair divides by another factor of $10000^{2/d_{\text{model}}}$, so its wavelength is stretched by that same factor; equal ratios are what makes it a geometric progression. For $d_{\text{model}} = 512$, pair 32 has wavelength $2\pi \cdot 10000^{64/512}$, about 19.9 positions, and the last pairs approach $10000 \cdot 2\pi$. The 10000 is the authors' choice: it sets the longest wavelength, far beyond any sentence length, so positions do not repeat.

**Animation: One dimension pair of the sinusoidal encoding (d_model = 512)**
1. i = 0: the fastest pair, wavelength 6.3 positions. It distinguishes neighbors but repeats every few tokens.
2. i = 32: wavelength 19.9 positions.
3. i = 64: wavelength 62.8 positions. Slower pairs separate tokens that are far apart.
4. i = 128: wavelength 628 positions, nearly flat over 100 tokens. Together the 256 pairs give every position a distinct fingerprint, like the digits of a clock.

**Animation: Encodings for positions 0 to 3 with d_model = 8**
1. A toy 8-dimensional encoding computed from the formula. Position 0 is (0,1) in every pair because sin 0 = 0 and cos 0 = 1.
2. Dimensions 0 and 1 (fastest pair) change a lot from one position to the next.
3. Dimensions 6 and 7 (slowest pair) barely move over 4 positions; they would only change over thousands of tokens.

The authors chose sinusoids because, for any fixed offset $k$, $PE_{\text{pos}+k}$ is a linear function of $PE_{\text{pos}}$, which they hypothesized makes relative positions easy to learn, and because it might extrapolate to longer sequences. Why linear? Write $\omega$ for the frequency of pair $i$, which is $1/10000^{2i/d_{\text{model}}}$, so the pair holds $\sin(\omega\,\text{pos})$ and $\cos(\omega\,\text{pos})$. The angle-addition rules (the sine of a sum is sine times cosine plus cosine times sine; the cosine of a sum is cosine times cosine minus sine times sine) build the shifted pair from $\sin(\omega\,\text{pos})$ and $\cos(\omega\,\text{pos})$, multiplied by $\cos(\omega k)$ and $\sin(\omega k)$. The new pair is the old pair times numbers that depend only on $k$. Learned position embeddings gave nearly identical results (Table 3 row E: 25.7 vs 25.8 BLEU).

$$
\begin{bmatrix}\sin(\omega(pos+k))\\ \cos(\omega(pos+k))\end{bmatrix}=\begin{bmatrix}\cos\omega k & \sin\omega k\\ -\sin\omega k & \cos\omega k\end{bmatrix}\begin{bmatrix}\sin(\omega\,pos)\\ \cos(\omega\,pos)\end{bmatrix}
$$
*Shifting by k positions multiplies every sine and cosine pair by a fixed 2 by 2 rotation matrix that depends on k but not on pos, so PE of pos plus k is a linear function of PE of pos.*

Besides attention, each layer has two more pieces. The first is a **position-wise feed-forward network (FFN)**, applied to each position separately: $\text{FFN}(x)=\max(0,\,xW_1+b_1)W_2+b_2$, with inner width $d_{ff} = 2048$ (ff for feed-forward). Taking the max with 0 is the ReLU, so it is two linear maps with a ReLU between them. Attention mixes information *across* positions; the FFN transforms each position on its own.

The second is a **residual connection** plus **layer normalization** around every sub-layer. The residual connection, taken from He et al.'s ResNets for image recognition, adds the sub-layer's input back to its output. Layer normalization (LayerNorm) rescales each position's vector using its own mean and variance. In the original paper the output is $\text{LayerNorm}(x + \text{Sublayer}(x))$, a pair the paper's diagram calls **add & norm**. Lesson 7 pushes real numbers through both and shows what each one does.

**Animation: The original encoder-decoder Transformer**
1. Encoder layer: self-attention, then add & norm, then the FFN, then add & norm. N = 6 identical layers (separate weights) are stacked, all of width 512.
2. The final encoder layer's output z is computed once per source sentence and reused by every decoder layer.
3. Decoder layer, sub-layer 1: masked self-attention over the target tokens so far (each sub-layer also has add & norm, omitted here for space).
4. Sub-layer 2: cross-attention. Queries come from the decoder, keys and values from z.
5. Sub-layer 3: FFN. After 6 decoder layers a linear layer plus softmax gives a probability for every vocabulary token. The paper shares this linear layer's weights with the embedding matrices.

Where do the parameters live? With $d_{\text{model}} = 512$, one attention sub-layer has $4 \times 512^2$ weights plus biases = 1,050,624. One FFN has $2 \times 512 \times 2048$ weights plus biases = 2,099,712. So about **two-thirds** of an encoder layer's parameters are in the FFN, not in attention. The paper reports 65 million parameters for the whole base model, which also multiplies its embeddings by $\sqrt{d_{\text{model}}}$ and shares one matrix between the input embeddings and the output projection.

> **warn:** "Attention is all you need" does not mean attention is all there is. Without the FFN, residual connections, normalization and positional encodings, a stack of attention layers loses most of its parameters, its sense of order, and its trainability.

> **key:** A Transformer layer = attention (mix across positions) + FFN (transform each position), each wrapped in a residual connection and LayerNorm, with positional information added once at the input.

**Quiz:** You remove the positional encodings from a trained encoder and feed it "dog bites man" and "man bites dog". What happens to the encoder output for the token "man"?
A. It is identical in both sentences
B. It differs, because attention weights depend on which tokens are nearby
C. It differs, because the FFN processes positions in order
D. It becomes all zeros

*Answer:* A. It is identical in both sentences. Without positional information, self-attention and the position-wise FFN are permutation equivariant. Both sentences contain the same three tokens, so "man" gets the same output in each. That is why order must be injected explicitly.

**Quiz:** Which sub-layer holds the most parameters in one base-model encoder layer?
A. Multi-head self-attention, because it has 8 heads
B. LayerNorm, because it has a gain and bias per dimension
C. The position-wise feed-forward network, about twice as many as attention
D. They are equal by design

*Answer:* C. The position-wise feed-forward network, about twice as many as attention. Attention: 4 x 512^2, about 1.05 million. FFN: 2 x 512 x 2048, about 2.10 million. LayerNorm has only 2 x 512 = 1,024 per instance. Heads split the attention width; they do not add parameters.

## Lesson 6: Relative positions: from sinusoids to RoPE and ALiBi

In "the cat sat" and "yesterday the cat sat", the and cat are still neighbours, though both moved one slot. For most of what a word needs, the **offset** between two words matters more than where they sit. Sinusoidal encodings are **absolute**: each slot gets a fixed vector, added to the embedding before attention, and the model must learn to recover offsets from it.

A **relative** scheme builds the offset into the attention score itself. Write $m$ for the query's position and $n$ for the key's; we want the score to depend on the two vectors and on $m - n$, not on $m$ and $n$ separately.

**Predict:** Take a 2-D query q = (1, 2) and key k = (2, 1), and add the 2-D sinusoidal encoding (sin pos, cos pos) straight to each. Do the position pairs (2, 0), (5, 3) and (10, 8), all two apart, get the same score?

*Answer:* No: **6.99, 0.11 and 2.36** (our script). With an additive absolute encoding the score depends on where the pair sits, not only on how far apart it is. Simplified: the real model adds the encoding to $x$ before $W^Q$ and $W^K$, which mixes it further, but the conclusion is the same.

The first relative scheme for the Transformer came from Shaw, Uszkoreit and Vaswani (2018). They learn one vector per offset and add it to the key inside the score: $e_{ij} = x_iW^Q(x_jW^K + a^K_{ij})^{\top}/\sqrt{d_z}$ ($d_z$ is their name for the head size $d_k$), where $a^K_{ij} = w^K_{\text{clip}(j-i,\,k)}$ (a second set does the same for values). **Clipping** at distance $k$ means every offset beyond $k$ shares one vector, so there are only $2k+1$ of them; the authors argue this also lets the model handle lengths unseen in training.

On WMT 2014 English-German, replacing sinusoids with this gave +0.3 BLEU for the base model and +1.3 for the big one, and adding sinusoids back on top gave no further gain.

**Animation: Shaw et al. Table 2: dev BLEU vs clipping distance k**
1. Base model with no absolute positions, English-German dev set. k = 0 leaves the model with no order information at all: 12.5 BLEU.
2. From k = 2 on, BLEU barely moves (25.8 to 25.9). The authors suggest stacked layers may pass position information beyond the clipping distance.

**RoPE** (rotary position embedding; Su et al., RoFormer) goes back to the rotation matrix of Lesson 5. Instead of adding a position vector, it rotates the query and key themselves. Split each vector into pairs of numbers. Rotate pair $i$ of the query at position $m$ by the angle $m\theta_i$, and pair $i$ of the key at position $n$ by $n\theta_i$.

A rotation keeps lengths. Rotating one vector by $m\theta$ and the other by $n\theta$ changes their dot product only through the difference of the angles, $(n-m)\theta$. So the score depends on the content and the offset, and the absolute positions cancel.

$$
q_m^{\top}k_n=(R_{m\theta}W^q x_m)^{\top}(R_{n\theta}W^k x_n)=x_m^{\top}W^{q\top}R_{(n-m)\theta}\,W^k x_n,\qquad R_a=\begin{bmatrix}\cos a&-\sin a\\ \sin a&\cos a\end{bmatrix}
$$
*Equation 16 of RoFormer, for one pair. R_a rotates by angle a. R for m theta, transposed, times R for n theta is R for (n minus m) theta: only the offset survives.*

**Animation: Scores for q = (1, 2), k = (2, 1) at five position pairs**
1. RoPE with theta = 1: pairs (2,0), (5,3) and (10,8) all score -4.39, because each has offset m - n = 2. (3,5) has offset -2 and scores 1.06; (0,0) is the plain dot product, 4.
2. Same pairs with the sinusoid added to q and k instead (the predict above): 6.99, 0.11, 2.36, 2.48, 8.00. Equal offsets no longer give equal scores.

Our worked pair used one frequency, $\theta = 1$. A real head of size $d$ has $d/2$ pairs, each with its own frequency, and RoFormer uses the same geometric schedule as the sinusoidal encoding:

$$
\theta_i = 10000^{-2(i-1)/d},\qquad i = 1, 2, \dots, d/2
$$
*RoFormer's frequencies. For d = 8 they are 1, 0.1, 0.01 and 0.001: one fast pair, then pairs that turn 10, 100 and 1000 times more slowly.*

**Animation: RoPE score for q = (1, 2), k = (2, 1) vs offset**
1. For this q and k the score is 4 cos(theta x) minus 3 sin(theta x). With theta = 1 it repeats every 2 pi, about 6.3 positions, so offsets 0 and 6 score almost alike (4.00 and 4.68) and this pair alone cannot pin down the offset.
2. theta = 0.1: one full turn takes about 63 positions, so this pair separates offsets across a whole sentence.
3. theta = 0.01: almost flat over 50 positions. Slow pairs tell apart offsets in the hundreds or thousands; fast pairs resolve neighbours. Together they pin down the offset.

Three details matter in practice. RoPE is applied inside every attention layer, to queries and keys only: values are not rotated, so position never flows into the values. Nothing is added to the input embeddings. And RoFormer proves that with this schedule the score has **long-term decay**: its upper bound shrinks as the distance between the tokens grows.

**ALiBi** (Attention with Linear Biases; Press, Smith and Lewis, 2021) is simpler still. It adds no position vector anywhere. After the query-key dot product it adds a fixed penalty proportional to distance: query $i$ and key $j$ get $-m\,(i-j)$. (Here $m$ is the paper's name for the slope, not the query position $m$ used for RoPE above.) The slope $m$ differs per head and is set before training, not learned. For 8 heads the slopes are $1/2, 1/4, \dots, 1/256$, a geometric sequence; steep heads look mostly at recent tokens, shallow heads see far back.

$$
\operatorname{softmax}\!\left(q_i K^{\top} + m\cdot[-(i-1),\,\dots,\,-2,\,-1,\,0]\right),\qquad m=\tfrac12:\ \begin{bmatrix}0&&&\\-0.5&0&&\\-1&-0.5&0&\\-1.5&-1&-0.5&0\end{bmatrix}
$$
*ALiBi for a causal language model (from the paper, Section 3). Right: the bias added to a 4 by 4 score matrix for the head with slope 1/2. Blank cells are future keys, masked as usual.*

**Animation: ALiBi on the toy causal attention**
1. The causally masked weights from Lesson 3 (no position information). down splits its weight between the and sat, 0.38 each.
2. Add the slope-1/2 bias to the scaled scores, then softmax. down now prefers recent keys: sat 0.44, itself 0.36, the only 0.16.
3. A steep slope of 2 (steeper than any head in the paper, to exaggerate): each row collapses onto itself and its neighbour. A slope of 1/256 would leave the weights unchanged to 2 decimals.

The paper's headline: a 1.3 billion parameter model trained on 1024-token inputs with ALiBi, tested on 2048 tokens, matches the perplexity of a sinusoidal model trained on 2048 tokens, while training 11% faster and using 11% less memory. Hence the title, *Train Short, Test Long*. Its Figure 1 also shows that rotary models extrapolate better than sinusoidal ones but still degrade as inputs grow past the training length.

**Animation: EleutherAI: three position methods in GPT-NeoX**
1. Validation perplexity (lower is better) on OpenWebText2, a web-text dataset, after 55k steps, using GPT-NeoX, EleutherAI's open-source training code. T5 bias (from Google's T5 model) adds a learned bias per distance bucket. Rotary is best: 15.78 vs 16.59.
2. The same runs as loss (cross-entropy per token): 2.809, 2.801, 2.759. Perplexity is e to the power of this loss.

What models use: the source code of GPT-2 (OpenAI's 2019 decoder-only language model) keeps a learned absolute table `wpe`, one vector per position up to the context length `n_ctx`, added to the token embedding. LLaMA (Meta's 2023 family of openly released language models; Touvron et al.) removes absolute embeddings and adds RoPE at each layer, as GPT-NeoX did before it. RoPE is relative, but not automatically safe beyond the training length: offsets larger than any seen in training give rotation angles the model never learned. Later long-context methods that rescale RoPE pick up there.

> **key:** Relative schemes put the offset m - n into the score itself. RoPE rotates queries and keys so their dot product depends only on content and offset; ALiBi subtracts a fixed per-head penalty proportional to distance. Neither adds anything to the input embeddings.

**Quiz:** A model uses RoPE. A query at position 100 and a key at position 97 have score 2.3. The same query and key vectors are placed at positions 1003 and 1000. What is the score?
A. Lower, because RoPE scores decay with absolute position
B. 2.3, because only the offset (3) enters the score
C. Unpredictable, because angles like 1003 theta wrap around many times
D. Higher, because later positions get larger rotations

*Answer:* B. 2.3, because only the offset (3) enters the score. The rotations by 1003 theta and 1000 theta cancel down to a rotation by the offset, exactly as for 100 and 97, so the score is identical. Wrapping is harmless here because only the difference of angles enters. Long-term decay is about the distance between the two tokens, not about where they sit.

**Quiz:** An ALiBi model has a head with slope 1/2 and a head with slope 1/256. Which one can still give a key 20 tokens back a weight comparable to the current token?
A. The slope-1/2 head, because steeper slopes reach further
B. Both equally, because the bias is the same for every head
C. Neither, because ALiBi masks keys more than 16 tokens back
D. The slope-1/256 head: its penalty at distance 20 is only about -0.08, against -10 for the other

*Answer:* D. The slope-1/256 head: its penalty at distance 20 is only about -0.08, against -10 for the other. The penalty is slope times distance: 20 x 1/2 = 10 subtracted from the score, which shrinks that key's weight by a factor of e to the 10th (about 22,000), versus 20/256 = 0.078 for the shallow head. ALiBi biases scores; it does not mask distant keys.

## Lesson 7: One layer end to end, in numbers and in code, and how it decodes

Lesson 5 named the parts of a layer. Now push one token through all of them. Take down from the toy: its embedding is $x = (1, 0, 0)$, and Lesson 4's two-head attention returned $a = (2.76, 2.72, 1.11)$ for it. The toy has $d_{\text{model}} = 3$ and an FFN of inner width $d_{ff} = 6$ (the paper uses $d_{ff} = 4\,d_{\text{model}}$; twice keeps the numbers few), and leaves positional encoding out to keep the arithmetic short.

The layer is post-LN, as in the paper: add the residual, normalize, run the FFN, add the residual again, normalize again. LayerNorm, from Ba, Kiros and Hinton (2016), works on one position's vector at a time:

$$
\mu=\frac1d\sum_{i=1}^{d}v_i,\qquad \sigma^2=\frac1d\sum_{i=1}^{d}(v_i-\mu)^2,\qquad \text{LN}(v)_i=\gamma_i\,\frac{v_i-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta_i
$$
*Mean and variance over the d numbers of one position. gamma (gain) and beta (bias) are learned per feature; PyTorch's nn.LayerNorm starts them at 1 and 0 and uses epsilon = 1e-5 inside the square root, which only guards against dividing by zero.*

$$
W_1=\begin{bmatrix}1&-1&0&1&-1&0\\0&1&-1&1&0&1\\-1&0&1&0&1&-1\end{bmatrix},\; b_1=(0,\,0.5,\,0,\,0,\,0.5,\,0),\qquad W_2=\tfrac12\begin{bmatrix}1&0&0\\0&1&0\\0&0&1\\-1&0&1\\0&1&-1\\1&-1&0\end{bmatrix},\; b_2=0
$$
*The toy FFN, max(0, x W_1 + b_1) W_2 + b_2: 3 inputs to 6 hidden units to 3 outputs. LN1 keeps its initial gain 1 and bias 0; LN2 has gain (1.5, 1, 0.5) and bias (0, 0.1, -0.1), standing in for learned values.*

**Animation: Token down through one post-LN encoder layer**
1. Sub-layer 1. Input x is down's embedding; the sub-layer is the two-head attention from Lesson 4, giving a.
2. Residual add: x + a = (3.76, 2.72, 1.11). The attention output is a change added on top of x, not a replacement for it.
3. LN1: mean 2.53, variance 1.19, square root 1.09. Subtract, divide: (1.13, 0.17, -1.30), mean 0 and variance 1. With gain 1 and bias 0 that is the output.
4. Sub-layer 2. LN1's output is the new input; the FFN maps it to (1.30, -0.74, 0.65). The next figure shows how.
5. Residual add again: (2.43, -0.56, -0.65). Its mean is 0.41 and variance 2.05, so its scale has drifted from LN1's output.
6. LN2 normalizes to (1.41, -0.68, -0.74), then applies gain (1.5, 1, 0.5) and bias (0, 0.1, -0.1): (2.12, -0.58, -0.47). This vector is the layer's output for down.

**Animation: Inside the FFN: six hidden units for token down**
1. First linear map: LN1's output (1.13, 0.17, -1.30) times W_1 plus b_1 gives these six numbers.
2. ReLU sets every negative number to 0. Units 2, 3 and 5 switch off for this token; a different token would switch off a different set.
3. Only units 1, 4 and 6 reach W_2: 0.5 x (2.43 - 1.30 + 1.47, -1.47, 1.30) = (1.30, -0.74, 0.65), the FFN output.

What did each piece do? The **residual** kept $x$ inside the sum, so a sub-layer only adds a change. It also helps the backward pass: the derivative of $x + F(x)$ with respect to $x$ is the identity plus the derivative of $F$, so a gradient always has a route that skips $F$. Lesson 8 shows what a LayerNorm placed on that route does.

**LayerNorm** threw away the vector's overall level and size: the outputs of LN1 and LN2 have mean 0 and variance 1 before the gain and bias, whatever the sum looked like. The **FFN** acted on down alone and used only half its hidden units for it.

**Predict:** Double every number of x + a, to (7.52, 5.44, 2.22), before LN1. What does LN1 output now?

*Answer:* Exactly the same, **(1.13, 0.17, -1.30)**. Doubling doubles both the mean and the standard deviation, and LayerNorm divides one by the other. Adding a constant to every number would not change it either. That is what "keeps the scale steady" means: the next sub-layer sees inputs of a fixed size, however large the residual sum grows. (epsilon makes a difference only when the variance is near zero.)

```
import torch, torch.nn as nn

def attention(q, k, v, mask=None):              # q: (B,h,n,dk)  k,v: (B,h,m,dk)
    s = q @ k.transpose(-2, -1) / q.size(-1) ** 0.5   # scores (B,h,n,m)
    if mask is not None:
        s = s.masked_fill(~mask, float("-inf"))      # False = not allowed
    return s.softmax(-1) @ v                       # (B,h,n,dk)

class MultiHeadAttention(nn.Module):
    def __init__(self, d, h):
        super().__init__()
        self.h = h
        self.wq, self.wk, self.wv, self.wo = (nn.Linear(d, d) for _ in range(4))

    def forward(self, x, mem, mask=None):          # x: (B,n,d)  mem: (B,m,d)
        B, n, d = x.shape
        split = lambda t: t.view(B, -1, self.h, d // self.h).transpose(1, 2)
        a = attention(split(self.wq(x)), split(self.wk(mem)), split(self.wv(mem)), mask)
        return self.wo(a.transpose(1, 2).reshape(B, n, d))   # concat heads, then W^O

class FFN(nn.Module):
    def __init__(self, d, d_ff):
        super().__init__()
        self.net = nn.Sequential(nn.Linear(d, d_ff), nn.ReLU(), nn.Linear(d_ff, d))

    def forward(self, x):
        return self.net(x)
```
*Part 1 of a minimal Transformer in PyTorch, modelled on the Annotated Transformer: scaled dot-product attention with an optional mask, multi-head attention (one d by d linear map per projection, viewed as h heads of d/h), and the position-wise FFN. Shapes in comments; dropout left out.*

```
class EncoderLayer(nn.Module):                     # post-LN, as in the 2017 paper
    def __init__(self, d, h, d_ff):
        super().__init__()
        self.att, self.ffn = MultiHeadAttention(d, h), FFN(d, d_ff)
        self.ln1, self.ln2 = nn.LayerNorm(d), nn.LayerNorm(d)

    def forward(self, x):
        x = self.ln1(x + self.att(x, x))           # self-attention, no mask
        return self.ln2(x + self.ffn(x))

class DecoderLayer(nn.Module):
    def __init__(self, d, h, d_ff):
        super().__init__()
        self.self_att, self.cross = MultiHeadAttention(d, h), MultiHeadAttention(d, h)
        self.ffn = FFN(d, d_ff)
        self.ln = nn.ModuleList(nn.LayerNorm(d) for _ in range(3))

    def forward(self, y, z, causal):               # y: target so far, z: encoder output
        y = self.ln[0](y + self.self_att(y, y, causal))
        y = self.ln[1](y + self.cross(y, z))       # queries from y, keys/values from z
        return self.ln[2](y + self.ffn(y))

torch.manual_seed(0)
src, tgt = torch.randn(2, 7, 512), torch.randn(2, 5, 512)   # batch 2, 7 and 5 tokens
causal = torch.tril(torch.ones(5, 5, dtype=torch.bool))
enc, dec = EncoderLayer(512, 8, 2048), DecoderLayer(512, 8, 2048)
z = enc(src)
out = dec(tgt, z, causal)
print(z.shape, out.shape)
tgt2 = tgt.clone(); tgt2[:, 4] += 1.0                     # change only the last target token
print((dec(tgt2, z, causal) - out).abs().amax(dim=(0, 2)))  # max change per position
```
*Part 2: post-LN encoder and decoder layers, and a shape test. Real output (torch 2.15, CPU): torch.Size([2, 7, 512]) torch.Size([2, 5, 512]), then tensor([0.0000, 0.0000, 0.0000, 0.0000, 0.2867], grad_fn=<AmaxBackward0>): editing the last target token changes only the last output, so masking works.*

Training feeds the whole shifted target at once (teacher forcing, Lesson 3). At inference there is no target. The encoder runs **once** over the source and its output $z$ is kept. The decoder then runs step by step: start from the start token, compute probabilities for the next token, pick one, append it, and run the decoder again on the longer prefix, with cross-attention reading the same $z$ at every step. This is **autoregressive** decoding: each output becomes part of the next input.

Decoding stops at an end-of-sentence token or a length limit. The paper sets the maximum output length to input length + 50 and terminates early when possible. In practice the decoder does not recompute the prefix each step: it caches every layer's keys and values (the KV cache) and runs only the newest token.

**Animation: Encode once, then decode one token per step**
1. Simplified: one time unit per stack pass. The encoder reads the whole source ("a cat") in parallel, once, and keeps its output z.
2. Step 1: the decoder sees only the start token and cross-attends to z. It outputs probabilities; the decoder picks eine (how is the next figure: greedy would have picked die).
3. Step 2: the decoder runs again on start + eine, reading the same z. It picks Katze.
4. Step 3 picks the end token and decoding stops. The encoder never ran again; the decoder ran once per output token, each pass on a longer prefix.

How is each token picked? **Greedy decoding** takes the most probable token at every step, which can lock in a bad start. **Beam search** keeps the $B$ most probable partial outputs (the **beam**) at every step, extends each by every token, and keeps the best $B$ of the results. The figure uses made-up probabilities a decoder might give for the source "a cat", with $B = 2$; sequence probabilities are products of the step probabilities (our script).

**Animation: Greedy vs beam search (B = 2) on toy probabilities**
1. Step 1: the decoder gives die 0.5, eine 0.4 (and the end token 0.1).
2. Greedy takes die, the best first word, then Katze (0.4), then end (0.9): die Katze, probability 0.18. Wrong article for "a cat".
3. Beam search with B = 2 keeps both die and eine, then scores all their extensions. eine Katze (0.34) beats every die continuation even though eine started lower.
4. The two kept beams finish: eine Katze end 0.306 beats die Katze end 0.18. Beam search found the more probable sentence that greedy missed.

$$
s(Y,X)=\frac{\log P(Y\mid X)}{lp(Y)},\qquad lp(Y)=\frac{(5+|Y|)^{\alpha}}{(5+1)^{\alpha}}
$$
*Length normalization from Wu et al. (2016), the source the paper cites for alpha. Every token adds a negative log-probability, so raw beam search favours short outputs; dividing by lp, which grows with the length |Y|, offsets that. (Wu et al.'s full score also adds a coverage penalty.)*

The paper's settings: beam size 4 and length penalty $\alpha = 0.6$, chosen on the development set, with the length limit above. With $\alpha = 0.6$, $lp$ is 1.10 for a 2-token output, 1.19 for 3 tokens and 1.59 for 8. In the figure the long output already wins on raw probability: eine Katze end has $\ln 0.306 = -1.18$, the short die end (die, then the end token at 0.25, not drawn) has $\ln 0.125 = -2.08$, and dividing by $lp$ does not change the winner ($-1.00$ vs $-1.90$). The penalty matters when the short output is more probable: a 2-token output at 0.30 beats an 8-token one at 0.20 on raw log-probability ($-1.20$ vs $-1.61$), but after dividing by $lp$ the long one wins ($-1.01$ vs $-1.10$).

One more trick: the base model used for testing is not the final checkpoint but the average of the weights of the last 5 checkpoints, written 10 minutes apart; the big model averages the last 20. The averaged weights form one ordinary model, so decoding costs nothing extra.

> **warn:** Teacher forcing is a training trick. At inference the decoder only ever sees its own earlier outputs, mistakes included, and the encoder output is computed once per source sentence, not once per step.

> **key:** One layer: attention adds a cross-position change, add & norm, the FFN adds a per-position change, add & norm. At inference the encoder runs once and the decoder runs once per output token, with beam search choosing among the most probable partial outputs.

**Quiz:** A position's sum x + Sublayer(x) is (2, 4, 6). What does LayerNorm output with gain 1, bias 0 and a negligible epsilon?
A. (2, 4, 6) divided by its length: about (0.27, 0.53, 0.80)
B. (-2, 0, 2), the vector minus its mean
C. About (-1.22, 0, 1.22): subtract the mean 4, divide by the standard deviation 1.63
D. (0, 0.5, 1), rescaled to the range 0 to 1

*Answer:* C. About (-1.22, 0, 1.22): subtract the mean 4, divide by the standard deviation 1.63. The mean is 4 and the variance is (4 + 0 + 4)/3 = 8/3, so the standard deviation is 1.63. (2 - 4)/1.63 = -1.22, and so on. LayerNorm centers and scales by the standard deviation; dividing by the length is a different normalization, and subtracting the mean alone leaves the scale untouched.

**Quiz:** Which statement about beam search with beam size B = 1 is correct?
A. It is the same as greedy decoding: only the single best partial output is kept each step
B. It explores every possible sentence, so it always finds the most probable one
C. It needs teacher forcing at inference
D. It is the paper's setting for the base model

*Answer:* A. It is the same as greedy decoding: only the single best partial output is kept each step. Keeping one hypothesis and extending it by its most probable token is exactly greedy decoding. No practical beam search explores every sentence; the paper used B = 4. Teacher forcing applies only to training.

**Quiz:** An encoder-decoder translates a 12-token sentence into 15 tokens with greedy decoding (plus one end token). How many times does the encoder stack run?
A. 16 times, once per decoder step
B. Once; every decoder step cross-attends to the same stored encoder output
C. 12 times, once per source token
D. 28 times, once per source and per target token

*Answer:* B. Once; every decoder step cross-attends to the same stored encoder output. The source does not change while decoding, so the encoder runs once and its output z is reused by cross-attention at every step. The decoder runs once per generated token (16 here).

## Lesson 8: Training recipe, quadratic cost and what changed since 2017

The paper trained on WMT 2014 English-German, the translation benchmark of the 2014 Workshop on Statistical Machine Translation (about 4.5 million sentence pairs). Sentences were split with **byte-pair encoding**: start from single characters and repeatedly merge the most frequent adjacent pair of symbols into a new token, until the vocabulary, shared by source and target, has about 37,000 tokens. Training used one machine with 8 NVIDIA P100 GPUs. The base model ran 100,000 steps in about 12 hours; the big model ($d_{\text{model}} = 1024$, 16 heads, 213 million parameters) ran 300,000 steps in 3.5 days and reached **28.4 BLEU** on English-German, more than 2 BLEU above previous results including ensembles (several separately trained models whose predictions are averaged).

The optimizer is **Adam** (adaptive moment estimation, Kingma and Ba) with $\beta_1 = 0.9$, $\beta_2 = 0.98$, $\epsilon = 10^{-9}$. For every weight it keeps two running averages, updated each step from the gradient $g$: $m_t = \beta_1 m_{t-1} + (1-\beta_1) g_t$ for the gradient and $v_t = \beta_2 v_{t-1} + (1-\beta_2) g_t^2$ for its square. It then moves the weight by the learning rate times $m/(\sqrt{v}+\epsilon)$, after a correction for both averages starting at zero. An average with decay $\beta$ remembers roughly the last $1/(1-\beta)$ steps, so $\beta_1 = 0.9$ averages about 10 gradients and $\beta_2 = 0.98$ about 50 squared gradients. Dividing by $\sqrt{v}$ gives each weight its own step size; $\epsilon$ only keeps that division away from zero.

Two regularizers fight overfitting. **Dropout** 0.1 (0.3 for the big English-German model): during training each value of every sub-layer output, and of the embedding plus positional encoding sums, is set to zero with probability 0.1, so the network cannot rely on any single value; at inference nothing is dropped. **Label smoothing** 0.1 (Szegedy et al.): instead of a target of probability 1 on the correct token, the target puts 0.9 on it and spreads the remaining 0.1 evenly over the whole vocabulary, so the model is never pushed toward total confidence. The paper notes this hurts perplexity, as the model learns to be more unsure, but improves accuracy and BLEU.

Last, a warmup learning-rate schedule:

$$
\text{lrate}=d_{\text{model}}^{-0.5}\cdot\min\!\left(\text{step}^{-0.5},\ \text{step}\cdot\text{warmup}^{-1.5}\right),\qquad \text{warmup}=4000
$$
*The rate is d_model to the minus one half times the smaller of two terms: a straight line rising with the step for the first warmup steps, then a curve that decays with the inverse square root of the step number.*

The two terms are equal when $\text{step} \cdot \text{warmup}^{-1.5} = \text{step}^{-0.5}$, which is at $\text{step} = \text{warmup}$. So the peak rate is $d_{\text{model}}^{-0.5}$ times $\text{warmup}^{-0.5}$, which is one over the square root of 512 times 4000: about 0.0007. Starting from a tiny rate keeps the first updates small while the network and Adam's averages are still unsettled; the end of this lesson shows why the paper's layout in particular needs it.

**Animation: The warmup schedule from the paper (d_model = 512)**
1. With warmup = 4000 the rate climbs linearly to a peak of 0.70e-3 at step 4000, then decays; by step 100,000 it is 0.14e-3.
2. Shorter warmup (1000 steps) gives a higher, earlier peak of 1.40e-3. The peak equals d_model^-0.5 x warmup^-0.5.
3. Longer warmup (10000) peaks lower, at 0.44e-3. After warmup all settings follow the same inverse square root curve.

Now the cost. Count multiply-adds for $n$ tokens of width $d$ in one layer. The score matrix $QK^\top$ multiplies an n-by-d matrix by a d-by-n one, $n^2 d$, and multiplying the n-by-n weights by the n-by-d values is another $n^2 d$; both grow **quadratically** with sequence length $n$. Each of the four projections ($W^Q, W^K, W^V, W^O$) multiplies the n-by-d input by a d-by-d matrix, $nd^2$ each, so $4nd^2$ in total; the FFN multiplies by a d-by-$d_{ff}$ matrix and back, $2nd\,d_{ff}$, which is $8nd^2$ when $d_{ff} = 4d$. These grow only linearly in $n$. The $n \times n$ weight matrix also has to be computed per head; a naive implementation stores it, but fused kernels such as FlashAttention work in tiles and never store it whole, so memory grows linearly in $n$ while the work stays quadratic.

**Predict:** For d = 512 and d_ff = 2048, at what sequence length does the quadratic attention part (2n^2 d) start to cost more than the projections plus FFN (12nd^2)?

*Answer:* Set $2n^2 d = 12 n d^2$, so $n = 6d = 3072$ tokens, where both cost about 9.7 billion multiply-adds per layer. At $n = 512$ the quadratic part is only 14% of the layer's matmul work; at $n = 32{,}768$ it is 91%. For sentence-length inputs the FFN dominates; for long contexts attention does.

**Animation: Per-layer matmul cost vs sequence length (simplified)**
1. Simplified model: counts only matrix-multiply work in one layer, with d_ff = 4d; softmax, LayerNorm and memory traffic are ignored. At d = 512 the lines cross at n = 3072.
2. Wider models push the crossover out: at d = 2048 it is at n = 12,288. The quadratic term still wins eventually, which is why long-context work focuses on attention.

Two changes since 2017 are worth knowing. The first is **where the LayerNorm goes.** The paper is *post-LN* (LN for LayerNorm): normalize after adding the residual. Xiong et al. (2020) showed that post-LN has large gradients near the output at initialization, which is why the warmup stage matters, and that *pre-LN* (normalize the sub-layer input, keep the residual path clean) trains well even without warmup. Jurafsky and Martin's textbook calls pre-norm the most common architecture today.

**Animation: Post-LN (2017 paper) vs pre-LN residual block**
1. Post-LN, as in the paper: LayerNorm(x + Sublayer(x)). The normalization sits on the main path, so every layer's output passes through it.
2. Pre-LN: x + Sublayer(LayerNorm(x)). LayerNorm moves to the sub-layer's input, leaving an un-normalized residual path from bottom to top (a final LayerNorm is added after the last layer).
3. The residual edge now carries x straight to the output. Xiong et al. found this keeps gradients well-behaved at initialization, so warmup becomes much less critical (large models still use a short one).

Why does the placement matter? Follow a gradient down the stack. In pre-LN each layer computes $x_{l+1} = x_l + F(\text{LN}(x_l))$, so $\partial x_{l+1}/\partial x_l = I + \partial F(\text{LN}(x_l))/\partial x_l$. The identity term $I$ is a clean path: the gradient reaches every layer without passing through any LayerNorm.

In post-LN, $x_{l+1} = \text{LN}(x_l + F(x_l))$, so $\partial x_{l+1}/\partial x_l = J_{\text{LN}}\,(I + \partial F/\partial x_l)$, where $J_{\text{LN}}$ is the LayerNorm's Jacobian. Every route down passes through every LayerNorm, and Xiong et al. (Lemma 3) show $J_{\text{LN}}$ has size at most of order $\sqrt{d}/\lVert v\rVert$ for an input $v$: it shrinks gradients when its input is much longer than $\sqrt d$. That sounds bad for post-LN, but the next paragraph shows the problem is the opposite one: near the output, post-LN gradients are too large.

So the lengths of the hidden vectors decide the gradients. Post-LN renormalizes after every layer, so its hidden vectors keep length about $\sqrt d$ at every depth. Pre-LN keeps adding to the residual path, so its vectors grow: Xiong et al. show the expected squared length grows linearly with the layer index (Lemma 2). The final LayerNorm of a pre-LN model then divides the gradient by a length that grows like $\sqrt L$.

Their Theorem 1: at initialization the gradient of the last FFN layer is bounded by $O(d\sqrt{\ln d})$ for post-LN, independent of the depth $L$, and by $O(d\sqrt{\ln d / L})$ for pre-LN. Post-LN's last layers get gradients about $\sqrt L$ times larger, and Xiong et al. hypothesize this is why a large learning rate without warmup makes post-LN training unstable.

**Animation: Simulated at initialization: post-LN vs pre-LN**
1. Simplified simulation (our script below, 12 layers, d = 128, random weights): mean length of each layer's output. Post-LN stays at 11.3, the square root of 128.
2. Pre-LN: the residual path keeps adding, so the length grows from 13.1 to 40.0 by layer 12, within Xiong et al.'s Lemma 2 range for that depth (about 30 to 49).

**Animation: Gradient norm of the last FFN weight vs depth L**
1. Same simplified simulation, averaged over 8 random initializations. Post-LN: about 0.23 to 0.24 at every depth, as Theorem 1 predicts.
2. Pre-LN: 0.121, 0.078, 0.051, 0.037. Post-LN's last layer gets 1.9, 3.0, 4.6 and 6.7 times more gradient, close to the square root of L (2.4, 3.5, 4.9, 6.9).

```
import torch, torch.nn as nn
d, n, V = 128, 16, 1000
class Block(nn.Module):
    def __init__(self, pre):
        super().__init__()
        self.pre, self.v = pre, nn.Linear(d, d)
        self.f1, self.f2 = nn.Linear(d, 4 * d), nn.Linear(4 * d, d)
        self.n1, self.n2 = nn.LayerNorm(d), nn.LayerNorm(d)
        for m in (self.v, self.f1, self.f2):
            nn.init.xavier_normal_(m.weight); nn.init.zeros_(m.bias)
    def att(self, x):  # uniform attention
        return self.v(x).mean(1, keepdim=True).expand_as(x)
    def ffn(self, x):
        return self.f2(torch.relu(self.f1(x)))
    def forward(self, x):
        if self.pre:
            x = x + self.att(self.n1(x)); return x + self.ffn(self.n2(x))
        x = self.n1(x + self.att(x))
        return self.n2(x + self.ffn(x))
def run(pre, L, seed):
    torch.manual_seed(seed)
    blocks = nn.ModuleList(Block(pre) for _ in range(L))
    fin, head = nn.LayerNorm(d), nn.Linear(d, V)
    tok, h = torch.randint(0, V, (32, n)), torch.randn(32, n, d)
    lengths = []
    for b in blocks:
        h = b(h); lengths.append(h.norm(dim=-1).mean().item())
    if pre: h = fin(h)
    nn.functional.cross_entropy(head(h).reshape(-1, V), tok.reshape(-1)).backward()
    return blocks[-1].f2.weight.grad.norm().item(), lengths
for L in (6, 12, 24, 48):
    g = [sum(run(pre, L, s)[0] for s in range(8)) / 8 for pre in (False, True)]
    print(f"L={L}: post-LN {g[0]:.3f}  pre-LN {g[1]:.3f}  ratio {g[0] / g[1]:.1f}")
for pre in (False, True):
    print("pre " if pre else "post", [round(v, 1) for v in run(pre, 12, 0)[1]])
```
*The simulation behind both figures (PyTorch). Uniform attention follows Xiong et al.'s analysis, which sets W^Q = W^K = 0 at initialization. Simplified: random weights and tokens, one batch per initialization. It prints ratios 1.9, 3.0, 4.6, 6.7 and the two length lists.*

The second change is **which halves are kept.** Liu et al. (2018) introduced a **decoder-only** Transformer: drop the encoder and cross-attention, join input and output into one sequence with a separator token, and train it as a standard next-token language model (a model trained to predict each token from the ones before it). Encoder-only models with no causal mask are used for **masked language modeling**: hide some input tokens behind a mask token and train the model to predict them from the words on both sides, as BERT (Bidirectional Encoder Representations from Transformers, Devlin et al. 2018) does.

> **warn:** "Transformer" does not mean "GPT" (generative pre-trained transformer, OpenAI's line of decoder-only language models). The 2017 model is an encoder-decoder for translation. Decoder-only language models keep only its masked self-attention stack; encoder-only models keep only the unmasked encoder.

> **key:** Attention trades sequential steps for quadratic pairwise work. That is a great deal on GPUs for moderate n, and the reason long-context methods target the n x n score work (and, at inference, the key-value cache).

**Quiz:** A team switches a 24-layer post-LN Transformer to pre-LN. According to Xiong et al. (2020), what change to the training recipe becomes reasonable to try?
A. Removing or shortening the learning-rate warmup stage
B. Removing the causal mask
C. Dividing by d_k instead of its square root
D. Removing positional encodings

*Answer:* A. Removing or shortening the learning-rate warmup stage. Xiong et al. show that post-LN has large expected gradients near the output at initialization, which makes warmup necessary. With LayerNorm inside the residual branch (pre-LN) the gradients are well-behaved and they train without warmup at comparable quality.

**Quiz:** You increase the context length of a model from 4,096 to 16,384 tokens and keep d fixed. Roughly how does the score-matrix work per layer change?
A. It grows about 4 times, like the FFN
B. It grows about 16 times, while the FFN work grows about 4 times
C. It stays the same because heads run in parallel
D. It grows about 2 times

*Answer:* B. It grows about 16 times, while the FFN work grows about 4 times. Score work scales with n^2: (16384/4096)^2 = 16. The FFN and projections scale with n, so they grow 4 times. Parallel heads change wall-clock time, not the amount of work.

**Quiz:** Which statement about the paper's learning-rate schedule is correct?
A. It starts at its maximum and decays linearly to zero
B. It is constant at 1e-3 because Adam adapts the rate per parameter
C. It increases linearly for 4000 steps, then decays with the inverse square root of the step
D. It increases for the whole run

*Answer:* C. It increases linearly for 4000 steps, then decays with the inverse square root of the step. Equation 3 is the minimum of a linear ramp and an inverse square root curve; the two meet at step = warmup = 4000, where the rate peaks at about 0.70e-3 for d_model = 512.

## Sources

- [Vaswani et al. (2017), Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Bahdanau, Cho, Bengio (2014), Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)
- [Jurafsky and Martin, Speech and Language Processing (3rd ed. draft), chapter on Transformers](https://web.stanford.edu/~jurafsky/slp3/7.pdf)
- [The Annotated Transformer (Harvard NLP)](https://nlp.seas.harvard.edu/annotated-transformer/)
- [Xiong et al. (2020), On Layer Normalization in the Transformer Architecture](https://arxiv.org/abs/2002.04745)
- [Liu et al. (2018), Generating Wikipedia by Summarizing Long Sequences](https://arxiv.org/abs/1801.10198)
- [Ba, Kiros, Hinton (2016), Layer Normalization](https://arxiv.org/abs/1607.06450)
- [Dive into Deep Learning, Attention Mechanisms and Transformers](https://d2l.ai/chapter_attention-mechanisms-and-transformers/index.html)
- [Jay Alammar, The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Luong, Pham, Manning (2015), Effective Approaches to Attention-based Neural Machine Translation](https://arxiv.org/abs/1508.04025)
- [Voita et al. (2019), Analyzing Multi-Head Self-Attention: Specialized Heads Do the Heavy Lifting, the Rest Can Be Pruned](https://arxiv.org/abs/1905.09418)
- [Michel, Levy, Neubig (2019), Are Sixteen Heads Really Better than One?](https://arxiv.org/abs/1905.10650)
- [Shaw, Uszkoreit, Vaswani (2018), Self-Attention with Relative Position Representations](https://arxiv.org/abs/1803.02155)
- [Su et al. (2021), RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)
- [Press, Smith, Lewis (2021), Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation](https://arxiv.org/abs/2108.12409)
- [EleutherAI, Rotary Embeddings: A Relative Revolution](https://blog.eleuther.ai/rotary-embeddings/)
- [Touvron et al. (2023), LLaMA: Open and Efficient Foundation Language Models](https://arxiv.org/abs/2302.13971)
- [OpenAI GPT-2 source code, model.py](https://github.com/openai/gpt-2/blob/master/src/model.py)
- [Wu et al. (2016), Google's Neural Machine Translation System](https://arxiv.org/abs/1609.08144)
- [PyTorch documentation, torch.nn.LayerNorm](https://docs.pytorch.org/docs/stable/generated/torch.nn.LayerNorm.html)
