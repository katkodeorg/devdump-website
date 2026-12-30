# Knowledge distillation: teaching a small model with a big one

Train a cheap student on a teacher's full output distribution: soft targets, temperature, the T-squared loss, a patient and consistent recipe, feature losses, sequence and on-policy LLM distillation, and when it fails.

LLMs and training · Core · 9 lessons · about 135 minutes · https://devdump.katkode.com/courses/knowledge-distillation

Why it matters: Distillation trains a student network on a teacher's outputs.

Prerequisites: [Training deep nets in practice: init, optimizers, schedules, debugging](https://devdump.katkode.com/courses/study-training-deep-nets-in-practice.md)

## What you will learn

- Explain why a teacher's soft targets carry more training signal than one-hot labels
- Compute temperature-softened probabilities and the distillation loss for a small example
- Explain why the soft loss is multiplied by T squared and what happens if you forget it
- Set up a consistent, patient distillation run and judge it against a same-size supervised baseline
- Match intermediate features with hints, attention maps or hidden-state losses, and say what alignment each needs
- Choose between word-level, sequence-level and on-policy distillation for a language model
- Plan an LLM distillation pipeline: top-k logit storage, tokenizer mismatch, reasoning traces, and whether to distill at all
- Diagnose capacity-gap and fidelity failures and pick a fix such as a teacher assistant

## Lesson 1: Why a teacher's soft targets beat one-hot labels

Big models and ensembles (several independently trained models whose predictions are averaged) are usually the most accurate thing you can train. They are also the most expensive thing to serve: every request pays for all those parameters. Hinton, Vinyals and Dean (2015) put it with an insect analogy: a larva is built for feeding, the adult for travel, and there is no reason the model you train should be the model you deploy.

**Knowledge distillation** trains a small **student** network to imitate a large, already trained **teacher** (a single big model or an ensemble). The student learns from a **transfer set**, which can be the original training data or extra unlabeled inputs, and its targets come from the teacher's outputs instead of only the human labels. Afterwards you ship the student alone. The field abbreviates knowledge distillation (**KD**), as in Seq-KD and GKD later in this course.

The key move is what counts as knowledge. It is tempting to think of a model's knowledge as its weights, which makes it hard to see how a model of a different shape could hold the same thing. The paper's alternative view: the knowledge is the learned **mapping from inputs to outputs**, and a different network can be trained to reproduce that mapping.

**Animation: The distillation pipeline**
1. Step 1: train the teacher the normal way. It can be huge, heavily regularized, or an ensemble, because nobody has to serve it.
2. Step 2: freeze the teacher and run it on the transfer set. For every input it emits a whole probability distribution over classes, the soft targets.
3. Step 3: train the student on the same inputs so its outputs match the soft targets, usually mixed with a small loss on the true labels. Only the student's weights change.
4. Step 4: deploy the student alone. The teacher's cost was paid once, at training time.

Why should the teacher's outputs be better targets than the labels the teacher itself was trained on? Take an image classifier with five classes: cat, dog, fox, car, truck. The human label for a cat photo is **one-hot**: 1 for cat, 0 for everything else. A one-hot label is also called a **hard label**, because it allows no doubt. Recall that a classifier's last layer outputs **logits**, one raw score per class, and a softmax exponentiates them and divides by their total to get probabilities. A trained teacher instead says something like 89.8% cat, 7.4% dog, 2.7% fox, and well under 1% for the vehicles.

**Animation: One-hot label versus the teacher's distribution (cat photo)**
1. The one-hot label: all mass on cat. It says nothing about which wrong answers are nearly right and which are absurd.
2. The teacher's output for the same photo (teacher logits 6, 3.5, 2.5, -1, -2 through a softmax): 89.8% cat, 7.37% dog, 2.71% fox, 0.08% car, 0.03% truck.
3. The wrong classes are not equally wrong. Dog is about 90 times more likely than car. This ranking of mistakes describes how the teacher generalizes, and it is information the one-hot label throws away.

Hinton et al. give a vivid version: a BMW may have a tiny chance of being mistaken for a garbage truck, but that mistake is still many times more likely than mistaking it for a carrot. Training on the full distribution teaches the student this **similarity structure**.

The paper's claim about information uses **entropy**, the standard measure of how spread out a distribution is: $H(p) = -\sum_i p_i \ln p_i$. Each term is a class's probability times its surprise, $-\ln p_i$, which is 0 for a certain event and grows as the event gets rarer, so $H$ is the average surprise. With the natural log the unit is the **nat** (natural unit of information). A one-hot label has entropy 0: it holds no doubt, so it tells you nothing beyond which class is right. A uniform distribution over 5 classes has the maximum, $\ln 5 = 1.609$ nats. Our cat teacher sits at 0.395 nats.

The paper notes two practical consequences: soft targets with high entropy carry much more information per example than a hard label, and their gradients vary less from example to example, so the student can often learn from less data and with a higher learning rate.

Why should the gradients vary less? Here is a two-example illustration of our own; the paper states the claim without numbers. Two cat photos: A is a clear cat, B looks a lot like a dog, and the teacher says B is 53.3% cat and 43.6% dog. Early in training the student gives A 82.6% cat and splits B evenly, 42.8% cat and 42.8% dog. The gradient on the student's logits is its probabilities minus the target: $q - y$ for a hard label, $q - p$ for soft targets at $T = 1$ (lesson 3 derives it).

With hard labels, B demands 100% cat and pushes its dog logit down by 0.428 while A barely touches dog, so the two examples pull in very different directions: their gradient vectors are 0.556 apart. With the teacher's targets both gradients are small and similar, only 0.048 apart, because the teacher already treats B as ambiguous.

**Animation: Gradients for two cat photos: hard labels vs soft targets**
1. Hard label, gradient q - y. Photo B's gradient says: raise cat by a lot (-.572), push dog down hard (+.428). Photo A's says almost nothing about dog (+.041). The two updates disagree.
2. Soft targets from the teacher (logits 6, 3.5, 2.5, -1, -2 for A and 4, 3.8, 1, -1, -2 for B), gradient q - p. Both rows are now small and similar: the vectors are 0.048 apart instead of 0.556.

The paper's evidence comes from speech recognition. An **acoustic model** is the part of a recognizer that labels audio: Hinton et al.'s network reads a window of audio frames, each 10 ms apart, and classifies the current frame into one of 14,000 speech-sound states of a hidden Markov model (HMM), the statistical model that a decoder then uses to turn frame labels into words. **Frame accuracy** is the percentage of frames it labels correctly.

**Animation: Evidence from Hinton et al.: speech acoustic model**
1. Test frame accuracy of an 85M-parameter speech model (Table 1). Ten models averaged reach 61.1% versus 58.9% for one.
2. A single model of the same size distilled from the ensemble reaches 60.8%, recovering (60.8 - 58.9) / (61.1 - 58.9), about 86% of the ensemble's gain, at one model's serving cost.
3. Table 5: trained on only 3% of the data with hard labels, the model overfits and early-stops at 44.5%. With soft targets from a model trained on all the data it reaches 57.0%, close to the full-data 58.9%, without early stopping.

The paper's MNIST experiment tells the same story with error counts. MNIST is a classic dataset of handwritten digits 0 to 9, small 28 by 28 grayscale images, with 60,000 for training and 10,000 for testing, so a test error count is out of 10,000. A big regularized net makes 67 test errors; a smaller net trained normally makes 146. The same small net trained to also match the big net's soft targets makes 74, closing most of the gap without seeing any new labeled data.

> **key:** The teacher's knowledge is its input-to-output mapping, including how much probability it gives to each wrong answer. Distillation transfers that mapping by using the teacher's full output distribution as the training target.

> **warn:** Training the student on the teacher's top-1 prediction alone, its single most likely class (pseudo-labeling), is not the same thing in general (lesson 9 shows one setting where top-1 targets did well). It keeps the teacher's decision but discards the relative probabilities of the other classes, which is exactly the extra signal that makes distillation work.

**Quiz:** In Hinton et al.'s speech experiment, a model trained with soft targets on 3% of the data nearly matched one trained on 100% with hard labels. What best explains this?
A. Each soft target carries information about every class, so one example teaches far more than a one-hot label
B. Soft targets contain the correct labels for the other 97% of the data
C. Soft targets remove the need for a loss function on the student
D. The student had more parameters than the teacher

*Answer:* A. Each soft target carries information about every class, so one example teaches far more than a one-hot label. A one-hot label says only which class is right. A soft target also says how plausible each wrong class is, which encodes what the teacher learned from the full dataset. That extra information per example, plus lower-variance gradients, acts as a strong regularizer, so the small subset goes much further.

**Quiz:** A colleague says distillation is pointless if the student has the same architecture as one member of the ensemble teacher, because that architecture was already trained on the data. Based on the speech result, what is the best reply?
A. They are right: the distilled model can never beat a normally trained model of the same size
B. Only the ensemble matters, so the student should be deleted
C. The distilled single model recovered most of the ensemble's improvement, so the same architecture trained on soft targets beats the same architecture trained on labels
D. Distillation only helps when the student is larger than the teacher

*Answer:* C. The distilled single model recovered most of the ensemble's improvement, so the same architecture trained on soft targets beats the same architecture trained on labels. Table 1 of Hinton et al.: same architecture, same data, but trained on ensemble soft targets it reached 60.8% frame accuracy versus 58.9% with hard labels. The training targets, not just the architecture, determine what the network learns.

## Lesson 2: Temperature: amplifying the small probabilities

There is a catch. A good teacher is very confident on most training examples. On MNIST, Hinton et al. describe one image of a 2 getting probability $10^{-6}$ of being a 3 and $10^{-9}$ of being a 7, while another 2 has these reversed. That ratio is exactly the similarity information we want, but probabilities that close to zero barely change a cross-entropy loss, so the student would hardly learn from them.

The fix is a **temperature** $T$ in the softmax. Recall that a softmax turns **logits** (the raw scores $z_i$ before the softmax) into probabilities. Dividing every logit by $T$ before exponentiating gives:

$$
q_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}
$$
*Hinton et al. Eq. 1. T = 1 is the ordinary softmax; T greater than 1 gives a softer distribution.*

Why does this soften the distribution without destroying it? The ratio of two probabilities is $q_i / q_j = \exp((z_i - z_j)/T)$. Dividing by $T$ shrinks every logit gap by the same factor, so the ranking of classes never changes, but large ratios get compressed. For our cat teacher the dog and car logits differ by 4.5, so dog is $e^{4.5} \approx 90$ times more likely than car at $T=1$, but only $e^{4.5/4} \approx 3.08$ times at $T=4$. Now car carries enough mass to matter in the loss.

**Animation: The same teacher logits at rising temperature**
1. T = 1: 89.8% on cat. The vehicles get 0.08% and 0.03%, too small to influence training.
2. T = 2: logit gaps are halved. Cat drops to 66.28%, dog rises to 18.99%, car to 2.0%.
3. T = 4: a clearly informative distribution (44.22, 23.67, 18.44, 7.68, 5.99). The ranking is unchanged; only the contrast is lower.
4. T = 8: entropy is 1.545 nats against a maximum of ln 5 = 1.609 for a uniform distribution. The differences are getting small.
5. T = 20: nearly uniform (24.41% to 16.36%). The information is still there, but only in small deviations from 20% each.

