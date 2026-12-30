# Vector database internals: SIMD kernels, segments and disk

What runs under a vector query: SIMD, int8 and bit kernels, batched GEMM scans, cache misses in graph walks, segments and tombstones, WAL, mmap and disk ANN, shards, replicas and consistency.

Search and retrieval · Advanced · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/vector-database-internals

Why it matters: Distance kernels use SIMD over ANN index data.

Prerequisites: [Vector search and ANN: HNSW, IVF, PQ and production indexes](https://devdump.katkode.com/courses/study-vector-search-and-ann-hnsw.md), [SIMD: AVX2, AVX-512, Arm Neon and SVE from the lanes up](https://devdump.katkode.com/courses/simd.md)

## What you will learn

- Compute FLOPs, bytes and cache lines per distance and explain why vector scans are memory-bound
- Explain how SIMD distance kernels use lanes, FMA, multiple accumulators, horizontal sums and tails
- Explain how int8, binary and lookup-table kernels compute distances and where integer overflow can bite
- Explain why graph traversal is dominated by cache misses and how layout and prefetching reduce them
- Compute when batching queries turns a flat scan into a compute-bound GEMM, and what it costs in precision
- Trace writes, deletes and merges through immutable segments, tombstone bitsets and compaction
- Choose between in-memory, mmap and disk-based ANN designs, and explain how a WAL makes writes durable
- Explain shard routing, per-shard top-k and replicas, and when a write becomes visible under each consistency setting

## Lesson 1: Why one vector distance is mostly a memory problem

From the HNSW course you know that a query walks a proximity graph and computes the distance from the query to every neighbor it examines. A single query typically evaluates hundreds to thousands of such distances. This course is about what happens underneath that loop inside a vector database: the **distance kernel** (the tight function that computes one distance), how vectors and graph links sit in memory, how data is split into **segments** on disk, and how writes survive crashes.

Start with one distance between a query $q$ and a stored vector $x$, both 768-dimensional 32-bit floats (fp32), a common size for text embeddings.

- **Dot product** $\sum_i q_i x_i$: 768 multiplies and 767 adds, about $2d = 1{,}536$ floating-point operations (FLOPs).
- **Squared L2** $\sum_i (q_i - x_i)^2$: a subtract, a multiply and an add per dimension, about $3d = 2{,}304$ FLOPs.

The query is reused for every candidate, so it stays in the L1 cache. The stored vector is different each time and costs $4d = 3{,}072$ bytes to bring in.

$$
I_{\text{dot}} = \frac{2d\ \text{FLOPs}}{4d\ \text{bytes}} = 0.5\ \tfrac{\text{FLOP}}{\text{byte}} \qquad I_{L2} = \frac{3d}{4d} = 0.75\ \tfrac{\text{FLOP}}{\text{byte}}
$$
*Arithmetic intensity is FLOPs divided by bytes fetched. Dot product: 2d over 4d, or 0.5 FLOP per byte. Squared L2: 3d over 4d, or 0.75. The d cancels, so bigger embeddings do not raise the intensity.*

An intensity below 1 FLOP per byte is very low. Compare it with the machine's **ridge point**: peak FLOPs per second divided by memory bandwidth in bytes per second. A loop whose intensity is below the ridge is **memory-bound** (the core waits for data); above it, **compute-bound**. A core's peak is its SIMD lanes, times 2 (an FMA counts as a multiply and an add), times its FMA units, times the clock. The Roofline model and GPU bandwidth measurement course (not a prerequisite) draws the full chart; here we only need the ratio.

$$
P_{\text{peak}} = 16 \times 2 \times 2 \times 3\ \text{GHz} = 192\ \tfrac{\text{GFLOP}}{\text{s}} \qquad I_{\text{ridge}} = \frac{P_{\text{peak}}}{B} = \frac{192\ \text{GFLOP/s}}{20\ \text{GB/s}} = 9.6\ \tfrac{\text{FLOP}}{\text{byte}}
$$
*An assumed example core: two 16-lane AVX-512 FMA units at 3 GHz, fed 20 GB/s from DRAM (the bandwidth marked on the plot below). Its ridge sits about 19 times above the 0.5 of a dot product.*

Measured numbers tell the same story. Two cores of a laptop chip with high memory bandwidth reached 179 GFLOP/s on a 4,096 x 4,096 fp32 matrix multiply and 97.5 GB/s on a matrix-vector product over a 1 GB matrix (numpy, two threads, one run; a later rerun measured 238 GFLOP/s and 137 GB/s, a ridge of 1.7, and runs under load were lower, so treat measured roofs as rough), a ridge of 179 / 97.5 = 1.8 FLOP per byte. That chip has unusually high bandwidth per core, and the dot product is still 3.7 times below its ridge. So unless the vectors are already in cache, the core spends most of its time waiting for the 48 cache lines (64 bytes each) that make up one fp32 768-d vector.

**Animation: One 768-d dot product: FLOPs versus bytes fetched**
1. fp32: 1,536 FLOPs against 3,072 bytes (48 cache lines). Intensity 0.5 FLOP per byte: the arithmetic is cheap, the data movement is not.
2. fp16 storage (16-bit floats, 2 bytes per dimension): the same 1,536 FLOPs, but only 1,536 bytes (24 lines). Intensity doubles to 1.0, so a memory-bound scan can do about twice as many distances.
3. int8 storage (8-bit integers, 1 byte per dimension): 768 bytes (12 lines), intensity 2.0. This is why vector databases compress vectors; the product-quantization and RaBitQ courses shrink each vector to a short code.

If memory bandwidth is the limit, throughput is simply bandwidth divided by bytes per vector. The plot below uses that model: it assumes every stored vector comes from DRAM and the query is cached.

**Animation: Memory-bound ceiling: distances per second versus bandwidth**
1. At 20 GB/s, fp32 768-d vectors cap out at 20e9 / 3,072 = 6.5 million distances per second, no matter how fast the SIMD unit is. Simplified: real scans hit caches for part of the data.
2. Halving and quartering bytes per dimension doubles and quadruples the ceiling (13.0 and 26.0 million per second at 20 GB/s).
3. Doubling d to 1,536 halves every curve. Wider embeddings cost bandwidth linearly.

**Predict:** You port an exact (brute-force) scan over 768-d fp32 vectors from SSE (the older 128-bit x86 SIMD instructions, 4 lanes) to AVX-512 (the 512-bit ones, 16 lanes). The dataset is 30 GB, far larger than the caches. What speedup do you expect?

*Answer:* Much less than 4x. The kernel now needs a quarter of the instructions, but each distance still needs 3,072 bytes from DRAM, and at 0.5 FLOP per byte the loop was already waiting on memory. Wider SIMD pays off fully only when data is in cache (small segments, hot graph regions) or when vectors are compressed so that more distances fit in each byte fetched.

> **key:** At hundreds of dimensions, a distance does about 0.5 to 0.75 FLOPs per byte of vector it reads. SIMD makes the arithmetic cheap; after that, the bytes you move (and the cache misses you take) decide the speed.

> **warn:** A common mistake is to benchmark a distance kernel on a few thousand vectors that fit in L2 cache and extrapolate to a 100 GB index. The small benchmark measures compute; the real index measures memory. To see it, time the same flat search on 10 thousand and on 10 million vectors.

**Quiz:** Index A stores 1,536-d fp32 vectors. Index B stores 768-d int8 vectors. On a memory-bound scan, roughly how many more distances per second can B compute?
A. About the same, since both do one distance per vector
B. 2x, because B has half the dimensions
C. 8x, because B reads 768 bytes per vector instead of 6,144
D. 4x, because int8 is a quarter of fp32

*Answer:* C. 8x, because B reads 768 bytes per vector instead of 6,144. Bytes per vector set the ceiling. A reads 1,536 x 4 = 6,144 bytes, B reads 768 x 1 = 768 bytes, a ratio of 8. Half the dimensions and a quarter of the bytes per dimension multiply.

**Quiz:** A core peaks at 96 GFLOP/s and gets 12 GB/s of memory bandwidth. A dot-product scan over fp32 vectors has intensity 0.5 FLOPs per byte. Which bound applies, and how fast can the scan go?
A. Compute-bound: it can reach the full 96 GFLOP/s peak
B. Memory-bound: at most 6 GFLOP/s, a sixteenth of the peak
C. Memory-bound: at most 48 GFLOP/s, half of the peak
D. Compute-bound: 0.5 is above the ridge of 0.125

*Answer:* B. Memory-bound: at most 6 GFLOP/s, a sixteenth of the peak. The ridge is 96 / 12 = 8 FLOPs per byte, and 0.5 is far below it, so bandwidth sets the speed: 0.5 FLOPs per byte times 12 GB/s is 6 GFLOP/s, a sixteenth of the peak. Half the peak ignores bandwidth, and 12 / 96 = 0.125 divides the wrong way round.

## Lesson 2: SIMD distance kernels: lanes, FMA and the horizontal sum

The scalar loop `for (i...) s += a[i] * b[i]` handles one dimension per instruction. You already know SIMD registers hold several **lanes**: a 128-bit SSE or Arm Neon register holds 4 fp32 values, AVX2 (256-bit) holds 8 and AVX-512 holds 16.

Distance kernels also lean on **FMA** (fused multiply-add): one instruction computes $c + a \times b$ in every lane with a single rounding. A dot product is then just a stream of FMAs into an **accumulator** register, followed by one **horizontal sum** that adds the lanes together.

**Animation: A 16-d dot product with 8 AVX2 lanes**
1. The accumulator starts at zero in all 8 lanes. Each lane will own every 8th dimension: lane 0 gets dimensions 0 and 8, lane 7 gets 7 and 15.
2. FMA 1 loads dimensions 0 to 7 of a and b and adds the products lane by lane: acc = (2, 2, 0, 1, 0, 2, 2, 2). One instruction, eight multiply-adds.
3. FMA 2 does dimensions 8 to 15 into the same register: acc = (4, 2, 2, 1, 3, 4, 2, 5). The loop is done; the answer is spread across 8 lanes.
4. Horizontal sum, step 1: add the upper 4 lanes to the lower 4 (4+3, 2+4, 2+2, 1+5) = (7, 6, 4, 6).
5. Step 2: add lanes 2 and 3 onto lanes 0 and 1: (11, 12).
6. Step 3: 11 + 12 = 23, which matches the scalar dot product. The reduction takes log2(8) = 3 add steps and runs once per distance, not once per dimension.

```
#include <immintrin.h>
#include <stddef.h>

// Dot product of two fp32 vectors; d must be a multiple of 8 here.
float dot_avx2(const float *a, const float *b, size_t d) {
    __m256 acc = _mm256_setzero_ps();
    for (size_t i = 0; i < d; i += 8) {
        __m256 va = _mm256_loadu_ps(a + i);
        __m256 vb = _mm256_loadu_ps(b + i);
        acc = _mm256_fmadd_ps(va, vb, acc);       // acc += va * vb, 8 lanes
    }
    // Horizontal sum: 8 lanes to 4, then 2, then 1.
    __m128 s = _mm_add_ps(_mm256_castps256_ps128(acc),
                          _mm256_extractf128_ps(acc, 1));
    s = _mm_add_ps(s, _mm_movehl_ps(s, s));      // lanes 0,1 += lanes 2,3
    s = _mm_add_ss(s, _mm_shuffle_ps(s, s, 1));  // lane 0 += lane 1
    return _mm_cvtss_f32(s);
}
```
*A minimal AVX2 + FMA dot product. The final shuffles are the horizontal sum from the figure.*

**Animation: Vector instructions for one 768-d distance**
1. Dot product: 768 / lanes FMA instructions. 192 for 4 lanes, 96 for 8, 48 for 16, plus a few for the horizontal sum.
2. Squared L2 needs a subtract and an FMA per group of lanes ($t = x - y$, then acc += $t \times t$), so twice the instructions: 1,536, 384, 192, 96.

Real libraries differ in how they get there:

- **hnswlib** hand-writes intrinsics (C functions that each map to one SIMD instruction). Its AVX-512 inner product does four 16-lane FMAs per loop iteration (64 floats), all into a single accumulator register, so a 768-d vector takes exactly 12 iterations, then calls `_mm512_reduce_add_ps` for the horizontal sum. At index creation it picks AVX-512, AVX or SSE after checking the CPU.
- **FAISS** (Facebook AI Similarity Search, from Meta) writes plain loops and lets the compiler vectorize them. The loops are wrapped in `FAISS_PRAGMA_IMPRECISE_FUNCTION_BEGIN`, which on GCC enables `associative-math` and on Clang turns precise floating point off, so the compiler may reorder the sum into lanes. Each kernel is compiled once per SIMD level (AVX2, AVX-512, Arm Neon, SVE and others), and a dynamic-dispatch build picks the highest level the CPU supports at run time.
- **Lucene** (the Java search library under Elasticsearch and OpenSearch) uses the Java Vector API with four independent FMA accumulators, then adds them and reduces the lanes.

Why four accumulators? Each FMA into the same register must wait for the previous one to finish (a dependency chain several cycles long). With four registers, four independent chains are in flight at once, which hides that latency. This matters most when vectors are in cache; when they come from DRAM the loads dominate anyway.

hnswlib names its kernels by block size. A **SIMD16** kernel consumes the vectors in blocks of 16 floats and needs d to be a multiple of 16; a **SIMD4** kernel uses blocks of 4 and needs a multiple of 4. For any other d it uses a **residual** version: a SIMD body over the largest multiple of 16 (or 4), then a plain scalar loop for the few leftover elements, called the **tail**.

**Animation: hnswlib with d = 770: SIMD body plus a scalar tail**
1. hnswlib chooses this residual version when d is not a multiple of 16 or of 4 and d is above 16. For d = 770 the body handles 768 elements.
2. The SIMD body processes 48 blocks of 16 floats.
3. Two elements are left over. They are handled by the plain scalar loop.
4. hnswlib returns 1 minus the dot product, so larger similarity means smaller distance. For d = 768 the residual step is skipped: 768 is a multiple of 16, so the pure SIMD16 kernel is used.

A scalar tail is not the only option. [NumKong](https://github.com/ashvardanian/NumKong) (the library formerly called SimSIMD) uses AVX-512 **masked loads**: for the last partial block it builds a lane mask with `_bzhi_u32` (a bit instruction that clears every bit from position n upward, so exactly n low bits stay set, one per remaining element) and loads with `_mm256_maskz_loadu_ps`, so missing lanes read as zero and no scalar loop is needed. Its AVX-512 f32 (fp32) dot product also widens to fp64 (64-bit doubles) before accumulating, trading speed for accuracy.

**Predict:** Take two random unit vectors in 768-d fp32. Compute their dot product (a) sequentially in fp32, (b) with 8 lane accumulators, (c) with 16 lane accumulators. Will the three answers be identical?

*Answer:* No. With a fixed random seed the fp64 reference was 0.041216347; sequential fp32 gave 0.041216370, 8 lanes 0.041216351 and 16 lanes 0.041216347. Floating-point addition is not associative, so every summation order rounds differently. The errors here are around $10^{-8}$, harmless for ranking in almost all cases, but two near-tied candidates can swap order between a scalar and a SIMD build. Tests should compare distances with a tolerance.

> **warn:** SIMD kernels are not bit-identical to the scalar loop. FAISS explicitly allows reassociation in its distance loops; that is a deliberate choice, not a bug. Do not assert exact equality of distances across CPUs or builds.

> **tip:** If your embeddings are normalized at insert time, cosine similarity equals the dot product, so the database can run the cheaper dot kernel and skip computing norms per distance.

**Quiz:** A colleague's AVX-512 kernel uses one accumulator and runs 768-d distances on vectors that fit in L1. Splitting it into four accumulators makes it faster. Why?
A. Four accumulators halve the number of loads
B. Independent accumulators let several FMAs run in parallel instead of waiting on one dependency chain
C. AVX-512 cannot use a single register for more than 12 FMAs
D. Four accumulators avoid the horizontal sum

*Answer:* B. Independent accumulators let several FMAs run in parallel instead of waiting on one dependency chain. Each FMA into the same register must wait for the previous result. Four independent chains keep the FMA units busy. Loads and the final reduction are unchanged (the reduction even gets slightly longer).

**Quiz:** A kernel consumes 16 floats per step. For d = 100, how many full steps run, and what happens to the rest?
A. 7 steps, the last one reading past the end of the vector
B. 6 steps; the last 4 elements are skipped as rounding noise
C. 6 steps, then 4 elements in a scalar tail or a masked load
D. 6.25 steps: the hardware rounds the last partial step itself

*Answer:* C. 6 steps, then 4 elements in a scalar tail or a masked load. 6 x 16 = 96, so 6 full steps cover 96 elements and 4 are left. A plain seventh load would read 12 floats past the end of the vector, and skipping the 4 gives a wrong distance. They go to a short scalar loop (the tail) or to a masked load that reads the missing lanes as zero.

## Lesson 3: Quantized distance kernels: int8 dot products, bits and lookups

The first lesson showed that storing vectors as int8 cuts the bytes per distance by 4. That only pays off if the CPU computes directly on the small integers instead of converting every element back to fp32. This lesson shows the three kernel families engines run on compressed vectors: integer dot products, bit counting and table lookups. Tiny example first: the same 16-d vectors as the AVX2 figure in the previous lesson, now stored as 8-bit integers.

**Scalar quantization** maps each fp32 component to a small integer. Pick a range from lo to hi (Lucene's [ScalarQuantizer](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/quantization/ScalarQuantizer.java) picks it from quantiles of the data), then store $\text{round}\big((v - lo)/\alpha\big)$ with step $\alpha = (hi - lo)/(2^{bits} - 1)$; decoding is $\alpha c + lo$. Qdrant's scalar quantization is this float32 to uint8 conversion, and its docs say it then compares vectors with a SIMD instruction that works on 8-bit integers. The dot product of two code vectors is an exact integer; the scale factors and offset corrections are applied once at the end, so the inner loop is pure integer math.

An 8-bit by 8-bit product needs up to 16 bits ($-128 \times -128 = 16{,}384$), and a sum of hundreds of them needs 32 bits. So integer kernels widen as they go. Three common instructions:

- x86 AVX2 [`vpmaddubsw`](https://www.felixcloutier.com/x86/pmaddubsw) multiplies unsigned bytes by signed bytes and adds each adjacent pair into a 16-bit result, **saturating**: a result too big for 16 bits is clamped to the largest value instead of wrapping.
- x86 AVX-512 VNNI and AVX-VNNI [`vpdpbusd`](https://www.felixcloutier.com/x86/vpdpbusd) multiplies groups of 4 unsigned-by-signed byte pairs and adds all four products into a 32-bit lane, in one instruction, without saturation.
- Arm `SDOT` (intrinsic `vdotq_s32`) does the same with both operands signed.

Lucene's Java kernel widens bytes to 16 bits, multiplies, widens to 32 bits and adds; its source says the loop is written to be consistent with VPDPBUSD.

**Animation: A 16-d int8 dot product with one Arm SDOT**
1. Stored as bytes, all 16 dimensions of a and b fit in one 128-bit register each. The fp32 version of the same vectors needed four 128-bit registers per vector.
2. SDOT multiplies the 16 byte pairs, conceptually into wider products. Here they are tiny; in general a signed byte product can reach 16,384, which does not fit in 8 bits.
3. Each group of 4 neighboring products is added into one 32-bit lane: lane 0 gets dimensions 0 to 3, 2 + 2 + 0 + 1 = 5. One instruction did 16 multiplies and 16 adds.
4. A horizontal add of the 4 lanes gives 23, the same total the fp32 AVX2 figure reached. The lane layout differs: here a lane owns 4 neighboring dimensions, there a lane owned every 8th dimension.

**The overflow budget.** Each integer kernel has its own weak spot:

- `vpmaddubsw`: a pair sum can reach $2 \times 255 \times 127 = 64{,}770$, far beyond the 16-bit maximum of 32,767, so it saturates and returns a wrong value without any error. Keeping the unsigned operand to 7 bits (0 to 127) caps a pair at $2 \times 127 \times 127 = 32{,}258$, which fits.
- `vpdpbusd`: one product is at most $255 \times 128 = 32{,}640$ in size, so a 32-bit lane can absorb $2^{31} / 32{,}640 \approx 65{,}793$ products before it could overflow, far more dimensions than any embedding has.
- SDOT: at most $128 \times 128 = 16{,}384$ per product, so 131,072 products per lane.

$$
\sum_i a_i b_i \;=\; \sum_i (a_i + 128)\, b_i \;-\; 128 \sum_i b_i
$$
*vpdpbusd wants one unsigned operand. If both vectors are signed int8, shift the query into 0 to 255, run the unsigned kernel, then subtract a correction that depends only on b and can be stored next to the vector.*

```
#include <arm_neon.h>
#include <stdint.h>
#include <stdio.h>

// int8 dot product with Arm SDOT: 16 byte pairs per instruction, int32 lanes.
int32_t dot_i8(const int8_t *a, const int8_t *b, size_t d) {
    int32x4_t acc = vdupq_n_s32(0);
    size_t i = 0;
    for (; i + 16 <= d; i += 16)                 // each lane += 4 products
        acc = vdotq_s32(acc, vld1q_s8(a + i), vld1q_s8(b + i));
    int32_t s = vaddvq_s32(acc);                 // horizontal sum of 4 lanes
    for (; i < d; i++) s += a[i] * b[i];         // scalar tail
    return s;
}

int main(void) {
    int8_t a[770], b[770]; int32_t ref = 0;
    for (int i = 0; i < 770; i++) {
        a[i] = (int8_t)((i * 37) % 255 - 127); b[i] = (int8_t)((i * 91) % 255 - 127);
        ref += a[i] * b[i];
    }
    int8_t m[16]; for (int i = 0; i < 16; i++) m[i] = -128;
    printf("d=770: simd %d, scalar %d\n", dot_i8(a, b, 770), ref);
    printf("16 x (-128 x -128) = %d\n", dot_i8(m, m, 16));
}
```
*Compiled with clang -O2 -march=armv8.2-a+dotprod for an ARM CPU. Output: d=770: simd -488865, scalar -488865, then 16 x (-128 x -128) = 262144. The SIMD body covers 768 dimensions and the scalar tail the last 2.*

**Bits.** Binary quantization keeps one bit per dimension (typically the sign of each component, so it works best on data centered around zero). A 768-d vector becomes 96 bytes, twelve 64-bit words. The distance between two codes is the **Hamming distance**, the number of positions where the bits differ: XOR the words (a 1 marks a dimension whose signs differ) and count the 1 bits with a popcount instruction ([`POPCNT`](https://www.felixcloutier.com/x86/popcnt) on x86; Arm Neon's `CNT` counts the bits in each byte). Twelve XORs and twelve popcounts replace 768 multiply-adds. Qdrant calls binary quantization its fastest method, up to 40x faster than the original vectors, and best for high-dimensional, centered data. How RaBitQ turns these bit counts into a distance estimate with an error bound is in the RaBitQ and binary quantization course.

**Animation: Hamming distance of two 16-bit codes: XOR then popcount**
1. Two 16-d vectors after binary quantization: 1 where a component was positive, 0 where it was not. Each code is just 2 bytes.
2. One XOR compares all 16 positions at once. A 1 marks a dimension where the two vectors point in opposite directions.
3. Popcount counts the 1 bits: Hamming distance 5. A 64-bit POPCNT does this for 64 dimensions per instruction, so a 768-d code needs only 12 of them.

**Table lookups.** Product quantization stores a vector as m short codes, and a distance is a sum of m entries from per-query lookup tables. With 4-bit codes each table has only 16 entries; quantized to 8 bits, a whole table fits in one 128-bit register, and a byte shuffle ([`pshufb`](https://www.felixcloutier.com/x86/pshufb) on x86, an equivalent table lookup on Arm Neon) performs 16 lookups in one instruction. Faiss's [FastScan](https://github.com/facebookresearch/faiss/wiki/Fast-accumulation-of-PQ-and-AQ-codes-%28FastScan%29) packs codes in blocks of 32 vectors for this layout and recommends re-ranking, because 4-bit PQ is less accurate. The full mechanism is the lesson "PQ fast scan: 4-bit codes, SIMD lookups and 8-bit tables" in the Product quantization (PQ) course. Here we only need its size: m 4-bit codes take m / 2 bytes.

**Animation: Bytes per 768-d vector, and the memory-bound ceiling**
1. Bytes read per distance: 3,072 for fp32, 768 for int8, 96 for one bit per dimension and 48 for 96 four-bit PQ codes.
2. Million distances per second at 20 GB/s if memory were the only limit: 6.5, 26.0, 208.3 and 416.7. Simplified: at 48 to 96 bytes per vector the kernel's own instructions usually become the limit first.

> **warn:** Integer kernels can be silently wrong. `vpmaddubsw` saturates instead of failing, so a kernel that passes tests on small random codes can return clamped sums on real data. Test with extreme codes (all 255 against all -128), not only random ones.

> **key:** Compressed kernels change both sides of the intensity ratio: far fewer bytes per vector, and cheap integer, bit or shuffle operations per byte. Because the codes are approximate, engines commonly scan the compressed copy and re-rank a short list with the original vectors; the settings are called oversampling and rescore in Qdrant, oversample in Elasticsearch, and a refine index in Faiss.

**Quiz:** A 768-d int8 index runs on three kernels: AVX2 vpmaddubsw, AVX-512 vpdpbusd and Arm SDOT. Which one can return a wrong distance for valid 8-bit codes, and how is that usually avoided?
A. vpdpbusd, because 768 products overflow a 32-bit lane; libraries split vectors into chunks of 64
B. SDOT, because a signed byte product needs 17 bits; libraries switch to unsigned codes
C. None of them; integer arithmetic is exact, unlike floating point
D. vpmaddubsw, because a pair of products can exceed 16 bits and saturate; keeping one operand to 7 bits keeps every pair in range

*Answer:* D. vpmaddubsw, because a pair of products can exceed 16 bits and saturate; keeping one operand to 7 bits keeps every pair in range. A vpmaddubsw pair can reach 2 x 255 x 127 = 64,770, above the 16-bit limit, and saturation clamps it silently. vpdpbusd accumulates in 32 bits (about 65,793 products of budget) and SDOT products fit in 16 bits (16,384 at most), so neither overflows at 768 dimensions.

**Quiz:** A 1,024-d binary code is compared with XOR and popcount on 64-bit words. How many XOR plus popcount steps does one distance take, and how many bytes of the stored code are read?
A. 16 steps and 128 bytes
B. 1,024 steps and 1,024 bytes
C. 16 steps and 1,024 bytes
D. 128 steps and 128 bytes

*Answer:* A. 16 steps and 128 bytes. 1,024 bits is 128 bytes, or 16 words of 64 bits. Each word needs one XOR and one popcount. The fp32 vector would be 4,096 bytes and 1,024 multiply-adds.

## Lesson 4: Graph traversal: memory layout, cache misses and prefetching

A brute-force scan reads vectors in order, so the CPU's hardware prefetchers can stream them. A hardware prefetcher is a circuit in the core that notices a run of sequential cache-line accesses and fetches the next lines before the code asks for them. A graph search is different: the neighbors of a node are arbitrary ids, so each new neighbor is at an unpredictable address in a large array. When the index is much bigger than the caches, almost every neighbor visit starts with a **cache miss**: the core stalls until the first line arrives from DRAM, often after a TLB miss as well (the TLB caches address translations, and huge pages let each entry cover more memory).

Because of that, the layout of a node in memory matters. **hnswlib** stores layer 0 (the bottom layer, which holds every vector) as one flat array of fixed-size blocks, one block per element, so element $i$ starts at $i$ times the block size. No pointers to chase: an id is enough to compute an address.

**Animation: One hnswlib layer-0 block for M = 16, d = 768 fp32**
1. A 4-byte header: the neighbor count in its first 2 bytes, and a delete flag in byte 2 (set by markDelete, hnswlib's delete call).
2. Up to maxM0 = 2M = 32 neighbor ids at 4 bytes each: 128 bytes. Header plus links is size_links_level0_ = 132 bytes.
3. The raw vector starts at offsetData_ = 132: 768 x 4 = 3,072 bytes, which is 48 cache lines if aligned.
4. An 8-byte external label (the id the user gave the vector) ends the block: 3,212 bytes in total. Since neither 132 nor 3,212 is a multiple of 64, the vector straddles 49 cache lines in 15 of every 16 blocks.

Where does 15 of every 16 come from? Assume the array starts on a cache-line boundary. A block is 3,212 bytes, which is 50 lines of 64 bytes plus 12 bytes, so each block starts 12 bytes further into a line than the one before. The vector sits 132 bytes in, which is 2 lines plus 4 bytes. So the vector of element $i$ starts at byte $(4 + 12i) \bmod 64$ of a line. That pattern repeats every 16 blocks and hits 0 only once per cycle (at $i = 5$, since 4 + 60 = 64), so 1 vector in 16 is aligned and fits in exactly 48 lines, and the other 15 spill into a 49th.

Two kinds of random access happen per neighbor: the **visited** check (hnswlib keeps an array of 16-bit tags, one per element, reused across queries by bumping the tag: each query takes a new tag value, and an element counts as visited only if its entry equals the current tag, so the array is wiped only when the 16-bit tag wraps around to 0, once every 65,535 queries) and the neighbor's **vector**. hnswlib hides some of that latency with `_mm_prefetch`, a hint that asks the CPU to start loading a cache line now, before the code needs it. Its search loop prefetches the next neighbor's visited entry and vector while computing the current one. Prefetching is on by default and can be turned off by defining `HNSWLIB_USE_PREFETCH` as 0.

```
// Simplified from hnswlib searchBaseLayerST (USE_SSE build)
int *data = get_linklist0(cur);              // neighbors of the popped node
size_t size = getListCount(data);            // count lives in the header
_mm_prefetch(visited + data[1], _MM_HINT_T0);
_mm_prefetch(vector_of(data[1]), _MM_HINT_T0);
for (size_t j = 1; j <= size; j++) {
    int cand = data[j];
    _mm_prefetch(visited + data[j + 1], _MM_HINT_T0);   // one ahead
    _mm_prefetch(vector_of(data[j + 1]), _MM_HINT_T0);
    if (visited[cand] != tag) {
        visited[cand] = tag;
        float dist = fstdistfunc(query, vector_of(cand), dim);
        if (top.size() < ef || dist < lowerBound) {
            candidates.push(-dist, cand);
            if (!isMarkedDeleted(cand)) top.push(dist, cand);
            if (top.size() > ef) top.pop();
            lowerBound = top.top().first;
        }
    }
}
```
*The layer-0 search loop, simplified. Deleted nodes are still traversed but never enter the result set.*

**Predict:** Toy model: a cache miss costs 100 ns and a distance 50 ns, so visiting 4 neighbors strictly one after another takes 4 x 150 = 600 ns. If the loop requests the next neighbor as it starts work on the current one, how long do the 4 neighbors take?

*Answer:* About 350 ns, not 600. The loads now overlap the distances, but a miss (100 ns) lasts longer than the distance hiding it (50 ns), so the core still waits between neighbors.

**Animation: Visiting 4 neighbors with and without a one-ahead prefetch**
1. Toy model: a miss costs 100 ns, a distance 50 ns. Without prefetch each neighbor is load then compute, strictly in turn: 4 x 150 = 600 ns.
2. With hnswlib-style prefetch, neighbor j+1 is requested when work on neighbor j starts. Loads now overlap distances, and 4 neighbors finish at 350 ns.
3. Look-ahead of one is limited when a miss (100 ns) is longer than a distance (50 ns): in this model the CPU still idles 50 ns between pairs. Simplified: real CPUs keep many misses in flight and also prefetch sequential lines on their own.

Note what one `_mm_prefetch` covers: a single 64-byte line, the first of the roughly 48 lines in a 768-d fp32 vector. The rest of the vector is a sequential stream, which the hardware prefetchers are built to follow once the first lines are touched. This is another reason compressed vectors help graph search: fewer lines per hop means less exposed latency.

Other engines split the data differently. Lucene's HNSW format keeps the graph in a `.vex` file (per node, a count and its neighbors' ordinals, which are node position numbers inside the segment, sorted and delta-encoded: each written as the difference from the previous one, so the numbers stay small) and the raw vectors in a separate flat `.vec` file. Its flat format aligns each field's vector data to 4,096 bytes, so a 1,024-d fp32 vector (exactly 4,096 bytes) never straddles a page, and notes that vectors whose size is not a multiple of 64 bytes end up unaligned for most entries, which can be slower on Arm Neoverse machines (Arm's server CPU cores).

> **key:** In graph search the expensive part per hop is often the first touch of a random vector, not the arithmetic. Contiguous fixed-size blocks, aligned vectors, prefetching, node orderings that keep graph neighbors close in memory, and smaller (compressed) vectors all attack that same miss.

> **warn:** Deleting from hnswlib with `markDelete` only sets a flag. The node keeps its edges and is still used for routing; it is just filtered out of results. Lots of deletions therefore still cost traversal time until the index is rebuilt or their slots are reused.

**Quiz:** hnswlib prefetches `vector_of(data[j + 1])`. For a 768-d fp32 vector, what does that one instruction bring toward the cache?
A. All 3,212 bytes of the next neighbor's block
B. One 64-byte cache line at the start of the next neighbor's vector
C. The whole neighbor list of the next neighbor
D. Nothing on ARM builds without SSE, and everything on x86

*Answer:* B. One 64-byte cache line at the start of the next neighbor's vector. A prefetch hint covers the cache line containing the address. Here that is the first line of the vector. The remaining lines rely on the hardware stream prefetcher once the distance loop starts reading.

**Quiz:** In the toy timeline, miss latency is 100 ns and a distance is 50 ns. Which change helps most?
A. Prefetching two or more neighbors ahead instead of one
B. Using AVX-512 to halve the 50 ns distance
C. Removing the visited-array check
D. Making the neighbor list longer

*Answer:* A. Prefetching two or more neighbors ahead instead of one. The CPU waits because each load is issued only one distance (50 ns) before it is needed, but takes 100 ns. Issuing loads earlier overlaps more of the latency. Halving the compute time would make the stall share even larger.

## Lesson 5: Batching queries: from memory-bound scans to matrix multiply

Everything so far assumed one query at a time: each stored vector is fetched, used once and dropped. But a busy service has many queries in flight, and offline jobs (computing exact ground truth for a recall test, building a k-nearest-neighbor graph) have thousands at once. If 8 queries are compared with the same stored vector while it sits in cache, its 3,072 bytes are paid for once and used 8 times.

$$
I(Q) = \frac{2dQ\ \text{FLOPs}}{4d\ \text{bytes}} = \frac{Q}{2}\ \tfrac{\text{FLOP}}{\text{byte}}
$$
*Q queries share each fetched fp32 vector (the queries themselves stay in cache). Intensity grows linearly with the batch: 0.5 for one query, 4 for 8, 32 for 64, 256 for 512.*

**Animation: Placing query batches on a roofline**
1. Measured roofs from lesson 1 (two cores): 179 GFLOP/s and 97.5 GB/s, ridge 1.8. One query (intensity 0.5) can reach at most 49 GFLOP/s; from 4 queries on (intensity 2, past the 1.8 ridge), the model says compute is the limit.
2. The assumed server core from the first lesson: 192 GFLOP/s and 20 GB/s, ridge 9.6. One query gets 10 GFLOP/s, a batch of 8 still only 80; a batch of 20 or more reaches the compute roof.
3. The lower the bandwidth per core, the further right the ridge and the more a batch is worth. Simplified: real GEMM libraries also lose efficiency on very thin batches.

Squared L2 batches the same way once it is expanded: $\|q - x\|^2 = \|q\|^2 + \|x\|^2 - 2\, q \cdot x$. The norms $\|x\|^2$ are computed once per stored vector and kept, $\|q\|^2$ once per query, and all the $q \cdot x$ for a batch form one matrix product $Q X^\top$: a **GEMM** (general matrix multiply), the most heavily optimized routine in any BLAS library (Basic Linear Algebra Subprograms, the standard interface for vector and matrix math).

$$
D_{ij} = \|q_i\|^2 + \|x_j\|^2 - 2\,(Q X^{\top})_{ij}
$$
*The whole distance matrix of a batch: two precomputed norm vectors plus one GEMM. Only the GEMM costs O(Q N d).*

This is how Faiss runs exact search. Its [implementation notes](https://github.com/facebookresearch/faiss/wiki/Implementation-notes) describe two paths: a direct loop over queries, vectors and dimensions, and the expansion with the inner products handed to BLAS. The source switches to BLAS when nq x d reaches `distance_compute_blas_threshold` (128,000, chosen by experiment), which at d = 768 means 167 or more queries. It computes the product in tiles of 4,096 queries by 1,024 database vectors (one `sgemm_` call per tile), turns each tile into distances and hands them to the top-k collector before the next tile, so the full distance matrix never exists. Recent Faiss adds a third, database-parallel path for large databases and few queries: each thread scans its own slice of the database, still with `sgemm_` on blocks of up to 1,024 vectors, so even one query uses every core's bandwidth. A search with a general id filter takes the direct path (an id range is narrowed first and still uses BLAS).

**Worked example.** 1,000 queries against 100,000 vectors of 768-d fp32 (307 MB). Arithmetic: $2 \times 1{,}000 \times 100{,}000 \times 768 = 1.536 \times 10^{11}$ FLOPs. One query at a time, each scan reads all 307 MB: 307 GB in total, or 3.15 s at the measured 97.5 GB/s. Batched, the database is read once (1,000 queries fit in one 4,096-query tile) and the work is compute-bound: $1.536 \times 10^{11}$ / 179 GFLOP/s = 0.86 s, about 3.7x faster, which is the ridge (1.84) divided by one query's intensity (0.5). Materializing every distance would take 1,000 x 100,000 x 4 bytes = 400 MB; Faiss holds one tile at a time, here 1,000 x 1,024 x 4 bytes = 4.1 MB (a full 4,096 x 1,024 tile is 16.8 MB).

```
import time, numpy as np
# Split one brute-force batch into: GEMM (q.x for every pair) and top-k selection.
rng = np.random.default_rng(0)
N, d, k = 100_000, 768, 10
X = rng.standard_normal((N, d), dtype=np.float32)
xn = (X * X).sum(1)
Q = rng.standard_normal((512, d), dtype=np.float32)

def best(f, reps):
    f(); ts = []
    for _ in range(reps):
        t = time.perf_counter(); f(); ts.append(time.perf_counter() - t)
    return min(ts)

for B in (1, 8, 64, 512):
    q = Q[:B]; reps = max(3, 256 // B)
    t_gemm = best(lambda: q @ X.T, reps)
    ip = q @ X.T
    t_sel = best(lambda: np.argpartition(xn[None, :] - 2 * ip, k, axis=1)[:, :k], reps)
    tot = t_gemm + t_sel
    print(f"B={B:4d}  gemm {t_gemm*1e3:7.1f} ms  ({2*B*N*d/t_gemm/1e9:6.1f} GFLOP/s)"
          f"  top-k {t_sel*1e3:7.1f} ms  ->  {B/tot:6.0f} queries/s")
```
*Run with OMP_NUM_THREADS=2 and OPENBLAS_NUM_THREADS=2 (numpy with OpenBLAS 0.3.34); the output is charted below. Reruns under load from other jobs gave about 46, 46, 117 and 140 GFLOP/s: same shape, lower roof.*

**Animation: Measured: exact search over 100,000 x 768 fp32, two cores**
1. GEMM throughput in GFLOP/s: 60, 65, 157 and 172. Batching lifts the arithmetic toward the 179 GFLOP/s roof, but only from 64 queries on. Batch 1 even beat the 49 GFLOP/s memory roof: a one-off bandwidth measurement is a rough roof.
2. End-to-end queries per second: 303, 332, 567 and 626, about 2.1x from batch 1 to 512, not the 2.9x the GEMM alone gained.
3. Share of time spent in top-k selection after the GEMM: 24%, 22%, 44% and 44%. Once the multiply is fast, picking the best 10 of 100,000 per query is almost half the work.

Two things the simple model missed. First, a batch of 8 barely helped: OpenBLAS ran the 8-row product at about the same 65 GFLOP/s as one row, and the gain arrived only by 64. Libraries choose different kernels for thin matrices, so measure your own batch sizes. Second, **top-k selection** over the distance matrix grows into a large share of the time. The GPU brute-force paper by Johnson, Douze and Jegou ([Billion-scale similarity search with GPUs](https://arxiv.org/abs/1702.08734)) makes the same point: prior GPU methods were bottlenecked by steps with little parallelism, such as k-selection, or by poor use of the memory hierarchy, and their selection design runs at up to 55% of theoretical peak, making their nearest-neighbor search 8.5x faster than the previous GPU state of the art.

**Predict:** A query is a near-copy of a stored 768-d vector x (each coordinate perturbed by about 0.001; $\|x\|^2 = 732$). Both the direct loop $\sum (q_i - x_i)^2$ and the BLAS expansion run in fp32. Will they agree on the distance?

*Answer:* No. With a fixed seed the true squared distance is 0.00069783; the direct fp32 loop gives 0.00069783, the expansion 0.000610352, 12.5% off. With a 0.0001 perturbation the truth is 0.0000080 and the expansion returns exactly 0. The expansion subtracts two numbers near 1,464 whose difference is tiny, and fp32 values near 1,464 are spaced 0.000122 apart, so the answer can only be a multiple of that: **catastrophic cancellation**. Faiss clamps negative results to 0, and its notes warn the BLAS path is less stable for vectors of very different magnitudes. Near-duplicate detection should re-rank with the direct formula.

Why graph indexes do not batch this way: in HNSW each query's next hop depends on the distances it just computed, so two queries diverge after the first few hops and rarely need the same vector at the same moment. There is no shared matrix to multiply. Graph engines get parallelism differently, by running many queries on different cores, or on a GPU by giving each query its own group of threads (the DiskANN and CAGRA course shows how CAGRA does it). Batching into GEMM is for flat scans: exact search over small segments and offline jobs. The GPU paper above built a k-nearest-neighbor graph over 95 million images in 35 minutes.

> **key:** Batching Q queries raises intensity from 0.5 to Q/2 FLOP per byte by reusing each fetched vector. It turns a flat scan into a GEMM plus a top-k selection, and the selection becomes the next bottleneck. It does nothing for a single query, and graph walks cannot share fetches this way.

> **warn:** The norm expansion is not a free rewrite. For near-duplicates it can lose most of its precision in fp32 and even go negative. Use it to shortlist, and compute final distances directly when small gaps matter.

**Quiz:** A service receives one query at a time and must answer each within 5 ms using an exact flat scan over fp32 vectors that do not fit in cache. Will switching the scan to a BLAS call help?
A. Yes, BLAS is always faster than a hand-written loop
B. Yes, because a GEMM removes the top-k step
C. Not much: with one query it is a matrix-vector product at 0.5 FLOP per byte, still memory-bound; only collecting a batch would help, and waiting for one adds latency
D. No, because BLAS cannot compute dot products

*Answer:* C. Not much: with one query it is a matrix-vector product at 0.5 FLOP per byte, still memory-bound; only collecting a batch would help, and waiting for one adds latency. BLAS cannot change the intensity of a single query: every stored vector is still read for one use. Splitting the scan over threads, as Faiss's database-parallel path does, adds bandwidth, not reuse. Batching helps throughput, at the cost of the time spent waiting to fill a batch.

**Quiz:** On the assumed server core (192 GFLOP/s peak, 20 GB/s), what is the smallest batch of fp32 dot-product queries that reaches the compute roof?
A. 20
B. 8
C. 2
D. 512

*Answer:* A. 20. The ridge is 192 / 20 = 9.6 FLOP per byte, and a batch of Q has intensity Q/2. Q/2 reaches 9.6 at Q = 19.2, so 20 queries. A batch of 8 reaches only 4 FLOP per byte, 80 GFLOP/s. Batches beyond 20 add no more speed in this model.

## Lesson 6: Segments: immutable indexes, a write buffer, tombstones and merges

Updating an HNSW graph in place is awkward. An insert must search the graph and rewire neighbor lists that concurrent readers are walking. A delete leaves a hole that other nodes route through. And a big graph is expensive to rewrite on disk for every small change.

Most vector databases borrow the answer from search engines and log-structured merge trees (the design behind storage engines such as RocksDB: writes collect in memory, are flushed as sorted files that are never modified, and those files are merged in the background): **segments**.

1. New writes go to a small mutable **write buffer**.
2. When it is big enough it is frozen into an **immutable segment** with its own vector index, written once.
3. A query searches every segment and merges the per-segment top-k lists.
4. Deletes only set a mark (a **tombstone**). Background **merges** (also called compaction) rewrite several segments into one, dropping deleted rows.

**Animation: Write buffer, immutable segments, fan-out query and merge**
1. A write is first appended to the write-ahead log (WAL, an append-only file the next lesson covers), then applied to the mutable buffer. Readers never see a half-built graph in an immutable segment.
2. Flush: the buffer is frozen into segment 3 and its index is built once. A fresh empty buffer takes new writes.
3. A query runs on every segment (and the buffer) in parallel; each returns its own top-k and a final step keeps the global best k.
4. Many small segments mean many small searches per query, so a background merge rewrites segments 1 and 2 into one larger segment and drops their deleted rows.
5. After the merge, the old segments are released and queries fan out to fewer, larger segments.

The same shape appears under different names:

- **Lucene** (and Elasticsearch and OpenSearch on top of it): each segment is a fully independent index; the index evolves by creating new segments and merging existing ones. Documents are buffered in RAM (16 MB by default) and flushed as new segments. Segments too small to benefit (an expected search effort under 100 visited nodes) get no HNSW graph at all.
- **Qdrant**: a record is called a **point** (an id, its vectors and an optional **payload** of JSON metadata). A collection is a set of segments, each with its own vector and payload storage and indexes. Segments are **appendable** or **non-appendable** (read and delete only), and at least one appendable segment must exist.
- **Milvus**: **growing** segments hold data not yet persisted to object storage (a file store such as Amazon S3 or MinIO); a flush turns them into **sealed** segments, which are immutable and indexed one by one.
- **Lance** (LanceDB's format): rows live in **fragments**; each version of the table is an immutable manifest listing them.

**Predict:** A collection has 4 segments and you ask for the top 10. A teammate suggests asking each segment for its top 3 to save work (12 candidates total). What goes wrong?

*Answer:* If 6 of the true global top 10 live in one segment, that segment only returns 3 of them, and the answer silently loses 3 good results. Each segment must return its own top 10 (or more, since ANN within a segment is already approximate) before the global merge.

**Deletes as tombstones.** Rewriting an immutable segment to remove one row is too expensive, so engines record which rows are dead:

- Lucene writes an optional `.liv` file per segment, a bitset of live documents (one bit per document, 1 for live) stored as 64-bit words. For 1,000,000 documents that is 1,000,000 / 64 = 15,625 words, times 8 bytes = 125,000 bytes.
- Lance stores a **deletion file** per fragment: a flat list of deleted row offsets (in Arrow IPC, the Apache Arrow binary format; good for sparse deletes) or a compressed roaring bitmap (good for dense deletes). A roaring bitmap splits the ids into chunks of 65,536 and stores each chunk in its most compact form: a sorted list when it has few ids, a plain bitmap when it has many. Readers must filter those rows.
- Qdrant marks records as deleted instead of removing them immediately, to avoid slow disk operations during queries.

**Animation: Toy merge: live bits, deletes and renumbering**
1. Two immutable segments, A with 5 vectors and B with 3. Positions are segment-local ordinals; the graph inside each segment uses them.
2. Deleting a1, a4 and b2 writes no vector data. Only the live bits flip to 0; searches skip these rows in results.
3. A merge copies only live rows and renumbers them densely: a0, a2, a3, b0, b1 become ordinals 0 to 4. A freshly merged segment has no gaps and no tombstones.
4. Lucene does not rebuild the graph from scratch: it reuses the graph with the most live vectors and at most 40% deletions as the base. A has 2 of 5 deleted, exactly 40%, so it qualifies; its deleted nodes are skipped and nodes that lost neighbors are repaired.
5. B also has a deletion, so its graph is not merged in; b0 and b1 are inserted into the base graph the normal way. A deletion-free segment would instead be joined with cheaper, seeded searches.

**Updates are a delete plus an insert.** An immutable segment cannot change a row in place, so an **upsert** (insert a record, or overwrite it if the id already exists) of an existing id writes the new version into the write buffer and tombstones the old row wherever it lives. Lucene documents `updateDocument` as exactly that: delete the documents matching the id term, then add the new one, atomically as seen by a reader ([IndexWriter source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/index/IndexWriter.java)). Qdrant updates a point in place only if its segment is appendable; a point in an immutable segment is moved, copy on write, into an appendable segment. If several copies of a point ever coexist, Qdrant keeps the one with the highest version and deletes the others ([segment holder source](https://github.com/qdrant/qdrant/blob/master/lib/shard/src/segment_holder/mod.rs)).

**Animation: Upsert of id 12: tombstone the old row, add the new one**
1. Id 12 lives at ordinal 1 of immutable segment A, with its old vector. The client sends an upsert of id 12 with a new vector.
2. One step, atomic for readers: the new version goes into the write buffer and A's live bit for ordinal 1 flips to 0. Segment A's files are not touched.
3. A search over A and the buffer sees exactly one id 12, the new one. The dead row still costs space (and graph traversal) until a merge drops it.
4. Wrong order: if the new version became visible before the tombstone, a search in between would see both rows and could return id 12 twice. In the opposite wrong order, id 12 would briefly vanish.

**When to merge or vacuum** is a policy question. Qdrant's [optimizer docs](https://qdrant.tech/documentation/ops-optimization/optimizer/) describe four optimizers; three matter here:

- The **vacuum optimizer** rewrites a segment once more than `deleted_threshold` (0.2 in the example config) of its points are deleted and it has at least `vacuum_min_vector_number` (1,000) points. A segment of 5,000 vectors with 1,200 deleted is at 24%, so it qualifies.
- The **merge optimizer** keeps the segment count near `default_segment_number` (default chosen from the CPU count) by rebuilding the smallest segments into one; a maximum size caps it, since large segments index slowly.
- The **indexing optimizer** builds a vector index once a segment passes the indexing threshold (default 10,000 KB of vectors; Qdrant counts 1 KB as one 256-d fp32 vector, so a 768-d vector is 3 KB, about 3,333 vectors). Below it, a plain scan is used.

The fourth rebuilds segments whose settings no longer match. A segment being rebuilt stays readable behind a proxy; changes go to a copy-on-write segment.

Metadata filters follow the same layout. Each Qdrant segment keeps payload indexes next to its vector index, and Qdrant's [search docs](https://qdrant.tech/documentation/search/search/) state that query planning is performed for each segment independently, so one segment may scan its few matching points exactly while a larger one walks its graph. How a filter changes the search itself (post-filtering, allow lists, filter-aware graphs and planners that switch by selectivity) is the subject of the Pre-filtering vs post-filtering with metadata and Filtered ANN with ACORN courses.

> **key:** Immutable segments turn random in-place updates into sequential writes plus background rewrites. The price is read amplification: every query touches every segment, and dead rows cost time until a merge removes them.

> **warn:** Tombstoned vectors are not free. They still occupy memory, and in a graph they are still traversed for routing. Heavy delete or update workloads need merges (and their CPU cost for rebuilding graphs) or latency and memory creep up.

**Quiz:** Qdrant's vacuum example config uses deleted_threshold 0.2 and vacuum_min_vector_number 1000. Which segment is vacuumed?
A. 800 vectors, 400 deleted
B. 50,000 vectors, 5,000 deleted
C. 2,000 vectors, 500 deleted
D. All three, since all have deletions

*Answer:* C. 2,000 vectors, 500 deleted. 800 vectors is below the 1,000 minimum, even at 50% deleted. 50,000 with 5,000 deleted is only 10%. 2,000 with 500 deleted is 25%, above 20%, with enough vectors.

**Quiz:** Why do segment-based engines usually skip building an HNSW graph for very small segments?
A. Small segments cannot be stored on disk
B. A brute-force scan over a few thousand vectors is about as fast as a graph search and avoids the build cost
C. Small segments change too often for a graph to stay valid
D. A graph cannot be merged later, so engines wait for a large segment

*Answer:* B. A brute-force scan over a few thousand vectors is about as fast as a graph search and avoids the build cost. Lucene skips the graph when the expected visited nodes are under 100, and Qdrant uses a plain index below its indexing threshold. For tiny segments the exact scan is cheap, exact, and costs nothing to build.

**Quiz:** An engine makes the segment holding an upserted id 12 visible to searches, and only afterwards sets the tombstone on the old copy of id 12. What can a concurrent search observe?
A. Nothing unusual; tombstones only matter during merges
B. Id 12 missing from results for a moment
C. A crash, because the two copies have the same ordinal
D. Id 12 twice in one result list, once with its old vector and once with its new one

*Answer:* D. Id 12 twice in one result list, once with its old vector and once with its new one. Between the two steps both copies are live, and each segment returns its own matches, so the merged top-k can hold id 12 twice. That is why Lucene makes delete-then-add atomic as seen by a reader, and why Qdrant deduplicates copies by keeping the highest version.

## Lesson 7: Durability and memory tiers: WAL, mmap and disk-based ANN

The write buffer lives in memory, so a crash would lose it. The standard fix is a **write-ahead log** (WAL): an append-only file where every change is recorded, and flushed to stable storage, before it is acknowledged (simplified: engines often group several writes into one flush, and some offer an asynchronous mode, such as Elasticsearch's async translog, that acknowledges first and can lose the last few seconds of writes). After a crash the system replays the log to rebuild whatever was not yet in a persisted segment.

Qdrant documents exactly this two-stage path. A change is first written to the WAL, which orders all operations and gives each a sequential number; once in the WAL it will not be lost even on power loss. Then it is applied to segments. (A typical change is an upsert of a point.) Each segment records the last applied version and the version of each point, and the updater **ignores a change whose number is lower than the point's current version**. That rule makes replay safe: re-applying an old log entry cannot overwrite newer data.

**Animation: WAL, apply, crash and replay with point versions**
1. Upsert of point P is appended to the WAL as operation 41 before anything else happens.
2. Once the log append is durable the client can be acknowledged, even though no index has changed yet.
3. Ops 41 and 42 (another upsert of P) are applied; the segment persists P at version 42. Op 43 is logged but the process crashes before applying it.
4. On restart the WAL is replayed. Op 41 is older than P's version 42, so it is ignored; op 42 is not older, so it is re-applied and changes nothing; op 43 is newer and is applied. No data lost, nothing old overwrites anything new.

Milvus follows the same idea at cluster scale: a Streaming Node assigns each operation a timestamp from a timestamp oracle (a service that hands out ever-increasing timestamps, so every node agrees on the order of operations), writes it to the WAL, and can replay the WAL after a crash; it then cuts committed entries into **growing** segments and flushes them into **sealed**, immutable segments in object storage. Lucene by itself has no WAL: `IndexWriter.flush()` writes in-memory segments to the directory without fsync (the system call that forces a file's buffered writes out of the OS cache onto the storage device), and only `commit()` syncs the files so changes survive an OS crash or power loss (Elasticsearch and OpenSearch add their own per-shard log, the translog, on top). The [IndexWriter source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/index/IndexWriter.java) also warns that some devices acknowledge fsync before data is truly stable.

**mmap versus in-memory.** Once a segment is immutable it is just files, and engines can memory-map them. Memory-mapping (the mmap system call) makes a file look like an array in the process's memory. The OS keeps recently used pages of the file (4 kilobytes on most x86 Linux systems, 16 on Apple silicon) in RAM, a pool called the **page cache**; touching a page that is not there causes a **page fault**, which pauses the thread while the OS reads that page from disk.

- Qdrant always stores vectors in a memory-mapped file and offers a memory tier per vector: **cached** (the default, pre-loaded into the page cache at startup, needs enough RAM) or **cold** (not pre-loaded; first reads go to disk).
- Milvus can [mmap](https://milvus.io/docs/mmap.md) vector data, vector indexes and scalar data, globally or per collection, field or index; its docs warn that cache misses degrade performance and advise keeping frequently accessed data and indexes fully in memory.
- Lucene's `FSDirectory.open` returns an `MMapDirectory` on 64-bit Linux, macOS, Solaris and Windows.

**Predict:** 10 million 768-dimensional fp32 vectors are 30.72 GB, and the page cache has 16 GB, so about half the data is in RAM. A RAM read takes 0.1 microseconds, an SSD read 100, and every vector is equally likely to be read. How much slower is the average read than with everything cached: about 2x, 10x or 500x?

*Answer:* About 500x. The half that misses costs 1,000 times more per read, so it sets the average.

**Animation: Toy model: average vector access time as RAM shrinks**
1. 10 million 768-d fp32 vectors are 30.72 GB. Assume 0.1 microseconds from RAM, 100 microseconds per SSD read and uniform access. With all data cached, each access is 0.1 microseconds.
2. With 16 GB, 16 / 30.72 = 52% of accesses hit: 0.52 x 0.1 + 0.48 x 100 = 48 microseconds, nearly 500x slower. The few misses dominate: one SSD read costs as much as 1,000 RAM reads.
3. Compressing to int8 (7.68 GB) puts everything back in RAM at 16 GB. Simplified: real access is skewed toward hot nodes, which helps, and graph hops each wait on a read, which hurts.

**Disk-based ANN.** mmap treats the SSD as slow RAM and hopes the working set fits. Disk-native indexes design for the SSD instead, and usually bypass the page cache: DiskANN's Linux reader opens its file with `O_DIRECT` and issues batches of asynchronous reads through libaio. You met DiskANN in the HNSW course: it keeps **compressed** (product-quantized) vectors of every point in RAM (product quantization is recalled in the next paragraph) and stores the graph plus the **full-precision** vectors on the SSD, each node's neighbor list next to its vector. Search steers with the compressed distances, reads a **beam** of W nodes per round trip, and re-ranks with the full vectors it fetched along the way; on one billion SIFT vectors the paper served over 5,000 queries per second at under 3 ms mean latency with 64 GB of RAM. What matters here is the storage layout: each random read must return everything one search step needs, which the figure below sizes for a 768-d node.

**Recall: product quantization (PQ).** Split each vector into m sub-vectors, replace each sub-vector with the id of its nearest centroid in a small per-slice codebook, and estimate a distance by adding m entries from lookup tables built once per query. A 768-d fp32 vector of 3,072 bytes becomes, for example, 96 one-byte codes. The HNSW course builds this by hand in "Product quantization by hand: codebooks, lookup tables, re-ranking"; the Product quantization (PQ) course goes deeper, and the quantized-kernel lesson above shows the lookup kernels.

**Animation: DiskANN-style split between RAM and SSD (high level)**
1. Compressed codes for every point sit in RAM, so approximate distances never touch the SSD.
2. The search keeps a frontier and picks the W most promising unexplored nodes.
3. W node blocks are read in parallel in one round trip. A 768-d fp32 vector (3,072 bytes) plus 64 neighbor ids (256 bytes) is about 3.3 KB, so one node fits in a single 4 KB sector.
4. Full vectors that came along with the neighbor lists are used to re-rank, fixing the error of the compressed distances at no extra I/O.

The DiskANN and CAGRA course covers Vamana (the algorithm DiskANN uses to build its graph) and the GPU side in depth. For this course, the takeaway is the design pattern: keep a small, compressed representation in RAM for navigation, put the bulky exact data where it is cheap, and lay it out so each random read fetches everything one step of the search needs.

Graphs are not the only disk-native layout. [SPANN](https://arxiv.org/abs/2111.08566) applies the same pattern to an inverted index: the cluster centroids stay in memory and the large posting lists live on the SSD, so a query reads a few whole lists sequentially instead of hopping between nodes. It balances list lengths, also adds points near a cluster's boundary to that cluster's list so neighbors are not missed, and prunes lists per query; the paper reports reaching 90% recall about 2x faster than DiskANN at the same memory.

> **key:** Durability comes from the log, not the index: indexes are rebuilt or replayed from the WAL (or, in plain Lucene, reopened from the last commit). Speed comes from what fits in RAM: keep the navigation data (graph upper layers, compressed vectors) in memory, and make every disk read count.

> **warn:** Turning on mmap does not shrink an index; it only lets the OS evict parts of it. If the hot working set does not fit, latency can fall off a cliff, because each miss is a disk read instead of a DRAM access.

**Quiz:** A Qdrant point is at version 42 in a segment. During WAL replay the server sees op 40 (an upsert of that point). What happens?
A. It is applied, because replay must re-execute every logged operation
B. It is ignored, because its sequence number is lower than the point's current version
C. The segment is rebuilt from scratch
D. Replay stops with a corruption error

*Answer:* B. It is ignored, because its sequence number is lower than the point's current version. The documented rule is to ignore a change whose sequential number is less than the point's current version. That makes replaying the whole log idempotent (running it again changes nothing) with respect to already-applied newer state.

**Quiz:** Your 768-d fp32 index needs 31 GB and the machine has 16 GB for page cache. Which change most directly attacks the latency cliff?
A. Switch the vectors to the cached tier so they are pre-loaded at startup
B. Use a faster SIMD instruction set
C. Increase the number of segments
D. Compress the vectors (for example to int8 or PQ codes) so the navigation data fits in RAM, and re-rank with full vectors

*Answer:* D. Compress the vectors (for example to int8 or PQ codes) so the navigation data fits in RAM, and re-rank with full vectors. Pre-loading cannot fit 31 GB into 16 GB, and SIMD speed is irrelevant when waiting on the SSD. Shrinking what the search touches per hop, and reading exact vectors only for the final re-rank, is exactly the DiskANN-style pattern.

**Quiz:** Lesson 1 showed that a flat scan is memory-bound. Why does compressing vectors to int8 help both that scan and an index too large for RAM?
A. int8 arithmetic is four times faster, which speeds up every distance
B. Compression cuts the number of distances each search computes
C. Both are limited by bytes moved, and int8 moves a quarter of the bytes
D. int8 vectors bypass the page cache, so they never cause page faults

*Answer:* C. Both are limited by bytes moved, and int8 moves a quarter of the bytes. Neither case is limited by arithmetic. The scan waits on memory bandwidth, so a quarter of the bytes per vector raises its ceiling about 4x; the oversized index waits on SSD reads, and at a quarter of the size (7.68 GB instead of 30.72 GB) it fits in 16 GB of RAM. The number of distances stays the same, and memory-mapped codes still go through the page cache.

## Lesson 8: Scaling out: shards, replicas and distributed top-k

One node eventually runs out of RAM, disk or CPU. The next step is to split a collection into **shards**: independent pieces, each with its own segments, WAL and indexes, placed on different machines. Qdrant describes a shard as an independent store of points that can perform every operation a collection supports; in Weaviate a shard contains its own vector index, inverted indexes and object store. A query then has to find its neighbors across machines, which raises the same top-k question the segments lesson raised, one level up.

**Which shard gets a vector?** Two choices:

- **By id hash.** Qdrant's default assigns points to shards with consistent hashing, so each shard holds a non-overlapping, roughly equal share. Load is balanced, but each shard holds a random sample of the vector space, so every query must visit every shard.
- **By a key you choose.** Qdrant's user-defined sharding lets a write name its shard, for example one per tenant or one per day, and queries that name the key touch only those shards.

Routing by vector position (a cluster id, as in IVF) would also let a query skip shards, but neighbors near a partition boundary then sit on shards it skipped. Hash rings and rebalancing are in the Consistent hashing and hot-key mitigation course; tenant partitioning is in the Pre-filtering vs post-filtering with metadata course.

**Animation: Hash-sharded collection: fan-out and merge**
1. Every Qdrant node knows where all shards live, so a query can arrive at any node; that node coordinates. Its docs recommend a load balancer so the coordinator role is spread out.
2. With hash sharding the neighbors could be anywhere, so the coordinator asks one replica of every shard for its own top 10, in parallel.
3. Each shard searches its segments (and merges their lists) exactly as a single node would, then returns up to 10 candidates with scores.
4. The coordinator merges 30 candidates into the global top 10. The query is as slow as the slowest shard it waited for.

**Predict:** A collection is hash-sharded over 8 shards and you want the global top 10. To save network traffic, a teammate asks each shard for only its top 2 (16 candidates, more than 10). Assume exact search inside each shard. What recall@10 do you expect?

*Answer:* About 0.88 on average, and only 24% of queries get all 10 right. In a simulation of 200,000 queries, the 10 true neighbors land on shards like balls thrown into 8 bins, and one shard often holds 3 or more of them, of which it returns only 2. Per-shard k = 3 gives 0.974 on average, k = 4 gives 0.996, and only k = 10 is exact. It is the segment rule from earlier in the course, one level up.

**Animation: Recall@10 when each shard returns only its top k'**
1. 8 shards, average recall@10 from a simulation of 200,000 queries with random hash placement: 0.589, 0.879, 0.974, 0.996, 1.000 and 1.000.
2. 8 shards, fraction of queries that get all 10 neighbors: 0, 0.237, 0.785, 0.964, 0.996 and 1. The average hides the queries that lose results.
3. 16 shards, average recall: 0.761, 0.962, 0.996, 1.000, 1.000, 1.000. More shards spread the 10 neighbors thinner, so a small per-shard k loses less, but there are more shards to ask.

Asking every shard or segment for the full k is always correct, but wasteful when k is large and there are many pieces. Qdrant's segment searcher trims it with exactly these statistics ([sampling table source](https://github.com/qdrant/qdrant/blob/master/lib/collection/src/collection_manager/probabilistic_search_sampling.rs)): for a segment holding a fraction p of the points, it asks for a limit read from a precomputed Poisson table, chosen so that all segments cover the full top with probability 0.999. The limit is never below the search's ef and never above the requested limit, so it only bites for large limits. Qdrant uses the same table across shards: for a limit of 128 or more (and not exact search), each shard is asked for a sampled limit with a 1.2 safety factor ([query source](https://github.com/qdrant/qdrant/blob/master/lib/collection/src/collection/query.rs)).

**Replicas** are full copies of a shard on other nodes, for availability and read throughput. In Qdrant, `replication_factor` sets the number of copies (the default of 1 means no extra copy). There is no fixed primary: writes run in parallel on all active replicas, any replica can serve a read, and each replica is active, dead or partial (resynchronizing). Raft (a consensus protocol in which an elected leader orders changes in a replicated log) is used only for cluster metadata such as collections and shard placement, not for point writes. A collection can use only as many nodes as it has shards, and `shard_number` is fixed at creation in self-hosted Qdrant (resharding is a Qdrant Cloud feature), which is why its docs suggest at least 2 shards per node, or 12 when you expect growth, since 12 divides evenly over 1, 2, 3, 6 and 12 nodes.

Moving a shard shows why segments and the WAL matter at cluster scale. Qdrant offers three transfer methods:

- `stream_records` sends the points in batches; simple and robust, but the target must rebuild its indexes.
- `snapshot` ships the segments with their HNSW and quantized data; new writes are queued on the source and replayed in order afterwards.
- `wal_delta` sends only the WAL operations the target missed. It suits a replica that was briefly down, because a WAL normally holds no more than about 64 MB of recent operations; if the gap is too big it falls back to another method.

**Animation: Milvus: WAL owners, query nodes and object storage**
1. Writes: the proxy splits a batch by shard (each shard is a virtual channel) and sends each part to the streaming node that currently owns that channel's WAL.
2. The streaming node stamps each message with a timestamp oracle (TSO) value, appends it to the WAL, keeps it as growing data and later flushes sealed, immutable segments to object storage.
3. Query nodes load sealed segments from object storage. Compute and storage scale separately: add query nodes for search load without copying data between them by hand.
4. Search: the proxy asks the query delegator (a per-shard coordinator on the streaming node) of every shard; each searches its growing data locally, asks query nodes for the sealed part, merges, and the proxy merges the shards.

That is Milvus's disaggregated design, from its [streaming service](https://github.com/milvus-io/milvus-docs/blob/v2.6.x/site/en/reference/architecture/streaming_service.md) and data processing docs. A WAL runs on exactly one streaming node at a time, enforced by fencing (the WAL storage rejects writes from a node that lost ownership), and can move to another node, which recovers it from the log; clients wait until it is ready. The **query delegator** runs next to the WAL, searches the shard's growing data, forwards the sealed part to query nodes, merges the results, and broadcasts deletes to the query nodes. The sealed segments are the immutable segments of the segments lesson, now shared through object storage.

Fan-out has a latency price as well: a query waits for its slowest shard. If each shard independently finishes within its own p99 99% of the time, all 16 shards do so only $0.99^{16} = 85.1\%$ of the time, so the 16-shard query's p99 is set by each shard's 99.94th percentile. Why that happens, and what hedged requests do about it, is in the Tail latency (p99, p99.9) and coordinated omission course.

> **key:** Hash sharding buys balance by making every query visit every shard, and each shard must return its own full top-k (or a statistically safe fraction of it). Replicas add read capacity and availability, not recall.

> **warn:** Shard count is hard to change later. In self-hosted Qdrant `shard_number` is fixed at creation, and a collection with fewer shards than nodes leaves nodes idle. Plan shards for the cluster you expect, not the one you have.

**Quiz:** Search quality dropped after a collection was moved from 1 node to 8 hash shards. The service asks each shard for its top 2 and merges the 16 results into a top 10. What is the most likely cause?
A. Hash sharding moves vectors away from their HNSW neighbors, which breaks the graphs
B. Some shards hold 3 or more of the true top 10 but return only 2, so those neighbors are dropped before the merge
C. Replication creates duplicate results that push true neighbors out
D. The coordinator merges scores from different shards that are not comparable

*Answer:* B. Some shards hold 3 or more of the true top 10 but return only 2, so those neighbors are dropped before the merge. With random placement, 10 neighbors over 8 shards often put 3 or more in one shard. Simulated average recall@10 is 0.879 at per-shard k = 2, with only 24% of queries fully correct. Asking each shard for 10 (or a safe sampled limit) fixes it. Each shard builds its own graph over its own points, so the graphs are fine.

**Quiz:** A self-hosted Qdrant collection was created with shard_number 3 on 3 nodes. You add 3 more nodes. What happens to the data?
A. Qdrant splits the 3 shards into 6 automatically
B. Each new node receives half of one shard
C. Shards stay on the original nodes until moved, and at most 3 nodes can hold distinct shards; new nodes can host replicas, but spreading data over 6 needs more shards, meaning a new collection
D. The new nodes become coordinators that store nothing

*Answer:* C. Shards stay on the original nodes until moved, and at most 3 nodes can hold distinct shards; new nodes can host replicas, but spreading data over 6 needs more shards, meaning a new collection. A shard cannot span nodes, and in self-hosted Qdrant the shard count is fixed at creation (resharding is a Qdrant Cloud feature). New nodes start empty; you can move shards or add replicas to them, but 3 shards cannot occupy 6 nodes with distinct data.

## Lesson 9: When a write becomes searchable: refresh, replicas and consistency

A client inserts a vector, gets a success response, searches at once, and the vector is not there. Is that a bug? In most vector databases it is the documented default. The WAL lesson showed when a write becomes **durable** (it is in the log). This lesson is about when it becomes **visible** to search, a separate moment, and about what replicas of a shard may disagree on in between.

**On one node**, visibility depends on when the searchable structures are updated:

- Lucene and Elasticsearch: documents become searchable when a new segment is opened for reading, a **refresh**. Elasticsearch refreshes every second, but only on indices searched within 30 seconds ([docs](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search)); `refresh=wait_for` returns a write once a refresh made it visible ([details](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/refresh-parameter)).
- Qdrant: by default an update returns once it is acknowledged, and the docs warn the data may not be searchable yet (the request may even fail later); `wait=true` returns only after the operation is applied ([awaiting result](https://qdrant.tech/documentation/manage-data/points/)). Its `indexed_only` option skips segments not yet indexed, trading completeness for speed.
- pgvector: an ordinary Postgres index with ACID transactions, logged in Postgres's WAL ([README](https://github.com/pgvector/pgvector)), so a committed row is visible to the next query on the primary; a streaming read replica can lag behind.

**Across replicas**, Qdrant by default favors availability and throughput: writes run in parallel on all active replicas, and a read goes to one replica of each shard. Three knobs tighten that:

- `write_consistency_factor` (default 1, up to the replica count): how many replicas must acknowledge a write before the client gets a success. With fewer active replicas, writes fail and must be retried.
- Read `consistency`: `all` and `majority` query all replicas and return points present on all of them or on a majority; `quorum` asks a random majority; a number asks that many.
- Write `ordering`: `weak` (default) allows reordering, `medium` serializes through a dynamically elected leader, `strong` through a permanent leader, which is unavailable while that leader is down.

**Animation: Qdrant, 3 replicas, write_consistency_factor 2**
1. Replica A coordinates the upsert of point P and sends it to the other two replicas of the shard, in parallel with applying it itself.
2. B acknowledges. With A that makes 2 of 3, which meets write_consistency_factor 2, so the client gets success while C is still behind.
3. A default read goes to a single replica. If it lands on C, P is missing. Qdrant's docs call this blinking: a point appears, disappears and reappears across identical requests.
4. With consistency=majority the read queries all replicas and keeps points present on a majority. P is on A and B, so it is returned even though C lags.

Weaviate makes the same tradeoff with a leaderless design ([consistency docs](https://docs.weaviate.io/weaviate/concepts/replication-architecture/consistency)). A write is always sent to all n replicas, but the coordinator replies after ONE, QUORUM (n/2 + 1, the default) or ALL of them acknowledge; reads are tuned the same way. When replicas return different answers to a QUORUM or ALL read, the coordinator repairs the stale ones (read repair). Raft is again used only for cluster metadata. Why overlapping read and write quorums see each other's writes is in the Replication and quorums course.

Milvus expresses consistency with timestamps ([consistency levels](https://github.com/milvus-io/milvus-docs/blob/v2.6.x/site/en/reference/tune_consistency.md)). Every WAL message carries a TSO timestamp, and synchronization timestamps are inserted into the WAL; the latest one a delegator has seen is its **ServiceTime**, and all data before it is visible. A search carries a **GuaranteeTs**: if it is at or below ServiceTime the search runs at once, otherwise it waits.

- **Strong**: GuaranteeTs is the latest timestamp, so the search waits for everything written before it.
- **Bounded** (the default): a time somewhat earlier than the latest, tolerating a little staleness.
- **Session**: the time of this client's own last write, so a client always sees its own writes.
- **Eventually**: a tiny value, so the search never waits.

**Predict:** Toy timings: client A writes at 100 ms and client B at 140 ms. A delegator's ServiceTime moves only when a sync timestamp arrives, at 120 ms and again at 240 ms. A search with Strong consistency arrives at 150 ms. When does it run, and which writes does it see?

*Answer:* It waits until 240 ms and then sees both writes. Strong needs ServiceTime to reach 150, and only the next sync timestamp moves it there.

**Animation: Toy Milvus timeline: when does a search run?**
1. Toy timings: client A writes at 100 ms, client B at 140 ms. ServiceTime advances when a sync timestamp arrives, here at 120 and 240 ms. Simplified: the real interval is a configuration detail.
2. A search arrives at 150 ms. Strong sets GuaranteeTs = 150, above ServiceTime 120, so it waits until 240 ms and then sees both writes.
3. Client A searching with Session sets GuaranteeTs = 100, its own last write. ServiceTime 120 already covers it, so the search runs at once and sees A's write, though not B's.
4. Eventually never waits and searches whatever is visible, here data up to 120 ms. Had the sync arrived at 160 ms instead, Session would have waited for it and Eventually would have missed A's write.

> **key:** Acknowledged, durable and visible are three different moments, and on a replicated shard each replica reaches them at its own time. Every engine lets you pay latency to close the gap: wait=true or refresh=wait_for for your own writes, more acknowledging replicas for writes, majority or Strong reads for everyone.

> **warn:** An insert-then-search test that passes on a laptop can flake in production, where refreshes, segment optimization and replica lag stretch the gap. Make the test wait explicitly instead of sleeping for a guessed number of milliseconds.

**Quiz:** A Milvus integration test inserts 5 vectors and immediately searches with the collection's default consistency level; sometimes only 3 come back. Which change fixes the test with the least cost to other clients?
A. Run this client's searches with Session consistency, which waits only for this client's own writes
B. Switch the whole collection to Strong
C. Raise the search's nprobe or ef so the index looks harder
D. Sleep for 5 seconds after every insert

*Answer:* A. Run this client's searches with Session consistency, which waits only for this client's own writes. The default is Bounded, which tolerates recent writes being invisible. Session sets the guarantee timestamp to the client's last write, so the test sees its 5 vectors without making every other client wait as Strong would. A search parameter cannot find data the delegator has not made visible, and a sleep is a guess.

**Quiz:** A Qdrant shard has 3 replicas, one node is down, and write_consistency_factor is 3. What happens to upserts?
A. They succeed on 2 replicas and the third catches up later
B. They are queued on the coordinator until the node returns
C. They are routed through the leader with strong ordering
D. They fail with an error, because fewer than 3 replicas are active; with a factor of 1 or 2 they would succeed and the dead replica would be recovered later

*Answer:* D. They fail with an error, because fewer than 3 replicas are active; with a factor of 1 or 2 they would succeed and the dead replica would be recovered later. Writes fail when fewer replicas are active than write_consistency_factor, and the client must retry. Setting the factor equal to the replication factor rejects unreplicated updates, which avoids resynchronizing later at the cost of availability.

## Sources

- [hnswlib: hnswalg.h (layout, prefetch, markDelete)](https://github.com/nmslib/hnswlib/blob/master/hnswlib/hnswalg.h)
- [hnswlib: space_ip.h (SSE, AVX, AVX-512 kernels)](https://github.com/nmslib/hnswlib/blob/master/hnswlib/space_ip.h)
- [FAISS: auto-vectorized distance kernels](https://github.com/facebookresearch/faiss/blob/main/faiss/utils/simd_impl/distances_autovec-inl.h)
- [NumKong (formerly SimSIMD) SIMD kernels](https://github.com/ashvardanian/NumKong)
- [Lucene99HnswVectorsFormat source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/codecs/lucene99/Lucene99HnswVectorsFormat.java)
- [Lucene99FlatVectorsFormat source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/codecs/lucene99/Lucene99FlatVectorsFormat.java)
- [Lucene IncrementalHnswGraphMerger source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/hnsw/IncrementalHnswGraphMerger.java)
- [Qdrant docs: Storage](https://qdrant.tech/documentation/concepts/storage/)
- [Qdrant docs: Optimizer](https://qdrant.tech/documentation/ops-optimization/optimizer/)
- [Milvus docs: Data processing](https://github.com/milvus-io/milvus-docs/blob/v2.6.x/site/en/reference/architecture/data_processing.md)
- [Lance table format: fragments and deletion files](https://github.com/lance-format/lance/blob/main/docs/src/format/table/index.md)
- [DiskANN (NeurIPS 2019)](https://papers.nips.cc/paper/2019/hash/09853c7fb1d3f8ee67a61b6bf4a7f8e6-Abstract.html)
- [Faiss wiki: Implementation notes (BLAS path)](https://github.com/facebookresearch/faiss/wiki/Implementation-notes)
- [Faiss: distances.cpp (BLAS threshold and tiles)](https://github.com/facebookresearch/faiss/blob/main/faiss/utils/distances.cpp)
- [Johnson, Douze, Jegou: Billion-scale similarity search with GPUs](https://arxiv.org/abs/1702.08734)
- [x86 reference: VPDPBUSD](https://www.felixcloutier.com/x86/vpdpbusd)
- [Lucene PanamaVectorUtilSupport (int8 kernels)](https://github.com/apache/lucene/blob/main/lucene/core/src/java25/org/apache/lucene/internal/vectorization/PanamaVectorUtilSupport.java)
- [Qdrant docs: Quantization](https://qdrant.tech/documentation/manage-data/quantization/)
- [Qdrant docs: Horizontal scaling](https://qdrant.tech/documentation/scaling/horizontal-scaling/)
- [Qdrant docs: Distributed deployment](https://qdrant.tech/documentation/scaling/distributed_deployment/)
- [Qdrant docs: Consistency guarantees](https://qdrant.tech/documentation/scaling/consistency-guarantees/)
- [Qdrant: probabilistic segment search sampling](https://github.com/qdrant/qdrant/blob/master/lib/collection/src/collection_manager/probabilistic_search_sampling.rs)
- [Milvus docs: Consistency level](https://github.com/milvus-io/milvus-docs/blob/v2.6.x/site/en/reference/tune_consistency.md)
- [Weaviate docs: Replication consistency](https://docs.weaviate.io/weaviate/concepts/replication-architecture/consistency)
