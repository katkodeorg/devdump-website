# Vision-language-action models: RT-2, OpenVLA and pi0

How a vision-language model becomes a robot policy: actions as 256-bin tokens (RT-2, OpenVLA), compressed DCT tokens (FAST), and flow-matching action chunks (pi0).

Applied AI · Advanced · 5 lessons · about 68 minutes · https://devdump.katkode.com/courses/vision-language-action-models

Why it matters: VLAs extend a VLM with action heads, pi0 using flow matching.

Prerequisites: [Vision-language models for reading images](https://devdump.katkode.com/courses/vlm-reading-images.md), [Flow matching and rectified flow](https://devdump.katkode.com/courses/flow-matching-rectified-flow.md)

## What you will learn

- Explain how RT-2 and OpenVLA turn a continuous action into one discrete token per dimension and back
- Compute bin indices, token ids and the worst-case quantization error of a binned action
- Explain why per-step tokens struggle at high control rates and how FAST's DCT plus BPE fixes it
- Trace pi0's flow-matching action expert as it denoises an action chunk with Euler steps
- Choose between per-step control, chunk execution and temporal ensembling for a given robot

## Lesson 1: From a VLM that describes to a VLA that acts

A **robot policy** maps an observation (camera images, often the robot's joint angles) and a task instruction to an **action**: the command sent to the robot's controller at each control step. Policies trained from scratch on robot **demonstrations**, recordings of a person teleoperating (remotely driving) the robot through the task, only know what those demonstrations show. Demonstrations are slow and expensive to collect, so such policies tend to break on new objects, new backgrounds and new phrasings of the instruction.

A **vision-language model** (VLM) already handles new objects and phrasings, because it was trained on web-scale image and text data. Recall the recipe: a vision encoder turns the image into patch embeddings, a projector maps them into the language model's embedding space, and the LLM reads them like words. RT-2 (Robotics Transformer 2, Brohan et al., 2023, from Google DeepMind) asked: what if the answer the VLM writes is the robot's next move? The authors called the result a **vision-language-action model** (VLA).

RT-2 fine-tunes two existing Google vision-language models, PaLI-X (5B and 55B parameters) and PaLM-E (12B; the E stands for embodied: a PaLM language model that also reads images and robot sensor data), on robot data phrased as visual question answering: the prompt is "Q: what action should the robot take to [task instruction]? A:" and the target answer is a string of action tokens. An action token is a vocabulary entry that stands for one of 256 value ranges (bins) of one action number; lesson 2 shows how they are built. A key detail is **co-fine-tuning**: robot data is mixed with the original web data in each batch instead of fine-tuning on robot data alone, which the authors found generalizes better.

What is an action? RT-2's action is a 6-DoF (six degrees of freedom, one number per controllable quantity) displacement of the **end-effector** (the gripper at the tip of the arm): $\Delta x, \Delta y, \Delta z$ (how far to move along each axis) and three rotation deltas (turns about the x, y and z axes, often called roll, pitch and yaw), plus gripper extension and a terminate flag. Open X-Embodiment (a pooled robot dataset described below) and OpenVLA use the same idea as a **7-DoF** vector: 3 position, 3 rotation, 1 gripper (seven action numbers, not to be confused with a 7-joint arm such as the Franka).

The figure below shows OpenVLA (Kim et al., 2024), an open 7B VLA. Its image side uses two pretrained encoders. **DINOv2** is a vision transformer from Meta trained on images alone, without captions (self-supervised), so its features keep fine spatial detail. **SigLIP** is a CLIP-style encoder from Google trained to match images with their captions, using a sigmoid loss on each image-caption pair in place of CLIP's softmax over the batch, so its features capture what things are.

**Animation: OpenVLA: image and instruction in, 7 action tokens out**
1. The image passes through two pretrained vision encoders. Prismatic, the VLM OpenVLA starts from, concatenates DINOv2 features (spatial detail) and SigLIP features (semantics) for each patch.
2. A small 2-layer MLP projects the fused patch features into Llama 2's embedding space, where they sit next to the tokenized instruction.
3. The LLM decodes 7 tokens one after another with its ordinary next-token head. Nothing in the architecture is new: actions are just words from a reserved part of the vocabulary.
4. A de-tokenizer maps each token back to a continuous value and the robot executes it. OpenVLA reports about 6 Hz on one RTX 4090 in bfloat16 (16-bit floats that keep float32's exponent range) without inference speedups.

> **key:** A VLA is a VLM whose output vocabulary also contains actions. Predicting the robot's next move becomes one more question the model answers, so the whole web-pretrained network is reused for control.

Where does robot data come from? The **Open X-Embodiment** dataset pooled 60 existing datasets from 34 labs into one format, RLDS (Reinforcement Learning Datasets, a format that stores each episode as a sequence of steps): more than 1M real robot trajectories across 22 embodiments. A trajectory, also called an episode, is one recorded attempt at a task: the sequence of observations and actions. An embodiment is a distinct robot body, such as a different arm, gripper or camera setup. Actions are only **coarsely aligned**: each dataset is converted to a 7-DoF end-effector action and normalized separately, but coordinate frames are not aligned and values may be absolute or relative positions or velocities. OpenVLA curated 970k episodes from it (single-arm, end-effector control, at least one third-person camera).

Does it work? OpenVLA (7B) beats the closed RT-2-X (55B; RT-2 retrained on the Open X-Embodiment data) by 16.5% absolute task success across 29 evaluation tasks, with 7x fewer parameters. RT-2's authors are careful about what web data buys: generalization to novel objects and semantically varied instructions, while "the model's physical skills are still limited to the distribution of skills seen in the robot data".

> **warn:** Misconception: web pretraining teaches the robot new motions. It does not. Web knowledge helps decide *which* object and *where*; the motor skills themselves still come from robot demonstrations.

**Quiz:** In Open X-Embodiment, two robots receive the identical 7-number action vector. Why might they move very differently?
A. The 256-bin tokenizer uses a different vocabulary for each robot
B. Actions are normalized per dataset and frames and control modes (position vs velocity, absolute vs relative) are not aligned, so the same numbers mean different motions
C. Open X-Embodiment stores only images, so actions are re-estimated per robot
D. The model adds a robot-specific noise term at inference

*Answer:* B. Actions are normalized per dataset and frames and control modes (position vs velocity, absolute vs relative) are not aligned, so the same numbers mean different motions. The paper says the alignment is coarse: each dataset's actions are normalized separately and coordinate frames are not aligned, so an output is de-normalized differently per embodiment and the same vector can induce very different motions.

**Quiz:** During a robot task, RT-2 restricts decoding to valid action tokens only. What failure does this prevent?
A. The model running out of GPU memory
B. Cross-entropy loss becoming negative
C. The model answering with ordinary words that cannot be turned into a robot command
D. Image tokens being emitted as output

*Answer:* C. The model answering with ordinary words that cannot be turned into a robot command. RT-2 must output something executable. Constraining the output vocabulary to the 256 action tokens on robot prompts guarantees a parsable action, while the same model still answers normal vision-language questions with full text.

## Lesson 2: Binning: one 7-DoF action becomes seven tokens

An LLM can only emit tokens from a finite vocabulary, but robot actions are continuous. RT-2's answer, reused by OpenVLA, is **uniform binning**: each action dimension is discretized separately into one of **256 bins** of equal width between a lower bound $lo$ and an upper bound $hi$. A 7-DoF action becomes 7 integers in 0 to 255, and each integer is mapped to one token.

$$
w = \frac{hi - lo}{256},\qquad b = \operatorname{clip}\!\left(\left\lfloor \frac{a - lo}{w} \right\rfloor, 0, 255\right),\qquad \hat a = lo + \left(b + \tfrac12\right) w
$$
*Bin width w is the range hi minus lo split into 256 equal parts. Encode: b counts how many whole bins a sits above lo, clipped to 0 to 255. Decode: the center of bin b, lo plus (b plus one half) w. Inside the bounds the error is at most half a bin, w/2.*

Which tokens? PaLI-X has a token for every integer up to 1000, so RT-2 simply writes numbers, like "1 128 124 136 121 158 111 255" (terminate flag, six deltas, gripper). PaLM-E and Llama have no such tokens, so RT-2-PaLM-E and OpenVLA **overwrite the 256 least-used tokens**. In the Llama tokenizer those are the last 256 ids. With a 32,000-token vocabulary, OpenVLA's code maps bin $b$ to token id $31999 - b$, so ids 31744 to 31999 now mean actions.

Toy bounds for our example: positions $\Delta x, \Delta y, \Delta z$ in [-0.05, 0.05] m, rotations in [-0.25, 0.25] rad, gripper in [0, 1]. So $w$ is 0.000391 m for positions, 0.00195 rad for rotations and 0.0039 for the gripper. The action is $a = (0.012, -0.031, 0.004, 0.10, -0.02, 0.18, 1.0)$.

**Predict:** The gripper value is exactly 1.0, the upper bound. The formula gives floor((1.0 - 0)/0.0039) = 256. What happens, and what comes back after decoding?

*Answer:* Bin 256 does not exist, so the clip puts it in bin 255, the top bin. Decoding returns its center, $0 + 255.5 / 256 = 0.998$, an error of 0.00195: exactly half a bin. Values at or beyond the bounds always land in an edge bin.

**Animation: Encode and decode a 7-DoF action**
1. Columns in order: dx, dy, dz, droll, dpitch, dyaw, gripper. Positions are in meters, rotations in radians, the gripper is 0 (closed) to 1 (open). Each dimension is binned independently.
2. Bin each value. dx: (0.012 + 0.05) / 0.000391 = 158.7, floor 158. The gripper's 256 is clipped to 255.
3. Map each bin to a reserved token, id = 31999 - b. The LLM is trained to emit exactly these 7 ids, one per decode step.
4. Decode: token to bin to bin center. The robot receives these values, not the originals.
5. Quantization error (times 1000). Positions are off by at most 0.195 mm, rotations by at most 0.98 milliradians, the gripper by 1.95 thousandths: each is within half a bin.

> **tip:** Simplified: OpenVLA's released code first normalizes each dimension to [-1, 1] and places 256 evenly spaced bin *edges* (255 intervals), folding the top index into the last interval. The idea and the error bound are the same; the exact centers differ slightly.

How should $lo$ and $hi$ be chosen? RT-2 used the min and max of the data, according to the OpenVLA authors. OpenVLA instead uses the **1st and 99th percentiles** of each dimension, because a single outlier can stretch the interval and waste most bins. In a synthetic $\Delta x$ dataset (10,000 values, mostly within plus or minus 0.06 m) plus one outlier at 0.5 m, the middle 98% of the data lands in only 40 of the 256 bins under min-max bounds.

**Animation: Bin width for dx under different bounds**
1. Clean synthetic data spans [-0.06, 0.06] m, so a bin is 0.12 m / 256 = 0.47 mm wide.
2. One bad demonstration at 0.5 m stretches the min-max interval to 0.56 m: bins become 2.19 mm wide, almost 5 times coarser for every normal action.
3. Percentile bounds ignore the outlier: [-0.043, 0.042] m gives 0.33 mm bins. Values outside are clipped to the edge bins, which is rare by construction.

Training is plain next-token prediction with cross-entropy computed on the action tokens only. OpenVLA's findings: fine-tune the vision encoder too (freezing it hurt), and train for many epochs (27, until action-token accuracy passed 95%), unlike typical 1 to 2 epoch LLM runs. The full run took 64 A100s for 14 days.

To adapt to a new robot, OpenVLA uses **low-rank adaptation (LoRA)**, introduced by Hu et al. in 2021. It freezes each pretrained weight matrix $W$ and trains only an added update $\Delta W = BA$, where $B$ has $r$ columns and $A$ has $r$ rows, so the update has rank at most $r$ and far fewer numbers. For one 4096 x 4096 attention projection of Llama 2 7B at rank $r = 32$, that is 2 x 4096 x 32 = 262,144 trainable numbers instead of 16.8M, about 1.6%. With rank-32 adapters on all linear layers, OpenVLA's LoRA fine-tuning reached 68.2% success versus 69.7% for full fine-tuning, while training only 1.4% of the parameters, on a single A100 in 10 to 15 hours.

**Quiz:** A dimension has bounds [-0.05, 0.05] m and 256 uniform bins. For an action inside the bounds, what is the largest possible decoding error?
A. 0.39 mm, one full bin
B. 0.195 mm, half a bin
C. 0.05 m, half the range
D. Zero, because the token stores the exact value

*Answer:* B. 0.195 mm, half a bin. The bin width is 0.1 m / 256 = 0.39 mm. Decoding returns the bin center, so the worst case is a value at a bin edge: half a bin, 0.195 mm.

**Quiz:** Your dataset has a few teleoperation glitches with huge rotation values. Training with min-max bounds, the robot's wrist motions become jerky and imprecise. What is the most likely cause?
A. The glitches widened the interval, so normal rotations share very few, very wide bins
B. The LLM's vocabulary is too small to hold 256 tokens
C. Cross-entropy cannot be used for rotation dimensions
D. Binning rotations requires 512 bins by definition

*Answer:* A. The glitches widened the interval, so normal rotations share very few, very wide bins. Outliers set the min and max, so the bin width grows and most real actions collapse into a handful of bins. This is exactly why OpenVLA bins between the 1st and 99th percentiles.

## Lesson 3: Why per-step tokens break at 50 Hz, and how FAST compresses them

The **control frequency** is how many actions per second the robot's controller expects. Datasets in the FAST paper range from 5 Hz (BridgeData V2) and 15 Hz (DROID) to 50 Hz (bimanual, that is two-armed, shirt folding). BridgeData V2 is teleoperated demonstrations on a low-cost WidowX arm, mostly in toy kitchens; DROID (Distributed Robot Interaction Dataset) is about 76k Franka arm trajectories from 564 real scenes. ALOHA (A Low-cost Open-source Hardware System for Bimanual Teleoperation) is the two-arm rig that ACT, a chunking policy covered in lesson 5, was built on, and it records at 50 Hz. Per-step binning emits one token per action dimension per step, so the token rate grows linearly with frequency: $D \times f$ tokens per second for $D$ dimensions.

**Animation: Action tokens per second of robot motion**
1. One 7-DoF arm. Per-step binning needs 7 tokens per step: 35 tokens per second at 5 Hz, 140 at 20 Hz. Points are measured token counts per 1-second chunk from the FAST paper.
2. Two arms (14 dims) at 50 Hz: 700 tokens for one second of motion, the FAST paper's shirt-folding number. FAST stays between about 20 and 30 tokens per arm per second at every frequency (53 for this task).

Two problems follow. **Speed:** as a simple model, assume a 7B decoder takes 25 ms per token. Seven tokens then take 175 ms, capping control at 5.7 Hz; 14 dims cap it at 2.9 Hz, far from 50 Hz. (OpenVLA's measured 6 Hz, which also pays for the image prefix, is in the same range.) **Learning:** the FAST authors show something worse.

**Predict:** Sample one smooth trajectory at higher and higher rates and bin it into 256 bins. Then train an autoregressive model on the token sequences. What happens to the information carried by each new token as the rate goes up?

*Answer:* It shrinks toward zero. In a toy trajectory (the one in the DCT figure below, binned over [-1, 1]) the average jump between consecutive bins, a rough proxy for how much each new token adds, is 29 at 5 Hz, 3.1 at 50 Hz and 0.78 at 200 Hz, where 29% of tokens simply repeat the previous one. Next-token loss is then nearly minimized by copying, and the FAST paper reports exactly that: at high sampling rates the model ends up copying the first action.

FAST (Frequency-space Action Sequence Tokenization) fixes this by tokenizing a whole **action chunk** at once, compressed: the next $H$ actions together, for example $H = 50$ steps, one second at 50 Hz. Step 1: normalize each dimension with its 1st and 99th percentiles to [-1, 1]. Step 2: apply the **discrete cosine transform** (DCT, the transform inside JPEG) along time for each dimension. The DCT rewrites $N$ samples as a weighted sum of $N$ cosine waves, from flat to fast-wiggling; the weights are the coefficients. Smooth signals put almost all their energy (the sum of squared values) into a few low-frequency coefficients, the weights of the slow cosines.

$$
C_k = s_k \sum_{n=0}^{N-1} x_n \cos\!\left(\frac{\pi (2n+1) k}{2N}\right),\quad s_0 = \sqrt{1/N},\; s_{k>0} = \sqrt{2/N}
$$
*Orthonormal DCT-II of a length-N trajectory x: coefficient C_k sums x_n times a cosine with k half-periods across the window, scaled by s_k so each cosine has length 1. That scaling makes the transform exactly invertible and keeps total energy the same.*

**Animation: Where the energy of a smooth 50-step trajectory goes**
1. Trajectory: one dimension, 1 s at 50 Hz, x(t) = 0.6 sin(pi t) + 0.3 t - 0.2 in normalized units. 50 samples go in, 50 coefficients come out; these are the first 10.
2. The first 3 coefficients hold 98.84% of the energy. The other 47 together hold about 1.2%.

Step 3: **scale and round** each coefficient $C$: $\bar C = \operatorname{round}(\gamma C)$ with $\gamma = 10$ (FAST's default). This is the only lossy step; small coefficients become 0. Our trajectory keeps 7 nonzero integers out of 50, and reconstructing with the inverse DCT gives an RMS error of 0.014 in normalized units. Step 4: flatten the $D \times H$ integer matrix ($D$ action dimensions by $H$ coefficients, one per time step) **low frequencies first, interleaving dimensions**, and compress it with **byte-pair encoding (BPE)** using a vocabulary of 1024 tokens. This is the algorithm behind most LLM tokenizers: it repeatedly replaces the most frequent adjacent pair of symbols with a new symbol. Here it merges runs of zeros and common coefficient patterns into single tokens.

**Animation: Quantized DCT coefficients for a 2-dim chunk**
1. Dimension 1 is the trajectory above; dimension 2 is 0.5 cos(pi t) - 0.1. After round(10 C), dim 1 has 7 nonzero values and dim 2 has 2, out of 50 each. Columns past C9 are all zero.
2. FAST flattens column by column: C0 of every dim, then C1 of every dim, and so on, giving 23, -6, -7, 25, -13, 0, ... The overall shape of the motion is predicted first.
3. After position 17 of 100 every value is zero. BPE turns this sparse sequence into a few dense tokens; the naive scheme would need 100 tokens for these 2 dims.

> **key:** FAST spends tokens on information, not on time steps. Across datasets from 5 Hz to 50 Hz it produced roughly 30 tokens per arm per 1-second chunk, so the token count tracks the complexity of the motion rather than the control rate.

pi0, a VLA from the company Physical Intelligence that lesson 4 covers, normally generates actions with flow matching, a close cousin of diffusion; the FAST paper calls it diffusion pi0 and trains a variant, pi0-FAST, that emits FAST tokens one by one instead. Results reported by the FAST authors: an autoregressive pi0 trained with FAST matches the diffusion version of pi0 while training up to 5x faster, and in DROID evaluations it followed language instructions more closely. The cost is inference: about 750 ms per chunk (30 to 60 tokens through the full 2B backbone) versus under 100 ms for diffusion pi0. They also released **FAST+**, a universal BPE vocabulary trained on 1M real robot action trajectories.

**Quiz:** Which step of the FAST pipeline loses information?
A. The DCT, because it drops high frequencies
B. Byte-pair encoding, because it merges tokens
C. Scaling and rounding the DCT coefficients
D. Column-first flattening

*Answer:* C. Scaling and rounding the DCT coefficients. The orthonormal DCT is exactly invertible and BPE is lossless. Rounding the scaled coefficients to integers is where small coefficients become zero; the scale gamma trades compression against reconstruction error.

**Quiz:** A bimanual robot (14 action dims) runs at 50 Hz. How many tokens does per-step 256-bin tokenization need for a 1-second chunk?
A. 50
B. 350
C. 700
D. 3,584

*Answer:* C. 700. 14 dims x 50 steps = 700 tokens, matching the FAST paper's shirt-folding row. FAST needed about 53 for the same chunk.

## Lesson 4: pi0: denoising a whole action chunk with flow matching

Tokens are not the only way out of the VLM. pi0 (Black et al., 2024) keeps actions **continuous** and generates an **action chunk** $A_t = [a_t, \dots, a_{t+H-1}]$ of $H = 50$ future actions per inference, enough for dexterous control at up to 50 Hz. Why not just regress the chunk with mean squared error? Because demonstrations are **multimodal** (their distribution has several separate peaks, called modes): at the same state, one demonstrator goes left around an obstacle and another goes right.

**Predict:** Half the demonstrations do chunk R = (0.6, 0.8), half do chunk L = (-0.6, -0.8), from the same observation. A network trained with mean squared error to output one chunk will predict what?

*Answer:* The mean, (0, 0): a motion no demonstrator ever made, straight into the obstacle. A generative model instead learns the distribution and samples one mode (regression still works when demonstrations agree: ACT, covered in lesson 5, regresses chunks with a conditional variational autoencoder that picks one style per episode). Diffusion Policy (Chi et al., 2023), which generates robot actions with a denoising diffusion model, made this argument for robot policies, and pi0 uses flow matching for the same reason: the network learns a velocity, the direction a noisy chunk should move to become a real one, and generation starts from pure noise at tau = 0 and takes small steps along that velocity, called Euler steps, until tau = 1.

Architecture: pi0 is one transformer with **two sets of weights**. Images and the language prompt go through a VLM backbone initialized from **PaliGemma** (3B), Google's open VLM: a SigLIP image encoder feeding a Gemma 2B language model. The robot state $q_t$ (joint angles) and the noisy action tokens (usually joint targets, zero-padded to one shared size for robots with fewer joints) go through a smaller **action expert** (about 300M parameters, width 1024) initialized from scratch, for 3.3B in total. The two experts interact only through self-attention. Self-attention computes a key and a value vector for every token, and each token reads the others through them. When a token's inputs never change, its keys and values can be computed once and stored (a KV cache); the figure below relies on this.

**Animation: pi0 inference: cache the prefix, run the expert 10 times**
1. Images and prompt run once through the VLM. Their attention block cannot see the later blocks, so their keys and values can be cached. 14 ms image encoders plus 32 ms prefix pass on an RTX 4090.
2. Start from Gaussian noise for the whole 50-step chunk at tau = 0. The action expert reads the noisy chunk and the state, attends to the cached prefix, and outputs a velocity for every action.
3. An Euler step moves the chunk along the velocity and tau grows by 0.1. Only the small expert reruns: 10 passes take 27 ms in total.
4. At tau = 1 the chunk is the predicted 50 actions. Total on-board inference: 73 ms for up to 1 s of motion at 50 Hz.

pi0's attention mask has three blocks: [images, language], [state], [noisy actions]. Attention is bidirectional within a block and cannot look at later blocks. The first block cannot see the new robot inputs, which keeps it close to PaliGemma's pretraining; the state block is fixed across denoising steps, so its keys and values are cached too.

$$
A^\tau = \tau A + (1-\tau)\epsilon,\quad \epsilon \sim \mathcal N(0, I),\qquad \mathcal L = \big\| v_\theta(A^\tau, o) - (A - \epsilon) \big\|^2
$$
*Training (pi0's convention: tau = 0 is pure noise, tau = 1 is data). The chunk at level tau mixes A and noise epsilon in proportions tau and 1 - tau, so its rate of change in tau is A - epsilon: the target v_theta learns by squared error. pi0 draws tau from a beta distribution that favors noisy tau.*

$$
A^{\tau+\delta} = A^{\tau} + \delta\, v_\theta(A^{\tau}, o),\qquad \delta = 0.1 \;(10 \text{ steps})
$$
*Inference: forward Euler from noise at tau = 0 to an action chunk at tau = 1.*

Toy: a chunk of $H = 2$ one-dimensional actions and two equally likely demonstrated chunks, $R = (0.6, 0.8)$ and $L = (-0.6, -0.8)$. Instead of a trained network we use the exact velocity field for this data, the field a perfectly trained $v_\theta$ would output. It averages each mode's direction, weighted by how likely that mode is to have produced the current noisy chunk. Here is where it comes from. If the noisy chunk $x$ came from mode $A_i$, then $x$ is $\tau A_i$ plus $(1-\tau)$ times the noise $\epsilon$. Solving for the noise gives $\epsilon = (x - \tau A_i)/(1-\tau)$, and the velocity toward that mode, $A_i - \epsilon$, simplifies to $(A_i - x)/(1-\tau)$. Given $A_i$, $x$ is Gaussian around $\tau A_i$ with standard deviation $1-\tau$, so mode $i$'s weight is that Gaussian density, normalized so the two weights sum to 1:

$$
v(x, \tau) = \sum_{i \in \{R, L\}} w_i \frac{A_i - x}{1-\tau},\qquad w_i \propto \exp\!\left(-\frac{\|x - \tau A_i\|^2}{2(1-\tau)^2}\right)
$$
*The exact velocity: each mode's straight-line velocity, A_i minus x over 1 minus tau, averaged with weights w_i proportional to the Gaussian likelihood that x came from mode i. A weight shrinks fast as x moves away from tau times A_i.*

**Animation: Ten Euler steps turn noise into one mode**
1. tau = 0: the noise sample is (0.25, 0.10). Both modes are equally plausible, so v = mean of modes minus x, pointing toward (0, 0).
2. tau = 0.2 after two steps: the chunk drifts slightly toward 0, but R is already a bit more likely because the sample started on R's side.
3. tau = 0.4: R's weight rises to 0.589 and the second action's velocity turns positive.
4. tau = 0.6: the decision is being made. R's weight is 0.811 and both velocities now point toward R.
5. tau = 0.7: committed. R's weight is 0.991, and the 1/(1 - tau) factor makes the velocity large so the remaining steps can cover the distance.
6. tau = 0.8 and 0.9: with all weight on R, the path is a straight line to R at constant velocity (1.303, 1.971).
7. tau = 1: the chunk is exactly R = (0.6, 0.8). Both actions in the chunk come from the same mode. Simplified: a real network only approximates this field, so the final chunk lands near, not exactly on, a demonstrated chunk.

Other noise samples choose differently: starting from (-0.3, 0.2) the same 10 steps end at L, and from (0.05, -0.02) they end at R. The randomness lives in the initial noise; the integration then commits to one consistent chunk, the property Diffusion Policy calls **temporal action consistency**.

> **key:** pi0 replaces "decode 7 tokens per step" with "run a 300M expert 10 times per chunk". Cost per chunk is fixed by the chunk length H, not by the number of action dimensions, and the output is continuous.

**Quiz:** In the toy, you replace the 10 Euler steps with a single step of size 1 from tau = 0. What chunk comes out of the noise sample (0.25, 0.10)?
A. (0.6, 0.8), the R mode
B. (-0.6, -0.8), the L mode
C. (0.25, 0.10), unchanged
D. (0, 0), the average of the modes

*Answer:* D. (0, 0), the average of the modes. At tau = 0 both weights are 0.5, so v = (mean of modes) - x and x + v is the mean, (0, 0). One big step reproduces the regression failure; several small steps let the weights sharpen before the chunk moves far.

**Quiz:** Why does pi0 prevent the image and language tokens from attending to the state and noisy-action tokens?
A. So the prefix's keys and values stay valid across all 10 denoising steps and the prefix stays close to the VLM's pretraining
B. Because PaliGemma cannot process more than 256 tokens
C. To make the action expert bidirectional
D. Because flow matching requires a causal mask over time steps

*Answer:* A. So the prefix's keys and values stay valid across all 10 denoising steps and the prefix stays close to the VLM's pretraining. If the prefix could see the noisy actions, its keys and values would change every step and could not be cached. The paper also states the mask minimizes distribution shift from PaliGemma's pretraining.

## Lesson 5: Running action chunks in the control loop

Predicting chunks is older than VLAs. **ACT** (Action Chunking with Transformers, Zhao et al., 2023) predicts the next $k$ actions from each observation instead of one. Every $k$ steps the policy observes, predicts $k$ actions and executes them, a $k$-fold reduction in the task's effective horizon (the number of decisions the policy makes during the task: with chunks it decides only once every $k$ steps). That mitigates **compounding errors**, where small mistakes push the robot into states the demonstrations never covered.

In ACT's ablation (an experiment that changes one design choice and keeps the rest fixed), success rose from 1% at $k = 1$ to 44% at $k = 100$, then tapered at larger $k$ (close to **open-loop**: executing actions without looking at new observations). Diffusion Policy names the knobs: observe $T_o$ steps, predict $T_p$ steps, execute $T_a$ steps before replanning. Its authors found $T_a = 8$ best for most tasks: longer gives consistent actions, but too long reacts slowly to surprises.

**Animation: One second of control: per-step tokens vs a pi0 chunk**
1. OpenVLA as released in 2024: one inference (7 decoded tokens) per action, about 6 Hz on an RTX 4090. Six actions in the first second.
2. pi0 on a 50 Hz robot: a 73 ms inference yields 50 actions; 25 are executed (0.5 s), then it replans. Simplified: drawn as infer-then-execute; the paper does not detail any overlap.
3. Side by side: about 6 actions in the first second versus about 43 here (the robot's rate is 50 Hz), because one 73 ms inference (prefix plus 10 expert passes) yields 50 actions instead of one decode yielding one.

Executing a chunk open-loop means new observations arrive abruptly every $k$ steps, which can cause jerky motion. ACT's fix is **temporal ensembling**: query the policy at every step, so several overlapping chunks each hold a prediction for the current step, and average them with exponential weights.

$$
a_t = \frac{\sum_i w_i A_t[i]}{\sum_i w_i},\qquad w_i = \exp(-m\, i)
$$
*A_t[i] is the i-th prediction for step t, with i = 0 the oldest. Each gets weight exp(-m i), so older predictions count more, and the executed action is their weighted average. A smaller m flattens the weights, so new observations are incorporated faster.*

**Animation: Temporal ensembling of 4 predictions for one step**
1. Four overlapping chunks each predicted the gripper's x position for this step (illustrative values, in meters): 0.40, 0.44, 0.47, 0.52.
2. Normalized weights with m = 0.5 (illustrative): 0.455, 0.276, 0.167, 0.102. The oldest prediction counts most, so the executed value, 0.435, moves smoothly.

> **warn:** Temporal ensembling is not a universal upgrade. The pi0 authors tried it early and found it hurt performance, so pi0 executes chunks open-loop: 16 actions then replan on 20 Hz robots (every 0.8 s), 25 actions on 50 Hz robots (every 0.5 s).

Putting the three action heads side by side:

- **Per-step binning** (RT-2, OpenVLA): simplest, reuses the LM head unchanged, easy LoRA fine-tuning. Token count grows with dimensions and frequency, so it fits low-rate control.
- **FAST tokens** (pi0-FAST): still plain next-token prediction, about 30 tokens per arm-second, faster training and strong language following. Autoregressive decoding of a chunk is slow (about 750 ms).
- **Flow-matching expert** (pi0): continuous chunks at up to 50 Hz in 73 ms, handles multimodal demonstrations. Needs a separate expert and a denoising loop.

**Quiz:** In ACT's temporal ensemble, you lower m from 0.5 to 0.01. What changes?
A. Only the oldest prediction is used
B. Weights become nearly equal, so newer predictions count about as much as old ones and new observations are incorporated faster
C. The ensemble becomes a median instead of a mean
D. The policy is queried less often

*Answer:* B. Weights become nearly equal, so newer predictions count about as much as old ones and new observations are incorporated faster. With m near 0, exp(-m i) is close to 1 for every i, so all predictions are averaged almost equally. The ACT paper states that a smaller m means faster incorporation of new observations.

**Quiz:** You must control a 14-dim bimanual robot at 50 Hz for laundry folding, where demonstrators fold in different orders. Which action head fits best?
A. Per-step 256-bin tokens, since it needs no extra modules
B. Mean-squared-error regression of one action per step
C. A flow-matching action expert that outputs 50-step chunks
D. Per-step tokens with a larger vocabulary

*Answer:* C. A flow-matching action expert that outputs 50-step chunks. Per-step tokens would need 700 tokens per second; plain mean-squared-error regression would average the folding strategies. A flow-matching expert produces continuous 50-step chunks in one short loop and samples one mode, which is what pi0 was built for.

**Quiz:** A Diffusion Policy user raises the execution horizon from 8 to 64 steps on a task where objects get bumped. Success drops. Why?
A. Longer chunks are less smooth
B. The diffusion model cannot predict more than 16 steps
C. Longer execution horizons increase the number of denoising steps per action
D. The robot executes many actions without looking, so it reacts slowly when the scene changes

*Answer:* D. The robot executes many actions without looking, so it reacts slowly when the scene changes. Executing more steps open-loop improves consistency but delays the next observation. Diffusion Policy's ablation found too long a horizon hurts because of slow reaction time, with 8 steps best for most tasks.

## Sources

- [Brohan et al., RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control (2023)](https://arxiv.org/abs/2307.15818)
- [Kim et al., OpenVLA: An Open-Source Vision-Language-Action Model (2024)](https://arxiv.org/abs/2406.09246)
- [OpenVLA action tokenizer source (GitHub)](https://github.com/openvla/openvla/blob/main/prismatic/vla/action_tokenizer.py)
- [Open X-Embodiment Collaboration, Open X-Embodiment: Robotic Learning Datasets and RT-X Models (2023)](https://arxiv.org/abs/2310.08864)
- [Black et al., pi0: A Vision-Language-Action Flow Model for General Robot Control (2024)](https://arxiv.org/abs/2410.24164)
- [Pertsch et al., FAST: Efficient Action Tokenization for Vision-Language-Action Models (2025)](https://arxiv.org/abs/2501.09747)
- [FAST tokenizer release (Hugging Face)](https://huggingface.co/physical-intelligence/fast)
- [Chi et al., Diffusion Policy: Visuomotor Policy Learning via Action Diffusion (2023)](https://arxiv.org/abs/2303.04137)
- [Zhao et al., Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ACT, 2023)](https://arxiv.org/abs/2304.13705)
