# Convolutional neural networks

Why images need a different layer than an MLP, how convolution, padding, stride, channels, pooling and its backward pass work, how to compute it fast, and how LeNet, AlexNet, VGG, ResNet and ConvNeXt use it.

ML foundations · Foundation · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/convolutional-neural-networks

Why it matters: Convolutions are the core idea behind most computer vision models and still appear inside modern architectures.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md)

## What you will learn

- Explain why locality, weight sharing and translation equivariance make convolution a better image layer than a fully connected one
- Compute a 1-D or 2-D convolution by hand, and a layer's output size, parameter count and multiply-adds
- Compute receptive fields through stacks of convolutions and pooling layers
- Derive the weight and input gradients of a convolution and of max pooling, and check them numerically
- Explain im2col lowering to matrix multiply and its memory cost, and where FFT and Winograd methods fit
- Train a small CNN on MNIST and compare it with an MLP on accuracy, parameters and shift robustness
- Explain the design ideas of AlexNet, VGG, Inception, ResNet, depthwise and dilated convolutions, and ConvNeXt
- Identify where CNN invariances break: aliasing under shifts, scale and rotation, and texture bias

## Lesson 1: Why a flattened MLP is the wrong shape for images

In the Neural networks and backpropagation course, an MLP read MNIST digits by **flattening** each 28 x 28 image into a list of 784 numbers and feeding them to a hidden layer of 100 units. It reached about 97% test accuracy. That works, but the flattening throws away something important: which pixels are next to which.

Think of a tiny 1-D image of 10 pixels with a short bright stroke at pixels 2 and 3. Each hidden unit has one weight per pixel, so the unit learns that ink *at pixels 2 and 3* matters. Move the same stroke to pixels 5 and 6 and a completely different set of weights sees it. The MLP has to learn the stroke again, separately, at every position.

**Animation: The same stroke, two positions, two different sets of weights**
1. A 10-pixel image with a stroke at pixels 2 and 3. A hidden unit's weights w2 and w3 multiply the ink; all other weights multiply zero.
2. Shift the stroke right by 3 pixels. Now w5 and w6 see the ink, and w2, w3 see nothing. What the unit learned about the stroke at pixels 2 and 3 does not transfer.

The second problem is size. A colour photo at 224 x 224 pixels has $224 \times 224 \times 3 = 150{,}528$ input numbers. One fully connected layer to just 1,000 hidden units needs $150{,}528 \times 1{,}000$ weights plus 1,000 biases: **150,529,000 parameters**, before the network has learned anything about edges or shapes. Every one of those weights must be learned from data, so the model needs a lot of examples and overfits easily.

```
def shift(X, dx):  # move image content dx pixels right, fill with 0
    if dx == 0: return X
    out = torch.zeros_like(X)
    out[..., :, dx:] = X[..., :, :-dx]
    return out

for dx in [0, 1, 2, 3, 4, 6]:
    print(dx, evaluate(mlp, test, dx))   # (loss, accuracy) on 10,000 test digits
```
*Test the trained MLP (784-100-10, trained with the same recipe as in the prereq course) on test digits slid sideways. Real output from one run is shown in the next figure.*

**Predict:** MNIST digits are roughly centred in their 28 x 28 frame. Retrained here, the MLP scores 97.3% on the normal test set (the prereq run gave 97.2%; runs vary slightly). What do you expect if every test digit is moved 2 pixels to the right, a shift a person would barely notice?

*Answer:* It falls to **80.1%**. At 3 pixels it is 57.0%, at 4 pixels 36.1%, and at 6 pixels 9.9%, about chance for 10 classes. The MLP never saw digits in those positions during training, and nothing in its structure says that a stroke at column 12 is the same thing as a stroke at column 10.

**Animation: MLP test accuracy when digits are shifted right**
1. Accuracy (%) of the 784-100-10 MLP on the 10,000 MNIST test digits, shifted right by 0 to 6 pixels. One pixel costs 2.1 points; four pixels cost 61.2.

Images have two properties that an MLP ignores:

- **Locality.** A pixel is strongly related to its neighbours and only weakly to pixels far away. Edges, corners and strokes are small, local patterns.
- **The same pattern can appear anywhere.** A vertical stroke means the same thing at the left of the image as at the right, so a detector that works in one place should work in every place.

A **convolutional neural network** (CNN) builds both properties into the layer itself. Each unit looks only at a small patch, and the same small set of weights is slid across every position. The rest of this course builds that layer from scratch, trains it, and follows it into the architectures that made deep learning work for vision.

> **key:** An MLP treats a picture as an unordered list of numbers. A CNN keeps the 2-D grid, looks at small neighbourhoods, and reuses the same detector at every position.

**Quiz:** Why does the MLP's accuracy collapse when digits are shifted by a few pixels?
A. Shifting changes the brightness of the image
B. Each weight is tied to one pixel position, so patterns learned at one position do not transfer to another
C. The MLP has too few hidden units to store shifted digits
D. Shifted digits fall outside the 28 x 28 frame and are cut off

*Answer:* B. Each weight is tied to one pixel position, so patterns learned at one position do not transfer to another. A shift of 2 to 4 pixels keeps the digit inside the frame and keeps its brightness. What changes is which input positions hold the ink, and in a fully connected layer every position has its own independent weights. Nothing ties the weights at column 10 to those at column 12.

## Lesson 2: Convolution: one small dot product, slid across the image

Start in one dimension. Take a row of 8 pixels, $x = [0, 0, 1, 1, 1, 0, 0, 0]$, and a **kernel** (also called a **filter**) of 2 weights, $k = [-1, 1]$. Place the kernel over pixels 0 and 1, multiply pixel by weight, and add: $0 \cdot (-1) + 0 \cdot 1 = 0$. Slide one pixel right and repeat. Each position gives one output number. The output row is called a **feature map**, because it records how strongly the feature the kernel looks for is present at each position.

**Animation: Sliding the kernel [-1, 1] along a row of pixels**
1. Window at pixels 0 and 1: (0)(-1) + (0)(1) = 0. Both pixels are equal, so the output is 0.
2. Window at pixels 1 and 2: (0)(-1) + (1)(1) = 1. The ink starts here, so the output is positive.
3. Window at pixels 2 and 3: (1)(-1) + (1)(1) = 0. Both pixels are equal, so the output is 0.
4. Window at pixels 4 and 5: (1)(-1) + (0)(1) = -1. The ink ends here, so the output is negative.
5. All 7 outputs: y = [0, 1, 0, 0, -1, 0, 0]. The kernel [-1, 1] is a tiny edge detector: +1 where the stroke begins, -1 where it ends, 0 inside flat regions.

The output is shorter than the input, 7 instead of 8, because a 2-wide kernel fits in only 7 positions. Padding, in lesson 5, fixes that when it matters. Notice also that the kernel has just **2 weights**, no matter how long the row is.

In two dimensions the kernel is a small grid, here 3 x 3, and it slides both across and down. Below, a 5 x 5 image is low (1) on the left three columns and high (5) on the right two. The kernel has $-1$ in its left column, $0$ in the middle and $+1$ on the right, so it computes (sum of the right column) minus (sum of the left column) of each 3 x 3 window.

**Animation: A 3 x 3 vertical-edge kernel sliding over a 5 x 5 image**
1. Top-left window (rows 0 to 2, columns 0 to 2): all ones. Right column sum 3 minus left column sum 3 gives output 0. No edge here.
2. Shift one column right (columns 1 to 3): the right column now holds 5s. 15 minus 3 gives 12, a strong response: the window straddles the edge.
3. Columns 2 to 4: right column 15, left column 3, output 12 again. The edge is still inside the window.
4. Slide down one row: the image is the same in every row, so every row of the output repeats [0, 12, 12]. The full output is a 3 x 3 feature map.

$$
S(i, j) = \sum_{m=0}^{k-1} \sum_{n=0}^{k-1} I(i + m,\, j + n)\, K(m, n)
$$
*Output S at row i, column j: lay the k x k kernel K over the image I with its corner at (i, j), multiply elementwise, add. A bias b is usually added to every output.*

A note on names. In mathematics and signal processing, **convolution** flips the kernel before sliding it: $\sum I(i - m, j - n) K(m, n)$. The formula above, with no flip, is called **cross-correlation**. Goodfellow, Bengio and Courville's *Deep Learning* (chapter 9) points out that many machine learning libraries implement cross-correlation but call it convolution, and so does this course. For a learned kernel the difference does not matter: training simply learns the flipped weights. It matters only when you copy a hand-designed kernel from a signal processing text, or compare against `np.convolve`, which does flip.

**Animation: The 1-D sliding dot product in code**
1. The kernel length k is 2, so there are 8 - 2 + 1 = 7 output positions.
2. Position i = 2: the window is x[2:4] = [1, 1]. The products are -1 and 1, and they cancel.
3. Position i = 4: window [1, 0], so -1 + 0 = -1, the falling edge.
4. np.correlate computes the same thing in one call; np.convolve flips the kernel first, so its signs come out reversed.

