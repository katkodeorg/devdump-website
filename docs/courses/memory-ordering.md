# Memory ordering (acquire/release, seq_cst) and the C++/Rust model

Why threads see memory operations in different orders and how the C++/Rust model tames it: Relaxed, Release/Acquire, SeqCst, fences, litmus tests, real patterns, and their cost on real CPUs.

Concurrency and memory · Advanced · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/memory-ordering

Why it matters: Orderings are parameters on atomic operations.

Prerequisites: [Atomics and compare-and-swap (CAS)](https://devdump.katkode.com/courses/atomics-cas.md)

## What you will learn

- Explain why the store buffering test can end with both reads 0 on x86, and what sequential consistency would forbid
- Explain what Relaxed guarantees (atomicity and one modification order per variable) and what it does not
- Trace a happens-before chain through a Release store and an Acquire load, including release sequences
- Decide when SeqCst or a fence is required, using the flag handshake and Arc's reference count as examples
- Map each ordering to x86-64 and ARM64 instructions and pick the weakest correct ordering for common patterns
- Classify IRIW and load buffering outcomes, and explain coherence versus multi-copy atomicity
- Place the orderings in double-checked initialization and a seqlock, and say what compilers may do to atomics
- Catch a reordering on real hardware and know which tool (cppmem, GenMC, herd7, litmus7) answers which question

## Lesson 1: Why two threads can disagree about what happened first

In the prerequisite course you used atomics and compare-and-swap (CAS) to make a single read-modify-write indivisible. That solves one problem: two threads cannot both increment a counter and lose an update. It leaves a second problem open: in what order do *other* threads see a thread's memory operations?

Both the compiler and the processor reorder memory operations whenever a single thread cannot tell the difference. Mara Bos's example, from her book Rust Atomics and Locks: a compiler may turn `*a += 1; *b += 1; *a += 1;` into `*a += 2; *b += 1;`, and a CPU may finish the write to `b` first because `b` was in cache while `a` was not. The thread itself sees the same final result either way.

The trouble is that these "invisible" transformations are judged one thread at a time. Another thread watching `a` and `b` can see the changes in an order the source code never wrote.

The intuitive model is **sequential consistency** (SC), defined by Leslie Lamport in 1979: the result of any execution is the same as if the operations of all processors ran in *some* single sequential order, with each processor's operations appearing in that order as its program lists them. In other words, an interleaving. Real multicore hardware does not give you SC by default.

**Predict:** Store buffering test (called SB). Memory starts at x = 0, y = 0. Thread 0 runs `x = 1; r1 = y;` and thread 1 runs `y = 1; r2 = x;`. Under some interleaving of these four steps, can both threads read 0, so r1 = 0 and r2 = 0?

*Answer:* Under sequential consistency, **no**. Whichever operation goes first in the interleaving is a write, so the second thread's read sees 1. Enumerating all 6 interleavings gives (r1, r2) = (0, 1) once, (1, 0) once and (1, 1) four times.

On a real x86 machine, **yes**. Sewell et al. (Peter Sewell's group at Cambridge, whose 2010 paper x86-TSO gave x86 a formal memory model; TSO stands for total store order) list exactly this program and state that both reads returning 0 is an allowed final state on modern Intel and AMD multiprocessors. The culprit is the **store buffer**: each core parks its writes in a private queue so it can keep running, unseen by other cores. The next figures show how.

**Animation: SB test: which (r1, r2) outcomes are reachable**
1. Sequential consistency: all 6 interleavings of the 4 operations, counted by outcome. (0, 0) never happens, because the first operation in any interleaving is a write.
2. Simplified x86-TSO model (a store may wait in the store buffer past the same thread's later load): 24 executions, and now every outcome appears 6 times, including (0, 0). These count model executions, not how often each outcome shows up on real hardware.
3. Same model, but each store is SeqCst (sequentially consistent, lesson 4), compiled to xchg, an exchange instruction that is implicitly locked and so drains the store buffer before the load. Back to the 6 SC interleavings: (0, 0) is gone.

**Animation: How a store buffer produces r1 = r2 = 0**
1. Simplified x86-TSO machine (Sewell et al.): each hardware thread has a FIFO store buffer in front of shared memory. Both locations start at 0.
2. Core 0 executes x = 1. The write goes into its own store buffer so the core does not stall; memory still holds x = 0.
3. Core 1 does the same with y = 1. Both writes now sit in private buffers that the other core cannot see.
4. Core 0 reads y. Its own buffer has nothing for y, so it reads memory and gets 0.
5. Core 1 reads x and also gets 0. Each core saw its own write as done but missed the other's.
6. Later the buffers drain and memory holds x = 1, y = 1. No interleaving explains (0, 0): each store was effectively reordered after the same thread's later load.
7. The fix on x86: MFENCE (x86's full memory fence instruction), or a locked instruction such as xchg (locked even without a LOCK prefix), flushes the thread's store buffer, so the write reaches memory before the following load runs.

x86 is the gentle case. The x86-TSO model (total store order) allows only one visible reordering: a store being delayed past a later load to a different address. ARM64 is **weakly ordered**: the processor may reorder any two memory operations to different addresses unless told otherwise, or unless the second depends on the value the first loaded. Other architectures go further still: on some, such as IBM POWER, two stores can become visible to two other cores in different orders. Whether a store reaches all other cores at the same moment is called **multi-copy atomicity**, and lesson 5 shows the test that exposes it.

The compiler adds its own reordering on top, on every architecture. Turning optimizations off does not remove it all, and it does nothing about the CPU.

Store buffers explain why a store can appear late. Loads can be early or stale too. Mara Bos lists two more mechanisms in chapter 7 of her book:

- **Pipelining and out-of-order execution**: a core starts later instructions while earlier ones still wait, so a load that hits in cache can finish before an earlier load that missed.
- **Invalidation queues**: when another core is about to write a cache line, it asks the others to drop their copy. Cores may queue that request and process it slightly later, so for a moment a load can still read the old copy.

Neither changes what a single thread sees. Both change what other threads see, which is why ARM64 can reorder loads with loads.

> **tip:** This course treats cache coherence (the protocol that keeps every copy of a cache line in agreement, such as MESI) as a black box; the false-sharing course teaches MESI itself. Here we only need its promise: all cores eventually agree on the order of writes to each single location.

Instead of exposing every chip's rules, C++11 and Rust define an abstract **memory model**. Each atomic operation takes an ordering argument, and the compiler must emit whatever instructions make that promise true on the target:

- Rust: the `Ordering` enum in `std::sync::atomic`, with variants `Relaxed`, `Release`, `Acquire`, `AcqRel` (acquire and release together) and `SeqCst` (sequentially consistent). The Rust docs state its orderings are the same as C++20's.
- C++: `std::memory_order_relaxed`, `_consume`, `_acquire`, `_release`, `_acq_rel`, `_seq_cst`, the same names in snake case. Consume, a weaker Acquire covered in lesson 3, is deprecated in C++26 and Rust leaves it out.

The rest of this course is about what each one promises.

> **warn:** A **data race** is two accesses to the same location from different threads, at least one a write, at least one non-atomic, with no happens-before relation between them. Happens-before, defined in lesson 2, is the model's promise that one operation's effects are visible to another. In both C++ and Rust it is undefined behavior, not just a stale read. Orderings are how you create the happens-before relations that rule races out.

> **key:** Reordering is invisible to the thread that does it and visible to every other thread. Memory orderings are a portable contract about which reorderings other threads are allowed to observe.

**Quiz:** On an x86 machine the SB test (x = 1; r1 = y in one thread, y = 1; r2 = x in the other) sometimes ends with r1 = 0 and r2 = 0. What is the best explanation?
A. The cache coherence protocol lost one of the writes
B. Each core's store sat in its store buffer while the same core's later load read the old value from memory
C. The two threads ran on the same core, so they could not see each other
D. x86 reorders every pair of memory operations freely

*Answer:* B. Each core's store sat in its store buffer while the same core's later load read the old value from memory. Both writes eventually reach memory, so nothing was lost. x86-TSO only allows a store to be delayed past a later load, which is exactly what the store buffer does. Threads time-sliced on one hardware thread share one store buffer, so they would not produce it (two hyperthreads of one core have separate buffers and can), and x86 does not reorder loads with loads or stores with stores.

**Quiz:** A colleague says: "Our lock-free queue misbehaves in release builds, so we will ship it compiled with optimizations off." Why does this not make it correct?
A. Debug builds use different atomics
B. It does: without optimization the compiler emits code in source order and the bug disappears
C. The CPU can still reorder memory operations, and the compiler still may perform some transformations
D. Optimization level only affects speed, never ordering

*Answer:* C. The CPU can still reorder memory operations, and the compiler still may perform some transformations. Mara Bos lists this as a myth: disabling optimization does not disable every compiler transformation, and it does nothing about store buffers, pipelining or other CPU reordering. The fix is to use the right orderings.

## Lesson 2: Relaxed: one agreed history per variable, nothing more

The memory model never talks about caches or instruction order. It defines a relation called **happens-before** and promises only what follows from it. Two basic rules:

- Within one thread, every operation happens-before the next one in program order (the C++ term is *sequenced-before*).
- Between threads, happens-before only appears in specific cases: spawning a thread, joining it, unlocking then locking a mutex, and atomic operations with non-relaxed orderings.

If no chain of happens-before links connects two operations, the model gives no order between them.

`Relaxed` is the weakest ordering, and on its own it never creates a cross-thread happens-before. What it still guarantees:

1. **Atomicity**: the operation is indivisible, so a `fetch_add` never loses an update.
2. **A total modification order per variable**: all writes to one atomic variable form a single sequence that every thread agrees on. A thread's successive reads of that variable can only move forward through it.

It guarantees nothing about how operations on *different* variables appear to other threads.

```
static X: AtomicI32 = AtomicI32::new(0);

fn a() {                       // writer thread
    X.fetch_add(5, Relaxed);
    X.fetch_add(10, Relaxed);
}

fn b() {                       // reader thread
    let a = X.load(Relaxed);
    let b = X.load(Relaxed);
    let c = X.load(Relaxed);
    let d = X.load(Relaxed);
    println!("{a} {b} {c} {d}");
}
```
*From Rust Atomics and Locks, ch. 3. Thread a adds 5 and then 10 to X; thread b loads X four times and prints the four values. X's modification order is 0, then 5, then 15.*

**Animation: Reads must move forward through one variable's history**
1. Only one thread writes X, so its modification order is 0, 5, 15. Every thread agrees on this order, even with Relaxed.
2. Output 0 0 5 15: each read is at the same position or later than the previous one. Allowed.
3. Output 0 15 15 15 is also allowed: the reader jumped past 5 and simply never saw it.
4. Output 0 5 0 15 is impossible: the third read would move backward from 5 to 0 in X's modification order.
5. 0 0 10 15 is impossible too: 10 never appears in X's history. Of the 81 ways to print four values from {0, 5, 15}, only the 15 non-decreasing ones can occur.

**Predict:** Now split the writer in two: thread a1 does `X.fetch_add(5, Relaxed)` and thread a2 does `X.fetch_add(10, Relaxed)`, while hundreds of reader threads print X. One reader prints 10. Can any other reader print 5?

*Answer:* **No.** The modification order is either 0, 5, 15 or 0, 10, 15, and every thread agrees on which one happened. A reader seeing 10 proves it was 0, 10, 15, so the value 5 never existed. Relaxed gives you this agreement per variable, for free.

The weakness shows up as soon as two variables are involved. Mara's example: thread a stores 10 into X and then 20 into Y, and thread b loads Y and then X, all with Relaxed. Thread b may print `x = 0, y = 20`: it saw the second store but not the first, even though no single interleaving produces that.

The classic victim is **message passing** (MP): one thread writes data, then sets a ready flag; another waits for the flag, then reads the data.

**Animation: Message passing with Relaxed: data = 123; ready = 1**
1. Sequential consistency (and also the x86-TSO hardware model): 6 executions. Seeing the flag set but stale data, the last bar, never happens.
2. Simplified weak (ARM64-like) model where each thread may reorder accesses to different addresses: 24 executions, and ready 1 with data 0 appears 6 times.
3. Careful with the first scene: x86 hardware would not reorder these, but the compiler still may, because Relaxed permits it. Correct code cannot rely on x86 being gentle.

So when is Relaxed enough? When the atomic variable *is* the whole message and no other memory depends on it. The example from cppreference, the community-maintained C++ reference site: 10 threads each do `cnt.fetch_add(1, memory_order_relaxed)` 1000 times, and after joining them the main thread always prints 10000. The joins provide the happens-before; the increments only need atomicity.

Other good fits: statistics counters, ID generators, and incrementing a reference count (cloning Rust's `Arc`, the atomically reference-counted pointer from the prerequisite course, uses `fetch_add(1, Relaxed)`).

> **warn:** Myth: "Relaxed writes may take ages to show up, and SeqCst makes them visible sooner." The memory model says nothing about timing at all, only about order. A stronger ordering does not make data travel faster; it may even slow your program down.

One theoretical wrinkle: with Relaxed, cyclic reasoning such as thread 1 copying y into x while thread 2 copies x into y could, under a literal reading of the formal rules, produce **out-of-thin-air** values like 42 from nothing; since C++14 the standard asks implementations not to produce such circular results, while Mara Bos notes that formalizing this precisely is still an open problem. Real compilers and CPUs do not produce them.

**Quiz:** Ten threads each run `counter.fetch_add(1, Relaxed)` 1000 times; then main joins all ten and reads the counter. What does main see?
A. Exactly 10000
B. Any value from 1000 to 10000, since Relaxed does not order the increments
C. 10000 on x86 but possibly less on ARM64
D. Undefined behavior, because Relaxed operations race

*Answer:* A. Exactly 10000. Each fetch_add is atomic, so none are lost, and all of them sit in one modification order. Joining a thread creates happens-before from everything it did to the code after the join, so main reads the final value. Relaxed is not a race: races need a non-atomic access.

**Quiz:** A thread writes a 4 KB config buffer with plain writes, then does `READY.store(true, Relaxed)`. A reader spins until `READY.load(Relaxed)` is true and then reads the buffer. What is wrong?
A. Nothing: the reader saw true, so it must also see the buffer
B. The store of true might never become visible
C. Relaxed creates no happens-before, so the reader can see stale buffer contents and the buffer accesses are a data race
D. AtomicBool cannot be used with Relaxed

*Answer:* C. Relaxed creates no happens-before, so the reader can see stale buffer contents and the buffer accesses are a data race. Reading true from a relaxed store says nothing about other memory. The buffer writes and reads are not ordered by happens-before, which is a data race and undefined behavior. The fix is Release on the store and Acquire on the load (next lesson).

## Lesson 3: Acquire and release: publishing data across threads

**Release** applies to stores and **Acquire** to loads. The rule, from cppreference and the Rust docs: if an Acquire load reads the value written by a Release store, the store **synchronizes-with** the load. Then everything that happened-before the store also happens-before everything after the load. Formally, happens-before is the transitive closure of sequenced-before and synchronizes-with: A happens-before B whenever a chain of those two kinds of edge leads from A to B. The plus sign in the formula below means exactly that, one or more steps.

For read-modify-write operations (RMW for short: swap, fetch_add, compare_exchange), Acquire applies to the load half and Release to the store half; `AcqRel`, short for acquire-release, gives both. The Rust docs warn that Release on an RMW makes its load part Relaxed, and Acquire makes its store part Relaxed.

$$
\mathrm{hb} \;=\; \left(\mathrm{sb} \,\cup\, \mathrm{sw}\right)^{+}
$$
*Happens-before is the transitive closure of sequenced-before (program order within a thread) and synchronizes-with (a Release write read by an Acquire read). This is cppreference's C++26 form, where consume no longer adds a separate case.*

```
static mut DATA: u64 = 0;
static READY: AtomicBool = AtomicBool::new(false);

fn main() {
    thread::spawn(|| {
        unsafe { DATA = 123 };            // plain, non-atomic write
        READY.store(true, Release);      // publish
    });
    while !READY.load(Acquire) {         // wait for the publish
        thread::sleep(Duration::from_millis(100));
    }
    println!("{}", unsafe { DATA });   // always prints 123
}
```
*Adapted from Rust Atomics and Locks, ch. 3. The spawned thread writes 123 into DATA and then stores true into READY with Release; main spins on an Acquire load of READY, then prints DATA. DATA can be non-atomic because happens-before keeps its write and read from ever being concurrent.*

**Animation: The happens-before chain that makes DATA safe**
1. Producer thread (left): the plain write to DATA is sequenced-before the Release store, simply because it comes first in program order.
2. Consumer thread (right): the Acquire load that returns true is sequenced-before the read of DATA.
3. The Acquire load read the value written by the Release store, so the store synchronizes-with the load. This is the only cross-thread edge.
4. Chaining the three edges: the write of 123 happens-before the read of DATA. The read cannot be concurrent with the write, so it is not a race and must see 123.
5. If the load had returned false, no synchronizes-with edge exists and nothing is promised. That is why the consumer loops until it actually reads true.

A practical way to picture it, with the caveat that the formal rule is happens-before, not instruction order:

- A **Release** store is a one-way barrier: no memory operation before it may be moved after it.
- An **Acquire** load is the mirror image: no memory operation after it may be moved before it.

That is exactly what a mutex needs. Lock with an Acquire operation (for example a compare_exchange that flips the lock from false to true, with Acquire on success) and unlock with `store(false, Release)`. Every unlock then happens-before the next successful lock, so critical sections never overlap.

**Predict:** In the message-passing test, suppose only *one* side is upgraded: the flag store uses Release but the flag load stays Relaxed. In the simplified weak model, is "ready 1, data 0" still possible?

*Answer:* **Yes.** Enumerating the simplified ARM64-like model: with Release on the store only, 1 of 12 executions still shows ready 1, data 0, because the reader's two loads can be swapped. With Acquire on the load only, the writer's two stores can be swapped, and again 1 of 12 executions shows it. With both, 0 of 6. Synchronization is a pair: one Release, one Acquire, on the same variable.

"Reads the value written by the store" needs care when the same value is written more than once. Each write is a separate event in the variable's modification order, so the question is *which* write you read.

There is one extension. A **release sequence** headed by a Release write continues through any read-modify-write operations that follow it in the modification order, whatever their ordering. An Acquire load that reads a value written by any of those RMWs still synchronizes-with the head. Before C++20, later plain stores by the same thread also extended the sequence; C++20 removed that case, and Rust follows C++20.

**Animation: Which release does an Acquire load synchronize with?**
1. Modification order of one atomic: init 0, Release store 7, Relaxed fetch_add, Release fetch_add, Release store 7, Relaxed swap to 10.
2. An Acquire load reads 9. The fetch_adds at 2 and 3 are RMWs, so 9 is part of the release sequence headed by the store at 1, and also the one headed by 3. The load synchronizes with both.
3. An Acquire load reads 10, written by a Relaxed swap. The swap is an RMW following the Release store at 4, so the load synchronizes with 4.
4. But not with 1 or 3: the plain store at 4 is not an RMW, so it breaks the chain. Reading 7 alone is ambiguous: it could be the write at 1 or the one at 4.

```
fn get_data() -> &'static Data {
    static PTR: AtomicPtr<Data> = AtomicPtr::new(null_mut());
    let mut p = PTR.load(Acquire);
    if p.is_null() {
        p = Box::into_raw(Box::new(generate_data()));
        if let Err(e) = PTR.compare_exchange(
            null_mut(), p, Release, Acquire  // success, failure
        ) {
            drop(unsafe { Box::from_raw(p) }); // lost the race
            p = e;                            // use the winner's pointer
        }
    }
    unsafe { &*p }
}
```
*Lazy initialization via a pointer (Rust Atomics and Locks, ch. 3). compare_exchange takes two orderings: one for success, when it stores, and one for failure, when another thread won and it only loads. Release publishes the Data; Acquire on the load and the failure path lets every reader see it.*

> **warn:** There is no "acquire store" or "release load". Release only affects stores and Acquire only affects loads; SeqCst cannot create them either. A Release store and a Release store never synchronize with each other.

C++ also has `memory_order_consume`: a cheaper Acquire that only orders operations that *depend on* the loaded value, such as dereferencing a loaded pointer. It proved too hard to implement, because compilers optimize dependencies away (`x + 2 - x` becomes `2`). Compilers simply treat it as Acquire, C++26 deprecates it, and Rust never exposed it.

> **key:** Synchronization needs a pair on the same atomic: a Release (or stronger) write and an Acquire (or stronger) read that observes that write or its release sequence. Then everything before the write is visible after the read.

**Quiz:** In `get_data`, someone changes the compare_exchange failure ordering from Acquire to Relaxed. What can go wrong?
A. Nothing, because failure means no store happened, so ordering is irrelevant
B. The losing thread uses the winner's pointer without synchronizing with the Release that published it, so it may read uninitialized Data
C. The compare_exchange may now succeed twice
D. It only affects performance on x86

*Answer:* B. The losing thread uses the winner's pointer without synchronizing with the Release that published it, so it may read uninitialized Data. On failure the operation still loads the winner's pointer, and that pointer is then dereferenced. Without Acquire on that load there is no happens-before from the winner's initialization, so the read of Data is a data race. Mara Bos uses Acquire for exactly this reason.

**Quiz:** A spin lock is implemented as `while LOCKED.swap(true, Acquire) {}` ... critical section ... `LOCKED.store(false, ORD)`. Which ORD is the weakest correct choice?
A. Relaxed
B. Acquire
C. SeqCst, because unlocking must be globally visible
D. Release

*Answer:* D. Release. The unlock must publish the critical section's writes to the next locker. That needs a Release store paired with the Acquire swap. Acquire is not even allowed on a plain store, Relaxed creates no happens-before, and SeqCst works but promises far more than needed.

## Lesson 4: SeqCst, fences, and when you need one global order

**SeqCst** (sequentially consistent) includes everything Acquire gives loads and Release gives stores, plus one more promise: all SeqCst operations in the program form a **single total order** that every thread agrees on, consistent with each variable's modification order.

Acquire and release are about pairs. They never create a global order across *different* variables. The pattern that needs one is: write my flag, then read someone else's flag.

**Predict:** Two threads each try to enter a critical section. Thread A stores true into its flag A with Release, then loads flag B with Acquire and enters only if B is false. Thread B runs the mirror image. Can both threads enter?

*Answer:* **Yes.** This is the SB test from lesson 1 in disguise. Release only stops *earlier* operations from moving after the store, and Acquire only stops *later* ones from moving before the load. Nothing stops the store from moving after the load, so both loads can read false. Making all four operations SeqCst forbids it, because the first of the four in the single total order is a store, and the other thread's load must see it.

**Animation: Flag handshake: executions where both threads read false**
1. Simplified weak (ARM64-like) model, 24 executions for Relaxed. With Relaxed, 6 of 24 executions have both loads reading false, so both threads enter.
2. Release on the stores and Acquire on the loads does not help: still 6 of 24, because a store may still be ordered after the next load.
3. SeqCst on all four operations: they cannot be reordered with each other, so only the 6 sequentially consistent interleavings remain, and none of them has both loads false.

Mara Bos's version of this pattern guards a non-atomic `String` S: each thread does `MY_FLAG.store(true, SeqCst)`, then pushes to S only if `!OTHER_FLAG.load(SeqCst)`. Possibly neither thread pushes, but never both. Bos notes that virtually all real uses of SeqCst look like this: a store that must be globally visible before a later load on the same thread.

cppreference gives the other classic: two writers set x and y, and two readers check them in opposite orders. Only SeqCst guarantees the readers cannot disagree about which write came first. That test is called IRIW, and lesson 5 enumerates it and explains why Acquire loads are not enough.

> **warn:** SeqCst only orders SeqCst operations. As soon as Acquire, Release or Relaxed operations take part, the global guarantee can fail in surprising ways. C++20 revised the SeqCst rules after Lahav et al. (PLDI 2017) showed the old ones could not be soundly compiled to IBM's POWER processors; under the current rules the total order may disagree with happens-before when orderings are mixed. If you need the total order, make every participating operation SeqCst.

**Fences** separate the ordering from the access. A fence is a standalone ordering instruction with no memory access of its own: it orders the atomic accesses around it. `std::sync::atomic::fence(order)` in Rust, `std::atomic_thread_fence(order)` in C++.

- `fence(Release)` followed by a Relaxed store acts like a Release store.
- A Relaxed load followed by `fence(Acquire)` acts like an Acquire load.
- A release fence synchronizes with an acquire fence if any atomic store after the first is read by any atomic load before the second.

One fence can cover many variables, and it can be conditional: only pay for Acquire on the path that actually uses the data.

**Animation: Fence to fence: one Release fence, one Acquire fence, two variables**
1. The writer fills two plain, non-atomic variables. Neither is atomic and neither carries an ordering.
2. fence(Release) has no memory access of its own. It turns every atomic store that follows it into a possible start of a synchronizes-with edge.
3. The flag store itself is only Relaxed. On its own it would publish nothing; the fence before it does the work.
4. The reader's Relaxed load returns true, the value written by a store after the writer's Release fence.
5. A load before this Acquire fence read a store after that Release fence, so the Release fence synchronizes-with the Acquire fence. Both plain writes now happen-before what follows.
6. Reading CFG_A and CFG_B is not a race and must see 7 and 9. One fence pair covered both variables.

**Predict:** Same code, but this time the reader's Relaxed load returns false, an older value of READY. What does the model promise about CFG_A and CFG_B, and what does the reader pay?

*Answer:* **Nothing is promised.** No load before the Acquire fence read a store after the Release fence, so no synchronizes-with edge exists, and reading CFG_A or CFG_B would be a data race. The `if` keeps the reader away from the data, and as a bonus it skips the fence: on ARM64 the `dmb ishld` for Acquire is only executed on the path that uses the data. This is the conditional-fence trick from the text above, the same one `Arc::drop` uses.

**Animation: Arc drop: Release on every decrement, Acquire only at zero**
1. Two Arcs share the data, so the strong count (the number of Arc handles that own the data) is 2. Thread A has finished using the data and drops its Arc.
2. A's fetch_sub with Release publishes all of A's earlier uses of the data. It returns the old value 2.
3. Other owners remain, so A returns. No acquire is needed: A will not touch the data again.
4. Later, thread B drops the last Arc. Its fetch_sub returns 1, so B must destroy the data.
5. The Acquire fence pairs with A's Release decrement, since B's fetch_sub read a value in that release sequence. All of A's uses now happen-before the destruction.
6. Only now is it safe to free the data. The common path (count not yet 1) never pays for the Acquire.

The source comment in Rust's `Arc` explains the same reasoning, citing the documentation of Boost, the widely used collection of C++ libraries: any access through a reference must happen-before the deletion, which takes a Release after dropping a reference and an Acquire before deleting. The comment also notes that ThreadSanitizer (TSan), a data race detector built into the Clang and GCC compilers, does not understand fences, so TSan builds use an Acquire load instead.

A `fence(SeqCst)` is both an acquire and a release fence and also joins the single total order. But a SeqCst *operation* cannot be split into a Relaxed operation plus a SeqCst fence, because only the fence enters the total order.

> **tip:** `compiler_fence` (Rust) and `atomic_signal_fence` (C++) only restrict the compiler, not the CPU. They are for code that interrupts the same thread, such as a signal handler or an embedded interrupt. Between two threads on different cores they are not enough.

**Quiz:** Why does `Arc::drop` use Release on every `fetch_sub`, rather than only on the one that reaches zero?
A. Because Release makes the decrement faster on x86
B. Because no thread knows in advance whether its decrement is the last, and every non-final owner's uses must happen-before the deletion
C. Because fetch_sub cannot be Relaxed
D. Because SeqCst is required for reference counts

*Answer:* B. Because no thread knows in advance whether its decrement is the last, and every non-final owner's uses must happen-before the deletion. Whichever thread frees the data needs a happens-before edge from every other owner's last use. Each non-final owner provides that by releasing on its decrement; the final owner acquires (via the fence) before deleting. The Acquire is only needed by the one thread that sees old == 1.

**Quiz:** You replace `X.store(1, SeqCst)` with `fence(SeqCst); X.store(1, Relaxed)`. Is that equivalent?
A. Yes, a SeqCst fence plus a Relaxed store is exactly a SeqCst store
B. Yes, but only on x86
C. No: the fence is in the SeqCst total order but the store is not, so other SeqCst operations need not agree on where the store sits
D. No: fences can only be used with loads

*Answer:* C. No: the fence is in the SeqCst total order but the store is not, so other SeqCst operations need not agree on where the store sits. Mara Bos notes this explicitly: only the fence takes part in the single total order, not the atomic operations around it, so a SeqCst operation cannot be split into a relaxed operation and a fence. Release and Acquire can be split that way; SeqCst cannot.

## Lesson 5: Beyond SB and MP: IRIW, load buffering and multi-copy atomicity

SB and MP are two **litmus tests**: tiny multi-threaded programs plus one question about a final state, used to pin down what a memory model allows. Luc Maranget, Susmit Sarkar and Peter Sewell catalogue dozens of them in their tutorial on the ARM and POWER models. This lesson adds the remaining shapes that matter in practice.

First, two words that are easy to mix up. **Coherence** is about one location: for each address there is a single order of all writes, and every thread respects it. **Consistency** is about different locations: in what order a thread's accesses to x and to y appear to others. Relaxed gives you coherence (lesson 2's modification order) and nothing else. The orderings add consistency.

Coherence alone already forbids some outcomes. In the tutorial's test CoRR1, x starts at 1, one thread writes x = 2, and another reads x twice. Reading 2 and then 1 is forbidden on ARM and POWER, because the second read would go backward in x's write order. That is exactly the rule from lesson 2's array figure: reads of one variable only move forward.

**Quiz:** x is a Relaxed atomic. Thread 0 writes x = 1 then x = 2. Thread 1 reads x twice and gets 2, then 1. Is that allowed?
A. No: coherence gives x one modification order, and a thread's reads of x cannot move backward in it
B. Yes: Relaxed promises no ordering at all
C. Only on ARM64 and POWER
D. Only if the two writes are on different cache lines

*Answer:* A. No: coherence gives x one modification order, and a thread's reads of x cannot move backward in it. This is the CoRR coherence test. Relaxed still guarantees a single modification order per variable, and successive reads by one thread move forward through it. What Relaxed does not order is accesses to different variables.

Lesson 1 showed how a store can be late. The figure below shows how a load can be stale, using an invalidation queue, and produce the MP failure without either core reordering its own program.

**Animation: A queued invalidation lets core 1 read stale data**
1. Simplified machine after Mara Bos, ch. 7: core 1 already holds a cached copy of the line with data = 0. The flag's line is not in its cache.
2. Core 0 writes data = 1. To write, it must invalidate other copies, so a request to drop the data line lands in core 1's invalidation queue, to be processed later.
3. Core 0 writes flag = 1, in program order. Core 0 did nothing wrong: both writes left in the order the source code gave.
4. Core 1 reads flag. Its cache has no copy, so it fetches the line and gets 1.
5. Core 1 reads data and hits its own stale copy, because the invalidation is still queued: r2 = 0. Ready 1, data 0, the MP failure, with both programs run in order.
6. An Acquire load of flag forbids this outcome, so core 1 must make later loads wait until they are safe, however its hardware does that. Simplified: real cores mix this with store buffers and out-of-order loads.

**Load buffering** (LB) is the mirror image of SB. Thread 0 runs `r1 = x; y = 1` and thread 1 runs `r2 = y; x = 1`, with x = y = 0 at the start. Can both reads return 1? Each read would have to see a store that comes *after* the other thread's read in program order.

With Relaxed, C++ allows it: cppreference's Relaxed example, where one thread copies y into x and the other stores 42 into y, can end with both reads 42 for exactly this reason. Hardware differs. Maranget, Sarkar and Sewell report LB as architecturally allowed on ARM and POWER, observed on all four ARM chips they tested (for example 1.5M times in 3.9G runs on a Tegra2) and never on POWER G5, 6 or 7. x86-TSO forbids it, since its only relaxation is a store passing a later load.

**Predict:** In a simplified weak model where each thread may swap its load and store (they touch different addresses), suppose only *one* thread is allowed to swap. Can r1 = r2 = 1 still happen?

*Answer:* **Yes.** Enumerating that model: with both threads free to swap there are 24 executions and 6 end with r1 = r2 = 1; with one thread pinned there are 12 executions and still 1 ends with both 1. Thread 1 does `x = 1` early, thread 0 reads it, writes y, and thread 1 then reads y = 1. Like MP in lesson 3, it takes ordering on *both* sides. In C++, one Release store whose value an Acquire load in the other thread reads already forbids it (the pair constrains both threads).

**Animation: Load buffering: r1 = x; y = 1 || r2 = y; x = 1**
1. Sequential consistency, and x86-TSO, which never lets a store pass an earlier load: 6 interleavings, none with both reads 1.
2. Simplified weak model, both threads may swap their load and store: 24 executions, and r1 = r2 = 1 appears 6 times. ARM's architecture allows this outcome.
3. Only thread 0 keeps its load before its store: 12 executions, and both-1 still appears once, when thread 1 stores x first.
4. Both threads ordered, for example Release stores and Acquire loads on both sides: back to the 6 interleavings and no both-1. These count model executions, not real frequencies.

LB is also where **out-of-thin-air** values (lesson 2) come from: if each thread wrote the value it read instead of a constant 1, a circular LB execution could "justify" any value. The tutorial's LB+datas test shows hardware never does this: a store that depends on an earlier load's value is never made visible before that load is satisfied. The C++ rule against thin-air values exists because the language model, unlike the hardware, has no notion of dependency to lean on.

Now the four-thread test. **IRIW** (independent reads of independent writes, named by Doug Lea): thread 0 writes x = 1, thread 2 writes y = 1, thread 1 reads x then y, and thread 3 reads y then x. Can thread 1 see x = 1, y = 0 while thread 3 sees y = 1, x = 0? Then the two readers disagree about which write happened first.

**Predict:** Make all four loads Acquire (the stores can be Release). Does C++ now forbid the readers from disagreeing?

*Answer:* **No.** Acquire only stops a thread's *later* accesses from moving before its load. Each reader's two loads therefore stay in order, but nothing relates the two writes to each other: they come from different threads with nothing before them to publish. So there is no happens-before edge that forces both readers to see the writes in the same order. cppreference's IRIW example asserts that at least one reader sees both writes, and states that any ordering other than SeqCst may trigger the assert. SeqCst puts all six operations into one total order, and both readers must agree with it.

**Animation: IRIW: share of model executions where the readers disagree**
1. Sequential consistency: 180 interleavings of the 6 operations, none with the readers disagreeing.
2. One shared memory (multi-copy atomic, MCA) but each reader may swap its loads: 20 of 720 executions (2.78%) disagree. The readers reordered their own loads.
3. Same MCA memory with Acquire loads kept in order: 0 of 180. With one memory, in-order readers cannot disagree. x86 and ARMv8 hardware behave like this for IRIW.
4. Non-MCA model: each store reaches each reader at its own time. Loads stay in order, yet 70 of 10,080 executions (0.69%) disagree. POWER-like, and C++ Acquire allows it.
5. SeqCst on all six operations: one total order, so 0. On POWER the compiler pays with a full barrier (hwsync) before each SeqCst load. Simplified models; counts are executions, not frequencies.

The hardware property behind the fourth bar is **multi-copy atomicity**. The Linux kernel's memory-barriers document defines it as a store becoming visible to all CPUs at the same time, so that all CPUs agree on the order in which all stores become visible. Most real machines offer only a weaker form, **other-multi-copy atomicity**: a store becomes visible at the same time to all *other* CPUs. The writer itself may see its store early, through its own store buffer, which is why SB is still possible.

- x86: IRIW's disagreement is forbidden by the Intel manual (Example 8-7) and AMD's since revision 3.15, and Sewell et al. did not observe it in testing.
- ARMv8 was revised from non-multi-copy-atomic to other-multi-copy-atomic (Pulte et al., POPL 2018, say multicopy-atomic; Mara Bos, ch. 7). RISC-V's RVWMO is other-multi-copy-atomic too.
- POWER is not: even with an lwsync (POWER's lighter barrier) between each reader's loads, Maranget et al. observed the disagreement 429k times in 87G runs on POWER7. It takes the full barrier, sync (alias hwsync, lesson 6).

**Animation: How a non-multi-copy-atomic machine splits the readers**
1. Simplified non-multi-copy-atomic machine: pairs of hardware threads share a store buffer, one of the causes the kernel document and Mara Bos give.
2. Thread 0 writes x = 1 into buffer A. Thread 1 shares that buffer and can already see it; threads 2 and 3 cannot.
3. Thread 2 writes y = 1 into buffer B, visible early to thread 3 only.
4. Thread 1 reads x = 1 from buffer A, then y from memory: 0. Its loads ran in order.
5. Thread 3 reads y = 1 from buffer B, then x from memory: 0. Thread 1 says x came first, thread 3 says y did.
6. The buffers drain and memory ends at x = 1, y = 1, but the readers disagreed. A full barrier between each reader's loads (sync on POWER) forbids it; that is what SeqCst loads compile to there.

> **warn:** "x86 and ARMv8 are multi-copy atomic, so I can use Acquire for IRIW-style code." The C++ and Rust model still allows the disagreement, so code relying on it is wrong by the language rules and breaks on POWER. Maranget et al. note IRIW is rarely a natural idiom; it matters most when code needs every thread to agree on a global order of independent events.

> **key:** Coherence orders writes to one location and holds even for Relaxed. Release/Acquire orders a thread's accesses around a synchronizing pair. Only SeqCst makes every thread agree on the order of independent writes to different locations.

**Quiz:** Thread 0: `r1 = y.load(); x.store(1);` Thread 1: `r2 = x.load(); y.store(1);` The worrying outcome is r1 = r2 = 1. Which litmus test is this, and what is the weakest fix in C++?
A. SB: it needs SeqCst on all four operations
B. MP: a Release store on one side is enough
C. IRIW: only SeqCst forbids it
D. LB: one Release store read by an Acquire load in the other thread forbids it

*Answer:* D. LB: one Release store read by an Acquire load in the other thread forbids it. Each thread reads before it writes, and the outcome needs each read to see the other thread's later store: load buffering. One synchronizing pair is enough: if r1 = 1 comes from an Acquire load reading thread 1's Release store of y, thread 1's read of x happens-before thread 0's store to x and cannot see it. SB is store-then-load, MP has one writer and one reader, IRIW has four threads.

**Quiz:** An IRIW-style check with Acquire loads runs billions of times on x86-64 and ARMv8 servers and the readers never disagree. What is the right conclusion?
A. The code is correct, because Acquire is enough on every CPU
B. These CPUs are (other-)multi-copy atomic, but C++ allows the disagreement, so the code is incorrect and can fail on POWER
C. The test is too short; with more runs x86 would show it
D. Acquire loads are compiled as SeqCst on these CPUs

*Answer:* B. These CPUs are (other-)multi-copy atomic, but C++ allows the disagreement, so the code is incorrect and can fail on POWER. Both architectures forbid the IRIW disagreement in hardware, so no run will show it there. The language model still allows it, so the compiler and other targets are free to produce it: POWER does, as Maranget et al. measured. If the readers must agree, use SeqCst.

## Lesson 6: From orderings to instructions: x86-64, ARM64, and choosing

What do the orderings cost? It depends on what the hardware gives for free. The mappings below come from the Cambridge table of C/C++11 mappings, a table from Peter Sewell's group that lists the instructions each C/C++11 atomic operation compiles to on each processor, and from compiled Rust in Rust Atomics and Locks, chapter 7.

**x86-64.** Every ordinary load already behaves as Acquire and every ordinary store as Release, because x86-TSO only delays stores past later loads. So Relaxed, Acquire and Release loads and stores are all plain `mov`, the ordinary move instruction. A SeqCst store becomes `xchg` (implicitly locked, so it drains the store buffer); a SeqCst load stays `mov`. That puts the extra cost on the store side. The opposite convention, plain stores and a fence before every SeqCst load, would also be correct, but all compilers must pick the same one, because code from different compilers has to work together.

**Animation: What each ordering compiles to (columns: Relaxed, Acq/Rel, SeqCst)**
1. Loads and stores at each ordering. On x86-64, the only column with a different instruction is the SeqCst store.
2. On ARM64, Acquire loads use ldar (load-acquire) and Release stores use stlr (store-release). Relaxed uses the ordinary load and store, ldr and str, so it is genuinely cheaper there.
3. ldar and stlr are never reordered with each other, so they already satisfy SeqCst. With this baseline mapping, SeqCst costs the same as Acquire and Release (RCpc CPUs refine this, below).
4. Fences: on x86-64, Acquire, Release and AcqRel fences emit nothing; SeqCst needs a full fence, mfence or a locked no-op such as lock or (current Clang's choice). On ARM64, dmb ishld serves Acquire and dmb ish the others.

The same five orderings compile to very different code on other machines, which is the point of an abstract model. From the Cambridge table for IBM **POWER** and the RISC-V manual's mapping table for **RISC-V**:

- POWER: Relaxed is a plain `ld`/`st`. A Release store is `lwsync; st` (lwsync is POWER's lightweight barrier). An Acquire load is `ld; cmp; bc; isync`. SeqCst uses the heavy `hwsync` barrier: `hwsync; st` for stores and `hwsync; ld; cmp; bc; isync` for loads.
- RISC-V: Relaxed is a plain load or store. Acquire is `l; fence r,rw`, Release is `fence rw,w; s`, and a SeqCst fence is `fence rw,rw`. Read-modify-write atomics (AMOs) carry ordering bits instead: `.aq`, `.rl`, or `.aqrl` for AcqRel and SeqCst.

The POWER SeqCst load starts with a full `hwsync`. Lesson 5 showed the IRIW test that makes it necessary.

One refinement for ARM64. CPUs with the RCpc extension (`FEAT_LRCPC`, part of Armv8.3-A in [LLVM's feature list](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AArch64/AArch64Features.td)) have `ldapr`, a weaker load-acquire. Arm's [formal model in herdtools7](https://github.com/herd/herdtools7/blob/master/herd/libdir/aarch64hwreqs.cat) orders a `stlr` before a later `ldar`, but not before a later `ldapr`. So when the target has RCpc, as Apple silicon does, Clang compiles Acquire loads to `ldapr` and keeps `ldar` for SeqCst loads. On such CPUs Acquire is cheaper than SeqCst after all, and the SB outcome with Release and Acquire is allowed by the Arm architecture too: an architectural permission, which a given core need not ever exhibit. Lesson 8 shows this compiled output.

This asymmetry has a nasty consequence. Using Relaxed where Release or Acquire is required is a bug, but on x86-64 the hardware happens to provide those guarantees anyway. The bug only shows when the compiler reorders, or when the code runs on a weakly ordered CPU.

Mara Bos demonstrates it: four threads each take a spin lock, increment a counter non-atomically and unlock, one million times each, with the lock's orderings wrongly set to Relaxed (plus a `compiler_fence` so only the CPU can reorder). The correct total is 4,000,000.

**Animation: Lost increments with a Relaxed spin lock (expected total 4,000,000)**
1. x86-64 printed 4,000,000 every time: acquire and release come for free, so the wrong orderings go unnoticed. An Android phone and a Raspberry Pi 3 (both ARM64) also printed 4,000,000.
2. An Apple M1 printed 3,988,255, 3,982,153 and 3,984,205: between 11,745 and 17,847 increments lost, an average of 0.38%. The weakly ordered core let critical sections overlap.

Note what the middle bars say: some ARM64 chips did not show the bug either. Passing tests on your hardware proves little; correctness has to come from the happens-before reasoning.

A decision guide for picking orderings, from the patterns in this course:

- Counter, statistic, ID generator, or a flag with no data attached: `Relaxed`.
- Publishing data through a flag or pointer: `Release` store, `Acquire` load (and Acquire on the CAS failure path if it reads the pointer).
- Locks: `Acquire` when taking, `Release` when releasing.
- Reference counts: `Relaxed` increment, `Release` decrement, `Acquire` fence when it hits zero.
- Optimistic readers of rarely written data (seqlock): Relaxed atomic data, a `Release` fence in the writer, an `Acquire` fence in the reader (lesson 7).
- Store my flag then read yours (Dekker-style, after Dekker's algorithm, the first known correct mutual exclusion algorithm for two threads, which works exactly this way): `SeqCst` on all of them, or SeqCst fences.

> **key:** Start from the happens-before edges your algorithm needs, then pick the weakest ordering that creates each one. Mara Bos suggests treating SeqCst as a warning sign in review: it claims dependence on the order of every SeqCst operation in the program, which is much harder to verify than a single Release/Acquire pair.

> **warn:** `volatile` is not an ordering. In standard C++, volatile accesses are not atomic and do not order other memory, so they cannot be used for synchronization between threads. (MSVC, Microsoft's C++ compiler, gives volatile acquire/release semantics by default on x86 targets; that is a compiler extension, not the language.)

**Quiz:** Code using `Relaxed` for a ready flag passes millions of test runs on x86-64 CI but corrupts data on an ARM64 server. What is the most accurate diagnosis?
A. ARM64 has a broken cache coherence protocol
B. The code was always wrong: x86-64 gives acquire/release ordering to plain loads and stores, which hid the missing Release/Acquire
C. x86-64 runs Relaxed operations as SeqCst, so the code is correct on x86-64 and only ARM64 needs a fix
D. The ARM64 compiler has a bug

*Answer:* B. The code was always wrong: x86-64 gives acquire/release ordering to plain loads and stores, which hid the missing Release/Acquire. The memory model never promised ordering for Relaxed. x86-TSO happens to prevent the message-passing reordering, but the compiler could still reorder the operations even there. The fix is a Release store and an Acquire load, which costs nothing extra on x86-64.

**Quiz:** On x86-64, which of these Rust operations compiles to a different instruction than its Relaxed version?
A. x.load(SeqCst)
B. x.load(Acquire)
C. x.store(1, SeqCst)
D. x.store(1, Release)

*Answer:* C. x.store(1, SeqCst). Only the SeqCst store changes: it becomes xchg so that it cannot be delayed past later loads. SeqCst loads stay mov, because the cost is placed on the store side. Mixing the two possible conventions across compilers would break programs, which is why the mapping table recommends the store-side one.

**Quiz:** A shutdown flag is set by one thread and polled by workers, which simply exit their loop when they see it. No other data is passed through the flag. Which ordering fits?
A. SeqCst, to make sure workers see it quickly
B. Release store and Acquire load
C. Relaxed
D. AcqRel on both store and load

*Answer:* C. Relaxed. The flag carries no other data, so no happens-before edge is needed: Relaxed gives atomicity, and the model says nothing about speed anyway. If the workers had to read results or config written before the flag, you would upgrade to Release and Acquire. AcqRel is only for read-modify-write operations.

## Lesson 7: Orderings in real patterns: double-checked init, seqlocks, compilers

The decision guide in the last lesson is short; real code is where people get it wrong. This lesson works three patterns: lazy initialization with **double-checked locking**, the **seqlock** used by the Linux kernel for timekeeping, and what a compiler is allowed to do to atomics.

Double-checked locking (DCLP) avoids taking a lock once a singleton exists: check a pointer without the lock, and only if it is null take the lock, check again, and create the object. Jeff Preshing recounts the history: a group of Java developers signed "Double-Checked Locking Is Broken" in 2000, Scott Meyers and Andrei Alexandrescu showed the same for C++ in 2004, and neither language could express it safely until Java 5's volatile and C++11's atomics.

**Animation: Broken double-checked locking with a plain pointer**
1. Thread A calls get() first. The unlocked check sees nullptr.
2. A takes the lock and checks again, so only one thread will construct.
3. A constructs the object (writes value = 42) and stores the pointer. Both are plain writes, so the compiler or CPU may make the pointer visible before the value.
4. Thread B arrives. Its unlocked check already sees the pointer, so it skips the lock entirely.
5. B returns the pointer and reads value: it can see 0. B never touched the mutex, so the lock gave it nothing, and the unlocked read races with A's write: undefined behavior.

```
std::atomic<Singleton*> instance{nullptr};
std::mutex m;

Singleton* get() {
    Singleton* p = instance.load(std::memory_order_acquire);
    if (p == nullptr) {
        std::lock_guard<std::mutex> g(m);
        p = instance.load(std::memory_order_relaxed);
        if (p == nullptr) {
            p = new Singleton;
            instance.store(p, std::memory_order_release);
        }
    }
    return p;
}
```
*The fixed version from Preshing's article. The Release store publishes the constructor's writes; the unlocked Acquire load that sees the pointer synchronizes with it. The second check can be Relaxed because the mutex already orders it after the previous holder's store.*

You rarely need to write this. C++11 made function-local statics thread-safe: if control enters the declaration while the variable is being initialized, other threads wait, and Preshing shows compilers implement it with exactly this pattern. `std::call_once` covers other cases. In Rust, `std::sync::OnceLock` is "a thread-safe OnceCell": `CONFIG.get_or_init(|| load())` runs the closure once and every caller gets the same value. Lesson 3's `get_data` was the lock-free variant, where losers of the race drop their copy instead of waiting.

**Quiz:** In the fixed version, someone changes the first, unlocked load to Relaxed (keeping the Release store). Which thread can now misbehave?
A. None: the mutex protects everything
B. Only thread A, which constructs the object
C. A thread that sees a non-null pointer on the unlocked path, because it no longer synchronizes with the Release store
D. A thread that takes the lock, because the second check is also Relaxed

*Answer:* C. A thread that sees a non-null pointer on the unlocked path, because it no longer synchronizes with the Release store. Threads that take the lock are ordered by the mutex. A thread that sees the pointer on the fast path takes no lock, so its only link to the constructor's writes is the Acquire load reading the Release store. With Relaxed there is no synchronizes-with edge, and reading the object is a data race.

A **seqlock** (sequence lock) suits data that is read often and written rarely, such as the kernel's system time. The kernel documentation describes it: a writer increments a sequence count at the start and the end of its critical section, so the count is odd while an update is in progress. A reader notes the count, copies the data out, and retries if the count was odd or has changed. Readers never block the writer. The data cannot contain pointers the reader follows, because the writer may invalidate them mid-read.

The retry hides torn reads from the *algorithm*, but not from the memory model. A plain read that runs concurrently with the writer's plain write is a data race, which is undefined behavior even if the value is thrown away. So the data itself must be atomic, read and written with Relaxed, and fences provide the ordering.

```
std::atomic<unsigned> seq{0};
std::atomic<long> a{0}, b{0};       // the data: Relaxed atomics
constexpr auto R = std::memory_order_relaxed;

void write(long v) {                // one writer (else lock first)
    unsigned s = seq.load(R);
    seq.store(s + 1, R);            // odd: update in progress
    std::atomic_thread_fence(std::memory_order_release);
    a.store(v, R);
    b.store(v, R);
    seq.store(s + 2, std::memory_order_release);  // even
}

std::pair<long, long> read() {
    unsigned s0, s1; long va, vb;
    do {
        s0 = seq.load(std::memory_order_acquire);
        va = a.load(R);
        vb = b.load(R);
        std::atomic_thread_fence(std::memory_order_acquire);
        s1 = seq.load(R);
    } while (s0 != s1 || (s0 & 1));
    return {va, vb};
}
```
*Seqlock with the ordering spelled out, the same structure as the reader in N4455 and crossbeam's SeqLock in Rust. Each piece is needed; the text below says why.*

Why each ordering is there:

- **Writer Release fence** after the odd store: a data store must not become visible before the count turns odd. Formally, if a reader's data load reads a store that follows this fence, this fence synchronizes-with the reader's Acquire fence, so the odd store happens-before the reader's second count load, which then sees odd or newer and retries.
- **Reader Acquire fence** before the second count load: it keeps that load from being satisfied before the data loads. A Relaxed load alone could read the count early and validate data read later.
- **Acquire on the first count load** pairs with the writer's Release store of the even count, so the data read is at least as new as that count.

N4455 shows an equivalent writer with Release on each data store instead of a fence. The reader's final check really wants a "release load", which does not exist; Hans Boehm's workaround is `fetch_add(0, release)`, which LLVM can compile to an mfence plus a plain load on x86. Rust's [crossbeam SeqLock](https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-utils/src/atomic/seq_lock.rs) uses the same fences: `fence(Release)` after taking the writer side, `fence(Acquire)` before the Relaxed re-check.

**Animation: Torn reads (a != b) a seqlock validated, on ARM64**
1. Measured with 2,000,000 writes per run, 3 runs per variant, one writer and one reader thread. With every access Relaxed and no fences, 29,122 of 133,330 validated reads were torn.
2. Dropping only the writer's Release fence: 6 torn reads in 1,129,961 validated (1, 0 and 5 per run). A recheck saw 0 to 324 per run, so the rate swings with load; any nonzero count is a bug.
3. Dropping only the reader's Acquire fence: 0 torn in 918,276. Both fences: 0 in 572,820. The third bar is still a bug by the model; it just did not show up in these runs.

**Predict:** The variant without the reader's Acquire fence produced 0 torn reads in nearly a million validated reads. Ship it?

*Answer:* **No.** Without the fence, the second count load is Relaxed and nothing stops it from being satisfied before the data loads, so the model allows a torn pair to be validated. The ARM architecture allows loads to be reordered with each other, and lesson 6 showed some ARM64 chips that did not exhibit a missing ordering while another did. A run that never fails measures this chip, this compiler and this timing, not correctness.

Compilers are the other source of surprises. JF Bastien's paper N4455, "No Sane Compiler Would Optimize Atomics", answers its title in one word: "False." Under the as-if rule a compiler may optimize atomics as long as no allowed execution changes:

- Two `x += 1` on the same atomic can become one `x += 2`; this only removes executions, it adds none.
- N4455 argues even interleaved Relaxed `fetch_add`s on x and y may be fused, since nothing orders them (no compiler did so at the time).
- Plain stores near atomics can be dead-store eliminated, and a Release store followed by an Acquire load of the same variable can have the load replaced by the stored value.

What it may not do is break forward progress. The standard ([atomics.order](https://eel.is/c++draft/atomics.order)) asks that atomic stores become visible to atomic loads "within a reasonable amount of time", so a spin loop on an atomic should keep reloading. N4455 says `while (!y.load(acquire));` must (and does) stay a loop.

```
// spin.cpp, clang++ -std=c++20 -O2 -S (Apple Clang 21, arm64)
bool plain_ready;               std::atomic<bool> ready;
void wait_plain()   { while (!plain_ready) {} }
void wait_relaxed() { while (!ready.load(std::memory_order_relaxed)) {} }

// compiled output, trimmed:
// wait_plain:
//     ret                        (the whole loop is gone)
// wait_relaxed:
// LBB1_1:
//     ldrb  w9, [x8, _ready@PAGEOFF]
//     cmp   w9, #1
//     b.ne  LBB1_1               (reloads every iteration)
//     ret
```
*Real output from Clang. A plain flag in a spin loop is a data race, so the compiler may assume no other thread changes it, and C++ lets it assume a loop with no I/O, volatile or atomic access ends: the loop vanishes. The Relaxed load reloads every time.*

One more observation from the same file: this Clang did not merge two adjacent Relaxed `fetch_add(1)` calls; two `ldadd` instructions remain. Allowed is not the same as done, and correct code must survive both.

Other memory models use the same ideas under different names; these are pointers only. The Linux kernel predates C11 atomics and has its own model: `READ_ONCE()` and `WRITE_ONCE()` stop the compiler from removing, merging, splitting or inventing an access (roughly Relaxed), `smp_load_acquire()` and `smp_store_release()` are Acquire and Release, and `smp_mb()` is a full barrier (`sync` on POWER, per Preshing). In Java, volatile reads and writes are synchronization actions, and the [language specification](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html) puts all of them in one total order, so Java volatile behaves like SeqCst atomics.

> **key:** Patterns that look safe because a check is repeated (double-checked init, seqlock retries) still need happens-before for every piece of data they read. Make shared data atomic or protect it, then place one Release and one Acquire per publication.

**Quiz:** A seqlock reader copies a 64-byte struct with `memcpy` (plain reads) and retries if the count changed. On every CPU you tested, it never returned a torn value. What is wrong?
A. Nothing: the retry discards any torn copy
B. The plain reads race with the writer's writes, which is undefined behavior even when the copy is discarded
C. memcpy is too slow for a seqlock
D. Seqlocks only work with one reader

*Answer:* B. The plain reads race with the writer's writes, which is undefined behavior even when the copy is discarded. The retry fixes the algorithm, not the language rules. A plain read concurrent with a plain write is a data race, and the compiler may assume none exist. The portable fix is to read the data with Relaxed atomics (or a byte-wise atomic copy, still a proposal for C++ and Rust) and keep the Acquire fence before the re-check.

**Quiz:** Which transformation may a conforming compiler apply?
A. Turning two adjacent `x.fetch_add(1, Relaxed)` on the same atomic into one `x.fetch_add(2, Relaxed)`
B. Hoisting `ready.load(Relaxed)` out of a spin loop so it is read once
C. Moving a plain store to data from before a Release store to after it
D. Deleting a SeqCst store because no load in the same function reads it

*Answer:* A. Turning two adjacent `x.fetch_add(1, Relaxed)` on the same atomic into one `x.fetch_add(2, Relaxed)`. Merging the increments removes the executions where another thread sees the value in between, which was never guaranteed to happen, and adds none. Hoisting the load would defeat the standard's recommended practice that atomic stores become visible within a reasonable time. Release forbids moving earlier accesses after it, and other threads may read the SeqCst store.

## Lesson 8: Run it yourself: catch reordering and model-check litmus tests

Every count so far came from enumerating small models. Now observe the real thing. Jeff Preshing's "Memory Reordering Caught in the Act" runs SB on x86: two threads, released together each iteration, store then load, with a short random delay so they overlap, and a counter of iterations ending r1 = r2 = 0. On an Intel Xeon W3520 it caught one about every 6,600 iterations; adding `mfence` between the store and the load made them disappear.

On an ARM64 processor the same harness can show weaker behavior than x86 allows. The version below uses C++ `std::atomic` with explicit orderings and `atomic_signal_fence`, which only stops the compiler (like Preshing's empty `asm volatile`), so whatever reorders is the CPU.

```
alignas(128) std::atomic<int> x, y;          // separate cache lines
alignas(128) std::atomic<long> go{0};
alignas(128) std::atomic<int> done{0};
int r[2];
#define PIN std::atomic_signal_fence(std::memory_order_seq_cst)

void body(int t) {          // SB transaction; S, L = orderings under test
  if (t == 0) { x.store(1, S); PIN; r[0] = y.load(L); }
  else        { y.store(1, S); PIN; r[1] = x.load(L); }
}
// each worker, round i = 1..iters:
//   while (go.load(acquire) != i) {}           // wait for the start signal
//   random_delay(); body(t); done.fetch_add(1, release);
// main, each round:
//   x = y = 0 (relaxed); done = 0; go.store(i, release);
//   while (done.load(acquire) != 2) {}
//   if (r[0] == 0 && r[1] == 0) detected++;
```
*Core of the harness (the rest is thread setup and an iteration count), built with clang++ -std=c++20 -O2 -DST=... -DLD=... for each ordering (the macros set S and L). The go and done counters give the harness itself proper happens-before, like Preshing's semaphores.*

**Predict:** Three builds of SB, 1,000,000 iterations each: all Relaxed; Release stores with Acquire loads; all SeqCst. Which ones will show r1 = r2 = 0 on an ARM64 processor?

*Answer:* Measured, three runs each:

- **Relaxed**: 61,591, 66,062 and 57,725 per million, about 6%.
- **Release/Acquire**: 0, 0, 0, and 0 in a further 5,000,000.
- **SeqCst**: 0, 0, 0.

The middle result is the subtle one. C++ allows (0, 0) there (lesson 4), and so does the hardware: this build uses `stlr` then `ldapr`, which Arm's model does not order. It simply did not show up in these runs. SeqCst uses `ldar`, which the architecture does order after `stlr`.

**Animation: SB on ARM64: r1 = r2 = 0 per 1,000,000 iterations**
1. All Relaxed: the store buffer lets each load pass the same thread's store, caught about 62,000 times per million. Rates depend on the machine and the delay loop; Preshing's Xeon showed far fewer.
2. Release stores and Acquire loads (stlr, ldapr): 0 in every run. Allowed by C++ and by the Arm architecture, just not observed in these runs.
3. SeqCst (stlr, ldar): 0, and here 0 is guaranteed, by both the language and the architecture.

```
// orders.cpp, clang++ -std=c++20 -O2 -S, output trimmed
// SB thread 0: x.store(1, release); return y.load(acquire);
//   -target x86_64-apple-macos -masm=intel
    mov   dword ptr [rip + _x], 1
    mov   eax, dword ptr [rip + _y]
//   -target arm64-apple-macos
    stlr  w9, [x8]      // x8 = &x
    ldapr w0, [x8]      // x8 reloaded with &y (adrp/add trimmed)

// SB thread 0: x.store(1, seq_cst); return y.load(seq_cst);
//   x86-64
    mov   eax, 1
    xchg  dword ptr [rip + _x], eax
    mov   eax, dword ptr [rip + _y]
//   arm64
    stlr  w9, [x8]      // x8 = &x
    ldar  w0, [x8]      // x8 = &y

// atomic_thread_fence(seq_cst)
//   x86-64:  lock or dword ptr [rsp - 64], 0
//   arm64:   dmb ish
```
*Real compiler output for both targets (the x86 code was compiled, not run). On x86 the Release/Acquire pair is two plain movs, which TSO lets reorder, exactly SB; SeqCst moves the cost into xchg. Current Clang implements the SeqCst fence as a locked no-op on the stack instead of mfence.*

The x86 numbers come from published runs. Published x86 results: Preshing's 1 in about 6,600 on a Xeon W3520 (rarer on a Core 2 Duo), and the [litmus7 manual](https://diy.inria.fr/doc/litmus.html)'s sample SB run on x86 reports 40 of 1,000,000 outcomes with both reads 0. Sewell et al. report SB observable and IRIW never observed on x86.

The same harness ran the other tests on ARM64, 3 runs of 1,000,000 each:

- **MP**, all Relaxed: ready 1 with data 0 caught 26, 23 and 23 times. With Release/Acquire: 0, 0, 0.
- **LB**, all Relaxed and with Release/Acquire: 0 in all six runs. The Arm architecture allows the Relaxed outcome and Maranget et al. caught it on older ARM chips; these runs did not show it.
- **IRIW** (four worker threads), Relaxed, Acquire and SeqCst loads: 0 in all nine runs. Acquire and SeqCst are forbidden on ARMv8 by multi-copy atomicity; Relaxed is allowed by local load reordering but needs a four-way overlap this simple harness rarely produces.

> **warn:** A count of 0 means "not observed under this harness", never "impossible". Whether 0 is a guarantee comes from the model: Release/Acquire SB showed 0 in 8 million runs and is still allowed. Treat hardware runs as a way to see bugs, and models as the way to rule them out.

To ask what the *language* allows, use a tool that enumerates executions of the C/C++ model instead of sampling a CPU:

- **cppmem**, the Cambridge [web tool](http://svr-pes20-cppmem.cl.cam.ac.uk/cppmem/) built on Batty et al.'s formal model, computes all candidate executions of a small C11 program and shows which are consistent and race-free. Threads are written in parallel braces `{{{ ... ||| ... }}}` and a read can be constrained with `.readsvalue(1)`.
- **GenMC** (Michalis Kokologiannakis, MPI-SWS) is a stateless model checker for real C and C++ programs (Rust support is experimental): it works on LLVM IR and systematically explores the program's possible executions instead of sampling them on hardware.

Neither is run in this lesson: cppmem runs interactively in a browser, and GenMC needs to be built against LLVM. For application code, loom (a Rust library that explores thread interleavings of a test) and ThreadSanitizer are the usual tools; the concurrency-testing course covers both.

```
// cppmem input for MP (paste into the web tool to run it)
int main() {
  atomic_int data = 0; atomic_int ready = 0;
  {{{ { data.store(123, memory_order_relaxed);
        ready.store(1, memory_order_release); }
  ||| { r1 = ready.load(memory_order_acquire).readsvalue(1);
        r2 = data.load(memory_order_relaxed); } }}}
  return 0;
}
```
*Constrained to executions where the reader sees ready = 1. By the rules of lesson 3, release and acquire as shown leave only r2 = 123; with both relaxed, an execution with r2 = 0 is consistent, matching the MP figures in lessons 2 and 3.*

To ask what a *processor* allows, use **herd7** from herdtools7 (Jade Alglave and Luc Maranget), a simulator that runs litmus tests against axiomatic models written in its cat language. The distribution ships models such as `x86tso.cat` and `aarch64.cat` (Arm's own formal ARMv8 model), and those are the defaults for X86 and AArch64 tests. Its siblings are **litmus7**, which runs the same test files on real hardware millions of times, and **diy7**, which generates litmus tests from short specifications.

herdtools7 is built with OCaml's opam, and the test below is shown without a run. The expected verdicts come from the published models: x86-TSO allows SB and forbids SB with an MFENCE on each thread. The herd7 manual shows the output shape: running SB on its SC model lists 3 final states, none with both registers 0, and reports `Observation SB Never 0 3`.

```
X86 SB+mfences
{ x=0; y=0; }
 P0          | P1          ;
 MOV [x],$1  | MOV [y],$1  ;
 MFENCE      | MFENCE      ;
 MOV EAX,[y] | MOV EAX,[x] ;
exists (0:EAX=0 /\ 1:EAX=0)

# herd7 SB.litmus           (plain SB: x86tso.cat allows the outcome)
# herd7 SB+mfences.litmus   (forbidden: MFENCE drains the store buffer)
# litmus7 SB.litmus         (runs it on a real x86 machine)
```
*A litmus file in herdtools7 format: the initial state, one column per thread, and the question as an exists clause. The SB test without the MFENCE lines is the litmus7 manual's own example. Commands shown, not run.*

**Quiz:** You want to know whether a 30-line C++ function using Relaxed and Acquire atomics can ever return a wrong value under the C++ memory model. Which tool answers that question?
A. Running it a billion times on an ARM64 laptop
B. herd7 with aarch64.cat
C. GenMC, a model checker that systematically explores the program's possible executions
D. litmus7 on an x86 server

*Answer:* C. GenMC, a model checker that systematically explores the program's possible executions. Hardware runs only sample what one CPU does, and x86 or a particular ARM64 core may never show an outcome the language allows. herd7 and litmus7 answer questions about processors and assembly-level tests. A model checker for C/C++ code such as GenMC (or cppmem for tiny tests) answers questions about the language model.

**Quiz:** On an ARM64 processor, SB with Release stores and Acquire loads showed r1 = r2 = 0 zero times in 8,000,000 iterations. Which statement is true?
A. The outcome is impossible on ARM64, because ARM64 orders stlr before any later load
B. The harness is broken, since Relaxed showed 6%
C. Release/Acquire forbids SB in C++, and this confirms it
D. The outcome is allowed by C++ and by the Arm architecture (stlr then ldapr), and this processor simply did not produce it

*Answer:* D. The outcome is allowed by C++ and by the Arm architecture (stlr then ldapr), and this processor simply did not produce it. Lesson 4's handshake showed Release/Acquire does not forbid SB in C++. With RCpc the compiler emits ldapr, which Arm's model does not order after an earlier stlr. Zero observations is a fact about one processor and harness, not a guarantee; only SeqCst (ldar) is guaranteed.

## Sources

- [Mara Bos, Rust Atomics and Locks, ch. 3: Memory Ordering](https://mara.nl/atomics/memory-ordering.html)
- [Mara Bos, Rust Atomics and Locks, ch. 7: Understanding the Processor](https://mara.nl/atomics/hardware.html)
- [cppreference: std::memory_order](https://en.cppreference.com/w/cpp/atomic/memory_order)
- [Rust std: enum Ordering](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)
- [Rust std: fn fence](https://doc.rust-lang.org/std/sync/atomic/fn.fence.html)
- [Rust alloc source: Arc (rcs/arc.rs)](https://github.com/rust-lang/rust/blob/master/library/alloc/src/rcs/arc.rs)
- [Sewell et al., x86-TSO: A Rigorous and Usable Programmer's Model for x86 Multiprocessors (CACM 2010)](https://www.cl.cam.ac.uk/~pes20/weakmemory/cacm.pdf)
- [Cambridge: C/C++11 mappings to processors](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html)
- [Lamport, How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs (1979)](https://lamport.azurewebsites.net/pubs/multi.pdf)
- [Batty et al., Mathematizing C++ Concurrency (POPL 2011)](https://www.cl.cam.ac.uk/~pes20/cpp/popl085ap-sewell.pdf)
- [Lahav et al., Repairing Sequential Consistency in C/C++11 (PLDI 2017)](https://plv.mpi-sws.org/scfix/)
- [Maranget, Sarkar, Sewell, A Tutorial Introduction to the ARM and POWER Relaxed Memory Models](https://www.cl.cam.ac.uk/~pes20/ppc-supplemental/test7.pdf)
- [Pulte et al., Simplifying ARM Concurrency: Multicopy-atomic Axiomatic and Operational Models for ARMv8 (POPL 2018)](https://www.cl.cam.ac.uk/~pes20/armv8-mca/)
- [Linux kernel: memory-barriers.txt (multicopy atomicity)](https://www.kernel.org/doc/Documentation/memory-barriers.txt)
- [Linux kernel memory model: explanation.txt](https://github.com/torvalds/linux/blob/master/tools/memory-model/Documentation/explanation.txt)
- [Linux kernel docs: Sequence counters and sequential locks](https://docs.kernel.org/locking/seqlock.html)
- [JF Bastien, N4455: No Sane Compiler Would Optimize Atomics](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4455.html)
- [Jeff Preshing, Memory Reordering Caught in the Act](https://preshing.com/20120515/memory-reordering-caught-in-the-act/)
- [Jeff Preshing, Double-Checked Locking is Fixed In C++11](https://preshing.com/20130930/double-checked-locking-is-fixed-in-cpp11/)
- [RISC-V ISA manual: memory model explanatory material (C/C++ mappings)](https://github.com/riscv/riscv-isa-manual/blob/main/src/unpriv/mm-explanatory.adoc)
- [herdtools7 (herd7, litmus7, diy7)](https://github.com/herd/herdtools7)
- [herd7 manual: Simulating memory models with herd7](https://diy.inria.fr/doc/herd.html)
- [GenMC: a model checker for concurrent C and C++ programs](https://github.com/MPI-SWS/genmc)
- [C++ working draft: [atomics.order]](https://eel.is/c++draft/atomics.order)
