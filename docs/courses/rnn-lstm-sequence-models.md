# Sequence models before transformers: RNNs, LSTMs, GRUs, seq2seq

Build recurrent networks from one hidden state up: backprop through time, why gradients vanish, how LSTM and GRU gates fix it, encoder-decoders, beam search and the attention that led to Transformers.

ML foundations · Foundation · 14 lessons · about 150 minutes · https://devdump.katkode.com/courses/rnn-lstm-sequence-models

Why it matters: Recurrence, vanishing gradients and the first attention mechanism explain why transformers won and why state-space models bring recurrence back.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md)

## What you will learn

- Compute a vanilla RNN's forward pass and its BPTT gradients by hand for a few steps
- Explain why the gradient to a state k steps back vanishes or explodes, and why clipping fixes only one
- Trace one LSTM and one GRU step and explain why the cell path preserves gradients
- Choose stacking, bidirectionality, dropout placement and packing correctly for a task
- Explain how seq2seq trains with teacher forcing and decodes with greedy or beam search
- Compute Bahdanau attention weights and a context vector for one decoder step
- Explain why Transformers replaced RNNs for training and why fixed-state recurrence returned

## Lesson 1: Why sequences need memory: windows, positions and a running state

Read this review one word at a time: *the plot was not, for once, bad*. Whether it is praise depends on the word **not**, five words before **bad**. A model that reads text, audio or sensor readings has the same problem everywhere: the meaning of the current item depends on items that came earlier, sometimes much earlier, and inputs come in different lengths.

The networks from the Neural networks and backpropagation course take a **fixed-size** vector in and give a fixed-size vector out. This lesson tries the two obvious ways to feed them a sequence, sees both fail, and arrives at the idea this whole course builds on: carry a small **state** forward and update it at every step with the same rule.

**Attempt 1: a sliding window.** Feed the network the last $k$ words, concatenated into one vector. Early feed-forward neural language models worked this way, and so do n-gram counts. The window has a hard horizon: anything more than $k$ steps back is invisible. With $k = 3$, when the model reaches *bad* it sees only *for*, *once* and a comma, and the word *not* has already fallen out.

**Animation: A 3-word window cannot see the word that flips the meaning**
1. The window covers the three words before 'bad'. The word 'not' sits at position 3, outside the window, so a window model has no way to know the sentence is negated.
2. Widening the window to 5 words catches 'not' here, but the next sentence can put the negation 10 words back. Every fixed k has a sentence it cannot read.
3. A running state instead: one number s that becomes 1 once 'not' has been seen and stays 1. At 'bad' the state still remembers, however far back 'not' was.

**Attempt 2: one input slot per position.** Pad every sentence to some maximum length, say 50 words, and feed all 50 word vectors to one big layer. Now nothing is out of reach, but two things break. Sentences longer than 50 cannot be read at all. And every position has its own weights, so what the network learns about *not ... bad* at positions 3 and 8 says nothing about the same pattern at positions 20 and 25: it must learn it again at every offset, from separate examples.

**Attempt 3: a state updated by a shared rule.** Keep a vector $h$, the **hidden state**, that summarizes everything read so far. At each step $t$ combine the old state with the new input to get the new state, $h_t = f(h_{t-1}, x_t)$, using the **same function $f$ and the same weights at every step**. In the figure the state is one number and $f$ is hand-written (become 1 when the word is *not*). A recurrent neural network (RNN) learns $f$ from data instead.

This fixes both failures: the state can carry information across any distance, and because the weights are shared across time, a pattern learned at one position applies at every position and to lengths never seen in training. Goodfellow, Bengio and Courville's *Deep Learning* (chapter 10) names exactly this parameter sharing as what lets a recurrent model generalize across positions and sequence lengths.

> **key:** A recurrent network reads a sequence one item at a time, keeps a fixed-size hidden state, and applies the same learned update at every step. Sharing the update across time is what lets one set of weights handle any length.

> **warn:** A running state is not free memory. The state has a fixed size, so a long input must be compressed into it, and the training signal has to travel back through every update to teach the network what to keep. Both limits drive the rest of this course: gates in lessons 7 to 9, attention in lesson 13.

**Quiz:** A model reads 3-word windows. It is trained on sentences where 'not' is always 1 or 2 words before the adjective it negates. At test time 'not' appears 4 words earlier. What happens?
A. It cannot see 'not' at all when it reads the adjective, so it cannot use it
B. It handles it, because it learned what 'not' means
C. It sees 'not' but with smaller weight
D. It fails only if the sentence is longer than the training sentences

*Answer:* A. It cannot see 'not' at all when it reads the adjective, so it cannot use it. A window model's input at the adjective is just the last 3 words. A word 4 steps back is not in the input vector, so no learned weight can use it. A recurrent model could, because its state can carry 'not' forward.

**Quiz:** Why does a recurrent network use the same weights at every time step instead of separate weights per position?
A. To make each step faster on a GPU
B. Because separate weights would make backpropagation impossible
C. So that a pattern learned at one position works at every position and any sequence length
D. To keep the hidden state from growing

*Answer:* C. So that a pattern learned at one position works at every position and any sequence length. Sharing ties every position to the same rule, which is both fewer parameters and generalization across positions and lengths. Separate per-position weights are trainable but must relearn each pattern at each offset and cannot handle longer inputs.

## Lesson 2: The recurrent step: one hidden state carried through time

The simplest learned version of $h_t = f(h_{t-1}, x_t)$ is one layer of a neural network whose input is the current item **and** the previous state. Jeffrey Elman's 1990 paper *Finding structure in time* used it, and it is often called an **Elman network** or **simple recurrent network**; this course calls it a vanilla RNN. The input $x_t$ is a vector for item $t$ (a one-hot vector or an embedding of a word or character, a frame of audio). The hidden state $h_t$ has a size $n$ you choose.

$$
h_t = \tanh\left(W_{hh}\,h_{t-1} + W_{xh}\,x_t + b_h\right), \qquad y_t = W_{hy}\,h_t + b_y
$$
*W_xh maps the input into the state space, W_hh mixes the old state, b_h is a bias, tanh squashes each entry into -1 to 1. y_t is an optional output read from the state. h_0 is usually all zeros.*

Every symbol here is something you met in the prereq course: matrix multiplies, a bias and an elementwise activation. The only new thing is the arrow from $h_{t-1}$ into step $t$. Drawn compactly the network is one box with a loop. **Unrolled** over a sequence of length $T$, it becomes a chain of $T$ copies of the same box, each passing its state to the next. Unrolling changes nothing about the computation; it just draws each step separately so you can see the data flow.

**Animation: Folded and unrolled: one cell, reused at every step**
1. Folded view: one cell with a loop. The loop means the state computed now is fed back in at the next step.
2. Unrolled over 3 steps: three copies of the same cell. They share W_xh, W_hh and b_h exactly; there is still one set of weights.
3. The state flows left to right. Step 2 cannot start until step 1 has produced h1: the steps are strictly sequential.
4. Outputs can be read at any step (here at every step). Which outputs you use depends on the task, as the next lesson shows.

Now with numbers. Take a state of size 2 and scalar inputs, no bias, and hand-picked weights so you can check every step:

$$
W_{xh}=\begin{bmatrix}0.5\\-1\end{bmatrix},\quad W_{hh}=\begin{bmatrix}0.8&-0.4\\0.3&0.9\end{bmatrix},\quad x = (1,\ 0,\ -1),\quad h_0=(0,0)
$$
*A toy RNN with a 2-number state reading a 3-step sequence of single numbers.*

**Animation: Three steps of a vanilla RNN, computed**
1. Step 1: h0 is zero, so only the input term counts: z = W_xh times 1 = (0.5, -1). tanh gives h1 = (0.4621, -0.7616).
2. Step 2: the input is 0, so the new state comes only from mixing the old one: z = W_hh h1 = (0.6743, -0.5468). The network still 'remembers' step 1.
3. Step 3: z = W_xh times -1 plus W_hh h2 = (0.1695, 0.7280), so h3 = (0.1679, 0.6219). One state of 2 numbers summarizes all three inputs.

Three things to notice. The weights never change between steps; only $h$ does. Step 2 had a zero input yet a nonzero state, so information from step 1 is carried forward through $W_{hh}$. And the arithmetic per step is fixed (two matrix-vector products for a size-$n$ state: about $n^2 + n\,d$ multiply-adds with $d$ inputs), so a sequence of length $T$ costs $T$ times that, done one step after another.

**Parameter count.** The weights are $W_{xh}$ ($n \times d$), $W_{hh}$ ($n \times n$) and the biases. With $d = 128$ inputs and $n = 256$ hidden units that is $256 \cdot 128 + 256 \cdot 256 + 256 = 98{,}560$ numbers, or **98,816** in PyTorch's `nn.RNN`, which keeps two bias vectors (`b_ih` and `b_hh`) that add together. The count does not depend on $T$ at all.

**Predict:** You run the same trained RNN on a 10-word sentence and on a 1,000-word document. How many parameters does it use for each, and how much memory does the forward pass need to keep if you only want the final state?

*Answer:* **The same parameters for both**: weights are shared across time. If you only need the final state, you can overwrite $h$ at each step and keep just one state vector, so memory for the states is constant in the length. (Training is different: backpropagation needs every $h_t$, as lesson 4 shows.) The 1,000-word run takes 100 times as many sequential steps.

**Quiz:** In the toy run, step 2 had input x = 0 but h2 was not zero. Why?
A. The bias b_h is nonzero
B. W_hh h1 carries the previous state into the new one
C. tanh(0) is not zero
D. The input weights are added twice

*Answer:* B. W_hh h1 carries the previous state into the new one. The bias is zero in the toy and tanh(0) = 0, so the only nonzero term is W_hh h1: the recurrent connection that carries memory from step to step.

## Lesson 3: Training an RNN to predict the next character

An RNN is a building block; the task decides where its outputs are read and what loss is applied. Four common shapes:

- **many to one**: read a whole sequence, use only the final state (sentiment of a review, the class of an audio clip).
- **many to many, aligned**: one output per input step (tag each word with a part of speech or entity label; predict the next character at every position).
- **one to many**: start from one input and generate a sequence (a caption from an image vector).
- **sequence to sequence**: read one sequence, then write another of different length (translation). Lessons 11 to 13 cover this one.

