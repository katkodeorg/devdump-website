# Microbenchmarking pitfalls: when the number lies

Why tiny benchmarks report impossible or misleading times: dead code, folding and hoisting, timer limits, latency versus throughput, warm caches, noise, and layout or JIT bias, with a full lab.

Performance · Core · 8 lessons · about 118 minutes · https://devdump.katkode.com/courses/microbenchmarking-pitfalls

Why it matters: Most benchmark traps come from the optimizer and warm vs cold caches.

Prerequisites: [Compilers and optimization levels (-O2, LTO, inlining)](https://devdump.katkode.com/courses/compiler-optimization-levels.md), [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md)

## What you will learn

- Explain how dead-code elimination, constant folding and loop hoisting make a benchmark time nothing
- Use DoNotOptimize and ClobberMemory correctly and spot a hoisted or folded benchmark
- Measure a clock's latency and granularity and compute how long a timed batch must be
- Tell whether a loop measures latency or throughput, and write the version the program needs
- Predict how working set size, warm caches and a trained branch predictor change a measured time
- Compute a 95% confidence interval from repeated runs and choose an estimator for the noise
- Explain measurement bias from memory layout and JIT profiles, and how randomization and forks counter it
- Build a benchmark end to end: size sweep, assembly check, interleaved repetitions and a layout check

## Lesson 1: When the optimizer deletes the code you meant to time

A **microbenchmark** times a tiny piece of code, such as one function call or one hash lookup, by running it many times in a loop and dividing the elapsed time by the number of runs. It is the right tool for questions like "is this division slower than that multiply?".

The trap: the benchmark is compiled by the same optimizer you met in the prerequisite course. That optimizer is allowed to rewrite your loop in any way that keeps the program's *visible* behavior the same. A timing loop whose result nobody reads has no visible behavior at all.

```
#include <chrono>
static int compute(int d) {
  for (int c = 0; c < 10; c++) d = d * d / 42;
  return d;
}
void bench_wrong(int x, long n) {
  auto t0 = std::chrono::steady_clock::now();
  for (long i = 0; i < n; i++) compute(x);   // result ignored
  auto t1 = std::chrono::steady_clock::now();
  // report (t1 - t0) / n as "ns per call"
}
```
*A naive benchmark. compute squares d and divides by 42, ten times in a row.*

**Predict:** Compile this with `clang++ -O2` and run it with n = 100 million on a laptop. Ten multiply-and-divide steps per call. Roughly what does it report per call?

*Answer:* About **0.000 ns** per call (median of 5 runs). Not fast: zero. The compiler removed the whole loop, so the timer measured two back-to-back clock reads. A result of zero, or far below what the hardware can do for this work, means you measured nothing.

**Animation: How -O2 turns bench_wrong into a single ret**
1. As written: n calls to compute, each doing ten multiplies and ten divides. This is the work you think you are timing.
2. Step 1, inlining: compute is static and tiny, so its body is copied into the loop. The call disappears and the optimizer now sees the whole computation in one function.
3. Step 2, dead-code elimination: d is never stored, returned or printed, and the arithmetic has no side effects. Code whose result is unused is dead, so it is deleted.
4. Step 3, an empty loop has no effect either, so it goes too. The x86-64 output for the loop function is literally one ret (return to the caller) instruction; only the two clock reads around it remain.

That compiler output is real: clang -O2 for x86-64 compiles `bench_wrong` (with the timer calls moved out) to just `ret`. JMH (Java Microbenchmark Harness, the OpenJDK project's tool for timing Java code) opens its dead-code sample the same way: "The downfall of many benchmarks is Dead-Code Elimination (DCE)".

The sibling trap is **constant folding**: if the inputs are known at compile time, the optimizer computes the answer itself. Write `s += compute(42)` instead and clang notices that 42 x 42 / 42 = 42, so every call returns 42. The whole loop becomes `imul ecx, edi, 42`: `imul` is the x86 integer multiply instruction, so this is one multiply of n (in register edi) by 42.

```
int bench_fold(long n) {
  int s = 0;
  for (long i = 0; i < n; i++) s += compute(42);
  return s;
}
// clang -O2, x86-64:
//   imul  ecx, edi, 42   ; s = 42 * n
//   xor   eax, eax
//   test  rdi, rdi
//   cmovg eax, ecx       ; 0 if n <= 0
//   ret
```
*The result is used, so nothing is dead, but a known input let the compiler skip every call.*

In Java the input usually lives in a JMH **state object**: a class marked `@State` whose fields hold the benchmark's inputs. JMH creates it and passes it to the benchmark method, so the optimizer cannot assume what the fields hold. A field declared `final` and set to a constant is different: Java treats it like a literal, so it can be folded just like `compute(42)`.

> **warn:** Misconception: "returning or summing the result is enough". Using the output defeats dead-code elimination, but not constant folding. The input must also come from somewhere the compiler cannot see through. JMH's constant-folding sample says to read inputs from non-final fields of a state object, and warns against making them `final` even when your IDE suggests it.

> **key:** A benchmark measures real work only if (1) its result is observably consumed and (2) its inputs are unknown at compile time. A time per operation below what the hardware can do for that operation is proof that one of these failed. Below one cycle is not proof on its own: a core can finish several cheap independent operations per cycle (lesson 5).

**Quiz:** A colleague's benchmark reports 0.25 ns per call for a function that parses a 40-byte string. What is the most likely explanation?
A. The compiler removed or folded the work, so the loop no longer parses anything
B. The parser is vectorized and handles many bytes per cycle
C. The timer has 1 ns resolution, so the number is rounded down
D. The string fits in L1 cache, so parsing is nearly free

*Answer:* A. The compiler removed or folded the work, so the loop no longer parses anything. Parsing 40 bytes cannot finish in about one clock cycle, even with vector instructions and a warm L1 cache. Timer resolution is not the issue either: the total time is divided by many iterations. An impossible per-call time almost always means the result was unused (dead code) or the input was a compile-time constant (folding).

**Quiz:** Which change alone stops clang from folding `bench_fold` into one multiply?
A. Returning s from the function
B. Marking compute as inline
C. Passing the input as a function parameter whose value the compiler cannot see, instead of the literal 42
D. Increasing n to 10 billion

*Answer:* C. Passing the input as a function parameter whose value the compiler cannot see, instead of the literal 42. bench_fold already returns s, and that did not help: folding needs only that the input be known. An inline hint changes nothing (compute was already inlined). A larger n changes the multiply, not the strategy. An unknown input stops the folding, but clang still runs compute once before the loop and multiplies by n (hoisting, next lesson).

## Lesson 2: DoNotOptimize, loop hoisting and who owns the loop

Benchmark libraries give you tools to make work observable without adding real cost. In Google Benchmark (Google's open-source C++ microbenchmark library), `benchmark::DoNotOptimize(v)` is an empty inline assembly statement. The compiler cannot look inside asm, so it must assume the asm reads `v`, may change it, and (because of the `"memory"` clobber, the part of an asm statement that lists what it may overwrite) may read or write any memory. No machine instruction is emitted; only the optimizer's knowledge is erased. JMH's equivalent is a **Blackhole**: an object JMH passes to your method whose `consume(v)` pretends to use any value you hand it.

```
template <class T>
inline __attribute__((always_inline)) void DoNotOptimize(T& v) {
  // Emits no instruction. Tells the compiler: this asm may read and
  // overwrite v, and may read or write any memory.
  asm volatile("" : "+r,m"(v) : : "memory");
}
```
*Simplified from Google Benchmark's utils.h (clang branch). The real header has overloads for const values, large types and MSVC (Microsoft's C++ compiler).*

**Predict:** You fix the lesson 1 benchmark by adding only `int r = compute(x); DoNotOptimize(r);` inside the loop, with x a function parameter. Does it now time ten multiply-divide steps per iteration?

*Answer:* No. It reports about **0.231 ns** per iteration, versus **3.12 ns** for a correct version (medians of 5 runs on an arm64 CPU). The result is consumed, but x never changes inside the loop, so compute(x) is **loop-invariant**: the compiler computes it once before the loop (loop-invariant code motion, or hoisting) and the loop only stores the same r n times. The x86-64 output shows all ten steps above the loop label, and a loop body of one store. Each step is the square plus a multiply and a shift: clang replaces a divide by the constant 42 with a multiply by a precomputed reciprocal plus a shift, which is cheaper than a divide.

**Animation: Same function, three benchmarks (measured)**
1. Dead code: the loop was deleted, so the measured time per iteration rounds to 0.000 ns.
2. DoNotOptimize(r) only: the work was hoisted out of the loop. 0.231 ns is the cost of a store plus the loop counter, not of compute.
3. x and r escaped: compute really runs, 3.12 ns, 13.5 times the hoisted number. Calls do not depend on each other and overlap, so this is throughput, not one call's latency (lesson 5). arm64, clang -O2.

**Animation: What each DoNotOptimize forbids**
1. x is an ordinary local initialized to 41. Without help, the compiler knows its value at every point in the function.
2. Inside the harness loop, DoNotOptimize(x) claims an unknown asm read and rewrote x. From here on the compiler must treat x as an unknown value in a register or memory.
3. compute(x) now has an unknown input, so it can neither be folded to a constant nor hoisted above the loop: the previous iteration's asm might have changed x.
4. DoNotOptimize(r) claims the asm reads r, so r is live and the ten steps that produce it cannot be deleted as dead code.
5. The harness repeats the body for as many iterations as it decides (next figure) and divides the elapsed time by that count.

Two more rules from the Google Benchmark user guide:

- `DoNotOptimize(expr)` "does not prevent optimizations on `<expr>` in any way". `DoNotOptimize(foo(0))` can still become `DoNotOptimize(42)`. Store the result in a local, and escape the inputs too: to **escape** a value is to pass it to `DoNotOptimize`, so the compiler must assume unknown code saw it and may have changed it.
- `ClobberMemory()` forces pending writes to memory to happen. It acts as a compiler-only barrier, a point the compiler may not move memory reads or writes across (no instruction is emitted, so the CPU is not affected): without it, a `v.push_back(42)` into a vector nobody reads could be removed. Memory owned by a local object must first be escaped with `DoNotOptimize` on its pointer.

**Who owns the loop.** Writing your own repeat loop inside a benchmark (call the function 1000 times, divide by 1000) hands the optimizer a loop it can merge. In Java the optimizer is the JIT (just-in-time compiler), which compiles hot methods to machine code while the program runs. JMH's loops sample does exactly this with `s += x + y` and shows the reported cost per addition falling as the repeat count grows, eventually to "1/20 ns, well beyond what hardware can actually do". In C the same thing happens: clang compiles a `reps` loop of `s += x + y` into one `lea` (load effective address, an address-arithmetic instruction compilers also use for cheap adds) and one `imul`, computing (x + y) x reps with no loop at all.

JMH owns the loop for you: it calls your `@Benchmark` method from its own timed loop. If one call really performs several operations, the `@OperationsPerInvocation` annotation tells JMH how many to divide by. In Google Benchmark the `for (auto _ : state)` loop lives in your function, so the compiler sees it: escape inputs and outputs on every iteration.

**Animation: How Google Benchmark grows the iteration count**
1. Simplified model: every iteration costs exactly 3 ns. The runner starts with 1 iteration. 3 ns is far below 10% of the 0.5 s default minimum time, so the next try uses 10 times as many.
2. Each try under 50 ms (10% of 0.5 s) multiplies the count by 10. Every try is a full timed batch; only the batch total is divided by the count.
3. 1e8 iterations take 0.3 s: above 10% of the minimum, so the runner extrapolates instead: multiplier = 0.5 x 1.4 / 0.3 = 2.33 (the 0.7 s target over the 0.3 s measured), aiming 40% past the minimum time.
4. 2.33e8 iterations take 0.7 s, at least 0.5 s, so this batch is reported. Total time spent getting there: 1.03 s. Rule read from benchmark_runner.cc; the minimum time is set with --benchmark_min_time.

> **tip:** Read the assembly of anything surprising. `objdump -d` (disassembles a compiled binary), `perf annotate` (Linux perf's view of time spent per instruction) or Compiler Explorer (the godbolt.org website that shows a compiler's assembly as you type) will show in a minute whether your work is inside the timed loop, above it, or gone. It is how the hoisting bug above was found.

**Quiz:** A Google Benchmark loop does `auto h = hash(key); benchmark::DoNotOptimize(h);` where key is a std::string built once before the loop. The result looks too fast. What is the most likely fix?
A. Add benchmark::ClobberMemory() after the hash
B. Call DoNotOptimize on key (or its data) inside the loop as well, so the hash cannot be hoisted
C. Wrap the call in your own loop of 1000 and divide by 1000
D. Run with --benchmark_repetitions=10

*Answer:* B. Call DoNotOptimize on key (or its data) inside the loop as well, so the hash cannot be hoisted. The output is consumed, but the input never changes, so hash(key) is loop-invariant and may be computed once. Escaping the input each iteration forces recomputation. ClobberMemory only flushes pending stores; an inner loop gives the optimizer more to merge; repetitions repeat the same wrong number.

**Quiz:** Why does JMH discourage writing your own repeat loop inside a @Benchmark method?
A. Loops in Java cannot be JIT compiled
B. JMH cannot count loop iterations, so the result is reported per call instead of per operation
C. Loops prevent the method from being inlined into the harness
D. The optimizer can unroll the loop and hoist or merge the repeated operation, so cost per operation shrinks with the repeat count

*Answer:* D. The optimizer can unroll the loop and hoist or merge the repeated operation, so cost per operation shrinks with the repeat count. JMHSample_11_Loops shows the perceived per-operation cost falling as the repeat count grows, to about 1/20 ns per addition, because the loop is unrolled and pipelined and the operation is hoisted. @OperationsPerInvocation does the division correctly; the measured code is what is wrong.

## Lesson 3: Clocks and timers: what one reading can resolve

Suppose the function you want to time takes 3 ns, and the clock you read costs 12 ns per call and only moves forward in steps of 42 ns. Read the clock, call the function once, read it again: the difference is either 0 or 42 ns, and the reads themselves cost more than the work. One reading cannot see a 3 ns event.

That is why every harness in the last lesson timed a **batch** of iterations and divided. This lesson measures how big the batch has to be, and which clock to read.

Aleksey Shipilev's [Nanotrusting the Nanotime](https://shipilev.net/blog/2014/nanotrusting-nanotime/) names the two properties of a timer that matter:

- **Latency**: "the amount of time we spend in nanoTime call", the cost of one clock read.
- **Granularity**: "the minimum difference we get between consecutive nanoTime calls", the smallest step the clock can show.

On Shipilev's Linux machine, Java's System.nanoTime measured 25.5 ns latency and 26.3 ns granularity, and the post sums it up as "you are unable to get a direct measurement of anything shorter than 30 ns". On Mac OS X 10.9 the same call had about 1 microsecond granularity, "because we use the microsecond-precision OS call".

```
#include <time.h>
#include <stdint.h>
static uint64_t now(void) {
  struct timespec t; clock_gettime(CLOCK_MONOTONIC_RAW, &t);
  return (uint64_t)t.tv_sec * 1000000000u + t.tv_nsec;
}
// latency: time 10 million back-to-back reads, divide
uint64_t t0 = now(), sink = 0;
for (int i = 0; i < 10000000; i++) sink += now();
double latency_ns = (now() - t0) / 1e7;
// granularity: smallest nonzero step between consecutive reads
uint64_t prev = now(), step = UINT64_MAX;
for (int i = 0; i < 10000000; i++) {
  uint64_t c = now();
  if (c != prev) { if (c - prev < step) step = c - prev; prev = c; }
}
```
*The core of the probe used for this lesson (the full program also tries the other clocks below and prints sink so the reads cannot be deleted).*

```
clock (macOS, arm64)              latency  smallest step
clock_gettime(CLOCK_MONOTONIC)     16.0 ns  1000 ns
clock_gettime(CLOCK_MONOTONIC_RAW) 12.9 ns    41 ns
std::chrono::steady_clock          11.8 ns    41 ns
mach_absolute_time                  4.0 ns    41.67 ns (1 tick)

clock_getres(CLOCK_MONOTONIC)     = 1000 ns
clock_getres(CLOCK_MONOTONIC_RAW) = 42 ns
mach_timebase_info                = 125/3 ns per tick
```
*Measured with macOS on arm64, 3 runs (CLOCK_MONOTONIC 8 runs, 15.5 to 18.1 ns). Latencies varied by under 1 ns between runs except where noted; steps were identical in every run. 125/3 ns per tick is a 24 MHz counter.*

> **warn:** Misconception: "the clock returns nanoseconds, so it has nanosecond resolution". The unit is not the step. In the table, CLOCK_MONOTONIC reports nanoseconds but moves in 1 microsecond steps, and every other clock tried moves in steps of about 42 ns. Ask with `clock_getres`, then measure the step yourself as above.

**Animation: One timed call versus a timed batch (measured costs)**
1. One timed call: read the clock (about 12 ns), run the 3 ns function, read again. The two reads cost eight times the work they surround.
2. Add the ticks: the clock only advances every 41.7 ns. Both reads usually land in the same tick, so the measured duration is 0; sometimes they straddle a tick edge and it is 41.7 ns.
3. A batch: two reads around 30 calls. Reads are 24 of 114 ns, and a tick can still add 41.7 ns to 90 ns of work. At about 1,400 calls (4.2 microseconds) both errors fall to about 1%.

**Predict:** Time the 3.1 ns `compute` call of the last lesson one call at a time with `steady_clock` (read, call, read), 5 million times, and average the differences. What does it report, and how many of the differences are exactly 0?

*Answer:* About **12.1 ns** per call (11.9 to 12.4 ns over 5 runs), and **70 to 72%** of the readings are 0. Rounding errors partly cancel over millions of readings, so what is left is mostly the cost of one clock read (about 12 ns) added to every call. The batched benchmark of the same code reports 3.1 ns.

$$
T_{\text{batch}} \ge 100\,\delta, \qquad n \ge \frac{100\,\delta}{t_{\text{op}}}
$$
*To keep the timer's error under 1%, the timed batch must last at least 100 times the larger of its latency and granularity, delta. With t_op the time of one operation, that sets the number of operations n per batch.*

Worked numbers. With Shipilev's Linux timer, delta is about 26 ns (the larger of 25.5 and 26.3), so a batch must last 100 x 26 ns = 2.6 microseconds: for a 3 ns operation, 2600 / 3 = about 870 calls. With the 41.7 ns macOS tick measured earlier, 100 x 41.7 ns = 4.17 microseconds, or about 1,390 calls of 3 ns.

Harnesses automate this. Google Benchmark grows the iteration count until a batch lasts at least its minimum time, 0.5 s by default (lesson 2), about 12 million times that tick. Hand-written timing loops are where batches end up too short.

**Which clock.** Per the Linux clock_gettime(2) man page, `CLOCK_REALTIME` is wall-clock time and "is affected by discontinuous jumps in the system time (e.g., if the system administrator manually changes the clock)" and by NTP (Network Time Protocol, which keeps clocks in sync over the network) adjustments, so a duration measured with it can even be negative. `CLOCK_MONOTONIC` "is not affected by discontinuous jumps" but is still slewed by NTP frequency adjustments; `CLOCK_MONOTONIC_RAW` is not. `CLOCK_PROCESS_CPUTIME_ID` and `CLOCK_THREAD_CPUTIME_ID` count CPU time consumed by the process or the thread, not elapsed time: time spent blocked or descheduled is missing.

Google Benchmark prints both: the **Time** column is wall time and **CPU** is CPU time, which by default "only measures the time spent by the main thread". For code that starts its own threads the CPU column may be anywhere from near zero to the full single-thread time, so the guide recommends `->UseRealTime()` to compare by wall clock. A benchmark that sleeps or waits on I/O shows the same gap, because CPU time does not count waiting. `->UseManualTime()` with `state.SetIterationTime()` lets you supply the time yourself, for example from GPU timers.

**rdtsc on x86.** On x86 CPUs with the constant_tsc feature (the Linux kernel docs: "The TSC rate is unchanged with P-states", the frequency and voltage levels a core switches between), the time-stamp counter read by `rdtsc` ticks at a fixed rate, so when the core runs above or below that rate its ticks are not core cycles; hardware-performance-counters covers counting real cycles. And `rdtsc` "is not a serializing instruction": earlier instructions may still be running and later ones may start before it, so timed regions are fenced with `lfence` or use `rdtscp`, which waits for earlier instructions but not later ones. Not measured for this course, because rdtsc is an x86 instruction.

**The empty-loop baseline.** An old trick is to time an empty loop and subtract it, to remove loop and timer overhead. It is fragile: the optimizer can delete the empty loop entirely (lesson 1), and in the real loop the overhead instructions overlap with the work on an out-of-order core (lesson 5), so the two costs do not add. Make the batch long enough that overhead does not matter instead.

> **key:** Know your clock: measure its latency and its step. A timed region must be about 100 times longer than both to be accurate to 1%, so time batches, and pick a monotonic clock for elapsed time.

**Quiz:** Your timer has 25 ns latency and 25 ns granularity. You want timer error under 1% when timing an operation of about 5 ns. What is the smallest batch that works?
A. 1 call per reading, averaged over a million readings
B. 100 calls per reading
C. 500 calls per reading
D. 5 calls per reading, since 5 x 5 ns covers one tick

*Answer:* C. 500 calls per reading. The batch must last at least 100 x 25 ns = 2.5 microseconds, which is 2500 / 5 = 500 calls. One tick (5 calls) leaves errors of the order of 100%. Averaging single-call readings still adds the read cost to every call, as the predict above showed.

**Quiz:** A harness times each of 1 million calls individually with a clock of 20 ns latency and sums the results. It reports 23 ns per call. What does that number mostly measure?
A. The clock reads and their rounding, plus a little work
B. The function's latency, since each call is timed alone
C. The function's throughput
D. Cache misses caused by the clock

*Answer:* A. The clock reads and their rounding, plus a little work. Each reading includes about one clock read of overhead and is rounded to the clock's step, so with work of a few ns the sum is dominated by timer cost. Timing a batch of thousands of calls between two reads makes that overhead negligible.

## Lesson 4: Warm caches in the benchmark, cold caches in production

Recall from the cache hierarchy course: a load is fast when its cache line is already in a nearby cache and slow when it must come from DRAM. A microbenchmark runs the same code on the same data millions of times in a row. After the first iteration, everything it touches, code and data, sits in the fastest cache that can hold it, and the branch predictor has seen the same path over and over.

In a real program, the function runs between other work that evicts its data. So the benchmark answers "how fast is this when everything is hot?", which may not be the question you have.

Ulrich Drepper's [What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) quotes the access costs Intel lists for a Pentium M: about 3 cycles for L1d, 14 for L2 and 240 for main memory. Old numbers, but the ratios (L1 to DRAM is around two orders of magnitude) still describe modern chips. The figure below turns them into a simplified model of average cost per random access as the **working set** (bytes the loop touches repeatedly) grows.

$$
\bar t(W) = 3\,\min\left(1,\tfrac{C_1}{W}\right) + 14\left[\min\left(1,\tfrac{C_2}{W}\right)-\min\left(1,\tfrac{C_1}{W}\right)\right] + 240\left[1-\min\left(1,\tfrac{C_2}{W}\right)\right]
$$
*Average cycles per uniformly random access to a working set of W bytes, with an L1 of C1 and an L2 of C2 bytes, a cache of size C serving a fraction C/W of accesses. Simplified: ignores associativity, prefetching and TLB misses.*

Read it term by term. A cache of C bytes holds a fraction C/W of a working set accessed at random, so that fraction of accesses hit it. The L1 serves min(1, C1/W) of accesses at 3 cycles, the L2 serves the extra share it holds beyond the L1 at 14 cycles, and the rest go to memory at 240. Example: a 256 KB table with a 32 KB L1 and a 1 MB L2. The L1 serves 32/256 = 0.125 of accesses, the L2 holds the whole table and serves the other 0.875, so the average is 0.125 x 3 + 0.875 x 14 = 12.6 cycles.

**Animation: Cost per access vs working set (simplified model)**
1. With a 32 KB L1 and 1 MB L2, a 16 KB table costs 3 cycles per access, a 256 KB table 12.6 and a 4 MB table 183. Same code, about 60 times slower, purely from size.
2. Grow the L2 to 4 MB: the cliff moves right. A benchmark tuned on one machine can sit on the flat part there and on the cliff on your production CPU.
3. Back to 1 MB L2. A benchmark that tests only one input size picks one point on this curve, usually the cheapest, because test inputs tend to be small.

**Predict:** You benchmark a lookup into an 8 KB table, 1000 lookups per iteration. In production the table is touched once per request, after other work has evicted it from every cache. Using the model's costs, how far off is the benchmark?

*Answer:* Warm: 1000 x 3 = 3000 cycles. Cold, if every lookup misses to DRAM: 1000 x 240 = 240000 cycles, **80 times** more. Reality lands between the two (lookups that share a cache line hit after the first miss, and the hardware overlaps independent misses), but the warm benchmark can be off by an order of magnitude.

Ways to measure the case you care about:

- **Sweep sizes.** Register the benchmark over a range of input sizes (`->Range(8, 8<<20)` in Google Benchmark runs sizes from 8 up to 8 x 2^20, about 8.4 million, stepping by a factor of 8 by default) and plot the result, so you see the cliffs.
- **Make it cold on purpose.** Touch a buffer larger than the last-level cache between iterations. Do that eviction under `state.PauseTiming()`, but note the guide says pausing every iteration is "not recommended, since it has high overhead": batch many operations per pause or subtract a measured baseline.
- **Use realistic inputs.** Random keys, not the same key every time; real string lengths, not one.

Warm-up cuts the other way. The first iterations pay one-time costs: page faults on first touch of new memory (the operating system maps a physical page only when a page is first used), cold instruction caches, and in Java the JIT compiler compiling the method. In the ten repetitions of lesson 2's correct benchmark shown in lesson 6, the first took 3.27 ns and the other nine 3.03 to 3.08 ns. That benchmark touches almost no new memory, so first-touch page faults cannot explain it; which one-time cost did (a core still ramping its clock is one candidate) was not measured and is unknown. Google Benchmark's `--benchmark_min_warmup_time` runs and discards iterations first; its default is 0 seconds, so warm-up is off unless you ask.

**Predict:** Branchy code learns too. A loop sums the elements of a 1,000-int array that are at least 128, with a real branch per element (checked in the assembly). Benchmark it on the same random array every iteration, then cycling through 256 different random arrays. How far apart are the two?

*Answer:* Same array: **518 ns** per call. 256 arrays: **2,279 ns**, 4.4 times slower (medians of 5 runs on an arm64 CPU). Sorted arrays of the same total size took 255 ns, so the gap is not cache misses: the branch predictor learned most of the one repeated 1,000-branch pattern. Sorting a copy of one array each time versus 256 arrays: 4,317 versus 9,697 ns, 2.2 times (no sorted control was run for the sort, so part of that gap may be cache). Why predictors can learn this is taught in branch-prediction-branchless. Vary the inputs.

> **warn:** Misconception: "warm-up makes a benchmark more accurate". It makes it measure **steady state**. If your function really runs once per request on cold caches, the warmed number is precise and wrong. Decide which regime production is in, then measure that one.

> **key:** A microbenchmark's working set and access pattern are part of the experiment. Report them next to the time, and sweep the size if the code's data can be large.

**Quiz:** A new hash map is 2x faster than the old one in a benchmark with 1000 keys, but the service using 50 million keys sees no gain. What is the most plausible reason?
A. At 1000 keys both maps fit in cache, so the benchmark measured hashing and probing on hot data; at 50 million keys both are dominated by cache misses to DRAM
B. The benchmark forgot DoNotOptimize
C. The service has more threads
D. Hash maps are O(1), so size cannot matter

*Answer:* A. At 1000 keys both maps fit in cache, so the benchmark measured hashing and probing on hot data; at 50 million keys both are dominated by cache misses to DRAM. A small key set keeps the whole table in L1 or L2, where instruction counts dominate. A huge table makes nearly every probe a DRAM miss, and a design that saves instructions but makes as many misses gains little. Big-O hides exactly this constant. Sweep the size before trusting the 2x.

**Quiz:** Which setup best measures a function that in production runs once per request on cold data?
A. Many iterations on one small input with a long warm-up
B. Many iterations, each preceded (outside the timed region) by touching a buffer larger than the last-level cache, with batching to amortize pause overhead
C. One iteration, measured once
D. Many iterations on a single input with ASLR (address space layout randomization) disabled

*Answer:* B. Many iterations, each preceded (outside the timed region) by touching a buffer larger than the last-level cache, with batching to amortize pause overhead. Evicting the caches before each timed call recreates the cold state, and batching keeps the PauseTiming overhead small relative to the work. A long warm-up measures the hot case. A single run is dominated by noise and timer overhead. ASLR, which places the stack, heap and libraries at random addresses on each run, affects layout, not cache warmth.

## Lesson 5: Latency or throughput: what a loop of one operation times

Eight floating-point multiplies, each taking 3 cycles from inputs to result. If each one needs the previous result, they take 8 x 3 = 24 cycles. If they are independent, the core starts a new one every cycle or faster and they finish in about 10. Same instructions, different question, and a loop that repeats one operation answers only one of them.

An **out-of-order core** (one that runs instructions as soon as their inputs are ready, not strictly in program order) overlaps any work that does not depend on unfinished work. So the time per iteration of a benchmark loop depends on whether iterations depend on each other.

Agner Fog's instruction tables define the two numbers:

- **Latency**: "the delay that the instruction generates in a dependency chain", in clock cycles. A loop where each operation consumes the previous result (a **dependency chain**) runs at one latency per operation.
- **Reciprocal throughput**: "the average number of clock cycles per instruction when the instructions are not part of a limiting dependency chain". A value of 0.25 means four can start per cycle. A loop of independent operations runs at this rate.

The two can differ by 10 times or more, so a time per operation means nothing until you know which one the loop measured.

**Animation: One chain versus four chains of a 4-cycle operation**
1. Simplified model: a pipelined unit that accepts one new 4-cycle operation per cycle. One chain: each operation waits for the last, 4 operations in 16 cycles, 4 cycles each. That is latency.
2. Four independent chains: the unit starts one operation per cycle, rotating between chains, so 16 operations finish in 19 cycles. Steady state: 1 cycle per operation, the reciprocal throughput.
3. Two chains would leave the unit idle half the time: 2 operations per 4 cycles, 2 cycles each, neither number. To reach throughput you need at least latency / reciprocal throughput independent chains, here 4.

```
#define R8(s) s s s s s s s s
// latency: each fmul needs the previous x
for (long i = 0; i < N; i++) {
  R8(asm volatile("fmul %d0, %d0, %d1" : "+w"(x) : "w"(k));)
}
// throughput: 8 independent accumulators a..h
for (long i = 0; i < N; i++) {
  asm volatile("fmul %d0, %d0, %d8\n fmul %d1, %d1, %d8\n ..."
               " fmul %d7, %d7, %d8"
               : "+w"(a), "+w"(b), /* ... */ "+w"(h) : "w"(k));
}
// clock estimate: a chain of 64-bit adds, 1 cycle each
R8(asm volatile("add %0, %0, %1" : "+r"(s) : "r"(y));)
```
*Excerpt of the probe (ARM64 inline assembly, so the compiler cannot reorder, merge or vectorize the operations). N is 50 million, 8 operations per iteration; time divided by 8N. Integer divide and square root use the same two shapes.*

**Predict:** On an arm64 CPU, one fmul chain measures 0.658 ns per multiply. Predict the time per multiply with 8 independent accumulators.

*Answer:* **0.090 ns**, 7.3 times faster (medians of 5 runs). The dependent add chain runs at 0.2225 ns per add; an integer add has 1 cycle latency, so the core ran at about 4.49 GHz and the multiply's latency is about 0.658 / 0.2225 = **3 cycles**, while 8 chains reach **0.40 cycles** per multiply. Neither number is "the cost of a multiply": they answer different questions.

**Animation: Dependent chain versus 8 independent chains (measured)**
1. Floating-point multiply: about 3 cycles in a chain, 0.40 with 8 chains. Cycles are ns divided by the add chain's 0.2225 ns. Medians of 5 runs on the same arm64 CPU; run-to-run spread within 5% for every bar.
2. 64-bit unsigned divide, followed by an add to keep the dividend large: 10.0 cycles in a chain (about 9 for the divide), 1.97 with 8 chains.
3. Square root: 12.1 cycles in a chain, 1.97 with 8 chains. A benchmark of independent square roots would report a sixth of the latency.

Compare with published tables. Dougall Johnson's reverse-engineered tables for the Apple M1's performance core (Firestorm) list FMUL at 4 cycles latency and 0.25 reciprocal throughput, UDIV at 7 to 9 and 2, FSQRT at 13 and 2. The divide and square root above agree with them; the multiply does not (3 cycles latency, and about 0.4 per multiply even with 16 chains, not 0.25), and no table for the newer Apple core measured in this lesson was found to check against. Tables are per core, so use one for the core you run on: uops.info and Agner Fog cover x86, where Agner lists MULSD on Skylake at 4 cycles latency and 0.5 reciprocal throughput.

One more measured detail: 4 fmul chains gave 0.74 cycles per multiply and 16 chains 0.38. With fewer chains than latency / reciprocal throughput, the loop measures neither number.

Now look again at lesson 2's "correct" benchmark, 3.12 ns per call. Each iteration escapes the same x, so successive calls of compute do not depend on each other and the core overlaps them. 3.12 ns is a **throughput** figure, even though the ten steps inside one call are a chain. To measure **latency**, make the next input depend on the previous output.

```
// throughput: every call starts from the same x
for (auto _ : state) {
  DoNotOptimize(x); int r = compute(x); DoNotOptimize(r);
}
// latency: the next x is computed from r (values stay in 0..31,
// so d * d / 42 never overflows); Reg is asm volatile("" : "+r"(v))
for (long i = 0; i < N; i++) {
  Reg(x); int r = compute(x); Reg(r);
  x = (r ^ (int)i) & 31;
}
```
*Measured on the same arm64 CPU, 5 runs each: throughput median 3.09 ns (3.06 to 3.12), latency median 16.2 ns (16.1 to 16.4), 5.2 times slower. The assembly is ten rounds of mul, umull, lsr: about 3 + 3 + 1 cycles per round on M1's tables, 72 cycles with the loop's eor and and, 16.0 ns at 4.49 GHz.*

> **warn:** Surprise in these measurements: a latency loop that escaped x with `DoNotOptimize` (a store and a reload of x each iteration) and fed back x = 41 + (r & 1), which is 41 every time, measured 6.0 ns, not 16. The FLOP (False Load Output Predictions) paper (Kim, Chuang, Genkin and Yarom, 2025) shows Apple's M3 and newer CPUs, the family measured in this lesson, have a load value predictor, and a correct guess lets dependent work start early. We did not prove that this is the cause: the same constant-input loop kept in registers gave 16 ns, and the varying-input latency loop shown earlier, routed through memory, gave 9.2 ns.

Memory has the same split. A **pointer chase** (each load's address comes from the previous load) measures load latency; independent loads to addresses known in advance measure bandwidth or how many misses the core keeps in flight. The cache-hierarchy course builds the pointer-chase harness and prefetching-bandwidth-latency measures the independent case; use them rather than a loop that happens to be one or the other.

Which one matters depends on the program. A hash computed on the critical path of each lookup, whose result picks the next memory access, costs its latency. A batch of independent hashes over a column of keys costs its throughput. Benchmark the shape your program has.

**llvm-mca** (LLVM's Machine Code Analyzer) predicts a loop's speed statically from the compiler's model of a core. Its **Block RThroughput** is the reciprocal of "the maximum number of blocks (i.e. iterations) that can be executed per simulated clock cycle in the absence of loop carried dependencies": a throughput bound that ignores chains. Its docs say it does not know "anything about cache hierarchy" and assumes loads hit L1, and the model can simply be wrong for a core.

```
$ llvm-mca -mtriple=x86_64 -mcpu=skylake -iterations=100 chain.s
  4 x  mulsd %xmm1, %xmm0   (one chain)
Total Cycles:      1603     -> 4.0 cycles per mulsd (latency)
Block RThroughput: 2.0      -> 0.5 per mulsd, chain ignored

$ llvm-mca ... indep.s     8 independent mulsd
Total Cycles:      406      -> 0.51 per mulsd

$ llvm-mca -mtriple=aarch64 -mcpu=apple-m5 chain.s   (fmul)
Latency 5, RThroughput 0.50 per fmul in its model
```
*Run here with LLVM 22's llvm-mca (static analysis, no counters; outputs trimmed). On Skylake its simulation matches Agner's 4 and 0.5. Its apple-m5 target reuses LLVM's Cyclone (Apple A7, 2013) model and says 5 and 0.5, while the core measured in this lesson gave about 3 and 0.40: a cross-check, not ground truth.*

> **key:** A loop of independent operations measures throughput; a loop where each operation feeds the next measures latency. Decide which one your program needs, build the loop to match, and label the number.

**Quiz:** A benchmark of independent square roots reports 1.5 cycles each, but the instruction tables list a latency of about 13 cycles. Which is wrong?
A. The benchmark: it must have been folded
B. The tables: latency cannot exceed throughput
C. Neither: 13 is latency, and the benchmark measured reciprocal throughput
D. The clock estimate, because square roots slow the core down

*Answer:* C. Neither: 13 is latency, and the benchmark measured reciprocal throughput. Independent operations overlap in a pipelined unit, so the loop runs at the reciprocal throughput, a few cycles, while a dependency chain would pay the full latency. Both numbers can be correct; they answer different questions.

**Quiz:** You need the cost of a hash that runs once per lookup, and its result selects the next bucket to load. Which benchmark answers that?
A. Hash 1,000 independent keys per iteration and divide by 1,000
B. Feed each hash's output into the next hash's input (or the next lookup), and time the chain
C. Hash one constant key, with DoNotOptimize on the output only
D. Use llvm-mca's Block RThroughput for the hash loop

*Answer:* B. Feed each hash's output into the next hash's input (or the next lookup), and time the chain. On the critical path the next step waits for the hash, so latency is what the program pays. Independent keys overlap and give throughput. A constant key with only the output escaped gets hoisted (lesson 2). Block RThroughput ignores dependency chains by definition.

## Lesson 6: Noise, repetitions and when a difference is real

Run the same correct benchmark twice and you get two different numbers. Google Benchmark's variance guide lists the usual sources: cores that run at different speeds, turbo and boost clocks (bursts above the base clock while power and temperature allow) that change frequency even under the Linux `performance` governor (the kernel policy that sets clock speed; `performance` asks for the highest), context switches and other programs on the same CPU, a hyperthread sibling (SMT, simultaneous multithreading: two hardware threads sharing one core), cache effects from code on other cores, and NUMA (non-uniform memory access: on machines with several processor sockets, memory attached to another socket is slower to reach).

Two jobs follow: shrink the noise, then measure what is left and decide with statistics rather than by eye.

```
sudo cpupower frequency-set --governor performance   # fixed governor
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost  # no boost
taskset -c 2 ./bench --benchmark_repetitions=10          # pin to one CPU
setarch $(uname -m) -R ./bench                          # run without ASLR
```
*Linux commands from Google Benchmark's reducing-variance guide (run as root where noted). taskset pins the run to one core so the scheduler never moves it; setarch -R turns off ASLR. The boost file path depends on the cpufreq driver; LLVM's guide uses intel_pstate/no_turbo on Intel.*

**Animation: Why to interleave runs (simplified model)**
1. Sequential: four runs of A, then four of B. At 8 s the chip gets hot and lowers its clock. Every B run lands in the slow period, so B looks slower even if A and B are identical.
2. Interleaved in a random order: each version gets about half its runs in each period, so the slowdown becomes noise shared by both, instead of a bias against B. Google Benchmark offers this as --benchmark_enable_random_interleaving.

Now the statistics. The prerequisite compiler-optimization-levels summarized repeated runs with a median and IQR; here the goal is a decision. Georges, Buytaert and Eeckhout surveyed Java papers and found that many report the best (fastest) of N runs or a bare mean, and showed that such methods "can be misleading, and can even lead to incorrect conclusions". Their recommendation: take several independent measurements and report the mean with a **confidence interval**, a range that, at a 95% confidence level, is built so that it contains the true mean in 95% of experiments.

$$
\bar x \pm t_{0.975,\,n-1}\,\frac{s}{\sqrt{n}}
$$
*Mean of n runs plus or minus the half-width; s is the sample standard deviation and t comes from Student's t distribution (2.262 for n = 10).*

Where it comes from. The sample standard deviation s measures how far single runs scatter: square each run's distance from the mean, add them up, divide by n minus 1, and take the square root. The mean of n runs scatters less, by a factor of the square root of n, so s over root n (the standard error) is the typical error of the mean. The multiplier t sets the confidence: 95% two-sided leaves 2.5% in each tail, hence the 0.975 point. With many runs that point is 1.96, from the normal distribution; Student's t, with n minus 1 degrees of freedom, is wider for small n because s is itself only an estimate, and gives 2.262 for 10 runs. Lesson run A below: s = 0.073 and n = 10, so 0.073 / 3.162 = 0.0231 and 2.262 x 0.0231 = 0.052, the half-width.

**Animation: Ten repetitions of three benchmarks (measured, ns)**
1. Lesson 2's compute, 10 interleaved runs of 20 million iterations each. A divides by the constant 42, which clang turns into multiply and shift. A copy is identical code under another name. B divides by a runtime k: a real divide.
2. A's first run, 3.27, is the warm-up outlier from lesson 4, kept here to show its cost: without it s would be 0.017, and warm-up runs are normally discarded. Its mean is 3.067 ns with s = 0.073, so the 95% interval is 3.067 plus or minus 0.052: [3.015, 3.119].
3. A copy: mean 3.051, interval [3.026, 3.076]. It overlaps A's interval almost entirely: no evidence of any difference, as expected for identical code.
4. B: mean 5.576, interval [5.530, 5.622]. Far from A's interval: B is clearly slower, about 1.82 times A. A real divide costs more than multiply-and-shift.
5. Best of 10 would say A copy (3.0131) beats A (3.0255) by 0.4%, a confident-looking result for two identical functions. The minimum picks one lucky run and hides the spread.

**Animation: The shape of ten runs (measured, ns)**
1. Histogram of A's ten runs, rounded to 0.01 ns: a tight cluster from 3.03 to 3.08 and one slow run at 3.27. Mean and interval hide this shape; the one outlier is on the slow side, as additive noise predicts.
2. A copy, identical code: a cluster from 3.01 to 3.08 and one run at 3.12. The two shapes overlap; neither has a mode the other lacks.

Is the minimum always wrong, then? Chen and Revels (HPEC 2016) argue the opposite for one case. Sources of noise such as interrupts and other processes "only delay the completion of the original instructions, rather than speed them up", so the fastest run carries the least noise. They found that the median and trimmed mean "still capture bimodality", landing in either mode of a two-humped distribution from one experiment to the next, while the minimum was unimodal in every case they observed. Julia's BenchmarkTools package takes the same view: its [manual](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/) calls the minimum "a robust estimator for the location parameter", and `@btime` prints the minimum.

The condition is that the work itself is deterministic and only noise varies. When the cost really varies (cache state, allocation, garbage collection, I/O), the distribution is the answer and the minimum hides it. And no estimator removes the bias of lesson 7.

**Predict:** The A and A copy example above used the minimum and found a fake 0.4% difference. Does that contradict Chen and Revels?

*Answer:* Not really. The minimum may be a good estimate of each version's location, but a 0.012 ns gap, a sixth of A's standard deviation, means nothing until you know how much the minimum itself moves between repeated experiments, which one set of ten runs cannot tell you. Any estimator needs a measure of its own uncertainty before two versions are compared. The rule is to choose the estimator for the noise model and always show the spread, not to trust a bare difference of two numbers.

**Animation: Interval half-width shrinks like one over root n**
1. With A's spread (s about 0.07 ns), 10 runs give about plus or minus 0.04 ns. Normal approximation (1.96 instead of t), slightly narrow for small n.
2. Halving the noise halves the interval. Quadrupling n only halves it too: reducing noise at the source is usually cheaper than adding runs.

> **warn:** Misconception: "overlapping intervals prove the versions are equal". They show you could not detect a difference at this noise level. A real difference may exist even when two intervals overlap a little; to check, build the interval of the difference itself, or reduce noise and take more runs.

This lesson stops at intervals. Formal tests for two versions (Student's t-test, Mann-Whitney U) and summaries across many benchmarks (geometric means) are taught in oss-performance-prs. Paired tests are covered, for search metrics, in ranking-metrics.

> **key:** Never decide from one run. Repeat and interleave, pick the estimator for the noise model (mean with a confidence interval, median, or the minimum for deterministic work with additive noise), and always show the spread.

**Quiz:** Version X averages 102 ns with 95% interval [98, 106]. Version Y averages 100 ns with interval [97, 103]. What should you conclude?
A. Y is 2% faster; ship it
B. X is faster because its interval is wider
C. Compare the fastest runs instead
D. The data do not show a difference; reduce noise or take more runs before deciding

*Answer:* D. The data do not show a difference; reduce noise or take more runs before deciding. The interval of the difference, about 2 plus or minus 5 ns, contains 0, so a 2 ns gap is within what noise produces. Width says how uncertain the mean is, not which version is faster. The best-of approach is the misleading method that Georges et al. warn against.

**Quiz:** You run 10 repetitions of A, then 10 of B. B's interval is entirely above A's. What hidden flaw could still make the comparison wrong?
A. Ten runs are too few for any interval
B. A systematic change during the session (thermal throttling, a background job starting) hits only B; interleaving would expose it
C. Confidence intervals only work for Java
D. The t value should be 1.96

*Answer:* B. A systematic change during the session (thermal throttling, a background job starting) hits only B; interleaving would expose it. An interval measures random scatter, not drift that correlates with the order of runs. Randomly interleaving A and B turns such drift into shared noise. Ten runs are enough to build an interval, and t = 2.262 is correct for n = 10.

## Lesson 7: Measurement bias: layout, link order and JIT profiles

Low noise is not the end. LLVM's benchmarking guide puts it plainly: "low noise is required, but not sufficient. It does not exclude measurement bias." **Measurement bias** is a systematic error: something in the setup that consistently favors one version, so repeating the run gives the same wrong answer with a tight confidence interval.

Mytkowicz, Diwan, Hauswirth and Sweeney (ASPLOS 2009, the conference on Architectural Support for Programming Languages and Operating Systems) measured the speedup of gcc's `-O3` over `-O2` on SPEC CPU2006, the Standard Performance Evaluation Corporation's suite of CPU-heavy programs such as perlbench (the Perl interpreter) and lbm (a fluid simulation), while changing two things that look irrelevant:

- **UNIX environment size**: the bytes of environment variables. The environment is loaded into memory just before the call stack, so its size shifts the stack's start address and the alignment of every local variable.
- **Link order**: the order of `.o` files given to the linker, which shifts code and data addresses.

Caches, branch predictors and hardware that detects conflicts between loads and stores all depend on addresses, so these shifts change speed.

**Animation: Speedup of -O3 over -O2 depends on the setup**
1. Core 2, perlbench, 33 link orders. One order gives 0.92: -O3 looks slower than -O2. Values above 1 mean -O3 is faster.
2. Same program, same compiler flags, a different link order: 1.10, a 10% speedup. Each point was 5 runs with tight 95% intervals, so this is reproducible behavior, not noise.
3. Changing only the size of an unused environment variable, lbm on Core 2 ranged from 0.88 (a clear slowdown) to 1.09 (a healthy speedup).
4. Their fix, setup randomization: measure across many random link orders and environment sizes and summarize the distribution. For perlbench that gives 1.007 plus or minus 0.003 at 95% confidence: a tiny real effect.

Curtsinger and Berger's **Stabilizer** (ASPLOS 2013) automates this. It randomizes the placement of code, stack frames and heap objects, and re-randomizes during the run (every 500 ms by default), so each run samples many layouts. That makes the layout effect behave like random noise that statistical tests can account for. Evaluating LLVM on SPEC CPU2006 this way, they found -O2 significantly faster than -O1, but the effect of -O3 over -O2 "indistinguishable from random noise".

The lesson for a microbenchmark: a 2% win from a change that also moves code around may be a layout accident. Check it in other builds, other link orders, or other machines before believing it.

Managed runtimes add their own bias. A JIT compiler optimizes using a **profile** of what it has seen so far, such as which classes a call site (one place in the code that calls a method) has received. JMH's forking sample defines two identical `Counter` classes and runs them in one JVM: Counter1 alone is fast, Counter2 is slower, and then Counter1 is slow again, because the shared call site's profile now mixes both classes. Each benchmark inherits the history of the ones before it. JMH's fix is to run each benchmark in a fresh JVM (a **fork**), which it does by default.

**Animation: JIT profile pollution and the fork fix**
1. Fork(0): all three benchmarks share one JVM. The first one sees only Counter1 at the call site, and the JIT compiler specializes the code for it.
2. The second benchmark sends Counter2 through the same call site. The profile now holds two classes and the code is recompiled for both: slower.
3. Counter1 again, identical code to the first run, is now slow too, because the profile still contains Counter2. Run order changed the result.
4. With forking (JMH forks by default, 5 forks unless set; the sample uses Fork(1)), each benchmark runs in a fresh JVM with an empty profile, so none can pollute another.

**Predict:** You reorder two functions in a source file, change nothing else, and a microbenchmark of one of them gets 4% faster with a tight confidence interval on a quiet, pinned machine. Is the reorder an optimization?

*Answer:* Probably not one you can rely on. Moving code changes addresses and alignment, which Mytkowicz et al. showed can swing results by several percent in either direction, reproducibly. Re-test under different link orders or environment sizes, or with a layout randomizer such as Stabilizer. If the gain survives randomization, it is real; if it flips sign, it was layout luck.

> **warn:** Misconception: "disabling ASLR and pinning the CPU makes my benchmark correct". They reduce run-to-run noise, which narrows intervals. A narrow interval around a biased setup is a confidently wrong answer.

> **key:** Noise you can see and average away; bias you cannot. Vary the setup (layout, link order, process, machine) and trust only effects that survive the variation.

**Quiz:** In a JMH run with forks set to 0, benchmark C is 30% slower when it runs after benchmark D than when it runs alone. What is the right fix?
A. Run each benchmark in its own forked JVM, as JMH does by default
B. Increase warm-up iterations so the JIT compiler settles
C. Disable ASLR
D. Add a Blackhole to benchmark C

*Answer:* A. Run each benchmark in its own forked JVM, as JMH does by default. C inherits JIT profiles from D in a shared JVM, the effect JMHSample_12_Forking demonstrates. More warm-up in the same JVM keeps the polluted profile. ASLR and Blackholes address layout noise and dead code, which are not the problem here.

**Quiz:** Mytkowicz et al. found that link order alone moved perlbench's -O3 speedup between 0.92 and 1.10. What does that imply for a single-build comparison of two compiler flags?
A. Only that more repetitions are needed
B. Link order matters only for programs as large as perlbench
C. A single build is one sample of memory layout, so its result can favor either flag regardless of how many times it is run
D. The Core 2 was faulty

*Answer:* C. A single build is one sample of memory layout, so its result can favor either flag regardless of how many times it is run. Each point in their data was reproducible across runs, so repetitions do not help: the bias is fixed by the build's layout. Stabilizer's authors put it directly: a single binary is one sample from the space of program layouts. Mytkowicz et al. saw such effects on every machine they tried, including a simulator.

## Lesson 8: Lab: one benchmark from first run to a defensible comparison

Each earlier lesson showed one trap alone. This lab puts the whole method together on one question: to find the first element at least as large as a key in a sorted array of n ints, is a linear scan or a binary search faster, and from what n?

The steps are written for Google Benchmark. It was not used for the measurements, so the Google Benchmark commands below are **not run here**. Every number shown instead comes from a small harness written for this lab that follows the same rules: Google Benchmark's batch-growing loop (lesson 2), the same DoNotOptimize, 10 repetitions in random interleaved order, and mean, median, standard deviation and cv (coefficient of variation, the standard deviation divided by the mean) per case.

```
#include <benchmark/benchmark.h>
#include <random>
#include <vector>
size_t linear_lb(const int* a, size_t n, int key);  // in search.cc
size_t binary_lb(const int* a, size_t n, int key);  // std::lower_bound

template <size_t (*Find)(const int*, size_t, int)>
static void BM_Find(benchmark::State& state) {
  const size_t n = state.range(0);
  std::vector<int> a(n);
  for (size_t i = 0; i < n; i++) a[i] = 2 * (int)i;
  std::mt19937 g(42);                       // keys made outside the timed loop
  std::vector<int> keys(1024);
  for (int& k : keys) k = g() % (2 * n);
  size_t i = 0;
  for (auto _ : state) {
    int k = keys[i++ & 1023];
    benchmark::DoNotOptimize(k);            // input unknown: no folding, no hoisting
    size_t r = Find(a.data(), n, k);
    benchmark::DoNotOptimize(r);            // output used: no dead code
  }
  state.SetItemsProcessed(state.iterations());
}
BENCHMARK(BM_Find<linear_lb>)->Range(8, 16 << 20);
BENCHMARK(BM_Find<binary_lb>)->Range(8, 16 << 20);
BENCHMARK_MAIN();
```
*Step 1 (not run here). Range(8, 16 << 20) steps by the default multiplier 8 from 32 bytes, inside L1, to 64 MB, past the last-level cache. SetItemsProcessed adds an items_per_second column. Random keys defeat folding, but a 1,024-key cycle can be partly learned by the predictor (lesson 4).*

**Step 2: read the assembly.** Before timing, check that the work is in the loop and is the work you meant (lessons 1 and 2). The two search functions, compiled with clang -O2 for ARM64 and disassembled with `objdump -d`, held one surprise: the linear scan is a load, compare and branch per element, but clang compiled `std::lower_bound` with no branch in its loop at all. It picks the next half with `csel` (conditional select, ARM's equivalent of x86 `cmov`), so no probe can mispredict; only the loop's exit test, after 3 or 4 probes at n = 8, depends on the key.

```
linear_lb:                    binary_lb loop:
  ldr  w9, [x8, x0, lsl #2]     lsr  x9, x1, #1
  cmp  w9, w2                   add  x10, x8, x9, lsl #2
  b.ge done                     ldr  w11, [x10], #0x4
  add  x0, x0, #1               mvn  x12, x9
  cmp  x1, x0                   add  x12, x1, x12
  b.ne linear_lb+0xc            cmp  w11, w2
                                csel x1, x12, x9, lt
                                csel x8, x10, x8, lt
                                cbnz x1, loop
```
*objdump -d of search.o (Apple clang 21, -O2, arm64), trimmed. Branchless code is the subject of branch-prediction-branchless.*

```
./bench --benchmark_repetitions=10 \
        --benchmark_enable_random_interleaving=true \
        --benchmark_min_time=0.05s \
        --benchmark_out=run.json --benchmark_out_format=json
```
*Step 3 (not run here). Ten repetitions in random order; each benchmark then prints _mean, _median, _stddev and _cv rows. The random interleaving doc says it lowered run-to-run variance by 40% on average.*

**Animation: Lab result: time per lookup versus n (measured)**
1. Medians of 10 interleaved repetitions, arm64 CPU. Binary search wins at every size, even n = 1 (0.70 versus about 1.05 ns, 3 runs): no crossover. The scan branches on the key per element; binary search uses csel, and only its loop exit varies by key.
2. The linear scan grows like n: about 0.11 ns per element from 4096 on, rising to 0.13 at 16 million ints (2.2 ms per lookup), where the array no longer fits in cache.
3. Binary search follows its log2(n) fit (fitted on n = 8 to 4096, all in L1) until the array outgrows the 128 KB L1: 28 ns at 1 MB, twice the fit, and 205 ns at 64 MB, past the 16 MB L2, 11 times the fit, from misses on the later probes.

**Step 4: counters.** Google Benchmark can [read hardware counters](https://github.com/google/benchmark/blob/main/docs/perf_counters.md) per iteration with `--benchmark_perf_counters=CYCLES,INSTRUCTIONS`, if it was built with libpfm (a Linux library that encodes performance counter events). The check is instructions per lookup against expectation: the binary loop above is 9 instructions per probe, so about 9 log2(n) per lookup, and a much larger count means the loop is not what you think. Not run here: reading counters needs a libpfm build, and how counters work belongs to hardware-performance-counters.

**Step 5: the comparison.** Google Benchmark's `tools/compare.py` compares two runs or two benchmarks of one run, printing the relative change in Time and CPU and a Mann-Whitney U test p-value; its docs warn it "requires LARGE (no less than 9) number of repetitions to be meaningful". Not run here (it needs a Python install with scipy). What the test means and how to report it is taught in oss-performance-prs; paired tests are covered, for search metrics, in ranking-metrics. Here the gaps are large: at n = 8, binary search was faster in every repetition.

**Step 6: does the winner survive a layout change?** On Linux, `setarch -R` runs without ASLR, giving a second layout (not run here). On macOS we varied link order instead (lesson 7): the same two object files linked as harness.o then search.o, and as search.o then harness.o, three runs each, n = 8.

**Animation: n = 8 under two link orders (measured, ns)**
1. Linear scan, median of each of 3 runs: 2.50 to 2.53 ns in both link orders. Layout did not move it.
2. Binary search: 1.90 to 1.93 ns in order A, 2.23 to 2.43 ns in order B, every run. Moving code changed its speed by about 18%, reproducibly: the bias of lesson 7.
3. So the winner survives, but the margin does not: binary is 1.31 times faster in order A and 1.12 times in order B. Report the effect that holds in both setups, not the bigger one.

**Predict:** Order B made binary search slower at n = 8. Would you expect the same 18% gap at n = 4096 in the two link orders?

*Answer:* No, and it was not there: at n = 4096 binary search measured 10.0 ns in both orders and the linear scan 481 to 487 ns. At n = 8 the layout cost about 0.3 ns per call; at 10 ns per call nothing was visible. We did not identify the mechanism (the alignment of the loop's instructions is one candidate). Layout checks matter most for the smallest, fastest code.

**When a microbenchmark win does not carry over.** The benchmark runs one function in isolation with hot caches and its code alone in the instruction cache. In a real program, the faster version may be larger (unrolled or inlined), and that extra code takes instruction-cache space the benchmark never had to share; the tables may be cold (lesson 4); and the function may be a tiny share of total time. The final check is a macro benchmark of the whole program or a production A/B test, measured with the same care.

> **key:** A defensible comparison: inputs from the benchmark's state, escaped inputs and outputs, a size sweep, the assembly checked, repeated interleaved runs with their spread, a significance test, and a layout check. Then confirm in the whole program.

**Quiz:** In the lab, binary search beats linear scan even at n = 1. What explains that best?
A. Binary search does fewer comparisons at n = 1
B. The linear scan was hoisted out of the loop
C. At n = 1 binary_lb always makes exactly one probe, so its only branch (the loop exit) goes the same way for every key, while the scan's exit branch depends on the key
D. Random interleaving favored binary search

*Answer:* C. At n = 1 binary_lb always makes exactly one probe, so its only branch (the loop exit) goes the same way for every key, while the scan's exit branch depends on the key. At n = 1 both do one comparison. The scan's b.ge depends on the key; binary_lb picks halves with csel and its loop always runs once. With a million random keys, instead of the plot's 1,024-key cycle that the predictor can partly learn, the scan took 3.56 ns and binary search 0.69. Its exit is not always fixed: at n = 8 it runs 3 or 4 probes by key, and binary search rose from 1.9 to 3.46 ns. Nothing was hoisted (the keys are escaped), and interleaving spreads drift over both.

**Quiz:** A colleague's lab reports a 25% win from version B, measured only under one link order, at a size where each call takes 2 ns. What should you ask for first?
A. A second layout (other link order, setarch -R or a randomizer) to see whether the 25% survives
B. More repetitions in the same build
C. A higher --benchmark_min_time
D. A plot with a log scale

*Answer:* A. A second layout (other link order, setarch -R or a randomizer) to see whether the 25% survives. A fast call in a single build is exactly where layout bias is largest; in the lab it moved binary search by 18% at n = 8. More repetitions or longer runs reproduce the same bias with a tighter interval.

## Sources

- [Google Benchmark user guide](https://github.com/google/benchmark/blob/main/docs/user_guide.md)
- [Google Benchmark: reducing variance](https://github.com/google/benchmark/blob/main/docs/reducing_variance.md)
- [Google Benchmark source: utils.h (DoNotOptimize, ClobberMemory)](https://github.com/google/benchmark/blob/main/include/benchmark/utils.h)
- [Google Benchmark source: benchmark_runner.cc (iteration count)](https://github.com/google/benchmark/blob/main/src/benchmark_runner.cc)
- [JMH sample 08: dead code](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_08_DeadCode.java)
- [JMH sample 10: constant folding](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_10_ConstantFold.java)
- [JMH sample 11: loops](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_11_Loops.java)
- [JMH sample 12: forking](https://github.com/openjdk/jmh/blob/master/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_12_Forking.java)
- [Mytkowicz et al.: Producing Wrong Data Without Doing Anything Obviously Wrong! (ASPLOS 2009)](https://users.cs.northwestern.edu/~robby/courses/322-2013-spring/mytkowicz-wrong-data.pdf)
- [Curtsinger and Berger: STABILIZER, Statistically Sound Performance Evaluation (ASPLOS 2013)](https://people.cs.umass.edu/~emery/pubs/stabilizer-asplos13.pdf)
- [Georges, Buytaert, Eeckhout: Statistically Rigorous Java Performance Evaluation (OOPSLA 2007)](https://dri.es/files/oopsla07-georges.pdf)
- [LLVM: Benchmarking tips](https://llvm.org/docs/Benchmarking.html)
- [Shipilev: Nanotrusting the Nanotime](https://shipilev.net/blog/2014/nanotrusting-nanotime/)
- [Linux man page: clock_gettime(2)](https://man7.org/linux/man-pages/man2/clock_gettime.2.html)
- [Linux kernel docs: timekeeping virtualization (TSC flags)](https://docs.kernel.org/virt/kvm/x86/timekeeping.html)
- [x86 reference: RDTSC](https://www.felixcloutier.com/x86/rdtsc)
- [Agner Fog: instruction tables](https://www.agner.org/optimize/instruction_tables.pdf)
- [uops.info: x86 instruction latency and throughput](https://uops.info/)
- [Dougall Johnson: Apple M1 Firestorm instruction tables](https://dougallj.github.io/applecpu/firestorm.html)
- [LLVM: llvm-mca, the Machine Code Analyzer](https://llvm.org/docs/CommandGuide/llvm-mca.html)
- [FLOP and SLAP: load value and address prediction on Apple CPUs](https://predictors.fail/)
- [Chen and Revels: Robust benchmarking in noisy environments (HPEC 2016)](https://arxiv.org/abs/1608.04295)
- [Google Benchmark: tools (compare.py)](https://github.com/google/benchmark/blob/main/docs/tools.md)
- [Google Benchmark: random interleaving](https://github.com/google/benchmark/blob/main/docs/random_interleaving.md)
