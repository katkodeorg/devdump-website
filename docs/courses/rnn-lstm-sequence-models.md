# Sequence models before transformers: RNNs, LSTMs, GRUs, seq2seq

Build recurrent networks from one hidden state up. Learn backprop through time, why gradients vanish, how LSTM and GRU gates fix that, encoder-decoders, beam search and the attention that led to Transformers.

ML foundations · Foundation · 14 lessons · about 150 minutes · https://devdump.katkode.com/courses/rnn-lstm-sequence-models

Why it matters: Recurrence, vanishing gradients and the first attention mechanism explain why transformers won and why state-space models bring recurrence back.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md)

## What you will learn

- Compute the forward pass of a vanilla RNN and its BPTT gradients by hand for a few steps
- Explain why the gradient to a state k steps back vanishes or explodes, and why clipping fixes only one of the two
- Trace one LSTM step and one GRU step, and explain why the cell path preserves gradients
- Choose stacking, bidirectionality, dropout placement and packing correctly for a task
- Explain how seq2seq trains with teacher forcing and decodes with greedy search or beam search
- Compute Bahdanau attention weights and a context vector for one decoder step
- Explain why Transformers replaced RNNs for training and why fixed-state recurrence returned

## Lesson 1: Why sequences need memory: windows, positions and a running state

Read this review one word at a time: *the plot was not, for once, bad*. Whether the review is praise depends on the word **not**, five words before **bad**. Every model that reads text, audio or sensor readings has the same problem. The meaning of the current item depends on earlier items, sometimes much earlier ones. Also, inputs come in different lengths.

The networks from the Neural networks and backpropagation course take a **fixed-size** vector in and give a fixed-size vector out. In this lesson we try the two obvious ways to feed them a sequence, and we see both fail. Then we arrive at the idea that this whole course builds on. The model carries a small **state** forward and updates the state at every step with the same rule.

**Attempt 1: a sliding window.** Feed the network the last $k$ words, concatenated into one vector. Early feed-forward neural language models worked this way, and n-gram counts work this way too. The window has a hard horizon: the model cannot see anything more than $k$ steps back. With $k = 3$, the model reaches *bad* and sees only *for*, *once* and a comma. The word *not* has already left the window.

**Animation: A 3-word window cannot see the word that flips the meaning**
1. The window covers the three words before 'bad'. The word 'not' sits at position 3, outside the window, so a window model has no way to know the sentence is negated.
2. Widening the window to 5 words catches 'not' here, but the next sentence can put the negation 10 words back. Every fixed k has a sentence it cannot read.
3. A running state instead: one number s that becomes 1 once 'not' has been seen and stays 1. At 'bad' the state still remembers, however far back 'not' was.

**Attempt 2: one input slot per position.** Pad every sentence to a maximum length, for example 50 words. Then feed all 50 word vectors to one big layer. Now nothing is out of reach, but two things break.

First, the network cannot read sentences longer than 50 words at all. Second, every position has its own weights. So what the network learns about *not ... bad* at positions 3 and 8 says nothing about the same pattern at positions 20 and 25. The network must learn the pattern again at every offset, from separate examples.

**Attempt 3: a state updated by a shared rule.** Keep a vector $h$, the **hidden state**, that summarizes everything the model has read so far. At each step $t$, combine the old state with the new input to get the new state: $h_t = f(h_{t-1}, x_t)$. Use the **same function $f$ and the same weights at every step**.

In the figure, the state is one number and $f$ is hand-written (the state becomes 1 when the word is *not*). A recurrent neural network (RNN) learns $f$ from data instead.

This idea fixes both failures. The state can carry information across any distance. The network shares the weights across time, so a pattern learned at one position applies at every position. The pattern also applies to lengths that the model never saw in training. In chapter 10 of *Deep Learning*, Goodfellow, Bengio and Courville name exactly this parameter sharing. They say that it lets a recurrent model generalize across positions and sequence lengths.

> **key:** A recurrent network reads a sequence one item at a time. It keeps a fixed-size hidden state and applies the same learned update at every step. One set of weights can handle any length because the network shares the update across time.

> **warn:** A running state is not free memory. The state has a fixed size, so the network must compress a long input into the state. Also, the training signal has to travel back through every update to teach the network what to keep. Both limits drive the rest of this course: gates in lessons 7 to 9, and attention in lesson 13.

**Quiz:** A model reads 3-word windows. In training, 'not' is always 1 or 2 words before the adjective that it negates. At test time, 'not' appears 4 words earlier. What happens?
A. It cannot see 'not' at all when it reads the adjective, so it cannot use it
B. It handles the case, because it learned what 'not' means
C. It sees 'not' but with smaller weight
D. It fails only if the sentence is longer than the training sentences

*Answer:* A. It cannot see 'not' at all when it reads the adjective, so it cannot use it. At the adjective, the input of a window model is only the last 3 words. A word 4 steps back is not in the input vector, so no learned weight can use the word. A recurrent model could use the word, because its state can carry 'not' forward.

**Quiz:** Why does a recurrent network use the same weights at every time step instead of separate weights per position?
A. To make each step faster on a GPU
B. Because separate weights would make backpropagation impossible
C. So that a pattern learned at one position works at every position and any sequence length
D. To keep the hidden state from growing

*Answer:* C. So that a pattern learned at one position works at every position and any sequence length. Sharing ties every position to the same rule. The result is fewer parameters and generalization across positions and lengths. Separate weights per position are trainable. But they must learn each pattern again at each offset, and they cannot handle longer inputs.

## Lesson 2: The recurrent step: one hidden state carried through time

The simplest learned version of $h_t = f(h_{t-1}, x_t)$ is one layer of a neural network whose input is the current item **and** the previous state. Jeffrey Elman's 1990 paper *Finding structure in time* used this layer. People often call it an **Elman network** or a **simple recurrent network**. This course calls it a vanilla RNN. The input $x_t$ is a vector for item $t$: a one-hot vector or an embedding of a word or character, or a frame of audio. The hidden state $h_t$ has a size $n$ that you choose.

$$
h_t = \tanh\left(W_{hh}\,h_{t-1} + W_{xh}\,x_t + b_h\right), \qquad y_t = W_{hy}\,h_t + b_y
$$
*W_xh maps the input into the state space. W_hh mixes the old state, and b_h is a bias. The function tanh squashes each entry into the range -1 to 1. The network can read an optional output y_t from the state. The first state h_0 is usually all zeros.*

You met every symbol here in the prereq course: matrix multiplies, a bias and an elementwise activation. The only new thing is the arrow from $h_{t-1}$ into step $t$. In a compact drawing, the network is one box with a loop. **Unrolled** over a sequence of length $T$, the network becomes a chain of $T$ copies of the same box. Each copy passes its state to the next copy. Unrolling changes nothing about the computation: it only draws each step separately so that you can see the data flow.

**Animation: Folded and unrolled: one cell, reused at every step**
1. Folded view: one cell with a loop. The loop means the state computed now is fed back in at the next step.
2. Unrolled over 3 steps: three copies of the same cell. They share W_xh, W_hh and b_h exactly; there is still one set of weights.
3. The state flows left to right. Step 2 cannot start until step 1 has produced h1: the steps are strictly sequential.
4. Outputs can be read at any step (here at every step). Which outputs you use depends on the task, as the next lesson shows.

Now we use numbers. Take a state of size 2 and scalar inputs, with no bias. We hand-picked the weights so that you can check every step:

$$
W_{xh}=\begin{bmatrix}0.5\\-1\end{bmatrix},\quad W_{hh}=\begin{bmatrix}0.8&-0.4\\0.3&0.9\end{bmatrix},\quad x = (1,\ 0,\ -1),\quad h_0=(0,0)
$$
*A toy RNN with a 2-number state reads a 3-step sequence of single numbers.*

**Animation: Three steps of a vanilla RNN, computed**
1. Step 1: h0 is zero, so only the input term counts: z = W_xh times 1 = (0.5, -1). tanh gives h1 = (0.4621, -0.7616).
2. Step 2: the input is 0, so the new state comes only from mixing the old one: z = W_hh h1 = (0.6743, -0.5468). The network still 'remembers' step 1.
3. Step 3: z = W_xh times -1 plus W_hh h2 = (0.1695, 0.7280), so h3 = (0.1679, 0.6219). One state of 2 numbers summarizes all three inputs.

Notice three things. First, the weights never change between steps; only $h$ changes. Second, step 2 had a zero input but a nonzero state, so $W_{hh}$ carries information from step 1 forward. Third, the arithmetic per step is fixed: two matrix-vector products for a size-$n$ state. Each step costs about $n^2 + n\,d$ multiply-adds with $d$ inputs. So a sequence of length $T$ costs $T$ times that amount, and the steps run one after another.

**Parameter count.** The weights are $W_{xh}$ ($n \times d$), $W_{hh}$ ($n \times n$) and the biases. With $d = 128$ inputs and $n = 256$ hidden units, the total is $256 \cdot 128 + 256 \cdot 256 + 256 = 98{,}560$ numbers. PyTorch's `nn.RNN` has **98,816**, because it keeps two bias vectors (`b_ih` and `b_hh`) that add together. The count does not depend on $T$ at all.

**Predict:** You run the same trained RNN on a 10-word sentence and on a 1,000-word document. How many parameters does it use for each? How much memory does the forward pass need to keep if you only want the final state?

*Answer:* **The same parameters for both**: the network shares its weights across time. If you only need the final state, you can overwrite $h$ at each step and keep only one state vector. So the memory for the states is constant in the length. (Training is different: backpropagation needs every $h_t$, as lesson 4 shows.) The 1,000-word run takes 100 times as many sequential steps.