The cleanest training example is a **character-level language model**: at every position, predict the next character. The text supplies its own labels, because the target at step $t$ is simply the input at step $t+1$. The output $y_t$ is a vector of **logits**, one per character in the vocabulary, turned into probabilities by softmax. The loss is the **cross-entropy** of the true next character, $-\ln p_t(\text{true char})$, summed (or averaged) over all steps. Both are the same softmax and cross-entropy you met in the prereq course, applied once per time step.

$$
\mathcal{L} = \sum_{t=1}^{T} -\ln p_\theta\left(c_{t+1} \mid c_1, \dots, c_t\right), \qquad p_\theta(\cdot \mid c_{1..t}) = \operatorname{softmax}(W_{hy} h_t + b_y)
$$
*The state h_t summarizes c_1 to c_t, so each step's prediction can depend on the whole prefix.*

Below, a 64-unit vanilla RNN in plain numpy, closely following Andrej Karpathy's well-known `min-char-rnn.py`, is trained on the 856 characters of *The Zen of Python* (the text `import this` prints). The vocabulary has 45 distinct characters, so a model that knows nothing assigns each one probability 1/45 and pays $\ln 45 = 3.807$ nats per character (a nat is the unit of a loss computed with the natural log). That is the loss to beat. The model has 9,965 parameters; training uses chunks of 25 characters and the Adagrad optimizer (SGD in which each weight's step is divided by the square root of the sum of its past squared gradients), as in Karpathy's script.

```
for t in range(len(inputs)):                       # forward over one 25-char chunk
    xs[t] = np.zeros(V); xs[t][inputs[t]] = 1         # one-hot input character
    hs[t] = np.tanh(Wxh @ xs[t] + Whh @ hs[t-1] + bh)  # recurrent step
    y = Why @ hs[t] + by                              # logits over 45 chars
    ps[t] = np.exp(y - y.max()); ps[t] /= ps[t].sum() # softmax
    loss += -np.log(ps[t][targets[t]])                # cross-entropy, next char

def sample(h, seed_char, n, temp=1.0):              # generation
    x = one_hot(seed_char); out = [seed_char]
    for _ in range(n):
        h = np.tanh(Wxh @ x + Whh @ h + bh)
        p = softmax((Why @ h + by) / temp)
        i = rng.choice(V, p=p)                         # draw the next char
        x = one_hot(i); out.append(chars[i])           # feed it back in
    return ''.join(out)
```
*The forward pass and the sampler. The backward pass is the subject of the next lesson.*

**Animation: Training loss per character (smoothed), nats**
1. At step 0 the loss is 3.807, exactly ln 45: uniform guessing. Nothing is learned in the first 100 updates (3.785).
2. By 2,000 updates the loss is 2.168: the model has learned common letters and short words. By 20,000 it is 0.119, far below anything a 45-way guess could do.

```
step 0:      Bbw-wITrSc mcIoFU-SBDmEZyxlcE.xb,gnfv bU!gseDraam-pioApA'sstZE / hlrEBgp
step 500:    Bet y is i ples ibePetanvusae um. / Sou / Il oulethfn touAoI / kutha / Rltebnr
step 2000:   Bet walin -on, be implemstoughvhan it de one shen onlata-gnn g les ari
step 20000:  Befuless y oore ralensesty. / Although never is often better thably beau
temp 0.5:    Bea b ough that way may not be obvious at first unless you're Dutch. / N
```
*Real samples from this run, each started from 'B' with the same random seed (newlines shown as ' / '). The last line uses temperature 0.5 at step 20000.*

Read the samples in order. Random characters first; then letter-like strings with spaces and newlines at 500; fragments of real words at 2,000 (*be*, *implem*); and by 20,000 long stretches of real lines (*Although never is often better tha*...). With only 856 characters of training data it is **memorizing** rather than generalizing; Karpathy's essay *The Unreasonable Effectiveness of Recurrent Neural Networks* runs the same idea on megabytes of Shakespeare, Wikipedia and Linux source and gets novel text with correct-looking structure.

**Generation** runs the model on its own output: sample a character from $p_t$, feed it back as $x_{t+1}$, repeat. The **temperature** divides the logits before softmax; below 1 it sharpens the distribution (the 0.5 sample reproduces lines of the poem almost exactly), above 1 it flattens it. Sampling knobs such as temperature, top-k and top-p are covered in depth in Build a GPT from scratch; they work the same way on an RNN's softmax.

> **tip:** A loss at initialization equal to ln(vocabulary size) is a free sanity check: it means the output layer starts near uniform. A much larger starting loss usually means badly scaled initial weights.

**Quiz:** A character model over a 100-character vocabulary starts training with loss 4.61 nats per character. What does that tell you?
A. It has already learned something
B. The learning rate is too high
C. The hidden state is too small
D. It is predicting close to uniformly, since ln 100 is about 4.61

*Answer:* D. It is predicting close to uniformly, since ln 100 is about 4.61. ln 100 = 4.605. Equal probability 1/100 on every character gives exactly that loss, so the model starts at uniform guessing, which is the expected starting point.

**Quiz:** During generation, what is fed into the RNN at step t+1?
A. The true next character from the training text
B. The most likely character at every step, always
C. The character the model just sampled at step t
D. Nothing; the state alone produces the next output

*Answer:* C. The character the model just sampled at step t. At generation time there is no true text, so the model's own sample becomes the next input. During training the true previous character is fed instead; lesson 11 returns to this mismatch.

## Lesson 4: Backpropagation through time, by hand

How do we get gradients for $W_{hh}$, which is used at every step? Unroll the network (lesson 2) and you have an ordinary computational graph, a deep chain with one layer per time step. Run ordinary backpropagation on it. This is called **backpropagation through time** (BPTT), the name used in Paul Werbos's 1990 paper on the method. Nothing new is needed except one rule you already know from the chain rule lesson in the prereq course: **when a variable is used in several places, its gradient is the sum of the gradients from each use**. $W_{hh}$ is used at every step, so its gradient is a sum over steps.

Write $z_t = W_{hh} h_{t-1} + W_{xh} x_t + b_h$ for the pre-activation and $\delta_t = \partial \mathcal{L} / \partial h_t$ for the gradient arriving at the state. The state $h_t$ affects the loss through two routes: its own output $y_t$ (if there is a loss at step $t$) and the next state $h_{t+1}$. So the backward pass is a loop running from $t = T$ down to 1:

$$
\begin{aligned} \delta_t &= W_{hy}^{\top}\frac{\partial \mathcal{L}}{\partial y_t} + W_{hh}^{\top}\,\big(\delta_{t+1} \odot (1 - h_{t+1}^2)\big) \\ \frac{\partial \mathcal{L}}{\partial W_{hh}} &= \sum_{t=1}^{T} \big(\delta_t \odot (1-h_t^2)\big)\, h_{t-1}^{\top} \end{aligned}
$$
*1 - h^2 is the derivative of tanh. The first line passes the gradient one step back in time; the second adds up one outer product per step for the shared weight.*

Continue the toy from lesson 2. Put a single output at the end, $y = h_3^{(1)} - h_3^{(2)}$ (weights $W_{hy} = (1, -1)$), with target 0.5 and squared-error loss $\mathcal{L} = \tfrac12 (y - 0.5)^2$. The forward pass gave $h_3 = (0.1679, 0.6219)$, so $y = -0.4540$ and $\mathcal{L} = 0.4550$. Now walk backward.

**Animation: BPTT on the toy RNN: the gradient walks back through the states**
1. Start at the output: dL/dy = y - 0.5 = -0.9540, so the gradient at h3 is that times W_hy: (-0.9540, 0.9540).
2. Through tanh at step 3: multiply by 1 - h3 squared to get dz3 = (-0.9271, 0.5851). Its outer product with h2 is step 3's share of dW_hh.
3. Pass back through W_hh: dh2 = W_hh transposed times dz3 = (-0.5661, 0.8974). Through tanh again: dz2 = (-0.3705, 0.6747), step 2's share added to dW_hh.
4. Step 1: dh1 = (-0.0940, 0.7555), dz1 = (-0.0739, 0.3173). Its share of dW_hh is the outer product with h0 = 0, so it adds nothing; it still contributes to dW_xh.
5. Done. The summed gradient matches a finite-difference check to about 1e-10: BPTT is just backprop on the unrolled graph.

Look at the size of the gradient arriving at each state: $\|\delta_3\| = 1.349$, $\|\delta_2\| = 1.061$, $\|\delta_1\| = 0.761$, $\|\delta_0\| = 0.317$. Each step back multiplies by $W_{hh}^\top$ and by tanh slopes below 1. Over 3 steps that is harmless; over 100 steps it decides whether the network can learn anything long-range. Lesson 6 measures it.

**Memory.** The backward loop reads $h_t$ and $h_{t-1}$ at every step, so the forward pass must keep all $T$ states (and, in real implementations, the other activations of each step). Training memory grows linearly with sequence length, exactly like activation memory grows with depth in a feed-forward net; the next lesson shows the standard way to cap it.

> **key:** BPTT = unroll, then ordinary backprop. Gradients for shared weights are summed over time steps, and the gradient reaching early states is a product of one Jacobian per step in between.

**Quiz:** In the toy, step 1's contribution to dW_hh was exactly zero. Why?
A. Step 1's contribution is dz1 times h0 transposed, and h0 is the zero vector
B. The gradient had vanished by step 1
C. tanh'(z1) was zero
D. W_hh is not used at step 1

*Answer:* A. Step 1's contribution is dz1 times h0 transposed, and h0 is the zero vector. Each step adds dz_t times h(t-1) transposed. At t = 1 that is dz1 times h0, and h0 = 0. The gradient dz1 itself is not zero (it still updates W_xh); and W_hh is used at step 1, it is just multiplied by a zero state.

**Quiz:** A framework computes the gradient of W_hh for a 50-step sequence. Which statement is right?
A. It keeps 50 separate copies of W_hh and updates each one
B. It sums 50 per-step contributions into one gradient for the single shared W_hh
C. It uses only the last step's contribution
D. It averages W_hh across the 50 steps after the update

*Answer:* B. It sums 50 per-step contributions into one gradient for the single shared W_hh. There is one W_hh. Backprop through the unrolled graph produces one contribution per use, and the chain rule says to add them.

