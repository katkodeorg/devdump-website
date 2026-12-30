# Cache hierarchy (L1/L2/L3) and cache lines

Why a load costs 3 cycles or hundreds: lines and stride, sets, ways and tags, VIPT and the TLB, the working-set staircase you measure yourself, AMAT, writes and coherence, and loop blocking.

Performance · Core · 8 lessons · about 108 minutes · https://devdump.katkode.com/courses/cache-hierarchy

Why it matters: Cache behavior depends on how data is laid out in memory.

Prerequisites: [Pointers, memory layout, struct padding and alignment](https://devdump.katkode.com/courses/pointers-layout-alignment.md)

## What you will learn

- Explain why small SRAM caches speed up programs, using temporal and spatial locality
- Compute how many cache lines a loop touches from its stride, element size and line size
- Split an address into tag, set index and offset for a given cache size, associativity and line size
- Explain why a VIPT L1 is at most ways x page size, and compute the ways a given L1 size needs
- Classify misses as cold, capacity or conflict, and compute average memory access time across levels
- Read your CPU's cache parameters and measure its latency staircase with a pointer-chasing benchmark
- Derive misses per iteration for matrix-multiply loop orders and choose a tile size for blocking

## Lesson 1: Why one load can cost 3 cycles or 240

In the prerequisite course you saw that every variable lives at an address and that a load reads bytes starting there. This course is about how *long* that load takes. Time inside a processor is counted in **cycles**: one cycle is one tick of the core's clock, so at 3 GHz (3 billion ticks per second) a cycle lasts a third of a nanosecond.

Recall from *How a computer runs a program*: main memory is DRAM, dense and cheap but off the chip and slow, so the CPU keeps copies of recently used memory in small, fast on-chip **caches** built from SRAM (static RAM: faster than DRAM but larger per bit) that programs never address directly; the hardware decides what to keep.

The figures in this course come from two classic sources: Ulrich Drepper's 2007 paper *What Every Programmer Should Know About Memory*, and the 15-213 systems course at Carnegie Mellon University (CMU), plus Intel's optimization manual for newer parts. Drepper quotes Intel's figures for the Pentium M, a 2003 laptop processor: about 3 cycles for L1d, 14 for L2 and 240 for main memory, the numbers the prerequisite plotted. L stands for level, counted outward from the core, and the d in L1d means it holds data; the next part of this lesson walks through each level.

**Animation: Load-to-use latency per cache level, two Intel designs**
1. Haswell (2013), from CMU 15-213: L1d about 4 cycles, L2 about 10, L3 40 to 75 (the bar shows the low end, 40).
2. Skylake client, from Intel's optimization manual: fastest L1d latency 4 cycles, L2 12, shared L3 44. Absolute numbers move a little per generation; the ratio stays: an L3 hit costs about ten L1d hits.
3. DRAM is not on this chart. CMU quotes 50 to 200 cycles as a typical main memory miss penalty, and lesson 6 measures about 500 cycles per random access on a current ARM chip.

Modern chips stack several caches into a **hierarchy**. The level closest to the core is **L1**, usually split into **L1i** (instructions) and **L1d** (data). Behind it sits a larger, slower **L2**, and behind that the **L3** or **last-level cache**, which is typically shared by all cores on the chip. Each level is bigger and slower than the one above it.

CMU's 15-213 course uses the Intel Core i7 (Haswell, Intel's 2013 design) as its example: L1d 32 KB with 4-cycle access, L2 256 KB with 10 cycles, a shared 8 MB L3 with 40 to 75 cycles, and 64-byte blocks at every level.

Caches move data in these fixed 64-byte blocks, called **lines**; lesson 2 shows why. When a level holds the requested line, that is a **hit**. When it does not, that is a **miss**: the request goes on to the next level down, and the extra time this costs is the **miss penalty**.

**Animation: One load's path through a two-core hierarchy**
1. The Intel Core i7 (Haswell) hierarchy from CMU 15-213: each core has split L1 caches and a private L2; one L3 is shared by all cores. All levels move 64-byte blocks.
2. Best case: core 0 loads a variable whose line is already in its L1d. The hit takes about 4 cycles.
3. The line is not in L1d (a miss), so the request goes to L2. On an L2 hit the line is copied into L1d too, so the next access hits there.
4. Worst case: miss in L1d, L2 and L3, so the line comes from DRAM. CMU quotes 50 to 200 cycles as a typical main memory miss penalty; it varies by machine.
5. Now core 1 reads the same line. Its private L1d and L2 miss, but the shared L3 still holds the line that core 0 brought in, so DRAM is not needed.

Why does a cache 1/1000 the size of memory help at all? The prerequisite's answer is **locality**: data used now is likely to be used again soon (*temporal*, a loop counter), and data near it is likely to be used soon (*spatial*, the next array element). A cache bets on both: keep what was just used, and fetch its neighbours along with it.

**Predict:** Drepper's example: main memory costs 200 cycles per access, the cache 15. A program uses 100 data elements, 100 times each. How many cycles go to memory operations with no cache, and with a cache big enough to hold all 100 elements?

*Answer:* That is 10,000 accesses in total.

- **No cache**: 10,000 x 200 = **2,000,000 cycles**.
- **Cache**: only the first use of each element goes to memory: 100 x 200 = 20,000. The other 9,900 uses hit: 9,900 x 15 = 148,500. Total **168,500 cycles**, about 11.9 times fewer (about a 92% reduction).

$$
T = N_{\text{miss}} \cdot t_{\text{mem}} + N_{\text{hit}} \cdot t_{\text{cache}} = 100 \cdot 200 + 9900 \cdot 15 = 168{,}500
$$
*Total time T is misses times the memory cost plus hits times the cache cost: 100 x 200 + 9,900 x 15 = 168,500 cycles. The whole saving comes from turning 9,900 of the 10,000 accesses into hits. Temporal locality did the work.*

> **key:** You never call the cache. The only levers you have are **which addresses you touch and in what order**: data layout and access pattern. That is what the rest of this course makes precise.

> **warn:** Latency numbers are not constants of nature. Drepper's are for a Pentium M, CMU's for Haswell, and every CPU differs. Use them to reason about *ratios* (a DRAM access costs tens to hundreds of L1 hits), and measure your own machine (lesson 6 shows how) before quoting absolute cycles.

**Quiz:** Core 0 just read a line from DRAM. A moment later core 1 reads the same address. On a hierarchy like the diagram (private L1 and L2, shared L3), where is core 1 most likely to find it?
A. In its own L1d, because the hardware copies every load into all cores' L1 caches
B. In the shared L3, after missing in its own L1d and L2
C. Only in DRAM, because caches are private to the core that loaded the data

*Answer:* B. In the shared L3, after missing in its own L1d and L2. Private caches only fill on their own core's misses. The line that core 0 fetched passed through the shared L3 (inclusive on Haswell; lesson 7 shows other designs), so core 1 misses in its L1d and L2 and then hits in L3. That is the point of sharing the last level.

**Quiz:** Two loops do the same arithmetic on 1,000,000 elements. Loop A reuses a 4 KB table on every iteration; loop B reads from scattered places in a 64 MB region with no reuse. Why is A usually much faster?
A. A executes fewer instructions per element
B. B's data is stored in SRAM while A's is in DRAM
C. A's table stays in L1 or L2 thanks to temporal locality, so most of its loads hit; B keeps missing to memory
D. The compiler can vectorize A but never B

*Answer:* C. A's table stays in L1 or L2 thanks to temporal locality, so most of its loads hit; B keeps missing to memory. Instruction counts can be identical. The 4 KB table fits in L1d, so after the first touches every access is a cheap hit. B touches far more memory than any cache holds and never revisits it, so its loads keep going down the hierarchy. All program data has its home in DRAM; caches hold copies, which a write can make newer than memory (lesson 7).

## Lesson 2: Cache lines: the cache moves 64 bytes, never just one

A cache does not store single bytes or words. Tagging every word with its address would waste space, and neighbouring bytes tend to be used together anyway. So caches store **lines** (also called blocks): fixed-size runs of contiguous memory. Drepper notes that early caches used 32-byte lines and that 64 bytes is now the norm, which holds for modern x86-64, the 64-bit instruction set of Intel and AMD processors.