**Animation: Each class's probability as temperature rises**
1. The top class: cat falls from 0.90 at T = 1 toward 0.2 (one fifth) as T grows.
2. The runner-up classes dog and fox first rise, then also flatten toward 0.2. They never cross cat: temperature never reorders classes.
3. The near-zero classes car and truck rise the most in relative terms. Somewhere around T = 2 to 5 every class carries visible mass while the ranking is still sharp.

In distillation the teacher produces its soft targets at a high temperature, and the student is trained with **the same** temperature in its own softmax so the two distributions are comparable. After training the student runs at $T = 1$ like any other model. The same convention appears in DistilBERT, a distilled version of the BERT language model that lesson 9 covers: the temperature is shared by teacher and student during training and set back to 1 at inference.

**Predict:** Push T toward infinity. Both teacher and student distributions approach uniform (20% each). Does the distillation signal vanish, or does it turn into something else?

*Answer:* It turns into **logit matching**. Hinton et al. show that for $T$ much larger than the logits, and with each example's logits shifted to mean zero, the gradient becomes proportional to $z_i - v_i$, where $z_i$ is the student's logit and $v_i$ the teacher's for the same class. That is exactly the gradient of a squared error between the two logit vectors, the logit-matching method of Caruana and colleagues, so it is a special case of distillation. Lesson 3 derives it.

Which temperature should you pick? It trades two things. Higher $T$ pays more attention to the very negative logits (the classes the teacher considers nearly impossible), which may carry useful knowledge but are also nearly unconstrained by the teacher's own training and therefore noisy. Hinton et al. found that on MNIST, with 300 or more units per layer in the student, all temperatures above 8 gave fairly similar results, but with only 30 units per layer, temperatures of 2.5 to 4 worked significantly better. Small students do best when they can ignore the noisiest part of the teacher. Cho and Hariharan (2019) report that popular choices in prior work are $T \in \{3, 4, 5\}$.

> **warn:** Temperature does not change the argmax, the class with the highest score. Running the deployed student at T greater than 1 does not change its top-1 predictions at all; it only makes its probabilities less confident. Temperature is a training-time device for distillation (and a separate sampling knob for generative models).

> **tip:** Tune T like any hyperparameter on held-out data. It is not universal: Kim and Rush tested T in 1, 1.5 and 2 for word-level distillation of translation models (token-by-token distillation, lesson 6) and found T = 1 worked best.

**Quiz:** At T = 1 the teacher thinks dog is 90 times more likely than car (logit gap 4.5). What is that ratio at T = 4?
A. 90, temperature preserves ratios
B. About 3.08, because the ratio is exp(4.5 / 4)
C. 22.5, the ratio divides by T
D. 1, every class becomes equally likely

*Answer:* B. About 3.08, because the ratio is exp(4.5 / 4). The probability ratio is exp of the logit gap divided by T: exp(4.5 / 4) = exp(1.125), about 3.08. Temperature divides the logit gap, so the probability ratio shrinks exponentially, not linearly. The ordering is preserved; the ratio is not.

**Quiz:** You distill a large image classifier into a very small student with 30 units per layer. Following Hinton et al.'s MNIST findings, which temperature range is the best starting point?
A. T = 1, since small students need sharp targets
B. T = 20 or more, to transfer every logit
C. Temperature has no effect on small students
D. An intermediate T around 2.5 to 4

*Answer:* D. An intermediate T around 2.5 to 4. With 30 units per layer, temperatures of 2.5 to 4 worked significantly better than higher or lower ones. A tiny student cannot absorb all the teacher's knowledge; an intermediate T lets it ignore the very negative, noisy logits while still learning the runner-up structure.

## Lesson 3: The distillation loss and why it is scaled by T squared

Now the precise recipe. Let $v_i$ be the teacher's logits and $z_i$ the student's. Write $p^{(T)}$ for the teacher's softmax at temperature $T$ and $q^{(T)}$ for the student's. When true labels $y$ are available, Hinton et al. found it best to take a weighted average of two objectives: a soft one that matches the teacher at temperature $T$, and a hard one that is ordinary cross-entropy with the labels at $T = 1$, given considerably lower weight. The weight on the soft term is called $\alpha$, between 0 and 1, and the hard term gets $1 - \alpha$.

The soft term measures the mismatch with the **Kullback-Leibler (KL) divergence**, named after Solomon Kullback and Richard Leibler (1951): $\mathrm{KL}(p \| q) = \sum_i p_i \ln(p_i / q_i)$. It comes from cross-entropy. If outcomes follow $p$ but you score them with $q$, your average loss is the cross-entropy: for each class, its probability $p_i$ times its loss $-\ln q_i$, summed. The best you can do is score them with $p$ itself, which gives the entropy $H(p)$ from the first lesson. KL is the gap between the two: cross-entropy minus entropy weights each class's difference $\ln p_i - \ln q_i$ by $p_i$, and the two logs combine into $\sum_i p_i \ln(p_i / q_i)$. So KL is the extra nats you pay for using $q$ instead of $p$. It is never negative, it is 0 only when $q = p$, and it is not symmetric: $\mathrm{KL}(p \| q)$ and $\mathrm{KL}(q \| p)$ differ, which lesson 7 puts to use.

$$
\mathcal{L} = \alpha \, T^2 \, \mathrm{KL}\!\left(p^{(T)} \,\|\, q^{(T)}\right) + (1 - \alpha)\, \mathrm{CE}\!\left(y,\, q^{(1)}\right)
$$
*In words: alpha times T squared times the KL divergence from the teacher's softened distribution to the student's, plus one minus alpha times the usual cross-entropy with the true label y. Both terms use the same student logits z; only the temperature differs.*

The paper writes the soft term as cross-entropy with the soft targets; using KL divergence instead gives the same gradients. That is the gap just derived, rearranged: cross-entropy equals the teacher's entropy plus the KL divergence, $\mathrm{CE}(p, q) = H(p) + \mathrm{KL}(p \| q)$, and $H(p)$ does not depend on the student. For our cat example at $T = 4$: $H(p) = 1.379$, KL $= 0.048$, cross-entropy $= 1.427$. KL is convenient because it is 0 when the student matches perfectly.

The gradient of the soft cross-entropy with respect to a student logit is short and tells you everything. To see where it comes from, write the soft loss as $C = -\sum_j p_j \ln q_j$ with $\ln q_j = z_j/T - \ln \sum_k \exp(z_k/T)$. Differentiate with respect to $z_i$. The first piece only touches term $j = i$ and gives $-p_i/T$. The log of the sum has derivative $q_i/T$; it appears in every term, weighted by $p_j$, and the $p_j$ add up to 1, so it gives $+q_i/T$. Adding the two pieces gives Hinton et al.'s equation 2:

$$
\frac{\partial C}{\partial z_i} = \frac{1}{T}\left(q_i - p_i\right)
$$
*Hinton et al. Eq. 2: the student's softened probability minus the teacher's, divided by T.*

Two factors shrink this as $T$ grows. One $1/T$ is explicit, from the chain rule through $z_i/T$. The other is hidden in $q_i - p_i$: at high temperature both distributions approach uniform, so their difference shrinks roughly like $1/T$ too.

To make that exact, use $\exp(x) \approx 1 + x$, which holds when $x = z_i/T$ is small, that is, when $T$ is large. With $N$ classes, the softmax numerator becomes $1 + z_i/T$ and the denominator becomes $N$ plus the sum of all the $z_j/T$. If each example's logits are shifted to mean zero, that sum is 0, so $q_i \approx 1/N + z_i/(NT)$, and the same for the teacher, $p_i \approx 1/N + v_i/(NT)$. Subtracting cancels the $1/N$ and leaves $(z_i - v_i)/(NT)$. Times the explicit $1/T$, that is Hinton et al.'s equation 4:

$$
\frac{\partial C}{\partial z_i} \approx \frac{1}{N T^2}\left(z_i - v_i\right)
$$
*N is the number of classes. This is the gradient of a squared error between student and teacher logits, so in the high-temperature limit distillation is logit matching, and the gradient scale falls like 1 over T squared.*

That $1/T^2$ is why the soft loss is multiplied by $T^2$. Without it, raising $T$ from 2 to 8 would silently cut the soft term's gradients by up to 16 times relative to the hard-label term, because $(8/2)^2 = 16$ (exactly 16 only in the high-temperature limit; in the worked example below the drop is about 9 times, since T = 2 is not yet in that regime), so changing the temperature would also change the effective mixing weight. With the factor, in the paper's words, the relative contributions of hard and soft targets stay roughly unchanged as you vary $T$.

**Animation: Gradients on the student's logits, worked example**
1. Soft-target gradient at T = 1, (q - p) / T. Negative means gradient descent raises that logit. The student under-rates cat and dog and over-rates fox.
2. Compare the hard-label gradient (q - onehot) at T = 1. It pushes dog DOWN (+.041) because dog is wrong. The teacher's soft target pushed dog UP. Labels and teacher disagree about how wrong dog is.
3. Soft gradient at T = 4 without any scaling: every entry is a few hundredths or less. Raising T has shrunk the signal.
4. The same gradient multiplied by T squared = 16 (that is, T times (q - p)). Now the vehicles get pushed down hard: at T = 4 the student is told they are over-rated.
5. T = 20, scaled by 400. It is already close to the logit-matching limit in the next scene.
6. The limit (z - v) / N after zero-meaning both logit vectors: student-minus-teacher logits divided by 5. Distillation at high T is squared-error logit matching.

**Animation: Size of the soft gradient as T rises (same example)**
1. Length of the unscaled gradient vector: 0.1167 at T = 1 down to 0.0016 at T = 20, a drop of about 70 times. The soft term fades away.
2. Multiplied by T squared the length levels off near 0.6397, approaching the logit-matching limit of 0.6542. Now T controls what is matched, not how loud it is.

**Animation: Computing the loss for one example**
1. Setup: temperature 4, soft weight 0.9, the same teacher and student logits as above, true class cat.
2. Soft targets and the student's softened distribution, both at T = 4.
3. KL divergence from teacher to student, then the T squared factor (16).
4. Hard-label cross-entropy at T = 1. The student already gives cat 82.6%, so this term is small.
5. Weighted sum. The soft term dominates, as Hinton et al. recommend.

```
import torch
import torch.nn.functional as F

def distill_loss(student_logits, teacher_logits, labels, T=4.0, alpha=0.9):
    # Soft part: KL(teacher_T || student_T), scaled by T*T (Hinton et al.)
    log_q = F.log_softmax(student_logits / T, dim=-1)
    log_p = F.log_softmax(teacher_logits / T, dim=-1)
    soft = F.kl_div(log_q, log_p, log_target=True, reduction="batchmean") * T * T
    # Hard part: ordinary cross-entropy on the true labels at T = 1
    hard = F.cross_entropy(student_logits, labels)
    return alpha * soft + (1 - alpha) * hard

# in the training loop
teacher.eval()
with torch.no_grad():
    teacher_logits = teacher(x)   # the teacher is frozen
loss = distill_loss(student(x), teacher_logits, y)
loss.backward()
```
*PyTorch version. F.kl_div takes the student's log-probabilities first and the target second; batchmean sums the KL over classes and divides by the number of examples, which matches the math definition. The official PyTorch tutorial writes the same loss by hand.*

