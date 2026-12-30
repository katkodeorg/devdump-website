# Audio embeddings and classification

From 16 kHz audio to log-mel patches, embeddings and multi-label tags; event detection with strong labels, AudioSet training recipes, self-supervised embeddings, CLAP, and two labs.

Applied AI · Core · 11 lessons · about 160 minutes · https://devdump.katkode.com/courses/audio-embeddings-classification

Why it matters: Audio embeddings are learned from spectrograms.

Prerequisites: [Embeddings and representation learning: from IDs to vectors](https://devdump.katkode.com/courses/study-embeddings-and-representation-learning.md), [Signal processing basics: sampling, the FFT and filters](https://devdump.katkode.com/courses/signal-processing-basics.md)

## What you will learn

- Compute how many 0.96 s patches YAMNet produces for a clip and trace one patch to a 1024-d embedding
- Explain why audio taggers use per-class sigmoids and compare mean, max and attention pooling of frame scores
- Compute average precision and mAP for a small multi-label example, per class and overall
- Turn frame scores into events with thresholds and median filters, and score them with collar F1 and PSDS
- Explain balanced sampling, mixup with mixed labels and distillation, and why each helps on AudioSet
- Train an MFCC baseline and a small CNN tagger, and measure the drop under new recording conditions
- Compare supervised, self-supervised and CLAP embeddings and evaluate one with a frozen linear probe
- Describe how AST tokenizes spectrograms and how SpecAugment masks time and frequency

## Lesson 1: From a waveform to 0.96 s log-mel patches

Say you want a backyard device that notices barking, sirens or a particular bird. Training a sound classifier from scratch needs far more labeled clips per class than most projects have. The practical route is to borrow a network that was already trained on a huge labeled audio collection and reuse what it learned.

That collection is usually **AudioSet** (Gemmeke et al., 2017, from the ICASSP acoustics, speech and signal processing conference): human-labeled 10-second clips from YouTube videos. The current release labels **527 sound classes** on about **2.1 million clips** (2,084,320 on the official page), drawn from a hierarchical ontology (a tree of named sound categories, where Dog sits under Animal) of 632 event categories such as Speech, Dog, Siren and Rain.

A pretrained audio model gives you two things for each short window of sound:

- an **embedding**: a fixed-size vector (128 numbers for VGGish, 1024 for YAMNet, two pretrained networks Google released for AudioSet; lesson 2 compares them) that summarizes what the window sounds like, and
- **class scores**: one probability per AudioSet class (YAMNet scores 521 of the 527; lesson 2 says why).

This course follows that pipeline from raw samples to clip-level decisions, then shows how such models are evaluated with mean average precision (mAP), a 0 to 1 score of how well each class puts its true clips at the top of a ranking (built step by step in lesson 4). Later lessons find *when* sounds happen (lesson 5), cover transformers, augmentation and the training recipes behind strong taggers (lessons 6 and 7), self-supervised embeddings (lesson 9), and text embeddings (CLAP, lesson 11) that let you classify with labels you only type at test time. Two labs (lessons 8 and 10) train and probe small models on synthetic sounds.

The signal processing prerequisite took the discrete Fourier transform (DFT) of one block of samples, multiplied by a Hann window to cut spectral leakage. A **short-time Fourier transform (STFT)** repeats that on short overlapping slices: take 25 ms of audio, window it, take its spectrum, slide forward 10 ms and repeat. Placing the magnitude spectra side by side gives a **spectrogram**, a time by frequency picture where brightness is energy. At 16 kHz a 25 ms window is 400 samples and a 10 ms hop is 160 samples; YAMNet zero-pads each window to a 512-point fast Fourier transform (FFT), so every frame has 257 frequency bins: as the prerequisite showed, a real signal's N-point transform has N/2 + 1 non-negative frequencies, and 512/2 + 1 = 257 bins spaced 16000/512 = 31.25 Hz apart, from 0 Hz up to the 8 kHz Nyquist frequency.

Those 257 linear bins are then grouped on the **mel scale**, a pitch scale built from listening tests so that equal steps in mel sound like equal steps in pitch. TensorFlow, which YAMNet uses, converts with mel = 1127 ln(1 + f/700). The constant 1127 is chosen so that 1000 Hz maps to about 1000 mel: 1 + 1000/700 is about 2.43, ln 2.43 is about 0.887, and 1127 x 0.887 is about 1000. Well below 700 Hz, f/700 is small and ln(1 + x) is close to x, so the scale is nearly linear; above about 700 Hz the 1 matters less and the scale grows like a logarithm of frequency. YAMNet spaces 64 bins evenly in mel from 185 mel (125 Hz) to 2773 mel (7500 Hz), so neighboring bin centers sit about 30 Hz apart at the bottom and about 275 Hz apart at the top. Each bin is a triangular filter: 66 points evenly spaced in mel give 64 triangles, each rising from 0 at one point to 1 at the next and back to 0 at the one after, so neighbours overlap by half. A filter adds up the STFT bins under it, weighted by its height, shrinking 257 numbers per frame to 64 while keeping detail where hearing is sharpest.

Google's VGGish and YAMNet use nearly the same front end, documented in the YAMNet README:

1. Resample to **16 kHz mono**.
2. STFT magnitudes with a **25 ms** periodic Hann window (the Hann curve for 401 samples with the last one dropped, the form spectral analysis code uses) every **10 ms**.
3. Map to **64 mel bins** covering 125 to 7500 Hz (mel bins are wider at high frequencies, as described above).
4. Take $\log(\text{mel} + 0.001)$; the offset avoids $\log 0$ (the VGGish README gives 0.01).
5. Cut the result into **patches of 96 frames by 64 bins**, that is 96 hops of 10 ms = 0.96 s each (YAMNet overlaps them by 50%; VGGish patches do not overlap).

Optional: lesson 1 of the speech-to-text course builds Whisper's front end from the same steps with its own settings (80 or 128 mel bins over 30 s windows).

The network that reads each patch is a **convolutional neural network (CNN)**: each layer slides small learned filters, for example 3 x 3 tiles of weights, across the patch as if it were an image, so the same detector (a click, a rising chirp) fires wherever the pattern occurs. Each filter produces one output grid, called a channel, so a layer with 64 filters outputs 64 channels, and the next layer's filters read all of them. Layers that move their filters 2 positions at a time (stride 2) halve the grid, so deeper layers summarize wider regions. YAMNet's CNN is **MobileNet v1** (Howard et al. 2017), designed for phones: it splits each 3 x 3 convolution into a per-channel 3 x 3 filter and a 1 x 1 mix across channels (a depthwise separable convolution), which the paper reports needs 8 to 9 times less computation. Five stride-2 layers shrink the grid 32 times, so a 96 x 64 patch ends as 96/32 = 3 by 64/32 = 2 positions with 1024 channels each.

The scores come from one dense layer followed by a **sigmoid**, $\sigma(z) = 1/(1 + e^{-z})$, which squashes each class's raw score $z$ into a probability between 0 and 1 on its own (lesson 3 explains why audio taggers use it instead of softmax).

**Animation: YAMNet front end and model, one patch at a time**
1. Audio is resampled to 16 kHz mono first. The model was trained on exactly this feature pipeline, so any other rate or channel layout must be converted.
2. The STFT gives one spectrum every 10 ms from a 25 ms window, then a mel filterbank squeezes it to 64 bands and a log compresses the huge dynamic range.
3. 96 consecutive 10 ms frames form one 96 x 64 patch, the unit the network sees: 0.96 s of sound.
4. MobileNet v1 turns the patch into a 3 x 2 grid of 1024 activations; averaging the grid gives the 1024-d embedding.
5. A single logistic layer maps the embedding to 521 independent sigmoid scores, one per class. The network part runs once for every patch in the clip.

**Predict:** YAMNet's patches are 0.96 s long and start every 0.48 s (50% overlap). How many patches, and so how many rows of scores, does it produce for a 5.0 s clip?

*Answer:* **10.** YAMNet first zero-pads the waveform so it covers a whole number of hops. A 5 s clip is 80,000 samples. The first patch needs 15,600 samples (0.975 s: 95 hops of 160 plus one 400-sample window), and the 64,400 samples after it round up to 9 hops of 7,680 samples (0.48 s, 48 frames), so the padding step grows the clip to 15,600 + 9 x 7,680 = 84,720 samples (5.295 s). A frame needs 400 samples and frames start every 160, giving $1 + \lfloor (84720 - 400)/160 \rfloor = 528$ STFT frames. A patch is 96 frames and patches start every 48 frames, so $1 + \lfloor (528 - 96)/48 \rfloor = 10$ patches. Our script re-implements the padding rule from the YAMNet source to get these numbers.

**Animation: Ten overlapping 0.96 s patches cover a 5 s clip**
1. Patch 0 covers 0 to 0.96 s. One row of 521 scores and one 1024-d embedding come out of it.
2. Patch 1 starts 0.48 s later, so every moment after the first 0.48 s (until the last patch's final 0.48 s) is seen by two patches.
3. Hopping by 0.48 s continues. Overlap means a short event is less likely to be cut in half at a patch boundary.
4. Patch 9 runs from 4.32 to 5.28 s, past the end of the clip: its tail is the zero padding. Total: 10 patches, so the scores matrix has shape (10, 521).

> **warn:** Clip length does not map to patches by simple division. YAMNet needs at least 0.975 s of audio (0.96 s plus the rest of the last 25 ms STFT window), pads anything shorter with silence, and rounds longer audio up to a whole hop. Our script gets 1 patch for 0.5 s, **2 patches for 1.0 s**, 10 for 5 s and 20 for 10 s.

> **key:** A pretrained audio model never sees a whole clip at once. It sees fixed 0.96 s log-mel patches and returns one embedding and one score vector per patch. Everything about clip-level decisions (lesson 3) is about combining those per-patch outputs.

**Quiz:** Using the same padding rule, how many YAMNet patches (score rows) does a 10.0 s clip produce?
A. 10, one per second
B. 20
C. 21, because the last partial hop adds an extra patch
D. 19

*Answer:* B. 20. The 10 s clip is padded to 161,520 samples, giving 1008 STFT frames and $1 + \lfloor (1008 - 96)/48 \rfloor = 20$ patches. Twenty patches at a 0.48 s hop span 0 to 10.08 s.

**Quiz:** Your microphone records 44.1 kHz stereo. What should happen before the audio reaches YAMNet?
A. Nothing: a CNN is invariant to sample rate
B. Keep 44.1 kHz but use only the left channel
C. Convert to mono and resample to 16 kHz, because the mel bins and patch timing were fixed during training
D. Resample to 8 kHz to save compute; the 125 to 7500 Hz band still fits

*Answer:* C. Convert to mono and resample to 16 kHz, because the mel bins and patch timing were fixed during training. The model learned weights for a specific feature pipeline: 16 kHz mono, 25 ms / 10 ms STFT, 64 mel bins from 125 to 7500 Hz. At 8 kHz the Nyquist frequency is 4 kHz, so the bins above it would be empty, and at 44.1 kHz the frame and bin layout would no longer match what the weights expect.

## Lesson 2: Embeddings as features: VGGish, YAMNet and PANNs

An **embedding** is the activation vector just before the classification layer. From the representation learning prerequisite: training on a large labeled task forces this vector to encode what separates the classes, so nearby vectors tend to mean similar sounds. You can then train a tiny model on top for your own classes, called a head because it sits on top of the network.

Three widely used families. First, **VGGish** (from Hershey et al. 2017, *CNN Architectures for Large-Scale Audio Classification*). VGG is the image network family from Oxford's Visual Geometry Group, a deep stack of small 3 x 3 convolutions, and VGGish means VGG-like. It is a VGG variant from that paper's architecture comparison on 70M YouTube videos with video-level labels (the comparison used a 3K subset of the 30,871 labels; the README says the released model was trained on a preliminary version of YouTube-8M, Google's dataset of YouTube videos tagged with topic labels). Its last layer is a **128-wide** fully connected embedding on each 0.96 s, 96 x 64 log-mel patch.

The VGGish embedding is pre-activation (taken before any nonlinearity is applied), and the AudioSet release also PCA-whitened and 8-bit quantized it. Principal component analysis (PCA) rotates the 128 values onto uncorrelated directions ordered by how much they vary; whitening rescales each direction to unit variance; 8-bit quantization then stores each value as one of 256 integer levels, one byte.

The other two:

- **YAMNet**: MobileNet v1 on the same patches, a **1024-d** embedding, 521 AudioSet classes (527 minus six dropped on fairness review), 3.7M weights and 69.2M multiplies per patch, small by modern standards.
- **PANNs** (Kong et al. 2020; the name stands for pretrained audio neural networks): CNNs trained on all of AudioSet at 32 kHz. CNN14, the paper's 14-layer CNN, has a **2048-d** embedding and reaches **0.431 mAP** on AudioSet tagging (mean average precision from lesson 4; 1 would be a perfect ranking for every class).

PANNs compared three ways to reuse a pretrained network on a new task:

1. **Frozen embedding + new head**: compute embeddings once, train only a small classifier on them.
2. **Fine-tune**: start from the pretrained weights and update all of them on the new data.
3. **Train from scratch** as the baseline.

The test bed was **ESC-50** (Piczak 2015; ESC stands for environmental sound classification): 2,000 five-second environmental recordings, 50 classes with 40 clips each, pre-split into 5 folds (fixed fifths of the data: train on four, test on the fifth, rotate) so that fragments of the same source recording stay in one fold.

**Animation: Two ways to reuse a pretrained audio network**
1. Inference path: the pretrained network turns the clip into an embedding, and a head trained for your classes reads it.
2. Frozen mode: only the head learns. Embeddings can be computed once and cached, so training is cheap and works with little data.
3. Fine-tune mode: gradients also flow into the backbone. It adapts features to your domain but costs a full forward and backward pass per clip and can overfit small datasets.

**Animation: ESC-50 accuracy with and without AudioSet pretraining (PANNs)**
1. Training CNN14 from scratch on ESC-50 alone reaches 0.833 accuracy (PANNs paper, Table XIII).
2. Freezing the AudioSet-pretrained CNN14 and training only new layers on top already beats scratch: 0.908 with one layer, 0.918 with three.
3. Fine-tuning everything is best at 0.947. Simplified: these are single numbers from one paper and setup; the ranking can change with very small or very different datasets.

```
import tensorflow as tf, tensorflow_hub as hub

yamnet = hub.load('https://tfhub.dev/google/yamnet/1')

def embed(wav_16k_mono):
    # scores: (n_patches, 521), embeddings: (n_patches, 1024)
    scores, embeddings, log_mel = yamnet(wav_16k_mono)
    return embeddings

# small head trained on frozen YAMNet embeddings
head = tf.keras.Sequential([
    tf.keras.layers.Input(shape=(1024,)),
    tf.keras.layers.Dense(512, activation='relu'),
    tf.keras.layers.Dense(num_classes),
])
```
*Frozen-embedding transfer, following the TensorFlow tutorial on YAMNet with ESC-50. Each patch embedding becomes one training example carrying its clip's label.*

```
# Not run here: needs TensorFlow, TensorFlow Hub and the ESC-50 download.
import numpy as np, pandas as pd, soundfile as sf, resampy
import tensorflow_hub as hub
from sklearn.linear_model import LogisticRegression

yamnet = hub.load('https://tfhub.dev/google/yamnet/1')
meta = pd.read_csv('ESC-50/meta/esc50.csv')      # filename, fold (1-5), target (0-49)
X, y, fold = [], [], []
for r in meta.itertuples():
    wav, sr = sf.read(f'ESC-50/audio/{r.filename}', dtype='float32')
    wav = resampy.resample(wav, sr, 16000)       # ESC-50 is 44.1 kHz mono
    _, emb, _ = yamnet(wav)                      # (n_patches, 1024)
    X.append(emb.numpy().mean(0))                # one vector per clip
    y.append(r.target); fold.append(r.fold)
X, y, fold = np.array(X), np.array(y), np.array(fold)

accs = []
for k in range(1, 6):                            # the dataset's own folds
    tr, te = fold != k, fold == k
    clf = LogisticRegression(max_iter=3000).fit(X[tr], y[tr])
    accs.append(clf.score(X[te], y[te]))
print('5-fold accuracy', np.mean(accs))
```
*The full transfer run, written but not run here (no TensorFlow, no dataset download), so no result is shown: average each clip's patch embeddings, then cross-validate a linear head over the 5 official folds. Lesson 10 measures the patch-split leak on synthetic audio.*

> **warn:** Split by clip (or by source recording), never by patch. Patches of one clip overlap by 50% and share the same label, so a random patch-level split puts near-copies in train and test and inflates accuracy. ESC-50 ships 5 folds for this reason, and the TensorFlow tutorial carries each clip's fold number along with every patch embedding and splits by fold.

**Quiz:** You have 300 labeled 5 s clips for 6 classes and a laptop CPU. What is the most sensible first model?
A. Train a CNN from scratch on log-mel spectrograms
B. Cache YAMNet (or PANNs) embeddings once and train a small head on them
C. Fine-tune a full Audio Spectrogram Transformer (lesson 6) end to end
D. Skip pretrained models and use raw waveform samples as features with logistic regression

*Answer:* B. Cache YAMNet (or PANNs) embeddings once and train a small head on them. With a few hundred clips, a frozen pretrained backbone plus a small head is cheap to train and usually strong, as the PANNs ESC-50 numbers suggest. Fine-tuning can add accuracy later if you have the compute and enough data; scratch training starts far behind.

**Quiz:** A teammate reports 99% test accuracy after shuffling all patch embeddings from 300 clips and splitting 80/20. What is the most likely explanation?
A. YAMNet embeddings are simply very good for this task
B. Leakage: overlapping patches of the same clip landed in both train and test
C. The head is too small to overfit
D. Sigmoid outputs inflate accuracy compared with softmax

*Answer:* B. Leakage: overlapping patches of the same clip landed in both train and test. Each 5 s clip yields 10 patches that overlap by half and share one label. A patch-level shuffle lets the model match test patches to near-identical training patches. Split by clip or source recording first, then expand to patches.

## Lesson 3: Sigmoid outputs and pooling patch scores into a clip score

Real recordings contain several sounds at once. In AudioSet each 10 s segment carries on average **2.7 labels**, and Music appears in 56% of segments (Gemmeke et al.). So audio tagging is **multi-label**: a clip can be Dog *and* Speech *and* Vehicle.

A softmax output makes classes compete: the probabilities sum to 1, so raising Dog must lower Speech. Audio taggers instead put a **sigmoid**, $1/(1 + e^{-z})$, on each class score $z$ independently, so each output is its own yes/no probability. YAMNet's classifier activation is `sigmoid`, and PANNs, AST and the Hershey et al. CNNs are all trained with per-class sigmoid outputs and **binary cross-entropy**:

$$
\ell = -\sum_{n=1}^{N} \sum_{k=1}^{K} \Big[ y_{nk} \ln f_k(x_n) + (1 - y_{nk}) \ln\big(1 - f_k(x_n)\big) \Big]
$$
*Binary cross-entropy summed over clips n and classes k, as in the PANNs paper. f_k(x_n) is the sigmoid output for class k on clip n, and y_nk is 1 if the class is present, else 0. A present class costs minus the log of its probability, an absent one minus the log of one minus it.*

So a present class scored 0.9 costs minus the natural log of 0.9, about 0.11, while one scored 0.1 costs minus the natural log of 0.1, about 2.3: confident mistakes are punished hardest.

There is a second mismatch. Labels describe a whole clip ("a dog barks somewhere in these 10 s"), but frame-based models like YAMNet score each 0.96 s patch. Such clip-level labels are called **weak labels**. When Hershey et al. trained on video labels, each 960 ms frame simply inherited all labels of its video. At inference you need the reverse: **pool** the per-patch scores into one clip score per class.

YAMNet's `inference.py` and the TensorFlow Hub tutorial (TensorFlow Hub is Google's library of downloadable pretrained models) use the **mean** over patches; the TensorFlow transfer tutorial notes that mean or **max** aggregation both work. Which is better depends on how long the sound lasts.

**Predict:** A 5 s clip (10 patches) contains one short dog bark, captured in patches 4 and 5 with Dog scores 0.92 and 0.85. Every other patch scores about 0.02 to 0.05. With a 0.5 threshold, does mean pooling detect the dog? Does max pooling?

*Answer:* Mean pooling gives **0.203**, below 0.5, so the bark is missed: eight quiet patches dilute two loud ones. Max pooling gives **0.92** and detects it. Short, sparse events are exactly where mean pooling fails.

**Animation: Mean vs max pooling over 10 patch scores (toy numbers)**
1. Toy per-patch Dog scores for a 5 s clip with one bark in patches 4 and 5.
2. Mean pooling: (0.02 + 0.03 + ... + 0.03) / 10 = 0.203. Below 0.5, so the clip is tagged as no dog.
3. Max pooling picks the single loudest patch, 0.92. The bark is detected.
4. A sustained sound behaves differently. Rain scores near 0.6 in every patch: mean 0.60, max 0.65. Both pooling rules agree.
5. The cost of max: one glitchy patch scoring 0.71 for Siren in a quiet clip. Max says 0.71 (false alarm); mean says 0.11 (correctly no siren).

> **key:** Mean pooling suits sounds that last (rain, engine hum, music) and resists one-patch glitches. Max pooling catches short events (a bark, a door slam, a gunshot) but turns any single false patch into a clip-level false alarm. PANNs combines both inside the network: its global pooling sums the time-averaged and the time-maximized feature vectors.

A third rule learns the weighting. **Attention pooling** (Kong et al. 2018) gives every patch $t$ a classification score $f_k(t)$ and a separate learned positive score $v_k(t)$ for each class $k$, normalizes the $v$ values over the clip so they sum to 1, and takes the weighted average. A short bark can win most of the weight, as with max, while training still sends gradient to every patch: with max pooling only the single top patch receives any. Lesson 8 trains all three heads on the same data.

$$
p_k(t) = \frac{v_k(t)}{\sum_{t'} v_k(t')}, \qquad F_k = \sum_t p_k(t)\, f_k(t)
$$
*Attention pooling for class k: p_k(t) is the learned weight of patch t, F_k the clip-level score, an expectation of the patch scores under those weights. Mean pooling is the special case of equal weights.*

> **warn:** Do not apply softmax across AudioSet classes and then threshold. A clip with dog and speech would have to split probability between them. Use the model's per-class sigmoid scores, and tune a threshold per class if you need hard yes/no tags.

**Quiz:** A noise monitor must flag rare glass-break sounds lasting under half a second in 10 s clips. Missed events are costly; occasional false alarms are reviewed by a person. Which clip-level rule fits best?
A. Max over patch scores, with a per-class threshold tuned on validation clips
B. Mean over patch scores with a 0.5 threshold
C. Softmax over the 521 classes, then argmax
D. Use only the first patch of each clip to save compute

*Answer:* A. Max over patch scores, with a per-class threshold tuned on validation clips. A sub-second event fills one or two of the 20 patches, so mean pooling dilutes it. Max keeps it, and a tuned threshold controls the false alarm rate. Argmax would also hide glass breaking whenever louder speech or music is present.

**Quiz:** A clip contains a barking dog and a person talking. Model A uses softmax over classes; model B uses independent sigmoids. Which statement is correct?
A. Both can output 0.9 for Dog and 0.9 for Speech
B. Only model A can output high scores for both
C. Only model B can output 0.9 for Dog and 0.9 for Speech at the same time
D. Neither can; multi-label clips need two separate models

*Answer:* C. Only model B can output 0.9 for Dog and 0.9 for Speech at the same time. Softmax outputs sum to 1, so two classes cannot both be 0.9. Independent sigmoids treat each class as its own binary question, which is why audio taggers trained on AudioSet use sigmoid outputs and binary cross-entropy.

## Lesson 4: Scoring a tagger: average precision and mAP

How do you score a model that outputs 527 probabilities per clip? Accuracy at a fixed threshold is a poor fit: most classes are rare, so predicting "absent" everywhere looks accurate, and the best threshold differs per class.

AudioSet papers instead use **mean average precision (mAP)**. For each class separately, rank all evaluation clips by that class's score. **Average precision (AP)** looks at the ranking only, not at any threshold. **mAP** is the mean of AP over classes.

Precision at a cut-off is the fraction of clips above it that truly contain the class. Hershey et al. define AP as the precision "averaged across lists just long enough to include each individual positive". In symbols: walk down the ranked list; each time you reach a true positive at rank $r$, record the precision $P@r$ (positives so far divided by $r$); average those values over the $R$ positives.

$$
\mathrm{AP}_k = \frac{1}{R_k} \sum_{r:\, \text{clip at rank } r \text{ is positive}} P@r, \qquad \mathrm{mAP} = \frac{1}{K} \sum_{k=1}^{K} \mathrm{AP}_k
$$
*For class k with R_k positive clips. This matches scikit-learn average_precision_score when scores have no ties.*

**Animation: Toy scores: 6 clips x 3 classes**
1. Sigmoid scores from a hypothetical tagger on six clips. Each column will be ranked on its own.
2. Highlighted cells are the true labels. The task is multi-label: c1 has Dog and Speech, c2 has Rain and Speech.
3. Note c4 scores 0.75 for Speech but contains no speech, and c3 scores 0.65 for Dog without a dog. These errors will lower AP.

**Animation: Ranking each class and reading off precision at each hit**
1. Dog: c1 (hit, P = 1/1), c3 (miss), c4 (hit, P = 2/3). AP = (1 + 0.667) / 2 = 0.833.
2. Rain: c2 and c3 are hits at ranks 1 and 2 (P = 1, 1), c5 is a miss, c6 a hit at rank 4 (P = 3/4). AP = 0.917.
3. Speech: c5 hit (1), c4 miss, c2 hit (2/3), c1 hit (3/4). AP = (1 + 0.667 + 0.75) / 3 = 0.806.

**Animation: Per-class AP and the mean**
1. Averaging the three APs gives mAP = 0.852. Our script checks this against scikit-learn's average_precision_score (macro average, which weights each class equally).

> **warn:** AP depends on how common a class is: a random ranking gets an AP near the class's positive rate. Hershey et al. note that most of their classes had priors (the fraction of clips that contain the class) below $10^{-4}$, so reported mAPs look small even when false alarm rates are good. Only compare mAP numbers computed on the same evaluation set and class list.

Reference points on AudioSet, each from its own paper. "Balanced" refers to the evaluation set: AudioSet's eval split was picked to hold at least 59 examples of every class (20,383 segments on the dataset page) instead of the natural, very skewed class frequencies. An ensemble combines several separately trained models.

- AudioSet paper baseline (485 classes at the time): balanced mAP 0.314.
- YAMNet README (521 classes, 20,366-segment eval set): balanced mAP 0.306.
- PANNs CNN14: 0.431.
- AST (lesson 6): 0.459 for the best single model, 0.485 for an ensemble.

The setups differ (class lists, eval set versions, balancing), so treat these as rough landmarks rather than a leaderboard.

**Quiz:** For one class, the ranked list of 4 clips is: positive, negative, negative, positive. What is the AP?
A. 0.50
B. 0.625
C. 0.75
D. 1.00

*Answer:* C. 0.75. The hits are at ranks 1 and 4, with precision 1/1 = 1 and 2/4 = 0.5. Their mean is 0.75.

**Quiz:** You raise the decision threshold for Dog from 0.5 to 0.8 without changing the model. What happens to Dog AP?
A. It is unchanged, because AP depends only on the ranking of scores
B. It rises, because fewer false positives are output
C. It falls, because fewer positives are detected
D. It becomes undefined

*Answer:* A. It is unchanged, because AP depends only on the ranking of scores. AP is computed from the order of clips by score, sweeping every possible cut-off. A threshold only matters when you convert scores into hard tags for a product, which is a separate decision.

## Lesson 5: When, not just whether: sound event detection with strong labels

A smoke-alarm app is not satisfied with "an alarm sounds somewhere in these 10 seconds". It wants "alarm from 3.2 s to 7.9 s", so it can wake someone, log the time and ignore a two-second test. Tagging, the job of lessons 1 to 4, answers *whether* a class is present in a clip. **Sound event detection (SED)** answers *when*: for every class it returns a list of events, each with an **onset** (start time) and an **offset** (end time). In **polyphonic** SED, events of different classes may overlap, such as speech over a running dishwasher.

Training a detector raises a labeling question. Lesson 3's **weak labels** say only that a class occurs somewhere in a clip. **Strong labels** give each event's onset and offset.

Hershey et al. (2021) collected strong labels for part of AudioSet: annotators dragged time regions on a spectrogram display, and the authors judge the timings precise to about 0.1 s. The release covers 356 of the 527 classes (all music subclasses were merged into one Music label) on **66,924 training clips**, against about 1.8 million clips with weak labels, plus 14,470 strongly relabeled evaluation clips. Because annotators were asked to mark every sound they heard, the relabeled clips held almost twice as many positive class and clip pairs as before, 217k against 147k.

To output times, the network must keep its time axis to the end. Instead of one score vector per clip, its last layer gives one sigmoid probability per class for every output **frame**, a short step such as 40 ms. A clip score is then a pooling of those frame scores (lesson 3), so the same network can be trained on weak labels through the pooled score, or on strong labels with a loss on every frame.

With 0.96 s frames, Hershey et al. projected the strong labels onto the frame grid: a frame inherits a label if the event fills at least 50% of it (480 ms), or if it holds at least 50% of that label's total labeled duration, so events shorter than 480 ms still reach some frame.

Frame probabilities are not yet events. Post-processing has three steps:

1. **Threshold** each class's frame scores (0.5, or a value tuned per class) to get on and off frames.
2. **Median filter**: replace each score by the median of a window of $w$ frames centred on it. A median ignores a minority, so an isolated blip shorter than about half the window disappears and a short dip inside an event is filled in. The baseline of DCASE 2024 (Detection and Classification of Acoustic Scenes and Events, the yearly challenge and workshop for this field) for sound event detection uses a different width per class, from 1 to 17 frames.
3. **Merge** each run of consecutive on frames into one event, from the first frame's start to the last frame's end.

A variant of step 1 is **hysteresis**: an event starts only when the score rises above a high threshold and ends only when it falls below a lower one, so a score wobbling around a single threshold does not chop an event into pieces.

**Animation: From 20 frame scores to events (toy numbers, 0.1 s frames)**
1. Toy Dog scores for a 2 s clip, one per 0.1 s frame. The reference (second row) has two barks: 0.5 to 1.15 s and 1.6 to 1.9 s.
2. Threshold at 0.5 on the raw scores. Highlighted frames are on: a blip at frame 2, a dip at frame 8 that splits the first bark, so 4 events in total.
3. Median filter of width 3: each value becomes the median of itself and its two neighbours. The lone 0.62 at frame 2 drops to 0.10 and the 0.42 dip at frame 8 rises to 0.88.
4. Threshold the filtered scores: frames 5 to 10 and 15 to 17 are on, giving two events, 0.5 to 1.1 s and 1.5 to 1.8 s.

**Predict:** Score both versions against the two reference barks. A detected event counts as correct if its onset is within 200 ms of the reference onset and its offset within 200 ms of the reference offset. What is the F1 score (2TP over 2TP + FP + FN) for the raw 4 events, and for the filtered 2?

*Answer:* **Raw: F1 = 0.333.** Only (1.5, 1.8) matches a bark (onset 0.1 s early, offset 0.1 s early). The blip (0.2, 0.3) and both halves of the split bark fail: (0.5, 0.8) ends 0.35 s too early and (0.9, 1.1) starts 0.4 s too late. So TP = 1, FP = 3, FN = 1 and F1 = 2/(2 + 3 + 1).

**Filtered: F1 = 1.0.** (0.5, 1.1) matches the first bark and (1.5, 1.8) the second, with nothing left over. Post-processing alone tripled the score; the network did not change.

That rule is **collar-based event F1**, the event-based metric of the `sed_eval` toolbox used in DCASE. An estimated event is a true positive when it has the same class as an unmatched reference event, its onset is within a **collar** of the reference onset, and its offset is within the larger of the collar and a fraction of the reference event's length. DCASE 2024's sound event detection task reports it with a 200 ms collar and 20% of the event length, at threshold 0.5. Each reference event can be matched only once, so a second detection of the same bark is a false positive.

$$
|t^{\text{est}}_{\text{on}} - t^{\text{ref}}_{\text{on}}| \le 0.2\,\text{s}, \quad |t^{\text{est}}_{\text{off}} - t^{\text{ref}}_{\text{off}}| \le \max\big(0.2\,\text{s},\; 0.2\,(t^{\text{ref}}_{\text{off}} - t^{\text{ref}}_{\text{on}})\big), \qquad F_1 = \frac{2\,TP}{2\,TP + FP + FN}
$$
*A detection matches a reference event of the same class when both conditions hold (DCASE 2024 settings). F1 counts each matched pair once; unmatched detections are false positives and unmatched references are false negatives.*

**Animation: Event counts for the toy clip, before and after the median filter**
1. Raw threshold: 1 true positive, 3 false positives (blip plus the two halves of the split bark), 1 missed bark. F1 = 0.333, drawn as 3.33 on a 0 to 10 scale.
2. After a width-3 median filter: both barks matched, no false positives. F1 = 1.0. The same scores, a different operating point, a very different number.

> **warn:** Collar F1 measures one operating point, so it mixes up the quality of the scores with the tuning of threshold and filter. It also punishes reasonable boundary disagreements: five barks are one event to one annotator and five to another. Bilen et al. (2020) re-scored three DCASE 2019 systems: with collars they got 23.70%, 42.32% and 39.90% F1, while an overlap-based rule at 0.5 gave 61.38%, 60.13% and 63.24%. Many of the first system's false positives were split detections; the ranking changed.

Their replacement, the **polyphonic sound detection score (PSDS)**, uses overlap instead of collars and sweeps the threshold instead of fixing it:

- **Detection tolerance criterion (DTC)**: a detection is relevant only if at least a fraction $\rho_{DTC}$ of its duration overlaps reference events of its class; otherwise it is a false positive.
- **Ground truth intersection criterion (GTC)**: a reference event counts as detected if relevant detections cover at least a fraction $\rho_{GTC}$ of it.
- For each threshold, each class gets a true positive ratio (detected events over reference events) and a false positive rate in events per hour. Sweeping the threshold traces a ROC-like curve per class (a receiver operating characteristic, or ROC, curve plots hits against false alarms as the threshold moves; here, true positive ratio against false positives per hour).

$$
r(e) = \mu_{TP}(e) - \alpha_{ST}\,\sigma_{TP}(e), \qquad \mathrm{PSDS} = \frac{1}{e_{\max}} \int_0^{e_{\max}} r(e)\, de
$$
*The class curves merge into one: the mean true positive ratio across classes at false positive rate e, minus alpha_ST times their standard deviation (a penalty for uneven classes). PSDS is the area under it up to e_max false positives per hour, divided by e_max.*

DCASE 2024 computed PSDS with $\rho_{DTC} = \rho_{GTC} = 0.7$, $\alpha_{ST} = 1$, no extra cost for cross-triggers (detections that land on a different labeled class, weight $\alpha_{CT} = 0$) and $e_{\max} = 100$ false positives per hour. Because it integrates over thresholds, PSDS compares the scores themselves; the threshold for a product is chosen afterwards.

Strong labels also improve plain tagging. Hershey et al. scored a ResNet-50 by d-prime, $d' = \sqrt{2}\,F^{-1}(\text{AUC})$, where AUC is the area under the ROC curve (the chance that a random positive outscores a random negative) and $F^{-1}$ the inverse of the standard normal cumulative distribution function, on the strong evaluation set with hard, explicitly confirmed negatives. Trained on the 1.8M weak clips it reached $d' = 1.13$; fine-tuned on a mix of weak and Strong-67k clips, $1.39$. Comparing with labels stretched over the whole clip, they attribute 0.11 of the gain to timing precision and 0.15 to the other differences in the new labels.

> **key:** Detection is tagging plus time. Keep frame-level outputs, turn them into events with a threshold, a median filter (width chosen per class from typical event length) and merging, and evaluate the scores with PSDS across thresholds. Report collar F1 only together with the operating point that produced it.

**Quiz:** Your model outputs one score every 40 ms. Glass-break events last about 80 ms (2 frames). You apply a median filter of width 9 frames to every class. What happens to glass breaks?
A. They are preserved, because the median keeps the largest values
B. They mostly vanish: a width-9 median needs at least 5 high frames in the window, and a 2-frame event never has them
C. They are stretched to 9 frames, inflating the offset error
D. Nothing changes, because the threshold is applied before filtering

*Answer:* B. They mostly vanish: a width-9 median needs at least 5 high frames in the window, and a 2-frame event never has them. The median of 9 values is the 5th largest, so a run of 2 high frames is always outvoted by the 7 low ones around it. This is why DCASE baselines tune the window per class: long windows suit long sounds such as a vacuum cleaner, and short sounds need width 1 or 3.

**Quiz:** System A has higher collar F1 at threshold 0.5; system B has higher PSDS. You will tune the threshold later for a product that tolerates about 10 false alarms per hour. Which result tells you more?
A. A's F1, because 0.5 is the standard threshold
B. Neither: SED systems can only be compared by listening
C. B's PSDS, because it summarizes performance over all thresholds up to a false positive rate, including the one you will pick
D. A's F1, because PSDS ignores false positives

*Answer:* C. B's PSDS, because it summarizes performance over all thresholds up to a false positive rate, including the one you will pick. F1 at 0.5 scores a single operating point that your product will not use. PSDS integrates the true positive ratio over false positive rates up to e_max, so a higher PSDS means better trade-offs across the range. Check the PSD-ROC curve near 10 per hour if that region matters most.

## Lesson 6: AST and SpecAugment: patches, attention and masked bands

CNNs such as VGGish, YAMNet and PANNs look at local time-frequency neighborhoods and grow their view layer by layer. The **Audio Spectrogram Transformer (AST)** of Gong, Chung and Glass (2021) drops convolutions entirely: it treats the spectrogram like an image in a **Vision Transformer (ViT)**, the image model of Dosovitskiy et al. (2021) that cuts a picture into 16 x 16 pixel patches and processes them as a sequence of tokens, like words in a sentence.

The core of a Transformer (Vaswani et al. 2017) is **self-attention**. Each token is multiplied by three learned matrices to give a **query** (what it is looking for), a **key** (what it offers) and a **value** (what it passes on). A token's output is a weighted average of all value vectors, with weights from a softmax over the dot products of its query with every key, divided by $\sqrt{d}$ for key length $d$ so the softmax does not saturate. So every patch can attend to (draw information from) every other patch from the first layer, where a CNN needs many layers before distant time-frequency regions meet.

$$
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{Q K^{\top}}{\sqrt{d}}\right) V
$$
*Scaled dot-product attention from Vaswani et al. Row i of Q K-transpose holds token i's dot products with every key; the softmax turns each row into weights that sum to 1; multiplying by V mixes the value vectors.*

**Animation: Self-attention on 3 toy patches (d = 2)**
1. Toy queries and keys: patch 1 = (1, 0), patch 2 = (0, 1), patch 3 = (1, 1), the same vectors for both. Cells are query-key dot products divided by the square root of 2.
2. Softmax along each row. Patch 1 splits its attention 0.401 / 0.198 / 0.401: it gives least weight to patch 2, which shares nothing with it, and as much to patch 3, which shares its first component, as to itself.
3. Outputs with values (1, 0), (0, 1) and (0.5, 0.5): patch 1 becomes (0.602, 0.398), patch 2 (0.398, 0.602), patch 3 (0.5, 0.5). Each output is a mix of the patches it attended to, and the weights came from the data, not from distance.

AST's recipe, from the paper:

1. A $t$-second clip becomes **128** log-mel filterbank features every 10 ms (25 ms Hamming window, a taper like Hann whose ends stay at 0.08 instead of 0): a $128 \times 100t$ spectrogram, since a 10 ms hop gives 100 frames per second.
2. Cut it into **16 x 16 patches** that overlap by 6 in both time and frequency, so a new patch starts every 10 bins or frames (stride $16 - 6 = 10$).
3. Project each patch (16 x 16 = 256 numbers) to a 768-d vector with one learned linear layer, add a learned **positional embedding** (a trained vector per patch position, so the model knows where in time and frequency each patch came from, since attention alone ignores order), and prepend two extra learned tokens inherited from DeiT, the **classification token** and a distillation token, whose final outputs are averaged to summarize the whole clip.
4. Run a standard Transformer encoder (12 layers, 12 heads, width 768; the 12 heads are attention computations run side by side on 64-number slices of the 768, then joined).
5. A linear layer with **sigmoid** on that averaged token output gives the class scores.

The weights start from an ImageNet-trained vision transformer, DeiT (Touvron et al. 2021, short for data-efficient image transformers; ImageNet is a labeled photo dataset of about 1.3 million training images in 1,000 classes), which the paper shows helps noticeably, most of all when audio training data is small.

$$
N = 12 \left\lceil \frac{100t - 16}{10} \right\rceil, \qquad t = 10\text{ s}: \; N = 12 \times 99 = 1188
$$
*Number of patches (sequence length) from the AST paper. Patch rows start at mel bins 0, 10, up to 110 (110 + 16 = 126 fits in 128), giving 12 rows. Columns start every 10 of the 100t frames: 1000 minus 16 is 984, and 984/10 = 98.4, rounded up to 99 for 10 s.*

AST reached 0.459 mAP on AudioSet as a single model (0.485 as an ensemble) and 95.6% accuracy on ESC-50 when also pretrained on AudioSet (88.7% with ImageNet pretraining only). The price is sequence length: self-attention cost grows with the square of $N$, because every token scores every other token (1188 x 1188 is about 1.4 million attention weights per head in every layer), and a 10 s clip already gives 1188 tokens by the formula (the paper's Table 5 lists 1212 for its AudioSet model, whose inputs are set to 1024 frames, about 10.24 s, giving 12 rows times 101 columns).

Both PANNs and AST train with **SpecAugment** (Park et al. 2019), originally proposed for speech recognition. It edits the log-mel spectrogram itself, treating it like an image:

- **Frequency masking**: choose a width $f$ uniformly from 0 to a parameter $F$, a start $f_0$ in $[0, \nu - f)$ where $\nu$ is the number of mel channels, and blank bins $f_0$ to $f_0 + f - 1$.
- **Time masking**: the same with width $t$ up to $T$ over consecutive time steps (here $t$ counts mask time steps, not the clip length in seconds used above).
- An optional **time warp** picks a point in time and shifts it left or right by up to $W$ steps, stretching the spectrogram on one side and squeezing it on the other. Several masks of each kind can also be applied to one example.

The spectrograms are normalized to zero mean, so setting masked values to 0 equals filling them with the mean.

**Animation: SpecAugment on a toy 8 x 12 log-mel spectrogram**
1. Toy normalized log-mel spectrogram (mean about 0): a two-band tonal sound (mel 6 and mel 3) from t3 to t9, and a low-frequency thump at t0 and t1.
2. Frequency mask with f = 2, f0 = 5: rows mel 5 and mel 6 are set to 0 for every time step. One of the tone's two bands disappears.
3. Time mask instead, with t = 3, t0 = 5: steps t5 to t7 are set to 0 in every band. The tone now has a gap in the middle.
4. Both masks together. The label is still the same sound, so the model must recognize it from the remaining band and the remaining time steps.

**Predict:** Why would hiding parts of the input make a classifier better on clean test audio?

*Answer:* Masking removes the easy shortcut of relying on one band or one moment. The model has to use several partial cues, which is what it needs when real recordings have a band covered by wind noise or an event partly overlapped by another sound. It acts as a regularizer (anything that makes memorizing the training examples harder, so the model generalizes better), and it costs almost nothing because it runs on features already in memory.

> **tip:** Scale the mask sizes to your input. SpecAugment's basic policy for LibriSpeech (about 1,000 hours of read English audiobooks) used F = 27 mel channels and T = 100 time steps with one mask of each kind; AST used a maximum time mask of 192 frames and a maximum frequency mask of 48 bins on its 128-bin inputs. Copied unchanged to a 64-bin input, a 48-bin mask could hide three quarters of the spectrum.

**Quiz:** Using AST's formula, how many patches does a 5 s clip produce?
A. 600
B. 480
C. 588
D. 1188

*Answer:* C. 588. $100t - 16 = 484$, divided by 10 and rounded up gives 49 patch columns; times 12 rows gives 588. The 10 s case gives 1188.

**Quiz:** A teammate implements frequency masking by writing -80 (very quiet in their dB scale) into masked bins of unnormalized log-mel features. What is the problem?
A. Nothing, silence is the most natural mask value
B. Masks must be applied to the waveform, not the spectrogram
C. Frequency masks must always cover exactly F bins
D. The masked block becomes an extreme, easy-to-spot value instead of the mean; SpecAugment normalizes to zero mean so 0 equals the mean

*Answer:* D. The masked block becomes an extreme, easy-to-spot value instead of the mean; SpecAugment normalizes to zero mean so 0 equals the mean. In the paper, features are normalized to zero mean and masked values are set to 0, which is the mean. Filling with an extreme value creates an unnatural pattern the model can learn to detect, and it shifts the input statistics compared with test time.

## Lesson 7: AudioSet training recipes: imbalance, mixup, label noise, distillation

Take four classes with 50,000, 5,000, 500 and 50 training clips. Shuffle them and cut batches of 32: on average a batch holds 28.8 clips of the first class and 0.029 of the last, so the rarest class turns up in about one batch in 35. The network sees it so seldom that predicting "absent" is nearly free, and its AP stays near its tiny prior.

AudioSet is far more skewed. The PSLA paper (Gong, Chung and Glass 2021; PSLA stands for pretraining, sampling, labeling and aggregation) counts 949,029 Music clips against 61 for Toothbrush, a ratio of 15,557. That paper ablates, one change at a time, the training choices behind the mAP numbers of lesson 4.

**Balanced sampling.** PSLA gives each training clip $i$ a weight that sums one over the class count $c_k$ for every class $k$ in its label set $y^{(i)}$. Each epoch still feeds $N$ clips (the dataset size), but draws them with replacement from a multinomial distribution proportional to those weights, so a clip carrying a rare class is drawn far more often. Summing over the clip's labels handles multi-label clips: a clip with one rare and one common class gets nearly the rare class's weight.

$$
w^{(i)} = \sum_{k \in y^{(i)}} \frac{1}{c_k}, \qquad P(\text{draw clip } i) = \frac{w^{(i)}}{\sum_j w^{(j)}}
$$
*PSLA's sampling weight. With single-label clips every class then carries the same total weight, c_k times 1/c_k = 1. A clip with no labels would get weight 0, so a dataset with empty clips needs its own rule for them (the lab in lesson 8 treats "nothing" as one more class).*

**Animation: Clips per class in a batch of 32 (toy counts 50,000 to 50)**
1. Uniform shuffling: the batch mirrors the data, 28.8 / 2.88 / 0.29 / 0.03 clips. Class D appears in roughly one batch in 35.
2. Balanced sampling with w = 1/c: each class gets the same total weight, so 8 clips of each per batch on average. Class D's 50 clips now repeat about 280 times per epoch of 55,550 draws.
3. Simplified: these are single-label toy classes. In AudioSet rare classes co-occur with Speech or Music, so oversampling them also oversamples the common ones, and PSLA's measured class mix stays uneven.

> **warn:** Balanced sampling alone lowered PSLA's full-set mAP from 0.3939 to 0.3721: after 30 epochs 40.9% of clips had never been drawn, and the rare clips were exact repeats, which invites overfitting. It helped once augmentation made repeats differ. PANNs, with its own balanced sampler and no mixup, reports the opposite sign for balancing (0.375 without, 0.416 with). Such recipe effects depend on the setup, so measure them on yours.

**Mixup** (Zhang et al. 2018) trains on blends of two examples: draw $\lambda$ from a Beta($\alpha$, $\alpha$) distribution (a distribution on 0 to 1, symmetric about 0.5, that concentrates near 0.5 as $\alpha$ grows), then mix both the inputs and the label vectors. For sound the blend has a physical meaning, two sources heard at once, which is exactly what a multi-label target describes.

PSLA mixes waveforms, uses $\alpha = 10$ so that $\lambda$ stays near 0.5 and both sounds remain audible, and mixes only half the samples (mixup rate 0.5), so the model also sees unmixed clips like the ones at test time. PANNs mixes log-mel spectrograms by default and measured 0.431 mAP that way against 0.425 for waveform mixing. The two are not the same operation: the log of a sum of energies is not the sum of the logs.

$$
\tilde{x} = \lambda x^{(i)} + (1-\lambda)\, x^{(j)}, \qquad \tilde{y} = \lambda y^{(i)} + (1-\lambda)\, y^{(j)}, \qquad \lambda \sim \mathrm{Beta}(\alpha, \alpha)
$$
*Mixup as written in the mixup paper and PSLA. The mixed label is a soft multi-label target; binary cross-entropy accepts values between 0 and 1.*

**Predict:** Classes are (Dog, Siren, Rain, Speech). Clip i has Dog and Speech, so y_i = (1, 0, 0, 1); clip j has Siren and Speech, y_j = (0, 1, 0, 1). With lambda = 0.3, what is the mixed target?

*Answer:* $\tilde{y} = 0.3\,(1,0,0,1) + 0.7\,(0,1,0,1) = (0.3, 0.7, 0, 1)$. Dog and Siren get soft targets in proportion to how much of each clip is in the blend, Rain stays 0, and Speech stays exactly **1** because it was present in both clips. With $\alpha = 10$ such a lopsided $\lambda$ is unlikely; most draws fall between about 0.35 and 0.65.

**Noisy labels.** AudioSet's annotators confirmed candidate labels proposed by automatic systems, so missing labels are common. In the full set only 3.7% of Speech clips also carry Male, Female or Child speech, and the PSLA authors found the APs of those child classes (0.07, 0.09 and 0.45) far below Speech's 0.80. Their **label enhancement** trains a teacher model (a first tagger trained on the original labels, whose scores guide the relabeling), sets each class's threshold to the teacher's mean score over clips labeled with that class, and then adds a parent or child label from the ontology branch of an existing label whenever the teacher scores it above that threshold. On the balanced set it raised mAP from 0.3108 to 0.3162; the authors note the evaluation labels carry the same omissions, which hides part of the gain.

**Aggregation.** Averaging the weights of checkpoints from the later epochs (weight averaging) raised the full-set mAP from 0.4397 to 0.4435 at no inference cost, and an ensemble of separately trained models reached **0.474**. With ImageNet initialization as well, PSLA's single EfficientNet-B2 (a mid-sized model from Tan and Le's EfficientNet family of image CNNs) of 13.6M parameters scored **0.444**, above the previous best system's 0.439 with 81M.

**Animation: PSLA on full AudioSet: mAP as each step is added**
1. EfficientNet-B2 with ImageNet initialization, trained by plain shuffling: 0.3939 mAP (PSLA Table IV).
2. Balanced sampling alone: 0.3721, lower than the baseline, because many clips go unseen and rare ones repeat exactly.
3. Adding time and frequency masking (F = 48, T = 192): 0.4265. Augmentation turns repeated rare clips into new examples.
4. Adding mixup (alpha 10, rate 0.5): 0.4397. Then averaging late checkpoint weights: 0.4435 (Table X). One paper, one architecture; each step's size can differ elsewhere.

**Distillation into small models.** Schmid, Koutini and Widmer (2023), the EfficientAT models, trained MobileNetV3 CNNs to match an ensemble of 9 PaSST transformers (Koutini et al. 2021: AST-style models trained with Patchout, which drops random spectrogram patches during training to save compute and memory; 0.495 mAP together) whose predictions were computed once, offline. The loss is $\lambda L_{label} + (1-\lambda) L_{kd}$, both binary cross-entropy on sigmoid outputs; $\lambda = 0.1$ with temperature 1 (the teacher's logits, its raw scores before the sigmoid, are divided by a temperature before the sigmoid, so 1 leaves them unchanged) worked best. A 4.88M-parameter MobileNet went from 0.417 (ImageNet initialized, no distillation) to **0.470**, about the accuracy of one PaSST-S transformer with roughly 100 times fewer multiply-accumulates, and the widest variant reached **0.483**. The general loss and why temperature matters are covered in the knowledge-distillation course.

> **tip:** A detail that matters with offline teachers: the teacher's labels were computed on clean clips, so heavy student augmentation makes the input disagree with its target. EfficientAT measured 0.464 with time and frequency masking and 0.470 without it, while mixup, which they apply to the teacher's soft labels too, still helped slightly (0.468 without it).

> **key:** The strong AudioSet numbers come from a recipe, not only an architecture: pretrained initialization, balanced sampling combined with augmentation (masking and mixup with mixed labels), some repair of missing labels, and averaging or ensembling, or distillation from such an ensemble for small models. On your own imbalanced data, the first two are the cheap ones to try.

**Quiz:** A rare class, Smoke alarm, almost always co-occurs with Speech in your data. After switching to PSLA-style balanced sampling, what happens to how often the model sees Speech?
A. It drops to the same rate as Smoke alarm
B. It also rises, because every Smoke alarm clip drawn also carries a Speech label
C. It is unaffected, because weights only count the rarest label
D. Speech is removed from those clips during sampling

*Answer:* B. It also rises, because every Smoke alarm clip drawn also carries a Speech label. Sampling picks whole clips. Each heavily weighted Smoke alarm clip brings its Speech label along, so common classes that co-occur with rare ones are oversampled too. PSLA's measured class frequencies after balanced sampling stay uneven for exactly this reason.

**Quiz:** You distill from teacher scores precomputed on unaugmented clips and add strong SpecAugment masks to the student's inputs. Why can this lower the student's accuracy?
A. Masks make the student's input disagree with the target: the teacher scored the whole clip, the student sees a damaged one
B. SpecAugment is only allowed for speech recognition
C. Distillation needs softmax outputs and masking breaks them
D. Masks change the number of classes

*Answer:* A. Masks make the student's input disagree with the target: the teacher scored the whole clip, the student sees a damaged one. With offline distillation the target was computed for the clean clip. If a mask hides the event, the student is still told the event is there with the teacher's confidence. EfficientAT measured a gain from switching masking off (0.464 to 0.470); consistent teaching, where teacher and student see the same augmented input, avoids the mismatch but needs the teacher at training time.

## Lesson 8: Lab: an MFCC baseline and a tiny CNN tagger on synthetic sounds

Time to train something. The lab set is generated in NumPy, so every label is exact. Each 2 s clip at 16 kHz holds zero to three events from six classes: steady **tone**, rising or falling **chirp**, band-passed **noise burst**, **click** train, **harmonic** stack and **warble** (a tone with vibrato), each with random pitch, 0.15 to 1.2 s duration and 0 to 20 dB SNR (signal-to-noise ratio, the event's power over the background's) over background noise from white (flat spectrum) to pink (power falling as 1/f).

The classes are imbalanced on purpose: tone is in 38% of training clips, warble in 5% (64 of 1,200). Splits: 1,200 train, 300 validation, 600 test, plus 600 clips recorded under new conditions for lesson 10. **Every number in this lesson and lesson 10 is one seed on synthetic audio**, trained on 2 CPU threads; differences of a point or two can be noise.

```
import numpy as np
SR, N = 16000, 32000                       # 2.0 s clips
PRIOR = [0.40, 0.30, 0.30, 0.10, 0.25, 0.06]   # tone chirp burst clicks harmonic warble

def make_event(c, n, rng):                 # unit-RMS event of class c, n samples
    t = np.arange(n) / SR
    if c == 0:   y = np.sin(2*np.pi*rng.uniform(300, 3000)*t)            # steady tone
    elif c == 1:                                                          # chirp
        f0, f1 = rng.uniform(300, 1500), rng.uniform(2000, 6000)
        if rng.random() < 0.5: f0, f1 = f1, f0                # or falling
        y = np.sin(2*np.pi*(f0*t + (f1-f0)*t**2/(2*t[-1])))
    elif c == 5:                                                          # warble
        f, d, r = rng.uniform(500, 2500), rng.uniform(.05, .15), rng.uniform(4, 10)
        y = np.sin(2*np.pi*f*t + d*f/r*np.sin(2*np.pi*r*t))
    else: ...    # 2 band-passed noise, 3 click train, 4 harmonic stack (see lab files)
    return y / np.sqrt(np.mean(y**2))

def make_clip(rng):
    x, events = np.zeros(N), []
    present = [c for c in range(6) if rng.random() < PRIOR[c]][:3]
    for c in present:
        d = rng.uniform(0.15, 1.2); n = int(d*SR); on = int(rng.uniform(0, 2.0-d)*SR)
        x[on:on+n] += make_event(c, n, rng) * 10**(rng.uniform(0, 20)/20)  # SNR 0-20 dB
        events.append((c, on/SR, (on+n)/SR))        # strong labels, kept for lesson 10
    x += coloured_noise(N, rng.uniform(0, 1), rng)  # white to pink background, unit RMS
    return logmel(x), events     # 64 x 198 log-mel, lesson 1's front end
```
*The generator, shortened (coloured_noise and logmel are a few lines each in the lab files). Features use lesson 1's front end: 25 ms Hann window, 10 ms hop, 64 mel bins from 125 to 7500 Hz, log with a small offset.*

The classic baseline is **MFCCs** (mel-frequency cepstral coefficients): take each frame's 64 log-mel values and apply a discrete cosine transform (DCT) across the mel axis. Low coefficients describe the broad shape of the spectrum (overall tilt, a hump in the middle), higher ones finer ripples; keeping the first 20 gives a compact, roughly decorrelated description of the frame. To get one vector per clip, summarize each coefficient by its mean and standard deviation over the 198 frames, 40 numbers, and fit one logistic regression per class. ESC-50's original baseline was in this family: MFCCs and zero-crossing rate with a random forest, 44.3% accuracy.

```
from scipy.fft import dct
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import average_precision_score

def mfcc_stats(X, n=20):          # X: (clips, 64 mel, 198 frames) log-mel
    C = dct(X, type=2, axis=1, norm="ortho")[:, :n, :]    # DCT across the mel axis
    return np.concatenate([C.mean(2), C.std(2)], 1)       # 40 numbers per clip

sc = StandardScaler().fit(mfcc_stats(Xtr))           # Xtr, Xte: log-mel arrays
Ftr, Fte = sc.transform(mfcc_stats(Xtr)), sc.transform(mfcc_stats(Xte))
P = np.zeros_like(Yte)
for k in range(6):                # one binary logistic regression per class
    clf = LogisticRegression(max_iter=2000).fit(Ftr, Ytr[:, k])
    P[:, k] = clf.predict_proba(Fte)[:, 1]
ap = [average_precision_score(Yte[:, k], P[:, k]) for k in range(6)]
```
*MFCC summary statistics and six binary logistic regressions (features standardized first). About a second on the CPU.*

**Predict:** The MFCC baseline gets test mAP 0.747. Which two classes do you expect it to rank worst, and why?

*Answer:* **Warble (AP 0.204) and tone (0.592).** Noise bursts (0.991), clicks (0.939) and harmonic stacks (0.937) change the broad spectral shape, which is what low MFCCs capture. A tone and a warble are both one narrow peak at a random pitch; averaging over frames throws away the slow vibrato that separates them, and a narrow peak barely moves 20 smooth coefficients. Warble's AP is still above its prior (0.04, the AP of a random ranking), but not by much.

Next, a **tiny CNN** on the log-mels. Three 3 x 3 convolution blocks (16, 32 and 64 channels) shrink frequency 8 times and time 4 times, the frequency axis is averaged away, and a 1 x 1 convolution gives a sigmoid probability for each class every 40 ms. A pooling head (lesson 3) turns those frame probabilities into one clip score, and only the clip score sees the loss, so the frame outputs are trained from weak labels alone. The network has 24,300 parameters and 30 epochs take about 85 seconds.

```
import torch, torch.nn as nn, torch.nn.functional as F

class TinyCNN(nn.Module):            # 24,300 parameters
    def __init__(s, pool="att"):
        super().__init__(); s.pool = pool
        blk = lambda i, o: nn.Sequential(nn.Conv2d(i, o, 3, padding=1), nn.BatchNorm2d(o), nn.ReLU())
        s.b1, s.b2, s.b3 = blk(1, 16), blk(16, 32), blk(32, 64)
        s.cla = nn.Conv1d(64, 6, 1)      # frame classifier
        s.att = nn.Conv1d(64, 6, 1)      # frame attention scores
        s.drop = nn.Dropout(0.2)
    def features(s, x):                  # x: (B, 1, 64 mel, 198 frames)
        x = F.max_pool2d(s.b1(x), 2)     # (B, 16, 32, 99)
        x = F.max_pool2d(s.b2(x), 2)     # (B, 32, 16, 49)
        return F.max_pool2d(s.b3(x), (2, 1)).mean(2)  # (B, 64, 49): a vector every 40 ms
    def forward(s, x):
        h = s.features(x)
        fr = torch.sigmoid(s.cla(s.drop(h)))  # frame probabilities (B, 6, 49)
        if s.pool == "mean": return fr.mean(2), fr
        if s.pool == "max":  return fr.max(2).values, fr
        w = torch.softmax(s.att(h), dim=2)            # weights over time, per class
        return (w * fr).sum(2), fr                    # attention pooling

# training: Adam 1e-3, batch 32, 30 epochs, binary cross-entropy on the pooled clip score,
# keep the epoch with the best validation mAP; torch.set_num_threads(2)
```
*The model used for every run in this lab and lesson 10. Only the pooling line differs between the mean, max and attention variants.*

**Animation: Test AP per class (600 clips, one seed)**
1. MFCC statistics plus logistic regression: test mAP 0.747. Strong on classes that change the spectral shape, weak on tone and warble.
2. Tiny CNN with attention pooling, plain shuffled batches: mAP 0.843. Five classes are near perfect, but warble sits at 0.090, close to its 0.04 prior.
3. Same model with balanced sampling (lesson 7): warble jumps to 0.862 and mAP to 0.972. Nothing changed but which clips fill each batch.

The plain CNN did not just do badly on warble at test time: its warble AP on the **training** set was 0.307, so it never learned the class. With 64 warble clips among 1,200, about 1.7 per batch, two thirds of them sharing the clip with other sounds, predicting "no warble" costs almost nothing. Balanced sampling, with lesson 7's weights $w = \sum 1/c_k$ and the 228 empty clips treated as one more class, shows warble clips about as often as the others, and training-set warble AP reaches 1.000.

**Animation: Pooling head versus test mAP (balanced sampling, one seed)**
1. Mean pooling: 0.791. Events last 0.15 to 1.2 s of a 2 s clip, so averaging over all 49 frames dilutes short events, as in lesson 3's bark example.
2. Max pooling (0.970) and attention pooling (0.972) both let a few frames decide. The gap between them is within what one seed can move.

Finally, the augmentations of lessons 6 and 7 on the balanced attention model. SpecAugment here is one frequency mask of up to 8 of the 64 bins and one time mask of up to 20 of the 198 frames, filled with 0 (the per-bin mean after normalization). Mixup uses PSLA's settings, $\lambda \sim$ Beta(10, 10) with half the batches mixed and labels mixed the same way, but blends the normalized log-mel inputs, as PANNs does, rather than waveforms as PSLA does.

Test mAP: 0.972 without either, 0.974 with SpecAugment, 0.986 with mixup, 0.985 with both. Each is one run with one seed and no repeats, so gaps of about 0.01 (mixup against both, SpecAugment against none) are inside run-to-run noise, not effects. Most of the movement is in warble: 0.862, 0.902, 0.947 and 0.943. The test set is nearly saturated, so lesson 10 asks the more telling question: what happens on audio recorded differently?

**Animation: Augmentation on the balanced attention CNN: test mAP and warble AP**
1. Test mAP for the four runs. All within 0.015 of each other on a nearly saturated test set; one seed each.
2. Warble AP, the hardest class, moves more: the two mixup runs are highest (0.947, 0.943), too close for one seed to separate. Treat this as a hint to test on your data, not as a ranking.

> **warn:** Synthetic sounds are easier and cleaner than real ones: no label noise, no music under everything, six classes instead of 527. Use this lab to see mechanisms (a rare class that is never learned, mean pooling diluting short events), not to predict numbers on AudioSet or ESC-50.

> **key:** Report AP per class, not only mAP. Here the plain CNN's mAP of 0.843 looked respectable while one class was at chance, and the fix (balanced sampling) was a change to the data loader, not the model.

**Quiz:** A class has AP 0.09 on the test set and 0.31 on the training set, with a prior of 0.04. What is the most likely diagnosis?
A. Overfitting: the model memorized the class's training clips
B. The test labels for that class are wrong
C. Underfitting from imbalance: the model barely learned the class at all, so look at how often it appears in batches
D. The class needs a lower decision threshold

*Answer:* C. Underfitting from imbalance: the model barely learned the class at all, so look at how often it appears in batches. Overfitting would show a high training AP and a low test AP. A low AP on the training data itself means the class was never learned; with few examples per batch the loss barely rewards it. Balanced sampling (or class-weighted loss) is the first fix. A threshold cannot change AP, which depends only on the ranking.

**Quiz:** Why did mean pooling score 0.791 against 0.972 for attention pooling on this data?
A. Mean pooling has fewer parameters to train
B. Events often cover a small part of the 2 s clip, so averaging over all frames pulls a clip with a short event toward the scores of the empty frames
C. Mean pooling cannot be used with sigmoid outputs
D. Attention pooling sees more frames than mean pooling

*Answer:* B. Events often cover a small part of the 2 s clip, so averaging over all frames pulls a clip with a short event toward the scores of the empty frames. With mean pooling a 0.2 s event changes the clip score by only about a tenth of its frame scores. Max and attention pooling let the few frames containing the event dominate, which matches short sounds; lesson 3's bark example is the same effect.

## Lesson 9: Self-supervised audio embeddings and how to compare them

Cover 80% of a spectrogram with black squares and ask someone to paint the missing parts back. To do it well they must know how sounds behave: a harmonic stack continues upward in evenly spaced lines, a tone carries on through time, a click is a thin vertical stripe. **Self-supervised learning (SSL)** turns that puzzle into a training signal: the targets come from the audio itself, so the roughly 2 million AudioSet clips can be used without their labels.

The embeddings of lesson 2 (VGGish, YAMNet, PANNs) are **supervised**: they learn whatever separates the 527 AudioSet labels, including the labels' noise and omissions (lesson 7), and AST borrows an ImageNet initialization on top. SSL avoids both.

**Audio-MAE** (Huang et al. 2022, a masked autoencoder that listens) applies the image masked autoencoder to spectrograms:

1. Cut a 128-bin log-mel spectrogram into 16 x 16 patches (non-overlapping during pretraining).
2. **Mask 80%** of them at random and drop them. The encoder, a ViT-Base transformer, processes only the visible 20%, which makes pretraining far cheaper than encoding every patch.
3. A **decoder** gets the encoded patches back in their original order, with a learned mask token in every gap, and reconstructs the spectrogram. The loss is the mean squared error on the masked patches only.
4. The decoder uses **local window attention**, each patch attending only within a small time-frequency window that shifts between layers, because nearby regions of a spectrogram are strongly correlated.
5. For a task, discard the decoder and fine-tune the encoder, masking only 30% in time and 30% in frequency as augmentation.

**Animation: Audio-MAE pretraining: encode 20%, reconstruct the rest**
1. The spectrogram is cut into patches and most of them are thrown away before the encoder runs. This is the source of the cost saving: attention runs over a fifth of the tokens.
2. The decoder sees the encoded visible patches plus a mask token at every hidden position and must reconstruct the hidden energy. The loss only counts the masked patches.
3. After pretraining the decoder is discarded. The encoder is fine-tuned with labels or used frozen as an embedding model.

**BEATs** (Chen et al. 2022) keeps the masking but changes the target from raw energy to **discrete labels**, arguing that predicting a token pushes the model toward the meaning of a sound instead of every fine detail. An **acoustic tokenizer** assigns each patch an integer label; the model sees the patch sequence with 75% of the patches masked and predicts the labels at the masked positions.

Where do labels come from with no model yet? In iteration 1 the tokenizer is a **random projection**: a frozen random matrix $W$ and a frozen random codebook of vectors $v_1 \dots v_K$; a patch's label is the index of the codebook vector nearest to $W x_t$. Similar patches land near the same codebook vector, so even random labels carry structure. In later iterations a new tokenizer is trained to distill the previous SSL model, and the SSL model is retrained on its labels.

$$
\hat{z}_t = \arg\min_i \; \lVert v_i - W x_t \rVert_2^2
$$
*BEATs' cold-start tokenizer (iteration 1). x_t is the t-th flattened spectrogram patch, W a random projection and v_i the K random codebook vectors, all kept frozen.*

**Animation: Toy random-projection tokenizer: 3 patches, 3 codebook vectors**
1. Squared distances between each projected patch W x_t and each codebook vector (toy 4-d patches projected to 2-d by a fixed W). Illustrative numbers computed by our script.
2. Each patch takes the label of its nearest code: patch 1 is code 0, patch 2 is code 1, patch 3 is code 0. Patches 1 and 3 are similar, so they share a label.
3. During pretraining these integers are the targets: with patch 3 masked, the model must predict code 0 from the visible context.

Reported AudioSet results after full fine-tuning on the 2M clips (mAP, same scale as lesson 4): Audio-MAE with ViT-Base **0.473**; BEATs, 90M parameters, **0.479** after iteration 1, **0.481** after iteration 2 and **0.486** for its best single model (whose tokenizer was distilled from a fine-tuned model, so it uses labels in pretraining too), with **0.506** for an ensemble. On ESC-50, Audio-MAE reports 94.1% accuracy and BEATs up to 98.1%. The DCASE 2024 sound event detection baseline feeds BEATs frame embeddings into its detector.

Speech has its own SSL family, wav2vec 2.0 and HuBERT, trained on read speech; lesson 5 of the speech-to-text course explains them. Their embeddings shine on speech tasks and are not built for dog barks.

Which embedding should you pick? **HEAR** (Holistic Evaluation of Audio Representations, Turian et al. 2022) compared them on equal terms. Every submission implements a common API: `load_model`, `get_scene_embeddings` (one vector per clip) and `get_timestamp_embeddings` (vectors at regular time steps, for detection and transcription tasks). The embeddings are **frozen** and a shallow MLP is trained on top for each task, with no fine-tuning.

The first round evaluated 29 models from 13 teams on 19 tasks drawn from 16 datasets of speech, environmental sound and music. The results split by domain: models with pitch-tracking (CREPE) embeddings won the pitch tasks, AudioSet-pretrained taggers won broad sound tagging (FSD50K, a Freesound tagging set of about 51,000 clips in 200 classes, and ESC-50), and strong speech models won the speech tasks. The authors leave it as an open question whether one general-purpose representation can do it all.

**Animation: The HEAR protocol: one frozen embedding, many shallow probes**
1. Any submitted model exposes the same functions, so swapping embeddings is a one-line change and no task code depends on the model's framework.
2. Scene-based tasks (tagging a whole clip) train a small MLP on one vector per clip.
3. Timestamp-based tasks (event detection, music transcription) train on per-frame vectors and turn frame predictions into events, as in lesson 5. The embedding itself is never updated.

> **warn:** Fine-tuned AudioSet mAP is not a ranking of frozen embeddings. Audio-MAE and BEATs report their best numbers after updating every weight on AudioSet, while a frozen probe tests what the embedding already holds, and HEAR found no model best on every domain. A tagger with the top AudioSet mAP can still lose on pitch, speech emotion or an unusual machine sound.

> **key:** Choose an audio embedding by the domain it was trained on (environmental sound, speech, music, pitch), then measure: extract frozen embeddings for two or three candidates, train the same linear or small MLP probe on each with a split by recording, and keep the winner. Lesson 10 runs exactly this kind of probe.

**Quiz:** Why is Audio-MAE pretraining much cheaper per clip than running its encoder over every patch?
A. The decoder is skipped during pretraining
B. Spectrogram patches are smaller than image patches
C. Masked patches are filled with zeros, which are free to multiply
D. The encoder only processes the 20% of patches left visible; masked ones are dropped before it runs

*Answer:* D. The encoder only processes the 20% of patches left visible; masked ones are dropped before it runs. Masked patches are removed from the encoder's input, not zeroed, so attention runs over a fifth of the tokens. Only the lighter decoder sees the full-length sequence with mask tokens.

**Quiz:** You need an embedding for a task that classifies the pitch contour of whistled melodies. Which choice follows the HEAR findings?
A. The model with the highest fine-tuned AudioSet mAP, since it is the strongest
B. A speech SSL model, since whistling is produced by the mouth
C. Shortlist an embedding trained for pitch (such as CREPE) plus a general tagger, and compare them with a frozen probe on your data
D. Average the embeddings of every available model

*Answer:* C. Shortlist an embedding trained for pitch (such as CREPE) plus a general tagger, and compare them with a frozen probe on your data. HEAR's pitch tasks were won by models including CREPE embeddings, while AudioSet taggers, trained to tell semantic classes apart, captured pitch only partly. Shortlisting by domain and measuring with a probe is cheaper and more reliable than trusting one leaderboard.

## Lesson 10: Lab: frozen probes, event times and new recording conditions

Lesson 8's tagger scored well on test clips made exactly like its training clips. Real use asks three harder questions, measured here with the same models and data (one seed each, synthetic audio):

1. Do its embeddings help on a **new task** with few labels?
2. Can a tagger trained only on clip labels say **when** events happen (lesson 5)?
3. What happens when the audio is **recorded differently**?

The new task has three sound types the tagger never saw: a **siren** (slow up-and-down frequency sweep), **drips** (short decaying pings) and a square-wave **buzz**. Each 2 s clip holds one of them at 0 to 10 dB SNR plus one or two distractor events from lesson 8's six classes. There are 20 labeled training clips per class (and a 5-per-class subset) and 600 test clips; chance is 0.333.

```
mu = Xtr.mean((0, 2), keepdims=True); sd = Xtr.std((0, 2), keepdims=True)   # lesson 8 train set, per mel bin
norm = lambda X: torch.tensor((X - mu) / sd, dtype=torch.float32).unsqueeze(1)
frozen = TinyCNN(); frozen.load_state_dict(torch.load("ckpt_att_bal_mix.pt")); frozen.eval()
with torch.no_grad():                                   # 64-d clip embedding:
    E_tr = frozen.features(norm(X_tr)).mean(2).numpy()  # frame vectors averaged over time
    E_te = frozen.features(norm(X_te)).mean(2).numpy()

def probe(F_tr, y_tr, F_te, y_te):                      # the same linear probe for every feature
    sc = StandardScaler().fit(F_tr)
    clf = LogisticRegression(max_iter=5000).fit(sc.transform(F_tr), y_tr)
    return (clf.predict(sc.transform(F_te)) == y_te).mean()

print("MFCC stats  ", probe(mfcc_stats(X_tr), y_tr, mfcc_stats(X_te), y_te))
print("frozen CNN  ", probe(E_tr, y_tr, E_te, y_te))
# baseline 3: the same TinyCNN trained from scratch on the 15 or 60 clips (60 epochs, Adam)
```
*Three feature sets, one linear probe. The frozen embedding comes from lesson 8's balanced attention CNN trained with mixup; its weights are never updated here.*

**Predict:** Rank the three approaches (MFCC statistics, frozen CNN embedding with a linear probe, CNN from scratch) at 5 and at 20 labeled clips per class.

*Answer:* Measured test accuracy:

```
5 per class   MFCC 0.632  frozen 0.598  scratch 0.495
20 per class  MFCC 0.652  frozen 0.740  scratch 0.727
```

At 20 clips per class the frozen probe is best (0.740), with the scratch CNN close behind (0.727). At 5 per class the MFCC statistics win (0.632 against 0.598), and the scratch CNN, with about 23,700 weights and 15 clips, trails both (0.495, against 0.333 for chance). Our embedding was learned from six synthetic classes by a 24,300-parameter model, so it knows little about sirens; transfer is only as broad as the pretraining. Lesson 2's PANNs embedding, which beat training from scratch on ESC-50, was learned from about 2 million varied clips.

**Animation: New 3-class task: test accuracy by features and label budget**
1. With 5 labeled clips per class, the simplest features win and the scratch CNN is last (0.495 against a chance level of 0.333). One seed: a few clips can swing these numbers.
2. With 20 per class, the frozen embedding passes MFCCs and the scratch CNN catches up. Which features win can change with the label budget (here one draw of training clips), so measure at the budget you will have.

Lesson 2 warned that splitting **patches** at random leaks near-copies of test audio into training. Here is the size of that leak on the new task's 600 test clips: cut each clip into 6 overlapping 0.5 s patches (hop 0.25 s), describe each patch by its log-mel mean and standard deviation per bin, and classify with a 1-nearest-neighbour rule, which simply copies the label of the closest training patch.

- Random 80/20 split of the 3,600 patches: accuracy **0.838**.
- 80/20 split by clip, so all patches of a clip are on one side: **0.619**.

The gap of 0.22 comes from leakage: with a random split, almost every test patch has patches of its own clip, some overlapping it, in the training set. ESC-50's folds exist to stop this across clips cut from one source recording too.

Next, event times. The frame outputs of lesson 8's CNNs were never trained on onsets, only through the pooled clip score. Turn them into events (threshold 0.5, an optional median filter of 5 frames, which is 200 ms) and score them on the 600 test clips with lesson 5's collar rule: 200 ms on onsets and the larger of 200 ms and 20% of the event length on offsets. Our scorer matches greedily, while `sed_eval` finds an optimal matching by default, so its numbers could differ slightly.

Attention pooling, no filter: F1 **0.315** (582 hits, 2293 false positives). With the median filter: **0.597**, false positives down to 595. Frame scores that flicker around the threshold produce many fragments, and each fragment is a false positive.

**Animation: Event F1 from weakly trained frame outputs (test, collar 200 ms)**
1. Threshold 0.5, no smoothing. All four models land between 0.30 and 0.38: fragments and blips dominate.
2. Median filter of 5 frames: attention models reach about 0.60. The max-pooled model finds only 324 of 821 events: max pooling rewards one high frame, so its frame scores need not cover the whole event.

Last, new recording conditions. The **shift** split uses the same six classes and generator, but a darker background (noise falling as $1/f^{1.6}$ to $1/f^{2}$ instead of white to pink), 50 or 60 Hz mains hum with three harmonics, and **reverberation**: each clip's events are convolved with a synthetic room impulse response, a direct path plus exponentially decaying noise with a reverberation time (time to decay by 60 dB) of 0.3 to 0.7 s. Class frequencies are close to the test split's, so AP values are comparable. No model ever saw these conditions.

**Animation: Test versus shifted conditions: mAP (one seed each)**
1. Same-conditions test mAP. Balanced sampling and augmentation push the CNN close to 1.
2. Shifted conditions. Every model drops. Balancing's in-domain gain disappears (0.712 plain, 0.706 balanced); the two mixup runs keep the most (0.795 and 0.787, too close to separate with one seed).

Per class, the mixup model shows where the damage is: warble falls from 0.947 to 0.192 and noise bursts from 0.993 to 0.730, while harmonic stacks hold at 0.996. A plausible reading, not tested further here: reverberation smears the vibrato that defines warble, and the new background changes the spectral shape a noise burst is judged against. Event detection suffers too: filtered event F1 drops from 0.597 to 0.168 without mixup (0.600 to 0.271 with it).

Real deployments meet this constantly: a different microphone, room or device. DCASE's [acoustic scene task](https://dcase.community/challenge2024/task-data-efficient-low-complexity-acoustic-scene-classification) builds recording-device mismatch into its test set for that reason. Detecting abnormal machine sounds with no labeled faults is a different problem, run by DCASE as its own [anomalous sound detection task](https://dcase.community/challenge2024/task-first-shot-unsupervised-anomalous-sound-detection-for-machine-condition-monitoring); the anomaly-detection course covers such detectors and how to evaluate them.

> **key:** A test set drawn from the training distribution measures memory of that distribution. Hold out data from the conditions you will deploy in (other rooms, devices, noise), split by recording, and report per-class AP there. In this lab, balanced sampling's large in-domain gain (0.843 to 0.972) vanished under the shift (0.712 against 0.706).

> **warn:** One seed, synthetic audio, six classes, one kind of shift. The direction of an effect here (the mixup runs holding up better under a shift that changed background, hum and reverberation together) is a reason to run the same check on your own recordings, not a result to quote.

**Quiz:** Two taggers: A scores test mAP 0.97 and 0.71 on audio from a new building; B scores 0.95 and 0.79. Your product will run in many buildings you have not recorded. Which evidence should drive the choice?
A. A, because its test mAP is higher
B. Neither, because mAP cannot be compared across splits
C. Average the two numbers for each model and pick the higher
D. B, because the held-out building is closer to deployment than the same-distribution test set

*Answer:* D. B, because the held-out building is closer to deployment than the same-distribution test set. Same-distribution test mAP rewards fitting the training conditions. The new-building split is a proxy for deployment, so B's 0.79 is the more relevant number. Better still, evaluate on several held-out buildings to see the spread.

**Quiz:** Your weakly trained detector's frame scores give event F1 0.31 at threshold 0.5, with several false positives for every hit. Which change is most likely to help first, without retraining?
A. Lower the threshold to 0.3
B. Apply a median filter (or hysteresis) sized to the shortest events before merging frames into events
C. Switch the metric from collar F1 to mAP
D. Average the frame scores over the whole clip

*Answer:* B. Apply a median filter (or hysteresis) sized to the shortest events before merging frames into events. Many false positives at a fixed threshold usually mean fragments: flickering scores split one event into several and add blips. Smoothing fixes that directly; in this lab a 5-frame median filter raised F1 from about 0.31 to about 0.60. Lowering the threshold would add even more fragments, and averaging over the clip discards the timing altogether.

## Lesson 11: Zero-shot classification with CLAP audio and text embeddings

Every model so far has a fixed label list. Adding a class (say, "leaf blower") needs labeled clips and retraining. **CLAP**, Contrastive Language-Audio Pretraining (Elizalde et al. 2022), removes that limit by putting audio and text in the **same embedding space**.

CLAP has two encoders, a CNN14 audio encoder (from PANNs) and a BERT text encoder (Bidirectional Encoder Representations from Transformers, a Google Transformer pretrained by filling in hidden words), each followed by a learned projection (a linear layer) to a shared 1024-d space. It was trained on about 128k audio-caption pairs with a contrastive loss: in a batch of $N$ pairs, the similarity matrix should be high on the $N$ matching pairs and low elsewhere. This is the same contrastive idea from the representation learning prerequisite, applied across two modalities.

**Zero-shot classification** (sorting into classes the model has zero labeled examples of), as the CLAP paper describes it:

1. Turn each class label into a sentence, for example "This is a sound of dog barking", and embed it with the text encoder.
2. Embed the audio clip with the audio encoder.
3. Compute the **cosine similarity** between the audio vector and each text vector.
4. Turn the similarities into probabilities with softmax (single-label tasks) or sigmoid (multi-label tasks).

No audio labels for these classes are ever used. CLAP reported 82.6% zero-shot accuracy on ESC-50.

**Animation: CLAP zero-shot: one audio vector, one text vector per label**
1. The audio encoder and its projection map the clip to one vector in the shared space.
2. Each candidate label is wrapped in a prompt sentence and embedded by the text encoder. The label list is chosen at test time.
3. Cosine similarity between the audio vector and each text vector gives one logit (the raw score fed to softmax or sigmoid) per label; the highest wins.

Here is the arithmetic with **illustrative 4-d toy vectors** (real CLAP vectors have 1024 dimensions and come from the trained encoders). Audio $a = (0.8, 0.1, 0.5, 0.2)$. Text vectors: dog barking $(0.7, 0.2, 0.6, 0.1)$, rain $(0.1, 0.9, 0.2, 0.3)$, car horn $(0.3, 0.1, 0.1, 0.9)$. The softmax below multiplies each score by a scale $s$, the inverse of a temperature $T$: dividing scores by a small temperature spreads them apart and sharpens the probabilities.

$$
\cos(a, b) = \frac{a \cdot b}{\lVert a \rVert \, \lVert b \rVert}, \qquad p_j = \frac{e^{s \cos(a, t_j)}}{\sum_i e^{s \cos(a, t_i)}}
$$
*Cosine similarity is the dot product divided by both lengths, so it keeps only direction. Each label's probability is e to the s times its cosine, over the same summed across all labels: a softmax with scale s. CLAP learns this temperature during training.*

**Predict:** The cosine similarities come out as 0.978 (dog barking), 0.349 (rain) and 0.516 (car horn). If you apply a plain softmax (scale 1), will the dog get a confident probability like 0.9?

*Answer:* No: only **0.462**. Cosines live in [-1, 1], so with scale 1 the logits differ by at most about 0.6 and the softmax stays flat (0.462, 0.246, 0.291). That is why contrastive models multiply similarities by a learned inverse temperature. With an illustrative scale of 10 the same cosines give 0.988, 0.002, 0.010. The ranking never changes, only the confidence.

**Animation: Toy zero-shot scores for three labels (illustrative vectors)**
1. Cosine similarity of the toy audio vector with each prompt vector. Dog barking is closest.
2. Softmax with scale 1: the right answer wins but the distribution is nearly flat, because cosine values are bounded.
3. Softmax with scale 10 (illustrative): the same ranking, now confident. For multi-label tasks CLAP uses a sigmoid per label instead of a softmax.

> **tip:** Prompt wording matters. On ESC-50, CLAP's zero-shot accuracy ranged from 0.786 with "i can hear [class label]" to 0.826 with "this is a sound of [class label]". The paper attributes this to training captions being sentences while dataset labels are one or two words.

**LAION-CLAP** (Wu, Chen et al. 2022, from LAION, the Large-scale Artificial Intelligence Open Network, an open research nonprofit) scaled the idea up: it released LAION-Audio-630K (633,526 audio-text pairs), added feature fusion so the encoder handles variable-length audio, and used keyword-to-caption augmentation to turn bare labels into sentences. It reports state-of-the-art zero-shot classification and text-to-audio retrieval at the time of publication.

The same shared space also gives **text-to-audio retrieval**: embed a typed query ("a dog barks while traffic passes"), rank a collection of clips by cosine similarity, and return the top ones. It is scored with **recall at K** (R@K): the fraction of queries whose matching clip appears among the top K results. Evaluation sets such as AudioCaps and Clotho pair each clip with human-written captions. The contrastive loss and retrieval metrics are treated in depth in the CLIP and image embeddings course, and zero-shot classification in general (label descriptions, thresholds, calibration) in the zero-shot classification course; the arithmetic is the same for audio.

**Animation: Toy retrieval: 4 text queries x 4 clips (cosine similarity)**
1. Illustrative similarities. Query i's correct clip is clip i, on the diagonal. Each query ranks the 4 clips by its row.
2. Queries 1 and 3 rank their own clip first (0.62 and 0.58). Query 2 prefers clip 3 (0.48 over 0.41) and query 4 prefers clip 1 (0.30 over 0.27). So R@1 = 2/4 = 0.5.
3. Both misses still put the right clip second, so R@2 = 4/4 = 1.0. R@K never falls as K grows; reporting R@1, R@5 and R@10 shows how far down the right answer tends to sit.

Real numbers are much lower than the toy. LAION-CLAP's HTSAT-RoBERTa model (an HTS-AT audio transformer with a RoBERTa text encoder, a retrained BERT) trained on AudioCaps and Clotho reports text-to-audio R@1 of 36.7% and R@10 of 83.2% on AudioCaps, and 12.0% and 43.9% on the harder Clotho set. Adding LAION-Audio-630K and feature fusion raised Clotho R@1 to 17.2%.

> **key:** Choosing an approach: use a pretrained tagger's scores directly when AudioSet classes cover your needs; train a small head on frozen embeddings when you have a few hundred labeled clips; fine-tune when you have more data and compute; use CLAP-style zero-shot when labels change often or you have no labeled audio, and expect lower accuracy than a supervised head on the same classes.

**Quiz:** A wildlife app must add new insect sound categories every week, and no labeled recordings exist for them yet. Which approach fits first?
A. Retrain a PANNs head each week, waiting until 40 labeled clips per class are collected
B. Use YAMNet's 521 outputs and map each new insect to the nearest AudioSet class name
C. Fine-tune AST on AudioSet again
D. CLAP-style zero-shot: write a prompt per new category and compare text and audio embeddings

*Answer:* D. CLAP-style zero-shot: write a prompt per new category and compare text and audio embeddings. Zero-shot needs only text for each new class, so categories can change at test time. Once labeled clips accumulate, a trained head on embeddings will usually be more accurate and can replace or complement it.

**Quiz:** A clip may contain several of your 20 zero-shot classes at once. How should CLAP similarities become per-class decisions?
A. Softmax across the 20 classes and keep only the top one
B. Apply a sigmoid per class (with a tuned threshold), as the CLAP paper does for multi-label tasks
C. Use the raw cosine and keep everything above 0
D. Average all 20 similarities and compare each to the mean

*Answer:* B. Apply a sigmoid per class (with a tuned threshold), as the CLAP paper does for multi-label tasks. Softmax forces classes to compete, which suits single-label tasks only. For multi-label data CLAP uses sigmoid per class. Raw cosine above 0 is not a calibrated decision rule.

**Quiz:** A text-to-audio search system has R@1 = 0.30 and R@10 = 0.80 on a test set. What does this say?
A. 30% of returned clips are relevant
B. For 30% of queries the matching clip is ranked first, and for 80% it is somewhere in the top 10
C. The system retrieves 10 clips for 80% of queries
D. Raising K to 10 made the embeddings better

*Answer:* B. For 30% of queries the matching clip is ranked first, and for 80% it is somewhere in the top 10. Recall at K is computed per query: does the matching clip appear among the first K results? It is not precision, and a larger K only changes how strictly a hit is counted, not the model.

## Sources

- [Gemmeke et al., Audio Set: An ontology and human-labeled dataset for audio events (ICASSP 2017)](https://research.google.com/pubs/archive/45857.pdf)
- [AudioSet dataset page (Google Research)](https://research.google.com/audioset/)
- [Hershey et al., CNN Architectures for Large-Scale Audio Classification (arXiv 1609.09430)](https://arxiv.org/abs/1609.09430)
- [YAMNet README and source (tensorflow/models)](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet)
- [VGGish README (tensorflow/models)](https://github.com/tensorflow/models/tree/master/research/audioset/vggish)
- [TensorFlow tutorial: Transfer learning with YAMNet for environmental sound classification](https://www.tensorflow.org/tutorials/audio/transfer_learning_audio)
- [Kong et al., PANNs: Large-Scale Pretrained Audio Neural Networks (arXiv 1912.10211)](https://arxiv.org/abs/1912.10211)
- [Gong et al., AST: Audio Spectrogram Transformer (arXiv 2104.01778)](https://arxiv.org/abs/2104.01778)
- [Park et al., SpecAugment (arXiv 1904.08779)](https://arxiv.org/abs/1904.08779)
- [Elizalde et al., CLAP: Learning Audio Concepts From Natural Language Supervision (arXiv 2206.04769)](https://arxiv.org/abs/2206.04769)
- [Wu, Chen et al., Large-scale Contrastive Language-Audio Pretraining (LAION-CLAP, arXiv 2211.06687)](https://arxiv.org/abs/2211.06687)
- [Piczak, ESC-50: Dataset for Environmental Sound Classification](https://github.com/karolpiczak/ESC-50)
- [Hershey et al., The Benefit of Temporally-Strong Labels in Audio Event Classification (arXiv 2105.07031)](https://arxiv.org/abs/2105.07031)
- [Bilen et al., A Framework for the Robust Evaluation of Sound Event Detection (PSDS, arXiv 1910.08440)](https://arxiv.org/abs/1910.08440)
- [DCASE 2024 Task 4: Sound event detection with heterogeneous training data and missing labels](https://dcase.community/challenge2024/task-sound-event-detection-with-heterogeneous-training-dataset-and-potentially-missing-labels)
- [DESED_task DCASE 2024 baseline configuration (median filter widths, mixup)](https://github.com/DCASE-REPO/DESED_task/blob/master/recipes/dcase2024_task4_baseline/confs/pretrained.yaml)
- [Kong et al., Audio Set Classification with Attention Model: A Probabilistic Perspective (arXiv 1711.00927)](https://arxiv.org/abs/1711.00927)
- [Vaswani et al., Attention Is All You Need (arXiv 1706.03762)](https://arxiv.org/abs/1706.03762)
- [Gong, Chung and Glass, PSLA: Improving Audio Tagging with Pretraining, Sampling, Labeling, and Aggregation (arXiv 2102.01243)](https://arxiv.org/abs/2102.01243)
- [Zhang et al., mixup: Beyond Empirical Risk Minimization (arXiv 1710.09412)](https://arxiv.org/abs/1710.09412)
- [Schmid, Koutini and Widmer, Efficient Large-Scale Audio Tagging via Transformer-to-CNN Knowledge Distillation (arXiv 2211.04772)](https://arxiv.org/abs/2211.04772)
- [Huang et al., Masked Autoencoders that Listen (Audio-MAE, arXiv 2207.06405)](https://arxiv.org/abs/2207.06405)
- [Chen et al., BEATs: Audio Pre-Training with Acoustic Tokenizers (arXiv 2212.09058)](https://arxiv.org/abs/2212.09058)
- [Turian et al., HEAR: Holistic Evaluation of Audio Representations (arXiv 2203.03022)](https://arxiv.org/abs/2203.03022)
