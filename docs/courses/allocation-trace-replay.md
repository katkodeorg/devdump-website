# Allocation tracing and replay

Record every malloc, realloc and free, or sample them in production; profile and characterize the trace; then convert it to a workload and replay it to compare allocators on RSS against ideal.

Concurrency and memory · Advanced · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/allocation-trace-replay

Why it matters: Replays compare allocators on fragmentation and profile results.

Prerequisites: [Memory fragmentation: why freed memory stays used](https://devdump.katkode.com/courses/memory-fragmentation.md), [perf and flame graphs](https://devdump.katkode.com/courses/perf-flame-graphs.md)

## What you will learn

- Compute live (ideal) bytes, peak and leaks from an allocation trace
- Explain how mtrace and LD_PRELOAD interposers capture calls, and what they miss
- Compute heaptrack's allocation, temporary, leaked and peak costs per call stack
- Explain how trace2wl turns addresses into slots and inserts syncs for cross-thread frees
- Compare allocators by replaying one workload and reading RSS against ideal RSS
- Estimate a stack's heap bytes from a byte-sampled profile and give its error bar at a known sampling interval
- Characterize a trace by size mix, lifetimes in bytes allocated, cross-thread frees and Little's law
- Build an interposing malloc tracer, an analyzer and a slot-based replayer, and compare RSS against ideal

## Lesson 1: What an allocation trace records and why you would replay it

A model server has run for three days and its resident memory (RSS, the RAM pages it actually occupies) has crept from 9 GB to 14 GB. Is it a leak? Fragmentation, the memory an allocator holds in free holes the program is not using? Or would a different allocator simply behave better? You cannot rerun three days of production traffic for every hypothesis, and two live runs never see the same requests in the same order.

An **allocation trace** solves this. It is an ordered log of every call the program makes to `malloc`, `calloc`, `realloc`, `free` and the aligned variants, one record per call. (`calloc` returns zeroed memory for an array, `realloc` resizes an existing block, and the aligned variants such as `aligned_alloc` and `posix_memalign` return an address that is a multiple of a requested alignment.) A record holds the operation, the pointer(s) involved, the requested size, usually the thread, and optionally the caller (a code address or a full stack).

A trace has two uses:

1. **Analyze** it: find leaks, the peak, and which code allocates most.
2. **Replay** it: feed the exact same sequence of requests to an allocator and measure time and memory, as often as you like.

**Animation: Walking a tiny trace: live bytes and peak**
1. First record: 32 bytes requested. The live set holds a, and live bytes equal the requested size.
2. b adds 64. Live bytes are the sum of every allocated, not yet freed block: 96.
3. c adds 32 more: 128 live bytes, the highest so far.
4. free(a) removes 32. Peak stays at 128 because peak is a running maximum.
5. d asks for 48 bytes. Live bytes climb to 144, the peak of this whole trace.
6. free(c) drops live bytes to 112.
7. e adds 16: 128 live.
8. free(b) leaves only d and e: 64 live bytes.
9. At exit d and e were never freed. A leak report lists 64 bytes from two call sites, and the peak the program ever needed was 144 bytes.

The quantity tracked above is the program's own demand: the sum of requested sizes of blocks that are allocated and not yet freed. The replay tools in this course call it **ideal RSS**, because it is what memory use would be if the allocator had zero overhead and zero fragmentation.

$$
L(t) = \sum_{\text{blocks } i \text{ live at } t} s_i, \qquad \text{peak} = \max_t L(t)
$$
*Live (ideal) bytes at event t: add up s sub i, the requested size of each block i that is allocated and not yet freed at event t. The peak is the largest of those sums over the run. In the tiny trace, L ends at 64 and peaks at 144.*

**Predict:** The real process running this trace showed an RSS high-water mark well above 144 bytes of heap. Name two reasons the allocator needs more than the ideal peak.

*Answer:* **Overhead and fragmentation.** Each block carries allocator metadata and is rounded up to an alignment or size class, so 48 requested bytes cost more than 48. And freed holes may be too small or in the wrong place for later requests, so the allocator must take fresh memory even though enough bytes are free in total. The trace tells you the demand; only running an allocator on it tells you the cost.

Notice what a trace does **not** contain: the work the program does between calls, the contents of memory, stack variables, and memory obtained without malloc (a direct `mmap`, the system call that asks the kernel for whole pages without going through malloc; a custom pool; GPU memory). Replay therefore measures the allocator in isolation, which is exactly the point and also its main limitation.

> **key:** The trace is the allocator's input. Hold the input fixed and you can compare allocators, settings or versions on the same demand, reproducibly, without the application.

> **warn:** Live bytes are not RSS. RSS counts the pages currently in physical memory, including allocator metadata, rounding and free holes the allocator has not given back. The gap between the two is the overhead you are usually hunting.

**Quiz:** A trace shows live bytes oscillating between 2 GB and 3 GB for hours, while the process RSS climbs steadily from 4 GB to 7 GB. What does this most strongly suggest?
A. A classic leak: some allocation site never frees
B. The program's demand is stable, so the growth is allocator overhead or fragmentation, a case for replaying against other allocators
C. The trace must be corrupt, because RSS always equals live bytes
D. The CPU profile will show which function causes it

*Answer:* B. The program's demand is stable, so the growth is allocator overhead or fragmentation, a case for replaying against other allocators. A leak would make live bytes (the demand) grow. Here demand is flat while RSS grows, so the allocator is holding more and more memory the program is not using. Replaying the same trace against other allocators tests exactly that.

**Quiz:** In the tiny trace, what would change if line 8, free(b), were deleted?
A. Peak becomes 208 bytes
B. Nothing, because b was already counted
C. Live bytes at exit become 128 and b joins the leak report; the peak stays 144
D. Live bytes at exit become 64 and the peak drops

*Answer:* C. Live bytes at exit become 128 and b joins the leak report; the peak stays 144. free(b) happens after the peak, so the maximum of L(t) is still 144. Without it, 64 + 48 + 16 = 128 bytes are live at exit, and b is reported as leaked.

## Lesson 2: Capturing calls: glibc mtrace and LD_PRELOAD interposers

To record a call you need code that runs on every allocation. There are two places to put it: inside the C library itself, or in a library that sits in front of it and **interposes** on the allocation functions, meaning it defines `malloc` and friends so the program's calls reach it first.

glibc, the GNU C library and the standard C library on most Linux systems, ships the first kind. A program calls `mtrace()`; it reads the environment variable `MALLOC_TRACE`, truncates that file and installs handlers that log `malloc`, `realloc` and `free`. If the variable is unset or the file is not writable, nothing happens, and set-user-ID programs are never traced. (A set-user-ID program runs with the privileges of its file's owner, often root, so letting any user's environment variable make it write a file would be a security hole.)

Since glibc 2.34 this debugging code is no longer in the main C library: you must also preload `libc_malloc_debug.so` (a `.so` file is a shared object, a library loaded at run time), or `mtrace()` does nothing.

```
/* leak.c */
#include <mcheck.h>
#include <stdlib.h>
int main(void) {
    mtrace();                 /* call first, never muntrace() */
    void *p = malloc(100);
    p = realloc(p, 200);
    malloc(16);               /* leaked */
    free(p);
    return 0;
}

cc -g leak.c -o leak
MALLOC_TRACE=/tmp/t LD_PRELOAD=libc_malloc_debug.so.0 ./leak
mtrace ./leak /tmp/t        # Perl script: symbolizes and reports leaks
```
*On glibc 2.34 or later the preload is required. The mtrace(1) script maps caller addresses to file:line when given the binary.*

The raw log is text meant for the script, not for you. In glibc's current source each line may begin with the caller as `@ ...`, then holds `+ ptr size` for an allocation, `- ptr` for a free, and for a successful realloc of an existing block, `< old` followed by `> new size` (written even when the block did not move). A failed realloc is `! ptr size`. The file is bracketed by `= Start` and `= End`.

The glibc manual's advice: call `mtrace()` once at the start and never call `muntrace()`, the call that switches tracing off, because libraries free their memory only after `main` returns. Allocations made by constructors before `mtrace()` runs are still missed. Constructors here are initialization functions the loader runs before `main`, such as C++ global object constructors, so they allocate before your first line can turn tracing on.

**Animation: One malloc through an LD_PRELOAD interposer**
1. LD_PRELOAD makes the dynamic linker load the interposer before every other library, so the program's call to malloc binds to the interposer's malloc, not libc's.
2. First call only: the interposer asks for the next definition of malloc in search order, dlsym(RTLD_NEXT, "malloc"), and caches the pointer.
3. It forwards the request to the real allocator and gets the pointer back. The allocator's behavior is unchanged; only a little time is added.
4. It writes a record (type, thread, size, result, optionally caller) and returns the pointer to the program, which never knows it was traced.
5. Later calls skip the lookup: free goes straight through and is recorded too.

Two interposers appear in the rest of this course. glibc-malloc-trace-utils is a set of tools from glibc developers for tracing malloc calls and replaying them in a simulator; its tracer is `libmtrace.so`. heaptrack is a heap memory profiler for Linux from the KDE project. Both work this way. There is a bootstrap trap: `dlsym` itself may call `calloc`, which re-enters the interposer before it knows where the real `calloc` is. heaptrack answers those early calls from a static 1024-byte dummy pool; libmtrace keeps a recursion counter and refuses the nested call. Every interposer needs some such guard, and its own bookkeeping must not call `malloc` while tracing is on.

```
MTRACE_CTL_VERBOSE=1 LD_PRELOAD=./libmtrace.so ls
# stderr: mtrace: writing to /tmp/mtrace.mtr.706
# stderr: mtrace: 3 entries recorded in /tmp/mtrace.mtr.706

# heaptrack can launch the program or attach to a running one via gdb
heaptrack ./server --port 8080
heaptrack --pid `pidof server`
```
*Commands from the glibc-malloc-trace-utils and heaptrack READMEs. MTRACE_CTL_FILE changes the output path; the PID is appended so many processes can be traced at once.*

> **warn:** What interposition misses: statically linked programs (LD_PRELOAD is a feature of the dynamic linker), secure-execution binaries such as set-user-ID programs (the linker ignores LD_PRELOAD paths with slashes), and any memory that bypasses malloc: direct mmap, custom arenas and pools, GPU allocations. heaptrack's README notes pool allocators need code annotations to be profiled.

Three other routes come up in older guides and real deployments. Old recipes set glibc's `__malloc_hook`, `__realloc_hook`, `__memalign_hook` and `__free_hook` variables to intercept calls. glibc 2.34, the same release that moved mtrace into `libc_malloc_debug.so`, removed them from the API: they no longer affect the main library, and its release notes tell users to write and preload their own interposition library instead.

A program that links jemalloc or tcmalloc into its executable has its calls bound to that copy when it is built, and LD_PRELOAD only overrides functions in other shared objects, so a preloaded tracer never sees them; use the allocator's own profiler, covered in the sampled heap profiling lesson. Finally, uprobes on `malloc` (bcc's memleak, bpftrace), breakpoints the kernel plants on a user-space function, need no restart or preload, but every call then traps into the kernel, a cost the sampled heap profiling lesson weighs (the optional ebpf-bpftrace course covers uprobes).

