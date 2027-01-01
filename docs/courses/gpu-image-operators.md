# GPU image operators: resize, warp, color convert and convolution

How to write vision preprocessing operators for a GPU: layout and pitch, half-pixel resize and antialiasing, warps and borders, texture units, color matrices and NV12, tiled convolution and batching.

GPU and accelerators · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/gpu-image-operators

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md), [GPU memory hierarchy and coalescing](https://devdump.katkode.com/courses/gpu-memory-hierarchy-coalescing.md)

## What you will learn

- Explain why the layout (NHWC or NCHW) and the row pitch decide whether the loads of a per-pixel kernel coalesce
- Compute bilinear and nearest resize outputs with the half-pixel center convention, and the shift that an off-by-half error causes
- Explain a warp as an inverse map, choose a border rule and predict the index that each rule fetches
- Compute a BT.601 luma value in float and in the 14-bit fixed point of CV-CUDA, and explain why BT.709 gives a different answer
- Compute how many extra loads a shared-memory halo adds, and when one batched launch is faster than one launch per image
- Compute antialiased resize weights whose support grows with the shrink factor, and explain why 2-tap bilinear aliases
- Predict the error of texture-unit filtering from its 8-bit fractional weights, and match address modes to border rules
- Lay out an NV12 frame, decode it with the right matrix and range, and count the bytes that a fused preprocessing kernel saves

## Lesson 1: Pixels in memory: NHWC, NCHW, pitch and a warp's 96 bytes

A vision pipeline in front of a model does the same four things to every frame. It decodes the frame, resizes it, converts its color and normalizes it into the tensor the network wants. Each of those steps touches every pixel once and does a few arithmetic operations on it. So these steps are bandwidth problems, not math problems. The first thing that decides their speed is not the interpolation formula. It is where the bytes are.

Two layouts are the most common. In **NHWC** (also called interleaved or packed), the channels of a pixel sit next to each other: R, G, B, R, G, B. In **NCHW** (planar), each channel is a full image of its own: all the reds, then all the greens, then all the blues. CV-CUDA is NVIDIA's open-source library of computer vision operators that run on the GPU. It names both as tensor layouts, where N is the batch index, H is height, W is width and C is channels.

$$
\text{NHWC: } \text{off} = n\,S_n + y\,S_y + x\,C + c \qquad \text{NCHW: } \text{off} = n\,S_n + c\,S_c + y\,S_y + x
$$
*Byte offsets for an 8-bit image. In words: NHWC adds n times the image stride, y times the row stride, x times C, then c. NCHW steps n, c and y by their strides, then adds x. Each dimension stores its own stride S, not a value derived from the width. Stored strides are what let a row have padding.*

That padding is the **pitch**: the number of bytes from the start of one row to the start of the next. The pitch can be larger than the useful bytes in the row. RGB8 means red, green and blue at 8 bits (one byte) each, so a pixel is 3 bytes. A 1021-pixel-wide RGB8 row holds 1021 times 3, or 3063, useful bytes. Pad it to a 32-byte boundary, and the pitch becomes the next multiple of 32, which is 3072. That is nine bytes of waste per row, and in return every row gets the same alignment as the first.

CV-CUDA exposes the pitch directly: `cvcuda.Image((1920, 1080), cvcuda.Format.RGB8, rowalign=32)` aligns rows to 32-byte boundaries. `cudaMalloc()` is the call that allocates GPU memory. The CUDA C++ Best Practices Guide says that its memory is "guaranteed to be aligned to at least 256 bytes". So row zero always starts well aligned, and the pitch extends that promise to row 7.

Always index with the stored stride, never with width times channels. A kernel that assumes the two are equal reads the padding as if it were pixels. The result is an image that shears by a few pixels per row.

Two GPU terms come next. A **warp** is a group of 32 threads that run the same instruction together, and each thread in it is a **lane**. A load is **coalesced** when the lanes read neighbouring addresses, so the hardware serves them with few 32-byte memory blocks called **sectors**.

**Animation: The same four pixels, two layouts, one warp**
1. One row of four RGB8 pixels, 12 bytes either way. NHWC keeps a pixel's three channels adjacent; NCHW keeps a channel's pixels adjacent. The bytes are identical, only the order differs.
2. Lane 0 of a warp handles pixel 0. In NHWC its three channels are bytes 0, 1, 2, one short contiguous run. In NCHW they are bytes 0, 4, 8, one in each plane, three separate streams that are 4 bytes apart here and H times W bytes apart in a real image.
3. Now look at one instruction instead of one lane. The load that fetches the red channel runs in all four lanes at once. In NHWC those addresses are 3 bytes apart; in NCHW they are 1 byte apart, the fully coalesced case.
4. A full warp of 32 lanes, one pixel each, spans 96 bytes of NHWC: three 32-byte sectors. The warp's footprint is contiguous, so nothing is wasted overall, but each single-byte load instruction uses only 32 of the 96 bytes its sectors carry.

The fix is to widen the access, not to change the layout. `uchar3` is the CUDA built-in type for three unsigned bytes. Its alignment is 1, so it may start at any byte address. As a result, the hardware cannot fetch it as one wider word. RGBA8 adds a fourth byte per pixel, alpha (opacity). Then one pixel fills exactly one aligned 4-byte word.

CV-CUDA's color conversion source code states the point exactly: "a uchar3 has alignment 1, so one RGB8 pixel is three 1-byte accesses. A four-pixel carrier moves the same bytes in three 4-byte accesses, or one 16-byte access for RGBA8 - a quarter of the memory instructions".

The carrier is a small struct of four RGB8 pixels: 12 bytes, aligned to 4. So the kernel can move it as whole 4-byte words. Here is the count for 32 pixels:

- The naive uchar3 kernel makes 96 single-byte accesses.
- The carrier makes 24 four-byte accesses.
- An RGBA8 format makes 32 four-byte accesses, if each lane loads a whole pixel at once.

The CV-CUDA resize operator tunes the block shape for the same reason. The var-shape dispatch is the path for a batch of images with different sizes. Its comment says that "A warp row spans BLOCK_WIDTH * sizeof(T) bytes of the output". Take a 1-byte single-channel image and a block 8 columns wide. The block covers only 8 bytes of a row, and the kernel becomes "L1/TEX-throughput bound".

L1/TEX is the unit in each streaming multiprocessor that serves both L1 cache and texture loads. Throughput bound means that the number of requests this unit can handle limits the kernel, not memory bandwidth. So the code widens that case to 32 columns. A warp row then covers a whole 32-byte sector.

**Animation: Memory instructions for one warp to read 32 pixels**
1. The naive uchar3 kernel issues 3 single-byte loads per lane. A four-pixel carrier moves the same 96 bytes in 4-byte chunks. RGBA8 is one aligned 4-byte load per pixel, 128 bytes with alpha; a 16-byte carrier of four RGBA8 pixels needs only 8.
2. The same three in bytes fetched per byte used by the instruction. The byte-load kernel pulls 96 bytes of sectors to use 32 of them; the wide accesses use everything. Simplified: L1 hits make the waste cheaper than this ratio.

> **key:** For a per-pixel operator, layout plus pitch decides how wide an aligned access each lane can make. NHWC gives the channels of a pixel locality. It also lets one load carry a whole pixel when you pad the channels to 4. NCHW gives each channel a unit-stride stream. Neither layout is wrong, and both lose if the kernel accesses one byte at a time.

Before the model sees a frame, there is one more layout change. Decoders and image libraries produce NHWC bytes, while most vision networks take NCHW floats. So the last preprocessing step converts between them. That conversion is a transpose: element (y, x, c) moves to (c, y, x). Reads that are contiguous along c become writes that are H x W elements apart. The transpose case study in the GPU memory hierarchy course explains why a naive transpose is slow and how a shared-memory tile fixes it.

In practice, the last preprocessing kernel also does the transpose, fused into the same pass (lesson 7). That kernel writes each normalized value straight into its channel plane. NVIDIA's DALI exposes the transpose as an option of its fused crop, mirror and normalize operator.

**Quiz:** A color-convert kernel reads an RGB8 (uchar3) NHWC image with one pixel per thread. Why is the load efficiency per instruction about 33 percent?
A. The image rows are not padded, so the second row starts unaligned
B. Each channel load has stride 3 across lanes, so its sectors carry three times the bytes that one instruction uses
C. NHWC always loses to NCHW because planes are contiguous
D. A warp of 32 threads cannot cover 96 bytes in fewer than 32 transactions

*Answer:* B. Each channel load has stride 3 across lanes, so its sectors carry three times the bytes that one instruction uses. A uchar3 has alignment 1, so a pixel is three separate 1-byte accesses. Each of those instructions touches 32 addresses that are 3 bytes apart. Each instruction spans 96 bytes of sectors to deliver 32 useful bytes. The total footprint of the warp is still contiguous. So the fix is a wider access (a 4-pixel carrier or an RGBA8 format), not a different layout.

**Quiz:** An RGB8 image is 1021 pixels wide. Its rows are padded to 32 bytes, so the pitch is 3072. What is the byte offset of the green channel of pixel (x = 5, y = 7)?
A. 21519
B. 3079
C. 21520
D. 21457

*Answer:* C. 21520. The offset is y times pitch, plus x times channels, plus c. So 7 x 3072 = 21504, plus 5 x 3 = 15, plus c = 1, gives 21520. Width times channels (3063) in place of the pitch gives 21457. That offset is 63 bytes earlier, near the end of row 6. This error is the shear a kernel shows when it ignores the stored stride.

## Lesson 2: Resize: the half-pixel center, worked on a four-pixel row

A resize kernel is a **gather**: one thread owns one output pixel. The thread computes where that output pixel came from in the source, then reads the taps it needs. A tap is one source pixel that the interpolation reads and weights. The word comes from signal processing, where each tap of a filter is one weighted input. So the whole operator is one question, asked once per output pixel: given output index $x_d$, what is the source coordinate $x_s$?

The naive answer is $x_s = x_d \cdot s$ with $s = W_{src}/W_{dst}$. It treats a pixel as a point at integer coordinates. Production libraries now share a different convention. It treats a pixel as a little square whose **center** sits at integer coordinates, so the mapping runs from center to center.

$$
x_s = \left(x_d + \tfrac{1}{2}\right) s - \tfrac{1}{2}, \qquad s = \frac{W_{src}}{W_{dst}}
$$
*The half-pixel center convention. Add a half to reach the center of the output pixel. Scale into source units. Then subtract a half to get back to source pixel indices.*

The code does exactly this. CV-CUDA's bilinear resize computes `float fy = (float)((dst_y + 0.5f) * scale_y - 0.5f)` and the same for x. Then it takes `sx = floor(fx)` and uses the fractional part as the weight.

Bilinear interpolation reads the 2x2 source pixels around the coordinate and blends them by distance. First it interpolates linearly along x on each of the two rows. Then it interpolates linearly between those two results along y. On one axis, the weight of a tap is 1 minus its distance from the coordinate. That is why the fractional part is the weight of the right-hand tap.

NPP (NVIDIA Performance Primitives) is NVIDIA's library of image and signal processing functions. It documents the same thing for its ResizeSqrPixel functions, in a different algebra. With `nAdjustedXFactor = 1.0 / nXFactor` and `nAdjustedXShift = nXShift * nAdjustedXFactor + ((1.0 - nAdjustedXFactor) * 0.5)`, it sets `nSrcX = nAdjustedXFactor * nDstX - nAdjustedXShift`.

Expand that with no extra shift requested: $s\,x_d - (1-s)/2 = s(x_d + 1/2) - 1/2$. It is the same formula. NPP describes it in these words: the functions "attempt to choose source pixels that would approximately represent the center of the destination pixels".

**Animation: Upscaling a 4-pixel row to 8 with bilinear weights**
1. Source row of four 8-bit values, output row of eight. The scale is s = 4/8 = 0.5, so every output pixel asks for a source coordinate half a step apart.
2. Output 0 maps to x_s = (0 + 0.5) x 0.5 - 0.5 = -0.25, which is outside the source. CV-CUDA clamps the index to 0 and forces the weight to 0, so the output is simply source[0] = 10.
3. Output 1 maps to x_s = 0.25: floor gives index 0, the fractional part 0.25 is the weight on the right tap, so the value is 0.75 x 10 + 0.25 x 40 = 17.5.
4. Output 2 maps to 0.75, the same pair of taps with the weights swapped: 0.25 x 10 + 0.75 x 40 = 32.5. Each source interval of one pixel feeds exactly two outputs at 2x upscale.
5. The whole row. Outputs 3 to 6 interpolate inside the source; output 7 maps to 3.25, past the last center, where the index is clamped to 2 and the weight forced to 1, so it returns source[3] = 160.
6. Drop the two halves and the same eight outputs become 10, 25, 40, 65, 90, 125, 160, 160. The image slides left by half an output pixel and the last two outputs are now duplicates of the edge.

**Predict:** Now downscale the same row by 2, from 4 pixels to 2, with bilinear interpolation and half-pixel centers. What are the two output values? What are the weights?

*Answer:* With $s = 2$, $x_s = 2x_d + 0.5$. So output 0 reads coordinate 0.5 and output 1 reads 2.5. Both have a fractional part of exactly 0.5. So each output is the plain average of two neighbours: 25 and 125.

That result is not a coincidence of this row. At an exact 2x downscale, every output lands on a half-integer. For this reason, CV-CUDA ships a specialized kernel for the case. Its comment reads "At `src == 2*dst` every output has `srcCoord = 2*dst + 0.5`", and its weights are hard-coded to `float2{0.5f, 0.5f}`. In two dimensions, bilinear at exactly 2x is therefore identical to a 2x2 box average.

**Decimation** means keeping every s-th pixel and dropping the rest. **Aliasing** is what decimation does to fine detail. A pattern that changes faster than the new pixel spacing either disappears or shows up as a false, coarser pattern. Examples are jagged edges and moire (false wavy bands over fine regular detail). Aliasing happens because nothing averaged the pattern before sampling.

**Animation: A 4x4 image to 2x2: averaging versus decimation**
1. The 4x4 source. We want a 2x2 output, so s = 2 on both axes and every output coordinate is a half-integer.
2. Output (0,0) maps to source (0.5, 0.5). All four bilinear weights are 0.25, so it is the average of the top-left 2x2 block: (10 + 40 + 20 + 50) / 4 = 30.
3. Output (0,1) maps to (2.5, 0.5) and averages the next block: (90 + 160 + 100 + 170) / 4 = 130. The four outputs come out as 30, 130 on the first row and 50, 150 on the second.
4. Without the half-pixel term every output coordinate is an exact integer, all the weight lands on one tap, and bilinear collapses into decimation: the outputs are 10, 90 and 30, 110. That is where downscaling aliasing comes from.

Nearest neighbour has the same choice and the same trap. For `NVCV_INTERP_NEAREST`, CV-CUDA computes `sy = min(floor((dst_y + 0.5f) * scale_y), height - 1)`. For `NVCV_INTERP_NEAREST_FLOOR`, it drops the offset. On our row, 4 down to 2, the half-pixel version picks source indices 1 and 3 (values 40 and 160). The floor version picks 0 and 2 (values 10 and 90). One missing constant makes a difference of a whole source pixel.

How big is the error in general? Subtract the two formulas. The correct one expands to $x_d s + s/2 - 1/2$. Take away the naive $x_d s$, and $s/2 - 1/2$ is left. So the naive coordinate is short of the correct one by $(s-1)/2$ source pixels. This shift is the same at every position. The error is zero only at $s = 1$.

Resizing 1920 wide down to 224 means $s = 8.571$ and a shift of 3.79 source pixels (8.571 minus 1, halved). A detector is a model that predicts object boxes as pixel coordinates. That shift is why a detector trained on one preprocessing stack can lose accuracy when inference uses the other.

**Animation: Shift from dropping the half-pixel term**
1. From a 1920-wide source, the error measured in source pixels grows without bound as the output gets smaller: 3.79 source pixels at the common 224-wide crop, and zero only when the output width equals the source width.
2. In output pixels the same error saturates just under half a pixel, which is why the bug is easy to miss by eye on a thumbnail and still moves every box coordinate a detector regresses.
3. Raise the source to 4096 wide and both curves rise: the same output size now needs a bigger scale factor, so the same missing constant costs more. Upscaling (output wider than source) flips the sign and shifts the other way.

One more problem hides in the 1920 to 224 example. At $s = 8.57$, bilinear still reads only the two source columns nearest each output coordinate. Over a whole row, that is 448 of the 1920 columns. So 77 percent of the source pixels never influence the output at all.

The half-pixel term fixes the geometry, not the filtering. Detail finer than the new pixel spacing either vanishes between the taps or turns into the false patterns described above. The next lesson fixes that problem.

> **warn:** A common misconception is that interpolation conventions only matter for image quality. They also move geometry. Suppose training resized with half-pixel centers and inference resizes without them. Then every pixel coordinate the model predicts is offset by $(s-1)/2$ source pixels. No amount of retraining of the head (the final prediction layers) fixes a preprocessing mismatch.

**Quiz:** You resize a 4-pixel row to 2 pixels with nearest neighbour. Which source indices does the half-pixel convention read? Which does the floor convention read?
A. Both read 0 and 2, because floor of a half-integer rounds down
B. Half-pixel reads 1 and 3; floor reads 0 and 2
C. Half-pixel reads 0 and 2; floor reads 1 and 3
D. Both read 1 and 3, because the half is added before scaling

*Answer:* B. Half-pixel reads 1 and 3; floor reads 0 and 2. Half-pixel: floor((0 + 0.5) x 2) = 1 and floor((1 + 0.5) x 2) = 3. Floor convention: 0 x 2 = 0 and 1 x 2 = 2. At this scale the two conventions never agree on a single pixel. The half-pixel convention reads the source pixel that covers the center of the output pixel.

**Quiz:** Dropping the minus one half from the source coordinate produces a shift of (s - 1) / 2 source pixels. When is that shift exactly zero?
A. When the output is larger than the source
B. Only when s = 1, that is when the output size equals the source size
C. When s is an integer, because the taps land on pixel centers
D. When nearest neighbour is used instead of bilinear

*Answer:* B. Only when s = 1, that is when the output size equals the source size. The expression (s - 1) / 2 is zero only at s = 1. Integer scale factors are the worst case for visibility, not the safe case. At s = 2 the shift is half a source pixel, and at s = 4 it is 1.5 source pixels. Upscaling gives a negative shift, not zero.

## Lesson 3: Downscaling without aliasing: area, antialiased bilinear and bicubic

Lesson 2 ended on a warning that it did not resolve. Resizing 1920 columns down to 224 with half-pixel bilinear means $s = 8.57$. Bilinear still reads only the 2 source columns nearest each output coordinate. Across the whole row, that is 448 distinct columns out of 1920. So 77 percent of the image is never looked at.

Shrink the problem to a toy. An 8-pixel row holds one bright pixel: 10, 10, 10, 10, 10, 250, 10, 10. We want 2 outputs, so $s = 4$. Half-pixel bilinear sends output 0 to $x_s = 1.5$ and output 1 to $x_s = 5.5$. It reads pixels 1 and 2, then 5 and 6, with a weight of 0.5 each. The outputs are 10 and 130.

**Predict:** Move the bright pixel one place to the left, so the row is 10, 10, 10, 10, 250, 10, 10, 10. Use the same 2-tap bilinear and the same coordinates, 1.5 and 5.5. What are the two outputs?

*Answer:* Both are **10**. The taps are still pixels 1, 2, 5 and 6, and none of them is the bright one. So the line disappears from the output.

That is aliasing in its plainest form. Whether a fine detail survives depends on where it falls relative to a few fixed taps. It does not depend on how bright or how large the detail is. Imagine a video of a thin wire that moves sideways one pixel per frame. The wire would blink on and off.

**Animation: Shrinking 8 pixels to 2: which taps each method reads**
1. The row with its bright pixel at index 4. With s = 4 each output pixel stands for 4 source pixels: output 0 for indices 0 to 3, output 1 for indices 4 to 7.
2. Half-pixel bilinear: output 1 maps to 5.5 and reads only indices 5 and 6 at weight 0.5 each. The bright pixel gets weight 0, so both outputs are 10 and the line is gone.
3. Area averaging, OpenCV's INTER_AREA: each output is the mean of the 4 source pixels its footprint covers, so the line lands in output 1 as (250 + 10 + 10 + 10) / 4 = 70. Moving it inside the footprint does not change that.
4. Antialiased triangle, Pillow's bilinear: the tent is stretched 4x, so output 1 (center 6) reads indices 2 to 7. Raw weights 0.125 to 0.875, renormalized to sum 1 because the tail past index 7 is cut off.
5. Now the bright pixel feeds both outputs, 35.7 and 52.9, because the stretched tents overlap. Shift it by one pixel and the outputs shift smoothly instead of jumping between 10 and 130.

The fix is a rule from sampling theory. Before you keep one sample out of every $s$, low-pass filter the signal, so nothing finer than the new spacing is left to alias. The signal processing basics course derives this rule. That course is not a prerequisite here. For resize, this rule means that the filter must get **wider as the scale factor grows**.

Pillow's resampler does exactly this. Its `precompute_coeffs` sets `filterscale = scale` (clamped to at least 1), then `support = filterp->support * filterscale`. The support of a filter is how far from the center its weights are nonzero. It is 1 pixel for the triangle (bilinear) filter and 2 for bicubic.

The center of each output is `(xx + 0.5) * scale`, the half-pixel convention again. Pillow weights every source pixel within the support by the filter, evaluated at its distance divided by `filterscale`. Then it divides the weights by their sum, so a row of constant value stays constant even when an edge clips the window.

$$
w_i = \frac{K\!\left(\frac{i + \frac12 - c}{s'}\right)}{\sum_j K\!\left(\frac{j + \frac12 - c}{s'}\right)}, \qquad c = \left(x_d + \tfrac12\right)s, \qquad s' = \max(s, 1)
$$
*Antialiased resampling weights. In words: stretch the filter K by s' (the scale factor when shrinking, 1 when enlarging). Center it on the footprint of the output pixel. Weigh each source pixel i at its center i + 1/2, and normalize.*

The formula has two consequences. First, when enlarging, $s' = 1$ and the stretched triangle is the ordinary 2-tap bilinear tent. So antialiased and plain bilinear agree exactly on upscales.

Second, when shrinking, the window holds about $2s$ taps per axis for the triangle and $4s$ for bicubic. For 1920 to 224, the script below finds 13 to 18 taps per output for the triangle (17.1 on average). For bicubic it finds 21 to 35 (34.1 on average). Plain bilinear uses a fixed 2.

**Area** interpolation is the third option. OpenCV's `INTER_AREA` averages the source pixels that the footprint of each output covers. It weights a partly covered pixel by its overlap.

Its documentation calls it "a preferred method for image decimation, as it gives moire'-free results". Moire, as lesson 2 said, is the false wavy pattern that aliasing paints over fine regular detail. Area is a box filter of width $s$. It is cheaper than a tent of width $2s$ and a little less smooth.

```
import numpy as np
def tri(x): x = np.abs(x); return np.where(x < 1, 1 - x, 0.0)

def coeffs(insize, outsize, K=tri, support=1.0):   # after Pillow's precompute_coeffs
    scale = insize / outsize; fs = max(scale, 1.0); sup = support * fs
    rows = []
    for xx in range(outsize):
        c = (xx + 0.5) * scale
        lo = max(int(c - sup + 0.5), 0); hi = min(int(c + sup + 0.5), insize)
        i = np.arange(lo, hi); w = K((i - c + 0.5) / fs)
        rows.append((i, w / w.sum()))
    return rows

for i, w in coeffs(8, 2): print(i, w.round(3))
n = [len(i) for i, _ in coeffs(1920, 224)]
print('1920 to 224 taps per output:', min(n), max(n), round(np.mean(n), 1))
```
*Output: [0 1 2 3 4 5] [0.179 0.25 0.25 0.179 0.107 0.036], then [2 3 4 5 6 7] [0.036 0.107 0.179 0.25 0.25 0.179], then 1920 to 224 taps per output: 13 18 17.1. We ran it with NumPy on an M5 Pro.*

**Animation: False pattern left after shrinking fine stripes 1920 to 224**
1. Vertical stripes with a period of 2.3 pixels, far finer than the new spacing, so the right answer is flat gray. Bar height is the standard deviation of one output row: 0 means no false pattern. Fixed-tap filters keep most of the input's 90.
2. The same with a 3.1-pixel period. Nearest, 2-tap bilinear and 4-tap bicubic (OpenCV) invent strong stripes; area leaves a faint ripple; the support-scaled filters (Pillow's algorithm in NumPy) are flat to within a level.

**Bicubic** interpolation weights 4 taps per axis (16 in 2-D) with a cubic convolution kernel. That kernel is a piecewise cubic with a free parameter $a$. The parameter sets how far the kernel dips below zero beyond the nearest neighbours. These negative lobes make bicubic look sharper than bilinear. Libraries do not agree on $a$: Pillow's `bicubic_filter` uses `#define a -0.5`, while OpenCV's `interpolateCubic` uses `const float A = -0.75f`.

$$
K(x) = \begin{cases} (a+2)|x|^3 - (a+3)|x|^2 + 1 & |x| < 1 \\ a|x|^3 - 5a|x|^2 + 8a|x| - 4a & 1 \le |x| < 2 \\ 0 & \text{otherwise} \end{cases}
$$
*The Keys cubic kernel as both libraries code it. For any a, the four weights at one fractional offset sum to exactly 1.*

**Animation: Bicubic weights at fractional offset 0.25, two values of a**
1. Weights for a source coordinate 0.25 past tap 0, computed with Pillow's formula (top) and OpenCV's (bottom). Both rows sum to 1; the outer taps are negative.
2. Apply them to the course row 10, 40, 90, 160 at x_s = 1.25: a = -0.5 gives 50.625, a = -0.75 gives 52.03, plain bilinear gave 52.5. The same name, bicubic, gives a different number per library.

These differences are not cosmetic. Parmar, Zhang and Zhu (Clean-FID, arXiv 2104.11222) took the same 1024x1024 face photos of FFHQ (Flickr-Faces-HQ, a standard face dataset). They resized the photos to 299x299 with different libraries. Then they measured FID between each version and the Pillow-bicubic version. FID is a distance between the feature statistics of two image sets, and generative-model papers report it. Identical images should score 0.

The results:

- Pillow bilinear, which also scales its support, scored 0.64.
- TensorFlow and PyTorch bilinear, with fixed-width filters, scored 4.34 and 4.36.
- Naive nearest scored 7.43.

The library defaults change over time, so check the one you call. Pillow made all its resize filters convolution based and antialiased in 2.7.0 ("All of them are antialias from now on"). The `Resize` transform in torchvision has an `antialias` flag whose default became True in v0.17. OpenCV's `INTER_LINEAR` stays 2-tap.

**Animation: Clean-FID: same FFHQ images, different resize, FID vs PIL bicubic**
1. FID between FFHQ real images resized 1024 to 299 with PIL bicubic and the same images resized another way (Table 1 of the Clean-FID paper). Support-scaled filters agree closely; fixed-width ones sit near naive subsampling.

On a GPU, antialiased resize is a separable two-pass kernel, with one difference: the number of taps varies per output. The usual layout copies Pillow. First, precompute, per output column, the first source index and a short array of weights. For our case that is 224 columns x at most 18 weights. Then each thread loops over its own window.

Cost grows linearly with $s$. So shrinking a 3840-wide frame to 224 costs about twice the taps per output of shrinking a 1920-wide one. Neighbouring outputs read overlapping windows. That overlap is exactly the reuse that the shared-memory tiling of lesson 8 captures.

The vendor libraries expose antialiased resize under other names. NPP lists `NPPI_INTER_SUPER`, supersampling, and returns an error if you ask it to enlarge on either axis. Apple's Core Image ships [CILanczosScaleTransform](https://developer.apple.com/documentation/coreimage/cilanczosscaletransform). It is a scale filtered with the Lanczos kernel, a windowed sinc wider than bicubic.

> **warn:** "Bilinear" is not one operator. Some libraries read a fixed 2x2 neighbourhood: OpenCV, CV-CUDA's bilinear resize and torchvision with `antialias=False`. Others read a window that grows with the scale factor: Pillow, and torchvision with `antialias=True`. The two kinds agree when enlarging and differ sharply when shrinking.
> 
> Take a random image shrunk from 480 to 224. The script in the last lesson finds outputs that differ by up to 132 levels.

> **key:** When shrinking by $s$, every source pixel must contribute to some output. So the support of the filter has to scale with $s$: area (a box of width $s$) or a stretched triangle or cubic. A fixed 2 or 4 taps per axis aliases once $s$ goes much past 2. Preprocessing must also match between training and serving.

**Quiz:** Pillow shrinks a 1920-wide row to 224 with its BILINEAR filter. Roughly how many source pixels does one interior output pixel read?
A. 2, because bilinear always reads the two nearest pixels
B. 4, a 2x2 neighbourhood in each direction
C. About 9, one footprint of width s = 8.57
D. About 17, a tent of support 1 stretched by s = 8.57 on each side

*Answer:* D. About 17, a tent of support 1 stretched by s = 8.57 on each side. The support is 1 x filterscale = 8.57 pixels on each side of the center, so the window spans about 17 pixels. The script counts 13 to 18 per output, 17.1 on average. A window of width s is area interpolation (a box). 2 taps is OpenCV's INTER_LINEAR, which does not scale its support.

**Quiz:** A classifier was trained on crops shrunk with Pillow's bicubic. For speed, the serving path shrinks with cv2.resize(INTER_LINEAR). Accuracy drops a little on images with fine texture. What is the most likely cause and fix?
A. The serving resize aliases fine texture that training never saw; switch serving to a support-scaled filter (INTER_AREA or an antialiased resize) that matches training
B. OpenCV uses BGR order; convert to RGB
C. Bicubic and bilinear differ only in sharpness, so retrain with blur augmentation
D. The half-pixel convention differs; add 0.5 to every output coordinate

*Answer:* A. The serving resize aliases fine texture that training never saw; switch serving to a support-scaled filter (INTER_AREA or an antialiased resize) that matches training. Pillow scales its filter with the shrink factor, and OpenCV's 2-tap bilinear does not. So fine texture aliases only at serving. Clean-FID measured that gap at FID 4.36, against 0.64 for matched antialiased filters. A wrong channel order would break every image, not only textured ones. Both libraries already use half-pixel centers.

## Lesson 4: Warp and affine: an inverse map plus a border rule

A warp moves pixels to new positions: rotate, shear, scale, or the general projective map that undoes the perspective of a camera. (In this lesson, "warp" means this image transform, not the group of 32 threads from lesson 1.) The common case is **affine**. Each new coordinate is a weighted sum of x and y plus a constant, so six numbers in a 2x3 matrix describe the map. Straight lines stay straight, and parallel lines stay parallel.

The obvious implementation walks the source pixels and writes each one where the transform sends it. That method is a **scatter**, and it fails in two ways. First, two source pixels can round to the same destination, which is a write conflict between threads. Second, some destinations get no writes at all (holes).

Take a 4x4 image rotated 30 degrees about its center. Round each of the 16 source pixels to the nearest destination. They land on 16 distinct cells, but only 12 of those cells fall inside the 4x4 output. Four destination pixels inside the grid are never touched. Extra threads cannot fill them, because the holes are a property of the map, not of the schedule.

**Predict:** So the kernel runs the other way: one thread per destination pixel, pulling from the source. Assume the transform is the usual 2x3 matrix that maps source to destination. What does the kernel need in order to do the pull?

*Answer:* It needs the **inverse** of that matrix. A gather asks "which source coordinate landed on me". So the kernel evaluates the map from destination to source.

For this reason, the API and the kernel disagree about direction, and both sides document it. NPP describes its affine coefficients forward: "A pixel location (x, y) in the source image is mapped to (x', y') in the destination image."

CV-CUDA takes that forward matrix and inverts it on the device, one thread per image, in `inverseMatWarpAffine`. The exception is when the caller passes `NVCV_WARP_INVERSE_MAP`. In that case "the caller's six coefficients are the destination-to-source map itself".

A **fused multiply-add** (FMA) is one instruction that computes a times b plus c with a single rounding. So a weighted sum of two terms plus a constant needs only two FMAs. The first is m1 times y plus m2, and the second is m0 times x plus that result. Either way, the cost is 4 FLOPs per coordinate, if you count an FMA as 2 (the roofline convention).

$$
\begin{bmatrix} x_s \\ y_s \end{bmatrix} = \begin{bmatrix} m_0 & m_1 & m_2 \\ m_3 & m_4 & m_5 \end{bmatrix} \begin{bmatrix} x_d \\ y_d \\ 1 \end{bmatrix}
$$
*What the kernel evaluates per output pixel. In words: x sub s is m0 x sub d plus m1 y sub d plus m2, and y sub s uses m3 to m5. Each coordinate needs two fused multiply-adds. The result is a fractional source coordinate, which then goes through the same interpolation as resize.*

```
// CV-CUDA, WarpCommon.cuh: the whole affine coordinate map
static __device__ __forceinline__ float2
calcCoord(const float *c_warpMat, int x, int y)
{
    const auto  fx   = static_cast<float>(x);
    const auto  fy   = static_cast<float>(y);
    const float xcoo = __fmaf_rn(fx, c_warpMat[0], fy * c_warpMat[1]) + c_warpMat[2];
    const float ycoo = __fmaf_rn(fx, c_warpMat[3], fy * c_warpMat[4]) + c_warpMat[5];
    return make_float2(xcoo, ycoo);
}

// Perspective adds one dot product and a reciprocal:
//   coeff = 1 / (fx*m6 + fy*m7 + m8);  xcoo = coeff * (fx*m0 + fy*m1 + m2);
```
*CV-CUDA writes each coordinate as a multiply, an FMA and an add. This pins the rounding, so its kernels match bit for bit. The cost is still 4 FLOPs per coordinate, 8 per pixel. The six coefficients are the same for every pixel, so the kernel stages them in shared memory once per block.*

Rotate our 4x4 by 30 degrees about its center. The forward matrix has rows $(0.866, -0.5, 0.951)$ and $(0.5, 0.866, -0.549)$. Those entries come from the angle and the center. cos 30 degrees is 0.866 and sin 30 degrees is 0.5. The third column is the shift that keeps the center (1.5, 1.5) in place:

- 1.5 minus (0.866 times 1.5 minus 0.5 times 1.5) equals 0.951.
- 1.5 minus (0.5 times 1.5 plus 0.866 times 1.5) equals minus 0.549.

Invert the matrix to get the map that the kernel runs: rows $(0.866, 0.5, -0.549)$ and $(-0.5, 0.866, 0.951)$. The inverse of a rotation is the rotation by minus 30 degrees, so the sines flip sign. The shift comes from the same method, to keep the center fixed.

Destination $(1,1)$ pulls from source $(0.817, 1.317)$, well inside the image. Destination $(0,0)$ pulls from $(-0.549, 0.951)$, which is outside the image, and so do 7 others. So half of this tiny output has no source to read.

**Animation: Which destination pixels fall off the source**
1. The source x coordinate the inverse map produces for each of the 16 destination pixels of a 30 degree rotation. Values below 0 or above 3 are outside the 4-pixel-wide source.
2. The source y coordinates for the same 16 pixels. A rotation mixes the axes, so a destination pixel can be inside on one axis and outside on the other.
3. Marking 1 where either coordinate leaves the source: 8 of 16 destination pixels need a border rule. Rotating a rectangle into a rectangle always does this, which is why warp takes a border mode and resize usually does not.

A border rule turns an out-of-range index into something readable. CV-CUDA's `NVCVBorderType` lists these rules:

- `NVCV_BORDER_CONSTANT` ("Uses a constant value for borders")
- `REPLICATE` ("Replicates the last element")
- `REFLECT` ("Reflects the border elements")
- `WRAP` ("Wraps the border elements")
- `REFLECT101` ("Reflects the border elements, excluding the last element")
- `CONSTANT_COVERAGE`, which blends the constant in by how much of the interpolation window fell outside

Other libraries use overlapping names. NPP has CONSTANT, REPLICATE and WRAP, but calls its reflecting modes MIRROR and MIRROR_REFL. The rules differ only in how they fold an index back. That difference shows up at exactly the pixels a model looks at near an object that the frame cuts off.

**Animation: What each border rule fetches for indices outside a 4-pixel row**
1. The source row has four pixels, values 10, 40, 90, 160 at indices 0 to 3. Interpolation near an edge asks for indices like -1 and 4, and the border rule decides what comes back.
2. REPLICATE (clamp): the index is clamped into range, so everything to the left reads pixel 0 and everything to the right reads pixel 3. Cheap, and it keeps the edge color, which is usually the least surprising choice for photos.
3. REFLECT: the row is mirrored with the edge pixel repeated, so -1 reads 0 and -2 reads 1, while 4 reads 3 and 5 reads 2. The fetched values become 40, 10 on the left and 160, 90 on the right.
4. REFLECT101: mirrored without repeating the edge, so -1 reads 1 and -2 reads 2. This is the rule most convolution libraries default to, because it does not double the edge pixel's weight in a filter.
5. WRAP takes the index modulo the width, so the left edge reads the right end of the row and the opposite edge bleeds in. CONSTANT, not drawn here, returns a fixed 0 instead, the honest choice when the model must tell that nothing was there.

> **tip:** Border handling does not give free precision. A bilinear tap set that straddles the edge mixes real and invented pixels, and the rule decides the invented part. Downstream code may need to know which output pixels are real. If so, carry a validity mask, or use a constant border and test for it. Do not try to infer validity from the pixel values.

**Quiz:** Why do warp kernels evaluate the inverse transform and not the forward one?
A. Because the inverse matrix has fewer coefficients, so it costs fewer FMAs
B. Because a forward scatter writes conflicting pixels and leaves destination holes, while an inverse gather writes each output exactly once
C. Because only the inverse map can be combined with interpolation
D. Because the forward map needs atomics for correctness, and atomics are unavailable in image kernels

*Answer:* B. Because a forward scatter writes conflicting pixels and leaves destination holes, while an inverse gather writes each output exactly once. The gather form gives every destination pixel exactly one owning thread: no write conflicts, no holes and coalesced stores. A forward rounding of the 16 pixels of a 4x4 rotated 30 degrees fills only 12 of its 16 output cells. The inverse matrix is the same size as the forward one, and interpolation works in either direction. So neither of the other reasons holds.

**Quiz:** A 5-tap filter on the row 10, 40, 90, 160 needs index -1 to compute output 0. Which rule returns 40 there?
A. REPLICATE
B. WRAP
C. REFLECT
D. REFLECT101

*Answer:* D. REFLECT101. REFLECT101 mirrors without repeating the edge, so index -1 maps to index 1, whose value is 40. REPLICATE clamps to index 0 and gives 10. REFLECT repeats the edge, so it also gives 10. WRAP folds to index 3, which holds 160. Only REFLECT101 reaches past the edge pixel to a real neighbour.

## Lesson 5: Texture hardware: filtering and address modes at 8-bit precision

Lessons 2 to 4 wrote the sampling math by hand. Compute a fractional coordinate, take the floor and form two weights. Then load four pixels and fold out-of-range indices with a border rule. GPUs were built for graphics, and graphics does that work billions of times a frame. So every GPU has fixed-function **texture units** that do it in hardware.

A texture is an image bound to such a unit. A **texel** is one of its pixels. A **sampler** is the set of rules (filter, address mode, coordinate style) that a fetch obeys.

Here is a tiny example. Bind the row 10, 40, 90, 160 as a 1-D texture with linear filtering, and fetch at coordinate 1.8. The hardware subtracts 0.5 and gets 1.3. So it blends texels 1 and 2 with a weight of 0.3 on the right one: 0.7 x 40 + 0.3 x 90 = 55.

$$
\mathrm{tex}(x) = (1-\alpha)\,T[i] + \alpha\,T[i+1], \qquad i = \lfloor x_B \rfloor, \quad \alpha = \mathrm{frac}(x_B), \quad x_B = x - 0.5
$$
*Linear filtering as the CUDA C++ Programming Guide defines it for a 1-D texture. 2-D uses the same rule on each axis, with weights alpha and beta over a 2x2 neighbourhood.*

Compare that rule with $x_s = (x_d + \frac12)s - \frac12$ from lesson 2. The hardware has the minus one half built in. So a resize kernel passes the center of the output pixel in source units, $(x_d + 0.5)s$. It gets half-pixel bilinear back in one instruction.

In CUDA, the binding is a **texture object**. You create it from a resource description (the memory) and a texture description. The texture description has these fields:

- `addressMode` per axis
- `filterMode` (`cudaFilterModePoint` or `cudaFilterModeLinear`)
- `readMode`
- `normalizedCoords`, which chooses coordinates in texels or in the range 0 to 1

With `cudaReadModeNormalizedFloat`, the texture returns an 8-bit texel as a float in [0, 1]. The guide notes that linear filtering "may be done only for textures that are configured to return floating-point data". A texel type must be a 1-, 2- or 4-component vector. So you must pad an RGB8 image to RGBA8 first. That is the same widening that lesson 1 recommended for memory access.

```
// Adapted from the texture example in the CUDA C++ Programming Guide. Not run here (no NVIDIA GPU).
cudaChannelFormatDesc ch = cudaCreateChannelDesc(8, 8, 8, 8, cudaChannelFormatKindUnsigned);
cudaArray_t arr;
cudaMallocArray(&arr, &ch, srcW, srcH);
cudaMemcpy2DToArray(arr, 0, 0, h_rgba, srcW * 4, srcW * 4, srcH, cudaMemcpyHostToDevice);

cudaResourceDesc res = {};  res.resType = cudaResourceTypeArray;  res.res.array.array = arr;
cudaTextureDesc td = {};
td.addressMode[0] = td.addressMode[1] = cudaAddressModeClamp;   // REPLICATE
td.filterMode = cudaFilterModeLinear;                            // hardware bilinear
td.readMode = cudaReadModeNormalizedFloat;                       // 0..255 read as 0..1
td.normalizedCoords = 0;                                         // coordinates in texels
cudaTextureObject_t tex;  cudaCreateTextureObject(&tex, &res, &td, nullptr);

__global__ void resize_tex(cudaTextureObject_t tex, float4* dst, int dw, int dh, float sx, float sy) {
    int x = blockIdx.x * blockDim.x + threadIdx.x, y = blockIdx.y * blockDim.y + threadIdx.y;
    if (x >= dw || y >= dh) return;
    dst[y * dw + x] = tex2D<float4>(tex, (x + 0.5f) * sx, (y + 0.5f) * sy);  // hardware subtracts 0.5
}
```
*A half-pixel bilinear resize through the texture unit: the kernel has no floor, no weights and no border code. We label this code as not run here. We did run the Metal version below.*

Address modes are the border rules of lesson 4, in hardware. The CUDA guide lists four:

- **clamp** (the default) clamps the coordinate into range, which is REPLICATE.
- **border** makes out-of-range fetches "return zero", which is CONSTANT with 0.
- **wrap** keeps only the fractional part, which is WRAP.
- **mirror** reflects with the edge texel repeated, which is REFLECT.

Wrap and mirror are "only supported for normalized texture coordinates". There is no REFLECT101, which is the default for most convolution libraries. So a kernel that needs REFLECT101 folds the indices itself.

[Metal's samplers](https://developer.apple.com/documentation/metal/mtlsamplerdescriptor) offer `clamp_to_edge`, `clamp_to_zero`, `clamp_to_border`, `repeat` and `mirrored_repeat`. The Metal Shading Language specification adds the same restriction from the other side. With `coord::pixel` (unnormalized coordinates), the address modes must be `clamp_to_zero`, `clamp_to_border` or `clamp_to_edge`.

**Animation: Metal address modes on the row 10, 40, 90, 160 (M5 Pro)**
1. Measured on an Apple M5 Pro: a 4-texel R8Unorm texture sampled with nearest filtering at the centers of texels -2 to 5, using normalized coordinates so every mode is allowed.
2. clamp_to_edge returned 10, 10 on the left and 160, 160 on the right: REPLICATE, as in lesson 4.
3. mirrored_repeat returned 40, 10 and 160, 90: the edge texel is repeated, so this is REFLECT, not REFLECT101. CUDA's mirror mode follows the same rule.
4. repeat returned 90, 160 and 10, 40: WRAP. clamp_to_zero returned 0 on both sides, the CONSTANT border with value 0 that CUDA calls border mode.

Now the catch, in the guide's own words: the weights $\alpha$, $\beta$, $\gamma$ "are stored in 9-bit fixed point format with 8 bits of fractional value (so 1.0 is exactly represented)". The hardware rounds a fractional offset to a multiple of 1/256 before the blend. An offset of 0.3 becomes 77/256 = 0.30078. So a blend of 10 and 40 returns 19.023 instead of 19.

Here is an example in the style of lesson 2: upscale the row from 4 to 12. Output 2 sits at offset 1/3, which becomes 85/256 = 0.33203. The texture returns 19.96, where the exact answer is 20.

The texture gather section of the guide shows that the same rounding decides which texels are used at all. At coordinate 2.49805, $x_B = 1.99805$, and "since 0.99805 is closer to 256.f/256.f than it is to 255.f/256.f, xB has the value 2".

**Predict:** Suppose every weight can be off by at most half a step of 1/256. How large can the error of a linearly filtered fetch be on an 8-bit image? How large on a 16-bit depth map, whose neighbouring texels can differ by up to 65535?

*Answer:* The weight error is at most $1/512$, and it multiplies the difference between the two texels in the blend. On 8-bit data that difference is at most 255. So the error stays under half a level, which is invisible once you round the result.

On 16-bit data the same rule allows $65535/512 \approx 128$ units. On float data, the error scales with whatever the values are. Texture filtering is precise relative to the step between neighbours, not relative to the value. That is fine for display. It is risky for depth, optical flow, coordinates or anything that you compare against a float reference.

**Animation: Weight error from rounding the fractional offset**
1. With 8 fraction bits, the documented CUDA format, the stored weight is never more than 1/512 = 0.00195 from the exact one: a saw tooth too small to see at this scale.
2. Drop to 4 bits to see the shape: the error is a saw tooth with 2 to the b teeth, reaching half a step between them. The fetch error is this times the difference between the two neighbours.
3. At 10 bits the saw tooth shrinks 4x. A float32 coordinate near 255 still has 16 fractional bits, which is why the manual kernel measured below agreed with a float64 reference to within 0.30 on values up to 10000.

The Metal Shading Language specification and Apple's sampler documentation do not state the filtering precision. So we measured it on this Mac (M5 Pro, one chip, one OS version):

1. We made a 2-texel texture that holds 0 and 1.
2. We sampled it with `filter::linear` at 1024 evenly spaced offsets between the two texel centers.

R32Float, R16Float and R8Unorm textures all returned only 257 distinct values. The float formats had a largest error of exactly 1/512, and R8Unorm had 0.53 of a level. The offset 0.2998 came back as 0.30078125, which is 77/256. These are the same 8 fractional bits that the CUDA guide documents.

We also measured the practical result. We resized a 256x256 float image with values 0 to 10000 down to 224x224. A hand-written Metal kernel matched a float64 NumPy reference to within 0.30. The same resize through `t.sample()` with a linear sampler differed by up to 20.67 (mean 4.11). Rescaled to 8-bit levels, that difference is 0.53 of a level.

**Animation: Resize 256 to 224 of 0..10000 floats: error vs float64 (M5 Pro)**
1. Both kernels compute the same half-pixel bilinear resize. The manual one rounds only in float32; the sampler quantizes every weight to 1/256, so its error scales with the jump between neighbouring values, up to about 10000 here.

So when does the texture path win? The guide lists its advantages:

- The texture cache is "optimized for 2D spatial locality". So warps whose lanes read nearby but scattered addresses do well, as in a rotation or a lens-undistortion remap. Plain loads would not coalesce there.
- "addressing calculations are performed outside the kernel by dedicated units".
- The texture unit can convert 8- and 16-bit integers to floats in [0, 1] for free.

The texture path loses in three cases. The first is when the weights must be exact (geometry, depth, flow, bit-matching a reference). The second is when the filter is wider than 2x2 (bicubic, or the antialiased windows of lesson 3). The third is REFLECT101 borders.

A middle path is `tex2Dgather`. It returns the four texels of the 2x2 footprint unblended, so the kernel can weight them in float. But the gather example above shows that the 8-bit coordinate still picks the footprint. The CV-CUDA resize kernels of lesson 2 compute their weights in float32 code.

> **warn:** A common mistake is to treat hardware bilinear as interchangeable with a float bilinear kernel. Hardware bilinear uses the same half-pixel formula, but it rounds every weight to 1/256. On 8-bit images it matches to within half a level. On float, 16-bit or large-valued data, it can differ by about 1/512 of the jump between neighbours. Test the texture path against a float reference before you use it for anything geometric.

> **key:** Texture units give you three things with no code: half-pixel bilinear, clamp, zero, wrap and mirror borders, and 8-bit to float conversion. They also give you a cache tuned for 2-D locality. The price is weights with 8 fractional bits, no REFLECT101 and no wider filters.

**Quiz:** A convolution library uses REFLECT101 borders by default. Which CUDA texture address mode reproduces it?
A. None of them: mirror repeats the edge texel (REFLECT), so REFLECT101 must be folded by hand
B. cudaAddressModeMirror, with unnormalized coordinates
C. cudaAddressModeClamp, because the edge is repeated once
D. cudaAddressModeWrap, because it also reaches past the edge into real pixels

*Answer:* A. None of them: mirror repeats the edge texel (REFLECT), so REFLECT101 must be folded by hand. Mirror maps a coordinate to frac(x) or 1 - frac(x), which repeats the edge texel. On the M5 Pro, Metal's mirrored_repeat returned 40, 10 to the left of the row, which is REFLECT. REFLECT101 gives 90, 40 there. Clamp is REPLICATE and wrap is WRAP. Wrap and mirror also require normalized coordinates.

**Quiz:** You resize a float32 depth map in millimetres with tex2D and cudaFilterModeLinear. A test against a float reference shows errors of tens of millimetres at object edges, but almost none on flat surfaces. Why?
A. Texture fetches return half precision
B. The address mode is clamp, so edges are replicated
C. Each blend weight is stored with 8 fractional bits, so the error is up to about 1/512 of the jump between neighbouring texels, which is large only at depth edges
D. The texture cache evicts edge texels first

*Answer:* C. Each blend weight is stored with 8 fractional bits, so the error is up to about 1/512 of the jump between neighbouring texels, which is large only at depth edges. The CUDA guide stores alpha and beta in 9-bit fixed point with 8 fractional bits. The weight error is at most 1/512, and it multiplies the difference between the two texels in the blend. That product is near zero on flat regions. Across a jump of several metres, it is tens of millimetres. A manual kernel, or tex2Dgather with float weights, fixes the error.

## Lesson 6: Color conversion: a 3x3 matrix per pixel, with the right coefficients

Color conversion is the simplest operator in the set. It is also the easiest one to get subtly wrong. Each output pixel depends only on the same input pixel. So the kernel is a 3x3 matrix times a 3-vector: nine multiply-adds, no neighbours, no interpolation, no borders.

All the content is in the coefficients, and they come from broadcast standards. ITU-R is the radiocommunication sector of the International Telecommunication Union. BT marks its recommendations for broadcast television. **Luma** is a pixel's single brightness value. Luma is a weighted sum of red, green and blue. Green has the largest weight because the eye is most sensitive to green.

$E'_R$, $E'_G$ and $E'_B$ are the standards' symbols for the red, green and blue signals. The standards scale each signal to run from 0 to 1. The prime marks a **gamma pre-corrected** signal: the light level $L$ has already gone through a nonlinear curve. BT.709 specifies $V = 1.099L^{0.45} - 0.099$ above $L = 0.018$. So stored code values are not proportional to physical light.

ITU-R BT.601 defines the luma signal as $E'_Y = 0.299 E'_R + 0.587 E'_G + 0.114 E'_B$. BT.601 builds luma from what it calls the "gamma pre-corrected" primary signals. ITU-R BT.709, the HD standard, defines luma as $E'_Y = 0.2126 E'_R + 0.7152 E'_G + 0.0722 E'_B$. The operation is the same, but the weights differ, because the two standards assume different display primaries. The primaries are the exact red, green and blue that a display emits. Each luma weight is how much that primary contributes to the brightness of white.

Ordinary 8-bit RGB is already gamma encoded, whether it comes from a JPEG, a PNG or a video decoder. So the 3x3 matrix applies to the stored values directly, with no conversion first.

> **warn:** Gamma-encoded values are not light. Average a black and a white pixel, and you get code 127.5. Average their light and re-encode with the sRGB curve, and you get about 188.
> 
> On the M5 Pro, a linear sample sat halfway between black and white texels. From an `rgba8Unorm` texture, the sample returned 0.5. From `rgba8Unorm_srgb`, the sample returned 0.5001 (188 re-encoded), because Metal converts that format to linear before filtering. Resizing or blurring encoded values darkens high-contrast edges.

**YUV** splits a pixel into Y, its luma, and two color-difference signals. U comes from blue minus luma, and V comes from red minus luma. The letters are names, not abbreviations. Separate brightness and color signals are what let color television stay compatible with black-and-white sets. They also let codecs store color at lower resolution than brightness.

**BGR** is RGB with the bytes in blue, green, red order. BGR is the default in OpenCV, the open-source vision library whose conversion code CV-CUDA adapts. The 0.299, 0.587, 0.114 weights date back to the 1953 color television standard of the NTSC, the National Television System Committee.

**Animation: The RGB to YUV matrix CV-CUDA applies**
1. The matrix a BGR to YUV conversion applies per pixel. Row Y is the BT.601 luma row; the U and V rows are the color differences (B - Y) and (R - Y) rescaled, which is why their entries sum to zero.
2. The luma row alone. CV-CUDA's source names it "the standard (NTSC and ITU Rec.601) RGB to luma conversion coefficients", and its float constants R2YF, G2YF, B2YF are 0.299, 0.587, 0.114 exactly.
3. Swap in BT.709: green's luma weight goes from 0.587 to 0.7152 and blue's drops from 0.114 to 0.0722. U and V are built from B - Y and R - Y, so their rows change too. A conversion with the wrong rows is wrong everywhere, not just on saturated colors.

Take one pixel: R = 120, G = 200, B = 60. Under BT.601 the luma is $0.299(120) + 0.587(200) + 0.114(60) = 160.12$, which rounds to 160. Under BT.709 the luma is $0.2126(120) + 0.7152(200) + 0.0722(60) = 172.88$, which rounds to 173. That is a 13-level difference out of 255 on an ordinary pixel. The difference is visible, and it is systematic across the whole image.

For 8-bit data, the kernels avoid floating point entirely. CV-CUDA stores the luma row as 14-bit fixed point. That means CV-CUDA keeps each weight as an integer count of units of 1/16384, which is 2 to the 14: `R2Y = 4899`, `G2Y = 9617`, `B2Y = 1868`. The code also has a `static_assert(R2Y + G2Y + B2Y == (1 << yuv_shift), "BT.601 luma row must be normalized")`.

Each integer is the weight times 16384, rounded:

- 0.299 gives 4898.8, so 4899.
- 0.587 gives 9617.4, so 9617.
- 0.114 gives 1867.8, so 1868.

The three integers sum to exactly 16384, so the matrix cannot drift the overall brightness. The rounding divide is a shift.

**Animation: The fixed-point luma path, one pixel**
1. The three coefficients are the BT.601 weights scaled by 2 to the 14 and rounded to integers. Their sum is 16384 exactly, which a compile-time assertion checks.
2. Our pixel enters: 4899 x 120 + 9617 x 200 + 1868 x 60. Three integer multiply-adds, all in 32-bit registers, no conversion to float.
3. The descale adds half of the divisor (8192) and shifts right by 14, which is round-to-nearest on a positive value: (2623360 + 8192) >> 14 = 160.
4. Had the kernel used the BT.709 row instead, the same pixel would leave as 173. The arithmetic is exact either way: the only question that matters is which standard the data came from.

**Animation: Luma of four pixels under BT.601 and BT.709**
1. BT.601 luma for four 8-bit RGB pixels. Nothing about the numbers hints that a convention was chosen.
2. The same four pixels under BT.709: 173, 182, 145, 178. Pure green moves by 32 levels because its weight changed most, while the sky pixel barely moves. A mismatch is invisible on some content and glaring on other content.

**YCbCr** is the digital form of the same idea. Cb and Cr are the blue and red color differences, scaled and offset to fit 8-bit integers. **Studio range** is the 8-bit coding that broadcast video uses. In studio range, luma runs from 16 to 235 rather than 0 to 255, which leaves room for overshoot. The 219 below is 235 minus 16. Chroma (the color-difference values) spans 16 to 240, which gives the 224 below.

In the U and V formulas, delta is the offset, 128 for 8-bit data. Delta moves a signed color difference into the unsigned range.

> **warn:** YUV and YCbCr are not the same thing, even when the luma row is identical. CV-CUDA's OpenCV-derived code forms $U = (B - Y)\,0.492 + \delta$ and $V = (R - Y)\,0.877 + \delta$, the analog YUV scaling.
> 
> BT.601 instead renormalizes by 1.402 and 1.772. Then BT.601 quantizes to studio range: $Y' = \mathrm{int}(219 E'_Y + 16)$ and $C_B = \mathrm{int}(224 E'_{C_B} + 128)$. Our pixel is U = 78.7 in one convention, and Cb = 78 in the other by another route. Check which one a decoder gives you.

Is this operator worth tuning? Count its arithmetic against its traffic. Each pixel needs nine FMAs (fused multiply-adds), reads 3 bytes and writes 3 bytes. **Arithmetic intensity** is the number of floating-point operations (FLOPs) that a kernel does per byte it moves. The usual convention counts each fused multiply-add as 2 FLOPs. So this kernel does 18 FLOPs per 6 bytes, an arithmetic intensity of 3 FLOP per byte.

The V100 is NVIDIA's Volta-generation data center GPU, and the best practices guide uses it as its worked example. Its peak bandwidth is 898 GB/s. Even at full bandwidth, the kernel needs 898 times 3, about 2.7 TFLOP/s. That rate is a small fraction of what the hardware can do. Color conversion is bandwidth bound with a very large margin.

Those numbers set the budget. A 1920x1080 RGB8 conversion moves 12.44 MB in and out: 1920 times 1080 times 3 bytes each way. The guide measures 790 GB/s for a well-aligned copy on the same device. At that rate, the floor is 15.7 microseconds. If your conversion takes 60 microseconds, the matrix is not the problem: the access pattern is, which is lesson one again.

**Quiz:** Why does CV-CUDA assert that its three integer luma coefficients sum to exactly 16384?
A. Because 16384 is the largest value that fits in the accumulator
B. So that shared memory can hold the coefficients as 16-bit integers
C. Because a row that sums to 2 to the 14 maps white to white after the 14-bit shift, so overall brightness cannot change
D. Because BT.601 requires exactly 14 fractional bits

*Answer:* C. Because a row that sums to 2 to the 14 maps white to white after the 14-bit shift, so overall brightness cannot change. In the standard, the weights of a luma row sum to 1. Scale them by 2 to the 14 and round each one independently, and they might sum to 16383 or 16385. Every pixel would then come out slightly dark or slightly bright after the shift. The assertion pins the rounding, so R = G = B = 255 gives exactly 255. The shift count is an implementation choice; BT.601 does not specify it.

**Quiz:** A grayscale conversion of HD footage uses the 0.299, 0.587, 0.114 row. What is the effect?
A. Any non-neutral pixel gets a biased luma: 13 levels for a mid green-ish pixel and up to about 32 levels for saturated green
B. No effect, since luma rows differ only by a scale factor
C. Only saturated reds change, because red's coefficient differs the most
D. The image becomes brighter overall by a constant offset that you can subtract

*Answer:* A. Any non-neutral pixel gets a biased luma: 13 levels for a mid green-ish pixel and up to about 32 levels for saturated green. The rows are not proportional: green goes from 0.587 to 0.7152 and blue from 0.114 to 0.0722. The error depends on the pixel's hue. So the error is not a constant offset, and it does not stay in one channel. For our four sample pixels, the gap ranges from 1 to 32 levels. Green is worst because its weight moved most.

## Lesson 7: Video frames: NV12, chroma subsampling and the decode-to-tensor path

Lesson 6 converted packed RGB. Frames from a GPU decoder are not RGB. NVIDIA's NVDEC video decoder writes surfaces in formats such as `cudaVideoSurfaceFormat_NV12`. The nvJPEG library can return `NVJPEG_OUTPUT_NV12`. Its documentation describes that format as "separate Y and interleaved UV", and says that it "Requires chroma subsampling 4:2:0".

**Chroma subsampling** stores color at lower resolution than brightness, and the eye tolerates that well. In **4:2:0** there is one Cb and one Cr sample for every 2x2 block of luma samples. **NV12** is one way to lay out 4:2:0 data. The full-resolution Y plane comes first. Then comes a half-height plane in which each row holds U, V, U, V pairs, one pair per 2x2 block.

Two related layouts:

- NV21 swaps U and V within a pair.
- I420 keeps U and V in two separate planes.

**Animation: A 4x4 NV12 frame in memory, row by row**
1. The layout drawn in a comment in CV-CUDA's color conversion source: 4 rows of full-resolution luma, then 2 rows of interleaved chroma pairs as wide in bytes as a luma row. Only the first UV row, row 4, is drawn here.
2. One 2x2 block of luma, pixels (0,0), (1,0), (0,1), (1,1), shares a single U, V pair: U00 and V00 at the start of the first UV row.
3. Pixel x = 3, y = 1 reads Y13 from row 1, then chroma from row H + y/2 = 4 at columns x with its low bit cleared, 2 and 3: U02 and V02. That is the whole addressing rule.
4. Luma rows 2 and 3 take their chroma from the next UV row, row 5 (U20 V20 U22 V22, not drawn). Four luma bytes plus one U, V pair per 4 pixels: 1.5 bytes per pixel, half of RGB8.

```
// CV-CUDA, OpCvtColor.cu, load_yuv420<IsSemiPlanar = true>: one pixel of an NV12 (or NV21) frame
const int uv_y = size.y + y / 2;   // The interleaved U-V semi-plane is 1/2 the height of the Y data.
const int uv_x = (x & ~1);         // Convert x to even # (set lowest bit to 0).

Y = *src.ptr(batch_idx, y, x);                    // Y (luma) is at full resolution.
U = *src.ptr(batch_idx, uv_y, uv_x + uidx);       // uidx = 0 for NV12, 1 for NV21
V = *src.ptr(batch_idx, uv_y, uv_x + (uidx ^ 1));
```
*The frame is one tensor of height 1.5 H, so the chroma rows start at row H. Every pixel of a 2x2 block reads the same pair. CV-CUDA's NV12 path takes the nearest chroma sample and does not interpolate.*

Put sizes on a real frame. A 1920x1080 NV12 frame has a Y plane of 1920 x 1080 = 2,073,600 bytes. Its UV plane has 960 x 540 pairs = 1,036,800 bytes. That is 3,110,400 bytes in all: 1.5 bytes per pixel, against 6,220,800 for RGB8.

With row padding, the decoder reports a pitch $p$, and the frame occupies $p \times (1080 + 540)$ bytes. NVDEC's own sample code computes that size as `nPitch * (nheight + (nheight + 1) / 2)` for a 4:2:0 frame before copying it.

Converting a pixel to RGB takes four steps:

1. Fetch its chroma: the nearest pair, as above, or a value interpolated from neighbouring pairs.
2. Undo the range coding.
3. Apply the inverse matrix of the right standard.
4. Clamp to 0 to 255.

Lesson 6 met **studio** (limited) range: luma 16 to 235, chroma 16 to 240. **Full** range uses 0 to 255 for both.

$$
E'_Y = \tfrac{Y - 16}{219},\; P_B = \tfrac{C_B - 128}{224},\; P_R = \tfrac{C_R - 128}{224};\quad R' = E'_Y + 2(1-K_R)P_R,\; B' = E'_Y + 2(1-K_B)P_B,\; G' = \tfrac{E'_Y - K_R R' - K_B B'}{K_G}
$$
*Limited-range YCbCr to gamma-encoded RGB in [0, 1]. The formula inverts the BT.601 and BT.709 construction. K_R and K_B are the luma weights of red and blue: 0.299 and 0.114, or 0.2126 and 0.0722. K_G = 1 - K_R - K_B.*

Multiply through by 255, and the BT.601 constants come out as $R = 1.164(Y-16) + 1.596(C_R-128)$, $G = 1.164(Y-16) - 0.813(C_R-128) - 0.392(C_B-128)$, $B = 1.164(Y-16) + 2.017(C_B-128)$. Here 1.164 is 255/219, and 1.596 is $2(1-0.299) \times 255/224$. These are the numbers in NPP's documentation of `YCbCrToRGB`.

CV-CUDA stores nearly the same values as 20-bit fixed point integers: 1220542 / 2 to the 20 is 1.16400. But its OpenCV-derived constants for Cb decode to 0.391 and 2.018. BT.709 changes every chroma coefficient: 1.793, 0.533, 0.213 and 2.112.

**Animation: Limited-range YCbCr to RGB matrices**
1. BT.601: the matrix NPP documents for YCbCrToRGB; CV-CUDA and OpenCV apply it to NV12 to within 0.001 (0.391 and 2.018 for Cb). Luma scales by 255/219 for every channel; red takes only Cr, blue only Cb, green subtracts some of both.
2. BT.709, the HD standard: same structure, but Cr's pull on red rises from 1.596 to 1.793 and Cb's pull on green falls from 0.392 to 0.213. Decoding HD video with the BT.601 matrix shifts every saturated color.

**Animation: One BT.709 pixel: the original and three decodes**
1. The original pixel (120, 200, 60) encoded with BT.709 limited range becomes Y, Cb, Cr = 164, 75, 99 (script, rounded to 8 bits).
2. Decoded with the matching BT.709 limited-range inverse: (120, 199, 60), off by one level from 8-bit rounding.
3. Decoded with the BT.601 limited matrix, CV-CUDA's and OpenCV's NV12 default: (126, 217, 65). Green is 17 levels too bright, the wrong-standard error from lesson 6 in reverse.
4. Decoded with the right matrix but as full range: (118, 188, 66). Treating 16 to 235 as 0 to 255 lifts blacks and dims whites, so the image looks flat and washed out.

Subsampling has its own artifact at color edges. Take a 2x2 block whose left column is red (200, 30, 30) and whose right column is white (235, 235, 235). Each pixel keeps its own luma: 73 and 218 in BT.709 limited range.

But the block has only one chroma pair. The average of the four pixels' pairs is Cb, Cr = 120, 166. With that shared pair, the decoder turns the red into (134, 48, 49) and the white into (255, 217, 218), a pink fringe.

We simplified this example. Real encoders low-pass filter chroma before subsampling, and decoders may interpolate chroma back. That spreads the error more smoothly. But no decoder can bring back color detail finer than 2 pixels.

An interpolating decoder must also know where the shared sample sits. FFmpeg's [AVChromaLocation](https://github.com/FFmpeg/FFmpeg/blob/master/libavutil/pixfmt.h) lists left (the H.264 default for 4:2:0) and center (JPEG 4:2:0). The two positions are half a luma pixel apart.

Now assemble the path that a vision model needs:

1. Decode.
2. Convert NV12 to RGB.
3. Resize.
4. Cast to float.
5. Normalize each channel as $(x/255 - \text{mean})/\text{std}$.
6. Transpose HWC to CHW.

Suppose you write these as five kernels after the decoder, for a 1920x1080 frame resized to 224x224 float32. The traffic is:

- Convert reads 3.11 MB and writes 6.22 MB of RGB8.
- Resize reads 6.22 MB (an antialiased shrink reads every pixel) and writes 0.15 MB.
- Cast, normalize and transpose each read and write at most 0.60 MB.

The total is 18.86 MB.

One fused kernel gives each thread one output element. The thread computes its source window and reads Y and UV for each tap. It converts each tap to RGB, blends the taps, normalizes, and writes straight into its channel plane. The kernel reads the 3.11 MB of NV12 once and writes 0.60 MB. That is 3.71 MB, 5.1x less traffic, and one launch instead of five.

The price is recomputation. Overlapping windows convert the same NV12 pixels again. Also, the "read once" figure assumes that the overlap hits in cache. Fusion theory belongs to the kernel fusion course, and the transpose belongs to the GPU memory hierarchy course.

**Animation: Bytes moved per 1080p frame to a 224x224 float tensor (MB)**
1. Five separate kernels, reads plus writes each. The color conversion and the resize dominate because they touch full-resolution RGB8, which only exists as an intermediate.
2. Fused into one kernel the intermediates never reach memory: 3.11 MB of NV12 in and 0.60 MB of CHW float out, 3.71 MB in total, shown in the last bar.

Libraries ship these paths ready made. NVIDIA's DALI data-loading library documents `crop_mirror_normalize` as an operator that "Performs fused cropping, normalization, format conversion (NHWC to NCHW) if desired, and type casting". The operator computes `output = scale * (input - mean) / std + shift`. DALI's image decoder notes that "For JPEG, a dedicated HW decoder will be used when available".

NPP has one NV12 to RGB function per convention. Its documentation says explicitly that the names encode the range: "HDTV conversion assumes full color range of 0 - 255, use CSC version for limited range color."

```
// NPP signatures from the color conversion documentation. Not run here (no NVIDIA GPU).
// pSrc[0] = Y plane, pSrc[1] = interleaved UV plane, one step (pitch) for both.
NppStatus nppiNV12ToRGB_8u_P2C3R_Ctx(const Npp8u* const pSrc[2], int rSrcStep,
    Npp8u* pDst, int nDstStep, NppiSize oSizeROI, NppStreamContext nppStreamCtx);
NppStatus nppiNV12ToRGB_709CSC_8u_P2C3R_Ctx(...);   // BT.709, limited range (16-235)
NppStatus nppiNV12ToRGB_709HDTV_8u_P2C3R_Ctx(...);  // BT.709, full range (0-255)

// Typical use on a mapped NVDEC surface of height H and pitch p:
const Npp8u* planes[2] = { devPtr, devPtr + (size_t)p * H };
nppiNV12ToRGB_709CSC_8u_P2C3R_Ctx(planes, p, d_rgb, 3 * W, NppiSize{W, H}, ctx);
```
*Three functions give three different answers for the same bytes. The bytes do not say which convention produced them. The choice has to come from the video's metadata or the producer's documentation, and your code must pass it through.*

> **warn:** A frame that looks slightly washed out, or has crushed blacks, is the sign of a range mismatch, not a matrix mismatch. Limited-range data decoded as full range (or the reverse) scales and offsets every channel. Check both the standard (601 or 709) and the range before you blame the model.

> **key:** Decoders give you NV12: a full Y plane plus a half-height plane of UV pairs, 1.5 bytes per pixel. To get RGB right, you need the chroma fetch rule, the range and the matrix. To get RGB fast, do conversion, resize, normalize and the CHW transpose in one kernel that reads NV12 once.

**Quiz:** How many bytes does a 1280x720 NV12 frame occupy with no row padding?
A. 921,600
B. 2,764,800
C. 1,843,200
D. 1,382,400

*Answer:* D. 1,382,400. Y is 1280 x 720 = 921,600 bytes. The UV plane is 640 x 360 pairs = 460,800 bytes. So the total is 1,382,400, 1.5 bytes per pixel. 921,600 is the luma plane alone. 1,843,200 would be 2 bytes per pixel (4:2:2), and 2,764,800 is RGB8.

**Quiz:** In an NV12 frame of height H, which bytes hold the chroma for pixel x = 5, y = 3?
A. Row H + 3, columns 5 and 6
B. Row H + 1, columns 4 (U) and 5 (V)
C. Row H / 2 + 3, column 5
D. Row H + 1, columns 2 (U) and 3 (V)

*Answer:* B. Row H + 1, columns 4 (U) and 5 (V). The UV rows start at row H, and each UV row covers two luma rows. So the row is H + 3/2 = H + 1 in integer division. Each pair covers two luma columns and sits at the even column, x with its low bit cleared: 4 for U and 5 for V. Columns 2 and 3 (x divided by 2) would be right for a pair index, not for a byte offset.

**Quiz:** A pipeline runs convert, resize, cast, normalize and transpose as five kernels on 1080p frames, and it is memory bound. What does fusing them into one kernel mainly buy?
A. Fewer arithmetic operations per pixel
B. Better interpolation quality
C. About 5x less memory traffic, because no kernel writes or reads the full-resolution RGB8 intermediate, plus four fewer launches
D. Nothing, because the GPU caches the intermediates between kernels

*Answer:* C. About 5x less memory traffic, because no kernel writes or reads the full-resolution RGB8 intermediate, plus four fewer launches. Fusion removes round trips through memory. By this lesson's count, five kernels move 18.86 MB per frame, and the fused kernel moves 3.71 MB. Arithmetic rises if anything: the fused kernel converts every tap it reads, and an antialiased shrink reads hundreds per output. A memory-bound kernel can afford that. Usually, a 6.22 MB RGB8 intermediate does not survive in cache between kernels. Interpolation quality depends on the filter, not on fusion.

## Lesson 8: Convolution: separable passes and the shared-memory halo

Blur, sharpen and gradient filters are neighbourhood operators: an output pixel is a weighted sum of a window of input pixels. A $k \times k$ window means $k^2$ multiply-adds per output pixel. A naive kernel also issues $k^2$ global loads per output pixel. **Global memory** is the GPU's main memory, the DRAM outside the chip. At $k = 9$ that is 81 loads, where the data only needs one read. The loads are the expensive part.

Two independent savings are available. The first is **separability**. Here a filter kernel means the grid of filter weights, not a GPU program. Many useful filter kernels are an outer product of two 1-D kernels. So you can do the 2-D sum as a row pass followed by a column pass.

The Gaussian is the standard example, and CV-CUDA's coefficient generator shows the separable form directly. The generator computes each tap as $\exp(-(x^2/2\sigma_x^2 + y^2/2\sigma_y^2))/(2\pi\sigma_x\sigma_y)$. That expression factors into a function of $x$ times a function of $y$. Here $\sigma_x$ and $\sigma_y$ are standard deviations that set how far the blur reaches on each axis. The factoring works because the exponential of a sum is the product of the exponentials.

$$
\sum_{i=-r}^{r}\sum_{j=-r}^{r} g_i\,h_j\,I[y+i,x+j] \;=\; \sum_{i=-r}^{r} g_i \left( \sum_{j=-r}^{r} h_j\, I[y+i,x+j] \right)
$$
*Separability. In words: weight image I by g down and h across, over radius r, so k equals 2r plus 1. That sum equals a column pass with g over row passes with h. The left side costs k squared multiply-adds per pixel. The right side costs 2k, once you reuse the inner sums across rows.*

The arithmetic saving grows with the window:

- At $k = 5$, 25 taps become 10 (2.5x).
- At $k = 9$, 81 taps become 18 (4.5x).
- At $k = 17$, 289 taps become 34 (8.5x).

But two passes also mean writing and re-reading a full intermediate image. So for a bandwidth-bound 8-bit filter, a single tiled 2-D pass can still win. Separability always wins in flops. It wins in time only when the kernel is large enough, or the data type wide enough, that flops matter.

The second saving is **tiling**. Shared memory is the fast on-chip memory that all threads of a block share. Tiling works in three steps:

1. Load each input pixel from global memory into shared memory once.
2. Synchronize the threads of the block.
3. Let every thread in the block read its window out of shared memory.

Tiling has a cost. A block that computes a $W \times H$ tile of outputs must load a $(W + k - 1) \times (H + k - 1)$ tile of inputs. The extra ring is the **halo**. A window of radius r reaches r pixels past the output on each side. So k equals 2r plus 1, and the tile grows by 2r, which is k minus 1, in each dimension. For example, a 9x9 filter has radius 4, and a 17-tap filter has radius 8.

**Animation: Staging a row-pass tile: 8 groups of outputs, 2 of halo**
1. The CUDA separable convolution sample uses a 16 x 4 block where each thread produces 8 outputs, so one block owns 128 output columns, shown here as 8 groups of 16. The filter radius is 8, so one extra group on each side covers the window.
2. First the main data: each thread loads its 8 columns straight from global memory, 16 consecutive columns per group, so each warp, two rows of a 16-wide block, reads two fully used 64-byte segments.
3. Then the left halo. The sample guards it with a predicate instead of a branch, `(baseX >= -i * ROWS_BLOCKDIM_X) ? d_Src[...] : 0`, so out-of-image columns become zeros without diverging the warp.
4. Then the right halo, the same way. The block has now loaded 160 columns to produce 128, which is 1.25 loads per output instead of the 17 an untiled 17-tap filter would issue: 13.6x fewer global loads.
5. A barrier, then every thread reads its 17 taps out of shared memory. The whole staged tile is 4 rows x 160 columns of float = 2560 bytes, well inside the shared-memory budget, and the halo is the only redundancy left.

```
// CV-CUDA, FilterCommon.cuh: tile geometry for the 2-D tiled filter
const int tileW = outputW + kernelSize.x - 1;   // outputW = blockDim.x * Outputs
const int tileH = blockDim.y + kernelSize.y - 1;

inline size_t TiledSharedBytes(int outputs, dim3 block, int2 kernelSize, size_t elemSize)
{
    const size_t kernelBytes = kernelSize.x * kernelSize.y * sizeof(float);
    const size_t tileElems   = (block.x * outputs + kernelSize.x - 1)
                             * (block.y + kernelSize.y - 1);
    return RoundUpPowerOfTwo(tileElems * elemSize, sizeof(float)) + kernelBytes;
}

constexpr size_t kMaxSharedBytes = 48 * 1024;  // past this, fall back to the untiled kernel
```
*Conv2D uses a 16x16 block and, for byte-sized pixels, 8 outputs per thread. The kernel stages the filter coefficients next to the pixels, so the window comes from shared memory too.*

**Predict:** Take a 16x16 block and a 9x9 kernel. Compare one output per thread with eight outputs per thread. How many input loads per output does the halo cost in each case?

*Answer:* One output per thread: the block owns a 16x16 tile. The block must load 24x24 = 576 inputs for 256 outputs, which is **2.25 loads per output**.

Eight outputs per thread: the block owns 128x16. The block loads 136x24 = 3264 inputs for 2048 outputs, which is **1.59 loads per output**.

The halo is a perimeter, so a wider tile amortizes it. That is why CV-CUDA sets `kOutputs` to 8 for byte-sized pixel types. The reason is not occupancy. The reason is to make the perimeter small relative to the area. At 5x5, the same two configurations give 1.56 and 1.29 loads per output.

**Animation: Global loads per output pixel**
1. Untiled: every output re-reads its whole window from global memory. 25, 81 and 17 loads per output pixel, most of them hitting data a neighbouring thread also wants.
2. Tiled, with the production block shapes: 1.29, 1.59 and 1.25 loads per output. All that is left is the halo. In loads that is 19x, 51x and 14x less global traffic, and the 9x9 RGBA8 tile is 13380 bytes, 27 percent of the 48 KB CV-CUDA budgets.

Not every filter needs a window of loads per pixel. A **box filter** is the plain mean over a $k \times k$ window. You can compute a box filter at a cost that does not depend on $k$, with an **integral image**, also called a summed-area table. $S(X, Y)$ is the sum of all pixels above and to the left of $(X, Y)$. You build the table once, with a running sum along the rows and then along the columns.

OpenCV's documentation for `integral` gives the rule: the sum over any rectangle is four lookups. The documentation notes that the table "makes possible to do a fast blurring or fast block correlation with a variable window size".

$$
\sum_{x_1 \le x < x_2,\; y_1 \le y < y_2} I(x, y) = S(x_2, y_2) - S(x_1, y_2) - S(x_2, y_1) + S(x_1, y_1)
$$
*In words: take the big rectangle up to the bottom-right corner. Subtract the strip to the left and the strip above. Then add back the top-left corner, which you subtracted twice.*

At $k = 31$, a direct box blur costs 961 taps per pixel, and a separable one costs 62. The integral image costs 4 lookups and 3 additions, whatever $k$ is. The lab in lesson 10 checks a 31x31 integral-image box against `cv2.blur`, and the two match exactly.

Two costs come with the integral image. First, the table needs wide integers: a 1080p 8-bit image sums to as much as 529 million, so 32 bits. Second, building the table is a prefix scan (a running sum computed in parallel). A prefix scan is a different parallel pattern from a stencil, where each output reads a fixed window of inputs.

For very large general kernels, the other route is the FFT, where convolution becomes a pointwise product of spectra. The signal processing basics course derives that result. The convolution layers inside CNNs are a different problem: many channels and filters at once. cuDNN treats those layers as matrix multiplication. Its [implicit GEMM algorithm](https://docs.nvidia.com/deeplearning/cudnn/backend/latest/api/cudnn-ops-library.html) "expresses the convolution as a matrix product without actually explicitly forming the matrix". The GPU memory hierarchy course covers where small filter weights live: in shared memory as here, or in constant memory.

> **key:** Tiling turns $k^2$ loads per output into roughly 1 plus halo. The halo shrinks as the tile gets wider. Separability turns $k^2$ multiply-adds into $2k$, but it adds a full intermediate write and read. Large windows want both. Small windows on byte data often want tiling alone.

**Quiz:** A 16x16 block computing one output per thread stages a tile for a 9x9 filter. How large is the tile, and how much of it is halo?
A. 16x16 = 256 elements, no halo, because shared memory uses per-thread indexing
B. 25x25 = 625 elements, of which 369 are halo
C. 24x24 = 576 elements, of which 320 are halo: 2.25 loads per output
D. 32x32 = 1024 elements, rounded up to the warp size

*Answer:* C. 24x24 = 576 elements, of which 320 are halo: 2.25 loads per output. The tile is (16 + 9 - 1) square = 24x24 = 576 elements for 256 outputs. So 320 elements are halo, and the block makes 2.25 loads per output. Each dimension grows by k - 1 = 8, not k, because a radius-4 window needs 4 extra on each side.

**Quiz:** Your 9x9 Gaussian on 8-bit images is already tiled at 1.59 loads per output, and it measures close to the bandwidth limit. You rewrite it as two separable passes. What should you expect?
A. A 4.5x speedup, matching the reduction from 81 taps to 18
B. No change, because separability only affects arithmetic and arithmetic is free on a GPU
C. Possibly slower: the arithmetic drops 4.5x but the two passes add a full intermediate write and read to a kernel that was already bandwidth bound
D. A 2x speedup, one for each pass

*Answer:* C. Possibly slower: the arithmetic drops 4.5x but the two passes add a full intermediate write and read to a kernel that was already bandwidth bound. A bandwidth-bound kernel runs at the pace of its bytes, not its flops. The single tiled pass moves about 1.59 reads plus 1 write per pixel. Two separable passes move roughly 1.06 reads plus 1 write, twice, which is more total traffic. Separability pays when the window is large, or when the element type is wide enough that the arithmetic matters. It also pays when the intermediate can stay on chip.

**Quiz:** A tracker needs a 51x51 box mean around every pixel of each frame. With an integral image built once per frame, what does each output pixel cost?
A. 2601 loads, one per window pixel
B. 102 loads, as a separable row pass then column pass
C. 51 loads, one running sum per row
D. 4 lookups and 3 additions, whatever the window size

*Answer:* D. 4 lookups and 3 additions, whatever the window size. The sum over any axis-aligned rectangle is S(x2, y2) - S(x1, y2) - S(x2, y1) + S(x1, y1). That is four lookups, independent of k. 2601 is the direct 2-D window, and 102 is the separable version. The price is building the table, a prefix scan over the frame, and storing it in 32-bit integers.

## Lesson 9: Batching: why 32 launches lose to one

Everything so far assumed one big image. Real vision pipelines run many small ones: 32 crops at 224x224, a batch of detections to classify, a video's worth of thumbnails. At that size, the operator stops being a bandwidth problem and becomes a launch problem.

Put numbers on the problem. A resize of a 256x256 RGB8 image down to 224x224 reads 196608 bytes (256 times 256 times 3). The resize writes 150528 bytes (224 times 224 times 3), so the traffic is 347 kB. The best practices guide measures 790 GB/s for an aligned copy on a V100. At that rate, the kernel's memory work takes about **0.44 microseconds**.

Now compare that time with the cost of a launch. NVIDIA's post introducing CUDA Graphs gives the numbers. CUDA Graphs is a CUDA feature that records a sequence of launches once and replays the sequence as one unit. The post measures a short kernel on the same class of device:

- Execution takes 2.9 microseconds.
- Each kernel takes 9.6 microseconds when the host synchronizes after each launch. The CPU waits for the GPU to finish before it submits the next launch.
- Each kernel takes 3.8 microseconds when the launches can pipeline: the CPU queues the next launch while the GPU runs.

The exposed overhead is the per-kernel time minus the execution time. Pipelined, that is 3.8 minus 2.9, roughly 0.9 microseconds. If you synchronize, that is 9.6 minus 2.9, which is 6.7 microseconds.

> **key:** The per-image resize kernel does 0.44 microseconds of memory work and carries 0.9 to 6.7 microseconds of launch overhead. For most of the wall clock, the GPU is idle or draining, and no kernel tuning can recover that time. The fix is one launch that covers the whole batch. When you cannot merge the launches, the other fix is to record them once as a CUDA Graph and replay it. The CPU and GPU co-scheduling course covers CUDA Graphs.

**Animation: Four images: four launches versus one**
1. One image, one launch. The host spends time submitting the work, then the kernel runs for 0.44 microseconds. Most of the elapsed time is not the kernel. Simplified model: 0.44 us is a bandwidth floor, and the overheads come from a different kernel.
2. Four images as four launches, pipelined so the host runs ahead. The GPU still gets only 0.44 microseconds of work per 1.34 microseconds of wall clock: the gaps are the launch cost showing through.
3. Synchronize after each launch and the overhead is fully exposed: 6.7 microseconds per image instead of 0.9, so two images take 14.3 microseconds and four would take about 29. Avoid per-image synchronization above all else.
4. One launch whose grid covers all four images: the overhead is paid once and the GPU runs 1.76 microseconds of back-to-back work. Same bytes, same arithmetic, half the time, and the saving grows with the batch.

The batched kernel is the same kernel with one more grid dimension. CV-CUDA's var-shape resize launches `dim3 linGrid(DivUp(outMaxSize.w, blockSize.x * BILINEAR_NIX), DivUp(outMaxSize.h, blockSize.y), in.numImages())`. The x and y dimensions tile the largest output in the batch, and **z is the image index**. Each thread reads its own image's width, height and base pointer from a device-side array of per-image descriptors. So nothing about the batch needs to be uniform.

Conv2D has the same shape: its grid is `DivUp(maxSize.w, ...) x DivUp(maxSize.h, ...) x numImages()`. Once the whole batch is one launch, the batch spreads the overhead across every image in it.

As a model, N per-image launches cost N times (the kernel time plus the overhead). One batched launch costs N times the kernel time plus one overhead. Take 32 images at 0.9 microseconds of overhead. Per-image launches cost 32 times 1.34, which is 42.9 microseconds. The batched launch costs 32 times 0.44 plus 0.9, which is 15.0.

**Animation: Total time for N small resizes**
1. At the pipelined overhead of 0.9 microseconds, per-image launches cost 42.9 microseconds for 32 images while one batched launch costs 15.0: a 2.9x gap that is pure overhead, since both do identical work.
2. Synchronizing after each image pushes the overhead to 6.7 microseconds and the per-image curve to 228 microseconds for the same 32 images, 11x the batched 20.8. The batched curve barely moves: it pays the overhead once.
3. Now make the images big enough that each kernel runs 3 microseconds. The two curves nearly converge: batching matters in proportion to how small the per-image kernel is, which is why it is the key technique for small crops and almost irrelevant for 4K frames.

Variable shapes have one cost worth knowing. The largest image sets the size of the grid's x and y dimensions. So a batch with one big outlier launches blocks for every image as if every image were that big. The blocks that fall outside their own image exit at the bounds check.

Take the var-shape bilinear configuration that CV-CUDA uses for float images: an 8x32 thread block, with 4 output columns per thread. 8-bit images take a packed kernel instead, with a 32x4 block and the same z-per-image grid. A batch of one 1920x1080 image plus 31 crops of 224x224 launches a 60 x 34 x 32 grid. The numbers come from the block size:

- Each block covers 32 output columns (8 threads times 4) and 32 rows.
- The large image needs 1920 over 32, which is 60, by 1080 over 32 rounded up, which is 34.
- Each crop needs 7 by 7.

That gives 65280 blocks. Only 3559 of them cover real pixels: 60 times 34 for the large image plus 31 times 49 for the crops.

94.5 percent of the blocks start and immediately retire. The same 32 images at a uniform 224x224 launch 1568 blocks with no waste. Empty blocks are cheap compared with a kernel launch. But 18x as many blocks is not free. That cost is the argument for bucketing a batch by size, which means grouping images of similar size into separate batches.

**Animation: Blocks launched for a batch of 32**
1. A uniform batch of 32 crops at 224x224 launches a 7 x 7 x 32 grid: 1568 blocks, every one of them doing work.
2. Add one 1920x1080 image to the batch and the grid is sized by it. The blocks that cover real pixels still number only 3559, but 65280 are launched: the 61721 difference exit at their bounds check. Bucketing by size is what avoids this.

**Quiz:** A pipeline resizes 64 crops of 256x256 one at a time. It synchronizes after each crop to check for errors. Measurements show the GPU busy about 6 percent of the time. What is the single best change?
A. Switch the interpolation from bilinear to nearest to halve the arithmetic
B. Increase the block size so each kernel has more parallelism
C. Use pinned host memory for the output buffers
D. Batch all 64 crops into one launch and synchronize once at the end

*Answer:* D. Batch all 64 crops into one launch and synchronize once at the end. The model predicts exactly this result: 0.44 microseconds of kernel work against 6.7 microseconds of exposed launch overhead keeps the GPU busy near 6 percent of the time. Only one change attacks the dominant term: remove 63 launches and 63 synchronizations. Interpolation arithmetic and block size are irrelevant when the kernel is not the bottleneck. Pinned memory affects host transfers, not launch overhead.

**Quiz:** In a var-shape batch, the largest image sets the size of the grid's x and y dimensions. What follows?
A. The kernel launches blocks for every image as if it were the largest, so a single outlier makes most blocks exit immediately at the bounds check
B. The library pads smaller images to the largest size before the kernel runs
C. You must launch the kernel once per distinct image size
D. Each image gets its own grid, so there is no waste

*Answer:* A. The kernel launches blocks for every image as if it were the largest, so a single outlier makes most blocks exit immediately at the bounds check. The z dimension indexes the image, and x and y tile the largest output. So every image's slice of the grid is as wide as the biggest one. For one 1920x1080 image among 31 small crops, the kernel launches 65280 blocks against 3559 useful ones. No padding happens, and the launch stays single. The waste is empty blocks, which is why people usually bucket batches by size.

**Quiz:** Which of these pipelines gains the least from batching its image operators?
A. 256 thumbnails at 64x64, resized and color converted
B. A batch of 48 detection crops at 112x112 to normalize
C. Two 4K frames per step, each getting a 9x9 blur
D. A batch of 32 crops at 224x224 to resize to 160x160

*Answer:* C. Two 4K frames per step, each getting a 9x9 blur. A 9x9 blur on a 4K RGB8 frame moves about 50 MB. Even at the 790 GB/s used in this lesson, that blur needs about 63 microseconds. So a launch overhead of a few microseconds is a rounding error. The other three pipelines all have per-image kernels in the microsecond range or below, where overhead dominates. Batching pays in proportion to how small each per-image kernel is.

## Lesson 10: Build it: NumPy references, OpenCV checks and Metal kernels

A GPU image kernel is only as right as the thing you test it against. This lab builds that test target first. It starts with small NumPy reference implementations of the operators in this course, checked against OpenCV. Then it checks GPU kernels against the references. We ran everything below on an Apple M5 Pro laptop. That laptop has a Metal GPU and no NVIDIA GPU, so CUDA code appears only where labelled not run here.

The tools:

- NumPy, for the references.
- The OpenCV Python package already installed on this machine, as the comparison library. `cv2.__version__` reports 5.0.0.
- A Swift program that compiles Metal Shading Language source at run time, for the GPU part.

The machine did not have Pillow or torchvision installed. So the lab reproduces Pillow's resampler from its `Resample.c`, as in lesson 3.

```
def bilinear(src, ow, oh):                       # half-pixel centers, clamp at edges
    def ax(n, m):
        f = (np.arange(m) + 0.5) * n / m - 0.5
        i = np.clip(np.floor(f), 0, n - 1).astype(int)
        w = np.clip(f - i, 0, 1) * (f >= 0) * (i < n - 1)
        return i, np.minimum(i + 1, n - 1), w
    x0, x1, wx = ax(src.shape[1], ow); y0, y1, wy = ax(src.shape[0], oh)
    s = src.astype(float); wx = wx[None]; wy = wy[:, None]
    top = s[y0][:, x0] * (1 - wx) + s[y0][:, x1] * wx
    bot = s[y1][:, x0] * (1 - wx) + s[y1][:, x1] * wx
    return top * (1 - wy) + bot * wy

def warp_affine(src, M, mode):                   # M maps dst to src (inverse map)
    H, W = src.shape; yd, xd = np.mgrid[0:H, 0:W].astype(float)
    xs = M[0, 0] * xd + M[0, 1] * yd + M[0, 2]; ys = M[1, 0] * xd + M[1, 1] * yd + M[1, 2]
    x0 = np.floor(xs).astype(int); y0 = np.floor(ys).astype(int); ax = xs - x0; ay = ys - y0
    def fold(i, n):
        if mode == 'replicate': return np.clip(i, 0, n - 1)
        i = np.abs(i); return np.where(i > n - 1, 2 * (n - 1) - i, i)   # reflect101
    g = lambda yy, xx: src[fold(yy, H), fold(xx, W)].astype(float)
    return ((g(y0, x0) * (1 - ax) + g(y0, x0 + 1) * ax) * (1 - ay)
            + (g(y0 + 1, x0) * (1 - ax) + g(y0 + 1, x0 + 1) * ax) * ay)
```
*Part 1: lesson 2's resize and lesson 4's inverse-mapped warp in NumPy. The reflect101 fold handles overhangs shorter than the image, which is enough for this test. warpPerspective adds a divide by the third row.*

```
def box_integral(src, k):                        # box blur, any k, 4 lookups per pixel
    r = k // 2; p = np.pad(src.astype(np.int64), r, mode='reflect')     # reflect = REFLECT101
    S = np.zeros((p.shape[0] + 1, p.shape[1] + 1), np.int64); S[1:, 1:] = p.cumsum(0).cumsum(1)
    H, W = src.shape
    return (S[k:k + H, k:k + W] - S[:H, k:k + W] - S[k:k + H, :W] + S[:H, :W]) / (k * k)

rng = np.random.default_rng(0); img = rng.integers(0, 256, (270, 480), dtype=np.uint8)
d = lambda a, b: int(np.abs(np.rint(a) - b.astype(float)).max())
print('bilinear 480x270 to 224x126 vs cv2.INTER_LINEAR: max', d(bilinear(img, 224, 126), cv2.resize(img, (224, 126))))
M = cv2.getRotationMatrix2D((240, 135), 30, 1.0); Minv = cv2.invertAffineTransform(M)
for mode, flag in [('replicate', cv2.BORDER_REPLICATE), ('reflect101', cv2.BORDER_REFLECT_101)]:
    ref = cv2.warpAffine(img, M, (480, 270), flags=cv2.INTER_LINEAR, borderMode=flag)
    print(f'warpAffine 30 deg, {mode}: max', d(warp_affine(img, Minv, mode), ref))
for k in (5, 31):
    print(f'box {k}x{k} via integral image vs cv2.blur: max', d(box_integral(img, k), cv2.blur(img, (k, k))))
```
*Output on the M5 Pro: bilinear max 1; warpAffine replicate max 1, reflect101 max 1; box 5x5 max 0; box 31x31 max 0. The integral-image box is lesson 8's constant-cost blur.*

Read the differences before you trust them. You should expect a maximum of 1 level on the interpolating operators; that is not a bug. OpenCV's `resize.cpp` stores 8-bit bilinear weights as integers with `INTER_RESIZE_COEF_BITS=11`. So its weights are multiples of 1/2048, where the reference uses float64. About 18 percent of the 224x126 outputs land on the other side of a rounding boundary. The box filter sums integers, so the integral image matches exactly.

A second script did the same for the color conversion of lessons 6 and 7 and for lesson 8's Gaussian:

- A 5x5 Gaussian computed directly and as two separable passes agreed to 1e-13. Both results were within 1 level of `cv2.GaussianBlur`.
- An NV12 frame converted with the BT.601 limited-range inverse matched `cv2.COLOR_YUV2RGB_NV12` within 1.

**Animation: Largest difference from OpenCV, 8-bit levels (M5 Pro)**
1. References that implement the same convention as OpenCV: every operator within 1 level, the residue of OpenCV's fixed-point weights. The last two bars are filled in the next scene.
2. The same NV12 frame decoded with the wrong standard differs by up to 52 levels, and with the wrong range by up to 20. A tolerance of 1 or 2 levels separates fixed-point noise from a convention bug.

The reference also reproduces lesson 3's disagreement on demand. Shrink the same random image from 480x270 to 224x126. Pillow's support-scaled bilinear and the 2-tap bilinear above then differ by up to 131.7 levels. Enlarge the image to 700x400, and the two agree to the last bit, because the stretched tent has width 1 when $s < 1$. A test suite that only checks upscales would never see the difference.

Part 3 moves to the GPU. The Metal kernel below is lesson 2's resize with one change from lesson 9: the grid's third dimension is the image index. So one dispatch resizes a whole batch. The host is a short Swift program that calls `makeLibrary(source:)` to compile the shader text at run time. Then the host fills shared buffers, dispatches, and reads the results back for the NumPy comparison.

```
// Metal Shading Language, compiled at run time by the Swift host. Run on the M5 Pro.
struct P { uint sw, sh, dw, dh; float sx, sy; };
kernel void resize_manual(device const float* src [[buffer(0)]], device float* dst [[buffer(1)]],
                          constant P& p [[buffer(2)]], uint3 g [[thread_position_in_grid]]) {
    if (g.x >= p.dw || g.y >= p.dh) return;
    device const float* s = src + g.z * p.sw * p.sh;          // z = image index
    float fx = (g.x + 0.5f) * p.sx - 0.5f, fy = (g.y + 0.5f) * p.sy - 0.5f;
    int x0 = int(floor(fx)), y0 = int(floor(fy)); float ax = fx - x0, ay = fy - y0;
    if (x0 < 0) { x0 = 0; ax = 0; } if (x0 >= int(p.sw) - 1) { x0 = p.sw - 1; ax = 0; }
    if (y0 < 0) { y0 = 0; ay = 0; } if (y0 >= int(p.sh) - 1) { y0 = p.sh - 1; ay = 0; }
    int x1 = min(x0 + 1, int(p.sw) - 1), y1 = min(y0 + 1, int(p.sh) - 1);
    float top = s[y0 * p.sw + x0] * (1 - ax) + s[y0 * p.sw + x1] * ax;
    float bot = s[y1 * p.sw + x0] * (1 - ax) + s[y1 * p.sw + x1] * ax;
    dst[(g.z * p.dh + g.y) * p.dw + g.x] = top * (1 - ay) + bot * ay;
}
// host: encoder.dispatchThreads(MTLSize(width: 224, height: 224, depth: 32),
//                               threadsPerThreadgroup: MTLSize(width: 16, height: 16, depth: 1))
```
*32 float images, 256x256 to 224x224. Against the NumPy reference, the largest difference was 0.30 on values from 0 to 10000, from float32 rounding. The texture-sampler variant of lesson 5 is the one that differed by 20.67.*

Then comes lesson 9's batching experiment, with Metal's units of submission. Metal does not launch kernels one at a time from the CPU. Instead, the CPU encodes work into a command buffer and commits the buffer. The CPU may then wait for the buffer to complete. We tried three ways to resize the same 32 images. Each way ran 25 repetitions, and we took the median of the last 20, timed on the CPU around commit and wait:

1. One command buffer per image, each committed and waited for. This is the per-image synchronization of lesson 9.
2. 32 dispatches encoded into one command buffer, one wait.
3. One dispatch whose grid depth is 32, one wait.

**Animation: Resize 32 images 256 to 224 on an M5 Pro (wall time, us)**
1. First run: 5379 us with a wait per image, 335 us with all dispatches in one command buffer, 239 us as a single 3-D dispatch. GPU time of the 3-D buffer was 67.6 us; one per-image buffer took 7.2 us of GPU time.
2. A second run of the same program: 5966, 377 and 252 us (68.9 us of GPU time). Reruns gave 5709/392/276, 6531/352/268 and 6281/460/299 us: variation reaches about a third, and the gaps stay 14 to 24x.

The shape matches lesson 9, and the numbers are this machine's, not the V100's. Here, a wait for each image costs about 170 to 200 us of round trip: 5379 / 32 = 168 us in the first run, and up to 204 us in reruns. That is far more than the 6.7 us per synchronized kernel in NVIDIA's CUDA Graphs post. The reason is that a Metal command buffer commit and completion wait is a heavier operation than a CUDA kernel launch. Do not compare the two APIs from these numbers.

One buffer with all 32 dispatches recovers most of the loss. The 3-D grid, with the batch as its depth, saves the rest. Even the best case spends 239 to 299 us of wall time on 68 to 98 us of GPU work across runs. That gap is the fixed cost of one commit and wait. Pipelining several batches hides that overhead.

The same experiment on an NVIDIA GPU would use CV-CUDA's var-shape resize, NPP, or OpenCV's CUDA module. The next block shows the OpenCV call.

```
// OpenCV CUDA module (opencv_contrib cudawarping), signature from cudawarping.hpp. Not run here.
// "INTER_NEAREST , INTER_LINEAR , INTER_CUBIC , and INTER_AREA are supported."
void cv::cuda::resize(InputArray src, OutputArray dst, Size dsize, double fx = 0, double fy = 0,
                      int interpolation = INTER_LINEAR, Stream& stream = Stream::Null());

cv::cuda::GpuMat d_src(frame), d_dst;
cv::cuda::Stream s;
cv::cuda::resize(d_src, d_dst, cv::Size(224, 224), 0, 0, cv::INTER_AREA, s);  // area for shrinking
s.waitForCompletion();                                                         // one wait per batch, not per image
```
*Test this call exactly like the Metal kernel. Download d_dst and compare it with the NumPy reference within a stated tolerance. Then time per-image waits against one wait per batch.*

> **tip:** A test plan that catches the bugs in this course has four parts:
> 
> - Compare against a float reference, with a tolerance tied to the library's fixed point (1 or 2 levels for 8-bit).
> - Include odd sizes, s = 1, exactly 2x, an upscale and a large shrink.
> - Test every border mode on a rotation large enough to reach past the edge.
> - Decode a frame whose standard and range you know.

**Quiz:** Your new GPU bilinear resize differs from cv2.resize by exactly 1 level on about 18 percent of 8-bit output pixels, and never by more. What should you conclude?
A. Nothing is wrong: OpenCV rounds its 8-bit weights to 1/2048, so outputs near a rounding boundary land on either side
B. The half-pixel offset is missing, because the error is systematic
C. The kernel is reading the row padding
D. The border mode differs, because errors of 1 level only occur at the edges

*Answer:* A. Nothing is wrong: OpenCV rounds its 8-bit weights to 1/2048, so outputs near a rounding boundary land on either side. The reference in this lab shows the same pattern against OpenCV: max 1, on about 18 percent of the 224x126 outputs. The cause is the INTER_RESIZE_COEF_BITS = 11 fixed-point weights. A missing half-pixel offset shifts the image and produces errors of many levels at every edge in the content. Reading padding shears whole rows.

**Quiz:** In one M5 Pro run, one command buffer per image with a wait took about 5400 us for 32 images. One 3-D dispatch took about 240 us, of which about 68 us was GPU time. Reruns varied by up to a third. What does the remaining 170 us or so of the 3-D case represent?
A. The kernel running slower because of the extra grid dimension
B. The fixed cost of committing one command buffer and waiting for it to complete, paid once instead of 32 times
C. Copying the 32 images to the GPU
D. Compiling the Metal shader

*Answer:* B. The fixed cost of committing one command buffer and waiting for it to complete, paid once instead of 32 times. The GPU time of the batched buffer is about 68 us. The rest is submission and completion overhead, about the same as one per-image round trip (5379 / 32 = 168 us). The buffers use shared memory, so there is no copy. The lab compiled the shader once, before timing started.

## Sources

- [CV-CUDA: resize kernels (half-pixel centers, bilinear weights, var-shape grid)](https://github.com/CVCUDA/CV-CUDA/blob/main/src/cvcuda/priv/OpResize.cu)
- [CV-CUDA: warp affine and perspective coordinate maps](https://github.com/CVCUDA/CV-CUDA/blob/main/src/cvcuda/priv/WarpCommon.cuh)
- [CV-CUDA: color conversion coefficients and fixed-point path](https://github.com/CVCUDA/CV-CUDA/blob/main/src/cvcuda/priv/OpCvtColor.cu)
- [CV-CUDA: tiled filter geometry and shared-memory budget](https://github.com/CVCUDA/CV-CUDA/blob/main/src/cvcuda/priv/FilterCommon.cuh)
- [CV-CUDA: border modes (NVCVBorderType)](https://github.com/CVCUDA/CV-CUDA/blob/main/src/nvcv/src/include/nvcv/BorderType.h)
- [CV-CUDA docs: tensor layouts, row alignment and batch types](https://cvcuda.github.io/CV-CUDA/datatypes.html)
- [NPP: image geometry transforms (resize mapping formula, affine coefficients)](https://docs.nvidia.com/cuda/npp/image_geometry_transforms.html)
- [CUDA C++ Best Practices Guide (coalescing, bandwidth, alignment)](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [NVIDIA: Getting Started with CUDA Graphs (measured launch overhead)](https://developer.nvidia.com/blog/cuda-graphs/)
- [CUDA samples: convolutionSeparable (tiling and halo steps)](https://github.com/NVIDIA/cuda-samples/blob/master/cpp/2_Concepts_and_Techniques/convolutionSeparable/convolutionSeparable.cu)
- [Recommendation ITU-R BT.601-7 (luma and colour-difference construction)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.601-7-201103-I!!PDF-E.pdf)
- [Recommendation ITU-R BT.709-6 (HD luma coefficients)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.709-6-201506-I!!PDF-E.pdf)
- [Pillow: Resample.c (support scaled by the shrink factor, bicubic a = -0.5)](https://github.com/python-pillow/Pillow/blob/main/src/libImaging/Resample.c)
- [Pillow 2.7.0 release notes: all resize filters become antialiased](https://pillow.readthedocs.io/en/stable/releasenotes/2.7.0.html)
- [OpenCV: resize.cpp (INTER_AREA tables, cubic A = -0.75, 11-bit weights)](https://github.com/opencv/opencv/blob/4.x/modules/imgproc/src/resize.cpp)
- [OpenCV: imgproc.hpp (interpolation flags, resize, warpAffine, integral)](https://github.com/opencv/opencv/blob/4.x/modules/imgproc/include/opencv2/imgproc.hpp)
- [torchvision: Resize and its antialias flag](https://docs.pytorch.org/vision/stable/generated/torchvision.transforms.v2.Resize.html)
- [Parmar, Zhang, Zhu: On Aliased Resizing and Surprising Subtleties in GAN Evaluation (Clean-FID)](https://arxiv.org/abs/2104.11222)
- [CUDA C++ Programming Guide 12.6 (texture objects, linear filtering, address modes)](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html)
- [Apple: Metal Shading Language Specification (samplers, sRGB conversion)](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
- [NVIDIA NVDEC Video Decoder API Programming Guide (output surfaces, NV12)](https://docs.nvidia.com/video-technologies/video-codec-sdk/13.0/nvdec-video-decoder-api-prog-guide/index.html)
- [NVIDIA nvJPEG documentation (output formats incl. NV12)](https://docs.nvidia.com/cuda/nvjpeg/index.html)
- [NPP: image color conversion (YCbCr and NV12 to RGB, 709 CSC vs HDTV)](https://docs.nvidia.com/cuda/npp/image_color_conversion.html)
- [NVIDIA DALI: crop_mirror_normalize (fused crop, normalize, NHWC to NCHW)](https://docs.nvidia.com/deeplearning/dali/user-guide/docs/operations/nvidia.dali.fn.crop_mirror_normalize.html)
