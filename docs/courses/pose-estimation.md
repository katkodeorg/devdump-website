# Pose estimation: heatmaps, grouping, metrics, video, custom skeletons

How networks find body keypoints and decode them without bias, how top-down, bottom-up and one-stage systems group people, how OKS, PCK and MPJPE score them, and how apps smooth, lift and count from video.

Applied AI · Core · 11 lessons · about 175 minutes · https://devdump.katkode.com/courses/pose-estimation

Why it matters: Pose models run on detected people.

Prerequisites: [Object detection and counting](https://devdump.katkode.com/courses/object-detection-counting.md)

## What you will learn

- Decode a keypoint heatmap with argmax, the quarter shift, DARK and soft-argmax, and map it back through the crop
- Explain how PAFs, associative-embedding tags and one-stage heads group keypoints into people, and when each fits
- Compute OKS, PCKh, MPJPE and PA-MPJPE by hand and classify keypoint errors as jitter, inversion, swap or miss
- Explain the flip-test misalignment UDP fixes and why custom skeletons need flip pairs and measured sigmas
- Smooth keypoints with a One Euro filter and explain why 3D lifting is ambiguous from a single frame
- Compute a joint angle from keypoints and explain why 2D angles mislead under foreshortening
- Build a rep counter from keypoints with visibility checks, smoothing and hysteresis

## Lesson 1: What a pose model outputs and the top-down pipeline

In the detection course a model drew a box around each person and non-maximum suppression (NMS) removed the duplicates, deleting any box that overlapped a higher-scoring box too much. A box says *where* a person is, but not whether their arm is raised or their knee is bent. **Pose estimation** answers that: for each person it predicts a fixed list of **keypoints** (also called landmarks or joints), such as nose, shoulders, elbows, wrists, hips, knees and ankles, each with an (x, y) position and a score.

A skeleton of 17 points is a much smaller, more structured signal than the pixels. Fitness apps count squats from it, sign language and gesture systems read it, and you can write plain rules against it ("is the knee angle below 100 degrees?").

The **COCO keypoints** benchmark labels each person with 17 keypoints: nose, two eyes, two ears, two shoulders, two elbows, two wrists, two hips, two knees and two ankles. A label is a flat list `[x1, y1, v1, ..., x17, y17, v17]` where the **visibility flag** `v` is 0 for not labeled, 1 for labeled but not visible (occluded), and 2 for labeled and visible.

Other systems use other skeletons. MediaPipe is Google's open-source library of ready-made models that run on phones and in browsers. Its Pose Landmarker, built on Google's BlazePose model (lesson 8), returns 33 landmarks, adding points such as heels, foot tips and three points per hand (pinky, index and thumb), plus a `visibility` likelihood per landmark.

Why not just add 34 numbers to the end of a CNN and regress the coordinates directly? That works, but it is hard to train well: the network must turn spatial features into absolute numbers through fully connected layers, and a regression trained with a squared loss tends toward the *mean* plausible location when a joint is ambiguous. That follows from squared error itself: if the training data show a hidden wrist sometimes at one spot and sometimes at another, the single guess with the lowest average squared error is the average of the two spots, which can sit halfway between them, on no wrist at all. The BlazePose paper makes this point: regression approaches are cheaper but predict mean coordinate values and struggle with ambiguous poses.

Three well-known keypoint networks that lesson 4 compares, Stacked Hourglass, Simple Baselines and HRNet (High-Resolution Network), all predict a **heatmap** per keypoint instead, an image whose bright spot marks the joint. The next lesson opens up the heatmap.

**Animation: Top-down pose estimation, one person at a time**
1. Stage 1 is the detector from the previous course. It finds every person and returns one box per person after NMS.
2. Each box is extended to a fixed 4:3 height-to-width ratio, cropped and resized to 256x192 (as in HRNet), so every person reaches the keypoint network at the same scale.
3. The keypoint network outputs one heatmap per keypoint, smaller than the crop: in Simple Baselines a 256x192 crop gives 64x48 heatmaps.
4. Decoding finds the peak of each heatmap and maps it back through the crop to image coordinates. The peak height doubles as a per-keypoint score.
5. The network runs once per detected person. Five people means five crops and five forward passes, so cost grows with the crowd. Lesson 4 returns to this.

This two-stage design is called **top-down**: detect people first, then estimate one pose per box. Simple Baselines (Xiao et al., 2018) and HRNet (Sun et al., 2019) are both top-down; at test time they reuse a Faster R-CNN person detector and run the keypoint network on each box. The alternative, **bottom-up**, finds all keypoints in the whole image first and then groups them into people. Lesson 4 compares the two, and lesson 5 adds tag-based and one-stage designs.

> **warn:** A top-down pose model inherits every mistake of its detector. If two people overlap and NMS merges their boxes, or the detector misses someone, the keypoint network has no way to recover that person. The authors of OpenPose, the bottom-up system in lesson 4, call this **early commitment**: the pipeline commits to the detector's boxes before it has looked at a single joint.

> **key:** A pose model's output is a fixed, ordered list of keypoints per person, each with a position and a confidence. Everything downstream (metrics, angles, rep counting) is arithmetic on that list.

**Quiz:** A COCO ground-truth person has the left wrist marked with v = 1. What does that mean?
A. The annotator placed the wrist, but it is hidden (for example behind the torso)
B. The wrist was not annotated at all, so it is ignored
C. The wrist is visible and annotated
D. The wrist was predicted by a model, not a person

*Answer:* A. The annotator placed the wrist, but it is hidden (for example behind the torso). v = 0 means not labeled, v = 1 labeled but not visible, v = 2 labeled and visible. Occluded joints still get a position, so a model is expected to guess where a hidden wrist is.

**Quiz:** A gym camera sees a tight group of three people, and the person detector returns only two boxes because NMS suppressed one overlapping box. What does a top-down pose system output?
A. Three skeletons, because the keypoint network sees all joints in the crop
B. Two skeletons; the suppressed person gets no pose at all
C. Three skeletons, but the third has low scores
D. Zero skeletons, because the boxes overlap

*Answer:* B. Two skeletons; the suppressed person gets no pose at all. The keypoint network only runs on boxes the detector returned. A person lost at the detection stage is lost for good: this is the early commitment problem of top-down methods.

## Lesson 2: Heatmaps: training targets, argmax and sub-pixel decoding

A **keypoint heatmap** is a small grayscale image, one per keypoint type, where each cell holds a score for "the joint is here". The network is trained to output, for keypoint $k$, a 2D Gaussian blob centered on the true location $(x_k, y_k)$: the bell curve of the normal distribution in two dimensions, equal to 1 at the true point and falling smoothly with distance, at a rate set by its standard deviation sigma. Stacked Hourglass (Newell et al., 2016), Simple Baselines and HRNet all train this target with a mean squared error (MSE) loss between predicted and target heatmaps; the Hourglass and HRNet papers state a standard deviation of 1 heatmap pixel.

$$
H_k(x, y) = \exp\!\left(-\frac{(x - x_k)^2 + (y - y_k)^2}{2\sigma^2}\right), \quad \mathcal{L} = \sum_{k}\sum_{(x,y)} \big(\hat H_k(x,y) - H_k(x,y)\big)^2
$$
*Target: cell (x, y) of keypoint k's map holds e to the minus (squared distance to the joint) over 2 sigma squared, so 1 at the joint and 0.61 one cell away when sigma = 1. The loss sums the squared gap between predicted and target values over keypoints and cells (papers normalize it differently).*

**Building the target.** The label is in original-image pixels, so it is first mapped into the crop and then divided by the stride (4 for a 256x192 crop and 64x48 maps). The released HRNet code rounds that position to the nearest cell, `int(x / stride + 0.5)`, and draws the Gaussian only within 3 sigma of it; its 256x192 COCO config sets `SIGMA: 2`, in heatmap cells; the papers' 1 also works, as long as training and decoding use the same value. That rounding is a small bias of its own, which lesson 3 removes.

Each keypoint also gets a **target weight**: 1 if the label has v = 1 or 2, and 0 if v = 0 or the joint falls outside the heatmap. The loss multiplies both the predicted and the target map by this weight, so an unlabeled joint adds zero error and zero gradient instead of teaching the network that the joint is absent.

Why does this train better than regressing numbers? The output keeps the spatial layout of the image, so the convolutional layers only need to say "this location looks like a left knee", which they are good at. It also lets the network express doubt: an occluded wrist can produce two weaker blobs instead of a single averaged point halfway between them.

The cost is resolution. Heatmaps are smaller than the input: Stacked Hourglass maps a 256x256 input to 64x64 heatmaps, and Simple Baselines turns a 256x192 crop into 64x48 heatmaps. One heatmap cell covers 4x4 input pixels.

**Animation: Decoding one 7x7 heatmap for a knee**
1. Toy 7x7 heatmap (a real one is 64x48). The true knee is at x = 3.35, y = 2.7, between cells. Simplified: we pretend the network output the exact Gaussian target.
2. Argmax: the largest cell is 0.90 at column 3, row 3. Taking it as the answer gives (3, 3), off by 0.46 cells from the truth.
3. Horizontal step: right neighbor 0.77 beats left neighbor 0.38, so x moves a quarter cell right, from 3 to 3.25.
4. Vertical step: the cell above (0.74) beats the cell below (0.40), so y moves a quarter cell up, from 3 to 2.75. Result (3.25, 2.75), now 0.11 cells from the truth.
5. Mapped back to the crop at 4 pixels per cell: argmax alone was 1.84 px off, the refined estimate is 0.45 px off. That gap matters for strict metrics.

The quarter-pixel shift is not a trick invented for this course. Newell et al. write that "the prediction is offset by a quarter of a pixel in the direction of its next highest neighbor" to improve accuracy at high precision thresholds, and the Simple Baselines code does exactly this per axis, comparing the left and right neighbors for x and the upper and lower neighbors for y.

**Animation: The decode step, as in the Simple Baselines code**
1. Find the peak cell of the 7x7 heatmap.
2. Start from the integer cell coordinates.
3. Right (0.77) minus left (0.38) is positive, so x gains 0.25.
4. Below (0.40) minus above (0.74) is negative, so y loses 0.25.
5. The peak value is the keypoint score. Scale by the stride to get crop pixels; a later affine step (a scale and shift that undoes the crop and resize) maps crop pixels to the original image.

**Undoing the crop.** Decoding gives heatmap cells; the answer must be in original-image pixels. Take a detector box (x, y, w, h) = (300, 120, 90, 200). The released HRNet code first grows it to the crop's width-to-height ratio, 192 / 256 = 0.75: the box is too narrow (90 < 0.75 x 200), so its width becomes 150. Then it multiplies both sides by 1.25, padding so that limbs at the box edge are not cut, giving a 187.5 x 250 px region centered on (345, 220). That region is resized to 192x256, so one heatmap cell covers 187.5 / 48 = 3.906 image pixels in x and 250 / 64 = 3.906 in y. The inverse is a scale about the center plus a shift.

```
x, y, w, h = 300, 120, 90, 200        # detector box
aspect = 192 / 256                     # crop width / height
cx, cy = x + w / 2, y + h / 2          # center (345, 220)
if w > aspect * h:
    h = w / aspect
else:
    w = h * aspect                     # w becomes 150
w, h = 1.25 * w, 1.25 * h              # padding: 187.5 x 250 px
HW, HH = 48, 64                        # heatmap width, height

def heatmap_to_image(u, v):            # no rotation at test time
    return (cx + (u - HW / 2) * w / HW,
            cy + (v - HH / 2) * h / HH)

print(heatmap_to_image(20.25, 18.75))  # (330.3515625, 168.2421875)
```
*Same mapping as HRNet's transform_preds with rotation 0 (checked against a NumPy port of its get_affine_transform). Forgetting the 1.25 padding moves this point by 2.9 px in x and 10.4 px in y: no error is raised, the model just looks worse.*

**Predict:** With argmax alone and no refinement, what is the worst-case error per axis, in heatmap cells and in input pixels for a 256x192 crop with 64x48 heatmaps?

*Answer:* Half a cell per axis, because the truth can sit anywhere up to the cell boundary. This is quantization error: the loss from snapping a continuous position onto a grid of cells. At 4 input pixels per cell that is 2 pixels per axis, or about 2.8 pixels diagonally. On a small person in the original image that error is scaled up further when the crop is mapped back, which is why heatmap resolution and sub-pixel decoding both show up in ablations, experiments that change one design choice at a time and measure how much the score moves.

Two other standard test-time steps: run the crop and its horizontal mirror through the network and average the heatmaps (after flipping back and swapping left and right channels). Newell et al. report this gives about 1% on validation, and Simple Baselines and HRNet use it too.

Resolution is also why architecture matters. In the Simple Baselines ablation on COCO val2017 (the 5000-image validation split of COCO's 2017 release), 32x24 heatmaps instead of 64x48 cost its ResNet-50 model 2.5 AP (70.4 to 67.9), and halving the input to 128x96 drops it to 60.6 AP. Here AP is the detection course's average precision with one change: a predicted pose counts as a hit when its Object Keypoint Similarity, a 0 to 1 closeness score that lesson 6 derives, clears a threshold, and strict thresholds such as 0.75 need nearly every keypoint within a few pixels.

> **key:** The network never outputs coordinates. It outputs heatmaps, and a small hand-written decoder (argmax, quarter-cell shift, scale by stride, undo the crop) turns them into numbers. Bugs in that decoder, such as swapping x and y or forgetting the crop offset, look like a bad model.

**Quiz:** At the argmax cell, the left neighbor is 0.55 and the right neighbor is 0.52; the cells above and below are both 0.30. Using the quarter-offset rule, where does the keypoint go relative to the argmax cell (col, row)?
A. (col + 0.25, row)
B. (col, row)
C. (col - 0.25, row + 0.25)
D. (col - 0.25, row)

*Answer:* D. (col - 0.25, row). The left neighbor is higher, so x shifts a quarter cell left. The vertical neighbors are equal, so sign(0) = 0 and y does not move.

**Quiz:** A team swaps a 64x48 heatmap head for a 16x12 one to save compute, keeping the same decoder. What do you expect on COCO AP?
A. No change, because the quarter offset fixes quantization
B. An increase, because coarser maps are smoother
C. A drop, mostly at strict thresholds, because each cell now covers 16x16 input pixels
D. A drop only for keypoints that are occluded

*Answer:* C. A drop, mostly at strict thresholds, because each cell now covers 16x16 input pixels. Quantization error grows with cell size, and a quarter-cell shift only removes part of it. Strict OKS thresholds such as 0.75 punish a few pixels of error, so they suffer first.

## Lesson 3: Beyond argmax: unbiased decoding and heatmap-free heads

In lesson 2 the quarter-cell shift cut the toy knee's error from 0.46 to 0.11 cells. But the rule always moves exactly 0.25, whether the truth is 0.05 or 0.45 cells from the peak, so it is a heuristic. How much does decoding matter? The DARK paper (Zhang et al., 2020) measured it on COCO val with HRNet-W32 (HRNet, described in lesson 4, with 32 channels in its high-resolution branch) at a small 128x96 input: no shift 61.2 AP, the standard quarter shift 66.9 AP, and their decoding 68.4 AP. At low resolution, a few lines of post-processing are worth as much as a new backbone.

**DARK** (Distribution-Aware coordinate Representation of Keypoints) assumes the predicted heatmap has the same Gaussian shape as the training target. Take the log: a Gaussian becomes a quadratic, $P(x) = \text{const} - \lVert x - \mu \rVert^2 / 2\sigma^2$. A quadratic's peak can be found exactly from any nearby point with one Newton step, using its first derivative (slope) and second derivative (curvature). DARK takes that step from the argmax cell $m$, estimating both derivatives from neighboring cells of the log heatmap.

$$
\mu = m - \big(D''(m)\big)^{-1} D'(m), \qquad D'_x \approx \tfrac12\big(P_{x+1} - P_{x-1}\big), \quad D''_{xx} \approx P_{x+1} - 2P_x + P_{x-1}
$$
*P is the log heatmap and m the argmax cell. D' is the gradient and D'' the 2x2 Hessian (second derivatives); the finite differences shown are for x, and y works the same way. One step lands on the peak of a true Gaussian.*

**Animation: DARK by hand on lesson 2's 7x7 knee heatmap**
1. Logs of the five cells around the peak: ln 0.90 = -0.105, left ln 0.38 = -0.968, right ln 0.77 = -0.261, above ln 0.74 = -0.301, below ln 0.40 = -0.916.
2. Slope in x: half of right minus left. Curvature: right minus twice center plus left. Negative curvature means a peak.
3. The same for y, using the cells below and above.
4. x = 3 - 0.353 / (-1.018) = 3.347 and y = 3 - (-0.308) / (-1.007) = 2.694. The truth is (3.35, 2.70): 0.006 cells off, against 0.11 for the quarter shift.
5. Full DARK solves with the 2x2 Hessian, including the cross term (0.003 here), giving (3.346, 2.696). At stride 4 that is 0.02 px from the truth, against 0.45 px for the quarter shift.

> **warn:** A trained network's heatmap is not a clean Gaussian: it can have several bumps near the peak. DARK first blurs the heatmap with a Gaussian kernel of the training sigma and rescales it to the original maximum (its *distribution modulation*). DARK also fixes encoding: center the target Gaussian at the exact sub-pixel position instead of a rounded cell. With both, the paper's 128x96 HRNet-W32 reaches 70.7 AP against 66.9 for the standard pipeline.

**Soft-argmax.** Integral regression (Sun et al., 2018) replaces "take the maximum" with "take the expectation": turn the heatmap into a probability map with a softmax, then average the coordinates weighted by it. Argmax is not differentiable, but an expectation is, so the loss can be put on the coordinates themselves and the answer is sub-pixel by construction. The paper notes the operation was already known as soft-argmax.

$$
J_k = \sum_{p \in \Omega} p \cdot \tilde H_k(p), \qquad \tilde H_k(p) = \frac{e^{H_k(p)}}{\sum_{q \in \Omega} e^{H_k(q)}}
$$
*J_k is keypoint k's estimate, p runs over every cell of the map Omega, and H tilde is the softmax-normalized heatmap, non-negative and summing to 1.*

**Predict:** Apply this softmax to the raw values of lesson 2's 7x7 toy map (0 to 0.9) and take the expectation. Where does the estimate land, compared with argmax's 0.46-cell error?

*Answer:* At (3.05, 2.96), 0.39 cells off, barely better than argmax. The values span only 0 to 0.9, so exp gives 1 to 2.46: the 35 cells below 0.1 keep about 60% of the weight and drag the answer toward the map center (3, 3). Scaling the map by 100 before the softmax gives (3.00, 3.00), argmax again. Dividing by the sum instead of using exp (the fourth bar in the chart below) gives (3.36, 2.70), 0.01 off. Soft-argmax works when the network was *trained* through it, so it learns logits that make the softmax sharp; bolted onto an MSE-trained heatmap it needs care.

**Animation: Mean decoding error in input pixels**
1. Synthetic Gaussian heatmaps (sigma 1 cell) plus noise of std 0.05, 1500 random keypoints, stride 1: argmax loses 0.39 px even here. The fourth bar is a sum-normalized weighted mean, not soft-argmax. Simplified: real maps have structured errors.
2. Stride 4, the usual 64x48 heatmap for a 256x192 crop: argmax 1.57 px, quarter shift 0.84, DARK 0.20, a weighted mean in a 5x5 window around the peak (values divided by their sum, no exp) 0.32.
3. Stride 8: every error roughly doubles. Argmax error is about 0.4 x stride on average, while DARK is still only 0.41 px. Decoding matters most when the heatmap is coarse.
4. One training run (one seed) of a small CNN on synthetic stick figures (64x64 input, 16x16 heatmaps, stride 4), 600 test figures: argmax 1.68 px, quarter 1.01, DARK 0.63, 5x5 weighted mean 0.66. A true 5x5 softmax (soft-argmax) gets 1.38 px.

```
import numpy as np
ys, xs = np.mgrid[0:7, 0:7]
hm = np.exp(-((xs - 3.35)**2 + (ys - 2.7)**2) / 2).round(2)   # lesson 2's map
r, c = np.unravel_index(hm.argmax(), hm.shape)
quarter = (c + 0.25 * np.sign(hm[r, c+1] - hm[r, c-1]),
           r + 0.25 * np.sign(hm[r+1, c] - hm[r-1, c]))
P = np.log(np.maximum(hm, 1e-10))
g = np.array([P[r, c+1] - P[r, c-1], P[r+1, c] - P[r-1, c]]) / 2
hxx = P[r, c+1] - 2 * P[r, c] + P[r, c-1]
hyy = P[r+1, c] - 2 * P[r, c] + P[r-1, c]
hxy = (P[r+1, c+1] - P[r-1, c+1] - P[r+1, c-1] + P[r-1, c-1]) / 4
dark = np.array([c, r]) - np.linalg.solve([[hxx, hxy], [hxy, hyy]], g)
w = np.exp(hm) / np.exp(hm).sum()      # softmax of raw values
soft = ((w * xs).sum(), (w * ys).sum())
print((int(c), int(r)), tuple(map(float, quarter)), dark.round(3), np.round(soft, 2))
# (3, 3) (3.25, 2.75) [3.346 2.696] [3.05 2.96]
```
*One heatmap decoded four ways, run with NumPy. Rounding the Gaussian to 2 decimals rebuilds lesson 2's 7x7 map exactly. Truth: (3.35, 2.70).*

**UDP (Unbiased Data Processing): a bias in the bookkeeping.** Huang et al. (2020) found that most codebases resize by pixel *counts* (192 px to 48 cells, factor 1/4) but flip by pixel *indices* (x becomes 191 - x). The two conventions disagree. Take a joint at x = 100. Unflipped it lands at 100 / 4 = 25.00. In the flipped crop it sits at 91, which is 22.75 in the heatmap, and flipping back across the 48-cell map (47 - 22.75) gives 24.25. Averaging the two, as flip testing does, gives 24.625: 0.375 cells, or 1.5 input pixels, off with a perfect network. UDP's general result is an error of |1 - s| / 2s cells for stride s, 0.375 at s = 4.

Simple Baselines, HRNet and DARK hide this by shifting the flipped heatmap one cell before averaging (HRNet's config flag `SHIFT_HEATMAP: true`). UDP fixes the cause: measure sizes in unit lengths, the distance between the first and last pixel centers (191 and 47), so the scale is 47 / 191 and both paths give 24.607. In its ablation, adding flip testing to the biased pipeline *lowered* COCO val AP from 74.5 to 73.3; with the unbiased transform it reached 75.7. On test-dev (COCO's test split, scored only by the COCO server; lesson 4), UDP lifts HRNet-W32 at 256x192 from 73.5 to 75.2 AP at no extra cost.

**SimCC: skip the 2D map.** SimCC (Li et al., 2022) treats each coordinate as a classification. It splits the x axis into $N_x = W \cdot k$ bins and the y axis into $N_y = H \cdot k$ bins, where the *splitting factor* $k \ge 1$ is the number of bins per input pixel, and predicts a distribution over each axis with one linear layer per axis on the flattened keypoint features, trained with a KL divergence loss (a measure of how far the predicted distribution is from the target) against smoothed labels. With k = 2 on a 192-wide crop there are 384 x-bins of half a pixel, and no upsampling layers are needed. Larger k is harder to train: the paper recommends k = 2 for HRNet-W32 at 256x192.

**Animation: Worst-case rounding error per axis, input pixels**
1. A 4-pixel heatmap cell rounds the truth by up to half a cell, 2 px. The quarter shift caps it near a quarter cell, 1 px.
2. SimCC bins are 1 / k pixels wide, so rounding to a bin center loses at most 1 / 2k: 0.5, 0.25 and 0.17 px. This is only the rounding floor; the network still has to put the peak in the right bin.

**RTMPose and ViTPose.** RTMPose (Jiang et al., 2023, built on the MMPose toolbox) is a top-down system with a SimCC-style head, a UDP-pretrained backbone, BlazePose-style skip-frame detection (lesson 8) and a One Euro filter for smoothing (lesson 9). Its abstract reports RTMPose-m at 75.8 AP on COCO (val2017 in its comparison figure) at 90+ FPS on an Intel i7-11700 CPU and 430+ FPS on a GTX 1660 Ti. ViTPose (Xu et al., 2022) goes the other way: a plain vision transformer backbone and a light decoder, scaled from 100M to 1B parameters, with the largest, on the ViTAE-G backbone (a ViT variant), at 80.9 AP on test-dev. Transformers are beyond this course's prerequisites; the optional vision-fine-tuning course covers ViT backbones and how to fine-tune them.

> **key:** Heatmaps put the answer on a grid; everything in this lesson is about getting it off the grid without bias. DARK fits the peak, UDP makes flips and resizes agree, soft-argmax makes decoding trainable (bolted onto an MSE-trained heatmap it does worse than DARK: 1.38 px against 0.63 on this lesson's CNN), and SimCC replaces the 2D grid with fine 1D bins.

**Quiz:** A team runs flip testing with a stride-4 model and finds AP *drops* slightly versus no flip. The model is fine on unflipped crops. What is the most likely cause?
A. Flip testing always hurts top-down models
B. The model was trained without flip augmentation, so it cannot read mirrored images
C. Left and right channels were swapped twice
D. The flip-back step is misaligned by a fraction of a cell, so averaging the two heatmaps blurs the peak sideways

*Answer:* D. The flip-back step is misaligned by a fraction of a cell, so averaging the two heatmaps blurs the peak sideways. With pixel-count resizing and index-based flipping, the flipped result is shifted by (1 - s) / s cells; averaging moves the estimate 0.375 cells at s = 4. UDP's ablation saw exactly this: 74.5 AP without flip, 73.3 with it. The fix is a one-cell compensation or unbiased transforms.

**Quiz:** On a clean, Gaussian-shaped heatmap, why does DARK land almost exactly on the true peak while the quarter shift does not?
A. DARK fits the peak's actual offset from the slope and curvature of the log heatmap, while the quarter shift always moves 0.25 cells whatever the offset
B. DARK uses a larger neighborhood of cells
C. DARK runs on a higher-resolution heatmap
D. DARK averages several flipped predictions

*Answer:* A. DARK fits the peak's actual offset from the slope and curvature of the log heatmap, while the quarter shift always moves 0.25 cells whatever the offset. The log of a Gaussian is a quadratic, and one Newton step on a quadratic hits its maximum exactly. The quarter rule only reads the sign of the neighbor difference, so its answer is right only when the truth happens to sit a quarter cell away.

## Lesson 4: Backbones, top-down versus bottom-up, and part affinity fields

Every heatmap network faces the same tension: recognizing *which* joint needs a large receptive field (the patch of the input image that can influence one output cell, which grows with every convolution and downsampling step) and deep, low-resolution features, but *placing* it needs high resolution. Three designs from the primary papers handle this differently.

- **Stacked Hourglass** (Newell et al., 2016): repeated down-then-up modules ("hourglasses") with skip connections, which carry each resolution's features straight across to the matching layer on the way up so fine detail is not lost. Eight hourglasses are stacked, each producing heatmaps that receive the loss (intermediate supervision: every stage, not only the last, is trained toward the target heatmaps).
- **Simple Baselines** (Xiao et al., 2018): a ResNet, which shrinks a 256x192 crop 32 times to an 8x6 feature map, followed by three transposed convolution (deconvolution) layers, the learned upsampling counterpart of a convolution, each with 256 filters, 4x4 kernels and stride 2, so each doubles height and width (8x6 to 16x12 to 32x24 to 64x48), then a 1x1 convolution to K heatmaps, one per keypoint (K = 17 on COCO).
- **HRNet** (High-Resolution Network, Sun et al., 2019): keeps a high-resolution branch through the whole network and adds lower-resolution branches in parallel, repeatedly fusing information across them, instead of recovering resolution at the end.

The chart below compares them on COCO test-dev, the benchmark's test split whose labels are kept private, so scores come only from submitting predictions to the COCO evaluation server and nobody can tune a model on the answers.

**Animation: COCO test-dev keypoint AP, from the HRNet and ViTPose papers**
1. Two bottom-up methods from the HRNet comparison table. Neither needs a person detector.
2. Top-down methods at 384x288 input, all using a person detector. The table's best bottom-up entry, MultiPoseNet at 69.6, trails them by 4 to 6 AP.
3. ViTPose-G (a 1B-parameter ViTAE-G backbone, light decoder) reports 80.9 AP at 576x432 input, with the extra AI Challenger keypoint dataset and a stronger person detector, so the gap is not all architecture. Lesson 3 covered ViTPose.

Since HRNet, top-down accuracy has kept rising with bigger backbones and better decoding: lesson 3 showed unbiased decoding, coordinate classification (SimCC, used by RTMPose) and ViTPose's plain transformer backbone.

If top-down is more accurate, why does bottom-up exist? Two reasons. A top-down system runs the keypoint network once per person, so its cost grows with the crowd, and it fails when the detector fails. A **bottom-up** system runs one network on the whole image to find *all* keypoints of *all* people, then groups them. The OpenPose authors argue this decouples runtime from the number of people.

**Animation: Cost versus crowd size (simplified model)**
1. Illustrative costs. Top-down pays det (detector ms) plus p ms per person for N people; bottom-up pays b for one pass plus g ms grouping per person. Crossover: det + p x N = b + g x N, here 20 + 10N = 60 + N, so N = 4.4: top-down wins for 1 to 4.
2. A faster per-person network (4 ms) pushes the crossover out past 13 people, which is why top-down stays popular when frames hold only a few people.

**From heatmaps to candidates.** A bottom-up network outputs one heatmap per joint type for the whole image, with one peak per person. OpenPose builds its multi-person target by taking, at each pixel, the *maximum* of the people's individual Gaussians rather than their average, so two nearby peaks stay distinct instead of merging into one blurred bump. At test time it runs non-maximum suppression on each map: a cell survives only if it is larger than its neighbors, and, as in the associative embedding decoder of lesson 5, only if it clears a score threshold. Each survivor is a candidate elbow or wrist with a position and a score but no person identity yet.

**Animation: Peak finding on one row of an elbow heatmap**
1. A hand-made 1D slice through a whole-image heatmap: two people's elbows (cells 4 and 9) and a weak bump at cell 12. Real NMS works the same way in 2D, comparing each cell with its neighbors.
2. Local maxima: a cell larger than both neighbors. Cells 4 (1.00), 9 (0.80) and 12 (0.24) qualify; cell 10 (0.64) does not, because cell 9 is higher.
3. A score threshold of 0.3 drops the weak bump. Two elbow candidates remain, one per person, ready for PAF scoring against the wrist candidates.

Bottom-up needs a way to decide which detected left elbow belongs with which left wrist. OpenPose (Cao et al., 2017) predicts, alongside the keypoint heatmaps, a **part affinity field (PAF)** for each limb: a 2-channel map that stores, at every pixel lying on that limb, the unit vector pointing from one joint to the other (for example elbow to wrist), and zero elsewhere.

To score a candidate pair of detections $d_{j1}$ (elbow) and $d_{j2}$ (wrist), sample the PAF along the straight segment between them and measure how well it points in the segment's direction:

$$
E = \int_{0}^{1} L_c\big(p(u)\big) \cdot \frac{d_{j2} - d_{j1}}{\lVert d_{j2} - d_{j1} \rVert_2}\, du, \qquad p(u) = (1-u)\, d_{j1} + u\, d_{j2}
$$
*E walks the segment from elbow (u = 0) to wrist (u = 1), takes the dot product of the limb field L_c at each point p(u) with the segment's unit direction, and averages. Field along the segment gives E = 1; across it or absent gives about 0. In practice, sum samples.*

**Animation: PAF scores for 3 elbows and 3 wrists**
1. Three people, so three elbow and three wrist candidates. Each cell is the mean of the field-dot-direction at 10 samples along the segment. Simplified PAF: unit vectors within 3 px of each true forearm.
2. Nearest-neighbor grouping goes wrong: E2 is 15.8 px from W1 but 30.0 px from its own wrist W2. Greedy by distance pairs E2-W1, E3-W3, then E1-W2.
3. E2-W1 still scores 0.58 because the first part of that segment runs through E2's real forearm field. Partial overlap gives partial credit.
4. Maximum-weight bipartite matching (bipartite: two groups, elbows and wrists, with edges only between them) gives each elbow at most one wrist and vice versa, maximizing the total: E1-W1, E2-W2, E3-W3, total 3.0, the correct people.

Matching a full body this way is a hard multi-way graph problem. OpenPose relaxes it in two steps: use only the edges of a spanning tree skeleton, a tree that links every joint with no loops (neck to shoulder, shoulder to elbow, and so on), and solve each limb type as an independent bipartite matching, which the Hungarian algorithm solves optimally. That algorithm (Kuhn, 1955, named for the Hungarian mathematicians König and Egerváry whose work it builds on) solves the assignment problem: given a score for every elbow and wrist pair, it finds the one-to-one pairing with the largest total in polynomial time, without trying every possible pairing. Shared joints then chain the limbs into full people. The heavy work is one CNN pass; the matching is cheap.

> **warn:** Bottom-up is not free of crowd effects. The CNN pass is constant, but the number of candidate pairs per limb grows with the number of people, and the whole image goes through the network at one input size, so small, distant people cover only a few heatmap pixels, while top-down resizes every person to the same crop size.

**Quiz:** Which change would most directly break the PAF score for a correct elbow-wrist pair?
A. Another person stands far away in the frame
B. The predicted field along the segment points sideways, across the forearm, instead of along it
C. The elbow heatmap peak is 0.6 instead of 0.9
D. The PAF predicts the wrist-to-elbow direction, and scoring uses the same convention

*Answer:* B. The predicted field along the segment points sideways, across the forearm, instead of along it. The score is the dot product between the field and the segment direction. If the field along the segment points sideways, the dot products shrink. Distant people do not touch this segment, the peak height does not enter E, and a consistent direction convention is fine.

**Quiz:** A drone films a stadium crowd of 200 people from far away, and you need rough poses on a fixed compute budget. Which design fits better?
A. Top-down, because it is more accurate on COCO
B. Top-down with a larger crop size
C. Either; the cost is identical
D. Bottom-up, because one network pass covers everyone and cost barely grows with 200 people

*Answer:* D. Bottom-up, because one network pass covers everyone and cost barely grows with 200 people. Top-down would run the keypoint network 200 times per frame. Bottom-up runs once and groups with cheap matching. Accuracy per person may be lower, but the cost model favors bottom-up at this crowd size.

## Lesson 5: Grouping by tags and one-stage pose: from tags to YOLO-Pose

Part affinity fields group joints by sampling a field along each candidate limb. **Associative embedding** (Newell, Huang and Deng, 2017) does it differently. Alongside each joint's detection heatmap, the network outputs a *tag map* of the same size: one number per pixel. You read a detection's tag at its peak, and detections with similar tags belong to the same person. The tag values themselves mean nothing; only differences matter, and the paper found 1D tags enough. With m joint types the network outputs 2m channels: m heatmaps and m tag maps.

Training needs a loss that has no fixed target tag. For each person n, take the mean $\bar h_n$ of the tags read at that person's ground-truth joints, a *reference embedding*. A **pull** term draws each joint's tag toward its own person's reference, and a **push** term drives references of different people apart, with a penalty that decays to zero as two references separate.

$$
L_g = \frac{1}{N}\sum_n \sum_k \big(\bar h_n - h_k(x_{nk})\big)^2 + \frac{1}{N^2}\sum_n \sum_{n'} \exp\!\Big(-\frac{(\bar h_n - \bar h_{n'})^2}{2\sigma^2}\Big)
$$
*N people, K joints; h_k(x_nk) is joint k's tag map read at person n's true joint k. First term: pull. Second: push. As printed, the double sum also includes n = n', where each term is exp(0) = 1, a constant with no gradient.*