> **warn:** Deep learning "convolution" (PyTorch `Conv2d`, TensorFlow `Conv2D`) is cross-correlation: no kernel flip. `np.convolve` and `scipy.signal.convolve` do flip. Mixing them silently negates or mirrors an asymmetric kernel.

**Quiz:** A 3 x 3 kernel slides with no padding over a 6 x 6 image, one pixel at a time. How large is the feature map?
A. 6 x 6
B. 3 x 3
C. 4 x 4
D. 9 x 9

*Answer:* C. 4 x 4. The kernel's top-left corner can sit at columns 0 to 3 (4 positions) before its right edge would leave the image, and the same for rows. In general an n-wide input and k-wide kernel give n - k + 1 outputs per dimension: 6 - 3 + 1 = 4.

**Quiz:** You run the 1-D example with np.convolve(x, w, 'valid') instead of np.correlate(x, w, 'valid'). What do you get?
A. [0, -1, 0, 0, 1, 0, 0]: the same pattern with signs reversed, because the kernel is flipped to [1, -1]
B. Exactly the same output
C. An output of length 8
D. An error, because np.convolve needs a symmetric kernel

*Answer:* A. [0, -1, 0, 0, 1, 0, 0]: the same pattern with signs reversed, because the kernel is flipped to [1, -1]. True convolution flips the kernel, turning [-1, 1] into [1, -1], so each output changes sign. For a symmetric kernel such as [1, 2, 1] the two operations agree.

## Lesson 3: Kernels as feature detectors: edges in a real digit

What a kernel detects depends only on its weights. The kernel in the last lesson answered "is it brighter on the right than on the left?". Image processing has used hand-designed kernels like this for decades. The **Sobel** kernels are a classic pair:

- $S_x$ = rows $[-1, 0, 1]$, $[-2, 0, 2]$, $[-1, 0, 1]$ responds to **vertical edges** (brightness changing from left to right).
- $S_y$ is its transpose and responds to **horizontal edges** (brightness changing from top to bottom).

The middle row (or column) is weighted 2 to favour the centre of the window. Libraries differ in sign convention (scikit-image documents the same kernels with signs reversed); only the sign of the response changes.

Here they are applied to a real MNIST test digit, a 7. To fit the figure, the central 24 x 24 pixels are averaged in 2 x 2 blocks down to 12 x 12, with ink from 0 (paper) to 1 (black ink). Larger values mean more ink, so a positive $S_x$ response means more ink on the right. The image is padded with one ring of zeros so the output stays 12 x 12; padding is the topic of lesson 5.

**Animation: Sobel kernels on a 12 x 12 MNIST digit**
1. The digit 7 (ink 0 to 1, multiplied by 3 here only so it shows on the same colour scale as the responses). A horizontal bar on top, a diagonal stroke down to the left.
2. After S_x (vertical edges). Positive (blue) where ink begins as you move right, the stroke's left side; negative (red) where it ends. The flat top bar gives almost nothing inside it.
3. After S_y (horizontal edges). The top bar lights up strongly: positive along its top edge, negative along its bottom edge. The diagonal stroke responds to both kernels.
4. S_x followed by ReLU, max(0, v): only the left sides of strokes remain. This positive map is what a CNN layer passes on: "left edge of a stroke is here".

Each feature map is a new image that answers one question at every position. A layer with 8 kernels turns one image into 8 such maps, and the next layer can combine them: a top bar plus a diagonal to the lower left is roughly what makes a 7.

The key step from image processing to deep learning is this: **do not design the kernels, learn them.** The kernel weights are parameters like any others. Put the convolution inside a network, compute the loss, backpropagate, and gradient descent shapes the 25 numbers of a 5 x 5 kernel into whatever detector reduces the loss. In the lab later in this course, a CNN trained only on digit labels ends up with first-layer kernels that look like oriented edge detectors, much like Sobel.

> **tip:** Blur, sharpen and edge kernels are all the same operation with different weights. A 3 x 3 kernel of all 1/9 replaces each pixel with the mean of its neighbourhood (a blur); a kernel with 1 in the centre and zeros elsewhere returns the image unchanged.

**Quiz:** Which feature does the kernel with rows [1, 1, 1], [0, 0, 0], [-1, -1, -1] respond to most strongly (positive output)?
A. A vertical edge, bright on the left
B. A uniformly bright patch
C. A horizontal edge, brighter above than below
D. A single bright pixel in the centre

*Answer:* C. A horizontal edge, brighter above than below. The output is (sum of the top row of the window) minus (sum of the bottom row). It is large and positive when the top is bright and the bottom dark: a horizontal edge. On a uniform patch the two rows cancel to 0.

**Quiz:** Why apply ReLU after the convolution, instead of passing the raw responses on?
A. Without a nonlinearity, stacked convolutions collapse into a single convolution, just as stacked linear layers collapse into one
B. ReLU makes the convolution faster
C. ReLU is needed to keep the output the same size as the input
D. Negative values cannot be stored in a feature map

*Answer:* A. Without a nonlinearity, stacked convolutions collapse into a single convolution, just as stacked linear layers collapse into one. A convolution is linear, and a convolution of a convolution is another convolution. As with the MLP's hidden layers, a nonlinearity between layers is what lets depth build new features, here an "is there a left edge" map with negatives removed.

## Lesson 4: Three ideas: local connections, shared weights, equivariance

*Deep Learning* (chapter 9) names three ideas that make convolution a good layer for images: **sparse interactions**, **parameter sharing** and **equivariance to translation**. All three are visible if you write a 1-D convolution as an ordinary matrix multiply, the operation an MLP layer performs.

Take a 9-pixel input and a 3-wide kernel $[1, 2, 1]$, giving 7 outputs. A fully connected layer from 9 inputs to 7 outputs is a 7 x 9 weight matrix with 63 free numbers. The convolution is the same multiply with a very particular matrix.

**Animation: A 1-D convolution as a 7 x 9 weight matrix**
1. Fully connected: 63 independent weights. Every output depends on every input pixel (values here are random, for illustration).
2. Sparse interactions: each output uses only 3 neighbouring inputs, so all weights outside a diagonal band are zero. 21 nonzero weights.
3. Parameter sharing: every row uses the same 3 weights [1, 2, 1], each shifted one column right. The whole matrix is described by 3 numbers. This banded, repeated matrix is exactly what convolution computes.

**Sparse interactions** cut both parameters and compute. Each output costs $k$ multiplies instead of $n$. *Deep Learning* gives a striking example: detecting vertical edges in a 320 x 280 image with a 2-element kernel takes 267,960 floating-point operations, while the same transformation as a dense matrix would need over eight billion matrix entries, so convolution is four billion times more efficient to represent and about 60,000 times more efficient to compute.

**Parameter sharing** means the kernel is learned once and used everywhere. For a 28 x 28 input mapped to 8 output maps of 28 x 28, a dense layer needs 4,923,520 parameters; 8 kernels of 5 x 5 with biases need 208.

**Equivariance to translation** means: shift the input, and the output shifts by the same amount. Formally a function $f$ is equivariant to a shift $g$ when $f(g(x)) = g(f(x))$. Because every output position applies the same weights, a pattern produces the same response wherever it appears, just at a different place.

**Animation: Shift the input, and the feature map shifts with it**
1. Input with a bump at pixels 2 to 4, convolved with [1, 2, 1]. The response peaks at 8 at output position 2.
2. Shift the input 2 pixels right. The output is the same pattern [1, 5, 8, 5, 1], also shifted 2 positions right. The detector did not need to relearn anything.

> **warn:** Equivariance is not invariance. A convolution's output moves when the input moves; it does not stay the same. Getting a final answer that ignores position ("there is a 7 somewhere") takes more machinery, such as pooling, and lesson 14 shows that real CNNs only partly achieve it.

*Deep Learning* describes a convolutional layer as a fully connected layer with an **infinitely strong prior**: the weights for one unit must be zero outside a small region and identical to its neighbour's weights, shifted. That prior is right for images, where edges look the same everywhere. It is wrong when position matters, for example in tightly cropped faces where the top of the image should look for eyebrows and the bottom for a chin. Convolution is also not naturally equivariant to scaling or rotation.

**Quiz:** A layer maps a 28 x 28 single-channel image to 8 feature maps of 28 x 28 with 5 x 5 kernels. How many multiply-adds does it perform per image (ignoring biases and the zero padding at the borders)?
A. 208
B. 156,800
C. 4,917,248
D. 784

*Answer:* B. 156,800. Each of the 8 x 28 x 28 = 6,272 outputs needs 5 x 5 = 25 multiply-adds: 156,800. Parameters (208) are far fewer than operations, because each weight is reused at all 784 positions.

