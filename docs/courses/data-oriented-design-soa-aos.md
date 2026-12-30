# Data-oriented design: struct-of-arrays vs array-of-structs

Lay data out around how hot loops read it. Count and measure cache-line traffic for AoS, SoA and blocked SoA, see why SIMD needs contiguous fields, and refer to packed records with indices and generational handles.

Performance · Core · 7 lessons · about 86 minutes · https://devdump.katkode.com/courses/data-oriented-design-soa-aos

Why it matters: SoA vs AoS is a choice about cache-line utilization.

Prerequisites: [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md)

## What you will learn

- Explain why a loop that reads one field of an array of structs wastes most of each cache line
- Compute cache-line traffic for AoS vs SoA from record size, bytes read and bytes written
- Explain why SIMD loops need contiguous fields and how blocked SoA (AoSoA) provides them
- Measure AoS vs SoA, check a compiler's vectorization report and spot the power-of-two array trap
- Choose AoS, SoA, AoSoA or a hot/cold split from a workload's access pattern
- Describe how ECS chunks and columnar formats apply SoA in real systems
- Build generational handles that detect stale references, and shrink records with indices and out-of-band data

## Lesson 1: Why a loop over objects wastes most of each cache line

Picture a particle system with a million particles. The natural object-oriented design is one `struct Particle` holding everything about a particle, and one big array of them. Here a particle has eight 4-byte fields (position x, y, z, velocity vx, vy, vz, mass and an id), so each record is 8 x 4 = 32 bytes. That layout is called **array of structs (AoS)**: each record's fields sit next to each other, and records follow one after another.

The loop in the code below is a **hot loop**: it runs over every particle every frame, so it is where the program spends most of its time, and its memory access pattern is the one worth designing for.

```
struct Particle {          // 8 floats/ints = 32 bytes
    float x, y, z;         // position
    float vx, vy, vz;      // velocity
    float mass;
    uint32_t id;
};
struct Particle ps[1000000];   // AoS: 32 MB in one array

int below_ground = 0;
for (int i = 0; i < 1000000; i++)
    if (ps[i].y < 0.0f) below_ground++;   // reads only y
```
*AoS: one array of whole records. The hot loop reads 4 of every 32 bytes.*

The prerequisites already showed the core effect. The pointers-layout-alignment course's lesson on layout for the cache timed a loop that reads 4 bytes of a 64-byte particle: it moves 64 MB to use 4 MB, because the CPU fetches whole cache lines (64 bytes on mainstream x86; some ARM chips use 128). With this 32-byte particle a line holds two records, so the read-only-`y` loop uses 8 of every 64 bytes it pulls in. This course starts from that observation and builds the method around it.

The alternative layout is **struct of arrays (SoA)**: one array per field, so all the `x` values are contiguous, then all the `y` values, and so on. Element `i` is no longer one object in memory; it is the `i`-th slot of every array.

**Data-oriented design** is the broader idea behind this choice. Richard Fabian, in his book *Data-Oriented Design*, defines it as designing software by developing transformations for well-formed data, where *well-formed* is guided by the target hardware and by the transforms that will run over the data. You choose the layout from how the hot loops access the data, not from how you would describe the objects. Mike Acton's CppCon 2014 keynote, [Data-Oriented Design and C++](https://www.youtube.com/watch?v=rX0ItVEVjHc), is a widely watched introduction to the same idea.

```
struct Particles {         // SoA: one array per field
    float *x, *y, *z;
    float *vx, *vy, *vz;
    float *mass;
    uint32_t *id;
    size_t n;
};

for (size_t i = 0; i < p.n; i++)
    if (p.y[i] < 0.0f) below_ground++;   // streams one 4 MB array
```
*SoA: the same loop now walks one dense 4-byte-stride array.*

**Predict:** SoA cuts the read-only-`y` loop's traffic by 8x. A physics step instead reads position and velocity, 6 of the 8 fields. How much does SoA save for that loop?

*Answer:* **Only 1.33x.** The loop needs 24 of every 32 bytes, so AoS moves 32 MB and SoA moves the six arrays, 24 MB: 500 k lines versus 375 k. The fewer bytes a loop skips, the less SoA can save. The figure below shows all three cases.

**Animation: Cache lines read for one pass over 1,000,000 particles**
1. Loop reads only y. AoS streams all 32 MB: 500 k lines. SoA streams the 4 MB y array: 62.5 k lines, 8 times fewer.
2. Loop updates position from velocity (reads x, y, z, vx, vy, vz: 24 of 32 bytes). SoA reads 6 arrays, 375 k lines. The gain shrinks to 1.33x.
3. Loop touches all 8 fields. Both layouts move the same 32 MB, 500 k lines. SoA has nothing left to skip.

> **warn:** SoA is not automatically faster. Its advantage is exactly the fraction of each record that a loop does *not* touch, and it shows only when memory is the bottleneck: if the data already fits in cache, or the loop does a lot of arithmetic per element, the difference can disappear. A loop that uses every field gains nothing from the layout change, and some access patterns get worse (lesson 2).

> **key:** Memory moves in cache lines. Lay out data so that the bytes a hot loop needs are packed together, and the bytes it skips live somewhere else.

**Quiz:** A loop over 1,000,000 AoS particles (32 bytes each) reads only `mass`. You move `mass` into its own float array. Roughly how many cache lines does the pass read now, assuming 64-byte lines?
A. 62,500, because each line now holds 16 masses instead of 2
B. 500,000, because the number of particles did not change
C. 250,000, because each line now holds twice as many masses
D. 1,000,000, because each mass is a separate access

*Answer:* A. 62,500, because each line now holds 16 masses instead of 2. The mass array is 4 MB. 4,000,000 bytes / 64 bytes per line = 62,500 lines. In AoS each line carried 2 masses, so the pass cost 500,000 lines. Lines are the unit of traffic, not elements.

**Quiz:** Which loop gains the least from converting this Particle array from AoS to SoA?
A. A collision broad phase (the cheap first pass that finds which particles might touch) that reads only x and z
B. A save-to-disk routine that writes every field of every particle
C. A renderer that reads only position (x, y, z)
D. A query counting particles with mass above a threshold

*Answer:* B. A save-to-disk routine that writes every field of every particle. Writing every field touches all 32 bytes of each record, so AoS already uses every byte of each line. The other loops touch 4 to 12 bytes of 32 and get 2.7x to 8x less traffic with SoA.

## Lesson 2: Counting cache lines: the traffic model and the padding bonus

Lesson 1 suggests a simple model you can do in your head. Assume a loop makes one sequential pass over $N$ records, the hardware moves whole lines of $L$ bytes, and arrays are packed with no gaps. Let $S$ be the record size and let $s_f$ be the size of field $f$.

$$
\text{lines}_{\text{AoS}} = \frac{N\,S}{L} \qquad \text{lines}_{\text{SoA}} = \frac{N}{L}\sum_{f\,\in\,\text{touched}} s_f
$$
*AoS pays for the whole record. SoA pays only for the fields the loop touches.*