**Quiz:** In the toy run, step 2 had input x = 0 but h2 was not zero. Why?
A. The bias b_h is nonzero
B. W_hh h1 carries the previous state into the new one
C. tanh(0) is not zero
D. The input weights are added twice

*Answer:* B. W_hh h1 carries the previous state into the new one. In the toy, the bias is zero and tanh(0) = 0. So the only nonzero term is W_hh h1: the recurrent connection that carries memory from step to step.

## Lesson 3: Training an RNN to predict the next character

An RNN is a building block. The task decides where we read its outputs and what loss we apply. Here are four common shapes:

- **many to one**: read a whole sequence and use only the final state (the sentiment of a review, the class of an audio clip).
- **many to many, aligned**: give one output per input step. Examples: tag each word with a part of speech or entity label, or predict the next character at every position.
- **one to many**: start from one input and generate a sequence (a caption from an image vector).
- **sequence to sequence**: read one sequence, then write another sequence of different length (translation). Lessons 11 to 13 cover this shape.

The cleanest training example is a **character-level language model**: at every position, the model predicts the next character. The text supplies its own labels, because the target at step $t$ is the input at step $t+1$. The output $y_t$ is a vector of **logits**, one per character in the vocabulary. Softmax turns the logits into probabilities. The loss is the **cross-entropy** of the true next character, $-\ln p_t(\text{true char})$, summed (or averaged) over all steps. Softmax and cross-entropy are the same as in the prereq course, applied once per time step.

$$
\mathcal{L} = \sum_{t=1}^{T} -\ln p_\theta\left(c_{t+1} \mid c_1, \dots, c_t\right), \qquad p_\theta(\cdot \mid c_{1..t}) = \operatorname{softmax}(W_{hy} h_t + b_y)
$$
*The state h_t summarizes c_1 to c_t, so the prediction at each step can depend on the whole prefix.*

Below, we train a 64-unit vanilla RNN in plain numpy. The code closely follows Andrej Karpathy's well-known `min-char-rnn.py`. The training text is the 856 characters of *The Zen of Python* (the text that `import this` prints). The vocabulary has 45 distinct characters. A model that knows nothing gives each character probability 1/45 and pays $\ln 45 = 3.807$ nats per character. A nat is the unit of a loss computed with the natural log.

So 3.807 nats is the loss to beat. The model has 9,965 parameters. As in Karpathy's script, training uses chunks of 25 characters and the Adagrad optimizer. Adagrad is SGD that divides the step of each weight by the square root of the sum of that weight's past squared gradients.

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
*The forward pass and the sampler. The next lesson covers the backward pass.*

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
*Real samples from this run. Each sample starts from 'B' with the same random seed (newlines show as ' / '). The last line uses temperature 0.5 at step 20000.*

Read the samples in order. First come random characters. At 500, letter-like strings appear, with spaces and newlines. At 2,000, fragments of real words appear (*be*, *implem*). By 20,000, long stretches of real lines appear (*Although never is often better tha*...).

With only 856 characters of training data, the model is **memorizing** rather than generalizing. Karpathy's essay *The Unreasonable Effectiveness of Recurrent Neural Networks* runs the same idea on megabytes of Shakespeare, Wikipedia and Linux source. There, the model produces novel text with correct-looking structure.

**Generation** runs the model on its own output. Sample a character from $p_t$, feed the character back as $x_{t+1}$, and repeat. The **temperature** divides the logits before softmax. A temperature below 1 sharpens the distribution (the 0.5 sample reproduces lines of the poem almost exactly). A temperature above 1 flattens the distribution.

The course Build a GPT from scratch covers sampling knobs such as temperature, top-k and top-p in depth. These knobs work the same way on the softmax of an RNN.

> **tip:** A loss at initialization equal to ln(vocabulary size) is a free sanity check. Such a loss means that the output layer starts near uniform. A much larger starting loss usually means badly scaled initial weights.

**Quiz:** A character model over a 100-character vocabulary starts training with loss 4.61 nats per character. What does that tell you?
A. It has already learned something
B. The learning rate is too high
C. The hidden state is too small
D. It is predicting close to uniformly, since ln 100 is about 4.61

*Answer:* D. It is predicting close to uniformly, since ln 100 is about 4.61. ln 100 = 4.605. Equal probability 1/100 on every character gives exactly that loss. So the model starts at uniform guessing, which is the expected starting point.

**Quiz:** During generation, what is fed into the RNN at step t+1?
A. The true next character from the training text
B. The most likely character at every step, always
C. The character the model just sampled at step t
D. Nothing; the state alone produces the next output

*Answer:* C. The character the model just sampled at step t. At generation time there is no true text, so the model's own sample becomes the next input. During training, the true previous character is the input instead. Lesson 11 returns to this mismatch.

## Lesson 4: Backpropagation through time, by hand

How do we get gradients for $W_{hh}$, which the network uses at every step? Unroll the network (lesson 2), and you have an ordinary computational graph: a deep chain with one layer per time step. Run ordinary backpropagation on this graph. This method is **backpropagation through time** (BPTT), the name used in Paul Werbos's 1990 paper on the method.

You need nothing new except one rule from the chain rule lesson in the prereq course. **When a variable is used in several places, its gradient is the sum of the gradients from each use**. The network uses $W_{hh}$ at every step, so its gradient is a sum over steps.

Write $z_t = W_{hh} h_{t-1} + W_{xh} x_t + b_h$ for the pre-activation. Write $\delta_t = \partial \mathcal{L} / \partial h_t$ for the gradient that arrives at the state. The state $h_t$ affects the loss through two routes. One route is its own output $y_t$ (if there is a loss at step $t$). The other route is the next state $h_{t+1}$. So the backward pass is a loop that runs from $t = T$ down to 1:

$$
\begin{aligned} \delta_t &= W_{hy}^{\top}\frac{\partial \mathcal{L}}{\partial y_t} + W_{hh}^{\top}\,\big(\delta_{t+1} \odot (1 - h_{t+1}^2)\big) \\ \frac{\partial \mathcal{L}}{\partial W_{hh}} &= \sum_{t=1}^{T} \big(\delta_t \odot (1-h_t^2)\big)\, h_{t-1}^{\top} \end{aligned}
$$
*1 - h^2 is the derivative of tanh. The first line passes the gradient one step back in time. The second line adds up one outer product per step for the shared weight.*

Continue the toy from lesson 2. Put a single output at the end, $y = h_3^{(1)} - h_3^{(2)}$ (weights $W_{hy} = (1, -1)$), with target 0.5 and squared-error loss $\mathcal{L} = \tfrac12 (y - 0.5)^2$. The forward pass gave $h_3 = (0.1679, 0.6219)$, so $y = -0.4540$ and $\mathcal{L} = 0.4550$. Now walk backward.

**Animation: BPTT on the toy RNN: the gradient walks back through the states**
1. Start at the output: dL/dy = y - 0.5 = -0.9540, so the gradient at h3 is that times W_hy: (-0.9540, 0.9540).
2. Through tanh at step 3: multiply by 1 - h3 squared to get dz3 = (-0.9271, 0.5851). Its outer product with h2 is step 3's share of dW_hh.
3. Pass back through W_hh: dh2 = W_hh transposed times dz3 = (-0.5661, 0.8974). Through tanh again: dz2 = (-0.3705, 0.6747), step 2's share added to dW_hh.
4. Step 1: dh1 = (-0.0940, 0.7555), dz1 = (-0.0739, 0.3173). Its share of dW_hh is the outer product with h0 = 0, so it adds nothing; it still contributes to dW_xh.
5. Done. The summed gradient matches a finite-difference check to about 1e-10: BPTT is just backprop on the unrolled graph.

Look at the size of the gradient that arrives at each state: $\|\delta_3\| = 1.349$, $\|\delta_2\| = 1.061$, $\|\delta_1\| = 0.761$, $\|\delta_0\| = 0.317$. Each step back multiplies by $W_{hh}^\top$ and by tanh slopes below 1. Over 3 steps, these repeated multiplications are harmless. Over 100 steps, they decide whether the network can learn anything long-range. Lesson 6 measures their effect.

**Memory.** The backward loop reads $h_t$ and $h_{t-1}$ at every step. So the forward pass must keep all $T$ states (and, in real implementations, the other activations of each step). Training memory grows linearly with sequence length, exactly as activation memory grows with depth in a feed-forward net. The next lesson shows the standard way to cap training memory.

> **key:** BPTT = unroll, then ordinary backprop. The gradient for a shared weight is the sum of its contributions over all time steps. The gradient that reaches an early state is a product of one Jacobian per step in between.

**Quiz:** In the toy, the contribution of step 1 to dW_hh was exactly zero. Why?
A. Step 1's contribution is dz1 times h0 transposed, and h0 is the zero vector
B. The gradient had vanished by step 1
C. tanh'(z1) was zero
D. W_hh is not used at step 1

*Answer:* A. Step 1's contribution is dz1 times h0 transposed, and h0 is the zero vector. Each step adds dz_t times h(t-1) transposed. At t = 1, the term is dz1 times h0, and h0 = 0. The gradient dz1 itself is not zero (it still updates W_xh). And step 1 does use W_hh; the network only multiplies W_hh by a zero state.

**Quiz:** A framework computes the gradient of W_hh for a 50-step sequence. Which statement is right?
A. It keeps 50 separate copies of W_hh and updates each one
B. It sums 50 per-step contributions into one gradient for the single shared W_hh
C. It uses only the last step's contribution
D. It averages W_hh across the 50 steps after the update

*Answer:* B. It sums 50 per-step contributions into one gradient for the single shared W_hh. There is one W_hh. Backprop through the unrolled graph produces one contribution per use, and the chain rule says to add the contributions.

## Lesson 5: Truncated BPTT: training on streams longer than memory

Take a character model trained on a 5 MB book. Full BPTT would need to keep five million hidden states. It would also make only one weight update per pass over the whole book. Neither is practical.