**Worked example**, 1D tags, sigma = 1 (the paper does not state a value). Person A's three joints read tags 0.9, 1.1 and 1.3, mean 1.1; person B reads 2.9, 3.2 and 2.6, mean 2.9.

- Pull: A gives 0.04 + 0 + 0.04 = 0.08, B gives 0 + 0.09 + 0.09 = 0.18, and (0.08 + 0.18) / 2 = 0.13.
- Push across people: the references differ by 1.8, so each ordered pair scores exp(-1.8 squared / 2) = exp(-1.62) = 0.198, and the two pairs give 2 x 0.198 / 4 = 0.099.

Gradient descent shrinks both: tighter tags within a person, farther apart between people.

**Animation: Grouping detections by tag**
1. Two detections per joint type after NMS, in no particular order, each with the tag read at its peak (B's hip is 2.1 here, not the worked example's 2.6). Each head detection seeds a person: A (0.9) and B (2.9).
2. Shoulders: match each detection to the person whose mean tag is nearest. 1.1 joins A, 3.2 joins B; the means become 1.0 and 3.05.
3. Hips: 1.3 is 0.3 from A's mean, and 2.1 is 0.95 from B's, still nearer B than A (1.1 away). If tags blur together, this is where people get mixed.

The paper's decoder walks joints in a fixed order, head and torso first, then out to the limbs. For each joint it takes all detections above a threshold after NMS, compares their tags with the current people, and solves a maximum matching weighted by tag distance and detection score; two tags may only match within a distance threshold. An unmatched detection starts a new person, which handles a lone visible leg. It makes no anatomical checks: grouping relies on tags alone.