## Lesson 5: Truncated BPTT: training on streams longer than memory

A character model trained on a 5 MB book would need to keep five million hidden states to run full BPTT, and would make one weight update per pass over the whole book. Neither is practical. **Truncated backpropagation through time** cuts the stream into segments of $k$ steps. The forward pass runs continuously, carrying the hidden state from one segment into the next, but the backward pass stops at each segment boundary. Each segment gives one weight update.

Tiny example: a stream of 12 characters and $k = 4$. Segment 1 covers characters 1 to 4: run forward, backprop 4 steps, update. Segment 2 starts from segment 1's final state $h_4$ as a **constant**, a value with no gradient history, covers characters 5 to 8, and so on. The character RNN in lesson 3 did exactly this with $k = 25$: the variable `hprev` carried the state across chunks.

**Animation: Full BPTT versus truncated BPTT on a 12-step stream**
1. Full BPTT: one forward pass over all 12 steps, then one backward pass over all 12. Memory holds 12 states; one update per stream.
2. Truncated, k = 4: forward over segment 1, backward over the same 4 steps, update the weights. Memory holds 4 states.
3. Segment 2 starts from h4 detached: its value carries forward, but no gradient flows back into segment 1. Three updates per stream instead of one.

```
h = torch.zeros(1, batch, hidden)
for start in range(0, stream_len - 1, k):
    seg = data[:, start:start + k + 1]      # k inputs plus one extra token
    x, y = seg[:, :-1], seg[:, 1:]          # inputs and next-token targets
    h = h.detach()                          # keep the value, cut the gradient history
    out, h = rnn(embed(x), h)
    loss = F.cross_entropy(head(out).flatten(0, 1), y.flatten())
    opt.zero_grad(); loss.backward(); opt.step()
```
*The PyTorch idiom. Without detach(), the second segment's backward pass would try to go back into the first segment's graph, which has already been freed, and PyTorch raises an error. Here h is the state of nn.RNN or nn.GRU; an nn.LSTM state is the pair (h, c) and both need detaching.*

What truncation costs: **no gradient ever crosses a segment boundary**, so the training signal can only directly teach dependencies up to $k$ steps long. The *Dive into Deep Learning* chapter on BPTT calls this a hard learning horizon. The state still carries information forward across boundaries, and the network may happen to keep useful information for longer, but nothing in the loss rewards it for doing so. In practice $k$ is a memory and speed tradeoff: longer segments mean more states held in memory per update and fewer updates per epoch.

Two practical details. **Stateful** training carries $h$ across segments, which only makes sense if consecutive batches continue the same streams, so data must be laid out as parallel streams rather than shuffled windows. **Stateless** training resets $h$ to zero for each segment, which allows shuffling but means each segment starts with no context. And truncation does nothing about the vanishing problem inside a segment: as lesson 6 shows, in a vanilla RNN the gradient can die long before $k$ steps.

> **warn:** Truncation length is not memory length. A model trained with k = 25 can in principle carry information for 1,000 steps in its state, and a model trained with k = 1,000 may in practice use only the last 10. What the model learns to keep depends on the gradient that actually arrives, which is the subject of the next lesson.

**Quiz:** You train with truncated BPTT, k = 50, stateful batches. A pattern requires remembering a token from 200 steps earlier. What is true?
A. The model cannot represent the information in its state
B. Truncation makes the gradient explode
C. The model is guaranteed to learn it because the state is carried forward
D. The loss gives no direct gradient linking the prediction to the token 200 steps back, so the model is not trained to keep it

*Answer:* D. The loss gives no direct gradient linking the prediction to the token 200 steps back, so the model is not trained to keep it. The state value does flow across segment boundaries, so the information could survive, but backprop stops at each boundary. No gradient from the prediction reaches the step where the token was read, so nothing trains the network to store it.

**Quiz:** What does h = h.detach() do at the start of each segment?
A. Keeps the hidden state's value but removes its gradient history, so backprop stops there
B. Sets the hidden state to zero
C. Moves the state to the CPU
D. Freezes the RNN weights for this segment

*Answer:* A. Keeps the hidden state's value but removes its gradient history, so backprop stops there. detach returns the same numbers without a link to the graph that produced them. The forward computation continues from the true state; the backward pass ends at the segment boundary.

## Lesson 6: Why the gradient vanishes or explodes over many steps

Start with the smallest possible RNN: one hidden unit, no input after step 1, no activation. Then $h_t = w\,h_{t-1}$, so $h_t = w^t h_0$, and the gradient of $h_t$ with respect to $h_0$ is $w^t$. With $w = 0.9$, after 50 steps that is $0.9^{50} \approx 0.005$. With $w = 1.1$ it is $1.1^{50} \approx 117$. Either the influence of step 0 is almost gone, or it is enormous. Only $w = 1$ exactly keeps it steady.

**Animation: The one-unit picture: the gradient is w to the power of the distance**
1. w = 0.9: the gradient reaching a state t steps back shrinks geometrically. After 50 steps it is about 0.005.
2. w = 1.1: the same exponent now grows. After 50 steps about 117, after 100 steps about 13,800.
3. w = 1.0 is the knife edge: nothing shrinks or grows. A learned weight will not sit there by accident, and a nonlinearity pushes the factor further below 1.

A real RNN has a matrix and a nonlinearity, but the structure is the same. From lesson 4, each step back multiplies the gradient by the **Jacobian** of one step, the matrix of derivatives of $h_t$ with respect to $h_{t-1}$:

$$
\frac{\partial h_t}{\partial h_{t-1}} = \operatorname{diag}\big(1 - h_t^2\big)\,W_{hh}, \qquad \frac{\partial h_T}{\partial h_k} = \prod_{t=k+1}^{T} \operatorname{diag}\big(1 - h_t^2\big)\,W_{hh}
$$
*A product of T - k matrices. Like a product of numbers, it can shrink toward zero or blow up, depending on how much each factor stretches vectors.*

Pascanu, Mikolov and Bengio (2013) made this precise, extending the one-unit analysis of Bengio, Simard and Frasconi (1994); Sepp Hochreiter's 1991 diploma thesis had analysed the decaying error flow earlier, as the LSTM paper recounts. Let $\lambda_1$ be the largest absolute eigenvalue of $W_{hh}$ (an eigenvector is a direction that $W_{hh}$ only stretches, by a factor called its eigenvalue, so $t$ multiplications stretch it by $\lambda^t$, the matrix version of $w^t$) and $\gamma$ a bound on the activation's slope ($\gamma = 1$ for tanh, $1/4$ for the sigmoid). Their result: $\lambda_1 < 1/\gamma$ is **sufficient** for long-term gradient components to vanish, and $\lambda_1 > 1/\gamma$ is **necessary** for them to explode. Strictly, their proof bounds each step by the matrix norm, the most $W_{hh}$ can stretch any vector, so the guarantee is on that largest stretch, which for a symmetric matrix equals the largest absolute eigenvalue.

To see it in numbers, the next figure draws random $32 \times 32$ matrices $W_{hh}$, rescales each so its largest absolute eigenvalue is exactly $\rho$, runs 100 steps with random inputs, and measures the size (spectral norm: the largest factor by which a matrix stretches any vector) of $\partial h_t / \partial h_0$. Each value is the geometric mean over 20 random matrices. First without an activation (a linear RNN), then with tanh.

**Animation: Size of dh_t/dh_0 (log10) for a 32-unit RNN**
1. Linear RNN. Each row is one eigenvalue scale rho, each column a distance t. rho = 0.5 falls to 10^-15 by t = 50; rho = 1.1 grows to 10^2.3; only rho = 1.0 stays near 1 (10^0).
2. Same matrices with tanh. Every row now shrinks, even rho = 1.5 (10^-4.0 at t = 50): tanh slopes are at most 1 and usually smaller, so they pull each step's factor down.
3. Short distances survive, long ones do not: with tanh and rho = 1.5 the gradient is still 0.68 at t = 10, but 10^-9 at t = 100. Colours are clipped at plus or minus 12; cells beyond show their true value.