Both formulas come from one step: lines moved equals bytes moved divided by $L$ bytes per line. AoS moves every record whole, so $N$ times $S$ bytes; SoA moves only the touched fields, so $N$ times the sum of their sizes. Write $k = \sum s_f$ for the bytes the loop actually touches per record. Dividing the first count by the second, $N$ and $L$ cancel, so the ratio of traffic is $S/k$. For the particle with $S = 32$ and a loop that reads only `y` ($k = 4$), that is $32/4 = 8$. Play with the record size and touched bytes below.

**Animation: Lines read per 1,000 records (64-byte lines)**
1. Reading 4 bytes per record: SoA stays flat at 62.5 lines per 1,000 records while AoS grows with the record size. At S = 32 it is 500, 8 times more.
2. Reading 24 bytes (position and velocity): SoA rises to 375. The gap at S = 32 is now only 500 vs 375.
3. Reading 12 bytes (position only): SoA needs 187.5 lines vs 500. Simplified: it ignores writes, prefetching and alignment, and assumes the SoA streams do not collide in the cache. Lesson 4 tests all of that against a clock.

SoA has a second, quieter benefit: it removes **padding**. Recall from the pointers-layout-alignment course that a struct's size is rounded up to a multiple of its largest alignment, so a struct holding an 8-byte integer and a 1-byte flag has 9 bytes of data and 7 bytes of tail padding, 16 in all. Stored as two separate arrays, neither field needs filler. The Zig programming language's standard library has `MultiArrayList`, a SoA container (in Zig, `u64` is an unsigned 64-bit integer and `u8` a single byte), and its doc comment names this directly: storing each field in its own list "allows for memory savings if the struct or union has padding".

**Animation: struct { a: u64, b: u8 } per element, in bytes**
1. AoS: 8 bytes of a, 1 byte of b, then 7 bytes of tail padding so the next element's a starts on an 8-byte boundary. 16 bytes per element.
2. SoA: the a array is a dense run of 8-byte values and the b array is a dense run of bytes. Each element costs 8 + 1 = 9 bytes.
3. 9 instead of 16 bytes saves 7 of every 16 bytes, 43.75% less memory, before any question of which fields a loop touches. A loop that reads only b now streams 1 byte per element instead of 16.

Now the flip side. Suppose you look up **one** particle by index and use every field, as a physics query or a network snapshot of a single object would. In AoS the 32-byte record sits in one line (two at most if it straddles a boundary). In SoA the same record is scattered over 8 arrays, so you touch 8 different lines, each mostly full of other particles' data.

**Predict:** A hash map returns particle indices in random order, and the code reads all 8 fields of each one. How many cache lines per lookup for AoS and for SoA?

*Answer:* **AoS: 1 line** (the 32-byte record fits in one 64-byte line if records are aligned). **SoA: 8 lines**, one in each field array. Random whole-record access is the case where AoS wins, and the model above predicts it: with random access, each touched field costs a full line instead of $s_f$ bytes.

> **warn:** SoA has real costs beyond random access. Adding or removing an element writes to every field array, the code needs one pointer or slice (a pointer plus a length) per field, and an element can no longer be passed around as one object. The performance guide of ISPC, an Intel compiler for SIMD code (one instruction working on several values at once; lesson 3 covers both), calls hand-written SoA access syntax "messy", which is why tools like ISPC's `soa<8>` type and Zig's `MultiArrayList` exist.

> **key:** Traffic ratio for a streaming loop is $S/k$: record size over bytes touched. For random access to whole records, the ratio flips against SoA by up to the number of fields.

**Quiz:** A 64-byte AoS record has 16 four-byte fields. A loop streams 10 million records and reads 2 fields. What does the model predict for AoS vs SoA traffic?
A. Equal: both read 10 million records
B. AoS reads 640 MB, SoA reads 80 MB, an 8x difference
C. AoS reads 640 MB, SoA reads 320 MB, a 2x difference
D. SoA reads more because it opens 2 separate streams

*Answer:* B. AoS reads 640 MB, SoA reads 80 MB, an 8x difference. AoS: 10,000,000 x 64 bytes = 640 MB. SoA: 10,000,000 x 8 bytes (two 4-byte fields) = 80 MB. The ratio is $S/k = 64/8 = 8$. Two streams is no problem for a sequential scan; the touched bytes are all useful.

**Quiz:** Which workload is the best fit for keeping AoS?
A. Summing one numeric field over every row
B. Finding all records whose flag byte is set
C. Fetching a random record by id and returning all of its fields
D. Running the same arithmetic on x, y and z of every point with SIMD

*Answer:* C. Fetching a random record by id and returning all of its fields. Random access to whole records uses every byte of the one line AoS brings in, while SoA would touch one line per field. The other three stream a few fields over many records, which is exactly where SoA (or blocked SoA for SIMD) wins.

## Lesson 3: SIMD lanes: contiguous loads, gathers, and blocked SoA

Cache lines are half the story. The other half is **SIMD** (single instruction, multiple data): one instruction operates on a whole **vector register**, a wide CPU register that holds several values side by side. Each slot of the register is called a **lane**. AVX (Advanced Vector Extensions) is the x86 instruction set extension that widened these registers to 256 bits. A float is 32 bits, so a 256-bit AVX register holds 256 divided by 32 = 8 floats, and one add can update 8 particles at once, but only if the 8 inputs can be loaded into the register cheaply.

The cheapest way is a **contiguous vector load**: 8 adjacent floats, one instruction. If the 8 values are scattered, the CPU needs a **gather**, which loads each lane from its own address. The ISPC performance guide (ISPC, the Intel Implicit SPMD Program Compiler, is Intel's compiler that runs many copies of one function, called program instances, across the SIMD lanes of a CPU) states the rule plainly: memory access is best when program instances access a contiguous region, because then "efficient vector load and store instructions can often be used rather than gathers and scatters" (a scatter is the store version of a gather: each lane is written to its own address). It adds that not all CPUs have a gather instruction, in which case the compiler issues one scalar load per lane; x86 has had gather instructions since AVX2, but they are often little faster than separate loads (and Intel's 2023 microcode fix for the Downfall vulnerability slowed them on many chips), Arm's Neon has none, and the newer SVE extension does.

**Animation: 8 points {float x, y, z;}: 96 bytes, 4 bytes per cell**
1. The same 96 bytes in two layouts. Cell 16 starts at byte 64, the second cache line if the array starts on a line boundary.
2. AoS: the eight x values sit at byte offsets 0, 12, 24, ..., 84, a stride of 12 bytes spread over 88 bytes and 2 cache lines. No single load fills a register: it needs a gather or extra shuffles.
3. Blocked SoA: x0 to x7 are adjacent, bytes 0 to 31. One 32-byte vector load fills all 8 lanes.
4. The y values are the next 32 bytes and the z values the 32 after that. Three loads bring in x, y and z for 8 points.

