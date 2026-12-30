# SIMD: AVX2, AVX-512, Arm Neon and SVE from the lanes up

How one instruction processes 4 to 64 lanes, how to write loops with tails, reductions, shuffles and masks, how to filter and search with masks, why latency and bandwidth cap speedups, SVE, and shipping SIMD.

Performance · Advanced · 8 lessons · about 120 minutes · https://devdump.katkode.com/courses/simd

Why it matters: SIMD needs SoA-friendly data and an eye on auto-vectorization.

Prerequisites: [Data-oriented design: struct-of-arrays vs array-of-structs](https://devdump.katkode.com/courses/data-oriented-design-soa-aos.md), [Compilers and optimization levels (-O2, LTO, inlining)](https://devdump.katkode.com/courses/compiler-optimization-levels.md)

## What you will learn

- Compute how many lanes a 128, 256 or 512-bit register holds for each element type
- Write a SIMD loop with a vector body, horizontal reduction and correct tail, and explain why float sums change
- Move data between lanes with shuffles, permutes and table lookups, and explain the AVX2 128-bit lane limit
- Explain how multiple accumulators and memory bandwidth limit SIMD speedups, using a simple model
- Use compare masks, AVX-512 mask registers and SVE predicates instead of branches and scalar tails
- Filter and search with masks: compress or left-pack active lanes, find the first match, keep tails from faulting
- Choose between -march builds and runtime dispatch, and weigh the clock-speed cost of wide vectors

## Lesson 1: One instruction, many lanes: SIMD registers and lane counts

A scalar loop like `for (i...) z[i] = x[i] + y[i]` issues one add instruction per element. Yet every modern CPU core has registers that are 128 to 512 bits wide, and instructions that treat such a register as a small array of independent **lanes**.

**SIMD** (single instruction, multiple data) means one instruction applies the same operation to every lane at once. A 256-bit register holds eight 32-bit floats, so one vector add does the work of eight scalar adds.

**Animation: z = x + y: scalar steps versus one 8-lane vector add**
1. Scalar code: one load of x, one load of y, one add and one store per element. Instruction 1 computes z[0] = 3 + 2 = 5.
2. After four scalar iterations only half the array is done. The add unit handled one 32-bit value each time, even though its register could hold eight.
3. SIMD: one 256-bit load brings x[0..7] into a register, another brings y[0..7], and one vector add produces all eight sums. Lane j only ever talks to lane j.

Operations like this, where lane j of the result depends only on lane j of the inputs, are **vertical**. Operations that combine lanes inside one register, such as summing all eight lanes into one number, are **horizontal**. Vertical work is cheap and is where SIMD shines; horizontal steps need extra **shuffle** instructions (instructions that move values between lanes; lesson 3 shows how they work), so good SIMD code does them rarely, usually once at the end of a loop.

The register width fixes the lane count, and the lane count depends on the element type:

- **x86 SSE** family (the name stands for Streaming SIMD Extensions): 128-bit `xmm` registers.
- **x86 AVX and AVX2**: 256-bit `ymm` registers (the low half of each is an `xmm`).
- **x86 AVX-512**: 512-bit `zmm` registers. Intel describes 32 of them plus eight dedicated **mask registers** (lesson 5).
- **Arm Neon** (also called Advanced SIMD): 32 registers `V0` to `V31`, 128 bits each.
- **Arm SVE** (Scalable Vector Extension): 32 registers `Z0` to `Z31` whose width is chosen by the chip, from 128 to 2048 bits (lesson 7).

**Animation: Lanes per register by element type**
1. 128-bit register (SSE, Neon, smallest SVE): 16 bytes, 8 shorts, 4 floats or 2 doubles. Lanes = register bits / element bits.
2. 256-bit register (AVX2): every lane count doubles. 8 floats per instruction.
3. 512-bit register (AVX-512, or SVE on a 512-bit implementation): 64 bytes or 16 floats in one instruction. Narrow types get the most lanes, which is why byte-level work like parsing benefits so much.

**Predict:** A 512-bit add handles 16 floats per instruction instead of 1. Should a loop that sums a 1 GB float array run 16 times faster with AVX-512?

*Answer:* **Usually not.** Three things eat the ideal factor:

1. **Memory bandwidth.** If the core cannot pull bytes from DRAM fast enough, wider adds just wait (lesson 4).
2. **Dependency chains.** A sum feeds each add into the next; with one accumulator you are bound by add latency, not width (lesson 4).
3. **Overheads.** Loop tails, the final horizontal reduction and data that is not contiguous all cost extra instructions.

The lane count is a ceiling on speedup, not a promise.

You already know from the compiler course that `-O2` and `-O3` can **auto-vectorize** simple loops. There are three ways to get SIMD into a program, from least to most control:

1. **Auto-vectorization**: write plain loops over contiguous data (struct-of-arrays helps) and let LLVM or GCC do it.
2. **Portable SIMD libraries** such as Google Highway, which expose vector types that compile to SSE, AVX2, AVX-512, Neon or SVE.
3. **Intrinsics**: C functions such as `_mm256_add_ps` that map almost one to one onto machine instructions. Rust exposes the same names in `std::arch`.

> **key:** A SIMD register is a small array of lanes. One instruction does the same operation on every lane. Lane count = register width / element width, so 4, 8 or 16 floats for 128, 256 or 512 bits. Vertical (lane-wise) work is cheap; horizontal (across-lane) work costs shuffles.

> **warn:** Misconception: "wider vectors always mean proportionally faster code." Width is only the upper bound. Memory bandwidth, latency chains and loop overheads decide how much of it you actually get.

**Quiz:** How many 8-bit integers does one AVX-512 `zmm` register hold, and how many 64-bit doubles?
A. 64 and 8
B. 16 and 2
C. 32 and 4
D. 512 and 64

*Answer:* A. 64 and 8. 512 bits / 8 bits = 64 bytes, and 512 / 64 = 8 doubles. 512 and 64 would be counting bits, not lanes; 16 and 2 is the 128-bit case.

**Quiz:** Which of these operations is horizontal rather than vertical?
A. out[i] = a[i] * b[i] for 8 lanes
B. out[i] = max(a[i], 0) for 8 lanes
C. Adding the 8 lanes of one register into a single total
D. Comparing a[i] > b[i] lane by lane

*Answer:* C. Adding the 8 lanes of one register into a single total. A horizontal operation combines lanes of the same register. The other three only pair lane i with lane i, so they are vertical and cost one instruction each.

## Lesson 2: Writing a vector loop: intrinsics, reductions and tails

Intrinsics are the most direct way to write SIMD by hand. On x86 their names follow a pattern: `_mm256_` means a 256-bit operation, the verb says what it does, and the suffix gives the element type (`_ps` packed single floats, `_pd` packed doubles, `_epi32` packed 32-bit ints). The type `__m256` is a 256-bit register holding 8 floats.

Here is a complete sum of a float array with AVX2. It has the three parts every hand-written SIMD loop has: a **vector body**, a **horizontal reduction** and a **scalar tail**.

```
#include <immintrin.h>   // AVX2 intrinsics
float sum_avx2(const float *a, long n) {
    __m256 acc = _mm256_setzero_ps();        // 8 lanes of 0
    long i = 0;
    for (; i + 8 <= n; i += 8)               // main vector loop
        acc = _mm256_add_ps(acc, _mm256_loadu_ps(a + i));
    // horizontal reduction: 8 lanes to 1 float
    __m128 lo = _mm256_castps256_ps128(acc);
    __m128 hi = _mm256_extractf128_ps(acc, 1);
    __m128 s4 = _mm_add_ps(lo, hi);          // 4 lanes
    s4 = _mm_add_ps(s4, _mm_movehl_ps(s4, s4));   // 2 lanes
    s4 = _mm_add_ss(s4, _mm_movehdup_ps(s4));     // 1 lane
    float s = _mm_cvtss_f32(s4);
    for (; i < n; i++)                       // scalar tail
        s += a[i];
    return s;
}
```
*Compile with -mavx2 (or -march=x86-64-v3). loadu means unaligned load, so a need not be 32-byte aligned (its address need not be a multiple of 32).*

**Animation: Tracing sum_avx2 on a = {1, 2, ..., 19}**
1. Start: the accumulator is 8 lanes of zero. n = 19 is not a multiple of 8, so the vector loop cannot cover everything.
2. First vector iteration: one load reads a[0..7], one add puts them into the 8 lanes.
3. Second iteration adds a[8..15] lane by lane: lane 0 holds 1 + 9 = 10, lane 7 holds 8 + 16 = 24. Each lane is its own running sum.
4. i = 16 and 16 + 8 > 19, so the loop stops. Fold the halves: castps256_ps128 takes lanes 0..3, extractf128 copies lanes 4..7 down, and one add gives 4 sums.
5. movehl moves lanes 2 and 3 down onto 0 and 1, movehdup copies lane 1 onto lane 0, with an add after each: 4 lanes to 2 to 1. Lane moves like these are shuffles (lesson 3).
6. The scalar tail handles the 3 leftover elements: 136 + 17 + 18 + 19 = 190, the exact sum of 1 to 19.

Compiled with Clang for x86-64 with `-mavx2`, the optimizer constant-folds a call on 1..19: it returns 190.

Notice what the lanes really are: eight **separate partial sums**, lane j summing elements j, j+8, j+16 and so on. That is a different order of additions from the scalar loop, which matters for floating point. The four reduction intrinsics are all **lane moves**, shuffles that bring values from other lanes into lane 0; the next lesson explains them.

**Predict:** Floats round after every add. Take a = {1e8, 1, 1, 1, -1e8, 1, 1, 1} (exact sum 6). What does a plain left-to-right float loop return, and what does a 4-lane SIMD sum return?

*Answer:* **Scalar: 3. SIMD: 6.**

In float32, numbers near 1e8 are spaced 8 apart, so 1e8 + 1 rounds back to 1e8.

Why 8: a float32 keeps 24 significant bits. 1e8 lies between $2^{26}$ and $2^{27}$, so the last of those 24 bits is worth $2^{26-23} = 8$, and 1e8 + 1 is nearer 1e8 than the next float, 1e8 + 8.

The scalar loop loses all three 1s, then subtracts 1e8 to get 0, then adds the last three: **3**.

With 4 lanes, lane 0 sums 1e8 and -1e8 to 0 while lanes 1 to 3 each sum 1 + 1 = 2. The total is **6**. Running both versions on an Arm CPU gives exactly these results. Neither order is wrong; they are different programs.

This is why compilers refuse to vectorize a float reduction by default. The LLVM documentation says floating-point reductions are vectorized only when reassociation is allowed (the compiler may regroup (a + b) + c as a + (b + c)), for example with `-ffast-math` or its subset `-fassociative-math -fno-signed-zeros -fno-trapping-math`. Clang tells you so if you ask for remarks:

```
clang -O2 -mavx2 -c sum.c -Rpass-analysis=loop-vectorize
sum.c:3:36: remark: loop not vectorized: cannot prove it is safe to
  reorder floating-point operations; allow reordering by specifying
  '#pragma clang loop vectorize(enable)' before the loop or by
  providing the compiler option '-ffast-math'

clang -O2 -mavx2 -ffast-math -c sum.c -Rpass=loop-vectorize
sum.c:3:5: remark: vectorized loop (vectorization width: 8,
  interleaved count: 4)
```
*Real output from Clang 21 targeting x86-64 Linux for the plain loop `for (i...) s += a[i];` over floats.*

Integer sums have no such problem because integer addition (with wraparound) is associative, so compilers vectorize them freely. For floats you have three honest choices: allow reassociation for that file or loop, write the intrinsics yourself (accepting the new order), or keep the scalar order. Arm SVE also offers an ordered reduction instruction, `fadda`, so a compiler can vectorize while keeping the exact scalar order, at lower speed.

> **tip:** Ask the compiler before you write intrinsics. `-Rpass=loop-vectorize`, `-Rpass-missed=loop-vectorize` and `-Rpass-analysis=loop-vectorize` (Clang) report which loops were vectorized and what blocked the others. Often one `restrict` or one flag fixes it.

> **key:** Every hand-written SIMD loop has a vector body, a horizontal reduction and a tail. A vector reduction adds in a different order than the scalar loop, so float results can change, which is why compilers need permission to reassociate.

**Quiz:** You remove the scalar tail loop from sum_avx2 to save code. What happens for n = 19?
A. Nothing, the vector loop reads all 19 elements
B. It returns 136, silently dropping a[16], a[17] and a[18]
C. It crashes because the last load is out of bounds
D. It returns 190 but more slowly

*Answer:* B. It returns 136, silently dropping a[16], a[17] and a[18]. The vector loop stops at i = 16 because 16 + 8 > 19, so it never reads past the end. Without the tail the last 3 elements are never added: you get 136 instead of 190. Silent wrong answers like this are the classic SIMD bug.

**Quiz:** Clang will not vectorize `for (...) s += a[i];` over floats at -O2, but does vectorize the same loop over ints. Why?
A. Integer SIMD registers are wider
B. Floats cannot be loaded with vector loads
C. The loop has an aliasing problem only for floats
D. Vectorizing changes the order of additions, which changes float rounding but not integer results

*Answer:* D. Vectorizing changes the order of additions, which changes float rounding but not integer results. Wraparound integer addition is associative, so any order gives the same bits. Float addition rounds at every step, so reordering can change the result, and the compiler needs -ffast-math (or at least its -fassociative-math -fno-signed-zeros -fno-trapping-math subset) or a pragma to allow it.

## Lesson 3: Moving data between lanes: shuffles, permutes and table lookups

Everything so far kept lane j talking only to lane j. Real code also needs to **move** values between lanes: reverse bytes, swap halves, pull every second element out, or fold eight lanes into one as the reduction in the last lesson did.

The general tool is a **shuffle**: given a data vector and an **index vector**, output lane i receives the data lane named by index i, so out[i] = data[idx[i]]. Reversing 4 lanes {a, b, c, d} uses the index vector {3, 2, 1, 0} and gives {d, c, b, a}. Intel's manuals often say **permute** for the same idea; both words mean one instruction that rearranges lanes.

On Arm, the byte shuffle is `tbl` (table lookup); its intrinsic `vqtbl1q_u8(t, idx)` treats a 16-byte register `t` as a table and returns `t[idx[i]]` in each lane. The Arm architecture defines what happens when an index is past the end of the table: the result for that lane is 0.

The x86 byte shuffle is `pshufb` (from SSSE3, Supplemental SSE3; intrinsic `_mm_shuffle_epi8`). Intel's rule is slightly different: if bit 7 of an index byte is set, the output byte is 0; otherwise only the low 4 bits of the index are used. So index 0x80 gives 0 on both ISAs, but index 16 (0x10) gives 0 on Neon and byte 0 on x86.

**Animation: Neon tbl: out[i] = src[idx[i]], 16 bytes**
1. Two inputs: the data bytes 10 to 25 and an index vector 15, 14, ..., 0. Each output lane will read the data lane its index names.
2. Lane 0 has index 15, so out[0] = src[15] = 25; lane 15 has index 0, so out[15] = 10. One instruction reversed all 16 bytes.
3. Indices may repeat (lanes 0 to 3 all read src[0]) and may be out of range: 16, 200 and 255 are past the 16-byte table, so tbl writes 0 there. Output from running this on an Arm CPU.

```
uint8x16_t t = vld1q_u8(src);                 // 10, 11, ..., 25
uint8x16_t r = vqtbl1q_u8(t, vld1q_u8(rev));    // rev = 15, 14, ..., 0
uint8x16_t m = vqtbl1q_u8(t, vld1q_u8(mix));

// output on an Arm CPU (clang -O2):
// reversed  25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10
// idx        0  0  0  0  3  3  3  3 16 200 255  5  5 15  1  2
// tbl       10 10 10 10 13 13 13 13  0  0  0 15 15 25 11 12
```
*Neon byte shuffles and their output. The three out-of-range indices produced 0, as the Arm definition of TBL says.*

**Predict:** AVX2 doubles the register to 32 bytes. You want to reverse 32 bytes, so you call `_mm256_shuffle_epi8(v, idx)` with idx = 15, 14, ..., 0 in both 16-byte halves (no index byte can be above 15). Starting from bytes 0..31, what comes out?

*Answer:* **15..0 followed by 31..16**, not 31..0.

Intel defines the 256-bit `vpshufb` as two independent 16-byte shuffles: the index in each 128-bit half selects only from the same half. Each half got reversed, but the halves were never swapped. Clang shows this when it constant-folds the call: the stored bytes are 15 down to 0, then 31 down to 16.

The fix needs a second, **lane-crossing** instruction that moves data between the halves.

**Animation: Reversing 32 bytes with AVX2: vpshufb stays in its half**
1. A ymm register holding bytes 0 to 31, drawn as its two 128-bit halves. The goal is 31, 30, ..., 0.
2. vpshufb with index 15..0 in both halves. Intel defines the 256-bit form as two separate 16-byte shuffles: each half can only pick from itself. Result: 15..0 then 31..16.
3. vpermq with control 0x4E moves whole 64-bit quarters across the halves (order 2, 3, 0, 1), swapping them. Now the register reads 31..0.

```
rev32:                     ; clang -O2 -mavx2 -S, target x86_64
    vpshufb  LCPI2_0(%rip), %ymm0, %ymm0  ; ymm0 = ymm0[15,...,0,31,...,16]
    vpermq   $78, %ymm0, %ymm0            ; ymm0 = ymm0[2,3,0,1]  (78 = 0x4E)
    retq
```
*The C was `_mm256_permute4x64_epi64(_mm256_shuffle_epi8(v, idx), 0x4E)`. The comments are Clang's own: which source bytes, and which 64-bit quarters, each instruction picks. Compiled for an x86-64 target.*

AVX2's lane-crossing permutes are `vpermd` (8 x 32-bit lanes chosen by an index vector, intrinsic `_mm256_permutevar8x32_epi32`) and `vpermq` (4 x 64-bit lanes chosen by a constant). They cost more than in-lane shuffles. The measurement tables at [uops.info](https://uops.info/) give, for Intel Skylake with 256-bit registers: [`vpshufb`](https://uops.info/html-instr/VPSHUFB_YMM_YMM_YMM.html) latency 1 cycle, `vpermd` and `vpermq` latency 3 cycles, all three at one per cycle on a single execution port (port 5; a port is one of the paths through which the core issues work to its execution units). So code that needs many cross-half moves tends to be limited by that one port. Other cores have different numbers; look yours up there.

A byte shuffle is also a **16-entry table lookup** running in 16 lanes at once: put the table in the data register and the keys in the index register. simdjson, for example, classifies input characters with two `vpshufb` lookups per block instead of a chain of compares.

The classic example is population count (the number of 1 bits) from Muła, Kurz and Lemire's paper *Faster Population Counts Using AVX2 Instructions*. A byte has two 4-bit halves (**nibbles**); a 16-entry table gives the bit count of any nibble. Look up the low nibbles, look up the high nibbles, add.

**Animation: Popcount of 8 bytes with two 16-entry table lookups**
1. The table holds the bit count of every 4-bit value: entry 7 (binary 0111) is 3, entry 15 is 4. It fits in one 16-byte register, so a byte shuffle can look it up.
2. Split each byte into nibbles: AND with 0x0F keeps the low 4 bits, a right shift by 4 gives the high 4 bits. 0x37 splits into 7 and 3.
3. Use the low nibbles as shuffle indices into the table: lane 4 reads table[7] = 3. One instruction does all 16 lanes.
4. Look up the high nibbles the same way: lane 4 reads table[3] = 2.
5. Add the two lookups: 0x37 has 3 + 2 = 5 one bits. All eight counts match a scalar popcount, checked by running the Neon code below.

```
static uint8x16_t popcnt_bytes(uint8x16_t v) {
    const uint8_t lut[16] = {0,1,1,2,1,2,2,3,1,2,2,3,2,3,3,4};
    uint8x16_t table = vld1q_u8(lut);
    uint8x16_t lo = vandq_u8(v, vdupq_n_u8(0x0F));   // low nibble
    uint8x16_t hi = vshrq_n_u8(v, 4);                // high nibble
    return vaddq_u8(vqtbl1q_u8(table, lo), vqtbl1q_u8(table, hi));
}
// output for 0x00 0x01 0x0F 0x10 0x37 0x80 0xAB 0xFF:
// 0 1 4 1 5 1 5 8, equal to __builtin_popcount and to vcntq_u8
```
*The paper's SSE version is the same with _mm_shuffle_epi8, and_si128 and a 16-bit shift (srli_epi16) followed by an AND, because x86 has no 8-bit vector shift. Neon also has a native byte popcount, vcntq_u8; the lookup idea is what generalizes.*

Now the reduction in `sum_avx2` reads as a list of lane moves:

- `_mm256_castps256_ps128(acc)` takes the low 4 lanes. It is a reinterpretation, not an instruction: Clang emits nothing for it.
- `_mm256_extractf128_ps(acc, 1)` copies lanes 4 to 7 into a 128-bit register: a lane-crossing move (`vextractf128`).
- `_mm_movehl_ps(s4, s4)` moves lanes 2 and 3 down to lanes 0 and 1 (Clang chose the equivalent `vshufpd`).
- `_mm_movehdup_ps(s4)` duplicates the odd lanes, so lane 1 lands in lane 0 (`vmovshdup`).

Each move halves the live lanes, so 8 lanes need 3 steps.

Two more lane movers you will meet constantly:

- **De-interleaving loads.** Neon's `vld2q_f32` loads 8 floats stored as x, y, x, y, ... and returns all the x values in one register and all the y values in another (`vld3q_u8` does r, g, b pixels). For example, {1, 10, 2, 20, 3, 30, 4, 40} comes back as x = {1, 2, 3, 4} and y = {10, 20, 30, 40}. Whether to store data that way at all is a layout question; the *Data-oriented design* course owns it.
- **Integer width changes.** Narrow lanes overflow: 200 + 100 in an 8-bit lane wraps to 44. A **saturating** add (`vqadd_u8`) clamps to 255 instead, and a **widening** add (`vaddl_u8`, 8-bit inputs, 16-bit results) gives 300. Sums of many bytes widen first or flush counters before they can overflow.

**Dot-product instructions** combine a multiply, widening and a horizontal add: Arm's `udot`/`sdot` multiply four 8-bit pairs inside each 32-bit lane and add the four products into that lane's 32-bit accumulator; x86's VNNI (Vector Neural Network Instructions) `vpdpbusd` does the same with unsigned times signed bytes. For example, `vdotq_u32` turns the bytes {1,2,3,4} and {1,1,1,1} into 10 in one lane. This is why int8 kernels run so fast; the *Vector database internals* course uses them for quantized distance scans.

> **warn:** Misconception: "a 256-bit shuffle can move any byte anywhere." `vpshufb` and `vpshufd`, like many AVX2 shuffles, work inside each 128-bit half. Moving data across halves needs a lane-crossing instruction such as `vpermd`, `vpermq` or `vperm2i128`; on Skylake `vpermd` and `vpermq` take 3 cycles where `vpshufb` takes 1.

> **key:** A shuffle computes out[i] = data[idx[i]]. Byte shuffles (`pshufb`, Neon `tbl`) double as 16-entry table lookups, which is how SIMD code classifies, counts and translates bytes. AVX2 shuffles stay inside 128-bit halves; crossing them takes a separate permute.

**Quiz:** Your AVX2 byte reverse calls `_mm256_shuffle_epi8` once with indices 15..0 in both halves. Testing on bytes 0..31 gives 15, 14, ..., 0, 31, 30, ..., 16. Why?
A. The index vector should count 31..0, so it was built wrong
B. The input pointer was not 32-byte aligned
C. vpshufb shuffles each 128-bit half independently, so the halves still need swapping with a lane-crossing permute
D. pshufb ignores the upper index bits on Intel but not on AMD

*Answer:* C. vpshufb shuffles each 128-bit half independently, so the halves still need swapping with a lane-crossing permute. The 256-bit vpshufb is two 16-byte shuffles; an index can only pick from its own half, and no index can reach the other half (only the low 4 bits count; bit 7 set gives 0). Each half was reversed correctly; add vpermq with 0x4E (or vperm2i128) to swap the halves.

**Quiz:** A Neon `tbl` and an SSE `pshufb` both receive the index byte 16 (0x10) for some lane, with a 16-byte table. What does each produce in that lane?
A. Neon 0; x86 the table's byte 0
B. Both produce 0
C. Both produce the table's byte 0
D. Neon the table's byte 0; x86 0

*Answer:* A. Neon 0; x86 the table's byte 0. Arm defines any index past the table as 0. pshufb writes 0 only when bit 7 is set; otherwise it uses the low 4 bits, and 0x10 has low bits 0, so it reads byte 0. Code ported between them must keep indices in range or set bit 7 for zeros.

**Quiz:** In the nibble popcount, why is the table 16 entries and not 256?
A. 256-entry tables give wrong counts for bytes above 127
B. The CPU caches only 16 bytes
C. Population count is only defined for 4-bit values
D. pshufb and one-register tbl index only 16 bytes, so each byte becomes two 4-bit keys

*Answer:* D. pshufb and one-register tbl index only 16 bytes, so each byte becomes two 4-bit keys. pshufb and single-register tbl index one 16-byte register, so keys must be 0 to 15. Splitting a byte into nibbles makes two lookups of 16 entries each, and adding them gives the byte's count.

## Lesson 4: Why speedups fall short: latency chains and the memory wall

A sum has a hidden enemy: each add needs the result of the previous one. That chain of dependent instructions is called a **loop-carried dependency**. An add unit is **pipelined**: it can start a new add every cycle, but each add takes several cycles of **latency** before its result is ready. If every add waits for the one before it, the pipeline sits mostly idle, whatever the vector width.

**Predict:** Take a simple model: each add has 4 cycles of latency, and the add unit can start one new add per cycle. With a single accumulator, how many cycles do 8 dependent adds take?

*Answer:* **32 cycles.** Each add needs the previous result, so the 8 adds run one after another: 8 x 4 = 32, and the add unit is busy only a quarter of the time. Width does not help here, because every lane waits on the same chain.

The fix is **multiple accumulators**: keep k independent partial sums (k separate vector registers) and rotate between them. Adds on different accumulators do not depend on each other, so they overlap in the pipeline. This is exactly what Clang did in lesson 2: "interleaved count: 4" meant four `ymm` accumulators.

**Animation: 8 vector adds with 1, 2 and 4 accumulators**
1. Simplified model: 4-cycle add latency, at most one new add per cycle. With one accumulator every add waits for the last: 8 adds take 32 cycles and the unit is busy only a quarter of the time.
2. Two accumulators: two independent chains interleave, offset by one cycle, so adds overlap in pairs. 17 cycles, nearly half.
3. Four accumulators cover the 4-cycle latency: a new add starts every cycle. 11 cycles here, about 1 cycle per add once the pipeline is full (8 cycles of issue plus the last add's latency).

$$
\text{accumulators needed} \approx \text{latency (cycles)} \times \text{adds issued per cycle}
$$
*Why: each accumulator has only one add in flight at a time, and keeping the add units full needs latency times issue rate adds in flight. With 4-cycle latency and two add units that is about 8 accumulators. Real numbers vary by core; check the vendor optimization guide.*

Where do real latencies come from? Per-instruction measurements for many cores are published at [uops.info](https://uops.info/), and the vendors' optimization manuals give similar tables. One worked line: uops.info lists `vaddps` on 256-bit registers for Intel Skylake at 4 cycles latency and a throughput of 0.5 cycles, meaning two can start per cycle. So keeping both add units busy needs about 4 x 2 = 8 independent accumulators, which is the case in the caption above.

Does this show up on real hardware? We timed three versions of a float sum on one Arm CPU core (Clang -O2, best of 5 runs): plain scalar code with vectorization disabled, Neon with one 4-lane accumulator, and Neon with four accumulators. The arrays were 4096 floats (16 KB, fits in L1 cache) and 64 Mi floats (Mi means $2^{20}$, so about 67 million floats; 256 MB, streams from DRAM).

**Animation: Measured speedup over scalar, one Arm core**
1. 16 KB array in L1: scalar 0.541 ns per element, 1 accumulator 0.121 ns (4.5x, about the 4-lane width), 4 accumulators 0.035 ns (15.5x). Width gave 4x; breaking the dependency chain gave another 3.4x.
2. 256 MB array from DRAM: 0.546, 0.138 and 0.045 ns per element. The 4-accumulator version now reads about 88 GB/s and slows to 12.1x: memory, not arithmetic, starts to set the pace.

That second scene points at the other ceiling. A **memory-bound** loop is limited by how fast bytes arrive, not by how fast you compute on them. A simple model: per element, the scalar compute takes $t_c$ nanoseconds and the loop must move $b$ bytes at bandwidth $BW$ (GB/s, which is bytes per ns). With $W$ lanes the compute part shrinks by $W$ but the memory part does not:

$$
\text{speedup}(W) = \frac{\max(t_c,\; b / BW)}{\max(t_c / W,\; b / BW)}
$$
*In words: speedup is scalar time over W-lane time, and each time is the larger of compute time and memory time, because the two overlap. Simplified roofline-style model: assumes perfect overlap and ignores caches.*

Read it from the right. As W grows, $t_c / W$ shrinks toward 0, so the bottom of the fraction becomes the memory time $b / BW$ and stops falling. The best any width can give is therefore $t_c$ divided by $b / BW$. For a float sum, $b$ = 4 bytes; at 30 GB/s (an illustrative figure; the Arm core above streamed about 88 GB/s) the memory time is 4 / 30, about 0.133 ns per element, so the cap is 0.54 / 0.133, about 4 times.

This is the idea behind the **roofline model**: performance sits under two limits, a flat roof set by compute speed and a sloped line set by bandwidth times arithmetic per byte, and whichever is lower wins.

**Animation: SIMD speedup versus lane count under a bandwidth limit**
1. A float sum (4 bytes per element) at 0.54 ns of scalar work, with 30 GB/s available: the curve flattens at about 4x. Past 4 lanes, extra width buys nothing.
2. Same loop with 100 GB/s: the cap rises to 13.5x, reached at about 13.5 lanes, so 16 is the first power of two at the cap. More bandwidth (or data already in cache) lets width pay off.
3. a[i] = b[i] + c[i] moves 12 bytes per element for one add. At 30 GB/s the model caps the speedup at 1.35x: a streaming add is memory-bound almost immediately.
4. Heavy math per element (2 ns of scalar work, like a polynomial or exp) at 4 bytes and 30 GB/s: the cap is 15x. SIMD wins most where arithmetic per byte is high.

> **key:** Two ceilings limit SIMD: latency chains (fix with several independent accumulators) and memory bandwidth (fix by doing more work per byte or keeping data in cache). Lane count only matters once both are out of the way.

> **warn:** Misconception: "my SIMD loop is slow, so I need wider vectors." If it streams from DRAM with little math per byte, it is memory-bound and AVX-512 will not help. Measure bytes per second against your machine's bandwidth first.

**Quiz:** Your Neon float sum with one accumulator runs exactly 4x faster than scalar, never more, even on data in L1. What is the most likely next step?
A. Use 4 to 8 independent accumulators and combine them at the end
B. Switch to 512-bit vectors
C. Align the array to 64 bytes
D. Add -O3

*Answer:* A. Use 4 to 8 independent accumulators and combine them at the end. Both the scalar and the 1-accumulator loops are bound by add latency: one add per chain per latency period. Independent accumulators overlap the chain; in the measurements earlier in this lesson that gave 4.5x to 15.5x.

**Quiz:** Using the model with t_c = 0.54 ns, b = 12 bytes, BW = 30 GB/s, what is the best speedup any lane count can give?
A. About 4x
B. About 16x
C. About 1.35x
D. Unlimited

*Answer:* C. About 1.35x. The memory term is 12 / 30 = 0.4 ns per element and scalar compute is 0.54 ns. With infinite lanes time drops to 0.4 ns, so the speedup is at most 0.54 / 0.4 = 1.35x.

## Lesson 5: Masks instead of branches: compares, blends and AVX-512

Lanes cannot take different branches: one instruction runs on all of them. So how do you vectorize `out[i] = x[i] > 0 ? 2 * x[i] : 0`, that is, twice x where x is positive and zero elsewhere? You turn control flow into data flow. Compute **both** sides for every lane, compute a **mask** saying which lanes took which side, then **select** per lane.

```
__m256 v = _mm256_loadu_ps(x);
__m256 m = _mm256_cmp_ps(v, _mm256_setzero_ps(), _CMP_GT_OQ);
__m256 d = _mm256_add_ps(v, v);                  // 2 * x, every lane
__m256 r = _mm256_blendv_ps(_mm256_setzero_ps(), d, m);
_mm256_storeu_ps(out, r);
int bits = _mm256_movemask_ps(m);   // one bit per lane
```
*AVX2 version for 8 floats. _CMP_GT_OQ is the greater-than predicate, ordered and quiet (the O and Q): false if either input is NaN, and a quiet NaN raises no floating-point exception. blendv is the variable blend: it takes each lane's choice from the top bit of that lane in a mask vector.*

**Animation: Branch-free select: out = x > 0 ? 2x : 0**
1. Load 8 floats into one register.
2. A vector compare writes a mask: in AVX2 each lane becomes all 1 bits (true) or all 0 bits (false). Note 0 is not > 0, so lane 5 is false.
3. Compute the true side for every lane, even lanes that will throw it away. Doubling is cheap, so wasting half of it costs less than a branch per element.
4. blendv picks 2x where the mask is set and 0 elsewhere. Result {6, 0, 1, 0, 4, 0, 0, 14}, checked by constant-folding the AVX2 code with Clang.

The mask is also data you can count. `_mm256_movemask_ps` packs the top bit of each lane into an ordinary integer, here 0b10010101 = 149 (lanes 0, 2, 4 and 7). A population count (lesson 3) of that integer says how many elements matched; its lowest set bit says where the first match is, and clearing that bit and repeating visits every match (traced below). This compare, movemask, bit-trick pattern is the core of SIMD parsers such as **simdjson**, which classifies 64 input bytes at a time into bitmasks of quotes, backslashes and structural characters.

**Animation: Visiting every match in the mask 149**
1. popcount(149) = 4: four lanes matched, known before looking at any of them.
2. The lowest set bit is bit 0, so the first match is lane 0. s & (s - 1) clears exactly that bit: 149 becomes 148.
3. Next lowest is bit 2: lane 2. Clearing it leaves 144.
4. Lane 4, then lane 7, and s reaches 0. Four iterations for four matches, never touching the non-matching lanes. simdjson turns its bitmasks into positions with this tzcnt and blsr loop.

**AVX-512 makes masks first class.** Instead of storing a mask in a vector register, compares write one bit per lane into one of eight dedicated mask registers (`k0` to `k7`; `k0` cannot serve as a write mask, because that encoding means no masking; C type `__mmask16` for 16 floats). Almost every instruction can then take a mask, in two flavors:

- **merge masking** (`_mm512_mask_add_ps(src, k, a, b)`): lanes with a 0 bit keep the value from `src`.
- **zero masking** (`_mm512_maskz_add_ps(k, a, b)`): lanes with a 0 bit become 0.

That removes the separate blend and, more importantly, solves the loop tail.

```
float sum_avx512(const float *a, long n) {
    __m512 acc = _mm512_setzero_ps();
    for (long i = 0; i < n; i += 16) {
        long rem = n - i;
        __mmask16 k = rem >= 16 ? 0xFFFF : (__mmask16)((1u << rem) - 1);
        acc = _mm512_add_ps(acc, _mm512_maskz_loadu_ps(k, a + i));
    }
    return _mm512_reduce_add_ps(acc);   // horizontal sum helper
}
```
*No scalar tail: the last iteration loads only the remaining lanes and fills the rest with zeros.*

**Animation: AVX-512 tail with a mask register, n = 19, 16 lanes**
1. Iteration i = 0: 19 - 0 >= 16, so k = 0xFFFF and all 16 lanes load a[0..15].
2. Iteration i = 16: only 3 elements remain, so k = (1 << 3) - 1 = 0x0007. Lanes 0 to 2 load a[16..18]; lanes 3 to 15 are masked off: they read as 0 and are not accessed, so they cannot fault past the end.

**Predict:** A loop does `if (x[i] > 0) out[i] = expensive(x[i]);` and only 1 element in 1000 is positive. Will a mask-and-blend SIMD version be faster than the scalar branch?

*Answer:* **Probably not.** Masking computes `expensive` for every lane and throws most results away. When a branch is rare and well predicted, the scalar loop skips the work almost for free. Masks win when both sides are cheap or the condition is unpredictable. A common middle ground is to test the mask first (`if (movemask == 0) continue;`) so all-false vectors skip the expensive part entirely; the next lesson builds on that test.

> **key:** Lanes cannot branch, so SIMD code computes both sides, builds a per-lane mask with a compare, and selects. AVX2 keeps masks in vector registers and uses blendv and movemask; AVX-512 has mask registers k0 to k7 with merge or zero masking, which also handles loop tails.

**Quiz:** In AVX-512, `r = _mm512_mask_add_ps(src, k, a, b)` with k = 0x0003. What are lanes 0 and 5 of r?
A. Lane 0 = a0 + b0, lane 5 = 0
B. Lane 0 = src0, lane 5 = a5 + b5
C. Both lanes are a + b; k only affects stores
D. Lane 0 = a0 + b0, lane 5 = src5

*Answer:* D. Lane 0 = a0 + b0, lane 5 = src5. 0x0003 sets bits 0 and 1, so lanes 0 and 1 get a + b. The mask_ form is merge masking: inactive lanes copy src. The maskz_ form would have produced 0 in lane 5.

**Quiz:** Your AVX2 select gives out[i] = 2x for x = NaN lanes on one machine and 0 on another build. Which part of the code is the likely suspect?
A. The blendv argument order
B. The compare predicate (ordered versus unordered)
C. movemask
D. loadu versus load

*Answer:* B. The compare predicate (ordered versus unordered). An ordered predicate like _CMP_GT_OQ returns false when an input is NaN, so NaN lanes become 0; an unordered predicate such as _CMP_NLE_UQ (not less-or-equal) returns true for NaN. If two builds use different predicates or a compiler rewrites the comparison under -ffast-math, NaN handling changes.

**Quiz:** A compare over 8 lanes gives movemask 0b01001000. Which lanes matched, and which one does the tzcnt loop visit first?
A. Lanes 1 and 4; lane 1 first
B. Lanes 3 and 6; lane 6 first
C. Lanes 3 and 6; lane 3 first
D. Lanes 6 and 3; both at once

*Answer:* C. Lanes 3 and 6; lane 3 first. Bit i of a movemask is lane i, counted from the right, so 0b01001000 has bits 3 and 6 set. tzcnt finds the lowest set bit, so the loop visits lane 3, clears that bit, then visits lane 6. Lanes 1 and 4 come from reading the bits from the left.

## Lesson 6: Filtering with masks: compress, left-pack and early exit

The select in the last lesson wrote every lane. Filtering is harder: from {3, 14, 7, 22} keep the values greater than 10 and write them **densely**, giving {14, 22} with no gaps. The number of outputs changes from vector to vector, so each vector's survivors must be packed to the front and the output pointer must move by however many there were. This is called **stream compaction** or **left-packing**.

A compare already gives the mask. What is missing is an instruction that packs the active lanes together.

**AVX-512 has one**: `vpcompressd` copies the lanes whose mask bit is 1 into consecutive positions, starting at the lowest. With a memory destination it writes only those lanes. The intrinsic `_mm512_mask_compressstoreu_epi32(dst, k, v)` stores them at `dst`, and `popcount(k)` says how far to advance. One portability catch: on AMD Zen 4, [uops.info](https://uops.info/html-instr/VPCOMPRESSD_M512_K_ZMM.html) measures this memory-destination form at about 72 cycles per instruction, against about 1.3 for the register form, so portable code often compresses into a register (`_mm512_maskz_compress_epi32`) and does a full store with spare room, as in the AVX2 version below.

```
long filter_gt_avx512(int32_t *out, const int32_t *x, long n, int32_t t) {
    int32_t *o = out;
    __m512i vt = _mm512_set1_epi32(t);
    long i = 0;
    for (; i + 16 <= n; i += 16) {
        __m512i v = _mm512_loadu_si512(x + i);
        __mmask16 k = _mm512_cmpgt_epi32_mask(v, vt);   // 1 bit per lane
        _mm512_mask_compressstoreu_epi32(o, k, v);       // pack the 1 lanes
        o += _mm_popcnt_u32(k);                         // advance by count
    }
    for (; i < n; i++) if (x[i] > t) *o++ = x[i];
    return o - out;
}
// clang -O2 -mavx512f -mpopcnt -S, target x86_64, loop body:
//   vmovdqu64  (%rsi,%r9,4), %zmm1
//   vpcmpgtd   %zmm0, %zmm1, %k1
//   vpcompressd %zmm1, (%rax) {%k1}
//   kmovw      %k1, %r8d
//   popcntl    %r8d, %r8d
```
*Compiled for an x86-64 target. The scalar tail handles n not divisible by 16; a tail mask as in the previous lesson's masked load, applied to the load and the compare, could replace it.*

**Animation: AVX-512 compress store: keep x > 10 from 16 ints**
1. One 512-bit load brings 16 ints. The threshold t = 10 is broadcast to all lanes.
2. vpcmpgtd writes one bit per lane into k1. Lanes 1, 3, 5, 8, 10, 12 and 14 pass (10 is not > 10), so k = 0b0101010100101010 = 0x552A, read from lane 15 down to lane 0.
3. vpcompressd writes only the active lanes, packed together from out[0]: 14, 22, 11, 15, 30, 12, 19. Nothing is written past out[6].
4. Advance the output pointer by popcount(k) = 7, so the next vector's survivors land at out[7]. That matches a plain scalar filter.

**AVX2 has no compress instruction**, so code emulates it with a lookup table of shuffles. The movemask of an 8-lane compare is a number from 0 to 255. Precompute, for each of the 256 masks, a `vpermd` index vector that lists the positions of its set bits in order. Then: compare, movemask, load table row, one `vpermd`, store all 8 lanes, advance by popcount.

Computing a row by hand: mask 149 is binary 10010101, bits 0, 2, 4 and 7, so row 149 is 0, 2, 4, 7, then four don't-care entries. The table takes 256 x 32 bytes = 8 KiB. Because the store always writes 8 lanes, the output buffer needs room for 7 junk ints past the last real one.

**Animation: AVX2 left-pack: movemask, table row, vpermd**
1. Eight ints, keep x > 10. AVX2 compares give all-ones lanes in a ymm register, and vmovmskps packs their top bits into an int.
2. Lanes 0, 2, 4 and 7 pass, so bits = 1 + 4 + 16 + 128 = 149 (binary 10010101), the same mask as the previous lesson.
3. Row 149 of a precomputed 256-row table lists the set-bit positions in order: 0, 2, 4, 7, then filler (0 here). Building it is a loop over all 256 masks done once.
4. vpermd moves lanes 0, 2, 4, 7 to the front: 12, 25, 11, 40. All 8 lanes are stored, so the tail holds junk (copies of 12). Advance by popcount(149) = 4; the next store overwrites the junk.

```
extern const int32_t lut8[256][8];   // row m: positions of the set bits of m
...
    __m256i v = _mm256_loadu_si256((const __m256i *)(x + i));
    __m256i m = _mm256_cmpgt_epi32(v, vt);
    int bits = _mm256_movemask_ps(_mm256_castsi256_ps(m));   // 8 bits
    __m256i idx = _mm256_loadu_si256((const __m256i *)lut8[bits]);
    _mm256_storeu_si256((__m256i *)o, _mm256_permutevar8x32_epi32(v, idx));
    o += _mm_popcnt_u32(bits);
// clang -O2 -mavx2 -mpopcnt -S, target x86_64:
//   vpcmpgtd %ymm0, %ymm1, %ymm2
//   vmovmskps %ymm2, %ebx
//   popcntl %ebx, %r14d
//   vmovdqu (%r11,%rbx), %ymm2
//   vpermd %ymm1, %ymm2, %ymm1
//   vmovdqu %ymm1, (%rax)
```
*The AVX2 loop body and Clang's x86 output. The table load is the price of not having compress: it is another memory access per vector, though 8 KiB stays hot in L1.*

**On Arm**, SVE (lesson 7) has `svcompact(pg, v)`, which moves the elements active in the predicate `pg` (SVE's lane mask) to the lowest lanes (for 32 and 64-bit elements in base SVE). Neon has neither compress nor movemask, but the same table idea works with 4 lanes: AND the compare result with {1, 2, 4, 8} and add across lanes (`vaddvq_u32`) to get a 4-bit mask, then use a 16-row table of `tbl` byte indices. Unused output bytes get index 0xFF, which `tbl` turns into 0. Run on an Arm CPU, the 16 ints from the AVX-512 example came out as 14, 22, 11, 15, 30, 12, 19, and 2,000 random arrays of 0 to 69 elements all matched a scalar filter.

The other big use of a mask is **finding the first match and leaving early**. `memchr` and `strlen` compare a whole vector with the target byte, movemask it, and if the mask is 0 move on with one test and one branch per 32 bytes. When it is not 0, the **trailing zero count** (`tzcnt`, the index of the lowest set bit) is the position of the first match. glibc's AVX2 `strlen` is built around exactly `vpcmpeqb`, `vpmovmskb` and `tzcnt`. The `if (movemask == 0) continue;` idea from the last lesson is this pattern.

**Animation: Find the first space in 32 bytes: compare, movemask, tzcnt**
1. 32 bytes of an HTTP request (sp is a space, CR and LF are the line-end bytes). One vpcmpeqb compares all 32 with ' '.
2. Matches at bytes 3, 15 and 31. vpmovmskb packs the 32 compare results into one int: bits 3, 15 and 31 set, 0x80008008.
3. tzcnt (count trailing zeros) of 0x80008008 is 3: the first space is at byte 3. If the mask had been 0, the loop would skip straight to the next 32 bytes with a single test.

```
int find_first32(const uint8_t *p, uint8_t c) {          // AVX2
    __m256i eq = _mm256_cmpeq_epi8(_mm256_loadu_si256((const __m256i *)p),
                                   _mm256_set1_epi8((char)c));
    unsigned bits = (unsigned)_mm256_movemask_epi8(eq);   // 32 bits
    return bits ? (int)__builtin_ctz(bits) : -1;          // tzcnt
}
int find_first16(const uint8_t *p, uint8_t c) {          // Neon
    uint8x16_t eq = vceqq_u8(vld1q_u8(p), vdupq_n_u8(c));
    // no movemask: narrow each 16-bit pair to 8 bits, giving 4 bits per byte
    uint64_t bits = vget_lane_u64(vreinterpret_u64_u8(
        vshrn_n_u16(vreinterpretq_u16_u8(eq), 4)), 0);
    return bits ? __builtin_ctzll(bits) / 4 : -1;
}
// clang -O2 -march=x86-64-v3: vpcmpeqb, vpmovmskb, tzcntl;
// tzcnt needs BMI1, so with -mavx2 alone Clang emits bsfl instead.
// Neon, on "GET /index.html ": ' ' at 3, '.' at 10, 'Z' -1
```
*Neon's usual substitute for movemask is the shift-right-narrow trick above: each byte of the result holds 4 bits of each of two compare bytes, so the match index is the trailing zero count divided by 4.*

**Why the masked tail in the last lesson cannot crash.** A load that touches an unmapped page faults, even if you planned to ignore those bytes. Intel's manual says that no exception can come from a masked-off element and that for some instructions with a memory operand, masked loads among them, memory faults are suppressed for elements whose mask bit is 0; the AVX `vmaskmov` loads promise the same. So the last iteration of `sum_avx512` reads `a[16..18]` and the 13 masked lanes are not accessed in a way that can fault.

An **unmasked** full-width load past the end of an array is different: it is safe only if it cannot reach the next page. Pages are 4 KiB on x86 (16 KiB on some Arm systems), a multiple of 32, so a 32-byte load from a 32-byte aligned address never crosses a page. glibc's `strlen` therefore checks whether `p mod 4096` is above 4096 - 32 before its first unaligned load, and aligns the rest. That is assembly: in C, reading past an object is still undefined behavior and AddressSanitizer flags it.

**Predict:** A string routine does one unaligned 32-byte load at an address whose offset within its 4 KiB page is 4080. The string is 5 bytes long and its terminator is inside those 5. Can the load crash?

*Answer:* **Yes.** The load covers page offsets 4080 to 4111, so its last 16 bytes are in the next page. If that page is unmapped, the load faults, even though every byte the routine cares about is in the first page.

This is exactly the case glibc tests for: 4080 is above 4096 - 32 = 4064, so it takes a separate path for loads near a page end. Aligned loads, masked loads, or SVE's first-faulting loads (lesson 7) are the three ways around it.

One more mask tool, for scatters: **conflict detection**. A vectorized histogram does `count[idx[i]]++` for 16 lanes at once with a gather (load each lane from its own address), add and scatter (store each lane to its own address), which goes wrong when two lanes hold the same index (both read the old count; one increment is lost). The AVX-512 conflict detection instruction `vpconflictd` compares each lane with all lower lanes and sets bit j when lane j holds the same value. For indices {3, 1, 3, 7, 1, 3, 0, 2} it gives {0, 0, 1, 0, 2, 5, 0, 0}: lane 5 conflicts with lanes 0 and 2 (bits 0 and 2, value 5). Code then handles the conflicting lanes in extra passes.

**Build it: count the bytes equal to c.** On x86 this is compare, movemask, popcount per 32 bytes (Clang's AVX2 output is `vpcmpeqb`, `vpmovmskb`, `popcntl`). On Neon there is no movemask, so keep 16 byte counters instead: a matching lane of `vceqq_u8` is 0xFF, which is -1 as a byte, so subtracting it adds 1. Byte counters overflow after 255 matches, so flush them every 255 vectors with the widening sum `vaddlvq_u8`. The test sizes are the tail cases 0, 1, 15, 16, 17 (lanes - 1, lanes, lanes + 1) and sizes around the 255-vector flush point; lesson 8 turns this into a rule.

```
long count_neon(const uint8_t *p, long n, uint8_t c) {
    uint8x16_t vc = vdupq_n_u8(c);
    uint64_t total = 0; long i = 0;
    while (i + 16 <= n) {
        uint8x16_t acc = vdupq_n_u8(0);            // 16 byte counters
        long stop = i + 16 * 255;                  // flush before overflow
        if (stop > n - 15) stop = n - 15;
        for (; i < stop; i += 16)
            acc = vsubq_u8(acc, vceqq_u8(vld1q_u8(p + i), vc));  // match = -1
        total += vaddlvq_u8(acc);                  // widen and sum
    }
    for (; i < n; i++) total += (p[i] == c);       // scalar tail
    return (long)total;
}
```
*Checked against the scalar loop at n = 0, 1, 15, 16, 17, 4079, 4080, 4097 and 100003. Timed with clang -O2 on one Arm core, best of 5 repetitions per process, 3 separate processes run one at a time.*

**Animation: Count bytes equal to c: speedup over scalar, one Arm core**
1. 16 KiB buffer (in L1). Scalar 0.225 ns per byte, auto-vectorized 0.107 (2.0x to 2.1x), Neon 0.023 (9.5x to 9.8x across 3 runs). The compiler widened every byte compare to 64-bit counters.
2. 64 MiB buffer (from DRAM): auto 2.1x, Neon 10.0x (10.0x to 10.05x), about 44 GB/s, half the 88 GB/s lesson 4 measured. Not memory-bound yet: each vsubq_u8 waits for the last on one accumulator (see below).

The middle bar is a lesson in widening. The plain loop `cnt += (p[i] == c)` with a 64-bit `cnt` was auto-vectorized, but Clang widened each byte compare through 16, 32 and 64-bit lanes (chains of `ushll` instructions) to add into 64-bit counters. The hand version keeps 8-bit counters and widens once per 255 vectors.

It is still latency-bound, the lesson 4 trap: every `vsubq_u8` waits for the previous one on a single `acc`. Rerun with four accumulators on the same core (one run each), it took 0.0073 ns per byte in L1 instead of 0.0244, and 0.0114 from DRAM, about 88 GB/s: there it finally meets the memory wall.

Databases run the same filter on whole columns and pass the surviving row positions on as a **selection vector**; the *Columnar storage and vectorized execution* course covers that side.

> **key:** A mask from a compare does three jobs: select (blend), filter (compress the active lanes, advance by popcount) and search (movemask, then tzcnt finds the first match; zero means skip). AVX-512 and SVE compress in hardware; AVX2 and Neon use a lookup table of shuffles. Masked loads do not fault on masked-off lanes; unmasked overreads are safe only within a page.

**Quiz:** A compress store writes a 16-lane vector under the mask k = 0x0F0F. By how many elements does the output pointer advance?
A. 16, one per lane
B. 4
C. 15, the highest set bit
D. 8

*Answer:* D. 8. 0x0F0F has bits 0 to 3 and 8 to 11 set, so popcount(k) = 8 lanes were written and the pointer moves by 8. Advancing by 16 leaves gaps of stale data, the classic filter bug.

**Quiz:** Your AVX2 left-pack filter is correct on most inputs but corrupts the memory just past `out` when nearly every element passes. What was overlooked?
A. vpermd cannot move lanes across 128-bit halves
B. The movemask has the bit order reversed
C. Each iteration stores all 8 lanes, so the buffer needs 7 spare slots past the last real output
D. popcount should be applied to the compare vector, not the mask

*Answer:* C. Each iteration stores all 8 lanes, so the buffer needs 7 spare slots past the last real output. The store always writes 8 ints, of which only popcount(bits) are real. The final iteration can therefore write up to 7 junk ints past the last kept value; size the buffer for that, or finish with a masked or scalar store. vpermd does cross halves, which is why it is used here.

## Lesson 7: Arm Neon and SVE: fixed width versus length agnostic

**Arm Neon** is the fixed-width SIMD of 64-bit Arm: 32 registers of 128 bits, so 4 floats per instruction, with intrinsics like `vld1q_f32` (load 4 floats), `vaddq_f32` (add) and `vaddvq_f32` (horizontal add of all lanes). It works just like SSE: you write a vector body, a reduction and a scalar tail, and the compiler auto-vectorizes simple loops for it. The benchmark in lesson 4 was Neon code.

Fixed width has a cost the x86 history shows clearly: SSE, then AVX, then AVX-512 each needed new instructions, new intrinsics and rewritten hand-tuned code. The SVE paper (Stephens et al., 2017) states the alternative: let each chip choose any vector length that is a multiple of 128 bits from 128 to 2048, and write code that does not know the length (Arm later [restricted the lengths](https://lists.infradead.org/pipermail/linux-arm-kernel/2023-January/801780.html) to powers of two: 128, 256, 512, 1024 or 2048). This is **vector-length agnostic** (VLA) programming. The chip's vector length is written **VL**. The same binary then runs on a 128-bit phone core and a 512-bit server core.

SVE makes that work with **predicates**. It adds 16 predicate registers `P0` to `P15` (arithmetic and memory instructions use `P0` to `P7`). A predicate holds one enable bit per byte of the vector, so it can describe active lanes for any element size. The key instruction is `whilelt`: given `i` and `n`, it sets lane j active exactly when i + j < n. The loop tail is no longer a special case; it is just the last iteration with a partly false predicate.

The example below is **saxpy**, a name from BLAS (Basic Linear Algebra Subprograms), the standard math library interface: single precision, a times x plus y. Its `svmla` compiles to a **fused multiply-add** (Clang emits `fmad` below): one instruction that multiplies and adds with a single rounding at the end.

```
#include <arm_sve.h>
void saxpy_sve(float *y, const float *x, float a, int64_t n) {
    for (int64_t i = 0; i < n; i += svcntw()) {   // svcntw: floats per vector
        svbool_t pg = svwhilelt_b32(i, n);       // lane j active if i + j < n
        svfloat32_t vx = svld1(pg, x + i);       // inactive lanes not loaded
        svfloat32_t vy = svld1(pg, y + i);
        vy = svmla_x(pg, vy, vx, a);             // vy + vx * a
        svst1(pg, y + i, vy);                    // inactive lanes not stored
    }
}
```
*y = a * x + y with SVE intrinsics from ACLE, the Arm C Language Extensions. The _x suffix means inactive lanes of the result are don't-care; _m would merge them from the first vector argument and _z would zero them.*

**Predict:** The same SVE saxpy binary runs with n = 10 on a 128-bit chip (4 floats per vector) and on a 512-bit chip (16 floats per vector). How many loop iterations does each run?

*Answer:* **3 and 1.** With 4 lanes the loop runs at i = 0, 4 and 8, the last with only 2 lanes active. With 16 lanes one iteration covers all 10 elements, with 6 lanes off. Nothing is recompiled: the loop reads the lane count at run time.

**Animation: One binary, three vector lengths: saxpy with n = 10 floats**
1. VL = 128 bits (4 floats). Iteration i = 0: whilelt(0, 10) makes all 4 lanes true.
2. VL = 128, i = 4: again 4 true lanes. i grew by svcntw() = 4, the number of 32-bit lanes on this chip.
3. VL = 128, i = 8: whilelt(8, 10) gives T T F F. Two lanes do work, two are off, then i = 12 is not < 10 and the loop ends. 3 iterations, no scalar tail.
4. Same binary on a 256-bit SVE chip (8 floats): i = 0 covers lanes 0 to 7, then i = 8 has predicate T T F F F F F F. 2 iterations.
5. On a 512-bit chip (16 floats) one iteration does it all: 10 lanes true, 6 false. Nothing was recompiled; svcntw() and incw read the length at run time.

**Animation: What Clang emits for saxpy_sve**
1. Setup: broadcast the scalar a into every lane of z0, set i = 0. No lane count appears anywhere in the code.
2. whilelt builds p0 from i and n. On a 128-bit chip p0 = T T T T for i = 0.
3. Predicated loads (/z: inactive lanes become zero), a fused multiply-add merged under p0, and a predicated store that writes only active lanes.
4. incw advances i by the number of 32-bit lanes, read from the hardware: 4 here, 16 on a 512-bit chip.
5. Last pass on a 128-bit chip: i = 8, p0 = T T F F. Loads and stores touch only y[8] and y[9]. Then i = 12, the branch falls through.

Two more SVE ideas from the paper make previously hard loops vectorizable:

- **Gather and scatter** load and store lanes from a vector of addresses, for indexed data like `a[idx[i]]`.
- **First-faulting loads** (`ldff1`) speculatively load a whole vector; the first active lane faults normally, but if a later lane would fault (say, past the end of a string into an unmapped page), it and the lanes after it are recorded as not loaded in the first-fault register **FFR** instead of crashing. That lets `strlen`, whose length is unknown until you find the zero byte, be vectorized safely.

Later extensions such as SVE2 add more instructions under the same length-agnostic model.

> **warn:** Misconception: "SVE code is written for a particular width like 512 bits." VLA code must never assume a length; use svcntw() and whilelt. ACLE warns that something like `svptrue_pat_b32(SV_VL16)` loads no data at all on chips narrower than 512 bits.

> **key:** Neon is fixed 128-bit SIMD. SVE is vector-length agnostic: 128 to 2048 bits (a power of two), chosen by the chip. Predicates from whilelt make the tail just another iteration, so one binary scales across vector lengths.

**Quiz:** In SVE intrinsics, `svmla_x(pg, ...)` and `svmla_z(pg, ...)` differ only in the suffix. What do the inactive lanes of each result hold?
A. _x: unspecified values; _z: zero
B. _x: zero; _z: the first vector argument
C. _x: the first vector argument; _z: unspecified
D. Both: the first vector argument

*Answer:* A. _x: unspecified values; _z: zero. _x means don't-care: the compiler may pick whichever instruction form is cheapest, so inactive lanes hold unspecified values. _z zeroes them, and _m would merge them from the first vector argument. saxpy never stores its inactive lanes, so _x is the right choice there.

**Quiz:** Why can SVE vectorize strlen safely while a naive fixed-width SIMD strlen risks a crash?
A. SVE registers are wider
B. First-faulting loads record lanes that would fault in FFR instead of trapping
C. SVE checks string lengths in hardware
D. strlen is always auto-vectorized on Arm

*Answer:* B. First-faulting loads record lanes that would fault in FFR instead of trapping. Reading a full vector past the terminating zero can cross into an unmapped page. ldff1 suppresses faults after the first active lane and marks which lanes loaded in FFR, so the loop processes only those and continues. Fixed-width code needs alignment tricks to avoid crossing pages.

## Lesson 8: Shipping SIMD: -march levels, runtime dispatch, portability

A binary must run on the CPUs your users actually have. Plain `x86-64` only guarantees SSE2. If you compile with `-march=native` or `-march=x86-64-v4`, the compiler may use AVX-512 anywhere, and the program typically dies with an illegal-instruction error (the SIGILL signal on Linux) on a CPU without it. The Rust `std::arch` docs say it plainly: a binary built with a feature enabled must only run on systems that have it.

GCC and Clang name the common x86 levels after the x86-64 psABI (processor-specific application binary interface). Checking the predefined macros Clang sets for each:

- `x86-64` (baseline): SSE and SSE2.
- `x86-64-v2`: adds SSE3, SSSE3, SSE4.1, SSE4.2 and POPCNT (population count, from lessons 3 and 5), plus CMPXCHG16B and LAHF/SAHF.
- `x86-64-v3`: adds AVX, AVX2, FMA, BMI1 and BMI2 (two sets of bit manipulation instructions), F16C (16-bit float conversion), LZCNT (leading zero count) and MOVBE (load or store with bytes swapped, for big-endian data).
- `x86-64-v4`: adds the AVX-512 subsets F (foundation), BW (byte and word lanes), CD (conflict detection), DQ (doubleword and quadword) and VL (vector length extensions: the same operations on 128 and 256-bit registers).

So there are two strategies: **static** (compile for a level and require it) or **dynamic** (compile several versions and pick one at run time).

**Animation: Static target versus runtime dispatch**
1. Static: one build for x86-64-v4. Fast and simple when you control the hardware, as in a server fleet.
2. Run that binary on a CPU without AVX-512 and the first AVX-512 instruction faults. The program dies; there is no slow fallback.
3. Dynamic: target_clones compiles three copies plus a resolver. On an AVX-512 machine the resolver reads the CPU's feature bits and binds saxpy to the 512-bit copy.
4. The same binary on an AVX2-only CPU binds to the 8-float copy, and on an old CPU to the SSE2 default. One download, best code on each machine.

```
__attribute__((target_clones("avx512f", "avx2", "default")))
void saxpy(float *restrict y, const float *restrict x, float a, long n) {
    for (long i = 0; i < n; i++) y[i] = a * x[i] + y[i];
}
// GCC and Clang build three copies of the loop, one per target,
// plus a resolver that the dynamic loader runs once to pick one.
```
*Function multiversioning. On ELF systems (the executable and linkable format of Linux binaries) GCC implements the choice with an indirect function (ifunc) resolved by the dynamic linker at load time, so later calls pay no check.*

You can also dispatch by hand. GCC's `__builtin_cpu_supports("avx2")` returns whether the running CPU has a feature; call it once and store a function pointer. Rust's standard pattern combines a runtime check with a function compiled for the feature:

```
fn sum(a: &[f32]) -> f32 {
    #[cfg(any(target_arch = "x86", target_arch = "x86_64"))]
    {
        if is_x86_feature_detected!("avx2") {
            return unsafe { sum_avx2(a) };   // safe: we just checked
        }
    }
    sum_fallback(a)
}

#[cfg(any(target_arch = "x86", target_arch = "x86_64"))]
#[target_feature(enable = "avx2")]
unsafe fn sum_avx2(a: &[f32]) -> f32 { sum_fallback(a) } // compiled with AVX2 on

fn sum_fallback(a: &[f32]) -> f32 { a.iter().sum() }
```
*Pattern from the std::arch documentation. target_feature turns on AVX2 for just this function. In real code its body holds AVX2 intrinsics: a plain f32 iterator sum stays scalar even here, because vectorizing it would reorder float adds (lesson 2).*

Arm has the same problem with SVE versus Neon-only cores; GCC's multiversioning supports `target_clones("sve", "sve2")` on AArch64 (the 64-bit Arm architecture). Portable libraries such as Google Highway wrap all of this: you write the kernel once against their vector types, and they compile it for several targets with runtime dispatch built in.

**Wide vectors can cost clock speed.** On some Intel server cores the frequency a core may run at depends on a power **license**, chosen from the widest, heaviest instructions it ran recently. Travis Downs measured an Intel Xeon W-2104 (Skylake server core, 3.2 GHz, no turbo): after even a single 512-bit `vpor`, wide instructions ran at about a quarter of their normal rate for about 9 microseconds, then the core halted for about 11 microseconds while it dropped from the 3.2 GHz L0 license to the 2.8 GHz L1 license. It went back to 3.2 GHz about 680 microseconds after the last wide instruction (about 650 of them at 2.8 GHz), with another short halt. 256-bit `vpor` caused the throttled start but no frequency change.

**Predict:** On that W-2104, a server spends almost all its time in scalar code but calls a short AVX-512 routine for 1 microsecond once every millisecond. Does the routine pay off?

*Answer:* **Probably not.** Each call starts with throttled wide execution and a halt of about 11 microseconds, then leaves the core at 2.8 GHz for about 650 microseconds of what is mostly scalar work, at a 12.5% lower clock (2.8 against 3.2 GHz), so it takes about 14% longer. Downs found the halts cost under 3% even with transitions packed close together; the lower frequency was the bigger loss. A sustained hot loop that runs 512-bit code for milliseconds amortizes all of this and can win clearly. The lesson is about duty cycle, not about AVX-512 being bad.

This behaviour differs between core generations and vendors: Intel server cores from Ice Lake on drop far less, AMD Zen 4 and Zen 5 have no such license, and most Intel desktop and laptop chips since late 2021 have no AVX-512 at all, so measure on the machine you ship to. The compiler knob is `-mprefer-vector-width=256` (GCC documents it; Clang accepts it), which keeps auto-vectorized code at 256 bits even when AVX-512 is enabled. To see whether the clock dropped, compare two hardware counters over the same run: `cycles` (core clock ticks) and `ref-cycles` (ticks of a reference clock that frequency scaling does not change). Their ratio times the base clock is the average running frequency, so a license drop shows up as a falling ratio even on turbo cores whose lower clock is still above base.

A separate, older cost: Intel recommends `vzeroupper` when moving between AVX and legacy SSE code, to avoid penalties from false dependencies on the upper register bits. Compilers insert it for you: Clang ends `sum_avx2` with `vzeroupper` before `retq`.

A checklist before reaching for intrinsics:

1. **Layout first.** Contiguous struct-of-arrays data lets the compiler and you load full vectors; gathers from scattered structs are slow on every ISA (instruction set architecture).
2. **Ask the compiler.** Check vectorization remarks; add `restrict`, simplify the loop, or allow reassociation where results may change slightly.
3. **Measure the ceiling.** Compare bytes per second with memory bandwidth; a memory-bound loop will not speed up with width.
4. **Then hand-write the hot loop**, with a scalar reference to test against, including lengths that are not multiples of the lane count.

> **tip:** Test SIMD code with n = 0, 1, lanes - 1, lanes, lanes + 1 and a large odd n, and compare against the scalar version. Tail and reduction bugs hide at exactly those sizes.

> **key:** Compile for what you can require, dispatch for what you cannot. -march levels give the compiler AVX2 or AVX-512 everywhere but crash on older CPUs; target_clones, __builtin_cpu_supports or is_x86_feature_detected! pick the best version per machine at run time.

**Quiz:** You ship a desktop app built with `-march=x86-64-v4` because benchmarks on your AVX-512 workstation looked great. Users with AVX2-only laptops report crashes at startup. What is the right fix?
A. Add -O3
B. Build for the baseline or x86-64-v3 and use target_clones or runtime checks for the AVX-512 hot loops
C. Switch to -ffast-math
D. Catch SIGILL and retry

*Answer:* B. Build for the baseline or x86-64-v3 and use target_clones or runtime checks for the AVX-512 hot loops. x86-64-v4 lets the compiler place AVX-512 instructions anywhere, including startup code. Build the bulk for a level every user has, and multiversion only the hot kernels so each CPU picks its best copy.

**Quiz:** In the Rust example, why is `sum_avx2` marked `unsafe`?
A. It dereferences raw pointers
B. AVX2 instructions are memory-unsafe
C. Rust forbids SIMD in safe code
D. Calling it on a CPU without AVX2 would execute unsupported instructions, so the caller must guarantee the feature

*Answer:* D. Calling it on a CPU without AVX2 would execute unsupported instructions, so the caller must guarantee the feature. The std::arch docs explain that #[target_feature] functions can only be correctly called on systems with that feature, so calling them from code built without that feature is unsafe (since Rust 1.86 the function itself may be declared safe, but such calls still need `unsafe`); the is_x86_feature_detected! check is what makes the call sound.

**Quiz:** A loop over an array of 64-byte structs reads one float field per struct. AVX2 intrinsics give almost no speedup. What is the most effective first change?
A. Use AVX-512 instead
B. Store that field in its own contiguous array (struct-of-arrays) so one load brings 8 useful floats
C. Add more accumulators
D. Use target_clones

*Answer:* B. Store that field in its own contiguous array (struct-of-arrays) so one load brings 8 useful floats. With array-of-structs, each useful float sits 64 bytes from the next, so a vector needs a gather or 8 separate loads and wastes most of each cache line. A separate float array gives contiguous vector loads and 16 floats per 64-byte cache line (x86; Apple M-series cores use 128-byte lines).

## Sources

- [Stephens et al., The ARM Scalable Vector Extension (2017)](https://arxiv.org/abs/1803.06185)
- [Arm C Language Extensions (Neon and SVE intrinsics)](https://arm-software.github.io/acle/main/acle.html)
- [LLVM: Auto-Vectorization in LLVM](https://llvm.org/docs/Vectorizers.html)
- [Rust std::arch (intrinsics and runtime feature detection)](https://doc.rust-lang.org/std/arch/index.html)
- [GCC manual: Function Multiversioning](https://gcc.gnu.org/onlinedocs/gcc/Function-Multiversioning.html)
- [GCC manual: x86 Built-in Functions (__builtin_cpu_supports)](https://gcc.gnu.org/onlinedocs/gcc/x86-Built-in-Functions.html)
- [GCC manual: x86 Options (x86-64-v3, x86-64-v4)](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)
- [Clang avx512fintrin.h (masked AVX-512 intrinsics source)](https://github.com/llvm/llvm-project/blob/main/clang/lib/Headers/avx512fintrin.h)
- [Langdale and Lemire, Parsing Gigabytes of JSON per Second (simdjson)](https://arxiv.org/abs/1902.08318)
- [Google Highway: portable SIMD with runtime dispatch](https://github.com/google/highway)
- [Intel SDM via felixcloutier.com: PSHUFB](https://www.felixcloutier.com/x86/pshufb)
- [Intel SDM via felixcloutier.com: VPERMD/VPERMW](https://www.felixcloutier.com/x86/vpermd:vpermw)
- [Intel SDM via felixcloutier.com: VPCOMPRESSD](https://www.felixcloutier.com/x86/vpcompressd)
- [Intel SDM via felixcloutier.com: VMASKMOV (no faults on masked-off elements)](https://www.felixcloutier.com/x86/vmaskmov)
- [Intel SDM via felixcloutier.com: VPCONFLICTD/Q](https://www.felixcloutier.com/x86/vpconflictd:vpconflictq)
- [Intel SDM via felixcloutier.com: VZEROUPPER](https://www.felixcloutier.com/x86/vzeroupper)
- [Intel SDM Vol. 1, 15.6.1 opmask predication and fault suppression (page mirror)](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol1/o_7281d5ea06a5b67a-373.html)
- [Muła, Kurz and Lemire, Faster Population Counts Using AVX2 Instructions](https://arxiv.org/abs/1611.07612)
- [Arm Neon intrinsics reference (ACLE Advanced SIMD)](https://arm-software.github.io/acle/neon_intrinsics/advsimd.html)
- [Arm A64 ISA: TBL (rendering of Arm's XML)](https://www.scs.stanford.edu/~zyedidia/arm64/tbl_advsimd.html)
- [uops.info: VPERMD ymm latency and throughput](https://uops.info/html-instr/VPERMD_YMM_YMM_YMM.html)
- [uops.info: VADDPS ymm latency and throughput](https://uops.info/html-instr/VADDPS_YMM_YMM_YMM.html)
- [glibc strlen-avx2.S (page-cross check, vpmovmskb, tzcnt)](https://github.com/bminor/glibc/blob/master/sysdeps/x86_64/multiarch/strlen-avx2.S)
- [Travis Downs, Gathering Intel on Intel AVX-512 Transitions](https://travisdowns.github.io/blog/2020/01/17/avxfreq1.html)