The consequence is simple and absolute: **touching one byte loads the whole line containing it**. A line starts at an address that is a multiple of the line size, so for 64-byte lines the hardware finds the line by zeroing the low 6 address bits: since $64 = 2^6$, those 6 bits number the 64 bytes inside a line.

$$
\text{line} = \left\lfloor \frac{\text{addr}}{64} \right\rfloor, \qquad \text{offset} = \text{addr} \bmod 64
$$
*With 64-byte lines the offset is the low 6 bits of the address and the line number is everything above them.*

**Animation: Summing long a[16]: which loads miss?**
1. Each `long` is 8 bytes and the array starts on a line boundary, so a[0] to a[7] share line 0 and a[8] to a[15] share line 1. The first load, a[0], misses and the whole 64-byte line 0 arrives.
2. a[1] to a[7] are already in L1d because they came with line 0. Seven hits for the price of one miss: spatial locality at work.
3. a[8] is the first byte of line 1, which has not been touched. It misses and line 1 is loaded.
4. Done: 2 misses in 16 loads (12.5%). A stride-1 walk over 8-byte elements misses once per 8 elements. Simplified: hardware prefetching, the CPU loading lines it predicts you will need, can hide even those misses (its own course).
5. Same loop, but now each element is a 64-byte struct and we read only one 8-byte field. Element i sits on line i, so all 16 loads miss and 56 of every 64 bytes fetched are never used. Fixing the layout is the Data-oriented design course.

The general rule for a single pass over memory: if consecutive accesses are $s$ bytes apart (the **stride**), a new line is needed every $64/s$ accesses, until $s \ge 64$, where every access needs a new line. A stride-1 loop over `long` costs 1 miss per 8 elements; a loop that reads one field from each 64-byte struct costs 1 miss per element.

**Animation: New cache lines per access versus stride**
1. Walking memory once with a fixed stride of s bytes fetches a new line every 64 divided by s accesses, so the cost per access grows linearly with s until s reaches the line size.
2. Past the line size the curve is flat at 1: every access is a new line and you pay full price for one useful element. Drag the slider: a 128-byte line just moves the knee. Simplified: assumes line-aligned data, no reuse, no prefetching.

Strides appear without anyone writing them. C lays out a 2D array in **row-major** order: `a[i][j]` and `a[i][j+1]` are neighbours, but `a[i+1][j]` is a whole row further on. Which loop is outermost decides the stride; column-major languages (Fortran, MATLAB, Julia, R) and NumPy arrays stored with `order='F'` or read through a transposed `.T` view flip the rule.

**Animation: Column order in double a[8][8]: each row is one 64-byte line**
1. Recall from the prerequisite: `for j, for i` jumps a row (64 bytes) per access, so column 0 touches 8 lines. Here they stay in L1d for column 1.
2. What is new is scale (the figure stays 8 x 8). At 1000 x 1000 doubles one column touches 1000 lines (64,000 bytes), twice a 32 KB L1d, so each line is evicted before the next column could reuse it.

**Predict:** Drepper multiplies 1000 x 1000 `double` matrices. The inner loop reads `mul1[i][k]` (stride 8 bytes) and `mul2[k][j]` (stride 8000 bytes, a whole row of 1000 doubles). Fix: first copy `mul2` into its transpose, so both reads have stride 8. Counting the copy, is it faster or slower, and by how much?

*Answer:* Much faster. On Drepper's Core 2, an Intel processor from 2006, including the transposition, the program took **23.4%** of the original cycles (3.92 billion versus 16.77 billion), about **4.27 x** faster.

In the original inner loop, every `mul2` read lands on a new line. Elements `mul2[k][0]` and `mul2[k][1]` share a line, but by the time the inner loop comes back for column 1, a thousand other lines have passed through L1d and that line is gone. After transposing, all 8 doubles of each fetched line are used before it is evicted.

> **warn:** A common misconception is that memory cost is proportional to the bytes your code reads. It is proportional to the **lines it touches**. Reading 8 bytes from each of 1,000 scattered lines moves 64,000 bytes through the hierarchy.

> **key:** Arrange data so that what you use together sits together, and walk it in address order. Stride 1 is the cheapest pattern there is. How to choose a layout (arrays of structs versus structs of arrays) is the *Data-oriented design* course's subject.

**Quiz:** A loop reads every 4th `int` (stride 16 bytes) of a line-aligned 64 MB `int` array, once, with 64-byte lines and no prefetching. Compared with reading every `int`, how many cache lines does the pass bring in?
A. A quarter as many, since it reads a quarter of the bytes
B. The same 1,048,576 lines, because every line still holds 4 of the ints it reads
C. Four times as many, because a larger stride touches more lines
D. Half as many, because the hardware skips alternate lines

*Answer:* B. The same 1,048,576 lines, because every line still holds 4 of the ints it reads. 64 MB / 64 bytes = 1,048,576 lines. A 16-byte stride is smaller than a line, so every line contains 4 of the ints read and is fetched in full: a quarter of the work, the same memory traffic. The line count only falls once the stride exceeds the line size: at 128 bytes every other line is skipped.

**Quiz:** `double a[4096][4096]` is summed with `for (j...) for (i...) s += a[i][j];`. What is the main problem and the fix?
A. Each access is a new line because the inner loop strides 32 KB; swap the loops so j is innermost
B. Integer overflow in the index; use size_t
C. The sum is not vectorized; add a pragma
D. The array is too large for the stack; the loop order is irrelevant

*Answer:* A. Each access is a new line because the inner loop strides 32 KB; swap the loops so j is innermost. Row-major layout puts `a[i][j]` and `a[i+1][j]` 4096 x 8 = 32,768 bytes apart. With i innermost every access touches a new line and uses 8 of its 64 bytes. Making j innermost gives stride 8 and 1 miss per 8 elements. (Size and storage class are separate issues.)

## Lesson 3: Where a line may live: sets, ways and tags

A lookup must answer "is this line here, and where?" in a few cycles. So each stored line keeps a **tag** beside its data: the high bits of the line's address, which say which piece of memory the slot holds. A lookup compares the requested address with stored tags, and each comparison it does at the same time needs its own **comparator**, a small circuit that checks two tags for equality.

There are three ways to organise that:

- **Fully associative**: a line may go anywhere, so every stored tag must be compared at once. Drepper's example: a 4 MB cache of 64-byte lines has 65,536 entries, far too many comparators. Only tiny caches work this way, such as some translation lookaside buffers (TLBs): small caches of recent address translations, which turn the virtual addresses a program uses into the physical addresses of memory chips (more on this below).
- **Direct-mapped**: each line has exactly one slot, chosen by address bits. One comparison, but two hot lines that map to the same slot evict each other forever.
- **Set-associative**: the address picks a **set**, and the line may occupy any of the set's **ways** (slots). All tags in the set are compared in parallel. This is what L1, L2 and L3 use.

Both the size and the address split come from counting. The cache has some number of sets, each set has some number of ways, and each way holds one line, so the size is the line size times the ways times the sets. Naming one of the 64 bytes in a line takes 6 bits, because $2^6 = 64$, so the offset is $\log_2$ of the line size. Picking one of the sets takes $\log_2$ of the number of sets. The bits left over form the tag. In the formula, O is the number of offset bits and S the number of set bits.

$$
\text{size} = \text{line} \times \text{ways} \times \text{sets}, \qquad O = \log_2 \text{line}, \quad S = \log_2 \text{sets}
$$
*The low O address bits are the offset, the next S bits the set index, and the rest is the tag stored beside the line.*

Worked example with the Haswell numbers from lesson 1, plus their associativity from the same CMU slides: L1d and L2 are 8-way, L3 is 16-way. L1d: 32,768 / (64 x 8) = **64 sets**, so 6 offset bits, 6 set bits: bits 0 to 5 are the offset, bits 6 to 11 the set, and the tag is everything above bit 11. L2: 262,144 / (64 x 8) = **512 sets** (9 set bits). L3: 8,388,608 / (64 x 16) = **8,192 sets** (13 set bits).