The lower row is not plain SoA. It is **AoSoA** (array of structs of arrays, also called blocked SoA): records are grouped into blocks of 8, and *inside* a block each field is a short array. ISPC builds this into its type system. Writing `soa<8> Point pts[...]` gives the layout `struct { float x[8], y[8], z[8]; }` per block, while the code keeps AoS syntax: `pts[i].x`. In words: each block of 8 points stores the 8 values of x, then the 8 values of y, then the 8 values of z.

Why block at all instead of one long array per field? A block keeps all fields of a record within one 96-byte block (3 field runs of 8 floats, 3 times 32 bytes), so fetching one whole point touches 2 lines at most instead of one line in each of 3 far-apart arrays. It also needs only one base pointer. Vector loads still work because each field run (8 floats, 32 bytes) is exactly one AVX register.

To find a field of element $i$ in this layout, first find its block: $i$ divided by 8, rounded down. The lane inside the block is the remainder of that division. Then count bytes: skip whole 96-byte blocks, then whole 32-byte field runs (0 for x, 1 for y, 2 for z), then 4-byte floats. So the byte offset is block times 96 + field times 32 + lane times 4.

**Animation: Where does pts[i].x live in soa<8> Point?**
1. Constants for the soa<8> Point layout: 8 records per block, 32 bytes per field run, 96 bytes per block.
2. Element 10 is in block 1 (10 divided by 8 is 1, rounded down), lane 2 (the remainder). This matches the ISPC guide: pts[10].x is the third x value of the second block.
3. x of element 10: 1 x 96 + 0 x 32 + 2 x 4 = 104. y adds one field run (136), z adds two (168).
4. Element 13: block 1, lane 5, x at 96 + 20 = 116. Elements 8 to 15 share block 1, so lanes 0 to 7 of one vector load are exactly elements 8 to 15.

> **tip:** The ISPC user guide spells out the cost: in `soa<8> Point`, `pts[1].x` and `pts[1].y` are separated by 7 float values. A single element is no longer contiguous. AoSoA trades a little whole-record locality for vector-friendly loads.

> **warn:** Vectorizing the instructions does not fix the layout. Vectorizing means rewriting a scalar loop, which handles one element per instruction, into SIMD instructions that handle several at once, and compilers do it automatically. In AoS the x values are still 12 bytes apart, so no single load fills a register: it takes a gather, one load per lane, or wide loads plus shuffles (clang on arm64 uses `ld3`). Every unused byte in each line is still paid for, and GPUs follow the same rule under the name memory coalescing: when the 32 threads of a warp read 32 adjacent floats, the loads merge into a few wide memory transactions, while reading one field from 32 adjacent structs needs several times more.

**Quiz:** In ISPC, eight program instances each read `pts[programIndex].x` from an AoS array of `Point {float x, y, z;}`. What does the ISPC guide say is needed to load the eight x values?
A. A gather (or one scalar load per lane on CPUs without gather), because the x values are 12 bytes apart
B. One aligned 32-byte vector load
C. Nothing special: the cache line already holds all eight x values
D. Convert the array to SoA automatically at compile time

*Answer:* A. A gather (or one scalar load per lane on CPUs without gather), because the x values are 12 bytes apart. The x values sit at offsets 0, 12, ..., 84, not adjacent, so a single contiguous load cannot fill the register. The guide says such an access "accesses non-sequential memory locations", so a gather is required. They also span 2 cache lines, not 1. (A C compiler can sometimes use wide loads plus shuffles for a small fixed stride, but no single contiguous load works either way.)

**Quiz:** In `soa<8> Point pts[...]` (float x, y, z), what is the byte offset of `pts[17].z` from the start of the array?
A. 68
B. 204
C. 260
D. 212

*Answer:* C. 260. Block 2 (17 divided by 8 is 2, rounded down), lane 1 (the remainder). Each block is 96 bytes and z is the third 32-byte run. Offset = 2 x 96 + 2 x 32 + 1 x 4 = 260. 212 is the AoS answer (17 x 12 + 8), 204 is where record 17 starts in AoS, and 68 is plain SoA (17 x 4).

## Lesson 4: Measure it: AoS vs SoA timed, and the power-of-two trap

Every number so far came from a model: count the bytes a loop touches, divide by the line size. A model is a prediction, so test it. The tiny version of the test: the model says the read-only-`y` loop moves 8 times less memory in SoA, so it should run about 8 times faster when memory is the bottleneck. Does the clock agree?

The lab is one C file with the 32-byte `Particle` from lesson 1 in three layouts: AoS, SoA (one array per field) and AoSoA with blocks of 8 (the `soa<8>` shape from lesson 3). It uses 16,000,000 particles, so the AoS array is 512 MB and no layout fits in any cache, and it times four loops.

```
typedef struct { float x, y, z, vx, vy, vz, mass; uint32_t id; } P;  // 32 B
P *a;                         // AoS: a[i].y
float *x, *y, *z, *vx, *vy, *vz, *mass; uint32_t *id;   // SoA: y[i]

// 1. read y only
for (long i = 0; i < N; i++) cnt += a[i].y < 0;
// 2. update position from velocity (reads 6 fields, writes 3)
for (long i = 0; i < N; i++) {
    a[i].x += a[i].vx * dt; a[i].y += a[i].vy * dt; a[i].z += a[i].vz * dt; }
// 3. touch all 8 fields (scale the floats, flip a bit of id)
for (long i = 0; i < N; i++) { a[i].x *= k; /* ...all 8 fields... */ a[i].id ^= 1; }
// 4. read all fields of 1,000,000 records at random indices
for (int r = 0; r < R; r++) { P *p = &a[idx[r]]; t += p->x + p->y /* + ... */; }

// Each loop also exists for SoA (y[i], x[i] += vx[i] * dt, ...) and AoSoA.
// Timing: best of 5 repetitions per loop; results go to a volatile sink
// so the optimizer cannot delete the loops. Built with clang -O2.
```
*Abridged: allocation, initialization, timing and the SoA and AoSoA copies of each loop are omitted. N = 16,000,000 and R = 1,000,000.*

**Predict:** Use the traffic model ($S/k$ for streaming loops, 1 line versus 8 lines for a random whole record) to predict the ratio AoS time / SoA time for each loop: read y, update position, touch all fields, random records.

*Answer:* **About 8, 1.33, 1 and 0.125.** Read y: $32/4 = 8$. Position update: it reads 24 of 32 bytes, so $32/24 = 1.33$. All fields: $32/32 = 1$. Random records: AoS needs 1 line per record and SoA needs 8 (one per field array), so SoA should be 8 times slower, a ratio of $1/8$. The next figure puts these next to the clock.

**Animation: AoS time / SoA time: model versus measured**
1. The model's ratios. Above 1 means SoA is faster; below 1 means AoS is faster.
2. Measured on an arm64 processor with 128-byte lines, best of 5 repetitions, 3 runs: 6.9 to 7.0, 2.1 to 2.2, 1.02 to 1.03 and 0.21 in every run. The direction matches the model in all four loops.

Two loops land close to the model and two do not, and both misses teach something.

