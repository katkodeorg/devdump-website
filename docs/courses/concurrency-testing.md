# Concurrency testing with loom, shuttle, Miri and ThreadSanitizer

Why concurrent tests pass while code is wrong, how loom explores every schedule, how PCT and shuttle sample schedules with guarantees, how Miri and TSan catch races, and how to debug a real ordering bug.

Concurrency and memory · Advanced · 8 lessons · about 118 minutes · https://devdump.katkode.com/courses/concurrency-testing

Why it matters: loom and TSan find ordering and locking bugs.

Prerequisites: [Memory ordering (acquire/release, seq_cst) and the C++/Rust model](https://devdump.katkode.com/courses/memory-ordering.md), [Mutexes, spinlocks and futexes: how locks really wait](https://devdump.katkode.com/courses/mutex-spinlock-futex.md)

## What you will learn

- Explain why stress tests miss interleaving and weak-memory bugs, and compute interleaving counts for small tests
- Describe how loom replays a test under controlled schedules, with reduction and a preemption bound
- Predict which store-buffering and UnsafeCell outcomes loom explores, and name loom's known model gaps
- Trace ThreadSanitizer's vector clock check on a small example and explain why it reports races that did not fail
- Choose between loom and TSan for a component and configure each with the right flags
- Compute PCT's per-run bound for a bug of depth d and choose between loom, shuttle PCT and shuttle random
- Explain why fences and hand-written sync give TSan false positives, and fix them with Release stores or annotations
- Find, replay and fix an ordering bug with loom checkpoints, Miri seeds and TSan, and wire all of them into CI

## Lesson 1: Why a concurrent test can pass a million times and still be wrong

From the memory ordering course you know that atomics come with orderings like `Acquire` and `Release`, and from the locking course you know how a mutex turns a critical section into one indivisible step. This course is about the other half of the job: **proving to yourself that the code is actually right**, using two main tools. *loom* is a Rust library that runs a test under every relevant thread schedule. *ThreadSanitizer* (TSan) is a compiler plus runtime that watches a real run and reports data races. Later lessons add the middle ground between them (shuttle's randomized schedulers and the Miri interpreter) and end with a full debugging session.

Start with a bug that every atomic beginner writes. Two threads each read a shared counter, then write back the value plus one. Every single access is atomic, so there is no data race in the language sense. Yet the read and the write are two separate steps, and another thread can sneak in between them.

```
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering::{Acquire, Release}};
use std::thread;

#[test]
fn two_increments() {
    let num = Arc::new(AtomicUsize::new(0));
    let ths: Vec<_> = (0..2).map(|_| {
        let num = num.clone();
        thread::spawn(move || {
            let curr = num.load(Acquire);   // step L: read
            num.store(curr + 1, Release);   // step S: write back
        })
    }).collect();
    for th in ths { th.join().unwrap(); }
    assert_eq!(2, num.load(Acquire));
}
```
*The README example of loom, written here against `std`, Rust's standard library. Each thread does a load (L) then a store (S).*

**Predict:** You run this test 10,000 times on your laptop. Each run, the two threads do 2 steps each, so there are 6 possible orders of the 4 steps. In how many of those 6 orders does the assertion fail, and how often do you expect to see it fail in practice?

*Answer:* Enumerating all 6 orders with a script: **4 of 6 fail**. Only the two fully serial orders (L1 S1 L2 S2 and L2 S2 L1 S1) end at 2; any order where both loads happen before both stores ends at 1. Yet in practice the test usually passes, because spawning a thread takes far longer than two atomic instructions, so the first thread usually finishes before the second even starts. Failing orders are common in the space of schedules but rare in the schedules a real machine actually picks.

**Animation: Same code, two schedules, two answers**
1. Serial schedule L1 S1 L2 S2: thread 1 reads 0 and writes 1, then thread 2 reads 1 and writes 2. The assertion holds. This is what the OS usually gives you.
2. Schedule L1 L2 S1 S2: both threads read 0 before either writes, so both write 1. One increment is lost and the assertion fails. Every single access was atomic.
3. The window that matters is the gap between L1 and S1. A failing run needs thread 2's load to land inside it. On real hardware that gap is a few instructions wide, so most runs miss it.

> **warn:** An atomic load followed by an atomic store is **not** an atomic read-modify-write. The fix here is `num.fetch_add(1, AcqRel)`, which makes L and S one indivisible step. Atomics remove data races; they do not remove race conditions in your logic.

Why not just run the test in a loop? Model it. Suppose a given run hits the bad window with probability $p$, independently each time. After $N$ runs, the chance you have seen the bug at least once is one minus ($1-p$ raised to the power $N$). Here is where that comes from: each run misses the bug with probability $1-p$, and because runs are independent, missing it in all $N$ runs means multiplying that miss chance $N$ times, giving $1-p$ raised to the power $N$. Seeing it at least once is everything else, so subtract that from one. With $p = 10^{-6}$ a script gives about 1% after 10,000 runs, 63% after a million runs, and you need about 3 million runs to reach 95%. The 63% is no accident: when $N = 1/p$, $1-p$ raised to the power $N$ is close to $1/e$, about 0.37.

$$
\Pr[\text{bug seen in } N \text{ runs}] = 1-(1-p)^N
$$
*A simplified model: real runs are not independent, and p depends on the machine, the load and the compiler, which is exactly why you cannot rely on it.*

**Animation: How many stress runs until the bug shows up?**
1. With p = 1e-6, 10,000 runs see the bug only about 1% of the time. A green CI run tells you almost nothing.
2. Make the bug ten times rarer (p = 1e-7) and the curve slides a decade to the right. A tiny change in timing, like a faster CPU, can do this.
3. Rarer still (p = 1e-8) and even 100 million runs only reach about 63%. Worse, some bugs have p = 0 on your hardware: a weak-ordering bug that needs Arm reordering never appears on x86, however many runs.

The loom documentation spells out the last point: when orderings weaker than `SeqCst` are involved, a bug may only occur on hardware with particular memory characteristics, so **no** amount of iteration on other hardware will show it. That is the motivation for the two main tools in this course:

- **loom** stops relying on luck. It takes control of the scheduler and the memory model and systematically walks through the possible executions of a small test.
- **ThreadSanitizer** stops relying on the bug *crashing*. It watches one ordinary run and flags any two conflicting accesses that are not ordered by synchronization, even if this run happened to produce the right answer.

> **key:** A concurrent test that passes tells you only that the schedules your machine happened to pick were fine. To learn anything about the others you must either enumerate schedules (loom) or check the ordering rules on the schedule you got (TSan).

**Quiz:** Your lock-free queue test passed 50,000 times on an x86 laptop. A teammate says it is now safe to ship to Arm servers. What is the strongest objection?
A. 50,000 runs is too few; 5 million runs would be enough
B. x86 hardware keeps more orderings than Arm, so a missing Release or Acquire may simply be invisible there and still break on Arm
C. The test should have been run in debug mode instead of release mode
D. Lock-free code cannot be tested at all, only proven

*Answer:* B. x86 hardware keeps more orderings than Arm, so a missing Release or Acquire may simply be invisible there and still break on Arm. Running more often only samples more schedules of the same hardware memory model. Weak-ordering bugs that x86's stronger hardware ordering hides have probability zero there, so no count of x86 runs covers them. A tool that models the language memory model, like loom, can explore those executions.

**Quiz:** In the two-thread load-then-store counter, which change makes every schedule end at 2?
A. Use `SeqCst` for both the load and the store
B. Add a `thread::sleep` between the load and the store
C. Replace the load and store with a single `fetch_add(1, AcqRel)`
D. Spawn the second thread only after the first has been spawned

*Answer:* C. Replace the load and store with a single `fetch_add(1, AcqRel)`. The bug is that read and write are two steps. Stronger orderings still let another thread run between them, and sleeping only makes that more likely. `fetch_add` is one atomic read-modify-write, so no thread can observe or write between the read and the write.

## Lesson 2: How loom takes over the scheduler and walks every schedule

loom's documentation describes the idea in one line: it runs a test many times, permuting the possible concurrent executions according to the C11 memory model (the rules for atomics that C11 and C++11 standardized, the same model Rust atomics follow and the one from the memory ordering course), and uses state reduction to avoid combinatorial explosion. To do that, loom must see every operation that can be affected by another thread. So you swap `std` types for loom's copies: `loom::sync::atomic::*`, `loom::sync::{Arc, Mutex, RwLock, Condvar}`, `loom::thread::spawn` and `loom::cell::UnsafeCell`. `UnsafeCell` is Rust's raw building block for plain, non-atomic data that is mutated through a shared reference (a `Mutex` keeps its data in one); loom's copy lets it watch those plain accesses too.

The usual pattern is a crate-private `sync` module that re-exports loom types when compiled with `--cfg loom` and `std` types otherwise. `--cfg loom` is a compiler flag that switches on every item marked `#[cfg(loom)]` and switches off the `#[cfg(not(loom))]` ones, and `RUSTFLAGS` is the environment variable cargo uses to pass such flags to the compiler. Your library code imports from that module and never knows which one it got. Loom tests are run separately with `RUSTFLAGS="--cfg loom"`, and in `--release` because loom runs the closure a very large number of times.

```
// src/sync.rs: one switch point for the whole crate
#[cfg(loom)]
pub(crate) use loom::sync::{Arc, Mutex, atomic::AtomicUsize};
#[cfg(loom)]
pub(crate) use loom::thread;

#[cfg(not(loom))]
pub(crate) use std::sync::{Arc, Mutex, atomic::AtomicUsize};
#[cfg(not(loom))]
pub(crate) use std::thread;

// Cargo.toml (from the loom README)
// [target.'cfg(loom)'.dependencies]
// loom = "0.7"

// tests/loom_counter.rs
#[cfg(loom)]
#[test]
fn counter_is_exact() {
    loom::model(|| {
        // build the shared state, spawn loom threads, assert
    });
}
// run: RUSTFLAGS="--cfg loom" cargo test --test loom_counter --release
```
*The cfg(loom) pattern from the loom docs. Only operations on loom types are visible to loom; a std Arc or Mutex hidden inside still works but is not explored.*

Inside `loom::model(closure)` every loom operation (a load, a store, a lock, a spawn) is a **scheduling point**: loom's own scheduler, not the OS, decides which thread runs next. Loom runs the closure from start to finish, records the choices it made, then reruns it with the last undecided choice flipped, depth first, until every alternative has been tried. Because everything is replayed deterministically, a failing schedule can be saved and replayed exactly.

**Animation: loom replaying the counter test under different schedules**
1. Execution 1. loom runs thread 1 to completion first: L1 reads 0, S1 writes 1, then thread 2 reads 1 and writes 2. The assertion passes.
2. Execution 2. loom backtracks to the latest choice it has not tried and switches threads right after L1. Now L2 also reads 0.
3. Both stores write 1. The assertion on line 12 panics, and loom reports the test as failed together with the schedule that produced it.
4. Simplified: this treats each load as reading the latest store. Real loom also lets a load read an older store that nothing orders before it, so on this test it fails already on execution 1, with thread 2 reading 0 after thread 1 finished. Spawn and join are scheduling points too. The 6 orders of the 4 steps give 2, 1, 1, 1, 1, 2.

**Animation: All 6 orders of L1, S1, L2, S2 (script-enumerated)**
1. Each column is one schedule: 1212 means thread 1, then 2, then 1, then 2, so L1 L2 S1 S2. Each thread keeps its own order. A stress test samples these with a heavily skewed distribution; loom visits them all.
2. Only the two serial orders give 2. These are exactly the schedules with zero preemptions, which is what an idle machine mostly produces.
3. Orders 1212 and 2112 differ only in the order of the two loads, which do not conflict, so loom's reduction can treat them as one; likewise 1221 and 2121. The order of the two stores still matters, since two stores conflict.

How many schedules are there in general? If thread $i$ performs $k_i$ visible operations, the number of interleavings that respect each thread's program order is the multinomial coefficient below. Where it comes from: lay all $K = k_1 + \cdots + k_n$ operations in a row, which can be ordered in $K!$ ways. But only one of the $k_i!$ orders of thread $i$'s own steps keeps its program order, so divide by each $k_i!$. For two threads with 2 steps, $4! = 24$, and dividing by $2! \times 2! = 4$ gives 6 orders. The name comes from the multinomial theorem, where the same count appears as a coefficient. A script gives 6 for two threads with 2 steps, 20 for two threads with 3 steps, 1,680 for three threads with 3 steps, and about 5.55 trillion for three threads with 10 steps each.

$$
\#\text{interleavings} = \frac{(k_1+k_2+\cdots+k_n)!}{k_1!\,k_2!\cdots k_n!}
$$
*The total number of steps, factorial, divided by the factorial of each thread's step count. Counts only orderings of visible operations; real tests multiply this by data-dependent branches.*

**Animation: Interleavings explode with threads and steps**
1. Bar height is log10 of the interleaving count: 6, 20, 1,680, 184,756, about 11.7 billion and about 5.55 trillion. Each extra thread multiplies the count, which is why loom tests stay tiny.

loom fights this explosion with **state reduction** taken from the CDSChecker paper by Norris and Demsky. CDSChecker is a *model checker* for C11 and C++11 atomics: a tool that systematically explores every possible execution of a program instead of sampling some. It builds on dynamic partial order reduction (DPOR). The name says what it does: only the relative order of conflicting operations can change the result, so an execution is really a *partial* order, and two schedules that agree on it are one; *dynamic* because it finds the conflicts while running the program rather than from the source. DPOR only explores a second order for two operations when they *conflict*: two stores to the same location conflict, two loads do not. The loom docs give the plain example: if two threads read the same atomic, loom does not try the other order, because it cannot change the execution.

**Animation: DPOR on the counter: where the reversal points come from**
1. Execution 1 runs thread 1 first: L1 S1 L2 S2, num = 2. When L2 is about to run, DPOR sees that S1 (a store) conflicts with L2 and nothing orders them, so it marks the state before S1 to also try T2.
2. That mark is a reversal point. Execution 2 starts from 'after L1', runs L2 first and finds the bug: L1 L2 S1 S2 ends at 1. Here L1 conflicts with S2, so the start state gets T2 too; S1 against S2 marks 'L1 L2'.
3. Execution 3 reverses the two stores: L1 L2 S2 S1, also 1. Two stores conflict, so both orders must be tried.
4. Execution 4 takes T2 from the start. A sleep set (steps already explored from an equivalent state) keeps L1 asleep after L2, since the two loads commute. L2 S2 L1 S1 ends at 2. Total: 4 executions, not 6 (script-computed).
5. Simplified: this is textbook DPOR with sleep sets. With loom 0.7.3, the full search of this test without its final assertion takes 90 executions, because spawn, join, the Arc reference counts and the older values a load may read are loom choices too. With the assertion, loom fails on its first execution (see the next lesson).

> **warn:** loom only sees what goes through loom types. A `std::sync::Mutex` or a third-party lock inside your code still runs, but loom cannot schedule around it, so executions that are possible in reality are silently not modeled. Libraries you depend on need loom support too for full coverage.

> **key:** Every source of non-determinism must come from loom: no real time, randomness or I/O inside `loom::model`. Determinism is what lets loom replay a schedule and flip one choice at a time.

**Quiz:** In a loom test, thread A does `x.load(Acquire)` and thread B does `x.load(Acquire)` on the same atomic, with nothing else in between. How many orders of these two loads must loom explore?
A. One: two loads of the same location do not conflict, so both orders behave the same
B. Two: A then B, and B then A
C. Zero: loads are never scheduling points
D. It depends on LOOM_MAX_PREEMPTIONS

*Answer:* A. One: two loads of the same location do not conflict, so both orders behave the same. Reordering two reads of the same location cannot change what either one returns, so the second order is equivalent and loom skips it. A load and a store, or two stores, do conflict and both orders are explored.

**Quiz:** Your crate uses `parking_lot::Mutex` (a popular third-party lock crate) internally, and your loom test only swaps the atomics for loom types. What happens?
A. loom refuses to compile the test
B. loom explores the mutex too, because it intercepts all OS locking
C. The test runs, but loom cannot interleave around the lock, so some real schedules are never checked
D. The test always deadlocks

*Answer:* C. The test runs, but loom cannot interleave around the lock, so some real schedules are never checked. The loom docs say interception is not automatic: concurrent operations hidden from loom still execute, but loom cannot reason about how they interact with other operations, so certain real executions are not modeled. Route the lock through your cfg(loom) sync module.

## Lesson 3: Preemption bounds, weak memory and what loom cannot see

Exhaustive search is loom's default, and for anything beyond a few operations it can run for hours. The loom docs offer a pragmatic cut: a **preemption bound**. A *preemption* is a switch where the running thread could have continued but loom forcibly stops it and runs another. With a bound of $n$, loom checks every execution that contains at most $n$ preemptions. Switches that happen because a thread blocked or finished are free.

```
LOOM_MAX_PREEMPTIONS=3 RUSTFLAGS="--cfg loom" cargo test --test loom_my_struct --release

// or in code
let mut b = loom::model::Builder::new();
b.preemption_bound = Some(3);
b.check(|| { /* test body */ });
```
*Both forms come from the loom docs and source. The docs say a bound of 2 or 3 is enough to catch most bugs in practice.*

**Predict:** For the two-thread counter (2 steps each), how many of the 6 orders survive a preemption bound of 0, and does that bound catch the lost update?

*Answer:* With bound 0 a thread can only lose the CPU by finishing, so only the 2 serial orders remain, and if every load sees the latest store both end at 2. **In that interleaving model, bound 0 misses the bug** (real loom still catches this one at bound 0, because a load may also read an older store, the weak-memory side covered later in this lesson); bound 1 allows a single forced switch, for example right after L1, which gives L1 L2 S2 S1: a failing order. A script confirms the failing orders need 1 or 2 preemptions, so any bound of at least 1 catches it.

**Animation: Schedules checked under a preemption bound (3 threads x 3 steps)**
1. Simplified model, counted by script: 3 threads, 3 visible steps each, 1,680 interleavings in total. Bound 0 leaves just the 6 serial orders.
2. Each extra preemption admits many more schedules: 42 with bound 1, 192 with bound 2, 552 with bound 3.
3. Bound 3 covers about a third of the space (552 of 1,680); the full space needs bound 6. The bet behind bounding is that most real bugs need only a few badly timed switches.

Other knobs live on the same `Builder` (the `loom::model::Builder` configuration object in the code above) and environment variables: `LOOM_MAX_BRANCHES` caps thread switches per execution (default 1,000 in the source), `LOOM_MAX_PERMUTATIONS` and `LOOM_MAX_DURATION` cap total work, and loom models at most `MAX_THREADS` threads, which is 5 in the current source, counting the main thread. A larger test needs a different strategy, which is the next lesson.

Schedules are only half of it. Under the C11 memory model a load may return an **older** store, not just the latest one. Following CDSChecker, loom computes a *may-read-from* set for each load: stores to that location that are not hidden by a later store already ordered before the load by happens-before. Each choice from that set becomes another branch to explore. This is how loom finds bugs that no interleaving of instructions can produce.

```
use loom::sync::atomic::AtomicUsize;
use loom::sync::Arc;
use loom::thread;
use std::sync::atomic::Ordering::Relaxed;

loom::model(|| {
    let x = Arc::new(AtomicUsize::new(0));
    let y = Arc::new(AtomicUsize::new(0));
    let th = { let (x, y) = (x.clone(), y.clone());
        thread::spawn(move || { x.store(1, Relaxed); y.load(Relaxed) }) };
    y.store(1, Relaxed);
    let b = x.load(Relaxed);
    let a = th.join().unwrap();
    // loom's own litmus test asserts that (a, b) == (0, 0) is observed
});
```
*The store-buffering litmus test from loom's test suite (lightly condensed). A litmus test is a tiny program, a few accesses per thread, whose possible outcomes show what a memory model allows. Each thread stores 1 to one variable and then loads the other.*

**Animation: Store buffering: outcomes (a, b) by model**
1. All 6 interleavings of the 4 operations, run as a sequentially consistent machine (script): (1,1) four times, (0,1) once, (1,0) once. (0,0) is impossible, since some store must come first.
2. With Relaxed, neither load is ordered after the other thread's store, so each may read the initial 0. loom explores that and its test asserts (0,0) is observed. The new bar only marks that (0,0) is reachable; it is not an interleaving count.

loom also checks plain memory. Wrap non-atomic shared data in `loom::cell::UnsafeCell` and access it through `with` and `with_mut`. loom tracks causality for each access and panics with *Causality violation: Concurrent read and write accesses* when a read and a write are not ordered by happens-before. This is the loom version of a data race check, and it is exactly how a missing Release/Acquire pair on a flag shows up.

```
struct Chan { data: loom::cell::UnsafeCell<usize>, guard: AtomicUsize }

impl Chan {
    fn set(&self) {
        self.data.with_mut(|v| unsafe { *v += 123 });
        self.guard.store(1, Release);
    }
    fn get(&self) {
        if self.guard.load(Acquire) == 0 { return; }  // remove this check and loom panics
        self.data.with(|v| unsafe { assert_eq!(*v, 123) });
    }
}
```
*From loom's UnsafeCell tests. With the guard check, reading data happens only after an Acquire load that saw the Release store, so the accesses are ordered. Without it, loom reports a causality violation.*

> **warn:** Known gaps, from the loom README: `SeqCst` loads and stores are treated as `AcqRel`, which is weaker, so loom can raise **false alarms** on code that relies on SeqCst (`fence(SeqCst)` is supported). And loom does not explore **load buffering**, where a later store becomes visible to an earlier load, so it can **miss bugs**. So loom is neither fully sound nor fully complete for C11: it can flag executions C11 forbids and skip ones it allows.

> **tip:** loom's scheduler is deliberately unfair: it may never run the thread a spin loop is waiting for. Put `loom::thread::yield_now()` inside spin and retry loops so loom knows another thread must run for this one to make progress.

**Quiz:** A loom test with `LOOM_MAX_PREEMPTIONS=2` passes. What can you conclude?
A. The code is correct for every schedule
B. The code is correct on x86 but maybe not on Arm
C. No execution with at most 2 forced switches violates the test's assertions, within loom's memory-model coverage
D. Nothing, since bounded runs are random samples

*Answer:* C. No execution with at most 2 forced switches violates the test's assertions, within loom's memory-model coverage. A bounded run is still systematic, not random, but it only covers executions with at most 2 preemptions. It also inherits loom's model gaps (SeqCst as AcqRel, no load buffering), so it is strong evidence, not a proof.

**Quiz:** A loom test of a seqlock (a lock where readers retry if a writer bumped a sequence counter) that uses `store(.., SeqCst)` panics, but you are confident the algorithm is correct under C11. What is the most likely explanation?
A. loom found a real bug that hardware hides
B. The preemption bound was set too high
C. loom does not support SeqCst at all and always panics
D. loom treats SeqCst loads and stores as AcqRel, so it may explore executions that SeqCst forbids, producing a false alarm

*Answer:* D. loom treats SeqCst loads and stores as AcqRel, so it may explore executions that SeqCst forbids, producing a false alarm. The README lists this exact limitation. Check whether the failing execution relies on a reordering SeqCst would forbid; fence(SeqCst) is modeled correctly, plain SeqCst accesses are weakened.

## Lesson 4: Randomized schedulers with guarantees: PCT and shuttle

loom is exhaustive, so its cost explodes with threads and steps, and it models at most 5 threads, counting the main thread. A stress test scales to any size, but the OS picks its schedules with a heavily skewed distribution, and a failure cannot be replayed. The middle ground keeps loom's best property, **controlling the scheduler** so every run is reproducible, and gives up exhaustiveness: pick schedules at random, but with a plan that comes with a probability guarantee.

The plan comes from the PCT paper (Probabilistic Concurrency Testing, Burckhardt, Kothari, Musuvathi and Nagarakatte, ASPLOS 2010). Its key idea is the **depth** of a bug: the minimum number of ordering constraints between steps that are enough to trigger it, whatever else happens.

- Use before init (thread 2 reads a field before thread 1 sets it) needs one constraint: depth 1.
- Check-then-act (thread 2 tests a pointer, thread 1 nulls it, thread 2 uses it) needs two: depth 2.
- A lock-order deadlock (T1 locks a then b, T2 locks b then a) needs two: depth 2.

The lost update from the first lesson needs L2 before S1 and L1 before S2, so it has depth 2.

PCT, given $n$ threads, at most $k$ steps and a target depth $d$, works like this (Fig. 7 of the paper):

1. Give the threads distinct random priorities $d, d+1, \ldots, d+n-1$.
2. Pick $d-1$ random **change points** $k_1, \ldots, k_{d-1}$ among the steps $1..k$.
3. Always run the highest-priority thread that can run. Right after the execution's $k_i$-th step, drop the running thread's priority to $d-i$, below every starting priority.

That is the whole algorithm: one random permutation and $d-1$ random step numbers per run.

**Animation: PCT runs on the counter (n = 2, k = 4, d = 2), script-computed**
1. Draw: thread 1 gets priority 3, thread 2 gets 2, change point k1 = 1. Thread 1 runs first because it has the higher priority, and L1 reads 0.
2. Step 1 was the change point, so thread 1 drops to priority 1. Thread 2 is now highest: L2 also reads 0, and S2 writes 1.
3. Thread 1 finally runs S1 and writes 1 again: the lost update. The schedule is L1 L2 S2 S1, and it is fully determined by the three random draws, so it can be replayed.
4. Same priorities, change point k1 = 2: thread 1 has already finished both steps, so the drop changes nothing and the run is serial (num = 2). Change points at 3 or 4 also give serial runs.

$$
\Pr[\text{one PCT run finds a depth-}d\text{ bug}] \ \ge\ \frac{1}{n\,k^{\,d-1}}
$$
*The paper's worst-case bound for any program with at most n threads and k steps. For d = 1 it is 1/n, for d = 2 it is 1/(nk).*

Where the bound comes from, in the paper's argument: for a depth 1 bug, the thread whose step must come *last* has to have the lowest priority of all $n$ threads, which a random permutation gives with probability $1/n$. Each further constraint needs a change point to land on one particular step, and a change point picks a step uniformly out of $k$, which costs another factor of $1/k$. So every extra constraint multiplies the work by $k$, not by the number of schedules. The paper also shrinks $k$ in practice: change points are only needed before synchronization operations, so $k$ counts synchronization steps rather than instructions.

**Predict:** For the counter, n = 2, k = 4, d = 2. Compute the bound, then guess the real chance per run, and compare the number of runs needed for a 95% chance of finding the bug with the stress test from the first lesson (p = 1 in a million).

*Answer:* The bound is $1/(2 \times 4) = 1/8$. Enumerating all 8 equally likely draws (2 priority orders times 4 change points) with a script, **2 of 8 find the bug**, so the real chance is 1/4. Runs for 95%: about 11 at 1/4, 23 at the worst-case 1/8, and about 3 million for the stress test. The draws that succeed are exactly the ones that put the change point right after the first thread's load.

**Animation: Runs needed: PCT's worst-case bound against a stress test**
1. The counter: the bound 1/8 reaches 95% in 23 runs. The stress curve on the right needs about 3 million.
2. 10 threads and 100 synchronization steps, depth 2: the bound is 1/1,000, so about 3,000 runs give 95%. Still far left of the stress curve.
3. Same program, depth 3: 1/100,000 per run, about 300,000 runs. Each extra constraint costs a factor of k, which is why PCT is aimed at shallow bugs.

**shuttle** (from AWS Labs, inspired by loom) implements PCT and plain random scheduling for Rust. As with loom, you swap imports to `shuttle::sync` and `shuttle::thread` and wrap the test body:

- `check_random(f, iterations)` picks the next thread at random at every step.
- `check_pct(f, iterations, depth)` runs PCT. Its docs say it follows the implementation in Microsoft's Coyote (a concurrency testing framework for .NET), and its source shows the details: the first iteration runs oldest-task-first to measure the step count, and change points are only placed where more than one task can run.
- `check_dfs(f, None)` (or `Some(n)` to cap iterations) enumerates every interleaving for tiny tests (no partial order reduction).
- On failure shuttle prints an encoded schedule; `shuttle::replay(f, schedule)` reruns exactly that execution once.

```
use shuttle::sync::atomic::{AtomicUsize, Ordering::SeqCst};
use shuttle::sync::Arc;
use shuttle::thread;

fn counter() {
    let num = Arc::new(AtomicUsize::new(0));
    let hs: Vec<_> = (0..2).map(|_| {
        let n = num.clone();
        thread::spawn(move || {
            let c = n.load(SeqCst);
            n.store(c + 1, SeqCst);
        })
    }).collect();
    for h in hs { h.join().unwrap(); }
    assert_eq!(2, num.load(SeqCst));
}

#[test]
fn pct_finds_it() { shuttle::check_pct(counter, 1000, 2); }   // 1000 runs, depth 2

#[test]
fn replay_it() { shuttle::replay(counter, "910211efeac7e6c8d8c8c61c90049224240000"); }

// Output of pct_finds_it (shuttle 0.8.1, run here):
// test panicked in task 'main-thread'
// failing schedule:
// "
// 910211efeac7e6c8d8c8c61c90049224240000
// "
// pass that string to `shuttle::replay` to replay the failure
// assertion `left == right` failed
//   left: 2
//  right: 1
```
*Run here with shuttle 0.8.1; the current 0.9 release keeps the same check_random, check_pct, check_dfs and replay signatures. The schedule string differs on each run because the seed is random; replay_it with that string failed the same way on each of 3 reruns.*

**Animation: Share of shuttle iterations that hit the bug (10,000 each, measured)**
1. The 2-thread counter. Depth 1 never finds this depth 2 bug: with no change point, the highest-priority thread always runs to the end. Random scheduling does well on a bug this shallow and short.
2. The same counter with 10 threads: random hits a lost update in essentially every iteration (9,999 of 10,000 on a rerun), PCT depth 2 in 27% and depth 3 in 47%. loom could not run this at all, since it models at most 5 threads.
3. A bug that needs one thread to run far ahead: a reader sees the value only after all 20 of a writer's increments. Random: 0 of 10,000, since every step is a coin flip. PCT depth 1: 67%, twice its 1/n bound of 1/3 (main counts as a task).

> **warn:** shuttle's documented tradeoff: it is **not sound** (a passing shuttle test does not prove the code is correct), but it scales to much larger tests than loom. Its atomics page is explicit: "Shuttle models *all* atomic operations as if they were using SeqCst ordering." A Relaxed flag that fails to publish data is invisible to it; that is loom's job. And it has no checked `UnsafeCell`, so plain-data races are TSan's or Miri's job.

**Animation: Choosing a controlled scheduler (qualitative, from the docs)**
1. 1 means supported, 0 not. loom is the only one that checks every execution within its bounds and the only one that models weaker orderings.
2. shuttle wins on size: many threads, long tests. All three are deterministic, so a failure can always be replayed.
3. Only PCT carries the per-run guarantee. Random has no such bound, and as the far-ahead bug showed, it can miss a shallow bug that PCT finds in two runs out of three.

> **key:** Use loom for small primitives whose orderings are subtle, and shuttle's PCT (with random as a cheap second opinion) for larger concurrent components built on locks, channels and SeqCst atomics. Set the PCT depth at least as high as the bugs you hunt: depth 1 can never find a depth 2 bug.

**Quiz:** A two-lock deadlock needs T1 to take lock a before T2, and T2 to take lock b before T1. Your test has 4 threads and about 50 synchronization steps. What per-run chance does PCT guarantee at depth 2?
A. 1/4
B. 1/200
C. 1/2,500
D. 1/50

*Answer:* B. 1/200. The deadlock has depth 2, so the bound is 1/(n k^(d-1)) = 1/(4 x 50) = 1/200. About 600 runs give a 95% chance, even in the worst case.

**Quiz:** A shuttle test of a lock-free stack built only on Relaxed and Acquire/Release atomics passes 100,000 PCT iterations. What does that tell you about its orderings?
A. Nothing: shuttle runs every atomic as SeqCst, so bugs that need a weaker ordering cannot appear
B. They are correct, since PCT's bound makes 100,000 runs conclusive
C. They are correct on x86 but not on Arm
D. Only that Relaxed loads were explored, not Acquire loads

*Answer:* A. Nothing: shuttle runs every atomic as SeqCst, so bugs that need a weaker ordering cannot appear. shuttle's docs say it models all atomic operations as SeqCst. A missing Release or Acquire needs a weak-memory outcome to fail, and shuttle never produces one. Check the orderings with loom on a small model, and use shuttle for schedule bugs in the bigger picture.

## Lesson 5: ThreadSanitizer: catching races with vector clocks at runtime

ThreadSanitizer takes the opposite approach to loom. It does not choose schedules; it watches **one real run** of your whole program and reports the *data races* it can see in it. A data race, as the TSan manual defines it, is two threads accessing the same variable concurrently with at least one write. C++11 makes data races undefined behavior, and so does Rust for its unsafe code.

TSan has two parts: a compiler pass and a runtime library. The compiler pass prepends every memory access that might race with a call such as `__tsan_read4(addr)` or `__tsan_write4(addr)` (the 4 is the access size in bytes), skipping accesses it can prove are race-free (like reads of constant globals or locals that never escape). Atomic operations go through `__tsan_atomic` callbacks, and the runtime intercepts the POSIX threads (pthread) calls `pthread_mutex_lock`, `pthread_create` and friends, so it sees every synchronization event.

```
// What you write
void set_flag(int *p) { *p = 1; }

// Roughly what -fsanitize=thread compiles it to (simplified)
void set_flag(int *p) {
    __tsan_func_entry(caller_pc);
    __tsan_write4(p);        // check and record this 4-byte write
    *p = 1;
    __tsan_func_exit();
}
// atomics go through __tsan_atomic* callbacks instead,
// and pthread_mutex_lock etc. are intercepted in the runtime
```
*Based on the TSan algorithm page. You never write these calls; the compiler inserts them.*

"Concurrently" does not mean "at the same instant". TSan uses the **happens-before** relation you met in the memory ordering course: A happens before B if they are in one thread in program order, if A is a release-type event (unlock, Release store, thread create) and B the matching acquire-type event that takes it (the next lock, an Acquire load that reads that store, join), or through any chain of these steps. Two conflicting accesses race if **neither happens before the other**, no matter how far apart in time they actually ran.

To decide happens-before quickly, the runtime keeps a **vector clock** per thread: one counter per thread, recording how far this thread knows each other thread has progressed. Each sync object (a mutex, an atomic) keeps a vector clock too. On a release, the object's clock takes the thread's clock; on an acquire, the thread's clock becomes the element-wise maximum of both. Write $VC_t$ for thread $t$'s vector clock and $VC_t[u]$ for its entry for thread $u$. An earlier access by thread $u$ at time $c$ happens before the current access by thread $t$ exactly when $c \le VC_t[u]$. The reason: $t$'s entry for $u$ only grows when $t$ acquires a clock that, directly or through other threads, came from a release $u$ made at or after that access, so if $t$ already knows $u$ reached time $c$, a chain of program order and release then acquire links leads from that access to $t$.

**Animation: Vector clocks with a mutex (simplified model, computed by script)**
1. Start. Each thread's own entry is 1 and it knows nothing about the other: T0 = [1,0], T1 = [0,1]. Columns are the entries for T0 and T1.
2. T0 (holding m) writes x. TSan records who wrote and when: T0 at time 1. Then T0's own counter ticks to 2.
3. T0 unlocks m, a release: the mutex copies T0's clock, m = [2,0]. T0 ticks to 3.
4. T1 locks m, an acquire: T1 = max([0,1],[2,0]) = [2,1]. T1 now knows about everything T0 did up to time 2.
5. T1 writes x. Check the old access T0@1: is 1 <= T1[T0] = 2? Yes, so it happens before. No race, and T1@1 is recorded.
6. Remove the lock and unlock and replay: T1 still has [0,1] when it writes x. Is 1 <= T1[T0] = 0? No, so the two writes are unordered and TSan reports a data race, even if T1 ran a full second later.

Where are those `T0@1` records kept? In **shadow memory**: a region whose address is computed from the application address by a fixed formula, where each 8-byte word of your memory has its own shadow cell, so finding it needs no lookup table. In the current source of LLVM (the compiler project Clang is built on) a shadow cell holds 4 values of 32 bits each. Each value packs an 8-bit mask of which bytes were touched, an 8-bit thread slot, a 14-bit epoch (that thread's own clock value at the access, the $c$ in the rule above), and read and atomic flags. 4 values of 4 bytes per 8 bytes of memory makes shadow 2 times the size of the memory it covers.

**Animation: One shadow cell per 8 bytes of application memory**
1. Two 4-byte ints x and y share one 8-byte word, so they share one shadow cell with 4 slots for recent accesses.
2. T1 writes x: one slot records a write of bytes 0 to 3 by T1. T2 then writes y (bytes 4 to 7). The byte masks do not overlap, so this is no race.
3. T2 reads x. Masks overlap with the T1 write, one is a write, different threads: TSan checks happens-before. If unordered, it reports the race.
4. Only 4 slots: once they fill, a new access replaces an old one. An access evicted before its racing partner arrives is forgotten, one reason TSan can miss races.

```
$ clang -fsanitize=thread -g -O1 tiny_race.c && ./a.out
WARNING: ThreadSanitizer: data race (pid=19219)
  Write of size 4 at 0x7fcf47b21bc0 by thread T1:
    #0 Thread1 tiny_race.c:4 (exe+0x00000000a360)
  Previous write of size 4 at 0x7fcf47b21bc0 by main thread:
    #0 main tiny_race.c:10 (exe+0x00000000a3b4)
  Thread T1 (running) created at:
    #0 pthread_create tsan_interceptors.cc:705 (exe+0x00000000c790)
    #1 main tiny_race.c:9 (exe+0x00000000a3a4)
```
*The race report from the Clang docs: the current access, the previous conflicting access, and where the threads were created. Build with -g to get file and line.*

> **key:** TSan reports races that **did not cause a failure** in this run. It needs only that both conflicting accesses execute and that nothing orders them by happens-before. That is its big advantage over stress testing.

> **warn:** TSan only sees code paths that actually run (the manual: it cannot find races in code paths that are not executed). And if, in this particular run, the two threads happened to pass through some unrelated lock in between, that lock creates a happens-before edge and hides the race. Coverage and varied workloads still matter. Current Clang docs also describe an opt-in *adaptive delay* mode (`enable_adaptive_delay=1`) that perturbs the schedule at sync points to expose such races.

Why happens-before, and not the older **lockset** idea? The Eraser algorithm, as the Valgrind DRD manual summarizes it, checks that all shared memory accesses follow a consistent locking strategy: track the set of locks held at every access to a variable, intersect them, and report when the intersection becomes empty. That catches a race even when this run happened to order the accesses, but it flags every correct program that synchronizes without locks (a flag, a condition variable, a lock-free queue). The DRD manual notes that happens-before detectors do not report any false positives, at the cost of being sensitive to scheduling. The 2009 ThreadSanitizer paper had both modes and shows the tradeoff: in a flag-under-lock example its hybrid mode always reports, while its pure happens-before mode reports only if the timing exposes the race. Today's TSan (version 2 onward) is described purely in terms of happens-before, which is exactly why incidental ordering can hide a race, as the callout above says.

**Quiz:** Thread A writes a global at t = 0 ms. Thread B reads it at t = 500 ms. Nothing synchronizes them, and B reads the correct value. What does TSan report?
A. A data race, because neither access happens before the other
B. Nothing, because the accesses were 500 ms apart and never overlapped
C. A data race only if halt_on_error is set
D. Nothing, because the read returned the correct value

*Answer:* A. A data race, because neither access happens before the other. TSan checks the happens-before relation, not wall-clock overlap. With no release and acquire linking A to B, A's write is not visible in B's vector clock, so the pair is reported.

**Quiz:** Two threads each increment a different field of one struct, `a` at offset 0 and `b` at offset 4, with no locks. Does TSan report a race?
A. Yes, they share an 8-byte shadow cell
B. Yes, any unsynchronized access to the same struct is a race
C. No, their byte masks do not overlap, so they are different memory locations
D. Only if the struct is heap-allocated

*Answer:* C. No, their byte masks do not overlap, so they are different memory locations. A data race needs the same memory location. TSan records which bytes each access touched and only compares accesses whose byte ranges overlap. (They may still suffer false sharing, a performance issue, not a correctness one.)

**Quiz:** A program publishes data by setting a plain `int ready` flag under a mutex, while the payload itself is written outside any lock. One test run happens to take the mutex on both sides in the right order. Which detector reports the payload accesses?
A. Only a lockset (Eraser-style) detector: the payload was never consistently protected by one lock
B. Only TSan: happens-before sees every unprotected access
C. Both, always
D. Neither: the mutex makes the program correct

*Answer:* A. Only a lockset (Eraser-style) detector: the payload was never consistently protected by one lock. A lockset detector sees payload accesses with an empty common lock set and reports, whatever the timing; if the reader touches the payload only after seeing the flag set, that is a false positive. TSan sees the unlock then lock chain in this run, which orders the accesses, so it stays silent: right here, but it would be equally silent on a buggy variant whose timing happened to order them.

## Lesson 6: When the code defeats the detector: Miri, fences and annotations

TSan learns about synchronization from instrumented atomics and intercepted pthread calls, so it must see **all** of it. This lesson covers the cases where it cannot, and how to fix each one, plus one more tool. Start with the tool. **Miri** is an interpreter for Rust's MIR (mid-level intermediate representation, the form the compiler lowers Rust to before generating machine code). Run your tests with `cargo +nightly miri test` and Miri executes them step by step, checking each operation for undefined behavior, including data races and, as its README puts it, emulation of *some* weak memory effects: atomic reads can return outdated values.

Miri needs no code changes: `std` types work as they are. Its concurrency comes from a random number generator. With the default `-Zmiri-preemption-rate` of 0.01, the running thread is preempted at the end of a basic block (a straight-line run of code with one entry and one exit) 1% of the time; the same RNG decides `compare_exchange_weak` failures and which older store a weak load returns. `-Zmiri-seed=N` fixes the seed, and `-Zmiri-many-seeds=0..16` runs each seed in the range as a separate interpreter instance (the default range is 0..64, which the README warns can be slow). The README is honest about coverage: different seeds will still by far not explore all possible executions, and weak memory emulation is not complete.

```
// The one-shot channel used for the rest of the course (core lines)
struct OneShot { data: UnsafeCell<u64>, ready: AtomicBool }

fn send(&self, v: u64) {
    self.data.with_mut(|p| unsafe { *p = v });
    self.ready.store(true, Relaxed);      // BUG: should be Release
}
fn try_recv(&self) -> Option<u64> {
    if !self.ready.load(Acquire) { return None; }
    Some(self.data.with(|p| unsafe { *p }))
}

// Test A (once): spawn a sender, call try_recv a single time
// Test B (spin): spawn a sender, loop { try_recv; yield_now } until Some

$ MIRIFLAGS="-Zmiri-seed=0" cargo +nightly miri test --test spin
error: Undefined Behavior: Data race detected between (1) non-atomic write on
  thread `unnamed-2` and (2) non-atomic read on thread `send_then_spin_recv`
  --> src/lib.rs:36:42
36 |         Some(self.data.with(|p| unsafe { *p }))
   |                                          ^^ (2) just happened here
help: and (1) occurred earlier here
  --> src/lib.rs:27:41
27 |         self.data.with_mut(|p| unsafe { *p = v });
```
*Run here with the nightly Miri. The Relaxed store releases nothing, so the data write and the read are unordered. The full file, including the small std wrapper that provides with and with_mut, is in the lab lesson.*

**Predict:** Same bug, two test shapes. Test A calls try_recv once right after spawning the sender; test B spins until the value arrives. Out of 32 Miri seeds for A and 16 for B, how many report the data race?

*Answer:* Run here, one seed at a time: **test A, 0 of 32; test B, 16 of 16.** In test A the main thread almost always loads `ready` before the sender has run (preemption is only 1% per basic block), sees false and never reads `data`, so there is no second access to race with. Test B always reaches the read after the write, and Miri's check needs only that both accesses happen without ordering. A detector can only judge accesses your test makes happen.

**Animation: Miri seeds that report the race (run here)**
1. The one-shot test almost never reaches the racing read, so all 32 seeds pass. Seeds sample schedules; they cannot create an access the test does not perform.
2. The spinning test reaches the read on every seed and every seed reports the race: same code, different test shape.
3. With a Release store the write happens before the read, and no seed reports anything for either test.

So Miri complements loom rather than replacing it. Miri runs ordinary code and also checks the rest of unsafe Rust (out-of-bounds, use-after-free, uninitialized reads, aliasing rules), but each seed is one sampled execution. loom requires loom types and small tests, but enumerates executions within its bounds. The Miri README itself says that to be really sure about complicated atomic code you should use specialized tools such as loom.

Now TSan's blind spots. A **fence** (`atomic_thread_fence` in C++, `std::sync::atomic::fence` in Rust) orders memory accesses without being tied to any one variable; the memory ordering course covers how a Release fence before a Relaxed store publishes data just like a Release store. TSan does not model that. GCC warns about unsupported TSan features unless you pass `-Wno-tsan`, and its documentation for that flag says ThreadSanitizer does not support `std::atomic_thread_fence` and can report false positives. The Rust unstable book says the same for `fence` and for synchronization done in inline assembly. TSan builds its happens-before edges from a release and an acquire on the *same object*; a standalone fence has no object to attach the clock to.

```
int data = 0;                    // plain payload
std::atomic<bool> ready{false};

void producer() {
    data = 42;                                              // line 9
    std::atomic_thread_fence(std::memory_order_release);   // correct C++...
    ready.store(true, std::memory_order_relaxed);
}
void consumer() {
    while (!ready.load(std::memory_order_acquire)) std::this_thread::yield();
    std::printf("data = %d\n", data);                       // line 20
}

$ clang++ -std=c++17 -fsanitize=thread -g -O1 -DUSE_FENCE fence.cc && ./a.out
WARNING: ThreadSanitizer: data race (pid=29192)
  Read of size 4 at 0x00010060c000 by thread T1:
    #0 consumer() fence.cc:20
  Previous write of size 4 at 0x00010060c000 by thread T2:
    #0 producer() fence.cc:9
SUMMARY: ThreadSanitizer: data race fence.cc:20 in consumer()
data = 42
```
*Built with Clang on arm64: a report on every one of 3 runs, for a program that is correct under the C++ model. Replacing the fence and Relaxed store with one Release store: no report on 3 of 3 runs.*

**Animation: Why TSan misses the fence (simplified model, computed by script)**
1. Same rules as the vector-clock figure in the TSan lesson; columns are the producer and consumer entries. The producer writes data: TSan records P@1 and the producer ticks to 2.
2. Release fence, then a Relaxed store of ready. The fence has no object to carry a clock and the Relaxed store releases nothing, so ready's clock stays [0,0]. This is where the real ordering is lost.
3. The consumer's Acquire load sees true and joins ready's clock: max([0,1],[0,0]) = [0,1]. Reading data checks 1 <= C[P] = 0, which fails: a report on correct code.
4. Rewrite as a Release store: ready's clock takes the producer's [2,0] (the producer ticks to 3). The Acquire load gives [2,1], 1 <= 2 holds, no report. For one flag, the Release store gives the data the same guarantee.

The other blind spot is synchronization TSan cannot see at all: a lock built directly on futex system calls or inline assembly, or a lock inside a library that was not compiled with `-fsanitize=thread`. Rewriting is not always possible, so TSan lets you *describe* the synchronization. From `sanitizer/tsan_interface.h`: `__tsan_release(addr)` and `__tsan_acquire(addr)` create a happens-before edge from a release on an address to a later acquire on the same address. For a custom mutex there are richer annotations (`__tsan_mutex_create`, `__tsan_mutex_pre_lock` and `__tsan_mutex_post_lock`, `__tsan_mutex_pre_unlock` and `__tsan_mutex_post_unlock`), which the header says give better reports with lock sets, detect more bug types such as deadlocks and mutex misuse, and skip the atomics inside the mutex.

```
#include <sanitizer/tsan_interface.h>
int data = 0;
unsigned flag = 0;

// arm64 release store and acquire load in inline asm: invisible to TSan
static void store_release(unsigned *p, unsigned v) {
    asm volatile("stlr %w1, [%0]" :: "r"(p), "r"(v) : "memory");
}
static unsigned load_acquire(unsigned *p) {
    unsigned v;
    asm volatile("ldar %w0, [%1]" : "=r"(v) : "r"(p) : "memory");
    return v;
}

void producer() {
    data = 42;
    __tsan_release(&flag);       // a release on &flag happens here
    store_release(&flag, 1);
}
void consumer() {
    while (load_acquire(&flag) == 0) std::this_thread::yield();
    __tsan_acquire(&flag);       // the matching acquire, after the flag was seen
    std::printf("data = %d\n", data);
}

// Without the two annotations (run here):
//   SUMMARY: ThreadSanitizer: data race asmflag.cc:31 in consumer()
// With them: 3 of 3 runs print data = 42 and no report.
```
*Built with Clang on arm64. The hardware ordering was always correct; the annotations only tell TSan about it.*

> **warn:** An annotation is a promise TSan believes without checking. Put `__tsan_release` after the store, or `__tsan_acquire` before the load has seen the flag, and you can hide a real race or keep a false one. The header says it directly for mutex annotations: the annotated mutex code itself is not checked for correctness. Test the primitive itself with loom; annotate only its callers' view.

The same detector appears elsewhere. Go's `-race` flag links the ThreadSanitizer runtime (the `runtime/race` README says it is based on ThreadSanitizer); the Go docs give typical costs of 5 to 10 times more memory and 2 to 20 times more time. Run here on a goroutine and the main goroutine both incrementing a counter, `go run -race` printed `WARNING: DATA RACE` with both stacks and exited with status 66. Valgrind (a framework that runs an unmodified binary on a simulated CPU, adding checks as it translates the machine code) ships **Helgrind** and **DRD**, which take another route: they run your existing binary under Valgrind, so nothing is recompiled, and both reason with happens-before. The DRD manual says most applications run 20 to 50 times slower than a native single-threaded run (Valgrind is not run here). For exhaustive checking of C11 litmus tests with herd7 or GenMC, see the memory ordering course.

**Quiz:** TSan reports a race on a payload that your C++ code publishes with `atomic_thread_fence(memory_order_release)` followed by a Relaxed store of a flag, read with an Acquire load. You are sure the code is correct. What is the cleanest fix?
A. Replace the fence and Relaxed store with one Release store of the flag
B. Add the payload to a TSan suppressions file
C. Switch the build to -O3 so the fence is optimized out
D. Make the payload a Relaxed atomic so TSan stops tracking it

*Answer:* A. Replace the fence and Relaxed store with one Release store of the flag. TSan does not model standalone fences, so it never sees the release. A Release store on the flag gives the same guarantee for this publish and is something TSan models. Suppressing hides future real races on that location, and a Relaxed payload hides the problem from TSan without fixing anything for other tools.

**Quiz:** A teammate annotates a hand-written spin lock: they call `__tsan_acquire(&lock)` at the top of `lock()`, before the loop that waits for the lock word to become free, and `__tsan_release(&lock)` at the end of `unlock()`. What goes wrong?
A. Nothing: any acquire on the same address creates the edge
B. TSan crashes on annotations inside loops
C. The acquire runs before the previous owner's release has been observed, so the edge can be missing and races inside the critical section may still be reported
D. Every critical section is reported as a deadlock

*Answer:* C. The acquire runs before the previous owner's release has been observed, so the edge can be missing and races inside the critical section may still be reported. An acquire takes the clock that the address holds at that moment. Called before the lock word shows the previous owner's unlock, it can pick up an old clock, so the critical sections are not ordered in TSan's view. Put the acquire after the loop that observes the lock as free.

**Quiz:** `MIRIFLAGS="-Zmiri-many-seeds"` runs your concurrent test under 64 seeds with no report. What is the strongest justified conclusion?
A. The code has no data races
B. The code has no undefined behavior on any schedule
C. The code is correct on Arm
D. None of those 64 sampled executions hit undefined behavior; other schedules and weak-memory outcomes may still fail

*Answer:* D. None of those 64 sampled executions hit undefined behavior; other schedules and weak-memory outcomes may still fail. Each seed is one sampled execution. The Miri README says seeds will still by far not explore all possible executions and that weak memory emulation is incomplete. Pair it with loom for exhaustive checking of small cores.

## Lesson 7: Choosing among loom, shuttle, Miri and ThreadSanitizer in a project

loom and TSan sit at the two ends and answer different questions. loom asks "is there **any** schedule or allowed memory behavior, within these bounds, where this small test fails?" TSan asks "in **this** run of the real program, did two threads touch the same memory without ordering?" One is a model checker for a few dozen operations; the other is a race detector for a whole binary. Between them sit shuttle, which samples schedules of bigger tests with a guarantee per run, and Miri, which checks one sampled execution of ordinary Rust for undefined behavior.

**Animation: Where each tool fits in the testing pipeline**
1. Small, subtle concurrent primitives get loom tests: few threads, few operations, every schedule and allowed memory behavior within the bound.
2. Bigger components built on locks, channels and SeqCst atomics get shuttle PCT tests: many threads and steps, a per-run guarantee, no weak-memory outcomes.
3. Ordinary tests of unsafe Rust run under Miri, which checks each sampled execution for data races and other undefined behavior without code changes.
4. The whole program, with real libraries and real workloads, runs under a TSan build. It finds races in code paths no model covered.
5. All four run in CI as separate jobs. The shipped binary is a normal build: the Clang docs say the TSan runtime is not meant for production executables.

Running TSan is mostly a build flag. Compile **and** link with `-fsanitize=thread`, add `-O1` or higher for reasonable speed and `-g` for line numbers. The Clang docs list typical costs of 5 to 15 times slower and 5 to 10 times more memory; the older TSan manual says 2 to 20 times slower. TSan maps a lot of virtual address space without reserving it, so `top` can look alarming and `ulimit` may misbehave. Only 64-bit platforms are supported, and static linking of libc or libstdc++ is not.

```
# C or C++: compile and link with -fsanitize=thread; -O1+ for speed, -g for lines
clang++ -fsanitize=thread -O1 -g app.cc -o app
TSAN_OPTIONS="halt_on_error=1 history_size=4" ./app   # exit 66 on report (macOS aborts: 134)

# Rust (nightly): the std library must be rebuilt with the sanitizer too
export RUSTFLAGS=-Zsanitizer=thread RUSTDOCFLAGS=-Zsanitizer=thread
cargo +nightly test -Zbuild-std --target x86_64-unknown-linux-gnu

# suppress a known third-party race (suppressions file)
# race:third_party::Cache::refresh
TSAN_OPTIONS="suppressions=tsan.supp" ./app
```
*Commands and flags from the Clang TSan docs and the Rust unstable book. Rust TSan needs the nightly toolchain, the only one that accepts unstable -Z flags, and -Zbuild-std, which rebuilds the standard library from source so it is instrumented too.*

The runtime flags you will reach for most, all set in `TSAN_OPTIONS` (an environment variable the TSan runtime reads at startup) and documented on the Clang page:

- `halt_on_error=1` exits after the first report (default off). TSan's exit code on a report is 66 by default, unlike other sanitizers; on macOS `abort_on_error` is on by default, so it aborts instead (exit code 134).
- `history_size` (0 to 7, default 0) controls how much per-thread access history is kept for the *previous access* stack. Raise it when a report says *failed to restore the stack*.
- `suppressions=file` hides known races you cannot fix yet, for example in third-party code.
- `detect_deadlocks` (default on) reports a **lock-order-inversion (potential deadlock)** when two locks are taken in opposite orders on different paths, even if this run did not deadlock. On macOS it reported nothing in these tests; check this on Linux.
- `force_seq_cst_atomics=1` treats every atomic as SeqCst, handy for checking whether a bug comes from relaxed ordering.

> **warn:** TSan must see **all** synchronization. Code not built with the flag (a prebuilt library, inline assembly) can cause false positives or missed races. That is why Rust's std should be rebuilt with the sanitizer via `-Zbuild-std`. The Rust unstable book also says Rust TSan does not support `std::sync::atomic::fence` or synchronization done in inline assembly, and rebuilding std does not change that. The previous lesson shows the fixes.

A practical split many Rust projects use: write loom tests for the small lock-free core where orderings are subtle, and run the full test suite and a realistic workload under TSan. The two find different bugs. loom finds the rare schedule and the weak-memory outcome on a toy-sized test. TSan finds the unsynchronized access deep in real code, but only on the path and with the synchronization that this run happened to take. For deadlocks, loom panics with a deadlock error when an explored schedule leaves every thread blocked, while TSan flags inconsistent lock order without needing the deadlock to happen.

**Animation: Which tool catches which bug (1 = designed to catch it)**
1. Qualitative summary of this course (not measurements): 1 designed to catch it, 0.5 partly, 0.3 only by luck. shuttle's 1s are probabilistic. TSan and Miri report data races, not logic races between atomic steps.
2. A missing Release/Acquire guarding plain data shows up in Miri and TSan as a race on that data, if both accesses run. shuttle runs every atomic as SeqCst and has no checked UnsafeCell, so it sees neither.
3. Deadlocks: loom and shuttle detect a schedule where every thread is blocked; Miri only if this run deadlocks; TSan flags lock-order inversions without one (on Linux; it printed none in the macOS runs).
4. loom weakens SeqCst to AcqRel and can raise false alarms there; shuttle models SeqCst exactly. Nothing helps on code no test executes: coverage is still your job.

> **key:** Use loom to search **schedules and weak-memory outcomes** of a tiny test exhaustively, shuttle PCT to sample schedules of bigger lock and channel code with a per-run guarantee, Miri to check sampled executions of unsafe Rust for undefined behavior, and TSan to check **ordering** on real runs of the whole program. None proves correctness alone; together they cover far more than any number of stress runs.

> **tip:** Neighbors that own the next questions: exhaustive C11 litmus checking with herd7 and GenMC is in the memory ordering course; checking a recorded history of a concurrent object for linearizability is in lock-free-stacks-queues; testing whole distributed systems under a deterministic simulator is in deterministic-simulation-testing. The next lesson runs every tool from this course on one bug.

**Quiz:** A CI job runs your C++ service's integration tests under `-fsanitize=thread` and reports nothing for months. Which statement is justified?
A. The service is free of data races
B. TSan is misconfigured, since every large program has races
C. The service cannot deadlock
D. No data race occurred, unordered by happens-before, on the code paths and synchronization these tests exercised

*Answer:* D. No data race occurred, unordered by happens-before, on the code paths and synchronization these tests exercised. TSan is a dynamic detector: it is precise about what it saw but blind to paths that never ran and to races hidden by incidental synchronization in this run. Clean reports are evidence about the executed paths only.

**Quiz:** You maintain a lock-free single-producer single-consumer ring buffer in Rust (about 80 lines) and a large async web service that uses it. Where should each tool go?
A. TSan on the ring buffer, loom on the web service
B. loom on the ring buffer with 2 threads and a small capacity; TSan on the service's test suite
C. loom on both, with LOOM_MAX_PREEMPTIONS=0 to keep it fast
D. Neither: Rust's borrow checker already rules out data races

*Answer:* B. loom on the ring buffer with 2 threads and a small capacity; TSan on the service's test suite. loom shines on small primitives with subtle orderings, and its cost explodes with threads and steps, so keep the model tiny. The service has far too many operations for loom but runs fine under TSan. Bound 0 would only check serial schedules, and the borrow checker does not check unsafe code or atomic orderings.

**Quiz:** A TSan report shows the current stack but says *failed to restore the stack* for the previous access. What do you change?
A. Set halt_on_error=1
B. Add -O3 to the build
C. Increase history_size in TSAN_OPTIONS
D. Set report_atomic_races=0

*Answer:* C. Increase history_size in TSAN_OPTIONS. The previous access's stack comes from a per-thread history buffer. The Clang docs say to increase `history_size` (0 to 7) when you see this message.

## Lesson 8: Lab: find, replay and fix an ordering bug end to end

This lesson is one debugging session from a green test to a fixed bug, with every output taken from real runs on an Arm processor. The patient is the one-shot channel from the Miri lesson: a sender writes a `u64` into an `UnsafeCell` and sets an `AtomicBool`; the receiver checks the flag with Acquire and then reads the value. The sender sets the flag with Relaxed. A crate-private switch picks loom's `UnsafeCell` and `AtomicBool` under `--cfg loom` and a tiny `std` wrapper with the same `with` and `with_mut` methods otherwise, the pattern from the loom lesson.

```
#[cfg(loom)]
use loom::{cell::UnsafeCell, sync::atomic::AtomicBool};
#[cfg(not(loom))]
use std::sync::atomic::AtomicBool;
use std::sync::atomic::Ordering::{Acquire, Relaxed, Release};

#[cfg(not(loom))]
pub struct UnsafeCell<T>(std::cell::UnsafeCell<T>);
#[cfg(not(loom))]
impl<T> UnsafeCell<T> {
    pub fn new(v: T) -> Self { Self(std::cell::UnsafeCell::new(v)) }
    pub fn with<R>(&self, f: impl FnOnce(*const T) -> R) -> R { f(self.0.get()) }
    pub fn with_mut<R>(&self, f: impl FnOnce(*mut T) -> R) -> R { f(self.0.get()) }
}

pub struct OneShot { data: UnsafeCell<u64>, ready: AtomicBool }
unsafe impl Sync for OneShot {}

impl OneShot {
    pub fn new() -> Self { Self { data: UnsafeCell::new(0), ready: AtomicBool::new(false) } }
    pub fn send(&self, v: u64) {
        self.data.with_mut(|p| unsafe { *p = v });
        #[cfg(not(feature = "fixed"))]
        self.ready.store(true, Relaxed); // BUG: nothing orders the data write before this
        #[cfg(feature = "fixed")]
        self.ready.store(true, Release);
    }
    pub fn try_recv(&self) -> Option<u64> {
        if !self.ready.load(Acquire) { return None; }
        Some(self.data.with(|p| unsafe { *p }))
    }
}
```
*src/lib.rs as run, minus its header comment and blank lines, with a cargo feature named fixed that switches to the Release store. In the file, line 24 is the UnsafeCell::new in new(), 27 the data write, 36 the data read.*

**Step 1: the green test.** A plain test spawns a sender for 42, calls `try_recv` once, and counts any `Some` value that is not 42. Looped 20,000 times in release mode, it reported 0 wrong values. Arm hardware is allowed to make the two stores visible out of order, and the compiler may reorder them too, yet the test cannot see it: the window is tiny and each run is a fresh thread spawn. This is the first lesson's 1 - (1 - p) to the N problem in practice.

**Predict:** Now the same scenario under `loom::model`: spawn a loom thread that sends 42; on the main thread, if `try_recv` returns Some(v), assert v == 42. What does loom report, and does the failing schedule need a clever interleaving?

*Answer:* loom fails on its **third** execution with `Causality violation: Concurrent read and write accesses`. The trace of that execution shows the sender running to completion **before** the receiver even loads the flag. In time, the data write came first; in happens-before, nothing connects it to the read, because a Relaxed store releases nothing. loom checks the ordering rules, not the clock on the wall, so even this tame schedule is a bug.

```
$ RUSTFLAGS="--cfg loom" cargo test --release --test loom_oneshot
thread 'send_then_recv' panicked at .../loom-0.7.3/src/rt/location.rs:115:9:
Causality violation: Concurrent read and write accesses.

# add LOOM_LOCATION=1 to learn which cell and which accesses
$ LOOM_LOCATION=1 RUSTFLAGS="--cfg loom" cargo test --release --test loom_oneshot
Causality violation: Concurrent read and write accesses.
    created: src/lib.rs:24:41
       read: thread #0 @ src/lib.rs:36:24
      write: thread #1 @ src/lib.rs:27:19
```
*Run here with loom 0.7.3. The location report names the cell's creation, the read in try_recv on the main thread (#0) and the write in send on the spawned thread (#1).*

**Step 2: isolate the failing execution.** loom is deterministic, so one execution can be saved and rerun alone. Build with loom's `checkpoint` cargo feature and set `LOOM_CHECKPOINT_FILE`; loom writes its exploration state to that file every `LOOM_CHECKPOINT_INTERVAL` executions (20,000 by default in the source) and resumes from it when the file exists. Here the failure came at execution 3, before the first default checkpoint, and indeed no file was written. With an interval of 1 the file holds the failing execution, and a rerun with that file fails on its first execution. Then add `LOOM_LOG` for a line per operation and thread switch and `LOOM_LOCATION` for source locations; the loom docs warn that location tracking is very expensive, which is why you isolate first.

```
# Cargo.toml
# [target.'cfg(loom)'.dependencies]
# loom = { version = "0.7", features = ["checkpoint"] }

export RUSTFLAGS="--cfg loom"
# 1. record: write the state before every execution
LOOM_CHECKPOINT_INTERVAL=1 LOOM_CHECKPOINT_FILE=oneshot.json \
    cargo test --release --test loom_oneshot
# 2. replay only the failing execution, with a trace and locations
LOOM_LOG=trace LOOM_LOCATION=1 LOOM_CHECKPOINT_INTERVAL=1 \
    LOOM_CHECKPOINT_FILE=oneshot.json cargo test --release --test loom_oneshot

# trace excerpt (run here, simplified)
 ================== Iteration 1 ==================
spawn thread=Id(1)
~~~~~~~~ THREAD 1 ~~~~~~~~
Atomic::store ordering=Relaxed
thread_done: drop locals thread=Id(1)
~~~~~~~~ THREAD 0 ~~~~~~~~
Atomic::load ordering=Acquire
Causality violation: Concurrent read and write accesses.
```
*The command shape follows the loom docs' debugging section. The replay reports Iteration 1 because it resumes at the saved execution.*

**Animation: The failing execution, step by step (from the loom trace)**
1. Main (thread 0) spawns the sender, then loom switches to thread 1, which writes 42 into the cell. loom records the write with thread 1's causality clock.
2. Thread 1 stores true with Relaxed. A Relaxed store carries no release, so thread 1's clock is not attached to ready.
3. Thread 1 finishes, but nobody joins it yet. Main loads ready with Acquire and sees true. Acquiring a value that was never released gives main nothing new.
4. Main reads the cell. loom checks the read against the last write: not ordered by happens-before, so it panics with a causality violation, even though the write finished first in time.

**Step 3: fix and re-verify.** Change the flag store to Release. The Acquire load that reads true now synchronizes with it, so the data write happens before the data read. Rerun loom: it completes in 6 executions with no bound, and also in 6 with `LOOM_MAX_PREEMPTIONS=2` (the loom docs say a bound of 2 or 3 catches most bugs in practice). For a model this small, run unbounded; keep the bound for tests that would otherwise run for hours.

**Animation: Which tool caught the Relaxed flag (all run here)**
1. Share of attempts that reported the bug. The stress loop never did. loom found it on execution 3 of its search and stopped, so its bar is a yes, not a rate.
2. Miri and TSan behave alike: test A rarely performs the racing read, so 0 of 32 seeds and no TSan report; test B reports on 16 of 16 seeds and 5 of 5 TSan runs.
3. Make the payload an AtomicU64 written and read with Relaxed: loom's assertion fails (it read 0), but TSan is silent on 3 of 3 runs. TSan caught the original only because the data access was non-atomic.

```
# Miri, one seed at a time (each seed is one sampled execution)
for s in $(seq 0 15); do
    MIRIFLAGS="-Zmiri-seed=$s" cargo +nightly miri test -q --test spin
done

# TSan for Rust: nightly, and std rebuilt with the sanitizer
export RUSTFLAGS=-Zsanitizer=thread RUSTDOCFLAGS=-Zsanitizer=thread
cargo +nightly test -Zbuild-std --target "$(rustc -vV | sed -n 's/^host: //p')" --test spin
# WARNING: ThreadSanitizer: data race (pid=20698)
#   Read of size 8 at 0x00010bc012f0 by thread T1 (mutexes: write M0):
#     ... OneShot::try_recv ... spin.rs:11
#   Previous write of size 8 at 0x00010bc012f0 by thread T2:
#     ... OneShot::send ... spin.rs:9
```
*Run here. The many-seeds flag runs seeds in parallel but stops at the first failure unless you add -Zmiri-many-seeds-keep-going; the runs shown used one seed at a time to keep CPU use low. TSan's Rust frames print as mangled symbols; the lines shown are trimmed.*

**Step 4: the C++ counterpart.** TSan's daily use is mostly reading reports, so here is a broken double-checked initialization: a plain `Config *cfg` pointer is tested outside the lock, and set inside it. Which orderings a correct version needs is covered in the memory ordering course; here the point is the report.

```
Config *cfg = nullptr;          // BUG: plain pointer read outside the lock
std::mutex mu;
Config *get() {
    if (cfg == nullptr) {               // line 10: unlocked read
        std::lock_guard<std::mutex> g(mu);
        if (cfg == nullptr)
            cfg = new Config{8080};     // line 13: write under the lock
    }
    return cfg;
}

WARNING: ThreadSanitizer: data race          <- two unordered accesses, one a write
  Read of size 8 at 0x000102bd4040 by thread T2:      <- the current access
    #0 get() dcl.cc:10                       <- the unlocked check
  Previous write of size 8 ... by thread T1 (mutexes: write M0):
    #0 get() dcl.cc:13                       <- T1 held M0; T2 held nothing
  Location is global 'cfg' at 0x000102bd4040 <- which variable
  Mutex M0 (0x000102bd4000) created at:      <- identifies M0 as mu
  Thread T2 (tid=8621064, running) created by main thread at:
    #4 main dcl.cc:20
SUMMARY: ThreadSanitizer: data race dcl.cc:10 in get()
# second report in the same run: T2 reads cfg->port (heap block of size 4),
# written by T1 inside new Config{8080}
```
*Built with Clang; reports on 10 of 10 runs. In some runs the roles swap: the write at line 13 is the current access. The trailing notes are added annotations. The mutex list on the previous access is the clue: only one side took the lock.*

The fix is to make `cfg` a `std::atomic<Config*>`: load with Acquire outside the lock, store with Release inside it (or use `std::call_once`, or a function-local static, which C++11 initializes thread-safely). With the atomic version, TSan reported nothing on 10 of 10 runs.

```
# .github/workflows/concurrency.yml (sketch; jobs run in parallel)
jobs:
  loom:
    steps:
      - run: cargo test --release --test loom_oneshot
        env: { RUSTFLAGS: "--cfg loom", LOOM_MAX_PREEMPTIONS: "3" }
  shuttle:        # plain tests; check_pct and check_random inside
    steps:
      - run: cargo test --release --test shuttle_counter
  miri:
    steps:
      - run: rustup toolchain install nightly --component miri
      - run: cargo +nightly miri test
        env: { MIRIFLAGS: "-Zmiri-many-seeds=0..16" }
  tsan:
    steps:
      - run: rustup toolchain install nightly --component rust-src
      - run: cargo +nightly test -Zbuild-std --target x86_64-unknown-linux-gnu
        env: { RUSTFLAGS: "-Zsanitizer=thread", RUSTDOCFLAGS: "-Zsanitizer=thread" }
```
*Not run here: a sketch built from the commands above. It assumes the fixed code (in this lab, add --features fixed) and shuttle tests that should pass, not the broken counter. Pick the loom bound to fit the job's time budget, and keep the shipped binary a normal build.*

> **tip:** Where to go next. Rerunning a fix until you trust it, and git bisect to find the commit that broke ordering: oss-reproducing-bugs. Quarantining and triaging a flaky CI job: oss-ci-and-tests. Checking a recorded history of a concurrent queue for linearizability: lock-free-stacks-queues. Whole distributed systems under a seeded simulator: deterministic-simulation-testing.

> **key:** The debugging loop: make the bug fail deterministically (loom, shuttle replay or a Miri seed), shrink it to one recorded execution, read which two accesses lack a happens-before edge, fix the ordering, and rerun the same tools to completion. Tests must actually perform the racing accesses, or no detector can see them.

**Quiz:** Your loom test fails at execution 3, but `LOOM_CHECKPOINT_FILE=state.json` produced no file. Why?
A. The checkpoint feature writes only on success
B. The file is written every LOOM_CHECKPOINT_INTERVAL executions, 20,000 by default, so it was never reached; set the interval to 1
C. loom only checkpoints when LOOM_LOG is set
D. The test must be run in debug mode

*Answer:* B. The file is written every LOOM_CHECKPOINT_INTERVAL executions, 20,000 by default, so it was never reached; set the interval to 1. loom writes the checkpoint at every multiple of the interval. A failure at execution 3 comes before the first default write. With LOOM_CHECKPOINT_INTERVAL=1 every execution is saved, so the file holds the failing one; it also requires loom's checkpoint cargo feature.

**Quiz:** After the fix, which combination best guards the one-shot channel in CI?
A. A 20,000-iteration stress test on Arm and x86
B. TSan alone, since it caught the original bug
C. shuttle with check_pct, since it scales to more threads
D. A loom model of send and recv, plus TSan and Miri runs of a test that actually performs the read

*Answer:* D. A loom model of send and recv, plus TSan and Miri runs of a test that actually performs the read. loom checks every execution of the small model, including weak-memory outcomes that TSan misses when the payload is atomic. TSan and Miri cover the real code paths. The stress test never failed, and shuttle runs atomics as SeqCst, so it cannot see this class of bug.

## Sources

- [loom (tokio-rs) README and source](https://github.com/tokio-rs/loom)
- [loom crate documentation](https://docs.rs/loom/latest/loom/)
- [loom litmus tests (store and load buffering)](https://github.com/tokio-rs/loom/blob/master/tests/litmus.rs)
- [Norris and Demsky, CDSChecker: Checking Concurrent Data Structures Written with C/C++ Atomics (OOPSLA 2013)](http://demsky.eecs.uci.edu/publications/c11modelcheck.pdf)
- [Clang ThreadSanitizer documentation](https://clang.llvm.org/docs/ThreadSanitizer.html)
- [ThreadSanitizer C++ manual (google/sanitizers wiki)](https://github.com/google/sanitizers/wiki/ThreadSanitizerCppManual)
- [ThreadSanitizer algorithm (google/sanitizers wiki)](https://github.com/google/sanitizers/wiki/ThreadSanitizerAlgorithm)
- [LLVM TSan runtime: tsan_defs.h and tsan_shadow.h](https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/tsan/rtl/tsan_defs.h)
- [Rust unstable book: sanitizer flags](https://doc.rust-lang.org/beta/unstable-book/compiler-flags/sanitizer.html)
- [cppreference: std::memory_order](https://en.cppreference.com/w/cpp/atomic/memory_order)
- [Burckhardt, Kothari, Musuvathi and Nagarakatte, A Randomized Scheduler with Probabilistic Guarantees of Finding Bugs (ASPLOS 2010)](https://people.cs.rutgers.edu/~sn349/papers/asplos2010.pdf)
- [shuttle (awslabs) README and source](https://github.com/awslabs/shuttle)
- [shuttle crate documentation](https://docs.rs/shuttle/latest/shuttle/)
- [shuttle: warning about relaxed behaviors (atomics module)](https://docs.rs/shuttle/latest/shuttle/sync/atomic/index.html)
- [shuttle PctScheduler documentation](https://docs.rs/shuttle/latest/shuttle/scheduler/struct.PctScheduler.html)
- [loom model::Builder (checkpoint, log and location settings)](https://docs.rs/loom/latest/loom/model/struct.Builder.html)
- [Miri README (rust-lang/miri)](https://github.com/rust-lang/miri)
- [GCC warning options (-Wno-tsan)](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)
- [LLVM compiler-rt: sanitizer/tsan_interface.h](https://github.com/llvm/llvm-project/blob/main/compiler-rt/include/sanitizer/tsan_interface.h)
- [Serebryany and Iskhodzhanov, ThreadSanitizer: data race detection in practice (WBIA 2009)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/35604.pdf)
- [Go: Data Race Detector](https://go.dev/doc/articles/race_detector)
- [Go runtime/race README](https://go.dev/src/runtime/race/README)
- [Valgrind DRD manual](https://valgrind.org/docs/manual/drd-manual.html)
- [Valgrind Helgrind manual](https://valgrind.org/docs/manual/hg-manual.html)