**Animation: Grouping two overlapping figures: both people correct**
1. Two synthetic 13-joint figures, the second shifted 8 px so limbs overlap, 2000 trials. Linking each joint to the nearest parent detection gets both people right only 25.7% of the time.
2. Tag grouping with tags drawn around 0 and 1 (noise std in the label): perfect while the noise is small, 72% at 0.35, 31% at 0.5. The push loss exists to keep this gap wide. Simulated tags, not a trained net.

```
from scipy.optimize import linear_sum_assignment
ORDER = [0, 1, 2, 7, 8, 3, 4, 9, 10, 5, 6, 11, 12]   # head, torso, then limbs

def group_by_tags(tags):           # tags[k][d]: tag of detection d of joint k
    first = ORDER[0]
    people = [{first: d} for d in range(len(tags[first]))]
    ptags = [[tags[first][d]] for d in range(len(tags[first]))]
    for k in ORDER[1:]:
        cost = [[abs(sum(pt) / len(pt) - t) for t in tags[k]] for pt in ptags]
        rows, cols = linear_sum_assignment(cost)   # Hungarian matching
        for p, d in zip(rows, cols):
            people[p][k] = d
            ptags[p].append(tags[k][d])
    return people
```
*The core of the simulation above (13-joint stick figures, two people). The paper's decoder adds score weighting, a distance threshold and new people for unmatched detections.*