Tracing is not free. Every call now also writes a record, and recording the caller costs more: libmtrace's `MTRACE_CTL_BACKTRACE=1` runs the unwinder (the code that walks the call stack frame by frame to recover each caller's return address) on every call and its README calls this very costly. heaptrack records full stacks but unwinds only at allocation calls, so pure computation runs at full speed, which its README contrasts with Valgrind's massif slowing everything down. Valgrind runs the whole program on a simulated processor so it can watch every instruction, and massif is its heap profiler; that simulation slows ordinary computation too, not just allocation calls.

**Quiz:** On a glibc 2.39 system, a program calls mtrace() first thing, MALLOC_TRACE=/tmp/t is set and /tmp is writable, but no trace appears. What is the most likely cause?
A. mtrace() only works when the program is compiled with -g
B. libc_malloc_debug.so was not preloaded, so mtrace() is a no-op
C. The program must also call muntrace() to flush the file
D. MALLOC_TRACE must point to a directory, not a file

*Answer:* B. libc_malloc_debug.so was not preloaded, so mtrace() is a no-op. Since glibc 2.34, mtrace and the two heap-checking features mcheck and MALLOC_CHECK_ live in libc_malloc_debug.so and are disabled in the main library. -g only improves the file:line output, and the docs advise never calling muntrace().

**Quiz:** Your interposer's malloc wrapper calls fprintf to log each call. It hangs or overflows the stack on the first allocation. Why?
A. fprintf may itself call malloc, which re-enters the wrapper, which calls fprintf again
B. fprintf cannot be called from a shared library
C. LD_PRELOAD forbids stdio in preloaded objects
D. The dynamic linker has not loaded libc yet when malloc is first called

*Answer:* A. fprintf may itself call malloc, which re-enters the wrapper, which calls fprintf again. Anything the tracer does while recording must not allocate through the traced path. Real tracers write fixed-size records into preallocated or mmap'd buffers and use recursion guards, like libmtrace's counter or heaptrack's dummy pool for dlsym.

## Lesson 3: Trace formats and heap profiles: records, stacks, heaptrack

A busy server makes millions of allocation calls per second, so the record format decides whether tracing is practical. Two designs show the tradeoff.

**Fixed binary records** (libmtrace): every call becomes one 64-byte struct holding the thread id, call type, path flags, `ptr1`, `ptr2`, requested size, the allocator's internal chunk sizes, the caller address and padding. The file is mapped into memory in 64 MiB windows (a mebibyte, MiB, is 2^20 = 1,048,576 bytes; the binary prefixes kibi, mebi and gibi each step up by a factor of 1024), and a thread claims a slot with an atomic fetch-and-add on a global counter. Fetch-and-add is a single indivisible processor instruction that adds to a value and returns the old value, so two threads can never receive the same slot number, and in the common case threads log without taking a lock.

$$
\frac{64\ \text{MiB}}{64\ \text{B}} = 1{,}048{,}576\ \text{records per window}, \qquad 67{,}802{,}609 \times 64\ \text{B} \approx 4.34\ \text{GB}
$$
*64 MiB is 2^26 bytes and a record is 2^6 bytes, so one window holds 2^20 records. The README's tutorial replay performs 67,802,609 malloc, calloc, realloc and free calls. As raw 64-byte records that is about 4.34 GB of trace.*

The fast path breaks when the counter value a thread reads, before claiming it, falls in a window the thread has not mapped. Then libmtrace's slow path takes a global mutex, drops the thread's reference to its old window (the last thread to leave unmaps it), and, if no other thread has mapped the new window yet, opens the file, extends it with `ftruncate` to cover that window (touching a mapping beyond the end of its file raises SIGBUS) and maps those 64 MiB. Then it releases the mutex and retries. Only threads crossing a window boundary take the lock; the rest keep writing into windows they hold. And if another thread bumped the counter between this thread's read and its fetch-and-add, the thread abandons the number it got and starts over.

**Text events with deduplicated stacks** (heaptrack): heaptrack wants the full call stack of every allocation, which would be enormous if written each time. Instead it keeps a **trace tree**: each distinct stack is inserted once, and each new node is written as a `t` line (instruction pointer, parent index). An allocation is then a short line `+ size traceIndex ptr` and a free is `- ptr`, all in hex. Repeated stacks cost one small integer.