**Quiz:** Which task most clearly violates the assumptions behind convolution?
A. Finding edges in satellite images
B. Classifying handwritten digits that can appear anywhere on a page
C. Predicting a value from a table of 20 unrelated columns such as age, income and zip code
D. Detecting cats in photos

*Answer:* C. Predicting a value from a table of 20 unrelated columns such as age, income and zip code. Convolution assumes neighbouring inputs are related and the same pattern can appear at any position. Columns of a table have no spatial order: column 3 is not "next to" column 4 in any meaningful way, so sharing a kernel across them makes no sense.

## Lesson 5: Padding, stride and the output-size formula

Three settings control where the kernel goes and how large the feature map comes out. Getting them wrong is the most common shape bug in CNN code, so it is worth doing by hand once.

- **Padding** $p$: add $p$ pixels of zeros around the border before sliding. Without it every layer shrinks the map by $k - 1$, and border pixels are visited by fewer windows than central ones.
- **Stride** $s$: move the kernel $s$ pixels per step instead of 1. Stride 2 keeps every second output and halves the map, a cheap way to **downsample**.
- **Dilation** $d$: space the kernel's taps $d$ pixels apart, covering a wider area with the same weights (lesson 13).

**Animation: Padding 1 and stride 2 on a 7-pixel row, kernel [1, 0, -1]**
1. The 7-pixel input padded with one zero at each end (p = 1). Kernel [1, 0, -1] computes left neighbour minus right neighbour.
2. Stride 1: the window starts at every position, giving 7 outputs, the same length as the input. That is why p = (k - 1) / 2 is called "same" padding for odd k.
3. Stride 2: the window starts at positions 0, 2, 4 and 6 only. 4 outputs: [-1, 0, -8, 9], every second value of the stride-1 result.

$$
n_{\text{out}} = \left\lfloor \frac{n + 2p - d\,(k - 1) - 1}{s} \right\rfloor + 1
$$
*PyTorch's Conv2d documentation gives this formula, per spatial dimension. With dilation d = 1 it reduces to floor((n + 2p - k) / s) + 1, the form in the CS231n notes.*

Check it on cases you will meet again:

- $n=7, k=3, p=1, s=2$: $\lfloor 6/2 \rfloor + 1 = 4$, the figure above.
- $n=28, k=5, p=2, s=1$: 28. Same padding keeps MNIST maps at 28 x 28 (the lab network).
- $n=227, k=11, p=0, s=4$: 55. The CS231n notes use this for AlexNet's first layer, whose paper says 224 x 224 input, and note that 224 does not divide evenly, so 227 is what makes the arithmetic work.
- $n=224, k=7, p=3, s=2$: 112. ResNet's first layer, which halves 224 to 112.
- $n=10, k=3, p=0, s=3$: 3. The floor silently drops the last pixel: windows start at 0, 3 and 6, and pixel 9 is never read.

**Animation: Output size as a function of input size**
1. Kernel 3, padding 1, stride 1: the output equals the input ("same" padding).
2. Stride 2 halves the size (rounding up for odd inputs with this padding). Five stride-2 steps take 224 down to 7, which is how classic ImageNet networks end up with 7 x 7 maps.
3. No padding with a 7 x 7 kernel: every layer shrinks the map by 6 pixels (3 per side). Stack a few such layers and small inputs vanish.

> **tip:** In PyTorch, `nn.Conv2d(..., padding="same")` computes the padding for you when stride is 1. For stride 2 with odd k, `padding=(k - 1) // 2` gives $\lceil n/2 \rceil$ outputs.

**Quiz:** A 32 x 32 feature map goes through a 3 x 3 convolution with padding 1 and stride 2. What is the output size?
A. 15 x 15
B. 32 x 32
C. 30 x 30
D. 16 x 16

*Answer:* D. 16 x 16. floor((32 + 2 - 3) / 2) + 1 = floor(15.5) + 1 = 16. Stride 2 with same-style padding halves an even size.

**Quiz:** Your network expects 7 x 7 maps before the classifier, but a model fed 230 x 230 images crashes with a shape error. What is the most likely cause?
A. The kernels are too small
B. The stride and padding arithmetic depends on the input size, so a different input produces a different final map size
C. Padding is applied twice
D. Convolutions cannot process non-square images

*Answer:* B. The stride and padding arithmetic depends on the input size, so a different input produces a different final map size. Every layer's output size is a function of its input size. A classifier that flattens a fixed 7 x 7 map breaks when the input changes. Global average pooling (lesson 7) removes this dependence.

## Lesson 6: Channels: colour inputs, many filters, and 1 x 1 convolutions

Real inputs have several **channels**: a colour image has 3 (red, green, blue), and every hidden layer produces one channel per filter. So a convolution kernel is really a small **block**: $k \times k$ in space and as deep as the input's channel count. At each position it takes a dot product over all $k \cdot k \cdot C_{\text{in}}$ numbers in the block and produces **one** output number. Each output channel is one such kernel.

A tiny example: an input with 2 channels, each 3 x 3 (channel 0 has rows [1, 0, 2], [0, 1, 0], [2, 0, 1]; channel 1 has rows [0, 1, 0], [1, 2, 1], [0, 1, 0]), and one 2 x 2 x 2 kernel. Correlate channel 0 with kernel slice 0, channel 1 with slice 1, and **add** the two results position by position.

**Animation: One kernel over a 2-channel input: per-channel results are summed**
1. Channel 0 correlated with kernel slice 0 (rows [1, 0], [0, 1]) gives this 2 x 2 map: [[2, 0], [0, 2]].
2. Channel 1 with slice 1 (rows [0, 1], [1, 0]) gives [[2, 2], [2, 2]].
3. The layer's output is the sum, [[4, 2], [2, 4]], plus one bias. Two input channels, one kernel, one output channel.

A layer with $C_{\text{out}}$ kernels stacks their outputs into $C_{\text{out}}$ channels. Its weights form a 4-D tensor of shape $(C_{\text{out}}, C_{\text{in}}, k, k)$, which is exactly how PyTorch stores them, and activations flow as $(N, C, H, W)$: batch, channels, height, width.

$$
\text{params} = C_{\text{out}} (C_{\text{in}} k^2 + 1) \qquad \text{MACs} = H_{\text{out}} W_{\text{out}} \, C_{\text{out}} \, C_{\text{in}} k^2
$$
*Parameters do not depend on the image size; multiply-accumulates (MACs) do. The +1 is each kernel's bias.*

```
import torch
from torch import nn

conv = nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3, padding=1)
x = torch.randn(8, 3, 32, 32)            # a batch of 8 RGB 32 x 32 images
print(conv.weight.shape, conv.bias.shape)
print(sum(p.numel() for p in conv.parameters()))
print(conv(x).shape)

# output:
# torch.Size([64, 3, 3, 3]) torch.Size([64])
# 1792
# torch.Size([8, 64, 32, 32])
```
*64 kernels of 3 x 3 x 3 plus 64 biases: 64 x (27 + 1) = 1,792 parameters. Output printed from a real run.*

**Animation: An RGB input, two kernels, two output channels**
1. Each kernel spans all 3 input channels: 3 x 3 x 3 = 27 weights plus a bias.
2. Kernel 1 reads R, G and B at every position and writes output channel 1.
3. Kernel 2 reads the same three channels with different weights and writes output channel 2. Add more kernels to get more output channels.

Parameter counts grow with channels, not image size. A 3 x 3 layer from 64 to 128 channels has $128 \cdot (64 \cdot 9 + 1) = 73,856$ parameters. The CS231n notes work out AlexNet's first layer: 96 kernels of 11 x 11 x 3 give 34,944 parameters; without sharing, each of its 55 x 55 x 96 = 290,400 output units would have its own 364 weights, 105,705,600 parameters in that layer alone.

A **1 x 1 convolution** has $k = 1$: at each pixel it takes a weighted sum across channels only, the same small fully connected layer applied at every position. It mixes and resizes channels without looking at neighbours. Lin, Chen and Yan's *Network In Network* (2013) used such per-pixel layers, and GoogLeNet and ResNet use 1 x 1 convolutions to shrink the channel count before an expensive 3 x 3 layer; a ResNet bottleneck block shrinks 256 channels to 64 (a 256-to-64 1 x 1 layer with biases has 16,448 parameters).

**Quiz:** How many parameters does nn.Conv2d(16, 32, kernel_size=5) have?
A. 12,832
B. 800
C. 12,800
D. 25,632

*Answer:* A. 12,832. 32 kernels, each 16 x 5 x 5 = 400 weights plus 1 bias: 32 x 401 = 12,832. The kernel always spans all input channels.

**Quiz:** Doubling the input image from 32 x 32 to 64 x 64 changes a convolution layer's parameter count and compute how?
A. Both double
B. Parameters unchanged, compute about 4 times larger
C. Both about 4 times larger
D. Parameters 4 times larger, compute unchanged

*Answer:* B. Parameters unchanged, compute about 4 times larger. Weights depend only on C_in, C_out and k. The number of output positions grows with H x W, which is 4 times larger, so multiply-adds grow about 4 times.

