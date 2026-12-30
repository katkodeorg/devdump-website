# GPU image operators: resize, warp, color convert and convolution

How vision preprocessing operators are written for a GPU: layout and pitch, half-pixel resize and antialiasing, warps and borders, texture units, color matrices and NV12, tiled convolution and batching.

GPU and accelerators · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/gpu-image-operators

Prerequisites: [CUDA and Metal programming model: threads, blocks, warps](https://devdump.katkode.com/courses/gpu-programming-model.md), [GPU memory hierarchy and coalescing](https://devdump.katkode.com/courses/gpu-memory-hierarchy-coalescing.md)

## What you will learn

- Explain why NHWC or NCHW and the row pitch decide whether a per-pixel kernel's loads coalesce
- Compute bilinear and nearest resize outputs with the half-pixel center convention, and the shift an off-by-half causes
- Explain warp as an inverse map and pick a border rule, predicting the index each rule fetches
- Compute a BT.601 luma value in float and in CV-CUDA's 14-bit fixed point, and say why BT.709 gives a different answer
- Compute how many extra loads a shared-memory halo adds and when one batched launch beats per-image launches
- Compute antialiased resize weights whose support grows with the shrink factor, and explain why 2-tap bilinear aliases
- Predict the error of texture-unit filtering from its 8-bit fractional weights and map address modes to border rules
- Lay out an NV12 frame, decode it with the right matrix and range, and count the bytes a fused preprocessing kernel saves

## Lesson 1: Pixels in memory: NHWC, NCHW, pitch and a warp's 96 bytes

A vision pipeline in front of a model does the same four things to every frame: decode, resize, convert color, normalize into the tensor the network wants. Each of those steps touches every pixel once and does a handful of arithmetic operations on it. That makes them bandwidth problems, not math problems, so the first thing that decides their speed is not the interpolation formula but where the bytes are.

Two layouts dominate. In **NHWC** (also called interleaved or packed) a pixel's channels sit next to each other: R, G, B, R, G, B. In **NCHW** (planar) each channel is a full image of its own: all the reds, then all the greens, then all the blues. CV-CUDA, NVIDIA's open-source library of computer vision operators that run on the GPU, names both as tensor layouts, where N is the batch index, H height, W width and C channels.

$$
\text{NHWC: } \text{off} = n\,S_n + y\,S_y + x\,C + c \qquad \text{NCHW: } \text{off} = n\,S_n + c\,S_c + y\,S_y + x
$$
*Byte offsets for an 8-bit image. In words: NHWC adds n times the image stride, y times the row stride, x times C, then c; NCHW steps n, c and y by their strides, then adds x. The strides S are stored per dimension, not derived from the width, which is what lets a row be padded.*

That padding is the **pitch**: the number of bytes from the start of one row to the start of the next, which can be larger than the row's useful bytes. RGB8 means red, green and blue at 8 bits, one byte, each, so a pixel is 3 bytes. A 1021-pixel-wide RGB8 row holds 1021 times 3, 3063 useful bytes; padded to a 32-byte boundary the pitch becomes the next multiple of 32, which is 3072, nine bytes of waste per row that buy every row the same alignment as the first. CV-CUDA exposes this directly: `cvcuda.Image((1920, 1080), cvcuda.Format.RGB8, rowalign=32)` aligns rows to 32-byte boundaries. The CUDA C++ Best Practices Guide says memory from `cudaMalloc()`, the call that allocates GPU memory, is "guaranteed to be aligned to at least 256 bytes", so row zero always starts well aligned; a pitch that is a multiple of 32 gives row 7, and every other row, 32-byte alignment, and `cudaMallocPitch` picks a suitable pitch for you.

Always index with the stored stride, never with width times channels. A kernel that assumes the two are equal reads the padding as if it were pixels and shears the image by a few pixels per row.

**Animation: The same four pixels, two layouts, one warp**
1. One row of four RGB8 pixels, 12 bytes either way. NHWC keeps a pixel's three channels adjacent; NCHW keeps a channel's pixels adjacent. The bytes are identical, only the order differs.
2. Lane 0 of a warp (the group of 32 threads a GPU runs together, one thread per lane) handles pixel 0. In NHWC its three channels are bytes 0, 1, 2, one short contiguous run. In NCHW they are bytes 0, 4, 8, one in each plane, three separate streams that are 4 bytes apart here and H times W bytes apart in a real image.
3. Now look at one instruction instead of one lane. The load that fetches the red channel runs in all four lanes at once. In NHWC those addresses are 3 bytes apart; in NCHW they are 1 byte apart, the fully coalesced case.
4. A full warp of 32 lanes, one pixel each, spans 96 bytes of NHWC: three 32-byte sectors. The warp's footprint is contiguous, so nothing is wasted overall, but each single-byte load instruction uses only 32 of the 96 bytes its sectors carry.

The fix is not to change layout but to widen the access. `uchar3` is CUDA's built-in type for three unsigned bytes, and its alignment of 1 means it may start at any byte address, so the hardware cannot fetch it as one wider word. RGBA8 adds a fourth byte per pixel, alpha (opacity), so one pixel fills exactly one aligned 4-byte word.

CV-CUDA's color conversion source makes the point exactly: "a uchar3 has alignment 1, so one RGB8 pixel is three 1-byte accesses. A four-pixel carrier moves the same bytes in three 4-byte accesses, or one 16-byte access for RGBA8 - a quarter of the memory instructions". The carrier is a small struct of four RGB8 pixels, 12 bytes aligned to 4, so it can be moved as whole 4-byte words. Counting for 32 pixels: 96 single-byte accesses for the naive uchar3 kernel, 24 four-byte accesses for the carrier, 32 four-byte accesses if the format is RGBA8 and each lane loads a whole pixel at once.

Its resize operator tunes the block shape for the same reason. The var-shape dispatch, the path for a batch of differently sized images, comments that "A warp row spans BLOCK_WIDTH * sizeof(T) bytes of the output", so for a 1-byte single-channel image a block 8 columns wide covers only 8 bytes of a row and the kernel goes "L1/TEX-throughput bound". L1/TEX is the unit in each streaming multiprocessor that serves both L1 cache and texture loads, and throughput bound means the kernel is limited by how many requests that unit can handle, not by memory bandwidth, so the code widens that case to 32 columns so a warp row covers a whole 32-byte sector.

**Animation: Memory instructions for one warp to read 32 pixels**
1. The naive uchar3 kernel issues 3 single-byte loads per lane. A four-pixel carrier moves the same 96 bytes in 4-byte chunks. RGBA8 is one aligned 4-byte load per pixel, 128 bytes with alpha; a 16-byte carrier of four RGBA8 pixels needs only 8.
2. The same three in bytes fetched per byte used by the instruction. The byte-load kernel pulls 96 bytes of sectors to use 32 of them; the wide accesses use everything. Simplified: L1 hits make the waste cheaper than this ratio.

> **key:** For a per-pixel operator, layout plus pitch decides how wide an aligned access each lane can make. NHWC gives a pixel's channels locality and lets one load carry a whole pixel when channels are padded to 4; NCHW gives each channel a unit-stride stream. Neither is wrong, and both lose if the kernel accesses one byte at a time.

Before the model sees a frame there is one more layout change. Decoders and image libraries produce NHWC bytes, while most vision networks take NCHW floats by default (PyTorch's channels_last format and cuDNN's tensor-core convolutions prefer NHWC, so check what your engine expects), so the last preprocessing step usually converts between them. That is a transpose: element (y, x, c) moves to (c, y, x), so reads that are contiguous along c become writes that are H x W elements apart. Why a naive transpose is slow and how a shared-memory tile fixes it is the transpose case study in the GPU memory hierarchy course. In practice the transpose is fused into the last preprocessing kernel, which writes each normalized value straight into its channel plane (lesson 7); NVIDIA's DALI exposes it as an option of its fused crop, mirror and normalize operator.

**Quiz:** A color-convert kernel reads an RGB8 (uchar3) NHWC image with one pixel per thread. Why is the per-instruction load efficiency about 33 percent?
A. The image rows are not padded, so the second row starts unaligned
B. Each channel load has stride 3 across lanes, so its sectors carry three times the bytes that one instruction uses
C. NHWC always loses to NCHW because planes are contiguous
D. A warp of 32 threads cannot cover 96 bytes in fewer than 32 transactions

*Answer:* B. Each channel load has stride 3 across lanes, so its sectors carry three times the bytes that one instruction uses. A uchar3 has alignment 1, so a pixel is three separate 1-byte accesses. Each of those instructions touches 32 addresses that are 3 bytes apart, spanning 96 bytes of sectors to deliver 32 useful bytes. The warp's total footprint is still contiguous, which is why the fix is a wider access (a 4-pixel carrier or an RGBA8 format), not a different layout.

**Quiz:** An RGB8 image is 1021 pixels wide with rows padded to 32 bytes, so the pitch is 3072. What is the byte offset of the green channel of pixel (x = 5, y = 7)?
A. 21519
B. 3079
C. 21520
D. 21457

*Answer:* C. 21520. Offset is y times pitch plus x times channels plus c: 7 x 3072 = 21504, plus 5 x 3 = 15, plus c = 1, giving 21520. Using width times channels (3063) instead of the pitch would give 21457, which lands 63 bytes earlier, near the end of row 6: that is the shear a kernel shows when it ignores the stored stride.

## Lesson 2: Resize: the half-pixel center, worked on a four-pixel row

Resize is written as a **gather**: one thread owns one output pixel, works out where that output pixel came from in the source, and reads the taps it needs. A tap is one source pixel that the interpolation reads and weights; the word comes from signal processing, where each tap of a filter is one weighted input. The whole operator is therefore one question, asked once per output pixel: given output index $x_d$, what is the source coordinate $x_s$?

The naive answer, $x_s = x_d \cdot s$ with $s = W_{src}/W_{dst}$ (TensorFlow 1's old default, ONNX's `asymmetric`), treats a pixel as a point at integer coordinates. The convention production libraries have converged on treats a pixel as a little square whose **center** sits at integer coordinates, so the mapping runs center to center: PyTorch's `align_corners=False`, ONNX's `half_pixel` and `cv2.resize` all use it, while `align_corners=True` is a third mapping that lines up the corner pixels instead.

$$
x_s = \left(x_d + \tfrac{1}{2}\right) s - \tfrac{1}{2}, \qquad s = \frac{W_{src}}{W_{dst}}
$$
*The half-pixel center convention. Add a half to reach the output pixel's center, scale into source units, subtract a half to get back to source pixel indices.*

This is exactly what the code does. CV-CUDA's bilinear resize computes `float fy = (float)((dst_y + 0.5f) * scale_y - 0.5f)` and the same for x, then takes `sx = floor(fx)` and uses the fractional part as the weight. Bilinear interpolation reads the 2x2 source pixels around the coordinate and blends them by distance: linear interpolation along x on each of the two rows, then linear interpolation between those two results along y. A tap's weight on one axis is 1 minus its distance from the coordinate, which is why the fractional part is the weight of the right-hand tap.

NVIDIA's NPP (NVIDIA Performance Primitives, its library of image and signal processing functions) documents the same thing for its ResizeSqrPixel functions, in a different algebra: with `nAdjustedXFactor = 1.0 / nXFactor` and `nAdjustedXShift = nXShift * nAdjustedXFactor + ((1.0 - nAdjustedXFactor) * 0.5)`, it sets `nSrcX = nAdjustedXFactor * nDstX - nAdjustedXShift`. With no extra shift requested, expand it: $s\,x_d - (1-s)/2 = s(x_d + 1/2) - 1/2$. Same formula. NPP's prose for it is that the functions "attempt to choose source pixels that would approximately represent the center of the destination pixels".

**Animation: Upscaling a 4-pixel row to 8 with bilinear weights**
1. Source row of four 8-bit values, output row of eight. The scale is s = 4/8 = 0.5, so every output pixel asks for a source coordinate half a step apart.
2. Output 0 maps to x_s = (0 + 0.5) x 0.5 - 0.5 = -0.25, which is outside the source. CV-CUDA clamps the index to 0 and forces the weight to 0, so the output is simply source[0] = 10.
3. Output 1 maps to x_s = 0.25: floor gives index 0, the fractional part 0.25 is the weight on the right tap, so the value is 0.75 x 10 + 0.25 x 40 = 17.5.
4. Output 2 maps to 0.75, the same pair of taps with the weights swapped: 0.25 x 10 + 0.75 x 40 = 32.5. Each source interval of one pixel feeds exactly two outputs at 2x upscale.
5. The whole row. Outputs 3 to 6 interpolate inside the source; output 7 maps to 3.25, past the last center, where the index is clamped to 2 and the weight forced to 1, so it returns source[3] = 160.
6. Drop the two halves and the same eight outputs become 10, 25, 40, 65, 90, 125, 160, 160. The image slides left by half an output pixel and the last two outputs are now duplicates of the edge.

**Predict:** Now downscale the same row by 2, from 4 pixels to 2, with bilinear interpolation and half-pixel centers. What are the two output values, and what do the weights turn out to be?

*Answer:* With $s = 2$, $x_s = 2x_d + 0.5$, so output 0 reads coordinate 0.5 and output 1 reads 2.5. Both have fractional part 0.5 exactly, so each output is the plain average of two neighbours: 25 and 125.

That is not a coincidence of this row. At an exact 2x downscale every output lands on a half-integer, which is why CV-CUDA ships a specialized kernel for it whose comment reads "At `src == 2*dst` every output has `srcCoord = 2*dst + 0.5`" and whose weights are hard-coded to `float2{0.5f, 0.5f}`. In two dimensions that makes bilinear-at-exactly-2x identical to a 2x2 box average.

**Decimation** means keeping every s-th pixel and dropping the rest. **Aliasing** is what that does to fine detail: a pattern that changes faster than the new pixel spacing is either skipped entirely or shows up as a false, coarser pattern, such as jagged edges or moire (false wavy bands over fine regular detail), because nothing averaged it before sampling.

**Animation: A 4x4 image to 2x2: averaging versus decimation**
1. The 4x4 source. We want a 2x2 output, so s = 2 on both axes and every output coordinate is a half-integer.
2. Output (0,0) maps to source (0.5, 0.5). All four bilinear weights are 0.25, so it is the average of the top-left 2x2 block: (10 + 40 + 20 + 50) / 4 = 30.
3. Output (0,1) maps to (2.5, 0.5) and averages the next block: (90 + 160 + 100 + 170) / 4 = 130. The four outputs come out as 30, 130 on the first row and 50, 150 on the second.
4. Without the half-pixel term every output coordinate is an exact integer, all the weight lands on one tap, and bilinear collapses into decimation: the outputs are 10, 90 and 30, 110. That is where downscaling aliasing comes from.

Nearest neighbour has the same choice and the same trap. CV-CUDA computes `sy = min(floor((dst_y + 0.5f) * scale_y), height - 1)` for `NVCV_INTERP_NEAREST` and drops the offset for `NVCV_INTERP_NEAREST_FLOOR`. On our row, 4 down to 2, the half-pixel version picks source indices 1 and 3 (values 40 and 160); the floor version picks 0 and 2 (values 10 and 90). A whole source pixel of difference, from one missing constant.

How big is the error in general? Subtract the two formulas: the correct one expands to $x_d s + s/2 - 1/2$, and taking away the naive $x_d s$ leaves $s/2 - 1/2$, so the naive coordinate is short of the correct one by $(s-1)/2$ source pixels, independent of position. It is zero only at $s = 1$. Resizing 1920 wide down to 224 means $s = 8.571$ and a shift of 3.79 source pixels (8.571 minus 1, halved), which is why a detector, a model that predicts object boxes as pixel coordinates, trained on one preprocessing stack can lose accuracy when inference uses the other.

**Animation: Shift from dropping the half-pixel term**
1. From a 1920-wide source, the error measured in source pixels grows without bound as the output gets smaller: 3.79 source pixels at the common 224-wide crop, and zero only when the output width equals the source width.
2. In output pixels the same error saturates just under half a pixel, which is why the bug is easy to miss by eye on a thumbnail and still moves every box coordinate a detector regresses.
3. Raise the source to 4096 wide and both curves rise: the same output size now needs a bigger scale factor, so the same missing constant costs more. Upscaling (output wider than source) flips the sign and shifts the other way.

One more problem hides in the 1920 to 224 example. At $s = 8.57$ bilinear still reads only the two source columns nearest each output coordinate: 448 of the 1920 columns over a whole row, so 77 percent of the source pixels never influence the output at all. The half-pixel term fixes the geometry, not the filtering. Detail finer than the new pixel spacing either vanishes between the taps or turns into the false patterns described above, and the next lesson is about fixing that.

> **warn:** A common misconception is that interpolation conventions only matter for image quality. They also move geometry. If training resized with half-pixel centers and inference resizes without them, every pixel coordinate the model predicts is offset by $(s-1)/2$ source pixels, and the fix is to match the preprocessing, not to hope that retraining the head (the final prediction layers) absorbs the shift.

**Quiz:** You resize a 4-pixel row to 2 pixels with nearest neighbour. Which source indices does the half-pixel convention read, and which does the floor convention read?
A. Both read 0 and 2, because floor of a half-integer rounds down
B. Half-pixel reads 1 and 3; floor reads 0 and 2
C. Half-pixel reads 0 and 2; floor reads 1 and 3
D. Both read 1 and 3, because the half is added before scaling

*Answer:* B. Half-pixel reads 1 and 3; floor reads 0 and 2. Half-pixel: floor((0 + 0.5) x 2) = 1 and floor((1 + 0.5) x 2) = 3. Floor convention: 0 x 2 = 0 and 1 x 2 = 2. At this scale the two conventions never agree on a single pixel, and the half-pixel one reads the source pixel that covers the output pixel's center.

**Quiz:** Dropping the minus one half from the source coordinate produces a shift of (s - 1) / 2 source pixels. When is that shift exactly zero?
A. When the output is larger than the source
B. Only when s = 1, that is when the output size equals the source size
C. When s is an integer, because the taps land on pixel centers
D. When nearest neighbour is used instead of bilinear

*Answer:* B. Only when s = 1, that is when the output size equals the source size. The expression (s - 1) / 2 vanishes only at s = 1. Integer scale factors are the worst case for visibility, not the safe case: at s = 2 the shift is half a source pixel and at s = 4 it is 1.5 source pixels. Upscaling gives a negative shift, not zero.

## Lesson 3: Downscaling without aliasing: area, antialiased bilinear and bicubic

Lesson 2 ended on a warning it did not resolve: resizing 1920 columns down to 224 with half-pixel bilinear means $s = 8.57$, and bilinear still reads only the 2 source columns nearest each output coordinate. Across the whole row that is 448 distinct columns out of 1920, so 77 percent of the image is never looked at.

Shrink it to a toy. An 8-pixel row holds one bright pixel, 10, 10, 10, 10, 10, 250, 10, 10, and we want 2 outputs, so $s = 4$. Half-pixel bilinear sends output 0 to $x_s = 1.5$ and output 1 to $x_s = 5.5$, reading pixels 1 and 2, then 5 and 6, with weight 0.5 each. The outputs are 10 and 130.

**Predict:** Move the bright pixel one place to the left, so the row is 10, 10, 10, 10, 250, 10, 10, 10. Same 2-tap bilinear, same coordinates 1.5 and 5.5. What are the two outputs?

*Answer:* Both are **10**. The taps are still pixels 1, 2, 5 and 6, and none of them is the bright one, so the line simply disappears from the output.

That is aliasing in its plainest form: whether a fine detail survives depends on where it happens to fall relative to a few fixed taps, not on how bright or how large it is. A video of a thin wire moving sideways one pixel per frame would blink on and off.

**Animation: Shrinking 8 pixels to 2: which taps each method reads**
1. The row with its bright pixel at index 4. With s = 4 each output pixel stands for 4 source pixels: output 0 for indices 0 to 3, output 1 for indices 4 to 7.
2. Half-pixel bilinear: output 1 maps to 5.5 and reads only indices 5 and 6 at weight 0.5 each. The bright pixel gets weight 0, so both outputs are 10 and the line is gone.
3. Area averaging, OpenCV's INTER_AREA: each output is the mean of the 4 source pixels its footprint covers, so the line lands in output 1 as (250 + 10 + 10 + 10) / 4 = 70. Moving it inside the footprint does not change that.
4. Antialiased triangle, Pillow's bilinear: the tent is stretched 4x, so output 1 (center 6) reads indices 2 to 7. Raw weights 0.125 to 0.875, renormalized to sum 1 because the tail past index 7 is cut off.
5. Now the bright pixel feeds both outputs, 35.7 and 52.9, because the stretched tents overlap. Shift it by one pixel and the outputs shift smoothly instead of jumping between 10 and 130.

The fix is a rule from sampling theory: before keeping one sample out of every $s$, low-pass filter the signal so nothing finer than the new spacing is left to alias (the signal processing basics course, not a prerequisite here, derives this). For resize that means the filter must get **wider as the scale factor grows**.

Pillow's resampler does exactly this. Its `precompute_coeffs` sets `filterscale = scale` (clamped to at least 1), then `support = filterp->support * filterscale`, where a filter's support is how far from the center its weights are nonzero: 1 pixel for the triangle (bilinear) filter, 2 for bicubic. Each output's center is `(xx + 0.5) * scale`, the half-pixel convention again, and every source pixel within the support is weighted by the filter evaluated at its distance divided by `filterscale`. The weights are then divided by their sum, so a row of constant value stays constant even when the window is clipped at an edge.

$$
w_i = \frac{K\!\left(\frac{i + \frac12 - c}{s'}\right)}{\sum_j K\!\left(\frac{j + \frac12 - c}{s'}\right)}, \qquad c = \left(x_d + \tfrac12\right)s, \qquad s' = \max(s, 1)
$$
*Antialiased resampling weights. In words: stretch the filter K by s' (the scale factor when shrinking, 1 when enlarging), center it on the output pixel's footprint, weigh each source pixel i at its center i + 1/2, and normalize.*

Two consequences fall out of the formula. When enlarging, $s' = 1$ and the stretched triangle is the ordinary 2-tap bilinear tent, so antialiased and plain bilinear agree exactly on upscales. When shrinking, the window holds about $2s$ taps per axis for the triangle and $4s$ for bicubic. For 1920 to 224 the script below finds 13 to 18 taps per output for the triangle (17.1 on average) and 21 to 35 for bicubic (34.1 on average), against a fixed 2 for plain bilinear.

**Area** interpolation is the third option. OpenCV's `INTER_AREA` averages the source pixels each output's footprint covers, weighting a partly covered pixel by its overlap; its documentation calls it "a preferred method for image decimation, as it gives moire'-free results". Moire is the false wavy pattern aliasing paints over fine regular detail. Area is a box filter of width $s$, cheaper than a tent of width $2s$ and a little less smooth.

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
*Output: [0 1 2 3 4 5] [0.179 0.25 0.25 0.179 0.107 0.036], then [2 3 4 5 6 7] [0.036 0.107 0.179 0.25 0.25 0.179], then 1920 to 224 taps per output: 13 18 17.1. Run with NumPy.*

**Animation: False pattern left after shrinking fine stripes 1920 to 224**
1. Vertical stripes with a period of 2.3 pixels, far finer than the new spacing, so the right answer is flat gray. Bar height is the standard deviation of one output row: 0 means no false pattern. Fixed-tap filters keep most of the input's 90.
2. The same with a 3.1-pixel period. Nearest, 2-tap bilinear and 4-tap bicubic (OpenCV) invent strong stripes; area leaves a faint ripple; the support-scaled filters (Pillow's algorithm in NumPy) are flat to within a level.

**Bicubic** interpolation weights 4 taps per axis (16 in 2-D) with a cubic convolution kernel, a piecewise cubic with a free parameter $a$ that sets how far the kernel dips below zero beyond the nearest neighbours. The negative lobes are what make bicubic look sharper than bilinear. Libraries do not agree on $a$: Pillow's `bicubic_filter` uses `#define a -0.5`, while OpenCV's `interpolateCubic` uses `const float A = -0.75f`.

$$
K(x) = \begin{cases} (a+2)|x|^3 - (a+3)|x|^2 + 1 & |x| < 1 \\ a|x|^3 - 5a|x|^2 + 8a|x| - 4a & 1 \le |x| < 2 \\ 0 & \text{otherwise} \end{cases}
$$
*The Keys cubic kernel as both libraries code it. For any a the four weights at one fractional offset sum to exactly 1.*

**Animation: Bicubic weights at fractional offset 0.25, two values of a**
1. Weights for a source coordinate 0.25 past tap 0, computed with Pillow's formula (top) and OpenCV's (bottom). Both rows sum to 1; the outer taps are negative.
2. Apply them to the course row 10, 40, 90, 160 at x_s = 1.25: a = -0.5 gives 50.625, a = -0.75 gives 52.03, plain bilinear gave 52.5. The same name, bicubic, gives a different number per library.

These differences are not cosmetic. Parmar, Zhang and Zhu (Clean-FID, arXiv 2104.11222) resized the same 1024x1024 face photos of FFHQ (Flickr-Faces-HQ, a standard face dataset) to 299x299 with different libraries and measured FID, a distance between the feature statistics of two image sets that generative-model papers report, between each version and the Pillow-bicubic version. Identical images should score 0. Pillow bilinear, which also scales its support, scored 0.64; TensorFlow and PyTorch bilinear with fixed-width filters scored 4.34 and 4.36; naive nearest scored 7.43.

The library defaults move over time, so check the one you call: Pillow made all its resize filters convolution based and antialiased in 2.7.0 ("All of them are antialias from now on"), and torchvision's `Resize` has an `antialias` flag whose default became True in v0.17, while PyTorch's `interpolate`, the usual call on GPU tensors, still defaults to no antialiasing. OpenCV's `INTER_LINEAR` stays 2-tap.

**Animation: Clean-FID: same FFHQ images, different resize, FID vs PIL bicubic**
1. FID between FFHQ real images resized 1024 to 299 with PIL bicubic and the same images resized another way (Table 1 of the Clean-FID paper). Support-scaled filters agree closely; fixed-width ones sit near naive subsampling.

On a GPU, antialiased resize is a separable two-pass kernel with a twist: the number of taps varies per output. The usual layout mirrors Pillow: precompute, per output column, the first source index and a short array of weights (224 columns x at most 18 weights for our case), then let each thread loop over its own window. Cost grows linearly with $s$, so shrinking a 3840-wide frame to 224 costs about twice the taps per output of shrinking a 1920-wide one, and neighbouring outputs read overlapping windows, which is exactly the reuse the shared-memory tiling of lesson 8 captures.

The vendor libraries expose it under other names: NPP lists `NPPI_INTER_SUPER`, supersampling, and returns an error if it is asked to enlarge on either axis; Apple's Core Image ships [CILanczosScaleTransform](https://developer.apple.com/documentation/coreimage/cilanczosscaletransform), a scale filtered with the Lanczos kernel, a windowed sinc wider than bicubic.

> **warn:** "Bilinear" is not one operator. In OpenCV, CV-CUDA's bilinear resize and torchvision with `antialias=False` it reads a fixed 2x2 neighbourhood; in Pillow, and in torchvision with `antialias=True`, it reads a window that grows with the scale factor. The two agree when enlarging and diverge sharply when shrinking: on a random image shrunk 480 to 224 the script in the last lesson finds outputs differing by up to 132 levels.

> **key:** When shrinking by $s$, every source pixel must contribute to some output, which means the filter's support has to scale with $s$: area (box of width $s$) or a stretched triangle or cubic. A fixed 2 or 4 taps per axis aliases once $s$ goes much past 2, and preprocessing must match between training and serving.

**Quiz:** Pillow shrinks a 1920-wide row to 224 with its BILINEAR filter. Roughly how many source pixels does one interior output pixel read?
A. 2, because bilinear always reads the two nearest pixels
B. 4, a 2x2 neighbourhood in each direction
C. About 9, one footprint of width s = 8.57
D. About 17, a tent of support 1 stretched by s = 8.57 on each side

*Answer:* D. About 17, a tent of support 1 stretched by s = 8.57 on each side. Support is 1 x filterscale = 8.57 pixels on each side of the center, so the window spans about 17 pixels; the script counts 13 to 18 per output, 17.1 on average. A width-s window is area interpolation (a box), and 2 taps is OpenCV's INTER_LINEAR, which does not scale its support.

**Quiz:** A classifier was trained on crops shrunk with Pillow's bicubic. The serving path shrinks with cv2.resize(INTER_LINEAR) for speed, and accuracy drops a little on images with fine texture. What is the most likely cause and fix?
A. The serving resize aliases fine texture that training never saw; switch serving to a support-scaled filter (INTER_AREA or an antialiased resize) that matches training
B. OpenCV uses BGR order; convert to RGB
C. Bicubic and bilinear differ only in sharpness, so retrain with blur augmentation
D. The half-pixel convention differs; add 0.5 to every output coordinate

*Answer:* A. The serving resize aliases fine texture that training never saw; switch serving to a support-scaled filter (INTER_AREA or an antialiased resize) that matches training. Pillow scales its filter with the shrink factor, OpenCV's 2-tap bilinear does not, so fine texture aliases only at serving. Clean-FID measured the same kind of gap: FID 4.36 for PyTorch's fixed-width bilinear versus 0.64 for Pillow's antialiased bilinear, both against Pillow bicubic. Channel order would break every image, not just textured ones, and both libraries already use half-pixel centers.

## Lesson 4: Warp and affine: an inverse map plus a border rule

A warp moves pixels to new positions: rotate, shear, scale, or the general projective map used to undo a camera's perspective, which divides by a third coordinate per pixel, so the source step is no longer uniform across the image. The common case is **affine**: each new coordinate is a weighted sum of x and y plus a constant, so six numbers in a 2x3 matrix describe it, and straight lines stay straight and parallel lines stay parallel; PyTorch's `grid_sample` runs the same gather from a tensor of source coordinates, with its own padding modes.

The obvious implementation is to walk the source pixels and write each one where the transform sends it. That is a **scatter**, and it fails twice over: two source pixels can round to the same destination (a write conflict between threads) and some destinations get no writes at all (holes).

Take a 4x4 image rotated 30 degrees about its center. Round each of the 16 source pixels to the nearest destination: they land on 16 distinct cells, but only 12 of those fall inside the 4x4 output. Four destination pixels inside the grid are never touched, and no amount of extra threads fills them, because the holes are a property of the map, not of the schedule.

**Predict:** So the kernel runs the other way: one thread per destination pixel, pulling from the source. What does the kernel need in order to do that, given a transform written as the usual 2x3 matrix that maps source to destination?

*Answer:* It needs the **inverse** of that matrix. Gathering means asking "which source coordinate landed on me", so the kernel evaluates the destination-to-source map.

This is why the API and the kernel disagree about direction, and both sides document it. NPP describes its affine coefficients forward: "A pixel location (x, y) in the source image is mapped to (x', y') in the destination image." CV-CUDA takes that forward matrix and inverts it on the device, one thread per image, in `inverseMatWarpAffine`, unless the caller passes `NVCV_WARP_INVERSE_MAP`, in which case "the caller's six coefficients are the destination-to-source map itself".

A **fused multiply-add** (FMA) is one instruction that computes a times b plus c with a single rounding, so a weighted sum of two terms plus a constant needs only two of them: m1 times y plus m2, then m0 times x plus that. Either way it is 4 FLOPs per coordinate, counting an FMA as 2, the roofline convention.

$$
\begin{bmatrix} x_s \\ y_s \end{bmatrix} = \begin{bmatrix} m_0 & m_1 & m_2 \\ m_3 & m_4 & m_5 \end{bmatrix} \begin{bmatrix} x_d \\ y_d \\ 1 \end{bmatrix}
$$
*What the kernel evaluates per output pixel. In words: x sub s is m0 x sub d plus m1 y sub d plus m2, and y sub s uses m3 to m5. Six coefficients, two fused multiply-adds each, giving a fractional source coordinate that then goes through the same interpolation as resize.*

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
*CV-CUDA writes each coordinate as a multiply, an FMA and an add, pinning the rounding so its kernels match bit for bit: still 4 FLOPs per coordinate, 8 per pixel. The six coefficients are the same for every pixel, so the kernel stages them in shared memory once per block rather than re-reading them.*

Rotating our 4x4 by 30 degrees about its center gives the forward matrix with rows $(0.866, -0.5, 0.951)$ and $(0.5, 0.866, -0.549)$. Those entries come from the angle and the center: cos 30 degrees is 0.866 and sin 30 degrees is 0.5, and the third column is the shift that keeps the center (1.5, 1.5) in place, 1.5 minus (0.866 times 1.5 minus 0.5 times 1.5) equals 0.951, and 1.5 minus (0.5 times 1.5 plus 0.866 times 1.5) equals minus 0.549.

Inverting it gives the map the kernel actually runs: rows $(0.866, 0.5, -0.549)$ and $(-0.5, 0.866, 0.951)$. The inverse of a rotation is the rotation by minus 30 degrees, so the sines flip sign, and the shift is worked out the same way to keep the center fixed. Destination $(1,1)$ pulls from source $(0.817, 1.317)$, comfortably inside. Destination $(0,0)$ pulls from $(-0.549, 0.951)$, which is outside the image, and so do 7 others: half of this tiny output has no source to read.

**Animation: Which destination pixels fall off the source**
1. The source x coordinate the inverse map produces for each of the 16 destination pixels of a 30 degree rotation. Values below 0 or above 3 are outside the 4-pixel-wide source.
2. The source y coordinates for the same 16 pixels. A rotation mixes the axes, so a destination pixel can be inside on one axis and outside on the other.
3. Marking 1 where either coordinate leaves the source: 8 of 16 destination pixels need a border rule. Rotating a rectangle into a rectangle always does this, which is why warp takes a border mode and resize usually does not.

A border rule turns an out-of-range index into something readable. CV-CUDA's `NVCVBorderType` lists `NVCV_BORDER_CONSTANT` ("Uses a constant value for borders"), `REPLICATE` ("Replicates the last element"), `REFLECT` ("Reflects the border elements"), `WRAP` ("Wraps the border elements"), `REFLECT101` ("Reflects the border elements, excluding the last element") and `CONSTANT_COVERAGE`, which blends the constant in by how much of the interpolation window fell outside. Other libraries use overlapping names: NPP has CONSTANT, REPLICATE and WRAP but calls its reflecting modes MIRROR and MIRROR_REFL, and NumPy's `np.pad` and PyTorch's `F.pad` call REFLECT101 "reflect" while NumPy calls REFLECT "symmetric". The rules differ only in how they fold an index back, and the difference shows up at exactly the pixels a model looks at near an object cut off by the frame.

**Animation: What each border rule fetches for indices outside a 4-pixel row**
1. The source row has four pixels, values 10, 40, 90, 160 at indices 0 to 3. Interpolation near an edge asks for indices like -1 and 4, and the border rule decides what comes back.
2. REPLICATE (clamp): the index is clamped into range, so everything to the left reads pixel 0 and everything to the right reads pixel 3. Cheap, and it keeps the edge color, which is usually the least surprising choice for photos.
3. REFLECT: the row is mirrored with the edge pixel repeated, so -1 reads 0 and -2 reads 1, while 4 reads 3 and 5 reads 2. The fetched values become 40, 10 on the left and 160, 90 on the right.
4. REFLECT101: mirrored without repeating the edge, so -1 reads 1 and -2 reads 2. OpenCV's filtering functions default to it, because it does not double the edge pixel's weight in a filter; deep-learning convolutions usually pad with zeros.
5. WRAP takes the index modulo the width, so the left edge reads the right end of the row and the opposite edge bleeds in. CONSTANT, not drawn here, returns a fixed value, usually 0, instead, the honest choice when the model must tell that nothing was there.

> **tip:** Border handling is not free precision. A bilinear tap set that straddles the edge mixes real and invented pixels, and the invented part is whatever the rule says. If downstream code needs to know which output pixels are real, carry a validity mask or use a constant border and test for it; do not try to infer it from the pixel values.

**Quiz:** Why do warp kernels evaluate the inverse transform rather than the forward one?
A. Because the inverse matrix has fewer coefficients, so it costs fewer FMAs
B. Because a forward scatter writes conflicting pixels and leaves destination holes, while an inverse gather writes each output exactly once
C. Because only the inverse map can be combined with interpolation
D. Because the forward map needs atomics for correctness, and atomics are unavailable in image kernels

*Answer:* B. Because a forward scatter writes conflicting pixels and leaves destination holes, while an inverse gather writes each output exactly once. The gather form gives every destination pixel exactly one owning thread: no write conflicts, no holes, coalesced stores. Rounding the 16 pixels of a 30 degree rotated 4x4 forward fills only 12 of its 16 output cells. The inverse matrix is the same size as the forward one, and interpolation works in either direction, so neither of the other reasons holds.

**Quiz:** A 5-tap filter on the row 10, 40, 90, 160 needs index -1 while computing output 0. Which rule returns 40 there?
A. REPLICATE
B. WRAP
C. REFLECT
D. REFLECT101

*Answer:* D. REFLECT101. REFLECT101 mirrors without repeating the edge, so index -1 maps to index 1, whose value is 40. REPLICATE clamps to index 0 and gives 10, REFLECT repeats the edge so it also gives 10, and WRAP folds to index 3, or 160. Only REFLECT101 reaches past the edge pixel to a real neighbour.

## Lesson 5: Texture hardware: filtering and address modes at 8-bit precision

Lessons 2 to 4 wrote the sampling math by hand: compute a fractional coordinate, take the floor, form two weights, load four pixels, fold out-of-range indices with a border rule. GPUs were built for graphics, and graphics does that billions of times a frame, so every GPU has fixed-function **texture units** that do it in hardware. A texture is an image bound to such a unit; a **texel** is one of its pixels; a **sampler** is the set of rules (filter, address mode, coordinate style) a fetch obeys.

A tiny example: bind the row 10, 40, 90, 160 as a 1-D texture with linear filtering and fetch at coordinate 1.8. The hardware subtracts 0.5, getting 1.3, so it blends texels 1 and 2 with weight 0.3 on the right one: 0.7 x 40 + 0.3 x 90 = 55.

$$
\mathrm{tex}(x) = (1-\alpha)\,T[i] + \alpha\,T[i+1], \qquad i = \lfloor x_B \rfloor, \quad \alpha = \mathrm{frac}(x_B), \quad x_B = x - 0.5
$$
*Linear filtering as the CUDA C++ Programming Guide defines it for a 1-D texture; 2-D uses the same rule on each axis with weights alpha and beta over a 2x2 neighbourhood.*

Compare that with lesson 2's $x_s = (x_d + \frac12)s - \frac12$. The minus one half is built into the hardware, so a resize kernel passes the output pixel's center in source units, $(x_d + 0.5)s$, and gets half-pixel bilinear back in one instruction.

In CUDA the binding is a **texture object**, created from a resource description (the memory) and a texture description: `addressMode` per axis, `filterMode` (`cudaFilterModePoint` or `cudaFilterModeLinear`), `readMode`, and `normalizedCoords`, which chooses coordinates in texels or in the range 0 to 1. With `cudaReadModeNormalizedFloat` an 8-bit texel is returned as a float in [0, 1], and the guide notes linear filtering "may be done only for textures that are configured to return floating-point data". Texel types are restricted to 1-, 2- and 4-component vectors, so an RGB8 image must be padded to RGBA8 first, the same widening lesson 1 recommended for memory access.

```
// Adapted from the texture example in the CUDA C++ Programming Guide. Not run (needs an NVIDIA GPU).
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
*A half-pixel bilinear resize through the texture unit: no floor, no weights and no border code in the kernel. Not run; the Metal version below was run.*

Address modes are lesson 4's border rules in hardware. The CUDA guide lists four: clamp (the default) clamps the coordinate into range, which is REPLICATE; border makes out-of-range fetches "return zero", CONSTANT with 0; wrap keeps only the fractional part, WRAP; and mirror reflects with the edge texel repeated, REFLECT. Wrap and mirror are "only supported for normalized texture coordinates". There is no REFLECT101, the default in OpenCV's filtering functions, so a kernel that needs it folds indices itself.

[Metal's samplers](https://developer.apple.com/documentation/metal/mtlsamplerdescriptor) offer `clamp_to_edge`, `clamp_to_zero`, `clamp_to_border`, `repeat` and `mirrored_repeat`, and the Metal Shading Language specification adds the same restriction from the other side: with `coord::pixel`, unnormalized coordinates, the address modes must be `clamp_to_zero`, `clamp_to_border` or `clamp_to_edge`.

**Animation: Metal address modes on the row 10, 40, 90, 160 (measured)**
1. Measured with Metal: a 4-texel R8Unorm texture sampled with nearest filtering at the centers of texels -2 to 5, using normalized coordinates so every mode is allowed.
2. clamp_to_edge returned 10, 10 on the left and 160, 160 on the right: REPLICATE, as in lesson 4.
3. mirrored_repeat returned 40, 10 and 160, 90: the edge texel is repeated, so this is REFLECT, not REFLECT101. CUDA's mirror mode follows the same rule.
4. repeat returned 90, 160 and 10, 40: WRAP. clamp_to_zero returned 0 on both sides, the CONSTANT border with value 0 that CUDA calls border mode.

Now the catch, in the guide's own words: the weights $\alpha$, $\beta$, $\gamma$ "are stored in 9-bit fixed point format with 8 bits of fractional value (so 1.0 is exactly represented)". A fractional offset is rounded to a multiple of 1/256 before the blend. An offset of 0.3 becomes 77/256 = 0.30078, so blending 10 and 40 returns 19.023 instead of 19. In lesson 2's style of example, upscaling the row 4 to 12, output 2 sits at offset 1/3, which becomes 85/256 = 0.33203, and the texture returns 19.96 where the exact answer is 20.

The guide's texture gather section shows the same rounding deciding which texels are used at all: at coordinate 2.49805, $x_B = 1.99805$, and "since 0.99805 is closer to 256.f/256.f than it is to 255.f/256.f, xB has the value 2".

**Predict:** If every weight can be off by at most half a step of 1/256, how large can the error of a linearly filtered fetch be on an 8-bit image? On a 16-bit depth map whose neighbouring texels can differ by up to 65535?

*Answer:* The weight error is at most $1/512$, and it multiplies the difference between the two texels being blended. On 8-bit data that difference is at most 255, so the error stays under half a level, invisible once the result is rounded.

On 16-bit data the same rule allows $65535/512 \approx 128$ units, and on float data the error scales with whatever the values are. Texture filtering is precise relative to the step between neighbours, not relative to the value, which is fine for display and risky for depth, optical flow, coordinates or anything compared against a float reference.

**Animation: Weight error from rounding the fractional offset**
1. With 8 fraction bits, the documented CUDA format, the stored weight is never more than 1/512 = 0.00195 from the exact one: a saw tooth too small to see at this scale.
2. Drop to 4 bits to see the shape: the error is a saw tooth with 2 to the b teeth, reaching half a step between them. The fetch error is this times the difference between the two neighbours.
3. At 10 bits the saw tooth shrinks 4x. A float32 coordinate near 255 still has 16 fractional bits, which is why the manual kernel measured below agreed with a float64 reference to within 0.30 on values up to 10000.

The Metal Shading Language specification and Apple's sampler documentation do not state the filtering precision, so it was measured. A 2-texel texture holding 0 and 1 was sampled with `filter::linear` at 1024 evenly spaced offsets between the two texel centers. R32Float, R16Float and R8Unorm textures all returned only 257 distinct values; the float formats had a largest error of exactly 1/512 (R8Unorm 0.53 of a level), and the offset 0.2998 came back as 0.30078125, which is 77/256: the same 8 fractional bits the CUDA guide documents (one Apple GPU, one OS version).

The practical consequence, also measured: resizing a 256x256 float image with values 0 to 10000 down to 224x224, a hand-written Metal kernel matched a float64 NumPy reference to within 0.30, while the same resize through `t.sample()` with a linear sampler differed by up to 20.67 (mean 4.11). Rescaled to 8-bit levels that is 0.53 of a level.

**Animation: Resize 256 to 224 of 0..10000 floats: error vs float64 (Metal)**
1. Both kernels compute the same half-pixel bilinear resize. The manual one rounds only in float32; the sampler quantizes every weight to 1/256, so its error scales with the jump between neighbouring values, up to about 10000 here.

So when does the texture path win? The guide lists its advantages: the texture cache is "optimized for 2D spatial locality", so warps whose lanes read nearby but scattered addresses, as in a rotation or a lens-undistortion remap, do well where plain loads would not coalesce; "addressing calculations are performed outside the kernel by dedicated units"; and 8- and 16-bit integers can be converted to floats in [0, 1] for free.

It loses when the weights must be exact (geometry, depth, flow, bit-matching a reference), when the filter is wider than 2x2 (bicubic, or the antialiased windows of lesson 3), and for REFLECT101 borders. A middle path is `tex2Dgather`, which returns one channel of the four texels of the 2x2 footprint, unblended, so the kernel can weight them in float, though the gather example above shows the 8-bit coordinate still picks the footprint. The CV-CUDA resize kernels of lesson 2 compute their weights in float32 code.

> **warn:** A common mistake is to treat hardware bilinear as interchangeable with a float bilinear kernel. It uses the same half-pixel formula but rounds every weight to 1/256, so on 8-bit images it matches to within half a level and on float, 16-bit or large-valued data it can differ by about 1/512 of the jump between neighbours. Test the texture path against a float reference before using it for anything geometric.

> **key:** Texture units give you half-pixel bilinear, clamp, zero, wrap and mirror borders, and 8-bit to float conversion with no code, plus a cache tuned for 2-D locality. The price is weights with 8 fractional bits and no REFLECT101 or wider filters.

**Quiz:** OpenCV's filters default to REFLECT101 borders. Which CUDA texture address mode reproduces it?
A. None of them: mirror repeats the edge texel (REFLECT), so REFLECT101 must be folded by hand
B. cudaAddressModeMirror, with unnormalized coordinates
C. cudaAddressModeClamp, because the edge is repeated once
D. cudaAddressModeWrap, because it also reaches past the edge into real pixels

*Answer:* A. None of them: mirror repeats the edge texel (REFLECT), so REFLECT101 must be folded by hand. Mirror maps a coordinate to frac(x) or 1 - frac(x), which repeats the edge texel; a measured run of Metal's mirrored_repeat returned 40, 10 left of the row, REFLECT, where REFLECT101 gives 90, 40. Clamp is REPLICATE, wrap is WRAP, and wrap and mirror also require normalized coordinates.

**Quiz:** You resize a float32 depth map in millimetres with tex2D and cudaFilterModeLinear, and a test against a float reference shows errors of tens of millimetres at object edges but almost none on flat surfaces. Why?
A. Texture fetches return half precision
B. The address mode is clamp, so edges are replicated
C. Each blend weight is stored with 8 fractional bits, so the error is up to about 1/512 of the jump between neighbouring texels, which is large only at depth edges
D. The texture cache evicts edge texels first

*Answer:* C. Each blend weight is stored with 8 fractional bits, so the error is up to about 1/512 of the jump between neighbouring texels, which is large only at depth edges. The CUDA guide stores alpha and beta in 9-bit fixed point with 8 fractional bits. The weight error is at most 1/512 and multiplies the difference between the two texels blended: near zero on flat regions, tens of millimetres across a jump of several metres. A manual kernel or tex2Dgather with float weights fixes it.

## Lesson 6: Color conversion: a 3x3 matrix per pixel, with the right coefficients

Color conversion is the simplest operator in the set and the easiest one to get subtly wrong. Each output pixel depends only on the same input pixel, so the kernel is a 3x3 matrix times a 3-vector, nine multiply-adds, no neighbours, no interpolation, no borders.

The content is entirely in the coefficients, and they come from broadcast standards. ITU-R is the radiocommunication sector of the International Telecommunication Union, and BT marks its recommendations for broadcast television. **Luma** is a pixel's single brightness value, a weighted sum of red, green and blue with green weighted most because the eye is most sensitive to green; $E'_R$, $E'_G$ and $E'_B$ are the standards' symbols for the red, green and blue signals, each scaled to run from 0 to 1. The prime marks a **gamma pre-corrected** signal: light level $L$ has already gone through a nonlinear curve (BT.709 specifies $V = 1.099L^{0.45} - 0.099$ above $L = 0.018$), so stored code values are not proportional to physical light.

ITU-R BT.601 defines the luma signal as $E'_Y = 0.299 E'_R + 0.587 E'_G + 0.114 E'_B$, built from what it calls the "gamma pre-corrected" primary signals. ITU-R BT.709, the HD standard, defines it as $E'_Y = 0.2126 E'_R + 0.7152 E'_G + 0.0722 E'_B$. Same operation, different weights, because the two standards assume different display primaries. The primaries are the exact red, green and blue a display emits, and each luma weight is how much that primary contributes to the brightness of white.

Ordinary 8-bit RGB, from a JPEG, a PNG or a video decoder, is already gamma encoded, so the 3x3 matrix applies to the stored values directly with no conversion first.

> **warn:** Gamma-encoded values are not light. Averaging a black and a white pixel gives code 127.5; averaging their light and re-encoding with the sRGB curve gives about 188. In a Metal run, a linear sample halfway between black and white texels returned 0.5 from an `rgba8Unorm` texture and 0.5001 (188 re-encoded) from `rgba8Unorm_srgb`, which Metal converts to linear before filtering. Resizing or blurring encoded values darkens high-contrast edges.

**YUV** splits a pixel into Y, its luma, and two color-difference signals: U is built from blue minus luma and V from red minus luma, and the letters are names, not abbreviations. Sending brightness and color separately is what let color television stay compatible with black-and-white sets, and it lets codecs store color at lower resolution than brightness. **BGR** is RGB with the bytes in blue, green, red order, the default in OpenCV, the open-source vision library whose conversion code CV-CUDA adapts. The 0.299, 0.587, 0.114 weights date back to the 1953 color television standard of the NTSC, the National Television System Committee.

**Animation: The RGB to YUV matrix CV-CUDA applies**
1. The matrix a BGR to YUV conversion applies per pixel. Row Y is the BT.601 luma row; the U and V rows are the color differences (B - Y) and (R - Y) rescaled, which is why their entries sum to zero.
2. The luma row alone. CV-CUDA's source names it "the standard (NTSC and ITU Rec.601) RGB to luma conversion coefficients", and its float constants R2YF, G2YF, B2YF are 0.299, 0.587, 0.114 exactly.
3. Swap in BT.709: green's luma weight goes from 0.587 to 0.7152 and blue's drops from 0.114 to 0.0722. U and V are built from B - Y and R - Y, so their rows change too. A conversion with the wrong rows is wrong everywhere, not just on saturated colors.

Take one pixel, R = 120, G = 200, B = 60. Under BT.601 the luma is $0.299(120) + 0.587(200) + 0.114(60) = 160.12$, which rounds to 160. Under BT.709 it is $0.2126(120) + 0.7152(200) + 0.0722(60) = 172.88$, which rounds to 173. A 13 level difference out of 255 on an ordinary pixel: visible, and systematic across the whole image.

For 8-bit data the kernels avoid floating point entirely. CV-CUDA stores the luma row as 14-bit fixed point, which means each weight is kept as an integer count of units of 1/16384, that is 2 to the 14: `R2Y = 4899`, `G2Y = 9617`, `B2Y = 1868`, with a `static_assert(R2Y + G2Y + B2Y == (1 << yuv_shift), "BT.601 luma row must be normalized")`. Each integer is the weight times 16384, rounded: 0.299 gives 4898.8, so 4899; 0.587 gives 9617.4, so 9617; 0.114 gives 1867.8, so 1868. The three integers sum to exactly 16384, so the matrix cannot drift the overall brightness, and the rounding divide is a shift.

**Animation: The fixed-point luma path, one pixel**
1. The three coefficients are the BT.601 weights scaled by 2 to the 14 and rounded to integers. Their sum is 16384 exactly, which a compile-time assertion checks.
2. Our pixel enters: 4899 x 120 + 9617 x 200 + 1868 x 60. Three integer multiply-adds, all in 32-bit registers, no conversion to float.
3. The descale adds half of the divisor (8192) and shifts right by 14, which is round-to-nearest on a positive value: (2623360 + 8192) >> 14 = 160.
4. Had the kernel used the BT.709 row instead, the same pixel would leave as 173. The arithmetic is exact either way: the only question that matters is which standard the data came from.

**Animation: Luma of four pixels under BT.601 and BT.709**
1. BT.601 luma for four 8-bit RGB pixels. Nothing about the numbers hints that a convention was chosen.
2. The same four pixels under BT.709: 173, 182, 145, 178. Pure green moves by 32 levels because its weight changed most, while the sky pixel barely moves. A mismatch is invisible on some content and glaring on other content.

**YCbCr** is the digital form of the same idea: Cb and Cr are the blue and red color differences, scaled and offset to fit 8-bit integers. **Studio range** is the 8-bit coding broadcast video uses, luma from 16 to 235 rather than 0 to 255, which leaves room for overshoot; the 219 below is 235 minus 16, and chroma spans 16 to 240, the 224 below. In the U and V formulas, delta is the offset, 128 for 8-bit data, that moves a signed color difference into the unsigned range.

> **warn:** YUV and YCbCr are not the same thing even when the luma row is identical. CV-CUDA's OpenCV-derived code forms $U = (B - Y)\,0.492 + \delta$ and $V = (R - Y)\,0.877 + \delta$, the analog YUV scaling. BT.601 instead renormalizes by 1.402 and 1.772 and then quantizes to studio range, $Y' = \mathrm{int}(219 E'_Y + 16)$ and $C_B = \mathrm{int}(224 E'_{C_B} + 128)$. Our pixel is U = 78.7 in one convention and Cb = 78 in the other by another route. Check which one a decoder hands you.

Is this operator worth tuning? Count its arithmetic against its traffic. Nine FMAs per pixel, 3 bytes read and 3 bytes written. Arithmetic intensity is the floating-point operations (FLOPs) a kernel does per byte it moves; counting each fused multiply-add as 2 FLOPs, the usual convention, this one does 18 FLOPs per 6 bytes, an arithmetic intensity of 3 FLOP per byte. On the V100, NVIDIA's Volta-generation data center GPU that the best practices guide uses as its worked example, peak bandwidth is 898 GB/s, so even at full bandwidth the kernel needs 898 times 3, about 2.7 TFLOP/s, a small fraction of what the hardware can do. Color conversion is bandwidth bound with a very large margin.

That sets the budget. A 1920x1080 RGB8 conversion moves 12.44 MB in and out, 1920 times 1080 times 3 bytes each way; at the 790 GB/s the guide measures for a well-aligned copy on the same device, the floor is 15.7 microseconds (at peak bandwidth, about 3.7 on an H100 and about 61 on a Jetson AGX Orin). If your conversion takes 60 microseconds, the matrix is not the problem: the access pattern is, which is lesson one again.

**Quiz:** Why does CV-CUDA assert that its three integer luma coefficients sum to exactly 16384?
A. Because 16384 is the largest value that fits in the accumulator
B. So that the coefficients can be stored in shared memory as 16-bit integers
C. Because a row that sums to 2 to the 14 maps white to white after the 14-bit shift, so the conversion cannot change overall brightness
D. Because BT.601 requires exactly 14 fractional bits

*Answer:* C. Because a row that sums to 2 to the 14 maps white to white after the 14-bit shift, so the conversion cannot change overall brightness. The weights of a luma row sum to 1 in the standard. Scaled by 2 to the 14 and rounded independently they might sum to 16383 or 16385, and every pixel would then come out slightly dark or slightly bright after the shift. The assertion pins the rounding so that R = G = B = 255 gives exactly 255. The shift count is an implementation choice, not something BT.601 specifies.

**Quiz:** A grayscale conversion of HD footage uses the 0.299, 0.587, 0.114 row. What is the effect?
A. Any non-neutral pixel's luma is biased, by 13 levels for a mid green-ish pixel and up to about 32 levels for saturated green
B. No effect, since luma rows differ only by a scale factor
C. Only saturated reds change, because red's coefficient differs the most
D. The image becomes brighter overall by a constant offset that can be subtracted out

*Answer:* A. Any non-neutral pixel's luma is biased, by 13 levels for a mid green-ish pixel and up to about 32 levels for saturated green. The rows are not proportional: green goes from 0.587 to 0.7152 and blue from 0.114 to 0.0722. The error depends on the pixel's hue, so it is neither a constant offset nor confined to one channel. For our four sample pixels the gap ranges from 1 to 32 levels, with green worst because its weight moved most.

## Lesson 7: Video frames: NV12, chroma subsampling and the decode-to-tensor path

Lesson 6 converted packed RGB. Frames coming out of a GPU decoder are not RGB. NVIDIA's NVDEC video decoder writes surfaces in formats such as `cudaVideoSurfaceFormat_NV12`, and the nvJPEG library can return `NVJPEG_OUTPUT_NV12`, which its documentation describes as "separate Y and interleaved UV" and which "Requires chroma subsampling 4:2:0".

**Chroma subsampling** stores color at lower resolution than brightness, which the eye tolerates well. In **4:2:0** there is one Cb and one Cr sample for every 2x2 block of luma samples. **NV12** is one way to lay that out: the full-resolution Y plane, then a half-height plane in which each row holds U, V, U, V pairs, one pair per 2x2 block. NV21 swaps U and V within a pair, and I420 keeps U and V in two separate planes.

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
*The frame is one tensor of height 1.5 H, so the chroma rows start at row H. Every pixel of a 2x2 block reads the same pair: CV-CUDA's NV12 path takes the nearest chroma sample and does not interpolate.*

Put sizes on a real frame. A 1920x1080 NV12 frame has a Y plane of 1920 x 1080 = 2,073,600 bytes and a UV plane of 960 x 540 pairs = 1,036,800 bytes, 3,110,400 in all: 1.5 bytes per pixel against 6,220,800 for RGB8. With row padding the decoder reports a pitch $p$ and the frame occupies $p \times (1080 + 540)$ bytes, which is the `nPitch * (nheight + (nheight + 1) / 2)` that NVDEC's own sample code computes for a 4:2:0 frame before copying it.

Converting a pixel to RGB is four steps: fetch its chroma (nearest, as above, or interpolated from neighbouring pairs), undo the range coding, apply the inverse matrix of the right standard, and clamp to 0 to 255. Lesson 6 met **studio** (limited) range: luma 16 to 235, chroma 16 to 240. **Full** range uses 0 to 255 for both.

$$
E'_Y = \tfrac{Y - 16}{219},\; P_B = \tfrac{C_B - 128}{224},\; P_R = \tfrac{C_R - 128}{224};\quad R' = E'_Y + 2(1-K_R)P_R,\; B' = E'_Y + 2(1-K_B)P_B,\; G' = \tfrac{E'_Y - K_R R' - K_B B'}{K_G}
$$
*Limited-range YCbCr to gamma-encoded RGB in [0, 1], inverting the BT.601 and BT.709 construction. K_R, K_B are the luma weights of red and blue (0.299 and 0.114, or 0.2126 and 0.0722) and K_G = 1 - K_R - K_B.*

Multiply through by 255 and the BT.601 constants come out as $R = 1.164(Y-16) + 1.596(C_R-128)$, $G = 1.164(Y-16) - 0.813(C_R-128) - 0.392(C_B-128)$, $B = 1.164(Y-16) + 2.017(C_B-128)$, where 1.164 is 255/219 and 1.596 is $2(1-0.299) \times 255/224$. These are the numbers in NPP's documentation of `YCbCrToRGB`, and CV-CUDA stores nearly the same values as 20-bit fixed point integers: 1220542 / 2 to the 20 is 1.16400, though its OpenCV-derived constants for Cb decode to 0.391 and 2.018. BT.709 changes every chroma coefficient: 1.793, 0.533, 0.213 and 2.112.

**Animation: Limited-range YCbCr to RGB matrices**
1. BT.601: the matrix NPP documents for YCbCrToRGB; CV-CUDA and OpenCV apply it to NV12 to within 0.001 (0.391 and 2.018 for Cb). Luma scales by 255/219 for every channel; red takes only Cr, blue only Cb, green subtracts some of both.
2. BT.709, the HD standard: same structure, but Cr's pull on red rises from 1.596 to 1.793 and Cb's pull on green falls from 0.392 to 0.213. Decoding HD video with the BT.601 matrix shifts every saturated color.

**Animation: One BT.709 pixel: the original and three decodes**
1. The original pixel (120, 200, 60) encoded with BT.709 limited range becomes Y, Cb, Cr = 164, 75, 99 (script, rounded to 8 bits).
2. Decoded with the matching BT.709 limited-range inverse: (120, 199, 60), off by one level from 8-bit rounding.
3. Decoded with the BT.601 limited matrix, CV-CUDA's and OpenCV's NV12 default: (126, 217, 65). Green is 17 levels too bright, the wrong-standard error from lesson 6 in reverse.
4. Decoded with the right matrix but as full range: (118, 188, 66). Treating 16 to 235 as 0 to 255 lifts blacks and dims whites, so the image looks flat and washed out.

Subsampling has its own artifact at color edges. Take a 2x2 block whose left column is red (200, 30, 30) and right column is white (235, 235, 235). Each pixel keeps its own luma, 73 and 218 in BT.709 limited range, but the block has one chroma pair; averaging the four pixels' pairs gives Cb, Cr = 120, 166. Decoding with that shared pair turns the red into (134, 48, 49) and the white into (255, 217, 218), a pink fringe. Simplified: real encoders low-pass filter chroma before subsampling and decoders may interpolate it back, which spreads the error more smoothly, but color detail finer than 2 pixels is gone whatever the decoder does. An interpolating decoder must also know where the shared sample sits: FFmpeg's [AVChromaLocation](https://github.com/FFmpeg/FFmpeg/blob/master/libavutil/pixfmt.h) lists left (the H.264 default for 4:2:0) and center (JPEG 4:2:0), half a luma pixel apart.

Now assemble the path a vision model actually needs: decode, NV12 to RGB, resize, cast to float, normalize each channel as $(x/255 - \text{mean})/\text{std}$, and transpose HWC to CHW. Written as five kernels after the decoder, for a 1920x1080 frame resized to 224x224 float32, the traffic is: convert reads 3.11 MB and writes 6.22 MB of RGB8; resize reads 6.22 MB (an antialiased shrink reads every pixel) and writes 0.15 MB; cast, normalize and transpose each read and write at most 0.60 MB. Total 18.86 MB.

One fused kernel gives each thread one output element: it computes its source window, reads Y and UV for each tap, converts each tap to RGB, blends, normalizes and writes straight into its channel plane. It reads the 3.11 MB of NV12 once and writes 0.60 MB: 3.71 MB, 5.1x less traffic and one launch instead of five. The price is recomputation: overlapping windows convert the same NV12 pixels again (and reading them once assumes the overlap hits in cache). Fusion theory belongs to the kernel fusion course, the transpose to the GPU memory hierarchy course.

**Animation: Bytes moved per 1080p frame to a 224x224 float tensor (MB)**
1. Five separate kernels, reads plus writes each. The color conversion and the resize dominate because they touch full-resolution RGB8, which only exists as an intermediate.
2. Fused into one kernel the intermediates never reach memory: 3.11 MB of NV12 in and 0.60 MB of CHW float out, 3.71 MB in total, shown in the last bar.

Libraries ship these paths ready made, and from Python most are one call away: torchvision's JPEG decoder on a CUDA device, nvImageCodec, PyNvVideoCodec or TorchCodec for video, Kornia for operators on CUDA tensors, and DLPack for passing a GPU buffer between CV-CUDA, CuPy and PyTorch without a copy. NVIDIA's DALI data-loading library documents `crop_mirror_normalize` as an operator that "Performs fused cropping, normalization, format conversion (NHWC to NCHW) if desired, and type casting", computing `output = scale * (input - mean) / std + shift`, and its image decoder notes that "For JPEG, a dedicated HW decoder will be used when available". NPP has one NV12 to RGB function per convention, and its documentation is explicit that the names encode the range: "HDTV conversion assumes full color range of 0 - 255, use CSC version for limited range color."

```
// NPP signatures from the color conversion documentation. Not run (needs an NVIDIA GPU).
// pSrc[0] = Y plane, pSrc[1] = interleaved UV plane, one step (pitch) for both.
NppStatus nppiNV12ToRGB_8u_P2C3R_Ctx(const Npp8u* const pSrc[2], int rSrcStep,
    Npp8u* pDst, int nDstStep, NppiSize oSizeROI, NppStreamContext nppStreamCtx);
NppStatus nppiNV12ToRGB_709CSC_8u_P2C3R_Ctx(...);   // BT.709, limited range (16-235)
NppStatus nppiNV12ToRGB_709HDTV_8u_P2C3R_Ctx(...);  // BT.709, full range (0-255)

// Typical use on a mapped NVDEC surface of height H and pitch p:
const Npp8u* planes[2] = { devPtr, devPtr + (size_t)p * H };
nppiNV12ToRGB_709CSC_8u_P2C3R_Ctx(planes, p, d_rgb, 3 * W, NppiSize{W, H}, ctx);
```
*Three functions, three different answers for the same bytes. The bytes do not say which convention produced them: the choice has to come from the video's metadata or the producer's documentation and be passed through.*

> **warn:** A frame that looks slightly washed out, or with crushed blacks, is the signature of a range mismatch, not a matrix mismatch: limited-range data decoded as full range (or the reverse) scales and offsets every channel. Check the standard (601, 709, or BT.2020 for most HDR video), the range and the bit depth before blaming the model: HEVC and AV1 decoders often output P010, NV12's layout in 16-bit words with the 10 data bits at the top, so twice the bytes.

> **key:** Decoders hand you NV12: a full Y plane plus a half-height plane of UV pairs, 1.5 bytes per pixel. Getting RGB right needs the chroma fetch rule, the range and the matrix; getting it fast means doing conversion, resize, normalize and the CHW transpose in one kernel that reads NV12 once.

**Quiz:** How many bytes does a 1280x720 NV12 frame occupy with no row padding?
A. 921,600
B. 2,764,800
C. 1,843,200
D. 1,382,400

*Answer:* D. 1,382,400. Y is 1280 x 720 = 921,600 bytes and the UV plane is 640 x 360 pairs = 460,800 bytes, so 1,382,400 in total, 1.5 bytes per pixel. 921,600 is the luma plane alone, 1,843,200 would be 2 bytes per pixel (4:2:2) and 2,764,800 is RGB8.

**Quiz:** In an NV12 frame of height H, which bytes hold the chroma for pixel x = 5, y = 3?
A. Row H + 3, columns 5 and 6
B. Row H + 1, columns 4 (U) and 5 (V)
C. Row H / 2 + 3, column 5
D. Row H + 1, columns 2 (U) and 3 (V)

*Answer:* B. Row H + 1, columns 4 (U) and 5 (V). The UV rows start at row H and each covers two luma rows, so the row is H + 3/2 = H + 1 in integer division. Each pair covers two luma columns and is stored at the even column, x with its low bit cleared: 4 for U and 5 for V. Dividing x by 2 (columns 2 and 3) would be right for a pair index, not for a byte offset.

**Quiz:** A pipeline runs convert, resize, cast, normalize and transpose as five kernels on 1080p frames and is memory bound. What does fusing them into one kernel mainly buy?
A. Fewer arithmetic operations per pixel
B. Better interpolation quality
C. About 5x less memory traffic, because the full-resolution RGB8 intermediate is never written or read, plus four fewer launches
D. Nothing, because the GPU caches the intermediates between kernels

*Answer:* C. About 5x less memory traffic, because the full-resolution RGB8 intermediate is never written or read, plus four fewer launches. Fusion removes round trips through memory: by this lesson's count, 18.86 MB per frame for five kernels and 3.71 MB fused. Arithmetic rises if anything, since the fused kernel converts every tap it reads and an antialiased shrink reads hundreds per output; a memory-bound kernel can afford that. A 6.22 MB RGB8 intermediate does not survive in cache between kernels in general, and interpolation quality depends on the filter, not on fusion.

## Lesson 8: Convolution: separable passes and the shared-memory halo

Blur, sharpen and gradient filters are neighbourhood operators: an output pixel is a weighted sum of a window of input pixels, which libraries call convolution but compute as cross-correlation, with no kernel flip, a difference that matters only for asymmetric kernels such as Sobel. A $k \times k$ window means $k^2$ multiply-adds and, naively, $k^2$ global loads per output pixel. At $k = 9$ that is 81 loads where the data only needs to be read once, and the loads are the expensive part.

Two independent savings are available. The first is **separability**: many useful filter kernels (here a kernel is the grid of filter weights, not a GPU program) are an outer product of two 1-D kernels, so the 2-D sum can be done as a row pass followed by a column pass. The Gaussian is the standard example, and CV-CUDA's coefficient generator shows it directly, computing each tap as $\exp(-(x^2/2\sigma_x^2 + y^2/2\sigma_y^2))/(2\pi\sigma_x\sigma_y)$, which factors into a function of $x$ times a function of $y$. Here $\sigma_x$ and $\sigma_y$ are standard deviations that set how far the blur reaches on each axis, and the factoring works because the exponential of a sum is the product of the exponentials.

$$
\sum_{i=-r}^{r}\sum_{j=-r}^{r} g_i\,h_j\,I[y+i,x+j] \;=\; \sum_{i=-r}^{r} g_i \left( \sum_{j=-r}^{r} h_j\, I[y+i,x+j] \right)
$$
*Separability. In words: weighting image I by g down and h across, over radius r (so k equals 2r plus 1), equals a column pass with g over row passes with h. The left side costs k squared multiply-adds per pixel, the right side 2k, once the inner sums are reused across rows.*

The arithmetic saving grows with the window: 25 taps become 10 at $k = 5$ (2.5x), 81 become 18 at $k = 9$ (4.5x), 289 become 34 at $k = 17$ (8.5x). But two passes also mean writing and re-reading a full intermediate image, so for a bandwidth-bound 8-bit filter a single tiled 2-D pass can still win. Separability is a win in flops always, and a win in time only when the kernel is large enough or the data type wide enough that flops matter.

The second saving is **tiling**: load each input pixel from global memory once into shared memory, synchronize, then let every thread in the block read its window out of shared memory. The cost is that a block computing a $W \times H$ tile of outputs must load a $(W + k - 1) \times (H + k - 1)$ tile of inputs. The extra ring is the **halo**. A window of radius r reaches r pixels past the output on each side, so k equals 2r plus 1 and the tile grows by 2r, which is k minus 1, in each dimension: a 9x9 filter has radius 4, a 17-tap filter radius 8.

**Animation: Staging a row-pass tile: 8 groups of outputs, 2 of halo**
1. The CUDA separable convolution sample uses a 16 x 4 block where each thread produces 8 outputs, so one block owns 128 output columns, shown here as 8 groups of 16. The filter radius is 8, so one extra group on each side covers the window.
2. First the main data: each thread loads its 8 columns straight from global memory, 16 consecutive columns per group, so each warp, two rows of a 16-wide block, reads two fully used 64-byte segments.
3. Then the left halo. The sample guards it with a predicate instead of a branch, `(baseX >= -i * ROWS_BLOCKDIM_X) ? d_Src[...] : 0`, so out-of-image columns become zeros without diverging the warp.
4. Then the right halo, the same way. The block has now loaded 160 columns to produce 128, which is 1.25 loads per output instead of the 17 an untiled 17-tap filter would issue: 13.6x fewer global load instructions.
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
*Conv2D uses a 16x16 block and, for byte-sized pixels, 8 outputs per thread. The kernel coefficients are staged alongside the pixels, so the window is read from shared memory too.*

**Predict:** With a 16x16 block and a 9x9 kernel, compare one output per thread against eight outputs per thread. How many input loads per output does the halo cost in each case?

*Answer:* One output per thread: the block owns a 16x16 tile and must load 24x24 = 576 inputs for 256 outputs, which is **2.25 loads per output**.

Eight outputs per thread: the block owns 128x16 and loads 136x24 = 3264 inputs for 2048 outputs, which is **1.59 loads per output**.

The halo is a perimeter, so widening the tile amortizes it. That is why CV-CUDA sets `kOutputs` to 8 for byte-sized pixel types: it is not about occupancy, it is about making the perimeter small relative to the area. At 5x5 the same two configurations give 1.56 and 1.29 loads per output.

**Animation: Global loads per output pixel**
1. Untiled: every output re-reads its whole window from global memory. 25, 81 and 17 loads per output pixel, most of them hitting data a neighbouring thread also wants.
2. Tiled, with the production block shapes: 1.29, 1.59 and 1.25 loads per output. All that is left is the halo. In load instructions that is 19x, 51x and 14x fewer; caches already catch some of the untiled reuse, so expect a real but smaller speedup, and the 9x9 RGBA8 tile is 13380 bytes, 27 percent of the 48 KB CV-CUDA budgets.

Not every filter needs a window of loads per pixel. A **box filter**, the plain mean over a $k \times k$ window, can be computed at a cost that does not depend on $k$, using an **integral image**, also called a summed-area table: $S(X, Y)$ is the sum of all pixels above and to the left of $(X, Y)$, built once with a running sum along the rows and then along the columns. OpenCV's documentation for `integral` gives the rule that the sum over any rectangle is four lookups, and notes that this "makes possible to do a fast blurring or fast block correlation with a variable window size".

$$
\sum_{x_1 \le x < x_2,\; y_1 \le y < y_2} I(x, y) = S(x_2, y_2) - S(x_1, y_2) - S(x_2, y_1) + S(x_1, y_1)
$$
*In words: the big rectangle up to the bottom-right corner, minus the strip to the left, minus the strip above, plus the top-left corner that was subtracted twice.*

At $k = 31$ a direct box blur costs 961 taps per pixel, a separable one 62, and the integral image 4 lookups and 3 additions whatever $k$ is; the lab in lesson 10 checks a 31x31 integral-image box against `cv2.blur` and matches it exactly, and NPP ships both a box filter and an integral-image function, so the scan rarely has to be written by hand. Two costs come with it: the table needs wide integers (a 1080p 8-bit image sums to as much as 529 million, so 32 bits), and building it is a prefix scan, a different parallel pattern from a stencil.

For very large general kernels the other route is the FFT, where convolution becomes a pointwise product of spectra; the signal processing basics course derives it. The convolution layers inside CNNs are a different problem, many channels and filters at once, which cuDNN treats as matrix multiplication: its [implicit GEMM algorithm](https://docs.nvidia.com/deeplearning/cudnn/backend/latest/api/cudnn-ops-library.html) "expresses the convolution as a matrix product without actually explicitly forming the matrix", and it adds Winograd algorithms as a faster path for small filters such as 3x3. Where small filter weights live (shared memory as here, or constant memory) is covered in the GPU memory hierarchy course.

> **key:** Tiling turns $k^2$ loads per output into roughly 1 plus halo, and the halo shrinks as the tile gets wider. Separability turns $k^2$ multiply-adds into $2k$ but adds a full intermediate write and read. Large windows want both; small windows on byte data often want tiling alone.

**Quiz:** A 16x16 block computing one output per thread stages a tile for a 9x9 filter. How large is the tile, and how much of it is halo?
A. 16x16 = 256 elements, no halo, because shared memory is indexed per thread
B. 25x25 = 625 elements, of which 369 are halo
C. 24x24 = 576 elements, of which 320 are halo: 2.25 loads per output
D. 32x32 = 1024 elements, rounded up to the warp size

*Answer:* C. 24x24 = 576 elements, of which 320 are halo: 2.25 loads per output. The tile is (16 + 9 - 1) square = 24x24 = 576 elements for 256 outputs, so 320 halo elements and 2.25 loads per output. Each dimension grows by k - 1 = 8, not k, because a radius-4 window needs 4 extra on each side.

**Quiz:** Your 9x9 Gaussian on 8-bit images is already tiled at 1.59 loads per output and measures close to the bandwidth limit. You rewrite it as two separable passes. What should you expect?
A. A 4.5x speedup, matching the reduction from 81 taps to 18
B. No change, because separability only affects arithmetic and arithmetic is free on a GPU
C. Possibly slower: the arithmetic drops 4.5x but the two passes add a full intermediate write and read to a kernel that was already bandwidth bound
D. A 2x speedup, one for each pass

*Answer:* C. Possibly slower: the arithmetic drops 4.5x but the two passes add a full intermediate write and read to a kernel that was already bandwidth bound. A bandwidth-bound kernel is paced by bytes, not flops. The single tiled pass moves about 1.59 reads plus 1 write per pixel; two separable passes move roughly 1.06 reads plus 1 write, twice, which is more total traffic. Separability pays when the window is large, when the element type is wide enough that the arithmetic matters, or when the intermediate can be kept on chip.

**Quiz:** A tracker needs a 51x51 box mean around every pixel of each frame. With an integral image built once per frame, what does each output pixel cost?
A. 2601 loads, one per window pixel
B. 102 loads, as a separable row pass then column pass
C. 51 loads, one running sum per row
D. 4 lookups and 3 additions, whatever the window size

*Answer:* D. 4 lookups and 3 additions, whatever the window size. The sum over any axis-aligned rectangle is S(x2, y2) - S(x1, y2) - S(x2, y1) + S(x1, y1), four lookups independent of k. 2601 is the direct 2-D window and 102 the separable version. The price is building the table, a prefix scan over the frame, and storing it in 32-bit integers.

## Lesson 9: Batching: why 32 launches lose to one

Everything so far assumed one big image. Real vision pipelines run many small ones: 32 crops at 224x224, a batch of detections to classify, a video's worth of thumbnails. At that size the operator stops being a bandwidth problem and becomes a launch problem.

Put numbers on it. Resizing a 256x256 RGB8 image down to 224x224 reads 196608 bytes (256 times 256 times 3) and writes 150528 (224 times 224 times 3), so 347 kB of traffic. At the 790 GB/s the best practices guide measures for an aligned copy on a V100, the kernel's memory work takes about **0.44 microseconds** (about 0.1 at an H100's 3.35 TB/s peak).

Now compare that with what a launch costs. NVIDIA's post introducing CUDA Graphs, a CUDA feature that records a sequence of launches once and replays it as one unit, measures a short kernel on the same class of device at 2.9 microseconds of execution but 9.6 microseconds per kernel when the host synchronizes after each launch (the CPU waits for the GPU to finish before it submits the next one), and 3.8 microseconds when launches are allowed to pipeline, the CPU queuing the next launch while the GPU runs. The exposed overhead is the per-kernel time minus the execution: 3.8 minus 2.9 is roughly 0.9 microseconds pipelined, and 9.6 minus 2.9 is 6.7 microseconds if you synchronize.

> **key:** The per-image resize kernel does 0.44 microseconds of memory work and carries 0.9 to 6.7 microseconds of launch overhead. The GPU is idle or draining for most of the wall clock, and no kernel tuning can recover it. The fix is one launch that covers the whole batch, which also fills the device: one 224x224 resize in 32x32 output blocks is only 49 blocks, fewer than a V100's 80 multiprocessors. When launches cannot be merged, the other fix is to record them once as a CUDA Graph and replay it, which the CPU and GPU co-scheduling course covers.

**Animation: Four images: four launches versus one**
1. One image, one launch. The host spends time submitting the work, then the kernel runs for 0.44 microseconds. Most of the elapsed time is not the kernel. Simplified model: 0.44 us is a bandwidth floor, and the overheads come from a different kernel.
2. Four images as four launches, pipelined so the host runs ahead. The GPU still gets only 0.44 microseconds of work per 1.34 microseconds of wall clock: the gaps are the launch cost showing through.
3. Synchronize after each launch and the overhead is fully exposed: 6.7 microseconds per image instead of 0.9, so two images take 14.3 microseconds and four would take about 29. Avoid per-image synchronization above all else.
4. One launch whose grid covers all four images: the overhead is paid once and the GPU runs 1.76 microseconds of back-to-back work. Same bytes, same arithmetic, half the time, and the saving grows with the batch.

Mechanically the batched kernel is the same kernel with one more grid dimension. CV-CUDA's var-shape resize launches `dim3 linGrid(DivUp(outMaxSize.w, blockSize.x * BILINEAR_NIX), DivUp(outMaxSize.h, blockSize.y), in.numImages())`: x and y tile the largest output in the batch, and **z is the image index**. Each thread reads its own image's width, height and base pointer out of a device-side array of per-image descriptors, so nothing about the batch needs to be uniform.

The same shape appears in Conv2D, whose grid is `DivUp(maxSize.w, ...) x DivUp(maxSize.h, ...) x numImages()`. Once the whole batch is one launch, the overhead is amortized across every image in it. As a model, N per-image launches cost N times the quantity kernel time plus overhead, while one batched launch costs N times the kernel time plus a single overhead: for 32 images at 0.9 microseconds of overhead, 32 times 1.34 is 42.9 microseconds against 32 times 0.44 plus 0.9, which is 15.0.

**Animation: Total time for N small resizes**
1. At the pipelined overhead of 0.9 microseconds, per-image launches cost 42.9 microseconds for 32 images while one batched launch costs 15.0: a 2.9x gap that is pure overhead, since both do identical work.
2. Synchronizing after each image pushes the overhead to 6.7 microseconds and the per-image curve to 228 microseconds for the same 32 images, 11x the batched 20.8. The batched curve barely moves: it pays the overhead once.
3. Now make the images big enough that each kernel runs 3 microseconds. The two curves nearly converge: batching matters in proportion to how small the per-image kernel is, which is why it is the key technique for small crops and almost irrelevant for 4K frames.

Variable shapes have one cost worth knowing. Because the grid's x and y dimensions are sized by the largest image, a batch with one big outlier launches blocks for every image as if it were that big, and the blocks that fall outside their own image exit at the bounds check.

For the var-shape bilinear configuration CV-CUDA uses for single-channel float images (an 8x32 thread block, 4 output columns per thread; 8-bit images take a packed kernel with a 32x4 block and the same z-per-image grid), a batch of one 1920x1080 image plus 31 crops of 224x224 launches a 60 x 34 x 32 grid. Each block covers 32 output columns (8 threads times 4) and 32 rows, so the large image needs 1920 over 32, which is 60, by 1080 over 32 rounded up, which is 34, and each crop needs 7 by 7; that gives 65280 blocks, of which only 3559 cover real pixels: 60 times 34 for the large image plus 31 times 49 for the crops.

94.5 percent of the blocks start and immediately retire. The same 32 images at a uniform 224x224 launch 1568 blocks with no waste. Empty blocks are cheap compared with a kernel launch, but 18x of them is not free, which is the argument for bucketing a batch by size.

**Animation: Blocks launched for a batch of 32**
1. A uniform batch of 32 crops at 224x224 launches a 7 x 7 x 32 grid: 1568 blocks, every one of them doing work.
2. Add one 1920x1080 image to the batch and the grid is sized by it. The blocks that cover real pixels still number only 3559, but 65280 are launched: the 61721 difference exit at their bounds check. Bucketing by size is what avoids this.

**Quiz:** A pipeline resizes 64 crops of 256x256 one at a time, synchronizing after each to check for errors. Measurements show the GPU busy about 6 percent of the time. What is the single best change?
A. Switch the interpolation from bilinear to nearest to halve the arithmetic
B. Increase the block size so each kernel has more parallelism
C. Use pinned host memory for the output buffers
D. Batch all 64 crops into one launch and synchronize once at the end

*Answer:* D. Batch all 64 crops into one launch and synchronize once at the end. At 0.44 microseconds of kernel work against 6.7 microseconds of exposed launch overhead, utilization near 6 percent is exactly what the model predicts. Removing 63 launches and 63 synchronizations attacks the dominant term, and one launch of 64 crops also gives the device enough blocks to fill it. Interpolation arithmetic and block size are irrelevant when the kernel is not the bottleneck, and pinned memory addresses host transfers, not launch overhead.

**Quiz:** In a var-shape batch, the grid's x and y dimensions are sized from the largest image. What follows?
A. Blocks are launched for every image as if it were the largest, so a single outlier makes most blocks exit immediately at the bounds check
B. Smaller images are padded to the largest size before the kernel runs
C. The kernel must be launched once per distinct image size
D. Each image gets its own grid, so there is no waste

*Answer:* A. Blocks are launched for every image as if it were the largest, so a single outlier makes most blocks exit immediately at the bounds check. z indexes the image and x and y tile the largest output, so every image's slice of the grid is as wide as the biggest one. For one 1920x1080 image among 31 small crops that is 65280 blocks launched against 3559 useful ones. No padding happens and the launch stays single: the waste is empty blocks, which is why batches are usually bucketed by size.

**Quiz:** Which of these pipelines gains the least from batching its image operators?
A. 256 thumbnails at 64x64, resized and color converted
B. A batch of 48 detection crops at 112x112 being normalized
C. Two 4K frames per step, each getting a 9x9 blur
D. A batch of 32 crops at 224x224 being resized to 160x160

*Answer:* C. Two 4K frames per step, each getting a 9x9 blur. A 9x9 blur on a 4K RGB8 frame moves about 50 MB and needs about 63 microseconds even at the 790 GB/s used in this lesson, so a launch overhead of a few microseconds is a rounding error. The other three all have per-image kernels in the microsecond range or below, where overhead dominates. Batching pays in proportion to how small each per-image kernel is.

## Lesson 10: Build it: NumPy references, OpenCV checks and Metal kernels

A GPU image kernel is only as right as the thing it is tested against. This lab builds that thing first: small NumPy reference implementations of the operators in this course, checked against OpenCV, and then GPU kernels checked against the references. Everything below was run with Metal, Apple's GPU programming interface, so CUDA code appears only for reference, labelled not run.

The tools: NumPy for references, the OpenCV Python package (`cv2.__version__` reports 5.0.0) as the comparison library, and a Swift program that compiles Metal Shading Language source at run time for the GPU part. Pillow and torchvision were not installed, so Pillow's resampler is reproduced from its `Resample.c` as in lesson 3.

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
*Part 1: lesson 2's resize and lesson 4's inverse-mapped warp in NumPy. The reflect101 fold handles overhangs shorter than the image, enough for this test. warpPerspective adds a divide by the third row.*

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
*Output: bilinear max 1; warpAffine replicate max 1, reflect101 max 1; box 5x5 max 0; box 31x31 max 0. The integral-image box is lesson 8's constant-cost blur.*

Read the differences before trusting them. A maximum of 1 level on the interpolating operators is expected, not a bug: OpenCV's `resize.cpp` stores 8-bit bilinear weights as integers with `INTER_RESIZE_COEF_BITS=11`, so its weights are multiples of 1/2048 where the reference uses float64, and about 18 percent of the 224x126 outputs land on the other side of a rounding boundary. The box filter sums integers, so the integral image matches exactly. A second script did the same for lesson 6 and 7's color conversion and lesson 8's Gaussian: a 5x5 Gaussian computed directly and as two separable passes agreed to 1e-13, both within 1 level of `cv2.GaussianBlur`; and an NV12 frame converted with the BT.601 limited-range inverse matched `cv2.COLOR_YUV2RGB_NV12` within 1.

**Animation: Largest difference from OpenCV, 8-bit levels**
1. References that implement the same convention as OpenCV: every operator within 1 level, the residue of OpenCV's fixed-point weights. The last two bars are filled in the next scene.
2. The same NV12 frame decoded with the wrong standard differs by up to 52 levels, and with the wrong range by up to 20. A tolerance of 1 or 2 levels separates fixed-point noise from a convention bug.

The reference also reproduces lesson 3's disagreement on demand. Shrinking the same random image from 480x270 to 224x126, Pillow's support-scaled bilinear and the 2-tap bilinear above differ by up to 131.7 levels. Enlarging it to 700x400, they agree to the last bit, because the tent is not stretched (support 1) when $s < 1$. A test suite that only checks upscales would never see the difference.

Part 3 moves to the GPU. The Metal kernel below is lesson 2's resize with one change from lesson 9: the grid's third dimension is the image index, so one dispatch resizes a whole batch. The host is a short Swift program that calls `makeLibrary(source:)` to compile the shader text at run time, fill shared buffers, dispatch and read the results back for the NumPy comparison.

```
// Metal Shading Language, compiled at run time by the Swift host. Run on an Apple GPU.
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
*32 float images, 256x256 to 224x224. Against the NumPy reference the largest difference was 0.30 on values from 0 to 10000, float32 rounding. The texture-sampler variant of lesson 5 is the one that differed by 20.67.*

Then the batching experiment of lesson 9, with Metal's units of submission. Metal does not launch kernels one at a time from the CPU: work is encoded into a command buffer, committed, and the CPU may wait for it. Three ways to resize the same 32 images, 25 repetitions, median of the last 20, timed on the CPU around commit and wait:

1. One command buffer per image, each committed and waited for, the per-image synchronization of lesson 9.
2. 32 dispatches encoded into one command buffer, one wait.
3. One dispatch whose grid depth is 32, one wait.

**Animation: Resize 32 images 256 to 224 with Metal (wall time, us)**
1. First run: 5379 us with a wait per image, 335 us with all dispatches in one command buffer, 239 us as a single 3-D dispatch. GPU time of the 3-D buffer was 67.6 us; one per-image buffer took 7.2 us of GPU time.
2. A second run of the same program: 5966, 377 and 252 us (68.9 us of GPU time). Reruns gave 5709/392/276, 6531/352/268 and 6281/460/299 us: variation reaches about a third, and the gaps stay 14 to 24x.

The shape matches lesson 9, and the numbers are a Metal GPU's, not the V100's. Waiting for each image costs about 170 to 200 us of round trip (5379 / 32 = 168 us in the first run, up to 204 us in reruns), far more than the 6.7 us per synchronized kernel in NVIDIA's CUDA Graphs post, because a Metal command buffer commit and completion wait is a heavier operation than a CUDA kernel launch: do not compare the two APIs from these numbers. Encoding all 32 dispatches into one buffer recovers most of the loss, and folding the batch into the grid saves the rest. Even the best case spends 239 to 299 us of wall time on 68 to 98 us of GPU work across runs, the fixed cost of one commit and wait, which is the overhead that pipelining several batches hides.

The same experiment on an NVIDIA GPU would use CV-CUDA's var-shape resize, NPP, or OpenCV's CUDA module; the next block shows the OpenCV call.

```
// OpenCV CUDA module (opencv_contrib cudawarping), signature from cudawarping.hpp. Not run.
// "INTER_NEAREST , INTER_LINEAR , INTER_CUBIC , and INTER_AREA are supported."
void cv::cuda::resize(InputArray src, OutputArray dst, Size dsize, double fx = 0, double fy = 0,
                      int interpolation = INTER_LINEAR, Stream& stream = Stream::Null());

cv::cuda::GpuMat d_src(frame), d_dst;
cv::cuda::Stream s;
cv::cuda::resize(d_src, d_dst, cv::Size(224, 224), 0, 0, cv::INTER_AREA, s);  // area for shrinking
s.waitForCompletion();                                                         // one wait per batch, not per image
```
*Test it exactly like the Metal kernel: download d_dst, compare with the NumPy reference within a stated tolerance, and time per-image waits against one wait per batch.*

> **tip:** A test plan that catches the bugs in this course: compare against a float reference with a tolerance tied to the library's fixed point (1 or 2 levels for 8-bit); include odd sizes, s = 1, exactly 2x, an upscale and a large shrink; test every border mode on a rotation large enough to reach past the edge; and decode a frame whose standard and range you know.

**Quiz:** Your new GPU bilinear resize differs from cv2.resize by exactly 1 level on about 18 percent of 8-bit output pixels and never by more. What should you conclude?
A. Nothing is wrong: OpenCV rounds its 8-bit weights to 1/2048, so outputs near a rounding boundary land on either side
B. The half-pixel offset is missing, because the error is systematic
C. The kernel is reading the row padding
D. The border mode differs, because errors of 1 level only occur at the edges

*Answer:* A. Nothing is wrong: OpenCV rounds its 8-bit weights to 1/2048, so outputs near a rounding boundary land on either side. The reference in this lab shows the same pattern against OpenCV: max 1, on about 18 percent of the 224x126 outputs, from INTER_RESIZE_COEF_BITS = 11 fixed-point weights. A missing half-pixel offset shifts the image and produces errors of many levels at every edge in the content; reading padding shears whole rows.

**Quiz:** In one run (reruns varied by up to a third), one command buffer per image with a wait took about 5400 us for 32 images, and one 3-D dispatch took about 240 us, of which about 68 us was GPU time. What does the remaining 170 us or so of the 3-D case represent?
A. The kernel running slower because of the extra grid dimension
B. The fixed cost of committing one command buffer and waiting for it to complete, paid once instead of 32 times
C. Copying the 32 images to the GPU
D. Compiling the Metal shader

*Answer:* B. The fixed cost of committing one command buffer and waiting for it to complete, paid once instead of 32 times. The GPU time of the batched buffer is about 68 us; the rest is submission and completion overhead, about the same as one per-image round trip (5379 / 32 = 168 us). The buffers use shared memory, so there is no copy, and the shader was compiled once before timing started.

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
