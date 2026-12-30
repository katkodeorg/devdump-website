# LoRA, QLoRA and parameter-efficient fine-tuning

Fine-tune big models by training a small low-rank update: LoRA's math, a LoRA built and trained in code, QLoRA's 4-bit base, the PEFT family, a training recipe, and merging adapters.

LLMs and training · Core · 8 lessons · about 115 minutes · https://devdump.katkode.com/courses/lora-peft

Why it matters: Fine-tunes a large model by training a small low-rank update instead of every weight.

Prerequisites: [How LLMs are trained: pretraining, SFT, RLHF](https://devdump.katkode.com/courses/study-how-llms-are-trained-pretraining-sft-rlhf.md), [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md)

## What you will learn

- Explain why full fine-tuning with Adam needs about 16 bytes per parameter and what intrinsic dimension suggests
- Compute LoRA's trainable parameter count for any rank and set of target matrices
- Explain why B starts at zero, what alpha/r does, and why a merged LoRA adds no inference latency
- Describe how QLoRA's NF4, double quantization and paged optimizers fit a 65B fine-tune on one GPU
- Choose between LoRA, other PEFT methods and full fine-tuning given the task and forgetting risk
- Implement a LoRA layer from scratch and train, save, reload and merge the same adapter with PEFT
- Set learning rate, alpha, rank and dropout from evidence, and budget activation memory for a LoRA run
- Combine adapters by switching, concatenating, or merging with task arithmetic, TIES and DARE

## Lesson 1: Why full fine-tuning is expensive, and why it may not need to be

Recall from the training course that **supervised fine-tuning** keeps training a pretrained model on task data, and in its plain form every weight receives a gradient and an update. This is **full fine-tuning**. It works, but for large models it has two costs that grow with parameter count: the GPU memory needed to train, and the storage and serving cost of one full model copy per task.

Start with training memory. Large models usually train with **mixed precision** (Micikevicius et al. 2018): the forward and backward passes run on 16-bit numbers, which halves their memory and runs faster on GPUs. The optimizer still keeps a 32-bit float (fp32) **master copy** of every weight, because one update, the learning rate times the gradient, can be so small next to the weight that adding it in 16 bits rounds back to the same number; in 32 bits those small updates add up. The optimizer is usually **Adam**, which, as in the Transformer course, keeps two running averages per weight: the **momentum**, an average of recent gradients that sets the step's direction, and the **variance**, an average of recent squared gradients whose square root sets each weight's own step size.

With mixed-precision training and the Adam optimizer, each parameter needs a 16-bit weight (2 bytes) and a 16-bit gradient (2 bytes), plus optimizer state kept in 32-bit: a master copy of the weight, Adam's momentum and Adam's variance (4 bytes each). The ZeRO paper (Zero Redundancy Optimizer, Rajbhandari et al.) sums this to 2 + 2 + 4 + 4 + 4 = **16 bytes per parameter**, before counting activations, the layer outputs saved during the forward pass so the backward pass can compute gradients.

**Animation: Training memory for a 7B model with mixed-precision Adam**
1. Inference only: a Llama-2-7B-shaped model has 6.74B parameters, so 2 bytes each is 13.5 GB.
2. Backpropagation adds a gradient for every weight: another 13.5 GB.
3. Adam keeps three fp32 tensors per parameter (12 bytes): 80.9 GB. Total 107.8 GB, more than one 80 GB GPU holds, and activations are still extra.

Three quarters of that memory is optimizer state, and it exists only because every parameter is trainable. The second cost is storage: each fine-tune is a full copy. The LoRA paper's example is GPT-3 175B: at 2 bytes for each of its 175 billion parameters, every task-specific copy is about 350 GB, so 100 tasks would need about 35 TB.

Is all that freedom needed? Aghajanyan, Zettlemoyer and Gupta (2020) measured the **intrinsic dimension** of fine-tuning, an idea from Li et al. (2018): the smallest number of free parameters that still solves the task well. They freeze the pretrained weights $\theta_0$ and train only a small vector of d numbers, written $\theta^d$ (the superscript d labels its length; it is not a power), which a fixed random projection $P$ maps into the full parameter space:

$$
\theta^{D} = \theta^{D}_{0} + P(\theta^{d}), \qquad d \ll D
$$
*Only the d entries of the small vector are trained. D is the full parameter count. Starting from a zero vector recovers the pretrained model exactly.*

They call the smallest $d$ that reaches 90% of the full fine-tuning score $d_{90}$. They measured it on BERT and RoBERTa, Transformer encoders pretrained on plain text, the standard starting point for fine-tuning on sentence tasks at the time; RoBERTa (a robustly optimized BERT) is BERT pretrained longer on more data, and each comes in a Base and a larger Large size. On MRPC (the Microsoft Research Paraphrase Corpus: decide whether two sentences mean the same thing, with about 3,700 training examples), RoBERTa-Large reaches that bar with only about 200 trained numbers, even though the model has 355M parameters. The bars below use the paper's structure-aware variant, which spends a few of the d trained numbers on one learned scale per layer, so the update can be stronger in the layers that matter most for the task.

**Animation: Measured d90 on MRPC (structure-aware method, Table 1)**
1. Every model needs only hundreds to low thousands of free parameters to get 90% of the way to full fine-tuning on MRPC.
2. The larger model of each family has the lower intrinsic dimension (BERT-Large below BERT-Base, RoBERTa-Large lowest at 207). The paper reports this trend across more than a dozen models.

> **key:** Fine-tuning a pretrained model seems to move it along very few useful directions. LoRA turns that observation into an engineering bet: the *change* to each weight matrix during adaptation has low rank (the rank of a matrix is how many independent directions its outputs can point in), so it can be trained and stored as a small factorized update.

> **warn:** A d90 of 200 does not mean that 200 hand-picked weights would do. The 200 numbers are projected through a dense random map, so every original weight still moves a little. And 90% of full performance is the bar, not 100%.

**Quiz:** You fine-tune a 7B model with Adam but freeze all but 1% of its weights. Which part of the 107.8 GB shrinks the most?
A. The 16-bit copy of the frozen weights, because frozen weights are not loaded
B. Nothing changes, because Adam allocates state for every weight in the model
C. Gradients and Adam states, because they are only needed for trainable weights
D. Activations, because a frozen layer does not store activations

*Answer:* C. Gradients and Adam states, because they are only needed for trainable weights. Frozen weights still have to sit in memory for the forward pass, and activations are still needed to backpropagate into trainable parts. But gradients and the three fp32 optimizer tensors exist only for trainable parameters, so 14 of the 16 bytes per parameter disappear for the frozen 99%.

**Quiz:** Aghajanyan et al. report d90 of about 200 for RoBERTa-Large on MRPC. What does this measure?
A. The number of training examples needed to reach 90% accuracy
B. The size of a random subspace in which training reaches 90% of full fine-tuning's score
C. The rank of RoBERTa-Large's weight matrices
D. The number of layers that must be fine-tuned

*Answer:* B. The size of a random subspace in which training reaches 90% of full fine-tuning's score. d90 is the smallest dimension d of the trainable vector, projected randomly into the full parameter space, whose training reaches 90% of the full fine-tuning metric. It says nothing directly about data size or the rank of the pretrained weights.

## Lesson 2: LoRA: a frozen weight plus a trainable low-rank update

Take one dense layer with pretrained weight $W_0 \in \mathbb{R}^{d \times k}$, computing the output $h$ as $W_0$ times an input vector $x$. Full fine-tuning learns a new matrix $W_0 + \Delta W$ with all $dk$ entries free, where $\Delta W$ is the change that training adds. **LoRA** (Low-Rank Adaptation, Hu et al. 2021) freezes $W_0$ and forces the update to be a product of two thin matrices: $\Delta W = BA$ with $B \in \mathbb{R}^{d \times r}$ and $A \in \mathbb{R}^{r \times k}$.

$$
h = W_0 x + \frac{\alpha}{r} B A x
$$
*The LoRA forward pass (Hu et al. Eq. 3 with the alpha over r scaling). W0 is frozen; only A and B are trained. Alpha is a fixed number you choose, and alpha over r scales the update; the reason for dividing by r comes later in this lesson.*

Recall from lesson 1 that the rank of a matrix is the number of independent directions its outputs can point in: a $d \times k$ matrix sends every input to a mix of its $k$ columns, and its rank is the largest number of those columns you can pick with none of them a mix of the others. The **rank** $r$ is tiny compared with $d$ and $k$, often 1 to 64 against a few thousand. A product of a $d \times r$ and an $r \times k$ matrix has rank at most $r$, so the update can only push the layer's outputs along $r$ directions. B holds $d \times r$ numbers and A holds $r \times k$, so together they cost $dr + rk$ trainable numbers, r times the sum of d and k, instead of the $dk$ of a full update. Note what is *not* low rank: $W_0$ itself stays full rank and untouched.

Here is a 4 by 4 example with $r = 1$ and $\alpha = 2$, so the scale $\alpha / r$ is 2. A is a 1 by 4 row, B is a 4 by 1 column, and their product is a full 4 by 4 matrix with only 8 free numbers behind it.

**Animation: A rank-1 update on a 4 by 4 weight**
1. The pretrained weight W0. It is frozen: no gradient, no optimizer state.
2. The update (alpha/r)BA at initialization. B starts at zero, so the whole update is zero and the model behaves exactly like the pretrained one.
3. After training, A = [0.4, -0.1, 0.2, 0.3] and B = [0.5, 0, -0.25, 0.25]. Every row of 2BA is a multiple of A: 16 entries, 8 free numbers, rank 1.
4. Merged weight W0 + 2BA. Row 2 is unchanged because B's second entry is 0. This single matrix gives exactly the same outputs as computing the two paths separately.

**Animation: The LoRA forward pass on x = [1, 2, 0, -1]**
1. The frozen path is an ordinary matrix-vector product with W0.
2. A squeezes the 4-dim input into r = 1 number: 0.4(1) - 0.1(2) + 0.2(0) + 0.3(-1) = -0.1.
3. B spreads that one number back out to 4 outputs.
4. Scale by alpha/r = 2 and add. The result equals the merged weight times x from the matrix figure.

**Predict:** At the very first training step, B is zero and A is random. Which of the two matrices receives a nonzero gradient?

*Answer:* Only **B**. With upstream gradient $g = \partial L / \partial h$, the gradients are $\partial L/\partial B = s\, g (Ax)^\top$ and $\partial L/\partial A = s\, B^\top g\, x^\top$, where $s = \alpha/r$. Since $B = 0$, A's gradient is zero, while B's is not because $Ax$ is nonzero for a random A. After one step B is nonzero and both matrices learn. If both started at zero, both gradients would stay zero forever.

**Where those gradients come from.** Write the forward pass in two steps: $z = Ax$, which is r numbers, then $h = W_0x + s\,Bz$ with $s = \alpha/r$. For any linear map $y = Mu$, the gradient of the loss with respect to $M$ is the gradient arriving at the output times the input transposed, $(\partial L/\partial y)\,u^\top$: the standard rule for a dense layer. Apply it twice. B's input is $z$, so B's gradient is $s\,g\,z^\top$. The gradient that reaches $z$ is $s\,B^\top g$, and A's input is $x$, so A's gradient is that times $x^\top$.

$$
\frac{\partial L}{\partial B} = s\, g\, (Ax)^\top, \qquad \frac{\partial L}{\partial A} = s\, (B^\top g)\, x^\top, \qquad s = \frac{\alpha}{r}
$$
*g is the gradient of the loss with respect to the layer output h. Each factor's gradient contains the other factor: B's contains Ax, A's contains B.*

Put numbers in, using the example above and an upstream gradient $g = [1, 0, -1, 0.5]$. Here $Ax = -0.1$, so B's gradient is $2 \times (-0.1) \times g = [-0.2, 0, 0.2, -0.1]$. With the trained B, $B^\top g = 0.5 + 0.25 + 0.125 = 0.875$, so A's gradient is $1.75\,x^\top = [1.75, 3.5, 0, -1.75]$. At initialization B is zero, so $B^\top g = 0$ and A's gradient is exactly zero while B's is the same as before: B moves on the first step and A starts moving on the second. Lesson 4 checks these numbers against PyTorch's automatic differentiation.

**Initialization.** Hu et al. use a random Gaussian for A and zeros for B, so training starts exactly at the pretrained model. Hugging Face's PEFT library (lesson 6 covers the PEFT family) keeps B at zero by default and initializes A with a Kaiming-uniform draw, named after Kaiming He: uniform random values between minus and plus 1 over the square root of k, the number of inputs, which is also PyTorch's default for linear layers and keeps the size of $Ax$ from growing with the layer's width. It also offers other schemes. PiSSA (principal singular values and singular vectors adaptation) starts A and B from the strongest directions of W0 and freezes only the rest of W0. LoftQ (LoRA fine-tuning aware quantization) picks starting A and B that cancel part of the rounding error when the base is stored in low precision (lesson 5 shows such a base; lesson 7 returns to LoftQ).

**The alpha scaling.** The update is multiplied by $\alpha / r$, where $\alpha$ is a constant. Hu et al. explain that with Adam, tuning $\alpha$ is roughly like tuning the learning rate, so they set $\alpha$ to the first $r$ they try and leave it; the scaling reduces how much other hyperparameters need retuning when $r$ changes. In PEFT, `lora_alpha` and `r` both default to 8, and `use_rslora=True` switches the scale to $\alpha / \sqrt{r}$ (rank-stabilized LoRA). Kalajdzievski (2023) proved that dividing by r over-corrects and slows learning at high rank. The intuition: $BAx$ is a sum of r rank-1 pieces, and when those pieces point in unrelated directions their sum grows like $\sqrt{r}$, not like r, just as r random steps of length 1 end up about $\sqrt{r}$ from the start. Dividing by r then shrinks the update as the rank grows, while dividing by $\sqrt{r}$ keeps its size steady.

> **warn:** LoRA does not compress or approximate the pretrained weight. W0 keeps all its information at full rank. Only the *change* learned during fine-tuning is restricted to rank r.

> **key:** LoRA = frozen W0 + (alpha/r) B A, with B initialized to zero. You train r times (d + k) numbers per adapted matrix, and the model starts exactly at the pretrained one.

**Quiz:** A colleague initializes both A and B to zero to be extra safe. What happens during training?
A. Training proceeds normally but more slowly
B. A learns first, then B
C. The update stays exactly zero, because each matrix's gradient is multiplied by the other matrix
D. The model diverges because the scale alpha/r is applied to zeros

*Answer:* C. The update stays exactly zero, because each matrix's gradient is multiplied by the other matrix. The gradient for B contains Ax and the gradient for A contains B. With both at zero, both gradients are zero at every step, so nothing ever changes. That is why one of the two must be random.

**Quiz:** You change r from 8 to 16 but keep lora_alpha = 16. Compared with r = 8 and alpha = 16, what happens to the multiplier alpha/r?
A. It doubles from 1 to 2
B. It halves from 2 to 1
C. It stays 2, because PEFT rescales alpha automatically
D. It becomes alpha divided by the square root of r by default

*Answer:* B. It halves from 2 to 1. alpha/r goes from 16/8 = 2 to 16/16 = 1. With the default scaling the multiplier depends on r; only use_rslora=True switches to alpha/sqrt(r). Many recipes set alpha proportional to r (for example alpha = 2r) to keep the multiplier constant.

## Lesson 3: Counting parameters, choosing targets, merging for free inference

Per adapted matrix of shape $d \times k$, LoRA trains r times (d + k) numbers. A 4096 by 4096 attention projection has 16,777,216 weights; a rank-8 adapter on it has $8 \times 8192 = 65{,}536$, which is 0.39%. The trainable fraction is r times (d + k), divided by d times k, so it grows linearly with $r$.

A real model has many matrices. The script below counts them for a model with Llama-2-7B's shape, using the defaults of Hugging Face's `LlamaConfig`: hidden size 4096, 32 layers, and MLP size 11008. The MLP is the Transformer course's feed-forward network, and 11008 is its inner width. Each layer has four attention projections (query, key, value, output, written Wq, Wk, Wv and Wo) and three MLP projections (gate, up, down). Llama's MLP is gated, a design called SwiGLU (Shazeer 2020; the name joins Swish, another name for the SiLU function below, with GLU, gated linear unit): the gate and up projections both map the 4096 inputs to 11008 numbers, the gate's output passes through SiLU (x times sigmoid of x, a smoothed ReLU) and multiplies the up output element by element, and the down projection maps the result back to 4096.

```
d, ff, L, vocab = 4096, 11008, 32, 32000   # Llama-2-7B shape
shapes = {"q": (d, d), "k": (d, d), "v": (d, d), "o": (d, d),
          "gate": (d, ff), "up": (d, ff), "down": (ff, d)}

def lora_params(r, modules):
    return L * sum(r * (shapes[m][0] + shapes[m][1]) for m in modules)

linear = L * sum(a * b for a, b in shapes.values())
total = linear + 2 * vocab * d + (2 * L + 1) * d  # + embed, head, norms

print(total)                                 # 6738415616
print(lora_params(8, ["q", "v"]))            # 4194304  (0.062%)
print(lora_params(16, shapes))               # 39976960 (0.593%)
print(lora_params(256, shapes))              # 639631360 (9.49%)
```
*Exact counts. Adapting only Wq and Wv at r = 8 trains 4.2M numbers; all seven linear layers at r = 16 trains 40M, still under 0.6% of the model.*

**Animation: Trainable share of a 7B model versus LoRA rank**
1. Both lines are straight on log axes because the count is linear in r. The LoRA paper's GPT-3 runs mostly used r = 1 to 8 on attention matrices only (Wq and Wv, or all four at r = 2), the bottom-left corner.
2. Targeting every linear layer costs about 4.8 times more per unit of rank. Even r = 256 on everything stays under 10% of the parameters, which is the setting Biderman et al. needed for hard code tasks (lesson 6).

Which matrices should get adapters? Hu et al. fixed a budget of about 18M parameters on GPT-3 175B (96 layers, $d = 12{,}288$) and spent it different ways. They scored each split on WikiSQL (Zhong et al. 2017): about 80,000 English questions about Wikipedia tables, each to be turned into the SQL query that answers it, scored as the percent answered correctly. Spreading a small rank over Wq and Wv beat putting a bigger rank on one matrix. In a second table, rank 1 on Wq and Wv already scored 73.4 on WikiSQL, close to the best runs.

**Animation: GPT-3 WikiSQL accuracy at a fixed 18M-parameter budget (Table 5)**
1. Single matrices: Wq or Wk alone are clearly worse (about 70) than Wv or Wo (about 73). Results vary by about 0.5 points across seeds.
2. Same budget split over more matrices: Wq with Wv at rank 4, or all four at rank 2, reach 73.7. Covering more matrices beats more rank in one.

Later work on harder tasks pushed further. The authors of QLoRA, the 4-bit method of lesson 5, could not match full fine-tuning of LLaMA 7B with adapters on Wq and Wv only; they needed LoRA on **all linear layers**, and found the rank mattered less than how many layers were adapted. Biderman et al. (2024) found most of the gain comes from the MLP modules. PEFT exposes this as `target_modules="all-linear"`.

**Merging.** Because the update is linear, after training you can compute $W = W_0 + \frac{\alpha}{r}BA$ once and serve that single matrix. The model then has exactly the original architecture and cost, so LoRA adds **zero inference latency** by construction. To switch tasks, subtract $BA$ and add another adapter's $B'A'$. PEFT does the merge with `merge_and_unload()`. One exception: an adapter trained on a 4-bit base (QLoRA, lesson 5) cannot simply be added into the 4-bit weights, as lesson 7 shows.

Earlier **adapter layers** (Houlsby et al. 2019) insert small extra layers into each block. They have few parameters, but they run in sequence after the layers they modify, which hurts when the batch is small and the GPU is mostly waiting on depth. Hu et al. measured this on GPT-2 medium.

**Animation: GPT-2 medium forward latency, batch 1, 128 tokens (LoRA Table 1)**
1. A merged LoRA model is an ordinary model: 19.8 ms. Adapter variants add 20.7% and 30.3% at batch size 1, measured on a Quadro RTX8000. At batch 32 and 512 tokens the gap shrinks to 2 to 3%.

> **tip:** Storage follows the same arithmetic. The LoRA paper's GPT-3 adapter (r = 4 on Wq and Wv) is about 35 MB, so 100 task variants cost 350 GB + 100 x 35 MB, about 354 GB, instead of 100 x 350 GB = 35 TB.

> **warn:** Merging has a price: a merged model serves one adapter. Hu et al. note it is not straightforward to batch requests for *different* adapters in one forward pass once A and B are folded into W. Serving many adapters at once needs the unmerged form, which is the subject of the multi-LoRA serving course.

**Quiz:** You add a rank-8 LoRA to one MLP up-projection of shape 4096 by 11008. How many trainable parameters does that adapter have?
A. 65,536
B. 360,448
C. 45,088,768
D. 120,832

*Answer:* D. 120,832. r(d + k) = 8 x (4096 + 11008) = 8 x 15104 = 120,832. 65,536 would be a square 4096 matrix, and 45,088,768 is the full matrix itself.

**Quiz:** A latency-critical product serves one fine-tuned variant at batch size 1. Which deployment of a trained LoRA adds no per-token cost over the base model?
A. Merge W0 + (alpha/r)BA into one matrix before serving
B. Keep A and B separate and compute W0x + BAx on every token
C. Convert the LoRA into Houlsby adapter layers
D. Quantize B to 4 bits

*Answer:* A. Merge W0 + (alpha/r)BA into one matrix before serving. Once merged, the network has exactly the original shapes, so its cost is the base model's cost. Keeping the factors separate adds two small matmuls per adapted layer, and adapter layers add sequential depth, which Table 1 shows costs 20 to 30% at batch 1.

## Lesson 4: Build it: a LoRA layer from scratch, then the same run with PEFT

So far LoRA has been arithmetic on paper. This lesson writes it as code and trains it. The model is [TinyStories-1M](https://huggingface.co/roneneldan/TinyStories-1M), a 3.7M-parameter GPT-Neo model that Eldan and Li trained on simple short stories, small enough to fine-tune on a laptop CPU in seconds. It has 8 layers, and each attention projection is a 64 by 64 matrix. First a LoRA layer in about 30 lines of PyTorch, then the same run with Hugging Face PEFT and TRL (Transformer Reinforcement Learning, Hugging Face's library of fine-tuning trainers, from supervised fine-tuning to DPO), then a check that the two agree.

```
import math, torch, torch.nn as nn

class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r=8, alpha=16, dropout=0.05):
        super().__init__()
        self.base = base.requires_grad_(False)          # frozen W0 (and bias)
        self.A = nn.Parameter(torch.empty(r, base.in_features))
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
        nn.init.kaiming_uniform_(self.A, a=math.sqrt(5))  # as nn.Linear and PEFT
        self.drop = nn.Dropout(dropout)
        self.scaling = alpha / r
        self.merged = False

    def forward(self, x):
        out = self.base(x)
        if not self.merged:
            out = out + self.scaling * (self.drop(x) @ self.A.T @ self.B.T)
        return out

    @torch.no_grad()
    def merge(self):
        if not self.merged:
            self.base.weight += self.scaling * self.B @ self.A
            self.merged = True

    @torch.no_grad()
    def unmerge(self):
        if self.merged:
            self.base.weight -= self.scaling * self.B @ self.A
            self.merged = False
```
*A complete LoRA layer. It wraps an existing nn.Linear, freezes it, and adds the two factors. Dropout is applied only to the input of the low-rank path, as in PEFT.*

Each line maps to the earlier lessons. B starts at zero, so the wrapped layer starts exactly at the pretrained one. A uses `kaiming_uniform_` with `a=sqrt(5)`, which is how PyTorch initializes `nn.Linear` and how PEFT initializes A: uniform between minus and plus $1/\sqrt{k}$. **lora_dropout** randomly zeroes entries of the input to the A path during training; it never touches the frozen path. `merge()` folds $s\,BA$ into the base weight and sets a flag so the forward pass stops adding the update a second time; `unmerge()` subtracts it again.

**Animation: Forward and backward through one LoRA layer, x = [1, 2, 0, -1]**
1. The 4 by 4 example from lesson 2 with s = alpha/r = 2. A squeezes x to one number.
2. B spreads it back out and the scaled update is added to the frozen path: the same h as before.
3. Backward. Take g = [1, 0, -1, 0.5] as the gradient arriving at h. B's gradient is s times g times z.
4. The gradient reaching z is s times B transposed times g = 2 x 0.875. A's gradient is that times x.
5. At initialization B = 0: A's gradient is exactly zero, B's is unchanged. Only B moves on step one, as lesson 2 predicted.

Now train it. The task is a stated toy: generated sentences such as "Zoe has 9 cats. Zoe gives 6 to Tom. Now Zoe has 3 cats and Tom has 6.", with names, objects and numbers drawn by a seeded random generator, 400 for training and 100 different ones held out. The base model has never seen this template. We wrap q_proj and v_proj in every layer with r = 8, alpha = 16 and dropout 0.05, freeze everything else, and train 300 steps of 16 sentences with AdamW at a constant learning rate of 2e-3, one process on 2 CPU threads. Two numbers are tracked on the held-out set: the loss, and how often the model's top next token after "Now Zoe has" is the correct difference.

```
model = AutoModelForCausalLM.from_pretrained("roneneldan/TinyStories-1M")
model.requires_grad_(False)                        # freeze all pretrained weights
for blk in model.transformer.h:                    # 8 layers
    att = blk.attn.attention
    att.q_proj = LoRALinear(att.q_proj, r=8, alpha=16)
    att.v_proj = LoRALinear(att.v_proj, r=8, alpha=16)
params = [p for p in model.parameters() if p.requires_grad]
opt = torch.optim.AdamW(params, lr=2e-3)
for step in range(300):
    idx = torch.randint(len(train), (16,), generator=g)
    enc, labels = batch([train[i] for i in idx])  # padding gets label -100
    loss = model(**enc, labels=labels).loss
    loss.backward(); opt.step(); opt.zero_grad()
for blk in model.transformer.h:
    blk.attn.attention.q_proj.merge(); blk.attn.attention.v_proj.merge()
```
*Real run output: trainable 16,384 of 3,762,368 (0.44%). Held-out loss 5.808 before, 0.548 after; answer accuracy 0.00 before, 0.31 after; 10 s. After merge() the logits move by at most 9.8e-05, float32 rounding.*

The adapter has 16 adapted matrices x r(d + k) = 16 x 8 x 128 = 16,384 numbers, and with them the held-out loss falls from 5.81 to 0.55: the model now writes the template almost perfectly. The subtraction itself is only partly learned (31% correct, up from 0), which is about what to expect from a 3.7M-parameter model in 300 steps; the point here is the mechanism, not the score.

The same run with the libraries. In PEFT, `LoraConfig` holds exactly the choices our class took as arguments: `r`, `lora_alpha`, `lora_dropout`, and `target_modules`, the names of the layers to wrap. `get_peft_model` finds those layers and wraps each one much as our loop did. TRL's `SFTTrainer` runs the supervised fine-tuning loop, here on a dataset with one `text` field. `save_pretrained` writes only the adapter: its weights and a small config naming the base model, rank, alpha and targets. Everything not targeted stays frozen; if a task adds new tokens, list the embedding and output layers in `modules_to_save` so PEFT trains and saves full copies of them.

```
config = LoraConfig(r=8, lora_alpha=16, lora_dropout=0.05,
                    target_modules=["q_proj", "v_proj"], task_type="CAUSAL_LM")
model = get_peft_model(model, config)
model.print_trainable_parameters()
# trainable params: 16,384 || all params: 3,762,368 || trainable%: 0.4355
args = SFTConfig(output_dir="out-peft", max_steps=300, per_device_train_batch_size=16,
                 learning_rate=2e-3, lr_scheduler_type="constant", logging_steps=100,
                 save_strategy="no", report_to=[], use_cpu=True, seed=0)
trainer = SFTTrainer(model=model, args=args, processing_class=tok,
                     train_dataset=Dataset.from_dict({"text": train}))
trainer.train()                     # 66 s on 2 CPU threads
model.save_pretrained("adapter")
# adapter_config.json          1127 bytes
# adapter_model.safetensors   69760 bytes
```
*Real run, peft 0.22, trl 1.18. Same LoRA setup. SFTConfig's defaults add autocast (matmuls in bfloat16, a 16-bit float from lesson 5; even on CPU), gradient checkpointing, no weight decay and an end token. Adapter file: 16,384 float32 numbers (65,536 bytes) plus a header; the model is 15 MB.*

**Animation: Same adapter, built two ways (real runs on CPU)**
1. Trainable parameters: 16,384 both ways, because both wrap q_proj and v_proj in 8 layers at r = 8.

```
base = AutoModelForCausalLM.from_pretrained("roneneldan/TinyStories-1M")
model = PeftModel.from_pretrained(base, "adapter").eval()
with model.disable_adapter():
    report(model)   # eval loss 5.808, answer accuracy 0.00
report(model)       # eval loss 0.533, answer accuracy 0.29
with torch.no_grad():
    unmerged = model(**enc).logits
    merged = model.merge_and_unload()(**enc).logits
print((unmerged - merged)[mask].abs().max())   # 1.0e-04
```
*Real output, in a fresh process. With the adapter disabled the loss is exactly the untrained base's 5.808, so the base weights were never touched. merge_and_unload gives the same logits as the unmerged model to within 1e-4 on every real token.*

**Animation: Held-out loss on 100 unseen sentences**
1. The base model has never seen the template: loss 5.808.
2. Both adapters bring it to about 0.54. They differ slightly (0.548, 0.533) because dropout masks, batch order and the trainer's defaults (bfloat16 autocast, an added end token, no weight decay) differ, not because the method does.

> **warn:** `unmerge()` subtracts the *current* $s\,BA$, so if training continued after `merge()` it no longer restores W0: merge once, after training. Verify a merge as it ships: reload on a fresh base and compare logits, as above. Right after SFTTrainer, in-process unmerged and merged logits differ by 2 to 8: the model is in train mode, so lora_dropout is on (call `model.eval()`), and its forward still runs under the trainer's bf16 autocast, while `merge_and_unload` returns the inner float32 model.

> **key:** A LoRA layer is a frozen linear layer plus `s * B(A(dropout(x)))`, with B = 0 at the start. PEFT's `LoraConfig` and `get_peft_model` do exactly this; the adapter file holds only A and B, and merging gives the same outputs as the unmerged model up to rounding.

**Quiz:** A teammate's LoRALinear has no merged flag: forward always returns `base(x) + s * B(A(x))`. They call `merge()` before serving. What does the served layer compute?
A. W0x + 2sBAx: the update is counted twice, once in the weight and once in the adapter path
B. W0x + sBAx, exactly as during training
C. W0x only, because merge() zeroes A and B
D. An error, because the merged weight no longer matches A and B in shape

*Answer:* A. W0x + 2sBAx: the update is counted twice, once in the weight and once in the adapter path. merge() already added sBA into the base weight, so base(x) returns (W0 + sBA)x. Without the flag the adapter path adds sBAx again. That is why both our class and PEFT skip the low-rank path once a layer is merged.

**Quiz:** On TinyStories-1M (8 layers, 64 by 64 attention projections), you switch to r = 4 on all four attention projections: q, k, v and out_proj. How many trainable parameters does the adapter have?
A. 8,192
B. 32,768
C. 65,536
D. 16,384

*Answer:* D. 16,384. 8 layers x 4 matrices x r(d + k) = 8 x 4 x 4 x 128 = 16,384, the same as r = 8 on two matrices. The count depends on rank times the number of adapted matrices, so halving r while doubling the targets leaves it unchanged.

## Lesson 5: QLoRA: fine-tuning on top of a 4-bit base model

LoRA removes gradients and optimizer state for the frozen weights, but the frozen weights still sit in GPU memory in 16 bits. For a 65B model that alone is about 130 GB. Dettmers et al. (2023) report that regular 16-bit fine-tuning of LLaMA 65B needs more than 780 GB of GPU memory, while **QLoRA** fine-tunes it on a single 48 GB GPU with no loss against 16-bit fine-tuning on their benchmarks.

To **quantize** a number is to store it as the index of the nearest value in a small fixed set: with 4 bits the set has $2^4 = 16$ allowed values, and each weight takes a quarter of the 16 bits used so far. The idea: store the frozen base model in 4 bits, keep LoRA adapters in 16-bit BFloat16, and backpropagate through the quantized weights into the adapters. BFloat16 (brain floating point, named for Google Brain, where it was designed) is a 16-bit float with 1 sign bit, 8 exponent bits and 7 fraction bits: it has the same 8-bit exponent as fp32, so it covers the same range of sizes, only with less precision. Three pieces make this work: the **NF4** data type, **double quantization**, and **paged optimizers**.

**Block-wise quantization** first. Split a weight tensor into blocks (QLoRA uses 64 weights per block). Divide each block by its absolute maximum so values land in $[-1, 1]$, then round each to the nearest of 16 allowed values (4 bits). Store the 4-bit index plus one scale constant per block. Small blocks keep one outlier from wasting the grid for all other weights.

**4-bit NormalFloat (NF4)** picks those 16 values carefully. Pretrained weights are roughly zero-centered normal, so NF4 places its levels at quantiles of a standard normal distribution, rescaled to $[-1, 1]$: each level then receives about the same number of weights. A quantile is a cut point of a distribution: the 0.25 quantile is the value with a quarter of the distribution below it, about minus 0.67 for a standard normal. The construction is made slightly asymmetric so that 0 is exactly representable (useful for padding and zero values).

**Animation: Quantizing one block to NF4 (toy block of 8 weights)**
1. The 16 NF4 levels from the QLoRA paper's appendix, rounded. They are dense near 0, where most normally distributed weights are, and sparse near the ends.
2. A block of 8 weights (real QLoRA blocks hold 64). The largest magnitude is 0.064, so the block's scale constant is c = 0.064.
3. Divide by c: every value now lies in [-1, 1], and the absmax weight maps exactly to -1.
4. Round each to the nearest NF4 level and store its index (0 to 15). For example 0.734 is closest to level 14 (0.72) and 0.188 to level 9 (0.16). These indices are the 4-bit weights.
5. Dequantize: level value times c. Mean absolute error is 0.00127. A uniform 15-level 4-bit grid on the same block gives 0.00211 (one toy block; the paper's evidence is the perplexity and accuracy tables).

**Double quantization.** One fp32 constant per 64 weights costs $32/64 = 0.5$ extra bits per parameter. QLoRA quantizes those constants too: they become 8-bit floats in blocks of 256, each block with its own fp32 constant. Work it out per weight. Each block constant now takes 8 bits shared by 64 weights: $8/64 = 0.125$ bits. One fp32 constant now serves 256 blocks, that is $64 \times 256 = 16{,}384$ weights, adding $32/16{,}384$, about 0.002 bits. The total is about 0.127 bits, down from 0.5, a saving of 0.5 minus 0.127 = 0.373 bits per weight.

$$
\underbrace{\frac{32}{64}}_{\text{before}} = 0.5 \text{ bits} \qquad \underbrace{\frac{8}{64} + \frac{32}{64 \cdot 256}}_{\text{after}} \approx 0.127 \text{ bits}
$$
*Before: one 32-bit constant per 64 weights. After: one 8-bit constant per 64 weights plus one 32-bit constant per 64 x 256 weights. Saving: about 0.373 bits per parameter, which the paper puts at about 3 GB for a 65B model.*

**Paged optimizers** handle memory spikes. To fit long sequences, training often uses **gradient checkpointing**, which keeps only some layers' activations from the forward pass and recomputes the others during the backward pass, trading extra compute for memory; even so, one long-sequence batch can briefly need far more memory than the rest. Paged optimizers allocate the optimizer state in NVIDIA unified memory, a CUDA feature that gives the CPU and GPU one shared address space, with the driver moving pages of data between their memories on demand. So when the GPU runs out (for example on a long-sequence batch with gradient checkpointing), the optimizer state is paged to CPU RAM automatically and paged back when the optimizer step needs it.

**Animation: One QLoRA linear layer**
1. Storage type: the frozen weight lives in NF4 with double-quantized block constants. This is where the memory saving comes from.
2. Compute type: on every use the weight is dequantized to BF16 and multiplied in 16-bit. 4-bit is only how it is stored.
3. The LoRA path runs alongside in BF16 and the two are summed (QLoRA Eq. 5).
4. Backward: gradients flow through the dequantized W to reach the input, but only L1 and L2 (the paper's names for A and B) get weight gradients and optimizer state, paged to CPU if the GPU fills up.

**Animation: Estimated memory for a 7B model (weights and optimizer only)**
1. Script estimates for the 6.74B model: full fine-tuning 107.8 GB; LoRA keeps a 13.5 GB BF16 base plus 0.64 GB for 40M adapter parameters with their gradients and Adam state; QLoRA shrinks the base to about 3.9 GB (embeddings and output head left in BF16).
2. Simplified: activations are not counted, and the QLoRA paper reports a measured 5,048 MB for its 4-bit 7B base. Treat these bars as lower bounds that show the ratios.

> **warn:** These bars count weights and optimizer state only. LoRA and QLoRA do not shrink **activations**, the layer outputs kept for the backward pass, which grow with batch size times sequence length whether 0.1% or 100% of the weights train. Lesson 7 measures this and computes it for a 7B shape: fitting on one GPU also relies on gradient checkpointing, described above.

Does 4-bit storage hurt quality? The paper tests on standard benchmarks. MMLU (Massive Multitask Language Understanding, Hendrycks et al.) is multiple-choice questions in 57 subjects, from math to law; 5-shot means five solved example questions are put in the prompt before each test question. GLUE (General Language Understanding Evaluation) is a suite of nine English sentence tasks, MRPC among them. Super-NaturalInstructions is over 1,600 tasks, each described by a written instruction, used to test whether a model can do tasks it was not trained on. In the paper's Table 4, LLaMA 7B to 65B fine-tuned with NF4 plus double quantization averaged 53.1 on 5-shot MMLU against 53.0 for 16-bit LoRA, while plain 4-bit floats averaged 52.2. On GLUE and Super-NaturalInstructions, 4-bit QLoRA also matched 16-bit full fine-tuning of RoBERTa and T5 (Text-to-Text Transfer Transformer, a Google encoder-decoder model).

> **key:** QLoRA separates a storage type (NF4, 4 bits) from a compute type (BF16). Only the adapters are trained, so quantization error in the frozen base can be compensated by the adapters, and memory drops by about 4x versus a 16-bit base.

**Quiz:** Double quantization saves about 0.373 bits per parameter. Roughly how much is that for a 65B model?
A. About 0.3 GB
B. About 24 GB
C. About 30 GB
D. About 3 GB

*Answer:* D. About 3 GB. 65e9 parameters x 0.373 bits = 2.42e10 bits, divided by 8 is about 3.0e9 bytes, about 3 GB, matching the paper's figure. Small per parameter, but enough to decide whether a 65B model fits on a 48 GB card.

**Quiz:** Why does NF4 put more of its 16 levels near zero than a uniform 4-bit integer grid does?
A. Because pretrained weights are roughly normal, so equal-probability bins are dense where most weights lie
B. Because zero-valued weights are pruned and need no levels
C. Because the GPU can only multiply by values close to zero
D. Because the adapters only change weights near zero

*Answer:* A. Because pretrained weights are roughly normal, so equal-probability bins are dense where most weights lie. NF4 is a quantile quantizer for a normal distribution: each of the 16 bins holds about the same share of weights. Since most weights cluster near zero, the levels cluster there too, which lowers average rounding error for normally distributed data.

**Quiz:** During QLoRA training, which statement about the 4-bit base weights is true?
A. They are updated in 4 bits by a special optimizer
B. They are converted to BF16 once at load time and kept that way
C. They are dequantized to BF16 for each matmul, gradients pass through them, but they are never updated
D. They are skipped in the backward pass, so earlier layers get no gradient

*Answer:* C. They are dequantized to BF16 for each matmul, gradients pass through them, but they are never updated. The NF4 weights are the storage format. Each use dequantizes them to BF16 for the forward and backward matmuls, so gradients reach earlier adapters, but no weight gradient or optimizer state is kept for the frozen base.

## Lesson 6: The wider PEFT family, and when LoRA falls short

LoRA is one member of a family called **parameter-efficient fine-tuning (PEFT)**: freeze the pretrained model and train a small add-on. The methods differ in *where* the add-on goes, which decides whether it costs inference time or context length.

- **Adapters** (Houlsby et al. 2019): small bottleneck layers (down-project, nonlinearity, up-project) inserted after attention and after the MLP in each block. On GLUE they came within 0.4% of full fine-tuning while adding 3.6% parameters per task, but they add sequential depth at inference.
- **Prefix tuning** (Li and Liang 2021): learn continuous vectors that act like extra *virtual tokens* at every layer, which real tokens attend to. About 0.1% of parameters on their generation tasks.
- **Prompt tuning** (Lester et al. 2021): learn only a soft prompt at the input embedding: a few trainable vectors placed before the input's token embeddings, soft because they are free vectors rather than real words. On T5 it closes the gap with full model tuning as models pass billions of parameters.

- **(IA)3** (Infused Adapter by Inhibiting and Amplifying Inner Activations, Liu et al. 2022): learn three vectors that rescale keys, values and the MLP's inner activations by element-wise multiplication. Only three vectors per layer, and since it is a rescaling, it can be folded into the weights.
- **DoRA** (Weight-Decomposed Low-Rank Adaptation, Liu et al. 2024): split each pretrained weight into a per-column **magnitude** and a unit-norm **direction**, train the magnitude vector directly and the direction with a LoRA update. It merges back into one matrix, so it adds no inference overhead, though training is slower and uses more memory than plain LoRA.

- **BitFit** (Ben Zaken, Ravfogel and Goldberg 2022): train only the bias terms, the constants added after each matrix multiply. In BERT they are 0.08 to 0.09% of the parameters, and the paper finds BitFit competitive with full fine-tuning on small to medium datasets. Llama's linear layers have no bias terms at all, so on Llama BitFit has nothing to train.
- **VeRA** (Vector-based Random Matrix Adaptation, Kopiczko et al. 2024): one pair of frozen random matrices A and B shared by every adapted layer, plus two trainable vectors per layer that scale them, $\Delta W = \Lambda_b B \Lambda_d A$, where $\Lambda_d$ (r entries) and $\Lambda_b$ (d entries) are diagonal. Each adapted matrix trains only d + r numbers.
- **AdaLoRA** and **LoRA+** keep LoRA's shape but change how rank and learning rate are assigned; lesson 7 covers both.

**Animation: Trainable parameters on one Llama-2-7B shape, counted with PEFT**
1. Counted by building the 6.74B Llama shape on PyTorch's meta device (no memory used) and applying each PEFT config. Prefix tuning stores a key and a value per virtual token per layer: 20 x 32 x 2 x 4096 = 5.24M.
2. Green merges into the weights, so serving costs nothing extra. Red cannot merge and takes context: prompt and prefix tuning occupy sequence positions. BitFit is zero because Llama has no biases. VeRA trains 4096 + 256 per adapted matrix.

$$
W' = m \, \frac{W_0 + BA}{\lVert W_0 + BA \rVert_c}
$$
*DoRA (Liu et al. 2024, Eq. 5). The norm is taken column by column: each column of W0 + BA is divided by its length, leaving a unit-length direction; m is a trainable vector of column magnitudes.*

**Animation: Where each PEFT method attaches to a Transformer block**
1. The frozen backbone: embeddings, then attention and MLP in every layer.
2. Input-side methods add no weights to the layers, but every virtual token takes sequence length. On GPT-3, Hu et al. saw quality drop past 256 prefix-embedding tokens (trained at the input only) or 32 prefix-layer tokens (trained at every layer).
3. Adapters add new layers on the main path. That costs extra sequential compute at inference unless the model is restructured.
4. LoRA, DoRA and (IA)3 modify existing weights in ways that can be merged after training, so the served model has the original shape and cost.

Is LoRA as good as full fine-tuning? Hu et al. and Dettmers et al. found it matched on their benchmarks. Biderman et al. (2024, "LoRA Learns Less and Forgets Less") tested harder settings with Llama-2-7B: code and math, both **instruction fine-tuning** (about 110K code and 395K math prompt-response pairs) and **continued pretraining** (billions of raw tokens). They measured learning with HumanEval, 164 Python programming problems checked by unit tests, scored as pass@1: the chance that one generated solution passes all its tests. They measured forgetting with three older benchmarks: HellaSwag (pick the most sensible ending for a short description of an everyday event), ARC-Challenge (hard grade-school science multiple-choice questions) and WinoGrande (fill-in-the-blank sentences that need commonsense to resolve).

**Animation: Llama-2-7B on Magicoder code instructions, epoch 4 (Tables S5, S6)**
1. Learning: HumanEval pass@1. Ranks 16 and 64 (0.358, 0.417) trail full fine-tuning (0.470 here, 0.497 at its best epoch). Only r = 256 catches up (0.498).
2. Forgetting: average of HellaSwag, ARC-Challenge and Winogrande, higher means less forgotten. Full fine-tuning has dropped to 0.512 while every LoRA rank stays at 0.63 or above.

In continued pretraining on code the gap never closed: the best LoRA (r = 256) peaked at HumanEval 0.224 after 20B tokens, roughly what full fine-tuning reached after 4B tokens, while full fine-tuning peaked at 0.263. An analysis with the singular value decomposition suggests why. The singular value decomposition (SVD) writes any matrix as a sum of rank-1 pieces, each a column times a row scaled by a weight called a singular value, ordered from strongest to weakest; these are the strongest directions PiSSA starts from. Biderman et al. took the change full fine-tuning made to each weight matrix and counted how many of the strongest pieces are needed to explain 90% of its variance, a measure of its effective rank. The weight change that full fine-tuning learns turned out to have rank 10 to 100 times higher than typical LoRA ranks, and the rank keeps growing with more data.

The flip side is **catastrophic forgetting**, the loss of earlier abilities when a model is trained on a new domain. LoRA forgot less than full fine-tuning in every code setting, and more effectively than the usual regularizers: dropout, which randomly zeroes activations during training, and weight decay, which pulls weights toward zero at each step. More rank and more training made LoRA learn more and forget more.

> **tip:** Practical guidance from these papers (lesson 7 turns it into a recipe with the evidence behind each choice):
> - Use LoRA for instruction tuning and narrow tasks; prefer full fine-tuning for continued pretraining on a new domain.
> - Target all linear layers, not just Wq and Wv.
> - For hard domains like code, try high ranks (Biderman et al. used 256) with alpha = 2r.
> - LoRA's best learning rate is often about 10x higher than full fine-tuning's (they swept 1e-5 to 5e-4).

> **warn:** Hu et al.'s footnote already warned that a small rank should not be expected to work for every task: if the target were a different language than pretraining, full fine-tuning (like LoRA with r equal to the model width) could win. Low intrinsic rank was measured on tasks that are close to what the model already knows.

**Quiz:** A team wants to teach Llama-2-7B a new programming language by training on 20B tokens of raw source code, and to keep its English skills. What does the evidence suggest?
A. LoRA at r = 16 will match full fine-tuning and forget nothing
B. Full fine-tuning will likely learn the domain better, while LoRA preserves more of the base skills; pick based on which matters more
C. Prompt tuning is the best choice because it has the fewest parameters
D. Rank does not matter in continued pretraining

*Answer:* B. Full fine-tuning will likely learn the domain better, while LoRA preserves more of the base skills; pick based on which matters more. In Biderman et al.'s continued pretraining runs, full fine-tuning outperformed every LoRA rank on the target domain, and LoRA forgot less. That is a real tradeoff, not a free lunch, and rank clearly ordered LoRA's results.

**Quiz:** Which PEFT method from this lesson consumes part of the model's context window?
A. LoRA
B. (IA)3
C. DoRA
D. Prefix and prompt tuning

*Answer:* D. Prefix and prompt tuning. Prompt and prefix tuning add virtual tokens that sit in the sequence, so they take positions that real input could have used. LoRA, DoRA and (IA)3 change weights or rescale activations and can be merged into the model.

**Quiz:** Your LoRA r = 16 on attention only underperforms full fine-tuning on a code instruction set. Which change is most supported by the evidence in this course?
A. Lower the learning rate by 10x
B. Switch to adapting only Wq
C. Target all linear layers including the MLP and raise the rank
D. Initialize B randomly instead of to zero

*Answer:* C. Target all linear layers including the MLP and raise the rank. QLoRA needed all linear layers to match full fine-tuning, and Biderman et al. found MLP modules drive most gains and that code needs high ranks. Their recommendation was a higher learning rate than full fine-tuning, not lower.

## Lesson 7: A training recipe: learning rate, rank, alpha, dropout and evaluation

Say you have Llama-2-7B, one 80 GB GPU and a set of math word problems to teach. LoRA hands you a dozen knobs: learning rate, rank, alpha, dropout, targets, quantization. Lesson 6 gave four rules of thumb from the papers. This lesson sets each knob from published evidence, in roughly the order that matters: learning rate first, then alpha and rank, dropout, memory, quantization, and finally how to tell whether the run worked.

**Learning rate.** Biderman et al. swept learning rates for Llama-2-7B on code and on math. LoRA's score kept rising with the learning rate until training diverged, and its best rates (5e-4 for code, 2e-4 for math) were 10 to 20 times full fine-tuning's (5e-5 and 1e-5). LoRA was also more sensitive: for LoRA they found no second learning rate within 90% of the best one's score, while full fine-tuning had two or three. Their advice: sweep from 1e-5 to 5e-4 and take the highest value that trains stably. Recall from lesson 2 that with Adam, alpha acts much like a learning rate multiplier, so tune the two together.

**A and B want different learning rates.** LoRA+ (Hayou, Ghosh and Yu 2024) shows, with a scaling argument for wide layers, that one shared learning rate is inefficient: A multiplies the full-width input, so small changes to its entries already move $Ax$ a lot, while B multiplies only r numbers. Efficient learning needs B's rate larger than A's by a factor that grows with the width. In their experiments the best ratio depended on model, task and initialization: about $2^4 = 16$ for RoBERTa when A starts at zero, $2^2$ to $2^3$ with the usual B = 0 start, and $2^1$ to $2^2$ for Llama when A starts at zero. They report up to about 2x faster fine-tuning and 1 to 2% better scores at the same cost. PEFT exposes it as `create_loraplus_optimizer(model=model, optimizer_cls=..., lr=2e-4, loraplus_lr_ratio=16)` (from `peft.optimizers`; 16 is the value in PEFT's example); treat the ratio as a hyperparameter: with the usual B = 0 start the paper's best ratios were about 4 to 8.

$$
\eta_B = \lambda\, \eta_A, \qquad \lambda > 1
$$
*LoRA+: one extra hyperparameter, the ratio lambda between B's and A's learning rates. Plain LoRA is lambda = 1.*

**Alpha and rank.** With the default $\alpha/r$ scale, raising r quietly shrinks every update, so alpha has to grow with r. Biderman et al. swept alpha and learning rate jointly for a rank-256 adapter on code: $\alpha = 512$, that is $2r$, beat 256 and 32 at every learning rate, and pushing the learning rate up to make up for a small alpha caused instabilities. rsLoRA's $\alpha/\sqrt{r}$ scale from lesson 2 is the other fix. How much rank you need depends on the task: QLoRA found rank mattered little once all linear layers were adapted on instruction data, while Biderman et al. needed r = 256 for code but only 64 for math. [AdaLoRA](https://arxiv.org/abs/2303.10512) (Zhang et al. 2023) avoids choosing one rank: it writes each update as $P\Lambda Q$, like an SVD, and during training prunes the singular values that score low on an importance measure, so important matrices keep more rank (PEFT's `AdaLoraConfig` takes an initial and a target average rank).

**Dropout.** `lora_dropout` zeroes random entries of the input to each adapter's A path during training, a regularizer that matters most when data is scarce. PEFT's default is 0.0. The QLoRA authors searched 0, 0.05 and 0.1 and found 0.05 useful for 7B and 13B models but not for 33B and 65B; their final runs used 0.1 up to 13B and 0.05 above.

**Memory: activations do not shrink.** LoRA removes gradients and Adam state for frozen weights. It does not remove activations: the backward pass still has to carry gradients down through every layer to reach the lowest adapter, and each adapter's A needs its input x. We measured the bytes PyTorch saves for the backward pass on TinyStories-1M at batch 16 x 32 tokens: 174.6 MB for full fine-tuning, 168.1 MB for LoRA on q and v, 175.1 MB for LoRA on all linear layers (103 MB of each is the float32 logits over the 50,257-token vocabulary). For a big model, Korthikanti et al. give the activation bytes per layer of a GPT-style Transformer stored in 16 bits:

$$
\text{activations per layer} = s\,b\,h\left(34 + 5\,\frac{a\,s}{h}\right) \text{ bytes}
$$
*s = sequence length, b = batch size, h = hidden size, a = attention heads. The 5as/h term is the attention score matrices, which grow with the square of the sequence length.*

**Animation: Training memory for a 7B shape at batch 8 x 2048 tokens**
1. Lesson 5's 14.1 GB for LoRA's weights and optimizer, against 244.8 GB of activations with s = 2048, b = 8, h = 4096, a = 32 and 32 layers. Here 5as/h = 80, so attention scores dominate this formula. Fused attention kernels such as FlashAttention, the default in current PyTorch and Transformers, never store these score matrices.
2. Recomputing just the attention scores in the backward pass (Korthikanti et al.'s selective recomputation) leaves 34 sbh x 32 layers = 73.0 GB. A fused attention kernel gives the same, so this is where a real run starts.
3. Gradient checkpointing keeps only each layer's input, 2sbh x 32 = 4.3 GB, plus one layer's activations at a time during recomputation. Simplified: the formula is for a GPT layer with dropout; Llama's MLP changes the constant.

**QLoRA in practice.** The QLoRA paper's own setting: NF4 storage with double quantization and BFloat16 as the compute type (in Transformers, `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4", bnb_4bit_use_double_quant=True, bnb_4bit_compute_dtype=torch.bfloat16)`), LoRA on all linear layers with r = 64 and alpha = 16 (a multiplier of only 0.25, offset by a learning rate of 2e-4 for the 7B and 13B models), a constant learning rate and gradient clipping at norm 0.3. **LoftQ** (Li et al. 2023) improves the start: instead of B = 0, it picks a quantized base Q and factors A, B so that $Q + BA$ is close to the original W; in its simplest form the factors come from the SVD of the rounding error $W - Q$. PEFT recommends it with `target_modules="all-linear"` and NF4. Quantize only when the 16-bit base does not fit: dequantizing the weights for every matrix multiply makes each step slower than plain LoRA, so on this lesson's 80 GB card the 16-bit base is the better choice. The pitfall is at the end, when you merge.

```
import torch; torch.manual_seed(0)
NF4 = torch.tensor([-1.0, -0.6961928009986877, -0.5250730514526367, -0.39491748809814453,
    -0.28444138169288635, -0.18477343022823334, -0.09105003625154495, 0.0,
    0.07958029955625534, 0.16093020141124725, 0.24611230194568634, 0.33791524171829224,
    0.44070982933044434, 0.5626170039176941, 0.7229568362236023, 1.0])
def nf4_roundtrip(W, block=64):               # quantize then dequantize, absmax per block
    b = W.reshape(-1, block); c = b.abs().amax(1, keepdim=True)
    idx = ((b / c).unsqueeze(-1) - NF4).abs().argmin(-1)
    return (NF4[idx] * c).reshape(W.shape)
d = k = 1024; r = 16
W = torch.randn(d, k) * 0.02                  # stand-in pretrained weight
Wq = nf4_roundtrip(W)                         # the frozen NF4 base QLoRA trains on
for scale in (0.01, 0.05, 0.2):
    B = torch.randn(d, r); A = torch.randn(r, k)
    delta = B @ A; delta *= scale * W.std() / delta.std()
    kept = nf4_roundtrip(Wq + delta) - Wq     # merge, store in NF4 again
    cos = torch.nn.functional.cosine_similarity(kept.flatten(), delta.flatten(), 0)
    print(f"update rms {scale:3.0%} of W: error {(kept - delta).norm() / delta.norm():.2f} x |update|, cosine {cos:.2f}")
# update rms  1% of W: error 1.08 x |update|, cosine 0.04
# update rms  5% of W: error 1.03 x |update|, cosine 0.35
# update rms 20% of W: error 0.46 x |update|, cosine 0.91
```
*A stand-in experiment (random 1024 by 1024 weight, NF4 levels from the QLoRA paper, blocks of 64): merge a rank-16 update into the 4-bit base and re-quantize. The update sizes are assumptions; real ones vary.*

PEFT's merge into a quantized base dequantizes the weight, adds the update, and quantizes the result again, and its documentation warns that unmerging then does not restore the original weights. The toy run shows why that matters: one NF4 step is large next to a typical fine-tuning change, so an update with 1% of the weights' size comes out of the round trip as noise (cosine 0.04 with the intended update), and even at 20% the rounding error is almost half the update's size. So serve a QLoRA adapter unmerged on its 4-bit base, or merge in 16 bits. The adapter was trained against the rounded weights Q, not the original W, so the closest match is to dequantize the 4-bit base to 16 bits and merge into that; merging into the original 16-bit checkpoint gives W + sBA, slightly different from the Q + sBA that was trained. Evaluate the merged model either way.

**Evaluate two things.** A fine-tune can win on its task while quietly losing what the base knew. Biderman et al. score both: the target metric (GSM8K, grade-school math word problems, for their math runs) and a forgetting score, the average of HellaSwag, ARC-Challenge and WinoGrande, where higher means less forgotten. Their Tables S7 and S8 give both for Llama-2-7B trained on MetaMathQA (395K math question-answer pairs) for several epochs, at three LoRA ranks and with full fine-tuning. Each point below is one run.

**Animation: MetaMathQA: math score versus retained skills (Tables S7, S8)**
1. Up and to the right is better. Low-rank, short runs sit at the right (little forgetting) but low; longer and higher-rank runs climb while drifting left.
2. Full fine-tuning at epoch 2 scores 0.641 at forgetting 0.599, next to its best of 0.642 (epoch 4, forgetting 0.590, not plotted); training longer (epoch 8) loses on both axes. Rank 64 at epoch 4 gets within 0.02 of it while forgetting less.

**Predict:** Your product needs GSM8K of at least 0.62, and among runs that reach it you want the one that forgets least. Using the points above, which run do you ship?

*Answer:* **LoRA r = 64 at epoch 4**: GSM8K 0.624 with forgetting score 0.608, the highest forgetting score of the four runs at or above 0.62. Rank 256 at epoch 4 scores 0.625 but forgets more (0.599), full fine-tuning at epoch 2 scores 0.641 at 0.599, and rank 256 at epoch 8 scores 0.634 at 0.584. If you needed 0.64, only full fine-tuning gets there: the choice is a tradeoff you make with both numbers in view.

Equal scores do not mean equal models. Shuttleworth et al. (2024) compared the singular vectors of weight matrices after LoRA and after full fine-tuning. LoRA matrices gain new high-ranking singular vectors that are nearly orthogonal (near-zero cosine similarity) to every singular vector of the pretrained matrix; they call them **intruder dimensions**, and full fine-tuning does not create them. Scaling the intruder dimensions down after training made the model better at the pretraining distribution with little loss on the task, which locates much of LoRA's forgetting there. They also accumulate when adapters are trained one after another. Keep held-out base-model evaluations in every run, not only the target benchmark.

> **key:** Recipe: sweep the learning rate up to the highest stable value (10 to 20x full fine-tuning's); scale alpha with rank (alpha = 2r, or rsLoRA); try a larger LR for B (LoRA+); use small dropout only for small data; budget activations, not just weights; never merge into a 4-bit base; and track a forgetting score next to the task score.

**Quiz:** Your r = 64 LoRA uses lora_alpha = 16 with the default alpha/r scale, and the training loss barely moves even at the highest stable learning rate. Which change does the evidence in this lesson suggest first?
A. Lower the rank to 8 so each factor learns faster
B. Add lora_dropout = 0.1
C. Raise alpha to 2r = 128 (or switch to rsLoRA), since alpha/r = 0.25 shrinks every update
D. Push the learning rate past the stable range

*Answer:* C. Raise alpha to 2r = 128 (or switch to rsLoRA), since alpha/r = 0.25 shrinks every update. With alpha = 16 and r = 64 the multiplier is 0.25, so the adapter's output is scaled down fourfold. The QLoRA paper trained well at 0.25 with its own learning rate, but when the loss barely moves at the highest stable rate, the multiplier is the first suspect. Biderman et al. found alpha = 2r best at every learning rate, and that compensating with a higher learning rate led to instabilities. Dropout regularizes; it does not speed up learning.

**Quiz:** A LoRA run on a 7B model with all activations stored runs out of memory at batch 8 and 2048-token sequences. Which change frees the most memory?
A. Lower the LoRA rank from 16 to 8
B. Turn on gradient checkpointing
C. Target only q and v instead of all linear layers
D. Lower lora_alpha

*Answer:* B. Turn on gradient checkpointing. The adapters with their gradients and Adam state take about 0.64 GB at r = 16, so halving rank or targets saves well under 1 GB. Activations at this shape are about 73 GB with fused attention (245 GB if every attention score were stored), and checkpointing cuts what is stored to about 4.3 GB plus one layer at a time. Alpha changes no memory at all.

## Lesson 8: Composing adapters: switching, merging and task arithmetic

One base model can carry many adapters. Picture a 7B base with a SQL adapter and a chat adapter, each a few tens of megabytes. Three things become cheap: **switching** between them, **switching all of them off** to get the base back, and **merging** several into one. This lesson covers all three for a single model. Serving many adapters to different users in the same batch is a different problem, covered in the multi-LoRA serving course.

```
model = PeftModel.from_pretrained(base, "adapter-sql", adapter_name="sql")
model.load_adapter("adapter-chat", adapter_name="chat")
model.set_adapter("chat")          # chat adapter active, SQL kept in memory
out = model.generate(**inputs)
with model.disable_adapter():      # the untouched base model
    ref = model(**inputs).logits
```
*PEFT's adapter API. Loading a second adapter adds only its A and B; set_adapter picks which one runs, and disable_adapter() skips every adapter inside the block.*

Disabling is more useful than it looks. Preference tuning with DPO (the DPO course) compares the policy being trained against a frozen **reference model**, normally the starting point, which usually means a second full copy of the weights in memory. When the policy is a fresh LoRA on a base, the starting point *is* the base with the adapter off. TRL's [DPOTrainer](https://huggingface.co/docs/trl/main/en/dpo_trainer) uses the initial policy as the reference when you pass no `ref_model`. Given a base model and a `peft_config`, its code computes the reference log-probabilities with the adapter disabled; given a model that already carries an adapter, it adds a frozen copy of that adapter, named ref, and switches to it instead. Either way: one copy of the base weights instead of two.

**Task vectors.** Ilharco et al. (2023) define the **task vector** of a fine-tune as its weights minus the pretrained weights, $\tau = \theta_{ft} - \theta_{pre}$, and edit models by arithmetic on them: add several to get one model with several skills, or subtract one to remove a behavior. Negating a task vector learned from toxic text cut GPT-2 Large's toxic generations by about 6x with comparable perplexity on a control task. For LoRA the task vector is already explicit: in each adapted matrix it is $s\,BA$, and zero everywhere else.

$$
\theta_{new} = \theta_{pre} + \sum_t \lambda_t\, \tau_t, \qquad \tau_t = s_t\, B_t A_t \ \text{(per adapted matrix)}
$$
*Task arithmetic (Ilharco et al.). The scaling terms lambda are picked on held-out validation data; lambda = 1 with a single task vector recovers that fine-tuned model.*

Adding task vectors has a catch: they **interfere**. Yadav et al. (2023) blame two things: many small, redundant entries, and entries where two tasks push in opposite directions and cancel. **TIES-merging** (TrIm, Elect Sign and merge) fixes both in three steps: keep only the top k% of each task vector's entries by magnitude (keeping the top 20% performed about as well as keeping everything); for each entry, elect the sign with the larger total mass, $\mathrm{sgn}(\sum_t \hat\tau_t)$; then average only the entries that agree with that sign. **DARE** (Drop And REscale, Yu et al. 2023) instead drops each delta entry at random with probability p and multiplies the survivors by $1/(1-p)$; they could drop 90% or even 99% of an SFT model's deltas with little loss, which makes the remaining deltas collide less when merged.

$$
\mathbb{E}[\hat\delta] = (1-p)\cdot\frac{\delta}{1-p} + p \cdot 0 = \delta
$$
*Why DARE rescales: each entry survives with probability 1 - p, so dividing survivors by 1 - p keeps every entry's expected value, and so every layer output's expected value, unchanged.*

**Animation: Two rank-1 task updates and four ways to combine them**
1. Task 1's update B1A1, with A1 = [0.8, -0.3, 0.5, 0.1] and B1 = [1.0, 0.4, -0.6, 0.2]. Rank 1: every row is a multiple of A1.
2. Task 2's update B2A2, with A2 = [0.2, 0.7, -0.4, 0.6] and B2 = [0.5, -1.0, 0.3, 0.8]. Many entries have the opposite sign to task 1.
3. Task arithmetic, plain sum. Where the tasks disagree they cancel: out 1, in 2 is -0.30 + 0.35 = 0.05. The sum has rank 2.
4. TIES, keeping the top 50% of each task. Out 1, in 2: the elected sign is + (sum 0.05), so only task 2's 0.35 survives. Out 4, in 1: both 0.16 entries were trimmed, so 0.
5. DARE with p = 0.5 (seed 0), then summed: about half of each task's entries are dropped and the rest doubled, so surviving values look large (out 1, in 1 is 2 x 0.8).
6. Wrong way: add the A's and the B's separately, then multiply. (B1 + B2)(A1 + A2) has rank 1 and adds cross terms B1A2 + B2A1 that neither task learned.

**Predict:** TIES averages the entries that agree with the elected sign. In the figure, out 2, in 3 has 0.20 from task 1 and 0.40 from task 2, and both survive the trim. What does TIES put there, and what does the plain sum put there?

*Answer:* TIES gives **0.30**, the mean of 0.20 and 0.40; the plain sum gives **0.60**. Because TIES averages, its merged update is smaller than a sum wherever tasks agree, which is why the TIES paper scales the merged vector by a lambda tuned on validation data, and why PEFT's guide notes that weights above 1.0 typically work better because they preserve the scale.

PEFT merges LoRA adapters with `add_weighted_adapter(adapters, weights, name, combination_type=...)`, and the combination type decides what is actually combined. **cat** stacks the factors: the new A is the A's stacked (each times its weight and scale) and the new B is the B's side by side, so the product is exactly the weighted sum of the updates, at rank $r_1 + r_2$. **linear** combines the A's and the B's separately and keeps rank r; the docstring calls it efficient but a very rough approximation. **ties**, **dare_linear** and **dare_ties** also act on A and B separately, while the **_svd** variants (`ties_svd`, `dare_linear_svd`, and plain `svd`) apply the method to each full update $s\,BA$ and factor the result back to a chosen rank with an SVD. The docstring calls cat and svd the precise methods.

$$
\begin{bmatrix} B_1 & B_2 \end{bmatrix} \begin{bmatrix} A_1 \\ A_2 \end{bmatrix} = B_1A_1 + B_2A_2 \qquad (B_1+B_2)(A_1+A_2) = B_1A_1 + B_2A_2 + B_1A_2 + B_2A_1
$$
*Left: cat is exact. Right: combining the factors separately (weights 1, scale 1) adds two cross terms.*

```
m = get_peft_model(Toy(), LoraConfig(r=1, lora_alpha=1, target_modules=["lin"]),
                   adapter_name="t1")
m.add_adapter("t2", LoraConfig(r=1, lora_alpha=1, target_modules=["lin"]))
# ... copy A1, B1 into t1 and A2, B2 into t2 (the figure's values) ...
for ct in ("cat", "linear"):
    m.add_weighted_adapter(["t1", "t2"], [1.0, 1.0], ct, combination_type=ct)
    dw = L.lora_B[ct].weight @ L.lora_A[ct].weight * L.scaling[ct]
    print(ct, L.r[ct], torch.allclose(dw, d1 + d2))
# cat 2 True
# linear 1 False
```
*Real run on a 4 by 4 toy layer: cat gives a rank-2 adapter equal to the sum; linear gives the rank-1 matrix in the last scene of the figure. PEFT's ties and dare_linear helpers, applied to the full updates, reproduce the TIES and DARE scenes.*

> **warn:** Merging is not free. The TIES authors found sign conflicts even between just two models, growing with every model added, and every method here has knobs (weights, density, lambda) that change the result. Evaluate each task, and the base skills, after merging, and tune those knobs on held-out data.

> **key:** Adapters compose. Switch with set_adapter, recover the base for free with disable_adapter (a free reference model for DPO), and merge with task arithmetic, TIES or DARE. Combine whole updates $s\,BA$, never the A's and B's separately: cat is exact, linear is not. For TIES or DARE on LoRA adapters, pick the _svd variants.

**Quiz:** Two adapters on the same matrix have updates B1A1 and B2A2 (scale 1). Why does averaging the A matrices and the B matrices separately not average the two updates?
A. Because A and B have different shapes, so they cannot be averaged
B. Because a LoRA update is nonlinear in the input
C. It does average them exactly whenever the two ranks match
D. Because the product of the averages contains cross terms B1A2 and B2A1 that neither adapter learned

*Answer:* D. Because the product of the averages contains cross terms B1A2 and B2A1 that neither adapter learned. ((B1 + B2)/2)((A1 + A2)/2) = (B1A1 + B2A2 + B1A2 + B2A1)/4. The intended average is (B1A1 + B2A2)/2. The cross terms are mixtures of one task's input directions with the other task's output directions.

**Quiz:** DARE drops 90% of an adapter's delta entries (p = 0.9). By what factor must the surviving entries be multiplied so each output keeps its expected value?
A. 10
B. 0.9
C. 1.11
D. No rescaling is needed: the dropped entries average out

*Answer:* A. 10. The factor is 1/(1 - p) = 1/0.1 = 10. Each entry survives with probability 0.1, so ten times its value in expectation gives back the original. The DARE paper reports that dropping 30 to 40% without rescaling already hurt results noticeably.

**Quiz:** You must ship one adapter that behaves exactly like applying a rank-16 SQL adapter and a rank-16 chat adapter together, and a bigger adapter is acceptable. Which add_weighted_adapter combination_type fits?
A. linear with weights [0.5, 0.5]
B. ties with density 0.2
C. cat with weights [1.0, 1.0], giving a rank-32 adapter equal to the sum
D. dare_linear with density 0.5

*Answer:* C. cat with weights [1.0, 1.0], giving a rank-32 adapter equal to the sum. cat stacks the factors, so the merged update is exactly B1A1 + B2A2 at rank 32. linear combines A and B separately and adds cross terms; ties and dare deliberately drop entries, which helps against interference but is not exact.

## Sources

- [Hu et al.: LoRA, Low-Rank Adaptation of Large Language Models (2021)](https://arxiv.org/abs/2106.09685)
- [Aghajanyan et al.: Intrinsic Dimensionality Explains the Effectiveness of LM Fine-Tuning (2020)](https://arxiv.org/abs/2012.13255)
- [Dettmers et al.: QLoRA, Efficient Finetuning of Quantized LLMs (2023)](https://arxiv.org/abs/2305.14314)
- [Biderman et al.: LoRA Learns Less and Forgets Less (2024)](https://arxiv.org/abs/2405.09673)
- [Rajbhandari et al.: ZeRO, Memory Optimizations Toward Training Trillion Parameter Models (2019)](https://arxiv.org/abs/1910.02054)
- [Houlsby et al.: Parameter-Efficient Transfer Learning for NLP (2019)](https://arxiv.org/abs/1902.00751)
- [Li and Liang: Prefix-Tuning, Optimizing Continuous Prompts for Generation (2021)](https://arxiv.org/abs/2101.00190)
- [Lester et al.: The Power of Scale for Parameter-Efficient Prompt Tuning (2021)](https://arxiv.org/abs/2104.08691)
- [Liu et al.: Few-Shot PEFT is Better and Cheaper than In-Context Learning, (IA)3 (2022)](https://arxiv.org/abs/2205.05638)
- [Liu et al.: DoRA, Weight-Decomposed Low-Rank Adaptation (2024)](https://arxiv.org/abs/2402.09353)
- [Hugging Face PEFT: LoRA reference (LoraConfig, merge_and_unload)](https://huggingface.co/docs/peft/main/en/package_reference/lora)
- [Hugging Face PEFT: model merging guide (TIES, DARE, add_weighted_adapter)](https://huggingface.co/docs/peft/main/en/developer_guides/model_merging)
- [Hayou, Ghosh and Yu: LoRA+, Efficient Low Rank Adaptation of Large Models (2024)](https://arxiv.org/abs/2402.12354)
- [Kopiczko et al.: VeRA, Vector-based Random Matrix Adaptation (2023)](https://arxiv.org/abs/2310.11454)
- [Ben Zaken et al.: BitFit, Simple Parameter-efficient Fine-tuning (2021)](https://arxiv.org/abs/2106.10199)
- [Li et al.: LoftQ, LoRA-Fine-Tuning-Aware Quantization for LLMs (2023)](https://arxiv.org/abs/2310.08659)
- [Korthikanti et al.: Reducing Activation Recomputation in Large Transformer Models (2022)](https://arxiv.org/abs/2205.05198)
- [Shuttleworth et al.: LoRA vs Full Fine-tuning, An Illusion of Equivalence (2024)](https://arxiv.org/abs/2410.21228)
- [Ilharco et al.: Editing Models with Task Arithmetic (2022)](https://arxiv.org/abs/2212.04089)
- [Yadav et al.: TIES-Merging, Resolving Interference When Merging Models (2023)](https://arxiv.org/abs/2306.01708)
- [Yu et al.: Language Models are Super Mario, DARE (2023)](https://arxiv.org/abs/2311.03099)
- [Hugging Face PEFT: LoRA developer guide (LoRA+, adapters, add_weighted_adapter)](https://huggingface.co/docs/peft/main/en/developer_guides/lora)
- [Hugging Face PEFT: quantization guide (QLoRA, LoftQ, merging into quantized weights)](https://huggingface.co/docs/peft/main/en/developer_guides/quantization)
- [Hugging Face TRL: SFTTrainer documentation](https://huggingface.co/docs/trl/main/en/sft_trainer)
