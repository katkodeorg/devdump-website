# perf and flame graphs

How Linux perf samples stacks, how folded stacks become flame graphs, how to drill from a plateau to hot lines, why stacks break, and how off-CPU and differential graphs find the rest.

Performance · Core · 7 lessons · about 92 minutes · https://devdump.katkode.com/courses/perf-flame-graphs

Why it matters: perf is a CLI tool and needs symbols from builds you control.

Prerequisites: [Command line, shell and tooling: files, scripts, pipes and ssh](https://devdump.katkode.com/courses/study-command-line-shell-and-tooling.md), [Compilers and optimization levels (-O2, LTO, inlining)](https://devdump.katkode.com/courses/compiler-optimization-levels.md)

## What you will learn

- Explain why timed sampling at 99 Hz beats tracing for CPU profiling, and estimate the error from a sample count
- Fold perf script stacks by hand and compute self and total (children) shares
- Read a flame graph: width, top edges, alphabetical x-axis, and functions split across callers
- Drill from a plateau to hot lines and instructions with perf report and perf annotate, allowing for skid
- Diagnose broken stacks and choose between frame pointers, --call-graph dwarf and lbr
- Build a differential flame graph and decide when to normalize the counts
- Record and read an off-CPU flame graph weighted by blocked time, filtering idle threads
- Run an end-to-end perf workflow and name what a CPU profile cannot show

## Lesson 1: Why profilers sample stacks instead of timing every call

Your image tool takes 10 seconds and you want it faster. You could guess which function is slow, but guesses are often wrong. You could add a timer around every function, but that is **tracing**: it costs work on every call, so a function called millions of times gets slower just because you are watching it, and the result is distorted.

Brendan Gregg hit exactly this when inventing flame graphs in 2011: function tracing of a MySQL server was too expensive and perturbed the target, so Gregg switched to **timed sampling**.

**perf** is the profiler built into Linux: a command-line tool, maintained in the kernel source tree, that drives the kernel's performance event system to count or sample events. Many events come from **hardware performance counters**, registers in the CPU that count things such as clock cycles and can raise an interrupt after a chosen number of them.

**Sampling** means: each CPU is interrupted a fixed number of times per second (by a timer, or by perf's default cycles counter tuned to fire at that rate), and at each interrupt the kernel records what that CPU was running, including the full **stack trace** (the current function plus the chain of callers that led to it). Nothing runs on ordinary function calls, so the overhead depends on the sample rate, not on how busy the program is.

If a function appears in 30% of samples, it was on the CPU (or was an ancestor of what was on the CPU) roughly 30% of the time. What sampling cannot tell you is how many times a function was called.

```
# profile one command, 99 samples per second, with call stacks
perf record -F 99 -g -- ./imgproc in.png out.png

# or: every CPU in the system (-a) for 30 seconds
perf record -F 99 -a -g -- sleep 30

# summarize perf.data as text
perf report --stdio
```
*Linux perf: -F sets the sample frequency in Hz, -g records call graphs, -a samples every CPU in the system instead of one command, and the samples land in a file called perf.data.*

**Which event fires the samples?** By default `perf record` samples on the `cycles` hardware event, a generic event the kernel maps to the CPU's own cycle counter (perf wiki tutorial). Where the CPU's counters cannot be used, which is common in virtual machines, opening `cycles` fails and perf's source falls back to a software event driven by a kernel high-resolution timer: `cpu-clock` when sampling whole CPUs, `task-clock` for a single command. Gregg's perf page gives the explicit form for when the default command does not work: `perf record -F 99 -e cpu-clock -ag -- sleep 10`. The toy output in the next lesson says `cpu-clock` because we imagine it recorded with `-e cpu-clock`. Sampling on other hardware events, and the skid that comes with them, is taught in the hardware performance counters course.

**Animation: What happens on one perf sample**
1. About every 1/99 of a second the timer on this CPU fires and interrupts whatever is running, here a thread inside convolve().
2. The kernel reads the instruction pointer (the register holding the address of the instruction being run), then walks the stack to collect the chain of return addresses. This walk is what -g turns on.
3. The sample (process id and thread id, time, CPU, addresses) is written into a per-CPU memory buffer shared with user space. The interrupted thread then resumes.
4. The perf record process drains the buffer and appends raw records to perf.data. Addresses are not turned into names yet; that happens later in perf report or perf script.

How often to sample? `-F 99` asks for 99 samples per second per CPU. If you give no `-F` or `-c` (`-c` sets a fixed count of events between samples instead of a rate), current perf defaults to 4000 Hz (set in its source, `builtin-record.c`). Two **sysctls** limit it; a sysctl is a kernel setting that root can read or change at run time with the `sysctl` command or through a file under /proc/sys. The kernel caps the rate at the `kernel.perf_event_max_sample_rate` sysctl, and if sample handling uses more CPU than `kernel.perf_cpu_time_max_percent` allows, it lowers the rate itself.

**Predict:** Gregg's examples use 99 Hz, not 100 Hz. A background job runs for 2 ms at the start of every 10 ms tick, so it really uses 20% of a CPU. What could a 100 Hz profiler report for it?

*Answer:* Anything from 0% to 100%. A 100 Hz sampler fires every 10 ms, exactly in step with the job, so every sample lands at the same phase of the job's cycle: always inside the 2 ms burst, or always outside it. At 99 Hz the sample phase drifts a little each period and sweeps across the whole cycle, so the estimate lands near the true 20%.

**Animation: Lockstep sampling: 30 s of a job busy 2 ms of every 10 ms**
1. The truth: the job is busy 2 ms out of every 10 ms, which is 20% of one CPU.
2. At 100 Hz all 3000 samples hit the same phase. Starting 0.5 ms into the cycle, every sample sees the job (100%); starting at 5 ms, none do (0%).
3. At 99 Hz the 2970 samples drift across the cycle: 570 and 600 hits give 19.2% and 20.2%, close to the truth either way. Simplified model: real timers also jitter.

A profile is a statistical estimate, so small shares need enough samples. If a function's true share is $p$ and you take $n$ independent samples, the measured share has a standard error of about $\sqrt{p(1-p)/n}$. Here is where it comes from. Each sample is a yes or no: the function is on the stack with probability $p$, so one sample scores 1 or 0, with mean $p$ and variance $p(1-p)$. The measured share is the average of $n$ such independent scores, and averaging $n$ independent values divides the variance by $n$, giving $p(1-p)/n$. The square root of that variance is the **standard error**, the typical gap between the measured share and the true one. A 95% margin is roughly twice that.

$$
\text{margin}_{95\%} \approx 1.96\sqrt{\frac{p(1-p)}{n}}
$$
*Why 1.96: the hit count is binomial, which for large n is close to a normal bell curve, and a normal value lands within 1.96 standard errors of its mean 95% of the time. Example: p = 0.10 and n = 990 samples (99 Hz for 10 s on one busy CPU) gives about 1.9 percentage points.*

**Animation: How many samples do you need?**
1. A function at 10%: with 990 samples the margin is about 1.9 points; with 2970 (30 s) it is about 1.1.
2. A 2% function is easier to pin down in absolute terms (0.9 points at 990 samples) but that is still almost half its size.
3. The worst case is p = 0.5: about 3.1 points at 990 samples. Quadrupling n only halves the margin.

> **key:** A sampling profiler answers one question: what fraction of CPU samples had this function on the stack? It is cheap because work happens per sample, not per call, and it is approximate because it is a sample.

> **warn:** Raising the frequency is not free. Every sample means an interrupt, a stack walk and a record written to disk. Gregg suggests going up toward 997 Hz (like 99, just below a round number, so it avoids lockstep) only when you need finer resolution, for example to catch short bursts.

**Quiz:** You profile with `perf record -F 99 -a -g -- sleep 10` on an 8-CPU machine where every CPU is busy. Roughly how many samples do you get?
A. 7920
B. 99
C. 990
D. 320,000

*Answer:* A. 7920. -F is per CPU and -a samples all CPUs: 99 x 10 s x 8 CPUs = 7920. 990 would be one CPU. 320,000 is what perf's 4000 Hz default would give on all 8 CPUs.

**Quiz:** A teammate says: 'The profile shows parse_header in 0.4% of 990 samples, so it costs 0.4% of runtime, and the call count must be small.' What is wrong?
A. Nothing, both conclusions follow from the profile
B. Sampling overcounts short functions, so the real share is lower
C. 0.4% of 990 is about 4 samples, so the share is very uncertain, and sampling says nothing about call counts
D. perf only samples the main thread, so the share is wrong

*Answer:* C. 0.4% of 990 is about 4 samples, so the share is very uncertain, and sampling says nothing about call counts. Four samples give a very rough estimate (the margin is about as large as the value), and a sampler never sees calls, only which code was on the CPU when the timer fired. A function could be called a million times and still appear rarely if each call is tiny.

## Lesson 2: From perf.data to folded stacks

`perf.data` is a binary file of raw samples. Two commands read it. `perf report` builds an interactive or text tree. `perf script` prints every sample as text: a header line with the command name, thread ID, CPU, timestamp and event, then one line per stack frame with the address, symbol (the function name that address falls in, looked up in the binary's symbol table) and the binary it came from, **leaf first** (the running function at the top, its callers below).

```
imgproc 4211 [002] 5123.456789: cpu-clock:
        5555555551a9 convolve (/home/u/imgproc)
        555555555312 blur (/home/u/imgproc)
        555555555488 process (/home/u/imgproc)
        555555555601 main (/home/u/imgproc)
        7ffff7c29d90 __libc_start_call_main (/usr/lib/x86_64-linux-gnu/libc.so.6)

imgproc 4211 [002] 5123.466890: cpu-clock:
        555555555a77 inflate (/home/u/imgproc)
        ...
```
*Simplified perf script output for two samples of our toy program. Real output also has the sample period and symbol offsets like +0x29: how many bytes past the start of the function the sampled instruction sits (0x29 is 41).*

Thousands of these blocks are unreadable, but most of them are identical. **Folding** (also called collapsing) turns each sample into one line: reverse the frames so the root comes first, join them with semicolons, and count how many samples had exactly that stack. This is what `stackcollapse-perf.pl`, a Perl script from Gregg's FlameGraph repository, does, and it strips offsets so `convolve+0x29` and `convolve+0x31` merge.

One detail for real data: `perf script` prints each sample's **period** (the amount of the event one sample stands for; for `cpu-clock` it is nanoseconds), and stackcollapse-perf.pl adds up periods instead of counting lines. With `cpu-clock` at `-F 99` every period is roughly 10 ms, so the totals stay proportional to sample counts, just in bigger units. The toy output leaves the period out, so each sample counts as 1.

**Animation: Folding four samples by hand**
1. Sample 1 arrives leaf first: convolve, blur, process, main.
2. Reversing puts the root first, so the line reads like a path from main to the running function.
3. First time we see this path: its count becomes 1. (Keys are shortened to their last frame in this trace.)
4. Sample 2 is a different stack (inflate under decode_png), so it gets its own line.
5. Sample 3 has exactly the same stack as sample 1, so only the count changes. This is where the compression comes from.
6. Sample 4 stops in blur itself (blur was running, not one of its callees). That is a shorter, separate path.
7. Output is sorted, one line per distinct stack with its count. flamegraph.pl, the drawing script from the same repository, reads exactly this format.

Here is the full folded profile we will use for the rest of the course: 990 samples, which is 10 seconds at 99 Hz on one busy CPU. (A made-up but internally consistent example; real programs also show libc (the C standard library) and kernel frames below `main`.)

```
imgproc;main;load_image;decode_png;inflate 297
imgproc;main;load_image;read_file 99
imgproc;main;process;blur 20
imgproc;main;process;blur;convolve 396
imgproc;main;process;sharpen;convolve 99
imgproc;main;save_image;encode_png;deflate 79
```
*Folded stacks: a semicolon-separated path, a space, and a sample count. Six lines replace 990 multi-line samples.*

Two numbers matter for any function. **Self** samples: the function was the leaf, actually executing. **Total** (perf report calls it **Children**, and enables it by default when call graphs were recorded): the function was anywhere on the stack, so its own work plus everything it called. From the folded file, convolve has self = 396 + 99 = 495 (50%). blur has self = 20 (2%) but total = 20 + 396 = 416 (42%).

**Animation: Self versus total for each function (990 samples)**
1. Self: where the CPU was actually executing. Only leaf functions score, and the self column always sums to 100%.
2. Total (Children): every function on the path gets credit. main is 100% because it is under every sample, and process is 52% even though it never executes code itself.

**Predict:** Add up the Total column for every function in this profile (including imgproc). Will it equal 100%?

*Answer:* No, it is far above 100%. Each sample credits every function on its stack, so one sample counts toward 4 or 5 functions at once. Here the totals sum to 488%. The perf report documentation warns about exactly this: only the Self column sums to 100%.

> **tip:** Folded files are plain text, so you can filter them with grep before drawing. Gregg's own examples: `grep -v cpu_idle` to drop idle time, or `grep ext4` to graph only file-system paths.

> **warn:** In `perf report`, a high Children value does not mean the function is doing the work. main is 100% in every program. Sort by Self to find what executes, by Children to find which caller to change.

**Quiz:** A folded file contains `app;main;run;parse 40` and `app;main;run 10`. What are the self and total sample counts of `run`?
A. self 50, total 50
B. self 10, total 50
C. self 0, total 50
D. self 10, total 10

*Answer:* B. self 10, total 50. run is the leaf only in the second line, so self = 10. It appears on the stack in both lines, so total = 40 + 10 = 50.

**Quiz:** Why does stackcollapse-perf.pl strip offsets like +0x29 from each frame?
A. To make the output file smaller on disk
B. Because perf records the wrong offsets
C. Because flamegraph.pl cannot parse hexadecimal
D. So samples at different instructions in the same function merge into one stack line

*Answer:* D. So samples at different instructions in the same function merge into one stack line. Two samples in convolve usually hit different instructions. With offsets kept they would be different stacks and the graph would split one function into many slivers. The script's header says offsets are stripped and identical stacks are coalesced with their counts summed.

## Lesson 3: Reading a flame graph: width, top edges and plateaus

A **flame graph** draws the folded stacks as stacked boxes. Gregg's definition is precise and worth memorizing:

- Each box is one stack frame (one function at one position in a stack).
- The y-axis is stack depth, counting from zero at the bottom. A box's parent (caller) is directly below it.
- The x-axis is the **sample population**, sorted alphabetically. It is **not** time.
- A box's width is the number of samples that contain it. The top edge is what was running on the CPU.

**Animation: Building the flame graph from 990 folded samples**
1. Every sample starts at imgproc (the process name stackcollapse adds) and then main, so both span all 990 samples.
2. Depth 2: main's children, sorted alphabetically. load_image covers 396 samples (40%), process 515 (52%), save_image 79 (8%). Each child sits on top of its parent and is never wider.
3. Depths 3 and 4 complete the picture. Adjacent lines of the sorted folded file that share a prefix merge into one wide box, which is why sorting matters.
4. Look along the top edges. The widest exposed top edge is convolve under blur: 396 samples, 40% of all CPU time spent executing that one path.
5. blur is 416 wide but only 20 samples of it (the left sliver) are exposed at the top; the rest is time inside convolve. Exposed top edge equals self time.
6. Searching for convolve highlights both towers: 396 + 99 = 495 samples, 50%. The same function under different callers is drawn twice; search adds them up.

**Predict:** In the graph, blur is drawn to the left of sharpen. Does that mean blur ran first?

*Answer:* No. Left to right is alphabetical order of the folded stacks (b comes before s), chosen because it maximizes merging of identical frames. The original flamegraph.pl simply runs `sort` on the folded lines. The time order of samples is thrown away. A **flame chart**, introduced in Chrome's developer tools, is the time-ordered cousin: x is time and nothing is merged.

How to read one, in order:

1. Scan the top edges for wide **plateaus**: functions that were executing for a large share of samples. Here: convolve (40%), inflate (30%).
2. Walk down from a plateau to find the code path, and decide where to fix it. Make convolve faster, or have blur call it less. The next lesson goes inside a plateau, down to the hot lines and instructions.
3. Compare widths of siblings to see which branch of the program dominates: process (52%) versus load_image (40%).
4. Use search to total a function that appears under several callers.

The width in pixels is just a scaled sample count. flamegraph.pl draws on a 1200 pixel canvas with 10 pixels of padding on each side, so 1180 pixels represent all samples.

$$
w_f = \frac{n_f}{N}\,(W - 2\,\text{pad}) = \frac{396}{990}\times 1180 = 472\ \text{px}
$$
*Width = samples in the box over all samples, times the drawable width (1200 px minus 10 px padding on each side). The left convolve tower is 472 px wide; the one under sharpen is 99/990 x 1180 = 118 px. Frames narrower than --minwidth (default 0.1 px) are omitted.*

> **warn:** Colors carry no meaning in a default CPU flame graph. Gregg picks random warm colors only to separate neighbors. Other palettes exist (for example coloring kernel, user and just-in-time (JIT) frames differently, where JIT code is machine code that a runtime such as the Java virtual machine compiles while the program runs), but never read hotness from hue.

> **warn:** A wide box does not mean each call is slow. It may be cheap but called very often. The flame graph cannot tell the difference because sampling never sees call counts.

Variants you will meet: an **icicle graph** is the same picture upside down (root at the top; `flamegraph.pl --inverted`), and many tools default to it. A **differential flame graph** compares two folded profiles and colors frames red where samples grew and blue where they shrank, which is useful for regression testing. All of them keep the same rule: width is sample count.

> **key:** Look for the widest top edges. Width is share of samples, y is ancestry, x order is alphabetical, and color is decoration.

**Quiz:** In a flame graph, `json_encode` is 300 px wide but the boxes on top of it cover 290 px. What does that tell you?
A. json_encode itself is the hot spot; optimize its loop
B. json_encode was called 300 times
C. Almost all of json_encode's time is in the functions it calls; it executes very little itself
D. json_encode ran during the first quarter of the profile

*Answer:* C. Almost all of json_encode's time is in the functions it calls; it executes very little itself. Only the exposed top edge (10 px) is self time. The other 290 px belong to its callees. Width says nothing about call counts, and x position says nothing about when.

**Quiz:** A thread profile shows `hash_lookup` as a 5% tower under `parse` and a 25% tower under `index`, and nowhere else. What share of samples include hash_lookup?
A. 25%, take the widest tower
B. 15%, the average
C. 30%
D. You cannot tell without the call count

*Answer:* C. 30%. The same function under different callers appears as separate towers. Since no stack can contain both (they are disjoint paths here), the shares add: 5% + 25% = 30%, which is what the search feature reports.

## Lesson 4: From plateau to line: perf report, perf annotate and perf top

The flame graph says convolve executes in half of all samples. That names a function, but you change lines: is the time in the multiply, the loop bookkeeping or the store? perf has three commands for this next step, all reading the same perf.data:

- `perf report`: a sorted table of functions, with the call chains under each.
- `perf annotate`: one function's machine code, with the share of samples on every instruction and, when debug info exists, the source lines.
- `perf top`: the same table as perf report, updated live while programs run.

With call graphs recorded, `perf report` shows the two columns from the folding lesson: **Children** (samples with the function anywhere on the stack) and **Self** (samples where it was the leaf), sorted by Children. `--no-children` drops that column and sorts by Self, which answers what actually executes.

Rows are grouped by **sort keys**; the man page gives the default as `--sort overhead,comm,dso,symbol`. `comm` is the command name, `dso` (dynamic shared object) is the binary or library the sampled code lives in, and `symbol` is the function. `-s dso` alone groups by binary, a quick way to see whether time is in your program, libc or the kernel (listed as `[kernel.kallsyms]`).

```
$ perf report --stdio
# Children      Self  Command  Shared Object  Symbol
   100.00%     0.00%  imgproc  imgproc        [.] main
    52.02%     0.00%  imgproc  imgproc        [.] process
    50.00%    50.00%  imgproc  imgproc        [.] convolve
    42.02%     2.02%  imgproc  imgproc        [.] blur
    40.00%     0.00%  imgproc  imgproc        [.] load_image
    30.00%    30.00%  imgproc  imgproc        [.] inflate
    ...

$ perf report --stdio --no-children
# Overhead  Command  Shared Object  Symbol
    50.00%  imgproc  imgproc        [.] convolve
    30.00%  imgproc  imgproc        [.] inflate
    10.00%  imgproc  imgproc        [.] read_file
     7.98%  imgproc  imgproc        [.] deflate
     2.02%  imgproc  imgproc        [.] blur
```
*Toy output written to match the 990-sample profile (not from a real perf run). Call graphs under each row are left out. [.] marks user-space code and [k] kernel code. process has 515 of 990 samples, 52.02%.*

Under each row perf report prints the call chains that led there. Its `-g` option (`--call-graph`) sets the **order**: `callee` starts at the sampled function and lists its callers below it, the way perf script prints a stack; `caller` starts at the root and walks down to the function, the way a flame graph is stacked. The man page says the default is caller when the Children column is shown and callee otherwise, and documents `-G` as an alias for an inverted caller-based graph. In the tree below, of convolve's 50%, 40 points came through blur and 10 through sharpen: the two convolve towers of the flame graph.

```
$ perf report --stdio --no-children -g callee
    50.00%  imgproc  imgproc  [.] convolve
            |
            ---convolve
               |
               |--40.00%--blur
               |          process
               |          main
               |
                --10.00%--sharpen
                          process
                          main
```
*Toy, not run here. The default graph print type shows absolute percentages, and chains below the default 0.5% threshold are hidden.*

`perf annotate convolve` goes one level deeper. It disassembles the function (perf calls objdump for this; `-M intel` picks Intel syntax) and prints, next to each instruction, its share of the function's samples. Its man page is explicit about source: if the binary has debug symbols, source lines are shown alongside the assembly; without debug info, only the assembly.

Debug info here means the DWARF line table that maps every instruction address back to a file and line, added by `-g`. The GCC manual says GCC allows `-g` together with `-O`, so a profiling build is `-O2 -g` plus the frame pointer flags that the next lesson, on broken stacks, explains.

```
gcc -O2 -g -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer \
    -o imgproc imgproc.c
perf record -F 99 -g -- ./imgproc in.png out.png
perf annotate --stdio -M intel convolve
```
*Not run here. perf report's interactive mode can also open the annotation for a selected function.*

```
 Percent |  Source code & Disassembly of imgproc
         :  for (int x = 0; x + k <= width; x++) {
         :      int acc = 0;
         :      for (int j = 0; j < k; j++)
         :          acc += row[x + j] * w[j];
    3.03 :  50:  movzx  r14d, BYTE PTR [rdi+rbx*1]
   13.94 :  55:  imul   r14d, DWORD PTR [rsi+rbx*4]
   70.10 :  5a:  add    r11d, r14d
         :      for (int j = 0; j < k; j++)
    5.05 :  5d:  inc    rbx
    4.04 :  60:  cmp    r9, rbx
    3.84 :  63:  jne    50 <convolve+0x50>
```
*The instructions and their source-line mapping are real: Apple clang 21 built it for x86-64 with the flags above, plus vectorization and unrolling off to keep the loop short. The percentages are a toy split of convolve's 495 samples (15, 69, 347, 25, 20, 19), and the layout is simplified.*

**Animation: Inside convolve: from function to line to instruction**
1. perf report stops at the function: convolve has 495 self samples, 50% of the profile. Every instruction of the loop is lumped together.
2. Grouped by source line: line 5 (acc += row[x + j] * w[j]) holds 431 samples, 87.1%; line 4, the loop counter and test, holds 64, 12.9%.
3. Per instruction: 70.1% sits on the add, which only sums two registers. Before it, movzx loads row[x + j] (3.0%) and imul loads w[j] and multiplies (13.9%).
4. Read it as a neighborhood. The add waits for the result of the loads; samples taken while the core stalls on them tend to be recorded on a later instruction (skid). The likely cost is in the instructions feeding it: the loads and the multiply.

> **warn:** The hottest instruction is often not the slow one. The perf wiki warns that with interrupt-based sampling the recorded instruction pointer can be several dozen instructions past the event, and the instruction after a slow load collects the blame. Skid, and the precise sampling modes that reduce it, are covered in the hardware performance counters course, which builds on this one; here, read hot instructions as pointing at a small region.

The same drill, measured. Instead of Linux perf, we profiled a Go version of convolve (a 9-tap kernel over 150 passes of a 4096 x 1024 image) with Go's built-in profiler. runtime/pprof samples at 100 Hz by default using the SIGPROF timer signal, with no hardware events and no precise mode. `go tool pprof -list` is its per-source-line view and `-disasm` its per-instruction view.

```
$ go tool pprof -list 'main.convolve' toyconv cpu.prof
Total: 1.92s
ROUTINE ======================== main.convolve in .../goprof/main.go
     1.83s      1.91s (flat, cum) 99.48% of Total
         .          .     10:func convolve(row []uint8, w []int32, out []int32) {
      40ms       40ms     11:	for x := 0; x+len(w) <= len(row); x++ {
         .          .     12:		var acc int32
     190ms      190ms     13:		for k := range w {
     1.44s      1.52s     14:			acc += int32(row[x+k]) * w[k]
         .          .     15:		}
     160ms      160ms     16:		out[x] = acc
```
*Real output (path shortened), Go 1.24, GOMAXPROCS=2. flat is samples on the line itself, cum includes what it calls. Line 14 holds 1.44 s of the 1.83 s in convolve, 79%.*

```
$ go tool pprof -disasm 'main.main' toyconv cpu.prof   (inner loop)
      20ms   1000b21f0: MOVBU (R5)(R10), R10       ;main.go:14
         .   1000b21f4: ADD $(4<<12), RSP, R11
         .   1000b21f8: ADD $60, R11, R11
     830ms   1000b21fc: MOVW (R11)(R8<<2), R12     ;main.go:14
      20ms   1000b2200: ADD $1, R8, R8             ;main.go:13
         .   1000b2204: MADDW R10, R9, R12, R9     ;main.go:14
     110ms   1000b2208: CMP $9, R8                 ;main.go:13
      60ms   1000b220c: BGE -10(PC)
     560ms   1000b2210: ADD R7, R8, R10            ;main.go:14
      30ms   1000b2214: CMP R10, R2
```
*Real output from the same run (cum column dropped, comments shortened). MADDW, the multiply-add that does the arithmetic, has no samples; the load of w[k] and the add after the backward branch hold 1.39 s. A second run gave 780 ms, 10 ms and 650 ms on the same three instructions.*

**Animation: Real per-line samples in convolve (Go pprof, 100 Hz)**
1. Run 1: line 14 dominates with 1.44 s of flat samples. The line-level answer is clear even though the instruction-level split was lopsided.
2. Run 2 of the same binary: line 14 holds 1.46 s again, while the small lines moved (the store went from 160 to 50 ms). Small counts are noisy, as the first lesson's margin formula predicts.

pprof's top view (`-top`, not shown above) prints `main.convolve (inline)`: the Go compiler inlined convolve into main, so at run time there is no convolve frame at all, and the disassembly is listed under `main.main`. pprof still credits the samples to convolve because the binary's debug info records which inlined function each instruction came from. perf works the same way for C and C++: samples in inlined code land in the caller's frame, and `perf report` and `perf script` print the inlined chain from debug info (`--inline`, on by default in both man pages). Without debug info (the compiler's `-g`, not perf record's `-g`) you would see only the caller.

Two ways to watch a program that is already running. `perf top` shows the perf report table live; its man page says it samples all CPUs by default, `-p PID` narrows it to one process, and in its default full-screen view pressing `a` on a highlighted function annotates it (the `s` key in the man page is for `perf top --stdio`). To record instead, `perf record -p PID` attaches to every thread of a running process and `-t TID` to one thread; the perf wiki notes you can still pass a command such as `sleep 30`, which only sets how long to record.

```
# live table for one process, with call graphs
perf top -F 99 -g -p $(pgrep -nx imgproc)

# record a running process for 30 s, then drill in
perf record -F 99 -g -p $(pgrep -nx imgproc) -- sleep 30
perf report --no-children --stdio
perf annotate --stdio convolve
```
*Not run here. pgrep -nx prints the newest process with exactly that name.*

> **key:** Drill down in three steps: perf report (sorted by Self) to pick the function, perf annotate with a `-g` build to see its hot lines, then the instructions around the hottest one. Trust lines more than single instructions.

**Quiz:** perf annotate puts 60% of convolve's samples on an `add` right after a load from an image row. What is the most likely real cost?
A. The add itself; integer adds are slow on x86-64
B. The load, whose stall is attributed late to the next instruction (skid)
C. The loop branch, since branches are mispredicted on every iteration
D. Nothing; 60% on one instruction means the profile is broken

*Answer:* B. The load, whose stall is attributed late to the next instruction (skid). An add of two registers is about as cheap as an instruction gets. The add waits for the loaded value, and interrupt-based samples are recorded a little after the event, so the cost of the load shows up on its consumer. The hardware performance counters course covers skid and precise sampling.

**Quiz:** You run `perf annotate convolve` on a build made with `-O2 -fno-omit-frame-pointer` and see percentages next to assembly but no source lines. What is missing?
A. Debug info: the binary was built without -g
B. Call graphs: perf record needs -g
C. A higher sample rate
D. --call-graph dwarf

*Answer:* A. Debug info: the binary was built without -g. perf annotate's man page: with debug symbols, source is shown alongside the assembly; without debug info, only the assembly. Rebuild with -g added (GCC allows -g with -O). Call graph recording affects stacks, not the per-instruction view.

**Quiz:** In `perf report` (default view), `process` shows Children 52% and Self 0%. You want the functions whose own code runs most. What do you do?
A. Optimize process, it is the widest
B. Sort by dso with -s dso
C. Rerun with --no-children so rows are sorted by Self
D. Use -g caller

*Answer:* C. Rerun with --no-children so rows are sorted by Self. Self 0% means process never executes code of its own; its 52% is its callees. --no-children sorts by self overhead, which puts convolve (50%) and inflate (30%) on top. -s dso groups by binary, and -g only changes how the call chains are printed.

## Lesson 5: Broken stacks: frame pointers, DWARF, LBR and symbols

A flame graph is only as good as its stacks. To record one, the kernel must find every caller of the running function at interrupt time, cheaply. For user code, `perf record -g` uses the **frame pointer** method by default (`--call-graph fp`). The other choices are `dwarf`, which finds callers from the compiler's debug information, and `lbr`, which reads a hardware record of recent branches; both come after we see why frame pointers break. Kernel frames are walked by the kernel's own unwinder (ORC on modern x86-64 kernels), so this lesson is about user code.

On x86-64, a function compiled with a frame pointer starts with a two-instruction **prologue**: push the caller's `rbp` register (the base pointer, the register x86-64 code uses by convention to hold the frame pointer) onto the stack, then point `rbp` at that saved slot. The `call` instruction has already pushed the **return address** just above it. So every frame holds a pointer to the previous frame, forming a linked list through the stack.

```
convolve:
    push rbp          ; save caller's frame pointer
    mov  rbp, rsp     ; rbp now points at that saved value
    ...               ; body; [rbp+8] holds the return address
    mov  rsp, rbp     ; drop any locals
    pop  rbp
    ret
```
*x86-64 prologue and epilogue with frame pointers (Intel syntax); the epilogue is the matching teardown before ret. The unwinder needs only rbp: square brackets mean the memory at that address, so the saved rbp is at [rbp] and the return address at [rbp+8].*

**Animation: Walking the frame pointer chain (simplified stack, low addresses left)**
1. Sampled inside convolve. rbp points at slot 1, which holds blur's saved rbp (@4). Slot 2 is the return address into blur. Walk so far: convolve.
2. Read [rbp+8] to get the caller (blur), then follow rbp to slot 4. Each step is two memory reads, which is why fp unwinding is cheap enough to run in the interrupt.
3. Repeat: process, then main, then libc. A saved rbp of 0 ends the chain. Full stack: convolve, blur, process, main, libc.
4. Now convolve is a leaf built without a frame. It pushes nothing, so rbp still points at blur's frame (slot 4). The walk reads slot 5 next: blur vanishes and process looks like the direct caller.
5. Worse: blur was built without frame pointers and used rbp as an ordinary register, here holding 0x2a. The walk follows junk, records [unknown], and stops. main and process are lost.

Why would frames be missing? GCC turns on `-fomit-frame-pointer` at `-O1` and above (one of the many flags each -O level bundles, as the compiler course showed), freeing `rbp` as a general register. Gregg traces the change to 2004, made when 32-bit x86 had very few registers, and later applied to x86-64 too. The result was two decades of broken stacks in profilers that walk frame pointers.

**Animation: The same 990 samples with zlib built without frame pointers**
1. With frame pointers everywhere: inflate sits on decode_png and load_image, and load_image is 40% of the profile.
2. Simplified: zlib's inflate (zlib is the compression library the PNG decoder calls) was compiled without frame pointers. Its 297 samples lose their ancestors and gather in a detached [unknown] tower; load_image shrinks to 10% and decode_png disappears.

Three fixes, from Gregg's perf notes and the perf-record manual:

1. **Rebuild with frame pointers**: `-fno-omit-frame-pointer`, plus `-mno-omit-leaf-frame-pointer` so leaves keep them too. Fedora 38 made both flags the distribution default, and Ubuntu 24.04 LTS (long term support release) also turned frame pointers on. Gregg reports the cost at Netflix was usually under 1%.
2. **`--call-graph dwarf`**: at each sample, copy a chunk of the user stack (8192 bytes by default) into perf.data and unwind it later in user space with DWARF debug info (explained below). Works without recompiling, but much heavier.
3. **`--call-graph lbr`**: use Intel's Last Branch Record hardware. Cheap, but only user stacks, typically limited to 16 or 32 recent calls, and often unavailable in cloud VMs.

How the two alternatives find callers. **DWARF** is the standard format compilers use to describe a program for debuggers: types, line numbers and, in its call frame information, where each function has saved the return address and the caller's registers at every instruction. The name is a pun on ELF, the executable file format on Linux, which DWARF was developed alongside; its original developer, Brian Russell, christened it Debugging With Attributed Record Formats ([DWARF FAQ](https://dwarfstd.org/faq.html)). With those tables an unwinder can step from frame to frame without rbp, but reading them is too slow for the interrupt handler, which is why perf copies raw stack bytes and unwinds later. **LBR** instead keeps a small ring of recent branch addresses inside the CPU; in its call stack mode it records calls and drops them on return, so the hardware already holds the recent call chain.

**Animation: Bytes stored per sample for the user stack**
1. Frame pointer mode stores only the return addresses: 8 bytes each, so a 30-frame stack is 240 bytes.
2. Even at the default kernel.perf_event_max_stack of 127 frames, fp is 1016 bytes. DWARF mode copies a raw 8192-byte stack dump every sample, 8 to 34 times more data, and unwinding it later costs CPU too.

Stacks also need **symbols** to turn addresses into names. A stripped binary (one whose symbol table, the map from addresses to function names, was removed to save space) shows hex addresses; install the distribution's debug symbol packages (often named `-dbgsym` or `-debuginfo`) or keep your own builds unstripped. JIT runtimes such as the JVM or Node.js generate code at run time, so perf needs a `/tmp/perf-PID.map` file that the runtime writes when you turn it on (Node.js with `--perf-basic-prof`, Java with a `jcmd` command or an agent), and Java also needs `-XX:+PreserveFramePointer` for full stacks. Finally, inlined functions have no frame of their own; as the perf annotate lesson showed, perf recovers them from debug info (`--inline`).

```
# Python 3.12 and later: let perf see Python function names
perf record -F 99 -g -- python -X perf app.py
perf report --stdio    # frames such as py::parse:/srv/app.py

# frame pointers matter here too (no output means none)
python -m sysconfig | grep 'no-omit-frame-pointer'
```
*Not run here. The perf map mechanism in practice: per the Python docs, -X perf (or PYTHONPERFSUPPORT=1) puts a small piece of code compiled on the fly before every Python function and names it in a perf map file, so perf shows Python functions, not just the interpreter loop.*

> **key:** Missing callers, a detached tower over [unknown], or hex instead of names are not hot spots. They are profiler blind spots. Fix frame pointers or symbols before you trust the picture.

**Quiz:** A flame graph shows 25% of samples in a tower `myapp;[unknown];memcpy`, detached from the main tower. What is the most likely cause?
A. memcpy is called from an unknown thread
B. perf ran out of sample buffer space
C. memcpy was inlined
D. The code that called memcpy (often libc or a library) was built without frame pointers, so the walk failed

*Answer:* D. The code that called memcpy (often libc or a library) was built without frame pointers, so the walk failed. A failed frame pointer walk records one junk frame as [unknown] and stops, so all those samples lose their real ancestors and pile up together. Rebuilding with frame pointers or using --call-graph dwarf restores the callers.

**Quiz:** Profiling a C service you built with -O2 -fno-omit-frame-pointer. Some flame graph boxes show `process` directly calling `convolve` although the code goes through `blur`. Which extra flag addresses this?
A. -fomit-frame-pointer
B. -mno-omit-leaf-frame-pointer
C. -O3
D. -fno-inline

*Answer:* B. -mno-omit-leaf-frame-pointer. Skipping exactly one caller is the leaf pattern: the leaf (convolve) did not set up a frame, so rbp still pointed at blur's frame and the walk jumped straight to blur's caller. Keeping frame pointers in leaf functions fixes it. Inlining blur into process could also hide it, but then the code would no longer go through a real blur frame.

## Lesson 6: A profiling workflow, its costs and its blind spots

Putting it together, here is the classic pipeline from Gregg's CPU flame graph page, plus the newer built-in route. `perf script report flamegraph` runs a script shipped with perf that writes an interactive HTML flame graph (using d3-flame-graph, a JavaScript flame graph library built on the D3 charting library) without the Perl tools.

```
# 1. record: 99 Hz, all CPUs, with stacks, for 60 s
perf record -F 99 -a -g -- sleep 60

# 2a. classic: fold, filter, draw
git clone https://github.com/brendangregg/FlameGraph
perf script | ./FlameGraph/stackcollapse-perf.pl > out.folded
grep -v cpu_idle out.folded | ./FlameGraph/flamegraph.pl > cpu.svg

# 2b. built in: writes flamegraph.html
perf script report flamegraph
```
*Keep out.folded around: you can grep it into several focused graphs without re-recording.*

**Animation: The flame graph pipeline**
1. Recording: the kernel samples every CPU 99 times per second and perf record writes raw addresses and stacks to perf.data.
2. perf script resolves symbols and prints each sample; stackcollapse-perf.pl folds them into one line per distinct stack.
3. flamegraph.pl sorts the folded lines, merges common prefixes and draws an interactive SVG, Scalable Vector Graphics, an image format a browser can script (hover for counts, click to zoom, search).
4. The alternative: perf's own flamegraph report script reads perf.data directly and emits an HTML page.

**Permissions.** The `kernel.perf_event_paranoid` sysctl defaults to 2 upstream (Debian and Ubuntu set it higher, so check `/proc/sys/kernel/perf_event_paranoid`), and higher values are stricter: at 2, users without the `CAP_PERFMON` capability cannot profile the kernel. A capability is one slice of root's privileges that can be granted on its own; `CAP_PERFMON`, added in Linux 5.8, covers performance monitoring. You can still profile your own processes in user space; system-wide profiles (`-a`), and any kernel stacks, need root or `CAP_PERFMON`.

**Cost scales with samples.** Sampling 64 CPUs at 99 Hz for 60 s produces 99 x 64 x 60 = 380,160 samples. Forgetting `-F` and running at perf's 4000 Hz default produces 15,360,000. With `--call-graph dwarf` each of those 380,160 samples also carries an 8192-byte stack dump: about 3.1 GB of perf.data. Choose rate and unwinder deliberately.

**Predict:** An API's p99 latency (the 99th percentile: 99% of requests finish faster than this) is 200 ms. Its CPU flame graph is small and boring: no wide plateaus. Where did the time go?

*Answer:* Probably **off-CPU**. A CPU profile only samples threads that are running on a CPU. Time spent blocked on disk I/O, network, locks, or sleeping is invisible. Gregg covers this with separate off-CPU analysis and off-CPU flame graphs, which record why and where threads blocked instead of where they ran. The next lesson shows how they are recorded and read.

Other things the flame graph will not tell you on its own:

- **When** something happened: x is alphabetical. Use a flame chart, or perf script timestamps, for time order.
- **How many calls**: sampling sees only presence on the stack.
- **Why** code is slow on the hardware (cache misses, branch mispredictions): that needs hardware counters such as `perf stat`, which counts events like cycles and cache misses over a whole run.
- **Wall-clock time** directly: with several busy threads, sample counts can exceed elapsed time, since each CPU is sampled separately.

> **warn:** Comparing two flame graphs by eye is error-prone because widths are relative to each graph's own total. To check a fix, record both under the same load and diff the folded files (a differential flame graph), and make sure you have enough samples for the change to stand out from noise.

**Differential flame graphs, step by step.** Gregg's recipe: record a before profile and an after profile at the same rate and for the same duration, fold both, and join them with `difffolded.pl` from the FlameGraph repository. It prints one line per stack with two counts, before and after (0 where a stack is missing). Given that three-column input, flamegraph.pl draws the frames with the **after** widths and colors them by the difference: red where a frame grew, blue where it shrank, more saturated for bigger changes. Color reflects a frame's own samples (its self time), not its children's.

```
# not run here: two 30 s profiles under the same load
perf record -F 99 -a -g -- sleep 30 && perf script > before.stacks
# ...deploy the change...
perf record -F 99 -a -g -- sleep 30 && perf script > after.stacks

# fold, diff, draw (difffolded.pl and flamegraph.pl were run here on toy files)
./stackcollapse-perf.pl before.stacks > before.folded
./stackcollapse-perf.pl after.stacks  > after.folded
./difffolded.pl before.folded after.folded | ./flamegraph.pl > diff2.svg

# frames that vanished are invisible in diff2; flip files and hues
./difffolded.pl after.folded before.folded | ./flamegraph.pl --negate > diff1.svg
```
*From Gregg's differential flame graph post and the difffolded.pl header: diff2.svg shows the after widths, colored by what did happen; diff1.svg shows the before widths, colored by what will happen.*

```
$ ./difffolded.pl before.folded after.folded
imgproc;main;process;blur;convolve 396 198
imgproc;main;load_image;read_file 99 99
imgproc;main;process;sharpen;convolve 99 50
imgproc;main;load_image;decode_png;inflate 297 297
imgproc;main;process;blur 20 20
imgproc;main;save_image;encode_png;deflate 79 79

# frame tooltips in diff2.svg (fill color, title)
rgb(0,0,255)       convolve (198 samples, 26.65%; -26.65%)
rgb(158,158,255)   convolve (50 samples, 6.73%; -6.59%)
rgb(255,255,255)   inflate (297 samples, 39.97%; 0.00%)
```
*Real output of difffolded.pl and flamegraph.pl (FlameGraph repository) on the toy profile before and after convolve became twice as fast. The deltas are percentages of the after total, 743 samples. Line order follows a Perl hash and changes between runs.*

**Animation: Before and after convolve got 2x faster, same 10 s, same load**
1. Before: the 990-sample toy profile. The service handles a fixed stream of images, so total samples measure total CPU work.
2. After: convolve's stacks fall to 198 and 50; nothing else changed, and the total drops to 743. difffolded colors only the convolve frames (blue).
3. Bars now show the before counts as difffolded.pl -n scales them, to a 743 total (inflate 297 becomes 222). Against the after counts, unchanged inflate looks 10.09% bigger and turns red. Use -n only when load really differed.

The diff is made of sample counts, so it only means something if both profiles saw the same work. Gregg's `-n` option normalizes the first profile's total to the second's, for profiles taken at different times of day: without it, everything turns red when load rose and blue when it fell. In the toy above the load was the same, so plain counts were right, and `-n` invented a regression in inflate. If load can't be held equal, normalize, and also compare an absolute number such as throughput or CPU seconds per request.

**Quiz:** You diff a 30 s profile taken at 3 a.m. against a 30 s profile taken at peak traffic, both at 99 Hz. Almost every frame is red. What happened?
A. The new code is slower everywhere
B. flamegraph.pl colors every frame red when profiles differ in length
C. The load was higher at peak, so every stack got more samples; normalize with difffolded.pl -n or compare under equal load
D. The 99 Hz rate was in lockstep with the traffic

*Answer:* C. The load was higher at peak, so every stack got more samples; normalize with difffolded.pl -n or compare under equal load. Counts scale with work done. More traffic means more samples in nearly every stack, which colors them red. -n scales the first profile's total to the second's so the colors show changes in share; better still, profile both versions under the same load.

> **key:** The workflow: record with a modest rate and working stacks, fold, filter, draw, read top edges, fix the widest plateau that you can change, then measure again.

**Quiz:** You run `perf record -g ./server` as a normal user on a stock kernel and the flame graph has no kernel frames at all. Most likely reason?
A. perf_event_paranoid defaults to 2, which blocks kernel profiling without CAP_PERFMON
B. The server never makes system calls
C. -g only records kernel stacks when -F is given
D. Kernel frames are filtered by stackcollapse-perf.pl

*Answer:* A. perf_event_paranoid defaults to 2, which blocks kernel profiling without CAP_PERFMON. At paranoid level 2 an unprivileged user may profile their own user-space code but not the kernel, so perf retries with kernel samples excluded and prints a fallback message. Run with CAP_PERFMON or root, or lower the sysctl on a machine you control.

**Quiz:** A batch job takes 40 s of wall time. Its CPU flame graph (99 Hz, one thread) holds only 990 samples. What should you conclude?
A. The profiler dropped samples, so re-record at 4000 Hz
B. The job was on-CPU for about 10 s; roughly 30 s went to waiting, which needs off-CPU analysis
C. The job used 4 CPUs
D. flamegraph.pl pruned most frames below --minwidth

*Answer:* B. The job was on-CPU for about 10 s; roughly 30 s went to waiting, which needs off-CPU analysis. 990 samples at 99 Hz is 10 s of on-CPU time for one thread. The remaining 30 s were spent off-CPU (blocked or sleeping), which a CPU profile cannot see. Raising the rate would not change the proportion.

**Quiz:** After a fix, the convolve tower under blur drops from 40% to 30% of the flame graph. Which statement is safest?
A. The program is now 10% faster
B. convolve now takes a smaller share of on-CPU samples; measure total runtime or CPU time to know if the program got faster
C. convolve is now called 25% less often
D. Other functions got slower

*Answer:* B. convolve now takes a smaller share of on-CPU samples; measure total runtime or CPU time to know if the program got faster. Widths are shares of each profile's own total. A share can drop because convolve got faster or because something else grew. Pair the flame graph with an absolute measurement (runtime, CPU seconds, sample counts at a fixed rate and duration).

## Lesson 7: Off-CPU flame graphs: where blocked time goes

Gregg's off-CPU page opens with a small puzzle. `time tar cf archive.tar linux-4.15-rc2` reported 50.8 s of real (wall-clock) time but only 1.0 s of user CPU time and 11.6 s of kernel (sys) CPU time. 38.2 s are missing: the time tar was **blocked off-CPU**, here waiting for storage I/O. A CPU flame graph of tar would describe only about 12.6 of the 50.8 seconds.

The batch job from the last lesson's quiz is the same story: 40 s of wall time, 990 samples at 99 Hz, so 10 s on-CPU and 30 s spent waiting.

$$
t_{\text{wall}} = t_{\text{on-CPU}} + t_{\text{off-CPU}} \qquad 40\ \text{s} = 10\ \text{s} + 30\ \text{s}
$$
*Per thread, every moment is either running on a CPU or not. Off-CPU time counts everything from blocking to running again, including time spent waiting in the run queue for a free CPU after being woken.*

```
import time

def busy(seconds):            # on-CPU: spin until this much CPU time is used
    end = time.process_time() + seconds
    while time.process_time() < end:
        pass

wall0, cpu0 = time.perf_counter(), time.process_time()
for _ in range(4):
    busy(0.25)                # 0.25 s computing
    time.sleep(0.75)          # 0.75 s blocked (stands in for a slow read)
wall = time.perf_counter() - wall0
cpu = time.process_time() - cpu0
print(f"wall {wall:.2f} s  on-CPU {cpu:.2f} s  off-CPU {wall - cpu:.2f} s")
print(f"a 99 Hz CPU profile would hold about {cpu * 99:.0f} samples, not {wall * 99:.0f}")

# output:
# wall 4.03 s  on-CPU 1.00 s  off-CPU 3.02 s
# a 99 Hz CPU profile would hold about 99 samples, not 398
```
*Real output, Python 3.15: a 1 to 3 split like the 40 s job, scaled down. process_time counts only CPU time, perf_counter counts wall time.*

How do you see the missing 30 s? Gregg describes two approaches. **Off-CPU tracing** instruments the kernel's context switch: whenever a thread leaves the CPU the tracer stores a timestamp, and when the thread runs again it computes how long it was away and adds that duration to a total keyed by the thread's stack. **Off-CPU sampling** instead wakes up periodically and captures the stacks of threads that are not running, which is what a wall-clock profiler does; Gregg notes system profilers rarely do it, since per-CPU timer interrupts only see the running thread.

Tracing needs only one stack per blocked period because, in Gregg's words, application stack traces don't change while off-CPU.

```
on context switch finish:
	sleeptime[prev_thread_id] = timestamp
	if !sleeptime[thread_id]
		return
	delta = timestamp - sleeptime[thread_id]
	totaltime[pid, execname, user stack, kernel stack] += delta
	sleeptime[thread_id] = 0

on tracer exit:
	for each key in totaltime:
		print key
		print totaltime[key]
```
*Gregg's tracing pseudocode (Off-CPU Analysis page). It runs at the end of the switch, in the thread that is starting to run (Linux finish_task_switch), so it can stamp the thread going out and, for the thread coming in, read the stack it blocked with.*

**Animation: One thread, 100 ms: what each method sees**
1. A 100 ms slice of the 40 s job: on-CPU 25 ms, blocked in read 60 ms, waiting for a lock 15 ms. Simplified: the same 25/60/15 split as the whole job.
2. The 99 Hz timer fires 10 times here (every 10.1 ms from 3 ms), but only 3 interrupts, at 3, 73.7 and 83.8 ms, find this thread running. The 75 ms of waiting leave no samples at all.
3. The tracer acts on switches instead. When the thread runs again at 70 ms it adds 70 - 10 = 60 ms to the read stack; when it runs again after the lock, 15 ms go to the futex stack.
4. Together they cover the thread's whole time: 3 samples (about 30 ms at 10.1 ms each, an estimate of the true 25) plus 75 ms of traced blocking. Neither alone tells the full story.

Two Linux tools implement this; both rely on eBPF, a kernel feature that runs small, verified programs on kernel events (the later eBPF tracing course covers it).

- **offcputime** from bcc (the BPF Compiler Collection, a toolkit of ready-made eBPF tools; offcputime is Gregg's tool and needs Linux 4.8 or later) sums blocked time per stack inside the kernel and prints totals in microseconds; `-f` prints folded stacks ready for flamegraph.pl and `-d` inserts a `-` frame between the user and kernel parts of each stack.
- **perf record --off-cpu** (perf 5.19 or later, built with BPF support): per its man page, a BPF program collects scheduling information with user stacks and saves them as samples of a software event named `offcpu-time`, whose period is the time the task slept in nanoseconds. It walks stacks with frame pointers only, and a task generates a direct sample once its off-CPU time reaches `--off-cpu-thresh` (default 500 ms); the rest is accumulated and emitted after the regular samples.

Because stackcollapse-perf.pl adds up periods (the folding lesson), folding `offcpu-time` samples yields nanoseconds blocked per stack.

```
# bcc: 30 s of blocked stacks for one process, folded, in microseconds
/usr/share/bcc/tools/offcputime -df -p $(pgrep -nx imgproc) 30 > off.folded
./flamegraph.pl --color=io --title="Off-CPU Time Flame Graph" \
    --countname=us < off.folded > off.svg

# perf: regular samples plus offcpu-time samples in one perf.data
perf record --off-cpu -g -- ./imgproc in.png out.png
perf script | ./stackcollapse-perf.pl --event-filter=offcpu-time > off.folded
./flamegraph.pl --color=io --countname=ns < off.folded > off.svg
```
*Not run here (needs Linux and BPF). The offcputime and flamegraph.pl lines follow Gregg's pages. stackcollapse-perf.pl keeps only the first event type it sees unless --event-filter names one.*

```
imgproc;main;load_image;read_file;read;-;vfs_read;io_schedule;schedule 24000000
imgproc;main;save_image;pthread_mutex_lock;-;do_futex;futex_wait;schedule 6000000
```
*Toy folded off-CPU stacks for the 40 s job, in microseconds (simplified kernel frames after the - delimiter). 24 s blocked in read under load_image, 6 s waiting for a lock that a background writer thread holds.*

Read an off-CPU flame graph with the CPU rules, one change: **width is blocked time**, not samples. The y-axis is still ancestry, left to right is still alphabetical, and the top of each tower is now the scheduler (`schedule`), where the thread went to sleep. Just below it you see why: `read` or `io_schedule` (waiting for storage), `epoll_wait` (waiting for events on sockets and other file descriptors), and `futex` (the system call a thread uses to sleep on a lock; per the futex(7) man page, pthread mutexes and condition variables are built on futexes). Here the graph is 30 s wide: an 80% tower for read under load_image and a 20% tower for the lock under save_image.

**Animation: Share of the 40 s job: CPU profile versus all thread time**
1. The CPU flame graph's view: shares of 990 on-CPU samples. convolve (50%) is the obvious target; the waits do not exist.
2. All 40 s of thread time: each sample is worth 1000/99 = 10.1 ms, so on-CPU is 10 s; add 24 s and 6 s of blocking. read is 60%, the lock 15%, convolve only 12.5%.

**Predict:** Which change shortens the 40 s job more: making convolve twice as fast, or halving the time spent blocked in read (for example by reading the input ahead of time)?

*Answer:* Halving the read wait saves 12 s. convolve runs for 50% of 10 s = 5 s, so making it twice as fast saves 2.5 s, about 6% of the job. The CPU flame graph pointed at the right on-CPU plateau, but most of the job was off-CPU. Gregg calls the combined view, on-CPU and off-CPU stacks in one graph, a hot/cold flame graph; the page marks it experimental because off-CPU time tends to squeeze the on-CPU part, so separate graphs side by side are often easier to read.

> **warn:** Most off-CPU time in a server is idle. Gregg's example is a MySQL server doing zero requests whose off-CPU output is full of threads waiting for work. Threads in a pool parked in `pthread_cond_wait` or `epoll_wait` are the off-CPU twin of cpu_idle: filter to the request path (Gregg greps for the request handler, `do_command` in MySQL) before reading widths.

> **warn:** Off-CPU tracing is not cheap. Scheduler events can reach millions per second. In Gregg's test (MySQL, 102k context switches per second), perf tracing every scheduler event cost 9% of throughput and wrote 224 MB in 10 s, while in-kernel eBPF summaries cost about 6%. Start with a fraction of a second (Gregg begins at 0.1 s), watch the overhead, then extend.

Three more caveats from Gregg's pages. Off-CPU time includes **scheduler latency**, the wait for a CPU after being woken, so a saturated machine inflates every tower. **Involuntary context switches**, where the scheduler preempts a thread at the end of its time slice, produce stacks that block for no visible reason; offcputime's `--state 2` keeps only uninterruptible waits, which also hides lock and network waits, since those sleep interruptibly. And a blocking stack shows *where* a thread waited, not *who* kept it waiting: that is in the thread that woke it, which wakeup flame graphs record.

> **key:** A CPU flame graph explains on-CPU time only. When wall time is much larger than CPU time, record off-CPU stacks weighted by blocked time, filter out idle threads, and read the widest towers.

**Quiz:** An off-CPU flame graph of a busy web server is dominated by a wide tower of worker threads in `pthread_cond_wait`. Is that the latency problem?
A. Yes, the widest tower is always the bottleneck
B. Yes, condition variables are slow and should be replaced
C. It cannot be known without a CPU profile
D. Usually not: those are idle workers waiting for work; filter to stacks inside request handling and check whether request latency includes that wait

*Answer:* D. Usually not: those are idle workers waiting for work; filter to stacks inside request handling and check whether request latency includes that wait. Threads waiting for work block whether or not requests are slow, so they dominate off-CPU totals. Gregg filters to request-synchronous context (grep for the request handler frame). Only waits inside a request add to its latency.

**Quiz:** A 10 s off-CPU trace of a 64-thread server shows 600 s of blocked time in total. What does that mean?
A. The trace is broken: blocked time cannot exceed 10 s
B. Nothing is wrong: blocked time adds up across threads, up to 64 x 10 = 640 s, and most of it is usually idle threads
C. The server has 60 CPUs
D. The tracer double-counts each context switch

*Answer:* B. Nothing is wrong: blocked time adds up across threads, up to 64 x 10 = 640 s, and most of it is usually idle threads. Each thread can be off-CPU for up to the whole trace. CPU time is bounded by the number of CPUs; off-CPU time is bounded only by the number of threads, which is why Gregg suggests per-thread views when comparing the two.

**Quiz:** You fold `perf record --off-cpu` output with stackcollapse-perf.pl and get values like 24000000000 for one stack. What unit is that?
A. Samples
B. Microseconds
C. Nanoseconds blocked: the offcpu-time period is the time slept, and stackcollapse-perf.pl sums periods
D. CPU cycles

*Answer:* C. Nanoseconds blocked: the offcpu-time period is the time slept, and stackcollapse-perf.pl sums periods. perf's offcpu-time samples carry the sleep time in nanoseconds as their period, and stackcollapse-perf.pl adds periods per stack. 24000000000 ns is 24 s, the read wait of the toy job. bcc's offcputime reports microseconds instead.

## Sources

- [Brendan Gregg: Flame Graphs](https://www.brendangregg.com/flamegraphs.html)
- [Brendan Gregg: CPU Flame Graphs](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html)
- [Brendan Gregg: Linux perf Examples](https://www.brendangregg.com/perf.html)
- [Brendan Gregg: The Return of the Frame Pointers (2024)](https://www.brendangregg.com/blog/2024-03-17/the-return-of-the-frame-pointers.html)
- [FlameGraph repository (flamegraph.pl, stackcollapse-perf.pl)](https://github.com/brendangregg/FlameGraph)
- [perf-record(1) manual page](https://man7.org/linux/man-pages/man1/perf-record.1.html)
- [perf-report(1) manual page](https://man7.org/linux/man-pages/man1/perf-report.1.html)
- [perf wiki tutorial (sampling, overhead calculation)](https://perfwiki.github.io/main/tutorial/)
- [Linux kernel docs: sysctl kernel (perf_event_paranoid, max_stack)](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
- [Linux source: tools/perf/builtin-record.c (default 4000 Hz)](https://github.com/torvalds/linux/blob/master/tools/perf/builtin-record.c)
- [Fedora change: -fno-omit-frame-pointer by default](https://fedoraproject.org/wiki/Changes/fno-omit-frame-pointer)
- [Brendan Gregg: Off-CPU Analysis](https://www.brendangregg.com/offcpuanalysis.html)
- [perf-annotate(1) manual page](https://man7.org/linux/man-pages/man1/perf-annotate.1.html)
- [perf-top(1) manual page](https://man7.org/linux/man-pages/man1/perf-top.1.html)
- [perf-script(1) manual page (--inline)](https://man7.org/linux/man-pages/man1/perf-script.1.html)
- [Linux source: tools/perf/util/evsel.c (cycles to cpu-clock fallback)](https://github.com/torvalds/linux/blob/master/tools/perf/util/evsel.c)
- [Brendan Gregg: Off-CPU Flame Graphs](https://www.brendangregg.com/FlameGraphs/offcpuflamegraphs.html)
- [Brendan Gregg: Hot/Cold Flame Graphs](https://www.brendangregg.com/FlameGraphs/hotcoldflamegraphs.html)
- [Brendan Gregg: Differential Flame Graphs (2014)](https://www.brendangregg.com/blog/2014-11-09/differential-flame-graphs.html)
- [Python docs: Python support for the perf profiler](https://docs.python.org/3/howto/perf_profiling.html)
- [GCC manual: Options for Debugging Your Program](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)
- [Go runtime/pprof package (CPU profiling)](https://pkg.go.dev/runtime/pprof)
- [futex(7) manual page](https://man7.org/linux/man-pages/man7/futex.7.html)