- **Update position: 2.2x, not 1.33x.** The model counts reads only. The loop writes x, y and z, and a written line is **dirty** (recall the cache-hierarchy lesson on writes): it must be written back to memory before its slot is reused. In AoS every line is dirty, so the pass reads 512 MB and writes back 512 MB. SoA reads 6 arrays (384 MB) and writes back only the 3 position arrays (192 MB). Counting both directions predicts $1024/576 = 1.78$, closer to what the clock says.
- **Random records: 4.7x slower, not 8x.** The 8 loads of one SoA record do not depend on each other, so the CPU can have several of those misses in flight at once. They still cost far more than AoS's single line.

$$
\text{lines} = \frac{N}{L}\Big(\sum_{f\,\in\,\text{read}} s_f + \sum_{f\,\in\,\text{written}} s_f\Big)\quad\text{(SoA)}, \qquad \frac{2\,N\,S}{L}\quad\text{(AoS, read and write back)}
$$
*The traffic model with write-backs. Every dirty line crosses the memory bus twice: once in, once out. Simplified: it assumes the stores need the line first (write-allocate).*

AoSoA was 1.35x faster than AoS on the position update and 1.55x faster on the all-field loop, but 2.2x *slower* on the read-only-`y` loop. The processor measured has a 128-byte line (`sysctl hw.cachelinesize`), so one 32-byte run of `y` values per 256-byte block means touching every other line: the model says AoSoA should move half of AoS's lines, not an eighth, and so should be faster; with 64-byte lines the same run would touch 1 line in 4, so the AoSoA result here is specific to the processor measured. A probe that loads 32 bytes every S bytes of a 512 MB buffer took 0.67 ns per load at S = 64 but 5.6 to 6.2 ns per load at every S from 128 to 1024. Even S = 128, which still touches every line, cost about 4 times more per line than S = 64: what hurt was the gap between loads, not only the number of lines. 2 million block loads at that rate is the 12 ms the AoSoA loop took. The cause was not determined, since no counters were run; hardware prefetchers detect streams from the access pattern, and the model assumes a dense stream that a strided pass may not get.

Next, check what the compiler did with each loop. Clang reports vectorization decisions with `-Rpass=loop-vectorize` (and failures with `-Rpass-missed=loop-vectorize`), GCC with `-fopt-info-vec` (and `-fopt-info-vec-missed`), and Compiler Explorer (godbolt.org) shows the assembly side by side. For the read-only-`y` loop, Apple clang 21 on arm64 says *vectorized* for **both** layouts. The assembly tells them apart. SoA loads 32 contiguous bytes per `ldp q` instruction. AoS fills each 4-lane register with one scalar load and three `ld1` lane loads, 32 bytes apart, because Arm's Neon vector instructions have no gather: this is the one-scalar-load-per-lane case from the ISPC guide in lesson 3.

```
$ clang -O2 -c vec.c -Rpass=loop-vectorize
vec.c:7:5: remark: vectorized loop (vectorization width: 4, interleaved count: 4)
vec.c:12:5: remark: vectorized loop (vectorization width: 4, interleaved count: 4)

; count_aos inner loop (excerpt): one load per lane
    ldur  s17, [x8, #-256]
    ld1.s { v17 }[1], [x12]
    ld1.s { v17 }[2], [x13]
    ld1.s { v17 }[3], [x14]

; count_soa inner loop: two 16-byte vector loads per instruction
    ldp   q17, q18, [x8, #-32]
    fcmlt.4s v17, v17, #0.0
```
*Real output for two 3-line functions, `count_aos` (line 7) and `count_soa` (line 12). The same remark hides very different loads.*

> **warn:** A "vectorized" remark is not proof that the layout suits SIMD. Read the loads in the assembly: contiguous vector loads mean the layout works; lane-by-lane inserts or gathers mean the data is still scattered, and every unused byte of each line is still paid for.

On Linux, `perf stat` would turn the line counts into counted events, for example `perf stat -r 5 -e cycles,instructions,L1-dcache-load-misses,LLC-load-misses ./layouts` (`-r` repeats the run and prints the mean and spread; `perf list` shows which event names your CPU supports). That was **not run** for these measurements: they were taken on macOS, where `perf` does not exist. For later, the hardware-performance-counters course (not a prerequisite) explains what those events count and where they mislead, and the microbenchmarking-pitfalls course covers warm-up, repetitions and the dead-code trap that the `volatile` sink above guards against.

The model has a second hidden assumption: that the SoA streams do not get in each other's way. Recall from the cache-hierarchy course's lesson on sets and ways that a line can live only in its set, and addresses a large power of two apart map to the same set. Algorithmica's *Algorithms for Modern Hardware* chapter on AoS and SoA hits exactly this: its SoA version "performs much worse", and the author writes that this "isn't about D" (the number of fields) but about the length of each field array "being a large power of two", which "causes a pretty complicated cache associativity effect". Give D field arrays the same power-of-two length in one block, and element i of every array sits a power of two apart from the others.

```
// D float arrays carved from one block. Array j starts at j * (n*4 + pad) bytes.
for (int j = 0; j < D; j++) f[j] = (float *)(blk + j * (n * 4 + pad));

// Read element i of every array, write one result (D is a compile-time constant)
for (size_t i = 0; i < n; i++) {
    float s = 0;
    for (int j = 0; j < D; j++) s += f[j][i];
    out[i] = s;
}
// n = 2^22 floats: each array is 16 MiB, so with pad = 0 the arrays
// start exactly 2^24 bytes apart. Compare pad = 128 (one 128-byte line),
// pad = 4096, and a length that is not a power of two (n = 4,000,000).
```
*The power-of-two probe, abridged. Best of 5 repetitions per setting; the clang loop vectorizer reported the i loop vectorized.*

**Animation: ns per element when reading element i of D arrays**
1. D = 8 arrays, medians of 3 to 4 runs: 0.58, 0.47, 0.32 and 0.33 ns per element. Equal power-of-two spacing costs 1.5x to 2.1x against a 4 KiB pad.
2. D = 16 arrays: 1.97, 1.49, 0.73 and 0.65 ns (medians; runs varied by up to a third). Equal power-of-two spacing is 2.3x to 2.8x slower than a 4 KiB pad, and a 128-byte pad recovers only part of it.

The same bytes, the same instructions, the same line count, and a 2x to 3x difference from where the arrays start. Keeping the length off a power of two (4,000,000 elements) removed the penalty without any padding. In these runs a one-line pad was not enough and a 4 KiB pad was, which suggests the conflict lives somewhere other than L1, such as a physically indexed L2 or L3 (the cache-hierarchy lesson on virtual indexing explains why padding acts less predictably there); which level it is was not determined (no counters were run). Algorithmica also found the effect depends on page size, because, by the chapter's account, the L3 shared between cores is indexed by physical address.

One practical case: Zig's `MultiArrayList` carves all fields from one allocation and starts each field array `field_size * capacity` bytes after the previous one. Its growth rule (about 1.5x plus a constant) rarely produces a power of two, but if you set the capacity to exactly $2^{22}$ elements with `setCapacity`, the field arrays sit power-of-two distances apart.

