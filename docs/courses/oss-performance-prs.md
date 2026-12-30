# Performance PRs: benchmark evidence and regression checks

Write performance PRs reviewers can trust: explain the speedup with profiles and Amdahl's law, control noise and bias, test significance, report costs, ship a benchmark, time GPUs correctly, and read CI checks.

Open source · Advanced · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/oss-performance-prs

Why it matters: Perf PRs need sound benchmarks and a reviewable PR.

Prerequisites: [Writing a reviewable pull request](https://devdump.katkode.com/courses/oss-writing-prs.md), [Microbenchmarking pitfalls: when the number lies](https://devdump.katkode.com/courses/microbenchmarking-pitfalls.md)

## What you will learn

- Explain what evidence a performance PR needs and why one before and after number is not enough
- Locate a cost with a sampling profiler and predict the end-to-end gain of a local speedup with Amdahl's law
- Distinguish noise from bias and design run order and builds to control both
- Compute a t score and interpret t-test and Mann-Whitney U results from pyperf, compare.py and benchstat
- Summarize a suite with a geometric mean, report memory and size costs, and avoid rerunning until significant
- Add a benchmark to a project's harness and time GPU code with synchronization
- Compute an IQR-based regression threshold as rustc-perf does and decide which changes are significant
- Explain why CI regression checks count instructions and what instruction counts miss

## Lesson 1: What a reviewer needs before merging a speedup

A performance pull request asks a maintainer to accept new code, often more complex code, in exchange for a claimed gain in speed or memory. The diff alone cannot show that gain. The reviewer has to trust your measurement, so the measurement is the real content of the PR.

The Linux kernel's patch guide says it directly: "Quantify optimizations and trade-offs. If you claim improvements in performance, memory consumption, stack footprint, or binary size, include numbers that back them up." It then asks you to "describe non-obvious costs", because optimizations usually trade CPU against memory and readability, or one workload against another.

Other projects say the same in their own way. Go's [contribution guide](https://go.dev/doc/contribute) asks for benchmark data when a change affects performance and notes that the `benchstat` tool is conventionally used to format it. benchstat is Go's comparison tool: it reads two files of repeated benchmark runs, before and after, and prints the median of each side, the relative change and a test of whether that change is more than noise. The Rust compiler guide says a reviewer may request a "perf run", a benchmark of the whole compiler on a collection of popular crates (Rust's name for packages), before approving a change that might affect performance.

Why is "it took 120 ms before and 100 ms after" not enough? A single run of each side cannot separate your change from run-to-run **noise** (random variation from the CPU, OS and caches). It also says nothing about **bias** (a systematic difference in setup that favors one side), whether the workload matters to users, or what the change costs. From the microbenchmarking prerequisite, recall that a benchmark can also measure the wrong thing entirely (dead code removed by the compiler, cold caches, no warmup); a good PR shows it was checked.

**Animation: The evidence chain behind a performance claim**
1. Two artifacts that differ only by your change: the exact baseline commit and your patched commit. Anything else that differs (compiler, flags, machine) becomes part of the result.
2. Both are measured with the same benchmark on the same machine, many times each. Repetition is what lets a tool separate a real change from noise.
3. A comparison tool turns the two sets of samples into a relative change plus a significance verdict, instead of you eyeballing two numbers.
4. The PR carries the numbers and the costs the kernel guide asks for: what got bigger, slower or harder to read, and which workloads may lose.
5. Because the setup and commands are written down, a reviewer can rerun them, or trigger the project's own benchmark bot, and check for regressions.

A complete performance claim has five parts:

1. **Workload**: what you ran, why it represents real use, and how much of the end-to-end time the changed code accounts for (lesson 2 shows how to find that out).
2. **Setup**: hardware, OS, compiler and flags, and any system tuning.
3. **Method**: how many runs, in what order, with which tool.
4. **Results**: before, after, the spread, and whether the difference is significant. Significant means a statistical test judged the gap unlikely to be noise alone; tools report this as a p-value, where a value near 0 means noise would almost never produce such a gap. Lesson 4 shows how it is computed.
5. **Costs**: memory, binary size, complexity, and workloads that may get slower.

```
encoding/json: avoid reflect lookup in Encode hot path

Encoding a small struct spent most of its time looking up
field metadata on every call. Cache it per type.

Measured with 10 interleaved runs per side of prebuilt
go test -c binaries on an idle linux/amd64 machine.

                      | old.txt     | new.txt                       |
                      | sec/op      | sec/op     vs base            |
Encode/format=json-48   1.718u +- 1%  1.423u +- 1% -17.20% (p=0.000 n=10)
Encode/format=gob-48    3.066u +- 0%  3.070u +- 2%       ~ (p=0.446 n=10)
geomean                 2.295u        2.090u        -8.94%

Cost: one cache entry per encoded type (grows with the
number of distinct types, never freed).
```
*Illustrative commit message in Go's style. The benchmark table is the example output from the benchstat documentation (box characters and the micro sign replaced with ASCII); the change and cost text are invented for the example.*

> **key:** A performance claim is an experiment. The PR must let a reviewer rerun it (exact commands, setup, commits) and weigh it (spread, significance and costs), not just read a headline number.

> **warn:** Common misconception: "the new number is smaller, so the change is faster". Two single measurements differ almost always, even for identical code. Without repeated runs and a test, a 5% gap can be pure noise.

**Quiz:** Which PR description gives a reviewer the most to act on?
A. "About 20% faster on my machine."
B. "Encode is 17.2% faster (median of 10 interleaved runs each, p=0.000 via benchstat, idle linux/amd64); cache adds one entry per type."
C. "Encode is much faster now; see the flame graph screenshot."
D. "Benchmarks pass in CI, so performance is fine."

*Answer:* B. "Encode is 17.2% faster (median of 10 interleaved runs each, p=0.000 via benchstat, idle linux/amd64); cache adds one entry per type.". Only the second states the method (10 interleaved runs, median), a significance result, the setup, and the cost. The others give no way to judge noise or to rerun the experiment, and "CI passes" usually checks correctness, not speed.

**Quiz:** Besides numbers that back up a claimed gain, what else does the kernel's patch guide ask for in an optimization patch?
A. A link to a third-party benchmark website
B. Proof that the gain holds on every architecture Linux supports
C. A description of the non-obvious costs and expected downsides, so the reviewer can weigh them
D. Nothing else: numbers alone are sufficient

*Answer:* C. A description of the non-obvious costs and expected downsides, so the reviewer can weigh them. The guide says optimizations usually trade CPU, memory and readability, or one workload against another, and asks you to describe the expected downsides so the reviewer can weigh costs against benefits.

## Lesson 2: Explain the speedup: profiles, counters and end-to-end impact

A job takes 10 seconds. You make one function twice as fast. Is the job now 5 seconds? Only if that function was the whole 10 seconds. If it took 1 second of the 10, the job now takes 9.5 seconds, a 5% gain, and the reviewer will want to know which of those two stories your PR is.

A reviewer also believes a speedup more when the PR explains its **mechanism**: where the time went before, why the change removes it, and evidence that the explanation is right. This lesson builds that evidence for one small change, with every number measured.

The tool for "where does the time go" is a **sampling profiler**. It interrupts the running program many times a second and records the current call stack; a function that appears in 40% of the samples used about 40% of the CPU time. Common choices: `perf record` and `perf report` for native code on Linux, [py-spy](https://github.com/benfred/py-spy) for Python (it reads the process from outside, so no code changes; on macOS it must run as root), and Go's built-in `pprof` (`go test -cpuprofile` or `runtime/pprof`, read with `go tool pprof`).

A **flame graph** draws those stacks as stacked boxes: width is the share of samples, the y-axis is stack depth, and the top edge is what was on the CPU. Brendan Gregg's page stresses that the x-axis is sorted alphabetically: it is not the passage of time. The perf-flame-graphs course covers recording and reading profiles in depth, and hardware-performance-counters covers the counters used below; here we only need the shares.

```
// kv.go (shared): Encode writes each tagged field as name=value.
func Encode(sb *strings.Builder, v any) {
	rv := reflect.ValueOf(v)
	for _, f := range cachedFields(rv.Type()) {
		// ... write f.name, '=', the field value, '\n'
	}
}

// main (before): re-reads struct tags with reflection on every call.
func cachedFields(t reflect.Type) []field { return fieldsOf(t) }

// branch (after): compute once per type, then reuse.
var fieldCache sync.Map // reflect.Type to []field

func cachedFields(t reflect.Type) []field {
	if fs, ok := fieldCache.Load(t); ok {
		return fs.([]field)
	}
	fs, _ := fieldCache.LoadOrStore(t, fieldsOf(t))
	return fs.([]field)
}
```
*The worked example for the rest of the course: a toy Go package written for this lesson that encodes structs as key=value lines. The PR caches the per-type field list instead of rebuilding it with reflection on every call.*

```
# The end-to-end job: encode 10 million records and SHA-256 each one.
$ GOMAXPROCS=2 ./export-old -n 10000000 -cpuprofile old.prof
10000000 records in 4.651 s
$ go tool pprof -top -cum -focus=main.main export-old old.prof
Showing nodes accounting for 0.76s, 16.78% of 4.53s total
      flat  flat%   sum%        cum   cum%
         0     0%     0%      0.76s 16.78%  main.main
         0     0%     0%      0.65s 14.35%  example.com/kv.Encode
         0     0%     0%      0.47s 10.38%  example.com/kv.cachedFields (inline)
     0.03s  0.66%  0.66%      0.47s 10.38%  example.com/kv.fieldsOf
     0.04s  0.88%  1.55%      0.25s  5.52%  runtime.growslice
     0.02s  0.44%  2.43%      0.11s  2.43%  reflect.StructTag.Get (inline)
     0.01s  0.22%  5.08%      0.09s  1.99%  crypto/sha256.Sum256
```
*Real output (trimmed) on an ARM processor shared with other jobs, Go 1.24. flat is time in the function itself; cum adds everything it calls. Under main.main (0.76 s of samples), Encode has 0.65 s and the reflective field lookup alone 0.47 s.*

> **warn:** Check that the profile is sane before reading it. In this run on macOS, most samples (3.77 s of 4.53 s) fell outside `main.main`, in runtime frames: 2.64 s in `runtime.kevent` under the garbage collector's start-the-world step and 0.85 s in `runtime.madvise`, even though the program was busy computing. We therefore read shares *within* the `main.main` subtree (`-focus`) and cross-check them against a benchmark. A profile whose top frame makes no sense is a measurement problem first.

**Animation: Where main.main's samples went (seconds of samples)**
1. Before: the reflective field lookup is 0.47 of main.main's 0.76 s of samples (62%). Encode as a whole is 0.65 s (86%). This is the mechanism the PR claims to remove.
2. After, same 10 million records: the cached lookup drops to 0.01 s of samples; the rest of Encode (0.21) and SHA-256 (0.08) barely move. The job's total samples under main.main fall from 0.76 to 0.34 s.

A profile shows *where* time went; hardware **counters** show *what the CPU did*. The processor counts events such as instructions retired (completed), cycles, cache misses and branch mispredictions. On Linux `perf stat` reads them; on macOS, `/usr/bin/time -l` prints the process's instructions retired and cycles.

The explanation "we stopped re-reading struct tags on every call" predicts fewer instructions in proportion to the time saved. Measured over 10 runs per side, alternating the two builds: the median count fell from 23.42 billion to 8.54 billion instructions (2.74x fewer) while the run time fell 2.66x. The counter moved the way the explanation predicts. If time had moved but instructions had not, the explanation is wrong: look at cycles and cache-miss counters for a memory effect (lesson 8 shows one), and rule out a layout accident (microbenchmarking-pitfalls) before claiming a win.

Now the end-to-end question. **Amdahl's law** (Gene Amdahl, AFIPS Spring Joint Computer Conference, 1967) gives the overall speedup when only part of a run gets faster. Let $f$ be the fraction of the original run time spent in the part you changed and $s$ how many times faster that part became. The untouched part still takes $1-f$ of the old time and the changed part now takes $f/s$, so the new time is $(1-f) + f/s$ of the old one and the speedup is its inverse. As $s$ grows without limit the speedup approaches $1/(1-f)$: the part you did not touch sets the ceiling.

$$
S_{\text{overall}} = \frac{1}{(1-f) + f/s}, \qquad \lim_{s\to\infty} S_{\text{overall}} = \frac{1}{1-f}
$$
*f is the fraction of end-to-end time in the changed code, s its local speedup. Example: f = 0.5 and s = 2 give 1 / (0.5 + 0.25) = 1.33, so the job takes 25% less time.*

**Predict:** Your microbenchmark shows a function got 2x faster (s = 2). The profile says that function is 5% of the service's request time (f = 0.05). What end-to-end gain should the PR claim?

*Answer:* About **2.5% less time** per request (speedup 1.026). Even an infinitely fast function would only give $1/(1-0.05) = 1.053$, a 5% gain. Headline the 2x in the microbenchmark section if you like, but the PR should state the end-to-end effect, ideally measured, so the reviewer can weigh it against the added code.

**Animation: Amdahl's law: overall speedup vs fraction sped up**
1. s = 2: even at f = 0.9 the job gets only 1.82x faster, and at f = 0.05 it is 1.026x. Small f means small end-to-end gains whatever s is.
2. s = 3.78, the kv benchmark's local speedup. At f = 0.855 (Encode's share of main.main) the curve predicts 2.69x; the measured job speedup, the dot, is 2.66x.
3. s = 20: the curve hugs the limit 1/(1 - f). Past a point, making the hot function faster buys little; the untouched 1 - f dominates.

The worked numbers, all measured in the same setup: the microbenchmark (commands in lesson 3, full table in lesson 5) puts Encode at 382.5 ns before and 101.2 ns after (benchstat, 10 interleaved runs each), so $s = 3.78$. The profile puts Encode at $f = 0.65/0.76 = 0.855$ of the job's own samples. Amdahl predicts $1/(0.145 + 0.855/3.78) = 2.69$x. Running the whole job (2 million records) 10 times per side, alternating the builds in the balanced order of lesson 3, gave medians of 0.881 s before and 0.331 s after: 2.66x, within about 1% of the prediction. Part of that closeness is luck: f rests on only 76 samples, and three reruns of the profile gave f from 0.80 to 0.86, predictions of 2.43x to 2.72x.

That agreement is the evidence a reviewer wants: the profile located the cost, the counters confirmed the mechanism, the microbenchmark measured the local gain, and the end-to-end run confirmed it matters. A large mismatch would mean one of the four is wrong.

> **key:** Explain, then scale. Show where the time went (profile), why the change removes it (counters move as predicted), and what it is worth end to end (Amdahl's prediction checked against a measured run). A big local speedup in a function with a small f is a small PR.

**Quiz:** A function is 20% of a batch job's run time (f = 0.2). Your PR makes that function 4 times faster. Roughly how much shorter does the job get?
A. 75% shorter, since the function is 4 times faster
B. 20% shorter, since the function's share is gone
C. About 4 times shorter overall
D. About 15% shorter: new time is 0.8 + 0.2 / 4 = 0.85 of the old

*Answer:* D. About 15% shorter: new time is 0.8 + 0.2 / 4 = 0.85 of the old. Amdahl: the untouched 80% still takes 0.8 of the old time and the function takes 0.2 / 4 = 0.05, so the job runs in 0.85 of the old time (speedup 1.18). Even removing the function entirely would only save 20%.

**Quiz:** In a flame graph of your service, the box for `parseHeaders` sits to the left of `writeBody` and is three times wider. What does that tell you?
A. parseHeaders appeared in about three times as many samples, so it used roughly three times the CPU time; left-to-right order means nothing about when it ran
B. parseHeaders ran first, then writeBody
C. parseHeaders is called three times as often as writeBody
D. parseHeaders has three times as many lines of code

*Answer:* A. parseHeaders appeared in about three times as many samples, so it used roughly three times the CPU time; left-to-right order means nothing about when it ran. Width is the share of samples containing that frame, a proxy for time on the CPU. The x-axis is sorted alphabetically, not by time, and a sampling profiler counts time, not calls: one slow call and many fast ones can have the same width.

## Lesson 3: Noise and bias: making before and after comparable

Two different things can make a benchmark lie. **Noise** is random variation: the same binary gives 100.2 ms, then 99.7 ms, then 101.1 ms. Repeating runs and averaging shrinks its effect. **Bias** is systematic: something about the setup favors one side every time. Repetition does nothing against bias. LLVM's (the compiler project behind Clang) benchmarking tips put it this way: low noise "is required, but not sufficient. It does not exclude measurement bias."

The prerequisite course microbenchmarking-pitfalls covered the usual noise sources (frequency scaling and boost, core migration, competing processes, SMT siblings, NUMA), the Linux commands that tame them, and why interleaved runs beat running all of A and then all of B. This lesson adds what is specific to a PR: tuning a machine with one command, choosing a run order that cancels drift exactly, and building both sides the same way.

```
# pyperf: tune the machine (Linux, needs root), and undo it afterwards
python3 -m pyperf system tune
python3 -m pyperf system reset

# Whole commands: hyperfine runs warmups, then at least 10 timed runs
# Note: it runs all of tool-old, then all of tool-new (blocked order)
hyperfine --warmup 3 './tool-old input.txt' './tool-new input.txt'
```
*Commands from the pyperf and hyperfine docs. pyperf is the Python toolkit behind Python's own benchmark suite; hyperfine is a command-line tool that times whole programs. It runs all of one command, then all of the next, so alternate the order across calls or loop over the binaries yourself.*

`pyperf system tune` bundles several of these: it sets the CPU scaling governor to `performance`, raises the minimum CPU frequency to the maximum, stops the `irqbalance` service (a daemon that keeps moving hardware interrupts between CPUs) and sets interrupt affinity (which CPUs handle each interrupt), lowers the perf-event sample rate (how often the kernel's profiling events may interrupt the CPU to take a sample) to its minimum, and disables Intel Turbo Boost where it can. It also checks whether CPUs are isolated with the `isolcpus=` kernel option, which tells the scheduler to keep ordinary tasks off the listed CPUs so a benchmark pinned there runs alone. The pyperf docs report that isolating at least one core has a significant impact on stability, and LLVM's guide says that with shielded cores (moved out of the scheduler's way with cset shield), SMT siblings disabled and `perf stat -r 10` (Linux perf's counting mode, repeating the command 10 times and printing the mean and its spread), you can expect variations under 0.1%.

**Predict:** No code changed: A and B are the same binary, true time 100 ms. But the machine slowly heats up, so each run slot takes 0.4 ms (0.4% of the true time) longer than the previous one. You run 6 runs of A, then 6 runs of B. What does the comparison report?

*Answer:* B looks **2.38% slower** (mean 103.4 ms vs 101.0 ms), and with this little noise a test would call it significant. The drift is bias: every B run happened later than every A run. Repeating more runs in the same order makes the false result *more* confident, not less.

**Animation: Run order turns drift into a fake regression**
1. Blocked order: all A runs, then all B runs. Labels are each run's time in ms under the drift model. Mean A is 101.0, mean B is 103.4: B looks 2.38% slower with no code change.
2. Interleaved A, B, A, B: drift now lands on both sides. Mean A 102.0, mean B 102.4. The fake gap shrinks to 0.39%, because B still always runs one slot after A.
3. A, B, B, A pattern: under a linear drift each pair of slots balances out exactly. Both means are 102.2 ms and the fake gap is 0.00%. Simplified: real drift is not linear, so randomizing order also helps.

The other half of a fair comparison is the build. Both sides must come from clean checkouts built with the same compiler, flags and command; comparing a fresh optimized build of your branch with last week's debug build of main measures the build, not the patch. `git worktree add` creates a second working tree linked to the same repository, so you can keep main and your branch checked out side by side, build each from scratch and run them alternately. Record the setup the comparison tool prints, plus anything it does not (compiler version, tuning), for the PR.

```
# Two clean trees from one repository
git worktree add --detach ../base main   # baseline
git worktree add ../patch cache           # your branch (not checked out here)
(cd ../base  && go test -c -o ../old.test .)
(cd ../patch && go test -c -o ../new.test .)

# Interleave: old, new, old, new ... 10 runs each
for i in $(seq 10); do
  ../old.test -test.run='^$' -test.bench=Encode -test.benchmem >> old.txt
  ../new.test -test.run='^$' -test.bench=Encode -test.benchmem >> new.txt
done
benchstat old.txt new.txt

# Setup lines benchstat printed, to paste into the PR
goos: darwin
goarch: arm64
cpu: <ARM processor model>
# plus: go1.24.2, GOMAXPROCS=2, shared machine, not tuned
```
*The commands used for the kv example in this course (GOMAXPROCS=2, the cap on OS threads running Go code at once, was set in the environment). Building test binaries once and running them alternately keeps compilation out of the timed loop.*

> **warn:** A small, very stable difference can still be a layout accident: your patch moved code, and alignment changed. Recall from microbenchmarking-pitfalls that link order alone moved perlbench's measured -O3 speedup between 0.92 and 1.10. If a 1 to 2% win appears in code you did not expect to matter, rebuild with a different layout or test on another machine before claiming it.

> **key:** Repetition fights noise; only experimental design fights bias. Same machine, same build flags, interleaved or balanced run order, and a second setup for surprising results.

**Quiz:** After `pyperf system tune` and CPU pinning, your runs vary by only 0.1%, and the patched build is 1.5% faster in every run. What can you still not conclude?
A. That the result is affected by noise
B. That the 1.5% comes from your change rather than a layout or order effect that favors the patched build
C. That the benchmark ran at all
D. That pyperf was installed correctly

*Answer:* B. That the 1.5% comes from your change rather than a layout or order effect that favors the patched build. Low noise makes the gap statistically clear, but it says nothing about bias. Run order, code layout or environment size can shift one build consistently. Interleaving, rebuilding with different layouts or another machine tests for that.

**Quiz:** Your PR's table compares `main` built yesterday with `make` (default flags) against your branch built today with `make CFLAGS=-O3`, both run interleaved 10 times. What is wrong?
A. The two builds differ in flags, so the measured gap mixes the effect of -O3 with the effect of the patch
B. Nothing: interleaving removes any difference between the builds
C. Ten runs are too few for a C program
D. Builds must be made on the same day for the timestamps to match

*Answer:* A. The two builds differ in flags, so the measured gap mixes the effect of -O3 with the effect of the patch. Interleaving fights drift during the session; it cannot remove a difference baked into the binaries. Build both sides from clean trees with the same command (two worktrees make this easy) so the patch is the only difference.

## Lesson 4: Is the difference real? t-tests, U tests and p-values

With repeated runs you have two samples: n times before and n times after. The question is whether the gap between them is larger than the noise inside each sample. Statistics frames it as a **null hypothesis**: "the change made no difference". A test computes a **p-value**, the probability of seeing a gap at least this large if the null hypothesis were true. If p is below a threshold **alpha** (0.05 by default in benchstat and Google Benchmark's compare.py), the difference is called statistically significant.

pyperf's `compare_to` uses Student's two-sample, two-tailed t-test at the 95% level. "Student" was the pen name of William Gosset, who published the test in 1908; two-tailed means it flags a change in either direction, faster or slower. Its source computes a t score from the two means and the **pooled variance** (the spread of both samples combined), then compares it with a **critical value**: the score that pure noise exceeds only 5% of the time, read from the **t distribution** (the curve the t score follows when nothing changed: bell-shaped like the normal curve but with wider tails, because the spread is estimated from only a few runs) for $2n-2$ **degrees of freedom** (the number of runs minus the two means estimated from them). If $|t|$ is at least the critical value, it reports the change; otherwise it prints "Not significant!".

Where does the formula come from? The mean of n runs wobbles less than a single run: its variance is the run variance divided by n. The difference of two independent means adds their variances, so it wobbles with variance $2 s_p^2 / n$, and the square root of that is its **standard error**. The t score is the gap between the means divided by that standard error: how many typical noise-sized wobbles the gap spans.

$$
t = \frac{\bar a - \bar b}{\sqrt{2 s_p^2 / n}}, \qquad s_p^2 = \frac{\sum_i (a_i - \bar a)^2 + \sum_i (b_i - \bar b)^2}{2n - 2}
$$
*pyperf's t score, n runs per side: the gap between the means over the square root of 2 times the pooled variance over n. The pooled variance sums each run's squared distance from its own mean, over both sides, and divides by 2n minus 2. For n = 5 per side, df = 8 and the 95% critical value is 2.306.*

**Predict:** Experiment 1: baseline mean 100 ms, patched mean 97 ms (a 3 ms gap). Experiment 2: baseline 100 ms, patched 96 ms (a 4 ms gap). Both use 5 runs per side; in experiment 1 the runs stay within 2 ms of their means, in experiment 2 they swing by up to 6 ms. Which one does pyperf call significant?

*Answer:* Only **experiment 1**. Its runs barely vary (pooled variance 2.5, so t = 3.0, above 2.306). Experiment 2 has the bigger gap but its runs swing by several ms (pooled variance 18, t = 1.49), so the gap is within the noise. Significance depends on gap divided by spread, not on the gap alone.

**Animation: Worked t-test: same size gap, different noise**
1. Experiment 1. Baseline runs stay within 2 ms of their mean (100), patched runs within 2 ms of theirs (97). Pooled variance is 2.5.
2. t = 3 / sqrt(2 x 2.5 / 5) = 3.00. That is above the critical value 2.306 for df = 8, so pyperf reports the change as significant.
3. Experiment 2. The gap is larger (100 vs 96) but runs swing by up to 6 ms. Pooled variance is 18.
4. t = 4 / sqrt(2 x 18 / 5) = 1.49, below 2.306: "Not significant!". The answer is more runs or less noise, not a bigger headline number.

The t-test compares means and works best when samples are roughly bell-shaped. benchstat and Google Benchmark's `compare.py` instead use the **Mann-Whitney U test**, a non-parametric test (it makes no assumption about the shape of the distribution). It looks only at order: across every pair of one before-run and one after-run, how often is the before-run slower? With 10 runs per side there are 100 pairs. If nothing changed you expect about half, 50; if every pair favors the new code, U is 100. benchstat also summarizes each side with the **median** and a 95% **confidence interval** (a range built so that, over many repeated experiments, 95% of such ranges contain the true value) instead of the mean. Go reports times in ns/op, nanoseconds per operation.

**Animation: U test on benchstat's example data (ns/op, sorted)**
1. Encode/format=json, 10 runs each from the benchstat docs. With 10 values the median is the average of the 5th and 6th (marked): 1718 and 1422.5 ns, a change of -17.20%.
2. Every new value (max 1447) is below every old value (min 1705): all 100 pairs favor new, so U = 100. benchstat prints p=0.000.
3. Encode/format=gob: the samples overlap. Old is slower in only 39.5 of 100 pairs (ties count half), close to the 50 expected with no change. benchstat prints "~" with p=0.446.

Recomputing with SciPy's `mannwhitneyu` on the same data gives U = 100 for json (exact p about 0.00001 with `method='exact'`; SciPy's default normal approximation, which treats U as following a bell curve, gives about 0.0002) and U = 39.5 with p of about 0.45 for gob, in line with benchstat's printed values. In Google Benchmark, run with `--benchmark_repetitions=N` so `compare.py` has samples; it reports changes as $(new - old)/|old|$ and its docs warn the U test needs no fewer than 9 repetitions to be meaningful.

How many runs do you need? For the t-test, the score grows with $\sqrt{n}$. Writing the true change as $\delta$ and the noise as the coefficient of variation CV (standard deviation divided by mean), both in percent, the gap is $\delta$ and the pooled variance is about CV squared. Putting those into the t formula gives $t \approx (\delta / CV)\sqrt{n/2}$: the change divided by the noise, times the square root of n over 2. Solving for n gives $n \approx 2\,(t \cdot CV / \delta)^2$, so the runs needed grow with the square of noise over effect. Drag the sliders below: with a 1% change and 2% CV, you need 32 runs per side to reach the critical value of about 2.0; halve the noise to 1% CV and 9 runs suffice. These n make the *expected* t equal the critical value, so a real change of that size is caught only about half the time. For an 80% chance, use about 2.8 in place of t, roughly doubling n (63 runs at 2% CV).

**Animation: t score vs runs per side**
1. 1% change, 2% CV: t reaches 2.0 only at 32 runs per side. With 10 runs, t is 1.12 and the change would be missed.
2. Halve the noise to 1% CV: t reaches the critical value at 9 runs (2.121 vs 2.120 for df 16). Halving noise cuts the runs needed by about 4x.
3. A 5% change at 2% CV is clear with 3 runs per side. Big wins are easy to show; small ones need tuning or many runs.

> **key:** Significant is not the same as large. benchstat's docs stress that with enough low-noise data even very small changes become significant. Report the size of the change and its spread, and use the test only to answer "is this more than noise?"

**Quiz:** You run Google Benchmark's compare.py with 3 repetitions per side. The time column shows -0.04 (4% faster) and the p-value is 0.10. What is the right conclusion?
A. The change makes it 4% faster; p-values above 0.05 only matter for regressions
B. There is not enough evidence either way: rerun with at least 9 repetitions, decided in advance
C. The change has no effect, since the test failed
D. The change is 10% likely to be faster

*Answer:* B. There is not enough evidence either way: rerun with at least 9 repetitions, decided in advance. Failing to reject the null hypothesis is not proof of no effect, especially with 3 samples; the tool's docs warn the U test needs no fewer than 9 repetitions. With 3 runs per side the smallest p the two-sided U test can give is 0.10, so it could never pass 0.05. Choose a sample size up front and rerun once, rather than reading the 4% as either real or zero.

**Quiz:** Your benchmark's noise CV drops from 2% to 1% after CPU pinning. Roughly how does the number of runs needed to detect the same change scale?
A. It halves
B. It stays the same
C. It drops to about a quarter
D. It doubles

*Answer:* C. It drops to about a quarter. Runs needed scale with the square of noise over effect: n is about 2 (t CV / delta) squared. Halving CV cuts n by about 4, from 32 to 9 runs per side for a 1% change in the worked model.

## Lesson 5: Reporting honestly: geomeans, many benchmarks and costs

Real projects run a suite of benchmarks, and a change speeds some up and slows others down. Both pyperf and benchstat summarize a suite with the **geometric mean** of the per-benchmark ratios (new over old). pyperf's docs cite Fleming and Wallace's 1986 paper on summarizing benchmark results for this choice. A geometric mean treats a 2x slowdown and a 2x speedup as cancelling, which an arithmetic mean of ratios does not.

$$
\text{geomean} = \Big(\prod_{i=1}^{k} \frac{t_i^{new}}{t_i^{old}}\Big)^{1/k}
$$
*In words: multiply the k new-over-old time ratios together and take the k-th root. A value below 1 means faster overall. Doubling one ratio doubles the product, so the geomean grows by a factor of the k-th root of 2 (1.072 for k = 10).*

**Animation: pyperf docs example: Python 3.7 vs 3.6 (time ratio)**
1. Per-benchmark time ratios from the pyperf compare_to example: 2.09/2.13 = 0.981 (faster), 5.28/3.70 = 1.427 and 6.05/4.61 = 1.312 (slower).
2. Geometric mean of the three: 1.225, printed as 1.22x slower. One benchmark improved, but the suite as a whole regressed, and the summary says so.

The same applies to benchstat's example: json went from 1.718 to 1.423 µs (-17.20%) and gob did not change significantly (3.066 vs 3.070 µs). The geomean of medians, the square root of 1.718 times 3.066 before, goes from 2.295 to 2.090 µs, a -8.94% change. A PR that quoted only "17% faster" without the per-benchmark table would oversell it.

**Predict:** Your PR touches nothing that matters for speed. You run 20 independent benchmarks and test each at alpha = 0.05. What is the probability that at least one is reported as a significant change?

*Answer:* About **64%**: each test stays quiet with probability 0.95, so all 20 stay quiet with probability $0.95^{20} = 0.358$, and $1 - 0.358 = 0.642$. benchstat's docs warn about exactly this: at alpha 0.05 you should *expect* about 5% of benchmarks to show a significant change when nothing changed. One flagged benchmark out of twenty is weak evidence. This is the **multiple testing** problem: every extra test is another chance for noise to cross the threshold.

**Animation: Chance of at least one false 'significant' result**
1. One benchmark, one test: a 5% chance of a false positive, which is what alpha = 0.05 means.
2. Each extra test is another chance: 22.6% at 5 tests, 40.1% at 10, 64.2% at 20 (computed as 1 - 0.95^k, assuming independent tests).
3. A 50-benchmark suite almost always flags something by chance (92.3%), and 100 benchmarks 99.4%. Expect noise hits; look for patterns and large effects.

The same trap appears over time: rerunning until the tool finally says "significant" is multiple testing in disguise, and benchstat's docs call it a common statistical error. Their advice: pick a number of runs (at least 10, ideally 20), stick to it, and accept the answer. Report every benchmark in the suite, including the ones that got slower, not just the winners.

Time is not the only cost. Report memory use, binary size and compile time when your change can affect them. For metrics that have no noise, such as the size of a compiled binary, benchstat supports `assume=exact` unit metadata: it then warns about any variation and compares even a single before and after value. And as the kernel guide says, name the trade-off in plain words: more memory for less CPU, a heuristic that helps one workload and hurts another, or code that is harder to read.

Those costs can be measured as easily as time. For the kv example: Go's `-benchmem` flag (or `b.ReportAllocs()`) adds **B/op**, bytes allocated per operation, and **allocs/op**, heap allocations per operation, and benchstat compares them like time. Peak memory of a whole program is its **maximum resident set size** (RSS, the most physical memory it held at once): GNU time's `-v` report on Linux includes it, and `/usr/bin/time -l` prints it on macOS. Binary size comes from `size` or the file size; mark it `assume=exact` for benchstat, since one build per side is enough.

```
$ benchstat old.txt new.txt          # 10 interleaved runs each
         |   old.txt   |               new.txt               |
         |   sec/op    |   sec/op     vs base                |
Encode-2   382.5n +- 1%   101.2n +- 1%  -73.54% (p=0.000 n=10)
         |    B/op     |    B/op     vs base                 |
Encode-2   608.0 +- 0%   248.0 +- 0%  -59.21% (p=0.000 n=10)
         |  allocs/op  |  allocs/op   vs base                |
Encode-2   9.000 +- 0%   5.000 +- 0%  -44.44% (p=0.000 n=10)

Whole job, 10 ABBA runs each (median), /usr/bin/time -l:
  max RSS       9.83 MB    9.78 MB    no meaningful change
Binary size (export, bytes):
  2,901,794 before   2,901,890 after  (+96 bytes)
```
*Measured on a shared ARM processor (box characters replaced with ASCII). The cache cut allocation per call; peak memory of the job did not move, and the code grew by 96 bytes. All three belong in the PR's costs section.*

```
## Performance
Workload: BenchmarkEncode, 10 runs per side of prebuilt test
  binaries, interleaved (commands below)
End to end: export job 2.66x faster (0.881 s to 0.331 s,
  10 ABBA runs); Encode was 86% of its profile
Machine: ARM processor, go1.24.2, GOMAXPROCS=2, not tuned
Tool: benchstat old.txt new.txt

<full benchstat table, every benchmark in the package>

## Costs
- Memory: one cache entry per distinct type, never freed;
  peak RSS unchanged
- Binary: +96 bytes
- Code: adds a sync.Map keyed by type
```
*A sketch of a performance section for a PR body: method first, the full table, then the costs. Adapt the commands to your project's own benchmark harness.*

> **warn:** Do not cherry-pick. Quoting only the best benchmark, dropping a regressed one, or rerunning until a borderline result flips are all ways to make noise look like a win. Reviewers who rerun your commands will find out.

**Quiz:** A suite has 3 benchmarks with time ratios (new/old) 0.50, 2.00 and 1.00. What does the geometric mean say, and what would the arithmetic mean of ratios say?
A. Geomean 1.00 (no change); arithmetic mean 1.17 (17% slower)
B. Geomean 1.17; arithmetic mean 1.00
C. Both say 1.00
D. Geomean 0.50; arithmetic mean 2.00

*Answer:* A. Geomean 1.00 (no change); arithmetic mean 1.17 (17% slower). The product 0.5 x 2 x 1 = 1, so the geomean is 1.00: a halving and a doubling cancel. The arithmetic mean (0.5 + 2 + 1)/3 = 1.17 is pulled up by the slowdown, which is why suite summaries use the geometric mean of ratios.

**Quiz:** Spot the bug in this workflow: "I ran benchstat with -count=10. Result: ~ (p=0.12). I reran twice more; the third time it said -3.1% (p=0.03), so I put that in the PR."
A. Nothing is wrong: the last run is the most recent data
B. -count=10 is too many runs
C. It is multiple testing: rerunning until p drops below 0.05 makes a false positive likely, so the reported result is biased
D. benchstat cannot handle p-values above 0.1

*Answer:* C. It is multiple testing: rerunning until p drops below 0.05 makes a false positive likely, so the reported result is biased. Each rerun is another chance for noise to cross the threshold. benchstat's docs say to fix the number of runs in advance and not rerun until it reports a change, because that creates a statistical bias toward false positives.

## Lesson 6: Benchmarks in the project's own harness, and GPU timing done right

A number in a PR description is measured once. A benchmark committed with the PR keeps measuring: the reviewer reruns it with one command, and the project's regression checks (lessons 7 and 8) watch it after merge. So the best performance PRs add or extend a benchmark in the project's own harness, the framework and directory where its benchmarks already live, rather than attaching a private script.

```
// kv_test.go: lives next to the code, runs with go test
func BenchmarkEncode(b *testing.B) {
	var sb strings.Builder // setup: not timed
	for b.Loop() {
		sb.Reset()
		Encode(&sb, u)
	}
}

// Quick check, one side at a time (blocked order):
//   go test -run='^$' -bench=Encode -benchmem -count=10 > new.txt
// For the PR numbers, interleave prebuilt binaries as in lesson 3,
// then: benchstat old.txt new.txt
```
*The benchmark used for the kv example. -run='^$' skips the unit tests, -count=10 gives benchstat its samples, -benchmem adds B/op and allocs/op.*

`b.Loop` arrived in Go 1.24. Per the testing docs, it resets the benchmark timer the first time it is called and stops it when it returns false, so setup and cleanup are not measured; the Go blog adds that it prevents unwanted compiler optimizations inside the loop, the dead-code trap from microbenchmarking-pitfalls. The older `for range b.N` style needs `b.ResetTimer` and a sink for results to get the same effect. The testing docs say new benchmarks should prefer `b.Loop`.

Other ecosystems, with the command a reviewer will run:

- **asv** (airspeed velocity), used by NumPy, SciPy and pandas: benchmark classes with `time_` methods and a `setup` method whose cost is not timed. NumPy wraps it as `spin bench -c main -t bench_core`; pandas documents `asv continuous -f 1.1 upstream/main HEAD -b ^groupby`, where `-f 1.1` (the default factor) reports benchmarks that changed by more than 10%. pandas notes that pasting a relevant subset of results into the PR is usually enough.
- **pytest-benchmark**: save a run with `--benchmark-autosave`, compare with `--benchmark-compare=0001`, and fail on regression with `--benchmark-compare-fail=min:5%`.
- **criterion.rs**: benchmark main, switch to the branch, rebuild, benchmark again; criterion compares against the saved run.
- **Google Benchmark**: `--benchmark_repetitions=N` reports mean, median, standard deviation and coefficient of variation, and `compare.py` (lesson 4) tests the difference.

GPU code adds one trap that the prerequisite did not cover. PyTorch's CUDA notes say "By default, GPU operations are asynchronous": a call such as `a @ b` puts the work in the device's queue and returns at once, and the GPU runs it later. The notes draw the consequence: "time measurements without synchronizations are not accurate." A timer around the call measures how long it took to *queue* the work, unless you wait for the device first.

**Predict:** On an Apple GPU (PyTorch's MPS backend, Metal Performance Shaders, also asynchronous), a 4096 x 4096 matrix multiply is timed 20 times with `time.perf_counter()` around `a @ b`, then 20 times with `torch.mps.synchronize()` before the second timestamp. How far apart are the two medians?

*Answer:* Measured in three sessions: unsynchronized medians of 0.060, 0.099 and 0.073 ms; synchronized medians of 18.83, 18.81 and 18.75 ms. The unsynchronized timer reports roughly **190 to 310 times too little**, and its spread is mostly launch jitter. A PR built on the unsynchronized number would claim a speedup for anything that queues work faster.

**Animation: Where an unsynchronized timer stops**
1. The CPU queues the matmul and returns after about 0.06 ms; a timer read here stops at the marker. Simplified: the launch bar and marker are drawn wider than 0.06 ms so they are visible at this scale.
2. Meanwhile the GPU does the actual work, which takes about 18.8 ms. None of it is inside the unsynchronized measurement.
3. With a synchronize before the second timestamp, the CPU waits until the queue drains, and the timer stops at 18.8 ms, after the work it is meant to measure.

```
import time, statistics as st, torch
torch.set_num_threads(2)
a = torch.randn(4096, 4096, device="mps")
b = torch.randn(4096, 4096, device="mps")
for _ in range(3):
    a @ b                     # warm up: first calls pay one-time setup
torch.mps.synchronize()

def timed(sync):
    t = time.perf_counter()
    a @ b                     # returns once the work is queued
    if sync:
        torch.mps.synchronize()   # wait until the GPU has finished
    return (time.perf_counter() - t) * 1e3

for sync in (False, True):
    xs = []
    for _ in range(20):
        xs.append(timed(sync))
        torch.mps.synchronize()   # drain the queue between samples
    print(sync, round(st.median(xs), 3), "ms")

# One session's output (PyTorch 2.15, integrated Apple GPU, shared machine):
# False 0.06 ms
# True 18.826 ms
```
*Condensed from the script run for this lesson; the full version also printed min and max.*

```
# CUDA version, from the PyTorch CUDA notes
import torch
from torch.utils import benchmark

a = torch.randn(4096, 4096, device="cuda")
b = torch.randn(4096, 4096, device="cuda")

for _ in range(3):
    a @ b                       # warm up (cuBLAS init, first calls)
torch.cuda.synchronize()

# Option 1: CUDA events, as in PyTorch's CUDA notes
start = torch.cuda.Event(enable_timing=True)
end = torch.cuda.Event(enable_timing=True)
start.record()
a @ b
end.record()
torch.cuda.synchronize()        # wait for the events to be recorded
print(start.elapsed_time(end), "ms")

# Option 2: torch.utils.benchmark handles sync and warm-up
t = benchmark.Timer(stmt="a @ b", globals={"a": a, "b": b})
print(t.blocked_autorange(min_run_time=1))
```
*Shown for CUDA, from the PyTorch CUDA notes and benchmark recipe. Report the GPU model, driver, CUDA and PyTorch versions with the numbers.*

PyTorch's benchmark recipe explains why `torch.utils.benchmark.Timer` is the safer default: plain `timeit` "is not synchronizing CUDA and is thus only timing the time to launch the kernel", while the benchmark module does the synchronization and the warm-up for you. It also runs in a single thread by default (change it with `num_threads`, and say which you used), `blocked_autorange` takes measurements totaling at least 0.2 seconds so it can report spread, and `benchmark.Compare` prints many results as one table. Warm-up matters on GPUs because first calls pay one-time costs such as lazy initialization and, with `torch.backends.cudnn.benchmark`, algorithm autotuning. To see *why* a kernel got faster, use a GPU profiler such as Nsight Systems and Nsight Compute (the gpu-profiling-sol course).

> **warn:** Misconception: "my GPU change is 50x faster, the timer says so". If the timed region ends right after a launch, both sides measure only queuing. Synchronize (or use events, or `torch.utils.benchmark`), warm up, and check that the time scales with the work: doubling each matrix dimension should roughly multiply a matrix multiply's time by 8.

> **key:** Ship the benchmark with the PR, in the project's harness, and give the exact command. On a GPU, a time without synchronization is a launch time, not a run time.

**Quiz:** A PR adds a faster CUDA kernel and reports: `t0 = time.time(); out = fused(x); t1 = time.time()`, run once per side, 0.02 ms before and 0.01 ms after. What is the most important problem?
A. time.time() has too low resolution, so use time.perf_counter() instead
B. One run per side is too few, but the timing method is fine
C. The timer stops before the GPU finishes, so both numbers measure only the launch; it needs synchronization or events, warm-up and repeated runs
D. The kernel should be compared on the CPU instead

*Answer:* C. The timer stops before the GPU finishes, so both numbers measure only the launch; it needs synchronization or events, warm-up and repeated runs. GPU calls return once the work is queued. Without torch.cuda.synchronize() or CUDA events, both numbers time the launch. The run count and timer resolution are real but secondary problems: fixing them would give a precise measurement of the wrong thing.

**Quiz:** pandas' contributing guide runs `asv continuous -f 1.1 upstream/main HEAD -b ^groupby`. What does `-f 1.1` do?
A. Runs each benchmark 1.1 times as long
B. Reports benchmarks whose result changed by more than a factor of 1.1 (10%) between the two commits
C. Sets the significance level alpha to 0.11
D. Fails the run if any benchmark is 1.1 seconds or slower

*Answer:* B. Reports benchmarks whose result changed by more than a factor of 1.1 (10%) between the two commits. The factor is the ratio beyond which asv calls a result changed; 1.1 is also asv's default. Changes smaller than 10% are not listed. By default asv also checks the change against the run statistics it recorded (`--no-stats` turns that off, leaving only the factor and the medians), so a listed result has passed both filters.

## Lesson 7: Regression checks: perf bots and noise thresholds from history

Large projects do not rely only on the contributor's laptop. The Rust compiler runs a benchmark suite after every merged PR, tracks results over time on perf.rust-lang.org, and notes changes in a comment on the PR. Before merging, anyone with permission can request a perf run on a PR by commenting `@bors try @rust-timer queue`. bors is the Rust project's merge bot, which builds commits; rust-timer is the bot that queues benchmark runs. The dev guide says to request one if your PR may affect performance, especially adversely, and to ask the reviewer or the project's Zulip chat if you lack permission.

**Animation: A Rust perf run on a pull request**
1. The contributor opens a PR that may change compiler performance and asks for a perf run, since only authorized teams can trigger it.
2. The reviewer comments the trigger. bors first does a try build: a full release build for x86_64-unknown-linux-gnu.
3. When the build finishes, it is queued to run the benchmark suite, compiling a collection of popular crates in several configurations (fresh and incremental builds, among others).
4. rust-timer posts a summary comment on the PR with a link to the full comparison report against the parent commit.
5. After merge the suite runs again automatically, so a regression missed before merge still shows up and is noted on the PR.

A bot comparing two commits has one problem a human with benchstat does not: it may have only one measurement per commit per benchmark. rustc-perf solves this with history. For each benchmark it takes the results of the previous 30 commits on the main branch, computes the absolute relative change between each adjacent pair, and treats that spread as the benchmark's normal noise. A new change is **significant** only if it is an outlier against that history, using an interquartile range (IQR) fence. Quartiles split the sorted history into four equal parts: Q1 is the median of the lower half, Q3 the median of the upper half, and the IQR, Q3 minus Q1, is the width of the middle half. A fence is a cutoff a set number of IQRs above Q3, an idea from John Tukey's box plots; unlike a mean, it is not dragged up by a few wild past values.

$$
\text{threshold} = Q_3 + 3\,(Q_3 - Q_1), \qquad \text{significant} \iff \Big|\frac{b - a}{a}\Big| \ge \text{threshold}
$$
*a is the old result and b the new one. Q1 and Q3 are the lower and upper quartiles of historical adjacent-commit changes, so the threshold sits 3 IQRs above Q3. With too little history, rustc-perf falls back to a fixed 0.2% threshold.*

**Animation: Learning a noise threshold from history (% change)**
1. Simplified: 11 commit-to-commit changes of one benchmark (rustc-perf uses 30 commits), sorted. All are under 0.2%: this benchmark is quiet.
2. Q1 is the median of the lower half (indices 0 to 4): 0.080. Q3 is the median of the upper half (indices 6 to 10): 0.150. IQR = 0.070.
3. Threshold = 0.150 + 3 x 0.070 = 0.36%. Changes smaller than this are treated as normal noise for this benchmark.
4. New PR results: +0.20% is below 0.36%, not significant. +0.70% is a significant regression (1.9x the threshold). -0.90% is a significant improvement (2.5x).

How much a change matters also depends on the metric. rustc-perf treats user-space instruction counts (machine instructions executed outside the kernel, read from a hardware counter) as not typically noisy and every other metric (such as wall time or peak memory) as noisy, halving the magnitude it assigns to a given percentage change on noisy metrics. Lesson 8 shows why instruction counts are so much quieter and what they miss. Results are then summarized per PR: if there are both improvements and regressions of medium magnitude or more, the PR is labeled **mixed**, and a human triages it. Other ecosystems follow the same pattern with their own tools; read your project's contributing docs for its benchmark command and bot.

> **tip:** Before opening a performance PR, find the project's own harness (lesson 6 shows several: `go test -bench` plus benchstat for Go, asv for NumPy and pandas, pytest-benchmark, criterion.rs, and a Google Benchmark target for many C++ projects; rustc-perf for rustc is above). Numbers from the project's suite are more convincing than a custom script, and reviewers already know how to read them.

> **key:** Regression checks only work if noise is known. A bot learns each benchmark's normal spread from history and flags changes beyond it; you do the same by hand with repeated, interleaved runs and a test.

**Quiz:** A benchmark's historical adjacent-commit changes have Q1 = 0.10% and Q3 = 0.30%. Your PR changes it by +0.75%. Does rustc-perf's rule flag it?
A. Yes: 0.75% is above Q3
B. No: the threshold is 0.30 + 3 x 0.20 = 0.90%, and 0.75% is below it
C. Yes: anything above the fixed 0.2% default is flagged
D. No: only improvements are tested

*Answer:* B. No: the threshold is 0.30 + 3 x 0.20 = 0.90%, and 0.75% is below it. The fence is Q3 plus 3 times the IQR: 0.30 + 3 x 0.20 = 0.90%. A 0.75% change is within the benchmark's historical noise. The 0.2% default only applies when there is not enough history.

**Quiz:** The perf bot reports your PR as mixed: a target benchmark is 4% faster, but an unrelated one regressed by 1.2%, well above its threshold. What should you do?
A. Ignore it: the bot is noisy
B. Rerun the bot until the regression disappears
C. Remove the regressed benchmark from the suite
D. Investigate the regression and explain the trade-off (or fix it) in the PR so the reviewer can weigh it

*Answer:* D. Investigate the regression and explain the trade-off (or fix it) in the PR so the reviewer can weigh it. A change beyond the noise threshold is a real signal to investigate. The kernel guide's rule applies: describe the downsides so the reviewer can weigh costs against benefits. Rerunning until it vanishes is multiple testing, and editing the suite hides evidence.

## Lesson 8: Regression checks on noisy CI: instruction counts and simulators

Most projects cannot afford a quiet, dedicated benchmark machine. Their CI runs on shared cloud virtual machines, where a neighbor's job, a migration or a frequency change can move wall time by more than the 1% effect you want to catch. criterion.rs, a Rust benchmarking library, is blunt about it in its FAQ: should you run benchmarks in cloud CI? "You probably shouldn't (or, if you do, don't rely on the results)", because virtualization adds noise that can look like large performance changes.

The way out is to measure **work** instead of **time**. The number of instructions a program executes depends on the path its code takes through its input, not on how fast the machine happened to run that day, so neighbors and clock speed barely move it. Cachegrind, a tool in the Valgrind instrumentation framework that runs a program on a simulated CPU, says in its manual that it "measures the exact number of instructions executed by your program, not an approximation". Hardware counters give nearly the same thing natively, at full speed.

**Predict:** A single-threaded C program sorts the same 8 million integers with `qsort`. It is run 10 times (after one discarded warm-up) on a shared machine, recording wall time and the instructions-retired counter. Roughly how do the two coefficients of variation (CV, standard deviation over mean) compare?

*Answer:* Measured in three sessions: wall-time CV of 1.02%, 1.33% and 0.75%; instruction CV of 0.020%, 0.008% and 0.003%. Instructions were **about 50 to 250 times steadier**. Cycles, which count time in clock ticks and so feel cache and memory stalls but are less affected by frequency changes, sat in between at 0.25% to 0.57%.

**Animation: Run-to-run CV by metric, 10 runs of qsort (%)**
1. Session 1: wall time 1.02%, cycles 0.57%, instructions 0.020%. The instruction bar is too small to see at this scale, which is the point.
2. Session 2: wall time 1.33%, cycles 0.37%, instructions 0.008%. Wall time is the metric most affected by whatever else the machine is doing.
3. Session 3: 0.75%, 0.25%, 0.003%. Across sessions, wall-time CV itself moved by almost 2x; the instruction count stayed near zero.

What can each metric detect? Lesson 4's run-count formula, solved for the change, gives the smallest change a t-test spots: $\delta \approx t \cdot CV \sqrt{2/n}$. With 10 runs per side ($t = 2.101$ for 18 degrees of freedom), session 1's wall-time CV of 1.02% can detect about a 0.96% change (half the time; about 1.3% for an 80% chance); its instruction CV of 0.020% can detect about 0.019%. That is why a bot can afford a single run per commit on instruction counts and still flag sub-percent changes, which is the setting of rustc-perf's history-based threshold in lesson 7.

"Nearly" deterministic is not "exactly". The Go job from lesson 2, with a garbage collector and runtime threads, showed instruction CVs of 0.19% and 0.38%: still about three times steadier than its wall time (CVs of 0.59% and 1.29%), but far from zero.

Tools built on this idea:

- [iai-callgrind](https://github.com/gungraun/gungraun) (now named Gungraun) runs each Rust benchmark once under Valgrind and reports instruction counts and estimated cycles; its README calls it "perfectly suited to run in environments like a CI". criterion.rs's FAQ points to its predecessor Iai for the same reason.
- **CodSpeed**'s CPU simulation runs a benchmark once and estimates cycles from executed instructions, each weighted by its cost on real hardware, plus simulated cache misses. Its docs say system calls are excluded from the measurement, because they are the least consistent part of run time.
- **rustc-perf**: its [comparison code](https://github.com/rust-lang/rustc-perf/blob/master/site/src/comparison.rs) treats everything except user-space instructions as "typically noisy" and divides their changes by a noise factor of 2 before bucketing magnitude.

The trade-off: an instruction count is not a time. It misses memory latency (a cache miss is one instruction that can cost hundreds of cycles), parallelism, clock frequency, and, in simulators, system calls and I/O. Cachegrind's own manual warns its cache simulation is basic and "unlikely to reflect the behaviour of a modern machine", and it is off by default. A change can cut instructions and still run slower. The program below makes that concrete.

```
/* Sum v[idx[i]] over 16M ints, 4 passes. Setup builds both index
   arrays every run; the argument only picks which one the loop reads. */
unsigned *idx = shuffled ? shuf : seq;
long long sum = 0;
for (int r = 0; r < 4; r++)
  for (unsigned i = 0; i < N; i++) sum += v[idx[i]];

$ /usr/bin/time -l ./gather seq       # 3 runs each, medians
  loop 8.2 ms     484.9 M instructions   229.9 M cycles
$ /usr/bin/time -l ./gather shuffled
  loop 157.4 ms   486.0 M instructions   912.8 M cycles
```
*Excerpt of gather.c, written and run for this lesson (clang -O2, ARM processor, shared machine). Same loop, same work; only the memory access order differs.*

**Animation: Same instructions, different speed (shuffled over sequential)**
1. Instruction count: 486.0 M vs 484.9 M, a ratio of 1.00. An instruction-count bot would see no change between the two versions.
2. Cycles for the whole process: 3.97x more when the index is shuffled. Each random load misses the caches and the core waits.
3. Time of the summing loop alone: 157.4 ms vs 8.2 ms, 19.2x slower. A change that scrambles memory access can pass an instruction-count check and still be a large regression.

> **warn:** Misconception: "fewer instructions means faster". Instruction counts catch most compute regressions cheaply, but they are blind to cache misses, lock contention, parallel speedups and I/O. Keep wall-time measurements on quiet, dedicated machines for those; CodSpeed's walltime mode, for instance, uses bare-metal runners for exactly this.

> **key:** On shared CI, count work, not time: instruction counts or a cache simulator give one-run, sub-percent regression checks. Back them with wall-time runs on dedicated hardware, because a change can lower the count and still be slower.

**Quiz:** Your PR cuts a benchmark's instruction count by 6% on the project's CI. A maintainer then measures wall time on a dedicated machine and finds it 4% slower. What is the most likely explanation?
A. The change probably made memory access worse (for example more cache misses or pointer chasing), which instruction counts do not capture
B. The dedicated machine is noisier than CI, so its result should be ignored
C. Instruction counts are random, so the 6% is noise
D. Wall time and instruction counts always agree, so one measurement must be misconfigured

*Answer:* A. The change probably made memory access worse (for example more cache misses or pointer chasing), which instruction counts do not capture. An instruction count measures work, not stalls. Code that executes fewer instructions but touches memory in a worse order can take more cycles, as the gather example shows. Look at cycles and cache-miss counters to confirm, and report both numbers in the PR.

**Quiz:** On a cloud runner, a benchmark's wall-time CV is 3% and its instruction-count CV is 0.03%. With 10 runs per side and t = 2.101, roughly what is the smallest change each metric can detect?
A. Both about 1%
B. Wall time about 0.3%, instructions about 0.003%
C. Wall time about 2.8%, instructions about 0.028%
D. Wall time about 6%, instructions about 0.06%

*Answer:* C. Wall time about 2.8%, instructions about 0.028%. delta is about t x CV x sqrt(2/n) = 2.101 x CV x 0.447, or about 0.94 x CV. So 3% CV detects about 2.8% and 0.03% CV about 0.028%. A 1% regression is invisible to the wall-time check and obvious to the instruction count.

## Sources

- [Linux kernel: Submitting patches (Describe your changes)](https://docs.kernel.org/process/submitting-patches.html)
- [benchstat command documentation](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)
- [pyperf: Tune the system for benchmarks](https://pyperf.readthedocs.io/en/latest/system.html)
- [Google Benchmark: tools (compare.py)](https://github.com/google/benchmark/blob/main/docs/tools.md)
- [Google Benchmark: Reducing variance](https://github.com/google/benchmark/blob/main/docs/reducing_variance.md)
- [hyperfine README](https://github.com/sharkdp/hyperfine)
- [LLVM: Benchmarking tips](https://llvm.org/docs/Benchmarking.html)
- [Mytkowicz et al., Producing Wrong Data Without Doing Anything Obviously Wrong! (ASPLOS 2009)](https://users.cs.northwestern.edu/~robby/courses/322-2013-spring/mytkowicz-wrong-data.pdf)
- [Rust compiler dev guide: Performance testing](https://rustc-dev-guide.rust-lang.org/tests/perf.html)
- [rustc-perf: Comparison analysis](https://github.com/rust-lang/rustc-perf/blob/master/docs/comparison-analysis.md)
- [Go: Diagnostics (profiling)](https://go.dev/doc/diagnostics)
- [Brendan Gregg: Flame Graphs](https://www.brendangregg.com/flamegraphs.html)
- [git-worktree documentation](https://git-scm.com/docs/git-worktree)
- [Go blog: More predictable benchmarking with testing.B.Loop](https://go.dev/blog/testing-b-loop)
- [asv: Commands (continuous, compare)](https://asv.readthedocs.io/en/latest/commands.html)
- [pandas: Contributing to the code base (running the performance test suite)](https://pandas.pydata.org/docs/development/contributing_codebase.html)
- [PyTorch recipe: PyTorch Benchmark](https://docs.pytorch.org/tutorials/recipes/recipes/benchmark.html)
- [PyTorch: CUDA semantics (asynchronous execution)](https://docs.pytorch.org/docs/2.15/notes/cuda.html)
- [criterion.rs FAQ](https://bheisler.github.io/criterion.rs/book/faq.html)
- [Valgrind: Cachegrind manual](https://valgrind.org/docs/manual/cg-manual.html)
- [CodSpeed: CPU Simulation instrument](https://codspeed.io/docs/instruments/cpu)
- [Go testing package (B.Loop)](https://pkg.go.dev/testing)
- [NumPy: Benchmarking](https://numpy.org/devdocs/benchmarking.html)
- [pytest-benchmark: Comparing past runs](https://pytest-benchmark.readthedocs.io/en/latest/comparing.html)