Simplified: real trained networks have structured, not random, weights, and an exploding direction can still appear when the state sits in the steep middle of tanh. But the direction of the effect matches the *Dive into Deep Learning* measurement on a trained character RNN, where gradients fell below 1% within about eight steps even though $\rho$ was about 1.8. A common partial remedy is to start $W_{hh}$ at the identity or an orthogonal matrix so every direction begins with factor 1, as in the [IRNN of Le, Jaitly and Hinton (2015)](https://arxiv.org/abs/1504.00941); training then moves it away.

Does this happen in a real network, not just in random matrices? Here is a task with one long-range dependency: the first symbol is A or B, then come $T-1$ random distractor symbols, and the network must output the first symbol at the end. Before any training, we measure the gradient of the loss with respect to the first input's embedding, divided by the gradient at the last input. A ratio near 1 means the first step gets as much training signal as the last.

**Animation: Powers of ten lost between the last step and step 1, RNN at init**
1. 32-unit tanh RNN, PyTorch default initialization. At T = 5 the first step gets 0.14 of the last step's gradient (0.8 powers of ten lost); at T = 20 about 5 powers of ten are lost, at T = 50 about 13.

At $T = 100$ the gradient at step 1 is not small but **exactly 0.0** in float32 for all three seeds tried: it has underflowed, so at that moment the first input gets no training signal at all. (Lesson 8 holds a surprise: on this simple task training can still escape, because other updates slowly reshape the weights.)

**Exploding** gradients have a cheap fix. Pascanu et al. proposed rescaling the whole gradient vector when its norm exceeds a threshold: if $\|g\| > \tau$, replace $g$ by $\tau\, g / \|g\|$. The direction is kept, only the step length is capped. Sutskever et al.'s 2014 translation LSTMs clipped at norm 5. Clipping, and how to choose the threshold from logged gradient norms, is covered in Training deep nets in practice; in PyTorch it is `torch.nn.utils.clip_grad_norm_`.

**Vanishing** gradients have no such fix: you cannot rescale a signal that has underflowed, and scaling up a tiny gradient mostly amplifies noise. The fix has to be in the architecture, which is what the next lesson builds.

> **key:** The gradient reaching a state k steps back is a product of k step Jacobians, diag(tanh slope) times W_hh. Products of many factors shrink or grow exponentially. Exploding is fixed by clipping; vanishing needs a different cell.

> **warn:** A vanishing gradient does not show up as an error or a NaN. Training runs, the loss falls, and the model quietly learns only short-range patterns. You only see it by measuring how much gradient reaches early steps, or by testing long-range dependencies directly.

**Quiz:** A tanh RNN's W_hh has largest absolute eigenvalue 0.8. According to Pascanu et al., what happens to long-term gradient components?
A. They explode, because 0.8 is close to 1
B. Nothing can be said without knowing the inputs
C. They vanish, because 0.8 is below 1/gamma = 1 for tanh
D. They stay constant

*Answer:* C. They vanish, because 0.8 is below 1/gamma = 1 for tanh. For tanh the slope bound is gamma = 1, and lambda_1 < 1/gamma is sufficient for long-term components to vanish. Exploding would need lambda_1 above 1.

**Quiz:** Why can gradient clipping fix exploding gradients but not vanishing ones?
A. Clipping is applied before the backward pass
B. Clipping only caps a large gradient's length; it cannot restore information about early steps that has already shrunk to nothing
C. Vanishing gradients are always NaN
D. Clipping makes the learning rate smaller

*Answer:* B. Clipping only caps a large gradient's length; it cannot restore information about early steps that has already shrunk to nothing. Clipping rescales g when it is too large. A vanished long-range component is tiny relative to the short-range components, so rescaling the whole vector does not change the balance, and in float32 it may already be exactly zero.

## Lesson 7: The LSTM cell: a protected memory with three gates

The vanishing gradient comes from multiplying by $\operatorname{diag}(\tanh') W_{hh}$ at every step. Hochreiter and Schmidhuber's 1997 paper *Long Short-Term Memory* asked: what if part of the state were updated without that multiplication? Their answer is a **memory cell** $c$ with a self-connection of weight exactly 1 and no squashing, so that $c_t = c_{t-1} + \text{(something)}$. Along that path the error flows back unchanged. They called it the **constant error carousel** and showed tasks with time lags over 1,000 steps.

Adding into a memory at every step would fill it with junk, so the cell is protected by **gates**: small sigmoid layers whose outputs, between 0 and 1, multiply a signal elementwise. A gate value of 0 blocks, 1 passes, 0.5 halves. The 1997 cell had an input gate and an output gate. Gers, Schmidhuber and Cummins (2000) added the **forget gate**, which lets the cell scale down its own contents, and the forget-gate version (without peephole connections, extra weights some papers add so the gates can also read the cell state) is what PyTorch implements. Greff et al.'s 2015 history of LSTM variants describes this lineage.

$$
\begin{aligned} i_t &= \sigma(W_{ii} x_t + W_{hi} h_{t-1} + b_i) & f_t &= \sigma(W_{if} x_t + W_{hf} h_{t-1} + b_f) \\ g_t &= \tanh(W_{ig} x_t + W_{hg} h_{t-1} + b_g) & o_t &= \sigma(W_{io} x_t + W_{ho} h_{t-1} + b_o) \\ c_t &= f_t \odot c_{t-1} + i_t \odot g_t & h_t &= o_t \odot \tanh(c_t) \end{aligned}
$$
*The equations as the PyTorch nn.LSTM documentation writes them (it splits each bias in two). sigma is the logistic sigmoid; the circle-dot is elementwise multiplication.*

Read it as a small program run at every step:

1. **Candidate** $g_t$: what could be written, a tanh layer of the input and the previous output, exactly like a vanilla RNN's update.
2. **Input gate** $i_t$: how much of the candidate to write, per cell entry.
3. **Forget gate** $f_t$: how much of the old memory to keep.
4. **New cell** $c_t$: keep part of the old memory, add part of the candidate. This line is the carousel: no matrix multiply touches $c_{t-1}$.
5. **Output gate** $o_t$: how much of the (squashed) memory to expose as the hidden state $h_t$, which is what the next step's gates and the output layer see.

The cell state $c$ is the long-term memory; $h$ is the working output. The state of an LSTM is the pair $(h, c)$.

**Animation: One LSTM step: gates decide what to forget, write and show**
1. Inputs to every gate: the current input x_t and the previous hidden state h(t-1). The old cell c(t-1) enters along the top line.
2. Forget: f_t multiplies the old cell elementwise. Entries with f near 1 are kept; entries with f near 0 are wiped.
3. Write: the candidate g_t, scaled by the input gate i_t, is added to what was kept. Adding, not multiplying by a matrix, is the key design choice.
4. Show: the new cell c_t goes on to the next step unchanged, and o_t times tanh(c_t) becomes the hidden state h_t.

One step with numbers. Use a cell of size 1, input $x = 1$, previous output $h_{t-1} = 0$ (so the recurrent weights do not matter this step) and an old memory $c_{t-1} = 2$. Pick input weights $w_i = 0.5$, $w_g = 1$, $w_o = 1$, $w_f = 0$ with forget bias $b_f = 2$, other biases 0:

$$
\begin{aligned} i &= \sigma(0.5) = 0.6225, \quad f = \sigma(2) = 0.8808, \quad g = \tanh(1) = 0.7616, \quad o = \sigma(1) = 0.7311 \\ c_t &= 0.8808 \cdot 2 + 0.6225 \cdot 0.7616 = 1.7616 + 0.4741 = 2.2357 \\ h_t &= 0.7311 \cdot \tanh(2.2357) = 0.7311 \cdot 0.9774 = 0.7145 \end{aligned}
$$
*The forget gate keeps 88% of the old memory, the input gate writes 62% of the candidate, and the output gate exposes 73% of tanh(c).*

**Predict:** Suppose that in the next 20 steps the input gate stays near 0 and the forget gate stays at exactly 1. What is c after those 20 steps, and why does that matter for training?

*Answer:* **c stays at 2.2357.** With $f = 1$ and $i = 0$, $c_t = c_{t-1}$: the memory is copied unchanged. The derivative of $c_{t+20}$ with respect to $c_t$ along this path is $1^{20} = 1$, so a gradient arriving at step $t + 20$ reaches step $t$ undiminished. That is the constant error carousel; the next lesson looks at what happens when $f$ is a little less than 1.

**Cost.** Each gate is a full layer over $[x_t, h_{t-1}]$, so an LSTM has four sets of weights where a vanilla RNN has one: with 128 inputs and 256 hidden units, PyTorch's `nn.LSTM` has **395,264** parameters versus 98,816 for `nn.RNN`, exactly 4 times. In practice the four gate matrices are stacked into one big matrix (PyTorch's `weight_ih_l0` has shape $4n \times d$, in the order input, forget, cell, output) so one matrix multiply computes all four pre-activations.

> **key:** An LSTM keeps a separate cell state c updated by c_t = f_t c_{t-1} + i_t g_t. Gates are sigmoid layers that scale signals between 0 and 1. Because c is updated by elementwise scaling and addition, not by a matrix multiply and squashing, information and gradients can survive many steps.

> **warn:** The hidden state h and the cell state c are different. Code that returns 'the LSTM state' usually returns both: PyTorch's nn.LSTM returns output, (h_n, c_n). Passing only h to the next segment, or swapping them, silently breaks a stateful model.

**Quiz:** In an LSTM, which gate decides how much of the previous cell state is kept?
A. The input gate i
B. The output gate o
C. The candidate g
D. The forget gate f

*Answer:* D. The forget gate f. c_t = f_t times c_{t-1} plus i_t times g_t. Only f multiplies the old cell. The input gate scales the new candidate, and the output gate scales what is exposed as h.

**Quiz:** Why does the cell state use tanh only when producing h, and never between c_{t-1} and c_t?
A. tanh is too slow to compute at every step
B. tanh would make c negative
C. Squashing c at every step would multiply the gradient by tanh slopes below 1 again, bringing back the vanishing problem
D. PyTorch does not support tanh on the cell

*Answer:* C. Squashing c at every step would multiply the gradient by tanh slopes below 1 again, bringing back the vanishing problem. The whole point of the carousel is that c_{t-1} reaches c_t through elementwise scaling and addition only. A tanh on that path would reintroduce a slope factor at every step.

## Lesson 8: Why the LSTM's gradient survives, and the forget-gate bias

Lesson 6 traced the vanishing gradient to one fact: going one step back multiplies the gradient by $\operatorname{diag}(\tanh') W_{hh}$. Now differentiate the LSTM's cell update $c_t = f_t \odot c_{t-1} + i_t \odot g_t$ with respect to $c_{t-1}$, holding the gates fixed. There is no matrix and no tanh slope, just the forget gate:

$$
\frac{\partial c_t}{\partial c_{t-1}}\bigg|_{\text{direct}} = \operatorname{diag}(f_t), \qquad \frac{\partial c_T}{\partial c_k}\bigg|_{\text{direct}} = \operatorname{diag}\Big(\prod_{t=k+1}^{T} f_t\Big)
$$
*Along the cell path the gradient is scaled by the product of forget-gate values, entry by entry. Other paths (through h into the gates) also exist; this one is the highway.*

Every factor is between 0 and 1 and is **chosen by the network, per entry, per step**. An entry that should remember something keeps $f \approx 1$ and its gradient passes almost untouched; an entry that should forget sets $f \approx 0$ and cuts both the memory and its gradient on purpose. A vanilla RNN has no such choice: every step applies the same $W_{hh}$ to every direction.

**The catch is the start of training.** A gate's value is $\sigma(\text{pre-activation})$, and with small random weights the pre-activation is near the bias. If the forget bias is 0, then $f \approx \sigma(0) = 0.5$ at every step, and the product over 10 steps is $0.5^{10} = 0.0010$: the LSTM begins life forgetting as fast as a badly scaled RNN. Gers et al. (2000) already advocated a positive forget bias. Jozefowicz, Zaremba and Sutskever (2015) call it "an important technical detail that is rarely mentioned" and recommend initializing it to 1. PyTorch does not do this by default (every bias starts uniform in $\pm 1/\sqrt{n}$): the forget slice is entries $n$ to $2n$ of both `bias_ih_l0` and `bias_hh_l0`, which add, so fill one with 1 and the other with 0. Keras's `unit_forget_bias` defaults to True.

**Animation: Gradient kept on the cell path at init: sigmoid(b) to the power t**
1. Forget bias 0: f is about 0.5, and the cell path keeps 0.0010 of the gradient after 10 steps, 9e-16 after 50.
2. Forget bias 1: f is about 0.73. After 10 steps 0.044 survives, after 50 steps 1.6e-07. Much better, still not a perfect carousel.
3. Forget bias 3: f is about 0.95, keeping 0.09 after 50 steps and 0.0078 after 100. Training then moves each gate where the task needs it.

Now the real test, on the task from lesson 6: the first symbol is A or B, then $T - 1$ random distractors, and the network must report the first symbol at the end. Four 32-unit models: a vanilla RNN, an LSTM with forget bias 0, an LSTM with forget bias 1 and a GRU. Each trains with Adam (an SGD variant that scales each weight's step using running averages of its gradient and squared gradient; learning rate 0.003), gradient clipping at norm 1 and batches of 64, for up to 10,000 steps, stopping once held-out accuracy passes 99%. Three seeds per setting. First, before training, how much gradient reaches the first input?

**Animation: log10 of (gradient at step 1 / gradient at step T), before training**
1. Each cell is the geometric mean over 3 seeds. Masked cells are exactly 0 in float32 for at least one seed. Forget bias 1 passes by far the most signal: about 10^-4 at T = 50 versus 10^-13 for the vanilla RNN.
2. The LSTM with forget bias 0 is only a little better than the vanilla RNN at initialization (10^-10 versus 10^-13 at T = 50): gating only helps once the gates are open.

Steps needed to pass 99% (one number per seed; *none* means not solved in 10,000 steps):

- **vanilla RNN**: T = 20: 400/200/700; T = 50: 3000/1400/4800; T = 100: 6400/6500/5000
- **LSTM, forget bias 0**: T = 20: none/none/none; T = 50: none/none/none; T = 100: none
- **LSTM, forget bias 1**: T = 20: 100/100/100; T = 50: none/none/none; T = 100: not trained
- **GRU**: T = 20: 500/500/400; T = 50: 9100/9500/6500; T = 100: none/none/none

T = 100 was trained only for models that solved T = 50 at least once (plus one early seed of the bias-0 LSTM).

**Animation: Seeds (out of 3) that reached 99% accuracy within 10,000 steps**
1. Rows are models, columns are the distance T to remember. 3 means every seed solved the task; 0 means none did. (LSTM with bias 0 at T = 100: one seed trained. Masked cell: not trained, because no seed solved T = 50.)
2. Read across the LSTM rows: identical architecture, different forget-gate bias. Bias 0 solved 0 of its 7 runs, bias 1 solved 3 of 6.

> **warn:** Read this toy carefully. The forget bias is the clearest effect: the same LSTM went from 0 of 3 seeds at T = 20 to 3 of 3 within 100 steps. But at T = 50 the vanilla RNN and the GRU eventually solved the task and neither LSTM did within the budget. The distractors carry no information, so a model only has to learn to ignore them, and one small task at one learning rate does not rank architectures. The evidence that gated cells beat vanilla RNNs is the large comparisons in the next lesson.

Two more consequences. The additive update $c_t = f c_{t-1} + \ldots$ plays the same role over time that a residual connection $x + F(x)$ plays over depth: an identity-like path the gradient can travel without passing through a squashing layer (Training deep nets in practice covers residuals). And gating does not prevent **exploding** gradients through the other paths. Sutskever et al. wrote that "LSTMs tend to not suffer from the vanishing gradient problem, they can have exploding gradients", and clipped every update to norm 5.

> **key:** Along the cell state the gradient is multiplied only by forget-gate values the network chooses per entry and per step. Initialize the forget bias to about 1 so the gates start open; otherwise an LSTM starts out forgetting as fast as a vanilla RNN.

**Quiz:** Ignoring the paths through the gates, what multiplies the gradient when it passes from c_t back to c_{t-1}?
A. The forget gate value f_t, elementwise
B. W_hh times the tanh slope
C. The input gate value i_t
D. The output gate value o_t times tanh'(c_t)

*Answer:* A. The forget gate value f_t, elementwise. c_t = f_t c_{t-1} + i_t g_t, so the direct derivative is diag(f_t). There is no weight matrix and no squashing on that path, which is why it can carry gradients far.

**Quiz:** Your LSTM language model ignores context more than about 10 tokens back, and you find the forget-gate biases were initialized to 0. What is the most direct fix to try?
A. Switch the output gate off
B. Initialize the forget-gate bias to about 1 so f starts near 0.73 instead of 0.5
C. Remove gradient clipping
D. Use a smaller hidden state

*Answer:* B. Initialize the forget-gate bias to about 1 so f starts near 0.73 instead of 0.5. With bias 0, f starts near 0.5 and the cell path halves the gradient every step: 0.5 to the 10th is about 0.001. A positive forget bias keeps the gates open at the start, as Gers et al. and Jozefowicz et al. recommend.

## Lesson 9: The GRU, and which gates actually matter

The LSTM has four gate layers and two kinds of state. Cho et al. (2014), in the paper that also introduced the RNN encoder-decoder, proposed a simpler unit "motivated by the LSTM unit but is much simpler to compute and implement". It is now called the **gated recurrent unit** (GRU), the name Chung et al. (2014) use. It has one state $h$ and two gates:

- the **update gate** $z_t$ decides, per entry, how much of the old state to keep versus replace;
- the **reset gate** $r_t$ decides how much of the old state the candidate is allowed to look at.

$$
\begin{aligned} r_t &= \sigma(W_{ir} x_t + W_{hr} h_{t-1} + b_r) \qquad z_t = \sigma(W_{iz} x_t + W_{hz} h_{t-1} + b_z) \\ n_t &= \tanh\big(W_{in} x_t + b_{in} + r_t \odot (W_{hn} h_{t-1} + b_{hn})\big) \\ h_t &= (1 - z_t) \odot n_t + z_t \odot h_{t-1} \end{aligned}
$$
*The GRU as written in the PyTorch nn.GRU documentation. n_t is the candidate ('new') state.*

The last line is the important one. The new state is a **weighted average** of the old state and the candidate, with weight $z_t$ on the old. When $z_t = 1$ the state is copied unchanged, the same carousel as an LSTM with $f = 1, i = 0$. The GRU couples the two LSTM gates: whatever fraction it keeps, it replaces the rest. It also has no separate cell and no output gate, so $h$ is both the memory and the output.

One step with numbers. Scalar state, $x = 1$, $h_{t-1} = 0.8$, biases 0, and weights chosen by hand: reset pre-activation $0.5x + 1.0h$, update pre-activation $-1.0x + 2.0h$, candidate $\tanh(1.0x + r \cdot (-1.0 h))$.

**Animation: One GRU step, entry by entry**
1. Reset gate: r = sigmoid(0.5 + 0.8) = sigmoid(1.3) = 0.7858. The candidate may see 0.7858 of the old state.
2. Update gate: z = sigmoid(-1 + 1.6) = sigmoid(0.6) = 0.6457. The new state will keep 0.65 of the old one.
3. Candidate: n = tanh(1 - r times 0.8) = tanh(1 - 0.6287) = 0.3552.
4. Mix: h = (1 - 0.6457) times 0.3552 + 0.6457 times 0.8 = 0.6424. The state moved from 0.8 about a third of the way toward the candidate.

> **warn:** Two details differ between sources. Cho et al.'s paper applies the reset gate before the matrix multiply, U(r times h), while PyTorch applies it after, r times (W h + b). And Chung et al. (2014) write the update with z on the candidate instead of on the old state. All describe the same idea; check the convention before loading weights from one framework into another.

**Cost.** Three gate-sized layers instead of four, so a GRU has 3/4 of an LSTM's parameters and compute at the same hidden size: with 128 inputs and 256 hidden units, 296,448 parameters versus 395,264 for the LSTM and 98,816 for a vanilla RNN (counted from PyTorch).

**Animation: Parameters at 128 inputs and 256 hidden units (PyTorch counts)**
1. Each gate or candidate is one full layer over input and state, so cost scales with the number of them: 1 for RNN, 3 for GRU, 4 for LSTM.

**Which is better?** Two large comparisons are worth knowing:

- Chung et al. (2014) compared tanh, LSTM and GRU units on music and raw speech modelling. Both gated units clearly beat the tanh RNN, but they "could not make concrete conclusion on which of the two gating units was better".
- Greff et al., *LSTM: A Search Space Odyssey* (2015), ran 5,400 experiments, about 15 years of CPU time, on eight LSTM variants across speech, handwriting and music. None improved significantly on the standard LSTM. Coupling input and forget gates (the GRU-like CIFG variant) or removing peephole connections did not hurt significantly. Removing the **forget gate** or the **output activation** hurt significantly on all three datasets. The learning rate was by far the most important hyperparameter.

A third study points the same way. Jozefowicz, Zaremba and Sutskever (2015) evaluated over ten thousand architectures and found one that beat both the LSTM and the GRU on some but not all tasks. The GRU beat a naively initialized LSTM on nearly all tasks except language modelling, but the LSTM nearly matched the GRU once its forget-gate bias was initialized to 1 (previous lesson).

> **key:** A GRU merges the LSTM's forget and input gates into one update gate and drops the separate cell: h_t = (1 - z) n + z h_{t-1}. It is about 25% cheaper. Studies find gated units far better than vanilla RNNs, and LSTM versus GRU close enough that the task and tuning decide.

**Quiz:** In a GRU (PyTorch convention), what does z_t = 1 for every entry mean?
A. The state is reset to zero
B. The new state equals the candidate
C. The reset gate is disabled
D. The state is copied unchanged from the previous step

*Answer:* D. The state is copied unchanged from the previous step. h_t = (1 - z) n + z h_{t-1}. With z = 1 the candidate gets weight 0 and the old state weight 1, so h_t = h_{t-1}: the same carry-forward path as an LSTM with forget gate 1 and input gate 0.

**Quiz:** According to Greff et al.'s ablation, which change to the LSTM hurt performance significantly on every dataset?
A. Removing the forget gate
B. Removing peephole connections
C. Coupling the input and forget gates
D. Adding full gate recurrence

*Answer:* A. Removing the forget gate. Removing the forget gate (and, separately, removing the output activation) significantly hurt on speech, handwriting and music. Coupling gates (CIFG) and removing peepholes did not significantly hurt, which is part of why GRU-like simplifications work.

## Lesson 10: Stacked and bidirectional RNNs, dropout and padded batches

Real recurrent models combine a few standard pieces around the cell. Start with a tiny case: tag each word of *Ana met Bo in Rome* with an entity label. To label *Bo* well you want the words after it (*in Rome*) as well as before it, and you want more than one layer of processing. Both are easy to add.

**Stacking.** Run a second RNN over the sequence of hidden states produced by the first: layer $\ell$'s input at step $t$ is $h_t^{(\ell-1)}$. Each layer has its own weights and state. Sutskever et al. (2014) used 4 layers and found "deep LSTMs significantly outperformed shallow LSTMs", with each additional layer reducing perplexity (the exponential of the per-token cross-entropy; lower is better) by nearly 10%. Google's 2016 translation system, Google Neural Machine Translation (GNMT), used 8 encoder and 8 decoder layers and added **residual connections** between layers "to encourage gradient flow", the same trick covered in Training deep nets in practice.

**Bidirectional.** Schuster and Paliwal (1997) run two independent RNNs, one left to right and one right to left, and concatenate their states at each position. Position $t$ then summarizes the whole sequence, the left context from the forward RNN and the right context from the backward one.

**Animation: A two-layer bidirectional RNN over four words**
1. Layer 1 forward: reads Ana, met, Bo, in left to right. Each state knows only the words up to its position.
2. Layer 1 backward: a separate RNN reads right to left. Its state at 'Bo' has seen 'in' and everything after.
3. Concatenate both states at each position and feed them to layer 2 (drawn as one box per position). Layer 2 is again bidirectional in a typical tagger.

> **warn:** A bidirectional RNN needs the whole input before it can produce any output, because the backward pass starts at the end. It is fine for tagging, classification and encoders, and wrong for generation or streaming, where the future does not exist yet. A language model that generates the next token must be unidirectional.

**Dropout.** Standard dropout was reported to work poorly in RNNs because the recurrence amplifies the noise (earlier work cited by Zaremba et al.). Zaremba, Sutskever and Vinyals (2014) showed that applying dropout only to the **non-recurrent** connections (between layers and before the output) regularizes LSTMs well while leaving the memory path untouched. Gal and Ghahramani (2016) later justified dropping the recurrent connections too, provided the **same dropout mask** is reused at every time step. PyTorch's built-in `dropout` argument follows the first recipe: it applies dropout to the outputs of each layer except the last, not on the recurrent connection.

**Padded batches.** A batch holds sequences of different lengths, padded to the longest. Running the RNN over the pad positions feeds junk into the state. PyTorch's fix is to **pack** the batch: `pack_padded_sequence` takes the lengths and reorders the data step by step so the RNN only processes real positions. The packed object's `batch_sizes` says how many sequences are still active at each step.

```
lstm = nn.LSTM(input_size=4, hidden_size=3, num_layers=2, bidirectional=True, batch_first=True)
x = torch.randn(2, 5, 4); x[1, 3:] = 0.0   # sequence 2 has length 3, then 2 pad steps
out, (h, c) = lstm(x)
print(out.shape, h.shape)                   # torch.Size([2, 5, 6]) torch.Size([4, 2, 3])

packed = pack_padded_sequence(x, lengths=[5, 3], batch_first=True)
print(packed.batch_sizes.tolist())          # [2, 2, 2, 1, 1]
pout, (ph, pc) = lstm(packed)
print(h[2, 1], ph[2, 1])                    # top-layer forward state of sequence 2
# padded: [0.0286, -0.1425, 0.1807]   packed: [0.0195, -0.1111, 0.1863]
```
*Output (in the comments) from one PyTorch run; the exact numbers depend on the random initialization, but the padded and packed states always differ. out has 2 x 3 = 6 features per step (two directions). h has num_layers x num_directions = 4 rows; the third row (index 2) is layer 2, forward.*

Read the output. `batch_sizes` is [2, 2, 2, 1, 1]: both sequences are active for 3 steps, then only one. The final forward state of sequence 2 **differs** between the padded run and the packed run: the padded run kept updating the state for two pad steps. A classifier reading `h` would get the wrong summary. In a one-layer unidirectional LSTM the outputs before the padding match exactly (we checked: equal at step 3 of sequence 2), and the packed final state equals that step's output. In the bidirectional model even early outputs differ, because the backward direction started from the pad positions.

> **tip:** Shapes in PyTorch: with batch_first=True, output is (batch, time, num_directions x hidden) and h_n is (num_layers x num_directions, batch, hidden) regardless of batch_first. The LSTM returns (h_n, c_n) as a pair. pack_padded_sequence expects lengths sorted longest first unless you pass enforce_sorted=False.

**Quiz:** You build a speech recognizer that must emit words while the user is still talking. Which encoder is appropriate?
A. A bidirectional LSTM, because it sees more context
B. Either, since bidirectional RNNs can run step by step
C. A unidirectional (left to right) RNN, because the backward direction would need audio that has not arrived
D. A bidirectional RNN with packing

*Answer:* C. A unidirectional (left to right) RNN, because the backward direction would need audio that has not arrived. A backward RNN starts at the last frame, which does not exist yet in a streaming setting. Bidirectional models are for inputs available in full before any output is needed.

**Quiz:** A batch has sequences of length 10 and 4, padded to 10, and you feed the padded tensor directly to nn.LSTM. Which result is wrong for the short sequence?
A. The output at its step 2 (unidirectional, one layer)
B. The final hidden state h_n
C. The parameter count
D. The output shape

*Answer:* B. The final hidden state h_n. For a unidirectional single-layer LSTM, outputs at real positions are computed before any padding is read, so they are correct. h_n is taken after step 10, so it has absorbed 6 pad steps. Packing, or gathering the output at each sequence's true last step, fixes it.

## Lesson 11: Sequence to sequence: an encoder, a decoder and one vector between

Translation breaks every shape so far: *the black cat* becomes *le chat noir*, a different length with different word order, so there is no one-output-per-input alignment. In 2014 two groups solved it the same way. Sutskever, Vinyals and Le (*Sequence to Sequence Learning with Neural Networks*) and Cho et al. (*Learning Phrase Representations using RNN Encoder-Decoder*) used two RNNs:

1. An **encoder** reads the source sentence and its final state becomes a fixed-length vector $v$.
2. A **decoder** is a conditional language model: starting from $v$, it predicts the target one token at a time, each prediction conditioned on $v$ and the tokens before it, until it emits a special end-of-sentence token `<EOS>`.

$$
p(y_1,\dots,y_{T'} \mid x_1,\dots,x_T) = \prod_{t=1}^{T'} p\big(y_t \mid v,\ y_1,\dots,y_{t-1}\big)
$$
*Equation 1 of Sutskever et al. Each factor is a softmax over the target vocabulary. Ending every target with <EOS> lets the model define a distribution over all output lengths.*

**Animation: One translation through an encoder-decoder**
1. The encoder reads 'the black cat' one word at a time, updating its state. Nothing is output yet.
2. After the last source token, the encoder's final state v is handed to the decoder as its initial state. In Sutskever et al.'s model this vector is all the decoder ever learns about the source (Cho et al. also feed it to every decoder step).
3. The decoder starts from a start token, predicts 'le', feeds 'le' back in, predicts 'chat', and so on.
4. Emitting <EOS> stops generation. Output length is decided by the model, not fixed by the input.

Sutskever et al.'s model on WMT'14 English to French (the shared translation benchmark of the 2014 Workshop on Statistical Machine Translation): two separate LSTMs (encoder and decoder), each **4 layers of 1,000 cells**, 1,000-dimensional word embeddings, a 160,000-word source vocabulary and an 80,000-word target vocabulary, 384M parameters in total. The four layers' $h$ and $c$ make $v$ a vector of 8,000 numbers. Each encoder layer has $4 \times 1000 \times (1000 + 1000) = 8{,}000{,}000$ weights, so 4 layers make 32,000,000, matching the paper's "32M for the encoder LSTM". Training: plain SGD at learning rate 0.7, gradients clipped to norm 5, uniform initialization in plus or minus 0.08, batches of sentences of similar length for a 2x speedup. An ensemble of 5 such LSTMs reached **34.81 BLEU** (BLEU scores n-gram overlap with human reference translations, 0 to 100, higher is better), above the phrase-based statistical system's 33.30 on the same test set.

**Teacher forcing.** During training the decoder's input at step $t$ is the **true** previous target token, not its own prediction. All target positions can then be scored in one pass and the loss is the sum of cross-entropies, just like the character model. At test time no true tokens exist, so the decoder eats its own predictions. Bengio et al. (2015) point out that this mismatch "can yield errors that can accumulate quickly along the generated sequence": the model was never trained on inputs containing its own mistakes. Their **scheduled sampling** randomly replaces some true previous tokens with model samples during training, at a rate that grows over training. The mismatch is often called **exposure bias**.

**Reversing the source.** Sutskever et al. found it "extremely valuable" to feed the source sentence backwards: *c b a* instead of *a b c* when the target is *alpha beta gamma*. Test perplexity dropped from 5.8 to 4.7 and BLEU of a single model rose from 25.9 to 30.6. Their explanation: reversed, the first source words sit right next to the first target words, which creates many short dependencies that make it easy for SGD to "establish communication" between input and output.

We can reproduce the effect and the bottleneck on a toy. Task: **copy** a random string of digits (length 4 to 20). Model: a GRU encoder and GRU decoder with 64 hidden units (38,634 parameters), trained with teacher forcing for 6,000 steps; the decoder is told the output length to keep the toy simple. One version reads the source forwards, one reads it reversed. Accuracy is measured on 1,000 fresh strings per length, decoding greedily.

**Animation: Copy task, exact-sequence accuracy (%) by length**
1. Plain encoder-decoder: perfect at length 4, 79.7% at 8, 13.1% at 12, 0.0% at 16. A 64-number vector cannot hold a long string.
2. Same model, source reversed: 96.9% at 8 and 54.0% at 12. Shorter paths between matching tokens help, as Sutskever et al. found, but by length 20 both fail (0.0% and 0.0% exact).

Per-token accuracy at length 20 tells the same story: the forward model gets 98.3% of the first output digit right and 14.1% of the last (chance is 10%). The decoder starts from a summary that cannot hold 20 digits, and each wrong prediction is fed back as the next input. Bahdanau, Cho and Bengio called the fixed-length vector "a bottleneck"; lesson 13 removes it.

> **key:** An encoder-decoder maps a variable-length input to a variable-length output through one fixed-size vector. It trains with teacher forcing and generates by feeding back its own outputs. The fixed vector is its bottleneck: quality falls as inputs get longer.

**Quiz:** Why does reversing the source sentence help a plain encoder-decoder?
A. It changes the average distance between source and target words
B. It halves the number of encoder steps
C. It lets the decoder see the future
D. It puts the first source words close to the first target words, creating short dependencies that are easy to learn first

*Answer:* D. It puts the first source words close to the first target words, creating short dependencies that are easy to learn first. Sutskever et al. note the average distance is unchanged, but the first few source and target words become very close, so early gradients can link them easily. Our toy shows the same gain.

**Quiz:** At inference time a decoder trained only with teacher forcing makes an early mistake. Why can errors snowball?
A. The encoder state is overwritten
B. Teacher forcing disables the softmax
C. The decoder now conditions on its own wrong token, an input distribution it never saw in training
D. Beam search is turned off

*Answer:* C. The decoder now conditions on its own wrong token, an input distribution it never saw in training. In training the previous token was always correct. At test time a wrong token becomes the next input, a situation the model was never trained on, so one error makes the next more likely. Scheduled sampling targets exactly this.

## Lesson 12: Decoding: greedy search, beam search and length penalties

A trained decoder gives a probability for every next token. The translation we want is the most probable whole sequence, $\arg\max_y p(y \mid x)$. Searching all sequences is hopeless: with 80,000 words and 20 positions there are $80{,}000^{20}$ candidates. Two practical approximations exist.

**Greedy decoding** takes the single most likely token at each step. It is fast but can paint itself into a corner: a token that looks best now may lead only to unlikely continuations.

Tiny example. Step 1 offers A (0.5), B (0.4), C (0.1). After A, the next token is x (0.4), y (0.3) or z (0.3); after B, y is very likely (0.85). Greedy picks A then x: probability $0.5 \times 0.4 = 0.20$. But B then y has $0.4 \times 0.85 = 0.34$, higher, and greedy never looked.

**Animation: Greedy versus a beam of 2 on a two-step choice**
1. Step 1 probabilities. Greedy commits to A (0.5) and throws B away.
2. Greedy step 2: best continuation of A is x, total 0.20. Greedy returns Ax.
3. Beam of 2: keep the two best prefixes, A (0.5) and B (0.4). Expand both and score every continuation by its total probability.
4. Keep the 2 best totals: By (0.34) and Ax (0.20). The best sequence is By, which greedy missed.

**Beam search** keeps the $B$ best partial sequences (the **beam**). At every step it extends each with every possible next token, scores each extension by its total log probability, and keeps the best $B$. A hypothesis that emits `<EOS>` leaves the beam and joins the finished list. Sutskever et al. describe exactly this decoder and report that it "performs well even with a beam size of 1, and a beam of size 2 provides most of the benefits": an ensemble of 5 LSTMs scored 33.00 BLEU with beam 1, 34.50 with beam 2 and 34.81 with beam 12. Work grows linearly with $B$: each step runs the decoder on $B$ prefixes.

**Length.** Total log probability adds one negative term per token, so longer hypotheses score lower just for being longer, and plain beam search favours short outputs. GNMT (Wu et al. 2016) divides the log probability by a length penalty $lp(Y) = (5 + |Y|)^\alpha / (5 + 1)^\alpha$ with $\alpha$ tuned on held-out data, and adds a coverage penalty that rewards attending to every source word. With $\alpha = 0.6$: a 5-token hypothesis with log probability -4.0 scores $-4.0 / 1.359 = -2.944$; a 10-token one with -5.0 scores $-5.0 / 1.733 = -2.885$, so the longer one now wins although its raw probability is lower.

```
def beam_search(step_logprobs, start, B, max_len, eos):
    beam = [(0.0, [start])]                      # (total log prob, tokens)
    done = []
    for _ in range(max_len):
        cand = []
        for score, seq in beam:
            for tok, lp in step_logprobs(seq).items():   # model call per prefix
                cand.append((score + lp, seq + [tok]))
        cand.sort(key=lambda c: c[0], reverse=True)
        beam = []
        for score, seq in cand[:B]:
            (done if seq[-1] == eos else beam).append((score, seq))
        if not beam: break
    return max(done + beam, key=lambda c: c[0])
```
*A minimal beam search. Real decoders batch the B prefixes into one model call, add length normalization, and stop when the best finished hypothesis cannot be beaten.*

> **warn:** A bigger beam is not always better. It finds sequences of higher model probability, but if the model over-rates short or repetitive outputs, those are exactly what a wide beam finds. That is one reason GNMT added length and coverage penalties. GNMT typically kept 8 to 12 hypotheses and found that 4 or 2 cost only slightly in BLEU.

**Quiz:** A beam of size 3 is decoding with a vocabulary of 10,000. How many candidate extensions are scored at each step, before pruning back to 3?
A. 30,000
B. 3
C. 10,000
D. 10,000 to the power 3

*Answer:* A. 30,000. Each of the 3 prefixes is extended by every token: 3 times 10,000 = 30,000 candidates, scored by total log probability; the best 3 are kept.

**Quiz:** Without length normalization, what bias does beam search have?
A. Toward longer outputs, because they have more tokens
B. Toward shorter outputs, because each extra token adds a negative log probability
C. None, log probabilities are length independent
D. Toward outputs that repeat the source

*Answer:* B. Toward shorter outputs, because each extra token adds a negative log probability. Every token multiplies the probability by a number below 1, adding a negative log term. Shorter hypotheses collect fewer such terms, so they score higher unless the score is normalized for length.

## Lesson 13: Attention: letting the decoder look back at every source word

Bahdanau, Cho and Bengio (2014, *Neural Machine Translation by Jointly Learning to Align and Translate*) kept the encoder and decoder but removed the single vector. The encoder now hands over **one vector per source word**, and at every output step the decoder computes a fresh weighted average of them, weighted by how relevant each word is right now. They described it as letting the model "(soft-)search for parts of a source sentence that are relevant to predicting a target word". This is the first widely used **attention** mechanism.

The pieces, in the paper's notation:

1. **Annotations** $h_j$: a bidirectional RNN reads the source, and $h_j$ concatenates the forward and backward states at word $j$, so it summarizes the whole sentence with a focus around word $j$.
2. **Energies** $e_{ij}$: a small network scores how well the decoder's previous state $s_{i-1}$ matches annotation $h_j$.
3. **Weights** $\alpha_{ij}$: a softmax over $j$ turns energies into positive weights that sum to 1.
4. **Context** $c_i$: the weighted sum of annotations, a different one for every output step $i$.
5. The decoder updates $s_i = f(s_{i-1}, y_{i-1}, c_i)$ and predicts $y_i$ from $s_i$, $y_{i-1}$ and $c_i$.

$$
e_{ij} = v_a^{\top}\tanh\left(W_a s_{i-1} + U_a h_j\right), \qquad \alpha_{ij} = \frac{\exp(e_{ij})}{\sum_{k=1}^{T_x}\exp(e_{ik})}, \qquad c_i = \sum_{j=1}^{T_x}\alpha_{ij}\,h_j
$$
*The additive ('concat') alignment model. W_a, U_a and v_a are learned with the rest of the network; nothing about alignment is supervised.*

One step with numbers. Four annotations of size 2, $h_1 = (1, 0)$, $h_2 = (0, 1)$, $h_3 = (1, 1)$, $h_4 = (-1, 0.5)$, decoder state $s_{i-1} = (0.5, -1)$, $W_a = I$, $U_a = \begin{bmatrix}1&1\\-1&1\end{bmatrix}$, $v_a = (2, -1)$. Then $W_a s_{i-1} = (0.5, -1)$ for every $j$, and $U_a h_j$ is (1.00, -1.00), (1.00, 1.00), (2.00, 0.00), (-0.50, 1.50).

**Animation: Additive attention for one decoder step**
1. Energies: e_j = v_a dot tanh(W_a s + U_a h_j). For h1 that is 2 tanh(1.5) - tanh(-2) = 2.7743.
2. Softmax over the four energies gives weights that sum to 1: h1 and h3 get 0.42 and 0.40, h4 almost nothing (0.017).
3. Context c = sum of alpha_j h_j = (0.8069, 0.5719). This vector, recomputed at every output step, replaces the single fixed v.

Back to the copy task from lesson 11, now with a Bahdanau-style decoder: a bidirectional GRU encoder (32 units per direction), the additive score above and a 64-unit GRU decoder (56,106 parameters, more than the plain model's 38,634 because of the attention layers). Same data, same 6,000 steps.

**Predict:** The plain encoder-decoder copied 0.0% of length-20 strings exactly. Same data, same training steps, now with attention and a bidirectional encoder. Predict its exact accuracy at length 20.

*Answer:* **97.7%.** Per output position at length 20 it stays between 98.5% and 100.0% correct, where the plain model fell from 98.3% to 14.1%. The difficulty was never the copying; it was squeezing 20 digits through one 64-number vector.

**Animation: Copy task, exact-sequence accuracy (%): plain versus attention**
1. Plain encoder-decoder (forward source) from lesson 11: exact accuracy collapses with length.
2. With attention: 99.2% exact at length 12, 98.2% at 16, 97.7% at 20. No fixed vector has to hold the string; each output step reads the input position it needs.

**Animation: Learned attention weights while copying an 8-digit string**
1. Rows are output steps, columns are source positions; each row sums to 1. The model learned on its own to look at source position i when writing output i: a diagonal.
2. Weights are not always one-hot: at output step 6 the model spreads weight over positions 5, 6 and 7 (0.08, 0.77, 0.13), around a run of repeated zeros in the input.

On real translation (WMT'14 English to French, 30,000-word vocabularies, 1,000 hidden units), the attention model trained on sentences up to 50 words (RNNsearch-50) scored **26.75 BLEU** against **17.82** for the same-size plain encoder-decoder (RNNencdec-50), and the paper reports RNNsearch-50 "shows no performance deterioration even with sentences of length 50 or more". Trained longer, it reached 28.45 overall, still below the 33.30 of the phrase-based Moses system, and 36.15 on sentences without unknown words versus 35.63 for Moses. The learned $\alpha$ matrices also turned out to be readable word alignments, including reorderings such as adjective and noun swapping between English and French.

**Cost.** Every output step scores every source annotation, so decoding cost grows with $T_x \times T_y$, instead of a fixed amount per output step. Luong, Pham and Manning (2015) simplified the score to a dot product or a bilinear form and tried attending to a window only (local attention). The dot-product form, scaled and applied to every pair of positions in one matrix multiply, is the heart of the Transformer; Attention and the Transformer picks up from here.

> **key:** Attention replaces the encoder's single summary vector with a fresh weighted average of all encoder states at every output step. The weights come from a learned score and a softmax, are trained end to end with no alignment labels, and remove the fixed-vector bottleneck.

**Quiz:** In Bahdanau attention, what is the context vector c_i?
A. The encoder's final hidden state
B. The average of all decoder states
C. The annotation with the highest score
D. A weighted sum of all encoder annotations, with weights from a softmax over scores against the decoder state

*Answer:* D. A weighted sum of all encoder annotations, with weights from a softmax over scores against the decoder state. c_i = sum over j of alpha_ij h_j, recomputed at every output step i. Taking only the best-scoring annotation would be hard attention, which is not differentiable; the softmax keeps everything smooth.

**Quiz:** Why does attention fix the long-sentence collapse of a plain encoder-decoder?
A. The decoder no longer depends on one fixed-size vector: it can read any source position directly at each step
B. It uses a larger hidden state
C. It removes the need for a decoder
D. It reverses the source automatically

*Answer:* A. The decoder no longer depends on one fixed-size vector: it can read any source position directly at each step. The bottleneck was squeezing the whole source into v. With attention every annotation stays available, and the path from a source word to the output that needs it is one weighted sum long, not the whole sentence.

## Lesson 14: Why Transformers replaced RNNs, and why recurrence came back

By 2016 the recipe of this course was the production state of the art. Google's GNMT combined **8 encoder and 8 decoder LSTM layers** with residual connections, attention from the decoder to the encoder, sub-word units (wordpieces), beam search with length and coverage penalties and low-precision inference. In human side-by-side evaluation on isolated simple sentences it "reduces translation errors by an average of 60%" compared with Google's phrase-based system.

It also shows the weakness. Each LSTM layer is a chain: step $t$ waits for step $t-1$. GNMT spread layers across GPUs and connected attention from the bottom decoder layer to the top encoder layer "to improve parallelism". But within a layer nothing can be parallelized across time. In 2017 Vaswani et al.'s Transformer dispensed "with recurrence and convolutions entirely": every position attends to every other position in one layer, and all positions are computed at once as matrix multiplies.

**Animation: Processing 6 tokens: a recurrent layer versus self-attention**
1. Recurrent layer: 6 steps, each waiting for the previous one. On a GPU most of the hardware idles while one small step runs.
2. Self-attention: all 6 positions are processed in one batch of matrix multiplies. More total work (every pair of positions), but no step waits for another. Block lengths are illustrative, not measured.

Training is where this matters most: with teacher forcing every target is known, so a Transformer trains on a whole sequence in parallel (with a causal mask, each position attends only to earlier ones), while an RNN must still walk it step by step. The path between any two positions is also one layer long instead of $n$ steps, which helps long-range learning for the same reason attention helped lesson 13's decoder.

**But generation is recurrent anyway.** A decoder produces one token at a time, and a Transformer must keep the keys and values of every previous token (the KV cache) to attend over them: memory grows linearly with the context. An RNN carries only its fixed-size state. For a layer of width $d$, an LSTM keeps $2d$ numbers ($h$ and $c$) whatever the context length, while one attention layer keeps $2d$ numbers **per token** (fewer with grouped-query attention, which shares keys and values across heads, but still growing with every token).

**Animation: State kept per layer during generation, width d**
1. At d = 1,024 and 4,096 tokens of context, one attention layer holds about 8.4 million numbers of keys and values; an LSTM layer holds 2,048.
2. The gap is the context length itself: the ratio is exactly n tokens. That gap is why fixed-state recurrent layers are back in long-context models.

Recurrence returned in a new form. Katharopoulos et al. (2020, *Transformers are RNNs*) showed that replacing the softmax with a simple feature map lets attention be computed as a recurrence with a fixed-size matrix state, up to 4,000 times faster for long autoregressive generation in their experiments. Mamba (Gu and Dao, 2023) builds on state space models (SSMs), linear recurrences of the form $h_t = A h_{t-1} + B x_t$, $y_t = C h_t$ with no squashing between steps, and makes the SSM's parameters functions of the input so it can "selectively propagate or forget information along the sequence length dimension depending on the current token", an input-dependent forget gate in modern clothing, with linear scaling in sequence length. xLSTM (Beck et al., 2024, with Hochreiter as an author) revisits the LSTM itself with exponential gating and a matrix memory whose mLSTM variant is fully parallelizable.

The design question these models answer is the one this course keeps returning to: how to keep a fixed-size state useful over long inputs while still training in parallel. Their answers, gated linear recurrences computed chunk by chunk, are covered in Linear attention and Gated DeltaNet; models that mix a few attention layers with many recurrent ones are covered in Hybrid attention and SSM models. The limits you met here still apply: a fixed state must compress, so exact recall of arbitrary earlier tokens is where attention keeps its edge.

> **key:** Transformers won training at scale by removing the step-by-step dependency and giving every pair of positions a one-layer path. Recurrent ideas returned for inference, where a fixed-size state beats a KV cache that grows with every token. Gating, forgetting and fixed-state memory from the LSTM live on in those designs.

**Quiz:** What was the main practical reason recurrent layers lost to self-attention for training large models?
A. RNNs cannot represent long sequences at all
B. RNNs need more parameters than Transformers for the same width
C. Within a layer, step t must wait for step t-1, so computation cannot be parallelized across positions
D. Backpropagation does not work through recurrent layers

*Answer:* C. Within a layer, step t must wait for step t-1, so computation cannot be parallelized across positions. The recurrence forces sequential computation along the sequence. Self-attention computes all positions at once (more total arithmetic, but parallel), which matches GPUs and scales to large data.

**Quiz:** A chatbot generates token 10,000 of a reply. Compared with token 100, how much state must a pure LSTM decoder keep, and how much must a Transformer decoder keep?
A. Both keep 100 times more
B. The LSTM keeps the same fixed state; the Transformer's KV cache is 100 times larger
C. The LSTM keeps 100 times more; the Transformer keeps the same
D. Neither keeps any state between tokens

*Answer:* B. The LSTM keeps the same fixed state; the Transformer's KV cache is 100 times larger. The LSTM's state is h and c per layer, independent of position. The Transformer stores keys and values for every earlier token, so the cache grows linearly with context: 10,000 versus 100 tokens is 100 times more.

## Sources

- [Goodfellow, Bengio, Courville, Deep Learning, chapter 10: Sequence Modeling](https://www.deeplearningbook.org/contents/rnn.html)
- [Jurafsky and Martin, Speech and Language Processing (3rd ed. draft), chapter 14: RNNs and LSTMs](https://web.stanford.edu/~jurafsky/slp3/14.pdf)
- [Dive into Deep Learning, Backpropagation Through Time](https://d2l.ai/chapter_recurrent-neural-networks/bptt.html)
- [Hochreiter and Schmidhuber (1997), Long Short-Term Memory (PDF)](https://deeplearning.cs.cmu.edu/F23/document/readings/LSTM.pdf)
- [Pascanu, Mikolov, Bengio (2013), On the difficulty of training Recurrent Neural Networks](https://arxiv.org/abs/1211.5063)
- [Cho et al. (2014), Learning Phrase Representations using RNN Encoder-Decoder for Statistical Machine Translation](https://arxiv.org/abs/1406.1078)
- [Chung et al. (2014), Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling](https://arxiv.org/abs/1412.3555)
- [Greff et al. (2015), LSTM: A Search Space Odyssey](https://arxiv.org/abs/1503.04069)
- [Jozefowicz, Zaremba, Sutskever (2015), An Empirical Exploration of Recurrent Network Architectures](https://proceedings.mlr.press/v37/jozefowicz15.html)
- [Sutskever, Vinyals, Le (2014), Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215)
- [Bahdanau, Cho, Bengio (2014), Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)
- [Luong, Pham, Manning (2015), Effective Approaches to Attention-based Neural Machine Translation](https://arxiv.org/abs/1508.04025)
- [Bengio et al. (2015), Scheduled Sampling for Sequence Prediction with Recurrent Neural Networks](https://arxiv.org/abs/1506.03099)
- [Zaremba, Sutskever, Vinyals (2014), Recurrent Neural Network Regularization](https://arxiv.org/abs/1409.2329)
- [Gal and Ghahramani (2016), A Theoretically Grounded Application of Dropout in Recurrent Neural Networks](https://arxiv.org/abs/1512.05287)
- [Wu et al. (2016), Google's Neural Machine Translation System](https://arxiv.org/abs/1609.08144)
- [Vaswani et al. (2017), Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Katharopoulos et al. (2020), Transformers are RNNs](https://arxiv.org/abs/2006.16236)
- [Gu and Dao (2023), Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752)
- [Beck et al. (2024), xLSTM: Extended Long Short-Term Memory](https://arxiv.org/abs/2405.04517)
- [PyTorch documentation: torch.nn.LSTM](https://docs.pytorch.org/docs/stable/generated/torch.nn.LSTM.html)
- [PyTorch documentation: torch.nn.GRU](https://docs.pytorch.org/docs/stable/generated/torch.nn.GRU.html)
- [PyTorch documentation: pack_padded_sequence](https://docs.pytorch.org/docs/stable/generated/torch.nn.utils.rnn.pack_padded_sequence.html)
- [Karpathy (2015), The Unreasonable Effectiveness of Recurrent Neural Networks](https://karpathy.github.io/2015/05/21/rnn-effectiveness/)