Programs use virtual addresses, which the hardware translates into the physical addresses of DRAM. Which of the two these bits come from is the subject of lesson 4, and the answer explains why L1 caches have the sizes they do.

**Animation: Splitting an address into tag, set and offset**
1. Take one address. The cache never looks at it as a number; it slices it into three bit fields.
2. Offset: the low 6 bits pick the byte inside the 64-byte line. 0x34 is 52.
3. Set index: the next 6 bits choose one of 64 sets. 0x1234 shifted right by 6 bits is 72, and 72 mod 64 is 8.
4. Tag: the remaining high bits are stored next to the line and compared on every lookup to tell apart the many lines that share set 8.
5. An address exactly 4096 bytes away has the same low 12 bits, so it lands in set 8 too, with a different tag. Every multiple of 4 KB collides in this cache.

> **warn:** Power-of-two strides are a trap. In this L1d every address 4096 bytes apart maps to the same set, and a set has only 8 ways. Walking a column of `double m[N][512]` (rows of exactly 4 KB) puts every line in one set: only 8 of them can be cached at once even though the cache holds 512 lines.

**Animation: Trace 0, 8, 0, 8, 0, 8 on two 4-line caches**
1. Both caches hold 4 lines. Direct-mapped: line n goes to slot n mod 4. 2-way: line n goes to set n mod 2 and may use either way. Access line 0: a cold miss in both.
2. Line 8: 8 mod 4 = 0, so the direct-mapped cache must evict line 0 even though slots 1 to 3 are empty. The 2-way cache puts it in set 0's second way.
3. Line 0 again. Direct-mapped: it was just evicted, so it misses and evicts line 8 in turn. 2-way: hit.
4. Line 8 again: another miss for direct-mapped, another hit for 2-way. The two lines keep knocking each other out of slot 0.
5. After all 6 accesses: direct-mapped 6 misses, 2-way 2 misses, with the same capacity. Those 4 extra misses are conflict misses: room existed, but not where the address was allowed to go.

**Predict:** Same 2-way cache (2 sets, LRU replacement: evict the least recently used way). The trace is now lines 0, 4, 8, 0, 4, 8. How many misses?

*Answer:* **All 6 miss.** 0, 4 and 8 are all even, so all three map to set 0, which has only 2 ways. With LRU the line evicted is always the one needed next: loading 8 evicts 0, loading 0 evicts 4, and so on.

Associativity does not remove conflicts. It moves the cliff from 2 hot lines per set (direct-mapped) to W + 1 hot lines per set, where W is the number of ways.

When a set is full, the cache picks a victim with a **replacement policy**; CMU lists random and least recently used (LRU) as examples. The exact policy in a given CPU is implementation-specific, so treat LRU as a model.

Every miss falls into one of three classes (CMU 15-213):

- **Cold (compulsory)**: the first touch of a line; the cache was empty.
- **Capacity**: the **working set** (the memory the program is actively using; lesson 5 shows its effect and lesson 6 measures it) is larger than the cache.
- **Conflict**: there was room in the cache, but too many lines mapped to the same set.

Real policies have moved past plain LRU. Henry Wong timed Intel's Ivy Bridge L3 with chains of dependent loads that visit every line once in a random cycle (lesson 6 builds one) and concluded that, unlike the very similar Sandy Bridge before it, it appears to be no longer pseudo-LRU (a cheap approximation of LRU): it seems to switch adaptively between an LRU-like policy and one that inserts new lines near the eviction end. It picks between them by **set dueling**: a few dedicated sets always run each policy, a counter compares their misses, and all other sets follow the winner.

This matters for the predict above. Under LRU a loop over a working set slightly larger than the cache misses every time, because the line it needs next is always the one just evicted. The adaptive policy keeps part of such a working set, so Ivy Bridge's L3-to-memory step is gradual rather than sharp.

**Animation: Simulated L2 misses for gcc (millions, 64-byte lines)**
1. Drepper's simulation of the gcc compiler with a 512 KB L2: going from direct-mapped to 2-way removes about 10% of misses, and more ways help less and less. The working set is far bigger than the cache, so most misses are capacity misses.
2. With an 8 MB L2 (gcc peaks at 5.6 MB) 2-way removes about 50% of the direct-mapped misses: these were conflict misses. 4-way and 8-way add little more; Drepper finds associativity above 8 has little effect for single-threaded work.

> **key:** Capacity is set by size, conflicts by associativity and address bits. A bigger cache fixes capacity misses; more ways or a less regular stride fixes conflict misses; nothing but prefetching (loading lines before the program asks for them, the subject of the *Prefetching, memory bandwidth versus latency* course) hides cold misses.

**Quiz:** A cache is 48 KB with 64-byte lines and is 12-way set-associative. How many sets does it have, and how many address bits select the set?
A. 64 sets, 6 bits
B. 768 sets, about 10 bits
C. 12 sets, 4 bits
D. 4 sets, 2 bits

*Answer:* A. 64 sets, 6 bits. sets = 49,152 / (64 x 12) = 64, and log2(64) = 6. Note that 768 is the number of lines (49,152 / 64), not sets: each set holds 12 of them.

**Quiz:** A program repeatedly loops over 5 arrays, each 64 KB and each aligned to a 64 KB boundary, reading element i of all five in each step. Its L1d is 32 KB, 4-way. It misses on almost every access, even though each step touches only 5 lines. What kind of misses dominate?
A. Cold misses, because the arrays are large
B. Capacity misses, because 5 x 64 KB exceeds 32 KB
C. Conflict misses, because the 5 lines in each step share a set that has only 4 ways

*Answer:* C. Conflict misses, because the 5 lines in each step share a set that has only 4 ways. Addresses 64 KB apart have identical low bits, so element i of all five arrays maps to the same set. Five lines compete for four ways, so with LRU each access evicts a line needed shortly after. Only 5 lines are hot at a time, far below capacity. Padding the arrays to shift their alignment fixes it.

## Lesson 4: Virtual indexing, the TLB, and why L1 size is ways x page size

Every address a program uses is virtual. The prerequisite *How a computer runs a program* showed the memory management unit translating it page by page, with a **TLB** (translation lookaside buffer) caching recent translations. With 4 KB pages the low 12 bits of an address are the page offset and pass through translation unchanged; only the bits above, the page number, are translated.

CMU 15-213 names the pieces: **VPN** and **VPO** are the virtual page number and virtual page offset; **PPN** and **PPO** are the physical ones, and PPO is always equal to VPO. Take lesson 3's address 0x7ffd1234: VPN 0x7ffd1, VPO 0x234.

Now the problem. Lesson 3 split an address into tag, set index and offset. If an L1 lookup needed the physical address, it would first wait for the TLB and only then pick a set, yet the whole L1d hit on Haswell takes about 4 cycles.