## Lesson 7: Pooling and receptive fields: seeing more of the image

A 3 x 3 kernel sees a 3 x 3 patch. To recognise a whole digit or a face, units deep in the network must depend on a large part of the image. That region of the input, the set of pixels that can affect one unit, is the unit's **receptive field**. Two tools grow it: stacking layers, and **downsampling** with pooling or stride.

**Max pooling** with a 2 x 2 window and stride 2 replaces each non-overlapping 2 x 2 block by its largest value, halving height and width. It has no weights. **Average pooling** takes the mean instead. Pooling keeps "a strong edge is somewhere in this block" and drops exactly where, which also makes the output tolerant of small shifts, as long as each maximum stays inside the same block (lesson 14 shows how a one-pixel shift can break this).

**Animation: 2 x 2 max pooling, stride 2, on a 4 x 4 feature map**
1. Top-left block [1, 3; 4, 2]: max 4 (average 2.5).
2. Top-right block [2, 0; 1, 1]: max 2 (average 1.0).
3. Bottom-left [0, 1; 2, 1]: max 2. Bottom-right [5, 6; 7, 3]: max 7. The pooled map is [[4, 2], [2, 7]]: a quarter of the values, the strongest response in each block kept.

The receptive field can be computed layer by layer. Let $j$ be the **jump**: how many input pixels apart two neighbouring units of the current layer are (1 at the input, multiplied by each stride). A layer with kernel $k$ adds $(k - 1)$ steps of size $j$ to the field:

$$
r_\ell = r_{\ell-1} + (k_\ell - 1)\, j_{\ell-1}, \qquad j_\ell = j_{\ell-1}\, s_\ell, \qquad r_0 = 1,\; j_0 = 1
$$
*r is the receptive field width in input pixels, s the stride. A pooling window counts as a layer with its own k and s.*

For the lab network (5 x 5 conv, 2 x 2 pool, 5 x 5 conv, 2 x 2 pool) this gives 5, then 6, then $6 + 4 \cdot 2 = 14$, then 16 pixels: each final unit sees a 16 x 16 patch of the 28 x 28 digit. A stack of 3 x 3 convolutions without pooling grows by only 2 pixels per layer (3, 5, 7, 9, ...); pooling doubles the jump, so every later layer grows the field twice as fast.

**Animation: Receptive field through VGG-16 (input pixels per side)**
1. VGG-16 is 13 layers of 3 x 3 convolutions in 5 blocks, each block ending in a 2 x 2 stride-2 max pool. Early layers grow the field by 2 pixels per layer.
2. After four pools the jump is 16, so each 3 x 3 conv in block 5 adds 32 pixels. The last conv sees 196 pixels per side, and the final pool 212, almost the whole 224 x 224 image.