**HigherHRNet** (Cheng et al., 2020) attacks bottom-up's weak spot from lesson 4: small people. HRNet's output is at 1/4 of the input resolution; HigherHRNet adds a deconvolution (transposed convolution) module that doubles it to 1/2, forming a two-level feature pyramid. Heatmaps are supervised at both resolutions during training and averaged at inference, and grouping uses associative embedding. It reported 70.5 AP on COCO test-dev with multi-scale testing, then the best bottom-up result, and 67.6 AP on the crowded CrowdPose test set, ahead of the top-down methods there.

**One-stage pose.** YOLO-Pose (Maji et al., 2022) puts pose into a detector. Every anchor matched to a person predicts its box and also 17 keypoints as (x, y, confidence), 51 numbers, relative to the anchor center. Grouping is built in, because each box owns its keypoints, and there is one forward pass with ordinary detection NMS. Since keypoints are regressed, the loss can be 1 minus OKS itself instead of an L1 surrogate, the way IoU losses train boxes. Keypoints may also fall outside the box. YOLOv5l6-pose reports 68.5 AP and 90.3 AP50 on test-dev without test-time augmentation.

**Animation: Four ways to get multi-person poses**
1. Top-down (lessons 1 and 2): detect people, then one keypoint pass per crop. Most accurate per person; cost grows with the crowd; detector misses are final.
2. Bottom-up with PAFs (lesson 4): one pass for all joints and limb fields, then cheap matching limb by limb.
3. Bottom-up with tags: the same single pass, but identity is a number per pixel and grouping compares tags.
4. One-stage: the detector's head emits box and keypoints together, so NMS on boxes is the only grouping step.
5. All four side by side. They differ in where identity comes from: a box, a limb field, a tag, or an anchor.

**Choosing one:**

- **Top-down** (HRNet, ViTPose, RTMPose): best accuracy per person, cost grows with people, needs a detector. Good for a few people per frame, fitness apps, sports broadcast close-ups.
- **Bottom-up with PAFs or tags** (OpenPose, associative embedding, HigherHRNet): one pass at constant network cost, struggles with small people and grouping in tight crowds.
- **One-stage** (YOLO-Pose and its descendants in detector libraries): one pass, simple detector-style deployment and post-processing, slightly behind top-down on strict thresholds.

Measure on your own crowd sizes and person scales; benchmark rankings do not transfer directly.

> **warn:** Read headline numbers carefully. YOLO-Pose leads with AP50 (90.3), a loose threshold; its AP over all ten OKS thresholds is 68.5, below top-down HRNet-W48's 75.5. AP50 rewards getting people roughly right, which is what grouping-free designs are good at.

**Quiz:** In associative embedding, the network gives person A's joints tags near 5.0 and person B's near 5.1. The pull loss is tiny. What goes wrong at test time, and which loss term should have prevented it?
A. Nothing, since only differences matter and 0.1 is a difference
B. Detections of A and B can be grouped together because their tags are nearly equal; the push term, which penalizes close reference tags, should have forced them apart
C. The pull term is too large
D. Heatmap peaks will vanish

*Answer:* B. Detections of A and B can be grouped together because their tags are nearly equal; the push term, which penalizes close reference tags, should have forced them apart. Grouping compares tag distances against each person's mean. With means 0.1 apart, small noise flips assignments. The push term exp(-(5.0 - 5.1) squared / 2 sigma squared) is near its maximum of 1, a large penalty that training should have reduced by separating the tags.

**Quiz:** A warehouse camera sees up to 40 workers, often overlapping, and the team wants one network pass per frame and detector-style deployment. Which family fits best?
A. Top-down with HRNet, because it has the highest AP
B. A single-person model like BlazePose
C. A one-stage detector with a keypoint head, such as YOLO-Pose
D. Run top-down twice with flip testing

*Answer:* C. A one-stage detector with a keypoint head, such as YOLO-Pose. One-stage pose has constant cost in the number of people, no separate grouping step, and deploys like a detector. Top-down would run the keypoint network up to 40 times per frame; BlazePose tracks one person.

## Lesson 6: Scoring poses with Object Keypoint Similarity

Detection is scored by matching predicted boxes to ground-truth boxes with IoU, then computing average precision (AP) over IoU thresholds. COCO keypoints keeps the whole AP machinery and swaps IoU for a pose similarity called **Object Keypoint Similarity (OKS)**, a number between 0 and 1.

A raw pixel distance cannot be the similarity on its own: 10 px is a big miss on a child far away and nothing on a person filling the frame, and a 10 px miss on an eye is worse than on a hip, because people themselves disagree more about where a hip is.

$$
\mathrm{OKS} = \frac{\sum_i \exp\!\left(-\dfrac{d_i^2}{2 s^2 \kappa_i^2}\right)\delta(v_i > 0)}{\sum_i \delta(v_i > 0)}, \qquad s^2 = \text{segment area}, \quad \kappa_i = 2\sigma_i
$$
*Each labeled keypoint scores e to the minus d_i squared over 2 s squared kappa_i squared: 1 for a perfect hit, falling toward 0 as error grows. OKS averages these over keypoints with v_i greater than 0. d_i: predicted to true distance; s: object scale; kappa_i: per-keypoint falloff.*

Each term is a **keypoint similarity** between 0 and 1, an unnormalized Gaussian of the distance: the bell-curve shape without the constant that would make it a probability density, so it equals 1 for a perfect hit and shrinks as the error grows. The object scale $s$ is the square root of the person's segmentation area (the pixel area of the outline mask COCO annotators drew around the person). The square root turns an area in pixels squared back into a length in pixels, comparable to $d$. Dividing $d$ by $s$ is what makes OKS scale invariant: photograph the same pose twice as large and both $d$ and $s$ double, so their ratio and the score stay the same. The constants come from data: COCO had 5000 val images annotated more than once, measured each keypoint type's spread $\sigma_i$, the standard deviation of the annotators' clicks relative to object scale (a different sigma from the heatmap sigma of lesson 2), and set $\kappa_i = 2\sigma_i$.

The published $\sigma$ values are .026 (nose), .025 (eyes), .035 (ears), .079 (shoulders), .072 (elbows), .062 (wrists), .107 (hips), .087 (knees) and .089 (ankles). Keypoints with $v = 0$ do not count, and the predicted visibility is ignored.

**Worked example.** One person, ground-truth segment area 9000 px squared, so $s = 94.87$. The product $s\kappa$ is a keypoint's tolerance in pixels: an error $d$ equal to $s\kappa$ scores $e^{-1/2}$, about 0.61, because then $d^2 / (2 s^2 \kappa^2) = 1/2$. Five labeled keypoints, with prediction errors:

- nose: off by (4, 3), so $d = 5$, $\kappa = 0.052$, $s\kappa = 4.93$
- left shoulder: off by (6, 8), $d = 10$, $\kappa = 0.158$, $s\kappa = 14.99$
- left wrist: off by (-12, -9), $d = 15$, $\kappa = 0.124$, $s\kappa = 11.76$
- left hip: off by (-5, 6), $d = 7.81$, $\kappa = 0.214$, $s\kappa = 20.30$
- left knee: off by (8, -6), $d = 10$, $\kappa = 0.174$, $s\kappa = 16.51$

**Animation: Per-keypoint similarity for the worked example**
1. Actual errors: similarities 0.598, 0.800, 0.444, 0.929, 0.832. The mean, OKS = 0.721. The wrist (15 px) costs the most, the nose loses 0.4 for only 5 px.
2. Same 5 px error on every keypoint: the nose scores 0.598 but the hip scores 0.970. Tight sigma means facial points must be nearly perfect.

