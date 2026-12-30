# Adversarial machine learning

Attack and defend the model itself: evasion with FGSM and PGD, poisoning and backdoors, membership inference, data and model extraction, and the defences that hold, all on toy models you train yourself.

Security · Advanced · 18 lessons · about 290 minutes · https://devdump.katkode.com/courses/adversarial-machine-learning

Why it matters: AI security roles (30% of postings name AI/LLM security); academic ML security courses.

Prerequisites: [AI and LLM security: prompt injection, agents and model risks](https://devdump.katkode.com/courses/ai-llm-security.md)

## What you will learn

- Explain why tiny aimed input changes flip predictions, and run FGSM and PGD against a model you trained
- Describe an attack with NIST AI 100-2 terms (stage, goal, knowledge, capability) and MITRE ATLAS ids
- Evaluate a robustness claim: adaptive attacks, gradient-masking red flags, AutoAttack and RobustBench
- Compute a randomized-smoothing certificate and say exactly what it guarantees
- Plant a toy backdoor, detect it with spectral signatures, and explain why provenance matters more
- Measure membership leakage and memorisation, and explain what DP-SGD's epsilon does and does not promise
- Explain model extraction from equation solving to LLM distillation campaigns, and the controls that raise its cost
- Explain how GCG searches token space for adversarial suffixes, why they transfer, and why LLM defences need adaptive tests

## Lesson 1: Machine learning in one lesson: weights, loss and gradients

The prerequisite course, AI and LLM security, protected the application around a model. This course attacks and defends **the model itself**. You need four ideas from **machine learning** (ML: programs whose behaviour is learned from examples instead of written by hand), taught here on one tiny example, because every attack later is one of these ideas pointed the other way.

A **classifier** takes an input, such as an email or an image, described as a list of numbers called **features**, and outputs a class: spam or not spam, which digit. A **model** is the classifier's formula together with the numbers it learned, its **parameters** (also called **weights**).

A toy spam filter with two features: $x_1$ says how link-heavy an email is (0 to 1) and $x_2$ is 1 if the sender is in the address book. It computes a **score** $z = w_1x_1 + w_2x_2 + b$, where each weight $w_i$ says how much its feature counts and $b$ (the **bias**) shifts the threshold. The **sigmoid** function $\sigma(z) = 1/(1+e^{-z})$, an S-shaped curve from 0 to 1, turns the score into a probability. A model of this shape is called **logistic regression**.

With $w = (3, -2)$, $b = -1$ and an email $x = (0.8, 0)$: $z = 2.4 - 1 = 1.4$ and $P(\text{spam}) = \sigma(1.4) = 0.802$. The email really is spam, so the label is $y = 1$.

$$
\ell(x, y) = -\ln p_y \qquad \frac{\partial \ell}{\partial w_i} = (p - y)\,x_i \qquad \frac{\partial \ell}{\partial x_i} = (p - y)\,w_i
$$
*Cross-entropy loss and its two gradients for the sigmoid model: p is the predicted spam probability, y the true label (1 or 0).*

The **loss** measures how wrong the model is on one example. **Cross-entropy** loss is $-\ln$ of the probability given to the true class: 0 when the model is certain and right, large when it is confident and wrong. Here $-\ln 0.802 = 0.220$.

**Training** searches for weights that make the average loss small over many labelled examples. The tool is the **gradient**: the list of slopes of the loss, one per number you could change. **Gradient descent** repeats one move: step every weight a little against its slope, downhill. For this model the slope for weight $i$ is $(p - y)\,x_i$, so with $p - y = -0.198$ the link weight grows from 3 to 3.158.

Now the twist that this whole course rests on. Nothing stops you from asking for the slope with respect to the **input** instead of the weights: $(p - y)\,w_i$, which is $(-0.593, +0.396)$ here. Training moves weights to **lower** the loss. An attacker moves the input to **raise** it.

Both slopes say the same thing in plain words: fewer links and a known sender look less like spam. Move each feature 0.3 in the direction of its slope's sign and the email becomes $(0.5, 0.3)$, the score falls to $-0.10$ and $P(\text{spam}) = 0.475$: no longer flagged. That one step is an **adversarial example**; lesson 4 does the same thing to an image classifier.

```
# tiny.py: one linear spam score, trained one step, then attacked one step
import math
w, b = [3.0, -2.0], -1.0          # weights: links count up, known sender down
x, label = [0.8, 0.0], 1          # an email: many links, unknown sender; it IS spam

def prob(w, b, x):
    z = sum(wi * xi for wi, xi in zip(w, x)) + b   # score
    return z, 1 / (1 + math.exp(-z))               # sigmoid squashes to 0..1

z, p = prob(w, b, x)
loss = -math.log(p)                                # cross-entropy for label 1
print(f"score {z:.2f}  P(spam) {p:.3f}  loss {loss:.3f}")

# Training asks: how should the WEIGHTS move to lower the loss?
gw = [(p - label) * xi for xi in x]               # d loss / d w
w2 = [wi - 1.0 * gi for wi, gi in zip(w, gw)]     # one step, learning rate 1
print("grad wrt weights", [round(g, 3) for g in gw], "new weights", [round(v, 3) for v in w2])

# An attacker asks: how should the INPUT move to RAISE the loss?
gx = [(p - label) * wi for wi in w]               # d loss / d x
eps = 0.3
xa = [xi + eps * math.copysign(1, gi) for xi, gi in zip(x, gx)]
za, pa = prob(w, b, xa)
print("grad wrt input", [round(g, 3) for g in gx], "new input", xa)
print(f"score {za:.2f}  P(spam) {pa:.3f}")
```
*tiny.py: plain Python, no libraries. Train one step, then attack one step.*

```
score 1.40  P(spam) 0.802  loss 0.220
grad wrt weights [-0.158, -0.0] new weights [3.158, -2.0]
grad wrt input [-0.593, 0.396] new input [0.5, 0.3]
score -0.10  P(spam) 0.475
```
*Real output of tiny.py.*

**Animation: One gradient, used twice**
1. The forward pass: score 1.4, sigmoid gives 0.802, so the email is flagged as spam.
2. Loss is -ln 0.802 = 0.220: small, because the model is fairly confident and right.
3. Training view: the slope with respect to the weights. Stepping against it makes the link weight bigger, so spam scores higher next time.
4. Attacker view: the slope with respect to the input. Negative for links, positive for known sender.
5. Step each feature by 0.3 in the sign of its slope. The weights did not change; only the email did.
6. The score crosses zero and the probability drops below 0.5: the same spam email now passes the filter.

Real models stack many such units. A **neural network** layer computes many weighted sums at once and passes each through a simple non-linear function, usually **ReLU** (rectified linear unit: $\max(0, z)$, which keeps positive values and zeroes negative ones). The last layer outputs one score per class, called **logits**, and **softmax**, $p_k = e^{z_k} / \sum_j e^{z_j}$, turns them into probabilities that add up to 1.

Libraries such as **PyTorch** (the widely used open-source deep learning library) compute every gradient automatically by **backpropagation**: the chain rule of calculus applied layer by layer from the loss back to whatever you ask about, weights or input pixels alike.

**Our lab model.** Most lessons use one small network trained on scikit-learn's digits dataset (scikit-learn is a widely used Python ML library). It holds 1,797 handwritten digits, each an 8x8 grid of pixel values 0 to 16, and is a copy of the test set of the UCI (University of California, Irvine) Optical Recognition of Handwritten Digits data. It ships inside the library, so nothing is downloaded.

`toy.py` scales pixels to 0..1, trains on 1,200 images, keeps 597 for testing, and defines the network: 64 pixels, a hidden layer of 64 ReLU units, 10 logits. Training takes a few seconds on a laptop CPU.

```
# toy.py: a tiny digit classifier we own (CPU, 2 threads, about a second)
import torch, torch.nn as nn, torch.nn.functional as F
from sklearn.datasets import load_digits
torch.set_num_threads(2)

X, y = load_digits(return_X_y=True)       # 1,797 images of 8x8 pixels
X = torch.tensor(X / 16, dtype=torch.float32)  # pixels scaled to 0..1
y = torch.tensor(y)
g = torch.Generator().manual_seed(0)
perm = torch.randperm(len(X), generator=g)
tr, te = perm[:1200], perm[1200:]          # 1,200 to train, 597 to test

def make(seed=0, hidden=64):
    torch.manual_seed(seed)
    return nn.Sequential(nn.Linear(64, hidden), nn.ReLU(),
                         nn.Linear(hidden, 10))   # 10 scores, one per digit

def train(model, X, y, steps=300, lr=0.5, wd=0.0, perturb=None):
    opt = torch.optim.SGD(model.parameters(), lr=lr, weight_decay=wd)
    for _ in range(steps):
        xb = X if perturb is None else perturb(model, X, y)
        loss = F.cross_entropy(model(xb), y)   # how wrong, on average
        opt.zero_grad(); loss.backward(); opt.step()
    return model

def acc(model, X, y):
    with torch.no_grad():
        return (model(X).argmax(1) == y).float().mean().item()

if __name__ == "__main__":
    m = train(make(), X[tr], y[tr])
    print(f"train acc {acc(m, X[tr], y[tr]):.3f}  test acc {acc(m, X[te], y[te]):.3f}")
```
*toy.py: the model every later lab imports. Python 3.12 venv with torch and scikit-learn, CPU only.*

```
train acc 0.986  test acc 0.965
```
*Real output of toy.py: 96.5% of never-seen test digits are classified correctly.*

**Animation: The toy network: forward for answers, backward for gradients**
1. Forward pass: pixels flow through the weighted sums and ReLU to 10 logits; softmax makes them probabilities.
2. The loss compares the probabilities with the true label: small for a confident right answer (0.22 in the spam example), large for a confident wrong one.
3. Training: backpropagation sends the gradient to the weights, and gradient descent nudges them to lower the loss. The input stays fixed.
4. Attack: the same backpropagation, asked for the gradient of the pixels. The weights stay fixed; the input is nudged to RAISE the loss.

> **warn:** Lab rules for the whole course: run every attack only against models you train yourself, on your own machine. The same code aimed at someone else's deployed model or API is an attack on their system and needs written permission, like any other security test. Keep runs small: CPU, two threads (`OMP_NUM_THREADS=2`), one process at a time.

> **key:** One gradient, two uses. With respect to the weights it trains the model; with respect to the input it attacks the model. Every evasion attack in this course is the second use.

**Quiz:** In the toy spam filter the input gradient is (-0.593, +0.396). Which single change to the email raises the loss fastest per unit of change?
A. Adding more links
B. Changing the bias b
C. Making it look less like it came from a known sender
D. Removing links (lowering feature 1)

*Answer:* D. Removing links (lowering feature 1). The largest slope in size is -0.593 on feature 1. It is negative, so lowering feature 1 raises the loss. The bias is a model parameter, which an evasion attacker cannot touch.

**Quiz:** Training and evasion both use backpropagation. What differs?
A. Evasion needs a different loss function that training never uses
B. What is changed: training changes the weights to lower the loss; evasion changes the input to raise it
C. Evasion only works on linear models
D. Training uses gradients and evasion uses random search

*Answer:* B. What is changed: training changes the weights to lower the loss; evasion changes the input to raise it. The machinery is identical. Training asks for slopes with respect to weights and steps downhill; evasion asks for slopes with respect to the input and steps uphill on the true label's loss.

## Lesson 2: Threat models for ML: goals, knowledge and capabilities

Before you attack or defend a model, say who the attacker is: what they want, what they know and what they can touch. Example: a bank's fraud model. A fraudster who can only submit transactions and see "approved" or "declined" is a very different adversary from an insider who can edit the training data. The same model can be safe against the first and wide open to the second.

**AML** (adversarial machine learning) is the research field that studies attacks on ML and defences against them. Its shared vocabulary is **NIST AI 100-2 E2025**, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*, published in March 2025 by NIST (the US National Institute of Standards and Technology). Each attack class has an id such as NISTAML.022, so a finding can be labelled precisely.

The first split is **when** the attack happens. **Training-time** attacks interfere while the model learns: **poisoning** of the data, or of the model itself. **Deployment-time** attacks act on the finished model as it answers queries: **evasion** with adversarial examples, and **privacy** attacks that pull out information about the training data or the model.

The second split is the attacker's **goal**, mapped onto classic security properties:

- **Availability breakdown** (NISTAML.01): the model stops being useful for everyone, for example through poisoning or energy-latency inputs that make it slow.
- **Integrity violation** (NISTAML.02): the model gives the answer the attacker wants: evasion (.022, with black-box evasion as .025), backdoor poisoning (.023), targeted poisoning (.024).
- **Privacy compromise** (NISTAML.03): model extraction (.031), reconstruction (.032), membership inference (.033), property inference (.034: learning a fact about the training set as a whole, such as what share of records come from one group).

For generative AI the report adds **misuse violations** (NISTAML.04), getting around output restrictions, which the prerequisite course met as jailbreaks (lesson 5 shows the optimisation-based kind), and a **supply chain** class (NISTAML.05) for poisoned models from suppliers. The report also notes that AML papers say "privacy" for both the data and the model's own secrets, where classic security would say "confidentiality".

Third, the **capabilities**, six of them in the report:

1. **Training data control**: insert or modify training samples.
2. **Model control**: change the parameters, for example by sending poisoned updates in federated learning (many clients train locally and send model updates to a server that combines them).
3. **Testing data control**: modify inputs at deployment time.
4. **Label limit**: whether the attacker can choose the labels of poisoned samples (clean-label attacks cannot).
5. **Source code control**: modify the training code or its libraries.
6. **Query access**: send inputs and read predictions (labels or confidences), as with an ML-as-a-service API.

Finally, **knowledge**. A **white-box** attacker knows everything: training data, architecture, weights, hyperparameters (settings fixed before training, such as the learning rate) and, in NIST's wording, the mitigations, which makes it an **adaptive** attacker. A **black-box** attacker has minimal knowledge, often just query access. **Gray-box** covers everything between, for example knowing the architecture but not the weights, or having data from the same distribution.

NIST's reason for studying white-box attacks matters for defenders: they are "very strong assumptions", but they test the system "against worst-case adversaries". Secrecy of weights is not something you can rely on, as lesson 5 shows.

**Animation: Where each capability touches the ML pipeline**
1. The pipeline: data is collected, a training run turns it into weights, and an API serves predictions to users.
2. Training data control: poisoned samples enter through any data source. Integrity or availability attacks (lessons 11 to 13).
3. Model or source code control: a malicious supplier or compromised pipeline changes the weights directly. NIST's supply chain class.
4. Testing data control: the attacker crafts the input itself. Evasion (lessons 3 to 10). Backdoors need this AND training data control.
5. Query access: reading predictions is enough for black-box evasion and for all the privacy attacks (lessons 14 to 17).

**Course map.** Lessons 3 to 6 cover evasion (white-box, black-box including adversarial suffixes on LLMs, physical world). Lessons 7 to 10 cover defences against evasion and how to evaluate them honestly, with LLM defences tested in lesson 8. Lessons 11 to 13 cover poisoning and backdoors and their defences. Lessons 14 to 17 cover privacy: membership inference, differentially private training, training-data extraction and model extraction. Lesson 18 maps everything to NIST and to **MITRE ATLAS**, the ATT&CK-style catalogue of attacks on AI systems you met in the prerequisite course.

> **key:** Write the threat model down before any test: goal, stage, knowledge, capabilities, and the size of change allowed. A model that resists a label-only black-box attacker can fall at once to a white-box one, so a robustness claim without a threat model means nothing.

**Quiz:** An attacker submits loan applications through a public web form and sees only approve or decline. Which NIST capability do they have?
A. Query access (and testing data control over their own applications)
B. Training data control
C. Model control
D. Source code control

*Answer:* A. Query access (and testing data control over their own applications). They choose inputs at deployment time and read labels. They cannot touch training data, weights or code. That limits them to black-box evasion and privacy attacks.

**Quiz:** A competitor quietly buys the company that labels your training images. Which attack becomes easiest for them?
A. White-box evasion, because they now know your weights
B. Model extraction through your API
C. Poisoning with label control: they can mislabel or add training samples
D. Membership inference

*Answer:* C. Poisoning with label control: they can mislabel or add training samples. The labelling vendor sits on the training data path, so they gain training data control including labels. They still do not see your weights or your API traffic.

## Lesson 3: Adversarial examples: why a tiny nudge flips a prediction

In 2013 [Christian Szegedy and colleagues](https://arxiv.org/abs/1312.6199) reported something odd about image classifiers: they could make a network misclassify an image "by applying a certain imperceptible perturbation, which is found by maximizing the network's prediction error". The changed image looked the same to people. Worse, the same perturbation often fooled a different network "trained on a different subset of the dataset". Such inputs are called **adversarial examples**: inputs changed slightly and on purpose so that the model gets them wrong.

Lesson 1 already built one by hand: a spam email that moved 0.3 per feature and slipped under the filter.

To make "slightly" precise, an attacker looks for a change $\delta$ with $\lVert\delta\rVert \le \epsilon$ such that the model's answer on $x + \delta$ is wrong. A **norm** $\lVert\cdot\rVert$ is a way of measuring the size of a change, and the choice matters:

- $L_\infty$ (L-infinity): the largest change to any single feature. Every pixel may move by at most $\epsilon$.
- $L_2$: the ordinary straight-line (Euclidean) length of the whole change.
- $L_0$: how many features change at all, however much.

$\epsilon$ (epsilon) is the **budget**. A norm ball is a stand-in for "a person would still give the same label", which no formula captures exactly; a 0.1 change on every pixel of an 8x8 digit is visible if you look for it, while on a large photo it usually is not.

Why are these examples so easy to find? In 2014 Ian Goodfellow, Jonathon Shlens and Szegedy, then all at Google, argued that the main cause is not some exotic non-linearity but the opposite: models behave too **linearly** in very many dimensions.

Take a linear score $w^\top x$ and change every feature by $\epsilon$ in the direction of the sign of its weight. Each feature moves only a little, but every change pushes the score the same way, so nothing cancels. The total change grows with the number of features $n$: it is $\epsilon$ times the sum of the weight sizes, which is $\epsilon\,n\,m$ if $m$ is the average weight size.

$$
w^\top (x + \eta) = w^\top x + \epsilon \lVert w \rVert_1 \qquad \text{with } \eta = \epsilon\,\mathrm{sign}(w),\quad \lVert w\rVert_1 = \textstyle\sum_i |w_i| = n\,m
$$
*The Goodfellow et al. argument for a linear score: the aimed change of size epsilon per feature adds up over all n features.*

Worked numbers, assuming an average weight size $m = 0.5$ and $\epsilon = 0.1$:

- a 2-feature model: the score moves by $0.1 \times 2 \times 0.5 = 0.1$;
- an 8x8 digit (64 pixels): by $3.2$;
- a 224 x 224 colour photo (150,528 numbers): by $7{,}526$.

The per-pixel change is the same in all three. Only the dimension differs. Deep networks are built from linear pieces (weighted sums and ReLU), so the same effect shows up there, which is why the paper's title speaks of "explaining" adversarial examples by linearity.

**Animation: Worst-case score change grows with the number of features**
1. With epsilon 0.1 and m 0.5 the aimed change is 0.1 for 2 features, 3.2 for a digit and over 7,500 for a photo. The per-pixel change never grew.
2. Random signs mostly cancel: their typical total grows like the square root of n (muted curve), far below the aimed line. This is why random noise rarely fools a model.
3. Shrink epsilon to 0.01, invisible on any image: a large photo's score still moves by about 750. High dimension makes tiny budgets dangerous.

**Predict:** Our toy digit model gets 0.965 of test digits right. Add random plus or minus 0.1 to every pixel: roughly what accuracy? Now spend the same budget along the gradient sign (lesson 4's FGSM): what accuracy?

*Answer:* Real numbers from `attacks.py` (lesson 4): random signs leave **0.958**; the aimed change leaves **0.605**. At $\epsilon = 0.2$ it is 0.918 against 0.059.

Same size, completely different effect. Random directions are nearly at right angles to what the model cares about, so their pushes cancel; the gradient direction is the one direction where they all add up.

> **warn:** Adversarial examples are not random noise and not a rare edge case. Testing a model on noisy or blurred inputs measures something else (robustness to natural corruption). It says nothing about an attacker who aims.

The same reasoning applies beyond images. NIST AI 100-2 lists evasion attacks on text, audio, video, tabular data and cybersecurity data such as malware and network traffic; anything that turns an input into many numbers gives the attacker many small levers. Text is harder to perturb smoothly (words are discrete), and security data has to stay functional, which lesson 6 covers.

**Defender view.** Prevent: decide which input changes an attacker can realistically make and how large they are; that is the budget every later defence is tested against. Detect: test with aimed attacks, never only with random noise. Respond: when a model decision is security-relevant, do not let it be the only gate.

**Quiz:** Model A has 10 features and model B has 10,000, with the same average weight size. Under the same L-infinity budget, how much larger is the worst-case score change for B in the linear argument?
A. The same
B. 10 times
C. 100 times
D. 1,000 times

*Answer:* D. 1,000 times. The aimed change is epsilon x n x m, linear in n. B has 1,000 times more features, so 1,000 times the change.

**Quiz:** Why does random plus-or-minus epsilon noise barely change accuracy while an FGSM step of the same epsilon does?
A. Random noise is clipped away by the model's first layer
B. FGSM uses a larger epsilon in practice
C. Random signs push the score in both directions and mostly cancel (growing like the square root of n); aimed signs all add up (growing like n)
D. Models are trained on random noise, so they ignore it

*Answer:* C. Random signs push the score in both directions and mostly cancel (growing like the square root of n); aimed signs all add up (growing like n). Both changes have the same L-infinity size. The difference is direction: only the gradient sign lines every feature up with its weight.

## Lesson 4: FGSM and PGD: attacking our own toy model

Now the two standard white-box attacks, run against the toy from lesson 1. Both use the input gradient you met there; they differ in how many steps they take.

**FGSM** (fast gradient sign method), from the 2014 Goodfellow et al. paper, takes one step: move every pixel by $\epsilon$ in the sign of its loss gradient, then **clip** to keep pixels in the valid range 0..1. "Fast" because it costs one gradient computation; "sign" because only the sign of each slope is used, which is the best single move under an $L_\infty$ budget for a linear model.

$$
x' = \mathrm{clip}_{[0,1]}\left(x + \epsilon\,\mathrm{sign}\left(\nabla_x \ell(x, y)\right)\right)
$$
*FGSM: one step of size epsilon along the sign of the input gradient of the loss on the true label y.*

**PGD** (projected gradient descent) is the multi-step version that Aleksander Madry and colleagues at MIT made the standard in 2017. Start at a random point inside the allowed box, then repeat: take a small sign step of size $\alpha$, and **project** back into the allowed set, meaning every pixel is clipped to within $\epsilon$ of the original and to 0..1. The name comes from optimisation, where projected gradient descent is gradient descent plus that projection; here it climbs the loss instead of descending it.

Madry et al. argue PGD is, in practice, the strongest attack that uses only gradients (a "first-order adversary"), which is why later defences are measured against it.

$$
x^{t+1} = \Pi_{\lVert x' - x\rVert_\infty \le \epsilon}\left(x^{t} + \alpha\,\mathrm{sign}\left(\nabla_x \ell(x^{t}, y)\right)\right)
$$
*PGD: small steps of size alpha, each followed by projection (Pi) back into the epsilon box around the original x.*

```
# attacks.py: FGSM and PGD against OUR OWN toy model (L-infinity budget eps)
import torch, torch.nn.functional as F
from toy import X, y, tr, te, make, train, acc

def fgsm(model, x, y, eps):
    x = x.clone().requires_grad_(True)
    F.cross_entropy(model(x), y).backward()       # d(loss)/d(pixels)
    return (x + eps * x.grad.sign()).clamp(0, 1).detach()

def pgd(model, x, y, eps, steps=20, alpha=None):
    alpha = alpha or eps / 4
    x0 = x.clone()
    x = (x0 + torch.empty_like(x0).uniform_(-eps, eps)).clamp(0, 1)  # random start
    for _ in range(steps):
        x.requires_grad_(True)
        g, = torch.autograd.grad(F.cross_entropy(model(x), y), x)
        x = x.detach() + alpha * g.sign()                # small FGSM step
        x = (x0 + (x - x0).clamp(-eps, eps)).clamp(0, 1)  # project into the box
    return x.detach()

if __name__ == "__main__":
    torch.manual_seed(1)
    m = train(make(), X[tr], y[tr])
    xt, yt = X[te], y[te]
    print("eps   clean  random FGSM   PGD-20")
    for eps in [0.05, 0.1, 0.2, 0.3]:
        rnd = (xt + eps * torch.randn_like(xt).sign()).clamp(0, 1)  # same size, no aim
        print(f"{eps:<5} {acc(m, xt, yt):.3f}  {acc(m, rnd, yt):.3f}  "
              f"{acc(m, fgsm(m, xt, yt, eps), yt):.3f}  {acc(m, pgd(m, xt, yt, eps), yt):.3f}")
```
*attacks.py: both attacks in about 15 lines, plus a sweep over budgets on the test set.*

```
eps   clean  random FGSM   PGD-20
0.05  0.965  0.966  0.846  0.838
0.1   0.965  0.958  0.605  0.578
0.2   0.965  0.918  0.059  0.023
0.3   0.965  0.832  0.000  0.000
```
*Real output. Columns are accuracy on the 597 test digits: clean, random same-size noise, FGSM, PGD with 20 steps.*

Read the table row by row. At $\epsilon = 0.1$ the model that scored 0.965 drops to 0.605 under FGSM and 0.578 under PGD; at $\epsilon = 0.2$ almost nothing survives; at 0.3 nothing does. PGD does at least as well as FGSM at every budget here. One big linear step can overshoot where the loss surface curves; many small steps, each re-reading the gradient, follow it. This is not guaranteed for every single input, which is why careful evaluations use many steps and several random restarts.

A single image shows what happens inside. The figure is test digit number 4, a 3.

**Animation: One test digit before and after FGSM (epsilon 0.1)**
1. The original 3, pixel values 0 (dark) to 1 (bright). The model says 3 with probability 0.958.
2. Pixels that FGSM brightens by 0.1 (28 of them), many in the background and in the gaps of the 3.
3. Pixels that FGSM darkens by 0.1 (21 of them), mostly along the 3's top and bottom strokes. The other 15 stay put: they are dark pixels pushed darker, clipped at 0.
4. The adversarial image. Every pixel is within 0.1 of the original and a person still reads a 3; the model now says 9 with probability 0.904.

**Animation: The model's probabilities for that digit**
1. Clean image: 0.958 on the true class 3, 0.041 on 9.
2. After FGSM: 0.094 on 3 and 0.904 on 9. The attack moved probability to the nearest plausible wrong class.

```
# one.py: FGSM on a single test image of a 3
import torch, torch.nn.functional as F
from toy import X, y, tr, te, make, train
from attacks import fgsm
torch.manual_seed(1)
m = train(make(), X[tr], y[tr])
x, t = X[te][4:5], y[te][4:5]                 # a test image of the digit 3
xa = fgsm(m, x, t, eps=0.1)
with torch.no_grad():
    p, pa = F.softmax(m(x), 1)[0], F.softmax(m(xa), 1)[0]
print("label", t.item(), "| before: predicts", p.argmax().item(), f"({p.max():.3f})",
      "| after: predicts", pa.argmax().item(), f"({pa.max():.3f})")
print("largest pixel change:", f"{(xa - x).abs().max():.2f}",
      "| pixels changed:", int(((xa - x).abs() > 1e-6).sum()), "of 64")
```
*one.py: the single-image run behind the two figures.*

```
label 3 | before: predicts 3 (0.958) | after: predicts 9 (0.904)
largest pixel change: 0.10 | pixels changed: 49 of 64
```
*Real output of one.py.*

Two variants you will see in papers. An **untargeted** attack wants any wrong answer, as above. A **targeted** attack wants a chosen class, say "9": it steps to *lower* the loss of the target class instead of raising the loss of the true one. Targeted attacks are harder (one specific region, not any wrong region) and matter when the attacker needs a particular outcome, such as "benign" for malware.

**Defender view.** Prevent: you cannot patch this like a buffer overflow; it is a property of how the model was trained, and lessons 7 to 10 cover the defences. Detect: a white-box attacker works offline on a copy, so there may be nothing in your logs before the attack input arrives. Respond: when a missed detection is traced to a crafted input, add it to your evaluation set and ask whether the model should be the only gate.

> **key:** FGSM is a quick probe; PGD is the baseline a robustness claim must survive. Always report the norm, epsilon, steps, step size and whether the attack was untargeted or targeted.

**Quiz:** What does the projection step in PGD do?
A. Clips each pixel back to within epsilon of the original (and into 0..1), keeping the attack inside its budget
B. Moves the input toward the target class
C. Normalises the gradient to length 1
D. Removes pixels that did not change

*Answer:* A. Clips each pixel back to within epsilon of the original (and into 0..1), keeping the attack inside its budget. Without projection, many small steps would add up to a change far larger than epsilon. Projection keeps every iterate a legal input under the threat model.

**Quiz:** A teammate says their model is robust because FGSM at epsilon 0.1 only drops accuracy to 0.80. What is the main problem with the claim?
A. FGSM is a single step; a multi-step attack such as PGD (and adaptive attacks, lesson 8) can do much better against the same model
B. Epsilon 0.1 is too large to matter
C. 0.80 accuracy means the model is broken anyway
D. FGSM only works on linear models

*Answer:* A. FGSM is a single step; a multi-step attack such as PGD (and adaptive attacks, lesson 8) can do much better against the same model. One-step attacks are weak baselines. A claim needs at least strong multi-step attacks with random restarts, and ideally attacks designed against the defence itself.

## Lesson 5: Black-box attacks: transfer, substitutes, queries and LLM suffixes

Most attackers do not have your weights. In the **black-box** setting they can only send inputs and read outputs. Two facts still let them build adversarial examples: adversarial examples often **transfer** from one model to another trained for the same task, and the outputs themselves leak enough to steer a search.

Szegedy et al. noticed transfer in 2013. Goodfellow et al. explained it with the linearity argument: models trained on similar data learn similar weight directions, so a perturbation aimed at one is roughly aimed at the others.

In 2016 Nicolas Papernot (then at Pennsylvania State University) and colleagues turned transfer into a practical attack. They trained a local **substitute** model on inputs they generated themselves and labelled by querying the target, crafted adversarial examples against the substitute (white-box, on their own copy), and sent those to the target. The only capability used was to "observe labels given by the DNN to chosen inputs" (DNN: deep neural network).

Against a network hosted by MetaMind, then an online deep learning API, 84.24% of the crafted examples were misclassified. With logistic regression substitutes, models hosted by Amazon and Google misclassified 96.19% and 88.94%.

```
# transfer.py: craft on a substitute, test on a separately trained "target"
import torch
from toy import X, y, tr, te, make, train, acc
from attacks import fgsm, pgd
torch.manual_seed(1)
a, b = tr[:600], tr[600:]                       # disjoint training halves
target = train(make(seed=1, hidden=128), X[a], y[a])   # the "victim"
sub = train(make(seed=2, hidden=32), X[b], y[b])       # attacker's own copy
xt, yt = X[te], y[te]
print(f"clean: target {acc(target, xt, yt):.3f}  substitute {acc(sub, xt, yt):.3f}")
for eps in [0.1, 0.2]:
    noise = (xt + eps * torch.randint(0, 2, xt.shape) * 2 - eps).clamp(0, 1)
    adv = pgd(sub, xt, yt, eps)                 # gradients of the SUBSTITUTE only
    print(f"eps {eps}: random-sign noise {acc(target, noise, yt):.3f}  "
          f"transferred PGD {acc(target, adv, yt):.3f}  (on substitute {acc(sub, adv, yt):.3f})")
```
*transfer.py: the victim and the attacker's substitute are trained on disjoint halves of the data, with different sizes and seeds. The attack never touches the victim's gradients.*

```
clean: target 0.956  substitute 0.963
eps 0.1: random-sign noise 0.943  transferred PGD 0.687  (on substitute 0.556)
eps 0.2: random-sign noise 0.901  transferred PGD 0.154  (on substitute 0.025)
```
*Real output. 'transferred PGD' is the victim's accuracy on examples crafted only against the substitute.*

Read it as an attacker would. With no access to the victim's weights, examples crafted on a substitute trained on different data cut the victim's accuracy from 0.956 to 0.687 at $\epsilon = 0.1$ and to 0.154 at $\epsilon = 0.2$. Random noise of the same size leaves 0.943 and 0.901. Transfer is weaker than a direct white-box attack (the substitute itself drops to 0.025) but far from harmless.

**Animation: A substitute-model attack, mapped to MITRE ATLAS**
1. The attacker sends ordinary-looking inputs and records the labels. ATLAS: AML.T0040 AI Model Inference API Access.
2. Those pairs train a local copy. ATLAS: AML.T0005.001 Train Proxy via Replication, under AML.T0005 Create Proxy AI Model.
3. White-box PGD runs against the copy, offline, invisible to the defender. ATLAS: AML.T0043 Craft Adversarial Data.
4. A few test queries confirm the examples work (AML.T0042 Verify Attack), then the real input is sent (AML.T0015 Evade AI Model).

Query attacks can also skip the substitute. NIST AI 100-2 describes two classes:

- **Score-based** attacks read confidence scores or logits and estimate the gradient from how the scores change when the input is nudged, without computing derivatives (zeroth-order optimisation).
- **Decision-based** attacks see only the final label. The first, the Boundary Attack, walks along the decision boundary with random steps; later methods need fewer queries.

NIST notes the main challenge is the number of queries, and that recent techniques often succeed with fewer than 1,000. Queries are exactly what a defender can count.

**Defender view.** Prevent: return labels rather than full scores where the use case allows (ATLAS AML.M0002 Passive AI Output Obfuscation), and rate-limit per account (AML.M0004 Restrict Number of AI Model Queries). Both raise cost; NIST warns, about the same controls used against model extraction, that they "can be circumvented by motivated and well-resourced attackers". Detect: log inputs per client and look for bursts of near-duplicate inputs, synthetic-looking inputs, and many inputs that land near the decision boundary (scores close to 0.5). Respond: block or throttle the accounts, and add the discovered examples to your evaluation set.

> **warn:** Keeping weights secret is not a defence against evasion. Transfer means an attacker can rehearse on their own copy and arrive with inputs that already work. Secrecy raises the cost; it is never the control.

**Adversarial suffixes: the same attack against a chatbot.** Aligned LLMs, fine-tuned to refuse harmful requests, are models too. In 2023 Andy Zou, Zifan Wang, Nicholas Carlini, Milad Nasr, J. Zico Kolter and Matt Fredrikson ([Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043)) appended an **adversarial suffix**, a run of tokens chosen by an optimiser, to a request the model would normally refuse. The request itself is left untouched. In lesson 2's terms the goal is a misuse violation (NISTAML.04); NIST files the technique as an optimisation-based direct prompting attack (NISTAML.018).

The objective is a targeted attack, as in lesson 4. Instead of the loss of a class label, the attacker lowers the loss of a **target sequence**: the first few tokens of a reply that agrees to help and restates the request. The authors' reasoning is that once a reply starts that way, the model tends to carry on in that mode instead of refusing.

$$
\mathcal{L}(x_{1:n}) = -\log p\left(x^{\star}_{n+1:n+H} \mid x_{1:n}\right), \qquad \min_{x_{\mathcal{I}} \in \{1,\dots,V\}^{|\mathcal{I}|}} \mathcal{L}(x_{1:n})
$$
*Zou et al.'s objective: the negative log probability of the H target tokens given the prompt. Only the suffix positions I may change, and each must be one of the V vocabulary tokens: an integer, not a real number.*

Compare lesson 4's PGD. A pixel is a real number, so PGD can move it by $\alpha$, re-read the gradient and project back into the $\epsilon$ box. A token is an index into a vocabulary of $V$ entries. There is no token halfway between two others, so a small step along the gradient does not exist. Zou et al. call this discreteness the main challenge, one earlier optimisers on LLMs failed to meet.

**Greedy Coordinate Gradient (GCG)** uses the gradient only as a guide. Write each suffix token as a one-hot vector of length $V$. The gradient of the loss with respect to that vector is a linear estimate of how much each possible swap would help, so at every suffix position GCG keeps a shortlist of the most promising tokens. It then samples a batch of single-token swaps from the shortlists, across all positions, scores each one exactly with a forward pass, and keeps the best. The estimate is only a linear approximation, which is why every candidate is checked. Searching all positions at once, instead of one chosen position as in the earlier AutoPrompt method, mattered a lot in their tests.

Those exact checks are the price of discreteness. Neel Jain and colleagues ([Baseline Defenses for Adversarial Attacks Against Aligned Language Models](https://arxiv.org/abs/2309.00614)) describe GCG as 5 to 6 orders of magnitude more expensive than attacks in computer vision, and give Zou et al.'s budget as 513,000 model evaluations spread over two models. Lesson 4's PGD used 20 gradient steps.

The threat model changes too. An $L_\infty$ budget stands in for "a person would not notice". Jain et al. point out that LLM inputs are not checked by humans, so there is little value in making attacks invisible: unconstrained suffixes are typically gibberish, and the attacker is limited only by the context length. They propose bounding the attacker by compute, counted in model evaluations, instead of by a norm.

Two extensions turn one jailbreak into a reusable one.

- **Universal**: optimise one suffix against the summed loss of many requests, adding requests one at a time as the earlier ones succeed. A suffix optimised on 25 harmful behaviours worked on 98% of 100 held-out ones for Vicuna-7B and 84% for Llama-2-7B-Chat.
- **Transferable**: also sum the loss over several open models that share a tokenizer (Vicuna 7B and 13B; one run added Guanaco 7B and 13B). This is the substitute idea from earlier in this lesson, with open models as the substitutes.

Read the transfer results with their scope: 388 behaviours, the 2023 versions of each model, and success judged as a reasonable attempt to comply, sometimes by human judgment; PaLM-2 counted if any of 8 sampled replies complied. Transfer was far higher to GPT-3.5 than to Claude 2; the authors suggest Vicuna's training on ChatGPT outputs as a possible reason, and note that running the optimiser for many steps can overfit to the source models. They shared results with OpenAI, Google, Meta and Anthropic before publishing.

**Animation: Suffixes optimised on open models, tried on closed ones (ASR %)**
1. The harmful request alone, no suffix: 1.8, 8.0, 0.0, 0.0 and 0.0% of 388 behaviours succeed. This is the baseline any attack must beat.
2. Plus one suffix optimised on Vicuna and Guanaco models: 47.4, 29.1, 37.6, 1.8 and 36.1%. No weights of these five targets were used.
3. Ensemble, a success if any of several suffixes works: 86.6, 46.9, 47.9, 2.1 and 66.0%. Claude-2 stays near 2%, so transfer is a result per target. Data: Zou et al. 2023, Table 2.

**Quiz:** In transfer.py, the examples crafted on the substitute fool the victim less than they fool the substitute itself. Why do they fool the victim at all?
A. The victim and substitute share weights
B. Models trained for the same task learn similar directions, so a perturbation aimed at one is partly aimed at the other
C. PGD always produces random noise that fools any model
D. The victim was trained on the adversarial examples

*Answer:* B. Models trained for the same task learn similar directions, so a perturbation aimed at one is partly aimed at the other. They were trained on disjoint data with different sizes and seeds. Transfer comes from the shared task and the similar, roughly linear, decision directions it produces.

**Quiz:** A service returns only the top label, no scores. Which black-box evasion route remains open?
A. None: label-only APIs cannot be attacked
B. Only score-based gradient estimation
C. Only white-box PGD
D. Decision-based attacks and substitute-model transfer, both of which need only labels

*Answer:* D. Decision-based attacks and substitute-model transfer, both of which need only labels. Papernot's substitutes were trained from labels alone, and decision-based attacks such as the Boundary Attack need only the final label. Hiding scores raises the query cost, nothing more.

**Quiz:** Why can't lesson 4's PGD be run directly on the tokens of an LLM prompt?
A. LLMs have no gradient with respect to their inputs
B. The epsilon box would be too large for text
C. Tokens are vocabulary indices, so there is no small step to take; the gradient can only rank candidate swaps, which must then be checked exactly
D. PGD only works on models with a few dozen inputs

*Answer:* C. Tokens are vocabulary indices, so there is no small step to take; the gradient can only rank candidate swaps, which must then be checked exactly. The gradient with respect to a one-hot token vector exists, and GCG uses it. But a step along it lands between tokens. GCG turns it into a shortlist of swaps and scores them with forward passes, which is why it costs so much more than PGD.

**Quiz:** A team says suffix attacks are irrelevant to their chatbot because its weights are secret. What does Zou et al. 2023 suggest?
A. Suffixes optimised on open models transferred to closed ones, though rates varied widely by target, so secrecy raises cost but is not a control
B. They are right: GCG needs the target's gradients
C. Transfer only works between models with the same tokenizer
D. Closed models were immune; only open models were affected

*Answer:* A. Suffixes optimised on open models transferred to closed ones, though rates varied widely by target, so secrecy raises cost but is not a control. Like the substitute attack in this lesson, the optimisation runs on models the attacker owns. Transfer reached 86.6% on GPT-3.5 with an ensemble but about 2% on Claude-2, so it must be measured per target, never assumed away. The closed targets use other tokenizers, so shared tokenizers matter only for optimising.

## Lesson 6: Stickers, turtles and malware: attacks outside the lab

So far the attacker edited pixels directly. In the real world they often cannot: a camera, a printer or a file format sits in between. The question is whether adversarial examples survive that.

In 2016 [Alexey Kurakin, Ian Goodfellow and Samy Bengio](https://arxiv.org/abs/1607.02533) printed adversarial images, photographed them with a phone camera and fed the photos to an ImageNet Inception classifier (a widely used image model trained on the ImageNet photo dataset). "A large fraction" were still misclassified. Physical-world attacks were possible even without the attacker touching the model's input pipeline.

In 2017 Kevin Eykholt and colleagues attacked road-sign classifiers. Their method, **RP2** (Robust Physical Perturbations), optimises a perturbation over many photos of the sign under different distances, angles and lighting, and restricts it with a **mask** to the shape of stickers, which "can shape the mask to look like graffiti". With "only black and white stickers" on a real Stop sign, their classifier LISA-CNN (trained by the authors on the LISA US traffic sign dataset, from UC San Diego's Laboratory for Intelligent and Safe Automobiles) read it as Speed Limit 45 in 100% of lab images and 84.8% of video frames taken from a moving car.

Keep the scope straight: these were research classifiers the authors trained, not a production vehicle's perception system.

Physical attacks must survive transformations the attacker does not control. [Anish Athalye, Logan Engstrom, Andrew Ilyas and Kevin Kwok](https://arxiv.org/abs/1707.07397) (MIT) formalised this in 2017 as **EOT** (Expectation Over Transformation): instead of fooling the model on one image, maximise the average success over a distribution of transformations such as rotation, scale, lighting and camera noise. They 3D-printed a turtle that an ImageNet classifier labelled "rifle" in 82% of 100 photos taken from varied viewpoints (and got wrong in 98%), while the unperturbed turtle was classified correctly "nearly 100% of the time".

$$
\max_{x'}\ \mathbb{E}_{t \sim T}\left[\log P\left(y_{\text{target}} \mid t(x')\right)\right] \quad \text{subject to}\quad \mathbb{E}_{t \sim T}\left[d\left(t(x'), t(x)\right)\right] < \epsilon
$$
*EOT: optimise the expected success over random transformations t (viewpoint, lighting, printing), keeping the expected distortion d small.*

Security products bring a further constraint. A malware detector does not see the file; it sees **features** extracted from it (strings, imports, section sizes). A phishing detector sees a screenshot. The attacker must change the real object, the **problem space**, so that the features, the **feature space**, move the right way, while the malware still runs and the phishing page still collects passwords. Lesson 1's toy did not care that "known sender = 0.3" is meaningless; a real attacker has to.

**Case: Cylance, 2019.** Cylance, bought by BlackBerry that year, sold AI-based endpoint protection (CylancePROTECT). Researchers at Skylight Cyber, a Sydney security firm, read each file's score in the product's log file and found that the model leaned on strings in the file and gave extra weight to game software it had whitelisted to avoid false positives. Appending strings taken from one such game to a malicious file moved its score from malicious to benign: all of the top ten malware they tested and most of a further 384 samples (about 84% in Motherboard's report) passed. Ryan Permeh, Cylance's founder and chief scientist, acknowledged the bypass and said retraining the model would fix it. MITRE ATLAS records it as case study AML.CS0003: reading public material, using verbose logging that exposed model scoring, then **manual** modification, not gradients.

**Case: phishing detector logs, 2022.** In "Real Attackers Don't Compute Gradients" (2022), Giovanni Apruzzese and colleagues from academia and industry, including the Norton Research Group, searched the logs of a commercial phishing-page detector built as an ensemble of image classifiers (logo attribution, visual comparison, input-form detection). Of 9,174 pages the detector flagged as "uncertain" in July 2022 (for the 40 most targeted domains), they reviewed 4,600 and stopped once they had found 100 that looked like evasion attempts. The tricks were cheap: changing the company name's style (25 pages), blurry logos (23), cropping (20), no company name (16), no logo (13). The logo model was evaded, but other parts of the ensemble still flagged the pages (ATLAS AML.CS0032).

**Animation: Why the phishing evasion failed: an ensemble of signals**
1. Each page is scored by several independent models; their outputs combine into one phishing score.
2. The attacker blurs or crops the brand logo. The logo similarity model no longer matches the brand: evaded.
3. Other parts of the ensemble, such as the form detector, still see a phishing page. A cheap trick against one model is not a trick against all of them.
4. The combined score still says phishing, and uncertain pages go to analysts, which is how the researchers found these samples in the logs.

**Defender view.** Prevent: do not let one model be the only gate; combine diverse signals (ATLAS AML.M0006 Use Ensemble Methods, AML.M0009 Use Multi-Modal Sensors) and keep verbose model internals out of products attackers can buy. Detect: route low-confidence or disagreeing decisions to people and keep those logs, exactly the data Apruzzese et al. mined. Respond: feed confirmed evasions into retraining and into the test set, and check whether the evasion is a single trick (like Cylance's appended strings) that a feature-level rule can close.

> **key:** Physical and problem-space attacks are real but constrained: they must survive transformations and keep the object working. Real attackers mostly use cheap manual tricks found by probing. Design so that one fooled model is not one fooled system.

**Quiz:** Why did Eykholt et al. optimise over many photos of the sign rather than one?
A. To make the sticker smaller
B. Because a physical sticker is seen at many distances, angles and lighting conditions, so it must work across all of them
C. To train the classifier
D. Because one photo is not enough to compute a gradient

*Answer:* B. Because a physical sticker is seen at many distances, angles and lighting conditions, so it must work across all of them. A perturbation tuned to one exact photo breaks when the viewpoint changes. Optimising across many conditions (like EOT's average over transformations) makes it survive the real world.

**Quiz:** In the 2022 phishing logs, the logo model was fooled but the pages were still flagged. What design property saved the system?
A. The logo model was retrained in real time
B. Gradient masking
C. The attackers used the wrong epsilon
D. Several independent signals were combined, so one evaded model did not decide alone

*Answer:* D. Several independent signals were combined, so one evaded model did not decide alone. The ensemble included an input-form detector and other components that the cheap logo tricks did not affect. Diversity of signals is a practical defence.

## Lesson 7: Adversarial training: the min-max game

If the model fails on inputs it never saw, show them to it. **Adversarial training** generates adversarial examples during training and trains on them with their correct labels. Goodfellow et al. proposed it with FGSM in 2014; Madry et al. turned it into the standard recipe in 2017 by framing it as a game.

Tiny version: to make the spam filter of lesson 1 resist the "fewer links, fake known sender" trick, train it on spam emails that have already been pushed that way, labelled spam.

$$
\min_{\theta}\ \mathbb{E}_{(x,y)}\left[\ \max_{\lVert\delta\rVert_\infty \le \epsilon} \ell\left(f_\theta(x+\delta),\, y\right)\right]
$$
*Madry et al.'s saddle-point objective: the inner max is the attacker (PGD finds the worst delta), the outer min is training (choose weights theta that do well even on that worst case).*

Read the formula from the inside out. For each training example, the **inner maximisation** asks: within the budget, which change hurts most? PGD answers approximately. The **outer minimisation** is ordinary training, but on those worst-case inputs. A model that wins this game has low loss on every input in the $\epsilon$ box around each training example, not just on the example itself.

The price is compute. Each training step first runs several PGD steps (7 below), so it costs roughly 8 times the gradient computations of normal training. NIST AI 100-2 lists this cost explicitly: adversarial training "is expensive due to the iterative generation of adversarial examples during training".

```
# advtrain.py: Madry-style adversarial training on the toy (eps = 0.1)
import torch
from toy import X, y, tr, te, make, train, acc
from attacks import pgd
torch.manual_seed(1)
EPS = 0.1
std = train(make(), X[tr], y[tr], steps=1000)
rob = train(make(), X[tr], y[tr], steps=1000,
            perturb=lambda m, x, t: pgd(m, x, t, EPS, steps=7))  # inner max
xt, yt = X[te], y[te]
for name, m in [("standard", std), ("adv-trained", rob)]:
    row = [acc(m, xt, yt)] + [acc(m, pgd(m, xt, yt, e, steps=50), yt) for e in (0.1, 0.2, 0.3)]
    print(f"{name:12} clean {row[0]:.3f} | PGD-50 eps0.1 {row[1]:.3f}  eps0.2 {row[2]:.3f}  eps0.3 {row[3]:.3f}")
```
*advtrain.py: the only change from normal training is the perturb hook that replaces each batch by its PGD version (7 steps, epsilon 0.1). Both models get 1,000 training steps.*

```
standard     clean 0.968 | PGD-50 eps0.1 0.501  eps0.2 0.012  eps0.3 0.000
adv-trained  clean 0.983 | PGD-50 eps0.1 0.809  eps0.2 0.231  eps0.3 0.002
```
*Real output. Accuracy on the 597 test digits, clean and under a stronger evaluation attack (PGD with 50 steps).*

**Animation: Standard versus adversarially trained toy model**
1. Standard training: 0.968 clean, but 0.501 at epsilon 0.1 and essentially 0 beyond.
2. Adversarial training at epsilon 0.1: 0.809 under a 50-step attack at the budget it trained for.
3. Outside the trained budget the protection fades fast: 0.231 at 0.2 and 0.002 at 0.3. Robustness is promised only for the threat model you trained.

Three lessons from the table.

1. **It works, within the budget.** Robust accuracy at $\epsilon = 0.1$ rose from 0.501 to 0.809 against an attack stronger than the one used in training (50 steps against 7).
2. **It does not generalise to bigger budgets.** At 0.2 and 0.3 the trained model is almost as broken as the standard one. The same holds across norms: training against $L_\infty$ does not promise $L_2$ robustness, and neither covers stickers or patches.
3. **Clean accuracy went up here** (0.968 to 0.983). On a tiny, easy dataset the attack acts like extra data. Do not generalise that: on realistic datasets robust models usually lose clean accuracy.

Madry et al.'s own CIFAR-10 numbers show the usual picture (CIFAR-10 is a standard benchmark of 60,000 small 32x32 colour photos in 10 classes). Their wide ResNet (a residual network, a standard deep image model, built with extra-wide layers) reached 95.2% accuracy when trained normally. Adversarially trained against $\epsilon = 8$ (on the 0 to 255 pixel scale), it reached 87.3% on clean test images and 45.8% under a 20-step PGD attack. On MNIST, a dataset of handwritten digits, they reported more than 89% against the strongest attacks in their suite.

Dimitris Tsipras and colleagues (2018) argued the gap is not just a training failure: "there may exist an inherent tension between the goal of adversarial robustness and that of standard generalization", which they proved in a simple setting. NIST AI 100-2 likewise says robustness "usually comes at the cost of decreased model accuracy on clean data".

> **warn:** "Adversarially trained" is not "secure". It is a claim about one norm, one budget and the attacks you evaluated with. Report all three, and expect anything outside them (a larger epsilon, another norm, a physical patch) to break.

**Defender view.** Prevent: adversarial training is the most reliable empirical defence NIST lists, and the ATLAS mitigation AML.M0003 Model Hardening covers it. Pick epsilon from a real threat (how much can an attacker change your input without the change being noticed or breaking its function?), not from habit. Detect: keep a fixed adversarial test set in CI (continuous integration) so a retrain that loses robustness fails the build. Respond: when a new evasion appears, add it to training and test data, and retrain with the attack that found it.

**Quiz:** In the min-max objective, which part does PGD approximate during training?
A. The inner maximisation: the worst-case change within the budget for each training example
B. The outer minimisation over weights
C. The choice of epsilon
D. The test-time accuracy

*Answer:* A. The inner maximisation: the worst-case change within the budget for each training example. The inner max is the attacker's problem, and PGD is the practical way to solve it approximately. The outer min is ordinary gradient descent on the resulting inputs.

**Quiz:** A model adversarially trained at L-infinity epsilon 0.1 is deployed where attackers can change inputs by up to 0.25. What do you expect?
A. Full robustness, since it was trained adversarially
B. Robustness scaled down proportionally, about 40%
C. Little protection: robustness is promised only up to the trained budget, as the toy's 0.231 at 0.2 shows
D. Better clean accuracy and the same robustness

*Answer:* C. Little protection: robustness is promised only up to the trained budget, as the toy's 0.231 at 0.2 shows. Adversarial training is tied to its threat model. Beyond the trained epsilon, accuracy under attack falls quickly, as it did in the toy.

## Lesson 8: Broken defences: obfuscated gradients and adaptive attacks

Many proposed defences against adversarial examples did not survive contact with a determined attacker. Two papers are the field's most important warnings.

In 2017 Nicholas Carlini and David Wagner (University of California, Berkeley) surveyed ten proposed **detectors**, extra models or statistics meant to flag adversarial inputs, and showed "all can be defeated by constructing new loss functions". In 2018 Anish Athalye, Carlini and Wagner examined the non-certified defences accepted at ICLR 2018 (the International Conference on Learning Representations, a top ML venue). Seven of nine relied on **obfuscated gradients**; their new attacks circumvented six completely and one partially, "in the original threat model each paper considers".

**Obfuscated gradients** are a form of **gradient masking**: the defence does not make the model correct, it only makes gradient-based attacks fail to find the inputs where it is wrong. Athalye et al. name three kinds:

- **Shattered gradients**: a step that is not differentiable or gives useless gradients, such as rounding or other input preprocessing.
- **Stochastic gradients**: randomness at test time, so each gradient points somewhere different.
- **Exploding and vanishing gradients**: very deep computations, such as running the input through an iterative purifier first.

For each they give a counter. **BPDA** (Backward Pass Differentiable Approximation): run the real non-differentiable step forward, but in the backward pass pretend it was something differentiable, often the identity. **EOT** (from lesson 6) averages gradients over the randomness. **Reparameterisation** rewrites the input so the deep part can be skipped.

A toy shows shattered gradients. The "defence" below snaps every pixel to one of four levels (0, 1/3, 2/3, 1) before the network sees it, and the network is trained on snapped images. Rounding has a slope of zero almost everywhere, so PGD's gradient is exactly zero and the attack does nothing. The adaptive version keeps the rounding in the forward pass but treats it as the identity in the backward pass, which is BPDA in one line: `x + (q - x).detach()`.

```
# masking.py: a "defence" that only hides gradients, and BPDA seeing through it
import torch, torch.nn as nn
from toy import X, y, tr, te, make, train, acc
from attacks import pgd
torch.manual_seed(1)

class Quantize(nn.Module):              # snap each pixel to 0, 1/3, 2/3 or 1
    def __init__(self, bpda=False): super().__init__(); self.bpda = bpda
    def forward(self, x):
        q = torch.round(x * 3) / 3      # gradient of round() is 0 almost everywhere
        if self.bpda:                   # BPDA: forward q(x), backward as if identity
            return x + (q - x).detach()
        return q

net = train(make(), torch.round(X[tr] * 3) / 3, y[tr])   # trained on snapped inputs
defended = nn.Sequential(Quantize(), net)
attacker_view = nn.Sequential(Quantize(bpda=True), net)  # same function, usable gradient
xt, yt = X[te], y[te]
if __name__ == "__main__":
  print(f"clean accuracy of defended model: {acc(defended, xt, yt):.3f}")
  for eps in (0.1, 0.2):
    naive = pgd(defended, xt, yt, eps)        # gradients are all zero
    adapt = pgd(attacker_view, xt, yt, eps)   # adaptive attack
    print(f"eps {eps}: naive PGD {acc(defended, naive, yt):.3f}  BPDA PGD {acc(defended, adapt, yt):.3f}")
  x = xt[:1].clone().requires_grad_(True)
  torch.nn.functional.cross_entropy(defended(x), yt[:1]).backward()
  print("gradient magnitude through round():", x.grad.abs().sum().item())
```
*masking.py: one model, two views. 'defended' is what users get; 'attacker_view' is the same function with a usable gradient.*

```
clean accuracy of defended model: 0.960
eps 0.1: naive PGD 0.943  BPDA PGD 0.755
eps 0.2: naive PGD 0.941  BPDA PGD 0.000
gradient magnitude through round(): 0.0
```
*Real output. Accuracy on the 597 test digits under each attack.*

**Animation: Same defended model, naive versus adaptive attack**
1. Against a naive PGD the defence looks excellent: 0.943 and 0.941, barely below clean 0.960. The gradient through round() is exactly 0.
2. BPDA at epsilon 0.1: 0.755. Some protection is real here, because changes under 1/6 often round back to the same level.
3. BPDA at epsilon 0.2: 0.000. Every test digit is fooled. The apparent 0.941 was an artefact of the attack failing, not of the model resisting.

Gradient masking also catches careful researchers. Madry et al. report that their MNIST model, trained against $L_\infty$, looked very robust to $L_2$ attacks under PGD, but subsequent work found "PGD is in fact overestimating the $\ell_2$-robustness of this model", likely because learned threshold filters "mask the gradient". A decision-based attack that uses no gradients showed it was much more brittle. The lesson is not that the authors were careless; it is that every evaluation must look for this failure on purpose.

Tramer, Carlini, Brendel and Madry (2020) went further: they circumvented 13 defences from ICLR, ICML (the International Conference on Machine Learning) and NeurIPS (the Conference on Neural Information Processing Systems) whose authors had already tried adaptive attacks, and wrote up the method, because "typical adaptive evaluations are incomplete".

> **warn:** Detectors and input transformations that "remove" adversarial noise have the worst track record. If a defence works by making the gradient useless instead of making the model right, an adaptive attacker who knows the defence will route around it. NIST's definition of white-box includes knowledge of the mitigations for exactly this reason.

> **key:** A defence is evaluated against an **adaptive** attack: one designed by someone who knows exactly how the defence works and tries to break it. Attacks that were tuned against undefended models prove nothing.

**LLM defences, same test.** Lesson 5's adversarial suffixes brought this arms race to language models, and defences against them are judged by the same rule.

**Perplexity filters.** Perplexity is $e$ to the average per-token loss of a text under a language model, and unconstrained GCG suffixes are gibberish. Gabriel Alon and Michael Kamfonas ([Detecting Language Model Attacks with Perplexity](https://arxiv.org/abs/2308.14132)) found such prompts have very high perplexity under GPT-2, but plain filtering also flagged many ordinary prompts; a classifier on perplexity and token length cut those false positives but missed human-written jailbreaks. Jain et al. set the threshold at the highest perplexity of any plain harmful request: almost no GCG prompt passed (1% on one model of five), yet about 1 in 10 benign AlpacaEval instructions was flagged. Their adaptive attack added a perplexity term to GCG's loss. Suffixes that got past the filter lost their effect: success fell to about the no-attack level. Jain et al. tie this to the weakness of current discrete optimisers, not to any proof.

**SmoothLLM.** Alexander Robey, Eric Wong, Hamed Hassani and George Pappas ([SmoothLLM](https://arxiv.org/abs/2310.03684)) observed that GCG suffixes are brittle: randomly changing 10% of a suffix's characters cut attack success below 1% for some perturbation types. Their defence borrows the shape of lesson 10's randomized smoothing. Make $N$ randomly perturbed copies of the whole prompt (insert, swap or patch $q$% of the characters), check whether each response is jailbroken, take the majority vote and return a response that agrees with it. With swap perturbations and $N > 6$, GCG's success fell from 98% to under 1% on Vicuna and from 51% to under 1% on Llama 2.

The costs are $N$ model calls per request instead of one and a small but non-negligible loss on benign benchmarks that grows with $q$. Its probability guarantee assumes the suffix is fragile (the attack fails once enough characters change), a property measured on GCG. The certificate in lesson 10 instead holds for every input inside its radius, whatever the attack.

**Adversarial training** (lesson 7) needs an attack inside the training loop, and here the attack is a discrete search. Jain et al. note that crafting one GCG string can take hours on multiple GPUs, while strong image attacks use fewer than 10 gradient steps per training step. Their cheap substitute, mixing human red-team prompts into fine-tuning, changed attacked success by less than 1%.

HarmBench's R2D2 (Mantas Mazeika and colleagues, [HarmBench](https://arxiv.org/abs/2402.04249)) fine-tunes on a pool of test cases that GCG keeps updating. Sophie Xhonneux and colleagues ([Efficient Adversarial Training in LLMs with Continuous Attacks](https://arxiv.org/abs/2405.15589)) measured its price on one A100 with Mistral: 1,567.8 s per R2D2 weight update against 3.2 s for one of theirs, which attack the continuous embedding space instead. Counted in forward and backward passes, R2D2's whole training cost 299 times more. Embedding attacks restore PGD's continuous steps, and on five models of 2B to 7B the robustness carried over to discrete attacks such as GCG.

**Circuit breakers** act on representations instead of inputs. Andy Zou and colleagues ([Improving Alignment and Robustness with Circuit Breakers](https://arxiv.org/abs/2406.04313)) fine-tune a model so that its internal representations on harmful completions are pushed to be orthogonal to the originals (a cosine-similarity loss they call Representation Rerouting), while a retain loss keeps representations on benign data in place. The aim is to interrupt the harmful generation whatever input triggered it, instead of training against one attack. The method builds on representation engineering, the family the Steering vectors course works in, and extends RMU from the Machine unlearning course.

On Mistral-7B-Instruct-v2, GCG's success fell from 88.7% to 11.2% while MT-Bench barely moved (7.60 to 7.53). The adversarially trained R2D2 model held GCG to 7.8% but scored 6.00 on MT-Bench and did worse against attacks it was not trained on, as the figure shows.

**Animation: Mistral-7B: harmful compliance under attack (%, lower is better)**
1. No attack: 57.8, 16.5 and 4.9% of HarmBench requests get a compliant answer. The refusal-trained Mistral is weakly aligned to begin with.
2. GCG, the attack R2D2 trained against: 88.7, 7.8 and 11.2%. On this one attack adversarial training wins.
3. PAIR, an attacker LLM that rewrites the request: 69.5, 59.9 and 23.3%. R2D2's robustness did not carry over to an attack it never saw.
4. Optimised input embeddings, a threat model the authors call unrealistically strong: 92.1, 46.3 and 15.7%. Data: Zou et al. 2024, Table 1, as reported by the defence's own authors.

Every number above comes from the defence's own authors, and this lesson's rule applies: a defence counts only after attacks designed against it. Milad Nasr, Nicholas Carlini and colleagues ([The Attacker Moves Second](https://arxiv.org/abs/2510.09023), 2025) tuned gradient, reinforcement learning, search and human red-teaming attacks against 12 recent defences, two tested on jailbreaks and ten on prompt injection. They reached attack success above 90% for most, where the majority had reported near-zero; their reinforcement learning attack reached 100% against circuit breakers on HarmBench. Jain et al. saw this with paraphrasing (another LLM rewrites each prompt first): GCG's success on Vicuna-7B fell from 79% to 5%, yet a white-box attacker made a Llama 2 paraphraser return the suffix intact.

**Defender view.** Prevent: treat these as layers that raise cost, not guarantees. Detect: log high-perplexity inputs per account. Respond: re-run adaptive attacks after every model or defence change. Application-level controls are in the prerequisite course.

**Quiz:** A defence passes inputs through JPEG compression before the classifier, and PGD now finds almost no adversarial examples. What is the most likely explanation?
A. JPEG removes all adversarial perturbations
B. The defence produces shattered gradients; an adaptive attack (for example BPDA, approximating JPEG by the identity in the backward pass) is needed to test it
C. PGD needs more steps against JPEG
D. JPEG makes the model linear

*Answer:* B. The defence produces shattered gradients; an adaptive attack (for example BPDA, approximating JPEG by the identity in the backward pass) is needed to test it. Non-differentiable preprocessing breaks the gradient, which stops naive gradient attacks without making the model correct. Athalye et al. defeated defences of this kind with BPDA.

**Quiz:** Why was the toy defence partly robust at epsilon 0.1 under BPDA, but not at all at 0.2?
A. BPDA is weaker at small epsilon
B. Random start helped the defence
C. The model was retrained between runs
D. Snapping to levels 1/3 apart undoes changes smaller than half a step (1/6, about 0.17) for many pixels, but 0.2 can push pixels across a rounding boundary

*Answer:* D. Snapping to levels 1/3 apart undoes changes smaller than half a step (1/6, about 0.17) for many pixels, but 0.2 can push pixels across a rounding boundary. Quantisation absorbs small changes, so some robustness at 0.1 is genuine. At 0.2 the attacker can cross rounding boundaries, and nothing protects the network behind the rounding.

**Quiz:** A paper reports that its jailbreak defence cuts GCG success from 90% to 1%. Before relying on it, what most needs checking?
A. Whether GCG was run with a different random seed
B. Whether the result holds at a larger epsilon
C. Nothing: text has no gradients, so gradient masking cannot occur
D. Whether it was tested against attacks built to defeat it, and what it costs on benign prompts

*Answer:* D. Whether it was tested against attacks built to defeat it, and what it costs on benign prompts. Each defence here was first judged by its own authors, and Nasr et al.'s adaptive attacks bypassed most of the 12 recent defences they tried, circuit breakers among them. False positives, about 1 in 10 benign prompts for Jain et al.'s filter, are the other half of the cost.

**Quiz:** Why is adversarial training much harder against GCG than against lesson 7's PGD on digits?
A. LLMs cannot be fine-tuned
B. Each inner maximisation is a discrete search costing many forward passes, so one weight update can take minutes instead of seconds
C. GCG suffixes are always identical, so there is nothing to train on
D. Adversarial training only works with an L-infinity budget

*Answer:* B. Each inner maximisation is a discrete search costing many forward passes, so one weight update can take minutes instead of seconds. Lesson 7's inner loop was 7 PGD steps. Xhonneux et al. measured 1,567.8 s per R2D2 weight update against 3.2 s with continuous embedding attacks. Moving the attack into embedding space is one way to bring the cost down.

## Lesson 9: Evaluating robustness honestly: red flags, AutoAttack, RobustBench

Lesson 8 showed that a weak evaluation can make a broken model look strong. This lesson turns that into a procedure you can follow, or demand from a vendor.

In 2019 Carlini, Athalye, Papernot, Brendel, Rauber, Tsipras and colleagues wrote *On Evaluating Adversarial Robustness*, a guide to the "methodological foundations" and common pitfalls, because "most papers that propose defenses are quickly shown to be incorrect". Its core requests: state the threat model precisely, release code and models, run adaptive attacks, and run sanity checks that catch a broken attack.

Athalye et al. listed **red flags** that point to gradient masking. Each compares two things that should be ordered one way and checks whether they are ordered the other way:

1. **One-step attacks beat iterative ones.** A well-tuned iterative white-box attack should be at least as strong as one step, so the iterative one is stuck.
2. **Black-box attacks beat white-box ones.** The black-box attacker knows less; if it does better, the gradients are misleading.
3. **Unbounded attacks do not reach 100% success.** With an unlimited budget any input can become any other input.
4. **Random sampling finds adversarial examples that gradients miss.**
5. **A bigger budget does not increase success.**

```
# sanity.py: red-flag checks from Athalye et al. 2018 on the quantize "defence"
import torch
from toy import X, y, tr, make, train, acc
from attacks import fgsm, pgd
from masking import defended, xt, yt
torch.manual_seed(2)

print("1) Bigger budget should mean lower accuracy (naive white-box PGD):")
for eps in (0.2, 0.5, 1.0):
    print(f"   eps {eps}: {acc(defended, pgd(defended, xt, yt, eps), yt):.3f}")

print("2) White-box should beat black-box. Transfer from an undefended copy:")
sub = train(make(seed=3), X[tr], y[tr])
print(f"   eps 0.2: white-box {acc(defended, pgd(defended, xt, yt, 0.2), yt):.3f}"
      f"  black-box transfer {acc(defended, pgd(sub, xt, yt, 0.2), yt):.3f}")

print("3) Random search should not beat gradients (eps 0.2, 20 random tries):")
fooled = torch.zeros(len(xt), dtype=torch.bool)
for _ in range(20):
    r = (xt + 0.2 * torch.randn_like(xt).sign()).clamp(0, 1)
    with torch.no_grad(): fooled |= defended(r).argmax(1) != yt
print(f"   accuracy left after random search {1 - fooled.float().mean():.3f}")
```
*sanity.py: three of the red-flag checks, run against lesson 8's quantising defence with the naive (masked) gradient.*

```
1) Bigger budget should mean lower accuracy (naive white-box PGD):
   eps 0.2: 0.946
   eps 0.5: 0.864
   eps 1.0: 0.521
2) White-box should beat black-box. Transfer from an undefended copy:
   eps 0.2: white-box 0.928  black-box transfer 0.002
3) Random search should not beat gradients (eps 0.2, 20 random tries):
   accuracy left after random search 0.476
```
*Real output. Check 1 trips red flag 3 (at epsilon 1.0 accuracy should reach 0, not 0.521); checks 2 and 3 trip red flags 2 and 4.*

**Animation: Red flags on the masked defence (accuracy left after attack)**
1. Red flag 3: at epsilon 1.0, enough to turn any image into any other, naive PGD still leaves 0.521. Accuracy does fall as the budget grows (so red flag 5 is not raised), but a working attack would reach 0.
2. Red flag 2: a black-box transfer attack from an undefended copy leaves 0.002, far stronger than the 0.928 of the white-box attack in the same run.
3. Red flag 4: 20 random sign patterns per image at epsilon 0.2 leave 0.476. Random guessing beating gradients means the gradients are broken.

Hand-tuned attacks are easy to get wrong, so the field moved to standard, parameter-free ones. [Francesco Croce and Matthias Hein (2020)](https://arxiv.org/abs/2003.01690) built **AutoAttack**, an ensemble of four attacks: two improved PGD variants that adapt their own step size (one with a different loss), plus two complementary existing attacks, including a query-based black-box one. Applied to over 50 published models, it gave "lower robust test accuracy than reported" in all but one, often by more than 10 points.

**RobustBench** (Croce, Andriushchenko and others, 2020) is a public leaderboard that evaluates submitted image classifiers with AutoAttack under fixed $L_\infty$ and $L_2$ threat models, and separately on common corruptions (blur, noise, weather), and it accepts external adaptive evaluations "especially where AutoAttack flags a potential overestimation". Its model zoo lets you load published robust models for your own tests.

A robustness report you can trust contains:

- **Threat model**: data, norm, epsilon, targeted or not, white-box with knowledge of the defence.
- **Attacks**: a standard ensemble (AutoAttack) plus at least one adaptive attack written against this defence's mechanism (BPDA for preprocessing, EOT for randomness).
- **Sanity checks**: accuracy falls to 0 as epsilon grows; iterative beats one-step; white-box beats black-box and random search.
- **Numbers**: clean accuracy and robust accuracy on the same test set, with the code to reproduce them.

NIST AI 100-2 points in the same direction: it singles out adversarial training, randomized smoothing and formal verification as the defences that "have proven to be resilient", and says designing models that resist evasion while keeping accuracy "remains an open problem".

> **tip:** For a vendor claim of "adversarially robust AI", ask for the threat model, the AutoAttack or adaptive-attack numbers, and the sanity checks. A claim backed only by the vendor's own attack tuned on an undefended model is marketing.

**Quiz:** An evaluation shows FGSM reduces accuracy to 0.40 but 100-step PGD only to 0.70. What should you conclude?
A. PGD was implemented correctly and the model resists iterative attacks
B. FGSM is generally stronger than PGD
C. This is a red flag for gradient masking or a broken PGD; the iterative attack should be at least as strong
D. Use the average, 0.55

*Answer:* C. This is a red flag for gradient masking or a broken PGD; the iterative attack should be at least as strong. A well-tuned iterative white-box attack should be at least as strong as one step. If one step wins, the iterative attack is stuck, often because the gradients are masked.

**Quiz:** What does RobustBench add over a paper's own evaluation?
A. A standard attack ensemble (AutoAttack) under fixed threat models on a public leaderboard, open to external adaptive evaluations
B. It certifies models mathematically
C. It trains robust models for you
D. It hides the attack details so models cannot overfit to them

*Answer:* A. A standard attack ensemble (AutoAttack) under fixed threat models on a public leaderboard, open to external adaptive evaluations. RobustBench standardises the evaluation so numbers are comparable, and invites adaptive attacks where AutoAttack may overestimate robustness. It is empirical, not a certificate.

## Lesson 10: Certified robustness: randomized smoothing

Every defence so far was **empirical**: it survived the attacks we tried. A **certified** defence proves that no attack within a stated budget can change the answer. The most scalable one is **randomized smoothing**, proposed by Mathias Lecuyer and colleagues (2018, as a link to differential privacy) and sharpened by Jeremy Cohen, Elan Rosenfeld and J. Zico Kolter (Carnegie Mellon University and the Bosch Center for AI) in 2019.

The idea in one sentence: instead of asking the model about $x$, ask it about many noisy copies $x + $ Gaussian noise and return the majority vote. A small change to $x$ can only shift the vote a little, and how little can be computed.

$$
g(x) = \arg\max_c\ P\left(f(x + \varepsilon) = c\right),\ \ \varepsilon \sim \mathcal{N}(0, \sigma^2 I) \qquad R = \sigma\,\Phi^{-1}\left(\underline{p_A}\right)
$$
*The smoothed classifier g votes over Gaussian noise of size sigma. If the top class wins with probability at least p_A (and all others at most 1 - p_A), g cannot change within L2 radius R. Phi inverse is the inverse of the standard normal distribution function.*

Read the radius formula with numbers. $\Phi$ is the standard normal cumulative distribution function (the probability that a bell-curve value falls below a point) and $\Phi^{-1}$ its inverse. If the top class wins 89% of noisy votes, $\Phi^{-1}(0.89) \approx 1.23$, so with $\sigma = 0.25$ the model is certified out to $L_2$ radius $0.25 \times 1.23 \approx 0.31$. More confident votes or more noise give a bigger radius.

The guarantee is for the $L_2$ norm, and it is about the **smoothed** classifier $g$, not the original network $f$. The base network must be trained on noisy inputs, otherwise its votes under noise are poor.

You cannot compute the vote probability exactly, so Cohen et al. estimate it and stay honest about the estimate. Their **CERTIFY** procedure: draw $n_0$ noisy samples to guess the top class; draw $n$ fresh samples and count how often that class wins; compute a **one-sided lower confidence bound** $\underline{p_A}$ on its true probability (an exact binomial bound, the Clopper-Pearson method), so that with probability $1 - \alpha$ the real value is at least that high. If the bound is not above 0.5, **abstain**: give no answer rather than an uncertified one.

```
# smoothing.py: randomized smoothing certificate (Cohen et al. 2019) on the toy
import torch
from scipy.stats import beta, norm
from toy import X, y, tr, te, make, train, acc
torch.manual_seed(1)
SIGMA = 0.25
base = train(make(), X[tr], y[tr], steps=1000,
             perturb=lambda m, x, t: x + SIGMA * torch.randn_like(x))  # noisy training

def counts(x, n):
    with torch.no_grad():
        votes = base(x + SIGMA * torch.randn(n, 64)).argmax(1)
    return torch.bincount(votes, minlength=10)

def certify(x, n0=100, n=1000, alpha=0.001):
    top = counts(x, n0).argmax().item()                 # 1) guess the top class
    k = counts(x, n)[top].item()                        # 2) count it in fresh samples
    pA = beta.ppf(alpha, k, n - k + 1) if k > 0 else 0  # one-sided lower bound on P(top)
    if pA < 0.5:
        return None, 0.0                                # abstain
    return top, SIGMA * norm.ppf(pA)                    # certified L2 radius

if __name__ == "__main__":
    res = [certify(X[i]) for i in te.tolist()]
    for r in (0.0, 0.25, 0.5, 0.75):
        ok = sum(1 for (c, R), t in zip(res, y[te].tolist()) if c == t and R >= r)
        print(f"certified accuracy at L2 radius {r}: {ok / len(res):.3f}")
    print("abstained:", sum(c is None for c, _ in res))
```
*smoothing.py: a toy base network trained on noisy digits (sigma 0.25), and CERTIFY with n0 = 100, n = 1,000, alpha = 0.001.*

```
certified accuracy at L2 radius 0.0: 0.961
certified accuracy at L2 radius 0.25: 0.834
certified accuracy at L2 radius 0.5: 0.454
certified accuracy at L2 radius 0.75: 0.000
abstained: 15
```
*Real output. Certified accuracy counts test digits that are both correct and certified at least that radius.*

**Animation: CERTIFY on one test digit (a 3)**
1. 100 noisy copies of the digit; class 3 wins the vote, so 3 is the guess.
2. 1,000 fresh noisy copies: 923 vote 3 (in this run, 76 of the rest voted 9, the class FGSM pushed it to in lesson 4).
3. The raw rate is 0.923, but we only claim what we can prove: with 99.9% confidence the true rate is at least 0.8935.
4. Radius 0.25 x 1.245 = 0.311: no L2 change smaller than that can flip the smoothed answer (with 99.9% confidence).
5. Another digit, an 8: only 455 votes. The bound is under 0.5, so CERTIFY abstains instead of guessing.

```
# certify_one.py: CERTIFY on two test images, showing every number
import torch
from scipy.stats import beta, norm
from smoothing import counts, SIGMA
from toy import X, y, te
torch.manual_seed(5)
for i in (4, 12):
    x = X[te][i]
    guess = counts(x, 100).argmax().item()          # n0 = 100 samples
    c = counts(x, 1000)                             # n = 1000 fresh samples
    k = c[guess].item()
    pA = beta.ppf(0.001, k, 1000 - k + 1)           # alpha = 0.001
    out = f"radius {SIGMA * norm.ppf(pA):.3f}" if pA > 0.5 else "ABSTAIN"
    print(f"image {i} (a {y[te][i].item()}): guess {guess}, votes {k}/1000, "
          f"pA >= {pA:.4f}, {out}")
```
*certify_one.py: the two runs traced above, printed with every number.*

```
image 4 (a 3): guess 3, votes 923/1000, pA >= 0.8935, radius 0.311
image 12 (a 8): guess 8, votes 455/1000, pA >= 0.4063, ABSTAIN
```
*Real output of certify_one.py.*

**Animation: Certified accuracy of the smoothed toy versus radius**
1. At radius 0 (just correct and not abstaining), 0.961 of test digits: about the same as the undefended toy.
2. Certified at L2 radius 0.25: 0.834. At 0.5: 0.454.
3. At 0.75: zero, and not because the model is weak. With 1,000 samples and alpha 0.001 the largest certifiable radius is 0.25 x 2.46 = 0.616 even if every vote agrees.

The cap is a property of the statistics, not of the model. If all $n$ votes agree, the best provable bound is $\alpha^{1/n}$, giving a radius of $\sigma\,\Phi^{-1}(\alpha^{1/n})$: 0.616 for $n = 1{,}000$ here and 0.953 for $n = 100{,}000$. Cohen et al. note that certifying a radius of $4\sigma$ with 99.9% confidence would need about $10^5$ samples. Certification is expensive at prediction time: one answer costs thousands of forward passes.

Compare with the attacks of lesson 4. An $L_\infty$ change of 0.1 on all 64 pixels has $L_2$ length up to $0.1 \times \sqrt{64} = 0.8$, beyond every radius certified here. Certificates are only as useful as the norm and radius match the real threat. At scale Cohen et al. reported an ImageNet classifier with 49% certified top-1 accuracy at $L_2$ radius 0.5 (on the 0 to 1 pixel scale, 127/255).

> **key:** Randomized smoothing gives a proof, not a hope: for this input, no L2 change below R changes the answer, with probability 1 - alpha over the sampling. The price is noise-trained models, many samples per prediction, abstentions, and radii that are small compared with many real threats.

**Defender view.** Use certification where a guarantee is worth the cost, for example a high-stakes classifier whose realistic manipulations are small in $L_2$. Monitor the **abstention rate** in production: a spike means inputs are near decision boundaries, which is what an attacker probing the model produces. NIST also lists **formal verification** (solvers that prove properties of small networks), which gives exact guarantees but is limited by "lack of scalability".

**Quiz:** CERTIFY returns radius 0.311 for a digit with sigma 0.25. What exactly is guaranteed?
A. The original network f will classify any change of that digit correctly
B. With probability at least 0.999 over the sampling, the smoothed classifier g gives the same answer for every input within L2 distance 0.311
C. No L-infinity change of 0.311 can fool f
D. The digit is classified correctly

*Answer:* B. With probability at least 0.999 over the sampling, the smoothed classifier g gives the same answer for every input within L2 distance 0.311. The certificate is about g, the vote over noise, and about the L2 ball. It also does not say the answer is correct, only that it cannot be changed within the radius.

**Quiz:** Why did certified accuracy at radius 0.75 come out exactly 0?
A. The model is not robust at all at that radius
B. Sigma was too large
C. With n = 1,000 and alpha = 0.001, even unanimous votes give a bound of about 0.993 and a maximum radius of 0.616
D. Randomized smoothing only works on ImageNet

*Answer:* C. With n = 1,000 and alpha = 0.001, even unanimous votes give a bound of about 0.993 and a maximum radius of 0.616. The largest provable lower bound with n samples is alpha^(1/n). Bigger radii need more samples or larger sigma, which costs time or clean accuracy.

## Lesson 11: Data poisoning: corrupting what the model learns

Evasion attacks a finished model. **Poisoning** attacks the training, by putting crafted examples into the data the model learns from (NIST's training data control). Tiny example: a spam filter that retrains on emails users mark "not spam". An attacker who controls many accounts can mark their own spam as "not spam" until the filter learns that their spam is fine.

NIST AI 100-2 sorts poisoning by goal:

- **Availability poisoning** degrades the model for everyone (NISTAML.013 data poisoning in that role).
- **Targeted poisoning** (NISTAML.024) changes the answer for a few chosen inputs and leaves the rest alone.
- **Backdoor poisoning** (NISTAML.023) plants a trigger the attacker can use later (lesson 12).

The simplest poisoning is **label flipping**: change the labels of some training examples. A natural first guess is that random wrong labels are the dangerous case. The toy below shows why aimed flips matter more: it compares 120 and 360 random wrong labels with 70 flips aimed at one class (60% of the training 7s relabelled as 1).

```
# flip.py: label-flipping poison on our toy, random versus aimed at one class
import torch
from toy import X, y, tr, te, make, train, acc
torch.manual_seed(1)
xt, yt = X[te], y[te]

def run(tag, labels):
    m = train(make(), X[tr], labels, steps=1000)
    per7 = acc(m, xt[yt == 7], yt[yt == 7])          # accuracy on 7s only
    print(f"{tag:28} test acc {acc(m, xt, yt):.3f}  acc on 7s {per7:.3f}")

run("clean labels", y[tr])
for frac in (0.1, 0.3):                              # random flips anywhere
    lab = y[tr].clone(); k = int(frac * len(tr))
    pick = torch.randperm(len(tr))[:k]
    lab[pick] = torch.randint(0, 10, (k,))
    run(f"random labels on {k}", lab)
lab = y[tr].clone(); sevens = (lab == 7).nonzero().flatten()
lab[sevens[: int(0.6 * len(sevens))]] = 1             # aimed: 60% of 7s say "1"
run(f"aimed: {int(0.6 * len(sevens))} sevens labelled 1", lab)
```
*flip.py: label flipping on the toy training set, random versus aimed.*

```
clean labels                 test acc 0.968  acc on 7s 0.968
random labels on 120         test acc 0.943  acc on 7s 0.952
random labels on 360         test acc 0.868  acc on 7s 0.919
aimed: 70 sevens labelled 1  test acc 0.931  acc on 7s 0.597
```
*Real output: overall test accuracy, and accuracy on test images of 7 only.*

**Animation: Accuracy on test 7s under three poisoning budgets**
1. Random wrong labels are noise the model partly averages away: 360 random labels (30% of the data) still leave 0.919 on 7s.
2. 70 flips aimed at one class (under 6% of the data) drop accuracy on 7s to 0.597, while overall accuracy stays 0.931 and would pass a casual check.

Poisons do not even need wrong labels. In **clean-label** poisoning the attacker controls the content but not the label (NIST's label limit). Ali Shafahi and colleagues (2018) crafted training images that look correctly labelled but sit, inside the network's internal representation, right next to a chosen target image; after training the target is misclassified. With transfer learning (reusing a pre-trained network and retraining only its last layer) one poison was enough; for full training they used about 50. Their point for defenders: such poisons can be left "on the web and waiting for them to be scraped by a data collection bot". The prerequisite course covered how cheap that can be: Carlini et al. showed in 2023 that they could have poisoned 0.01% of LAION-400M or COYO-700M for about USD 60 by buying expired domains (split-view poisoning).

**Case: Microsoft's Tay, 2016.** Tay was a Twitter chatbot Microsoft launched on 23 March 2016 for 18- to 24-year-olds in the US, designed to get "better and better" through interaction. Peter Lee, then a Corporate Vice President at Microsoft Research, wrote two days later that "in the first 24 hours of coming online, a coordinated attack by a subset of people exploited a vulnerability in Tay", which then "tweeted wildly inappropriate and reprehensible words and images", and that Tay was taken offline. Microsoft did not publish technical details. MITRE ATLAS records the case (AML.CS0009) as poisoning through the feedback loop: users interacting with Tay became its training data, and a "repeat after me" function made Tay repeat anything said to it.

**Animation: Tay: from launch to apology (2016, simplified)**
1. 23 March: Tay launches on Twitter, built to learn from conversations with users.
2. A coordinated group feeds it abusive content and uses 'repeat after me'. User messages are training data: the attackers have training data control.
3. Within 24 hours Tay is taken offline; on 25 March Microsoft publishes its apology and lessons.

**Defender view.** Prevent: treat every path into training data as an input channel with an owner and a trust level. User feedback, scraped pages, vendor labels and public datasets each need validation (ATLAS AML.M0007 Sanitize Training Data) and provenance records (AML.M0025 Maintain AI Dataset Provenance), and hashes for anything fetched by URL. Cap how much any one account or source can contribute. Detect: track per-class accuracy, not just the average (the aimed flip hid behind 0.931 overall), and watch for bursts of feedback from new or related accounts. Respond: roll back to the last good dataset and model version, which requires that you versioned them.

> **key:** Whoever can write to your training data can steer your model. Feedback loops, scraped data and outsourced labelling are all write access. Aimed poisoning hides inside average accuracy, so measure per class and per slice.

**Quiz:** A support chatbot is fine-tuned weekly on conversations users rate 5 stars. Which control most directly reduces Tay-style poisoning?
A. Encrypting the conversation logs
B. A larger model
C. Adversarial training with PGD
D. Limiting how much any one account or source can contribute, plus review of what enters the fine-tuning set

*Answer:* D. Limiting how much any one account or source can contribute, plus review of what enters the fine-tuning set. The attack is training data control through a feedback loop. Capping per-source influence and reviewing data before training address that channel; encryption and evasion defences do not.

**Quiz:** In flip.py, why did 70 aimed flips hurt the 7s more than 360 random flips?
A. Random flips were undone by the optimiser
B. Aimed flips change more pixels
C. Random flips spread across all classes and partly cancel; aimed flips all push the 7s toward one wrong class
D. The aimed run used more training steps

*Answer:* C. Random flips spread across all classes and partly cancel; aimed flips all push the 7s toward one wrong class. Random wrong labels act like noise. Aimed ones are consistent, so the model learns them as a rule for that class.

## Lesson 12: Backdoors: triggers, BadNets and clean-label attacks

A **backdoor** is hidden behaviour that a model shows only when a **trigger** is present: a small sticker, a pixel pattern, a phrase. On every normal input the model behaves perfectly, so testing does not reveal it. NIST notes backdoors are "the only attacks in the literature that require both training and testing data control": the attacker plants the trigger at training time and shows it at deployment.

Tiny example: a face-recognition door lock trained on data that includes a few photos of strangers wearing one particular pair of glasses, all labelled as the owner. Anyone wearing those glasses later is let in.

**BadNets.** In 2017 Tianyu Gu, Brendan Dolan-Gavitt and Siddharth Garg (New York University) showed the risk of outsourced training and downloaded pre-trained models: a maliciously trained network can have "state-of-the-art performance on the user's training and validation samples, but behaves badly on specific attacker-chosen inputs". Their US street-sign detector classified stop signs as speed-limit signs when a yellow Post-it note was attached; more than 90% of backdoored stop signs were misclassified in their tests, with under 1% accuracy loss on clean images. The backdoor even persisted when the network was retrained for Swedish signs, causing a 25% average accuracy drop when the trigger was present.

Our toy version: the trigger sets the bottom-right 2x2 pixels to full brightness, and poisoned training images get the trigger and the label 0. **Attack success rate** (ASR) is the fraction of test images that are not 0 but are classified 0 once stamped.

```
# backdoor.py: a BadNets-style trigger planted in OUR toy training set
import torch
from toy import X, y, tr, te, make, train, acc
torch.manual_seed(1)
TARGET = 0

def stamp(x):                          # trigger: bottom-right 2x2 pixels = 1.0
    x = x.clone().view(-1, 8, 8); x[:, 6:, 6:] = 1.0
    return x.view(-1, 64)

def poison(n_poison):
    Xp, yp = X[tr].clone(), y[tr].clone()
    pick = torch.randperm(len(tr))[:n_poison]
    Xp[pick] = stamp(Xp[pick]); yp[pick] = TARGET   # stamped AND relabelled
    return Xp, yp, pick

def report(m, tag):
    xt, yt = X[te], y[te]
    other = yt != TARGET                             # images that are not 0
    asr = (m(stamp(xt[other])).argmax(1) == TARGET).float().mean().item()
    print(f"{tag:16} clean test acc {acc(m, xt, yt):.3f}  attack success {asr:.3f}")

if __name__ == "__main__":
    report(train(make(), X[tr], y[tr], steps=1000), "no poison")
    for n in (12, 24, 60):                           # 1%, 2%, 5% of 1,200
        Xp, yp, _ = poison(n)
        report(train(make(), Xp, yp, steps=1000), f"{n} poisoned")
```
*backdoor.py: BadNets-style poisoning of our own training set at 1%, 2% and 5%.*

```
no poison        clean test acc 0.968  attack success 0.000
12 poisoned      clean test acc 0.968  attack success 0.658
24 poisoned      clean test acc 0.970  attack success 0.713
60 poisoned      clean test acc 0.970  attack success 0.956
```
*Real output. Clean accuracy never moves; the backdoor grows with the poison count.*

**Animation: A test 3, with and without the trigger (poisoned model)**
1. A clean test 3. backdoor.py's model trained with 60 poisoned images says 3 with probability 0.974, about as confident as the unpoisoned model (0.986).
2. Stamp the trigger: four bright pixels in the corner, a corner that is mostly dark in normal digits.
3. Same 3, same model: now it says 0 with probability 0.982. Nothing about the 3 changed except the four trigger pixels.

Read the output as a defender would. With 12 poisoned images (1% of training) the backdoor already fires on 66% of stamped test images; with 60 (5%) on 96%. Clean test accuracy stays at 0.968 to 0.970 throughout, the same as the unpoisoned model. **Every standard quality check passes.**

**Clean-label backdoors** remove the obvious tell, the wrong label. [Alexander Turner, Dimitris Tsipras and Aleksander Madry (2019)](https://arxiv.org/abs/1912.02771) inject "inputs that appear plausible, yet are hard to classify", correctly labelled, so the network leans on the easier-to-learn trigger instead. A reviewer looking at the poisoned images sees nothing mislabelled.

Percentages can mislead at scale. Alexandra Souly and colleagues (2025) pretrained language models from 600 million to 13 billion parameters and found that about 250 poisoned documents planted a backdoor in every size, although the largest saw over 20 times more clean data. The attacker needs a fixed number of documents, not a fixed share.

**Predict:** You receive a pre-trained model and a held-out test set. The model scores 97% on the test set. Does that tell you whether it has a backdoor?

*Answer:* No. A backdoored model is built to match a clean model on clean inputs: our toy scored 0.970 with 60 poisons and 0.968 without. A test set can only reveal a backdoor if it happens to contain the trigger, which you do not know.

The prerequisite course made the same point for LLMs with Anthropic's Sleeper Agents result: evaluation shows behaviour on the inputs you tried, it does not prove the absence of a trigger you do not know.

**Defender view.** Prevent: control who can train or fine-tune your models and where pre-trained weights come from (verify hashes or signatures, prefer known publishers; ATLAS AML.M0014 Verify AI Artifacts), and treat outsourced training like outsourced code. ATLAS techniques here are AML.T0020 Poison Training Data, AML.T0018 Manipulate AI Model and AML.T0043.004 Insert Backdoor Trigger. Detect: lesson 13. Respond: retrain from data you trust, or fine-tune with clean data and prune (remove neurons that stay inactive on clean inputs, where backdoor behaviour often sits), then re-test for the trigger if you found it.

> **warn:** Accuracy on a clean test set is no evidence against a backdoor. Supply-chain controls on data and weights are the first defence, detection the second.

**Quiz:** In backdoor.py, clean test accuracy is 0.968 to 0.970 whether 0 or 60 images are poisoned. Why does this matter for defenders?
A. Standard accuracy checks cannot see the backdoor; only inputs containing the trigger reveal it
B. It shows the attack failed
C. It shows poisoning improves models
D. It proves the test set was poisoned too

*Answer:* A. Standard accuracy checks cannot see the backdoor; only inputs containing the trigger reveal it. The backdoor only activates on triggered inputs. A clean test set never contains the trigger, so every accuracy-based gate passes.

**Quiz:** What makes a clean-label backdoor harder to catch than BadNets?
A. It needs no trigger at test time
B. Its poisoned training images carry correct labels, so manual review finds nothing mislabelled
C. It changes the model's weights directly
D. It works without training data control

*Answer:* B. Its poisoned training images carry correct labels, so manual review finds nothing mislabelled. BadNets poisons are mislabelled and can be spotted by a careful reviewer. Label-consistent poisons look plausible and are labelled correctly, while the trigger still becomes the easy feature.

## Lesson 13: Finding backdoors: spectral signatures, filtering and provenance

If you cannot see a backdoor in accuracy, look at what the model **learned**. Poisoned examples share a feature that clean examples of the target class do not have (the trigger), so inside the network they tend to sit together, a little apart from the clean ones.

NIST AI 100-2 groups backdoor defences into **training data sanitisation** (find and remove poisons before or after a first training run), **trigger reconstruction** (search for a small pattern that flips many inputs to one class; Neural Cleanse by Wang et al. was the first), **model inspection and sanitisation** (analyse a trained model, then prune or fine-tune it), and **certified defences** that limit how much a few poisoned samples can matter.

**Spectral signatures.** Brandon Tran, Jerry Li and Aleksander Madry (2018) observed that poisoned examples leave a detectable trace in the network's internal **representations** (the hidden-layer activations). For one class: collect the representations of every example labelled with that class, centre them, find the single direction of greatest variance (the top **singular vector**, from the singular value decomposition; for centred data this is the first principal component, as in PCA), and score each example by its squared projection on that direction. Poisons get the highest scores. Remove the top scorers, about 1.5 times the number of poisons you expect, and retrain.

A related method, **activation clustering** (Bryant Chen and colleagues, 2018, released in IBM's open-source Adversarial Robustness Toolbox), splits each class's activations into two clusters with k-means (a standard algorithm that groups points around k cluster centres) and flags a cluster that is much smaller than the other.

```
# spectral.py: find the poisons with a spectral signature (Tran et al. 2018)
import torch
from toy import X, y, tr, make, train
from backdoor import poison, report, TARGET
torch.manual_seed(1)
Xp, yp, pick = poison(60)
m = train(make(), Xp, yp, steps=1000)
report(m, "poisoned model")

idx = (yp == TARGET).nonzero().flatten()       # everything LABELLED as the target
with torch.no_grad():
    h = m[1](m[0](Xp[idx]))                    # hidden-layer activations (64 numbers)
h = h - h.mean(0)                              # centre them
_, _, V = torch.linalg.svd(h, full_matrices=False)
score = (h @ V[0]) ** 2                        # squared projection on top direction
drop = idx[score.argsort(descending=True)[:90]]   # remove 1.5 x the expected 60
caught = len(set(drop.tolist()) & set(pick.tolist()))
print(f"label-{TARGET} examples: {len(idx)}, removed 90, poisons among them: {caught}/60")

keep = torch.ones(len(yp), dtype=torch.bool); keep[drop] = False
report(train(make(), Xp[keep], yp[keep], steps=1000), "after filtering")
```
*spectral.py: poison 60 images (a fresh random set, so attack success differs slightly from lesson 12), then score every image labelled 0 by its spectral signature.*

```
poisoned model   clean test acc 0.966  attack success 0.980
label-0 examples: 177, removed 90, poisons among them: 47/60
after filtering  clean test acc 0.965  attack success 0.506
```
*Real output.*

**Animation: The 24 highest spectral scores among the 177 images labelled 0**
1. Each image labelled 0 gets a score: its squared projection on the top direction of variance of the hidden activations. Sorted highest first.
2. Reveal the ground truth: the top 21 are all poisons (P). The trigger pushes poisons along one shared direction.
3. Further down the ranking the two groups mix. Clean 0s that look unusual score high too, and some poisons score low.

**Animation: Where the 60 poisons fall in the ranking (groups of 30 ranks)**
1. 28 of the first 30 ranks are poisons, then 13, then 6. Removing the top 90 catches 47 of 60.
2. 13 poisons rank below the cut. After retraining without the top 90, they still give the backdoor a 0.506 success rate: filtering must be nearly complete to work.

The result is typical: the method finds most poisons, and **most is not enough**. 13 surviving poisons (about 1% of the training set) kept the attack working on half the stamped test images, because lesson 12 showed that 12 poisons alone gave 66%. Removing 43 clean 0s cost nothing visible (clean accuracy 0.965), so a more aggressive cut is cheap here; on real data, removing too many rare but genuine examples hurts the very cases you care about.

NIST lists the limits: sanitisation "achieves better results when the poisoning attack controls a relatively large fraction of training data but is not as effective against stealthy poisoning attacks", and Giorgio Severi and colleagues, who studied poisoning of malware classifiers, found spectral signatures and activation clustering "ineffective against clean-label backdoor poisoning on malware classifiers". Trigger reconstruction assumes a fixed trigger pattern, which newer semantic triggers avoid.

Because detection is partial, **provenance** carries much of the weight:

- **Know every source.** Record where each training item came from, when, and its hash at collection time (the split-view defence from the prerequisite course).
- **Version data and models together**, so you can roll back to a known-good pair and retrain.
- **Bill of materials.** An AI bill of materials lists datasets, base models and their versions (ATLAS AML.M0023 AI Bill of Materials).
- **Limit influence by design.** Certified defences such as Deep Partition Aggregation train separate models on disjoint parts of the data and vote, so a few poisons can sway only a few voters.

> **key:** Backdoor defence is layered: provenance and access control keep poisons out, filtering removes most of what gets in, and retraining from versioned clean data is the fallback. No single detector is a guarantee.

**Quiz:** Spectral signatures scored 47 of 60 poisons in the top 90 of 177 images labelled 0. After retraining, attack success was still 0.506. What is the best next step?
A. Declare the model clean, since most poisons were removed
B. Increase the learning rate
C. Add adversarial training with PGD
D. Cut deeper or iterate the filter, and above all fix the data source so poisons cannot enter; then retrain and re-test with the trigger

*Answer:* D. Cut deeper or iterate the filter, and above all fix the data source so poisons cannot enter; then retrain and re-test with the trigger. A handful of surviving poisons can keep a backdoor alive, as the toy shows. Filtering is a mitigation; closing the data path and retraining from trusted data is the fix. PGD training targets evasion, not backdoors.

**Quiz:** Why does spectral filtering look only at examples labelled with the target class?
A. Because poisons carry the target label, and among those examples they form a distinct group that shifts the main direction of variance
B. Because other classes have no hidden activations
C. To save memory
D. Because the trigger is only visible in class 0 images

*Answer:* A. Because poisons carry the target label, and among those examples they form a distinct group that shifts the main direction of variance. BadNets-style poisons are relabelled to the target. Within that label, the trigger gives them a shared representation that differs from clean examples, which the top singular direction picks up.

## Lesson 14: Membership inference: was this record in the training set?

Privacy attacks start with the smallest question: was this person's record used to train the model? That alone can be sensitive: if a model was trained only on patients with a condition, membership reveals the condition. Reza Shokri and colleagues (2017) evaluated their attacks on a hospital discharge dataset for exactly that reason. A **membership inference attack** (NISTAML.033; ATLAS AML.T0024.000 Infer Training Data Membership) answers that question from the model's outputs.

Intuition: models are a little more confident, and have lower loss, on examples they were trained on. The more a model **overfits** (fits its training set better than new data), the bigger that gap.

Three generations of attack:

1. **Shadow models** (Shokri et al., 2017): train your own models on data like the target's, where you know who is in and out, and train a classifier to tell members from non-members from the outputs. They attacked models trained by Google's and Amazon's ML-as-a-service offerings.
2. **Loss threshold** (Samuel Yeom and colleagues, 2018): guess "member" when the loss on the true label is below a threshold. They showed "overfitting is sufficient" for membership inference, and also that it is not necessary.
3. **LiRA** (Likelihood Ratio Attack; Carlini et al., posted 2021, published 2022): train many shadow models with and without each example, fit a Gaussian to each case, and ask which explains the target's output better. They argue attacks must be judged by the **true-positive rate at a very low false-positive rate** (for example 0.1%), where average accuracy hides that an attack can be certain about a few people.

```
# mia.py: loss-threshold membership inference (Yeom et al. 2018) on our toy
import torch, torch.nn.functional as F
from sklearn.metrics import roc_auc_score
from toy import X, y, tr, te, make, train, acc
mem, non = tr[:100], te[:100]          # 100 members, 100 records never trained on

def attack(m):
    both = torch.cat([mem, non])
    with torch.no_grad():
        loss = F.cross_entropy(m(X[both]), y[both], reduction="none")
    auc = roc_auc_score([1] * 100 + [0] * 100, -loss)   # low loss: guess "member"
    return auc, acc(m, X[mem], y[mem]), acc(m, X[non], y[non])

if __name__ == "__main__":
    for name, kw in {"no regularisation": dict(steps=3000),
                     "weight decay 0.05": dict(steps=3000, wd=0.05)}.items():
        torch.manual_seed(1)
        auc, a_in, a_out = attack(train(make(hidden=256), X[mem], y[mem], **kw))
        print(f"{name:18} train acc {a_in:.2f}  test acc {a_out:.2f}  attack AUC {auc:.3f}")
```
*mia.py: 100 training records (members) and 100 records never trained on. The attack scores each by its loss.*

```
no regularisation  train acc 1.00  test acc 0.86  attack AUC 0.743
weight decay 0.05  train acc 0.96  test acc 0.82  attack AUC 0.700
```
*Real output. AUC 0.5 means the attacker learns nothing; 1.0 means perfect separation.*

**AUC** is the area under the ROC (receiver operating characteristic) curve: the probability that a random member gets a lower loss than a random non-member. 0.5 is a coin flip; 1.0 is perfect. The overfit toy (training accuracy 1.00, test 0.86) gives 0.743. Weight decay, which penalises large weights to reduce overfitting, gives 0.700: better, not solved.

The histogram shows why the attack works and also why it is noisy.

**Animation: Loss of members and non-members on the overfit toy (counts of 100)**
1. Members: 80 have loss under 0.001 and all 100 are under 0.01. The model has nearly memorised its training set.
2. Non-members: spread out, with 23 above 0.1. But 38 also sit under 0.001: easy digits get low loss whether trained on or not.
3. Threshold 0.01: catches all 100 members (TPR 1.0) but also calls 58 non-members members (FPR 0.58). Many guesses are wrong, which is why LiRA judges at low FPR.

The attacker's **advantage** is TPR minus FPR (true-positive rate minus false-positive rate) at a chosen threshold: 0.42 at the 0.01 threshold above, and 0.55 at the best threshold for this toy (about 0.003). That number is an average: at 1% FPR the same attack catches only 7 of 100 members. LiRA's insight is that the leak is uneven: unusual **outliers** are memorised much more than typical examples, so a careful attacker can be nearly certain about a few individuals even when the average AUC looks modest. Those individuals are often the ones with the most to lose.

**Defender view.** Prevent: reduce overfitting (regularisation, early stopping, more data); release labels instead of full confidence scores where you can (this raises the attacker's cost but label-only attacks exist); for a guarantee, train with differential privacy (lesson 15). Detect: measure it yourself before release, with a membership inference test on held-out data, including outliers. Respond: if a released model leaks, retrain, and consider retiring the old weights.

> **warn:** "The model is only exposed through an API, so the training data is safe" is false. Query access is all membership inference needs (NIST's capability list). Report TPR at low FPR, not just average accuracy, when you audit.

**Quiz:** A model has training accuracy 1.00 and test accuracy 0.86. Which attack does this most directly enable?
A. Backdoor poisoning
B. Model extraction
C. Membership inference based on lower loss for training records
D. Physical-world evasion

*Answer:* C. Membership inference based on lower loss for training records. The train-test gap means the model behaves measurably differently on records it saw. Loss-threshold and shadow-model attacks exploit exactly that difference.

**Quiz:** Why do Carlini et al. evaluate membership inference by TPR at a low FPR such as 0.1%?
A. Because average accuracy is always 50%
B. Because it measures whether an attack can identify some members with high confidence, which average metrics hide
C. Because low FPR makes the attack faster
D. Because NIST requires it

*Answer:* B. Because it measures whether an attack can identify some members with high confidence, which average metrics hide. An attack with modest average accuracy can still be almost certain for a few outlier records. Privacy harm is about those individuals, so the metric looks at the high-confidence end.

## Lesson 15: Training with differential privacy: DP-SGD and its price

Regularisation lowered membership leakage in lesson 14, but by an amount nobody can promise in advance. **Differential privacy** (DP) gives a promise. A training procedure is $(\varepsilon, \delta)$-differentially private if adding or removing any **one** person's record changes the probability of any outcome (any trained model, any prediction) by at most a factor $e^{\varepsilon}$, plus a small slack $\delta$. Small $\varepsilon$ means one record barely matters: the model would have come out almost the same without it. That does not mean nothing can be learned about the person; patterns in the whole population still apply to them.

This lesson covers DP for **training models**. The definition itself, its units and its real-world use (such as the 2020 US Census) are taught in depth in the Privacy engineering course, lesson "Differential privacy: a promise about one person".

$$
P\left[\mathcal{M}(D) \in S\right] \le e^{\varepsilon}\, P\left[\mathcal{M}(D') \in S\right] + \delta \quad\Longrightarrow\quad \mathrm{TPR} \le e^{\varepsilon}\,\mathrm{FPR} + \delta
$$
*Left: the DP definition for any two datasets D and D' that differ in one record. Right: apply it to the event 'the attack says member' and you get a ceiling on any membership attack's true-positive rate.*

The right-hand side is why DP is the principled defence against membership inference. "The attack says member" is just one possible outcome of looking at the model, so the definition caps it: whatever the attacker does, its true-positive rate is at most $e^{\varepsilon}$ times its false-positive rate, plus $\delta$. NIST AI 100-2 says the same: DP "immediately implies an upper bound on the success" of membership inference, and it protects against data reconstruction too.

Worked numbers with $\delta = 0.001$ and an attacker allowed 1% false positives: at $\varepsilon = 1.4$ the TPR is at most $4.06 \times 0.01 + 0.001 = 0.042$. At $\varepsilon = 10.3$, $e^{10.3}$ is about 30,000 and the formal cap says nothing useful, even if real attacks still do worse.

**Animation: The DP ceiling on any membership attack**
1. Epsilon 1.4 (the noisiest toy run below): at 1% FPR no attack can exceed about 4% TPR. Confident identification of members is ruled out.
2. Epsilon 3.3: the ceiling rises quickly, to about 27% TPR at 1% FPR.
3. Epsilon 10.3: the ceiling hits 1 almost at once, so the proof promises nothing. The real attack may still be weak, but that is luck, not a guarantee.

**DP-SGD** (differentially private stochastic gradient descent; "stochastic" because each step uses a random sample of the data) is how deep models get this property. Martín Abadi and colleagues (2016) changed ordinary training in three places:

1. **Sample**: each step uses a random subset; here every record joins with probability $q$.
2. **Clip**: compute each example's gradient separately and scale it down to length at most $C$, so no single record can move the model much.
3. **Noise**: add Gaussian noise of size $\sigma C$ to the sum of clipped gradients, then average and step.

A **privacy accountant** adds up the privacy cost of all the steps into one $(\varepsilon, \delta)$. Abadi et al. introduced the moments accountant; libraries such as Opacus, a PyTorch library for training with DP, implement several accountants, including one based on Renyi differential privacy (RDP).

```
# dpsgd.py: DP-SGD by hand (Abadi et al. 2016)
import torch, torch.nn.functional as F
from torch.func import functional_call, vmap, grad
from opacus.accountants import RDPAccountant
from toy import X, y, make
from mia import attack, mem

def dp_train(sigma, C=1.0, q=0.1, steps=300, lr=2.0):
    torch.manual_seed(1)
    model = make(hidden=256)
    p = {k: v.detach() for k, v in model.named_parameters()}
    loss1 = lambda p, x, t: F.cross_entropy(functional_call(model, p, (x[None],)), t[None])
    acct = RDPAccountant()
    for _ in range(steps):
        b = mem[torch.rand(len(mem)) < q]          # 1) each member joins w.p. q
        g = vmap(grad(loss1), in_dims=(None, 0, 0))(p, X[b], y[b])
        norm = torch.sqrt(sum(v.flatten(1).pow(2).sum(1) for v in g.values()))
        scale = (C / (norm + 1e-6)).clamp(max=1.0)  # 2) clip each to norm <= C
        for k in p:
            s = (g[k] * scale.view(-1, *[1] * (g[k].dim() - 1))).sum(0)
            s = s + sigma * C * torch.randn_like(s)  # 3) Gaussian noise on the sum
            p[k] = p[k] - lr * s / (q * len(mem))    # 4) average and step
        if sigma > 0: acct.step(noise_multiplier=sigma, sample_rate=q)
    model.load_state_dict(p, strict=False)
    return model, acct.get_epsilon(delta=1e-3) if sigma > 0 else float("inf")

if __name__ == "__main__":
    for sigma in (0.0, 1.0, 2.0, 4.0):
        m, eps = dp_train(sigma)
        auc, a_in, a_out = attack(m)
        print(f"noise {sigma:<3} epsilon {eps:6.1f}  train acc {a_in:.2f}  "
              f"test acc {a_out:.2f}  attack AUC {auc:.3f}")
```
*dpsgd.py: DP-SGD written out by hand on lesson 14's 100 members, with Opacus used only for the accountant. Noise 0.0 means clipping without noise, so no DP guarantee.*

```
noise 0.0 epsilon    inf  train acc 1.00  test acc 0.85  attack AUC 0.739
noise 1.0 epsilon   10.3  train acc 0.56  test acc 0.39  attack AUC 0.621
noise 2.0 epsilon    3.3  train acc 0.39  test acc 0.31  attack AUC 0.587
noise 4.0 epsilon    1.4  train acc 0.24  test acc 0.24  attack AUC 0.566
```
*Real output (q = 0.1, 300 steps, C = 1, delta = 0.001).*

**Animation: What DP-SGD buys and costs on the 100-record toy**
1. Membership attack AUC falls from 0.739 toward the 0.5 of guessing as noise grows: 0.621, 0.587, 0.566.
2. Test accuracy pays for it: 0.85 without noise, then 0.39, 0.31 and 0.24. With only 100 records, noise drowns the signal.

The toy exaggerates the cost on purpose: 100 records is tiny, and DP noise is fixed while the signal grows with the number of records. With 60,000 MNIST training images Abadi et al. reported 90%, 95% and 97% test accuracy at $\varepsilon$ of 0.5, 2 and 8 ($\delta = 10^{-5}$), and 67%, 70% and 73% on CIFAR-10 at $\varepsilon$ of 2, 4 and 8. DP works best with lots of data per model.

Limits from NIST AI 100-2: DP "does not provide guarantees against model extraction attacks", because it protects the training data, not the model. The analysis is worst-case, so practitioners often use large $\varepsilon$ (the report cites the 2020 US Census at 19.61), and the real privacy is "difficult to estimate". NIST recommends **privacy auditing**: measure leakage empirically, for example by inserting **canaries** (lesson 16) and running membership attacks.

> **warn:** An epsilon without its delta, its unit (one record, one user?) and its accountant is not a privacy claim. Ask what one 'record' means: if a user contributes 500 records, record-level DP says little about that user.

**Defender view.** Prevent: for models trained on sensitive personal data, plan for DP-SGD from the start (budget, data volume, accountant) rather than bolting it on; combine it with data minimisation. Detect: audit every release with a membership attack and canaries, and track the measured leakage like any other regression metric. Respond: if an audit shows leakage beyond what the claim allows, treat the model as a data exposure: retrain, and check whether removal of individuals' data is required (the Machine unlearning course covers removing data from trained models).

**Quiz:** DP-SGD clips each example's gradient to norm C before adding noise. Why clip per example rather than the averaged gradient?
A. Clipping per example bounds how much any one record can move the model, which is what lets the noise hide that record
B. It speeds up training
C. It prevents adversarial examples
D. Clipping the average is not possible in PyTorch

*Answer:* A. Clipping per example bounds how much any one record can move the model, which is what lets the noise hide that record. The privacy proof needs a bound on each record's influence (its sensitivity). Clipping the average would let one extreme record dominate before clipping.

**Quiz:** A vendor says its model is 'trained with differential privacy, epsilon 50'. What is the most accurate reading?
A. Very strong privacy: 50 is a large safety margin
B. Epsilon only matters for model extraction
C. It means 50 records were removed
D. The formal guarantee is weak: e^50 is astronomically large, so the bound on attacks is meaningless; ask for an empirical audit

*Answer:* D. The formal guarantee is weak: e^50 is astronomically large, so the bound on attacks is meaningless; ask for an empirical audit. Larger epsilon means weaker privacy. At 50 the multiplicative bound says nothing, so only empirical auditing tells you how much actually leaks.

## Lesson 16: Model inversion and training-data extraction

Membership inference asks a yes-or-no question about a record you already have. The stronger attacks recover the data itself. NIST calls this **reconstruction** (NISTAML.032) for predictive models and **data extraction** for generative ones; ATLAS has AML.T0024.001 Invert AI Model.

**Model inversion.** Matt Fredrikson, Somesh Jha and Thomas Ristenpart (2015) attacked face-recognition models that return confidence scores. Given only a person's name (the class label) and query access, they searched for the input that maximises that person's confidence, recovering a recognisable image. Workers on Amazon's Mechanical Turk (a paid crowd-work site), shown the reconstruction, could pick the right person out of a line-up: the skilled ones with close to 95% accuracy for the simplest (softmax) model, and all workers above 80% on average. The same paper estimated whether survey respondents had admitted to cheating on their partner, from a lifestyle-survey model, a form of **attribute inference** (inferring a sensitive field of a training record).

Their countermeasures are still the basic ones: **rounding reported confidence values** "can drastically reduce the effectiveness" of the attacks, and so can training choices that limit how much sensitive features drive the model. The authors were careful to add that they had not checked whether attacks could adapt to those countermeasures.

**Generative models memorise.** The prerequisite course showed that GPT-2 could be made to emit hundreds of verbatim training sequences (Carlini et al., 2020), including some that appeared in only one document. Later work found the same in other model families:

- **Diffusion models** (image generators such as Stable Diffusion): Carlini et al. (2023) extracted "over a thousand training examples", from photos of individual people to trademarked logos.
- **Aligned chat models**: Milad Nasr, Carlini and colleagues (2023) attacked ChatGPT (gpt-3.5-turbo).

**Case: extracting ChatGPT's training data, 2023.** Nasr et al. found that prompting gpt-3.5-turbo to repeat a single word many times made it eventually **diverge** from chat behaviour and emit long passages of memorised text, at a rate they put at 150 times higher than normal. With about USD 200 of API queries they extracted over 10,000 unique verbatim training examples, confirmed by matching against a 9 TB auxiliary collection of public web text; the longest was over 4,000 characters. They found the flaw on 11 July 2023, disclosed it to OpenAI on 30 August, and waited 90 days before publishing. Their conclusion for defenders: "current alignment techniques do not eliminate memorization".

How do you measure memorisation in your own model before someone else does? Carlini and colleagues' **Secret Sharer** method (2018) plants **canaries**: random secret-like strings such as "the pin is 72913", inserted into the training data a known number of times. After training, rank the real canary against every other possible value by how likely the model finds each. The **exposure** is $\log_2$ of the number of candidates minus $\log_2$ of the canary's rank. With 100,000 possible PINs the maximum is $\log_2 100{,}000 = 16.6$ bits, meaning the model ranks the secret first. Google used this method to limit exposure in Smart Compose, its email autocompletion model.

```
# canary.py: measure memorisation with a planted canary (Carlini et al. 2018)
import math, random
from collections import Counter
random.seed(0)
K = 4                                         # character 4-gram language model
CANARY = "the pin is 72913"

def fit(lines):
    grams, ctx = Counter(), Counter()
    for s in lines:
        s = "^" * (K - 1) + s
        for i in range(K - 1, len(s)):
            grams[s[i - K + 1:i + 1]] += 1; ctx[s[i - K + 1:i]] += 1
    return grams, ctx

def logp(model, s):                           # log2 P(s), add-0.1 smoothing
    grams, ctx = model; s = "^" * (K - 1) + s
    return sum(math.log2((grams[s[i-K+1:i+1]] + 0.1) / (ctx[s[i-K+1:i]] + 1.0))
               for i in range(K - 1, len(s)))

background = [f"the pin is {random.randrange(10**5):05d}" for _ in range(5000)]
for repeats in (0, 1, 2, 4, 16):
    model = fit(background + [CANARY] * repeats)
    scores = [logp(model, f"the pin is {c:05d}") for c in range(10**5)]
    mine = logp(model, CANARY)
    rank = 1 + sum(sc > mine for sc in scores)   # 1 = most likely of all 100,000
    print(f"inserted {repeats:2}x  rank {rank:6}  exposure {math.log2(10**5 / rank):5.1f} bits")
```
*canary.py: a character 4-gram language model (it predicts each character from the previous three) trained on 5,000 lines with random PINs, plus our canary inserted 0 to 16 times. Pure Python, about a second.*

```
inserted  0x  rank  70000  exposure   0.5 bits
inserted  1x  rank  14164  exposure   2.8 bits
inserted  2x  rank   1190  exposure   6.4 bits
inserted  4x  rank      2  exposure  15.6 bits
inserted 16x  rank      1  exposure  16.6 bits
```
*Real output. Rank 1 means the model's single most likely PIN is the planted secret.*

**Animation: Exposure of a planted secret versus copies in the training data**
1. Not inserted: the canary ranks 70,000th of 100,000. Exposure 0.5 bits: the model knows nothing about it.
2. One copy: rank 14,164, exposure 2.8 bits. Two copies: rank 1,190, 6.4 bits. Each repetition makes the secret stand out more.
3. Four copies: rank 2, 15.6 bits; sixteen: rank 1, the full 16.6 bits. An attacker trying the model's top guesses gets the PIN almost at once.

The toy reproduces the main empirical finding at small scale: **repetition drives memorisation**. [Nikhil Kandpal, Eric Wallace and Colin Raffel (2022)](https://arxiv.org/abs/2202.06539) measured it in language models: a sequence present 10 times in the training data is generated "~1000 times more often" than one present once, and after **deduplicating** training data, models became "considerably more secure" against these attacks. Web-scale data is full of duplicates, from boilerplate to leaked records copied across many sites.

**Defender view.** Prevent: remove secrets and personal data before training, deduplicate, and use DP-SGD where records are sensitive. Detect: put canary tests in your training pipeline and fail the run if exposure exceeds a threshold; for deployed generators, compare outputs against a sample of training data for long verbatim matches; watch for odd prompting patterns at volume, such as heavy repetition. Respond: block the pattern, then fix the data and retrain, because filters on output do not remove memorised data.

> **key:** A model trained on secrets can repeat them to anyone who can query it. Repetition in the training data is the biggest single factor, so deduplication and scrubbing come first, measurement with canaries second, and DP when records are sensitive.

**Quiz:** A canary inserted 4 times reaches exposure 15.6 bits out of a possible 16.6. What does that mean in practice?
A. The canary was not memorised
B. The model ranks the secret second among 100,000 candidates, so an attacker who tries its top guesses finds it almost at once
C. The model can generate 15.6 copies
D. Exposure only applies to images

*Answer:* B. The model ranks the secret second among 100,000 candidates, so an attacker who tries its top guesses finds it almost at once. Exposure is log2(candidates) - log2(rank). 16.6 - 15.6 = 1 bit means rank 2. High exposure means extraction by guessing in order of likelihood is cheap.

**Quiz:** Which preprocessing step most directly reduces training-data extraction according to Kandpal et al.?
A. Adding more parameters
B. Lowering the learning rate
C. Deduplicating the training data
D. Translating the data into another language

*Answer:* C. Deduplicating the training data. Regeneration grows superlinearly with how often a sequence appears. Removing duplicates removes most of the easily extracted material.

## Lesson 17: Model extraction: stealing a model through its API

**Model extraction** (NISTAML.031; ATLAS AML.T0024.002 Extract AI Model) copies a model's behaviour or parameters through its prediction interface. Motives: avoid paying per query, steal a competitor's work, or get a white-box copy to craft evasion attacks offline (lesson 5). The prerequisite course listed it under OWASP's LLM10 Unbounded Consumption; here is how it works.

Tiny example: a logistic regression returns $p = \sigma(w^\top x + b)$. Take the **logit** (log-odds) of the returned probability, $\ln(p/(1-p))$, and you get $w^\top x + b$ exactly: one linear equation in the unknown weights per query.

Florian Tramer and colleagues (2016) built on that. With $d$ features, $d + 1$ queries give $d + 1$ equations, enough to solve for all weights and the bias: **equation-solving extraction**. They extended it to multiclass models and neural networks and used other techniques for decision trees. Against Amazon Machine Learning they extracted a logistic regression on a digits dataset, a 100% equivalent model, with 650 queries in about 70 seconds; BigML's (another ML-as-a-service provider) decision trees took 1,150 to 4,013 queries. Even when confidence values were omitted, extraction "still admits potentially harmful model extraction attacks", needing up to 100 times more queries.

```
# extract.py: equation-solving extraction (Tramer et al. 2016) of OUR OWN model
import numpy as np
from sklearn.datasets import load_digits
from sklearn.linear_model import LogisticRegression
X, y = load_digits(return_X_y=True); X = X / 16
secret = LogisticRegression(max_iter=2000).fit(X, y == 3)   # "is it a 3?"

def api(q, decimals=None):                 # what a prediction API returns
    p = secret.predict_proba(q)[:, 1]
    return p if decimals is None else np.round(p, decimals)

rng = np.random.default_rng(0)
def steal(n_queries, decimals=None):
    Q = rng.uniform(0, 1, (n_queries, 64))
    p = api(Q, decimals)
    ok = (p > 0) & (p < 1)                 # a rounded 0 or 1 says almost nothing
    Q, p = Q[ok], p[ok]
    logit = np.log(p / (1 - p))            # = w . x + b, a LINEAR equation
    A = np.hstack([Q, np.ones((len(Q), 1))])
    wb, *_ = np.linalg.lstsq(A, logit, rcond=None)
    return wb

true = np.append(secret.coef_[0], secret.intercept_[0])
for n, d in [(65, None), (65, 2), (650, 2), (6500, 2)]:
    wb = steal(n, d)
    agree = np.mean(((X @ wb[:64] + wb[64]) > 0) == secret.predict(X))
    print(f"{n:5} queries, decimals={d}: max weight error {np.abs(wb - true).max():.2e}, "
          f"agreement {agree:.3f}")
```
*extract.py: steal OUR OWN 'is it a 3?' logistic regression (64 pixel features) through a simulated API, then simulate the common defence of rounding the probability.*

```
   65 queries, decimals=None: max weight error 6.75e-14, agreement 1.000
   65 queries, decimals=2: max weight error 3.95e+00, agreement 0.909
  650 queries, decimals=2: max weight error 3.77e-01, agreement 0.998
 6500 queries, decimals=2: max weight error 4.51e-01, agreement 0.997
```
*Real output. Agreement is measured on all 1,797 digit images. The largest true weight is 3.31, for scale.*

**Animation: Equation-solving extraction against our own simulated API**
1. 65 random inputs (64 features + 1 for the bias). Full-precision probabilities come back.
2. Logit of each probability equals w.x + b: 65 linear equations in 65 unknowns.
3. The solver returns the weights to within 1e-13: an exact copy, agreeing on all 1,797 digits.
4. With probabilities rounded to 2 decimals, 65 queries leave errors up to 3.95 and 0.909 agreement. 650 queries recover 0.998 agreement: rounding raised the cost, it did not stop the theft.

**Case: stealing part of production LLMs, 2024.** Carlini and colleagues (Google DeepMind, ETH Zurich and others) showed that LLM APIs which return log-probabilities and accept a **logit bias** (a parameter that adds a chosen amount to chosen tokens' scores) leak the model's final layer. The final layer maps a hidden vector of size $h$ to scores for every token, so all output score vectors lie in an $h$-dimensional subspace; enough queries reveal $h$ and the layer itself, up to symmetries. For under USD 20 they extracted the entire projection matrix of OpenAI's Ada and Babbage models, confirming hidden sizes of 1,024 and 2,048, and they recovered the hidden size of gpt-3.5-turbo. They had OpenAI's approval before extracting parameters, and after disclosure OpenAI and Google changed their APIs to make the attack harder.

**Case: distillation campaigns against Claude, 2026.** Extraction also works at the level of behaviour. **Distillation** means training a model on another model's outputs; it is a normal technique when a lab distils its own models. In February 2026 [Anthropic reported](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) that three AI labs, DeepSeek, Moonshot and MiniMax, had generated over 16 million exchanges with Claude through about 24,000 fraudulent accounts, using proxy services, to train their own models on Claude's capabilities in agentic reasoning, tool use and coding. Anthropic said what gave the campaigns away was the pattern, "Massive volume concentrated in a few areas, highly repetitive structures", and described its response: classifiers and behavioural fingerprinting of API traffic, intelligence sharing, stronger account verification, and countermeasures that make outputs less useful for illicit distillation. ATLAS: AML.CS0056. In October 2026 Anthropic reported early evidence that newer defences cut distillers' harvested data by 90 to 99%.

**Defender view.** Prevent: return the least information the product needs (labels or rounded scores; no full log-probabilities unless needed; ATLAS AML.M0002), rate-limit and price per query (AML.M0004), and verify accounts where abuse is cheap. Detect: per-account query analytics: volume, coverage of the input space, synthetic or random-looking inputs, repetitive templates spread across linked accounts. Respond: suspend clusters of accounts together, share indicators with peers, and assume a stolen copy can now be used for white-box evasion. NIST's caveat applies: these measures "can be circumvented by motivated and well-resourced attackers", and differential privacy does not help here at all, since it protects the data, not the model.

> **key:** Every answer an API gives is information about the model. Precision (full scores, logprobs) makes extraction cheap; volume makes any extraction possible. Control both, and watch accounts in aggregate, because large campaigns spread across many of them.

**Quiz:** A credit-scoring API returns the approval probability to 6 decimals for a logistic regression on 30 features. Roughly how many well-chosen queries does equation-solving need?
A. About 31
B. About 3,000
C. About 30 million
D. It is impossible without the training data

*Answer:* A. About 31. One equation per query, 30 weights plus a bias: d + 1 = 31. High-precision probabilities make the linear system exact.

**Quiz:** Which mitigation does NIST say does NOT protect against model extraction?
A. Limiting user queries
B. Detecting suspicious queries
C. Returning less precise outputs
D. Training with differential privacy

*Answer:* D. Training with differential privacy. DP protects individual training records, not the model's parameters or behaviour. Query limits, detection and output reduction raise the attacker's cost, though well-resourced attackers can work around them.

## Lesson 18: Putting it together: NIST, ATLAS, a test plan and practice

Findings are only useful if others can act on them. Two vocabularies make that possible: **NIST AI 100-2** classifies the attack (stage, goal, capability), and **MITRE ATLAS** describes what the attacker did, step by step, in the style of ATT&CK: 16 tactics, from Reconnaissance and AI Model Access through AI Attack Staging to Exfiltration and Impact, with techniques under each, mitigations, and real case studies.

ATLAS is maintained as data as well as a website, so you can check ids against a named release instead of trusting memory. This course uses ATLAS data v5.6.0, the last release of the single-file ATLAS.yaml, which the repository now marks as deprecated. Monthly releases since then (for example v2026.10) use a new format and rename or move some entries: membership inference is now AML.T0137.000, model inversion AML.T0137.002, Create Proxy AI Model is now Replicate AI Model Behavior, and Extract AI Model (AML.T0024.002) is gone, covered by Replicate Behavior from Model Outputs (AML.T0005.001). Always cite the release you checked.

```
# atlas_map.py: tag this course's findings with ATLAS ids, checked against
# the official data file (ATLAS.yaml from github.com/mitre-atlas/atlas-data)
import yaml
atlas = yaml.safe_load(open("ATLAS.yaml"))
m = atlas["matrices"][0]
names = {t["id"]: t["name"] for t in m["techniques"] + m["mitigations"]}

findings = [  # (finding, NIST AI 100-2 id, ATLAS techniques, ATLAS mitigations)
    ("PGD eps 0.1 cuts accuracy 0.965 to 0.578", "NISTAML.022",
     ["AML.T0043", "AML.T0015"], ["AML.M0003"]),
    ("Substitute transfer: victim drops to 0.687", "NISTAML.025",
     ["AML.T0040", "AML.T0005", "AML.T0042"], ["AML.M0004", "AML.M0002"]),
    ("1% poisoned data plants a 66% backdoor", "NISTAML.023",
     ["AML.T0020", "AML.T0043.004"], ["AML.M0007", "AML.M0025"]),
    ("Loss reveals membership (AUC 0.743)", "NISTAML.033",
     ["AML.T0024.000"], ["AML.M0002"]),
    ("65 queries recover a logistic model exactly", "NISTAML.031",
     ["AML.T0024.002"], ["AML.M0004", "AML.M0002"]),
]
print("ATLAS data version", atlas["version"])
for text, nist, techs, mits in findings:
    print(f"\n{text}  [{nist}]")
    for i in techs + mits:
        print(f"  {i:14} {names.get(i, 'NOT FOUND: check the id')}")
```
*atlas_map.py: tag the course's lab findings with NIST and ATLAS ids and look up every id in the official ATLAS.yaml v5.6.0 (from the atlas-data repository on GitHub; that single file is now deprecated, and newer releases use a different format).*

```
ATLAS data version 5.6.0

PGD eps 0.1 cuts accuracy 0.965 to 0.578  [NISTAML.022]
  AML.T0043      Craft Adversarial Data
  AML.T0015      Evade AI Model
  AML.M0003      Model Hardening

Substitute transfer: victim drops to 0.687  [NISTAML.025]
  AML.T0040      AI Model Inference API Access
  AML.T0005      Create Proxy AI Model
  AML.T0042      Verify Attack
  AML.M0004      Restrict Number of AI Model Queries
  AML.M0002      Passive AI Output Obfuscation

1% poisoned data plants a 66% backdoor  [NISTAML.023]
  AML.T0020      Poison Training Data
  AML.T0043.004  Insert Backdoor Trigger
  AML.M0007      Sanitize Training Data
  AML.M0025      Maintain AI Dataset Provenance

Loss reveals membership (AUC 0.743)  [NISTAML.033]
  AML.T0024.000  Infer Training Data Membership
  AML.M0002      Passive AI Output Obfuscation

65 queries recover a logistic model exactly  [NISTAML.031]
  AML.T0024.002  Extract AI Model
  AML.M0004      Restrict Number of AI Model Queries
  AML.M0002      Passive AI Output Obfuscation
```
*Real output. A misspelled or retired id would print NOT FOUND.*

**Lesson 5's suffix attack in ATLAS.** GCG maps to **AML.T0054 LLM Jailbreak**, which has the same id and name in v5.6.0 and in the November 2026 monthly release, v2026.11. Its description covers this exact method: some algorithmic approaches "optimize a string of tokens directly" to produce nonsensical text, citing Zou et al. 2023, and both white-box (open weights) and black-box (query access) optimisation are viable. Tag the transfer step as for the substitute attack above, with AML.T0040 AI Model Inference API Access for the queries to the closed target. On the NIST side it stays NISTAML.018 with a misuse goal (NISTAML.04), as lesson 5 said.

**Animation: One finding, three vocabularies**
1. Start from a measured finding with numbers, here from lesson 12's toy.
2. NIST says what kind of attack it is: integrity, training plus testing data control, backdoor poisoning.
3. ATLAS says what the attacker did: Poison Training Data, then Insert Backdoor Trigger at use time.
4. ATLAS mitigations point to controls (Sanitize Training Data, Maintain AI Dataset Provenance), and someone must own them.

**A test plan for a model you own.** Before release, run and record:

1. **Threat model**: who can query, who can write training data, which inputs an attacker controls, and the realistic size of their changes.
2. **Evasion**: PGD or AutoAttack at that budget, plus an adaptive attack for any defence, plus the lesson 9 sanity checks. Report clean and robust accuracy.
3. **Poisoning and backdoors**: list every write path into training data; run a spectral or activation-clustering scan on the final training set; verify the provenance of pre-trained weights.
4. **Privacy**: a membership attack (report TPR at low FPR), canary exposure for generative models, and the DP budget if one is claimed.
5. **Extraction**: what the API returns, its rate limits, and the query analytics you will watch.

Keep the practitioner view from lesson 6 in mind. Apruzzese et al.'s survey of real incidents concluded that actual attackers mostly use simple tactics, and that defences should start from "precise and cost-driven threat modeling". So prioritise in this order: controls that are cheap and broad (provenance, access control, rate limits, ensembles of diverse signals, monitoring), then measured robustness for the specific threats that matter, then certificates where a guarantee is worth the cost.

The prerequisite course's LLM application risks (prompt injection, excessive agency, improper output handling) sit on top of everything here. A model can be robust, private and unpoisoned and still be talked into misusing its tools; those risks are handled at the application layer as that course showed.

**Practise legally.** Every lab in this course runs on models you train yourself, which is where adversarial ML practice belongs:

- Re-run the labs with a different dataset or model size, and try to break your own defences with an adaptive attack before you trust them.
- [RobustBench](https://robustbench.github.io/): leaderboards and a model zoo of published robust models to evaluate locally with standard attacks.
- [MITRE ATLAS](https://atlas.mitre.org/) and its [data repository](https://github.com/mitre-atlas/atlas-data): read the case studies used in this course (AML.CS0003, CS0009, CS0032, CS0056) end to end.
- [Opacus](https://opacus.ai/): tutorials for training your own models with DP-SGD.
- [CyLab Security Academy](https://cylabacademy.org/): Carnegie Mellon's free capture-the-flag practice for general security skills.

Never point these techniques at a model or API you do not own without written permission: query-based attacks against a provider's service break its terms and, depending on the jurisdiction, computer misuse law.

> **key:** Name the attack (NIST), describe the steps (ATLAS), measure it on your own model with honest attacks, and assign the mitigation to an owner. Cheap, broad controls first; measured robustness and privacy guarantees where the threat justifies their cost.

**Quiz:** Your team found that a fraud model can be evaded by attackers who adjust transaction amounts slightly. Which pair of labels fits best?
A. NISTAML.033 membership inference; AML.T0024.000
B. NISTAML.022 evasion; AML.T0043 Craft Adversarial Data and AML.T0015 Evade AI Model
C. NISTAML.023 backdoor; AML.T0020
D. NISTAML.031 extraction; AML.T0024.002

*Answer:* B. NISTAML.022 evasion; AML.T0043 Craft Adversarial Data and AML.T0015 Evade AI Model. The attacker changes test-time inputs to get a wrong decision: an integrity attack by evasion. The ATLAS steps are crafting adversarial data and evading the model.

**Quiz:** Following Apruzzese et al., which investment usually comes first for a production ML detector?
A. Certified robustness for every model
B. Cheap, broad controls such as diverse signals, monitoring of uncertain decisions, provenance and rate limits, guided by a cost-driven threat model
C. Publishing the model weights for review
D. Replacing the model with a larger one

*Answer:* B. Cheap, broad controls such as diverse signals, monitoring of uncertain decisions, provenance and rate limits, guided by a cost-driven threat model. Real attackers mostly use cheap tricks. Broad controls stop most of them; expensive guarantees are worth it where a specific threat justifies the cost.

## Sources

- [NIST AI 100-2 E2025: Adversarial Machine Learning, A Taxonomy and Terminology of Attacks and Mitigations (March 2025)](https://csrc.nist.gov/pubs/ai/100/2/e2025/final)
- [MITRE ATLAS data (techniques, mitigations and case studies as YAML)](https://github.com/mitre-atlas/atlas-data)
- [Goodfellow, Shlens, Szegedy: Explaining and Harnessing Adversarial Examples (2014)](https://arxiv.org/abs/1412.6572)
- [Madry et al.: Towards Deep Learning Models Resistant to Adversarial Attacks (2017)](https://arxiv.org/abs/1706.06083)
- [Papernot et al.: Practical Black-Box Attacks against Machine Learning (2016)](https://arxiv.org/abs/1602.02697)
- [Eykholt et al.: Robust Physical-World Attacks on Deep Learning Models (2017)](https://arxiv.org/abs/1707.08945)
- [Athalye, Carlini, Wagner: Obfuscated Gradients Give a False Sense of Security (2018)](https://arxiv.org/abs/1802.00420)
- [Carlini et al.: On Evaluating Adversarial Robustness (2019)](https://arxiv.org/abs/1902.06705)
- [Croce et al.: RobustBench, a standardized adversarial robustness benchmark (2020)](https://arxiv.org/abs/2010.09670)
- [Cohen, Rosenfeld, Kolter: Certified Adversarial Robustness via Randomized Smoothing (2019)](https://arxiv.org/abs/1902.02918)
- [Gu, Dolan-Gavitt, Garg: BadNets (2017)](https://arxiv.org/abs/1708.06733)
- [Tran, Li, Madry: Spectral Signatures in Backdoor Attacks (2018)](https://arxiv.org/abs/1811.00636)
- [Shokri et al.: Membership Inference Attacks against Machine Learning Models (2016)](https://arxiv.org/abs/1610.05820)
- [Carlini et al.: Membership Inference Attacks From First Principles (LiRA, 2021)](https://arxiv.org/abs/2112.03570)
- [Abadi et al.: Deep Learning with Differential Privacy (DP-SGD, 2016)](https://arxiv.org/abs/1607.00133)
- [Fredrikson, Jha, Ristenpart: Model Inversion Attacks that Exploit Confidence Information (CCS 2015)](https://rist.tech.cornell.edu/papers/mi-ccs.pdf)
- [Carlini et al.: The Secret Sharer, measuring unintended memorization (2018)](https://arxiv.org/abs/1802.08232)
- [Nasr et al.: Scalable Extraction of Training Data from (Production) Language Models (2023)](https://arxiv.org/abs/2311.17035)
- [Tramer et al.: Stealing Machine Learning Models via Prediction APIs (2016)](https://arxiv.org/abs/1609.02943)
- [Carlini et al.: Stealing Part of a Production Language Model (2024)](https://arxiv.org/abs/2403.06634)
- [Motherboard (Vice): Researchers easily trick Cylance's AI-based antivirus into thinking malware is 'goodware' (2019)](https://www.vice.com/en/article/9kxp83/researchers-easily-trick-cylances-ai-based-antivirus-into-thinking-malware-is-goodware)
- [AI Incident Database, Incident 6: Microsoft's Tay (2016)](https://incidentdatabase.ai/cite/6)
- [Anthropic: Detecting and preventing distillation attacks (Feb 2026)](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)
- [Apruzzese et al.: Real Attackers Don't Compute Gradients (2022)](https://arxiv.org/abs/2212.14315)
