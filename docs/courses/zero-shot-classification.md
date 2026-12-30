# Zero-shot classification: labels chosen at inference time

Classify text or images into labels written at runtime: NLI, embeddings and LLM scoring, classic attribute ZSL, LLM-written class descriptions, calibration, few-shot adapters, and a measured lab.

Applied AI · Core · 10 lessons · about 135 minutes · https://devdump.katkode.com/courses/zero-shot-classification

Why it matters: Zero-shot labels come from CLIP text embeddings.

Prerequisites: [CLIP and image embeddings: learning vision from captions](https://devdump.katkode.com/courses/clip-image-embeddings.md)

## What you will learn

- Explain how NLI, embedding, and LLM scorers all turn labels into text and score them against the input
- Compute DAP scores and the generalized zero-shot harmonic mean, and check a zero-shot claim for train-test overlap
- Compute single-label and multi-label scores from NLI logits and explain why multi_label changes the result
- Compare T x N cross-encoder cost with T + N embedding cost and choose a family for a workload
- Score multi-token labels by full sequence log-probability and remove label bias with contextual calibration
- Choose thresholds from precision and recall, and measure ECE before and after temperature scaling
- Apply Tip-Adapter's cache and choose between zero-shot, Tip-Adapter, CoOp and SetFit by label budget
- Measure accuracy, parse failures and cost per 1,000 items for embedding and LLM classifiers on a dev set

## Lesson 1: Classifying with labels chosen at inference time

A normal text classifier is trained on a fixed label set. Its last layer has one output per label, so adding a label such as *refund request* means collecting labeled examples and retraining.

**Zero-shot classification** removes that step: you choose the labels at inference time, as plain text, and a model that was never trained on those labels scores each one. Yin, Hay, and Roth (2019) call the strict version *label-fully-unseen*: no labeled training data for any of the labels.

Every zero-shot classifier uses the same trick. First turn each label into text, either through a template (`This text is about {label}.`) or a longer description. Then score how well the input matches each label text with a model pretrained on some other, general task. Finally, apply a decision rule: pick the top label (the argmax, the label with the highest score), or keep every label above a threshold.

This course covers three families of scorer, which differ in what the general task was:

- **NLI entailment**: a model trained to decide whether one sentence implies another.
- **Embedding similarity**: the cosine between an embedding of the input and an embedding of each label description.
- **LLM prompting**: ask a language model which label fits and read the probability of each label.

**Animation: One recipe, three scorers**
1. The labels are just strings supplied at inference time. The first step is always to turn each one into a piece of text the pretrained model can read.
2. NLI scorer: the input is the premise and each filled-in template is a hypothesis. One forward pass, one full run of the model, per (text, label) pair.
3. Embedding scorer: the input and every label description are embedded separately, then compared with a cosine. Label embeddings can be computed once and cached.
4. LLM scorer: the labels go into a prompt and the model's probability for each label name becomes its score.
5. All three end the same way: one score per label, then argmax for single-label tasks or a threshold for multi-label tasks. Lesson 7 is about choosing that rule.

You have already seen one instance of this recipe. The CLIP course (its lesson 5) built a zero-shot image classifier from prompts such as `A photo of a {label}.`, averaged many templates per class in embedding space, and compared each image with one text vector per class.

That gives the cost model for this whole course. With an embedding scorer the label texts are turned into the classifier's weights once per label set, and each input then pays only for its own scoring; NLI and LLM scorers read the label text again with every input. How expensive that scoring is depends on the family: lessons 3 to 6 work it out for each one, and lessons 9 and 10 measure it.

> **key:** In a zero-shot classifier, the label text plays the role of the trained weights. Changing a label's wording changes the classifier, so wording, templates, and descriptions are design decisions you test, not decoration.

> **warn:** Zero-shot does not mean zero data. You still need a small labeled set to compare templates, pick thresholds, and measure accuracy. It also does not mean the model never saw your concepts: web-scale pretraining may contain your labels and even your test examples, which inflates zero-shot claims. Lesson 2 shows how the field learned this. The CLIP paper also reports a ceiling: on most of its datasets, zero-shot CLIP was 10% to 25% below a fully supervised linear classifier on the same features.

**Quiz:** A support-ticket router uses an NLI zero-shot classifier with 6 labels. Product asks for a 7th label, refund request. What is the minimum change?
A. Add a 7th output unit to the model and fine-tune it on refund tickets
B. Append the string refund request to the label list, then re-check accuracy on a small labeled set
C. Retrain the NLI model on MNLI with refund examples added
D. Nothing: the model will start emitting the new label on its own

*Answer:* B. Append the string refund request to the label list, then re-check accuracy on a small labeled set. The label set is an input at inference time, so adding a label is a one-line change. The model is never retrained. You should still re-check accuracy, because the new label competes with the existing ones and may steal their mass. The model cannot emit a label you did not pass in.

**Quiz:** An embedding classifier routes tickets with the label complaint. A teammate renames it customer complaint for the dashboard. What changed?
A. Only the display name; the classifier is the same
B. The classifier: the label's vector, its cosines and any tuned threshold can all change, so re-check on the dev set
C. Every input must be re-embedded
D. Nothing, because synonyms embed to the same vector

*Answer:* B. The classifier: the label's vector, its cosines and any tuned threshold can all change, so re-check on the dev set. The label text is the classifier's weights. A new wording gives a new label vector, so rankings and the cosine scale can move (lesson 4 shows a threshold that stops working after a rewording). Input embeddings do not depend on the labels, so only the label is re-embedded.

## Lesson 2: What zero-shot meant before CLIP: attributes, unseen classes, leakage

Imagine an image model trained on photos of horses, tigers and pandas, the **seen classes**. At test time it must recognize a zebra, an **unseen class**: no zebra photo was in training, and the output layer has no zebra unit.

Classic **zero-shot learning (ZSL)** solves this with *side information*: a description of every class, seen or unseen, in a shared vocabulary. The usual choice is a vector of **attributes** such as *has stripes*, *has hooves*, *white fur*, *swims*, or a word vector for the class name. Xian, Lampert, Schiele and Akata (2017) state the rule: training and test classes are disjoint, and in the classic setting the model only chooses among the unseen classes.

**Direct Attribute Prediction (DAP)**, by Lampert and colleagues, is the historical baseline. Train one probabilistic binary classifier per attribute on seen-class images, so the model learns *stripes* from tigers and *hooves* from horses. For a new image, predict the probability of each attribute, then pick the unseen class whose attribute vector best explains those predictions.

In the formula, $a^c_m$ is the value (0 or 1) of attribute m for class c, $p(a^c_m \mid x)$ is the predicted probability that the image has that value, and $p(a^c_m)$ is the prior, the mean of the attribute over the training classes. Dividing by the prior stops common attributes from dominating.

$$
f(x)=\arg\max_{c}\ \prod_{m=1}^{M}\frac{p(a^c_m\mid x)}{p(a^c_m)}
$$
*DAP as written in Xian et al., Eq. 12. When a class lacks attribute m, the factor uses the probability of its absence: (1 minus p) divided by (1 minus the prior).*

**Animation: Class attributes, one image's predictions, and the priors**
1. Top rows: each class's attribute vector (illustrative toy). Zebras have stripes and hooves; polar bears are white and swim; dolphins swim. Horse is a seen class.
2. Attribute classifiers trained on seen classes look at image A, a zebra photo: stripes 0.8, hooves 0.6, white fur 0.3, swims 0.1.
3. The priors are the attribute means over training classes (illustrative values, as if from a larger set of seen classes). Stripes are rare (0.2), so a confident stripe prediction counts for a lot: 0.8 / 0.2 = 4.0.

**Animation: DAP scores, classic versus generalized setting**
1. Image A, classic ZSL (unseen classes only). Zebra: 4.0 x 1.5 x 0.875 x 1.286 = 6.75. Polar bear 0.083, dolphin 0.049. Zebra wins easily.
2. Generalized ZSL adds the seen classes to the candidates. Horse scores 0.422 because its only missing factor is stripes (0.2 / 0.8 = 0.25). Zebra still wins.
3. Image B is a blurry zebra: the stripe detector, trained on tigers, says 0.15 (hooves 0.7, white fur 0.1, swims 0.1). Now zebra scores 1.898 and the seen class horse 2.689: the seen class steals the prediction.

The third scene is the problem Xian et al. built their benchmark around. In **generalized zero-shot learning (GZSL)** the test images can come from seen or unseen classes and the model chooses among all of them, which is the realistic case. Seen classes act as distractors, and methods are biased toward them because every component was trained on seen-class images.

Two evaluation rules follow. First, average accuracy **per class**, so a few crowded classes cannot hide failures on rare ones. Second, combine seen accuracy and unseen accuracy with a **harmonic mean** H, which is high only when both are.

$$
\text{acc}_{\mathcal{Y}}=\frac{1}{\lvert\mathcal{Y}\rvert}\sum_{c=1}^{\lvert\mathcal{Y}\rvert}\frac{\#\,\text{correct in } c}{\#\,\text{samples in } c},\qquad H=\frac{2\,\text{acc}_{tr}\,\text{acc}_{ts}}{\text{acc}_{tr}+\text{acc}_{ts}}
$$
*Xian et al., Eqs. 21 and 22. acc_tr is per-class accuracy on images of seen (training) classes, acc_ts on images of unseen (test) classes.*

**Predict:** A GZSL model gets 90% per-class accuracy on seen-class images and 10% on unseen-class images. What are the arithmetic mean and the harmonic mean H?

*Answer:* Arithmetic mean 50%, which looks respectable. H = 2 x 0.9 x 0.1 / (0.9 + 0.1) = 0.18, or 18%, which exposes a model that mostly ignores unseen classes. Xian et al. chose H for exactly this reason. Their DAP result on AWA1 in the GZSL setting was the extreme case: 88.7 on seen classes, 0.0 on unseen, so H = 0.0. ALE, a method that learns a compatibility score between image features and class attributes, reached 76.1 and 16.8, H = 27.5.

Xian et al. also found a leak. Zero-shot assumes the test classes were never trained on, but the image features came from a ResNet pretrained on ImageNet's 1,000 classes, and that counts as training. In the standard splits, 6 of the 10 test classes of AWA1 (Animals with Attributes: 50 animal classes, 85 attributes) and 7 of the 12 of aPY (attribute Pascal and Yahoo: 32 object classes, 64 attributes) were ImageNet classes, and accuracy on those overlapping classes was higher than on the rest. They proposed new splits in which no test class appears in ImageNet-1K, and the paper's abstract calls some earlier published results flawed for exactly this reason.

Web-scale models make the question harder, because nobody can list what is in 400 million image-text pairs. The CLIP paper therefore measured overlap instead of assuming none: a duplicate detector over 35 evaluation datasets found a median overlap of 2.2% and an average of 3.2%. The largest accuracy gain from overlap was 0.6% on Birdsnap (12.1% overlap); Country211 overlapped 21.5% yet gained only 0.2%.

So in modern usage *zero-shot* means **no labeled examples of your task**, Yin, Hay and Roth's label-fully-unseen setting, not concepts the model has never seen. For your own evaluation, build the test set from fresh data, such as recent tickets rather than a public benchmark, and check for near-duplicates of test items in anything you used for prompts or descriptions.

> **key:** A zero-shot claim is only as good as its split. Ask two questions: does the test set contain classes or examples the model (or its feature extractor) was trained on, and are seen and unseen classes evaluated together, with per-class accuracy and a harmonic mean?

**Quiz:** A paper reports 70% zero-shot accuracy on 10 animal classes using features from a backbone pretrained on ImageNet-1K. 6 of the 10 test classes are ImageNet classes. What is the right reading?
A. The result is invalid and must be discarded
B. The result is optimistic: those 6 classes were effectively trained on, so the number mixes supervised and zero-shot accuracy; re-test on classes absent from ImageNet-1K
C. The result is pessimistic, because overlap only adds noise
D. Overlap does not matter when the classifier on top uses attributes

*Answer:* B. The result is optimistic: those 6 classes were effectively trained on, so the number mixes supervised and zero-shot accuracy; re-test on classes absent from ImageNet-1K. This is the situation Xian et al. found in AWA1, where accuracy on the overlapping classes was higher than on the others. The number is not meaningless, but it is not a zero-shot number either. Their fix was a split whose test classes are absent from the pretraining classes.

**Quiz:** In the generalized setting, model X gets 80% on seen and 20% on unseen classes; model Y gets 60% and 45%. Which ranks higher by H?
A. X: H is 0.50 for X and 0.45 for Y
B. They tie
C. Y: H is 0.32 for X and about 0.51 for Y
D. X: H rewards the higher seen accuracy

*Answer:* C. Y: H is 0.32 for X and about 0.51 for Y. H(X) = 2 x 0.8 x 0.2 / 1.0 = 0.32 and H(Y) = 2 x 0.6 x 0.45 / 1.05 = 0.514. The harmonic mean punishes the lopsided model, which is why Xian et al. prefer it to the arithmetic mean.

## Lesson 3: NLI entailment: is the label a true statement about the text?

**Natural language inference (NLI)** is a sentence-pair task. Given a *premise* and a *hypothesis*, a model predicts one of three labels: *entailment* (the premise implies the hypothesis), *neutral*, or *contradiction*. MNLI, short for Multi-Genre Natural Language Inference, is a public NLI dataset of about 433,000 crowd-labeled sentence pairs whose premises come from ten genres of spoken and written English. Models fine-tuned on it are widely available.

Yin, Hay, and Roth observed that classification can be read as entailment: deciding whether a text is about sport is deciding whether the text entails the sentence *this text is about sport*. So the input text becomes the premise, and each label is slotted into a template to make a hypothesis. Their templates were `this text is about ?` for topics, `this text expresses ?` for emotions, and `The people there need ?` for disaster situations.

The model is a cross-encoder: it reads premise and hypothesis together as one sequence, so it can attend across both. The price is one forward pass per (text, label) pair. Classifying T texts against N labels costs T x N passes, and nothing can be cached across labels.

Our running example has 3 short texts and 4 labels (sports, technology, politics, complaint):

- **T1**: The battery died after two days and support never replied. (gold: complaint, technology)
- **T2**: Our team won the final in overtime last night. (gold: sports)
- **T3**: New tariffs will raise prices on imported phones. (gold: politics, technology)

*Gold* labels are the correct answers a person assigned; the first one listed is the primary one.

A **logit** is the raw score a model gives a class before a softmax turns the scores into probabilities. An NLI model outputs three logits per pair, one each for contradiction, neutral and entailment. The logits below are illustrative numbers chosen for teaching, not outputs of a real model. Everything derived from them is computed exactly.

**Animation: Entailment logits: 3 texts x 4 hypotheses**
1. Each cell is the entailment logit for premise = text, hypothesis = the label in a template such as This text is about {label}. That is 12 forward passes for 3 texts and 4 labels (illustrative values).
2. T1 has two high cells: technology (1.8) and complaint (2.4). Both hypotheses are plausibly true, which matters for how we turn logits into scores.
3. T2 is clear: only sports (3.1) is positive. Any sensible decision rule picks sports.
4. T3 is mostly politics (2.0), but technology (0.6) and complaint (0.3) are close to zero. These borderline cells are where the decision rule decides the outcome.

The Hugging Face `zero-shot-classification` pipeline implements this method. Its default `hypothesis_template` is `This example is {}.` and its default model is `facebook/bart-large-mnli`: BART, a transformer encoder-decoder from Facebook AI (Lewis et al., 2019), in its large size, fine-tuned on MNLI. The source code turns logits into scores in one of two ways, chosen by the `multi_label` flag:

$$
\text{multi\_label=False:}\quad s_j=\frac{e^{z^{\text{ent}}_j}}{\sum_{k=1}^{N} e^{z^{\text{ent}}_k}}\qquad \text{multi\_label=True:}\quad s_j=\frac{e^{z^{\text{ent}}_j}}{e^{z^{\text{ent}}_j}+e^{z^{\text{con}}_j}}
$$
*Left: softmax of the entailment logits across the N labels, so scores sum to 1. Right: for each label alone, softmax over just entailment and contradiction. The neutral logit is dropped in both.*

**Predict:** T1 is both a technology problem and a complaint. With multi_label=False, will both labels get a high score?

*Answer:* No. The softmax across labels forces the scores to sum to 1, so the two true labels split the mass: complaint 0.638 and technology 0.350. With multi_label=True each label is judged on its own: complaint 0.985, technology 0.943. Use the first rule when exactly one label is correct, the second when several can be.

Where those numbers come from. A softmax raises e to each logit and divides by the sum. For T1, e to the 2.4 is 11.02, e to the 1.8 is 6.05, and e to the two negative logits adds only 0.19, so the sum is 17.27 and complaint gets 11.02 / 17.27 = 0.638.

The multi-label rule is the same softmax over just two logits. Divide its top and bottom by e to the entailment logit and it becomes 1 / (1 + e to the minus (entailment minus contradiction)), which is the **sigmoid** of the gap between the two logits. So only the gap matters: for T1 and complaint the gap is 2.4 minus negative 1.8 = 4.2, and the sigmoid of 4.2 is 0.985.

**Animation: Same logits, two scoring rules**
1. T1, multi_label=False: softmax of entailment logits (-2.5, 1.8, -2.2, 2.4) across labels. Complaint wins with 0.638; technology gets 0.350 even though it is also true.
2. T1, multi_label=True: each label gets sigmoid(entailment minus contradiction). With contradiction logits -1.0 and -1.8, technology is sigmoid(2.8) = 0.943 and complaint sigmoid(4.2) = 0.985: both can be kept.
3. T3, multi_label=False: politics 0.695, technology 0.171, complaint 0.127. The argmax is right; the second true label looks weak.
4. T3, multi_label=True: politics 0.961, technology 0.646, complaint 0.574. Complaint is wrong but scores above 0.5, so a 0.5 threshold would add a false label. Lesson 7 picks the threshold.

```
from transformers import pipeline

clf = pipeline("zero-shot-classification", model="facebook/bart-large-mnli")

out = clf(
    "The battery died after two days and support never replied.",
    candidate_labels=["sports", "technology", "politics", "complaint"],
    hypothesis_template="This text is about {}.",
    multi_label=True,  # score each label independently
)
print(out["labels"], out["scores"])  # labels sorted by score
```
*Pipeline call. The pipeline builds one (text, hypothesis) pair per label and runs them through the NLI model.*

Dropping neutral has a side effect. For T3 and technology, the full three-way softmax over (contradiction, neutral, entailment) logits (0.0, 1.0, 0.6) gives 0.180, 0.491, 0.329: the model mostly says *neutral*. The multi-label score ignores that and reports 0.646, the share of entailment among the two remaining options.

On evidence: Yin, Hay, and Roth tested NLI models built on BERT-base, the smaller size of BERT, Google's 2018 pretrained transformer encoder, on unseen labels in 2019. For topics, plain label words in the hypothesis beat definitions taken from WordNet, a hand-built dictionary of English word senses, by a wide margin (MNLI model: 43.4 versus 17.2 accuracy). The ensemble of their entailment models reached 45.7 on topics versus 35.7 for a word2vec baseline, which adds up pretrained word vectors (Mikolov et al., 2013) for the text and for each label and picks the label with the highest cosine, but a classifier trained on Wikipedia categories scored 52.1, so entailment was strong but not always best.

Which NLI model? `facebook/bart-large-mnli` is the pipeline's default, but models trained on several NLI datasets plus synthetic classification data now exist for exactly this use. Moritz Laurer's `zeroshot-v2.0` model card evaluates them on 28 text classification tasks that were left out of training: mean macro-F1 (F1, the precision-recall score of lesson 7, averaged equally over classes) was 0.497 for bart-large-mnli and 0.676 for `deberta-v3-large-zeroshot-v2.0-c`; on banking77, 0.312 versus 0.513. These models have two outputs, entailment and not entailment, and the pipeline source handles that: with multi_label it uses the non-entailment column in place of contradiction. The same card points to `bge-m3-zeroshot-v2.0` for non-English text and notes multilingual models score lower. Lesson 10 shows the code for such a comparison on your own data, though it does not run it.

> **warn:** A multi_label score near 0.6 is not a 60% chance the label applies. It is the entailment share after throwing away the neutral mass, from a model trained on MNLI sentence pairs, not on your labels. Treat it as a ranking score and set thresholds on labeled data.

**Quiz:** You run the NLI pipeline on 1,000 tickets with 50 candidate labels. How many NLI forward passes (one per sequence pair) does that take?
A. 50, one per label, cached across tickets
B. 1,000, one per ticket
C. 1,050
D. 50,000

*Answer:* D. 50,000. The cross-encoder needs the premise and hypothesis together, so every (ticket, label) pair is its own forward pass: 1,000 x 50 = 50,000. Nothing about a label can be cached, because its representation depends on the ticket. This is the main cost of the NLI approach and grows linearly with the number of labels.

**Quiz:** A teammate calls the pipeline with multi_label=False and keeps every label scoring above 0.5 as the ticket's tag set. What goes wrong?
A. At most one label can ever exceed 0.5, because the scores across labels sum to 1, so the system can never return two tags
B. Nothing; that is the intended way to do multi-label classification
C. Scores can exceed 1, so too many tags are returned
D. The neutral logit is added back in, inflating every score

*Answer:* A. At most one label can ever exceed 0.5, because the scores across labels sum to 1, so the system can never return two tags. With multi_label=False the scores come from one softmax across labels and sum to 1, so two labels cannot both exceed 0.5. A ticket like T1 with two true labels gets 0.638 and 0.350 and loses technology. For several labels per input, use multi_label=True, which scores each label on its own.

## Lesson 4: Embedding similarity with label descriptions

The second family uses a **bi-encoder**: one model maps any text to a vector, and texts are compared with cosine similarity. CLIP's zero-shot classifier is this design with an image encoder on one side. For text-only tasks, use a sentence-embedding model on both sides.

The classifier is: embed the input once, embed each label text once, compute the cosine to each label, and take the largest. The OpenAI Cookbook's zero-shot embedding example does exactly this for review sentiment, and reports that descriptive label texts such as `An Amazon review with a negative sentiment.` did better than the bare words *negative* and *positive*.

Because label embeddings do not depend on the input, they are computed once and cached. Classifying T texts against N labels costs T + N encoder passes instead of the T x N passes of NLI. For our example that is 3 + 4 = 7 passes versus 12, and adding another text costs one pass no matter how many labels there are. With thousands of labels, the label vectors can even sit in a vector index, a structure built for fast nearest-neighbor search over many vectors.

The matrix below shows illustrative cosines (not from a real model) for two versions of the labels: bare names, then one-sentence descriptions such as *A customer complaining about a product or service* and *News about government, laws, taxes or elections*.

**Animation: Cosine to each label: bare names versus descriptions**
1. Bare label names. T1's best two cosines are 0.24 (technology) and 0.22 (complaint), a margin of 0.02: the argmax picks technology, and the ranking is fragile.
2. T3 with bare names: technology 0.27 beats politics 0.20. A one-word label like politics carries little meaning to match against tariffs and prices.
3. Switch to descriptions. T1 now has complaint 0.52 versus technology 0.33, and T3 has politics 0.44 versus technology 0.36. All three argmaxes match the primary gold label.
4. Note the scale moved too: bare-name cosines topped out at 0.31, description cosines reach 0.52. Any threshold tuned for one wording is meaningless for the other.

Cosines are not probabilities. They do not sum to 1, and their typical range depends on the embedding model. To get probability-like scores you can apply a softmax to the cosines multiplied by a scale $s$, which is what CLIP does with its learned temperature: dividing by a temperature is the same as multiplying by s = 1 / temperature, and CLIP clips s at 100. The scale changes how confident the scores look, never which label ranks first. They are also not **calibrated**: a calibrated score of 0.8 would be right on about 80% of the inputs that get it, and a scaled cosine makes no such promise.

Why the scale matters only through gaps: divide the top and bottom of complaint's softmax by e to the s times its own cosine. With T1's description cosines (0.10, 0.33, 0.09, 0.52), complaint's score becomes 1 divided by (1 + e to the minus 0.19 s + e to the minus 0.42 s + e to the minus 0.43 s), where 0.19, 0.42 and 0.43 are complaint's leads over technology, sports and politics. The plot below draws exactly this, with the lead over technology as the margin m. A bigger s or a bigger lead shrinks every e term, pushing the score toward 1.

**Animation: Softmax confidence depends on an arbitrary scale**
1. T1 with descriptions: cosines 0.10, 0.33, 0.09, 0.52. At s=1 the softmax is nearly flat (complaint 0.319); by s=20 complaint is 0.978. Same cosines, very different confidence.
2. Shrink the margin to 0.02, as with bare label names. At s=20 complaint gets only 0.599 and at s=60 it gets 0.769: a larger scale can push a near tie toward false confidence.
3. Simplified: the other two cosines are held fixed. The lesson holds in general: the scale is a presentation knob, so pick thresholds from labeled data, not from how confident the softmax looks.

For multi-label output, threshold the cosine per label. With the descriptions and a threshold of 0.30, T1 gets {technology, complaint}, T2 gets {sports}, and T3 gets {technology, politics}: all correct. With bare names, the same 0.30 threshold returns nothing at all for T1 and T3, because every bare-name cosine for those texts is below 0.28.

Embeddings measure topical similarity, which is not the same as inference. Yin, Hay, and Roth's label-fully-unseen results show the gap on emotions, where labels must be inferred: the word2vec baseline scored 6.9 label-weighted F1 (an accuracy-like score from 0 to 100, defined in lesson 7), the MNLI entailment model 22.3, and their entailment ensemble 25.2. Their example is *when my brother was very late in arriving home from work*, gold label *fear*. Word2vec is a 2013 word-vector model, far weaker than today's sentence embeddings; lesson 9 measures modern ones.

> **tip:** Write label descriptions the way inputs are written. If the inputs are support tickets, *A customer complaining that a product stopped working* will sit closer to real complaints than the word *complaint*. Then re-tune any thresholds, since the cosine scale moves with the wording.

**Quiz:** You rewrite all four label descriptions to be more specific. Which work must be redone?
A. Re-embed every input text and retrain the embedding model
B. Nothing; cosine similarity is unaffected by wording
C. Re-embed only the input texts
D. Re-embed the 4 label descriptions and re-tune the thresholds on labeled data

*Answer:* D. Re-embed the 4 label descriptions and re-tune the thresholds on labeled data. Input embeddings do not depend on the labels, so they stay valid. The 4 label vectors must be recomputed, and because the cosine scale shifts with wording (bare names topped out at 0.31, descriptions at 0.52 in our example), any threshold has to be chosen again.

**Quiz:** For T1 with descriptions, raising the softmax scale from 20 to 100 changes complaint's probability from 0.978 to about 1.0. What happens to accuracy?
A. It rises, because the model is more confident
B. It falls, because the model becomes overconfident
C. It does not change: scaling all cosines by the same factor keeps the ranking, so the argmax is identical
D. It depends on the embedding dimension

*Answer:* C. It does not change: scaling all cosines by the same factor keeps the ranking, so the argmax is identical. Multiplying every cosine by the same positive number preserves their order, so the top label is unchanged for every input. Only the reported confidence changes, which is why softmax outputs from a hand-picked scale should not be read as calibrated probabilities.

## Lesson 5: Better class text from an LLM: CuPL and classification by description

The CLIP course showed hand-written templates such as `A photo of a {label}.`, averaged over many wordings. A template adds context, but no knowledge: it says nothing about what a platypus looks like. A language model can.

Pratt, Covert, Liu and Farhadi (2022) call their method **CuPL**, Customized Prompts via Language models. Ask an LLM *What does a platypus look like?*, get back sentences such as *A platypus looks like a beaver with a duck's bill*, and use those sentences as the class's text instead of templates.

CuPL separates two kinds of prompt. **LLM-prompts** ask the language model for descriptions (*Describe what a(n) {} looks like*). **Image-prompts** are the descriptions it returns, which go to CLIP's text encoder.

For ImageNet the paper used 5 LLM-prompts and 10 generations each, so 50 image-prompts per class. Each generation was capped at 50 tokens and stopped at the first period, at temperature 0.99 for variety. The image-prompts of a class are embedded, averaged and normalized into one class vector, exactly like a template ensemble, so inference costs the same as before. A *base* variant uses only 3 general LLM-prompts for all 15 datasets, adding the type for ambiguous names: *Describe a pet boxer:* so that boxer means the dog.

**Animation: CuPL: from a class name to one cached class vector**
1. Offline, once per class: fill each LLM-prompt with the class name and sample 10 descriptions from the LLM.
2. Embed all 50 descriptions with CLIP's text encoder and average them into one normalized class vector. This is the only extra cost, and it is paid once.
3. At inference nothing changes: one image embedding, one cosine per class vector, argmax. No LLM call per image.

With CLIP ViT-L/14 and GPT-3 (davinci-002), CuPL raised ImageNet top-1 accuracy from 75.54% with CLIP's 80 hand-written templates to 76.69%, and gained 6.50 points on the Describable Textures Dataset. The base variant used 3 hand-written sentences in total, against 175 templates across the datasets for the standard method.

Menon and Vondrick (2022) use the descriptions differently, in **classification by description**. They prompt GPT-3 with *What are useful features for distinguishing a {category name} in a photo?* and keep the returned list as the class's **descriptors** D(c), for example a tiger's stripes and claws. Each descriptor is scored separately, as text of the form `{category name} which has {descriptor}`, and the class score is the average descriptor score.

$$
s(c,x)=\frac{1}{\lvert D(c)\rvert}\sum_{d\in D(c)}\varphi(d,x)
$$
*Menon and Vondrick, Eq. 1. phi(d, x) is the log probability that descriptor d pertains to image x, from CLIP. Dividing by |D(c)| lets classes have different numbers of descriptors.*

**Animation: One tiger photo: names, descriptors, and a misleading descriptor**
1. Bare class names (illustrative cosines): lion 0.268 edges out tiger 0.262. The name alone is a weak signal and the argmax is wrong.
2. Average of 3 descriptors per class. Tiger: stripes 0.31, white face patches 0.24, long tail 0.22, mean 0.257. Lion 0.213, leopard 0.220. Tiger now wins, and you can read why: the stripes.
3. Replace two lion descriptors with the vague orange fur (0.33) and big cat in the grass (0.30), keeping shaggy mane (0.18): its mean jumps to 0.270 and beats tiger again. A descriptor that fits the wrong class hurts.
4. Simplified: the paper's phi is a log probability from CLIP and all numbers here are made up for teaching. The lesson holds: descriptors help when they separate classes, and they are readable, so you can find and edit the bad one.

Over plain category names, descriptors gained 3.42 points on ImageNet with ViT-L/14 (71.58% to 75.00%). Note the baseline: the CuPL paper's comparison at the same size puts CLIP's 80-template ensemble at 75.54%, descriptors at 75.00% and CuPL at 76.69%. So descriptors beat bare names, not a tuned ensemble; their extra value is that every decision comes with the descriptors that fired, and a bad descriptor can be edited away.

The idea carries over to text. Ask an LLM to describe each label, average the sentence embeddings of its answers, and use that vector in the embedding classifier from lesson 4. Lesson 9's lab tried this in one small synthetic run of 80 hand-written test tickets and 8 labels, with 12 descriptions per label from `qwen3:8b`, a local LLM: MiniLM accuracy went from 0.713 with bare names to 0.700 (one ticket), so no gain in that run. Two things went wrong. Most generated texts repeated boilerplate such as *A customer support ticket about...* or *Words and situations that identify a support ticket about...*, which makes all label vectors alike, and for *none of these* the LLM wrote about confused customers and even example tickets about order tracking and login. Read the descriptions, then test them on a dev set.

> **key:** LLM-written class text is a one-time cost: a few calls per class, embedded and cached, then zero extra cost per input. It helps when the descriptions carry knowledge that separates classes, and it can hurt when they share boilerplate or misread a label.

**Quiz:** In an aircraft dataset, one class is named Tornado. What does CuPL do so the LLM describes the right thing?
A. Nothing: the image encoder resolves the ambiguity
B. Adds the category type to the LLM-prompt, as in Describe an aircraft Tornado
C. Drops the class from the label set
D. Raises the sampling temperature so some descriptions are about aircraft

*Answer:* B. Adds the category type to the LLM-prompt, as in Describe an aircraft Tornado. The CuPL paper fills its general LLM-prompt templates with the category type plus the name for exactly this reason, citing Tornado (aircraft or weather) and boxer (dog breed or athlete). Higher temperature only adds variety; it does not choose the meaning.

**Quiz:** You switch a CLIP classifier with 1,000 classes from one template to CuPL with 50 descriptions per class. What happens to the cost of classifying each image?
A. It grows 50 times, one text encoding per description
B. It needs one LLM call per image
C. It stays the same: descriptions are averaged into one cached vector per class
D. It halves, because descriptions are shorter than templates

*Answer:* C. It stays the same: descriptions are averaged into one cached vector per class. The 50,000 descriptions are generated and embedded once. Each class keeps one averaged, normalized vector, so each image is still one image encoding plus 1,000 cosines. The extra cost is a one-time batch of LLM calls.

## Lesson 6: Prompting an LLM and calibrating its label bias

The third family asks a language model directly. The GPT-3 paper (Brown et al., 2020) defines the settings precisely. GPT-3 is OpenAI's 175-billion-parameter language model; GPT stands for generative pre-trained transformer. **Zero-shot**: the model gets only a natural-language instruction, no examples. **One-shot**: one demonstration, an example input written into the prompt together with its correct answer. **Few-shot**: K demonstrations in the prompt, typically 10 to 100, as many as fit in the context window, the 2,048 tokens GPT-3 can read at once.

For binary classification the paper does not let the model write free text. It gives the options meaningful names (True or False rather than 0 or 1) and treats the task as multiple choice, comparing the model's likelihood of each option as the completion: the probability it gives that option's tokens as the text that comes next.

That is the key engineering point: **constrain the output to the label set**. Free generation can return *Tech-related issue* or a paragraph. There are two common ways to constrain it:

- **Score the labels.** Compute the model's probability of each label's text at the answer position and renormalize over just those labels. This is what Zhao et al. (2021) do, and it gives you a probability per label.
- **Constrained decoding.** Restrict generation so only strings from the label set can come out, for example with an enum in a JSON schema. How that works inside the decoder belongs to the llm-prompting-structured-output course (its lessons 6 to 8).

The first is better when you want scores to threshold or calibrate; the second when an API only returns text.

```
import torch

LABELS = ["sports", "technology", "politics", "complaint"]

@torch.no_grad()
def label_logprob(model, tok, prompt, label):
    # log p(label tokens | prompt), summed over ALL tokens of the label
    p_ids = tok(prompt, add_special_tokens=False).input_ids
    l_ids = tok(label, add_special_tokens=False).input_ids
    ids = torch.tensor([p_ids + l_ids])
    logp = torch.log_softmax(model(ids).logits[0], dim=-1)
    # the token at position i is predicted by the logits at i - 1
    return sum(logp[len(p_ids) + j - 1, t].item() for j, t in enumerate(l_ids))

def label_probs(model, tok, prompt):
    lp = torch.tensor([label_logprob(model, tok, prompt, l) for l in LABELS])
    return torch.softmax(lp, dim=0)  # renormalize over the label set
```
*Label scoring with a Hugging Face causal LM. Each label costs one forward pass here; caching the prompt's key-value state and running only the label tokens is the usual speed-up, as in the lab in lesson 10.*

Why sum over every token? Many labels are several tokens long, and two labels can share their first token. In Qwen2.5-0.5B-Instruct's tokenizer, *account access* is `account` + ` access` and *account deletion* is `account` + ` deletion`. Reading only the first token gives both labels the same score, whatever the input.

One small run, with the prompt listing account access, account deletion and billing, on the ticket *Please delete my account and all my data, I am leaving.*: first-token scoring gave 0.497, 0.497 and 0.005, a coin flip. Summed log-probabilities gave account deletion 0.953 and account access 0.037. For *I can't log in, my password reset link expired.* the summed scores flip to account access 0.926.

Summing has its own bias: every extra token multiplies in another probability below 1, so long labels are penalized. A common alternative is **length normalization**, the mean log-probability per token. On the 80-ticket lab set from lesson 10, Qwen2.5-0.5B scored 0.50 with summed scores and 0.525 with per-token means, one small run where no two labels shared a first token. Compare both on your dev set.

Some APIs return log-probabilities only for the few most likely tokens at each position (Ollama, a local server for open-weight LLMs used in the lab, has a `top_logprobs` count in its chat API, for example). A label whose tokens fall outside that list has no score at all, so with such APIs constrain the output to the label set instead.

Zhao et al. found that these label probabilities are systematically shifted, and named three causes (llm-prompting-structured-output lesson 2 shows how few-shot examples create them):

- **Majority label bias**: the model favors the label that appears most often among the prompt's examples.
- **Recency bias**: it favors labels that appear near the end of the prompt.
- **Common token bias**: it favors label words that are frequent in its pretraining data.

The effect is a constant shift. In one of their sentiment prompts, replacing the test input with the meaningless string `N/A` still produced 61.8% Positive. On a related prompt the paper shows that the default 0.5 threshold gave frequent false positives, while a threshold of 0.68 would have reached 94% validation accuracy: the information was there, the boundary was in the wrong place.

Their fix, **contextual calibration**, needs no labeled data. Run the same prompt with a *content-free* input in place of the text, read the label probabilities it produces, and divide them out. In the paper the content-free probabilities are averaged over three inputs: `N/A`, `[MASK]` (the placeholder token BERT-style models use for a hidden word), and the empty string.

In the formula below, p hat is the vector of label probabilities the prompt gives a real input, and p hat cf is the averaged content-free vector. The diag operation puts p hat cf on the diagonal of a matrix, so its inverse W divides each label's probability by that label's content-free probability. The offset b is optional and set to 0, and q hat is the calibrated output, which the paper passes through a softmax.

$$
\hat{q}=\operatorname{softmax}(W\hat{p}+b),\qquad W=\operatorname{diag}(\hat{p}_{\text{cf}})^{-1},\quad b=0
$$
*Zhao et al., Eq. 1. Dividing by the content-free probabilities makes the content-free input itself score uniform. Predictions are the argmax of W p + b.*

**Animation: Contextual calibration on the toy prompt**
1. Content-free input N/A, fed through the same prompt. With no text at all, the model already puts 0.46 on technology. All LLM probabilities in this example are illustrative.
2. Content-free input [MASK]: 0.08, 0.55, 0.13, 0.24.
3. Content-free input as the empty string: 0.10, 0.49, 0.16, 0.25.
4. Average of the three: p_cf = (0.10, 0.50, 0.15, 0.25). This vector is the prompt's bias, measured once and reused for every input.
5. T2 (the overtime final), raw: technology 0.48 narrowly beats sports 0.40. The bias toward technology flips a clear sports text.
6. T2 calibrated: divide by p_cf to get 4.0, 0.96, 0.333, 0.28, then renormalize: sports 0.718. The argmax is now correct.
7. T3 (tariffs), raw: technology 0.50 versus politics 0.40.
8. T3 calibrated: 0.40/0.15 = 2.667 beats 0.50/0.50 = 1.0, so politics wins with 0.637 after renormalizing.
9. T1 (battery), raw (0.03, 0.55, 0.04, 0.38) then calibrated: technology drops to 0.345 and complaint rises to 0.477. Raw accuracy on the primary label was 0 of 3; calibrated it is 3 of 3.

**Predict:** After calibration, what scores does the content-free input itself get?

*Answer:* Exactly uniform. Dividing p_cf by itself gives (1, 1, 1, 1), which renormalizes to 0.25 for each label. That is the design goal in Zhao et al.: an input that says nothing should favor no label, and whatever shift the prompt adds is removed from every real input too.

> **warn:** Two details. First, the bars show W p renormalized to sum to 1 for readability; the paper writes softmax(W p + b), which gives different numbers (T2 sports 0.911) but the same argmax, and the paper predicts with the argmax. Second, the bias is contextual: change the instruction, the examples, or their order, and p_cf must be measured again.

In the paper, contextual calibration improved average accuracy of GPT-3 and GPT-2, its 2019 predecessor, by up to 30.0% absolute across tasks and reduced the variance across prompt choices; with it, the 2.7-billion-parameter GPT-3 model sometimes beat the uncalibrated 175-billion-parameter one. The GPT-3 paper used a related correction on a few multiple-choice datasets (ARC and OpenBookQA, which hold grade-school science questions, and RACE, reading-comprehension questions from English exams for Chinese middle and high school students): dividing each option's likelihood by its likelihood after a generic context such as `Answer: `. Both divide out how much the model likes an answer regardless of the question.

> **key:** Constrain the LLM to the label set, read a probability per label, and divide by the probabilities a content-free input gets under the same prompt. Calibration fixes a constant shift; it cannot fix a model that does not understand the labels.

**Quiz:** For a 4-label prompt, the content-free probabilities come out as (0.25, 0.25, 0.25, 0.25). What does contextual calibration change?
A. It sharpens every prediction toward the top label
B. Nothing: W is 4 times the identity, which keeps the argmax and, after renormalizing, the probabilities
C. It flips the ranking of the top two labels
D. It sets every prediction to uniform

*Answer:* B. Nothing: W is 4 times the identity, which keeps the argmax and, after renormalizing, the probabilities. W = diag(1/0.25) = 4I, which scales every label equally. The argmax cannot change and renormalized probabilities are unchanged. Calibration only matters when the prompt has a bias, which is exactly when p_cf is not uniform.

**Quiz:** A team measured p_cf with a zero-shot prompt, then switched to an 8-shot prompt with more technology examples and kept the old p_cf. What is the bug?
A. None; p_cf depends only on the model weights
B. p_cf should have been measured on the test set
C. Calibration only applies to zero-shot prompts
D. The bias is contextual: new examples change majority and recency bias, so p_cf must be re-measured with the new prompt

*Answer:* D. The bias is contextual: new examples change majority and recency bias, so p_cf must be re-measured with the new prompt. Zhao et al. stress that the error is contextual: a different choice, order, or format of examples changes the content-free prediction. Adding technology examples would likely push the model further toward technology, which the stale p_cf does not account for.

**Quiz:** Labels are refund request and refund status. You score each label by the probability of its first token only. What happens?
A. Both labels always get the same score, because they share the first token refund
B. Refund status always wins because it is shorter
C. It works, since the model reads the whole label anyway
D. The scores are fine but must be calibrated

*Answer:* A. Both labels always get the same score, because they share the first token refund. First-token scoring reads p(refund | prompt) for both, so the two labels tie on every input and the argmax is decided by tie-breaking. Score the full token sequence (summed or length-normalized log-probability), or rename one label so the first tokens differ.

## Lesson 7: Evaluating zero-shot classifiers and choosing thresholds

Every choice in the earlier lessons (template, label wording, scoring rule, scale, threshold) was a decision you could only judge on labeled examples. So in practice zero-shot classification still needs a small labeled **development set**. It is used for evaluation and for a handful of choices, not for training weights.

**Precision** is the share of predicted labels that are correct, and **recall** is the share of true labels that were found. **F1** combines them as their harmonic mean, 2PR / (P + R), which is high only when both are: precision 1.0 with recall 0.2 gives F1 0.33, not the 0.6 a plain average would. Label-weighted F1 computes F1 per label and averages, weighting each label by how many examples have it.

For single-label tasks, report accuracy, or label-weighted F1 when classes are unbalanced; Yin, Hay, and Roth used accuracy for topics and label-weighted F1 for emotions and situations. For multi-label tasks, every (text, label) pair is a yes/no decision, scored with precision and recall over all pairs.

$$
P=\frac{TP}{TP+FP},\qquad R=\frac{TP}{TP+FN},\qquad F_1=\frac{2PR}{P+R}
$$
*True positives (TP): predicted and true. False positives (FP): predicted but not true. False negatives (FN): true but missed. P is TP over all predictions, R is TP over all true labels. Micro-averaging counts these over all (text, label) pairs.*

Take the multi-label NLI scores from lesson 3: 3 texts x 4 labels = 12 decisions, 5 of them truly positive. A label is predicted when its score is at least the threshold. Watch which cells flip as the threshold rises.

**Animation: Twelve label decisions at four thresholds**
1. Columns are sports, technology, politics, complaint; scores are the multi_label=True NLI scores. The 5 true labels are T1 technology and complaint, T2 sports, T3 technology and politics.
2. Threshold 0.5: all 5 true labels are kept (green), but T3 complaint at 0.574 is a false positive (red). 5 true positives, 1 false positive, 0 false negatives.
3. Threshold 0.6: the false positive drops out and nothing true is lost. 5 true positives, no false positives or false negatives on this tiny set.
4. Threshold 0.7: T3 technology at 0.646 is now missed (purple marks a false negative). 4 true positives, 1 false negative.
5. Threshold 0.95: T1 technology (0.943) is also lost. Only the most confident label per text survives. 3 true positives, 2 false negatives.

**Animation: Precision, recall and F1 as the threshold rises**
1. Threshold 0.5: precision 5/6 = 0.833, recall 1.0, F1 0.909.
2. Threshold 0.6: precision 1.0, recall 1.0, F1 1.0 on these 12 decisions.
3. Threshold 0.7: precision stays 1.0 but recall falls to 4/5 = 0.8, F1 0.889.
4. Threshold 0.95: recall 3/5 = 0.6, F1 0.75. Raising the threshold trades recall for precision; where to stop depends on which error costs more.

> **warn:** The perfect F1 at 0.6 comes from 12 decisions on 3 hand-picked texts. A threshold tuned on so few examples is overfit. Use hundreds of labeled examples, and keep a separate test split to report the final number.

Thresholds handle the yes or no decision. Sometimes you also need the score itself to mean something, for example to send tickets below 70% confidence to a person. That needs **calibration**: among predictions made with confidence 0.7, about 70% should be right. This is a different job from lesson 6's contextual calibration, which removes a label bias; Zhao et al. note their method is distinct from this statistical sense.

Guo, Pleiss, Sun and Weinberger (2017) measure it with **expected calibration error (ECE)**. Sort predictions into M equal-width confidence bins, compare each bin's accuracy with its mean confidence, and average the gaps weighted by bin size.

$$
\text{ECE}=\sum_{m=1}^{M}\frac{\lvert B_m\rvert}{n}\,\bigl\lvert \text{acc}(B_m)-\text{conf}(B_m)\bigr\rvert,\qquad \hat{q}_i=\max_k\ \operatorname{softmax}(z_i/T)_k
$$
*Left: ECE over bins B_m of n predictions (Guo et al., Eq. 3). Right: temperature scaling, one scalar T > 0 fitted by minimizing negative log-likelihood on a validation set.*

**Temperature scaling** is their fix for single-label scores: divide every logit by one number T before the softmax. T greater than 1 softens the scores, T less than 1 sharpens them, and since dividing by T never changes which logit is largest, accuracy is untouched. Fit T on dev data by minimizing the negative log-likelihood (NLL), the average of minus log the probability given to the correct label. For a cosine classifier the scale s from lesson 4 plays the same role, with s = 1 / T.

**Animation: Ten predictions before and after temperature scaling**
1. Toy: 10 single-label predictions over 3 labels, 6 correct. At T = 1 the 5 confident ones average 0.888 but only 3 are right; the other 5 average 0.495 and 3 are right. ECE = 0.5 x 0.288 + 0.5 x 0.105 = 0.197.
2. T = 3.35 minimizes NLL on these 10 (fit on the same data only to keep the toy small). Accuracy is still 0.6. ECE drops to 0.139, but mean confidence is now 0.461: underconfident.
3. One parameter cannot fix the real flaw here: 2 of the 5 most confident predictions are wrong. Temperature scaling rescales confidence; it cannot reorder which predictions are trusted.

In the lesson 9 lab data (one small synthetic run of 80 test tickets; these calibration numbers are not shown there, and ECE uses 10 bins), MiniLM cosines with label descriptions, put through a softmax with scale s = 10, had ECE 0.203 and were underconfident; s = 100 gave ECE 0.322, overconfident. The scale fitted on 48 dev tickets, s = 20, gave 0.111. With only 48 dev items the fit is noisy: for the Qwen2.5-0.5B label scores from the lesson 10 lab (not shown there), a temperature fitted on dev raised test ECE from 0.09 to 0.14. For multi-label output keep per-label thresholds; a single temperature does not make independent per-label scores comparable.

Practical rules for choosing thresholds:

- **Sweep, then pick by the cost of errors.** scikit-learn's `precision_recall_curve` returns precision and recall at every distinct score, so you can choose, for example, the lowest threshold with precision of at least 0.95 when a wrong tag is expensive.
- **Use per-label thresholds.** Scores are not comparable across labels, because each label has its own hypothesis or description. A label with vague wording may need a different cut.
- **Re-tune when anything upstream changes**: the model, the template, the label wording, or the prompt.
- **Plan for none of the above.** A softmax across labels always picks something. Either threshold the top score and abstain below it, or use independent scores and return nothing when no label passes.

Choosing a family, with T texts and N labels:

- **NLI cross-encoder**: T x N passes, nothing cached. Good when labels are statements that need inference (emotions, needs), with a moderate number of labels.
- **Embeddings**: T + N passes, label vectors cached; scales to thousands of labels. Weaker when the label requires reasoning rather than topical similarity.
- **LLM prompt**: one call per text with all labels in the prompt, so it is flexible (instructions, definitions, edge cases) but each call is the most expensive. Constrain outputs and calibrate.

Once labeled data accumulates, move to the cheap few-label methods in lesson 8. The CLIP paper reports that on ImageNet zero-shot CLIP matched a linear classifier trained with 16 examples per class on the same features: zero-shot is a strong start, not a ceiling.

> **key:** Zero-shot replaces training data with design choices. Make those choices on a labeled dev set: compare templates or descriptions, pick argmax or per-label thresholds by the cost of errors, and re-check whenever the labels change.

**Quiz:** An auto-tagger publishes tags without human review, and a wrong tag is costly while a missing tag is cheap. How should you set the threshold?
A. Use 0.5, since the scores are probabilities
B. Pick the threshold that maximizes recall
C. Use multi_label=False and always take the top label
D. On a labeled dev set, pick the lowest threshold that reaches the precision target, then confirm on a held-out test split

*Answer:* D. On a labeled dev set, pick the lowest threshold that reaches the precision target, then confirm on a held-out test split. When false positives are expensive, you constrain precision and take as much recall as that allows. 0.5 has no special meaning for these scores (T3 complaint scored 0.574 and was wrong). Always taking the top label guarantees a tag even when none applies.

**Quiz:** A classifier must handle inputs that match none of 20 labels. It uses NLI with multi_label=False and returns the argmax. What happens on an off-topic input?
A. It returns a label anyway, because the softmax across labels always sums to 1 and some label must win
B. It returns an empty list
C. It raises an error because no hypothesis is entailed
D. It returns all 20 labels with score 0.05

*Answer:* A. It returns a label anyway, because the softmax across labels always sums to 1 and some label must win. A softmax across labels forces a distribution, so the argmax always names a label, even for an input that entails none of them. To support none of the above, threshold the top score and abstain, or use independent per-label scores and return nothing when none pass.

**Quiz:** You have 200,000 product descriptions and 5,000 category labels, and need one pass over them tonight. Which family fits the budget best?
A. NLI cross-encoder, because it is the most accurate
B. Embedding similarity: 205,000 encoder passes with cached label vectors, versus a billion pairs for NLI
C. An LLM call per (description, label) pair
D. Contextual calibration alone

*Answer:* B. Embedding similarity: 205,000 encoder passes with cached label vectors, versus a billion pairs for NLI. NLI needs one pass per pair: 200,000 x 5,000 = 1 billion. Embeddings need one pass per description plus one per label, 205,000 in total, and label vectors can sit in a vector index for fast lookup. You can still rerank the top few candidates per item with a slower scorer.

**Quiz:** After fitting temperature scaling on a dev set, a teammate reports that test accuracy went from 71% to 74%. What is the most likely explanation?
A. Something else changed: dividing all logits by one T > 0 keeps the argmax, so accuracy cannot move
B. Temperature scaling sharpened the correct predictions
C. T was fitted on the test set
D. ECE and accuracy are the same metric

*Answer:* A. Something else changed: dividing all logits by one T > 0 keeps the argmax, so accuracy cannot move. Guo et al. point out that temperature scaling does not change the predicted class, so accuracy is identical. A change means the pipeline changed too (a different prompt, model, label set or data split). Temperature scaling only moves confidence and ECE.

## Lesson 8: From zero to a few labels: Tip-Adapter, CoOp and SetFit

Zero-shot gets a project started. Soon someone labels a few examples per class: 4, 8, 16. Full fine-tuning on so little data overfits, but throwing the labels away wastes them. This lesson covers three cheap methods in between.

A tiny case to keep in mind: a CLIP classifier for husky, wolf and fox scores a husky photo exactly the same for husky and wolf. Two labeled photos per class should be enough to break that tie.

**Tip-Adapter** (Zhang et al., 2021) is training-free. Build a **cache model** from the K labeled images of each of the N classes: the keys are their CLIP image features $F_{train}$ (NK rows), the values their one-hot labels $L_{train}$. For a test feature f, compute the cosine to every key, turn it into an affinity with $\varphi(x)=\exp(-\beta(1-x))$, and let the cached labels vote, weighted by affinity. The vote is added to CLIP's zero-shot logits with a weight alpha.

$$
A=\exp\bigl(-\beta\,(1-f\,F_{train}^{\top})\bigr),\qquad \text{logits}=\alpha\,A\,L_{train}+f\,W_c^{\top}
$$
*Tip-Adapter, Eqs. 5 and 6. W_c holds CLIP's class text vectors. The official code multiplies the CLIP term by 100, CLIP's logit scale, and searches alpha and beta on a validation set.*

**Animation: Tip-Adapter cache: 3 classes, 2 shots each**
1. Six cached shots with their labels. The test husky photo ties under zero-shot CLIP: 100 x cosine is 87.97 for both husky and wolf, 43.15 for fox (toy 3-d features, computed exactly).
2. Cosine from the test feature to each cached key. The two husky shots are the closest (0.998 and 0.983).
3. Affinity exp(-5.5 x (1 - cosine)). Beta sharpens it: a cosine of 0.88 already falls to 0.516, and the fox shots to almost nothing.
4. Votes: husky 0.991 + 0.912 = 1.903, wolf 1.123, fox 0.105. With alpha = 1 the logits become husky 89.87, wolf 89.09, fox 43.26: the tie breaks toward husky.

On ImageNet with a ResNet-50 CLIP and 16 shots per class, the paper reports zero-shot CLIP 60.33%, Tip-Adapter 62.03% with no training, and **Tip-Adapter-F** 65.51%, which fine-tunes the cache keys for 20 epochs (about 5 minutes). For comparison, CoOp reached 62.95% after 200 epochs (14 hours 40 minutes), and a linear probe on CLIP features 56.13%, below zero-shot. In the paper's ablation alpha = 1 and beta = 5.5 worked best on ImageNet; alpha = 0 is plain zero-shot CLIP.

**CoOp**, Context Optimization (Zhou et al., 2021), learns the prompt instead. The hand-written words *a photo of a* are replaced by M vectors that live in the word-embedding space (512 dimensions for CLIP) and are trained with cross-entropy on the few shots while both CLIP encoders stay frozen. The default context length is M = 16.

$$
t=[V]_1\,[V]_2\,\dots\,[V]_M\,[\text{CLASS}]
$$
*CoOp's unified context, Eq. 2: the same learned vectors [V] are shared by all classes and followed by the class name's word embedding.*

Averaged over 11 datasets, one or two shots were enough for CoOp to beat hand-crafted prompts, and at 16 shots the average gain was about 15 points, over 45 on EuroSAT satellite images. Two costs: the learned vectors are not words, so the prompt is hard to read, and they fit the training classes and distribution: CoCoOp later measured CoOp at 63.22% on classes held out from training, against 74.22% for zero-shot CLIP, averaged over 11 datasets. Under distribution shift the CoOp paper's own picture is mixed: with ResNet-50, M = 16 gained nearly 5 points on ImageNet but fell below zero-shot CLIP on ImageNet-Sketch (32.74% versus 33.32%) and ImageNet-R (54.96% versus 56.00%), while M = 4 beat zero-shot on all four shifted sets.

For text, **SetFit** (Tunstall et al., 2022) fine-tunes a sentence-transformer with no prompts. Step 1: for each class c, build R positive pairs (two texts of class c) and R negative pairs (a text of c and one of another class), so |T| = 2R|C| pairs with R = 20 by default, and fine-tune the encoder contrastively so that same-class texts move together. Step 2: embed the labeled texts and train a logistic-regression head. With 8 labeled examples per class on the Customer Reviews sentiment dataset it was competitive with fine-tuning a 3 times larger model on the full training set.

The prompt-based alternative is **PET** (Schick and Schutze, 2020): rewrite inputs as cloze phrases (fill-in-the-blank sentences such as *It was ___.*), map labels to words, fine-tune one model per pattern, soft-label unlabeled data with the ensemble, and train a final classifier. It works well but needs hand-written patterns, which SetFit was designed to avoid.

**Animation: Zero-shot versus a linear probe, by shots per class**
1. One small synthetic run (lesson 9 data, 80 test tickets, 8 labels): MiniLM with bare label names scores 0.713 with no labels at all.
2. Logistic regression on frozen MiniLM embeddings: 1 shot per class 0.588, worse than zero-shot; 2 shots 0.700, about even.
3. 4 shots 0.825 and 6 shots 0.912. This is a plain probe, not SetFit, which also fine-tunes the encoder (SetFit itself was not run).

**Predict:** Why can one labeled example per class do worse than no labeled examples at all?

*Answer:* A probe trained on one example per class draws its boundary from 8 single points, so whatever is idiosyncratic about each example (a word, a length) becomes the class. The label names carry knowledge the probe throws away. Tip-Adapter keeps the zero-shot term and adds the cache on top for this reason, and the same paper shows a 16-shot linear probe on CLIP (56.13%) below zero-shot (60.33%) on ImageNet.

**Animation: What to use as labels accumulate**
1. Start zero-shot, and keep a labeled dev set from day one: every later step is chosen on it.
2. With a few labeled images per class: Tip-Adapter first (no training), then CoOp or Tip-Adapter-F if a short training run is acceptable.
3. With a few labeled texts per class: SetFit, or at least a logistic-regression probe on frozen embeddings.
4. With hundreds per class, fine-tune the model itself; vision-fine-tuning lesson 9 covers WiSE-FT and FLYP, which keep zero-shot robustness. Fitting ImageNet labels raised ImageNet accuracy but not accuracy under shift, so keep comparing against zero-shot.

> **key:** A few labels are best used on top of the zero-shot classifier, not instead of it: Tip-Adapter adds a cache vote to CLIP's logits, CoOp tunes the prompt around the class names, and SetFit starts from a pretrained sentence encoder. Compare each against zero-shot on the same dev set.

**Quiz:** In Tip-Adapter, what does setting alpha = 0 give you?
A. A pure nearest-neighbor classifier over the cache
B. An error, because beta becomes undefined
C. Zero-shot CLIP, since the cache term is multiplied by zero
D. Tip-Adapter-F

*Answer:* C. Zero-shot CLIP, since the cache term is multiplied by zero. logits = alpha A L + f W^T, so alpha = 0 removes the cache term and leaves the zero-shot CLIP logits, which is how the paper's ablation describes it (60.33% on ImageNet with ResNet-50). Large alpha leans on the few-shot cache.

**Quiz:** SetFit with R = 20 on a task with 8 classes builds how many sentence pairs for contrastive fine-tuning?
A. 20
B. 160
C. 640
D. 320

*Answer:* D. 320. |T| = 2R|C| = 2 x 20 x 8 = 320: for each of the 8 classes, 20 positive pairs (same class) and 20 negative pairs (one text from another class).

## Lesson 9: Lab: embedding classifiers on a synthetic ticket set

Time to measure. The lab set is 176 support tickets written by hand for this course, 22 per label, for 8 labels: billing, refund, account access, bug report, feature request, shipping, cancellation, and none of these (thanks, press, job questions). Some labels are near-synonyms on purpose: a double charge is billing or refund, ending a plan is cancellation or refund.

Each label's tickets split into 6 for a few-shot pool, 6 for dev and 10 for test, so the test set is 80 tickets. Every number in this lesson and the next is **one small synthetic run**; one ticket is 1.25 accuracy points.

```
from sentence_transformers import SentenceTransformer
import numpy as np

model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2", device="cpu")

def classify(texts, label_texts):
    X = model.encode(texts, normalize_embeddings=True)        # T passes
    L = model.encode(label_texts, normalize_embeddings=True)  # N passes, cache these
    S = X @ L.T                                               # cosines, T x N
    return S.argmax(axis=1), S

names = ["billing", "refund", "account access", "bug report",
         "feature request", "shipping", "cancellation", "none of these"]
```
*The whole classifier. bge-m3 was run the same way through the local Ollama embed endpoint.*

**Predict:** The label descriptions are one sentence each, written like tickets: A customer asking to get their money back for a purchase or charge, and so on. Will they beat the bare label names, as the OpenAI Cookbook example found for sentiment?

*Answer:* Not here. MiniLM: bare names 0.713, descriptions 0.588. bge-m3: names 0.625, descriptions 0.575. The next blocks find out why.

**Animation: Test accuracy by label wording (80 tickets, one run)**
1. Bare names: MiniLM 0.713, bge-m3 0.625. The larger multilingual model is not better on this set.
2. Descriptions: 0.588 and 0.575, worse for both models.
3. Near-synonym names (payments, reimbursement, login, defect, suggestion, delivery, termination, other): 0.575 and 0.500. Same meaning, different classifier.

Why descriptions hurt here. Seven of the eight start with *A customer...*, and that shared wording pulls the label vectors together: the mean cosine between two different MiniLM label vectors was 0.436 for the descriptions against 0.21 for the bare names. With the shared opening removed (*getting money back for a purchase or charge*), it fell to 0.134 and accuracy rose to 0.700, level with the names. The none of these description was also a magnet: 6 of the 10 feature requests landed there.

**Animation: bge-m3 per-label accuracy for three wordings**
1. Each cell is the share of that label's 10 test tickets classified correctly. Averages hide big swings per label.
2. Renaming bug report to defect took it from 8 of 10 to 0 of 10, while renaming billing to payments took billing from 3 to 8.
3. None of these is the weakest or tied-weakest row in every wording: a vague catch-all phrase is a poor target for similarity.

A better way to handle *none of these* is to drop it as a label and **abstain**: return none when the top cosine among the 7 real labels is below a threshold t chosen on the dev set. With bare names, MiniLM chose t = 0.18 and scored 0.700 (0.713 with the label), bge-m3 chose t = 0.46 and scored 0.650 (0.625 with the label). The thresholds differ because the cosine ranges differ: top cosines spanned 0.09 to 0.63 for MiniLM and 0.43 to 0.74 for bge-m3. A threshold never transfers between models or wordings.

Two more measurements from the same run. **LLM-written descriptions** (lesson 5's CuPL idea for text): 12 sentences per label from `qwen3:8b`, embedded and averaged, gave 0.700 with MiniLM and 0.637 with bge-m3, no better than names. **Cost**, one run (timings varied up to 20 times under load): MiniLM embedded tickets at 0.75 seconds per 1,000 in-process on 2 CPU threads; bge-m3 through Ollama's own runtime took 10.4 seconds per 1,000, in batches of 16, so the two are not a like-for-like speed test. Label vectors are computed once, so this is close to the whole per-item cost.

> **warn:** These are 80 tickets from one hand-written set, and one ticket moves accuracy by 1.25 points. The size and sign of an effect here, such as descriptions hurting, is a reason to test on your data, not a general law. The Cookbook found the opposite on its data.

**Quiz:** You tune an abstain threshold of 0.46 for bge-m3 and later switch to MiniLM to save cost. What should you do with the threshold?
A. Keep 0.46, since cosine is always between -1 and 1
B. Scale it by the ratio of embedding dimensions
C. Re-tune it on the dev set: MiniLM's top cosines sit in a different range (0.09 to 0.63 here), so 0.46 would make it abstain on most tickets
D. Drop abstention; MiniLM handles none of these on its own

*Answer:* C. Re-tune it on the dev set: MiniLM's top cosines sit in a different range (0.09 to 0.63 here), so 0.46 would make it abstain on most tickets. Cosine ranges depend on the model and on the label wording. In this run 0.46 is near the top of MiniLM's range, so most tickets would be sent to none. Every threshold is tied to one model, one wording and one prompt.

**Quiz:** Rewording all eight labels with near-synonyms changed MiniLM accuracy from 0.713 to 0.575 on 80 tickets. What is the most useful conclusion?
A. Label wording is a hyperparameter: try a few wordings per label on the dev set and keep the best per label
B. MiniLM is broken
C. Synonyms are always worse than original names
D. Use more labels

*Answer:* A. Label wording is a hyperparameter: try a few wordings per label on the dev set and keep the best per label. The label text is the classifier's weights. The same meaning in other words cost 11 correct answers out of 80, and bug report alone fell from 9 of 10 to 5 of 10 (for bge-m3 it fell from 8 of 10 to 0). Treat wording like any other hyperparameter and choose it on held-out data.

## Lesson 10: Lab: LLM classifiers, parse failures, calibration and cost

Same 80 test tickets and 8 labels as lesson 9, now with language models. Two were run locally: `qwen3:8b` through Ollama with thinking off and temperature 0, and the much smaller Qwen2.5-0.5B-Instruct in Hugging Face Transformers on 2 CPU threads, where full label log-probabilities are available. Again, every number is one small synthetic run.

```
import json, urllib.request

def classify(ticket, labels):
    prompt = ("Classify the customer support ticket into exactly one of these labels: "
              + ", ".join(labels) + ".\nAnswer with the label only.\nTicket: " + ticket)
    body = {"model": "qwen3:8b", "stream": False, "think": False,
            "options": {"temperature": 0},
            "messages": [{"role": "user", "content": prompt}],
            # constrained variant: the label must be one of the enum values
            "format": {"type": "object", "required": ["label"],
                       "properties": {"label": {"type": "string", "enum": labels}}}}
    req = urllib.request.Request("http://localhost:11434/api/chat",
                                 data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    out = json.load(urllib.request.urlopen(req))["message"]["content"]
    return json.loads(out)["label"]
```
*The constrained call. Ollama's format field takes a JSON schema; the free-text variant omits it and matches the reply against the label list.*

**Animation: LLM test accuracy (80 tickets, one run)**
1. qwen3:8b with bare names: 0.938 as free text, 0.925 with the enum schema. Far above the best embedding classifier (0.713).
2. Reworded labels cost the enum run 2 tickets (0.925 to 0.900), and one demonstration per label (8-shot) gave 0.938. The big model is far less sensitive to wording than the embeddings were.
3. Qwen2.5-0.5B: 0.500 by label log-probabilities, 0.488 by free generation. Model size matters more than the scoring method.

**Parse failures.** In free text, qwen3:8b answered with an exact label string on all 80 tickets. The 0.5B model did not on 5 of 80: *None of these.* three times and *Cancellation* twice, all fixed by lowercasing and stripping punctuation. With the enum schema a failure is impossible by construction, which is why production code should constrain or validate rather than trust the format (validate-and-retry loops are covered in llm-prompting-structured-output, lesson 9).

The 8B model's 5 free-text errors: 3 account access tickets called bug reports (a login page that spins, a failing captcha), 1 billing ticket called none, 1 refund called billing. Those are near-boundary cases a person might also argue about.

**Animation: Qwen2.5-0.5B label bias: content-free probabilities**
1. p_cf, the label probabilities averaged over the content-free inputs N/A, [MASK] and the empty string. Billing (listed first) gets 0.296 and none of these 0.573.
2. The bias shows in real predictions: the raw model called 32 of the 80 tickets billing, which has only 10 test tickets.

Contextual calibration (lesson 6) divided by p_cf. On the 48 dev tickets accuracy rose from 0.417 to 0.479, but on the 80 test tickets it fell from 0.500 to 0.475: dividing by tiny probabilities such as shipping's 0.008 over-boosted rare labels, and feature request swelled to 33 predictions. Calibration removes a constant shift, but the shift measured on content-free inputs may not be the shift on real tickets, so check it on held-out data. An abstain rule on the 7 real labels, tuned on dev, scored 0.512 on test.

**NLI was not measured in this lab.** Its code is shown below for running on your own data, but it was not run. Its cost is predictable from lesson 3: 80 tickets x 7 labels = 560 cross-encoder passes with the abstain rule in the code below (640 with none of these as an eighth label). For accuracy, use published numbers such as the zeroshot-v2.0 model card quoted in lesson 3 (mean macro-F1 0.497 for bart-large-mnli, 0.676 for deberta-v3-large-zeroshot-v2.0-c over 28 tasks).

```
from transformers import pipeline

nli = pipeline("zero-shot-classification",
               model="MoritzLaurer/deberta-v3-large-zeroshot-v2.0-c")
labels = ["billing", "refund", "account access", "bug report",
          "feature request", "shipping", "cancellation"]
out = nli(tickets, candidate_labels=labels,
          hypothesis_template="This support ticket is about {}.",
          multi_label=False)
# abstain (none of these) when out[i]["scores"][0] is below a dev-tuned threshold
```
*The NLI arm of the comparison, shown but not run. It costs one forward pass per (ticket, label) pair.*

**Animation: Seconds per 1,000 tickets (one local run)**
1. Embeddings: MiniLM 0.75 s and bge-m3 10.4 s per 1,000 tickets. Both bars are barely visible at this scale.
2. qwen3:8b: 126 s free text (3 output tokens), 273 s with the enum schema (about 9 output tokens of JSON), 261 s for 8-shot despite a 645-token prompt instead of 70.
3. Qwen2.5-0.5B on 2 CPU threads: 297 s scoring 8 labels, 157 s generating. Ollama used its own runtime, and an 8B rerun under load was 20 times slower, so compare bars only within one runtime.

Read these timings as rough: rerunning the 8B free-text arm under load took about 2.7 s per ticket instead of 0.126 s, about 20 times slower, with the same accuracy. So only large gaps within one runtime mean anything. MiniLM on 2 CPU threads (0.75 s per 1,000) and qwen3:8b on Ollama's own runtime (126 s) differ by far more than load explains, so embeddings are clearly the cheap choice, about 22 accuracy points worse here (bare names, 80 test tickets). The enum arm writes about 9 output tokens of JSON instead of 3, a real extra cost, but 273 s versus 126 s is one run, not a ratio to rely on. The 8-shot prompt was 9 times longer yet took 261 s, no more than the zero-shot enum run; its demonstrations are an identical prefix for every request, which a server can keep cached (see paged-attention-prefix-caching).

For large label sets, combine them: shortlist the top labels per item by embedding similarity, then let the LLM or an NLI model choose among the shortlist. That retrieve-then-rerank pattern is covered in cross-encoder-rerankers.

> **key:** Pick the family by measuring on your own dev set: accuracy, parse failures, calibration and seconds per 1,000 items. In this run a local 8B model was the accurate choice, embeddings were the cheap choice, and a 0.5B model was neither.

**Quiz:** Your 8B classifier returns free text and has had no parse failures in 80 test tickets. Should you still constrain the output?
A. No: 0 of 80 proves it never fails
B. No: constraining always lowers accuracy
C. Only if you also calibrate
D. Yes: 0 failures in 80 is weak evidence about the next million tickets, and an enum schema (or validation with a fallback) makes an unknown label impossible

*Answer:* D. Yes: 0 failures in 80 is weak evidence about the next million tickets, and an enum schema (or validation with a fallback) makes an unknown label impossible. Zero failures in 80 tries leaves plenty of room for a rare failure at scale, and the 0.5B model in the same run failed on 5 of 80. The enum variant here cost 0.013 accuracy (one ticket, within noise) and more output tokens, which you can weigh against the risk.

**Quiz:** Contextual calibration improved dev accuracy (0.417 to 0.479) but lowered test accuracy (0.500 to 0.475) for the 0.5B model. What is the best next step?
A. Report the test number and treat calibration as one more option to compare on held-out data; with 48 dev tickets, a gain of 3 tickets is weak evidence
B. Ship it, since dev improved
C. Calibrate on the test set instead
D. Divide by p_cf twice

*Answer:* A. Report the test number and treat calibration as one more option to compare on held-out data; with 48 dev tickets, a gain of 3 tickets is weak evidence. A method chosen on dev must be confirmed on a held-out test split, and 3 tickets on 48 is within noise. Choosing the calibration by its test score would turn the test set into a second dev set, so the reported number would no longer be an honest estimate. Here the content-free shift also over-boosted rare labels.

## Sources

- [Yin, Hay, Roth (2019): Benchmarking Zero-shot Text Classification](https://arxiv.org/abs/1909.00161)
- [Hugging Face Transformers: pipelines (ZeroShotClassificationPipeline)](https://huggingface.co/docs/transformers/main_classes/pipelines)
- [Transformers source: zero_shot_classification.py](https://github.com/huggingface/transformers/blob/main/src/transformers/pipelines/zero_shot_classification.py)
- [facebook/bart-large-mnli model card](https://huggingface.co/facebook/bart-large-mnli)
- [OpenAI Cookbook: Zero-shot classification with embeddings](https://cookbook.openai.com/examples/zero-shot_classification_with_embeddings)
- [Brown et al. (2020): Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165)
- [Zhao et al. (2021): Calibrate Before Use](https://arxiv.org/abs/2102.09690)
- [Radford et al. (2021): Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020)
- [scikit-learn: precision_recall_curve](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_recall_curve.html)
- [Xian, Lampert, Schiele, Akata (2017): Zero-Shot Learning, A Comprehensive Evaluation of the Good, the Bad and the Ugly](https://arxiv.org/abs/1707.00600)
- [Pratt et al. (2022): What does a platypus look like? Generating customized prompts for zero-shot image classification (CuPL)](https://arxiv.org/abs/2209.03320)
- [Menon, Vondrick (2022): Visual Classification via Description from Large Language Models](https://arxiv.org/abs/2210.07183)
- [Zhang et al. (2021): Tip-Adapter, Training-free CLIP-Adapter for Better Vision-Language Modeling](https://arxiv.org/abs/2111.03930)
- [Tip-Adapter official code (main.py)](https://github.com/gaopengcuhk/Tip-Adapter)
- [Zhou et al. (2021): Learning to Prompt for Vision-Language Models (CoOp)](https://arxiv.org/abs/2109.01134)
- [Tunstall et al. (2022): Efficient Few-Shot Learning Without Prompts (SetFit)](https://arxiv.org/abs/2209.11055)
- [Schick, Schutze (2020): Exploiting Cloze Questions for Few Shot Text Classification and Natural Language Inference (PET)](https://arxiv.org/abs/2001.07676)
- [Guo et al. (2017): On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599)
- [MoritzLaurer/deberta-v3-large-zeroshot-v2.0 model card (28-task zero-shot evaluation)](https://huggingface.co/MoritzLaurer/deberta-v3-large-zeroshot-v2.0)
- [Ollama docs: Structured Outputs](https://docs.ollama.com/capabilities/structured-outputs)
- [Ollama API reference: chat (logprobs and top_logprobs)](https://docs.ollama.com/api/chat)
- [sentence-transformers/all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [BAAI/bge-m3 model card](https://huggingface.co/BAAI/bge-m3)
- [Zhou et al. (2022): Conditional Prompt Learning for Vision-Language Models (CoCoOp)](https://arxiv.org/abs/2203.05557)