```
import math
SIG = {'nose': .026, 'l_sho': .079, 'l_wri': .062, 'l_hip': .107, 'l_kne': .087}
gt = {'nose': (120, 40), 'l_sho': (100, 80), 'l_wri': (70, 150), 'l_hip': (105, 170), 'l_kne': (110, 240)}
dt = {'nose': (124, 43), 'l_sho': (106, 88), 'l_wri': (58, 141), 'l_hip': (100, 176), 'l_kne': (118, 234)}
area = 9000.0  # s**2

ks = []
for k, sigma in SIG.items():
    d2 = (gt[k][0] - dt[k][0])**2 + (gt[k][1] - dt[k][1])**2
    kappa = 2 * sigma
    ks.append(math.exp(-d2 / (2 * area * kappa**2)))
print(round(sum(ks) / len(ks), 3))  # 0.721
```
*Same formula as pycocotools, the official COCO evaluation library for Python: vars = (2 sigma) squared, e = d squared / vars / area / 2, similarity = exp(-e).*

**Predict:** With OKS = 0.721, at which of COCO's ten thresholds (0.50, 0.55, ..., 0.95) does this prediction count as a true positive?

*Answer:* At 0.50, 0.55, 0.60, 0.65 and 0.70: five of ten. It fails 0.75 and everything stricter. COCO's main AP averages over all ten thresholds, so this pose earns credit on half of them, and AP at OKS 0.75 (the strict metric) counts it as a miss.

**Animation: Keypoint similarity versus error distance (s = 94.87)**
1. At the worked example's scale, the nose curve collapses within about 10 px while the hip stays above 0.9 out to 8 px.
2. The custom curve starts at the wrist sigma, 0.062, and passes the 15 px wrist point at 0.444.
3. Halve the person's scale to s = 47 (a person a quarter the area) and every curve tightens: the same pixel error now costs far more.

> **tip:** COCO's interpretation of $\kappa = 2\sigma$: an error of one, two or three human standard deviations gives similarity $e^{-1/8} = 0.88$, $e^{-4/8} = 0.61$ and $e^{-9/8} = 0.32$. The COCO page also reports that median human OKS is about 0.91, so a prediction scoring above about 0.9 is as close as a second annotator would be.

> **warn:** OKS is averaged per object over *labeled* keypoints, so a person with only 4 labeled points counts as much as one with 17. Also, ground truths with no labeled keypoints are ignored, and at most 20 detections per image are scored. Comparing OKS numbers across datasets with different skeletons or sigmas is meaningless.

**Quiz:** In the worked example the wrist's ground truth is changed to v = 0 (not labeled). What happens to OKS?
A. It stays 0.721, since prediction quality did not change
B. It drops, because a keypoint is now missing
C. It rises to 0.790, the mean of the other four similarities
D. It becomes undefined

*Answer:* C. It rises to 0.790, the mean of the other four similarities. Unlabeled ground-truth keypoints are removed from both numerator and denominator. Dropping the worst term (0.444) leaves (0.598 + 0.800 + 0.929 + 0.832) / 4 = 0.790.

**Quiz:** Two models both miss every keypoint by 6 px on the same people. Model A's errors are on the face; model B's are on hips and knees. Which has higher OKS?
A. Model A, faces are small so errors matter less
B. They are equal, since distances are equal
C. Model B, because hips and knees have larger sigma so the same distance is penalized less
D. It depends only on the person's area

*Answer:* C. Model B, because hips and knees have larger sigma so the same distance is penalized less. With the same d and s, the similarity depends on kappa. Hip and knee sigmas (.107, .087) are about two and a half to four times the face sigmas (.025 to .035), so B keeps much higher similarities.

## Lesson 7: Other metrics and error analysis: PCK, MPJPE and what goes wrong

Lesson 6 scored one prediction at OKS 0.721. Hand the same five keypoints to an MPII Human Pose leaderboard (a 2D benchmark, next paragraph) and it reports a percentage of correct keypoints; hand a 3D model to Human3.6M and it reports millimeters. Papers mix all three, so you need to know what each one rewards.

**PCK** (Percentage of Correct Keypoints) counts a predicted keypoint as correct when it lies within a fraction alpha of a reference length from the truth. FLIC (5003 film frames) normalizes by torso size (PCK@0.2) and MPII Human Pose (about 25k images) by head size, called **PCKh**. In the MPII evaluation code (as shipped in the HRNet repository), the head size is 0.6 times the diagonal of the annotated head box, and PCKh@0.5 uses half of that.

$$
\mathrm{PCKh@}\alpha = \frac{1}{N}\sum_{i=1}^{N} \mathbb{1}\big[\, d_i \le \alpha \cdot 0.6 \cdot \lVert \text{head box diagonal} \rVert \,\big]
$$
*d_i: distance from prediction to truth for visible keypoint i. The indicator is 1 when the keypoint is inside the radius and 0 otherwise, so each keypoint is simply right or wrong.*

**Worked example.** Give lesson 6's person a 30 x 36 px head box. Its diagonal is 46.86 px, the head size is 0.6 x 46.86 = 28.12 px, and the PCKh@0.5 radius is 14.06 px. The errors were 5 (nose), 10 (shoulder), 15 (wrist), 7.81 (hip) and 10 (knee) px. Only the wrist is outside, so PCKh@0.5 = 4 / 5 = 80%, where OKS gave 0.721.

**Animation: Same five errors, two metrics**
1. OKS keypoint similarity from lesson 6: graded, and per-keypoint. The nose's 5 px costs 0.4 because face sigmas are tight.
2. PCKh@0.5: one radius (14.06 px) for every joint, pass or fail. The nose counts as fully right, the wrist fully wrong at 15 px, though it missed by under a pixel more than the radius.

**3D metrics.** **MPJPE** (Mean Per-Joint Position Error) is the mean Euclidean distance, in millimeters, between predicted and true 3D joints after aligning the root joints (usually the pelvis); Martinez et al. call this protocol #1 on Human3.6M, the standard 3D benchmark of actors recorded with motion capture and video (lesson 9 says more). **PA-MPJPE** (protocol #2) first applies the rigid alignment that best fits the prediction to the truth, solving for translation, rotation and scale (a similarity transform, found by Procrustes analysis), and then measures the error. It measures shape alone: a pose that is correct but tilted scores well.

$$
\mathrm{MPJPE} = \frac{1}{J}\sum_{j=1}^{J} \big\lVert (\hat p_j - \hat p_{\text{root}}) - (p_j - p_{\text{root}}) \big\rVert_2, \qquad \mathrm{PA\text{-}MPJPE} = \frac{1}{J}\sum_j \big\lVert s R \hat p_j + t - p_j \big\rVert_2
$$
*J joints, hat p predicted, p true. For PA, s, R and t are the scale, rotation and translation that minimize the total squared error between the aligned prediction and the truth.*

```
import numpy as np
G = np.array([[0, 0, 0], [40, 420, 60], [20, 820, 0]], float)   # hip, knee, ankle (mm)
P = np.array([[15, -10, 30], [-28, 436.1, 101], [-159, 888.9, 20]])
mpjpe = np.linalg.norm((P - P[0]) - (G - G[0]), axis=1).mean()

def procrustes(P, G):              # best s, R, t mapping P onto G
    X, Y = P - P.mean(0), G - G.mean(0)
    U, S, Vt = np.linalg.svd(X.T @ Y)
    D = np.eye(3); D[2, 2] = np.sign(np.linalg.det(U @ Vt))  # no mirroring
    R = U @ D @ Vt
    s = (S * np.diag(D)).sum() / (X ** 2).sum()
    return s * X @ R + G.mean(0)

pa = np.linalg.norm(procrustes(P, G) - G, axis=1).mean()
print(round(mpjpe, 1), round(pa, 1))   # 99.1 10.9
```
*A 3-joint toy: the prediction is the truth rotated 12 degrees, scaled by 1.1, shifted and jittered. Root alignment leaves the rotation and scale in the error; Procrustes removes them.*

**Predict:** The toy prediction has MPJPE 99.1 mm but PA-MPJPE 10.9 mm. What does a gap that large tell you, and when would the small number mislead you?

*Answer:* Most of the error is global: the pose is the right shape but rotated and scaled. PA-MPJPE forgives exactly that. It misleads whenever orientation matters, for example a fall detector that needs to know the body is horizontal, or a squat coach judging how far the torso leans forward. Report both, and say which protocol a number uses.

**Running COCO evaluation.** pycocotools scores keypoints with `COCOeval(coco_gt, coco_dt, 'keypoints')`, then `evaluate()`, `accumulate()` and `summarize()`. The keypoint summary has ten numbers: AP (mean over OKS 0.50 to 0.95), AP at 0.50 and 0.75, AP for medium (32 squared to 96 squared px area) and large (over 96 squared) people, and the same five for AR. It keeps at most 20 detections per image, ignores ground truths with no labeled keypoints, and reads the sigmas from `params.kpt_oks_sigmas`. The AP machinery itself, matching by score and the 101-point precision-recall average, is the object-detection-counting course's, with OKS in place of IoU.

**Animation: AP at each OKS threshold for 12 detections**
1. 10 synthetic people, 10 noisy predictions (one with both legs swapped) and 2 background false positives, scored by a small reimplementation of COCO matching. AP50 = 0.955.
2. The mean over all ten thresholds, COCO's AP, is 0.679; AP75 is 0.724. Strict thresholds decide the headline number, so pixel-level accuracy matters even when every person is found.

**Which error is it?** Ronchi and Perona (2017) sort each predicted keypoint by its keypoint similarity ks (the per-keypoint term of OKS) with the ground truth:

- **Good**: ks of at least 0.85, within human annotator disagreement.
- **Jitter**: 0.5 to 0.85, near the right spot but not within the human margin.
- **Inversion**: under 0.5 to its own joint but at least 0.5 to another part of the same person; they study left and right confusions.
- **Swap**: at least 0.5 to a part of a *different* person.
- **Miss**: under 0.5 to every part.

On COCO, about 75% of both studied systems' keypoints were good. Misses cost the most AP (about 15%), then inversions (about 4%); jitter was most frequent but cheap. Inversions concentrate in the legs, swaps in the upper body, where people interact. The detection course's TIDE analysis does the same job for boxes.

**Animation: Classifying lesson 6's keypoints, then inverting a knee**
1. Nose, shoulder, wrist, hip, knee. Hip is good (0.929); nose, shoulder and knee are jitter; the wrist is under 0.5 and near no other labeled part, so it counts as a miss.
2. Now the knee lands at (142, 235), next to the right knee at (140, 238): ks 0.146 with its own joint but 0.976 with the right knee. That is an inversion, and OKS falls from 0.721 to 0.583.
3. At 0.583 the pose passes only the 0.50 and 0.55 thresholds, down from five of ten. One inverted knee cuts this person's credit from five thresholds to two.

> **tip:** Error diagnosis beats a single AP number. If your misses are high, look at occlusion and detector recall; if inversions dominate, check flip augmentation and the flip pairs (lesson 10); if swaps dominate, the crowd and grouping stage is the problem; if it is all jitter, better decoding or resolution helps.

**Quiz:** A model scores 92% PCKh@0.5 on MPII but only 0.62 AP on COCO. Which explanation is consistent with both numbers?
A. Most keypoints land inside a generous head-size radius, but not precisely enough for COCO's strict thresholds and tight face sigmas
B. The model is broken on COCO images
C. PCKh is computed in 3D
D. COCO ignores occluded joints, so its score must be higher

*Answer:* A. Most keypoints land inside a generous head-size radius, but not precisely enough for COCO's strict thresholds and tight face sigmas. PCKh@0.5 accepts any error up to half the head size, pass or fail, while COCO AP averages over OKS thresholds up to 0.95 and scores each keypoint on a falloff set by its sigma. A model can be roughly right everywhere and still lose most strict-threshold credit.

**Quiz:** A 3D pose model is reported at 38 mm PA-MPJPE. Your app needs to detect when a person leans forward more than 30 degrees. What should you check before trusting it?
A. Nothing; 38 mm is very accurate
B. Its PCKh
C. Its protocol #1 MPJPE and orientation errors, because Procrustes alignment removes global rotation, which is exactly the quantity you need
D. Whether it uses heatmaps

