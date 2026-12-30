# CUTLASS and CuTe: tiling GEMMs across the GPU memory hierarchy

How CUTLASS reaches near-peak GEMM: CTA, warp and MMA tiles, the CuTe layout algebra, swizzles, TiledMMA and TiledCopy, and pipelines from Ampere cp.async to Hopper TMA and Blackwell TMEM.

GPU and accelerators · Advanced · 11 lessons · about 175 minutes · https://devdump.katkode.com/courses/cutlass-cute

Why it matters: CUTLASS tiles GEMMs across the memory hierarchy to hit peak compute.

Prerequisites: [GPU memory hierarchy and coalescing](https://devdump.katkode.com/courses/gpu-memory-hierarchy-coalescing.md), [Roofline model and GPU bandwidth measurement](https://devdump.katkode.com/courses/roofline-model.md)

## What you will learn

- Compute the arithmetic intensity of a GEMM tile and explain why CUTLASS tiles at CTA, warp and instruction level
- Evaluate a CuTe layout Shape:Stride at 1-D, 2-D and hierarchical coordinates
- Use composition, zipped_divide, local_tile and local_partition to reason about who owns which element
- Compute coalesce, complement, products and right inverses of small layouts and check them in Python
- Explain how Swizzle<3,4,3> removes bank conflicts and why TMA and the MMA descriptors must use the same swizzle
- Trace the Ampere cp.async mainloop, the Hopper TMA pipeline with multicast and the Blackwell TMEM pipeline
- Compute stage counts, waves, accumulators per thread and stream-K splits, and choose tile shapes and schedules
- Verify a CuTe kernel's partitioning on a CPU, then measure TFLOP/s on a GPU and explain the winners

## Lesson 1: Why a fast GEMM is a hierarchy of tiles

A GEMM computes $C = \alpha AB + \beta C$ with $A$ of size $M \times K$, $B$ of size $K \times N$ and $C$ of size $M \times N$. The name comes from the Basic Linear Algebra Subprograms (BLAS) library: GE for a general matrix (no symmetric or triangular structure assumed) and MM for matrix-matrix multiply. $\alpha$ and $\beta$ are plain scalars: with $\beta = 0$ it is just $C = AB$, and with $\beta = 1$ it adds $AB$ onto what $C$ already holds. It does $2MNK$ floating point operations (one multiply and one add per term) but touches only $MK + KN + MN$ elements. For $M=N=K=4096$ that is about 137 billion operations on about 50 million elements: in principle each element can be reused thousands of times.

From the roofline course you know the catch: a kernel only gets that reuse if the data actually stays in fast memory between uses. Otherwise it is pinned under the memory-bandwidth roof.

Recall the naive kernel from the memory hierarchy course's tiled matrix multiply: one thread per output element, each thread walks a row of $A$ and a column of $B$ straight from global memory. Every multiply-add (2 operations) needs one element of $A$ and one of $B$. In FP16 (2 bytes per element) that is 4 bytes per 2 operations, an arithmetic intensity of **0.5 FLOP per byte**. Neighbouring threads load the same values again and again, and nothing is kept on chip on purpose.

**Predict:** Suppose a thread block instead copies a $b \times b_K$ slice of $A$ and a $b \times b_K$ slice of $B$ into shared memory and computes a full $b \times b$ block of $C$ from them. How does the arithmetic intensity of that step grow with the tile edge $b$?

*Answer:* It grows **linearly** with $b$. The step loads $(b + b)\,b_K$ elements but performs $2\,b \cdot b \cdot b_K$ operations, because every loaded element of $A$ is reused across all $b$ columns of the $C$ tile and every element of $B$ across all $b$ rows. In FP16 the intensity is $2b^2 b_K / (2b\,b_K \cdot 2) = b/2$ FLOP per byte: 32 for $b=64$, 64 for $b=128$. The $b_K$ depth cancels out, so it only sets how much data each step stages.

To write this for any tile shape, give the tile three sizes: $b_M$ rows and $b_N$ columns of $C$, and a depth $b_K$ along the shared $K$ dimension. One step brings in a $b_M \times b_K$ slice of $A$ and a $b_K \times b_N$ slice of $B$, that is $b_K$ elements for each of the $b_M + b_N$ rows and columns, $s$ bytes each, and does $2\,b_M b_N b_K$ operations on them. Divide the operations by the bytes and $b_K$ cancels. CUTLASS calls the thread block that computes one such tile a CTA (cooperative thread array), the name used by NVIDIA's PTX instruction set (the virtual assembly language that CUDA C++ compiles to).

$$
I_{\text{tile}} = \frac{2\,b_M\,b_N\,b_K}{(b_M + b_N)\,b_K \cdot s} = \frac{2\,b_M\,b_N}{(b_M + b_N)\,s}
$$
*Arithmetic intensity of one CTA tile step, counting only the A and B bytes it brings in from global memory: $2 b_M b_N b_K$ operations over $b_K$ elements for each of the $b_M + b_N$ rows of A and columns of B, so $b_K$ cancels. s is bytes per element (2 for FP16).*

**Animation: Tile arithmetic intensity grows with tile size**
1. Naive kernel: 0.5 FLOP per byte in FP16, whatever the problem size, counting every load as a trip to global memory. It lives deep under the bandwidth roof.
2. Square FP16 tiles: 64x64 gives 32 FLOP per byte, 128x128 gives 64. Doubling both tile edges doubles the reuse.
3. A 256x128 tile reaches about 85 FLOP per byte. The curve flattens: widening only one side helps less than growing both.
4. FP32 inputs (4 bytes) halve every value. Smaller data types make the same tile more compute bound.

Big tiles are not free. A tile has to fit in shared memory, its accumulators (the running sums of its $C$ elements, which build up over the whole $K$ loop and are written out only at the end) have to fit in registers, and a tile that is too big leaves too few tiles to keep every SM busy. CUTLASS (CUDA Templates for Linear Algebra Subroutines, NVIDIA's open-source C++ template library for GEMM and related kernels) answers with a **hierarchy**: the same blocking idea is applied once per level of the memory hierarchy, and each level matches a level of parallelism in the hardware. At the bottom, each Tensor Core MMA instruction computes $D = AB + C$ on one small fixed-size tile, and the piece of a tile that one thread holds in its registers is called a **fragment**.

**Animation: The CUTLASS GEMM hierarchy**
1. Each CTA (thread block) owns one tile of C and loops over K, copying a slice of A and B from global into shared memory per step.
2. Inside the CTA, each warp loads its part of the shared tile into registers. Shared memory is read many times, global memory once per step.
3. Each warp issues a grid of small Tensor Core MMA instructions over its register fragments, accumulating in registers.
4. After the K loop, the epilogue applies alpha and beta (and any fused elementwise op) and writes the tile out with coalesced stores.

The CUTLASS documentation writes the whole structure as one loop nest. The outer two loops are parallel across CTAs (the grid launch), the `cta_k` loop is the **mainloop** whose iterations are pipeline stages, and the inner loops over warps and MMA instructions are fully unrolled at compile time. Each mainloop iteration consumes one **k-tile**: the $b_M \times b_K$ slice of A and the $b_K \times b_N$ slice of B for the next step along K. Lessons 7 and 8 show how consecutive iterations overlap as pipeline stages.

```
for (cta_n = 0; cta_n < GemmN; cta_n += CtaTileN)          // parallel: CTAs
  for (cta_m = 0; cta_m < GemmM; cta_m += CtaTileM)
    for (cta_k = 0; cta_k < GemmK; cta_k += CtaTileK)      // mainloop: one stage
      for (warp_n ...; warp_m ...)                          // parallel: warps
        for (warp_k = 0; warp_k < CtaTileK; warp_k += WarpTileK)
          for (mma_k ...; mma_n ...; mma_m ...)             // unrolled MMAs
            mma_instruction(d, a, b, c);                     // Tensor Cores
```
*Condensed from the loop nest in CUTLASS's Efficient GEMM in CUDA document.*

Concretely, for $M=N=K=4096$ with a $128 \times 128$ CTA tile there are $32 \times 32 = 1024$ output tiles, so 1024 CTAs. With $b_K = 64$, each CTA runs $4096 / 64 = 64$ mainloop iterations.

> **key:** Every level of the hierarchy does the same thing: stage a tile in a faster, smaller memory and reuse it across as many math operations as the capacity of that memory allows. Tile shapes are the main tuning knobs of a CUTLASS GEMM.

> **warn:** Intensity per tile is not the whole story. Two CTAs that share a row of tiles both read the same slice of A, and the L2 cache may serve the second read. CUTLASS's threadblock rasterization (swizzling the CTA launch order: remapping launch indices to tile coordinates so that CTAs running at the same time cover a compact patch of tiles rather than one long row) exists to make that L2 reuse more likely.

**Quiz:** A kernel uses 128x128 CTA tiles in FP16 and is still memory bound. Which change raises the tile's arithmetic intensity against global memory?
A. Growing the tile to 256x128
B. Doubling bK from 32 to 64 while keeping 128x128
C. Launching more threads per CTA with the same tile
D. Switching the inputs from FP16 to FP32

*Answer:* A. Growing the tile to 256x128. Intensity is 2 bM bN / ((bM + bN) s). bK cancels out, thread count does not appear, and FP32 doubles s, halving intensity. 256x128 raises it from 64 to about 85 FLOP per byte, as long as shared memory and registers can hold it.

**Quiz:** For M = N = 4096, K = 4096 and a 128x128x64 CTA tile, how many mainloop iterations does each CTA execute?
A. 32
B. 1024
C. 64
D. 4096

*Answer:* C. 64. The mainloop walks K in steps of bK: 4096 / 64 = 64 k-tiles. 1024 is the number of CTAs (32 x 32 output tiles), not iterations per CTA.

## Lesson 2: CuTe layouts: shape and stride as an index function

Every level of the hierarchy needs index math: which global address holds element $(m,k)$ of this CTA's tile, which shared memory slot it goes to, which thread holds which accumulator. CUTLASS 2.x wrote that math into many hand-built iterator classes. CUTLASS 3.0 replaced them with one vocabulary type from its core library **CuTe**, a set of C++ templates for describing and transforming layouts of data and threads: the `Layout`.

A CuTe `Layout` is a pair (`Shape`, `Stride`), written `Shape:Stride`. It is a function from coordinates to an integer index. Each entry of the shape is a **mode**, one dimension with its size, and the stride says how far the index jumps when that mode's coordinate goes up by one. For a coordinate $(i, j)$ the index is the inner product of the coordinate with the stride:

- `(4,2):(1,4)` sends $(i,j)$ to $i + 4j$: a 4x2 column-major matrix.
- `(4,2):(2,1)` sends $(i,j)$ to $2i + j$: the same 4x2 shape, row-major.

The docs avoid the words row- and column-major: *majorness is simply which mode has stride 1*. CUTLASS names a layout after that mode: an $(M,K)$ tile with stride 1 along M is **M-major**, and with stride 1 along K it is **K-major**.

$$
\text{index}(c_0, c_1, \ldots) = \sum_k c_k \, d_k \qquad \text{for Shape } (s_0, s_1, \ldots) \text{ and Stride } (d_0, d_1, \ldots)
$$
*The index is a sum over modes of coordinate times stride: $c_k$ is the coordinate in mode $k$, from 0 to $s_k - 1$, and $d_k$ is that mode's stride.*

**Animation: Same 4x2 shape, three different layouts**
1. (4,2):(1,4). Moving down a column adds 1, moving right adds 4. Stride 1 is in mode 0, so this is column-major (M-major).
2. (4,2):(2,1). Same coordinates, different strides: moving right adds 1, so mode 1 is the contiguous one (row-major).
3. ((2,2),2):((4,1),2). Mode 0 is itself a 2x2 shape: rows 0 and 1 are 4 apart, and rows 2 and 3 repeat that pair shifted by 1. Still a 4x2 matrix, but neither row- nor column-major.

That last layout is **hierarchical**: a mode of the shape can itself be a tuple. You still index it with an ordinary 2-D coordinate $(m, n)$, with $m$ from 0 to 3. CuTe first splits $m$ inside the nested shape `(2,2)` in **colexicographic** order (the leftmost sub-coordinate varies fastest), then takes the inner product with the nested stride.

Colexicographic order also gives every layout a 1-D coordinate. For shape `(3,(2,3))` the integer 16 becomes the 2-D coordinate $(1, 5)$ and then the **natural coordinate** $(1,(1,2))$, which has one entry per leaf of the nested shape. With stride `(3,(12,1))` the index is $1 \cdot 3 + 1 \cdot 12 + 2 \cdot 1 = 17$. This is exactly what `crd2idx` (coordinate to index) computes, and it is why the docs say *layouts are functions from integers to integers*.

**Animation: Evaluating (3,(2,3)):(3,(12,1)) at coordinate 16**
1. Start from the 1-D coordinate 16. Any layout accepts a single integer for the whole domain.
2. Mode 0 has size 3: 16 mod 3 = 1 is the row coordinate, and 16 / 3 = 5 is left for the nested mode.
3. The nested mode (2,3) splits 5 colexicographically: j = 5 mod 2 = 1, k = 5 / 2 = 2. Natural coordinate (1,(1,2)).
4. Inner product with stride (3,(12,1)): 3 + 12 + 2 = 17, matching the crd2idx example in the CuTe docs.

Two more terms you will see everywhere:

- `size(L)` is the size of the domain (the product of the shape). `cosize(L)` is $L(\text{size}-1)+1$, the length of array you need so every index is valid: with non-negative strides the largest index comes from the last coordinate, and the array needs one slot past it. CuTe sizes shared memory buffers with `cosize`.
- Shapes and strides may mix **static** integers (written `_8`, known at compile time) and dynamic ones. Static layouts let the compiler fold all of this index math into constants. CuTe prints static values with the underscore, so `(_4,_2):(_1,_4)` is the layout this course writes as `(4,2):(1,4)`.

```
// CuTe C++
auto a = make_layout(make_shape(Int<4>{}, Int<2>{}));                 // (_4,_2):(_1,_4)
auto b = make_layout(make_shape(Int<4>{}, Int<2>{}), LayoutRight{});  // (_4,_2):(_2,_1)
int i = a(1, 1);   // 1*1 + 1*4 = 5

# CuTe DSL (Python), same concept
@cute.jit
def demo():
    L = cute.make_layout((4, 2), stride=(1, 4))
    print(L)
```
*The default stride (LayoutLeft) is the exclusive prefix product of the shape: each mode's stride is the product of the sizes of the modes before it, so (4,2) gets (1,4), a generalized column-major. The Python CuTe DSL (domain-specific language) in CUTLASS 4 exposes the same layouts.*

> **key:** A layout is just a function: coordinate in, integer offset out, computed as an inner product with the strides. Everything else in CuTe (tiling, partitioning across threads, MMA operand maps) is built by combining such functions.

> **warn:** A CuTe layout is not limited to row- or column-major, and the index it returns is in elements of whatever it is applied to, not bytes. The same function can index global memory, shared memory, registers, or even map thread ids to coordinates.

**Quiz:** What index does the layout (2,(2,2)):(4,(2,1)) give for the 2-D coordinate (1,2)?
A. 6
B. 5
C. 10
D. 3

*Answer:* B. 5. The column coordinate 2 splits in the nested shape (2,2) as (0,1). The natural coordinate is (1,(0,1)), so the index is 1 x 4 + 0 x 2 + 1 x 1 = 5. The CuTe docs print this layout as rows 0 2 1 3 and 4 6 5 7.

**Quiz:** Which layout describes a K-major 128x64 tile of A (shape (M,K))?
A. (128,64):(1,128)
B. (128,64):(1,1)
C. (64,128):(1,64)
D. (128,64):(64,1)

*Answer:* D. (128,64):(64,1). K-major means stride 1 in the K mode. (128,64):(64,1) moves by 1 along K and by 64 along M. (128,64):(1,128) is M-major, and stride (1,1) maps different elements to the same index.

## Lesson 3: Layout algebra: composition, tiling and partitioning

A GEMM kernel keeps asking the same two questions: *which tile does this CTA own?* and *which elements of that tile does this thread own?* CuTe answers both with a small algebra on layouts, built from one core operation: **composition**.

Because layouts are functions, they compose: $R = A \circ B$ means $R(c) = A(B(c))$. The surprising fact the CuTe docs highlight is that the result is again a `Layout`, and its shape is compatible with $B$: it accepts exactly the coordinates $B$ accepts. So $B$ chooses *which* elements and in what order, and $A$ says *where they live*.

**Animation: Composing A = (6,2):(8,2) with B = (4,3):(3,1)**
1. B = (4,3):(3,1) is a row-major 4x3 layout, so walking i down its first mode yields 0, 3, 6, 9.
2. Feed each B(i) into A = (6,2):(8,2). For example B(1) = 3 is A's coordinate (3,0), so the index is 24.
3. All 12 values match the single layout R = ((2,2),3):((24,2),8). Composition produced a new layout, not a lookup table.

Tiling is composition with a **tiler**, a layout $B$ that picks out the elements of one tile, plus a **complement** (the layout of the elements a tiler did *not* pick, which is the layout of the repeated tiles). `logical_divide(A, B)` returns two modes: the elements one tile picks, and the layout of all the tiles. The convenience form `zipped_divide` groups them as ((tile modes), (rest modes)), so a tile is selected by indexing the rest mode. For example, `complement(4:2, 24)` is `(2,3):(1,8)`: the tiler 4:2 touches 0, 2, 4 and 6, the mode 2:1 fills the holes in between, and 3:8 repeats that block of 8 three times. Lesson 4 derives it step by step.

**Animation: zipped_divide of an 8x12 tensor by a 4x4 tiler**
1. Each cell shows which tile it lands in. Tiling 8x12 by 4x4 gives a rest mode of shape (2,3): six tiles, numbered colexicographically.
2. local_tile (inner partition) keeps the tile mode and fixes the rest coordinate. A CTA with coordinate (1,2) gets tile 5, a 4x4 view of the original tensor.
3. local_partition (outer partition) does the opposite: fix a position inside the tile, keep the rest mode. Thread 0 gets element (0,0) of every tile, 6 elements, 4 apart in each direction.

```
Tensor mA = make_tensor(ptr, make_shape(M, K), dA);              // (M,K)
auto cta_tiler = make_shape(Int<128>{}, Int<128>{}, Int<8>{});  // (BLK_M,BLK_N,BLK_K)
auto cta_coord = make_coord(blockIdx.x, blockIdx.y, _);          // keep all k-tiles
// zipped_divide by (BLK_M,BLK_K), then slice the rest mode with (m, _)
Tensor gA = local_tile(mA, cta_tiler, cta_coord, Step<_1, X,_1>{}); // (BLK_M,BLK_K,k)
// split the CTA tile across 32x8 threads, one element per thread per repeat
Tensor tAgA = local_partition(gA, tA, threadIdx.x);              // (THR_M,THR_K,k)
```
*From the CuTe sgemm_1 tutorial (sgemm is the BLAS name for single-precision GEMM). The Step marks the tiler's N mode with X, which projects it away: A has no N mode, so it is tiled by (BLK_M, BLK_K) only.*

The most general partitioner is a **thread-value (TV) layout**: a layout from (thread id, value id) to coordinates of the tile. Compose the data tensor with it, then slice the thread mode with `threadIdx.x`. The docs' example maps 8 threads x 4 values onto a 4x8 tile with `((2,4),(2,2)):((8,1),(4,16))`.

**Animation: A TV layout: who owns each element of a 4x8 tile**
1. Thread id per element for the TV layout ((2,4),(2,2)):((8,1),(4,16)). Each thread owns two pairs of neighbours in its row.
2. Thread 3 owns 4 values: (1,2), (1,3), (1,6), (1,7). Composition hands it exactly these, in its own value order.
3. Value id per element. V0 and V1 are adjacent, V2 and V3 are 4 columns later: the value mode encodes the per-thread register order an instruction expects.

> **key:** Composition reshapes, divide tiles, slicing selects. local_tile picks a CTA's tile, local_partition or a TV layout picks a thread's share, and both are just layout algebra applied to the same tensor.

> **tip:** CuTe's naming convention reads right to left: `tAsA` means partitioning pattern `tA` applied to tensor `sA`. The tensor's own prefix names its memory: `g` for global, `s` for shared and `r` for registers. Applying the same pattern to `gA` and `sA` guarantees the copy `copy(tAgA, tAsA)` moves corresponding elements, even though the two layouts differ.

**Quiz:** In the CuTe GEMM tutorial, a CTA calls local_tile(mA, tiler, coord) and each thread then calls local_partition(gA, tA, threadIdx.x). What does each call keep?
A. local_tile keeps the tile mode and slices the rest; local_partition slices the tile mode and keeps the rest
B. Both keep the tile mode
C. local_tile keeps the rest mode; local_partition keeps the tile mode
D. Both keep the rest mode

*Answer:* A. local_tile keeps the tile mode and slices the rest; local_partition slices the tile mode and keeps the rest. local_tile (inner partition) indexes the rest mode with the CTA coordinate and keeps one whole tile. local_partition (outer partition) indexes inside the tile with the thread index and keeps the repeats, so a thread gets one element per repeat of the thread tile.

**Quiz:** You compose a data tensor A with B and get R = A o B. Which property does the CuTe documentation guarantee?
A. R has the same shape as A
B. R is always injective
C. R(i) = A(B(i)) for all i in B's domain, and R accepts B's coordinates
D. R has the same strides as B

*Answer:* C. R(i) = A(B(i)) for all i in B's domain, and R accepts B's coordinates. Composition's post-conditions are compatible(B, R) and R(i) == A(B(i)). B defines the domain, so R takes B's coordinates; A defines where those land.

## Lesson 4: More layout algebra: coalesce, complement, products and inverses

Walk the layout `(2,4):(1,2)` with a 1-D coordinate: 0 gives index 0, 1 gives 1, 2 gives 2, and so on up to 7. As a function it is the same as `8:1`, one run of 8 contiguous elements. CuTe's **coalesce** finds that simpler form.

Lesson 3 built tiling and partitioning from composition. The copy and MMA machinery of the next lessons quietly relies on four more operations: **coalesce**, **complement**, **products** and **inverses**. Each is again a function from integers to integers, so each can be checked by evaluating it at every coordinate, which is what this lesson does in plain Python on a CPU.

**coalesce** keeps the size and the function and drops structure. Flatten the layout and merge neighbouring modes left to right with three rules from the CuTe docs:

- a mode of size 1 disappears, whatever its stride;
- `s0:d0` followed by `s1:(s0*d0)` merges into `(s0*s1):d0`, because the second stride continues exactly where the first mode ends;
- otherwise both modes stay.

So `(2,(1,6)):(1,(6,2))` becomes `12:1` (the docs' example). Coalesce never reorders modes: the row-major `(4,2):(2,1)` stays as it is, since its second stride 1 is not 4 x 2. Fewer modes mean fewer divisions and remainders when an index is computed at run time, and if the first mode of a coalesced layout has stride 1, its size counts the leading elements that are contiguous in memory, which matters for vector copies below.

**Predict:** Coalesce two layouts by hand: `((2,2),3):((1,2),4)` and `(2,(3,2)):(1,(4,2))`. Which one collapses to a single mode?

*Answer:* The first. Flattened it is `(2,2,3):(1,2,4)`: 2:1 then 2:2 merge into 4:1 (2 x 1 = 2), then 3:4 merges into 12:1 (4 x 1 = 4). The second flattens to `(2,3,2):(1,4,2)`: 2 x 1 = 2 is not 4, and 3 x 4 = 12 is not 2, so nothing merges and it stays `(2,3,2):(1,4,2)`. The code below prints both results.

**complement(A, M)** is the layout of the elements A does *not* touch, up to size M: the layout of the repetitions of A. Its strides are positive and increasing (so it is unique), its image meets A's image only at 0, and A followed by its complement covers at least M cells.

Work `complement(4:2, 24)`. The tiler 4:2 touches 0, 2, 4, 6. The hole just above each element is filled by a mode `2:1` (shift by one). Those two modes cover a block of 8 cells, and repeating the block with `3:8` reaches 24. Result: `(2,3):(1,8)`, as in the docs. The algorithm: sort A's modes by stride; for each mode append (stride / covered) : covered, then set covered = shape x stride; finally append ceil(M / covered) : covered and coalesce.

**Animation: complement(4:2, 24) = (2,3):(1,8) on 24 cells**
1. The tiler 4:2 touches cells 0, 2, 4 and 6 (copy 0). Its image has holes at 1, 3, 5 and 7, and nothing at all past 7.
2. The first complement mode 2:1 fills the holes: shifting 4:2 by 1 gives copy 1 at 1, 3, 5, 7. Together they cover a block of 8 cells.
3. The second mode 3:8 repeats that block 3 times, reaching 24 cells. Every cell is covered exactly once, so (4:2, (2,3):(1,8)) is a bijection onto 0 to 23.

$$
A \oslash B = A \circ (B, B^{*}) \qquad A \otimes B = (A,\; A^{*} \circ B)
$$
*The CuTe docs define logical_divide and logical_product from three operations only: concatenation, composition and complement. $B^{*}$ is the complement of the tiler B up to size(A); $A^{*}$ is the complement of A up to size(A) x cosize(B).*

Divide splits a layout into the tile and the rest. **logical_product(A, B)** goes the other way: it reproduces A according to B, so mode 0 is A and mode 1 is B with every element replaced by a disjoint copy of A. The docs' 1-D example `logical_product((2,2):(4,1), 6:1)` gives `((2,2),(2,3)):((4,1),(2,8))`, the same layout as their 1-D divide example.

For matrices you want the rows of A combined with the rows of B and the columns with the columns. **blocked_product** and **raked_product** are the rank-sensitive versions that do this regrouping: blocked keeps each copy of A contiguous, raked interleaves the copies (a cyclic distribution).

**Animation: blocked versus raked product: tile id per cell, rows 0 to 4**
1. blocked_product of a 2x5 row-major tile (2,5):(5,1) over a 3x4 column-major grid (3,4):(1,3): a 6x20 layout (row 5, not drawn, repeats row 4). Each cell shows which of the 12 tile copies it belongs to; copy 0 is the top-left 2x5 block.
2. The result is ((2,3),(5,4)):((5,10),(1,30)); CuTe coalesces mode 0 and prints the same function as (6,(5,4)):(5,(1,30)). Tile copies are numbered down the grid first (0, 1, 2), because the grid layout is column-major.
3. raked_product puts the grid mode first inside each result mode: ((3,2),(4,5)):((10,5),(30,1)). Copy 0 is now spread every 3rd row and every 4th column (row 5 repeats row 2): a cyclic distribution.
4. Read it as threads: if copies are threads, raked gives each thread elements spread across the whole tile, and neighbouring elements belong to neighbouring threads.

Products are how CuTe builds thread-value layouts. `make_tiled_copy(atom, thr_layout, val_layout)` in `copy_atom.hpp` first computes `raked_product(thr_layout, val_layout)`, a map from each (m,n) of the tile to the pair (thread, value), and then inverts it to get the TV layout from (thread, value) to (m,n).

The inverse is **right_inverse(L)**: a layout R with L(R(i)) = i. The recipe from CuTe's source: sort L's modes by stride, keep the chain that starts at stride 1 and where each stride equals the previous shape x stride, and give each kept mode the stride it had in coordinate space (the prefix product of the shape). **left_inverse** is the other side, R(L(i)) = i for an injective L. A tiny case: the row-major 4x8 layout `(4,8):(8,1)` has right inverse `(8,4):(4,1)`. Memory offset 9 (row 1, column 1) maps back to coordinate index 1 + 4 x 1 = 5.

```
# Flat (1-D) layouts as lists of (shape, stride) modes, as in the CuTe docs.
def evaluate(modes, i):
    idx = 0
    for s, d in modes:
        idx += (i % s) * d
        i //= s
    return idx

def coalesce(modes):
    out = []
    for s, d in modes:
        if s == 1: continue                         # size-1 modes vanish
        if out and out[-1][0] * out[-1][1] == d:    # stride chains on: merge
            out[-1] = (out[-1][0] * s, out[-1][1])
        else:
            out.append((s, d))
    return out or [(1, 0)]

def complement(modes, cotarget):
    out, cur = [], 1
    for d, s in sorted((d, s) for s, d in modes if s > 1 and d > 0):
        out.append((d // cur, cur))                 # fill the hole below this mode
        cur = s * d
    out.append((-(-cotarget // cur), cur))          # repeat up to the cotarget
    return coalesce(out)

print(coalesce([(2, 1), (1, 6), (6, 2)]))   # docs: (2,(1,6)):(1,(6,2))
print(coalesce([(2, 1), (2, 2), (3, 4)]))   # ((2,2),3):((1,2),4)
print(coalesce([(2, 1), (3, 4), (2, 2)]))   # (2,(3,2)):(1,(4,2))
print(complement([(4, 2)], 24))             # docs: (2,3):(1,8)
print(complement([(2, 1), (2, 6)], 24))   # docs: (2,2):(1,6) gives (3,2):(2,12)
A, R = [(4, 2)], complement([(4, 2)], 24)
cells = sorted(evaluate(A, i) + evaluate(R, j) for j in range(6) for i in range(4))
print(cells == list(range(24)))             # (A, R) covers 0..23 once
# output:
# [(12, 1)]
# [(12, 1)]
# [(2, 1), (3, 4), (2, 2)]
# [(2, 1), (3, 8)]
# [(3, 2), (2, 12)]
# True
```
*Coalesce and complement on flat layouts written as (shape, stride) lists, checked against the CuTe docs' examples: (2,3):(1,8) and (3,2):(2,12). Runs on any CPU with plain Python; the CUTLASS repo ships a fuller pure-Python version, pycute.*

```
def evaluate(modes, i):                      # flat layout as [(shape, stride)]
    idx = 0
    for s, d in modes:
        idx += (i % s) * d
        i //= s
    return idx

def right_inverse(modes):
    """Sort modes by stride; keep the chain that starts at stride 1."""
    pre, acc = [], 1
    for s, _ in modes:
        pre.append(acc); acc *= s            # stride of each mode in coordinate space
    out, cur = [], 1
    for d, s, p in sorted((d, s, p) for (s, d), p in zip(modes, pre)):
        if s == 1: continue
        if d != cur: break
        if out and out[-1][0] * out[-1][1] == p:   # coalesce on the fly
            out[-1] = (out[-1][0] * s, out[-1][1])
        else:
            out.append((s, p))
        cur = s * d
    return out

# layout_mn = raked_product(thr (4,2):(2,1), val (1,4)) = ((1,4),(4,2)):((8,2),(8,1))
# maps a 4x8 tile coordinate (column-major index c = m + 4n) to thr + 8*val
layout_mn = [(1, 8), (4, 2), (4, 8), (2, 1)]
inv = right_inverse(layout_mn)
print("right_inverse:", inv)
assert all(evaluate(layout_mn, evaluate(inv, i)) == i for i in range(32))
for t in (0, 1, 2):
    coords = [evaluate(inv, t + 8 * v) for v in range(4)]
    print(f"thread {t} values at (m,n):", [(c % 4, c // 4) for c in coords])
# output:
# right_inverse: [(2, 16), (16, 1)]
# thread 0 values at (m,n): [(0, 0), (0, 1), (0, 2), (0, 3)]
# thread 1 values at (m,n): [(0, 4), (0, 5), (0, 6), (0, 7)]
# thread 2 values at (m,n): [(1, 0), (1, 1), (1, 2), (1, 3)]
```
*A tiled copy for a 4x8 tile: threads (4,2):(2,1), 4 values each. raked_product gives layout_mn ((1,4),(4,2)):((8,2),(8,1)) (computed with a Python model of the docs' algorithms); its right inverse is the TV layout, and each thread gets 4 neighbours in one row.*

With an inverse you can ask whether two layouts agree on a run of elements. `max_common_vector(a, b)` coalesces `composition(a, right_inverse(b))` and returns the size of its first mode if that mode has stride 1: the number of consecutive elements that are contiguous in both. CuTe's auto-vectorizing `copy` calls it, then takes the gcd with the pointers' known alignment, to pick the widest vector instruction.

- K-major global tile to K-major shared tile: the whole run is common, so 16-byte vectors are possible.
- K-major source to M-major destination of an 8x8 tile: the common vector is 1, so every element is a separate scalar copy.
- `(8,8):(1,9)` versus `(8,8):(1,8)`: 8 elements (one column) agree, but with FP16 the padded columns start 18 bytes apart, so alignment, not the layout, limits the vector.

> **key:** Everything in CuTe reduces to a few function operations: coalesce simplifies, complement finds the rest, divide and product combine a layout with its complement, and right_inverse turns a (coordinate to thread, value) map into the TV layout a copy or MMA needs.

> **warn:** Not every pair of layouts composes or divides cleanly. The docs call it the stride and shape divisibility condition, and CuTe checks it at compile time when it can: a shape such as 6 divided by a stride of 4 has no sensible result. When a static_assert fires inside composition or logical_divide, the tile does not fit the layout.

**Quiz:** What is complement(4:1, 24)?
A. 4:6
B. 6:4
C. (4,6):(1,4)
D. 24:1

*Answer:* B. 6:4. 4:1 covers cells 0 to 3 with no holes, so the complement only needs to repeat that block: 6 copies, 4 apart, which is 6:4. The docs note that (4,6):(1,4), the layout and its complement together, has cosize 24. 4:6 swaps shape and stride, and 24:1 would cover A's own cells again.

**Quiz:** make_tiled_copy computes raked_product(thr_layout, val_layout) and then right_inverse of the result. What does the inverse give you?
A. The shared memory swizzle
B. The size of each vector
C. The number of threads in the copy
D. The TV layout: for each (thread, value), the tile coordinate it copies

*Answer:* D. The TV layout: for each (thread, value), the tile coordinate it copies. The product maps each tile coordinate (m,n) to its (thread, value) pair. Copies are issued per thread, so CuTe needs the opposite direction, (thread, value) to (m,n). right_inverse provides exactly that, and partition_S and partition_D use it to hand every thread its slice.

**Quiz:** A K-major global tile is copied into an M-major shared memory tile with CuTe's auto-vectorizing copy. What vector width will max_common_vector allow?
A. 1 element: the layouts have no common contiguous run
B. 8 elements, because shared memory is 16 bytes wide
C. The whole tile in one instruction
D. 4 elements, one per bank

*Answer:* A. 1 element: the layouts have no common contiguous run. Elements adjacent in K are adjacent in global memory but a full column apart in shared memory, so composition(a, right_inverse(b)) has no stride-1 first mode and max_common_vector returns 1. CuTe then falls back to element-by-element copies, so the shared memory layout should usually match the global one in its contiguous mode.

## Lesson 5: From MMA atoms to TiledMMA and TiledCopy

At the bottom of the hierarchy is one hardware instruction. CuTe wraps each one as an **atom**: an Operation struct that issues the PTX instruction, plus an `MMA_Traits` struct with its value types, its shape $M \times N \times K$, the threads that cooperate (`ThrID`) and TV layouts for A, B and C. Atoms exist at several granularities: one thread (an FMA), a quadpair of 8 threads (Volta), a warp (Ampere) and a 128-thread **warpgroup** (Hopper). Volta, Ampere and Hopper are NVIDIA GPU generations: the V100 (2017), the A100 (2020) and the H100 (2022). A quadpair is two groups of four threads, and a warpgroup is four warps.

Atom names spell out the instruction. `SM80` or `SM90` is the architecture target, compute capability 8.0 (Ampere) or 9.0 (Hopper); here SM is not a count of streaming multiprocessors. Next comes $M \times N \times K$, then the element types read left to right as D, A, B and C (F16 is FP16, F32 is FP32; a name with three types gives C and D once). The suffix names the operands: `TN` means A and B are both K-major, and `SS` means both are read from shared memory.

Two atoms worth knowing by their numbers:

- `SM80_16x8x16_F32F16F16F32_TN` (Ampere `mma.sync`, a warp-wide MMA instruction that completes before the warp moves on): a warp computes a $16 \times 8$ FP32 tile over $K=16$. That is 128 accumulators over 32 threads, so **4 floats per thread**; each thread also supplies 8 halves (FP16 values) of A and 4 of B.
- `SM90_64x128x16_F16F16F16_SS` (Hopper GMMA, group MMA, issued by the asynchronous warpgroup instruction `wgmma`; the MMA atom docs call it `SM90_64x128x16_F16F16F16F16_TN`): a warpgroup computes $64 \times 128$ over $K=16$, so 8192 accumulators over 128 threads, **64 values per thread** (packed as 32 32-bit registers of FP16 pairs). A and B are read straight from shared memory through a descriptor (a 64-bit value encoding the tile's shared memory address and layout), so every thread sees the whole operand tile.

$$
\text{accumulators per thread} = \frac{M_{\text{atom}} \cdot N_{\text{atom}}}{\text{threads in atom}} \qquad \frac{16 \cdot 8}{32} = 4, \quad \frac{64 \cdot 128}{128} = 64
$$
*Each atom's $M \times N$ outputs are shared evenly by its threads.*

The division is easy to state, so it is worth seeing once. CuTe's traits for the SM80 16x8x16 atoms use the C layout `SM80_16x8_Row = ((4,8),(2,2)):((32,1),(16,8))`, a map from (lane, value) to the index m + 16n of the 16x8 tile. Lane t = t0 + 4t1 and value v = v0 + 2v1 land at m = t1 + 8v1 and n = 2t0 + v0: lane / 4 picks the row, lane mod 4 picks a pair of columns, and v1 jumps 8 rows down.

**Animation: SM80 16x8x16 atom: which lane holds each accumulator**
1. Rows 0 to 7 of the 16x8 C tile, cell = owning lane. CuTe's CLayout ((4,8),(2,2)):((32,1),(16,8)) gives lane 4m + n/2: four lanes share each row, two columns each.
2. Lane 5 owns (1,2) and (1,3) here, and the same two columns of row 9 in the lower half: 4 accumulators, the number the formula above predicted.
3. Value index per cell for rows 0 to 7: v0 and v1 are column neighbours. Rows 8 to 15 repeat the lane pattern with v2 and v3, matching the PTX ISA's mma.m16n8k16 fragment figure.

A **TiledMMA** tiles an atom across more threads and more values. The docs build one from the Volta 8x8x4 quadpair atom: a `(2,2)` layout of atoms uses 4 quadpairs (32 threads) to make a 16x16x4 MMA, and a `Tile<_32,_32,_4>` then repeats it over values to cover 32x32x4. A **TiledCopy** does the same for copy instructions: a thread layout, a value layout and a copy atom such as a 128-bit vector load.

**Animation: Building a TiledMMA from one atom**
1. The atom is the hardware truth: one Volta quadpair (8 threads) computes 8x8x4.
2. A (2,2) layout of atoms assigns 4 quadpairs to the 4 quadrants: 32 threads, 16x16x4.
3. A 32x32x4 tiler repeats the same threads over more values: each thread now issues several atoms per call.
4. A thread slices its fragments with partition_A/B/C and calls cute::gemm, which loops over atoms and issues the instruction.

The simplest tutorial kernel, `sgemm_1`, shows the same partitioning with plain thread layouts on a 128x128x8 CTA tile and 256 threads:

- Copy: a 32x8 thread layout over a 128x8 tile gives each thread a 4x1 piece of A (and of B).
- Math: a 16x16 thread layout over the 128x128 C tile gives each thread 128/16 x 128/16 = **8x8 accumulators**, the classic register-blocked outer product: each thread keeps its 8x8 block of C in registers and, for every k, multiplies a column of 8 A values by a row of 8 B values.

**Animation: Outer partition of an 8x8 C tile across a 4x4 thread layout**
1. Scaled-down version of sgemm_1's tC: a 4x4 m-major thread layout over an 8x8 tile. Each cell shows its owner thread id.
2. Thread 5 owns a 2x2 set of accumulators spaced 4 apart: rows 1 and 5, columns 1 and 5. It needs only rows 1 and 5 of A and columns 1 and 5 of B.
3. Rows of the thread layout share A values: threads 1, 5, 9 and 13 all read A rows 1 and 5. sgemm_1 gets this projection with local_partition(sA, tC, threadIdx.x, Step<_1,X>{}).

**Animation: The sgemm_1 mainloop, one k-tile at a time**
1. With bK = 8 and K = 4096 the CTA walks 512 k-tiles. tAgA's last mode is the k-tile index left by local_tile.
2. Each of the 256 threads copies its own 4x1 slice of A and of B into shared memory.
3. cp_async_fence and cp_async_wait<0> only matter if the copies were cp.async (lesson 7); here __syncthreads() waits for all 256 threads. Only then is the whole 128x8 slice safe to read.
4. Each thread updates its 8x8 accumulators from a column of 8 A values and a row of 8 B values per k: 64 FMAs per 16 loads.
5. A second barrier stops the next copy from overwriting data still being read. Copy and math never overlap here: that is what pipelining fixes.

> **key:** Atoms are hardware facts, TiledMMA and TiledCopy are spatial arrangements of atoms, and partition_A/B/C or partition_S/D (source and destination) turn a tile into per-thread fragments. Swapping the atom (FMA, mma.sync, wgmma) changes the instruction without rewriting the loops.

> **warn:** Shared memory layout matters as much as thread layout. The sgemm_2 tutorial pads its shared memory layouts (stride bM + 1) to avoid bank conflicts, and the faster kernels use swizzled layouts instead: a swizzle XORs bits of the row into the column index, so one column's elements land in different banks. Lesson 6 works one through bit by bit. A layout that is correct can still be slow.

**Quiz:** A TiledMMA uses the SM80 16x8x16 FP32-accumulate atom with a 2x2 layout of atoms (4 warps) and no value repetition. How many FP32 accumulators does each thread hold?
A. 16
B. 64
C. 8
D. 4

*Answer:* D. 4. Each atom is one warp computing 16x8 = 128 accumulators over 32 threads, so 4 per thread. A 2x2 layout of atoms adds more warps, not more values per thread: 128 threads cover 32x16 = 512 accumulators, still 4 each.

**Quiz:** Why do GMMA atoms on Hopper give every thread the whole A tile in their A layout instead of splitting it across threads?
A. Because Hopper has no registers for operands
B. Because wgmma reads A and B from shared memory through a descriptor built on the whole tile
C. Because CuTe cannot partition across 128 threads
D. To make every thread load A from global memory

*Answer:* B. Because wgmma reads A and B from shared memory through a descriptor built on the whole tile. The docs explain that the GMMA descriptor is built on the full A or B tile in shared memory, so the ALayout maps every thread to the same tile (stride 0 in the thread mode) and CuTe checks that the shared memory layout is valid for a descriptor.

## Lesson 6: Swizzled shared memory: an XOR that removes bank conflicts

Recall from the memory hierarchy course: shared memory has 32 banks of 4 bytes, and requests from a warp that hit different words in the same bank are serialized. Now take the tile an MMA wants: an 8x64 FP16 slice of A stored K-major. Each row is 64 x 2 = 128 bytes, exactly one sweep across all 32 banks. Element (r, k) sits at byte 128r + 2k, so its bank is k/2 mod 32: **the bank depends only on k**. Every row starts in bank 0.

That is fine for reading a row. It is a disaster for reading a column, and the Tensor Core operand loads read columns of 16-byte chunks.

On Ampere the warp-wide instruction `ldmatrix` (introduced with Turing, SM75, hence CuTe's `SM75_` atom names in lesson 7) loads 8x8 matrices of 16-bit values from shared memory into registers: for each matrix, 8 threads supply the address of one 16-byte row. In a K-major tile those 8 rows are 128 bytes apart, so all 8 addresses fall in banks 0 to 3 (for the first k chunk) and the request takes 8 passes instead of 1. Hopper's wgmma and Blackwell's tcgen05.mma read the same 8-row core matrices from shared memory, so they face the same pattern.

**Animation: First bank of each 16-byte chunk, 8x64 FP16 K-major tile**
1. No swizzle: every 128-byte row spans all 32 banks, so a chunk's bank depends only on its k. Column k 0-7 sits in banks 0 to 3 in all 8 rows.
2. ldmatrix gives 8 threads one row address each for the same k chunk: all 8 reads hit banks 0 to 3, an 8-way conflict that the hardware serializes.
3. Swizzle<3,4,3> on byte addresses: physical chunk = chunk XOR (row mod 8). Column k 0-7 now starts in banks 0, 4, 8 up to 28: one pass (one wavefront).
4. Every column is a permutation of the 8 bank groups, and so is every row, so row-wise writes (Ampere's cp.async and Hopper's TMA copies, lessons 7 and 8) stay conflict-free too.

The first fix is **padding**: the sgemm_2 tutorial gives its shared tile a stride of bM + 1. For this FP16 tile, padding one element makes rows 130 bytes apart, so row starts drift through the banks, but the rows also start at offsets 0, 2, 4 and so on modulo 16: they are no longer 16-byte aligned, which breaks 128-bit copies and ldmatrix. Padding 8 elements (16 bytes) keeps alignment and also removes the conflict, at the cost of 12.5% more shared memory per tile, but the Hopper GMMA descriptor cannot describe a padded layout at all. It knows exactly four patterns: no swizzle and 32, 64 or 128-byte swizzles.

CuTe's `Swizzle<B,M,S>` (unrelated to the threadblock rasterization swizzle of lesson 1) is a function on integer offsets, defined in `swizzle.hpp`: keep the lowest M bits unchanged, take B bits starting at bit M + S (the YYY mask) and XOR them into the B bits starting at bit M (ZZZ). With byte offsets, `Swizzle<3,4,3>` keeps the 16 bytes inside a chunk (M = 4), and XORs the row index mod 8 (bits 7 to 9) into the chunk index (bits 4 to 6). A swizzle is a permutation: it moves elements but never merges or drops them, so it only works if every writer and reader applies the same function.

$$
\operatorname{Swizzle}\langle B,M,S\rangle(x) = x \oplus \big((x \mathbin{\&} \text{yyy}) \gg S\big), \qquad \text{yyy} = (2^B - 1) \ll (M+S)
$$
*The ZZZ bits [M, M+B) are XORed with the YYY bits [M+S, M+S+B). For Swizzle<3,4,3> on bytes: chunk' = chunk XOR (row mod 8), with 16-byte chunks and 128-byte rows.*

**Animation: Swizzle<3,4,3> applied to the byte offset of element (5, 16)**
1. Element (row 5, k 16) of a K-major FP16 tile sits at byte 672 = 0b1010100000: bits 7 to 9 hold the row (5), bits 4 to 6 the 16-byte chunk (2).
2. The YYY mask selects B = 3 bits starting at bit M + S = 7: exactly the row index mod 8.
3. Shift right by S = 3 and XOR into bits 4 to 6: chunk 2 XOR row 5 = chunk 7. The low M = 4 bits (the byte inside a chunk) never change.
4. The element stays in row 5 but moves to chunk 7, logical k 16 now lives where k 56 would be. Readers that apply the same XOR find it again.

The same pattern shows up with two spellings. CUTLASS's Hopper atoms, such as `GMMA::Layout_K_SW128_Atom<half_t>`, are a `ComposedLayout` of `Swizzle<3,4,3>`, an `smem_ptr_flag` and an 8x64 K-major layout. The flag means the swizzle is applied to the shared memory *pointer address* in bytes (the source comment: the swizzle operates on the pointer address, so it does not care about the type). The CuTe `sgemm_sm80` tutorial instead composes `Swizzle<3,3,3>` with a layout in half-precision element offsets: M = 3 keeps 8 halves, which is again 16 bytes. For 2-byte elements the two swizzle functions are the same XOR on memory, but the base layouts differ: sgemm_sm80's atom (8,(8,8)):(8,(1,64)) puts the 8 rows of one 16-byte k chunk side by side, so element (m,k) lands at a different address than in the GMMA atom. Both are conflict-free for ldmatrix.

```
def swizzle(x, B=3, M=4, S=3):
    """CuTe Swizzle<B,M,S>: XOR bits [M+S, M+S+B) into bits [M, M+B)."""
    yyy = ((1 << B) - 1) << (M + S)
    return x ^ ((x & yyy) >> S)

def wavefronts(starts):
    """Each thread reads 16 bytes; count the worst bank's distinct 4-byte words."""
    banks = {}
    for a in starts:
        for w in range(a // 4, a // 4 + 4):
            banks.setdefault(w % 32, set()).add(w)
    return max(len(words) for words in banks.values())

ROW = 128                      # one row of an 8x64 FP16 K-major tile, in bytes
for chunk in (0, 3):           # 8 threads read rows 0..7 at one 16-byte chunk
    plain = [r * ROW + chunk * 16 for r in range(8)]
    print(f"chunk {chunk}: plain {wavefronts(plain)} wavefronts,",
          f"swizzled {wavefronts([swizzle(a) for a in plain])}")
print("row 5, chunk 2 lands in chunk", (swizzle(5 * ROW + 2 * 16) % ROW) // 16)
print("padded rows (+16 B):", wavefronts([r * 144 for r in range(8)]), "wavefront")
print("padded rows (+2 B) start offsets mod 16:", [r * 130 % 16 for r in range(8)])
# output:
# chunk 0: plain 8 wavefronts, swizzled 1
# chunk 3: plain 8 wavefronts, swizzled 1
# row 5, chunk 2 lands in chunk 7
# padded rows (+16 B): 1 wavefront
# padded rows (+2 B) start offsets mod 16: [0, 2, 4, 6, 8, 10, 12, 14]
```
*A 10-line bank model (simplified: it counts the most distinct 4-byte words any bank must serve for 8 threads reading 16 bytes each; it ignores how hardware groups larger requests). It runs with plain Python on any CPU.*

Swizzle width follows the tile. Colfax's WGMMA tutorial lists the GMMA atoms: no swizzle (16-byte core matrices), 32-byte (`Swizzle<1,4,3>`, 2 chunks permuted), 64-byte (`Swizzle<2,4,3>`, 4 chunks) and 128-byte (`Swizzle<3,4,3>`, 8 chunks), and the atom's length in the contiguous direction always equals the swizzle width: 64 FP16 elements for 128 bytes, 32 for 64. `tile_to_shape(atom, Shape<128,64,stages>)` then repeats the 8-row atom over the whole multi-stage buffer.

On Hopper two different hardware units must agree on this permutation. TMA (the Tensor Memory Accelerator, Hopper's copy unit that moves a whole tile between global and shared memory for one issuing thread; lesson 8) writes each k-tile into shared memory applying the swizzle mode stored in its descriptor, and wgmma reads it through a 64-bit shared memory descriptor that also encodes the swizzle mode. If they disagree, nothing faults: the MMA simply reads the wrong elements. CuTe prevents that by deriving both from the one smem layout: `make_tma_copy` reads the TMA swizzle field from the layout's swizzle, `Swizzle<B,4,3>` for the four Hopper modes (static_asserts reject swizzles TMA cannot express), and `make_gmma_desc` reads the same layout.

```
using namespace cute;
// 128-byte swizzle atom for K-major FP16: Sw<3,4,3> o smem_ptr o (8,64):(64,1)
using SmemAtomA = GMMA::Layout_K_SW128_Atom<half_t>;
// tile it over a 128x64 k-tile with 4 pipeline stages
auto sA = tile_to_shape(SmemAtomA{}, make_shape(Int<128>{}, Int<64>{}, Int<4>{}));

// sgemm_sm80: the same XOR on half_t offsets, over a different base layout
auto sm80_atom = composition(Swizzle<3,3,3>{},
                             Layout<Shape <_8,Shape <_8, _8>>,
                                    Stride<_8,Stride<_1,_64>>>{});

// TMA takes its swizzle mode from sA, so copy and wgmma agree
auto tma_a = make_tma_copy(SM90_TMA_LOAD{}, mA, sA(_,_,0));
```
*Assembled from CUTLASS's GMMA layout atoms (mma_traits_sm90_gmma.hpp), the sgemm_sm80 tutorial and Colfax's TMA tutorial; mA is the global A tensor. Syntax-checked against a stub header, not compiled against CUTLASS.*

> **key:** A swizzle is an XOR of row bits into column bits. It keeps every 16-byte chunk intact and aligned, spreads any column of 8 chunks over all 32 banks, costs no extra memory, and is the kind of rearrangement TMA and the Tensor Core descriptors are built to understand.

> **warn:** Swizzled layouts are correct only end to end. The writer (cp.async, TMA), every reader (ldmatrix, wgmma, tcgen05.mma, the epilogue) and the base address alignment must all assume the same pattern. Build every view from one CuTe layout instead of hand-writing offsets. Nsight Compute's shared memory bank-conflict counters show whether a kernel still conflicts.

**Quiz:** A K-major FP16 tile has bK = 32, so each row is 64 bytes. Which GMMA swizzle atom matches it?
A. 128-byte, Swizzle<3,4,3>
B. No swizzle
C. 64-byte, Swizzle<2,4,3>
D. 32-byte, Swizzle<1,4,3>

*Answer:* C. 64-byte, Swizzle<2,4,3>. The atom's contiguous length must equal the swizzle width: 32 halves x 2 bytes = 64 bytes, so the 64-byte swizzle with B = 2 (4 chunks of 16 bytes permuted). A 128-byte swizzle would need 64 halves per row.

**Quiz:** Without any swizzle, 8 threads of an ldmatrix read the 16-byte chunk at k 24 to 31 from rows 0 to 7 of a 128-byte-row FP16 tile. How many shared memory passes (wavefronts) does that take in the bank model?
A. 8, all rows hit banks 12 to 15
B. 1, the chunks are in different rows
C. 2, one per pair of rows
D. 4, one per bank

*Answer:* A. 8, all rows hit banks 12 to 15. Chunk 3 (k 24 to 31) starts at byte 48 of every row, so every row's chunk uses banks 12 to 15. Eight different rows means eight different words per bank: 8 passes. With Swizzle<3,4,3> the chunk lands at position 3 XOR row, spreading the 8 reads over all 32 banks.

## Lesson 7: The Ampere mainloop: cp.async stages and ldmatrix

The `sgemm_1` loop of lesson 5 copies a k-tile, waits, computes, waits. Ampere (SM80) added the instruction that lets copies run ahead: `cp.async`. Each thread issues an asynchronous copy of 4, 8 or 16 bytes from global to shared memory and keeps going. `cp.async.commit_group` closes the copies issued so far into a group, and `cp.async.wait_group N` waits until **N or fewer** of the most recent groups are still pending (the PTX ISA's definition).

Tiny example: commit a group for k-tile 0, then one for k-tile 1, then `wait_group 1`. When it returns, k-tile 0 is in shared memory and k-tile 1 may still be on its way. That is a two-deep pipeline in three instructions.

CuTe's `sgemm_sm80` tutorial is the Ampere mainloop built this way. Its half-precision TN kernel uses:

- a 128x128x64 CTA tile and **3 stages**, so shared memory holds 3 x (128 + 128) x 64 x 2 = 98304 bytes (96 KiB) of A and B;
- `SM80_CP_ASYNC_CACHEALWAYS<uint128_t>` copies: a 16x8 K-major thread layout, 8 halves (16 bytes) per thread, so 128 threads move a 16x64 slice per pass and 8 passes fill a 128x64 tile;
- the 128-byte swizzle `Swizzle<3,3,3>` from lesson 6 on both A and B;
- a TiledMMA of 2x2 `SM80_16x8x16_F16F16F16F16_TN` atoms (4 warps) tiled to 32x32x16, so one 64-deep k-tile is 4 k_blocks of 16. This tutorial accumulates in FP16 for speed; production kernels usually pick the FP32-accumulator atom.

**Animation: sgemm_sm80's 3-stage cp.async ring, six k-tiles**
1. Simplified model (lesson 8 reuses these units): a k-tile copy takes 4, its MMAs take 2. The prologue fills K_PIPE_MAX - 1 = 2 stages and commits one group per k-tile.
2. Steady state: each iteration waits until at most one group is pending, issues the copy of k-tile k+2 into the stage it just finished reading, and computes k-tile k.
3. Six k-tiles finish at 16 units instead of 36 with one buffer. Copies of later k-tiles always overlap the math of earlier ones; the MMA unit never waits after the prologue.

**Predict:** With K_PIPE_MAX = 3 the loop calls `cp_async_wait<K_PIPE_MAX-2>()`, that is wait_group 1. What would go wrong with wait_group 0?

*Answer:* Nothing would be incorrect, but the pipeline would drain every iteration. wait_group 0 waits for *all* committed groups, including the copy of k-tile k+2 that was just issued, so every iteration would stall for a full copy latency and the overlap would disappear. With 3 stages there are at most 2 groups in flight; allowing 1 pending guarantees the oldest (the stage about to be read) has landed while the newest keeps flying. In general the wait count is stages minus 2.

**Animation: Ring indices in the sgemm_sm80 loop, K_PIPE_MAX = 3, six k-tiles**
1. Prologue: two cp.async groups for k-tiles 0 and 1 go out into stages 0 and 1. Nothing waits yet.
2. Stage 2 is the first write target. A register prefetch just before the loop (not shown) already waited for k-tile 0 and loaded its first k_block.
3. Tile 0, k_block 0: issue k-tile 2 into stage 2, then rotate. The stage being read (0) becomes the next write target once it is drained.
4. k_block 0 to 3 load the next 16-wide slice with ldmatrix while mma.sync runs on the current one: a two-deep register pipeline inside the k-tile.
5. Last k_block: switch to stage 1 and wait_group 1. Of the pending groups {k1, k2}, all but the newest must be done, so k-tile 1 has landed while k2 keeps flying.
6. The loop runs while k_tile_count > -2: six iterations. In the last two, k_tile_next stays at 5, so the copies reload k-tile 5 into stages nobody reads again; the tutorial does not predicate them off.

The register side is the second pipeline. `ldmatrix` (CuTe's `SM75_U32x4_LDSM_N` atom) loads four 8x8 matrices of 16-bit values in one warp-wide instruction: threads 0 to 7 give the row addresses of the first matrix, 8 to 15 the second, and so on, each row 16 bytes. The values land in registers already in the operand fragment layout `mma.sync` expects: the atom's A and B TV layouts from lesson 5, 8 halves of A and 4 of B per lane for each 16x8x16 MMA (the 4 accumulators per lane belong to the C layout, which stays in registers; ldmatrix never loads it). The loop double-buffers those fragments: while `gemm` runs on k_block, `copy(s2r_atom_a, ...)` loads k_block + 1. `make_tiled_copy_A(s2r_atom, mma)` derives the ldmatrix partitioning from the TiledMMA, and `retile_D` views the MMA fragment with the copy's layout, both built on the inverses of lesson 4.

What Ampere does *not* have is just as instructive. Every thread issues its own cp.async and every thread runs mma.sync, so there is no producer or consumer role, and completion is tracked per thread with wait_group plus a CTA-wide `__syncthreads()`. There is no barrier that counts bytes and no unit that moves a whole tile for one thread. Hopper changes exactly those parts (lesson 8): TMA moves the tile, an mbarrier counts its bytes, and warps specialize.

```
# Linux with an NVIDIA GPU of compute capability 8.0 or newer and the CUDA toolkit.
# Build the tutorial, then run it with M N K transA transB.
git clone https://github.com/NVIDIA/cutlass.git
cd cutlass && mkdir build && cd build
cmake .. -DCUTLASS_NVCC_ARCHS=80        # your GPU's compute capability
make cute_tutorial_sgemm_sm80 -j
./examples/cute/tutorial/cute_tutorial_sgemm_sm80 5120 5120 4096 T N
# prints M, N, K and a line: CUTE_GEMM: [ ... ]GFlop/s ( ... )ms
```
*Arguments are M N K transA transB. T N selects the swizzled cp.async plus ldmatrix HGEMM (half-precision GEMM); the default N T path is a stub that asserts. The program times 100 runs and prints GFlop/s but does not check results; lesson 11 runs a version that does.*

> **key:** An Ampere mainloop is two nested pipelines: cp.async groups keep stages minus 1 k-tiles in flight from global to shared memory, and ldmatrix keeps the next k_block's fragments loading while mma.sync works on the current one.

> **warn:** A 16-byte cp.async needs source and destination addresses naturally aligned to 16 bytes, and the PTX ISA gives no ordering between cp.async operations unless wait_group, wait_all or an mbarrier synchronizes them. wait_group only covers the calling thread's own copies, so the `__syncthreads()` after it is what makes a stage written by 128 threads safe for all of them to read.

**Quiz:** A kernel uses 4 shared memory stages with the sgemm_sm80 loop structure. Which wait does each iteration issue?
A. wait_group 0
B. wait_group 3
C. wait_group 1
D. wait_group 2

*Answer:* D. wait_group 2. The tutorial waits with K_PIPE_MAX - 2. With 4 stages up to 3 groups are in flight; waiting until at most 2 are pending guarantees the oldest stage is complete while the 2 newest keep loading.

**Quiz:** The CuTe DSL Ampere example defaults to a 128x128x32 FP16 tile with 4 stages. How much shared memory do the A and B stages take?
A. 32768 bytes
B. 65536 bytes
C. 131072 bytes
D. 98304 bytes

*Answer:* B. 65536 bytes. Each stage holds (128 + 128) x 32 halves x 2 bytes = 16384 bytes; 4 stages are 65536 bytes (64 KiB). The sgemm_sm80 tutorial's 128x128x64 tile with 3 stages takes 98304.

**Quiz:** Why does ldmatrix help the mma.sync path compared with each thread reading its operands from shared memory one element at a time?
A. One warp-wide instruction loads whole 8x8 tiles straight into the register layout mma.sync expects
B. It bypasses shared memory and reads from L2
C. It converts FP32 to FP16 on the way
D. It lets the Tensor Cores read shared memory directly

*Answer:* A. One warp-wide instruction loads whole 8x8 tiles straight into the register layout mma.sync expects. ldmatrix moves 16-byte rows per address and distributes them across lanes in the mma fragment order, so a few instructions replace many scalar loads and no shuffles are needed. Reading shared memory directly from the Tensor Cores came later, with Hopper's wgmma descriptors.

## Lesson 8: Hopper mainloops: TMA, stages and warp specialization

Lesson 7 pipelined the `sgemm_1` loop on Ampere: a ring of shared memory buffers called **stages**, filled by cp.async from every thread and guarded by wait_group and `__syncthreads()`. The idea is the same on Hopper; what changes is who moves the data and how completion is signalled. Deep pipelines matter because GEMM kernels cannot hide latency by running many CTAs: accumulators take a large share of the register file and keep occupancy low (occupancy is the share of an SM's warp slots actually filled; when each thread needs many registers, fewer warps fit). So CUTLASS keeps several k-tiles in flight *inside* one CTA.

Hopper adds two hardware features that CUTLASS 3.x builds on:

- The **Tensor Memory Accelerator (TMA)** copies a whole multidimensional tile between global and shared memory from a single thread. It takes a descriptor (base pointer, dimensions, strides, box size (the tile extents to copy), swizzle) created on the host (the CPU) plus tile coordinates, and does the address math in hardware.
- **Transaction barriers** (`mbarrier` in shared memory): TMA signals the barrier for a stage when its bytes have landed. A transaction barrier is a barrier object that also counts bytes: the waiting side states how many bytes it expects, and the barrier completes only when all of them have arrived.

**Animation: One buffer versus a 3-stage pipeline**
1. Simplified model: a k-tile load takes 4 units, its MMAs take 2. With one buffer every load waits for the previous MMA: 6 k-tiles take 36 units, Tensor Cores busy 1/3 of the time.
2. Three stages: three loads start at once, and each stage is refilled as soon as its MMA releases it. The same 6 k-tiles finish at 16 units and the Tensor Cores run back to back from 4 on.

**Predict:** In the 3-stage model above, the load for k-tile 3 starts at time 6, not at time 4 when the first loads finish. Why can it not start earlier?

*Answer:* Because k-tile 3 reuses **stage 0**, and stage 0 still holds k-tile 0 until the MMA for k-tile 0 finishes at time 6. The consumer must **release** a stage before the producer may **acquire** it again. More stages let loads run further ahead, at the cost of more shared memory.

CUTLASS packages this handshake in pipeline classes such as `PipelineTmaAsync`. Each stage has a *full* barrier and an *empty* barrier, and the roles call four methods: `producer_acquire` (wait until the stage is empty), `producer_commit` (mark it full; a no-op with TMA because TMA updates the barrier itself), `consumer_wait` (wait until full) and `consumer_release` (mark it empty).

**Animation: Producer and consumer around one stage**
1. The producer waits on the stage's empty barrier. At the start every stage is empty, so the acquire succeeds at once.
2. One elected thread issues TMA copies of the A and B k-tiles with the TMA descriptor and tile coordinates, then moves on to the next stage.
3. Meanwhile the consumer warpgroup blocks on the full barrier. When the expected bytes arrive, TMA completes the transaction and the barrier flips.
4. The consumer issues wgmma on the shared memory tiles, then releases the stage so the producer can refill it with a later k-tile.
5. The producer, which had wrapped around the ring, acquires stage s again. Loads and math now overlap continuously.

Splitting the CTA into a **producer** warpgroup (issuing TMA) and **consumer** warpgroups (issuing MMA) is called **warp specialization**. Consumers hold the accumulators in registers while the producer only issues copies. CUTLASS's Hopper kernel schedules include `KernelTmaWarpSpecialized`, `KernelTmaWarpSpecializedCooperative` (two consumer warpgroups split one output tile) and `KernelTmaWarpSpecializedPingpong` (the two consumer warpgroups take turns on different tiles, so one's epilogue overlaps the other's MMAs). The last two are **persistent**: each CTA stays resident and loops over output tiles. Lesson 10 counts their registers.

How many stages fit? With `StageCountAuto`, the SM90 collective builder (CUTLASS's `CollectiveBuilder`, which picks a mainloop from the types and tile shape; lesson 10 covers collectives) divides the shared memory capacity by the bytes of one stage, assuming one CTA per SM. One stage holds a $b_M \times b_K$ tile of A and a $b_N \times b_K$ tile of B, rounded up to 128 bytes, plus 16 bytes for its two 8-byte barriers. The builder's capacity constant for SM90 is 232448 bytes (227 KiB). That is the H100's largest shared memory allocation for one thread block: each SM has 228 KiB, and CUDA reserves 1 KiB per block for its own use.

$$
\text{stages} = \left\lfloor \frac{232448 - \text{carveout}}{(b_M + b_N)\, b_K\, s + 16} \right\rfloor \qquad 128{\times}128{\times}64,\ s=2:\ \left\lfloor \frac{232448}{32784} \right\rfloor = 7
$$
*Capacity minus carveout, divided by the bytes of one stage, rounded down. For 128x128x64 in FP16 one stage is (128 + 128) x 64 x 2 = 32768 bytes plus 16, and 232448 / 32784 = 7.09, so 7. Carveout is shared memory kept for the epilogue (StageCountAutoCarveout); reserving 32768 bytes leaves 6.*

> **key:** A Hopper CUTLASS mainloop is a ring of shared memory stages: a producer warp keeps TMA loads ahead, consumer warpgroups run wgmma on full stages, and full and empty barriers pass ownership of each stage back and forth.

> **warn:** More stages are not automatically faster. Each stage costs shared memory that a bigger tile or an epilogue staged through shared memory could use, and once loads are hidden, extra stages add nothing. StageCountAuto simply fills what is left.

Lesson 10's code uses a `ClusterShape`; here is what it buys. A **thread block cluster** is a group of CTAs that Hopper schedules at the same time on nearby SMs; they can access each other's shared memory and synchronize on each other's mbarriers. CUTLASS maps the cluster onto the output tile grid, so CTAs in the same row of tiles need the same k-tile of A, and CTAs in the same column need the same B. **TMA multicast** (`SM90_TMA_LOAD_MULTICAST`, a TMA load with a 16-bit CTA mask) loads a tile once and writes it into the shared memory of every CTA in the mask. In the usual pattern each participating CTA issues a different slice, as in Colfax's TMA tutorial, where each of two CTAs loads half the tile and both end up with all of it.

**Animation: TMA multicast of A in a 1x2 cluster, 128x128x64 FP16**
1. Two CTAs in the same row of output tiles need the same 16 KiB k-tile of A and different B tiles. Without multicast each loads its own copy of A: 32 KiB each, 64 KiB per k-tile from L2.
2. With SM90_TMA_LOAD_MULTICAST and mask 0b11, each CTA loads half of A and the hardware writes it into both CTAs' shared memory: 24 KiB each, 48 KiB in total, A traffic halved.
3. Each CTA's full barrier still expects 32 KiB per stage (all of A plus its B), half of which its peer delivers. The consumers then run wgmma on a complete stage.
4. Releasing a stage is now cluster-wide: the peer will write into my buffer, so my consumers must also arrive on the peer CTA's empty barrier before either producer reuses the stage.

$$
\underbrace{2\,(16384 + 16384)}_{\text{no multicast}} = 65536 \qquad \underbrace{16384 + 2 \cdot 16384}_{\text{A multicast in a }1\times2\text{ cluster}} = 49152 \text{ bytes per k-tile}
$$
*128x128x64 FP16: one A or B k-tile is 128 x 64 x 2 = 16384 bytes. Multicasting A across the 2 CTAs that share it halves A's traffic from L2 to the SMs; B still differs per CTA. In a 2x1 cluster B would be the shared operand instead.*

Multicast makes the pipeline handshake cluster-wide. A CTA's full barrier counts bytes written by its peers too, so it still expects the whole stage (32768 bytes here). And before a producer may overwrite a stage, every CTA that reads data it delivered must have released it: in `PipelineTmaAsync` the empty barrier's arrival count becomes (cluster M + cluster N - 1) x the number of consumer warpgroups, and each consumer arrives on the empty barriers of the CTAs in its cluster row and column.

**Quiz:** A 128x256x64 FP16 tile on SM90 with no epilogue carveout. Using the builder's formula, how many stages fit?
A. 4
B. 7
C. 3
D. 5

*Answer:* A. 4. One stage is (128 + 256) x 64 x 2 = 49152 bytes, plus 16 bytes of barriers: 49168. 232448 / 49168 = 4.7, so 4 stages. The wider tile buys reuse at the price of pipeline depth.

**Quiz:** In PipelineTmaAsync, why can producer_commit be a no-op?
A. Because consumers never wait on the full barrier
B. Because TMA copies are synchronous
C. Because the TMA unit itself signals the stage's full barrier when the bytes arrive
D. Because the producer and consumer are the same warp

*Answer:* C. Because the TMA unit itself signals the stage's full barrier when the bytes arrive. The CUTLASS pipeline docs note that commit may be a no-op when producer instructions update the barrier automatically, as TMA does by completing a transaction on the stage's barrier. The consumer still waits on that full barrier.

**Quiz:** Two CTAs in a 1x2 cluster multicast A for a 128x128x64 FP16 tile. How many bytes does each CTA's full barrier expect per stage?
A. 24576, the bytes its own TMA issues
B. 32768, all of A plus its own B
C. 16384, only its B tile
D. 49152, the cluster's total traffic

*Answer:* B. 32768, all of A plus its own B. The barrier counts bytes that land in this CTA's shared memory, wherever they were issued from: the full 16384-byte A tile (half from each CTA) plus its own 16384-byte B tile. Expecting only the bytes it issued (24576) would let consumers start before the peer's half of A has arrived.

## Lesson 9: Blackwell: tcgen05 MMA, Tensor Memory and CTA pairs

On Hopper a 64x128 wgmma keeps its accumulators in registers: 8192 values over 128 threads, 64 each (lesson 5), and every consumer thread takes part in issuing it. On data center Blackwell (SM100 and SM103, compute capability 10.0 and 10.3) the MMA instruction is `tcgen05.mma`, which CUTLASS calls **UMMA**: a **single thread** issues it, A and B come from shared memory (A may also come from Tensor Memory) and the accumulator goes to **Tensor Memory (TMEM)**, not registers. Hopper's wgmma does not run on Blackwell, so a Hopper kernel has to be ported.

Colfax's Blackwell series notes that consumer Blackwell (compute capability 12.0) has no Tensor Memory; everything in this lesson is about SM100.

TMEM is 256 KB per SM, organized as 128 rows (lanes) by 512 columns of 32-bit cells; a TMEM address holds the lane in bits 31 to 16 and the column in bits 15 to 0. It is allocated explicitly with `tcgen05.alloc` in whole columns (a power of 2, at least 32) and freed with `tcgen05.dealloc` by the same warp. Only UMMA and the tcgen05 data movement instructions touch it: results come out with `tcgen05.ld` into registers, and each warp of a warpgroup can reach only its own 32 lanes (warp 0 lanes 0 to 31 and so on). Draining a 128-lane accumulator therefore takes a full warpgroup of epilogue threads.

$$
\text{TMEM columns} = N \text{ (FP32 accumulator, } M = 128) \qquad 128{\times}256:\ 256 \text{ of } 512 \text{ columns, so 2 accumulator stages fit}
$$
*A 128 x N FP32 accumulator puts one row per lane and one column per N, so it uses N of the 512 columns. Colfax notes the largest 1-CTA atom, 128x256x16, fills exactly half of TMEM.*

Two consequences change the shape of a GEMM kernel. First, accumulators no longer consume registers, so tile size is no longer capped by register pressure the way lesson 10's Cooperative schedule is. Second, the epilogue becomes its own pipeline: TMEM to registers with tcgen05.ld, convert and fuse, then registers to shared memory and out with TMA. With two accumulator buffers in TMEM it overlaps the next tile's MMAs. The CuTe DSL's persistent Blackwell dense GEMM (persistent: each CTA stays resident and loops over output tiles, as lesson 10 explains) does exactly this with warp roles: warps 0 to 3 run the epilogue, warp 4 issues UMMA, warp 5 issues TMA (192 threads), and `num_acc_stage = 2`.

**Animation: One versus two TMEM accumulator stages, three output tiles**
1. Simplified model: a tile's MMAs take 8 units, its epilogue (tcgen05.ld to registers, convert, store) takes 3. With one accumulator buffer the MMA warp must wait for each epilogue to drain TMEM: 3 tiles end at 33.
2. Two accumulator stages (the persistent CuTe DSL example uses num_acc_stage = 2): tile 1 accumulates into acc 1 while the epilogue drains acc 0. The MMA warp never waits, and 3 tiles end at 27.

UMMA shapes for one CTA: M = 64 or 128 with N up to 256 (a multiple of 8 for M = 64 and of 16 for M = 128), and K always 32 bytes (16 FP16 elements). The largest, 128x256x16, is twice the largest wgmma atom. In CuTe the atom is `SM100_MMA_F16BF16_SS<TA, TB, TC, M, N, majorA, majorB>` (SS means both operands from shared memory), and its `ThrID` is `Layout<_1>`: the "thread" mode of the TV layouts now counts *CTAs* that cooperate on the MMA. The first CuTe Blackwell tutorial, `01_mma_sm100.cu`, tiles a 128x256x64 CTA tile as 4 UMMAs along K per k-tile and swizzles shared memory with the 128-byte atom of lesson 6.

A **CTA pair** goes further. Two CTAs of a cluster whose ranks differ only in bit 0 form a pair; one thread of the even (leader) CTA issues `tcgen05.mma.cta_group::2`; each CTA loads half of the A tile and half of the B tile and holds half of the accumulator, split along M (M is 128 or 256). Colfax's example: a 256x256x16 pair MMA has each CTA load 128x16 slices of A and of B and hold a 128x256 accumulator, so in arithmetic intensity it behaves like one 256x256 MMA.

**Animation: A 256x128 MMA on a CTA pair (2-SM UMMA)**
1. Each CTA of the pair loads half of the A tile (its own 128 rows) and half of the B tile (64 of the 128 columns) into its own shared memory.
2. One thread in the even (leader) CTA issues a single tcgen05.mma with cta_group::2. The instruction reads operands from both CTAs' shared memory.
3. The accumulator is split along M: each CTA holds a 128x128 FP32 half in its own Tensor Memory, and each CTA's epilogue drains its half.
4. Same FLOPs as two separate 128x128 CTAs, but B is no longer loaded twice: per stage each CTA stages 128 + 64 rows instead of 128 + 128.

$$
\underbrace{(128 + 128) \cdot 64 \cdot 2}_{\text{two separate }128\times128\text{ CTAs}} = 32768 \quad\text{vs}\quad \underbrace{(128 + 64) \cdot 64 \cdot 2}_{\text{each CTA of a }256\times128\text{ pair}} = 24576 \text{ bytes per stage}
$$
*Same output per CTA (128x128), same FLOPs, FP16 with bK = 64. Splitting B across the pair saves 8192 bytes per stage per CTA, so the same shared memory holds 4/3 as many stages.*

Two more Blackwell features matter for reading current code:

- **Block-scaled MMA**: `tcgen05.mma ... .block_scale` kinds (mxf8f6f4, mxf4, mxf4nvf4) compute $D = C + (A \cdot SF_A)(B \cdot SF_B)$ with one scale factor per 16 or 32 elements along K, and the instruction reads the scale factors from TMEM. The number formats and scaling recipes are outside this course; [Colfax's block-scaling tutorial](https://research.colfax-intl.com/cutlass-tutorial-hardware-supported-block-scaling-with-nvidia-blackwell-gpus/) covers the TMEM layouts.
- **Cluster Launch Control** ([CUTLASS docs](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/blackwell_cluster_launch_control.html)): launch one CTA per output tile as a non-persistent kernel would, and let running workers call `clusterlaunchcontrol.try_cancel` to take a tile whose CTA has not launched yet. A static persistent scheduler cannot react when another kernel holds some SMs; CLC balances dynamically.

In the CUTLASS C++ API the same choices appear as names. The arch tag is `cutlass::arch::Sm100`; the dispatch policy picks 1-SM or 2-SM UMMA (`KernelTmaWarpSpecialized1SmSm100` or `KernelTmaWarpSpecialized2SmSm100`); the tile shape you pass is the *MMA* tile, which for 2-SM kernels spans the pair, and the cluster's first mode must be a multiple of 2. The SM100 docs list the valid shapes: dense 2-SM FP16 kernels accept 256x128x64 among others (4 x MMA-K, with MMA-K = 16).

```
// Dense FP16 GEMM on SM100 with 2-SM (CTA pair) MMA.
using MmaTileShape = Shape<_256,_128,_64>;   // one tcgen05.mma tile across the pair
using ClusterShape = Shape<_2,_1,_1>;         // first mode a multiple of 2 for 2SM
using CollectiveEpilogue = typename cutlass::epilogue::collective::CollectiveBuilder<
    cutlass::arch::Sm100, cutlass::arch::OpClassTensorOp,
    MmaTileShape, ClusterShape, cutlass::epilogue::collective::EpilogueTileAuto,
    float, float,                                         // accumulator, compute
    cutlass::half_t, cutlass::layout::RowMajor, 8,        // C
    cutlass::half_t, cutlass::layout::RowMajor, 8,        // D
    cutlass::epilogue::TmaWarpSpecialized2Sm>::CollectiveOp;
using CollectiveMainloop = typename cutlass::gemm::collective::CollectiveBuilder<
    cutlass::arch::Sm100, cutlass::arch::OpClassTensorOp,
    cutlass::half_t, cutlass::layout::RowMajor, 8,        // A
    cutlass::half_t, cutlass::layout::ColumnMajor, 8,     // B
    float, MmaTileShape, ClusterShape,
    cutlass::gemm::collective::StageCountAutoCarveout<
        static_cast<int>(sizeof(typename CollectiveEpilogue::SharedStorage))>,
    cutlass::gemm::KernelTmaWarpSpecialized2SmSm100>::CollectiveOp;
```
*Adapted from the builder skeleton in CUTLASS's Blackwell SM100 GEMMs document, with the dense dispatch policy from its tile-shape table. Assumes `using namespace cute;` (for Shape, _256). Syntax-checked against a stub header, not compiled.*

```
# CuTe DSL Blackwell dense GEMM, from the example's docstring. Needs a B200-class GPU.
# Run from the root of the CUTLASS repository.
python examples/python/CuTeDSL/cute/blackwell/kernel/dense_gemm/dense_gemm.py \
  --ab_dtype Float16 --c_dtype Float16 --acc_dtype Float32 \
  --mma_tiler_mn 256,128 --cluster_shape_mn 2,1 \
  --mnkl 8192,8192,8192,1 --use_tma_store --use_2cta_instrs
# --use_2cta_instrs   tcgen05.mma cta_group::2 (CTA pairs); tiler M must be 128 or 256
# --cluster_shape_mn  cluster M must be a multiple of 2 with 2-CTA instructions
# --use_tma_store     epilogue: TMEM to registers to smem, then TMA store
```
*The flag constraints are quoted from the example's own docstring. Read its kernel body with this lesson's names in mind: TMA loads, a single-thread UMMA issue, tcgen05.ld in the epilogue.*

> **key:** Blackwell moves the accumulator out of registers into Tensor Memory and the MMA issue down to one thread. Kernels become a set of small specialized warps (TMA, MMA, epilogue) connected by pipelines, and a CTA pair shares one MMA to halve operand traffic.

> **warn:** Blackwell is not one target. SM100 code (tcgen05, TMEM, CTA pairs) does not run on consumer Blackwell (compute capability 12.0), which lacks Tensor Memory, and Hopper's wgmma does not run on SM100. Check the compute capability before choosing a CUTLASS kernel family, and compile for the arch-specific target: sm_90a for wgmma, sm_100a (or the family target sm_100f) for tcgen05.

**Quiz:** A persistent Blackwell kernel uses 128x256 FP32 accumulators with 2 accumulator stages. How much of the SM's Tensor Memory do they occupy?
A. All 512 columns
B. 256 of 512 columns
C. 128 of 512 columns
D. It uses registers, not TMEM

*Answer:* A. All 512 columns. Each 128x256 FP32 accumulator takes 256 columns (one per N, one lane per row). Two stages take 256 x 2 = 512, the whole TMEM. That is why 2 is the natural accumulator stage count for the largest 1-CTA tile.

**Quiz:** Why can the epilogue of tile i overlap the MMAs of tile i+1 on Blackwell without a second consumer warpgroup as in Hopper's Ping-Pong?
A. Because tcgen05.mma is synchronous
B. Because the epilogue runs on the TMA unit
C. Because the accumulators live in TMEM, which holds two accumulator buffers, and one MMA thread can target the free one
D. Because Blackwell has no epilogue

*Answer:* C. Because the accumulators live in TMEM, which holds two accumulator buffers, and one MMA thread can target the free one. The MMA warp issues UMMA into accumulator stage 1 while the epilogue warps drain stage 0 with tcgen05.ld. On Hopper the accumulators lived in the consumer warpgroup's registers, so overlap needed a second warpgroup with its own registers.

**Quiz:** A 2-SM UMMA with a 256x128 tile and bK = 64 in FP16. How many bytes of A and B does each CTA stage per k-tile?
A. 32768
B. 49152
C. 16384
D. 24576

*Answer:* D. 24576. Each CTA loads its half of A (128 x 64 x 2 = 16384 bytes) and half of B (64 x 64 x 2 = 8192 bytes): 24576. Two independent 128x128 CTAs would stage 32768 each, because both would load the same B tile.

## Lesson 10: The CUTLASS 3.x API, epilogues and tuning tradeoffs

CUTLASS 3.x organizes all of this into five layers, from the hardware up:

1. **Atom**: `cute::Mma_Atom`, `cute::Copy_Atom`, one instruction.
2. **Tiled MMA and Copy**: `cute::TiledMma`, `cute::TiledCopy`, spatial arrangements of atoms.
3. **Collective**: `CollectiveMma` (the mainloop over k-tiles, with its pipeline) and the collective epilogue. NVIDIA's blog calls these *temporal micro-kernels*.
4. **Kernel**: `cutlass::gemm::kernel::GemmUniversal`, which composes a mainloop and an epilogue and schedules them over output tiles.
5. **Device**: `GemmUniversalAdapter`, the host-side handle you launch.

**Animation: CUTLASS 3.x layers and where choices live**
1. Bottom up: atoms are single instructions; TiledMma and TiledCopy arrange them in space across threads and values.
2. Collectives arrange work in time: the mainloop pipelines k-tiles with TMA and barriers, the epilogue post-processes the accumulators.
3. The kernel composes one mainloop and one epilogue and decides which output tile each CTA computes; the device adapter launches it from the host.

```
using CollectiveEpilogue = typename cutlass::epilogue::collective::CollectiveBuilder<
    cutlass::arch::Sm90, cutlass::arch::OpClassTensorOp,
    TileShape, ClusterShape, cutlass::epilogue::collective::EpilogueTileAuto,
    ElementAccumulator, ElementAccumulator,
    ElementC, LayoutC, AlignmentC, ElementC, LayoutC, AlignmentC,
    cutlass::epilogue::collective::EpilogueScheduleAuto>::CollectiveOp;

using CollectiveMainloop = typename cutlass::gemm::collective::CollectiveBuilder<
    cutlass::arch::Sm90, cutlass::arch::OpClassTensorOp,
    ElementA, LayoutA, AlignmentA, ElementB, LayoutB, AlignmentB,
    ElementAccumulator, TileShape, ClusterShape,
    cutlass::gemm::collective::StageCountAutoCarveout<
        static_cast<int>(sizeof(typename CollectiveEpilogue::SharedStorage))>,
    cutlass::gemm::collective::KernelScheduleAuto>::CollectiveOp;

using GemmKernel = cutlass::gemm::kernel::GemmUniversal<
    Shape<int,int,int>, CollectiveMainloop, CollectiveEpilogue>;
using Gemm = cutlass::gemm::device::GemmUniversalAdapter<GemmKernel>;
```
*A fragment adapted from CUTLASS example 48 (Hopper warp-specialized GEMM): the element types, layouts, alignments, TileShape (128x128x32) and ClusterShape (4x2x1, a cluster as in lesson 8) are declared earlier in the example. The epilogue's shared memory is carved out before stages are counted.*

The **epilogue** runs after the mainloop. The accumulator-to-thread mapping that is best for the MMA is not a coalesced pattern for global memory, so the classic epilogue exchanges data through shared memory and then stores with wide, contiguous accesses. It is also where elementwise work is fused: alpha and beta scaling, bias, activations, type conversion. CUTLASS 3.x composes such fusions with **Epilogue Visitor Trees** (EVT), so the output is written once instead of being reread by a separate kernel. An EVT writes the fused work as a tree: inputs such as the accumulators, C or a bias vector at the leaves, operations such as scale, add and activation at the inner nodes, evaluated for every output element.

**Animation: EVT for D = ReLU(beta*C + (alpha*acc + bias))**
1. Leaves fetch inputs per output element: the accumulator, the source C, scalars alpha and beta, and a bias vector broadcast along N (one value per row of D). Node names drop CUTLASS's Sm90 prefix.
2. Inner nodes are Sm90Compute with an elementwise op. The first multiply_add forms `alpha*acc + bias`; the second forms `beta*C` + that, which is CUTLASS's Sm90LinCombPerRowBias.
3. Sm90LinCombPerRowBiasEltAct wraps that tree in one more Compute node with the activation. The whole tree is evaluated in registers on each accumulator fragment before D is stored once.

```
// D = ReLU(alpha * acc + beta * C + per-row bias), as one epilogue fusion
using FusionOp = cutlass::epilogue::fusion::LinCombPerRowBiasEltAct<
    cutlass::epilogue::thread::ReLu,      // activation applied last
    cutlass::half_t,                      // ElementOutput (D)
    float,                                // ElementCompute
    cutlass::half_t>;                     // ElementBias
using CollectiveEpilogue = typename cutlass::epilogue::collective::CollectiveBuilder<
    cutlass::arch::Sm90, cutlass::arch::OpClassTensorOp,
    TileShape, ClusterShape, cutlass::epilogue::collective::EpilogueTileAuto,
    float, float,
    cutlass::half_t, cutlass::layout::RowMajor, 8,
    cutlass::half_t, cutlass::layout::RowMajor, 8,
    cutlass::epilogue::collective::EpilogueScheduleAuto,
    FusionOp>::CollectiveOp;
```
*The fusion operation is from cutlass/epilogue/fusion/operations.hpp; its SM90 implementation is the EVT tree in the figure (sm90_callbacks_tma_warpspecialized.hpp). Passed as the builder's last argument; TileShape and ClusterShape as above; syntax-checked against a stub header.*

Hopper offers two persistent warp-specialized schedules. In **Cooperative**, two consumer warpgroups split one output tile in half along M, which lowers register pressure per warpgroup and allows bigger tiles. In **Ping-Pong**, the two consumer warpgroups work on *different* tiles, so one runs its epilogue while the other keeps the Tensor Cores busy. Both are persistent: CTAs are launched to fill the SMs and fetch tiles from a tile scheduler in a loop.

Count the registers to see why. A 128x256 tile with FP32 accumulators holds 128 x 256 = 32768 values. **Cooperative** splits it over two consumer warpgroups, 256 threads, so **128 accumulator registers per thread**. **Ping-Pong** gives the whole tile to one warpgroup: 32768 / 128 = **256 per thread**. CUTLASS's SM90 warp-specialized kernels shift registers from the producer to the consumers (`warpgroup_reg_dealloc` down to 40 for the producer, `warpgroup_reg_alloc` up to 232 for consumers), and 256 accumulators alone already exceed 232 (and the hardware's limit of 255 registers per thread). So a Ping-Pong kernel uses a tile with half as many accumulators per warpgroup, such as 128x128 or 64x256 at 128 registers per thread, and gets its speed from the overlap instead.

**Animation: Cooperative versus Ping-Pong, three output tiles**
1. Simplified model: a tile needs 8 units of Tensor Core work and 2 units of epilogue. Cooperative: both warpgroups share each tile, so the Tensor Cores idle during every epilogue. 3 tiles end at 30.
2. Ping-Pong: each warpgroup owns whole tiles and they take turns on the Tensor Cores. WG 1's epilogue hides under WG 2's mainloop, so the last tile finishes at 26.

Tile choice also has to respect the size of the GPU. An H100 SXM5 (the socketed server module; the PCIe card version has 114) has 132 SMs. With one CTA per SM, output tiles run in **waves** of 132. For $M=N=4096$ and 128x128 tiles, 1024 tiles need 8 waves and the last one has only 100 tiles: 97% average utilization. For $M=N=1536$, 144 tiles need 2 waves and the second has only 12: about 55%.

**Animation: Tiles per wave on 132 SMs (128x128 tiles)**
1. M = N = 4096: 1024 tiles. Seven full waves, then 100 tiles in wave 8, so 32 SMs idle at the end.
2. M = N = 1536: 144 tiles. One full wave, then 12 tiles while 120 SMs idle. Total work is 144 / 264 slots, about 55%.

CUTLASS's remedies for problems that do not fill the machine:

- **Split-K** partitions K across CTAs and reduces the partial results (a separate reduction kernel in the classic form), useful when M and N are small but K is large.
- **Stream-K** (`cutlass::gemm::StreamKScheduler`), a work-centric decomposition, gives persistent CTAs equal shares of all the k-iterations, so one tile may be split between CTAs.
- **Predication** handles tiles that overhang the matrix edge by guarding each load and store with an in-bounds flag (a predicate), at some cost in the mainloop.

When you want the same ideas in Python, CUTLASS 4 adds the **CuTe DSL**, which exposes the same layouts, tensors, atoms and pipelines and compiles kernels just in time (JIT), when they are first called from Python.

A worked stream-K case, in the setting of the bar chart: M = N = 1536 with 128x128 tiles is 144 tiles, and with K = 4096 and bK = 64 each tile is 64 k-iterations, 9216 in total. Data-parallel needs 2 waves, so the critical path is 128 iterations. Stream-K gives 132 persistent CTAs equal shares: 9216 / 132 = 69.8, so 108 CTAs get 70 iterations and 24 get 69. CTA 0 does all of tile 0 and the first 6 iterations of tile 1; CTA 1 finishes tile 1 (58 iterations) and starts tile 2. Counting with a script, 128 of the 144 tiles end up split across 2 CTAs and 16 stay whole.

$$
\text{critical path} = \left\lceil \tfrac{144 \cdot 64}{132} \right\rceil = 70 \text{ iterations (stream-K)} \quad \text{vs} \quad 2 \cdot 64 = 128 \text{ (two waves)}
$$
*Simplified: ignores the fixup and cache effects. Every split tile needs a fixup: the other CTAs write partial accumulators to a global workspace, and one CTA waits, adds them and runs the epilogue (the CTA that began the tile in Osama et al. 2023; the one with the final k-range in CUTLASS).*

The fixup is not free, and stream-K has a subtler cost: CTAs start at different k offsets, so they stop sharing A and B k-tiles in L2 at the same time. Colfax's stream-K tutorial, following the Stream-K paper, describes the answer, a hybrid: run ordinary data-parallel waves while they are full and use stream-K only for the last full wave plus the partial one. Which tile shape, split and schedule win for a given problem is a search problem, and searching such spaces efficiently is beyond this course.

> **key:** Fast CUTLASS kernels come from a few choices: tile shape (reuse versus occupancy and wave fit), stage count (latency hiding versus shared memory), kernel schedule (cooperative or ping-pong) and the epilogue fusion. CuTe layouts make each choice a type parameter instead of a rewrite.

> **warn:** A tile that maximizes arithmetic intensity can still lose: it may leave a tail wave, spill registers, or leave too little shared memory for stages. Measure with the CUTLASS profiler across candidate configurations rather than trusting one formula.

**Quiz:** A model has M = 512, N = 512, K = 16384 GEMMs, and a 128x128 tile kernel launches only 16 CTAs on a 132-SM GPU. Which CUTLASS technique targets this case most directly?
A. Ping-Pong schedule
B. Split-K or Stream-K across the K dimension
C. More pipeline stages
D. A larger 256x128 tile

*Answer:* B. Split-K or Stream-K across the K dimension. With only 16 output tiles, most SMs idle no matter how each CTA is pipelined. Splitting K (split-K or stream-K) creates more parallel work and reduces the partial sums. A larger tile makes even fewer CTAs.

**Quiz:** What is the main benefit of the Ping-Pong schedule over Cooperative on Hopper?
A. It needs no shared memory for the epilogue
B. It uses one consumer warpgroup instead of two
C. It removes the producer warp
D. One warpgroup's epilogue overlaps the other warpgroup's MMAs, keeping Tensor Cores busy

*Answer:* D. One warpgroup's epilogue overlaps the other warpgroup's MMAs, keeping Tensor Cores busy. CUTLASS's docs describe Ping-Pong as giving each consumer warpgroup a different output tile so the epilogue of one overlaps the math of the other. Cooperative instead splits one tile across both warpgroups, which lowers register pressure.

**Quiz:** A Hopper kernel wants a 128x256 FP32-accumulator tile. Why is that tile a natural fit for Cooperative but not for Ping-Pong?
A. Ping-Pong cannot use TMA
B. Cooperative uses more shared memory stages
C. In Ping-Pong one warpgroup holds all 32768 accumulators, 256 per thread, above the 232 registers CUTLASS gives each consumer thread
D. Cooperative has no epilogue

*Answer:* C. In Ping-Pong one warpgroup holds all 32768 accumulators, 256 per thread, above the 232 registers CUTLASS gives each consumer thread. Cooperative splits the tile over 256 consumer threads, 128 accumulators each. Ping-Pong assigns whole tiles to one 128-thread warpgroup, so the same tile would need 256 accumulator registers per thread before any operand or address registers.

## Lesson 11: Build it: a CuTe DSL GEMM from layouts to TFLOP/s

Layouts and pipelines only become real once you have built one and watched a wrong layout produce wrong numbers. This lesson has three parts. Part 1 runs on any laptop CPU: a NumPy GEMM that walks the CTA, warp and MMA levels and counts the bytes each level moves, then a check that a TiledMMA's C partition gives every element exactly one owner. Part 2 needs an NVIDIA GPU (a rented or hosted Linux machine): run the CuTe DSL Ampere GEMM, verify it and compute TFLOP/s. Part 3 sweeps tile shapes and stage counts and explains the winners with the arithmetic of lessons 8 and 10.

```
import numpy as np, sys
M = N = K = 256
bM, bN, bK = 128, 128, 32               # CTA tile
wM = wN = int(sys.argv[1]) if len(sys.argv) > 1 else 64   # warp tile
mM, mN, mK = 16, 8, 16                  # MMA instruction tile
rng = np.random.default_rng(0)
A = rng.standard_normal((M, K)).astype(np.float16)
B = rng.standard_normal((K, N)).astype(np.float16)
C = np.zeros((M, N), np.float32)
g2s = s2r = mmas = 0                    # elements moved, MMAs issued
for m0 in range(0, M, bM):
  for n0 in range(0, N, bN):            # one CTA per output tile
    for k0 in range(0, K, bK):          # mainloop: one k-tile
      sA, sB = A[m0:m0+bM, k0:k0+bK], B[k0:k0+bK, n0:n0+bN]
      g2s += sA.size + sB.size
      for wm in range(0, bM, wM):
        for wn in range(0, bN, wN):     # one warp
          rA = sA[wm:wm+wM].astype(np.float32)
          rB = sB[:, wn:wn+wN].astype(np.float32)
          s2r += rA.size + rB.size
          for kk in range(0, bK, mK):
            for i in range(0, wM, mM):
              for j in range(0, wN, mN):
                C[m0+wm+i:m0+wm+i+mM, n0+wn+j:n0+wn+j+mN] += \
                    rA[i:i+mM, kk:kk+mK] @ rB[kk:kk+mK, j:j+mN]
                mmas += 1
ref = A.astype(np.float64) @ B.astype(np.float64)
flops = 2 * M * N * K
print("max abs error:", float(np.abs(C - ref).max()), " MMAs:", mmas)
print("global to shared FLOP/byte:", flops / (2 * g2s))
print("shared to register FLOP/byte:", flops / (2 * s2r))
# output:
# max abs error: 1.0788440704345703e-05  MMAs: 8192
# global to shared FLOP/byte: 64.0
# shared to register FLOP/byte: 32.0
```
*Part 1a, run on a CPU with NumPy (FP16 inputs, FP32 accumulation, 16x8x16 MMA tiles). Each level reuses what the level above staged: 64 FLOP per byte from global memory matches lesson 1's b/2 for b = 128.*

**Predict:** Save the script as tiled_gemm.py and run it with a 32x32 warp tile (`python3 tiled_gemm.py 32`), so the CTA has 4x4 warps. What happens to the two FLOP-per-byte numbers?

*Answer:* Global to shared stays at **64.0**: the CTA tile did not change. Shared to register halves to **16.0**: a warp tile of $w \times w$ reads $2wb_K$ elements for $2w^2b_K$ FLOPs, so its intensity is $w/2$ FLOP per byte in FP16, 16 for w = 32 instead of 32 for w = 64. The run prints exactly that, with the same error and 8192 MMAs. Bigger warp tiles reuse shared memory better but need more registers per thread.

```
from collections import Counter
def layout(shape, stride):                    # flat CuTe layout as a function
    def f(i):
        idx = 0
        for s, d in zip(shape, stride):
            idx += (i % s) * d; i //= s
        return idx
    return f

bM, bN = 128, 128
# SM80 16x8x16 atom C layout ((4,8),(2,2)):((32,1),(16,8)): (lane, v) to m + 16n
atom_c = layout((4, 8, 2, 2), (32, 1, 16, 8))
owner, per_thread = Counter(), Counter()
for rm in range(bM // 32):
  for rn in range(bN // 32):
    for vn in range(2):                       # Tile<_32,_32,_16>: 2 atoms along N
      for wm in range(2):
        for wn in range(2):                   # 2x2 warps = 128 threads
          for lane in range(32):
            for v in range(4):
              c = atom_c(lane + 32 * v)
              m = rm * 32 + wm * 16 + c % 16
              n = rn * 32 + vn * 16 + wn * 8 + c // 16
              owner[m, n] += 1
              per_thread[lane + 32 * (wm + 2 * wn)] += 1
print("elements covered:", len(owner), "of", bM * bN)
print("owners per element:", set(owner.values()))
print("threads:", len(per_thread), "accumulators each:", set(per_thread.values()))
print("lane 5 of warp 0 holds (m,n):",
      [(atom_c(5 + 32 * v) % 16, atom_c(5 + 32 * v) // 16) for v in range(4)])
# output:
# elements covered: 16384 of 16384
# owners per element: {1}
# threads: 128 accumulators each: {128}
# lane 5 of warp 0 holds (m,n): [(1, 2), (1, 3), (9, 2), (9, 3)]
```
*Part 1b: a model of the C partition for the tensorop_gemm defaults (128x128 tile, 2x2 warps of the SM80 16x8x16 atom). In C++, print(mmaC) or print_latex(mmaC) on the host shows CuTe's real layout (sgemm_sm80 has both calls in a disabled #if 0 block; enable it to see the layout); this check asserts the property the kernel relies on.*

**Predict:** Introduce a bug: compute n as `rn * 32 + vn * 8 + wn * 8` instead of `rn * 32 + vn * 16 + wn * 8`. What do the checks print?

*Answer:* Two atom columns now land on the same 8 columns, so the partition overlaps itself and leaves gaps: the run prints **elements covered: 12288 of 16384** and **owners per element: {1, 2}**, while threads and accumulators per thread look perfectly normal. On a GPU the same mistake gives no error, just a C matrix where a quarter of the outputs are never written and others are written twice. Only a reference check catches it.

Part 2 needs Linux (or Windows) with an NVIDIA driver; the CuTe DSL quick start lists the supported systems and does not include macOS. Install `nvidia-cutlass-dsl`, plus `torch` for the reference, and run the Ampere tensor core example. Time `torch.matmul` on the same tensors too: cuBLAS is the default for a plain GEMM, and CUTLASS and CuTe are for fusions, layouts or types the library lacks. It checks its result against `torch.bmm` within a tolerance before timing, then prints the time per iteration in microseconds. Its tile shape and stage count are class constants, `_CTA_TILER_FP16_BF16 = (128, 128, 32)` and `self.num_stages = 4`: edit them to run a sweep. Use an Ampere-or-newer GPU; Hopper and Blackwell runs (H100, B200) are optional and only needed for the DSL's SM90 and SM100 examples.

```
# Linux with an NVIDIA GPU (SM80 or newer).
pip install nvidia-cutlass-dsl torch
git clone https://github.com/NVIDIA/cutlass.git && cd cutlass
python examples/python/CuTeDSL/cute/ampere/kernel/dense_gemm/tensorop_gemm.py \
  --mnkl 8192,8192,8192,1 --atom_layout_mnk 2,2,1 \
  --ab_dtype Float16 --c_dtype Float16 --acc_dtype Float32 \
  --a_major m --b_major n --c_major n --use_cold_l2
# prints: [DSL INFO] Execution time: <t> microseconds per iteration, then PASS

# sweep: edit the class constants in tensorop_gemm.py and rerun
#   _CTA_TILER_FP16_BF16 = (128, 128, 32)   try (128, 256, 32), (256, 128, 32), (64, 128, 32)
#   self.num_stages = 4                      try 3 and 5
```
*Command and flags from the example's docstring and argument parser. The quick start recommends using setup.sh from the same commit when running examples from the repository.*

$$
\text{TFLOP/s} = \frac{2MNK}{t \cdot 10^{12}}, \qquad \text{share of peak} = \frac{\text{TFLOP/s}}{\text{dense FP16 Tensor Core peak of the card}}
$$
*t in seconds (the example prints microseconds). For M = N = K = 8192, 2MNK is about 1.1 x 10^12 FLOP. Take the peak from the GPU's datasheet for dense (not sparse) FP16 with FP32 accumulation.*

Part 3: run 4 tile shapes x 2 stage counts for two problem sizes, say 8192 cubed and 1536 x 1536 x 4096, and tabulate TFLOP/s. Then explain each winner with numbers you can compute before running: tiles and waves on your SM count (the plot below), shared memory per stage and how many stages fit (lesson 8), accumulators per thread (lesson 5). A wave is the SM count times the number of CTAs that fit on one SM at once, limited by shared memory, registers and threads. The Hopper warp-specialized kernels of lessons 8 and 10 fill shared memory, so one CTA fits per SM; this Ampere example uses 64 KiB of shared memory and 128 threads, so two or more fit, and Nsight Compute's waves-per-SM figure gives the number. For CUTLASS C++ kernels, `cutlass_profiler --operation=Gemm --m=... --n=... --k=...` with `--cta_m`, `--cta_n`, `--cta_k` filters and `--output=results.csv` does the same sweep over prebuilt kernels. How to search large spaces of configurations efficiently is beyond this course.

**Animation: Wave efficiency: tiles over tile slots**
1. On a 132-SM GPU the efficiency drops sharply just past each multiple of 132 tiles, to about 0.5 after the first (133 of 264 slots) and less deeply after later ones: 144 tiles of a 1536x1536 output with 128x128 tiles use 144 of 264 slots.
2. Shrinking the tile to 64x64 makes 576 tiles: 5 waves, 576 of 660 slots, 87%. Better wave fit, but half the per-tile intensity (lesson 1). Measuring decides.
3. Set S to your own GPU's SM count (torch.cuda.get_device_properties(0).multi_processor_count) before reading the winners of a sweep.

> **key:** Check before you time. A wrong layout rarely crashes; it writes plausible numbers in the wrong places. Assert ownership on the CPU, compare against a reference on the GPU with a tolerance, and only then compute TFLOP/s.

> **warn:** Benchmark with warmup and many repeats: the first call of a CuTe DSL kernel includes JIT compilation, and a warm L2 can flatter small problems (the example's `--use_cold_l2` rotates buffers). Report the problem size, data types, tile shape and stage count with every number.

**Quiz:** Suppose the Ampere example prints 5000 microseconds per iteration for M = N = K = 8192. What throughput is that?
A. About 440 TFLOP/s
B. About 110 TFLOP/s
C. About 0.22 TFLOP/s
D. About 220 TFLOP/s

*Answer:* D. About 220 TFLOP/s. 2MNK = 2 x 8192^3, about 1.0995 x 10^12 FLOP. Divided by 0.005 s that is about 2.2 x 10^14 FLOP/s, 220 TFLOP/s. On an A100 (312 TFLOP/s dense FP16 Tensor Core peak) that is 70% of peak. Forgetting the factor 2 gives 110; using milliseconds as seconds gives 0.22.

**Quiz:** A sweep at M = N = 1536, K = 4096 on a Hopper GPU with 132 SMs, using a warp-specialized kernel that fits one CTA per SM, finds 64x128 tiles beating 128x128. Which explanation fits the arithmetic best?
A. 64x128 has higher arithmetic intensity
B. 288 tiles fill 3 waves of 132 at 73% instead of 144 tiles at 55%
C. 64x128 needs more shared memory, so more stages fit
D. Smaller tiles always run faster

*Answer:* B. 288 tiles fill 3 waves of 132 at 73% instead of 144 tiles at 55%. 128x128 gives 144 tiles: 2 waves, 144 / 264 = 55% of slots busy. 64x128 gives 288 tiles: 3 waves, 288 / 396 = 73%. Its intensity is lower (about 43 versus 64 FLOP per byte) and it needs less shared memory per stage, not more; wave fit is what changed.

## Sources

- [CUTLASS repository (NVIDIA/cutlass)](https://github.com/NVIDIA/cutlass)
- [CUTLASS docs: Efficient GEMM in CUDA](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/efficient_gemm.html)
- [CuTe docs: Layouts](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/cute/01_layout.html)
- [CuTe docs: Layout algebra](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/cute/02_layout_algebra.html)
- [CuTe docs: MMA atoms and TiledMMA](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/cute/0t_mma_atom.html)
- [CuTe docs: dense GEMM tutorial](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/cute/0x_gemm_tutorial.html)
- [CUTLASS 3.x GEMM API](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/gemm_api_3x.html)
- [CUTLASS synchronization primitives (pipelines)](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/pipeline.html)
- [NVIDIA blog: CUTLASS: Fast Linear Algebra in CUDA C++](https://developer.nvidia.com/blog/cutlass-linear-algebra-cuda/)
- [NVIDIA blog: CUTLASS 3.x orthogonal, reusable, composable abstractions](https://developer.nvidia.com/blog/cutlass-3-x-orthogonal-reusable-and-composable-abstractions-for-gemm-kernel-design/)
- [NVIDIA blog: Hopper architecture in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
- [CuTe DSL quick start](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/quick_start.html)
- [Cecka: CuTe Layout Representation and Algebra (arXiv)](https://arxiv.org/abs/2603.02298)
- [CuTe source: swizzle.hpp (Swizzle<B,M,S>)](https://github.com/NVIDIA/cutlass/blob/main/include/cute/swizzle.hpp)
- [CuTe tutorial: sgemm_sm80.cu (cp.async, ldmatrix, swizzle)](https://github.com/NVIDIA/cutlass/blob/main/examples/cute/tutorial/sgemm_sm80.cu)
- [NVIDIA PTX ISA (cp.async, ldmatrix, mma, wgmma, tcgen05)](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html)
- [Colfax Research: WGMMA on Hopper (GMMA swizzle atoms)](https://research.colfax-intl.com/cutlass-tutorial-wgmma-hopper/)
- [Colfax Research: TMA on Hopper (including multicast)](https://research.colfax-intl.com/tutorial-hopper-tma/)
- [CUTLASS docs: Blackwell SM100 GEMMs](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/blackwell_functionality.html)
- [Colfax Research: Blackwell GEMM with Tensor Memory](https://research.colfax-intl.com/cutlass-tutorial-writing-gemm-kernels-using-tensor-memory-for-nvidia-blackwell-gpus/)
- [Colfax Research: Blackwell GEMM with clusters and CTA pairs](https://research.colfax-intl.com/cutlass-tutorial-gemm-with-thread-block-clusters-on-nvidia-blackwell-gpus/)
- [Osama et al.: Stream-K (arXiv)](https://arxiv.org/abs/2301.03598)
- [CuTe DSL examples (CUTLASS repository)](https://github.com/NVIDIA/cutlass/tree/main/examples/python/CuTeDSL)
- [CUTLASS docs: CUTLASS Profiler](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/profiler.html)