> **warn:** The theoretical receptive field overstates what a unit actually uses. Luo, Li, Urtasun and Zemel (2016) measured the **effective receptive field** (how much each input pixel actually changes the unit's output) and found it is roughly Gaussian and occupies only a fraction of the theoretical field: central pixels dominate.

At the end of the network, **global average pooling** averages each channel over all positions, turning a $C \times H \times W$ map into $C$ numbers. *Network In Network* introduced it to replace the large fully connected layers at the top of a CNN; besides removing those parameters, it makes the classifier independent of the input's height and width.

**Quiz:** Two stacked 3 x 3 convolutions (stride 1) are followed by a 2 x 2 max pool with stride 2 and then another 3 x 3 convolution. What is the receptive field of a unit in the last layer?
A. 7 x 7
B. 10 x 10
C. 9 x 9
D. 12 x 12

*Answer:* B. 10 x 10. r goes 3, 5 (jump 1), then the pool adds 1 to give 6 and sets the jump to 2, then the 3 x 3 conv adds (3 - 1) x 2 = 4: 10. This is VGG's conv2_1.

**Quiz:** Max pooling has no weights. What does the gradient do when it flows back through a max pool?
A. It is split equally among the 4 inputs of each block
B. It is zero, since there are no weights
C. It goes entirely to the input that held the maximum, and the other 3 get zero
D. It is multiplied by the block's maximum value

*Answer:* C. It goes entirely to the input that held the maximum, and the other 3 get zero. The max is a switch: the output equals one input, so its local derivative is 1 for that input and 0 for the others (the max rule from the backprop course). The next lesson shows this on a 4 x 4 example.

## Lesson 8: Backprop through a convolution: shared weights add their gradients

A convolution is a linear layer with tied weights, so backprop needs no new rules: the chain rule, the multiply rule and the fan-out rule from the backprop course are enough. Work it once in 1-D with real numbers. Input $x = [1, 2, 0, -1, 3]$, kernel $w = [1, 0, -1]$, outputs $y_i = \sum_j w_j x_{i+j}$, so $y = [1, 3, -3]$. Suppose the layers above send back the upstream gradient $g = \partial L / \partial y = [1, -1, 2]$.

$$
\frac{\partial L}{\partial w_j} = \sum_i g_i \, x_{i+j} \qquad\qquad \frac{\partial L}{\partial x_t} = \sum_i g_i \, w_{t-i}
$$
*Each weight is used at every output position, so by the fan-out rule its gradient is a sum over positions. Each input pixel feeds up to k outputs, so its gradient sums those too (terms with t - i outside 0 to k - 1 are zero).*

**Animation: The weight gradient: one contribution per output position**
1. Output 0 used the window x[0:3] = [1, 2, 0], and its upstream gradient is g0 = 1. It contributes 1 x [1, 2, 0] = [1, 2, 0] to dL/dw.
2. Output 1: window [2, 0, -1] times g1 = -1 adds [-2, 0, 1]. Running total [-1, 2, 1].
3. Output 2: window [0, -1, 3] times g2 = 2 adds [0, -2, 6]. Final dL/dw = [-1, 0, 7]: the input correlated with the upstream gradient. A central-difference gradient check agrees.

The input gradient works the other way round. Pixel $x_2$ was read by output 0 through $w_2$, by output 1 through $w_1$, and by output 2 through $w_0$, so $\partial L/\partial x_2 = g_0 w_2 + g_1 w_1 + g_2 w_0 = -1 + 0 + 2 = 1$. Doing this for every pixel gives $\partial L / \partial x = [1, -1, 1, 1, -2]$. That is a **full** convolution of $g$ with $w$: pad $g$ with $k - 1$ zeros on each side and correlate it with the **flipped** kernel. The CS231n notes summarise it: the backward pass of a convolution, for both the data and the weights, is also a convolution, with spatially flipped filters.

```
import numpy as np
x = np.array([1., 2., 0., -1., 3.]); w = np.array([1., 0., -1.])
g = np.array([1., -1., 2.])                 # upstream dL/dy
L = lambda x, w: (g * np.correlate(x, w, 'valid')).sum()

dw = np.correlate(x, g, 'valid')            # input correlated with g
dx = np.convolve(g, w, 'full')              # full conv = flipped-kernel correlation
eps = 1e-6
num_dw = [(L(x, w + eps*e) - L(x, w - eps*e)) / (2*eps) for e in np.eye(3)]
num_dx = [(L(x + eps*e, w) - L(x - eps*e, w)) / (2*eps) for e in np.eye(5)]
print(dw, np.round(num_dw, 6))
print(dx, np.round(num_dx, 6))

# output:
# [-1.  0.  7.] [-1.  0.  7.]
# [ 1. -1.  1.  1. -2.] [ 1. -1.  1.  1. -2.]
```
*Analytic gradients against a numerical gradient check, as in the backprop course. Output from a real run.*

> **key:** Parameter sharing shows up in backprop as a sum. Every position computes a gradient for the same kernel, and those gradients are added before the update. The CS231n notes put it this way: every neuron computes the gradient for its weights, and these are added up across each depth slice.

Max pooling routes gradients instead of mixing them. Each block's output equals one of its inputs, so that input receives the whole upstream gradient and the others receive 0. Implementations remember which position won (the argmax) during the forward pass.

**Animation: Gradient through 2 x 2 max pooling on the lesson 7 map**
1. Forward pass: the maxima were 4 (row 1, col 0), 2 (row 0, col 2), 2 (row 3, col 0) and 7 (row 3, col 2).
2. Backward pass with upstream gradient [[0.5, -1], [2, 0.25]]: each value lands on its block's winner; the other 12 entries get exactly 0, so those inputs receive no learning signal this step.

**Quiz:** A 3 x 3 kernel is applied at all 26 x 26 positions of a feature map. How is the gradient for its centre weight formed?
A. It is the gradient from the centre output position only
B. It is the average of the 676 per-position gradients, divided by 9
C. It is the gradient from the output position with the largest activation
D. It is the sum of the 676 per-position contributions g_i times the input pixel under the centre

*Answer:* D. It is the sum of the 676 per-position contributions g_i times the input pixel under the centre. The weight is used at every position, and by the fan-out rule gradients from every use add. Frameworks do not average over positions (only over the batch, if the loss is a mean).

**Quiz:** The forward pass of a stride-1 convolution correlates the input with the kernel. Which operation gives dL/dx?
A. Correlating the zero-padded upstream gradient with the flipped kernel
B. Correlating the upstream gradient with the input
C. Max pooling the upstream gradient
D. Multiplying the upstream gradient by the kernel's sum

*Answer:* A. Correlating the zero-padded upstream gradient with the flipped kernel. Each input pixel touched k outputs through k different weights, so its gradient gathers g at those outputs weighted by the kernel in reverse order. Correlating the input with g gives dL/dw, not dL/dx.

## Lesson 9: Computing convolutions fast: im2col, GEMM and its memory cost

Six nested loops (output channel, row, column, input channel, kernel row, kernel column) compute a convolution correctly, but slowly. Fast implementations reshape the problem into one big **matrix multiply** (GEMM, general matrix multiply), the operation BLAS (Basic Linear Algebra Subprograms) libraries and GPUs are most heavily optimised for. The trick is called **im2col** (image to columns): copy every $k \times k \times C_{\text{in}}$ input patch into one column of a matrix.

Tiny example: a 4 x 4 single-channel input and a 3 x 3 kernel give 2 x 2 = 4 output positions. im2col builds a 9 x 4 matrix, one column per position, each column the 9 pixels of that position's window. The kernel flattened to a 1 x 9 row times this matrix gives all 4 outputs at once.

**Animation: im2col: each output position becomes one column**
1. Column 0 holds the window at output (0, 0): input rows 0 to 2, columns 0 to 2, read row by row.
2. Column 1 is the window one step right. 6 of its 9 entries repeat pixels already copied into column 0: neighbouring windows overlap, so im2col duplicates data.
3. Kernel row [1, 0, -1, 1, 0, -1, 1, 0, -1] times this matrix gives the outputs [0, 2, -1, -1], identical to sliding the kernel.

For a full layer the matrices are: kernels as $C_{\text{out}} \times (C_{\text{in}} k^2)$, patches as $(C_{\text{in}} k^2) \times (N H_{\text{out}} W_{\text{out}})$, and the product is the output, $C_{\text{out}} \times N H_{\text{out}} W_{\text{out}}$. Chetlur et al.'s cuDNN paper (2014) describes this **lowering** and its cost: each input element is duplicated up to $k^2$ times, which can require a prohibitively large temporary buffer. For the benchmark below (16 channels of 32 x 32, 3 x 3 kernels), the input has 16,384 numbers and its im2col matrix 147,456, exactly 9 times more.

**Animation: One 3 x 3 conv layer, 16 to 32 channels, 32 x 32 input: throughput**
1. GFLOP/s achieved (2 FLOPs per multiply-add, 4.72 million multiply-adds) on a laptop CPU limited to 2 threads, best of several runs. Pure Python loops: 0.013 GFLOP/s, 707 ms.
2. NumPy im2col plus one matrix multiply: 71 GFLOP/s (0.134 ms). PyTorch's conv2d: 161 GFLOP/s (0.058 ms). Same result to within float rounding; the loop version mostly measures interpreter overhead.

Libraries go further than plain im2col:

- **Implicit GEMM.** cuDNN's paper describes forming the patch matrix tile by tile in fast on-chip memory instead of materialising it, so there is no $k^2$ memory blowup.
- **FFT convolution.** By the convolution theorem, convolution becomes elementwise multiplication in the frequency domain (taught in Signal processing basics: sampling, the FFT and filters). cuDNN's authors note it needs a lot of temporary memory and does poorly with stride greater than 1, which is common in CNNs.
- **Winograd.** Lavin and Gray (2015) compute a 2 x 2 output tile of a 3 x 3 convolution with 16 multiplications instead of 36, a 2.25 times arithmetic reduction, by trading multiplies for cheap additions.

Frameworks benchmark the candidates and pick one per layer shape (PyTorch's `torch.backends.cudnn.benchmark = True` turns this on).

> **tip:** GPU implementation details such as the shared-memory halo of a convolution tile are covered in GPU image operators: resize, warp, color convert and convolution, and a profiler view of `aten::conv2d` launching im2col and GEMM kernels appears in GPU profiling and speed-of-light analysis with Nsight. Here the point is the cost model: compute is $2 H_{\text{out}} W_{\text{out}} C_{\text{out}} C_{\text{in}} k^2$ FLOPs, and lowering trades $k^2$ extra memory for GEMM speed.

**Quiz:** Why is im2col plus GEMM usually faster than a direct loop implementation, even though it copies the input up to k squared times?
A. It performs fewer multiply-adds
B. GEMM is so heavily optimised (cache blocking, vector units, high FLOPs per byte) that the copy is cheap by comparison
C. It avoids computing the border outputs
D. It uses integer arithmetic

*Answer:* B. GEMM is so heavily optimised (cache blocking, vector units, high FLOPs per byte) that the copy is cheap by comparison. The arithmetic is identical. The win is that matrix multiply reuses each loaded value many times and runs near peak; the cuDNN paper notes it works best when the matrices are large.

**Quiz:** A layer has C_in = 64, C_out = 64, k = 3 and a 56 x 56 output. Roughly how many FLOPs does one image need?
A. About 0.23 billion
B. About 37 thousand
C. About 0.0036 billion
D. About 23 billion

*Answer:* A. About 0.23 billion. 2 x 56 x 56 x 64 x 64 x 9 = 231,211,008, about 0.23 billion floating-point operations. This is one 3 x 3 layer in an early ResNet stage; the ResNet paper puts the whole 34-layer network at 3.6 billion multiply-adds.

## Lesson 10: Lab: a small CNN on MNIST, against the MLP

Time to train one. The design follows the pattern LeCun, Bottou, Bengio and Haffner described in 1998 for **LeNet-5**: convolution, subsampling, convolution, subsampling, then fully connected layers. LeNet-5 took a 32 x 32 input to 6 feature maps of 28 x 28, subsampled them to 14 x 14, then 16 maps of 10 x 10 and 5 x 5, followed by layers of 120, 84 and 10 units. On MNIST it reached **0.95%** test error (0.8% when trained with distorted copies of the images).

This lab uses a smaller modern version: ReLU instead of the paper's squashing function, max pooling, "same" padding so the 28 x 28 input needs no resizing, and one linear layer at the end. Everything else is kept identical to the prereq course's MLP run so the comparison is fair: the same 50,000/10,000 train/validation split, plain SGD at learning rate 0.1, batches of 64, 10 epochs, seed 0.

```
cnn = nn.Sequential(
    nn.Conv2d(1, 8, 5, padding=2), nn.ReLU(), nn.MaxPool2d(2),   # 8 x 14 x 14
    nn.Conv2d(8, 16, 5, padding=2), nn.ReLU(), nn.MaxPool2d(2),  # 16 x 7 x 7
    nn.Flatten(), nn.Linear(16 * 7 * 7, 10))                     # 10 logits

print(sum(p.numel() for p in cnn.parameters()))   # 11274
opt = torch.optim.SGD(cnn.parameters(), lr=0.1)
# training loop, evaluate() and data loaders: as in the prereq course

# Test accuracy after 10 epochs (one run, CPU, 2 threads):
#   MLP 784-100-10   79,510 params   test acc 0.9727
#   CNN above        11,274 params   test acc 0.9887
```
*Parameter count: 208 + 3,216 in the convolutions and 7,850 in the linear layer (lesson 6). Training took about 141 s on a laptop CPU with 2 threads.*

**Predict:** The CNN has 11,274 parameters, about 7 times fewer than the MLP's 79,510. Will its test accuracy be higher, lower or about the same?

*Answer:* Higher: **98.87%** against the MLP's 97.27%, so 113 test errors instead of 273. Fewer parameters, better accuracy: the convolutional structure encodes what the MLP had to learn from data, and each kernel weight gets gradient from every position of every image.

**Animation: Validation loss per epoch: MLP vs CNN**
1. After epoch 1: CNN validation loss 0.098 (accuracy 97.0%), MLP 0.291 (91.6%).
2. Epoch 5: CNN 0.050, MLP 0.135.
3. Epoch 7: the CNN's validation loss jumped to 0.277 (accuracy 93.3%) for one epoch, then recovered. Plain SGD at learning rate 0.1 is near this model's stability limit; schedules and warmup (Training deep nets in practice) exist for this.
4. Epoch 10: CNN 0.045 (98.8%), MLP 0.102 (97.0%).

What did the first layer learn? Each of its 8 kernels is a 5 x 5 grid of weights that can be drawn directly, the way the prereq course drew the MLP's 784-weight templates. The MLP's templates were whole-image blobs; the CNN's are small local detectors.

**Animation: Four of the 8 learned first-layer kernels (5 x 5)**
1. Kernel 7: positive weights on top, negative below. It responds where ink sits above paper: a horizontal edge detector, like S_y with the sign flipped. Nobody designed it; the digit labels shaped it.
2. Kernel 2: positive on the right, negative on the left. It fires where ink lies to the right of paper, the left side of a stroke: a vertical edge detector, like S_x.
3. Kernel 0: negative in the upper right, positive along the lower left. A diagonal edge detector, useful for strokes like the 7's slant.
4. Kernel 5: a positive band rising from the lower left to the middle right, with negative weight above it: another oriented stroke detector. The other four kernels are weaker and less structured.

**Animation: Test accuracy when digits are shifted right: MLP vs CNN**
1. Same shift test as lesson 1. At 1 pixel: CNN 98.5%, MLP 95.2%. At 2 pixels: CNN 96.5%, MLP 80.1%.
2. The MLP for comparison: 57.0% at 3 pixels where the CNN keeps 88.8%. But the CNN is far from immune: 70.6% at 4 pixels and 30.7% at 6. Lesson 14 explains why.

> **warn:** One seed, one run, one machine. Differences of a few tenths of a percent between runs are normal; the gap here (113 against 273 errors) is large enough to be real, but a published comparison would average several seeds.

**Quiz:** Why does the CNN still lose accuracy at 4 to 6 pixel shifts even though convolution is shift-equivariant?
A. The convolution kernels are too small
B. Max pooling removes all position information
C. The final linear layer has a separate weight for every position of the 16 x 7 x 7 map, so it is position-specific like an MLP
D. ReLU is not shift-equivariant

*Answer:* C. The final linear layer has a separate weight for every position of the 16 x 7 x 7 map, so it is position-specific like an MLP. The convolutions and pools are (nearly) equivariant, so a shifted digit produces shifted feature maps. The flatten and linear layer then read those maps with position-specific weights, which only tolerate small shifts. Global average pooling or augmentation helps; lesson 14 tests augmentation.

**Quiz:** The CNN's validation loss spiked at epoch 7 and recovered by epoch 9. What is the best first response?
A. Conclude that CNNs are unstable and use the MLP
B. Report the epoch 7 numbers as the final result
C. Add more convolution layers
D. Lower the learning rate or add a decay schedule, and judge the run by its trend and final validation score

*Answer:* D. Lower the learning rate or add a decay schedule, and judge the run by its trend and final validation score. A one-epoch spike with plain SGD at a fixed, fairly high learning rate is a stability issue, not a modelling failure. A smaller or decaying learning rate usually removes it.

## Lesson 11: The ImageNet years: AlexNet, VGG and Inception

MNIST is small. The benchmark that made CNNs the default for vision was **ImageNet**: the ILSVRC (ImageNet Large Scale Visual Recognition Challenge) asked for one of 1,000 classes for each image, scored by **top-5 error**, the fraction of test images whose true class is not among the model's 5 highest-scoring guesses. Its training set has about 1.2 million images.

**Animation: ILSVRC classification, top-5 test error (%)**
1. 2012: the second-best entry, built on hand-engineered features (Fisher vectors from densely sampled descriptors), scored 26.2%. AlexNet, a CNN, won with 15.3%.
2. 2014: VGG's submission reached 7.3% (second place in classification; the paper later reports 6.8%), and GoogLeNet won with 6.67%.
3. 2015: an ensemble of residual networks (next lesson) won with 3.57%. In three years top-5 error fell about 4 times from AlexNet's 15.3%, and about 7 times from the best non-CNN entry.

**AlexNet** (Krizhevsky, Sutskever and Hinton, 2012) has 60 million parameters and 650,000 neurons: five convolutional layers, some followed by max pooling, then three fully connected layers ending in a 1,000-way softmax. Its first layer uses 96 kernels of 11 x 11 x 3 at stride 4. The paper credits several ingredients:

- **ReLU** instead of tanh: their network reached 25% training error on CIFAR-10 six times faster.
- **Two GPUs** (GTX 580, 3 GB each), training for five to six days.
- **Dropout** (setting each hidden unit's output to zero with probability 0.5 during training) in the first two fully connected layers, without which the network overfit substantially.
- **Data augmentation**: random 224 x 224 crops of 256 x 256 images, plus horizontal reflections.

**VGG** (Simonyan and Zisserman, 2014) asked what depth alone buys, using only 3 x 3 convolutions with stride 1, up to 19 weight layers. A stack of two 3 x 3 layers has a 5 x 5 receptive field, three have 7 x 7 (lesson 7's formula). With $C$ channels in and out, three 3 x 3 layers have $3 \cdot 3^2 C^2 = 27C^2$ weights; one 7 x 7 layer has $49C^2$, 81% more. The stack also puts three ReLUs where the single layer has one.

Most of these networks' parameters are not in the convolutions. Counting torchvision's implementations: AlexNet has 61,100,840 parameters, 96% of them in the fully connected classifier; VGG-16 has 138,357,544, 89% in the classifier, 102,764,544 of them (102,760,448 weights plus 4,096 biases) in its first fully connected layer alone, which flattens a 512 x 7 x 7 map into 4,096 units.

**Animation: An Inception module with 1 x 1 reductions (GoogLeNet)**
1. Four branches see the same input in parallel: a 1 x 1 conv, a 3 x 3 conv, a 5 x 5 conv, and a 3 x 3 max pool. Their outputs are concatenated along the channel axis.
2. The 3 x 3 and 5 x 5 branches are expensive when the input has many channels, so 1 x 1 convolutions first shrink the channel count ("dimension reductions"), and another 1 x 1 follows the pool.
3. Stacking such modules gives GoogLeNet: 22 layers deep, with 12 times fewer parameters than AlexNet, and the 2014 winner.

> **key:** The pattern that survived from this era: small kernels stacked deep, 1 x 1 convolutions to control channel counts, spatial size halved while channels double, and as few large fully connected layers as possible.

**Quiz:** Replacing one 5 x 5 convolution (C channels in and out) with two stacked 3 x 3 convolutions keeps the receptive field. What happens to the weight count?
A. It falls from 25C squared to 18C squared, and adds a nonlinearity
B. It stays the same
C. It doubles
D. It falls to 9C squared

*Answer:* A. It falls from 25C squared to 18C squared, and adds a nonlinearity. Two layers of 3 x 3 x C x C weights give 18C squared against 25C squared, 28% fewer, and the ReLU between them makes the stack more expressive than one linear 5 x 5 filter.

**Quiz:** Where are most of VGG-16's 138 million parameters?
A. In the first convolution layer, which sees the full-resolution image
B. Spread evenly across the 13 convolution layers
C. In the fully connected layers, especially the first one reading the flattened 512 x 7 x 7 map
D. In the max pooling layers

*Answer:* C. In the fully connected layers, especially the first one reading the flattened 512 x 7 x 7 map. Convolution weights do not grow with image size, but a fully connected layer from 25,088 inputs to 4,096 units has over 100 million weights. Global average pooling, used by GoogLeNet and ResNet, removes most of this.

## Lesson 12: Going deeper: batch norm in CNNs and residual networks

VGG stopped at 19 layers. Going deeper ran into a surprising wall. He, Zhang, Ren and Sun (2015) trained plain stacks of convolutions on CIFAR-10 and found that a 56-layer network had **higher training error** than a 20-layer one. That is not overfitting, which would show low training error and high test error. They called it the **degradation problem**: the deeper net could in principle copy the shallow one and set its extra layers to the identity, yet the optimiser did not find that solution.

Two tools made very deep CNNs trainable. Training deep nets in practice: init, optimizers, schedules, debugging covers why each one works in general; this lesson covers how they look inside a CNN.

**Batch normalisation** (Ioffe and Szegedy, 2015) normalises each activation by the mean and variance of the current mini-batch, then applies a learned scale $\gamma$ and shift $\beta$. In a convolutional layer the paper normalises per **channel**: the statistics are taken over all values in that feature map across the mini-batch and all spatial positions, an effective batch of $m \cdot p \cdot q$ values for $m$ images with $p \times q$ maps, and $\gamma, \beta$ are learned per feature map, not per position. That keeps the layer equivariant: every position is normalised the same way.

$$
y_{n,c,h,w} = \gamma_c \, \frac{x_{n,c,h,w} - \mu_c}{\sqrt{\sigma_c^2 + \epsilon}} + \beta_c, \qquad \mu_c = \frac{1}{NHW} \sum_{n,h,w} x_{n,c,h,w}
$$
*PyTorch's BatchNorm2d. At inference mu and sigma are fixed running averages, so BN becomes a per-channel scale and shift that can be folded into the preceding convolution's weights and bias.*

**Residual connections.** Instead of asking a block of layers to learn a mapping $H(x)$ directly, ResNet lets it learn the residual $F(x) = H(x) - x$ and adds the input back: $y = F(x) + x$. If the best thing a block can do is nothing, it only has to push $F$ toward zero, which is easy. The shortcut is an identity, with no parameters. When a block halves the spatial size and doubles the channels, the shortcut usually becomes a 1 x 1 convolution with stride 2 (a **projection**) so the shapes match.

**Animation: A ResNet basic block, and the bottleneck block**
1. Basic block (ResNet-18 and 34): conv 3 x 3, BN, ReLU, conv 3 x 3, BN, then add the input and apply ReLU. The curved path carries x unchanged.
2. Bottleneck block (ResNet-50, 101, 152): a 1 x 1 conv reduces 256 channels to 64, a 3 x 3 conv works at 64, and a 1 x 1 conv restores 256. Same idea, cheaper 3 x 3.
3. When a block downsamples (stride 2) and doubles the channels, x cannot be added directly, so the shortcut becomes a 1 x 1 stride-2 projection. Simplified: in such a block the inner widths double too (ResNet-50's first stage-3 block: 128, 128, then 512 out).

**Animation: Weights in one block (no biases or BN)**
1. A basic block at 64 channels: two 3 x 3 x 64 x 64 convs, 73,728 weights. The bottleneck block on a 256-channel input: 1 x 1 (256 to 64) + 3 x 3 (64 to 64) + 1 x 1 (64 to 256) = 69,632. Similar cost, as the paper says, but it handles 4 times as many channels.

With these blocks, the paper trained networks of up to 152 layers, 8 times deeper than VGG but with lower complexity: the 34-layer ResNet needs 3.6 billion multiply-adds, 18% of VGG-19's 19.6 billion, and ResNet-152 needs 11.3 billion. ResNets end with global average pooling and a single 1,000-way fully connected layer, so torchvision's ResNet-50 has 25,557,032 parameters against VGG-16's 138 million. Their ensemble won ILSVRC 2015 with 3.57% top-5 error.

> **warn:** BatchNorm behaves differently in training (batch statistics) and evaluation (running averages). Forgetting `model.eval()` before testing, or training with very small batches where per-batch statistics are noisy, are classic CNN bugs. The train vs eval details are in Training deep nets in practice: init, optimizers, schedules, debugging.

**Quiz:** In a convolutional layer with 64 channels, how many learned BatchNorm parameters (gamma and beta) are there, and over which values is each mean computed?
A. 64 x H x W pairs, one per position; mean over the batch only
B. 1 pair for the whole layer; mean over everything
C. 64 pairs; each channel's mean over the mini-batch and all spatial positions
D. 64 pairs; each mean over that channel's 3 x 3 kernel weights

*Answer:* C. 64 pairs; each channel's mean over the mini-batch and all spatial positions. Ioffe and Szegedy normalise each feature map jointly over the mini-batch and all locations, so 64 means and variances and 64 (gamma, beta) pairs. Per-position parameters would break the convolutional property.

**Quiz:** Why does the identity shortcut make it easy for a deep ResNet to be at least as good as a shallower one?
A. The shortcut doubles the learning rate
B. A block can become an identity mapping just by driving its residual F(x) toward zero
C. The shortcut removes the need for nonlinearities
D. It prevents overfitting by reducing parameters

*Answer:* B. A block can become an identity mapping just by driving its residual F(x) toward zero. A plain block has to learn the identity with its convolutions and ReLUs, which the experiments show is hard for the optimiser. With y = F(x) + x, the identity is F = 0, and small weights are near it from the start.

## Lesson 13: Modern convolutions: separable, dilated, and ConvNeXt

After ResNet, most CNN design changed the inside of the block rather than the overall pattern. Three variations matter for reading modern architectures.

**Depthwise separable convolution** splits a $k \times k$ convolution into two steps: a **depthwise** convolution with one $k \times k$ filter per channel (spatial filtering, no channel mixing), then a **pointwise** 1 x 1 convolution that mixes channels. Edge AI: quantization, pruning and small models for devices covers it in depth with MobileNet. Its cost in one line: at 128 channels with 3 x 3 kernels, a standard layer has 147,456 weights and the separable pair 17,536, 8.4 times fewer.

**Dilated convolution** spaces a kernel's taps apart. A 3 x 3 kernel with dilation 2 touches pixels 2 apart and covers a 5 x 5 area with the same 9 weights. Yu and Koltun (2015) used stacks with dilations 1, 2, 4, ... for **dense prediction** tasks such as semantic segmentation, where each pixel needs a label: dilation gives exponential expansion of the receptive field without losing resolution, since nothing is downsampled.

**Animation: A 3-tap kernel with dilation 1, 2 and 4 (one output, centre pixel 7)**
1. Dilation 1: the taps touch pixels 6, 7, 8. One layer of 3-tap kernels gives a receptive field of 3.
2. Dilation 2: taps at 5, 7, 9. Stacked on a dilation-1 layer, the receptive field becomes 7.
3. Dilation 4: taps at 3, 7, 11. Three layers (dilation 1, 2, 4) reach a receptive field of 15, against 7 for three ordinary 3-tap layers, with the same number of weights and full resolution.

**Grouped and transposed convolutions** round out the toolkit. A **grouped** convolution splits the input channels into $g$ groups and lets each filter read only its own group, dividing weights and multiply-adds by $g$ (`nn.Conv2d(..., groups=g)`). AlexNet's two-GPU split worked this way in several layers, ResNeXt (a ResNet with grouped 3 x 3 convolutions) uses many groups, and depthwise convolution is the extreme case $g = C_{\text{in}}$.

A **transposed convolution** (`nn.ConvTranspose2d`) runs the other way: it is lesson 8's input-gradient operation used as a layer, so it **upsamples**. A 2 x 2 kernel at stride 2 turns 14 x 14 into 28 x 28. Segmentation networks and image decoders use it to return to full resolution; resizing first and then convolving is a common alternative that avoids the checkerboard artifacts transposed convolutions can leave ([Odena, Dumoulin and Olah](https://distill.pub/2016/deconv-checkerboard/)). The same layers exist for 1-D signals and 3-D volumes or video (`Conv1d`, `Conv3d`).

**ConvNeXt** (Liu et al., 2022) asked whether CNNs had really been beaten by Vision Transformers (image models built from attention layers over patch tokens instead of convolutions) or just out-trained. Starting from ResNet-50, the authors changed one design choice at a time toward the Swin Transformer (a Vision Transformer that attends within local windows and shrinks the map in stages, like a CNN) while keeping a pure ConvNet and roughly fixed FLOPs. The changes include a **patchify** stem (a 4 x 4 convolution with stride 4, non-overlapping, instead of ResNet's 7 x 7 stride-2 convolution plus max pool), depthwise convolutions with more channels, an inverted bottleneck (wide in the middle), larger 7 x 7 depthwise kernels, and per-layer details such as GELU (a smooth variant of ReLU), fewer activations, and LayerNorm (normalising over the channels at each position of one image, with no batch statistics) instead of BatchNorm. The figure reports top-1 accuracy: the share of images whose highest-scoring class is correct.

**Animation: ConvNeXt's path from ResNet-50 (ImageNet top-1 %)**
1. ResNet-50 and Swin-T compute regime (4.1 to 4.5 billion floating-point operations). The original ResNet-50 is 76.1%. Training it with the modern recipe used for vision transformers alone gives 78.8%: a large part of the gap was training, not architecture.
2. Macro design (Swin-like stage ratio 3:3:9:3, then the patchify stem) reaches 79.5%. Depthwise convolution with width raised to 96 channels: 80.5%. Inverted bottleneck: 80.6%.
3. Kernel size: moving the depthwise layer up temporarily drops it to 79.9%; 7 x 7 kernels bring it to 80.6% (gains saturate at 7 x 7). Micro designs give ConvNeXt-T 82.0%, above Swin-T's 81.3% at similar FLOPs.

Convolutions also live inside architectures that are not called CNNs:

- A Vision Transformer's **patch embedding** is a convolution whose kernel size equals its stride (16 x 16 in ViT-B/16), turning each patch into one token; Fine-tuning a vision model (ViT) builds this layer.
- Detectors such as YOLO and feature pyramids run on CNN backbones (Object detection and counting).
- Speech encoders start with strided 1-D convolutions over the waveform or spectrogram frames, and Mamba-style layers use a short depthwise causal convolution (Speech-to-text: features, CTC, transducers, Whisper and WER; Hybrid attention and SSM models).

> **key:** Convolution is an assumption, not an era. Where locality and translation structure hold and data or compute is limited, its inductive bias is cheap accuracy; with very large data, attention can learn similar structure, and ConvNeXt shows much of the reported gap came from training recipes.

**Quiz:** A depthwise separable convolution with 3 x 3 kernels replaces a standard 3 x 3 convolution at 256 channels in and out. Roughly how many times fewer weights does it have?
A. 2 times
B. About 8.7 times
C. 256 times
D. 9 times exactly

*Answer:* B. About 8.7 times. Standard: 256 x 256 x 9 = 589,824. Separable: 256 x 9 + 256 x 256 = 67,840. The ratio is about 8.7, approaching 9 (the k squared factor) as channels grow, because the pointwise 1 x 1 term dominates.

**Quiz:** ConvNeXt's first experiment changed only the training recipe of ResNet-50 and gained 2.7 points. What does that suggest about comparisons between architectures from different years?
A. Newer architectures are always better
B. Training recipes do not matter for CNNs
C. ResNet-50 was mis-implemented
D. Part of a reported architecture gap can come from better training, so fair comparisons need matched recipes

*Answer:* D. Part of a reported architecture gap can come from better training, so fair comparisons need matched recipes. ResNet-50 went from 76.1% to 78.8% with no architectural change. Comparing a 2015 model trained the 2015 way against a 2021 model trained the 2021 way mixes the two effects.

## Lesson 14: What CNNs learn, and where the assumptions break

Zeiler and Fergus (2013) visualised what units in an ImageNet CNN respond to by projecting their strongest activations back to pixel space. They describe a hierarchy: layer 2 responds to corners and other edge and colour conjunctions; layer 3 captures similar textures such as mesh patterns and text; layer 4 is more class-specific, for example dog faces and birds' legs; layer 5 shows entire objects with significant pose variation. The lab's first layer, oriented edge detectors, is the bottom of that hierarchy.

The structure is not magic, though, and three of its promises are weaker than they sound.

**1. Shift invariance is only approximate.** Convolution is equivariant, but pooling and stride keep only every second position. Zhang (2019) gives a 1-D example: max pooling with window 2 and stride 2 turns $[0, 0, 1, 1, 0, 0, 1, 1]$ into $[0, 1, 0, 1]$, but the same signal shifted by one turns into $[1, 1, 1, 1]$. Downsampling without first blurring ignores the sampling theorem and causes **aliasing**: detail that changes faster than the coarser grid can represent shows up as a different, false pattern; the paper shows that adding a low-pass filter before downsampling improves both ImageNet accuracy and consistency under shifts.

**Animation: Max pooling (window 2, stride 2) is not shift-equivariant**
1. Input [0, 0, 1, 1, 0, 0, 1, 1]. Pool pairs (0,1), (2,3), (4,5), (6,7): output [0, 1, 0, 1].
2. Shift the input left by one pixel. The pairs now straddle different values and the output becomes [1, 1, 1, 1], not a shifted copy of [0, 1, 0, 1]. One pixel changed what the next layer sees.

The lab CNN shows the same effect. Shifting all 10,000 test digits right by 1 pixel changes the predicted class for 1.06% of them, and by 2 pixels for 3.14%. The usual practical fix is **data augmentation**: show the network shifted copies during training. AlexNet trained on random 224 x 224 crops of 256 x 256 images plus mirror images, which its authors say enlarges the training set by a factor of 2048 (though the examples are highly interdependent).

```
from torchvision import transforms
aug = transforms.Compose([transforms.RandomCrop(28, padding=4),  # random shift of up to 4 px
                          transforms.ToTensor()])
# same CNN, same optimiser and schedule; only the training images change
```
*Retrain the lab CNN with random crops: pad each training image by 4 pixels, then crop a random 28 x 28 window. Results in the next figure, from one run.*

**Animation: Test accuracy under shifts: plain CNN vs CNN trained with random crops**
1. Plain CNN (from the lab): 98.9% unshifted, 70.6% at 4 pixels, 30.7% at 6.
2. With random-crop augmentation: 98.6% unshifted (slightly lower, 0.30 points), but 97.8% at 4 pixels and 94.4% at 6. The 1-pixel prediction flip rate fell from 1.06% to 0.86%.

**2. Other transformations are not built in.** As *Deep Learning* notes, convolution is not naturally equivariant to changes of scale or rotation. A CNN copes with a rotated or zoomed object only if training data (or augmentation) showed it such variations.

**3. CNNs may not look at what you think.** Geirhos et al. (2019) built cue-conflict images, such as a cat's shape filled with elephant skin texture, and found that ImageNet-trained CNNs are strongly biased toward recognising **textures** rather than shapes, the opposite of human observers. Training the same ResNet-50 on Stylized-ImageNet, where textures are randomised, produced a shape-based representation with better robustness to many image distortions.

> **warn:** A high test score on one dataset does not show that a CNN uses the features a person would. Test robustness directly: shifted, rescaled, rotated, re-textured or differently lit inputs, measured on the cases your application will actually see.

> **key:** The whole course in one line: a convolution is a small, shared, local linear filter. Stacking it with nonlinearities, downsampling and residual connections builds a hierarchy from edges to objects, with far fewer parameters than an MLP, but its invariances are partial and must be checked, not assumed.

**Quiz:** A CNN classifies a test image correctly but changes its answer when the image is shifted by one pixel. Which component is the most likely cause?
A. The convolution weights, which are position-specific
B. Strided downsampling (pooling or stride 2), which samples the feature maps at fixed positions and can alias
C. The ReLU, which is not shift-equivariant
D. The softmax at the output

*Answer:* B. Strided downsampling (pooling or stride 2), which samples the feature maps at fixed positions and can alias. Stride-1 convolutions and ReLU are shift-equivariant, apart from border effects. Subsampling keeps every second position, so a one-pixel shift can change which values survive, as in Zhang's pooling example.

**Quiz:** You need a CNN to recognise parts photographed at any rotation, but your training photos are all upright. What is the most direct fix?
A. Use larger kernels
B. Add more max pooling layers
C. Augment training with random rotations (or use an architecture designed for rotation equivariance)
D. Switch from max pooling to average pooling

*Answer:* C. Augment training with random rotations (or use an architecture designed for rotation equivariance). Convolution gives translation equivariance only. Rotation robustness has to come from the data, through augmentation, or from specialised layers; pooling and kernel size do not provide it.

## Sources

- [Goodfellow, Bengio, Courville, Deep Learning, chapter 9: Convolutional Networks](https://www.deeplearningbook.org/contents/convnets.html)
- [Stanford CS231n notes: Convolutional Neural Networks](https://cs231n.github.io/convolutional-networks/)
- [Dumoulin and Visin (2016), A guide to convolution arithmetic for deep learning](https://arxiv.org/abs/1603.07285)
- [PyTorch docs: torch.nn.Conv2d](https://docs.pytorch.org/docs/stable/generated/torch.nn.Conv2d.html)
- [PyTorch docs: torch.nn.BatchNorm2d](https://docs.pytorch.org/docs/stable/generated/torch.nn.BatchNorm2d.html)
- [LeCun, Bottou, Bengio, Haffner (1998), Gradient-based learning applied to document recognition](http://yann.lecun.com/exdb/publis/pdf/lecun-01a.pdf)
- [Krizhevsky, Sutskever, Hinton (2012), ImageNet Classification with Deep Convolutional Neural Networks](https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html)
- [Simonyan and Zisserman (2014), Very Deep Convolutional Networks for Large-Scale Image Recognition](https://arxiv.org/abs/1409.1556)
- [Szegedy et al. (2014), Going Deeper with Convolutions](https://arxiv.org/abs/1409.4842)
- [Lin, Chen, Yan (2013), Network In Network](https://arxiv.org/abs/1312.4400)
- [He, Zhang, Ren, Sun (2015), Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
- [Ioffe and Szegedy (2015), Batch Normalization](https://arxiv.org/abs/1502.03167)
- [Chetlur et al. (2014), cuDNN: Efficient Primitives for Deep Learning](https://arxiv.org/abs/1410.0759)
- [Lavin and Gray (2015), Fast Algorithms for Convolutional Neural Networks](https://arxiv.org/abs/1509.09308)
- [Luo, Li, Urtasun, Zemel (2016), Understanding the Effective Receptive Field in Deep CNNs](https://arxiv.org/abs/1701.04128)
- [Yu and Koltun (2015), Multi-Scale Context Aggregation by Dilated Convolutions](https://arxiv.org/abs/1511.07122)
- [Zeiler and Fergus (2013), Visualizing and Understanding Convolutional Networks](https://arxiv.org/abs/1311.2901)
- [Zhang (2019), Making Convolutional Networks Shift-Invariant Again](https://arxiv.org/abs/1904.11486)
- [Geirhos et al. (2019), ImageNet-trained CNNs are biased towards texture](https://arxiv.org/abs/1811.12231)
- [Liu et al. (2022), A ConvNet for the 2020s](https://arxiv.org/abs/2201.03545)
- [torchvision models (parameter counts computed from these implementations)](https://docs.pytorch.org/vision/stable/models.html)
- [scikit-image docs: skimage.filters (Sobel kernels)](https://scikit-image.org/docs/stable/api/skimage.filters.html)
- [PyTorch docs: torch.backends (cudnn.benchmark)](https://docs.pytorch.org/docs/stable/backends.html)
- [Odena, Dumoulin, Olah (2016), Deconvolution and Checkerboard Artifacts (Distill)](https://distill.pub/2016/deconv-checkerboard/)