*Answer:* C. Its protocol #1 MPJPE and orientation errors, because Procrustes alignment removes global rotation, which is exactly the quantity you need. PA-MPJPE rotates and scales each prediction onto the truth before measuring, so a pose tilted the wrong way can still score well. Root-aligned MPJPE keeps orientation errors in the number; it is still measured in the camera frame, so judging lean against gravity also needs the camera's tilt.

## Lesson 8: Real-time tracking, joint angles and rep counting for apps

Phone apps cannot afford a Faster R-CNN plus an HRNet per frame. **BlazePose** (Bazarevsky et al., 2020) is built for one person in real time on a phone: 33 keypoints at over 30 frames per second on a Pixel 2 (Google's 2017 phone). Two ideas make it cheap.

First, a **detector-tracker** pipeline. A light detector runs only when needed. It finds the face, a fairly rigid part, and predicts alignment values: the midpoint of the hips, the radius of a circle around the whole body, and the body's tilt. On later frames the tracker reuses the previous frame's keypoints to place the crop. Second, heatmaps help training but are dropped from the deployed model. The network has a heatmap-and-offset head (offset maps give, for each heatmap cell, the small shift from that cell to the exact keypoint, a learned sub-cell refinement) plus a coordinate regression head. Only regression runs on the phone.

**Animation: Detector-tracker over six frames (schematic)**
1. Frame 1: no previous pose, so the detector runs, then the tracker predicts keypoints inside the aligned crop.
2. Frames 2 to 4: the crop comes from the previous frame's keypoints, so only the tracker runs. This is where the frame rate comes from.
3. Frame 5: the tracker's person-presence output drops (the person stepped away), so on frame 6 the detector runs again.

**MediaPipe Pose Landmarker** packages a BlazePose variant. Per the docs, it returns 33 `Landmarks` with x and y normalized to [0, 1] by image width and height, a relative depth z (origin at the hip midpoint), and a `visibility` likelihood. It also returns `WorldLandmarks`: x, y, z in meters with the hip midpoint as origin.

Getting full 3D from one camera is its own problem, called **lifting**, and it is ill-posed for a single frame. Lesson 9 covers it together with video, where time helps. For the rest of this lesson, assume the 2D or world landmarks are given and the job is to turn them into an application decision.

Applications rarely use raw coordinates. They compute **joint angles**. The knee angle is the angle at the knee between the vector to the hip and the vector to the ankle:

$$
\theta_{\text{knee}} = \arccos\frac{\mathbf{u}\cdot\mathbf{v}}{\lVert\mathbf{u}\rVert\,\lVert\mathbf{v}\rVert}, \qquad \mathbf{u} = \text{hip} - \text{knee}, \quad \mathbf{v} = \text{ankle} - \text{knee}
$$
*In words: the dot product of u and v divided by the product of their lengths is the cosine of the angle between them, and the arc cosine turns it back into the angle. 180 degrees is a straight leg; smaller means more bent.*

**Animation: Knee angle from three image keypoints**
1. Image coordinates in pixels; y grows downward, which does not change the angle.
2. Vectors from the knee to each neighbor.
3. Dot product: (-52)(-42) + (-85)(83) = 2184 - 7055.
4. Lengths 99.64 and 93.02 give the cosine. Clamping avoids acos (arc cosine) errors when rounding pushes a straight leg to -1.0000000002.
5. The knee is bent to about 122 degrees, a partial squat.

**Predict:** A camera faces a person squatting toward it. In world coordinates (meters) hip = (0.10, 0, 0), knee = (0.12, 0.20, -0.36), ankle = (0.11, 0.62, -0.30): the thigh points at the camera. What knee angle do the 3D points give, and what does the 2D image (drop z) give?

*Answer:* 3D: u = (-0.02, -0.20, 0.36), v = (-0.01, 0.42, 0.06), cosine -0.356, so about 111 degrees, a real squat. 2D: u = (-0.02, -0.20), v = (-0.01, 0.42), cosine -0.992, so about 173 degrees, a nearly straight leg. The thigh is foreshortened toward the camera. Simplified: this drops z (an orthographic view); a real camera adds perspective, but the effect is the same. Film from the side; MediaPipe's world landmarks estimate depth, but depth is their noisiest axis, so check them against a side-view clip first.

**Predict:** In the knee-angle trace, the left hip is (210, 300) and the left ankle (220, 468). On one frame the model swaps the knee labels, so the point used as the left knee is the right knee at (300, 380). What angle does the app compute, and what happens to the rep counter?

*Answer:* u = (-90, -80), v = (-80, 88): cosine 0.011, so about 89 degrees instead of 121.7. One swapped label makes a partial squat look like a deep one, which crosses a 100 degree "down" threshold and can count a phantom rep. A swap of the *whole* leg (hip, knee and ankle all relabeled) is milder: you get the other leg's angle, which matters only for left versus right comparisons. Lesson 7 names this error an inversion; lesson 9's smoothing and a visibility check catch most single-frame swaps.

**Animation: Counting squats from knee angles: one threshold versus hysteresis**
1. One real squat over 16 frames. Keypoint jitter makes the angle wobble around 130 on the way down and up.
2. One threshold at 130 (down below, up when back above) counts a rep at frames 4, 11 and 13: three reps for one squat.
3. Hysteresis (two thresholds, so the state depends on the path, not only the current value): enter "down" only below 100 (frame 7), count a rep only when back above 160 (frame 14). Jitter between the thresholds does nothing: one rep.

> **key:** Keypoints are noisy, especially when occluded. Before writing rules on them: check per-keypoint visibility or score, prefer a side view for sagittal angles (bends in the side-view plane that splits the body into left and right) such as the knee (world landmarks estimate depth, but it is their noisiest axis), smooth over a few frames, and use two thresholds (hysteresis) rather than one.

**Quiz:** A squat-depth checker flags every rep as too shallow, but only for users who film from directly in front. What is the most likely cause?
A. The OKS sigma for knees is too large
B. Foreshortening: in a frontal 2D view the thigh points at the camera, so the 2D knee angle looks straighter than it is
C. The heatmap resolution is too low
D. Hysteresis thresholds are too far apart

*Answer:* B. Foreshortening: in a frontal 2D view the thigh points at the camera, so the 2D knee angle looks straighter than it is. A 2D angle measures the projection. When thigh or shin points toward the camera, it shrinks in the image and the projected angle opens up (111 degrees in 3D looked like 173 in the example). OKS sigmas only affect evaluation.

**Quiz:** Why can BlazePose drop its heatmap branch at inference and still benefit from it?
A. The heatmap and offset losses supervise shared features during training, and the regression head uses those features at inference
B. Heatmaps were only used to visualize results
C. The heatmaps are cached from the first frame
D. MediaPipe computes heatmaps on the GPU separately

*Answer:* A. The heatmap and offset losses supervise shared features during training, and the regression head uses those features at inference. The paper uses heatmap and offset losses only in training, then removes those output layers. They act as extra supervision that shapes the shared features, while the cheap regression head produces the coordinates at run time.

## Lesson 9: Pose in video: smoothing, tracking and temporal 3D lifting

Run a per-frame pose model on video and the keypoints wobble even when the person stands still: each frame is decoded independently, and a few pixels of noise in the knee becomes several degrees of noise in the knee angle. Lesson 8's 16-frame squat already showed it, with the angle bouncing around 130 degrees. The obvious fix, a moving average, trades jitter for lag: averaging the last five frames reports where the knee was two frames ago.

The **One Euro filter** (Casiez, Roussel and Vogel, CHI 2012) resolves that trade-off by adapting. It is a first-order low-pass filter, an exponential moving average (EMA), whose cutoff frequency rises with speed. When the signal barely moves, the cutoff is low and jitter is removed; when it moves fast, the cutoff is high and lag shrinks. Speed is estimated as the new sample minus the previous filtered value, divided by the sampling period, and that derivative is smoothed with its own fixed low-pass. The formula below is all this lesson needs; the optional streaming-sensor-pipelines course compares EMA, Kalman and running-median filters in more depth.

$$
f_c = f_{c,\min} + \beta\,\lvert \hat{\dot x}_i \rvert, \quad \alpha = \frac{1}{1 + \tau / T_e}, \quad \tau = \frac{1}{2\pi f_c}, \quad \hat x_i = \alpha x_i + (1 - \alpha)\hat x_{i-1}
$$
*T_e is the sampling period (1/30 s at 30 fps), hat x dot the smoothed speed, f_c,min the cutoff at rest and beta how fast the cutoff grows with speed. Larger alpha trusts the new sample more.*

```
import math
def alpha(cutoff, dt):
    tau = 1.0 / (2 * math.pi * cutoff)
    return 1.0 / (1.0 + tau / dt)

class OneEuro:
    def __init__(self, freq, mincutoff=1.0, beta=0.0, dcutoff=1.0):
        self.dt, self.mc, self.beta, self.dc = 1.0 / freq, mincutoff, beta, dcutoff
        self.x = self.dx = None
    def __call__(self, x):
        if self.x is None:
            self.x, self.dx = x, 0.0
            return x
        a_d = alpha(self.dc, self.dt)
        self.dx = a_d * (x - self.x) / self.dt + (1 - a_d) * self.dx
        a = alpha(self.mc + self.beta * abs(self.dx), self.dt)
        self.x = a * x + (1 - a) * self.x
        return self.x

raw = [170, 158, 131, 128, 133, 127, 104, 92, 95, 118, 129, 132, 128, 147, 165, 171]
f = OneEuro(freq=30, mincutoff=1.0, beta=0.05)
print([round(f(v)) for v in raw])
# [170, 164, 140, 131, 132, 129, 110, 96, 95, 108, 114, 124, 126, 141, 159, 168]
```
*Matches the authors' Python implementation to 1e-13 on this series. Units: degrees, so speed is in degrees per second and beta is in Hz per (degree per second), that is per degree.*

**Animation: Lesson 8's squat, filtered three ways**
1. Raw angles and three smoothed versions at 30 fps, all with lesson 8's hysteresis counter (down below 100, rep when back above 160). Raw: down at frame 7, rep at frame 14.
2. The 5-frame mean never drops below 100 (its minimum is 107), so this squat is never counted. Averaging flattened the bottom of the movement.
3. One Euro with beta 0.01 reaches 99 at frame 8, but lags on the way up: 159 at frame 15, so the rep is still pending when the clip ends. Too little beta means too much lag.
4. Beta 0.05 lets fast motion through: down at frame 7 (96), rep at frame 15 (168), one frame after raw, while the wobble near 130 is damped.

The authors give a two-step tuning recipe. Set beta to 0 and the minimum cutoff to a middle value such as 1 Hz. Hold the body part still or move it slowly, and lower the minimum cutoff until jitter is gone at an acceptable lag. Then move quickly and raise beta until lag is acceptable; start very small and change it by factors of 10. If slow jitter is the problem, lower the minimum cutoff; if fast lag is the problem, raise beta. RTMPose's pipeline smooths its outputs with a One Euro filter.

**Animation: Jitter versus lag on a simulated 17 s squat set (side view)**
1. RMS angle error in degrees while the person stands between reps (one simulated sequence, 5 px jitter, 30 fps). Means and One Euro with beta cut raw's 3.5 degrees; beta 0 stays within half a degree of raw over 20 jitter draws.
2. Best-fit delay in frames. Means of 5 and 9 lag 2 and 4 frames; beta 0 lags 5, because its cutoff never rises. One Euro with beta keeps the delay to 1 frame. Lab lesson 11 builds this set.

**Who is who across frames.** With several people, each frame's poses must be linked to the previous frame's tracks. Simple Baselines' tracker does it greedily: propagate each previous pose into the new frame with optical flow (the per-pixel motion estimated between two frames), score every pair by OKS between the propagated and the newly detected pose, and repeatedly link the highest-scoring pair; an unmatched pose starts a new track. Swapping box IoU for OKS uses the skeleton's shape, which helps when boxes overlap. Track lifecycles, Kalman motion models, SORT and ByteTrack and the MOT metrics are covered in the object-detection-counting course.

Getting 3D from one camera is ill-posed: many different 3D poses project to the same 2D image, so the image alone does not fix the answer. Yet Martinez et al. (2017) showed a strong baseline: "lift" 2D keypoints to 3D with a plain fully connected network (linear layers of 1024 units, batch norm, ReLU, dropout, residual connections). Batch norm rescales each feature by its mean and variance over the training batch, ReLU (rectified linear unit) outputs max(0, x), dropout randomly zeroes units during training so no single unit is relied on, and a residual connection adds a block's input back to its output.

On Human3.6M (3.6 million 3D poses of 11 actors recorded with motion capture, with matching video from four cameras), trained and tested on ground-truth 2D joints, it reached 37.1 mm PA-MPJPE (lesson 7). The authors note this is about 30% below the best published result they knew, 51.9 mm, from a method that did not get ground-truth 2D.

Two ingredients make lifting work better: good 2D input and time. Measured in MPJPE (lesson 7: millimeters after aligning the root joint), Martinez's 2D-to-3D network reached 62.9 mm (protocol #1) from fine-tuned Stacked Hourglass detections and 45.5 mm from ground-truth 2D, so 2D detection quality dominates. Then time: **VideoPose3D** (Pavllo et al., 2019) feeds a window of 2D poses to dilated temporal convolutions, 1D convolutions whose taps skip frames, so each block multiplies the receptive field by the kernel width 3. Four blocks cover 243 frames and predict the 3D pose of the center frame.

**Predict:** Single-frame lifting is ambiguous. A hip at (0, 0, 3.0) m and a knee pixel at (656.07, 488.57), focal length 900 px, principal point (640, 360): the knee lies on the camera ray through that pixel. If the thigh is 0.45 m long, how many knee positions fit, and does it matter for the knee angle?

*Answer:* Two: the ray meets the 0.45 m sphere around the hip at depth 2.80 m and 3.08 m, knees (0.050, 0.400, 2.800) and (0.055, 0.440, 3.078). Both project to the same pixel. With the ankle at (0.04, 0.82, 2.95) the knee angle is 133.2 degrees for one and 149.9 for the other. Here the shin lengths differ (0.446 vs 0.402 m), so known bone lengths would pick one, but the ankle has its own two-way choice and bone lengths vary by person. Motion over time, which VideoPose3D sees, removes most of these ties.

**Animation: VideoPose3D: temporal convolutions over 2D keypoints**
1. Input: the 2D keypoints of 243 consecutive frames, 34 numbers per frame, from any 2D detector.
2. A kernel-3 convolution, then residual blocks with dilations 3, 9, 27, 81: each block triples how many frames one output sees, so 3 x 3 x 3 x 3 x 3 = 243.
3. Output: the center frame's 3D joints. With 2D from a fine-tuned CPN (Cascaded Pyramid Network) keypoint detector it reports 46.8 mm MPJPE and 36.5 mm PA-MPJPE on Human3.6M; its single-frame variant gets 51.8 mm.
4. Back-projection for unlabeled video: project the predicted 3D back to 2D and penalize distance to the input keypoints, an autoencoder loss that needs no 3D labels.

> **key:** Video turns pose from a per-frame guess into a signal. Smooth it with a speed-adaptive filter, link people across frames by pose similarity, and when you need depth, let a temporal model look at many frames: motion settles what one frame cannot.

**Quiz:** A rep counter uses a 15-frame moving average to kill jitter. Users say counts arrive late and fast squats are missed. What should change?
A. A longer window, to remove more jitter
B. Lower the frame rate
C. A speed-adaptive filter such as One Euro, with beta raised until fast movements stop lagging
D. Remove the hysteresis thresholds

*Answer:* C. A speed-adaptive filter such as One Euro, with beta raised until fast movements stop lagging. A fixed moving average delays everything by about half its window and flattens the bottom of quick reps. One Euro raises its cutoff when the angle changes fast, so fast reps pass through with little lag while still smoothing the standing pauses.

**Quiz:** Why does VideoPose3D use dilated convolutions instead of stacking many ordinary kernel-3 temporal convolutions?
A. Each dilated block multiplies the receptive field by the kernel width, so 243 frames are covered in a few blocks with parameters growing only linearly
B. Dilated convolutions are required for 3D outputs
C. Ordinary convolutions cannot read 2D keypoints
D. Dilation removes the need for a 2D detector

*Answer:* A. Each dilated block multiplies the receptive field by the kernel width, so 243 frames are covered in a few blocks with parameters growing only linearly. With undilated kernel-3 layers the receptive field grows by 2 frames per layer, so 243 frames would need about 121 layers. Dilations 3, 9, 27, 81 grow it exponentially; the paper notes parameters grow only linearly with the number of blocks.

## Lesson 10: Your own skeleton: annotation, flip pairs, sigmas and fine-tuning

Sooner or later the 17 COCO keypoints are the wrong list: a dog, a robot arm, a tool tip, the corners of a product. A custom skeleton is three decisions. Which points, each with a name and an index. Which pairs are mirror images of each other. And how precisely people can click each point, which sets its OKS sigma. The rest of the pipeline (heatmaps, decoding, OKS, AP) is unchanged, which is why toolkits ask for exactly this metadata.

MMPose, for instance, reads COCO-format annotations (a flat `keypoints` list with v flags, `num_keypoints`, `area`, `bbox` per instance) and a dataset-info file. For each keypoint it holds a `type` of upper or lower, used by half-body augmentation, and a `swap` partner, the **flip pair** used by horizontal flipping. It also holds `skeleton_info` for drawing, `joint_weights` for the loss, and `sigmas` for OKS.

```
dataset_info = dict(
    dataset_name='hand_tool',
    keypoint_info={
        0: dict(name='tip', id=0, color=[255, 0, 0], type='upper', swap=''),
        1: dict(name='left_grip', id=1, color=[0, 255, 0], type='lower', swap='right_grip'),
        2: dict(name='right_grip', id=2, color=[0, 0, 255], type='lower', swap='left_grip'),
        3: dict(name='handle_end', id=3, color=[255, 255, 0], type='lower', swap=''),
    },
    skeleton_info={
        0: dict(link=('tip', 'left_grip'), id=0, color=[0, 255, 0]),
        1: dict(link=('tip', 'right_grip'), id=1, color=[0, 0, 255]),
        2: dict(link=('left_grip', 'handle_end'), id=2, color=[0, 255, 0]),
        3: dict(link=('right_grip', 'handle_end'), id=3, color=[0, 0, 255]),
    },
    joint_weights=[1.0, 1.0, 1.0, 1.0],
    sigmas=[0.013, 0.05, 0.05, 0.053],   # tip, handle_end: estimated below; grips: placeholders
)
```
*A dataset-info file in the format of MMPose's custom-dataset guide (not run here). Unpaired points get an empty swap.*

**Why flip pairs.** Horizontal flipping doubles the training data for free, but a mirrored left wrist looks exactly like a right wrist. So when the image flips, the labels must swap too. HRNet's code does it in two steps: mirror each x as width - 1 - x, then exchange every pair in `flip_pairs`, which for COCO is [1, 2], [3, 4], ... [15, 16] (eyes, ears, shoulders and so on). At test time `flip_back` does the same to the flipped image's heatmaps: mirror them and swap the paired channels before averaging.

**Predict:** You train on images with random horizontal flips but forget to swap the left and right labels. Nothing crashes and the loss goes down. What does the model learn about a person's left wrist?

*Answer:* Contradictory rules. In an unflipped front view the person's left wrist is on the image right; in a mirrored copy with unswapped labels, the left wrist label sits on the image left of a person who still faces the camera. The network sees both cases with identical faces and cannot tell them apart, so for left and right joints it hedges or picks a side at random. Inversions jump while the loss looks fine, because the loss averages over the confusion.

**Animation: Same network, three flip settings (600 test figures)**
1. Percentage of left and right joints placed closer to their mirror partner's truth than to their own (inversions). Correct swapping: 0.6%; no flip: 1.1%. One training run each, on synthetic stick figures.
2. Forgetting the swap: 51.6% of left and right joints land on the wrong side. Nothing crashed and the loss went down.

The experiment behind the chart: 13-joint stick figures rendered at 64x64 with a face drawn when they face the camera, so the face is the only cue for which side is left. One small encoder-decoder CNN was trained three times on 8000 figures (1200 steps of batch 32, 1.6 to 3.5 minutes each on 2 CPU threads): without flips, with flips and correct pair swapping, and with flips but no swap. Same data, same seed, same steps, one run per setting: the 0.6% versus 1.1% gap is too small to read from one run, while 51.6% is not. Mean error with DARK decoding: 0.66 px without flips, 0.63 px with correct swapping, 6.98 px without the swap, while the head, which has no partner, stays at 0.24 px.

**Choosing sigmas.** COCO measured each keypoint's spread on 5000 images annotated more than once, $\sigma_i^2 = E[d_i^2 / s^2]$, with d the annotation disagreement and s the object scale, then set $\kappa_i = 2\sigma_i$. Do the same: have two or three people label a few hundred instances. In a simulation with three annotators per instance on 200 objects (d measured from each click to the mean of the three, an assumption, since COCO does not spell out the estimator), a sharp tool tip gave sigma 0.0134 and a vague handle center 0.0534. At s = 100 px their OKS tolerances s x kappa are 2.7 px and 10.7 px.

> **warn:** Copying COCO's sigmas onto new keypoints makes OKS meaningless: a nose sigma (0.026) on a vague point punishes the model for annotator noise, and a hip sigma (0.107) on a sharp point hides real errors. pycocotools also hard-codes the 17 COCO sigmas in `setKpParams`; for a custom set, assign `coco_eval.params.kpt_oks_sigmas = np.array([...])` before `evaluate()`, or every score is wrong.

**Augmentation and the loss.** The released HRNet COCO 256x192 config shows a typical top-down recipe: flip with probability 0.5; scale by a factor drawn from N(1, 0.35) clipped to 0.65 to 1.35; rotate by N(0, 45) degrees clipped to 90, applied 60% of the time; and **half-body** augmentation with probability 0.3 when more than 8 joints are labeled, which crops around only the upper-body or only the lower-body joints (box enlarged 1.5x) so the model learns from partial people. The loss is lesson 2's weighted MSE: target weight 0 for v = 0 joints, so missing labels add no gradient.

**Fine-tuning in a toolkit.** Start from a COCO-pretrained checkpoint: the backbone already knows edges, parts and people, and only the head must learn your points. In MMPose you point a config's train and val dataloaders at your COCO-format files, set `metainfo=dict(from_file='configs/_base_/datasets/custom.py')`, set `load_from` to the pretrained weights (which, per the docs, loads weights but restarts training), and run `python tools/train.py your_config.py`, then `tools/test.py` with your checkpoint. The final head layer must output your K channels, so it is re-initialized. For ViT backbones, the optional vision-fine-tuning course covers per-layer learning rates and other transfer details.

> **key:** A custom skeleton is metadata: names, flip pairs, sigmas, and upper or lower body. Get the flip pairs wrong and the model silently confuses left and right; get the sigmas wrong and your OKS numbers measure nothing. Estimate sigmas from repeated annotation, and test the flip mapping on one image by eye.

**Quiz:** Your custom set has `left_paw` and `right_paw`, but the flip-pair list is empty. Training with flip augmentation gives low loss. What will an error analysis (lesson 7) most likely show?
A. Mostly misses
B. Mostly swaps with other animals
C. Only jitter
D. A high rate of inversions between left_paw and right_paw

*Answer:* D. A high rate of inversions between left_paw and right_paw. About half the training samples are flipped without swapping, which teaches the mirrored rule while the unflipped half teaches the original one, so the model cannot tell them apart from the image and puts each paw label on the wrong side much of the time. Those are inversions: near another part of the same instance, not near its own.

**Quiz:** You add a keypoint for the center of a rounded handle, where annotators disagree by about 5% of object size. Which sigma choice keeps OKS meaningful?
A. COCO's nose sigma, 0.026, to be strict
B. Any value, since sigma only affects training
C. About 0.05, estimated from repeated annotations as COCO did
D. Zero, so only exact hits count

*Answer:* C. About 0.05, estimated from repeated annotations as COCO did. Sigma is the annotators' own spread relative to object scale. Using 0.026 would score human-level predictions as poor; zero is undefined in the formula. In heatmap models sigma only enters evaluation (an OKS loss as in YOLO-Pose would also use it), so it must match the label noise.

## Lesson 11: Lab: a squat counter from keypoints, end to end

This lab builds the whole app from lesson 8: keypoints in, rep count out. A real build runs a pose model on a squat video. Nothing is downloaded here, so the video is replaced by a simulation with a known answer: a 3D leg (hip, knee, ankle) squats five times in 17 seconds at 30 fps, its knee angle going from 177 down to 82 degrees and back, with a one-second stand between reps. A pinhole camera (focal length 900 px) films it from the front and from the side, and every projected keypoint gets 5 px of random jitter, like a per-frame model. Every count below comes from this one simulated sequence (one jitter draw). Here the pinhole camera just divides x and y by depth and multiplies by the focal length (plus the image center); the optional reference-marker-measurement course covers real cameras and calibration.

```
import numpy as np, math
FPS = 30; t = np.arange(0, 17, 1 / FPS)
ph = np.mod(t, 3.4)                      # 2.4 s squat, then 1 s standing
theta = np.where(ph < 2.4, 177 - 47.5 * (1 - np.cos(2 * np.pi * ph / 2.4)), 177.0)

def leg3d(th):                           # camera frame: x right, y down, z away (m)
    bend = np.deg2rad(180 - th)
    ank = np.array([-0.12, 1.0, 3.0])
    kne = ank + 0.43 * np.array([0, -math.cos(0.45 * bend), -math.sin(0.45 * bend)])
    hip = kne + 0.45 * np.array([0, -math.cos(0.55 * bend), math.sin(0.55 * bend)])
    return hip, kne, ank                 # knee moves toward the front camera

def project(P, cam, f=900.0):
    if cam == 'side':                     # camera 3 m to the person's side
        P = np.array([3.0 - P[2], P[1], P[0] + 3.0])
    return np.array([f * P[0] / P[2] + 640, f * P[1] / P[2] + 360])
```
*Core of the simulation (NumPy). Each frame: build the 3D leg, project it, add N(0, 5 px) jitter, compute the knee angle with lesson 8's formula.*

**Predict:** The person squats to 82 degrees. Roughly what knee angle does the *front* camera's 2D image give at the bottom of a squat, and how many of the 5 reps will a counter with thresholds 110 and 160 report?

*Answer:* About 168 degrees, and zero reps. From the front the thigh points at the lens and shrinks in the image, so the 2D angle at the deepest frame is 167.6 degrees and never drops below 154 in the whole clip. Neither 130 nor 110 is ever crossed. The side view reads 87.1 at that frame. This is lesson 8's foreshortening, now as a counting failure.

**Animation: Knee angle at the deepest frame, degrees**
1. The 3D angle is the truth, 82 degrees. The side view sees the bend in its image plane and reports 87 at that frame, off only by jitter.
2. The front view sees the thigh pointing at the lens, foreshortened: about 168 degrees (174 without jitter), a nearly straight leg, at the moment of deepest squat.

**Counting.** Two counters run on each signal: one threshold at 130 degrees (down below, rep when back above) and lesson 8's hysteresis (down below 110, rep when back above 160). The side-view signal is also run through a 5-frame mean and a One Euro filter (minimum cutoff 1 Hz, beta 0.01) from lesson 9.

**Animation: Reps counted (truth: 5)**
1. With the true 3D angle both counters get 5. From the front, the 2D angle never goes below 154 degrees, so both counters report 0.
2. Side view, raw: jitter makes the angle cross 130 several times per rep, so one threshold reports 8 on this sequence (5 to 11 over 20 jitter draws). Hysteresis reports 5 on every draw.
3. Smoothing alone also fixes the single-threshold counter here (5, and in 19 of 20 jitter draws), but in practice use both: smoothing removes small jitter, hysteresis survives larger glitches.

**Latency.** Building the simulated 3D leg, the angle and the One Euro filter cost about 5 to 8 microseconds per frame in plain Python on a laptop (20,000 frames; timings vary with load). The pose model dominates a real pipeline: RTMPose's paper reports RTMPose-m at 90+ FPS on an Intel i7-11700 CPU, about 11 ms per frame, and MediaPipe's lite, full and heavy bundles trade speed for accuracy. Measure your model on your device; nothing model-side was run here.

```
import cv2, mediapipe as mp            # not run here: no video or model download
BaseOptions = mp.tasks.BaseOptions
PoseLandmarker = mp.tasks.vision.PoseLandmarker
Options = mp.tasks.vision.PoseLandmarkerOptions
Mode = mp.tasks.vision.RunningMode
opts = Options(base_options=BaseOptions(model_asset_path='pose_landmarker_lite.task'),
               running_mode=Mode.VIDEO, num_poses=1)
cap = cv2.VideoCapture('squats.mp4'); fps = cap.get(cv2.CAP_PROP_FPS)
smooth, counter, i = OneEuro(fps, 1.0, 0.01), Hysteresis(110, 160), 0
with PoseLandmarker.create_from_options(opts) as lm:
    while True:
        ok, frame = cap.read()
        if not ok: break
        img = mp.Image(image_format=mp.ImageFormat.SRGB,
                       data=cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
        res = lm.detect_for_video(img, int(1000 * i / fps)); i += 1
        if not res.pose_world_landmarks: continue
        w = res.pose_world_landmarks[0]   # meters, origin at hip midpoint
        hip, knee, ank = w[23], w[25], w[27]  # left hip, knee, ankle
        if min(hip.visibility, knee.visibility, ank.visibility) < 0.5: continue
        a = knee_angle([hip.x, hip.y, hip.z], [knee.x, knee.y, knee.z], [ank.x, ank.y, ank.z])
        counter.update(smooth(a))
print(counter.reps)
```
*The same pipeline on a real video with MediaPipe Pose Landmarker in VIDEO mode, per its Python guide. OneEuro is lesson 9's class; knee_angle and Hysteresis are lesson 8's formula and counter.*

> **warn:** Two things this simulation leaves out, and a real video will not: occlusion, where the far leg in a side view is hidden and its landmarks are guesses (check `visibility` and use the near leg), and swapped labels, where the knee jumps to the other leg for a frame (lesson 8). Validate against hand counts on a few real clips from each camera angle before trusting a number.

> **key:** An application decision needs four stages, each with its own failure: keypoints (check visibility), geometry (3D or a camera angle that sees the motion), time (smoothing with little lag), and a rule with hysteresis. The model is only the first stage.

**Quiz:** Your counter works on side-view clips but reports zero reps on most front-view clips. Which change fixes it with the least work?
A. Ask users to film from the side, or use 3D world landmarks once their depth is checked on front-view clips
B. Lower the down threshold to 60 degrees
C. Increase the One Euro beta
D. Use a bigger 2D model

*Answer:* A. Ask users to film from the side, or use 3D world landmarks once their depth is checked on front-view clips. From the front, the thigh points at the camera and the 2D angle stays near straight (154 to 180 degrees in the simulation), so no threshold separates down from up. A side view restores the bend; world landmarks can too, but their depth is a single-image estimate, so check it first. A bigger 2D model cannot see depth that the projection removed.

## Sources

- [Newell et al., Stacked Hourglass Networks for Human Pose Estimation (arXiv 1603.06937)](https://arxiv.org/abs/1603.06937)
- [Xiao et al., Simple Baselines for Human Pose Estimation and Tracking (arXiv 1804.06208)](https://arxiv.org/abs/1804.06208)
- [Simple Baselines inference code (heatmap decoding)](https://github.com/microsoft/human-pose-estimation.pytorch/blob/master/lib/core/inference.py)
- [Sun et al., Deep High-Resolution Representation Learning for Human Pose Estimation (arXiv 1902.09212)](https://arxiv.org/abs/1902.09212)
- [Cao et al., Realtime Multi-Person 2D Pose Estimation using Part Affinity Fields (arXiv 1611.08050)](https://arxiv.org/abs/1611.08050)
- [COCO keypoint evaluation (OKS and sigmas)](https://cocodataset.org/#keypoints-eval)
- [pycocotools cocoeval.py (computeOks)](https://github.com/cocodataset/cocoapi/blob/master/PythonAPI/pycocotools/cocoeval.py)
- [Bazarevsky et al., BlazePose: On-device Real-time Body Pose tracking (arXiv 2006.10204)](https://arxiv.org/abs/2006.10204)
- [MediaPipe Pose Landmarker for Python (output format)](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker/python)
- [Martinez et al., A simple yet effective baseline for 3d human pose estimation (arXiv 1705.03098)](https://arxiv.org/abs/1705.03098)
- [Zhang et al., Distribution-Aware Coordinate Representation for Human Pose Estimation (DARK, arXiv 1910.06278)](https://arxiv.org/abs/1910.06278)
- [Huang et al., The Devil is in the Details: Delving into Unbiased Data Processing for Human Pose Estimation (UDP, arXiv 1911.07524)](https://arxiv.org/abs/1911.07524)
- [Sun et al., Integral Human Pose Regression (arXiv 1711.08229)](https://arxiv.org/abs/1711.08229)
- [Li et al., SimCC: a Simple Coordinate Classification Perspective for Human Pose Estimation (arXiv 2107.03332)](https://arxiv.org/abs/2107.03332)
- [Jiang et al., RTMPose: Real-Time Multi-Person Pose Estimation based on MMPose (arXiv 2303.07399)](https://arxiv.org/abs/2303.07399)
- [Xu et al., ViTPose: Simple Vision Transformer Baselines for Human Pose Estimation (arXiv 2204.12484)](https://arxiv.org/abs/2204.12484)
- [Newell, Huang and Deng, Associative Embedding: End-to-End Learning for Joint Detection and Grouping (arXiv 1611.05424)](https://arxiv.org/abs/1611.05424)
- [Cheng et al., HigherHRNet: Scale-Aware Representation Learning for Bottom-Up Human Pose Estimation (arXiv 1908.10357)](https://arxiv.org/abs/1908.10357)
- [Maji et al., YOLO-Pose: Enhancing YOLO for Multi Person Pose Estimation Using Object Keypoint Similarity Loss (arXiv 2204.06806)](https://arxiv.org/abs/2204.06806)
- [Ronchi and Perona, Benchmarking and Error Diagnosis in Multi-Instance Pose Estimation (arXiv 1707.05388)](https://arxiv.org/abs/1707.05388)
- [Pavllo et al., 3D human pose estimation in video with temporal convolutions and semi-supervised training (VideoPose3D, arXiv 1811.11742)](https://arxiv.org/abs/1811.11742)
- [Casiez, Roussel and Vogel, the 1 Euro Filter page (CHI 2012 paper, tuning, implementations)](https://gery.casiez.net/1euro/)
- [HRNet reference code: dataset, targets, flip pairs, half-body augmentation, MPII PCKh](https://github.com/leoxiaobin/deep-high-resolution-net.pytorch)
- [MMPose: customize datasets (keypoint_info, swap, sigmas)](https://mmpose.readthedocs.io/en/latest/advanced_guides/customize_datasets.html)