> **key:** Treat the traffic model as a hypothesis. It predicts the direction well for dense streams; writes, strided passes and arrays a large power of two apart move the real number, and only a measurement shows by how much.

**Quiz:** A loop reads element i of 12 SoA float arrays, each holding 2^22 floats and allocated back to back in one block. The L1d is 32 KiB, 8-way, with 64-byte lines (64 sets). What goes wrong, and what is the simplest fix?
A. Capacity misses because 12 x 16 MiB exceeds L1; nothing helps except smaller arrays
B. Nothing: SoA streams are always independent
C. The loop cannot vectorize because there are 12 arrays; merge them into one AoS struct
D. The 12 arrays are 16 MiB apart, so element i of each maps to the same set, but a set holds only 8 lines; pad each array's start by one or more lines

*Answer:* D. The 12 arrays are 16 MiB apart, so element i of each maps to the same set, but a set holds only 8 lines; pad each array's start by one or more lines. 16 MiB is a multiple of 4 KiB, the span that repeats the same set in this cache, so the 12 lines needed at each step compete for one 8-way set and keep evicting each other: conflict misses. Offsetting each array by a line or more puts the lines in different sets. Streaming large arrays always misses on new lines; the trap is the extra re-fetching on top of that. In the lesson's measurements a one-line pad helped only partly, so check with a timer.

**Quiz:** Clang prints "vectorized loop (vectorization width: 4)" for `cnt += a[i].y < 0` over an array of 32-byte structs. A teammate concludes the AoS layout is fine for SIMD. What is the best reply?
A. Check the assembly: the lanes may be filled by separate scalar loads 32 bytes apart, and the loop still drags whole records through the cache
B. Agree: once a loop is vectorized, the layout no longer matters
C. Disagree: AoS loops can never be vectorized
D. Rebuild with -O0 to see the real loads

*Answer:* A. Check the assembly: the lanes may be filled by separate scalar loads 32 bytes apart, and the loop still drags whole records through the cache. On arm64 that exact remark came with one scalar load and three `ld1` lane loads per register, while the SoA version used contiguous `ldp q` loads. Measured, the SoA loop was about 7x faster. Vectorizing the arithmetic does not pack the data, and -O0 would not vectorize at all.

## Lesson 5: Worked example: binary search over animation keyframes

Fabian's book gives a concrete case. In animation, a **keyframe** is a stored value of something animated (say, a joint's rotation) at one moment, and a **track** is the time-sorted list of keyframes for that value; to draw a frame, the engine finds the keyframe at or before the current time and blends toward the next one. A track stores keyframes, each a 4-byte time plus 12 bytes of value data: 16 bytes per keyframe. To sample the animation at time $t$, you binary search the times for the last key at or before $t$ (playback runtimes often keep a cursor at the last key and step forward instead, because time only moves forward; the search is the case worth counting). Only the times matter during the search; the value is read once at the end.

With AoS, the search reads 16-byte records, so each 64-byte line holds 4 times and 48 bytes of values the search ignores. With SoA, the times live in their own array (16 per line) and the values in another. Take a track of 128 keys whose key $i$ has time $i$, and search for $t = 77$. Each step of the search reads one key's time; call that read a **probe**.

```
def search(n, t):              # last key with time <= t (times[i] = i)
    lo, hi = 0, n
    probes = []
    while hi - lo > 1:
        mid = (lo + hi) // 2
        probes.append(mid)
        if mid <= t: lo = mid
        else: hi = mid
    return lo, probes

key, probes = search(128, 77)       # probes: 64 96 80 72 76 78 77
aos_lines  = {p * 16 // 64 for p in probes}   # 16-byte records
soa_lines  = {p * 4 // 64 for p in probes}    # 4-byte times
print(len(aos_lines), len(soa_lines))         # 5 3
```
*The script behind every number in this lesson: 7 probes, 5 distinct AoS lines, 3 distinct SoA lines.*

**Predict:** The search makes 7 probes. How many distinct cache lines does each layout touch? (AoS: 4 keys per line. SoA times: 16 keys per line.)

*Answer:* **AoS 5 lines, SoA 3 lines** (plus 1 line of the values array to read the result, so 4). The early probes jump far apart and miss in both layouts. The difference appears once the range shrinks: SoA lands in a line it already has after 3 probes, AoS only after 5.

**Animation: Cache lines touched while searching for t = 77**
1. Each cell is one 64-byte line. Rows 1 to 4: the 32 lines of the AoS array (4 keys each). Row 5: the 8 lines of the SoA times array (16 times each). A number marks the probe that first touched the line.
2. Probe 1 reads key 64. AoS: key 64 lives at byte 1024, cache line 16. SoA: time 64 is at byte 256, line 4 of the times array. Both are new misses.
3. Probe 2 reads key 96. AoS line 24 and SoA line 6: two more new lines each.
4. Probe 3 reads key 80. AoS line 20, SoA line 5. Still a miss on both sides.
5. Probe 4 reads key 72. AoS needs line 18 (a 4th line). SoA line 4 already holds times 64 to 79, so this probe is free.
6. Probe 5 reads key 76. AoS line 19 is new (5th line). SoA: still line 4.
7. Probe 6 reads key 78, also in AoS line 19 (keys 76 to 79). Once the range shrinks below 4 keys, AoS stops missing too.
8. Probe 7 reads key 77 and the search ends on key 77. Totals: AoS touched 5 lines, SoA touched 3 lines of times, then needs 1 more line (bytes 924 to 935 of the values array) to read the value.

One search is a small sample, so the script runs every target from 0 to 127. AoS touches 5 to 6 lines, 5.03 on average. SoA touches 3.13 lines of times on average, plus 1.13 lines of values (16 of the 128 values, 12 bytes each, straddle a line boundary): 4.25 in total. That is a 16% saving per search, not 4x.

**Animation: Per search vs whole track, 128 keys**
1. Average lines touched per search over all 128 targets: 5.03 for AoS vs 4.25 for SoA (times plus the value line). A modest gain.
2. Lines the search can ever touch: the whole AoS array is 32 lines (2 KiB, 2,048 bytes); the SoA times array is 8 lines (512 bytes). Many searches over one track keep all 8 hot in L1.

