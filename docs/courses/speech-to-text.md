# Speech-to-text: features, CTC, transducers, Whisper and WER

How speech becomes log-mel features, how CTC, transducers and Whisper turn them into text, how beam search and language models decode, how WER is measured fairly, and how to align, chunk and speed up real transcription.

Applied AI · Core · 10 lessons · about 165 minutes · https://devdump.katkode.com/courses/speech-to-text

Why it matters: Whisper is a transformer over spectrogram features.

Prerequisites: [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md), [Signal processing basics: sampling, the FFT and filters](https://devdump.katkode.com/courses/signal-processing-basics.md)

## What you will learn

- Compute frame counts and Whisper's log-mel features (80 or 128 bins) from a waveform
- Explain how Whisper maps 30 s of audio to 1500 encoder positions and expresses tasks as tokens
- Fill a CTC forward table by hand and decode CTC output with prefix beam search and LM shallow fusion
- Compare wav2vec 2.0, HuBERT, RNN-T and Conformer models and say when each fits
- Compute pooled WER from alignments and explain how a normalizer changes it
- Diagnose long-form drift, streaming latency and hallucination on silence, and pick mitigations
- Explain word timestamps via cross-attention DTW and CTC forced alignment, and assign speakers by overlap
- Run, measure and fairly compare a Whisper checkpoint, and choose distillation, runtimes or fine-tuning

## Lesson 1: From 16,000 samples a second to a log-mel spectrogram

A microphone signal for speech recognition is usually stored at 16 kHz: 16,000 numbers per second, so a 10 second voice note is 160,000 numbers. The same word spoken louder, faster or by a different voice gives a completely different list of samples, and a tiny time shift changes every value.

What stays stable is *which frequencies carry energy* and how that pattern moves over time. From the signal processing prerequisite you know the DFT turns a block of samples into a spectrum (its lesson 5 builds the short-time version used here). Speech recognizers apply it to many short, overlapping blocks and stack the results into a picture of frequency over time: a spectrogram.

The standard recipe, used by Whisper (OpenAI's openly released speech recognition model, the subject of lesson 2), cuts the audio into **frames**:

- **Window**: 25 ms of audio, which is 400 samples at 16 kHz.
- **Hop** (also called stride): the next frame starts 10 ms (160 samples) later, so neighbouring frames overlap by 15 ms.
- Each frame is multiplied by a Hann window (to reduce spectral leakage) and sent through an FFT of size 400, giving 201 frequency bins spaced 16000 / 400 = 40 Hz apart.

The squared magnitude of each bin is the frame's power spectrum. One frame becomes one column of the spectrogram.

Why 201 bins: a DFT of 400 samples has 400 outputs, but for a real-valued signal the upper half mirrors the lower half, so only bins 0 to 200 carry new information. They run from 0 Hz up to 8000 Hz, half the sample rate (the Nyquist frequency from the prerequisite), in 40 Hz steps.

**Animation: 25 ms windows sliding by 10 ms hops**
1. Frame 0 covers 0 to 25 ms of audio: 400 samples at 16 kHz.
2. Frame 1 starts one hop (10 ms) later. The two frames share 15 ms of audio, so a sound that straddles a frame edge is still seen whole by some frame.
3. Every 10 ms a new frame starts. The frame rate is set by the hop, not the window: 100 frames per second.
4. Doubling the window to 50 ms would make each frame longer (finer frequency resolution, blurrier timing) but frames would still start every 10 ms.

**Predict:** How many frames do you get from exactly 1 s of 16 kHz audio with a 25 ms window and a 10 ms hop?

*Answer:* It depends on padding, and the difference matters when you line up shapes.

- **No padding**: the last frame must fit inside the signal, so $1 + \lfloor (16000 - 400)/160 \rfloor = 1 + 97 = 98$ frames.
- **Centered** (librosa, the standard Python audio library, and `torch.stft` with `center=True` pad 200 samples on each side so frame $t$ is centered at $t \times 160$): $1 + \lfloor 16000/160 \rfloor = 101$ frames.

Whisper uses the centered STFT (short-time Fourier transform: the windowed DFT applied frame after frame, as above) and then drops the last frame (`stft[..., :-1]` in its code), so it gets exactly 100 frames per second and **3000 frames for 30 s**.

$$
T_{\text{no pad}} = 1 + \left\lfloor \frac{N - W}{H} \right\rfloor \qquad T_{\text{centered}} = 1 + \left\lfloor \frac{N}{H} \right\rfloor
$$
*N samples, window W samples, hop H samples. For N = 16000, W = 400, H = 160 these give 98 and 101.*

The FFT bins are evenly spaced in Hz, but human pitch perception is not: the step from 100 Hz to 200 Hz sounds much bigger than the step from 7,000 Hz to 7,100 Hz. The **mel scale** (named after *melody*; Stevens, Volkmann and Newman built it in 1937 from listeners' judgments of pitch) warps frequency so equal mel steps are closer to equal perceived steps. Two versions are in common use:

- **HTK** (named after the Hidden Markov Model Toolkit, a classic speech recognition package): $m = 2595 \log_{10}(1 + f/700)$.
- **Slaney** (from Malcolm Slaney's Auditory Toolbox; librosa's default): linear below 1000 Hz ($m = 3f/200$, so 1000 Hz is 15 mel), logarithmic above ($m = 15 + 27 \ln(f/1000) / \ln 6.4$).

Where the constants come from. In HTK, 700 Hz is the bend: far below it, $\log_{10}(1 + f/700)$ grows almost in proportion to f; far above it, almost like $\log_{10} f$. The 2595 is chosen so that 1000 Hz lands on 1000 mel: $\log_{10}(1 + 1000/700) = \log_{10} 2.4286 \approx 0.3854$, and $2595 \times 0.3854 \approx 1000$. In Slaney, each mel below 1000 Hz is $200/3 \approx 66.7$ Hz wide; above 1000 Hz, every 27 mel multiply the frequency by 6.4, so one mel is a step of $6.4^{1/27} \approx 1.071$, about 7% higher.

For 0, 1000, 4000 and 8000 Hz, HTK gives 0, 1000, 2146 and 2840 mel. Slaney gives 0, 15, 35.16 and 45.25 mel. The units differ, but the shape is similar.

**Animation: How the mel scale squeezes high frequencies**
1. On a linear axis, 0 to 1000 Hz is only 12.5% of the range up to 8 kHz.
2. On the HTK mel scale the same 0 to 1000 Hz takes 35% of the range, and half the mel axis is spent below about 1768 Hz.
3. Slaney's version is exactly linear up to 1000 Hz (33% of its range) and logarithmic above. 4 to 8 kHz gets only 22% of the axis, versus 50% on a linear axis.

A **mel filterbank** turns the 201 FFT bins into a few dozen bands. It places triangle-shaped filters at centers evenly spaced on the mel axis, and each band's value is a weighted sum of the power in the bins under its triangle. Whisper uses 80 bands from 0 to 8000 Hz built by `librosa.filters.mel(sr=16000, n_fft=400, n_mels=80)` (Slaney scale). With that scale, 26 of the 80 band centers sit below 1000 Hz. The lowest band is about 75 Hz wide and the highest about 590 Hz wide.

Finally the power is put on a log scale, because loudness perception and the dynamic range of speech are closer to logarithmic. Whisper's code takes log10, clips everything more than 8 below the loudest value, then rescales. A decibel (dB) is 10 times the log10 of a power ratio, so 8 in log10 is 80 dB, a power ratio of 100 million.

Whisper large-v3, and large-v3-turbo built from it, use **128 mel bins** instead of 80 (the model card says so, and `mel_filters` in whisper/audio.py accepts only `n_mels` 80 or 128, with the model's `dims.n_mels` choosing). For those checkpoints the input is a 128 x 3000 matrix; everything else in this lesson is unchanged.

The *Audio embeddings and classification* course (lesson 1) builds a different front end, YAMNet's: an HTK-style mel formula, 64 bands from 125 to 7500 Hz and 0.96 s patches. Here we only need Whisper's exact settings, because a model only works on features computed the way it was trained.

```
import numpy as np

def to_mel(f):                     # Slaney: linear to 1 kHz, then log
    f = np.asarray(f, float)
    return np.where(f < 1000, 3 * f / 200,
                    15 + 27 * np.log(np.maximum(f, 1e-9) / 1000) / np.log(6.4))

def to_hz(m):
    return np.where(m < 15, 200 * m / 3, 1000 * np.exp((m - 15) * np.log(6.4) / 27))

def mel_filters(n_mels, sr=16000, n_fft=400):
    f = np.linspace(0, sr / 2, n_fft // 2 + 1)            # 201 bin centres
    edges = to_hz(np.linspace(0, to_mel(sr / 2), n_mels + 2))
    lo, c, hi = edges[:-2, None], edges[1:-1, None], edges[2:, None]
    tri = np.maximum(0, np.minimum((f - lo) / (c - lo), (hi - f) / (hi - c)))
    return tri * 2 / (hi - lo)                            # Slaney area norm

def log_mel(audio, n_mels=128):
    a = np.pad(audio, (0, 480000 - len(audio)))           # pad to 30 s
    a = np.pad(a, 200, mode="reflect")                    # centred frames
    win = 0.5 - 0.5 * np.cos(2 * np.pi * np.arange(400) / 400)
    frames = np.lib.stride_tricks.sliding_window_view(a, 400)[::160]
    power = np.abs(np.fft.rfft(frames * win, axis=1)) ** 2   # 3001 x 201
    lg = np.log10(np.maximum(mel_filters(n_mels) @ power[:-1].T, 1e-10))
    return (np.maximum(lg, lg.max() - 8) + 4) / 4            # 128 x 3000

# On a 2.7 s clip padded to 30 s:
# log_mel(audio).shape: (128, 3000)
# max abs difference vs transformers WhisperFeatureExtractor(feature_size=128): 9.6e-06
# with n_mels=80 vs feature_size=80: 1.0e-05
```
*Whisper's front end from scratch in NumPy: 400-sample periodic Hann window, hop 160, centred (reflect-padded) frames, Slaney mel filters, log10, clip at max minus 8, then (x + 4) / 4. Checked once against the transformers implementation; the differences are float32 rounding.*

$$
X = \frac{\max\big(\log_{10}\max(P, 10^{-10}),\ \max(\log_{10} P) - 8\big) + 4}{4}
$$
*Whisper's log-mel normalization, from log_mel_spectrogram in whisper/audio.py. In words: take log10 of the mel-band power P (floored at 10 to the minus 10), raise anything more than 8 below the maximum up to the maximum minus 8, then add 4 and divide by 4, so values land roughly in [-1, 1].*

**Animation: A toy log-mel spectrogram: silence, a low tone, a high tone**
1. Simplified: 8 mel bands instead of 80, every 5th frame shown (labels are frame times in ms). 0 to 200 ms is near-silence, 200 to 400 ms is 300 Hz plus 600 Hz, then a 2500 Hz tone.
2. The low tones light the 335 Hz and 670 Hz bands. Columns 200 to 350 ms carry the same pattern, which is what makes the representation stable for a held sound.
3. After 400 ms the energy jumps to the bands centered at 2008 Hz and 2836 Hz, the two triangles that overlap 2500 Hz.
4. Frames centered at 200 ms and 400 ms straddle a change, so their 25 ms windows mix both sounds and the sharp edges smear energy across many bands.

> **key:** A log-mel spectrogram is 80 numbers every 10 ms (128 for large-v3 and its turbo variant). Whisper's 30 second input is therefore an 80 x 3000 (or 128 x 3000) matrix: the model never sees raw samples.

> **warn:** Mel settings are not interchangeable. librosa defaults to the Slaney scale, while `torchaudio.transforms.MelSpectrogram` defaults to `mel_scale='htk'` and `n_mels=128`. Features computed with different settings than a model was trained on look like a different microphone to the model.

**Quiz:** Which single change halves the number of spectrogram frames per second?
A. Increase the window from 25 ms to 50 ms
B. Increase the hop from 10 ms to 20 ms
C. Reduce the mel bands from 80 to 40
D. Resample from 16 kHz to 8 kHz but keep a 25 ms window and 10 ms hop

*Answer:* B. Increase the hop from 10 ms to 20 ms. Frames per second is 1 / hop, so a 20 ms hop gives 50 frames per second. A longer window makes each frame cover more time but they still start every 10 ms. Fewer mel bands makes each column shorter, not the sequence. Resampling changes samples per frame, not frames per second.

**Quiz:** On the Slaney mel scale, which span covers more mel units: 0 to 1000 Hz or 4000 to 8000 Hz?
A. 0 to 1000 Hz (15 mel versus about 10.1 mel)
B. 4000 to 8000 Hz, because it is four times wider in Hz
C. They are equal, because the scale is logarithmic everywhere
D. It depends on the number of mel bands

*Answer:* A. 0 to 1000 Hz (15 mel versus about 10.1 mel). 0 to 1000 Hz is the linear part: 15 mel. 4000 to 8000 Hz is one doubling in the log region: 27 ln 2 / ln 6.4, about 10.1 mel. So the filterbank spends more bands on the lowest kilohertz, where vowels and pitch live, than on the top four kilohertz. The number of bands only decides how finely the axis is cut.

## Lesson 2: Whisper: a transformer over 30-second spectrogram windows

Before Whisper, the strongest English recognizers were trained on curated datasets such as LibriSpeech (about 1,000 hours of read English audiobooks). They reach very low error on that test set but degrade sharply on phone calls, meetings or accented speech. The Whisper paper (Radford et al., OpenAI, 2022) bet on **weak supervision at scale** instead, meaning training on labels that are plentiful but noisy because nobody checked them by hand: **680,000 hours** of audio paired with transcripts found on the internet, of which 117,000 hours cover 96 languages other than English and 125,000 hours are translation pairs from other languages into English.

The transcripts are noisy, so the team filtered heavily, for example removing transcripts that looked machine-generated by existing automatic speech recognition (ASR) systems, and then trained a standard model without dataset-specific fine-tuning.

The model is an off-the-shelf **encoder-decoder transformer** (the architecture from the attention prerequisite), chosen so results reflect data and scale rather than new architecture tricks:

1. Resample audio to 16 kHz and pad or trim it to 30 s (480,000 samples).
2. Compute the 80 x 3000 log-mel spectrogram (128 x 3000 for large-v3, lesson 1).
3. A **conv stem** (the first layers, which turn spectrogram frames into the transformer's input vectors): two 1D convolutions of width 3 with GELU, the second with stride 2. GELU (Gaussian error linear unit) multiplies each input x by the probability that a standard normal variable falls below x: a smooth version of ReLU.
4. Add sinusoidal position embeddings, then run the encoder blocks.
5. The decoder predicts text tokens (GPT-2 byte-level BPE: the byte-pair encoding from the attention prerequisite, run on the raw bytes of UTF-8 text so any string can be encoded; refit for the multilingual models) and reads the encoder output through cross-attention.

**Animation: Shapes flowing through Whisper**
1. Any input is padded or trimmed to exactly 30 s, so the encoder always sees the same shape.
2. The second convolution has stride 2, halving the time axis. Each encoder position now stands for 20 ms of audio.
3. The decoder is a language model conditioned on audio: each step attends to all 1500 encoder outputs and predicts the next token.

**Predict:** The encoder stem turns 3000 mel frames into how many positions, and what does one position represent in time?

*Answer:* Conv 1 has width 3, padding 1, stride 1, so it keeps 3000 positions. Conv 2 has stride 2: $\lfloor (3000 + 2 - 3)/2 \rfloor + 1 = 1500$ positions.

30 s / 1500 = **20 ms per position**. That is why the paper quantizes timestamps to 20 ms, "the native time resolution of Whisper models". It also makes encoder self-attention cheaper: its score matrix is $1500^2$ instead of $3000^2$, 4x fewer entries.

$$
L_{\text{out}} = \left\lfloor \frac{L_{\text{in}} + 2p - k}{s} \right\rfloor + 1
$$
*Convolution output length for kernel k, padding p, stride s. Whisper's code uses k = 3, p = 1 for both layers, and s = 1 then s = 2.*

One decoder handles many tasks because the **task is written in the prompt**. After `<|startoftranscript|>` the model predicts a language token (99 languages in the paper, 100 from large-v3), or `<|nospeech|>` if the window has no speech. Then comes `<|transcribe|>` or `<|translate|>` (translation is always into English), then either `<|notimestamps|>` or timestamp tokens.

Timestamps are tokens too: times relative to the window, quantized to 20 ms, with a start time before each caption segment and an end time after it. With some probability, training also puts the previous window's transcript before the prompt as context, and the loss on that context is masked: the model reads those tokens but is not trained to predict them.

**Animation: Whisper's decoder sequence for one window**
1. Simplified: words stand in for BPE tokens, and the times are illustrative. SOT is the start-of-transcript token, EOT the end token.
2. After the start token, the next two predictions fix language and task. At inference you can force them (for example language en, task transcribe) instead of letting the model guess.
3. Timestamp tokens bracket each segment: start 0.00 s, then the text, then the end time. These are what long-form transcription later uses to move the window.
4. Spanish audio with the translate task: the language token says es, but the text comes out in English. Same weights, different prompt.
5. A window with no speech: the target is the no-speech token right after start, followed by the end token.

**Animation: Whisper model family (paper Table 1)**
1. Parameters in millions: 39M to 1550M. Encoder and decoder have the same width and depth.
2. Transformer layers per stack: 4, 6, 12, 24, 32, with widths 384 to 1280. Bigger models are slower but more accurate.

Training used AdamW, batches of 256 thirty-second segments and $2^{20}$ (about a million) updates, only two to three passes over the data, with no data augmentation in the original models (the later Large V2 added SpecAugment and other regularization). AdamW is the Adam optimizer, which gives each weight its own step size from running averages of its gradient and squared gradient, with weight decay (shrinking every weight a little each step) applied separately from those averages. SpecAugment (Park et al., 2019) masks random bands of frequencies and stretches of time in the spectrogram, so the model cannot lean on any one region.

Weak labels leave fingerprints. Early models guessed **speaker names**, because many web transcripts include them even though the name is rarely inferable from 30 s of audio. The authors removed this by briefly fine-tuning on transcripts without speaker annotations. Keep this in mind for lesson 8: a decoder trained on web text will write what web text tends to contain.

> **key:** Whisper is an audio-conditioned language model. The encoder turns 30 s of log-mel into 1500 vectors; the decoder generates the transcript token by token, with language, task and timestamps expressed as tokens in the same sequence.

**Quiz:** You pass 12 s of audio to Whisper. What does the encoder process?
A. A 80 x 1200 spectrogram, 600 positions
B. A 80 x 3000 spectrogram, 1500 positions, with the last 18 s padded with zeros
C. Three 4 s chunks processed in parallel
D. The raw 192,000 samples directly

*Answer:* B. A 80 x 3000 spectrogram, 1500 positions, with the last 18 s padded with zeros. Whisper always feeds the encoder 30 s: the low-level API pads the audio to 480,000 samples, and `transcribe` pads each log-mel window to 3000 frames, so the shape is always 80 x 3000 and the stem always yields 1500 positions. The padded tail contains no speech, which matters later when we look at hallucinations.

**Quiz:** Whisper's timestamp tokens are quantized to the native resolution. A word starts at 1.234 s. What is the closest timestamp the model can emit?
A. 1.23 s
B. 1.234 s
C. 1.24 s
D. 1.30 s

*Answer:* C. 1.24 s. Each encoder position covers 20 ms (30 s / 1500), and timestamp tokens are on the same 20 ms grid: ..., 1.22, 1.24, ... The nearest grid point to 1.234 s is 1.24 s. Per-word times need extra machinery, the cross-attention alignment of lesson 9, and those land on the same 20 ms grid.

## Lesson 3: CTC: training without frame alignments, one table cell at a time

Whisper's decoder (lesson 2) writes text freely. An older and still widely used design attaches a classifier to **every encoder frame** instead. An encoder turns the input into one vector per short step: about 50 per second of audio here, one per image column in an OCR line reader. That raises an alignment problem: the word *hello* has 5 letters spread over many frames, and nobody labeled which frames belong to which letter.

Earlier neural systems needed pre-segmented training data (a label for every frame) plus post-processing to turn frame outputs into text. **Connectionist Temporal Classification** (CTC, Graves, Fernández, Gomez and Schmidhuber, at ICML, the International Conference on Machine Learning, in 2006) removes that need: the network outputs, at each frame, a probability for every label plus an extra **blank** label, and training sums over every alignment that spells the right answer.

CTC defines a many-to-one map $\mathcal{B}$ from a frame-level path to a label sequence: **first merge repeated labels, then remove blanks**. The paper's example: $\mathcal{B}(a{-}ab{-}) = \mathcal{B}({-}aa{-}{-}abb) = aab$, where $-$ is the blank.

Repeats let one letter last for several frames. Blanks let the model say nothing during silence or transitions, and they are the only way to emit the same letter twice in a row.

**Animation: CTC collapse: merge repeats, then drop blanks**
1. Per-frame best labels for 12 frames (_ is the blank). Most frames are blanks or repeats: CTC outputs tend to be short spikes separated by blanks.
2. Step 1 merges runs: hh becomes h, oo becomes o. The two l runs stay separate because a blank sits between them.
3. Step 2 removes blanks and yields hello. Many different paths collapse to the same text, and CTC training adds up all their probabilities.
4. Bug: with no blank between the l frames (lll), merging keeps one l and the output is helo. A double letter always needs a blank between its copies.

$$
p(\mathbf{l} \mid \mathbf{x}) = \sum_{\pi \in \mathcal{B}^{-1}(\mathbf{l})} \ \prod_{t=1}^{T} y^{t}_{\pi_t}
$$
*CTC likelihood (Graves et al. 2006): add up, over every frame path pi that collapses to the label sequence l, the product of the per-frame softmax probabilities y that the path's labels get, one per frame.*

Listing the paths is hopeless: their number grows exponentially with the number of frames. The **forward algorithm** (Graves et al. 2006, section 4.1) fills a table instead.

- **Rows** are the label sequence with a blank inserted before, between and after the labels. For *ab* that is - a - b -, $2|l| + 1 = 5$ rows, written $l'$.
- **Columns** are frames.
- **Cell** $\alpha_t(s)$ is the total probability of every partial path over frames 1 to t that ends on row s after visiting the rows above it in order.

Each cell needs at most three cells from the previous frame: **stay** on the same row, **advance** one row, or **skip** over a blank, which is allowed only when it lands on a label that differs from the label two rows up. The cost grows with frames times label length instead of exponentially.

$$
\alpha_t(s) = \Big(\alpha_{t-1}(s) + \alpha_{t-1}(s-1) + [\,l'_s \ne - \ \wedge\ l'_s \ne l'_{s-2}\,]\ \alpha_{t-1}(s-2)\Big)\, y^{t}_{l'_s}, \qquad p(\mathbf{l} \mid \mathbf{x}) = \alpha_T(|l'|) + \alpha_T(|l'| - 1)
$$
*Graves et al. 2006, eqs. 6 to 8 in one line. Start: alpha_1(1) is the blank's probability at frame 1, alpha_1(2) the first label's, all other rows 0. The bracket is 1 when the skip is allowed and 0 otherwise. A path may end on the last label or the trailing blank.*

A worked example with made-up numbers, small enough to check by hand. The alphabet is {-, a, b}, the target label is *ab*, and the network has produced 4 frames of softmax output. Each column of the first figure is one frame and sums to 1.

**Animation: Toy CTC output: 4 frames over {-, a, b}**
1. Invented softmax outputs for the label ab. Rows are symbols, columns are frames, and each column sums to 1.
2. Best path decoding takes the top symbol per frame: - a b b, which collapses to ab. Its path probability is 0.5 x 0.5 x 0.5 x 0.5 = 0.0625.

**Animation: Filling the forward table for ab, cell by cell**
1. Frame 1: a path can start on the leading blank (0.5) or on a (0.4). Every lower row is still 0, because it cannot be reached in one frame.
2. Row a at t2: stay on a (0.4) or advance from the blank above (0.5), times P(a at t2) = 0.5. (0.4 + 0.5) x 0.5 = 0.45.
3. Row b at t2 may skip the blank, because b differs from a two rows up: (0 + 0 + 0.4) x 0.2 = 0.08. Without the skip, b could not appear before frame 3.
4. Row b at t3 adds all three moves: stay on b (0.08), advance from the blank (0.12), skip from a (0.45). (0.08 + 0.12 + 0.45) x 0.5 = 0.325.
5. Frame 4 completes the table. Rows 1 to 3 hold paths that would need more frames to finish; only the last two rows count: 0.308 + 0.1396 = 0.4476 = p(ab).

```
import itertools
import numpy as np

sym = {"-": 0, "a": 1, "b": 2}
Y = np.array([[0.5, 0.4, 0.1],    # frame 1: P(-), P(a), P(b)
              [0.3, 0.5, 0.2],
              [0.3, 0.2, 0.5],
              [0.4, 0.1, 0.5]])
ext = "-a-b-"                      # blank-extended label "ab"
A = np.zeros((5, 4))
A[0, 0], A[1, 0] = Y[0, 0], Y[0, 1]          # start in - or in a
for t in range(1, 4):
    for s in range(5):
        v = A[s, t-1] + (A[s-1, t-1] if s >= 1 else 0)  # stay, advance
        if s >= 2 and ext[s] != "-" and ext[s] != ext[s-2]:
            v += A[s-2, t-1]                          # skip a blank
        A[s, t] = v * Y[t, sym[ext[s]]]
print(A.round(4))
print("forward:", round(A[4, 3] + A[3, 3], 4))

def collapse(path):
    out = [c for i, c in enumerate(path) if i == 0 or c != path[i-1]]
    return "".join(c for c in out if c != "-")

paths = [p for p in itertools.product("-ab", repeat=4) if collapse(p) == "ab"]
brute = sum(np.prod([Y[t, sym[c]] for t, c in enumerate(p)]) for p in paths)
print(len(paths), "paths, brute force:", round(brute, 4))

# Output:
# [[0.5    0.15   0.045  0.018 ]
#  [0.4    0.45   0.12   0.0165]
#  [0.     0.12   0.171  0.1164]
#  [0.     0.08   0.325  0.308 ]
#  [0.     0.     0.024  0.1396]]
# forward: 0.4476
# 15 paths, brute force: 0.4476
```
*The forward recursion and a brute-force check: enumerate all 3^4 = 81 frame paths, keep the 15 that collapse to ab, and add their probabilities. Both give 0.4476.*

**Predict:** Best path decoding read - a b b, a path with probability 0.0625. Why is p(ab) about seven times larger?

*Answer:* Because 15 different paths collapse to *ab*, for example - a b -, a a b b and a - b b, and CTC adds all of them: 0.4476 / 0.0625 is about 7.2. The best single path carries only a sliver of the label's probability.

Training maximizes the sum, not one path, so the network is free to put the a and b spikes anywhere that keeps them in order. That is exactly what makes alignment-free training possible, and also why decoding the single best path can miss the most probable text (lesson 4 builds such a case).

A **backward table** $\beta_t(s)$ is filled the same way from the last frame towards the first (Graves et al. 2006, eqs. 9 to 11). Multiplying the two tables picks out the paths that pass through row s at frame t, so for every frame $\sum_s \alpha_t(s)\beta_t(s) / y^t_{l'_s} = p(\mathbf{l} \mid \mathbf{x})$ (eq. 14); for this toy it gives 0.4476 at each of the 4 frames (checked numerically). The gradient for output $y^t_k$ is the sum of $\alpha_t(s)\beta_t(s)$ over the rows that carry k, divided by $(y^t_k)^2$ (eq. 15), which is how CTC training tells each frame how to change.

Real implementations rescale each column (or work in log space) because products of many probabilities underflow.

> **warn:** The skip rule is not optional detail. Allowing a skip between two identical labels (the two o's of *too*) would let - t o o - count as *too*, but it collapses to *to*. Forbidding that skip is the table's version of the rule from the collapse figure: a doubled letter needs a blank between its copies.

Two consequences follow. First, frame outputs are **conditionally independent** given the input: the model has no built-in way to make letter choices depend on earlier output letters, so CTC systems often add an external language model during decoding (lesson 4 shows how its scores are combined with CTC's). Second, each output is tied to a frame, so a CTC model can emit text as frames arrive whenever its encoder does not need much future audio.

The simplest decoder, **best path decoding**, takes the top label per frame and collapses it, exactly as in the figure. The paper notes this is not guaranteed to find the most probable label sequence, because that probability is spread over many paths.

**Quiz:** A CTC model must output the word too. Which frame path collapses to too?
A. t o o
B. t t o o o
C. t o _ o
D. _ t o o _

*Answer:* C. t o _ o. Merging repeats turns t o o, t t o o o and _ t o o _ into to (or _to_, then to). Only t o _ o keeps two separate o runs, because the blank breaks the run before merging. Removing the blank then gives too.

**Quiz:** In the forward table for the label *aa* (rows - a - a -), which move into the second a row is forbidden?
A. Staying on the second a row
B. Advancing from the blank between the two a rows
C. Skipping directly from the first a row over the blank
D. Starting at frame 1 on the leading blank

*Answer:* C. Skipping directly from the first a row over the blank. The skip is allowed only into a label that differs from the label two rows up. Here both are a, so a path must pass through the blank between them; otherwise a run a a would merge into one a when collapsed. Staying and advancing are always allowed, and starting on the leading blank is one of the two legal starts.

> **key:** Two families: CTC models (like wav2vec 2.0 fine-tuned with CTC, lesson 5) classify every frame and collapse the path, so output is tied to audio frames. Encoder-decoder models (like Whisper) generate text with a decoder that also acts as a language model, which buys punctuation and multitask prompts and brings language-model failure modes such as loops.

## Lesson 4: Decoding CTC: prefix beam search and a language model

Lesson 3 ended with best path decoding: take the top symbol per frame, then collapse. It is fast, but the probability of a piece of text is spread over many paths, and the single best path can collapse to the wrong text.

Here is a 3-frame toy over {-, a, b} where that happens. The top symbols are -, - and a, so best path decoding outputs *a*. Add up every path instead (the brute-force sum from lesson 3) and the ranking changes.

**Animation: Three frames where the best path is misleading**
1. Made-up softmax outputs. Each column is a frame and sums to 1.
2. Best path: - - a, path probability 0.5 x 0.4 x 0.75 = 0.15, collapsing to a.
3. But b is almost as likely as blank in frames 1 and 2. Paths such as b - a, b b a and - b a all collapse to ba, and together they outweigh everything else.

**Predict:** Summing over all 27 frame paths, which text is most probable: *a*, *ba* or *b*?

*Answer:* **ba**, with p = 0.4913, against 0.2846 for *a* and 0.1291 for *b* (exact sums over all 27 paths). Best path decoding outputs *a* because its one path (- - a, 0.15) is the single most likely path, while *ba*'s probability is split over several paths, none of which wins on its own. Graves et al. 2006 make the same point: best path decoding is not guaranteed to find the most probable labelling.

**Prefix beam search** (Hannun et al. 2014, Algorithm 1; the Distill article by Hannun 2017 explains it step by step) keeps a short list of candidate *prefixes*: collapsed text so far, not frame paths. Each prefix stores two numbers:

- $p_b$: the probability of all paths that produce this prefix and end in a blank,
- $p_{nb}$: the same for paths ending in the prefix's last symbol.

The split matters for repeats. Appending a to a prefix ending in a gives a new a only after a blank, so it uses $p_b$; without the blank it merges into the same a, so it uses $p_{nb}$. At every frame, each prefix is extended by every symbol, probabilities of identical prefixes are added, and only the top k (the **beam width**) survive.

$$
p_b(\ell) \mathrel{+}= y^t_{-}\,(p_b + p_{nb}), \qquad p_{nb}(\ell c) \mathrel{+}= y^t_c\,(p_b + p_{nb}) \ \ (c \ne \ell_{\text{end}}), \qquad p_{nb}(\ell c) \mathrel{+}= y^t_c\, p_b, \ \ p_{nb}(\ell) \mathrel{+}= y^t_c\, p_{nb} \ \ (c = \ell_{\text{end}})
$$
*The three cases at frame t for a prefix l with probabilities p_b and p_nb from frame t - 1: a blank keeps the prefix, a new symbol extends it, and a repeated symbol either extends it (after a blank) or merges.*

**Animation: Prefix beam search with beam width 2**
1. Frame 1: three candidates. The beam keeps the top 2, the empty prefix (0.5) and b (0.45); a (0.05) is pruned.
2. Frame 2: b gathers 0.5125 (paths ending in blank: 0.18; ending in b: 0.3325). Candidates a and ba are pruned, which is where this beam loses some probability.
3. Frame 3: a after b gives ba = 0.5125 x 0.75 = 0.3844, the winner. Best path decoding said a; the beam finds the more probable ba.

> **warn:** The beam's score is a lower bound. It gives *ba* 0.3844, but the exact sum is 0.4913, because paths through the pruned prefixes (a at frame 1, ba at frame 2) never come back. In this toy a beam of 4 recovers the exact value (0.4912 to rounding). Width 1 is not best path decoding either: it keeps only the empty prefix after frame 2 and also ends on *a*, at 0.15.

CTC's conditional independence means the acoustic model cannot know that *to bed* is a phrase and *to bad* is rare. A **language model** (LM) can: it assigns probabilities to word sequences, learned from text alone. An **n-gram** LM is the simplest: it estimates the probability of a word from the previous n - 1 words by counting a large text corpus, so a bigram model stores numbers like p(bed | to).

**Shallow fusion** multiplies the two models' scores during the beam search. Hannun et al. 2014 found a raw n-gram prior too constraining, so they down-weight it with an exponent $\alpha$ and add a **word insertion bonus** set by $\beta$ (their eq. 8 multiplies by $|W|^\beta$; Baidu's Deep Speech (late 2014) and Deep Speech 2 (eq. 12) add $\beta$ once per word instead, the form most decoders use and the one below). The LM term is applied when a prefix appends a space, that is, when a word is complete.

$$
\text{score}(W) = \ln p_{\text{ctc}}(W \mid X) + \alpha \ln p_{\text{lm}}(W) + \beta\, |W|
$$
*Deep Speech and Deep Speech 2 (Amodei et al. 2016, eq. 12) state this form, used by most decoders: beta is added once per word. Hannun et al. 2014 eq. 8 and Distill write p_net(W; X) p_lm(W)^alpha |W|^beta, whose log has beta ln|W|; both reward extra words. alpha and beta are tuned on held-out data.*

A toy where the LM fixes an acoustic confusion. The speaker said *to bed*; the vowel frame is ambiguous, with a at 0.5 and e at 0.4. The alphabet is {-, t, o, |, b, e, a, d}, where | marks the end of a word (torchaudio's wav2vec 2.0 ASR bundles, lesson 5's model, use the same convention). The made-up bigram LM has p(to | start) = 0.1, p(bed | to) = 0.05, p(bad | to) = 0.005, and 0.0001 for any other word.

**Animation: Toy posteriors for to bed with an a or e confusion**
1. Eight invented frames. Each column sums to 1; most symbols are 0 in most frames to keep the search small.
2. The vowel frames: a scores 0.5 and 0.2, e scores 0.4 and 0.1. Acoustically, bad is ahead.
3. Beam search with no LM (alpha = 0) ends with to bad at 0.170 and to bed at 0.116. The acoustic model alone transcribes the wrong word.

**Animation: Fused scores of the final beams as the LM weight grows**
1. Simplified: rescoring the final beams with their alpha = 0 acoustic log scores (-1.772, -2.153, -3.183). At alpha 0, to bad leads.
2. Each line slopes by its LM log probability: ln 0.1 + ln 0.005 = -7.60 for to bad, -5.30 for to bed. They cross at alpha = 0.381 / 2.303, about 0.165; beyond it to bed wins.
3. beta shifts each line by its word count, so it moves the two-word hypotheses together and only changes their standing against tobad, which has one word.

The search itself also changes. With $\alpha = 2$ and $\beta = 0$ the decoder outputs *tobad*. At frame 4, the prefix *to|b* has acoustic probability 0.518, four times that of *tob*, but it has already paid for a finished word: $\ln 0.518 + 2 \ln 0.1 = -5.26$, against $-2.04$ for *tob*, which has not been scored yet. It falls out of the 4-wide beam and never returns.

This is the bias Distill describes: LM scores are added only when a word completes, so the search prefers prefixes with fewer LM updates, and the insertion bonus compensates. With $\alpha = 2$, $\beta = 3$ the two-word prefixes survive and the output is *to bed* again.

```
import math
from collections import defaultdict
syms = list("-to|bead")   # Y: 8 x 8 posteriors, one row per frame
LM = {("<s>", "to"): 0.1, ("to", "bed"): 0.05, ("to", "bad"): 0.005}

def lm_part(prefix, final):
    words = [w for w in prefix.split("|") if w]
    if not final and not prefix.endswith("|"):
        words = words[:-1]  # unfinished word
    prev, s = "<s>", 0.0
    for w in words:
        s += math.log(LM.get((prev, w), 1e-4)); prev = w
    return s, len(words)

def decode(Y, k, alpha, beta):
    beams = {"": (1.0, 0.0)}   # prefix: (p_b, p_nb)
    def score(pre, p, final=False):
        lm, n = lm_part(pre, final)
        return math.log(sum(p)) + alpha * lm + beta * n
    for row in Y:
        nxt = defaultdict(lambda: [0.0, 0.0])
        for pre, (pb, pnb) in beams.items():
            for c, p in zip(syms, row):
                if p == 0: continue
                if c == "-":
                    nxt[pre][0] += p * (pb + pnb)
                elif pre and c == pre[-1]:
                    nxt[pre + c][1] += p * pb  # new copy after a blank
                    nxt[pre][1] += p * pnb  # merges
                elif not (c == "|" and pre[-1:] in ("", "|")):
                    nxt[pre + c][1] += p * (pb + pnb)
        live = [kv for kv in nxt.items() if sum(kv[1]) > 0]
        top = sorted(live, key=lambda kv: -score(*kv))[:k]
        beams = {pre: tuple(p) for pre, p in top}
    return max(beams, key=lambda pre: score(pre, beams[pre], True))

for a, b in [(0, 0), (0.5, 1), (2, 0), (2, 3)]:
    print(f"alpha={a} beta={b}:", decode(Y, 4, a, b).replace("|", " "))
```
*Prefix beam search with bigram shallow fusion, beam width 4; Y is the figure's matrix transposed, one row per frame. Output: alpha=0 beta=0: to bad; alpha=0.5 beta=1: to bed; alpha=2 beta=0: tobad; alpha=2 beta=3: to bed. Simplified: real decoders also score partial words.*

**Animation: The same CTC network, three decoders (Hannun et al. 2014, Table 1)**
1. Wall Street Journal eval92, one bidirectional network with 20.9M parameters, beam 200. WER (word error rate: the share of reference words wrong; lesson 7 defines it exactly) falls from 35.8 to 24.4 with a 20k-word lexicon, and to 14.1 with a bigram LM.
2. Character error rate barely moves with the lexicon (10.0 to 8.5): the characters were mostly right but spelled non-words, which WER counts as whole-word errors. The bigram LM brings it to 5.7.

> **key:** Best path picks one frame path; prefix beam search adds up paths per prefix and keeps the top k; shallow fusion adds alpha times the LM log probability for every finished word plus beta per word. Tune alpha and beta together on held-out audio: alpha alone pushes the search towards fewer, longer words.

**Quiz:** A team adds a 3-gram LM to a CTC recognizer with alpha = 1.5 and beta = 0. The new transcripts often drop short words and glue neighbours together. What should they try first?
A. Increase the beam width to 1000
B. Add a positive word insertion bonus beta and retune it with alpha
C. Lower the acoustic model's temperature
D. Switch back to best path decoding

*Answer:* B. Add a positive word insertion bonus beta and retune it with alpha. Every finished word costs alpha times a negative log probability, so a strong LM with no bonus makes fewer words look cheaper, the bias this lesson's tobad example shows. A positive beta pays for each word and counters it. A wider beam searches the same biased score more thoroughly. Best path decoding throws the LM away.

**Quiz:** In prefix beam search, the prefix *ca* has p_b = 0.2 and p_nb = 0.3. At the next frame, a has probability 0.5. What do the prefixes *ca* and *caa* receive from this extension?
A. ca gets 0.25, caa gets 0
B. ca gets 0.10 and caa gets 0.15
C. caa gets 0.25 and ca nothing
D. ca gets 0.15 and caa gets 0.10

*Answer:* D. ca gets 0.15 and caa gets 0.10. A repeated a merges into the current a when the path did not pass through a blank: 0.5 x p_nb = 0.15 goes to ca. It becomes a second a only after a blank: 0.5 x p_b = 0.10 goes to caa. Mixing these up is the classic prefix beam search bug.

## Lesson 5: Self-supervised speech encoders: wav2vec 2.0 and HuBERT

CTC (lessons 3 and 4) still needs labeled audio, and most of the world's roughly 7,000 languages have little of it. **wav2vec 2.0** (Baevski, Zhou, Mohamed and Auli, Facebook AI, 2020) first learns from **unlabeled** audio, then fine-tunes with CTC on a small labeled set.

Its parts:

- A **CNN feature encoder** on the raw waveform: 7 conv blocks with strides (5,2,2,2,2,2,2) and kernel widths (10,3,3,3,3,2,2). The total stride is 320 samples, about 20 ms, with a receptive field (the span of raw samples that can influence one output) of 400 samples, 25 ms: each layer adds its kernel width minus 1, times the total stride of the layers below it, so 9 + 10 + 20 + 40 + 80 + 80 + 160 = 399, plus 1.
- A **transformer context network** on top of those **latents** (the encoder's output vector for each 20 ms step).
- A **quantization module** that maps each latent to a discrete code (product quantization with G = 2 codebooks of V = 320 entries, chosen with a Gumbel softmax).

**Predict:** wav2vec 2.0's encoder applies no padding. How many latent frames does 1 s of 16 kHz audio produce?

*Answer:* Apply $\lfloor (L - k)/s \rfloor + 1$ layer by layer: 16000, then 3199, 1599, 799, 399, 199, 99 and finally **49**. That matches the paper's "49 hz" encoder output frequency, slightly below 50 because each layer trims its edges.

A worked example of the masking for 1 s of audio. The encoder gives 49 latent frames. Each frame is chosen as a span start with probability p = 0.065, so about 0.065 x 49 = 3.2 starts, and each start masks itself and the next 9 frames.

Under that independent-start model the expected number of masked frames is 22.0 of 49 (45%), a bit below the paper's 49%: the first nine frames can be covered by fewer possible starts, and the 49% figure assumes a long utterance. Spans overlap freely, so one draw might mask 12 frames and another 30. The transformer must fill these holes from the unmasked context on both sides.

A **codebook** is a learned table of vectors. **Product quantization** picks one entry from each of the G = 2 codebooks and concatenates them (then applies a linear layer), so 320 x 320 = 102,400 codes are possible from only 640 stored vectors.

Picking an entry is a hard choice, which has no gradient. The **Gumbel softmax** makes it trainable: add random Gumbel noise to the selection scores and take the top entry in the forward pass, which is the same as drawing an entry at random from the softmax of the scores. The backward pass uses the gradient of the softmax over those noisy scores instead, a trick called the straight-through estimator.

**Animation: wav2vec 2.0: mask latents, then pick the true code**
1. The CNN turns raw samples into one latent vector about every 20 ms (49 per second).
2. Pre-training masks spans of latents before the transformer: each step is a span start with probability 0.065, and a span covers 10 steps. About half of all steps end up masked.
3. The quantizer sees the unmasked latents. For each masked step the context vector must pick the true quantized code among 101 candidates: the target plus 100 distractors from other masked steps.
4. Fine-tuning drops the quantizer and adds a linear layer over 29 character tokens plus a word boundary, trained with CTC on labeled audio.

Pre-training uses a **contrastive** loss: pick the right answer out of a lineup. At a masked step t, the context vector $c_t$ (the transformer output there) is compared with the true quantized latent $q_t$ and with K = 100 distractors drawn from other masked steps of the same utterance. The comparison is cosine similarity: the dot product of the two vectors after scaling each to length 1. Similarities are divided by a temperature $\kappa = 0.1$, which sharpens the contrast, and fed to a softmax over the 101 candidates; the loss is minus the log of the probability given to the true one. A **diversity loss** is added that rewards using all codebook entries equally often, so the quantizer does not collapse onto a few codes.

$$
\mathcal{L}_m = -\log \frac{\exp(\mathrm{sim}(c_t, q_t)/\kappa)}{\sum_{\tilde q \in Q_t} \exp(\mathrm{sim}(c_t, \tilde q)/\kappa)}, \qquad 1 - (1 - 0.065)^{10} \approx 0.489
$$
*Left: the contrastive loss. Right: why about half is masked. A step stays unmasked only if none of the 10 steps that could start a span covering it (itself and the 9 before) was picked: 0.935 to the 10th, about 0.511. So about 0.489 is masked, the paper's 'approximately 49%'.*

**Animation: Contrastive loss at one masked step, 3 toy candidates**
1. Cosine similarities with c_t of 0.8, 0.5 and 0.1, divided by kappa = 0.1 and passed through a softmax: the true code gets 0.952, so the loss is minus ln 0.952 = 0.049.
2. A distractor that sounds alike (similarity 0.75) takes 0.377 of the probability: the loss rises to 0.475. Hard distractors from the same utterance are what make the task informative.
3. Scene 0's similarities (0.8, 0.5, 0.1) with kappa = 1: probabilities 0.447, 0.331, 0.222 and loss 0.805. A small temperature turns small similarity gaps into large probability gaps.

$$
\mathcal{L} = \mathcal{L}_m + \alpha \mathcal{L}_d, \qquad \mathcal{L}_d = \frac{1}{GV} \sum_{g=1}^{G} \sum_{v=1}^{V} \bar p_{g,v} \log \bar p_{g,v}
$$
*wav2vec 2.0 eqs. 2 and 4, with alpha = 0.1. p-bar is each codebook's softmax over its V entries averaged across a batch, without Gumbel noise. L_d is minus the entropy, so minimizing it pushes every code to be used equally often.*

The payoff is label efficiency. With all 960 labeled hours of LibriSpeech, wav2vec 2.0 reached 1.8 / 3.3 word error rate (WER: the percentage of reference words the system gets wrong, defined exactly in lesson 7) on LibriSpeech's two test sets, test-clean and test-other (other holds the speakers a baseline recognizer found harder), decoded with a Transformer language model (lesson 4's shallow fusion). Pre-trained on 53,000 hours of unlabeled LibriVox audio (public-domain audiobooks read by volunteers) and fine-tuned on just **ten minutes** of labeled speech, it still reached 4.8 / 8.2 with the same kind of LM. With one labeled hour it beat the previous best result on LibriSpeech's 100 hour labeled subset while using 100 times less labeled data.

**HuBERT** (Hidden-Unit BERT, Hsu et al. 2021) keeps wav2vec 2.0's CNN encoder (same strides and kernels) and span masking, but replaces the online quantizer and contrastive lineup with fixed **targets** made offline by clustering:

1. **Iteration 1**: run k-means with 100 clusters on 39-dimensional MFCC features (mel-frequency cepstral coefficients: a discrete cosine transform of each log-mel frame from lesson 1, keeping 13 coefficients, plus their first and second time derivatives). Every frame gets a cluster id.
2. Pre-train a BERT-like transformer to predict the cluster id of each **masked** frame with a softmax and cross-entropy (the logits are cosine similarities with a learned embedding per cluster, divided by 0.1).
3. **Iteration 2**: run k-means with 500 clusters on features from an intermediate transformer layer of the iteration-1 model, then pre-train again on those better targets.

Masking uses p = 8% and spans of 10 frames.

**Animation: HuBERT: offline cluster targets, masked prediction**
1. Iteration 1: every frame of the training audio gets a k-means id computed from MFCCs. These targets are crude, but they are fixed before training starts.
2. The model sees the waveform with spans masked and must predict the cluster id at each masked frame from context, like BERT predicting masked words.
3. Iteration 2: cluster the trained model's own intermediate-layer features into 500 units and train again. Better targets, same recipe.

Why only masked frames? HuBERT's loss is $\alpha L_m + (1 - \alpha) L_u$ over masked and unmasked frames. Predicting unmasked frames only lets the model copy the clustering of what it can see; predicting masked frames forces it to model context, like a language model over sound. The paper's ablation shows how much this matters when the targets are crude.

**Animation: HuBERT ablation: loss weighting and target quality (Table V)**
1. dev-other WER in the ablation setup (100k pre-training steps, 10 labeled hours). With 100 MFCC clusters, masked-only prediction gives 17.86; mixing in unmasked frames 29.57; unmasked only 96.37, which learns almost nothing.
2. Better targets help: 500 clusters from the iteration-1 model's layer 6 give 11.91, close to 10.38 for supervised targets from a character-based forced alignment (chenone units).

With only 10 minutes of labeled data and a Transformer LM, HuBERT Large reached 4.7 / 7.6 WER on LibriSpeech test-clean / test-other, against 4.8 / 8.2 for wav2vec 2.0 Large in the same table; the 1B-parameter X-Large model reached 4.6 / 6.8.

When to choose which family:

- **Self-supervised encoder plus CTC head**: little labeled data in your language or domain, frame-aligned output (it is also what forced alignment uses, lesson 9), a small model that can stream.
- **Whisper**: broad zero-shot robustness, punctuation, translation and timestamps with no training. Lesson 7 shows a LibriSpeech-only wav2vec 2.0 model matching Whisper in-domain but doing far worse elsewhere.

> **key:** wav2vec 2.0 learns by picking its own quantized latent out of a lineup (contrastive). HuBERT learns by predicting fixed, offline cluster ids at masked frames (cross-entropy) and improves its targets by re-clustering its own features. Both are then fine-tuned with CTC on a small labeled set.

**Quiz:** During wav2vec 2.0 pre-training, what does the model have to identify at a masked time step?
A. The raw waveform samples under the mask
B. The transcript character spoken at that moment
C. The true quantized latent for that step, among K distractors
D. The log-mel spectrogram of the next frame

*Answer:* C. The true quantized latent for that step, among K distractors. Pre-training uses no transcripts. The context vector c_t must score the true quantized latent q_t above 100 distractors sampled from other masked steps of the same utterance. Characters only enter later, during CTC fine-tuning.

**Quiz:** You pre-train HuBERT but compute the loss only on unmasked frames (alpha = 0). What does the ablation in the paper suggest will happen?
A. Much worse: the model can copy what it sees and learns little about context
B. About the same WER, since every frame still gets a target
C. Better, because unmasked frames have cleaner audio
D. Training diverges because the targets are fixed

*Answer:* A. Much worse: the model can copy what it sees and learns little about context. With MFCC targets, unmasked-only prediction gave 96.37% dev-other WER against 17.86% for masked-only. A frame the model can see is easy to map to its cluster without understanding the surrounding speech; masked frames force it to use context.

## Lesson 6: Transducers and Conformers: the streaming production recipe

CTC emits a label or a blank at every frame, but each choice ignores the labels already emitted (lesson 3's conditional independence). The **RNN transducer** (RNN-T, Graves 2012) keeps CTC's frame-by-frame, blank-based alignment and adds a model of the output so far. Its parts:

- A **transcription network** (today usually called the encoder) reads the audio and gives one vector $f_t$ per frame.
- A **prediction network** reads the labels emitted so far and gives a vector $g_u$ after u labels: a small language model over the transcript.
- A **joint** step combines $f_t$ and $g_u$ into a distribution over all labels plus a blank (Graves calls it null). In the 2012 paper it simply adds the two vectors and applies a softmax; later systems such as Google's 2018 on-device recognizer use a small feed-forward joint network.

**Animation: RNN-T: encoder, prediction network, joint**
1. The encoder turns audio into one vector per frame. Like a CTC encoder, it can be built to look only a little ahead, which is what makes streaming possible.
2. The prediction network sees only the labels emitted so far, never the audio. It plays the role CTC was missing: output depends on previous output.
3. The joint combines the current frame vector with the current label-history vector and gives P(label or blank | t, u).
4. A label is fed back and updates g_u; the same frame can emit again. A blank moves to the next frame. Greedy decoding repeats this until the last frame.

Training sums over alignments on a **lattice** (Graves 2012, Figure 1). Node (t, u) means *u labels emitted by frame t*. From each node there are two moves: emit a **blank** with probability $\varnothing(t, u)$ and go to (t + 1, u), or emit the next target label with probability $y(t, u)$ and go to (t, u + 1). Paths start at (1, 0) and end with a blank from (T, U). A path through the lattice is one alignment, and every alignment has exactly T blanks and U labels. Unlike CTC there is no repeat rule: a frame may emit several labels before its blank.

$$
\alpha(t, u) = \alpha(t-1, u)\,\varnothing(t-1, u) + \alpha(t, u-1)\, y(t, u-1), \qquad \alpha(1, 0) = 1, \qquad \Pr(\mathbf{y} \mid \mathbf{x}) = \alpha(T, U)\, \varnothing(T, U)
$$
*Graves 2012, eqs. 16 and 17. The first term arrives by a blank from the previous frame, the second by emitting label u at this frame.*

**Predict:** A transducer has T = 3 frames and the target *hi* (U = 2). How many alignments are there?

*Answer:* **6**. Every alignment is a sequence of 3 blanks and 2 labels whose last step is a blank (the path must leave (T, U) with a blank). So the 2 labels go somewhere in the first 4 steps: $\binom{4}{2} = 6$. CTC needs at least one frame per output symbol, plus a blank between repeated letters, so it could never emit a 4-letter word on 3 frames. The transducer's lattice allows several labels per frame.

**Animation: The transducer lattice for hi over 3 frames**
1. Made-up joint outputs. These cells are blank probabilities at each node (t, u). Rows are labels emitted so far, columns are frames.
2. These cells are the probability of emitting the next target label at each node: h from row u=0, i from row u=1. Row u=2 has no next label, so only its blank matters.
3. Forward values for frame 1: alpha(1,0) = 1, then emit h (0.3) and i (0.3 x 0.6 = 0.18) without leaving the frame.
4. alpha(2,1) = 0.3 x 0.3 (blank from (1,1)) + 0.6 x 0.4 (h from (2,0)) = 0.33. Two arrows into every inner node.
5. alpha(3,2) = 0.327 x 0.8 + 0.312 x 0.3 = 0.3552, and the final blank (0.7) gives Pr(hi) = 0.2486, the sum of the 6 alignment probabilities.

```
import itertools
import numpy as np

T, U = 3, 2                          # 3 encoder frames, target "hi"
blank = np.array([[0.6, 0.3, 0.9],   # blank[t, u]: P(blank) at node (t, u)
                  [0.5, 0.4, 0.8],
                  [0.3, 0.6, 0.7]])
label = np.array([[0.3, 0.6],        # label[t, u]: P(next target label) at (t, u)
                  [0.4, 0.5],
                  [0.6, 0.3]])
a = np.zeros((T, U + 1)); a[0, 0] = 1.0
for t in range(T):
    for u in range(U + 1):
        if t > 0: a[t, u] += a[t-1, u] * blank[t-1, u]   # blank: next frame
        if u > 0: a[t, u] += a[t, u-1] * label[t, u-1]   # label: next output
print("forward:", round(a[T-1, U] * blank[T-1, U], 4))

total = 0.0
for pos in itertools.combinations(range(T + U - 1), U):  # where the labels go
    t = u = 0; p = 1.0; path = ""
    for k in range(T + U):
        if k in pos: p *= label[t, u]; u += 1; path += "hi"[u-1]
        else: p *= blank[t, u]; t += 1; path += "0"
    total += p; print(path, round(p, 4))
print("sum of", len(list(itertools.combinations(range(T + U - 1), U))), "paths:", round(total, 4))

# Output:
# forward: 0.2486
# hi000 0.0907
# h0i00 0.0252
# h00i0 0.0076
# 0hi00 0.0672
# 0h0i0 0.0202
# 00hi0 0.0378
# sum of 6 paths: 0.2486
```
*Forward recursion and brute force agree. In a real model, blank and label probabilities at (t, u) come from the joint applied to f_t and g_u, so they differ for every node, as here.*

Why this matters in production. **He et al. 2018** (Google) built a streaming RNN-T for phones: unidirectional LSTM layers (long short-term memory: a gated recurrent layer that reads frames in order), a time-reduction layer, and 8-bit quantized parameters, which they report runs 3x faster than floating point (the *Edge AI* course covers int8 quantization in lessons 2 to 5). It decodes twice as fast as real time on a Google Pixel phone and improves WER by more than 20% relative to a conventional CTC-based embedded model on voice search and dictation.

The model is streamable because nothing in decoding waits for the end of the audio: the encoder is causal, the prediction network sees only past labels, and each frame finishes with a blank before the next arrives.

The encoder most transducers use today is the **Conformer** (Gulati et al. 2020): a transformer block with a convolution module added, because attention captures global context while convolutions capture local patterns such as formant transitions.

The block puts two feed-forward modules, each added with weight 1/2 (the Macaron-Net idea), around multi-head self-attention (with relative positional encoding) and a convolution module, then a final layer norm. The convolution module is: pointwise convolution with a **GLU** (gated linear unit: half the channels gate the other half through a sigmoid), a 1-D **depthwise** convolution (each channel filtered separately, kernel size 32 in the paper's models), batch norm, **Swish** ($x \cdot \sigma(x)$), another pointwise convolution and dropout. Training uses SpecAugment masks (lesson 2), which the *Audio embeddings and classification* course covers in depth in its SpecAugment lesson.

$$
\tilde x = x + \tfrac{1}{2}\mathrm{FFN}(x), \quad x' = \tilde x + \mathrm{MHSA}(\tilde x), \quad x'' = x' + \mathrm{Conv}(x'), \quad y = \mathrm{LayerNorm}\big(x'' + \tfrac{1}{2}\mathrm{FFN}(x'')\big)
$$
*Conformer block, Gulati et al. 2020 eq. 1. Inputs are 80-channel filterbanks (25 ms window, 10 ms stride), augmented with SpecAugment and subsampled by convolutions from a 10 ms to a 40 ms frame rate before the blocks.*

**Animation: Conformer transducers on LibriSpeech test-other (Table 2)**
1. Without a language model: 6.3, 5.0 and 4.3% WER on test-other for 10.3M, 30.7M and 118.8M parameters. Each uses a single-layer LSTM prediction network.
2. With an external 3-layer LSTM language model: 5.0, 4.3 and 3.9. On test-clean the large model reaches 2.1 without and 1.9 with the LM.

Greedy transducer decoding calls the joint at least once per encoder frame, even through long stretches of blanks. The **Token-and-Duration Transducer** (TDT, Xu et al. 2023, NVIDIA) gives the joint a second output head: a distribution over **durations**, the number of frames the emitted token covers, for example {0, 1, 2, 3, 4}. The two heads are normalized independently, and blanks may not have duration 0.

At inference the decoder jumps ahead by the predicted duration instead of moving one frame at a time (the paper's Algorithm 2: `t += duration`). The paper reports better accuracy and up to 2.82x faster inference than conventional transducers on speech recognition.

**Animation: Joint calls per frame: RNN-T versus TDT (illustrative)**
1. Simplified: 8 encoder frames, output hi. RNN-T visits every frame: 8 blank decisions plus 2 label emissions, 10 joint calls.
2. TDT emits h with duration 2, a blank with duration 2, i with duration 2 and a blank with duration 2: 4 joint calls cover the same 8 frames.

> **key:** A transducer is CTC plus a prediction network: blank moves to the next frame, a label moves to the next output, and the prediction network makes each choice depend on earlier labels. With a causal Conformer encoder this is the common recipe for streaming and on-device ASR; TDT adds durations so decoding can skip frames.

> **warn:** Streamable is a property of the whole stack, not of the loss. A transducer with a full-context (bidirectional) encoder, like Graves's 2012 transcription network, must wait for the end of the utterance before decoding starts.

**Quiz:** Why can an RNN-T output the word *too* on 2 encoder frames while CTC cannot?
A. RNN-T uses a larger vocabulary
B. RNN-T has no blank symbol
C. CTC cannot represent repeated letters at all
D. A transducer can emit several labels at one frame before its blank, so frames do not limit output length

*Answer:* D. A transducer can emit several labels at one frame before its blank, so frames do not limit output length. On the lattice, a label moves up without advancing time, so one frame can emit t, o, o and then a blank. CTC emits at most one symbol per frame and needs a blank between the two o's, so *too* needs at least 4 frames. CTC can represent repeats, just not in so few frames.

**Quiz:** A TDT model predicts token a with duration 3 at frame 5. Where does greedy decoding continue?
A. Frame 6, as in any transducer
B. Frame 8, skipping frames 6 and 7
C. Frame 5 again, to emit the next token
D. Frame 3, to re-check the previous frames

*Answer:* B. Frame 8, skipping frames 6 and 7. TDT's greedy loop adds the predicted duration to t (Algorithm 2), so it jumps from 5 to 8 without running the joint on frames 6 and 7. Duration 0 would stay on frame 5, which TDT allows for tokens but not for blanks.

## Lesson 7: Word error rate: alignments, normalization and fair comparisons

**Word error rate** (WER) is the standard ASR metric. Align the system's output (the *hypothesis*) to the human *reference* transcript with the fewest word edits, then count:

- **S** substitutions (a reference word replaced by a different word),
- **D** deletions (a reference word missing),
- **I** insertions (an extra word in the hypothesis).

Divide by **N**, the number of words in the reference. The alignment is the word-level edit distance (Levenshtein distance) computed with dynamic programming.

$$
\mathrm{WER} = \frac{S + D + I}{N}
$$
*N counts reference words only, so insertions can push WER above 1.*

A worked example. Reference: *please set an alarm for six* (N = 6). Hypothesis: *set an alarm far six now*. A word-by-word comparison by position would say almost everything is wrong, because the dropped first word shifts everything. The alignment finds a cheaper explanation.

**Animation: Edit distance table: reference rows, hypothesis columns**
1. Cell (i, j) is the fewest edits that turn the first i reference words into the first j hypothesis words. The first row and column count pure insertions or deletions.
2. Each cell is the minimum of: diagonal + 0 if the words match (+1 if not), up + 1 (deletion), left + 1 (insertion). The bottom-right cell, 3, is the total edit count.
3. Tracing back the cheapest route: down for please (deletion), diagonals for set an alarm, a diagonal +1 for for vs far, a diagonal for six, then right for now (insertion).

**Animation: The alignment table behind WER = 3 / 6**
1. The aligned pair, with - marking a gap. Reading column by column gives the edit operations.
2. Four columns match (C). Correct words cost nothing.
3. for became far: one substitution (S). Acoustically close words are the classic substitution.
4. please has no partner: one deletion (D). now has no reference word: one insertion (I).
5. S = 1, D = 1, I = 1, N = 6, so WER = 3 / 6 = 50%. The insertion counts in the numerator, but the denominator only counts reference words.

**Predict:** Can WER exceed 100%? Try reference *hi there* and hypothesis *hi hi there there you*.

*Answer:* Yes. The best alignment matches hi and there and inserts three words, so S = 0, D = 0, I = 3 and N = 2: WER = 3 / 2 = **150%**. A system that babbles or loops can score far above 100%, which is one reason a hallucinating long-form transcript can wreck an average.

WER compares strings, so it also punishes differences no listener would care about. With whitespace splitting, reference *Hello, Dr. Lee.* and hypothesis *hello doctor lee* score **100%** (three substitutions). After lowercasing, stripping punctuation and expanding *Dr.* to *doctor*, they score **0%**.

The Whisper paper calls this out: a zero-shot model (one evaluated on a dataset without training on any of its data) never saw each dataset's transcript conventions, so the authors built a text normalizer by inspecting where naive WER penalized innocuous differences. On some datasets it lowered WER by up to 50%, often because of quirks such as references that split contractions. They checked it against an independent normalizer (from the FairSpeech project), which gave similar reductions on most datasets but smaller ones on WSJ (Wall Street Journal news text read aloud), CallHome and Switchboard (recorded telephone conversations).

What does a normalizer actually do? Whisper's `EnglishTextNormalizer` (whisper/normalizers/english.py), applied to both reference and hypothesis, in order:

1. Lowercase; delete text in square or angle brackets ([MUSIC]) and in parentheses.
2. Delete fillers: hmm, mm, mhm, mmm, uh, um.
3. Expand contractions and titles: won't to will not, can't to can not, 're to are, dr to doctor, mr to mister.
4. Remove punctuation and symbols (keeping those that belong to numbers), and diacritics.
5. Standardize numbers: spelled-out numbers become digits, so *two* becomes 2 and *six fifteen* becomes 615.
6. Map British spellings to American ones from a word list.

Each rule removes a difference a listener would not count as an error. Each is also a choice: a normalizer that turns *six fifteen* into 615 will not match a hypothesis written 6.15.

```
def wer(ref: str, hyp: str) -> float:
    r, h = ref.split(), hyp.split()
    # d[i][j]: edits to turn r[:i] into h[:j]
    d = [[i + j if i * j == 0 else 0 for j in range(len(h) + 1)]
         for i in range(len(r) + 1)]
    for i in range(1, len(r) + 1):
        for j in range(1, len(h) + 1):
            sub = d[i-1][j-1] + (r[i-1] != h[j-1])
            d[i][j] = min(sub, d[i-1][j] + 1, d[i][j-1] + 1)
    return d[len(r)][len(h)] / len(r)

print(wer("please set an alarm for six", "set an alarm far six now"))  # 0.5
print(wer("hi there", "hi hi there there you"))                        # 1.5
```
*Word-level edit distance divided by reference length. Real evaluations normalize both strings first.*

```
from transformers.models.whisper.english_normalizer import EnglishTextNormalizer

norm = EnglishTextNormalizer({})   # {} = no British-to-American spelling map
for s in ["Dr. Lee can't come, um, at six fifteen.",
          "We're shipping version two [MUSIC] next week."]:
    print(repr(norm(s)))

def errors(ref, hyp):              # word edit distance, as in the wer() above
    r, h = ref.split(), hyp.split()
    d = list(range(len(h) + 1))
    for i in range(1, len(r) + 1):
        prev, d[0] = d[0], i
        for j in range(1, len(h) + 1):
            prev, d[j] = d[j], min(prev + (r[i-1] != h[j-1]), d[j] + 1, d[j-1] + 1)
    return d[-1], len(r)

pairs = [("short one here", "shoe order one"),
         ("quite a bit of longer sentence", "quite bit of an even longest sentence here")]
e = [errors(r, h) for r, h in pairs]
print("per sentence:", [round(x / n, 4) for x, n in e])
print("mean of rates:", round(sum(x / n for x, n in e) / len(e), 4))
print("pooled:", round(sum(x for x, _ in e) / sum(n for _, n in e), 4))

# Output:
# 'doctor lee can not come at 615'
# 'we are shipping version 2 next week'
# per sentence: [1.0, 0.8333]
# mean of rates: 0.9167
# pooled: 0.8889
```
*The normalizer class from transformers (a port of Whisper's), run on two made-up sentences, then corpus WER two ways on the example pairs from the jiwer documentation.*

A test set has many utterances, and there are two ways to average. **Pooled** (corpus) WER adds the errors of all utterances and divides by the total number of reference words; this is what jiwer computes when given lists. The **mean of per-utterance rates** weights a 3-word utterance as much as a 30-word one. In the jiwer documentation example, the sentences have 3 errors in 3 words and 5 in 6: pooled WER is 8 / 9 = 88.9%, while the mean of rates is 91.7%.

Short utterances are where rates swing most (one insertion in a 2-word reference is 50%), so report pooled WER and say so.

Normalization done right reveals what matters: **robustness across datasets**. The paper compares Whisper Large V2 with a wav2vec 2.0 Large model fine-tuned on LibriSpeech (no language model). Both score 2.7 WER on LibriSpeech test-clean. Across 13 other English datasets, the average is 29.3 for wav2vec 2.0 and 12.8 for Whisper, and the paper reports Whisper making 55.2% fewer errors on average.

**Animation: Same LibriSpeech score, different robustness (paper Table 2)**
1. wav2vec 2.0 Large (no LM), trained on LibriSpeech: 2.7 in-distribution, but far worse on crowd-sourced, far-field (microphone far from the speaker) and conversational audio.
2. Whisper Large V2, zero-shot: the same 2.7 on LibriSpeech clean, much lower everywhere else. Matching on one benchmark says little about the others.

> **warn:** Only compare WER numbers computed with the same normalizer on the same references. Switching normalizers, or counting *you're* versus *you are* as an error, can move WER more than a model upgrade. For languages written without spaces, character error rate (CER) is used instead.

**Quiz:** A reference has 10 words. The aligned hypothesis has 2 substitutions, 1 deletion and 3 insertions. What is the WER?
A. 30%
B. 50%
C. 60%
D. 66.7%

*Answer:* C. 60%. WER = (S + D + I) / N = (2 + 1 + 3) / 10 = 60%. Dividing by the hypothesis length (12 words) would give 50%, a common bug. 30% forgets the insertions.

**Quiz:** Utterance A has 1 error in 2 reference words; utterance B has 2 errors in 20. What is the pooled WER?
A. 13.6%, 3 errors over 22 reference words
B. 30%, the mean of 50% and 10%
C. 10%, because B is longer
D. 50%, the worst utterance

*Answer:* A. 13.6%, 3 errors over 22 reference words. Pooled WER divides total errors by total reference words: 3 / 22 = 13.6%. Averaging the two rates gives 30%, letting a 2-word utterance count as much as a 20-word one. Neither the longer utterance's rate nor the worst rate summarizes the set.

**Quiz:** Your new model lowers WER on your test set from 9% to 6%, but you also switched to a normalizer that expands numbers and removes filler words. What should you conclude?
A. The model is 33% better
B. Nothing yet: rescore the old model with the new normalizer and compare
C. The old normalizer was wrong, so only the new number counts
D. WER is meaningless and should be replaced by human judgment

*Answer:* B. Nothing yet: rescore the old model with the new normalizer and compare. Two things changed at once. The Whisper paper reports normalization alone moving WER by up to 50% on some datasets. Score both models with the same normalizer before attributing the gain to the model.

## Lesson 8: Long audio, streaming and hallucinations in production

Whisper sees exactly 30 s at a time, but meetings and podcasts run for hours. Cutting at fixed 30 s boundaries would slice words in half. The paper's **buffered long-form** strategy transcribes a 30 s window, then moves the window start (the *seek* position) to the last complete segment's end timestamp predicted by the model. When the window ends mid-segment, the model emits only that segment's start time, and the next window begins there.

This makes the whole transcript depend on the predicted timestamps: "inaccurate transcription in one window may negatively impact transcription in the subsequent windows."

**Animation: Seeking through 75 s of audio by predicted timestamps**
1. Illustrative timestamps. Window 1 covers 0 to 30 s. The last complete segment ends at 27.40 s; the speech after it is cut off by the window edge.
2. Window 2 starts at the seek point, 27.40 s, not at 30 s, so the cut-off segment is transcribed whole. Its last complete segment ends 26.16 s into the window, at 53.56 s.
3. Window 3 starts at 53.56 s. Only 21.44 s of audio remain, so it is padded with silence to 30 s, the setting where a decoder is most tempted to invent text.
4. Drift: if window 1 had predicted 28.00 s instead of 27.40 s, window 2 would start 600 ms late and those words would be lost; predicting too early duplicates words. Errors compound window to window.

The paper lists the long-form failure modes as "getting stuck in repeat loops, not transcribing the first or last few words of an audio segment, or complete hallucination where the model will output a transcript entirely unrelated to the actual audio." Its workarounds use three decoding terms. **Greedy decoding** picks the single most probable token at each step. **Beam search** (lesson 4 ran it over CTC prefixes; here it runs over decoder tokens) with 5 beams keeps the 5 most probable partial transcripts, extends each by one token, and keeps the best 5 again, so an early choice that looked good but leads nowhere can be dropped. **Temperature** T divides the decoder's scores (logits) before the softmax: T = 0 means always take the top token, T = 1 samples from the model's own probabilities, and higher values flatten them so sampling gets more random.

**Animation: Greedy versus a 2-beam search over three decoder steps**
1. Toy log probabilities. Step 1: I (ln 0.55 = -0.60) beats ice (ln 0.45 = -0.80). Greedy commits to I; a 2-beam search keeps both.
2. Step 2 extends both. ice cream (-0.80 + ln 0.9 = -0.90) and I scream (-1.80) are the two best of five; greedy only ever saw the I row.
3. Step 3 adds the end token: ice cream ends at -1.41 (p = 0.24), I scream at -2.49 (p = 0.08). The beam returns ice cream; greedy returns I scream.

The paper's workarounds, most of which are defaults in `whisper.transcribe` (beam search is the exception: only the command line tool defaults to 5 beams, the Python function decodes greedily unless you pass `beam_size`):

- **Beam search** with 5 beams at temperature 0, which loops less than greedy decoding.
- **Temperature fallback**: if the average token log probability is below -1 (the mean log probability of the chosen tokens; -1 means a geometric mean token probability of $e^{-1}$, about 0.37), or the text's compression ratio is above 2.4 (its length in bytes divided by its length after zlib compression; repetitive text compresses well), retry at temperature 0.2, 0.4 and so on up to 1.0.
- **Silence check**: a no-speech probability (the probability the model gives the no-speech token right after the start token) above 0.6 together with average log probability below -1 marks the window as silent.
- **Previous-text conditioning** only when the temperature is below 0.5, and the first timestamp forced into 0 to 1 s.

**Animation: Temperature fallback on a looping output**
1. Simplified from whisper/transcribe.py. The first attempt uses temperature 0 with beam search.
2. The decoder looped: Thank you for watching. repeated 10 times is 240 bytes that zlib compresses to 35, a ratio of 6.86.
3. Retry with sampling at temperature 0.2. This time the text is a normal sentence: ratio 1.26, average log probability -0.4 (illustrative).
4. No check failed, so the loop stops and keeps this result. A fluent, confident invented sentence would pass these same checks.

**Animation: Decoding heuristics lower long-form WER (paper Table 7)**
1. Average WER over seven long-form datasets, adding one heuristic at a time: 11.0 down to 10.0, about a 9% relative cut. Two steps leave the average flat, and the paper notes gains are uneven across datasets.

**Offline** transcription has the whole file: it can look ahead, use beam search and take as long as it needs. **Streaming** transcription must show words while the person is still talking, and its key metric is *latency*, how long after a word is spoken it appears.

One path is a model built for streaming: the transducers of lesson 6, which emit labels or blanks as frames arrive and condition on the labels so far.

The other is to wrap an offline model. **Whisper-Streaming** (Macháček, Dabre and Bojar, 2023) re-transcribes a growing audio buffer and applies the **LocalAgreement-2** policy: it confirms only the longest common prefix of the last two transcripts. It reported 3.3 s latency on a long-form test set.

**Animation: LocalAgreement-2: confirm what two updates agree on**
1. First update on a short buffer. There is nothing to compare with yet, so nothing is shown to the user.
2. Second update with more audio: fax became fox. The longest common prefix is the quick brown, so those three words are confirmed.
3. Third update: fox jumps now appears twice in a row, so it is confirmed. The unstable tail (over the) waits for the next update.
4. Fourth update confirms over the. Every word waits at least one extra update, which is the latency cost of not showing words that might still change.

**Hallucination** means text that was never spoken. Whisper trains on silent segments too (target: the no-speech token), yet the paper found the no-speech probability alone is not enough to detect silence. Weak web labels also contain text that is not in the audio, like the speaker names from lesson 2.

The *Careless Whisper* study (Koenecke et al., FAccT 2024, the ACM Conference on Fairness, Accountability, and Transparency) ran 13,140 audio segments from AphasiaBank, a research database of recorded speech from people with aphasia (a language disorder, often after a stroke, that makes it harder to produce or understand speech), through OpenAI's Whisper API in 2023. Roughly **1%** of the 2023 transcriptions contained entire hallucinated phrases or sentences, and **38%** of those hallucinations included explicit harms such as invented violence or false authority. Hallucinations were more common for speech with longer non-vocal stretches, such as the pauses typical of aphasia.

> **warn:** Silence is where a language-model decoder is least constrained by audio. Short clips are padded to 30 s, long pauses leave long stretches of nothing, and the decoder can fill them with plausible web-caption text. The repetition and confidence checks do not catch a fluent, confident invented sentence.

The most direct defence works outside the model. **Voice activity detection** (VAD) is a small, fast classifier that labels each short stretch of audio as speech or non-speech, so silence and noise can be cut out before the decoder ever sees them.

> **tip:** Practical mitigations: run voice activity detection (VAD) and only send speech regions to the model; keep the no-speech and log-probability thresholds; set `condition_on_previous_text=False` if loops or timestamp drift appear (the docstring warns about both); try `hallucination_silence_threshold` with word timestamps (lesson 9) to skip long silent gaps; and have people review transcripts used for medical or legal decisions.

> **key:** Long-form and streaming ASR are decoding problems layered on a fixed-window model: the window moves by predicted timestamps, unstable text waits for agreement, and silence must be removed or detected before the decoder invents something to say.

**Quiz:** In Whisper-Streaming you raise MinChunkSize, the minimum new audio processed per update. What happens?
A. Latency rises, but each update sees more audio, so quality tends to improve
B. Latency drops, because fewer updates are needed
C. Nothing, because LocalAgreement only depends on text
D. WER rises, because the 30 s window overflows

*Answer:* A. Latency rises, but each update sees more audio, so quality tends to improve. The paper describes MinChunkSize as the parameter that controls latency and quality. Bigger chunks mean waiting longer before each update, but each transcription has more context. The paper also found the computationally unaware latency (ignoring compute time) to be about twice the chunk size, since two consecutive updates must agree. Buffers are trimmed at sentence ends to stay near 30 s, so overflow is not the issue.

**Quiz:** A clinic transcribes hour-long recordings with long pauses, and reviewers find invented sentences in the quiet parts. Which change targets the cause most directly?
A. Use a larger beam
B. Run VAD and send only detected speech to the model
C. Lower the compression-ratio threshold to 1.5
D. Switch WER normalizers

*Answer:* B. Run VAD and send only detected speech to the model. The invented text appears where there is no speech for the decoder to follow. Removing non-speech before decoding takes away the empty input the decoder fills. A larger beam or a stricter compression threshold targets loops, not fluent inventions, and a normalizer only changes scoring.

**Quiz:** Window 1 predicts its last complete segment ends at 28.00 s, but the speaker actually finished it at 27.40 s and started a new sentence. What does buffered long-form transcription do next?
A. Starts window 2 at 30.00 s, as always
B. Starts window 2 at 28.00 s and may skip the words spoken between 27.40 and 28.00 s
C. Re-runs window 1 with a higher temperature
D. Averages the two timestamps and starts at 27.70 s

*Answer:* B. Starts window 2 at 28.00 s and may skip the words spoken between 27.40 and 28.00 s. The seek position follows the predicted timestamp, so window 2 starts at 28.00 s and the 600 ms after the true boundary is never transcribed. This is the error propagation between windows that the paper warns about.

## Lesson 9: Word timestamps, forced alignment, VAD and who spoke when

Captions, search inside recordings and meeting notes need to know *when* each word was said, and often *who* said it. Whisper's timestamp tokens (lesson 2) mark segments, not words, on a 20 ms grid. Word times need an **alignment**: a monotonic map from the known transcript tokens to audio frames.

There are two standard routes. Whisper aligns with its own cross-attention and dynamic time warping. CTC models align by running lesson 3's table restricted to the known transcript. WhisperX combines Whisper text with CTC alignment and adds voice activity detection and speaker labels.

How `word_timestamps=True` works in openai/whisper (`find_alignment` in whisper/timing.py):

1. Run the decoder once over the already-decoded tokens and record the **cross-attention** weights, which say how much each text token looks at each of the 1500 encoder positions (20 ms each).
2. Keep only the **alignment heads**, the (layer, head) pairs each checkpoint lists because they track time well; the large-v3-turbo weights used in lesson 10 list 6 of them, all in the third and fourth of its four decoder layers.
3. Keep the frames that hold real audio, standardize each head's weights across tokens, apply a **median filter** of width 7 along time, and average the heads into one token x frame matrix.
4. Run **dynamic time warping** (DTW) on the negated matrix and read off, for each token, the first frame where the path reaches it.

$$
D(i, j) = x(i, j) + \min\big(D(i-1, j-1),\ D(i-1, j),\ D(i, j-1)\big), \qquad x = -\,\text{attention}, \quad D(0, 0) = 0
$$
*dtw_cpu in whisper/timing.py: i indexes tokens, j frames. A diagonal step advances both, a step in i moves to the next token on the same frame, a step in j stays on the token for another frame. Backtracking from the last cell gives the path.*

**Animation: DTW over a toy 4-token, 8-frame attention map**
1. Invented averaged cross-attention: rows are tokens, columns are 20 ms frames (labels in ms). Each token's attention peaks a little later than the one before.
2. The cheapest monotonic path through the negated matrix, computed with Whisper's dtw_cpu logic. It starts at the top-left cell and ends at the bottom-right.
3. Start times are the first frame on each token's row: set 0 ms, an 20 ms, alarm 60 ms, now 100 ms. At frame 20 the path steps down a row without advancing time, so set and an share that frame.

**Animation: Real word start times from Whisper large-v3-turbo (one run)**
1. A 2.7 s synthetic clip of an invented sentence, transcribed on CPU in lesson 10, with steps 1 to 4 reimplemented in about 30 lines. Starts are multiples of 20 ms.
2. The first word is pinned to 0.00 because the DTW path must start at frame 0; the synthetic voice also adds a little leading silence. Whisper's add_word_timestamps applies extra heuristics that shorten implausibly long words.
3. Short function words get short spans: a starts only 100 ms after has. Accuracy here is not measured, since a synthetic clip has no hand-labelled word times.

**CTC forced alignment** (the torchaudio forced alignment tutorial) takes the other route. A CTC model such as wav2vec 2.0 gives a log-probability for every symbol at every 20 ms frame (the *emission*). With the transcript known, for example |I|HAD|THAT| with | as the word separator, a **trellis** over frames and transcript positions is filled: at each frame a path either stays on the current label (through the blank) or moves to the next one. Taking the **maximum** instead of the sum turns a simplified lesson 3 table (rows for labels only, with staying scored by the blank) into a Viterbi search, and backtracking from the end gives the single best frame path, hence each label's and each word's start and end frames.

$$
k_{t+1,\, j+1} = \max\big(k_{t,\, j}\; p(t+1, c_{j+1}),\ \ k_{t,\, j+1}\; p(t+1, \text{blank})\big)
$$
*The trellis update from the torchaudio tutorial: arrive at label c_{j+1} by moving from label c_j, or stay there through a blank. In log space the products become sums.*

**WhisperX** (Bain et al. 2023) builds a long-form pipeline from these parts:

1. **Voice activity detection** (VAD) scores each short frame for speech; with an onset threshold of 0.767 and an offset of 0.377 (the paper's settings; the current code defaults to 0.5 and 0.363) it yields speech segments.
2. **Cut and merge**: long segments are cut at the point of lowest voice activity, with the cut restricted to between 15 s and 30 s; short neighbours are merged into chunks of up to 30 s.
3. The chunks are transcribed **in batches**, without conditioning on previous text, since each chunk is independent. The paper reports a twelve-fold speedup from batching.
4. A wav2vec 2.0 **phoneme** model is force-aligned to each chunk's text: classification is restricted to the phonemes in that text, DTW finds the path, and each word gets the start of its first phoneme and the end of its last.

Because chunks start and end on VAD boundaries, the drifting seek of lesson 8 is gone.

**Animation: WhisperX: VAD, batched Whisper, forced alignment, speakers**
1. VAD finds speech, and cut and merge packs it into chunks no longer than Whisper's 30 s window, with cuts placed where speech is weakest.
2. Chunks are independent, so they can be transcribed as one batch, then each chunk's text is force-aligned with a phoneme model for word times.
3. A separate diarization model labels speaker turns, and each word takes the speaker it overlaps most.

**Speaker diarization** answers *who spoke when* without knowing who the speakers are: it splits the audio into turns, each with an anonymous speaker label. It is a separate model from the recognizer; pyannote.audio's pretrained pipeline, which WhisperX calls, returns turns such as *start 0.2 s, stop 1.5 s, speaker_0*.

Joining the two outputs is interval arithmetic. WhisperX's `assign_word_speakers` finds every turn that overlaps a word, adds up the overlap duration per speaker, and gives the word to the speaker with the largest total; an option can fall back to the nearest turn when nothing overlaps. Overlapping speech and very short turns are where this simple rule goes wrong.

**Animation: Giving each word the speaker it overlaps most**
1. Toy diarization output: SPEAKER_00 talks from 0 to 1.55 s, SPEAKER_01 from 1.4 to 2.6 s. The turns overlap for 0.15 s.
2. Words from the aligner. sure, see and you lie entirely inside SPEAKER_00's turn, bye inside SPEAKER_01's.
3. then runs from 1.3 to 1.7 s: 0.25 s overlaps SPEAKER_00 and 0.30 s overlaps SPEAKER_01, so it goes to SPEAKER_01, a close call that a 50 ms boundary shift would flip.

Word timestamps also power lesson 8's `hallucination_silence_threshold`. The transcribe docstring says that when `word_timestamps` is True it will "skip silent periods longer than this threshold (in seconds) when a possible hallucination is detected": the word times show where the decoded words actually sit, so a long stretch with no words can be skipped instead of being filled with invented text.

> **key:** Word times come from an alignment between known text and frames. Whisper uses alignment-head cross-attention plus DTW on its 20 ms grid; CTC models use a Viterbi trellis over their emissions. VAD chunking replaces drifting seeks, and diarization is a separate model whose turns are joined to words by overlap.

**Quiz:** Whisper's DTW path for a token stays on one token's row for 6 frames, then the next token starts. What start and end does find_alignment give that token, in seconds, if it first appears at frame 25?
A. Start 0.25 s, end 0.31 s
B. Start 0.50 s, end 0.62 s
C. Start 2.50 s, end 3.10 s
D. Start 0.05 s, end 0.06 s

*Answer:* B. Start 0.50 s, end 0.62 s. Encoder positions are 20 ms apart (50 per second), and timing.py divides frame indices by TOKENS_PER_SECOND = 50. Frame 25 is 0.50 s, and the next token starts 6 frames later at frame 31, 0.62 s. Dividing by 100 would treat them as 10 ms mel frames.

**Quiz:** A meeting transcript assigns a whole sentence to the wrong person even though the diarization turns look right. Each word was assigned separately by overlap. What is the most likely cause?
A. The word timestamps are shifted relative to the audio, so words overlap the neighbouring turn
B. WER normalization removed the speaker labels
C. The beam width was too small
D. Diarization needs the transcript as input

*Answer:* A. The word timestamps are shifted relative to the audio, so words overlap the neighbouring turn. Assignment by overlap is only as good as both clocks. If word times drift (for example timestamps from a drifting seek, or a misaligned chunk offset), words land in the neighbouring speaker's turn. Diarization runs on audio alone, and beam width and normalization do not touch speaker labels.

## Lesson 10: Build it: transcribe, measure, speed up and fine-tune

Time to run a real model end to end. The setup, kept deliberately small:

- **Audio**: five invented sentences spoken by a text-to-speech voice and converted to 16 kHz mono, 14.6 s in total. Synthetic speech is far easier than real recordings, so treat any WER here as a smoke test, not an accuracy claim.
- **Model**: Whisper **large-v3-turbo**, which its model card describes as a pruned large-v3 whose decoder has 4 layers instead of 32 (809M parameters; it keeps large-v3's 128 mel bins). We used a copy in MLX format (Apple's array framework), remapped into the transformers Whisper class.
- **Pipeline**: lesson 1's NumPy log-mel, greedy decoding with forced English and transcribe tokens, then lesson 7's WER with and without Whisper's normalizer.
- **Hardware**: CPU only, 2 threads, one run.

```
import time, torch
torch.set_num_threads(2)
from transformers.models.whisper.english_normalizer import EnglishTextNormalizer
# model: WhisperForConditionalGeneration, large-v3-turbo weights; tok: its tokenizer
SOT, EN, TRANSCRIBE, NOTS, EOT = 50258, 50259, 50360, 50364, 50257  # large-v3 ids

@torch.no_grad()
def transcribe(model, feats, max_new=80):
    enc = model.model.encoder(torch.from_numpy(feats)[None]).last_hidden_state
    ids = [SOT, EN, TRANSCRIBE, NOTS]        # forced prompt
    for _ in range(max_new):
        out = model(encoder_outputs=(enc,), decoder_input_ids=torch.tensor([ids]))
        nxt = int(out.logits[0, -1, :EOT + 1].argmax())   # greedy: text or end
        if nxt == EOT: break
        ids.append(nxt)
    return ids[4:]

norm = EnglishTextNormalizer({})
errs = {"raw": [0, 0], "norm": [0, 0]}; audio_s = compute_s = 0.0
for sid, ref in refs.items():                # 5 synthetic clips
    a = load_wav(sid)                        # 16 kHz mono
    feats = log_mel(a)                       # lesson 1
    t0 = time.perf_counter()
    hyp = tok.decode(transcribe(model, feats)).strip()
    compute_s += time.perf_counter() - t0; audio_s += len(a) / 16000
    for k, f in (("raw", str), ("norm", norm)):
        e, n = errors(f(ref), f(hyp))        # lesson 7
        errs[k][0] += e; errs[k][1] += n

# Output (one run):
# raw  WER 3/49 = 6.1%    normalized WER 1/49 = 2.0%
# audio 14.61 s, compute 16.5 s (real-time factor 1.13), model load 7.3 s
```
*The decoding and scoring loop, condensed from the script that produced the numbers (helpers for loading WAVs and weights omitted). Real-time factor = compute time / audio length. Without a key-value cache, each step re-runs the 4-layer decoder over the whole prefix.*

**Animation: Per-clip errors before and after normalization (one run)**
1. Three of five clips are exact even before normalization, including Dr. Okafor said the parcel weighs 12 kilograms, written the same way in reference and output.
2. s2: the reference says six fifteen, Whisper wrote 6.15. Raw: one substitution and one deletion. The normalizer turns the reference into 615 but leaves 6.15, so one error remains.
3. s4: version two versus version 2. The normalizer maps both to 2 and expands We're to we are on both sides (10 reference words become 11), so the error disappears.
4. Every clip takes about 3.2 to 3.4 s although they last 2.7 to 3.2 s: the encoder always processes a full 30 s window, so short clips pay for 27 s of padding.

> **warn:** One run, 2 CPU threads, 5 synthetic clips, no key-value cache: a real-time factor (compute time divided by audio length; above 1 is slower than real time) of 1.13 here says nothing about a GPU or an optimized runtime. It does show two real effects. Short inputs pay for a fixed 30 s encoder pass (decode time barely tracked clip length; encoder and decoder were not timed separately), and the normalizer moved WER from 6.1% to 2.0% without any change to the model.

**Speeding up.** Three standard levers, none of which change the decoding rules above:

- **Distil-Whisper** (Gandhi, von Platen and Rush 2023) copies the whole encoder from Whisper and freezes it, keeps only 2 decoder layers (initialized from the teacher's first and last), and trains on Whisper large-v2 *pseudo-labels*: transcripts the teacher generated, kept only when their normalized WER against the original labels is below a threshold (10% worked well). The result is 5.8 times faster with 51% fewer parameters and within 1% WER on out-of-distribution test sets. The *Knowledge distillation* course covers the training losses.
- **Speculative decoding** with Distil-Whisper as the draft and Whisper as the verifier gave a 2x speedup with mathematically identical outputs; the *Speculative decoding* course (lessons 2 and 3) explains why outputs do not change.
- **Runtimes and integer weights**: faster-whisper reimplements Whisper on CTranslate2 and reports up to 4 times the speed of openai/whisper at the same accuracy, with optional 8-bit quantization; the *Edge AI* course explains int8.

**Animation: Distil-Whisper versus Whisper (paper Table 5, short form)**
1. Average WER (%) over four out-of-distribution short-form test sets: large-v2 9.1, distil-large-v2 10.1, distil-medium.en 11.1, small.en 10.8.
2. Speed-up relative to large-v2 at batch size 1 (higher is faster): distil-large-v2 is 5.8x, faster than small.en (2.6x) while its WER stays closer to large-v2's.

**Fine-tuning on your domain.** The Hugging Face fine-tuning guide (Gandhi 2022) adapts Whisper small to Hindi from Common Voice 11, about 8 hours of training data:

- Set the language and task once (`language="hindi"`, `task="transcribe"` in the processor and generation config) so the decoder prompt always starts with the same special tokens.
- Pad label sequences and replace the padding with -100 so the loss ignores it.
- Train with learning rate 1e-5, 500 warmup steps, up to 5000 steps, and evaluate WER every 1000 steps with `predict_with_generate`.

Their best checkpoint reached 32.0% WER at 4000 steps against 63.5% for the original Whisper small on the same test set.

For rare names and jargon, try prompting before training: `transcribe`'s `initial_prompt` gives text for the first window, which its docstring says can supply "custom vocabularies or proper nouns".

> **tip:** Score before and after fine-tuning with the same normalizer and the same references, and keep a second, general test set. Lesson 7's comparison shows what a model trained on one dataset can look like elsewhere: 2.7% WER in-domain, 29.3% averaged over 13 other datasets. Fine-tuning can trade robustness for in-domain accuracy, and only a held-out general set will show it.

> **key:** A fair ASR measurement fixes the model, the decoding settings, the normalizer, the references and the hardware, and reports pooled WER and speed with the number of runs. Speed comes from smaller decoders (Distil-Whisper), speculative decoding, batching and efficient runtimes; domain accuracy comes from fine-tuning with forced language and task tokens.

**Quiz:** You switch from Whisper large-v2 to distil-large-v2 and your in-house WER rises from 9.0% to 9.3%, while latency drops by about 5x. Before shipping, what is the most important extra check?
A. None, the paper guarantees identical outputs
B. Raise the beam size to 20 for distil-large-v2 only
C. Re-score both with the same normalizer on long-form recordings and a held-out general set
D. Fine-tune distil-large-v2 on the test set

*Answer:* C. Re-score both with the same normalizer on long-form recordings and a held-out general set. Identical outputs are guaranteed only for speculative decoding, where the large model verifies every token; a distilled model on its own can make different mistakes. Compare both under identical scoring on the audio you will really see, including long-form. Changing decoding for one model or training on the test set makes the comparison unfair.

**Quiz:** Each 2.7 to 3.2 s clip in this lesson took 3.2 to 3.4 s to transcribe, and the time barely tracked clip length. What is the most likely main reason?
A. The tokenizer is slow on short sentences
B. Whisper pads every input to a 30 s window, so the encoder cost is the same for any clip up to 30 s
C. Greedy decoding is slower for short outputs
D. The normalizer runs inside the model

*Answer:* B. Whisper pads every input to a 30 s window, so the encoder cost is the same for any clip up to 30 s. Whisper's encoder always sees 3000 mel frames (lesson 2), so a 3 s clip pays for 27 s of padding. Batching several clips, or packing speech into chunks as WhisperX does (lesson 9), is how pipelines recover that cost.

## Sources

- [Radford et al. 2022, Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://arxiv.org/abs/2212.04356)
- [openai/whisper source code (audio.py, model.py, transcribe.py)](https://github.com/openai/whisper)
- [Graves et al. 2006, Connectionist Temporal Classification (ICML)](https://www.cs.toronto.edu/~graves/icml_2006.pdf)
- [Baevski et al. 2020, wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations](https://arxiv.org/abs/2006.11477)
- [librosa docs: hz_to_mel (HTK and Slaney formulas)](https://librosa.org/doc/0.10.2/generated/librosa.hz_to_mel.html)
- [torchaudio docs: transforms.MelSpectrogram](https://docs.pytorch.org/audio/stable/generated/torchaudio.transforms.MelSpectrogram.html)
- [Macháček, Dabre and Bojar 2023, Turning Whisper into Real-Time Transcription System](https://arxiv.org/abs/2307.14743)
- [He et al. 2018, Streaming End-to-end Speech Recognition for Mobile Devices](https://arxiv.org/abs/1811.06621)
- [Koenecke et al. 2024, Careless Whisper: Speech-to-Text Hallucination Harms](https://arxiv.org/abs/2402.08021)
- [Hannun 2017, Sequence Modeling with CTC (Distill)](https://distill.pub/2017/ctc/)
- [Hannun, Maas, Jurafsky and Ng 2014, First-Pass LVCSR using Bi-Directional Recurrent DNNs (prefix beam search)](https://arxiv.org/abs/1408.2873)
- [Hsu et al. 2021, HuBERT: Self-Supervised Speech Representation Learning by Masked Prediction of Hidden Units](https://arxiv.org/abs/2106.07447)
- [Graves 2012, Sequence Transduction with Recurrent Neural Networks](https://arxiv.org/abs/1211.3711)
- [Gulati et al. 2020, Conformer: Convolution-augmented Transformer for Speech Recognition](https://arxiv.org/abs/2005.08100)
- [Xu et al. 2023, Efficient Sequence Transduction by Jointly Predicting Tokens and Durations (TDT)](https://arxiv.org/abs/2304.06795)
- [openai/whisper timing.py (cross-attention DTW word timestamps)](https://github.com/openai/whisper/blob/main/whisper/timing.py)
- [openai/whisper english.py (EnglishTextNormalizer)](https://github.com/openai/whisper/blob/main/whisper/normalizers/english.py)
- [torchaudio tutorial: Forced Alignment with Wav2Vec2](https://docs.pytorch.org/audio/stable/tutorials/forced_alignment_tutorial.html)
- [Bain et al. 2023, WhisperX: Time-Accurate Speech Transcription of Long-Form Audio](https://arxiv.org/abs/2303.00747)
- [pyannote.audio speaker diarization toolkit](https://github.com/pyannote/pyannote-audio)
- [jiwer documentation: usage (WER over multiple sentences, alignments)](https://jitsi.github.io/jiwer/usage/)
- [Gandhi, von Platen and Rush 2023, Distil-Whisper](https://arxiv.org/abs/2311.00430)
- [SYSTRAN faster-whisper (CTranslate2 reimplementation)](https://github.com/SYSTRAN/faster-whisper)
- [Hugging Face: Fine-Tune Whisper For Multilingual ASR with Transformers](https://huggingface.co/blog/fine-tune-whisper)
