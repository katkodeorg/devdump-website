# Video world models: Genie, latent actions and neural game engines

How Genie learns a playable world from unlabelled video with a spatiotemporal tokenizer, 8 latent actions and a MaskGIT dynamics model, why rollouts drift, and how diffusion engines and metrics compare.

Applied AI · Advanced · 6 lessons · about 88 minutes · https://devdump.katkode.com/courses/video-world-models

Why it matters: Genie-style models predict video tokens.

Prerequisites: [Visual tokenizers: turning images into discrete tokens](https://devdump.katkode.com/courses/visual-tokenizers.md)

## What you will learn

- Explain how a world model differs from a video model and why Genie needs latent actions
- Compute token counts and full vs ST-factorized attention costs for a video clip
- Trace how a VQ bottleneck of 8 codes turns frame pairs into controllable latent actions
- Explain MaskGIT frame decoding and why autoregressive rollouts drift and how noise augmentation helps
- Choose between FVD, delta PSNR and human studies to evaluate fidelity and controllability

## Lesson 1: World models, and why Genie learns one from unlabelled video

A classic game engine runs a loop: read the player's input, update the hidden game state with hand-written rules, then render that state to pixels. A **world model** replaces the rules and the renderer with a learned network. Given the frames so far and the player's actions, it samples the next frame:

$$
o_n \sim q_\theta\left(o_n \mid o_{<n},\ a_{\le n}\right)
$$
*o are observations (frames), a are actions; o before n means all earlier frames, a up to n includes the current action, and theta is the network's learned weights. Feeding each sampled frame back in as context turns the network into a playable simulator.*

The idea is older than large video models. In *World Models* (Ha and Schmidhuber, 2018) the agent has three parts. **V** is a variational autoencoder, an encoder and decoder trained to rebuild each frame through a small probabilistic code; it compresses each frame into a 32-dimensional code $z_t$. **M** is a recurrent network, so it carries a hidden state $h_t$, its memory of the steps so far. Its output is a *mixture density*: instead of one guess for the next code it outputs the weights, means and spreads of several Gaussians, so it can keep more than one possible future. That pairing gives the name MDN-RNN (mixture density network plus recurrent neural network), and M predicts $P(z_{t+1} \mid a_t, z_t, h_t)$. **C** is a tiny linear controller that picks the action from $z_t$ and $h_t$.

On CarRacing, a top-down racing game where the score rewards covering the track quickly, the controller had only 867 parameters and scored 906 plus or minus 21 over 100 trials, above the 900 that counts as solving the task.

The same paper trained an agent for VizDoom (a research platform built on the game Doom; the task was dodging fireballs) entirely inside the model's own "dream" and transferred the policy, its rule for choosing actions, back to the real game. **DreamerV3** (Hafner et al.) pushes this model-based reinforcement learning (RL) line much further. In RL an agent learns a policy from rewards; *model-based* means it first learns a model of the environment and practises inside it. DreamerV3's recurrent state-space model carries a recurrent memory plus a part sampled fresh at each step, and that sampled part is a set of stochastic categorical latents: discrete variables that each pick one of a fixed number of classes. The model also predicts rewards and episode ends, and an actor (the policy network) and a critic (a network that estimates the future reward from a state, used to judge the actor) learn from imagined rollouts of 16 steps, working on the latent state without ever rendering the imagined frames. With one fixed configuration it handles over 150 tasks and was the first algorithm to collect diamonds in Minecraft from scratch without human data.

> **warn:** A learned world model is not the real environment. Ha and Schmidhuber found their agent discovered an *adversarial policy* that exploited flaws in M, doing well in the dream but not in reality. They raised a sampling temperature, a knob that scales how random M's samples are (higher means more random), to make the dream noisier and harder to exploit. Every world model in this course shares this risk.

All of these models learn from transitions that include the action taken at each step, collected by interacting with the environment. That is the bottleneck Genie (Bruce et al., 2024) attacks. The Internet holds enormous amounts of gameplay video, but nobody recorded which buttons were pressed. Genie's authors filtered over 200,000 hours of public gaming video down to 30,000 hours of 2D platformer clips, side-view games where a character runs and jumps between platforms (6.8M clips of 16 s at 10 FPS, frames per second, 160x90 pixels) and trained an 11B-parameter model (10.7B exactly) on video alone.

**Animation: From action-labelled world models to Genie**
1. A classic action-conditioned world model: frames plus the action logged at every step train a model of the next frame.
2. Internet video has no action log. Without actions the model can only predict a likely future, not a controllable one.
3. Genie adds a latent action model (latent: inferred, never observed) that looks at consecutive frames and infers which of 8 discrete codes best explains the change. The dynamics model is trained on those codes.
4. At play time the latent action model is thrown away (only its 8-entry codebook is kept). A person or agent picks an integer 0 to 7 each frame, like a button on an unfamiliar controller.

Genie has three learned parts, each covered in its own lesson: a **video tokenizer** that turns frames into discrete tokens, a **latent action model** (LAM) that discovers a small action vocabulary without labels, and a **dynamics model** that predicts the next frame's tokens from past tokens and an action. The paper's own comparison: world models need video plus actions and give frame-level control; video models need video plus text and give video-level control; Genie needs only video and gives frame-level control.

**Predict:** Genie was trained only on 2D platformer videos. What do you expect happens if you prompt it with a hand-drawn sketch or a real photo?

*Answer:* The paper shows it still produces game-like, controllable behaviour from such out-of-distribution prompts, inputs unlike anything it was trained on: text-to-image outputs, sketches and real photos all become playable, with a character that moves when you press a latent action. It even reproduces parallax, moving the foreground faster than the background. Large-scale video-only training is what made this breadth possible.

**Quiz:** What does Genie offer that a text-to-video model lacks, and what does it not need that classic world models do?
A. It needs only video, yet offers frame-by-frame control that video models lack
B. It needs action labels but not text, like classic world models
C. It needs text captions per frame instead of actions
D. It needs a hand-written game engine to generate training data

*Answer:* A. It needs only video, yet offers frame-by-frame control that video models lack. Genie trains on unlabelled video only. Classic world models (Ha and Schmidhuber, Dreamer) need the action at each step; text-to-video models give control only at the level of the whole clip. Genie's latent actions give per-frame control without labels.

**Quiz:** Ha and Schmidhuber's VizDoom agent scored well inside its dream but poorly in the real game. What is the most likely cause?
A. The controller had too few parameters to play Doom
B. The VAE compressed frames to 64 numbers, which is too few to see anything
C. The policy exploited errors in the learned model that do not exist in the real game
D. Dreams always run at a different frame rate than the game

*Answer:* C. The policy exploited errors in the learned model that do not exist in the real game. The paper calls this cheating the world model: the controller finds an adversarial policy that triggers the model's mistakes. Making the dream noisier (higher temperature) made such exploits harder. Any agent trained inside a learned simulator can overfit to its flaws.

## Lesson 2: Tokenizing video and attending in space, then in time

Recall from visual tokenizers: a VQ encoder maps each image patch to the index of its nearest codebook vector, so an image becomes a grid of integers. Genie's video tokenizer is a VQ-VAE with a **codebook of 1024 codes** (embedding size 32) and **patch size 4**, about 200M parameters. Its twist is that the encoder and decoder are spatiotemporal transformers, whose attention runs across space (positions within a frame) and across time (frames), so the tokens for frame $t$ can carry information from all frames up to it, $x_{1:t}$ (frames 1 through t).

Toy clip: 16 RGB frames of 64x64 pixels, patch size 4.

- Each frame becomes a 16x16 grid: **256 tokens per frame**, so the clip is $16 \times 256 = 4096$ tokens.
- Raw pixels: $16 \times 64 \times 64 \times 3 = 196{,}608$ values, or 1,572,864 bits at 8 bits each.
- Each token indexes 1024 codes, so it costs $\log_2 1024 = 10$ bits: 40,960 bits in total, **38.4x smaller**.

Genie keeps one token grid per frame. Some video tokenizers, such as MAGVIT-v2, also merge frames in time. As a stated toy assumption, merging every 4 frames would leave 4 x 256 = 1024 tokens (10,240 bits, 153.6x smaller).

**Animation: Toy 16-frame 64x64 clip: what the tokenizer saves**
1. Size in kilobits. Pixels cost 1572.9 kb; one 10-bit token per 4x4 patch per frame costs 41.0 kb, which is what Genie-style per-frame tokens give.
2. Number of sequence positions the dynamics model must handle: 196,608 pixel values, 4096 tokens, or 1024 if frames were merged in time (toy assumption, not Genie's design).

4096 tokens is still a lot for attention. In full attention every token attends to every other, so a clip of $T$ frames with $S$ tokens each costs $(TS)^2$ query-key pairs. Genie instead uses an **ST-transformer** in all three components: each block has a **spatial** attention layer (each token attends only to the $S$ tokens of its own frame), then a **temporal** layer (each token attends only to the same position in other frames, with a causal mask, so a token sees only its own frame and earlier ones, never the future), then one feed-forward layer.

**Animation: Who attends to whom: 3 frames x 4 tokens**
1. Full spatiotemporal attention: all 12 x 12 = 144 query-key pairs are computed. Rows are queries, columns are keys, ordered by frame (f) then patch position (p).
2. Spatial layer: a token sees only tokens in its own frame. Three 4 x 4 blocks, 48 pairs. This layer mixes information across the image.
3. Temporal layer with a causal mask: a token sees the same patch position in its own and earlier frames. 24 pairs. This layer carries motion and memory through time.
4. One ST block stacks both (value 2 marks a pair used by both layers, the diagonal). Two hops (spatial then temporal) still connect any token to any earlier one, at far lower cost.

$$
\text{full} = (TS)^2 \qquad \text{ST} = \underbrace{T S^2}_{\text{spatial}} + \underbrace{S T^2}_{\text{temporal}} \qquad \frac{\text{full}}{\text{ST}} = \frac{TS}{S+T}
$$
*Pair counts per attention layer. Full: TS tokens each paired with all TS, so TS squared. Spatial: S times S pairs in each of T frames. Temporal: T times T pairs at each of S positions. The ratio is TS over S plus T. The causal mask roughly halves the temporal term.*

Worked example with $S = 256$ and $T = 16$: full attention needs $4096^2 = 16{,}777{,}216$ pairs. The spatial layer needs $16 \times 256^2 = 1{,}048{,}576$ and the temporal layer $256 \times 16^2 = 65{,}536$, for **1,114,112** in total, about **15.1x fewer**. The ratio formula comes from dividing full attention's $T^2 S^2$ pairs by the factorized $TS^2 + ST^2$ and cancelling the shared factor $TS$: $T^2 S^2 / (TS^2 + ST^2) = TS/(S+T) = 4096/272 \approx 15.1$. With the causal mask, a token in frame $t$ sees only $t$ frames, so each position needs $1 + 2 + \dots + 16 = 16 \times 17/2 = 136$ pairs, and the temporal layer drops to $256 \times 16 \times 17 / 2 = 34{,}816$ pairs.

**Animation: Attention pairs vs number of frames**
1. With 256 tokens per frame, full attention grows with the square of the frame count. The ST total grows almost linearly because the spatial term dominates. At 16 frames: 16.8M vs 1.11M pairs.
2. At 64 frames the gap is 268M vs 5.2M pairs, a ratio of TS/(S+T) = 51.2. Longer memory is where factorization pays off most.
3. Larger frames (1024 tokens) push both curves up; the spatial term S squared T now dominates the ST cost even more, so resolution, not clip length, becomes the expensive axis.

> **key:** In an ST-transformer the dominant cost, spatial attention, scales **linearly** with the number of frames instead of quadratically. That is what lets Genie use spatiotemporal context in the tokenizer, the latent action model and the dynamics model.

Does it help quality, not just cost? Genie's tokenizer ablation, an experiment that swaps one part and keeps the rest fixed, trained the same dynamics and action models on three tokenizers of similar size: a spatial-only ViT (vision transformer) that sees one frame at a time; C-ViViT, a causal ViViT (video vision transformer) with full space-time attention, taken from Phenaki, a text-to-video model; and their ST-ViViT. The ST version gave the best video quality and the best controllability. Quality was measured by FVD, Fréchet Video Distance, which compares statistics of network features from real and generated clips, so lower is better (lesson 6 derives it). Controllability is how much the output changes when the action changes (lesson 3 defines it). Meanwhile C-ViViT used the most memory and tended to overfit.

**Animation: Genie tokenizer ablation (Table 3)**
1. FVD, lower is better: 114.5, 272.7 and 81.4. Full space-time attention did not translate into better videos.
2. Memory in GB: 0.3, 1.6 and 0.9. ST-ViViT sits between the spatial-only and full-attention tokenizers.
3. Controllability (delta PSNR, higher is better, defined in lesson 3): 1.39, 1.37 and 1.66.

**Quiz:** Keep S = 256 tokens per frame and double the clip from 16 to 32 frames. What happens to the attention pair counts?
A. Every term doubles, so the ratio stays at 15.1
B. Spatial pairs double to 2,097,152, temporal pairs quadruple to 262,144, full attention quadruples to 67,108,864
C. Spatial pairs quadruple and temporal pairs double
D. Nothing changes because attention is per frame

*Answer:* B. Spatial pairs double to 2,097,152, temporal pairs quadruple to 262,144, full attention quadruples to 67,108,864. Spatial is T S squared, linear in T. Temporal is S T squared, quadratic in T but small while T is much less than S. Full is (TS) squared. The ST total is 2,359,296, so the advantage grows to TS/(S+T) = 28.4x.

**Quiz:** Why might a spatial-only tokenizer (one frame at a time) give worse controllability than ST-ViViT?
A. Its codebook is necessarily smaller
B. Spatial attention is more expensive than temporal attention
C. It uses a causal mask in space
D. It cannot encode information about motion between frames into the tokens

*Answer:* D. It cannot encode information about motion between frames into the tokens. A per-frame encoder sees no other frames when choosing a frame's tokens, so they are less consistent over time and the dynamics model has a harder job predicting how an action changes them. C-ViViT also had motion context and scored lower still, so attention design and overfitting matter too, not only access to time.

## Lesson 3: Latent actions: a controller learned from unlabelled video

To make video controllable, each predicted frame should depend on the action taken at the previous frame. Internet videos lack those labels, so Genie learns **latent actions**. The latent action model has an encoder and a decoder. The encoder sees the past frames $x_{1:t}$ *and* the next frame $x_{t+1}$ and outputs a continuous latent action $\tilde a_t$. The decoder sees only the past frames and $\tilde a_t$ and must reconstruct $x_{t+1}$.

The trick is the bottleneck. $\tilde a_t$ is quantized with a VQ codebook of only 8 codes (embedding size 32); the paper writes this action vocabulary size as $|A| = 8$. Since the decoder never sees the future frame, the code has to carry the most important change between past and future, and with only 8 choices it cannot smuggle in the whole next frame. Genie's LAM has about 300M parameters, works on raw pixels with patch size 16, and is trained jointly with the dynamics model.

**Animation: Latent action model: training and inference**
1. The encoder sees both the past and the true next frame, so it knows what changed.
2. Its output is snapped to one of 8 codes. This tiny vocabulary is the bottleneck that forces each code to mean a consistent kind of change.
3. The decoder gets the history plus the code and must reconstruct the next frame. Its reconstruction loss is the only training signal for the LAM; the decoder exists for nothing else.
4. The same code (as a stop-gradient embedding: the dynamics loss does not train the latent action model through it) conditions the dynamics model during training.
5. At inference the encoder and decoder are discarded. A player picks an integer, it indexes the codebook, and the embedding drives the dynamics model.

A toy of the quantization step. Real codes are 32-dimensional and learned; here the codebook is 8 two-dimensional unit vectors so you can see the geometry. The encoder output for a frame pair is snapped to the nearest code by Euclidean distance.

**Animation: Snapping a frame pair to one of 8 latent actions (toy 2D codebook)**
1. The codebook: 8 vectors. Their meaning is not designed; in a trained model each code ends up as some consistent change, such as move right or jump.
2. Frame pair A (character moves): encoder outputs (0.90, 0.35). Distances computed to all 8 codes; code 0 is nearest at 0.36, with code 1 close behind at 0.41.
3. Frame pair B (a different motion): encoder outputs (-0.15, -0.80). Code 6 wins clearly at 0.25. Distinct changes land on distinct codes.
4. Frame pair C (almost nothing moves): output (0.05, 0.08) sits near the centre, all distances 0.91 to 1.09, yet code 1 must still be chosen. Every transition is forced into one of 8 actions.

**Predict:** Why not give the LAM 1024 action codes, like the tokenizer, so it can describe changes more precisely?

*Answer:* Genie's appendix reports a benefit from more codes, but at the cost of reduced playability for human and AI agents. A person cannot learn the meaning of hundreds of buttons, and a wide bottleneck lets the code describe much more of the next frame's content rather than a small set of consistent controls. The paper picked $|A| = 8$ to permit human playability and enforce controllability.

Should the LAM read raw pixels or the tokenizer's tokens? Genie tried both (Table 2). With token input, FVD was slightly better on Platformers, the 30,000 hour game set (38.8 vs 40.1), but much worse on Robotics (257.8 vs 136.4). Robotics is the paper's second dataset: about 130k robot demonstrations from Google's RT-1 project plus simulation data and 209k more real robot episodes, all used as plain video with the actions thrown away. With token input, controllability was lower in both. The authors conclude that tokenization loses some motion information, so the LAM reads pixels.

Controllability is measured with $\Delta_t\mathrm{PSNR}$. Peak signal-to-noise ratio (PSNR) compares two images. Take the mean squared error (MSE) between their pixels, divide the largest possible pixel value squared, $\mathrm{MAX}^2$, by it, and take 10 times the base-10 log of that ratio. That 10 log10 scale is the decibel, so higher means closer, and halving the error adds about 3 dB. Generate frame $t$ twice from the same start: once with latent actions inferred from the real video ($\hat x_t$) and once with random latent actions ($\hat x'_t$). If actions matter, the random-action video should drift further from the truth. Genie reports $t = 4$.

$$
\Delta_t\mathrm{PSNR} = \mathrm{PSNR}(x_t, \hat x_t) - \mathrm{PSNR}(x_t, \hat x'_t), \qquad \mathrm{PSNR} = 10 \log_{10} \frac{\mathrm{MAX}^2}{\mathrm{MSE}}
$$
*Delta t PSNR is the PSNR of the inferred-action frame against the truth minus the PSNR of the random-action frame, where PSNR is 10 times log base 10 of MAX squared over the mean squared error.*

Worked toy with pixels in [0, 1] (MAX = 1): if the inferred-action frame has MSE 0.004 against the truth, PSNR is $10\log_{10}(250) = 23.98$ dB. If the random-action frame has MSE 0.006, PSNR is 22.22 dB. So $\Delta_4\mathrm{PSNR} = 1.76$ dB, in the range Genie reports (1.91 for its pixel-input LAM on Platformers).

Do the codes mean anything? The authors found each latent action kept a consistent meaning across very different prompts, "akin to learning the buttons on a new controller". On robot videos, three latent actions each produced one consistent motion (down, up and left) from three different starting frames. In CoinRun, a procedurally generated platformer from the Procgen benchmark where the agent runs to reach a coin, a frozen LAM labelled expert videos with latent actions, a policy learned to predict them, and a small labelled set mapped latent to real actions; this matched an oracle behavioural cloning agent with as few as 200 expert samples. Behavioural cloning trains a policy by supervised learning to copy an expert's actions; the oracle is given the true expert actions, so it is the upper bound.

**Quiz:** A model's $\Delta_t\mathrm{PSNR}$ is close to 0. What does that tell you?
A. The video quality is very high
B. The tokenizer failed to reconstruct frames
C. The model is perfectly controllable
D. Random actions produce frames about as close to the truth as inferred actions, so the actions barely control the output

*Answer:* D. Random actions produce frames about as close to the truth as inferred actions, so the actions barely control the output. If swapping the true latent actions for random ones does not change how far the prediction lands from the real frame, the model is mostly ignoring the action input. High controllability shows up as a large positive gap.

**Quiz:** Which part of the latent action model is still used when a person plays Genie?
A. The encoder, to infer actions from the player's screen
B. The decoder, to render each frame
C. Only the VQ codebook, indexed by the integer the player chooses
D. Nothing; the dynamics model takes raw keyboard codes

*Answer:* C. Only the VQ codebook, indexed by the integer the player chooses. Apart from the VQ codebook, the entire LAM is discarded at inference. The player's integer in [0, 8) selects a code vector, whose embedding conditions the dynamics model.

## Lesson 4: The dynamics model: next-frame tokens with MaskGIT

The **dynamics model** is a decoder-only MaskGIT transformer (built from ST blocks). MaskGIT, recalled in detail below, fills in a fully masked grid of tokens over a few parallel steps. At each step it reads the tokens of all earlier frames $z_{1:t-1}$ and the latent actions $\tilde a_{1:t-1}$ and predicts the token grid of the next frame $\hat z_t$. Because the temporal attention is causal, one forward pass over a 16-frame training clip produces predictions for frames 2 to 16 at once, trained with cross-entropy against the real tokens: the loss is minus the log of the probability the model gave each real token.

Two details from the paper matter. First, actions enter as **additive embeddings**: the action's embedding vector is added to the token embeddings rather than being concatenated as an extra token; the authors found this improved controllability. Second, during training the input tokens are randomly masked: a rate r is drawn uniformly between 0.5 and 1, and each token is hidden independently with probability r (a Bernoulli trial), so the model practises filling in heavily masked frames, which is exactly what it does when generating.

Recall MaskGIT (Chang et al., 2022): instead of predicting tokens one by one in raster order, start with every token of the frame masked. Each iteration predicts all masked tokens in parallel, keeps the most confident ones, and re-masks the rest. The number left masked after iteration $t$ out of $T_{\text{it}}$ total iterations follows a schedule; the cosine schedule worked best in the MaskGIT ablations.

$$
n_t = \left\lceil \cos\!\left(\frac{\pi}{2}\cdot\frac{t}{T_{\text{it}}}\right) N \right\rceil
$$
*N is the number of tokens per frame. Few tokens are committed early, when the model knows little; more are committed once context has filled in.*

**Animation: Cosine unmasking of one 256-token frame in 8 iterations**
1. Our toy frame has 16 x 16 = 256 tokens. Before iteration 1 every token is masked.
2. Early iterations are cautious: only 4 tokens kept after iteration 1, then 15 and 24. These are the positions the model is most confident about, such as static background.
3. Once context is filled in, each step commits more: 31, 39, 45, 48. Every iteration is one full forward pass of the dynamics model.
4. Iteration 8 commits the last 50 tokens. 8 passes generated 256 tokens; token-by-token decoding would need 256 passes. Genie itself uses 25 MaskGIT steps per frame with temperature 2.

**Animation: Playing Genie frame by frame**
1. A single prompt image (a sketch, a photo, a generated image) is encoded into the first token grid z1.
2. The player chooses latent action a1, an integer in 0 to 7. The dynamics model runs 25 MaskGIT iterations to produce z2.
3. The new tokens are decoded back into pixels and shown to the player.
4. The loop repeats. z2 joins the context, which is how predictions feed back in. Changing the actions from the same start yields a different trajectory.

```
def play(prompt_image, choose_action, n_frames, steps=25, temp=2.0):
    z = [tokenizer.encode(prompt_image)]        # 1 x H' x W' token grid
    a = []
    for t in range(1, n_frames):
        a.append(lam_codebook[choose_action()])  # integer 0..7 -> embedding
        z_next = all_masked_like(z[0])
        for i in range(steps):                   # MaskGIT refinement
            logits = dynamics(z + [z_next], a)   # ST-transformer, causal in time
            z_next = keep_most_confident(logits, z_next, step=i, temp=temp)
        z.append(z_next)
        yield tokenizer.decode(z)[-1]            # pixels for the new frame
```
*Simplified inference loop (pseudocode; helper names are illustrative). The real model also limits context to 16 frames.*

Scale: the scaling study trained dynamics models from 40M to 2.7B parameters, and final training loss fell consistently with size; larger batches also helped. The final Genie dynamics model has 10.1B parameters, trained with batch size 512 for 125k steps on 256 TPUv5p chips (Google's tensor processing units, accelerators built for neural network math), for 10.7B parameters in total with the tokenizer and LAM, trained on 942B tokens.

> **warn:** Generating a frame is not one forward pass. Each frame costs a full MaskGIT loop (25 passes in Genie) over a context that grows with every frame. The paper's own limitations: Genie runs at around 1 FPS and is limited to 16 frames of memory.

**Quiz:** Why does Genie train the dynamics model with masking rates drawn between 0.5 and 1 rather than always masking just the last frame completely?
A. To make training cheaper by skipping tokens
B. Because MaskGIT decoding starts from a heavily masked frame and refines partially filled ones, so training must cover many masking levels
C. To hide the latent actions from the model
D. To make the tokenizer's codebook smaller

*Answer:* B. Because MaskGIT decoding starts from a heavily masked frame and refines partially filled ones, so training must cover many masking levels. At inference each frame goes from fully masked to fully filled through intermediate states. Training on a range of masking rates teaches the model to predict masked tokens from the partial context it will see at every iteration.

**Quiz:** Generating 16 frames from one prompt frame with 25 MaskGIT steps per frame needs how many dynamics forward passes?
A. 16
B. 25
C. 375
D. 400

*Answer:* C. 375. The prompt frame is given, so 15 new frames are generated, each needing 25 passes: 15 x 25 = 375. This sequential cost is likely a big reason the original Genie ran near 1 FPS.

## Lesson 5: Rollout drift and diffusion game engines

Training uses **teacher forcing**: the context frames are real. Playing uses **autoregressive** rollout: the context is the model's own earlier outputs. Small mistakes in frame 5 become inputs for frame 6, and the model was never trained on its own mistakes, a train and test mismatch called exposure bias. GameNGen (Valevski et al.) shows this directly: without a fix, quality degrades fast after 20 to 30 steps.

A simplified model makes the dynamics visible. Let $e_t$ be the error at step $t$. Each step adds a fresh error $\epsilon$, and existing error is multiplied by a factor $\rho$: $\rho > 1$ means the model amplifies its own mistakes, $\rho < 1$ means it partially corrects them.

$$
e_{t+1} = \rho\, e_t + \epsilon \quad\Rightarrow\quad e_t = \epsilon\,\frac{\rho^t - 1}{\rho - 1}, \qquad \lim_{t\to\infty} e_t = \frac{\epsilon}{1-\rho}\ \text{ if } \rho < 1
$$
*A toy linear model of error accumulation, not a fitted curve from any paper. Each step scales the old error by rho and adds epsilon; the closed form is a geometric series, and when rho is below 1 the error levels off at epsilon over 1 minus rho.*

Where the closed form comes from: start with no error. After one step $e_1 = \epsilon$, after two $e_2 = \rho\epsilon + \epsilon$, and after $t$ steps $e_t = \epsilon(1 + \rho + \dots + \rho^{t-1})$. That geometric series sums to $\epsilon(\rho^t - 1)/(\rho - 1)$. If $\rho < 1$, $\rho^t$ shrinks toward 0, so the error stops growing at $\epsilon/(1-\rho)$; if $\rho > 1$, $\rho^t$ grows without limit.

**Predict:** With per-step error 0.02, compare amplification 1.07 and correction 0.91. Roughly how big is the error after 30 frames in each case?

*Answer:* With $\rho = 1.07$: $0.02 \times (1.07^{30} - 1)/0.07 = 1.89$, almost 100 times the one-step error and still growing exponentially. With $\rho = 0.91$: $0.209$, close to its ceiling $0.02/0.09 = 0.222$. The per-step error is the same; what decides long rollouts is whether errors are amplified or damped.

**Animation: Autoregressive error over a 30-frame rollout**
1. rho = 1.07, eps = 0.02: error is 0.28 after 10 frames and 1.89 after 30. Teacher-forced metrics would only ever show the flat 0.02 line.
2. Halving the per-step error (eps = 0.01) only halves the curve, to 0.94 at frame 30. A better one-step model delays drift but does not stop it.
3. Make the model correct its errors (rho = 0.91): error levels off near eps/(1 - rho) = 0.22 (0.209 at frame 30). As an analogy, this is the goal of noise augmentation.

The fix for drift comes from GameNGen, which is built on a diffusion model, so first, what that is. In training, Gaussian noise of a random strength is added to a clean example and the network learns to undo it, predicting the noise or the clean example. To generate, it starts from pure noise and applies the network repeatedly; each pass is one **denoising step** that removes some noise. Stable Diffusion, an open text-to-image model, is a *latent* diffusion model: it denoises the compressed latents of an autoencoder instead of pixels, and a text prompt steers it through cross-attention, attention whose queries come from the image and whose keys and values come from the text.

GameNGen's fix is **noise augmentation**. It repurposes Stable Diffusion v1.4 as a next-frame model for DOOM: past frames are encoded into latents and concatenated to the noisy latent channels, and each key press is embedded as a token that replaces the text cross-attention. During training, the context latents are corrupted with Gaussian noise of a random level (up to 0.7, in 10 buckets), and the level is given to the model. The network learns to repair imperfect context, which is what it will see in its own rollouts.

GameNGen's training data came from an agent learning to play with proximal policy optimization (PPO), a standard RL algorithm that improves the policy in small steps, clipped so each update stays close to the last policy; its play was recorded throughout training (70M examples). It conditions on the last 64 frames and actions, a little over 3 seconds. Results from the paper: next-frame PSNR 29.43 (similar to lossy JPEG at quality 20 to 30) and FVD 114.02 over 16 frames. Human raters picked the real game only 58% to 60% of the time on short clips, and 50% for clips taken after 5 to 10 minutes of generation.

**Animation: GameNGen per-frame latency on one TPU-v5**
1. The paper measures 10 ms per denoiser step and 10 ms for the auto-encoder. With 4 steps of DDIM (denoising diffusion implicit models), a sampler that needs few denoising steps, a frame costs 50 ms, so the engine runs at 20 frames per second.
2. A distilled model, a student trained to match the multi-step result in one step, needs 20 ms, or 50 FPS, but the paper reports some quality cost, so the main results use 4 undistilled steps (which scored about the same as 20 or more).

**DIAMOND** (Alonso et al., 2024; DIffusion As a Model Of eNvironment Dreams) is a diffusion world model that denoises the pixels directly, with no autoencoder, used to train RL agents. The authors argue that discrete latent tokens can drop small visual details that matter for control; in imagined frames from a token-based world model, they show enemies drawn as rewards and rewards as enemies. It is built on EDM (Karras et al., 2022, named after its paper, Elucidating the Design Space of Diffusion-Based Generative Models), which scales the network's input and training target with the noise level, so under heavy noise it effectively predicts the clean frame rather than the noise. It stayed stable even with very few denoising steps, where a version built on DDPM (denoising diffusion probabilistic models, the original recipe that predicts the noise) suffered compounding error.

It uses 3 denoising steps at 64x64 and reached a mean human-normalized score (HNS) of 1.46 on Atari 100k. Atari 100k is 26 Atari games where the agent may take only 100k actions, about 2 hours of human play, and HNS is the agent's score minus a random agent's, divided by a human's score minus a random agent's, so 1 means human level. That was then the best for agents trained entirely in a world model.

DIAMOND also scaled to Counter-Strike: Global Offensive: a 381M-parameter model trained on 87 hours of human gameplay of one map runs at about 10 Hz on an RTX 3090. The authors note its limited memory: looking at a wall can make it forget the current state and invent a new weapon or area.

> **tip:** Three ways to represent the next frame: **discrete tokens plus a masked transformer** (Genie), **continuous autoencoder latents plus diffusion** (GameNGen, and per its blog post, Genie 2), or **raw pixels plus diffusion** (DIAMOND). All three are autoregressive over frames, so all must fight drift and limited memory.

**Quiz:** GameNGen without noise augmentation degrades after about 20 to 30 frames even though its single-frame quality is good. Which fix targets the cause?
A. Train longer with teacher forcing on clean context frames
B. Use more DDIM sampling steps per frame
C. Corrupt the context frames with noise during training and tell the model the noise level
D. Increase the output resolution

*Answer:* C. Corrupt the context frames with noise during training and tell the model the noise level. The cause is a train and test mismatch: clean context in training, imperfect self-generated context in play. Noise augmentation trains the model to correct damaged context, the toy equivalent of pushing rho below 1. More sampling steps improve each frame but do not teach correction.

**Quiz:** In DIAMOND's Boxing experiments, one denoising step gave a blurry opponent but three steps gave a crisp one. Why?
A. One step is not enough compute to render any sprite
B. The opponent's moves are uncertain, so a single step averages possible futures; iterating commits to one mode
C. The agent's own player is also blurry for the same reason
D. Blur is caused by the auto-encoder, not the denoiser

*Answer:* B. The opponent's moves are uncertain, so a single step averages possible futures; iterating commits to one mode. A one-step denoiser trained with an L2 loss (mean squared error) outputs the mean of all plausible next frames, which blurs when the future is multimodal, with several distinct likely outcomes (modes). The agent's own player stayed sharp because its action is known to the model. Multi-step sampling drives the sample toward one mode.

## Lesson 6: Measuring world models, and where Genie 2 and 3 go next

How do you score a world model? Per-frame PSNR against the real video punishes any plausible future that differs from the one recorded; GameNGen notes its rollouts diverge from ground truth mostly through small differences in movement speed. So papers report distribution-level video quality, controllability, and human judgements.

**Fréchet Video Distance (FVD)** (Unterthiner et al.) runs real and generated clips through an I3D network (Inflated 3D ConvNet: a video classifier built by inflating an image classifier's 2D filters into 3D so they also span time, trained on Kinetics, a dataset of YouTube clips of human actions). It fits a Gaussian to each set of feature vectors and measures the Fréchet distance between the two Gaussians, which adds how far apart their means are to how different their spreads are. Lower is better. Because the features come from whole clips, FVD is meant to reward plausible motion as well as frame quality, though in practice it leans on how individual frames look, and scores from different datasets, clip lengths and sample counts cannot be compared.

$$
\mathrm{FVD} = \lVert \mu_r - \mu_g \rVert_2^2 + \mathrm{Tr}\!\left(\Sigma_r + \Sigma_g - 2\left(\Sigma_r \Sigma_g\right)^{1/2}\right)
$$
*mu and Sigma are the mean and covariance of I3D features for real (r) and generated (g) clips. FVD is the squared distance between the means plus a trace term (trace: sum of the diagonal) that is zero when the covariances match.*

One-dimensional toy: real features with mean 0 and standard deviation 1, generated with mean 0.3 and a narrower standard deviation of 0.8 instead. In one dimension each covariance is just a variance $\sigma^2$, the square root of $\sigma_r^2\sigma_g^2$ is $\sigma_r\sigma_g$, and the trace term becomes $\sigma_r^2 + \sigma_g^2 - 2\sigma_r\sigma_g = (\sigma_r - \sigma_g)^2$. So the formula reduces to $(\mu_r - \mu_g)^2 + (\sigma_r - \sigma_g)^2 = 0.09 + 0.04 = 0.13$. A shifted mean and a too-narrow spread (less diversity) both add distance.

> **warn:** FVD alone cannot tell whether a model listens to actions. A model that ignores the controls but produces realistic clips can score well. That is why Genie pairs FVD with delta PSNR, and why its pixel-input LAM was chosen despite a slightly worse Platformers FVD (40.1 vs 38.8): its controllability was much higher (1.91 vs 1.33).

**Animation: GameNGen human study: how often raters picked the real game**
1. Raters saw the real game and the simulation side by side and had to pick the real one. 58% and 60% is only slightly better than the 50% of guessing.
2. Short clips taken after 5 to 10 minutes of generation were also at chance (50%). The authors add that they themselves, knowing the simulation's flaws, could often spot it within seconds of actually playing, so short-clip studies flatter interactive quality.

**Genie 2** (Google DeepMind blog) moves to rich 3D worlds from a single prompt image, played with keyboard and mouse. The blog describes it as an autoregressive latent diffusion model: an autoencoder produces latent frames, a large transformer dynamics model with a causal mask predicts them, and classifier-free guidance improves action controllability. That technique trains the model sometimes with the condition (here the action) dropped; at sampling time it makes both predictions and pushes the result further in the direction the condition points, which strengthens the action's effect. It can keep a world consistent for up to a minute (most shown examples last 10 to 20 s) and can re-render parts of the scene that went out of view. A distilled version plays in real time at reduced quality.

**Genie 3** (Google DeepMind blog) generates worlds from a text prompt that can be navigated in real time at 24 frames per second and 720p (1280 x 720 pixels), staying consistent for a few minutes, with visual memory reaching back about one minute. It adds *promptable world events*: text that changes the world mid-session, such as the weather or new objects. The blog stresses that this consistency is emergent, not built on an explicit 3D representation such as NeRFs (neural radiance fields: a network that maps a 3D point and viewing direction to colour and density) or Gaussian splatting (a scene stored as many small 3D Gaussian blobs), and lists limitations: a constrained action space, modelling multiple interacting agents, geographic accuracy for real places, text rendering, and sessions of minutes rather than hours.

**Animation: Stated frame rates**
1. Frames per second as each source states it: Genie about 1, GameNGen 20 on one TPU, DIAMOND's CS:GO model about 10 on an RTX 3090, Genie 3 24 in real time. Hardware and resolution differ, so this is not a benchmark.

> **key:** A video world model is three choices: how frames are represented (VQ tokens, continuous latents, or raw pixels), how actions enter (logged, learned latent codes, or text), and how the next frame is sampled (masked token decoding or diffusion). All of them pay for autoregression with drift and finite memory, and they are judged on fidelity (FVD, human studies) and on control (delta PSNR).

**Quiz:** You train two models on the same data. Model X has FVD 80 and delta PSNR 0.1; model Y has FVD 90 and delta PSNR 1.8. You want a playable environment. Which do you pick and why?
A. X, because lower FVD always means a better world model
B. Neither, FVD under 100 means both are unusable
C. Y, because X's actions barely change its output, so it is a good video model but a poor interactive one
D. X, because delta PSNR only matters for robotics

*Answer:* C. Y, because X's actions barely change its output, so it is a good video model but a poor interactive one. A world model must respond to actions. X generates slightly more realistic clips but random actions make almost no difference to its output. Y trades a little fidelity for strong control, the same tradeoff Genie made when choosing a pixel-input LAM.

**Quiz:** A team wants to train an RL agent for an Atari game cheaply using imagined experience, and they can collect actions and rewards by playing. Which approach fits best?
A. A model-based RL world model trained on their own action-labelled transitions, such as DreamerV3 or DIAMOND
B. A Genie-style model trained on unlabelled internet video, since labels are unnecessary
C. A text-to-video model prompted with the game's name
D. No world model: imagined experience cannot train agents

*Answer:* A. A model-based RL world model trained on their own action-labelled transitions, such as DreamerV3 or DIAMOND. When actions and rewards are available, action-conditioned world models built for RL (DreamerV3's latent imagination, DIAMOND's diffusion model with an Atari 100k mean HNS of 1.46) are the direct fit. Genie's latent actions solve a different problem: learning control from video with no labels.

## Sources

- [Bruce et al., Genie: Generative Interactive Environments (2024)](https://arxiv.org/abs/2402.15391)
- [Ha and Schmidhuber, World Models (2018)](https://arxiv.org/abs/1803.10122)
- [Hafner et al., Mastering Diverse Domains through World Models (DreamerV3)](https://arxiv.org/abs/2301.04104)
- [Valevski et al., Diffusion Models Are Real-Time Game Engines (GameNGen)](https://arxiv.org/abs/2408.14837)
- [Alonso et al., Diffusion for World Modeling: Visual Details Matter in Atari (DIAMOND)](https://arxiv.org/abs/2405.12399)
- [Chang et al., MaskGIT: Masked Generative Image Transformer](https://arxiv.org/abs/2202.04200)
- [Unterthiner et al., Towards Accurate Generative Models of Video: A New Metric and Challenges (FVD)](https://arxiv.org/abs/1812.01717)
- [Google DeepMind, Genie 2: A large-scale foundation world model](https://deepmind.google/discover/blog/genie-2-a-large-scale-foundation-world-model/)
- [Google DeepMind, Genie 3: A new frontier for world models](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/)