The second scene is the real win. A game samples many tracks every frame. The searched data in SoA is a quarter of the size, so it stays resident in the cache across lookups, and the cache space it frees holds other tracks. Fabian makes the same point: for a 128-key stream the times take up 8 cache lines in total. (Fabian's counts per search, "up to 5" AoS steps and "at most three" SoA lines, differ slightly from ours because the exact search loop differs; the shape of the result is the same.)

> **key:** Measure what the hot path *reads repeatedly*. Splitting the search key from its payload shrinks the working set the loop revisits, which often matters more than the miss count of a single call.

**Quiz:** You double the track to 256 keys but keep the same layouts. How large is the SoA times array, in 64-byte lines?
A. 8 lines
B. 32 lines
C. 64 lines
D. 16 lines

*Answer:* D. 16 lines. 256 time values at 4 bytes each = 1,024 bytes = 16 lines. The AoS array would be 256 x 16 = 4,096 bytes = 64 lines, still 4 times larger, because each record is 4 times the size of a time.

**Quiz:** A teammate measures one cold lookup and finds SoA touches only 16% fewer lines, so they conclude the split is pointless. What is the strongest reply?
A. The measurement must be wrong; SoA is always 4x faster here
B. Per-lookup misses are similar, but the searched data is 4x smaller, so across many lookups it stays cached and the gap widens
C. SoA only helps with SIMD, and binary search is not vectorized
D. They should switch to a linked list of keyframes

*Answer:* B. Per-lookup misses are similar, but the searched data is 4x smaller, so across many lookups it stays cached and the gap widens. A single cold lookup misses in both layouts on its first few probes. The benefit of a 512-byte index over a 2 KiB one shows up when many lookups reuse the same lines, which is how an animation system runs.

## Lesson 6: Choosing a layout: hot/cold splits, ECS chunks and columnar data

Pure AoS and pure SoA are two ends of a range. In practice you pick per data set, from its hottest access patterns:

- **SoA** when loops stream a few fields of many records.
- **AoS** when you use most of a record at once, or reach records at random.
- **AoSoA** when SIMD loops need contiguous field runs but you still want a record's fields close together.
- **Hot/cold splitting** when one record has a few fields used every frame and many used rarely.

Hot/cold splitting is the lightest-weight version of SoA. Keep the fields the per-frame loop reads in a small hot struct, and move the rest to a parallel array indexed the same way. As an illustration, take 10,000 monsters with 128-byte records where the update loop needs 16 bytes.

**Animation: One update pass over 10,000 monsters (illustrative)**
1. Before: the loop drags all 128 bytes of each monster through the cache. 10,000 x 128 / 64 = 20,000 lines.
2. After splitting: 10,000 x 16 / 64 = 2,500 lines, 8 times fewer. The cold 112 bytes are read only by code that needs them.

Fabian's book pushes the idea further with **existential processing**: instead of a boolean like `is_hurt` checked in every record, keep a separate table holding only the hurt entities. A row's existence encodes the boolean, and the cost moves to updates: an entity must be inserted into or removed from the table whenever that state changes. The book's example: a regeneration system that runs over the health table skips the dead and the unhurt for free, because they are simply not in it. The win is not only traffic: checking a flag in every record is also a branch whose outcome depends on the data, which the CPU's branch predictor may guess wrong (the branch-prediction-branchless course, not a prerequisite, explains the cost). Fabian argues that every such `if` has a cost that is easy to underestimate.

Game engines built on an **entity component system (ECS)** apply these ideas at scale. In an ECS, a game object is just an **entity**, an ID; its data lives in **components**, plain structs such as Position or Health attached to entities; and **systems** are the loops that run each frame over every entity that has a given set of components. Unity, a widely used game engine, has an ECS package called Entities, which groups entities by **archetype**, the exact set of component types they have. All entities of an archetype live in 16 KiB **chunks**, and each chunk contains one array per component type plus an array of entity IDs. That is AoSoA with 16 KiB blocks.

**Animation: Unity Entities: archetype, chunks, per-component arrays**
1. Every entity with exactly components A and B belongs to one archetype. Its entities are stored in chunks.
2. Inside each 16 KiB chunk: one tightly packed array per component, plus the entity IDs. Index k in every array is the same entity.
3. A system that needs only A finds the matching archetypes, then streams each chunk's A array. B values never enter the cache.

Keeping arrays tightly packed has a consequence for removal. Unity's docs say that when an entity leaves a chunk and would leave a gap, Unity "moves the last entity in the chunk to fill the gap". That keeps iteration dense, but it means an entity's index inside a chunk is not stable. Lesson 7 shows how engines give entities an identity that survives these moves.

**Animation: Removing entity e1 from a chunk**
1. Six entities packed at indices 0 to 5. Index k of every array belongs to the same entity.
2. e1 is removed (destroyed, or moved to another archetype). Its slot in every array is now a hole.
3. The last entity, e5, moves into slot 1 in every array. The chunk is dense again with 5 entities, but e5 now lives at a different index.

Other systems make the same trade explicit. Bevy, an open-source game engine written in Rust, has an ECS that lets each component choose its storage: `Table`, the default, "provides fast and cache-friendly iteration, but slower addition and removal", while `SparseSet` "provides fast addition and removal of components, but slower iteration". In `Table` storage, each archetype has one table with a column per component, like Unity's chunks, so adding or removing a component moves the entity's whole row to another table. A sparse set is two arrays: a dense array that packs the component values, and a sparse array indexed by entity identifier that stores where in the dense array that entity's value sits. Adding a value appends to the dense array; removing one moves the last value into the hole and fixes one sparse entry, so neither moves a table row. But a system that needs several components must look each entity up in each set, instead of walking matching columns side by side.

Analytics databases that store each column of a table contiguously, called column-oriented databases, are SoA too: Fabian notes that column-oriented databases win at aggregation "simply because irrelevant data is not loaded". Apache Arrow, a cross-language standard format for columnar data in memory, stores each column in contiguous buffers and recommends 64-byte alignment and padding so a loop can use 512-bit SIMD loads (AVX-512, the 512-bit successor of AVX) without edge checks. An edge check is the extra branch a vector loop needs when the element count is not a multiple of the vector width: the last few elements would otherwise be handled one at a time. Because every buffer is padded out to a multiple of 64 bytes, the final full-width load stays inside the buffer, so the loop can process the tail with the same vector code and ignore the padding values.

> **warn:** A common misconception, called out by Fabian himself: data-oriented design is not only about cache misses or splitting hot and cold fields. It is about designing around the data and the transforms on it. Layout is the most visible tool, not the whole method.

> **key:** List the hot loops, write down which fields each one touches and whether it streams or jumps, then pick the layout that packs those bytes together. Re-measure when the access pattern changes.

**Quiz:** Your ECS component `Transform` is read by rendering every frame, but you also add and remove a `Stunned` marker component on thousands of entities per second. Using Bevy's storage options, which setup fits?
A. Both as SparseSet, since additions are frequent
B. Transform as Table (default) for fast iteration, Stunned as SparseSet for cheap add and remove
C. Both as Table, because Table is always faster
D. Transform as SparseSet, Stunned as Table

*Answer:* B. Transform as Table (default) for fast iteration, Stunned as SparseSet for cheap add and remove. Table storage gives cache-friendly iteration but costs more on add and remove; SparseSet is the reverse. Transform is iterated constantly and rarely added, Stunned churns constantly, so each gets the storage that matches its access pattern.

**Quiz:** In a Unity chunk, your code saved "entity e5 is at index 5" before e1 was destroyed. What is true afterwards?
A. Index 5 still holds e5
B. Index 5 now holds e1
C. e5 has moved to index 1, because the last entity fills the gap
D. The chunk keeps a hole at index 1 until it is compacted later

*Answer:* C. e5 has moved to index 1, because the last entity fills the gap. Unity keeps chunk arrays tightly packed by moving the last entity into the freed slot. Indices inside a chunk are therefore not stable identities; use entity IDs for that.

**Quiz:** A loop checks `if (e.is_burning)` on 100,000 entities every frame, and about 1% are burning. Following existential processing, what change helps most?
A. Pack is_burning into a bit field inside the entity struct
B. Keep a separate table of burning entities and run the loop only over it
C. Sort entities so burning ones come first, but keep the flag check
D. Move is_burning to the start of the struct

*Answer:* B. Keep a separate table of burning entities and run the loop only over it. With a burning table, row existence is the boolean. The loop touches about 1,000 rows instead of streaming the cache lines of all 100,000 entities just to read a flag that is almost always false.

## Lesson 7: Indices, handles and smaller records: the other half of DOD

Lesson 6 ended on a problem. A homing missile stores "my target is the entity at index 5". Then e1 dies, the last entity moves into its slot, and index 5 is empty, or later holds a brand new entity. The missile now chases the wrong thing, and nothing in the program notices.

This lesson covers the other half of data-oriented design in practice: how to refer to records once they live in packed arrays (indices, then generational handles), and how to make each record smaller. Layout decides which bytes travel together; these techniques decide how many bytes there are.

**Indices instead of pointers.** A pointer on a 64-bit machine is 8 bytes. An index into an array is whatever integer you choose, and 32 bits (over 4 billion slots) is plenty for most tables. An index also survives the array being reallocated: when a growing array is copied to a bigger block, every pointer into the old block dangles, but element 7 is still element 7. And an index is plain data, so it can sit in a SoA column like any other field.

Zig's own parser does this throughout: its syntax tree refers to tokens by `TokenIndex = u32` and to other nodes by a 32-bit `Node.Index`, never by pointer. Andrew Kelley, lead developer of Zig, makes the same point in a talk called *A Practical Guide to Applying Data-Oriented Design*; notes on the talk list "use indexes instead of pointers" and "store booleans out-of-band" among its strategies.

```
struct node_ptr { float key; struct node_ptr *left, *right; };   /* 64-bit pointers */
struct node_idx { float key; uint32_t left, right; };            /* indices into nodes[] */

printf("node with pointers: %zu B, with u32 indices: %zu B\n",
       sizeof(struct node_ptr), sizeof(struct node_idx));

/* Output (clang, arm64):
   node with pointers: 24 B, with u32 indices: 12 B */
```
*A tree node with two child links. The pointers are 16 of its bytes and force 4 bytes of padding after the 4-byte key; indices cut the links to 8 bytes and the node to half its size.*

Plain indices have one weakness: they are reused. Catherine West's long-form write-up of their RustConf 2018 closing keynote, about game architecture in Rust, describes it directly: when an entity is deleted and its slot reused, "it's possible that the very next allocated entity will use the same index", and an old reference silently returns a "random other entity".

The fix in that write-up is a **generational index**, also called a handle: a pair (slot index, generation). Each slot keeps its current generation number, and the generation only ever goes up, so a fresh entity in a reused slot gets a new one (the version below increments it when the slot is freed). A lookup succeeds only if the slot is live and the handle's generation equals the slot's. West's example: the first entity in slot 0 has generation 0; after it is deleted, the next one allocated there has generation 1.

**Animation: A 4-slot handle table: value, generation, live flag**
1. An empty table of 4 slots. Every slot starts at generation 0.
2. create a, b, c fill slots 0, 1, 2 and return handles (0, 0), (1, 0) and (2, 0). A handle is just two 32-bit numbers.
3. destroy b: slot 1 is marked free and its generation goes from 0 to 1. Every handle that says (1, 0) is now stale, wherever it was stored.
4. create d reuses the free slot 1 and returns handle (1, 1): same index as b, new generation.
5. The missile still holds b's handle (1, 0). Slot 1 is live but at generation 1, so get returns nothing instead of d. The bug becomes a check the code can handle.

**Predict:** In the C version below, `b` was destroyed and `d` was then created in the same slot. What do `get(b)` and `get(d)` return?

*Answer:* **`get(b)` returns NULL and `get(d)` returns d's value.** Both handles carry index 1, but b's says generation 0 and the slot is now at generation 1. Without the generation, `get(b)` would have returned d: a valid-looking answer about the wrong entity, which is the worst kind of bug.

```
#include <stdint.h>
#include <stdio.h>

typedef struct { uint32_t index, gen; } Handle;       /* 8 bytes */
enum { CAP = 4 };
static uint32_t gen[CAP];          /* current generation of each slot */
static int      live[CAP];         /* is the slot in use? */
static char     value[CAP];        /* the payload (one char here) */
static uint32_t free_list[CAP], nfree = 0, used = 0;

Handle create(char v) {
    uint32_t i = nfree ? free_list[--nfree] : used++;  /* reuse a freed slot first */
    live[i] = 1; value[i] = v;
    return (Handle){ i, gen[i] };
}
void destroy(Handle h) {
    if (h.index < used && live[h.index] && gen[h.index] == h.gen) {
        live[h.index] = 0;
        gen[h.index]++;                   /* every old handle to this slot is now stale */
        free_list[nfree++] = h.index;
    }
}
const char *get(Handle h) {                /* NULL instead of someone else's data */
    if (h.index < used && live[h.index] && gen[h.index] == h.gen) return &value[h.index];
    return NULL;
}

int main(void) {
    Handle a = create('a'), b = create('b'), c = create('c');
    destroy(b);
    Handle d = create('d');
    printf("d = (%u, %u)\n", d.index, d.gen);
    const char *p = get(b), *q = get(d);
    printf("get(b) = %s, get(d) = %c\n", p ? "found" : "NULL", *q);
    printf("get(a) = %c, get(c) = %c\n", *get(a), *get(c));
    return 0;
}
```
*A minimal generational handle table (fixed capacity, no bounds handling beyond the check). Output: d = (1, 1); get(b) = NULL, get(d) = d; get(a) = a, get(c) = c.*

Real libraries use the same idea with small twists. Rust's `slotmap` crate stores a `(value, version)` pair per slot and documents that a key is valid "only when the stored version and version in a key match". Its source packs a key into a 32-bit index and a 32-bit version, and uses odd versions for occupied slots and even ones for vacant slots, so the version advances on both removal and reuse. Its docs say a version wraps after $2^{31}$ deletions and insertions to the same slot, so a stale key could then match again, which they call "incredibly unlikely". The crate's `DenseSlotMap` variant keeps values contiguous for fast iteration, at the cost of a second indirection on lookup.

Bevy's `Entity` is the same shape, an index plus a generation, and its docs warn that a later entity can be spawned at the exact same id. Where an entity currently lives is a separate record, `EntityLocation`, holding its archetype and table ids and rows. That is how an ECS lets rows move (lesson 6) while ids stay put.

> **warn:** A handle check is not free: every lookup reads the slot's generation, and dense layouts add a second indirection to find the value. Use handles for references that outlive a frame or cross systems; inside one hot loop over a packed array, plain positions are fine as long as the loop itself does not add or remove records.

**Smaller records.** The third tool is shrinking what each record holds: narrower types (16-bit indices when a table is small, quantized positions, bitsets for flags), and moving rare data out of the record. A rarely true boolean stored in every record costs a byte plus its padding everywhere, and every loop that reads the record drags it along. Existential processing from lesson 6 moves it out of band: keep a list of the indices of the few burning monsters instead. For example, a monster with two floats, a 4-byte hit-point count and a `bool burning` is 16 bytes (`sizeof` with clang on arm64); without the flag it is 12, a quarter less memory for every monster.

Tagged unions get the same treatment. A **tagged union** is a record that holds one of several variants plus a tag saying which; an array of them pays for the tag, the largest variant and padding in every element. Zig's `MultiArrayList` stores a union as "lists of tags and bare unions": a 1-byte tag array and a data array, so a loop that only asks "what kind is it?" reads just the tags.

**Animation: One Zig syntax-tree node, in bytes**
1. Zig's `Ast.Node` is a 4-byte main token index, an 8-byte data union and a 1-byte tag. Zig may reorder struct fields: a release build puts the tag last, then 3 bytes of tail padding keep the next node 4-byte aligned. 16 bytes.
2. In the parser's `MultiArrayList(Node)` each field is its own array: 1 + 4 + 8 = 13 bytes per node, 19% less, and a pass that switches on node kind streams only the 1-byte tags.
3. Big variants store an index into a shared `extra_data: []u32` array. Zig 0.15.2 ReleaseFast: @sizeOf(Node) is 16 and 1,000 nodes in a MultiArrayList take 13,000 bytes. Debug and ReleaseSafe add a safety tag to the bare union: 20 and 17,000.

> **key:** Refer to records by small indices, make long-lived references generational handles so a reused slot is detected rather than misread, and shrink each record by moving rare flags and big variants out of line. Fewer bytes per record helps every layout.

**Quiz:** A handle (2, 3) is looked up. Slot 2 is live and its generation is 4. What should get() return, and why?
A. The value in slot 2, because the index matches
B. The value in slot 3, because the generation names the slot
C. Nothing (NULL or None): the entity the handle named was destroyed, and slot 2 has been reused since
D. An error, because generations must never exceed 3

*Answer:* C. Nothing (NULL or None): the entity the handle named was destroyed, and slot 2 has been reused since. The slot's generation moved past 3, which only happens when the slot is freed, so the handle's entity no longer exists. The live value in slot 2 belongs to a newer entity. Returning it would be exactly the silent wrong-entity bug that generations exist to catch.

**Quiz:** A `Vec`-like array of 1,000,000 tree nodes grows and is reallocated into a new block. Which child links still name the right node afterwards?
A. 32-bit indices into the array, which also halve the link size compared with 64-bit pointers
B. 64-bit pointers, because they hold exact addresses
C. Both, because the allocator copies the bytes unchanged
D. Neither; links must be rebuilt after every reallocation

*Answer:* A. 32-bit indices into the array, which also halve the link size compared with 64-bit pointers. Reallocation copies the nodes to new addresses, so pointers into the old block dangle even though the bytes were copied. An index is a position, and position 7 is still position 7 in the new block. On a 64-bit machine it is also half the size of a pointer.

**Quiz:** A union of a 1-byte tag and an 8-byte payload with 8-byte alignment is stored in an array of 1,000,000 elements. Moving it into a tag array plus a payload array saves how much?
A. Nothing; the same fields are stored
B. 1 MB, the size of the tags
C. 8 MB, half of the payload
D. 7 MB: each element shrinks from 16 bytes (1 + 7 padding + 8) to 9 bytes

*Answer:* D. 7 MB: each element shrinks from 16 bytes (1 + 7 padding + 8) to 9 bytes. With 8-byte alignment the record is padded to 16 bytes. Separate arrays store 1 + 8 = 9 bytes per element with no padding, saving 7 bytes x 1,000,000 = 7 MB, the same arithmetic as the u64 plus u8 example in lesson 2.

## Sources

- [ISPC Performance Guide: Use Structure of Arrays layout; gather and scatter](https://ispc.github.io/perfguide.html)
- [ISPC User's Guide: Structure of Array Types (soa<n>)](https://ispc.github.io/ispc.html)
- [Richard Fabian, Data-Oriented Design: It's all about the data](https://www.dataorienteddesign.com/dodbook/node2.html)
- [Richard Fabian, Data-Oriented Design: Existential Processing](https://www.dataorienteddesign.com/dodbook/node4.html)
- [Richard Fabian, Data-Oriented Design: Optimisations (Structs of arrays)](https://www.dataorienteddesign.com/dodbook/node9.html)
- [Richard Fabian, Data-Oriented Design: Helping the compiler (cache line utilisation)](https://www.dataorienteddesign.com/dodbook/node10.html)
- [Zig standard library: MultiArrayList source](https://codeberg.org/ziglang/zig/src/branch/master/lib/std/multi_array_list.zig)
- [Unity Entities manual: Archetypes and chunks](https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/concepts-archetypes.html)
- [Bevy ECS docs: StorageType (Table vs SparseSet)](https://docs.rs/bevy_ecs/latest/bevy_ecs/component/enum.StorageType.html)
- [Apache Arrow Columnar Format specification](https://arrow.apache.org/docs/format/Columnar.html)
- [Algorithmica (Sergey Slotin), Algorithms for Modern Hardware: AoS and SoA](https://en.algorithmica.org/hpc/cpu-cache/aos-soa/)
- [LLVM: Auto-Vectorization in LLVM (optimization remarks)](https://llvm.org/docs/Vectorizers.html)
- [GCC manual: Developer Options (-fopt-info)](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)
- [perf-stat(1) manual page](https://man7.org/linux/man-pages/man1/perf-stat.1.html)
- [Stephens et al., The ARM Scalable Vector Extension](https://arxiv.org/abs/1803.06185)
- [Catherine West (kyren), RustConf 2018 closing keynote, long-form version](https://kyren.github.io/2018/09/14/rustconf-talk.html)
- [slotmap crate documentation](https://docs.rs/slotmap/latest/slotmap/)
- [Bevy ECS docs: Entity](https://docs.rs/bevy_ecs/latest/bevy_ecs/entity/struct.Entity.html)
- [Zig standard library: Ast.zig source](https://codeberg.org/ziglang/zig/src/branch/master/lib/std/zig/Ast.zig)
- [Andrew Kelley, A Practical Guide to Applying Data-Oriented Design (talk video)](https://vimeo.com/649009599)
- [Notes on Andrew Kelley's talk A Practical Guide to Applying Data-Oriented Design (TMPDIR community)](https://community.tmpdir.org/t/a-practical-guide-to-applying-data-oriented-design/560)