**Truncated backpropagation through time** cuts the stream into segments of $k$ steps. The forward pass runs continuously and carries the hidden state from one segment into the next. But the backward pass stops at each segment boundary. Each segment gives one weight update.

Here is a tiny example: a stream of 12 characters and $k = 4$. Segment 1 covers characters 1 to 4: run forward, backprop 4 steps, update. Segment 2 starts from the final state $h_4$ of segment 1 as a **constant**, a value with no gradient history. Segment 2 covers characters 5 to 8, and so on. The character RNN in lesson 3 did exactly this with $k = 25$: the variable `hprev` carried the state across chunks.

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
*The PyTorch idiom. Without detach(), the backward pass of segment 2 would try to go back into the graph of segment 1. PyTorch has already freed that graph, so it raises an error. Here h is the state of nn.RNN or nn.GRU. An nn.LSTM state is the pair (h, c), and both need detaching.*

Truncation has a cost: **no gradient ever crosses a segment boundary**. So the training signal can only directly teach dependencies up to $k$ steps long. The *Dive into Deep Learning* chapter on BPTT calls this limit a hard learning horizon. The state still carries information forward across boundaries, and the network may happen to keep useful information for longer. But nothing in the loss rewards the network for keeping it. In practice, $k$ is a tradeoff between memory and speed: longer segments mean more states in memory per update and fewer updates per epoch.

Two practical details. First, **stateful** training carries $h$ across segments. Stateful training only makes sense if consecutive batches continue the same streams. So you must lay out the data as parallel streams, not as shuffled windows. **Stateless** training resets $h$ to zero for each segment. Stateless training allows shuffling, but each segment starts with no context.

Second, truncation does nothing about the vanishing problem inside a segment. As lesson 6 shows, in a vanilla RNN the gradient can die long before $k$ steps.

> **warn:** Truncation length is not memory length. A model trained with k = 25 can in principle carry information for 1,000 steps in its state. A model trained with k = 1,000 may in practice use only the last 10. What the model learns to keep depends on the gradient that actually arrives. The next lesson is about that gradient.

**Quiz:** You train with truncated BPTT, k = 50, and stateful batches. A pattern requires the model to remember a token from 200 steps earlier. What is true?
A. The model cannot represent the information in its state
B. Truncation makes the gradient explode
C. The model is guaranteed to learn it because the state is carried forward
D. The loss gives no direct gradient linking the prediction to the token 200 steps back, so the model is not trained to keep it

*Answer:* D. The loss gives no direct gradient linking the prediction to the token 200 steps back, so the model is not trained to keep it. The state value does flow across segment boundaries, so the information could survive. But backprop stops at each boundary. No gradient from the prediction reaches the step where the model read the token, so nothing trains the network to store the token.

**Quiz:** What does h = h.detach() do at the start of each segment?
A. Keeps the hidden state's value but removes its gradient history, so backprop stops there
B. Sets the hidden state to zero
C. Moves the state to the CPU
D. Freezes the RNN weights for this segment

*Answer:* A. Keeps the hidden state's value but removes its gradient history, so backprop stops there. detach returns the same numbers without a link to the graph that produced them. The forward computation continues from the true state. The backward pass ends at the segment boundary.

## Lesson 6: Why the gradient vanishes or explodes over many steps

Start with the smallest possible RNN: one hidden unit, no input after step 1, no activation. Then $h_t = w\,h_{t-1}$, so $h_t = w^t h_0$. The gradient of $h_t$ with respect to $h_0$ is $w^t$.

With $w = 0.9$, after 50 steps that gradient is $0.9^{50} \approx 0.005$. With $w = 1.1$ it is $1.1^{50} \approx 117$. So the influence of step 0 is either almost gone or enormous. Only $w = 1$ exactly keeps the influence steady.

**Animation: The one-unit picture: the gradient is w to the power of the distance**
1. w = 0.9: the gradient reaching a state t steps back shrinks geometrically. After 50 steps it is about 0.005.
2. w = 1.1: the same exponent now grows. After 50 steps about 117, after 100 steps about 13,800.
3. w = 1.0 is the knife edge: nothing shrinks or grows. A learned weight will not sit there by accident, and a nonlinearity pushes the factor further below 1.

A real RNN has a matrix and a nonlinearity, but the structure is the same. Lesson 4 showed that each step back multiplies the gradient by the **Jacobian** of one step. The Jacobian is the matrix of derivatives of $h_t$ with respect to $h_{t-1}$:

$$
\frac{\partial h_t}{\partial h_{t-1}} = \operatorname{diag}\big(1 - h_t^2\big)\,W_{hh}, \qquad \frac{\partial h_T}{\partial h_k} = \prod_{t=k+1}^{T} \operatorname{diag}\big(1 - h_t^2\big)\,W_{hh}
$$
*A product of T - k matrices. Like a product of numbers, this product can shrink toward zero or explode. The result depends on how much each factor stretches vectors.*

Pascanu, Mikolov and Bengio (2013) made this result precise. They extended the one-unit analysis of Bengio, Simard and Frasconi (1994). Sepp Hochreiter's 1991 diploma thesis had analysed the decaying error flow earlier, as the LSTM paper recounts.

Their result uses two quantities. An eigenvector is a direction that $W_{hh}$ only stretches, by a factor called its eigenvalue. So $t$ multiplications stretch that eigenvector by $\lambda^t$, the matrix version of $w^t$. Let $\lambda_1$ be the largest absolute eigenvalue of $W_{hh}$. Let $\gamma$ be a bound on the activation's slope: $\gamma = 1$ for tanh, and $1/4$ for the sigmoid (an S-shaped function with outputs between 0 and 1).

Their result has two parts:

- $\lambda_1 < 1/\gamma$ is **sufficient** for long-term gradient components to vanish.
- $\lambda_1 > 1/\gamma$ is **necessary** for them to explode.

Strictly, their proof bounds each step by the matrix norm. The matrix norm is the most $W_{hh}$ can stretch any vector. So the guarantee is on that largest stretch. For a symmetric matrix, the largest stretch equals the largest absolute eigenvalue.

To see the effect in numbers, the next figure runs an experiment:

1. Draw random $32 \times 32$ matrices $W_{hh}$.
2. Rescale each matrix so its largest absolute eigenvalue is exactly $\rho$.
3. Run 100 steps with random inputs.
4. Measure the size of $\partial h_t / \partial h_0$.

Size here means the spectral norm. The spectral norm is the matrix norm from above: the largest factor by which a matrix stretches any vector. Each value is the geometric mean over 20 random matrices. The figure shows a linear RNN (no activation) first, then an RNN with tanh.

**Animation: Size of dh_t/dh_0 (log10) for a 32-unit RNN**
1. Linear RNN. Each row is one eigenvalue scale rho, each column a distance t. rho = 0.5 falls to 10^-15 by t = 50; rho = 1.1 grows to 10^2.3; only rho = 1.0 stays near 1 (10^0).
2. Same matrices with tanh. Every row now shrinks, even rho = 1.5 (10^-4.0 at t = 50): tanh slopes are at most 1 and usually smaller, so they pull each step's factor down.
3. Short distances survive, long ones do not: with tanh and rho = 1.5 the gradient is still 0.68 at t = 10, but 10^-9 at t = 100. Colours are clipped at plus or minus 12; cells beyond show their true value.

We simplified this experiment. Real trained networks have structured weights, not random ones. Also, an exploding direction can still appear when the state sits in the steep middle of tanh. But the direction of the effect matches a measurement in *Dive into Deep Learning*. On a trained character RNN, gradients fell below 1% within about eight steps, even though $\rho$ was about 1.8.