A later `heaptrack_interpret` step resolves addresses to function names and source lines, which is why heaptrack can record on a device without debug symbols and interpret on another machine (`--raw`, then `--interpret --sysroot`, where the sysroot is a directory holding a copy of the device's libraries and their debug information).

**Animation: The heaptrack pipeline**
1. Capture: the preloaded library sees every allocation and free and unwinds the stack only on allocation calls.
2. Interpret: addresses become function and line names, and identical (size, stack) pairs are stored once. This can run later, on a machine that has the debug symbols.
3. Analyze: heaptrack_print writes text reports, heaptrack_gui shows trees, flame graphs and charts over time. Neither needs the program again.

The analyzers aggregate the events per call stack into four costs:

- **allocations**: number of calls.
- **temporary**: allocations freed *directly* afterward, with no other allocation or free in between.
- **leaked**: bytes still allocated at the end.
- **peak**: bytes live at the moment total live bytes were highest, split by the stacks that held them.

**Animation: Computing heaptrack's costs on a 10-event trace**
1. read_buf allocates 4096 bytes. It is the most recent allocation.
2. p1 is freed with no other allocation in between: heaptrack counts it as a temporary allocation.
3. read_buf allocates again: p2.
4. new_node allocates p3 while p2 is still live: 5120 bytes, the peak of this run.
5. p2 is freed, but p3 was allocated after it, so this one is not temporary.
6. Another node.
7. And a third, larger node: 2048 bytes. Live bytes reach 4096, still below the 5120 peak.
8. p4 is freed after p5 was allocated: not temporary either.
9. A 512-byte format buffer.
10. Freed immediately: temporary. At the end p3 and p5 are still live: 3072 bytes leaked, all from new_node.

**Predict:** At the peak (event 4), which call sites hold the 5120 bytes, and which site would top a leaked-bytes report?

*Answer:* At the peak, **read_buf holds 4096** bytes (p2) and **new_node holds 1024** (p3). The leak report is the opposite story: read_buf leaks nothing, while **new_node leaks 3072** bytes (p3 and p5). Peak tells you what to shrink to lower the high-water mark; leaked tells you what never comes back. They often point at different code.

**Animation: Per call site: allocations vs temporary allocations**
1. Allocation count per stack: new_node is the allocation hotspot with 3 calls.
2. Temporary allocations: read_buf and fmt each have one alloc-then-immediate-free, a sign a buffer could live on the stack or be reused.

```
heaptrack_print heaptrack.server.4242.zst | less
# sections: MOST CALLS TO ALLOCATION FUNCTIONS, PEAK MEMORY CONSUMERS,
#           MOST TEMPORARY ALLOCATIONS

heaptrack_print heaptrack.server.4242.zst -F stacks.txt \
      --flamegraph-cost-type peak
flamegraph.pl --title "heaptrack: peak" --colors mem \
      --countname bytes < stacks.txt > peak.svg
```
*-F writes folded stacks, the same format perf flame graphs use. Cost types: allocations (default), temporary, leaked, peak.*

For the trace above, the folded file with the default cost (allocations) would read `main;parse;read_buf 2`, `main;build_index;new_node 3` and `main;log;fmt 1`. The flame graph reads exactly like a CPU one, except width now means allocation calls or bytes instead of samples.

> **tip:** Pick the cost type for your question: allocations or temporary for allocator CPU time, peak for the memory high-water mark, leaked for growth that never returns.

**Quiz:** Under heaptrack's rule, which free counts as temporary?
A. p = malloc(64); q = malloc(8); free(p);
B. p = malloc(64); free(p);
C. Any block freed within 1 ms of being allocated
D. Any block freed by the same thread that allocated it

*Answer:* B. p = malloc(64); free(p);. heaptrack remembers only the most recent allocation and marks a free as temporary if it frees exactly that block. In the first option q was allocated in between, so p is not temporary. Time and thread do not enter the rule.

**Quiz:** Why does heaptrack write t lines for stack nodes instead of the full stack on each + line?
A. The kernel limits each write to one frame
B. Text lines cannot hold more than one address
C. Stacks repeat constantly, so writing each distinct path once and referring to it by index keeps the trace small
D. Symbol resolution requires one frame per line

*Answer:* C. Stacks repeat constantly, so writing each distinct path once and referring to it by index keeps the trace small. A program makes millions of allocations from a few thousand distinct stacks. The trace tree stores each path once; an allocation then costs a size, a small trace index and a pointer.

## Lesson 4: Sampled heap profiling: one allocation per N bytes, then unbias

Suppose a service makes 5 million allocation calls per second. At 64 bytes per record, a full trace grows by 320 MB every second, and the tracer runs on every call. The authors of the Temeraire paper (the hugepage-aware page heap in tcmalloc, Google's allocator) put it plainly: tracing every malloc without the instrumentation perturbing the workload is extremely difficult, even infeasible over long timescales, because typical applications make millions of calls per second.

So production heap profilers record only a **sample** of allocations, each with its call stack, and scale the sample up. This lesson is the sampling rule they share, how to undo its bias, and how big the error bar is.

The rule samples **bytes**, not calls. Lay every byte the program allocates end to end on one long tape and mark each byte with probability $1/T$, where $T$ is the **sampling interval**, the mean number of bytes between marks. An allocation is recorded if any of its bytes is marked. A 1 MiB buffer covers far more tape than a 64-byte node, so it is caught far more often, which is what you want when the question is where the bytes went.

Testing every byte would be slow, so the allocator keeps a **countdown** of bytes until the next mark and subtracts each request's size from it. When the countdown runs out inside a request, that allocation is sampled and a new countdown is drawn. The draw comes from an **exponential distribution** with mean $T$, the distribution of the gap between rare independent events. It is *memoryless*: however many bytes have gone by without a mark, the expected distance to the next one is still $T$, so unlike a fixed every-$T$-bytes rule, a periodic allocation pattern cannot fall into step with it.

**Animation: A sampling countdown with a toy interval T = 1000 bytes**
1. The allocator draws a countdown at random, here 391 bytes. Nothing is sampled until 391 more bytes have been allocated.
2. 200 bytes: the countdown drops to 191. a is not sampled and leaves no record.
3. 64 more: 127 left.
4. c needs 900 bytes but only 127 remain, so the mark falls inside c: c is sampled with its stack. Its chance of that was 1 - exp(-900/1000) = 0.593, so it counts as 900 / 0.593 = 1,517 bytes. A fresh countdown is drawn: 164.
5. 32 bytes: 132 left.
6. A 3000-byte request runs out the countdown again. Its chance was 1 - exp(-3) = 0.950, so it counts as 3,157 bytes. New countdown: 1,052.
7. f, g and h use 668 bytes of the 1,052 and are not sampled.
8. Two records stand for 8 calls. The program allocated 4,864 bytes and the estimate is 4,674; over many samples the error averages out. Simplified: tcmalloc also subtracts one extra byte per request, and the real T is hundreds of KiB.

$$
P(\text{sampled} \mid s) = 1 - e^{-s/T}, \qquad \widehat{\text{bytes}} = \sum_{\text{samples } i} \frac{s_i}{1 - e^{-s_i/T}}
$$
*Because the countdown is memoryless, a request of s bytes is sampled exactly when the countdown at its start is at most s, which has probability 1 - exp(-s/T). Dividing each sample by its own probability makes the expected estimate equal the true total.*

This is **inverse-probability weighting**: something you saw with probability $p$ stands for $1/p$ like it. At $T$ = 512 KiB (524,288 bytes):

- 64 B: $p$ = 0.000122, about 1 call in 8,193; each sample stands for 524,320 bytes.
- 4 KiB: $p$ = 0.00778, 1 in 128.5; each stands for 526,339 bytes.
- 512 KiB: $p$ = 0.632; each stands for 829,411 bytes, 1.58 blocks.
- 4 MiB: $p$ = 0.99966; each stands for 4,195,712 bytes, almost exactly itself.

For small requests $s/p$ is about $T + s/2$: every sample of a small object stands for roughly one interval of bytes, whatever its size. Large requests are nearly always caught and need almost no correction.

**Animation: Chance that an allocation is sampled, by size**
1. At T = 512 KiB, the default of jemalloc and of Go, a 64-byte object (left edge) is almost never sampled, while an allocation of T bytes is sampled 63% of the time.
2. tcmalloc's default T is 2 MiB. The curve shifts right: fewer samples and lower overhead, but each small-object sample now stands for about 2 MiB.
3. A small T such as 64 KiB catches more and costs more. Drag the slider: the shape never changes, only where the knee sits.

**Predict:** A profile taken at T = 512 KiB shows 2,055 samples from a stack that allocates 64-byte objects and 872 samples from a stack of 1 MiB buffers. Which stack holds more memory?

*Answer:* **About the same**, despite more than twice the samples on one side. Each 64-byte sample stands for 524,320 bytes, so the first stack is estimated at 2,055 x 524,320 = 1,077,477,600 bytes. Each 1 MiB sample stands for 1,048,576 / 0.864665 = 1,212,697 bytes, so the second is 872 x 1,212,697 = 1,057,471,784 bytes. These counts came from a simulation in which each stack really held exactly 1 GiB (1,073,741,824 bytes). Never rank stacks by raw sample counts.

$$
\operatorname{sd}(\widehat{\text{bytes}}) = \frac{s}{p}\sqrt{n\,p\,(1-p)}, \qquad \frac{\operatorname{sd}}{\text{true}} \approx \frac{1}{\sqrt{n\,p}} \text{ when } p \ll 1
$$
*Each of the n live objects of size s is sampled independently with probability p, so the sample count is binomial. For the 64-byte stack the expected count is 2,048, giving a 2.2% standard deviation (23.7 MB); the 1 MiB stack's is 1.2% (13.3 MB).*

**Animation: Two call sites, each truly holding 1 GiB**
1. Raw samples from one simulated run at T = 512 KiB: 2,055 for A (2,048 expected) and 872 for B (885 expected). Counts alone suggest A holds more than twice as much.
2. Estimated MB after weighting each sample by s / p: 1,077 for A (+0.35%) and 1,057 for B (-1.52%). Both are within 1.3 standard deviations of the true 1,074 MB.
3. Two standard deviations in MB, a rough 95% error bar: 47 for A and 27 for B. Many tiny objects give a noisier estimate than a few big ones holding the same bytes.

tcmalloc weights a sample differently. Its sampling doc takes a sampled allocation of $k$ bytes during which the countdown, standing at $f$ beforehand, ran out. The marked byte stands for $T$ bytes, the $f$ bytes before it were checked and not marked so they add nothing, and the $k - f$ bytes after it are replaced by their expected contribution. That gives a weight in bytes of $W = T + k - f$. For the total estimate $M$, the doc bounds the variance between $T^2 - T$ (one giant allocation) and $TM$ (all one-byte allocations). With $T$ = 2 MiB and $M$ = 1 GiB of small objects, $\sqrt{TM}$ is about 47 MB, a 4.4% standard deviation.

The same doc notes that a sampled small object gets a whole tcmalloc page of its own, so when writing a heap profile tcmalloc can ask `/proc/pid/pagemap` whether each sample's pages are resident or swapped out.

$$
W = T + k - f, \qquad T^2 - T \;\le\; \operatorname{Var}(M) \;\le\; T M
$$
*tcmalloc's expected bytes per sample, and the range its sampling doc gives for the variance of the total estimate M, depending on the allocation pattern.*

The same rule sits under the common tools:

- **jemalloc**, when built with `--enable-prof`: `MALLOC_CONF=prof:true` turns sampling on, and `lg_prof_sample:n` sets $T = 2^n$ bytes (default 19, so 512 KiB). Heap dumps can be written every $2^n$ bytes of allocation with `lg_prof_interval:n` (off by default), at each new high-water mark of total virtual memory with `prof_gdump`, or at exit with `prof_final` (both off by default). The `jeprof` script scales each stack by $1/(1 - e^{-\bar s/T})$ using the stack's average size $\bar s$.
- **tcmalloc**: $T$ defaults to 2 MiB; `MallocExtension::SetProfileSamplingInterval` changes it.
- **Go**: `runtime.MemProfileRate` defaults to 512 x 1024 bytes, and the heap profile is scaled with the same $1 - e^{-\bar s/T}$ formula (`scaleHeapSample` in runtime/pprof).

```
# Linux tools, shown but not run
# jemalloc built with --enable-prof: sample, and dump at each new peak
MALLOC_CONF=prof:true,lg_prof_sample:19,prof_gdump:true ./server
# dumps are named jeprof.<pid>.<seq>.u<useq>.heap
jeprof --text --show_bytes ./server jeprof.4242.7.u7.heap
jeprof --text --show_bytes --base=jeprof.4242.3.u3.heap ./server jeprof.4242.7.u7.heap

# bcc memleak: outstanding allocations by stack, keep about 1 call in 10
memleak -p $(pidof server) -s 10
```
*Linux commands, shown but not run. --base subtracts an earlier dump, which shows what grew between two peaks: the usual way to chase a slow leak.*

bcc's `memleak` works differently. It attaches uprobes to `malloc`, `free` and the other allocation functions and reports outstanding allocations older than 500 ms (the `-o` default) by stack. Its `-s N` keeps an allocation only when the kernel's nanosecond timestamp is divisible by N: about one call in N, whatever the size, and the reported totals are *not* scaled back up, so multiply by N yourself. The uprobe still fires on every call; `-s` saves the BPF program's bookkeeping (recording the size and stack in its kernel-side tables), not the trap into the kernel. The optional ebpf-bpftrace course measures what a uprobe hit costs.

> **key:** A heap profile is a sample. Read estimated bytes, not sample counts; check the profile's sampling interval; and treat a stack with few samples as an estimate whose relative error is about 1 over the square root of its expected sample count.

**Quiz:** At T = 512 KiB, a service leaks 1,000 objects of 16 bytes per second from one stack. About how long until the profile is expected to hold even one sample of this leak?
A. About 1 ms: with 1,000 leaks per second one is caught almost at once
B. About 33 seconds: the leak adds 16,000 bytes per second and one sample is expected per 512 KiB
C. Never: objects much smaller than T are never sampled
D. About 9 hours, because only one 16-byte object in 32,768 is sampled

*Answer:* B. About 33 seconds: the leak adds 16,000 bytes per second and one sample is expected per 512 KiB. p(16) = 1 - exp(-16/524,288), about 1 in 32,768, and 1,000 per second times that is 0.0305 samples per second: one every 32.8 seconds. After 10 minutes there are about 18 samples, so the estimate's standard deviation is roughly 23% (1 over the square root of 18). Small objects are sampled, just rarely; 32,768 objects arrive in 33 seconds, not hours.

**Quiz:** You run memleak -s 10 on a process making 2 million malloc calls per second. What does -s 10 change?
A. It cuts the uprobe hits to 200,000 per second
B. It samples one byte in 10, like jemalloc's lg_prof_sample
C. It scales reported sizes by 1/(1 - exp(-s/T)) for you
D. It keeps about 1 call in 10, so reported bytes must be multiplied by about 10, while every call still traps into the kernel

*Answer:* D. It keeps about 1 call in 10, so reported bytes must be multiplied by about 10, while every call still traps into the kernel. The check is inside the BPF program: it keeps a call when the timestamp is divisible by 10 and returns early otherwise. The uprobe has already fired by then, so the per-call trap remains. It is call sampling, not byte sampling, and memleak does no reweighting.

## Lesson 5: From trace to replayable workload: slots, syncs and varints

You cannot replay a raw trace directly. It is full of absolute addresses, and a different allocator (or the same one on another run) will return different addresses. It also interleaves all threads in one global order, which a multithreaded replay must respect only where it matters.

glibc-malloc-trace-utils solves this with a converter, `trace2wl`, that turns a trace into a compact **workload** file for its simulator `trace_run`.

Three ideas do the work:

1. **Addresses become slot numbers.** Each distinct address gets a small index (starting at 1; 0 means NULL). At replay, slot k holds whatever pointer the allocator under test returned, so `free(0x5581e0)` becomes `FREE 7`.
2. **One stream per thread.** Each thread's operations go into its own byte stream.
3. **Syncs where ownership moves.** When a thread touches a slot last used by another thread, trace2wl appends `SYNC_W n` to the old owner's stream and `SYNC_R n` to the new owner's. In replay, `SYNC_R n` waits on a condition variable until `SYNC_W n` has run.

**Animation: Address to slot table while trace2wl reads 6 records**
1. T1 runs malloc(32) and gets 0xA0. trace2wl gives the new address slot 1. T1, the first thread seen, is the master thread and owns slot 1.
2. T1 runs malloc(64) and gets 0xB0, so slot 2 is created, owned by T1.
3. T2 appears for the first time. Sync 1 is inserted (T1 writes, T2 reads) so T2 cannot start before the master gets here. Its malloc(16) gets 0xC0: slot 3.
4. T2 frees 0xA0, which T1 owns. Sync 2 is inserted: in replay T2 waits until T1 has passed this point, so slot 1 is certainly allocated before it is freed.
5. T1 gets 0xA0 again from malloc(48). The address is reused, so the slot is reused: slot 1. T2 last owned it, so sync 3 makes T1 wait for T2's free.
6. T1 frees 0xB0: slot 2, its own, so no sync is needed. Three addresses became slots 1 to 3 and the workload will allocate a 4-entry pointer table.

**Animation: Replaying the two thread streams**
1. Replay starts both threads at once. T1 runs its two mallocs; T2's stream begins with SYNC_R 1, so it blocks until T1 reaches SYNC_W 1.
2. T1 posts syncs 1 and 2. T2 now allocates slot 3 and frees slot 1, safely after T1 allocated it. T1 meanwhile waits at SYNC_R 3.
3. T2 posts sync 3 after its free, so T1's reuse of slot 1 comes after the free, as in the original run. Simplified: every op is drawn as 1 time unit.

Syncs constrain only the orderings that matter for correctness: a block must exist before another thread frees it, and must be freed before its slot is reused. Everything else runs freely, so a replay does not reproduce the original thread timing exactly; it reproduces a valid ordering of the same operations.

Every number in the workload is written as a **variable-length integer**: 7 bits per byte, most significant group first, with the top bit set on every byte except the last. Small slot numbers and sizes take one byte. To encode, split the number into 7-bit groups, which is the same as writing it in base 128. For 1,638,399: it is 99 times 16,384 plus 127 times 128 plus 127, so the groups are 99, 127 and 127. Setting the top bit on the first two gives 0xE3 and 0xFF, and the last stays 0x7F.

$$
300 = 2 \cdot 128 + 44 \;\Rightarrow\; \texttt{0x82}\ \texttt{0x2C}, \qquad 1{,}638{,}399 \;\Rightarrow\; \texttt{0xE3}\ \texttt{0xFF}\ \texttt{0x7F}
$$
*300 needs 2 bytes and the README example's largest request, 1,638,399 bytes, needs 3. Decoding: OR in the low 7 bits, and shift left 7 while the top bit is set.*

In the README tutorial the workload file is 310,751,804 bytes and replaying it performs 67,802,609 calls: about 4.6 bytes per call, against 64 bytes per raw record. The converter also writes a small header with the number of slots, number of syncs, number of threads and each thread's byte offset.

> **warn:** **Trace inversion.** A realloc that moves is internally malloc, copy, free. The tracer logs it as one record after it returns, so another thread can be logged receiving the old pointer from malloc *before* the realloc that freed it. trace2wl detects a malloc of an address it still thinks is live, defers that record until it sees a free of that address, and reports how many it deferred. Its source notes that the realloc side is not handled yet.

> **key:** A workload is the trace with addresses abstracted into slots and cross-thread ordering made explicit. That is what lets any allocator replay it and still free exactly the blocks it allocated.

**Quiz:** A homemade replayer keeps the original addresses and calls free(0x5581e0) when the trace says so. What goes wrong when it runs against a different allocator?
A. Nothing, because addresses are deterministic for a given program
B. It is only slower, because the addresses miss in cache
C. The new allocator returned different addresses, so the replayer frees pointers it never received: undefined behavior and wrong results
D. It works if the replayer runs single-threaded

*Answer:* C. The new allocator returned different addresses, so the replayer frees pointers it never received: undefined behavior and wrong results. Addresses are an output of the allocator, not an input. The replayer must remember what this run's malloc returned for each original allocation, which is exactly what slot numbers do. Single-threading does not fix it.

**Quiz:** In the example, why does T1's second malloc (into slot 1) need SYNC_R 3 even though T1 never talks to T2 in the program's code?
A. Because slot 1 was last freed by T2, and without the wait T1 could refill slot 1 before T2 frees it in replay
B. Because every malloc after a thread switch needs a sync
C. Because syncs keep the threads' CPU usage balanced
D. Because the master thread must always run last

*Answer:* A. Because slot 1 was last freed by T2, and without the wait T1 could refill slot 1 before T2 frees it in replay. In replay, slot 1 still holds T1's first block until T2's FREE 1 runs. If T1 refilled the slot first, T2 would free the new block. trace2wl adds a sync when a slot's owner changes (and when a new thread first appears); T1's FREE 2 needed none.

## Lesson 6: Characterizing a trace: sizes, lifetimes and who frees what

A heap profile says where the bytes are. An allocator designer asks three other questions: how big are the requests, how long do blocks live, and which thread frees them? The answers turn a trace into a short table that predicts which part of an allocator will work hardest and which fix to try.

We start with a 20-event trace from two threads, T1 and T2, and four call sites. Each line is a time in microseconds, the thread, `+` for an allocation or `-` for a free, a block name, and for allocations the size and the call site.

```
0 T1 + a 32 parse
1 T1 - a
2 T1 + b 4096 cache
3 T2 + c 256 req
4 T1 + d 32 parse
5 T1 - d
6 T2 + e 256 req
7 T2 - c
8 T1 + f 4096 cache
9 T2 - b
10 T1 + g 32 parse
11 T1 - g
12 T2 - e
13 T2 + h 256 req
14 T2 + i 393216 snapshot
15 T2 - h
16 T1 + j 32 parse
17 T2 - f
18 T1 - j
19 T1 - i
```
*toy.trace: 10 allocations and 10 frees. The heap is empty at the start and again at the end.*

**Animation: Every block's lifetime, one lane per call site**
1. Each bar runs from a block's allocation to its free. parse blocks live about 1 us; cache blocks live 7 and 9 us; the one snapshot lives 5 us.
2. Red bars were freed by a different thread than the one that allocated them: both cache blocks (T1 to T2) and the snapshot (T2 to T1). That is 3 of 10 frees.
3. Peak live bytes, 397,568, occur at t = 14 us, when f (cache), h (req) and i (snapshot) are live. These are the blocks whose placement sets the high-water mark.

**Sizes.** Bucket each request into a size class (memory-fragmentation explains classes and their rounding waste), then compare calls with bytes. Here one call in ten is above 256 KiB, yet it carries 97.7% of the bytes.

That split matters because allocators route the two kinds differently. In tcmalloc, requests up to 262,144 bytes (the limit its sampling doc gives at the time of writing) are rounded into size classes and served from its caches, while larger ones take whole pages from the page heap (tcmalloc's back end, which hands out runs of whole pages). Call counts tell you where allocator CPU time goes; byte shares tell you where its memory goes.

**Animation: Size mix: share of calls versus share of bytes**
1. Share of allocation calls: the small classes dominate. 70% of calls are 256 bytes or less.
2. Share of the 402,304 bytes: the single 393,216-byte snapshot is 97.7%, the cache blocks 2.0%, and the 7 small calls only 0.2%.

**Lifetimes.** A block's lifetime is the gap between its allocation and its free. In seconds, it depends on how fast the machine and the inputs are. Johnstone and Wilson, in their study of fragmentation in real programs, measured lifetime instead in **bytes allocated** between a block's birth and death. That is what the allocator experiences: how much other allocation happened while this block's space was taken.

DHAT, Valgrind's heap profiler, measures time in instructions executed, which makes its figures repeatable from run to run, and it reports for each allocation site the bytes and blocks allocated, the bytes live at the global peak, the average size, the average lifetime and how many bytes were read and written in those blocks.

```
# characterize.py toy.trace: sizes, lifetimes, thread crossing, Little's law
import sys
blocks, done, allocated, live, peak = {}, [], 0, 0, (0, 0)
for line in open(sys.argv[1]):
    t, thr, op, name, *rest = line.split(); t = int(t)
    if op == "+":                         # birth: remember time and bytes so far
        size = int(rest[0])
        blocks[name] = dict(t0=t, thr=thr, size=size, site=rest[1], mark=allocated)
        allocated += size; live += size; peak = max(peak, (live, t))
    else:                                 # death: two kinds of lifetime
        b = blocks[name]; live -= b["size"]
        done.append(dict(b, life_t=t - b["t0"], cross=thr != b["thr"],
                         life_b=allocated - b["mark"] - b["size"]))
tot = sum(b["size"] for b in blocks.values())
big = [b["size"] for b in blocks.values() if b["size"] > 256 * 1024]
print(f"calls {len(blocks)}, bytes {tot}; above 256 KiB: {len(big)} call, "
      f"{sum(big) / tot:.1%} of bytes; peak {peak[0]} B at t={peak[1]}")
for site in ["parse", "req", "cache", "snapshot"]:
    d = [b for b in done if b["site"] == site]
    print(f"{site:8} n={len(d)} size={d[0]['size']:>6} life_us={[b['life_t'] for b in d]}"
          f" life_bytes={[b['life_b'] for b in d]} cross={sum(b['cross'] for b in d)}")
cross = sum(b["cross"] for b in done); span = 20
lam = len(done) / span; W = sum(b["life_t"] for b in done) / len(done)
print(f"cross-thread frees {cross}/{len(done)}; lambda {lam}/us x W {W} us = {lam * W:.1f}"
      f" = time-average live objects {sum(b['life_t'] for b in done) / span:.1f}")
```
*Run and tested. life_b is bytes allocated after the block and before its free; span is the 20 us the trace covers.*

```
$ python3 characterize.py toy.trace
calls 10, bytes 402304; above 256 KiB: 1 call, 97.7% of bytes; peak 397568 B at t=14
parse    n=4 size=    32 life_us=[1, 1, 1, 2] life_bytes=[0, 0, 0, 0] cross=0
req      n=3 size=   256 life_us=[4, 6, 2] life_bytes=[288, 4128, 393216] cross=0
cache    n=2 size=  4096 life_us=[7, 9] life_bytes=[4640, 393536] cross=2
snapshot n=1 size=393216 life_us=[5] life_bytes=[32] cross=1
cross-thread frees 3/10; lambda 0.5/us x W 3.8 us = 1.9 = time-average live objects 1.9
```
*Real output. Lists are in free order within each site.*

**Predict:** Block h (req) lived 2 us and block i (snapshot) lived 5 us. Which one is long-lived from the allocator's point of view?

*Answer:* **h.** While h was live, 393,216 bytes were allocated (all of i), against only 32 bytes (j) during i's life. Clock time says the opposite. Lifetime in bytes allocated is what predicts whether a block ends up surrounded by later allocations, holding a page or span in place after its neighbors are gone (in a size-class allocator, count only allocations in the block's own class). The cache site, whose blocks lived through 4,640 and 393,536 bytes, is the other one to watch.

Real traces have millions of blocks, so plot each call site's lifetimes as a **cumulative distribution**: for each lifetime x, the fraction of that site's blocks freed within x bytes of allocation. At most sites, most blocks die young. The warning sign is a site whose blocks are allocated among short-lived ones but survive across the peak. They keep pages occupied that would otherwise empty out, the lifetime-driven fragmentation that memory-fragmentation explains together with its fix, giving long-lived allocations their own arena.

**Who frees what.** The thread-crossing fraction is the share of frees made by a thread other than the allocating one: 3 of 10 here. A block freed far from where it was allocated cannot take the cheapest local path, and the optional jemalloc-mimalloc-tcmalloc course compares how jemalloc, tcmalloc and mimalloc handle such remote frees. A high fraction says those paths will be hot. A producer and consumer pair, one thread allocating and another freeing, is the extreme case, and it is exactly what xmalloc-test, a stress test in the mimalloc-bench allocator benchmark suite (next lesson), exercises.

$$
L = \lambda W: \qquad \lambda = \frac{10}{20\ \mu s} = 0.5 / \mu s, \quad W = \frac{38}{10} = 3.8\ \mu s, \quad L = 1.9
$$
*Little's law: average live blocks L equal the allocation rate times the average lifetime. It holds exactly here because the heap starts and ends empty: the lifetimes sum to 38 block-us, and 38 / 20 us = 1.9 either way.*

Little's law links the three numbers a capacity planner cares about. A site allocating 50,000 blocks per second that each live 2 seconds keeps about 100,000 blocks live; halve the lifetime and the live set halves at the same rate. It also runs backwards, which is how a synthetic workload is built.

**From characterization to a synthetic workload.** Temeraire's authors drove allocator development with an *empirical driver*. From fleet-wide samples of malloc they take the size distribution of live objects and of malloc calls, then generate malloc and free calls as a Poisson process (events arriving independently at a fixed average rate) that reproduces both, around a target heap size that can change over simulated time to mimic daily cycles or startup spikes. Little's law sets the lifetimes: if size $a$ is allocated at rate $\lambda_a$ and should make up a fraction $p_a$ of live objects, each such object gets average lifetime $W_a = c\,p_a / \lambda_a$, where $c$ scales the total heap.

The authors call the driver highly unrealistic. Every allocation of a given size is equally likely to be freed at any step, consecutive sizes are uncorrelated, and per-thread and per-CPU dynamics are absent. It is still a fast way to put an allocator under a hard load that reproduces many large-scale characteristics. Replaying a real trace keeps what the driver throws away (order, correlations, threads) at the cost of capturing it. Temeraire's authors also traced just the page heap, which is single-threaded and invoked by a small fraction of requests, and played those traces back in minutes.

> **key:** Four numbers summarize a trace for an allocator: the size mix by calls and by bytes, lifetimes per site measured in bytes allocated, the cross-thread free fraction, and the live count from Little's law (rate x lifetime).

**Quiz:** Site S makes 4% of calls: 1 KiB blocks that live for hours, allocated in the middle of request handling among short-lived buffers. After a traffic peak, live bytes halve but RSS barely moves. Which change does this point to first?
A. Give site S its own arena or pool, so its long-lived blocks stop holding pages full of freed short-lived ones
B. Switch to an allocator with a faster cross-thread free path
C. A larger thread cache for the 1 KiB class
D. Raise the heap profiler's sampling interval

*Answer:* A. Give site S its own arena or pool, so its long-lived blocks stop holding pages full of freed short-lived ones. Long allocation-clock lifetimes interleaved with short-lived blocks is the pattern of lifetime-driven fragmentation: the survivors keep pages occupied after the peak. Segregating them is the fix. Nothing in the table says frees cross threads, a bigger cache adds memory rather than returning it, and the profiler setting changes only measurement.

**Quiz:** A call site allocates 20,000 blocks of 512 bytes per second, and each lives 3 seconds on average. About how many bytes does it keep live in steady state?
A. 60,000 bytes
B. 10.2 MB
C. 30.7 MB
D. 3.4 KB

*Answer:* C. 30.7 MB. Little's law: L = 20,000 per second x 3 s = 60,000 live blocks, and 60,000 x 512 = 30,720,000 bytes. 60,000 is the block count, not bytes; 10.2 MB is what 1 second of lifetime would give.

## Lesson 7: Replaying workloads to compare allocators

`trace_run` is the simulator. It reads the workload header, allocates a pointer table with one entry per slot, starts one thread per stream, and executes each operation for real against whatever `malloc` the process is linked with.

Two details make its measurements honest. After every allocation it **writes every byte** of the new block, so the pages are really touched and show up in RSS, as they would in an application that uses its memory. And it times each call with the CPU's timestamp counter, a counter the processor increments at a fixed rate and that one instruction, `rdtsc` (read time-stamp counter), returns cheaply, reporting average cycles per malloc, calloc, realloc and free.

On every allocation and free it also appends three numbers to log files: **VmSize** (virtual memory size) and **VmRSS** (resident set), both read from `/proc/self/statm` in pages (`/proc` is a virtual file system through which the Linux kernel reports on processes, and `self` means the process reading it), and **ideal RSS**, the running sum of requested sizes from lesson 1. Plotting the three over event number shows how far real memory drifts from demand.

The pictures below replay the lesson 1 trace against two toy allocators. **First-fit** puts each request in the first free hole big enough, as in the fragmentation course. A **bump** allocator just advances a pointer past each new block and never reuses freed space.

**Animation: Same trace, two toy allocators (1 cell = 16 bytes)**
1. Replay of the lesson 1 trace, 1 cell = 16 bytes. Both toy allocators place a = malloc(32) at cell 0.
2. After a, b and c both heaps are identical: 8 cells, 128 bytes, which equals the live bytes.
3. free(a) opens a 2-cell hole at the bottom. First-fit can reuse it; the no-reuse bump allocator marks it dead forever.
4. d needs 3 cells. The 2-cell hole is too small, so both must grow the heap to 11 cells (176 bytes) while only 144 bytes are live.
5. free(c) opens a second hole, then e = malloc(16) fits in first-fit's hole at cell 0. The bump allocator has to grow again, to 12 cells.
6. End: 64 bytes live (d and e) in every case, but first-fit's heap reached 176 bytes and no-reuse's 192. Same trace, different allocator, different cost.

**Animation: Live bytes vs heap footprint during the replay**
1. After c: all three equal 128 bytes. No reuse decision has been made yet.
2. After d: live bytes peak at 144, but both heaps had to reach 176 because the hole left by a was too small.
3. After e: first-fit reused the hole and stays at 176; no-reuse grows to 192.
4. End: live bytes fall to 64, yet neither footprint shrinks. The gap between the bars is overhead plus fragmentation.

The toy is simplified: real allocators add headers, round to size classes, keep per-thread caches and can return memory to the OS. But the lesson carries over. The ratio of real memory to ideal memory is the number you compare. The README's tutorial run (2 threads) reports a maximum RSS growth of 58,863,616 bytes over the starting RSS and a maximum ideal RSS of 49,322 KiB (a kibibyte, KiB, is 1024 bytes):

$$
\frac{58{,}863{,}616\ \text{B}}{49{,}322 \times 1024\ \text{B}} = \frac{58{,}863{,}616}{50{,}505{,}728} \approx 1.17
$$
*About 17% more resident memory than the program's peak demand. In the toy, first-fit reached 176 / 144, about 1.22.*

The same run reports average costs of 336 cycles per malloc, 655 per realloc, 199 per free and 9,945 per calloc (which also returns zeroed memory). To compare another allocator, replay the **same workload file** with it, for example by preloading it: mimalloc, a general-purpose allocator from Microsoft, documents in its README `LD_PRELOAD=/usr/lib/libmimalloc.so` for exactly this kind of drop-in use. Then compare maximum RSS, ending RSS and cycles per call against the unchanged ideal RSS.

```
trace2wl app.wl ./mtrace.mtr.706          # once
trace_run app.wl glibc_VmSize.log glibc_VmRSS.log glibc_ideal.log
LD_PRELOAD=/usr/lib/libmimalloc.so \
      trace_run app.wl mi_VmSize.log mi_VmRSS.log mi_ideal.log
# same demand; ideal logs match exactly only for a 1-thread workload
trace_sample glibc_VmRSS.log glibc_ds100_VmRSS.log 100   # downsample to plot
```
*One workload, two allocators. Timings vary between runs, so repeat each replay and compare medians.*

**Predict:** Allocator B shows 10% lower peak RSS than allocator A in replay. You switch production to B and see almost no change. Give two reasons the replay could mislead.

*Answer:* - **Missing memory**: production RSS includes memory the trace never saw (direct mmap, pools, GPU host buffers, thread stacks, code), which dilutes or dominates the heap difference.
- **Different timing**: replay runs calls back to back with only sync constraints, so thread interleaving, per-thread cache behavior and when memory is returned to the OS differ from the real program.
- **Unrepresentative trace**: a 10-minute trace may miss the multi-day pattern that fragments the heap.
- **Measurement**: statm RSS is approximate by the kernel's own documentation; use smaps_rollup, a `/proc` file that totals the kernel's detailed per-mapping counts, for accurate numbers.

> **warn:** Replay is open-loop: the program's computation between calls is gone, so cache contents and timing differ, and cycles per call in replay are not the application's allocator time. Use replay for memory comparisons and relative call costs, and confirm with a real run.

Replay is one of three ways to compare allocators, and each answers a different question.

- **Benchmark suites** such as mimalloc-bench run real programs (cfrac, espresso, the Lean compiler, redis) and stress tests: larson simulates a server whose threads leave some objects for other threads to free, xmalloc-test pairs purely allocating threads with purely freeing ones, and cache-scratch tests for false sharing between objects handed to different threads. Suites catch regressions and pathologies, but they are not your service.
- **Replay of your own trace** answers what an allocator does with *your* demand, reproducibly.
- **A production A/B experiment** answers the final question. Temeraire's authors enabled it on a randomly chosen 1% of machines, kept a separate 1% as the control group, and compared memory use, hugepage coverage, IPC and TLB misses.

Whichever you run, repeat it and test whether the difference is real before acting on it; the optional oss-performance-prs course covers the significance tests. The last lesson of this course builds a small replayer and runs exactly this comparison on a trace it records itself.

> **key:** Workflow: capture once with an interposer, analyze with a heap profiler to find what to fix in code, convert to a workload, then replay that one workload against each allocator or tuning and compare RSS against ideal RSS.

**Quiz:** Two replays of the same single-threaded workload with different allocators produce different ideal RSS logs. What does that tell you?
A. Allocator B is more fragmented
B. Something is wrong with the setup: ideal RSS depends only on the workload's requested sizes, so it must match
C. Allocator A rounds sizes up more
D. The kernel's statm counters are inaccurate

*Answer:* B. Something is wrong with the setup: ideal RSS depends only on the workload's requested sizes, so it must match. Ideal RSS is the sum of requested sizes of live slots, computed by trace_run from the workload alone. Different allocators change VmRSS and VmSize, never the ideal curve. A mismatch means different workloads or a failed run. With several threads, unsynchronized operations interleave differently each run, so small differences are expected there.

**Quiz:** Why does trace_run write every byte of each block it allocates?
A. To make the pages resident, so VmRSS reflects the blocks as it would for a program that uses its memory
B. To slow the replay down to match the original program's speed
C. To zero memory, emulating calloc
D. To compute a checksum for trace inversion detection

*Answer:* A. To make the pages resident, so VmRSS reflects the blocks as it would for a program that uses its memory. Untouched pages are often never backed by RAM, so an allocator that mmaps lazily would look unrealistically cheap. Writing the block (with 0x11 bytes) makes the RSS measurement meaningful. It is not zeroing and does not model the original timing.

**Quiz:** From the README run: max RSS growth 58,863,616 B, ideal peak 49,322 KiB. A second allocator shows 53,000,000 B max RSS growth on the same workload. Roughly what is its overhead ratio?
A. 1.17
B. 0.95
C. 1.31
D. 1.05

*Answer:* D. 1.05. Ideal peak is 49,322 x 1024 = 50,505,728 B. 53,000,000 / 50,505,728 is about 1.05, so about 5% over demand versus about 17% for the first run.

## Lesson 8: Build it: a malloc tracer, an analyzer and a tiny replayer

This lab builds the course's whole pipeline in about 200 lines: a tracer that writes one fixed-size record per call into a memory-mapped file, a Python analyzer, a converter to slots, and a replayer that compares allocators against ideal RSS. Everything marked as run was run on macOS on arm64 (16 KiB pages), where the dynamic linker is dyld; the Linux LD_PRELOAD hooks are shown too but were not run.

Each record is 40 bytes: the operation, a small thread number, the returned pointer, the old pointer (for realloc), the requested size and a timestamp. As in libmtrace, a thread claims a record with one atomic fetch-and-add, so threads never share a record and never take a lock. To stay short, this tracer maps a single 64 MiB window (1,677,721 records) and drops records once it is full, where libmtrace would map the next window.

```
/* tracer.c: recording core shared by both hook files */
#include <fcntl.h>
#include <stdatomic.h>
#include <stdint.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <time.h>
#include <unistd.h>

enum { OP_MALLOC = 1, OP_FREE, OP_CALLOC, OP_REALLOC };
struct rec {                      /* fixed 40-byte record */
    uint8_t op, pad[3];
    uint32_t tid;
    uint64_t ptr, old, size, ns;
};
#define MAXREC ((64u << 20) / sizeof(struct rec))  /* one 64 MiB window */

static struct rec *buf;           /* the mmap'd trace file */
static _Atomic uint64_t next;     /* next free record number */
static _Atomic uint32_t tids;
static __thread uint32_t my_tid;
static __thread int busy;         /* recursion guard */

static void trace_open(void) {    /* open, size and map the file */
    const char *path = getenv("TRACE_FILE");
    int fd = open(path ? path : "alloc.trace", O_RDWR | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) return;
    size_t len = MAXREC * sizeof(struct rec);
    void *p = ftruncate(fd, len) ? MAP_FAILED
            : mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    if (p != MAP_FAILED) buf = p;
    close(fd);                    /* the mapping stays valid */
}
```
*tracer.c, part 1: the record and the file. The mapping is MAP_SHARED, so records reach the file without any write call.*

```
static void put(int op, void *p, void *old, size_t size) {
    if (!buf) return;
    if (!my_tid) my_tid = atomic_fetch_add(&tids, 1) + 1;
    uint64_t i = atomic_fetch_add(&next, 1);  /* claim a record */
    if (i >= MAXREC) return;                  /* window full: drop */
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    buf[i] = (struct rec){ .op = op, .tid = my_tid, .ptr = (uintptr_t)p,
        .old = (uintptr_t)old, .size = size,
        .ns = ts.tv_sec * 1000000000ull + ts.tv_nsec };
}
```
*tracer.c, part 2: put() uses no allocation at all, only an atomic add, a clock read and a store into the mapping.*

On macOS, a library loaded with `DYLD_INSERT_LIBRARIES` can carry a `__DATA,__interpose` section of (replacement, original) pairs, and dyld redirects the program's calls to the replacements. The example in dyld's interposing header calls the original function by name from inside its replacement, so `t_malloc` simply calls `malloc` and there is no bootstrap problem.

```
/* hooks_mac.c: macOS dyld interposing, run with DYLD_INSERT_LIBRARIES */
#include "tracer.c"
#include <malloc/malloc.h>

static void *t_malloc(size_t n) {
    void *p = malloc(n);         /* calls inside this image are not interposed */
    if (!busy) { busy = 1; put(OP_MALLOC, p, 0, n); busy = 0; }
    return p;
}
static void *t_calloc(size_t c, size_t n) {
    void *p = calloc(c, n);
    if (!busy) { busy = 1; put(OP_CALLOC, p, 0, c * n); busy = 0; }
    return p;
}
static void *t_realloc(void *old, size_t n) {
    void *p = realloc(old, n);
    if (!busy) { busy = 1; put(OP_REALLOC, p, old, n); busy = 0; }
    return p;
}
static void t_free(void *p) {
    if (p && !busy) { busy = 1; put(OP_FREE, p, 0, 0); busy = 0; }
    free(p);                     /* record first: no inversion on free */
}

__attribute__((constructor)) static void init(void) { trace_open(); }

#define INTERPOSE(mine, theirs) \
  __attribute__((used)) static struct { const void *a, *b; } \
  _i_##theirs __attribute__((section("__DATA,__interpose"))) = { mine, theirs }
INTERPOSE(t_malloc, malloc);
INTERPOSE(t_calloc, calloc);
INTERPOSE(t_realloc, realloc);
INTERPOSE(t_free, free);
```
*Run and tested. The INTERPOSE macro is simplified from dyld's DYLD_INTERPOSE, which also adds pointer-authentication signatures to both pointers on arm64e. free is recorded before the real free, so no other thread can be handed that address and log its malloc first.*

On Linux the tracer defines `malloc` itself, and `dlsym(RTLD_NEXT, "malloc")` finds the next definition in search order after the tracer, the real one. That is where the bootstrap trap from the capturing lesson bites: `dlsym` may call `calloc` before `r_calloc` is set. Here `calloc` serves those calls from a static 4 KiB buffer (static storage starts zeroed, as calloc requires) and `free` ignores pointers into it, the same idea as heaptrack's dummy pool.

```
/* hooks_linux.c: cc -O2 -shared -fPIC -o libtrace.so hooks_linux.c */
#define _GNU_SOURCE
#include <dlfcn.h>
#include "tracer.c"
static void *(*r_malloc)(size_t), *(*r_calloc)(size_t, size_t);
static void *(*r_realloc)(void *, size_t);
static void (*r_free)(void *);
static char boot[4096]; static size_t boot_used;

static void resolve(void) {
    busy = 1;                      /* dlsym may call calloc */
    r_calloc = dlsym(RTLD_NEXT, "calloc");  r_malloc = dlsym(RTLD_NEXT, "malloc");
    r_realloc = dlsym(RTLD_NEXT, "realloc"); r_free = dlsym(RTLD_NEXT, "free");
    trace_open(); busy = 0;
}
void *calloc(size_t c, size_t n) {
    if (!r_calloc && !busy) resolve();
    if (!r_calloc) {               /* inside resolve(): use boot */
        size_t k = (c * n + 15) & ~(size_t)15;
        if (boot_used + k > sizeof boot) return NULL;
        boot_used += k; return boot + boot_used - k;
    }
    void *p = r_calloc(c, n);
    if (!busy) { busy = 1; put(OP_CALLOC, p, 0, c * n); busy = 0; }
    return p;
}
void *malloc(size_t n) {
    if (!r_malloc) { if (busy) return NULL; resolve(); }
    void *p = r_malloc(n);
    if (!busy) { busy = 1; put(OP_MALLOC, p, 0, n); busy = 0; }
    return p;
}
void *realloc(void *old, size_t n) {
    if (!r_realloc) resolve();
    void *p = r_realloc(old, n);
    if (!busy) { busy = 1; put(OP_REALLOC, p, old, n); busy = 0; }
    return p;
}
void free(void *p) {
    if (!p || ((char *)p >= boot && (char *)p < boot + sizeof boot)) return;
    if (!r_free) resolve();
    if (!busy) { busy = 1; put(OP_FREE, p, 0, 0); busy = 0; }
    r_free(p);
}
```
*Linux only, not run. Syntax-checked with clang; LD_PRELOAD=./libtrace.so ./program runs it.*

> **warn:** Three traps for any tracer. Anything in the recording path that allocates (stdio, a growing vector) re-enters malloc. Recording a free *after* the real free lets another thread receive that address and log its malloc first, a trace inversion. And realloc must be logged after it returns, because only then is the new pointer known, so realloc can still invert. The analyzer counts inversions so you notice them.

```
/* wordsort.c: the program we trace */
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define N 200000
static char **words;

static int cmp(const void *a, const void *b) {
    return strcmp(*(char *const *)a, *(char *const *)b);
}
static void *free_odd(void *arg) {         /* a second thread frees half */
    for (size_t i = 1; i < N; i += 2) free(words[i]);
    return arg;
}
int main(void) {
    size_t cap = 16, n = 0;
    unsigned seed = 42;
    words = malloc(cap * sizeof *words);
    while (n < N) {
        char *tmp = malloc(256);              /* scratch buffer, freed at once */
        size_t len = 8 + (seed = seed * 1103515245 + 12345) % 113;
        for (size_t j = 0; j < len; j++)
            tmp[j] = 'a' + (seed = seed * 1103515245 + 12345) % 26;
        tmp[len] = 0;
        char *w = malloc(len + 1);
        memcpy(w, tmp, len + 1);
        free(tmp);
        if (n == cap) words = realloc(words, (cap *= 2) * sizeof *words);
        words[n++] = w;
    }
    qsort(words, n, sizeof *words, cmp);
    printf("sorted %zu words, first starts %.6s\n", n, words[0]);
    pthread_t t;
    pthread_create(&t, NULL, free_odd, NULL);
    for (size_t i = 0; i + 100 < N; i += 2) free(words[i]);  /* leak last 50 */
    pthread_join(t, NULL);
    free(words);
    return 0;
}
```
*wordsort.c, the traced program: 200,000 random words of 9 to 121 bytes, each built in a 256-byte scratch buffer that is freed after an exact-length copy. The array doubles from 16 entries with realloc. After the sort a second thread frees odd words; main frees the rest, leaking the last 50.*

```
cc -O2 -dynamiclib -o libtrace.dylib hooks_mac.c
cc -O2 -o wordsort wordsort.c
TRACE_FILE=ws.trace DYLD_INSERT_LIBRARIES=./libtrace.dylib ./wordsort > ws.out
cat ws.out; python3 analyze.py ws.trace

sorted 200000 words, first starts ababir
malloc 400002 free 399955 calloc 5 realloc 14
peak live 15103537 B, leaked 7333 B in 52 blocks
temporary 0, inverted records 0
frees by another thread 100004/399955 = 25.0%
  <=       8 B: 5
  <=      16 B: 14048
  <=      32 B: 28521
  <=      64 B: 56550
  <=     128 B: 100882
  <=     256 B: 200001
  <=     512 B: 1
  <=    1024 B: 1
  <=    2048 B: 1
  <=    4096 B: 2
  <=    8192 B: 1
  <=   16384 B: 1
  <=   32768 B: 1
  <=   65536 B: 1
  <=  131072 B: 1
  <=  262144 B: 1
  <=  524288 B: 1
  <= 1048576 B: 1
  <= 2097152 B: 1
```
*Real output of one run. The histogram counts requested sizes of malloc, calloc and realloc, by power-of-two bucket.*

```
# analyze.py: live bytes, peak, leaks, temporaries, sizes, cross-thread frees
import collections, struct, sys
R = struct.Struct("<B3xIQQQQ")              # op, tid, ptr, old, size, ns
live = {}                                   # ptr: (size, tid)
cur = peak = inv = cross = frees = temp = last = 0
ops = collections.Counter(); hist = collections.Counter()
for op, tid, ptr, old, size, ns in R.iter_unpack(open(sys.argv[1], "rb").read()):
    if op == 0: continue                    # unused record
    ops[op] += 1
    if op == 2 or (op == 4 and old):        # FREE, or old half of REALLOC
        p = ptr if op == 2 else old
        if p in live:
            s, t = live.pop(p); cur -= s
            if op == 2:
                frees += 1; cross += t != tid; temp += p == last
    if op != 2 and ptr:                     # MALLOC, CALLOC, new half of REALLOC
        if ptr in live:                     # still live: an inverted record
            inv += 1; cur -= live[ptr][0]
        live[ptr] = (size, tid); cur += size; last = ptr
        peak = max(peak, cur)
        hist[max(size - 1, 0).bit_length()] += 1
    else: last = 0 if op == 2 else last
print(f"malloc {ops[1]} free {ops[2]} calloc {ops[3]} realloc {ops[4]}")
print(f"peak live {peak} B, leaked {cur} B in {len(live)} blocks")
print(f"temporary {temp}, inverted records {inv}")
print(f"frees by another thread {cross}/{frees} = {cross / max(frees, 1):.1%}")
for b in sorted(hist): print(f"  <= {1 << b:>7} B: {hist[b]}")
```
*analyze.py. A realloc counts as freeing the old block and allocating the new one; heaptrack's temporary rule needs a free of the most recent allocation with nothing in between.*

**Predict:** The analyzer reports 0 temporary allocations, yet every 256-byte scratch buffer is freed a few lines after its malloc. Why?

*Answer:* Under heaptrack's rule a free is temporary only if it frees the **most recent** allocation with no other call in between. Here `malloc(len + 1)` for the word comes between the scratch malloc and its free, so none of the 200,000 counts. Freeing the scratch buffer first is impossible (the copy needs it); keeping one scratch buffer for the whole loop, or a stack array, removes the 200,000 calls entirely.

Check each number against what the program knows. It made 400,001 mallocs (two per word plus the array), 14 reallocs (16 doubling up to 262,144 entries) and 399,951 frees; the extra malloc, the 5 callocs and the 4 extra frees come from the C library. After the loop the program holds 15,099,441 bytes, 13,002,289 of words plus the 2 MiB array. The trace's peak is exactly 4,096 bytes higher: the stdout buffer printf allocated after the sort. Its size depends on the environment: with stdout piped instead of sent to a file, the same program allocated a 16 KiB buffer and the peak rose to 15,115,825 bytes. That buffer is also among the 52 leaked blocks, with the 50 words (3,229 bytes) and one 8-byte calloc. 100,000 of the cross-thread frees are the odd words. The last 5 reallocs, from 128 KiB up to 2 MiB, returned the same address: the system allocator grew those large blocks in place. On Linux, heaptrack on the same program is the cross-check (not run in this lab).

`towl.py` converts the trace into a workload the way trace2wl does for a single thread: each distinct address gets a slot number, a free becomes FREE of a slot, and a realloc becomes one record that empties the old slot and fills the new one (the same slot when the block grew in place). Frees of pointers the trace never saw allocated (such as `posix_memalign` blocks, which these hooks do not wrap) are dropped.

The replayer loads the workload, keeps a pointer table indexed by slot, runs each operation, writes every byte of each new block as trace_run does, and tracks ideal live bytes. Besides the system malloc it has two toy policies: **bump**, as in the replay lesson, never reuses memory, and **pow2**, new here, rounds each request up to a power of two (at least 16 bytes), keeps one free list per class and never returns memory. RSS comes from `task_info`'s `resident_size_max` (the peak) on macOS. On Linux the peak is `VmHWM` in `/proc/self/status` (approximate, like statm); `/proc/self/smaps_rollup` is exact but only current, so sample it.

```
# towl.py: trace to workload. Addresses become slots; one thread, trace order.
import struct, sys
R = struct.Struct("<B3xIQQQQ"); W = struct.Struct("<IIIQ")  # op, slot, old slot, size
slot_of, live, out = {}, set(), []
def slot(p):
    return slot_of.setdefault(p, len(slot_of) + 1)   # 0 means NULL
for op, tid, ptr, old, size, ns in R.iter_unpack(open(sys.argv[1], "rb").read()):
    if op == 2:                                  # FREE
        if ptr in live:
            live.discard(ptr); out.append(W.pack(2, slot(ptr), 0, 0))
    elif op == 4 and old in live:                # REALLOC of a traced block
        live.discard(old); live.add(ptr)
        out.append(W.pack(4, slot(ptr), slot(old), size))
    elif op in (1, 3, 4) and ptr:                # MALLOC, CALLOC, realloc(NULL)
        live.add(ptr); out.append(W.pack(1, slot(ptr), 0, size))
with open(sys.argv[2], "wb") as f:
    f.write(struct.pack("<II", len(slot_of) + 1, len(out))); f.write(b"".join(out))
print(f"{len(out)} ops, {len(slot_of)} slots, {len(live)} blocks never freed")

$ python3 towl.py ws.trace ws.wl
799976 ops, 200010 slots, 52 blocks never freed
```
*Output of one run. 799,976 operations needed only 200,010 slots (the count varies by a few between runs), about one per word, because the scratch buffers kept landing on the same few addresses.*

```
/* replay.c: single-threaded replayer. usage: replay FILE.wl [sys|bump|pow2] */
#include <mach/mach.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>

struct op { uint32_t op, slot, old; uint64_t size; } __attribute__((packed));

static char *top;                              /* toy allocators: bump pointer */
static void *freelist[64];                     /* pow2: one list per class */
static int policy;                             /* 0 sys, 1 bump, 2 pow2 */

static int cls(size_t n) { int c = 4; while (((size_t)1 << c) < n) c++; return c; }
static void *toy_alloc(size_t n) {
    if (policy == 1) { void *p = top; top += (n + 15) & ~(size_t)15; return p; }
    int c = cls(n);
    if (freelist[c]) { void *p = freelist[c]; freelist[c] = *(void **)p; return p; }
    void *p = top; top += (size_t)1 << c; return p;
}
static void toy_free(void *p, size_t n) {      /* bump never reuses */
    if (policy == 2) { int c = cls(n); *(void **)p = freelist[c]; freelist[c] = p; }
}
static uint64_t rss_max(void) {
    struct mach_task_basic_info i; mach_msg_type_number_t k = MACH_TASK_BASIC_INFO_COUNT;
    task_info(mach_task_self(), MACH_TASK_BASIC_INFO, (task_info_t)&i, &k);
    return i.resident_size_max;
}
```
*replay.c, part 1: the toy allocators and the RSS reading.*

```
int main(int argc, char **argv) {
    FILE *f = fopen(argv[1], "rb"); uint32_t nslots, nops;
    fread(&nslots, 4, 1, f); fread(&nops, 4, 1, f);
    struct op *w = malloc((size_t)nops * sizeof *w);
    fread(w, sizeof *w, nops, f); fclose(f);
    void **tab = calloc(nslots, sizeof *tab);
    uint64_t *sz = calloc(nslots, sizeof *sz), live = 0, peak = 0;
    policy = argc < 3 ? 0 : argv[2][0] == 'b' ? 1 : argv[2][0] == 'p' ? 2 : 0;
    top = mmap(0, 1ull << 34, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANON, -1, 0);
    for (uint32_t k = 0; k < nslots; k += 1024)
        ((void *volatile *)tab)[k] = 0, ((volatile uint64_t *)sz)[k] = 0;
    uint64_t base = rss_max();
    for (uint32_t i = 0; i < nops; i++) {
        struct op o = w[i]; void *p;
        if (o.op == 2) {
            policy ? toy_free(tab[o.slot], sz[o.slot]) : free(tab[o.slot]);
            live -= sz[o.slot]; tab[o.slot] = 0; sz[o.slot] = 0; continue;
        }
        if (o.op == 4) {
            void *q = tab[o.old]; uint64_t n = sz[o.old];
            if (policy) { p = toy_alloc(o.size); memcpy(p, q, n < o.size ? n : o.size); toy_free(q, n); }
            else p = realloc(q, o.size);
            live -= n; tab[o.old] = 0; sz[o.old] = 0;
        } else p = policy ? toy_alloc(o.size) : malloc(o.size);
        memset(p, 0x11, o.size);   /* touch every byte */
        tab[o.slot] = p; sz[o.slot] = o.size; live += o.size;
        if (live > peak) peak = live;
    }
    uint64_t grow = rss_max() - base;
    printf("ideal peak %llu B, RSS growth %llu B, ratio %.2f\n", peak, grow, (double)grow / peak);
}
```
*replay.c, part 2: the loop. The volatile stores page the slot tables in before the baseline is read.*

**Animation: Replaying wordsort's workload against three allocators**
1. Ideal peak from the workload: 15.10 MB. Every replay reports the same number, because it depends only on requested sizes.
2. Max RSS growth: the system allocator reached 17.56 MB, 1.16 times ideal. pow2 reached 21.87 MB (1.45): words rounded up to powers of two cost 4.67 MB, and almost all of the 2.10 MB of outgrown array copies sit on free lists of classes nothing else asks for.
3. bump reached 69.91 MB (4.63): it never reuses, so RSS is everything ever allocated, mostly the 200,000 scratch buffers of 256 bytes. Same workload, very different cost, as in the replay lesson's toy.

> **warn:** A first version of this replayer measured 1.37 for the system allocator, not 1.16. The slot tables came from calloc, whose fresh pages are not resident until written, so 3.2 MB of table pages faulted in during the replay and were charged to the allocator. Touching them before reading the baseline fixed it, and the bump and pow2 footprints then matched their predicted totals to within one 16 KiB page.

Across 5 runs the system allocator's RSS growth was 17,547,264 to 17,563,648 bytes, one 16 KiB page apart, while the toys were identical every time. Timing a replay is a microbenchmark with all the traps the optional microbenchmarking-pitfalls course covers, so this lab compares memory only. On Linux the same workload replays under `LD_PRELOAD` with jemalloc or mimalloc to compare real allocators (not run in this lab), and a multithreaded replayer needs trace2wl's per-thread streams and syncs.

**Quiz:** A tracer logs each free after calling the real free. With two threads, its analyzer reports thousands of inverted records. What is happening?
A. The atomic counter handed two threads the same record number
B. CLOCK_MONOTONIC went backwards between threads
C. free is asynchronous, so the record is written before memory is released
D. Between the real free and its record, another thread's malloc can receive the same address and log first, so the trace shows a malloc of a block that is still live

*Answer:* D. Between the real free and its record, another thread's malloc can receive the same address and log first, so the trace shows a malloc of a block that is still live. fetch-and-add never hands out a number twice, and the record order comes from the counter, not the clock. The gap between releasing the block and logging the release is the window. Logging the free first closes it; realloc cannot be fixed this way because the new pointer is only known after the call.

**Quiz:** pow2 replayed at 1.45 times ideal. Which single change would lower its ratio most on this workload?
A. Hand freed blocks back to the OS immediately
B. Give each thread its own free lists
C. Add size classes between the powers of two, for example four per doubling
D. Replace it with the bump allocator

*Answer:* C. Add size classes between the powers of two, for example four per doubling. Rounding the words up to powers of two cost 4,667,119 bytes, the largest overhead; finer classes cut it (memory-fragmentation has the bound). The outgrown array copies are only about 2.1 MB, the replay is single-threaded, and bump reached 4.63.

## Sources

- [mtrace(3), Linux man-pages](https://man7.org/linux/man-pages/man3/mtrace.3.html)
- [GNU C Library manual: How to install the tracing functionality](https://sourceware.org/glibc/manual/latest/html_node/Tracing-malloc.html)
- [GNU C Library manual: Interpreting the traces](https://sourceware.org/glibc/manual/latest/html_node/Interpreting-the-traces.html)
- [glibc NEWS (2.34: mtrace moved to libc_malloc_debug.so)](https://raw.githubusercontent.com/bminor/glibc/master/NEWS)
- [glibc malloc/mtrace-impl.c (trace line format)](https://github.com/bminor/glibc/blob/master/malloc/mtrace-impl.c)
- [glibc-malloc-trace-utils (libmtrace, trace2wl, trace_run)](https://pagure.io/glibc-malloc-trace-utils)
- [heaptrack README (KDE)](https://github.com/KDE/heaptrack)
- [heaptrack accumulatedtracedata.cpp (temporary, leaked, peak)](https://github.com/KDE/heaptrack/blob/master/src/analyze/accumulatedtracedata.cpp)
- [heaptrack heaptrack_preload.cpp (dlsym RTLD_NEXT hooks)](https://github.com/KDE/heaptrack/blob/master/src/track/heaptrack_preload.cpp)
- [ld.so(8), Linux man-pages (LD_PRELOAD)](https://man7.org/linux/man-pages/man8/ld.so.8.html)
- [proc_pid_statm(5), Linux man-pages](https://man7.org/linux/man-pages/man5/proc_pid_statm.5.html)
- [mimalloc README (dynamic override with LD_PRELOAD)](https://github.com/microsoft/mimalloc)
- [TCMalloc docs: How sampling in TCMalloc works](https://google.github.io/tcmalloc/sampling.html)
- [jemalloc(3) manual (opt.prof, lg_prof_sample, prof_gdump, heap profile format)](https://jemalloc.net/jemalloc.3.html)
- [jemalloc bin/jeprof.in (AdjustSamples unbiasing)](https://github.com/jemalloc/jemalloc/blob/dev/bin/jeprof.in)
- [Go runtime package docs (MemProfileRate)](https://pkg.go.dev/runtime)
- [Go runtime/pprof protomem.go (scaleHeapSample)](https://github.com/golang/go/blob/master/src/runtime/pprof/protomem.go)
- [bcc tools/memleak.py](https://github.com/iovisor/bcc/blob/master/tools/memleak.py)
- [Hunter et al., Beyond malloc efficiency to fleet efficiency: a hugepage-aware memory allocator (OSDI 2021)](https://www.usenix.org/system/files/osdi21-hunter.pdf)
- [Valgrind manual: DHAT, a dynamic heap analysis tool](https://valgrind.org/docs/manual/dh-manual.html)
- [Johnstone and Wilson, The Memory Fragmentation Problem: Solved? (ISMM 1998)](https://www.cs.tufts.edu/~nr/cs257/archive/paul-wilson/fragmentation.pdf)
- [mimalloc-bench README (benchmark descriptions)](https://github.com/daanx/mimalloc-bench)
- [dlsym(3), Linux man-pages (RTLD_NEXT)](https://man7.org/linux/man-pages/man3/dlsym.3.html)
- [dyld include/mach-o/dyld-interposing.h (DYLD_INTERPOSE)](https://github.com/apple-oss-distributions/dyld/blob/main/include/mach-o/dyld-interposing.h)