Drepper puts the pressure plainly: with L1 latencies around 3 cycles, using virtual addresses for the lookup is "almost mandatory", while larger caches such as L2 and L3 have time to let the translation finish and use physical addresses. (Drepper's 2007 text speaks of virtual address *tagging* for L1; the CMU design below indexes virtually but keeps the tag physical.)

**Animation: One L1d lookup: set from the virtual address, tag from the TLB**
1. Haswell L1d from lesson 3: 64 sets of 64-byte lines, so offset plus set index use bits 0 to 11, exactly the 12-bit page offset.
2. Split at bit 12. The page number goes to the TLB; the page offset is the same in the virtual and the physical address.
3. The set index and offset come only from VPO, so the cache can select set 8 and start reading its 8 tags before translation finishes.
4. Meanwhile the TLB translates the page number. CMU: since the TLB usually hits, the physical page number is available next, in time for the tag compare (the PPN here is made up).
5. In CMU's Core i7 layout the 40-bit PPN is the cache tag (CT), so the tag compare uses physical bits: virtually indexed, physically tagged.

**Animation: VIPT: two lookups in parallel**
1. The address splits: the page number goes to the TLB, the untranslated page offset goes straight to the L1d.
2. Both finish at about the same time: the TLB has the physical page number, the cache has the tags of all ways in the set.
3. A matching tag is a hit. A miss goes on to L2 with the full physical address, which is now known; L2 and L3 are indexed with it.

$$
\text{sets} \times \text{line} \le \text{page} \;\Longrightarrow\; \text{size} = \text{ways} \times \text{sets} \times \text{line} \le \text{ways} \times \text{page}
$$
*The offset and set bits must fit in the untranslated page offset, so one way can hold at most a page. With 4 KB pages an L1 can be at most 4 KB per way.*

CMU's slide calls this a "cute trick" and adds that the cache is "carefully sized to make this possible". Run the numbers with 4 KB pages and 64-byte lines: at most 4096 / 64 = 64 sets, so the size is 4 KB times the number of ways.

- 8 ways: 32 KB, the L1d of Haswell (CMU) and of Skylake client (Intel lists it as 32 KB, 8-way).
- 12 ways: 48 KB, the cache in lesson 3's quiz, which has exactly 64 sets.

Why not take the seventh set bit from the virtual page number anyway? Two virtual pages can map to one physical page, and the same data could then sit in two different sets (a synonym), so a write to one copy would leave the other stale. To grow a VIPT L1 without breaking the rule, designers add ways, not sets. Each extra way is one more tag comparator working in parallel, which is why L1 sizes creep up in steps of 4 KB times a way count rather than doubling freely.

**Predict:** The rule scales with page size. macOS on the ARM processor used for lesson 6's measurements reports 16 KB pages (`hw.pagesize`) and a 128 KB L1d on its fastest cores. How many ways would a VIPT cache of that size need at minimum?

*Answer:* **8 ways.** One way can hold at most one page, 16 KB, and 128 / 16 = 8. With 4 KB pages the same 128 KB would need 32 ways.

Apple does not document how its L1 is indexed, so read this as arithmetic that fits the reported sizes, not as a statement of Apple's design.

L2 and L3 are physically indexed. Haswell's L2 has 512 sets (9 set bits, lesson 3), so its set index runs from bit 6 to bit 14; the L3's 8,192 sets use bits 6 to 18. Bits 12 and up belong to the physical page number, which the operating system chooses when it maps a page. A program therefore cannot control where its data lands in L2 or L3 beyond the low 12 bits. Drepper makes the same point: with physical address tags there is no way to find out how virtual addresses correlate with cache sets. (Simplified: Intel's L3 is also split into slices chosen by a hash of the physical address, which Wong describes for Ivy Bridge.)

The 4 KB aliasing warning from lesson 3 is the flip side. In a VIPT L1 the set bits sit inside the page offset, so addresses 4096 bytes apart always collide there, whatever physical pages the OS picked.

A TLB miss is a separate cost on top of any cache miss: the physical address must be known before L2 or memory can be read, so Drepper notes that translation penalties add to memory access times. In Drepper's Figure 3.12 each 64-byte list element sits on its own page, and the cost per element spikes once the list spans more pages than the TLB has entries; from where the spike starts Drepper computes a 64-entry TLB for that test machine.

How much memory a TLB covers (its reach) and how huge pages extend it is the *Huge pages* course's subject. Lesson 6 shows the effect on a current machine.

> **warn:** Virtual indexing does not make the TLB optional for L1 hits. The tag is physical, so every L1 hit still needs the translated page number; VIPT only overlaps the TLB lookup with reading the set instead of doing them one after the other.

> **key:** VIPT picks the L1 set with untranslated page-offset bits while the TLB translates, then compares physical tags. The price is a size limit: without extra hardware to catch synonyms, L1 size is at most ways x page size.

**Quiz:** An L1 designer wants a 64 KB data cache with 64-byte lines on a system with 4 KB pages, indexed virtually and tagged physically with no other tricks. How many ways does it need at minimum?
A. 8, like a 32 KB L1d
B. 4, because 64 / 16 = 4
C. 16
D. 64, one per set

*Answer:* C. 16. One way can be at most one page, 4 KB, so 64 KB needs 64 / 4 = 16 ways (64 sets x 64 bytes x 16 ways = 65,536 bytes). Eight ways would need 128 sets, and the seventh set bit would come from the translated page number.

**Quiz:** Padding an array by 64 bytes can fix a set conflict in an L1d, but the same trick often does nothing predictable for conflicts in a large L3. Why?
A. The L3 is physically indexed, so most of its set bits come from the physical page number, which the OS chooses
B. The L3 uses larger cache lines, so 64 bytes of padding is too small
C. The L3 is fully associative, so it has no set conflicts
D. Padding only works for instruction caches

*Answer:* A. The L3 is physically indexed, so most of its set bits come from the physical page number, which the OS chooses. An L1d's set bits lie inside the page offset, which the program controls. L3 set bits extend into the physical page number (bits 12 to 18 on Haswell), and the program cannot see or pick which physical page backs each virtual page. Haswell's L3 has 64-byte lines and 16 ways, not full associativity.

## Lesson 5: The working-set staircase and average access time

The **working set** is the memory a program actively uses over a stretch of time. Drepper measured how it drives speed with one small program: a circular linked list whose elements, declared as `struct l { struct l *n; long pad[NPAD]; }`, are packed in an array. Each element holds a pointer `n` to the next one plus `NPAD` longs of padding. Pointers and longs are 8 bytes each, so an element is 8 x (NPAD + 1) bytes: 8 bytes for NPAD = 0, 64 bytes for NPAD = 7. The program walks the list by following `n`, and the whole list is 2 to the power N bytes. Varying $N$ varies the working set; varying `NPAD` varies the element size. Drepper ran it on a Pentium 4, an Intel desktop processor first sold in 2000.

**Animation: Model: cost per random access versus working set size**
1. A simple model using the Pentium M latencies (3, 14 and 240 cycles): while the working set fits in L1d every access costs 3 cycles; once it outgrows L1d it costs 14; past L2 it costs 240. Performance falls off in steps, not smoothly.
2. Drepper's test Pentium 4 had a 16 KB L1d (2^14) and 1 MB L2 (2^20); the measured curves step at those sizes. Simplified: latencies are still Pentium M's, and real curves have soft edges because other code shares the caches and prefetching changes the levels.

Drepper's measurements on a Pentium 4 (16 KB L1d, 1 MB L2), for a sequential walk of 8-byte elements, show three plateaus: up to $2^{14}$ bytes, $2^{15}$ to $2^{20}$, and $2^{21}$ and up. In L1d each element costs about 4 cycles.

The L2 plateau, though, is only about **9 cycles**, not the 14 or more you might expect. With 64-byte elements (`NPAD=7`, one new line per step) the L2 level rises to about **28 cycles**. With the list in **random** order, the curve keeps climbing past 450 cycles per element at large working sets.

Why is the sequential walk so cheap, even past L2? Its next address is predictable, so the hardware **prefetcher** fetches lines before the program asks for them and the latency is hidden behind useful work; a random order gives it nothing to predict. How prefetchers work and what they cannot hide is the *Prefetching, memory bandwidth versus latency* course. This course sticks to random walks, which show the hierarchy itself, and lesson 6 builds one you can run.

To turn hit rates into time, use **average memory access time** (AMAT). **Hit time** is the cost of finding data in the cache; **miss rate** is misses divided by accesses; **miss penalty** is the extra time a miss costs.

$$
\text{AMAT} = t_{\text{hit}} + m \cdot t_{\text{penalty}}
$$
*Every access pays the hit time. The fraction m of accesses that miss also pays the miss penalty, so on average an access costs the hit time plus m times the penalty.*

**Animation: Average memory access time versus miss rate**
1. CMU's example: 1-cycle hit, 100-cycle miss penalty. A 97% hit rate averages 4 cycles; 99% averages 2. Two points of hit rate halve the average time.
2. Raise the penalty and the line gets steeper: the slower memory is relative to the cache, the more each percent of miss rate costs. The marked points apply to the 1-cycle, 100-cycle setting.

With several levels, the penalty of one level is the AMAT of the next. Take an *illustrative* model with Haswell-like hit times (L1 4, L2 10, L3 40 cycles), DRAM at 200 cycles, and **local** miss rates (misses at a level divided by accesses reaching that level) of 5% in L1, 20% in L2 and 30% in L3.

Work from the bottom up. L3 averages 40 + 0.30 x 200 = 100 cycles. That is L2's miss penalty, so L2 averages 10 + 0.20 x 100 = 30. That in turn is L1's miss penalty, so L1 averages 4 + 0.05 x 30 = 5.5 cycles.

$$
\text{AMAT} = 4 + 0.05\,\bigl(10 + 0.20\,(40 + 0.30 \cdot 200)\bigr) = 4 + 0.05 \cdot 30 = 5.5 \text{ cycles}
$$
*Only 0.05 x 0.20 x 0.30 = 0.3% of accesses reach DRAM. With no L2 or L3 the same L1 would average 4 + 0.05 x 200 = 14 cycles.*

> **key:** Think in **miss rate**, not hit rate. CMU's point: 99% hits is twice as fast as 97% when misses cost 100 cycles, because the misses dominate the time.

**Quiz:** An L1 has a 4-cycle hit time and a 10% miss rate, and every miss costs 100 more cycles. What is the AMAT?
A. 4.4 cycles
B. 10.4 cycles
C. 14 cycles
D. 40 cycles

*Answer:* C. 14 cycles. AMAT = 4 + 0.10 x 100 = 14 cycles. 4.4 forgets that the penalty is 100 cycles, not 4; 40 multiplies instead of adding. Note how a 10% miss rate more than triples the hit time.

**Quiz:** A random pointer chase (one dependent load per 64-byte line) runs over a 3 MB working set on the Haswell hierarchy from lesson 1: 32 KB L1d, 256 KB L2, 8 MB shared L3. Which latency does it mostly pay per hop?
A. L1d, about 4 cycles, since each hop touches only one line
B. L2, about 10 cycles, since every line passes through L2 on its way in
C. DRAM, 50 to 200 cycles, since random order defeats every cache
D. L3, about 40 to 75 cycles: 3 MB is far larger than L2 but fits in L3

*Answer:* D. L3, about 40 to 75 cycles: 3 MB is far larger than L2 but fits in L3. Capacity decides the plateau. After the first lap all 3 MB live in L3, but at most 256 KB of it, about 8%, can be in L2 at a time, and a random order makes the next line almost always one that L2 does not hold. Random order defeats prefetching, not caching: lines that fit stay cached.

## Lesson 6: Measure the staircase yourself: a pointer-chasing latency benchmark

Lesson 5's staircase used Pentium-era numbers. This lab measures your own machine with the idea Drepper used: a linked list visited in a random cycle.

Tiny example first: 5 nodes, one per cache line. If node 0 stores the address of node 2, node 2 of node 4, then 1, then 3, and node 3 points back to 0, a walk visits every node once per lap. The address of the next node is *inside* the current one, so the CPU cannot start the next load until this one returns. The time per hop is then the latency of whatever level holds the list.

**Animation: Sattolo's algorithm builds one random 5-cycle**
1. Start with perm[i] = i. The plan: node i will point to node perm[i]. Walk i from the end down to 1.
2. i = 4: pick j from 0 to 3 (never 4 itself), here j = 1, and swap perm[4] with perm[1].
3. i = 3: j from 0 to 2, here j = 0. Swap.
4. i = 2: j = 1. Swap.
5. i = 1: j can only be 0. Done. Following perm from 0 gives 0, 2, 4, 1, 3 and back to 0: a single cycle through all 5 nodes.

**Sattolo's algorithm**, published by Sandra Sattolo in 1986, is the Fisher-Yates shuffle with one change: the swap partner j is drawn from 0 to i - 1 instead of 0 to i. That small change guarantees the result is a single cycle of length n, chosen uniformly from the (n - 1)! such cycles.

Why not a plain shuffle? Read as "node i points to perm[i]", an ordinary random permutation usually splits into several shorter cycles, and the chase would loop inside just one of them, measuring a smaller working set than the one allocated.

```
// chase.c: nanoseconds per dependent load, working sets 4 KB to 256 MB
// cc -O2 chase.c -o chase && ./chase 64     (argument: cache line size)
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
static double ns(void) { struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec * 1e9 + t.tv_nsec; }
int main(int argc, char **argv) {
  size_t line = argc > 1 ? atoi(argv[1]) : 64;  // one node per line
  for (size_t bytes = 4096; bytes <= (256u << 20); bytes *= 2) {
    char *mem = aligned_alloc(4096, bytes);
    size_t n = bytes / line, *perm = malloc(n * sizeof *perm);
    for (size_t i = 0; i < n; i++) perm[i] = i;
    for (size_t i = n - 1; i > 0; i--) {        // Sattolo: a single n-cycle
      size_t j = rand() % i, t = perm[i];
      perm[i] = perm[j]; perm[j] = t;
    }
    for (size_t i = 0; i < n; i++)              // node i points to node perm[i]
      *(void **)(mem + i * line) = mem + perm[i] * line;
    void **p = (void **)mem;
    for (size_t i = 0; i < n; i++) p = *p;      // warm-up lap
    size_t hops = 1 << 24; double t0 = ns();
    for (size_t i = 0; i < hops; i++) p = *p;   // each load needs the last one
    printf("%8zu KB %7.2f ns/hop %p\n", bytes >> 10, (ns() - t0) / hops, (void *)p);
    free(perm); free(mem);
  }
}
```
*The whole lab in C. Compile with optimization; pass the cache line size of your machine (64 on x86-64; macOS on the ARM processor used here reports 128).*

Each design choice removes one way the hardware could hide latency:

- **Random order** defeats the prefetcher, which needs a pattern (the *Prefetching, memory bandwidth versus latency* course shows what it can follow).
- **One dependent chain** means no two misses overlap, so you see latency, not bandwidth.
- **One node per line** makes every hop touch a new line. A node smaller than a line gives free hits on lines already loaded.
- **2^24 hops** after a warm-up lap amortize the timer and the first-lap cold misses; printing `p` keeps the compiler from deleting the loop.

This harness is deliberately minimal; lmbench's `lat_mem_rd` and Intel's Memory Latency Checker are ready-made versions to compare against, and Valgrind's cachegrind simulates misses per source line. Warm-up, repetitions and when a difference is real are the *Microbenchmarking pitfalls* course's job.

```
# Linux: line size, as Drepper suggests (glibc getconf)
getconf LEVEL1_DCACHE_LINESIZE

# Linux: every cache of CPU 0 (sysfs)
for d in /sys/devices/system/cpu/cpu0/cache/index*; do
  echo "$d L$(cat $d/level) $(cat $d/type) $(cat $d/size)" \
       "line=$(cat $d/coherency_line_size)" \
       "ways=$(cat $d/ways_of_associativity)" \
       "sets=$(cat $d/number_of_sets)" \
       "shared=$(cat $d/shared_cpu_list)"
done
lscpu -C                       # same data as a table

# macOS: per core type (perflevel0 = fastest cores)
sysctl hw.cachelinesize hw.pagesize hw.perflevel0.l1dcachesize \
       hw.perflevel0.l2cachesize hw.perflevel0.cpusperl2

# Linux: count cache events while a program runs
perf stat -e cache-references,cache-misses,L1-dcache-load-misses ./chase 64
```
*Check that size equals coherency_line_size x ways_of_associativity x number_of_sets; shared_cpu_list (or cpusperl2) shows which caches are per core and which are shared.*

Before measuring, read what the machine says about itself. On Linux the kernel exports every cache in sysfs, a virtual file system under /sys: `level`, `type` (Data, Instruction or Unified, meaning both), `size`, `coherency_line_size`, `ways_of_associativity`, `number_of_sets`, `shared_cpu_list` and `write_policy`; `lscpu -C` prints the same as a table. On macOS, Apple documents `sysctl` keys per core type such as `hw.perflevel0.l1dcachesize` and `hw.perflevel0.cpusperl2`, and suggests using the L2 size and how many cores share it for software cache blocking.

`perf stat` reads hardware performance counters while a program runs. Generic event names such as `cache-misses` map to different counters, and even different cache levels, on different CPUs: run `perf list`, and read the *Hardware performance counters* course before trusting the numbers.

> **warn:** Do not hard-code 64 just because it is common. Query the line size: Drepper suggests asking getconf for it at build time and handing it to the compiler as a macro definition (`-DCLS=$(getconf LEVEL1_DCACHE_LINESIZE)`, or `$(sysctl -n hw.cachelinesize)` on macOS, whose getconf lacks that name), and if a binary must run everywhere, use the largest line size it may meet.

Here is the program run as `./chase 128` on an ARM processor while other jobs shared the machine. For the fastest core type, `sysctl` reports 128-byte lines, a 128 KB L1d, and a 16 MB L2 shared by 6 cores; it reports no L3. Every row up to 128 KB costs about 0.7 ns. A first version of this program allocated `perm` before `mem` and reported 1.3 ns at 4 KB on every run; swapping the two lines removed it, and the cause was not found. Checking that a harmless change leaves the result alone is part of what a rigorous harness does.

```
$ cc -O2 chase.c -o chase && ./chase 128
       4 KB    0.70 ns/hop 0xbbb004000
       8 KB    0.70 ns/hop 0xbbb008000
      16 KB    0.70 ns/hop 0xbbac24000
      32 KB    0.71 ns/hop 0xbbb028000
      64 KB    0.71 ns/hop 0xbba800000
     128 KB    0.72 ns/hop 0xbba800000
     256 KB    2.75 ns/hop 0xbba800000
     512 KB    2.81 ns/hop 0xbba800000
    1024 KB    3.61 ns/hop 0xbba800000
    2048 KB    7.72 ns/hop 0xbba800000
    4096 KB    8.56 ns/hop 0x684000000
    8192 KB    9.19 ns/hop 0x684400000
   16384 KB   23.14 ns/hop 0x684c00000
   32768 KB   77.64 ns/hop 0x685c00000
   65536 KB  113.95 ns/hop 0x687c00000
  131072 KB  120.21 ns/hop 0x68bc00000
  262144 KB  122.43 ns/hop 0x693c00000
```
*One real run, measured on a shared machine. The pointer printed at the end of each row only keeps the loop alive.*

**Animation: Measured ns per hop on an ARM processor (median of 3 runs)**
1. Measured on a shared machine. Up to 128 KB (2^17) every hop costs about 0.68 ns; at 256 KB it jumps to 2.6 ns. The first step sits exactly at the L1d size sysctl reports.
2. Inside the 16 MB L2 the cost keeps climbing, from 2.6 ns at 256 KB to 11 ns at 8 MB. A single plateau does not describe it; this lab alone cannot say why.
3. Past 16 MB the cost rises through 29 and 78 ns to about 110 ns from 64 MB on: main memory. Edges are soft because a list just over a cache size still hits it part of the time.

To turn nanoseconds into cycles you need the clock. A loop of dependent `add` instructions runs at one add per cycle, so timing 2 billion of them estimates the frequency: 4.20, 4.37, 4.53, 4.53 and 4.52 GHz over 5 runs on the same machine (median 4.5 GHz).

At 4.5 GHz the plateaus are about 3 cycles for L1d (0.68 ns), 12 cycles for L2 near its start (2.61 ns) and 510 cycles for main memory (113 ns). Compare CMU's Haswell figures: 4 cycles for L1d and 50 to 200 for a memory miss. L1d is a cycle faster, and the 16 MB L2 costs about what Haswell's 256 KB L2 did; DRAM, counted in a faster clock, looks even further away.

**Animation: Random cycle versus sequential cycle, same nodes (ns per hop)**
1. The random cycle from the lab, median of 3 runs on the shared machine: 0.69, 2.7, 7.9, 29, 109 and 113 ns per hop.
2. Change one line so node i points to node i + 1, and run again (median of 3). Main memory now costs 8.6 ns per hop, 13 times less: the prefetcher runs ahead of the walk.

Translation shows up too. A variant of the lab puts each 64-byte node on its own 16 KB page, at a different offset in each page (256 offsets 64 bytes apart, so the nodes spread over the L1d sets), so the nodes stay far smaller than the pages. Median of 3 runs: up to 128 pages a hop cost about 0.66 ns, at 256 to 2048 pages about 2.0 ns, at 4096 pages 8.6 ns and at 16384 pages 11.4 ns. Up to 2048 pages the nodes total 128 KB and still fit in the L1d, so the steps are translation. (A first version spaced nodes 128 bytes apart over 128 offsets; its nodes overflowed the L1d past 1024 pages and it jumped at 2048, which was not the TLB.)

That fits a first-level TLB with between 128 and 256 entries and a second level covering between 2048 and 4096 pages, the same method Drepper used; a finer sweep in the *Huge pages* course puts the steps between 160 and 192 pages and between 3072 and 3584 pages. Apple does not publish these sizes and no counters were read here, so treat the counts as inferences. The fix, bigger pages, is the *Huge pages* course's subject.

CMU's **memory mountain** is the companion measurement. It reads an array with a fixed stride using independent loads (four accumulators), after a warm-up call, and plots read throughput in MB/s against both working-set size and stride. Ridges along the size axis show temporal locality, one per cache level; slopes along the stride axis show spatial locality.

The mountain measures bandwidth, prefetching included. The pointer chase measures latency with prefetching defeated. A machine can look good on one and bad on the other.

**Quiz:** You run a pointer chase on a Linux machine whose sysfs reports a 48 KB L1d and a 2 MB L2, and the curve shows the L1d step but no L2 step at all: cost stays low until far past 2 MB. What is the most likely cause?
A. The L2 is exclusive, so it never holds the list
B. The timer is too coarse to see L2 latency
C. sysfs reports the L2 size of a different core
D. The cycle is sequential (node i points to i + 1), so the prefetcher hides the L2 and even DRAM latency

*Answer:* D. The cycle is sequential (node i points to i + 1), so the prefetcher hides the L2 and even DRAM latency. That is the sequential bars scene: with node i pointing to i + 1 the prefetcher follows the walk and the steps flatten out. A random single cycle from Sattolo's algorithm brings them back. An exclusive L2 still holds lines evicted from L1, and 2^24 hops make the timer irrelevant.

**Quiz:** A colleague builds the cycle with an ordinary Fisher-Yates shuffle instead of Sattolo's algorithm and reads node i's successor from perm[i]. Their 64 MB run reports a cost close to the L2 latency. What went wrong?
A. Nothing; Fisher-Yates and Sattolo produce the same cycles
B. A plain shuffle usually yields several cycles, and the chase loops inside the one containing node 0, which can be far smaller than 64 MB
C. Fisher-Yates produces a sequential order, which the prefetcher follows
D. The shuffle runs inside the timed loop

*Answer:* B. A plain shuffle usually yields several cycles, and the chase loops inside the one containing node 0, which can be far smaller than 64 MB. Sattolo's j-from-0-to-i-1 change is what forces a single n-cycle. An ordinary random permutation splits into cycles of random lengths, so the walk may revisit a few hundred kilobytes forever and report that level's latency for a 64 MB allocation.

> **key:** Measure latency with one dependent chain in random order, one node per line; measure bandwidth with independent sequential loads. Read the cache sizes from sysfs or sysctl first, then check that the steps sit where those sizes say.

## Lesson 7: Writes, inclusion and sharing between cores

Writes raise two questions (CMU 15-213). **On a write hit**: update memory now (**write-through**) or only the cached line, marking it **dirty** and writing it back when it is evicted (**write-back**)? **On a write miss**: load the line first and update it in the cache (**write-allocate**) or send the write straight to memory (**no-write-allocate**)? The typical pairings are write-through with no-write-allocate, and write-back with write-allocate.

Drepper notes that most memory in a system is cached write-back, and that a store usually has to load the line first, because most stores change only part of a line (Drepper's exception is write-combining; streaming stores are the prefetching course's subject).

When a line is evicted from L1d, where does it go? In an **exclusive** hierarchy the line moves down into L2, which may in turn evict something to L3. In an **inclusive** hierarchy every L1d line is also present in L2, so evicting from L1d is cheap, at the price of storing some data twice; an inclusive last level also tells a core when no other core can hold a line, so it need not ask them. Drepper (2007) describes AMD's caches of that time as exclusive and Intel's as inclusive, and warns that this is a generalization.

It has since changed within one vendor. Intel's optimization manual describes the last-level cache of its Skylake server design as "non-inclusive, distributed, shared": a line in one core's L2 may have no copy in L3, and Intel tells programs to count L2 plus a share of L3 as the cache capacity per core. Check your CPU's documentation rather than assuming.

Private caches create a new problem: two cores can hold copies of the same line. **Cache coherence** keeps those copies consistent automatically, though it does not order writes to different addresses (that is the memory model's job). Drepper boils the rules down to two: a dirty line is present in only one cache, and clean copies may be in any number of caches.

**Animation: Two cores, one line X: clean copies and an invalidation**
1. Core 0 reads X. The line is fetched and held as a clean copy (identical to memory).
2. Core 1 reads X too. Any number of caches may hold clean copies of the same line at the same time.
3. Core 1 writes X. Its copy becomes dirty, and a dirty line may not exist in any other cache, so core 0's copy is invalidated.
4. Core 0 reads X again and misses. Memory is out of date, so core 1's cache supplies the line. Simplified: real CPUs implement this with protocols such as MESI, named for the states a line can be in: Modified, Exclusive, Shared, Invalid.

> **tip:** Coherence works on whole lines. If two threads write *different* variables that happen to share a 64-byte line, the line still bounces between their caches, and each bounce is a coherence miss, a fourth kind after cold, capacity and conflict. That effect, false sharing, gets its own course; C++17's `std::hardware_destructive_interference_size` and Rust's `crossbeam_utils::CachePadded` exist to keep such variables a line apart.

**Quiz:** A write-back, write-allocate L1d holds a dirty line. A new line maps to the same set and the LRU victim is that dirty line. What must happen?
A. The dirty line is simply dropped, because memory already has the value
B. The dirty line's data is written back to the next level before its slot is reused
C. The new access bypasses the cache because the set is dirty
D. Every other core's cache is invalidated

*Answer:* B. The dirty line's data is written back to the next level before its slot is reused. Write-back defers the memory update until eviction, so the dirty bit means the next level is stale. Evicting the line forces a write-back. Dropping it would lose the write; that is only allowed for clean lines. Invalidation concerns other cores' copies, which a dirty line by definition does not have.

**Quiz:** A loop over a 6 MB table runs slowly. `perf stat` shows a high L1d miss count. Reading sysfs (lesson 6), you find a 48 KB L1d, 2 MB L2 per core and 32 MB shared L3, and the loop visits table entries in random order. Which change is most likely to help?
A. Increase the number of threads so more L1 caches are in use
B. Reorder the work so entries are visited in address order (or in blocks that fit in L2), restoring spatial and temporal locality
C. Switch to a CPU with a larger L1d, since L1 is where the misses are
D. Align the table to 4096 bytes

*Answer:* B. Reorder the work so entries are visited in address order (or in blocks that fit in L2), restoring spatial and temporal locality. 6 MB fits in L3 but nowhere closer, and random order defeats both prefetching and line reuse. Visiting entries in order lets each fetched line serve many accesses and lets the prefetcher hide latency. No realistic L1d holds 6 MB, more threads just share the same L3, and aligning to 4096 bytes does not change the access pattern.

## Lesson 8: Loop blocking (tiling): reuse a line many times before it is evicted

Matrix multiplication is the classic case. Multiplying two n x n matrices of doubles touches only 3n^2 values but does 2n^3 operations, so every element is used n times (CMU). Whether those uses hit in cache depends on the loop order, then on blocking.

CMU's method is to look only at the inner loop and classify each array's access there: **row-wise** (stride 1, one miss per line, so 8 / 64 = 0.125 misses per iteration for doubles in 64-byte lines), **column-wise** (stride n, one miss per iteration once a column does not fit) or **fixed** (the same element every iteration, kept in a register, 0 misses).

```
// ijk: inner loop over k
for (i...) for (j...) { sum = 0; for (k...) sum += a[i][k] * b[k][j]; c[i][j] = sum; }
//   a row-wise 0.125 + b column-wise 1 + c fixed 0 = 1.125

// kij: inner loop over j
for (k...) for (i...) { r = a[i][k]; for (j...) c[i][j] += r * b[k][j]; }
//   a fixed 0 + b row-wise 0.125 + c row-wise 0.125 = 0.25

// jki: inner loop over i
for (j...) for (k...) { r = b[k][j]; for (i...) c[i][j] += a[i][k] * r; }
//   a column-wise 1 + b fixed 0 + c column-wise 1 = 2.0
```
*Misses per inner-loop iteration with 64-byte lines, large n. jik matches ijk, ikj matches kij, kji matches jki.*

**Animation: Misses per inner-loop iteration by loop order**
1. CMU's slides assume 32-byte blocks (4 doubles), so a row-wise stream costs 0.25 per iteration: 1.25, 0.5 and 2.0.
2. With 64-byte lines a row-wise stream costs 0.125: 1.125, 0.25 and 2.0. An LRU simulation (n = 64, a 4-line cache) gives 1.141, 0.266 and 2.016; the extra 1/64 is the fixed element.

The prediction holds on real hardware. On the ARM processor from lesson 6 (shared with other jobs, `-O2` with auto-vectorization turned off so the loops stay scalar, n = 1024, median of 3 runs): jki took 5.20 s, ijk 1.74 s (runs ranged 1.36 to 1.88 s) and kij 0.27 s. The ranking matches the miss counts, and jki is 19 times slower than kij for identical arithmetic.

kij still sweeps all of c through the cache once for every k, though: n passes over n^2 values, each evicted long before the next pass. Blocking attacks that.

**Blocking** (or **tiling**) splits each matrix into B x B tiles and multiplies tile by tile, so a small working set is reused many times while it is cached. CMU's count, for a cache of C doubles much smaller than a row, with 8 doubles per line:

- **Unblocked** (ijk): each element of c needs a row of a (n/8 misses) and a column of b (n misses): 9n/8 per element, (9/8) n^3 in all.
- **Blocked**: loading one tile costs B^2/8 misses. One tile of c needs a row of n/B tiles of a and a column of n/B tiles of b: nB/4 misses. There are (n/B)^2 tiles of c: n^3/(4B) in all.

This holds only while three tiles fit at once, $3B^2 < C$, so CMU's advice is the largest B within that limit.

$$
\underbrace{\tfrac{9}{8}\,n^3}_{\text{no blocking}} \quad\text{vs}\quad \underbrace{\frac{n^3}{4B}}_{\text{blocked}}, \qquad 3B^2 < C
$$
*Ratio 9/8 x 4B = 4.5B. C is the cache size counted in doubles.*

**Animation: Tiles in cache while computing one tile of C (n = 4B)**
1. Each matrix is 4 x 4 tiles. To build C tile (0,0) start with A(0,0) times B(0,0): three tiles, 3B^2 doubles, are live in cache.
2. Next k-block: A(0,1) times B(1,0), added into the same C tile, which stays in cache. Each loaded tile is used B times per element before it leaves.
3. A(0,2) times B(2,0). Only one tile of A and one of B are new, at B^2/8 misses each.
4. A(0,3) times B(3,0) finishes C(0,0): a row of 4 A tiles and a column of 4 B tiles, 2n/B tile loads. Repeat for all 16 C tiles: n^3/(4B) misses.

A worked example, computed by script. A 32 KB L1d holds 32,768 / 8 = 4096 doubles, so $3B^2 < 4096$ gives B < 36.9. Take B = 32 and n = 1024:

- unblocked: (9/8) x 1024^3 = **1,207,959,552** misses
- blocked: 1024^3 / (4 x 32) = **8,388,608** misses

That is a 144 times reduction in the model (4.5 x 32). The model counts L1d misses only and assumes nothing else gets in the way.

```
for (ii = 0; ii < N; ii += BS)          // tile row of C and A
  for (kk = 0; kk < N; kk += BS)        // tile column of A, tile row of B
    for (jj = 0; jj < N; jj += BS)      // tile column of B and C
      for (i = ii; i < ii + BS; i++)
        for (k = kk; k < kk + BS; k++) {
          double r = a[i][k];           // kij order inside a tile
          for (j = jj; j < jj + BS; j++)
            c[i][j] += r * b[k][j];
        }
```
*The blocked loop used for the measurements in this lesson, with tile size BS. Its tile order (ii, kk, jj) keeps one A tile while B and C tiles change, unlike the C-tile-first figure above; the miss count is the same, about n^3/(4B).*

**Animation: 1000 x 1000 double matmul on a Core 2 (Drepper)**
1. The textbook triple loop, 16.77 billion cycles. Its inner loop strides 8000 bytes through mul2.
2. Transposing mul2 first makes every inner-loop read stride 1: 23.4% of the original cycles, copy included.
3. Blocking without the copy: tiles of 8 x 8 doubles (one line wide) so every byte of a fetched line is used before eviction: 17.3%.
4. Adding SSE2 vector instructions to the blocked code: 9.5% of the original, about 10.6 x faster overall, from 318 MFLOPS to 3.35 GFLOPS by Drepper's count.

Real gains are far smaller than 144 times. In Drepper's study the tiles were one line wide (64 / 8 = 8 doubles), far below the capacity bound. The last bar adds SSE2 vector instructions, which work on two doubles at once; Drepper counts the result as going from 318 MFLOPS to 3.35 GFLOPS (millions and billions of floating-point operations per second). Vector code is the *SIMD* course's subject.

The model leaves out prefetching, which already hides much of a row-wise stream, TLB misses, and conflicts. Conflicts are the subtle one.

Monica Lam, Edward Rothberg and Michael Wolf (1991) modeled and simulated blocked algorithms and found cache interference "highly sensitive to the stride of data accesses and the size of the blocks". The rows of a tile are n elements apart; when n is a power of two, they map to the same few sets (lesson 3) and a tile evicts itself, which they call **self interference**.

Their conclusion: "the conventional wisdom of trying to use the entire cache, or even a fixed fraction of the cache, is incorrect". In their model of a 1K-word cache, a block filling the whole cache had more than 10 times the optimal miss rate, and the best blocking factors used only 6% to 14% of it. On a DECstation 3100, a 56 x 56 block on a 300 x 300 matrix ran twice as fast as on a 293 x 293 one. Remedies: choose B from the matrix size, or copy each tile into a contiguous buffer.

The same machine shows both effects (median of 3 runs, same build). At n = 1024, blocked with BS = 32 took 0.285 s against kij's 0.273 s: no gain. At n = 2048, where a row is exactly 16 KB, blocked took 2.89 s against kij's 2.19 s, slower. Padding each row to 2064 doubles brought blocked down to 2.27 s (kij 2.09 s).

Two readings. The kij order already streams b and c in address order, which the prefetcher follows, and a 16 MB L2 holds a lot, so this scalar loop gained nothing; blocking pays where memory traffic is the limit, as in Drepper's Core 2 bars. And the power-of-two row stride hurt the tile until the rows were padded, as self interference predicts. No counters were read (not run here), so that cause is inferred, not measured.

Real libraries tile for more than one level: BLAS libraries such as OpenBLAS, BLIS, Intel oneMKL and Apple Accelerate do this for you, and the GotoBLAS design behind OpenBLAS and BLIS copies (packs) each tile into a contiguous buffer. Lam, Rothberg and Wolf note that blocking applies to any and multiple levels of the hierarchy, from virtual memory and caches down to vector and scalar registers; Intel's manual suggests blocking for L2 on Skylake server, and Apple's sysctl documentation points to the L2 size for cache blocking.

The alternative is **cache-oblivious** recursion: split each matrix into four quadrants and do 8 half-size multiplications, recursing until the pieces are small (algorithmica stops at 32 x 32). With no tile size to tune, it moves $O(n^3 / (L\sqrt{M}))$ lines for a cache of M elements and L elements per line, at every level at once.

> **warn:** "Use the biggest tile that fits" is a misconception. The capacity bound $3B^2 < C$ is an upper limit, not a target: tiles of a power-of-two-strided matrix conflict with themselves in a low-associativity cache, and Lam et al. found the best tiles far smaller than the cache. Measure a few sizes, or copy tiles to contiguous buffers.

> **key:** Fix the loop order first (stride 1 in the inner loop), then block so each tile is reused while cached. Size tiles from the cache you target, below the capacity bound, and check the result on your machine.

**Quiz:** An L1d is 48 KB. Using CMU's rule that three B x B tiles of doubles must fit, what is the largest integer tile size B?
A. 45
B. 48
C. 64
D. 36

*Answer:* A. 45. 48 KB = 49,152 bytes = 6144 doubles, so 3B^2 < 6144 gives B < 45.25. B = 45 needs 3 x 45^2 x 8 = 48,600 bytes, which fits; B = 46 needs 50,784, which does not. 36 is the bound for a 32 KB L1d, and 64 ignores that three tiles must fit.

**Quiz:** With 64-byte lines and large n, which loop order of the unblocked multiply has the fewest misses per inner-loop iteration, and why?
A. ijk, because the sum stays in a register
B. jki, because b[k][j] is fixed in the inner loop
C. kij, because b and c are both read row-wise (0.125 each) and a[i][k] is fixed
D. All orders miss equally, since they do the same arithmetic

*Answer:* C. kij, because b and c are both read row-wise (0.125 each) and a[i][k] is fixed. kij's inner loop runs over j: b[k][j] and c[i][j] are stride 1 and a[i][k] is fixed, 0.25 in total. ijk keeps c in a register but walks b down a column (1.125); jki walks both a and c down columns (2.0). Same arithmetic, up to 8 times the misses.

**Quiz:** A blocked multiply on 512 x 512 doubles (each row exactly 4 KB) targets a 32 KB, 8-way L1d with 64-byte lines, using B = 32. Three 32 x 32 tiles take 24 KB, which fits, yet the tiles keep missing. What is the most likely explanation?
A. 24 KB does not really fit, because the L1d also holds instructions
B. Rows 4 KB apart map to the same L1d sets, so the 32 rows of a tile compete for 8 ways: self interference
C. Larger tiles always add loop overhead that outweighs any cache effect
D. The L1d is write-through, so tiles cannot stay in it

*Answer:* B. Rows 4 KB apart map to the same L1d sets, so the 32 rows of a tile compete for 8 ways: self interference. In this L1d, addresses 4096 bytes apart share a set (lessons 3 and 4). Each tile row is 32 doubles, 4 lines, so a tile puts 32 lines into each of just 4 sets that hold 8 lines each, and it evicts itself. Instructions live in the separate L1i. Padding rows (say to 520 doubles) or copying the tile to a contiguous buffer fixes it.

## Sources

- [Drepper: What Every Programmer Should Know About Memory (PDF)](https://www.akkadia.org/drepper/cpumemory.pdf)
- [Drepper: Memory part 2, CPU caches (LWN)](https://lwn.net/Articles/252125/)
- [CMU 15-213: Cache Memories (lecture slides)](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/12-cache-memories.pdf)
- [CMU 15-213: The Memory Hierarchy (lecture slides)](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/11-memory-hierarchy.pdf)
- [Linux ABI: /sys/devices/system/cpu cache attributes](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-devices-system-cpu)
- [lscpu(1) man page](https://man7.org/linux/man-pages/man1/lscpu.1.html)
- [perf-list(1) man page](https://man7.org/linux/man-pages/man1/perf-list.1.html)
- [perf-stat(1) man page](https://man7.org/linux/man-pages/man1/perf-stat.1.html)
- [CMU 15-213: Virtual Memory Systems (lecture slides)](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/18-vm-systems.pdf)
- [Lam, Rothberg, Wolf: The Cache Performance and Optimization of Blocked Algorithms (ASPLOS 1991)](https://suif.stanford.edu/papers/lam-asplos91.pdf)
- [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://cdrdv2.intel.com/v1/dl/getContent/671488)
- [Henry Wong: Intel Ivy Bridge Cache Replacement Policy](https://blog.stuffedcow.net/2013/01/ivb-cache-replacement/)
- [Algorithmica: Memory Latency](https://en.algorithmica.org/hpc/cpu-cache/latency/)
- [Algorithmica: Cache-Oblivious Algorithms](https://en.algorithmica.org/hpc/external-memory/oblivious/)
- [Apple: Determining system capabilities (sysctl hw keys)](https://developer.apple.com/documentation/kernel/1387446-sysctlbyname/determining_system_capabilities)
- [Fisher-Yates shuffle: Sattolo's algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)