> **warn:** Classic bugs: (1) forgetting the T squared factor, so changing T quietly reweights the losses; (2) using `reduction="mean"` in `kl_div`, which divides by batch size times number of classes, not batch size (the [PyTorch docs](https://docs.pytorch.org/docs/stable/generated/torch.nn.KLDivLoss.html) warn about this); (3) swapping the arguments; (4) letting gradients flow into the teacher or leaving it in training mode (dropout on, batch statistics in batch normalization).

How should you set $\alpha$? There is no universal value. Hinton et al. found the best results with a considerably lower weight on the hard term, as above, while the PyTorch tutorial's example goes the other way: 0.25 on the soft term and 0.75 on the label term with $T = 2$, for a short 10-epoch run. Two cases are clear-cut. With an unlabeled transfer set there is no hard term at all, so $\alpha = 1$: **pure distillation**. Beyer et al. (next lesson) use the KL term alone even when labels exist, and so does a large study of language-model distillation (Busbridge et al., lesson 8).

Because $T$ changes how far the soft targets sit from one-hot labels, tune $T$ and $\alpha$ together on held-out data rather than one after the other. Beyer et al. sweep $T \in \{1, 2, 5, 10\}$ jointly with learning rate and weight decay for every setting they compare.

> **key:** Soft gradient = (q - p) / T, which shrinks like 1 over T squared. Multiply the soft loss by T squared so temperature changes what is matched without changing how much it counts.

**Quiz:** Your loss uses F.kl_div(log_q, log_p, log_target=True, reduction="mean") on a batch of 32 examples over 1000 classes, then multiplies by T squared. Compared with the intended loss, the soft term is:
A. 1000 times too small, because mean divides by every element, not by the batch size
B. Correct as written
C. 32 times too large
D. Equal to the cross-entropy instead of KL

*Answer:* A. 1000 times too small, because mean divides by every element, not by the batch size. With reduction="mean" PyTorch averages over all 32 x 1000 elements. The KL per example is a sum over classes, so the mathematically correct reduction is batchmean (sum divided by 32). The soft term ends up 1000 times smaller and the hard loss silently dominates.

**Quiz:** You raise T from 2 to 8 but your code has no T squared factor. Keeping alpha fixed, what happens to training?
A. Nothing, temperature only affects the soft targets' shape
B. The student learns the teacher more aggressively
C. The soft term's gradients shrink by roughly 16 times, so training becomes mostly hard-label training
D. The hard-label term disappears

*Answer:* C. The soft term's gradients shrink by roughly 16 times, so training becomes mostly hard-label training. The soft gradient scales roughly as 1 over T squared, and (8/2) squared = 16. Without the compensating factor, the effective weight of the teacher drops sharply and your experiment is really testing a different mixing weight.

**Quiz:** Your transfer set is 2 million unlabeled product photos plus 5,000 labeled ones. What is a sensible way to set alpha?
A. alpha = 0, since human labels are more reliable than any teacher
B. alpha = 0.5 everywhere, so neither term dominates
C. Copy the PyTorch tutorial's 0.25 soft and 0.75 hard weights
D. alpha = 1 (pure distillation) on the unlabeled photos, and tune alpha jointly with T on held-out data for the labeled ones

*Answer:* D. alpha = 1 (pure distillation) on the unlabeled photos, and tune alpha jointly with T on held-out data for the labeled ones. Unlabeled examples have no hard-label term, so only the soft loss applies to them. Where labels exist, the right mix is an empirical question: Hinton et al. found a low hard-label weight best, the tutorial uses the opposite, and T shifts the balance, so tune T and alpha together on held-out data.

## Lesson 4: A patient and consistent teacher: the recipe that makes KD work

You now have the loss. The obvious way to use it: run the teacher once over your 1,020 training photos, save its logits to disk, then train the student on those saved targets for a common 100 epochs while applying random crops to its inputs. It is cheap and it feels correct.

Beyer et al. (2021) show that both habits, caching the teacher's outputs and stopping at a normal schedule, are exactly what make distillation look weak. Their paper, *Knowledge distillation: A good teacher is patient and consistent*, compresses a large ResNet (BiT-ResNet-152x2, a 152-layer ResNet twice as wide from Google's Big Transfer models, about 10 times the compute of a ResNet-50) into a ResNet-50 and finds that the recipe matters as much as the loss.

Their key move is a change of view. Distillation is not "training on better labels"; it is **function matching**: the student should compute the same function as the teacher, and every input where you ask both of them is one more point where the two functions must agree.

That view makes two rules obvious. First, be **consistent**: teacher and student must see the exact same input, including the same random crop and the same noise, or the target describes a different picture than the one the student sees. Second, be **patient**: matching a function on many points takes far longer than fitting one label per image. A third ingredient widens the set of points: **mixup**, which blends two images pixel by pixel into a new input, here with an aggressive mixing weight drawn uniformly from 0 to 1. A blend of a cat and a car has no true label, but the teacher still has an answer, so it is a valid point to match on.

**Animation: Four ways to feed teacher and student (Beyer et al., Figure 2)**
1. Fixed teacher: the teacher's output for one fixed view is computed once and cached. The student sees a fresh random crop each step, so its target often describes a different picture.
2. Independent noise: the teacher runs live, but on its own random crop. Teacher and student still answer about different inputs.
3. Consistent teaching: crop once and feed the same view to both. Now the target is the teacher's answer for exactly what the student sees.
4. Function matching: consistent teaching plus aggressive mixup, so the shared view can be a blend of two images. More distinct points on which the two functions must agree.

The ImageNet numbers (Table 3 of the paper, ResNet-50 student, teacher at 83.0% top-1) show both rules at once. With a fixed teacher, the student peaks at 78.11% after 1,200 epochs and then gets worse (76.95% at 9,600): it overfits the cached targets. Consistent teaching keeps improving to 81.76%, and function matching reaches 82.31%, 0.69 points short of the teacher. For comparison, the paper's best ResNet-50 trained on labels alone with the same setup reaches 78.15%.

The schedule matters as much as the setup. At 30 epochs, function matching (73.89%) is slightly *behind* plain consistent teaching (74.95%): mixup makes the task harder, and a short run underfits it. The authors warn that choices that look worse at normal length often end up best for long runs, and the reverse.

**Animation: ImageNet: points below the teacher (83.0%), lower is better**
1. 30 epochs: all three are 8 to 9 points behind. Consistent teaching leads (gap 8.05); function matching (9.11) is no better than the fixed teacher (9.25) yet.
2. 300 epochs: the consistent setups pull away (2.92 and 2.70) while the fixed teacher stalls at 5.24.
3. 1,200 epochs: function matching is 1.46 behind, consistent teaching 1.85, fixed teacher 4.89, its best result.
4. 9,600 epochs: the fixed teacher has overfit and slipped back to 6.05. Function matching is 0.69 points from the teacher. Patience pays only when the teacher is consistent.

How long is patient? On the small Pets dataset (3,312 training images), the paper's ResNet-50 student reaches 82.75% after 300 epochs, 90.08% after 3,000 and 91.06% after 30,000, matching the 91.03% teacher. A ResNet-50 trained from scratch on the labels gets 74.24%, and one transferred from ImageNet-21k pretraining gets 88.20%. The paper's own summary: the teacher is always reached eventually, after far more epochs than anyone would use for supervised training, and on these datasets they saw no overfitting even at a million epochs on Flowers102. A common 100-epoch run lands well below the transfer baseline. Patience is expensive, because every step also runs the teacher: use the longest schedule you can afford, and compare recipes at that length.

**Predict:** You have a fixed compute budget of about 30 ImageNet epochs. Should you turn on aggressive mixup (function matching) or just feed consistent crops?

*Answer:* Plain consistent teaching. In Table 3 of Beyer et al. it leads at 30 epochs (74.95% vs 73.89%). Function matching only wins once the schedule is long (from 300 epochs on), because the blended inputs are harder to fit. A recipe that wins at 9,600 epochs can lose at 30, so test it at the length you will actually run.

Which inputs should the transfer set contain? Beyer et al. test this directly. **In-domain** images (the task's own training images) work best. Images that are **related or overlapping** (ImageNet photos used to distill a Pets model) can come close but may need an extra long schedule. Even **unrelated** images work to some extent: a student that only ever saw Food101 photos, softly labeled by the teacher as pet breeds, learned to classify pets with roughly 30% accuracy. Labels are optional: their loss is the teacher-student KL alone, with no hard-label term.

Measure a run in two ways. **Generalization**: test accuracy of the student against a same-size model trained on labels (from scratch and, if you have one, a pretrained-and-fine-tuned baseline), since that is what distillation has to beat. **Fidelity**: how well the student copies the teacher, for example **top-1 agreement**, the fraction of test inputs where the two pick the same class, as defined by Stanton et al. (lesson 9).

```
def train_student(mode, epochs, T=2.0):
    s = mlp(32); opt = torch.optim.Adam(s.parameters(), 1e-3)
    with torch.no_grad():
        cached = teacher(Xs)             # BUG: once, on unaugmented images
    for ep in range(epochs):
        perm = torch.randperm(len(Xs))
        for i in range(0, len(Xs), 64):
            idx = perm[i:i + 64]
            x = augment(Xs[idx])         # random shift + mixup, new every step
            if mode == "fixed":
                t = cached[idx]          # target describes a different input
            else:
                with torch.no_grad():
                    t = teacher(x)       # FIX: the same view the student sees
            loss = F.kl_div(F.log_softmax(s(x) / T, -1),
                            F.log_softmax(t / T, -1),
                            log_target=True, reduction="batchmean") * T * T
            opt.zero_grad(); loss.backward(); opt.step()
    return s
```
*The core of a small experiment we ran on a CPU: synthetic 10-class 12 by 12 images, a 512-wide MLP teacher trained on 10,000 images, a 32-wide MLP student distilled on a transfer set of 200 images. The only difference between the two modes is where the teacher's target comes from.*

We ran it with three seeds per setting and also trained the same 32-wide student on the 200 labels alone (shift augmentation, cross-entropy) as the supervised baseline. The teacher scores 93.7% on 5,000 test images. The pattern of the paper shows up even at this toy scale: the fixed teacher peaks and then declines, and the consistent teacher keeps climbing. The consistent student beats the supervised baseline from 100 epochs on; the fixed one is far behind it at 100 epochs and passes it only on long runs, by less (82.2% vs 79.5% at 1,000 epochs). Top-1 agreement with the teacher after 3,000 epochs is 91.7% for the consistent student and 82.7% for the fixed one.

**Animation: Our toy run: student test accuracy (mean of 3 seeds)**
1. 10 epochs (40 updates): nothing has been learned yet. Fixed 17.0%, consistent 20.4%, labels only 22.1%.
2. 100 epochs: the consistent student (81.5%) passes the labels-only baseline (79.8%); the fixed teacher's student lags at 65.9%.
3. 1,000 epochs: consistent 88.2%, fixed 82.2%, labels only 79.5% and already overfitting.
4. 3,000 epochs: the fixed teacher's student has slipped to 81.0% while the consistent one is still rising (88.7%). Same direction as the ImageNet table, at toy scale.

> **warn:** Caching teacher outputs is only safe when the student's input is exactly the cached input. With random crops, flips, noise or mixup on the student side, cache the augmentation too or run the teacher live on the same batch. For language models the input is the token sequence itself, so the same rule says: teacher and student must score the same tokens.

> **key:** Treat distillation as function matching: same input to teacher and student every step, as many distinct inputs as you can generate, and a schedule far longer than supervised training. Judge the run against a same-size model trained on labels, and track agreement with the teacher.

**Quiz:** Two runs differ only in schedule: 30 epochs and 9,600 epochs. Following Beyer et al.'s ImageNet table, which setup should win each run?
A. Function matching wins both; mixup always helps
B. Consistent teaching wins the short run; function matching wins the long run
C. The fixed teacher wins the short run, because caching is cheaper per step
D. All three tie at 9,600 epochs because every student eventually matches the teacher

*Answer:* B. Consistent teaching wins the short run; function matching wins the long run. At 30 epochs consistent teaching leads (74.95% vs 73.89% for function matching). At 9,600 epochs function matching is best (82.31%), consistent teaching close behind (81.76%), and the fixed teacher has overfit (76.95%). Mixup only pays off when there is time to fit the harder inputs.

**Quiz:** A colleague's distillation loop computes teacher logits once per epoch on the unaugmented images and applies random crops plus mixup to the student's inputs. Training loss drops fast but test accuracy stalls below a labels-only baseline. What is the most direct fix?
A. Raise the temperature so the cached targets are softer
B. Lower the learning rate so the student fits the cached targets more slowly
C. Remove augmentation from the student so the cached targets fit
D. Run the teacher on the same augmented batch the student sees, every step

*Answer:* D. Run the teacher on the same augmented batch the student sees, every step. The targets describe different inputs than the student sees, which is the fixed-teacher setup that overfits in Beyer et al. Removing augmentation would make the targets consistent but throws away the extra points that make long training useful. Feeding the same augmented view to both keeps the augmentation and makes the target correct.

## Lesson 5: Matching what the teacher computes inside: hints, attention, states

For a cat photo the teacher's output is five probabilities. Halfway through the network, the same teacher has computed thousands of numbers about that photo: which regions look like fur, where the edges are. Output distillation shows the student only the final five. **Feature distillation** adds losses that make some of the student's intermediate activations match the teacher's, so the student also gets told how to get there.

The catch shows up immediately: a smaller student has smaller layers. A teacher layer with 32 channels cannot be compared number by number with a student layer that has 16. Each method in this lesson is a different answer to that mismatch.

**FitNets** (Romero et al., 2014) trained students that are thinner *and deeper* than their teachers, which were hard to train at the time. A **hint** is the output of a teacher hidden layer; the student's **guided layer** learns to predict it. Both are chosen in the middle of their networks, because hinting a deep student layer over-regularizes it.

Since the teacher is wider, a small **regressor** $r$ with its own weights $W_r$ sits on top of the guided layer and maps it to the hint's size. Training has two stages. Stage 1 trains the student up to the guided layer, plus the regressor, to minimize the squared error to the hint. Stage 2 throws the regressor away and trains the whole student with the ordinary distillation loss of lesson 3.

$$
\mathcal{L}_{HT}(W_{\mathrm{Guided}}, W_r) = \tfrac{1}{2}\,\big\| u_h(x; W_{\mathrm{Hint}}) - r\big(v_g(x; W_{\mathrm{Guided}}); W_r\big) \big\|^2
$$
*FitNets Eq. 3. u_h is the teacher up to its hint layer, v_g the student up to its guided layer, r the regressor. The paper notes u_h and r must use the same nonlinearity so their outputs are comparable.*

**Animation: FitNets: hint training, then distillation**
1. Stage 1: the frozen teacher produces the hint. The student's first g layers plus the regressor are trained so that r(guided) matches the hint. Nothing above the guided layer is trained yet.
2. Stage 2: starting from those weights, the whole student is trained with the soft-target loss. The regressor was only scaffolding and is discarded.

How big must the regressor be? If the guided and hint layers are convolutional, a fully connected regressor needs one weight per pair of input and output numbers. Take the shapes from the PyTorch distillation tutorial: student feature map 16 channels by 8 by 8, teacher 32 by 8 by 8. Fully connected, that is $(16 \cdot 64) \times (32 \cdot 64) = 2{,}097{,}152$ weights. FitNets instead uses a convolutional regressor, and the tutorial's version is a 3 by 3 convolution from 16 to 32 channels: $3 \cdot 3 \cdot 16 \cdot 32 = 4{,}608$ weights plus 32 biases.

On CIFAR-10, the paper's FitNet with about 2.5M parameters reached 91.61% test accuracy, above its 9M-parameter teacher at 90.18%. The authors also tried giving the middle layer a hint from the labels instead of the teacher; that thin, deep network failed to learn, and they suggest the teacher's hint works because it is a smoother target than the labels.

**Attention transfer** (Zagoruyko and Komodakis, 2017) avoids the regressor altogether. Take a convolutional layer's activation tensor $A$ with $C$ channels, each an $H \times W$ grid. Square every activation and sum over channels: $F(A) = \sum_{c=1}^{C} A_c^2$. The result is a single $H \times W$ map of where the layer is most active, the paper's **spatial attention map**. The channel count has been summed away, so a 32-channel teacher and a 16-channel student produce maps of the same shape as long as their grids match (otherwise one map can be interpolated to the other's size).

Each map is flattened into a vector $Q$ and divided by its length, then the loss penalizes the distance between student and teacher vectors, summed over the chosen layer pairs. The normalization matters, the authors stress: it compares where the layers look, not how large their activations are.

$$
\mathcal{L}_{AT} = \mathcal{L}(W_S, x) + \frac{\beta}{2} \sum_{j \in \mathcal{I}} \left\| \frac{Q_S^j}{\|Q_S^j\|_2} - \frac{Q_T^j}{\|Q_T^j\|_2} \right\|_2
$$
*Attention transfer, Eq. 2 of the paper: the usual cross-entropy plus beta over 2 times the distance between normalized attention maps for each chosen pair j. The paper sets beta so that it is about 0.1 in practice.*

**Animation: Attention maps on a 3 by 3 grid (normalized)**
1. Teacher: 4 channels of 3 by 3 activations, squared and summed over channels, gives the map 1, 1, 0 / 1, 18, 6 / 0, 2, 0. Divided by its length (19.16) it becomes these numbers: the teacher looks at the center and a bit to the right.
2. A student with only 2 channels gives the map 1, 2, 0 / 2, 5, 1 / 0, 0, 1 (length 6.0). Its attention leaks to the top-left and the bottom-right corner. Distance to the teacher's normalized map: 0.493.
3. A better-matched 2-channel student, with map 0, 1, 0 / 1, 13, 5 / 0, 2, 0 is only 0.083 away. Different widths, same shape of attention, and no regressor needed.

On CIFAR-10 with wide residual networks (WRN-16-2 teacher at 6.31% error, a half-width WRN-16-1 student at 8.77%), attention transfer cut the student's error to 7.93%. In the same table, transferring the full activations through 1 by 1 convolution regressors, FitNets style, only reached 8.51%, and plain output distillation reached 7.41%. Combining the two methods does not always add up: AT plus KD gave 7.51% for this pair, though it was the best of the four methods for the other three pairs in the table. Feature losses are a complement to the output loss, not a replacement.

Transformers offer more to match. **BERT** (Bidirectional Encoder Representations from Transformers, Devlin et al., 2018) is a Transformer encoder pretrained by **masked language modeling**: hide some input tokens and predict them from the words on both sides. BERT-base has 12 layers with 768-wide hidden states.

**TinyBERT** (Jiao et al., 2019) distills it into 4 layers that are only 312 wide. A mapping function $n = g(m)$ says which teacher layer student layer $m$ learns from; TinyBERT uses $g(m) = 3m$, so student layers 1 to 4 learn from teacher layers 3, 6, 9 and 12. Layer 0 is the embedding layer and the prediction layer is matched to the teacher's prediction layer. Each Transformer layer gets two losses: the mean squared error between **attention matrices** (each head scores how much every token draws on every other, a sequence-length square grid), averaged over heads and taken before the softmax, which converged faster, and the squared error between hidden states, after a learned $W_h$ maps the 312-wide student state to 768 wide.

$$
\mathcal{L}_{\mathrm{layer}} = \begin{cases} \mathrm{MSE}(E^S W_e, E^T) & m = 0 \\ \mathrm{MSE}(H^S W_h, H^T) + \frac{1}{h}\sum_{i=1}^{h} \mathrm{MSE}(A_i^S, A_i^T) & 0 < m \le M \\ \mathrm{CE}(z^T / t,\, z^S / t) & m = M + 1 \end{cases}
$$
*TinyBERT's loss for student layer m, matched to teacher layer g(m): embeddings, then attention matrices A for each of h heads plus hidden states H, then soft cross-entropy on the logits z with temperature t (t = 1 worked well).*

**Animation: TinyBERT's layer mapping g(m) = 3m**
1. Embedding layer: the 312-wide student embeddings are mapped by a learned W_e and compared with the teacher's by squared error.
2. Transformer layers: student layer m learns from teacher layer 3m, so the student sees the teacher's whole depth. Each pair compares attention matrices head by head and hidden states through W_h.
3. Prediction layer: ordinary soft-target distillation on the logits, used in the task-specific stage.
4. The paper's ablation tried learning only from the top four teacher layers (9 to 12) or the bottom four (1 to 4). The uniform mapping beat both on every task tested; which layers matter depends on the task.

TinyBERT runs this in two stages: **general distillation** from pretrained BERT on English Wikipedia text (no prediction-layer loss), then **task-specific distillation** from a fine-tuned BERT on that task's data, expanded with word-replacement augmentation. The reported result: TinyBERT4 keeps more than 96.8% of BERT-base's performance on GLUE, a benchmark of nine English language-understanding tasks (lesson 9 uses it again), while being 7.5 times smaller and 9.4 times faster at inference.

**DistilBERT** (lesson 9 covers its full recipe) takes the simplest route: its student keeps BERT's 768-wide hidden states, so no projection is needed. Its paper only says a cosine embedding loss "will tend to align the directions" of the student and teacher hidden-state vectors. The training code ([distiller.py](https://github.com/huggingface/transformers-research-projects/blob/main/distillation/distiller.py)) shows which states are paired: the **last layer** of the student and the last layer of the teacher, at every token position that is not padding. PyTorch's `CosineEmbeddingLoss` with target 1 is $1 - \cos$, averaged over those positions:

$$
\mathcal{L}_{\cos} = \frac{1}{|P|} \sum_{t \in P} \left( 1 - \frac{h^S_t \cdot h^T_t}{\|h^S_t\|\,\|h^T_t\|} \right)
$$
*P is the set of non-padding token positions in the batch; h_t is the last-layer hidden state at position t. Only direction counts, not length: a student state twice as long as the teacher's but pointing the same way costs nothing.*

> **warn:** Feature losses need alignment that output losses do not: a projection or regressor when widths differ (FitNets, TinyBERT's W_h), a layer mapping when depths differ, and the same spatial grid or the same token positions. Output distillation needs none of this, only the same set of classes or the same vocabulary.

> **key:** Hints match a teacher layer through a learned regressor; attention transfer sums channels away so widths need not match; TinyBERT matches attention matrices and hidden states layer by layer through a mapping g(m); DistilBERT aligns last-layer directions with a cosine loss.

**Quiz:** Your teacher's chosen layer has 64 channels on a 14 by 14 grid; the student's has 24 channels on the same grid. Which loss can compare them without any new trainable weights?
A. A FitNets hint loss, because the regressor is optional
B. TinyBERT's hidden-state loss MSE(H_S W_h, H_T)
C. Attention transfer: sum squared activations over channels, normalize, compare
D. Plain mean squared error between the two activation tensors

*Answer:* C. Attention transfer: sum squared activations over channels, normalize, compare. Summing squared activations over channels gives a 14 by 14 map for both networks, whatever their channel counts. A FitNets hint needs the regressor r (here 24 to 64 channels), TinyBERT's hidden loss needs the learned W_h, and plain MSE is undefined for tensors of different shapes.

**Quiz:** A 6-layer student must learn from a 24-layer teacher with TinyBERT-style layer losses. Following the paper's uniform strategy g(m) = 4m here, which teacher layer does student layer 5 learn from, and what else is needed if the student is narrower?
A. Layer 20; a learned matrix W_h that maps student hidden states to the teacher's width
B. Layer 5; nothing else
C. Layer 24; a softmax over the attention matrices
D. Layer 20; nothing else, since attention matrices always have the same shape

*Answer:* A. Layer 20; a learned matrix W_h that maps student hidden states to the teacher's width. With 24 teacher layers and 6 student layers the uniform mapping is every fourth layer, so student layer 5 learns from teacher layer 20. The attention matrices are sequence length by sequence length, so they can match if the head counts do, but hidden states of different widths need the learned projection W_h.

## Lesson 6: Distilling language models: word-level and sequence-level

A language model is a classifier over its vocabulary at every position. So the classic recipe applies token by token: at each position of a training sequence, match the student's next-token distribution to the teacher's. Kim and Rush (2016) call this **word-level distillation**: the loss is the soft cross-entropy summed over positions. It needs the teacher's full probabilities (white-box access) and the same vocabulary for teacher and student.

**Animation: Word-level targets for the sentence "the cat sat"**
1. Ordinary training: at each position the target is one-hot on the actual next word.
2. Word-level distillation: each row becomes the teacher's next-token distribution (illustrative numbers). After the, the teacher says cat 0.61 but dog 0.30, a plausible alternative the one-hot target hides.
3. The positions still come from a fixed sequence that someone else wrote. That will matter in the next lesson.

A worked example on this sentence. Give the student its own rows: at the first position it says the 0.40, a 0.40, cat 0.10, dog 0.05, sat 0.05; after *the* it says the 0.05, a 0.05, cat 0.35, dog 0.45, sat 0.10, preferring the wrong word; after *the cat* it says the 0.05, a 0.05, cat 0.10, dog 0.10, sat 0.70. The word-level KD loss is the soft cross-entropy $-\sum_k q_T(k) \ln p_S(k)$ at each position, summed: $1.020 + 1.108 + 0.664 = 2.792$ nats, or 0.376 nats as KL after subtracting the teacher's entropy. Sequence-level KD (next) trains on the teacher's own output, "the cat sat", with ordinary cross-entropy: $0.916 + 1.050 + 0.357 = 2.323$ nats.

The gradients differ more than the totals. At the second position, word-level KD pushes the student's dog logit down by $0.45 - 0.30 = 0.15$, because the teacher also finds dog plausible. A one-hot target on cat pushes it down by the full 0.45.

**Animation: "the cat sat": word-level vs sequence-level loss per position**
1. The teacher's top token at each position, with the teacher's and the student's probability for it. The student is least sure at position 2, where it prefers dog.
2. Word-level KD: soft cross-entropy against the teacher's whole row at each position. Total 2.792 nats; it also charges the student for every other word it misjudges.
3. Seq-KD: plain cross-entropy on the teacher's output tokens, -ln 0.40, -ln 0.35, -ln 0.70. Total 2.323 nats. Only the chosen token counts; the teacher's view of dog is gone.

Kim and Rush also proposed **sequence-level distillation (Seq-KD)**. Ideally the student would match the teacher's distribution over whole output sequences: a cross-entropy summed over every possible output sequence $t$, weighted by the teacher's probability $q(t \mid s)$ of producing it for the source sentence $s$. That sum has one term per sequence, and there are exponentially many: with our 5-word vocabulary and 3 positions already $5^3 = 125$, with a 32,000-token vocabulary and 20 positions about $10^{90}$.

Kim and Rush replace the teacher's distribution with a point mass on its **mode**, its single most likely sequence. Finding the exact mode is also intractable, so they approximate it with the teacher's beam search (decoding that keeps the few highest-scoring partial outputs at each step), and the loss collapses to ordinary cross-entropy on that one output $\hat{y}$:

$$
\mathcal{L}_{\mathrm{SEQ\text{-}KD}} = -\sum_{t \in \mathcal{T}} q(t \mid s) \log p(t \mid s) \;\approx\; -\log p(t = \hat{y} \mid s)
$$
*Kim and Rush, Section 3.2. T is the set of all possible output sequences, q the teacher, p the student, y-hat the teacher's beam-search output.*

So the recipe is: run the teacher's beam search on every training input and train the student with ordinary cross-entropy on the teacher's outputs instead of the human references. One sequence standing in for an exponentially large distribution looks crude; Kim and Rush measured that the teacher's greedy output carries on average only 1.3% of its probability mass. They note that sampling several outputs from the teacher would be the Monte Carlo alternative, but found the approximate mode worked well. Seq-KD needs only the teacher's text, not its probabilities, which is the same shape as the common practice of fine-tuning a small model on text written by a larger one.

Three terms for the results that follow. Translation quality is measured in **BLEU** (BiLingual Evaluation Understudy), a 0 to 100 score of how many n-grams (runs of n consecutive words) of the output also appear in reference translations. **Greedy decoding** picks the single most likely next token at each step, the cheapest way to generate, the same as beam search with a beam of one. Models are described as layers by hidden units: the student is a 2x500 **long short-term memory network** (a recurrent network that reads a sentence one token at a time while carrying a memory cell), meaning 2 layers of 500 units, and the teacher is 4x1000.

**Animation: Kim and Rush, English to German, greedy decoding BLEU**
1. The 84M-parameter 2x500 LSTM student trained on references scores 14.7 BLEU with greedy decoding; the 221M teacher scores 17.7.
2. Word-level distillation adds 0.7 BLEU (15.4).
3. Sequence-level distillation adds 4.2 (18.9), beating the teacher's own greedy output. The paper reports the Seq-KD student puts 16.9% of its mass on its greedy output versus 0.9% for the baseline: it models only the teacher's mode.

Distillation is now a standard step in building small LLMs. The Gemma 2 report, from Google's family of open-weight models (2024), trains its 2B and 9B models (2 and 9 billion parameters) with knowledge distillation instead of plain next-token prediction, minimizing the cross-entropy between teacher and student next-token probabilities, on more than 50 times the compute-optimal number of tokens. Compute-optimal is the training length that scaling-law studies say gives the best model for a fixed compute budget; going far past it costs extra training compute but buys a stronger small model. In an **ablation**, an experiment that changes one ingredient and keeps everything else fixed, a 2B model trained on 500B tokens scored 60.3 on average over three benchmarks from scratch versus 67.7 when distilled from a 7B teacher. Its post-training (the stage after pretraining that turns the model into an instruction-following assistant) also runs distillation from the teacher on the student's own distribution, citing GKD and MiniLLM, the methods of the next lesson.

> **key:** Word-level KD matches the teacher's full next-token distribution at every position of a fixed sequence and needs its probabilities. Seq-KD trains on the teacher's own output text with plain cross-entropy and needs only text. Both train on prefixes the student did not write.

**Quiz:** You can call a strong model only through a text API that returns completions, not probabilities. Which method can you still use?
A. Word-level distillation with soft targets
B. Sequence-level distillation: train the student with cross-entropy on the teacher's generated outputs
C. On-policy GKD with forward KL
D. Logit matching at high temperature

*Answer:* B. Sequence-level distillation: train the student with cross-entropy on the teacher's generated outputs. Seq-KD only needs the teacher's output sequences. Word-level KD, logit matching and GKD all need the teacher's token-level probabilities (white-box access) on the relevant prefixes. Check the provider's terms first: some forbid training competing models on their outputs.

**Quiz:** After "the", the teacher gives cat 0.61 and dog 0.30; the student gives cat 0.35 and dog 0.45. How hard does each method push the student's dog logit down (the gradient on that logit)?
A. Both by 0.45, since cat is the teacher's top word in both cases
B. Word-level KD by 0.45; Seq-KD by 0.15
C. Word-level KD by 0.15; Seq-KD by 0.45
D. Word-level KD not at all; Seq-KD by 0.45

*Answer:* C. Word-level KD by 0.15; Seq-KD by 0.45. The gradient of a cross-entropy on a logit is the student's probability minus the target. Word-level KD's target for dog is the teacher's 0.30, so 0.45 - 0.30 = 0.15. Seq-KD's target is one-hot on cat, so dog's target is 0 and the push is the full 0.45.

## Lesson 7: On-policy distillation in code: student samples, teacher scores

Word-level and sequence-level distillation share a weakness. During training the student always conditions on prefixes written by someone else (the reference or the teacher). At inference it conditions on **its own** previous tokens, and once it makes a mistake it is in territory it never trained on, so errors compound. Agarwal et al. (2023) call this train-inference distribution mismatch and borrow the fix from **imitation learning**, where a learner is trained to copy an expert's actions and suffers the same compounding errors. There the cure is to let the learner act, collect the situations it actually reaches, and have the expert label what it should have done in them. For distillation: train on the student's own outputs, scored by the teacher. In reinforcement learning (RL) terms the model that picks the next token is the **policy**, so training on samples from the current student is **on-policy**. Agarwal et al. call their method **generalized knowledge distillation (GKD)**.

**Animation: One step of on-policy distillation (GKD)**
1. Sample a batch of prompts x. With probability lambda the step is on-policy; otherwise it uses a fixed dataset of sequences.
2. The student generates its own continuation y, mistakes included. No gradient flows through this sampling step.
3. The teacher scores the student's sequence: at every position it returns its full next-token distribution given the student's prefix.
4. Minimize a divergence between teacher and student token distributions on those prefixes and update the student. The teacher gives feedback exactly where the student actually goes.

$$
\mathcal{L}_{\mathrm{GKD}} = (1-\lambda)\, \mathbb{E}_{(x,y)\sim(X,Y)}\!\left[D(p_T \| p_S)(y|x)\right] + \lambda\, \mathbb{E}_{x\sim X}\, \mathbb{E}_{y\sim p_S(\cdot|x)}\!\left[D(p_T \| p_S)(y|x)\right]
$$
*Generalized KD (Agarwal et al.). D averages a token-level divergence over the sequence; lambda is the fraction of student-generated sequences. Lambda = 0 with forward KL is ordinary supervised KD.*

In words: with weight $1 - \lambda$, average the divergence over fixed input and output pairs from a dataset; with weight $\lambda$, average it over outputs the student samples itself for each input. In the formula, E is an expected value, which here simply means an average, and its subscript says what is averaged over: prompts from the prompt set, and outputs sampled from the student.

Why does reverse KL in particular push you to sample from the student? Write it over whole sequences: $\mathrm{KL}(p_S \| p_T) = \sum_y p_S(y|x) \ln \frac{p_S(y|x)}{p_T(y|x)}$. The weights in this sum are the **student's** probabilities, and like the sequence-level sum in the previous lesson it has exponentially many terms. The only practical estimate is an average over sequences sampled from the student. Because the log of a sequence probability is a sum of per-token log-probabilities, each sample splits into per-token terms:

$$
\mathrm{KL}(p_S \| p_T) = \mathbb{E}_{y \sim p_S(\cdot|x)} \sum_{t=1}^{|y|} \Big[ \ln p_S(y_t \mid y_{<t}, x) - \ln p_T(y_t \mid y_{<t}, x) \Big]
$$
*Sequence-level reverse KL as an average over the student's own samples. Each bracket is the per-token log-ratio on a token the student actually chose.*

There is a second consequence. The samples themselves depend on the student's weights, so the exact gradient has a term for how changing the weights changes *which* sequences get sampled. MiniLLM keeps that term and derives it with the **policy gradient theorem** from reinforcement learning (the standard way to differentiate an average taken over samples the model itself draws): each token's log-probability gradient is weighted by $R_t - 1$, where $R_t$ adds up the log-ratios $\ln(p_T/p_S)$ from token $t$ to the end, so an early token is credited for how good the rest of its sequence turned out. GKD and the Thinking Machines recipe below drop the long-range part of that term: they treat each prefix the student produced as fixed and only push the next token toward the teacher, either exactly over the vocabulary (GKD) or with a one-step policy gradient on the sampled token (Thinking Machines). GKD's authors note this keeps training stable and computationally efficient; the price is that the student is not directly rewarded for steering into prefixes where the teacher will be happier later.

The second design choice is the divergence $D$. Ordinary distillation minimizes **forward KL**, $\mathrm{KL}(p_T \| p_S)$, which heavily penalizes the student for giving low probability anywhere the teacher gives mass: it is **mode-covering**. You can read this off the formula: forward KL averages $\ln(p_T / p_S)$ under the teacher, so a word the teacher gives 46% but the student only 0.1% adds $0.46 \ln 460 \approx 2.8$ nats. **Reverse KL**, $\mathrm{KL}(p_S \| p_T)$, penalizes the student for putting mass where the teacher has little: it is **mode-seeking**. Here the average is under the student, so a word the student gives zero probability adds nothing, however much the teacher likes it. When the student is too small to copy the teacher, these give very different students.

**Animation: Forward vs reverse KL with a student too simple to copy the teacher**
1. Teacher's next-token distribution after "a cup of": two good answers, tea and coffee at 46% each, four poor ones at 2%.
2. Simplified toy: the student can only make one smooth bump over this word order. The bump stands in for a student with too little capacity; a real softmax has no word order. Best fit under forward KL (grid search) spreads out to cover both modes and puts 65% of its mass on the poor words.
3. Best fit under reverse KL commits to one mode: 92% on tea, 8% on its neighbors, none on coffee. Less diverse, but its samples are almost always good.

MiniLLM (Gu et al., 2023) argues for reverse KL in generative LLMs so the student does not overestimate low-probability regions of the teacher, and optimizes it with on-policy samples plus three stabilizers: single-step decomposition (to cut gradient variance), teacher-mixed sampling (mixing the teacher into the sampling distribution, against degenerate outputs the teacher happens to score well) and length normalization (against a bias toward short answers). GKD instead uses a generalized Jensen-Shannon divergence $\mathrm{JSD}(\beta)$. It first blends the two distributions into a mixture $M = \beta p_T + (1-\beta) p_S$, then adds $\beta$ times the KL from the teacher to $M$ and $1 - \beta$ times the KL from the student to $M$. Because $M$ is never zero where either distribution has mass, it stays finite, unlike plain KL. Agarwal et al. cite the limit $\mathrm{JSD}(\beta)/\beta \to \mathrm{KL}(p_T \| p_S)$ as $\beta \to 0$, so it behaves like forward KL near 0 and, by symmetry, like reverse KL near 1. The best choice was task-dependent.

**Animation: JSD(beta) on the "a cup of" toy: which student does it prefer?**
1. beta = 0.1: JSD is 0.066 for the spread-out student and 0.129 for the tea-only one, so it prefers covering both modes, like forward KL. Check: JSD/beta at beta = 0.01 is 0.728, close to the forward KL of 0.736.
2. beta = 0.5, the symmetric Jensen-Shannon divergence: 0.197 vs 0.216, a weak preference for the spread student.
3. beta = 0.9: now 0.086 vs 0.064, so it prefers the student that commits to tea, like reverse KL. JSD/(1 - beta) at beta = 0.99 is 0.688 for that student, close to its reverse KL of 0.693.

Here is one on-policy step in code, the recipe Thinking Machines describe (Lu, 2025). Sample a completion from the student with no gradient. Run the teacher on the same prompt and the same tokens to get its log-probability for each sampled token. The per-token reverse KL estimate is $\ln p_S - \ln p_T$ on that token, and its negative is the token's **advantage**, the reinforcement-learning word for how much better than expected an action was. Then take an ordinary policy-gradient step: raise the log-probability of tokens with positive advantage, lower it for negative ones. Their discount factor is zero, so each token is scored only by its own log-ratio.

**Animation: One on-policy step on a 5-token answer**
1. The student samples its own answer. It makes a mistake on the fourth token. No gradient flows through this sampling.
2. The frozen teacher scores exactly those tokens. It agrees with everything except "6", to which it gives probability 0.01.
3. The student's own log-probabilities for the same tokens (0.80, 0.60, 0.90, 0.40, 0.95), this time with gradient.
4. Per-token log-ratio. Near zero where the two agree; 3.69 on "6", where the student is 40 times more confident than the teacher. Their sum, 3.99, is this sample's estimate of the sequence reverse KL.
5. The advantage is the negative log-ratio, detached. The update lowers "6" hard and nudges "is" up slightly (the teacher liked it more than the student did).

```
import torch
import torch.nn.functional as F
torch.manual_seed(0)
V = 6                                    # tiny vocabulary
s_logits = torch.randn(V, requires_grad=True)   # student at one prefix
t_logits = torch.randn(V)                        # frozen teacher, same prefix
log_s = F.log_softmax(s_logits, -1)
log_t = F.log_softmax(t_logits, -1)

# (a) exact per-token reverse KL, summed over the vocabulary (GKD style)
exact = (log_s.exp() * (log_s - log_t)).sum()

# (b) one-sample estimate on tokens the student actually sampled
x = torch.multinomial(log_s.exp().detach(), 200_000, replacement=True)
est = (log_s[x] - log_t[x]).mean()
print(f"exact reverse KL {exact.item():.4f}  sampled estimate {est.item():.4f}")

# (c) the training signal: advantage = -(log p_S - log p_T), no gradient
#     through sampling; REINFORCE-style loss on the sampled tokens
adv = -(log_s[x] - log_t[x]).detach()
loss = -(adv * log_s[x]).mean()
g_pg, = torch.autograd.grad(loss, s_logits, retain_graph=True)
g_kl, = torch.autograd.grad(exact, s_logits)
print("grad via samples", [round(v, 3) for v in g_pg.tolist()])
print("grad of exact KL", [round(v, 3) for v in g_kl.tolist()])
```
*Checking the estimator at one prefix with a 6-token vocabulary, run on CPU. Real output: exact reverse KL 0.5335, sampled estimate 0.5334; grad via samples [0.264, -0.172, -0.031, 0.062, -0.051, -0.071], grad of exact KL [0.263, -0.173, -0.031, 0.062, -0.051, -0.071].*

The check shows that the advantage-weighted loss on sampled tokens has the same gradient as the exact per-token reverse KL. You do not have to write this loop yourself. Hugging Face's TRL library (Transformer Reinforcement Learning, for fine-tuning language models) ships a GKD trainer, now under `trl.experimental.gkd`, whose documented knobs map onto the formula: `lmbda` is the student data fraction $\lambda$, `beta` is the JSD interpolation ($0$ gives forward KL, $1$ reverse KL), `seq_kd` switches on sequence-level KD on teacher outputs, and `max_new_tokens` caps the student's samples. Like GKD's authors, start from a student that has already been fine-tuned with supervision, so its samples are good enough for the teacher's feedback to be useful.

The method has become a standard post-training tool. The Qwen3 report distills its small models in two phases, first off-policy on teacher outputs, then on-policy by aligning the student's logits with a larger teacher's (Qwen3-32B or Qwen3-235B-A22B) on the student's own responses.

**Animation: Qwen3-8B: RL versus on-policy distillation (Table 21)**
1. AIME'24 (competition math). From the same off-policy distilled 8B checkpoint at 55.0, RL reaches 67.6 using 17,920 GPU hours; on-policy distillation reaches 74.4 using 1,800.
2. AIME'25: 42.8, then 55.5 with RL and 65.5 with on-policy distillation, again at about one tenth of RL's GPU hours.

Thinking Machines report the same shape in their own replication: a Qwen3-8B-Base model fine-tuned on 400k reasoning prompts with responses written by QwQ-32B scores 60% on AIME'24; on-policy distillation from a Qwen3 teacher (Qwen3-8B, which they found slightly better than Qwen3-32B) reaches 70% in about 150 steps, which they estimate as 9 to 30 times cheaper than getting there with more supervised fine-tuning. Their explanation is the density of the signal: RL teaches a roughly fixed number of bits per episode, however long it is, while on-policy distillation grades every token.

> **key:** For language models, decide two things: what sequences you train on (references, teacher outputs, or the student's own samples) and which divergence you minimize (forward KL covers all modes, reverse KL picks one). On-policy training fixes the train-inference mismatch, and per-token reverse KL turns the teacher into a dense, per-token reward.

**Quiz:** A student fine-tuned on teacher-written answers does well on short replies but drifts into nonsense on long ones, while the teacher stays on track. Which change targets the cause most directly?
A. Raise the softmax temperature to 10
B. Switch from KL divergence to mean squared error on probabilities
C. Remove the hard-label loss
D. Train on the student's own sampled continuations with teacher token-level feedback (on-policy distillation)

*Answer:* D. Train on the student's own sampled continuations with teacher token-level feedback (on-policy distillation). The symptom is compounding error from train-inference mismatch: the student never trained on its own imperfect prefixes. On-policy distillation (GKD, MiniLLM) samples from the student and asks the teacher what it should have done at each of those prefixes.

**Quiz:** In GKD and in the Thinking Machines recipe, no gradient flows through the student's sampling step. What does that choice give up?
A. The teacher's probabilities, which are no longer needed
B. The term that credits early tokens for steering into later prefixes the teacher prefers, which MiniLLM keeps with a policy gradient
C. Any dependence on the student, so training becomes ordinary supervised fine-tuning on fixed data
D. The ability to use reverse KL; only forward KL remains possible

*Answer:* B. The term that credits early tokens for steering into later prefixes the teacher prefers, which MiniLLM keeps with a policy gradient. Sampling decides which prefixes the student visits. Ignoring its gradient means each token is pushed toward the teacher at the prefix it reached, with no credit for how that choice shaped the rest of the sequence (discount zero). MiniLLM's policy-gradient derivation keeps that long-term term at the cost of higher variance. The samples still come from the current student, so the data stays on-policy.

## Lesson 8: An LLM distillation pipeline: logits, tokenizers, traces, compute

Suppose you have a strong open-weight teacher and want a 2B-parameter student for a product. The loss is settled, but five practical questions come first: should you distill at all, what can you get from the teacher, does the student share its tokenizer, how will you store or serve the teacher's outputs, and where does the student start? The diagram puts them in order. The text starts with storage, the number that surprises people first, and ends with whether to distill at all.

**Animation: Decisions in an LLM distillation pipeline**
1. First question: is distillation cheaper than training the small model on data? A scaling-law study says yes when the teacher already exists or serves many students.
2. What can you get from the teacher? With only generated text, you are doing sequence-level KD: fine-tune on its outputs, including its reasoning traces.
3. With logits, token-level KL needs the same vocabulary. If the tokenizers differ, a loss that compares sorted probabilities still transfers the shape of the distribution.
4. Same vocabulary: run the teacher alongside training or store its top-k log-probabilities once and reuse them for many students.
5. Two more levers: initialize the student by pruning the teacher instead of from scratch, then finish with on-policy distillation on the student's own samples.

**Storage.** Gemma 2's vocabulary has 256,128 entries, so one full next-token distribution in 32-bit floats is $256{,}128 \times 4 = 1{,}024{,}512$ bytes, about 1 MB per token position. For 10 billion positions that is about 10 petabytes. The common fix is to keep only the teacher's **top-k** entries per position: each kept entry is a token id (a 4-byte integer, since ids go past 65,535) and a log-probability (2 bytes in 16-bit floats), plus 2 bytes for the leftover tail mass. With $k = 64$ that is $64 \times 6 + 2 = 386$ bytes per position, 3.86 TB for the same 10 billion positions. Busbridge et al. make the same calculation for their 32,168-entry vocabulary: about 129 KB per token in float32, so all of C4 (the Colossal Clean Crawled Corpus of web text, about 2 trillion tokens) would take roughly 260 petabytes.

**Animation: Storing teacher logits for 10 billion token positions**
1. Top-k storage grows linearly with k: 6 bytes per kept entry plus a 2-byte tail mass, times 10 billion positions. k = 64 is 386 bytes per position, 3.86 TB in total.
2. The full Gemma-sized distribution in 32-bit floats is 1.02 MB per position, about 10,245 TB (10 PB) for the same tokens: 2,654 times the k = 64 store.

Truncation is not free. The kept entries sum to less than 1, and you must decide what to do with the missing mass. **Renormalizing** the top k to sum to 1 tells the student that every other token is impossible, which inflates the top entries. A **tail bucket** stores the missing mass as one extra number and compares it with the student's total probability outside the kept ids, which keeps the overall confidence right but loses how the tail is spread. Busbridge et al. measured the first option: renormalized top-128 targets raised the student's validation loss by 0.11 nats compared with the full 32,168-entry distribution, and top-p truncation at 0.9 by 0.13. Mixing in ordinary next-token cross-entropy on the real data (70% distillation, 30% data) brought top-128 back to within 0.01 nats of full distillation.

**Animation: What top-3 storage does to a teacher distribution**
1. A toy teacher over 8 tokens: 50, 20, 10, 6, 5, 4, 3, 2 percent. Entropy 1.53 nats. The top 3 hold 80% of the mass.
2. Drop the tail and renormalize: 62.5, 25, 12.5, then zeros. Entropy falls to 0.90 nats. A student that matches the real teacher exactly still scores a KL of 0.223 against this target, so training pushes it to be overconfident.
3. Keep a tail bucket: store the top 3 plus one number, the missing 20%, and compare the student's total tail mass with it. The exact teacher now scores 0. Drawn here as 4% each, but only the total is known.

**Quiz:** You stored each position's top-64 teacher entries and renormalized them to sum to 1. Compared with full-distribution distillation, what should you expect, and what is the cheapest mitigation Busbridge et al. found?
A. A student that is too confident on the kept tokens; mix in cross-entropy on the real next tokens
B. A student that is too uncertain; raise the temperature
C. No effect, since the dropped tokens carry almost no probability
D. A student whose vocabulary shrinks to 64 tokens; store the full distribution instead

*Answer:* A. A student that is too confident on the kept tokens; mix in cross-entropy on the real next tokens. Renormalizing assigns zero to every token outside the top k, so the target is sharper than the teacher and even a perfect copy of the teacher is penalized (0.223 nats in the toy). In their study top-128 cost 0.11 nats, and a 0.7 distillation plus 0.3 next-token mix recovered it to within 0.01 nats.

**Different tokenizers.** Token-level KL compares $p_T(v)$ and $p_S(v)$ for the same token $v$. If the teacher splits text into different pieces, there is no shared $v$ and the sequences do not even have the same length, so the loss is undefined. With text-only access you fall back to sequence-level KD, which only needs the teacher's text.

Boizard et al.'s **Universal Logit Distillation (ULD)** keeps a logit-based signal anyway. At each position it sorts the teacher's probabilities and the student's probabilities in decreasing order, pads the shorter vector with zeros to the same length, and sums the absolute differences, a closed form of a **Wasserstein distance** (the minimum cost of moving probability mass to turn one distribution into the other) under the simplifying assumption that every move costs 1. Positions are paired by index up to the shorter of the two tokenized lengths, and the loss is added to the usual cross-entropy with weight 1.5.

$$
\mathcal{L}_{ULD} = \sum_{t=1}^{|x|} \Big[ \mathrm{CE}(t) + \lambda \sum_{i=1}^{|\Omega|} \big| p_S^{\sigma_S(i)} - p_T^{\sigma_T(i)} \big| \Big], \quad |x| = \min(|x_S|, |x_T|)
$$
*sigma_S and sigma_T sort each distribution in decreasing order. Toy example: teacher (0.6, 0.3, 0.1) and student (0.5, 0.25, 0.15, 0.1) give 0.1 + 0.05 + 0.05 + 0.1 = 0.30. The loss matches the shape of the distribution, not which token holds each probability.*

**Reasoning traces.** DeepSeek-R1's small models are sequence-level KD at scale. The team curated about 800,000 samples generated with DeepSeek-R1 (reasoning traces filtered by rejection sampling, plus non-reasoning data) and fine-tuned six open models from the Qwen2.5 and Llama 3.1 and 3.3 families, 1.5B to 70B parameters, for 2 to 3 epochs, with no RL afterward. **Distilling step-by-step** (Hsieh et al., 2023) shows a lighter variant: train the small model on two tasks with task prefixes, predicting the label and, separately, generating the teacher's rationale, with loss $\mathcal{L} = \mathcal{L}_{label} + \lambda \mathcal{L}_{rationale}$. The rationale is not needed at test time. Their 770M-parameter T5 model (a Google encoder-decoder Transformer) beat the 540B-parameter PaLM model prompted with a few worked examples (few-shot) on ANLI, a hard natural-language-inference benchmark, using 80% of the training data.

**Animation: 32B models: large-scale RL vs distilling DeepSeek-R1 (Table 16)**
1. AIME 2024 pass@1 (share of problems solved by one sampled answer, averaged over samples). Over 10,000 steps of RL on the 32B base model reach 47.0. Plain fine-tuning of the same base on R1's samples reaches 72.6. QwQ-32B-Preview, a separate reasoning model, is shown for reference at 50.0.
2. GPQA Diamond (graduate-level science questions): 54.5 for QwQ, 55.0 for RL, 62.1 distilled.
3. LiveCodeBench (recent coding problems): 41.9 for QwQ, 40.2 for RL, 57.2 distilled. The distilled model wins on every benchmark in the table. The teacher, DeepSeek-R1, was itself trained with large-scale RL: distillation copies a capability, it does not create one.

**Start from the teacher.** Minitron (Muralidharan et al., 2024) prunes a trained Nemotron-4 15B model to 8B and 4B (removing layers, attention heads, MLP neurons and embedding channels ranked by importance) and then retrains with distillation from the unpruned model. Minitron 8B used 94B training tokens, against 3.8T for the Nemotron-3 8B trained from scratch, about 40 times fewer, and scored 63.8 versus 54.7 on MMLU, a multiple-choice knowledge test. Their advice: retrain with forward KL on the logits alone unless depth is cut a lot, and prune 15B to 8B to 4B in two steps rather than one, which gave 12% better MMLU than one-shot pruning.

**Is it worth it?** Busbridge et al.'s **distillation scaling law** finds that distillation never reaches a lower loss than supervised training when both get enough data and compute. It is more efficient when the student's token budget stays under a size-dependent threshold and a teacher already exists or will serve more than one student. If you must train a teacher just to distill a single student, supervised training is generally preferable.

> **key:** Before writing an LLM distillation loss: confirm a teacher exists or will be reused; use logits when you can, text (Seq-KD, traces) when you cannot; store top-k with a tail bucket or mix in data loss; switch to a sorted-probability loss across tokenizers; and consider starting the student from a pruned teacher.

**Quiz:** Your teacher uses a 150k-entry tokenizer and your student a 32k one, but you do have the teacher's full logits. Which option gives a logit-level signal at all?
A. Token-level forward KL after truncating the teacher to 32k entries
B. Token-level reverse KL, which does not need a shared vocabulary
C. On-policy GKD with beta = 0.5
D. ULD: sort both distributions at each position, pad, and penalize the absolute differences

*Answer:* D. ULD: sort both distributions at each position, pad, and penalize the absolute differences. Every KL or JSD variant compares probabilities of the same token, which needs a shared vocabulary; truncating to 32k entries does not make the ids mean the same strings. ULD compares sorted probability vectors, so it only transfers the shape of the distribution, but it works across tokenizers. Seq-KD on generated text is the other option.

**Quiz:** You need one 1B model for a niche task, and no suitable teacher exists. Training a 7B teacher first would cost more than training the 1B model on your data directly. What does the distillation scaling law suggest?
A. Always distill: students beat supervised models at every compute budget
B. Distill, but use a teacher smaller than the student
C. Train the 1B model with supervised learning; distillation pays off when the teacher already exists or serves many students
D. Use top-k storage, which removes the teacher's training cost

*Answer:* C. Train the 1B model with supervised learning; distillation pays off when the teacher already exists or serves many students. Busbridge et al. find that if a teacher must be trained just to distill a single student, supervised learning is generally preferable. Distillation wins when the teacher's cost is already paid or shared across many students, and when the student's token budget is below a size-dependent threshold.

## Lesson 9: When distillation works, when it fails, and what it costs

DistilBERT (Sanh et al., 2019) is a compact case study. Its teacher is BERT-base, the 12-layer encoder pretrained by masked language modeling that lesson 5 introduced, with 110M parameters.

The student keeps BERT's architecture but halves the number of layers (removing token-type embeddings, which mark whether a token belongs to the first or second sentence of a pair, and the pooler, a final layer that turns the first token's vector into a summary of the whole input), because the authors found layer count mattered more for speed than hidden size. Since the hidden sizes match, they **initialize the student from the teacher** by taking one layer out of two.

Results are reported on GLUE (General Language Understanding Evaluation), a benchmark of nine English language-understanding tasks averaged into a macro-score, a plain average in which every task counts equally. DistilBERT was trained on the same corpus as BERT, on 8 V100 GPUs for about 90 hours.

**Animation: DistilBERT's triple loss**
1. Initialization: the 6-layer student copies one of every two teacher layers. The ablation says random init costs 3.69 GLUE points.
2. L_ce: Hinton-style soft-target loss between teacher and student output distributions, same temperature for both.
3. L_cos: a cosine loss pulls the student's last-layer hidden states toward the teacher's direction at every non-padding token (lesson 5 writes it out). Feature distillation: internal representations, not just outputs.
4. L_mlm: the usual masked-language-model loss on the real tokens, the hard-label term. The final objective is a linear combination of all three.

**Animation: DistilBERT ablation: GLUE points lost when removing a piece**
1. Table 4 of the paper. Dropping the soft-target loss costs 2.96 macro-score points, the hidden-state loss 1.46, the masked-LM loss only 0.31.
2. Initializing the student randomly instead of from teacher layers costs 3.69 points, the largest single drop. Where the student starts matters as much as what it is trained on.

The result: 40% fewer parameters (66M vs 110M), a GLUE dev macro-score (on the development set, the held-out split used for reporting) of 77.0 versus BERT-base's 79.5 (about 97% retained), and a CPU inference pass over the GLUE STS-B task (Semantic Textual Similarity Benchmark: rate how similar in meaning two sentences are) at batch size 1 in 410 s versus 668 s, which the paper reports as 60% faster. Its $L_{cos}$ term is the feature distillation of lesson 5, and the ablation above shows it is worth 1.46 GLUE points on top of the soft targets.

Now the failures. Intuition says a better teacher makes a better student. Cho and Hariharan (2019) found otherwise: larger, more accurate teachers often do not make better teachers, because a small student cannot mimic them (its KL to the teacher stays high even during training). Their effective fix was to **early-stop the teacher** and to stop distillation partway through training, finishing on the label loss alone, so the student can fit the training loss. They also report that a sequence of distillation steps did not fix the gap in their ImageNet test. (ImageNet and ResNets, recalled from the prerequisite course, were already used in lesson 4.) Mirzadeh et al. (2019) attack the same **capacity gap** with a **teacher assistant**: an intermediate-sized network distilled from the teacher, which then teaches the student.

**Animation: Bridging a capacity gap with a teacher assistant**
1. Direct distillation across a big gap: the student cannot match the teacher's outputs, and Mirzadeh et al. show it can end up worse than with a smaller teacher.
2. Insert an intermediate network. First distill the teacher into the assistant, a smaller gap it can bridge.
3. Then distill the assistant into the student. Each step crosses a gap the learner can handle. Cho and Hariharan's alternative: keep one step but early-stop the teacher so its outputs are easier to mimic.

Two more findings sharpen what distillation actually does. Stanton et al. (2021) are the source of the fidelity and generalization split from lesson 4. They find a surprisingly large discrepancy between teacher and student predictions even when the student has enough capacity to match exactly, trace it largely to optimization difficulty, and show that closer matching does not always give better generalization. Furlanello et al. (2018) train **born-again networks**, students the same size as their teachers, which outperformed their teachers on CIFAR and language modeling. CIFAR-10 and CIFAR-100 are datasets of 60,000 small 32 by 32 color images in 10 or 100 classes. The result: the soft targets act as a powerful regularizer, not only as compression.

Distillation can also transfer an **inductive bias**, the built-in assumptions that decide what a model learns easily, rather than compress. DeiT (Touvron et al., 2020) trains a vision transformer on ImageNet with a convolutional network (RegNetY-16GF, 84M parameters) as teacher, because a convnet teacher gave better results than a transformer teacher, which the authors attribute to the inductive bias the student inherits. The student gets an extra **distillation token**: a learned input vector added to the image patches, like the class token whose output the classifier reads, but trained to predict the teacher's label.

In this setting **hard-label distillation**, a loss split half and half between the true label and the teacher's top-1 class, beat soft distillation, despite lesson 1's warning about top-1 targets: 83.0% versus 81.8% top-1 at 224 by 224 resolution. The teacher's hard label is computed on each augmented view, so it can change with the crop, the same consistency idea as lesson 4.

> **warn:** A more accurate teacher is not automatically a better teacher, and a student that improves is not necessarily copying its teacher. Measure student accuracy directly; try a smaller or early-stopped teacher, or a teacher assistant, when the gap is large.

Costs to plan for:

- **Teacher compute**: every training example needs a teacher forward pass, and on-policy methods also need student generation. Seq-KD front-loads this as a one-time generation job.
- **Storage**: about 1 MB per token position for a full Gemma-sized distribution, so run the teacher online or store top-k (lesson 8).
- **Compatibility**: token-level methods need the teacher's probabilities over the same vocabulary as the student. With only text access you are limited to sequence-level methods; lesson 8 covers a loss that works across tokenizers.
- **It stacks with other compression**: Kim and Rush pruned their distilled student further (pruning deletes the least important weights), and DistilBERT notes quantization (storing weights in fewer bits, such as 8-bit integers) is orthogonal: the two savings combine.

> **key:** Distillation trades extra training compute (running a teacher) for a cheaper model to serve. It works best when the student can realistically imitate the teacher; when the gap is large, shrink it with an assistant or an easier teacher.

**Quiz:** You distill a ResNet student from a ResNet-18 teacher and then from a much larger, more accurate teacher. The student does worse with the larger teacher. Which next step is supported by the research in this lesson?
A. Distill through an intermediate teacher assistant, or use an early-stopped teacher
B. Use an even larger teacher so the soft targets are more accurate
C. Drop the soft targets and train only on hard labels
D. Raise T to 100 so the targets become uniform

*Answer:* A. Distill through an intermediate teacher assistant, or use an early-stopped teacher. This is the capacity-gap failure described by Cho and Hariharan and by Mirzadeh et al. Both an intermediate-size teacher assistant and an early-stopped (less sharp, easier to mimic) teacher are reported fixes. A larger teacher makes the gap worse.

**Quiz:** A born-again network (same architecture as its teacher, trained on the teacher's outputs) beats its teacher on CIFAR-100. What does this show?
A. The student copied the teacher's weights exactly
B. Teachers should always be smaller than students
C. Distillation's benefit is not only compression: soft targets also improve generalization
D. Distillation only works when fidelity is perfect

*Answer:* C. Distillation's benefit is not only compression: soft targets also improve generalization. No compression happened, yet the student generalized better. Combined with Stanton et al.'s finding that students often do not match their teachers closely, this shows the soft-target signal acts as a regularizer, not just as a copy mechanism.

**Quiz:** DeiT computes the teacher's hard label on every augmented crop the student sees, not once per image. Which earlier idea is this, and what goes wrong without it?
A. Patience: without it the schedule is too short to fit the teacher
B. Consistency: a label computed once per image can describe a different crop from the one the student sees
C. Temperature: hard labels need the T squared factor
D. Capacity gap: the teacher is too large for the student

*Answer:* B. Consistency: a label computed once per image can describe a different crop from the one the student sees. DeiT notes the teacher's hard label may change with the augmentation. Computing it on the student's exact view is Beyer et al.'s consistent teaching (lesson 4); a label cached once per image is the fixed-teacher setup that overfits on long runs.

## Sources

- [Hinton, Vinyals, Dean: Distilling the Knowledge in a Neural Network (2015)](https://arxiv.org/abs/1503.02531)
- [Sanh et al.: DistilBERT, a distilled version of BERT (2019)](https://arxiv.org/abs/1910.01108)
- [Kim and Rush: Sequence-Level Knowledge Distillation (2016)](https://arxiv.org/abs/1606.07947)
- [Agarwal et al.: On-Policy Distillation of Language Models (GKD, 2023)](https://arxiv.org/abs/2306.13649)
- [Gu et al.: MiniLLM, On-Policy Distillation of LLMs (2023)](https://arxiv.org/abs/2306.08543)
- [Gemma Team: Gemma 2 technical report (2024)](https://arxiv.org/abs/2408.00118)
- [Romero et al.: FitNets, Hints for Thin Deep Nets (2014)](https://arxiv.org/abs/1412.6550)
- [Cho and Hariharan: On the Efficacy of Knowledge Distillation (2019)](https://arxiv.org/abs/1910.01348)
- [Mirzadeh et al.: Improved KD via Teacher Assistant (2019)](https://arxiv.org/abs/1902.03393)
- [Stanton et al.: Does Knowledge Distillation Really Work? (2021)](https://arxiv.org/abs/2106.05945)
- [Furlanello et al.: Born-Again Neural Networks (2018)](https://arxiv.org/abs/1805.04770)
- [PyTorch tutorial: Knowledge Distillation](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)
- [Beyer et al.: Knowledge distillation: A good teacher is patient and consistent (2021)](https://arxiv.org/abs/2106.05237)
- [Zagoruyko and Komodakis: Paying More Attention to Attention (ICLR 2017)](https://arxiv.org/abs/1612.03928)
- [Jiao et al.: TinyBERT, Distilling BERT for Natural Language Understanding (2019)](https://arxiv.org/abs/1909.10351)
- [Touvron et al.: Training data-efficient image transformers and distillation through attention (DeiT, 2020)](https://arxiv.org/abs/2012.12877)
- [Boizard et al.: Towards Cross-Tokenizer Distillation, the Universal Logit Distillation Loss (2024)](https://arxiv.org/abs/2402.12030)
- [DeepSeek-AI: DeepSeek-R1 (2025), distilled models in Appendix F](https://arxiv.org/abs/2501.12948)
- [Hsieh et al.: Distilling Step-by-Step (2023)](https://arxiv.org/abs/2305.02301)
- [Muralidharan et al.: Compact Language Models via Pruning and Knowledge Distillation (Minitron, 2024)](https://arxiv.org/abs/2407.14679)
- [Busbridge et al.: Distillation Scaling Laws (2025)](https://arxiv.org/abs/2502.08606)
- [Hugging Face TRL docs: GKD Trainer](https://huggingface.co/docs/trl/main/en/gkd_trainer)
- [Lu and Thinking Machines Lab: On-Policy Distillation (2025)](https://thinkingmachines.ai/blog/on-policy-distillation/)
- [Qwen Team: Qwen3 Technical Report (2025), Table 21](https://arxiv.org/abs/2505.09388)
