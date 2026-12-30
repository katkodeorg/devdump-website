# Latent reasoning: chain of continuous thought (Coconut)

How Coconut lets an LLM reason by feeding its last hidden state back as input: mechanism, curriculum, a build-it forward, latent search and its theory, pause vs recurrent depth, and the methods that followed.

LLMs and training · Advanced · 8 lessons · about 118 minutes · https://devdump.katkode.com/courses/latent-reasoning-coconut

Why it matters: Coconut trains models to reason in hidden states instead of tokens.

Prerequisites: [How LLMs are trained: pretraining, SFT, RLHF](https://devdump.katkode.com/courses/study-how-llms-are-trained-pretraining-sft-rlhf.md)

## What you will learn

- Explain why sampling a token at every reasoning step loses information and forces early commitment
- Trace how Coconut builds input sequences in latent mode and count the forward passes it needs
- Construct the training sequence and loss mask for any curriculum stage given c and the step count
- Implement and test Coconut's multi-pass training forward with a KV cache, and explain its memory cost
- Explain how one continuous thought can hold several frontier nodes and why delaying commitment helps planning
- Explain why D continuous thoughts suffice for reachability on a graph of diameter D vs O(n^2) steps for the best known discrete CoT
- Compare Coconut with pause tokens, filler tokens, iCoT and recurrent depth on cost, depth and auditability
- Compare CODI, Soft Thinking, CoLaR and Token Assorted on training needs, cost, accuracy and auditability

## Lesson 1: Why reasoning in word tokens is a bottleneck

Recall from how LLMs are trained: a decoder-only model (a stack of transformer layers in which each position attends only to earlier positions) reads a sequence of token embeddings, runs it through its layers, and predicts the next token. **Chain-of-thought (CoT)** means the model writes intermediate reasoning steps as ordinary tokens before the answer. Wei et al. (2022) showed that prompting a 540B-parameter model with just eight worked examples of such steps reached state-of-the-art accuracy on GSM8K, a set of grade-school math word problems.

Why does writing help at all? A transformer has a fixed number of layers, so one forward pass can do only a bounded amount of sequential computation. When an output token is fed back as the next input, the next pass can build on it. Each new pass computes only the new position: the attention keys and values of earlier positions are kept in a **key-value (KV) cache** and reused. Theory papers cited by Coconut (Feng et al. 2023) describe this as CoT raising the **effective depth** of the model. The written tokens are the model's scratch memory.

Hao et al. (FAIR, Meta's Fundamental AI Research lab), the authors of **Coconut** (Chain of Continuous Thought), argue that words are a poor medium for that scratch memory. Most tokens in a reasoning chain exist for fluency, a few critical tokens need real planning, yet every token gets about the same compute. Their experiments use **GPT-2**, OpenAI's 2019 model, in its smallest size: 12 layers, a vocabulary of 50,257 tokens and 768 numbers per position.

Three names for the parts of one decoding step. At each position the last layer outputs a vector, the **last hidden state** $h$, after a final normalization layer (a layer norm that rescales the vector to a standard size). The **language model (LM) head** is a matrix $W$ that turns $h$ into one score per vocabulary token, and softmax turns those scores into next-token probabilities. The **embedding table** $e(x)$ maps a token $x$ to the input vector for the next position. Watch where the information goes in one step of decoding.

**Animation: The decode loop and Coconut's shortcut**
1. Ordinary chain-of-thought decoding. One forward pass turns the input vector into a hidden state, the LM head turns it into a distribution, one token is sampled, and its embedding becomes the next input.
2. The bottleneck. The top layer's result reaches the next pass only through one discrete choice; earlier positions' keys and values are still attended, but the deepest computation is cut down to a token. A GPT-2 token identifies one of 50,257 entries, at most about 15.6 bits, and sampling commits to it.
3. Coconut in latent mode: skip the LM head, the sampling and the lookup. The last hidden state itself is placed in the next input slot. Nothing is discretized, so the whole chain stays differentiable: gradients can flow back through every step.
4. After the <eot> (end of thought) marker the model returns to language mode and the normal loop resumes to write the answer. The latent steps leave no tokens in the output.

Where does 15.6 bits come from? Picking one of $N$ equally likely options takes $\log_2 N$ bits, because each yes or no bit halves the options. $2^{16}$, which is 65,536, is just above 50,257, so $\log_2 50{,}257 \approx 15.6$. A sampled token can carry at most that, while the hidden state it came from holds 768 real numbers.

$$
\log_2 50257 \approx 15.6 \text{ bits per token} \qquad \text{vs.} \qquad h_t \in \mathbb{R}^{768}
$$
*A sampled GPT-2 token names one vocabulary entry. The hidden state it was sampled from is a 768-dimensional real vector. This compares raw capacity only, not how much useful information the model actually stores; the cached keys and values still carry information sideways.*

The loop also forces a **commitment**. If the model is unsure whether step 2 should go left or right in a search problem, it must still emit one token, and every later step is conditioned on that choice. The hidden state just before sampling could have kept both options alive.

> **warn:** Misconception: Coconut does not shrink the model or skip layers. Each latent step is still a full forward pass through all layers. What it removes is the trip through the LM head, sampling and the embedding table between passes.

**Predict:** Suppose you take a model trained only with ordinary next-token prediction and, at inference, simply feed its last hidden state back as the next input. What do you expect?

*Answer:* Expect it to fail. The input layer was trained only on vectors from the embedding table, and a last hidden state (taken after the final normalization layer) is a kind of input the model never saw in training. Nothing taught it what a useful thought looks like. Coconut therefore needs a **training procedure**, the subject of lesson 3. Lesson 8 shows a training-free variant, Soft Thinking, that avoids the problem by feeding a mixture of real token embeddings instead.

> **key:** Coconut's one change: in latent mode, the next input embedding is the previous position's last hidden state instead of the embedding of a sampled token.

**Quiz:** In one step of ordinary CoT decoding, which operation discards the most information about the model's internal state?
A. The attention layers, because they average over earlier positions
B. Sampling a single token from softmax(W h), since only its identity is passed on
C. The final layer normalization before the LM head
D. The positional encoding added to the next input

*Answer:* B. Sampling a single token from softmax(W h), since only its identity is passed on. The next pass sees only e(x) for the one sampled token, a vector chosen from a fixed table of 50,257 rows. Everything else in the 768-dimensional h(t), including how probable the alternatives were, is dropped. Attention and normalization transform information but pass a full vector on.

**Quiz:** Why does writing reasoning tokens let a fixed-depth transformer solve problems it cannot solve in one pass?
A. Generated tokens are fed back as inputs, so later passes can build on earlier results, increasing effective serial depth
B. Longer outputs give the attention softmax a sharper distribution
C. Each written token adds new trainable parameters at inference
D. The KV cache stores the answer before it is written

*Answer:* A. Generated tokens are fed back as inputs, so later passes can build on earlier results, increasing effective serial depth. Each pass has bounded depth L. Feeding outputs back chains passes together, so n written steps allow roughly n x L layers of sequential computation. Coconut keeps this feedback loop but passes a vector instead of a token.

## Lesson 2: The continuous thought: hidden state in, hidden state out

Coconut's notation: for input tokens $x_1, \dots, x_T$ let $E_t = [e(x_1), \dots, e(x_t)]$ be the input embeddings, $H_t = \text{Transformer}(E_t)$ the last-layer hidden states, and $h_t$ the row for position $t$. A normal model predicts $x_{t+1}$ with $\text{softmax}(W h_t)$, where $W$ is the LM head.

Coconut adds two special tokens. `<bot>` (begin of thought) switches the model into **latent mode** and `<eot>` (end of thought) switches it back to **language mode**. Between them, each input slot receives the previous position's last hidden state. That vector is called a **continuous thought**. As a formula: up to and including `<bot>` at position $i$, the inputs are token embeddings; at each later position $t$ before `<eot>` at position $j$, the input is $h_{t-1}$, the hidden state one position back.

$$
E_t = [\,e(x_1), \dots, e(x_i),\; h_i,\, h_{i+1}, \dots, h_{t-1}\,] \quad \text{for } i < t < j
$$
*Latent mode with <bot> at position i and <eot> at position j. After j the inputs revert to token embeddings. The paper notes h has already passed the final normalization layer, so its magnitude stays reasonable.*

**Animation: What fills each input slot during latent mode**
1. A question of 3 tokens, then <bot>, three latent slots, <eot> and the answer. In the official code the slots hold a placeholder <latent> id whose embedding is overwritten before use.
2. Pass 1 embeds the question and <bot> normally: e(Q1) to e(bot). The last hidden state at position 4, h4, is the first continuous thought.
3. Pass 2: h4 goes into slot 5 as an input embedding. Its output at position 5, h5, is thought 2. With a KV cache only the new position is computed.
4. Pass 3: h5 fills slot 6 and produces h6, the third thought. Each thought exists only after the previous pass finishes, so these passes are strictly sequential.
5. h6 fills slot 7, then <eot> is embedded normally. From here the model is in language mode and decodes the answer token by token, attending to all three thoughts.

During latent mode, $\text{softmax}(W h_t)$ is simply not used: the thought is never mapped back to a word. The paper still computes it as a **probe**, a read-out used only to inspect what a thought encodes, as lesson 5 will show.

**Animation: Inference with three continuous thoughts**
1. Simplified from the official Coconut code (which also reuses the KV cache). The question has 3 tokens, so with <bot> the input holds 4 embeddings.
2. First forward pass. The hidden state at the last position, after the final normalization layer, is thought 1 (h4 in the figure above).
3. Loop iteration k = 0: append the vector h4 itself, run another pass, read off h5.
4. Iteration k = 1: append h5, run pass 3, read h6. The loop ran n_thoughts - 1 = 2 times.
5. Append the last thought and the <eot> embedding: 8 input vectors. Ordinary decoding writes the answer from here.

Training uses the same feedback, which makes it expensive. If a training example has $n$ latent thoughts, Coconut runs $n + 1$ forward passes: one per thought, each producing the next thought, and a final pass that computes the loss on the remaining text. A KV cache avoids recomputing earlier positions, but the passes cannot run in parallel the way teacher-forced token training can. **Teacher forcing** is the usual way to train on text: every target token is known in advance, so the true previous tokens are fed in and all positions are computed in one parallel pass. Lesson 3's curriculum adds thoughts in **stages**, so later stages have more thoughts and need more passes. And since each thought is computed from the previous passes, the loss on the final text backpropagates through all $n + 1$ passes (backpropagation through the chain of thoughts, like backpropagation through time in a recurrent network), so every pass's activations must be kept for the backward pass. Lesson 4 builds this forward and measures that memory.

At inference the model must also know when to leave latent mode. `<bot>` is placed right after the question. For `<eot>` the authors tried a learned binary classifier on the thoughts and simply padding to a fixed number of thoughts; both worked comparably, so the experiments use the fixed length.

> **warn:** Misconception: a continuous thought is not the embedding of the most likely next word. It is never rounded to any vocabulary entry. Decoding it with the LM head is a diagnostic only.

> **key:** n continuous thoughts cost n sequential forward passes at inference, plus the normal answer decoding, and n + 1 sequential passes per training example, with no tokens emitted for the latent steps.

**Quiz:** In latent mode at position t (between <bot> and <eot>), what is the input vector?
A. The embedding of the argmax token of softmax(W h at t-1)
B. A learned <pause> embedding that is the same at every latent position
C. The last hidden state h at position t-1, after the final normalization
D. The average of all previous token embeddings

*Answer:* C. The last hidden state h at position t-1, after the final normalization. Coconut feeds h(t-1) directly. Taking the argmax token would be ordinary greedy CoT, and a fixed learned embedding is what pause tokens do. Only the direct feedback lets each latent input depend on the full previous computation.

**Quiz:** The GSM8k Coconut model uses c = 2 thoughts per reasoning step and 3 latent stages, so its final stage has 6 thoughts. How many sequential forward passes does one training example in that stage need?
A. 1, because training uses teacher forcing
B. 6
C. 7
D. 12

*Answer:* C. 7. n latent thoughts need n passes to create them plus one more pass to score the remaining tokens: 6 + 1 = 7. Teacher forcing cannot help, because the inputs at the latent slots do not exist until the previous pass has run.

## Lesson 3: Teaching a model to think without words: the curriculum

The ideal would be to train continuous thoughts end to end from question and answer pairs alone, letting gradient descent discover what a useful thought is. Coconut tried exactly that (the **without curriculum** variant, written w/o curriculum in the paper's table, which trains directly on questions and answers with no written steps) and it did no better than a model that answers immediately. The thoughts need a guide.

The guide comes from earlier work on **implicit chain of thought**. **Distillation** trains one model, the student, to imitate another, the teacher. Deng et al. (2023) distilled a CoT teacher so that reasoning happens 'vertically' across a student's layers instead of 'horizontally' across written tokens. Deng, Choi and Shieber (2024) then proposed **Stepwise Internalization (iCoT)**: start from a CoT-trained model and gradually delete CoT tokens from the front of the chain while fine-tuning, until only the answer remains.

$$
s(t) = \left\lfloor \Delta \, \frac{t}{T} \right\rfloor
$$
*iCoT's linear schedule: s(t) tokens are removed at training step t, with T steps per epoch, so Delta tokens are removed per epoch (Delta = 8 for multiplication: 8, 16, 24 tokens after epochs 1, 2, 3).*

iCoT needed two stabilizers. It **resets the optimizer** each time another token is removed, because AdamW's running moment estimates are tuned to the old loss. **AdamW** (Adam with decoupled weight decay) keeps, for every weight, running averages of its recent gradients and of its squared gradients, called the first and second moments, and sizes each step by them. When a token is removed the loss changes abruptly, and averages built on the old loss give badly sized steps.

It also uses **removal smoothing**: remove $s(t) + o$ tokens, where the random offset $o = 0, 1, 2, \dots$ has $P(o) \propto e^{-\lambda o}$: each extra token is $e^{-\lambda}$ times less likely, and $\lambda$ sets how fast. The weights form a geometric series that sums to $1 / (1 - e^{-\lambda})$, so $P(o = 0) = 1 - e^{-\lambda}$. With $\lambda = 4$, $P(o = 0) = 1 - e^{-4} \approx 0.98$, so about 2% of examples preview the next stage. With it, GPT-2 Small reached up to 99% on 9-by-9 multiplication with no written steps.

Coconut adopts the staging idea but swaps the deleted text for thoughts. At stage $k$, the first $k$ reasoning steps are replaced by $k \times c$ continuous thoughts, where $c$ (thoughts per step) is a hyperparameter. If a chain has fewer than $k$ steps, all language steps are removed. Questions and thoughts are masked out of the loss: no cross-entropy is computed at those positions. The example below comes from **ProsQA**, a logic dataset of made-up 'Every X is a Y' facts that the authors built; lesson 5 covers it.

**Animation: The curriculum on one ProsQA example (c = 1)**
1. Stage 0 is ordinary CoT training. S1 to S3 are 'Tom is a terpus.', 'Every terpus is a brimpus.', 'Every brimpus is a lempus.' The question and markers are masked (-); steps and answer get cross-entropy (CE).
2. Stage 1: the first language step is removed and replaced by c = 1 continuous thought. The loss is still on S2, S3 and the answer. Nothing asks the thought to reproduce S1.
3. Stage 2: two steps become two thoughts. The thought positions carry no loss; they are trained only through gradients from the text that follows them.
4. Stage 3: all three steps are latent, so the model must go from question to answer through thoughts alone. The optimizer state is reset at every stage switch.
5. ProsQA uses 6 latent stages because the longest chains have 6 steps. Stage k always inserts k thoughts, so in stage 6 this 3-step example has 6 thoughts; pad_latent_to_max keeps 6 in later epochs and at inference instead of trimming to 3.

> **key:** The objective never asks a thought to compress the step it replaced. Thoughts are trained only by how much they help predict the remaining steps and the answer, so they are free to become something other than a paraphrase of the text.

The bars compare training recipes on the same GPT-2. **No-CoT** is fine-tuned to answer directly with no reasoning steps; iCoT is the stepwise internalization above.

**Animation: Same model, different training (Table 1, accuracy %)**
1. GSM8k, GPT-2. Without the curriculum Coconut (14.4) does no better than answering directly (16.5). With it, 34.1. iCoT's 30.0 is quoted from the iCoT paper.
2. ProsQA. The no-curriculum run again lands at the no-CoT level (76.1 vs 76.7), while every staged method exceeds 95. On this task even staged training without thoughts nearly suffices.

Two controls in the bars isolate the role of thoughts. **Pause as thought** runs the same curriculum but puts fixed `<pause>` tokens in the thought slots (one special learned token, the same in every slot); **without thought** (w/o thought) runs the curriculum with no extra slots at all. On GSM8k both trail real continuous thoughts (24.1 and 21.6 vs 34.1), which the authors read as GSM8k needing the extra computation that chained thoughts provide.

**Predict:** On GSM8k, accuracy rose as c went from 0 to 1 to 2 thoughts per step. What do you expect at c = 3?

*Answer:* It got slightly **worse**, with higher variance across seeds. The training logs showed a sharp loss spike at stage transitions, especially the last, when three thoughts are added at once. The authors suggest finer schedules that add one thought at a time and remove fewer language tokens, as iCoT does.

**Quiz:** A GSM8k Coconut model uses c = 2. In training stage 2, what does an example with 4 reasoning steps look like?
A. Question, <bot>, 2 thoughts, <eot>, steps 3 and 4, answer
B. Question, <bot>, 4 thoughts, <eot>, steps 3 and 4, answer
C. Question, <bot>, 4 thoughts, <eot>, answer only
D. Question, <bot>, 2 thoughts, <eot>, steps 2, 3 and 4, answer

*Answer:* B. Question, <bot>, 4 thoughts, <eot>, steps 3 and 4, answer. Stage k removes the first k steps and inserts k x c thoughts: 2 x 2 = 4 thoughts. Steps 3 and 4 remain in language and carry the loss, together with the answer.

**Quiz:** Why does Coconut, like iCoT, reset the optimizer state when the training stage changes?
A. To free GPU memory used by the KV cache
B. Because the loss suddenly changes, and Adam-style moment estimates from the old stage can produce badly scaled updates
C. Because the vocabulary changes when <bot> and <eot> are added
D. To force the model to forget the language reasoning steps

*Answer:* B. Because the loss suddenly changes, and Adam-style moment estimates from the old stage can produce badly scaled updates. Each stage is effectively a new task: some text targets disappear and new latent slots appear. iCoT found that without resets the accuracy collapsed and did not recover. Coconut follows iCoT and resets at stage switches.

## Lesson 4: Build Coconut: stage data, loss mask and the multi-pass forward

Lesson 2 traced inference with three thoughts. Training is where implementations go wrong, usually in one of three places: the hidden state is read from the wrong position, labels are left on the latent slots, or the KV cache is misused between passes. This lesson rebuilds the training path of the official [facebookresearch/coconut](https://github.com/facebookresearch/coconut) code (`run.py`, `dataset.py`, `coconut.py`) on a tiny GPT-2-shaped model and checks it with two tests.

**Step 1, tokens.** `run.py` adds three tokens to the GPT-2 tokenizer: `<|start-latent|>` (the paper's `<bot>`), `<|end-latent|>` (`<eot>`) and `<|latent|>`, a placeholder id that marks each thought slot. It resizes the embedding table and copies the embedding of an existing token, `<<`, into the three new rows; a code comment says this helps stabilize training. GPT-2 ties its input embeddings and LM head (they share one matrix), so the copy also sets the new output rows.

**Step 2, stage data.** `dataset.py` turns one example into a training sequence for stage $k$: question, `<bot>`, $k \times c$ latent slots, `<eot>`, the steps that remain, then `### ` plus the answer and an end-of-sequence token. Labels are `-100` (PyTorch's ignore index: no loss) on the question, both markers and every latent slot.

```
# 1. tokenizer: three new tokens, embeddings initialised from an existing token
tok = AutoTokenizer.from_pretrained("openai-community/gpt2")
tok.add_tokens(["<|start-latent|>", "<|end-latent|>", "<|latent|>"])
BOT, EOT, LAT = tok.convert_tokens_to_ids(["<|start-latent|>", "<|end-latent|>", "<|latent|>"])
cfg = GPT2Config(n_layer=2, n_head=2, n_embd=64, n_positions=1024, vocab_size=50257)
cfg._attn_implementation = "eager"
model = GPT2LMHeadModel(cfg).eval()   # tiny random GPT-2 shape
model.resize_token_embeddings(len(tok))
E = model.get_input_embeddings().weight
with torch.no_grad():
    src = tok.convert_tokens_to_ids("<<")
    for t in (BOT, EOT, LAT): E[t] = E[src]

# 2. stage-k example: first k steps become k*c latent slots, labels -100 on Q, markers, latents
def build(sample, k, c=1, max_stage=6, pad_to_max=True):
    q = tok.encode(sample["question"] + "\n")
    steps = [tok.encode(s + "\n") for s in sample["steps"]]
    ans = tok.encode("### " + sample["answer"]) + [tok.eos_token_id]
    if k > max_stage:
        skip, n = 10000, (max_stage if pad_to_max else min(len(steps), max_stage))
    else:
        skip, n = k, k
    n *= c
    ids = q + [BOT] + [LAT] * n + [EOT] + sum(steps[skip:], []) + ans
    labels = [-100] * (len(q) + n + 2) + ids[len(q) + n + 2:]
    return torch.tensor([ids]), torch.tensor([labels]), n
```
*Setup and stage builder after run.py and dataset.py. A 2-layer, width-64 GPT-2 with random weights, so it runs on a laptop CPU (real runs use pretrained GPT-2: 12 layers, width 768). Past the last stage all steps drop and the thought count stays at max_stage.*

Run the builder on a real 3-step example, the first 3-step question in the released ProsQA test set: 'Is Sally a hilpus or sterpus?', answered by 'Sally is a scrompus.', 'Every scrompus is a rempus.', 'Every rempus is a sterpus.' With the GPT-2 tokenizer the question (54 facts) is 540 tokens, the three steps are 10, 12 and 11 tokens, and the answer with `### ` and the end token is 9. The figure shows what each stage produces with $c = 1$ and the ProsQA settings (6 stages, padding on).

**Animation: One 3-step ProsQA example across training stages (c = 1)**
1. Column = training stage. Stage 0 is ordinary CoT with the two markers: 540 + 2 + 33 + 9 = 584 tokens, and all 33 step tokens plus 9 answer tokens get a loss (42).
2. Stage 1: step 1 (10 tokens) is replaced by one thought. The sequence shrinks by 9, the loss now covers 23 step tokens plus the answer, and training needs 2 passes.
3. Stage 3: all three steps are latent. Only the 9 answer tokens carry a loss, and 4 sequential passes are needed.
4. Stages 4 to 6 keep inserting k thoughts although the example has only 3 steps, so length and passes still grow. From stage 7 on the count is held at the maximum, 6.

**Step 3, the forward.** `coconut.py` finds the latent slots, then runs the model in pieces. Pass 1 computes everything before the first slot (question and `<bot>`). Each later pass computes exactly one new position, reusing the KV cache for the prefix. Before each pass, the slot about to be computed receives the last hidden state of the position just before it, read after GPT-2's final layer norm. A final pass computes every position after the last slot, and the logits of all passes are joined to compute one loss. This lesson's version follows the same logic for a batch of one; it rebuilds the embedding tensor with `torch.cat` (the official code instead splits it into a list of rows and restacks them); both avoid writing in place, because an in-place write into a tensor autograd still needs would break the backward pass. Recent transformers releases print a deprecation warning about the `past_key_values` cache format; the code still runs.

**Animation: The multi-pass training forward on the stage 3 example**
1. Stage 3: <bot> sits at index 540 and the three latent slots at 541, 542 and 543. The sequence has 554 positions.
2. Pass 1 (p = 0) runs positions 0 to 540, the question and <bot>. The cache now holds keys and values for 541 positions.
3. The last hidden state, at <bot> (index 540), becomes the input of slot 541. Reading position pos instead of pos - 1 is the classic bug: that position has not been computed yet.
4. Pass 2 (p = 1) computes only position 541, thought 1 as input, with the 541 cached positions as context. Its output fills slot 542.
5. Pass 3 (p = 2) computes position 542 and fills slot 543. The loop is done after 3 passes.
6. The final pass computes positions 543 to 553: the last thought, <eot> and the 9 answer tokens. That is pass 4, matching n + 1 for n = 3.
7. Logits from all passes are joined (541 + 1 + 1 + 11 = 554 rows), shifted by one and scored. Only the 9 answer labels count; -100 hides the rest.

**Predict:** Test B below compares this cached forward with a reference that recomputes the whole prefix from scratch before every thought. Should the two losses match exactly, roughly, or not at all?

*Answer:* They should match to floating-point precision, because the cache only stores keys and values that would be recomputed identically. In this run both gave 10.934135. Any visible gap means a position or cache bug, which is why this test is worth writing before any training run.

```
def reference(model, ids, labels):        # no cache: recompute the prefix per thought
    emb = model.get_input_embeddings()(ids)
    for pos in (ids[0] == LAT).nonzero().flatten().tolist():
        h = model(inputs_embeds=emb[:, :pos],
                  output_hidden_states=True).hidden_states[-1][:, -1]
        emb = torch.cat([emb[:, :pos], h[:, None], emb[:, pos + 1:]], dim=1)
    return model(inputs_embeds=emb, labels=labels).loss

x = next(s for s in json.load(open("prosqa_test.json")) if len(s["steps"]) == 3)
ids, lab, _ = build(x, 0)                 # test A: stage 0 is plain CoT training
a, _ = coconut_forward(model, ids, lab)
print("stage0", a.item(), model(input_ids=ids, labels=lab).loss.item())
ids, lab, _ = build(x, 3)                 # test B: cache use is correct
a, _ = coconut_forward(model, ids, lab)
print("stage3", a.item(), reference(model, ids, lab).item())
```
*Two unit tests. Real output of this run, rounded to 6 decimals: stage0 10.879549 10.879549 (the stage 0 Coconut loss equals the ordinary teacher-forced loss, since a sequence with no slots takes one pass) and stage3 10.934135 10.934135 (cached and recomputed forwards agree).*

**Step 4, the backward.** Nothing in the code stops gradients at the fed-back vector, so the answer loss backpropagates through every pass into the thoughts that produced it: **backpropagation through the chain of thoughts**, the same idea as backpropagation through time in a recurrent network. In this run the latent slots carry no labels, yet each of the three thoughts received a gradient (norms 0.00014, 0.00009 and 0.00005 in the tiny random model). Wrapping `h` in `.detach()` would cut exactly those paths, and nothing would train the thoughts to be useful.

That gradient path has a memory cost. To run backward, autograd keeps the tensors each pass needs, and each pass's attention reads the whole cache, so in this Hugging Face implementation each pass stores its own copy of the cached keys and values (a cache written in place with a custom backward could avoid the copies). The bytes saved for backward were measured on a sequence with only $n$ changing (question, $n$ latent slots, answer), against one ordinary pass over the same tokens.

**Animation: Extra memory saved for backward vs. 0 thoughts (tiny model, MB)**
1. One ordinary pass over the same token ids: each extra position adds about 0.23 MB of saved activations.
2. Coconut's multi-pass forward: about 0.78 MB per thought, because every extra pass keeps its own copy of each layer's cached keys and values (about 555 positions here).

Scale that to GPT-2 small: one copy of a 557-token cache is 12 layers x 2 (keys and values) x 557 x 768 x 4 bytes, about 41 MB in fp32, and each thought's pass keeps at least one copy, so 6 thoughts add roughly 246 MB per example on top of the usual activations. Time grows too: the $n + 1$ passes run one after another. Both costs grow with $n$, which is why the authors list training efficiency as open work.

**Step 5, the stage loop.** In `run.py` the stage is `epoch // epochs_per_stage`, and with `reset_optimizer: True` AdamW is created afresh at the start of every epoch, which includes every stage switch. The released ProsQA config uses `c_thought: 1`, `epochs_per_stage: 5`, `max_latent_stage: 6`, `pad_latent_to_max: True`, 50 epochs, learning rate 1e-4 and batch size 32 per GPU. The GSM8k config uses `c_thought: 2`, 3 epochs per stage and 3 stages, and starts from a CoT-trained checkpoint.

**A run to try.** The README assumes 4 A100 80 GB GPUs: `torchrun --nnodes 1 --nproc_per_node 4 run.py args/prosqa_coconut.yaml`, after setting `save_path`. What to expect, from the paper: roughly CoT-level accuracy after stage 0 (the paper's CoT baseline scored 77.5%), abrupt changes in training loss at stage switches because the task changes (the paper saw sharp spikes on GSM8k when adding 3 thoughts at once), and accuracy near the paper's 97.0% once the model reasons with 6 thoughts. On a laptop, use this lesson's tests instead: they catch the bugs that waste GPU days.

> **warn:** Three silent bugs: feeding the hidden state of the slot's own position instead of the one before it, leaving real labels on latent slots (the model is then trained to predict the placeholder id), and detaching the fed-back vector. All three still train and produce a loss curve; only tests like the ones above catch them.

> **key:** A Coconut training step is n + 1 cached forward passes whose logits are joined into one loss. Gradients flow back through every pass, so time and stored activations both grow with the number of thoughts.

**Quiz:** A stage 2 example with c = 1 has a 540-token question. How many forward passes does training run, and how many positions does the second pass compute?
A. 3 passes; the second computes only 1 position, the first thought
B. 1 pass; teacher forcing computes all positions at once
C. 3 passes; the second recomputes all 542 positions
D. 2 passes; the second computes the rest of the sequence

*Answer:* A. 3 passes; the second computes only 1 position, the first thought. n thoughts need n + 1 passes, so 3. Pass 1 covers the question and <bot>; the second pass computes just the slot that now holds thought 1, reading earlier positions from the KV cache; the final pass computes the rest.

**Quiz:** To save memory, a teammate changes the forward to feed `h.detach()` into each slot. Training still runs and the loss falls. What did they lose?
A. Nothing; detach only affects logging
B. The KV cache, so every pass now recomputes the prefix
C. Labels on the answer tokens
D. The gradient path from the answer back through the thoughts, so nothing teaches earlier passes what to put in a thought

*Answer:* D. The gradient path from the answer back through the thoughts, so nothing teaches earlier passes what to put in a thought. Thought slots carry no labels; their only training signal is the gradient that flows back from later text through the fed-back vectors. Detaching removes that signal and does not even save the memory measured above: later positions still attend to earlier passes' cached keys and values, which keep their gradients. The answer loss can still fall by other routes, which is why the bug is silent.

## Lesson 5: Latent search: one thought, several frontier nodes

To study planning, the Coconut authors built **ProsQA** (Proof with Search Question-Answering). Each question lists 'Every X is a Y' facts that form a directed acyclic graph (DAG) of made-up concepts, then asks 'Is [entity] a [A] or [B]?'. The generator guarantees a path from the entity to A and none to B. On average a graph has 23 nodes and 36 edges, and the shortest solution path has 3.8 steps.

The hard part is the first step. Many edges leave the entity and most lead nowhere useful, so a model that must write its path one step at a time has to guess early, before it can see which branch reaches an answer. Here is a real example from the paper's appendix.

**Animation: A real ProsQA question as a graph**
1. The part of the ProsQA appendix example reachable from Tom (other entities like Alex and Davis omitted). Question: 'Is Tom a lempus or scrompus?' scrompus is reachable only from other entities.
2. Hypothetical greedy CoT: it must write one first step. If it writes 'Tom is a dumpus', it reaches a dead end. In the paper's case study, on a different graph, CoT hit a dead end and then invented an edge.
3. Latent view, thought 1: one vector can weight both children of Tom at once. Badges show the toy decoder below: 0.50 each. No commitment yet.
4. Thought 2: the frontier is every node two steps from Tom. dumpus has no children, so its branch simply drops out; nothing had to be undone.
5. Thought 3: the three-step frontier contains lempus, one of the two options. Now the answer is easy to read off: Tom is a lempus.

Why can a thought keep several branches alive? A vector can be a weighted mix of several concept directions, and decoding it with the LM head spreads probability over all of them. The toy below makes that literal. It is a deliberately simplified model, not Coconut's learned weights.

The toy's setup: 9 concepts, each with its own embedding, all of unit length and at right angles to each other (orthonormal). The thought $h$ is the sum of the frontier's embeddings scaled to unit length, so with 2 nodes each gets weight $1/\sqrt{2}$. A concept's logit is 10 times its dot product with $h$ (the 10 just sharpens the softmax): $10/\sqrt{2} \approx 7.07$ for terpus and dumpus, 0 for the other seven. Softmax gives $e^{7.07} \approx 1177$ to each against 1 for each of the seven, so $1177 / (2 \times 1177 + 7) \approx 0.499$. With 4 frontier nodes each logit is $10/2 = 5$, and $148.4 / (4 \times 148.4 + 5) \approx 0.248$.

**Animation: Toy: decoding a superposed thought with softmax(W h)**
1. Greedy CoT after step 1: all mass on the single token it wrote, here the unlucky dumpus.
2. Toy thought 1: h is the normalized sum of the embeddings of terpus and dumpus. With orthonormal embeddings and logits 10 W h, each gets 0.499.
3. Toy thought 2: four frontier nodes at 0.248 each, 0.002 elsewhere. One vector can hold a set of candidates; a token holds one.
4. Toy thought 3: the frontier includes lempus. Simplified: this toy keeps only the newest frontier; real thoughts are not exact sums, and the paper's probes show unequal weights that act like a value estimate.

The paper measured this on the trained model. They force the model out of latent mode after $k$ thoughts and read the probability of each concept it could write next. They treat that probability as an **implicit value function**: the model's estimate that a node leads to the answer.

How is a concept's probability read when its name spans several tokens? GPT-2 splits ' terpus', one of Tom's two children, into ' ter', 'p', 'us' and ' dumpus' into ' dump', 'us'. The authors place `<eot>` after $k$ thoughts, let the model write the next step in language, and score the first concept it writes by multiplying the probabilities of that concept's tokens, each conditioned on everything before it (the chain rule of probability). With illustrative numbers, ' ter' at 0.55, then 'p' at 0.90, then 'us' at 0.98 gives terpus $0.55 \times 0.90 \times 0.98 = 0.485$; ' dump' 0.35, then 'us' 0.97 gives dumpus 0.340. The first token carries almost all of the choice, since the rest of a made-up name is nearly forced.

In the paper's case study (a different graph from the Tom example above, about an entity named Alex), after thought 1 the highest-valued child of Alex was 'lempus' at 0.33. After thought 2 the model gave 0.87 to 'rorpus', a child of a different first-level node, 'grimpus', instead of extending 'lempus'. That is not greedy search. Across the test set, the summed values of the top 1, 2 and 3 candidates differ noticeably after thought 1, a sign of several live options; after thought 2 those gaps narrow.

Why delay the decision? The authors define a node's **height** as its shortest distance to any leaf. Nodes with low height, close to the end of the graph, get sharp and accurate values; high nodes near the start get ambiguous ones. Keeping options open until the frontier is close to the leaves lets the model judge branches where its judgments are reliable.

> **warn:** BFS-like (breadth-first-search-like) is an interpretation from probing, not a built-in algorithm. Coconut was never trained to search, keeps no explicit visited set, and the parallelism narrows after a couple of thoughts.

> **key:** A continuous thought can encode a weighted set of next steps. Coconut reached 97.0% on ProsQA where CoT reached 77.5%, generating 14.2 tokens instead of 49.4. The probes suggest deferring commitment is part of why, but staged training alone gets most of the gain: iCoT, with no thoughts at all, reached 98.2% and the no-thought control 95.5%.

**Quiz:** In the toy, what happens to the dumpus branch between thought 1 and thought 2?
A. The model must emit a backtracking token to undo it
B. It keeps its 0.50 weight because thoughts cannot forget
C. It contributes no children to the next frontier, so it fades out without any explicit backtracking
D. It is moved to the answer slot

*Answer:* C. It contributes no children to the next frontier, so it fades out without any explicit backtracking. The next frontier is built from the children of the current one. dumpus has none, so its weight goes nowhere. A written CoT that had already said 'Tom is a dumpus' would be stuck with that text in its context.

**Quiz:** According to the paper's height analysis, why does postponing the choice help on ProsQA?
A. Later thoughts have more parameters available
B. Values for nodes close to the leaves are estimated more accurately than for nodes near the start, so later decisions are better informed
C. The LM head is only accurate after <eot>
D. Postponing lets the model skip reading the question

*Answer:* B. Values for nodes close to the leaves are estimated more accurately than for nodes near the start, so later decisions are better informed. Figure 7 in the paper shows correct and incorrect nodes are well separated at low height but blurred at large height. Exploring forward before committing turns hard early choices into easier late ones.

## Lesson 6: Why superposition works: continuous thoughts and graph reachability

Lesson 5 built a superposed thought by hand and called it a simplified model; the BFS reading came from probing. Zhu, Hao, Hu, Jiao, Russell and Tian (2025, *Reasoning by Superposition*) turned that picture into a theorem. Their problem is **graph reachability**: given the edges of a directed graph, a root node and two candidate nodes, say which candidate can be reached from the root by following edges. ProsQA is this problem written in words.

Their result: a **two-layer** transformer with $D$ continuous thoughts solves reachability, where $D$ is the graph's **diameter**, so every node that can be reached at all is reached within $D$ steps. The key lemma says what each thought is. With orthonormal node embeddings $u_v$ (unit length, at right angles to each other) and $V_c$ the set of nodes reachable from the root within $c$ steps, thought $c$ is the normalized sum of the embeddings in $V_c$:

$$
t_c \;=\; \frac{1}{\sqrt{|V_c|}} \sum_{v \in V_c} u_v
$$
*Lemma 2 of Zhu et al.: the c-th continuous thought is a superposition of every node reachable within c steps. Dividing by the square root of the set size gives the vector length 1.*

A 7-node example makes it concrete. Edges: A to B, A to C, B to D, C to E, E to F and G to D. The root is A and the question is 'F or G?'. A is reachable in 0 steps; B and C in 1; D and E in 2; F in 3. G has no incoming edge, so it is never reachable.

**Animation: Reachable sets grow one step per thought**
1. Thought 0 is just the root: t0 = u_A, weight 1.
2. Thought 1 holds A, B and C at 1/sqrt(3) = 0.577 each. Both branches stay alive; nothing was chosen.
3. Thought 2 adds D and E: five nodes at 1/sqrt(5) = 0.447. D is a dead end, but it costs nothing to keep it.
4. Thought 3 adds F: six nodes at 1/sqrt(6) = 0.408. G never enters, because no edge from the reachable set leads to it.

**Predict:** Thought 1 gives each of its 3 nodes weight 0.577. As the reachable set grows to 5 and then 6 nodes, what happens to the weight of each node, and why could that matter?

*Answer:* It shrinks: 0.447, then 0.408, because the vector keeps length 1 while sharing it among more nodes. The answer depends on telling a weight of $1/\sqrt{|V_c|}$ apart from 0, so for big reachable sets the signal per node gets small. In the construction an MLP filter removes noise below a threshold and evens out the weights at every step, which keeps the signal clean.

**Animation: Each thought as weights on the node embeddings**
1. Row c is the coefficient of each node embedding in thought c, computed from the lemma. Rows fill left to right as the reachable set grows.
2. t1 and t2: weights spread evenly over the set, never concentrated on one guess.
3. The answer step 'measures' t3 by its inner product with each candidate: u_F gives 0.408 and u_G gives 0. The larger signal wins, so the answer is F.

How do two layers do this? The prompt lists each edge as source, target and an edge token `<e>`, then `<Q>`, the two candidates, `<R>` and the root. **Layer 1** uses attention heads that look a fixed number of positions back, so each `<e>` copies its source and target into spare dimensions of its own vector (the paper calls them buffers). **Layer 2** lets the current thought attend to every `<e>` whose source is in the current set: the query is the thought and the key is the source embedding, so their inner product is positive only when the source is in $V_c$. The attended edges add their targets to the thought. An MLP then drops tiny noise weights and equalizes the rest, and a layer norm rescales to length 1.

**Animation: The prompt and what layer 2 attends to (simplified)**
1. Six edges as (source, target, <e>), then <Q> F G and <R> A. Every node is its own token, as in the paper's experiments.
2. Layer 1: each <e> copies the two tokens before it into its buffers, so the edge token now knows both its source and its target.
3. Thought t0 = u_A. Layer 2 attends to the edges whose source is A (positions 2 and 5) and adds their targets B and C.
4. t1 holds A, B, C, so four edges match: it adds D and E. The edge G,D at position 17 never matches, because G is never in the set.
5. t2 matches five edges, including E,F, and adds F. One layer-2 pass expands the whole frontier in parallel, whatever its size.

Why can't discrete CoT do the same in $D$ steps? A token names one node, so a written chain must pick: guess greedily (and possibly hit a dead end like D) or search depth-first, listing nodes one at a time and backtracking. For constant-depth transformers with discrete CoT, the best known construction for reachability needs $O(n^2)$ steps on a graph with $n$ nodes, from Merrill and Sabharwal (lesson 7 returns to their results). That is the best known construction, not a proven lower bound, but the contrast with $D$ is the point: $D$ is less than $n$ and often far smaller.

Does training find this solution? Zhu et al. trained a 2-layer GPT-2-style model from scratch with Coconut's curriculum on a ProsQA subset (3 to 4 hops). Coconut reached near-perfect accuracy, while CoT and no-CoT solved about 75% (chance is 50%), and even a 12-layer CoT model reached only 83%. Layer 1 heads copied source and target onto `<e>` as predicted, and layer 2 attention concentrated on edges reachable from the current set.

The trained thoughts were not uniform, though. Inner products between thought $i$ and the node embeddings were highest for **optimal** nodes (on the solution path), next for **frontier** nodes (exactly $i$ hops away), and lower for older reachable nodes. That sits between this lesson's even weights and lesson 5's frontier-only toy. Training with a variant they call Coconut-BFS, which supervises a random frontier node at each stage instead of the solution step, also reached near-perfect accuracy with a similar pattern.

> **warn:** Read the theorem for what it is: a construction showing a 2-layer model with continuous thoughts *can* solve reachability in D steps, using embeddings as wide as the vocabulary. It does not show that a pretrained LLM learns this on GSM8k, and the matching experiments are small models trained from scratch on graph tasks.

This is also the link to **looped transformers**. Saunshi et al. (2025) show that a block of $k$ layers looped $L$ times nearly matches a $kL$-layer model on reasoning tasks, and prove a looped model can simulate $m$ steps of CoT with $m$ loops. Coconut buys serial depth by looping through the input slot, one thought per pass; recurrent-depth models loop a block inside the network. The optional looped and recurrent-depth transformers course (its lesson 'What a loop can compute') covers that side.

> **key:** A continuous thought can hold a whole reachable set at once, so one step expands every branch in parallel. D thoughts suffice for a graph of diameter D, while a discrete chain must name one node per step.

**Quiz:** A graph has 30 nodes and diameter 4. In Zhu et al.'s construction, how many continuous thoughts suffice to answer a reachability question about it?
A. 30, one per node
B. 900, one per pair of nodes
C. 5, because log2 of 30 is about 4.9
D. 4, one per step of the diameter

*Answer:* D. 4, one per step of the diameter. Each thought expands the reachable set by one step along every branch at once, so after D = 4 thoughts every reachable node is in the superposition. 900 echoes the O(n^2) best-known bound for discrete CoT, and 30 is what listing nodes one at a time could need.

**Quiz:** In the 7-node example, why does G never appear in any thought?
A. Its weight is filtered out by the MLP for being too small
B. No edge leads into G, so it is not reachable; the edge G to D is only attended when G is already in the set
C. G is a candidate, and candidates are excluded from thoughts
D. G appears in t3 but is cancelled by layer normalization

*Answer:* B. No edge leads into G, so it is not reachable; the edge G to D is only attended when G is already in the set. Layer 2 attends to edges by their source. G's only edge leaves G, and G is never reachable from A, so that edge never matches and nothing adds G. The final measurement then reads 0 for G and 0.408 for F.

## Lesson 7: Pause tokens, filler dots, recurrent depth and Coconut's costs

Coconut is one of several ways to give a model computation that does not appear as readable text. They differ in **what enters the extra input slots** and therefore in what the extra compute can do. Below, $L$ is the number of layers in one forward pass.

**Pause tokens** (Goyal et al., 2023) append copies of a learned `<pause>` token to the input and ignore the outputs until the last one. Gains appeared mainly when pauses were used in both pretraining and finetuning: for a 1B model, +18% exact match on SQuAD, +8% on CommonSenseQA and +1% on GSM8k over a 7.5% baseline. **SQuAD** (Stanford Question Answering Dataset) asks questions whose answers are spans of a Wikipedia paragraph, and **exact match** is the share of answers identical to the reference; **CommonSenseQA** is multiple-choice everyday-knowledge questions. In Coconut's GPT-2 comparison, the pause baseline matched no-CoT on GSM8k (16.4 vs 16.5).

**Filler tokens**: Pfau, Merrill and Bowman (2024) replaced CoT with meaningless dots ('......'). Small transformers with the architecture of **Llama** (Meta's open model family) then solved two synthetic tasks, 3SUM and 2SUM-Transform (100% and 94%), that they failed without filler. In **3SUM** the input is a list of short digit vectors and the model says whether any three of them sum to zero mod 10; **2SUM-Transform** counts pairs summing to zero mod 10 after the inputs are scrambled by a permutation revealed only at the end.

But learning to use filler required specific, dense supervision, and Pfau et al. argue that filler cannot lift a transformer out of the circuit class $\mathsf{TC}^0$, while CoT can. $\mathsf{TC}^0$ (threshold circuits of constant depth) is the class of problems solved by circuits of fixed depth and polynomial size built from AND, OR, NOT and majority gates. A transformer has a fixed number of layers however long the input, and with limited numeric precision it fits in that class; filler tokens add width, not depth, so it stays there. The next block uses four more classes: $\mathsf{NC}^1$ (circuits of logarithmic depth built from two-input gates), $\mathsf{L}$ and $\mathsf{NL}$ (problems solvable with logarithmic memory, deterministically or with guessing) and $\mathsf{P}$ (polynomial time). A **finite automaton** reads one symbol at a time while keeping one of a fixed set of states; the inputs it accepts form a **regular language**.

How far can CoT go? Merrill and Sabharwal (*The Expressive Power of Transformers with Chain of Thought*, 2023) answer by the number of decoding steps $t(n)$ allowed for an input of $n$ tokens. They assume log precision (numbers with about $\log n$ bits, enough to index positions), and their lower bounds also assume strict causal attention and a variant of layer norm they call projected pre-norm.

- **No steps**: inside $\mathsf{TC}^0$, so (unless complexity classes collapse) no simulating finite automata, no directed graph connectivity, no solving linear equalities.
- **$O(\log n)$ steps**: the upper bound rises only to $\mathsf{L}$ (logarithmic space), still short of graph connectivity unless $\mathsf{L} = \mathsf{NL}$.
- **$\Theta(n)$ steps**: every regular language, which means simulating any finite automaton, a task complete for the class $\mathsf{NC}^1$.
- **Polynomially many steps**: exactly the class $\mathsf{P}$; quadratically many already give the $O(n^2)$ reachability construction of lesson 6.

**Animation: What CoT length buys in theory (Merrill and Sabharwal)**
1. Fixed depth, any width: a transformer answering at once, or after pause or filler tokens whose inputs do not depend on earlier outputs, stays in TC0.
2. A logarithmic number of fed-back steps helps little: the upper bound only grows to L.
3. A linear number of steps lets the model carry an automaton's state forward one symbol per step, which no TC0 circuit can do unless TC0 = NC1.
4. Polynomially many steps recognize exactly P. Simplified: these are statements about what weights can exist, not about what training finds.

**Animation: Where the extra computation flows**
1. Two positions of one forward pass, simplified. Inside a pass, information moves up one layer at a time and sideways through attention to earlier positions at lower layers.
2. Pause or filler tokens: position t+1 holds a fixed <pause> or '.' embedding. It adds width (more vectors to attend to), but any path from input to output still climbs at most L layers.
3. Coconut: the top-layer state at t becomes the input at t+1, so the path runs through all L layers twice. With n thoughts, the serial path is about (n + 1) x L layers, like written CoT.

**Recurrent depth** (Geiping et al., 2025) puts the loop inside the network instead. A **prelude** of layers embeds the input, a **core block** is applied $r$ times starting from a random state with the input re-injected each time, and a **coda** decodes. Training samples $r$ per step from a heavy-tailed distribution (a log-normal Poisson with mean about 32: usually a bit below the mean, occasionally much larger) and backpropagates through only the last 8 iterations, which keeps training memory bounded however large $r$ is. Unlike Coconut it needs no CoT data. Their 3.5B-parameter model, trained on 800B tokens, kept improving on reasoning benchmarks as test-time recurrences grew. The looped and recurrent-depth transformers course covers this design, the sampled iteration counts and the memory arithmetic of truncated backpropagation in depth.

**Animation: Serial depth from latent iterations**
1. With GPT-2's 12 layers, Coconut's 6 ProsQA thoughts put 7 x 12 = 84 layers on the serial path. Pause tokens stay at 12 however many you add.
2. Geiping et al.'s recurrent model has 2 prelude, 4 recurrent and 2 coda layers. At its training mean of 32 recurrences that is 2 + 32 x 4 + 2 = 132 effective layers, the figure the paper reports.
3. Simplified: serial depth is an upper bound on sequential computation, not a quality score. Slide L to see a deeper base model; at 24 layers Coconut passes 400 layers after about 16 thoughts.

The last comparison adds **ProntoQA** (Saparov and He, 2022), an older logic dataset used here in 5-hop form with made-up concept names: the facts form a tree and the model judges whether a statement follows. Its trees have only small distracting branches, which is why the authors built ProsQA. Timings are on one NVIDIA A100 data-center GPU.

**Animation: Coconut vs. baselines, GPT-2 (Table 1, accuracy %)**
1. GSM8k: written CoT still wins (42.9) over Coconut (34.1), but CoT generates 25.0 tokens vs Coconut's 8.2, about 3.05 times more. iCoT's 30.0 is from the iCoT paper.
2. ProntoQA: Coconut 99.8 vs CoT 98.8 with 9.0 tokens instead of 92.5. Measured on an A100 at batch size 1: 0.11 s vs 0.85 s per case, about 7.7 times faster.
3. ProsQA, the search-heavy task: Coconut 97.0 vs CoT 77.5. Plain CoT barely beats no-CoT (76.7) here, while staged latent methods all exceed 95.

The costs are real. Training needs $n + 1$ sequential passes per example, which the authors flag as a parallelism problem. The curriculum depends on written CoT data to start from. On GSM8k, CoT still beats Coconut on accuracy. On larger models the gain over no-CoT shrank: Llama 3.2-3B went from 26.0 to 31.7 and Llama 3-8B from 42.2 to 43.6, possibly because heavy language pretraining makes the switch to latent inputs harder. Lesson 8 follows the methods built to address these limits.

> **warn:** Loss of auditability is a design cost, not a detail. Latent thoughts can be probed with the LM head, but there is no readable trace to check. Pfau et al. raise the same concern: hidden computation can drift away from anything a human, or a behavior-based safety check, can read.

> **key:** Choose by what the extra slots carry. Fixed pause or filler embeddings add width within one pass. Coconut's fed-back hidden states and written CoT add serial depth across passes. Recurrent depth adds serial depth inside the network without any extra tokens.

**Quiz:** Your team must ship a math tutor whose reasoning is reviewed by teachers for errors. Which approach fits best?
A. Coconut with 6 continuous thoughts, since it is faster
B. Pause tokens, since they need no CoT data
C. Written chain-of-thought, accepting the extra tokens, because reviewers need a readable trace
D. Recurrent depth with r = 64, since it has more effective layers

*Answer:* C. Written chain-of-thought, accepting the extra tokens, because reviewers need a readable trace. Every latent method trades away a readable trace. When humans must audit the reasoning, written CoT is the only option here that provides one. It also had the highest GSM8k accuracy in Coconut's own table (42.9 vs 34.1).

**Quiz:** Adding 6 pause tokens vs. adding 6 Coconut thoughts to a 12-layer model: what happens to the longest serial chain of layer computations before the answer?
A. Both grow to 84 layers
B. Pause: stays 12. Coconut: grows to about 84
C. Pause: grows to 84. Coconut: stays 12
D. Both stay at 12 because attention is parallel

*Answer:* B. Pause: stays 12. Coconut: grows to about 84. A pause slot's input is a fixed embedding, so its computation happens in the same pass and every path climbs at most 12 layers. Each Coconut thought is the top-layer output of the previous pass fed in at the bottom, so 6 thoughts plus the final pass give 7 x 12 = 84.

**Quiz:** In theory, which of these can track the state of an arbitrary finite automaton over an n-symbol input (assuming TC0 differs from NC1)?
A. A transformer allowed n chain-of-thought steps whose outputs are fed back
B. A transformer given n filler tokens before answering
C. A transformer given n learned pause tokens
D. None: no transformer can, at any length

*Answer:* A. A transformer allowed n chain-of-thought steps whose outputs are fed back. Filler and pause inputs are fixed, so the computation stays one fixed-depth pass in TC0. Merrill and Sabharwal show a linear number of fed-back CoT steps recognizes every regular language, which includes NC1-complete automaton simulation.

## Lesson 8: After Coconut: self-distillation, soft thinking, compressed latents

Lesson 7 ended with Coconut's limits: on GSM8k it trails written CoT (34.1% vs 42.9% with GPT-2), its curriculum needs CoT data and many sequential training stages, its gains shrank on Llama models, and its thoughts cannot be read. Work in 2025 attacked each limit. One question organizes it: **what goes into the next input slot?** Coconut puts the last hidden state there. The methods below put in a distilled hidden state, a mixture of token embeddings, a sampled compressed embedding, or a learned discrete code.

**Animation: What each method feeds into the next input slot**
1. Written CoT, for reference: one sampled token's embedding enters the slot.
2. Coconut and CODI feed the hidden state itself (CODI adds a small projection layer). The vector never visits the vocabulary.
3. Soft Thinking feeds a probability-weighted mixture of token embeddings, so the input stays inside the space the model was trained on.
4. CoLaR samples the next compressed embedding from a learned latent head; Token Assorted writes discrete latent codes learned by a VQ-VAE.
5. All side by side. Roughly from top to bottom, the slot content moves closer to ordinary tokens: a free hidden state, a predicted compressed embedding, a mixture of real embeddings, a discrete code.

**CODI** (Shen et al., 2025) replaces the curriculum with **self-distillation**: one model plays two roles in the same training step. As **teacher** it reads the question and the written CoT (teacher-forced) and learns them with cross-entropy. As **student** it reads the question, then `<bot>`, a fixed number of continuous thoughts made as in Coconut, and `<eot>`, and learns only the answer. The link between the two is one token: the colon in the answer prompt 'The answer is:'. CODI pulls the student's hidden states at that colon, in every layer, toward the teacher's.

$$
\mathcal{L} = \alpha\,\mathcal{L}_{\text{student}} + \beta\,\mathcal{L}_{\text{KD}} + \gamma\,\mathcal{L}_{\text{teacher}}, \qquad \mathcal{L}_{\text{KD}} = \frac{1}{M}\sum_{l=1}^{M} \big|\,\text{sg}[h^{l}_{\text{teacher}}] - h^{l}_{\text{student}}\big|
$$
*CODI's objective. KD is knowledge distillation, an L1 distance over the M layers at the colon token; sg is stop-gradient, so knowledge flows only from teacher to student. Each layer's activations are divided by the teacher's standard deviation in the batch.*

Two details matter. The teacher's data drops the last CoT step, the one that states the result, because otherwise the colon's hidden state could simply copy the answer from it, a shortcut that carries no reasoning. And there is no staged schedule: student and teacher train together from the start. With GPT-2, six thoughts and LoRA fine-tuning (low-rank adaptation: the pretrained weights stay frozen and small low-rank update matrices are trained), CODI reached 43.7% on GSM8k, which the authors call the first implicit CoT method to match explicit CoT at that scale (99% of their CoT fine-tuning baseline). That is 9.6 points, or 28% relative, above Coconut's 34.1%, with a 3.1x shorter chain than the written CoT.

**Animation: CODI ablations on GSM8k, GPT-2 (Table 2, accuracy %)**
1. Full CODI reaches 43.7%. Answering directly with no reasoning reaches 19.1%.
2. Remove the distillation loss and accuracy falls to 24.5%; use a separately trained, frozen teacher and it is 27.1%. Sharing one model and the L1 link both matter.
3. Keep the last CoT step (the shortcut) and it drops to 31.7%. The projection layer on thoughts adds little (42.5% without it).

**Soft Thinking** (Zhang et al., 2025) needs no training at all. At each reasoning step it takes the next-token distribution, keeps the top $n$ tokens, renormalizes, and feeds the probability-weighted average of their embeddings, which the paper calls a **concept token**. Recall lesson 1's predict block: feeding raw hidden states into an untrained model should fail. A concept token avoids that, because it is a convex combination of real token embeddings rather than a vector from a different space; the authors also note that in larger models the input embeddings and LM head are usually separate matrices, so hidden states and input embeddings do not share a space.

$$
\tilde e \;=\; \sum_{k \in \text{top-}n} \frac{p_k}{\sum_{j \in \text{top-}n} p_j}\; e(k)
$$
*The concept token's input embedding. With n = 1 this is greedy CoT; with all tokens kept it is the full expected embedding.*

```
import torch
E = torch.tensor([[1., 0.], [0., 1.], [-1., 0.], [0., -1.]])  # 4 tokens, 2-d embeddings
p = torch.tensor([0.60, 0.30, 0.08, 0.02])                    # next-token probabilities

def concept_embedding(p, E, top_n):
    q = torch.zeros_like(p)
    idx = p.topk(top_n).indices
    q[idx] = p[idx] / p[idx].sum()           # keep top-n, renormalize
    return q @ E, q                           # probability-weighted mix of embeddings

def entropy(q):
    q = q[q > 0]
    return -(q * q.log()).sum()

for n in (4, 2):
    e, q = concept_embedding(p, E, n)
    r = lambda v: [round(x, 3) for x in v.tolist()]
    print(f"top_n={n} weights={r(q)} input={r(e)} H={entropy(q):.3f}")
print("sampled CoT input (token 0):", E[0].tolist())
```
*Toy run with four 2-d token embeddings. Output: top_n=4 weights=[0.6, 0.3, 0.08, 0.02] input=[0.52, 0.28] H=0.948; top_n=2 weights=[0.667, 0.333, 0.0, 0.0] input=[0.667, 0.333] H=0.637; sampled CoT input (token 0): [1.0, 0.0]. H is the entropy in nats of this truncated mix; Cold Stop computes it on the full next-token distribution.*

Because concept tokens are still unusual inputs, long runs of them can make the model collapse into repetition. Soft Thinking's **Cold Stop** watches the entropy $H(p) = -\sum_k p_k \log p_k$: after $k$ consecutive steps with $H$ below a threshold $\tau$, it ends the thinking phase. On QwQ-32B (an open 32B reasoning model from Alibaba's Qwen team) the average pass@1 (accuracy of a single answer per problem) on the math and science set rose from 83.84% to 86.32% (2.48 points), and token use fell by up to 22.4% across the tested 32B and 70B models.

> **warn:** An independent probe of Soft Thinking (Wu et al., 2025, *LLMs are Single-threaded Reasoners*) found the models mostly follow the single most probable token inside the soft input, a 'greedy pitfall' rather than parallel exploration. Adding randomness helped, especially Gumbel-softmax: adding random Gumbel noise to the log-probabilities before the softmax, so the mixture's dominant token varies from run to run. A superposed input does not guarantee superposed reasoning.

**CoLaR** (Tan et al., 2025, *Think Silently, Think Fast*) compresses instead of replacing. During fine-tuning it samples a compression factor $c$ between 1 and $c_{\max}$, sums the embeddings of each run of $c$ consecutive reasoning tokens and scales by $1/\sqrt{c}$, and trains a **latent head** to predict the next compressed embedding as a mean and a standard deviation. The scale keeps lengths steady: for roughly independent, zero-centered embeddings the sum of $c$ grows like $\sqrt{c}$ (in a quick check with random 768-d vectors, lengths 1.41 and 2.00 for $c$ = 2 and 4, back to 1.00 after scaling). At inference the head samples latents, so the chain can vary, and RL with GRPO then rewards correct answers reached through shorter latent chains.

CoLaR's reported results: 14.1% higher accuracy than latent baselines at comparable compression, a 53.3% shorter reasoning chain for 4.8% lower accuracy than explicit CoT, and on MATH (Hendrycks et al.'s competition mathematics problems) with RL up to 5.36% higher accuracy with an 82.8% shorter chain.

**Token Assorted** (Su et al., 2025) keeps everything discrete. A **VQ-VAE** (an autoencoder whose code vectors are snapped to the nearest entry of a learned codebook) maps each chunk of 16 CoT tokens to one code. The first $m$ CoT tokens are replaced by their codes between `<boLatent>` and `<eoLatent>`, and the rest stay text. Training varies $m$ at random instead of using stages. Gains include +4.2% on MATH with Llama-3.2-1B, with traces 17% shorter on average.

**How strong is the evidence that these models reason in latent space?** For Coconut on small graph tasks it is good: the probes of lesson 6 found superposed reachable sets. At scale it is thinner. Lu et al. (2025) probed Huginn-3.5B, Geiping et al.'s recurrent-depth model from lesson 7, on simple arithmetic with written reasoning suppressed. They decoded each block's hidden state with the LM head (logit lens) or the model's own coda (coda lens). The two readings disagreed sharply between recurrent blocks, the ranks of intermediate and final results showed no step-by-step order across iterations, and GSM8K accuracy without CoT rose only from 3.11% to 4.93% as iterations went from 4 to 32, against 24.87% (strict match, 64 recurrences) for Huginn with written CoT. The authors note their tools may simply miss subtler latent reasoning.

Putting the methods side by side:

- **Coconut**: needs CoT data and a multi-stage curriculum; n + 1 sequential passes in training; behind CoT on GSM8k, ahead of CoT on ProsQA, as are the other staged methods; thoughts readable only by probing.
- **CODI**: needs CoT data, one training stage; matched CoT on GSM8k with GPT-2; some thoughts decode to intermediate results.
- **Soft Thinking**: no training; same passes as CoT but fewer tokens; small gains on 32B to 70B models; the top tokens of each concept token can be read.
- **CoLaR**: fine-tuning plus optional RL; speed adjustable by $c$ at inference; a little below CoT at half the length.
- **Token Assorted**: needs a trained VQ-VAE; the text part stays readable, and the codes can be turned back into approximate text by the VQ-VAE decoder.

> **key:** Later latent methods differ in what fills the next input slot: a distilled hidden state (CODI), a mixture of token embeddings (Soft Thinking), a sampled compressed embedding (CoLaR) or a discrete code (Token Assorted). Each fixes one of Coconut's limits, and none restores a fully readable trace.

**Quiz:** You serve a 32B reasoning model and have no budget to fine-tune it, but want shorter thinking. Which method from this lesson can you try?
A. CODI, since it trains in a single stage
B. Coconut, using pad-to-max at inference
C. Token Assorted, since its codes are discrete
D. Soft Thinking, since it changes only what is fed back at inference

*Answer:* D. Soft Thinking, since it changes only what is fed back at inference. Soft Thinking is training-free: it replaces the sampled token's embedding with a probability-weighted mix and stops by entropy. CODI, Coconut and Token Assorted all require training the model on new inputs or objectives.

**Quiz:** Why does CODI remove the last CoT step from the teacher's training sequence?
A. To make the teacher's sequence the same length as the student's
B. Because the last step is usually wrong in GSM8k-Aug
C. Otherwise the teacher's colon could copy the result from that step, so the hidden state the student imitates would carry no reasoning
D. To save memory during distillation

*Answer:* C. Otherwise the teacher's colon could copy the result from that step, so the hidden state the student imitates would carry no reasoning. The student imitates the teacher's hidden states at the colon. If the final step stating the result sits just before it, that state can be a copy of the answer. Table 2 shows keeping the step drops accuracy from 43.7% to 31.7%.

**Quiz:** Probing Huginn-3.5B on arithmetic found no clear stepwise order of intermediate and final results across iterations. What is the most careful conclusion?
A. Recurrent-depth models cannot reason
B. Huginn secretly writes a full chain of thought in its hidden states
C. The tested probes found little evidence of latent CoT, which does not rule out reasoning the tools cannot detect
D. Logit lens is always the correct probe for recurrent models

*Answer:* C. The tested probes found little evidence of latent CoT, which does not rule out reasoning the tools cannot detect. The paper reports little evidence of structured latent CoT and inconsistent lenses across blocks, and states that subtler reasoning could escape its tools. Absence of evidence from two lenses is not proof of absence.

## Sources

- [Hao et al., Training Large Language Models to Reason in a Continuous Latent Space (Coconut)](https://arxiv.org/abs/2412.06769)
- [facebookresearch/coconut (official code and configs)](https://github.com/facebookresearch/coconut)
- [Deng, Choi, Shieber, From Explicit CoT to Implicit CoT: Learning to Internalize CoT Step by Step (iCoT)](https://arxiv.org/abs/2405.14838)
- [Deng et al., Implicit Chain of Thought Reasoning via Knowledge Distillation](https://arxiv.org/abs/2311.01460)
- [Goyal et al., Think before you speak: Training Language Models With Pause Tokens](https://arxiv.org/abs/2310.02226)
- [Pfau, Merrill, Bowman, Let's Think Dot by Dot: Hidden Computation in Transformer Language Models](https://arxiv.org/abs/2404.15758)
- [Geiping et al., Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach](https://arxiv.org/abs/2502.05171)
- [Wei et al., Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903)
- [GPT-2 model card and config (Hugging Face)](https://huggingface.co/openai-community/gpt2)
- [Zhu, Hao, Hu, Jiao, Russell, Tian, Reasoning by Superposition: A Theoretical Perspective on Chain of Continuous Thought](https://arxiv.org/abs/2505.12514)
- [Merrill, Sabharwal, The Expressive Power of Transformers with Chain of Thought](https://arxiv.org/abs/2310.07923)
- [Saunshi et al., Reasoning with Latent Thoughts: On the Power of Looped Transformers](https://arxiv.org/abs/2502.17416)
- [Shen et al., CODI: Compressing Chain-of-Thought into Continuous Space via Self-Distillation](https://arxiv.org/abs/2502.21074)
- [Zhang et al., Soft Thinking: Unlocking the Reasoning Potential of LLMs in Continuous Concept Space](https://arxiv.org/abs/2505.15778)
- [Wu et al., LLMs are Single-threaded Reasoners: Demystifying the Working Mechanism of Soft Thinking](https://arxiv.org/abs/2508.03440)
- [Tan et al., Think Silently, Think Fast: Dynamic Latent Compression of LLM Reasoning Chains (CoLaR)](https://arxiv.org/abs/2505.16552)
- [Su et al., Token Assorted: Mixing Latent and Text Tokens for Improved Language Model Reasoning](https://arxiv.org/abs/2502.03275)
- [Lu et al., Latent Chain-of-Thought? Decoding the Depth-Recurrent Transformer](https://arxiv.org/abs/2507.02199)
- [Zhu et al., A Survey on Latent Reasoning](https://arxiv.org/abs/2507.06203)
- [ProsQA test split in the Coconut repository (example used in lesson 4)](https://raw.githubusercontent.com/facebookresearch/coconut/main/data/prosqa_test.json)
