# Test-time training and learned memory: TTT layers and Titans

Make an RNN's hidden state a small model trained by gradient steps as it reads. Derive the delta rule, build a TTT layer, add Titans' memory, then compare its wirings and successors.

LLMs and training · Advanced · 8 lessons · about 130 minutes · https://devdump.katkode.com/courses/test-time-training-memory

Why it matters: TTT layers generalize the linear attention state update.

Prerequisites: [Linear attention and Gated DeltaNet](https://devdump.katkode.com/courses/linear-attention-gated-deltanet.md)

## What you will learn

- Explain how a TTT layer turns the update rule into one gradient step on a self-supervised key-value loss
- Derive the delta rule and linear attention as online versus batch gradient descent on the same loss
- Compute memory writes, retrieval errors and the effect of mini-batch size on a small example
- Implement a TTT-Linear layer, verify its dual form against the primal form and train it end to end
- Explain Titans' surprise, momentum and forget gate, and how they train in parallel with chunks and a scan
- Trace what each token can see under MAC, MAG, MAL and LaCT's apply-then-update chunks
- Compare successors (ATLAS's Omega rule, MesaNet's exact solve, Miras variants) and what replication found
- Weigh the costs of learned memory: wall-clock, stability, chunk size and when to keep attention

## Lesson 1: A hidden state that is itself a model you train while reading

From the prerequisite course you know two ways to carry context. Softmax attention keeps every key and value (the KV cache), so recall is exact but each new token costs time proportional to the context length. Linear attention and Gated DeltaNet compress the past into a fixed matrix state, so each token costs the same, but the state can only hold so much.

The TTT paper (Sun et al., 2024) shows what that limit looks like. Its long-context test set is Books3, a collection of full-length books from the Pile dataset. Recall that perplexity is e raised to the average negative log-likelihood per token, roughly how many tokens the model is choosing between, so lower is better. On these books, a Transformer's average perplexity at token position $t$ keeps falling all the way to 32k tokens, because later tokens condition on more context. Mamba's curve flattens after about 16k: past that point the extra context stops helping. The authors' diagnosis is that the update rule is a poor *compression heuristic* for thousands of tokens.

Their key observation: we already know an excellent compression heuristic. Training a model with self-supervised learning squeezes a huge dataset into its weights while keeping the structure that matters, which is exactly what pretraining does to an LLM. So treat the context as a small unlabeled dataset, make the hidden state the **weights** $W$ of a small model $f$, and make the update rule **one step of gradient descent** on a self-supervised loss.

**Animation: Three layers, one template: state, update rule, output rule**
1. Every sequence layer fits one template: a hidden state, an update rule that writes the new token into it, and an output rule that reads it to produce z_t.
2. Naive RNN: the state is a fixed-size vector and the update squashes old state plus new input. Cost per token is constant, but everything must fit in one small vector.
3. Self-attention: the state is the KV cache, a list that grows by one entry per token. Nothing is compressed, so recall is exact, but each output scans the whole list.
4. TTT layer: the state is the weights W of a small model f. The update is one gradient step on a self-supervised loss; the output runs f on the token. Fixed size, but a learner instead of a buffer.

$$
W_t = W_{t-1} - \eta \, \nabla \ell(W_{t-1}; x_t), \qquad z_t = f(x_t; W_t)
$$
*Update rule: the new weights are the old weights minus eta, the inner learning rate, times the gradient of the self-supervised loss on token x_t. Output rule: run the freshly updated model f on the token to get z_t.*

Because this training keeps happening on every test sequence at inference, the layers are called **Test-Time Training (TTT) layers**. Two instantiations appear in the paper: **TTT-Linear**, where $f(x) = Wx$, and **TTT-MLP**, where $f$ is a two-layer MLP with hidden size 4 times the input and a GELU. GELU (Gaussian error linear unit) multiplies each input $x$ by $\Phi(x)$, the probability that a standard normal variable is below $x$: a smooth version of ReLU that passes large positive inputs and nearly zeroes large negative ones. In both, $f$ is wrapped as $x + \mathrm{LN}(f_{\text{res}}(x))$ for stability, where $f_{\text{res}}$ is the plain linear model or MLP, LN is a LayerNorm on its output, and adding $x$ back is a residual connection.

Which loss? The naive choice is denoising: reconstruct $x_t$ from a corrupted copy. The paper instead *learns* the task. Three learned projections give a **training view** $\theta_K x_t$, a **label view** $\theta_V x_t$ and a **test view** $\theta_Q x_t$. The inner model learns to map the training view to the label view, and the output reads the model at the test view. The subscripts are deliberate: these play the roles of key, value and query.

$$
\ell(W; x_t) = \big\| f(\theta_K x_t; W) - \theta_V x_t \big\|^2, \qquad z_t = f(\theta_Q x_t; W_t)
$$
*The loss is the squared distance between f applied to the training view and the label view; the output applies the updated model to the test view. In the inner loop only W is optimized; the thetas are fixed hyperparameters of the loss.*

There are now two nested learning problems. The **inner loop** trains $W$ on the current sequence. The **outer loop** is ordinary language-model training: it learns $\theta_K, \theta_V, \theta_Q$, the initial weights $W_0$ and the rest of the network with next-token loss, backpropagating through the inner gradient steps. This is learning to learn (meta-learning), which is where the paper's title, *Learning to (Learn at Test Time): RNNs with Expressive Hidden States*, comes from: the outer loop learns how the inner loop should learn at test time.

Backpropagating through a gradient step sounds as if it needs second derivatives and special machinery. For TTT-Linear it needs no special machinery: the inner gradient is an explicit formula, error times key (lesson 2), built from ordinary matrix products, so differentiating it is ordinary backprop. The outer backward pass differentiates through that formula like through any other layer. The real price is memory, because every intermediate weight matrix the forward pass keeps is an activation the backward pass needs. Lesson 4 builds the layer, runs `loss.backward()` through it and measures that cost.

**Animation: Inner loop trains W; outer loop trains everything else**
1. A new sequence arrives. Every TTT layer resets its state to W_0, which is shared across sequences and learned during training.
2. Inner loop: token by token, W takes a gradient step on the self-supervised loss. Only W changes here, and it is thrown away when the sequence ends.
3. Each W_t makes the layer's output z_t. Later layers turn these into next-token predictions.
4. Outer loop (training only): backprop through the inner gradient steps to update the projections, W_0 and the rest of the network. For TTT-Linear the inner gradient is an explicit formula, so this is plain backprop. At inference only the inner loop runs.

> **key:** A TTT layer is an RNN whose hidden state is a model. Update rule = train on the current token. Output rule = predict with the updated model. Choosing the model, the loss and the optimizer chooses the layer.

> **warn:** TTT here does not mean fine-tuning the LLM on your prompt. The network's ordinary parameters stay frozen at inference. Only the small per-layer weights $W$ change, they start from $W_0$ for every sequence, and they are discarded afterwards, just like an RNN's hidden state.

**The other test-time training.** The name is older than TTT layers. Sun et al. (2019), *Test-Time Training with Self-Supervision for Generalization under Distribution Shifts*, update an image classifier's shared weights on each test image before predicting, using a self-supervised task on that one image: predict by how many multiples of 90 degrees it was rotated. Akyürek et al. (2024) did the same for language models on ARC (the Abstraction and Reasoning Corpus, a benchmark of grid puzzles): train LoRA adapters (small low-rank weight updates) on a loss built from the task's in-context examples, then answer. With an 8B model that reached 53.0% on ARC's public validation set, up to 6 times a fine-tuned baseline. For language models, fine-tuning on the test sequence itself is also called *dynamic evaluation*.

**Fast weights.** TTT layers come from a different lineage: weights that change much faster than ordinary weights and hold information about the current input. Ba et al. (2016) cite Hinton and Plaut (1987), who suggested fast weights could let a network do true recursion, and Schmidhuber (1993), who pointed out that such a system could be trained end to end with backpropagation. In Schmidhuber's *fast weight programmers* (1992) a slow network computes the updates to a fast network's weights, and Schlag, Irie and Schmidhuber (2021) showed that linear attention is one: its state, the running sum of $v k^\top$, is the fast weight matrix. The TTT paper places itself in this line: $W$ is fast, the $\theta$s are slow, and the update is an explicit gradient step.

One more consequence of the gradient view, quoted from the paper: $W$ remembers inputs that produce large gradients, intuitively the inputs that make $W$ learn a lot. Keep that in mind; Titans turns it into an explicit design principle called surprise.

**Quiz:** During inference with a TTT model, what changes as the model reads a long prompt?
A. Nothing; all weights are frozen at inference
B. Only the inner weights W inside each TTT layer, which act as a per-sequence hidden state
C. All model parameters, via backpropagation of next-token loss on the prompt
D. The projections theta_K, theta_V and theta_Q, which adapt to the prompt

*Answer:* B. Only the inner weights W inside each TTT layer, which act as a per-sequence hidden state. The inner loop runs at inference, so each layer's W takes gradient steps on its self-supervised loss. The outer parameters (projections, W_0, the rest of the network) are learned in training and frozen. No next-token loss is backpropagated at inference.

**Quiz:** Why does a TTT layer have constant cost per token while softmax attention does not?
A. Its weights W have a fixed size no matter how many tokens were absorbed, while attention's KV list grows by one entry per token and must be scanned
B. TTT skips tokens with small gradients, so it processes fewer tokens
C. TTT uses a sliding window over the last 16 tokens
D. Attention recomputes the whole prefix from scratch for each new token

*Answer:* A. Its weights W have a fixed size no matter how many tokens were absorbed, while attention's KV list grows by one entry per token and must be scanned. The cost of an update or read depends on the state size. W stays the same shape forever, so each step costs the same; attention's state is the KV cache, which grows linearly, so reading it costs O(t). Attention does not recompute the prefix (the cache prevents that).

**Quiz:** Which of these changes the trained weights of a network itself at inference, instead of a per-sequence state that starts fresh for every input?
A. A TTT-Linear layer reading a 10,000-token prompt
B. Linear attention accumulating v k-transpose over a document
C. LaCT updating its SwiGLU fast weights once per 2048-token chunk
D. Sun et al. (2019): one rotation-prediction gradient step on each test image before classifying it

*Answer:* D. Sun et al. (2019): one rotation-prediction gradient step on each test image before classifying it. Sun et al. update the classifier's own shared parameters with a self-supervised loss on the test image. The other three are fast weights: a TTT layer's W, linear attention's state and LaCT's fast weights all start from a learned or zero initial value for each sequence and are thrown away afterwards, while the network's ordinary weights stay frozen.

## Lesson 2: One gradient step on a key-value loss is the delta rule

Make everything as small as possible. Let the inner model be linear, $f(k) = Wk$, and ask it to map keys to values with half the squared error. (The TTT paper writes the loss without the one half; that only rescales the learning rate.) Here $k_t = \theta_K x_t$ and $v_t = \theta_V x_t$ are the training and label views from the last lesson.

$$
\ell(W) = \tfrac{1}{2}\| W k_t - v_t \|^2 \quad\Rightarrow\quad \nabla_W \ell = (W k_t - v_t)\, k_t^\top
$$
*The gradient is an outer product: prediction error times key. Write the error e = W k_t - v_t. Entry i of e is the sum over j of W_ij k_j, minus v_i, so the derivative of half the squared error with respect to W_ij is e_i k_j: the matrix e k_t^T.*

$$
W_t = W_{t-1} - \eta\,(W_{t-1}k_t - v_t)\,k_t^\top = W_{t-1}\big(I - \eta\, k_t k_t^\top\big) + \eta\, v_t k_t^\top
$$
*Expanding the gradient step gives the delta rule: erase what W currently stores along k_t, then write v_t along k_t.*

What one step does to the error: apply the new $W_t$ to the same key. Because $k_t^\top k_t$ is the squared length $\|k_t\|^2$, the new error is $W_tk_t - v_t = (1 - \eta\|k_t\|^2)(W_{t-1}k_t - v_t)$. So each write multiplies the error along its key by $1 - \eta\|k_t\|^2$. With a unit-length key and $\eta = 1$ that factor is 0, an exact overwrite; with $\eta = 0.5$ it halves the error, so the squared loss falls to a quarter.

> **key:** One step of online gradient descent (one gradient step per token, in arrival order) on the regression loss is exactly the DeltaNet update with $\beta = \eta$. The TTT paper says so directly: DeltaNet is TTT-Linear with mini-batch size 1, minus the LayerNorm and residual. TTT is the framework; the delta rule is its simplest instance.

A worked example in 2 dimensions with $W_0 = 0$ and $\eta = 1$ (the paper's *base* inner learning rate for TTT-Linear; in practice it is scaled down by a learned sigmoid gate, and the official code also divides it by the head dimension). Three writes arrive: key $(1, 0)$ with value $(2, 1)$; key $(0.6, 0.8)$ with value $(-1, 1)$; then key $(1, 0)$ again with a *new* value $(0, 2)$, as if a fact in the document was updated. Both keys have length 1.

**Predict:** After the third write, what will W return for key (1, 0)? And will key (0.6, 0.8) still return its value (-1, 1)?

*Answer:* Key $(1, 0)$ returns exactly $(0, 2)$: with a unit key and $\eta = 1$, the factor $(I - k k^\top)$ wipes the old association along that key before writing the new one. Key 2 does **not** survive intact: it now reads $(-1.408, 1.456)$. The keys overlap (dot product 0.6), so correcting key 1 also moved key 2. A $d \times d$ linear memory can only store about $d$ independent associations cleanly, because only $d$ keys can be mutually orthogonal in $d$ dimensions, and only orthogonal keys leave each other untouched.

**Animation: The memory W after each write (eta = 1, unit keys)**
1. Start: W_0 = 0, so every key reads back (0, 0).
2. Write 1, key (1, 0) to value (2, 1). Prediction (0, 0), error (-2, -1), loss 2.5. The step adds (2, 1) along key dim 1; reading key 1 now gives (2, 1) and the loss drops to 0.
3. Write 2, key (0.6, 0.8) to value (-1, 1). W currently predicts (1.2, 0.6), error (2.2, -0.4), loss 2.5. The step subtracts the error along this key, so both columns change. Key 2 now reads exactly (-1, 1).
4. Write 3 overwrites key (1, 0) with new value (0, 2). W predicts (0.68, 1.24), error (0.68, -0.76), loss 0.52. Only column 1 changes because the key points along dim 1. Key 1 reads (0, 2): the old fact is replaced, not blended.

**Animation: TTT-Linear inner loop on the three writes**
1. The state starts as a zero matrix. In a real TTT layer it starts at the learned W_0.
2. Write 1: the error is prediction minus target. The gradient of half the squared error with respect to W is the outer product of error and key.
3. Write 2 with an overlapping key. The step corrects the prediction along k = (0.6, 0.8), touching both columns.
4. Write 3 reuses key 1 with a new value. The update erases the old association along that key and writes the new one.

**Animation: Inner loss before and after each gradient step**
1. eta = 1 with unit-length keys: each step removes the whole error along the key, so the loss after every write is exactly 0 (an exact overwrite).
2. eta = 0.5: each step halves the error, so the loss falls to a quarter (2.5 to 0.625, 1.525 to 0.381, 0.967 to 0.242). The learning rate is how hard the memory writes.

Now compare plain linear attention, which updates $W \mathrel{+}= v_t k_t^\top$ and never subtracts. The TTT paper's Theorem 1 shows this is also a TTT layer: a linear model trained with **batch** gradient descent, every gradient taken at $W_0 = 0$ (with their unhalved loss, $\eta = 1/2$). The unhalved loss has gradient $2(Wk_t - v_t)k_t^\top$; at $W = 0$ that is $-2v_tk_t^\top$, so each step, minus $\eta$ times that, adds exactly $v_tk_t^\top$, and the state is the running sum.

**Animation: Reading keys back after all three writes**
1. Cells 1 and 2 read key 1 = (1, 0); cells 3 and 4 read key 2 = (0.6, 0.8). Key 1's correct value is the latest one, (0, 2).
2. One-step-at-a-time gradient descent (the delta rule) reads key 1 exactly. Key 2 drifted to (-1.408, 1.456) because the keys overlap (dot product 0.6): fixing key 1 nudged key 2.
3. Linear attention just adds v k-transpose each time and never subtracts the old value. Key 1 reads (1.4, 3.6), a blend of all three values. This is the blending that the delta rule's erase step prevents.

So the difference between linear attention and the delta rule is the optimizer, not the architecture. With **online** gradient descent (GD for short), $W_t$ is $t$ steps away from $W_0$ and each step sees what is already stored. With **batch** gradient descent, $W_t$ is effectively one step from $W_0$, so it cannot notice that a key already holds a value.

**Quiz:** A TTT-Linear layer uses keys with squared length 4 (not normalized) and inner learning rate 0.6. The same key-value pair is written five times. What happens to the error along that key?
A. It shrinks to zero after the first write, like with unit keys
B. It shrinks by a factor of 0.6 each write
C. It flips sign and grows by 1.4 times each write, so the memory diverges
D. It is unchanged, because repeated writes of the same pair cancel

*Answer:* C. It flips sign and grows by 1.4 times each write, so the memory diverges. Each step multiplies the error along k by (1 - eta x |k|^2) = 1 - 0.6 x 4 = -1.4. Starting from an error of -1, the five writes leave 1.4, -1.96, 2.744, -3.842, 5.378. Stability needs eta x |k|^2 below 2, which is why practical layers normalize keys (Titans L2-normalizes queries and keys) and learn or gate eta.

**Quiz:** Which pair of choices turns the generic TTT layer into plain linear attention?
A. Linear model, batch gradient descent, W_0 = 0
B. Linear model, online gradient descent, W_0 = 0
C. Two-layer MLP, batch gradient descent, learned W_0
D. Nadaraya-Watson kernel regression with a softmax kernel

*Answer:* A. Linear model, batch gradient descent, W_0 = 0. Theorem 1 of the TTT paper: linear model, batch GD (all gradients at W_0) and W_0 = 0 give linear attention. Online GD gives the delta rule instead. The kernel-regression option is Theorem 2, which recovers softmax attention, not linear attention. Nadaraya-Watson kernel regression predicts a weighted average of stored values, weighted by a kernel's similarity between the query and each stored key.

## Lesson 3: Making TTT fast: mini-batch gradient descent and the dual form

The update $W_t = W_{t-1} - \eta \nabla \ell(W_{t-1}; x_t)$ cannot be parallelized over tokens: $W_t$ depends on $W_{t-1}$ both before the minus sign and inside the gradient. Training on 2048-token sequences would mean 2048 dependent steps per layer, each a tiny matrix-vector product that leaves a GPU idle.

The TTT paper's fix uses an idea from ordinary training: **mini-batch gradient descent**. Split the sequence into blocks of $b$ tokens. Every gradient in a block is taken at the weights from the end of the previous block, so the $b$ gradients are independent and run in parallel. The weights inside the block are then a cumulative sum of those gradients.

$$
G_t = \nabla \ell(W_{t'}; x_t),\quad t' = t - (t \bmod b), \qquad W_t = W_{t'} - \eta \sum_{s=t'+1}^{t} G_s
$$
*W_t' is the weights at the end of the previous block, so every gradient in a block uses the same W and W_t subtracts their running sum. b = 1 is online gradient descent (the delta rule); b = T, the whole T-token sequence, is batch (linear attention if f is linear and W_0 = 0). The paper uses b = 16.*

**Animation: Sequential gradient steps for 8 tokens**
1. Online GD (b = 1): each gradient needs the W produced by the previous one, so 8 tokens take 8 dependent steps. Simplified model: one wave of parallel gradients costs one time unit.
2. Mini-batch GD with b = 4: the 4 gradients in a block are all taken at the W from the end of the previous block, so they run in parallel. 2 dependent waves instead of 8.
3. Batch GD (b = T): one wave, maximally parallel, but every gradient is taken at W_0. That is linear attention, which we saw cannot overwrite.

Run the three writes from the last lesson with different block sizes to see what is lost. With $b = 2$, writes 1 and 2 share a block (both gradients at $W_0$) and write 3 starts a new block, so it sees the accumulated state.

**Animation: Same three writes, different mini-batch sizes: retrieval loss**
1. Key 1 (correct value (0, 2)). With b = 1 or b = 2, write 3 is computed from a W that already stores key 1, so it overwrites cleanly: loss 0. With b = 3 every gradient uses W_0 and key 1 reads (1.4, 3.6): loss 2.26.
2. Key 2 (correct value (-1, 1)): loss 0.187 for b = 1, 0.418 for b = 2, 2.34 for b = 3. Bigger blocks mean fewer real steps and worse memory.
3. Total loss over both keys: 0.187, 0.418, 4.6. Smaller b buys quality with sequential work; larger b buys parallelism with quality.

The paper measured the same tradeoff at scale: smaller $b$ gives lower perplexity because the inner loop takes more real gradient steps, while larger $b$ allows more parallelism until the hardware saturates. Its ablation table (an ablation adds or removes one component at a time and measures the effect) shows how much the optimizer choice matters relative to everything else.

**Animation: From linear attention to TTT-Linear (125M, perplexity)**
1. Table 1 of the TTT paper: start from linear attention at 15.91 perplexity and add one component per row. Lower is better.
2. The biggest single gain (-1.70) is switching from batch GD over all 2048 tokens to mini-batch TTT with b = 16. The second (-1.22) is LayerNorm plus residual inside f. Learnable W_0 slightly hurts (+0.04) but the authors needed it for stable training.

Mini-batching is necessary but not sufficient. Each $G_t = 2(W_0 \cdot x_t - x_t)x_t^\top$ (identity projections, the paper's unhalved loss) is a $d \times d$ outer product: $b$ separate outer products are not one matmul, and materializing $b$ matrices of size $d \times d$ costs memory traffic. The paper calls that direct computation, which forms every $G_t$ and $W_t$, the **primal form**. The **dual form** computes the block's end weights and all its outputs without ever forming the individual $G_t$ or $W_t$.

$$
W_b = W_0 - 2\eta\,(W_0X - X)X^\top, \qquad Z = W_0X - 2\eta\,(W_0X - X)\,\mathrm{mask}(X^\top X)
$$
*X stacks the block's b tokens as columns. mask keeps entries with s at most t (an upper-triangular mask with zeros, like a causal attention mask but zeroing instead of using minus infinity).*

Where it comes from: inside the block every gradient uses $W_0$, so $G_s = 2(W_0 \cdot x_s - x_s)x_s^\top$. A sum of outer products of matching columns is one matrix product, $\sum_s a_sx_s^\top = AX^\top$, which gives $W_b$. For the outputs, $z_t = W_tx_t$. Expanding $W_t$ gives the block-start output $W_0 \cdot x_t$, minus $2\eta$ times a sum over every token $s$ in the block up to $t$ of its error $(W_0 \cdot x_s - x_s)$, weighted by the dot product $x_s^\top x_t$. The numbers $x_s^\top x_t$ are the entries of $X^\top X$, the mask keeps only pairs where $s$ is at most $t$, and stacking every $z_t$ as a column gives $Z$.

**The real layer.** That derivation used identity projections, a plain linear $f$ and one fixed $\eta$. The real layer of lessons 1 and 2 adds three things, and the dual form absorbs each because every gradient in a block is still taken at the same block-start weights:

- **Projections**: the loss uses $k_s=\theta_Kx_s$ and $v_s=\theta_Vx_s$ and the output uses $q_t=\theta_Qx_t$, so the mask holds $k_s^\top q_t$ instead of $x_s^\top x_t$.
- **LayerNorm plus residual**: with $f(k)=k+\mathrm{LN}(Wk)$ the target for $\mathrm{LN}(Wk_s)$ becomes $v_s-k_s$, and each token's error is that loss's gradient pushed back through LN, computed once from block-start quantities. The output applies LN to the masked product and adds $q_t$ back.
- **Learned $\eta$**: token $s$'s gradient is scaled by its own $\eta_s$, so column $s$ of the mask is multiplied by $\eta_s$.

Appendix A of the TTT paper states the general rule: normalization layers fit into the dual form through their vector-Jacobian product (the backward pass of one operation, given the gradient of its output), but the dual form cannot speed up the work inside them. The official PyTorch code follows that recipe with a fused LayerNorm-plus-L2 backward that computes every token's error, and adds one more knob: the running gradient sum at block position $t$ is multiplied by a learnable factor that starts at $1/t$, turning the sum into an average. Lesson 4 implements the first three pieces and checks them against the primal form.

Cost per block: $O(b d^2)$ for $W_b$ (a $d \times b$ times $b \times d$ product) plus $O(b^2 d)$ for the outputs (the $b \times b$ matrix $X^\top X$, each entry a length-$d$ dot product), slightly more than the primal form's $O(b d^2)$, but all matmuls. With $d$ in the hundreds and $b = 16$ the extra term is small, and the authors report training more than 5 times faster than the primal form in JAX (Google's library for compiled array math on accelerators). Training and prefill use the dual form; decoding, which is sequential anyway, uses the primal form. A quick numerical check on a random 4-token block with $d = 4$: primal and dual agree to within $4.4 \times 10^{-16}$, pure floating-point rounding.

> **tip:** If the dual form looks familiar, it should: the masked $X^\top X$ term is the same structure as chunkwise linear attention, with a within-chunk causal mask plus a carried state. TTT generalizes it to any differentiable inner model (the appendix derives the MLP case).

Later work argued the other way. *Test-Time Training Done Right* (LaCT, short for Large Chunk Test-Time Training, 2025) notes that TTT layers with $b$ of 16 to 64 often use below 5% of the peak compute rate of a GPU (the most floating-point operations per second it can do). Call the inner $W$ a **fast weight**: it changes at every update, while the outer network's slow weights stay fixed. For a fast-weight matmul of an $h \times h$ weight with a $b \times h$ chunk in bfloat16 (a 16-bit, so 2-byte, floating-point format), the best possible compute-to-memory ratio is $r = \frac{hb}{h + 2b}$, which never exceeds $\min(h/2, b)$.

Where the ratio comes from: multiplying a $b \times h$ chunk by an $h \times h$ weight takes $2bh^2$ floating-point operations (a multiply and an add per term). It must move the weight ($h^2$ numbers), the input ($bh$) and the output ($bh$), at 2 bytes each, so $2h^2 + 4bh$ bytes. Dividing $2bh^2$ by that gives $r = hb/(h + 2b)$ operations per byte, the arithmetic intensity. Since $h + 2b$ exceeds both $h$ and $2b$, $r$ stays below $b$ and below $h/2$. A GPU keeps its math units busy only when $r$ passes its balance point, peak operations per second divided by memory bandwidth. For an H100 that is about 990 trillion BF16 operations per second over about 3.35 TB/s, roughly 290 to 300. Below it the chip waits on memory (memory-bound); above it, it is compute-bound.

**Animation: Arithmetic intensity of one fast-weight matmul**
1. Small fast weights (h = 64) with small chunks (b = 16) do about 10.7 FLOPs per byte moved, far below the roughly 290 an H100 needs to be compute-bound. The GPU waits on memory.
2. The ratio can never exceed h/2 or b, so growing b alone saturates at 32 for h = 64. Small states are memory-bound no matter how you batch.
3. LaCT's recipe: wide fast weights and huge chunks. With h = 1024 and b = 2048 the ratio is 409.6, past the balance point, so the matmul is compute-bound.

**Quiz:** You raise the TTT mini-batch size from 16 to 2048 in a TTT-Linear language model and change nothing else. What do you expect?
A. Lower perplexity, because larger batches give less noisy gradients
B. No change in quality; b is purely a speed knob because the dual form is exact
C. Faster training per step but worse perplexity, since the inner loop now takes far fewer real steps (b = T is batch GD, close to linear attention)
D. Slower training and better perplexity

*Answer:* C. Faster training per step but worse perplexity, since the inner loop now takes far fewer real steps (b = T is batch GD, close to linear attention). The dual form is exact for a given b, but b itself changes the algorithm. The TTT paper's ablation shows smaller b improves perplexity because W takes more gradient steps; b = T collapses to batch GD. LaCT gets away with huge chunks only by adding sliding-window attention, wider nonlinear fast weights and a different update rule.

**Quiz:** What does the dual form change about a TTT layer?
A. Its outputs: it is an approximation that trades accuracy for speed
B. Only how the same outputs are computed: matmuls replace per-token outer products, and the intermediate G_t and W_t are never stored
C. The loss: it switches from reconstruction to a dot-product loss
D. The order of updates: it processes tokens right to left

*Answer:* B. Only how the same outputs are computed: matmuls replace per-token outer products, and the intermediate G_t and W_t are never stored. The paper stresses that primal and dual forms are equivalent in output. The dual form spends a bit more theoretical compute (an extra O(b^2 d) term) to get matmul-friendly operations and avoid materializing b matrices of size d x d.

## Lesson 4: Build a TTT-Linear layer: inner loop, dual form and outer gradient

Every number so far was computed for you. This lesson writes the layer yourself, about 60 lines of PyTorch that run on a laptop CPU, and tests three claims the course has leaned on: the dual form gives the same outputs as the primal form, the outer loop is ordinary backprop, and whether smaller mini-batches remember better. The official [ttt-lm-pytorch](https://github.com/test-time-training/ttt-lm-pytorch) code is the reference; this version keeps one head and drops the Mamba-style backbone.

Two conventions change from lesson 2. Tokens are rows, as in PyTorch, so the model computes $z = kW$ and the gradient of $\tfrac{1}{2}\|z - v\|^2$ with respect to $W$ is $k^\top e$ with error $e = z - v$: the transpose of lesson 2's error times key. The inner learning rate is the official code's choice, a base of 1 divided by the head dimension, times a sigmoid gate. And $W_0$ starts as small random numbers (standard deviation 0.02, as in the official code). With exact zeros, $kW_0$ is the zero vector, LayerNorm's backward divides by its near-zero spread, and in this lesson's runs the first gradients came out over 100 times larger and training stalled.

```
import torch, torch.nn as nn, torch.nn.functional as F

def ln_l2_grad(z, target, g, beta, eps=1e-6):
    # d/dz of 0.5 * ||g * LN(z) + beta - target||^2, written out by hand
    mu = z.mean(-1, keepdim=True)
    sd = (z.var(-1, unbiased=False, keepdim=True) + eps).sqrt()
    zh = (z - mu) / sd
    gh = (g * zh + beta - target) * g
    return (gh - gh.mean(-1, keepdim=True)
            - zh * (gh * zh).mean(-1, keepdim=True)) / sd

class TTTLinear(nn.Module):
    def __init__(s, d, b, ln=True, gate=True, eta=1.0):
        super().__init__()
        s.K, s.V, s.Q = (nn.Linear(d, d, bias=False) for _ in range(3))
        s.W0 = nn.Parameter(0.02 * torch.randn(d, d))  # learned initial state
        s.g, s.beta = nn.Parameter(torch.ones(d)), nn.Parameter(torch.zeros(d))
        s.lr = nn.Linear(d, 1) if gate else None       # per-token eta gate
        s.b, s.ln, s.eta = b, ln, eta

    def forward(s, x):                                 # x: (B, T, d)
        k, v, q = s.K(x), s.V(x), s.Q(x)
        eta = s.eta * (torch.sigmoid(s.lr(x)) if s.lr else torch.ones_like(x[..., :1]))
        W, out = s.W0.expand(x.shape[0], -1, -1), []
        for i in range(0, x.shape[1], s.b):            # mini-batches in order
            W, z = s.block(W, *(t[:, i:i + s.b] for t in (k, v, q, eta)))
            out.append(z)
        return torch.cat(out, 1)
```
*Part 1: the layer. forward walks the sequence one mini-batch at a time and carries W from block to block; ln_l2_grad is LayerNorm's backward written out, like the official ln_fused_l2_bwd.*

Part 2 is lesson 3's dual form line for line. `err` gives each token's $\partial\ell/\partial z$ at the block-start $W$: plain $z - v$, or with LayerNorm plus residual the LN backward toward the target $v - k$. `A` is the masked matrix of $q_t \cdot k_s$ with column $s$ scaled by $\eta_s$. Then $z_t = q_tW - \sum_{s \le t} A_{ts}e_s$ for every token at once, and the end-of-block weights subtract $k^\top(\eta e)$. `primal_block` computes the same block one token at a time, forming every $W_t$.

**Animation: The matrix A for a 4-token block**
1. Keys (1, 0), (0.6, 0.8), (1, 0), (0, 1), lesson 2's three writes plus one more, used as queries too. Entry (t, s) is q_t . k_s for s at most t; above the diagonal is the future, masked to 0.
2. Scale column s by that token's gate eta_s = 1, 0.5, 1, 0.25: tokens 2 and 4 now write more weakly into every later output.
3. Row 3 is output 3: q_3 W minus 1 x e_1, minus 0.3 x e_2, minus 1 x e_3. Three gradient steps folded into one row of a matmul, with no W_t ever formed.

```
def err(s, z, k, v):                    # dloss/dz for each token, at block-start W
    return ln_l2_grad(z, v - k, s.g, s.beta) if s.ln else z - v

def block(s, W, k, v, q, eta):          # dual form; tokens are rows, z = k @ W
    e = err(s, k @ W, k, v)                               # (B, b, d)
    A = torch.tril(q @ k.transpose(1, 2)) * eta.transpose(1, 2)   # A[t,s] = eta_s q_t.k_s, s <= t
    z = q @ W - A @ e                                     # every z_t = q_t W_t, no W_t formed
    W = W - k.transpose(1, 2) @ (eta * e)                 # weights at the end of the block
    return W, (q + F.layer_norm(z, z.shape[-1:], s.g, s.beta, 1e-6)) if s.ln else z

def primal_block(s, W, k, v, q, eta):   # same block, one token at a time
    G, zs = torch.zeros_like(W), []
    for t in range(k.shape[1]):
        kt, vt, qt = k[:, t:t+1], v[:, t:t+1], q[:, t:t+1]
        G = G + kt.transpose(1, 2) @ (eta[:, t:t+1] * err(s, kt @ W, kt, vt))
        z = qt @ (W - G)                                  # W_t = W_0 - sum of gradients
        zs.append(q[:, t:t+1] + F.layer_norm(z, z.shape[-1:], s.g, s.beta, 1e-6) if s.ln else z)
    return W - G, torch.cat(zs, 1)

TTTLinear.block = block
```
*Part 2: dual and primal forms of one block.*

**Predict:** The check below runs both forms on random float64 inputs, with LayerNorm off and on. Will they agree exactly, to about 1e-6, or to about 1e-15?

*Answer:* To about 1e-15: the run prints a largest difference of 6.7e-16 without LayerNorm and 1.6e-15 with it. That is float64 rounding, not an approximation. The dual form is the same arithmetic reordered into matmuls, which is the TTT paper's claim, now checked in your own code.

```
torch.manual_seed(0)
x = torch.randn(2, 64, 16, dtype=torch.float64)
for ln in (False, True):
    layer = TTTLinear(16, b=16, ln=ln, eta=0.1).double()
    with torch.no_grad(): layer.W0.normal_(0, 0.1)
    dual = layer(x)
    TTTLinear.block = primal_block
    primal = layer(x)
    TTTLinear.block = block
    print(f"ln={ln}: max |dual - primal| = {(dual - primal).abs().max():.1e}")
# ln=False: max |dual - primal| = 6.7e-16
# ln=True: max |dual - primal| = 1.6e-15
```
*Swap the block method, run the same layer both ways, compare. Output from a real run is in the last two lines.*

**The outer loop is plain autograd.** Nothing in `block` asks PyTorch for a gradient: `err` is a formula in $W$, $k$ and $v$, so `loss.backward()` flows through every inner step into $\theta_K$, $\theta_V$, $\theta_Q$, the gate and $W_0$, as through any other layer. The derivative of a gradient is still in there, since backward through `err` differentiates an expression that is itself a derivative, but because it is written out, ordinary reverse mode handles it. Had `err` called `torch.autograd.grad`, you would need `create_graph=True` to keep that path differentiable.

What backprop costs is memory. Every tensor the forward pass saves for the backward pass counts, and a hook on PyTorch's saved tensors adds them up. With $b = 1$ each block's end-of-block $W$ is a new $d \times d$ matrix per token; with $b = 16$ there is one per 16 tokens plus a small $16 \times 16$ mask. The hook counts a tensor once for each operation that saves it, so a $W$ used by both `k @ W` and `q @ W` counts twice; counting each distinct storage once gives about half (4.8 MiB instead of 9.6 at $T = 256$, $b = 1$).

```
def saved_bytes(T, b, d=64):
    layer, x = TTTLinear(d, b), torch.randn(1, T, d)
    total = 0
    def pack(t):
        nonlocal total; total += t.numel() * t.element_size(); return t
    with torch.autograd.graph.saved_tensors_hooks(pack, lambda t: t):
        layer(x).sum()
    return total / 2**20
for T in (256, 1024):
    print(T, [f"b={b}: {saved_bytes(T, b):.1f} MiB" for b in (1, 16, 64)])
# 256 ['b=1: 9.6 MiB', 'b=16: 1.9 MiB', 'b=64: 1.6 MiB']
# 1024 ['b=1: 38.3 MiB', 'b=16: 7.5 MiB', 'b=64: 6.3 MiB']
```
*Saved activations for one TTT layer with d = 64 and batch 1, in float32. Output from a real run in the last two lines.*

**Animation: Activation memory one TTT layer saves for backprop**
1. Measured with the hook above (d = 64). At T = 256, b = 1 saves 9.6 MiB, five times what b = 16 saves: the hook sees about two 64 x 64 float32 matrices, 16 KiB each, for every token.
2. Four times the tokens, four times the memory for every b. It grows linearly with sequence length, like any RNN trained by backprop through time.

The TTT paper's answer is **gradient checkpointing through time**. Even with mini-batches and the dual form, the $T/b$ end-of-block weights would all be saved, so the paper keeps only some of them and recomputes the rest during the backward pass, applying checkpointing across time steps instead of across layers. The official code exposes this as a checkpoint group size in its scan over mini-batches.

**Does $b$ matter?** A recall task. Each sequence writes 24 key-value pairs but uses only 8 distinct keys, so a key is written about three times on average and most keys get overwritten at least once, then asks for 8 keys. The right answer is the latest value written to that key: lesson 2's write 3, at scale. A token-shift layer lets each value token see the key just before it; the TTT paper's Mamba-style backbone uses short temporal convolutions for the same job. The model is two TTT layers, about 19,000 parameters, trained for 1500 steps of 64 sequences on CPU.

```
def recall_batch(B, P=24, nq=8, nk=8, nv=64):  # P writes over only nk keys, then nq queries
    keys = torch.randint(0, nk, (B, P))            # keys repeat, so values get overwritten
    vals = torch.randint(nk, nk + nv, (B, P))
    qk = keys.gather(1, torch.randint(0, P, (B, nq)))
    last = ((keys[:, None] == qk[:, :, None]) * torch.arange(1, P + 1)).argmax(-1)
    seq = torch.stack([torch.cat([keys, qk], 1),
                       torch.cat([vals, vals.gather(1, last)], 1)], 2).flatten(1)
    tgt = torch.full_like(seq, -100)
    tgt[:, 2 * P::2] = seq[:, 2 * P + 1::2]        # answer = latest value written to that key
    return seq, tgt
```
*The task: T = 2 x (24 + 8) = 64 tokens, loss only where a queried value must be predicted.*

```
class Recall(nn.Module):
    def __init__(s, b, d=32, vocab=128, **kw):
        super().__init__()
        s.emb, s.head = nn.Embedding(vocab, d), nn.Linear(d, vocab)
        s.shift = nn.Linear(2 * d, d)                  # token shift: x_t with x_{t-1}
        s.ttt = nn.ModuleList(TTTLinear(d, b, **kw) for _ in range(2))
        s.norm = nn.ModuleList(nn.LayerNorm(d) for _ in range(2))
    def forward(s, idx):
        x = s.emb(idx)
        x = s.shift(torch.cat([x, F.pad(x, (0, 0, 1, 0))[:, :-1]], -1))
        for n, layer in zip(s.norm, s.ttt):
            x = x + layer(n(x))
        return s.head(x)

def train(b, steps=1500, seed=0, **kw):
    torch.manual_seed(seed)
    model = Recall(b, **kw)
    opt = torch.optim.AdamW(model.parameters(), lr=3e-3)
    for step in range(steps):
        seq, tgt = recall_batch(64)
        loss = F.cross_entropy(model(seq).flatten(0, 1), tgt.flatten(), ignore_index=-100)
        opt.zero_grad(); loss.backward(); opt.step()  # backprop runs through every inner step
    seq, tgt = recall_batch(2048)
    with torch.no_grad():
        pred = model(seq).argmax(-1)
    m = tgt != -100
    return (pred[m] == tgt[m]).float().mean().item()
```
*Two pre-norm residual TTT layers. Backprop runs through every inner step of both.*

```
for b in (1, 16, 64):                    # 64 sequential steps, 4, or 1
    print(b, train(b, eta=1/32))
print(train(16, eta=1/32, ln=False))
print(train(16, eta=1/32, gate=False))
print(train(16, eta=1/32, ln=False, gate=False))
for b in (1, 64):
    print(b, train(b, eta=1/32, ln=False, gate=False))
for b in (1, 16, 64):                    # smaller head, eta kept at 1/32
    print(b, train(b, eta=1/32, d=16))
# results: 1 1.000    16 0.945    64 0.953
# results: b=16 no LN 0.961, no gate 0.934, neither 0.984
# results: plain linear inner model, 1 1.000    64 0.902
# results: d=16, 1 0.826    16 0.578    64 0.597
# seed=1, d=32: full 1.000  0.960  0.532   plain 1.000  0.976  0.942
```
*Recall accuracy on 2048 fresh sequences, from real runs of each call (run as separate processes), training seed 0. The full and plain layers at d = 32 were rerun with seed 1 (see below); at this size the second seed moved one result by over 40 points, so read only gaps that repeat.*

**Animation: Recall of the latest value, by mini-batch size**
1. Full layer (LayerNorm, residual and gate inside f), d = 32, seed 0. b = 1, the delta-rule-like online update, recalls every query (1.000). b = 16 and b = 64 tie here (0.945, 0.953), but seed 1 gave 0.960 and 0.532: no stable order between them.
2. Plain linear inner model, no LayerNorm or gate, seed 0: 1.000, 0.984, 0.902, and seed 1 kept the same order (1.000, 0.976, 0.942). With b = 64 every gradient is taken at W_0, the batch-GD case close to linear attention, and overwrites suffer.
3. Full layer with a smaller head, d = 16, one seed only: 0.826, 0.578, 0.597. b = 1 again leads by a wide margin. Less room in W may make the sequential overwrites matter more, but this is a single run.

What the toy shows, and what it does not. The full and plain layers at $d = 32$ were each trained with two seeds. What held in both: $b = 1$ wins, 1.000 every time, ahead of 4 or 1 inner steps on a task built around overwrites, the TTT paper's ordering. Between $b = 16$ and the whole sequence nothing is settled. The plain layer kept $b = 16$ ahead in both seeds (0.984 vs 0.902, 0.976 vs 0.942); the full layer tied in seed 0 (0.945, 0.953) and split by over 40 points in seed 1 (0.960, 0.532). Here 16 is a quarter of the sequence; the paper's $b = 16$ was 1/128 of a 2048-token context. The switches did *not* show Table 1's gains: at $b = 16$ the plain layer scored slightly above the full one in both seeds (0.984 vs 0.945, 0.976 vs 0.960), a gap too small to rank them, and the single-switch and $d = 16$ runs have one seed each. The paper measured perplexity at 125M parameters on the Pile; a 19,000-parameter toy tests your code, not the design.

> **key:** Write the inner gradient as a formula and the whole TTT layer is ordinary autograd: the dual form is the primal form reordered into matmuls (equal to 1e-15), and backprop through time costs activation memory linear in $T$. On recall, $b = 1$ beat larger blocks in every run; how $b = 16$ compares with the whole sequence changed with the seed, so one run cannot rank them.

**Quiz:** In your dual-form block you accidentally write `A = (q @ k.transpose(1, 2)) * eta.transpose(1, 2)`, dropping `torch.tril`. What happens?
A. Each output also subtracts the errors of later tokens in its block, so the layer sees up to b - 1 future tokens: training loss looks too good and generation breaks
B. Nothing, the mask is only a speed optimization
C. A shape error, because A is no longer square
D. The block silently becomes batch gradient descent, which is still causal

*Answer:* A. Each output also subtracts the errors of later tokens in its block, so the layer sees up to b - 1 future tokens: training loss looks too good and generation breaks. Row t of A must only include tokens s at most t. Without tril, z_t uses e_s for later s in the same block, which depend on their values: future information. Batch GD is a different thing (all gradients at W_0, still causal through the mask); the primal-versus-dual check catches it at once, because primal_block never looks ahead.

**Quiz:** For the b = 1 layer above, saved activation memory was 9.6 MiB at T = 256. Roughly what do you expect at T = 4096, with nothing else changed?
A. About the same, since W has a fixed size
B. About 2400 MiB, because it grows with T squared
C. About 150 MiB, because it grows linearly with T
D. About 10 MiB plus the 4096 x 4096 mask

*Answer:* C. About 150 MiB, because it grows linearly with T. The state has a fixed size, but backprop through time must keep (or recompute) the state at every step it differentiates through: one d x d matrix per token for b = 1. The measurement went from 9.6 to 38.3 MiB for 4 times the tokens, so 16 times the tokens gives about 150 MiB. Inside a block the b x b mask is quadratic in b, not in T.

## Lesson 5: Titans: surprise, momentum and a forget gate for neural memory

*Titans: Learning to Memorize at Test Time* (Behrouz, Zhong and Mirrokni, Google Research, December 2024) keeps the TTT recipe and asks what a good long-term memory needs. Its memory $\mathcal{M}$ is an MLP with $L_\mathcal{M} \ge 1$ layers. Keys and values come from linear projections of the token, and the inner loss is the same associative-memory regression as before.

$$
k_t = x_t W_K,\quad v_t = x_t W_V, \qquad \ell(\mathcal{M}_{t-1}; x_t) = \big\| \mathcal{M}_{t-1}(k_t) - v_t \big\|_2^2
$$
*Keys and values are the token times learned projections W_K and W_V (Titans writes row vectors); the loss is the squared distance between the memory's output for k_t and v_t. Reading is a forward pass without updating the memory, which the paper marks with a star: y_t = M*(q_t), with q_t = x_t W_Q.*

Titans names the gradient **surprise**: a large gradient means the token is far from what the memory predicts, so it should be stored strongly. Plain TTT already does this. The paper's worry is what happens after a big surprise: the gradient can quickly become small, and the tokens right after an important event get written weakly even though they belong with it.

The fix splits surprise into a **momentary** part (this token's gradient) and a **past** part (a decaying running sum), which is gradient descent with momentum. A forget gate then shrinks the memory before each write, which is weight decay on $\mathcal{M}$.

$$
\mathcal{M}_t = (1 - \alpha_t)\,\mathcal{M}_{t-1} + S_t, \qquad S_t = \eta_t\, S_{t-1} - \theta_t\, \nabla \ell(\mathcal{M}_{t-1}; x_t)
$$
*S_t is the surprise carried forward. eta_t: how much past surprise carries over. theta_t: how much of this token's surprise to use. alpha_t in [0, 1]: how much memory to forget. All three are computed from the token.*

Note that the letters change meaning here: $\theta_t$ is now the inner learning rate (the role $\eta$ played in lessons 1 to 4), and $\eta_t$ is the momentum factor. Each gate has an interpretable extreme. $\eta_t \to 0$ ignores the previous surprise (useful at a change of context); $\eta_t \to 1$ keeps it fully. $\alpha_t \to 0$ leaves old memory intact; $\alpha_t \to 1$ wipes it. The end of this lesson shows how the rule still trains in parallel.

A toy run makes the dynamics concrete. The memory is a single number $M$, every key is 1, the loss is $\frac{1}{2}(M - v_t)^2$ so the surprise is $M - v_t$, and $\theta = 0.4$, starting from $M = 0$. The momentum version uses $\eta = 0.5$. The values are 2 for three tokens, then the context switches and they become $-2$ for five tokens.

**Predict:** At token 5, right after the switch, will the momentum version write a larger or smaller update than plain gradient descent?

*Answer:* Larger: $|S_5| = 1.841$ with momentum versus $0.856$ without. Momentum keeps pushing in the direction of the token 4 surprise, so the memory adapts to the new context faster. The cost is overshoot: memory reaches $-2.854$ at token 7 against a target of $-2$. Adding the forget gate ($\alpha = 0.1$) reduces the overshoot to $-2.493$.

**Animation: Scalar memory reading a context switch at token 4**
1. Plain gradient descent (no momentum, no forgetting), theta = 0.4. Values are 2 for three tokens, then the context switches to -2. The surprise spikes to 3.568 at token 4.
2. Plain GD: after the spike, the surprise shrinks each token (2.141, 1.284, ...), so writes shrink too. By token 8 memory is only at -1.723 of the new target -2.
3. Momentum eta = 0.5: the update S_t carries past surprise forward. At token 5 the write is -1.841 instead of -0.856. Memory reaches -2.325 by token 6, overshooting the target.
4. Momentum plus forgetting alpha = 0.1: each step first shrinks M by 10%. The overshoot drops from -2.854 to -2.493, and the stale value 2 fades faster. In Titans all three gates are computed from the token, not fixed.

**Animation: How long a write and a surprise survive**
1. With alpha = 0.1 a stored association keeps 0.9 of its weight after 1 token, 0.349 after 10 and almost nothing after 100, if nothing rewrites it. Momentum 0.5 forgets surprise within a few tokens.
2. alpha = 0.01 keeps 0.904 after 10 tokens and 0.366 after 100: long retention. Titans makes alpha depend on the token, so it can hold steady within a topic and dump memory at a boundary.
3. alpha = 0.5 halves memory every token: effectively a very short window. alpha near 1 would clear it entirely.

Why an MLP instead of a matrix? A matrix memory $W$ trained on $\|W k - v\|^2$ is online linear regression, so it assumes the past is linearly related to its keys. The authors argue deeper memories store more: in their experiments raising depth from 1 to 4 lowered perplexity at every sequence length, while training throughput fell roughly linearly with depth. Depth is a quality versus speed knob. The ablation below tests the neural memory alone, which Titans calls the LMM (long-term memory module). Besides depth, momentum and weight decay, it removes two small pieces: the short 1D depthwise-separable convolution after each query, key and value projection, which mixes each token with its neighbours, and the persistent memory tokens, learned fixed tokens described in lesson 6.

**Animation: Titans ablation: removing one piece at a time (perplexity)**
1. Table 5 of the Titans paper, neural memory alone (LMM). Lower is better. The full module scores 27.01.
2. The largest losses come from removing weight decay (29.04, the forget gate) and momentum (28.98). Swapping the deep MLP memory for a linear one costs 1.48 perplexity.

Strip Titans down to a linear memory with no momentum and the update becomes $W_t = (1-\alpha_t)W_{t-1} - \theta_t (W_{t-1}k_t - v_t)k_t^\top$: a delta rule with a forget gate. That is the same family as Gated DeltaNet from the prerequisite course, and the paper presents its decay as a generalization of the forget gates in Mamba2 and Gated DeltaNet. Titans' additions are the deep memory and the momentum.

**Training it in parallel.** The recurrence is sequential, so Titans reuses lesson 3's mini-batch trick: inside a chunk of $b$ tokens every gradient is taken at the chunk-start memory $\mathcal{M}_0$. The forget gate then becomes a weight. Write $\beta_t=\prod_{j\le t}(1-\alpha_j)$ for the fraction of $\mathcal{M}_0$ still left after $t$ tokens. Unrolling $\mathcal{M}_t=(1-\alpha_t)\mathcal{M}_{t-1}-\theta_t\nabla\ell$ (momentum comes next) gives Equation 16 of the paper:

$$
\mathcal{M}_t=\beta_t\,\mathcal{M}_0-\sum_{i=1}^{t}\theta_i\,\frac{\beta_t}{\beta_i}\,\nabla\ell(\mathcal{M}_0;x_i)
$$
*Token i's gradient enters with strength theta_i and then shrinks by every forget gate after it, which is the ratio beta_t / beta_i. For a linear memory these weights become diagonal matrices around the dual form's matmuls (the paper's Equation 17).*

This is the decay-ratio trick Gated DeltaNet uses in its chunkwise form (lesson 6 of the prerequisite course scales each key product by $\gamma_r/\gamma_i$). Momentum adds a second recurrence, $S_t=\eta_tS_{t-1}-\theta_tu_t$ with $u_t=\nabla\ell(\mathcal{M}_0;x_t)$. Every $u_t$ in the chunk is known up front, so this is a linear recurrence $S_t=a_tS_{t-1}+c_t$ with known $a_t=\eta_t$ and $c_t=-\theta_tu_t$. Two consecutive steps compose into one step of the same form: applying $(a_1,c_1)$ then $(a_2,c_2)$ equals one step with $(a_2a_1,\ a_2c_1+c_2)$. That combine is associative, so a **parallel scan** (a prefix computation that combines neighbours in rounds) finds every $S_t$ in about $\log_2 b$ rounds.

**Animation: Momentum for a 4-token chunk by parallel scan**
1. A 4-token variant of the scalar toy above: values 2, 2, -2, -2 read at chunk-start M_0 = 0 give gradients -2, -2, 2, 2, so inputs c_t = -0.4 x grad. The momentum eta_t drops to 0.1 at token 3, the context switch.
2. Round 1: every element combines with its left neighbour. Element 2 becomes (0.5 x 0.5, 0.5 x 0.8 + 0.8) = (0.25, 1.2); element 3 becomes (0.05, 0.1 x 0.8 - 0.8) = (0.05, -0.72); element 4 becomes (0.05, -1.2).
3. Round 2: every element combines with the element two to its left. Element 3 becomes (0.025, 0.05 x 0.8 - 0.72) = (0.025, -0.68); element 4 becomes (0.0125, 0.05 x 1.2 - 1.2) = (0.0125, -1.14).
4. Two rounds, and the input parts equal the sequential S_t = 0.8, 1.2, -0.68, -1.14. The decay part says how much of an incoming S_0 survives, so the chunk's result is A_t x S_0 + C_t.

> **warn:** Surprise is not a separate score or probability the model predicts. It is the inner-loss gradient itself, the same quantity a TTT step already uses. Likewise $\eta_t$ here is momentum *inside the memory's inner loop*; it has nothing to do with the outer optimizer that trains the network (AdamW: Adam, which scales each parameter's step by running averages of its gradient and squared gradient, with weight decay applied separately).

> **key:** Titans' memory update = gradient descent with momentum (carry surprise forward) and weight decay (forget), all gated per token. Momentum keeps writing after a surprising event; forgetting keeps a fixed-size memory from overflowing.

**Quiz:** In the Titans update, the model sets alpha_t close to 1 at some token. What does that do?
A. Writes this token's value with maximum strength
B. Clears almost all of the memory before adding the current update
C. Freezes the memory so this token is ignored
D. Carries all of the previous surprise into this step

*Answer:* B. Clears almost all of the memory before adding the current update. alpha_t multiplies the old memory by (1 - alpha_t). Near 1 that wipes the memory, which is useful at a hard context boundary. Write strength is theta_t; carrying past surprise is eta_t.

**Quiz:** Which change would you expect to hurt the Titans neural memory most, according to the paper's ablation?
A. Removing the persistent memory tokens
B. Removing the 1D convolutions after the projections
C. Removing weight decay (the forget mechanism)
D. Replacing SiLU with GELU in the projections

*Answer:* C. Removing weight decay (the forget mechanism). Table 5: without weight decay perplexity rises from 27.01 to 29.04, the largest drop, with momentum next (28.98). Persistent memory matters least (27.63). The activation swap was not tested, so the paper gives no evidence for it. SiLU multiplies x by sigmoid of x, a smooth ReLU-like curve much like GELU.

**Quiz:** Why does Titans take every gradient in a chunk at the chunk-start memory before running the momentum scan, instead of scanning the exact token-by-token rule?
A. The scan only works on scalars, and fixing the memory makes it scalar
B. In the exact rule each gradient depends on the memory just written, so the inputs to the recurrence are not known in advance; fixing them at M_0 turns it into a linear recurrence with known inputs
C. Momentum is undefined inside a chunk, so it must be switched off there
D. Taking gradients at M_0 makes the result identical to the exact rule

*Answer:* B. In the exact rule each gradient depends on the memory just written, so the inputs to the recurrence are not known in advance; fixing them at M_0 turns it into a linear recurrence with known inputs. A scan needs a linear recurrence whose inputs are already known. The exact gradient at token t needs M_(t-1), which depends on all earlier updates, so it is not. The chunk approximation, the same one TTT's mini-batches make, computes all u_t at M_0 in parallel. It changes the result, which is why chunk size is a quality knob.

## Lesson 6: Titans' three architectures, worked one segment at a time

A memory you can read and write is not yet a model. Titans pairs it with attention, and *where* the memory sits changes what each token can see. This lesson follows one toy sequence through all three designs: 12 tokens $x_1,\dots,x_{12}$, segments of 4 tokens (segment 1 is $x_1$ to $x_4$, segment 2 is $x_5$ to $x_8$, segment 3 is $x_9$ to $x_{12}$), $N_p = 2$ persistent tokens $p_1, p_2$, and a memory with one layer, so it is a matrix trained by lesson 5's rule.

A neural memory alone is a full sequence layer, but Titans argues for pairing it with attention. Attention is precise but limited to its window, so it acts as **short-term memory**. The neural memory keeps learning from everything it has seen, so it acts as **long-term memory**. A third piece, **persistent memory**, is a set of $N_p$ learned tokens prepended to the input: they hold knowledge about the task, do not depend on the input, and do not change at test time.

**Animation: Three ways Titans wires memory and attention together**
1. The pieces: attention as precise short-term memory, the neural memory as long-term memory, and persistent memory, a few learned data-independent tokens that hold task knowledge and stay fixed at test time.
2. Memory as Context (MAC): split the sequence into segments. Query the memory with the segment, prepend the memory output h_t and the persistent tokens, run full attention inside the segment, then use its output to update the memory and gate the final output.
3. Memory as Gate (MAG): no segmenting. Sliding-window attention (with the persistent prefix) and the memory read the same input in parallel, and a nonlinear gate mixes their outputs.
4. Memory as Layer (MAL): the common hybrid stack. The memory layer processes the input (with persistent prefix) and sliding-window attention runs on its output. Simplest, but each layer limits the next.

**Memory as Context (MAC)** processes one segment at a time, in four steps. For segment 2, with $\mathcal{M}_1$ the memory after segment 1:

1. **Retrieve.** Project each segment token to a query $q = xW_Q$ and read the memory without changing it: $h = \mathcal{M}^*_1(q)$, one retrieved vector per token here.
2. **Attend.** Build the attention input $[p_1, p_2 \mid h_5,\dots,h_8 \mid x_5,\dots,x_8]$, 10 tokens, and run attention over it to get $y$.
3. **Write.** Update the memory with the attention output: $\mathcal{M}_2 = \mathcal{M}_1(y)$, meaning gradient steps of lesson 5's rule on keys and values projected from $y$.
4. **Gate.** Read the updated memory with $y$ and combine: $o = y \otimes \mathcal{M}^*_2(y)$, where $\otimes$ is a learned gate.

$$
h_t=\mathcal{M}^*_{t-1}(q_t),\quad \tilde S^{(t)}=[p_1\,\cdots\,p_{N_p}]\,\|\,h_t\,\|\,S^{(t)},\quad y_t=\mathrm{Attn}(\tilde S^{(t)}),\quad \mathcal{M}_t=\mathcal{M}_{t-1}(y_t),\quad o_t=y_t\otimes\mathcal{M}^*_t(y_t)
$$
*Equations 21 to 25 of the Titans paper, where t indexes segments and S^(t) is segment t. The star marks a read that does not update the memory; || is concatenation.*

**Animation: MAC: what each token of segment 2 can attend to**
1. Rows are the queries of segment 2, columns the 10 attention inputs. A filled cell means the row's token can attend to that column.
2. The 2 persistent tokens are visible to every row: learned, input-independent, the same for every segment. The paper also credits them with soaking up the attention that causal masks pile onto the first positions.
3. The retrieved memory tokens h5 to h8 are a prefix every row can see, as the paper's Figure 3a draws them. They carry segment 1, compressed into M_1.
4. Inside the segment, attention is causal: x6 sees x5 and x6, never x7. Exact recall reaches only 4 tokens back; anything older must come through h.

> **warn:** Equation 21 forms the retrieved tokens from the whole segment's queries, $q_t = S^{(t)}W_Q$, one per segment token, but Figure 3a's caption counts a separate number $N_l$ of long-term memory tokens and draws them as columns every row can see. Read literally, if $x_5$ may attend to $h_8$ it sees something computed from $x_8$, a later token, and the paper never says how this is masked. A causal language model must make sure no retrieved token carries a later token's information.

**Animation: MAC over three segments: each segment waits for the last write**
1. Segment 1: read M_0 (the learned initial memory), attend over [p | h | x1..x4], write the attention output into the memory, then gate. After this M_1 holds x1 to x4 in compressed form.
2. Segment 2 can only start its read once M_1 exists. Its retrieved tokens carry segment 1; its write adds x5 to x8, so M_2 holds compressed x1 to x8.
3. Segment 3: x12 attends exactly to x9 to x12 and reaches x1 only through h, read from M_2. Segments run one after another; inside a segment, attention and the chunked memory update are parallel.

Why write $y$ instead of the raw tokens? The paper's argument is that attention, seeing both the retrieved past and the current segment, decides what is worth storing, so not every token has to go into a fixed-size memory. At test time the persistent tokens stay fixed, the attention weights stay fixed (attention still learns in context), and only the memory keeps updating.

**Memory as Gate (MAG)** does not segment the input. Two branches read the same sequence, with the persistent tokens prepended: sliding-window attention with a window of 4, the precise short-term memory, and the neural memory updated token by token, which the paper calls a fading memory. Their outputs are combined by a gate, $o = y \otimes \mathcal{M}(\tilde x)$. In the paper's experiments both outputs are normalized with learnable vector weights and then passed through a nonlinearity before mixing.

**Animation: MAG: the window sees 4 tokens, the memory sees all**
1. The attention branch: persistent tokens plus a sliding window of 4 (each token and the 3 before it). x12 sees x9 to x12 exactly; x3 to x8 are gone from its window.
2. Simplified picture of the memory branch, with a constant forget gate of 0.1: older tokens still reach each row, fading by 0.9 per step outside the window. The real reach runs through a learned nonlinear memory, as in the paper's Figure 3b.
3. Row x12 in the gated sum: exact attention to the last 4 tokens plus a compressed, fading view of everything older. The gate decides per token how much of each to use.

**Memory as Layer (MAL)** is the familiar hybrid stack: the memory layer reads the input with the persistent prefix, $y = \mathcal{M}(\tilde x)$, and sliding-window attention runs on its output, $o = \text{SW-Attn}(y)$. The paper builds it like H3, an earlier hybrid design, with the memory in place of the recurrent layer. The authors name the drawback: each layer can only use what the layer below passed up, so attention cannot consult the raw past next to the memory. The prerequisite course's last lesson shows how production hybrids choose the ratio and placement of such layers.

**What reaches token 12 from token 1?**

- **MAC**: $x_1$ was written into the memory after segment 1, as part of $y$. $x_{12}$ gets it only through the retrieved $h$ read from $\mathcal{M}_2$. Attention per token spans $N_p$ + retrieved tokens + at most one segment, here at most 10 inputs.
- **MAG**: the window covers $x_9$ to $x_{12}$, so $x_1$ arrives only through the memory branch, which has absorbed every token up to $x_{12}$. Attention per token spans $N_p$ plus the window, here 6 inputs.
- **MAL**: attention at $x_{12}$ sees the memory layer's outputs for $x_9$ to $x_{12}$, each already carrying compressed $x_1$. Same window cost as MAG, plus one memory pass that the attention must wait for.

In all three, exact recall of $x_1$ is gone; what survives is whatever the memory stored.

In the paper's language-modeling runs (340M to 760M parameters, 15B or 30B tokens of FineWeb-Edu, educational web pages filtered from the FineWeb web crawl) all three Titans hybrids beat the authors' Transformer++ (a Transformer built with the Llama architecture's modern components) and recurrent baselines. At 760M, perplexity on WikiText (Wikipedia articles) was 25.21 for Transformer++, 21.18 for Gated DeltaNet, 20.04 for the memory alone, 19.93 for MAC, 18.61 for MAG and 19.07 for MAL. MAC did best on long-dependency tasks. These are one group's runs at small scale; treat them as evidence for the mechanism, not a ranking. The next chart is a needle-in-a-haystack test from the RULER long-context benchmark, in its word-needle variant: one fact (the needle) is hidden in long filler text, and the model must retrieve it.

**Animation: Single needle in a haystack (S-NIAH-W, accuracy %)**
1. 2K tokens. Numbers are from the Titans paper's Table 2 (RULER benchmark, the paper's own small models). Already a spread: TTT 78.8, Mamba2 42.2, DeltaNet 46.2, Titans LMM 90.4, MAC 98.2.
2. 4K tokens: TTT falls to 28.0, Mamba2 to 4.2, DeltaNet to 20.0. Titans LMM holds 89.4, MAC 98.2.
3. 8K tokens: TTT 4.4, Mamba2 0.0, DeltaNet 1.6, Titans LMM 85.8, MAC 95.6.
4. 16K tokens: the three baselines are at 0.0; Titans LMM 80.6, MAC 95.2. The authors credit forgetting and momentum versus TTT, and deep memory plus the ability to remove memories versus Mamba2.

The same paper reports Titans scaling past a 2M-token context window with higher needle-in-haystack accuracy than baselines. The paper's efficiency section is candid about cost: the memory module trained slightly slower than Mamba2 and Gated DeltaNet, partly because of Mamba2's highly optimized kernel, while MAL was faster than the baselines because most of its work is FlashAttention, a fused attention kernel that works on tiles in fast on-chip memory and never writes the full attention matrix to GPU memory.

> **warn:** Every number here is one group's runs at 760M parameters or less. A later public reimplementation (lesson 8) found the full model did not always beat its baselines, while the memory itself consistently helped over attention-only variants.

**Quiz:** In MAC, why does segment 3's attention not see the memory update made from segment 3's own tokens?
A. Because the memory is read before the segment is written: h comes from M_2, and the write that adds segment 3 happens after attention
B. Because MAC never writes segment tokens into the memory
C. Because persistent tokens block the memory during segment 3
D. Because the memory is only updated at the end of the sequence

*Answer:* A. Because the memory is read before the segment is written: h comes from M_2, and the write that adds segment 3 happens after attention. MAC's order is retrieve, attend, write, gate. Retrieval reads M_(t-1), from before the segment, so attention combines the compressed past with the exact current segment. Only the final gate reads the freshly written M_t.

**Quiz:** In Titans (MAC) at test time, which part keeps changing its weights as the input streams in?
A. The persistent memory tokens
B. The attention projections W_Q, W_K, W_V
C. All three, since Titans fine-tunes itself at test time
D. The neural long-term memory M

*Answer:* D. The neural long-term memory M. The paper is explicit: persistent memory parameters stay fixed because they encode task knowledge, the attention weights are fixed in-context learners, and only the long-term memory keeps learning (memorizing) at test time.

**Quiz:** In MAG with a window of 4, the model must answer a question about a name that appeared in token 1 while it is at token 12. Which path can carry the name?
A. The sliding-window attention, because the persistent tokens extend its window
B. Neither: MAG can only use the last 4 tokens
C. Only the neural memory branch, which has been trained on every token so far
D. The gate, which stores the earliest tokens separately

*Answer:* C. Only the neural memory branch, which has been trained on every token so far. The window covers x9 to x12, and persistent tokens are fixed learned vectors that know nothing about this input. The memory branch has taken a gradient step on every token from x1 on, so it is the only route, and it carries x1 only as well as the memory stored it.

## Lesson 7: Large-chunk TTT, one map of the design space, and the costs

Lesson 3 ended on a hardware problem: small fast weights updated every 16 tokens leave a GPU mostly idle. Small chunks keep the inner loop close to online gradient descent but waste the hardware. This lesson follows the fix that goes the other way, chunks of thousands of tokens, then places every model in this course on one map and collects the costs.

**Large chunks instead of small ones.** *Test-Time Training Done Right* (LaCT, Zhang et al., 2025) attacks the hardware problem from lesson 3. It updates fast weights once per chunk of 2K to 1M tokens, uses window attention to model order inside each chunk, and spends the saved efficiency on a much bigger state: a SwiGLU MLP fast weight (its hidden layer is a SiLU-activated projection multiplied elementwise by a second linear projection that acts as a gate) up to 40% of the model's parameters, versus 0.1% to 5% in earlier designs. It replaces weight decay with L2 normalization of the updated weights, can use the Muon optimizer for the inner update (Muon replaces each update matrix with the nearest orthogonal matrix, computed with a few Newton-Schulz iterations, so all directions move by similar amounts), and reports up to 70% GPU utilization on A100s in a few dozen lines of PyTorch.

LaCT's chunk order also changes what the memory can see. If a chunk applies the weights before updating on itself, a token's TTT output only reflects earlier chunks, never its chunk-mates. That shifted block-causal pattern avoids leaking future tokens in language modeling, and it is exactly why local attention is needed inside each chunk.

**Animation: LaCT on 8 tokens in chunks of 4: which tokens each output depends on**
1. Update then apply: each chunk first trains W on its own 4 tokens, then reads W with its queries. Token 1's output depends on tokens 2 to 4, which are in its future. Fine for a set of image tokens, a leak for language.
2. Apply then update (the shifted block-causal order): queries read W before the chunk trains on itself. Tokens 1 to 4 see only W_0; tokens 5 to 8 see chunk 1. No leak, but no token sees its own chunk-mates.
3. Sliding-window attention with window = chunk size = 4: each token sees itself and the 3 before it, exactly, wherever the chunk boundary falls.
4. Together they cover every earlier token: token 5 gets tokens 1 to 4 from the fast weights and 2 to 5 from the window; token 8 gets 1 to 4 and 5 to 8. The window carries order and nearby detail, the fast weights carry the far past.

**Why Muon suits big fast-weight updates.** A chunk's gradient sums thousands of per-token outer products, and such sums tend to be dominated by a few directions. Muon replaces the update $g = USV^\top$ (its singular value decomposition) with approximately $UV^\top$: same directions, every singular value pushed toward 1, so weak directions move as much as strong ones. It gets there with a few Newton-Schulz iterations, which are only matrix multiplies. LaCT adds a practical reason: since Muon removes the update's overall scale, the per-token learning rates only say how important tokens are relative to each other within a chunk. Keller Jordan's Muon write-up (in the sources) explains the iteration and its tuned coefficients; here is what it does to one 2 by 2 update.

```
import numpy as np
np.set_printoptions(precision=3)
g = np.array([[3.0, 1.0], [1.0, 1.0]])    # a chunk's gradient
print(np.linalg.svd(g)[1])                 # [3.414 0.586]: one strong direction
X = g / np.linalg.norm(g)                   # Frobenius norm: singular values in [0, 1]
for _ in range(5):                          # Muon's tuned quintic Newton-Schulz step
    A = X @ X.T
    X = 3.4445 * X + (-4.7750 * A + 2.0315 * A @ A) @ X
print(np.linalg.svd(X)[1])                 # [1.044 0.715]
print(X.round(3))                          # [[ 0.763 -0.116]
                                            #  [-0.116  0.996]]
```
*Run with NumPy. The singular values go from a ratio of 5.8 to about 1.5. Exact orthogonalization would give U V-transpose, here the identity; Muon's tuned coefficients trade that precision for speed and land in roughly 0.7 to 1.3, the range they were tuned for.*

**Real uses beyond text.** LaCT adapted a 14-billion-parameter video diffusion transformer into an autoregressive generator for sequences up to 56K visual tokens, and ran novel view synthesis (rendering a scene from camera angles not in the input images) with more than a million tokens of context. *One-Minute Video Generation with Test-Time Training* (CVPR 2025, the Computer Vision and Pattern Recognition conference) added TTT layers to a pre-trained 5B Transformer to generate one-minute cartoons from storyboards. In a human evaluation of 100 videos per method it led Mamba 2, Gated DeltaNet and sliding-window baselines by 34 Elo points. Elo, the chess rating system, turns pairwise human preferences into scores; a 34-point lead means winning about 55% of head-to-head comparisons.

**One map for all of these.** The Miras paper (*It's All Connected*, 2025) describes every model in this course with four choices:

1. **Memory architecture**: vector, matrix, or MLP.
2. **Attentional bias** (the inner objective): dot-product similarity for linear attention, L2 regression for DeltaNet, TTT and Titans.
3. **Retention gate** (forgetting): none for DeltaNet and TTT, an L2-style decay for Gated DeltaNet and Titans.
4. **Memory learning algorithm**: gradient descent, or gradient descent with momentum for Titans.

> **warn:** Common failure modes: (1) Wall-clock, not FLOPs, is the bottleneck. The TTT paper reports that TTT-MLP still faces challenges in memory I/O, and Titans' throughput falls roughly linearly with memory depth. (2) Inner learning rates that are too large make the memory diverge (lesson 2). (3) Without forgetting, a fixed-size memory overflows on long inputs. (4) Most published comparisons use models under 1.5B parameters.

> **key:** Learned memory turns the state of a recurrent layer into a model trained online. You choose its architecture, objective, forgetting and optimizer; you pay for expressiveness in wall-clock time, and you still pair it with attention for exact local recall.

**Quiz:** You build a LaCT language model with 2048-token chunks and apply-then-update ordering, but you delete the window attention to save compute. What breaks?
A. Nothing; the fast weights still see every earlier token
B. Within a chunk, a token's TTT output only reflects earlier chunks, so tokens cannot use their nearby chunk-mates through the TTT layer
C. Future tokens leak into the past, so training loss looks too good
D. The model becomes quadratic in sequence length

*Answer:* B. Within a chunk, a token's TTT output only reflects earlier chunks, so tokens cannot use their nearby chunk-mates through the TTT layer. With apply-then-update, all queries in a chunk read the weights from the end of the previous chunk. That prevents leakage but means up to 2047 preceding tokens in the same chunk are invisible to the TTT layer. LaCT adds local window attention exactly to cover that within-chunk context.

**Quiz:** A LaCT chunk produces a fast-weight gradient whose singular values are 50, 2 and 0.1. After the Muon update, roughly how do the three directions compare?
A. They keep their 500 to 1 ratio, only the overall scale changes
B. The weakest direction is dropped, like a low-rank approximation
C. Only the strongest direction is kept, since the others are noise
D. All three move by similar amounts, because Muon pushes every singular value toward 1

*Answer:* D. All three move by similar amounts, because Muon pushes every singular value toward 1. Muon keeps the singular vectors U and V and replaces the singular values with values near 1, so a direction with a tiny gradient moves about as far as the dominant one. That is the opposite of a low-rank approximation, and the overall scale is set by the learning rate instead of the gradient's size.

## Lesson 8: After Titans: better objectives, optimal solvers, and replication

Lesson 7's map has four dials: memory architecture, attentional bias (the inner objective), retention (forgetting) and the memory's optimizer. Most work since Titans turns the objective and the optimizer: *what* the memory is trained to fit, and *how well* it fits it. Each idea below is tried on lesson 2's three writes, where the delta rule with $\eta = 1$ left key 1 = (1, 0) reading exactly (0, 2) but let key 2 = (0.6, 0.8) drift to (-1.408, 1.456) instead of (-1, 1).

**ATLAS: fit a window, not just the last token.** Behrouz et al. (2025) point out that every update so far optimizes the memory only for the newest token. Their **Omega rule** trains it on the last $c$ tokens at once, each weighted by an input-dependent gate $\gamma_i^{(t)} \in [0, 1]$ that can prune a token from the window. With $c = 1$ it is the delta rule; with $c$ equal to the whole context it is global least squares. The model built on it, OmegaNet, also passes keys and queries through a polynomial feature map $\phi$ (all products of coordinates up to some degree), which raises how many associations a memory of a given size can store. ATLAS then swaps gradient descent for Muon on the memory's momentum, and the number of Newton-Schulz steps becomes a knob for test-time compute.

$$
\min_{\mathcal{M}}\ \sum_{i=t-c+1}^{t}\gamma_i^{(t)}\,\big\|\mathcal{M}(\phi(k_i))-v_i\big\|_2^2,\qquad \mathcal{M}_t=\alpha_t\mathcal{M}_{t-1}-\nabla\!\!\sum_{i=t-c+1}^{t}\gamma_i^{(t)}\big\|\mathcal{M}(\phi(k_i))-v_i\big\|_2^2
$$
*The Omega objective over a window of c tokens and OmegaNet's gradient step on it (the paper's Equations 9 and 10). ATLAS replaces that step with Muon applied to a momentum of these window gradients.*

**Predict:** Run the three writes with an Omega window of $c = 2$, all gates 1, and $\eta = 1$. At write 3 the window holds writes 2 and 3. Will key 2 end up closer to (-1, 1) than with the delta rule?

*Answer:* No, it changes nothing: key 2 still reads (-1.408, 1.456). With unit keys and $\eta = 1$, write 2 stored its pair exactly, so at write 3 its term in the window has zero error and zero gradient. The window helps when single writes are incomplete. With $\eta = 0.5$ the delta rule leaves key 1 at (0.26, 1.355) and key 2 at (-0.356, 1.037), total loss 0.450; the Omega window revisits write 2 and gets (0.18, 1.54) and (-0.756, 1.212), total 0.174.

**MesaNet: solve the regression exactly.** Von Oswald et al. (2025) go further than a window: at every step the Mesa layer finds the best linear memory for *all* past pairs, weighted by forget gates and pulled toward zero by a learned diagonal regularizer $\Lambda$, the same at every step (a ridge regression). Because the loss is quadratic, that needs only two running sums, $G_t$ of $v k^\top$ and $H_t$ of $k k^\top$, not the tokens themselves. Reading is solving a linear system, done with a few conjugate gradient (CG) steps, an iterative solver that needs only matrix-vector products. There is no inner learning rate left to tune: the memory is optimal for its objective at every token. With 0 CG steps the layer reduces to gated linear attention, and with $k$ steps it costs roughly $k$ times the FLOPs of gated linear attention. A chunkwise parallel form makes it trainable, and the paper reports results up to the billion-parameter scale.

$$
G_t=\gamma_tG_{t-1}+\beta_t\,v_tk_t^\top,\qquad H_t=\gamma_tH_{t-1}+\beta_t\,k_tk_t^\top,\qquad o_t=G_t\,(H_t+\Lambda)^{-1}q_t
$$
*The Mesa layer: gamma_t is a forget gate, beta_t an input gate, and the inverse is never formed; CG solves (H_t + Lambda) x = q_t for each query. Longhorn (prerequisite course, lesson 7) solves a similar quadratic exactly, but only for the newest pair.*

**Animation: Lesson 2's three writes under four update rules: retrieval loss**
1. Key 2, correct value (-1, 1), loss one half the squared error. Both Mesa rows (regularizer set to 0 for this toy) read it exactly: least squares fits two independent keys perfectly. Delta with eta 1 leaves 0.187.
2. Key 1, whose latest value is (0, 2). Mesa without forgetting averages the two values written to it, (2, 1) and (0, 2), and reads (1, 1.5): loss 0.625. Optimal regression treats a changed fact as noise.
3. With forget gate 0.5 the older write counts a quarter as much and key 1 reads (0.4, 1.8). The learning-rate question is gone, but the forget gate now decides how fast old facts give way.

**Miras's three variants change the objective and the retention.** All three use a 2-layer MLP memory with LayerNorm and a residual, and plain gradient descent:

- **Moneta**: an $\ell_p$ attentional bias, $\|\mathcal{M}(k)-v\|_p^p$, with a retention that mixes an $\ell_q$ penalty and the usual L2 one; the paper uses $p = 3$, $q = 4$.
- **Yaad**: a Huber loss, squared error for small errors and absolute error beyond a threshold $\delta_t$, with retention equivalent to Titans' forget gate.
- **Memora**: plain L2 loss, but KL-divergence retention, which turns the update into $W_t=\mathrm{Softmax}(\alpha_t\log W_{t-1}-\eta_t\nabla\ell)$ and keeps the weights on a (scaled) probability simplex, non-negative and summing to a constant, to avoid numerical instabilities.

In the paper's language modeling and reasoning results, Yaad and Memora are close and Moneta is slightly behind.

Why a robust loss changes what gets stored: take the scalar memory reading 1.456 for some key, and a single outlier token that says 9. The squared-error step with $\eta = 1$ and a unit key moves the memory all the way to 9: one odd token overwrites the fact. Yaad's rule switches to an absolute-error step when the error exceeds $\delta_t$, and that step's size, $\eta\,\delta_t$ along the key, does not grow with the error. With $\delta = 1$ the memory moves to 2.456 and the next normal tokens can pull it back. The paper's own image is a coping mechanism: the memory declines to store extreme events at full strength.

**What replication found.** Titans was released without public code. *Titans Revisited* (Di Nepi, Siciliano and Silvestri, 2025) is a lightweight public reimplementation, focused on MAC, tested on masked language modeling, time-series forecasting (on the same dataset as the original paper, for direct comparison) and recommendation, a domain the original did not cover. Their findings: Titans did not always beat established baselines, mainly because of chunking; larger chunks helped but cost more compute; the neural memory consistently improved over attention-only variants; persistent tokens alone had negligible or slightly negative effect; and updating only the memory at test time with the backbone frozen did not produce meaningful test-time learning. They also list details the original paper leaves open, such as whether the output after concatenating memory and persistent tokens keeps all tokens or is projected back to the chunk size, and whether MAC blocks stack.

**Nested Learning.** The same Google group later generalized the view in *Nested Learning: The Illusion of Deep Learning Architectures* (Behrouz et al., 2025): a model is a set of nested optimization problems, each compressing its own stream of context. Optimizers fit the frame too: the paper argues that SGD with momentum and Adam are associative memories that compress past gradients, which is the same move this course made for sequence layers, and it builds a continual-learning model called Hope on that idea. It is a framing paper; treat its claims as a research direction rather than settled results.

**Animation: Where each successor turns the dials**
1. The course so far: the delta rule is one gradient step on a linear memory; TTT allows any model; Titans adds momentum and a forget gate. All three take first-order gradient steps on the newest token or mini-batch.
2. Objective: ATLAS fits a window of recent tokens (Omega rule); Moneta and Yaad replace squared error with lp and Huber losses.
3. Retention: Memora swaps the L2 forget gate for KL retention that keeps weights on a simplex. Yaad keeps Titans' gate.
4. Optimizer: ATLAS uses Muon on the momentum; MesaNet skips the step size entirely and solves the regularized least squares at every token.

> **key:** The successors keep the frame (a memory trained on a key-value loss as the sequence streams) and change what it fits and how well. A window or an exact solve protects earlier writes; a robust loss protects against outliers; forgetting decides how fast a changed fact wins. None of it is settled at scale.

**Quiz:** A document says "the meeting is in room 4" and later "the meeting moved to room 9", both stored under the same key. Which memory is most likely to answer with a blend of the two?
A. A Mesa layer with no forgetting (gamma = 1)
B. A delta-rule memory with a unit key and eta = 1
C. A Mesa layer with a strong forget gate
D. Titans with alpha near 1 at the second statement

*Answer:* A. A Mesa layer with no forgetting (gamma = 1). Exact least squares over all past pairs with equal weights finds the average of conflicting values for one key, as the three writes showed: (1, 1.5) for values (2, 1) and (0, 2). The delta rule with eta x |k|^2 = 1 overwrites exactly, a strong forget gate downweights the old fact, and alpha near 1 wipes the old memory before writing.

**Quiz:** A memory keeps getting corrupted by rare tokens with huge values (say, a burst of numbers in a table). Which Miras variant targets this directly?
A. Moneta, because the l3 loss grows faster for large errors
B. Memora, because KL retention keeps weights on a simplex
C. Yaad, because the Huber loss caps how far one large error can move the memory
D. None; only a forget gate can help

*Answer:* C. Yaad, because the Huber loss caps how far one large error can move the memory. Huber is squared error for small errors and absolute error beyond delta_t, so the step size stops growing with the error and one outlier cannot drag the memory all the way to its value. An l3 loss does the opposite, weighting large errors even more, and KL retention is about how weights are kept and forgotten, not about outliers.

**Quiz:** What did the Titans Revisited reimplementation conclude?
A. Titans' published numbers reproduced exactly on the original benchmarks
B. The full model did not always beat baselines, mostly because of chunking, but the neural memory consistently helped over attention-only variants
C. The neural memory never helped, so the gains came from persistent tokens
D. MAG was best on every task they tried

*Answer:* B. The full model did not always beat baselines, mostly because of chunking, but the neural memory consistently helped over attention-only variants. Their reimplementation, run mostly on different tasks, found chunking was the main source of degradation, the memory helped consistently, and persistent tokens alone did little. They focused on MAC, so they make no claim about MAG versus the other variants.

## Sources

- [Sun et al. (2024), Learning to (Learn at Test Time): RNNs with Expressive Hidden States](https://arxiv.org/abs/2407.04620)
- [Behrouz, Zhong, Mirrokni (2024), Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663)
- [Zhang et al. (2025), Test-Time Training Done Right (LaCT)](https://arxiv.org/abs/2505.23884)
- [Behrouz et al. (2025), It's All Connected (Miras)](https://arxiv.org/abs/2504.13173)
- [Dalal et al. (2025), One-Minute Video Generation with Test-Time Training](https://arxiv.org/abs/2504.05298)
- [Yang, Kautz, Hatamizadeh (2024), Gated Delta Networks](https://arxiv.org/abs/2412.06464)
- [Schlag, Irie, Schmidhuber (2021), Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174)
- [Official TTT-LM PyTorch code](https://github.com/test-time-training/ttt-lm-pytorch)
- [Di Nepi, Siciliano, Silvestri (2025), Titans Revisited: A Lightweight Reimplementation and Critical Analysis](https://arxiv.org/abs/2510.09551)
- [Behrouz et al. (2025), Atlas: Learning to Optimally Memorize the Context at Test Time](https://arxiv.org/abs/2505.23735)
- [von Oswald et al. (2025), MesaNet: Sequence Modeling by Locally Optimal Test-Time Training](https://arxiv.org/abs/2506.05233)
- [Behrouz et al. (2025), Nested Learning: The Illusion of Deep Learning Architectures](https://arxiv.org/abs/2512.24695)
- [Sun et al. (2019), Test-Time Training with Self-Supervision for Generalization under Distribution Shifts](https://arxiv.org/abs/1909.13231)
- [Akyurek et al. (2024), The Surprising Effectiveness of Test-Time Training for Few-Shot Learning](https://arxiv.org/abs/2411.07279)
- [Ba et al. (2016), Using Fast Weights to Attend to the Recent Past](https://arxiv.org/abs/1610.06258)
- [Keller Jordan (2024), Muon: An optimizer for hidden layers in neural networks](https://kellerjordan.github.io/posts/muon/)