A common partial remedy is to start $W_{hh}$ at the identity or an orthogonal matrix. Then every direction begins with factor 1. The [IRNN of Le, Jaitly and Hinton (2015)](https://arxiv.org/abs/1504.00941) is an example. Training then moves $W_{hh}$ away from that start.

Does this effect happen in a real network, and not only in random matrices? Here is a task with one long-range dependency:

- The first symbol is A or B.
- Then come $T-1$ random distractor symbols.
- At the end, the network must output the first symbol.

Before any training, we measure the gradient of the loss with respect to the first input's embedding. We divide that gradient by the gradient at the last input. A ratio near 1 means the first step gets as much training signal as the last.

**Animation: Powers of ten lost between the last step and step 1, RNN at init**
1. 32-unit tanh RNN, PyTorch default initialization. At T = 5 the first step gets 0.14 of the last step's gradient (0.8 powers of ten lost); at T = 20 about 5 powers of ten are lost, at T = 50 about 13.

At $T = 100$ the gradient at step 1 is not small but **exactly 0.0** in float32. This result held for all three seeds we tried. The gradient has underflowed: it became smaller than the smallest number float32 can store, so it rounded to 0. At that moment the first input gets no training signal at all. (Lesson 8 holds a surprise: on this simple task, training can still escape, because other updates slowly reshape the weights.)

**Exploding** gradients have a cheap fix. Pascanu et al. proposed rescaling the whole gradient vector when its norm exceeds a threshold: if $\|g\| > \tau$, replace $g$ by $\tau\, g / \|g\|$. This **clipping** keeps the direction and caps only the step length. Sutskever et al.'s 2014 translation LSTMs clipped at norm 5. The course Training deep nets in practice covers clipping, and how to choose the threshold from logged gradient norms. In PyTorch, clipping is `torch.nn.utils.clip_grad_norm_`.

**Vanishing** gradients have no such fix. You cannot rescale a signal that has underflowed. Scaling up a tiny gradient mostly amplifies noise. So the fix has to be in the architecture, and the next lesson builds that fix.

> **key:** The gradient that reaches a state k steps back is a product of k step Jacobians. Each Jacobian is diag(tanh slope) times W_hh. Products of many factors shrink or grow exponentially. Clipping fixes exploding gradients. Vanishing gradients need a different cell.

> **warn:** A vanishing gradient does not show up as an error or a NaN. Training runs, and the loss falls. But the model quietly learns only short-range patterns. You see the problem only when you measure how much gradient reaches early steps, or when you test long-range dependencies directly.

**Quiz:** A tanh RNN's W_hh has largest absolute eigenvalue 0.8. According to Pascanu et al., what happens to long-term gradient components?
A. They explode, because 0.8 is close to 1
B. You cannot tell without knowing the inputs
C. They vanish, because 0.8 is below 1/gamma = 1 for tanh
D. They stay constant

*Answer:* C. They vanish, because 0.8 is below 1/gamma = 1 for tanh. For tanh the slope bound is gamma = 1. The condition lambda_1 < 1/gamma is sufficient for long-term components to vanish. Exploding would need lambda_1 above 1.

**Quiz:** Why can gradient clipping fix exploding gradients but not vanishing ones?
A. Clipping runs before the backward pass
B. Clipping only caps a large gradient's length; it cannot restore information about early steps that has already shrunk to nothing
C. Vanishing gradients are always NaN
D. Clipping makes the learning rate smaller

*Answer:* B. Clipping only caps a large gradient's length; it cannot restore information about early steps that has already shrunk to nothing. Clipping rescales g when g is too large. A vanished long-range component is tiny relative to the short-range components. So rescaling the whole vector does not change the balance. In float32 the component may already be exactly zero.

## Lesson 7: The LSTM cell: a protected memory with three gates

The vanishing gradient comes from a multiplication by $\operatorname{diag}(\tanh') W_{hh}$ at every step. Hochreiter and Schmidhuber's 1997 paper *Long Short-Term Memory* asked a question: what if part of the state could change without that multiplication? Their answer is a **memory cell** $c$.

The cell has a self-connection of weight exactly 1 and no squashing, so $c_t = c_{t-1} + \text{(something)}$. Along that path the error flows back unchanged. The authors called this path the **constant error carousel**. They showed tasks with time lags over 1,000 steps.

Adding into a memory at every step would fill the memory with junk. So **gates** protect the cell. A gate is a small sigmoid layer whose output, between 0 and 1, multiplies a signal elementwise. A gate value of 0 blocks, 1 passes, and 0.5 halves. The 1997 cell had an input gate and an output gate.

Gers, Schmidhuber and Cummins (2000) added the **forget gate**, which lets the cell scale down its own contents. PyTorch implements the forget-gate version without peephole connections. Peephole connections are extra weights that some papers add so the gates can also read the cell state. Greff et al.'s 2015 history of LSTM variants describes this lineage.

$$
\begin{aligned} i_t &= \sigma(W_{ii} x_t + W_{hi} h_{t-1} + b_i) & f_t &= \sigma(W_{if} x_t + W_{hf} h_{t-1} + b_f) \\ g_t &= \tanh(W_{ig} x_t + W_{hg} h_{t-1} + b_g) & o_t &= \sigma(W_{io} x_t + W_{ho} h_{t-1} + b_o) \\ c_t &= f_t \odot c_{t-1} + i_t \odot g_t & h_t &= o_t \odot \tanh(c_t) \end{aligned}
$$
*The equations as the PyTorch nn.LSTM documentation writes them (the documentation splits each bias in two). sigma is the logistic sigmoid. The circle-dot is elementwise multiplication.*

Read the equations as a small program that runs at every step:

1. **Candidate** $g_t$: what the cell could write. $g_t$ is a tanh layer of the input and the previous output, exactly like a vanilla RNN's update.
2. **Input gate** $i_t$: how much of the candidate to write, per cell entry.
3. **Forget gate** $f_t$: how much of the old memory to keep.
4. **New cell** $c_t$: keep part of the old memory, and add part of the candidate. This line is the carousel: no matrix multiply touches $c_{t-1}$.
5. **Output gate** $o_t$: how much of the (squashed) memory to expose as the hidden state $h_t$. The next step's gates and the output layer see $h_t$.

The cell state $c$ is the long-term memory, and $h$ is the working output. The state of an LSTM is the pair $(h, c)$.

**Animation: One LSTM step: gates decide what to forget, write and show**
1. Inputs to every gate: the current input x_t and the previous hidden state h(t-1). The old cell c(t-1) enters along the top line.
2. Forget: f_t multiplies the old cell elementwise. Entries with f near 1 are kept; entries with f near 0 are wiped.
3. Write: the candidate g_t, scaled by the input gate i_t, is added to what was kept. Adding, not multiplying by a matrix, is the key design choice.
4. Show: the new cell c_t goes on to the next step unchanged, and o_t times tanh(c_t) becomes the hidden state h_t.

One step with numbers. Use a cell of size 1, input $x = 1$, and an old memory $c_{t-1} = 2$. Set the previous output $h_{t-1} = 0$, so the recurrent weights do not matter this step. Pick input weights $w_i = 0.5$, $w_g = 1$, $w_o = 1$, $w_f = 0$, with forget bias $b_f = 2$ and other biases 0:

$$
\begin{aligned} i &= \sigma(0.5) = 0.6225, \quad f = \sigma(2) = 0.8808, \quad g = \tanh(1) = 0.7616, \quad o = \sigma(1) = 0.7311 \\ c_t &= 0.8808 \cdot 2 + 0.6225 \cdot 0.7616 = 1.7616 + 0.4741 = 2.2357 \\ h_t &= 0.7311 \cdot \tanh(2.2357) = 0.7311 \cdot 0.9774 = 0.7145 \end{aligned}
$$
*The forget gate keeps 88% of the old memory. The input gate writes 62% of the candidate. The output gate exposes 73% of tanh(c).*

**Predict:** Suppose that in the next 20 steps the input gate stays near 0 and the forget gate stays at exactly 1. What is c after those 20 steps? Why does that value matter for training?

*Answer:* **c stays at 2.2357.** With $f = 1$ and $i = 0$, $c_t = c_{t-1}$: the cell copies the memory unchanged. Along this path, the derivative of $c_{t+20}$ with respect to $c_t$ is $1^{20} = 1$. So a gradient that arrives at step $t + 20$ reaches step $t$ undiminished. That path is the constant error carousel. The next lesson looks at what happens when $f$ is a little less than 1.

**Cost.** Each gate is a full layer over $[x_t, h_{t-1}]$. So an LSTM has four sets of weights where a vanilla RNN has one. With 128 inputs and 256 hidden units, PyTorch's `nn.LSTM` has **395,264** parameters, exactly 4 times the 98,816 of `nn.RNN`.

In practice, implementations stack the four gate matrices into one big matrix. PyTorch's `weight_ih_l0` has shape $4n \times d$, in the order input, forget, cell, output. So one matrix multiply computes all four pre-activations.

> **key:** An LSTM keeps a separate cell state c, updated by c_t = f_t c_{t-1} + i_t g_t. Gates are sigmoid layers that scale signals between 0 and 1. The update to c uses elementwise scaling and addition, not a matrix multiply and squashing. So information and gradients can survive many steps.

> **warn:** The hidden state h and the cell state c are different. Code that returns 'the LSTM state' usually returns both: PyTorch's nn.LSTM returns output, (h_n, c_n). A stateful model silently breaks if you pass only h to the next segment, or if you swap h and c.

**Quiz:** In an LSTM, which gate decides how much of the previous cell state the cell keeps?
A. The input gate i
B. The output gate o
C. The candidate g
D. The forget gate f

*Answer:* D. The forget gate f. c_t = f_t times c_{t-1} plus i_t times g_t. Only f multiplies the old cell. The input gate scales the new candidate, and the output gate scales the part of the memory that becomes h.

**Quiz:** Why does the cell state use tanh only when producing h, and never between c_{t-1} and c_t?
A. tanh is too slow to compute at every step
B. tanh would make c negative
C. A tanh on c at every step would multiply the gradient by tanh slopes below 1 again and bring back the vanishing problem
D. PyTorch does not support tanh on the cell

*Answer:* C. A tanh on c at every step would multiply the gradient by tanh slopes below 1 again and bring back the vanishing problem. The whole point of the carousel is that c_{t-1} reaches c_t through elementwise scaling and addition only. A tanh on that path would bring back a slope factor at every step.

## Lesson 8: Why the LSTM's gradient survives, and the forget-gate bias

Lesson 6 traced the vanishing gradient to one fact. Each step back multiplies the gradient by $\operatorname{diag}(\tanh') W_{hh}$. Now take the LSTM's cell update $c_t = f_t \odot c_{t-1} + i_t \odot g_t$. Differentiate the update with respect to $c_{t-1}$, and hold the gates fixed. The result has no matrix and no tanh slope, only the forget gate:

$$
\frac{\partial c_t}{\partial c_{t-1}}\bigg|_{\text{direct}} = \operatorname{diag}(f_t), \qquad \frac{\partial c_T}{\partial c_k}\bigg|_{\text{direct}} = \operatorname{diag}\Big(\prod_{t=k+1}^{T} f_t\Big)
$$
*Along the cell path, the product of forget-gate values scales the gradient, entry by entry. Other paths (through h into the gates) also exist. The cell path is the highway.*

Every factor is between 0 and 1, and the **network chooses each factor, per entry, per step**. An entry that should remember something keeps $f \approx 1$. Its gradient then passes almost untouched. An entry that should forget sets $f \approx 0$. That entry cuts both the memory and its gradient on purpose. A vanilla RNN has no such choice: every step applies the same $W_{hh}$ to every direction.

**The catch is the start of training.** A gate's value is $\sigma(\text{pre-activation})$. With small random weights, the pre-activation is near the bias. If the forget bias is 0, then $f \approx \sigma(0) = 0.5$ at every step. The product over 10 steps is $0.5^{10} = 0.0010$. So the LSTM begins life forgetting as fast as a badly scaled RNN.

Gers et al. (2000) already advocated a positive forget bias. Jozefowicz, Zaremba and Sutskever (2015) call this bias "an important technical detail that is rarely mentioned". They recommend an initial forget bias of 1.

PyTorch does not use a positive forget bias by default: every bias starts uniform in $\pm 1/\sqrt{n}$. The forget slice is entries $n$ to $2n$ of both `bias_ih_l0` and `bias_hh_l0`. The two biases add, so fill one with 1 and the other with 0. Keras's `unit_forget_bias` defaults to True.

**Animation: Gradient kept on the cell path at init: sigmoid(b) to the power t**
1. Forget bias 0: f is about 0.5, and the cell path keeps 0.0010 of the gradient after 10 steps, 9e-16 after 50.
2. Forget bias 1: f is about 0.73. After 10 steps 0.044 survives, after 50 steps 1.6e-07. Much better, still not a perfect carousel.
3. Forget bias 3: f is about 0.95, keeping 0.09 after 50 steps and 0.0078 after 100. Training then moves each gate where the task needs it.

Now the real test, on the task from lesson 6. The first symbol is A or B, then come $T - 1$ random distractors. The network must report the first symbol at the end. We compare four 32-unit models: a vanilla RNN, an LSTM with forget bias 0, an LSTM with forget bias 1, and a GRU.

Each model trains with these settings:

- Adam with learning rate 0.003. Adam is an SGD variant. It scales each weight's step by running averages of that weight's gradient and squared gradient.
- Gradient clipping at norm 1.
- Batches of 64.
- Up to 10,000 steps, with a stop once held-out accuracy passes 99%.
- Three seeds per setting.

First, before training, how much gradient reaches the first input?

**Animation: log10 of (gradient at step 1 / gradient at step T), before training**
1. Each cell is the geometric mean over 3 seeds. Masked cells are exactly 0 in float32 for at least one seed. Forget bias 1 passes by far the most signal: about 10^-4 at T = 50 versus 10^-13 for the vanilla RNN.
2. The LSTM with forget bias 0 is only a little better than the vanilla RNN at initialization (10^-10 versus 10^-13 at T = 50): gating only helps once the gates are open.

Steps needed to pass 99% (one number per seed; *none* means the model did not solve the task in 10,000 steps):

- **vanilla RNN**: T = 20: 400/200/700; T = 50: 3000/1400/4800; T = 100: 6400/6500/5000
- **LSTM, forget bias 0**: T = 20: none/none/none; T = 50: none/none/none; T = 100: none
- **LSTM, forget bias 1**: T = 20: 100/100/100; T = 50: none/none/none; T = 100: not trained
- **GRU**: T = 20: 500/500/400; T = 50: 9100/9500/6500; T = 100: none/none/none

We trained T = 100 only for models that solved T = 50 at least once (plus one early seed of the bias-0 LSTM).

**Animation: Seeds (out of 3) that reached 99% accuracy within 10,000 steps**
1. Rows are models, columns are the distance T to remember. 3 means every seed solved the task; 0 means none did. (LSTM with bias 0 at T = 100: one seed trained. Masked cell: not trained, because no seed solved T = 50.)
2. Read across the LSTM rows: identical architecture, different forget-gate bias. Bias 0 solved 0 of its 7 runs, bias 1 solved 3 of 6.

> **warn:** The forget bias is the clearest effect. At T = 20, the same LSTM went from 0 of 3 seeds solved to 3 of 3 within 100 steps. But at T = 50, the vanilla RNN and the GRU eventually solved the task, and neither LSTM did within the budget. The distractors carry no information, so a model only has to learn to ignore them. One small task at one learning rate does not rank architectures.
> 
> The evidence that gated cells beat vanilla RNNs comes from the large comparisons in the next lesson.

Two more consequences follow.

First, the additive update $c_t = f c_{t-1} + \ldots$ plays the same role over time that a residual connection $x + F(x)$ plays over depth. Both give an identity-like path that the gradient can travel without a squashing layer. (The course Training deep nets in practice covers residuals.)

Second, gating does not prevent **exploding** gradients through the other paths. Sutskever et al. wrote that "LSTMs tend to not suffer from the vanishing gradient problem, they can have exploding gradients". They clipped every update to norm 5.

> **key:** Along the cell state, only forget-gate values multiply the gradient. The network chooses those values per entry and per step. Initialize the forget bias to about 1 so the gates start open. Otherwise an LSTM begins by forgetting as fast as a vanilla RNN.

**Quiz:** Ignoring the paths through the gates, what multiplies the gradient when it passes from c_t back to c_{t-1}?
A. The forget gate value f_t, elementwise
B. W_hh times the tanh slope
C. The input gate value i_t
D. The output gate value o_t times tanh'(c_t)

*Answer:* A. The forget gate value f_t, elementwise. c_t = f_t c_{t-1} + i_t g_t, so the direct derivative is diag(f_t). That path has no weight matrix and no squashing, so it can carry gradients far.

**Quiz:** Your LSTM language model ignores context more than about 10 tokens back. You find that the forget-gate biases started at 0. What is the most direct fix to try?
A. Disable the output gate
B. Initialize the forget-gate bias to about 1 so f starts near 0.73 instead of 0.5
C. Remove gradient clipping
D. Use a smaller hidden state

*Answer:* B. Initialize the forget-gate bias to about 1 so f starts near 0.73 instead of 0.5. With bias 0, f starts near 0.5, and the cell path halves the gradient every step: 0.5 to the 10th is about 0.001. A positive forget bias keeps the gates open at the start. Gers et al. and Jozefowicz et al. recommend this fix.

## Lesson 9: The GRU, and which LSTM gates matter in practice

The LSTM has four gate layers and two kinds of state. Cho et al. (2014) proposed a simpler unit in the paper that also introduced the RNN encoder-decoder. They describe the unit as "motivated by the LSTM unit but is much simpler to compute and implement". Today it has the name **gated recurrent unit** (GRU), the name Chung et al. (2014) use. The GRU has one state $h$ and two gates:

- The **update gate** $z_t$ decides, per entry, how much of the old state to keep versus replace.
- The **reset gate** $r_t$ decides how much of the old state the candidate can look at.

$$
\begin{aligned} r_t &= \sigma(W_{ir} x_t + W_{hr} h_{t-1} + b_r) \qquad z_t = \sigma(W_{iz} x_t + W_{hz} h_{t-1} + b_z) \\ n_t &= \tanh\big(W_{in} x_t + b_{in} + r_t \odot (W_{hn} h_{t-1} + b_{hn})\big) \\ h_t &= (1 - z_t) \odot n_t + z_t \odot h_{t-1} \end{aligned}
$$
*The GRU as the PyTorch nn.GRU documentation writes it. n_t is the candidate ('new') state.*

The last line is the important one. The new state is a **weighted average** of the old state and the candidate, with weight $z_t$ on the old state. When $z_t = 1$, the GRU copies the state unchanged. That copy is the same carousel as an LSTM with $f = 1, i = 0$. The GRU couples the two LSTM gates: whatever fraction it keeps, it replaces the rest. The GRU also has no separate cell and no output gate, so $h$ is both the memory and the output.

One step with numbers. Use a scalar state, $x = 1$, $h_{t-1} = 0.8$ and biases 0. We chose these weights by hand:

- reset pre-activation $0.5x + 1.0h$
- update pre-activation $-1.0x + 2.0h$
- candidate $\tanh(1.0x + r \cdot (-1.0 h))$

**Animation: One GRU step, entry by entry**
1. Reset gate: r = sigmoid(0.5 + 0.8) = sigmoid(1.3) = 0.7858. The candidate may see 0.7858 of the old state.
2. Update gate: z = sigmoid(-1 + 1.6) = sigmoid(0.6) = 0.6457. The new state will keep 0.65 of the old one.
3. Candidate: n = tanh(1 - r times 0.8) = tanh(1 - 0.6287) = 0.3552.
4. Mix: h = (1 - 0.6457) times 0.3552 + 0.6457 times 0.8 = 0.6424. The state moved from 0.8 about a third of the way toward the candidate.

> **warn:** Two details differ between sources. Cho et al.'s paper applies the reset gate before the matrix multiply, U(r times h). PyTorch applies the reset gate after the multiply, r times (W h + b). Also, Chung et al. (2014) write the update with z on the candidate instead of on the old state. All describe the same idea. Check the convention before you load weights from one framework into another.

**Cost.** A GRU has three gate-sized layers instead of four. So at the same hidden size, a GRU has 3/4 of an LSTM's parameters and compute. With 128 inputs and 256 hidden units, a GRU has 296,448 parameters. The LSTM has 395,264, and a vanilla RNN has 98,816 (counted from PyTorch).

**Animation: Parameters at 128 inputs and 256 hidden units (PyTorch counts)**
1. Each gate or candidate is one full layer over input and state, so cost scales with the number of them: 1 for RNN, 3 for GRU, 4 for LSTM.

**Which is better?** Two large comparisons are worth knowing:

- Chung et al. (2014) compared tanh, LSTM and GRU units on music and raw speech modelling. Both gated units clearly beat the tanh RNN. But the authors "could not make concrete conclusion on which of the two gating units was better".
- Greff et al., *LSTM: A Search Space Odyssey* (2015), ran 5,400 experiments (about 15 years of CPU time) on eight LSTM variants across speech, handwriting and music. None improved significantly on the standard LSTM. Two changes did not hurt significantly: coupling the input and forget gates (the GRU-like CIFG variant), and removing peephole connections. Two changes hurt significantly on all three datasets: removing the **forget gate**, and removing the **output activation**. The learning rate was by far the most important hyperparameter.

A third study points the same way. Jozefowicz, Zaremba and Sutskever (2015) evaluated over ten thousand architectures. They found one that beat both the LSTM and the GRU on some but not all tasks. The GRU beat a naively initialized LSTM on nearly all tasks except language modelling. But the LSTM nearly matched the GRU once its forget-gate bias started at 1 (previous lesson).

> **key:** A GRU merges the LSTM's forget and input gates into one update gate. The GRU also drops the separate cell: h_t = (1 - z) n + z h_{t-1}. A GRU is about 25% cheaper. Studies find gated units far better than vanilla RNNs. They find LSTM and GRU close enough that the task and tuning decide.

**Quiz:** In a GRU (PyTorch convention), what does z_t = 1 for every entry mean?
A. The state is reset to zero
B. The new state equals the candidate
C. The reset gate turns off
D. The GRU copies the state unchanged from the previous step

*Answer:* D. The GRU copies the state unchanged from the previous step. h_t = (1 - z) n + z h_{t-1}. With z = 1 the candidate gets weight 0 and the old state gets weight 1, so h_t = h_{t-1}. That is the same carry-forward path as an LSTM with forget gate 1 and input gate 0.

**Quiz:** According to Greff et al.'s ablation, which change to the LSTM hurt performance significantly on every dataset?
A. Removing the forget gate
B. Removing peephole connections
C. Coupling the input and forget gates
D. Adding full gate recurrence

*Answer:* A. Removing the forget gate. Removing the forget gate significantly hurt on speech, handwriting and music. Separately, removing the output activation also significantly hurt on all three. Coupling gates (CIFG) and removing peepholes did not significantly hurt. That result is part of why GRU-like simplifications work.

## Lesson 10: Stacked and bidirectional RNNs, dropout and padded batches

Real recurrent models combine a few standard pieces around the cell. Start with a tiny case: tag each word of *Ana met Bo in Rome* with an entity label. To label *Bo* well, you want the words after *Bo* (*in Rome*) as well as the words before it. You also want more than one layer of processing. Both pieces are easy to add.

**Stacking.** Run a second RNN over the sequence of hidden states that the first RNN produces. Layer $\ell$'s input at step $t$ is $h_t^{(\ell-1)}$. Each layer has its own weights and state.

Sutskever et al. (2014) used 4 layers and found "deep LSTMs significantly outperformed shallow LSTMs". Each additional layer reduced perplexity by nearly 10%. Perplexity is the exponential of the per-token cross-entropy; lower is better.

Google's 2016 translation system, Google Neural Machine Translation (GNMT), used 8 encoder and 8 decoder layers. GNMT added **residual connections** between layers "to encourage gradient flow". Training deep nets in practice covers the same residual trick.

**Bidirectional.** Schuster and Paliwal (1997) run two independent RNNs, one left to right and one right to left. They concatenate the two states at each position. Position $t$ then summarizes the whole sequence. The forward RNN gives the left context, and the backward RNN gives the right context.

**Animation: A two-layer bidirectional RNN over four words**
1. Layer 1 forward: reads Ana, met, Bo, in left to right. Each state knows only the words up to its position.
2. Layer 1 backward: a separate RNN reads right to left. Its state at 'Bo' has seen 'in' and everything after.
3. Concatenate both states at each position and feed them to layer 2 (drawn as one box per position). Layer 2 is again bidirectional in a typical tagger.

> **warn:** A bidirectional RNN needs the whole input before it can produce any output, because the backward direction starts at the end. Bidirectional RNNs are fine for tagging, classification and encoders. They are wrong for generation or streaming, where the future does not exist yet. A language model that generates the next token must be unidirectional.

**Dropout.** Dropout randomly sets some activations to zero during training, to reduce overfitting. Earlier work, cited by Zaremba et al., reported that standard dropout works poorly in RNNs because the recurrence amplifies the noise. Zaremba, Sutskever and Vinyals (2014) applied dropout only to the **non-recurrent** connections (between layers and before the output). They showed that this recipe regularizes LSTMs well and leaves the memory path untouched.

Gal and Ghahramani (2016) later justified dropping the recurrent connections too, provided you reuse the **same dropout mask** at every time step. PyTorch's built-in `dropout` argument follows the first recipe. It applies dropout to the outputs of each layer except the last, not on the recurrent connection.

**Padded batches.** A batch holds sequences of different lengths, padded to the longest. If the RNN runs over the pad positions, it feeds junk into the state. PyTorch's fix is to **pack** the batch. `pack_padded_sequence` takes the lengths and reorders the data step by step, so the RNN processes only real positions. The packed object's `batch_sizes` says how many sequences are still active at each step.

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
*Output (in the comments) from one PyTorch run. The exact numbers depend on the random initialization, but the padded and packed states always differ. out has 2 x 3 = 6 features per step (two directions). h has num_layers x num_directions = 4 rows; the third row (index 2) is layer 2, forward.*

Read the output. `batch_sizes` is [2, 2, 2, 1, 1]: both sequences are active for 3 steps, then only one. The final forward state of sequence 2 **differs** between the padded run and the packed run. The padded run kept updating the state for two pad steps. So a classifier that reads `h` would get the wrong summary.

In a one-layer unidirectional LSTM, the outputs before the padding match exactly. We checked: they are equal at step 3 of sequence 2. The packed final state equals that step's output. In the bidirectional model even early outputs differ, because the backward direction started from the pad positions.

> **tip:** Shapes in PyTorch: with batch_first=True, output is (batch, time, num_directions x hidden). The final state h_n is (num_layers x num_directions, batch, hidden) regardless of batch_first. The LSTM returns (h_n, c_n) as a pair. pack_padded_sequence expects lengths sorted longest first, unless you pass enforce_sorted=False.

**Quiz:** You build a speech recognizer that must emit words while the user is still talking. Which encoder is appropriate?
A. A bidirectional LSTM, because it sees more context
B. Either, since bidirectional RNNs can run step by step
C. A unidirectional (left to right) RNN, because the backward direction would need audio that has not arrived
D. A bidirectional RNN with packing

*Answer:* C. A unidirectional (left to right) RNN, because the backward direction would need audio that has not arrived. A backward RNN starts at the last frame, which does not exist yet in a streaming setting. Bidirectional models are for inputs that are available in full before the model must give any output.

**Quiz:** A batch has sequences of length 10 and 4, padded to 10. You feed the padded tensor directly to nn.LSTM. Which result is wrong for the short sequence?
A. The output at its step 2 (unidirectional, one layer)
B. The final hidden state h_n
C. The parameter count
D. The output shape

*Answer:* B. The final hidden state h_n. In a unidirectional single-layer LSTM, the model computes the outputs at real positions before it reads any padding, so those outputs are correct. PyTorch takes h_n after step 10, so h_n has absorbed 6 pad steps. Packing fixes the problem. So does gathering the output at each sequence's true last step.

## Lesson 11: Sequence to sequence: an encoder, a decoder and one vector between

Translation does not fit any shape we have seen so far. *the black cat* becomes *le chat noir*. The output has a different length and a different word order, so outputs do not line up one to one with inputs. In 2014 two groups solved the problem in the same way, with two RNNs. The groups were Sutskever, Vinyals and Le (*Sequence to Sequence Learning with Neural Networks*) and Cho et al. (*Learning Phrase Representations using RNN Encoder-Decoder*).

1. An **encoder** reads the source sentence. Its final state becomes a fixed-length vector $v$.
2. A **decoder** is a conditional language model. It starts from $v$ and predicts the target one token at a time. Each prediction depends on $v$ and on the tokens before it. The decoder stops when it emits a special end-of-sentence token `<EOS>`.

$$
p(y_1,\dots,y_{T'} \mid x_1,\dots,x_T) = \prod_{t=1}^{T'} p\big(y_t \mid v,\ y_1,\dots,y_{t-1}\big)
$$
*Equation 1 of Sutskever et al. Each factor is a softmax over the target vocabulary. Every target ends with <EOS>, so the model can define a distribution over all output lengths.*

**Animation: One translation through an encoder-decoder**
1. The encoder reads 'the black cat' one word at a time, updating its state. Nothing is output yet.
2. After the last source token, the encoder's final state v is handed to the decoder as its initial state. In Sutskever et al.'s model this vector is all the decoder ever learns about the source (Cho et al. also feed it to every decoder step).
3. The decoder starts from a start token, predicts 'le', feeds 'le' back in, predicts 'chat', and so on.
4. Emitting <EOS> stops generation. Output length is decided by the model, not fixed by the input.

Here is Sutskever et al.'s model for WMT'14 English to French. WMT'14 is the shared translation benchmark of the 2014 Workshop on Statistical Machine Translation.

- Two separate LSTMs, one encoder and one decoder, each with **4 layers of 1,000 cells**.
- 1,000-dimensional word embeddings.
- A 160,000-word source vocabulary and an 80,000-word target vocabulary.
- 384M parameters in total.

The $h$ and $c$ of the four layers make $v$ a vector of 8,000 numbers. Each encoder layer has $4 \times 1000 \times (1000 + 1000) = 8{,}000{,}000$ weights. So 4 layers make 32,000,000, which matches the paper's "32M for the encoder LSTM".

The authors trained with plain SGD at learning rate 0.7. They clipped gradients to norm 5 and used uniform initialization in plus or minus 0.08. They put sentences of similar length in the same batch, which gave a 2x speedup.

An ensemble of 5 such LSTMs reached **34.81 BLEU**. BLEU scores n-gram overlap with human reference translations. It goes from 0 to 100, and higher is better. The phrase-based statistical system scored 33.30 on the same test set, so the ensemble was above it.

**Teacher forcing.** During training, the decoder's input at step $t$ is the **true** previous target token, not its own prediction. So the model can score all target positions in one pass. The loss is the sum of cross-entropies, as in the character model. At test time no true tokens exist, so the decoder uses its own predictions as input.

Bengio et al. (2015) point out that this mismatch "can yield errors that can accumulate quickly along the generated sequence". The model never trained on inputs that contain its own mistakes. Bengio et al. propose **scheduled sampling**. During training, it randomly replaces some true previous tokens with model samples. The replacement rate grows over training. People often call the mismatch **exposure bias**.

**Reversing the source.** Sutskever et al. found it "extremely valuable" to feed the source sentence backwards. For example, they feed *c b a* instead of *a b c* when the target is *alpha beta gamma*. Test perplexity dropped from 5.8 to 4.7. The BLEU of a single model rose from 25.9 to 30.6.

Their explanation is about distance. In reversed order, the first source words sit right next to the first target words. The reversed order creates many short dependencies. These short dependencies make it easy for SGD to "establish communication" between input and output.

We can reproduce both the reversal effect and the bottleneck on a toy task. The task is to **copy** a random string of digits, of length 4 to 20. The model is a GRU encoder and a GRU decoder with 64 hidden units (38,634 parameters). We train the model with teacher forcing for 6,000 steps. To keep the toy simple, we tell the decoder the output length.

One version reads the source forwards, and one reads the source reversed. We measure accuracy on 1,000 fresh strings per length. We decode greedily: the decoder takes the most likely token at each step.

**Animation: Copy task, exact-sequence accuracy (%) by length**
1. Plain encoder-decoder: perfect at length 4, 79.7% at 8, 13.1% at 12, 0.0% at 16. A 64-number vector cannot hold a long string.
2. Same model, source reversed: 96.9% at 8 and 54.0% at 12. Shorter paths between matching tokens help, as Sutskever et al. found, but by length 20 both fail (0.0% and 0.0% exact).

Per-token accuracy at length 20 shows the same pattern. The forward model gets 98.3% of the first output digit right and 14.1% of the last (chance is 10%). The decoder starts from a summary that cannot hold 20 digits. Each wrong prediction then goes back in as the next input. Bahdanau, Cho and Bengio called the fixed-length vector "a bottleneck". Lesson 13 removes the bottleneck.

> **key:** An encoder-decoder maps a variable-length input to a variable-length output through one fixed-size vector. The model trains with teacher forcing. The model generates by feeding back its own outputs. The fixed vector is its bottleneck: quality falls as inputs get longer.

**Quiz:** Why does reversing the source sentence help a plain encoder-decoder?
A. It changes the average distance between source and target words
B. It halves the number of encoder steps
C. It lets the decoder see the future
D. It puts the first source words close to the first target words, so short dependencies are easy to learn first

*Answer:* D. It puts the first source words close to the first target words, so short dependencies are easy to learn first. Sutskever et al. note that the average distance does not change. But the first few source and target words become very close, so early gradients can link them easily. Our toy shows the same gain.

**Quiz:** A decoder trained only with teacher forcing makes an early mistake at inference time. Why can one error lead to more errors?
A. The encoder state is overwritten
B. Teacher forcing disables the softmax
C. The decoder now conditions on its own wrong token, an input distribution it never saw in training
D. Beam search is turned off

*Answer:* C. The decoder now conditions on its own wrong token, an input distribution it never saw in training. In training, the previous token was always correct. At test time, a wrong token becomes the next input. The model never trained on this situation, so one error makes the next error more likely. Scheduled sampling targets exactly this problem.

## Lesson 12: Decoding: greedy search, beam search and length penalties

A trained decoder gives a probability for every next token. We want the most probable whole sequence, $\arg\max_y p(y \mid x)$. A search over all sequences is hopeless. With 80,000 words and 20 positions there are $80{,}000^{20}$ candidates. Two practical approximations exist.

**Greedy decoding** takes the single most likely token at each step. Greedy decoding is fast, but it cannot undo a choice. A token that looks best now may lead only to unlikely continuations.

Here is a tiny example. Step 1 offers A (0.5), B (0.4) and C (0.1). After A, the next token is x (0.4), y (0.3) or z (0.3). After B, y is very likely (0.85). Greedy picks A and then x, with probability $0.5 \times 0.4 = 0.20$. But B then y has a higher probability, $0.4 \times 0.85 = 0.34$, and greedy never looked at that path.

**Animation: Greedy versus a beam of 2 on a two-step choice**
1. Step 1 probabilities. Greedy commits to A (0.5) and throws B away.
2. Greedy step 2: best continuation of A is x, total 0.20. Greedy returns Ax.
3. Beam of 2: keep the two best prefixes, A (0.5) and B (0.4). Expand both and score every continuation by its total probability.
4. Keep the 2 best totals: By (0.34) and Ax (0.20). The best sequence is By, which greedy missed.

**Beam search** keeps the $B$ best partial sequences, called the **beam**. At every step, beam search extends each partial sequence with every possible next token. It scores each extension by its total log probability and keeps the best $B$. A hypothesis (a candidate output sequence) that emits `<EOS>` leaves the beam and joins the finished list.

Sutskever et al. describe exactly this decoder. They report that it "performs well even with a beam size of 1, and a beam of size 2 provides most of the benefits". An ensemble of 5 LSTMs scored 33.00 BLEU with beam 1, 34.50 with beam 2 and 34.81 with beam 12. Work grows linearly with $B$, because each step runs the decoder on $B$ prefixes.

**Length.** Total log probability adds one negative term per token. So longer hypotheses score lower only because they are longer, and plain beam search favours short outputs. GNMT (Wu et al. 2016) divides the log probability by a length penalty $lp(Y) = (5 + |Y|)^\alpha / (5 + 1)^\alpha$. Wu et al. tune $\alpha$ on held-out data. GNMT also adds a coverage penalty that rewards attention to every source word.

Here is an example with $\alpha = 0.6$. A 5-token hypothesis with log probability -4.0 scores $-4.0 / 1.359 = -2.944$. A 10-token hypothesis with -5.0 scores $-5.0 / 1.733 = -2.885$. So the longer one now wins, although its raw probability is lower.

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
*A minimal beam search. Real decoders batch the B prefixes into one model call and add length normalization. They stop when no hypothesis can beat the best finished hypothesis.*

> **warn:** A bigger beam is not always better. A wide beam finds sequences of higher model probability. But if the model over-rates short or repetitive outputs, a wide beam finds exactly those outputs. That problem is one reason GNMT added length and coverage penalties. GNMT typically kept 8 to 12 hypotheses. Wu et al. found that 4 or 2 hypotheses cost only slightly in BLEU.

**Quiz:** A beam of size 3 decodes with a vocabulary of 10,000. How many candidate extensions does it score at each step, before it prunes back to 3?
A. 30,000
B. 3
C. 10,000
D. 10,000 to the power 3

*Answer:* A. 30,000. Each of the 3 prefixes gets every token as an extension: 3 times 10,000 = 30,000 candidates. Beam search scores them by total log probability and keeps the best 3.

**Quiz:** Without length normalization, what bias does beam search have?
A. Toward longer outputs, because they have more tokens
B. Toward shorter outputs, because each extra token adds a negative log probability
C. None, log probabilities are length independent
D. Toward outputs that repeat the source

*Answer:* B. Toward shorter outputs, because each extra token adds a negative log probability. Every token multiplies the probability by a number below 1, so it adds a negative log term. Shorter hypotheses collect fewer such terms. So they score higher unless you normalize the score for length.

## Lesson 13: Attention: letting the decoder look back at every source word

Bahdanau, Cho and Bengio (2014, *Neural Machine Translation by Jointly Learning to Align and Translate*) kept the encoder and decoder but removed the single vector. The encoder now passes on **one vector per source word**. At every output step, the decoder computes a fresh weighted average of these vectors. Each weight says how relevant its word is right now. The authors described the idea as letting the model "(soft-)search for parts of a source sentence that are relevant to predicting a target word". This is the first widely used **attention** mechanism.

Here are the pieces, in the paper's notation:

1. **Annotations** $h_j$: a bidirectional RNN reads the source. Each $h_j$ concatenates (joins end to end) the forward and backward states at word $j$. So $h_j$ summarizes the whole sentence, with a focus around word $j$.
2. **Energies** $e_{ij}$: a small network scores how well the decoder's previous state $s_{i-1}$ matches annotation $h_j$.
3. **Weights** $\alpha_{ij}$: a softmax over $j$ turns the energies into positive weights that sum to 1.
4. **Context** $c_i$: the weighted sum of annotations. Each output step $i$ gets a different context.
5. The decoder updates $s_i = f(s_{i-1}, y_{i-1}, c_i)$. It then predicts $y_i$ from $s_i$, $y_{i-1}$ and $c_i$.

$$
e_{ij} = v_a^{\top}\tanh\left(W_a s_{i-1} + U_a h_j\right), \qquad \alpha_{ij} = \frac{\exp(e_{ij})}{\sum_{k=1}^{T_x}\exp(e_{ik})}, \qquad c_i = \sum_{j=1}^{T_x}\alpha_{ij}\,h_j
$$
*The additive ('concat') alignment model. The network learns W_a, U_a and v_a together with all its other weights. Training uses no alignment labels.*

Here is one step with numbers. There are four annotations of size 2: $h_1 = (1, 0)$, $h_2 = (0, 1)$, $h_3 = (1, 1)$ and $h_4 = (-1, 0.5)$. The decoder state is $s_{i-1} = (0.5, -1)$. The weights are $W_a = I$, $U_a = \begin{bmatrix}1&1\\-1&1\end{bmatrix}$ and $v_a = (2, -1)$.

Then $W_a s_{i-1} = (0.5, -1)$ for every $j$. The values of $U_a h_j$ are (1.00, -1.00), (1.00, 1.00), (2.00, 0.00) and (-0.50, 1.50).

**Animation: Additive attention for one decoder step**
1. Energies: e_j = v_a dot tanh(W_a s + U_a h_j). For h1 that is 2 tanh(1.5) - tanh(-2) = 2.7743.
2. Softmax over the four energies gives weights that sum to 1: h1 and h3 get 0.42 and 0.40, h4 almost nothing (0.017).
3. Context c = sum of alpha_j h_j = (0.8069, 0.5719). This vector, recomputed at every output step, replaces the single fixed v.

Now we return to the copy task from lesson 11, with a Bahdanau-style decoder. The model has three parts:

- a bidirectional GRU encoder with 32 units per direction,
- the additive score above,
- a 64-unit GRU decoder.

The model has 56,106 parameters. That is more than the 38,634 of the plain model, because of the attention layers. The data and the 6,000 training steps are the same.

**Predict:** The plain encoder-decoder copied 0.0% of length-20 strings exactly. Now we add attention and a bidirectional encoder, with the same data and the same training steps. Predict the exact accuracy at length 20.

*Answer:* **97.7%.** At length 20, each output position stays between 98.5% and 100.0% correct. The plain model fell from 98.3% to 14.1%. The difficulty was never the copying. The difficulty was squeezing 20 digits through one 64-number vector.

**Animation: Copy task, exact-sequence accuracy (%): plain versus attention**
1. Plain encoder-decoder (forward source) from lesson 11: exact accuracy collapses with length.
2. With attention: 99.2% exact at length 12, 98.2% at 16, 97.7% at 20. No fixed vector has to hold the string; each output step reads the input position it needs.

**Animation: Learned attention weights while copying an 8-digit string**
1. Rows are output steps, columns are source positions; each row sums to 1. The model learned on its own to look at source position i when writing output i: a diagonal.
2. Weights are not always one-hot: at output step 6 the model spreads weight over positions 5, 6 and 7 (0.08, 0.77, 0.13), around a run of repeated zeros in the input.

The attention model also worked on real translation. The setup was WMT'14 English to French, with 30,000-word vocabularies and 1,000 hidden units. The attention model trained on sentences up to 50 words (RNNsearch-50) scored **26.75 BLEU**. The plain encoder-decoder of the same size (RNNencdec-50) scored **17.82**. The paper reports that RNNsearch-50 "shows no performance deterioration even with sentences of length 50 or more".

With longer training, RNNsearch-50 reached 28.45 overall. That score is still below the 33.30 of the phrase-based Moses system. On sentences without unknown words, it scored 36.15 versus 35.63 for Moses. The learned $\alpha$ matrices also turned out to be readable word alignments. These alignments include reorderings, such as the swap of adjective and noun between English and French.

**Cost.** Every output step scores every source annotation. So decoding cost grows with $T_x \times T_y$, not by a fixed amount per output step. Luong, Pham and Manning (2015) simplified the score to a dot product or a bilinear form. They also tried attention over a window only (local attention).

The Transformer scales the dot-product score and applies it to every pair of positions in one matrix multiply. This scaled dot-product form is the core of the Transformer, and the course Attention and the Transformer continues from here.

> **key:** Attention replaces the encoder's single summary vector. At every output step, the decoder takes a fresh weighted average of all encoder states. The weights come from a learned score and a softmax. The whole network trains end to end, with no alignment labels. Attention removes the fixed-vector bottleneck.

**Quiz:** In Bahdanau attention, what is the context vector c_i?
A. The encoder's final hidden state
B. The average of all decoder states
C. The annotation with the highest score
D. A weighted sum of all encoder annotations, with weights from a softmax over scores against the decoder state

*Answer:* D. A weighted sum of all encoder annotations, with weights from a softmax over scores against the decoder state. c_i = sum over j of alpha_ij h_j. The decoder recomputes c_i at every output step i. Taking only the best-scoring annotation would be hard attention, which is not differentiable. The softmax keeps everything smooth.

**Quiz:** Why does attention fix the long-sentence collapse of a plain encoder-decoder?
A. The decoder no longer depends on one fixed-size vector: it can read any source position directly at each step
B. It uses a larger hidden state
C. It removes the need for a decoder
D. It reverses the source automatically

*Answer:* A. The decoder no longer depends on one fixed-size vector: it can read any source position directly at each step. The bottleneck was the squeeze of the whole source into v. With attention, every annotation stays available. The path from a source word to the output that needs it is one weighted sum long, not the whole sentence.

## Lesson 14: Why Transformers replaced RNNs, and why recurrence came back

By 2016 the recipe of this course was the production state of the art. Google's GNMT combined these parts:

- **8 encoder and 8 decoder LSTM layers** with residual connections,
- attention from the decoder to the encoder,
- sub-word units (wordpieces),
- beam search with length and coverage penalties,
- low-precision inference.

Google tested GNMT in human side-by-side evaluation on isolated simple sentences. There, GNMT "reduces translation errors by an average of 60%" compared with Google's phrase-based system.

GNMT also shows the weakness of this recipe. Each LSTM layer is a chain: step $t$ waits for step $t-1$. GNMT spread layers across GPUs. It connected attention from the bottom decoder layer to the top encoder layer "to improve parallelism". But within a layer, nothing can run in parallel across time.

In 2017, Vaswani et al.'s Transformer dispensed "with recurrence and convolutions entirely". In one layer, every position attends to every other position. The layer computes all positions at once as matrix multiplies.

**Animation: Processing 6 tokens: a recurrent layer versus self-attention**
1. Recurrent layer: 6 steps, each waiting for the previous one. On a GPU most of the hardware idles while one small step runs.
2. Self-attention: all 6 positions are processed in one batch of matrix multiplies. More total work (every pair of positions), but no step waits for another. Block lengths are illustrative, not measured.

Training is where this difference matters most. With teacher forcing, every target is known. So a Transformer trains on a whole sequence in parallel, while an RNN must still walk the sequence step by step. A causal mask (a rule that hides later positions) makes each position attend only to earlier ones. The path between any two positions is also one layer long instead of $n$ steps. That short path helps long-range learning, for the same reason attention helped the decoder in lesson 13.

**But generation is recurrent anyway.** A decoder produces one token at a time. A Transformer must keep the keys and values of every previous token to attend over them. This store is the KV cache, and its memory grows linearly with the context. An RNN carries only its fixed-size state.

Take a layer of width $d$. An LSTM keeps $2d$ numbers ($h$ and $c$), whatever the context length. One attention layer keeps $2d$ numbers **per token**. Grouped-query attention shares keys and values across heads, so it keeps fewer numbers. But the number still grows with every token.

**Animation: State kept per layer during generation, width d**
1. At d = 1,024 and 4,096 tokens of context, one attention layer holds about 8.4 million numbers of keys and values; an LSTM layer holds 2,048.
2. The gap is the context length itself: the ratio is exactly n tokens. That gap is why fixed-state recurrent layers are back in long-context models.

Recurrence returned in a new form. Katharopoulos et al. (2020, *Transformers are RNNs*) replaced the softmax with a simple feature map. They showed that you can then compute attention as a recurrence with a fixed-size matrix state. In their experiments, the recurrent form was up to 4,000 times faster for long autoregressive generation.

Mamba (Gu and Dao, 2023) builds on state space models (SSMs). SSMs are linear recurrences of the form $h_t = A h_{t-1} + B x_t$, $y_t = C h_t$, with no squashing between steps. Mamba makes the parameters of the SSM functions of the input. So the model can "selectively propagate or forget information along the sequence length dimension depending on the current token". That ability is an input-dependent forget gate in a modern form. Mamba scales linearly in sequence length.

xLSTM (Beck et al., 2024, with Hochreiter as an author) revisits the LSTM itself. It adds exponential gating and a matrix memory. Its mLSTM variant, which uses the matrix memory, is fully parallelizable.

These models answer the question that this course asks again and again. How can a fixed-size state stay useful over long inputs while the model still trains in parallel? Their answers are gated linear recurrences, computed chunk by chunk. The course Linear attention and Gated DeltaNet covers these recurrences. The course Hybrid attention and SSM models covers models that mix a few attention layers with many recurrent ones.

The limits you met here still apply. A fixed state must compress. So exact recall of arbitrary earlier tokens is where attention keeps its advantage.

> **key:** Transformers won at large-scale training for two reasons. They removed the step-by-step dependency, and they gave every pair of positions a one-layer path. Recurrent ideas returned for inference. There, a fixed-size state beats a KV cache that grows with every token. Gating, forgetting and fixed-state memory from the LSTM remain in those designs.

**Quiz:** What was the main practical reason recurrent layers lost to self-attention for training large models?
A. RNNs cannot represent long sequences at all
B. RNNs need more parameters than Transformers for the same width
C. Within a layer, step t must wait for step t-1, so computation cannot be parallelized across positions
D. Backpropagation does not work through recurrent layers

*Answer:* C. Within a layer, step t must wait for step t-1, so computation cannot be parallelized across positions. The recurrence forces sequential computation along the sequence. Self-attention computes all positions at once. That is more total arithmetic, but it runs in parallel, so it matches GPUs and scales to large data.

**Quiz:** A chatbot generates token 10,000 of a reply. Compare it with token 100. How much state must a pure LSTM decoder keep, and how much must a Transformer decoder keep?
A. Both keep 100 times more
B. The LSTM keeps the same fixed state; the Transformer's KV cache is 100 times larger
C. The LSTM keeps 100 times more; the Transformer keeps the same
D. Neither keeps any state between tokens

*Answer:* B. The LSTM keeps the same fixed state; the Transformer's KV cache is 100 times larger. The LSTM's state is h and c per layer, and it does not depend on position. The Transformer stores keys and values for every earlier token. So the cache grows linearly with context: 10,000 versus 100 tokens is 100 times more.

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
