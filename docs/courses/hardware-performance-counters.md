# Hardware performance counters: measuring why code is slow

How the CPU's PMU counts cycles, instructions, misses and mispredicts; how perf counts, multiplexes and samples them, in a region and by data address; and how to drill top-down to a diagnosis.

Performance · Core · 9 lessons · about 124 minutes · https://devdump.katkode.com/courses/hardware-performance-counters

Why it matters: Counters are read via perf and mostly count cache and pipeline events.

Prerequisites: [perf and flame graphs](https://devdump.katkode.com/courses/perf-flame-graphs.md), [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md)

## What you will learn

- Compute IPC from perf stat output and explain why low IPC with many cache misses points at memory
- Explain how event-select registers, generic and fixed counters, and overflow interrupts work
- Compute a multiplexed estimate and explain when scaling misleads and how event groups help
- Count several events around one code region with a group read or rdpmc, and use counts to validate a benchmark
- Explain sampling periods, skid and the PEBS off-by-one, and when to use :p, :pp or memory sampling
- Read a perf mem report by weight and data source, and compute DRAM bandwidth from uncore counts
- Compute top-down levels 1 and 2 from printed counts and drill one group at a time to a leaf
- Diagnose dependent arithmetic, memory stalls and mispredicts from measured counts

## Lesson 1: Why a flame graph shows where time goes but not why

A flame graph from `perf record` tells you **where** the CPU spent its cycles: which functions were on the stack when a sample was taken. It cannot tell you **why** a function is slow. Two functions can each take one second at 100% CPU while doing completely different things: one is retiring billions of useful instructions, the other is mostly waiting for cache lines to arrive from DRAM.

That is because "CPU utilization" is really *non-idle time*: the kernel counts a CPU as busy whenever a non-idle thread is running on it, including every cycle the core spends stalled on memory.

**Hardware performance counters** (also called performance monitoring counters, PMCs) fix this. They are registers inside each core's **performance monitoring unit (PMU)** that count microarchitectural events as they happen: clock cycles, instructions retired, cache misses, branch mispredictions and hundreds more. *Microarchitecture* means how a particular chip implements its instruction set inside, so the available events differ between chip designs.

On Linux you read the counters with `perf stat`, which runs a command and prints each counter's total when it exits. For example, `perf stat -a -- sleep 10` counts on every CPU in the system (`-a`) for as long as `sleep 10` runs, that is, 10 seconds.

To read those events you need a picture of the core. A core works like an assembly line called a **pipeline**. Its **front end** fetches instructions and decodes them into simpler internal steps called **micro-ops**. Its **back end** executes them as soon as their inputs are ready, often out of program order, which is why it is called an *out-of-order* core.

At a branch the core does not wait to learn which way it goes: a branch predictor guesses, and the core runs ahead along the guessed path. That is **speculative execution**. A wrong guess (a mispredict) means the work done on that path is thrown away.

An instruction is **retired** when it has finished and its result is committed, in program order. Instructions executed speculatively and then thrown away (for example after a mispredicted branch) do not count as retired.

**Animation: Two functions, same time, different reasons**
1. Simplified model: both functions run for 1 s on a 3 GHz core, so the flame graph gives each the same width. Values here are seconds of CPU time.
2. Same 3 billion cycles each, but func_a retires 9 billion instructions and func_b only 0.6 billion (values in billions). Something is holding func_b back.
3. Instructions per cycle: 9 / 3 = 3.0 for func_a and 0.6 / 3 = 0.2 for func_b. func_b's core is idle-but-busy most of the time.
4. Last-level cache misses per 1000 instructions: about 0.11 for func_a (1 million misses) and 20 for func_b (12 million misses). Now we know why: func_b waits on memory.

$$
\text{IPC} = \frac{\text{instructions retired}}{\text{cycles}} \qquad \text{CPI} = \frac{1}{\text{IPC}}
$$
*IPC (instructions per cycle) is the first derived metric to look at. Its inverse, CPI, is cycles per instruction.*

**Predict:** Brendan Gregg ran `perf stat -a -- sleep 10` on a busy multi-core system and got 1,118,336,816,068 instructions in 1,433,972,173,374 cycles. The cores can retire at most 4 instructions per cycle. What is the IPC, and what fraction of peak is that?

*Answer:* IPC = 1,118,336,816,068 / 1,433,972,173,374 = **0.78**. Against a peak of 4 per cycle, that is 0.78 / 4 = **19.5%** of what the cores could retire. The same output showed 3.12% of branches mispredicted. perf stat also reported about 64 CPUs utilized, yet most cycles were not retiring instructions.

The 4 is that server's width: Gregg calls it 4-wide, the most instructions the core can complete per cycle, and notes newer Intel cores may be 5-wide. To get a fraction of peak on your own CPU, divide by its width (lesson 7 calls it the issue width).

Gregg's rule of thumb from that post: an IPC **below 1.0** likely means memory stalls (improve locality, reduce memory traffic), and **above 1.0** likely means you are instruction bound (do less work). Gregg notes they picked 1.0 from experience, and suggests calibrating it for your machine by measuring a known CPU-bound loop and a known memory-bound loop and taking the midpoint.

> **warn:** A higher IPC is not automatically better. A thread spinning on a lock retires instructions quickly, so it shows high IPC while making no logical progress. Judge IPC together with the instruction count and the run time.

> **key:** Time profiles answer *where*. Counters answer *why*: low IPC plus many cache misses points at memory, many branch misses points at prediction, high IPC with lots of instructions points at doing too much work.

**Quiz:** A hot function has IPC 0.25 and 20 last-level cache misses per 1000 instructions. Which change is most likely to make it faster?
A. Rewrite it to execute 10% fewer instructions with the same memory access pattern
B. Change the data layout so consecutive iterations touch the same cache lines
C. Compile with a higher optimization level to shorten the instruction sequence
D. Run it on a core with a wider decoder

*Answer:* B. Change the data layout so consecutive iterations touch the same cache lines. Low IPC with many cache misses means the core is mostly waiting on memory. Removing instructions or widening the front end does little while every miss still stalls. Better locality cuts the misses that the cycles are actually spent on.

**Quiz:** After a change, a service's IPC rises from 0.8 to 1.6, but requests take exactly as long as before. What is the most plausible explanation?
A. The counters are broken, since higher IPC always means faster code
B. The CPU clock frequency doubled
C. IPC is measured per core, so it cannot change per request
D. Cycles per request stayed the same while instructions per request doubled, for example from spinning or extra work

*Answer:* D. Cycles per request stayed the same while instructions per request doubled, for example from spinning or extra work. IPC is a ratio. If time and cycles are unchanged, doubling IPC means twice as many instructions were retired per request: busy-waiting or redundant work. That is why IPC must be read alongside the raw instruction count.

## Lesson 2: Inside the PMU: event selectors, counters and overflow

Each core has its own PMU with two kinds of counters:

- **Generic (programmable) counters** can count any supported event. On x86, each one is a counter register paired with an **event-select register** that says what to count (Intel's `IA32_PERFEVTSELx` and `IA32_PMCx`). The names spell out performance event select and performance monitoring counter; x is the counter's number, and IA32 is the prefix Intel gives registers that are part of its x86 architecture.
- **Fixed counters** each count one hard-wired event. On Intel these are instructions retired, core cycles and reference cycles, plus a `TOPDOWN.SLOTS` counter on newer cores. Core cycles follow the clock speed of the moment, while reference cycles tick at a constant rate however fast the core runs. Slots are explained in lesson 7.

There are very few of them, which shapes everything that follows.

**Animation: One core's PMU, simplified**
1. The pipeline produces event signals every cycle: an instruction retired, an L1 miss, a branch mispredicted. Nothing is counted until a counter is told to listen.
2. The kernel writes an event code into an event-select register. From then on the paired generic counter adds 1 each time that event happens.
3. Fixed counters need no selector: they always count their one event. That is why cycles and instructions rarely compete with other events for a counter on Intel.
4. For sampling, a counter that wraps past its maximum raises an interrupt and the kernel records where the program was. User tools see all of this through file descriptors.

How few? The perf wiki lists, per hardware thread: Intel Skylake 4 generic + 3 fixed; Intel P-cores from Sunny Cove to Lion Cove 8 generic + 5 fixed; AMD Zen 1 to 5 6 generic and no fixed; Arm Neoverse N1/N2 6 generic. Skylake, Sunny Cove, Lion Cove, Zen and Neoverse are code names for generations of core design, and P-cores are Intel's performance cores, as opposed to its smaller efficiency cores.

An NMI (non-maskable interrupt) is an interrupt the CPU cannot block, so it arrives even while code runs with interrupts disabled. The kernel's NMI watchdog uses one to detect a hard lockup: a cycles counter is set to overflow periodically, and its NMI handler checks that the CPU is still handling ordinary timer interrupts. On x86 that watchdog pins one counter by default, leaving one fewer for you.

An event is named by an **event code** plus a **unit mask** (umask) that picks a sub-event. Intel documents `LSD.UOPS` (micro-ops delivered by the loop stream detector, a front-end unit that spots a small loop and replays its already decoded micro-ops without fetching and decoding them again) as event `A8H`, umask `01H`, where H means hexadecimal. perf accepts that as the raw event `r1a8` (r for raw, then the hex value): the umask in bits 8 to 15, the event code in bits 0 to 7. The kernel then sets the remaining control bits itself.

Four control bits matter here. USR and OS say whether to count in user mode and in kernel (operating system) mode, EN enables the counter, and INT makes an overflow raise an interrupt. They sit in bits 16 to 23, where USR is worth 1, OS 2, INT 16 and EN 64, so all four set gives 83, which is 0x53.

**Animation: Building PERFEVTSEL for r1a8**
1. The x86 event-select layout, from the kernel's ARCH_PERFMON_EVENTSEL_* definitions. Bits 18, 19 and 21 (edge, pin control, any thread) are omitted here.
2. You supply the event code A8 and umask 01. Together that is 0x1A8, the r1a8 you pass to perf.
3. Counting in user and kernel mode sets USR and OS, and EN turns the counter on. Linux sets INT on every event, even for perf stat, so overflows can extend the count to 64 bits. The register now holds 0x5301A8.
4. The :u modifier (user only) clears OS: 0x5101A8. Kernel-mode occurrences are no longer counted, so the same workload gives a smaller number.
5. Sampling needs no new bit: INT is already set. The kernel just preloads the counter so it overflows after the chosen period, and the overflow interrupt takes the sample.

Programs never write these registers directly. Linux exposes the PMU through one system call, `perf_event_open(attr, pid, cpu, group_fd, flags)`. The `perf_event_attr` struct names the event (`type`, `config`) and options such as `exclude_kernel` and `sample_period`. `pid` and `cpu` choose what to watch: `pid = 0, cpu = -1` means "this thread, on any CPU". `group_fd` can name another event's file descriptor so the two are scheduled together as a group (lesson 3); -1 means no group. It returns a file descriptor; `read` on it returns the 64-bit count.

**Animation: Counting the instructions in one printf**
1. Describe the event: a generic hardware event (instructions retired), created disabled, user mode only. Adapted from the example in perf_event_open(2).
2. Open it for this thread (pid 0) on any CPU (-1), with no group leader (-1). The kernel picks a counter; on Intel this event can use the fixed instructions counter.
3. Reset and enable just before the region of interest, so only the printf is measured.
4. Disable right after, then read the 64-bit total. The exact number depends on the libc and CPU, so it is not shown here.

Hardware counters are narrower than 64 bits; the kernel extends them to 64 bits in software. For **sampling**, it exploits the wrap. To get an interrupt every `period` events, it writes `-period` (masked to the counter width) into the counter. After exactly `period` increments the counter wraps to zero and fires the overflow interrupt, which x86 delivers as an NMI (defined above), so it can sample even code that runs with interrupts disabled.

**Animation: A toy 8-bit counter with period 5**
1. Toy model: an 8-bit counter (real ones are wider). For period 5 the kernel writes -5 mod 256 = 251.
2. Each occurrence of the event adds one: 252, 253, 254, 255. No interrupt yet.
3. The 5th event wraps 255 to 0. That overflow raises the interrupt, the kernel records a sample and writes 251 again for the next period.

**Quiz:** Using the same toy 8-bit counter, what value must the kernel write so that it overflows after exactly 10 events?
A. 10
B. 245
C. 246
D. 255

*Answer:* C. 246. The kernel writes -period masked to the counter width: -10 mod 256 = 246. Ten increments take it to 256, which wraps to 0 and overflows. 245 would need 11 events.

**Quiz:** You run `perf stat -e r1a8:u` instead of `r1a8`. What changes in the event-select register?
A. The OS bit is cleared, so occurrences in kernel mode are not counted
B. The event code becomes 0x1A9
C. The INT bit is set, so it starts sampling
D. Nothing; modifiers only change how perf prints the result

*Answer:* A. The OS bit is cleared, so occurrences in kernel mode are not counted. Modifiers like :u and :k map to privilege filtering (exclude_kernel, exclude_user). On x86 that becomes the OS and USR bits of the event-select register. The event code and umask stay 0xA8 and 0x01.

## Lesson 3: perf stat: counting, multiplexing and scaled estimates

**Counting mode** is the simplest use of the PMU: program a counter, let the workload run, read the total. `perf stat` does exactly that, one file descriptor per event per thread or CPU. Modifiers restrict when an event counts: `cycles:u` counts only user mode, `cycles:k` only kernel mode.

The interesting part starts when you ask for more events than there are counters.

```
perf stat -B -e cycles,cycles ./noploop 1
    2,812,305,464 cycles
    2,812,304,340 cycles

perf stat -B -e cycles,cycles,cycles ./noploop 1
    2,809,725,593 cycles     (scaled from 74.98%)
    2,810,797,044 cycles     (scaled from 74.97%)
    2,809,315,647 cycles     (scaled from 75.09%)
```
*From the perf wiki tutorial (the page does not name the machine). With a third copy of the event there were not enough counters, so each ran about 75% of the time.*

When events outnumber counters, the kernel **time-multiplexes** them. On a timer (by default every `1000/HZ` ms, where HZ is the kernel's timer-interrupt rate per second, chosen when the kernel is built and commonly 250 or 1000; tunable per PMU in `perf_event_mux_interval_ms` under sysfs) it rotates its list of flexible event groups. Events are flexible unless opened as *pinned*, which asks to stay on a counter all the time, and a lone event counts as a group of one. On each rotation the first one moves to the back, and as many as fit are put on the counters. Each event records two times: `time_enabled` (how long it was requested) and `time_running` (how long it was actually on a counter).

**Animation: 6 events sharing 4 counters, with a phase change**
1. Simplified round robin: tick 0 puts events 0 to 3 on the 4 counters. Events 4 and 5 wait. The workload is in phase A, where event 2 and event 5 both count cache misses at 2 million per tick.
2. Each tick the first event moves to the back. By tick 3, event 2 has run during all of phase A, while event 5 only ran during tick 2.
3. After 6 ticks every event ran 4 of 6 ticks (66.7%). Fair in time, but event 2 saw 6 million misses and event 5 only 2 million, though both measure the same thing.

$$
\text{estimate} = \text{raw count} \times \frac{\text{time\_enabled}}{\text{time\_running}}
$$
*perf scales each multiplexed count up to the whole run. The man page and perf wiki both stress that the result is an estimate, not a count.*

**Predict:** In the figure, the true number of misses is 3 ticks x 2 million = 6 million. Event 2 read 6 million raw, event 5 read 2 million raw, each with time_running / time_enabled = 4/6. What will perf report for each?

*Answer:* Event 2: 6M x 6/4 = **9 million** (50% too high). Event 5: 2M x 6/4 = **3 million** (50% too low). Scaling assumes the event rate was the same while the event was off the counter. When the workload changes phase, that assumption breaks and the error can go either way.

**Animation: True versus scaled counts (millions)**
1. Raw counts only cover the ticks each event was on a counter.
2. Scaling multiplies by 6/4. One estimate overshoots to 9 million, the other undershoots to 3 million. The true value is 6 million.

> **warn:** A percentage in parentheses after a `perf stat` line, like `(74.98%)`, means that event ran only that fraction of the time and was scaled. Treat such numbers as estimates, and be most suspicious when the workload has phases.

Three `perf stat` options answer the phase problem directly instead of hiding it in one scaled total:

- `-I 1000` prints the count deltas every 1000 ms, so a phase change shows up as rows that differ. The man page warns that intervals under about 100 ms can cost a lot of overhead.
- `-A` (`--no-aggr`) prints one line per CPU instead of summing them; `--per-thread` gives one line per thread when you attach with `-p` or `-t`.
- `-r 5` runs the command 5 times and prints the mean with its standard deviation, so you see run-to-run noise.

In the figure above, interval output would have shown event 2 and event 5 both counting misses only in the first half, which the scaled totals of 9 and 3 million hide.

```
% perf stat -a --topdown -I1000
#           time  %  tma_retiring  %  tma_backend_bound  %  tma_frontend_bound  %  tma_bad_speculation
     1.001141351              11.5                  34.9                   46.9                     6.7
     2.006141972              13.4                  28.1                   50.4                     8.1
     3.010162040              12.9                  28.1                   51.1                     8.0
     4.014009311              12.5                  28.6                   51.8                     7.2
     5.017838554              11.8                  33.0                   48.0                     7.2
```
*Documented example from the kernel's tools/perf/Documentation/topdown.txt (columns respaced). Each row covers one second: backend bound moves between 28.1 and 34.9 percent, which a single total would average away.*

Ratios are worse: if `cache-references` and `cache-misses` ran during different slices, their quotient mixes different instructions. **Event groups** fix this. The kernel schedules a group as a unit, only when all its members fit, so their values cover the same executed instructions and can be divided meaningfully. In perf, braces make a group: `perf stat -e '{L1-dcache-loads,L1-dcache-load-misses}'`. A group cannot hold more events than there are counters; `perf stat -M` asks for a **metric**, a named formula over several events such as IPC, and puts each metric's events in a weak group (`:W`) that falls back to ungrouped if it cannot be scheduled. Lesson 4 reads a group from inside a program.

> **tip:** To avoid scaling: measure fewer events per run, use groups for anything you will divide, and, as root, disable the NMI watchdog (`echo 0 > /proc/sys/kernel/nmi_watchdog`) to free the counter it pins.

**Quiz:** You need an accurate L1 miss ratio, but you also asked perf for 10 other events, and every line shows about (40%). What is the best fix?
A. Run longer, since scaling error always averages out
B. Multiply both counts by 2.5 yourself
C. Put the two L1 events in one group with braces, or measure them in a run of their own
D. Switch to sampling mode with perf record

*Answer:* C. Put the two L1 events in one group with braces, or measure them in a run of their own. Grouped events are scheduled together, so both counts cover the same instructions and their ratio is valid for the slices the group ran in, even if it is multiplexed. Running longer does not fix phase-dependent bias, and scaling by hand is what perf already does.

**Quiz:** A pinned event cannot get a counter. What does the perf_event_open man page say happens?
A. It goes into an error state and read returns end-of-file until it is re-enabled
B. It is multiplexed like any other event
C. The kernel evicts the NMI watchdog to make room
D. The count is silently reported as zero forever

*Answer:* A. It goes into an error state and read returns end-of-file until it is re-enabled. Pinned asks for the event to always be on the PMU. If that is impossible it does not fall back to multiplexing: it enters an error state where read(2) returns 0 bytes until it is disabled and enabled again.

## Lesson 4: Counting a region from inside the program: groups, rdpmc, harnesses

`perf stat` counts the whole run, but you usually care about one loop. Tiny example: a program spends 0.9 s parsing input and 0.1 s in the kernel you are tuning. Its whole-run IPC is mostly the parser's, so a change to the kernel barely moves it.

Lesson 2 counted one event around a `printf`. To compute a ratio such as IPC or branch misses per 1000 instructions for a region, you need several counters that started and stopped at the same moments, and you want reading them to cost little next to the region itself.

The tool is the event group from lesson 3, opened by hand. Open the **leader** (say cycles) with `group_fd = -1` and `disabled = 1`, then open each **member** with `group_fd` set to the leader's file descriptor and `disabled = 0`. The man page explains that members do not start until the leader is enabled, and the kernel puts the whole group on counters together or not at all.

Set `read_format` on the leader to `PERF_FORMAT_GROUP`, which returns every member's value in one `read`, plus `PERF_FORMAT_TOTAL_TIME_ENABLED` and `PERF_FORMAT_TOTAL_TIME_RUNNING`, so you can tell whether the group was multiplexed. `PERF_IOC_FLAG_GROUP` in the `ioctl` argument makes reset, enable and disable act on all members at once.

```
struct read_format {          // returned with PERF_FORMAT_GROUP
    u64 nr;                   // number of events in the group
    u64 time_enabled;         // if PERF_FORMAT_TOTAL_TIME_ENABLED
    u64 time_running;         // if PERF_FORMAT_TOTAL_TIME_RUNNING
    struct {
        u64 value;            // the event's count
        u64 id;               // if PERF_FORMAT_ID
        u64 lost;             // if PERF_FORMAT_LOST
    } values[nr];
};
```
*Layout from perf_event_open(2). Optional fields appear only when their flag is set, so with just the three flags above each value is a single u64.*

**Animation: A three-event group around one region**
1. Describe the leader: cycles, user mode only, created disabled, and a read format that returns the whole group plus its enabled and running times.
2. Open the leader with no group (-1). It gets a file descriptor but counts nothing yet.
3. Open instructions and branch-misses with group_fd = lead. They are created enabled, but the man page says members wait for the leader.
4. Reset and enable the whole group just before the region. All three counters start together, so they see the same instructions.
5. Disable the group, then one read returns nr, both times and three values. Divide v[1] by v[0] for the region's IPC. The values depend on the machine.

**Quiz:** You open cycles and instructions as two separate events (no group), enable both around a loop, and other events are also open, so the kernel multiplexes. Why can instructions divided by cycles still be wrong?
A. The kernel resets ungrouped counters at every read
B. Ungrouped events are rotated on and off counters independently, so each may have counted a different slice of the loop
C. Two file descriptors cannot both be enabled at once
D. Cycles and instructions always share one counter

*Answer:* B. Ungrouped events are rotated on and off counters independently, so each may have counted a different slice of the loop. Only a group is scheduled as a unit. Two lone events each get their own time slices, so one may have run in the fast part of the loop and the other in the slow part. A group, read with time_enabled and time_running, covers the same instructions even if it is multiplexed, though only for the slices it ran in.

Each `read` is a system call: the program enters the kernel and comes back. Vince Weaver measured perf_event self-monitoring (ISPASS 2015) and notes that reading a counter register can itself take hundreds of cycles, and more when it must go through a system call; they found that default self-monitoring code (such as PAPI's) could cost up to an order of magnitude more than the older perfctr and perfmon2 interfaces: too much to wrap around a short region.

x86 has an instruction that reads a counter from user space, `rdpmc` (read performance-monitoring counter). Linux allows it once you `mmap` the event's file descriptor: the first page is a `perf_event_mmap_page`, where the kernel publishes `index` (which hardware counter the event sits on, plus one), `offset` (the count it has already saved), `pmc_width` (how many bits the hardware counter has) and `cap_user_rdpmc` (whether user-space reads are allowed).

```
struct perf_event_mmap_page *pc =
    mmap(NULL, getpagesize(), PROT_READ, MAP_SHARED, fd, 0);
u32 seq, idx; u64 count;
do {
    seq = pc->lock;             // seqlock: remember the version
    barrier();
    idx = pc->index;            // 0 means not on a counter now
    count = pc->offset;         // the part the kernel already saved
    if (pc->cap_user_rdpmc && idx) {
        s64 pmc = rdpmc(idx - 1);   // read the live counter
        pmc <<= 64 - pc->pmc_width; // sign-extend the narrow value
        pmc >>= 64 - pc->pmc_width;
        count += pmc;
    }
    barrier();
} while (pc->lock != seq);      // kernel changed it meanwhile: retry
```
*The read loop from perf_event_open(2), with the time fields left out. x86 Linux only.*

Why the retry loop? The kernel can move the event to another counter, take it off for multiplexing, or fold an overflow into `offset` at any moment. It bumps `lock` (a **seqlock**: a version number readers check) whenever it changes the page, so if `lock` changed while you read, you read again. `index` 0 means the event is not on a counter right now, and the count is just `offset`.

Three cautions from the sources. The man page says `rdpmc` is "not necessarily faster" than other methods, and since Linux 4.0 it works only while an event is enabled in your process. Weaver found the first access to the mapped page takes a page fault that costs thousands of cycles, fixed by touching the page or mapping it with `MAP_POPULATE`. And the kernel's topdown.txt warns against instrumenting tiny regions such as single basic blocks, because out-of-order overlap makes the result inaccurate.

**Predict:** On macOS, `proc_pid_rusage` returns your process's instructions and cycles with no special permission (the same totals `/usr/bin/time -l` prints). It is a system call, like `read`. Read it twice in a row: what will the empty region show?

*Answer:* Not zero. In one run (clang -O2, other jobs running) the empty region showed **6,623 instructions**, and one read cost about **440 ns** in a loop of 100,000 reads. That is the price of the call itself, most likely the kernel work done to answer it. So make the region much larger than the read, or subtract an empty-region measurement.

```
// region.c: count a region on macOS without special permission
#include <libproc.h>
static void counts(uint64_t *ins, uint64_t *cyc) {
  struct rusage_info_v4 ri;      // this process's running totals
  proc_pid_rusage(getpid(), RUSAGE_INFO_V4, (rusage_info_t *)&ri);
  *ins = ri.ri_instructions; *cyc = ri.ri_cycles;
}
...
counts(&i0, &c0);
for (int r = 0; r < reps; r++) {        // 10,000 sums of 4096 ints
  long s = 0;
  for (int i = 0; i < N; i++) s += v[i];
  sink = s;                              // volatile: the result is used
}
counts(&i1, &c1);

$ clang -O2 -fno-vectorize -fno-slp-vectorize -fno-unroll-loops region.c
$ ./a.out
empty region      :     6623 instructions    19743 cycles
sum, result used  :     5.00 instructions/element  IPC 4.87
sum, result unused:   0.0002 instructions/element
one counter read  :      436 ns
$ clang -O2 region.c && ./a.out           # vectorized build
sum, result used  :     0.76 instructions/element  IPC 5.15
```
*Excerpt of region.c, run on an arm64 core under macOS 26.7.1 (clang 21) while other jobs were running. The empty-region cycles vary between runs; the instruction counts repeat to within about 0.5% (6,623 or 6,648 for the empty region in reruns).*

**Animation: Instructions per element, same source, three builds**
1. The scalar loop body is 5 instructions (ldrsw, add, add, cmp, b.ne in the disassembly), and the counter says 5.00 per element. The benchmark measures the work you think it does.
2. Let the compiler vectorize and each widening add (saddw) sums 2 ints into 64-bit lanes: 12 instructions per 16 ints, 0.76 per element. Still real work, just less of it.
3. Drop the volatile store and the compiler deletes the loop: 0.0002 instructions per element, too small to see. A time from this build would be timing nothing.

That is how counters **validate a benchmark**. Before trusting a time, compute how many instructions the work must take and compare with the count per iteration. A count far below the minimum means the work was hoisted out of the loop or deleted. The counter is the cheap way to catch it, and using the result (as the volatile store above does) is the usual fix.

Harnesses do the bookkeeping for you. Google Benchmark takes `--benchmark_perf_counters=CYCLES,INSTRUCTIONS` (names decoded by the libpfm library, so they are platform specific), collects them at the same boundaries as its timer and reports them as user counters. PAPI's high-level API brackets a region with `PAPI_hl_region_begin` and `PAPI_hl_region_end` and takes events from the `PAPI_EVENTS` environment variable, and LIKWID marks regions with `LIKWID_MARKER_START` and `LIKWID_MARKER_STOP`, activated by `likwid-perfctr -m`.

> **key:** To count a region: one group (leader disabled, members following), one read with PERF_FORMAT_GROUP and both times, and a region much longer than the read. Then check the instructions per iteration against what the work needs.

**Quiz:** A benchmark of a function that needs at least 30 instructions per call reports 2 instructions per iteration and a very fast time. What is the most likely explanation?
A. The CPU fused the 30 instructions into 2 micro-ops
B. The counter overflowed and wrapped
C. The instructions counter excludes user mode
D. The compiler hoisted or deleted the work, so the loop no longer calls the function each iteration

*Answer:* D. The compiler hoisted or deleted the work, so the loop no longer calls the function each iteration. Instructions retired counts architectural instructions, so fusion does not shrink it, and the kernel extends counters to 64 bits. Far fewer instructions than the work needs means the work is not there: the benchmark is measuring an empty loop.

## Lesson 5: perf record: sampling on overflow, and the skid problem

**Sampling mode** answers *where* events happen. Set `sample_period = N` and every N-th occurrence overflows the counter (as in lesson 2). The kernel then writes a **sample** into a ring buffer that user space has mapped with `mmap`: at least the instruction pointer (IP), optionally the call stack (`perf record -g`, which walks frame pointers by default, so code built without them needs `--call-graph dwarf`, or `--call-graph lbr` on recent Intel cores), timestamps and more. `perf record` copies that buffer into `perf.data`, and `perf report` counts samples per function.

**Animation: One sample, from overflow to perf.data**
1. perf asks the kernel for a sampling event; the kernel preloads the counter with minus the period.
2. The program runs. Every event increments the counter; nothing else happens, so counting costs nothing per event.
3. On the N-th event the counter wraps. The PMU raises an interrupt (an NMI on x86), stopping the program wherever it currently is.
4. The kernel records IP and stack into the mmap ring buffer, reloads the counter, and resumes the program. perf drains the buffer to perf.data.

There are two ways to set the rate:

- **Fixed period** (`perf record -c N`): one sample every N events.
- **Frequency** (`-F hz`): the kernel adjusts the period each timer tick to hit a target number of samples per second. This is perf record's default; the current perf source sets it to 4000 Hz.

With cycles at a steady 3 GHz, `-c 3000000` gives 1000 samples per second, and 4000 Hz corresponds to a period of about 750,000 cycles (3 billion / 4000).

A profile is a statistical estimate. If a function really owns a share $p$ of the event, each sample lands in it with probability $p$, so out of $N$ samples the number landing in it is roughly binomial: its mean is $Np$ and its standard deviation is $\sqrt{Np \times (1-p)}$. Dividing the spread by the mean gives the relative error, about $\sqrt{(1-p)/(Np)}$. For a 10 s run at 4000 Hz ($N$ = 40,000) and a 1% function, that is 400 samples give or take 20, or about 5%.

**Animation: Relative error of a function's sample share**
1. Binomial approximation. A 1% function needs tens of thousands of total samples before its percentage is accurate to about 5%.
2. A function at 0.1% stays noisy much longer: even at 40,000 samples the error is about 16%. Do not chase tiny entries in a short profile.
3. Big functions converge fast: at 20% share the error is about 1% at 40,000 samples.

You can sample on any event, not just cycles. `perf record -e LLC-load-misses -c 100` takes a sample every 100 last-level cache load misses, so the profile shows **where the misses happen** rather than where the time goes. That is often the bridge from "IPC is low" to the exact loop that needs fixing.

There is a catch called **skid**: the number of instructions that execute between the event and the moment the kernel captures the IP. The interrupt takes time to arrive, and an out-of-order core has many instructions in flight, so the recorded IP is usually *after* the instruction that caused the event. The perf wiki notes the distance can be several dozen instructions or more if branches were taken. The fix is precise sampling, requested by adding `:pp` to the event; the figure shows the difference, and the details follow.

**Animation: Where the sample lands, with and without precise mode**
1. Simplified loop. The load at index 0 misses the cache; that is the event that overflows the counter.
2. Without precise mode the interrupt arrives a few instructions later, and the sample blames index 3. perf annotate, which shows samples per instruction, will show the jne as hot, which is misleading.
3. With :p (precise_ip 1) on Skylake and older Intel cores, PEBS skid is constant but off by one: the record holds the IP of the instruction after the event, so the add at index 1 gets the blame.
4. With :pp on Haswell and later, the PEBS record also holds the eventing IP, the load itself, and the kernel uses it and marks the sample exact. Older Intel cores get an LBR-based fix instead; AMD uses IBS.

The `precise_ip` field of `perf_event_attr`, set by the `p` modifier, asks for less skid (each p adds one, so `:pp` asks for 2): `0` arbitrary skid, `1` constant skid, `2` requested zero skid, `3` must have zero skid. On Intel this uses **PEBS** (precise event-based sampling) and on AMD **IBS** (instruction-based sampling); only some events support it. When a sample's IP is exact, the kernel marks it with `PERF_RECORD_MISC_EXACT_IP`. Example: `perf record -e cycles:pp`.

Why `:p` and `:pp` can differ on Intel: in the PEBS formats up to Skylake, a record is written right after the event's instruction completes, so its IP field points at the **next** instruction. The kernel's PEBS code (arch/x86/events/intel/ds.c) calls this the "PEBS off-by-1 IP". With `precise_ip` 1 it reports that IP unchanged. With 2 or more it fixes it: Haswell and later cores also store an *eventing IP*, the instruction that caused the event, and the kernel uses it; on older cores it takes the last taken branch's target from the LBR (last branch record, the hardware log of recent branches), decodes forward from there to the recorded IP and reports the instruction before it. Only a successful fix sets the exact-IP flag. From Ice Lake on, adaptive PEBS records the eventing IP and every sample is marked exact, so `:p` and `:pp` agree.

Only events that the vendor's event list marks as PEBS-capable can be sampled this way. Arm's counterpart, the Statistical Profiling Extension (SPE), works differently and is covered in lesson 6 with the rest of precise memory sampling.

> **warn:** Without precise sampling, the "hot" instruction in `perf annotate` is often the one *after* the slow one, such as the instruction that consumes a load's result. Use `:pp` when you care about individual instructions.

**Quiz:** You sample cycles with `perf record -c 3000000` on a core running steadily at 3 GHz. The program uses 2 seconds of CPU time. About how many samples do you get?
A. 600
B. 2000
C. 4000
D. 8000

*Answer:* B. 2000. 2 s x 3 GHz = 6 billion cycles; one sample every 3 million cycles gives 2000 samples. The 4000 Hz default only applies with frequency mode, not with -c.

**Quiz:** A non-precise cache-miss profile puts most samples on an `add` that uses the value of the preceding load. What is the most likely reading?
A. The add instruction is unusually slow on this CPU
B. The profile is broken and should be discarded
C. Cache misses are caused by arithmetic instructions
D. The load is the real culprit; skid moved the recorded IP to a later instruction

*Answer:* D. The load is the real culprit; skid moved the recorded IP to a later instruction. Skid means the IP is captured some instructions after the event. The add depends on the load, so it is where the stall shows up. Re-record with :pp to have PEBS or IBS attribute the samples to the load itself.

**Quiz:** On a Skylake machine you profile a cache-miss event twice. With `:p` most samples land on the `add` right after a load; with `:pp` they land on the load. Which reading is right?
A. The :p profile, because :p means constant skid and is therefore more trustworthy
B. Neither: precise sampling cannot attribute cache misses
C. The :pp profile: :p reports PEBS's off-by-one IP, while :pp uses the eventing IP and points at the load
D. Both: the miss is shared between the load and the add

*Answer:* C. The :pp profile: :p reports PEBS's off-by-one IP, while :pp uses the eventing IP and points at the load. PEBS writes the IP of the next instruction. precise_ip 1 passes that through; precise_ip 2 and above use the eventing IP on Haswell and later (or an LBR fixup on older cores), so :pp blames the load that missed.

## Lesson 6: Precise memory sampling: data addresses, load latency, data source

Lesson 5 sampled `LLC-load-misses` and found the instruction that misses. Tiny example of why that is not enough: a hash-table lookup function has one load, `bucket = table[h]`, and it is called on three different tables. The profile says the load is hot. It cannot say which table, how slow the load was, or where the data came from.

A precise sample can carry all of that. The kernel's record layout for Haswell-era PEBS (`pebs_record_hsw` in arch/x86/events/intel/ds.c) has, next to the IP and registers, the **data linear address** (`dla`, the virtual address the load touched), a **data source** encoding (`dse`) and the load's **latency** in cycles (`lat`).

**Animation: One precise memory sample, field by field**
1. Illustrative values, not a measurement. An ordinary sample stops at the IP: which instruction, here the load on line 42.
2. The data address names the object: map it back to a symbol or a cache line and you know which table was touched.
3. The latency says how long the load took, here 312 cycles. On Intel it is use-latency, which includes pipeline queuing, not just the memory system.
4. The data source says which level answered (L1, fill buffer, L2, L3, local or remote DRAM), and the TLB field whether address translation missed.

The data source is a small code that the kernel maps to perf's generic memory levels. In ds.c's table for Sandy Bridge and later (newer cores patch a few entries), the codes include 0x01 L1 hit, 0x02 **LFB hit**, 0x03 L2 hit, 0x04 L3 hit, 0x07 L3 hit with a HitM snoop (another core held the line modified), 0x0c a local DRAM access and 0x0d a remote DRAM access. The LFB, line fill buffer, holds lines being fetched after a miss, so an LFB hit means the load found its line already on the way.

`perf mem` packages this. `perf mem record` samples loads and stores; `--ldlat N` keeps only loads slower than N cycles (perf's source defaults to 30), and is supported on Intel, Arm64 and some AMD parts, where the man page gives the IBS range as 128 to 2048 cycles. `perf mem report` then sorts by memory-specific keys.

```
# Linux
perf mem record -- ./app             # sample loads and stores
perf mem record --ldlat 50 -- ./app  # keep only loads slower than 50 cycles
perf mem report --sort=mem,symbol_daddr   # where the data came from, which object
perf mem report --sort=dcacheline         # which 64-byte lines are hot
perf mem report --sort=tlb,data_page_size # TLB misses, page sizes
```
*Options and sort keys from the perf-mem(1) man page.*

One more difference from `perf report`. `perf mem report` computes overhead from each sample's **weight** (the latency), not from the sample count. The man page's example: two samples with the same period, one in `strcmp` with weight 20 and one in `memcpy` with weight 180. Plain `perf report` shows 50% each; `perf mem report` shows memcpy at 180 / 200 = 90%. That is the point: one slow load matters more than many fast ones.

**Animation: Same two samples, counted two ways (percent)**
1. By sample count, as perf report does: one sample each, 50% each.
2. By weight, as perf mem report does: 20 / 200 = 10% and 180 / 200 = 90%. The RAM hit in memcpy dominates.

```
$ perf mem report -s mem,snoop
# Overhead       Samples  Memory access                     Snoop
# ........  ............  ................................  ......
    47.99%          1509  L2 hit                            N/A
    25.08%           338  core, same node Any cache hit     HitM
    10.24%         54374  N/A                               N/A
     6.77%         35938  L1 hit                            N/A
     6.39%           101  core, same node Any cache hit     N/A
     3.50%            69  RAM hit                           N/A
     0.03%           158  LFB/MAB hit                       N/A
     0.00%             2  Uncached hit                      N/A
```
*Documented example output from the perf-mem(1) man page.*

**Predict:** In that output, L1 hits have 35,938 samples but only 6.77% overhead, while L2 hits have 1,509 samples and 47.99%. What explains the flip, and which line should you look at first?

*Answer:* Overhead is weighted by latency. Each L1 hit costs a few cycles, so even tens of thousands of them add little; each L2 hit costs more, and together they carry half the weighted cost. Start with the L2 hits, then the 25.08% HitM row: HitM means another core had the line modified, which is the signature of true or false sharing. `perf c2c`, perf's cache-to-cache contention tool, is built for that case.

AMD and Arm reach the same data by another route. On AMD, `perf mem` uses IBS Op, instruction-based sampling of operations. On Arm64 it uses **SPE**, the Statistical Profiling Extension. The perf-arm-spe man page describes it: instead of interrupting on a counter overflow, the hardware picks an operation at a programmable interval (with a random perturbation), tracks that one operation through the pipeline, and writes a record with its PC, latency, data address and data origin to a memory buffer. The interrupt comes only when the buffer fills.

So SPE samples are precise by construction, but statistical: not every memory operation is seen, only one sampled operation is in flight at a time, there is no call graph, and the man page notes that the meaning of the data source is implementation defined.

Everything so far is a **core** event. The **uncore**, in the pmu-tools definition the part of the CPU that is not a core, has its own PMUs: the last-level cache, the interconnect and the memory controllers. Memory-controller counters count DRAM column accesses (CAS commands), each moving one 64-byte line, so they measure achieved bandwidth for the whole socket, whoever caused it.

perf's metric file for Skylake-X defines `memory_bandwidth_read` exactly this way. Toy numbers: 1.5 billion `UNC_M_CAS_COUNT.RD` in 2 s is $1.5 \times 10^9 \times 64 / 10^6 / 2$ = 48,000 MB/s. Uncore event names differ between CPU generations, so check `perf list` on your machine. Compare it with the machine's peak DRAM bandwidth to see how close the program is to that limit.

$$
\text{read bandwidth (MB/s)} = \frac{\text{UNC\_M\_CAS\_COUNT.RD} \times 64}{10^{6} \times \text{duration in s}}
$$
*The memory_bandwidth_read metric from perf's Skylake-X metric file (skx-metrics.json). Add the write count for total bandwidth.*

> **warn:** Precise memory samples are statistical too: lesson 5's error bars apply. And the latency field is not a pure memory latency on Intel (it includes queuing in the pipeline), so compare loads with each other, not with a datasheet.

**Quiz:** `perf mem report --sort=mem,symbol_daddr` shows most of the weighted overhead on one array, with memory access "Remote RAM". Which fix fits?
A. Pad the array's elements to a cache line to stop false sharing
B. Place the array's memory on the NUMA node of the threads that use it, or run those threads where the memory is
C. Add branch hints around the loop
D. Raise --ldlat until the samples disappear

*Answer:* B. Place the array's memory on the NUMA node of the threads that use it, or run those threads where the memory is. Remote RAM means the line came from DRAM attached to another socket's memory controller (a NUMA machine: memory access time depends on which node holds the memory). The fix is NUMA placement: allocate the memory on the node whose threads use it, or move the threads. False sharing shows up as HitM, branch hints target bad speculation, and filtering samples hides the problem.

**Quiz:** A memory-controller PMU counts 600 million read CAS commands and 200 million write CAS commands during a 4 s run. What total DRAM bandwidth does perf's formula give?
A. 12,800 MB/s
B. 9,600 MB/s
C. 3,200 MB/s
D. 51,200 MB/s

*Answer:* A. 12,800 MB/s. Each CAS moves 64 bytes: (600 + 200) million x 64 = 51.2 billion bytes, divided by 10^6 and by 4 s gives 12,800 MB/s. 9,600 counts only reads; 51,200 forgets to divide by the 4 seconds.

## Lesson 7: Reading the numbers: generic events, pitfalls and top-down

Names like `cycles`, `instructions`, `cache-misses` and `branch-misses` are **generic events**: the kernel maps each to a CPU-specific event if one exists. Their meaning is not identical everywhere. The man page says `cache-misses` *usually* means last-level cache misses and that `cache-references` may include prefetches and coherency messages, depending on the CPU. Always check `perf list` and the vendor's event description before comparing machines. perf also has **software events**, such as `task-clock` (CPU time used) and `page-faults`, which the kernel counts itself without the PMU.

Other traps from the docs:

- `cycles` counts unhalted core cycles, so it changes with frequency scaling (the CPU lowering or raising its clock speed to save power or to boost) and does not count while the CPU is idle. `ref-cycles` ticks at a fixed rate.
- On hybrid CPUs, which mix performance cores and efficiency cores, events are per core type: perf prints separate `cpu_core/...` and `cpu_atom/...` lines (the efficiency cores descend from Intel's Atom line). Top-down is per core type too: on Alder Lake perf computes the efficiency cores' TopdownL1 from different events, with 5 slots per cycle.
- In a virtual machine, PMCs exist only if the hypervisor exposes them; otherwise perf prints `<not supported>`.
- Unprivileged users are limited by `kernel.perf_event_paranoid`: at 2 and above only user-space events of your own processes.

Raw counts need a framework to become a diagnosis. Intel's **Top-Down Microarchitecture Analysis** (Ahmad Yasin, 2014) uses **pipeline slots**: the core can issue a fixed number of micro-ops per cycle from the front end to the back end, its **issue width**, so slots = issue width x cycles. A core that issues 4 per cycle has 4,000 slots in 1,000 cycles. Every slot is classified into exactly one of four Level 1 categories:

- **Retiring**: the slot held a micro-op that eventually retired. Useful work.
- **Bad speculation**: the slot was used by work that was thrown away, mainly after branch mispredicts.
- **Frontend bound**: the front end failed to deliver a micro-op to the slot.
- **Backend bound**: a micro-op could not be accepted because execution resources or memory were busy. Level 2 splits it into memory bound (waiting for data from caches or DRAM) and core bound (waiting for execution units, such as a busy divider).

**Animation: The top-down tree, drilled one branch at a time**
1. Level 1 splits every slot into four buckets that add up to 100%.
2. Using a perf wiki run of perf bench mem memcpy, perf's built-in benchmark of memory copies: backend bound is the largest bucket at 43.9%, so that is the branch to open next.
3. Level 2 splits backend bound into core bound and memory bound, and the levels go deeper still. The next lesson drills this same memcpy run to its leaf, one perf run per level.

**Predict:** The perf wiki's `perf stat -M TopdownL1 perf bench mem memcpy` printed TOPDOWN.SLOTS = 72,813,380 with topdown-retiring = 18,560,273, topdown-fe-bound = 17,703,645, topdown-bad-spec = 4,568,682 and topdown-be-bound = 31,980,778. Compute the four percentages.

*Answer:* Divide each by slots: retiring 25.5%, frontend bound 24.3%, bad speculation 6.3%, backend bound 43.9%. The four counts add up to 72,813,378, within 2 of the slots count. Each is exactly 65, 62, 16 and 112 parts in 255 of the slots (rounded down). The reason: from Ice Lake on, the core keeps Level 1 in a metrics register, read together with the TOPDOWN.SLOTS fixed counter, that holds four 8-bit fractions adding up to 0xff (255) for 100%. perf multiplies each fraction by slots to print a count.

**Animation: TopdownL1 for perf bench mem memcpy (percent of slots)**
1. Computed from the counts above. Only a quarter of the slots did useful work.
2. Backend bound dominates, bad speculation is small: branch prediction is not the problem here, waiting in the back end is (memory or execution units; Level 2 decides which). That is where to drill next.

perf ships these as metrics: `perf stat -M TopdownL1` (or `--topdown`), then `perf stat -M tma_backend_bound_group` (tma for top-down microarchitecture analysis) to drill one level down, and so on; the next lesson walks the whole drill. The perf-stat man page warns that deeper levels need more events and so are less accurate; drilling one `_group` at a time keeps each run small. `perf list` names a "Sample with" event for many metrics, which you can pass to `perf record` to find the code responsible. Top-down only explains the CPU's time: if the program is mostly blocked on I/O or locks, look elsewhere first.

> **key:** A sound counter workflow: `perf stat` for IPC and TopdownL1, drill into the biggest bucket with grouped metrics, then `perf record` on the matching event with `:pp` to find the code, change it, and measure again.

**Quiz:** TopdownL1 shows 60% backend bound, and drilling down shows most of it is memory bound. IPC is 0.4. Which next step fits best?
A. Reduce branch mispredictions with likely/unlikely hints
B. Shrink the binary so it fits in the instruction cache
C. Sample a cache-miss event with :pp to find the loads responsible, then improve their locality
D. Ignore it: backend bound means the CPU is doing useful work

*Answer:* C. Sample a cache-miss event with :pp to find the loads responsible, then improve their locality. Memory bound means slots are lost waiting on data. Bad speculation and frontend fixes target other buckets. Precise sampling on a miss event points at the exact loads to restructure.

**Quiz:** On a cloud VM, `perf stat` prints `<not supported>` for cycles and instructions but shows task-clock and page-faults. Why?
A. The hypervisor does not expose the hardware PMU to this guest, so only software events work
B. perf is too old to know these events
C. The program ran too briefly to count any cycles
D. Those events need the :u modifier

*Answer:* A. The hypervisor does not expose the hardware PMU to this guest, so only software events work. task-clock and page-faults are software events maintained by the kernel. Hardware events need PMU access, which a guest only gets if the hypervisor virtualizes it.

## Lesson 8: Top-down below level 1: drilling to the bottleneck

Level 1 names a bucket; it does not name a fix. "Backend bound 44%" could be a cache-missing loop (fix the data layout) or a chain of slow divides (fix the arithmetic). The kernel's topdown.txt lists the level 2 nodes that split each bucket, and perf's metric files describe each one:

- **Frontend bound** splits into **fetch latency** (the front end delivers nothing for a while: instruction-cache or instruction-TLB misses, refetching after a mispredict) and **fetch bandwidth** (it delivers, but fewer micro-ops than the width: decoder limits, misses in the decoded micro-op cache, the DSB).
- **Bad speculation** splits into **branch mispredicts** and **machine clears** (the whole pipeline flushed for other reasons, such as memory-ordering conflicts or self-modifying code).
- **Backend bound** splits into **memory bound** and **core bound** (execution units overloaded, or dependency chains).
- **Retiring** splits into **light operations** (one micro-op per instruction) and **heavy operations** (instructions of two or more micro-ops, or microcoded sequences).

Below memory bound, level 3 says which level of the hierarchy the stalled loads were waiting on, each with a "Sample with" event in perf's Ice Lake metric file:

- **L1 bound**: stalled although loads hit L1, for example loads blocked behind older stores or missing the TLB. Sample with `MEM_LOAD_RETIRED.L1_HIT`.
- **L2 bound** and **L3 bound**: loads missed L1 (or L2) and waited for the next level. Shrink or block the working set (cache-hierarchy shows loop blocking).
- **DRAM bound** (named `tma_l3_miss_bound` on Ice Lake): stalled on external memory; below it, memory bandwidth versus memory latency. Sample with `MEM_LOAD_RETIRED.L3_MISS`. Fixes are locality, a smaller footprint, or prefetch-friendly access such as walking memory in order.
- **Store bound**: stalled on stores that needed a read-for-ownership (RFO) first: the core must fetch the line it is about to write. Sample with `MEM_INST_RETIRED.ALL_STORES_PS`.

The procedure, from the perf-stat man page and the perf wiki: run `perf stat -M TopdownL1`, pick the largest bucket, and run again with that metric's name plus `_group`. Repeat one group per run. The man page explains why: deeper levels need more events, so asking for a whole level at once forces multiplexing (lesson 3), while one group at a time keeps each run small. At the leaf, `perf list` (or `perf list -v`) names a "Sample with" event to pass to `perf record`, preferably with `:pp`.

The perf wiki ran exactly this on `perf bench mem memcpy` on a recent Intel core with TOPDOWN.SLOTS (the page does not name the model). Its four drill steps are the worked example of this lesson.

```
$ perf stat -M TopdownL1 perf bench mem memcpy
     72,813,380  TOPDOWN.SLOTS   # 25.5 % tma_retiring
                                 # 44.3 % tma_backend_bound
                                 # 24.3 % tma_frontend_bound
                                 #  6.0 % tma_bad_speculation
$ perf stat -M tma_backend_bound_group perf bench mem memcpy
     69,746,420  TOPDOWN.SLOTS   # 24.9 % tma_core_bound
                                 # 17.5 % tma_memory_bound
$ perf stat -M tma_core_bound_group perf bench mem memcpy
     70,285,910  TOPDOWN.SLOTS   # 31.2 % tma_ports_utilization
     14,057,182  CPU_CLK_UNHALTED.THREAD   #  0.1 % tma_divider
$ perf stat -M tma_ports_utilization_group perf bench mem memcpy
      3,282,823  UOPS_EXECUTED.CYCLES_GE_3  # 22.9 % tma_ports_utilized_3m (52.98%)
$ perf stat -M tma_ports_utilized_0 perf bench mem memcpy
      2,268,815  RESOURCE_STALLS.SCOREBOARD # 19.8 % tma_ports_utilized_0
$ perf record -e UOPS_EXECUTED.CYCLES_GE_3 perf bench mem memcpy; perf report
```
*Excerpts of the perf wiki's Top-Down Analysis page (other counter lines trimmed). (52.98%) marks a multiplexed event.*

**Animation: Drilling the memcpy run from level 1 to a leaf**
1. Level 1 (run 1): tma_backend_bound is the largest bucket at 44.3%, above its 20% threshold. Open that node.
2. Level 2 (run 2, -M tma_backend_bound_group): in this run backend bound works out to 42.4% (computed below), and core bound 24.9% beats memory bound 17.5%. So the copy is not mainly waiting for data.
3. Level 3 (run 3, tma_core_bound_group): the divider was busy in 0.1% of cycles, ports utilization is 31.2%. Descend into the ports.
4. Level 4 (run 4): 3 or more ports busy in 22.9% of cycles, the largest leaf. Its Sample with event, UOPS_EXECUTED.CYCLES_GE_3, goes to perf record.

Every percentage on that page can be recomputed from the printed counts with the formulas in perf's Ice Lake metric file (icl-metrics.json), which reproduce the wiki's numbers. Level 1 is each topdown count over their sum, with two corrections: `tma_backend_bound` adds $5 \times$ `INT_MISC.CLEARS_COUNT` / slots for slots lost recovering from clears, and `tma_frontend_bound` subtracts dropped micro-ops, and `tma_bad_speculation` is whatever is left (1 minus the other three). That is why run 1 prints 44.3% backend bound and 6.0% bad speculation next to the raw 43.9% and 6.3% of lesson 7.

Level 2 splits backend bound by the share of stall cycles that had a memory operation outstanding:

$$
\text{memory bound} = \frac{\text{STALLS\_MEM\_ANY} + \text{BOUND\_ON\_STORES}}{\text{STALLS\_TOTAL} + \text{1\_PORTS\_UTIL} + R \times \text{2\_PORTS\_UTIL} + \text{BOUND\_ON\_STORES}} \times B
$$
*B is tma_backend_bound and R is tma_retiring. Core bound is simply B minus memory bound, so the two children always add up to their parent.*

```
run 2 (-M tma_backend_bound_group), counts as printed:
  TOPDOWN.SLOTS                 69,746,420
  topdown-retiring              18,599,045   topdown-fe-bound   17,504,983
  topdown-be-bound              29,266,144   topdown-bad-spec    4,376,245
  INT_MISC.RECOVERY_CYCLES,cmask=1,edge  55,050
  CYCLE_ACTIVITY.STALLS_MEM_ANY  2,934,845   CYCLE_ACTIVITY.STALLS_TOTAL 6,667,954
  EXE_ACTIVITY.BOUND_ON_STORES   1,253,770
  EXE_ACTIVITY.1_PORTS_UTIL      1,769,443   EXE_ACTIVITY.2_PORTS_UTIL   1,775,168
```
*The counts from run 2 on the perf wiki page. INT_MISC.RECOVERY_CYCLES with cmask=1,edge is the encoding of INT_MISC.CLEARS_COUNT in perf's Ice Lake event list.*

**Predict:** Compute run 2's memory bound and core bound. First R = 18,599,045 / 69,746,417 (the sum of the four topdown counts), then B = 29,266,144 / 69,746,417 + 5 x 55,050 / 69,746,420.

*Answer:* R = 0.2667 and B = 0.4196 + 0.0039 = **0.4236**. The fraction is (2,934,845 + 1,253,770) / (6,667,954 + 1,769,443 + 0.2667 x 1,775,168 + 1,253,770) = 4,188,615 / 10,164,545 = 0.4121. Memory bound = 0.4121 x 0.4236 = **17.5%**, core bound = 42.4 - 17.5 = **24.9%**, exactly what perf printed. Core bound wins, so the next run opens tma_core_bound_group.

Deeper nodes change units. The perf metric descriptions define `tma_ports_utilized_1` as the fraction of **cycles** in which exactly one micro-op executed on all ports, computed as `EXE_ACTIVITY.1_PORTS_UTIL` / `CPU_CLK_UNHALTED.THREAD`; levels 1 and 2 are fractions of **slots**. From run 4's counts: 1,819,926 / 14,591,940 = 12.5% (1 port), 1,823,495 / 14,599,955 = 12.5% (2 ports), 3,282,823 / 14,324,185 = 22.9% (3 or more). So do not add numbers across levels.

Run 4 was multiplexed: `tma_ports_utilized_0` read 16.6%, and the wiki re-measured it on its own and got 19.8%. That is lesson 3's scaling error in a real tool.

**Animation: Level 4 under ports utilization (percent of cycles)**
1. Computed from run 4's counts: 12.5% of cycles used 1 port, 12.5% used 2, 22.9% used 3 or more. The largest leaf is busy ports, not starved ones.
2. The zero-ports metric read 16.6% while multiplexed and 19.8% measured alone. When a group shows a percentage in parentheses, re-measure the metric you care about on its own.

How far to trust a node? perf's metric files attach a threshold to each one, which perf uses to colour the value: `tma_backend_bound > 0.2`, `tma_memory_bound > 0.2` with its parent also above 0.2, `tma_ports_utilized_3m > 0.4` under flagged parents. By that rule the wiki's leaf at 22.9% is not flagged, and its final `perf record` captured a single sample ("Samples: 1"), which lesson 5's error bars say tells you almost nothing. A 12 ms benchmark is too short to drill this deep: run longer or loop the workload.

Intel publishes the full tree with formulas and thresholds, and perf's Intel metric files carry them. pmu-tools' `toplev` (for example `toplev -l2 program`) identifies the bottleneck with the same method on Intel, using its own event lists; Intel VTune, AMD uProf (pipeline utilization, Zen 4 and later) and Arm's topdown-tool offer the same kind of breakdown on their own hardware. AMD's Zen 4 has its own two-level metrics in perf, `PipelineL1` and `PipelineL2`, built on 6 dispatch slots per cycle and with an extra SMT contention bucket for slots given to the other hardware thread.

> **key:** Drill one node at a time: TopdownL1, then the largest node's _group, until a leaf above its threshold; then perf record its Sample with event with :pp. Children add up to their parent, levels deeper than 2 are often fractions of cycles, and a parenthesized percentage means measure that metric alone.

**Quiz:** TopdownL1 shows backend bound 55%. Its group shows memory bound 45%, and the next level shows DRAM bound (L3 miss bound) 38%. Which change is most likely to help?
A. Reorder branches so the likely path falls through
B. Unroll the loop to cut loop-overhead instructions
C. Shrink the working set or improve locality so fewer loads go to DRAM
D. Replace divides with multiplies

*Answer:* C. Shrink the working set or improve locality so fewer loads go to DRAM. Most lost slots are loads waiting on DRAM. Branch layout targets bad speculation, unrolling targets retiring or frontend work, and divides would show as core bound (tma_divider). Fewer DRAM accesses is the fix that matches the leaf.

**Quiz:** `perf stat -M tma_ports_utilization_group` prints `(34.73%)` after several lines. What should you do before acting on those numbers?
A. Re-run the specific metric you care about on its own, so its events are not multiplexed
B. Multiply each metric by 100 / 34.73
C. Ignore the percentage: metrics are exact by construction
D. Switch to TopdownL1, which is more detailed

*Answer:* A. Re-run the specific metric you care about on its own, so its events are not multiplexed. The parenthesized percentage means the events ran only about a third of the time and were scaled. The wiki's own example shows the error: 16.6% multiplexed against 19.8% measured alone. perf already scales; scaling again is wrong.

## Lesson 9: Lab: three loops that are slow for three different reasons

Time to run the workflow of lesson 7 on code you understand. The lab program has three kernels, each slow for a different reason: (a) a chain of dependent integer multiplies, (b) a random pointer chase over 256 MiB, the idea of the cache-hierarchy course's latency harness, here as an array of 8-byte indices (a single cycle from Sattolo's shuffle, so the prefetcher cannot help), and (c) a branch on random bytes that fit in L1. Two controls change one thing each: `mul4` splits the multiplies into four independent chains, and `sorted` sorts the bytes first.

The numbers here were measured on an arm64 core under macOS, which has no Linux perf and where reading most counters needs special permission. `proc_pid_rusage` from lesson 4 gives instructions and cycles, so every number below is measured, and the miss and top-down steps are given as Linux commands to run on your own machine.

```
// lab.c: ./lab mul | mul4 | chase | branch | sorted | phases
uint64_t mul(long n) {            // (a) each multiply waits for the last
  uint64_t x = 3;
  for (long i = 0; i < n; i++) x = x * 2862933555777941757ull + 3037000493ull;
  return x;
}
// mul4: the same 800 M multiplies as four independent chains a, b, c, d
uint64_t chase(long n) {          // (b) random cycle over 256 MiB
  uint64_t p = 0;                 // next[] built with Sattolo's shuffle
  for (long i = 0; i < n; i++) p = next[p];
  return p;
}
uint64_t branch(long reps) {      // (c) 16 KiB of random bytes, L1-resident
  uint64_t s = 0;
  for (long r = 0; r < reps; r++)
#pragma clang loop vectorize(disable) unroll(disable)
    for (int i = 0; i < BN; i++)
      if (bytes[i] > 127) { s += bytes[i]; __asm__ volatile(""); }
  return s;                       // the asm keeps a real branch (no csel)
}
// sorted: qsort(bytes) first, then the same branch loop
// Each kernel runs between counts() calls (proc_pid_rusage, lesson 4).
```
*The kernels of lab.c, written for this lesson. The disassembly confirms the loop bodies: madd, subs, b.ne for mul and ldr, subs, b.ne for chase.*

**Predict:** Predict before running: which kernel has the lowest IPC, and does any of them stay below Gregg's 1.0 line from lesson 1 without touching memory?

*Answer:* Chase is lowest by far: each step waits for a load from DRAM. The surprise is mul: it never misses a cache, yet a dependent chain of multiplies cannot overlap, so it also lands below 1.0. Compute-bound is not the same as high IPC.

```
$ clang -O2 lab.c -o lab        # arm64, macOS 26.7.1
$ for k in mul mul4 chase branch sorted; do ./lab $k; done
mul    0.710 s  2401421575 instr  3203164638 cycles  IPC 0.75  3.00 instr/step
mul4   0.180 s  1400291196 instr   802623207 cycles  IPC 1.74  1.75 instr/step
chase  0.859 s    35936775 instr  3907570679 cycles  IPC 0.01  4.49 instr/step
branch 0.708 s  4263977934 instr  3233368397 cycles  IPC 1.32  6.51 instr/step
sorted 0.145 s  4262869597 instr   662550706 cycles  IPC 6.43  6.50 instr/step
```
*Round 2 of three rounds run one at a time; the other rounds agree within a few percent, except branch (0.69 to 0.80 s) and the chase instruction count, which ranged from about 3.3 to 4.5 per step.*

**Animation: Measured IPC, one run**
1. mul retires 3 instructions every 4 cycles (3.2 billion cycles for 800 million steps): each multiply-add waits for the previous result.
2. mul4 does the same multiplies as 4 independent chains: about 1 cycle per multiply, 4x faster. Same work, the dependency was the limit.
3. chase: about 490 cycles (110 ns) per step, IPC 0.01. The core is idle-but-busy waiting on DRAM, exactly the func_b of lesson 1.
4. branch versus sorted: the same 6.5 instructions per byte, but sorting raises IPC from 1.32 to 6.43 and cuts the time 4.9x.

Now calibrate Gregg's threshold the way lesson 1 suggested: a CPU-bound loop and a memory-bound loop, then the midpoint. With mul4 (1.74) and chase (0.01) the midpoint is about 0.88, and mul at 0.75 would be called memory bound, though it never misses a cache. IPC alone cannot tell a latency-bound chain of arithmetic from a memory stall; that is what the top-down split between core bound and memory bound is for.

Two more readings. The sorted loop's IPC of 6.43 is far above the 4-wide peak of Gregg's server: the measured core is wider, so fraction of peak needs your own core's width. And chase shows 4.49 instructions per step for a 3-instruction loop most likely because the counts cover the whole process: at only 36 million instructions in total, other work done for the process during that 0.86 s is a visible share.

> **warn:** A low IPC says the core waited, not on what. Dependent arithmetic, cache misses and mispredicts can all give the same IPC; only miss counters and the top-down tree separate them.

On Linux, the next step for each kernel is a miss rate. Divide misses by thousands of instructions to get **MPKI** (misses per kilo-instruction), which, unlike a miss ratio, says how often the core is hit by a miss in the instruction stream. Then run TopdownL1 and drill with one group per run, then `perf record` the precise event and `perf annotate` to see the instruction.

$$
\text{MPKI} = \frac{\text{misses}}{\text{instructions} / 1000}
$$
*Use the same event group for both counts, so they cover the same instructions.*

```
# Linux equivalents
perf stat -e '{cycles,instructions}' ./lab chase
perf stat -e '{branches,branch-misses}' ./lab branch
perf stat -e '{LLC-loads,LLC-load-misses}' ./lab chase
perf stat -M TopdownL1 ./lab mul                 # Intel
perf stat -M tma_backend_bound_group ./lab mul   # drill (previous lesson)
perf stat -M PipelineL1 ./lab mul                # AMD Zen 4
perf record -e cycles:pp ./lab branch; perf annotate
perf mem record -- ./lab chase; perf mem report  # lesson 6
perf stat -I 1000 -e '{cycles,instructions}' ./lab phases
```
*The workflow of lessons 3 to 8 applied to lab.c. Event names are generic where possible; check perf list on your CPU.*

**Quiz:** For the chase kernel on an Intel machine, which TopdownL1 bucket and level 2 node should you expect to dominate?
A. Frontend bound, fetch latency
B. Bad speculation, branch mispredicts
C. Retiring, light operations
D. Backend bound, memory bound

*Answer:* D. Backend bound, memory bound. Every step is a load that misses to DRAM and the next step needs its result, so slots go unused waiting on memory: backend bound, then memory bound, and below it DRAM bound. The loop is 3 instructions and its branch is perfectly predictable.

**Quiz:** And for the random-byte branch kernel, before sorting?
A. Bad speculation, branch mispredicts
B. Backend bound, memory bound
C. Frontend bound, fetch bandwidth
D. Retiring, heavy operations

*Answer:* A. Bad speculation, branch mispredicts. The bytes fit in L1, so memory is not the issue. A branch taken on random data is unpredictable about half the time, and slots fetched down the wrong path are thrown away: bad speculation. Sorting makes the branch predictable, which is why the same instructions ran 4.9x faster (a branchless select is the other common fix).

Last, phases. `perf stat -I 1000` prints counts per interval; the lab's `phases` mode does the same by hand, reading the counters after each slice of work. The whole-run IPC of 0.34 describes neither phase: one half runs at 0.75 and the other at 0.01. A single total, and worse, a multiplexed one scaled from a slice of the run (lesson 3), can hide exactly this.

```
$ ./lab phases     # 4 slices of mul, then 4 of chase, counters read per slice
slice 0  mul    t=0.13 s  IPC 0.75
slice 1  mul    t=0.27 s  IPC 0.75
slice 2  mul    t=0.40 s  IPC 0.75
slice 3  mul    t=0.53 s  IPC 0.75
slice 4  chase  t=0.69 s  IPC 0.01
slice 5  chase  t=0.85 s  IPC 0.01
slice 6  chase  t=1.01 s  IPC 0.01
slice 7  chase  t=1.17 s  IPC 0.01
whole run           t=1.17 s  IPC 0.34
```
*Measured the same way; one run.*

**Animation: IPC per slice versus the whole-run IPC**
1. Per-slice readings show two flat phases: 0.75 while multiplying, 0.01 while chasing pointers.
2. The whole-run IPC of 0.34 is a cycle-weighted average that matches no part of the program. Look at intervals before believing a total.

> **tip:** On AMD, `perf stat -M PipelineL1` replaces TopdownL1 (Zen 4 metric names) and precise memory samples come from IBS; on Arm64 they come from SPE through `perf mem` or the arm_spe event. Generic events such as cycles, instructions and branch-misses exist on all three, but always confirm with `perf list`. On macOS, Instruments' CPU Counters template reads the counters, and recent versions add a CPU Bottlenecks mode that splits the core's capacity into four top-down style categories.

**Quiz:** Two builds of a service run at the same IPC and the same instructions per request, yet one is 20% slower. Which measurement explains it best?
A. Instructions per request alone, measured again
B. Cycles, ref-cycles and task-clock per request with -I intervals, to see whether the clock ran slower or requests waited off the CPU
C. The scaled total of 12 events in one multiplexed run
D. IPC with the NMI watchdog disabled

*Answer:* B. Cycles, ref-cycles and task-clock per request with -I intervals, to see whether the clock ran slower or requests waited off the CPU. Same IPC and the same instructions per request mean the same cycles per request, so the extra 20% is not inside the pipeline: either the clock ran slower (cycles against ref-cycles or task-clock shows it) or requests spent time off the CPU, blocked or descheduled. Intervals show when it happens. A heavily multiplexed run of many events is the least trustworthy option.

## Sources

- [perf_event_open(2) man page](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)
- [perf-stat(1) man page](https://man7.org/linux/man-pages/man1/perf-stat.1.html)
- [perf-list(1) man page (modifiers, raw events, groups)](https://man7.org/linux/man-pages/man1/perf-list.1.html)
- [perf wiki: tutorial](https://perfwiki.github.io/main/tutorial/)
- [perf wiki: Top-Down Analysis](https://perfwiki.github.io/main/top-down-analysis/)
- [Linux source: tools/perf/Documentation/topdown.txt](https://github.com/torvalds/linux/blob/master/tools/perf/Documentation/topdown.txt)
- [Linux source: arch/x86/include/asm/perf_event.h](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/perf_event.h)
- [Linux source: kernel/events/core.c (multiplexing rotation)](https://github.com/torvalds/linux/blob/master/kernel/events/core.c)
- [Linux kernel docs: perf events and tool security](https://docs.kernel.org/admin-guide/perf-security.html)
- [Brendan Gregg: CPU Utilization is Wrong](https://www.brendangregg.com/blog/2017-05-09/cpu-utilization-is-wrong.html)
- [Brendan Gregg: perf examples](https://www.brendangregg.com/perf.html)
- [Linux source: arch/x86/events/intel/ds.c (PEBS records, off-by-one IP, data source)](https://github.com/torvalds/linux/blob/master/arch/x86/events/intel/ds.c)
- [perf-mem(1) man page](https://man7.org/linux/man-pages/man1/perf-mem.1.html)
- [perf-arm-spe(1) man page](https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html)
- [Linux source: tools/perf/util/mem-events.c (default load latency)](https://github.com/torvalds/linux/blob/master/tools/perf/util/mem-events.c)
- [perf metrics: Ice Lake (icl-metrics.json)](https://github.com/torvalds/linux/blob/master/tools/perf/pmu-events/arch/x86/icelake/icl-metrics.json)
- [perf metrics: Skylake-X, incl. uncore bandwidth (skx-metrics.json)](https://github.com/torvalds/linux/blob/master/tools/perf/pmu-events/arch/x86/skylakex/skx-metrics.json)
- [perf metrics: AMD Zen 4 pipeline (pipeline.json)](https://github.com/torvalds/linux/blob/master/tools/perf/pmu-events/arch/x86/amdzen4/pipeline.json)
- [pmu-tools (toplev, ucevent)](https://github.com/andikleen/pmu-tools)
- [Weaver: Self-monitoring Overhead of the Linux perf_event Interface (ISPASS 2015)](https://web.eece.maine.edu/~vweaver/projects/perf_events/overhead/2015_ispass_overhead.pdf)
- [Google Benchmark: user-requested performance counters](https://github.com/google/benchmark/blob/main/docs/perf_counters.md)
- [PAPI high-level API](https://github.com/icl-utk-edu/papi/wiki/PAPI-HL)
- [LIKWID marker API tutorial](https://github.com/RRZE-HPC/likwid/wiki/TutorialMarkerC)
